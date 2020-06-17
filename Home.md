# Webframework2 Homework3 report

## data.sql를 이용하여 데이터베이스에 미리 10개 이상의 product 생성하기

src/main/resources에 data.sql을 만든 후 다음과 같은 sql문을 미리 작성한다.

     insert into productTable(name, category, price, manufacturer, unitInStock, description) values ("노트북", "Notebook", 1000000, "LG", 50, "LG gram")
     insert into productTable(name, category, price, manufacturer, unitInStock, description) values ("운동화", "stuff", 130000, "나이키", 200, "에어맥스")

application.properties 파일에 spring.jpa.hibernate.ddl-auto=create를 넣어주면 자동으로 데이터 삽입이 잘 이뤄지는 것을 볼 수 있다.
 

--------------------------
 
## Spring boot를 사용하여 만든 Product에 대한 CRUD를 제공하는 프로젝트를 Postman을 사용하여 확인 해본 결과

--------------------------------------------------

 ### 데이터베이스의 모든 레코드 조회

 http://localhost:9090/api/v1/products  => GET Method

 <img src="https://user-images.githubusercontent.com/48197531/84900055-88a88900-b0e4-11ea-9dc1-aade3249283f.png" width="40%"></img>

---------------------------

### 새로운 product 추가

http://localhost:9090/api/v1/products => POST Method

<img src="https://user-images.githubusercontent.com/48197531/84901537-94954a80-b0e6-11ea-9582-f4ff11ecfe0a.png" width="40%"></img>


### 추가된 product 확인 -> 11, 12번째 product 추가

http://localhost:9090/api/v1/products  => GET Method

<img src="https://user-images.githubusercontent.com/48197531/84901139-03be6f00-b0e6-11ea-8b24-9dcd753ffd0e.png" width="40%"></img>

------------------------------------

### id에 해당되는 product 보기

http://localhost:9090/api/v1/products/5 => GET Method

<img src="https://user-images.githubusercontent.com/48197531/84901145-0620c900-b0e6-11ea-9c40-8abf60614db6.png" width="40%"></img>

----------------------------------------

### category에 해당되는 product 보기 (아래 사진에서는 Electronics에 해당되는 product들을 확인한다)

http://localhost:9090/api/v1/products/category/Electronics => GET Method

<img src="https://user-images.githubusercontent.com/48197531/84901151-07ea8c80-b0e6-11ea-8625-2b7484b2d594.png" width="40%"></img>

---------------------------

### id에 해당하는 product 정보 수정(아래 사진에서는 id가 1인 product를 정보 수정하였다)

http://localhost:9090/api/v1/products/1 => PUT Method

<img src="https://user-images.githubusercontent.com/48197531/84901154-091bb980-b0e6-11ea-91a8-9379c90d74ab.png" width="40%"></img>

### id가 1인 product 정보가 수정된 것을 확인

http://localhost:9090/api/v1/products => GET Method

<img src="https://user-images.githubusercontent.com/48197531/84901160-0ae57d00-b0e6-11ea-8e27-c9a09c8c9cf8.png" width="40%"></img>

--------------------------------------

### id가 1인 product를 삭제

http://localhost:9090/api/v1/products/1 => DELETE Method

<img src="https://user-images.githubusercontent.com/48197531/84901167-0d47d700-b0e6-11ea-9b36-abc8169ea072.png" width="40%"></img>

### id가 1인 product 삭제 확인

<img src="https://user-images.githubusercontent.com/48197531/84901173-0f119a80-b0e6-11ea-882c-3c34c2e4ca00.png" width="40%"></img>

---------------------------------------

### spring boot의 actuator를 활용하여 Products REST API에 대한 URL Mapping 정보

      방법 : application.properties 파일에 
        -> management.endpoints.web.exposure.include= mappings 추가

http://localhost:9090/actuator/mappings

<img src="https://user-images.githubusercontent.com/48197531/84901183-10db5e00-b0e6-11ea-96a3-859bbe15292c.png" width="60%"></img>