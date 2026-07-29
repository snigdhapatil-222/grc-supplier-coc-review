---
name: grc-supplier-coc-review
description: >
  Reviews contracts, vendor/supplier onboarding packs, codes of conduct, and other
  agreements a third party asks our company (Vercel) to sign, and flags clauses that
  are controversial, one-sided, or risky for us to accept. Use this whenever the user
  uploads or references a customer/supplier contract, onboarding document, code of
  conduct, terms of service, or similar agreement and asks whether it's safe to sign,
  what's risky in it, what could "cause problems," or wants a GRC-style clause review —
  even if they don't use the words "GRC," "risk," or "controversial" explicitly. Always
  consult this skill before producing that kind of review so the mandatory red-flag
  categories (see below) are never missed.
---

# Vendor / Customer Contract Risk Review

This skill reviews an agreement that a counterparty (customer, supplier, or platform)
is asking our company to sign, and produces a short, tabular risk callout — the kind
a GRC/legal reviewer would hand back before signature.

## Workflow

1. **Read the source document.** If it's a `.docx`, `.pdf`, etc., use the relevant
   document skill (e.g. `/mnt/skills/public/docx/SKILL.md`) to extract full text.
   Render the document to page images (e.g. via `soffice` → `pdftoppm`) so you can
   report an accurate **page number** for every flagged clause — never guess page
   numbers from the raw text alone.

2. **Read from the perspective of the signer, not the drafter.** The counterparty
   wrote this document to protect themselves. Flag anything that:
   - Is one-sided, vague, unbounded, or leaves a key term undefined (e.g. "living wage,"
     "reasonable," "any other legal action deemed necessary")
   - Creates open-ended or unilateral rights for the counterparty (audit, termination,
     monitoring) with no scope, notice, or proportionality limits
   - Imposes liability, warranties, or certifications that are broader than what we can
     realistically control or verify on an ongoing basis
   - Has ambiguous mechanics for acceptance/enforceability (e.g. no signature block,
     unclear what "accepting this document" means)

3. **Always check for — and never fail to flag — these two categories if present,**
   regardless of how minor they may seem elsewhere in the document:
   - **Audit rights over us.** Any clause giving the counterparty the right to audit,
     inspect, or monitor our company, our records, our systems, or our compliance —
     especially if the scope, frequency, or notice period is unbounded.
   - **Liability for our third parties.** Any clause making us responsible/liable for
     the unethical behavior, non-compliance, or misconduct of our own subcontractors,
     vendors, or other third parties. Flag this even if phrased softly (e.g. "vendors
     are responsible for ensuring their subcontractors comply...").

   These two are mandatory checks — run them explicitly before finalizing the table,
   and confirm to yourself that you didn't miss an instance, even if you already found
   other issues to report.

4. **Build the output table** with exactly these three columns, in this order:

   | Section (Page) | Controversial/Risky Statement | GRC's Comment |
   |---|---|---|

   - **Section (Page):** the document section/heading name, with the page number(s)
     in parentheses, e.g. `Code of Conduct §5 Sanctions (p.4–5)`.
   - **Controversial/Risky Statement:** a short quoted or closely-paraphrased excerpt
     (keep quotes under 15 words per the copyright rules — paraphrase longer passages).
   - **GRC's Comment:** 1–2 sentences max. State the risk plainly and, where useful,
     what to push for instead.

5. **Order rows by where the clause appears in the document**, top to bottom — not
   grouped by theme or severity. This matches how a reviewer would walk through the
   contract with the counterparty.

6. **Keep it flat by default.** Only merge/group rows by section, or add extra columns,
   if the user explicitly asks for that presentation. The default is one section per
   row, as plain markdown (merged cells aren't reliably renderable in chat markdown).

7. **Don't editorialize beyond the table.** Keep comments short and factual. If asked
   for more detail on any one row, expand only that row/topic in prose afterward
   rather than lengthening the whole table.

## Notes

- This is a first-pass risk flag, not legal advice — if the user seems to want a final
  sign/no-sign recommendation, remind them this is informational and that legal counsel
  should review before signing (see `legal_and_financial_advice` guidance).
- If the document has no page structure (e.g. plain text pasted in chat), omit page
  numbers and use section headings only.
