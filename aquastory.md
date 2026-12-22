<div align="center">

# 아쿠아스토리

**10년 넘게 서비스된, 자체 엔진으로 만든 게임의 유지보수**

![Adobe Animate](https://img.shields.io/badge/Adobe%20Animate-UI%20%2F%20Popup-9A0000?style=flat-square)
![IntelliJ IDEA](https://img.shields.io/badge/IntelliJ%20IDEA-000000?style=flat-square&logo=intellijidea&logoColor=white)
![Kakao](https://img.shields.io/badge/Kakao-FFCD00?style=flat-square&logo=kakaotalk&logoColor=000000)

</div>

<table>
  <tr>
    <td width="50%" valign="top">

### 플랫폼 대응
- iOS, 안드로이드 마켓 정책 변경, 카카오 마이그레이션 대응
- 카카오, 구글 로그인 등 플랫폼 연동 유지보수
- 플랫폼 팀과 함께 서드파티 도구 적용

</td>
    <td width="50%" valign="top">

### 콘텐츠와 UI
- Adobe Animate로 UI와 팝업 직접 작업
- 무리 지어 다니는 물고기, 움직이는 장식 등 콘텐츠 기능 추가, 개선
- 반복해서 열리는 이벤트의 오퍼 화면 개선

</td>
  </tr>
</table>

## 작업 방식

자체 엔진이라 작업 과정도 달랐습니다.

```mermaid
flowchart LR
    A["Adobe Animate<br/>UI 연결"]:::step --> B["fla 저장<br/>swf로 내보내기"]:::step --> C["자체 도구로<br/>변환"]:::step --> D["IntelliJ IDEA<br/>실행 · 디버깅"]:::out

    classDef step fill:#E8F1FF,stroke:#3B82F6,color:#0B1F44
    classDef out fill:#E7F8EE,stroke:#22A06B,color:#0B3D24
```
