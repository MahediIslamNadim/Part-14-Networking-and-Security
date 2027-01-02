# Lesson 20: TCP Congestion Control (AIMD, CUBIC, BBR) ও Bufferbloat — কোটি কোটি মানুষ একসাথে ইন্টারনেট চালালেও ফাইবার-অপটিক লাইন জ্যাম হয়ে থেমে যায় না কেন?

> **এক লাইনের মূল কথা:** এই অধ্যায় শেষ করলে তুমি বুঝতে পারবে কীভাবে `TCP` প্রোটোকলের `Slow Start`, `AIMD`, `CUBIC`, Google-এর `BBR` এবং `Smart Queue Management (FQ-CoDel)` অ্যালগরিদম ব্যবহার করে বিশ্বব্যাপী কোটি কোটি ডিভাইস কোনো কেন্দ্রীয় ট্রাফিক পুলিশ ছাড়াই ইন্টারনেটের ব্যান্ডউইথ ভাগ করে নেয় ও `Bufferbloat` ল্যাটেন্সি ঠেকায়।

| মেটাডেটা | বিবরণ |
| :--- | :--- |
| **Repo Part** | `Part-14-Networking-and-Security` |
| **Difficulty Tier** | `Level 0: Kids -> Level 3: Engineer / PhD+` |
| **আনুমানিক সময়** | `৫০ মিনিট পড়া + ৯০ মিনিট Build Challenge` |
| **পূর্বশর্ত (Prerequisites)** | [Lesson 03: IP Address, DNS ও HTTPS](../02-ip-dns-and-packets/lesson-03-ip-address-dns-and-how-websites-open.md), [Lesson 18: Global DNS, CDN ও SYN Cookies](../18-dns-internals-cdn-anycast-and-ddos-mitigation/lesson-18-dns-internals-cdn-anycast-and-ddos-mitigation.md) |
| **সংশ্লিষ্ট অন্যান্য Part** | `Part-05-Game-Theory-and-World`, `Part-12-Programming-and-Algorithms`, `Part-13-Operating-Systems` |
| **Audio / Visual লিংক** | [Lesson 20 Audio Script](./lesson-20-audio-script.txt) |

## ১. The Hook (বাস্তব ধাঁধা বা কৌতূহলের প্রশ্ন)

* **দৃশ্যপট / প্রশ্ন:** ১৯৮৬ সালে ইন্টারনেটে হঠাৎ এক অদ্ভুত বিপর্যয় ঘটে—যাকে বলা হয় **Internet Congestion Collapse**। লাইনের গতি ৩২ kbps থেকে ধপ করে কমে মাত্র ৪০ bps-এ (প্রায় ১,০০০ গুণ কমে!) নেমে যায়। অথচ কোনো তার কাটেনি, কোনো সার্ভার নষ্ট হয়নি! আজকের দুনিয়ায় ৫০০ কোটির বেশি মানুষ একই সাথে ইউটিউব, গেম আর ফাইল ডাউনলোড করছে—তবু ইন্টারনেট ভেঙে পড়ে না কেন? আবার কখনো কখনো বাসার ওয়াই-ফাইতে কেউ একটা বড় ফাইল আপলোড দিলেই তোমার গেম বা ভিডিও কলের `Ping` হঠাৎ `30 ms` থেকে `3000 ms`-এ উঠে যায় কেন?
* **প্রচলিত ভুল ধারণা (Common Myth):** অনেকেই মনে করেন, *"রাউটারে যত বড় মেমরি বা বাফার (`Buffer`) থাকবে, ইন্টারনেট তত ফাস্ট হবে!"* বাস্তবে উল্টোটা ঘটে! রাউটারে বিশাল বোকা বাফার থাকলে (`Bufferbloat`), ডাউনলোডের প্যাকেটগুলো সেই বাফারে জমে পাহাড় বানিয়ে ফেলে, আর তোমার ভিডিও কল বা গেমের ছোট্ট প্যাকেটকে সেই লাইনের পেছনে ৩ সেকেন্ড অপেক্ষা করতে হয়!

## ২. ELI5 ও Read-Aloud Layer (৫ বছরের শিশু ও একদম নতুনদের জন্য)

* **সহজ গল্প / উপমা (Analogy):** মনে করো একটি অন্ধকার টানেলের ভেতর দিয়ে অনেকগুলো ট্রাক মাল নিয়ে যাচ্ছে, কিন্তু ভেতরে কোনো ট্রাফিক পুলিশ বা লাইট নেই। টানেল কতটা চওড়া তা কেউ জানে না। তাই বুদ্ধিমান ড্রাইভাররা একটি নিয়ম বানাল: প্রথমে ১টা ট্রাক পাঠাও (`Slow Start`), ঠিকমতো পৌঁছালে ২টা, তারপর ৪টা, তারপর ৮টা! যে মুহূর্তে কোনো ট্রাক জ্যামে আটকে হারিয়ে যাবে (`Packet Loss`), সাথে সাথে সবাই নিজেদের গতি **অর্ধেক** করে দেবে (`Multiplicative Decrease`), আর তারপর খুব সাবধানে প্রতি রাউন্ডে মাত্র ১টা করে ট্রাক বাড়াবে (`Additive Increase`)! এই ভদ্র নিয়মের কারণেই কোনো ট্রাফিক পুলিশ ছাড়াই টানেল কখনো জ্যাম হয়ে বন্ধ হয় না।
* **Mentor / Parent Read-Aloud Script:**
  > "তুমি কি কখনো খেয়াল করেছ, একটা সরু দরজা দিয়ে যদি দশজন মানুষ একসাথে ধাক্কাধাক্কি করে ঢুকতে চায়, তবে কেউই ঢুকতে পারে না—কিন্তু সবাই এক পা পিছিয়ে একজন একজন করে ঢুকলে কয়েক সেকেন্ডেই সবাই পার হয়ে যায়? ইন্টারনেটের ডেটা প্যাকেটগুলোও ঠিক এই ভদ্র নিয়ম মেনে চলে!"

## ৩. First Principles Breakdown (গোড়া থেকে যুক্তি ও মূল কাঠামো)

1. **মৌলিক নিয়ম ১ (Congestion Window — `cwnd` ও BDP):** একটি নেটওয়ার্ক পাইপের ভেতর এক মুহূর্তে সর্বোচ্চ যত বাইট ডেটা "আকাশে ভাসমান" (`In-Flight`) থাকতে পারে, তাকে বলে **Bandwidth-Delay Product (`BDP`)**। প্রেরক (`Sender`) যদি `BDP`-এর চেয়ে কম ডেটা পাঠায় তবে লাইন খালি পড়ে থাকে; আর বেশি পাঠালে রাউটারের বাফার ভরে গিয়ে ল্যাটেন্সি বাড়ে এবং শেষে প্যাকেট ড্রপ হয়।
2. **মৌলিক নিয়ম ২ (Loss-Based: AIMD ও CUBIC):**
   * **Slow Start:** শুরুতে `cwnd` প্রতি রাউন্ড-ট্রিপে (`RTT`) দ্বিগুণ ($1, 2, 4, 8, 16$) হয় যাতে দ্রুত লাইনের ক্ষমতা আন্দাজ করা যায়।
   * **AIMD (Additive Increase, Multiplicative Decrease):** `ssthresh` পার হলে প্রতি `RTT`-তে `cwnd` মাত্র $+1$ করে বাড়ে। প্যাকেট লস হলেই `cwnd` অর্ধেক ($\times 0.5$) হয়ে যায়—যা করাতের দাঁতের মতো (`Sawtooth`) গ্রাফ তৈরি করে। আধুনিক Linux-এর ডিফল্ট `CUBIC` এই নিয়মেরই একটি ঘন-সমীকরণ (`Cubic`) উন্নত রূপ।
3. **মৌলিক নিয়ম ৩ (Model-Based: Google BBR ও Bufferbloat সমাধান):** `AIMD/CUBIC` প্যাকেট হারানো (`Packet Loss`) না হওয়া পর্যন্ত গতি বাড়াতেই থাকে—ফলে বড় বাফারের রাউটারে `Bufferbloat` তৈরি করে। Google-এর **BBR (Bottleneck Bandwidth and Round-trip propagation time)** প্যাকেট হারানোর অপেক্ষা করে না; সে প্রতি মুহূর্তে লাইনের আসল `Bandwidth` এবং সর্বনিম্ন `RTT` মেপে ঠিক `BDP` সমান ডেটা পাঠায়—ফলে স্পিডও সর্বোচ্চ থাকে, আর `Ping`-ও সর্বনিম্ন থাকে!

```mermaid
flowchart LR
    A["TCP Sender (cwnd = 1 প্যাকট)"] --> B["Slow Start (প্রতি RTT-তে 2x বৃদ্ধি)"]
    B --> C["Congestion Avoidance (AIMD +1 / RTT)"]
    C --> D{"নেটওয়ার্কে জ্যাম বা Packet Loss?"}
    D -->|"না"| C
    D -->|"হ্যাঁ (Loss / ECN)"| E["Multiplicative Decrease (cwnd অর্ধেক)"]
    E --> C
```

## ৪. Deep Math, Science & Engineering Layer (গভীর তত্ত্ব — PhD+ মানদণ্ড)

* **মূল সমীকরণ / সূত্র:**
  ১. **Bandwidth-Delay Product (BDP):** পাইপ পূর্ণ রাখতে প্রয়োজনীয় ইন-ফ্লাইট ডেটা:
  $$\text{BDP (Bytes)} = \frac{\text{Bandwidth (bps)} \times \text{RTT (s)}}{8}$$
  ২. **AIMD আপডেট নিয়ম:**
  $$\text{cwnd}_{t+1} = \begin{cases} \text{cwnd}_t + 1 & \text{যদি ACK পাওয়া যায় (No Loss)} \\ \frac{1}{2}\text{cwnd}_t & \text{যদি Packet Loss ঘটে} \end{cases}$$
  ৩. **Bufferbloat অতিরিক্ত ল্যাটেন্সি:** যদি রাউটার বাফারের আকার $Q$ (বাইট) এবং লিংকের গতি $R$ (bps) হয়:
  $$\Delta \text{RTT}_{\text{queue}} = \frac{8 \cdot Q}{R}$$

* **কোড / সিমুলেশন (Python — TCP `BDP`, `AIMD Sawtooth` ও `Bufferbloat` সিমুলেটর):**
  নিচের Python কোডটি `100 Mbps, 40 ms` লিংকের `BDP` হিসাব করে, `12 RTT` জুড়ে `Slow Start + AIMD` স-টুথ সিমুলেট করে এবং প্রমাণ করে কেন `4 MB` বাফারের রাউটার `10 Mbps` লাইনে `3355.4 ms` বাড়তি ল্যাগ তৈরি করে!

```python
bw_mbps, base_rtt_ms, mss_bytes = 100.0, 40.0, 1460
bdp_bytes = (bw_mbps * 1e6 / 8.0) * (base_rtt_ms / 1000.0)
print(f"Link: {bw_mbps:.0f} Mbps, Base RTT: {base_rtt_ms:.0f} ms -> BDP = {bdp_bytes/1000:.1f} KB (~{bdp_bytes/mss_bytes:.0f} MSS packets)\n")

cwnd, ssthresh, link_cap = 1.0, 16.0, 20.0
print("=== TCP Slow Start + AIMD Sawtooth Simulation (Bottleneck = 20 pkts/RTT) ===")
print("RTT | Phase                | cwnd (pkts) | ssthresh | Event")
print("----+----------------------+-------------+----------+-------------------------")
for rtt in range(1, 13):
    phase = "Slow Start (2x)" if cwnd < ssthresh else "AIMD Linear (+1)"
    event = "OK"
    if cwnd > link_cap:
        event = "PACKET LOSS! Halve cwnd"
        ssthresh = max(2.0, cwnd / 2.0)
        cwnd = ssthresh
        phase = "Multiplicative Dec"
    print(f"{rtt:3d} | {phase:20s} | {cwnd:11.1f} | {ssthresh:8.1f} | {event}")
    if event == "OK":
        cwnd = cwnd * 2.0 if cwnd < ssthresh else cwnd + 1.0

link_rate_bps = 10.0 * 1e6
q_small_ms = (64 * 1024 * 8 / link_rate_bps) * 1000.0
q_bloat_ms = (4 * 1024 * 1024 * 8 / link_rate_bps) * 1000.0
print("\nBufferbloat Check (10 Mbps link, Base RTT 30 ms):")
print(f"  Smart Queue (64 KB buffer)  -> Extra Delay = {q_small_ms:.1f} ms | Total RTT = {30.0 + q_small_ms:.1f} ms")
print(f"  Bloated Router (4 MB buffer)-> Extra Delay = {q_bloat_ms:.1f} ms | Total RTT = {30.0 + q_bloat_ms:.1f} ms")
```

**যাচাইকৃত আউটপুট (Verified Output):**
```text
Link: 100 Mbps, Base RTT: 40 ms -> BDP = 500.0 KB (~342 MSS packets)

=== TCP Slow Start + AIMD Sawtooth Simulation (Bottleneck = 20 pkts/RTT) ===
RTT | Phase                | cwnd (pkts) | ssthresh | Event
----+----------------------+-------------+----------+-------------------------
  1 | Slow Start (2x)      |         1.0 |     16.0 | OK
  2 | Slow Start (2x)      |         2.0 |     16.0 | OK
  3 | Slow Start (2x)      |         4.0 |     16.0 | OK
  4 | Slow Start (2x)      |         8.0 |     16.0 | OK
  5 | AIMD Linear (+1)     |        16.0 |     16.0 | OK
  6 | AIMD Linear (+1)     |        17.0 |     16.0 | OK
  7 | AIMD Linear (+1)     |        18.0 |     16.0 | OK
  8 | AIMD Linear (+1)     |        19.0 |     16.0 | OK
  9 | AIMD Linear (+1)     |        20.0 |     16.0 | OK
 10 | Multiplicative Dec   |        10.5 |     10.5 | PACKET LOSS! Halve cwnd
 11 | AIMD Linear (+1)     |        10.5 |     10.5 | OK
 12 | AIMD Linear (+1)     |        11.5 |     10.5 | OK

Bufferbloat Check (10 Mbps link, Base RTT 30 ms):
  Smart Queue (64 KB buffer)  -> Extra Delay = 52.4 ms | Total RTT = 82.4 ms
  Bloated Router (4 MB buffer)-> Extra Delay = 3355.4 ms | Total RTT = 3385.4 ms
```

* **তুলনামূলক টেবিল (TCP Congestion Control Algorithms):**

| অ্যালগরিদম | জ্যাম বোঝার সংকেত | Bufferbloat ঝুঁকি | Wi-Fi / 4G প্যাকেট লসে পারফরম্যান্স | ব্যবহার |
| :--- | :--- | :--- | :--- | :--- |
| **TCP Reno (AIMD)** | Packet Loss | বেশি | দুর্বল (হঠাৎ গতি অর্ধেক হয়) | ঐতিহাসিক ভিত্তি ও সহজ ডিভাইস |
| **TCP CUBIC** | Packet Loss + Time Cube | বেশি | মাঝারি | Linux, Windows, macOS-এর ডিফল্ট |
| **Google BBR** | Bandwidth + Min RTT | খুব কম | অসাধারণ (র‍্যান্ডম লসে গতি কমে না) | YouTube, Google Cloud, Cloudflare |
| **DCTCP / ECN** | Router ECN Mark | সর্বনিম্ন | ডেটা সেন্টার ল্যানের জন্য সেরা | হাই-স্পিড ক্লাউড ডেটা সেন্টার |

* **Edge Cases ও Failure Modes:**
  1. **Wireless Random Loss বিভ্রান্তি:** Wi-Fi বা 4G-তে সিগন্যাল দুর্বল হলে জ্যাম না থাকলেও প্যাকেট হারায়। `AIMD/CUBIC` সেটিকে জ্যাম ভেবে অকারণে গতি অর্ধেক করে ফেলে!
  2. **Unfairness (BBR বনাম CUBIC):** একই লাইনে একটি `BBR` ফ্লো ও একটি `CUBIC` ফ্লো চললে কখনো কখনো `BBR` বেশি ব্যান্ডউইথ দখল করে নিতে পারে (`BBRv2/v3`-এ এটি সংশোধন করা হয়েছে)।

## ৫. Game Theory & World Lens (কৌশলগত বিশ্লেষণ ও বাস্তব দুনিয়া)

| Game Theory উপাদান | এই অধ্যায়ের সাথে বাস্তব সংযোগ |
| :--- | :--- |
| **Players & Incentives** | প্রতিটি ইউজার বা অ্যাপ চায় নিজে সর্বোচ্চ স্পিড নিতে; কিন্তু সবাই যদি `AIMD` না মেনে অন্ধভাবে প্যাকেট পাঠায়, তবে **Tragedy of the Commons** ঘটে পুরো ইন্টারনেট অচল হয়ে যায়। |
| **Dominant Strategy** | **Cooperative Backing-Off (AIMD):** জ্যামের সংকেত পেলেই সবাই ভদ্রভাবে গতি কমালে সম্মিলিতভাবে সবারই গড় থ্রুপুট সর্বোচ্চ হয়। |
| **Red-Ocean / Exploitation Trap** | কিছু "ডাউনলোড অ্যাক্সিলারেটর" একই ফাইলের জন্য ১৬টি আলাদা TCP কানেকশন খুলে অন্য ইউজারদের ন্যায্য ভাগ কেড়ে নেয়। |
| **Second-Order Effects** | রাউটারে `FQ-CoDel` বা `CAKE` (Smart Queue Management) চালু থাকলে পুরো পরিবারের কেউ 4K ভিডিও আপলোড করলেও অন্যের অনলাইন ক্লাস বা গেমে `Ping` বাড়ে না। |

## ৬. Ethical & Moral Anchor (ধার্মিকতা, নৈতিকতা ও চরিত্রের ভিত্তি)

* **সৃষ্টিতত্ত্ব ও বিনয়:** ইন্টারনেটের `AIMD` প্রমাণ করে—পৃথিবীর বৃহত্তম সিস্টেমগুলোও টিকে থাকে **আত্মসংযম ও পরার্থপরতার** ওপর! সবাই নিজের লোভের ওপর সামান্য লাগাম টানলেই কোটি মানুষের পথ সুগম হয়।
* **নৈতিক সীমারেখা (Red Lines):** ইচ্ছাকৃতভাবে `UDP Flood` বা বিকৃত TCP স্ট্যাক বানিয়ে শেয়ার্ড নেটওয়ার্কের ব্যান্ডউইথ দখল করা বা অন্যকে বঞ্চিত করা অনৈতিক।
* **আত্মমূল্যায়ন প্রশ্ন:** শেয়ার্ড সম্পদ (যেমন রাস্তা, বিদ্যুৎ বা পারিবারিক ওয়াই-ফাই) ব্যবহারের সময় আমি কি কেবল নিজের তাৎক্ষণিক সুবিধা দেখি, নাকি সবার ন্যায্য হকের কথা ভাবি?

## ৭. Ultra-Creativity & Cross-Domain Synthesis (জিনিয়াস সংযোগ)

* **Cross-Domain সংযোগ (`ESP` Wi-Fi + শহরের ট্রাফিক):**
  * **`ESP` IoT Packet Pacing:** একটি `ESP` মাইক্রোকন্ট্রোলারে `LwIP` (Lightweight TCP/IP) স্ট্যাক চলে যার বাফার খুব ছোট। তুমি যদি একসাথে বড় JSON ডেটা না পাঠিয়ে `TCP_NODELAY` ও ছোট চাঙ্ক-পেসিং ব্যবহার করো, তবে দুর্বল Wi-Fi-তেও তোমার `ESP` টেলিমেট্রি একদম ল্যাগ-ফ্রি চলবে!
  * **রাস্তার ফ্লাইওভার বনাম Bufferbloat:** একটি সরু ব্রিজের আগে ১০ লেনের প্রশস্ত টোল প্লাজা বানালে ব্রিজের ক্ষমতা বাড়ে না, বরং জ্যাম আরও দীর্ঘ হয়—এটাই সড়ক পরিবহনের `Bufferbloat`!
* **"What If?" চ্যালেঞ্জ:** ধরো মঙ্গল গ্রহে একটি রোভার আছে যার সাথে পৃথিবীর `RTT` ২০ মিনিট! সেখানে কি প্রচলিত `TCP Slow Start` কাজ করবে, নাকি তুমি সম্পূর্ণ নতুন কোনো `Delay-Tolerant` প্রোটোকল ডিজাইন করবে?

## ৮. Build-from-Scratch Challenge (হাতেকলমে প্রমাণ)

1. **Level 0–1 (৳০ ঘরোয়া এক্সপেরিমেন্ট ও Feynman Test):**
   * **৳০ লাইভ Bufferbloat টেস্ট:** বাসার ওয়াই-ফাইতে একটি ডিভাইস থেকে `ping 8.8.8.8` চালাও (`RTT` লিখে রাখো, ধরো `35 ms`)। এবার আরেকটি ফোন থেকে বড় একটি ভিডিও আপলোড বা স্পিড-টেস্ট শুরু করো এবং দেখো `ping` কত লাফিয়ে ওঠে—এটাই তোমার বাসার রাউটারের `Bufferbloat`!
   * **Feynman Test:** অন্ধকার টানেল আর ট্রাকের গল্প দিয়ে একজন নতুন শিক্ষার্থীকে `Slow Start` ও `AIMD` ২ মিনিটে বোঝাও।
2. **Level 2–3 (Builder / Engineer):**
   * Linux VPS বা পিসিতে `sysctl net.ipv4.tcp_congestion_control` চালিয়ে দেখো তোমার সিস্টেমে `cubic` না `bbr` চালু আছে, এবং উপরের Python সিমুলেটরে `link_cap = 35` বসিয়ে `Sawtooth` চক্রটি পর্যবেক্ষণ করো।
3. **PhD+ (Research & Invention):**
   * `QUIC` (HTTP/3)-এর ইউজার-স্পেস কনজেশন কন্ট্রোল কীভাবে `TCP Head-of-Line Blocking` দূর করে এবং মোবাইল নেটওয়ার্কে `BBRv3` কীভাবে `Loss` ও `ECN` দুটোই একসাথে ব্যবহার করে তা বিশ্লেষণ করো।

## ৯. নিজেকে যাচাই করো (Self-Check Questions)

**প্রশ্ন ১:** `100 Mbps` গতি এবং `40 ms` `RTT`-এর একটি লিংকে `BDP` কত কিলোবাইট (`KB`)?
<details>
<summary>উত্তর দেখতে ক্লিক করো</summary>

$\text{BDP} = \frac{100 \times 10^6 \times 0.04}{8} = 500,000\text{ Bytes} = 500\text{ KB}$ (প্রায় `342`টি `1460-byte` প্যাকেট)।
</details>

**প্রশ্ন ২:** `10 Mbps` লিংকে `4 MB` রাউটার বাফার ভরে গেলে কত মিলিসেকেন্ড বাড়তি ল্যাটেন্সি (`Bufferbloat`) তৈরি হয়?
<details>
<summary>উত্তর দেখতে ক্লিক করো</summary>

প্রায় `3355.4 ms` (৩.৩৫ সেকেন্ডের বেশি!), ফলে `30 ms`-এর স্বাভাবিক পিং বেড়ে `3385.4 ms`-এ উঠে যায়!
</details>

**প্রশ্ন ৩:** `CUBIC`-এর তুলনায় Google `BBR`-এর মূল সুবিধা কী?
<details>
<summary>উত্তর দেখতে ক্লিক করো</summary>

`BBR` প্যাকেট লসের অপেক্ষা না করে সরাসরি লাইনের `Bandwidth` ও সর্বনিম্ন `RTT` মাপে, ফলে বাফার ভরে `Bufferbloat` তৈরি করে না এবং Wi-Fi/4G-এর র‍্যান্ডম প্যাকেট লসেও গতি ধরে রাখে।
</details>

## ১০. Mastery Checklist ও নেভিগেশন

- [ ] `Feynman Test` পাস করেছি (টানেল ও ট্রাকের গল্প দিয়ে `AIMD` বোঝাতে পারি)।
- [ ] `BDP`, `Slow Start`, `AIMD`, `BBR` এবং `Bufferbloat`-এর গণিত বুঝেছি।
- [ ] Python সিমুলেশন চালিয়ে `Sawtooth` ও `3355.4 ms` বাফারব্লোট হিসাব যাচাই করেছি।
- [ ] `Game Theory`, নৈতিক সীমারেখা এবং ৳০ লাইভ `ping` পরীক্ষা সম্পন্ন করেছি।

| পূর্ববর্তী অধ্যায় | মূল সূচিপত্র | পরবর্তী অধ্যায় |
| :--- | :--- | :--- |
| [Lesson 19: Email Security (SPF, DKIM ও DMARC)](../19-email-authentication-spf-dkim-dmarc-and-phishing-defense/lesson-19-email-security-spf-dkim-dmarc-and-anti-spoofing-defense.md) | [Part-00-Master-Index](https://github.com/MahediIslamNadim/Part-00-Master-Index) | `আসছে (Lesson 21)` |
