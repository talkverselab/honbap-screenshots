# 혼술혼밥 (Honbap: Table for One) — 화면 캡처

앱 저장소: https://github.com/talkverselab/honbap (빌드 30, 2026-12-12)

| 폴더 | 기기 | 비고 |
|---|---|---|
| `android-phone/` | 안드로이드 폰 1080×2400 | 에뮬레이터(Pixel 6, API 35) |
| `android-tablet/` | 안드로이드 태블릿 2560×1600 가로 | 같은 에뮬레이터의 화면 크기를 바꿔 찍음 |
| `android-fold/` | 갤럭시 Z 폴드 펼친 안쪽 화면 1812×2176, 밀도 420 | 화면 크기만 흉내 낸 것(접힘·힌지 정보는 없음) |
| `android-fold-wide/` | 위와 같고 밀도 360(화면 크기 설정 "작게") | 넓은 화면 배치 기준 720dp 를 넘는 경우 |
| `ios-iphone/` | iPhone 17 Pro Max | 시뮬레이터 |
| `ios-ipad/` | iPad Pro 13형 (M5) | 시뮬레이터 |
| `ios-fold-standin-ipadmini/` | iPad mini — **접는 아이폰 대신** | 접는 아이폰은 시뮬레이터가 없어 크기가 가장 가까운 기기로 대신함 |

파일 이름: 01 온보딩 · 02 역할 선택 · 03 찾기(지도+목록) · 04 가게 상세(안드로이드만) · 05 AI 추천 · 06 내 기록장 · 07 사장님 · 08 찾기(영어).

넓은 화면(720dp 이상)에서는 아래 탭이 왼쪽 레일로 바뀌고 지도와 목록이 나란히 놓인다(`lib/util/layout.dart`).
