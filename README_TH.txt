MASKED RIDER BATTLE - Android project

สิ่งที่มี:
- เกมต่อสู้ภาษาไทย เล่นออฟไลน์ในแอป
- ปุ่มแปลงร่าง, ต่อย, เตะ, ป้องกัน และ RIDER KICK
- ระบบ HP, พลังงาน, ชนะ/แพ้ และเริ่มใหม่

วิธีสร้างไฟล์ APK:
1. ติดตั้ง Android Studio บนคอมพิวเตอร์
2. เปิดโฟลเดอร์ MaskedRiderBattle ด้วย Android Studio
3. รอให้ Gradle Sync เสร็จ (ต้องเชื่อมอินเทอร์เน็ตครั้งแรกเพื่อดาวน์โหลด Android Gradle Plugin)
4. เลือก Build > Build Bundle(s) / APK(s) > Build APK(s)
5. ไฟล์ APK จะอยู่ที่ app/build/outputs/apk/debug/app-debug.apk

หมายเหตุ:
- ไฟล์ ZIP นี้เป็นซอร์สโปรเจกต์ Android ไม่ใช่ไฟล์ APK ที่ติดตั้งได้ทันที
- สภาพแวดล้อมที่สร้างไฟล์นี้ไม่มี Android SDK/Gradle จึงไม่สามารถคอมไพล์ APK ให้ในแชตนี้ได้


ทางเลือกสร้าง APK ผ่าน GitHub Actions (ไม่ต้องติดตั้ง Android Studio):
1. แตกไฟล์ ZIP แล้วสร้าง GitHub repository ใหม่
2. อัปโหลดไฟล์และโฟลเดอร์ทั้งหมดในโปรเจกต์ไปที่ repository โดยให้ไฟล์ .github/workflows/build-apk.yml อยู่ครบ
3. เปิดแท็บ Actions ของ repository และเลือก workflow ชื่อ Build Android APK
4. หาก workflow ยังไม่เริ่มเอง ให้กด Run workflow
5. รอให้สถานะเป็นสีเขียว แล้วเปิดงาน build ที่สำเร็จ
6. ดาวน์โหลด Artifact ชื่อ MaskedRiderBattle-debug-apk จะได้ไฟล์ app-debug.apk
7. ส่งไฟล์ APK ไปยังโทรศัพท์ Android แล้วแตะติดตั้ง (อาจต้องอนุญาตติดตั้งจากแหล่งที่มานั้น)

GitHub เป็นบริการภายนอก ต้องมีบัญชีและอัปโหลดซอร์สโค้ดเองก่อน ระบบนี้ไม่สามารถอัปโหลดเข้าบัญชี GitHub หรือสร้าง APK บนบัญชีของคุณแทนได้
