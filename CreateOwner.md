# 📌 Endpoints Documentation - OWNER

---

## 🔍 GET OWNER

**Method:** `GET`  
**Path:** `/owner/:id`  
**Operation:** `GetOwner`

---

### 📥 Response

| Attribute  | Data Type | Card. | Description                        |
|------------|-----------|-------|----------------------------------|
| id         | number    | 1     | Auto-generated user ID            |
| name       | string    | 1     | User's first name                 |
| last_name  | string    | 1     | User's last name                  |
| email      | string    | 1     | Email address                    |
| type       | string    | 1     | `owner`                          |

---

### 💻 Example

```json
{
  "id": 1,
  "name": "Pedro",
  "last_name": "Pascal",
  "email": "pedro.pascal@gmail.com",
  "type": "OWNER"
}
```
---

### 📡 Possible Responses

| Code | Meaning           |
|------|-------------------|
| 200  | OK                |
| 404  | OWNER NOT FOUND   |
