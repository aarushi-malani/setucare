# SetuCare — a hospital where no patient ever has to read a sign

**Voice-first OPD companion for Indian government and multi-specialty hospitals.**
A patient scans the QR code on their paper OPD slip, picks a language by voice, and talks. There's no app download, no signup and no typing.

🔗 **Live demo:** `https://<your-username>.github.io/setucare/` (Chrome, allow the microphone)

---

## The problem
Indian public hospitals have digitised their backend, but patients still navigate them like it is 1995. Rural migrants, elderly chronic-care patients (55+) and non-English-speaking caregivers hit three walls on every visit:

1. **"Where do I go?"** Multi-wing buildings with English-only signboards.
2. **"When will I be seen?"** Patients wait blind in crowded OPD queues and are too intimidated to ask staff.
3. **"What did the doctor tell me?"** They leave a 5-minute consult with an illegible English prescription, which leads to dosage errors at home.

## The solution
| Beat | What SetuCare does |
|---|---|
| 🧭 **Landmark navigation** | Uses physical anchors ("walk past the canteen to the blue billing desk"). It never shows 2D maps or distances in metres. |
| ⏱️ **Live queue** | Reads the wait calmly ("2 patients ahead, ~15 min, sit comfortably"), so patients don't crowd the doctor's door. |
| 💊 **Pharmacist-verified medicine guide** | Unlocks only after a 1-click pharmacist check plus the patient's OTP. Explains dosage by **strip colour** and everyday measures ("4 steel glasses of water"), compares with the last visit, and makes a **20-second Family Mode** WhatsApp recap. |
| 🏠 **Home care** | Saved audio prescription, dose reminders, and a **Day-14 voice rebooking** prompt ("Haan, agle hafte subah ka book kar do" → Tuesday 10:00 AM, token pre-reserved). |

### Two-tier privacy
- **Tier 1, the paper slip (expires after 24h, no login):** unlocks only logistics, meaning directions and queue. A lost slip leaks no medical history.
- **Tier 2, the 4-digit OTP vault:** prescription, past-visit trends and home access. The patient can speak the OTP ("ek do teen chaar") or type it.

## Voice engine
- Browser **Web Speech API** for recognition and speech: `hi-IN`, `mr-IN`, `en-IN`. Speech plays at **0.9x** for elderly listeners, with soft chimes when listening starts and stops.
- **Tap-to-talk only**, never always-on. A **400ms speech-onset buffer** means the recogniser is already capturing before the user hears the cue, so lobby noise doesn't clip first syllables.
- **Code-switching:** replies stay in the chosen language even when the patient mixes in English ("lift", "OPD", "report"). Colloquial synonyms map to the same intent: *khoon jaanch / blood test / rakt tapasani*.
- **Noisy-lobby fallback:** plays a low tone and says "It is noisy here, please hold the phone closer…".
- **2-strike recovery:** the first miss gets one clarifying question. A second miss brings up big tappable chips (Directions / Queue / Medicine) plus **Call Helpdesk**.
- **Clinical guardrail:** "Can I stop the red pill?" gets "I cannot change your medicines. Please ask your doctor or the hospital pharmacist."
- **Languages:** voice and UI are fully implemented in Hindi, Marathi and English. The remaining 20 scheduled languages have tiles with a graceful fallback.

## Try it in 2 minutes (judges)
1. Open the live link → press **▶ Judge Demo: Incoming patient**. It plays Eknath Patil's whole journey: slip → Hindi → directions → queue → pharmacist check → spoken OTP → safety refusal → family recap → Day-14 rebooking.
2. Or drive it yourself. The **⚙️ gear** opens **Demo Controls**: switch patient, Simulate Pharmacist Verified, Advance Queue, Simulate Noisy Lobby, Trigger Day 14, the current Mock OTP, and a **text-input box** for machines without a mic.

| Patient | Token | Doctor | OTP |
|---|---|---|---|
| Eknath Patil, 64, kidney follow-up | #42 | Dr. Rajesh Joshi, Nephrology, B-204 | `1234` |
| Sunita Devi, 58, first cardiology visit | #19 | Dr. Meera Deshmukh, Cardiology, A-108 | `5678` |
| Rameshwar Verma, 70, diabetes follow-up | #08 | Dr. Arvind Kulkarni, Diabetology, GF East-12 | `4321` |

**Things to say:** *"Hum lift ke paas aa gaye, ab kahan jaayein?"* · *"Mera number kab aayega?"* · *"Dawai kaise leni hai?"* · *"1 2 3 4"* · *"Pichli report se kya badlaav hai?"* · *"Kya main laal goli band kar sakta hoon?"* · *"Family ko bhejo"* · *"माझा नंबर कधी येणार?"*

Deep link (what a real slip QR would encode): `?p=sunita&lang=hi`

## Run it locally (one command)
```bash
git clone https://github.com/<your-username>/setucare.git
cd setucare
docker compose up --build
```
Then open **http://localhost:3000** in Chrome and allow the microphone.

- No API keys, secrets or `.env` file are needed. `.env.example` is only a placeholder.
- The container is `nginx:alpine` serving the app on port **3000**. Every path loads the app, so deep links like `http://localhost:3000/?p=sunita&lang=hi` work.
- Voice needs a secure context. `localhost` counts as one. If you open it over plain `http://<ip>:3000` from another machine, the browser blocks the mic, and SetuCare switches to its built-in text input automatically.

No Docker? Any static server works: `python3 -m http.server 3000`, then open http://localhost:3000.

## Tech
About 1,500 lines of hand-written HTML, CSS and JavaScript in one `index.html`, built during the hackathon from scratch with no template or framework. There's no build step, no backend and no API keys. It runs on GitHub Pages or with Docker on port 3000. The mock hospital database is a JSON object at the top of the script. It uses vanilla JS, the Web Speech API, the Web Audio API for chimes, and inline SVG.

> Prototype with mock data. It is not a medical device and does not give medical advice.
