# **User**

## **회원가입 [int signUp(User *u[], int count)]**
![image](https://github.com/2023OSSL3576/shopingmall/assets/130719395/02766b89-88ba-458d-b4d1-436151977a64)
![image](https://github.com/2023OSSL3576/shopingmall/assets/130719395/fdee5f81-6ef4-4f93-8c7c-f2167f5567e8)
* 회원가입하는 함수
* 아이디(10글자 이내, 띄어쓰기 미포함)
* 비밀번호(12글자 이내, 띄어쓰기 미포함)
* 전화번호(11글자 이내, 띄어쓰기 미포함, -없이 숫자만)
* 이름(29바이트 이내)
* 취소 시 -1 입력

## **회원정보 수정 [void updateUser(User *u[], int count)]**
![image](https://github.com/2023OSSL3576/shopingmall/assets/130719395/f601f64b-353d-40ea-a09f-ecb9fed64121)
* 가입한 회원의 정보를 수정하는 함수
* 회원 아이디, 비밀번호 입력

![image](https://github.com/2023OSSL3576/shopingmall/assets/130719395/3e04762d-5cbd-43cd-9cfb-7ce63c552b58)
![image](https://github.com/2023OSSL3576/shopingmall/assets/130719395/c3e47338-2aa4-40ac-8aea-06fe8264f394)
![image](https://github.com/2023OSSL3576/shopingmall/assets/130719395/024ae449-33ee-4302-ab2c-a9b4ea5a6121)
![image](https://github.com/2023OSSL3576/shopingmall/assets/130719395/fe4ab03b-de4e-41a2-b923-dbcffaf75821)
* 1번: 비밀번호 수정
* 2번: 전화번호 수정
* 3번: 이름 수정

## **회원 탈퇴 [void withdrawal(User *u[], int count)]**
![image](https://github.com/2023OSSL3576/shopingmall/assets/130719395/211f635d-3b8a-4130-be17-181d281b9200)
* 회원 탈퇴를 위한 함수
* 삭제하려는 아이디, 비밀번호 입력

## **로그인 [int signIn(User *u[], int count)]**
![image](https://github.com/2023OSSL3576/shopingmall/assets/130719395/d19a7920-f6a4-4588-899d-325210384ab7)
* 로그인을 위한 함수
* 회원 아이디, 비밀번호 입력

# **Product**

## **상품 담기 [int addProduct(Product *p)]**
![image](https://github.com/2023OSSL3576/shopingmall/assets/130719395/5cddc2e4-216a-487a-9f2b-88f11dc40e8f)
* 장바구니에 상품을 담는 함수
* 상품명, 가격, 상품 타입 입력

## **상품 조회 [void readProduct(Product *p[], int count)]**
![image](https://github.com/2023OSSL3576/shopingmall/assets/130719395/2e8334e8-a7cd-4b1f-9e31-d0b2f71d28cf)
* 장바구니에 담은 상품을 조회하는 함수

## **상품 삭제 [int deleteProduct(Product *p[], int count)]**
![image](https://github.com/2023OSSL3576/shopingmall/assets/130719395/4a4ac665-4e07-4b8a-958d-a21e079cc5f9)
* 장바구니에 담은 상품을 삭제하는 함수

![image](https://github.com/2023OSSL3576/shopingmall/assets/130719395/0ce6302f-0fcc-4b88-9d0d-fe1b970b9d48)

*결과

## **상품 수정 void updateProduct(Product *p[], int count)[]**
![image](https://github.com/2023OSSL3576/shopingmall/assets/130719395/fd251b1c-98b4-4592-be38-9145cc1856a2)
* 장바구니에 담은 상품을 수정하는 함수
* 상품명, 가격, 상품 타입 입력

![image](https://github.com/2023OSSL3576/shopingmall/assets/130719395/47b423ac-91c0-44af-b35b-0330a56656cc)

*결과

## **쿠폰 조회 [void showCoupon()]**
![image](https://github.com/2023OSSL3576/shopingmall/assets/130719395/1517a02b-295e-435b-802e-9e159612f911)
* 보유 중인 쿠폰 내역을 보여주는 함수

## **결제 [void payProduct(Product *p[], int count)]**
![image](https://github.com/2023OSSL3576/shopingmall/assets/130719395/ca729bce-61f0-49bc-a8a2-9888b48ea850)
* 장바구니에 담은 상품의 결제 비용을 출력하는 함수
* 가장 많이 할인되는 쿠폰을 자동적용 