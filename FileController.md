- [Delete resources](#delete-resources)


---
# Endpoints

## Delete resources
Deletes resource by URL link.

**Path**
```
POST /api/files
```

**Request params**
Parameter                         | Type    | Description
----------------------------------|---------|------------
`urls`                            | List\<String\>  | resources URL

**consumes "multipart/form-data"**


**Response**
HTTP Status Code                  | Scenario
----------------------------------|---------------------
204 No Content                    | resource deleted