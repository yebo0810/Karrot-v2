# Karrot-v2

연세대학교 학생을 위한 캠퍼스 중고거래 Flutter 앱입니다. 필요한 중고 물품을 검색하고, 판매 상품을 등록·수정하며, 다른 학생의 **구해요** 게시글을 확인합니다.

## 문제와 목적

교재·생활용품이 필요하거나 이사 전 물품을 처분할 때 거래 정보가 여러 곳에 흩어져 있습니다. Karrot-v2는 교내 직거래에 필요한 상품 정보와 구해요 요청을 한곳에서 보여 줍니다.

## 화면 흐름

1. **상품 목록** — `GET /products`, 로딩·오류·빈 목록·정상 데이터 상태
2. **상품 상세** — 설명, 가격, 거래 장소, 상태, 관심 상품, 수정
3. **상품 검색** — 키워드·카테고리 필터
4. **상품 등록/수정** — Form 검증, `POST /products`, `PATCH /products/:id`
5. **구해요** — `GET /wanted`, 다른 학생의 희망 예산·장소 확인

상품 등록 화면에는 실제 데이터를 수집하지 않는 **다크패턴 예시와 정직한 버전** 비교를 포함했다. 홍보 알림을 거래 필수처럼 보이게 하는 방식과, 기본 해제·명확한 설명을 제공하는 방식을 나란히 보여 준다.

## 기술

| 영역 | 사용 기술 |
|---|---|
| 앱 | Flutter · Dart · Material 3 |
| 상태 관리 | Provider + ChangeNotifier (`ProductViewModel`) |
| 네트워크 | http, Future, async/await |
| 서버 | json-server 0.17.4 |
| 테스트 | flutter_test + FakeProductRepository |

## 아키텍처

```text
Screen → ProductViewModel → ProductRepository → HttpProductRepository → json-server
```

상세 설명과 데이터 흐름은 [docs/architecture.md](docs/architecture.md)에 있습니다.

## 실행

준비물: Flutter SDK, Node.js 18 이상.

터미널 A에서 서버를 실행합니다.

```bash
cd server
npm i
npm run mock
```

터미널 B에서 앱을 실행합니다.

```bash
flutter pub get
flutter run -d chrome
```

Android 에뮬레이터는 기본적으로 `http://10.0.2.2:3000`을 사용합니다. 실기기는 같은 Wi-Fi에서 아래처럼 PC IP를 전달합니다.

```bash
flutter run --dart-define=API_BASE=http://192.168.0.10:3000
```

## 검증

```bash
flutter analyze
flutter test
flutter build web
```

앱에서 등록·수정하면 `server/db.json`이 바뀝니다. 초기 예시 데이터로 되돌리려면 다음을 실행합니다.

```bash
cd server
npm run reset
```

## 범위와 개인정보

- 로그인, 실제 결제, 채팅, 이미지 업로드는 구현하지 않습니다.
- 판매자는 `익명 학생`으로 고정하며 실명·학번·연락처를 저장하지 않습니다.
- 거래 결정은 사용자가 하며 앱은 거래 정보 확인용 수업 프로젝트입니다.

## 발표

[docs/presentation.md](docs/presentation.md)에 6분 발표 시연 순서가 있습니다.
