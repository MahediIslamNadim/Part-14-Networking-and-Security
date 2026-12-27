# Lesson 10: STRIDE Threat Modeling, Red Team বনাম Blue Team ও IoT/ESP Security Architecture

> **এক লাইনের মূল কথা:** হ্যাক হওয়ার পর কান্নাকাটি করার চেয়ে সিস্টেম বানানোর আগেই চোরের চোখ দিয়ে প্রতিটি দুর্বলতা খুঁজে বের করে বন্ধ করার নামই **Threat Modeling**—আর এই চিন্তাধারা একজন সাধারণ কোডারকে প্রকৃত **Security Architect**-এ পরিণত করে।

| মেটাডেটা | বিবরণ |
| :--- | :--- |
| **Repo Part** | `Part-14-Networking-and-Security` |
| **Difficulty Tier** | `Zero Level থেকে Cybersecurity Architecture Mastery` |
| **আনুমানিক সময়** | ৩০ মিনিট গভীর পাঠ + ২০ মিনিট Python অডিট ও ৳০ এক্সপেরিমেন্ট |
| **পূর্বশর্ত (Prerequisites)** | [Lesson 09: SSH Hardening, Fail2Ban, DDoS Protection ও API Security](../09-web-security-and-hardening/lesson-09-ssh-hardening-fail2ban-ddos-protection-and-api-security.md) |
| **সংশ্লিষ্ট অন্যান্য Part** | `Part-04-Faith-Ethics-Character`, `Part-05-Game-Theory-and-World`, `Part-07-PCB-and-Embedded`, `Part-13-Operating-Systems` |
| **Audio / Read-Aloud Script** | [`lesson-10-audio-script.txt`](./lesson-10-audio-script.txt) |

---

## ১. The Hook (বাস্তব ধাঁধা ও প্রচলিত ভুল ধারণা)

### বাস্তব দৃশ্যপট
২০১৭ সালে উত্তর আমেরিকার একটি বিশাল ক্যাসিনোর হাই-সিকিউরিটি ব্যাংক-মানের ডাটাবেস হ্যাক হয়ে গেল—আর জানো হ্যাকাররা কোন পথ দিয়ে ঢুকেছিল? বিশাল ফায়ারওয়াল ভেঙে নয়, বরং লবিতে রাখা একটি **স্মার্ট অ্যাকুরিয়ামের থার্মোমিটার (IoT সেন্সর)** দিয়ে! থার্মোমিটারটি একই Wi-Fi নেটওয়ার্কে যুক্ত ছিল এবং সেটির ডিফল্ট পাসওয়ার্ড বদলানো হয়নি!

### প্রচলিত ভুল ধারণা (Common Myth)
- **ভুল ধারণা ১:** "আমার ছোট ওয়েবসাইট বা ঘরের `ESP` স্মার্ট সুইচ কে হ্যাক করতে আসবে?" — **আসল সত্য:** হ্যাকাররা হাতে বসে তোমাকে টার্গেট করে না—স্বয়ংক্রিয় বট (`Automated Scanners`) প্রতি মিনিটে ইন্টারনেটের কোটি কোটি IP স্ক্যান করে দুর্বল পাসওয়ার্ড বা খোলা পোর্ট পেলেই দখল করে নেয়!
- **ভুল ধারণা ২:** "সিকিউরিটি হলো সব কাজ শেষ হওয়ার পর শেষে একটা অ্যান্টিভাইরাস বা তালা লাগিয়ে দেওয়া।" — **আসল সত্য:** সিকিউরিটি হলো বাড়ির নকশার (`Architecture`) অংশ—বাড়ি বানানোর আগেই ভাবতে হয় কোন জানালায় গ্রিল লাগবে!

---

## ২. ELI5 ও Read-Aloud Layer (৫ বছরের শিশু ও একদম নতুনদের জন্য)

### সহজ গল্প: বাড়ি বানানোর আগে চোরের চোখ ও চোর-পুলিশ মহড়া
ধরো, তুমি তোমার স্বপ্নের নতুন বাড়ি বানাচ্ছো। ইট-সিমেন্ট গাথার আগেই তুমি বাড়ির নকশাটা (`Blueprint`) টেবিলে বিছিয়ে বসলে এবং নিজেকে প্রশ্ন করলে:
- "আমি যদি চোর হতাম, তবে কি সামনের মজবুত গেট ভাঙতাম, নাকি পেছনের খোলা ছাদ দিয়ে ঢুকতাম?"
- "কোনো অতিথি যদি দারোয়ানকে নকল পরিচয়পত্র (`Spoofing`) দেখায়, তবে দারোয়ান কীভাবে ধরবে?"
- "চোর যদি ঘরে ঢুকেও পড়ে, তবুও কি সে টাকা-পয়সার সিন্দুক (`Encryption`) খুলতে পারবে?"

সিস্টেম বানানোর আগেই কাগজে-কলমে এই প্রশ্নগুলো করার নামই **Threat Modeling**! আর বাড়ি বানানো হয়ে গেলে তোমার নিজেরই দুটি বন্ধুত্বপূর্ণ দল মিলে মহড়া দেয়:
- **Red Team (আক্রমণকারী মহড়া দল):** এরা বন্ধুত্বপূর্ণ নৈতিক হ্যাকার—অনুমতি নিয়ে আসল হ্যাকারের মতোই বাড়িতে ঢোকার চেষ্টা করে দুর্বলতা বের করে।
- **Blue Team (প্রতিরক্ষা দল / SOC):** এরা সিসিটিভি, অ্যালার্ম আর লগ দেখে Red Team-কে ধরে ফেলে এবং দুর্বলতাগুলো সারিয়ে তোলে।
- **Purple Team:** Red আর Blue যখন এক টেবিলে বসে একে অপরকে শেখায় কীভাবে প্রতিরক্ষা আরও নিখুঁত করা যায়!

### Mentor / Parent Read-Aloud সংলাপ
> "তুমি জানো, বড় বড় ব্যাংক আর টেক কোম্পানিগুলো নিজেরাই ভালো হ্যাকারদের (Red Team) বেতন দেয় যাতে তারা নিজেদের সিস্টেমে ছিদ্র খুঁজে বের করে! কারণ খারাপ লোক সেই ছিদ্র খুঁজে পাওয়ার আগে ভালো লোক খুঁজে পেলে সবার টাকা ও তথ্য নিরাপদ থাকে!"

*(পুরো অডিও গল্পের জন্য [`lesson-10-audio-script.txt`](./lesson-10-audio-script.txt) দেখুন।)*

---

## ৩. First Principles Breakdown (গোড়া থেকে যুক্তি)

### ৩.১ STRIDE Threat Modeling ফ্রেমওয়ার্ক (৬টি মূল হুমকি)
মাইক্রোসফটের তৈরি বিশ্বখ্যাত **STRIDE** মডেলের মাধ্যমে যেকোনো অ্যাপ, সার্ভার বা `ESP` ডিভাইসের হুমকি ৬টি ভাগে ভাগ করে সহজেই ধরা যায়:
1. **S — Spoofing (ছদ্মবেশ ধারণ):** অন্য কারো পরিচয় নকল করা (যেমন নকল Wi-Fi বা চুরি করা পাসওয়ার্ড)। সমাধান: **Authentication (MFA / SSH Key / Certificates)**।
2. **T — Tampering (তথ্য বিকৃত করা):** পথে ডাটা বা `ESP` ফার্মওয়্যার বদলে দেওয়া। সমাধান: **Integrity (HTTPS/TLS, Digital Signatures, Signed OTA)**।
3. **R — Repudiation (অস্বীকার করা):** কোনো কাজ করে পরে বলা "আমি এটা করিনি!" সমাধান: **Tamper-Proof Audit Logs**।
4. **I — Information Disclosure (গোপন তথ্য ফাঁস):** ডাটাবেস বা Wi-Fi পাসওয়ার্ড চুরি হওয়া। সমাধান: **Confidentiality (Encryption at Rest & in Transit)**।
5. **D — Denial of Service (সেবা অচল করা):** অতিরিক্ত রিকোয়েস্ট পাঠিয়ে সার্ভার বা সেন্সর হ্যাং করানো। সমাধান: **Availability (Rate Limiting, Firewall, Redundancy)**।
6. **E — Elevation of Privilege (অবৈধ ক্ষমতা দখল):** সাধারণ ইউজার হয়ে অ্যাডমিন (`root`) হয়ে যাওয়া। সমাধান: **Least Privilege Authorization**।

### ৩.২ IoT ও `ESP` Security-র ৪টি সোনালি নিয়ম
1. **কখনোই পাসওয়ার্ড বা API Key গিটহাবে পুশ নয়** (`secrets.h` কে `.gitignore`-এ রাখো)।
2. **MQTT-এর বদলে MQTTS (TLS) ও HTTPS ব্যবহার করো**, যাতে Wi-Fi-এর বাতাস থেকে কেউ ডাটা পড়তে না পারে।
3. **IoT VLAN / Guest Network Segmentation:** ঘরের `ESP` ও স্মার্ট বাল্বগুলোকে আলাদা গেস্ট Wi-Fi নেটওয়ার্কে রাখো—যাতে কোনো সস্তা IoT ডিভাইস হ্যাক হলেও তোমার ল্যাপটপ বা ব্যাংকিং ফোনে ঢুকতে না পারে!
4. **Signed OTA ও Secure Boot:** অজানা উৎস থেকে কেউ যেন তোমার `ESP`-তে ক্ষতিকর ফার্মওয়্যার পুশ করতে না পারে।

```mermaid
flowchart TD
    A["নতুন সিস্টেম / ESP / Web App ডিজাইন"] --> B["STRIDE Threat Modeling (৬টি হুমকি খোঁজা)"]
    B --> C["Defense-in-Depth প্রয়োগ (Auth, TLS, VLAN, Least Privilege)"]
    C --> D["Red Team (অনুমোদিত Penetration Test)"]
    D --> E["Blue Team / SOC (Logs, SIEM, Alert & Patch)"]
    E --> F["Purple Team রিভিউ -> আরও শক্তিশালী Architecture"]
    F --> B
```

---

## ৪. Deep Science, Math & Engineering Layer (বড় শিক্ষার্থী ও মেন্টরের জন্য)

### ৪.১ Risk Quantification (ঝুঁকির অঙ্ক)
সব নিরাপত্তা হুমকি সমান জরুরি নয়। প্রকৌশলীরা প্রথমে **Risk Score** হিসাব করে সবচেয়ে বড় বিপদ আগে ঠিক করেন:
$$\text{Risk Score} = \text{Likelihood (1–5)} \times \text{Impact (1–5)}$$
- `20–25 (Critical)`: সাথে সাথে ঠিক করতে হবে (যেমন: গিটহাবে ফাঁস হওয়া অ্যাডমিন API Key)।
- `10–19 (High)`: দ্রুত সমাধান জরুরি (যেমন: আনএনক্রিপ্টেড `HTTP` লগইন)।
- `1–9 (Low/Medium)`: পরিকল্পিতভাবে আপডেট করো।

### ৪.২ Python কোড: STRIDE Threat Risk Analyzer ও Automated Priority Sorter

```python
threats = [
    {"id": "T1", "stride": "Information Disclosure", "issue": "GitHub-এ Hardcoded Wi-Fi/API Key", "likelihood": 5, "impact": 5},
    {"id": "T2", "stride": "Spoofing", "issue": "ESP Web Server-এ কোনো পাসওয়ার্ড নেই", "likelihood": 4, "impact": 4},
    {"id": "T3", "stride": "Denial of Service", "issue": "API-তে Rate Limiting নেই", "likelihood": 4, "impact": 3},
    {"id": "T4", "stride": "Tampering", "issue": "Unsigned OTA Firmware Update", "likelihood": 3, "impact": 5},
    {"id": "T5", "stride": "Repudiation", "issue": "Admin Login Audit Log রাখা হয় না", "likelihood": 2, "impact": 3},
]

# Risk Score (Likelihood x Impact) অনুযায়ী বড় থেকে ছোট সাজানো
ranked = sorted(threats, key=lambda x: x["likelihood"] * x["impact"], reverse=True)

print("র‍্যাংক | স্কোর | STRIDE ক্যাটাগরি        | নিরাপত্তা দুর্বলতা")
print("-" * 78)
for idx, t in enumerate(ranked, 1):
    score = t["likelihood"] * t["impact"]
    print(f"  #{idx}  |  {score:2d}  | {t['stride']:22s} | {t['issue']}")
```

### ৪.৩ STRIDE সম্পূর্ণ রেফারেন্স ও প্রতিরক্ষা টেবিল

| STRIDE | কোন নিরাপত্তা গুণ ভাঙে? | বাস্তব উদাহরণ | কার্যকর প্রতিরক্ষা (Mitigation) |
| :--- | :--- | :--- | :--- |
| **Spoofing** | Authentication | ফিশিং ইমেইল বা নকল ডিভাইস আইডি | MFA, Passkeys, Client Certificates |
| **Tampering** | Integrity | ম্যান-ইন-দ্য-মিডল ডাটা পরিবর্তন | TLS/HTTPS, HMAC, Signed Firmware |
| **Repudiation** | Non-Repudiation | হ্যাকার লগ মুছে প্রমাণ নষ্ট করা | রিমোট Append-Only SIEM লগ |
| **Info Disclosure** | Confidentiality | পাসওয়ার্ড বা ব্যক্তিগত ছবি ফাঁস | AES-256 Encryption, Secrets Manager |
| **Denial of Service** | Availability | DDoS অ্যাটাক করে সাইট ডাউন করা | Cloudflare, Rate Limiting, Auto-Scaling |
| **Elevation of Priv.** | Authorization | সাধারণ ইউজারের অ্যাডমিন প্যানেল খোলা | RBAC, Least Privilege, Input Validation |

### ৪.৪ প্রকৌশলের সূক্ষ্ম সীমাবদ্ধতা (Edge Cases)
1. **Physical Access Game Over:** একটি `ESP` ডিভাইস যদি খোলা মাঠের খুঁটিতে লাগানো থাকে, তবে কেউ ল্যাপটপ ও USB ক্যাবল লাগিয়ে ফ্ল্যাশ মেমোরি ডাম্প করে নিতে পারে—যদি না `Flash Encryption` ও `Secure Boot` চালু থাকে!
2. **Supply Chain Poisoning:** তোমার নিজের কোড ১০০% নিরাপদ হলেও যদি তুমি অজানা কোনো তৃতীয় পক্ষের ভুয়া `npm` বা `pip` লাইব্রেরি ইনস্টল করো, তবে সেখান থেকেই ম্যালওয়্যার ঢুকে পড়তে পারে। তাই সবসময় অফিসিয়াল প্যাকেজ যাচাই ও পিন (`Lockfile`) করে ব্যবহার করতে হয়।

---

## ৫. Game Theory ও বিশ্বদৃষ্টি (Game Theory & World Lens)

| পরিস্থিতি | গেম থিওরির মূল ধারণা | বাস্তব ফলাফল |
| :--- | :--- | :--- |
| **আক্রমণকারী বনাম প্রতিরক্ষাকারী** | **Asymmetric Game (Attacker Needs 1 Hole)** | হ্যাকারের সফল হতে মাত্র ১টি দুর্বলতা লাগে, আর ডিফেন্ডারকে ১০০টি দরজাই পাহারা দিতে হয়—তাই **Defense-in-Depth** (একাধিক স্তর) অপরিহার্য। |
| **Bug Bounty প্রোগ্রাম (Google/Meta/Microsoft)** | **Mechanism Design (Aligning Incentives)** | কোম্পানিগুলো দক্ষ হ্যাকারদের বাগ রিপোর্ট করার জন্য বড় পুরস্কার দেয়—ফলে হ্যাকাররা অপরাধী হওয়ার বদলে প্রতিরক্ষার অংশ হয়ে যায়! |

---

## ৬. Ethical & Moral Anchor (ধার্মিকতা, নৈতিকতা ও বিনয়)

সাইবার সিকিউরিটি শেখার সবচেয়ে গুরুত্বপূর্ণ ও অলঙ্ঘনীয় নৈতিক সীমারেখা হলো **অনুমতি (Authorization)**:
- অন্য কারো ওয়াই-ফাই, ওয়েবসাইট, সার্ভার বা অ্যাকাউন্টে মালিকের **লিখিত অনুমতি ছাড়া** স্ক্যান করা, পাসওয়ার্ড ভাঙার চেষ্টা করা বা প্রবেশ করা ইসলামের দৃষ্টিতে গোপনীয়তা লঙ্ঘন ও জুলুম এবং দেশের আইনে গুরুতর অপরাধ।
- সাইবার সিকিউরিটি জ্ঞান ব্যবহার করবে কেবল নিজের ল্যাব, অনুমোদিত প্রজেক্ট, Bug Bounty এবং মানুষের তথ্য ও সম্পদ রক্ষা করার জন্য!

---

## ৭. Ultra-Creativity & Cross-Domain Synthesis (জিনিয়াস সংযোগ)

- **নিজের AI Cyber-Audit ও Blue-Team ল্যাব:** তুমি যদি কোনো অটোমেটেড সাইবার-অডিট এজেন্ট বা `ESP` স্মার্ট হোম সিস্টেম তৈরি করো, তবে প্রতিবার নতুন ফিচার যোগ করার আগে একটি ৫ মিনিটের **STRIDE Checklist** চালিয়ে নাও এবং রিমোট লগিং চালু রাখো—এতে তুমি নিজেই নিজের সিস্টেমের Purple Team হয়ে উঠবে!

---

## ৮. Build-from-Scratch / পর্যবেক্ষণ চ্যালেঞ্জ (৳০ হোম এক্সপেরিমেন্ট)

### 🧪 ৳০ হোম এক্সপেরিমেন্ট: নিজের ডিজিটাল জীবনের STRIDE Threat Model
**উপকরণ:** একটি সাদা কাগজ ও কলম।
1. কাগজের ওপরে তোমার সবচেয়ে গুরুত্বপূর্ণ ৩টি ডিজিটাল সম্পদ লেখো: **(১) মেইন ইমেইল/গুগল অ্যাকাউন্ট**, **(২) ঘরের Wi-Fi রাউটার**, এবং **(৩) তোমার GitHub / ব্যাংকিং অ্যাপ**।
2. প্রতিটি সম্পদের পাশে STRIDE-এর ৩টি প্রশ্ন করে উত্তর লেখো:
   - **Spoofing:** এখানে কি ২-ধাপ নিরাপত্তা (`2FA / Passkey`) চালু আছে? নাকি দুর্বল পাসওয়ার্ড?
   - **Information Disclosure:** আমার Wi-Fi রাউটারের অ্যাডমিন পাসওয়ার্ড কি এখনো ফ্যাক্টরি ডিফল্ট (`admin/admin`) আছে?
   - **Availability:** ফোনটা আজ হারিয়ে গেলে আমার ছবি ও ব্যাকআপ কোড কি আমি ফিরে পাব?
3. যে জায়গাটির Risk Score সবচেয়ে বেশি (`Likelihood x Impact`), আজই সেটি ঠিক করে ফেলো!

---

## ৯. নিজেকে যাচাই করো (Self-Check Questions)

1. **STRIDE**-এর ৬টি অক্ষরের পূর্ণরূপ কী এবং প্রতিটি কোন নিরাপত্তা হুমকিকে বোঝায়?
2. **Red Team**, **Blue Team** এবং **Purple Team**-এর কাজের মধ্যে পার্থক্য কী?
3. ঘরের `ESP` বা স্মার্ট IoT ডিভাইসগুলোকে আলাদা **Guest Wi-Fi / VLAN**-এ রাখা বুদ্ধিমানের কাজ কেন?
4. **Bug Bounty** প্রোগ্রাম কীভাবে Game Theory ব্যবহার করে সাইবার অপরাধ কমায়?

---

## ১০. Mastery Checklist ও নেভিগেশন

- [ ] আমি যেকোনো অ্যাপ বা `ESP` প্রজেক্টের জন্য ৬-ধাপ STRIDE Threat Model তৈরি করতে পারি।
- [ ] আমি Red Team, Blue Team, Purple Team এবং Defense-in-Depth-এর ভূমিকা বুঝি।
- [ ] আমি IoT Security-র ৪টি সোনালি নিয়ম (No Hardcoded Secrets, TLS, VLAN, Signed OTA) মেনে চলি।
- [ ] আমি নিজের ডিজিটাল অ্যাকাউন্ট ও রাউটারের ৳০ STRIDE অডিট সম্পন্ন করেছি।

| পূর্ববর্তী অধ্যায় | মূল সূচিপত্র | পরবর্তী অধ্যায় |
| :--- | :--- | :--- |
| [Lesson 09: SSH Hardening, Fail2Ban, DDoS Protection ও API Security](../09-web-security-and-hardening/lesson-09-ssh-hardening-fail2ban-ddos-protection-and-api-security.md) | [Part 14 README](../README.md) \| [Master Index](https://github.com/MahediIslamNadim/Part-00-Master-Index) | আসছে |
