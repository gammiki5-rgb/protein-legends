# PROTEIN LEGENDS: THE BIOCODE MISSION — Prototype

Prototype committed to repository.

วิธีรัน
1. วางไฟล์ทั้งหมดในโฟลเดอร์เดียว
2. เปิดโดยเว็บเซิร์ฟเวอร์ (แนะนำ Live Server ใน VSCode) — ไม่แนะนำเปิดไฟล์โดยตรงเพราะ fetch() อาจถูกบล็อก
3. เปิด index.html

สิ่งที่มีใน prototype
- เมนูเริ่มเกม, เลือกทีม (5 ทีม), เลือกบทบาทสำหรับสมาชิก (บทบาทมีโบนัส)
- ระบบแจกการ์ดแบบสุ่มก่อนเริ่ม (probabilities simplified)
- Solo mode: Platformer ที่จะมี trigger ให้แสดงคำถาม เมื่อตอบถูกจะได้รับ XP และไอเทมพิเศษ (ในโค้ดเป็นตัวอย่าง item)
- ผิดคำถาม: ถูกจำกัดการกระโดด/การเคลื่อนที่เป็นเวลาสั้น ๆ
- Boss battle: เมื่อ XP เกิน threshold จะเข้าสู่ BossScene — มี HP bar, particle effect, screen shake, flash
- ระบบเอฟเฟกต์แสง/อนุภาค/สั่นจอจำลองด้วย Phaser tweens, emitters และ camera shake

ข้อจำกัดและแนวทางขยาย
- ยังไม่รองรับ network multiplayer (จะต้องเพิ่ม WebSocket / WebRTC)
- กราฟิกเป็น placeholder — แนะนำใช้ Spine/DragonBones/GLTF สำหรับ 3D/animation ขั้นสูง
- การ์ด, คอมโบ และระบบทีมยังเป็นระดับ logic prototype — สามารถขยายให้ UI สวยงามและมี balancing
- คลังคำถามสามารถเชื่อม API/DB (e.g., Firebase) เพื่อจัดการ 100+ ข้อ
- เพิ่ม sound/music, asset pipeline, และ localization

ถ้าต้องการ ผมจะ:
- เพิ่มระบบ Team mode แบบ local co-op หรือ online matchmaking
- สร้าง asset pack (spritesheets, particles, sound fx) และตัวอย่าง animation 3D แบบ WebGL/Three.js
- ปรับ UX ของ Lobby/Role selection ให้รองรับ 7 ผู้เล่นจริง ๆ และการ์ด UI แบบการ์ดสวย ๆ
