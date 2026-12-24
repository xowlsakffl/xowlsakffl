# 안민성 · Software Engineer

### 복잡한 업무를, 하나의 명령으로.

안녕하세요. 약 5년간 광고 자동화 시스템과 이커머스, 의료 플랫폼을 만들었습니다. 백엔드를 중심으로 서비스 기획부터 웹 개발, 서버 구축과 배포까지 맡아 왔습니다.

개발할 때는 담당자가 매일 반복하는 일부터 살펴봅니다. 케어랩스에서는 캠페인 운영을 자동화해 **반복 수작업을 약 40% 줄였고**, 뷰랩스에서는 앱을 다시 배포하지 않아도 운영자가 배너와 카테고리를 바꿀 수 있도록 했습니다.

지금은 Codex와 Claude를 개발에 활용합니다. 다음 목표는 사용자가 원하는 결과를 말하면 AI가 작업 순서를 정하고, 시스템이 권한과 조건을 확인해 실행하는 서비스를 만드는 것입니다.

[포트폴리오](https://lupusportfolio.com/) · [프로젝트 상세](https://lupusportfolio.com/#projects) · [이메일](mailto:ms1114@kakao.com)

## Core Competencies

<table>
  <thead>
    <tr><th width="92">역량</th><th>일하는 방식</th></tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>AI 기반 개발</strong></td>
      <td>AI와 함께 코드를 분석하고 구현한 뒤 업무 규칙과 예외 조건을 직접 검증합니다.</td>
    </tr>
    <tr>
      <td><strong>시스템 설계</strong></td>
      <td>사용자별 권한과 상태 변경 규칙을 기준으로 데이터 모델과 API를 설계합니다.</td>
    </tr>
    <tr>
      <td><strong>업무 자동화</strong></td>
      <td>자동화할 업무와 사람의 판단이 필요한 예외를 구분합니다.</td>
    </tr>
    <tr>
      <td><strong>인프라·배포</strong></td>
      <td>AWS에 서버를 구축하고 코드 검사부터 배포 후 응답 확인까지 자동화합니다.</td>
    </tr>
  </tbody>
</table>

## Tech Stack

**AI & Automation**<br>
<img src="./assets/stack/codex.png" alt="Codex" height="30"> <img src="./assets/stack/claude.png" alt="Claude" height="30"> <img src="./assets/stack/python.png" alt="Python" height="30"> <img src="./assets/stack/pandas.png" alt="pandas" height="30"> <img src="./assets/stack/ccxt.png" alt="ccxt" height="30">

**Backend**<br>
<img src="./assets/stack/php.png" alt="PHP" height="30"> <img src="./assets/stack/laravel.png" alt="Laravel" height="30"> <img src="./assets/stack/codeigniter.png" alt="CodeIgniter" height="30"> <img src="./assets/stack/java.png" alt="Java" height="30"> <img src="./assets/stack/spring.png" alt="Spring Boot" height="30"> <img src="./assets/stack/jpa.png" alt="JPA" height="30">

**Frontend**<br>
<img src="./assets/stack/javascript.png" alt="JavaScript" height="30"> <img src="./assets/stack/typescript.png" alt="TypeScript" height="30"> <img src="./assets/stack/react.png" alt="React" height="30"> <img src="./assets/stack/nextjs.png" alt="Next.js" height="30">

**Database & Infrastructure**<br>
<img src="./assets/stack/mysql.png" alt="MySQL" height="30"> <img src="./assets/stack/redis.png" alt="Redis" height="30"> <img src="./assets/stack/amazonwebservices.png" alt="AWS" height="30"> <img src="./assets/stack/docker.png" alt="Docker" height="30"> <img src="./assets/stack/githubactions.png" alt="GitHub Actions" height="30">

## Professional Projects

### 뷰랩 | 성형·시술 플랫폼 리뉴얼

기존 앱과 서버를 분석해 리뉴얼을 기획하고, 모바일 앱 API와 직원·병원 관리자 웹, AWS 개발 환경을 직접 구축했습니다.

- Codex로 기존 앱의 요청 경로와 데이터 변경 지점을 추적하고, 실제 운영 절차와 대조해 요구사항과 API 명세를 정리했습니다.
- 직원과 병원의 관리 화면을 분리하고 서버에서 직원별 권한과 병원별 데이터 소유 범위를 검사하도록 했습니다.
- 병원 입점과 의료진 검수부터 광고 노출, 상담 신청과 응대, 비용 차감과 환불까지 연결했습니다.
- 지갑 거래에는 행 잠금과 요청별 고유 키를 적용하고, 문자와 푸시 발송은 재시도할 수 있도록 큐로 분리했습니다.
- GitHub Actions로 검사를 통과한 커밋만 배포하고, DB 변경과 배포 후 API 응답까지 확인하도록 구성했습니다.

<a href="https://github.com/xowlsakffl/beaulab_backend"><img src="./assets/links/backend.png" alt="백엔드 GitHub" height="32"></a> <a href="https://github.com/xowlsakffl/beaulab_frontend"><img src="./assets/links/frontend.png" alt="프론트엔드 GitHub" height="32"></a>

### 제니스 | 광고 운영 자동화

PHP 5.x 기반의 광고 운영 도구를 CodeIgniter 4로 개편했습니다. 광고 실적을 확인한 뒤 예산과 집행 상태를 바꾸던 업무를 자동화했습니다.

- Google·Kakao·Facebook 광고 API를 연동해 광고비와 전환 지표를 한곳에서 비교할 수 있게 했습니다.
- 담당자가 실행 시간과 성과 조건을 지정하면 매체에 변경을 요청하고, 이전 값과 실행 결과를 기록합니다.
- 이벤트 설정에 따라 랜딩 페이지와 신청 폼을 구성하고, 중복 검증부터 제휴사 전송과 실패 건 재처리까지 구현했습니다.

<a href="https://github.com/xowlsakffl/php_ci4_zenith"><img src="./assets/links/ad.png" alt="광고 운영 시스템 GitHub" height="32"></a> <a href="https://github.com/xowlsakffl/php_zenith_operate"><img src="./assets/links/landing.png" alt="랜딩·신청 처리 GitHub" height="32"></a>

### 이벤츠팩 | 행사 웹사이트 빌더

행사마다 다시 만들던 상단·메뉴·본문·하단을 재사용 가능한 화면 조각으로 나누고, 게시판과 신청 페이지를 기능 팩으로 구성했습니다. 운영자가 조각을 조합해 사이트를 만들 수 있도록 행사별 설정을 관리하는 백오피스와 공통 계정·인증 API를 개발했습니다.

<a href="https://github.com/xowlsakffl/php_laravel_EventPack_admin"><img src="./assets/links/admin.png" alt="관리자 GitHub" height="32"></a> <a href="https://github.com/xowlsakffl/php_laravel_EventsPack_dev1"><img src="./assets/links/user-api.png" alt="사용자 API GitHub" height="32"></a>

### 백락온 | 건강식품 쇼핑몰

일반 구매, 정기배송, 연계상품의 주문 절차를 나누고 회원·배송지 관리는 공통으로 구성했습니다. 토스페이먼츠 결제 승인과 가상계좌 입금 결과를 주문 상태에 반영하고, 결제와 문자 발송 이력을 남겼습니다.

<a href="https://github.com/xowlsakffl/php_laravel_100rakon"><img src="./assets/links/shop.png" alt="쇼핑몰 GitHub" height="32"></a>

## Personal Projects

### [터치업 · Touchup](https://lupusportfolio.com/#touchup) | 지역 기반 뷰티 플랫폼

가까운 뷰티 매장의 시술 가격과 전문가별 작업 사진을 비교해 예약하는 서비스를 기획했습니다. 고객 앱은 Figma로 설계하고, **Java 21·Spring Boot API와 Next.js 파트너 포털, 운영자 웹**을 직접 개발했습니다.

[고객 앱 프로토타입](https://www.figma.com/proto/SkIjH0FUPgrFqL7MtSk8hW/Touchup---%EA%B3%A0%EA%B0%9D-%EC%95%B1-%EB%94%94%EC%9E%90%EC%9D%B8?node-id=3-486&scaling=scale-down&content-scaling=fixed&page-id=0%3A1&starting-point-node-id=3%3A486) · [방문 확인 시나리오](https://www.figma.com/proto/SkIjH0FUPgrFqL7MtSk8hW/Touchup---%EA%B3%A0%EA%B0%9D-%EC%95%B1-%EB%94%94%EC%9E%90%EC%9D%B8?node-id=1095-918387&scaling=scale-down&content-scaling=fixed&page-id=0%3A1&starting-point-node-id=45%3A7791) · [내부 관리자 시안](https://www.figma.com/proto/SkIjH0FUPgrFqL7MtSk8hW/Touchup---%EA%B3%A0%EA%B0%9D-%EC%95%B1-%EB%94%94%EC%9E%90%EC%9D%B8?node-id=575-803661&scaling=scale-down&content-scaling=fixed&page-id=173%3A46947&starting-point-node-id=575%3A803661) · [구현 화면과 설계](https://lupusportfolio.com/#touchup)

- 사업자등록증에서 CLOVA OCR로 정보를 읽고 중복 등록을 확인합니다. 인식이 어려운 항목은 파트너가 직접 수정할 수 있습니다.
- 한 계정으로 여러 매장을 운영할 수 있도록 계정과 매장을 분리하고, 매장별로 전문가의 시술 가격과 근무시간을 관리합니다.
- 운영자가 이벤트의 검수 결과와 실제 게시 여부를 구분하고, 노출되지 않는 이유까지 확인할 수 있게 했습니다.
- Fabric.js로 썸네일 편집기를 만들어 완성 이미지뿐 아니라 사진과 글자의 배치도 저장합니다. 가격이 바뀌면 기존 디자인을 열어 필요한 부분만 수정할 수 있습니다.

<a href="https://github.com/xowlsakffl/platform_backend"><img src="./assets/links/backend.png" alt="백엔드 GitHub" height="32"></a> <a href="https://github.com/xowlsakffl/platform_frontend"><img src="./assets/links/frontend.png" alt="프론트엔드 GitHub" height="32"></a>

### 그 외 프로젝트

<table>
  <thead>
    <tr><th width="102">프로젝트</th><th>구현한 내용</th></tr>
  </thead>
  <tbody>
    <tr>
      <td><a href="https://github.com/xowlsakffl/auth-bithumb-buyer">빗썸<br>자동매수</a></td>
      <td>Python 기반 시세 수집, 매수 조건 판정과 예산 검증 (기본값: 모의 주문)</td>
    </tr>
    <tr>
      <td><a href="https://github.com/xowlsakffl/gameHub-multi-module-">게임허브</a></td>
      <td>파티 참가·멤버 권한 관리, WebSocket 기반 실시간 채팅 서버</td>
    </tr>
    <tr>
      <td><a href="https://github.com/xowlsakffl/sns_service">SNS</a></td>
      <td>SSE 기반 댓글·좋아요 알림, 신고 누적에 따른 게시글 자동 숨김</td>
    </tr>
    <tr>
      <td><a href="https://github.com/xowlsakffl/parking-recommendation">주차장 찾기</a></td>
      <td>카카오 주소 검색, 거리순 주차장 추천과 길안내 연동</td>
    </tr>
    <tr>
      <td>기어허브<br><a href="https://github.com/xowlsakffl/Gearhub_springboot">서버</a> · <a href="https://github.com/xowlsakffl/Gearhub_react">웹</a></td>
      <td>React 쇼핑몰과 Spring Boot API 연동, 데모 주문과 재고 관리</td>
    </tr>
  </tbody>
</table>
