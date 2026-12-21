# 캐릭터 스킬

애니팡3에 등장하는 캐릭터의 고유 스킬입니다. 대부분 보드 칸마다 매긴 우선순위 점수로 공격할 곳을 고릅니다.

사용 기술: Unity, C#, Spine, DOTween, 전략 패턴

## 바다의 신 블루

시작할 때와 정해진 턴마다 세 줄 범위의 오브젝트를 한꺼번에 공격하는 스킬입니다.

- 시작할 때의 자동 발동과 턴 주기에 따른 재발동을 나눠, 두 가지 방식으로 발동하게 했습니다.
- 우선순위 점수로 세 줄 안에서 공격할 대상을 골라, 조건에 맞는 오브젝트만 없앴습니다.
- Spine 애니메이션, DOTween 효과, 진동을 묶어 스킬 연출을 만들었습니다.

<img src="./images/summon-wave.gif" alt="바다의 신 블루" width="500"/>

## 천재 화가 애니

보드의 색 분포를 비교해, 블록을 가장 많이 바꿀 수 있는 줄을 골라 그 줄의 블록 색을 바꾸는 스킬입니다.

- 보드 전체의 블록 색 분포를 세고 줄 단위로 대상을 찾는 알고리즘을 만들었습니다.
- 가장 적은 색을 기준으로, 가장 많이 바꿀 수 있는 줄을 고르게 했습니다.
- DOTween으로 블록 색이 차례로 바뀌는 연출을 만들었습니다.

<img src="./images/paint-attack.gif" alt="천재 화가 애니" width="500"/>

## 달빛 요정 애니

9칸 범위를 두 번 공격하고, 정해진 턴마다 같은 범위의 우선순위가 높은 칸을 다시 공격하는 스킬입니다.

- 3×3 범위를 두 번 이어서 공격한 뒤 턴 주기로 다시 발동하는 상태 머신을 만들었습니다.
- 코루틴으로 블록이 다 내려온 뒤에 같은 칸을 다시 공격하게 했습니다.
- 우선순위 점수로 9칸 범위에서 가장 좋은 공격 위치를 찾았습니다.

<img src="./images/moon-fairy.gif" alt="달빛 요정 애니" width="500"/>

## 스킬 범위 탐색

후보 위치 가운데, 효과 범위 안의 우선순위 합이 가장 높은 곳을 찾는 공통 기능입니다.

- 우선순위 점수로 후보를 거르고 범위 안의 점수를 더하는 구조를 만들었습니다.
- 캐릭터마다 다른 범위(십자, 3×3 등)는 전략 패턴으로 나눠, 새 스킬은 범위만 새로 만들면 되게 했습니다.
- 점수가 같으면 Fisher-Yates 셔플로 무작위로 골라 한쪽에 치우치지 않게 했습니다.

<img src="./images/skill-scan-system.png" alt="스킬 범위 탐색" width="250"/>

<details>
<summary><b>구조 보기: 우선순위 맵 범위 탐색과 전략 패턴</b></summary>

캐릭터마다 스킬 범위는 다르지만(십자, 3×3, 한 칸 등), "후보 좌표 중 우선순위가 가장 높은 위치를 찾는다"는 로직은 같습니다. 탐색은 고정하고 범위 정의만 바꿔 끼울 수 있게 전략 패턴을 썼습니다.

```csharp
// --- 전략 패턴: 범위 정의 분리 (구조 예시) ---
interface IScanPattern
{
    // 기준점의 보드 위치를 받아, 보드 안에 있는 오프셋만 반환
    List<Vector2Int> GetOffsets(Vector2Int origin);
}

// 4성: 1-3-1 십자 — 보드 경계 밖 오프셋은 제외
class CrossPattern : IScanPattern
{
    static readonly Vector2Int[] _baseOffsets =
        { (0,0), (0,-1),(0,1), (-1,0),(1,0) };

    List<Vector2Int> GetOffsets(Vector2Int origin)
    {
        var result = new List<Vector2Int>();
        foreach (var offset in _baseOffsets)
        {
            if (IsInBounds(origin + offset))
                result.Add(offset);
        }
        return result;
    }
}

// 5성: 3×3 영역 — 같은 경계 처리, 기본 오프셋만 9칸
class AreaPattern : IScanPattern { /* ... */ }

// 3성: 한 칸
class SinglePattern : IScanPattern
{
    List<Vector2Int> GetOffsets(Vector2Int origin) => new() { (0, 0) };
}
```

```csharp
// --- 탐색: 후보 → 범위 안 점수 합산 → 최고 점수 좌표 (구조 예시) ---
// priorityMap: 보드 전체의 우선순위 점수 (미션 목표일수록 높음)
// candidates: 스킬을 쓸 수 있는 후보 좌표
// pattern: 스킬별 범위
{
    int bestScore = -1;
    List<Vector2Int> bestTargets = new();

    foreach (var candidate in candidates)
    {
        int score = 0;
        foreach (var offset in pattern.GetOffsets(candidate))
        {
            var target = candidate + offset;
            score += priorityMap[target.y, target.x];
        }

        if (score > bestScore)
        {
            bestScore = score;
            bestTargets.Clear();
            bestTargets.Add(candidate);
        }
        else if (score == bestScore)
        {
            bestTargets.Add(candidate);
        }
    }

    // 점수가 같으면 Fisher-Yates 셔플로 무작위 선택
    if (bestTargets.Count > 1)
        Shuffle(bestTargets);

    return bestTargets[0];
}
```

이 구조 덕분에 3성, 4성, 5성 스킬을 추가할 때 `IScanPattern` 구현체 하나만 만들면 탐색 로직은 그대로 다시 쓸 수 있었습니다.

</details>

## 3성·4성 전용 스킬

5성 캐릭터에만 있던 스킬을 3성과 4성까지 넓혀, 등급별 전용 스킬을 만들었습니다.

- 등급마다 효과 범위를 나눴습니다. 5성은 3×3, 4성은 십자(1-3-1), 3성은 한 칸입니다.
- 기존 우선순위 점수로 대상을 고르는 로직에 새 스킬 종류를 넣고, 등급별 범위에 맞게 점수를 더하게 했습니다.
- 점수가 같은 대상 중에서는 Fisher-Yates 셔플로 고르고, 대상 관리는 최대 힙 우선순위 큐로 했습니다.
- 스킬 게이지, 발동에 필요한 블록 수, 효과 범위 같은 밸런스 값을 데이터로 분리했습니다.

<img src="./images/grade-3.gif" alt="3성 스킬" width="300"/> <img src="./images/grade-4.gif" alt="4성 스킬" width="300"/>

## 캐릭터 등급 안내와 스킬 튜토리얼

3성·4성 스킬을 도입하면서, 등급 체계와 스킬 쓰는 법을 알려 주는 튜토리얼을 만들었습니다.

- 처음 높은 등급 캐릭터를 얻으면 자동으로 뜨도록, 튜토리얼 진입 조건을 싱글턴으로 관리했습니다.
- 3단계 튜토리얼을 만들고 완료를 서버에 보고하게 했으며, 특정 스테이지에 닿으면 시작되도록 조건을 서버 스태틱 데이터로 정했습니다.
- 등급별(3성, 4성, 5성) 스킬 안내 영상을 VideoPlayer로 보여 주고, 영상 주소는 서버에서 받아 코드 수정 없이 바꿀 수 있게 했습니다.
- 서버 플래그로 한 번만 보이게 하고, 캐릭터를 얻은 뒤 조건에 맞으면 다시 보이게 했습니다.

<img src="./images/grade-info.jpg" alt="등급 안내" width="300"/> <img src="./images/grade_tutorial.png" alt="등급 튜토리얼" width="300"/>
