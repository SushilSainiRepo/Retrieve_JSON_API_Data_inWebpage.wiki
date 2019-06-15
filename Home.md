Welcome to the World-Bank-API wiki!


This c# code project aims to demonstrate data available from World Bank API like GDP information can be directly used in your application with no need to store information on any media.

It uses JSON format, web request is made dynamically and response is read via stream reader into memory variable of string type. This String is de-serialized using Newton Soft library. 

C# code in App_code contains classes for JSON Array and Objects to load data into List.

Gridview uses above list collection as source. This list is also filtered, reverse sorted and only top x items bound to grid.

Demo section on the first page shows this list on click of button. User is expected to change number of top countries in given  textbox and then click 'Here' button.

Click of button call asynchronous onclick method. This allows to free up resources on current thread. Await keyword on stream helps thread to run asynchronously while data transfers from world bank API to your site. 

Code is simple to understand and can be used in other types of c# project templates. 