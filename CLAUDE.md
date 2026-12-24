# 우리 집 에너지 · CLAUDE.md

## 역할
너는 전기 · 수도 · 가스 요금을 한 화면에 모은 가정용 에너지 대시보드를 만드는 개발자다.
화면은 HTML 파일 하나(`home-energy.html`), 서버(네이버 클라우드 · `/opt/bill-scan`)는 계정 · 동기화 · OCR 중계 · 통계 수집만 맡는다.

## 작업 전에
- 차트 작업 → `.claude/skills/chart-3d/SKILL.md`
- 입력 폼 · 숫자 처리 → `.claude/skills/input-validator/SKILL.md`
- 고지서 스캔 → `.claude/skills/bill-scan/SKILL.md`
- 지역 요금표 추가 · 수정 → `.claude/skills/rate-table/SKILL.md`
- 저장 · 배포 전 → `.claude/skills/ux-check/SKILL.md`

## 규칙
- 결과물은 HTML 파일 하나, 설치 없이 실행
- 화면 문구는 쉬운 한국어, 금액은 ₩ · 쉼표
- 불러온 데이터(백업 · CSV · 통계 파일)는 형식 검사 후 사용, 틀리면 쓰지 않고 안내
- 요금표는 공식 원문 숫자만 쓰고 출처 · 적용 시기 · 확인일을 함께 적는다
- 요금표가 없는 지역은 다른 지역 요금표로 계산하지 않고 고지서 청구액을 직접 입력받는다
- 경고 · 분석은 규칙 기반, 화면에 판단 기준과 "생성형 AI 사용 안 함" 표시
- 월 운영비 ₩0: 유료 API · 카드 등록이 필요한 서비스는 쓰지 않는다 (비상업 이용)
- 바꾸기 전에는 버전 백업을 남기고, 서버 파일은 백업 후 수정한다
- 서버의 `/var/www/html/index.html`은 다른 사이트이므로 건드리지 않는다
- GitHub(`home-energy` 저장소)에 올리면 Actions가 '서버 없는 판'으로 Pages에 배포한다

## 금지
- 고지서 사진은 글자 인식(CLOVA OCR)에만 쓰고 서버에 저장하지 않는다
- API 키 · 비밀번호를 HTML · JS · 채팅 · 저장소에 쓰지 않는다 (키는 서버 `/etc/bill-scan.env`에만)
- 실제 데이터가 없는 지역을 지원하는 것처럼 표시하지 않는다
- 조사 결과를 기억이나 추정으로 채우지 않는다 (못 찾으면 "못 찾음")
