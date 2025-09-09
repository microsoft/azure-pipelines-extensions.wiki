After you have merged your PR to master, navigate to this pipeline: [Release Management - Extension Publish](https://dev.azure.com/mseng/AzureDevOps/_build?definitionId=21050). 

1. Select the extension you want to publish from the dropdown.
2. Run the pipeline

<img width="459" height="478" alt="image" src="https://github.com/user-attachments/assets/b5b8df60-c9dd-4973-b861-423fb20dd3f8" />

There is initiative to extend the release pipeline with automated tests for each extension in order to verify a new version of an extension before publishing it to Marketplace. At the moment, not all extensions are covered by CI tests, and you should use **Skip CI testing** option only if the extension you want to publish is not covered with CI tests.

## More information

Source yaml code of the pipeline located here: [.pipelines/1es-migration/azure-pipelines.yml](https://github.com/microsoft/azure-pipelines-extensions/blob/676ddfdeda7112c8e24a61af190ee1191b78371b/.pipelines/1es-migration/azure-pipelines.yml)

More information about the 1ES pipeline configuration:
https://dev.azure.com/mseng/AzureDevOps/_wiki/wikis/AzureDevOps.wiki/49785/RM-Extensions-on-1ES-build-system