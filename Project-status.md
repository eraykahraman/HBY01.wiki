## User Requirements

| ID    | Requirement Description |
|-------|--------------------------|
| 1.1   | Application will include user roles: `Module_Owner`, `Netcom_Engineer`, and `Generic_User`. |
| 1.2   | Application will support offline features accessible to all users who install the app. |

---

## Non-Logged-in User Requirements

### Import DBC Files

| ID      | Requirement Description |
|---------|--------------------------|
| 2.1.1   | An "Import DBC" button will allow users to import DBC files. |
| 2.1.2   | Users can import up to 10 DBC files. |

### View DBC Files

| ID      | Requirement Description |
|---------|--------------------------|
| 2.2.1   | Display DBC file content hierarchically: network → node → message → signal. |
| 2.2.2   | Nodes will show RX/TX messages and signals. |
| 2.2.3   | Message and signal routing between multiple DBC files (busses) will be viewable. |

### Edit DBC Files

| ID      | Requirement Description |
|---------|--------------------------|
| 2.3.1   | Users can add, delete, and edit nodes, messages, and signals. |
| 2.3.2   | Creation of node/message/signal requires all necessary attributes. |
| 2.3.3   | Notify users if edit fails due to missing attributes, exceeded message length, etc. |
| 2.3.4   | Users can apply the same edit across multiple DBCs (cross-bus message updates). |

### Statistics

| ID      | Requirement Description |
|---------|--------------------------|
| 2.4.1   | App will calculate bus load. |
| 2.4.2   | App will compare DBC files (all elements) and highlight differences. |
| 2.4.3   | Show differences in messages across busses; enforce consistency if routed via gateway. |

### Export

| ID      | Requirement Description |
|---------|--------------------------|
| 2.5.1   | Users can export edited DBC files. |
| 2.5.2   | Users can export original DBC files. |

---

## Logged-in User Requirements

### Import DBC Files

| ID      | Requirement Description |
|---------|--------------------------|
| 3.1.1   | DBC files will be imported under defined Vehicle Programs. |
| 3.1.2   | Vehicle Programs will contain all associated CAN busses. |
| 3.1.3   | Logged-in users can import all DBCs of a vehicle program. |

### View DBC Files

| ID      | Requirement Description |
|---------|--------------------------|
| 3.2.1   | Show hierarchical DBC content: network → node → message → signal. |
| 3.2.2   | Nodes include RX/TX messages and signals. |
| 3.2.3   | Routing visibility of messages/signals between DBCs (busses). |

### Edit DBC Files

| ID      | Requirement Description |
|---------|--------------------------|
| 3.3.1   | `Module_Owner` can create edit requests for their owned nodes. |
| 3.3.2   | Edit requests are reviewed and approved by `Netcom_Engineer`. |
| 3.3.3   | Edited DBCs can be exported, but database (SQL) is only updated after approval. |

### Statistics

| ID      | Requirement Description |
|---------|--------------------------|
| 3.4.1   | All statistics functionalities are available to logged-in users. |

### Export DBC Files

| ID      | Requirement Description |
|---------|--------------------------|
| 3.5.1   | Users can export DBC files. |
| 3.5.2   | Users can export edited DBC files. |
