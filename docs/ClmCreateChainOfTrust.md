# ClmCreateChainOfTrust

clmCreateChainOfTrust creates a root CA and an intermediate CA issuer under it. It is a clm-only copy of the legacy generate-ca command (L-11): the item names, the keys, the signing and the issuers are the same. The differences are the fixes of the design: no debug lines on stdout, a rollback of the items of this run when a later step fails, and the PRD flags.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**alg** | **str** |  | [optional] 
**allowed_domains** | **str** | A list of the allowed domains that clients can request to be included in the certificate (in a comma-delimited list) | [optional] 
**auto_renew** | **bool** | Automatically renew certificates of the intermediate issuer before expiration | [optional] 
**basic_constraints** | **str** | The X.509 Basic Constraints of the root CA certificate. Format: [critical,]CA:true[,pathlen:N]. pathlen sets --max-path-len | [optional] 
**common_name_intermediate** | **str** |  | [optional] [default to '<chain name> Intermediate CA)']
**common_name_root** | **str** |  | [optional] [default to '<chain name> Root CA)']
**create_private_ocsp** | **bool** | Set this to enable an OCSP endpoint in the Gateway for both issuers | [optional] 
**create_public_crl** | **bool** | Set this to allow both issuers to expose a public CRL endpoint | [optional] 
**delete_protection** | **str** | Protection from accidental deletion of this object [true/false] | [optional] 
**enable_acme** | **bool** | If set, the intermediate issuer will support the acme protocol | [optional] 
**expiration_event_in** | **list[str]** | How many days before the expiration of a certificate would you like to be notified (intermediate issuer) | [optional] 
**extended_key_usage** | **str** | A comma separated list of extended key usage for the intermediate (server-auth / client-auth / code-signing) | [optional] [default to 'server-auth,client-auth']
**gw_cluster_url** | **str** | The GW cluster URL of both issuers. Required to allow CRLs, OCSP, ACME or auto renewal | [optional] 
**json** | **bool** | Set output format to JSON | [optional] [default to False]
**key_type** | **str** |  | [optional] 
**max_path_len** | **int** | The maximum number of intermediate certificates that can appear in a certification path | [optional] [default to 1]
**pki_chain_name** | **str** | PKI chain name | 
**protection_key_name** | **str** | The name of a key that used to encrypt the secrets values (if empty, the account default protectionKey key will be used) | [optional] 
**split_level** | **int** | The number of fragments that the item will be split into | [optional] [default to 3]
**token** | **str** | Authentication token (see &#x60;/auth&#x60; and &#x60;/configure&#x60;) | [optional] 
**ttl_intermediate** | **str** | The maximum requested Time To Live for issued certificate by default in seconds, supported formats are s,m,h,d | [optional] 
**ttl_root** | **str** |  | [optional] [default to '--ttl)']
**uid_token** | **str** | The universal identity token, Required only for universal_identity authentication | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


