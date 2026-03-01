# 102호 투자 현황 대시보드

## 배포
- **Firebase Hosting** 사용: `firebase deploy --only hosting`
- 호스팅 URL: https://nooz-portfolio-dashboard.web.app
- `public/` 디렉토리가 배포 대상
- 코드 변경 후 git push만으로는 배포되지 않음 — 반드시 `firebase deploy` 실행 필요

## 프로젝트 구조
- 단일 HTML 앱: `public/index.html`
- Tailwind CSS (CDN), Chart.js 사용
- 빌드 과정 없음 — HTML 직접 수정 후 배포
