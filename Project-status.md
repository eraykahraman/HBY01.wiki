| **ID**   | **Requirement Type**         | **Requirement Description** |
|----------|------------------------------|------------------------------|
| 1.1      | User Requirement              | Application will include user roles: `Module_Owner`, `Netcom_Engineer`, and `Generic_User`. |
| 1.2      | User Requirement              | Application will support offline features accessible to all users who install the app. |
| 2.1.1    | Non-Logged-in - Import        | An "Import DBC" button will allow users to import DBC files. |
| 2.1.2    | Non-Logged-in - Import        | Users can import up to 10 DBC files. |
| 2.2.1    | Non-Logged-in - View          | Display DBC file content hierarchically: network → node → message → signal. |
| 2.2.2    | Non-Logged-in - View          | Nodes will show RX/TX messages and signals. |
| 2.2.3    | Non-Logged-in - View          | Message and signal routing between multiple DBC files (busses) will be viewable. |
| 2.3.1    | Non-Logged-in - Edit          | Users can add, delete, and edit nodes, messages, and signals. |
| 2.3.2    | Non-Logged-in - Edit          | Creation of node/message/signal requires all necessary attributes. |
| 2.3.3    | Non-Logged-in - Edit          | Notify users if edit fails due to missing attributes, exceeded message length, etc. |
| 2.3.4    | Non-Logged-in - Edit          | Users can apply the same edit across multiple DBCs (cross-bus message updates). |
| 2.4.1    | Non-Logged-in - Statistics    | App will calculate bus load. |
| 2.4.2    | Non-Logged-in - Statistics    | App will compare DBC files (all elements) and highlight differences. |
| 2.4.3    | Non-Logged-in - Statistics    | Show differences in messages across busses; enforce consistency if routed via gateway. |
| 2.5.1    | Non-Logged-in - Export        | Users can export edited DBC files. |
| 2.5.2    | Non-Logged-in - Export        | Users can export original DBC files. |
| 3.1.1    | Logged-in - Import            | DBC files will be imported under defined Vehicle Programs. |
| 3.1.2    | Logged-in - Import            | Vehicle Programs will contain all associated CAN busses. |
| 3.1.3    | Logged-in - Import            | Logged-in users can import all DBCs of a vehicle program. |
| 3.2.1    | Logged-in - View              | Show hierarchical DBC content: network → node → message → signal. |
| 3.2.2    | Logged-in - View              | Nodes include RX/TX messages and signals. |
| 3.2.3    | Logged-in - View              | Routing visibility of messages/signals between DBCs (busses). |
| 3.3.1    | Logged-in - Edit              | `Module_Owner` can create edit requests for their owned nodes. |
| 3.3.2    | Logged-in - Edit              | Edit requests are reviewed and approved by `Netcom_Engineer`. |
| 3.3.3    | Logged-in - Edit              | Edited DBCs can be exported, but database (SQL) is only updated after approval. |
| 3.4.1    | Logged-in - Statistics        | All statistics functionalities are available to logged-in users. |
| 3.5.1    | Logged-in - Export            | Users can export DBC files. |
| 3.5.2    | Logged-in - Export            | Users can export edited DBC files. |