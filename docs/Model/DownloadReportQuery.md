# DownloadReportQuery

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** | The ID of the download to report. Required. |
**reason** | [**\TorBox\Sdk\Model\DownloadReportReason**](DownloadReportReason.md) | Why the download is reported, one of &#x60;not_working&#x60;, &#x60;malware&#x60;, &#x60;copyright&#x60;, &#x60;slow_download&#x60;, &#x60;illicit_content&#x60; or &#x60;missing_files&#x60;. Required. |
**comment** | **string** | More detail about the problem, at most 500 characters. Accented letters are reduced to their base letter and other characters outside plain ASCII are removed. Optional. | [optional]
**type** | [**\TorBox\Sdk\Model\DownloadReportType**](DownloadReportType.md) | The download&#39;s type, &#x60;torrent&#x60;, &#x60;usenet&#x60; or &#x60;webdl&#x60;. Required. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
