# local-run-guide (VS Code Setup Guide)

इस गाइड की मदद से आप इस प्रोजेक्ट को अपने कंप्यूटर पर VS Code में आसानी से चला सकते हैं।
This guide will help you run this project locally on your machine using VS Code.

---

## 🛠️ Step 1: Export Project from AI Studio (प्रोजेक्ट को एक्सपोर्ट करें)
1. AI Studio UI के ऊपर दायें कोने (Top-Right) में **Settings** (या **Export**) मेनू पर जाएं।
2. **Export as ZIP** या **Export to GitHub** चुनें और प्रोजेक्ट फाइल्स को अपने कंप्यूटर पर डाउनलोड/सेव कर लें।
3. ZIP फ़ाइल को अपने कंप्यूटर पर किसी फोल्डर में अनज़िप (extract) करें।

---

## 💻 Step 2: Open in VS Code (VS Code में ओपन करें)
1. VS Code खोलें।
2. **File > Open Folder** पर जाएं और उस फोल्डर को चुनें जहाँ आपने प्रोजेक्ट को अनज़िप किया है।

---

## 📦 Step 3: Install Dependencies (डिपेंडेंसीज इंस्टॉल करें)
यह प्रोजेक्ट Node.js और npm का उपयोग करता है। प्रोजेक्ट शुरू करने से पहले:
1. सुनिश्चित करें कि आपके कंप्यूटर पर **Node.js** (v18 या इससे नया) इंस्टॉल है। आप [nodejs.org](https://nodejs.org/) से इसे डाउनलोड कर सकते हैं।
2. VS Code में टर्मिनल खोलें (**Ctrl+`** या **Terminal > New Terminal**)।
3. टर्मिनल में निम्नलिखित कमांड चलाएँ:
   ```bash
   npm install
   ```
   *इससे आपके प्रोजेक्ट के लिए सभी आवश्यक पैकेजेस (जैसे React, Tailwind, Firebase, Recharts आदि) इंस्टॉल हो जाएंगे।*

---

## 🔑 Step 4: Configure Environment Variables (कन्फ़िगरेशन सेटअप)
प्रोजेक्ट में पहले से ही एक डिफ़ॉल्ट Firebase configuration `firebase-applet-config.json` में मौजूद है। यदि आप **अपना खुद का Firebase प्रोजेक्ट** उपयोग करना चाहते हैं, तो:

1. रूट डायरेक्टरी में `.env.example` की एक कॉपी बनाएं और उसका नाम `.env` रखें।
2. [Firebase Console](https://console.firebase.google.com/) में एक नया प्रोजेक्ट बनाएं और **Cloud Firestore** डेटाबेस सक्रिय करें।
3. अपने प्रोजेक्ट की Web App configuration डिटेल्स को `.env` फ़ाइल में भरें:
   ```env
   VITE_FIREBASE_API_KEY="your-api-key"
   VITE_FIREBASE_AUTH_DOMAIN="your-auth-domain"
   VITE_FIREBASE_PROJECT_ID="your-project-id"
   VITE_FIREBASE_STORAGE_BUCKET="your-storage-bucket"
   VITE_FIREBASE_MESSAGING_SENDER_ID="your-messaging-sender-id"
   VITE_FIREBASE_APP_ID="your-app-id"
   VITE_FIREBASE_MEASUREMENT_ID="your-measurement-id"
   VITE_FIREBASE_FIRESTORE_DATABASE_ID="(default)" # या आपका कस्टमाइज्ड डेटाबेस आईडी
   ```

---

## 🔥 Step 5: Firebase Security Rules (सिक्योरिटी रूल्स डालें)
सुरक्षित और सही तरीके से काम करने के लिए, प्रोजेक्ट के रूट में मौजूद `firestore.rules` फ़ाइल के नियमों को अपने Firebase Console में डालें:
1. Firebase Console में **Firestore Database** > **Rules** टैब पर जाएं।
2. इस प्रोजेक्ट की `firestore.rules` फ़ाइल की सामग्री को कॉपी करें और वहाँ पेस्ट करें।
3. **Publish** बटन पर क्लिक करें।

---

## 🚀 Step 6: Start Local Server (लोकल सर्वर शुरू करें)
अब आप प्रोजेक्ट को चलाने के लिए पूरी तरह तैयार हैं! टर्मिनल में निम्नलिखित कमांड चलाएं:
```bash
npm run dev
```

सर्वर चालू होने के बाद:
- ब्राउज़र में **`http://localhost:3000`** (या टर्मिनल में दिखाए गए पोर्ट) को खोलें।
- अब आप स्थानीय रूप से (locally) बदलाव कर सकते हैं और वे तुरंत ब्राउज़र में दिखेंगे (Hot Reloading)!

---

## 🏗️ Step 7: Build for Production (प्रोडक्शन बिल्ड)
जब आपका काम पूरा हो जाए और आप इसे डिप्लॉय करना चाहें, तो प्रोडक्शन रेडी फाइल्स बनाने के लिए यह कमांड चलाएं:
```bash
npm run build
```
यह कमांड `dist/` फ़ोल्डर में सभी कम्पाइल की हुई HTML, JS, और CSS फाइल्स बना देगी।

---

### ❓ Troubleshooting (समस्या निवारण)
- **HMR WebSocket Error in Console:** अगर आपको कंसोल में `[vite] failed to connect to websocket` एरर दिखे, तो चिंता न करें, लोकल रन में यह सामान्यतः सही चलता है। AI Studio के रीलोड मैकेनिज्म के कारण यह कभी-कभी दिखता है।
- **Permission Denied (Firestore):** अगर डेटा लोड या सेव नहीं हो रहा है, तो जांचें कि स्टेप 5 में आपने सिक्योरिटी रूल्स सही से पब्लिश किए हैं या नहीं।
