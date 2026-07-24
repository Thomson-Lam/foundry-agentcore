## **The granular item-by-item map**

For each item I give: the atomic data elements, the best ingestion method, the rationale, and the friction/accuracy note. Methods are abbreviated: **API** (integration), **DOC** (document upload \+ extraction), **VOICE** (voice interview), **CHAT** (guided Strategy Session chat), **FORM** (manual short-form), **WEB** (website/LinkedIn collection), **ATTY** (attorney/CPA-gated).

## **Item 1 — The Franchisor, Parents, Predecessors & Affiliates**

| Data element | Best method | Rationale |
| ----- | ----- | ----- |
| Legal entity name, state & date of incorporation | **API** (state Secretary of State business registry lookup) → FORM confirm | Verifiable hard fact; founders frequently misstate their own entity type/date. Pre-fill from registry, ask them only to confirm. |
| Principal business address | FORM (address autocomplete) | Already in intake; trivial. |
| Agents for service of process | FORM | Short fact; sometimes the attorney. |
| Parents/predecessors/affiliates & their franchise history | CHAT with Y/N gate → FORM if Y | Most first-timers have none; a yes/no avoids a wall of empty fields. Branch only on "yes." |
| Description of the business & market/competition | **VOICE** | This is narrative ("what is this business, who do you compete with"). Founders articulate this far better aloud than in a text box. Pull the 1-sentence differentiator from intake as a seed. |
| Regulations specific to the industry | **WEB \+ benchmark DB** (category-keyed) auto-draft → founder confirm | Largely category-deterministic (e.g., food \= health codes). Pre-populate from a category regulatory library; ask founder only to confirm/add. |

## **Item 2 — Business Experience (of officers/directors)**

| Data element | Best method | Rationale |
| ----- | ----- | ----- |
| Names & titles of each officer/director | FORM (from intake Step 2\) | Already captured. |
| 5-year employment history per person | **WEB (LinkedIn) auto-draft → confirm**, fallback DOC (resume upload) | LinkedIn is the canonical source for work history and is structured. Collecting it and presenting a pre-filled bio that the person edits is dramatically lower friction than typing job history. Critical nuance: require explicit per-person confirmation because FDD bios are legal representations — never publish straight from collection. |

## **Item 3 — Litigation**

| Data element | Best method | Rationale |
| ----- | ----- | ----- |
| Existence of any litigation (criminal/civil/arbitration/admin, 10 yrs) | **FORM** plain-English questionnaire → **ATTY** | Liability 9/10. A simple yes/no per category in lay language. Any "yes" hands off to attorney for drafting. Never collected via voice (imprecise) or AI-drafted. |
| Case details if any | DOC (upload complaint/judgment) \+ ATTY | Let them upload the actual filing; attorney drafts the disclosure. |

## **Item 4 — Bankruptcy**

| Data element | Best method | Rationale |
| ----- | ----- | ----- |
| Bankruptcy in past 10 yrs (franchisor/affiliates/officers) | **FORM** attestation (Y/N) → ATTY if Y | Single binary attestation. Standard "none" language auto-drafts; any yes is attorney-gated. |

## **Item 5 — Initial Franchise Fee**

| Data element | Best method | Rationale |
| ----- | ----- | ----- |
| Fee amount | **CHAT (Strategy Session) \+ benchmark anchor** | This is a *decision*, not a fact. Benchmark percentiles by category make the decision lower-friction and better-calibrated. |
| Uniform vs. varies / refundable / installments | CHAT (3 follow-up toggles) | Conditional logic; conversational beats a sparse form. |

## **Item 6 — Other Fees**

| Data element | Best method | Rationale |
| ----- | ----- | ----- |
| Royalty, brand fund, tech, transfer, renewal, audit, late fees | **CHAT fee-schedule builder \+ benchmark per row** | Each row is a decision; the per-row P25–P75 benchmark is the single highest-leverage friction reducer in the whole product (see benchmark section). |

## **Item 7 — Estimated Initial Investment**

| Data element | Best method | Rationale |
| ----- | ----- | ----- |
| Initial franchise fee | Auto from Item 5 | No re-entry. |
| Build-out, FF\&E, signage, inventory | **DOC (vendor quotes, founder's own invoices) \+ KG Equipment nodes**; benchmark fallback | Founder's *actual* historical costs are the most defensible source — pull from uploaded invoices/equipment list. Benchmark only fills genuine gaps, flagged low-confidence. |
| Working capital / additional funds | **API (Quant Agent, 3× monthly OpEx)** | Must be auto-calculated from real P\&L; your roadmap correctly locks this from manual entry. |
| Lease deposits, insurance, licenses, professional fees | FORM (founder's actuals) \+ benchmark range fallback | Founder knows their lease; benchmark backstops the unknowns. |

## **Item 8 — Restrictions on Sources of Products & Services**

| Data element | Best method | Rationale |
| ----- | ----- | ----- |
| Approved/required suppliers | **KG Vendor nodes** (from VOICE \+ DOC vendor contracts) → CHAT to mark mandatory | Supplier relationships are tacit \+ documentary. Surface them from the interview and uploaded contracts, then the founder just flags which are *mandatory*. |
| Franchisor rebates/revenue from suppliers | **CHAT** (explicit Y/N — disclosure-critical) | Must be deliberately disclosed; conversational prompt with the "why this matters" context. |
| Spec/standards for products | DOC (existing spec sheets) \+ VOICE | Existing docs first; interview fills gaps. |

## **Item 9 — Franchisee's Obligations**

| Data element | Best method | Rationale |
| ----- | ----- | ----- |
| Cross-reference table | **System-generated** (no ingestion) | Auto-assembled from Items 5, 6, 11, 12, 15, 16, 17\. Pure derivation — asking the founder anything here would be redundant friction. |

## **Item 10 — Financing**

| Data element | Best method | Rationale |
| ----- | ----- | ----- |
| Does franchisor offer financing? | **CHAT** (Y/N → branch) | Decision. Most say no → standard language. |
| Terms / lender referrals if yes | CHAT structured follow-up | Conditional detail. |

## **Item 11 — Franchisor's Assistance, Advertising, Computer Systems & Training**

This is the highest-volume item and a hybrid by design.

| Data element | Best method | Rationale |
| ----- | ----- | ----- |
| Pre-opening & ongoing assistance commitments | **CHAT** (these are promises being decided) | Forward-looking commitments — decisions, not extractions. |
| Training program content/structure | **VOICE** (primary) \+ DOC (existing training materials) | Tacit operational knowledge — the founder describes how they train; uploaded materials accelerate it. This is exactly your interview→KG→Ops Manual pipeline. |
| Required POS/technology, costs | FORM \+ API (POS already connected reveals the system) | The connected POS *tells you* what they use — infer and confirm. |
| Brand fund mechanics | CHAT | Decision \+ disclosure. |

## **Item 12 — Territory**

| Data element | Best method | Rationale |
| ----- | ----- | ----- |
| Territory model \+ boundary definition | **CHAT \+ interactive map tool** \+ benchmark (radius norms) | Decision, made far easier with a visual map and category benchmark for typical radius. |
| Franchisor carve-outs | CHAT (checklist) | Decision toggles. |

## **Item 13 — Trademarks**

| Data element | Best method | Rationale |
| ----- | ----- | ----- |
| Registration status, reg \#, class, dates | **API (USPTO TSDR)** | Definitive, structured, free. Founders routinely misremember their own reg numbers. Auto-fetch from brand name. |
| Strategy if unregistered | ATTY | Liability-gated. |

## **Item 14 — Patents, Copyrights & Proprietary Information**

| Data element | Best method | Rationale |
| ----- | ----- | ----- |
| Patents/copyrights | **API (USPTO/Copyright Office) \+ DOC** | Verifiable filings. |
| Trade secrets / proprietary systems | **VOICE** \+ KG | Tacit — "what's secret about how you operate" is interview-shaped. |

## **Item 15 — Obligation to Participate in the Actual Operation**

| Data element | Best method | Rationale |
| ----- | ----- | ----- |
| Owner-operator required? Absentee allowed? | **CHAT** (seeded by intake "could business run without you") | Decision, pre-informed by the intake operator-independence answer. |

## **Item 16 — Restrictions on What the Franchisee May Sell**

| Data element | Best method | Rationale |
| ----- | ----- | ----- |
| Product/service catalog | **KG Product nodes** (from VOICE \+ DOC menu/price list) | Pull the catalog automatically. |
| Mandatory vs. optional designation | **CHAT** (founder toggles each) | Low-friction selection over a pre-built list beats typing the catalog. |

## **Item 17 — Renewal, Termination, Transfer & Dispute Resolution**

| Data element | Best method | Rationale |
| ----- | ----- | ----- |
| Term length, renewal, termination, transfer, non-compete, dispute venue | **CHAT \+ benchmark/standard-clause library** → ATTY review | These are legal *decisions* drawn from standard clause sets. Present sensible category defaults; founder adjusts; attorney confirms. Your MSA library is the asset to seed defaults here. |

## **Item 18 — Public Figures**

| Data element | Best method | Rationale |
| ----- | ----- | ----- |
| Any celebrity/public figure endorsement | **FORM** (Y/N → detail) | Almost always "no." Single binary. |

## **Item 19 — Financial Performance Representations**

| Data element | Best method | Rationale |
| ----- | ----- | ----- |
| Decision to include \+ tier | **CHAT decision gate** | Informed consent flow. |
| Every figure | **API ONLY (Quant Agent → financial\_snapshots, verified=TRUE)** | Hallucination lock. No manual entry, no AI generation of any number. Your roadmap nails this — it's the right architectural constraint. |
| Methodology/caveat prose | LLM-drafted, number-validated | LLM writes words, never numbers. |

## **Item 20 — Outlets & Franchisee Information**

| Data element | Best method | Rationale |
| ----- | ----- | ----- |
| Company-owned outlet counts (3 yrs) | **API/DOC** (from location records \+ accounting) → auto-table | For new franchisors, mostly auto-populated from intake; franchised rows \= zero. |
| Projected openings | FORM (from intake targets) | Already captured. |

## **Item 21 — Audited Financial Statements**

| Data element | Best method | Rationale |
| ----- | ----- | ----- |
| Audited statements | **DOC upload (CPA-provided)** → extraction \+ cross-validation | Must come from CPA. Platform extracts key figures to cross-check Item 19, verifies unqualified opinion. The "no audit yet" guidance flow is the real value-add here. |

## **Item 22 — Contracts**

| Data element | Best method | Rationale |
| ----- | ----- | ----- |
| List of all agreements attached as exhibits | **System-generated** from the documents the platform itself produces | Derived, not ingested. |

## **Item 23 — Receipts**

| Data element | Best method | Rationale |
| ----- | ----- | ----- |
| Receipt pages | **System-generated** \+ DocuSign for execution | Templated; the only "ingestion" is the franchisee's signature at delivery. |

---

## **Summary: which method dominates, and where**

* **Voice interview** is primary for the *tacit/narrative* core: Items 1 (business description), 8, 11 (training), 14, 16 — plus it feeds the Ops Manual. This is your differentiator versus form-based competitors.  
* **API/document extraction** owns every *hard verifiable fact*: Items 1 (entity), 7 (working capital), 13 (USPTO), 19, 20, 21\. These are where forms cause the most error because founders mis-remember.  
* **Guided chat (Strategy Session) \+ benchmarks** owns every *decision*: Items 5, 6, 10, 12, 15, 16 (designation), 17\. The benchmark is what converts a blank-box decision into a low-friction "pick relative to your peers."  
* **Plain-English questionnaire → attorney** owns the *attestations*: Items 3, 4 (and gates on 13, 17).  
* **System-generated** items (9, 22, 23, parts of 20\) require *zero* founder input — and recognizing this removes friction by never asking.

The friction insight worth internalizing: roughly a third of the FDD should require **no direct data entry from the founder at all** (derived, API-fetched, or extracted). Another third should be **confirm-don't-type** (pre-filled from collection/LinkedIn/registries). Only the final third — the genuine business *decisions* — needs active founder input, and that's exactly where benchmarks belong.

