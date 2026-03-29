# RLDL Sales Intelligence System v2.0

**Rupayan Land Development Limited — Head of Marketing Analytics**

## 🚀 ফিচার সমূহ

| মডিউল | বিবরণ |
|-------|-------|
| 📊 ড্যাশবোর্ড | মূল KPI, চার্ট, সাপ্তাহিক সারসংক্ষেপ |
| 📋 সাপ্তাহিক পারফর্মেন্স | সকল ২৭ জন কর্মীর ভিজিট, SGL, সেল, বোনাস |
| 🎯 লিড ট্র্যাকার | SGL ও MGL লিড এন্ট্রি, ক্লাস্টারভিত্তিক বিশ্লেষণ |
| 💰 সেল রেকর্ড | নোটশিট, কাঠা, মূল্য, SGL/MGL বিভাজন |
| 💵 মার্কেটিং কস্ট | ডলার খরচ, CPL, প্রজেক্টভিত্তিক কস্ট |
| 🃏 Card সিস্টেম | Yellow/Orange/Red Card ইস্যু ও ট্র্যাক |
| 🏆 ইনসেন্টিভ | বোনাস ক্যালকুলেটর, লিডারবোর্ড |
| 👥 এজেন্ট | প্রোফাইল পেজ, নতুন এজেন্ট যোগ |
| 💬 WhatsApp | রিপোর্ট জেনারেটর, কপি করুন |
| 📂 ডেটা আপলোড | Excel আপলোড, Google Sheets কানেক্ট |

## 📁 ফাইল স্ট্রাকচার

```
rldl-dashboard/
├── index.html              # মূল HTML
├── assets/
│   ├── style.css           # সম্পূর্ণ CSS
│   ├── data.js             # ডেটা স্টোর
│   ├── app.js              # মূল কন্ট্রোলার
│   └── modules/
│       ├── dashboard.js    # ড্যাশবোর্ড মডিউল
│       └── all-modules.js  # বাকি সব মডিউল
└── README.md
```

## 🌐 GitHub Pages-এ হোস্ট করার নিয়ম

### ধাপ ১: GitHub অ্যাকাউন্ট
1. [github.com](https://github.com) → Sign up (বিনামূল্যে)

### ধাপ ২: Repository তৈরি
1. `New repository` ক্লিক করুন
2. নাম দিন: `rldl-dashboard`
3. **Public** রাখুন (GitHub Pages-এর জন্য)
4. `Create repository` ক্লিক করুন

### ধাপ ৩: ফাইল আপলোড
1. `Add file` → `Upload files`
2. `index.html` আপলোড করুন
3. `assets/` ফোল্ডার সহ সব ফাইল আপলোড করুন
4. `Commit changes` ক্লিক করুন

### ধাপ ৪: GitHub Pages চালু করুন
1. Repository-তে `Settings` ক্লিক করুন
2. বাম দিক থেকে `Pages` সিলেক্ট করুন
3. `Branch: main` → `/ (root)` → `Save`
4. কিছুক্ষণ পর লিংক পাবেন: `https://YOUR-USERNAME.github.io/rldl-dashboard`

## 💾 ডেটা সংরক্ষণ

ডেটা browser-এর `localStorage`-এ সেভ হয়। একই ব্রাউজারে পরের দিনও ডেটা থাকবে।

**Google Sheets থেকে ভিজিট ডেটা লোড করতে:**
1. Google Form Response Sheet → File → Share → Publish to web → CSV
2. ড্যাশবোর্ডের `📂 ডেটা` ট্যাবে লিংক দিন → লোড করুন

## 📞 সাপোর্ট

Head of Marketing, Rupayan Land Development Limited
