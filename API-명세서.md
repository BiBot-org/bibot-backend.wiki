User Service
============

Public
------

<table data-layout="default" data-local-id="11fafe88-612d-4115-b3fe-1ab873a70042" class="confluenceTable"><colgroup><col style="width: 78.0px;"><col style="width: 75.0px;"><col style="width: 127.0px;"><col style="width: 48.0px;"><col style="width: 149.0px;"><col style="width: 174.0px;"><col style="width: 109.0px;"></colgroup><tbody><tr><th class="confluenceTh"><p><strong>식별 코드</strong></p></th><th class="confluenceTh"><p><strong>이름</strong></p></th><th class="confluenceTh"><p><strong>URI</strong></p></th><th class="confluenceTh"><p><strong>Method</strong></p></th><th class="confluenceTh"><p><strong>Parameter</strong></p></th><th class="confluenceTh"><p><strong>Return</strong></p></th><th class="confluenceTh"><p><strong>비고</strong></p></th></tr><tr><td class="confluenceTd"><p>API-USER-OPEN-001</p></td><td class="confluenceTd"><p>초기 상태 확인</p></td><td class="confluenceTd"><p>/public/v1/user/isInit</p></td><td class="confluenceTd"><p>GET</p></td><td class="confluenceTd"><p></p></td><td class="confluenceTd"><div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl"><pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">{
  status : HttpStatus,
  data : boolean
  message : "SUCCESS"
}</pre></div></div></td><td class="confluenceTd"><p></p></td></tr><tr><td class="confluenceTd"><p>API-USER-OPEN-002</p></td><td class="confluenceTd"><p>이메일 확인</p></td><td class="confluenceTd"><p>/public/v1/user/email</p></td><td class="confluenceTd"><p>GET</p></td><td class="confluenceTd"><p></p></td><td class="confluenceTd"><div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl"><pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">{
  status : HttpStatus,
  data : userEmail
  message : "SUCCESS"
}</pre></div></div></td><td class="confluenceTd"><p></p></td></tr><tr><td class="confluenceTd"><p>API-USER-OPEN-003</p></td><td class="confluenceTd"><p>이메일 검증</p></td><td class="confluenceTd"><p>/public/v1/user/verify/email${email}</p></td><td class="confluenceTd"><p>GET</p></td><td class="confluenceTd"><p></p></td><td class="confluenceTd"><div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl"><pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">{
  status : HttpStatus,
  data : userEmail
  message : "SUCCESS"
}</pre></div></div></td><td class="confluenceTd"><p></p></td></tr><tr><td class="confluenceTd"><p>API-USER-OPEN-004</p></td><td class="confluenceTd"><p>이메일 검증</p></td><td class="confluenceTd"><p>/public/v1/user/email</p></td><td class="confluenceTd"><p>POST</p></td><td class="confluenceTd"><div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl"><pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">{
    email : string,
    verifyCode : number
}</pre></div></div></td><td class="confluenceTd"><div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl"><pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">{
  status : HttpStatus,
  data : boolean
  message : "SUCCESS"
}</pre></div></div></td><td class="confluenceTd"><p></p></td></tr><tr><td class="confluenceTd"><p>API-USER-OPEN-005</p></td><td class="confluenceTd"><p>이메일 검증</p></td><td class="confluenceTd"><p>/public/v1/user/verify/email</p></td><td class="confluenceTd"><p>POST</p></td><td class="confluenceTd"><div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl"><pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">{
    email : string,
    verifyCode : number
}</pre></div></div></td><td class="confluenceTd"><div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl"><pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">{
  status : HttpStatus,
  data : boolean
  message : "SUCCESS"
}</pre></div></div></td><td class="confluenceTd"><p>비밀번호 초기화용</p></td></tr><tr><td class="confluenceTd"><p>API-USER-OPEN-006</p></td><td class="confluenceTd"><p>비밀번호 초기화용</p></td><td class="confluenceTd"><p>/public/v1/password/reset/email</p></td><td class="confluenceTd"><p>POST</p></td><td class="confluenceTd"><div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl"><pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">{
    email : string,
    verifyCode : number
}</pre></div></div></td><td class="confluenceTd"><div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl"><pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">{
  status : HttpStatus,
  data : userId
  message : "SUCCESS"
}</pre></div></div></td><td class="confluenceTd"><p>비밀번호 초기화용</p></td></tr></tbody></table>

Service
-------

user
----

<table data-layout="default" data-local-id="69f1b28f-9a1d-40e2-ab6e-b8e478d453fb" class="confluenceTable"><colgroup><col style="width: 76.0px;"><col style="width: 78.0px;"><col style="width: 129.0px;"><col style="width: 49.0px;"><col style="width: 150.0px;"><col style="width: 170.0px;"><col style="width: 108.0px;"></colgroup><tbody><tr><th class="confluenceTh"><p><strong>식별 코드</strong></p></th><th class="confluenceTh"><p><strong>이름</strong></p></th><th class="confluenceTh"><p><strong>URI</strong></p></th><th class="confluenceTh"><p><strong>Method</strong></p></th><th class="confluenceTh"><p><strong>Parameter</strong></p></th><th class="confluenceTh"><p><strong>Return</strong></p></th><th class="confluenceTh"><p><strong>비고</strong></p></th></tr><tr><td class="confluenceTd"><p>API-USER-001</p></td><td class="confluenceTd"><p>유저 조회</p></td><td class="confluenceTd"><p>/api/v1/user</p></td><td class="confluenceTd"><p>GET</p></td><td class="confluenceTd"><p>id : string</p></td><td class="confluenceTd"><div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl"><pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">{
  status : HttpStatus,
  data : {
    id : string,
    firstName : string,
    lastName : string,
    profileUrl : string,
    email : string,
    duty : string
  },
  message : "SUCCESS"
}</pre></div></div></td><td class="confluenceTd"><p></p></td></tr><tr><td class="confluenceTd"><p>API-USER-002</p></td><td class="confluenceTd"><p>유저 정보 조회</p></td><td class="confluenceTd"><p>/api/v1/user/info</p></td><td class="confluenceTd"><p>GET</p></td><td class="confluenceTd"><p>id : string</p></td><td class="confluenceTd"><div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl"><pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">{
  status : HttpStatus,
  data : {
    bibotUser : {
          id : string,
          firstName : string,
          lastName : string,
          profileUrl : string,
          email : string,
          duty : string
       },
       department: {
          id : number,
          name : string
       } ,
       team : {
          id : number,
          name : string
       }
  }
  message : "SUCCESS"
}</pre></div></div></td><td class="confluenceTd"><p></p></td></tr><tr><td class="confluenceTd"><p>API-USER-003</p></td><td class="confluenceTd"><p>유저 프로필 사진 등록</p></td><td class="confluenceTd"><p>/api/v1/user/profile</p></td><td class="confluenceTd"><p>POST</p></td><td class="confluenceTd"><div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl"><pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">{
  profile_url : MultipartFile,
  id : String
}</pre></div></div></td><td class="confluenceTd"><div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl"><pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">{
  status : HttpStatus
  data : String
  message : "SUCCESS"
}</pre></div></div></td><td class="confluenceTd"><p></p></td></tr><tr><td class="confluenceTd"><p>API-USER-004</p></td><td class="confluenceTd"><p>유저 프로필 사진 삭제</p></td><td class="confluenceTd"><p>/api/v1/user/profile</p></td><td class="confluenceTd"><p>DELETE</p></td><td class="confluenceTd"><p>Id : String</p></td><td class="confluenceTd"><div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl"><pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">{
  status : HttpStatus
  data : String
  message : "SUCCESS"
}</pre></div></div></td><td class="confluenceTd"><p></p></td></tr><tr><td class="confluenceTd"><p>API-USER-005</p></td><td class="confluenceTd"><p>유저 프로필 사진 수정</p></td><td class="confluenceTd"><p>/api/v1/user/profile</p></td><td class="confluenceTd"><p>PUT</p></td><td class="confluenceTd"><div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl"><pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">{
  profile_url : MultipartFile,
  id : String
}</pre></div></div><p></p></td><td class="confluenceTd"><div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl"><pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">{
  status : HttpStatus
  data : String
  message : "SUCCESS"
}</pre></div></div></td><td class="confluenceTd"><p></p></td></tr></tbody></table>

Notice
------

<table data-layout="default" data-local-id="eb515f6a-6c58-4998-9d0e-afb879deebe8" class="confluenceTable"><colgroup><col style="width: 76.0px;"><col style="width: 78.0px;"><col style="width: 131.0px;"><col style="width: 48.0px;"><col style="width: 149.0px;"><col style="width: 170.0px;"><col style="width: 108.0px;"></colgroup><tbody><tr><th class="confluenceTh"><p><strong>식별 코드</strong></p></th><th class="confluenceTh"><p><strong>이름</strong></p></th><th class="confluenceTh"><p><strong>URI</strong></p></th><th class="confluenceTh"><p><strong>Method</strong></p></th><th class="confluenceTh"><p><strong>Parameter</strong></p></th><th class="confluenceTh"><p><strong>Return</strong></p></th><th class="confluenceTh"><p><strong>비고</strong></p></th></tr><tr><td class="confluenceTd"><p>API-USER-006</p></td><td class="confluenceTd"><p>공지사항 단건 조회</p></td><td class="confluenceTd"><p>/api/v1/notice</p></td><td class="confluenceTd"><p>GET</p></td><td class="confluenceTd"><p>id : string</p></td><td class="confluenceTd"><div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl"><pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">{
  status : HttpStatus,
  data : {
    id : number,
    title : string,
    content : string,
    type : string,
    createdBy : string,
    modifiedBy : string,
    regTime : string,
    updateTime : string,
    isDeleted : boolean
  },
  message : "SUCCESS"
}</pre></div></div></td><td class="confluenceTd"><p></p></td></tr><tr><td class="confluenceTd"><p>API-USER-007</p></td><td class="confluenceTd"><p>공지사항 검색</p></td><td class="confluenceTd"><p>/api/v1/notice/search</p></td><td class="confluenceTd"><p>GET</p></td><td class="confluenceTd"><p>title : string,</p><p>type : string,</p><p>page : number</p></td><td class="confluenceTd"><div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl"><pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">{
  status : HttpStatus,
  data : {
    content : {
      id : number,
      title : string,
      content : string,
      type : string,
      createdBy : string,
      modifiedBy : string,
      regTime : string,
      updateTime : string,
      isDeleted : boolean
    }[],
    pageNo : number,
    isLast : boolean,
    totalPage : number,
    totalElement : number
  },
  message : "SUCCESS"
}</pre></div></div></td><td class="confluenceTd"><p></p></td></tr><tr><td class="confluenceTd"><p>API-USER-008</p></td><td class="confluenceTd"><p>메인화면 공지사항 조회</p></td><td class="confluenceTd"><p>/api/v1/notice/main</p></td><td class="confluenceTd"><p>GET</p></td><td class="confluenceTd"><p></p></td><td class="confluenceTd"><div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl"><pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">{
  status : HttpStatus,
  data : {
      id : number,
      title : string,
      content : string,
      type : string,
      createdBy : string,
      modifiedBy : string,
      regTime : string,
      updateTime : string,
      isDeleted : boolean
    }[]
  message : "SUCCESS"
}</pre></div></div></td><td class="confluenceTd"><p>썸네일 목적</p></td></tr></tbody></table>

Admin
-----

### Init

<table data-layout="default" data-local-id="2e5d1699-0247-41cf-9a23-fd26d0bc39ca" class="confluenceTable"><colgroup><col style="width: 76.0px;"><col style="width: 77.0px;"><col style="width: 133.0px;"><col style="width: 51.0px;"><col style="width: 147.0px;"><col style="width: 168.0px;"><col style="width: 108.0px;"></colgroup><tbody><tr><th class="confluenceTh"><p><strong>식별 코드</strong></p></th><th class="confluenceTh"><p><strong>이름</strong></p></th><th class="confluenceTh"><p><strong>URI</strong></p></th><th class="confluenceTh"><p><strong>Method</strong></p></th><th class="confluenceTh"><p><strong>Parameter</strong></p></th><th class="confluenceTh"><p><strong>Return</strong></p></th><th class="confluenceTh"><p><strong>비고</strong></p></th></tr><tr><td class="confluenceTd"><p>API-USER-ADM-001</p></td><td class="confluenceTd"><p>서비스 초기설정</p></td><td class="confluenceTd"><p>/api/admin/v1/init</p></td><td class="confluenceTd"><p>POST</p></td><td class="confluenceTd"><div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl"><pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">{
  rootEmail : string;
  rootPassword : string;
  firstName : string;
  lastName : string;
  email : string;
  password : string;
  departmentList : {
    name : string;
    teams : string[]
  };
  rootTeamName : string;
}</pre></div></div></td><td class="confluenceTd"><div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl"><pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">{
  status : HttpStatus;
  data : boolean;
  message : "SUCCESS"
}</pre></div></div></td><td class="confluenceTd"><p>서비스 초기 설정 시 최초 1회 사용</p></td></tr></tbody></table>

### User

<table data-layout="default" data-local-id="0a19dff2-677c-4275-975b-a73794b2a40b" class="confluenceTable"><colgroup><col style="width: 72.0px;"><col style="width: 83.0px;"><col style="width: 131.0px;"><col style="width: 50.0px;"><col style="width: 150.0px;"><col style="width: 167.0px;"><col style="width: 107.0px;"></colgroup><tbody><tr><th class="confluenceTh"><p><strong>식별 코드</strong></p></th><th class="confluenceTh"><p><strong>이름</strong></p></th><th class="confluenceTh"><p><strong>URI</strong></p></th><th class="confluenceTh"><p><strong>Method</strong></p></th><th class="confluenceTh"><p><strong>Parameter</strong></p></th><th class="confluenceTh"><p><strong>Return</strong></p></th><th class="confluenceTh"><p><strong>비고</strong></p></th></tr><tr><td class="confluenceTd"><p>API-USER-ADM-002</p></td><td class="confluenceTd"><p>유저 단건 조회</p></td><td class="confluenceTd"><p>/api/admin/v1/user</p></td><td class="confluenceTd"><p>GET</p></td><td class="confluenceTd"><p>id : String</p></td><td class="confluenceTd"><div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl"><pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">{
  status : HttpStatus,
  data : {
    id : string,
    firstName : string,
    lastName : string,
    profileUrl : string,
    email : string,
    duty : string
  }
  message : "SUCCESS"
}</pre></div></div></td><td class="confluenceTd"><p></p></td></tr><tr><td class="confluenceTd"><p>API-USER-ADM-003</p></td><td class="confluenceTd"><p>유저 검색</p></td><td class="confluenceTd"><p>/api/admin/v1/user/search</p></td><td class="confluenceTd"><p>GET</p></td><td class="confluenceTd"><div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl"><pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">{
  departmentId : number;
  teamId : number;
  name : string
}</pre></div></div></td><td class="confluenceTd"><div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl"><pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">{
  status : HttpStatus,
  data : {
    content : {
       bibotUser : {
          id : string,
          firstName : string,
          lastName : string,
          profileUrl : string,
          email : string,
          duty : string
       },
       department: {
          id : number,
          name : string
       } ,
       team : {
          id : number,
          name : string
       }
    }[],
    pageNo : number,
    isLast : boolean,
    totalPage : number,
    totalElement : number
  }
  message : "SUCCESS"
}</pre></div></div></td><td class="confluenceTd"><p></p></td></tr><tr><td class="confluenceTd"><p>API-USER-ADM-004</p></td><td class="confluenceTd"><p>유저 생성</p></td><td class="confluenceTd"><p>/api/admin/v1/user</p></td><td class="confluenceTd"><p>POST</p></td><td class="confluenceTd"><div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl"><pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">{
    firstName : string;
    lastName : string;
    profileUrl : string;
    email : string;
    duty : string;
    teamId: number
}</pre></div></div></td><td class="confluenceTd"><div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl"><pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">{
  status : HttpStatus,
  data : {userId : string},
  message : "SUCCESS"
}</pre></div></div></td><td class="confluenceTd"><p></p></td></tr><tr><td class="confluenceTd"><p>API-USER-ADM-005</p></td><td class="confluenceTd"><p>어드민 유저 전체 조회</p></td><td class="confluenceTd"><p>/api/admin/v1/user/admin/all</p></td><td class="confluenceTd"><p>GET</p></td><td class="confluenceTd"><p>id : String</p></td><td class="confluenceTd"><div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl"><pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">{
  status : HttpStatus,
  data : {
    userId : string,
    firstName : string,
    lastName : string,
    userRole : string
  }[]
  message : "SUCCESS"
}</pre></div></div></td><td class="confluenceTd"><p></p></td></tr><tr><td class="confluenceTd"><p>API-USER-ADM-006</p></td><td class="confluenceTd"><p>유저 정보 업데이트</p></td><td class="confluenceTd"><p>/api/admin/v1/user</p></td><td class="confluenceTd"><p>PUT</p></td><td class="confluenceTd"><div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl"><pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">{
    userId : string;
    firstName : string;
    lastName : string;
    profileUrl : string;
    email : string;
    duty : string;
    teamId: number
}</pre></div></div></td><td class="confluenceTd"><div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl"><pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">{
  status : HttpStatus,
  data : {userId : String},
  message : "SUCCESS"
}</pre></div></div></td><td class="confluenceTd"><p></p></td></tr><tr><td class="confluenceTd"><p>API-USER-ADM-007</p></td><td class="confluenceTd"><p>유저 Role 정보 변경</p></td><td class="confluenceTd"><p>/api/admin/v1/user/update/role</p></td><td class="confluenceTd"><p>PUT</p></td><td class="confluenceTd"><div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl"><pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">{
  userId : string;
  prevRole : string;
  nextRole : string
}</pre></div></div></td><td class="confluenceTd"><div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl"><pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">{
  status : HttpStatus,
  data : {userId : String},
  message : "SUCCESS"
}</pre></div></div></td><td class="confluenceTd"><p></p></td></tr><tr><td class="confluenceTd"><p>API-USER-ADM-008</p></td><td class="confluenceTd"><p>유저 삭제</p></td><td class="confluenceTd"><p>/api/admin/v1/user</p></td><td class="confluenceTd"><p>DELETE</p></td><td class="confluenceTd"><p>id : String</p></td><td class="confluenceTd"><div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl"><pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">{
  status : HttpStatus,
  data : userId
  message : "SUCCESS"
}</pre></div></div></td><td class="confluenceTd"><p></p></td></tr></tbody></table>

### Department

<table data-layout="default" data-local-id="0f7f3720-ba22-4519-bfdc-fc5cc0cc5f60" class="confluenceTable"><colgroup><col style="width: 76.0px;"><col style="width: 81.0px;"><col style="width: 127.0px;"><col style="width: 51.0px;"><col style="width: 152.0px;"><col style="width: 191.0px;"><col style="width: 82.0px;"></colgroup><tbody><tr><th class="confluenceTh"><p><strong>식별 코드</strong></p></th><th class="confluenceTh"><p><strong>이름</strong></p></th><th class="confluenceTh"><p><strong>URI</strong></p></th><th class="confluenceTh"><p><strong>Method</strong></p></th><th class="confluenceTh"><p><strong>Parameter</strong></p></th><th class="confluenceTh"><p><strong>Return</strong></p></th><th class="confluenceTh"><p><strong>비고</strong></p></th></tr><tr><td class="confluenceTd"><p>API-USER-ADM-009</p></td><td class="confluenceTd"><p>부서 추가</p></td><td class="confluenceTd"><p>/api/admin/v1/department</p></td><td class="confluenceTd"><p>POST</p></td><td class="confluenceTd"><div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl"><pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">{
  name : string;
}</pre></div></div></td><td class="confluenceTd"><div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl"><pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">{
  status : HttpStatus,
  data : {departmentId : number},
  message : "SUCCESS"
}</pre></div></div></td><td class="confluenceTd"><p></p></td></tr><tr><td class="confluenceTd"><p>API-USER-ADM-010</p></td><td class="confluenceTd"><p>모든 부서 정보 조회</p></td><td class="confluenceTd"><p>/api/admin/v1/department/all</p></td><td class="confluenceTd"><p>GET</p></td><td class="confluenceTd"><p></p></td><td class="confluenceTd"><div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl"><pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">{
  status : HttpStatus,
  data : {
    id : number,
    name : string;
  }[],
  message : "SUCCESS"
}</pre></div></div></td><td class="confluenceTd"><p></p></td></tr><tr><td class="confluenceTd"><p>API-USER-ADM-011</p></td><td class="confluenceTd"><p>모든 부서 상세 정보 조회</p></td><td class="confluenceTd"><p>/api/admin/v1/department/info/all</p></td><td class="confluenceTd"><p>GET</p></td><td class="confluenceTd"><p></p></td><td class="confluenceTd"><div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl"><pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">{
  status : HttpStatus,
  data : {
  department : {
    id : number,
    name : string
  },
  team : {
    id : number,
    name : string
  },
  }[],
  message : "SUCCESS"
}</pre></div></div></td><td class="confluenceTd"><p></p></td></tr><tr><td class="confluenceTd"><p>API-USER-ADM-012</p></td><td class="confluenceTd"><p>부서 단건조회</p></td><td class="confluenceTd"><p>/api/admin/v1/department</p></td><td class="confluenceTd"><p>GET</p></td><td class="confluenceTd"><p>departmentId : number</p></td><td class="confluenceTd"><div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl"><pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">{
  status : HttpStatus,
  data : {
    id : number,
    name : string,
  },
  message : "SUCCESS"
}</pre></div></div></td><td class="confluenceTd"><p></p></td></tr><tr><td class="confluenceTd"><p>API-USER-ADM-013</p></td><td class="confluenceTd"><p>부서 정보 수정</p></td><td class="confluenceTd"><p>/api/admin/v1/department</p></td><td class="confluenceTd"><p>PUT</p></td><td class="confluenceTd"><div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl"><pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">{
  id : number;
  name : string;
}</pre></div></div></td><td class="confluenceTd"><div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl"><pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">{
  status : HttpStatus,
  data : id : number,
  message : "SUCCESS"
}</pre></div></div></td><td class="confluenceTd"><p></p></td></tr><tr><td class="confluenceTd"><p>API-USER-ADM-014</p></td><td class="confluenceTd"><p>부서 삭제</p></td><td class="confluenceTd"><p>/api/admin/v1/department</p></td><td class="confluenceTd"><p>DELETE</p></td><td class="confluenceTd"><p></p></td><td class="confluenceTd"><div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl"><pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">{
  status : HttpStatus,
  data : id : number,
  message : "SUCCESS"
}</pre></div></div></td><td class="confluenceTd"><p></p></td></tr><tr><td class="confluenceTd"><p>API-USER-ADM-015</p></td><td class="confluenceTd"><p>부서 내 팀 조회</p></td><td class="confluenceTd"><p>/api/admin/v1/department/team</p></td><td class="confluenceTd"><p>GET</p></td><td class="confluenceTd"><p>departmentId : number</p></td><td class="confluenceTd"><div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl"><pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">{
  status : HttpStatus,
  data : {
    id : number,
    name : string,
  }[],
  message : "SUCCESS"
}</pre></div></div></td><td class="confluenceTd"><p></p></td></tr></tbody></table>

### Team

<table data-layout="default" data-local-id="062388f4-d534-46b8-bff1-9b214ce571b6" class="confluenceTable"><colgroup><col style="width: 76.0px;"><col style="width: 82.0px;"><col style="width: 125.0px;"><col style="width: 52.0px;"><col style="width: 154.0px;"><col style="width: 190.0px;"><col style="width: 81.0px;"></colgroup><tbody><tr><th class="confluenceTh"><p><strong>식별 코드</strong></p></th><th class="confluenceTh"><p><strong>이름</strong></p></th><th class="confluenceTh"><p><strong>URI</strong></p></th><th class="confluenceTh"><p><strong>Method</strong></p></th><th class="confluenceTh"><p><strong>Parameter</strong></p></th><th class="confluenceTh"><p><strong>Return</strong></p></th><th class="confluenceTh"><p><strong>비고</strong></p></th></tr><tr><td class="confluenceTd"><p>API-USER-ADM-016</p></td><td class="confluenceTd"><p>새로운 팀 생성</p></td><td class="confluenceTd"><p>/api/admin/v1/team</p></td><td class="confluenceTd"><p>POST</p></td><td class="confluenceTd"><div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl"><pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">{
  name : string;
  departmentId : number;
}</pre></div></div></td><td class="confluenceTd"><div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl"><pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">{
  status : HttpStatus,
  data : id : number,
  message : "SUCCESS"
}</pre></div></div></td><td class="confluenceTd"><p></p></td></tr><tr><td class="confluenceTd"><p>API-USER-ADM-017</p></td><td class="confluenceTd"><p>팀 단건 조회</p></td><td class="confluenceTd"><p>/api/admin/v1/team</p></td><td class="confluenceTd"><p>GET</p></td><td class="confluenceTd"><p>teamId : number</p></td><td class="confluenceTd"><div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl"><pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">{
  status : HttpStatus,
  data : {
    id : number,
    name : string,
    departmentId : number,
  },
  message : "SUCCESS"
}</pre></div></div></td><td class="confluenceTd"><p></p></td></tr><tr><td class="confluenceTd"><p>API-USER-ADM-018</p></td><td class="confluenceTd"><p>팀 상위 부서 조회</p></td><td class="confluenceTd"><p>/api/admin/v1/team/department</p></td><td class="confluenceTd"><p>GET</p></td><td class="confluenceTd"><p>deptId : number</p></td><td class="confluenceTd"><div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl"><pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">{
  status : HttpStatus,
  data : [{
    id : number,
    name : string;,
    departmentId : number,
    }, {...}
  ],
  message : "SUCCESS"
}</pre></div></div></td><td class="confluenceTd"><p></p></td></tr><tr><td class="confluenceTd"><p>API-USER-ADM-019</p></td><td class="confluenceTd"><p>팀 정보 수정</p></td><td class="confluenceTd"><p>/api/admin/v1/team</p></td><td class="confluenceTd"><p>PUT</p></td><td class="confluenceTd"><div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl"><pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">{
  id : number;
  name : string;
  departmentId : number;
}</pre></div></div></td><td class="confluenceTd"><div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl"><pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">{
  status : HttpStatus,
  data : {id : number},
  message : "SUCCESS"
}</pre></div></div></td><td class="confluenceTd"><p></p></td></tr><tr><td class="confluenceTd"><p>API-USER-ADM-020</p></td><td class="confluenceTd"><p>팀 정보 삭제</p></td><td class="confluenceTd"><p>/api/admin/v1/team</p></td><td class="confluenceTd"><p>DELETE</p></td><td class="confluenceTd"><p>teamId : number</p></td><td class="confluenceTd"><div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl"><pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">{
  status : HttpStatus,
  data : {id : number},
  message : "SUCCESS"
}</pre></div></div></td><td class="confluenceTd"><p></p></td></tr></tbody></table>

### Notice

<table data-layout="default" data-local-id="e9fc3bfd-178e-4c4a-933d-b4985895d33d" class="confluenceTable"><colgroup><col style="width: 76.0px;"><col style="width: 83.0px;"><col style="width: 123.0px;"><col style="width: 50.0px;"><col style="width: 156.0px;"><col style="width: 193.0px;"><col style="width: 79.0px;"></colgroup><tbody><tr><th class="confluenceTh"><p><strong>식별 코드</strong></p></th><th class="confluenceTh"><p><strong>이름</strong></p></th><th class="confluenceTh"><p><strong>URI</strong></p></th><th class="confluenceTh"><p><strong>Method</strong></p></th><th class="confluenceTh"><p><strong>Parameter</strong></p></th><th class="confluenceTh"><p><strong>Return</strong></p></th><th class="confluenceTh"><p><strong>비고</strong></p></th></tr><tr><td class="confluenceTd"><p>API-USER-ADM-021</p></td><td class="confluenceTd"><p>공지사항 작성</p></td><td class="confluenceTd"><p>/api/admin/v1/notice</p></td><td class="confluenceTd"><p>POST</p></td><td class="confluenceTd"><div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl"><pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">{
  title : string,
  content : string,
  type : string
}</pre></div></div></td><td class="confluenceTd"><div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl"><pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">{
  status : HttpStatus,
  data : {id : number},
  message : "SUCCESS"
}</pre></div></div><p></p></td><td class="confluenceTd"><p></p></td></tr><tr><td class="confluenceTd"><p>API-USER-ADM-022</p></td><td class="confluenceTd"><p>공지사항 수정</p></td><td class="confluenceTd"><p>/api/admin/v1/notice</p></td><td class="confluenceTd"><p>PUT</p></td><td class="confluenceTd"><div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl"><pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">{
  id : number,
  title : string,
  content : string,
  type : string
}</pre></div></div></td><td class="confluenceTd"><div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl"><pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">{
  status : HttpStatus,
  data : {id : number},
  message : "SUCCESS"
}</pre></div></div><p></p></td><td class="confluenceTd"><p></p></td></tr><tr><td class="confluenceTd"><p>API-USER-ADM-023</p></td><td class="confluenceTd"><p>공지사항 삭제</p></td><td class="confluenceTd"><p>/api/admin/v1/notice</p></td><td class="confluenceTd"><p>DELETE</p></td><td class="confluenceTd"><p>id : number</p></td><td class="confluenceTd"><div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl"><pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">{
  status : HttpStatus,
  data : {id : number},
  message : "SUCCESS"
}</pre></div></div><p></p></td><td class="confluenceTd"><p></p></td></tr></tbody></table>

Receipt Service
===============

Receipt
-------

<table data-layout="default" data-local-id="d06d70f2-fd9c-4bc6-a936-7d98eca45669" class="confluenceTable"><colgroup><col style="width: 76.0px;"><col style="width: 81.0px;"><col style="width: 125.0px;"><col style="width: 51.0px;"><col style="width: 154.0px;"><col style="width: 200.0px;"><col style="width: 73.0px;"></colgroup><tbody><tr><td class="confluenceTd"><p>API-RECEIPT-001</p></td><td class="confluenceTd"><p>영수증 조회</p></td><td class="confluenceTd"><p>/api/v1/receipt</p></td><td class="confluenceTd"><p>GET</p></td><td class="confluenceTd"><p>id : number</p></td><td class="confluenceTd"><div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl"><pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">{
  status : HttpStatus,
    data : {
      id : String,
      cardId : number,
      paymentDestination : String,
      amount : number,
      approvalId : String,
      isRequested : boolean
    }
  message : "SUCCESS"
}</pre></div></div></td><td class="confluenceTd"><p></p></td></tr><tr><td class="confluenceTd"><p>API-RECEIPT-002</p></td><td class="confluenceTd"><p>영수증 사진 업로드</p></td><td class="confluenceTd"><p>/api/v1/receipt/image</p></td><td class="confluenceTd"><p>POST</p></td><td class="confluenceTd"><div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl"><pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">{
  file : MultipartFile,
  cardId : number,
  categoryId : number.
  paymentId : String,
  userId : String
}</pre></div></div></td><td class="confluenceTd"><div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl"><pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">{
  status : HttpStatus,
    data : {sotrageURL : String},
  message : "SUCCESS"
}</pre></div></div></td><td class="confluenceTd"><p></p></td></tr><tr><td class="confluenceTd"><p>API-RECEIPT-003</p></td><td class="confluenceTd"><p></p></td><td class="confluenceTd"><p>/api/v1/receipt/test</p></td><td class="confluenceTd"><p>POST</p></td><td class="confluenceTd"><p></p></td><td class="confluenceTd"><p></p></td><td class="confluenceTd"><p></p></td></tr></tbody></table>

Expense Service
===============

Category
--------

<table data-layout="default" data-local-id="956a9620-28a4-4b77-929c-7894f5b9b23e" class="confluenceTable"><colgroup><col style="width: 76.0px;"><col style="width: 82.0px;"><col style="width: 123.0px;"><col style="width: 53.0px;"><col style="width: 154.0px;"><col style="width: 203.0px;"><col style="width: 69.0px;"></colgroup><tbody><tr><td class="confluenceTd"><p>API-EXPENSE-CAT-001</p></td><td class="confluenceTd"><p>카테고리 전체 조회</p></td><td class="confluenceTd"><p>/api/v1/category/all</p></td><td class="confluenceTd"><p>GET</p></td><td class="confluenceTd"><p></p></td><td class="confluenceTd"><div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl"><pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">{
  status : HttpStatus,
    data : {
      id : number,
      categoryName : String,
      limitation : number,
      nextLimitation : number,
      automatedCost : number,
      nextAutomatedCost : number,
      resetCycle : String,
      startDate : String,
      endDate : String,
      willBeUpdated : boolean,
      nextCycle : String;
    }[],
  message : "SUCCESS"
}</pre></div></div></td><td class="confluenceTd"><p></p></td></tr></tbody></table>

Admin
-----

<table data-layout="default" data-local-id="3c707536-696e-4924-a531-21d5cd641553" class="confluenceTable"><colgroup><col style="width: 76.0px;"><col style="width: 80.0px;"><col style="width: 124.0px;"><col style="width: 53.0px;"><col style="width: 156.0px;"><col style="width: 205.0px;"><col style="width: 66.0px;"></colgroup><tbody><tr><td class="confluenceTd"><p>API-EXPENSE-ADM-001</p></td><td class="confluenceTd"><p>카테고리 초기 설정</p></td><td class="confluenceTd"><p>/api/admin/v1/category/init</p></td><td class="confluenceTd"><p>POST</p></td><td class="confluenceTd"><div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl"><pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">{
  AddCategoryList[
    {
      categoryName : String,
      limitation : number,
      automatedCost : number,
      resetCycle : String
    }
  ]
}</pre></div></div></td><td class="confluenceTd"><div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl"><pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">{
  status : HttpStatus,
    data :  {boolean : true},
  message : "SUCCESS"
}</pre></div></div></td><td class="confluenceTd"><p></p></td></tr><tr><td class="confluenceTd"><p>API-EXPENSE-ADM-002</p></td><td class="confluenceTd"><p>카테고리 등록</p></td><td class="confluenceTd"><p>/api/admin/v1/category</p></td><td class="confluenceTd"><p>POST</p></td><td class="confluenceTd"><div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl"><pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">{
  categoryName : String,
  limitation : number,
  automatedCost : number,
  resetCycle : String
}</pre></div></div></td><td class="confluenceTd"><div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl"><pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">{
  status : HttpStatus,
    data : {id : number},
  message : "SUCCESS"
}</pre></div></div></td><td class="confluenceTd"><p></p></td></tr><tr><td class="confluenceTd"><p>API-EXPENSE-ADM-003</p></td><td class="confluenceTd"><p>카테고리 수정</p></td><td class="confluenceTd"><p>/api/admin/v1/category</p></td><td class="confluenceTd"><p>PUT</p></td><td class="confluenceTd"><div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl"><pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">{
  id : number,
  categoryName : String,
  limitation : number,
  automatedCost : number,
  resetCycle : String
}</pre></div></div></td><td class="confluenceTd"><div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl"><pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">{
  status : HttpStatus,
    data : {id : number},
  message : "SUCCESS"
}</pre></div></div></td><td class="confluenceTd"><p></p></td></tr><tr><td class="confluenceTd"><p>API-EXPENSE-ADM-004</p></td><td class="confluenceTd"><p>카테고리 삭제</p></td><td class="confluenceTd"><p>/api/admin/v1/category</p></td><td class="confluenceTd"><p>DELETE</p></td><td class="confluenceTd"><div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl"><pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">{
  id : number
}</pre></div></div></td><td class="confluenceTd"><div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl"><pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">{
  status : HttpStatus,
    data : {id : number},
  message : "SUCCESS"
}</pre></div></div></td><td class="confluenceTd"><p></p></td></tr></tbody></table>

Card Service
============

card
----

<table data-layout="default" data-local-id="85872ec8-9f7b-45ad-83b5-7e0f5b3e2eea" class="confluenceTable"><colgroup><col style="width: 76.0px;"><col style="width: 79.0px;"><col style="width: 123.0px;"><col style="width: 57.0px;"><col style="width: 154.0px;"><col style="width: 192.0px;"><col style="width: 79.0px;"></colgroup><tbody><tr><td class="confluenceTd"><p>API-CARD-001</p></td><td class="confluenceTd"><p>카드 등록</p></td><td class="confluenceTd"><p>/api/v1/card</p></td><td class="confluenceTd"><p>POST</p></td><td class="confluenceTd"><div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl"><pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">{
  cardNo: String,
  cardCompan : String,
  cardCvc : String,
  cardValid : String
}</pre></div></div><p>principal : String</p></td><td class="confluenceTd"><div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl"><pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">{
  status : HttpStatus,
    data : {id : number},
  message : "SUCCESS"
}</pre></div></div></td><td class="confluenceTd"><p></p></td></tr><tr><td class="confluenceTd"><p>API-CARD-002</p></td><td class="confluenceTd"><p>카드 전체 조회</p></td><td class="confluenceTd"><p>/api/v1/card/all</p></td><td class="confluenceTd"><p>GET</p></td><td class="confluenceTd"><p>principal : String</p></td><td class="confluenceTd"><div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl"><pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">{
  status : HttpStatus,
    data :{
            id : number,
            userId : number,
            cardNo : String,
            cardCompany : String,
            cardValid : String
      }[],
    ],
  message : "SUCCESS"
}</pre></div></div></td><td class="confluenceTd"><p></p></td></tr><tr><td class="confluenceTd"><p>API-CARD-003</p></td><td class="confluenceTd"><p>카드 삭제</p></td><td class="confluenceTd"><p>/api/v1/card</p></td><td class="confluenceTd"><p>DELETE</p></td><td class="confluenceTd"><p>id : String</p><p>principal : String</p></td><td class="confluenceTd"><div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl"><pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">{
  status : HttpStatus,
    data : {id : number},
  message : "SUCCESS"
}</pre></div></div></td><td class="confluenceTd"><p></p></td></tr><tr><td class="confluenceTd"><p>API-CARD-004</p></td><td class="confluenceTd"><p>사용 금액 조회</p></td><td class="confluenceTd"><p>/api/v1/card/amount</p></td><td class="confluenceTd"><p>GET</p></td><td class="confluenceTd"><p>cardId : String</p><p>startDateTime : LocalDateTime</p><p>endDateTime : LocalDateTime</p></td><td class="confluenceTd"><div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl"><pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">{
  status : HttpStatus,
    data : {amount : number},
  message : "SUCCESS"
}</pre></div></div></td><td class="confluenceTd"><p>해당 카드의 설정 기간동안의 사용 금액을 조회함.</p></td></tr></tbody></table>

payment
-------

<table data-layout="default" data-local-id="482c7522-f4e5-4299-8a8f-c600d3243018" class="confluenceTable"><colgroup><col style="width: 76.0px;"><col style="width: 78.0px;"><col style="width: 125.0px;"><col style="width: 56.0px;"><col style="width: 155.0px;"><col style="width: 197.0px;"><col style="width: 73.0px;"></colgroup><tbody><tr><td class="confluenceTd"><p>API-PAYMENT-001</p></td><td class="confluenceTd"><p>MOCK 결제 내역 조회</p></td><td class="confluenceTd"><p>/api/v1/payment</p></td><td class="confluenceTd"><p>GET</p></td><td class="confluenceTd"><p>id = number</p></td><td class="confluenceTd"><div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl"><pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">{
  status : HttpStatus,
    data : amount : number,
  message : "SUCCESS"
}</pre></div></div></td><td class="confluenceTd"><p>해당 카드의 설정 기간동안의 사용 금액을 조회함.</p></td></tr><tr><td class="confluenceTd"><p>API-PAYMENT-002</p></td><td class="confluenceTd"><p>MOCK 결제</p></td><td class="confluenceTd"><p>/api/v1/payment/</p></td><td class="confluenceTd"><p>POST</p></td><td class="confluenceTd"><div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl"><pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">{
  paymentDestination : String,
  businessLicense : String,
  representationName : String,
  address : String,
  destinationNum : String,
  cardId : number,
  productOrderList : {
      productName : String,
      productCost : number,
      count : number
    }[],
  ]
}</pre></div></div></td><td class="confluenceTd"><div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl"><pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">{
  status : HttpStatus,
    data : {
      id : String,
      cardId : number,
      paymentDestination : String,
      amount : number,
      approvalId : String,
      isRequested : boolean    
    }
  message : "SUCCESS"
}</pre></div></div><p></p></td><td class="confluenceTd"><p></p></td></tr><tr><td class="confluenceTd"><p>API-PAYMENT-003</p></td><td class="confluenceTd"><p>MOCK 결제 내역 검색</p></td><td class="confluenceTd"><p>/api/v1/payment/search</p></td><td class="confluenceTd"><p>GET</p></td><td class="confluenceTd"><p>cardId : number</p><p>startDate : localDateTime</p><p>endDate : localDateTime</p><p>id : number</p></td><td class="confluenceTd"><div class="code panel pdl" style="border-width: 1px;"><div class="codeContent panelContent pdl"><pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: false; theme: Confluence" data-theme="Confluence">{
  status : HttpStatus,
    data : {
      content : {
        id : String,
        cardId : number,
        paymentDestination : String,
        amount : number,
        approvalId : String,
        isRequested : boolean
      }[],
      pageNo : number
      isLast : boolean,
      totalPages : number,
      totalElements : number
    }
  message : "SUCCESS"
}</pre></div></div><p></p></td><td class="confluenceTd"><p></p></td></tr></tbody></table>