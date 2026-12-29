# Lesson 17: OAuth 2.0, JWT (JSON Web Tokens), RBAC বনাম ABAC ও API Rate Limiting — "Sign in with Google" বাটন কীভাবে পাসওয়ার্ড না দিয়েই নিরাপদে লগইন করায়?

> **এক লাইনের মূল কথা:** এই অধ্যায়টি শেষ করলে আপনি বুঝবেন কীভাবে কোনো অ্যাপে পাসওয়ার্ড না দিয়েই `OAuth 2.0` দিয়ে নিরাপদে অনুমতি দেওয়া যায়, কীভাবে `JWT` ডিজিটাল সিলমোহরের মাধ্যমে পরিচয় প্রমাণ করে, কীভাবে `RBAC` ও `ABAC` অ্যাক্সেস নিয়ন্ত্রণ করে, এবং কীভাবে `Token Bucket` অ্যালগরিদম দিয়ে `API Rate Limiting` সার্ভারকে বাঁচায়।

| মেটাডেটা | বিবরণ |
| :--- | :--- |
| **Repo Part** | `Part-14-Networking-and-Security` |
| **Difficulty Tier** | `Level 0: Kids → Level 3: Engineer / PhD+` |
| **আনুমানিক সময়** | `৫৫ মিনিট পড়া + ৭৫ মিনিট Build Challenge` |
| **পূর্বশর্ত (Prerequisites)** | [Lesson 07: TLS Handshake ও Digital Signatures](../07-cryptography-and-tls/lesson-07-tls-handshake-public-key-cryptography-and-digital-signatures.md), [Lesson 09: API Security](../09-web-security-and-hardening/lesson-09-ssh-hardening-fail2ban-ddos-protection-and-api-security.md) |
| **সংশ্লিষ্ট অন্যান্য Part** | `Part-12-Programming-and-Algorithms`, `Part-13-Operating-Systems`, `Part-05-Game-Theory-and-World` |
| **Audio / Visual লিংক** | [অডিও স্ক্রিপ্ট (Plain-Text Bengali Audio)](lesson-17-audio-script.txt) |

## ১. The Hook (বাস্তব ধাঁধা বা কৌতূহলের প্রশ্ন)

* **দৃশ্যপট / প্রশ্ন:** আপনি নতুন একটি গেম বা ফটো এডিটিং ওয়েবসাইটে ঢুকলেন। সেখানে লেখা আছে **"Sign in with Google"**। আপনি ক্লিক করলেন, Google জানতে চাইল—"এই অ্যাপটি কি আপনার নাম ও ইমেইল দেখতে পারবে?" আপনি "Allow" দিলেন, আর সাথে সাথেই লগইন হয়ে গেল! অবাক করা ব্যাপার হলো, ওই নতুন ওয়েবসাইটটি কিন্তু আপনার Google পাসওয়ার্ড কখনোই জানল না। প্রশ্ন হলো: **পাসওয়ার্ড ছাড়া ওই ওয়েবসাইটটি কীভাবে নিশ্চিত হলো যে আপনিই আসল ব্যবহারকারী, আর সে কেন আপনার Gmail-এর সব চিঠি মুছে ফেলতে পারে না?**
* **প্রচলিত ভুল ধারণা (Common Myth):** অনেকেই ভাবেন "Sign in with Google" বাটনে ক্লিক করলে Google আমাদের পাসওয়ার্ড ওই ওয়েবসাইটকে গোপনে দিয়ে দেয়, অথবা `JWT` টোকেন এনক্রিপ্ট করা থাকে বলে কেউ এর ভেতরের লেখা পড়তে পারে না। দুটি ধারণাই মারাত্মক ভুল! `OAuth 2.0` কখনোই পাসওয়ার্ড শেয়ার করে না; বরং একটি সীমিত ক্ষমতার **Access Token** দেয়। আর সাধারণ `JWT` (JWS) এনক্রিপ্টেড নয়—এটি শুধু `Base64Url` এনকোড করা ও ডিজিটাল সই (Signature) দেওয়া খোলা কার্ড, যা যে কেউ পড়তে পারে কিন্তু কেউ বদলাতে পারে না।

## ২. ELI5 ও Read-Aloud Layer (৫ বছরের শিশু ও একদম নতুনদের জন্য)

* **সহজ গল্প / উপমা (Analogy):** ধরুন আপনি একটি বিশাল হোটেলে উঠেছেন। রিসেপশনে আপনি নিজের আসল পরিচয়পত্র (Passport) দেখিয়ে প্রমাণ করলেন আপনি কে—এটাকে বলে **Authentication (AuthN)**। এরপর রিসেপশন আপনাকে একটি প্লাস্টিকের **কী-কার্ড (Key Card)** দিল, যেটা দিয়ে শুধু আপনার রুম (রুম নম্বর ৩০২) আর সুইমিং পুল খোলা যায়, কিন্তু হোটেলের ক্যাশ-ভল্ট বা অন্যের রুম খোলা যায় না—এটাকে বলে **Authorization (AuthZ)**। `OAuth 2.0` হলো সেই রিসেপশন ব্যবস্থা, `JWT` হলো সেই জাদুর কী-কার্ড যার গায়ে রুম নম্বর আর মেয়াদ লেখা থাকে ও হোটেলের গোপন সিলমোহর দেওয়া থাকে। আর লিফটে যদি কেউ এক সেকেন্ডে ১০০ বার বাটন টিপে লিফট জ্যাম করতে চায়, তখন দারোয়ান তাকে মিনিটে ৫ বারের বেশি চাপতে দেয় না—এটাই হলো **API Rate Limiting**।
* **Mentor / Parent Read-Aloud Script:**
  > "তুমি কি কখনো বড় হোটেলে দরজা খোলার প্লাস্টিকের কার্ড দেখেছ? ভাবো তো, হোটেল ম্যানেজার যদি তোমাকে পুরো হোটেলের মাস্টার চাবি না দিয়ে শুধু তোমার ঘরের কার্ড দেয় এবং কার্ডটা আগামীকাল সকাল ১১টার পর নিজে থেকেই অকেজো হয়ে যায়, তবে তোমার আর হোটেলের দুজনেরই নিরাপত্তা কতটা বেড়ে যাবে?"

## ৩. First Principles Breakdown (গোড়া থেকে যুক্তি ও মূল কাঠামো)

1. **মৌলিক নিয়ম ১ (AuthN বনাম AuthZ ও OAuth 2.0 + PKCE):** পরিচয় যাচাই (**Authentication / OpenID Connect**) আর কাজের অনুমতি দেওয়া (**Authorization / OAuth 2.0**) দুটি সম্পূর্ণ আলাদা ধাপ। `OAuth 2.0 Authorization Code Flow with PKCE` পদ্ধতিতে অ্যাপটি সরাসরি টোকেন পায় না; আগে একটি স্বল্পমেয়াদী `Authorization Code` পায়, তারপর গোপন কোড-ভেরিফায়ার (`code_verifier`) মিলিয়ে ব্যাকএন্ড থেকে নিরাপদে `Access Token` সংগ্রহ করে।
2. **মৌলিক নিয়ম ২ (Stateless JWT ও Cryptographic Signature):** আগের যুগে সার্ভারকে প্রতিবার ডেটাবেজে গিয়ে দেখতে হতো এই সেশন কুকি বৈধ কি না। `JWT` তিনটি অংশ নিয়ে গঠিত: `Header.Payload.Signature`। সার্ভারে একটি গোপন চাবি (`HMAC-SHA256` বা প্রাইভেট কী `RS256`) দিয়ে `Header + Payload`-এর ওপর ডিজিটাল স্বাক্ষর তৈরি করা হয়। কেউ যদি `Payload`-এ নিজের `role: "user"` বদলে `role: "admin"` লিখে দেয়, তাহলে স্বাক্ষর আর মিলবে না এবং সার্ভার তৎক্ষণাৎ টোকেনটি বাতিল করবে।
3. **মৌলিক নিয়ম ৩ (RBAC বনাম ABAC ও Rate Limiting):** পরিচয় প্রমাণ হওয়ার পরও সবাই সব কিছু করতে পারবে না। **RBAC (Role-Based Access Control)** শুধু পদের ওপর ভিত্তি করে অনুমতি দেয় (যেমন: `Admin`, `Editor`, `Viewer`)। কিন্তু **ABAC (Attribute-Based Access Control)** সূক্ষ্ম শর্ত দেখে—যেমন "শুধু সকাল ৯টা থেকে বিকাল ৫টার মধ্যে, নিজের ডিপার্টমেন্টের ফাইল, অফিসের IP থেকে দেখা যাবে"। এর সাথে **Token Bucket Rate Limiting** প্রতি ব্যবহারকারীকে নির্দিষ্ট হারে API রিকোয়েস্টের কোটা দেয়, যাতে কোনো বট বা হ্যাকার সার্ভার অচল না করতে পারে।

```mermaid
flowchart LR
    U["User (Browser / App)"] -->|"1. Click Sign in"| C["Client App"]
    C -->|"2. Redirect + PKCE Challenge"| AS["Authorization Server (Google / Auth0)"]
    AS -->|"3. Auth Code"| C
    C -->|"4. Code + Verifier"| AS
    AS -->|"5. Signed JWT Access Token"| C
    C -->|"6. API Request + Bearer JWT"| GW["API Gateway (Rate Limiter + AuthZ)"]
    GW -->|"7. Verify Signature & RBAC/ABAC"| API["Protected Resource Server"]
```

## ৪. Deep Math, Science & Engineering Layer (গভীর তত্ত্ব — PhD+ মানদণ্ড)

* **মূল সমীকরণ / সূত্র:**
  ১. **JWT Signature (HMAC-SHA256):**
  $$\text{JWT} = B_{64}(H) \;\Vert\; \text{"."} \;\Vert\; B_{64}(P) \;\Vert\; \text{"."} \;\Vert\; B_{64}\!\left(\text{HMAC}_{\text{SHA256}}\!\left(K_{\text{secret}},\; B_{64}(H) \;\Vert\; \text{"."} \;\Vert\; B_{64}(P)\right)\right)$$
  এখানে $B_{64}$ হলো `Base64Url` এনকোডিং (প্যাডিং `=` ছাড়া), $H$ হলো Header JSON, $P$ হলো Payload JSON, এবং $K_{\text{secret}}$ হলো সার্ভারের গোপন কী।

  ২. **Token Bucket Rate Limiting সমীকরণ:**
  ধরি বাকেটের সর্বোচ্চ ধারণক্ষমতা $C$ (Burst Capacity), প্রতি সেকেন্ডে টোকেন ভরার হার $r$ (Refill Rate), এবং সময় $t_0$ থেকে $t$ পর্যন্ত অতিবাহিত সময় $\Delta t = t - t_0$। তাহলে নতুন টোকেন সংখ্যা:
  $$T(t) = \min\!\big(C,\; T(t_0) + r \cdot \Delta t\big)$$
  যদি $T(t) \ge 1$ হয়, তবে রিকোয়েস্ট অনুমোদিত হয় এবং $T(t) \leftarrow T(t) - 1$; অন্যথায় সার্ভার `HTTP 429 Too Many Requests` ফেরত দেয়।

* **তুলনামূলক ছক (Access Control ও Rate Limiting কৌশল):**

| বৈশিষ্ট্য | RBAC (Role-Based) | ABAC (Attribute-Based) | Token Bucket Limiter | Fixed Window Counter |
| :--- | :--- | :--- | :--- | :--- |
| **মূল ভিত্তি** | ব্যবহারকারীর পদবি (`Role`) | ব্যবহারকারী, রিসোর্স ও সময়ের শর্ত | অবিরাম টোকেন রিফিল + Burst | নির্দিষ্ট মিনিটে রিকোয়েস্ট গোনা |
| **বাস্তবায়ন জটিলতা** | সহজ ও দ্রুত | মাঝারি থেকে জটিল | সহজ ($O(1)$ সময় ও মেমরি) | সবচেয়ে সহজ |
| **বড় দুর্বলতা** | Role Explosion (অসংখ্য পদবি) | পলিসি ডিবাগ করা কঠিন | খুব বড় Burst ঠিকমতো সীমা বাঁধতে হয় | Window সীমানায় ২ গুণ ট্রাফিক স্পাইক |
| **কোথায় সেরা?** | সাধারণ ওয়েব অ্যাপ ও টিম পোর্টাল | ব্যাংকিং, হাসপাতাল ও Zero-Trust | আধুনিক API Gateway ও মাইক্রোসার্ভিস | সাধারণ প্রোটোটাইপ |

* **কোড / হার্ডওয়্যার / সিস্টেম ডিজাইন (Runnable Python: শূন্য থেকে JWT Sign/Verify + Tamper Detection + Token Bucket Rate Limiter):**

```python
import base64
import hashlib
import hmac
import json
import time

def b64url_encode(data: bytes) -> str:
    return base64.urlsafe_b64encode(data).rstrip(b"=").decode("ascii")

def b64url_decode(text: str) -> bytes:
    padding = "=" * (-len(text) % 4)
    return base64.urlsafe_b64decode(text + padding)

def create_jwt(payload: dict, secret: str) -> str:
    header = {"alg": "HS256", "typ": "JWT"}
    h_b64 = b64url_encode(json.dumps(header, separators=(",", ":")).encode())
    p_b64 = b64url_encode(json.dumps(payload, separators=(",", ":")).encode())
    signing_input = f"{h_b64}.{p_b64}".encode("ascii")
    sig = hmac.new(secret.encode(), signing_input, hashlib.sha256).digest()
    return f"{h_b64}.{p_b64}.{b64url_encode(sig)}"

def verify_jwt(token: str, secret: str) -> tuple[bool, dict | str]:
    try:
        h_b64, p_b64, s_b64 = token.split(".")
        header = json.loads(b64url_decode(h_b64))
        if header.get("alg") != "HS256":
            return False, "Rejected: unsupported algorithm (prevents alg:none attack)"
        expected_sig = hmac.new(
            secret.encode(), f"{h_b64}.{p_b64}".encode("ascii"), hashlib.sha256
        ).digest()
        actual_sig = b64url_decode(s_b64)
        if not hmac.compare_digest(expected_sig, actual_sig):
            return False, "Rejected: invalid signature (token tampered!)"
        payload = json.loads(b64url_decode(p_b64))
        if payload.get("exp", 0) < int(time.time()):
            return False, "Rejected: token expired"
        return True, payload
    except Exception as exc:
        return False, f"Rejected: malformed token ({exc})"

class TokenBucket:
    def __init__(self, capacity: float, refill_rate_per_sec: float):
        self.capacity = capacity
        self.rate = refill_rate_per_sec
        self.tokens = capacity
        self.last_refill = time.monotonic()

    def allow_request(self) -> bool:
        now = time.monotonic()
        elapsed = now - self.last_refill
        self.tokens = min(self.capacity, self.tokens + elapsed * self.rate)
        self.last_refill = now
        if self.tokens >= 1.0:
            self.tokens -= 1.0
            return True
        return False

if __name__ == "__main__":
    SECRET = "super-strong-256bit-server-secret"
    now = int(time.time())
    token = create_jwt({"sub": "esp-node-04", "role": "sensor", "exp": now + 60}, SECRET)
    print("Valid JWT check:", verify_jwt(token, SECRET))

    # Simulate attacker tampering payload to escalate role to admin
    h_part, _, s_part = token.split(".")
    evil_payload = b64url_encode(json.dumps({"sub": "esp-node-04", "role": "admin", "exp": now + 60}).encode())
    tampered_token = f"{h_part}.{evil_payload}.{s_part}"
    print("Tampered JWT check:", verify_jwt(tampered_token, SECRET))

    # Simulate Token Bucket Rate Limiter (capacity=3, refill=1 req/sec)
    bucket = TokenBucket(capacity=3, refill_rate_per_sec=1.0)
    results = [bucket.allow_request() for _ in range(5)]
    print("Burst of 5 requests (cap=3):", results)
```

* **Edge Cases ও Failure Modes:**
  1. **`alg: none` ও Key Confusion Attack:** কিছু পুরনো JWT লাইব্রেরি Header-এ `"alg": "none"` থাকলে স্বাক্ষর যাচাই না করেই টোকেন গ্রহণ করত! সমাধান হলো সার্ভারে সবসময় অনুমোদিত অ্যালগরিদম হার্ডকোড করে (`header["alg"] == "RS256"` বা `"HS256"`) যাচাই করা।
  2. **JWT Revocation সমস্যা:** যেহেতু `JWT` stateless, কেউ লগআউট করলে বা ফোন চুরি হলে মেয়াদ (`exp`) শেষ না হওয়া পর্যন্ত টোকেন সচল থাকে। তাই ইঞ্জিনিয়াররা **Short-lived Access Token (৫–১৫ মিনিট)** + **Refresh Token Rotation** এবং জরুরি বাতিলের জন্য Redis-এ `jti` (JWT ID) Denylist ব্যবহার করেন।
  3. **IoT / `ESP` ডিভাইসে Clock Skew:** `ESP` মাইক্রোকন্ট্রোলারে যদি NTP দিয়ে সময় সিঙ্ক না থাকে, তবে `exp` ও `iat` যাচাইয়ে ব্যর্থ হয়ে বৈধ টোকেনও বাতিল হয়ে যাবে। তাই `ESP` বুট হওয়ার সাথে সাথেই NTP টাইম সিঙ্ক এবং ৩০ সেকেন্ডের Clock Skew Tolerance রাখা জরুরি।

## ৫. Game Theory & World Lens (কৌশলগত বিশ্লেষণ ও বাস্তব দুনিয়া)

| Game Theory উপাদান | এই অধ্যায়ের সাথে বাস্তব সংযোগ |
| :--- | :--- |
| **Players & Incentives** | ব্যবহারকারী চায় ঝামেলামুক্ত লগইন ও গোপনীয়তা; থার্ড-পার্টি অ্যাপ চায় বেশি ডেটা অ্যাক্সেস; হ্যাকার চায় চুরি করা টোকেন দিয়ে বিনা খরচে সিস্টেম দখল করতে। |
| **Dominant Strategy** | **Principle of Least Privilege (ন্যূনতম প্রয়োজনীয় অনুমতি)**—প্রতিটি অ্যাপ বা `ESP` ডিভাইসকে শুধু ততটুকুই Scope ও সময়সীমা দেওয়া যতটুকু কাজ করার জন্য অপরিহার্য। |
| **Red-Ocean / Exploitation Trap** | অসচেতন ব্যবহারকারীরা "Sign in with Google" বা Facebook-এ না পড়েই "Read/Delete all emails" বা "Manage contacts"-এর অনুমতি দিয়ে দেয়, ফলে অচেনা অ্যাপ তাদের ডেটা বিক্রি বা অপব্যবহার করতে পারে। |
| **Second-Order Effects** | `OAuth 2.0` ও `Rate Limiting` ইন্টারনেটে Open API ইকোসিস্টেম সম্ভব করেছে; আবার এর ফলে বড় Identity Provider-দের ওপর কেন্দ্রীভূত নির্ভরতাও (Single Point of Failure) তৈরি হয়েছে। |

## ৬. Ethical & Moral Anchor (ধার্মিকতা, নৈতিকতা ও চরিত্রের ভিত্তি)

* **সৃষ্টিতত্ত্ব ও বিনয়:** ইসলামে **আমানত (Trust)** ও **সীমারেখা (Hudud)** অত্যন্ত গুরুত্বপূর্ণ। কাউকে একটি নির্দিষ্ট কাজের দায়িত্ব দেওয়া মানে তাকে সীমাহীন ক্ষমতা দেওয়া নয়। `Authorization` ও `Scope` সেই আমানতদারিতারই ডিজিটাল রূপ।
* **নৈতিক সীমারেখা (Red Lines):** একজন ডেভেলপার হিসেবে কখনোই ব্যবহারকারীর অজান্তে অপ্রয়োজনীয় OAuth Scope চাওয়া, পাসওয়ার্ড বা গোপন টোকেন Plain-text লগে সেভ করা, অথবা কারও অনুমতি ছাড়া API-তে Brute-Force / Rate-Limit বাইপাস অ্যাটাক চালানো সম্পূর্ণ অনৈতিক ও হারাম।
* **আত্মমূল্যায়ন প্রশ্ন:** আমি যখন নিজের কোনো অ্যাপ বা `ESP` সিস্টেমে ব্যবহারকারীর ডেটা ও টোকেন হ্যান্ডেল করছি, তখন কি আমি সেই ডেটাকে নিজের আমানত মনে করে সর্বোচ্চ সুরক্ষা দিচ্ছি?

## ৭. Ultra-Creativity & Cross-Domain Synthesis (জিনিয়াস সংযোগ)

* **Cross-Domain সংযোগ:** মানবদেহের **রোগ প্রতিরোধ ব্যবস্থা (Immune System)** ঠিক `JWT` ও `ABAC`-এর মতো কাজ করে! প্রতিটি সুস্থ কোষের গায়ে **MHC Class-I** নামের একটি প্রোটিন "টোকেন" থাকে। আমাদের T-Cell (API Gateway) সেই টোকেনের সিগনেচার পরীক্ষা করে; ভাইরাস আক্রান্ত কোষ যখন নকল বা ভাঙা টোকেন দেখায়, তখনই প্রতিরোধ ব্যবস্থা তাকে নিষ্ক্রিয় করে।
* **"What If?" চ্যালেঞ্জ:** ধরুন আপনার গ্রামের স্মার্ট সেচ পাম্পের `ESP` ডিভাইসটি ইন্টারনেট ছাড়াই অফলাইনে কাজ করে, কিন্তু আপনি চান শুধু অনুমোদিত কৃষকই তার ফোনের Bluetooth দিয়ে নির্দিষ্ট ২ ঘণ্টার জন্য পাম্প চালাতে পারবে। কীভাবে আপনি একটি **Offline Signed JWT + Local Clock** দিয়ে ইন্টারনেট ছাড়াই `OAuth`-এর মতো নিরাপদ অ্যাক্সেস সিস্টেম বানাবেন?

## ৮. Build-from-Scratch Challenge (হাতেকলমে প্রমাণ)

1. **Level 0–1 (শিশু ও নতুনদের জন্য — ৳০ হোম এক্সপেরিমেন্ট ও Feynman Test):**
   * **৳০ হোটেল কী-কার্ড ও সিলমোহর খেলা:** একটি সাদা কাগজে ৩টি অংশ লিখুন—উপরে "ধরন: গেস্ট কার্ড", মাঝখানে "নাম: রহিম, ঘর: ২, মেয়াদ: বিকাল ৫টা", আর নিচে নিজের হাতের বিশেষ একটি গোপন স্বাক্ষর বা কোড সংখ্যা (যেমন প্রতিটি অক্ষরের সংখ্যা যোগ করে ৩ দিয়ে গুণ)। এবার আপনার ছোট ভাই বা বন্ধুকে কার্ডটি দিয়ে বলুন "ঘর: ২" বদলে "ঘর: ক্যাশ-ভল্ট" লিখতে। আপনি নিচের গোপন কোডটি আবার হিসাব করে হাতেনাতে ধরে ফেলবেন যে কার্ডটি জাল করা হয়েছে! এটাই `JWT Signature Verification`।
   * **Feynman Test:** ৫ বছরের একজন শিশুকে "পাসওয়ার্ড" আর "হোটেলের অস্থায়ী কী-কার্ড"-এর পার্থক্য ৩ বাক্যে বুঝিয়ে বলুন।
2. **Level 2–3 (Builder / Engineer):**
   * উপরের Python কোডটি চালিয়ে দেখুন, এরপর এতে একটি `ABAC` ফাংশন যোগ করুন যা শুধু `role == "sensor"` এবং বর্তমান ঘণ্টা `6 <= hour <= 22` হলেই ডেটা আপলোডের অনুমতি দেবে। সাথে একটি `ESP` HTTP ক্লায়েন্টের জন্য Bearer Token হেডার যুক্ত করার ডিজাইন লিখুন।
3. **PhD+ (Research & Invention):**
   * **DPoP (Demonstrating Proof-of-Possession, RFC 9449)** পড়ুন: সাধারণ Bearer `JWT` চুরি হয়ে গেলে অন্য ডিভাইস থেকেও ব্যবহার করা যায়। DPoP কীভাবে প্রতিটি টোকেনকে ক্লায়েন্টের প্রাইভেট কী-এর সাথে বেঁধে দিয়ে Token Theft সম্পূর্ণ অকেজো করে, তার একটি আর্কিটেকচার ডায়াগ্রাম তৈরি করুন।

## ৯. নিজেকে যাচাই করুন (Self-Check Questions)

1. সাধারণ `JWT`-এর ভেতরের `Payload` অংশটি কি পাসওয়ার্ডের মতো গোপন থাকে?
   <details><summary>উত্তর দেখুন</summary>না। সাধারণ `JWT` (JWS) শুধু `Base64Url` এনকোড করা থাকে, এনক্রিপ্ট করা নয়। যে কেউ সেটি ডিকোড করে পড়তে পারে; তাই কখনোই `JWT` পে-লোডে পাসওয়ার্ড বা ক্রেডিট কার্ড নম্বর রাখা যাবে না। এর শক্তি হলো ডিজিটাল স্বাক্ষর (Integrity), গোপনীয়তা নয়।</details>

2. `OAuth 2.0`-এ `PKCE` (Proof Key for Code Exchange) কেন ব্যবহার করা হয়?
   <details><summary>উত্তর দেখুন</summary>মোবাইল অ্যাপ বা সিঙ্গেল-পেজ ওয়েব অ্যাপে `client_secret` নিরাপদে লুকিয়ে রাখা যায় না। `PKCE` প্রতিটি লগইনের জন্য একটি নতুন ওয়ান-টাইম গোপন `code_verifier` ও তার হ্যাশ `code_challenge` ব্যবহার করে, যাতে মাঝপথে কেউ `Authorization Code` চুরি করলেও সেটি দিয়ে `Access Token` নিতে না পারে।</details>

3. একটি সার্ভারের `Token Bucket` Rate Limiter-এ `Capacity = 10` এবং `Refill Rate = 2 tokens/sec`। হঠাৎ এক সেকেন্ডে ১৫টি রিকোয়েস্ট এলে কতটি পাস হবে এবং কতটি `HTTP 429` পাবে?
   <details><summary>উত্তর দেখুন</summary>বাকেট পূর্ণ থাকায় প্রথম ১০টি রিকোয়েস্ট তাৎক্ষণিকভাবে পাস হবে (Burst Capacity) এবং বাকি ৫টি রিকোয়েস্ট `HTTP 429 Too Many Requests` এরর পাবে। পরের ১ সেকেন্ডে বাকেটে আবার ২টি নতুন টোকেন জমা হবে।</details>

## ১০. Mastery Checklist ও নেভিগেশন

- [ ] `Feynman Test` পাস করেছি (AuthN বনাম AuthZ ও হোটেল কী-কার্ড উপমা বোঝাতে পারি)।
- [ ] `OAuth 2.0 + PKCE`, `JWT Signature` ও `alg: none` / Revocation `Failure Mode` বুঝেছি।
- [ ] `RBAC` বনাম `ABAC` এবং `Token Bucket` গণিত ও Python কোড চালিয়ে যাচাই করেছি।
- [ ] `Game Theory` (Least Privilege) ও নৈতিক সীমারেখা বিশ্লেষণ করেছি।
- [ ] **Build-from-Scratch Challenge** (৳০ কাগজের সিলমোহর পরীক্ষা) সম্পন্ন করেছি।

| পূর্ববর্তী অধ্যায় | মূল সূচিপত্র | পরবর্তী অধ্যায় |
| :--- | :--- | :--- |
| [Lesson 16: Buffer Overflow, ASLR, XSS/CSRF ও Browser Sandboxing](../16-web-exploitation-memory-safety-and-browser-sandboxing/lesson-16-buffer-overflow-aslr-csrf-xss-and-browser-sandbox.md) | [Part-00-Master-Index](https://github.com/MahediIslamNadim/Part-00-Master-Index) | `Lesson 18: প্রস্তুত হচ্ছে` |
