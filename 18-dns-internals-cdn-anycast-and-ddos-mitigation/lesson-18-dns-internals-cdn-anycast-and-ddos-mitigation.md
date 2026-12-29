# Lesson 18: Global DNS Internals (Anycast, DoH/DoT), CDN Edge Caching ও DDoS Mitigation (SYN Cookies) — বিশ্বজুড়ে কোটি মানুষ একই সময়ে ক্লিক করলেও সাইট ডাউন হয় না কেন?

> **এক লাইনে সারসংক্ষেপ:** আপনি ঢাকায় বসে `youtube.com` বা `1.1.1.1`-এ ক্লিক করলেই ২০ মিলিসেকেন্ডে উত্তর আসে, আবার হ্যাকাররা কোটি কোটি ভুয়া রিকোয়েস্ট (DDoS) পাঠালেও বড় সাইটগুলো ভেঙে পড়ে না কীভাবে—Anycast DNS, DoH/DoT গোপনীয়তা, CDN Edge Caching এবং Stateless SYN Cookies-এর নেটওয়ার্ক ইঞ্জিনিয়ারিং শূন্য থেকে শিখি।

| মেটাডেটা | বিবরণ |
| :--- | :--- |
| **পার্ট (Part)** | Part 14 — Networking & Security |
| **লেসন নম্বর** | Lesson 18 (Expanded Long-Form Edition) |
| **লেভেল** | Zero Level থেকে গ্লোবাল নেটওয়ার্ক স্কেলিং ও DDoS প্রতিরক্ষা |
| **আনুমানিক সময়** | ৩৫–৪৫ মিনিট (পড়া + কোড + এক্সপেরিমেন্ট) |
| **পূর্ববর্তী লেসন** | [Lesson 17: OAuth 2.0, JWT (JSON Web Tokens), RBAC বনাম ABAC ও API Rate Limiting](../17-oauth2-jwt-rbac-and-api-rate-limiting/lesson-17-oauth2-jwt-rbac-and-api-rate-limiting.md) |
| **অডিও স্ক্রিপ্ট** | [lesson-18-audio-script.txt](lesson-18-audio-script.txt) |

---

## ১. The Hook — `1.1.1.1` বা `8.8.8.8` কি আমেরিকার একটি মাত্র কম্পিউটার?

আপনি যদি এখন বাংলাদেশে বসে `ping 1.1.1.1` চালান, দেখবেন উত্তর আসছে মাত্র ১০–২০ মিলিসেকেন্ডে! অথচ আলোকেও অপটিক্যাল ফাইবার দিয়ে ঢাকা থেকে আমেরিকা ঘুরে আসতে প্রায় ২৫০ মিলিসেকেন্ড লাগে! তাহলে `1.1.1.1` মাত্র ১৫ মিলিসেকেন্ডে উত্তর দিল কীভাবে?

> **Common Myth (প্রচলিত ভুল ধারণা):** অনেকেই মনে করেন, *"একটি পাবলিক IP অ্যাড্রেস পৃথিবীর কেবল একটি মাত্র সার্ভারের হতে পারে, আর কোনো ওয়েবসাইটে ১ কোটি মানুষ ঢুকলে সব রিকোয়েস্ট মূল সার্ভারে গিয়ে পড়ে!"*
> **আসল সত্য:** ইন্টারনেটের আধুনিক মেরুদণ্ড চলে **Anycast BGP Routing** এবং **CDN (Content Delivery Network)**-এর ওপর! `1.1.1.1` কোনো একক সার্ভার নয়—পৃথিবীর ৩০০টিরও বেশি শহরে (ঢাকা, সিঙ্গাপুর, লন্ডন, নিউ ইয়র্ক) শত শত সার্ভার একই `1.1.1.1` IP ঘোষণা করে বসে আছে, আর BGP রাউটার আপনাকে স্বয়ংক্রিয়ভাবে সবচেয়ে কাছের সার্ভারে পাঠিয়ে দেয়!

---

## ২. ELI5 গল্প + Mentor Read-Aloud — জরুরি ৯৯৯ নম্বর ও দারোয়ানের জাদুর টোকেন

### গল্প ১: জাতীয় জরুরি নম্বর `999` (Anycast) ও পাড়ার দোকান (CDN)

ভাবুন, আপনি ঢাকায় বসে `999`-এ কল দিলেন, আর আপনার বন্ধু সিলেটে বসে ঠিক একই `999` নম্বরে কল দিল। দুজনের কলই কি একই একটি ফোন রিসিভ করে? না! টেলিফোন নেটওয়ার্ক স্বয়ংক্রিয়ভাবে ঢাকার কল ঢাকার থানায় আর সিলেটের কল সিলেটের থানায় পাঠিয়ে দেয়। ইন্টারনেটে এর নামই **Anycast**!

আবার ধরুন, একটি বিখ্যাত বিস্কুট ফ্যাক্টরি (Origin Server) আছে চট্টগ্রামে। এখন সারা দেশের মানুষ যদি প্রতিটি বিস্কুটের প্যাকেট কিনতে চট্টগ্রামে দৌড়ায়, তবে ফ্যাক্টরি জ্যাম হয়ে বন্ধ হয়ে যাবে! তাই ফ্যাক্টরি প্রতিটি জেলার পাড়ার দোকানে (**CDN Edge Server**) আগে থেকেই জনপ্রিয় বিস্কুটগুলো মজুত (Cache) করে রাখে। ৯০% মানুষ পাড়ার দোকান থেকেই বিস্কুট পেয়ে যায়—ফ্যাক্টরির ওপর কোনো চাপই পড়ে না!

### গল্প ২: দুষ্টু লোকদের কলিংবেল চাপা (SYN Flood) ও দারোয়ানের জাদুর টোকেন (SYN Cookie)

কল্পনা করুন, আপনার বাসায় ১ লক্ষ দুষ্টু লোক এসে কলিংবেল চেপে (`SYN`) ভুয়া নাম বলেই পালিয়ে যাচ্ছে! আপনার দারোয়ান যদি সবার নাম একটা বড় রেজিস্টার খাতায় (Server RAM) লিখে তাদের ফেরার অপেক্ষায় বসে থাকেন, তবে ৫ সেকেন্ডেই খাতা ভরে যাবে এবং আসল অতিথিরা আর ঢুকতে পারবেন না! একেই বলে **SYN Flood DDoS Attack**।

সমাধান কী? **Stateless SYN Cookie!** দারোয়ান কোনো খাতায় নাম লিখবেন না! কেউ বেল চাপলেই দারোয়ান তার চেহারা (IP+Port) আর নিজের গোপন সূত্র মিলিয়ে একটি জাদুর সংখ্যা (`Cookie`) বানিয়ে তার হাতে ধরিয়ে দেবেন (`SYN-ACK`)। দুষ্টু লোকটা পালিয়ে গেলে দারোয়ানের কোনো RAM নষ্ট হলো না! আর আসল অতিথি যখন সেই সংখ্যার সাথে `+1` যোগ করে ফেরত দেবে (`ACK`), তখন দারোয়ান ১ সেকেন্ডে সূত্র মিলিয়ে বুঝে যাবেন এ আসল অতিথি—তখনই কেবল তাকে ভেতরে ঢোকাবেন!

### Mentor Read-Aloud (শোনার মতো সহজ সারমর্ম)

> "বিশ্বজুড়ে কোটি মানুষের ট্রাফিক সামলাতে ইন্টারনেট তিনটি বুদ্ধিমান ঢাল ব্যবহার করে। প্রথমত, Anycast DNS ও CDN জনপ্রিয় কনটেন্টকে আপনার শহরের একদম কাছের এজ সার্ভারে ক্যাশ করে রাখে, যাতে মূল সার্ভারের ওপর চাপ না পড়ে। দ্বিতীয়ত, DNS-over-HTTPS এবং DNS-over-TLS আপনার ব্রাউজিংয়ের ডোমেইন লুকআপকে এনক্রিপ্ট করে ISP বা হ্যাকারের নজরদারি থেকে বাঁচায়। আর তৃতীয়ত, হ্যাকাররা যখন লাখ লাখ ভুয়া কানেকশন পাঠিয়ে সার্ভারের RAM ভরে ফেলতে চায়, তখন Linux কার্নেলের Stateless SYN Cookies কোনো মেমরি খরচ না করেই আক্রমণটি অনায়াসে ঠেকিয়ে দেয়।"

---

## ৩. First Principles Breakdown — গ্লোবাল নেটওয়ার্কিংয়ের মূল নীতি

1. **DNS রেজোলিউশন ও গোপনীয়তা (DoH / DoT):** সাধারণ DNS (Port 53 UDP) সম্পূর্ণ প্লেইনটেক্সটে যায়—অর্থাৎ মাঝপথে যেকোনো রাউটার বা পাবলিক Wi-Fi মালিক দেখতে পায় আপনি কোন ওয়েবসাইটে যাচ্ছেন। **DoT (DNS over TLS, Port 853)** এবং **DoH (DNS over HTTPS, Port 443)** এই DNS প্রশ্নগুলোকে TLS এনক্রিপশনের ভেতর লুকিয়ে ফেলে।
2. **Anycast বনাম Unicast:**
   - **Unicast:** ১টি IP = ১টি নির্দিষ্ট সার্ভার।
   - **Anycast:** ১টি IP = বিশ্বজুড়ে শত শত সার্ভার। কোনো শহরে বিশাল DDoS এলে সেই শহরের Anycast নোডটি ট্রাফিক শুষে নেয় (DDoS Absorption), বাকি বিশ্ব নির্বিঘ্নে চলতে থাকে!
3. **CDN Cache Hit Ratio:**
   $$\text{Cache Hit Ratio} = \frac{\text{Edge Cache Hits}}{\text{Total Requests}} \times 100\%$$
   যদি Cache Hit Ratio ৯৫% হয়, তবে মূল Origin সার্ভারকে মাত্র ৫% ট্রাফিক সামলাতে হয়—অর্থাৎ আপনার সার্ভারের ক্ষমতা ২০ গুণ বেড়ে যায়!
4. **Stateless SYN Cookies:** TCP 3-Way Handshake-এ সার্ভারের পাঠানো Initial Sequence Number (ISN)-এর ৩২ বিটের ভেতর ক্রিপ্টোগ্রাফিক হ্যাশ (`HMAC(Secret, Client_IP, Client_Port, Time)`) বসিয়ে দেওয়া হয়। ফলে সার্ভারকে **০ বাইট RAM** খরচ করেই লাখ লাখ ভুয়া `SYN` প্যাকেট সামলানো সম্ভব হয়।

```mermaid
flowchart TD
    A["বিশ্বজুড়ে ইউজার (ঢাকা / লন্ডন / নিউ ইয়র্ক)"] --> B["Encrypted DNS (DoH / DoT) + Anycast BGP"]
    B --> C["নিকটতম CDN Edge Server (SYN Cookie + WAF ঢাল)"]
    C --> D{"Cache Hit?"}
    D -->|"হ্যাঁ (৯০%+ ক্ষেত্রে)"| E["১৫ ms-এ সরাসরি উত্তর!"]
    D -->|"না (Cache Miss)"| F["Origin Server (মূল ডেটাবেস) থেকে এনে ক্যাশ করা"]
```

---

## ৪. Deep Math, Science & Engineering Layer

### যাচাইকৃত Python সিমুলেশন (Stateless SYN Cookie + CDN Edge LRU Cache)

নিচের Python কোডটি দেখায় কীভাবে একটি সার্ভার ০ বাইট স্টেট মেমরি খরচ করে `HMAC-SHA256` দিয়ে আসল ক্লায়েন্ট ও ভুয়া Spoofed Attacker আলাদা করে, এবং কীভাবে CDN LRU Cache Origin সার্ভারের চাপ কমায়:

```python
import hashlib, hmac
from collections import OrderedDict

# ১. Stateless SYN Cookie (কোনো RAM খরচ না করে SYN Flood ঠেকানো)
SECRET_KEY = b"super-secret-kernel-key-2026"

def make_syn_cookie(client_ip, client_port, time_slot):
    msg = f"{client_ip}:{client_port}:{time_slot}".encode()
    digest = hmac.new(SECRET_KEY, msg, hashlib.sha256).hexdigest()
    return int(digest[:8], 16)  # 32-bit Sequence Number (ISN)

def verify_syn_cookie(client_ip, client_port, ack_num, time_slot):
    expected = make_syn_cookie(client_ip, client_port, time_slot) + 1
    return ack_num == expected

# ২. CDN Edge LRU Cache সিমুলেশন (Origin সার্ভারের চাপ কমানো)
cache = OrderedDict()
CACHE_CAP = 3
requests = ["logo.png", "app.js", "style.css", "logo.png", "app.js", "video.mp4", "logo.png", "app.js"]
hits, misses = 0, 0

for item in requests:
    if item in cache:
        hits += 1
        cache.move_to_end(item)
    else:
        misses += 1
        if len(cache) >= CACHE_CAP:
            cache.popitem(last=False)
        cache[item] = True

cookie = make_syn_cookie("203.0.113.45", 51420, time_slot=102)
valid_client = verify_syn_cookie("203.0.113.45", 51420, cookie + 1, time_slot=102)
fake_attacker = verify_syn_cookie("203.0.113.45", 51420, 99999999, time_slot=102)

print(f"Generated SYN Cookie : {cookie}")
print(f"Real Client ACK valid: {valid_client} | Spoofed Attacker valid: {fake_attacker}")
print(f"CDN Cache Hits: {hits}/{len(requests)} ({hits/len(requests)*100:.1f}%) | Origin Requests Saved: {hits}")
```

**যাচাইকৃত আউটপুট (Verified Output):**
```text
Generated SYN Cookie : 4012270563
Real Client ACK valid: True | Spoofed Attacker valid: False
CDN Cache Hits: 4/8 (50.0%) | Origin Requests Saved: 4
```

দেখুন তো! সার্ভার কোনো কানেকশন টেবিল না রেখেই আসল ক্লায়েন্টের `ACK` (`cookie + 1`)-কে `True` হিসেবে চিনে নিল এবং Spoofed Attacker-এর ভুয়া `ACK`-কে `False` বলে ফেলে দিল! আর CDN Edge Cache ৮টি রিকোয়েস্টের মধ্যে ৪টিই (`50.0%`) নিজ থেকেই দিয়ে Origin সার্ভারের অর্ধেক লোড কমিয়ে দিল।

### তুলনামূলক টেবিল: DNS গোপনীয়তা ও নেটওয়ার্ক প্রতিরক্ষা স্তর

| প্রযুক্তি | পোর্ট / স্তর | মূল সুবিধা | সীমাবদ্ধতা |
| :--- | :--- | :--- | :--- |
| **Plain DNS** | UDP 53 | সর্বজনীন ও দ্রুত | কোনো এনক্রিপশন নেই (ISP/Wi-Fi স্পুফিং সম্ভব) |
| **DoT (DNS over TLS)** | TCP 853 | সম্পূর্ণ এনক্রিপ্টেড DNS | ফায়ারওয়ালে Port 853 ব্লক করা সহজ |
| **DoH (DNS over HTTPS)** | TCP/UDP 443 | সাধারণ HTTPS ট্রাফিকের সাথে মিশে থাকে | কর্পোরেট নেটওয়ার্কে মনিটর করা কঠিন |
| **Anycast CDN + SYN Cookie** | Layer 3/4/7 | গ্লোবাল গতি + DDoS শোষণ | ডাইনামিক ডেটা (যেমন ব্যাংক ব্যালেন্স) ক্যাশ করা যায় না |

### Edge Cases & Failure Modes (বাস্তব ব্যর্থতার ধরন)

1. **Cache Stampede (Thundering Herd):** জনপ্রিয় কোনো পেজের ক্যাশ (TTL) ঠিক যে সেকেন্ডে মেয়াদোত্তীর্ণ হয়, সেই মুহূর্তে যদি ১০,০০০ ইউজার একসাথে ক্লিক করে, তবে ১০,০০০ রিকোয়েস্ট একসাথে মূল Origin সার্ভারে আছড়ে পড়ে সার্ভার ক্র্যাশ করায়! সমাধান: **Request Coalescing** (১টি রিকোয়েস্ট Origin-এ যাবে, বাকি ৯,৯৯৯ জন ২ মিলিসেকেন্ড অপেক্ষা করে সেই একই উত্তর নেবে)।
2. **Cache Poisoning:** অসতর্ক HTTP Header ব্যবহার করলে হ্যাকার CDN ক্যাশে একটি ক্ষতিকর (Malicious) পেজ ঢুকিয়ে দিয়ে লাখো ইউজারকে সার্ভ করাতে পারে। সমাধান: Strict Cache Key ও অপ্রয়োজনীয় Unkeyed Header বাদ দেওয়া।

---

## ৫. Game Theory & World Lens — DDoS-এর অর্থনৈতিক যুদ্ধ (Asymmetric Economics)

DDoS আক্রমণ আসলে একটি **Cost Asymmetry Game**:

| পক্ষ | কৌশল | খরচ ও ফলাফল |
| :--- | :--- | :--- |
| **আক্রমণকারী (Botnet)** | হাজার হাজার হ্যাকড IoT ডিভাইস দিয়ে সস্তায় ভুয়া ট্রাফিক পাঠানো | আক্রমণকারীর খরচ অতি সামান্য (ঘণ্টায় কয়েক ডলার) |
| **দুর্বল একক সার্ভার** | সরাসরি সব প্যাকেট প্রসেস করে RAM ভরে ফেলা | কয়েক সেকেন্ডেই সাইট ডাউন, বড় আর্থিক ক্ষতি |
| **Anycast CDN + SYN Cookie** | এজেই ০-মেমরিতে ভুয়া প্যাকেট ছাঁটাই (Stateless) | প্রতিরক্ষার খরচ প্রায় শূন্যে নেমে আসে—আক্রমণকারীর জন্য আক্রমণটি অলাভজনক হয়ে পড়ে |

---

## ৬. Ethical & Moral Anchor — সবার পথ নিরাপদ রাখা ও অন্যায় আক্রমণ থেকে বিরত থাকা

ইসলামে অন্যের উপকারের পথ রুদ্ধ করা বা ক্ষতি করা কঠোরভাবে নিষিদ্ধ (*"লা দারারা ওয়া লা দিরার"* — নিজে ক্ষতি করবে না এবং অন্যেরও ক্ষতি করবে না, ইবনে মাজাহ)। DDoS আক্রমণ হলো ডিজিটাল রাস্তা অবরোধ করে হাসপাতাল, শিক্ষাপ্রতিষ্ঠান বা সাধারণ মানুষের সেবা বন্ধ করে দেওয়া, যা স্পষ্ট জুলুম। একজন নৈতিক সাইবার ইঞ্জিনিয়ারের লক্ষ্য হলো নিজের সিস্টেম ও **ESP** ডিভাইসগুলোকে নিরাপদ রাখা যাতে সেগুলো কখনো কোনো Botnet-এর অংশ হয়ে অন্যের ক্ষতি না করে, এবং সবার জন্য নিরবচ্ছিন্ন ও নিরাপদ ইন্টারনেট গড়ে তোলা।

---

## ৭. Ultra-Creativity & Cross-Domain Synthesis

- **ESP IoT ডিভাইস ও Edge Caching:** আপনি যখন ৫০টি **ESP** সেন্সর থেকে আবহাওয়ার ডেটা নিয়ে একটি পাবলিক ড্যাশবোর্ড বানান, তখন প্রতিটি ভিজিটরকে সরাসরি **ESP**-এ হিট করতে দিলে ১ মিনিটেই **ESP** হ্যাং হয়ে যাবে! এর বদলে মাঝখানে Cloudflare বা Nginx **Edge Cache** (`Cache-Control: max-age=10`) বসিয়ে দিলে ১ লক্ষ মানুষ একসাথে দেখলেও আপনার ছোট্ট **ESP**-এ প্রতি ১০ সেকেন্ডে মাত্র ১টি রিকোয়েস্ট যাবে!

---

## ৮. Build-from-Scratch Challenge — ৳০ হোম এক্সপেরিমেন্ট ও Feynman Test

### ৳০ হোম এক্সপেরিমেন্ট: "কাগজের টোকেন দিয়ে Stateless SYN Cookie খেলা"

**যা লাগবে (৳০):** ১টি কাগজ, ১টি কলম ও ২–৩ জন বন্ধু।

**ধাপসমূহ:**
1. আপনি হলেন সার্ভার, আপনার গোপন সূত্র হলো: `টোকেন = (বন্ধুর নামের অক্ষর সংখ্যা × ৩) + ৫`।
2. বন্ধু ১ (আসল অতিথি) এসে বলল "হ্যালো (`SYN`)!"। আপনি কোনো খাতায় তার নাম না লিখেই মনে মনে হিসাব করে (যেমন `রহিম` = ৪ অক্ষর → `৪×৩+৫ = ১৭`) তাকে বললেন `১৭` (`SYN-ACK`)।
3. বন্ধু ২ (হ্যাকার) এসে ১০ বার আলাদা ভুয়া নাম বলে পালিয়ে গেল—আপনি খাতায় কিছু না লেখায় আপনার একটুও জায়গা নষ্ট হলো না!
4. এবার বন্ধু ১ ফিরে এসে বলল `১৮` (`১৭ + ১`, অর্থাৎ `ACK`)। আপনি এক সেকেন্ডেই তার নামের অক্ষর দেখে `৪×৩+৫+১ = ১৮` মিলিয়ে তাকে ভেতরে ঢোকালেন! এটাই **Stateless SYN Cookie**!

### Feynman Test (নিজেকে পরীক্ষা)

একজন বন্ধুকে ৩ বাক্যে বুঝিয়ে বলুন: **"পৃথিবীর নানা প্রান্তের মানুষ একই `1.1.1.1` ঠিকানায় যোগাযোগ করলেও কীভাবে সবাই মাত্র ১৫ মিলিসেকেন্ডে উত্তর পায়?"**

---

## ৯. Self-Check Questions (নিজেকে যাচাই করুন)

১. **Anycast এবং Unicast-এর মূল পার্থক্য কী?**
<details>
<summary>উত্তর দেখুন</summary>
Unicast-এ একটি IP অ্যাড্রেস কেবল একটি নির্দিষ্ট সার্ভারের হয়; কিন্তু Anycast-এ পৃথিবীর বহু শহরের অসংখ্য সার্ভার একই IP অ্যাড্রেস শেয়ার করে এবং BGP রাউটিং ইউজারকে সবচেয়ে কাছের সার্ভারে পাঠায়।
</details>

২. **SYN Flood আক্রমণ ঠেকাতে SYN Cookie কীভাবে কাজ করে?**
<details>
<summary>উত্তর দেখুন</summary>
সার্ভার অর্ধ-খোলা (Half-Open) কানেকশনের জন্য RAM-এ কোনো স্টেট সংরক্ষণ না করে ক্রিপ্টোগ্রাফিক হ্যাশ দিয়ে একটি Sequence Number (Cookie) পাঠায়; কেবল আসল ক্লায়েন্ট সঠিক ACK ফেরত দিলেই মেমরি বরাদ্দ করে।
</details>

৩. **একটি CDN-এ ১,০০০টি রিকোয়েস্টের মধ্যে ৯২০টি Edge Cache থেকেই সার্ভ হলে Cache Hit Ratio কত?**
<details>
<summary>উত্তর দেখুন</summary>
৯২% (অর্থাৎ মূল Origin সার্ভারকে মাত্র ৮% বা ৮০টি রিকোয়েস্ট সামলাতে হয়েছে)।
</details>

---

## ১০. Mastery Checklist ও Navigation

- [ ] Anycast BGP Routing, DoH/DoT গোপনীয়তা এবং CDN Edge Caching-এর মূলনীতি বুঝতে পেরেছি।
- [ ] Python-এ Stateless SYN Cookie যাচাই ও CDN LRU Cache হিট-রেশিও (`50.0%`) চালিয়ে দেখেছি।
- [ ] Cache Stampede এবং Cost Asymmetry DDoS প্রতিরক্ষা ব্যাখ্যা করতে পারি।
- [ ] বন্ধুদের সাথে ৳০ Stateless SYN Cookie টোকেন খেলাটি করেছি।

| পূর্ববর্তী লেসন | সূচিপত্র | পরবর্তী লেসন |
| :--- | :--- | :--- |
| [Lesson 17: OAuth 2.0, JWT, RBAC/ABAC ও Rate Limiting](../17-oauth2-jwt-rbac-and-api-rate-limiting/lesson-17-oauth2-jwt-rbac-and-api-rate-limiting.md) | [Part 14 README](../README.md) | আসছে (Lesson 19) |
