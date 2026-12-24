# ⚡ 우리 집 에너지

전기 · 수도 · 가스 요금을 한 화면에 모은 가정용 에너지 대시보드입니다. (청년도약 부트캠프 프로젝트)

- **사이트 바로 열기:** https://ekdnls123.github.io/home-energy/ (`index.html`을 올리면 GitHub Actions가 자동으로 새로 배포해요)
- **액션 오프닝 보기:** https://ekdnls123.github.io/home-energy/action.html (발표 첫 화면용 6초 영상 효과 · 스페이스바나 클릭으로 다시 재생)
- 설치 없이 브라우저에서 바로 열리는 **HTML 파일 하나**로 동작해요.

## 주요 기능
- 통합 개요 · 항목별 상세 · 고지서 스캔 · 누진/예산/급증 경고 (규칙 기반, 생성형 AI 미사용)
- 전국 16개 시·도 · 256개 시·군·구 지역 선택과 지도, 우리 동네 실시간 날씨 (Open-Meteo)
- 지역별 공식 요금표로 수도 · 가스 요금 자동 계산 (출처 · 적용 시기 · 확인일 표시)
  - 요금표를 확인하지 못한 지역은 다른 지역 요금표로 계산하지 않고 고지서 금액을 직접 입력해요
- 엑셀 · 그림 보고서 · 백업/복원, 다크 모드, 휴대폰~큰 모니터 화면 대응

## GitHub Pages 판과 서버 판의 차이
| | GitHub Pages | 네이버 클라우드 서버 |
|---|---|---|
| 기록 저장 | 이 기기(브라우저)에만 | 서버 계정 · 여러 기기 동기화 |
| 고지서 인식 | 기기 안에서 인식 (Tesseract.js) | 네이버 CLOVA OCR |
| 공식 통계(KOSIS) 비교 | 없음 | 서버가 매달 수집 |

## 폴더
- `index.html`, `intro.mp4` — 사이트와 인트로 영상
- `action.html` — 발표 첫 화면용 액션 오프닝
- `우리집에너지_대시보드_발표_20분_*.pptx`, `우리집에너지_발표대본_20분_*.docx` — 20분 발표 PPT와 대본
- `CLAUDE.md` — AI가 작업 전에 읽는 프로젝트 규칙
- `.claude/skills/` — 반복 작업 매뉴얼 5개 (`chart-3d`, `input-validator`, `bill-scan`, `rate-table`, `ux-check`)
- `.github/workflows/pages.yml` — `index.html`, `intro.mp4`, `action.html`이 바뀌면 GitHub Pages로 자동 배포

## 올리지 않은 것
API 키 · 비밀번호 · 서버 설정 파일(`/etc/bill-scan.env`) · 사용자 데이터베이스는 이 저장소에 없어요.

## 데이터 출처
행정표준코드관리시스템 법정동코드 · 통계청 SGIS 행정구역 경계(공공누리 제1유형, admdongkor 가공 CC BY 4.0) · Open-Meteo(CC BY 4.0) · 각 지자체 · 도시가스사 공식 요금표
