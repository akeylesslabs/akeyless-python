# ClmProvisionTarget

The differences from the legacy commands are the fixes of the design: --certificate-name names the certificate item (the legacy cloud object name is --cloud-certificate-name), --type is checked against the target, and the flags that do not fit the chosen mode are errors.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**assoc_id** | **str** | The association id to be deleted (relevant only with --unlink) | [optional] 
**bind_ssl_profiles** | **list[str]** | Bind the provisioned certificate to an existing client-ssl/server-ssl profile (F5 BIG-IP) | [optional] 
**certificate_arn** | **str** | The ARN of an existing imported ACM certificate to re-import into | [optional] 
**certificate_format** | **str** | The format the certificate will be provisioned with, available options: pem,pfx,jks | [optional] [default to 'pem']
**certificate_name** | **str** | The certificate to provision (the same as --name) | [optional] 
**certificate_path** | **str** | A path on the target to store the certificate pem file | [optional] 
**chain_path** | **str** | A path on the target to store the full chain pem file | [optional] 
**cloud_certificate_name** | **str** | The name of the certificate object in the cloud provider | [optional] 
**display_id** | **str** | Certificate display ID (relevant only with --reprovision) | [optional] 
**f5_save_config** | **bool** | Save the F5 running configuration after each successful provisioning | [optional] [default to False]
**f5_sync_device_group** | **str** | Sync the F5 configuration to this device group after each successful provisioning | [optional] 
**iis_binding_hostname** | **str** | The optional host name of the IIS binding | [optional] 
**iis_binding_ip_address** | **str** | Comma-separated IP addresses of the IIS bindings | [optional] 
**iis_binding_port** | **int** | The port of the IIS binding, 443 when omitted | [optional] 
**iis_create_binding** | **bool** | Create the IIS https binding if the website has none matching | [optional] [default to False]
**iis_restart_website** | **bool** | Restart the IIS website after the certificate is bound | [optional] [default to False]
**iis_website_name** | **str** | The IIS website to bind the provisioned certificate to | [optional] 
**item_id** | **int** | Certificate item ID (relevant only with --reprovision) | [optional] 
**jks_password** | **str** | JKS file password; required when certificate-format is jks | [optional] 
**json** | **bool** | Set output format to JSON | [optional] [default to False]
**k8s_namespace** | **str** |  | [optional] [default to 'default)']
**k8s_secret_name** | **str** | The name of the Kubernetes Secret (kubernetes.io/tls) to write, for a k8s target (--type k8s-secret) | [optional] 
**key_alias** | **str** | Alias the entry is stored under in the JKS file, default certificate (max 128 characters) | [optional] 
**key_vault** | **str** | The Azure Key Vault name to provision the certificate to | [optional] 
**location_scope** | **str** | The GCP Certificate Manager location | [optional] 
**name** | **str** | The certificate to provision (the same as --certificate-name) | [optional] 
**pfx_password** | **str** | PFX file password; required when certificate-format is pfx | [optional] 
**post_provision_command** | **str** | A custom command to run on the remote target after successful provisioning | [optional] 
**private_key_path** | **str** | A path on the target to store the private key | [optional] 
**project_id** | **str** | Project id of the GCP KMS (copied from associate-target; certificate provisioning does not use it) | [optional] 
**provisioning_schedule_days** | **str** | Comma-separated UTC weekdays on which the certificate is provisioned after a renewal | [optional] 
**provisioning_schedule_time** | **str** | The UTC time of day, as HH:MM, at which the certificate is provisioned | [optional] 
**purpose** | **str** | Purpose of the key in GCP KMS (copied from associate-target; certificate provisioning does not use it) | [optional] 
**reprovision** | **bool** | Provision a certificate that is already associated again, instead of linking it | [optional] [default to False]
**target_name** | **str** | The target to provision to | [optional] 
**token** | **str** | Authentication token (see &#x60;/auth&#x60; and &#x60;/configure&#x60;) | [optional] 
**type** | **str** | The type of the target, checked against the target: ssh, windows, aws, gcp, azure, f5 | [optional] 
**uid_token** | **str** | The universal identity token, Required only for universal_identity authentication | [optional] 
**unlink** | **bool** | Delete the association between the certificate and the target instead of linking it | [optional] [default to False]
**webhook_headers** | **str** | The headers of the webhook request | [optional] 
**webhook_url** | **str** | The URL to POST the certificate material to, for --type generic-webhook | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


