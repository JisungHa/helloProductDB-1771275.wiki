Spring Boot를 활용하여 Product에 대한 CRUD 메소드를 제공하는 REST API를 구현하라.

조건)
* Database 이름: helloProductDB-학번, 예) helloProductDB-191111
* Product Table 이름: productTable
* data.sql를 이용하여 미리 10개 이상의 Product 생성
* Spring Security 기능은 사용하지 않음
* Postman을 활용하여 API 요청 및 응답 메시지를 보일 것

### 1) Main URL: http://localhost:9090/api/v1/
<img src="https://user-images.githubusercontent.com/43136071/85817781-e6eeff00-b7a9-11ea-8c4b-744b862e9bf8.JPG" width="25%" height="25%">


### 2) API method
-Create/Add(POST): create new product
* POST http://localhost:9090/api/v1/products
<img src="https://user-images.githubusercontent.com/43136071/85818638-13a41600-b7ac-11ea-8a34-5ef6ba82acb7.JPG" width="40%" height="40%">

-Retrieve/Get (GET):
* Get full list of products: http://localhost:9090/api/v1/products
<img src="https://user-images.githubusercontent.com/43136071/85818786-857c5f80-b7ac-11ea-8f4b-0eb570ccc070.JPG" width="40%" height="40%">

* Get details of products with id=N: http://localhost:8080/api/v1/products/{id}
* Fetch all products of a category:
http://localhost:9090/api/v1/products/category/{category}
- Update (PUT): modify values of product with id=N
* PUT http://localhost: 9090/api/v1/products/{id}
- Delete (DELETE): delete product with id=N
* DELETE http://localhost:9090/api/v1/products/{id}