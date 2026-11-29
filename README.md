# 한상 HK

홍콩 식당 안내 안드로이드 앱입니다. 한식을 중심으로 일식·중식까지 **2,049곳**(한식 177, 일식 351, 중식 1,521)을 담았고,
**한국어 · English · 繁體中文 · 日本語** 네 언어로 쓸 수 있습니다.

## 다운로드

**[APK 내려받기 (hansang-hk-1.1.0.apk, 27.3MB)](https://github.com/jbh99/hansang-hk/releases/latest/download/hansang-hk-1.1.0.apk)**

- Android 7.0 이상. 모든 릴리스는 [Releases](https://github.com/jbh99/hansang-hk/releases)에 있습니다.
- 설치: 휴대폰에서 받은 파일을 열고, "출처를 알 수 없는 앱 설치"를 허용하면 설치됩니다.
- Play 스토어 앱이 아니라 디버그 서명으로 만든 시험판입니다. 같은 이름의 앱을 다른 서명으로 설치해 둔 경우에는 먼저 지우고 설치하세요.

## 화면

| 홈 | 한식 목록 | 실제 사진이 있는 식당 |
| --- | --- | --- |
| <img src="screenshots/01-home.jpg" width="240"> | <img src="screenshots/02-list-korean.jpg" width="240"> | <img src="screenshots/03-real-photos.jpg" width="240"> |
| **식당 상세** | **중식 목록** | **지도** |
| <img src="screenshots/04-detail.jpg" width="240"> | <img src="screenshots/05-list-chinese.jpg" width="240"> | <img src="screenshots/06-map.jpg" width="240"> |
| **지도 핀과 식당 카드** | **평가 남기기** | **MY** |
| <img src="screenshots/07-map-pin.jpg" width="240"> | <img src="screenshots/08-review.jpg" width="240"> | <img src="screenshots/09-my.jpg" width="240"> |
| **English** | **日本語** | **사진 크게 보기** |
| <img src="screenshots/10-english.jpg" width="240"> | <img src="screenshots/11-japanese.jpg" width="240"> | <img src="screenshots/12-photo-viewer.jpg" width="240"> |
| **한국어 역·동네 이름** | **지하철 출구 번호** | **영업허가와 출구** |
| <img src="screenshots/13-map-korean.jpg" width="240"> | <img src="screenshots/14-map-exits.jpg" width="240"> | <img src="screenshots/15-licence.jpg" width="240"> |

## 1.1.0에서 바뀐 것

- **정부 영업허가**: 1,122곳에 홍콩 식품환경위생서 영업허가를 연결했습니다. 일반 식당·경식당 구분과 사시미·초밥 판매 허가를 보여 주고, 최신 명부에서 빠진 곳은 "문을 닫았을 수 있어요"라고 알립니다.
- **지하철 출구**: 역 한가운데가 아니라 가장 가까운 출구에서 잰 거리를 보여 줍니다(예: "침사추이역 R 출구 20m"). 지도를 크게 확대하면 출구 번호가 보입니다.
- **한국어·일본어 지도**: 바탕 지도에는 영어·한자 지명만 있어서, 멀리 볼 때는 구·동네·역 이름을 앱이 그 언어로 직접 그립니다.
- **주소**: 432곳의 주소에 층·호수가 붙었습니다(영업허가 명부의 주소).
- **사진**: 실제 사진이 있는 식당이 55곳에서 77곳으로 늘었습니다.
- **Facebook·Instagram**: 115곳, 75곳에 링크를 달았습니다.

## 기능

- **찾기**: 식당 이름, 거리, 동네로 검색. 한식·일식·중식 탭, 동네 고르기(18개 구, 140여 개 동네), 영업 중, 실제 사진 있는 곳만 보기.
  정렬은 추천순, 가까운 순, 이름순, 내 평가순.
- **식당 정보**: 주소(층·호수), 영업시간(홍콩 시각 기준 "영업 중 22:00까지", "준비 중 17:30 오픈"), 전화, 가장 가까운 지하철 출구와 거리,
  정부 영업허가(사시미·초밥 판매 허가 포함), Facebook·Instagram, 근처의 같은 종류 식당.
- **지도**: 홍콩 정부 토지행정처(Lands Department) 지도 위에 분류별 핀(한·일·중)과 숫자 묶음. 핀을 누르면 아래에 식당 카드가 나옵니다.
  한국어·일본어 화면에서는 구·동네·역 이름을 그 언어로 보여 주고, 크게 확대하면 지하철 출구 번호가 보입니다.
- **평가**: OpenRice처럼 좋아요·보통·별로 셋 중 하나를 고르고, 맛·분위기·서비스·위생·가성비 별점, 방문일, 1인당 금액, 메모를 남길 수 있습니다.
  평가는 휴대폰 안에만 저장됩니다.
- **저장**: 마음에 드는 식당을 저장해 두고 저장 탭에서 모아 봅니다.
- **네 언어**: 화면 글자뿐 아니라 동네·역 이름과 식당 이름도 고른 언어로 보여 줍니다.

## 사진

식당마다 다음 순서로 사진을 보여 줍니다.

1. 그 식당을 찍은 사진(위키미디어 공용): 54곳
2. 같은 상호의 다른 지점 사진: "다른 지점"이라고 표시. 1과 2를 합쳐 77곳, 125장
3. 사진이 없는 식당은 그 식당 종류에 맞는 음식 사진(고깃집은 불판, 차찬탱은 밀크티와 토스트 등): "예시"라고 표시. 28종류 161장

동네 사진(15곳 18장)까지 모두 위키미디어 공용의 자유 이용 사진(CC0, 퍼블릭 도메인, CC BY, CC BY-SA)이고, 한 장씩 눈으로 확인해서 골랐습니다.
찍은 사람과 라이선스는 앱의 **MY → 사진 출처**와 사진 크게 보기 화면에 나옵니다.
다른 앱(OpenRice 등)의 사진과 리뷰는 쓰지 않았습니다.

## 자료 출처와 라이선스

| 자료 | 쓰는 곳 | 조건 |
| --- | --- | --- |
| © OpenStreetMap 기여자 | 식당 이름, 위치, 영업시간, 연락처, SNS, 동네, 지하철역과 출구 | [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/) |
| 홍콩 식품환경위생서 식당 영업허가 명부(DATA.GOV.HK), 주소 조회 서비스와 그 일괄 주소 파일 | 일부 한식당, 영업허가 정보, 주소와 좌표 | 홍콩 정부 공개 자료 이용 조건 |
| 홍콩 토지행정처(Lands Department) 지도 | 앱 안의 지도 | 지도 위에 로고와 "Map from Lands Department" 표시 |
| 위키미디어 공용 | 식당·음식·동네 사진 | 사진마다 표기한 CC0 / 퍼블릭 도메인 / CC BY / CC BY-SA |
| Wikivoyage | 식당 소개 글 일부 | [CC BY-SA](https://creativecommons.org/licenses/by-sa/4.0/), 출처 링크 표시 |

앱에 들어 있는 자료는 2026년 11월 기준입니다. 실제와 다를 수 있으니 방문 전에 식당에 확인해 주세요.

## 권한

- **인터넷**: 지도 그림(타일)을 받을 때만 씁니다. 식당 자료와 사진은 앱 안에 들어 있어 인터넷 없이도 볼 수 있습니다.
- **위치**(선택): "내 주변", 가까운 순 정렬, 지도에서 내 위치를 볼 때만 묻습니다.

## 알아 둘 점

- 시험판(1.1.0, 디버그 서명)입니다. 정식 배포에는 릴리스 키 서명이 필요합니다.
- 영업허가 정보는 2026-11-27 명부 기준입니다. 명부에서 빠졌다고 꼭 문을 닫은 것은 아니니 방문 전에 확인해 주세요.
- 평가는 기기에만 저장되며, 다른 사람의 평가를 모아 보여 주지는 않습니다.
- 지도 타일은 홍콩 정부 CSDI 포털의 이용 조건을 따릅니다.

---

## English

**Hansang HK** is an Android guide to 2,049 restaurants in Hong Kong (177 Korean, 351 Japanese, 1,521 Chinese), in Korean, English, Traditional Chinese and Japanese.

- **Download:** [hansang-hk-1.1.0.apk](https://github.com/jbh99/hansang-hk/releases/latest/download/hansang-hk-1.1.0.apk) (27.3 MB, Android 7.0+, debug-signed test build). Allow "install unknown apps" when you open it.
- Search by name, street or neighbourhood; filter by cuisine, area, open now or real photos; map with category pins on the Lands Department base map; OpenRice-style Good/OK/Bad reviews stored on the phone; saved list.
- New in 1.1.0: Hong Kong government restaurant licence details (incl. sushi/sashimi approval and a "may have closed" notice), nearest MTR exit ("Tsim Sha Tsui Station Exit R, 20 m") and exit numbers on the map, Korean/Japanese place and station names drawn on the map, floor and shop numbers in 432 addresses, real photos for 77 restaurants, Facebook/Instagram links.
- Restaurant data © OpenStreetMap contributors (ODbL) and the Hong Kong FEHD licence register. Photos from Wikimedia Commons (CC0, public domain, CC BY, CC BY-SA), each credited in the app. Where a restaurant has no photo of its own, a labelled example photo of the same kind of food is shown.
