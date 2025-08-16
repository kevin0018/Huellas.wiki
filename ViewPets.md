# GET MY PETS

| **Method**    | GET          |
|---------------|--------------|
| **Path**      | /my-pets     |
| **Full Path** | GET /my-pets |

---

## 📥 Response Body

| **Attribute** | **Data Type** | **Cardinality** | **Description**         |
|---------------|---------------|----------------|-------------------------|
| pets          | Pet[]         | 1              | Array of user pets      |

### 🐾 Pet Object

| **Attribute**         | **Data Type** | **Cardinality** | **Description**         |
|-----------------------|---------------|----------------|-------------------------|
| id                    | number        | 1              | Pet ID                  |
| name                  | string        | 1              | Pet name                |
| race                  | string        | 1              | Pet race                |
| type                  | string enum   | 1              | Pet type (see Pet Type) |
| email                 | string        | 1              | Owner email             |
| owner_id              | number        | 1              | ID of the owner         |
| birth_date            | date          | 1              | Date of birth           |
| size                  | string enum   | 1              | Pet size (see Pet Size) |
| microchip_code        | string        | 1              | Microchip code          |
| sex                   | string enum   | 1              | Pet sex (see Pet Sex)   |
| has_passport          | boolean       | 1              | Pet has passport        |
| country_of_origin     | string        | 0…1            | Country of origin       |
| passport_number       | string        | 0…1            | Passport number         |
| notes                 | text          | 0…1            | Additional notes        |

### 🐾  Pet Type 

| **Enum** |
|----------|
| CAT|
| DOG |
| FERRET |


### 📏  Pet Size

| **Enum** |
|----------|
| SMALL |
| MEDIUM |
| LARGW |

### ⚥  Pet Sex

| **Enum** |
|----------|
| FEMALE|
| MALE |

---

## ✅ Responses

### * 200 - OK

#### Example Response
```json
{
  "pets": [
    {
      "id": 12,
      "name": "Luna",
      "race": "Golden Retriever",
      "type": "DOG",
      "email": "owner@example.com",
      "owner_id": 5,
      "birth_date": "2020-04-15",
      "size": "LARGE",
      "microchip_code": "MC123456789",
      "sex": "FEMALE",
      "has_passport": true,
      "country_of_origin": "Spain",
      "passport_number": "ES987654321",
      "notes": "Very friendly and playful"
    }
  ]
}
```
