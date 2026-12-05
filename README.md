# Auto Role Code — Give New Members a Role on Join

> Ready Discord.js code that gives every new member a role the moment they join the server, with a separate option for bots, a check that the role exists and sits below the bot's role, and clear console warnings when something is wrong.

[🌐 Live page / صفحة المشروع](https://ahmadds.qzz.io/w/auto-role)

**Language:** JavaScript  
`Discord` `Discord.js` `Auto Role` `Events` `Bot` `Code`

## 🚀 Setup
1. Copy the code into a `guildMemberAdd.js` file inside the `events` folder of your bot project, and make sure your event loader passes the member to `execute`
2. Enable «Server Members Intent» in the Discord Developer Portal under Bot, and add `GatewayIntentBits.GuildMembers` to your bot's intents
3. Replace `ROLE_ID` with the role's ID, and make sure the bot's role is above it and it has Manage Roles
4. Start it with the {{Run command}} and test by joining the server with a second account

```bash
# Run command
node index.js
```

## 🚀 طريقة التشغيل
1. انسخ الكود وضعه في ملف `guildMemberAdd.js` داخل مجلد `events` في مشروع البوت، وتأكد إن نظام تحميل الأحداث يمرر العضو لدالة `execute`
2. فعّل «Server Members Intent» من Discord Developer Portal ← Bot، وأضف `GatewayIntentBits.GuildMembers` إلى الـ intents في كود البوت
3. بدّل `ROLE_ID` بآيدي الرتبة، وتأكد إن رتبة البوت أعلى منها وعنده صلاحية Manage Roles
4. شغّل المشروع عن طريق {{أمر التشغيل}} وجرّب بدخول حساب ثاني للسيرفر

## 💻 Code

See [`guildMemberAdd.js`](guildMemberAdd.js).

## 📝 بالعربي

**كود رتبة تلقائية للأعضاء الجدد**

كود Discord.js جاهز يعطي كل عضو جديد رتبة تلقائياً لحظة دخوله السيرفر، مع خيار منفصل للبوتات، وفحص إن الرتبة موجودة وإن رتبة البوت فوقها، ورسائل واضحة في الكونسول لو في مشكلة.

---
Made with ❤️ — more projects at https://ahmadds.qzz.io

📦 [All versions / كل الإصدارات](https://github.com/lnmx7/auto-role/releases)
