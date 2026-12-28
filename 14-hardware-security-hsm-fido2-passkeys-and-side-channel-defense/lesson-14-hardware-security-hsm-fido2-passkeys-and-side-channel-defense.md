# Lesson 14: Hardware Security (HSM), FIDO2 Passkeys ও Side-Channel Attack প্রতিরক্ষা — ফিশিং-প্রুফ লগইন ও বিদ্যুতের স্পন্দন দেখে চাবি চুরি ঠেকানোর বিজ্ঞান

> **Part 14: Networking & Security (Expanded Long-Form Edition)**
> **Level:** Zero Level থেকে Phishing-Resistant Authentication & Physical Cryptography
> **Prerequisites:** [Lesson 13 — WireGuard VPN, mTLS, QUIC (HTTP/3) ও Zero-Trust Mesh](../13-zero-trust-mesh-wireguard-mtls-and-quic-http3/lesson-13-wireguard-mtls-quic-http3-and-zero-trust-mesh.md)
> **Audio Script:** [lesson-14-audio-script.txt](lesson-14-audio-script.txt)

---

## ১. হুক ও প্রচলিত ভুল ধারণা (Hook & Common Myths)

ধরো, তোমার ব্যাংক বা GitHub অ্যাকাউন্টে খুব শক্তিশালী পাসওয়ার্ড আছে এবং সাথে SMS OTP (বা Authenticator App)-ও চালু আছে। হঠাৎ একটা নকল লিংক (`githuub-login.com`) এলো, তুমি ভুল করে পাসওয়ার্ড আর ৬ অঙ্কের OTP বসিয়ে দিলে। হ্যাকারের **Reverse-Proxy Phishing (AiTM — Adversary-in-the-Middle)** সার্ভার রিয়েল-টাইমে তোমার পাসওয়ার্ড ও OTP আসল GitHub-এ পাঠিয়ে সেশন কুকি চুরি করে নিল! এবার ভাবো আরেকটা অবিশ্বাস্য দৃশ্য: একটি স্মার্ট-কার্ড বা মাইক্রোকন্ট্রোলারের ভেতরে AES-256 এনক্রিপশন চাবি লুকানো আছে, কোনো সফটওয়্যার বাগও নেই—তবুও একজন হার্ডওয়্যার হ্যাকার শুধু চিপটি কত মিলিঅ্যাম্পিয়ার বিদ্যুৎ টানছে তা Oscilloscope দিয়ে মেপে (**Power Side-Channel Attack**) গোপন চাবি বের করে ফেলল!

কীভাবে আমরা এমন লগইন সিস্টেম বানাব যেখানে মানুষ নকল ওয়েবসাইটে ভুল করে ক্লিক করলেও হ্যাকার ঢুকতে পারবে না? আর কীভাবে হার্ডওয়্যার চিপকে ভৌত (Physical) গুপ্তচরবৃত্তি থেকে রক্ষা করা হয়? এর উত্তর হলো **FIDO2 / WebAuthn Passkeys**, **Hardware Security Modules (HSM)** এবং **Side-Channel Defense**!

### প্রচলিত ৩টি ভুল ধারণা (Common Myths):
1. **ভুল ধারণা ১:** *"SMS OTP বা ৬ সংখ্যার Authenticator কোড চালু থাকলেই অ্যাকাউন্ট ফিশিং-প্রুফ।"*
   - **সত্য:** ৬ সংখ্যার OTP হলো একটি **Shared Secret** যা মানুষ কপি-পেস্ট বা টাইপ করতে পারে। তাই নকল ওয়েবসাইটে টাইপ করলে হ্যাকার সেটি সাথে সাথেই আসল সাইটে ব্যবহার করে ফেলতে পারে। কিন্তু **FIDO2 Passkey** ব্রাউজারের মাধ্যমে আসল ডোমেইন নাম (`github.com`) ক্রিপ্টোগ্রাফিকভাবে বেঁধে দেয়—ফলে `githuub-login.com`-এ কোনো সিগনেচার তৈরিই হবে না!
2. **ভুল ধারণা ২:** *"Passkey ব্যবহার করলে আমার ফিংগারপ্রিন্ট বা ফেস-আইডি ওয়েবসাইটের সার্ভারে চলে যায়।"*
   - **সত্য:** কখনোই না! তোমার ফিংগারপ্রিন্ট শুধু তোমার ফোনের বা ল্যাপটপের **Secure Enclave / TPM** চিপ আনলক করে। সার্ভারে যায় শুধু একটি গাণিতিক **Digital Signature**—বায়োমেট্রিক ডেটা কখনো ডিভাইস ছেড়ে বাইরে যায় না।
3. **ভুল ধারণা ৩:** *"আমার কোডে AES বা SHA-256 সঠিক গাণিতিক সূত্রে লেখা থাকলেই সেটা ১০০% নিরাপদ।"*
   - **সত্য:** কোডের গণিত ঠিক থাকলেও, পাসওয়ার্ড বা টোকেন মেলানোর সময় সাধারণ `==` অপারেটর ব্যবহার করলে প্রথম অক্ষর ভুল হলেই তাড়াতাড়ি `False` রিটার্ন করে, আর ৫টা অক্ষর মিললে একটু বেশি সময় নেয়! এই ন্যানোসেকেন্ডের সময়ের পার্থক্য মেপেই (**Timing Side-Channel Attack**) হ্যাকার পুরো সিক্রেট টোকেন বের করে ফেলতে পারে।

---

## ২. একদম সহজ গল্প ও মেন্টর রিড-অ্যালাউড (ELI5 Story & Mentor Script)

মনে করো, তুমি একটা জাদুর তালা-চাবির শহরে থাকো:

1. **OTP বনাম Passkey (ফিশিং-প্রুফ জাদুর আংটি):**
   - সাধারণ পাসওয়ার্ড ও OTP হলো একটা **গোপন কোডওয়ার্ড**। কেউ যদি পুলিশের পোশাক পরে (নকল ওয়েবসাইট) এসে তোমাকে জিজ্ঞেস করে *"কোডওয়ার্ড কী?"*—তুমি ভুল করে বলে দিলে সে গিয়ে তোমার ঘরের তালা খুলে ফেলবে।
   - কিন্তু **Passkey** হলো একটা **জাদুর আংটি**, যার চোখ আছে! কেউ দরজায় দাঁড়িয়ে চ্যালেঞ্জ দিলে আংটি নিজেই দরজার ঠিকানা (`github.com`) মিলিয়ে দেখে। দরজাটা যদি নকল (`githuub.com`) হয়, আংটি চুপ করে বসে থাকে—তুমি চাইলেও নকল দরজাকে সই করে দেবে না!
2. **HSM (আগুন-প্রুফ ও ভাঙলে মুছে যাওয়া সিন্দুক):**
   - বড় ব্যাংক বা সার্টিফিকেট অথরিটির প্রধান চাবি সাধারণ হার্ডডিস্কে রাখা হয় না। রাখা হয় **HSM (Hardware Security Module)** নামের বিশেষ সিন্দুকে। কেউ ড্রিল মেশিন দিয়ে সিন্দুকটা খুলতে বা চিপের ঢাকনা সরাতে চেষ্টা করলেই ভেতরের **Tamper Mesh** টের পেয়ে এক মিলিসেকেন্ডে চাবিটা নিজে থেকেই মুছে ফেলে (**Zeroization**)!
3. **Side-Channel Attack (দেয়ালে কান পেতে শোনা):**
   - চোর সিন্দুকের তালা ভাঙতে পারছে না, কিন্তু সে সিন্দুকের গায়ে স্টেথোস্কোপ লাগিয়ে চাকার খট-খট শব্দ (অথবা চিপের বিদ্যুৎ খরচ ও সময়) শুনেই পিন নম্বর অনুমান করে ফেলছে! এর সমাধান হলো **Constant-Time Execution**—অর্থাৎ চাবি মিলুক বা না মিলুক, প্রতিবার ঠিক সমান সময় ও সমান শব্দ তৈরি করা যেন চোর কোনো সূত্রই না পায়।

> **মেন্টর রিড-অ্যালাউড:** *"প্রিয় শিক্ষার্থী, এতদিন আমরা সফটওয়্যার ও নেটওয়ার্কের নিরাপত্তা শিখেছি। আজ আমরা শিখছি সেই চূড়ান্ত স্তর যেখানে সাইবার-জগৎ এবং পদার্থবিজ্ঞান (ভোল্টেজ, সময়, ইলেকট্রোম্যাগনেটিক তরঙ্গ) একে অপরের সাথে মেশে। যখন তুমি Passkey, HSM আর Constant-Time কোডিং আয়ত্ত করবে, তখন তোমার তৈরি সিস্টেম শুধু সফটওয়্যার হ্যাকার নয়, হার্ডওয়্যার ল্যাব-লেভেল আক্রমণও প্রতিহত করতে পারবে।"*

---

## ৩. ফার্স্ট প্রিন্সিপলস ব্রেকডাউন ও আর্কিটেকচার (First Principles Breakdown)

1. **FIDO2 / WebAuthn Passkey প্রোটোকল:**
   - **Registration:** তুমি যখন কোনো সাইটে (`example.com`) Passkey বানাও, তোমার ডিভাইসের হার্ডওয়্যার সিকিউরিটি চিপ একটি অনন্য **Public/Private Key Pair (ECDSA P-256 বা Ed25519)** তৈরি করে। Public Key যায় সার্ভারে, আর Private Key আজীবন চিপের ভেতরে বন্দী থাকে।
   - **Authentication:** লগইনের সময় সার্ভার একটি র‍্যান্ডম **Challenge (Nonce)** পাঠায়। ব্রাউজার সেই চ্যালেঞ্জের সাথে আসল **Origin (`https://example.com`)** যোগ করে চিপে পাঠায়। চিপ Private Key দিয়ে সাইন করে ফেরত দেয়। নকল সাইটে Origin মিলবে না—তাই AiTM ফিশিং সম্পূর্ণ অকার্যকর!
2. **HSM (Hardware Security Module) ও Secure Elements (যেমন ATECC608A):**
   - ডেডিকেটেড ক্রিপ্টো-প্রসেসর যা Private Key তৈরি করে, ভেতরে সংরক্ষণ করে এবং ভেতরেই সাইন/ডিক্রিপ্ট করে—কখনোই CPU-এর RAM-এ চাবি এক্সপোর্ট করে না।
   - **FIPS 140-3 Level 3/4** সার্টিফায়েড HSM-এ তাপমাত্রা, ভোল্টেজ গ্লিচ বা ফিজিক্যাল খোঁচা লাগলেই মেমোরি শূন্য হয়ে যায়।
3. **Side-Channel Attacks (পার্শ্ব-চ্যানেল আক্রমণ):**
   - **Timing Attack:** কোড রান করতে কত মাইক্রোসেকেন্ড লাগল তা মেপে গোপন কী বা টোকেন বের করা।
   - **SPA / DPA (Simple & Differential Power Analysis):** একটি মাইক্রোকন্ট্রোলারে `1` প্রসেস করতে `0`-এর চেয়ে সামান্য বেশি কারেন্ট লাগে। হাজার বার এনক্রিপশন চালিয়ে পাওয়ার ট্রেস গড় (Statistical Correlation) করে AES কী-এর প্রতিটি বাইট বের করা যায়।
   - **Countermeasures:** Constant-Time Algorithms (কোনো সিক্রেট-নির্ভর `if/else` বা Early Return না রাখা), Power Noise Injection / Masking, এবং Hardware Crypto Accelerators।

```mermaid
flowchart TD
    A["User clicks Login on Site"] --> B["Server sends Random Challenge (Nonce)"]
    B --> C["Browser binds Exact Origin (https://github.com) + Challenge"]
    C --> D{"Is Origin Fake (githuub.com)?"}
    D -->|"Yes (Phishing)"| X["Authenticator Refuses: No Matching Key!"]
    D -->|"No (Genuine)"| E["User Unlocks Local Secure Enclave / Security Key"]
    E --> F["Hardware Chip Signs (Challenge + Origin) with Private Key"]
    F --> G["Server Verifies Signature with Stored Public Key (Constant-Time)"]
    G --> H["Phishing-Proof Login Success!"]
```

---

## ৪. গভীর গণিত, কোড ও ইঞ্জিনিয়ারিং স্তর (Deep Math, Physics & Code)

### ৪.১ Timing Attack বনাম Constant-Time Comparison (Python ডেমো)
নিচের কোডটি দেখো—কেন সাধারণ `==` বিপজ্জনক এবং `hmac.compare_digest` কীভাবে প্রতিটি বাইট XOR করে সবসময় একই সময় নেয়:

```python
import hmac
import time

def insecure_compare(secret: bytes, user_input: bytes) -> bool:
    """BAD: Early-exit loop leaks how many prefix bytes matched!"""
    if len(secret) != len(user_input):
        return False
    for a, b in zip(secret, user_input):
        if a != b:
            return False  # Returns immediately on first mismatch!
    return True

def constant_time_compare(secret: bytes, user_input: bytes) -> bool:
    """GOOD: Constant-time XOR accumulator (same idea as hmac.compare_digest)."""
    if len(secret) != len(user_input):
        return False
    diff = 0
    for a, b in zip(secret, user_input):
        diff |= (a ^ b)  # Always checks ALL bytes without early return
    return diff == 0

# Production standard in Python:
token_real = b"s3cr3t_api_key_9876543210"
token_try  = b"s3cr3t_api_key_0000000000"
print("Safe verify:", hmac.compare_digest(token_real, token_try))
```

### ৪.২ Power Analysis পদার্থবিজ্ঞান (Hamming Weight Model)
CMOS ট্রানজিস্টরে যখন একটি বিট `0` থেকে `1`-এ বদলায়, তখন ডাইনামিক পাওয়ার খরচ হয়:
$$P_{\text{dynamic}} = \alpha \cdot C_L \cdot V_{DD}^2 \cdot f$$
এখানে সুইচিং অ্যাক্টিভিটি $\alpha$ ডেটার **Hamming Weight** (কয়টি বিট `1` আছে)-এর ওপর নির্ভর করে। তাই কোনো চিপের VCC লাইনে একটি ছোট শান্ট রেজিস্টর ($10\ \Omega$) বসিয়ে ভোল্টেজ ড্রপ $V_{\text{shunt}}(t) = I(t) \cdot R$ মাপলে ডেটা-নির্ভর পাওয়ার স্পাইক দেখা যায়। **Masking** টেকনিকে প্রতিটি অপারেশনের আগে ডেটাকে র‍্যান্ডম মাস্ক $r$ দিয়ে XOR করে ($x' = x \oplus r$) গণনা করা হয়, যাতে পাওয়ার কার্ভ এবং আসল চাবির মধ্যে গাণিতিক কোরিলেশন শূন্য হয়ে যায়!

### ৪.৩ তুলনামূলক বিশ্লেষণ (Comparison Table)

| অথেনটিকেশন পদ্ধতি | ফিশিং (AiTM) প্রতিরোধ? | সার্ভার ডেটাবেস লিক হলে ঝুঁকি? | হার্ডওয়্যার খরচ | ব্যবহারের সুবিধা |
| :--- | :--- | :--- | :--- | :--- |
| **Password Only** | না (সহজেই চুরি হয়) | উচ্চ (যদি দুর্বল হ্যাশ হয়) | ৳০ | মনে রাখা কঠিন |
| **Password + SMS OTP** | না (SIM Swap ও AiTM-এ ভাঙে) | মাঝারি | ৳০ | সহজ কিন্তু অনিরাপদ |
| **Password + TOTP App** | না (রিয়েল-টাইম ফিশিংয়ে ভাঙে) | মাঝারি | ৳০ | অফলাইনে কাজ করে |
| **FIDO2 Passkey (Phone/TPM)** | **হ্যাঁ (১০০% Origin-Bound)** | **শূন্য (সার্ভারে শুধু Public Key)** | ৳০ (বিদ্যমান ফোন/ল্যাপটপ) | ১ ট্যাপে ফিংগারপ্রিন্ট |
| **Hardware Key (YubiKey/FIDO2)** | **হ্যাঁ (এয়ার-গ্যাপড চিপ)** | **শূন্য** | ~৳৩,০০০–৳৮,০০০ | সর্বোচ্চ নিরাপত্তা |

### ৪.৪ Edge Cases & Failure Modes (ব্যর্থতার ঝুঁকি ও সমাধান)
1. **ফোন হারিয়ে গেলে Passkey লকআউট:** শুধু একটি ফোনে ডিভাইস-বাউন্ড Passkey রাখলে ফোন নষ্ট হলে অ্যাকাউন্টে ঢোকা বন্ধ হয়ে যেতে পারে। **সমাধান:** সবসময় অন্তত **২টি ব্যাকআপ মেথড** রাখো—যেমন Synced Passkey + একটি অফলাইন ব্যাকআপ Hardware Key অথবা প্রিন্ট করা Recovery Codes নিরাপদ জায়গায় রাখা।
2. **সফটওয়্যার কম্পাইলার অপ্টিমাইজেশন:** C/C++-এ তুমি নিজে Constant-Time লুপ লিখলেও কম্পাইলার (`-O3`) বুদ্ধি করে আবার শর্টকাট বসিয়ে Timing Leak তৈরি করতে পারে! **সমাধান:** নিজে ক্রিপ্টো না লিখে সবসময় পরীক্ষিত লাইব্রেরি (`libsodium`, `OpenSSL`, `hmac.compare_digest`) ব্যবহার করো।
3. **IoT/ESP ডিভাইসে চাবি চুরি:** ESP-এর ফ্ল্যাশ মেমোরিতে প্লেইন-টেক্সট Wi-Fi বা MQTT Private Key রাখলে কেউ চিপ রিড করে চাবি নিয়ে নিতে পারে। **সমাধান:** ESP-এর **Flash Encryption + eFuse Secure Boot** অথবা বাইরের একটি সস্তা **ATECC608A Secure Element** চিপ ব্যবহার করা।

---

## ৫. গেম থিওরি ও বাস্তব দুনিয়ার লেন্স (Game Theory & World Lens)

| বাস্তব সমস্যা | গেম থিওরি ধারণা | বাস্তব কৌশল ও সমাধান |
| :--- | :--- | :--- |
| **ফিশিং ইন্ডাস্ট্রির অর্থনীতি** | **Raising Attacker Marginal Cost** | ফিশিং লাভজনক কারণ ১টি নকল পেজ বানিয়ে লাখো মানুষের পাসওয়ার্ড ও OTP চুরি করা যায়। FIDO2 Passkey চালু হলে রিমোট ফিশিংয়ের সাফল্যের হার শূন্যে নেমে আসে—ফলে আক্রমণকারীর ROI নেতিবাচক হয়ে যায়। |
| **সার্ভার ডেটা ব্রিচ** | **Zero-Knowledge / Asymmetric Liability** | সার্ভারে পাসওয়ার্ড থাকলে ডেটাবেস হ্যাক হলেই গ্রাহকের সর্বনাশ। Passkey-তে সার্ভারে শুধু Public Key থাকে, যা চুরি করেও হ্যাকারের কোনো লাভ হয় না! |
| **হার্ডওয়্যার সিকিউরিটি বনাম খরচ** | **Threat-Proportional Defense** | সাধারণ LED ব্লিঙ্কিং প্রজেক্টে ৳৫,০০০-এর HSM লাগে না, কিন্তু ব্যাংকিং, ক্রিপ্টো বা স্মার্ট-গ্রিড কন্ট্রোলারে সামান্য Secure Element চিপ কোটি টাকার ক্ষতি ঠেকায়। |

---

## ৬. নৈতিকতা ও ধার্মিকতার নোঙর (Ethical & Moral Anchor)

মানুষের আর্থিক ও ব্যক্তিগত অ্যাকাউন্ট রক্ষা করা আধুনিক যুগের অন্যতম বড় **আমানত**। একজন সৎ ডেভেলপার বা সাইবার নিরাপত্তা বিশেষজ্ঞের দায়িত্ব হলো এমন সিস্টেম বানানো যেখানে সাধারণ মানুষের সামান্য অসতর্কতাতেও (যেমন ভুল লিংকে ক্লিক করা) তার সারা জীবনের সঞ্চয় চুরি না হয়ে যায়। **FIDO2 Passkeys** সেই মানবিক ও নৈতিক ডিজাইনের এক উজ্জ্বল উদাহরণ—যেখানে নিরাপত্তার বোঝা মানুষের মুখস্থশক্তির ওপর না চাপিয়ে নির্ভুল গণিত ও হার্ডওয়্যারের ওপর ন্যস্ত করা হয়েছে।

---

## ৭. আল্ট্রা-ক্রিয়েটিভিটি ও ক্রস-ডোমেইন সিন্থেসিস (Cross-Domain Synthesis)

- **Physics (Oscilloscope & Current) + Cybersecurity:** Part-06-এর শান্ট রেজিস্টর ও ওহমের সূত্র ($V = IR$) দিয়েই হার্ডওয়্যার হ্যাকাররা চিপের পাওয়ার সাইড-চ্যানেল বিশ্লেষণ করে! ইলেকট্রনিক্স না জানলে এই আক্রমণ বোঝা বা ঠেকানো সম্ভব নয়।
- **Embedded (ESP) + Hardware Security:** একটি ছোট্ট **ESP** বোর্ডের সাথে I2C-তে একটি **ATECC608A** চিপ যুক্ত করলে মাত্র ২০০–৩০০ টাকায় তুমি ইন্ডাস্ট্রিয়াল-গ্রেড হার্ডওয়্যার-ব্যাকড TLS সার্টিফিকেট ওয়্যারলেস সেন্সর বানাতে পারবে!

---

## ৮. শূন্য থেকে তৈরি করার চ্যালেঞ্জ (Build-from-Scratch Challenge)

### ৳০ হোম এক্সপেরিমেন্ট (Zero-Cost Experiment: "নিজের অ্যাকাউন্টে প্রথম FIDO2 Passkey সেটআপ ও Timing Test")
1. আজই **০ টাকায়** তোমার **GitHub** অথবা **Google Account**-এর Security সেটিংসে গিয়ে একটি **Passkey** যোগ করো (তোমার স্মার্টফোনের ফিংগারপ্রিন্ট বা ল্যাপটপের PIN দিয়েই এটি কাজ করে)।
2. লগআউট করে আবার Passkey দিয়ে লগইন করো—লক্ষ্য করো কোনো পাসওয়ার্ড বা SMS ছাড়াই ব্রাউজার কীভাবে আসল ডোমেইন যাচাই করে ১ সেকেন্ডে লগইন করিয়ে দেয়!
3. বোনাস: তোমার ল্যাপটপ বা ফোনের Python-এ ওপরের `insecure_compare` বনাম `constant_time_compare` ফাংশন দুটি ১,০০,০০০ বার লুপে চালিয়ে `time.perf_counter()` দিয়ে মাপো—দেখবে প্রথম অক্ষর ভুল হওয়া এবং শেষ অক্ষর ভুল হওয়ার মধ্যে `insecure_compare`-এ স্পষ্ট সময়ের পার্থক্য ধরা পড়ছে!

---

## ৯. নিজেকে যাচাই করো (Self-Check Questions)

1. Adversary-in-the-Middle (AiTM) ফিশিং আক্রমণে SMS OTP বা Authenticator App ব্যর্থ হলেও FIDO2 Passkey কীভাবে অ্যাকাউন্ট বাঁচায়?
2. Passkey দিয়ে লগইন করার সময় তোমার ফিংগারপ্রিন্ট কি ওয়েবসাইটের সার্ভারে পাঠানো হয়? ভেতরে আসলে কী ঘটে?
3. পাসওয়ার্ড বা API টোকেন যাচাইয়ে সাধারণ `==` অপারেটরের বদলে `hmac.compare_digest` কেন ব্যবহার করতে হয়?
4. HSM (Hardware Security Module)-এ Zeroization বলতে কী বোঝায়?
5. একটি মাইক্রোকন্ট্রোলারের বিদ্যুৎ খরচ মেপে (Power Side-Channel) কীভাবে গোপন চাবি সম্পর্কে ধারণা পাওয়া সম্ভব?

---

## ১০. মাস্টারি চেকলিস্ট (Mastery Checklist)

- [ ] FIDO2/WebAuthn Passkey কীভাবে Origin-bound ক্রিপ্টোগ্রাফি দিয়ে ফিশিং ঠেকায় তা বুঝেছি।
- [ ] HSM এবং Secure Element চিপের কাজ ও Tamper Zeroization ধারণাটি পরিষ্কার।
- [ ] Timing Attack ও Power Side-Channel Attack-এর পদার্থবিজ্ঞান ও Constant-Time প্রতিরক্ষা জানি।
- [ ] নিজের Python কোডে সিক্রেট যাচাইয়ে `hmac.compare_digest` ব্যবহারের গুরুত্ব বুঝেছি।
- [ ] ৳০ এক্সপেরিমেন্ট হিসেবে নিজের অন্তত একটি অ্যাকাউন্টে Passkey সেটআপ (বা Timing Test) করেছি।

---

## নেভিগেশন (Navigation)

| পূর্ববর্তী অধ্যায় | মূল তালিকা | পরবর্তী অধ্যায় |
| :--- | :--- | :--- |
| [Lesson 13: WireGuard VPN, mTLS, QUIC (HTTP/3) ও Zero-Trust Mesh](../13-zero-trust-mesh-wireguard-mtls-and-quic-http3/lesson-13-wireguard-mtls-quic-http3-and-zero-trust-mesh.md) | [Part 14 Home](../README.md) | শীঘ্রই আসছে (Lesson 15) |
