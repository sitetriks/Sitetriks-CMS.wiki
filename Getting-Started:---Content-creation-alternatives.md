There are various approaches when it comes to the development of a new content in SiteTriks. The choice that one would need to make would be based on his personal developer's skill set.

### Approach 1. Dynamic Module and Dynamic View Templates - (Requires a more basic skill set.)

Further information regarding the functionalities and capabilities are discussed in SiteTriks' videos that are specific to the [dynamic modules](https://www.youtube.com/results?search_query=sitetriks+-+dynamic).

Required skills:
- Knowledge of Razor View Engine
- Basic C#
- JavaScript, HTML, CSS

All backend and database functionalities are wrapped by a generic interface. Models are not typed and tools are provided in order to read incoming data.

This approach is intended for expanding the content and/or an easy editing experience that requires basic fron-end editing knowledge.


### Approach 2. MAking use of the Dynamic Module, the Dynamic View Templates and the Endpoints.

For more information on the functionality, how to use it and a small demonstration of the capabilities of this combination, please visit the [tutorial series](https://www.youtube.com/results?search_query=sitetriks+-+dynamic).

Adding Endpoints to the mix allows developers to have basic access directly to the database, and therefore expanding the capabilities for customizing SiteTriks CMS without the need for deploying a new version of the application. 

Required skill set:
- Knowledge of Razor View Engine
- Basic C#
- Basic understanding of SQL queries. 
- AJAX request
- JavaScript, HTML, CSS

Using the Endpoint module enables you to create  APIs from within the application. The module is dynamic and changes are in effect as soon as they are created. This module allows for the creation of microservices, giving more options for development without amending the existing code. 

### Approach 3. Full Development

SiteTriks CMS is an extremely open-ended system, and new functionalities can be easily added. Development for this platform is intended to be done in modules that are self-contained and that can be switched on or off without the need for a new version of the application.

Developing modules, widgets, or adding to the core system requires a full stack of web development knowledge.

The system supports both SQL and MySql so when creating models, do keep this in mind and extend the same flexibility to your own modules. 