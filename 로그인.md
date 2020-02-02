# JWT(JSON Web Token) 로그인

### JWT?

* **JWT 구조: [HEADER], [PAYLOAD], [SIGNATURE]로 구성 되어 있다.**

  * HEADER: Token을 어떻게 해석해야 하는지 명시
  * PAYLOAD: Token에 포함할 내용(회원정보), 누구나 decode가 가능하여 중요내용은 넣으면 안된다.
  * SIGNATURE: [HEADER]와 [PAYLOAD]를 붙여 서버의 'secret'키와 함께 헤더에서 지정한 알고리즘으로 암호화한다.

  

  ![image](https://user-images.githubusercontent.com/43199300/73239122-8ea5d800-41de-11ea-95f8-8e9c2f3c7268.png)

* **장점**

  * 데이터베이스 I/O가 거의 없으며, 서비스를 Stateless하게 만들 수 있다.
  * 서버 확장문제에서 자유롭다.
  * XSS나 쿠키 위변조를 막을 수 있다.

* **단점**

  * 쿠키탈취는 비밀번호를 탈취당하는 것과 똑같기에 해결 방법이 없다.
  * 서버에서 클라이언트 각각의 토큰을 강제로 만료시키지 못한다.
    * 하지만 'secret'키를 변경함으로써 전체 클라이언트의 토큰을 만료시킬 수 있다.

#### 1. 스펙사항

* 가입이 구현되어 있지 않아 User의 password는 DB에 암호화되어 저장되지않는다. (더미데이터를 사용한다.)
  * 가입이 구현된다면 가입 시 password를 암호화하여 DB에 저장 후, 로그인 요청시에 요청이 온 password를 암호화한 후 데이터베이스에 저장된 유저의 비밀번호와 비교할 예정이다.
* 현재 쿠키의 유효시간은 1시간으로 설정하였다.
* XSS를 막기 위해 쿠키에 Httponly(true)를 적용하여 HTTP통신에만 사용하도록 하였다.
* Interceptor를 만들어서 해당 Token이 유효한지 검증한 후에 Controller로 이동하도록 하였다.
  * (단, 첫 login페이지는 제외한다. 자동 로그인을 위해 이 곳에서는 Interceptor를 거치지않고 직접 Controller에서 쿠키를 검사하도록 하였다.)

#### 2. 프로세스

![image](https://user-images.githubusercontent.com/43199300/73239454-7aaea600-41df-11ea-83c7-5f4665b90c19.png)

#### 3. LoginCode Url

* [UserController.java](https://github.com/han-sy/intern-2020/blob/feature/postAjax/blockboard/src/main/java/com/board/project/blockboard/controller/UserController.java)
* [JwtService.java](https://github.com/han-sy/intern-2020/blob/feature/postAjax/blockboard/src/main/java/com/board/project/blockboard/service/JwtService.java)
* [UserService.java](https://github.com/han-sy/intern-2020/blob/feature/postAjax/blockboard/src/main/java/com/board/project/blockboard/service/UserService.java)