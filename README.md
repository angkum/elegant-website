# ELEGANT — 영문 홈페이지

해외 바이어(중동·아프리카·유럽)용 원페이지 영문 B2B 사이트입니다.
파일 하나(`index.html`)로 완결되어 있어 외부 이미지·폰트·스크립트 없이 그대로 배포할 수 있습니다.

## 구성
- Header / Nav — About · Products · Process · Contact, Request Quote 버튼(모바일 햄버거 메뉴 포함)
- Hero — 헤드라인, 소개, Contact·WhatsApp 버튼, 사업자 정보 확인 카드
- About ELEGANT — 직접 소싱·투명 견적·수출 서류(PI, Packing List, Commercial Invoice, CO)·물류
- Core Product Categories — K-Beauty & Skincare / Automotive Parts / Industrial & Electrical Supplies
- How We Work — 문의 → 직접 소싱·PI → 검수·수출서류 → FOB·CIF·EXW 선적
- Contact — 이메일, WhatsApp(+82 10-3600-6941), 사업장 주소, 사업자등록번호
- Footer — 상호 ELEGANT · 대표 Kim Sungjin · 사업자등록번호 652-04-02428 · 주소

## GitHub Pages 배포 방법
1. GitHub에서 새 저장소를 만듭니다(예: `elegant-website`). Public으로 설정합니다.
2. 이 폴더의 `index.html`을 저장소 최상위에 올립니다(웹 화면의 **Add file → Upload files**로 끌어다 놓아도 됩니다).
3. 저장소 **Settings → Pages**에서 Source를 `Deploy from a branch`, Branch를 `main` / `root`로 저장합니다.
4. 1~2분 뒤 `https://<계정명>.github.io/elegant-website/`로 열립니다.

커스텀 도메인을 붙이려면 저장소 Settings → Pages → Custom domain에 도메인을 입력하고 DNS를 연결하면 됩니다.

## 수정할 때
- 색상은 `:root`의 CSS 변수(`--navy-900`, `--blue-800` 등)만 바꾸면 전체 톤이 바뀝니다.
- 전화·이메일·주소는 본문과 `<script type="application/ld+json">`(구글 검색용 구조화 데이터) 두 곳에 들어 있으니 함께 고쳐 주세요.
- 사업자등록번호 표기는 `652-04-02428`입니다.
