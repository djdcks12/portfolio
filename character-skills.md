<div align="center">

# 캐릭터 스킬

**칸마다 매긴 우선순위 점수로 가장 효과적인 위치를 골라 공격하는 캐릭터 고유 스킬**

![Unity](https://img.shields.io/badge/Unity-000000?style=flat-square&logo=unity&logoColor=white)
![Spine](https://img.shields.io/badge/Spine-FF6A00?style=flat-square)
![DOTween](https://img.shields.io/badge/DOTween-2D9D78?style=flat-square)
![Strategy Pattern](https://img.shields.io/badge/Strategy%20Pattern-0EA5E9?style=flat-square)
![State Machine](https://img.shields.io/badge/State%20Machine-555555?style=flat-square)

</div>

<table>
  <tr>
    <td align="center"><img src="./images/summon-wave.gif" width="260"/><br><b>바다의 신 블루</b><br><sub>세 줄 범위 공격</sub></td>
    <td align="center"><img src="./images/paint-attack.gif" width="240"/><br><b>천재 화가 애니</b><br><sub>한 줄의 블록 색 변경</sub></td>
    <td align="center"><img src="./images/moon-fairy.gif" width="250"/><br><b>달빛 요정 애니</b><br><sub>9칸 범위 연속 공격</sub></td>
  </tr>
</table>

## 바다의 신 블루

**시작할 때와 정해진 턴마다 세 줄 범위의 오브젝트를 한꺼번에 부수는 범위 스킬**

- 시작할 때 자동 발동과 턴 주기 재발동을 나눈 두 가지 발동 구조
- 우선순위 점수로 세 줄 안의 공격 대상을 걸러, 조건에 맞는 오브젝트만 제거
- Spine 애니메이션 + DOTween 효과 + 진동을 묶은 스킬 연출

## 천재 화가 애니

**보드의 블록 색 분포를 비교해, 블록을 가장 많이 바꿀 수 있는 줄의 색을 바꾸는 스킬**

- 보드 전체 블록 색 분포를 세고 줄 단위로 대상을 찾는 알고리즘
- 가장 적은 색을 기준으로 가장 많이 바꿀 수 있는 줄을 선택
- DOTween으로 블록 색이 차례로 바뀌는 연출

## 달빛 요정 애니

**9칸 범위를 두 번 공격하고, 정해진 턴마다 같은 범위의 우선순위가 높은 칸을 다시 공격하는 스킬**

- 3×3 범위 2회 연속 공격 후 턴 주기로 다시 발동하는 상태 머신
- 코루틴으로 블록이 다 내려온 뒤 같은 칸을 다시 공격
- 우선순위 점수로 9칸 범위에서 가장 좋은 공격 위치 탐색

## 스킬 범위 탐색

**후보 위치 가운데, 효과 범위 안의 우선순위 합이 가장 높은 곳을 찾는 공통 기능**

- 우선순위 점수로 후보를 거르고 범위 안의 점수를 합산
- 캐릭터마다 다른 범위(십자, 3×3 등)는 **전략 패턴**으로 분리해, 새 스킬은 범위만 새로 구현
- 점수가 같으면 무작위로 하나를 골라 한쪽에 치우치지 않게 함

```mermaid
flowchart LR
    P["보드 전체<br/>우선순위 점수"]:::in --> S
    C["스킬을 쓸 수 있는<br/>후보 위치"]:::in --> S
    subgraph PATTERN["IScanPattern · 범위만 바꿔 끼움"]
        direction TB
        P3["3성 · 한 칸"]:::pat
        P4["4성 · 십자 1-3-1"]:::pat
        P5["5성 · 3×3"]:::pat
    end
    PATTERN --> S{{"후보마다 범위 안<br/>점수 합산"}}:::core
    S --> O["최고 점수 위치<br/>동점이면 셔플"]:::out

    classDef in fill:#F3F4F6,stroke:#9CA3AF,color:#111827
    classDef pat fill:#FFF4E5,stroke:#F59E0B,color:#3D2A00
    classDef core fill:#E8F1FF,stroke:#3B82F6,color:#0B1F44
    classDef out fill:#E7F8EE,stroke:#22A06B,color:#0B3D24
```

<details>
<summary><b>코드 보기 · 우선순위 맵 범위 탐색과 전략 패턴</b></summary>

캐릭터마다 스킬 범위는 다르지만(십자, 3×3, 한 칸 등), "후보 좌표 중 우선순위가 가장 높은 위치를 찾는다"는 로직은 같습니다. 탐색은 고정하고 **범위 정의만 바꿔 끼울 수 있게** 전략 패턴을 썼습니다.

```csharp
// --- 전략 패턴: 범위 정의 분리 (구조 예시) ---
// 신규 스킬 추가 시 범위만 구현하면 탐색 로직은 재사용
interface IScanPattern
{
    // 기준점의 보드 위치를 받아, 경계를 고려한 유효 오프셋만 반환
    List<Vector2Int> GetOffsets(Vector2Int origin);
}

// 4성: 1-3-1 십자 — 보드 경계에서는 범위 밖 오프셋을 제외
class CrossPattern : IScanPattern
{
    static readonly Vector2Int[] _baseOffsets =
        { new(0, 0), new(0, -1), new(0, 1), new(-1, 0), new(1, 0) };

    public List<Vector2Int> GetOffsets(Vector2Int origin)
    {
        var result = new List<Vector2Int>();
        foreach (var offset in _baseOffsets)
        {
            var target = origin + offset;
            if (IsInBounds(target))  // 보드 범위 내인 오프셋만 포함
                result.Add(offset);
        }
        return result;
    }
}

// 5성: 3×3 영역 — 모서리에서는 최대 4칸, 변에서는 최대 6칸
class AreaPattern : IScanPattern
{
    // 동일한 경계 클리핑 로직, 기본 오프셋만 9칸으로 확장
}

// 3성: 1×1 단일
class SinglePattern : IScanPattern
{
    public List<Vector2Int> GetOffsets(Vector2Int origin) =>
        new() { Vector2Int.zero };
}
```

```csharp
// --- 탐색 알고리즘 (구조 예시) ---
// priorityMap: 보드 전체의 우선순위 점수 (미션 목표일수록 높음)
// candidates: 스킬 발동 가능한 후보 좌표
// pattern: 스킬별 범위 정의
{
    int bestScore = -1;
    List<Vector2Int> bestTargets = new();

    foreach (var candidate in candidates)
    {
        int score = 0;

        // GetOffsets가 이미 경계 밖 오프셋을 제외하고 반환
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

    // 동점 시 Fisher-Yates 셔플로 무작위 선택
    if (bestTargets.Count > 1)
        Shuffle(bestTargets);

    return bestTargets[0];
}
```

3성 · 4성 · 5성 스킬을 추가할 때 `IScanPattern` 구현체 하나만 만들면 탐색 로직은 그대로 다시 쓸 수 있었습니다.

</details>

## 3성 · 4성 전용 스킬

<table>
  <tr>
    <td align="center"><img src="./images/grade-3.gif" width="300"/><br><b>3성</b> · 한 칸</td>
    <td align="center"><img src="./images/grade-4.gif" width="300"/><br><b>4성</b> · 십자 1-3-1</td>
  </tr>
</table>

**5성 캐릭터에만 있던 스킬을 3성 · 4성까지 넓혀 등급별 전용 스킬 개발**

- 등급별 효과 범위: 5성 3×3, 4성 십자, 3성 한 칸
- 기존 우선순위 점수 기반 대상 선정 로직에 새 스킬 종류를 통합, 등급별 범위로 점수 합산
- 스킬 게이지, 발동 블록 수, 효과 범위 같은 밸런스 값을 데이터로 분리

## 캐릭터 등급 안내와 스킬 튜토리얼

<table>
  <tr>
    <td width="42%" align="center"><img src="./images/grade-info.jpg" width="145"/> <img src="./images/grade_tutorial.png" width="145"/></td>
    <td valign="top">

**3성 · 4성 스킬 도입에 맞춰 등급 체계와 스킬 사용법을 알려 주는 튜토리얼**

- 처음 높은 등급 캐릭터를 얻으면 자동으로 뜨는 진입 조건 관리(싱글턴)
- 3단계 튜토리얼과 서버 완료 보고, 특정 스테이지 도달 조건은 서버 스태틱 데이터로 설정
- 등급별 스킬 안내 영상(VideoPlayer), 영상 주소를 서버에서 받아 코드 수정 없이 교체
- 서버 플래그로 한 번만 노출, 캐릭터를 얻은 뒤 조건에 맞으면 다시 노출

</td>
  </tr>
</table>
