# Lesson 09: SSH Hardening, Fail2Ban, DDoS Protection ও API Security

> **টার্গেট লেভেল:** Zero Level থেকে Practical Server & API Security Defender  
> **সময়:** ২৫–৩০ মিনিট  
> **পূর্ববর্তী লেসন:** [Lesson 08: Wireshark, SIEM ও Incident Response](../08-soc-siem-and-incident-response/lesson-08-wireshark-network-traffic-siem-and-incident-response.md)

---

## ১. হুক ও প্রচলিত ভুল ধারণা (Hook & Common Myth)

তুমি যদি আজ একটি নতুন `Ubuntu VPS` ইন্টারনেটে চালু করো, বিশ্বাস করবে কি—মাত্র **৫ থেকে ১০ মিনিটের মধ্যেই** বিশ্বের নানা প্রান্তের স্বয়ংক্রিয় বট (`Automated Bots`) তোমার সার্ভারের `Port 22`-এ ঢোকার জন্য শত শত পাসওয়ার্ড ট্রাই করা শুরু করবে! তুমি ছোট প্রজেক্ট বানাও আর বড় কোম্পানি, ইন্টারনেটে কোনো সার্ভারই বটের চোখ এড়াতে পারে না।

- **প্রচলিত ভুল ধারণা (Common Myth):** "আমার সার্ভারটা ছোট বা নতুন, কেউ এর IP জানে না—তাই পাসওয়ার্ড দিয়ে `root` লগইন খোলা রাখলেও সমস্যা নেই।"
- **আসল সত্য:** হ্যাকাররা তোমার নাম জেনে আক্রমণ করে না; বটগুলো পুরো ইন্টারনেটের সব IP Address ২৪/৭ স্ক্যান করে। তাই সার্ভার বানানোর প্রথম ১০ মিনিটেই **SSH Hardening**, **Fail2Ban**, **Rate Limiting / DDoS Protection** এবং **API Security** সেটআপ করা বাধ্যতামূলক।

---

## ২. ELI5 গল্প ও Read-Aloud অংশ (সহজ ভাষায় বোঝা)

### গল্প: ভল্টের চাবি, গেটের দারোয়ান আর টোকেন ছাড়া দোকানে ঢোকা
ধরো, তোমার একটি মূল্যবান গুদাম আছে। সেখানে ঢোকার জন্য যদি সাধারণ ৪ সংখ্যার তালা (`Password`) দাও, তবে চোরেরা সারারাত বসে সংখ্যা ঘুরিয়ে খোলার চেষ্টা করবে। কিন্তু তুমি যদি তালা বাদ দিয়ে এমন একটি **অদ্বিতীয় ডিজিটাল চাবি (`SSH Key`)** দাও যা নকল করা অসম্ভব, তবে অনুমান করে ঢোকার সব রাস্তা চিরতরে বন্ধ!

তবুও যদি কেউ দরজায় এসে পরপর ৫ বার ভুল চাবি ঢোকানোর চেষ্টা করে, গেটের স্মার্ট দারোয়ান (**Fail2Ban**) সাথে সাথে তার ছবি তুলে ১ ঘণ্টার জন্য এলাকা থেকে ব্যান করে দেন!

আবার ধরো, ১,০০০ জন লোক একসাথে তোমার দোকানের দরজায় জটলা করে দাঁড়িয়ে গেল যেন আসল ক্রেতারা ঢুকতে না পারে—এটাই **DDoS Attack**। এটি আটকাতে দোকানের বাইরে একটি **টিকিট চেকপোস্ট (`Cloudflare` / `Rate Limiter`)** বসাতে হয়, যাতে প্রতিটি মানুষ মিনিটে নির্দিষ্ট সংখ্যক বারের বেশি রিকোয়েস্ট করতে না পারে।

### Read-Aloud অংশ (জোরে পড়ার জন্য)
আজ আমরা শিখব কীভাবে একটি লাইভ সার্ভার এবং API-কে ইন্টারনেটের স্বয়ংক্রিয় আক্রমণ থেকে নিরাপদ রাখতে হয়। যেকোনো নতুন Linux সার্ভার ইন্টারনেটে চালু করার কয়েক মিনিটের মধ্যেই বটরা তার SSH পোর্টে হাজারো পাসওয়ার্ড দিয়ে ঢোকার চেষ্টা করে। তাই SSH Hardening-এর প্রথম নিয়ম হলো পাসওয়ার্ড লগইন এবং সরাসরি root লগইন বন্ধ করে শুধুমাত্র শক্তিশালী SSH Key চালু রাখা। এর সাথে Fail2Ban বসালে যে IP বারবার ব্যর্থ লগইন করবে, তাকে সার্ভার নিজেই ব্লক করে দেবে। অন্যদিকে ওয়েবসাইট বা API-কে অতিরিক্ত ভুয়া ট্রাফিক বা DDoS থেকে বাঁচাতে Rate Limiting এবং API Key যাচাইকরণ ব্যবহার করা হয়, আর কোনো গোপন API Key কখনোই পাবলিক GitHub কোডে রাখা যাবে না।

---

## ৩. First Principles Breakdown ও ডিফেন্স আর্কিটেকচার

একটি আধুনিক সার্ভার ও API-কে নিরাপদ করতে **Defense in Depth** (বহুস্তরীয় প্রতিরক্ষা)-এর ৪টি স্তর লাগে:

1. **SSH Hardening:** `Ed25519 SSH Key` ব্যবহার, `PasswordAuthentication no`, `PermitRootLogin no`, এবং `UFW Firewall`-এ শুধু প্রয়োজনীয় পোর্ট (`22`, `80`, `443`) খোলা রাখা।
2. **Intrusion Prevention (`Fail2Ban`):** লগ ফাইল (`/var/log/auth.log`) সারাক্ষণ পড়ে যে IP পরপর ৩–৫ বার ব্যর্থ হয়, তাকে ফায়ারওয়ালে অটো-ব্যান করা।
3. **DDoS ও Abuse Protection:** `Nginx Rate Limiting` (যেমন প্রতি সেকেন্ডে সর্বোচ্চ ১০ রিকোয়েস্ট/IP) এবং `Cloudflare` বা `WAF`-এর মাধ্যমে ভুয়া ট্রাফিক ফিল্টার করা।
4. **API Security:** `HTTPS` বাধ্যতামূলক করা, `Bearer Token` বা `API Key` ব্যবহার, গোপন চাবি `.env` ফাইলে রাখা (কখনোই `Git` কমিটে নয়!), এবং ইনপুট ভ্যালিডেশন (`Schema Validation`) করা।

```mermaid
flowchart LR
    T["ইন্টারনেট ট্রাফিক (Users + Bots)"] --> CF["DDoS / WAF Layer (Rate Limit)"]
    CF -->|"Port 22"| SSH["UFW + Fail2Ban + SSH Key Only"]
    CF -->|"Port 443 (HTTPS)"| NG["Nginx Reverse Proxy (limit_req)"]
    NG --> API["API Auth (Bearer Token + Input Validation)"]
    API --> APP["Protected Server / ESP IoT Backend"]
```

---

## ৪. গভীর বিজ্ঞান, কমান্ড ও ইঞ্জিনিয়ারিং স্তর (Deep Config & Edge Cases)

### ১. SSH Hardening (`/etc/ssh/sshd_config`)
আগে নিজের পিসি থেকে `ssh-keygen -t ed25519` দিয়ে চাবি বানিয়ে সার্ভারে কপি (`ssh-copy-id`) করে লগইন যাচাই করবে, তারপর নিচের সেটিংস দেবে:

```ini
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
MaxAuthTries 3
```

### ২. `UFW` Firewall ও `Fail2Ban` চালু করা

```bash
# Firewall চালু (আগে অবশ্যই SSH allow করতে হবে!)
sudo ufw allow OpenSSH
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw enable

# Fail2Ban ইনস্টল ও স্ট্যাটাস দেখা
sudo apt update && sudo apt install -y fail2ban
sudo systemctl enable --now fail2ban
sudo fail2ban-client status sshd
```

### ৩. `Nginx`-এ API Rate Limiting (DDoS / Brute-Force প্রতিরোধ)

```nginx
# প্রতি IP সেকেন্ডে সর্বোচ্চ ৫টি রিকোয়েস্ট
limit_req_zone $binary_remote_addr zone=api_limit:10m rate=5r/s;

server {
    location /api/ {
        limit_req zone=api_limit burst=10 nodelay;
        proxy_pass http://127.0.0.1:8000;
    }
}
```

### ৪. সাধারণ আক্রমণ বনাম কার্যকর প্রতিরক্ষা

| আক্রমণের ধরন | কীভাবে ঘটে? | কার্যকর প্রতিরক্ষা |
| :--- | :--- | :--- |
| **SSH Brute-Force** | বট হাজারো পাসওয়ার্ড ট্রাই করে | `SSH Key Only` + `Fail2Ban` |
| **Volumetric / HTTP DDoS** | লক্ষ লক্ষ ভুয়া রিকোয়েস্টে সার্ভার জ্যাম | `CDN/WAF` + `Nginx Rate Limiting` |
| **Leaked API Key** | ভুলে `.env` বা কী `GitHub`-এ পুশ হয়ে যাওয়া | `.gitignore` + `Secret Scanning` + তাৎক্ষণিক Key Rotate |
| **BOLA / Broken Auth** | অন্য ব্যবহারকারীর `/api/user/124` ডেটা দেখে ফেলা | প্রতিটি রিকোয়েস্টে `Token` ও `Ownership` যাচাই |

### ৫. মারাত্মক Edge Cases (নতুনদের সবচেয়ে বড় ভুল)
- **Self-Lockout (নিজেকেই তালাবন্ধ করা):** `SSH Key` টেস্ট না করেই `PasswordAuthentication no` করে রিস্টার্ট করলে অথবা `ufw allow OpenSSH` না দিয়েই `ufw enable` দিলে তুমি নিজেই সার্ভারে আর ঢুকতে পারবে না! সবসময় দ্বিতীয় একটি টার্মিনালে নতুন লগইন টেস্ট করে তবেই পুরোনো সেশন বন্ধ করবে।
- **Git History-তে Secret থেকে যাওয়া:** ভুল করে `API Key` পুশ করে পরের কমিটে ডিলিট করলেও `git log`-এ চাবিটা থেকেই যায়। তাই চাবি লিক হলেই সাথে সাথে সেটি **Revoke ও Rotate** করতে হবে।

---

## ৫. Game Theory ও World Lens

| বিশ্লেষণের দিক | বাস্তব প্রয়োগ |
| :--- | :--- |
| **Raising the Attacker's Cost** | সাইবার নিরাপত্তায় ১০০% অজেয় হওয়া কঠিন, কিন্তু `SSH Key + Fail2Ban + Rate Limit` বসালে আক্রমণকারীর খরচ এত বেড়ে যায় যে বটগুলো তোমাকে ছেড়ে দুর্বল সার্ভার খুঁজতে চলে যায়। |
| **Asymmetric Risk of One Secret Leak** | একটি মাত্র লিক হওয়া ক্লাউড বা `AI API Key` দিয়ে হ্যাকার এক রাতে হাজার ডলারের বিল বানিয়ে ফেলতে পারে—তাই `.gitignore` ও স্পেন্ড লিমিট (`Billing Cap`) হলো বাধ্যতামূলক সেফটি ভালভ। |
| **Trust as Competitive Advantage** | যে সফটওয়্যার বা `ESP` ক্লাউড সার্ভিস ডেটা লিক করে না, ব্যবহারকারী দীর্ঘমেয়াদে তার কাছেই থাকে। |

---

## ৬. নৈতিকতা ও ধার্মিকতার নোঙর (Ethical & Moral Anchor)

রাসুলুল্লাহ (সা.) বলেছেন, *"আগে উট বাঁধো, তারপর আল্লাহর ওপর ভরসা (তাওয়াক্কুল) করো।"* ডিজিটাল জগতে **SSH Hardening, Firewall এবং API Security** হলো তোমার সার্ভারের "উট বেঁধে রাখা"। আর মনে রাখবে, এই নিরাপত্তা জ্ঞান কখনোই অনুমতি ছাড়া অন্যের সার্ভারে আক্রমণ বা স্ক্যান করার জন্য নয়—শুধুমাত্র নিজের সিস্টেম সুরক্ষিত রাখতে এবং অনুমোদিত Ethical Security Audit-এর জন্য ব্যবহার করা হালাল ও নৈতিক।

---

## ৭. Ultra-Creativity ও Cross-Domain Synthesis

- **ESP + Secure API Gateway:** তোমার `ESP` ডিভাইস থেকে সার্ভারে ডেটা পাঠানোর সময় সাধারণ `HTTP` নয়, বরং `HTTPS` + `X-API-Key` হেডার ও `Rate Limiting` বসালে কেউ তোমার স্মার্ট ফার্ম বা বাসার সেন্সরে ভুয়া ডেটা ঢোকাতে পারবে না।
- **Automated SOC Alerting:** `Fail2Ban`-এর ব্যান ইভেন্টগুলো একটি ছোট `Python` স্ক্রিপ্ট দিয়ে টেলিগ্রাম বা ইমেইলে পাঠালে তুমি পকেটে বসেই জানতে পারবে কখন তোমার সার্ভারে আক্রমণ চলছে।

---

## ৮. Build-from-Scratch Challenge (৳০ হোম এক্সপেরিমেন্টসহ)

### ৳০ হোম এক্সপেরিমেন্ট: কাগজের "Rate Limiter" গেম
1. একটি কাগজে ৩টি ঘর আঁকো—এটি তোমার `Token Bucket` (প্রতি ১০ সেকেন্ডে ৩টি টোকেন পাওয়া যায়)।
2. ঘরের একজন বন্ধু একের পর এক প্রশ্ন (`API Request`) করবে। প্রতি প্রশ্নের জন্য তোমাকে ১টি টোকেন দিতে হবে।
3. ১০ সেকেন্ডের মধ্যে ৪র্থ প্রশ্ন এলে তোমার কাছে আর টোকেন নেই—তাই তুমি সাথে সাথে বলবে **"429 Too Many Requests, পরে আসো!"**
4. **শিক্ষা:** `Nginx` ও `Cloudflare` ঠিক এই `Token Bucket` অ্যালগরিদম ব্যবহার করেই লক্ষ লক্ষ রিকোয়েস্টের মাঝে সার্ভারকে জ্যাম হওয়া থেকে বাঁচায়!

### প্র্যাকটিক্যাল ল্যাব চ্যালেঞ্জ
1. নিজের কম্পিউটারে `ssh-keygen -t ed25519` চালিয়ে দেখো `.pub` (পাবলিক) আর প্রাইভেট কী কীভাবে তৈরি হয় (প্রাইভেট কী কখনোই কাউকে শেয়ার করবে না)।
2. তোমার যেকোনো `Python` প্রজেক্টে `.env` ফাইল বানিয়ে `.gitignore`-এ `.env` যুক্ত করো এবং `os.getenv("API_KEY")` দিয়ে তা পড়ো।

---

## ৯. নিজেকে যাচাই করো (Self-Check Questions)

1. নতুন সার্ভারে `PasswordAuthentication no` করার আগে কোন সতর্কতাটি না নিলে তুমি নিজেই লক-আউট হয়ে যাবে?
2. `Fail2Ban` কীভাবে বুঝতে পারে কোন IP-কে ব্লক করতে হবে?
3. ভুলে কোনো `API Key` পাবলিক `GitHub` রেপোতে পুশ করে ফেললে শুধু ফাইল ডিলিট করাই কেন যথেষ্ট নয়?

---

## ১০. Mastery Checklist

- [ ] আমি `SSH Key (Ed25519)` এবং `PasswordAuthentication no`-এর নিরাপত্তা গুরুত্ব বুঝি।
- [ ] আমি জানি `UFW Firewall` এবং `Fail2Ban` কীভাবে স্বয়ংক্রিয় ব্রুট-ফোর্স আক্রমণ আটকায়।
- [ ] আমি `Nginx Rate Limiting` (`429 Too Many Requests`) এবং `DDoS` প্রতিরোধের মূল কৌশল জানি।
- [ ] আমি `.env` ও `.gitignore` ব্যবহার করে `API Key` সুরক্ষিত রাখার নিয়ম মেনে চলি।

---

## ১১. ন্যাভিগেশন (Navigation)

| পূর্ববর্তী লেসন | মাস্টার ইনডেক্স | অডিও স্ক্রিপ্ট |
| :--- | :--- | :--- |
| [Lesson 08: Wireshark, SIEM ও Incident Response](../08-soc-siem-and-incident-response/lesson-08-wireshark-network-traffic-siem-and-incident-response.md) | [Part 00: Master Index](https://github.com/MahediIslamNadim/Part-00-Master-Index) | [Lesson 09 অডিও স্ক্রিপ্ট](lesson-09-audio-script.txt) |
