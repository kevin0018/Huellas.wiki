# 🆕 POST OWNER

---

**Method:** `POST`  
**Path:** `/owner`  
**Operation:** `CreateOwner`

---

## 📤 Request Body

| Attribute  | Data Type | Cardinality | Description  |
|------------|-----------|-------------|--------------|
| name       | string    | 1           | Username     |
| last_name  | string    | 1           | Lastname     |
| email      | string    | 1           | Email        |

---

## 📥 Response Body

### 201 - Created  
Same as [ViewOwner](https://github.com/kevin0018/Huellas/wiki/ViewOwner) response.

### 400 - Bad Request

| Rationale              | Error Code         |
|------------------------|--------------------|
| Missing required field  | `required`         |
| Invalid property type   | `type`             |
| Invalid email format    | `invalid_email`    |
| Email is duplicated     | `email_not_unique` |
