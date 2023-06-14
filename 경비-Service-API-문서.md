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

* <a href="http://localhost:8083">http://localhost:8083</a>

# Authentication

- HTTP Authentication, scheme: bearer 

<h1 id="bibot-api-server-docs--admin-api">경비 카테고리 Admin API</h1>

경비 카테고리 Admin API 문서 입니다.

## updateCategory

<a id="opIdupdateCategory"></a>

> Code samples

```shell
# You can also use wget
curl -X PUT http://localhost:8083/api/admin/v1/category \
  -H 'Content-Type: application/json' \
  -H 'Accept: */*' \
  -H 'Authorization: Bearer {access-token}'

```

```http
PUT http://localhost:8083/api/admin/v1/category HTTP/1.1
Host: localhost:8083
Content-Type: application/json
Accept: */*

```

`PUT /api/admin/v1/category`

*경비 카테고리 업데이트*

경비 카테고리 업데이트 API 입니다.

> Body parameter

```json
{
  "id": 0,
  "categoryName": "string",
  "nextLimitation": 0,
  "nextAutomatedCost": 0,
  "nextCycle": "DAILY"
}
```

<h3 id="updatecategory-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[UpdateCategory](#schemaupdatecategory)|true|none|

> Example responses

> 200 Response

<h3 id="updatecategory-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[BaseResLong](#schemabasereslong)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
jwtAuth
</aside>

## addCategory

<a id="opIdaddCategory"></a>

> Code samples

```shell
# You can also use wget
curl -X POST http://localhost:8083/api/admin/v1/category \
  -H 'Content-Type: application/json' \
  -H 'Accept: */*' \
  -H 'Authorization: Bearer {access-token}'

```

```http
POST http://localhost:8083/api/admin/v1/category HTTP/1.1
Host: localhost:8083
Content-Type: application/json
Accept: */*

```

`POST /api/admin/v1/category`

*경비 카테고리 추가*

경비 카테고리 추가 API 입니다.

> Body parameter

```json
{
  "categoryName": "string",
  "limitation": 0,
  "automatedCost": 0,
  "resetCycle": "DAILY"
}
```

<h3 id="addcategory-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[AddCategory](#schemaaddcategory)|true|none|

> Example responses

> 200 Response

<h3 id="addcategory-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[BaseResLong](#schemabasereslong)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
jwtAuth
</aside>

## deleteCategory

<a id="opIddeleteCategory"></a>

> Code samples

```shell
# You can also use wget
curl -X DELETE http://localhost:8083/api/admin/v1/category \
  -H 'Content-Type: application/json' \
  -H 'Accept: */*' \
  -H 'Authorization: Bearer {access-token}'

```

```http
DELETE http://localhost:8083/api/admin/v1/category HTTP/1.1
Host: localhost:8083
Content-Type: application/json
Accept: */*

```

`DELETE /api/admin/v1/category`

*경비 카테고리 삭제*

경비 카테고리 식 API 입니다.

> Body parameter

```json
{
  "id": 0
}
```

<h3 id="deletecategory-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[DeleteCategory](#schemadeletecategory)|true|none|

> Example responses

> 200 Response

<h3 id="deletecategory-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[BaseResLong](#schemabasereslong)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
jwtAuth
</aside>

<h1 id="bibot-api-server-docs--service-api">경비 카테고리 Service API</h1>

경비 카테고리 Service API 문서 입니다.

## getCategory

<a id="opIdgetCategory"></a>

> Code samples

```shell
# You can also use wget
curl -X GET http://localhost:8083/api/v1/category \
  -H 'Accept: */*' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET http://localhost:8083/api/v1/category HTTP/1.1
Host: localhost:8083
Accept: */*

```

`GET /api/v1/category`

*경비 카테고리 단건 조회*

경비 카테고리 단건 조회 API 입니다.

<h3 id="getcategory-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|query|integer(int64)|false|none|

> Example responses

> 200 Response

<h3 id="getcategory-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[BaseResCategoryDTO](#schemabaserescategorydto)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
jwtAuth
</aside>

## getCategoryList

<a id="opIdgetCategoryList"></a>

> Code samples

```shell
# You can also use wget
curl -X GET http://localhost:8083/api/v1/category/all \
  -H 'Accept: */*' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET http://localhost:8083/api/v1/category/all HTTP/1.1
Host: localhost:8083
Accept: */*

```

`GET /api/v1/category/all`

*경비 카테고리 전체 조회*

경비 카테고리 전체 조회 API 입니다.

> Example responses

> 200 Response

<h3 id="getcategorylist-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[BaseResListCategoryDTO](#schemabasereslistcategorydto)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
jwtAuth
</aside>

<h1 id="bibot-api-server-docs--service-api">경비 내역 Service API</h1>

경비 내역 Service API 문서 입니다.

## getApprovalInfo

<a id="opIdgetApprovalInfo"></a>

> Code samples

```shell
# You can also use wget
curl -X GET http://localhost:8083/api/v1/approval \
  -H 'Accept: */*' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET http://localhost:8083/api/v1/approval HTTP/1.1
Host: localhost:8083
Accept: */*

```

`GET /api/v1/approval`

*경비 요청 내역 단건 조회*

경비 요청 내역 단건 조회 API 입니다.

<h3 id="getapprovalinfo-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|query|string|false|none|

> Example responses

> 200 Response

<h3 id="getapprovalinfo-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[BaseResApprovalDTO](#schemabaseresapprovaldto)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
jwtAuth
</aside>

## getExpenseProcessingStatusByCategory

<a id="opIdgetExpenseProcessingStatusByCategory"></a>

> Code samples

```shell
# You can also use wget
curl -X GET http://localhost:8083/api/v1/approval/status \
  -H 'Accept: */*' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET http://localhost:8083/api/v1/approval/status HTTP/1.1
Host: localhost:8083
Accept: */*

```

`GET /api/v1/approval/status`

*경비 요청 현황 조회*

카테고리 별 경비 요청 현황 조회 API 입니다.

<h3 id="getexpenseprocessingstatusbycategory-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|categoryId|query|integer(int64)|false|none|

> Example responses

> 200 Response

<h3 id="getexpenseprocessingstatusbycategory-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[BaseResGetExpenseProcessingStatusByCategoryRes](#schemabaseresgetexpenseprocessingstatusbycategoryres)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
jwtAuth
</aside>

## getAllExpenseProcessingStatus

<a id="opIdgetAllExpenseProcessingStatus"></a>

> Code samples

```shell
# You can also use wget
curl -X GET http://localhost:8083/api/v1/approval/status/all \
  -H 'Accept: */*' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET http://localhost:8083/api/v1/approval/status/all HTTP/1.1
Host: localhost:8083
Accept: */*

```

`GET /api/v1/approval/status/all`

*경비 요청 현황 조회*

> Example responses

> 200 Response

<h3 id="getallexpenseprocessingstatus-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[BaseResGetExpenseProcessingStatusByCategoryRes](#schemabaseresgetexpenseprocessingstatusbycategoryres)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
jwtAuth
</aside>

## searchApproval

<a id="opIdsearchApproval"></a>

> Code samples

```shell
# You can also use wget
curl -X GET http://localhost:8083/api/v1/approval/search?pageable=page,0,size,1,sort,string \
  -H 'Accept: */*' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET http://localhost:8083/api/v1/approval/search?pageable=page,0,size,1,sort,string HTTP/1.1
Host: localhost:8083
Accept: */*

```

`GET /api/v1/approval/search`

*경비 요청 내역 검색*

경비 요청 내역 검색 API 입니다. 검색 조건으로는 날짜, 상태, 경비 카테고리, 페이지번호 입니다.

<h3 id="searchapproval-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|startDate|query|string(date)|false|none|
|endDate|query|string(date)|false|none|
|status|query|string|false|none|
|categoryId|query|integer(int64)|false|none|
|pageable|query|[Pageable](#schemapageable)|true|none|

#### Enumerated Values

|Parameter|Value|
|---|---|
|status|APPROVED|
|status|REJECTED|
|status|PENDING|

> Example responses

> 200 Response

<h3 id="searchapproval-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[BaseResSearchApprovalInfoRes](#schemabaseressearchapprovalinfores)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
jwtAuth
</aside>

<h1 id="bibot-api-server-docs--admin-api">경비 결재 Admin API</h1>

경비 결재 Admin API 문서 입니다.

## approveExpense

<a id="opIdapproveExpense"></a>

> Code samples

```shell
# You can also use wget
curl -X PUT http://localhost:8083/api/admin/v1/approval \
  -H 'Content-Type: application/json' \
  -H 'Accept: */*' \
  -H 'Authorization: Bearer {access-token}'

```

```http
PUT http://localhost:8083/api/admin/v1/approval HTTP/1.1
Host: localhost:8083
Content-Type: application/json
Accept: */*

```

`PUT /api/admin/v1/approval`

*경비 요청 처리*

자동 결재 처리가 되지 않은 (자동 결재 한도 초과) 처리 요청을 처리해주는 API 입니다.

> Body parameter

```json
{
  "approvalId": "string",
  "status": "APPROVED",
  "comment": "string"
}
```

<h3 id="approveexpense-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[RequestApproval](#schemarequestapproval)|true|none|

> Example responses

> 200 Response

<h3 id="approveexpense-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[BaseResString](#schemabaseresstring)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
jwtAuth
</aside>

## getApprovalThumbnailList

<a id="opIdgetApprovalThumbnailList"></a>

> Code samples

```shell
# You can also use wget
curl -X GET http://localhost:8083/api/admin/v1/approval/thumbnail \
  -H 'Accept: */*' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET http://localhost:8083/api/admin/v1/approval/thumbnail HTTP/1.1
Host: localhost:8083
Accept: */*

```

`GET /api/admin/v1/approval/thumbnail`

*경비 요청 내역 썸네일*

어드민 페이지에서 경비 요청내역 썸네일 페이지 출력에 사용되는 API 입니다.

> Example responses

> 200 Response

<h3 id="getapprovalthumbnaillist-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[BaseResListApprovalInfo](#schemabasereslistapprovalinfo)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
jwtAuth
</aside>

## searchApproval_1

<a id="opIdsearchApproval_1"></a>

> Code samples

```shell
# You can also use wget
curl -X GET http://localhost:8083/api/admin/v1/approval/search?pageable=page,0,size,1,sort,string \
  -H 'Accept: */*' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET http://localhost:8083/api/admin/v1/approval/search?pageable=page,0,size,1,sort,string HTTP/1.1
Host: localhost:8083
Accept: */*

```

`GET /api/admin/v1/approval/search`

*경비 요청 내역 검색*

경비 요청 내역 검색 API 입니다. 검색 조건으로는 날짜, 상태, 경비 카테고리, 페이지 번호가 있습니다.

<h3 id="searchapproval_1-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|startDate|query|string(date)|false|none|
|endDate|query|string(date)|false|none|
|status|query|string|false|none|
|categoryId|query|integer(int64)|false|none|
|pageable|query|[Pageable](#schemapageable)|true|none|

#### Enumerated Values

|Parameter|Value|
|---|---|
|status|APPROVED|
|status|REJECTED|
|status|PENDING|

> Example responses

> 200 Response

<h3 id="searchapproval_1-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[BaseResSearchAdminApprovalRes](#schemabaseressearchadminapprovalres)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
jwtAuth
</aside>

<h1 id="bibot-api-server-docs-category-init-admin-controller">category-init-admin-controller</h1>

## addCategoryInit

<a id="opIdaddCategoryInit"></a>

> Code samples

```shell
# You can also use wget
curl -X POST http://localhost:8083/api/admin/v1/category/init \
  -H 'Content-Type: application/json' \
  -H 'Accept: */*' \
  -H 'Authorization: Bearer {access-token}'

```

```http
POST http://localhost:8083/api/admin/v1/category/init HTTP/1.1
Host: localhost:8083
Content-Type: application/json
Accept: */*

```

`POST /api/admin/v1/category/init`

> Body parameter

```json
{
  "categoryList": [
    {
      "categoryName": "string",
      "limitation": 0,
      "automatedCost": 0,
      "resetCycle": "DAILY"
    }
  ]
}
```

<h3 id="addcategoryinit-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[AddCategoryInit](#schemaaddcategoryinit)|true|none|

> Example responses

> 200 Response

<h3 id="addcategoryinit-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[BaseResBoolean](#schemabaseresboolean)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
jwtAuth
</aside>

# Schemas

<h2 id="tocS_UpdateCategory">UpdateCategory</h2>
<!-- backwards compatibility -->
<a id="schemaupdatecategory"></a>
<a id="schema_UpdateCategory"></a>
<a id="tocSupdatecategory"></a>
<a id="tocsupdatecategory"></a>

```json
{
  "id": 0,
  "categoryName": "string",
  "nextLimitation": 0,
  "nextAutomatedCost": 0,
  "nextCycle": "DAILY"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|integer(int64)|false|none|none|
|categoryName|string|false|none|none|
|nextLimitation|integer(int32)|false|none|none|
|nextAutomatedCost|integer(int32)|false|none|none|
|nextCycle|string|false|none|none|

#### Enumerated Values

|Property|Value|
|---|---|
|nextCycle|DAILY|
|nextCycle|WEEKLY|
|nextCycle|MONTHLY|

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

<h2 id="tocS_RequestApproval">RequestApproval</h2>
<!-- backwards compatibility -->
<a id="schemarequestapproval"></a>
<a id="schema_RequestApproval"></a>
<a id="tocSrequestapproval"></a>
<a id="tocsrequestapproval"></a>

```json
{
  "approvalId": "string",
  "status": "APPROVED",
  "comment": "string"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|approvalId|string|false|none|none|
|status|string|false|none|none|
|comment|string|false|none|none|

#### Enumerated Values

|Property|Value|
|---|---|
|status|APPROVED|
|status|REJECTED|
|status|PENDING|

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

<h2 id="tocS_AddCategory">AddCategory</h2>
<!-- backwards compatibility -->
<a id="schemaaddcategory"></a>
<a id="schema_AddCategory"></a>
<a id="tocSaddcategory"></a>
<a id="tocsaddcategory"></a>

```json
{
  "categoryName": "string",
  "limitation": 0,
  "automatedCost": 0,
  "resetCycle": "DAILY"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|categoryName|string|false|none|none|
|limitation|integer(int32)|false|none|none|
|automatedCost|integer(int32)|false|none|none|
|resetCycle|string|false|none|none|

#### Enumerated Values

|Property|Value|
|---|---|
|resetCycle|DAILY|
|resetCycle|WEEKLY|
|resetCycle|MONTHLY|

<h2 id="tocS_AddCategoryInit">AddCategoryInit</h2>
<!-- backwards compatibility -->
<a id="schemaaddcategoryinit"></a>
<a id="schema_AddCategoryInit"></a>
<a id="tocSaddcategoryinit"></a>
<a id="tocsaddcategoryinit"></a>

```json
{
  "categoryList": [
    {
      "categoryName": "string",
      "limitation": 0,
      "automatedCost": 0,
      "resetCycle": "DAILY"
    }
  ]
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|categoryList|[[AddCategory](#schemaaddcategory)]|false|none|none|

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

<h2 id="tocS_BaseResCategoryDTO">BaseResCategoryDTO</h2>
<!-- backwards compatibility -->
<a id="schemabaserescategorydto"></a>
<a id="schema_BaseResCategoryDTO"></a>
<a id="tocSbaserescategorydto"></a>
<a id="tocsbaserescategorydto"></a>

```json
{
  "status": "100 CONTINUE",
  "data": {
    "id": 0,
    "categoryName": "string",
    "limitation": 0,
    "nextLimitation": 0,
    "automatedCost": 0,
    "nextAutomatedCost": 0,
    "resetCycle": "DAILY",
    "startDate": "string",
    "endDate": "string",
    "willBeUpdated": true,
    "nextCycle": "DAILY"
  },
  "message": "string"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|status|string|false|none|none|
|data|[CategoryDTO](#schemacategorydto)|false|none|none|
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

<h2 id="tocS_CategoryDTO">CategoryDTO</h2>
<!-- backwards compatibility -->
<a id="schemacategorydto"></a>
<a id="schema_CategoryDTO"></a>
<a id="tocScategorydto"></a>
<a id="tocscategorydto"></a>

```json
{
  "id": 0,
  "categoryName": "string",
  "limitation": 0,
  "nextLimitation": 0,
  "automatedCost": 0,
  "nextAutomatedCost": 0,
  "resetCycle": "DAILY",
  "startDate": "string",
  "endDate": "string",
  "willBeUpdated": true,
  "nextCycle": "DAILY"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|integer(int64)|false|none|none|
|categoryName|string|false|none|none|
|limitation|integer(int32)|false|none|none|
|nextLimitation|integer(int32)|false|none|none|
|automatedCost|integer(int32)|false|none|none|
|nextAutomatedCost|integer(int32)|false|none|none|
|resetCycle|string|false|none|none|
|startDate|string|false|none|none|
|endDate|string|false|none|none|
|willBeUpdated|boolean|false|none|none|
|nextCycle|string|false|none|none|

#### Enumerated Values

|Property|Value|
|---|---|
|resetCycle|DAILY|
|resetCycle|WEEKLY|
|resetCycle|MONTHLY|
|nextCycle|DAILY|
|nextCycle|WEEKLY|
|nextCycle|MONTHLY|

<h2 id="tocS_BaseResListCategoryDTO">BaseResListCategoryDTO</h2>
<!-- backwards compatibility -->
<a id="schemabasereslistcategorydto"></a>
<a id="schema_BaseResListCategoryDTO"></a>
<a id="tocSbasereslistcategorydto"></a>
<a id="tocsbasereslistcategorydto"></a>

```json
{
  "status": "100 CONTINUE",
  "data": [
    {
      "id": 0,
      "categoryName": "string",
      "limitation": 0,
      "nextLimitation": 0,
      "automatedCost": 0,
      "nextAutomatedCost": 0,
      "resetCycle": "DAILY",
      "startDate": "string",
      "endDate": "string",
      "willBeUpdated": true,
      "nextCycle": "DAILY"
    }
  ],
  "message": "string"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|status|string|false|none|none|
|data|[[CategoryDTO](#schemacategorydto)]|false|none|none|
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

<h2 id="tocS_ApprovalDTO">ApprovalDTO</h2>
<!-- backwards compatibility -->
<a id="schemaapprovaldto"></a>
<a id="schema_ApprovalDTO"></a>
<a id="tocSapprovaldto"></a>
<a id="tocsapprovaldto"></a>

```json
{
  "id": "string",
  "managerId": "b2c2c359-55f3-4680-a660-901475c7a693",
  "requesterId": "ba828041-f5bf-46f6-bf7c-22eccb01f2a4",
  "status": "APPROVED",
  "comment": "string",
  "automated": true
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|string|false|none|none|
|managerId|string(uuid)|false|none|none|
|requesterId|string(uuid)|false|none|none|
|status|string|false|none|none|
|comment|string|false|none|none|
|automated|boolean|false|none|none|

#### Enumerated Values

|Property|Value|
|---|---|
|status|APPROVED|
|status|REJECTED|
|status|PENDING|

<h2 id="tocS_BaseResApprovalDTO">BaseResApprovalDTO</h2>
<!-- backwards compatibility -->
<a id="schemabaseresapprovaldto"></a>
<a id="schema_BaseResApprovalDTO"></a>
<a id="tocSbaseresapprovaldto"></a>
<a id="tocsbaseresapprovaldto"></a>

```json
{
  "status": "100 CONTINUE",
  "data": {
    "id": "string",
    "managerId": "b2c2c359-55f3-4680-a660-901475c7a693",
    "requesterId": "ba828041-f5bf-46f6-bf7c-22eccb01f2a4",
    "status": "APPROVED",
    "comment": "string",
    "automated": true
  },
  "message": "string"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|status|string|false|none|none|
|data|[ApprovalDTO](#schemaapprovaldto)|false|none|none|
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

<h2 id="tocS_BaseResGetExpenseProcessingStatusByCategoryRes">BaseResGetExpenseProcessingStatusByCategoryRes</h2>
<!-- backwards compatibility -->
<a id="schemabaseresgetexpenseprocessingstatusbycategoryres"></a>
<a id="schema_BaseResGetExpenseProcessingStatusByCategoryRes"></a>
<a id="tocSbaseresgetexpenseprocessingstatusbycategoryres"></a>
<a id="tocsbaseresgetexpenseprocessingstatusbycategoryres"></a>

```json
{
  "status": "100 CONTINUE",
  "data": {
    "limitation": 0,
    "expenseUsed": 0
  },
  "message": "string"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|status|string|false|none|none|
|data|[GetExpenseProcessingStatusByCategoryRes](#schemagetexpenseprocessingstatusbycategoryres)|false|none|none|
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

<h2 id="tocS_GetExpenseProcessingStatusByCategoryRes">GetExpenseProcessingStatusByCategoryRes</h2>
<!-- backwards compatibility -->
<a id="schemagetexpenseprocessingstatusbycategoryres"></a>
<a id="schema_GetExpenseProcessingStatusByCategoryRes"></a>
<a id="tocSgetexpenseprocessingstatusbycategoryres"></a>
<a id="tocsgetexpenseprocessingstatusbycategoryres"></a>

```json
{
  "limitation": 0,
  "expenseUsed": 0
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|limitation|integer(int32)|false|none|none|
|expenseUsed|integer(int32)|false|none|none|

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

<h2 id="tocS_BaseResSearchApprovalInfoRes">BaseResSearchApprovalInfoRes</h2>
<!-- backwards compatibility -->
<a id="schemabaseressearchapprovalinfores"></a>
<a id="schema_BaseResSearchApprovalInfoRes"></a>
<a id="tocSbaseressearchapprovalinfores"></a>
<a id="tocsbaseressearchapprovalinfores"></a>

```json
{
  "status": "100 CONTINUE",
  "data": {
    "content": [
      {
        "id": "string",
        "managerId": "b2c2c359-55f3-4680-a660-901475c7a693",
        "requesterId": "ba828041-f5bf-46f6-bf7c-22eccb01f2a4",
        "status": "APPROVED",
        "comment": "string",
        "regTime": "string",
        "categoryId": 0,
        "automated": true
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
|data|[SearchApprovalInfoRes](#schemasearchapprovalinfores)|false|none|none|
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

<h2 id="tocS_SearchApproval">SearchApproval</h2>
<!-- backwards compatibility -->
<a id="schemasearchapproval"></a>
<a id="schema_SearchApproval"></a>
<a id="tocSsearchapproval"></a>
<a id="tocssearchapproval"></a>

```json
{
  "id": "string",
  "managerId": "b2c2c359-55f3-4680-a660-901475c7a693",
  "requesterId": "ba828041-f5bf-46f6-bf7c-22eccb01f2a4",
  "status": "APPROVED",
  "comment": "string",
  "regTime": "string",
  "categoryId": 0,
  "automated": true
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|string|false|none|none|
|managerId|string(uuid)|false|none|none|
|requesterId|string(uuid)|false|none|none|
|status|string|false|none|none|
|comment|string|false|none|none|
|regTime|string|false|none|none|
|categoryId|integer(int64)|false|none|none|
|automated|boolean|false|none|none|

#### Enumerated Values

|Property|Value|
|---|---|
|status|APPROVED|
|status|REJECTED|
|status|PENDING|

<h2 id="tocS_SearchApprovalInfoRes">SearchApprovalInfoRes</h2>
<!-- backwards compatibility -->
<a id="schemasearchapprovalinfores"></a>
<a id="schema_SearchApprovalInfoRes"></a>
<a id="tocSsearchapprovalinfores"></a>
<a id="tocssearchapprovalinfores"></a>

```json
{
  "content": [
    {
      "id": "string",
      "managerId": "b2c2c359-55f3-4680-a660-901475c7a693",
      "requesterId": "ba828041-f5bf-46f6-bf7c-22eccb01f2a4",
      "status": "APPROVED",
      "comment": "string",
      "regTime": "string",
      "categoryId": 0,
      "automated": true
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
|content|[[SearchApproval](#schemasearchapproval)]|false|none|none|
|pageNo|integer(int32)|false|none|none|
|totalPages|integer(int32)|false|none|none|
|totalElements|integer(int64)|false|none|none|
|last|boolean|false|none|none|

<h2 id="tocS_ApprovalInfo">ApprovalInfo</h2>
<!-- backwards compatibility -->
<a id="schemaapprovalinfo"></a>
<a id="schema_ApprovalInfo"></a>
<a id="tocSapprovalinfo"></a>
<a id="tocsapprovalinfo"></a>

```json
{
  "approval": {
    "id": "string",
    "managerId": "b2c2c359-55f3-4680-a660-901475c7a693",
    "requesterId": "ba828041-f5bf-46f6-bf7c-22eccb01f2a4",
    "status": "APPROVED",
    "comment": "string",
    "automated": true
  },
  "category": {
    "id": 0,
    "categoryName": "string",
    "limitation": 0,
    "nextLimitation": 0,
    "automatedCost": 0,
    "nextAutomatedCost": 0,
    "resetCycle": "DAILY",
    "startDate": "string",
    "endDate": "string",
    "willBeUpdated": true,
    "nextCycle": "DAILY"
  },
  "createAt": "string"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|approval|[ApprovalDTO](#schemaapprovaldto)|false|none|none|
|category|[CategoryDTO](#schemacategorydto)|false|none|none|
|createAt|string|false|none|none|

<h2 id="tocS_BaseResListApprovalInfo">BaseResListApprovalInfo</h2>
<!-- backwards compatibility -->
<a id="schemabasereslistapprovalinfo"></a>
<a id="schema_BaseResListApprovalInfo"></a>
<a id="tocSbasereslistapprovalinfo"></a>
<a id="tocsbasereslistapprovalinfo"></a>

```json
{
  "status": "100 CONTINUE",
  "data": [
    {
      "approval": {
        "id": "string",
        "managerId": "b2c2c359-55f3-4680-a660-901475c7a693",
        "requesterId": "ba828041-f5bf-46f6-bf7c-22eccb01f2a4",
        "status": "APPROVED",
        "comment": "string",
        "automated": true
      },
      "category": {
        "id": 0,
        "categoryName": "string",
        "limitation": 0,
        "nextLimitation": 0,
        "automatedCost": 0,
        "nextAutomatedCost": 0,
        "resetCycle": "DAILY",
        "startDate": "string",
        "endDate": "string",
        "willBeUpdated": true,
        "nextCycle": "DAILY"
      },
      "createAt": "string"
    }
  ],
  "message": "string"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|status|string|false|none|none|
|data|[[ApprovalInfo](#schemaapprovalinfo)]|false|none|none|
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

<h2 id="tocS_BaseResSearchAdminApprovalRes">BaseResSearchAdminApprovalRes</h2>
<!-- backwards compatibility -->
<a id="schemabaseressearchadminapprovalres"></a>
<a id="schema_BaseResSearchAdminApprovalRes"></a>
<a id="tocSbaseressearchadminapprovalres"></a>
<a id="tocsbaseressearchadminapprovalres"></a>

```json
{
  "status": "100 CONTINUE",
  "data": {
    "content": [
      {
        "id": "string",
        "managerId": "b2c2c359-55f3-4680-a660-901475c7a693",
        "requesterId": "ba828041-f5bf-46f6-bf7c-22eccb01f2a4",
        "status": "APPROVED",
        "comment": "string",
        "regTime": "string",
        "categoryId": 0,
        "automated": true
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
|data|[SearchAdminApprovalRes](#schemasearchadminapprovalres)|false|none|none|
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

<h2 id="tocS_SearchAdminApproval">SearchAdminApproval</h2>
<!-- backwards compatibility -->
<a id="schemasearchadminapproval"></a>
<a id="schema_SearchAdminApproval"></a>
<a id="tocSsearchadminapproval"></a>
<a id="tocssearchadminapproval"></a>

```json
{
  "id": "string",
  "managerId": "b2c2c359-55f3-4680-a660-901475c7a693",
  "requesterId": "ba828041-f5bf-46f6-bf7c-22eccb01f2a4",
  "status": "APPROVED",
  "comment": "string",
  "regTime": "string",
  "categoryId": 0,
  "automated": true
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|string|false|none|none|
|managerId|string(uuid)|false|none|none|
|requesterId|string(uuid)|false|none|none|
|status|string|false|none|none|
|comment|string|false|none|none|
|regTime|string|false|none|none|
|categoryId|integer(int64)|false|none|none|
|automated|boolean|false|none|none|

#### Enumerated Values

|Property|Value|
|---|---|
|status|APPROVED|
|status|REJECTED|
|status|PENDING|

<h2 id="tocS_SearchAdminApprovalRes">SearchAdminApprovalRes</h2>
<!-- backwards compatibility -->
<a id="schemasearchadminapprovalres"></a>
<a id="schema_SearchAdminApprovalRes"></a>
<a id="tocSsearchadminapprovalres"></a>
<a id="tocssearchadminapprovalres"></a>

```json
{
  "content": [
    {
      "id": "string",
      "managerId": "b2c2c359-55f3-4680-a660-901475c7a693",
      "requesterId": "ba828041-f5bf-46f6-bf7c-22eccb01f2a4",
      "status": "APPROVED",
      "comment": "string",
      "regTime": "string",
      "categoryId": 0,
      "automated": true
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
|content|[[SearchAdminApproval](#schemasearchadminapproval)]|false|none|none|
|pageNo|integer(int32)|false|none|none|
|totalPages|integer(int32)|false|none|none|
|totalElements|integer(int64)|false|none|none|
|last|boolean|false|none|none|

<h2 id="tocS_DeleteCategory">DeleteCategory</h2>
<!-- backwards compatibility -->
<a id="schemadeletecategory"></a>
<a id="schema_DeleteCategory"></a>
<a id="tocSdeletecategory"></a>
<a id="tocsdeletecategory"></a>

```json
{
  "id": 0
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|integer(int64)|false|none|none|

