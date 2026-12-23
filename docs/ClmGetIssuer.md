# ClmGetIssuer

clmGetIssuer gets the details of a PKI certificate issuer. It is a clm-only copy of the describe path of the legacy describe-item command (L-11) that refuses an item that is not a PKI certificate issuer.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**accessibility** | **str** | for personal password manager | [optional] [default to 'regular']
**bastion_details** | **bool** | Indicate if the issuer should return with ztb cluster details (url, etc) | [optional] [default to False]
**der_certificate_format** | **bool** | The certificate will be displayed in DER format | [optional] [default to False]
**display_id** | **str** | The display id of the issuer | [optional] 
**gateway_details** | **bool** | Indicate if the issuer should return with clusters details (url, etc) | [optional] [default to False]
**include_chain** | **bool** | Add the certificate chain of the issuer (its parent issuers) to the output | [optional] [default to False]
**item_custom_fields_details** | **bool** | Include all item custom fields details | [optional] [default to False]
**item_id** | **int** | Item id of the issuer | [optional] 
**json** | **bool** | Set output format to JSON | [optional] [default to False]
**name** | **str** | Issuer name | [optional] 
**output_format** | **str** | The format of the issuer certificate: pem or der | [optional] [default to 'pem']
**services_details** | **bool** | Include all associated services details | [optional] [default to False]
**show_endpoints** | **bool** | Print the CRL, OCSP and ACME directory URLs of the issuer | [optional] [default to False]
**show_versions** | **bool** | Include all issuer versions in reply | [optional] [default to False]
**token** | **str** | Authentication token (see &#x60;/auth&#x60; and &#x60;/configure&#x60;) | [optional] 
**uid_token** | **str** | The universal identity token, Required only for universal_identity authentication | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


