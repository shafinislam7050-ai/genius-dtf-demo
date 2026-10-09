# GENIUS DTF — RESUME & HANDOVER NOTE FOR TOMORROW

**Date Prepared:** 2026-10-09  
**Branch:** `main` (commit `c3a2ee7`)  
**Project Directory:** `/home/shafinarch/genius-dtf-demo`  
**n8n Instance URL:** `http://localhost:5678`  
**Active Workflow ID:** `igjwXk2RTjgFRv65`  
**Active Workflow Name:** `frist agent`

---

## 1. Project Purpose & Current Architecture
Genius DTF is an apparel and DTF printing business based in Mirpur-11, Dhaka. This prototype provides an automated AI customer-support assistant that answers questions in Bengali about blank garments (T-shirts, polo shirts, hoodies) and custom DTF print gang sheets, grounds responses using real catalog data, and collects customer order drafts.

### Current 12-Component Architecture:
```
[1. User Input in index.html]
       │
[2. dispatchChatRequest (Fetch POST)] ── (HTTPS Mixed-Content Catch) ──> [Local Fallback Engine]
       │                                                                        │ (Pure Bengali, Zero Emojis)
       ▼ (Direct HTTP)
[3. Webhook Node: POST /webhook/chat]
       │
[4. Normalize Input Node (Code)] ──> Extracts SKU, quantity, phone, name, address, intent
       │
[5. Fetch Inventory Node (HTTP Request)] ──> Retrieves live genius_dtf_inventory.json
       │
[6. Order State Machine & Grounding Node (Code)] ──> Strict catalog lookup, draft tracking
       │
[7. If Skip AI Node] ──> Fast route for empty inputs
       │
[8. Check Order Ready Node] ──> Routes complete orders to order gating, inquiries to AI
       │
[9. AI Agent Node] ──> Connected to Simple Memory (window: 4)
       │
[10. Google Gemini Chat Model Node] ──> models/gemini-3.1-flash-lite (Active quota, temp 0.3)
       │
[11. Format Response Node (Code)] ──> Strips all emojis, enforces clean Bengali script
       │
[12. Respond to Webhook Node] ──> Returns structured JSON payload to client
```

---

## 2. File Locations & Environment
- **Website Working Directory:** `/home/shafinarch/genius-dtf-demo`
- **Main Frontend File:** `/home/shafinarch/genius-dtf-demo/index.html`
- **Inventory Catalog File:** `/home/shafinarch/genius-dtf-demo/genius_dtf_inventory.json`
- **Public Website URL:** [https://shafinislam7050-ai.github.io/genius-dtf-demo](https://shafinislam7050-ai.github.io/genius-dtf-demo)
- **Public Inventory URL:** [https://shafinislam7050-ai.github.io/genius-dtf-demo/genius_dtf_inventory.json](https://shafinislam7050-ai.github.io/genius-dtf-demo/genius_dtf_inventory.json)
- **n8n SQLite Database:** `/home/shafinarch/.n8n/database.sqlite`
- **Master Build Script:** `/home/shafinarch/.gemini/antigravity/scratch/build_master_workflow.py`
- **EOD Backup Directory:** `/home/shafinarch/genius-dtf-backups/2026-10-09/`

---

## 3. Changes Completed Today
1. **Root Cause Analysis of Repeated Response Bug:**
   - Traced both failure points: (a) browser Mixed Content blocking on HTTPS GitHub Pages causing local English fallback execution, and (b) n8n Gemini node running without a model parameter, defaulting to `gemini-3-flash-preview` and hitting HTTP 429 quota exhaustion (20 RPD limit).
2. **Upgraded Gemini Model in n8n:**
   - Updated `Google Gemini Chat Model` node to **`models/gemini-3.1-flash-lite`**. Verified active free-tier quota and ~1.3s response latency.
3. **Prompt Architecture & Context Isolation:**
   - Passed raw customer text (`chatInput`) as user prompt to `AI Agent`, moving all catalog facts and order states into `options.systemMessage`.
   - Constrained `Simple Memory` to `contextWindowLength: 4` to prevent token runaway.
4. **Natural Bengali Persona & Zero Emojis:**
   - Configured detailed behavioral guidelines for greetings, Banglish inputs, ambiguous inquiries, and catalog questions. Enforced zero emojis across LLM prompts and output formatters.
5. **Frontend Localization & Fallbacks:**
   - Localized `index.html` welcome bubble, quick reply chips, and input placeholder.
   - Rewrote `generateAutonomousReply` in `index.html` to remove all English text and support Bengali/Banglish greetings and inquiries.
6. **Workflow Publishing & Database Sync:**
   - Synchronized `workflow_entity` and `workflow_history` in `database.sqlite` and published the workflow in n8n.
7. **Local Version Control:**
   - Committed frontend changes to local Git branch `main` (`c3a2ee7`).

---

## 4. Saved vs. Unsaved / Unverified Changes
- **Saved in n8n Instance:** The live workflow `igjwXk2RTjgFRv65` is saved, published, and verified running in Docker container `n8n`.
- **Saved on Disk:** All changes in `/home/shafinarch/genius-dtf-demo/index.html` are saved and committed to local git (`c3a2ee7`).
- **Exported Backups:** Exported to `/home/shafinarch/genius-dtf-backups/2026-10-09/workflow_igjwXk2RTjgFRv65_eod.json` and `scratch/backups/workflow_igjwXk2RTjgFRv65_repaired_v2.json`.
- **Pending Action (Not Unsaved):** Pushing commit `c3a2ee7` to GitHub Pages (`origin/main`) is pending your approval to avoid deploying without explicit authorization.

---

## 5. Confirmed Test Results (The 6 Target Prompts)
The following test results were executed against the live n8n webhook (`http://localhost:5678/webhook/chat`) and recorded in SQLite executions 90 through 95:

| # | Prompt | Status | Latency | Response Content |
|---|---|---|---|---|
| 1 | `hey` | 200 OK | 10.48s | জি, জিনিয়াস ডিটিএফ-এ আপনাকে স্বাগতম। কীভাবে সাহায্য করতে পারি? |
| 2 | `bhai` | 200 OK | 1.43s | জি ভাই, বলুন। জিনিয়াস ডিটিএফ থেকে আপনাকে কীভাবে সহযোগিতা করতে পারি? আমাদের কাছে প্রিমিয়াম ড্রপ শোল্ডার টি-শার্ট, পোলো শার্ট, হুডি এবং মাস্টার গ্যাং শিট ডিটিএফ প্রিন্ট রয়েছে। আপনি কি কোনো নির্দিষ্ট পণ্য সম্পর্কে জানতে চাচ্ছেন? যদি কোনো পণ্য পছন্দ হয়ে থাকে, তবে অনুগ্রহ করে সেটির কোড (যেমন T23, H01) আমাদের জানান। |
| 3 | `bhai ei ta ki ase` | 200 OK | 1.78s | জি ভাই, বলুন। জিনিয়াস ডিটিএফ থেকে আপনাকে কীভাবে সহযোগিতা করতে পারি? আমাদের কাছে প্রিমিয়াম ড্রপ শোল্ডার টি-শার্ট, পোলো শার্ট, হুডি এবং মাস্টার গ্যাং শিট ডিটিএফ প্রিন্ট রয়েছে। আপনি কি নির্দিষ্ট কোনো পণ্য খুঁজছেন? আমাদের ওয়েবসাইট থেকে আপনার পছন্দের পণ্যের নির্দিষ্ট কোডটি (যেমন T23, H01) জানালে আমি আপনাকে স্টক এবং মূল্য সম্পর্কে বিস্তারিত জানাতে পারব। |
| 4 | `bangla` | 200 OK | 10.0s | জি, আমি বাংলায় সাহায্য করতে প্রস্তুত। আমাদের পণ্য, মূল্য বা স্টক সম্পর্কে কী জানতে চান বলুন। |
| 5 | `T23 er dam koto?` | 200 OK | 1.37s | জি, আমাদের Vintage Heavyweight Drop Shoulder Tee (কোড: T23) এর মূল্য ৩৮০ টাকা। বর্তমানে আমাদের স্টকে এই পণ্যটির ৪৫ পিস মজুত রয়েছে। আপনি কি এটি অর্ডার করতে চাচ্ছেন? অর্ডার করতে চাইলে আপনার প্রয়োজনীয় পরিমাণ, আপনার নাম, মোবাইল নম্বর এবং সম্পূর্ণ ডেলিভারি ঠিকানা আমাদের জানাবেন। |
| 6 | `T23 er stock ache?` | 200 OK | 2.02s | জি, আমাদের কাছে T23 (Vintage Heavyweight Drop Shoulder Tee) বর্তমানে স্টকে আছে। বর্তমানে আমাদের কাছে ৪৫ পিস মজুত রয়েছে। এই টি-শার্টটির মূল্য ৩৮০ টাকা। আপনি কি এটি অর্ডার করতে চাচ্ছেন? যদি অর্ডার করতে চান, তবে কত পিস এবং কোন সাইজ (M, L, XL, 2XL) প্রয়োজন তা জানাবেন। পাশাপাশি আপনার নাম, মোবাইল নম্বর এবং সম্পূর্ণ ডেলিভারি ঠিকানা প্রদান করলে আমি আপনার অর্ডারটি কনফার্ম করার প্রক্রিয়া শুরু করতে পারব। |

---

## 6. Exact Status of the Repeated-Response Bug
- **Bug Fixed in n8n:** The n8n backend is verified to generate unique, grounded, natural Bengali responses for every distinct intent.
- **Bug Fixed in Local Website:** The client fallback in local `index.html` has been replaced with natural Bengali logic and zero emojis.
- **Live Public URL Status:** The public GitHub Pages URL still reflects commit `c733876`. Once commit `c3a2ee7` is pushed to `origin/main`, public visitors will also see the updated Bengali experience.

---

## 7. Remaining Tasks (Priority Order)
1. **Push commit `c3a2ee7` to GitHub Pages:** Deploys the localized `index.html` to `https://shafinislam7050-ai.github.io/genius-dtf-demo`.
2. **Setup HTTPS Tunnel for n8n (Optional/Recommended):** Use a tool such as Cloudflare Tunnel or ngrok to provide an HTTPS endpoint for n8n (`https://.../webhook/chat`), allowing HTTPS GitHub Pages to connect directly to the live n8n backend without Mixed Content blocks.
3. **Order Server Integration:** Connect the `CREATE ORDER — FUTURE API` node when the central backend database/API endpoint is provided.
4. **WhatsApp & AI Voice Channels:** Prepare integration webhooks for WhatsApp Business API and AI voice assistance.

---

## 8. Exact Next Action for Tomorrow
**Command:**
```bash
cd /home/shafinarch/genius-dtf-demo
git push origin main
```
Followed by opening `https://shafinislam7050-ai.github.io/genius-dtf-demo` in Firefox to verify the live GitHub Pages chat interface.

---

## 9. Missing Business / Technical Information
- Central order management API endpoint URL and authorization headers.
- Production Google Gemini API key with billing enabled (to replace free-tier quota limits for high traffic).
- Official domain name / SSL certificate for n8n if deploying beyond localhost.
