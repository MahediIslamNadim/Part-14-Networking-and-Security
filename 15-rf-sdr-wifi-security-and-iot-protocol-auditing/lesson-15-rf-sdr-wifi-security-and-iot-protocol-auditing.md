# Lesson 15: Wireless Security (WPA3), SDR (Software-Defined Radio), Rolling Codes ও IoT/ESP RF Auditing — বাতাসে ভাসা অদৃশ্য রেডিও সিগন্যাল কীভাবে নিরাপদ থাকে?

> **এক লাইনের মূল কথা:** এই অধ্যায়টি শেষ করলে তুমি বুঝতে পারবে কীভাবে `Wi-Fi` (`WPA3`), গাড়ি/গ্যারেজের `Rolling Code`, `SDR` (Software-Defined Radio) এবং `ESP` ওয়্যারলেস লিংকে বাতাসে ভাসা রেডিও সিগন্যালকে আড়ি পাতা, `Replay Attack` ও `Deauth` থেকে গাণিতিকভাবে সুরক্ষিত রাখা হয়।

| মেটাডেটা | বিবরণ |
| :--- | :--- |
| **Repo Part** | `Part-14-Networking-and-Security` |
| **Difficulty Tier** | `Level 0: Kids -> Level 3: Engineer / PhD+` |
| **আনুমানিক সময়** | `৫৫ মিনিট পড়া + ৭৫ মিনিট Build Challenge` |
| **পূর্বশর্ত (Prerequisites)** | [Lesson 07: TLS Handshake ও Public-Key Crypto](../07-cryptography-and-tls/lesson-07-tls-handshake-public-key-cryptography-and-digital-signatures.md), [Lesson 14: HSM, FIDO2 Passkeys ও Side-Channel Defense](../14-hardware-security-hsm-fido2-passkeys-and-side-channel-defense/lesson-14-hardware-security-hsm-fido2-passkeys-and-side-channel-defense.md) |
| **সংশ্লিষ্ট অন্যান্য Part** | `Part-06-Electronics-Fundamentals`, `Part-07-PCB-and-Embedded`, `Part-11-Drones-and-Aerodynamics` |
| **Audio / Visual লিংক** | [Lesson 15 প্লেইন-টেক্সট অডিও স্ক্রিপ্ট](lesson-15-audio-script.txt) |

## ১. The Hook (বাস্তব ধাঁধা বা কৌতূহলের প্রশ্ন)

* **দৃশ্যপট / প্রশ্ন:** তারের (`Ethernet`) নেটওয়ার্কে আড়ি পাততে হলে হ্যাকারকে তোমার ঘরে ঢুকে তার কাটতে হয়। কিন্তু `Wi-Fi`, ব্লুটুথ, ড্রোনের রিমোট, বা গাড়ির চাবির রেডিও সিগন্যাল দেয়াল ভেদ করে বাতাসে চারদিকে ছড়িয়ে পড়ে—যেকোনো কেউ রাস্তায় দাঁড়িয়ে একটি সস্তা রেডিও রিসিভার দিয়ে সেই সিগন্যাল রেকর্ড করে ফেলতে পারে! তাহলে প্রশ্ন হলো: **একজন ব্যক্তি যদি তোমার গাড়ির রিমোট চাপার রেডিও সিগন্যালটা রেকর্ড করে নেয় এবং পরে একই সিগন্যাল আবার বাতাসে ছেড়ে দেয় (`Replay Attack`), তবে গাড়ির দরজা খুলে যায় না কেন? আর নতুন `WPA3` কীভাবে পুরোনো `WPA2`-এর অফলাইন পাসওয়ার্ড ক্র্যাকিং বন্ধ করে দিল?**
* **প্রচলিত ভুল ধারণা (Common Myth):** অনেকেই মনে করেন, `Wi-Fi` নেটওয়ার্কের নাম (`SSID`) লুকিয়ে রাখলে বা `MAC Address Filtering` চালু করলেই নেটওয়ার্ক নিরাপদ হয়ে যায়, অথবা গাড়ির রিমোটের সিগন্যাল শুধু এনক্রিপ্ট করলেই তা আর নকল করা যাবে না। বাস্তবে লুকানো `SSID` ও `MAC Address` বাতাসে প্লেইন-টেক্সটেই ভাসে, আর একই এনক্রিপ্টেড সিগন্যাল বারবার ব্যবহার করলে চাবি না জেনেই সেটি রেকর্ড করে চালিয়ে (`Replay`) দরজা খোলা যায়!

## ২. ELI5 ও Read-Aloud Layer (৫ বছরের শিশু ও একদম নতুনদের জন্য)

* **সহজ গল্প / উপমা (Analogy):**
  ধরো তুমি আর তোমার বন্ধু মাঠে দাঁড়িয়ে চিৎকার করে কথা বলছ—মাঠের সবাই তোমাদের কথা শুনতে পাচ্ছে! এটাই হলো রেডিও ওয়েভ বা ওয়্যারলেস সিগন্যাল।
  যদি তোমাদের গোপন দরজা খোলার কোড প্রতিদিন একই থাকে (ধরো "খুল যা সিমসিম"), তবে ঝোপের আড়ালে লুকানো কেউ সেটা রেকর্ড করে পরে বাজিয়ে দিলেই দরজা খুলে যাবে! এটাই **Static Code**-এর বিপদ।
  এবার ভাবো **Rolling Code**: তোমাদের দুজনের কাছেই ১,০০০ পাতার একই গোপন বই আছে। আজ তুমি বললে ১ নম্বর পাতার কোড—দরজা খুলল আর দুজনেই ১ নম্বর পাতা ছিঁড়ে ফেললে! কাল ২ নম্বর পাতা। এখন কেউ ১ নম্বর পাতার কথা রেকর্ড করে আবার বললেও দরজা আর খুলবে না, কারণ সেই পাতা তো আগেই বাতিল!
  আর **WPA3 (SAE)** হলো এমন এক জাদুর করমর্দন, যেখানে প্রতিবার দেখা হলে দুজন মিলে একদম নতুন একটা গোপন ভাষা বানিয়ে নেয়—কেউ বাইরে থেকে পুরোনো কথোপকথন রেকর্ড করে বাড়িতে নিয়ে গিয়ে লাখ লাখ পাসওয়ার্ড চেষ্টা করলেও কিছুই ভাঙতে পারে না!
* **Mentor / Parent Read-Aloud Script:**
  > "তুমি কি কখনো ভেবেছ, টিভির রিমোট বা গাড়ির চাবি চাপলে অদৃশ্য আলো বা রেডিও তরঙ্গ বাতাস দিয়ে ছুটে যায়? যদি কেউ তোমার বলা গোপন পাসওয়ার্ড শুনে ফেলে, তবে তো বিপদ! কিন্তু যদি প্রতিবার দরজা খোলার সাথে সাথে পাসওয়ার্ডটা নিজে থেকেই বদলে নতুন হয়ে যায়, তাহলে পুরোনো পাসওয়ার্ড শুনেও কি আর কোনো লাভ হবে? ঠিক এভাবেই স্মার্ট ইঞ্জিনিয়াররা বাতাসের ভেতর দিয়েও নিরাপদে কথা বলে!"

## ৩. First Principles Breakdown (গোড়া থেকে যুক্তি ও মূল কাঠামো)

ওয়্যারলেস বা `RF` (Radio Frequency) নিরাপত্তা তিনটি মৌলিক ভিত্তির ওপর দাঁড়িয়ে আছে:

1. **Shared Medium-এ গোপনীয়তা + Freshness (নতুনত্ব) দুটোই জরুরি:**
   শুধু এনক্রিপশন (`Confidentiality`) যথেষ্ট নয়, কারণ আক্রমণকারী সাইফারটেক্সট না বুঝেও সেটি রেকর্ড করে পুনরায় পাঠাতে (`Replay Attack`) পারে। তাই প্রতিটি প্যাকেটে একটি **Monotonic Counter** বা **Cryptographic Nonce** থাকতে হয়—যাকে `Rolling Code` বা `Replay Protection` বলে।
2. **Offline Dictionary Attack বনাম Online Rate-Limiting (`WPA2` বনাম `WPA3`):**
   `WPA2-PSK`-এর `4-Way Handshake` বাতাস থেকে ধরে ফেললে আক্রমণকারী নিজের শক্তিশালী `GPU`-তে অফলাইনে সেকেন্ডে লাখ লাখ পাসওয়ার্ড অনুমান (`Brute-force`) করতে পারে। `WPA3` এর বদলে **SAE (Simultaneous Authentication of Equals / Dragonfly Handshake)** ব্যবহার করে—যা `Elliptic Curve Diffie-Hellman`-এর মতো প্রতিবার নতুন সেশন-কী তৈরি করে এবং **Forward Secrecy** দেয়। ফলে আক্রমণকারীকে প্রতিটি পাসওয়ার্ড অনুমান করতে হলে সরাসরি রাউটারের সাথে অনলাইনে কথা বলতে হয়, যা রাউটার সহজেই ব্লক করে দেয়!
3. **SDR (Software-Defined Radio) ও Nyquist-এর নিয়ম:**
   আগে প্রতিটি রেডিও ফ্রিকোয়েন্সির জন্য আলাদা হার্ডওয়্যার সার্কিট লাগত। কিন্তু **SDR** অ্যান্টেনার এনালগ রেডিও তরঙ্গকে সরাসরি উচ্চগতির `ADC` দিয়ে ডিজিটাল সংখ্যার স্রোতে (**I/Q Samples** — In-phase ও Quadrature) রূপান্তর করে কম্পিউটারে পাঠায়। ফলে সফটওয়্যার দিয়েই `Wi-Fi`, `LoRa`, `433 MHz` সেন্সর বা `Weather Satellite`-এর স্পেকট্রাম দেখে অডিট ও ডিবাগ করা যায়।

```mermaid
flowchart LR
    A["RF Signal (বাতাসে ভাসা রেডিও তরঙ্গ)"] --> B["Authentication & Freshness (WPA3 SAE / Rolling Counter)"]
    B --> C{"Counter / Nonce কি একদম নতুন?"}
    C -- "হ্যাঁ (Valid & Fresh)" --> D["HMAC / AEAD যাচাই ও ডিক্রিপ্ট"]
    D --> E["নিরাপদ কমান্ড কার্যকর (ESP / Router / Car)"]
    C -- "না (পুরোনো বা Replay)" --> F["প্যাকেট বাতিল (Drop & Alert)"]
```

## ৪. Deep Math, Science & Engineering Layer (গভীর তত্ত্ব — PhD+ মানদণ্ড)

### ক) SDR ও Nyquist-Shannon Sampling এবং I/Q সিগন্যাল গণিত

একটি রেডিও সিগন্যালের ব্যান্ডউইথ $B$ হলে, সেটিকে বিকৃতি ছাড়া ডিজিটাল করতে `Nyquist` শর্ত অনুযায়ী স্যাম্পলিং রেট $f_s$ হতে হয়:

$$f_s \ge 2B \quad (\text{বাস্তব স্যাম্পলিং}), \qquad f_s \ge B \quad (\text{Complex I/Q স্যাম্পলিং})$$

আধুনিক `SDR` সিগন্যালকে জটিল সংখ্যায় (`Complex Baseband`) প্রকাশ করে:

$$s(t) = I(t) + j\,Q(t) = A(t)\,e^{j\phi(t)}$$

যেখানে তাৎক্ষণিক অ্যাম্প্লিচিউড $A(t) = \sqrt{I^2 + Q^2}$ এবং ফেজ $\phi(t) = \arctan2(Q, I)$। এর ফলে `AM`, `FM`, `FSK`, `LoRa Chirp` বা `OFDM`—সবই একই হার্ডওয়্যার দিয়ে বিশ্লেষণ করা যায়।

### খ) ওয়্যারলেস সিকিউরিটি প্রোটোকলের তুলনা

| প্রযুক্তি / প্রোটোকল | কী এক্সচেঞ্জ / প্রমাণীকরণ | `Offline Cracking` ঝুঁকি | `Forward Secrecy` | `Deauth` / `Replay` সুরক্ষা |
| :--- | :--- | :--- | :--- | :--- |
| **WPA2-PSK** | `4-Way Handshake` (Static PMK) | উচ্চ (দুর্বল পাসওয়ার্ড হলে) | নেই | `PMF (802.11w)` ঐচ্ছিক |
| **WPA3-Personal** | `SAE (Dragonfly)` | প্রায় শূন্য (অনলাইন বাধ্যতামূলক) | আছে (প্রতি সেশনে নতুন চাবি) | `PMF (802.11w)` বাধ্যতামূলক |
| **Static 433 MHz Remote** | ফিক্সড কোড (কোনো ক্রিপ্টো নেই) | প্রযোজ্য নয় (প্লেইন) | নেই | কোনো `Replay` সুরক্ষা নেই |
| **Rolling Code (HMAC/AES Counter)** | শেয়ার্ড সিক্রেট + `Monotonic Counter` | প্রায় শূন্য (`128-bit` চাবি) | সীমিত (সেশন-ভিত্তিক হলে আছে) | `Sliding Window` দিয়ে `Replay` ব্লক |
| **ESP-NOW (Encrypted + Counter)** | `CCMP (AES-128)` + অ্যাপ-লেভেল কাউন্টার | প্রায় শূন্য | অ্যাপ-লেভেলে যোগ করা যায় | সিকোয়েন্স নম্বর যাচাই করলে সুরক্ষিত |

### গ) কোড উদাহরণ: Python-এ নিরাপদ Rolling Code + Sliding Window (ESP IoT রিমোটের জন্য)

ধরো তোমার একটি `ESP` দিয়ে বানানো স্মার্ট গেট বা কৃষি-পাম্প রিমোট আছে। যদি পকেটে চাপ লেগে রিমোটের বোতাম ২–৩ বার টিপে যায় (যখন তুমি গেটের বাইরে ছিলে), তবে রিমোটের কাউন্টার এগিয়ে যাবে কিন্তু রিসিভার তা পায়নি। তাই রিসিভার একটি **Sliding Window** (যেমন পরবর্তী `16`টি কাউন্টার) গ্রহণ করে, কিন্তু পুরোনো কোনো কাউন্টার (`<= last_seen`) কখনোই গ্রহণ করে না!

```python
import hashlib
import hmac

class SecureRollingReceiver:
    """ESP / IoT ওয়্যারলেস রিসিভারের জন্য HMAC-SHA256 Rolling Code + Sliding Window প্রতিরক্ষা।"""
    def __init__(self, shared_secret: bytes, window_size: int = 16):
        self._secret = shared_secret
        self.last_counter = 0
        self.window_size = window_size

    def _compute_tag(self, counter: int, command: str) -> str:
        msg = f"{counter}:{command}".encode()
        return hmac.new(self._secret, msg, hashlib.sha256).hexdigest()[:16]

    def verify_packet(self, counter: int, command: str, tag: str) -> tuple[bool, str]:
        # ১. Replay Attack চেক: পুরোনো বা সমান কাউন্টার সাথে সাথে বাতিল
        if counter <= self.last_counter:
            return False, f"BLOCKED (Replay Attack!): counter {counter} <= {self.last_counter}"
        # ২. Sliding Window চেক: অনেক দূরের কাউন্টার বাতিল (Desync / DoS ঠেকাতে)
        if counter > self.last_counter + self.window_size:
            return False, f"BLOCKED (Out of Window): counter {counter} অনেক দূরে!"
        # ৩. Constant-Time HMAC যাচাই
        expected_tag = self._compute_tag(counter, command)
        if not hmac.compare_digest(tag, expected_tag):
            return False, "BLOCKED (Forged Packet / Invalid Signature!)"
        # ৪. বৈধ প্যাকেট: কাউন্টার আপডেট করো যাতে এই প্যাকেট আর কখনো কাজে না লাগে
        self.last_counter = counter
        return True, f"ACCEPTED: '{command}' (নতুন counter = {self.last_counter})"

def send_remote_packet(secret: bytes, counter: int, command: str):
    tag = hmac.new(secret, f"{counter}:{command}".encode(), hashlib.sha256).hexdigest()[:16]
    return counter, command, tag

# --- হাতেকলমে পরীক্ষা ---
SECRET = b"ESP_FARM_PUMP_KEY_2026"
rx = SecureRollingReceiver(SECRET)

# বৈধ প্রথম কমান্ড
pkt1 = send_remote_packet(SECRET, 1, "PUMP_ON")
print("প্যাকেট ১:", rx.verify_packet(*pkt1))

# আক্রমণকারী প্যাকেট ১ রেকর্ড করে আবার পাঠাল (Replay Attack)
print("Replay চেষ্টা:", rx.verify_packet(*pkt1))

# পকেটে ভুলে ২ ও ৩ নম্বর বোতাম চাপা পড়েছে, পরে ৪ নম্বর প্যাকেট এল (Sliding Window কাজ করবে)
pkt4 = send_remote_packet(SECRET, 4, "PUMP_OFF")
print("প্যাকেট ৪ (২-৩ মিস):", rx.verify_packet(*pkt4))

# নকল প্যাকেট চেষ্টা
print("নকল প্যাকেট:", rx.verify_packet(5, "PUMP_ON", "deadbeef12345678"))
```

### ঘ) Edge Cases ও Failure Modes
1. **RollJam (Jam + Capture) আক্রমণ:** বুদ্ধিমান আক্রমণকারী তোমার প্রথম বোতাম চাপার সময় রিসিভারকে জ্যাম করে সিগন্যাল রেকর্ড করে, তারপর দ্বিতীয়বার চাপলে প্রথমটা ছেড়ে দিয়ে দ্বিতীয়টা রেখে দেয়। এর আধুনিক সমাধান হলো **Two-Way Challenge-Response** (রিসিভার একটি র‍্যান্ডম `Nonce` পাঠায় এবং দূরত্ব মাপার জন্য `Ultra-Wideband (UWB)` টাইম-অফ-ফ্লাইট ব্যবহার করে)।
2. **ESP `PMF` ও `WPA3` সাপোর্ট:** অনেক পুরোনো `IoT` ডিভাইস `WPA3` সাপোর্ট না করায় রাউটার `WPA2/WPA3 Transition Mode`-এ চলে—ফলে `Downgrade Attack`-এর ঝুঁকি থাকে। তাই সংবেদনশীল `ESP` ডিভাইসকে আলাদা `VLAN / Guest Network`-এ রাখা এবং `TLS / Application-Layer Encryption` ব্যবহার করা জরুরি।
3. **Counter Persistence on Power Loss:** `ESP` রিবুট হলে যদি `last_counter` শুধু `RAM`-এ থাকে, তবে রিবুটের পর কাউন্টার আবার `0` হয়ে যাবে এবং পুরোনো সব প্যাকেট আবার কাজ করতে শুরু করবে! তাই কাউন্টার অবশ্যই `NVS / Flash` (Wear-Leveling সহ) মেমরিতে সংরক্ষণ করতে হয়।

## ৫. Game Theory & World Lens (কৌশলগত বিশ্লেষণ ও বাস্তব দুনিয়া)

| Game Theory উপাদান | এই অধ্যায়ের সাথে বাস্তব সংযোগ |
| :--- | :--- |
| **Players & Incentives** | `IoT / Car Manufacturer` (কম খরচে হার্ডওয়্যার বানাতে চায়), `User` (এক ক্লিকে তালা খোলা ও দ্রুত ওয়াইফাই চায়), এবং `RF Attacker` (সস্তা `SDR` দিয়ে দূর থেকে দুর্বল প্রোটোকল খুঁজতে চায়)। |
| **Dominant Strategy** | `Defense-in-Depth`: `WPA3` + `PMF`, `HMAC/AES Rolling Code` বা `Two-Way Challenge-Response`, এবং `IoT` ডিভাইসের জন্য আলাদা নেটওয়ার্ক সেগমেন্টেশন। |
| **Red-Ocean / Exploitation Trap** | বাজারে সস্তা `433 MHz` ফিক্সড-কোড রিমোট সুইচ কিনে বাড়ির মেইন গেট বা ফার্মের দামী যন্ত্রে লাগানো—যে কেউ ২ মিনিটে সিগন্যাল কপি করে নিয়ন্ত্রণ নিতে পারে। |
| **Second-Order Effects** | `SDR` সহজলভ্য হওয়ায় নিরাপত্তা গবেষকরা দুর্বল প্রোটোকলগুলো দ্রুত ধরে ফেলতে পারছেন, ফলে আধুনিক গাড়ি, ড্রোন ও স্মার্ট-হোমে `UWB` ও `WPA3`-এর মতো শক্তিশালী স্ট্যান্ডার্ড বাধ্যতামূলক হচ্ছে। |

## ৬. Ethical & Moral Anchor (ধার্মিকতা, নৈতিকতা ও চরিত্রের ভিত্তি)

* **সৃষ্টিতত্ত্ব ও বিনয়:** আমাদের চারপাশের খালি বাতাস আসলে শূন্য নয়—এর ভেতর দিয়ে আলো, তাপ, সূর্যের রশ্মি আর অসংখ্য রেডিও তরঙ্গ একসাথে ছুটে চলেছে কোনো সংঘর্ষ ছাড়াই। অদৃশ্য তরঙ্গের এই সূক্ষ্ম শৃঙ্খলা আমাদের প্রকৌশলগত বিস্ময় ও বিনয় শেখায়।
* **নৈতিক সীমারেখা (Red Lines):** `RF` অডিটিং ও `SDR` কেবল **নিজের মালিকানাধীন ডিভাইস, নিজের ল্যাব বা লিখিত অনুমতিপ্রাপ্ত সিস্টেমের** নিরাপত্তা যাচাইয়ের জন্য বৈধ। অন্যের `Wi-Fi` জ্যাম করা (`Deauth`), প্রতিবেশীর রেডিও সিগন্যাল কপি করা বা লাইসেন্সবিহীন ফ্রিকোয়েন্সিতে ট্রান্সমিট করা আইনত দণ্ডনীয় অপরাধ এবং চরম অনৈতিক (আমানতের খেয়ানত ও মানুষের ক্ষতি)।
* **আত্মমূল্যায়ন প্রশ্ন:** আমি যখন নিজের `ESP` বা ওয়্যারলেস প্রজেক্ট বানাই, তখন কি শুধু "কাজ করলেই হলো" ভেবে প্লেইন-টেক্সটে সিগন্যাল পাঠাই, নাকি ব্যবহারকারীর নিরাপত্তার আমানত হিসেবে `Replay Protection` ও এনক্রিপশন যুক্ত করি?

## ৭. Ultra-Creativity & Cross-Domain Synthesis (জিনিয়াস সংযোগ)

* **Cross-Domain সংযোগ:** বিমান চলাচলের **IFF (Identification Friend or Foe)** রাডার এবং আধুনিক স্মার্ট-গাড়ির **UWB Challenge-Response** একই পদার্থবিজ্ঞানের সূত্র ব্যবহার করে: আলোর গতি ($c \approx 3 \times 10^8\text{ m/s}$) ধ্রুবক হওয়ায়, সিগন্যাল গিয়ে ফিরে আসতে কত ন্যানোসেকেন্ড লাগল তা মেপে (`Time-of-Flight`) প্রমাণ করা যায় চাবিটি সত্যিই গাড়ির পাশে আছে, নাকি দূর থেকে রিলে করা হচ্ছে!
* **"What If?" চ্যালেঞ্জ:** ধরো তুমি বাংলাদেশের একটি হাওর অঞ্চলে ১০টি সোলার-চালিত `ESP` বন্যা-সতর্কতা সেন্সর বসালে, যেগুলো `LoRa` বা `ESP-NOW`-এ ডেটা পাঠায়। কেউ যেন ভুয়া বন্যার অ্যালার্ট ছড়িয়ে এলাকায় আতঙ্ক তৈরি করতে না পারে, সেজন্য তুমি কীভাবে `Rolling Counter` + `HMAC` + `Flash Persistence` ডিজাইন করবে যাতে ব্যাটারিও কম খরচ হয়?

## ৮. Build-from-Scratch Challenge (হাতেকলমে প্রমাণ)

1. **Level 0–1 (৳০ ঘরোয়া এক্সপেরিমেন্ট ও Feynman Test):**
   - **৳০ ওয়ান-টাইম পাসওয়ার্ড বই খেলা:** কাগজে ১ থেকে ৫ নম্বর দিয়ে ৫টি আলাদা গোপন শব্দ লেখো এবং দুটি কপি বানাও—একটি তোমার ("রিমোট"), একটি বন্ধুর ("তালা")। আরেকজন বন্ধুকে পাশে বসাও ("আড়ি পাতা শ্রোতা")। তুমি ১ নম্বর শব্দ বললে তালা খুলবে এবং দুজনেই ১ নম্বর কেটে দেবে। এবার শ্রোতা সেই ১ নম্বর শব্দটি আবার বললে দেখো তালা আর খোলে কি না! এরপর ৫ বছরের শিশুকে ৩ বাক্যে বোঝাও `Rolling Code` কীভাবে চোরকে হারায়।
2. **Level 2–3 (Builder / Engineer):**
   - উপরের `SecureRollingReceiver` Python কোডটি রান করো। এরপর এতে `last_counter`-কে একটি লোকাল `JSON` ফাইলে সেভ ও লোড করার সুবিধা যোগ করো (যেন `ESP`-এর `NVS Flash`-এর মতো রিবুটের পরেও পুরোনো প্যাকেট ব্লক থাকে)।
   - বোনাস: তোমার বাড়ির নিজের `Wi-Fi` রাউটারের অ্যাডমিন প্যানেলে ঢুকে চেক করো এটি `WPA2` নাকি `WPA3-Personal` এবং `PMF (802.11w)` চালু আছে কি না।
3. **PhD+ (Research & Invention):**
   - `WPA3 SAE (Dragonfly)` হ্যান্ডশেক (RFC 7664) এবং `UWB Distance Bounding` প্রোটোকলের ওপর একটি ১-পৃষ্ঠার তুলনামূলক নোট লেখো: কীভাবে `Relay Attack` (দূর থেকে সিগন্যাল বাড়িয়ে পাঠানো) `Rolling Code`-কেও ফাঁকি দিতে পারে এবং আলোর গতির সীমা (`Time-of-Flight`) কীভাবে সেই আক্রমণকে পদার্থবিজ্ঞানের নিয়মেই অসম্ভব করে তোলে।

## ৯. নিজেকে যাচাই করার প্রশ্ন (Self-Check Questions)

1. একটি ওয়্যারলেস রিমোটের সিগন্যাল যদি শক্তিশালী `AES-256` দিয়ে এনক্রিপ্ট করা থাকে, কিন্তু তাতে কোনো `Counter` বা `Nonce` না থাকে, তবে সেটি কেন এখনো অনিরাপদ?
2. `WPA2-PSK`-এর তুলনায় `WPA3-Personal (SAE)` কেন অফলাইন ডিকশনারি অ্যাটাক থেকে সুরক্ষিত?
3. `ESP` রিসিভারে `Rolling Code`-এর `last_counter` শুধু `RAM`-এ রাখলে বিদ্যুৎ চলে গিয়ে আবার এলে কী নিরাপত্তা বিপর্যয় ঘটবে?

## ১০. Mastery Checklist ও নেভিগেশন

- [ ] `Feynman Test` পাস করেছি (৫ বছরের শিশুকে `Rolling Code` ও `WPA3` বোঝাতে পারি)।
- [ ] `Replay Attack`, `Sliding Window`, `SDR I/Q` ও `Failure Mode` (`RollJam`, `Power-Loss Reset`) বুঝেছি।
- [ ] `Game Theory` ও `RF` অডিটিংয়ের আইনি ও নৈতিক সীমারেখা বুঝেছি।
- [ ] **Build-from-Scratch Challenge** (৳০ এক্সপেরিমেন্ট + Python `Rolling Code` কোড) সম্পন্ন করেছি।

| পূর্ববর্তী অধ্যায় | মূল সূচিপত্র | পরবর্তী অধ্যায় |
| :--- | :--- | :--- |
| [Lesson 14: HSM, FIDO2 Passkeys ও Side-Channel Defense](../14-hardware-security-hsm-fido2-passkeys-and-side-channel-defense/lesson-14-hardware-security-hsm-fido2-passkeys-and-side-channel-defense.md) | [Part-00-Master-Index](https://github.com/MahediIslamNadim/Part-00-Master-Index) | `Lesson 16 (আসছে)` |
