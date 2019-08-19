High Level Sections:

The High Level Sections that we have are the actors, which are the customers and shop owners, as well as the Lamp SQL databases. The Shop owner has access to everything a customer would as well as the extra Admin privileges for their shop such as adding new items and inventory management. Shop owners and customers interact with the database but only the Shop owner of the shop is able to update the database and post to it. LAMP SQL database interacts with the login, items, materials and order status services.

Development View:

The Diagram is a UML component diagram describing the different components of our system. The Android UI component also interacts with the login, Items, Materials and Order Status Services which in turn interact with the SQL database component.
![component](https://user-images.githubusercontent.com/47978328/63263336-97d26680-c288-11e9-80c4-5c111508a996.PNG)

Physical View:

The Diagram is a Deployment Diagram shows the devices used in the system we have created. It refers to the way in which the data (Android) is physically stored and processed in the SQL database.
![Deployment](https://user-images.githubusercontent.com/47978328/63263340-9acd5700-c288-11e9-8d7a-64f3b30543b5.PNG)

Process View:

The Diagram is an Activity Diagram. It explains the system processes and how they communicate with each other. It shows message flow from one activity to another.
![Activity](https://user-images.githubusercontent.com/47978328/63263330-93a64900-c288-11e9-9aa5-8d1f48ae80ff.PNG)