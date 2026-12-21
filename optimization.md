<div align="center">

# 최적화와 자동화

**로딩 · 드로우콜 · 연산 병목을 줄이고, 손으로 하던 배포를 자동화한 작업**

![AssetBundle](https://img.shields.io/badge/AssetBundle-LZ4-333333?style=flat-square&logo=unity&logoColor=white)
![Burst & Job System](https://img.shields.io/badge/Burst%20%26%20Job%20System-333333?style=flat-square&logo=unity&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=flat-square&logo=jenkins&logoColor=white)
![Slack](https://img.shields.io/badge/Slack-4A154B?style=flat-square&logo=slack&logoColor=white)
![Unity.Serialization](https://img.shields.io/badge/Unity.Serialization-JSON-512BD4?style=flat-square)

</div>

<table>
  <tr>
    <td align="center"><h2>0.5초</h2>팝업을 열 때마다 생기던<br>지연 제거</td>
    <td align="center"><h2>3일 → 1일</h2>맵 데이터 배포</td>
    <td align="center"><h2>170+ → 110</h2>월드맵 batch 수<br>(100~110 유지)</td>
  </tr>
</table>

| # | 작업 | 한 줄 요약 |
| --- | --- | --- |
| 1 | [에셋 번들 구조 개선](#1-에셋-번들-구조-개선) | 팝업을 번들로 분리하고 공통 리소스를 정리 |
| 2 | [맵 데이터 배포 자동화](#2-맵-데이터-배포-자동화) | 슬랙 버튼 하나로 모으기 · 검사 · 올리기 · 알림 |
| 3 | [JSON 파싱 개편](#3-json-파싱-개편) | 필드마다 손으로 꺼내던 파싱을 자동 직렬화로 |
| 4 | [월드맵 드로우콜](#4-월드맵-드로우콜) | Canvas 분리 · 풀링 · Atlas 통합 |
| 5 | [에디터 자동화](#5-에디터-자동화) | 번들 제작 · Atlas 생성 자동화 |
| 6 | [회전팡 방향 계산](#6-회전팡-방향-계산-burst--job-system) | UInt128 비트마스크 + Burst + Job System |
| 7 | [그 밖에](#7-그-밖에) | 셔플 패턴 배치, 스태틱 시트 로딩 정리 |

---

## 1. 에셋 번들 구조 개선

<table>
  <tr>
    <td width="50%" valign="top">

**문제**
- 팝업 프리팹이 빌트인 리소스에 들어 있어 빌드 용량 증가
- 팝업을 열 때 리소스 로드 → 프리팹 바인딩 과정에서 평균 **0.5초 이상** 지연
- 번들 간 의존성이 불분명해 중복 리소스와 로드 충돌

</td>
    <td width="50%" valign="top">

**개선**
- 팝업 호출 구조 전체 리팩토링
- 팝업 프리팹을 에셋 번들로 분리하고 메모리에 캐싱해 재사용
- 번들 포맷을 **LZ4**로 변경
- 공통 리소스를 `common_resource` 번들로 분리해 의존성 단순화

</td>
  </tr>
</table>

**결과** · 팝업 로딩 지연이 사라졌고(0.5초 → 즉시), 중복 에셋을 없애 번들 용량이 줄었으며, 리소스 참조 오류로 인한 런타임 예외가 없어졌습니다.

## 2. 맵 데이터 배포 자동화

레벨 기획자가 스테이지마다 나뉜 맵 데이터 파일을 자기 PC에서 손으로 모으고, 하나씩 확인해 올리고 있었습니다.
**Jenkins와 슬랙을 연결해, 슬랙에서 버튼을 누르면 검사부터 배포까지 끝나게** 했습니다.

```mermaid
flowchart LR
    g0_BTN(["슬랙 버튼"]):::btn --> g0_J["Jenkins 작업 시작"]:::btn
    g0_J --> g0_A["모으기<br/>나뉜 맵 파일을 순서대로 합침"]:::step
    g0_A --> g0_B["검사<br/>형식과 값 확인"]:::check
    g0_B --> g0_C["올리기<br/>맵 데이터를 서버에 배포"]:::step
    g0_C --> g0_D["알림<br/>누가 언제 어떤 스테이지를<br/>바꿨는지 슬랙에 기록"]:::step
    g0_B -.->|"오류"| g0_X["배포 중단 · 슬랙 알림"]:::stop

    classDef btn fill:#F3E8FF,stroke:#8B5CF6,color:#2E1065
    classDef step fill:#E8F1FF,stroke:#3B82F6,color:#0B1F44
    classDef check fill:#E7F8EE,stroke:#22A06B,color:#0B3D24
    classDef stop fill:#FDECEC,stroke:#E5484D,color:#4A0F12
```

**결과** · 레벨 기획자 기준 **3일 걸리던 작업이 1일**로 줄었고, 작업자 PC 환경에 기대지 않게 됐습니다. 형식 오류는 배포 전에 걸러집니다.

## 3. JSON 파싱 개편

<table>
  <tr>
    <td width="50%" valign="top">

**문제**
- 서버 JSON을 SimpleJSON으로 키 하나씩 꺼내 손으로 바인딩
- 데이터 구조가 바뀔 때마다 파싱 코드를 고쳐야 하고, 중첩이 깊을수록 실수

</td>
    <td width="50%" valign="top">

**개선**
- Unity.Serialization.Json 기반 자동 직렬화로 전환
- 데이터 클래스에 필드만 추가하면 파싱 코드는 그대로
- 새 데이터 타입은 어댑터 1개 + 데이터 클래스 1개로 끝

</td>
  </tr>
</table>

**결과** · 필드 추가 때 파싱 코드를 고치지 않게 됐고, 메모리 사용량이 줄고 파싱 속도도 조금 빨라졌습니다 (3,000회 기준 1,200ms → 985ms).

<details>
<summary><b>코드 보기 · 수동 파싱에서 어댑터 기반 자동 직렬화로</b></summary>

```csharp
// --- Before: 필드마다 수동 파싱 ---
id = json["id"].AsInt;
name = json["name"].Value;
rewards = new List<int>();
foreach (var node in json["rewards"].AsArray)
    rewards.Add(node.Value.AsInt);
// 필드가 추가될 때마다 여기도 수정...
```

```csharp
// --- After: 어댑터 기반 자동 직렬화 (구조 예시) ---
// IJsonAdapter를 구현하면 리플렉션 기반으로 자동 바인딩
// 데이터 클래스에 필드만 추가하면 파싱 코드 수정 불필요
class EventDataAdapter : IJsonAdapter<EventDataModel>
{
    EventDataModel Deserialize(in JsonDeserializationContext<EventDataModel> context)
    {
        var view = context.SerializedValue.AsObjectView();
        var result = context.GetInstance();

        // 필드명과 JSON 키가 매칭되면 자동 처리
        // 중첩 구조, 배열, nullable 모두 어댑터가 처리
        context.ContinueVisitation(ref result, view);
        return result;
    }
}

// 데이터 클래스는 구조만 선언 — 파싱 로직 없음
class EventDataModel
{
    int id;
    string name;
    List<int> rewards;
    // 필드 추가 시 여기만 수정하면 자동 반영
}
```

</details>

## 4. 월드맵 드로우콜

<table>
  <tr>
    <td width="50%" valign="top">

**문제**
- 팝업과 이벤트 UI가 늘 때마다 드로우콜이 크게 증가
- 공통 리소스가 프리팹마다 중복 포함

</td>
    <td width="50%" valign="top">

**개선**
- 공통 UI 요소를 별도 Canvas로 분리하고 풀링
- 공통 스프라이트를 Atlas로 통합
- 기본 상태의 드로우콜 기준을 정해 유지

</td>
  </tr>
</table>

**결과** · batch 수 **170 초과 → 100~110** 유지, 메모리 사용량과 프레임 저하를 막았습니다.

## 5. 에디터 자동화

아트 담당자와 일하며 되풀이되던 작업을 에디터 도구로 줄였습니다.

- 폴더를 올리면 번들을 자동으로 만드는 에디터 도구
- Atlas 생성과 리소스 가공 자동화
- 자주 쓰는 UI 구조를 커스텀 Inspector 컴포넌트로 모듈화

## 6. 회전팡 방향 계산 (Burst & Job System)

회전팡(회전형 특수 블록)을 가장 효과적인 방향으로 쏘려면 **81칸 × 모든 각도**를 시뮬레이션해야 합니다. 회전팡이 여러 개면 한 프레임에 계산이 몰려, 일반 C# 루프로는 모바일에서 프레임이 떨어질 우려가 있었습니다.

```mermaid
flowchart LR
    g1_A["81칸 보드 상태"]:::in --> g1_B["UInt128 비트마스크<br/>비교를 비트 연산으로"]:::step
    g1_B --> g1_C["NativeArray<br/>GC 없는 메모리"]:::step
    g1_C --> g1_D["Burst 컴파일 Job<br/>각도 범위별 병렬 계산"]:::fast
    g1_D --> g1_E["점수가 가장 높은 범위의<br/>가운데 각도"]:::out

    classDef in fill:#F3F4F6,stroke:#9CA3AF,color:#111827
    classDef step fill:#E8F1FF,stroke:#3B82F6,color:#0B1F44
    classDef fast fill:#F3E8FF,stroke:#8B5CF6,color:#2E1065
    classDef out fill:#E7F8EE,stroke:#22A06B,color:#0B3D24
```

- **비트마스크**: 81칸 상태와 각도별 타격 범위를 직접 구현한 `UInt128` 구조체에 담아, 칸마다 타격 여부를 비트 하나로 판정
- **NativeContainer**: 턴마다 도는 연산에서 GC 스파이크가 생기지 않게 NativeArray 사용
- **Burst + Job System**: blittable struct만 써서 Burst로 컴파일하고, 각도 범위별 계산을 워커 스레드로 분산

**결과** · 회전팡이 여러 개 있어도 모바일에서 프레임을 안정적으로 유지했고, 오토플레이와 유저 편의 기능의 기반이 됐습니다.

<details>
<summary><b>코드 보기 · Burst + Job System 병렬 연산</b></summary>

```csharp
// --- Burst + Job System 병렬 연산 (구조 예시) ---
// Burst는 관리 타입(class 등)을 LLVM으로 변환할 수 없으므로
// blittable struct + NativeArray만 사용 → GC 할당 없음
[BurstCompile]
struct RotationScoreJob : IJobParallelFor
{
    // 읽기 전용: 보드 상태 (비트마스크), 각도별 충돌 결과
    [ReadOnly] public NativeArray<UInt128> boardState;
    [ReadOnly] public NativeArray<AngleRangeData> angleRanges;
    [ReadOnly] public NativeArray<int> priorityMap;

    // 쓰기: 각 범위별 점수 결과
    [WriteOnly] public NativeArray<int> scores;

    // 각도 범위 단위로 병렬 실행
    public void Execute(int rangeIndex)
    {
        var range = angleRanges[rangeIndex];
        int score = 0;

        // 해당 각도 범위에서 타격되는 셀들의 우선순위를 합산
        // UInt128 비트마스크로 타격 여부를 판정
        for (int cell = 0; cell < 81; cell++)
        {
            if (range.hitMask.GetBit(cell))
                score += priorityMap[cell];
        }

        scores[rangeIndex] = score;
    }
}
```

```csharp
// --- 메인 스레드 호출 흐름 (구조 예시) ---
var scores = new NativeArray<int>(rangeCount, Allocator.TempJob);

var job = new RotationScoreJob
{
    boardState = boardStateNative,
    angleRanges = angleRangesNative,
    priorityMap = priorityMapNative,
    scores = scores
};

// 워커 스레드에 분산 → Complete로 대기
job.Schedule(rangeCount, batchSize: 4).Complete();

// 최고 점수 범위의 중간 각도를 최적 각도로 결정
int bestRange = FindMaxIndex(scores);
float optimalAngle = (angleRanges[bestRange].start + angleRanges[bestRange].end) / 2f;

scores.Dispose();
```

</details>

## 7. 그 밖에

- **셔플 패턴 배치**: 셔플 때 단순 랜덤이 아니라, 한 번의 스왑으로 5개 일렬 매칭(회전팡)을 만들 수 있는 패턴이 놓이게 함. 가로와 세로 기준 12가지 패턴을 보드에 놓을 수 있는지 검증해 적용하고, 놓을 수 없으면 일반 셔플로 돌아감
- **스태틱 시트 로딩 정리**: 맵 데이터와 스태틱 시트에 중복으로 있던 데이터를 한곳으로 모아 중복 로딩을 없애고, 운영 중 데이터가 서로 어긋나는 문제를 줄임
