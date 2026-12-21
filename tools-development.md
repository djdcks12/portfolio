# 도구 개발과 오토플레이

게임 기능 말고, 팀의 다른 파트가 되풀이하던 일을 줄이려고 만든 도구들입니다.

사용 기술: Unity 에디터 확장, Unity ML-Agents, Node.js, SQLite, Roslyn

## 팀 일정표

사내에 PM이 없어서, 팀 일정은 말로 공유하거나 시트로 관리했습니다. 업무가 많아지고 여러 일이 동시에 진행되면서 누가 무엇을 언제 하는지, 어디서 일정이 부딪히는지 알기 어려웠습니다.

**Node.js와 SQLite로, 작업 사이의 순서를 선으로 이어 보여 주는 간트 차트 일정 도구를 만들었습니다.** 이 일정표는 나중에 기획 위키, 배포 도구와 이어지면서 [AI 제작 시스템](./ai-production-system.md)의 출발점이 됐습니다.

## 맵툴 개선

레벨 기획자는 맵툴이라는 사내 도구로 스테이지를 만듭니다. 레벨 기획자들의 요청이 쌓여 있어서 이 도구를 맡아 하나씩 고쳤습니다.

- 맵 데이터가 맞는지 검사하는 통계 타입 체크와 통계 출력
- 여러 맵의 블록 색을 한 번에 바꾸는 기능
- 맵 데이터를 합칠 때 스테이지 순서가 지켜지도록 병합 순서 수정
- 저장 방식과 미션 설명 개선, 그 밖의 요청 기능과 버그 수정

맵 데이터를 모아 올리는 일은 따로 자동화했습니다([최적화와 자동화](./optimization.md)).

## 오토플레이

맵 데이터를 올리는 일이 줄어든 뒤에도, 레벨 기획자는 난이도를 확인하려고 같은 스테이지를 수십 번씩 직접 플레이하고 있었습니다.

게임에는 스테이지를 대신 플레이하는 기능이 없었지만, 가져다 쓸 만한 게 하나 있었습니다. 유저에게 어디를 맞추면 되는지 알려 주는 힌트 기능입니다. 힌트 위치를 찾는 부분을 가져오니 지금 둘 수 있는 수는 추릴 수 있었습니다. 그중 어떤 수가 스테이지를 깨는 데 유리한지는 따로 정해야 해서, 블록과 장애물에 점수를 매기고 한 수를 뒀을 때 영향을 받는 칸의 점수를 비교하는 방식을 설계했습니다.

**힌트로 둘 수 있는 수를 찾고, 점수가 가장 높은 수를 두는 오토플레이를 만들었습니다.** 레벨 기획자가 직접 돌릴 수 있도록 유니티를 켜지 않아도 되는 실행 프로그램으로 만들었습니다. 스테이지 범위와 반복 횟수를 정하면 빠르게 반복해 플레이하고, 클리어 여부와 턴 수를 파일로 남깁니다. 블록과 장애물의 점수는 코드를 고치지 않고 시트에서 바꿀 수 있게 했습니다.

기획자는 클리어 여부와 평균 턴 수, 플레이마다 턴 수가 달라지는 정도(편차)를 보고 난이도를 조정합니다. 이 값을 어떻게 잡아야 믿고 쓸 수 있을지 기획자와 함께 고민했고, 블록이 나오는 순서를 고정해 같은 조건에서 비교하는 기능과 평균과 편차를 결과에 함께 남기는 기능을 제안해 시험 버전으로 만들어 봤습니다.

<details>
<summary><b>구조 보기: 우선순위 점수로 둘 곳 고르기</b></summary>

#### 칸마다 우선순위 점수 매기기

한 가지 기준(예: 미션 목표만)으로는 복잡한 보드 상황을 판단할 수 없어서, 여러 분류의 점수를 칸마다 더해 우선순위 맵을 만들었습니다.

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
foreach (var key in scoreMap.Keys)
{
    scoreMap[key] += customBonusMap.GetValueOrDefault(key, 0);
    scoreMap[key] = Math.Max(0, scoreMap[key]);
}
```

기본 점수만으로는 판단할 수 없는 상황은 별도 규칙으로 나누고, 규칙의 조건과 점수는 시트 데이터로 관리했습니다. 덕분에 코드를 고치지 않고 판단 기준을 더하거나 조정할 수 있었습니다.

#### 우선순위 맵으로 둘 수 고르기

둘 수 있는 모든 매칭 패턴을 찾고, 효과가 미치는 칸들의 우선순위 합이 가장 높은 수를 고릅니다.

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

우선순위 맵을 만드는 부분과 둘 수를 고르는 부분을 나눠 두어서, 판단 기준과 매칭 로직을 따로 늘릴 수 있었습니다.

</details>

같은 점수는 유저가 쓰는 기능에도 다시 썼습니다. 회전팡의 방향을 대신 맞춰 쏘는 기능입니다([최적화와 자동화](./optimization.md)).

## AI가 배우면 더 잘 둘 수 있을까 (ML-Agents)

오토플레이의 점수는 제가 정한 규칙이라, 점수로 정해 두지 않은 판단은 하지 못합니다. AI가 직접 배우면 더 나은 수를 찾을지 궁금해서, **오토플레이가 두는 수를 보고 배우는 AI를 Unity ML-Agents로 실험했습니다.**

- 보여 주기: 칸마다 블록 종류와 점수, 미션 진행을 알려 줍니다.
- 고르게 하기: 지금 둘 수 있는 수만 주고 하나를 고르게 합니다.
- 따라 두게 하기: 오토플레이가 둔 수를 녹화해 따라 두게 합니다.
- 보상 주기: 미션이 진행되면 보상을, 한 수마다 작은 벌점을 줍니다.

먼저 오토플레이를 따라 두고, 다음에는 보상을 함께 쓰고, 마지막에는 보상만으로 배우는 세 단계로 설계했습니다. 실제로 학습해 본 것은 첫 단계인 모방 학습까지입니다. 가능성은 봤지만 실무에 쓸 수준은 아니어서, 레벨 기획에는 규칙으로 만든 오토플레이를 남겼습니다.

## UNITY-ROSLYN-REPL

유니티에서는 코드를 고치면 다시 컴파일하느라 플레이하던 상태가 사라집니다. **실행 중인 게임에 고친 코드를 넣어 보고 언제든 되돌리는 도구를 만들어, 누구나 쓸 수 있게 [공개했습니다](https://github.com/djdcks12/UNITY-ROSLYN-REPL).**

바꿀 함수의 지금 코드를 불러와 고친 코드로 바꿔 끼우고, 보던 장면에서 그대로 플레이해 확인한 뒤, 맞으면 파일에 쓰고 아니면 되돌립니다. AI 코딩 에이전트도 같은 방법으로 자기가 고친 코드를 확인하게 했습니다.

## 사내 개발 세미나

사내 개발 세미나에서 세 번 발표했고, 오토플레이와 ML-Agents 실험을 다룬 발표로 세미나 상을 받았습니다.

- 매치3 퍼즐 게임 자동 플레이: 밸런싱 자동화와 ML 도전
- Unity Sprite Atlas v2와 AssetBundle 연동 실험기: Sprite Atlas v2를 실제로 적용하며 실험하고 검증한 결과
- 선형대수학으로 설명하는 트랜스포머 구조: 개인적으로 공부한 AI 기초 개념
