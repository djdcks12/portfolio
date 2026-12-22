<div align="center">

# 공용 이벤트 기반

**이벤트마다 처음부터 만들던 것을, 같은 흐름은 공용으로 쓰고 규칙과 화면만 새로 만들게 바꾼 구조**

![Unity](https://img.shields.io/badge/Unity-000000?style=flat-square&logo=unity&logoColor=white)
![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![UniRx](https://img.shields.io/badge/UniRx-6E40C9?style=flat-square)
![MVC](https://img.shields.io/badge/MVC-Popup%20Structure-0EA5E9?style=flat-square)
![Data Driven](https://img.shields.io/badge/Data--driven-Event%20Definition-F59E0B?style=flat-square)

</div>

<table>
  <tr>
    <td align="center"><h2>18개</h2>이 기반을 쓰는<br>이벤트</td>
    <td align="center"><h2>약 1주씩</h2>데이터 연동과 UI를<br>나눠 동시에 개발</td>
    <td align="center"><h2>10개</h2>2025년 이 기반으로<br>제가 개발한 이벤트</td>
  </tr>
</table>

## 문제

<table>
  <tr>
    <td width="50%" valign="top">

**기존 문제**
- 이벤트마다 UI와 로직 구조가 달라 유지보수가 어려움
- 기획 시트 형식이 제각각이라 해석 오류가 반복됨
- 서버 API 구조가 달라, 같은 동작도 클라이언트 코드를 매번 새로 작성
- 기존 이벤트를 고칠 때도 새로 만드는 수준의 공수

</td>
    <td width="50%" valign="top">

**목표**
- 이벤트를 코드가 아닌 **데이터**로 정의
- 새 이벤트는 기존 구조를 다시 쓰도록 표준화
- UI, 로직, 데이터 흐름의 역할 분리
- 서버 개발자와 함께 모든 이벤트가 **같은 형식으로 저장하고 같은 방식으로 보상**을 주고받도록 정함

</td>
  </tr>
</table>

> 공용 기반의 설계와 클라이언트 구현은 제가, 서버 구현은 서버 개발자가 맡았습니다.

## 구조

```mermaid
flowchart LR
    g0_S["기획 시트"]:::data --> g0_DEF["이벤트 정의 데이터<br/>기간, 조건, 보상"]:::data
    g0_DEF --> g0_C["공통 컨트롤러<br/>활성, 동기화, 보상"]:::core
    g0_C -->|"상속"| g0_E1["이벤트 A"]:::ev
    g0_C -->|"상속"| g0_E2["이벤트 B"]:::ev
    g0_E1 --> g0_P["MVC 팝업"]:::view
    g0_E2 --> g0_P

    classDef data fill:#FFF4E5,stroke:#F59E0B,color:#3D2A00
    classDef core fill:#E8F1FF,stroke:#3B82F6,color:#0B1F44
    classDef ev fill:#F3F4F6,stroke:#9CA3AF,color:#111827
    classDef view fill:#E7F8EE,stroke:#22A06B,color:#0B3D24
```

<table>
  <tr>
    <td width="33%" valign="top">

**Event Definition**
- 모든 이벤트를 같은 형식의 정의 데이터로 관리
- ID, 기간, 조건, 보상, UI 타입을 데이터로 분리
- 수치 조정은 코드 수정 없이 데이터로

</td>
    <td width="33%" valign="top">

**Event Controller**
- 제네릭 베이스 컨트롤러가 활성 판정, 서버 동기화, 보상 요청을 맡고 이벤트는 고유 로직만 override
- 팝업에는 컨트롤러 인터페이스만 주입
- UniRx 1초 타이머로 남은 시간 갱신, 자정에 미션 갱신, 종료 시 팝업 자동 닫기
- 앱 재시작, 화면을 보는 사이 이벤트 종료도 공용에서 처리

</td>
    <td width="33%" valign="top">

**UI 구조**
- 이벤트 UI를 MVC 구조로 통일
- View는 표시만, 로직과 상태는 Controller
- 팝업과 페이지를 공통 베이스로 관리

</td>
  </tr>
</table>

<details>
<summary><b>코드 보기 · 이벤트 컨트롤러 ↔ 팝업 갱신 흐름</b></summary>

#### 제네릭 베이스 컨트롤러

이벤트마다 데이터 모델과 UI는 다르지만, **생명주기는 동일**합니다.
공통 흐름을 제네릭 베이스에 고정하고, 이벤트별 차이는 타입 파라미터로 분리했습니다.

```
  BaseEventController<TData, TInterface, ...>
  ┌─────────────────────────────────────────────────┐
  │  Active           — 서버 시간 기준 활성 판정     │
  │  Data (TData)     — 서버 모델에서 자동 바인딩    │
  │  ShowPopup<T>()   — 팝업 생성 + 데이터 주입      │
  │  RequestReward()  — 보상 요청 → 상태 갱신        │
  │  RefreshStatus()  — 모든 열린 팝업 일괄 갱신     │
  └────────────────────────┬────────────────────────┘
                           │ 상속
  ┌────────────────────────┴────────────────────────┐
  │  구체 이벤트 컨트롤러                              │
  │  - EventType, BundleName만 지정                  │
  │  - OnRequestReward() 등 고유 로직만 override      │
  │  - 추가되는 API만 따로 구현                        │
  └─────────────────────────────────────────────────┘
```

#### 팝업 생성 → 데이터 주입 → 타이머 등록

팝업은 컨트롤러를 통해서만 열립니다.
열리는 순간 컨트롤러의 인터페이스를 주입하고, 미션 상태를 바인딩합니다.

```csharp
// --- 팝업 생성 흐름 (구조 예시) ---
LoadFromBundle(popupType, bundleName, (popup) =>
{
    // 팝업에 컨트롤러 인터페이스 주입
    // → 팝업은 인터페이스를 통해서만 컨트롤러에 접근
    popup.Initialize(controllerInterface);

    // 현재 미션/보상 데이터를 팝업에 바인딩
    SetDataPopup(popup);

    // Rx 타이머: 1초 간격으로 잔여 시간 갱신
    // → 자정 경과 시 오늘의 미션 목록 갱신
    // → 이벤트 종료 감지 시 팝업 자동 닫기
    Observable.Interval(TimeSpan.FromSeconds(1))
        .Subscribe(_ =>
        {
            popup.UpdateEventTime(leftTime);
            if (leftTime.TotalSeconds < 1) ClosePopup(popup);
        })
        .AddTo(popup.gameObject);  // 팝업 파괴 시 구독 자동 해제
});
```

#### 상태 변경 → 열려 있는 모든 팝업 일괄 갱신

보상 수령, 미션 증가, 광고 시청 등 **모든 상태 변경의 끝에는 동일한 갱신 흐름**이 실행됩니다.

```csharp
// --- 상태 변경 → 전체 팝업 갱신 (구조 예시) ---

// 1. 서버 모델 기준으로 미션 진행 상태 재계산
RecalculateMissionProgress();

// 2. 열려 있는 모든 팝업에 갱신된 데이터 주입
foreach (var popup in openPopups)
{
    // 공통 데이터 바인딩 (미션 목록 + 보상 목록)
    popup.SetDataFromController(rewardDict, missionStatus);
    // 이벤트별 추가 데이터는 override로 확장
    SetAdditionalDataPopup(popup);
}

// 3. 월드맵 아이콘도 갱신
SetCheckUI();
```

#### 보상 요청 → 갱신 흐름 전체

```
유저 보상 버튼 터치
    │
    ▼
RequestReward(mission)
    │  서버에 보상 요청
    ▼
서버 응답 (성공)
    │
    ├─ RefreshMissionStatus()     ← 상태 재계산 + 열린 팝업 전체 갱신
    │
    ├─ OnRequestReward(rewards)   ← 이벤트별 후처리 (override)
    │
    └─ 보상 획득 팝업 노출
```

</details>

## 결과

- 이벤트 하나를 **데이터 연동 약 1주 + UI 약 1주**로 나눠 동시에 진행
- 지금까지 **18개 이벤트**가 이 기반 위에서 만들어짐, 2025년에는 새 이벤트 **10개**의 개발을 맡음
- 기획자는 시트만 고쳐 이벤트를 조정하고, 서버 개발자는 같은 API 구조를 다시 쓰게 됨
- 신규 인원이 이벤트 구현 방식을 익힐 팀 내 기준이 생김

---

## 한계와 설계 변경

> [!WARNING]
> 이벤트는 빨리 만들게 됐지만, 필요한 기능을 공용 기반 하나에 계속 넣다 보니 기반이 너무 커졌습니다. 이벤트마다 다른 처리가 한곳에 섞여 초기화 순서와 갱신 시점을 따라가기 어려워졌고, 새로 온 사람이 익히는 데도 시간이 걸렸습니다.

원인은 제 설계였습니다. "View는 스스로 아무것도 하면 안 된다"고 생각해서, 화면에 랭킹 하나를 더 보여 주려 해도 공용 기반이 랭킹을 찾아와 건네줘야 했고, 그때마다 기반이 커졌습니다.

**기능을 작게 나누고, 이벤트가 필요한 것만 골라 쓰는 쪽으로 설계 기준을 바꿨습니다.**

```mermaid
flowchart LR
    subgraph g1_BEFORE["처음 · 공용 기반이 모두 찾아와 건넴"]
        direction TB
        g1_B1["공용 이벤트 기반<br/>공통 순서 + 미션 + 보상 + 랭킹 + 상점 + 그 밖의 처리"]:::fat
        g1_B1 --> g1_V1["화면"]:::view
        g1_B1 --> g1_V2["화면"]:::view
        g1_B1 --> g1_V3["화면"]:::view
    end
    subgraph g1_AFTER["바꾼 설계 · 화면이 필요한 것만 골라 씀"]
        direction TB
        g1_A1["공용 이벤트 기반<br/>공통 순서만"]:::slim
        g1_A1 --> g1_W1["화면"]:::view
        g1_A1 --> g1_W2["화면"]:::view
        g1_M["미션"]:::mod -.-> g1_W1
        g1_R["보상"]:::mod -.-> g1_W1
        g1_K["랭킹"]:::mod -.-> g1_W2
        g1_SH["상점"]:::mod -.-> g1_W2
    end
    g1_BEFORE ~~~ g1_AFTER

    classDef fat fill:#FDECEC,stroke:#E5484D,color:#4A0F12
    classDef slim fill:#E8F1FF,stroke:#3B82F6,color:#0B1F44
    classDef mod fill:#E7F8EE,stroke:#22A06B,color:#0B3D24
    classDef view fill:#F3F4F6,stroke:#9CA3AF,color:#111827
```

- **값을 바꾸는 일**(보상 요청 등)은 지금도 공용 기반을 거침
- **보여 줄 값**은 화면이 필요한 곳에서 직접 가져옴. 그래서 화면에 무언가를 더할 때 공용 기반까지 고치지 않음

<details>
<summary><b>코드 보기 · 처음 구조와 바꾼 구조</b></summary>

#### 처음 구조의 제약

```csharp
// --- 처음 구조 (구조 예시) ---
// 컨트롤러가 팝업에 데이터를 밀어넣는 구조
// 팝업은 이 메서드가 호출될 때, 내려준 데이터로만 갱신 가능
popup.SetDataFromController(rewardDict, missionStatus);
SetAdditionalDataPopup(popup);  // 추가 데이터가 필요하면 이걸 override

class EventPopup : BaseEventPopup
{
    // 이 메서드가 호출될 때만 데이터가 갱신됨
    // 팝업이 스스로 필요한 데이터를 가져올 수 없음
    public void SetDataFromController(rewards, missions)
    {
        // rewards로 리워드 관련 UI 갱신
        // missions로 미션 관련 UI 갱신
    }

    // 만약 다른 시스템의 데이터가 필요하다면?
    // → 컨트롤러의 eventModel에 해당 내용을 계속 추가
    // → 컨트롤러가 다른 컨트롤러에 접근해 가져와 내려줘야 함
    // → 컨트롤러가 비대해지는 원인
}
```

#### 바꾼 구조

```csharp
// --- 바꾼 구조 (구조 예시) ---
// 팝업이 열리면서 필요한 데이터를 직접 조회
// 데이터를 조작하지는 않되, 읽는 것은 자유롭게
class EventPopup : BasePopup
{
    void OnOpen()
    {
        var missions = MissionManager.Instance.GetCurrentMissions(eventId);
        var rewards = RewardManager.Instance.GetRewards(eventId);
        var ranking = RankingManager.Instance.GetMyRank();
        // 컨트롤러 수정 없이 팝업에서 필요한 데이터를 확장 가능
    }
}
```

상태 변경(보상 요청 등)은 컨트롤러를 통하고, 데이터 조회는 팝업이 직접 합니다.
컨트롤러는 데이터를 바꾸는 일만 맡고 팝업을 통제하지 않아, 로직과 화면이 더 분리됩니다.

</details>

### 지금 쓰는 기준

- 이벤트 **세 곳에 복제돼 있던 상점**을 합칠 때도 공용 기반에 넣지 않고 따로 떼어, 필요한 이벤트가 불러 쓰게 함
- **늘 같이 바뀌는 것만 합치고**, 나머지는 나눠 둠
- AI에게 기능을 맡길 때도 함께 쓰게 만들지, 따로 만들지를 먼저 비교하게 함 ([AI 제작 시스템](./ai-production-system.md))
