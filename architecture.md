+-------------------+
|   Client/Browser  |
+---------+---------+
          |
          | HTTP Request
          v
+-------------------+
|    Frontend (UI)  |
|   (React/HTML)    |
+---------+---------+
          |
          | API Call
          v
+-------------------+
|   Backend Server  |
|  (Node.js/Express)|
+---------+---------+
          |
          | Query
          v
+-------------------+
|     Database      |
|     (MongoDB)     |
+-------------------+
          ^
          | Data Response
+---------+---------+
|   Backend Server  |
+---------+---------+
          |
          | JSON Response
          v
+-------------------+
|    Frontend (UI)  |
+-------------------+
          |
          | Rendered Output
          v
+-------------------+
|   Client/Browser  |
+-------------------+