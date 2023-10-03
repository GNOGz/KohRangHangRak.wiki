# แนวเกม
เป็นเกมแนว 2D platformer ที่ผู้เล่นจะต้องผจญภัยไปข้างหน้าเรื่อยๆ ฝ่าอุปสรรค์ต่างๆของเกมไปถึง boss stage กำจัดบอสเพื่อเคลียร์เกม ผู้เล่นจะเริ่มมาด้วย HP50 ถ้าลดเหลือ 0 ตาย และกลับมาเริ่มที่จุดเริ่มต้นหรือ checkpoint
![Screenshot 2023-10-03 191025](https://github.com/GNOGz/KohRangHangRak/assets/108140200/85428044-e60a-4e41-acea-14def24fda42)

***
# วิธีเล่น
## Version 1 
ใช้การควบคุมผ่านคีย์บอร์ดดังนี้
![สมาชิก](https://github.com/GNOGz/KohRangHangRak/assets/108140200/c1ff053c-0804-4f6e-95e3-1f63a3dd49d0)
## Version 2
จะให้ผู้เล่นมีบทบาทในการแสดงท่าทางในการควบคุมตัวละครดังนี้ 
* เดินไปทางขวา
![291](https://github.com/GNOGz/KohRangHangRak/assets/99389733/f4c1b310-7aea-4803-b786-e7aff422fb77)
* เดินไปทางซ้าย
![313](https://github.com/GNOGz/KohRangHangRak/assets/99389733/e0c1fa5e-fc7f-4b9a-a80a-e0b75895983d)
* กระโดด
![469](https://github.com/GNOGz/KohRangHangRak/assets/99389733/17060917-c900-40f3-8470-19aa91812636)
* โจมตี
![333](https://github.com/GNOGz/KohRangHangRak/assets/99389733/df5fe6aa-8594-4afa-9428-1df347170ac2)
* โดยการ interact กับฉากนั้นจะใช้การโจมตีแทนการกดปุ่ม z


***
# อุปสรรค์ภายในเกม
## หนามแหลม
เมื่อสัมผัสจะสูญเสีย 1 hp

![Screenshot 2023-10-03 191049](https://github.com/GNOGz/KohRangHangRak/assets/108140200/34dc0bbb-2eff-414b-a19e-21b46ac32570)

## ปลวก
สามารถโจมตีได้ เมื่อตายจะได้รับ score 300 แต้มและมอนเตอร์จะไม่เกิดใหม่ เมื่อสัมผัสจะสูญเสีย 1 hp เคลื่อนที่ในแนวซ้าย-ขวา
![IMG_20230906_024710](https://github.com/GNOGz/KohRangHangRak/assets/108140200/4dbf18bb-14d1-4ae3-b54e-235eabdf6877)
![Screenshot 2023-10-03 191134](https://github.com/GNOGz/KohRangHangRak/assets/108140200/bb6d104a-d88d-45d5-a57b-ac59bf281ec5)

## ค้างคาว
สามารถโจมตีได้ เมื่อตายจะได้รับ score 300 แต้มและมอนเตอร์จะไม่เกิดใหม่ เมื่อสัมผัสจะสูญเสีย 1 hp เคลื่อนที่ในแนว ขึ้น-ลง
![IMG_20230906_023756](https://github.com/GNOGz/KohRangHangRak/assets/108140200/50c3f8cf-8c6a-4fc2-9812-77d3e3e99099)
![Screenshot 2023-10-03 191152](https://github.com/GNOGz/KohRangHangRak/assets/108140200/4b370529-d5f6-4e1f-8919-3ff7b46fdff0)
# กับดัก
## ยาพิษ
หน้าตาดูเหมือน potiเพิ่มเลือด แต่เมื่อกินแล้วนะโมจะสูญเสีย 1hp

![Screenshot 2023-10-03 225341](https://github.com/GNOGz/KohRangHangRak/assets/108140200/bceca7e5-42c9-4dcd-a3b0-b280ba11343e)

## เมาค้าง
บริเวณที่มีแก้วเบียร์5แก้วติดกัน ถ้ากินเกิน2แก้ว นะโมจะเมาและตาย ทำให้ต้องเริ่มเกมใหม่(เบียร์ที่อื่นไม่ว่างติดกัน กินแล้วจะไม่เมา)
![Screenshot 2023-10-03 222935](https://github.com/GNOGz/KohRangHangRak/assets/108140200/c0da89ca-ae58-4650-b0fa-ebeaf805b63a)
![Screenshot 2023-10-03 191211](https://github.com/GNOGz/KohRangHangRak/assets/108140200/6f5ee6c7-9538-49fa-9893-1451b42fb2b6)

***
# สิ่งอำนวยความสะดวก(?)
อะไรๆที่ทำให้เล่นเกมง่ายขึ้นนิสนุงนั่นเอง
## ป้าย
สามารถ interact กับป้าย แล้วป้ายจะให้ข้อมูลในการเล่นเกมเพิ่มได้
![Screenshot 2023-10-03 191025](https://github.com/GNOGz/KohRangHangRak/assets/108140200/7b381292-5231-4e42-9820-c21d38523d4a)
![Screenshot 2023-10-03 231624](https://github.com/GNOGz/KohRangHangRak/assets/108140200/be263528-11d7-4291-8c85-4307e1e582f0)

## โพชั่น
interact กับโพชั่นเพื่อเพิ่ม hp 1 หน่วย
![Screenshot 2023-10-03 191211](https://github.com/GNOGz/KohRangHangRak/assets/108140200/9b86865e-c795-4419-941f-3c4838f6dcc3)

***
# บอส
## ทางเข้าด่านบอส
หลังจากที่เล่นมาจนสุดทาง จะพบเจอกับทางเข้าบอส จะมีการให้คำใบ้ว่าตัวบอสแพ้ไฟ
![Screenshot 2023-10-03 191403](https://github.com/GNOGz/KohRangHangRak/assets/108140200/8b56f5fb-a77f-433f-a01e-42e98c445f08)
## Boss fight
บอสจะไล่ตามเราตลอด แต่ไม่สามารถกระโดดได้ เมื่อบอสทำการโจมตีแล้วเราเดินไปโดนบริเวณขวานของบอส จะสูญเสีย 1 hp สามารถโจมตีบอสได้ โดยบอสจะมี 1000hp และการโจมตี 1 ครั้ง จะทำ 1 damage ให้กับบอส
![Screenshot 2023-10-03 191433](https://github.com/GNOGz/KohRangHangRak/assets/108140200/d0b9bc35-419a-4c97-84ec-d2a68bc766c4)
![Screenshot 2023-10-03 230530](https://github.com/GNOGz/KohRangHangRak/assets/108140200/d15b62cd-c600-43b2-966e-27a3cbcf91f4)

## การเอาชนะบอส
สามารถโจมตีให้ครบ 1000 ครั้งเพื่อสังหารบอส หรือสามารถเดินไปใกล้ๆกับแท่นหิน และทำการโจมตีใส่หิน มีโอกาส 5%ที่ไม้ของเราจะติดไฟ และสร้างความเสียหาย 500 damage เมื่อทำการโจมตีบอสแทน
ทำให้สามารถจบบอสได้โดยการโจมตีเพียง 2 ครั้ง
![Screenshot 2023-10-03 230609](https://github.com/GNOGz/KohRangHangRak/assets/108140200/717a3262-c443-494c-8066-a5611f7f70e8)
![Screenshot 2023-10-03 191508](https://github.com/GNOGz/KohRangHangRak/assets/108140200/156be555-95ea-4893-8118-b5d0fa99b136)

***
# หน้าต่างคำนวนคะแนน
หลังจากจบเกม จะขึ้นหน้าคำนวนคะแนน โดยคำนวนจาก คะแนนที่ได้หารด้วยเวลาที่ใช้เล่น rank ที่จะได้รับเป็นไปได้ตั้งแต่ D C B A
![Screenshot 2023-10-03 230816](https://github.com/GNOGz/KohRangHangRak/assets/108140200/5440a442-1520-442b-a0dc-ebcccb160e93)

***