# Plan: Cloud Sot 랜딩 사이트 구현

**날짜:** 2026-07-24  
**상태:** completed  

## 목표
`code.html`, `DESIGN.md`, `screen.png`를 기준으로 구름솥(Cloud Sot) 단일 페이지 랜딩 사이트를 구현하고 로컬에서 서빙한다.

## 추천 결정 (치명적이지 않음 → 자동 진행)
- **스택:** 정적 HTML + Tailwind CDN + DESIGN.md 토큰 (이미 `code.html`에 정의됨). React/빌드 도구 불필요.
- **진입점:** `index.html` (브라우저 기본 진입). `code.html`은 원본 참고로 유지.
- **비주얼:** `screen.png` 레이아웃 + `DESIGN.md` 색/타이포/컴포넌트 규칙 우선.
- **카피:** 히어로 CTA는 목업에 맞춰 `메뉴 자세히 보러가기` / `네이버 예약 바로가기`로 정렬.
- **인터랙션:** 모바일 메뉴, 스무스 스크롤, 네비 스크롤 섀도, 뉴스레터 제출 피드백.

## 실행 스텝
1. [x] 본 플랜 적재 및 유효성 확인
2. [x] `index.html` 구현 (Hero / Philosophy / Menu / Events / Location / Footer)
3. [x] 모바일 메뉴·폼·스크롤 마이크로 인터랙션
4. [x] 로컬 HTTP 서버 기동 및 페이지 로드 확인
5. [x] 플랜 상태를 completed로 갱신

## 결과
- `index.html` — 완성 랜딩 페이지 (DESIGN 토큰 + screen 레이아웃)
- `plans/2026-07-24-cloud-sot-landing.md` — 본 플랜
- 로컬 서버: http://127.0.0.1:8080/ (포트 5173은 다른 앱 점유로 8080 사용)
