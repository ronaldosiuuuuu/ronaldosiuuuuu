<p align="center">
  <a href="https://ronaldosiuuuuu.github.io/Ater/">
    <img src="assets/header.png" width="100%" alt="ronaldosiuuuuu — 게임 「에테르」 개발">
  </a>
</p>

<p align="center">
  <a href="https://ronaldosiuuuuu.github.io/Ater/"><img src="https://img.shields.io/badge/Play-%EC%97%90%ED%85%8C%EB%A5%B4%20(AETHER)-5000FF?style=flat-square&logo=googlechrome&logoColor=white"></a>
  <a href="https://github.com/ronaldosiuuuuu/Ater"><img src="https://img.shields.io/badge/Repo-Ater-140716?style=flat-square&logo=github&logoColor=white"></a>
  <a href="https://github.com/ronaldosiuuuuu/Ater/blob/main/CHANGELOG.md"><img src="https://img.shields.io/badge/Version-5.2.0-28007F?style=flat-square"></a><br>
  <img src="https://img.shields.io/badge/JavaScript-Game-F7DF1E?style=flat-square&logo=javascript&logoColor=black">
  <img src="https://img.shields.io/badge/Canvas-2D-E34F26?style=flat-square&logo=html5&logoColor=white">
  <img src="https://img.shields.io/badge/CSS-UI-1572B6?style=flat-square&logo=css&logoColor=white">
  <img src="https://img.shields.io/badge/Python-Tests-3776AB?style=flat-square&logo=python&logoColor=white">
  <img src="https://img.shields.io/badge/Build-None-2F7D4F?style=flat-square">
  <img src="https://img.shields.io/badge/Multiplayer-P2P-0A66C2?style=flat-square&logo=webrtc&logoColor=white">
</p>

---

<details open>
<summary><b>🎮 Project</b></summary>

<table><tr>
<td width="260" align="center" valign="top"><a href="https://ronaldosiuuuuu.github.io/Ater/"><img src="https://raw.githubusercontent.com/ronaldosiuuuuu/Ater/main/docs/screens/01-title.jpg" width="240" alt="에테르 타이틀 화면"></a></td>
<td valign="top">

**에테르 (AETHER)** — [플레이](https://ronaldosiuuuuu.github.io/Ater/) · [저장소](https://github.com/ronaldosiuuuuu/Ater) · *2026 – 현재*  
<sub>맥스 세계관 IP 기반의 실시간 액션 아레나 게임. 현재 웹(PWA)으로 서비스 중이며, 모바일 앱 · 데스크톱 프로그램 출시를 목표로 개발하고 있습니다.</sub>

- **PvP · PvE 대전**: 플레이어블 캐릭터 134종, 1v1 ~ 5v5 팀전, 3v3 태그매치, 점령전, 레이드(보스 31종)
- **로그라이크**: 빌드 중심의 「등반」(시너지 38종)과 그리드 인벤토리 기반의 「떨어지는 나락」(유물 300종 · 35층)
- **카드 배틀**: 동시 턴제 덱 빌딩 모드 「유희」(카드 72종)
- **멀티플레이**: 호스트 권위 방식의 WebRTC P2P, 방 코드 · 초대 링크 매치메이킹

</td>
</tr></table>

</details>

<details>
<summary><b>🖼️ Screenshots</b></summary>

<table>
<tr>
<td align="center"><img src="https://raw.githubusercontent.com/ronaldosiuuuuu/Ater/main/docs/screens/10-home-pc.jpg" width="400" alt="홈"><br><sub>홈</sub></td>
<td align="center"><img src="https://raw.githubusercontent.com/ronaldosiuuuuu/Ater/main/docs/screens/03-battle-pc.jpg" width="400" alt="1대1 전투"><br><sub>1대1 전투</sub></td>
</tr>
<tr>
<td align="center"><img src="https://raw.githubusercontent.com/ronaldosiuuuuu/Ater/main/docs/screens/08-narak-pc.jpg" width="400" alt="떨어지는 나락"><br><sub>떨어지는 나락 · 상점과 가방</sub></td>
<td align="center"><img src="https://raw.githubusercontent.com/ronaldosiuuuuu/Ater/main/docs/screens/05-raid.jpg" width="400" alt="레이드"><br><sub>레이드</sub></td>
</tr>
</table>

</details>

<details>
<summary><b>🛠️ Tech Stack</b></summary>

- **클라이언트**: Vanilla JavaScript + Canvas 2D, HTML · CSS UI 레이어. 번들러 없는 zero-build 구조
- **시뮬레이션**: 렌더링과 분리된 시드 기반 결정론적 전투 로직
- **네트워크**: WebRTC DataChannel P2P(호스트 권위 방식)
- **오프라인**: Service Worker 기반 PWA
- **테스트 · CI**: Playwright(Python) E2E, Node.js 시뮬레이션 테스트, 해시 기반 회귀 테스트, GitHub Actions, Dependabot

</details>

<details>
<summary><b>🚀 Roadmap</b></summary>

- **현재**: 웹(PWA) 서비스 — 모바일 · 데스크톱 브라우저 지원
- **목표**: 모바일 앱(Android · iOS)과 데스크톱 프로그램(Windows · macOS) 패키징 및 스토어 배포

</details>

<details>
<summary><b>🗺️ Changelog</b></summary>

| 버전 | 주요 변경 사항 |
| :-- | :-- |
| **5.x** | 나락 콘텐츠 확장(유물 300종 · 고유 유물 · 상점) · 반응형 레이아웃 · 픽셀 아트 스타일 UI |
| **4.x** | UI 아키텍처 전면 리빌딩 · 신규 로그라이크 모드 「떨어지는 나락」 |
| **3.x** | 등반 관전자 NPC 시스템 「주시」 |
| **2.x** | 시너지 시스템 · 협동 등반 · 카드 배틀 모드 「유희」 |
| **1.x** | 코어 전투 · 태그매치 · 레이드 · 가챠 · P2P 멀티플레이 |

전체 내역은 [CHANGELOG](https://github.com/ronaldosiuuuuu/Ater/blob/main/CHANGELOG.md)에서 확인할 수 있습니다.

</details>

---

<p align="center">
  <sub>© 2026 ronaldosiuuuuu</sub>
</p>
