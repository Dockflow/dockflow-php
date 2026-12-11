# UpstreamRecordContainersInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**expected_discharge_event_date** | **\DateTime** | Estimated discharge; null once there is no estimate. | [optional]
**expected_discharge_event_date_extended** | [**\Dockflow\Sdk\Model\UpstreamRecordContainersInnerExpectedDischargeEventDateExtended**](UpstreamRecordContainersInnerExpectedDischargeEventDateExtended.md) |  | [optional]
**goods** | [**\Dockflow\Sdk\Model\UpstreamRecordContainersInnerGoods**](UpstreamRecordContainersInnerGoods.md) |  | [optional]
**involved_parties** | [**\Dockflow\Sdk\Model\UpstreamRecordContainersInnerInvolvedParties**](UpstreamRecordContainersInnerInvolvedParties.md) |  | [optional]
**export_mrn** | [**\Dockflow\Sdk\Model\UpstreamRecordContainersInnerExportMrn**](UpstreamRecordContainersInnerExportMrn.md) |  | [optional]
**created_at** | **\DateTime** |  | [optional]
**custom_properties** | [**\Dockflow\Sdk\Model\UpstreamRecordCustomPropertiesInner[]**](UpstreamRecordCustomPropertiesInner.md) | Tradeflow and container custom properties, sorted by key; the container value wins on the same key. Downstream takes container properties as an object keyed by the property reference. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
