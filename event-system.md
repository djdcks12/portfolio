# 공용 이벤트 기반

애니팡3의 이벤트를 매번 처음부터 만들지 않도록, 모든 이벤트가 같은 흐름을 공용으로 쓰게 만든 작업입니다. 기반이 커지면서 생긴 문제와, 그 뒤 설계 기준을 바꾼 과정까지 정리했습니다.

사용 기술: Unity, C#, UniRx, MVC

## 왜 만들었나

처음에는 맡은 이벤트 하나를 만들고 다듬는 데만 집중했습니다. 3년차쯤 되니 왜 매번 처음부터 만드는지 의문이 들었습니다.

이벤트마다 데이터 형식도, 서버와 주고받는 방식도 달라서 보상 하나 받는 동작까지 매번 새로 연결했습니다. 기획 시트의 형식도 이벤트마다 제각각이라 잘못 읽는 일이 생겼고, 지난 이벤트를 다시 열 때도 새로 만드는 만큼 손이 갔습니다.

그동안 나간 이벤트를 하나씩 뜯어보니 겉모습은 달라도 움직이는 순서는 모두 같았습니다.

1. 기간 확인: 지금 열려 있는가
2. 데이터 받기: 어디까지 했는가
3. 미션 진행: 플레이하면 쌓임
4. 보상 받기: 서버에 요청
5. 화면 갱신: 열려 있는 화면 모두
6. 종료: 닫고 정리

## 만든 것

**같은 순서는 공용으로 한 번만 만들고, 이벤트마다 규칙과 화면만 새로 만들게 했습니다.**

서버 개발자와 함께 모든 이벤트가 같은 형식으로 데이터를 저장하고 같은 방식으로 보상을 주고받도록 정했습니다. 공용 기반의 설계와 클라이언트 구현은 제가, 서버 구현은 서버 개발자가 맡았습니다. 기획 시트도 같은 형식으로 맞췄습니다.

모든 이벤트는 같은 형식의 정의 데이터로 기간, 조건, 보상, 화면 종류를 갖고, 이벤트의 성격은 코드가 아니라 이 데이터로 판단하게 했습니다. 상태 관리는 공용 컨트롤러가 맡고, 화면은 MVC 구조로 나눠 표시만 하게 했습니다.

```text
EventDefinition                IEventController
- EventId                      - Initialize()
- EventType                    - RefreshState()
- StartTime / EndTime          - RequestReward()
- ConditionSet
- RewardSet
- UiType
```

이벤트 도중에 앱을 껐다 켜거나, 화면을 보는 사이 이벤트가 끝나는 경우도 공용 기반에서 처리하게 했습니다. 여기서 한 번 고치면 다음 이벤트에서 또 고치지 않아도 됩니다.

<details>
<summary><b>구조 보기: 컨트롤러와 팝업 갱신 흐름</b></summary>

#### 제네릭 베이스 컨트롤러

이벤트마다 데이터 모델과 화면은 다르지만 생명주기는 같습니다. 공통 흐름은 제네릭 베이스에 두고, 이벤트별 차이는 타입 파라미터로 나눴습니다.

```
  BaseEventController<TData, TInterface, ...>
  ┌─────────────────────────────────────────────────┐
  │  Active           — 서버 시간 기준 활성 판정     │
  │  Data (TData)     — 서버 모델에서 자동 바인딩    │
  │  ShowPopup<T>()   — 팝업 생성 + 데이터 주입      │
  │  RequestReward()  — 보상 요청 → 상태 갱신        │
  │  RefreshStatus()  — 열린 팝업 모두 갱신          │
  └────────────────────────┬────────────────────────┘
                           │ 상속
  ┌────────────────────────┴────────────────────────┐
  │  이벤트별 컨트롤러                                │
  │  - EventType, BundleName만 지정                  │
  │  - OnRequestReward() 등 고유 로직만 override      │
  │  - 추가되는 API만 따로 구현                        │
  └─────────────────────────────────────────────────┘
```

#### 팝업 생성 → 데이터 주입 → 타이머 등록

팝업은 컨트롤러를 통해서만 열립니다. 열리는 순간 컨트롤러의 인터페이스를 주입하고 미션 상태를 바인딩합니다.

```csharp
// --- 팝업 생성 흐름 (구조 예시) ---
LoadFromBundle(popupType, bundleName, (popup) =>
{
    // 팝업은 인터페이스를 통해서만 컨트롤러에 접근
    popup.Initialize(controllerInterface);

    // 현재 미션/보상 데이터를 팝업에 바인딩
    SetDataPopup(popup);

    // Rx 타이머: 1초마다 남은 시간 갱신
    // → 자정이 지나면 오늘의 미션 목록 갱신
    // → 이벤트가 끝나면 팝업 자동 닫기
    Observable.Interval(TimeSpan.FromSeconds(1))
        .Subscribe(_ =>
        {
            popup.UpdateEventTime(leftTime);
            if (leftTime.TotalSeconds < 1) ClosePopup(popup);
        })
        .AddTo(popup.gameObject);  // 팝업이 사라지면 구독도 해제
});
```

#### 상태 변경 → 열려 있는 팝업 모두 갱신

보상 수령, 미션 증가, 광고 시청 등 모든 상태 변경의 끝에는 같은 갱신 흐름이 실행됩니다.

```csharp
// --- 상태 변경 → 전체 팝업 갱신 (구조 예시) ---

// 1. 서버 모델 기준으로 미션 진행 상태 다시 계산
RecalculateMissionProgress();

// 2. 열려 있는 모든 팝업에 갱신된 데이터 주입
foreach (var popup in openPopups)
{
    popup.SetDataFromController(rewardDict, missionStatus);
    SetAdditionalDataPopup(popup);  // 이벤트별 추가 데이터는 override
}

// 3. 월드맵 아이콘도 갱신
SetCheckUI();
```

#### 보상 요청 흐름

```
유저가 보상 버튼 터치
    │
    ▼
RequestReward(mission) ── 서버에 보상 요청
    │
    ▼
서버 응답 (성공)
    ├─ RefreshMissionStatus()     ← 상태 다시 계산 + 열린 팝업 모두 갱신
    ├─ OnRequestReward(rewards)   ← 이벤트별 후처리 (override)
    └─ 보상 획득 팝업 표시
```

</details>

## 결과

지금까지 18개 이벤트가 이 기반 위에서 만들어졌습니다. 공통 부분을 다시 쓰게 되면서 이벤트 하나를 데이터 연동 약 1주, UI 작업 약 1주로 나눠 동시에 진행할 수 있게 됐고, 2025년에는 이 기반 위에서 새 이벤트 10개의 개발을 맡았습니다.

## 합칠수록 고치기 어려워졌습니다

이벤트는 빨리 만들게 됐는데, 필요한 기능을 공용 기반 하나에 계속 넣다 보니 기반이 너무 커졌습니다. 이벤트마다 다른 처리가 한곳에 섞이면서, 무엇이 먼저 준비되고 언제 화면이 바뀌는지 따라가기 어려워졌습니다. 새로 온 사람이 익히는 데도 시간이 걸렸습니다.

제 설계가 문제였습니다. 저는 화면이 스스로 아무것도 하면 안 된다고 생각했습니다. 화면은 컨트롤러가 정해진 때에 내려 주는 데이터로만 갱신됐고, 화면에 랭킹 하나를 더 보여 주려고 해도 공용 기반이 랭킹을 찾아와 건네줘야 했습니다. 그때마다 기반이 커졌습니다.

<details>
<summary><b>처음 구조: 컨트롤러가 화면에 데이터를 밀어 넣음</b></summary>

```csharp
// 컨트롤러가 팝업에 데이터를 밀어 넣는 구조
// 팝업은 이 메서드가 호출될 때, 내려준 데이터로만 갱신할 수 있음
popup.SetDataFromController(rewardDict, missionStatus);
SetAdditionalDataPopup(popup);  // 추가 데이터가 필요하면 override

class EventPopup : BaseEventPopup
{
    // 이 메서드가 호출될 때만 데이터가 갱신됨
    // 팝업이 스스로 필요한 데이터를 가져올 수 없음
    public void SetDataFromController(rewards, missions) { ... }
    public void SetDataFromController(eventModel) { ... }

    // 다른 시스템의 데이터가 필요하다면?
    // → 컨트롤러의 eventModel에 계속 추가해야 함
    // → 컨트롤러가 다른 컨트롤러를 찾아다니며 데이터를 모아 내려줌
    // → 컨트롤러가 커지는 원인
}
```

</details>

**그래서 기능을 작게 나누고, 이벤트가 필요한 것만 골라 쓰는 쪽으로 설계 기준을 바꿨습니다.** 값을 바꾸는 일(보상 요청 등)은 지금도 공용 기반을 거치지만, 보여 줄 값은 화면이 필요한 곳에서 직접 가져오게 했습니다. 이제 화면에 무언가를 더할 때 공용 기반까지 고치지 않아도 됩니다.

<details>
<summary><b>바꾼 구조: 화면이 필요한 값을 직접 읽음</b></summary>

```csharp
// 팝업이 열리면서 필요한 데이터를 직접 조회 (구조 예시)
// 데이터를 바꾸지는 않고, 읽기만 자유롭게
class EventPopup : BasePopup
{
    void OnOpen()
    {
        var missions = MissionManager.Instance.GetCurrentMissions(eventId);
        var rewards = RewardManager.Instance.GetRewards(eventId);
        var ranking = RankingManager.Instance.GetMyRank();
        // 컨트롤러를 고치지 않고 팝업에서 필요한 데이터를 늘릴 수 있음
    }
}
```

상태를 바꾸는 일은 컨트롤러가, 데이터를 읽는 일은 팝업이 맡습니다. 컨트롤러는 데이터를 바꾸는 일만 하고 팝업을 통제하지 않아서, 로직과 모델과 화면이 서로 덜 얽힙니다.

</details>

이때 세운 기준을 지금도 씁니다. 이벤트 세 곳에 복제돼 있던 상점을 하나로 합칠 때도 공용 기반에 넣지 않고 따로 떼어, 필요한 이벤트가 불러 쓰게 했습니다. 늘 같이 바뀌는 것만 합치고 나머지는 나눠 둡니다. AI에게 기능을 맡길 때도 함께 쓰게 만들지 따로 만들지를 먼저 비교하게 했습니다([AI 제작 시스템](./ai-production-system.md)).
