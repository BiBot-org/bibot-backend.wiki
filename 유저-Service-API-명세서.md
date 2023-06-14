---
title: BIBOT API Server Docs v1.0.0
language_tabs:
  - shell: Shell
  - http: HTTP
language_clients:
  - shell: ""
  - http: ""
toc_footers: []
includes: []
search: true
highlight_theme: darkula
headingLevel: 2

---

<!-- Generator: Widdershins v4.0.1 -->

<h1 id="bibot-api-server-docs">BIBOT API Server Docs v1.0.0</h1>

> Scroll down for code samples, example requests and responses. Select a language for code samples from the tabs above or the mobile navigation menu.

BIBOT API Server API 문서 페이지

Base URLs:

* <a href="http://localhost:8081">http://localhost:8081</a>

# Authentication

- HTTP Authentication, scheme: bearer 

<h1 id="bibot-api-server-docs--admin-api">공지사항 Admin API</h1>

공지사항 Admin API 문서 입니다.

## updateNotice

<a id="opIdupdateNotice"></a>

> Code samples

```shell
# You can also use wget
curl -X PUT http://localhost:8081/api/v1/admin/notice \
  -H 'Content-Type: application/json' \
  -H 'Accept: */*' \
  -H 'Authorization: Bearer {access-token}'

```

```http
PUT http://localhost:8081/api/v1/admin/notice HTTP/1.1
Host: localhost:8081
Content-Type: application/json
Accept: */*

```

`PUT /api/v1/admin/notice`

*공지사항 업데이트*

공지사항 업데이트 API 입니다.

> Body parameter

```json
{
  "title": "string",
  "content": "string",
  "type": "COMMON",
  "id": 0
}
```

<h3 id="updatenotice-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[UpdateNoticeReq](#schemaupdatenoticereq)|true|none|

> Example responses

> 200 Response

<h3 id="updatenotice-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[BaseResLong](#schemabasereslong)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
jwtAuth
</aside>

## createNotice

<a id="opIdcreateNotice"></a>

> Code samples

```shell
# You can also use wget
curl -X POST http://localhost:8081/api/v1/admin/notice \
  -H 'Content-Type: application/json' \
  -H 'Accept: */*' \
  -H 'Authorization: Bearer {access-token}'

```

```http
POST http://localhost:8081/api/v1/admin/notice HTTP/1.1
Host: localhost:8081
Content-Type: application/json
Accept: */*

```

`POST /api/v1/admin/notice`

*공지사항 생성*

공지사항 생성 API 입니다.

> Body parameter

```json
{
  "title": "string",
  "content": "string",
  "type": "COMMON"
}
```

<h3 id="createnotice-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[CreateNoticeReq](#schemacreatenoticereq)|true|none|

> Example responses

> 200 Response

<h3 id="createnotice-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[BaseResLong](#schemabasereslong)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
jwtAuth
</aside>

## deleteNotice

<a id="opIddeleteNotice"></a>

> Code samples

```shell
# You can also use wget
curl -X DELETE http://localhost:8081/api/v1/admin/notice \
  -H 'Accept: */*' \
  -H 'Authorization: Bearer {access-token}'

```

```http
DELETE http://localhost:8081/api/v1/admin/notice HTTP/1.1
Host: localhost:8081
Accept: */*

```

`DELETE /api/v1/admin/notice`

*공지사항 삭제*

공지사항 삭제 API 입니다.

<h3 id="deletenotice-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|query|integer(int64)|false|none|

> Example responses

> 200 Response

<h3 id="deletenotice-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[BaseResLong](#schemabasereslong)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
jwtAuth
</aside>

<h1 id="bibot-api-server-docs--admin-api">팀 Admin API</h1>

팀 Admin API 문서 입니다.

## getTeam

<a id="opIdgetTeam"></a>

> Code samples

```shell
# You can also use wget
curl -X GET http://localhost:8081/api/admin/v1/team \
  -H 'Accept: */*' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET http://localhost:8081/api/admin/v1/team HTTP/1.1
Host: localhost:8081
Accept: */*

```

`GET /api/admin/v1/team`

*팀 단건 조회*

팀 단건 조 API 입니다.

<h3 id="getteam-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|teamId|query|integer(int64)|false|none|

> Example responses

> 200 Response

<h3 id="getteam-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[BaseResTeamDTO](#schemabaseresteamdto)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
jwtAuth
</aside>

## updateTeam

<a id="opIdupdateTeam"></a>

> Code samples

```shell
# You can also use wget
curl -X PUT http://localhost:8081/api/admin/v1/team \
  -H 'Content-Type: application/json' \
  -H 'Accept: */*' \
  -H 'Authorization: Bearer {access-token}'

```

```http
PUT http://localhost:8081/api/admin/v1/team HTTP/1.1
Host: localhost:8081
Content-Type: application/json
Accept: */*

```

`PUT /api/admin/v1/team`

*팀 정보 업데이트*

팀 정보 업데이트 API 입니다.

> Body parameter

```json
{
  "id": 0,
  "name": "string",
  "departmentId": 0
}
```

<h3 id="updateteam-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[TeamDTO](#schemateamdto)|true|none|

> Example responses

> 200 Response

<h3 id="updateteam-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[BaseResLong](#schemabasereslong)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
jwtAuth
</aside>

## addTeam

<a id="opIdaddTeam"></a>

> Code samples

```shell
# You can also use wget
curl -X POST http://localhost:8081/api/admin/v1/team \
  -H 'Content-Type: application/json' \
  -H 'Accept: */*' \
  -H 'Authorization: Bearer {access-token}'

```

```http
POST http://localhost:8081/api/admin/v1/team HTTP/1.1
Host: localhost:8081
Content-Type: application/json
Accept: */*

```

`POST /api/admin/v1/team`

*팀 생성*

팀 생성 API 입니다.

> Body parameter

```json
{
  "name": "string",
  "departmentId": 0
}
```

<h3 id="addteam-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[CreateTeamReq](#schemacreateteamreq)|true|none|

> Example responses

> 200 Response

<h3 id="addteam-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[BaseResLong](#schemabasereslong)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
jwtAuth
</aside>

## deleteTeam

<a id="opIddeleteTeam"></a>

> Code samples

```shell
# You can also use wget
curl -X DELETE http://localhost:8081/api/admin/v1/team \
  -H 'Accept: */*' \
  -H 'Authorization: Bearer {access-token}'

```

```http
DELETE http://localhost:8081/api/admin/v1/team HTTP/1.1
Host: localhost:8081
Accept: */*

```

`DELETE /api/admin/v1/team`

*팀 삭제*

팀 삭제 API 입니다.

<h3 id="deleteteam-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|teamId|query|integer(int64)|false|none|

> Example responses

> 200 Response

<h3 id="deleteteam-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[BaseResLong](#schemabasereslong)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
jwtAuth
</aside>

## getTeamByDepartment

<a id="opIdgetTeamByDepartment"></a>

> Code samples

```shell
# You can also use wget
curl -X GET http://localhost:8081/api/admin/v1/team/department \
  -H 'Accept: */*' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET http://localhost:8081/api/admin/v1/team/department HTTP/1.1
Host: localhost:8081
Accept: */*

```

`GET /api/admin/v1/team/department`

*부서 별 팀 조회*

부서 별 팀 조회 API 입니다.

<h3 id="getteambydepartment-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|deptId|query|integer(int64)|false|none|

> Example responses

> 200 Response

<h3 id="getteambydepartment-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[BaseResListTeamDTO](#schemabasereslistteamdto)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
jwtAuth
</aside>

<h1 id="bibot-api-server-docs--openapi">유저 OpenAPI</h1>

유저 서비스 OpenAPI 입니다.

## verifyUserByEmail

<a id="opIdverifyUserByEmail"></a>

> Code samples

```shell
# You can also use wget
curl -X GET http://localhost:8081/public/v1/user/verify/email \
  -H 'Accept: */*' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET http://localhost:8081/public/v1/user/verify/email HTTP/1.1
Host: localhost:8081
Accept: */*

```

`GET /public/v1/user/verify/email`

*이메일 인증 검증 API*

이메일 인증 검증 API 입니다.

<h3 id="verifyuserbyemail-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|email|query|string|false|none|

> Example responses

> 200 Response

<h3 id="verifyuserbyemail-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[BaseResString](#schemabaseresstring)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
jwtAuth
</aside>

## verifyUserEmail

<a id="opIdverifyUserEmail"></a>

> Code samples

```shell
# You can also use wget
curl -X POST http://localhost:8081/public/v1/user/verify/email \
  -H 'Content-Type: application/json' \
  -H 'Accept: */*' \
  -H 'Authorization: Bearer {access-token}'

```

```http
POST http://localhost:8081/public/v1/user/verify/email HTTP/1.1
Host: localhost:8081
Content-Type: application/json
Accept: */*

```

`POST /public/v1/user/verify/email`

*이메일 검증 API*

> Body parameter

```json
{
  "email": "string",
  "verifyCode": 0
}
```

<h3 id="verifyuseremail-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[VerifyEmailReq](#schemaverifyemailreq)|true|none|

> Example responses

> 200 Response

<h3 id="verifyuseremail-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[BaseResBoolean](#schemabaseresboolean)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
jwtAuth
</aside>

## resetPasswordByUserByEmail

<a id="opIdresetPasswordByUserByEmail"></a>

> Code samples

```shell
# You can also use wget
curl -X POST http://localhost:8081/public/v1/user/password/reset/email \
  -H 'Content-Type: application/json' \
  -H 'Accept: */*' \
  -H 'Authorization: Bearer {access-token}'

```

```http
POST http://localhost:8081/public/v1/user/password/reset/email HTTP/1.1
Host: localhost:8081
Content-Type: application/json
Accept: */*

```

`POST /public/v1/user/password/reset/email`

*비밀번호 리셋 이메일 인증 코드*

비밀번호 초기화 시 사용되는 API 입니다.

> Body parameter

```json
{
  "email": "string",
  "verifyCode": 0
}
```

<h3 id="resetpasswordbyuserbyemail-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[VerifyEmailReq](#schemaverifyemailreq)|true|none|

> Example responses

> 200 Response

<h3 id="resetpasswordbyuserbyemail-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[BaseResUUID](#schemabaseresuuid)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
jwtAuth
</aside>

## confirmEmail

<a id="opIdconfirmEmail"></a>

> Code samples

```shell
# You can also use wget
curl -X GET http://localhost:8081/public/v1/user/email \
  -H 'Accept: */*' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET http://localhost:8081/public/v1/user/email HTTP/1.1
Host: localhost:8081
Accept: */*

```

`GET /public/v1/user/email`

*이메일 인증*

초기 셋업, 비밀번호 변경 시 사용되는 API 입니다.

<h3 id="confirmemail-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|email|query|string|false|none|

> Example responses

> 200 Response

<h3 id="confirmemail-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[BaseResString](#schemabaseresstring)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
jwtAuth
</aside>

## verifyEmail

<a id="opIdverifyEmail"></a>

> Code samples

```shell
# You can also use wget
curl -X POST http://localhost:8081/public/v1/user/email \
  -H 'Content-Type: application/json' \
  -H 'Accept: */*' \
  -H 'Authorization: Bearer {access-token}'

```

```http
POST http://localhost:8081/public/v1/user/email HTTP/1.1
Host: localhost:8081
Content-Type: application/json
Accept: */*

```

`POST /public/v1/user/email`

*비밀번호 변경 목적 이메일 검증 API*

> Body parameter

```json
{
  "email": "string",
  "verifyCode": 0
}
```

<h3 id="verifyemail-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[VerifyEmailReq](#schemaverifyemailreq)|true|none|

> Example responses

> 200 Response

<h3 id="verifyemail-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[BaseResBoolean](#schemabaseresboolean)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
jwtAuth
</aside>

## isInit

<a id="opIdisInit"></a>

> Code samples

```shell
# You can also use wget
curl -X GET http://localhost:8081/public/v1/user/isInit \
  -H 'Accept: */*' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET http://localhost:8081/public/v1/user/isInit HTTP/1.1
Host: localhost:8081
Accept: */*

```

`GET /public/v1/user/isInit`

*초기 셋업 상태 조회*

어드민 서비스 실행 시, 초기 셋업이 진행 되었는 지 확인하는 API 입니다.

> Example responses

> 200 Response

<h3 id="isinit-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[BaseResBoolean](#schemabaseresboolean)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
jwtAuth
</aside>

<h1 id="bibot-api-server-docs--admin-api">부서 Admin API</h1>

부서 Admin API 문서 입니다.

## getDepartment

<a id="opIdgetDepartment"></a>

> Code samples

```shell
# You can also use wget
curl -X GET http://localhost:8081/api/admin/v1/department \
  -H 'Accept: */*' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET http://localhost:8081/api/admin/v1/department HTTP/1.1
Host: localhost:8081
Accept: */*

```

`GET /api/admin/v1/department`

*부서 정보 단건 조회*

부서 정보 단건 조회 API 입니다.

<h3 id="getdepartment-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|departmentId|query|integer(int64)|false|none|

> Example responses

> 200 Response

<h3 id="getdepartment-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[BaseResDepartmentDTO](#schemabaseresdepartmentdto)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
jwtAuth
</aside>

## updateDepartment

<a id="opIdupdateDepartment"></a>

> Code samples

```shell
# You can also use wget
curl -X PUT http://localhost:8081/api/admin/v1/department \
  -H 'Content-Type: application/json' \
  -H 'Accept: */*' \
  -H 'Authorization: Bearer {access-token}'

```

```http
PUT http://localhost:8081/api/admin/v1/department HTTP/1.1
Host: localhost:8081
Content-Type: application/json
Accept: */*

```

`PUT /api/admin/v1/department`

*부서 정보 업데이트*

부서 정보 업데이트 API 입니다.

> Body parameter

```json
{
  "id": 0,
  "name": "string"
}
```

<h3 id="updatedepartment-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[DepartmentDTO](#schemadepartmentdto)|true|none|

> Example responses

> 200 Response

<h3 id="updatedepartment-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[BaseResLong](#schemabasereslong)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
jwtAuth
</aside>

## addDepartment

<a id="opIdaddDepartment"></a>

> Code samples

```shell
# You can also use wget
curl -X POST http://localhost:8081/api/admin/v1/department \
  -H 'Content-Type: application/json' \
  -H 'Accept: */*' \
  -H 'Authorization: Bearer {access-token}'

```

```http
POST http://localhost:8081/api/admin/v1/department HTTP/1.1
Host: localhost:8081
Content-Type: application/json
Accept: */*

```

`POST /api/admin/v1/department`

*부서 추가*

새로운 부서 추가 API 입니다.

> Body parameter

```json
{
  "name": "string"
}
```

<h3 id="adddepartment-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[AddDepartmentReq](#schemaadddepartmentreq)|true|none|

> Example responses

> 200 Response

<h3 id="adddepartment-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[BaseResLong](#schemabasereslong)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
jwtAuth
</aside>

## deleteDepartment

<a id="opIddeleteDepartment"></a>

> Code samples

```shell
# You can also use wget
curl -X DELETE http://localhost:8081/api/admin/v1/department \
  -H 'Accept: */*' \
  -H 'Authorization: Bearer {access-token}'

```

```http
DELETE http://localhost:8081/api/admin/v1/department HTTP/1.1
Host: localhost:8081
Accept: */*

```

`DELETE /api/admin/v1/department`

*부서 삭제*

부서 삭제 API 입니다.

<h3 id="deletedepartment-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|departmentId|query|integer(int64)|false|none|

> Example responses

> 200 Response

<h3 id="deletedepartment-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[BaseResLong](#schemabasereslong)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
jwtAuth
</aside>

## getTeamList

<a id="opIdgetTeamList"></a>

> Code samples

```shell
# You can also use wget
curl -X GET http://localhost:8081/api/admin/v1/department/team \
  -H 'Accept: */*' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET http://localhost:8081/api/admin/v1/department/team HTTP/1.1
Host: localhost:8081
Accept: */*

```

`GET /api/admin/v1/department/team`

*부서 하위 팀 조회*

부서 하위 팀 전체 조회 API 입니다.

<h3 id="getteamlist-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|departmentId|query|integer(int64)|false|none|

> Example responses

> 200 Response

<h3 id="getteamlist-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[BaseResListTeamDTO](#schemabasereslistteamdto)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
jwtAuth
</aside>

## getAllDepartmentsInfo

<a id="opIdgetAllDepartmentsInfo"></a>

> Code samples

```shell
# You can also use wget
curl -X GET http://localhost:8081/api/admin/v1/department/info/all \
  -H 'Accept: */*' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET http://localhost:8081/api/admin/v1/department/info/all HTTP/1.1
Host: localhost:8081
Accept: */*

```

`GET /api/admin/v1/department/info/all`

*부서 상세 정보 전체 조회*

등록 된 모든 부서 상세 정보 조회 API 입니다.

> Example responses

> 200 Response

<h3 id="getalldepartmentsinfo-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[BaseResListDepartmentInfo](#schemabasereslistdepartmentinfo)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
jwtAuth
</aside>

## getAllDepartments

<a id="opIdgetAllDepartments"></a>

> Code samples

```shell
# You can also use wget
curl -X GET http://localhost:8081/api/admin/v1/department/all \
  -H 'Accept: */*' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET http://localhost:8081/api/admin/v1/department/all HTTP/1.1
Host: localhost:8081
Accept: */*

```

`GET /api/admin/v1/department/all`

*부서 전체 조회*

등록 된 모든 부서 정보 조회 API 입니다.

> Example responses

> 200 Response

<h3 id="getalldepartments-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[BaseResListDepartmentDTO](#schemabasereslistdepartmentdto)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
jwtAuth
</aside>

<h1 id="bibot-api-server-docs--admin-api">유저 Admin API</h1>

유저 Admin API 문서 입니다.

## getUser_1

<a id="opIdgetUser_1"></a>

> Code samples

```shell
# You can also use wget
curl -X GET http://localhost:8081/api/admin/v1/user \
  -H 'Accept: */*' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET http://localhost:8081/api/admin/v1/user HTTP/1.1
Host: localhost:8081
Accept: */*

```

`GET /api/admin/v1/user`

*유저 조회*

UUID 기반 유저 단건조회 API 입니다.

<h3 id="getuser_1-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|query|string(uuid)|false|none|

> Example responses

> 200 Response

<h3 id="getuser_1-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[BaseResBibotUserDTO](#schemabaseresbibotuserdto)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
jwtAuth
</aside>

## updateUserInfo

<a id="opIdupdateUserInfo"></a>

> Code samples

```shell
# You can also use wget
curl -X PUT http://localhost:8081/api/admin/v1/user \
  -H 'Content-Type: application/json' \
  -H 'Accept: */*' \
  -H 'Authorization: Bearer {access-token}'

```

```http
PUT http://localhost:8081/api/admin/v1/user HTTP/1.1
Host: localhost:8081
Content-Type: application/json
Accept: */*

```

`PUT /api/admin/v1/user`

*유저 업데이트*

유저 정보 업데이트 API 입니다.

> Body parameter

```json
{
  "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
  "firstName": "string",
  "lastName": "string",
  "profileUrl": "string",
  "email": "string",
  "duty": "string",
  "teamId": 0
}
```

<h3 id="updateuserinfo-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[UpdateUserReq](#schemaupdateuserreq)|true|none|

> Example responses

> 200 Response

<h3 id="updateuserinfo-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[BaseResUUID](#schemabaseresuuid)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
jwtAuth
</aside>

## addUser

<a id="opIdaddUser"></a>

> Code samples

```shell
# You can also use wget
curl -X POST http://localhost:8081/api/admin/v1/user \
  -H 'Content-Type: application/json' \
  -H 'Accept: */*' \
  -H 'Authorization: Bearer {access-token}'

```

```http
POST http://localhost:8081/api/admin/v1/user HTTP/1.1
Host: localhost:8081
Content-Type: application/json
Accept: */*

```

`POST /api/admin/v1/user`

*유저 추가*

새로운 유저 생성 API 입니다. 유저는 회원가입이 따로 없고 해당 API로 어드민이 생성 해 줍니다.

> Body parameter

```json
{
  "firstName": "string",
  "lastName": "string",
  "profileUrl": "string",
  "email": "string",
  "duty": "string",
  "teamId": 0
}
```

<h3 id="adduser-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[CreateUserReq](#schemacreateuserreq)|true|none|

> Example responses

> 200 Response

<h3 id="adduser-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[BaseResCreateUserRes](#schemabaserescreateuserres)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
jwtAuth
</aside>

## deleteUser

<a id="opIddeleteUser"></a>

> Code samples

```shell
# You can also use wget
curl -X DELETE http://localhost:8081/api/admin/v1/user \
  -H 'Accept: */*' \
  -H 'Authorization: Bearer {access-token}'

```

```http
DELETE http://localhost:8081/api/admin/v1/user HTTP/1.1
Host: localhost:8081
Accept: */*

```

`DELETE /api/admin/v1/user`

*유저 삭제*

유저 삭제 API 입니다.

<h3 id="deleteuser-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|query|string(uuid)|false|none|

> Example responses

> 200 Response

<h3 id="deleteuser-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[BaseResUUID](#schemabaseresuuid)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
jwtAuth
</aside>

## changeUserRole

<a id="opIdchangeUserRole"></a>

> Code samples

```shell
# You can also use wget
curl -X PUT http://localhost:8081/api/admin/v1/user/update/role \
  -H 'Content-Type: application/json' \
  -H 'Accept: */*' \
  -H 'Authorization: Bearer {access-token}'

```

```http
PUT http://localhost:8081/api/admin/v1/user/update/role HTTP/1.1
Host: localhost:8081
Content-Type: application/json
Accept: */*

```

`PUT /api/admin/v1/user/update/role`

*유저 롤 변경*

유저 롤 정보 변경 API 입니다.

> Body parameter

```json
{
  "userId": "2c4a230c-5085-4924-a3e1-25fb4fc5965b",
  "prevRole": "USER",
  "nextRole": "USER"
}
```

<h3 id="changeuserrole-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[ChangeUserRole](#schemachangeuserrole)|true|none|

> Example responses

> 200 Response

<h3 id="changeuserrole-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[BaseResUUID](#schemabaseresuuid)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
jwtAuth
</aside>

## getUsers

<a id="opIdgetUsers"></a>

> Code samples

```shell
# You can also use wget
curl -X GET http://localhost:8081/api/admin/v1/user/search?page=0&size=1&sort=string \
  -H 'Accept: */*' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET http://localhost:8081/api/admin/v1/user/search?page=0&size=1&sort=string HTTP/1.1
Host: localhost:8081
Accept: */*

```

`GET /api/admin/v1/user/search`

*유저 검색*

유저 검색 API 입니다. 검색 조건으로는 부서번호, 팀 번호, 이름이 있습니다.

<h3 id="getusers-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|department|query|integer(int64)|false|none|
|team|query|integer(int64)|false|none|
|name|query|string|false|none|
|pageable|query|[Pageable](#schemapageable)|true|none|

> Example responses

> 200 Response

<h3 id="getusers-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[BaseResSearchUserRes](#schemabaseressearchuserres)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
jwtAuth
</aside>

## getAdminInfoList

<a id="opIdgetAdminInfoList"></a>

> Code samples

```shell
# You can also use wget
curl -X GET http://localhost:8081/api/admin/v1/user/admin/all \
  -H 'Accept: */*' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET http://localhost:8081/api/admin/v1/user/admin/all HTTP/1.1
Host: localhost:8081
Accept: */*

```

`GET /api/admin/v1/user/admin/all`

*관리자 유저 조회*

관리자 권한을 가진 유저를 조회하는 API 입니다.

> Example responses

> 200 Response

<h3 id="getadmininfolist-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[BaseResListGetAdminInfo](#schemabasereslistgetadmininfo)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
jwtAuth
</aside>

<h1 id="bibot-api-server-docs--api">초기 셋업 API</h1>

초기 셋업 Admin API 문서 입니다.

## initializeService

<a id="opIdinitializeService"></a>

> Code samples

```shell
# You can also use wget
curl -X POST http://localhost:8081/api/admin/v1/init \
  -H 'Content-Type: application/json' \
  -H 'Accept: */*' \
  -H 'Authorization: Bearer {access-token}'

```

```http
POST http://localhost:8081/api/admin/v1/init HTTP/1.1
Host: localhost:8081
Content-Type: application/json
Accept: */*

```

`POST /api/admin/v1/init`

*서비스 초기 셋업*

서비스 초기 셋업 API 입니다. 슈퍼 어드민 Root 유저를 셋업합니다.

> Body parameter

```json
{
  "rootEmail": "string",
  "rootPassword": "string",
  "firstName": "string",
  "lastName": "string",
  "email": "string",
  "password": "string",
  "departmentList": [
    {
      "name": "string",
      "teams": [
        "string"
      ]
    }
  ],
  "rootTeamName": "string"
}
```

<h3 id="initializeservice-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[InitRootUserSetupReq](#schemainitrootusersetupreq)|true|none|

> Example responses

> 200 Response

<h3 id="initializeservice-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[BaseResBoolean](#schemabaseresboolean)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
jwtAuth
</aside>

<h1 id="bibot-api-server-docs--service-api">공지사항 Service API</h1>

공지사항 Service API 문서 입니다.

## getNotice

<a id="opIdgetNotice"></a>

> Code samples

```shell
# You can also use wget
curl -X GET http://localhost:8081/api/v1/notice \
  -H 'Accept: */*' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET http://localhost:8081/api/v1/notice HTTP/1.1
Host: localhost:8081
Accept: */*

```

`GET /api/v1/notice`

*공지사항 조회*

공지사항 단건 조회 API 입니다.

<h3 id="getnotice-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|query|integer(int64)|false|none|

> Example responses

> 200 Response

<h3 id="getnotice-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[BaseResNoticeDTO](#schemabaseresnoticedto)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
jwtAuth
</aside>

## searchNotice

<a id="opIdsearchNotice"></a>

> Code samples

```shell
# You can also use wget
curl -X GET http://localhost:8081/api/v1/notice/search?page=0&size=1&sort=string \
  -H 'Accept: */*' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET http://localhost:8081/api/v1/notice/search?page=0&size=1&sort=string HTTP/1.1
Host: localhost:8081
Accept: */*

```

`GET /api/v1/notice/search`

*공지사항 검색*

공지사항 검색 API 입니다. 검색 조건으로는 제목, 타입, 페이지 번호가 있습니다.

<h3 id="searchnotice-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|title|query|string|false|none|
|type|query|string|false|none|
|pageable|query|[Pageable](#schemapageable)|true|none|

#### Enumerated Values

|Parameter|Value|
|---|---|
|type|COMMON|
|type|INSPECTION|
|type|SYSTEM|

> Example responses

> 200 Response

<h3 id="searchnotice-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[BaseResSearchNoticeRes](#schemabaseressearchnoticeres)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
jwtAuth
</aside>

## getNoticeMain

<a id="opIdgetNoticeMain"></a>

> Code samples

```shell
# You can also use wget
curl -X GET http://localhost:8081/api/v1/notice/main \
  -H 'Accept: */*' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET http://localhost:8081/api/v1/notice/main HTTP/1.1
Host: localhost:8081
Accept: */*

```

`GET /api/v1/notice/main`

*공지사항 썸네일 출력*

메인 화면 공지사항 썸네일 출력 API 입니다.

> Example responses

> 200 Response

<h3 id="getnoticemain-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[BaseResListNoticeDTO](#schemabasereslistnoticedto)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
jwtAuth
</aside>

<h1 id="bibot-api-server-docs--service-api">유저 Service API</h1>

유저 Service API 문서 입니다.

## updateProfile

<a id="opIdupdateProfile"></a>

> Code samples

```shell
# You can also use wget
curl -X PUT http://localhost:8081/api/v1/user/profile \
  -H 'Content-Type: application/json' \
  -H 'Accept: */*' \
  -H 'Authorization: Bearer {access-token}'

```

```http
PUT http://localhost:8081/api/v1/user/profile HTTP/1.1
Host: localhost:8081
Content-Type: application/json
Accept: */*

```

`PUT /api/v1/user/profile`

*유저 프로필 변경 API*

> Body parameter

```json
{
  "profile_url": "string"
}
```

<h3 id="updateprofile-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[user_profile_body](#schemauser_profile_body)|false|none|

> Example responses

> 200 Response

<h3 id="updateprofile-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[BaseResString](#schemabaseresstring)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
jwtAuth
</aside>

## addProfile

<a id="opIdaddProfile"></a>

> Code samples

```shell
# You can also use wget
curl -X POST http://localhost:8081/api/v1/user/profile \
  -H 'Content-Type: application/json' \
  -H 'Accept: */*' \
  -H 'Authorization: Bearer {access-token}'

```

```http
POST http://localhost:8081/api/v1/user/profile HTTP/1.1
Host: localhost:8081
Content-Type: application/json
Accept: */*

```

`POST /api/v1/user/profile`

*유저 프로필 업데이트 API*

유저 프로필 이미지를 업데이트 하는 API 입니다.

> Body parameter

```json
{
  "profile_url": "string"
}
```

<h3 id="addprofile-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[user_profile_body_1](#schemauser_profile_body_1)|false|none|

> Example responses

> 200 Response

<h3 id="addprofile-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[BaseResString](#schemabaseresstring)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
jwtAuth
</aside>

## deleteProfile

<a id="opIddeleteProfile"></a>

> Code samples

```shell
# You can also use wget
curl -X DELETE http://localhost:8081/api/v1/user/profile?userId=497f6eca-6276-4993-bfeb-53cbbbba6f08 \
  -H 'Accept: */*' \
  -H 'Authorization: Bearer {access-token}'

```

```http
DELETE http://localhost:8081/api/v1/user/profile?userId=497f6eca-6276-4993-bfeb-53cbbbba6f08 HTTP/1.1
Host: localhost:8081
Accept: */*

```

`DELETE /api/v1/user/profile`

*유저 프로필 삭제 API*

유저 프로필 이미지 삭제 API 입니다.

<h3 id="deleteprofile-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|userId|query|string(uuid)|true|none|

> Example responses

> 200 Response

<h3 id="deleteprofile-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[BaseResString](#schemabaseresstring)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
jwtAuth
</aside>

## resetPassword

<a id="opIdresetPassword"></a>

> Code samples

```shell
# You can also use wget
curl -X PUT http://localhost:8081/api/v1/user/password/reset \
  -H 'Content-Type: application/json' \
  -H 'Accept: */*' \
  -H 'Authorization: Bearer {access-token}'

```

```http
PUT http://localhost:8081/api/v1/user/password/reset HTTP/1.1
Host: localhost:8081
Content-Type: application/json
Accept: */*

```

`PUT /api/v1/user/password/reset`

*비밀번호 변경 API*

오픈 API와 차이점이 있다면, 로그인 이후 유저가 직접 비밀번호를 변경한다는 점.

> Body parameter

```json
{
  "newPassword": "string"
}
```

<h3 id="resetpassword-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[ChangeUserPassword](#schemachangeuserpassword)|true|none|

> Example responses

> 200 Response

<h3 id="resetpassword-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[BaseResBoolean](#schemabaseresboolean)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
jwtAuth
</aside>

## getUser

<a id="opIdgetUser"></a>

> Code samples

```shell
# You can also use wget
curl -X GET http://localhost:8081/api/v1/user \
  -H 'Accept: */*' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET http://localhost:8081/api/v1/user HTTP/1.1
Host: localhost:8081
Accept: */*

```

`GET /api/v1/user`

*유저 정보 조회*

UUID 기반 유저 정보 조회 API 입니다.

<h3 id="getuser-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|query|string(uuid)|false|none|

> Example responses

> 200 Response

<h3 id="getuser-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[BaseResBibotUserDTO](#schemabaseresbibotuserdto)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
jwtAuth
</aside>

## getMyUserInfo

<a id="opIdgetMyUserInfo"></a>

> Code samples

```shell
# You can also use wget
curl -X GET http://localhost:8081/api/v1/user/myInfo \
  -H 'Accept: */*' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET http://localhost:8081/api/v1/user/myInfo HTTP/1.1
Host: localhost:8081
Accept: */*

```

`GET /api/v1/user/myInfo`

*내 정보 조회*

요청자의 토큰 정보에 맞는 유저 정보를 리턴 해 주는 API 입니다.

> Example responses

> 200 Response

<h3 id="getmyuserinfo-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[BaseResBibotUserInfo](#schemabaseresbibotuserinfo)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
jwtAuth
</aside>

## getUserInfo

<a id="opIdgetUserInfo"></a>

> Code samples

```shell
# You can also use wget
curl -X GET http://localhost:8081/api/v1/user/info \
  -H 'Accept: */*' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET http://localhost:8081/api/v1/user/info HTTP/1.1
Host: localhost:8081
Accept: */*

```

`GET /api/v1/user/info`

*유저 정보 상세 조회*

유저 정보, 팀 및 부서 정보까지 조회하는 API 입니다.

<h3 id="getuserinfo-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|query|string(uuid)|false|none|

> Example responses

> 200 Response

<h3 id="getuserinfo-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[BaseResBibotUserInfo](#schemabaseresbibotuserinfo)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
jwtAuth
</aside>

# Schemas

<h2 id="tocS_BaseResString">BaseResString</h2>
<!-- backwards compatibility -->
<a id="schemabaseresstring"></a>
<a id="schema_BaseResString"></a>
<a id="tocSbaseresstring"></a>
<a id="tocsbaseresstring"></a>

```json
{
  "status": "100 CONTINUE",
  "data": "string",
  "message": "string"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|status|string|false|none|none|
|data|string|false|none|none|
|message|string|false|none|none|

#### Enumerated Values

|Property|Value|
|---|---|
|status|100 CONTINUE|
|status|101 SWITCHING_PROTOCOLS|
|status|102 PROCESSING|
|status|103 EARLY_HINTS|
|status|103 CHECKPOINT|
|status|200 OK|
|status|201 CREATED|
|status|202 ACCEPTED|
|status|203 NON_AUTHORITATIVE_INFORMATION|
|status|204 NO_CONTENT|
|status|205 RESET_CONTENT|
|status|206 PARTIAL_CONTENT|
|status|207 MULTI_STATUS|
|status|208 ALREADY_REPORTED|
|status|226 IM_USED|
|status|300 MULTIPLE_CHOICES|
|status|301 MOVED_PERMANENTLY|
|status|302 FOUND|
|status|302 MOVED_TEMPORARILY|
|status|303 SEE_OTHER|
|status|304 NOT_MODIFIED|
|status|305 USE_PROXY|
|status|307 TEMPORARY_REDIRECT|
|status|308 PERMANENT_REDIRECT|
|status|400 BAD_REQUEST|
|status|401 UNAUTHORIZED|
|status|402 PAYMENT_REQUIRED|
|status|403 FORBIDDEN|
|status|404 NOT_FOUND|
|status|405 METHOD_NOT_ALLOWED|
|status|406 NOT_ACCEPTABLE|
|status|407 PROXY_AUTHENTICATION_REQUIRED|
|status|408 REQUEST_TIMEOUT|
|status|409 CONFLICT|
|status|410 GONE|
|status|411 LENGTH_REQUIRED|
|status|412 PRECONDITION_FAILED|
|status|413 PAYLOAD_TOO_LARGE|
|status|413 REQUEST_ENTITY_TOO_LARGE|
|status|414 URI_TOO_LONG|
|status|414 REQUEST_URI_TOO_LONG|
|status|415 UNSUPPORTED_MEDIA_TYPE|
|status|416 REQUESTED_RANGE_NOT_SATISFIABLE|
|status|417 EXPECTATION_FAILED|
|status|418 I_AM_A_TEAPOT|
|status|419 INSUFFICIENT_SPACE_ON_RESOURCE|
|status|420 METHOD_FAILURE|
|status|421 DESTINATION_LOCKED|
|status|422 UNPROCESSABLE_ENTITY|
|status|423 LOCKED|
|status|424 FAILED_DEPENDENCY|
|status|425 TOO_EARLY|
|status|426 UPGRADE_REQUIRED|
|status|428 PRECONDITION_REQUIRED|
|status|429 TOO_MANY_REQUESTS|
|status|431 REQUEST_HEADER_FIELDS_TOO_LARGE|
|status|451 UNAVAILABLE_FOR_LEGAL_REASONS|
|status|500 INTERNAL_SERVER_ERROR|
|status|501 NOT_IMPLEMENTED|
|status|502 BAD_GATEWAY|
|status|503 SERVICE_UNAVAILABLE|
|status|504 GATEWAY_TIMEOUT|
|status|505 HTTP_VERSION_NOT_SUPPORTED|
|status|506 VARIANT_ALSO_NEGOTIATES|
|status|507 INSUFFICIENT_STORAGE|
|status|508 LOOP_DETECTED|
|status|509 BANDWIDTH_LIMIT_EXCEEDED|
|status|510 NOT_EXTENDED|
|status|511 NETWORK_AUTHENTICATION_REQUIRED|

<h2 id="tocS_ChangeUserPassword">ChangeUserPassword</h2>
<!-- backwards compatibility -->
<a id="schemachangeuserpassword"></a>
<a id="schema_ChangeUserPassword"></a>
<a id="tocSchangeuserpassword"></a>
<a id="tocschangeuserpassword"></a>

```json
{
  "newPassword": "string"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|newPassword|string|false|none|none|

<h2 id="tocS_BaseResBoolean">BaseResBoolean</h2>
<!-- backwards compatibility -->
<a id="schemabaseresboolean"></a>
<a id="schema_BaseResBoolean"></a>
<a id="tocSbaseresboolean"></a>
<a id="tocsbaseresboolean"></a>

```json
{
  "status": "100 CONTINUE",
  "data": true,
  "message": "string"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|status|string|false|none|none|
|data|boolean|false|none|none|
|message|string|false|none|none|

#### Enumerated Values

|Property|Value|
|---|---|
|status|100 CONTINUE|
|status|101 SWITCHING_PROTOCOLS|
|status|102 PROCESSING|
|status|103 EARLY_HINTS|
|status|103 CHECKPOINT|
|status|200 OK|
|status|201 CREATED|
|status|202 ACCEPTED|
|status|203 NON_AUTHORITATIVE_INFORMATION|
|status|204 NO_CONTENT|
|status|205 RESET_CONTENT|
|status|206 PARTIAL_CONTENT|
|status|207 MULTI_STATUS|
|status|208 ALREADY_REPORTED|
|status|226 IM_USED|
|status|300 MULTIPLE_CHOICES|
|status|301 MOVED_PERMANENTLY|
|status|302 FOUND|
|status|302 MOVED_TEMPORARILY|
|status|303 SEE_OTHER|
|status|304 NOT_MODIFIED|
|status|305 USE_PROXY|
|status|307 TEMPORARY_REDIRECT|
|status|308 PERMANENT_REDIRECT|
|status|400 BAD_REQUEST|
|status|401 UNAUTHORIZED|
|status|402 PAYMENT_REQUIRED|
|status|403 FORBIDDEN|
|status|404 NOT_FOUND|
|status|405 METHOD_NOT_ALLOWED|
|status|406 NOT_ACCEPTABLE|
|status|407 PROXY_AUTHENTICATION_REQUIRED|
|status|408 REQUEST_TIMEOUT|
|status|409 CONFLICT|
|status|410 GONE|
|status|411 LENGTH_REQUIRED|
|status|412 PRECONDITION_FAILED|
|status|413 PAYLOAD_TOO_LARGE|
|status|413 REQUEST_ENTITY_TOO_LARGE|
|status|414 URI_TOO_LONG|
|status|414 REQUEST_URI_TOO_LONG|
|status|415 UNSUPPORTED_MEDIA_TYPE|
|status|416 REQUESTED_RANGE_NOT_SATISFIABLE|
|status|417 EXPECTATION_FAILED|
|status|418 I_AM_A_TEAPOT|
|status|419 INSUFFICIENT_SPACE_ON_RESOURCE|
|status|420 METHOD_FAILURE|
|status|421 DESTINATION_LOCKED|
|status|422 UNPROCESSABLE_ENTITY|
|status|423 LOCKED|
|status|424 FAILED_DEPENDENCY|
|status|425 TOO_EARLY|
|status|426 UPGRADE_REQUIRED|
|status|428 PRECONDITION_REQUIRED|
|status|429 TOO_MANY_REQUESTS|
|status|431 REQUEST_HEADER_FIELDS_TOO_LARGE|
|status|451 UNAVAILABLE_FOR_LEGAL_REASONS|
|status|500 INTERNAL_SERVER_ERROR|
|status|501 NOT_IMPLEMENTED|
|status|502 BAD_GATEWAY|
|status|503 SERVICE_UNAVAILABLE|
|status|504 GATEWAY_TIMEOUT|
|status|505 HTTP_VERSION_NOT_SUPPORTED|
|status|506 VARIANT_ALSO_NEGOTIATES|
|status|507 INSUFFICIENT_STORAGE|
|status|508 LOOP_DETECTED|
|status|509 BANDWIDTH_LIMIT_EXCEEDED|
|status|510 NOT_EXTENDED|
|status|511 NETWORK_AUTHENTICATION_REQUIRED|

<h2 id="tocS_UpdateNoticeReq">UpdateNoticeReq</h2>
<!-- backwards compatibility -->
<a id="schemaupdatenoticereq"></a>
<a id="schema_UpdateNoticeReq"></a>
<a id="tocSupdatenoticereq"></a>
<a id="tocsupdatenoticereq"></a>

```json
{
  "title": "string",
  "content": "string",
  "type": "COMMON",
  "id": 0
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|title|string|false|none|none|
|content|string|false|none|none|
|type|string|false|none|none|
|id|integer(int64)|false|none|none|

#### Enumerated Values

|Property|Value|
|---|---|
|type|COMMON|
|type|INSPECTION|
|type|SYSTEM|

<h2 id="tocS_BaseResLong">BaseResLong</h2>
<!-- backwards compatibility -->
<a id="schemabasereslong"></a>
<a id="schema_BaseResLong"></a>
<a id="tocSbasereslong"></a>
<a id="tocsbasereslong"></a>

```json
{
  "status": "100 CONTINUE",
  "data": 0,
  "message": "string"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|status|string|false|none|none|
|data|integer(int64)|false|none|none|
|message|string|false|none|none|

#### Enumerated Values

|Property|Value|
|---|---|
|status|100 CONTINUE|
|status|101 SWITCHING_PROTOCOLS|
|status|102 PROCESSING|
|status|103 EARLY_HINTS|
|status|103 CHECKPOINT|
|status|200 OK|
|status|201 CREATED|
|status|202 ACCEPTED|
|status|203 NON_AUTHORITATIVE_INFORMATION|
|status|204 NO_CONTENT|
|status|205 RESET_CONTENT|
|status|206 PARTIAL_CONTENT|
|status|207 MULTI_STATUS|
|status|208 ALREADY_REPORTED|
|status|226 IM_USED|
|status|300 MULTIPLE_CHOICES|
|status|301 MOVED_PERMANENTLY|
|status|302 FOUND|
|status|302 MOVED_TEMPORARILY|
|status|303 SEE_OTHER|
|status|304 NOT_MODIFIED|
|status|305 USE_PROXY|
|status|307 TEMPORARY_REDIRECT|
|status|308 PERMANENT_REDIRECT|
|status|400 BAD_REQUEST|
|status|401 UNAUTHORIZED|
|status|402 PAYMENT_REQUIRED|
|status|403 FORBIDDEN|
|status|404 NOT_FOUND|
|status|405 METHOD_NOT_ALLOWED|
|status|406 NOT_ACCEPTABLE|
|status|407 PROXY_AUTHENTICATION_REQUIRED|
|status|408 REQUEST_TIMEOUT|
|status|409 CONFLICT|
|status|410 GONE|
|status|411 LENGTH_REQUIRED|
|status|412 PRECONDITION_FAILED|
|status|413 PAYLOAD_TOO_LARGE|
|status|413 REQUEST_ENTITY_TOO_LARGE|
|status|414 URI_TOO_LONG|
|status|414 REQUEST_URI_TOO_LONG|
|status|415 UNSUPPORTED_MEDIA_TYPE|
|status|416 REQUESTED_RANGE_NOT_SATISFIABLE|
|status|417 EXPECTATION_FAILED|
|status|418 I_AM_A_TEAPOT|
|status|419 INSUFFICIENT_SPACE_ON_RESOURCE|
|status|420 METHOD_FAILURE|
|status|421 DESTINATION_LOCKED|
|status|422 UNPROCESSABLE_ENTITY|
|status|423 LOCKED|
|status|424 FAILED_DEPENDENCY|
|status|425 TOO_EARLY|
|status|426 UPGRADE_REQUIRED|
|status|428 PRECONDITION_REQUIRED|
|status|429 TOO_MANY_REQUESTS|
|status|431 REQUEST_HEADER_FIELDS_TOO_LARGE|
|status|451 UNAVAILABLE_FOR_LEGAL_REASONS|
|status|500 INTERNAL_SERVER_ERROR|
|status|501 NOT_IMPLEMENTED|
|status|502 BAD_GATEWAY|
|status|503 SERVICE_UNAVAILABLE|
|status|504 GATEWAY_TIMEOUT|
|status|505 HTTP_VERSION_NOT_SUPPORTED|
|status|506 VARIANT_ALSO_NEGOTIATES|
|status|507 INSUFFICIENT_STORAGE|
|status|508 LOOP_DETECTED|
|status|509 BANDWIDTH_LIMIT_EXCEEDED|
|status|510 NOT_EXTENDED|
|status|511 NETWORK_AUTHENTICATION_REQUIRED|

<h2 id="tocS_UpdateUserReq">UpdateUserReq</h2>
<!-- backwards compatibility -->
<a id="schemaupdateuserreq"></a>
<a id="schema_UpdateUserReq"></a>
<a id="tocSupdateuserreq"></a>
<a id="tocsupdateuserreq"></a>

```json
{
  "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
  "firstName": "string",
  "lastName": "string",
  "profileUrl": "string",
  "email": "string",
  "duty": "string",
  "teamId": 0
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|string(uuid)|false|none|none|
|firstName|string|false|none|none|
|lastName|string|false|none|none|
|profileUrl|string|false|none|none|
|email|string|false|none|none|
|duty|string|false|none|none|
|teamId|integer(int64)|false|none|none|

<h2 id="tocS_BaseResUUID">BaseResUUID</h2>
<!-- backwards compatibility -->
<a id="schemabaseresuuid"></a>
<a id="schema_BaseResUUID"></a>
<a id="tocSbaseresuuid"></a>
<a id="tocsbaseresuuid"></a>

```json
{
  "status": "100 CONTINUE",
  "data": "808ac6e4-93ed-4040-85a5-6c71a2444e90",
  "message": "string"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|status|string|false|none|none|
|data|string(uuid)|false|none|none|
|message|string|false|none|none|

#### Enumerated Values

|Property|Value|
|---|---|
|status|100 CONTINUE|
|status|101 SWITCHING_PROTOCOLS|
|status|102 PROCESSING|
|status|103 EARLY_HINTS|
|status|103 CHECKPOINT|
|status|200 OK|
|status|201 CREATED|
|status|202 ACCEPTED|
|status|203 NON_AUTHORITATIVE_INFORMATION|
|status|204 NO_CONTENT|
|status|205 RESET_CONTENT|
|status|206 PARTIAL_CONTENT|
|status|207 MULTI_STATUS|
|status|208 ALREADY_REPORTED|
|status|226 IM_USED|
|status|300 MULTIPLE_CHOICES|
|status|301 MOVED_PERMANENTLY|
|status|302 FOUND|
|status|302 MOVED_TEMPORARILY|
|status|303 SEE_OTHER|
|status|304 NOT_MODIFIED|
|status|305 USE_PROXY|
|status|307 TEMPORARY_REDIRECT|
|status|308 PERMANENT_REDIRECT|
|status|400 BAD_REQUEST|
|status|401 UNAUTHORIZED|
|status|402 PAYMENT_REQUIRED|
|status|403 FORBIDDEN|
|status|404 NOT_FOUND|
|status|405 METHOD_NOT_ALLOWED|
|status|406 NOT_ACCEPTABLE|
|status|407 PROXY_AUTHENTICATION_REQUIRED|
|status|408 REQUEST_TIMEOUT|
|status|409 CONFLICT|
|status|410 GONE|
|status|411 LENGTH_REQUIRED|
|status|412 PRECONDITION_FAILED|
|status|413 PAYLOAD_TOO_LARGE|
|status|413 REQUEST_ENTITY_TOO_LARGE|
|status|414 URI_TOO_LONG|
|status|414 REQUEST_URI_TOO_LONG|
|status|415 UNSUPPORTED_MEDIA_TYPE|
|status|416 REQUESTED_RANGE_NOT_SATISFIABLE|
|status|417 EXPECTATION_FAILED|
|status|418 I_AM_A_TEAPOT|
|status|419 INSUFFICIENT_SPACE_ON_RESOURCE|
|status|420 METHOD_FAILURE|
|status|421 DESTINATION_LOCKED|
|status|422 UNPROCESSABLE_ENTITY|
|status|423 LOCKED|
|status|424 FAILED_DEPENDENCY|
|status|425 TOO_EARLY|
|status|426 UPGRADE_REQUIRED|
|status|428 PRECONDITION_REQUIRED|
|status|429 TOO_MANY_REQUESTS|
|status|431 REQUEST_HEADER_FIELDS_TOO_LARGE|
|status|451 UNAVAILABLE_FOR_LEGAL_REASONS|
|status|500 INTERNAL_SERVER_ERROR|
|status|501 NOT_IMPLEMENTED|
|status|502 BAD_GATEWAY|
|status|503 SERVICE_UNAVAILABLE|
|status|504 GATEWAY_TIMEOUT|
|status|505 HTTP_VERSION_NOT_SUPPORTED|
|status|506 VARIANT_ALSO_NEGOTIATES|
|status|507 INSUFFICIENT_STORAGE|
|status|508 LOOP_DETECTED|
|status|509 BANDWIDTH_LIMIT_EXCEEDED|
|status|510 NOT_EXTENDED|
|status|511 NETWORK_AUTHENTICATION_REQUIRED|

<h2 id="tocS_ChangeUserRole">ChangeUserRole</h2>
<!-- backwards compatibility -->
<a id="schemachangeuserrole"></a>
<a id="schema_ChangeUserRole"></a>
<a id="tocSchangeuserrole"></a>
<a id="tocschangeuserrole"></a>

```json
{
  "userId": "2c4a230c-5085-4924-a3e1-25fb4fc5965b",
  "prevRole": "USER",
  "nextRole": "USER"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|userId|string(uuid)|false|none|none|
|prevRole|string|false|none|none|
|nextRole|string|false|none|none|

#### Enumerated Values

|Property|Value|
|---|---|
|prevRole|USER|
|prevRole|ADMIN|
|prevRole|SUPER_ADMIN|
|nextRole|USER|
|nextRole|ADMIN|
|nextRole|SUPER_ADMIN|

<h2 id="tocS_TeamDTO">TeamDTO</h2>
<!-- backwards compatibility -->
<a id="schemateamdto"></a>
<a id="schema_TeamDTO"></a>
<a id="tocSteamdto"></a>
<a id="tocsteamdto"></a>

```json
{
  "id": 0,
  "name": "string",
  "departmentId": 0
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|integer(int64)|false|none|none|
|name|string|false|none|none|
|departmentId|integer(int64)|false|none|none|

<h2 id="tocS_DepartmentDTO">DepartmentDTO</h2>
<!-- backwards compatibility -->
<a id="schemadepartmentdto"></a>
<a id="schema_DepartmentDTO"></a>
<a id="tocSdepartmentdto"></a>
<a id="tocsdepartmentdto"></a>

```json
{
  "id": 0,
  "name": "string"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|integer(int64)|false|none|none|
|name|string|false|none|none|

<h2 id="tocS_VerifyEmailReq">VerifyEmailReq</h2>
<!-- backwards compatibility -->
<a id="schemaverifyemailreq"></a>
<a id="schema_VerifyEmailReq"></a>
<a id="tocSverifyemailreq"></a>
<a id="tocsverifyemailreq"></a>

```json
{
  "email": "string",
  "verifyCode": 0
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|email|string|false|none|none|
|verifyCode|integer(int32)|false|none|none|

<h2 id="tocS_CreateNoticeReq">CreateNoticeReq</h2>
<!-- backwards compatibility -->
<a id="schemacreatenoticereq"></a>
<a id="schema_CreateNoticeReq"></a>
<a id="tocScreatenoticereq"></a>
<a id="tocscreatenoticereq"></a>

```json
{
  "title": "string",
  "content": "string",
  "type": "COMMON"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|title|string|false|none|none|
|content|string|false|none|none|
|type|string|false|none|none|

#### Enumerated Values

|Property|Value|
|---|---|
|type|COMMON|
|type|INSPECTION|
|type|SYSTEM|

<h2 id="tocS_CreateUserReq">CreateUserReq</h2>
<!-- backwards compatibility -->
<a id="schemacreateuserreq"></a>
<a id="schema_CreateUserReq"></a>
<a id="tocScreateuserreq"></a>
<a id="tocscreateuserreq"></a>

```json
{
  "firstName": "string",
  "lastName": "string",
  "profileUrl": "string",
  "email": "string",
  "duty": "string",
  "teamId": 0
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|firstName|string|false|none|none|
|lastName|string|false|none|none|
|profileUrl|string|false|none|none|
|email|string|false|none|none|
|duty|string|false|none|none|
|teamId|integer(int64)|false|none|none|

<h2 id="tocS_BaseResCreateUserRes">BaseResCreateUserRes</h2>
<!-- backwards compatibility -->
<a id="schemabaserescreateuserres"></a>
<a id="schema_BaseResCreateUserRes"></a>
<a id="tocSbaserescreateuserres"></a>
<a id="tocsbaserescreateuserres"></a>

```json
{
  "status": "100 CONTINUE",
  "data": {
    "userId": "2c4a230c-5085-4924-a3e1-25fb4fc5965b"
  },
  "message": "string"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|status|string|false|none|none|
|data|[CreateUserRes](#schemacreateuserres)|false|none|none|
|message|string|false|none|none|

#### Enumerated Values

|Property|Value|
|---|---|
|status|100 CONTINUE|
|status|101 SWITCHING_PROTOCOLS|
|status|102 PROCESSING|
|status|103 EARLY_HINTS|
|status|103 CHECKPOINT|
|status|200 OK|
|status|201 CREATED|
|status|202 ACCEPTED|
|status|203 NON_AUTHORITATIVE_INFORMATION|
|status|204 NO_CONTENT|
|status|205 RESET_CONTENT|
|status|206 PARTIAL_CONTENT|
|status|207 MULTI_STATUS|
|status|208 ALREADY_REPORTED|
|status|226 IM_USED|
|status|300 MULTIPLE_CHOICES|
|status|301 MOVED_PERMANENTLY|
|status|302 FOUND|
|status|302 MOVED_TEMPORARILY|
|status|303 SEE_OTHER|
|status|304 NOT_MODIFIED|
|status|305 USE_PROXY|
|status|307 TEMPORARY_REDIRECT|
|status|308 PERMANENT_REDIRECT|
|status|400 BAD_REQUEST|
|status|401 UNAUTHORIZED|
|status|402 PAYMENT_REQUIRED|
|status|403 FORBIDDEN|
|status|404 NOT_FOUND|
|status|405 METHOD_NOT_ALLOWED|
|status|406 NOT_ACCEPTABLE|
|status|407 PROXY_AUTHENTICATION_REQUIRED|
|status|408 REQUEST_TIMEOUT|
|status|409 CONFLICT|
|status|410 GONE|
|status|411 LENGTH_REQUIRED|
|status|412 PRECONDITION_FAILED|
|status|413 PAYLOAD_TOO_LARGE|
|status|413 REQUEST_ENTITY_TOO_LARGE|
|status|414 URI_TOO_LONG|
|status|414 REQUEST_URI_TOO_LONG|
|status|415 UNSUPPORTED_MEDIA_TYPE|
|status|416 REQUESTED_RANGE_NOT_SATISFIABLE|
|status|417 EXPECTATION_FAILED|
|status|418 I_AM_A_TEAPOT|
|status|419 INSUFFICIENT_SPACE_ON_RESOURCE|
|status|420 METHOD_FAILURE|
|status|421 DESTINATION_LOCKED|
|status|422 UNPROCESSABLE_ENTITY|
|status|423 LOCKED|
|status|424 FAILED_DEPENDENCY|
|status|425 TOO_EARLY|
|status|426 UPGRADE_REQUIRED|
|status|428 PRECONDITION_REQUIRED|
|status|429 TOO_MANY_REQUESTS|
|status|431 REQUEST_HEADER_FIELDS_TOO_LARGE|
|status|451 UNAVAILABLE_FOR_LEGAL_REASONS|
|status|500 INTERNAL_SERVER_ERROR|
|status|501 NOT_IMPLEMENTED|
|status|502 BAD_GATEWAY|
|status|503 SERVICE_UNAVAILABLE|
|status|504 GATEWAY_TIMEOUT|
|status|505 HTTP_VERSION_NOT_SUPPORTED|
|status|506 VARIANT_ALSO_NEGOTIATES|
|status|507 INSUFFICIENT_STORAGE|
|status|508 LOOP_DETECTED|
|status|509 BANDWIDTH_LIMIT_EXCEEDED|
|status|510 NOT_EXTENDED|
|status|511 NETWORK_AUTHENTICATION_REQUIRED|

<h2 id="tocS_CreateUserRes">CreateUserRes</h2>
<!-- backwards compatibility -->
<a id="schemacreateuserres"></a>
<a id="schema_CreateUserRes"></a>
<a id="tocScreateuserres"></a>
<a id="tocscreateuserres"></a>

```json
{
  "userId": "2c4a230c-5085-4924-a3e1-25fb4fc5965b"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|userId|string(uuid)|false|none|none|

<h2 id="tocS_CreateTeamReq">CreateTeamReq</h2>
<!-- backwards compatibility -->
<a id="schemacreateteamreq"></a>
<a id="schema_CreateTeamReq"></a>
<a id="tocScreateteamreq"></a>
<a id="tocscreateteamreq"></a>

```json
{
  "name": "string",
  "departmentId": 0
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|name|string|false|none|none|
|departmentId|integer(int64)|false|none|none|

<h2 id="tocS_CreateInitDepartmentAndTeams">CreateInitDepartmentAndTeams</h2>
<!-- backwards compatibility -->
<a id="schemacreateinitdepartmentandteams"></a>
<a id="schema_CreateInitDepartmentAndTeams"></a>
<a id="tocScreateinitdepartmentandteams"></a>
<a id="tocscreateinitdepartmentandteams"></a>

```json
{
  "name": "string",
  "teams": [
    "string"
  ]
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|name|string|false|none|none|
|teams|[string]|false|none|none|

<h2 id="tocS_InitRootUserSetupReq">InitRootUserSetupReq</h2>
<!-- backwards compatibility -->
<a id="schemainitrootusersetupreq"></a>
<a id="schema_InitRootUserSetupReq"></a>
<a id="tocSinitrootusersetupreq"></a>
<a id="tocsinitrootusersetupreq"></a>

```json
{
  "rootEmail": "string",
  "rootPassword": "string",
  "firstName": "string",
  "lastName": "string",
  "email": "string",
  "password": "string",
  "departmentList": [
    {
      "name": "string",
      "teams": [
        "string"
      ]
    }
  ],
  "rootTeamName": "string"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|rootEmail|string|false|none|none|
|rootPassword|string|false|none|none|
|firstName|string|false|none|none|
|lastName|string|false|none|none|
|email|string|false|none|none|
|password|string|false|none|none|
|departmentList|[[CreateInitDepartmentAndTeams](#schemacreateinitdepartmentandteams)]|false|none|none|
|rootTeamName|string|false|none|none|

<h2 id="tocS_AddDepartmentReq">AddDepartmentReq</h2>
<!-- backwards compatibility -->
<a id="schemaadddepartmentreq"></a>
<a id="schema_AddDepartmentReq"></a>
<a id="tocSadddepartmentreq"></a>
<a id="tocsadddepartmentreq"></a>

```json
{
  "name": "string"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|name|string|false|none|none|

<h2 id="tocS_BaseResBibotUserDTO">BaseResBibotUserDTO</h2>
<!-- backwards compatibility -->
<a id="schemabaseresbibotuserdto"></a>
<a id="schema_BaseResBibotUserDTO"></a>
<a id="tocSbaseresbibotuserdto"></a>
<a id="tocsbaseresbibotuserdto"></a>

```json
{
  "status": "100 CONTINUE",
  "data": {
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "firstName": "string",
    "lastName": "string",
    "userRole": "USER",
    "profileUrl": "string",
    "email": "string",
    "duty": "string"
  },
  "message": "string"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|status|string|false|none|none|
|data|[BibotUserDTO](#schemabibotuserdto)|false|none|none|
|message|string|false|none|none|

#### Enumerated Values

|Property|Value|
|---|---|
|status|100 CONTINUE|
|status|101 SWITCHING_PROTOCOLS|
|status|102 PROCESSING|
|status|103 EARLY_HINTS|
|status|103 CHECKPOINT|
|status|200 OK|
|status|201 CREATED|
|status|202 ACCEPTED|
|status|203 NON_AUTHORITATIVE_INFORMATION|
|status|204 NO_CONTENT|
|status|205 RESET_CONTENT|
|status|206 PARTIAL_CONTENT|
|status|207 MULTI_STATUS|
|status|208 ALREADY_REPORTED|
|status|226 IM_USED|
|status|300 MULTIPLE_CHOICES|
|status|301 MOVED_PERMANENTLY|
|status|302 FOUND|
|status|302 MOVED_TEMPORARILY|
|status|303 SEE_OTHER|
|status|304 NOT_MODIFIED|
|status|305 USE_PROXY|
|status|307 TEMPORARY_REDIRECT|
|status|308 PERMANENT_REDIRECT|
|status|400 BAD_REQUEST|
|status|401 UNAUTHORIZED|
|status|402 PAYMENT_REQUIRED|
|status|403 FORBIDDEN|
|status|404 NOT_FOUND|
|status|405 METHOD_NOT_ALLOWED|
|status|406 NOT_ACCEPTABLE|
|status|407 PROXY_AUTHENTICATION_REQUIRED|
|status|408 REQUEST_TIMEOUT|
|status|409 CONFLICT|
|status|410 GONE|
|status|411 LENGTH_REQUIRED|
|status|412 PRECONDITION_FAILED|
|status|413 PAYLOAD_TOO_LARGE|
|status|413 REQUEST_ENTITY_TOO_LARGE|
|status|414 URI_TOO_LONG|
|status|414 REQUEST_URI_TOO_LONG|
|status|415 UNSUPPORTED_MEDIA_TYPE|
|status|416 REQUESTED_RANGE_NOT_SATISFIABLE|
|status|417 EXPECTATION_FAILED|
|status|418 I_AM_A_TEAPOT|
|status|419 INSUFFICIENT_SPACE_ON_RESOURCE|
|status|420 METHOD_FAILURE|
|status|421 DESTINATION_LOCKED|
|status|422 UNPROCESSABLE_ENTITY|
|status|423 LOCKED|
|status|424 FAILED_DEPENDENCY|
|status|425 TOO_EARLY|
|status|426 UPGRADE_REQUIRED|
|status|428 PRECONDITION_REQUIRED|
|status|429 TOO_MANY_REQUESTS|
|status|431 REQUEST_HEADER_FIELDS_TOO_LARGE|
|status|451 UNAVAILABLE_FOR_LEGAL_REASONS|
|status|500 INTERNAL_SERVER_ERROR|
|status|501 NOT_IMPLEMENTED|
|status|502 BAD_GATEWAY|
|status|503 SERVICE_UNAVAILABLE|
|status|504 GATEWAY_TIMEOUT|
|status|505 HTTP_VERSION_NOT_SUPPORTED|
|status|506 VARIANT_ALSO_NEGOTIATES|
|status|507 INSUFFICIENT_STORAGE|
|status|508 LOOP_DETECTED|
|status|509 BANDWIDTH_LIMIT_EXCEEDED|
|status|510 NOT_EXTENDED|
|status|511 NETWORK_AUTHENTICATION_REQUIRED|

<h2 id="tocS_BibotUserDTO">BibotUserDTO</h2>
<!-- backwards compatibility -->
<a id="schemabibotuserdto"></a>
<a id="schema_BibotUserDTO"></a>
<a id="tocSbibotuserdto"></a>
<a id="tocsbibotuserdto"></a>

```json
{
  "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
  "firstName": "string",
  "lastName": "string",
  "userRole": "USER",
  "profileUrl": "string",
  "email": "string",
  "duty": "string"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|string(uuid)|false|none|none|
|firstName|string|false|none|none|
|lastName|string|false|none|none|
|userRole|string|false|none|none|
|profileUrl|string|false|none|none|
|email|string|false|none|none|
|duty|string|false|none|none|

#### Enumerated Values

|Property|Value|
|---|---|
|userRole|USER|
|userRole|ADMIN|
|userRole|SUPER_ADMIN|

<h2 id="tocS_BaseResBibotUserInfo">BaseResBibotUserInfo</h2>
<!-- backwards compatibility -->
<a id="schemabaseresbibotuserinfo"></a>
<a id="schema_BaseResBibotUserInfo"></a>
<a id="tocSbaseresbibotuserinfo"></a>
<a id="tocsbaseresbibotuserinfo"></a>

```json
{
  "status": "100 CONTINUE",
  "data": {
    "bibotUser": {
      "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
      "firstName": "string",
      "lastName": "string",
      "userRole": "USER",
      "profileUrl": "string",
      "email": "string",
      "duty": "string"
    },
    "department": {
      "id": 0,
      "name": "string"
    },
    "team": {
      "id": 0,
      "name": "string",
      "departmentId": 0
    }
  },
  "message": "string"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|status|string|false|none|none|
|data|[BibotUserInfo](#schemabibotuserinfo)|false|none|none|
|message|string|false|none|none|

#### Enumerated Values

|Property|Value|
|---|---|
|status|100 CONTINUE|
|status|101 SWITCHING_PROTOCOLS|
|status|102 PROCESSING|
|status|103 EARLY_HINTS|
|status|103 CHECKPOINT|
|status|200 OK|
|status|201 CREATED|
|status|202 ACCEPTED|
|status|203 NON_AUTHORITATIVE_INFORMATION|
|status|204 NO_CONTENT|
|status|205 RESET_CONTENT|
|status|206 PARTIAL_CONTENT|
|status|207 MULTI_STATUS|
|status|208 ALREADY_REPORTED|
|status|226 IM_USED|
|status|300 MULTIPLE_CHOICES|
|status|301 MOVED_PERMANENTLY|
|status|302 FOUND|
|status|302 MOVED_TEMPORARILY|
|status|303 SEE_OTHER|
|status|304 NOT_MODIFIED|
|status|305 USE_PROXY|
|status|307 TEMPORARY_REDIRECT|
|status|308 PERMANENT_REDIRECT|
|status|400 BAD_REQUEST|
|status|401 UNAUTHORIZED|
|status|402 PAYMENT_REQUIRED|
|status|403 FORBIDDEN|
|status|404 NOT_FOUND|
|status|405 METHOD_NOT_ALLOWED|
|status|406 NOT_ACCEPTABLE|
|status|407 PROXY_AUTHENTICATION_REQUIRED|
|status|408 REQUEST_TIMEOUT|
|status|409 CONFLICT|
|status|410 GONE|
|status|411 LENGTH_REQUIRED|
|status|412 PRECONDITION_FAILED|
|status|413 PAYLOAD_TOO_LARGE|
|status|413 REQUEST_ENTITY_TOO_LARGE|
|status|414 URI_TOO_LONG|
|status|414 REQUEST_URI_TOO_LONG|
|status|415 UNSUPPORTED_MEDIA_TYPE|
|status|416 REQUESTED_RANGE_NOT_SATISFIABLE|
|status|417 EXPECTATION_FAILED|
|status|418 I_AM_A_TEAPOT|
|status|419 INSUFFICIENT_SPACE_ON_RESOURCE|
|status|420 METHOD_FAILURE|
|status|421 DESTINATION_LOCKED|
|status|422 UNPROCESSABLE_ENTITY|
|status|423 LOCKED|
|status|424 FAILED_DEPENDENCY|
|status|425 TOO_EARLY|
|status|426 UPGRADE_REQUIRED|
|status|428 PRECONDITION_REQUIRED|
|status|429 TOO_MANY_REQUESTS|
|status|431 REQUEST_HEADER_FIELDS_TOO_LARGE|
|status|451 UNAVAILABLE_FOR_LEGAL_REASONS|
|status|500 INTERNAL_SERVER_ERROR|
|status|501 NOT_IMPLEMENTED|
|status|502 BAD_GATEWAY|
|status|503 SERVICE_UNAVAILABLE|
|status|504 GATEWAY_TIMEOUT|
|status|505 HTTP_VERSION_NOT_SUPPORTED|
|status|506 VARIANT_ALSO_NEGOTIATES|
|status|507 INSUFFICIENT_STORAGE|
|status|508 LOOP_DETECTED|
|status|509 BANDWIDTH_LIMIT_EXCEEDED|
|status|510 NOT_EXTENDED|
|status|511 NETWORK_AUTHENTICATION_REQUIRED|

<h2 id="tocS_BibotUserInfo">BibotUserInfo</h2>
<!-- backwards compatibility -->
<a id="schemabibotuserinfo"></a>
<a id="schema_BibotUserInfo"></a>
<a id="tocSbibotuserinfo"></a>
<a id="tocsbibotuserinfo"></a>

```json
{
  "bibotUser": {
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "firstName": "string",
    "lastName": "string",
    "userRole": "USER",
    "profileUrl": "string",
    "email": "string",
    "duty": "string"
  },
  "department": {
    "id": 0,
    "name": "string"
  },
  "team": {
    "id": 0,
    "name": "string",
    "departmentId": 0
  }
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|bibotUser|[BibotUserDTO](#schemabibotuserdto)|false|none|none|
|department|[DepartmentDTO](#schemadepartmentdto)|false|none|none|
|team|[TeamDTO](#schemateamdto)|false|none|none|

<h2 id="tocS_BaseResNoticeDTO">BaseResNoticeDTO</h2>
<!-- backwards compatibility -->
<a id="schemabaseresnoticedto"></a>
<a id="schema_BaseResNoticeDTO"></a>
<a id="tocSbaseresnoticedto"></a>
<a id="tocsbaseresnoticedto"></a>

```json
{
  "status": "100 CONTINUE",
  "data": {
    "id": 0,
    "title": "string",
    "content": "string",
    "type": "COMMON",
    "createdBy": "25a02396-1048-48f9-bf93-102d2fb7895e",
    "modifiedBy": "07ff0787-1af5-4fc4-9832-7aaeaa962a5e",
    "regTime": "string",
    "updateTime": "string",
    "deleted": true
  },
  "message": "string"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|status|string|false|none|none|
|data|[NoticeDTO](#schemanoticedto)|false|none|none|
|message|string|false|none|none|

#### Enumerated Values

|Property|Value|
|---|---|
|status|100 CONTINUE|
|status|101 SWITCHING_PROTOCOLS|
|status|102 PROCESSING|
|status|103 EARLY_HINTS|
|status|103 CHECKPOINT|
|status|200 OK|
|status|201 CREATED|
|status|202 ACCEPTED|
|status|203 NON_AUTHORITATIVE_INFORMATION|
|status|204 NO_CONTENT|
|status|205 RESET_CONTENT|
|status|206 PARTIAL_CONTENT|
|status|207 MULTI_STATUS|
|status|208 ALREADY_REPORTED|
|status|226 IM_USED|
|status|300 MULTIPLE_CHOICES|
|status|301 MOVED_PERMANENTLY|
|status|302 FOUND|
|status|302 MOVED_TEMPORARILY|
|status|303 SEE_OTHER|
|status|304 NOT_MODIFIED|
|status|305 USE_PROXY|
|status|307 TEMPORARY_REDIRECT|
|status|308 PERMANENT_REDIRECT|
|status|400 BAD_REQUEST|
|status|401 UNAUTHORIZED|
|status|402 PAYMENT_REQUIRED|
|status|403 FORBIDDEN|
|status|404 NOT_FOUND|
|status|405 METHOD_NOT_ALLOWED|
|status|406 NOT_ACCEPTABLE|
|status|407 PROXY_AUTHENTICATION_REQUIRED|
|status|408 REQUEST_TIMEOUT|
|status|409 CONFLICT|
|status|410 GONE|
|status|411 LENGTH_REQUIRED|
|status|412 PRECONDITION_FAILED|
|status|413 PAYLOAD_TOO_LARGE|
|status|413 REQUEST_ENTITY_TOO_LARGE|
|status|414 URI_TOO_LONG|
|status|414 REQUEST_URI_TOO_LONG|
|status|415 UNSUPPORTED_MEDIA_TYPE|
|status|416 REQUESTED_RANGE_NOT_SATISFIABLE|
|status|417 EXPECTATION_FAILED|
|status|418 I_AM_A_TEAPOT|
|status|419 INSUFFICIENT_SPACE_ON_RESOURCE|
|status|420 METHOD_FAILURE|
|status|421 DESTINATION_LOCKED|
|status|422 UNPROCESSABLE_ENTITY|
|status|423 LOCKED|
|status|424 FAILED_DEPENDENCY|
|status|425 TOO_EARLY|
|status|426 UPGRADE_REQUIRED|
|status|428 PRECONDITION_REQUIRED|
|status|429 TOO_MANY_REQUESTS|
|status|431 REQUEST_HEADER_FIELDS_TOO_LARGE|
|status|451 UNAVAILABLE_FOR_LEGAL_REASONS|
|status|500 INTERNAL_SERVER_ERROR|
|status|501 NOT_IMPLEMENTED|
|status|502 BAD_GATEWAY|
|status|503 SERVICE_UNAVAILABLE|
|status|504 GATEWAY_TIMEOUT|
|status|505 HTTP_VERSION_NOT_SUPPORTED|
|status|506 VARIANT_ALSO_NEGOTIATES|
|status|507 INSUFFICIENT_STORAGE|
|status|508 LOOP_DETECTED|
|status|509 BANDWIDTH_LIMIT_EXCEEDED|
|status|510 NOT_EXTENDED|
|status|511 NETWORK_AUTHENTICATION_REQUIRED|

<h2 id="tocS_NoticeDTO">NoticeDTO</h2>
<!-- backwards compatibility -->
<a id="schemanoticedto"></a>
<a id="schema_NoticeDTO"></a>
<a id="tocSnoticedto"></a>
<a id="tocsnoticedto"></a>

```json
{
  "id": 0,
  "title": "string",
  "content": "string",
  "type": "COMMON",
  "createdBy": "25a02396-1048-48f9-bf93-102d2fb7895e",
  "modifiedBy": "07ff0787-1af5-4fc4-9832-7aaeaa962a5e",
  "regTime": "string",
  "updateTime": "string",
  "deleted": true
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|integer(int64)|false|none|none|
|title|string|false|none|none|
|content|string|false|none|none|
|type|string|false|none|none|
|createdBy|string(uuid)|false|none|none|
|modifiedBy|string(uuid)|false|none|none|
|regTime|string|false|none|none|
|updateTime|string|false|none|none|
|deleted|boolean|false|none|none|

#### Enumerated Values

|Property|Value|
|---|---|
|type|COMMON|
|type|INSPECTION|
|type|SYSTEM|

<h2 id="tocS_Pageable">Pageable</h2>
<!-- backwards compatibility -->
<a id="schemapageable"></a>
<a id="schema_Pageable"></a>
<a id="tocSpageable"></a>
<a id="tocspageable"></a>

```json
{
  "page": 0,
  "size": 1,
  "sort": [
    "string"
  ]
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|page|integer(int32)|false|none|none|
|size|integer(int32)|false|none|none|
|sort|[string]|false|none|none|

<h2 id="tocS_BaseResSearchNoticeRes">BaseResSearchNoticeRes</h2>
<!-- backwards compatibility -->
<a id="schemabaseressearchnoticeres"></a>
<a id="schema_BaseResSearchNoticeRes"></a>
<a id="tocSbaseressearchnoticeres"></a>
<a id="tocsbaseressearchnoticeres"></a>

```json
{
  "status": "100 CONTINUE",
  "data": {
    "content": [
      {
        "id": 0,
        "title": "string",
        "content": "string",
        "type": "COMMON",
        "createdBy": "25a02396-1048-48f9-bf93-102d2fb7895e",
        "modifiedBy": "07ff0787-1af5-4fc4-9832-7aaeaa962a5e",
        "regTime": "string",
        "updateTime": "string",
        "deleted": true
      }
    ],
    "pageNo": 0,
    "totalPage": 0,
    "totalElement": 0,
    "last": true
  },
  "message": "string"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|status|string|false|none|none|
|data|[SearchNoticeRes](#schemasearchnoticeres)|false|none|none|
|message|string|false|none|none|

#### Enumerated Values

|Property|Value|
|---|---|
|status|100 CONTINUE|
|status|101 SWITCHING_PROTOCOLS|
|status|102 PROCESSING|
|status|103 EARLY_HINTS|
|status|103 CHECKPOINT|
|status|200 OK|
|status|201 CREATED|
|status|202 ACCEPTED|
|status|203 NON_AUTHORITATIVE_INFORMATION|
|status|204 NO_CONTENT|
|status|205 RESET_CONTENT|
|status|206 PARTIAL_CONTENT|
|status|207 MULTI_STATUS|
|status|208 ALREADY_REPORTED|
|status|226 IM_USED|
|status|300 MULTIPLE_CHOICES|
|status|301 MOVED_PERMANENTLY|
|status|302 FOUND|
|status|302 MOVED_TEMPORARILY|
|status|303 SEE_OTHER|
|status|304 NOT_MODIFIED|
|status|305 USE_PROXY|
|status|307 TEMPORARY_REDIRECT|
|status|308 PERMANENT_REDIRECT|
|status|400 BAD_REQUEST|
|status|401 UNAUTHORIZED|
|status|402 PAYMENT_REQUIRED|
|status|403 FORBIDDEN|
|status|404 NOT_FOUND|
|status|405 METHOD_NOT_ALLOWED|
|status|406 NOT_ACCEPTABLE|
|status|407 PROXY_AUTHENTICATION_REQUIRED|
|status|408 REQUEST_TIMEOUT|
|status|409 CONFLICT|
|status|410 GONE|
|status|411 LENGTH_REQUIRED|
|status|412 PRECONDITION_FAILED|
|status|413 PAYLOAD_TOO_LARGE|
|status|413 REQUEST_ENTITY_TOO_LARGE|
|status|414 URI_TOO_LONG|
|status|414 REQUEST_URI_TOO_LONG|
|status|415 UNSUPPORTED_MEDIA_TYPE|
|status|416 REQUESTED_RANGE_NOT_SATISFIABLE|
|status|417 EXPECTATION_FAILED|
|status|418 I_AM_A_TEAPOT|
|status|419 INSUFFICIENT_SPACE_ON_RESOURCE|
|status|420 METHOD_FAILURE|
|status|421 DESTINATION_LOCKED|
|status|422 UNPROCESSABLE_ENTITY|
|status|423 LOCKED|
|status|424 FAILED_DEPENDENCY|
|status|425 TOO_EARLY|
|status|426 UPGRADE_REQUIRED|
|status|428 PRECONDITION_REQUIRED|
|status|429 TOO_MANY_REQUESTS|
|status|431 REQUEST_HEADER_FIELDS_TOO_LARGE|
|status|451 UNAVAILABLE_FOR_LEGAL_REASONS|
|status|500 INTERNAL_SERVER_ERROR|
|status|501 NOT_IMPLEMENTED|
|status|502 BAD_GATEWAY|
|status|503 SERVICE_UNAVAILABLE|
|status|504 GATEWAY_TIMEOUT|
|status|505 HTTP_VERSION_NOT_SUPPORTED|
|status|506 VARIANT_ALSO_NEGOTIATES|
|status|507 INSUFFICIENT_STORAGE|
|status|508 LOOP_DETECTED|
|status|509 BANDWIDTH_LIMIT_EXCEEDED|
|status|510 NOT_EXTENDED|
|status|511 NETWORK_AUTHENTICATION_REQUIRED|

<h2 id="tocS_SearchNoticeRes">SearchNoticeRes</h2>
<!-- backwards compatibility -->
<a id="schemasearchnoticeres"></a>
<a id="schema_SearchNoticeRes"></a>
<a id="tocSsearchnoticeres"></a>
<a id="tocssearchnoticeres"></a>

```json
{
  "content": [
    {
      "id": 0,
      "title": "string",
      "content": "string",
      "type": "COMMON",
      "createdBy": "25a02396-1048-48f9-bf93-102d2fb7895e",
      "modifiedBy": "07ff0787-1af5-4fc4-9832-7aaeaa962a5e",
      "regTime": "string",
      "updateTime": "string",
      "deleted": true
    }
  ],
  "pageNo": 0,
  "totalPage": 0,
  "totalElement": 0,
  "last": true
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|content|[[NoticeDTO](#schemanoticedto)]|false|none|none|
|pageNo|integer(int32)|false|none|none|
|totalPage|integer(int32)|false|none|none|
|totalElement|integer(int64)|false|none|none|
|last|boolean|false|none|none|

<h2 id="tocS_BaseResListNoticeDTO">BaseResListNoticeDTO</h2>
<!-- backwards compatibility -->
<a id="schemabasereslistnoticedto"></a>
<a id="schema_BaseResListNoticeDTO"></a>
<a id="tocSbasereslistnoticedto"></a>
<a id="tocsbasereslistnoticedto"></a>

```json
{
  "status": "100 CONTINUE",
  "data": [
    {
      "id": 0,
      "title": "string",
      "content": "string",
      "type": "COMMON",
      "createdBy": "25a02396-1048-48f9-bf93-102d2fb7895e",
      "modifiedBy": "07ff0787-1af5-4fc4-9832-7aaeaa962a5e",
      "regTime": "string",
      "updateTime": "string",
      "deleted": true
    }
  ],
  "message": "string"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|status|string|false|none|none|
|data|[[NoticeDTO](#schemanoticedto)]|false|none|none|
|message|string|false|none|none|

#### Enumerated Values

|Property|Value|
|---|---|
|status|100 CONTINUE|
|status|101 SWITCHING_PROTOCOLS|
|status|102 PROCESSING|
|status|103 EARLY_HINTS|
|status|103 CHECKPOINT|
|status|200 OK|
|status|201 CREATED|
|status|202 ACCEPTED|
|status|203 NON_AUTHORITATIVE_INFORMATION|
|status|204 NO_CONTENT|
|status|205 RESET_CONTENT|
|status|206 PARTIAL_CONTENT|
|status|207 MULTI_STATUS|
|status|208 ALREADY_REPORTED|
|status|226 IM_USED|
|status|300 MULTIPLE_CHOICES|
|status|301 MOVED_PERMANENTLY|
|status|302 FOUND|
|status|302 MOVED_TEMPORARILY|
|status|303 SEE_OTHER|
|status|304 NOT_MODIFIED|
|status|305 USE_PROXY|
|status|307 TEMPORARY_REDIRECT|
|status|308 PERMANENT_REDIRECT|
|status|400 BAD_REQUEST|
|status|401 UNAUTHORIZED|
|status|402 PAYMENT_REQUIRED|
|status|403 FORBIDDEN|
|status|404 NOT_FOUND|
|status|405 METHOD_NOT_ALLOWED|
|status|406 NOT_ACCEPTABLE|
|status|407 PROXY_AUTHENTICATION_REQUIRED|
|status|408 REQUEST_TIMEOUT|
|status|409 CONFLICT|
|status|410 GONE|
|status|411 LENGTH_REQUIRED|
|status|412 PRECONDITION_FAILED|
|status|413 PAYLOAD_TOO_LARGE|
|status|413 REQUEST_ENTITY_TOO_LARGE|
|status|414 URI_TOO_LONG|
|status|414 REQUEST_URI_TOO_LONG|
|status|415 UNSUPPORTED_MEDIA_TYPE|
|status|416 REQUESTED_RANGE_NOT_SATISFIABLE|
|status|417 EXPECTATION_FAILED|
|status|418 I_AM_A_TEAPOT|
|status|419 INSUFFICIENT_SPACE_ON_RESOURCE|
|status|420 METHOD_FAILURE|
|status|421 DESTINATION_LOCKED|
|status|422 UNPROCESSABLE_ENTITY|
|status|423 LOCKED|
|status|424 FAILED_DEPENDENCY|
|status|425 TOO_EARLY|
|status|426 UPGRADE_REQUIRED|
|status|428 PRECONDITION_REQUIRED|
|status|429 TOO_MANY_REQUESTS|
|status|431 REQUEST_HEADER_FIELDS_TOO_LARGE|
|status|451 UNAVAILABLE_FOR_LEGAL_REASONS|
|status|500 INTERNAL_SERVER_ERROR|
|status|501 NOT_IMPLEMENTED|
|status|502 BAD_GATEWAY|
|status|503 SERVICE_UNAVAILABLE|
|status|504 GATEWAY_TIMEOUT|
|status|505 HTTP_VERSION_NOT_SUPPORTED|
|status|506 VARIANT_ALSO_NEGOTIATES|
|status|507 INSUFFICIENT_STORAGE|
|status|508 LOOP_DETECTED|
|status|509 BANDWIDTH_LIMIT_EXCEEDED|
|status|510 NOT_EXTENDED|
|status|511 NETWORK_AUTHENTICATION_REQUIRED|

<h2 id="tocS_BaseResSearchUserRes">BaseResSearchUserRes</h2>
<!-- backwards compatibility -->
<a id="schemabaseressearchuserres"></a>
<a id="schema_BaseResSearchUserRes"></a>
<a id="tocSbaseressearchuserres"></a>
<a id="tocsbaseressearchuserres"></a>

```json
{
  "status": "100 CONTINUE",
  "data": {
    "content": [
      {
        "bibotUser": {
          "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
          "firstName": "string",
          "lastName": "string",
          "userRole": "USER",
          "profileUrl": "string",
          "email": "string",
          "duty": "string"
        },
        "department": {
          "id": 0,
          "name": "string"
        },
        "team": {
          "id": 0,
          "name": "string",
          "departmentId": 0
        }
      }
    ],
    "pageNo": 0,
    "totalPages": 0,
    "totalElements": 0,
    "last": true
  },
  "message": "string"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|status|string|false|none|none|
|data|[SearchUserRes](#schemasearchuserres)|false|none|none|
|message|string|false|none|none|

#### Enumerated Values

|Property|Value|
|---|---|
|status|100 CONTINUE|
|status|101 SWITCHING_PROTOCOLS|
|status|102 PROCESSING|
|status|103 EARLY_HINTS|
|status|103 CHECKPOINT|
|status|200 OK|
|status|201 CREATED|
|status|202 ACCEPTED|
|status|203 NON_AUTHORITATIVE_INFORMATION|
|status|204 NO_CONTENT|
|status|205 RESET_CONTENT|
|status|206 PARTIAL_CONTENT|
|status|207 MULTI_STATUS|
|status|208 ALREADY_REPORTED|
|status|226 IM_USED|
|status|300 MULTIPLE_CHOICES|
|status|301 MOVED_PERMANENTLY|
|status|302 FOUND|
|status|302 MOVED_TEMPORARILY|
|status|303 SEE_OTHER|
|status|304 NOT_MODIFIED|
|status|305 USE_PROXY|
|status|307 TEMPORARY_REDIRECT|
|status|308 PERMANENT_REDIRECT|
|status|400 BAD_REQUEST|
|status|401 UNAUTHORIZED|
|status|402 PAYMENT_REQUIRED|
|status|403 FORBIDDEN|
|status|404 NOT_FOUND|
|status|405 METHOD_NOT_ALLOWED|
|status|406 NOT_ACCEPTABLE|
|status|407 PROXY_AUTHENTICATION_REQUIRED|
|status|408 REQUEST_TIMEOUT|
|status|409 CONFLICT|
|status|410 GONE|
|status|411 LENGTH_REQUIRED|
|status|412 PRECONDITION_FAILED|
|status|413 PAYLOAD_TOO_LARGE|
|status|413 REQUEST_ENTITY_TOO_LARGE|
|status|414 URI_TOO_LONG|
|status|414 REQUEST_URI_TOO_LONG|
|status|415 UNSUPPORTED_MEDIA_TYPE|
|status|416 REQUESTED_RANGE_NOT_SATISFIABLE|
|status|417 EXPECTATION_FAILED|
|status|418 I_AM_A_TEAPOT|
|status|419 INSUFFICIENT_SPACE_ON_RESOURCE|
|status|420 METHOD_FAILURE|
|status|421 DESTINATION_LOCKED|
|status|422 UNPROCESSABLE_ENTITY|
|status|423 LOCKED|
|status|424 FAILED_DEPENDENCY|
|status|425 TOO_EARLY|
|status|426 UPGRADE_REQUIRED|
|status|428 PRECONDITION_REQUIRED|
|status|429 TOO_MANY_REQUESTS|
|status|431 REQUEST_HEADER_FIELDS_TOO_LARGE|
|status|451 UNAVAILABLE_FOR_LEGAL_REASONS|
|status|500 INTERNAL_SERVER_ERROR|
|status|501 NOT_IMPLEMENTED|
|status|502 BAD_GATEWAY|
|status|503 SERVICE_UNAVAILABLE|
|status|504 GATEWAY_TIMEOUT|
|status|505 HTTP_VERSION_NOT_SUPPORTED|
|status|506 VARIANT_ALSO_NEGOTIATES|
|status|507 INSUFFICIENT_STORAGE|
|status|508 LOOP_DETECTED|
|status|509 BANDWIDTH_LIMIT_EXCEEDED|
|status|510 NOT_EXTENDED|
|status|511 NETWORK_AUTHENTICATION_REQUIRED|

<h2 id="tocS_SearchUserRes">SearchUserRes</h2>
<!-- backwards compatibility -->
<a id="schemasearchuserres"></a>
<a id="schema_SearchUserRes"></a>
<a id="tocSsearchuserres"></a>
<a id="tocssearchuserres"></a>

```json
{
  "content": [
    {
      "bibotUser": {
        "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
        "firstName": "string",
        "lastName": "string",
        "userRole": "USER",
        "profileUrl": "string",
        "email": "string",
        "duty": "string"
      },
      "department": {
        "id": 0,
        "name": "string"
      },
      "team": {
        "id": 0,
        "name": "string",
        "departmentId": 0
      }
    }
  ],
  "pageNo": 0,
  "totalPages": 0,
  "totalElements": 0,
  "last": true
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|content|[[BibotUserInfo](#schemabibotuserinfo)]|false|none|none|
|pageNo|integer(int32)|false|none|none|
|totalPages|integer(int32)|false|none|none|
|totalElements|integer(int64)|false|none|none|
|last|boolean|false|none|none|

<h2 id="tocS_BaseResListGetAdminInfo">BaseResListGetAdminInfo</h2>
<!-- backwards compatibility -->
<a id="schemabasereslistgetadmininfo"></a>
<a id="schema_BaseResListGetAdminInfo"></a>
<a id="tocSbasereslistgetadmininfo"></a>
<a id="tocsbasereslistgetadmininfo"></a>

```json
{
  "status": "100 CONTINUE",
  "data": [
    {
      "userId": "2c4a230c-5085-4924-a3e1-25fb4fc5965b",
      "firstName": "string",
      "lastName": "string",
      "userRole": "USER"
    }
  ],
  "message": "string"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|status|string|false|none|none|
|data|[[GetAdminInfo](#schemagetadmininfo)]|false|none|none|
|message|string|false|none|none|

#### Enumerated Values

|Property|Value|
|---|---|
|status|100 CONTINUE|
|status|101 SWITCHING_PROTOCOLS|
|status|102 PROCESSING|
|status|103 EARLY_HINTS|
|status|103 CHECKPOINT|
|status|200 OK|
|status|201 CREATED|
|status|202 ACCEPTED|
|status|203 NON_AUTHORITATIVE_INFORMATION|
|status|204 NO_CONTENT|
|status|205 RESET_CONTENT|
|status|206 PARTIAL_CONTENT|
|status|207 MULTI_STATUS|
|status|208 ALREADY_REPORTED|
|status|226 IM_USED|
|status|300 MULTIPLE_CHOICES|
|status|301 MOVED_PERMANENTLY|
|status|302 FOUND|
|status|302 MOVED_TEMPORARILY|
|status|303 SEE_OTHER|
|status|304 NOT_MODIFIED|
|status|305 USE_PROXY|
|status|307 TEMPORARY_REDIRECT|
|status|308 PERMANENT_REDIRECT|
|status|400 BAD_REQUEST|
|status|401 UNAUTHORIZED|
|status|402 PAYMENT_REQUIRED|
|status|403 FORBIDDEN|
|status|404 NOT_FOUND|
|status|405 METHOD_NOT_ALLOWED|
|status|406 NOT_ACCEPTABLE|
|status|407 PROXY_AUTHENTICATION_REQUIRED|
|status|408 REQUEST_TIMEOUT|
|status|409 CONFLICT|
|status|410 GONE|
|status|411 LENGTH_REQUIRED|
|status|412 PRECONDITION_FAILED|
|status|413 PAYLOAD_TOO_LARGE|
|status|413 REQUEST_ENTITY_TOO_LARGE|
|status|414 URI_TOO_LONG|
|status|414 REQUEST_URI_TOO_LONG|
|status|415 UNSUPPORTED_MEDIA_TYPE|
|status|416 REQUESTED_RANGE_NOT_SATISFIABLE|
|status|417 EXPECTATION_FAILED|
|status|418 I_AM_A_TEAPOT|
|status|419 INSUFFICIENT_SPACE_ON_RESOURCE|
|status|420 METHOD_FAILURE|
|status|421 DESTINATION_LOCKED|
|status|422 UNPROCESSABLE_ENTITY|
|status|423 LOCKED|
|status|424 FAILED_DEPENDENCY|
|status|425 TOO_EARLY|
|status|426 UPGRADE_REQUIRED|
|status|428 PRECONDITION_REQUIRED|
|status|429 TOO_MANY_REQUESTS|
|status|431 REQUEST_HEADER_FIELDS_TOO_LARGE|
|status|451 UNAVAILABLE_FOR_LEGAL_REASONS|
|status|500 INTERNAL_SERVER_ERROR|
|status|501 NOT_IMPLEMENTED|
|status|502 BAD_GATEWAY|
|status|503 SERVICE_UNAVAILABLE|
|status|504 GATEWAY_TIMEOUT|
|status|505 HTTP_VERSION_NOT_SUPPORTED|
|status|506 VARIANT_ALSO_NEGOTIATES|
|status|507 INSUFFICIENT_STORAGE|
|status|508 LOOP_DETECTED|
|status|509 BANDWIDTH_LIMIT_EXCEEDED|
|status|510 NOT_EXTENDED|
|status|511 NETWORK_AUTHENTICATION_REQUIRED|

<h2 id="tocS_GetAdminInfo">GetAdminInfo</h2>
<!-- backwards compatibility -->
<a id="schemagetadmininfo"></a>
<a id="schema_GetAdminInfo"></a>
<a id="tocSgetadmininfo"></a>
<a id="tocsgetadmininfo"></a>

```json
{
  "userId": "2c4a230c-5085-4924-a3e1-25fb4fc5965b",
  "firstName": "string",
  "lastName": "string",
  "userRole": "USER"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|userId|string(uuid)|false|none|none|
|firstName|string|false|none|none|
|lastName|string|false|none|none|
|userRole|string|false|none|none|

#### Enumerated Values

|Property|Value|
|---|---|
|userRole|USER|
|userRole|ADMIN|
|userRole|SUPER_ADMIN|

<h2 id="tocS_BaseResTeamDTO">BaseResTeamDTO</h2>
<!-- backwards compatibility -->
<a id="schemabaseresteamdto"></a>
<a id="schema_BaseResTeamDTO"></a>
<a id="tocSbaseresteamdto"></a>
<a id="tocsbaseresteamdto"></a>

```json
{
  "status": "100 CONTINUE",
  "data": {
    "id": 0,
    "name": "string",
    "departmentId": 0
  },
  "message": "string"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|status|string|false|none|none|
|data|[TeamDTO](#schemateamdto)|false|none|none|
|message|string|false|none|none|

#### Enumerated Values

|Property|Value|
|---|---|
|status|100 CONTINUE|
|status|101 SWITCHING_PROTOCOLS|
|status|102 PROCESSING|
|status|103 EARLY_HINTS|
|status|103 CHECKPOINT|
|status|200 OK|
|status|201 CREATED|
|status|202 ACCEPTED|
|status|203 NON_AUTHORITATIVE_INFORMATION|
|status|204 NO_CONTENT|
|status|205 RESET_CONTENT|
|status|206 PARTIAL_CONTENT|
|status|207 MULTI_STATUS|
|status|208 ALREADY_REPORTED|
|status|226 IM_USED|
|status|300 MULTIPLE_CHOICES|
|status|301 MOVED_PERMANENTLY|
|status|302 FOUND|
|status|302 MOVED_TEMPORARILY|
|status|303 SEE_OTHER|
|status|304 NOT_MODIFIED|
|status|305 USE_PROXY|
|status|307 TEMPORARY_REDIRECT|
|status|308 PERMANENT_REDIRECT|
|status|400 BAD_REQUEST|
|status|401 UNAUTHORIZED|
|status|402 PAYMENT_REQUIRED|
|status|403 FORBIDDEN|
|status|404 NOT_FOUND|
|status|405 METHOD_NOT_ALLOWED|
|status|406 NOT_ACCEPTABLE|
|status|407 PROXY_AUTHENTICATION_REQUIRED|
|status|408 REQUEST_TIMEOUT|
|status|409 CONFLICT|
|status|410 GONE|
|status|411 LENGTH_REQUIRED|
|status|412 PRECONDITION_FAILED|
|status|413 PAYLOAD_TOO_LARGE|
|status|413 REQUEST_ENTITY_TOO_LARGE|
|status|414 URI_TOO_LONG|
|status|414 REQUEST_URI_TOO_LONG|
|status|415 UNSUPPORTED_MEDIA_TYPE|
|status|416 REQUESTED_RANGE_NOT_SATISFIABLE|
|status|417 EXPECTATION_FAILED|
|status|418 I_AM_A_TEAPOT|
|status|419 INSUFFICIENT_SPACE_ON_RESOURCE|
|status|420 METHOD_FAILURE|
|status|421 DESTINATION_LOCKED|
|status|422 UNPROCESSABLE_ENTITY|
|status|423 LOCKED|
|status|424 FAILED_DEPENDENCY|
|status|425 TOO_EARLY|
|status|426 UPGRADE_REQUIRED|
|status|428 PRECONDITION_REQUIRED|
|status|429 TOO_MANY_REQUESTS|
|status|431 REQUEST_HEADER_FIELDS_TOO_LARGE|
|status|451 UNAVAILABLE_FOR_LEGAL_REASONS|
|status|500 INTERNAL_SERVER_ERROR|
|status|501 NOT_IMPLEMENTED|
|status|502 BAD_GATEWAY|
|status|503 SERVICE_UNAVAILABLE|
|status|504 GATEWAY_TIMEOUT|
|status|505 HTTP_VERSION_NOT_SUPPORTED|
|status|506 VARIANT_ALSO_NEGOTIATES|
|status|507 INSUFFICIENT_STORAGE|
|status|508 LOOP_DETECTED|
|status|509 BANDWIDTH_LIMIT_EXCEEDED|
|status|510 NOT_EXTENDED|
|status|511 NETWORK_AUTHENTICATION_REQUIRED|

<h2 id="tocS_BaseResListTeamDTO">BaseResListTeamDTO</h2>
<!-- backwards compatibility -->
<a id="schemabasereslistteamdto"></a>
<a id="schema_BaseResListTeamDTO"></a>
<a id="tocSbasereslistteamdto"></a>
<a id="tocsbasereslistteamdto"></a>

```json
{
  "status": "100 CONTINUE",
  "data": [
    {
      "id": 0,
      "name": "string",
      "departmentId": 0
    }
  ],
  "message": "string"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|status|string|false|none|none|
|data|[[TeamDTO](#schemateamdto)]|false|none|none|
|message|string|false|none|none|

#### Enumerated Values

|Property|Value|
|---|---|
|status|100 CONTINUE|
|status|101 SWITCHING_PROTOCOLS|
|status|102 PROCESSING|
|status|103 EARLY_HINTS|
|status|103 CHECKPOINT|
|status|200 OK|
|status|201 CREATED|
|status|202 ACCEPTED|
|status|203 NON_AUTHORITATIVE_INFORMATION|
|status|204 NO_CONTENT|
|status|205 RESET_CONTENT|
|status|206 PARTIAL_CONTENT|
|status|207 MULTI_STATUS|
|status|208 ALREADY_REPORTED|
|status|226 IM_USED|
|status|300 MULTIPLE_CHOICES|
|status|301 MOVED_PERMANENTLY|
|status|302 FOUND|
|status|302 MOVED_TEMPORARILY|
|status|303 SEE_OTHER|
|status|304 NOT_MODIFIED|
|status|305 USE_PROXY|
|status|307 TEMPORARY_REDIRECT|
|status|308 PERMANENT_REDIRECT|
|status|400 BAD_REQUEST|
|status|401 UNAUTHORIZED|
|status|402 PAYMENT_REQUIRED|
|status|403 FORBIDDEN|
|status|404 NOT_FOUND|
|status|405 METHOD_NOT_ALLOWED|
|status|406 NOT_ACCEPTABLE|
|status|407 PROXY_AUTHENTICATION_REQUIRED|
|status|408 REQUEST_TIMEOUT|
|status|409 CONFLICT|
|status|410 GONE|
|status|411 LENGTH_REQUIRED|
|status|412 PRECONDITION_FAILED|
|status|413 PAYLOAD_TOO_LARGE|
|status|413 REQUEST_ENTITY_TOO_LARGE|
|status|414 URI_TOO_LONG|
|status|414 REQUEST_URI_TOO_LONG|
|status|415 UNSUPPORTED_MEDIA_TYPE|
|status|416 REQUESTED_RANGE_NOT_SATISFIABLE|
|status|417 EXPECTATION_FAILED|
|status|418 I_AM_A_TEAPOT|
|status|419 INSUFFICIENT_SPACE_ON_RESOURCE|
|status|420 METHOD_FAILURE|
|status|421 DESTINATION_LOCKED|
|status|422 UNPROCESSABLE_ENTITY|
|status|423 LOCKED|
|status|424 FAILED_DEPENDENCY|
|status|425 TOO_EARLY|
|status|426 UPGRADE_REQUIRED|
|status|428 PRECONDITION_REQUIRED|
|status|429 TOO_MANY_REQUESTS|
|status|431 REQUEST_HEADER_FIELDS_TOO_LARGE|
|status|451 UNAVAILABLE_FOR_LEGAL_REASONS|
|status|500 INTERNAL_SERVER_ERROR|
|status|501 NOT_IMPLEMENTED|
|status|502 BAD_GATEWAY|
|status|503 SERVICE_UNAVAILABLE|
|status|504 GATEWAY_TIMEOUT|
|status|505 HTTP_VERSION_NOT_SUPPORTED|
|status|506 VARIANT_ALSO_NEGOTIATES|
|status|507 INSUFFICIENT_STORAGE|
|status|508 LOOP_DETECTED|
|status|509 BANDWIDTH_LIMIT_EXCEEDED|
|status|510 NOT_EXTENDED|
|status|511 NETWORK_AUTHENTICATION_REQUIRED|

<h2 id="tocS_BaseResDepartmentDTO">BaseResDepartmentDTO</h2>
<!-- backwards compatibility -->
<a id="schemabaseresdepartmentdto"></a>
<a id="schema_BaseResDepartmentDTO"></a>
<a id="tocSbaseresdepartmentdto"></a>
<a id="tocsbaseresdepartmentdto"></a>

```json
{
  "status": "100 CONTINUE",
  "data": {
    "id": 0,
    "name": "string"
  },
  "message": "string"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|status|string|false|none|none|
|data|[DepartmentDTO](#schemadepartmentdto)|false|none|none|
|message|string|false|none|none|

#### Enumerated Values

|Property|Value|
|---|---|
|status|100 CONTINUE|
|status|101 SWITCHING_PROTOCOLS|
|status|102 PROCESSING|
|status|103 EARLY_HINTS|
|status|103 CHECKPOINT|
|status|200 OK|
|status|201 CREATED|
|status|202 ACCEPTED|
|status|203 NON_AUTHORITATIVE_INFORMATION|
|status|204 NO_CONTENT|
|status|205 RESET_CONTENT|
|status|206 PARTIAL_CONTENT|
|status|207 MULTI_STATUS|
|status|208 ALREADY_REPORTED|
|status|226 IM_USED|
|status|300 MULTIPLE_CHOICES|
|status|301 MOVED_PERMANENTLY|
|status|302 FOUND|
|status|302 MOVED_TEMPORARILY|
|status|303 SEE_OTHER|
|status|304 NOT_MODIFIED|
|status|305 USE_PROXY|
|status|307 TEMPORARY_REDIRECT|
|status|308 PERMANENT_REDIRECT|
|status|400 BAD_REQUEST|
|status|401 UNAUTHORIZED|
|status|402 PAYMENT_REQUIRED|
|status|403 FORBIDDEN|
|status|404 NOT_FOUND|
|status|405 METHOD_NOT_ALLOWED|
|status|406 NOT_ACCEPTABLE|
|status|407 PROXY_AUTHENTICATION_REQUIRED|
|status|408 REQUEST_TIMEOUT|
|status|409 CONFLICT|
|status|410 GONE|
|status|411 LENGTH_REQUIRED|
|status|412 PRECONDITION_FAILED|
|status|413 PAYLOAD_TOO_LARGE|
|status|413 REQUEST_ENTITY_TOO_LARGE|
|status|414 URI_TOO_LONG|
|status|414 REQUEST_URI_TOO_LONG|
|status|415 UNSUPPORTED_MEDIA_TYPE|
|status|416 REQUESTED_RANGE_NOT_SATISFIABLE|
|status|417 EXPECTATION_FAILED|
|status|418 I_AM_A_TEAPOT|
|status|419 INSUFFICIENT_SPACE_ON_RESOURCE|
|status|420 METHOD_FAILURE|
|status|421 DESTINATION_LOCKED|
|status|422 UNPROCESSABLE_ENTITY|
|status|423 LOCKED|
|status|424 FAILED_DEPENDENCY|
|status|425 TOO_EARLY|
|status|426 UPGRADE_REQUIRED|
|status|428 PRECONDITION_REQUIRED|
|status|429 TOO_MANY_REQUESTS|
|status|431 REQUEST_HEADER_FIELDS_TOO_LARGE|
|status|451 UNAVAILABLE_FOR_LEGAL_REASONS|
|status|500 INTERNAL_SERVER_ERROR|
|status|501 NOT_IMPLEMENTED|
|status|502 BAD_GATEWAY|
|status|503 SERVICE_UNAVAILABLE|
|status|504 GATEWAY_TIMEOUT|
|status|505 HTTP_VERSION_NOT_SUPPORTED|
|status|506 VARIANT_ALSO_NEGOTIATES|
|status|507 INSUFFICIENT_STORAGE|
|status|508 LOOP_DETECTED|
|status|509 BANDWIDTH_LIMIT_EXCEEDED|
|status|510 NOT_EXTENDED|
|status|511 NETWORK_AUTHENTICATION_REQUIRED|

<h2 id="tocS_BaseResListDepartmentInfo">BaseResListDepartmentInfo</h2>
<!-- backwards compatibility -->
<a id="schemabasereslistdepartmentinfo"></a>
<a id="schema_BaseResListDepartmentInfo"></a>
<a id="tocSbasereslistdepartmentinfo"></a>
<a id="tocsbasereslistdepartmentinfo"></a>

```json
{
  "status": "100 CONTINUE",
  "data": [
    {
      "department": {
        "id": 0,
        "name": "string"
      },
      "teams": [
        {
          "id": 0,
          "name": "string",
          "departmentId": 0
        }
      ]
    }
  ],
  "message": "string"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|status|string|false|none|none|
|data|[[DepartmentInfo](#schemadepartmentinfo)]|false|none|none|
|message|string|false|none|none|

#### Enumerated Values

|Property|Value|
|---|---|
|status|100 CONTINUE|
|status|101 SWITCHING_PROTOCOLS|
|status|102 PROCESSING|
|status|103 EARLY_HINTS|
|status|103 CHECKPOINT|
|status|200 OK|
|status|201 CREATED|
|status|202 ACCEPTED|
|status|203 NON_AUTHORITATIVE_INFORMATION|
|status|204 NO_CONTENT|
|status|205 RESET_CONTENT|
|status|206 PARTIAL_CONTENT|
|status|207 MULTI_STATUS|
|status|208 ALREADY_REPORTED|
|status|226 IM_USED|
|status|300 MULTIPLE_CHOICES|
|status|301 MOVED_PERMANENTLY|
|status|302 FOUND|
|status|302 MOVED_TEMPORARILY|
|status|303 SEE_OTHER|
|status|304 NOT_MODIFIED|
|status|305 USE_PROXY|
|status|307 TEMPORARY_REDIRECT|
|status|308 PERMANENT_REDIRECT|
|status|400 BAD_REQUEST|
|status|401 UNAUTHORIZED|
|status|402 PAYMENT_REQUIRED|
|status|403 FORBIDDEN|
|status|404 NOT_FOUND|
|status|405 METHOD_NOT_ALLOWED|
|status|406 NOT_ACCEPTABLE|
|status|407 PROXY_AUTHENTICATION_REQUIRED|
|status|408 REQUEST_TIMEOUT|
|status|409 CONFLICT|
|status|410 GONE|
|status|411 LENGTH_REQUIRED|
|status|412 PRECONDITION_FAILED|
|status|413 PAYLOAD_TOO_LARGE|
|status|413 REQUEST_ENTITY_TOO_LARGE|
|status|414 URI_TOO_LONG|
|status|414 REQUEST_URI_TOO_LONG|
|status|415 UNSUPPORTED_MEDIA_TYPE|
|status|416 REQUESTED_RANGE_NOT_SATISFIABLE|
|status|417 EXPECTATION_FAILED|
|status|418 I_AM_A_TEAPOT|
|status|419 INSUFFICIENT_SPACE_ON_RESOURCE|
|status|420 METHOD_FAILURE|
|status|421 DESTINATION_LOCKED|
|status|422 UNPROCESSABLE_ENTITY|
|status|423 LOCKED|
|status|424 FAILED_DEPENDENCY|
|status|425 TOO_EARLY|
|status|426 UPGRADE_REQUIRED|
|status|428 PRECONDITION_REQUIRED|
|status|429 TOO_MANY_REQUESTS|
|status|431 REQUEST_HEADER_FIELDS_TOO_LARGE|
|status|451 UNAVAILABLE_FOR_LEGAL_REASONS|
|status|500 INTERNAL_SERVER_ERROR|
|status|501 NOT_IMPLEMENTED|
|status|502 BAD_GATEWAY|
|status|503 SERVICE_UNAVAILABLE|
|status|504 GATEWAY_TIMEOUT|
|status|505 HTTP_VERSION_NOT_SUPPORTED|
|status|506 VARIANT_ALSO_NEGOTIATES|
|status|507 INSUFFICIENT_STORAGE|
|status|508 LOOP_DETECTED|
|status|509 BANDWIDTH_LIMIT_EXCEEDED|
|status|510 NOT_EXTENDED|
|status|511 NETWORK_AUTHENTICATION_REQUIRED|

<h2 id="tocS_DepartmentInfo">DepartmentInfo</h2>
<!-- backwards compatibility -->
<a id="schemadepartmentinfo"></a>
<a id="schema_DepartmentInfo"></a>
<a id="tocSdepartmentinfo"></a>
<a id="tocsdepartmentinfo"></a>

```json
{
  "department": {
    "id": 0,
    "name": "string"
  },
  "teams": [
    {
      "id": 0,
      "name": "string",
      "departmentId": 0
    }
  ]
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|department|[DepartmentDTO](#schemadepartmentdto)|false|none|none|
|teams|[[TeamDTO](#schemateamdto)]|false|none|none|

<h2 id="tocS_BaseResListDepartmentDTO">BaseResListDepartmentDTO</h2>
<!-- backwards compatibility -->
<a id="schemabasereslistdepartmentdto"></a>
<a id="schema_BaseResListDepartmentDTO"></a>
<a id="tocSbasereslistdepartmentdto"></a>
<a id="tocsbasereslistdepartmentdto"></a>

```json
{
  "status": "100 CONTINUE",
  "data": [
    {
      "id": 0,
      "name": "string"
    }
  ],
  "message": "string"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|status|string|false|none|none|
|data|[[DepartmentDTO](#schemadepartmentdto)]|false|none|none|
|message|string|false|none|none|

#### Enumerated Values

|Property|Value|
|---|---|
|status|100 CONTINUE|
|status|101 SWITCHING_PROTOCOLS|
|status|102 PROCESSING|
|status|103 EARLY_HINTS|
|status|103 CHECKPOINT|
|status|200 OK|
|status|201 CREATED|
|status|202 ACCEPTED|
|status|203 NON_AUTHORITATIVE_INFORMATION|
|status|204 NO_CONTENT|
|status|205 RESET_CONTENT|
|status|206 PARTIAL_CONTENT|
|status|207 MULTI_STATUS|
|status|208 ALREADY_REPORTED|
|status|226 IM_USED|
|status|300 MULTIPLE_CHOICES|
|status|301 MOVED_PERMANENTLY|
|status|302 FOUND|
|status|302 MOVED_TEMPORARILY|
|status|303 SEE_OTHER|
|status|304 NOT_MODIFIED|
|status|305 USE_PROXY|
|status|307 TEMPORARY_REDIRECT|
|status|308 PERMANENT_REDIRECT|
|status|400 BAD_REQUEST|
|status|401 UNAUTHORIZED|
|status|402 PAYMENT_REQUIRED|
|status|403 FORBIDDEN|
|status|404 NOT_FOUND|
|status|405 METHOD_NOT_ALLOWED|
|status|406 NOT_ACCEPTABLE|
|status|407 PROXY_AUTHENTICATION_REQUIRED|
|status|408 REQUEST_TIMEOUT|
|status|409 CONFLICT|
|status|410 GONE|
|status|411 LENGTH_REQUIRED|
|status|412 PRECONDITION_FAILED|
|status|413 PAYLOAD_TOO_LARGE|
|status|413 REQUEST_ENTITY_TOO_LARGE|
|status|414 URI_TOO_LONG|
|status|414 REQUEST_URI_TOO_LONG|
|status|415 UNSUPPORTED_MEDIA_TYPE|
|status|416 REQUESTED_RANGE_NOT_SATISFIABLE|
|status|417 EXPECTATION_FAILED|
|status|418 I_AM_A_TEAPOT|
|status|419 INSUFFICIENT_SPACE_ON_RESOURCE|
|status|420 METHOD_FAILURE|
|status|421 DESTINATION_LOCKED|
|status|422 UNPROCESSABLE_ENTITY|
|status|423 LOCKED|
|status|424 FAILED_DEPENDENCY|
|status|425 TOO_EARLY|
|status|426 UPGRADE_REQUIRED|
|status|428 PRECONDITION_REQUIRED|
|status|429 TOO_MANY_REQUESTS|
|status|431 REQUEST_HEADER_FIELDS_TOO_LARGE|
|status|451 UNAVAILABLE_FOR_LEGAL_REASONS|
|status|500 INTERNAL_SERVER_ERROR|
|status|501 NOT_IMPLEMENTED|
|status|502 BAD_GATEWAY|
|status|503 SERVICE_UNAVAILABLE|
|status|504 GATEWAY_TIMEOUT|
|status|505 HTTP_VERSION_NOT_SUPPORTED|
|status|506 VARIANT_ALSO_NEGOTIATES|
|status|507 INSUFFICIENT_STORAGE|
|status|508 LOOP_DETECTED|
|status|509 BANDWIDTH_LIMIT_EXCEEDED|
|status|510 NOT_EXTENDED|
|status|511 NETWORK_AUTHENTICATION_REQUIRED|

<h2 id="tocS_user_profile_body">user_profile_body</h2>
<!-- backwards compatibility -->
<a id="schemauser_profile_body"></a>
<a id="schema_user_profile_body"></a>
<a id="tocSuser_profile_body"></a>
<a id="tocsuser_profile_body"></a>

```json
{
  "profile_url": "string"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|profile_url|string(binary)|true|none|none|

<h2 id="tocS_user_profile_body_1">user_profile_body_1</h2>
<!-- backwards compatibility -->
<a id="schemauser_profile_body_1"></a>
<a id="schema_user_profile_body_1"></a>
<a id="tocSuser_profile_body_1"></a>
<a id="tocsuser_profile_body_1"></a>

```json
{
  "profile_url": "string"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|profile_url|string(binary)|true|none|none|

