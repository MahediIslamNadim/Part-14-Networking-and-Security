# Lesson 19: Email Security Architecture (SMTP, SPF, DKIM, DMARC ও BIMI) — হ্যাকাররা ব্যাংকের নাম দিয়ে ভুয়া ইমেইল পাঠায় কীভাবে, আর Gmail এক সেকেন্ডে সেটি ধরে ফেলে কীভাবে?

> **এক লাইনের মূল কথা:** এই অধ্যায়টি শেষ করলে তুমি বুঝতে পারবে মূল **SMTP** প্রোটোকলে কেন যে কেউ অন্যের নাম দিয়ে ভুয়া ইমেইল (**Email Spoofing**) পাঠাতে পারত, এবং কীভাবে **SPF**, **DKIM** ও **DMARC** এই তিনটি ক্রিপ্টোগ্রাফিক ও `DNS`-ভিত্তিক ঢাল একসাথে মিলে ফিশিং ও ব্যাংক জালিয়াতি রুখে দেয়।

| মেটাডেটা | বিবরণ |
| :--- | :--- |
| **Repo Part** | `Part-14-Networking-and-Security` |
| **Difficulty Tier** | `Level 0: Zero Intuition` -> `Level 3: Security & Infrastructure Engineer / PhD+` |
| **আনুমানিক সময়** | `৫০ মিনিট পড়া + ৭৫ মিনিট Build Challenge` |
| **পূর্বশর্ত (Prerequisites)** | [Lesson 07: TLS ও Digital Signatures](../07-cryptography-and-tls/lesson-07-tls-handshake-public-key-cryptography-and-digital-signatures.md), [Lesson 18: Global DNS Internals](../18-dns-internals-cdn-anycast-and-ddos-mitigation/lesson-18-dns-internals-cdn-anycast-and-ddos-mitigation.md) |
| **সংশ্লিষ্ট অন্যান্য Part** | `Part-05-Game-Theory-and-World` (Signaling & Trust), `Part-12-Programming-and-Algorithms` (HMAC/Hashing), `Part-07-PCB-and-Embedded` (`ESP` Secure Alerts) |
| **Audio / Visual লিংক** | [Lesson 19 Audio Script (Plain-Text বাংলা)](lesson-19-audio-script.txt) |

## ১. The Hook (বাস্তব ধাঁধা বা কৌতূহলের প্রশ্ন)

* **দৃশ্যপট / প্রশ্ন:** ধরো হঠাৎ তোমার ইনবক্সে একটি ইমেইল এলো—প্রেরকের জায়গায় লেখা **`security@yourbank.com`**, ভেতরে ব্যাংকের লোগো দিয়ে লেখা "আপনার অ্যাকাউন্ট লক হয়ে যাচ্ছে, এখনই ক্লিক করে পাসওয়ার্ড দিন!" অথচ তোমার ব্যাংক আসলে এমন কোনো মেইল পাঠায়নি! প্রশ্ন হলো: ১৯৮২ সালে বানানো ইমেইলের মূল প্রোটোকল **SMTP** দিয়ে হ্যাকার কীভাবে তোমার ব্যাংকের ঠিকানা নকল (`Spoof`) করে মেইল পাঠাতে পারল? আর আধুনিক **Gmail** বা **Outlook** মাত্র ১ সেকেন্ডের মধ্যে কীভাবে আসল ব্যাংকের মেইল চিনে ইনবক্সে রাখে, আর হ্যাকারের ভুয়া মেইলকে সরাসরি ডাস্টবিনে (`Reject / Spam`) ছুড়ে ফেলে?
* **প্রচলিত ভুল ধারণা (Common Myth):** অনেকেই মনে করেন ইমেইলের `From:` ঠিকানায় যদি সত্যি সত্যি `@bank.com` বা `@google.com` লেখা থাকে, তবে সেটি নিশ্চয়ই ওই কোম্পানি থেকেই এসেছে! আসলে কাঁচা `SMTP`-তে `From:` ঠিকানা লেখা ঠিক একটি কাগজের খামের ওপর পেন্সিল দিয়ে "প্রেরক: প্রধানমন্ত্রীর কার্যালয়" লিখে পোস্টবক্সে ফেলার মতোই সহজ—ডাকপিয়ন কখনো তোমার এনআইডি চেক করে না!

## ২. ELI5 ও Read-Aloud Layer (৫ বছরের শিশু ও একদম নতুনদের জন্য)

* **সহজ গল্প / উপমা (Analogy):** ধরো রাজা তার প্রজাদের কাছে একটি গুরুত্বপূর্ণ চিঠি পাঠাবেন, যাতে কোনো প্রতারক নকল চিঠি পাঠাতে না পারে। তাই তিনি ৩টি নিরাপত্তার স্তর বানালেন:
  1. **SPF (অনুমোদিত ডাকঘরের তালিকা):** রাজা পুরো দেশের বোর্ডে (`DNS`) লিখে দিলেন—"আমার চিঠি কেবল ১ নম্বর ও ২ নম্বর ডাকঘর (`IP Address`) থেকেই আসবে, অন্য কোনো ডাকঘর থেকে এলে বুঝবে নকল!"
  2. **DKIM (রাজার গোপন মোমের সিলমোহর):** রাজা প্রতিটি চিঠিতে নিজের গোপন সিল (`Private Key`) দিয়ে এমনভাবে সিলমোহর দিলেন যে রাস্তায় কেউ চিঠির একটি অক্ষরও বদলালে সিল ভেঙে যাবে!
  3. **DMARC (প্রহরীর চূড়ান্ত আদেশ):** রাজা প্রহরীদের (Gmail/Outlook) নির্দেশ দিলেন—"যদি চিঠির ডাকঘর (`SPF`) বা সিলমোহর (`DKIM`)—কোনোটিই আমার নামের সাথে না মেলে (`Alignment`), তবে চিঠিটি প্রজাকে না দিয়ে সাথে সাথে ছিঁড়ে ফেলো (`p=reject`)!"
* **Mentor / Parent Read-Aloud Script:**
  > "তুমি যদি একটি কাগজের খামের পেছনে লিখে দাও 'প্রেরক: স্কুলের প্রধান শিক্ষক', ডাকঘর কি যাচাই করবে তুমি সত্যিই প্রধান শিক্ষক কি না? করবে না! ঠিক সেভাবেই পুরোনো ইমেইল সিস্টেমে যে কেউ অন্যের নাম লিখে মেইল পাঠাতে পারত। তাই বিজ্ঞানীরা ইমেইলের জন্য ডিজিটাল সিলমোহর আর অনুমোদিত ঠিকানার তালিকা বানিয়েছেন, যাতে প্রতারকরা সহজেই ধরা পড়ে!"

## ৩. First Principles Breakdown (গোড়া থেকে যুক্তি ও মূল কাঠামো)

1. **মৌলিক নিয়ম ১ (SMTP-র দুটি ঠিকানা — Envelope From বনাম Header From):** একটি ইমেইলে আসলে দুটি "From" ঠিকানা থাকে! একটি হলো খামের বাইরের ঠিকানা (`Envelope From / Return-Path`, যা সার্ভাররা দেখে), আর আরেকটি হলো চিঠির ভেতরের ঠিকানা (`Header From`, যা তুমি Gmail-এ দেখতে পাও)। হ্যাকাররা প্রায়ই খামের বাইরে নিজের ডোমেইন (`evil-phish.net`) দেয়, আর ভেতরে লিখে দেয় `security@safe-bank.com`!
2. **মৌলিক নিয়ম ২ (SPF — Sender Policy Framework):** ডোমেইন মালিক তার `DNS`-এ একটি `TXT` রেকর্ড প্রকাশ করেন (যেমন `v=spf1 ip4:198.51.100.10 -all`), যেখানে লেখা থাকে কোন কোন সার্ভার `IP` তার পক্ষ থেকে মেইল পাঠাতে পারবে। কিন্তু **SPF-এর দুর্বলতা:** (ক) কোনো মেইল ফরওয়ার্ড (`Forward`) হলে নতুন সার্ভারের IP মিলে না বলে `SPF` ভেঙে যায়, এবং (খ) `SPF` শুধু খামের বাইরের ঠিকানা (`Envelope From`) চেক করে, ভেতরের `Header From` নয়!
3. **মৌলিক নিয়ম ৩ (DKIM — DomainKeys Identified Mail):** প্রেরক সার্ভার তার গোপন `Private Key` দিয়ে ইমেইলের হেডার ও বডির একটি ক্রিপ্টোগ্রাফিক ডিজিটাল সিগনেচার তৈরি করে মেইলের সাথে জুড়ে দেয়। প্রাপক সার্ভার (Gmail) প্রেরকের `DNS` থেকে `Public Key` নিয়ে সিগনেচারটি যাচাই করে। এতে দুটি জিনিস নিশ্চিত হয়: মেইলটি আসল ডোমেইন থেকেই সই করা এবং **রাস্তায় কেউ মেইলের একটি শব্দও বদলায়নি (Integrity)**—এমনকি মেইল ফরওয়ার্ড হলেও `DKIM` অটুট থাকে!
4. **মৌলিক নিয়ম ৪ (DMARC — Alignment + Policy):** `DMARC` হলো চূড়ান্ত বিচারক! এটি দুটি কাজ করে:
   * **Identifier Alignment:** `SPF` অথবা `DKIM`—অন্তত একটি পাস করতে হবে **এবং** তার ডোমেইনটি অবশ্যই ইউজারের দেখা **`Header From`** ডোমেইনের সাথে মিলতে হবে!
   * **Enforcement Policy:** ব্যর্থ হলে প্রাপক কী করবে (`p=none` শুধু রিপোর্ট, `p=quarantine` স্প্যাম ফোল্ডার, `p=reject` সরাসরি ব্লক)। আর `DMARC` `reject` চালু থাকলেই ব্যাংকগুলো **BIMI** ব্যবহার করে ইনবক্সে তাদের ভেরিফায়েড অফিসিয়াল লোগো দেখাতে পারে!

```mermaid
flowchart LR
    A["ইনকামিং ইমেইল (SMTP)"] --> B["SPF Check (DNS IP মিলছে?)"]
    A --> C["DKIM Check (Digital Signature অটুট?)"]
    B --> D{"DMARC Alignment (Header From-এর সাথে মিলেছে?)"}
    C --> D
    D -->|"হ্যাঁ (SPF বা DKIM Aligned)"| E["Inbox-এ ডেলিভারি (নিরাপদ)"]
    D -->|"না (Spoofing / Tampering)"| F["DMARC Policy (Quarantine / Reject)"]
```

## ৪. Deep Math, Science & Engineering Layer (গভীর তত্ত্ব — PhD+ মানদণ্ড)

* **মূল ক্রিপ্টোগ্রাফিক ও লজিক্যাল সূত্র:**
  ১. **DKIM সিগনেচার তৈরি ও যাচাই (RSA / Ed25519):**
  $$\sigma = \text{Sign}_{K_{\text{priv}}}\Big(\text{SHA256}(\text{Headers} \parallel \text{SHA256}(\text{Body}))\Big)$$
  $$\text{Verify}_{K_{\text{pub}}}(\text{Message}, \sigma) \in \{\text{True}, \text{False}\}$$

  ২. **DMARC পাস হওয়ার বুলিয়ান সমীকরণ:**
  $$\text{DMARC\_Pass} = \Big(\text{SPF\_Pass} \land \text{SPF\_Aligned}\Big) \;\lor\; \Big(\text{DKIM\_Pass} \land \text{DKIM\_Aligned}\Big)$$
  লক্ষ করো মাঝে **OR ($\lor$)** আছে! এ কারণেই কোনো বৈধ মেইল ফরওয়ার্ড হয়ে এসে `SPF` ফেল করলেও যদি `DKIM` পাস করে এবং `Header From`-এর সাথে অ্যালাইন থাকে, তবে মেইলটি নিরাপদে ইনবক্সে পৌঁছে যায়!

* **তিনটি ইমেইল নিরাপত্তা প্রোটোকলের তুলনামূলক ছক:**

| প্রোটোকল | কী যাচাই করে? | DNS রেকর্ড ধরন | ফরওয়ার্ড করলে টিকে থাকে? | বডি বদলালে ধরে ফেলে? |
| :--- | :--- | :--- | :--- | :--- |
| **SPF** | প্রেরক সার্ভারের `IP Address` | `TXT` (`@`) | না (IP বদলে যায়) | না |
| **DKIM** | ক্রিপ্টোগ্রাফিক ডিজিটাল সিগনেচার | `TXT` (`selector._domainkey`) | **হ্যাঁ** (যদি বডি না বদলায়) | **হ্যাঁ** (১ অক্ষর বদলালেই ফেল) |
| **DMARC** | `Header From` অ্যালাইনমেন্ট ও অ্যাকশন পলিসি | `TXT` (`_dmarc`) | **হ্যাঁ** (DKIM-এর মাধ্যমে) | **হ্যাঁ** (DKIM-এর মাধ্যমে) |

* **কোড / হার্ডওয়্যার / সিস্টেম ডিজাইন (যাচাইকৃত Python সিমুলেশন):**

```python
import hashlib
import hmac

# Simulated DNS Records for "safe-bank.com"
DNS_SPF = {"safe-bank.com": ["198.51.100.10", "198.51.100.11"]}
DNS_DKIM_KEY = {"safe-bank.com": b"super-secret-dkim-signing-key-2026"}
DNS_DMARC = {"safe-bank.com": "reject"}

def sign_dkim(domain, header_from, body):
    key = DNS_DKIM_KEY[domain]
    msg = f"{header_from}|{body}".encode("utf-8")
    return hmac.new(key, msg, hashlib.sha256).hexdigest()[:16]

def verify_email(sender_ip, envelope_domain, header_from_domain, body, dkim_domain, dkim_sig):
    # 1. SPF Check (checks sending IP against envelope_domain DNS record)
    spf_pass = sender_ip in DNS_SPF.get(envelope_domain, [])
    spf_aligned = spf_pass and (envelope_domain == header_from_domain)

    # 2. DKIM Check (verifies cryptographic signature over From + Body)
    expected_sig = sign_dkim(dkim_domain, header_from_domain, body) if dkim_domain in DNS_DKIM_KEY else None
    dkim_pass = (expected_sig is not None) and hmac.compare_digest(expected_sig, dkim_sig)
    dkim_aligned = dkim_pass and (dkim_domain == header_from_domain)

    # 3. DMARC Policy Evaluation
    dmarc_pass = spf_aligned or dkim_aligned
    policy = DNS_DMARC.get(header_from_domain, "none")
    action = "DELIVER TO INBOX" if dmarc_pass else f"DMARC FAIL -> {policy.upper()}"
    return spf_pass, dkim_pass, dmarc_pass, action

legit_body = "Your OTP is 482910. Never share it."
legit_sig = sign_dkim("safe-bank.com", "safe-bank.com", legit_body)

cases = [
    ("1. Legitimate Bank Email", "198.51.100.10", "safe-bank.com", "safe-bank.com", legit_body, "safe-bank.com", legit_sig),
    ("2. Spoofed Phishing Email", "203.0.113.99", "evil-phish.net", "safe-bank.com", "Click to reset password!", "evil-phish.net", "0000000000000000"),
    ("3. Tampered Body (MITM)",  "198.51.100.10", "safe-bank.com", "safe-bank.com", "Send 50,000 BDT to hacker!", "safe-bank.com", legit_sig),
    ("4. Forwarded Legit Email", "192.0.2.55",    "forwarder.org", "safe-bank.com", legit_body, "safe-bank.com", legit_sig),
]

print("=== SPF + DKIM + DMARC Email Security Verification ===")
for label, ip, env_d, hdr_d, body, dkim_d, sig in cases:
    spf, dkim, dmarc, act = verify_email(ip, env_d, hdr_d, body, dkim_d, sig)
    print(f"{label:26s} | SPF:{str(spf):5s} | DKIM:{str(dkim):5s} | {act}")
```

**সিমুলেশনের বাস্তব আউটপুট (Verified Output):**
```text
=== SPF + DKIM + DMARC Email Security Verification ===
1. Legitimate Bank Email   | SPF:True  | DKIM:True  | DELIVER TO INBOX
2. Spoofed Phishing Email  | SPF:False | DKIM:False | DMARC FAIL -> REJECT
3. Tampered Body (MITM)    | SPF:True  | DKIM:False | DELIVER TO INBOX
4. Forwarded Legit Email   | SPF:False | DKIM:True  | DELIVER TO INBOX
```
ফলাফলটি গভীরভাবে দেখো!
- কেস ১ (আসল ব্যাংক মেইল): `SPF` ও `DKIM` দুটিই পাস -> `DELIVER TO INBOX`।
- কেস ২ (হ্যাকারের ভুয়া ফিশিং মেইল): দুটিই ফেল -> `DMARC FAIL -> REJECT`!
- কেস ৪ (আসল মেইল অন্য সার্ভার থেকে ফরওয়ার্ড): `SPF` ফেল করলেও `DKIM` পাস ও অ্যালাইনড থাকায় `DELIVER TO INBOX`!
- আর কেস ৩-এ দারুণ একটি **রিয়েল-ওয়ার্ল্ড ফাঁদ** ধরা পড়েছে: যদি হ্যাকার আসল অনুমোদিত সার্ভারের IP থেকে বডি বদলে দেয়, তবে `DKIM` ফেল করে (`False`), কিন্তু `SPF` পাস থাকায় DMARC পাস হয়ে যায়—তাই হাই-সিকিউরিটি ব্যাংকগুলো অভ্যন্তরীণ সার্ভারকেও **TLS + কঠোর DKIM Enforcement** দিয়ে সুরক্ষিত রাখে!

* **Edge Cases ও Failure Modes:**
  1. **Lookalike / Homograph Domain Attack:** `DMARC` `safe-bank.com` নকল করা ঠেকায়, কিন্তু হ্যাকার যদি নিজের নামে `safe-bannk.com` বা `sаfe-bank.com` (সিরিলিক `а`!) ডোমেইন কিনে সেখানে বৈধ `SPF + DKIM + DMARC` সেটআপ করে মেইল পাঠায়, তবে সব চেক পাস করে যাবে! এটি ঠেকাতে **Domain Reputation, Punycode Detection ও User Awareness** লাগে।
  2. **SPF 10-DNS-Lookup Limit:** কোনো ডোমেইনের `SPF` রেকর্ডে `include:` করতে করতে ১০টির বেশি DNS লুকআপ হয়ে গেলে `SPF` স্থায়ী ত্রুটি (`PermError`) দিয়ে সব বৈধ মেইল স্প্যামে ফেলে দেয়!
  3. **ARC (Authenticated Received Chain):** মেইলিং লিস্টে মেইল গেলে সাবজেক্ট বা ফুটারে লেখা যোগ হওয়ায় `DKIM` ভেঙে যায়—তাই আধুনিক সার্ভারগুলো মধ্যবর্তী সার্ভারের সাক্ষ্য রাখতে **ARC** হেডার ব্যবহার করে।

## ৫. Game Theory & World Lens (কৌশলগত বিশ্লেষণ ও বাস্তব দুনিয়া)

| Game Theory উপাদান | এই অধ্যায়ের সাথে বাস্তব সংযোগ |
| :--- | :--- |
| **Players & Incentives** | ফিশিং প্রতারক (শূন্য খরচে লক্ষ লক্ষ ভুয়া ব্যাংক/কোম্পানি মেইল পাঠাতে চায়) বনাম ইমেইল প্রোভাইডার (Gmail/Yahoo — ইউজারকে স্ক্যাম থেকে বাঁচাতে চায়)। |
| **Dominant Strategy** | প্রতিটি ওয়েবসাইট ও ব্যবসার ডোমেইনে প্রথম দিনেই `SPF + DKIM + DMARC (p=reject)` চালু করা (এমনকি যে ডোমেইন থেকে কখনো মেইল পাঠানো হয় না, সেখানেও `v=spf1 -all` ও `p=reject` রাখা!)। |
| **Red-Ocean / Exploitation Trap** | অনেক ছোট ব্যবসা ওয়েবসাইট বানানোর পর `DMARC` সেট করে না—ফলে প্রতারকরা সেই কোম্পানির নামেই কাস্টমারদের কাছে ভুয়া ইনভয়েস পাঠিয়ে টাকা হাতিয়ে নেয় (**Business Email Compromise — BEC**)। |
| **Second-Order Effects** | ২০২৪ সাল থেকে **Google ও Yahoo** বাল্ক প্রেরকদের জন্য `SPF + DKIM + DMARC` বাধ্যতামূলক করায় বিশ্বজুড়ে সরাসরি ডোমেইন-স্পুফিং ফিশিং মেইল নাটকীয়ভাবে কমেছে। |

## ৬. Ethical & Moral Anchor (ধার্মিকতা, নৈতিকতা ও চরিত্রের ভিত্তি)

* **সৃষ্টিতত্ত্ব ও বিনয়:** ইসলামে কোনো খবর বা বার্তা শোনামাত্রই বিশ্বাস না করে তার **উৎস ও সত্যতা যাচাই (তাবাইয়ুন / ইসনাদ — Chain of Transmission)** করার সুস্পষ্ট নির্দেশ রয়েছে (সূরা আল-হুজুরাত ৪৯:৬)। হাজার বছর আগে হাদিস বিশারদরা যেভাবে প্রতিটি বর্ণনার সনদ (Chain of Custody) যাচাই করতেন, আধুনিক সাইবার সিকিউরিটির `SPF`, `DKIM`, `DMARC` ও `ARC` ঠিক সেই **সত্যতা যাচাইয়েরই ডিজিটাল রূপ!**
* **নৈতিক সীমারেখা (Red Lines):** কখনোই অনুমতি ছাড়া অন্যের ডোমেইন দিয়ে টেস্ট স্পুফিং বা ফিশিং সিমুলেশন চালানো যাবে না। নিজের মালিকানাধীন ডোমেইন বা লিখিত অনুমোদিত `Red Team` অডিট ছাড়া এ ধরনের পরীক্ষা সম্পূর্ণ অনৈতিক ও বেআইনি।
* **আত্মমূল্যায়ন প্রশ্ন:** আমি কি কোনো লোভনীয় বা ভয়-দেখানো ইমেইল/মেসেজ পেলে সাথে সাথে লিংকে ক্লিক করি, নাকি আগে উৎস ও ডোমেইন যাচাই করি?

## ৭. Ultra-Creativity & Cross-Domain Synthesis (জিনিয়াস সংযোগ)

* **Cross-Domain সংযোগ:** **ইতিহাসের রাজকীয় মোমের সিলমোহর + হাদিস শাস্ত্রের সনদ যাচাই + আধুনিক ক্রিপ্টোগ্রাফি (`DKIM`) + DNS!** ইন্টারনেটের প্রথম যুগে মানুষ বিশ্বাস (Trust) ধরে নিয়ে প্রোটোকল বানিয়েছিল, কিন্তু বাস্তব পৃথিবীতে শূন্য-বিশ্বাস (**Zero Trust**) ও গাণিতিক প্রমাণই একমাত্র টেকসই প্রতিরক্ষা।
* **`ESP` সংযোগ (Secure IoT Alerting):** তোমার `ESP` বন্যা-সতর্কতা বা স্মার্ট খামারের সেন্সর থেকে যদি ইমেইল অ্যালার্ট পাঠাতে হয়, তবে কখনোই প্লেইন আন-অথেনটিকেটেড `SMTP (Port 25)` ব্যবহার করবে না! বরং `ESP` থেকে **HTTPS (TLS 1.3)** দিয়ে তোমার নিজের ভেরিফায়েড API বা `DKIM`-স্বাক্ষরিত ট্রানজেকশনাল ইমেইল সার্ভিসে (যেমন Resend/Postmark/SMTP over TLS 465/587) পাঠাবে, যাতে জরুরি অ্যালার্ট কখনোই স্প্যাম ফোল্ডারে না হারায়।
* **"What If?" চ্যালেঞ্জ:** বাংলাদেশের ব্যাংক, মোবাইল ফিন্যান্সিয়াল সার্ভিস ও ই-কমার্স সাইটগুলোর পাবলিক `DNS` (`TXT`) রেকর্ড স্ক্যান করে যদি একটি ওপেন-সোর্স **DMARC Health Dashboard** বানানো হয়, তবে কত শতাংশ প্রতিষ্ঠানের ডোমেইন এখনো স্পুফিংয়ের ঝুঁকিতে আছে তা এক ক্লিকেই দেখা যাবে!

## ৮. Build-from-Scratch Challenge (হাতেকলমে প্রমাণ)

1. **Level 0–1 (৳০ ঘরোয়া এক্সপেরিমেন্ট — নিজের Gmail-এ লাইভ SPF/DKIM/DMARC দেখা):**
   * তোমার কম্পিউটারে **Gmail** খোলো এবং কোনো একটি ব্যাংকের বা GitHub-এর আসল ইমেইল ওপেন করো।
   * ডান দিকের কোণায় ৩টি ডট (`⋮`) মেনুতে ক্লিক করে **"Show original" (মূল বার্তা দেখুন)** বাটনে ক্লিক করো।
   * **কী দেখবে?** একদম ওপরেই একটি পরিষ্কার বক্সে লেখা থাকবে: `SPF: PASS with IP ...`, `DKIM: PASS with domain ...`, এবং `DMARC: PASS`! এবার তোমার **Spam** ফোল্ডারের একটি ভুয়া মেইলে গিয়ে একইভাবে "Show original" চেক করে দেখো কীভাবে সেখানে `SPF` বা `DMARC: FAIL` লেখা থাকে!
   * **Feynman Test:** এই স্ক্রিনটি তোমার পরিবারের কাউকে দেখিয়ে ৩ লাইনে বুঝিয়ে দাও—কেন Gmail আসল মেইল আর স্ক্যাম মেইল আলাদা করতে পারে।
2. **Level 2–3 (Builder / Engineer):**
   * টার্মিনালে `dig TXT google.com +short` এবং `dig TXT _dmarc.google.com +short` (অথবা Windows-এ `nslookup -type=txt _dmarc.google.com`) চালিয়ে বাস্তব `SPF` ও `DMARC` রেকর্ড পড়ে দেখো।
   * উপরের Python কোডটি আপগ্রেড করে `DMARC` রিপোর্টে `p=quarantine` এবং `Lookalike Domain` (`safe-bannk.com`) চেক করার একটি সিম্পল Levenshtein-distance অ্যালার্ট যোগ করো।
3. **PhD+ (Research & Invention):**
   * **MTA-STS (Mail Transfer Agent Strict Transport Security)** ও **DANE (TLSA + DNSSEC)** কীভাবে SMTP সার্ভার-টু-সার্ভার ট্রানজিটের সময় `STARTTLS Downgrade Attack` প্রতিহত করে, তার আর্কিটেকচার বিশ্লেষণ করো।

## ৯. Self-Check Questions (নিজেকে যাচাই করো)

১. **প্রশ্ন:** `SPF` থাকা সত্ত্বেও আলাদা করে `DKIM` লাগে কেন?
<details>
<summary>উত্তর দেখো</summary>
কারণ `SPF` শুধু প্রেরক সার্ভারের IP চেক করে—মেইল ফরওয়ার্ড হলে `SPF` ভেঙে যায় এবং মেইলের ভেতরের লেখা বদলে দিলেও `SPF` তা ধরতে পারে না। কিন্তু `DKIM` পুরো মেইলে ডিজিটাল সিগনেচার দেয়, যা ফরওয়ার্ডেও অটুট থাকে এবং ১টি অক্ষর বদলালেই ধরা পড়ে।
</details>

২. **প্রশ্ন:** `DMARC`-এর মধ্যে **Alignment** বলতে কী বোঝায়?
<details>
<summary>উত্তর দেখো</summary>
`SPF` বা `DKIM` যে ডোমেইনের জন্য পাস করেছে, সেই ডোমেইনটি অবশ্যই ইউজারের ইনবক্সে দৃশ্যমান **`Header From`** ডোমেইনের সাথে মিলতে হবে—না হলে হ্যাকার নিজের ডোমেইনের বৈধ `SPF/DKIM` দিয়ে ব্যাংকের নাম স্পুফ করতে পারত।
</details>

৩. **প্রশ্ন:** যে ডোমেইন থেকে কখনোই কোনো ইমেইল পাঠানো হয় না (Parked Domain), সেখানে `SPF` ও `DMARC` সেট করা কি জরুরি?
<details>
<summary>উত্তর দেখো</summary>
অবশ্যই জরুরি! সেখানে `v=spf1 -all` এবং `v=DMARC1; p=reject;` সেট করে রাখলে কোনো প্রতারক সেই ডোমেইনের নাম ব্যবহার করে ফিশিং মেইল পাঠাতে পারবে না।
</details>

## ১০. Mastery Checklist ও নেভিগেশন

- [ ] নিজের Gmail-এ "Show original" খুলে ৳০ লাইভ `SPF`, `DKIM`, `DMARC` যাচাই ও `Feynman Test` সম্পন্ন করেছি।
- [ ] `Envelope From` বনাম `Header From`, `SPF`, `DKIM` ও `DMARC Alignment` বুঝেছি।
- [ ] Python সিমুলেশন চালিয়ে ৪টি ইমেইল কেস (বৈধ, স্পুফড, টেম্পার্ড, ফরওয়ার্ডেড) যাচাই করেছি।
- [ ] `Lookalike Domain` ফাঁদ ও তথ্যের সত্যতা যাচাইয়ের নৈতিক গুরুত্ব বুঝেছি।

| পূর্ববর্তী অধ্যায় | মূল সূচিপত্র | পরবর্তী অধ্যায় |
| :--- | :--- | :--- |
| [Lesson 18: Global DNS (Anycast, DoH/DoT), CDN ও SYN Cookies](../18-dns-internals-cdn-anycast-and-ddos-mitigation/lesson-18-dns-internals-cdn-anycast-and-ddos-mitigation.md) | [Part-00-Master-Index](https://github.com/MahediIslamNadim/Part-00-Master-Index) | `Lesson 20 (আসছে)` |
