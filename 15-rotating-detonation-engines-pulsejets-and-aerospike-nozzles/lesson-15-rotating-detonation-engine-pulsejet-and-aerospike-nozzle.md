# Lesson 15: Rotating Detonation Engine (RDE), Pulsejet ও Aerospike Nozzle — শকওয়েভ দিয়ে জ্বালানি পুড়িয়ে কীভাবে রকেট ও জেট ইঞ্জিনের দক্ষতা ২৫% বাড়ানো হয়?

> **এক লাইনের মূল কথা:** এই অধ্যায়টি শেষ করলে আপনি বুঝতে পারবেন কীভাবে সাধারণ জেট ও রকেট ইঞ্জিনের চেয়ে সম্পূর্ণ ভিন্ন পদ্ধতিতে—শব্দের চেয়ে ৫ গুণ দ্রুতগতির ঘূর্ণায়মান **Shockwave (Detonation)** দিয়ে জ্বালানি পুড়িয়ে **Rotating Detonation Engine (`RDE`)** ২৫% পর্যন্ত বেশি দক্ষতা দেয় এবং কীভাবে **Aerospike Nozzle** সমুদ্রপৃষ্ঠ থেকে মহাকাশ পর্যন্ত সব উচ্চতায় নিজে থেকেই চাপ সামঞ্জস্য করে।

| মেটাডেটা | বিবরণ |
| :--- | :--- |
| **Repo Part** | `Part-09-Engines-Electric-Jet-Rocket` |
| **Difficulty Tier** | `Level 0: Kids -> Level 3: Propulsion Engineer / PhD+` |
| **আনুমানিক সময়** | ৫০ মিনিট পড়া + ৭৫ মিনিট Build Challenge |
| **পূর্বশর্ত (Prerequisites)** | [Lesson 04: Jet Engine ও Turbofan](../02-jet-engines-and-turbines/lesson-04-jet-engines-turbofan-afterburner-and-sound-barrier.md), [Lesson 13: Cryogenic Rocket Cycles ও FFSC](../13-cryogenic-rocket-cycles-methalox-and-full-flow-staged-combustion/lesson-13-cryogenic-rocket-cycles-methalox-and-full-flow-staged-combustion.md) |
| **সংশ্লিষ্ট অন্যান্য Part** | `Part-03-Core-Science`, `Part-08-Engines-IC-and-Thermal`, `Part-17-CAD-and-Product-Design` |
| **Audio / Visual লিংক** | [Lesson 15 অডিও স্ক্রিপ্ট](lesson-15-audio-script.txt) |

## ১. The Hook (বাস্তব ধাঁধা বা কৌতূহলের প্রশ্ন)

* **দৃশ্যপট / প্রশ্ন:** গত ৮০ বছর ধরে আমাদের গাড়ি, জেট বিমান ও রকেটের প্রতিটি ইঞ্জিনে জ্বালানি পোড়ে ধীরগতির শিখায় (`Deflagration`)—যেখানে ইঞ্জিনিয়াররা বিস্ফোরণ (`Detonation / Knocking`) ঠেকাতে কোটি টাকা খরচ করেন! কিন্তু NASA এবং আধুনিক অ্যারোস্পেস বিজ্ঞানীরা এখন উল্টো কাজটি করছেন—তাঁরা একটি রিংয়ের ভেতরে প্রতি সেকেন্ডে ১০,০০০ বার ঘুরে বেড়ানো **সুপারসনিক বিস্ফোরণ তরঙ্গ (`Rotating Detonation Wave`)** তৈরি করে রকেট চালাচ্ছেন! আর রকেটের নিচের চিরাচরিত ঘণ্টা-আকৃতির (`Bell Nozzle`) বদলে উল্টো শঙ্কু-আকৃতির **Aerospike Nozzle** বানাচ্ছেন! ধ্বংসাত্মক বিস্ফোরণকে কীভাবে নিয়ন্ত্রিত ইঞ্জিনে পরিণত করা হলো?
* **প্রচলিত ভুল ধারণা (Common Myth):** অনেকেই ভাবেন, "রকেটের ভেতরে যে আগুন জ্বলে সেটাই তো বিস্ফোরণ (`Detonation`)!" আসলে নয়! সাধারণ রকেট বা জেট ইঞ্জিনে জ্বালানি শব্দের গতির চেয়ে অনেক ধীরে পোড়ে (**Deflagration**, স্থির চাপে বা `Constant Pressure`), ফলে চাপ বরং একটু কমে যায়। বিপরীতে **Detonation** শব্দের চেয়ে ৫ গুণ দ্রুতগতির শকওয়েভ দিয়ে জ্বালানিকে সংকুচিত করে পোড়ায় (**Pressure-Gain Combustion**)—ফলে কম্প্রেসার ছাড়াই চাপ বেড়ে যায়!

## ২. ELI5 ও Read-Aloud Layer (৫ বছরের শিশু ও একদম নতুনদের জন্য)

* **সহজ গল্প / উপমা (Analogy):** ধরুন একটি বৃত্তাকার রেসট্র্যাকের (`Ring`) চারপাশে সারিবদ্ধভাবে ডোমিনো (`Domino`) সাজানো আছে। আপনি প্রথম ডোমিনোটা ধাক্কা দিলেন—এটি ঢেউয়ের মতো গোল হয়ে ঘুরতে থাকল। এখন যদি একটি জাদুর হাত ঠিক ঢেউটা পার হয়ে যাওয়ার পরপরই পড়ে যাওয়া ডোমিনোগুলোকে আবার দাঁড় করিয়ে দেয়, তবে সেই ঢেউটা চিরকাল গোল হয়ে ঘুরতেই থাকবে! **Rotating Detonation Engine (`RDE`)** ঠিক তাই: একটি ফাঁপা রিংয়ের ভেতর অবিরাম জ্বালানি ঢুকতে থাকে, আর একটি প্রচণ্ড শকওয়েভ সেই রিংয়ের চারপাশে ঘুরতে ঘুরতে জ্বালানি পুড়িয়ে নিচের দিকে রকেট থ্রাস্ট ছুড়ে দেয়! আর **Aerospike Nozzle** হলো ঘণ্টা-নজলকে উল্টে ভেতর থেকে বাইরে বের করে দেওয়া—যাতে বাইরের বাতাসের চাপ নিজেই অদৃশ্য দেয়ালের মতো কাজ করে!
* **Mentor / Parent Read-Aloud Script:**
  > "তুমি কি কখনো গোল হয়ে ডোমিনো সাজিয়ে প্রথমটায় টোকা দিয়েছ? একটা ঢেউ কীভাবে গোল হয়ে ঘুরতে থাকে! বিজ্ঞানীরা ঠিক সেইরকম একটি আগুনের ঢেউকে রিংয়ের ভেতরে ঘুরিয়ে রকেটের নতুন সুপার-ইঞ্জিন বানিয়েছেন, যাতে কম জ্বালানিতে অনেক বেশি ধাক্কা পাওয়া যায়!"

## ৩. First Principles Breakdown (গোড়া থেকে যুক্তি ও মূল কাঠামো)

`RDE`, `Pulsejet` এবং `Aerospike Nozzle`-এর পেছনে ৩টি মৌলিক পদার্থবিজ্ঞান কাজ করে:

1. **মৌলিক নিয়ম ১ — Deflagration (ধীর দহন) বনাম Detonation (শকওয়েভ দহন):** সাধারণ `Brayton Cycle`-এ দহন হয় স্থির চাপে (`Isobaric`)। কিন্তু `Detonation` (`Fickett-Jacobs / Humphrey Cycle`)-এ শকওয়েভ (`Mach 5+`) মুহূর্তেই জ্বালানিকে সংকুচিত করে (`Constant Volume`-এর কাছাকাছি), ফলে থার্মোডাইনামিক এন্ট্রপি লস কমে যায় এবং **১৫–২৫% বেশি দক্ষতা** পাওয়া যায়—তাও আবার কোনো ঘূর্ণায়মান কম্প্রেসার ব্লেড ছাড়াই!
2. **মৌলিক নিয়ম ২ — Pulsejet বনাম RDE:** দ্বিতীয় বিশ্বযুদ্ধের `Pulsejet`-এ বারবার বিস্ফোরণ ঘটানো হতো কিন্তু প্রতিবার নতুন করে স্পার্ক দিয়ে জ্বালাতে হতো (তাই কম্পন ও শব্দ ছিল ভয়ংকর)। `RDE`-তে শুধু একবার ইগনিশন দিলেই শকওয়েভটি অ্যানুলার (`Annular Ring`) চেম্বারে `2,000 m/s` বেগে অবিরাম ঘুরতে থাকে—তাই থ্রাস্ট হয় মসৃণ ও নিরবচ্ছিন্ন।
3. **মৌলিক নিয়ম ৩ — Bell Nozzle-এর সীমাবদ্ধতা ও Aerospike-এর Altitude Compensation:** প্রচলিত `Bell Nozzle` কেবল একটি নির্দিষ্ট উচ্চতার বায়ুচাপের জন্য নিখুঁত (`Sea-Level` অথবা `Vacuum`)। নিচে ভালো কাজ করলে মহাকাশে দক্ষতা কমে যায় (`Under-expanded`)। কিন্তু **Aerospike Nozzle**-এ গ্যাস একটি কেন্দ্রীয় শঙ্কুর বাইরের দেয়াল বেয়ে নামে, আর বাইরের দিকে থাকে মুক্ত বাতাস—ফলে রকেট যত ওপরে ওঠে ও বাতাসের চাপ কমে, গ্যাসের প্রবাহ নিজে থেকেই ছড়িয়ে গিয়ে **সব উচ্চতায় সর্বোচ্চ দক্ষতা** ধরে রাখে!

```mermaid
flowchart LR
    A["জ্বালানি ও অক্সিডাইজার ইনজেকশন (Annular Ring)"] --> B["সুপারসনিক Rotating Detonation Wave (Mach 5+)"]
    B --> C["Pressure-Gain Combustion (কম্প্রেসার ছাড়াই চাপ বৃদ্ধি)"]
    C --> D["Aerospike Nozzle (স্বয়ংক্রিয় Altitude Compensation)"]
    D --> E["উচ্চ-দক্ষতা থ্রাস্ট (২৫% পর্যন্ত জ্বালানি সাশ্রয়)"]
    B -->|"রিংয়ে অবিরাম ঘূর্ণন"| A
```

## ৪. Deep Math, Science & Engineering Layer (গভীর তত্ত্ব — PhD+ মানদণ্ড)

* **থার্মোডাইনামিক দক্ষতা (Brayton বনাম Humphrey / Detonation Cycle):**
  একই কম্প্রেশন অনুপাতে (`Pressure Ratio` $r_p$) সাধারণ `Brayton Cycle` (স্থির চাপ) বনাম `Detonation`-এর কাছাকাছি `Humphrey Cycle` (স্থির আয়তন)-এর তুলনায় `Detonation` চক্রে তাপ যোগ করার সময় চাপ ও ঘনত্ব বহুগুণ বেড়ে যায়, ফলে **Chapman-Jouguet (`CJ`) Velocity** অর্জন করে:

  $$D_{\text{CJ}} \approx \sqrt{2(\gamma^2 - 1) q}$$

  যেখানে $\gamma$ হলো গ্যাসের `Specific Heat Ratio` এবং $q$ হলো প্রতি কেজি জ্বালানির রাসায়নিক তাপশক্তি। হাইড্রোজেন-অক্সিজেন মিশ্রণে $D_{\text{CJ}} \approx 2,800\text{ m/s}$! আর `RDE` রিংয়ের ব্যাস $d$ হলে শকওয়েভের ঘূর্ণন ফ্রিকোয়েন্সি:

  $$f_{\text{wave}} = \frac{D_{\text{CJ}}}{\pi d}$$

  মাত্র `10 cm` ব্যাসের একটি `RDE`-তে এই শকওয়েভ প্রতি সেকেন্ডে প্রায় **৯,০০০ বার (`9 kHz`)** ঘুরে আসে!

* **তুলনামূলক বিশ্লেষণ টেবিল (প্রপালশন ইঞ্জিন ও নজল তুলনা):**

| ইঞ্জিন / নজল ধরন | দহন প্রক্রিয়া | চলমান পার্টস | মূল সুবিধা ও প্রধান চ্যালেঞ্জ |
| :--- | :--- | :--- | :--- |
| **Conventional Turbojet / Rocket** | Deflagration (স্থির চাপ) | অনেক (টার্বোপাম্প/কম্প্রেসার) | পরিপক্ব প্রযুক্তি, তবে ভারী ও জটিল |
| **Pulsejet** | বারবার বিস্ফোরণ (`50-200 Hz`) | নেই (`Valveless`) | খুব সস্তা, তবে প্রচণ্ড শব্দ ও কম দক্ষতা |
| **Rotating Detonation Engine (`RDE`)** | অবিরাম শকওয়েভ (`5-20 kHz`) | প্রায় নেই | ছোট আকার, ১৫–২৫% বেশি দক্ষতা; প্রচণ্ড তাপ (`Heat Flux`) |
| **Aerospike Nozzle** | Altitude-Compensating | নেই | সমুদ্রপৃষ্ঠ থেকে মহাকাশ সবখানে দক্ষ; শঙ্কুর অগ্রভাগ ঠান্ডা রাখা কঠিন |

* **কোড / সিমুলেশন (Python-এ RDE Wave Frequency ও Specific Impulse সুবিধা হিসাব):**

```python
import math

def analyze_rde(ring_diameter_m=0.15, cj_velocity_ms=2500.0, baseline_isp=330.0, gain_percent=12.0):
    """
    একটি Rotating Detonation Engine (RDE)-এর শকওয়েভ ফ্রিকোয়েন্সি এবং
    Rocket Equation অনুযায়ী Payload Mass Fraction উন্নতির হিসাব।
    """
    circumference = math.pi * ring_diameter_m
    wave_freq_hz = cj_velocity_ms / circumference
    rde_isp = baseline_isp * (1 + gain_percent / 100.0)
    
    # Delta-V = 9400 m/s (Low Earth Orbit) এর জন্য Mass Ratio (m0 / mf)
    g0 = 9.81
    delta_v = 9400.0
    mr_conv = math.exp(delta_v / (baseline_isp * g0))
    mr_rde = math.exp(delta_v / (rde_isp * g0))
    
    print(f"RDE Ring Diameter: {ring_diameter_m*100:.1f} cm")
    print(f"Detonation Wave Frequency: {wave_freq_hz:,.0f} Hz")
    print(f"Conventional Isp: {baseline_isp} s -> LEO Mass Ratio: {mr_conv:.2f}")
    print(f"RDE Improved Isp: {rde_isp:.1f} s -> LEO Mass Ratio: {mr_rde:.2f}")
    print(f"Mass Ratio Reduction: {((mr_conv - mr_rde) / mr_conv) * 100:.1f}% কম জ্বালানি ও রকেট ওজন!")

analyze_rde()
```

* **Edge Cases ও Failure Modes (কখন এটি ভেঙে পড়ে?):**
  1. **Extreme Thermal Load (তাপীয় গলন):** `RDE`-এর ভেতরে শকওয়েভ প্রতি সেকেন্ডে হাজার বার দেয়ালে আঘাত করে, ফলে তাপ স্থানান্তর (`Heat Flux`) সাধারণ রকেটের চেয়ে দ্বিগুণ হতে পারে। সমাধান: **3D-Printed Copper Alloy (`GRCop-42`)** দিয়ে ভেতরে মাইক্রো-কুলিং চ্যানেল (`Regenerative Cooling`) তৈরি করা—যা NASA ২০২৩–২৪ সালে সফলভাবে টেস্ট করেছে!
  2. **Backflow into Injectors:** শকওয়েভের উচ্চ চাপে আগুন যেন পেছনে জ্বালানি ট্যাংকে ঢুকে না পড়ে, সেজন্য হাই-প্রেশার ইনজেক্টর ও `Check-Valve` জ্যামিতি নিখুঁত হতে হয়।
  3. **Aerospike Tip Heating:** `Aerospike`-এর সূচালো ডগা খুব দ্রুত গলে যায়, তাই ডগাটি কেটে ভোঁতা করে (`Truncated Aerospike`) সেখান দিয়ে গ্যাস ছেড়ে ঠান্ডা রাখা হয়।

## ৫. Game Theory & World Lens (কৌশলগত বিশ্লেষণ ও বাস্তব দুনিয়া)

| Game Theory উপাদান | এই অধ্যায়ের সাথে বাস্তব সংযোগ |
| :--- | :--- |
| **Players & Incentives** | স্পেস এজেন্সি (NASA, JAXA) ও বেসরকারি রকেট কোম্পানিগুলো প্রতি কেজি পেলোড মহাকাশে পাঠানোর খরচ কমাতে চায়—কারণ `Rocket Equation` অনুযায়ী মাত্র ১০% `Isp` বাড়লে পেলোড ক্ষমতা প্রায় দ্বিগুণ হয়ে যায়! |
| **Dominant Strategy** | `3D Metal Printing (Additive Manufacturing)` + `RDE` + `Aerospike`—এই তিনটি প্রযুক্তির সংমিশ্রণই ভবিষ্যতের `SSTO` (Single-Stage-to-Orbit) এবং মঙ্গলযাত্রার গেম-চেঞ্জার। |
| **Red-Ocean / Exploitation Trap** | পুরোনো বেল-নজল ও টার্বোপাম্প প্রযুক্তি আজ তার পদার্থবিজ্ঞানের চূড়ান্ত সীমায় পৌঁছে গেছে; সেখানে কোটি টাকা ঢেলেও ১–২%-এর বেশি দক্ষতা বাড়ানো কঠিন। |
| **Second-Order Effects** | `RDE` প্রযুক্তি কেবল রকেটে নয়—ভবিষ্যতের গ্যাস টারবাইন পাওয়ার প্ল্যান্টেও বসানো হলে পৃথিবীর প্রাকৃতিক গ্যাস বা হাইড্রোজেন থেকে ১০–১৫% বেশি বিদ্যুৎ পাওয়া যাবে। |

## ৬. Ethical & Moral Anchor (ধার্মিকতা, নৈতিকতা ও চরিত্রের ভিত্তি)

* **সৃষ্টিতত্ত্ব ও বিনয়:** যে শকওয়েভ ও বিস্ফোরণ একসময় কেবল ধ্বংসের কারণ বলে মনে করা হতো, মানুষ গভীর বিজ্ঞান দিয়ে তাকেই শৃঙ্খলিত করে মহাকাশ জয়ের ও বিদ্যুৎ উৎপাদনের হাতিয়ার বানিয়েছে। আমাদের জীবনের তীব্র আবেগ বা চ্যালেঞ্জগুলোকেও ঠিক এভাবেই শৃঙ্খলাবদ্ধ করলে তা ধ্বংসের বদলে সৃষ্টির শক্তিতে রূপ নেয়।
* **নৈতিক সীমারেখা (Red Lines):** প্রপালশন ও `Detonation` প্রযুক্তি মহাকাশ গবেষণা, স্যাটেলাইট যোগাযোগ ও দুর্যোগ পর্যবেক্ষণে যেমন আশীর্বাদ, তেমনি এর সামরিক ও ধ্বংসাত্মক অপব্যবহার মানবতার জন্য অভিশাপ। বাড়িতে কখনোই বিস্ফোরক গ্যাস বা অরক্ষিত `Pulsejet/RDE` বানানোর চেষ্টা করা যাবে না—তা প্রাণঘাতী হতে পারে।
* **আত্মমূল্যায়ন প্রশ্ন:** আমি কি গভীর প্রকৌশল জ্ঞান অর্জন করছি মানুষের জীবন সহজ করতে ও সৃষ্টিজগৎকে জানতে, নাকি অহংকার বা ক্ষতির উদ্দেশ্যে?

## ৭. Ultra-Creativity & Cross-Domain Synthesis (জিনিয়াস সংযোগ)

* **Cross-Domain সংযোগ:**
  - **3D Printing (`Part-17 CAD`) ছাড়া `RDE` অসম্ভব ছিল!** `RDE`-এর ভেতরের জটিল মাইক্রো-কুলিং চ্যানেল সাধারণ লেদ মেশিনে বানানো যায় না—`Laser Powder Bed Fusion (3D Metal Printing)` আসাতেই ৬০ বছরের পুরোনো `RDE` তত্ত্ব আজ বাস্তবে সফল হয়েছে।
  - **High-Speed Instrumentation (`Part-06` & `Part-07`):** প্রতি সেকেন্ডে ১০,০০০ বার ঘোরা শকওয়েভ মাপতে সাধারণ সেন্সর কাজ করে না—এর জন্য লাগে `Piezoelectric Pressure Transducer` এবং `FPGA`-ভিত্তিক আল্ট্রা-ফাস্ট ডেটা লগার!
* **"What If?" চ্যালেঞ্জ:** যদি একটি ছোট `RDE` কম্বাস্টারকে একটি প্রচলিত গ্যাস টারবাইনের (`Part-08`) কম্বাশন চেম্বারের জায়গায় বসিয়ে দেওয়া যায় (`Hybrid RDE-Turbine`), তবে পাওয়ার প্ল্যান্টের দক্ষতা কীভাবে বদলে যাবে এবং টারবাইন ব্লেডকে শকওয়েভের ধাক্কা থেকে বাঁচাতে আপনি কী ডিজাইন করবেন?

## ৮. Build-from-Scratch Challenge (হাতেকলমে প্রমাণ)

1. **Level 0–1 (৳০ হোম এক্সপেরিমেন্ট — "পানির ধারার Aerospike ও Coanda Effect পরীক্ষা"):**
   - **খরচ:** ৳০ (রান্নাঘরের পানির কল এবং একটি ধাতব চামচ)।
   - **পদ্ধতি:** কলটি হালকা করে ছাড়ুন এবং চামচের বাঁকা পিঠটি (বাইরের দিক) আলতো করে পানির ধারার পাশে ধরুন। দেখুন পানি কীভাবে ছিটকে না গিয়ে চামচের বাঁকা দেয়াল ঘেঁষে বয়ে যাচ্ছে (`Coanda Effect`)! ঠিক এভাবেই **Aerospike Nozzle**-এ রকেটের গ্যাস বাইরের দেয়াল ঘেঁষে নামে আর বাইরের বাতাসের চাপের সাথে নিজেকে মানিয়ে নেয়।
2. **Level 2–3 (Builder / Engineer):**
   - `FreeCAD` বা `Blender`-এ একটি **Truncated Annular Aerospike Nozzle** (রিং আকারের `RDE` এক্সিটসহ) 3D মডেল করুন এবং উপরের Python কোড দিয়ে ৩টি ভিন্ন ব্যাসের (`10 cm`, `20 cm`, `30 cm`) `RDE`-এর ফ্রিকোয়েন্সি ও `Mass Ratio` তুলনা করুন।
3. **PhD+ (Research & Invention):**
   - **NASA Marshall Space Flight Center (2023/2024)**-এর `RDRE` (Rotating Detonation Rocket Engine) হট-ফায়ার টেস্ট রিপোর্ট বিশ্লেষণ করুন এবং ব্যাখ্যা করুন কীভাবে `GRCop-42` কপার অ্যালয় ও `Injection Stiffness` শকওয়েভের স্থিতিশীলতা বজায় রাখে।

## ৯. নিজেকে যাচাই করার প্রশ্ন (Self-Check Questions)

1. সাধারণ রকেটের `Deflagration` এবং `RDE`-এর `Detonation`-এর মধ্যে মূল পার্থক্য কী?
2. `RDE`-কে কেন "Pressure-Gain Combustion" বলা হয়?
3. প্রচলিত `Bell Nozzle`-এর চেয়ে `Aerospike Nozzle` কীভাবে সমুদ্রপৃষ্ঠ ও মহাকাশ—উভয় উচ্চতাতেই বেশি দক্ষতা দেয়?
4. `RDE`-এর দুটি প্রধান ইঞ্জিনিয়ারিং চ্যালেঞ্জ কী এবং `3D Metal Printing` কীভাবে তার সমাধান করেছে?

## ১০. Mastery Checklist ও নেভিগেশন

- [ ] `Feynman Test` পাস করেছি (গোল ডোমিনোর ঢেউয়ের গল্প দিয়ে ৫ বছরের শিশুকে `RDE` বোঝাতে পারি)।
- [ ] `Deflagration vs Detonation`, `Chapman-Jouguet Velocity` ও `Aerospike Altitude Compensation` বুঝেছি।
- [ ] `Game Theory` ও প্রপালশন নিরাপত্তার নৈতিক সীমারেখা বিশ্লেষণ করেছি।
- [ ] **৳০ পানির কল ও চামচের Aerospike পরীক্ষা** সম্পন্ন করেছি।

| পূর্ববর্তী অধ্যায় | মূল সূচিপত্র | পরবর্তী অধ্যায় |
| :--- | :--- | :--- |
| [Lesson 14: eVTOL, DEP ও Ducted Fans](../14-evtol-tilt-rotor-propulsion-and-distributed-electric-propulsion/lesson-14-evtol-distributed-electric-propulsion-and-ducted-fans.md) | [Part-00-Master-Index](https://github.com/MahediIslamNadim/Part-00-Master-Index) | `Lesson 16 (আসছে)` |
