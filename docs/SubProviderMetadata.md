

# SubProviderMetadata

Information about a sub-provider.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**id** | **String** | The ID of the sub-provider.              This cannot be used as a standalone Provider ID when creating a Session. It must be passed in via the Provider-specific input. |  |
|**name** | **String** | The name of the sub-provider |  |
|**subtext** | **String** | The Provider&#39;s subtext recommended to be shown next to the name.              This is flavor text, not a full, human-readable description of the provider. |  |
|**appLogoUrl** | **URI** | The URL of the sub-provider&#39;s app logo. The filename extension identifies the image format. |  [readonly] |
|**lightLogoUrl** | **URI** | The URL of the sub-provider&#39;s logo for light surfaces. The filename extension identifies the image format. |  [readonly] |
|**darkLogoUrl** | **URI** | The URL of the sub-provider&#39;s logo for dark surfaces. The filename extension identifies the image format. |  [readonly] |



