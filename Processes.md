> Note: This page is not official documentation

## GET /processes
Get all currently running processes

**Response JSON Array of Objects:**
```
process_id (string) – Identifier of process
```

**Status Codes:**
```
200 OK – Processes returned successfully
```

#### Example response
```
HTTP/1.1 200 OK
Content-Type: application/json

[
    {"process_id": 12345},
    {"process_id": 12346},
    {"process_id": 12347},
]
```

## POST /pyblish/v0.1/processes
Process instance with plug-in

**Parameters:**	

- instance (string) – Instance to process
- plugin (string) – Plug-in used for processing

**Response JSON Object:**
 	
- process_id (string) – Unique id of process
- _next (string) – Link to where id may be used to query about process

**Status Codes:**

- 201 Created – Process was successfully created
- 400 Bad Request – Missing argument(s)