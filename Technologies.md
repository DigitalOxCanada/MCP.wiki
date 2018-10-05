# Tech
This solution uses MongoDB 4.  The majority of the projects are developed in C# .Net Core 2.

1. To get started install MongoDB 4 and start it.
2. Setup a shared folder and make sure its accessible through as an UNC path. ie. \\myserver\myshare
3. Run the DropWatcher with the arg -p and the path to your drop shared folder.
4. Run the CheckConnection Agent which will cause a fail and save the results in a json file on the shared folder.

The DropWatcher will have imported the json file into the MongoDB database 'mcp' into the collection 'packages'.

