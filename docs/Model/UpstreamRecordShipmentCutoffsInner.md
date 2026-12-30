# UpstreamRecordShipmentCutoffsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **string** | DCSA cut-off code where one exists, e.g. FCO (yard), VCO (VGM), DCO (documentation). | [optional]
**raw_code** | **string** | The code as the carrier published it. | [optional]
**raw_name** | **string** | The name as the carrier published it. | [optional]
**cargo_type** | **string** | ALL when the carrier does not distinguish cargo types. | [optional]
**carrier** | **string** | SCAC of the carrier that published this date. With is_cross_published true, this is not the booking carrier. | [optional]
**operating_carrier** | **string** | SCAC of the vessel operator. | [optional]
**voyage_number** | **string** |  | [optional]
**terminal** | **string** |  | [optional]
**is_cross_published** | **bool** | true: the date was published by another carrier on the same ship (see carrier), because the booking carrier published no date of this type or is not known. It can differ from the booking carrier&#39;s own closing, in both directions. false: the booking carrier published the date. | [optional]
**at** | **\DateTime** |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
