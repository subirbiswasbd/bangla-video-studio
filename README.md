<div align="center">

# 🎬 Bangla Video Studio

**বাংলা ভয়েস থেকে মোশন গ্রাফিক্স ভিডিও।** ভয়েসের তালে ফোটা বাংলা লেখা, ৯:১৬ ভার্টিক্যাল,
TikTok · Instagram Reels · YouTube Shorts-এর জন্য।

<br>

[![Website](https://img.shields.io/badge/🌐_ওয়েবসাইট_ভিজিট_করুন-subirbiswasbd.blogspot.com-FF5722?style=for-the-badge)](https://subirbiswasbd.blogspot.com)

<br>

![License](https://img.shields.io/badge/License-MIT-2ea44f?style=flat-square)
![HTML5 Canvas](https://img.shields.io/badge/HTML5-Canvas-E34F26?style=flat-square&logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES2022-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Python](https://img.shields.io/badge/Python-3.9+-3776AB?style=flat-square&logo=python&logoColor=white)
![Node](https://img.shields.io/badge/Node.js-18+-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Video](https://img.shields.io/badge/Video-1080×1920_·_30fps-blueviolet?style=flat-square)
![Language](https://img.shields.io/badge/ভাষা-বাংলা-006A4E?style=flat-square)

<br>

[✨ বৈশিষ্ট্য](#-বৈশিষ্ট্য) ·
[🚀 দ্রুত শুরু](#-দ্রুত-শুরু) ·
[🧠 কীভাবে কাজ করে](#-কীভাবে-কাজ-করে) ·
[🧾 মাস্টার প্রম্পট](#-মাস্টার-প্রম্পট) ·
[👤 লেখক](#-লেখক)

</div>

---

## ✨ বৈশিষ্ট্য

| | বৈশিষ্ট্য | বিবরণ |
|:-:|---|---|
| 🔤 | **নিখুঁত বাংলা টাইপোগ্রাফি** | Hind Siliguri, Noto Serif Bengali, Baloo Da 2 ও Anek Bangla ফন্ট ফাইলের ভেতরেই এম্বেড করা, ইন্টারনেট ছাড়াও যুক্তাক্ষর ঠিক থাকে |
| 🎙️ | **ভয়েস-সিঙ্ক** | লেখা শব্দে শব্দে ভয়েসের তালে ফোটে। সময় আসে ট্রান্সক্রিপশন থেকে, আন্দাজে নয় |
| 🎨 | **মোশন গ্রাফিক্স** | গ্লো, পার্টিকলস, সাউন্ডবার, চ্যাট বাবল, প্রোফাইল কার্ড, পতাকা, গ্লোব, গাছ ও শেকড় |
| 🎞️ | **ফিল্ম লুক** | নরম ভিনিয়েট, হালকা গ্রেইন, ধীর জুম, মসৃণ ট্রানজিশন |
| 🌗 | **আলো-অন্ধকার থিম** | হালকা ব্যাকগ্রাউন্ডে লেখার রং নিজে থেকে গাঢ় হয়ে যায় |
| ⬇️ | **ব্রাউজার Export** | Chrome-এ এক ক্লিকে ভিডিও ডাউনলোড (MediaRecorder) |
| 🖥️ | **MP4 রেন্ডার** | Playwright + ffmpeg, H.264 + AAC, দুই ওয়ার্কারে প্যারালাল |
| 🏷️ | **ব্র্যান্ডিং** | পুরো ভিডিওজুড়ে ওয়াটারমার্ক, শেষ পাতায় অ্যানিমেটেড পরিচয় কার্ড |
| 📱 | **সেফ জোন** | অ্যাপের বাটন ও ক্যাপশনের জন্য ওপরে-নিচে জায়গা ছাড়া |

---

## 🚀 দ্রুত শুরু

### প্রয়োজনীয় টুল

| টুল | সংস্করণ |
|---|---|
| Python | 3.9+ (সাথে `numpy`) |
| Node.js | 18+ |
| ffmpeg | সাম্প্রতিক |
| Chrome / Chromium | সাম্প্রতিক |

### ধাপ ১: ক্লোন ও ইনস্টল

```bash
git clone https://github.com/subirbiswasbd/bangla-video-studio.git
cd bangla-video-studio
npm install
npx playwright install chromium
pip install numpy
```

### ধাপ ২: নিজের ফাইল দিন

`assets/` ফোল্ডারে রাখুন:

```
assets/voice.mp3     ← আপনার ভয়েস
assets/bgTeal.jpg    ← ব্যাকগ্রাউন্ড ছবি ×৩ (৯:১৬)
assets/bgRed.jpg
assets/bgFern.jpg
```

### ধাপ ৩: HTML বানান

```bash
npm run env      # ভয়েস থেকে সাউন্ডবারের ডেটা তৈরি
npm run build    # dist/video.html তৈরি
```

`dist/video.html` একটিমাত্র স্বয়ংসম্পূর্ণ ফাইল। ফন্ট, ছবি ও ভয়েস সব ভেতরে ঢোকানো।

### ধাপ ৪: দেখুন ও Export করুন

Chrome-এ ফাইলটি খুলে **▶ ভিডিও চালান** চাপুন। ডাউনলোডের জন্য **⬇ Export** চাপুন।

> ⚠️ Export-এর সময় ট্যাব খোলা রাখুন। ভিডিওর সমান সময় লাগবে।

### ধাপ ৫ (সেরা মান): MP4 রেন্ডার

```bash
bash tools/render-all.sh dist/video.html assets/voice.mp3 final.mp4 209.6
```

শেষ সংখ্যাটি ভিডিওর মোট সেকেন্ড।

<details>
<summary><b>👉 ধাপে ধাপে হাতে চালাতে চাইলে</b></summary>

```bash
node tools/render.js dist/video.html 0    3144 out/p1.mp4 &
node tools/render.js dist/video.html 3144 6288 out/p2.mp4 &
wait

printf "file 'p1.mp4'\nfile 'p2.mp4'\n" > out/list.txt
ffmpeg -f concat -i out/list.txt -c copy out/joined.mp4
ffmpeg -i out/joined.mp4 -i assets/voice.mp3 -map 0:v -map 1:a \
       -c:v copy -c:a aac -b:a 128k -movflags +faststart final.mp4
```

ফ্রেম সংখ্যা = সেকেন্ড × ৩০। ফাইল ছোট রাখতে `render.js`-এর শেষ আর্গুমেন্টে CRF দিন
(ডিফল্ট `28`; বড় সংখ্যা মানে ছোট ফাইল)। প্রায় ৩.৫ মিনিটের ভিডিও ডিফল্টে ২৫ MB-এর মধ্যে থাকে।

</details>

---

## 🧠 কীভাবে কাজ করে

```
 ভয়েস (mp3 / m4a)
      │
      ├─► ASR (Whisper) ─► বাক্য ও শব্দের সঠিক সময় ─► scenes(t)-এ বসানো
      │
      ▼
 render(t) ─► Canvas-এ ১০৮০×১৯২০ ফ্রেম
      │
      ├─► ব্রাউজারে লাইভ প্লে + Export (MediaRecorder)
      └─► Playwright ফ্রেম ক্যাপচার ─► ffmpeg ─► MP4
```

কেন্দ্রে আছে একটি **pure function**, `render(t)`: একই সময় দিলে সবসময় একই ফ্রেম আসে। এতে:

1. ভয়েসের সাথে লেখা নিখুঁতভাবে মেলানো যায়
2. যেকোনো সেকেন্ডের ফ্রেম আলাদা করে পরীক্ষা করা যায়
3. কয়েকটি ওয়ার্কারে একসাথে রেন্ডার করে সময় বাঁচে

---

## 🎨 নিজের ভিডিও বানান

সব দৃশ্য `src/template.html`-এর `scenes(t)` ফাংশনে। লেখা বসানোর মূল লাইন:

```js
C(t, শুরু, শেষ, 'লেখা', { y: 980, size: 76, f: 'serif', hl: { 'শব্দ': 'gold' } });
```

| অপশন | কাজ |
|---|---|
| `y`, `size` | উল্লম্ব অবস্থান ও অক্ষরের আকার |
| `f` | ফন্ট: `hero` (মোটা শিরোনাম), `body`, `semi`, `serif`, `anek` |
| `hl` | শব্দ হাইলাইট। রং: `white`, `gold`, `red`, `green`, `blue` |
| `spread` | কত সেকেন্ডে শব্দগুলো একে একে ফুটবে |
| `stroke`, `glow`, `grad` | আউটলাইন, আলোর আভা, গ্রেডিয়েন্ট |
| `bubble` | চ্যাট বাবলের ভেতরে লেখা |

আরও কিছু:

- ব্যাকগ্রাউন্ড বদলের সময়: `BGS` তালিকা
- হালকা ব্যাকগ্রাউন্ডের সময়: `LIGHT` তালিকা (লেখা নিজে গাঢ় হবে)
- মোট দৈর্ঘ্য: `TOT` (ভিডিও) ও `ADUR` (ভয়েস)
- শেষ পাতার পরিচয় কার্ড ও ওয়াটারমার্ক নিজের নামে বদলান

> **টিপ:** ভয়েসে সংগীত বা ইফেক্ট থাকলে বিরতি দেখে সময় ধরা যায় না। ট্রান্সক্রিপশন (Whisper) দিয়ে সময় বের করুন।

---

## 🧾 মাস্টার প্রম্পট

`prompts/master-prompt-bn.md` একটি পূর্ণাঙ্গ বাংলা প্রম্পট। কোনো AI সহকারীকে এটি এবং একটি ভয়েস দিলে সে নিজে:

- ভয়েস ট্রান্সক্রাইব করে সময় বের করে
- ইতিহাস বা বিজ্ঞানের তথ্য যাচাই করে
- স্টোরিবোর্ড ও ডিজাইন সাজায়
- ৯:১৬ MP4 এবং Export-সহ HTML বানায়
- শেষ পাতায় আপনার পরিচয় যোগ করে

প্রম্পটে **"করবেন"** ও **"কখনো করবেন না"** দুই ধরনের নিয়ম আছে, যাতে ফলাফল স্থির থাকে।
নিজের নাম, কলেজ ও লিংক বদলে নিন।

---

## ❓ সমস্যা-সমাধান

| সমস্যা | সমাধান |
|---|---|
| `ফাইল পাওয়া যায়নি ... npm install` | ফোল্ডারে `npm install` চালান |
| Export-এ ভিডিও খালি বা শব্দ নেই | কম্পিউটারে Chrome ব্যবহার করুন, ট্যাব খোলা রাখুন |
| রেন্ডারে ফন্ট ভাঙছে | `npm run build` দিয়ে HTML আবার বানান |
| MP4 অনেক বড় | CRF বাড়ান (`28` → `30`) |
| লেখা ভয়েসের আগে বা পরে আসছে | `C(t, শুরু, শেষ, ...)`-এর সময় ট্রান্সক্রিপশন দেখে ঠিক করুন |
| `ModuleNotFoundError: numpy` | `pip install numpy` |

---

## 🛣️ পরিকল্পনা

- [ ] ১৬:৯ ও ১:১ মাপ
- [ ] স্বয়ংক্রিয় ট্রান্সক্রিপশন থেকে সময় বসানো
- [ ] আরও থিম ও দৃশ্যের লাইব্রেরি
- [ ] সহজ ওয়েব ইন্টারফেস

---

## 👤 লেখক

<div align="center">

### সুবীর বিশ্বাস
**Subir Biswas**

অনার্স, রাষ্ট্রবিজ্ঞান বিভাগ · গোপালগঞ্জ সরকারি কলেজ

*ওয়েব ডেভেলপমেন্ট শিখছি এবং শিক্ষামূলক কনটেন্ট বানিয়ে সবার সাথে শেয়ার করি।*

<br>

[![Website](https://img.shields.io/badge/🌐_Website-subirbiswasbd.blogspot.com-FF5722?style=for-the-badge)](https://subirbiswasbd.blogspot.com)
[![Portfolio](https://img.shields.io/badge/Portfolio-subirbiswas.netlify.app-00C7B7?style=for-the-badge&logo=netlify&logoColor=white)](https://subirbiswas.netlify.app/)

[![TikTok](https://img.shields.io/badge/TikTok-@subirbiswasbd-000000?style=for-the-badge&logo=tiktok&logoColor=white)](https://www.tiktok.com/@subirbiswasbd)
[![Instagram](https://img.shields.io/badge/Instagram-@subirbiswasbd-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/subirbiswasbd)
[![YouTube](https://img.shields.io/badge/YouTube-@aispacesubir-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@aispacesubir)
[![X](https://img.shields.io/badge/X-@subirbiswasbd-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/subirbiswasbd)
[![GitHub](https://img.shields.io/badge/GitHub-subirbiswasbd-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/subirbiswasbd)

</div>

### আমার আরও কাজ

- 📘 **English Grammar (Bibuti Sir-এর নিয়ম):** টেন্স, ২১টি রুল, কন্ডিশনাল ও চেঞ্জিং সেন্টেন্সের বাংলা গাইড
- 🎬 **বাংলা শিক্ষামূলক ও আবেগের ভিডিও:** এই টুল দিয়ে বানানো
- 🌐 **ব্লগ:** শিক্ষামূলক পোস্ট নিয়মিত আপডেট হয়

ভিডিও বা কোড ভালো লাগলে ⭐ **Star** দিন এবং ওয়েবসাইট ভিজিট করুন। ধন্যবাদ!

---

## 🤝 অবদান রাখুন

নতুন দৃশ্য, ফন্ট বা থিমের আইডিয়া থাকলে **Pull Request** পাঠান।
সমস্যা বা প্রস্তাব জানাতে [**Issue**](../../issues/new) খুলুন।

---

## 📄 লাইসেন্স ও ব্যবহারের নিয়ম

- সোর্স কোড **MIT License**-এর অধীনে: ব্যবহার, পরিবর্তন ও বিতরণ করা যাবে, লাইসেন্স নোটিশ রেখে।
- ভয়েস, ব্যাকগ্রাউন্ড ছবি ও আপনার বানানো ভিডিওর অধিকার আপনার বা নিজ নিজ মালিকের।
- ইতিহাস বা ধর্মীয় বিষয়ে ভিডিও বানালে তথ্য নির্ভরযোগ্য সূত্র থেকে যাচাই করে নিন।

<div align="center">

<sub>বাংলায় তৈরি, বাঙালির জন্য ❤️</sub>

</div>
