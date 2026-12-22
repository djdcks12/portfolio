<div align="center">

# 이벤트 콘텐츠

**애니팡3에서 클라이언트 개발을 맡아 출시한 이벤트**

![Unity](https://img.shields.io/badge/Unity-000000?style=flat-square&logo=unity&logoColor=white)
![UniRx](https://img.shields.io/badge/UniRx-6E40C9?style=flat-square)
![DOTween](https://img.shields.io/badge/DOTween-2D9D78?style=flat-square)
![Spine](https://img.shields.io/badge/Spine-FF6A00?style=flat-square)
![LoopListView2](https://img.shields.io/badge/LoopListView2-555555?style=flat-square)
![VideoPlayer](https://img.shields.io/badge/VideoPlayer-555555?style=flat-square)

</div>

> [!NOTE]
> 모두 출시된 콘텐츠입니다. 기획 · 아트 · 서버 개발은 각 담당자가 맡았고, 이벤트의 공통 구조는 [공용 이벤트 기반](./event-system.md)에 정리했습니다.

| 분류 | 이벤트 |
| --- | --- |
| [랭킹 · 경쟁](#랭킹--경쟁) | 스타디움 · 구름길을 건너라 · 만두 키우기 · 팡팡 레이싱 |
| [컬렉션 · 응모](#컬렉션--응모) | 카드 모으기 · 9주년 케이크 |
| [로그라이크 · 도전](#로그라이크--도전) | 마녀의 습격 · 마녀의 탑 리메이크 |
| [캐릭터 · 시스템](#캐릭터--시스템) | 캐릭터룸 리메이크 · 5성 캐릭터 대여 · 펫 |
| [플레이 보상](#플레이-보상) | 스테이지 플레이 보상 · 플레이 리스트 |

**공통으로 적용한 설계**
- **서버 주도 상태 관리**: 기간, 진입 조건, 보상 지급을 서버 데이터로 제어
- **MVC UI**: 컨트롤러는 모델 가공, 팝업은 UI 바인딩만
- **서버 설정으로 밸런싱**: 보상 수치, 확률, 교환 비용을 코드 수정 없이 조정
- **생명주기 처리**: 종료 후 정리, 다음 이벤트 전환, UniRx 일일 초기화 타이머

### 2025년 새 이벤트 10개 중 일부

| 이벤트 | 한 줄 소개 |
| --- | --- |
| 해피 케이크 파티 | 주문대로 재료를 골라 케이크를 만드는 이벤트 |
| 선택! 당신의 버튼! | 둘 중 하나를 고르는 질문 이벤트 |
| 신규 캐릭터 컬렉션 | 새 캐릭터를 모을 때마다 보상 |
| 행운티켓 응모 | 모은 티켓으로 상품에 응모 |

---

## 랭킹 · 경쟁

서버가 가진 랭킹 데이터와 클라이언트 상태 머신을 묶어, 중도 이탈 · 재접속 · 기간 종료 같은 라이브 상황을 처리했습니다.

### 스타디움 · 시즌 랭킹전

<table>
  <tr>
    <td width="30%" align="center"><img src="./images/stadium.png" width="200"/></td>
    <td valign="top">

**모든 스테이지를 깬 유저끼리 겨루는 엔드 콘텐츠**

**역할** · 클라이언트 전체 단독 설계 · 구현

- MVC 구조로 이벤트 전체 설계, 구현
- 서버 랭킹 API 연동과 점수 데이터 구조 설계
- 전용 월드맵과 인게임 UI, 기존 스테이지에 전용 턴 수와 난이도를 시트 데이터로 적용
- 시즌별 보상 지급, 시즌 전환 때 데이터 초기화와 지난 시즌 결과 보존

</td>
  </tr>
</table>

### 구름길을 건너라 · 실시간 생존전

<table>
  <tr>
    <td width="30%" align="center"><img src="./images/cloud-bridge.png" width="200"/></td>
    <td valign="top">

**매일 여러 유저가 매칭돼 7개 스테이지를 이어서 깨고, 끝까지 살아남은 유저끼리 보상을 나눔**

**역할** · 서버 연동과 진행 로직 (화면은 다른 클라이언트 개발자)

- 서버 데이터 기반 여러 유저 동시 진행과 탈락 처리
- 매칭 입장, 중도 이탈, 재도전, 다음 날로 이어지는 상태를 서버와 동기화
- 연출에 필요한 상태는 클라이언트 상태 머신으로 처리해 서버 호출 감소

</td>
  </tr>
</table>

### 만두 키우기 · 강화 랭킹전

<table>
  <tr>
    <td width="42%" align="center"><img src="./images/mandu1.png" width="145"/> <img src="./images/mandu2.png" width="145"/></td>
    <td valign="top">

**재료를 모아 만두를 20단계까지 강화하고 랭킹으로 겨룸**

**역할** · 서버 연동과 데이터 처리, 이벤트 컨트롤러 로직

- 확률 기반 강화 성공, 실패 판정, 단계별 Spine 애니메이션 분기
- 최고 단계 / 누적 점수 두 가지 랭킹 서버 연동, LoopListView2로 긴 목록 가상 스크롤
- 점수 구간 보상 + 최종 단계 이후 반복 보상
- 강화 성공, 실패 때 나오는 '좋아요' 파티클: 세 가지 크기, DOTween + 오브젝트 풀링
- 서버 API 6종(강화, 보상, 랭킹, 일일 보상 등) 콜백 체인 비동기 처리

</td>
  </tr>
</table>

### 팡팡 레이싱 · 30분 경쟁

<table>
  <tr>
    <td width="30%" align="center"><img src="./images/pangpangracing.png" width="200"/></td>
    <td valign="top">

**매일 30분 동안 특수 블록을 터뜨려 얻은 점수로 겨룸**

**역할** · 타이머와 점수 로직, 서버 동기화 (화면은 다른 클라이언트 개발자)

- UniRx 30분 제한 타이머, 앱 복귀, 네트워크 재접속 때도 정확한 종료 처리
- 특수 블록 제거 기반 전용 점수 로직
- 서버 시간 기준 일일 초기화, 중도 이탈, 재접속 때 상태 복원

</td>
  </tr>
</table>

## 컬렉션 · 응모

여러 경로에서 얻는 재화를 하나로 모으고, 얻고 → 쓰고 → 바꾸는 흐름이 다음 접속에도 이어지게 했습니다.

### 카드 모으기

<table>
  <tr>
    <td width="42%" align="center"><img src="./images/card-collect1.png" width="145"/> <img src="./images/card-collect2.png" width="145"/></td>
    <td valign="top">

**카드팩을 모아 9개 컬렉션 세트를 완성하는 이벤트**

**역할** · 클라이언트 전체 설계 · 구현

- 컨트롤러, 모델, 팝업 10종 이상(메인, 개봉, 컬렉션, 상점, 가이드)을 MVC로 설계, 구현
- 플레이, 낚시왕, 팡팡운동회 등 획득 경로 연결, 일반, 고급, 특수 팩과 매일 무료 팩
- 개봉 전 → 개봉 중 → 개봉 후 상태 머신 연출, Spine + DOTween 카드 궤적과 별 전환 효과
- 중복 카드 → 별 → 카드팩으로 바꾸는 순환 구조, 등급별 교환 비용은 서버 설정
- 세트마다 보상을 주고, 전체를 완료하면 코스튬과 아이템 지급
- UniRx 일일 초기화와 로컬 저장으로 상점 노출, 레드닷, 새 카드 표시 상태 유지

</td>
  </tr>
</table>

### 9주년 케이크

<table>
  <tr>
    <td width="42%" align="center"><img src="./images/anniversary1.png" width="145"/> <img src="./images/anniversary2.png" width="145"/></td>
    <td valign="top">

**케이크를 모아 실물 상품에 응모하거나 아이템 · 캐릭터로 교환하는 주년 이벤트**

**역할** · 클라이언트 전체 단독 설계 · 구현 (컨트롤러부터 팝업 6종까지), 핫픽스 대응

- 케이크 수집(플레이, 결제)과 일일 상한, 응모(현금, 가챠 2종), 교환(아이템, 캐릭터 4종) 서버 연동
- 교환 횟수 제한, 1회성 교환, 일일 교환 횟수 조건을 서버 데이터로 처리
- 종료 후 응모 기간 → 당첨 발표 기간으로 이어지는 노출, 1회성 자동 팝업

</td>
  </tr>
</table>

## 로그라이크 · 도전

난이도와 보상은 기획자가 시트에서 직접 조정하고, 무작위 요소(스테이지 추출, 능력 강화 선택지)는 정해진 목록 안에서 뽑아 밸런스를 잡을 수 있게 했습니다.

### 마녀의 습격

<table>
  <tr>
    <td width="42%" align="center"><img src="./images/witch-attack1.png" width="145"/> <img src="./images/witch-attack2.png" width="145"/></td>
    <td valign="top">

**퍼즐로 보스와 싸우는 로그라이크 전투, 플레이마다 패턴과 보상이 달라짐**

**역할** · 클라이언트 전체 (데이터, 화면, 인게임)

- 체력, 방어력, 공격력 전투 능력치 구조 설계, 몬스터별 밸런스를 시트로 조정
- 플레이마다 무작위로 나오는 능력 강화 선택지
- 매칭 수와 특수 블록에 따른 데미지를 턴제 전투에 연결, DOTween 전투 연출

</td>
  </tr>
</table>

### 마녀의 탑 리메이크

<table>
  <tr>
    <td width="30%" align="center"><img src="./images/witch-tower.png" width="160"/></td>
    <td valign="top">

**정해진 턴 안에 20개 스테이지를 이어서 깨는 도전 모드**

**역할** · 인게임

- 20개 스테이지 연속 플레이, 코루틴으로 다음 스테이지 자동 전환
- 시트의 스테이지 목록에서 조건에 맞는 스테이지를 무작위 추출
- 성공, 실패 판정과 DOTween 보상 연출

</td>
  </tr>
</table>

## 캐릭터 · 시스템

### 캐릭터룸 리메이크와 뽑기 대여

<table>
  <tr>
    <td width="42%" align="center"><img src="./images/character-room.png" width="145"/> <img src="./images/gacha-character.png" width="145"/></td>
    <td valign="top">

**뽑기 결과를 확인하고 일정 시간 빌려 써 볼 수 있는 기능과 새 캐릭터룸**

**역할** · 화면과 데이터 처리

- 캐릭터룸 메인 UI와 Spine 캐릭터 상호작용
- 캐릭터 정보, 캐릭터룸, 뽑기룸 관계를 시트 데이터로 연결, 목록과 상세 팝업
- 캐릭터 합성 효과 동기화, 뽑기 결과에 따른 대여 타이머

</td>
  </tr>
</table>

### 5성 캐릭터 대여

<table>
  <tr>
    <td width="42%" align="center"><img src="./images/rent-system1.png" width="145"/> <img src="./images/rent-system2.png" width="145"/></td>
    <td valign="top">

**가지고 있지 않은 5성 캐릭터를 일정 기간 빌려 쓰는 시스템과 이벤트**

**역할** · 클라이언트 전체 (화면, 데이터)

- 이벤트형과 매일 제공형이 함께 쓰는 싱글턴 대여 시스템
- UniRx 1초 단위 남은 시간 표시, 만료되면 코스튬 자동 복원
- 우선순위 대여 > 캐릭터 패스 > 보유 코스튬, 메인, 스킬 슬롯별 복원 분기
- 만료 → 즐겨찾기 해제 → 보유 최고 등급 장착 → 서버 동기화
- 홍보 영상(VideoPlayer) → 코스튬 선택 → 장착 확인, 영상 다운로드와 로컬 캐싱

</td>
  </tr>
</table>

### 펫

<table>
  <tr>
    <td width="30%" align="center"><img src="./images/pet-system.png" width="200"/></td>
    <td valign="top">

**펫이 배고픈 정도에 따라 주기적으로 보드 위 오브젝트를 부숨**

**역할** · 인게임 로직과 연출

- 턴마다 조건을 보는 상태 머신, 배고픔 수치로 발동 주기 조절
- 펫 상태에 따른 파괴 범위와 우선순위 대상 선정
- Spine 펫 애니메이션, DOTween 파괴 효과와 파티클

</td>
  </tr>
</table>

## 플레이 보상

### 스테이지 플레이 보상

<table>
  <tr>
    <td width="30%" align="center"><img src="./images/stage-clear-reward.png" width="200"/></td>
    <td valign="top">

**스테이지를 깰 때마다 게이지를 채우고, 목표에 닿으면 단계별 보상**

**역할** · 클라이언트 전체 설계 · 구현 (컨트롤러부터 UI까지)

- 처음 깬 스테이지인지와 인정 범위를 판별해 중복 방지
- DOTween 게이지, 숫자 애니메이션 동시 재생, 목표 달성 파티클
- 게이지 완성 → 서버 보상 요청 → 보상 팝업 → 게이지 초기화 비동기 흐름
- 월드맵 재진입 동기화, 업적 시스템과 연결해 중복 보상 방지

</td>
  </tr>
</table>

### 플레이 리스트

<table>
  <tr>
    <td width="30%" align="center"><img src="./images/playlist.png" width="200"/></td>
    <td valign="top">

**여러 단계의 미션을 깨고 보상을 받는 이벤트**

**역할** · 데이터 처리

- 단계별 미션을 시트로 설정하고 서버에서 검증
- 단계별 보상과 전체 완료 보상을 서버 API로 지급
- 미션 진행을 서버와 동기화하고 진행률 UI 바로 갱신

</td>
  </tr>
</table>

## 기존 이벤트 개선

새로 만드는 것 말고도 예전 이벤트를 고치며 내부 구조를 정리하고, 비슷한 이벤트가 같은 기준으로 움직이게 맞췄습니다.

- 팡팡운동회, 낚시왕, 디저트를 부탁해 등 경쟁 이벤트 로직과 UI 개선
- 출석부, 이벤트 스테이지, 풍선 파티, 이벤트 오퍼 등 일반 이벤트 개선
- 스타디움 개선과 버그 수정, 팡팡 레이싱 동시 운영 불가 버그 수정
- 구름길 버그 수정, 카드 모으기, 웹샵 유도 팝업 개선
- 연승 이벤트와 슈퍼 회전팡이 같은 기준으로 적용되도록 내부 구조 정리

<table>
  <tr>
    <td align="center"><img src="./images/competition-event1.png" width="200"/><br><sub>경쟁 이벤트 개선</sub></td>
    <td align="center"><img src="./images/competition-event2.png" width="200"/><br><sub>경쟁 이벤트 개선</sub></td>
    <td align="center"><img src="./images/event1.png" width="200"/><br><sub>일반 이벤트 개선</sub></td>
  </tr>
</table>
