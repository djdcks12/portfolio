<div align="center">

# 도구 개발과 오토플레이

**게임 기능 외에, 레벨 기획자와 팀이 되풀이하던 일을 줄이려고 만든 도구**

![Unity Editor](https://img.shields.io/badge/Unity-Editor%20Extension-000000?style=flat-square&logo=unity&logoColor=white)
![ML-Agents](https://img.shields.io/badge/ML--Agents-Imitation%20Learning-000000?style=flat-square&logo=unity&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-5FA04E?style=flat-square&logo=nodedotjs&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Roslyn](https://img.shields.io/badge/Roslyn-512BD4?style=flat-square&logo=dotnet&logoColor=white)

</div>

**[오토플레이](#오토플레이)** · **[ML-Agents 실험](#ml-agents-모방-학습-실험)** · **[팀 일정표](#팀-일정표)** · **[맵툴 개선](#맵툴-개선)** · **[UNITY-ROSLYN-REPL](#unity-roslyn-repl)** · **[사내 개발 세미나](#사내-개발-세미나)**

## 오토플레이

> [!NOTE]
> **왜** · 레벨 기획자는 난이도를 확인하려고 같은 스테이지를 수십 번씩 직접 플레이하고 있었습니다.

게임에 대신 플레이하는 기능은 없었지만, 유저에게 둘 곳을 알려 주는 **힌트 기능**이 있었습니다. 힌트에서 둘 수 있는 수를 찾는 부분을 가져오고, 그중 어떤 수가 유리한지는 **칸마다 점수를 매겨** 고르게 했습니다.

```mermaid
flowchart LR
    g0_A["힌트 기능 재사용<br/>둘 수 있는 수 찾기"]:::step --> g0_B["칸마다 우선순위 점수<br/>블록 · 장애물 · 보드 타일"]:::step
    g0_B --> g0_C["효과 범위의 점수 합이<br/>가장 높은 수 선택"]:::step
    g0_C --> g0_D{{"클리어 또는<br/>턴 소진"}}:::check
    g0_D -->|"다음 수"| g0_A
    g0_D --> g0_E["결과 파일<br/>클리어 여부 · 턴 수"]:::out
    g0_S[("시트<br/>점수 기준")]:::data -.-> g0_B

    classDef step fill:#E8F1FF,stroke:#3B82F6,color:#0B1F44
    classDef check fill:#FFF4E5,stroke:#F59E0B,color:#3D2A00
    classDef out fill:#E7F8EE,stroke:#22A06B,color:#0B3D24
    classDef data fill:#F3F4F6,stroke:#9CA3AF,color:#111827
```

<table>
  <tr>
    <td width="50%" valign="top">

**만든 것**
- 보드 상태로 미션 목표, 특수 블록 생성, 매칭 범위를 함께 따지는 **우선순위 점수**로 둘 곳 판단
- 레벨 기획자가 직접 돌리는 **유니티 없이 도는 실행 프로그램**
- 스테이지 범위와 반복 횟수를 정하면 반복 플레이 후 결과 파일 저장
- 블록과 장애물 점수는 코드 수정 없이 **시트에서 조정**

</td>
    <td width="50%" valign="top">

**결과를 믿고 쓸 수 있게**
- 기획자는 클리어 여부, 평균 턴 수, 편차를 보고 난이도를 조정
- 블록이 나오는 순서를 고정해 **같은 조건에서 비교**하는 기능 제안
- 평균과 편차를 결과에 함께 남기는 기능을 **시험 버전**으로 제작

</td>
  </tr>
</table>

> 같은 점수는 유저가 쓰는 기능에도 다시 썼습니다. 회전팡을 가장 효과적인 방향으로 쏘는 계산입니다 → [최적화와 자동화](./optimization.md#6-회전팡-방향-계산-burst--job-system)

<details>
<summary><b>코드 보기 · 우선순위 점수로 둘 곳 고르기</b></summary>

#### 칸마다 우선순위 점수 매기기

한 가지 기준(예: 미션 목표만)으로는 복잡한 보드를 판단할 수 없어서, 여러 분류의 점수를 칸마다 더해 우선순위 맵을 만들었습니다.

```csharp
// --- 우선순위 계산 흐름 (구조 예시) ---

// 1단계: 제외할 칸, 0점 칸, 예외 보너스를 먼저 모음
foreach (var index in AllValidCells())
{
    CollectExceptions(index);        // 칠 수 없는 칸
    CollectZeroScoreTargets(index);  // 이미 목표를 채운 칸
    CollectCustomBonuses(index);     // 그 밖의 예외 처리
}

// 2단계: 분류별 점수 합산
foreach (var index in AllValidCells())
{
    int block    = CalcBlockScore(index);     // 블록 종류와 상태별 기본 점수
    int obstacle = CalcObstacleScore(index);  // 장애물 제거 우선순위
    int board    = CalcBoardScore(index);     // 보드 타일(얼음, 리본 등)

    // 하나라도 "제외"면 이 칸은 건너뜀
    if (IsExcluded(block, obstacle, board))
        continue;

    scoreMap[index] = block + obstacle + board;
}

// 3단계: 상황별 보너스를 더하고 음수는 0으로
foreach (var key in scoreMap.Keys.ToList())  // 순회 중에 값을 바꾸므로 키를 복사
{
    scoreMap[key] += customBonusMap.GetValueOrDefault(key, 0);
    scoreMap[key] = Math.Max(0, scoreMap[key]);
}
```

기본 점수로 판단할 수 없는 상황은 별도 규칙으로 나누고, 규칙의 조건과 점수는 시트 데이터로 관리해 코드 수정 없이 기준을 더하거나 조정할 수 있게 했습니다.

#### 우선순위 맵으로 둘 수 고르기

```csharp
// --- 둘 수 고르기 (구조 예시) ---
var priorityScoreMap = CalculateTotalScores();

// 1단계: 일반 매칭 — 패턴 × 전체 칸에서 가장 높은 점수 찾기
foreach (var pattern in matchPatterns)
{
    foreach (var cell in allValidCells)
    {
        if (!CanMatch(pattern, cell)) continue;  // 같은 색, 장애물 여부 등

        var matchedCells = GetMatchedCells(pattern, cell);

        // 패턴 기본 점수 (특수 블록이 만들어지면 높음)
        int score = GetPatternBaseScore(pattern);
        // 보드 상황에 따른 우선순위 점수
        score += priorityScoreMap.Score(matchedCells);

        if (score > bestResult.maxScore)
            bestResult = new Result(score, matchedCells);
    }
}

// 2단계: 특수 블록 — 효과 범위 안의 우선순위 합 비교
foreach (var specialBlock in allSpecialBlocks)
{
    var effectArea = CalcEffectArea(specialBlock);
    int score = priorityScoreMap.Score(effectArea);

    if (score > bestResult.maxScore)
        bestResult = new Result(score, specialBlock);
}
```

우선순위 맵을 만드는 부분과 둘 수를 고르는 부분을 나눠, 판단 기준과 매칭 로직을 따로 늘릴 수 있었습니다.

</details>

## ML-Agents 모방 학습 실험

오토플레이의 점수는 제가 정한 규칙이라, 점수로 정해 두지 않은 판단은 하지 못합니다. **오토플레이가 두는 수를 보고 배우는 AI를 Unity ML-Agents로 실험**했습니다.

<table>
  <tr>
    <td align="center"><b>Observation</b><br>칸마다 블록 종류,<br>점수, 미션 진행</td>
    <td align="center"><b>Action</b><br>지금 둘 수 있는 수만<br>남기고 하나 선택</td>
    <td align="center"><b>Demonstration</b><br>오토플레이가 둔 수를<br>녹화해 따라 배움</td>
    <td align="center"><b>Reward</b><br>미션 진행에 보상,<br>한 수마다 작은 벌점</td>
  </tr>
</table>

모방 학습, 모방과 보상을 함께 쓰는 학습, 보상만으로 하는 학습의 세 단계로 설계했고, **실제로 학습해 본 것은 1단계 모방 학습까지**입니다. 가능성은 봤지만 실무에 쓸 수준은 아니어서, 레벨 검증에는 규칙으로 만든 오토플레이를 남겼습니다.

## 팀 일정표

사내에 PM이 없어 일정은 말이나 시트로 공유했고, 일이 동시에 여러 개 돌면서 누가 무엇을 언제 하는지, 어디서 부딪히는지 알기 어려웠습니다.

- **Node.js + SQLite 간트 차트** 일정 도구, 담당자, 기간, 진행 상태로 관리
- 작업 사이의 순서를 선으로 이어 일정 충돌과 병목이 보이게 함
- 이후 기획 위키, 배포 도구와 이어지며 [AI 제작 시스템](./ai-production-system.md)의 출발점이 됨

## 맵툴 개선

레벨 기획자가 스테이지를 만드는 사내 도구를 맡아, 쌓여 있던 요청을 하나씩 고쳤습니다.

- 맵 데이터가 규칙에 맞는지 검사하는 기능(통계 타입 체크)과 맵별 통계 출력
- 여러 맵의 블록 색을 한 번에 바꾸는 기능
- 맵 데이터를 합칠 때 스테이지 순서가 지켜지도록 병합 순서 수정
- 저장 방식, 미션 설명 개선, 그 밖의 요청 기능과 버그 수정

## UNITY-ROSLYN-REPL

유니티는 코드를 고치면 다시 컴파일하느라 플레이하던 상태가 사라집니다. **실행 중인 게임에 고친 코드를 넣어 보고 언제든 되돌리는 도구**를 만들어 [공개했습니다](https://github.com/djdcks12/UNITY-ROSLYN-REPL).

```mermaid
flowchart LR
    g1_A["바꿀 함수의<br/>지금 코드 불러오기"]:::step --> g1_B["고친 코드로<br/>바꿔 끼우기"]:::step --> g1_C["보던 장면에서<br/>그대로 플레이"]:::step
    g1_C -->|"맞으면"| g1_D["파일에 반영"]:::ok
    g1_C -->|"아니면"| g1_E["되돌리기"]:::back

    classDef step fill:#E8F1FF,stroke:#3B82F6,color:#0B1F44
    classDef ok fill:#E7F8EE,stroke:#22A06B,color:#0B3D24
    classDef back fill:#FDECEC,stroke:#E5484D,color:#4A0F12
```

- **Roslyn**으로 입력한 C# 코드를 에디터 안에서 바로 컴파일해 실행하고, 실행 중인 객체를 들여다봄
- **Harmony**로 실행 중인 메서드 본문을 임시로 바꿔 끼움. 원래 코드를 불러와 고치고, 바뀐 부분을 비교해 볼 수 있음
- 맞으면 백업을 남기고 `.cs` 파일에 반영, 아니면 패치 단위로 되돌림. 에디터 전용이라 빌드에는 들어가지 않음
- OpenUPM 패키지로 배포
- AI 코딩 에이전트에게도 고친 메서드를 이 방법으로 실행 중인 게임에 넣어 확인하게 함

## 사내 개발 세미나

| 발표 | 내용 |
| --- | --- |
| **매치3 퍼즐 게임 자동 플레이 · 밸런싱 자동화와 ML 도전** | 위 오토플레이와 ML-Agents 실험 · **세미나 상** |
| Unity Sprite Atlas v2와 AssetBundle 연동 실험기 | Sprite Atlas v2를 실제로 적용하며 실험하고 검증한 결과 |
| 선형대수학으로 설명하는 트랜스포머 구조 | 개인적으로 공부한 AI 기초 개념 |
