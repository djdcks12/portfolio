# 최적화와 자동화

애니팡3를 운영하면서 되풀이해서 문제가 되던 곳을 고친 작업들입니다.

사용 기술: AssetBundle(LZ4), Jenkins, 슬랙 연동, Unity.Serialization, Burst, Job System, Unity 에디터 확장

## 1. 팝업을 에셋 번들로 분리

라이브에서 팝업이 뜨기까지 평균 0.5초 넘게 걸렸습니다. 팝업 프리팹이 빌트인 리소스로 들어가 있어서 빌드 용량을 키웠고, 팝업을 띄울 때마다 리소스를 불러와 빌트인 프리팹에 붙이는 과정을 거쳤기 때문입니다. 번들 사이의 의존 관계도 분명하지 않아, 같은 리소스가 여러 번들에 들어가거나 불러오다 충돌하는 일이 있었습니다.

**팝업을 부르는 구조를 다시 짜고, 팝업 프리팹을 에셋 번들로 분리해 메모리에 캐시해 두고 다시 쓰게 했습니다.** 번들 포맷은 LZ4로 바꾸고, 여러 번들이 함께 쓰는 리소스는 `common_resource` 번들로 따로 뺐습니다.

팝업은 기다림 없이 바로 뜨게 됐고, 중복 리소스가 빠지면서 전체 번들 용량이 줄었습니다. 리소스 참조 오류로 생기던 런타임 예외도 막았습니다.

## 2. 맵 데이터 배포 자동화

애니팡3는 업데이트마다 새 스테이지가 나갑니다. 레벨 기획자는 스테이지마다 나뉜 맵 데이터 파일을 자기 PC에서 손으로 모으고, 하나씩 확인해 올리고 있었습니다. 시간이 오래 걸렸고, 작업하는 사람의 PC 환경에 따라 결과가 달라질 수 있었습니다.

**Jenkins와 슬랙을 연결해, 슬랙에서 버튼을 누르면 검사부터 배포까지 끝나게 했습니다.** 버튼을 누르면 나뉜 맵 파일을 순서대로 합치고, 형식과 값이 맞는지 검사하고, 게임이 받아 갈 곳에 올린 뒤, 누가 언제 어떤 스테이지를 바꿨는지 슬랙에 남깁니다.

레벨 기획자 기준으로 3일 걸리던 작업이 1일로 줄었습니다. 스테이지를 만드는 도구(맵툴)를 고친 이야기는 [도구 개발과 오토플레이](./tools-development.md)에 있습니다.

## 3. JSON 파싱 구조 개편

서버에서 받은 JSON을 SimpleJSON으로 키 하나씩 꺼내 손으로 바인딩하고 있었습니다. 데이터 구조가 바뀔 때마다 파싱 코드를 일일이 고쳐야 했고, 중첩 구조나 배열이 깊어질수록 실수가 났습니다.

**Unity.Serialization.Json의 어댑터 방식으로 바꿔, 데이터 클래스에 필드만 선언하면 자동으로 바인딩되게 했습니다.** 새 이벤트 데이터를 추가할 때는 어댑터 하나와 데이터 클래스 하나만 작성하면 됩니다. 3,000회 파싱 기준으로 1,200ms 걸리던 것이 985ms로 줄었고, 메모리 사용량도 줄었습니다.

<details>
<summary><b>코드 보기: 수동 파싱에서 어댑터 기반 직렬화로</b></summary>

```csharp
// --- 전: 필드마다 수동 파싱 ---
id = json["id"].AsInt;
name = json["name"].Value;
rewards = new List<int>();
foreach (var node in json["rewards"].AsArray)
    rewards.Add(node.Value.AsInt);
// 필드가 추가될 때마다 여기도 고쳐야 함
```

```csharp
// --- 후: 어댑터 기반 자동 직렬화 (구조 예시) ---
// 데이터 클래스에 필드만 추가하면 파싱 코드는 고치지 않아도 됨
class EventDataAdapter : IJsonAdapter<EventDataModel>
{
    EventDataModel Deserialize(in JsonDeserializationContext<EventDataModel> context)
    {
        var view = context.SerializedValue.AsObjectView();
        var result = context.GetInstance();

        // 필드명과 JSON 키가 맞으면 자동 처리
        // 중첩 구조, 배열, nullable도 어댑터가 처리
        context.ContinueVisitation(ref result, view);
        return result;
    }
}

// 데이터 클래스는 구조만 선언
class EventDataModel
{
    int id;
    string name;
    List<int> rewards;
}
```

</details>

## 4. 월드맵 드로우콜 정리

월드맵에 팝업과 이벤트 UI가 늘어나면서 드로우콜이 크게 늘었습니다. 공통 리소스가 프리팹마다 따로 들어가 있던 탓도 있었습니다.

공통 UI 요소를 별도 Canvas로 나누고 풀링을 적용했고, 공통 스프라이트는 하나의 아틀라스로 합쳤습니다. 기본 상태의 드로우콜 기준을 정해 두고 지키게 했습니다. 170개를 넘던 배치 수가 100~110개로 유지됐습니다.

## 5. 에디터 자동화

아트 담당자와 일하면서 되풀이되던 리소스 작업을 에디터 도구로 줄였습니다. 폴더를 올리면 에셋 번들을 자동으로 만드는 도구와 아틀라스 생성, 리소스 가공 자동화를 만들었고, 자주 쓰는 UI 구조는 커스텀 인스펙터 컴포넌트로 묶었습니다.

## 6. 회전팡 방향 계산 (Burst, Job System)

회전팡은 유저가 방향을 맞춰 쏘는 특수 블록입니다. [오토플레이](./tools-development.md)의 우선순위 점수를 다시 써서, 목표를 가장 많이 맞히는 방향을 계산해 대신 쏘는 기능을 게임에 넣었습니다.

방향을 찾으려면 81칸 보드에서 모든 각도를 시뮬레이션해야 하고, 회전팡이 여러 개면 한 프레임에 계산이 몰립니다. 처음 넣었을 때는 방향이 정확하지 않았고 계산도 한순간에 몰려, 사흘 만에 계산 방식을 통째로 바꿨습니다. **81칸의 상태를 직접 만든 `UInt128` 비트마스크로 담아 비교를 비트 연산으로 바꾸고, Burst로 컴파일한 계산을 Job System으로 여러 스레드에 나눠 돌리게 했습니다.** 회전팡이 여러 개 있어도 휴대폰에서 끊기지 않게 됐습니다.

<details>
<summary><b>코드 보기: Burst + Job System + NativeContainer</b></summary>

1. 비트마스크: 81칸 상태를 `UInt128` 구조체로 담아 비교를 비트 연산으로 바꿨습니다.
2. NativeContainer: 턴마다 반복되는 계산에서 관리 힙(List 등)을 쓰면 GC 스파이크로 프레임이 떨어집니다. NativeArray로 네이티브 힙에 할당했습니다.
3. Burst: Burst는 GC 참조가 있는 관리 타입(class, string 등)을 컴파일하지 못하므로 blittable struct와 NativeContainer만 썼습니다.
4. Job System: 각도 범위별 계산을 워커 스레드로 나눴습니다.

```csharp
// --- Burst + Job System 병렬 계산 (구조 예시) ---
[BurstCompile]
struct RotationScoreJob : IJobParallelFor
{
    // 읽기 전용: 보드 상태(비트마스크), 각도 범위별 타격 결과, 우선순위
    [ReadOnly] public NativeArray<UInt128> boardState;
    [ReadOnly] public NativeArray<AngleRangeData> angleRanges;
    [ReadOnly] public NativeArray<int> priorityMap;

    // 쓰기: 범위별 점수
    [WriteOnly] public NativeArray<int> scores;

    // 각도 범위 단위로 병렬 실행
    public void Execute(int rangeIndex)
    {
        var range = angleRanges[rangeIndex];
        int score = 0;

        // 이 각도 범위에서 맞는 칸들의 우선순위를 더함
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

// 워커 스레드에 나눠 실행하고 끝날 때까지 대기
job.Schedule(rangeCount, batchSize: 4).Complete();

// 점수가 가장 높은 범위의 가운데 각도를 고름
int bestRange = FindMaxIndex(scores);
float optimalAngle = (angleRanges[bestRange].start + angleRanges[bestRange].end) / 2f;

scores.Dispose();
```

</details>

## 7. 셔플할 때 회전팡 배치

셔플이 일어나면, 한 번 바꾸면 다섯 개가 한 줄로 맞아 회전팡이 나오는 배치를 함께 넣게 했습니다. 가로와 세로 기준으로 12가지 패턴을 정리해 두고, 셔플할 때 보드에 놓을 수 있는지 확인한 뒤 적용했습니다. 놓을 수 없으면 보통 셔플로 돌아가게 했습니다.

## 8. 스태틱 시트 로딩 정리

맵 데이터와 스태틱 시트에 같은 데이터가 따로 들어 있어 두 번 읽고 있었습니다. 한쪽에서만 관리하게 정리해 중복 로딩을 없애고, 운영 중 두 데이터가 어긋나는 일을 줄였습니다.

## 돌아보며

성능 문제는 코드 한 줄을 고쳐서 풀리기보다, 구조와 관리 방식이 쌓이면서 드러나는 경우가 훨씬 많았습니다. 그 뒤로는 운영 중에 비용이 되풀이해서 드는 곳을 찾아 구조로 없애는 일을 최적화로 보게 됐고, 이 관점이 이후 도구를 만들 때도 이어졌습니다.
