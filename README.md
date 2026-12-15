# 안민성 | Software Engineer

광고 자동화 시스템과 이커머스, 의료 플랫폼을 개발해 온 **약 5년 경력의 소프트웨어 엔지니어**입니다. 백엔드를 중심으로 관리자 화면과 배포 환경까지 직접 만듭니다.

케어랩스에서는 캠페인 운영을 자동화해 반복 수작업을 약 40% 줄였습니다. 뷰랩스에서는 플랫폼 리뉴얼을 기획하고 앱 API와 관리자 웹, AWS 개발 환경을 구축했습니다. 이 과정에서 AI 개발 도구인 Codex를 활용했습니다.

[포트폴리오](https://lupusportfolio.com) · [ms1114@kakao.com](mailto:ms1114@kakao.com)

## 개발할 때 중요하게 보는 것

- **서비스 설계** · 화면을 만들기 전에 누가 어떤 데이터를 보고 바꿀 수 있는지, 상태가 언제 바뀌는지부터 정리합니다.
- **데이터 처리** · 같은 요청이 다시 들어오거나 외부 API가 응답하지 않을 때도 중복 처리 없이 작업을 이어갈 방법을 설계합니다.
- **AI 도구 활용** · Codex로 기존 코드의 호출 경로를 파악하고, 반복되는 코드 작성과 문서화, 디버깅에 도움을 받습니다. 설계와 변경 범위는 직접 정하고, 제안된 코드는 요구사항과 실제 동작에 맞춰 검토합니다.

## 실무 프로젝트

### 뷰랩 · 성형·시술 플랫폼 리뉴얼

병원과 내부 직원이 같은 관리자 화면을 쓰고, 일부 접근 권한은 메뉴를 숨기는 방식으로만 처리하고 있었습니다. 배너나 카테고리를 바꾸는 일에도 앱 배포가 필요했습니다.

- 직원과 병원의 관리자 웹을 분리했습니다. API에서 직원별 권한과 병원별 데이터 소유권을 확인하고, 운영자가 앱에 노출할 항목을 직접 설정하도록 했습니다.
- 병원 입점과 의료진 검수, 이벤트·광고 관리, 상담 신청과 응대, 지갑·환불, 채팅·알림을 연결하는 백엔드와 모바일 앱 API를 개발했습니다.
- 환불 처리에는 트랜잭션과 행 잠금, 요청별 고유 키를 적용했습니다. 문자 발송은 큐로 분리하고 재시도 결과와 실패 사유를 기록했습니다.
- AWS 개발 서버를 구축하고 백엔드와 프론트엔드에 각각 GitHub Actions를 연결했습니다. 배포할 커밋의 검사 결과를 확인하고 배포 후 API 응답을 점검하도록 구성했습니다.

**기술** · Laravel 12, MySQL, Redis, Next.js, TypeScript, Docker, AWS

[백엔드](https://github.com/xowlsakffl/beaulab_backend) · [프론트엔드](https://github.com/xowlsakffl/beaulab_frontend)

### 제니스 · 광고 운영 자동화

케어랩스의 PHP 5.x 기반 광고 운영 도구를 PHP 8과 CodeIgniter 4로 개편했습니다. 담당자가 매체별 실적을 일일이 대조하던 업무를 분석하고 데이터 수집부터 캠페인 조정까지 자동화했습니다.

- Google·Kakao·Facebook 광고 API로 데이터를 수집하고, 매체마다 다른 성과 지표를 공통 기준으로 집계했습니다.
- 담당자가 정한 시간과 성과 조건에 따라 예산과 집행 상태를 변경하고, 변경 전 값과 실행 결과를 남겼습니다.
- 이벤트별 랜딩 페이지와 신청 폼을 구성하고, 신청 데이터 중복 검증부터 제휴사 전송과 실패 건 재전송까지 구현했습니다.

[광고 운영 시스템](https://github.com/xowlsakffl/php_ci4_zenith) · [랜딩·신청 처리](https://github.com/xowlsakffl/php_zenith_operate)

### 메씨인터내셔날 · 웹 빌더와 이커머스

| 프로젝트 | 맡은 일 | 코드 |
| --- | --- | --- |
| 이벤츠팩 | 관리자가 레이아웃 조각과 기능 팩을 조합해 행사 사이트를 만드는 웹 빌더의 데이터 구조와 API 설계·개발 | [관리자](https://github.com/xowlsakffl/php_laravel_EventPack_admin) · [사용자 API](https://github.com/xowlsakffl/php_laravel_EventsPack_dev1) |
| 백락온 | 일반·정기배송·연계상품 주문 처리, 토스페이먼츠 결제 승인과 가상계좌 입금 확인, 주문 이력 관리 | [쇼핑몰](https://github.com/xowlsakffl/php_laravel_100rakon) |

## 개인 프로젝트

### K-뷰티 플랫폼 · Java와 Spring Boot로 개발한 업체·파트너 관리 시스템

지역과 업종별로 업체를 비교하고 이벤트 신청과 예약까지 이어지는 서비스를 목표로 직접 기획했습니다. 먼저 검색에 필요한 업체 정보를 누가 등록하고 어떻게 검수할지 정리했습니다.

- 파트너 한 명이 여러 업체를 관리할 수 있도록 계정과 업체를 분리하고, 직원과 파트너의 권한을 구분했습니다.
- 운영자 웹과 파트너 포털을 나누고 업체·전문가 등록, 이벤트 검수, 공지·FAQ 관리 기능을 구현했습니다.
- 동시에 같은 정보를 수정할 때는 버전을 확인하고 변경 전후 값과 작업자를 기록했습니다.

일반 사용자의 업체 탐색, 이벤트 신청, 상담·예약은 다음 단계로 계획하고 있습니다.

**기술** · Java 21, Spring Boot 4, Spring Security, JPA, MySQL, Redis, Next.js, TypeScript

[백엔드](https://github.com/xowlsakffl/platform_backend) · [프론트엔드](https://github.com/xowlsakffl/platform_frontend)

| 프로젝트 | 구현한 내용 |
| --- | --- |
| [빗썸 자동매수](https://github.com/xowlsakffl/auth-bithumb-buyer) | Python과 ccxt로 시세 조회, 조건별 종목 선별, 예산·중복 주문 검증. 기본 실행은 모의 거래 |
| [게임허브](https://github.com/xowlsakffl/gameHub-multi-module-) | Spring Boot 멀티 모듈에서 파티 참가 규칙, 멤버 권한과 실시간 채팅 백엔드 구현 |
| [SNS](https://github.com/xowlsakffl/sns_service) | 게시글·댓글·좋아요와 실시간 알림, 신고 누적에 따른 게시물 숨김 처리 |
| [주차장 찾기](https://github.com/xowlsakffl/parking-recommendation) | 카카오 주소 검색 결과를 좌표로 변환해 가까운 주차장과 길안내 제공 |
| 기어허브 · [서버](https://github.com/xowlsakffl/Gearhub_springboot) · [웹](https://github.com/xowlsakffl/Gearhub_react) | 전자제품 쇼핑몰의 상품·장바구니·주문·관리자 기능. 실제 결제 승인 없이 주문을 만드는 데모 |

## 경력

| 기간 | 회사 | 주요 업무 |
| --- | --- | --- |
| 2026.01 ~ 현재 | 뷰랩스 | 플랫폼 리뉴얼 기획, 앱 API·관리자 웹 설계 및 개발, AWS 개발 서버와 CI/CD 구축 |
| 2024.05 ~ 2025.03 | 세이브마케팅 | 기존 Laravel 광고 관리 프로그램 유지보수, 광고 API 연동, 접근 제어·개인정보 암호화 |
| 2023.01 ~ 2024.04 | 케어랩스 | 광고 운영 시스템 개편, 매체별 데이터 수집과 캠페인 운영 자동화 |
| 2020.12 ~ 2022.04 | 메씨인터내셔날 | 웹사이트 빌더, 쇼핑몰, 행사 비용·인력 관리 ERP 개발 |
| 2019.06 ~ 2019.11 | 메이크24 | 기업과 소상공인 웹사이트 제작·유지보수 |

## 기술과 사용 범위

| 구분 | 사용 기술 |
| --- | --- |
| 실무 백엔드 | PHP, Laravel, CodeIgniter, MySQL, Redis |
| 실무 웹·인프라 | React, Next.js, TypeScript, AWS EC2·RDS·S3, Linux, Docker, GitHub Actions |
| 개인 프로젝트 | Java, Spring Boot, Spring Security, JPA, Python |
| AI 개발 도구 | Codex · 코드 분석, 반복 구현, 문서화와 디버깅 |
