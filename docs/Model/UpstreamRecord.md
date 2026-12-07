# UpstreamRecord

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**version** | **string** |  |
**tradeflow_reference** | **string** |  |
**bill_of_lading** | **string** |  |
**booking** | **string** |  |
**additional_references** | [**\Dockflow\Sdk\Model\UpstreamRecordAdditionalReferences**](UpstreamRecordAdditionalReferences.md) |  |
**data_quality** | [**\Dockflow\Sdk\Model\UpstreamRecordDataQuality**](UpstreamRecordDataQuality.md) |  |
**metadata** | [**\Dockflow\Sdk\Model\UpstreamRecordMetadata**](UpstreamRecordMetadata.md) |  |
**partners** | [**\Dockflow\Sdk\Model\UpstreamRecordPartnersInner[]**](UpstreamRecordPartnersInner.md) | The other organisations on this tradeflow, oldest link first. Your own organisation is not listed. | [optional]
**custom_properties** | [**\Dockflow\Sdk\Model\UpstreamRecordCustomPropertiesInner[]**](UpstreamRecordCustomPropertiesInner.md) | Custom properties on the tradeflow, sorted by key. Downstream takes them as custom_references, an object keyed by the property reference. | [optional]
**locations** | **object[]** |  | [optional]
**containers** | [**\Dockflow\Sdk\Model\UpstreamRecordContainersInner[]**](UpstreamRecordContainersInner.md) |  | [optional]
**vessels** | **object[]** |  | [optional]
**shipment** | [**\Dockflow\Sdk\Model\UpstreamRecordShipment**](UpstreamRecordShipment.md) |  | [optional]
**events** | **object[]** |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
