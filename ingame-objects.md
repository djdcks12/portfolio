# 퍼즐 장애물과 오브젝트

애니팡3의 퍼즐 보드 위에서 블록과 함께 움직이는 오브젝트들입니다.

사용 기술: Unity, C#, DOTween, Spine, 오브젝트 풀링, Unity 에디터 확장

## 컨베이어 벨트

턴마다 위에 있는 모든 오브젝트를 정해진 방향으로 한 칸씩 미는 바닥 오브젝트입니다.

- 칸 번호로 좌표를 계산해 턴마다 오브젝트를 옮기고, 보드 끝에 닿으면 사라졌다가 반대편에서 다시 나오게 했습니다.
- 사라지고 나오는 순간 서로 간섭하지 않도록 더미 오브젝트를 풀링해 썼습니다.
- 턴 처리를 이벤트 큐로 묶어 DOTween 이동 애니메이션과 게임 로직이 어긋나지 않게 했습니다.

<img src="./images/conveyor-belt.png" alt="컨베이어 벨트" width="300"/>

## 먹물 문어

주변이 터지거나 매칭되면 주변 9칸에 먹물을 퍼뜨리고 사라지는 장애물입니다.

- 3×3 주변을 찾아, 부서지는 순간 9칸에 먹물을 한꺼번에 만들었습니다.
- 레이어 우선순위를 정해 기존 오브젝트 위에도 먹물이 겹쳐 놓이게 했습니다.
- 여러 문어가 동시에 부서질 때 먹물이 생기는 타이밍을 조절하고 예외를 처리했습니다.

<img src="./images/ink-octopus.png" alt="먹물 문어" width="300"/>

## 장식장

안에 있는 장애물을 모두 없애야 부서지는 여러 칸짜리 오브젝트입니다.

- 그룹 번호로 여러 칸의 체력을 묶고, 안의 장애물이 모두 없어지면 그룹 전체가 부서지게 했습니다.
- DOTween으로 단계별 파괴 효과와 조건 달성 연출을 만들었습니다.

<img src="./images/display-cabinet.png" alt="장식장" width="300"/>

## 나무 상자 (개편)

최대 3겹이던 바위를, 스킨을 바꿀 수 있고 최대 6겹까지 쌓이는 장애물로 다시 만들었습니다.

- 체력을 3단계에서 최대 6단계로 늘리고, 겹이 늘어나며 생기는 충돌 처리를 고쳤습니다.
- Spine 스킨으로 단계별 모습을 바꾸고 파티클을 연결했습니다.
- 맵툴에 단계 설정 UI를 넣고 값을 시트 데이터로 빼서, 기획자가 직접 정할 수 있게 했습니다.

<img src="./images/box.png" alt="나무 상자" width="300"/>

## 과자 감옥

블록과 같은 칸에 있으면서 그 블록이 움직이지 못하게 막는 장애물입니다.

- 블록과 감옥을 두 겹으로 나눠 상태를 관리하고, 맞았을 때 겹마다 따로 처리했습니다.
- 블록 이동을 막는 조건과 감옥이 없어지는 조건을 나눠 처리했습니다.
- DOTween으로 감옥 강조와 제거 애니메이션을 만들었습니다.

<img src="./images/jail.png" alt="과자 감옥" width="300"/>

## 해류

맵툴에서 정한 방향으로 블록의 흐름을 바꾸는 타일입니다.

- 레벨 기획자가 마우스를 끌어 흐름 방향을 정할 수 있는 편집 도구를 에디터 확장으로 만들었습니다.
- 방향 벡터로 블록 흐름을 계산하는 부분과 매칭 로직을 나눴습니다.
- 여러 흐름이 겹칠 때 오브젝트가 부딪히지 않게 예외를 처리했습니다.

## 물감 채우기

블록을 맞춰 보드의 정해진 영역을 물감으로 채워 나가는 미션 오브젝트입니다.

- 상태 관리, 모양 결정, 그리기를 세 층으로 나눠 설계했습니다.
- 8방향 이웃 타일을 찾고, 보드 가장자리에서 다른 줄로 넘어가지 않게 행과 열을 검사했습니다.
- 이웃 타일 조합에 따라 6가지 모양(끝점, 곡선, 직선, T자, 교차, 사방 연결)과 4방향 회전, 모서리 스프라이트를 자동으로 정하게 했습니다.
- 블록이 터지면 빈 칸으로 물감이 퍼지고, 퍼진 뒤 주변 타일 모양을 다시 계산해 이어져 보이게 했습니다.
- 직선 방향뿐 아니라 회전팡을 쓰면 360도 방향으로 퍼지게 했습니다.

<img src="./images/paint.gif" alt="물감 채우기" width="300"/>

<details>
<summary><b>구조 보기: 8방향 이웃으로 타일 모양 정하기</b></summary>

물감 타일은 이웃 타일이 있는지에 따라 모양이 달라져야 합니다. 새 타일이 생기면 자기뿐 아니라 주변 타일의 모양도 바뀔 수 있어서, 퍼질 때마다 활성 타일 전체를 다시 계산하게 했습니다.

```csharp
// --- 물감 퍼짐 흐름 (구조 예시) ---
bool hasNewTile = false;

foreach (int index in destroyedIndices)
{
    // 보드나 장애물이 없는 빈 칸에만 퍼질 수 있음 (+ 그 밖의 예외 처리)
    if (CanSpreadTo(index))
    {
        CreateNewTile(index);
        hasNewTile = true;
    }
}

if (!hasNewTile) return;

// 이웃 관계가 바뀌었으므로 기존 타일 모양도 다시 계산
foreach (var tile in activeTiles)
{
    RecalculateShape(tile.Key);
}
```

```csharp
// --- 8방향 이웃 → 모양 결정 (구조 예시) ---
// 상하좌우 연결 조합은 2^4 = 16가지지만, 회전을 고려하면 기본 모양 6가지로 줄어듦
// type 1~6: 끝점 / 직선 / 곡선 / T자 / 교차 / 사방 연결
// rotation: 0 / 90 / 180 / 270
// cornerLT, cornerRT, cornerLB, cornerRB: 모서리 스프라이트 표시 여부
{
    // 8방향 이웃 중 같은 종류의 타일을 모음
    List<int> adjacentIndices = GetEightDirectionIndices(index);
    List<TileData> neighbors = new();

    foreach (int adj in adjacentIndices)
    {
        if (adj < 0 || adj >= BOARD_TOTAL) continue;
        if (_activeTiles.ContainsKey(adj))
            neighbors.Add(_activeTiles[adj]);
    }

    // 상하좌우 연결 상태로 기본 모양과 회전을, 대각선으로 모서리를 결정
    var painter = new TileShapePainter();
    ShapeResult result = painter.DetermineShape(_activeTiles[index], neighbors);

    var renderer = GetTileRenderer(index);
    renderer.SetBaseSprite(result.type, result.rotation);
    renderer.SetCornerEdges(result.cornerLT, result.cornerRT,
                            result.cornerLB, result.cornerRB);
}
```

이 구조 덕분에 물감이 퍼질 때 타일이 자연스럽게 이어져 보였고, 먹물 같은 새 타일 종류를 추가할 때도 `TileShapePainter`를 상속해 색과 스프라이트만 바꾸면 같은 로직을 다시 쓸 수 있었습니다.

</details>

## 오브젝트 미션화

장애물로만 쓰이던 오브젝트를 미션 목표로도 쓸 수 있게 만들었습니다.

- 미션북의 체력이 가득 차면 발동하는 상태 머신으로 미션 오브젝트를 구현했습니다.
- 그룹 번호로 미션북 하나가 보드 여러 곳의 오브젝트를 동시에 목표로 삼게 하고, 위에 다른 오브젝트가 겹쳐 있는지도 검사했습니다.
- 나무 상자, 먹물 문어, 장식장, 과자 감옥 같은 기존 오브젝트에 미션 대상 속성을 붙여, "나무 상자 10개 부수기" 같은 미션을 기획자가 맵툴에서 정할 수 있게 했습니다.
- 오브젝트가 부서지면 미션 수를 세고, 달성 판정과 배경 효과로 알려 주게 했습니다.

## 보드 슬라이딩 버그 수정

출시 초기부터 있던 보드의 슬라이딩 버그를 원인부터 고쳤습니다.

- 블록 좌표 데이터와 코루틴 타이밍이 어긋나는 원인을 찾았습니다.
- 퍼즐 엔진의 슬라이딩 과정을 따라가 구조적인 원인을 확인하고, 보드 상태를 검사해 다시 맞추는 로직을 넣었습니다.
