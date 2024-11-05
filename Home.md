Welcome to the Spring-Cloud-Microservice wiki!

## MicroService APIs
### Users APIs
|기능|URI(API Gateway 사용 시)|URI(API Gateway 미사용 시)|HTTP Method|
|:---|:---|:---|:---:|
|환영 메시지|/user-service/users/welcome|/welcome|GET|
|Service 상태 확인|/user-service/users/health_check|/health_check|GET|
|사용자 정보 등록|/user-service/users|/users|POST|
|전체 사용자 조회|/user-service/users|/users|GET|
|사용자 정보, 주문 내역 조회|/user-service/users/{user_id}|/users/{user_id}|GET|
|사용자 로그인|/user-service/login|/login|POST|

### Catalogs APIs
|기능|URI(API Gateway 사용 시)|URI(API Gateway 미사용 시)|HTTP Method|
|:---|:---|:---|:---:|
|상품 목록 조회|/catalog-service/catalogs|/catalogs|GET|

### Ordes APIs
|기능|URI(API Gateway 사용 시)|URI(API Gateway 미사용 시)|HTTP Method|
|:---|:---|:---|:---:|
|사용자 별 상품 주문|/order-service/{user_id}/orders|/{user_id}/orders|POST|
|사용자 별 주문 내역 조회|/order-service/{user_id}/orders|/{user_id}/orders|GET|

### Sample
|제목|내용|설명|
|:---|---:|:---:|
|왼쪽정렬|오른쪽정렬|중앙정렬|
|테스트1|*강조1*|테스트3|
|테스트1|**강조2**|테스트3|
|테스트1|<span style="color:red">강조3</span>|테스트3|