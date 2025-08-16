# DELETE OWNER

| **Method**    | DELETE       |
|---------------|--------------|
| **Path**      | /owner       |
| **Full Path** | DELETE /owner|

---

## ✅ Responses

### * 204 - No Content

The owner was successfully deleted.

## ⚠️ Error Responses

### * 400 - Bad Request

| **Rationale**                         | **Error Code**       |
|---------------------------------------|--------------------|
| Forbidden                              | forbidden          |
| Owner with associated pets cannot be deleted | associated_pets   |

### * 404 - Not Found
Owner not found.