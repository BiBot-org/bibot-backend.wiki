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

* <a href="http://localhost:8084">http://localhost:8084</a>

# Authentication

- HTTP Authentication, scheme: bearer 

<h1 id="bibot-api-server-docs--service-api">카드 Service API</h1>

카드 Service API 문서 입니다.

## getCardInfo

<a id="opIdgetCardInfo"></a>

> Code samples

```shell
# You can also use wget
curl -X GET http://localhost:8084/api/v1/card \
  -H 'Accept: */*' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET http://localhost:8084/api/v1/card HTTP/1.1
Host: localhost:8084
Accept: */*

```

`GET /api/v1/card`

*카드 정보 단건 조회*

카드 정보 단건 조회 API 입니다.

<h3 id="getcardinfo-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|query|integer(int64)|false|none|

> Example responses

> 200 Response

<h3 id="getcardinfo-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[BaseResCardDTO](#schemabaserescarddto)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
jwtAuth
</aside>

## addCard

<a id="opIdaddCard"></a>

> Code samples

```shell
# You can also use wget
curl -X POST http://localhost:8084/api/v1/card \
  -H 'Content-Type: application/json' \
  -H 'Accept: */*' \
  -H 'Authorization: Bearer {access-token}'

```

```http
POST http://localhost:8084/api/v1/card HTTP/1.1
Host: localhost:8084
Content-Type: application/json
Accept: */*

```

`POST /api/v1/card`

*카드 추가*

새로운 카드 추가 API 입니다.

> Body parameter

```json
{
  "cardNo": "string",
  "cardCompany": "string",
  "cardCvc": "string",
  "cardValid": "string"
}
```

<h3 id="addcard-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[CreateCard](#schemacreatecard)|true|none|

> Example responses

> 200 Response

<h3 id="addcard-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[BaseResLong](#schemabasereslong)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
jwtAuth
</aside>

## deleteCard

<a id="opIddeleteCard"></a>

> Code samples

```shell
# You can also use wget
curl -X DELETE http://localhost:8084/api/v1/card \
  -H 'Content-Type: application/json' \
  -H 'Accept: */*' \
  -H 'Authorization: Bearer {access-token}'

```

```http
DELETE http://localhost:8084/api/v1/card HTTP/1.1
Host: localhost:8084
Content-Type: application/json
Accept: */*

```

`DELETE /api/v1/card`

*카드 삭제*

카드 삭제 API 입니다.

> Body parameter

```json
{
  "id": 0
}
```

<h3 id="deletecard-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[CardId](#schemacardid)|true|none|

> Example responses

> 200 Response

<h3 id="deletecard-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[BaseResLong](#schemabasereslong)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
jwtAuth
</aside>

## getAmount

<a id="opIdgetAmount"></a>

> Code samples

```shell
# You can also use wget
curl -X GET http://localhost:8084/api/v1/card/amount \
  -H 'Accept: */*' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET http://localhost:8084/api/v1/card/amount HTTP/1.1
Host: localhost:8084
Accept: */*

```

`GET /api/v1/card/amount`

*기간 별 카드 사용 총 합 조회*

기간 별 카드 사용 총 합계 조회 API 입니다.

<h3 id="getamount-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|cardId|query|integer(int64)|false|none|
|startDateTime|query|string(date-time)|false|none|
|endDateTime|query|string(date-time)|false|none|

> Example responses

> 200 Response

<h3 id="getamount-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[BaseResInteger](#schemabaseresinteger)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
jwtAuth
</aside>

## getAllCard

<a id="opIdgetAllCard"></a>

> Code samples

```shell
# You can also use wget
curl -X GET http://localhost:8084/api/v1/card/all \
  -H 'Accept: */*' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET http://localhost:8084/api/v1/card/all HTTP/1.1
Host: localhost:8084
Accept: */*

```

`GET /api/v1/card/all`

*카드 전체 조회*

유저가 보유한 카드 전체 조회 API 입니다.

> Example responses

> 200 Response

<h3 id="getallcard-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[BaseResListCardInfoRes](#schemabasereslistcardinfores)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
jwtAuth
</aside>

<h1 id="bibot-api-server-docs--service-api">가상 결제 Service API</h1>

가상 결제 Service API 문서 입니다.

## getPaymentHistory

<a id="opIdgetPaymentHistory"></a>

> Code samples

```shell
# You can also use wget
curl -X GET http://localhost:8084/api/v1/payment \
  -H 'Accept: */*' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET http://localhost:8084/api/v1/payment HTTP/1.1
Host: localhost:8084
Accept: */*

```

`GET /api/v1/payment`

*가상 결제 내역 단건 조회*

가상 결제 내역 단건 조회 API 입니다.

<h3 id="getpaymenthistory-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|query|string|false|none|

> Example responses

> 200 Response

<h3 id="getpaymenthistory-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[BaseResPaymentHistoryDTO](#schemabaserespaymenthistorydto)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
jwtAuth
</aside>

## addPayment

<a id="opIdaddPayment"></a>

> Code samples

```shell
# You can also use wget
curl -X POST http://localhost:8084/api/v1/payment \
  -H 'Content-Type: application/json' \
  -H 'Accept: */*' \
  -H 'Authorization: Bearer {access-token}'

```

```http
POST http://localhost:8084/api/v1/payment HTTP/1.1
Host: localhost:8084
Content-Type: application/json
Accept: */*

```

`POST /api/v1/payment`

*가상 결제 처리*

가상 결제 처리 API 입니다.

> Body parameter

```json
{
  "paymentDestination": "string",
  "businessLicense": "string",
  "representationName": "string",
  "address": "string",
  "paymentDate": "string",
  "destinationNum": "string",
  "cardId": 0,
  "productOrderList": [
    {
      "productName": "string",
      "productCost": 0,
      "count": 0,
      "amount": 0
    }
  ],
  "totalPrice": 0
}
```

<h3 id="addpayment-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[MockPaymentReq](#schemamockpaymentreq)|true|none|

> Example responses

> 200 Response

<h3 id="addpayment-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[BaseResString](#schemabaseresstring)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
jwtAuth
</aside>

## searchPaymentHistory

<a id="opIdsearchPaymentHistory"></a>

> Code samples

```shell
# You can also use wget
curl -X GET http://localhost:8084/api/v1/payment/search?pageable=page,0,size,1,sort,string \
  -H 'Accept: */*' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET http://localhost:8084/api/v1/payment/search?pageable=page,0,size,1,sort,string HTTP/1.1
Host: localhost:8084
Accept: */*

```

`GET /api/v1/payment/search`

*가상 결제 내역 검색*

가상 결제 내역 검색 API 입니다.

<h3 id="searchpaymenthistory-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|cardId|query|integer(int64)|false|none|
|startDate|query|string(date)|false|none|
|endDate|query|string(date)|false|none|
|pageable|query|[Pageable](#schemapageable)|true|none|

> Example responses

> 200 Response

<h3 id="searchpaymenthistory-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[BaseResSearchPaymentHistoryRes](#schemabaseressearchpaymenthistoryres)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
jwtAuth
</aside>

## getAllPaymentHistoryIsRequestedNot

<a id="opIdgetAllPaymentHistoryIsRequestedNot"></a>

> Code samples

```shell
# You can also use wget
curl -X GET http://localhost:8084/api/v1/payment/requested/not?pageable=page,0,size,1,sort,string \
  -H 'Accept: */*' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET http://localhost:8084/api/v1/payment/requested/not?pageable=page,0,size,1,sort,string HTTP/1.1
Host: localhost:8084
Accept: */*

```

`GET /api/v1/payment/requested/not`

*경비 처리 되지 않은 가상 결제 내역 조회*

경비 처리가 아직 요청 되지 않은 가상 결제 내역 조회 API 입니다.

<h3 id="getallpaymenthistoryisrequestednot-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|pageable|query|[Pageable](#schemapageable)|true|none|

> Example responses

> 200 Response

<h3 id="getallpaymenthistoryisrequestednot-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[BaseResSearchPaymentHistoryInfoRes](#schemabaseressearchpaymenthistoryinfores)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
jwtAuth
</aside>

## getPaymentHistoryByApprovalId

<a id="opIdgetPaymentHistoryByApprovalId"></a>

> Code samples

```shell
# You can also use wget
curl -X GET http://localhost:8084/api/v1/payment/approval \
  -H 'Accept: */*' \
  -H 'Authorization: Bearer {access-token}'

```

```http
GET http://localhost:8084/api/v1/payment/approval HTTP/1.1
Host: localhost:8084
Accept: */*

```

`GET /api/v1/payment/approval`

*경비 처리 번호 기반 가상 결제 내역 상세 정보 단건 조회*

경비 처리 별 가상 결제 내역 단건 조회 API 입니다.

<h3 id="getpaymenthistorybyapprovalid-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|query|string|false|none|

> Example responses

> 200 Response

<h3 id="getpaymenthistorybyapprovalid-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[BaseResPaymentHistoryInfo](#schemabaserespaymenthistoryinfo)|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
jwtAuth
</aside>

# Schemas

<h2 id="tocS_MockPaymentReq">MockPaymentReq</h2>
<!-- backwards compatibility -->
<a id="schemamockpaymentreq"></a>
<a id="schema_MockPaymentReq"></a>
<a id="tocSmockpaymentreq"></a>
<a id="tocsmockpaymentreq"></a>

```json
{
  "paymentDestination": "string",
  "businessLicense": "string",
  "representationName": "string",
  "address": "string",
  "paymentDate": "string",
  "destinationNum": "string",
  "cardId": 0,
  "productOrderList": [
    {
      "productName": "string",
      "productCost": 0,
      "count": 0,
      "amount": 0
    }
  ],
  "totalPrice": 0
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|paymentDestination|string|false|none|none|
|businessLicense|string|false|none|none|
|representationName|string|false|none|none|
|address|string|false|none|none|
|paymentDate|string|false|none|none|
|destinationNum|string|false|none|none|
|cardId|integer(int64)|false|none|none|
|productOrderList|[[ProductOrderList](#schemaproductorderlist)]|false|none|none|
|totalPrice|integer(int32)|false|none|none|

<h2 id="tocS_ProductOrderList">ProductOrderList</h2>
<!-- backwards compatibility -->
<a id="schemaproductorderlist"></a>
<a id="schema_ProductOrderList"></a>
<a id="tocSproductorderlist"></a>
<a id="tocsproductorderlist"></a>

```json
{
  "productName": "string",
  "productCost": 0,
  "count": 0,
  "amount": 0
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|productName|string|false|none|none|
|productCost|integer(int32)|false|none|none|
|count|integer(int32)|false|none|none|
|amount|integer(int32)|false|none|none|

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

<h2 id="tocS_CreateCard">CreateCard</h2>
<!-- backwards compatibility -->
<a id="schemacreatecard"></a>
<a id="schema_CreateCard"></a>
<a id="tocScreatecard"></a>
<a id="tocscreatecard"></a>

```json
{
  "cardNo": "string",
  "cardCompany": "string",
  "cardCvc": "string",
  "cardValid": "string"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|cardNo|string|false|none|none|
|cardCompany|string|false|none|none|
|cardCvc|string|false|none|none|
|cardValid|string|false|none|none|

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

<h2 id="tocS_BaseResPaymentHistoryDTO">BaseResPaymentHistoryDTO</h2>
<!-- backwards compatibility -->
<a id="schemabaserespaymenthistorydto"></a>
<a id="schema_BaseResPaymentHistoryDTO"></a>
<a id="tocSbaserespaymenthistorydto"></a>
<a id="tocsbaserespaymenthistorydto"></a>

```json
{
  "status": "100 CONTINUE",
  "data": {
    "id": "string",
    "cardId": 0,
    "paymentDestination": "string",
    "amount": 0,
    "approvalId": "string",
    "requested": true
  },
  "message": "string"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|status|string|false|none|none|
|data|[PaymentHistoryDTO](#schemapaymenthistorydto)|false|none|none|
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

<h2 id="tocS_PaymentHistoryDTO">PaymentHistoryDTO</h2>
<!-- backwards compatibility -->
<a id="schemapaymenthistorydto"></a>
<a id="schema_PaymentHistoryDTO"></a>
<a id="tocSpaymenthistorydto"></a>
<a id="tocspaymenthistorydto"></a>

```json
{
  "id": "string",
  "cardId": 0,
  "paymentDestination": "string",
  "amount": 0,
  "approvalId": "string",
  "requested": true
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|string|false|none|none|
|cardId|integer(int64)|false|none|none|
|paymentDestination|string|false|none|none|
|amount|integer(int32)|false|none|none|
|approvalId|string|false|none|none|
|requested|boolean|false|none|none|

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

<h2 id="tocS_BaseResSearchPaymentHistoryRes">BaseResSearchPaymentHistoryRes</h2>
<!-- backwards compatibility -->
<a id="schemabaseressearchpaymenthistoryres"></a>
<a id="schema_BaseResSearchPaymentHistoryRes"></a>
<a id="tocSbaseressearchpaymenthistoryres"></a>
<a id="tocsbaseressearchpaymenthistoryres"></a>

```json
{
  "status": "100 CONTINUE",
  "data": {
    "content": [
      {
        "id": "string",
        "cardId": 0,
        "cardCompany": "string",
        "cardNo": "string",
        "paymentDestination": "string",
        "amount": 0,
        "approvalId": "string",
        "regTime": "string",
        "requested": true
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
|data|[SearchPaymentHistoryRes](#schemasearchpaymenthistoryres)|false|none|none|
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

<h2 id="tocS_PaymentHistoryInfo">PaymentHistoryInfo</h2>
<!-- backwards compatibility -->
<a id="schemapaymenthistoryinfo"></a>
<a id="schema_PaymentHistoryInfo"></a>
<a id="tocSpaymenthistoryinfo"></a>
<a id="tocspaymenthistoryinfo"></a>

```json
{
  "id": "string",
  "cardId": 0,
  "cardCompany": "string",
  "cardNo": "string",
  "paymentDestination": "string",
  "amount": 0,
  "approvalId": "string",
  "regTime": "string",
  "requested": true
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|string|false|none|none|
|cardId|integer(int64)|false|none|none|
|cardCompany|string|false|none|none|
|cardNo|string|false|none|none|
|paymentDestination|string|false|none|none|
|amount|integer(int32)|false|none|none|
|approvalId|string|false|none|none|
|regTime|string|false|none|none|
|requested|boolean|false|none|none|

<h2 id="tocS_SearchPaymentHistoryRes">SearchPaymentHistoryRes</h2>
<!-- backwards compatibility -->
<a id="schemasearchpaymenthistoryres"></a>
<a id="schema_SearchPaymentHistoryRes"></a>
<a id="tocSsearchpaymenthistoryres"></a>
<a id="tocssearchpaymenthistoryres"></a>

```json
{
  "content": [
    {
      "id": "string",
      "cardId": 0,
      "cardCompany": "string",
      "cardNo": "string",
      "paymentDestination": "string",
      "amount": 0,
      "approvalId": "string",
      "regTime": "string",
      "requested": true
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
|content|[[PaymentHistoryInfo](#schemapaymenthistoryinfo)]|false|none|none|
|pageNo|integer(int32)|false|none|none|
|totalPages|integer(int32)|false|none|none|
|totalElements|integer(int64)|false|none|none|
|last|boolean|false|none|none|

<h2 id="tocS_BaseResSearchPaymentHistoryInfoRes">BaseResSearchPaymentHistoryInfoRes</h2>
<!-- backwards compatibility -->
<a id="schemabaseressearchpaymenthistoryinfores"></a>
<a id="schema_BaseResSearchPaymentHistoryInfoRes"></a>
<a id="tocSbaseressearchpaymenthistoryinfores"></a>
<a id="tocsbaseressearchpaymenthistoryinfores"></a>

```json
{
  "status": "100 CONTINUE",
  "data": {
    "content": [
      {
        "id": "string",
        "cardId": 0,
        "cardCompany": "string",
        "cardNo": "string",
        "paymentDestination": "string",
        "amount": 0,
        "approvalId": "string",
        "regTime": "string",
        "requested": true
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
|data|[SearchPaymentHistoryInfoRes](#schemasearchpaymenthistoryinfores)|false|none|none|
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

<h2 id="tocS_SearchPaymentHistoryInfoRes">SearchPaymentHistoryInfoRes</h2>
<!-- backwards compatibility -->
<a id="schemasearchpaymenthistoryinfores"></a>
<a id="schema_SearchPaymentHistoryInfoRes"></a>
<a id="tocSsearchpaymenthistoryinfores"></a>
<a id="tocssearchpaymenthistoryinfores"></a>

```json
{
  "content": [
    {
      "id": "string",
      "cardId": 0,
      "cardCompany": "string",
      "cardNo": "string",
      "paymentDestination": "string",
      "amount": 0,
      "approvalId": "string",
      "regTime": "string",
      "requested": true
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
|content|[[PaymentHistoryInfo](#schemapaymenthistoryinfo)]|false|none|none|
|pageNo|integer(int32)|false|none|none|
|totalPages|integer(int32)|false|none|none|
|totalElements|integer(int64)|false|none|none|
|last|boolean|false|none|none|

<h2 id="tocS_BaseResPaymentHistoryInfo">BaseResPaymentHistoryInfo</h2>
<!-- backwards compatibility -->
<a id="schemabaserespaymenthistoryinfo"></a>
<a id="schema_BaseResPaymentHistoryInfo"></a>
<a id="tocSbaserespaymenthistoryinfo"></a>
<a id="tocsbaserespaymenthistoryinfo"></a>

```json
{
  "status": "100 CONTINUE",
  "data": {
    "id": "string",
    "cardId": 0,
    "cardCompany": "string",
    "cardNo": "string",
    "paymentDestination": "string",
    "amount": 0,
    "approvalId": "string",
    "regTime": "string",
    "requested": true
  },
  "message": "string"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|status|string|false|none|none|
|data|[PaymentHistoryInfo](#schemapaymenthistoryinfo)|false|none|none|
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

<h2 id="tocS_BaseResCardDTO">BaseResCardDTO</h2>
<!-- backwards compatibility -->
<a id="schemabaserescarddto"></a>
<a id="schema_BaseResCardDTO"></a>
<a id="tocSbaserescarddto"></a>
<a id="tocsbaserescarddto"></a>

```json
{
  "status": "100 CONTINUE",
  "data": {
    "id": 0,
    "userId": "2c4a230c-5085-4924-a3e1-25fb4fc5965b",
    "cardNo": "string",
    "cardCompany": "string",
    "cardCvc": "string",
    "cardValid": "string"
  },
  "message": "string"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|status|string|false|none|none|
|data|[CardDTO](#schemacarddto)|false|none|none|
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

<h2 id="tocS_CardDTO">CardDTO</h2>
<!-- backwards compatibility -->
<a id="schemacarddto"></a>
<a id="schema_CardDTO"></a>
<a id="tocScarddto"></a>
<a id="tocscarddto"></a>

```json
{
  "id": 0,
  "userId": "2c4a230c-5085-4924-a3e1-25fb4fc5965b",
  "cardNo": "string",
  "cardCompany": "string",
  "cardCvc": "string",
  "cardValid": "string"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|integer(int64)|false|none|none|
|userId|string(uuid)|false|none|none|
|cardNo|string|false|none|none|
|cardCompany|string|false|none|none|
|cardCvc|string|false|none|none|
|cardValid|string|false|none|none|

<h2 id="tocS_BaseResInteger">BaseResInteger</h2>
<!-- backwards compatibility -->
<a id="schemabaseresinteger"></a>
<a id="schema_BaseResInteger"></a>
<a id="tocSbaseresinteger"></a>
<a id="tocsbaseresinteger"></a>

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
|data|integer(int32)|false|none|none|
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

<h2 id="tocS_BaseResListCardInfoRes">BaseResListCardInfoRes</h2>
<!-- backwards compatibility -->
<a id="schemabasereslistcardinfores"></a>
<a id="schema_BaseResListCardInfoRes"></a>
<a id="tocSbasereslistcardinfores"></a>
<a id="tocsbasereslistcardinfores"></a>

```json
{
  "status": "100 CONTINUE",
  "data": [
    {
      "id": 0,
      "userId": "2c4a230c-5085-4924-a3e1-25fb4fc5965b",
      "cardNo": "string",
      "cardCompany": "string",
      "cardValid": "string"
    }
  ],
  "message": "string"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|status|string|false|none|none|
|data|[[CardInfoRes](#schemacardinfores)]|false|none|none|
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

<h2 id="tocS_CardInfoRes">CardInfoRes</h2>
<!-- backwards compatibility -->
<a id="schemacardinfores"></a>
<a id="schema_CardInfoRes"></a>
<a id="tocScardinfores"></a>
<a id="tocscardinfores"></a>

```json
{
  "id": 0,
  "userId": "2c4a230c-5085-4924-a3e1-25fb4fc5965b",
  "cardNo": "string",
  "cardCompany": "string",
  "cardValid": "string"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|integer(int64)|false|none|none|
|userId|string(uuid)|false|none|none|
|cardNo|string|false|none|none|
|cardCompany|string|false|none|none|
|cardValid|string|false|none|none|

<h2 id="tocS_CardId">CardId</h2>
<!-- backwards compatibility -->
<a id="schemacardid"></a>
<a id="schema_CardId"></a>
<a id="tocScardid"></a>
<a id="tocscardid"></a>

```json
{
  "id": 0
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|integer(int64)|false|none|none|

