# Welcome to the Azure Table Browser wiki!

### Introduction:

This tool came in to existence as I was looking for a fast and elegant tool to query entities from azure Storage Tables. Here is a [run-down list](http://blogs.msdn.com/b/windowsazurestorage/archive/2014/03/11/windows-azure-storage-explorers-2014.aspx) of such tools, if you wish to take a look. Currently `Azure Table Browser`, as name suggests supports querying data from Storage Tables. Implementing a CRUD editor for Table, Blob, Queue is still a project in pipeline.


### How to use the Tool?

- Once you have downloaded the code, fire open VS, compile and you are ready to go. For convenience sake, I have uploaded ready to use binaries as Binaries.zip
- To use the tool with developer storage, open `azure storage emulator` first
- Choose the checkbox `Developer Account` at the top left and click `Load`. It loads all the tables available on the account
- To use it with a production account, uncheck `Developer Account`, enter the account name and key, click on `Load`
- Filter through the tables and choose the one needed and click `Server Query`
- `Count` lets you choose max number of rows to query from the table
- Enter an `ODATA` query to filter entities on the server. Here is a guide on [writing queries](http://msdn.microsoft.com/en-us/library/windowsazure/ff683669.aspx) for azure Storage Table
- Further, you can filter and aggregate data on the client side using plain LINQ query. Click on the `?` above the query textbox to get more info on this. [TextToLinq.cs](https://github.com/amithegde/AzureTableBrowser/blob/master/src/AzureTableBrowser/AzureTableBrowser/Helpers/TextToLinq.cs) is does the heavy lifting of parsing string to linq query and executing it on the data.
- Empty the LINQ query textbox and click `LINQ Query` button again to reload the same data retrieved from server
- Keep an eye at the left bottom to see how much time the query took and how many rows loaded
- Right click on the grid after loading data to download it as CSV

### TODO
- changing all I/O bound calls to async
- Intellisense for writing query

### Issues
- Azure Storage Library doesn't support querying from older versions of Azure Storage Emulator. This uses `WindowsAzure.Storage.4.3.0`. So if you see no result, changing the version of Storage Library will fix it.