# EDWARD Intelligence — Master Architecture & Execution Blueprint 2027

> Day 1: 29 December 2026 · Founder: Sagar Nagne, Pune
> Source: `EDWARD-2027-VISION-ROADMAP.md` (Sagar का roadmap; targets प्रस्तावित हैं, उपलब्धियाँ नहीं)
> Status: **Blueprint + local scaffold.** कोई live platform, registration, user-base या pilot result claim नहीं है।

## 1. Vision और Positioning

**मुख्य विचार:** 2027 में आगे वही होंगे जो AI से वास्तविक समस्याएँ हल करेंगे।

- **Edward सरकारी सेवा नहीं, असली जन-सेवा है।** सरकार का हिस्सा नहीं, नागरिक के साथ खड़ा है। कोई government association claim नहीं।
- **Citizen-first, Constitution framework:** Articles **14** (समता), **19** (स्वतंत्रता), **21** (जीवन और गरिमा) नींव हैं। किसी दल के पक्ष में नहीं — न Congress, न BJP।
- **From Artificial Intelligence to Human Empowerment. RESEARCH. VERIFY. INFORM. THE FUTURE BELONGS TO EVERYONE.**
- Edward सबसे बड़ा AI नहीं बनेगा; वह **विश्वसनीय व्यवस्था** बनेगा: अधिकार समझाए, सही कानूनी जानकारी दे, धोखाधड़ी से बचाए, दस्तावेज़ में मदद करे, हर प्रक्रिया का record रखे, निर्णय की शक्ति नागरिक को दे।
- AI 2027 scenario एक संभावित भविष्य का model है, निश्चित भविष्यवाणी नहीं। Blueprint उस पर निर्भर नहीं है; वह आज की नागरिक समस्याओं पर बना है।

### Edward क्या नहीं है
- Government service / सरकारी app नहीं।
- वकील का विकल्प नहीं — general information और process guidance, individual legal advice नहीं।
- पैसे वापस, FIR या किसी outcome का वादा नहीं।
- दस अधूरे products नहीं — **एक मजबूत platform।**

## 2. One-Platform Architecture

```
                 नागरिक (Marathi-first · Hindi · low-data · basic Android/PWA)
                                   │
                        ┌──────────▼──────────┐
                        │   EDWARD INTELLIGENCE │
                        │ Central AI +          │
                        │ Verification +        │
                        │ Trust Layer           │
                        └──────────┬──────────┘
        ┌──────────────┬───────────┼────────────┬──────────────┐
        ▼              ▼           ▼            ▼              │
 Desh Vidhi      Digital      StudyBuddy   Digital           │
 Sahayak         Shield                    Constitution      │
 (RTI/FIR/       (fraud +     (Class 10–11 (rights,          │
  rights)         deepfake)    AI literacy) civic info)       │
        └──────────────┴───────────┴────────────┘              │
                        ┌──────────▼──────────┐                │
                        │ CITIZEN WORKFLOW     │◄───────────────┘
                        │ ENGINE               │
                        │ Guidance · Documents │
                        │ Consent · Tracking   │
                        │ Audit                │
                        └──────────┬──────────┘
                        ┌──────────▼──────────┐
                        │ FOUNDATION           │
                        │ Privacy · Security   │
                        │ Evidence · Human     │
                        │ Oversight            │
                        └─────────────────────┘
```

### Modules
| Module | काम | पहला proof |
|---|---|---|
| Desh Vidhi Sahayak | RTI, FIR process, citizen rights, complaint routes | RTI Golden Path end-to-end |
| Digital Shield | Cyber fraud, fake link/app, deepfake awareness | Pilot 001 journey (1930→bank→cybercrime.gov.in; Chakshu) |
| StudyBuddy | Class 10–11, maths/language/career, AI literacy | सीमित MVP (Q3) |
| Digital Constitution | Articles 14/19/21, rights आसान भाषा में | Philosophy series content |
| Citizen Workflow Engine | Guidance, document preparation, consent, status tracking, audit | RTI workflow पर पहला उपयोग |
| Edward Intelligence | Central AI + Verification + Trust Layer | Source-backed answer format |

## 3. Tech Stack — ईमानदार tradeoffs

### Phase A: Prototype (Q1 शुरुआत)
- **Python + Flask या FastAPI + SQLite**, server-rendered pages / PWA.
- फायदा: Sagar खुद सीख-समझ सकता है, तेज़ iteration, कम cost।
- सीमा: SQLite एक साथ कई users/writes के लिए कमज़ोर; production security, backups, scaling हाथ से करना पड़ेगा। **Prototype को production मत कहो।**

### Phase B: Production design (Q1 अंत तक design, Q2 से लागू)
- **PostgreSQL** (consent, audit, workflows के लिए relational integrity), object storage documents के लिए (encrypted, access-controlled), background jobs reminders/tracking के लिए।
- API-first: एक ही backend, PWA + बाद में Android wrapper।
- Hosting: एक छोटा VPS/managed service से शुरू; cost और data-residency पहले लिखो, बाद में चुनो।

### Citizen experience नियम
- **Offline-first / low-data:** मुख्य guidance pages cache हों, images हल्की, video optional।
- **Marathi-first, Hindi-second**, English terms जहाँ नागरिक पहले से सुनता है (RTI, OTP)।
- Basic Android पर चले; अनपढ़ नागरिक के लिए audio + बड़े visuals, पढ़ने पर निर्भर नहीं।
- हर actionable fact (helpline/portal) पर **source + checked date**; publish/use वाले दिन re-verify।

## 4. Database Schema Sketch

```sql
users(id, display_name, language_pref, role, created_at)
  -- role: citizen | reviewer | admin | auditor (RBAC)
consents(id, user_id, purpose, granted_at, revoked_at, version)
cases(id, user_id, module, status, created_at, updated_at)
  -- module: rti | shield | study | constitution
workflow_steps(id, case_id, step_key, status, due_at, completed_at, note)
documents(id, case_id, kind, storage_ref, sha256, created_at, consent_id)
sources(id, title, url, publisher, published_on, checked_on, status)
  -- status: verified | stale | disputed
answers(id, case_id, question, answer_text, source_ids, law_ref,
        verification_status, reviewed_by, created_at)
audit_logs(id, actor_id, action, entity, entity_id, at, meta_json)
pilot_participants(code, consent_at, language, outcome_json)
  -- सिर्फ़ code (P01…), नाम/phone/bank data नहीं
```

नियम: हर table में `created_at`; delete का मतलब soft-delete + audit entry; documents का hash ताकि बाद में बदला गया दस्तावेज़ पकड़ा जा सके।

## 5. API List (v0.1 draft)

```
POST /api/consent            consent देना/वापस लेना
GET  /api/modules            module सूची + भाषा
POST /api/cases              नया workflow case (module के साथ)
GET  /api/cases/{id}         status + अगले steps
POST /api/cases/{id}/steps   step complete/note
POST /api/documents          document upload (consent ज़रूरी)
POST /api/ask                सवाल → source-backed जवाब (या "प्रमाण नहीं")
GET  /api/sources/{id}       source detail + checked date
GET  /api/audit/{case_id}    case का audit trail (अधिकृत role ही)
POST /api/pilot/outcomes     participant code से outcome (कोई personal data नहीं)
```

हर response में: `language`, `sources[]`, `checked_on`, `verification_status`। बिना source के कानूनी जवाब API से बाहर नहीं जाएगा।

## 6. AI Agent Design — Human-in-the-Loop

- Agent **सुझाव** देता है; Verification Engine source जाँचता है; महत्वपूर्ण निर्णय **मनुष्य की मंज़ूरी** से।
- **Restricted permissions:** agent खुद complaint file नहीं करेगा, पैसे/OTP/PIN कभी नहीं माँगेगा, नागरिक की अनुमति के बिना document नहीं भेजेगा।
- हर agent action audit log में: क्या किया, किस consent पर, किसने approve किया।
- Hallucination guard: source नहीं → जवाब नहीं, सिर्फ़ "इसका प्रमाण अभी नहीं है, यहाँ verify करो"।
- Deepfake/fraud: पहचान का दावा नहीं; नागरिक को verify steps (family code word, known number पर call back, official route)।

## 7. Trust Layer v0.1

1. **RBAC:** citizen अपने case ही देखे; reviewer answers approve करे; admin system; auditor सिर्फ़ logs पढ़े।
2. **Consent:** हर purpose के लिए अलग, भाषा में समझाकर, कभी भी वापस लेने योग्य। नाबालिगों के data पर guardian consent + DPDP नियमों का पालन; pilot में minors का data नहीं।
3. **Audit:** कौन, कब, क्या — बदला न जा सकने वाला log।
4. **Source-backed answers:** हर कानूनी उत्तर के साथ source, तारीख़, संबंधित कानून, verification status। बिना प्रमाण निर्णायक जवाब नहीं।
5. **Data minimization:** जितना ज़रूरी, उतना ही। Pilot में participant codes only; नाम, phone, account, OTP, PIN, CVV, password, bank data **कभी नहीं**।

## 8. RTI Golden Path (पहला end-to-end proof)

1. नागरिक सवाल चुनता है (Marathi/Hindi, audio सहित)।
2. Edward समझाता है: RTI क्या है, कहाँ लगता है, क्या नहीं मिलेगा (exemptions सामान्य जानकारी)।
3. Consent के बाद application draft तैयार — नागरिक खुद पढ़/सुनकर approve करता है।
4. नागरिक **खुद** file करता है (online portal या offline); Edward filing का दावा नहीं करता।
5. Registration number नागरिक दर्ज करता है; Workflow Engine reply की तारीख़ track करता है, reminder देता है।
6. Reply आए तो: क्या मिला, अगला step (first appeal की सामान्य जानकारी) — source के साथ।
7. पूरा record audit में; outcome pilot log में code से।

**Proof की परिभाषा:** 1 verified end-to-end workflow, असली नागरिक, consent सहित, हर step documented।

## 9. Security & Privacy नियम

- Passwords/OTP नागरिक के हैं; Edward कभी नहीं माँगेगा, chat में कभी नहीं।
- Documents encrypted storage, access सिर्फ़ case owner + अधिकृत reviewer।
- हर release से पहले: dependency update, backup test, audit log जाँच।
- Security issue मिले तो: पहले रोकथाम, फिर नागरिकों को साफ़ सूचना, फिर fix — छिपाना नहीं।
- Screenshots/personal data citizen-facing content में नहीं; generic mockups ही।

## 10. Q1–Q4 Execution (roadmap से mapped)

- **Q1 Foundation & Proof:** Master Architecture (ये document), local repo → GitHub (Sagar push करेगा), RTI Golden Path, PostgreSQL production design, Trust Layer v0.1, Marathi/Hindi interface test, 10–20 supervised pilot users। परिणाम: demo-योग्य एक module।
- **Q2 Citizen Safety MVP:** Digital Shield शुरुआती संस्करण, fake link/government message awareness, 112/1930 सही जानकारी (publish-day verify), evidence preservation, offline/low-data, Katraj–Mangdewadi नियंत्रित परीक्षण।
- **Q3 Education & AI Agents:** StudyBuddy सीमित MVP (Class 10–11), AI literacy + deepfake lessons, supervised agents, document classification, स्वतंत्र security/quality review।
- **Q4 Research & Expansion:** Pilot evaluation report, महाराष्ट्र विस्तार feasibility, legal-aid/education partnerships, Edward Intelligence API, Annual Transparency & Impact Report, 2028 national proposal।

## 11. 30-Day Plan (29 Dec 2026 – 28 Jan 2027)

- **Day 1 (29 Dec):** ये Blueprint + local repo scaffold ✅ (GitHub push Sagar के account से बाद में)
- **Week 1 (29 Dec–4 Jan):** Architecture review, tech stack final, repo README/docs, issue list, Marathi/Hindi interface शब्दावली।
- **Week 2 (5–11 Jan):** RTI Golden Path script + prototype flow, source library शुरुआत (RTI Act, official portals — checked dates सहित)।
- **Week 3 (12–18 Jan):** Trust Layer v0.1 implementation plan (consent/RBAC/audit design), prototype में consent + audit।
- **Week 4 (19–28 Jan):** 10 नागरिकों की usability testing (consent, codes only), feedback fixes, पहली Progress Report (Completed / In Progress / Planned अलग-अलग)।

## 12. Success Metrics (प्रस्तावित लक्ष्य)

| मापदंड | 2027 लक्ष्य |
|---|---|
| वास्तविक उपयोगकर्ता परीक्षण | 100 नागरिक |
| पूर्ण RTI workflow | 1 verified end-to-end |
| मुख्य भाषाएँ | Marathi + Hindi |
| Usability tests सफल | 80%+ |
| कानूनी उत्तरों में स्रोत | 100% |
| गंभीर security issues | शून्य unresolved |
| Pilot impact report | 1 प्रकाशित |
| संस्थागत साझेदारी | कम से कम 2 प्रयास/प्रस्ताव |

Downloads/followers/views सफलता नहीं हैं।

## 13. Risks + Mitigations

| जोखिम | समाधान |
|---|---|
| AI hallucination | Source-backed answers; source नहीं तो जवाब नहीं |
| Deepfake | Verification awareness, family code word, call-back |
| Data privacy | Minimization, consent, DPDP, minors caution |
| गलत कानूनी सलाह | Verified sources, human review, general-info सीमा |
| AI misuse | Restricted permissions, audit |
| इंटरनेट समस्या | Offline-first, low-data, Marathi-first |
| रोज़गार बदलाव | AI literacy, StudyBuddy |
| Founder overload | एक platform, क्रम से modules, weekly routine |

## 14. अभी क्या NOT बनाना है

- दस अलग apps/modules एक साथ नहीं।
- खुद complaint file करने वाला autonomous agent नहीं।
- नागरिकों के पैसे/documents की custody नहीं।
- बिना pilot evidence के national-scale दावा नहीं।
- Paid course/earning promise नहीं।
- हर भाषा एक साथ नहीं — पहले Marathi + Hindi सही करो।

## 15. Founder Routine (roadmap से)

10h development/testing · 5h AI/technology learning · 3h legal research/verification · 2h English communication · 2h pilot users/feedback — प्रति सप्ताह।

---
**RESEARCH. VERIFY. INFORM. · THE FUTURE BELONGS TO EVERYONE · Edward सरकारी सेवा नहीं, जन-सेवा है।**
