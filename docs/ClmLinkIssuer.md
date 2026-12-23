# ClmLinkIssuer

clmLinkIssuer links a child issuer under a parent issuer. With --re-sign (the default) the parent signs a new CA certificate for the child's existing signer key first; the key never leaves the key service. The link itself is made by the server (link-pki-cert-issuer).
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**child** | **str** | The issuer that becomes the child | [optional] 
**json** | **bool** | Set output format to JSON | [optional] [default to False]
**parent** | **str** | The issuer that becomes the parent | [optional] 
**re_sign** | **bool** | Re-sign the child&#39;s CA certificate with the parent | [optional] [default to True]
**token** | **str** | Authentication token (see &#x60;/auth&#x60; and &#x60;/configure&#x60;) | [optional] 
**uid_token** | **str** | The universal identity token, Required only for universal_identity authentication | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


