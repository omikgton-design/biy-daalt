# 🗂 Портфолио — Тохируулах заавар

## Файлын бүтэц
```
portfolio/
├── index.html     ← Үндсэн сайт
├── admin.html     ← Админ хэсэг
├── vercel.json    ← Vercel тохиргоо
└── README.md
```

---

## 1️⃣ Firebase тохируулах

### Firebase Console дээр:
1. https://console.firebase.google.com → **"Add project"**
2. Проектийн нэр оруулж үүсгэ

### Firestore Database:
1. Зүүн цэснээс **Firestore Database** → **"Create database"**
2. **"Start in test mode"** сонго (дараа нь rules тохируулна)
3. Байршил сонго → **"Enable"**

### Authentication:
1. **Authentication** → **"Get started"**
2. **Sign-in method** → **"Email/Password"** → Enable
3. **Users** → **"Add user"** → өөрийн имэйл + нууц үг оруул

### Firebase Config авах:
1. **Project Settings** (⚙️) → **"Your apps"** → **`</>`** (Web app)
2. Аппын нэр оруул → Register
3. `firebaseConfig` объектыг хуулж ав

---

## 2️⃣ Config кодонд оруулах

**index.html** болон **admin.html** хоёрт `YOUR_API_KEY` гэх мэт утгуудыг солих:

```javascript
const firebaseConfig = {
  apiKey: "AIzaSy...",          // ← ЭНД СОЛИХ
  authDomain: "myapp.firebaseapp.com",
  projectId: "myapp-12345",
  storageBucket: "myapp-12345.appspot.com",
  messagingSenderId: "123456789",
  appId: "1:123456789:web:abc..."
};
```

⚠️ Хоёр файл хоёуланд нь ижил config оруулах!

---

## 3️⃣ Vercel дээр deploy хийх

### GitHub-т push:
```bash
git add .
git commit -m "portfolio site"
git push
```

### Vercel дээр:
1. https://vercel.com → GitHub-аар нэвтэр
2. **"New Project"** → өөрийн репо сонго
3. **"Deploy"** → дуустал хүлээ

---

## 4️⃣ Adminаар нэвтрэх

`https://таны-сайт.vercel.app/admin` → имэйл + нууц үгээр нэвтэр

### Нэмэх боломжтой зүйлс:
- **Профайл** — нэр, мэргэжил, bio, холбоо барих
- **Ур чадвар** — нэмэх/устгах
- **Портфолио** — ажлуудаа нэмэх
- **Мессежүүд** — холбоо барих формоор ирсэн мессежүүдийг харах

---

## 5️⃣ Firestore Security Rules (сайтаа нийтэлсний дараа)

Firebase Console → Firestore → **Rules** дотор:
```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // Нийтэд уншихад зөвшөөрнө
    match /profile/{doc} { allow read: if true; allow write: if request.auth != null; }
    match /skills/{doc}  { allow read: if true; allow write: if request.auth != null; }
    match /portfolio/{doc}{ allow read: if true; allow write: if request.auth != null; }
    // Мессеж бичих зөвшөөрнө, харин зөвхөн admin уншина
    match /messages/{doc}{ allow create: if true; allow read, update, delete: if request.auth != null; }
  }
}
```
# biy-daalt
