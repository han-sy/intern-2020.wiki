## 댓글

> 댓글과 답글은 아래와 같이 출력됩니다.

![image](https://user-images.githubusercontent.com/36303777/73610299-2d846700-4619-11ea-8289-d9198edfd36a.png)

#### 1. 댓글조회

* 댓글기능이 "ON"일 경우에만 조회가 가능합니다.
* 댓글 갯수를 조회할수 있습니다.
  * 댓글 갯수는 댓글갯수 + 답글개수 입니다. 
* 참조댓글id가 NULL인 경우 답글이아닌경우 게시물에 직접 댓글입니다.

#### 2. 댓글 추가

* 댓글 달기 버튼시 댓글 입력창으로 스크롤바 이동합니다. 

  * 중앙으로 이동하기위해 `현재 윈도우 높이의 절반만큼 빼서` 중앙으로 오도록 하였습니다.

    ~~~javascript
    var offset = $(".comment_input_container").offset().top - $(window).height() / 2;
        $(window).scrollTop(offset);
    ~~~

* 댓글 추가시에는  등록순으로 들어오게됩니다.

#### 3. 댓글 삭제

* 댓글 삭제는 댓글을 작성한 `작성자만이 삭제가 가능`합니다.
* 댓글을 삭제시에는 댓글의 답글들 또한 한꺼번에 삭제가 됩니다. 
* 해당 댓글을 참조하고있는 댓글(실제 답글) 삭제 -> 해당댓글 삭제 

#### 4. 댓글 수정

* 댓글을 수정 할시해당 댓글위치가 textarea + 수정버튼으로 구성된 창으로 변경됩니다.

* 댓글을 수정 시 엔터를 적용하기위해 아래와같이 구현하였습니다.

  * textarea -> DB 에 삽입시

    * `\n` -> `<br>` 로 변경  :  `.replace(/\n/g,"<br>");`
    * `/ /g`를 이용하면 replaceAll 기능 수행가능

  * DB -> textarea 시 

    * `<br>` -> `\n`로변경 : `.replace(/<br>/g,"\n");`

    

## 답글

#### 1. 답글조회

* 답글달기를 눌렀던 답글의 작성자를 참조하기위해 아래와 같이 댓글 정보를 추출하였습니다.

* 댓글의 작성자id와 유저id가 일치하는 정보를 통해 -> 작성자이름 추출

* 댓글의 참조한 유저 id와 일치하는 유저id -> 참조한 유저이름 추출

* 이를위해 LEFT OUTER JOIN을 두번 시행하였습니다. 

  ~~~sql
  SELECT comments.comment_id            AS commentID,
         comments.board_id              AS boardID,
         comments.post_id               AS postID,
         comments.user_id               AS userID,
         users.user_name                AS userName,
         comments.company_id            AS companyID,
         comments.comment_content       AS commentContent,
         comments.comment_register_time AS commentRegisterTime,
         comments.comment_referenced_id AS commentReferencedID,
         referenced_user.user_id        AS commentReferencedUserID,
         referenced_user.user_name      AS commentReferencedUserName
  FROM   comments comments
         LEFT OUTER JOIN users users
                      ON comments.user_id = users.user_id
         LEFT OUTER JOIN users referenced_user
                      ON comments.comment_referenced_user_id =
                         referenced_user.user_id
  WHERE  comments.comment_referenced_id = #{commentReferencedID};
  ~~~

  

#### 2. 답글 추가

* 답글추가시에 commentReferencedID는 답글하기를 누른시점의 최초의 댓글ID를 참조
* CommentReferencedUserID는 답글하기를 누른 답글/댓글의 작성자 userID
* 이런 구현 방법으로 총 depth 는 2개지만 댓글의 답글, 답글의 답글 작성이 가능하도록 하였습니다.

#### 3. 답글 삭제

* 댓글과 통일됩니다.

#### 4. 답글 수정

* 댓글과 통일됩니다.

## 구현시 어려웠던점

> 핸들바 적용 

기존의 template 함수를 사용할때도 comment 부분은 적용하지 않았는데 이유는 분기에 대한 구현이 어려웠기 때문입니다. 

그래서 if 문 이용을 위해 `helper함수`를 작성하였습니다. 

helper 함수를 통해 좀더 유연한 조건처리가 가능하였습니다.

그로 인해 handlebars 를 적용할때 댓글 on, off , 사용자 일치 확인등 조건이 다양한 상황에서도 핸들바를 적용할 수 있었습니다.

