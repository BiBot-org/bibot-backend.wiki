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

* <a href="http://localhost:8082">http://localhost:8082</a>

<h1 id="openapi-definition--service-api">영수증 Service API</h1>

영수증 Service API 문서 입니다.

## uploadReceiptImage

<a id="opIduploadReceiptImage"></a>

> Code samples

```shell
# You can also use wget
curl -X POST http://localhost:8082/api/v1/receipt/image?cardId=0&categoryId=0&paymentId=string&regTime=2019-08-24T14%3A15%3A22Z \
  -H 'Content-Type: application/json' \
  -H 'Accept: */*'

```

```http
POST http://localhost:8082/api/v1/receipt/image?cardId=0&categoryId=0&paymentId=string&regTime=2019-08-24T14%3A15%3A22Z HTTP/1.1
Host: localhost:8082
Content-Type: application/json
Accept: */*

```

`POST /api/v1/receipt/image`

*영수증 등록 및 결재 요청*

영수증 등록 및 결재 요청 API 입니다. 자동결재의 시작 포인트입니다.

> Body parameter

```json
{
  "file": "string"
}
```

<h3 id="uploadreceiptimage-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|cardId|query|integer(int64)|true|none|
|categoryId|query|integer(int64)|true|none|
|paymentId|query|string|true|none|
|regTime|query|string(date-time)|true|none|
|body|body|object|false|none|
|» file|body|string(binary)|true|none|

> Example responses

> 200 Response

<h3 id="uploadreceiptimage-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[BaseResString](#schemabaseresstring)|

<aside class="success">
This operation does not require authentication
</aside>

## getReceiptInfo

<a id="opIdgetReceiptInfo"></a>

> Code samples

```shell
# You can also use wget
curl -X GET http://localhost:8082/api/v1/receipt?id=string \
  -H 'Accept: */*'

```

```http
GET http://localhost:8082/api/v1/receipt?id=string HTTP/1.1
Host: localhost:8082
Accept: */*

```

`GET /api/v1/receipt`

*영수증 정보 단건 조회*

영수증 정보 단건 조회 API 입니다.

<h3 id="getreceiptinfo-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|query|string|true|none|

> Example responses

> 200 Response

<h3 id="getreceiptinfo-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[BaseResBibotReceiptDTO](#schemabaseresbibotreceiptdto)|

<aside class="success">
This operation does not require authentication
</aside>

## getReceiptInfoByApprovalId

<a id="opIdgetReceiptInfoByApprovalId"></a>

> Code samples

```shell
# You can also use wget
curl -X GET http://localhost:8082/api/v1/receipt/approval?id=string \
  -H 'Accept: */*'

```

```http
GET http://localhost:8082/api/v1/receipt/approval?id=string HTTP/1.1
Host: localhost:8082
Accept: */*

```

`GET /api/v1/receipt/approval`

*결재번호 기반 영수증 조회*

결재 번호 기반 영수증 정보 단건 조회 API 입니다.

<h3 id="getreceiptinfobyapprovalid-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|query|string|true|none|

> Example responses

> 200 Response

<h3 id="getreceiptinfobyapprovalid-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[BaseResBibotReceiptDTO](#schemabaseresbibotreceiptdto)|

<aside class="success">
This operation does not require authentication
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

<h2 id="tocS_BaseResBibotReceiptDTO">BaseResBibotReceiptDTO</h2>
<!-- backwards compatibility -->
<a id="schemabaseresbibotreceiptdto"></a>
<a id="schema_BaseResBibotReceiptDTO"></a>
<a id="tocSbaseresbibotreceiptdto"></a>
<a id="tocsbaseresbibotreceiptdto"></a>

```json
{
  "status": "100 CONTINUE",
  "data": {
    "receiptId": "string",
    "userId": "2c4a230c-5085-4924-a3e1-25fb4fc5965b",
    "cardId": 0,
    "approveId": "string",
    "paymentId": "string",
    "imageUrl": "string",
    "ocrResult": {
      "property1": {},
      "property2": {}
    }
  },
  "message": "string"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|status|string|false|none|none|
|data|[BibotReceiptDTO](#schemabibotreceiptdto)|false|none|none|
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

<h2 id="tocS_BibotReceiptDTO">BibotReceiptDTO</h2>
<!-- backwards compatibility -->
<a id="schemabibotreceiptdto"></a>
<a id="schema_BibotReceiptDTO"></a>
<a id="tocSbibotreceiptdto"></a>
<a id="tocsbibotreceiptdto"></a>

```json
{
  "receiptId": "string",
  "userId": "2c4a230c-5085-4924-a3e1-25fb4fc5965b",
  "cardId": 0,
  "approveId": "string",
  "paymentId": "string",
  "imageUrl": "string",
  "ocrResult": {
    "property1": {},
    "property2": {}
  }
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|receiptId|string|false|none|none|
|userId|string(uuid)|false|none|none|
|cardId|integer(int64)|false|none|none|
|approveId|string|false|none|none|
|paymentId|string|false|none|none|
|imageUrl|string|false|none|none|
|ocrResult|object|false|none|none|
|» **additionalProperties**|object|false|none|none|

