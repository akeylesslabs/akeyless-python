# ClmCreateCertificate

clmCreateCertificate issues a certificate from a PKI issuer. It is a clm-only copy of the legacy get-pki-certificate command (output mode files) and of get-kube-exec-creds (output mode kube-exec-creds), including that command's cache (L-11). The differences are the PRD flags and the 0600 / 0700 mode of the kube cache (S-16).
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**allow_copy_ext_from_csr** | **bool** | Copy the extensions of the CSR into the certificate | [optional] 
**alt_names** | **str** | The Subject Alternative Names to be included in the PKI certificate (in a comma-separated list) | [optional] 
**api_version** | **str** | Client authentication API version, in kube-exec-creds output mode | [optional] [default to 'v1']
**basic_constraints** | **str** | The Basic Constraints of the requested certificate: CA:true is the same as --is-ca | [optional] 
**common_name** | **str** | The common name to be included in the PKI certificate (if CSR is supplied this flag is ignored and the CSR subject CN is taken) | [optional] 
**critical_extended_key_usage** | **str** | Mark the extended key usage of the certificate as critical [true/false] | [optional] 
**critical_key_usage** | **str** | Mark the key usage of the certificate as critical [true/false] | [optional] 
**csr_data_base64** | **str** | Certificate Signing Request contents encoded in base64 to generate the certificate with | [optional] 
**destination_path** | **str** | The path to save the certificate in, instead of the issuer&#39;s destination path | [optional] 
**expiration_event_in** | **list[str]** | How many days before the expiration of the certificate would you like to be notified. | [optional] 
**extended_key_usage** | **str** | A comma-separated list of extended key usage requests (server-auth, client-auth, code-signing, email-protection, time-stamping, ocsp-signing, any) | [optional] 
**extra_extensions** | **str** | A json string that defines the requested extra extensions for the certificate | [optional] 
**is_ca** | **bool** | Request a CA certificate (the existing subordinate_ca request) | [optional] 
**issuer_name** | **str** | The name of the PKI certificate issuer | 
**json** | **bool** | Set output format to JSON | [optional] [default to False]
**key_data_base64** | **str** | PKI key file contents. If this option is used, the certificate will be printed to stdout | [optional] 
**key_usage** | **str** | A comma-separated list of key usage requests (digital-signature, non-repudiation, key-encipherment, data-encipherment, key-agreement, cert-sign, crl-sign, encipher-only, decipher-only) | [optional] 
**max_path_len** | **int** | The maximum path length for the generated certificate. -1, means unlimited unless the signing certificate has a maximum path length set | [optional] [default to -1]
**output_mode** | **str** | The output: files (the certificate) or kube-exec-creds (an ExecCredential for kubectl, not available over the Gateway REST API) | [optional] [default to 'files']
**signer_key_name** | **str** | The classic key to sign with, in classic-key signing mode | [optional] 
**signer_key_version** | **int** | The version of the classic key, in classic-key signing mode | [optional] 
**signing_mode** | **str** | The signing mode: issuer (sign with the PKI issuer) or classic-key (sign with a classic key) | [optional] [default to 'issuer']
**token** | **str** | Authentication token (see &#x60;/auth&#x60; and &#x60;/configure&#x60;) | [optional] 
**ttl** | **str** | Updated certificate lifetime in seconds (must be less than the Certificate Issuer default TTL). Ignored for Let&#39;s Encrypt public CA issuers, which always use the CA default lifetime (about 90 days). | [optional] 
**uid_token** | **str** | The universal identity token, Required only for universal_identity authentication | [optional] 
**unconstrained** | **bool** | Do not check the certificate against the policy of the issuer, in classic-key signing mode | [optional] 
**uri_sans** | **str** | The URI Subject Alternative Names to be included in the PKI certificate (in a comma-separated list) | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


