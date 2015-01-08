We are using MongoDB as our database. To help people develop, we have a publicly available testing db located at http://dev.codevine.io:27017/test. This is used by the developers as well as our continuous integration systems. 

A few things to note:

1. Its an open system, so don't expect anything to be permanent, or even stay between app runs. Always create dummy data at the start of your program to ensure that its there. 

2. Travis CI will always drop the default 'testing' collection before each build, so that collection is particularly volatile. 

3. This whole open system idea is subject to change at any time, once I sit down and figure out more about Mongo's auth methods. So use it for now, but be prepared to have it not work one day when I change it :)