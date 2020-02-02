* ## 기능 ON/OFF

  * 관리자 로그인시에만 기능 ON/OFF가 가능합니다.

    * 관리자외 회원의 로그인 시에는 아래와같은 "사용중인 기능" 이라는 드롭다운이 보이지않습니다. 

  * 새로운 기능을 추가시 자동적으로 체크 목록에 추가되어 보입니다.

  * 기능 목록을 조회하는 SQL 

    * boardfunction 테이블에 새로운 기능을 추가시 관리자 기능 on/off 화면에 바로 반영되도록 설계하였습니다.

    ~~~sql
    SELECT boardfunction.function_id           AS functionID,
           Ifnull(functioncheck.company_id, 0) AS companyID,
           boardfunction.function_name         AS functionName,
           functioncheck.function_data         AS functionData
    FROM   boardfunction boardfunction
           LEFT OUTER JOIN functioncheck functioncheck
                         ON boardfunction.function_id = functioncheck.function_id
                                   AND functioncheck.company_id = #{companyID};
    ~~~

  * 다수 기능을 동시에 수정시 한번에 적용되며 "사용중인 기능" 드롭다운 메뉴 하단에서 확인가능합니다.

  * 기능 조회는 아래사진과 같이 가능합니다.
    ![image](https://user-images.githubusercontent.com/36303777/73608867-54d43780-460b-11ea-9b1e-372e7543a9c4.png)

  * 기능변경은 아래사진과 같이 보입니다.
    ![image-20200202223245701](C:\Users\dongwook\AppData\Roaming\Typora\typora-user-images\image-20200202223245701.png)

  

  * 관리자 이외의 인원의 기능 on/off 방지
    * 가장 중요한 것은 관리자 이외의 인원이 디비로 기능 on/off 업데이트를 진행하는것이라고 생각되었습니다.
    * 결과적으로 타인이 해당 관리자 계정에 접속이 불가하다면 악의적인 변경이 불가하다고 생각하며
    * 관리자외 로그인시에는 해당메뉴가 보이지 않기 때문에
    * **관리자 여부 확인을 통해 관리자가 접근가능한 메뉴들을 hidden으로 처리하여 일반 사용자는 접근이 불가하도록 하였습니다.**



#### 추후 개발 추가 사항

* 디비에 첨부 파일 용량 제한 등 boolean 값을 제외한 사항들은 boardfunction 테이블에 새로운 data 칼럼을 추가한 상태이고 이칼럼에 기재할생각입니다.
* 하지만 UI에서 유동적으로 입력받기위해서는 java에서 따로 별개의 처리를 하던지 디비에 변화를 줘서 입력을 바꿀수 있도록 해야 될거 같습니다. 