# Registry-Signed Spelling Envelope for Proving Name Variants Belong to One Person

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Human-Centered Technologies](https://unpatentable.org/innovation/?domain=human-centered-technologies)
**Subdomain:** [Natural Language Understanding](https://unpatentable.org/innovation/?domain=human-centered-technologies&subdomain=natural-language-understanding)

---

### Why We Invented This Technology
This gap sits between civil registries, ID agencies, banks, employers and benefit programmes. Each one checks names against its own records, but none owns the damage when one person's name is spelled differently in each, often because clerks move it between scripts by ear. Low-income farmers, informal workers, pensioners, migrants and women who changed names at marriage suffer most. In Rajasthan in 2019, about 3.9 million of 5.1 million registrants for a farm income scheme (roughly 77%) reportedly had Aadhaar name discrepancies. India's provident fund also refused about 17.4 million of 79.6 million claims in 2024-25 (roughly 22%) for all causes; spelling mismatch is listed as a common one, but its share is not officially published. I found no reliable global count, so 'tens of millions affected' is an estimate extrapolated from these Indian figures. The harm is usually delayed or lost income, repeat trips, fees and affidavits, and it can be severe for households living on that money. Today people rely on correction portals, affidavits, paid agents or general AI chat apps. These can suggest or file a spelling change, but they cannot give an office trustworthy evidence that two records belong to the same person. Commercial cross-script name-matching tools are built mainly for banks and governments, not for the person refused. Each owner's caution is rational: a loose match risks fraud, while a wrongful refusal costs the office almost nothing. If nothing changes, each newly linked database can turn old clerical spellings into new exclusions.

### The Innovation
## Abstract
An ID agency computes, for each holder, the ways their spoken name could plausibly have been written in other scripts and offices. It deletes every spelling that another registered person could claim about as well, then signs the survivors into a printable QR code. A bank or benefit office scans the code offline and learns whether its own spelling is inside. The new element is the deletion rule, exact-match parity: a variant is accepted only if it leaves no more room for a rival than the exact spelling already leaves, or under 1% rival odds. A tunneling-type exponential law supplies the spelling probabilities. Refusals become numbered cases owned by the refusing office, so abandoned claims can be counted.

## Background & Prior Work
In India, people mostly use a "one and the same person" affidavit, [quoted at ₹100–500](https://legalspaceservices.in/one-and-same-person-affidavit.php). It is a self-declaration and says nothing about rivals. Record-linkage methods do consider rivals, including [uniqueness rules for historical data](https://ranabr.people.stanford.edu/sites/g/files/sbiybj26066/files/media/file/automated_linking_jun9_2020.pdf) and [de-identified Bayesian matching](https://www.researchgate.net/publication/370558989_De-identified_Bayesian_personal_identity_matching_for_privacy-preserving_record_linkage_despite_errors_development_and_validation), but they compare datasets centrally. Signed offline QR credentials [also exist](https://github.com/sarki94/qr-identity-wallet). I found none carrying rival-tested spellings.

**Margin:** the envelope should cost about 2.9 times less per mismatch than an affidavit, and nothing to the claimant.
**Basis:** affidavit about ₹300 (midpoint of the quoted range); envelope ₹13 (estimate). If 70% of mismatches clear (planning assumption) and the rest still need affidavits, ₹13 + 0.3 × ₹300 = ₹103, and 300/103 = 2.9. The margin stays above 2 if at least 54% clear.

## Competitive Landscape & Strategic Edge
Commercial name-matching engines, bank know-your-customer vendors and national ID match services score how similar two names look. The cut-off is left to each office, which carries the blame for a wrong payment and gains nothing from a right one, so it sets the cut-off high. The blind spot is that similarity is the wrong quantity. "Close" is dangerous if a neighbour with the same birth date bears that spelling, and "distant" is safe if nobody else could have produced it. Only the registry can see this, yet the registry is rarely asked. The envelope moves the calculation to the body with the data and gives the claimant a reusable result that needs no network.

## Core Concept
**Tunneling law.** Quantum tunneling gives a particle a small but calculable chance of appearing beyond a barrier it cannot climb, falling exponentially with barrier width. Names carried by ear behave analogously. The written name passes through a sound that no record shows, then reappears in another spelling. The mathematical form is borrowed; no physical tunneling of names is claimed. For holder *i* and written spelling *s*:

- T_i(s) = Σ_r w_r · Π_m p_m, where p_m ∝ exp(−2κ_r ℓ_m)

Here *r* is the route: heard and written, typed through transliteration software, or altered by a form (truncation, initials, word order). The weights w_r sum to 1. ℓ_m is barrier width: the number of articulatory features (voicing, aspiration, place, length) separating the intended sound from the one written. κ_r is the opacity fitted for a route and script pair. Values of p_m are normalised so the alternatives at each position sum to 1. With an illustrative κ = 0.8, a one-feature slip has relative weight e^−1.6 = 0.20 and a five-feature slip e^−8 = 0.0003. The law's job is to estimate rare slips from few observations. Any slip seen 50 or more times uses its measured rate instead.

**Calibration by blind re-hearing.** For each language–script pair, speakers from at least five dialect groups say 2,000 real names. Ten clerks who have never seen the official spellings write down what they hear. That gives 20,000 transcriptions, about 111 clerk-hours at 20 seconds each. This recreates the original error under controlled conditions, so κ_r comes from observed clerical behaviour and not from string similarity. Typing and form routes are fitted from software outputs and form rules.

**Rival deletion.** The registry is divided into cells of people whom an office could confuse on non-name details:

- **C1:** same full birth date, sex and district (any district in the address history).
- **C2:** same sex and district, birth year within ±2, for records without a full date.

For each spelling, the issuer computes the rival odds:

- R_i(s) = [Σ_{j≠i} T_j(s) + (u + τ) · N_c · π(s)] / T_i(s)

The sum covers everyone else in the cell. N_c is cell size, π(s) is the general frequency of the spelling, *u* is the share of residents missing from the registry (default 0.05), and τ is probability lost by truncating the lists (default 0.02). Assuming equal prior chances within the cell, R/(1+R) is the probability that a record with this spelling belongs to someone else.

**Exact-match parity rule.** Spelling *s* enters the envelope only if:

- T_i(s) ≥ 0.001, and
- R_i(s) ≤ max(0.01, R_i(A_i)), where A_i is the holder's official spelling.

Offices already accept A_i, including whatever ambiguity its namesakes create. The rule therefore admits a variant only when it is no weaker as evidence than what is accepted today, or when rival odds are at most 1%. A spelling that is a cell neighbour's own official name normally fails automatically.

**Worked example (illustrative values).** The ID says "Rukhsana Ansari" and the bank says "Ruksana Ansary". Two one-feature slips give T = 0.20 × 0.20 = 0.04. In a district of 2 million, C1 holds about 1,000,000 / (70 × 365) = 39 people. With no similar name among them and π = 10⁻⁵, R = 0.07 × 39 × 10⁻⁵ / 0.04 = 0.0007, so the variant is admitted. C2 holds about 71,000 people. If one is officially "Ruksana Ansary" and writes it that way with probability 0.7, then R ≥ 0.7/0.04 = 17.5, and the variant is excluded from C2 unless the exact spelling is equally ambiguous. The same spelling is safe with a full birth date and unsafe without one, a distinction that similarity scores cannot make.

**Build algorithm.** For each district:

1. Generate each holder's spellings down to T = 0.0001.
2. Build an inverted index from (cell, spelling) to (holder, T). Two million holders × 500 spellings × 16 bytes is about 16 GB, within one server's capacity.
3. Sum rivals, apply the parity rule, and keep the 300 most probable survivors across both cells.
4. Normalise each survivor (Unicode NFC, upper case, no spaces or punctuation). Hash it with SHA-256 together with the credential serial and cell tag.
5. Store the hashes as a Golomb-coded set with a false-positive rate of 2⁻²⁰, about one in a million. At about 21.5 bits each, 300 entries need 807 bytes.
6. Add a 60-byte header (serial, birth date, sex, district codes, masked ID number, expiry) and a 64-byte Ed25519 signature. The 931 bytes fit a version 25-M QR code (997 bytes), printable at about 50 mm square.

**Counter procedure, using crisis triage.** The office first authenticates the person as it does now, by ID card, biometric or PIN. Its app then checks the signature, compares birth date, sex and district with its own record, selects C1 or C2, and looks up its own spelling.

- **Green:** the spelling is inside. The name check passes, payment proceeds, and the variant is stored as an alias. Neither record needs correcting.
- **Amber:** anything else. The app issues a numbered receipt. As in incident management, the case gets one named owner, the refusing office, which must resolve it within 10 working days using one corroborator, such as a parent's or spouse's name or a former address. The message never says that a rival exists.

**Measuring abandonment.** Each office reports weekly counts: refusals, later greens, resolved cases, and receipts silent for 30 days. Phoning a random 200 silent cases estimates the share who were rightful claimants to within about ±7 percentage points at 95% confidence, assuming full response.

## Physics & Logical Feasibility
The method needs only arithmetic, hashing, signatures and a phone camera. Exponential decay with barrier width is a testable assumption. If held-out transcriptions do not fit it, measured rates replace it and the parity rule still works.

The guarantee has limits. Parity bounds the error rate per accepted record under the fitted model, not the total number of errors, which can rise as more rightful claims are paid. It also covers only the name check. The envelope proves that a spelling plausibly and distinctively belongs to the holder, not that the person at the counter is the holder, so existing authentication must stay. The method requires a registry with reasonable coverage and usable birth dates. Default dates such as 1 January create crowded cells, which the rival count automatically treats as riskier.

## Implementation Readiness & Key Constraints
All components are mature. A practical 24-month path:

- **Months 0–6:** calibrate two language–script pairs; build the issuer software and offline scanner.
- **Months 6–9:** test on consented, already-resolved mismatches and on at least 300 near-name pairs of different people. Zero false greens in 300 puts the 95% upper bound at about 1%.
- **Months 9–15:** pilot in one district with one bank and one pension office.
- **Months 15–24:** add languages and publish weekly abandonment counts.

A national programme might cost about $30 million to set up (estimate), far below the ceiling. The main dependencies are lawful registry access, a regulator's instruction that green satisfies the name check, and signing keys held in secure hardware. Envelopes should expire after 24 months because new registrations change the rival count.

## Utility & Purpose
The envelope serves people whose wages, pensions, farm support or accounts are blocked by a spelling they did not choose. They need no lawyer, smartphone or repeat visits to correct each record: one free slip works at every participating office, including those without connectivity. Migrants benefit because their names often cross scripts, and women whose given names were recorded by ear benefit in the same way. Names changed on marriage are outside the ear-based model and need separate evidence. Offices gain a signed, auditable reason to pay. Immediate uses are provident-fund withdrawals, pension enrolment, farm-payment account linking and bank account opening.

## Potential Applications & Impact
The same signed structure could cover health records, school certificates, land titles, refugee registration and family tracing after disasters, where names are often taken by ear under pressure. In language technology, blind re-hearing would produce open data on how names really change between scripts, which could improve speech recognition and transliteration for under-served languages.

The wider effect is on responsibility. Risk is computed once by the institution able to see it, rather than argued repeatedly by the person least able to. Exact-match parity could also become a general test for other tolerant checks, such as addresses or birth dates: accept a deviation only when it is no more ambiguous than the match already trusted. Published abandonment counts would make administrative exclusion visible to auditors and legislators.

## Market/Adoption Feasibility (If Applicable)
Estimated unit cost is ₹13: ₹5 for setup ($30 million over 500 million holders at about ₹85 per dollar) and ₹8 for printing and kiosk handling. The issuer pays, not the claimant. Smaller countries spread setup over fewer people, so sharing calibration data within language regions matters. Offices need a free scanner app and no database integration. The main barrier is liability: staff will not rely on green unless a regulator says they may. Starting with public pension and provident funds avoids negotiating with every bank. Open specifications prevent vendor lock-in and allow existing ID apps to carry the code.

## Risk & Counterarguments
Very common names in crowded cells will often stay amber, so the 70% clearance figure must be tested early. Below 54%, the twofold cost advantage disappears. Fraudsters might change their official name to approach a target's; no new envelope should be issued for 12 months after a name change without manual review. A holder who probes their own code could infer that a similar-named person exists; randomly withholding about 2% of eligible spellings blurs this inference at a small cost in clearance. Biased calibration could disadvantage minority dialects, so clearance rates must be published by language. A stolen signing key would be serious and requires revocation lists. Bulk registry processing needs a legal basis and data-protection review.

## Open Questions & Future Research Directions
What share of real mismatches clears, by language, sex and region? Does one opacity value per script pair suffice, or do decades and offices differ? How well does articulatory distance predict vowel and tone errors? Could adding a parent's name as a third cell type clear common names without enlarging the code? What odds threshold do auditors consider defensible for small payments compared with large ones? An optional embodiment pays a small subsistence instalment while an amber case is open. It would reduce hardship but creates real impostor loss, so it needs an explicit cap and separate evaluation. Zero-knowledge proofs might later hide birth dates and other header fields.

## Novelty Threshold Justification
**Medium Novelty.** The closest prior art found is [de-identified Bayesian identity matching](https://www.researchgate.net/publication/370558989_De-identified_Bayesian_personal_identity_matching_for_privacy-preserving_record_linkage_despite_errors_development_and_validation), where population name frequency informs the score and near-tied rivals can block a link. Noisy-channel spelling models, Fellegi–Sunter linkage and signed QR credentials are also known. None is claimed. New relative to these are: (1) subtracting rivals in advance across a registry, without seeing the relying office's record; (2) the exact-match parity rule; and (3) delivering the surviving spellings as a signed, offline-checkable set conditioned on birth-date cells. The searches found no disclosure of this combination, but they covered result excerpts, not full texts, and do not prove absence.

## References & Prior Art Checks
- Fellegi & Sunter, "A Theory for Record Linkage," 1969 (recalled).
- [Name-hyperlinking patent US 7,333,966](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/7333966): name rarity as a prior.
- [Bayesian record linkage, Chinese immigrants](https://arxiv.org/pdf/2310.13907).
- [SecureABC](https://arxiv.org/pdf/2005.11833): signed QR credential.

**Prior art searched:**
1. "patent signed identity credential QR code containing precomputed name spelling variants transliteration tolerant name matching offline verification hashed set". Used: qr-identity-wallet, SecureABC.
2. "name matching record linkage registry-wide uniqueness competing candidates transliteration noisy channel probability variant accepted only if no other person in population more likely". Used: Bayesian identity matching, Abramitzky et al., US 7,333,966, arXiv 2310.13907.
3. "India name mismatch Aadhaar bank EPFO pension "one and the same person" affidavit cost gazette notification fee rupees days claim rejected name mismatch percentage". Used: legalspaceservices.in.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/registry-signed-spelling-envelope-for-proving-name-variants-belong-to-one-person)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-registry-signed-spelling-envelope-for-proving-name-variants-belong-to-one-person)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-registry-signed-spelling-envelope-for-proving-name-variants-belong-to-one-person)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Registry-Signed-Spelling-Envelope-for-Proving-Name-Variants-Belong-to-One-Person.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Registry-Signed-Spelling-Envelope-for-Proving-Name-Variants-Belong-to-.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Registry-Signed-Spelling-Envelope-for-Proving-Name-Variants-Belong-t.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/LkYnk4YkB34U4woW0rxIUAMOdm2mxWe5AWclYY_c-5A)
- [View Implementation Guide on Arweave](https://arweave.net/3rh_tUja1_BswXUXa079vqBr4q-2Mq02PsKjpPVQU04)

**Suggested Citation:**
> Unpatentable.org (2026). *Registry-Signed Spelling Envelope for Proving Name Variants Belong to One Person.* Defensive Publication Series.
> https://unpatentable.org/innovation/registry-signed-spelling-envelope-for-proving-name-variants-belong-to-one-person

---

```json
{
  "domain": "Human-Centered Technologies",
  "subdomain": "Natural Language Understanding",
  "published": "2026-12-30",
  "arweave_main_tx": "LkYnk4YkB34U4woW0rxIUAMOdm2mxWe5AWclYY_c-5A",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "3rh_tUja1_BswXUXa079vqBr4q-2Mq02PsKjpPVQU04",
  "value_unlocked": "$1B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
