<div align="center">

# 퍼즐 오브젝트

**애니팡3 퍼즐 보드 위에서 블록과 함께 움직이는 장애물과 미션 오브젝트**

![Unity](https://img.shields.io/badge/Unity-000000?style=flat-square&logo=unity&logoColor=white)
![DOTween](https://img.shields.io/badge/DOTween-2D9D78?style=flat-square)
![Spine](https://img.shields.io/badge/Spine-FF6A00?style=flat-square)
![Object Pooling](https://img.shields.io/badge/Object%20Pooling-555555?style=flat-square)
![Editor Extension](https://img.shields.io/badge/Unity-Editor%20Extension-000000?style=flat-square&logo=unity&logoColor=white)

</div>

보드 위에서 발동하는 캐릭터 스킬은 [캐릭터 스킬](./character-skills.md)에 따로 정리했습니다.

## 컨베이어 벨트

<table>
  <tr>
    <td width="30%" align="center"><img src="./images/conveyor-belt.png" width="200"/></td>
    <td valign="top">

**턴마다 위에 있는 모든 오브젝트를 정해진 방향으로 한 칸씩 미는 바닥 오브젝트**

- 칸 번호로 좌표를 계산해 턴마다 이동, 보드 끝에 닿으면 사라졌다 반대편에서 다시 나오는 구조
- 사라지고 나오는 순간의 간섭을 막으려고 더미 오브젝트를 풀링
- 턴 처리를 이벤트 큐로 묶어 DOTween 이동 애니메이션과 게임 로직 동기화

</td>
  </tr>
</table>

## 먹물 문어

<table>
  <tr>
    <td width="30%" align="center"><img src="./images/ink-octopus.png" width="200"/></td>
    <td valign="top">

**주변이 터지거나 매칭되면 주변 9칸에 먹물을 퍼뜨리고 사라지는 장애물**

- 3×3 주변 탐색, 부서지는 순간 9칸에 먹물을 한꺼번에 생성
- 레이어 우선순위로 기존 오브젝트 위에도 먹물이 겹쳐 놓이게 함
- 여러 문어가 동시에 부서질 때 생성 타이밍 조절과 예외 처리

</td>
  </tr>
</table>

## 장식장

<table>
  <tr>
    <td width="30%" align="center"><img src="./images/display-cabinet.png" width="200"/></td>
    <td valign="top">

**안의 장애물을 모두 없애야 부서지는 여러 칸짜리 오브젝트**

- 그룹 번호로 여러 칸의 체력을 묶고, 안의 장애물이 모두 없어지면 그룹 전체 파괴
- DOTween 단계별 파괴 효과와 조건 달성 연출

</td>
  </tr>
</table>

## 나무 상자 리메이크

<table>
  <tr>
    <td width="30%" align="center"><img src="./images/box.png" width="200"/></td>
    <td valign="top">

**최대 3겹이던 바위 장애물을, 스킨을 바꿀 수 있고 최대 6겹까지 쌓이는 나무 상자로 리팩토링**

- 체력 3단계 → 최대 6단계, 겹이 늘며 생기는 충돌 처리 개선
- Spine 스킨으로 단계별 모습 변경, 파티클 연결
- 맵툴에 단계 설정 UI 추가, 값을 시트로 빼 기획자가 직접 설정

</td>
  </tr>
</table>

## 과자 감옥

<table>
  <tr>
    <td width="30%" align="center"><img src="./images/jail.png" width="200"/></td>
    <td valign="top">

**블록과 같은 칸에 있으면서 그 블록이 움직이지 못하게 막는 장애물**

- 블록 + 감옥 두 겹 상태 관리, 맞았을 때 겹마다 따로 처리
- 블록 이동을 막는 조건과 감옥이 없어지는 조건을 분리
- DOTween 감옥 강조와 제거 애니메이션

</td>
  </tr>
</table>

## 해류

**맵툴에서 정한 방향으로 블록의 흐름을 바꾸는 타일**

- 레벨 기획자가 **마우스를 끌어 흐름 방향을 정하는** 편집 도구를 에디터 확장으로 개발
- 방향 벡터로 블록 흐름을 계산하는 부분과 매칭 로직 분리
- 여러 흐름이 겹칠 때 오브젝트 충돌을 막는 예외 처리

## 물감 채우기

<table>
  <tr>
    <td width="30%" align="center"><img src="./images/paint.gif" width="220"/></td>
    <td valign="top">

**블록을 맞춰 보드의 정해진 영역을 물감으로 채워 나가는 미션 오브젝트**

- 상태 관리, 모양 결정, 그리기를 나눈 3계층 구조
- 8방향 이웃 탐색, 보드 가장자리에서 다른 줄로 넘어가지 않게 행, 열 검사
- 이웃 조합으로 **6가지 모양 × 4방향 회전 + 모서리**를 자동 결정
- 블록이 터지면 빈 칸으로 물감이 퍼지고, 주변 타일 모양을 다시 계산해 이어져 보이게 함
- 직선 방향뿐 아니라 회전팡을 쓰면 360도 방향으로 퍼짐

</td>
  </tr>
</table>

```mermaid
flowchart LR
    A["블록 파괴"]:::in --> B{"빈 칸인가?"}:::check
    B -->|"예"| C["새 물감 타일 생성"]:::step
    B -->|"아니오"| X["건너뜀"]:::skip
    C --> D["활성 타일 전체<br/>모양 다시 계산"]:::step
    D --> E["8방향 이웃 → 6가지 모양<br/>+ 회전 + 모서리"]:::out

    classDef in fill:#F3F4F6,stroke:#9CA3AF,color:#111827
    classDef check fill:#FFF4E5,stroke:#F59E0B,color:#3D2A00
    classDef step fill:#E8F1FF,stroke:#3B82F6,color:#0B1F44
    classDef out fill:#E7F8EE,stroke:#22A06B,color:#0B3D24
    classDef skip fill:#F3F4F6,stroke:#D1D5DB,color:#9CA3AF
```

<details>
<summary><b>코드 보기 · 8방향 이웃으로 타일 모양 정하기</b></summary>

새 타일이 생기면 자기뿐 아니라 **주변 타일의 모양도 바뀔 수 있어서**, 퍼질 때마다 활성 타일 전체를 다시 계산합니다.

```csharp
// --- 물감 퍼짐 흐름 (구조 예시) ---
bool hasNewTile = false;

foreach (int index in destroyedIndices)
{
    // 기존 보드나 장애물이 없는 빈 공간에만 확산 가능
    // +기타 예외 처리
    if (CanSpreadTo(index))
    {
        CreateNewTile(index);
        hasNewTile = true;
    }
}

if (!hasNewTile) return;

// 새 타일이 추가되면 모든 활성 타일의 형태를 재계산
// → 인접 관계가 바뀌었으므로 기존 타일도 형태가 달라질 수 있음
foreach (var tile in activeTiles)
{
    RecalculateShape(tile.Key);
}
```

```csharp
// --- 8방향 인접 탐색 → 형태 결정 (구조 예시) ---
// 상하좌우 4방향 연결 패턴의 조합은 2^4 = 16가지이지만,
// 회전 대칭을 고려하면 6가지 기본 형태로 축소됨.
// type 1~6: 끝점 / 곡선 / 직선 / T자 / 교차 / 고립(이웃 없음)
// rotation: 0 / 90 / 180 / 270
// cornerLT, cornerRT, cornerLB, cornerRB: 모서리 스프라이트 표시 여부
{
    // 8방향 인접 셀 중 같은 타입의 타일을 수집
    List<int> adjacentIndices = GetEightDirectionIndices(index);
    List<TileData> neighbors = new();

    foreach (int adj in adjacentIndices)
    {
        if (adj < 0 || adj >= BOARD_TOTAL) continue;
        if (_activeTiles.ContainsKey(adj))
            neighbors.Add(_activeTiles[adj]);
    }

    // 상하좌우 연결 상태로 기본 형태 + 회전각,
    // 대각선 4방향으로 모서리 스프라이트 on/off 결정
    var painter = new TileShapePainter();
    ShapeResult result = painter.DetermineShape(_activeTiles[index], neighbors);

    var renderer = GetTileRenderer(index);
    renderer.SetBaseSprite(result.type, result.rotation);
    renderer.SetCornerEdges(result.cornerLT, result.cornerRT,
                            result.cornerLB, result.cornerRB);
}
```

먹물 같은 새 타일 종류를 추가할 때도 `TileShapePainter`를 상속해 색과 스프라이트만 바꾸면 같은 로직을 다시 쓸 수 있었습니다.

</details>

## 오브젝트 미션화

**장애물로만 쓰이던 오브젝트를 미션 목표로도 쓸 수 있게 시스템화**

- 미션북 체력이 가득 차면 발동하는 상태 머신
- 그룹 번호로 미션북 하나가 보드 여러 곳의 오브젝트를 동시에 목표로 삼음, 위에 겹친 오브젝트 검사
- 나무 상자, 먹물 문어, 장식장, 과자 감옥에 미션 대상 속성을 붙여, **"나무 상자 10개 부수기"** 같은 미션을 기획자가 맵툴에서 설정
- 부서지면 미션 수를 세고, 달성 판정과 배경 효과로 알려 줌

## 보드 슬라이딩 버그 수정

**출시 초기부터 있던 보드의 슬라이딩 버그를 원인부터 고침**

- 원인: 블록 좌표 데이터와 코루틴 타이밍이 어긋남
- 퍼즐 엔진의 슬라이딩 과정을 따라가 구조적 원인을 찾음
- 수정: 보드 상태를 검사해 좌표를 다시 맞추는 로직 추가
