# MK VIP MANIK BROWSER — Android App (Kotlin + Multi-Profile WebView)

এই প্রজেক্টে **৪টি আলাদা Messenger / Facebook আইডি একসাথে লগইন ও কল করার জন্য** আসল Android `WebView` Multi-Profile সাপোর্ট (`androidx.webkit:webkit:1.12.1`) যুক্ত করা হয়েছে।

## কী কী আছে
- **৪টি সম্পূর্ণ আলাদা সেশন/কুকি প্রোফাইল** (`mk_vip_slot_1` থেকে `mk_vip_slot_4`)
- **Obsidian & Burnished Gold VIP ডিজাইন** (`Gold`, `Coral`, `Jade`, `Indigo` প্যান কালার)
- **আসল WebRTC অডিও ও ক্যামেরা পারমিশন** (Messenger কলের জন্য)
- **Bottom Call Controls**: `Pick Up`, `End #1..#4`, `End All`, এবং `Mic ON / Muted`
- **One-tap Grid / Fullscreen টগল**, **URL Dialog**, **Back / Reload**, এবং **Next ⇄** সুইচ

## APK কীভাবে বানাবেন

### পদ্ধতি ১: Android Studio দিয়ে (PC)
1. Download করা ZIP ফাইলটি Extract করুন।
2. **Android Studio** খুলে `Open` -> এই ফোল্ডারটি সিলেক্ট করুন।
3. Gradle Sync শেষ হলে `Build` → `Build Bundle(s) / APK(s)` → `Build APK(s)` ক্লিক করুন।
4. তৈরি হওয়া `app-debug.apk` ফোনে ইনস্টল করুন।

### পদ্ধতি ২: PC ছাড়া GitHub Actions দিয়ে
1. এই ফোল্ডারের সব ফাইল একটি নতুন GitHub রিপোজিটরিতে আপলোড করুন।
2. রিপোজিটরির **Actions** ট্যাবে গিয়ে `Build Debug APK` রান করুন।
3. বিল্ড শেষ হলে `MK-VIP-MANIK-BROWSER-debug-apk` ডাউনলোড করে ফোনে ইনস্টল করুন।

> **নোট**: ৪টি আলাদা সেশন ব্যবহারের জন্য ফোনে আপডেটেড **Android System WebView** ইনস্টল থাকতে হবে।
