# Dockflow\Sdk\DocumentsApi



All URIs are relative to https://api.dockflow.com, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**createDocumentUploadUrl()**](DocumentsApi.md#createDocumentUploadUrl) | **POST** /v3/downstream/documents/upload-url | Get a link to upload a document&#39;s file to |
| [**deleteDocument()**](DocumentsApi.md#deleteDocument) | **DELETE** /v3/downstream/documents/{reference} | Delete a document |
| [**getDocument()**](DocumentsApi.md#getDocument) | **GET** /v3/downstream/documents/{reference} | List the documents of a tradeflow |
| [**getDocumentContent()**](DocumentsApi.md#getDocumentContent) | **GET** /v3/downstream/documents/{reference}/content | Get a document&#39;s file, base64-encoded |
| [**getDocumentDownloadUrl()**](DocumentsApi.md#getDocumentDownloadUrl) | **GET** /v3/downstream/documents/{reference}/download-url | Get a short-lived link to a document&#39;s file |
| [**listDocumentTypes()**](DocumentsApi.md#listDocumentTypes) | **GET** /v3/downstream/documents/types | List document types |
| [**updateDocument()**](DocumentsApi.md#updateDocument) | **PATCH** /v3/downstream/documents/{reference} | Update a document |
| [**uploadDocument()**](DocumentsApi.md#uploadDocument) | **POST** /v3/downstream/documents | Upload a document to a tradeflow |


## `createDocumentUploadUrl()`

```php
createDocumentUploadUrl($document_upload_url_request): \Dockflow\Sdk\Model\CreateDocumentUploadUrl201Response
```

Get a link to upload a document's file to

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: ApiKey
$config = Dockflow\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Dockflow\Sdk\Api\DocumentsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$document_upload_url_request = {"tradeflow_reference":"PO4564268","document_reference":"INV-4564268","document_extension":"pdf","document_type":"INV","document_filename":"Invoice 4564268"}; // \Dockflow\Sdk\Model\DocumentUploadUrlRequest

try {
    $result = $apiInstance->createDocumentUploadUrl($document_upload_url_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DocumentsApi->createDocumentUploadUrl: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **document_upload_url_request** | [**\Dockflow\Sdk\Model\DocumentUploadUrlRequest**](../Model/DocumentUploadUrlRequest.md)|  | |

### Return type

[**\Dockflow\Sdk\Model\CreateDocumentUploadUrl201Response**](../Model/CreateDocumentUploadUrl201Response.md)

### Authorization

[ApiKey](../../README.md#ApiKey)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `deleteDocument()`

```php
deleteDocument($reference)
```

Delete a document

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: ApiKey
$config = Dockflow\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Dockflow\Sdk\Api\DocumentsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$reference = INV-4564268; // string

try {
    $apiInstance->deleteDocument($reference);
} catch (Exception $e) {
    echo 'Exception when calling DocumentsApi->deleteDocument: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **reference** | **string**|  | |

### Return type

void (empty response body)

### Authorization

[ApiKey](../../README.md#ApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getDocument()`

```php
getDocument($reference): \Dockflow\Sdk\Model\GetDocument200Response
```

List the documents of a tradeflow

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: ApiKey
$config = Dockflow\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Dockflow\Sdk\Api\DocumentsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$reference = PO4564268; // string

try {
    $result = $apiInstance->getDocument($reference);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DocumentsApi->getDocument: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **reference** | **string**|  | |

### Return type

[**\Dockflow\Sdk\Model\GetDocument200Response**](../Model/GetDocument200Response.md)

### Authorization

[ApiKey](../../README.md#ApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getDocumentContent()`

```php
getDocumentContent($reference): \Dockflow\Sdk\Model\GetDocumentContent200Response
```

Get a document's file, base64-encoded

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: ApiKey
$config = Dockflow\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Dockflow\Sdk\Api\DocumentsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$reference = INV-4564268; // string

try {
    $result = $apiInstance->getDocumentContent($reference);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DocumentsApi->getDocumentContent: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **reference** | **string**|  | |

### Return type

[**\Dockflow\Sdk\Model\GetDocumentContent200Response**](../Model/GetDocumentContent200Response.md)

### Authorization

[ApiKey](../../README.md#ApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getDocumentDownloadUrl()`

```php
getDocumentDownloadUrl($reference): \Dockflow\Sdk\Model\GetDocumentDownloadUrl200Response
```

Get a short-lived link to a document's file

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: ApiKey
$config = Dockflow\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Dockflow\Sdk\Api\DocumentsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$reference = INV-4564268; // string

try {
    $result = $apiInstance->getDocumentDownloadUrl($reference);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DocumentsApi->getDocumentDownloadUrl: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **reference** | **string**|  | |

### Return type

[**\Dockflow\Sdk\Model\GetDocumentDownloadUrl200Response**](../Model/GetDocumentDownloadUrl200Response.md)

### Authorization

[ApiKey](../../README.md#ApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `listDocumentTypes()`

```php
listDocumentTypes(): \Dockflow\Sdk\Model\ListDocumentTypes200ResponseInner[]
```

List document types

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: ApiKey
$config = Dockflow\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Dockflow\Sdk\Api\DocumentsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->listDocumentTypes();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DocumentsApi->listDocumentTypes: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**\Dockflow\Sdk\Model\ListDocumentTypes200ResponseInner[]**](../Model/ListDocumentTypes200ResponseInner.md)

### Authorization

[ApiKey](../../README.md#ApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateDocument()`

```php
updateDocument($reference, $document_update): \Dockflow\Sdk\Model\GetDocument200ResponseDataInner
```

Update a document

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: ApiKey
$config = Dockflow\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Dockflow\Sdk\Api\DocumentsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$reference = INV-4564268; // string
$document_update = {"document_type":"INV","document_filename":"Invoice 4564268"}; // \Dockflow\Sdk\Model\DocumentUpdate

try {
    $result = $apiInstance->updateDocument($reference, $document_update);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DocumentsApi->updateDocument: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **reference** | **string**|  | |
| **document_update** | [**\Dockflow\Sdk\Model\DocumentUpdate**](../Model/DocumentUpdate.md)|  | |

### Return type

[**\Dockflow\Sdk\Model\GetDocument200ResponseDataInner**](../Model/GetDocument200ResponseDataInner.md)

### Authorization

[ApiKey](../../README.md#ApiKey)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `uploadDocument()`

```php
uploadDocument($document_upload): \Dockflow\Sdk\Model\UploadDocument202Response
```

Upload a document to a tradeflow

Safe to retry. A `document_reference` you already used answers 409 and stores nothing. Without one, sending the same file with the same details again returns the document already stored.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: ApiKey
$config = Dockflow\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Dockflow\Sdk\Api\DocumentsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$document_upload = {"tradeflow_reference":"PO4564268","document_reference":"INV-4564268","document_extension":"pdf","document_payload_base64":"JVBERi0xLjQK","document_type":"INV","document_filename":"Invoice 4564268"}; // \Dockflow\Sdk\Model\DocumentUpload

try {
    $result = $apiInstance->uploadDocument($document_upload);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DocumentsApi->uploadDocument: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **document_upload** | [**\Dockflow\Sdk\Model\DocumentUpload**](../Model/DocumentUpload.md)|  | |

### Return type

[**\Dockflow\Sdk\Model\UploadDocument202Response**](../Model/UploadDocument202Response.md)

### Authorization

[ApiKey](../../README.md#ApiKey)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
