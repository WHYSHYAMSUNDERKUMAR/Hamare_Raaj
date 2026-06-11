# 💌 Hamare Raaz

> **Sirf tum dono ke liye** — ek private, encrypted Android app jo couples ke liye banaya gaya hai.

---

## ✨ Features

### 🔐 Security & Privacy
- **End-to-End Encryption (AES-256-GCM)** — har message send hone se pehle encrypt hota hai
- **PBKDF2 Key Derivation** — password se ek strong cryptographic key banti hai (100,000 iterations, SHA-256), jo kabhi server par nahi jaati
- **Password-based Room Access** — dono ko same password use karna hoga; galat password se koi bhi messages nahi padh sakta
- **Password Strength Indicator** — real-time feedback: Weak → Fair → Good → Strong 💪
- **Encrypted Image Sharing** — photos bhi AES-256 se encrypt hokar bheje jaate hain
- **Lock Chat** — ek tap mein poora session lock, saari state clear
- **Encryption Toast** — har message ke saath "🔒 Message encrypted & sent!" confirmation

### 💬 Messaging
- **Real-time Messages** — Firebase Realtime Database ke through instant sync
- **Photo Sharing** — images auto-compress hokar bheje jaate hain (max 400px, JPEG quality 80%)
- **Image Lightbox** — photos tap karke fullscreen mein dekho
- **Reply to Message** — kisi bhi message ko quote karke reply karo
- **Message Reactions** — 6 emoji reactions (❤️ 😂 😮 😢 🔥 👍) long-press par
- **Copy Message** — message text ek tap mein copy karo
- **Message Delete** — apna message delete karo (doosre ke screen par bhi "🚫 deleted" dikhega)
- **Read Receipts** — ✓ sent, ✓✓ read (blue double tick)
- **Typing Indicator** — animated dots jab doosra type kar raha ho, unka avatar bhi dikhta hai
- **Date Chips** — messages ke beech date dividers (aaj, kal, exact date)
- **Auto-resize Input** — textarea apne aap bada hota hai likhte waqt
- **Push Notifications** — app background mein ho tab bhi new message ka notification aata hai

### 📹 Calls
- **Video Call** — WebRTC se seedha in-app video call, koi third-party app nahi
- **Voice Call** — sirf audio ka option bhi hai
- **Incoming Call Modal** — caller ka naam dikhta hai, 3 options: Decline / Audio / Video
- **In-call Controls** — Mic mute/unmute, Camera on/off, Call end
- **Ringtone** — Web Audio API se built-in call ringtone (koi file nahi chahiye)
- **STUN + TURN Servers** — Google STUN + OpenRelay TURN, taki different networks mein bhi call kaam kare

### 👤 Profile
- **Custom Profile Photo** — apni real photo upload karo, auto-compressed hogi
- **15 Emoji Avatars** — 🌸 💕 🦋 🌹 ✨ 🍓 🌙 ☁️ 🎀 🌺 💫 🐝 🌻 💎 🦄
- **Bio** — apne baare mein chhoti si line likho (max 80 characters)
- **In-app Profile Edit** — chat ke andar bhi naam, photo, bio update karo
- **Profile Card** — apna profile card tap karke dekho
- **Online / Offline Status** — dono ka real-time presence dikhta hai header mein

### ⏰ Disappearing Messages
Messages automatically delete ho jaate hain set time ke baad —
- ❌ Off (default)
- ⏱️ 1 Hour baad
- 🌙 24 Hours baad
- 📅 7 Days baad

### 🎨 Look & Feel
- **Dark Mode** — toggle karo menu se; preference next open pe bhi yaad rehti hai
- **5 Color Themes** — Purple, Blue, Green, Orange, Dark
- **Animated Lock Screen** — floating hearts background mein 💕
- **Loading Screen** — smooth app launch experience
- **Smooth Animations** — bubbles, modals, typing indicator sab animated

### 📱 Android App
- **Native Android APK** — Capacitor se wrapped, seedha install karo
- **Camera & Microphone Access** — video/voice call ke liye
- **Home Screen Icon** — proper app icon with 💌 branding
- **PWA Manifest** — theme color, display mode, orientation sab configured

---

## 🔒 Security

- Messages Firebase mein sirf **encrypted ciphertext** ke roop mein store hote hain — plaintext kabhi server tak nahi pahuncha
- **Encryption key sirf browser/app mein** derive hoti hai password se — Anthropic ya Firebase ko bhi access nahi
- Agar kisi ne Firebase database khol ke dekha, toh sirf gibberish milega
- Galat password daalne par messages `[🔒 encrypted]` dikhenge — koi error nahi, koi hint nahi
- **Chat Lock** karne par memory se saari keys aur naam clear ho jaate hain

---

## 📸 Screenshots

### 🔐 Lock Screen
![Lock Screen](image/login ui.png)

### 💬 Chat UI
![Chat UI](image/chat ui.png)

### 📹 Video Call
![Video Call](image/video call ui.png)

### 🌙 Dark Mode
![Dark Mode](image/all details.png)

### 👤 Profile Edit
![Profile Edit](image/profile edit ui.png)
---

## 👨‍💻 Developer

Developed with 💖 by **[Shyam Sunder Kumar](https://shyamsunder.xyz)**


---

## 📄 License

Personal / private use ke liye banaya gaya hai. Commercial use se pehle developer se contact karo.
