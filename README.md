<div align="center">
  <img src="branding/Logo.png" alt="GoWithUs — รถกับกระต่าย" width="220" />
  <h1>GoWithUs</h1>
  <p><strong>แพลตฟอร์มที่เชื่อมโยงผู้คนมาเป็นเพื่อนกัน</strong></p>
  <p>
    <img src="https://img.shields.io/badge/SwiftUI-iOS%2017%2B-FA7343?logo=swift&logoColor=white" alt="SwiftUI iOS 17+" />
    <img src="https://img.shields.io/badge/Liquid%20Glass-iOS%2026%2B-222222?logo=apple&logoColor=white" alt="Liquid Glass iOS 26+" />
    <img src="https://img.shields.io/badge/React-18-149ECA?logo=react&logoColor=white" alt="React 18" />
    <img src="https://img.shields.io/badge/Express-API-339933?logo=nodedotjs&logoColor=white" alt="Express API" />
    <img src="https://img.shields.io/badge/Prisma-PostgreSQL-4169E1?logo=postgresql&logoColor=white" alt="Prisma PostgreSQL" />
  </p>
  <p>
    <a href="#features">ฟีเจอร์</a> ·
    <a href="#screenshots">ภาพหน้าจอ</a> ·
    <a href="#getting-started">เริ่มต้นใช้งาน</a> ·
    <a href="#using-the-app">วิธีใช้แอปและแอดมิน</a> ·
    <a href="#deployment">Deploy</a> ·
    <a href="#recent-updates">อัปเดตล่าสุด</a> ·
    <a href="#known-limitations">ข้อจำกัดปัจจุบัน</a>
  </p>
</div>

## เกี่ยวกับโปรเจกต์

GoWithUs เชื่อมคนที่อยากออกเดินทางด้วยกัน ผู้ใช้ค้นหาทริปตามจังหวัด วันที่
และสไตล์การเที่ยว ดูคะแนนความเข้ากันได้ สร้างหรือเข้าร่วมทริป และพูดคุยผ่าน
แชทส่วนตัวหรือแชทกลุ่มทริปได้ มีเว็บแอดมินสำหรับดูแลผู้ใช้ ทริป รายงาน
การยืนยันตัวตน การแจ้งเตือน และโปรโมชัน

README นี้อธิบายโค้ดใน repository ณ **12 พฤศจิกายน 2026**
การมีฟีเจอร์ใน branch ไม่ได้หมายความว่า production deploy เวอร์ชันนั้นแล้ว
โดยเฉพาะฟีเจอร์ที่ต้องมี database migration และการตั้งค่าบริการภายนอก

<a id="features"></a>
## ฟีเจอร์

### ทริปและการจับคู่

- ค้นหาและกรองทริปตามจังหวัด ช่วงวันเดินทาง และหมวดหมู่
- เรียงแบบแนะนำ มาใหม่ และยอดนิยม พร้อมมุมมอง List / Grid
- คำนวณความเข้ากันได้จากความสนใจ งบประมาณ รูปแบบกิจกรรม และช่วงเวลาที่ชอบ
- สร้างและแก้ไขทริปพร้อมรูปภาพ งบ จำนวนสมาชิก และกำหนดการรายวัน
- เข้าร่วม ออกจากทริป และบันทึกสถานะสนใจ
- แยก My Trips และ Favorites พร้อมอัปเดตรายการหลังสร้าง เข้าร่วม หรือลบ
- เปิดหน้าทริปที่เพิ่งสร้าง และนำทริปที่เข้าร่วมออกจาก Match ใน native app
- บังคับสิทธิ์อ่านทริป Private และกรองอีเมลที่ผู้ใช้เลือกซ่อนในข้อมูลทริป
- ตรวจวันที่และกรองช่วงวันที่ผิดปกติออกจากผล Match

### บัญชี โปรไฟล์ และแชท

- สมัครสมาชิก ยืนยันอีเมลด้วย OTP และเข้าสู่ระบบด้วย JWT
- จัดการชื่อ รูปโปรไฟล์ ความสนใจ แบบสำรวจสไตล์เที่ยว และความเป็นส่วนตัว
- จัดการ device session ได้สูงสุด 3 อุปกรณ์ พร้อมดูและออกจากระบบอุปกรณ์อื่น
- แชทส่วนตัว แชทกลุ่มทริป และแนบรูปภาพ
- แชทของทริปที่เข้าร่วมสถานะ going แสดงในหน้า Messages ของ native app
- WebSocket และ polling สำหรับอัปเดตข้อมูลขณะใช้งาน
- รายการแจ้งเตือน อ่านแล้ว ลบรายการ และล้างรายการ พร้อมสถานะในเครื่อง

### Native iOS และงานแบรนด์

| Edition | ขั้นต่ำ | รูปแบบ |
| --- | --- | --- |
| [native-ios](native-ios/) | iOS 17 | รุ่นรองรับ iOS เก่า พร้อม navigation เดิม |
| [native-ios26](native-ios26/) | iOS 26 | System TabView / Liquid Glass ของ Apple พร้อมแอนิเมชันไอคอน |

- ใช้โลโก้รถกับกระต่ายร่วมกันใน splash, header และ app icon
- Splash รอข้อมูลบัญชีและหน้าแรกก่อนเล่นรถออก มีเวลารอสูงสุด 12 วินาที
- โลโก้บน header เล่นแอนิเมชันเมื่อกด
- iOS 26 มีเอฟเฟกต์ควันบ้าน หมุน Match สัญญาณแชท และสลับไอคอนคน
- ปุ่ม + เปิดหน้าสร้างทริป พร้อมปรับ keyboard / safe area และวงจรปิดหน้า
- จำกัด image cache และยกเลิกงานโหลด/observer ตาม lifecycle
- ลดการสร้างหน้า Home ใหม่เมื่อกลับเข้าแอป และเก็บ cache ตามแท็บ/ตัวกรอง

### AI และความทนทานของ backend

- Gemini proxy สำหรับผู้ช่วยท่องเที่ยวและร่างทริป
- แยกข้อผิดพลาด AI ออกจากการใช้งานส่วนอื่น พร้อม timeout, backoff และจำกัดงานพร้อมกัน
- Embedding เป็นข้อมูลเสริม: quota หมดหรือ provider ขัดข้องไม่ควรทำให้การบันทึกทริปล้มเหลว
- `GET /healthz` ตรวจสถานะ process โดยไม่เรียก AI หรือฐานข้อมูล
- Server diagnostics ช่วยตรวจ request ช้า, event-loop lag, CPU และหน่วยความจำ
- มีสคริปต์ซ่อม mojibake ของหมวดความสนใจที่จับคู่กลับได้แน่นอน

### Admin และโปรโมชัน

| หน้าเว็บ | ใช้ทำอะไร |
| --- | --- |
| `/admin` | ภาพรวมระบบ |
| `/admin/users` | จัดการผู้ใช้ |
| `/admin/trips` | จัดการทริป |
| `/admin/reports` | ตรวจรายงานผู้ใช้ |
| `/admin/verify` | ตรวจการยืนยันตัวตน |
| `/admin/alerts` | จัดการประกาศและการแจ้งเตือน |
| `/admin/promotions` | จัดการป๊อปอัปโปรโมชัน |

หน้าเหล่านี้ต้องใช้บัญชี role `admin` และ API จัดการโปรโมชันตรวจสิทธิ์ฝั่ง server ด้วย

- อัปโหลดรูป ย่อภาพ และดูตัวอย่างป๊อปอัปก่อนบันทึก
- เก็บหลายโปรโมชัน ดูรายละเอียด แก้ไข และเปิด–ปิดแต่ละรายการ
- เปิดได้ครั้งละหนึ่งโปรโมชัน เพื่อลดป๊อปอัปซ้อน
- เลือกความถี่วันละครั้ง ทุกครั้งที่เปิด หรือครั้งเดียวต่อโปรโมชัน
- กดรูปหรือปุ่มเพื่อเปิดเว็บไซต์ HTTPS หรือทริปสาธารณะ
- เว็บและ iOS ใช้ active promotion จาก backend ชุดเดียวกัน
- ป๊อปอัปเว็บใช้การ์ดโทนอุ่น โลโก้แบรนด์ ปุ่มปิด และ transition ที่รองรับ Reduce Motion
- เว็บจำความถี่ตามบัญชีบน browser; iOS จำตามบัญชีบนแต่ละเครื่อง
- ตัวอย่างในแอดมินไม่นับเป็นการแสดงจริง

ดูขั้นตอนเข้าหน้าจัดการโปรโมชันใน [Admin Console](#admin-console)

<a id="screenshots"></a>
## ภาพหน้าจอ

ภาพหน้าจอแอป Native iOS จาก iPhone 18 Pro Simulator (iOS 27.2) อัปเดตวันที่ 16 พฤศจิกายน 2569 แสดง TabBar ของ Apple พร้อมปุ่มสร้างทริปแยกด้านขวา

| หน้าแรก | รายละเอียดทริป | สร้างทริป | โปรไฟล์ |
| :---: | :---: | :---: | :---: |
| <img src="docs/screenshots/ios/home.png" width="190" alt="หน้าแรกและทริปแนะนำ พร้อม TabBar ของ Apple" /> | <img src="docs/screenshots/ios/trip-details.png" width="190" alt="รายละเอียดทริปและคะแนนความเข้ากันแยกตามปัจจัย" /> | <img src="docs/screenshots/ios/create-trip.png" width="190" alt="สร้างทริปใหม่ ขั้นตอนข้อมูลทริป" /> | <img src="docs/screenshots/ios/profile.png" width="190" alt="โปรไฟล์ สไตล์การเที่ยว และทริปที่เข้าร่วม" /> |

## โครงสร้างและเทคโนโลยี

```text
Go-With-Us/
├── backend-api/       Express API, WebSocket, Prisma และ migrations
├── web-frontend/      React, TypeScript, Vite, Framer Motion, PWA/Capacitor
├── native-ios/        SwiftUI / MVVM สำหรับ iOS 17+
├── native-ios26/      SwiftUI รุ่น iOS 26+ และ Xcode project
├── branding/          โลโก้ต้นฉบับ ไอคอน และเลเยอร์ splash
├── docs/              เอกสารระบบและคู่มือฟีเจอร์
├── scripts/           สคริปต์พัฒนาและงานเอกสาร
└── reports/           รายงานและภาพประกอบ
```

Clients เรียก Express REST API เพื่ออ่าน/เขียนข้อมูลใน PostgreSQL ผ่าน Prisma
ส่วน WebSocket ใช้กระจายเหตุการณ์แบบ realtime ระหว่าง backend กับ client
Gemini, SendGrid และ Firebase เป็นบริการภายนอกที่ต้องตั้งค่าแยก

## โลโก้และ assets

- [Logo ต้นฉบับ](branding/Logo.png): artwork โปร่งใสสำหรับ header และหน้าบัญชี
- [App icon](branding/app-icon.png): ไอคอนแอปพื้นทึบ
- [Web brand assets](web-frontend/public/brand/): โลโก้ ไอคอน PWA และ apple-touch-icon
- [Splash assets](branding/SplashAssets.xcassets/): รถ ดวงตา และควันแยกเลเยอร์
- [คู่มือ export assets](branding/README.md): ขั้นตอนสร้างไอคอนจาก artwork

แก้ master asset แล้ว export/copy ไปยังแต่ละ client ให้ครบ ไฟล์ใน `branding/`
ไม่ได้อัปเดต asset ที่แพ็กในแอปให้อัตโนมัติ

<a id="getting-started"></a>
## เริ่มต้นใช้งาน

### สิ่งที่ต้องเตรียม

- Node.js 22 และ npm สำหรับ backend กับเว็บ
- PostgreSQL พร้อม connection URL
- macOS และ Xcode ที่มี SDK รองรับ edition ที่จะ build
- สำหรับ iOS 26 ใช้ Xcode ที่มี iOS 26 SDK
- XcodeGen สำหรับสร้าง Xcode project ของรุ่น `native-ios` จาก `project.yml`

เริ่มจากเปิด Terminal ที่โฟลเดอร์ซอร์สโค้ดซึ่งมี README นี้ แต่ละชุดคำสั่งที่ขึ้นต้นด้วย `cd` ให้เริ่มจากโฟลเดอร์นั้น หากจะรันทั้ง backend และเว็บ ให้เปิด Terminal คนละหน้าต่าง

### 1. Backend

```bash
cd backend-api
npm ci
```

```bash
cp -n .env.example .env
```

`DATABASE_URL`, `DIRECT_DATABASE_URL` และ JWT secret ต้องตั้งให้ตรงกับ environment
ส่วน Gemini ใช้กับ AI; SendGrid ใช้กับอีเมล OTP; `FIREBASE_SERVICE_ACCOUNT`
ใช้กับ Firebase Admin เมื่อเปิดใช้งาน push
สำหรับ Google Sign-In ให้ตั้ง `GOOGLE_WEB_CLIENT_ID` ให้ตรงกับ `VITE_GOOGLE_WEB_CLIENT_ID` ฝั่งเว็บ
อย่า commit ไฟล์ .env, service-account JSON, APNs key หรือ token จริง

```bash
npm run db:deploy
npm run dev
```

`db:deploy` ทำ Prisma generate, ตรวจ recovery ของ registration migration,
apply migrations และซ่อม label ภาษาไทยที่รู้จักแบบรันซ้ำได้
กรณีฐานข้อมูลเดิมไม่มี migration history ที่สอดคล้องกัน ต้องตรวจ baseline ก่อน
อย่าใช้ `prisma db push` หรือ reset เพื่อข้ามปัญหาบน production

เปิด Terminal อีกหน้าต่างเพื่อตรวจว่า backend รับคำขอและอ่านข้อมูลทริปได้

```bash
curl -fsS http://localhost:3000/healthz
curl -fsS http://localhost:3000/api/trips
```

| ตัวแปร backend | ใช้เมื่อใด |
| --- | --- |
| `DATABASE_URL`, `DIRECT_DATABASE_URL` | Prisma ใช้ URL แรกสำหรับเชื่อมต่อแอป และ URL ตรงสำหรับ migrations หากใช้ PostgreSQL ในเครื่อง ตั้งทั้งสองค่าเป็น URL ของฐานข้อมูลเดียวกันได้ |
| `JWT_SECRET` | ตั้งค่าสุ่มของ environment นั้นก่อนเปิดให้ผู้ใช้ล็อกอิน |
| `PORT`, `NODE_ENV` | ตัวอย่างใช้พอร์ต 3000 และโหมด development สำหรับเครื่องนักพัฒนา |
| `GOOGLE_WEB_CLIENT_ID` | ใช้ตรวจ audience ของ Google ID token ฝั่ง server |
| `SENDGRID_API_KEY`, `SENDGRID_FROM_EMAIL` | ต้องตั้งทั้งคู่สำหรับสมัครด้วยอีเมลและรับ OTP โดยใช้อีเมลผู้ส่งที่ยืนยันกับ SendGrid แล้ว |
| `GEMINI_API_KEY`, `GEMINI_MODEL` | เปิดใช้ AI Chat ผ่าน Gemini |
| `GROQ_API_KEY`, `GROQ_MODEL` | ตั้งผู้ให้บริการสำรองสำหรับ AI Chat หากต้องการ |
| `FIREBASE_SERVICE_ACCOUNT` | ใช้ JSON ของ service account สำหรับ push หากเปิดใช้ Firebase Admin |

### 2. เว็บและ Admin Console

```bash
cd web-frontend
npm ci
cp -n .env.example .env.local
npm run dev
```

Vite เปิดที่ `http://localhost:5173` และ proxy `/api` ไป
`http://localhost:3000` โดยค่าเริ่มต้น
สำหรับแยก frontend/backend คนละ host ให้ตั้ง `VITE_API_URL`
เป็น base URL ที่รวม `/api` เช่น `https://YOUR_API_HOST/api` ตอน build
ถ้าเปลี่ยนพอร์ต backend ในเครื่อง ให้แก้ proxy target ใน [vite.config.ts](web-frontend/vite.config.ts) ให้ตรงกัน หรือให้เว็บเรียก URL เต็ม เช่น `http://localhost:4000/api` ผ่าน `.env.local`

ถ้าจะเปิด Google Sign-In ให้ตั้ง `VITE_GOOGLE_WEB_CLIENT_ID` เป็น Web client ID เดียวกับ backend และเพิ่ม origin ที่ใช้จริงใน Google OAuth เช่น `http://localhost:5173` สำหรับ local จากนั้นรีสตาร์ต Vite หรือ build เว็บใหม่

ล็อกอินบัญชีแอดมินแล้วเข้า `/admin`
การสร้างหรือยกระดับบัญชีแอดมินต้องทำผ่านขั้นตอนฝั่ง server ที่ผู้ดูแลอนุญาต

```bash
npm run build
npm run preview
```

เมื่อ preview ตัว build ที่ตั้ง API เป็น URL เต็ม ให้เปิด URL ที่ `npm run preview` แสดง หากใช้ `/api` บน host ของตัวเอง host นั้นต้องส่งคำขอ `/api/*` ไป backend

ถ้าจะติดตั้งเว็บเป็น PWA ให้เปิดเว็บผ่าน HTTPS แล้วใช้เมนูติดตั้งของเบราว์เซอร์เมื่อเมนูดังกล่าวพร้อมใช้งาน ใน repo มี [Capacitor config](web-frontend/capacitor.config.ts) ที่อ่านจาก `dist` แต่ไม่มี native wrapper projects ให้เปิดหรือ build โดยตรง

### 3. Native iOS

**iOS 26+**

เปิด [native-ios26/gowithus1.xcodeproj](native-ios26/gowithus1.xcodeproj)
เลือก Signing Team, Bundle Identifier และ iPhone/Simulator แล้วกด Run

**iOS 17+**

```bash
cd native-ios
xcodegen generate
open GoWithUs.xcodeproj
```

แต่ละ edition มี source แยกกัน การแก้รุ่นหนึ่งไม่ได้เปลี่ยนอีกรุ่นโดยอัตโนมัติ
ตรวจ API base URL ใน `GoWithUs/Services/APIService.swift` ของ edition นั้นก่อน build
ถ้าทดสอบด้วย iPhone จริง ให้ใช้ HTTPS endpoint หรือที่อยู่เครื่องที่ iPhone เข้าถึงได้
`localhost` บน iPhone หมายถึงตัว iPhone เอง

#### API และการทดสอบ iOS

| ปลายทาง | ตัวอย่าง `baseURL` |
| --- | --- |
| Simulator และ backend บน Mac เครื่องเดียวกัน | `http://localhost:3000/api` |
| iPhone และ Mac บนเครือข่ายเดียวกัน | `http://IP_ของ_Mac:3000/api` เมื่อเข้าถึงพอร์ตนี้ได้และ build สำหรับทดสอบอนุญาต HTTP |
| Backend ที่ deploy ไว้ | `https://YOUR_API_HOST/api` |

สำหรับเครื่องจริง ให้เลือก Team และ Bundle Identifier ของคุณ เปิด Developer Mode หากเครื่องขอ แล้วเลือกอุปกรณ์ใน Xcode ถ้ารัน iOS 26 ครั้งแรก ให้รอ Xcode resolve Swift packages ก่อน build

ถ้าเปิด Google Sign-In ใน iOS 26 ให้ตั้ง `GIDClientID` เป็น iOS OAuth client ID ของ Bundle Identifier นั้น ตั้ง `GIDServerClientID` ให้ตรงกับ `GOOGLE_WEB_CLIENT_ID` ของ backend และเพิ่ม callback scheme แบบกลับลำดับโดเมนของ iOS client ID ใน `CFBundleURLTypes` ของ [Info.plist สำหรับ Google Sign-In](native-ios26/GoogleSignIn-Info.plist) ตรวจว่าค่าเหล่านี้อยู่ใน Info.plist ของแอปที่ build แล้ว

<a id="using-the-app"></a>
## วิธีใช้แอป

| งาน | ขั้นตอน |
| --- | --- |
| สมัครและล็อกอิน | เปิดหน้าสมัคร กรอกชื่อ อีเมลและรหัสผ่าน รับ OTP ทางอีเมลแล้วกรอกเพื่อยืนยัน หรือกด Google Sign-In เมื่อเปิดใช้งานไว้ จากนั้นกรอกแบบสอบถามเพื่อสร้างโปรไฟล์การเดินทาง |
| ค้นหาและจองที่ในทริป | เปิดหน้า Home หรือ Explore ค้นหาและกรองทริป เปิดหน้ารายละเอียดเพื่อดูวันเดินทาง งบ และสมาชิก แล้วกดเข้าร่วม หากเปลี่ยนใจให้ออกจากทริปจากหน้ารายละเอียด |
| สร้างและจัดการทริป | เปิดหน้าสร้างทริป กรอกข้อมูลการเดินทางและจำนวนคน แล้วบันทึก เปิด My Trips เพื่อดูทริปที่สร้างหรือเข้าร่วม เจ้าของจัดการข้อมูลและผู้เข้าร่วมจากหน้ารายละเอียด |
| จับคู่ | กรอกความสนใจและข้อมูลการเดินทางในโปรไฟล์ ใช้ Find Buddy เพื่อดูและกดถูกใจคนที่สนใจ หรือใช้ Match Trip เพื่อดูทริปที่เข้ากันได้ |
| แชทและ AI | เปิด Chat เพื่อดูบทสนทนาส่วนตัวหรือกลุ่มทริป ใช้ AI Chat ในรุ่นที่มีเมนูนี้เมื่อ backend ตั้งค่า AI provider แล้ว |
| แจ้งเตือนและโปรไฟล์ | เปิดกล่องแจ้งเตือนเพื่อดูรายการและสถานะอ่านแล้ว เปิด Profile เพื่อแก้ข้อมูลหรือความเป็นส่วนตัว หากต้องการยืนยันตัวตน ให้เปิดหน้า Verify และอนุญาตสิทธิ์กล้องเมื่อแอปร้องขอ |
| จัดการอุปกรณ์ | บน iOS เปิด Settings → Manage account → Signed-in devices เพื่อตรวจและออกจากระบบเครื่องอื่น เมื่อเข้าสู่ระบบเครื่องที่สี่ ให้เลือก session ที่จะออกก่อนดำเนินการต่อ |

### Admin Console

1. หลัง deploy migrations แล้ว ให้เข้าโฟลเดอร์ `backend-api` และรัน `npm run create-admin` จากนั้นตอบคำถามใน Terminal เพื่อสร้างบัญชีแอดมิน หรือยืนยันการเปลี่ยนสิทธิ์ถ้าอีเมลนั้นมีบัญชีอยู่แล้ว
2. เข้าสู่ระบบบนเว็บด้วยบัญชีที่มีสิทธิ์ แล้วเปิด `/admin`
3. ใช้ `/admin/users` จัดการผู้ใช้, `/admin/trips` ตรวจทริป, `/admin/reports` ตรวจรายงาน และ `/admin/verify` ตรวจคำขอยืนยันตัวตน
4. ใช้ `/admin/alerts` สำหรับประกาศ และ `/admin/promotions` สำหรับแก้ไข ตั้งสถานะ และตรวจรายการโปรโมชัน

### คำสั่งดูแล backend

รันจาก `backend-api` หลัง `npm ci` และตั้งค่า PostgreSQL แล้ว คำสั่งแก้ข้อมูลจะทำงานกับฐานข้อมูลที่ตั้งไว้ใน environment จึงควรตรวจปลายทางก่อนรัน

| คำสั่ง | ผลที่เกิดขึ้น |
| --- | --- |
| `npm run dev` / `npm start` | รัน API แบบรีสตาร์ตเมื่อแก้ไฟล์ / แบบ process ปกติ |
| `npm run db:deploy` | สร้าง Prisma Client และ apply migrations ที่รออยู่ พร้อมขั้นตอน recovery และซ่อม encoding ที่ repo กำหนด |
| `npm run prisma -- migrate status` | ตรวจสถานะ migration |
| `npm run seed` | เติมบัญชีและข้อมูลตัวอย่างตาม seed ของ repo ใช้กับฐานข้อมูลทดสอบแยก |
| `npm run create-admin` | สร้างแอดมินด้วยข้อมูลที่กรอกใน Terminal |
| `npm run send-noti -- "หัวข้อ" "ข้อความ" alert USER_ID` | สร้างรายการแจ้งเตือนในระบบให้ผู้ใช้หนึ่งราย หากเว้น `USER_ID` จะสร้างให้ทุกคน |
| `npm run del-noti -- NOTIFICATION_ID` | ลบแจ้งเตือนตาม ID ใช้ `type alert` เพื่อลบตามประเภท หรือ `all` เพื่อลบทั้งหมดหลังยืนยัน |
| `npm run rm` | ลบข้อมูลการจับคู่และข้อความส่วนตัวทั้งหมดในฐานข้อมูล ใช้สำหรับรีเซ็ตข้อมูลทดสอบ |

<a id="deployment"></a>
## Deploy และ database migrations

### Backend บน Render

- Root Directory: `backend-api`
- Build Command: `npm ci && npm run db:deploy`
- Start Command: `npm start`
- ตั้ง environment variables ใน Render ให้ครบ และใช้ port ที่ platform กำหนด
- ตรวจ `/healthz` หลัง deploy; endpoint นี้ไม่ยืนยันว่า DB หรือ Gemini พร้อมใช้งาน

ฟีเจอร์ใหม่ต้อง deploy migration ก่อนใช้งาน เช่น device sessions และ promotion tables
อย่าแก้ migration ที่ถูก apply ไปแล้ว ให้เพิ่ม migration ใหม่แทน
การเปลี่ยนโปรโมชันใหม่ต้องมีทั้ง
`20261111193000_add_app_promotion` และ `20261112110000_promotion_history`

### เว็บ

- Root Directory: `web-frontend`
- Build Command: `npm ci && npm run build`
- Output Directory: `dist`
- ตั้ง `VITE_API_URL` ให้ชี้ backend ที่ deploy แล้ว
- Static host ต้อง fallback เส้นทาง client เช่น `/admin/promotions` ไป `index.html`
- ถ้าใช้ Vercel ให้ตั้ง API URL แบบเต็มและใช้การตั้งค่า SPA ที่ fallback ไป `index.html` โดยนำ rewrite และการตั้งค่า function ของ API เดิมออกจาก deployment config ก่อน deploy ตัว handler `web-frontend/api/index.js` ยัง import โฟลเดอร์ backend รุ่นเก่า จึงต้องนำ handler นี้ออกจากชุดที่ deploy ด้วย

การ push branch อย่างเดียวไม่ได้ยืนยันว่า frontend/backend production ถูก deploy แล้ว
Native iOS ต้อง build และแจกเวอร์ชันใหม่แยกจากการ deploy server

## API หลัก

| Prefix | หน้าที่ |
| --- | --- |
| `/api/auth` | สมัคร ยืนยัน OTP ล็อกอิน และ session |
| `/api/users` | โปรไฟล์ การตั้งค่า และงานแอดมินผู้ใช้ |
| `/api/trips` | ค้นหา สร้าง แก้ไข เข้าร่วม และลบทริป |
| `/api/match` | จับคู่ทริปและเพื่อน |
| `/api/messages` | ข้อความส่วนตัวและข้อความกลุ่ม |
| `/api/notifications` | รายการแจ้งเตือนและสถานะ |
| `/api/ai` | Gemini proxy |
| `/api/promotions` | active promotion และการจัดการสำหรับแอดมิน |
| `/healthz` | ตรวจสถานะ process |

<details>
<summary>ดู method และเส้นทาง API ทั้งหมด</summary>

เติม prefix หน้าทุกเส้นทางในคอลัมน์ขวา เช่น `GET /api/trips` สำหรับแถวทริปที่ระบุ `GET /`

| Prefix | Methods และ routes |
| --- | --- |
| [/api/auth](backend-api/src/routes/authRoutes.js) | `POST /register`, `POST /login`, `POST /google`, `POST /verify-otp`, `POST /resend-otp`, `GET /me`, `GET /sessions`, `DELETE /sessions/others`, `DELETE /sessions/:id`, `POST /logout` |
| [/api/trips](backend-api/src/routes/tripRoutes.js) | `GET /`, `GET /mine/created`, `GET /:id`, `POST /`, `PUT /:id`, `DELETE /:id`, `POST /:id/join`, `DELETE /:id/leave`, `DELETE /:id/participants/:userId` |
| [/api/messages](backend-api/src/routes/messageRoutes.js) | `GET /trips/:tripId`, `POST /trips/:tripId`, `GET /conversations`, `GET /private/:userId`, `POST /private/:userId`, `DELETE /private/:userId`, `DELETE /:messageId` |
| [/api/users](backend-api/src/routes/userRoutes.js) | `GET /check-username`, `GET /:userId/public`, `GET /admin/overview`, `GET /admin/users`, `GET /`, `GET /profile`, `PUT /profile`, `PUT /:targetId/profile`, `PUT /privacy-settings`, `POST /device-token`, `POST /account/reset`, `DELETE /account`, `POST /:targetId/report`, `POST /:targetId/ban`, `POST /:targetId/warn`, `GET /reports/all`, `POST /verify/selfie`, `POST /verify/request`, `GET /verify/requests`, `POST /verify/:targetId` |
| [/api/notifications](backend-api/src/routes/notificationRoutes.js) | `GET /`, `GET /unread-count`, `DELETE /clear-all`, `PUT /:id/read`, `DELETE /:id`, `POST /`, `POST /support-report` |
| [/api/match](backend-api/src/routes/matchRoutes.js) | `GET /buddy`, `GET /trips`, `POST /buddy/like`, `GET /buddy/mutual` |
| [/api/ai](backend-api/src/routes/aiRoutes.js) | `POST /chat` |
| [/api/promotions](backend-api/src/routes/promotionRoutes.js) | `GET /`, `GET /settings`, `PUT /settings`, `PATCH /:id/enabled` |

</details>

### เรียก API จากโปรแกรมอื่น

ใช้ URL ของ backend โดยเติม `/api` เช่น `http://localhost:3000/api` ในเครื่อง ส่ง JSON ด้วย `Content-Type: application/json` และส่ง `Authorization: Bearer <token>` สำหรับ endpoint ที่ต้องล็อกอิน

```bash
curl -fsS http://localhost:3000/api/trips
curl -fsS http://localhost:3000/api/auth/me -H "Authorization: Bearer ${GOWITHUS_TOKEN}"
```

ตั้ง `GOWITHUS_TOKEN` ใน shell จาก token ที่ได้จากการล็อกอินด้วยบัญชีทดสอบ สำหรับการสมัคร ใช้ `POST /api/auth/register` แล้วส่งอีเมลและ OTP ไปที่ `POST /api/auth/verify-otp` ดูตัวอย่าง payload ที่เว็บส่งใน [API client](web-frontend/src/services/api.ts) และดู method, เส้นทาง, middleware และ controller ของทุกกลุ่มใน [ไฟล์ routes](backend-api/src/routes)

แชทแบบสดใช้ WebSocket ของ backend เดียวกัน ไคลเอนต์ส่งข้อความยืนยันตัวตนรูปแบบ `{"type":"auth","token":"<token>"}` เมื่อเชื่อมต่อ และใช้ REST สำหรับประวัติแชทและการส่งข้อความ ดูรายละเอียดใน [WebSocket server](backend-api/src/utils/websocket.js)

## แก้ปัญหาเบื้องต้น

| อาการ | ตรวจอะไร |
| --- | --- |
| เว็บเปิดได้แต่โหลดข้อมูลไม่ได้ | รัน backend และทดสอบทั้ง `/healthz` กับ `/api/trips` ตรวจ proxy พอร์ต 3000 หรือ URL ที่ลงท้ายด้วย `/api` ถ้าเว็บแยก host |
| API แจ้งว่าไม่มีตาราง | ตรวจว่ารัน migrations บนฐานข้อมูลเดียวกับที่ runtime เชื่อมต่อ แล้วตรวจด้วย `npm run prisma -- migrate status` |
| สมัครได้แต่ไม่เห็น OTP หรือสมัครไม่ผ่าน | ตรวจทั้งสองค่า SendGrid, สถานะ verified sender และกล่อง spam |
| Google Sign-In แจ้ง token หรือ origin ไม่ถูกต้อง | ตรวจ Web client ID ให้ตรงกันระหว่าง frontend กับ backend ตรวจ OAuth origin ของเว็บ และตรวจ Bundle Identifier กับ callback scheme สำหรับ iOS |
| iPhone ติดต่อ backend ไม่ได้ | เปิด URL จาก iPhone เพื่อตรวจการเข้าถึง ใช้ IP ของ Mac หรือ HTTPS endpoint สำหรับเครื่องจริง |
| เปิด URL ย่อยบนเว็บที่ deploy แล้วได้ 404 | ตรวจให้ host fallback route ของแอปไปที่ `index.html` และให้คำขอ API ไป backend |
| เปิดหน้าแอดมินแล้วถูกปฏิเสธ | ตรวจสิทธิ์บัญชีในฐานข้อมูลของ environment ที่กำลังล็อกอิน แล้วเข้าสู่ระบบอีกครั้ง |

## การตรวจสอบ

ชุดทดสอบ backend ที่มีใน repo:

```bash
cd backend-api
npm run test:sessions
node tests/migrationRecovery.test.cjs
node tests/interestEncoding.test.cjs
node tests/aiTimeout.test.cjs
node tests/aiFallback.test.cjs
node tests/serverDiagnostics.test.cjs
node tests/notificationInbox.test.cjs
node tests/tripChatEvents.test.mjs
```

ชุดทดสอบและ build เว็บ:

```bash
cd web-frontend
npm run test:sessions
npm run build
```

Native ตรวจด้วย Xcode Build และทดสอบบน iPhone จริง โดยเฉพาะ animation,
keyboard, camera/face verification, image picker, lifecycle และ notification
ผล syntax/typecheck อย่างเดียวไม่ยืนยันพฤติกรรม runtime

<a id="recent-updates"></a>
## อัปเดตช่วง 8–12 พฤศจิกายน 2026

1. **iOS 26 edition:** แยกรุ่นออกจาก iOS 17 และใช้ native Liquid Glass tab/navigation
2. **Tab interactions:** เพิ่มเอฟเฟกต์ไอคอน ปรับจังหวะสลับคน และแก้ crash
   `CAAnimationImmutable` โดยตั้งค่า animation ก่อนใส่เข้า layer
3. **Brand refresh:** ใช้โลโก้รถกับกระต่าย พร้อม app/PWA icons, splash
   และ header logo ที่เล่นเมื่อกด
4. **Startup:** splash รอข้อมูลเริ่มต้นก่อนรถแล่นออก พร้อม timeout กันรอไม่จบ
5. **Layout & input:** ปรับ search/filter row, ขอบ safe area,
   หน้าสร้างทริป และการซ่อนแป้นพิมพ์
6. **Trip state:** ซิงก์รายการหลังสร้าง/เข้าร่วม/ลบ เปิดทริปใหม่ทันที
   และเพิ่ม joined trip chats ใน Messages ของ native
7. **Caching & lifecycle:** ลด Home กระพริบ จำกัด cache และยกเลิกงานที่ไม่จำเป็น
8. **Device sessions:** จำกัด 3 เครื่อง จัดการอุปกรณ์ที่ล็อกอิน และออกจากเครื่องอื่น
9. **Notifications:** คืน swipe ลบของระบบ ปรับถังขยะสีแดง
   เก็บสถานะอ่าน/ซ่อนในเครื่อง และล้างรายการทันที
10. **QA fixes:** ปรับสิทธิ์ทริป Private, การซ่อนอีเมล,
    แนบรูปแชท, สถานที่ซ้ำ, วันที่ผิดปกติ, sort List/Grid,
    accessibility label และสคริปต์ซ่อมความสนใจภาษาไทย
11. **Backend resilience:** แยก AI timeout/quota, เพิ่ม health probe
    และ diagnostics สำหรับตรวจอาการ server ช้า
12. **Promotions:** เพิ่มการตั้งค่าใน iOS และเว็บแอดมิน
    เก็บหลายโปรโมชัน เปิด–ปิดแยก เชื่อม popup เว็บหน้าแรก
    และปรับดีไซน์เว็บให้เข้ากับแบรนด์

รายการนี้สรุปงานใน source; ตรวจ deployment, migrations และผลทดสอบจริง
ก่อนถือว่าปัญหา QA แต่ละข้อปิดสมบูรณ์

Commit อ้างอิงของงานล่าสุด:

| Commit | งาน |
| --- | --- |
| `e586385` | ซิงก์สถานะทริปและรายการแชทใน native clients |
| `e3adb5a` | แก้ findings ด้าน privacy, data และ interaction จาก QA |
| `7f17124` | แก้ crash ของ Core Animation ตอนสลับไอคอนโปรไฟล์ |
| `b7617f1` | เพิ่ม promotion backend/native และรอ Home readiness ตอนเปิดแอป |
| `c3897bc` | เพิ่มเว็บแอดมินโปรโมชันและ preview |
| `a8582ca` | เพิ่ม popup เว็บและรายการโปรโมชันที่เก็บไว้ |
| `a22f25f` | ปรับ popup เว็บเป็นการ์ดโทนอุ่นและ transition ตามแบรนด์ |

<a id="known-limitations"></a>
## ข้อจำกัดและงานที่ยังต้องทำ

- **Push ตอนปิดแอปยังไม่พร้อมครบทั้งระบบ:** iOS ลงทะเบียน APNs token
  แต่เส้นทางส่งปัจจุบันใช้ Firebase/FCM ต้องเชื่อม token และ APNs credentials
  ให้ถูกต้อง รวมถึงจัดเก็บ token แยกอุปกรณ์ก่อนยืนยันการรับนอกแอปได้
- **AI ขึ้นกับ quota/provider:** โค้ดจัดการความล้มเหลวไม่ได้เพิ่ม quota
  หรือรับประกันว่าผู้ช่วย AI จะตอบได้ทุกครั้ง
- **ประวัติอ่าน/ซ่อนแจ้งเตือนบางส่วนอยู่ในเครื่อง:** ไม่เท่ากับการ sync
  read/dismiss state ข้ามอุปกรณ์ครบถ้วน โดยเฉพาะประกาศส่วนกลาง
- **โปรโมชันใช้ความถี่ในเครื่อง/browser:** ล้างข้อมูลหรือเปลี่ยนเครื่องอาจเห็นอีกครั้ง
  และการเปิด–ปิดมีผลเมื่อ client เรียกตรวจ active promotion รอบถัดไป
- **ประวัติโปรโมชันเป็นรายการที่เก็บไว้:** ยังไม่ใช่ audit log ทุกเวอร์ชัน
  และยังไม่มีรายงานยอด impression/click
- **Production validation ยังจำเป็น:** หน้าเว็บโปรโมชันล่าสุดยังไม่ได้ยืนยัน
  production build/runtime ใน environment ที่ไม่มี Node/npm
- **เนื้อหาเอกสารเก่าบางส่วน:** README ย่อยและ deployment config เดิม
  อาจอ้างขั้นตอนรุ่นก่อน ให้เทียบกับโครงสร้างและ scripts ปัจจุบันก่อนใช้

## เอกสารเพิ่มเติม

- [iOS 26 edition](native-ios26/README.md)
- [iOS compatible edition](native-ios/README.md)
- [Brand assets](branding/README.md)

---

<div align="center">
  <img src="branding/Logo.png" alt="" width="72" />
  <p><strong>GoWithUs</strong> · แพลตฟอร์มที่เชื่อมโยงผู้คนมาเป็นเพื่อนกัน</p>
  <p>Developed by Worakan P.</p>
</div>
