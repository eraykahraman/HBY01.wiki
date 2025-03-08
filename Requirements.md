

#  Message list management and analytics framework for modules communicating over CAN-bus 

## 1. User requirements
### 1.1 Application will include user roles as Module_Owner, Netcom_Engineer, and Generic_User
### 1.2 Application will support offline features that are available for all users, any one installed the app can use those offline features.

## 2. Requirements NonLogged in
### 2.1 Import DBC files
### 2.1.1 There will be a import DBC button which enables user to import dbc files
### 2.1.2 Users will be able to import up to 10 dbc files 

### 2.2 View DBC Files
### 2.2.1 DBC file content will be displayed to user in a hierarchical manner, network,node,message,signal will be shown 
### 2.2.2 Nodes will include RX TX messages,signals
### 2.2.3 If more than one DBC imported users will be able to see routing of messages & signals between DBC's ( busses )

### 2.3 Edit DBC files
### 2.3.1 Users will be able to add,delete & edit nodes, messages and signals 
### 2.3.2 Users will be mandated to create a node,message and signal with all required attributes
### 2.3.3 Users will be notified if edit operation fails due to incorrect edit request ( missing attributes, exceed message length etc...)
### 2.3.4 Users will be able to extend their edit operation, so that if a message updated in a dbc, same message can be updated in other dbc files that are imported.

### 2.4 Statistics
### App will calculate bus load for users.
### App will be able to compare dbc files in terms of all dbc elements so that users can see differences of different versions of a dbc file.
### App will show users differences of dbc files in different busses as well so that if a message updated in a bus, same message must be updated in other bus if transmitted there by gateway.

### 2.5 Export
### 2.5.1 Users will be able to export edited DBC files
### 2.5.2 Users will be able to export DBC files

## 3 Requirements Logged in

### 3.1 Import DBC Files
### 3.1.1 DBC files will be stored under Vehicle Programs
### 3.1.2 Programs will contain all related CAN busses.
### 3.1.1 Logged in users can import all DBC's of the vehicle program.

### 3.2 View DBC files
### 3.2.1 DBC file content will be displayed to user in a hierarchical manner, network,node,message,signal will be shown 
### 3.2.2 Nodes will include RX TX messages,signals
### 3.2.3 If more than one DBC imported users will be able to see routing of messages & signals between DBC's ( busses )


### 3.3 Edit DBC Files
### 3.3.1 Module Owner role can create a edit request for the node that are owned by them.
### 3.3.2 Edit request will be sent to Netcom Engineer
### 3.3.3 Module owners can export edited DBC but sql only updated when Netcom engineer approves the request.

### 3.4Statistics
### 3.4.1 All statistics features will be available for logged in users

### 3.5 Export DBC files
### 3.5.1 Users can export DBC files 
### 3.5.2 Users can export edited DBC files.









 



