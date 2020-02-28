## 게시판 CRUD

#### 1. 스펙사항

* 게시판은 추가/변경/삭제는 `"관리자"`만이 가능하다

  * 관리자확인은 세션 쿠키를 파싱해서 가져온 userID를 통해 회원타입을 확인하여 수정하게 한다. 

  * 관리자로그인시에만 게시판 추가/ 이름변경/ 게시판 삭제등 관리자가 관리가능한 기능의 버튼이 노출된다.

  * 에러처리 - 관리자가 아닌 유저의 강제 관리자 메뉴 접근시 검사하는 부분입니다.

    ~~~java
    @SneakyThrows
      public static boolean isAdmin(UserDTO frontEndUserData) {
        boolean isValid = frontEndUserData.getUserType().equals("관리자");
        if (!isValid) {
          throw new AuthorityValidException("관리자권한에 접근하였습니다.");
        }
        return true;
      }
    ~~~

    * 기본적으로 회원의 정보는 인터셉터에서 가져오며 관리자가 아닌 유저의 강제 관리자 권한 접근시 경고창을 띄우며 자동 로그아웃 시킵니다.

* 게시판은 전체적으로 SPA 구조로 페이지 동작을 구현하여 페이지 전환없이 게시판 서비스 이용이 가능합니다.

#### 2. 게시판 추가

* 게시판 추가시에 디비에 업로드 되며 board_id는 칼럼에 `auto_increment`속성을 추가하여 1부터 순차적으로 갖게되며 id는 `모든 고객사 게시판들에 대하여 유니크`하다. 

* 게시판 추가시에 탭 맨끝에 추가가 가능하다.

* 에러처리 - 글자수 (프론트엔드)

  * 게시판 글자수는 150 글자로 제한됩니다.
    ![image](https://user-images.githubusercontent.com/36303777/75303287-a460f880-5883-11ea-8082-c355c3893fdb.png)
  * 위와같이 글자수가 책정됩니다.
  * 글자수 초과시
    ![image](https://user-images.githubusercontent.com/36303777/75303338-cf4b4c80-5883-11ea-8a35-2d41d7d7ac27.png)
  * 해당경고창을 띄우며 초과된 글자수를 잘라줍니다.
    ![image](https://user-images.githubusercontent.com/36303777/75303445-15081500-5884-11ea-974f-0b28696d6ea7.png)

* 에러처리 - 글자수 (백엔드)

  ~~~java
  //LengthCheckUtils.java
  
  static final int BOARD_NAME_LIMIT_LENGTH = 150;   //게시판 이름 글자수 제한
  
  @SneakyThrows
    public static void validateBoardName(BoardDTO board){
      if(board.getBoardName().getBytes().length>BOARD_NAME_LIMIT_LENGTH){
        throw new InputValidException("게시판 이름 글자수를 초과하였습니다.");
      }
    }
  ~~~

  위와같은 글자수 처리 util을 이용하여 글자수 체크후 초과시 에러를 반환하여 유저에게 경고창을 띄워줍니다.

#### 3. 게시판 삭제

* 게시판 삭제시에 체크박스 선택을 통해 동시 다중 삭제가 가능하다.
* 게시판 삭제시에 해당 게시판 내에 모든 게시글 및 댓글은 삭제된다.
* 에러처리 - 이미 삭제된 게시물 삭제시도 시 에러메시지 출력

#### 4. 게시판 수정

* 이름 변경이 가능하다. 변경된 데이터에 한해 디비 update를 진행한다.
* 게시판 및 게시글 조회

#### 5. 게시물 목록

* 게시물 조회시 작성자 이름을 확인할수 있게 하기위해 comments 와 user테이블에서 userid 가 일치하는 user name 을 가져옵니다.

* 게시판 탭클릭시 게시물 목록을 조회할수 있습니다.

  ![image](https://user-images.githubusercontent.com/36303777/75502464-313bbb80-5a16-11ea-8937-056b97b94416.png)

* 게시판 목록은 게시판 페이징을 통해 10개씩만 받아오면 다음 목록은 페이지 번호 클릭을 통해 받아올수 있습니다.

  * [게시판 페이징]([https://github.com/han-sy/intern-2020/wiki/%EA%B2%8C%EC%8B%9C%ED%8C%90-%ED%8E%98%EC%9D%B4%EC%A7%95](https://github.com/han-sy/intern-2020/wiki/게시판-페이징))

* 게시판 목록에서는 댓글수,  조회수 등의 추가정보를 확인할수 있습니다.

  * [조회수 구현방법]([https://github.com/han-sy/intern-2020/wiki/%EA%B8%B0%EB%8F%85%EA%B8%B0%EB%8A%A5&-%EC%A1%B0%ED%9A%8C%EC%88%98](https://github.com/han-sy/intern-2020/wiki/기독기능&-조회수))

#### 6. 게시물 조회

* 게시물 목록에서 게시글조회시에는 동시에 아래 작업들이 수행됩니다.
  * 게시물 내용 불러오기 
  * 해당게시물의 첨부파일 목록 불러오기
  * 게시물의 댓글 컨텐츠(댓글 목록, 댓글 입력창, 댓글갯수 등) 받아오기

