# 정김밥 원가 계산기

주소: https://junggimbab-costing.github.io/

| 주소 | 내용 |
|---|---|
| `/` | 홈 화면 (`index.html`) |
| `/cost/` | 원가 계산기 (`cost/index.html`) |
| `/profit/`, `/staff/`, `/payroll/` | 나중에 추가할 순수익·직원·급여 관리 |

`firebase-config.js`, `lib/`, `icons/`, `starter.json` 은 모든 페이지가 같이 써요.

모든 페이지 맨 위 제목·부제목 자리에는 글자 대신 정김밥 로고를 써요. 밝은 바탕에는 `icons/logo.png`, 어두운 바탕에는 `icons/logo-dark.png` 를 넣어요.

재료의 1g당 가격, 재료 묶음(밥·김, 야채 많이/조금 등), 김밥별 메인 재료로 한 줄 원가와 원가율, 계산 판매가(원가 × 배수)를 보여주는 사이트예요.

- 사이트: GitHub Pages (무료, 오래 안 들어가도 멈추지 않음)
- 데이터: Firebase Firestore (무료 Spark 플랜, 오래 안 써도 멈추지 않음)
- 로그인: 사장님 Google 계정 하나만 데이터에 접근 가능

## 없어지지 않게 하는 3가지

1. **도메인 자동 갱신 켜기** – 도메인 회사(가비아 등)에서 자동 연장을 켜 두세요. 도메인이 만료돼도 `https://junggimbab-costing.github.io/` 주소로는 계속 들어갈 수 있어요.
2. **백업 파일 저장** – 사이트 위쪽 "백업 파일 저장" 버튼. 한 달에 한 번쯤 눌러서 받은 파일을 이메일이나 구글 드라이브에 보관하세요. 30일이 지나면 사이트가 알려 줘요.
3. **이 저장소와 조직(`junggimbab-costing`)을 지우거나, 이름을 바꾸거나, 비공개로 바꾸지 않기** – 무료 계정에서 비공개로 바꾸면 사이트가 꺼져요. 저장소에는 프로그램만 있고 재료값 데이터는 없으니 공개로 둬도 괜찮아요.

## 1. GitHub Pages 켜기

저장소 → **Settings** → **Pages** → Source: **Deploy from a branch**, Branch: **main** / **(root)** → Save.
1~2분 뒤 `https://junggimbab-costing.github.io/` 에서 열려요.

## 2. Firebase 만들기 (처음 한 번, 약 10분)

1. https://console.firebase.google.com → Google 계정으로 로그인 → **프로젝트 만들기** (이름: `gimbap-wonga`, Google 애널리틱스는 꺼도 돼요)
2. 왼쪽 **빌드 → Authentication** → 시작하기 → 로그인 방법에서 **Google** 사용 설정 → 저장
3. Authentication → **설정** → **승인된 도메인** → `junggimbab-costing.github.io` 추가 (나만의 도메인을 쓰면 그 도메인도 추가)
4. 왼쪽 **빌드 → Firestore Database** → 데이터베이스 만들기 → 위치 `asia-northeast3 (서울)` → **프로덕션 모드**로 시작
5. 프로젝트 개요 옆 톱니바퀴 → **프로젝트 설정** → 아래쪽 "내 앱"에서 **웹(</>)** 아이콘 → 앱 이름 입력 → 등록
6. 화면에 나오는 `const firebaseConfig = { ... }` 의 `{ ... }` 부분을 복사해서 Claude에게 보내 주세요. (이 값은 공개돼도 괜찮은 값이에요. 데이터는 아래 규칙으로 보호돼요.)

## 3. 처음 로그인

1. 사이트에서 **Google 계정으로 로그인**
2. "이 계정은 아직 데이터에 접근할 수 없어요" 화면이 나오면 **규칙 복사** → Firebase 콘솔 → Firestore Database → **규칙** 탭에 붙여넣기 → **게시** → 사이트 새로고침
3. **시트 데이터로 시작하기**를 누르면 재료·묶음·김밥 13종이 들어가요.

## 4. 나만의 도메인 연결 (선택)

1. 도메인 회사의 DNS 설정에서 `www` 에 CNAME 레코드 `junggimbab-costing.github.io` 추가 (루트 도메인은 A 레코드 4개: 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153)
2. 저장소 Settings → Pages → Custom domain 에 도메인 입력 → Save → **Enforce HTTPS** 체크
3. Firebase Authentication 승인된 도메인에도 그 도메인 추가

## 고치고 싶을 때

Claude Code에서 이 저장소를 열고 바꾸고 싶은 걸 말하면 돼요. 데이터(Firebase)는 그대로 남아요.

글꼴: 조선일보명조체 (`fonts/Chosunilbo_myungjo.woff`, 조선일보 무료 배포 글꼴)를 사이트에 직접 넣어 두었어요. 모든 페이지가 이 글꼴을 써요.

## 다음에 만들 것: 순수익 계산기 (`/profit/`)

매출 출처 4가지 (대표님 확인):
1. 포스 (현장 결제)
2. 네이버
3. 배민
4. 쿠팡 (쿠팡이츠)

출처마다 수수료가 달라서 출처별로 매출 → 수수료 → 실제 들어오는 돈을 따로 계산할 예정.
매입(비용) 자료는 대표님이 따로 주실 예정.
