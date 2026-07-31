# lab05 — Coffee Menu Service

REST API สำหรับจัดการเมนูกาแฟ (เพิ่ม / ดู / แก้ไข / ลบ) พัฒนาด้วย **Spring Boot 3.x** และ **Java 17+**
เก็บข้อมูลใน memory (`List<Coffee>`) — ยังไม่มีฐานข้อมูล

โปรเจกต์นี้เป็นส่วนหนึ่งของรายวิชา **CP353002 — Principles of Software Design and Development**
โจทย์: [Assignment — My First REST API "Coffee Menu Service"](https://github.com/kriangkraiii/Lab05_Spring_Been_Scope)

---

## โครงสร้างโปรเจกต์ (Layered Design)

```
src/main/java/.../lab05/
├── model/
│   └── Coffee.java           # id, name, price
├── service/
│   └── CoffeeService.java    # เก็บ logic + List<Coffee> ใน memory
└── controller/
    └── CoffeeController.java # รับ HTTP request แล้วเรียก Service
```

## ความต้องการของระบบ (Prerequisites)

- Java 17 หรือสูงกว่า
- Maven 3.6+ (หรือใช้ Maven Wrapper `./mvnw` ที่แนบมากับโปรเจกต์)

ตรวจสอบเวอร์ชันก่อนรัน:

```bash
java -version
mvn -version
```

## วิธีรันโปรเจกต์

โคลนโปรเจกต์แล้วเข้าไปในโฟลเดอร์:

```bash
git clone https://github.com/<your-username>/lab05.git
cd lab05
```

รันด้วย Maven:

```bash
mvn spring-boot:run
```

หรือถ้ามี Maven Wrapper:

```bash
./mvnw spring-boot:run
```

หรือ build เป็น jar แล้วรัน:

```bash
mvn clean package
java -jar target/lab05-0.0.1-SNAPSHOT.jar
```

เมื่อรันสำเร็จ แอปจะพร้อมใช้งานที่ `http://localhost:8080`
เมื่อเริ่มต้น ระบบจะมีข้อมูลตัวอย่างไว้ล่วงหน้าอย่างน้อย 2 รายการ เพื่อให้ทดสอบ `GET` ได้ทันที

## Endpoints

| # | Method   | Path            | คำอธิบาย                             |
|---|----------|-----------------|---------------------------------------|
| 1 | `GET`    | `/coffees`      | ดูเมนูทั้งหมด                         |
| 2 | `GET`    | `/coffees/{id}` | ดูเมนู 1 รายการตาม id                 |
| 3 | `POST`   | `/coffees`      | เพิ่มเมนูใหม่ (ส่งข้อมูลเป็น JSON)   |
| 4 | `PUT`    | `/coffees/{id}` | แก้ไขเมนูเดิมตาม id                   |
| 5 | `DELETE` | `/coffees/{id}` | ลบเมนูตาม id                          |

## ตัวอย่างการเรียก API ด้วย curl

### 1. ดูเมนูทั้งหมด

```bash
curl http://localhost:8080/coffees
```

ผลลัพธ์ที่คาดหวัง:

```json
[
  { "id": 1, "name": "Espresso", "price": 45.0 },
  { "id": 2, "name": "Latte",    "price": 55.0 }
]
```

### 2. ดูเมนูตาม id

```bash
curl http://localhost:8080/coffees/1
```

ผลลัพธ์ที่คาดหวัง:

```json
{ "id": 1, "name": "Espresso", "price": 45.0 }
```

### 3. เพิ่มเมนูใหม่ (POST)

```bash
curl -X POST http://localhost:8080/coffees \
     -H "Content-Type: application/json" \
     -d '{"name":"Cappuccino","price":60.0}'
```

ผลลัพธ์ที่คาดหวัง (201 Created หรือ 200 OK):

```json
{ "id": 3, "name": "Cappuccino", "price": 60.0 }
```

> ✅ หลังจากนี้ `GET /coffees` ต้องมี 3 รายการ

### 4. แก้ไขเมนู (PUT)

```bash
curl -X PUT http://localhost:8080/coffees/2 \
     -H "Content-Type: application/json" \
     -d '{"name":"Latte","price":50.0}'
```

ผลลัพธ์ที่คาดหวัง (200 OK):

```json
{ "id": 2, "name": "Latte", "price": 50.0 }
```

### 5. ลบเมนู (DELETE)

```bash
curl -X DELETE http://localhost:8080/coffees/3
```

ผลลัพธ์ที่คาดหวัง: `200 OK` หรือ `204 No Content`

> ✅ หลังจากนี้ `GET /coffees` ต้องเหลือ 2 รายการ

## หมายเหตุ

- ถ้า POST/PUT แล้วเจอ error `415 Unsupported Media Type` → ตรวจสอบว่าใส่ header `Content-Type: application/json` แล้วหรือยัง
- `id` ของเมนูใหม่จะถูก gen อัตโนมัติ (นับต่อจากตัวสุดท้ายใน list)
- ข้อมูลทั้งหมดเก็บอยู่ใน memory เท่านั้น หากรีสตาร์ทแอป ข้อมูลจะกลับไปเป็นค่าเริ่มต้น (2 รายการตัวอย่าง)
