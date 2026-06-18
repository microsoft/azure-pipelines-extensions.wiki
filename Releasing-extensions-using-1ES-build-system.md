After you have merged your PR to master, navigate to this pipeline: [Release Management - Extension Publish](https://dev.azure.com/mseng/AzureDevOps/_build?definitionId=21050). 

1. Select the extension you want to publish from the dropdown.
2. Run the pipeline

<img width="468" height="483" alt="image" src="https://github.com/user-attachments/assets/86876a83-dd21-4809-afab-1a5eaffac373" />

Since validation of introduced changes is done in two steps:
1. [PR check release pipeline](https://mseng.visualstudio.com/AzureDevOps/_build?definitionId=22302&_a=summary) is checking modified files in PR and uploading test/private version of extension to Marketplace, which is based on PR changes. After that, we run CI tests to check whether introduced changes are valid and don't introduce any regression
2. Once PR is merged and we want to publish public version of extension we need to run this pipeline (aka [PROD release pipeline](https://mseng.visualstudio.com/AzureDevOps/_build?definitionId=21050)). However, test/private extension is already published from step 1 and we can skip that. Actually, even if we try such action will fail. Therefore, you should select **'Skip test extension publishing'** option while running the pipeline.

## More information

Source yaml code of the pipeline located here: [.pipelines/1es-migration/azure-pipelines.yml](https://github.com/microsoft/azure-pipelines-extensions/blob/676ddfdeda7112c8e24a61af190ee1191b78371b/.pipelines/1es-migration/azure-pipelines.yml)

More information about the 1ES pipeline configuration:
https://dev.azure.com/mseng/AzureDevOps/_wiki/wikis/AzureDevOps.wiki/49785/RM-Extensions-on-1ES-build-system