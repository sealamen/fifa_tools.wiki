<html>
<body>
<!--StartFragment--><h2 id="%EB%AA%A9%EC%B0%A8" data-pm-slice="0 0 []">목차</h2><ol><li><p>직관적인 API 디자인하기</p></li><li><p>예측 가능한 API 디자인하기</p></li><li><p>간결하고 체계적인 API 디자인하기</p></li></ol><p></p><h1 id="1.-%EC%A7%81%EA%B4%80%EC%A0%81%EC%9D%B8-API-%EB%94%94%EC%9E%90%EC%9D%B8%ED%95%98%EA%B8%B0">1. 직관적인 API 디자인하기</h1><p>1-1 직관적인 표현</p><p></p><p><strong>명확한 이름 정하기</strong></p><p>- 약어 피하기</p><p>- 내부 코딩 규칙 노출 피하기</p><p>- 두, 세 단어로 조합하기</p><p>- 예시</p><p>- 금융회사 계좌의 초과 인출 제한 기능을 표현하는 변수 : bkAccOverProtFtActBln</p><p>- 1. 약어 피하기 : bankAccountOverdraftProtectionFeatureActiveBln</p><p>- 2. 내부 코딩 규칙 노출 피하기 : 접미사 제거 bankAccountOverdraftProtectionFeatureActive</p><p>- 3. 2~3 단어로 요약</p><p>- 타입은 사용자가 알고있으므로, 제거 : bankAccountOverdraftProtectionFeature</p><p>- 무의미한 단어 삭제 : bankAccountOverdraftProtection</p><p>- 스키마의 이름과 중복되는 접두사 제거 : overdraftProtection</p><p></p><p><strong>사용하기 쉬운 데이터 타입과 포맷 정하기</strong></p><p>- API 는 기본적으로 포터블 데이터 타입(string, number, boolean ... ) 사용</p><p>- 예시</p><p><img src="/wikis/3586311270102040902/files/3646036823351760555" alt="Inline-image-2023-10-10 22.44.14.339.png"></p><p></p><p><strong>바로 사용할 수 있는 데이터 선택하기</strong></p><p>- 명확하지 않은 데이터 사용 X</p><p>- 사용자가 추가적인 작업을 할 필요가 없도록 데이터 제공</p><p>- 데이터를 추가하여 암호같은 데이터 설명</p><p>- ex : "type" : "2" 라는 데이터가 있으면, typeName 이나 typeDesc 등의 데이터를 추가하여 명확히 설명</p><p></p><p><strong>1-2 직관적인 상호작용</strong></p><p></p><p><strong>직관적인 입력 요청하기</strong></p><p>- 명확한 이름 짓기</p><p>- 이해하기 쉬운 데이터 포맷 사용 (frequency/type &gt; weekly, monthly/ immediately, delayed, recurring )</p><p>- 제공하기 쉬운 데이터를 요청</p><p></p><p></p><p><strong>모든 에러에 대한 피드백 식별</strong></p><p>- 규격에 맞지 않는 에러 : 잘못된 데이터 포맷 입력</p><p>- 기능적 에러: 잔액 부족, 송금한도 초과 등의 비지니스 규칙으로 인한 에러</p><p>- 서버 에러 : DB 서버 장애, 구현의 버그로 인한 에러</p><p></p><p>에러에 대한 HTTP 상태 코드 예시</p>


<html>
<body>
<!--StartFragment-->
유즈 케이스 | 사용 예 | HTTP 상태 코드
-- | -- | --
잘못된 파라미터 | GET/accounts/123 리퀘스트에 존재하지 않는 계좌에 대해 조회 | 404 Not Found
필수 속성의 누락 | amount 가 누락됨 | 400 Bad Request
잘못된 데이터 타입 | "startDate": 1423332060 | 400 Bad Request
기능적 에러 | 금액이 소비 한도를 초과 | 403 Forbidden
기능적 에러 | 보내는 계좌에서 받는 계좌로의 이체가 금지됨 | 403 Forbidden
기능적 에러 | 지난 5분 이내에 동일한 송금이 발생한 전력이 있음 | 409 Conflict
예견치 못한 서버 에러 | 구현에 버그가 숨겨져 있음 | 500 Internal Server Error

<!--EndFragment-->
</body>
</html>

<p>- 일관된 데이터 타입 포맷 사용</p><p>- URL 의 각 계층은 항상 같은 뜻을 포함하는 것이 좋음</p><p></p><p>일관성의 4단계</p><p>1단계 - API 내부에 일관성이 존재 : API 내부에서 일관된 규칙</p><p>2단계 - 팀 API/ 회사/ 조직 간의 일관성이 존재 : 팀에서 작성한 API 간 일관된 규칙</p><p>3단계 - 도메인 간의 API의 일관성이 존재 : 특정 도메인에서 사용하는 표준이나 관행 따르기</p><p>4단계 - 외부 세계와 일관성이 존재 : 표준 따르기</p><p></p><p></p><p><strong>2-2 적응 가능하게하기</strong></p><p>- 다른 포맷으로 제공하거나 응답할 수 있도록</p><p>- 콘텐츠 네고시에이션 : 단일 리소스에 대해 여러갑지 표현을 통해서도 상호작용이 가능하게 해주는 HTTP 메커니즘</p><p>- 사용자가 리퀘스트 헤더를 이용해서 받고 싶은 미디어 타입을 리퀘스트에 포함하여 요청할 수 있도록 작업</p><p>- ex : 계좌 거래내역 받이게 대한 3가지 다른 표현 요청</p><p>- GET /accounts/1234567/transactions Accept: application/json</p><p>- GET /accounts/1234567/transactions Accept: text/csv</p><p>- GET /accounts/1234567/transactions Accept: audio/mp3</p><p>- 국제화, 표준화</p><p>- 언어에 대한 식별이 필요한 경우, RFC 5646 사용 (언어를 ISO639 언어코드 + ISO 3166 국가코드의 조합으로 정의. ex : 프랑스 fr-FR, 캐나다프랑스어 fr-CA ...)</p><p>- 거대한 데이터는 필터, 페이지, 정렬을 통해 필터링</p><p></p><p></p><p><strong>2-3 탐색 가능하게하기</strong></p><p>- 메타데이터 제공</p><p>- 필수는 아니지만, 사용자에게 어디에 있는지, 무엇이 가능한지를 알려줌으로써 API 의 사용성을 향상</p><p>- 예시 : 페이지 기능을 실행했을 때, 현재 페이지와 함께 전체 페이지도 제공하면 사용자에게 어느정도의 데이터가 남았는지 확인 가능</p><p>- 하이퍼미디어 API 만들기</p><p>- 프로토콜에서 제공하는 기능 활용</p><p>- ex : HTTP 프로토콜의 OPTIONS 메서드</p><p>- OPTIONS /transfers/000001 리퀘스트를 보내면, Allopw : GET, DELETE 가 돌아옴 &gt; 해당 리소스에 대해 GET, DELETE 메서드 사용 가능</p><p>- 널리 알려진 방법은 아니므로, 컨슈머에게 정말 도움이 되는지 판단해보는 것이 우선</p><h1 id="3.-%EA%B0%84%EA%B2%B0%ED%95%98%EA%B3%A0-%EC%B2%B4%EA%B3%84%EC%A0%81%EC%9D%B8-API-%EB%94%94%EC%9E%90%EC%9D%B8%ED%95%98%EA%B8%B0">3. 간결하고 체계적인 API 디자인하기</h1><p><strong>3-1 API 의 구조화</strong></p><p></p><p><strong>데이터 구조화하기</strong></p><p>- 위치를 통한 연관성 부여</p><p>- 이름을 통한 연관성 부여</p><p>- 하위 구조를 통한 연관성 부여</p><p></p><p>-&gt; 중요한 데이터 별로 정렬하여 가독성 향상 가능</p><p>-&gt; 그룹화를 통해 필수 여부를 확실히 구분 가능</p><p></p><p><strong>피드백 구조화하기</strong></p><p>- HTTP 상태코드를 통해 구조화 (예시 : 1-2)</p><p></p><p><strong>목표 구조화하기</strong></p><p>- OpenAPI 명세 작성 시, tag 속성을 추가하여 카테고리 분리 가능</p><p>- 필요한 경우 하나의 동작이 여러 카테고리에 포함될 수 있음</p><p>- HTTP 메서드의 순서도 모든 리소스 간에 순서가 동일해야함</p><p></p><p><strong>3-2 API 사이징</strong></p><p>- 지나치게 많은 기능을 하거나, 너무 많은 정보를 제공하면 사용성이 떨어짐</p><p></p><p>데이터 세분화</p><p>- 입력 : 가능한 최소의 속성으로 입력 / 최대 깊이 : 3 depth</p><p>- 출력 : 기능적으로 관련된 내용만 / 최대 깊이 : 3 depth</p><p></p><p>목표 세분화</p><p>- ex : 은행 계좌 정보를 가져올 때, 이체 내역을 포함하는 경우 데이터 크기가 커질 뿐 아니라, 페이징 처리도 복잡해짐</p><p>- 이런 경우 목표를 나누어 은행 계좌 조회 / 이체 내역 조회 기능으로 분리</p><p></p><p>API 세분화</p><p>- API 목표를 구조화함으로써, 상호 독립적인 API 카테고리로 식별</p><p></p><p></p><!--EndFragment-->
</body>
</html>