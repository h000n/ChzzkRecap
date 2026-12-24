# ChzzkRecap

치지직(CHZZK) 연말결산 API 응답 JSON을 붙여넣으면 리포트 UI로 변환해 주는 정적 웹 페이지 모음입니다. GitHub Pages 배포에 맞춰 `index.html`과 각 페이지의 상단 네비게이션이 서로 연결되어 있으며, 처음 열었을 때는 빈 입력창만 표시됩니다.

## 포함된 파일 및 데이터 출처

| 파일명 | 설명 | 데이터 출처 |
| --- | --- | --- |
| `index.html` | **메인 허브 페이지** — 2025/2026 각 변환기 페이지로 이동 | - |
| `chzzkRecap.html` | **2025 시청 리포트** — 총 시청 시간, 통나무 파워, 채널 랭킹, 클립 통계 | `https://api.chzzk.naver.com/service/v1/year-end-users?year=2025` |
| `chzzk_recap_2026.html` | **2026 개인 학교생활기록부** — `recordFront`, `recordBack`, `award`, `badge` UI 변환 | `https://chzzk.naver.com/event/recap2026` (개발자 도구 Network → `recordFront` 포함 응답) |
| `chzzk_recap_2026_global.html` | **2026 전체 결산 & 스타강사** — `serviceTotal`, `academicScheduleList`, `starTeacherList` UI 변환 | `https://chzzk.naver.com/event/recap2026` (개발자 도구 Network → `serviceTotal` 포함 응답) |

## GitHub Pages 설정

1. 저장소의 **Settings → Pages**로 이동합니다.
2. **Source**를 `Deploy from a branch`, 브랜치를 `main` / `/ (root)`로 선택하고 저장합니다.
3. 배포 완료 후 `https://<username>.github.io/ChzzkRecap/`에서 모든 페이지가 연결되어 열립니다.

## 참고

- 입력한 JSON 데이터는 서버로 전송되지 않고 브라우저에서만 처리됩니다.
- 2026 페이지들은 Tailwind CSS CDN 및 Lucide Icons CDN을 사용합니다.
