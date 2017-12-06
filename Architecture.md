
## Server application architecture

Server application has a multilayer architecture with loosely coupled layers, which allows easy to change the behaviors of each layer without significant changes in others. In such design, there is no big deal to change UI presentation, or to add custom behaviour to data model dictated by business-logic, or to modify access to data storage.

Project contains few modules(packages):
 - **common** - basic classes and traits extended or used in other modules
 - **configuration** - aggregate all parameters for general(Root), Roles, Companies and Silhouette services
 - **contacts** - all behaviour associated with customer contacts management
 - **identities** - behaviour for application users managements (invites, activations, etc.)
 - **profiles** - autorized users management

 Each module has similar structure shown on diagram below.

![Architecture](images/architecture.png)

