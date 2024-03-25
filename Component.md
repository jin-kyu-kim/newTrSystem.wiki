
[전체 컴포넌트](https://github.com/jin-kyu-kim/newTrSystem/tree/main/front/src/components)

# 복합컴포넌트 

+ [복합컴포넌트](https://github.com/jin-kyu-kim/newTrSystem/tree/main/front/src/components/composite)
  + [프로젝트 조회 복합컴포넌트_SearchPrjctSet.js](https://github.com/jin-kyu-kim/newTrSystem/blob/main/front/src/components/composite/SearchPrjctSet.js)
   
      프로젝트를 조회하는데 공통적으로 사용되는 조회Set 이다. 
  
      Props - (callback , props, popup)
      * callback(fucntion) : 해당 set에서 취합 된 조회 내용을 사용할 함수
      * props(map) : 여러개가 연결된 컴포넌트 조합중에서 사용할 컴포넌트를 선택하는 함수 
      * popup(map) : (option)팝업이 존재할 때만 사용한다. 팝업의 속성 등을 정리한다. 


      [JSON활용 파라미터 설정 예시](https://github.com/jin-kyu-kim/newTrSystem/blob/main/front/src/pages/project/manage/ProjectListJson.json)
      [props  - searchParams / popup - popup ]
  + [게시글 입력양식_BoardInputForm](https://github.com/jin-kyu-kim/newTrSystem/blob/main/front/src/components/composite/BoardInputForm.js)
    ![BoardInputForm](https://github.com/jin-kyu-kim/newTrSystem/assets/160567060/9b7fb126-eb6d-4610-959c-f24a792cd702)

     게시글을 입력하기 위한 form

     Props - ({ edit, data, setData, attachments, setAttachments, attachFileDelete, typeChk, setTypeChk, editMode, newAttachments, setNewAttachments })
     * edit : 입력 항목에 대한 정보를 포함
     * data : 입력 form 객체
     * setData : 입력된 내용을 담기 위한 setState
     * attachments : 첨부파일 객체
     * setAttachments : 첨부된 파일을 담기 위한 setState
     * attachFileDelete : 수정 시에 첨부파일 개별 삭제에 필요한 함수
     * typeChk : 체크박스 값들의 정보를 포함한 객체
     * setTypeChk : 체크박스 변경 여부가 들어가는 setState
     * editMode : 등록과 수정을 구별하는 값
     * newAttachments : 수정 시에 기존 파일을 보여주기 위한 객체
     * setNewAttachments : 수정시에 기존 파일을 옮겨 담는 setState
# 단일컴포넌트

+ [단일컴포넌트](https://github.com/jin-kyu-kim/newTrSystem/tree/main/front/src/components/unit)

## INPUT 컴포넌트
  + [라벨_입력폼 CustomLabelValue](https://github.com/jin-kyu-kim/newTrSystem/blob/main/front/src/components/unit/CustomLabelValue.js)

    <img width="622" alt="CustomLabelValue" src="https://github.com/jin-kyu-kim/newTrSystem/assets/160567060/6f8f0f43-8fb1-4429-83bb-0c353fdde6dd">

    라벨과 입력 폼을 하나의 SET으로 묶어놓은 컴포넌트

    Props – ({props, onSelect, value, readOnly})

    * Props(map)
      * type : 데이터를 입력할 폼 타입. Ex) TextBox, ComboBox, NumberBox, DateBox
      * name : 입력폼 구분자로 key 값으로 사용
      * label : 입력폼 구분자로 화면에 표출되는 값으로 사용
      * required : true or false로 필수값 지정, 필수값 지정 시 유효값 체크하게 됨.
      * placeholder : 데이터가 없을 때 입력창에 표출될 텍스트
      * param : ComboBox로 타입을 지정시 ComboBox 데이터 표출위한 값
    * onSelect(function) : 입력폼 값을 선택/입력 후 발생할 함수
    * value(String) : 변경되는 입력컴포넌트의 값
    * readOnly(Boolean) : readOnly 여부를 true/false로 지정
       ![CustomLabelValue 2](https://github.com/jin-kyu-kim/newTrSystem/assets/160567060/24391596-2da3-4c88-9304-9aabbd79933e)
  ### COMBOBOX 컴포넌트

  + [콤보박스_CustomComboBox](https://github.com/jin-kyu-kim/newTrSystem/blob/main/front/src/components/unit/CustomComboBox.js)
  
    <img width="137" alt="CustomComboBox" src="https://github.com/jin-kyu-kim/newTrSystem/assets/160567060/0a163935-e4ae-4838-ac3e-27195bf700e8">

    코드값을 물고있어서 CODE_VALUE 쌍으로 이루어져 값 선택시 VALUE를 RETURN해주는 컴포넌트

    Props - ({props, onSelect, label, placeholder, value, readOnly, required})
    * props(map) : 컴포넌트에 들어갈 조회대상 테이블의 정보
    * onSelect(function) : 선택 후 발생할 함수
    * label (String) : 좌측에 붙는 라벨
    * placeholder(String) : placeholder값
    * value(object) : 값을 리턴해줄 곳
    * readOnly(boolean) : readOnly 여부
    * required (boolean) : 필수값 여부

  + [콤보박스_CustomCdComboBox](https://github.com/jin-kyu-kim/newTrSystem/blob/main/front/src/components/unit/CustomCdComboBox.js)

    <img width="217" alt="CustomCdComboBox" src="https://github.com/jin-kyu-kim/newTrSystem/assets/160567060/729d35be-542f-41d4-828c-83ae6842d426">

 
    사전에 정해진 코드값을 파라미터로 넘길 시 해당 코드에 대한 VALUE를 선택지로 넘겨주고, 값 선택시 코드를 RETURN해주는 컴포넌트

    Props - ({ param, placeholderText, onSelect, name, value, readOnly, between, label, required, showClearValue })
    * param (String) : 컴포넌트에 들어갈 조회대상 테이블의 정보
    * placeholderText(String) : placeholder값
    * onSelect(function) : 선택 후 발생할 함수
    * name (String) : 콤보박스의 이름
    * value (object) : 값을 리턴해줄 곳
    * readOnly(boolean) : readOnly 여부
    * between (boolean) : 코드값 between이 필요한 경우
    * label (String) : 좌측에 붙는 라벨
    * required (boolean) : 필수값 여부
  
  + [부서/이름/직급조회_CustomEmpComboBox](https://github.com/jin-kyu-kim/newTrSystem/blob/main/front/src/components/unit/CustomEmpComboBox.js)

    ![CustomEmpComboBox](https://github.com/jin-kyu-kim/newTrSystem/assets/160567060/98229702-9b45-4be6-9b1c-af1476328bb8)

    부서_이름_직급의 순서로 직원목록을 조회한다.

    Props – ({value, readOnly, onValueChange, useEventBoolean, showClearButton})
    * Values : 화면에 표현될 데이터 현재는 valueExpr="empId" 으로 고정되어 있음으로 value도 empId만 적용가능함.
    * readOnly(Boolean) : readOnly 적용여부
    * onValueChange : 값이 변경될 때 발생하는 함수
      * return : 선택값이 있으면 선택값으로 리턴하며, 초기화버튼 사용 시 빈 값 전달

       ![CustomEmpComboBox prop onValueChange return](https://github.com/jin-kyu-kim/newTrSystem/assets/160567060/39b6b831-7492-45c6-b514-306fcbfce714)
    * useEventBoolean(Boolean) : onValueChange 함수 실행여부
    * showClearButton(Boolean) : 초기화버튼 사용여부
  ### DATEBOX 컴포넌트
  + [날짜기한선택_CustomDateRangeBox](https://github.com/jin-kyu-kim/newTrSystem/blob/main/front/src/components/unit/CustomDateRangeBox.js)

    <img width="242" alt="CustomDateRangeBox" src="https://github.com/jin-kyu-kim/newTrSystem/assets/160567060/e25f45c5-a32c-4c9d-9f14-06d1bf9b5f46">

    날짜의 시작일자와 종료일자를 return해주는 컴포넌트 

    Props - ({ onStartDateChange, onEndDateChange })
    * onStartDateChange(function) : 시작일자 선택시 호출될 함수
    * onEndDateChange (function) : 종료일자 선택시 호출될 함수
  ### SELECTBOX 컴포넌트

  + [프로젝트자동조회_AutoCompleteProject](https://github.com/jin-kyu-kim/newTrSystem/blob/main/front/src/components/unit/AutoCompleteProject.js)
  
    ![AutoCompleteProject](https://github.com/jin-kyu-kim/newTrSystem/assets/160567060/70cc1cfd-e80c-48b4-b952-f92e8ad8db55)

    길고 복잡한 프로젝트명을 키워드만 입력해도 검색할 수 있도록 자동완성 기능을 제공하는 컴포넌트

    Props - ({placeHolderText, onValueChange})
      * placeHolderText : selectbox의 placeholder로 넣고 싶은 String 값

         ![AutoCompleteProject Prop placeHolderText](https://github.com/jin-kyu-kim/newTrSystem/assets/160567060/9e6a7f6b-a971-41a8-9904-c3714198c27b)

      * onValueChange : selectbox에 입력하는 값이 변경될 때 실행되는 함수

         ![AutoCompleteProject Prop onValueChange](https://github.com/jin-kyu-kim/newTrSystem/assets/160567060/d5ccf372-bb5f-4374-9b2f-ed6edb910444)

  + [직원명자동조회_AutoCompleteName](https://github.com/jin-kyu-kim/newTrSystem/blob/main/front/src/components/unit/AutoCompleteName.js)
    직원을 빠르게 검색할 수 있는 자도오안성 기능을 제공하는 컴포넌트 
    ![AutoCompleteName](https://github.com/jin-kyu-kim/newTrSystem/assets/160567060/def2d161-03fa-4b28-ba08-2252c6b1b4e6)

    Props - ({ placeholderText, onValueChange, readOnlyValue, value }) 
    * placeholderText : selectbox의 placeholder로 넣고 싶은 String 값

      ![AutoCompleteName Prop placeholderText](https://github.com/jin-kyu-kim/newTrSystem/assets/160567060/42a14e77-61f6-4e90-a19d-861c055da00a)
    * onValueChange : selectbox에 입력하는 값이 변경될 때 실행되는 함수

      ![AutoCompleteName Prop onValueChange](https://github.com/jin-kyu-kim/newTrSystem/assets/160567060/4409e6e2-82ed-46fc-86c4-d5678c8680fd)
    * readOnlyValue : 사용자가 값을 선택할 수 없는 읽기 전용 모드를 설정하는 Boolean 값
    * value : selectbox의 초기값 설정 및 사용자가 선택 및 입력한 값 변경 시 value 업데이트

## 테이블 컴포넌트

+ [기본테이블_CustomTable](https://github.com/jin-kyu-kim/newTrSystem/blob/main/front/src/components/unit/CustomTable.js)
    ![CustomTable](https://github.com/jin-kyu-kim/newTrSystem/assets/160567060/1cfd9aab-260c-4110-818e-d8721468cbba)

    그리드 형식의 기본 조회용 테이블

    Props – ({keyColumn, pageSize, columns, values, onRowDblClick, paging, summary, summaryColumn, onClick, wordWrap, onRowClick})
    * keyColumn(String): 테이블의 기준이 되는 컬럼명(Key값)
    * pageSize(int): 페이징 시 테이지 로우 수
    * columns(array): 테이블 헤더에 해당하는 컬럼항목들 배열
    * values(array): DataGrid 테이블애 표출되는 값
    * onRowDblClick(function): 테이블 row 더블 클릭 시 호출되는 함수
    * paging(booblean): 페이징 여부
    * summary(Boolean): 데이터 통계성 사용 여부
    * summaryColumn(array): 데이터 통계성을 낼 컬럼항목들 배열
    * onClick(function): 버튼 랜더링으로 생성된 버튼을 클릭 시 호출되는 함수
    * wordWrap(function): DataGrid의 wordWrapEnabled 속성(컬럼의 Width보다 데이터가 길 경우 자동으로 줄바꿈) 사용 여부
    * onRowClick(function) 테이블 row 클릭 시 호출되는 함수:
    ![CustomTable prop 1](https://github.com/jin-kyu-kim/newTrSystem/assets/160567060/5517ae52-938f-4624-9788-9e705d1f215c)
    ![CustomTable prop 2](https://github.com/jin-kyu-kim/newTrSystem/assets/160567060/a4973031-21d0-4371-854c-f215a86a5275)

+ [기본테이블_CustombudgetTable](https://github.com/jin-kyu-kim/newTrSystem/blob/main/front/src/components/unit/CustombudgetTable.js)

    ![customBudgetTable](https://github.com/jin-kyu-kim/newTrSystem/assets/160567060/d9c8b728-cf62-4c66-a5df-bdb20ad31b11)

    가로로 생성되는 형식의 조회용 테이블

    Props – ({header, column})
   * header(array): 테이블의 헤더에 해당하는 컬럼
   * column: DataGrid 화면에 표출되는 값

     <img width="425" alt="CustombudgetTable prop" src="https://github.com/jin-kyu-kim/newTrSystem/assets/160567060/60046335-8f57-4ba7-a5c3-665722fb6ed0">

+ [세로형 테이블_CustomHorizontalTable](https://github.com/jin-kyu-kim/newTrSystem/blob/main/front/src/components/unit/CustomHorizontalTable.js)
  
  ![CustomHorizontalTable](https://github.com/jin-kyu-kim/newTrSystem/assets/160567060/6a1e5c9c-3500-4f32-99d0-da2c89604bea)

  세로로 데이터가 표출되는 테이블. 4열 구조(header : data, header: data)

  Props - ({ headers, column })
  * Headers : Header에 대한 정보를 담는다. Array-object구조 \[ { },{ } \]

    ![CustomHorizontalTable Headers](https://github.com/jin-kyu-kim/newTrSystem/assets/160567060/4a765fe2-1865-4020-b2b9-c52d985f08e3)

  * Column : 해당 해더에 대한 데이터의 정보를 담는다. object구조 { }

    ![CustomHorizontalTable column](https://github.com/jin-kyu-kim/newTrSystem/assets/160567060/e6ec5959-62c4-41f6-8630-ccd74c4f2b85)

+ [행추가테이블_CustomAddTable](https://github.com/jin-kyu-kim/newTrSystem/blob/main/front/src/components/unit/CustomAddTable.js)
    ![image](https://github.com/jin-kyu-kim/newTrSystem/assets/160567060/1a43dcb0-6847-4998-8650-b9d13ec98c05)
    Datagrid에 버튼 클릭으로 행을 추가하여 내용을 작성할 수 있는 컴포넌트 
    Props - ({ columns, values, pagerVisible, prjctId, json, bgtMngOdrTobe, cdValues })
     * columns : Datagrid의 Column 컴포넌트를 설정하는 값
     ![CustomAddTable Prop columns](https://github.com/jin-kyu-kim/newTrSystem/assets/160567060/25583ba9-4d4e-45c9-aa20-906caa9213ad)
     * values : 부모 창에서 받아오는 데이터
     ![CustomAddTable Prop Values](https://github.com/jin-kyu-kim/newTrSystem/assets/160567060/f4d63e84-0a52-4e1e-9eaf-616f1fce5fe0)
     * pagerVisible : 페이징 컨트롤을 화면 표시 여부를 설정하는 Boolean 값
     * prjctId : 작업하려는 프로젝트의 ID 값
     * json : 사용하려는 속성 값들을 담고 있는 Json 파일을 import 한 값
     * bgtMngOdrTobe : 작업 중인 프로젝트에 승인 요청 중인 내역이 있는지 확인을 위해 파라미터로 넘기는 차수
     * cdValues : 코드값을 사용하는 combo 타입 Column에 표기할 코드값의 명칭 데이터
     ![CustomAddTable 2](https://github.com/jin-kyu-kim/newTrSystem/assets/160567060/a3bf98a7-24a2-458b-b17d-6252cea28b5d)
     ![CustomAddTable 3](https://github.com/jin-kyu-kim/newTrSystem/assets/160567060/73d69bfe-9b68-44ba-b1cc-0e6ce4fa3bc8)


+ [원가성테이블_CustomCostTable](https://github.com/jin-kyu-kim/newTrSystem/blob/main/front/src/components/unit/CustomCostTable.js)
    ![CustomCostTable](https://github.com/jin-kyu-kim/newTrSystem/assets/160567060/a8989482-ccba-40be-9bb0-b9a94086d145)

    그리드 오른쪽 하단의 행 추가 버튼을 눌러 행을 한줄씩 추가하며, 필요한 월의 수만큼 유동적으로 컬럼을 그려주는 테이블

    Props – ({columns, values, json, ctrtYmd, stbleEndYmd, prjctId, bgtMngOdrTobe,})

    * columns : Datagrid의 고정 컬럼에 대한 정보

      ![CustomCostTable Prop columns](https://github.com/jin-kyu-kim/newTrSystem/assets/160567060/f8291fe1-2f6e-4e53-9947-87c91ce81364)

      ![CustomCostTable Prop columns2](https://github.com/jin-kyu-kim/newTrSystem/assets/160567060/be39afc9-d6af-41bb-9fa6-fd4f98ab8a13)

    * values : Datagrid에 들어갈 정보 array-object \[{}\] 데이터가 온다.

      ![CustomCostTable Prop values](https://github.com/jin-kyu-kim/newTrSystem/assets/160567060/46c3179e-28d5-4095-8002-dd0fe1d7c15f)

    * json : 호출하는 부모창쪽의 json정보 테이블 및 팝업에 대한 정보가 들어있다.

      ![CustomCostTable Prop json](https://github.com/jin-kyu-kim/newTrSystem/assets/160567060/fbd23aba-a291-44ec-b4ea-82bd761f2c95)

      ![CustomCostTable Prop json 2](https://github.com/jin-kyu-kim/newTrSystem/assets/160567060/5ca04777-73cc-49d9-a766-910a17320153)
    * ctrtYmd : 사업시작일자 ex)“2024-01-11” (사업시작일자와 경비사용종료일자로 컬럼 열의 개수를 유동적으로 그려낸다. )
    * stbleEndYmd : 경비사용종료일자 ex)”2024-05-12” (사업시작일자와 경비사용종료일자로 컬럼 열의 개수를 유동적으로 그려낸다. )
    * prjctId : 해당 프로젝트의 id값 string
    * bgtMngOdrTobe : 해당프로그램의 tobe차수 string

+ [편집용 목록테이블_CustomEditTable](https://github.com/jin-kyu-kim/newTrSystem/blob/main/front/src/components/unit/CustomEditTable.js)
    ![CustomEditTable](https://github.com/jin-kyu-kim/newTrSystem/assets/160567060/fe0ed12c-0027-45ba-8a95-40a3bfccb9ba)
    데이터 row의 입력, 수정, 삭제가 모두 가능한 테이블로, 입력폼으로 등록과 수정이 가능

    Props - ({ keyColumn, columns, values, tbNm, handleYnVal, masterDetail, doublePk })
     * keyColumn : DataGrid 각 row의 key값이며, row 수정과 삭제 시에 사용
     * columns : DataGrid의 제목행의 열 정보가 담긴 값. 필드명과 editType, validation 정보를 포함
     * values : DataGrid에 표출되는 데이터
     * tbNm : 입력, 수정, 삭제에 필요한 테이블 명
     * handleYnVal : editType이 toggle인 경우 별도로 해당 값을 제어하는 함수
     * masterDetail : 해당 row에 해당하는 하위 내용이 있을 경우 사용

     ![CustomEditTable Prop masterDetail](https://github.com/jin-kyu-kim/newTrSystem/assets/160567060/14108874-9feb-4d8f-87d7-6ddd098e4994)
     * doublePk: pk가 2개인 경우 필요한 props

## 기타 컴포넌트

  + [월별 달력_Calendar](https://github.com/jin-kyu-kim/newTrSystem/blob/main/front/src/components/unit/Calendar.js)
    ![Calendar](https://github.com/jin-kyu-kim/newTrSystem/assets/160567060/34e2b22f-a43a-4e81-9e6f-acc44f90ae15)
    화면에 표현할 데이터를 전달받아 달력의 형태로 표현한다.

    Props – ({values, headerToolbar, initialView, initCssValue, searchEvent})

    * Values\[\] : 화면에 표현될 json 데이터
      * \[title : calandar안에 표현될 데이터,  
              date : 데이터를 표현하고싶은 일자(YYYYMMDD)\]

    * headerToolbar\[\] : 헤더에 표현될 버튼 리스트
      * 항목 : \[left, center, right\] : \[prevYear, nextYear, title, prev, next\]

        ![Calendar prop headerToolbar](https://github.com/jin-kyu-kim/newTrSystem/assets/160567060/49f134ac-7574-4025-a446-5ab2bce1f923)
    * initialView\[\] : 화면 최초 로드 시 보여질 calendar 유형  (리스트, 일별, 주별, 월별)
    * initCssValue(string) : FullCalendar css 변경 희망 시 해당 컴포넌트를 묶을  
        &lt;div&gt; 태그의 className 해당값 설정 후 css 파일에 원하는 코드 추가필요 [참조](https://github.com/jin-kyu-kim/newTrSystem/blob/main/front/src/components/unit/Calendar.css)
    * searchEvent\[\] : 이동하고 싶은 년월
    * 필수항목 : searchDate(MM), searchYear(YYYY)

   + [스케줄러(회의실)_CustomScheduler](https://github.com/jin-kyu-kim/newTrSystem/blob/main/front/src/components/unit/CustomScheduler.js) 

     ![CustomScheduler](https://github.com/jin-kyu-kim/newTrSystem/assets/160567060/a4a4eed1-2c09-49ea-b123-927b12a337c6)
     일정을 스케줄의 형태로 관리한다.
     
     Props – ({mtgRoomList, mtgRoomRsvtAtdrnList, mtgCodeList, empList})
     * mtgRoomList¸ mtgRoomRsvtAtdrnList, mtgCodeList, empList\] 해당 props는 단순 코드값 및 목록 데이터로 추후 업데이트 필요시 복합배열으로 통합 해야함.
     * mtgRoomList \[\] : 일정표현에 사용될 데이터
       * \[text: 일정표시내용,  
        startDate : 일정 시작일자,  
        endDate : 일정 종료일자\]

         ![CustomScheduler Prop mtgRoomList](https://github.com/jin-kyu-kim/newTrSystem/assets/160567060/0a624632-99a3-4613-b71c-178aa58fb54a)
     * mtgRoomRsvtAtdrnList \[\] : 상세입력화면 표현에 사용될 회의참석자 데이터
     * mtgCodeList \[\] : 상세입력화면 표현에 사용될 회의실코드 데이터
     * empList \[\] : 상세입력화면 표현에 사용될 직원목록 데이터
  
  + [HTML 편집기_HtmlEditBox](https://github.com/jin-kyu-kim/newTrSystem/blob/main/front/src/components/unit/HtmlEditBox.js)
    ![HtmlEditBox](https://github.com/jin-kyu-kim/newTrSystem/assets/160567060/97e6963d-ff4e-4cb8-92a6-81c3391bb86a)
    내용 입력 시 사용하는 Html 편집기

    Props - ({ column, data, setData, placeholder, value })
     * column : 입력한 데이터의 저장을 위한 컬럼명
     * data : 입력 form 객체
     * setData : 입력된 내용을 담기 위한 setState
     * placeholder : 입력되기 전 보이는 placeholder
     * value : 수정을 위해 필요한 데이터

  + [엑셀업로드_ExcelUpload](https://github.com/jin-kyu-kim/newTrSystem/blob/main/front/src/components/unit/ExcelUpload.js)
  
     <img width="191" alt="ExcelUpload" src="https://github.com/jin-kyu-kim/newTrSystem/assets/160567060/b329fcdc-5ad2-4eff-847f-016b264da005">
     
     Excel형식의 파일 (.xlsx, .xls, .csv)을 선택 후 업로드 버튼을 누르면 Json 형태로 변환해주는 컴포넌트

     Props - ({excel, setExcel})

      * excel: 생성된 Json을 담아줄 변수
      * setExcel: 위 변수의 set 함수