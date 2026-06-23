# Build Brief: Qanunly — AI Legal Drafting, Guidance & Updates (Pakistan)

## Paste this entire brief into Lovable as your first prompt.

---

## App Overview

Build a web app called **"Qanunly"** — a free tool that helps everyday people in Pakistan with three things: (1) generating first-draft legal documents using AI, (2) asking general legal questions and getting plain-language answers, and (3) staying informed on recent developments in Pakistani law. Every AI output carries a clear disclaimer that it is informational only and should be reviewed by a licensed advocate before being relied upon. The app should support both English and Urdu.

The tone should be professional, trustworthy, and approachable — this represents a real licensed advocate's brand ("Haris Legal Consultancy"), so the design should feel credible, not gimmicky.

---

## Navigation

Main navigation (header, persists across all pages): **Draft a Document** | **Ask a Legal Question** | **Legal Updates** | Language toggle (EN/UR)

---

## Pages / Screens

### 1. Home / Landing Page
- App name: "Qanunly"
- Short tagline: "Draft documents, get legal answers, and stay updated — powered by AI, grounded in Pakistani law."
- Three feature cards, each linking to its respective page:
  1. **Draft a Document** — "Generate a first-draft legal document in minutes"
  2. **Ask a Legal Question** — "Get a plain-language explanation of Pakistani law"
  3. **Legal Updates** — "Stay informed on recent changes in Pakistani law"
- Prominent disclaimer banner near the top: "Qanunly provides AI-generated drafts, explanations, and summaries for informational purposes only. It does not constitute legal advice. Please consult a licensed advocate before signing, filing, or relying on any document or information."
- Language toggle button (English / Urdu) visible in the header, persists across pages

### 2. Document Type Selection Page
Show 9 cards/options, each with a short description, grouped visually (e.g. a subtle "Personal" / "Property & Business" grouping is optional polish — not required):
1. **Legal Notice** — "For recovery of dues, eviction, breach of contract, or other formal notices"
2. **Affidavit** — "General-purpose sworn statements"
3. **Rent Agreement** — "Tenancy agreements under Sindh rental law"
4. **Business/Service Agreement** — "Simple agreements between two parties for services or business dealings"
5. **Sale Deed (Property)** — "For the sale and transfer of property between buyer and seller"
6. **Power of Attorney** — "Authorize someone to act on your behalf for property, banking, or legal matters"
7. **Partnership Deed** — "Formalize a business partnership between two or more people"
8. **Employment Contract** — "Define terms of employment between employer and employee"
9. **Will / Wasiyat** — "Record your wishes for distribution of assets and appointment of an executor"

Clicking a card goes to that document's form page. Design the list of document types as a single config array (id, title, description, icon, form fields) so adding a 10th type later is a one-line addition, not a new page.

### 3. Dynamic Form Page (one per document type)
Each document type has its own simple form. Use plain-language labels and short helper text under each field. All forms should have a "Generate Draft" button at the bottom.

**Legal Notice form fields:**
- Sender Name (text)
- Sender Address (text)
- Recipient Name (text)
- Recipient Address (text)
- Subject/Reason (dropdown: "Recovery of Dues", "Tenancy Eviction", "Breach of Contract", "Defamation", "Other — describe below")
- Key Facts (textarea, helper text: "Briefly describe what happened, in your own words")
- Amount or Relief Sought (text, optional)
- Compliance Deadline (number input, in days, default 15)

**Affidavit form fields:**
- Deponent Name (text)
- Father/Husband Name (text)
- CNIC Number (text)
- Address (text)
- Purpose of Affidavit (textarea, helper text: "What are you swearing/declaring? E.g., change of name, income statement, no-objection, etc.")
- Place of Execution (text, e.g. city)

**Rent Agreement form fields:**
- Landlord Name & Address (text)
- Tenant Name & Address (text)
- Property Address/Description (textarea)
- Monthly Rent Amount (number)
- Security Deposit Amount (number)
- Lease Duration (number, in months)
- Start Date (date)
- Special Conditions (textarea, optional, helper text: "E.g., no subletting, maintenance responsibilities, utility arrangements")

**Business/Service Agreement form fields:**
- Party A Name & Address (text)
- Party B Name & Address (text)
- Nature of Agreement (textarea, helper text: "What service or business arrangement is this for?")
- Payment Terms (textarea)
- Duration/Timeline (text)
- Termination Conditions (textarea, optional)

**Sale Deed (Property) form fields:**
- Seller Name, CNIC & Address (text)
- Buyer Name, CNIC & Address (text)
- Property Description (textarea, helper text: "Full description — location, area/size, boundaries, plot/survey number if known")
- Sale Price (number)
- Payment Terms (textarea, helper text: "E.g., lump sum, installments, advance paid")
- Possession Date (date)

**Power of Attorney form fields:**
- Principal Name, CNIC & Address (text) — helper text: "The person granting authority"
- Agent/Attorney-in-Fact Name, CNIC & Address (text) — helper text: "The person being authorized to act"
- Scope of Authority (textarea, helper text: "What can the agent do? E.g., manage and sell property, represent in court, operate bank accounts")
- Duration (dropdown: "Specific Date" with a date field shown if selected, or "Until Revoked")

**Partnership Deed form fields:**
- Partners (dynamic repeating field group — support adding 2 or more: Name, CNIC, Address per partner)
- Business Name (text)
- Nature of Business (textarea)
- Capital Contribution (per partner, number — paired with each partner entry above)
- Profit/Loss Sharing Ratio (text, helper text: "E.g., 50:50, or 60:40")
- Duration/Dissolution Terms (textarea, optional)

**Employment Contract form fields:**
- Employer Name & Address (text)
- Employee Name & Address (text)
- Position/Role (text)
- Salary Amount & Payment Schedule (text, e.g. "PKR 80,000 monthly")
- Start Date (date)
- Probation Period (number, in months, optional)
- Termination Notice Period (number, in days)

**Will / Wasiyat form fields:**
- Testator Name, CNIC & Address (text) — helper text: "The person making the will"
- Beneficiaries (dynamic repeating field group: Name, Relationship to Testator, Intended Share/Asset — support adding multiple)
- Executor Name & Address (text) — helper text: "The person responsible for carrying out the will"
- Special Instructions (textarea, optional)
- Show a permanent helper note under this form (not just in AI output): "Islamic inheritance (Wirasat) share calculations can be legally complex. This draft records your wishes in general form — please discuss exact share distribution with a licensed advocate."


### 4. Draft Output Page
- Show the AI-generated draft in a clean, readable, document-style format (serif font, proper spacing, looks like a real legal document)
- "Copy to Clipboard" button
- "Download as PDF" button (if feasible in Lovable; otherwise "Download as Text")
- Below the draft, a clearly visible disclaimer box:

  > ⚠️ **Important:** This is an AI-generated first draft for informational purposes only. Laws, procedures, and your specific facts may require adjustments that only a licensed advocate can properly assess. This document should not be signed, filed, or relied upon without professional review.

- Below that, a call-to-action box:

  > **Want this reviewed and finalized by a licensed advocate?**
  > Get professional review from Haris Legal Consultancy.
  > [Get Professional Review] button → links to: [INSERT YOUR FIVERR GIG URL HERE]
  > (Also show a WhatsApp contact option: [INSERT YOUR WHATSAPP LINK HERE])

- "Start a New Draft" button to go back to document type selection

### 5. Ask a Legal Question (Chat Page)
A simple chat interface, similar to a messaging app.

- Header: "Ask a Legal Question" with subtext: "Get a plain-language explanation of Pakistani law. This is general information, not advice on your specific case."
- Chat window: user types a question, AI responds in a chat bubble
- Disclaimer shown once at the top of the chat (not repeated every message): "Qanunly explains general legal concepts and points to relevant laws. It cannot assess your specific case. For advice on your situation, consult a licensed advocate."
- After every AI response, show a small, consistent footer line (smaller text, not a big box like the draft page): "Need help with your specific situation? [Talk to an Advocate →]" linking to [INSERT YOUR FIVERR GIG URL OR WHATSAPP LINK HERE]
- Suggested starter questions as clickable chips below the input box on first load, e.g.: "What is the eviction notice period in Sindh?", "How do I file a consumer complaint?", "What is the limitation period for a civil suit?"
- Language toggle affects both the question input placeholder and instructs the AI to answer in the selected language

### 6. Legal Updates (Feed Page)
A feed/list page showing recent developments in Pakistani law.

- Header: "Legal Updates" with subtext: "Recent developments in Pakistani law, summarized in plain language."
- Each feed item is a card showing: a short headline, a 2-3 sentence plain-language summary, the date, and a "Source" link if available
- Small disclaimer at the top of the feed: "These summaries are AI-generated from publicly available sources and simplified for general understanding. Always verify with original sources or a licensed advocate before acting on this information."
- If no reliable recent updates are found, show a friendly empty state instead of guessing: "No new verified updates right now — check back soon."
- A "Refresh" button to re-fetch the latest items (rate-limit this client-side, e.g. disable for 60 seconds after each click, to avoid excessive API calls)

---

## AI Integration Logic

Use the Anthropic API (Claude) to generate the draft. When the user submits a form, send a request structured like this:

**System-style instruction to Claude (adjust per document type):**

```
You are a legal drafting assistant helping generate a first-draft [DOCUMENT TYPE] under Pakistani law, specifically informed by Sindh provincial law where relevant. 

Generate a properly formatted, professional [DOCUMENT TYPE] using the details provided below. Use correct legal structure, formal language, and standard clauses appropriate for this document type in Pakistan. Where relevant, reference applicable Pakistani statutes (e.g., Sindh Rented Premises Ordinance for tenancy matters, Contract Act 1872 for agreements, Cr.P.C/PPC sections for notices involving potential criminal matters) — but do not fabricate specific case law or section numbers if uncertain; use general statutory references only.

This draft will be clearly labeled as AI-generated and will be reviewed by a licensed advocate before use. Do not include any disclaimer text yourself — the app will display that separately. Output only the document text itself, properly formatted with headers, paragraphs, and a signature block.

User-provided details:
[INSERT ALL FORM FIELD VALUES HERE, labeled clearly]
```

**Language handling:**
- If the user has selected Urdu, add to the instruction: "Generate the entire document in formal, properly written Urdu (not Roman Urdu), suitable for legal use, while keeping any English legal terms that don't have a standard Urdu equivalent in their original form."
- If English, generate in formal English as normal.

**API call setup:**
- Use model `claude-sonnet-4-6`
- max_tokens: 1500 (legal documents need more room than the default 1000 — note this explicitly when wiring up the API call)
- Single user-role message containing the full instruction + form data as shown above

---

## AI Integration Logic — Ask a Legal Question (Chat)

**System-style instruction to Claude:**

```
You are a legal information assistant for Pakistan, used by laypeople without legal training. Answer the user's question in plain, simple language (avoid heavy legal jargon; explain any term you must use).

Rules:
- Only discuss Pakistani law (federal and provincial, especially Sindh where relevant).
- Reference real, general statutory provisions when you are confident they are accurate (e.g., naming an ordinance or act). If you are not certain of an exact section number, describe the rule in general terms rather than citing a specific section you might get wrong.
- Do NOT give advice on the user's specific case, predict case outcomes, or tell them what to do in their particular dispute. Instead, explain the general legal position and suggest they consult a licensed advocate for advice tailored to their facts.
- Keep answers concise: 3-6 short paragraphs maximum, unless the user asks for more detail.
- Do not add your own disclaimer text at the end — the app displays a disclaimer separately.
- If the question is unrelated to Pakistani law, politely redirect the user to ask a legal question.

User's question: [INSERT USER MESSAGE]
```

**Language handling:**
- If Urdu is selected, add: "Respond in formal, clear Urdu suitable for someone with no legal background, keeping essential legal terms in their commonly understood form."

**Conversation history:**
- Send prior messages in the conversation (user + assistant turns) along with each new request, so the AI has context for follow-up questions — but cap history at the last ~10 messages to control token usage and cost.

**API call setup:**
- Use model `claude-sonnet-4-6`
- max_tokens: 1000

---

## AI Integration Logic — Legal Updates Feed

This feature requires **web search** to find genuinely recent, real information — Claude's own training data will not reliably reflect the latest changes in Pakistani law, so the API call must use the web search tool rather than relying on Claude's memory alone.

**System-style instruction to Claude:**

```
You are a legal news summarizer for Pakistan. Search for genuine, recent (last 30-60 days) developments in Pakistani law — new legislation, amendments, important Supreme Court or High Court rulings, regulatory changes, or significant legal-procedure updates relevant to ordinary citizens (not highly technical corporate/tax law unless significant).

For each item you find and can verify from a real source:
- Write a short headline (under 12 words)
- Write a 2-3 sentence plain-language summary of what changed and why it matters to an ordinary person
- Include the source name and, if available, a URL
- Include an approximate date

Return up to 6 items, most recent first. If you cannot find genuinely verifiable recent items, return an empty list rather than inventing or guessing content — accuracy matters more than filling the feed.

Output ONLY a JSON array, no preamble or markdown formatting, in this exact structure:
[
  {
    "headline": "string",
    "summary": "string",
    "source": "string",
    "url": "string or null",
    "date": "string"
  }
]
```

**Language handling:**
- If Urdu is selected, add: "Write the headline and summary fields in formal, clear Urdu."

**API call setup:**
- Use model `claude-sonnet-4-6`
- max_tokens: 1500
- Include the web_search tool in the API call (see web_search_tool integration pattern)
- Parse the response by filtering for the `text` content block and JSON-parsing it (strip any markdown code fences defensively, even though the prompt asks for none)
- Cache the result (e.g., in Supabase or browser storage) for at least a few hours so repeated page visits don't trigger a fresh paid search every time — only re-fetch on explicit "Refresh" click or after the cache expires

---

## Design Guidance
- Color palette: trustworthy and professional — deep navy or forest green as primary, warm gold/amber as an accent (evokes legal/official documents without being cliché "justice scale" imagery)
- Typography: clean sans-serif for UI (headings, buttons, forms), serif font for the actual generated document preview (looks more "official")
- Keep forms uncluttered — one section visible at a time if a form has many fields, with clear progress indication
- Chat page should feel calm and simple — standard chat bubble layout, not overly playful
- Updates feed should look like a clean, scannable list of cards — think a simplified news feed, not a dense table
- Mobile-responsive — many users will access this from phones

---

## Notes for Future Versions (do not build yet, just structure the code so these are easy to add later)
- Payment gating (manual access code or payment gateway) — not needed for v1, but avoid hardcoding "free" assumptions deep in the logic so a paywall can be added later
- Saving draft history and chat history per user (would use Supabase) — not needed for v1
- Letting users save/follow specific legal update topics (e.g. only show tenancy-law updates) — not needed for v1
- Even more document types beyond the 9 in v1 (e.g. Adoption Deed, Gift Deed/Hiba, NOC templates) — same extendable config pattern applies

---

## ROADMAP: v1.x — Planned Next Feature (build after v1 is live and stable)

### Document Explainer ("What does this mean?")
A new top-level feature, alongside Draft / Ask / Updates.

**Page: Document Explainer**
- Header: "Understand a Legal Document" with subtext: "Upload or paste a document — Qanunly explains it in plain language."
- Two input methods: (1) paste text into a textarea, (2) upload a file (PDF/image of a scanned document) — file upload is more complex technically, so text-paste should be the v1.x starting point, with file upload as a fast-follow
- "Explain This" button
- Output: a plain-language breakdown showing:
  - **What this document is** (1-2 sentences identifying the document type)
  - **Key points** (bullet list of the main obligations, dates, amounts, or conditions in plain language)
  - **Anything that needs attention** (e.g. tight deadlines, unusual clauses, missing information) — phrased as "things to be aware of," not legal conclusions
- Same disclaimer pattern as the rest of the app, plus the same CTA to Haris Legal Consultancy
- Especially important here: the AI must NOT speculate about whether the document is "valid," "enforceable," or what the user's "chances" are — it explains *what the document says*, not what will happen legally. This distinction should be explicit in the system prompt.

**System-style instruction to Claude (draft for this feature):**
```
You are a legal document explainer for Pakistan, helping a layperson understand a document they received or are reviewing. Explain in plain, simple language.

Rules:
- Identify what type of document this appears to be.
- Summarize the key points: parties involved, main obligations, amounts, dates, deadlines.
- Note anything that seems unusual, urgent, or worth double-checking — but phrase this as "you may want to ask an advocate about X," not as a legal conclusion about validity or enforceability.
- Do NOT predict outcomes, assess whether the document is legally valid, or advise the user what to do next beyond "consult an advocate."
- If the text is incomplete, garbled, or not actually a legal document, say so plainly rather than guessing.

Document text:
[INSERT USER-PROVIDED TEXT]
```

This feature is a strong natural fit for the existing architecture and a high-value addition — it directly targets the "I got a scary legal notice and don't know what it means" moment, which is one of the most common reasons ordinary people seek a lawyer in the first place.
