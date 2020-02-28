## 기능 ON/OFF

### 스펙사항

* 관리자 로그인시에만 기능 ON/OFF가 가능합니다.
  * 관리자외 회원의 로그인 시에는 아래와같은 "사용중인 기능" 이라는 드롭다운이 보이지않습니다. 
* 새로운 기능을 추가시 자동적으로 체크 목록에 추가되어 보입니다.
* 다수 기능을 동시에 수정시 한번에 적용되며 "사용중인 기능" 드롭다운 메뉴 하단에서 확인가능합니다.
* 기능 조회는 아래사진과 같이 가능합니다.
  ![image](https://user-images.githubusercontent.com/36303777/73608867-54d43780-460b-11ea-9b1e-372e7543a9c4.png)
* 기능변경은 아래사진과 같이 보입니다.
  ![image](https://user-images.githubusercontent.com/36303777/75503338-bde77900-5a18-11ea-9bcc-9c905ff3d8fb.png)

* 댓글 off 시 댓글이 필요한 추가기능은 숨겨집니다. 또한 보이지 않는 기능들은 모두 off 상태입니다.
  ![image](https://user-images.githubusercontent.com/36303777/75503376-cfc91c00-5a18-11ea-9feb-b0f6dc913945.png)

### 테이블 구조

* ![image](https://user-images.githubusercontent.com/36303777/75503001-c0959e80-5a17-11ea-9328-eb27b243ad10.png)

* 기능 목록을 조회하는 SQL 

  * functions테이블에 새로운 기능을 추가시 관리자 기능 on/off 화면에 바로 반영되도록 설계하였습니다.

  ~~~sql
  SELECT FUNCTION.function_id                              AS functionId,
             IF(ISNULL(functioncheck.company_id), FALSE, TRUE) AS functionOn,
             FUNCTION.function_name                            AS functionName,
             functioncheck.function_data                       AS functionData
      FROM functions FUNCTION
             LEFT OUTER JOIN functions_check functioncheck
                             ON FUNCTION.function_id = functioncheck.function_id
                               AND functioncheck.company_id = #{companyId};
  ~~~

* 위의 쿼리 실행시 아래와 같이 보입니다. FunctionDTO 와 일치하는 왼쪽과 같은 결과를 받을수 있게되고 **유연하게 function 추가와 on/off를 진행**할수 있습니다.

![image](https://user-images.githubusercontent.com/36303777/75503084-05b9d080-5a18-11ea-8937-21fafd804914.png)



### vFunction 검증 방법

* **프론트엔드**
  1. 일차적으로 function class **전역** **인스턴스를** **통해** 해당 기능이 on 일시 사용될 기능 component를 노출시킵니다.
  2. 기능 변경 시 기능들의 setter들을 한번에 실행시키는 함수를 통해 전역 인스턴스에 업데이트 시킵니다.

* **백엔드**
  1. 특정 기능 사용시 function의 on여부를 체크하게되며 사용하지 않는 기능 시 FunctionValidException으로 에러처리를 넘깁니다.
  2. FunctionValidException에서는 유저의 인위적인 변경이라 여겨 alert메시지 출력 후 로그아웃 시킵니다.