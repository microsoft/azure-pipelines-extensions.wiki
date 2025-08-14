After you've merged your RP to master, navigate to this pipeline: [Release Management - Extension Publish](https://dev.azure.com/mseng/AzureDevOps/_build?definitionId=21050). 

1. Select the extension you want to publish from the dropdown.
2. Check `Publish Extension to Marketplace`
3. Run the pipeline

<img width="537" height="618" alt="image" src="https://github.com/user-attachments/assets/079dce95-75ec-4db1-b8c7-2ae15e288e22" />

## More information

Source yaml code of the pipeline located here: [.pipelines/1es-migration/azure-pipelines.yml](https://github.com/microsoft/azure-pipelines-extensions/blob/676ddfdeda7112c8e24a61af190ee1191b78371b/.pipelines/1es-migration/azure-pipelines.yml)

More information about the 1ES pipeline configuration:
https://dev.azure.com/mseng/AzureDevOps/_wiki/wikis/AzureDevOps.wiki/49785/RM-Extensions-on-1ES-build-system