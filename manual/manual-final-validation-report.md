# Manual final validation report

**Document validated:** `manual/ifrs18-manual.md`, revised 11 December 2026.
**Companion:** `paper/ifrs18-paper.docx` (final, revised 11 December 2026), built from `paper/ifrs18-paper.md`.
**Basis:**
- Brief 2 (the manual brief): its eight required parts and seven pass-or-fail checks;
- the 26-finding review;
- the primary sources.

No separate rubric file exists in the repository; only `README.md` is there, and it holds no criteria. Brief 2's checks are therefore used as the rubric.
**Change history:** `manual/manual-review-resolution-log.md`.
**Word conversion:** converted to `manual/ifrs18-manual.docx` on 11 December 2026, after your approval, with the paper's formatting. Checked by `verify.js`: 1,728 text units, 0 missing; 110/110 citations; 33/33 tables; 23/23 headings. Word opened the file: 32 pages; the table of contents has 23 entries.

---

## 1. Financial reconciliations (recomputed)

Every figure below was recomputed from `Saher-financial-data.docx` (PKR million, FY2026 stand-in).

**Restated statement of profit or loss.** Recomputed by `manualcheck.js` and by hand.

| Check | Working | Result |
|---|---|---|
| Operating profit | 18,000 − 14,400 − 1,350 − 620 + 130 − 75 | 1,685 ✔ |
| Operating + investing + financing = PBT | 1,685 + 255 − 410 | 1,530 ✔ |
| Profit before financing and income taxes | 1,685 + 255 | 1,940 ✔ |
| Profit for the year | 1,530 − 470 | 1,060 = IAS 1 profit ✔ |
| IAS 1 profit | 18,000 − 14,400 − 1,350 − 620 + 310 − 95 − 410 + 75 − 450 | 1,060 ✔ |
| Reclassification column | −310 + 130 + 95 − 75 + 140 + 40 + 410 − 350 − 60 − 20 | 0 ✔ |
| Components to IAS 1 lines | 140 + 40 + 30 + 100 = 310; 50 + 20 + 25 = 95; 350 + 60 = 410 | ✔ |

**WWF scenarios.** Profit is 1,060 in all three ✔.

| Scenario | Operating profit | OPBDA | Profit before tax | Taxation | Covenant ratio |
|---|---|---|---|---|---|
| WWF nil, or not IAS 12 | 1,665 | 1,965 | 1,510 | 450 | 4.79× |
| Base case: WWF 20 as tax | 1,685 | 1,985 | 1,530 | 470 | 4.84× |
| All 70 is WWF | 1,735 | 2,035 | 1,580 | 520 | 4.96× |

**Covenant.** EBITDA must be at least 4× finance costs (data p. 6).

| Measure | IAS 1 / frozen GAAP | IFRS 18 / rolling GAAP |
|---|---|---|
| Ratio | 2,145 ÷ 410 = 5.23× | 1,985 ÷ 410 = 4.84× |
| Minimum EBITDA | 1,640 | 1,640 |
| Headroom | 505 (23.5% of EBITDA) | 345 (17.4% of EBITDA) |

Headroom falls by 160, which is 31.7% of 505 ✔.

**MPM reconciliations.**

- Old EBITDA: 1,985 + 140 + 40 − 20 = 2,145 ✔.
- OPBDA to operating profit (B140): 1,685 + 280 + 20 = 1,985 ✔.
- Adjusted PAT: 1,060 − 30 + tax on 30. The tax on the gain is not in the data, so it is not computed. This is disclosed.

**Cash flows.**

- Bridge before working capital: 1,935 (IAS 1 basis) and 1,955 (IFRS 18 basis) ✔.
- Bridge after interest and dividends: 1,715 and 1,955. The 240 difference = 220 (395 − 135 − 40) + 20 (WWF) ✔.
- Operating cash flow rises by 220 ✔.
- Net change in cash: +220 + 175 − 395 = 0 ✔.

**Not computed, because the data does not contain the inputs:**

- WWF paid and the WWF payable movement;
- item-specific tax effects;
- the function split of the nature totals;
- the balance sheet;
- quarterly figures.

None of these was estimated.

## 2. Citation verification

| Source | How verified | Paragraphs confirmed against the text (sample for Brief 2 check 2) |
|---|---|---|
| IFRS 18 (Knowledge PDF, extracted text) | Each cited paragraph located in the text | 5, 24(d), 37–38, 47, 52, 53–54, 59(a), 60–61, 67, 69–72, 75(b), 83, 117–120, 118(b), B26(b), B31–B37, B116(a), B117, B121–B122, B137(a), B140, B141–B142, C2–C5 |
| IAS 7 (Knowledge PDF) | PDF reread this session; page numbers from the printed footers | 6, 8 (A1173); 14 (A1174–A1175); 16(b) (A1175); 17(e), 18(b) (A1176); 20 (A1177); 21, 22(b), 23A(c) (A1178); 31, 33A, 34A (A1179); 34B–34D, 35 (A1179–A1180); 37–38 (A1180–A1181); 44A–44D (A1182–A1183); 64 (A1186) |
| S.R.O. 2444(I)/2025 | Knowledge PDF, p. 1 | Effective date; IFRS 19 restriction |
| IAS 34, IAS 8, IAS 12, IAS 28 | Read online, IFRS Foundation 2026 issued standards | IAS 34.16A(a), 16A(m), 20(d), 61; IAS 8.28(f), 30–31; IAS 12.2; IAS 28.18. Some long paragraphs were confirmed in parts; this is disclosed in the manual's unverified items, item 7. |
| EY guide (secondary) | Knowledge PDF | pp. 4, 145–147. Used only to corroborate a primary citation. |

- **Citation rules.** No citation rests on a secondary source alone. The manual adds no S.R.O. number, quote or paragraph that was not confirmed. URLs are given only for the online sources actually read.
- **Correction made during this review.** One citation in the draft cited data limitations as "p. 7". It was changed to the data file's section reference, because the page of that section was not confirmed.

## 3. Cross-document consistency

| Item | Manual | Paper | Agree? |
|---|---|---|---|
| Dates (FY2028 first year; FY2027 comparative; Q1 FY2028 first interim) | §1, §2 | §4 | ✔ |
| All P&L figures, categories, J1–J4, A1–A8 | §3, §4 | §5–§6 | ✔ |
| OPBDA: para 118 subtotal, not required, not an MPM | §5.4 | §7.2 (P4) | ✔ |
| B140 reconciliation of OPBDA | §5.4 | §7.2 (P4) | ✔ |
| Covenant ratio: numerator only; B116(a) reason | §5.4 | §7.2 (P4) | ✔ |
| Covenant figures (5.23× → 4.84×) | §5.8 | §7.3 | ✔ |
| B26(b) wording | §5.3 | §5.4 (P2) | ✔ |
| Cash bridge 240 = 220 + 20; operating +220 | §6 | §5.7 (P3) | ✔ |
| Tax effects not available; NCI nil on A8, to confirm | §5.4 | §7.2 (P5) | ✔ |
| Frozen GAAP wording | §9 | §7.3 (P7) | ✔ |
| IAS 8.30–31 disclosure in FY2027 | §5.9, T15 | §8 action 11 (P6) | ✔ |
| IAS 34.16A(m) for interim MPMs | §7 | §4 (P9) | ✔ |
| Owners | Four brief roles | Paper roles | Mapped (§2; §11 difference 1) |

**Paper after the changes.**

- 2,941 prose words, within its 2,000–3,000 range.
- The .docx was rebuilt and checked by `verify.js`: 701 text units, 0 missing; 103/103 citations; 16/16 tables; 17/17 headings.
- Word opened the file: 17 pages; the table of contents has 17 entries.

## 4. Brief 2: pass-or-fail checks

| # | Check | Result | Evidence |
|---|---|---|---|
| 1 | Every IFRS 18, IAS 7, SECP and ICAP statement cited; requirements cited to a primary source | **PASS** | 106 IFRS 18 citation strings; IAS 7 with paragraph and page; §12 register. EY is used only alongside primary citations. |
| 2 | Ten cited paragraphs spot-checked | **PASS** | More than 40 paragraphs confirmed (section 2 above) |
| 3 | Figures, classifications, terms match the paper; differences listed | **PASS** | Section 3 above; manual §11 lists the three presentation differences |
| 4 | Restated comparative ties; profit unchanged | **PASS** | 1,685 + 255 − 410 = 1,530; profit 1,060 = 1,060 |
| 5 | Mapping covers every line item and component | **PASS** | 8 IAS 1 lines + 20 components + subtotals (§3) |
| 6 | Net change in cash unchanged | **PASS** | +220 + 175 − 395 = 0 (§6 step 5) |
| 7 | Eight parts present; word count in range; references and "Items I could not verify" present | **PASS** | See the table below |

**Check 7 detail.**

- **Parts:** timetable §2; mapping §3; restatement §4; notes §5; cash flow §6; quarterly §7; checklist §8 (task, owner, deadline, ☐); glossary §9.
- **Word count:** 4,272 prose words excluding tables, references and the unverified items; 4,493 including those (recounted 12 December 2026, after the reviewer-role and para 83 timing edits; the Word file was rebuilt the same day and rechecked: 1,728 text units, 0 missing; 110/110 citations; 33/33 tables; 23/23 headings). Both are within 3,000–4,500.
- **References and unverified items:** both present.

## 5. Implementation readiness

| Area | Ready? | Note |
|---|---|---|
| Procedures | Yes | Each output has prerequisites, preparer, reviewer, approver, timing and an evidence reference (E1–E12) |
| Templates | Yes | Ledger mapping, C3/C5 restatement, para 83 matrix, MPM reconciliation, covenant workings, cash flow layout |
| Controls | Yes | Step 6 tie-outs; gate G1; para 83 row and column checks; the B121–B122 communications control; net-zero cash proof |
| Exceptions and escalation | Yes | §8 table |
| Completion tracking | Yes | 28-row checklist: preparer → reviewer/approver, deadline, evidence, completion date, review status, outstanding matters |
| Dependence on missing data | Partly | The ledger, the loan agreement, impairment data, the balance sheet, segment data and the WWF legal position must be obtained (§8 rows 3, 4, 7, 9, 12, 13) |

## 6. Outstanding assumptions, judgements and limitations

**Approved by you on 11 December 2026** (recorded as D6–D10 in manual §10). These were new or refined points that Brief 2 required you to approve.

1. **Gate G1 fallback.** If WWF's IAS 12 status is not settled by 30 April 2027 (T9), restate with WWF in operating expenses. The manual treats this as following from IFRS 18 paras 52 and 67, not as a choice.
2. **Running finance.** Whether it is presented gross, net, or as part of cash under IAS 7 para 8 is flagged as a Financial Controller judgement [J]. The terms are not in the data.
3. **Interim cash flow explanation.** The cash flow reclassification would be explained under IAS 34 para 16A(a), because IFRS 18 C5 covers profit or loss line items only [J].
4. **D1, D3 and D4** are reclassified from approved decisions to requirements. D2 is restated as a neutral assessment with its outcome open. The work to be done does not change.
5. **Headroom alert level and the "one person may not prepare and approve" rule** are management decisions [M] for the CFO.

**Still unresolved [U].**

- WWF's legal nature;
- IAS 36 and IFRS 9 impairments;
- the loan agreement's terms;
- running-finance terms;
- segment information;
- subsidiaries (A8) and OCI;
- the function split of the nature totals;
- the third statement of financial position outcome;
- the EIM label (A4);
- statutory filing deadlines;
- whether early application is permitted in Pakistan.

**Limitations of this validation.**

- **Citation counting.** `manualcheck.js` counts citation strings with a crude pattern. Coverage was also checked by reading the manual, but no automated tool proves that every sentence is cited.
- **Online standards.** IAS 34 and IAS 8 were read on the web; some long paragraphs were confirmed in parts.
- **No external sign-off.** No auditor, Tax Manager or legal review has taken place. None is claimed. Your approval of D6–D10 covers the manual's approach only, not the company's management approvals.

## 7. Score

**9.0 / 10.**

| Criterion | Score | Justification |
|---|---|---|
| Accuracy and sourcing | 9.5 | All figures recomputed and correct. Every requirement is tied to a confirmed primary paragraph. The errors found in review (para 118(b), B26(b), "three subtotals", finance-cost reason, D1/D3/D4 status) are corrected. Held back by the partial online confirmation of IAS 34 and IAS 8. |
| Consistency with the paper | 9.5 | Nine coordinated paper corrections; no figure, assumption or judgement changed; the paper rebuilt and verified. The only differences are of presentation, and §11 lists them. |
| Usability for the finance team | 9.0 | Roles, evidence references, templates, gate G1, exception routes and a completion tracker are in place. The tables are dense, and several templates can only be filled from the ledger. |
| Completeness | 8.5 | All eight parts and the review findings are covered. Material inputs remain missing from the data: balance sheet, impairments, loan terms, WWF law, quarterly figures. This limits how far the manual can be worked through now. |
| Transparency | 9.5 | Every statement is tagged [R]/[E]/[J]/[M]/[A]/[I]/[U]; unresolved items are listed; nothing is fabricated. |

The overall 9.0 is a judgement, not an average of the criterion scores. It reflects that the manual is accurate and usable, but cannot be completed until the missing data and the open judgements above are settled.
