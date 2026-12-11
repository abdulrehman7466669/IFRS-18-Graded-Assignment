# Final validation report: `ifrs18-paper.md` (revised)

Prepared after the external-review revisions and a fresh end-to-end re-read of the paper.

**Inputs:**

- Saher figures: `Saher-financial-data.docx` only.
- Requirements: IFRS 18 and IAS 7 Knowledge PDFs, and S.R.O. 2444(I)/2025.
- IAS 12 para 2: ifrs.org online text, the one source used outside the Knowledge folder.

## 1. Financial reconciliation (all recalculated)

| Check | Working | Result |
|---|---|---|
| IAS 1 operating profit | 18,000 − 14,400 − 1,350 − 620 + 310 − 95 | 1,845 ✔ (matches data) |
| IAS 1 profit | 1,845 − 410 + 75 − 450 | 1,060 ✔ |
| Other income components | 140 + 40 + 30 + 100 | 310 ✔ |
| Other expenses components | 50 + 20 (illustrative) + 25 | 95 ✔ |
| Finance cost components | 350 + 60 | 410 ✔ |
| IFRS 18 operating profit | 18,000 − 14,400 − 1,350 − 620 + 130 − 75 | 1,685 ✔ |
| Investing | 140 + 40 + 75 | 255 ✔ |
| Operating + investing + financing = PBT | 1,685 + 255 − 410 | 1,530 ✔ |
| Profit unchanged | 1,530 − (450 + 20) | 1,060 ✔ |
| Reclassification column nets to zero | −310 + 130 + 95 − 75 + 140 + 40 + 410 − 350 − 60 − 20 | 0 ✔ |
| D&A | 280 + 20 | 300 ✔ |
| IAS 1 EBITDA (data) | 1,845 + 300 | 2,145 ✔ |
| OPBDA | 1,685 + 300 | 1,985 ✔ |
| Old EBITDA reconciled to OPBDA | 1,985 + 140 + 40 − 20 | 2,145 ✔ |
| Simulated ratio | 2,145 ÷ 410 = 5.232; 1,985 ÷ 410 = 4.841 | 5.23× → 4.84× ✔ |
| Headroom | 2,145 − 1,640 = 505; 1,985 − 1,640 = 345; fall 160 ÷ 505 | 31.7% ✔ |
| Cushion | 505 ÷ 2,145 = 23.5%; 345 ÷ 1,985 = 17.4% | ✔ |
| WWF scenarios | OP 1,665 / 1,685 / 1,735; PBT 1,510 / 1,530 / 1,580; ratio 1,965 ÷ 410 = 4.79×, 2,035 ÷ 410 = 4.96× | ✔ profit 1,060 in all |
| IAS 7 bridge | 1,510 + 410 − 180 − 75 + 300 − 30 = 1,935; 1,685 + 300 − 30 = 1,955; difference 20 = WWF | ✔ |
| Cash flow reclassification | 395 − 135 − 40 | +220 ✔ |

All Saher figures were traced to `Saher-financial-data.docx`. No figure was introduced from outside the file. Derived or split figures are marked illustrative.

## 2. Citation verification

- **IFRS 18.** Every cited paragraph was read in the extracted Knowledge text, and the paper's paraphrases were compared with the wording. Paragraphs re-confirmed in this pass:
  - 4, 5, 24(a), 24(d), 41–43, 47, 49–50, 52–54, 59(a), 60–61, 67, 69–72;
  - 75(a)(i), 75(b)(i)–(ii), 78–84;
  - 117–125;
  - B25–B26, B30–B33, B48–B49, B60(a), B65–B67, B100–B106, B116–B117, B119–B120, B136–B141;
  - C1–C5, C8.

  That is well above the 10 spot-checks the brief requires.
- **IAS 7.** Paras 10, 18(b), 20, 33A, 34A, 35 and 64 were checked against the printed pages A1174–A1186.
- **S.R.O. 2444(I)/2025.** Checked: date 12 December 2025; section 510 read with section 225(1); partial modification of S.R.O. 633(I)/2014; 1 January 2027; IFRS 19 restricted to unlisted subsidiaries without public accountability.
- **IAS 12.2.** Read online. It says "taxes which are based on taxable profits"; the footnote routes other taxes to IAS 37.
- **Secondary sources.** These are never the sole support for a requirement:
  - EY pp. 127–128 (the EBITDA label, citing BC363–BC366) and pp. 145–147;
  - ICAP *Reports of the Boards 2025*, pp. 162–163.
- **Removed or avoided.** No IFRS 18 printed page numbers are given, because none are extractable. No claim about WWF case law or the WWF Ordinance's base is made, because neither could be verified.

## 3. Rubric compliance (brief pass/fail checks)

| # | Check | Result | Evidence |
|---|---|---|---|
| 1 | Citation on every statement about IFRS 18, IAS 7, SECP, ICAP | PASS | Each requirement sentence carries a (Standard, para) or (SECP, S.R.O.) or (ICAP …, p.) citation |
| 2 | Requirements cited to the standard; Pakistan to the S.R.O. | PASS | EY and ICAP are used only alongside primary citations |
| 3 | ≥ 10 paragraphs spot-checked | PASS | Spot-check table in §9, plus section 2 above |
| 4 | Saher figures match the data file, with workings | PASS | Section 1 above; §6.2 workings |
| 5 | Operating + investing + financing = PBT; profit unchanged | PASS | 1,685 + 255 − 410 = 1,530; profit 1,060 |
| 6 | Every line and component has a category and reason | PASS | §6.1: 15 rows, covering all 4 other-income, 3 other-expense and 2 finance-cost components |
| 7 | First IFRS 18 year, restated comparative, quarterly impact | PASS | §1 and the §4 table |
| 8 | Covenant before and after, with working | PASS | §7.3 table and scenarios, now labelled simulated |
| 9 | Word range 2,000–3,000 | PASS | 2,864 prose words, excluding tables and §9 onward (wc.ps1) |

Out-of-scope limits were respected:

- IFRS 19 appears only in the S.R.O. sentence.
- There is no balance sheet or OCI content.
- There are no step-by-step procedures.

## 4. Fresh critical review: issues found and fixed in this pass

| Issue found on re-read | Fix |
|---|---|
| "EBITDA falls to 1,985" contradicted the new label decision | All references to the IFRS 18 measure now say OPBDA |
| The investor message asserted covenant compliance | Removed; deferred to action 5 |
| Investor message stated WWF as tax unconditionally | Phrased as "under our accounting policy", which stays conditional on the action 1 and 3 outcome |
| Operating profit change shown as "(180) + 20" | Shown as (160), with the working |
| IAS 1 "interest cover" wording | Contract-based term used |

No remaining internal inconsistency was found between §1, §6, §7 and §8 figures.

## 5. Outstanding assumptions and limitations

- **A1–A8** are listed in paper §9 with their type: illustrative, management assumption, judgement or policy.
- **Unresolved items** (paper §10):
  - early application in Pakistan;
  - WWF's legal nature and charging base;
  - IAS 36 and IFRS 9 impairment data;
  - the loan agreement's definitions.
- **Data limits:**
  - FY2026 stands in for FY2027;
  - there are no quarterly figures;
  - there is no WPPF/WWF split;
  - there is no functional allocation of nature expenses;
  - the tax on the vehicle gain is not provided (stated in the data file's limitations).
- **Tooling limit:** IFRS 18 was read through text extraction from the Knowledge PDF, so printed page numbers could not be recovered.
- **External source limit:** official confirmation could not be found for the WWF points raised in review finding 1.

## 6. Readiness

**Ready for CFO review as a discussion draft.** All nine brief checks pass, and all 26 review findings are resolved: 24 accepted and 2 partially accepted, with reasons.

The paper should not be treated as final until three things happen:

1. Management completes the WWF IAS 12 assessment (action 1).
2. The loan agreement's definitions are obtained (action 5).
3. The ledger supplies the WPPF/WWF split and the para 83 allocation (action 2).

The paper has not been converted to .docx; that waits for the instruction that it is final.

## 7. Update, 12 December 2026

Sections 1–6 above record the state after the external review and are kept as written. Since then:

- **Coordinated corrections.** Nine corrections (P1–P9) were made to the paper during the manual review. They are listed in `manual/manual-review-resolution-log.md`. No figure, assumption (A1–A8), judgement (J1–J4) or recommendation changed.
- **Status.** The paper's status line now reads final, revised 11 December 2026. It is no longer a discussion draft.
- **Word count.** 2,977 prose words, excluding tables and §9 onward (same method as check 9). This is within the 2,000–3,000 range.
- **Word conversion.** `paper/ifrs18-paper.docx` was rebuilt from the revised Markdown on 12 December 2026. Checked by `verify.js`: 695 text units, 0 missing; 104/104 citations; 16/16 tables; 17/17 headings. Word opened the file: 17 pages; the table of contents has 17 entries.
- **Citation corrections, 12 December 2026.**
  - The four SECP citations now give the page (S.R.O. 2444(I)/2025, p. 1).
  - §2 now cites the IASB's three concerns to the EY guide, p. 5 (summarising IFRS 18.BC3), a Knowledge file. The online IFRS Foundation news release and the statistic that rested only on it were removed.
  - The MPM-change row in §7.2 now cites IFRS 18, paras 124–125, in place of IAS 8, paras 50–53, which had not been read.
  - The executive summary states the headroom fall as 31.7%, matching §7.3.
- **Sources outside the Knowledge folder.** IAS 8 (paras 28(f), 30–31) and IAS 34 (para 16A(m)) are now also cited from the online 2026 issued text, as well as IAS 12.2. The input list above is out of date on this point.
