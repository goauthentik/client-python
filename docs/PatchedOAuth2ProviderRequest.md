# PatchedOAuth2ProviderRequest

OAuth2Provider Serializer

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | [optional] 
**authentication_flow** | **UUID** | Flow used for authentication when the associated application is accessed by an un-authenticated user. | [optional] 
**authorization_flow** | **UUID** | Flow used when authorizing this provider. | [optional] 
**invalidation_flow** | **UUID** | Flow used ending the session from a provider. | [optional] 
**property_mappings** | **List[UUID]** |  | [optional] 
**client_type** | [**ClientTypeEnum**](ClientTypeEnum.md) | Confidential clients are capable of maintaining the confidentiality of their credentials. Public clients are incapable | [optional] 
**grant_types** | [**List[GrantTypeEnum]**](GrantTypeEnum.md) |  | [optional] 
**client_id** | **str** |  | [optional] 
**client_secret** | **str** |  | [optional] 
**access_code_validity** | **str** | Access codes not valid on or after current time + this value (Format: hours&#x3D;1;minutes&#x3D;2;seconds&#x3D;3). | [optional] 
**access_token_validity** | **str** | Tokens not valid on or after current time + this value (Format: hours&#x3D;1;minutes&#x3D;2;seconds&#x3D;3). | [optional] 
**refresh_token_validity** | **str** | Tokens not valid on or after current time + this value (Format: hours&#x3D;1;minutes&#x3D;2;seconds&#x3D;3). | [optional] 
**refresh_token_threshold** | **str** | When refreshing a token, if the refresh token is valid for less than this duration, it will be renewed. When set to seconds&#x3D;0, token will always be renewed. (Format: hours&#x3D;1;minutes&#x3D;2;seconds&#x3D;3). | [optional] 
**refresh_token_revoke_family_on_reuse** | **bool** | When a refresh token which has already been rotated is used again, revoke all refresh and access tokens issued from the same authorization. Reuse indicates that the token may have been stolen. | [optional] 
**refresh_token_reuse_grace_period** | **str** | Allow the most recently rotated refresh token to be used again for this duration without revoking its family, for clients which retry or send concurrent refresh requests. Only applies when revoking the family on reuse is enabled. (Format: hours&#x3D;1;minutes&#x3D;2;seconds&#x3D;3). | [optional] 
**include_claims_in_id_token** | **bool** | Include User claims from scopes in the id_token, for applications that don&#39;t access the userinfo endpoint. | [optional] 
**signing_key** | **UUID** | Key used to sign the tokens. | [optional] 
**encryption_key** | **UUID** | Key used to encrypt the tokens. When set, tokens will be encrypted and returned as JWEs. | [optional] 
**redirect_uris** | [**List[RedirectURIRequest]**](RedirectURIRequest.md) |  | [optional] 
**logout_uri** | **str** |  | [optional] 
**logout_method** | [**OAuth2ProviderLogoutMethodEnum**](OAuth2ProviderLogoutMethodEnum.md) | Backchannel logs out with server to server calls. Frontchannel uses iframes in your browser | [optional] 
**sub_mode** | [**SubModeEnum**](SubModeEnum.md) | Configure what data should be used as unique User Identifier. For most cases, the default should be fine. | [optional] 
**issuer_mode** | [**IssuerModeEnum**](IssuerModeEnum.md) | Configure how the issuer field of the ID Token should be filled. | [optional] 
**jwt_federation_sources** | **List[UUID]** |  | [optional] 
**jwt_federation_providers** | **List[int]** |  | [optional] 

## Example

```python
from authentik_client.models.patched_o_auth2_provider_request import PatchedOAuth2ProviderRequest

# TODO update the JSON string below
json = "{}"
# create an instance of PatchedOAuth2ProviderRequest from a JSON string
patched_o_auth2_provider_request_instance = PatchedOAuth2ProviderRequest.from_json(json)
# print the JSON string representation of the object
print(PatchedOAuth2ProviderRequest.to_json())

# convert the object into a dict
patched_o_auth2_provider_request_dict = patched_o_auth2_provider_request_instance.to_dict()
# create an instance of PatchedOAuth2ProviderRequest from a dict
patched_o_auth2_provider_request_from_dict = PatchedOAuth2ProviderRequest.from_dict(patched_o_auth2_provider_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


