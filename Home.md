Welcome to the World-Bank-API wiki!


This c# code project aims to demonstrate data available from World Bank API like GDP information can be directly used in your application with no need to store information on any media.

It utilises JSON format, web request is made programattically and response is read via stream reader into memory variable of string type. This String is deserialised using Newton Soft library. 

C# code in App_code contains classes for JSON Array and Objects to load data into List.

Gridview uses above list collection as source. This list is also filtered, reverse sorted and only top x items bound to grid.

Demo section on the first page shows this list on click of button. User is expected to change number of top countries i  text box and then click button.

Click of button call asyncronous onclick method. This allows to free up resources on current thread. Await keyword on stream helps thread to run asyncronously while data transfers from world bank api to your site. 

Code is simple to understand and can be used in other types of c# project templates. 