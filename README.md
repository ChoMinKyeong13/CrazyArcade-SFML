<div align="center">

<img src="docs/images/title.jpg" width="80%">

# 💧 CrazyArcade-SFML

**C++ / SFML로 만든 2인용 물풍선 대전 게임**

![C++](https://img.shields.io/badge/C++17-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![SFML](https://img.shields.io/badge/SFML-3.1-8CC445?style=for-the-badge&logo=sfml&logoColor=white)
![Visual Studio](https://img.shields.io/badge/Visual%20Studio-2022-5C2D91?style=for-the-badge&logo=visualstudio&logoColor=white)
![Team](https://img.shields.io/badge/팀_프로젝트-5인_·_2주-334155?style=for-the-badge)
![Role](https://img.shields.io/badge/담당-부팀장_·_플레이어-0EA5E9?style=for-the-badge)

</div>

<br>

## 🎮 플레이

| 캐릭터 선택 | 게임 플레이 | 결과 |
|:---:|:---:|:---:|
| <img src="docs/images/select.gif" width="260"> | <img src="docs/images/gameplay.gif" width="260"> | <img src="docs/images/result.png" width="260"> |

- 1P / 2P가 **한 키보드로 동시에** 플레이
- 물풍선을 설치해 블록을 부수고 상대를 물방울에 가두면 승리
- 아이템: 물풍선 개수 ↑ · 물줄기 길이 ↑ · 속도 ↑ · 바늘(물방울 탈출)
- 맵 요소: 부서지는 블록 · **밀 수 있는 상자** · 숨을 수 있는 수풀

<br>

## 👥 팀 구성 및 역할 분담

5명이 **파일(모듈) 단위로 파트를 나눠** 병렬 개발하고, `Game`에서 통합했습니다.

```mermaid
flowchart TB
    G["E · Game<br>게임 진행 · 화면 전환"]
    G --> T["A · TileMap / TileArt<br>맵 · 블록"]
    G --> P["⭐ B · Player<br>플레이어 (조민경 · 부팀장)"]
    G --> W["C · WaterBalloon<br>물풍선 · 폭발"]
    G --> I["D · Item / UI<br>아이템 · UI"]
    P -. "타일 조회 · 상자 밀기" .-> T
    P -. "콜백: 풍선 위치?" .-> W
    style P fill:#0ea5e9,color:#fff,stroke:#0369a1
```

| 파트 | 내용 | 주요 파일 |
|---|---|---|
| A | 맵 · 블록 | `TileMap`, `TileArt` |
| **B ⭐** | **플레이어 (조민경 · 부팀장)** | **`Player`** |
| C | 물풍선 · 폭발 | `WaterBalloon` |
| D | 아이템 · UI | `Item`, `UI` |
| E | 게임 진행 · 화면 전환 | `Game` |

<br>

## 🙋‍♀️ 내 역할 — 플레이어 파트 (`Player.h / Player.cpp`)

### 플레이어 상태

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Moving : 방향키 입력 & 다음 타일 통과 가능
    Moving --> Idle : progress ≥ 1 (타일 도착)
    Idle --> Trapped : 물줄기에 맞음
    Moving --> Trapped : 물줄기에 맞음
    Trapped --> Idle : 바늘 사용
    Trapped --> Bursting : 5초 경과 / 상대 플레이어 접촉
    Bursting --> Dead : 0.35초 터짐 연출
    Dead --> [*]
```

### 🔧 핵심 구현

<details open>
<summary><b>1. 타일 기반 이동 + 보간 렌더링</b></summary>
<br>

게임 로직은 **정수 타일 좌표**(`row`, `col`)로만 판단하고, 화면에는 현재 타일 → 목표 타일 사이를
`progress`(0→1)로 **선형 보간한 위치**를 그립니다. 충돌 판정은 단순하게, 움직임은 부드럽게 분리했습니다.

```cpp
// 로직: 한 칸 이동이 끝나야 다음 입력을 받음
player.progress += player.speed * deltaTime;
if (player.progress >= 1.f) {
    player.row = player.targetRow;
    player.col = player.targetCol;
    player.moving = false;
}

// 렌더: 타일 사이를 보간
renderRow += (player.targetRow - player.row) * player.progress;
renderCol += (player.targetCol - player.col) * player.progress;
```
`deltaTime` 기반이라 프레임레이트가 달라도 이동 속도가 일정합니다.
</details>

<details>
<summary><b>2. 이동 가능 판정 · 상자 밀기</b></summary>
<br>

다음 타일이 `Empty` / `HideableBush`면 이동, `PushableCrate`면 **상자 뒤 칸**까지 확인해 밀 수 있을 때만 이동합니다.
물풍선 · 다른 플레이어 위치는 다른 파트의 데이터라서, `std::function` **콜백으로 주입**받아 모듈 간 의존을 줄였습니다.

```cpp
void updatePlayer(Player& player, TileMap& map, float deltaTime,
                  const std::function<bool(sf::Vector2i)>& isBalloonAt = {},
                  const std::function<bool(sf::Vector2i)>& isPlayerAt  = {});
```

키를 누르고 있는 동안 상자가 연속으로 밀려 나가는 문제는 `cratePushLocked` 플래그로 막았습니다.
→ **키를 한 번 뗐다 눌러야** 다음 상자를 밀 수 있음
</details>

<details>
<summary><b>3. 1P / 2P 동시 조작</b></summary>
<br>

플레이어마다 키를 `sf::Keyboard::Scancode`로 따로 바인딩하고, 이벤트가 아닌 `isKeyPressed` **폴링**으로 읽어
두 사람이 동시에 키를 눌러도 서로의 입력을 막지 않습니다. 스캔코드라서 키보드 언어 배열과 무관하게 같은 물리 키로 동작합니다.
</details>

<details>
<summary><b>4. 방향별 걷기 애니메이션 · 갇힘 연출</b></summary>
<br>

- 스프라이트 시트에서 **행 = 방향, 열 = 프레임(4장)** 으로 잘라 `animSpeed`(0.12s)마다 프레임 전환
- 물방울에 갇히면 5초 타이머 동안 흔들림 · 맥동 애니메이션, **남은 시간이 70% · 88%를 넘으면 점점 빨라지게** 해 터질 타이밍을 시각적으로 경고
</details>

<details>
<summary><b>5. 같은 캐릭터를 골라도 구분되게 — HSV 팔레트 교체</b></summary>
<br>

2P가 1P와 같은 캐릭터를 고르면 구분이 안 됩니다. 별도 이미지를 만들지 않고,
로드한 텍스처를 픽셀 단위로 **RGB → HSV 변환 후 색상(Hue)만 교체**해 2P 전용 색으로 바꿨습니다.
(투명 픽셀 · 무채색 픽셀은 유지)
</details>

<br>

## ▶️ 실행 방법

1. SFML 3.1을 `C:\SFML-3.1.0`에 설치 (경로가 다르면 프로젝트 속성의 include/lib 경로 수정)
2. `CrazyArcade.sln` 열고 **x64 / Debug**로 빌드
3. `C:\SFML-3.1.0\bin`의 `sfml-*-d-3.dll`을 실행 파일 폴더에 복사 후 실행

<br>

## 💭 배운 점

- 5명이 동시에 작업하려면 **모듈 경계와 인터페이스를 먼저 정하는 것**이 가장 중요했습니다. 플레이어가 물풍선 코드를 직접 알지 않도록 콜백으로 받은 것이 통합 단계에서 충돌을 줄였습니다.
- **"판단은 정수 타일, 표현은 보간"** 으로 나누니 충돌 버그는 줄고 움직임은 자연스러워졌습니다. 상태를 어디서 판단하고 어디서 보여 줄지 분리하는 습관을 얻었습니다.
