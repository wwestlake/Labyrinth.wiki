# Manual Test Procedure for PluginController

Below are the API endpoints and corresponding sample requests for testing the `PluginController`. You can use tools like **Postman**, **cURL**, or your favorite HTTP client.

## Endpoints

### 1. Retrieve All Plugins
<<CODE>>
GET /api/plugin/plugins
<<END CODE>>

**cURL Example:**
<<CODE>>
curl -X GET http://localhost:5000/api/plugin/plugins
<<END CODE>>

---

### 2. Retrieve Plugin by ID
<<CODE>>
GET /api/plugin/plugins/{id}
<<END CODE>>

**cURL Example:**
<<CODE>>
curl -X GET http://localhost:5000/api/plugin/plugins/{plugin_id}
<<END CODE>>

---

### 3. Create a Plugin
<<CODE>>
POST /api/plugin/plugins
<<END CODE>>

**Sample JSON Body:**
<<CODE>>
{
  "name": "Test Plugin",
  "description": "This is a test plugin",
  "version": "1.0.0",
  "userId": "admin"
}
<<END CODE>>

**cURL Example:**
<<CODE>>
curl -X POST http://localhost:5000/api/plugin/plugins -H "Content-Type: application/json" -d '{"name":"Test Plugin","description":"This is a test plugin","version":"1.0.0","userId":"admin"}'
<<END CODE>>

---

### 4. Update a Plugin
<<CODE>>
PUT /api/plugin/plugins/{id}
<<END CODE>>

**Sample JSON Body:**
<<CODE>>
{
  "name": "Updated Plugin",
  "description": "This is an updated test plugin",
  "version": "1.0.1",
  "userId": "admin"
}
<<END CODE>>

**cURL Example:**
<<CODE>>
curl -X PUT http://localhost:5000/api/plugin/plugins/{plugin_id} -H "Content-Type: application/json" -d '{"name":"Updated Plugin","description":"This is an updated test plugin","version":"1.0.1","userId":"admin"}'
<<END CODE>>

---

### 5. Delete a Plugin
<<CODE>>
DELETE /api/plugin/plugins/{id}
<<END CODE>>

**cURL Example:**
<<CODE>>
curl -X DELETE http://localhost:5000/api/plugin/plugins/{plugin_id}
<<END CODE>>

---

### 6. Retrieve All Code Stores
<<CODE>>
GET /api/plugin/codeStores
<<END CODE>>

**cURL Example:**
<<CODE>>
curl -X GET http://localhost:5000/api/plugin/codeStores
<<END CODE>>

---

### 7. Retrieve Code Store by ID
<<CODE>>
GET /api/plugin/codeStores/{id}
<<END CODE>>

**cURL Example:**
<<CODE>>
curl -X GET http://localhost:5000/api/plugin/codeStores/{code_store_id}
<<END CODE>>

---

### 8. Create a Code Store
<<CODE>>
POST /api/plugin/codeStores
<<END CODE>>

**Sample JSON Body:**
<<CODE>>
{
  "name": "Test Code Store",
  "description": "This is a test code store",
  "userId": "admin",
  "codeFiles": [
    { "name": "Main.fs", "code": "let x = 10" }
  ]
}
<<END CODE>>

**cURL Example:**
<<CODE>>
curl -X POST http://localhost:5000/api/plugin/codeStores -H "Content-Type: application/json" -d '{"name":"Test Code Store","description":"This is a test code store","userId":"admin","codeFiles":[{"name":"Main.fs","code":"let x = 10"}]}'
<<END CODE>>

---

### 9. Update a Code Store
<<CODE>>
PUT /api/plugin/codeStores/{id}
<<END CODE>>

**Sample JSON Body:**
<<CODE>>
{
  "name": "Updated Code Store",
  "description": "This is an updated test code store",
  "userId": "admin",
  "codeFiles": [
    { "name": "Main.fs", "code": "let x = 20" }
  ]
}
<<END CODE>>

**cURL Example:**
<<CODE>>
curl -X PUT http://localhost:5000/api/plugin/codeStores/{code_store_id} -H "Content-Type: application/json" -d '{"name":"Updated Code Store","description":"This is an updated test code store","userId":"admin","codeFiles":[{"name":"Main.fs","code":"let x = 20"}]}'
<<END CODE>>

---

### 10. Delete a Code Store
<<CODE>>
DELETE /api/plugin/codeStores/{id}
<<END CODE>>

**cURL Example:**
<<CODE>>
curl -X DELETE http://localhost:5000/api/plugin/codeStores/{code_store_id}
<<END CODE>>

---

### 11. Compile a Code Store
<<CODE>>
POST /api/plugin/codeStores/{id}/compile
<<END CODE>>

**cURL Example:**
<<CODE>>
curl -X POST http://localhost:5000/api/plugin/codeStores/{code_store_id}/compile
<<END CODE>>
