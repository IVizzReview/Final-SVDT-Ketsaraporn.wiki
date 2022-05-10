#Feature ค้นหาหลักสูตร | ปริญญาเอก

## UserFlow
> ผู้ใช้งานหลักคือ นักศึกษาที่ต้องการเรียนต่อระดับปริญญาเอก

โดยมีขั้นตอนดังนี้
1. นักศึกษาเข้าไปหน้า Addmission pdb Page
2. นักศึกษาทำการค้นหาหลักสูตรที่ต้องการ
3. นักศึกษาได้รับผลลัพธ์การค้นหา

***

หน้า Addmission pdb Page
> เป็นหน้าสำหรับการค้นหาหลักสูตรสำหรับระดับปริญญาเอก
จะมีช่องให้ค้นหาโดยสามารถค้นหาได้จาก
* คณะ
* รอบรับสมัคร
* โครงการ
* ค้นหาหลักสูตร ไทย/ นานาชาติ

***

## Acceptance Test
| Case No | Case Name | Case Decription | Input | Expected Result | Test Result |
| :-----------: | :-----------: | :-----------: | :-----------: | :-----------: | :-----------: |
| 1 | ค้นหาหลักสูตรจากชื่อคณะ | ค้นหาจาหชื่อคณะ | { tags: "เทคโนโลยีสารสนเทศ"} | { data: [ {id: 1}] } | แสดงรายการหลักสูตร |

***


## Technical
### Frontend
พัฒนาโดย Vue.js และ Bootstrap
### Backend
พัฒนาโดย Node.js และ express

### Search Curriculum Page

### Search Curriculum Api
> ใช้สำหรับค้นหาหลักสูตรระดับปริญญาตรี
* EndPoint = /search-c-pdb
* Port = 9004
* Request = get
* Parameter = Filter ที่รับเข้ามา
* Response = JSON Array[Object]
* Status Message =
  * 200 OK
  * 400 Bad Request: หากไม่ได้รับ Parameter ที่ถูกต้อง
  * 404 Not Found: หากไม่มีผลลัพธ์การค้นหา
  * 500 Internal Server Error: หาก Server backend เกิดข้อผิดพลาด

***

## Database
### Data Structure  
| Attributes | Datatype |
| ------------- | ------------- |
| ID | String (Auto generate) |
| name | String |
| description| String |
| plan| String |
| time| String |
| tags | Array[String] |
