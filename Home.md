# Welcome to the learn_next-js wiki!

## SPA - single page application
คือ จะไม่ดึงข้อมูลมาใหม่ทั้งหน้า แต่อาจจะใช้java script เพื่อดึงข้อมูลมาอัปเดตบางส่วนที่จำเป็น เช่น เวลา client และ server แลกเปลี่ยนข้อมูลกัน ไม่จำเป็นต้องรีเฟสหน้าจอ 
ทำได้ทั้งแบบ 

CSR - client side rendering
การ render html ที่ฝั่ง client เช่น react js

SSR - server side rendering
การ render html ที่ฝั่ง server เช่น next js,PHP
เหมาะกับเว็ป e-commerce และอยากให้ติด SEO

Next js สามารถเลือก code จะให้ไป render ที่ Clinet หรือ Server ได้

***

# การสร้างโปรเจคด้วย Next js v.13
https://nextjs.org/

1.ใช้คำสั่ง => npx create-next-app@latest

<img width="700" alt="image" src="https://github.com/pok9/learn_next-js/assets/47868032/ca8979bd-6858-449a-815f-cee60288ca06">

<img width="700" alt="image" src="https://github.com/pok9/learn_next-js/assets/47868032/eb98775f-dab7-48ef-a407-59e567c7d9ae">

ตอบ y

<img width="700" alt="image" src="https://github.com/pok9/learn_next-js/assets/47868032/cc74b679-29f0-4052-8e1e-7d318aa55da0">




2.ตั้งชื่อต้องเป็นตัวเล็กหมดห้ามเป็นตัวใหญ่ถ้าแบ่งต้องใช้เครื่องหมาย - เช่น my-app

<img width="700" alt="image" src="https://github.com/pok9/learn_next-js/assets/47868032/de30f16d-a8ea-4d2e-b6fb-29b0bcaf57cc">

3.ESLint คือ lib ใช้ในการตัวสอบหรือverify syntax รวมถึงเช็คว่าเราเขียนโค้ดถูกไวยากรณ์มั้ยถูกต้องมั้ย มันจะสามารถ config ได้หลากหลายว่าจะให้ err หรือ warning แนะนำให้ตอบ Yes

<img width="700" alt="image" src="https://github.com/pok9/learn_next-js/assets/47868032/6f074b04-2cba-4b43-affb-2e8826f88ba6">

4.ติดตั้ง tailwind css

<img width="700" alt="image" src="https://github.com/pok9/learn_next-js/assets/47868032/1cd7d4e0-564e-470b-8bd4-cc9205998bc2">

5.จะใช้โฟลเดอร์ src ที่ระบบสร้างหรือเราจะสร้างเอง แนะนำให้เลือก Yes

<img width="700" alt="image" src="https://github.com/pok9/learn_next-js/assets/47868032/0692ffcf-66b2-4719-8099-e1cbf4e3a7bd">

6.ติดตั้ง structure แบบใหม่ ชื่อว่า App Router เลือก Yes

<img width="700" alt="image" src="https://github.com/pok9/learn_next-js/assets/47868032/4d34f819-d5b3-43eb-937d-00c9916cd6f1">

7.คุณต้องการปรับแต่งนามแฝงการนำเข้าเริ่มต้นหรือไม่ ไม่ต้องปรับแต่ง ใช้เครื่องหมาย @ แทน /src เลือก No

<img width="700" alt="image" src="https://github.com/pok9/learn_next-js/assets/47868032/57a34b91-892c-4077-89af-2db37ec33459">

กำลังติดตั้ง

<img width="700" alt="image" src="https://github.com/pok9/learn_next-js/assets/47868032/a16b67d7-022c-40fc-8db7-3a930a439f78">
<img width="700" alt="image" src="https://github.com/pok9/learn_next-js/assets/47868032/742acfbe-ff26-4988-bc15-cbbdd36470fa">


***

# Start โปรเจค
ถ้ามี yarn ใช้คำสั่ง yarn dev ไม่มีใช้คำสั่ง npm run dev

defult port 3000

<img width="700" alt="image" src="https://github.com/pok9/learn_next-js/assets/47868032/475c38ce-b925-47b2-9864-39142c60a516">

<img width="700" alt="image" src="https://github.com/pok9/learn_next-js/assets/47868032/9e67b1f2-3fbe-4c17-a763-bee816fc232b">




