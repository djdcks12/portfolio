<div align="center">

# 게임 클라이언트 개발자 포트폴리오

Unity 클라이언트 개발 · 위메이드플레이 2021.08 ~

라이브 매치3 퍼즐 게임 **애니팡3**에서 이벤트와 퍼즐 기능을 만들고, 되풀이되는 일을 도구로 줄여 왔습니다.<br>
2026년에는 기획 · 일정 · 리소스 · 데이터 배포를 잇는 AI 도구를 만들었습니다.

서영찬 · [djdcks135@gmail.com](mailto:djdcks135@gmail.com)

![Unity](https://img.shields.io/badge/Unity-000000?style=flat-square&logo=unity&logoColor=white)
![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![UniRx](https://img.shields.io/badge/UniRx-6E40C9?style=flat-square)
![DOTween](https://img.shields.io/badge/DOTween-2D9D78?style=flat-square)
![Spine](https://img.shields.io/badge/Spine-FF6A00?style=flat-square)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=flat-square&logo=jenkins&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-5FA04E?style=flat-square&logo=nodedotjs&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-111111?style=flat-square&logo=modelcontextprotocol&logoColor=white)
![ML-Agents](https://img.shields.io/badge/ML--Agents-000000?style=flat-square&logo=unity&logoColor=white)

</div>

<table>
  <tr>
    <td align="center"><h2>18개</h2>제가 설계한 공용 기반을<br>쓰는 이벤트</td>
    <td align="center"><h2>10개</h2>2025년 제가 개발한<br>새 이벤트</td>
    <td align="center"><h2>3일 → 1일</h2>맵 데이터<br>배포 자동화</td>
    <td align="center"><h2>일주일 → 19분</h2>그림 한 장을<br>레이어 PSD 초안으로</td>
  </tr>
</table>

<table>
  <tr>
    <td align="center"><img src="./images/cloud-bridge.png" width="122"/><br><b>구름길을 건너라</b><br><sub>실시간 생존전 · 서버 연동</sub></td>
    <td align="center"><img src="./images/stadium.png" width="138"/><br><b>스타디움</b><br><sub>시즌 랭킹전</sub></td>
    <td align="center"><img src="./images/witch-attack1.png" width="172"/><br><b>마녀의 습격</b><br><sub>로그라이크 전투</sub></td>
    <td align="center"><img src="./images/card-collect2.png" width="169"/><br><b>카드 모으기</b><br><sub>9개 세트 컬렉션</sub></td>
  </tr>
</table>

## 2026 · AI로 바꾼 제작 과정

<table>
  <tr>
    <td width="33%" valign="top">

### [AI 제작 시스템](./ai-production-system.md)

이벤트를 기획해서 라이브에 내보내기까지 팀이 함께 쓰는 사내 도구. AI가 게임 코드와 기획 기록을 읽고 답하며, 배포할 데이터를 채움

- 팀 일정표, 기획 위키 (일정과 결정의 원본)
- 게임 코드를 읽는 AI (MCP)
- 리소스 배포, 데이터 셋팅 자동화

기획자 5명 · 기획 70개+ · **결정 1,500건+** 기록

</td>
    <td width="33%" valign="top">

### [psdMaker](./psdmaker.md)

AI가 그린 그림 한 장을 레이어가 나뉜 포토샵 파일 초안으로 바꾸는 웹 도구

- 가려진 부분까지 다시 그리기
- 빈 배경, 그림자 레이어
- AI가 스스로 점검하고 고침

손으로 **일주일** → 초안까지 **19분**

</td>
    <td width="33%" valign="top">

### [UNITY-ROSLYN-REPL](https://github.com/djdcks12/UNITY-ROSLYN-REPL)

실행 중인 유니티 게임에 고친 코드를 넣어 보고 되돌리는 도구 (공개)

- 유니티 전체를 다시 컴파일하지 않고 확인
- 플레이하던 상태 그대로 유지
- AI 에이전트도 같은 방법으로 검증

**오픈소스** 공개

</td>
  </tr>
</table>

## 애니팡3 개발 (2022 ~)

### [공용 이벤트 기반](./event-system.md)
이벤트마다 처음부터 만들던 것을, 같은 흐름은 공용으로 쓰고 규칙과 화면만 새로 만들게 바꿈
- 공통 이벤트 컨트롤러, MVC 팝업 구조, 기획 시트 표준화
- 데이터 연동 약 1주 + UI 약 1주로 나눠 동시에 진행
- 기반이 너무 커지는 문제를 겪고 설계 기준을 바꾼 과정까지

### [이벤트 콘텐츠](./content-development.md)
랭킹전 · 실시간 경쟁 · 컬렉션 · 로그라이크 · 캐릭터 대여 등 클라이언트 개발을 맡아 출시한 이벤트
- 서버 연동 상태 관리, 중도 이탈, 재접속, 기간 종료 처리
- 2025년 한 해 새 이벤트 10개 개발

### [퍼즐 오브젝트](./ingame-objects.md)
- 컨베이어 벨트, 먹물 문어, 물감 채우기 등 보드 오브젝트
- 장애물을 미션 목표로도 쓸 수 있게 시스템화, 기획자가 맵툴에서 설정

### [도구 개발과 오토플레이](./tools-development.md)
- 레벨 기획자 대신 스테이지를 반복 플레이하는 오토플레이
- Unity ML-Agents로 오토플레이를 따라 배우는 AI 실험 (세미나 발표로 상)
- 팀 일정표, 맵툴 개선

### [최적화와 자동화](./optimization.md)
- 팝업 로딩 지연 **0.5초** 제거, 월드맵 batch 수 **170+ → 100~110**
- 슬랙 버튼 하나로 맵 데이터 검사, 배포 (**3일 → 1일**)
- Burst + Job System으로 회전팡 방향 계산

## 함께 맡았던 프로젝트

| 프로젝트 | 맡은 일 |
| --- | --- |
| [애니팡](./anipang.md) | 입사 후 약 2년, 플랫폼 정책 대응 · 유저 문의 버그 수정 · 레거시 코드 문서화 |
| [아쿠아스토리](./aquastory.md) | 자체 엔진 장기 서비스 게임 유지보수, 플랫폼 대응 · UI와 오퍼 개선 |

## 그 밖의 활동

- 사내 개발 세미나 발표 3회, 세미나 상 (매치3 자동 플레이와 ML)
- 사내 AI 동호회 회장
