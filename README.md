# 인천공항 여객기 운항 현황 앱

## Render 배포
- Build Command: `npm install`
- Start Command: `npm start`
- 환경변수: `DATA_GO_KR_SERVICE_KEY`, `APP_ACCESS_CODE`, `NODE_ENV=production` (선택: `PAX_FLT_SCHED_SERVICE_KEY`)
- 헬스 확인 주소: `/health`

## 보안
실제 공공데이터 인증키와 직원 공용 비밀번호는 GitHub에 올리지 마세요. Render 대시보드의 Environment에만 입력하세요.

## 중요
현재 API 파라미터 및 응답 구조는 실제 서비스키로 배포 후 반드시 검증해야 합니다. 이 프로젝트는 배포·실 API 연결·APK 빌드가 완료된 상태가 아닙니다.


정기운항편 메뉴는 `PAX_FLT_SCHED_SERVICE_KEY`를 사용하며, 미설정 시 기존 `DATA_GO_KR_SERVICE_KEY`를 재사용합니다. 정기운항편 API는 실시간 운항현황과 별도 데이터입니다.


## 세계 항공노선 지도
- 기존 실시간 운항 API 및 PaxFltSched 서버 프록시를 재사용합니다.
- `public/airport-catalog.json`은 IATA 공항 코드와 좌표 연결용 참조 데이터입니다.
- 지도는 Leaflet 및 CARTO 다크 타일을 사용하므로 지도 화면을 보려면 인터넷 연결이 필요합니다.
- 노선 선은 취항/운항 관계를 나타내며 항공기의 실시간 위치를 나타내지 않습니다.
- 인증키와 로그인 설정은 변경하지 않습니다.
