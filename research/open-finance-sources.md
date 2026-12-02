# Openly licensed finance sources a paid product can build Lessons from

Research for issue #6, part of the MVP plan in #1. Checked 2026-12-02 against publishers' own licence pages, their source repositories, and the Creative Commons legal code. This is not legal advice. Get counsel to sign off before launch, especially on the OpenStax point below.

## TL;DR

- **The OpenStax books the ticket named are now off-limits for a paid product.** In April 2026 OpenStax moved its whole library to **CC BY-NC-SA 4.0** [2][3]. Every current OpenStax book page also says it "may not be used in the training of large language models or otherwise be ingested into large language models or generative AI offerings without OpenStax's prior written permission" [4][5][12]. *Principles of Accounting* Vol 1 and 2 were never commercially usable: they have been NC-SA since at least 2021 [9]. *Principles of Finance* and *Introductory Statistics 2e* were **CC BY 4.0 until March/April 2026** [6][7][8].
- **CC licences are irrevocable** [14 §2(a)(1)][17]. So the pre-change CC BY versions of *Principles of Finance* and *Introductory Statistics 2e* (pinned git commits, below), and the still-CC-BY *Statistics* adaptation, remain legally usable under CC BY. The catch is that OpenStax now explicitly objects to AI use. Ask OpenStax through its reuse form, or get legal review, before feeding even these into the AI drafting pipeline.
- **The safest commercial sources are public domain:**
  - US federal investor and consumer education: the SEC's *Beginners' Guide to Financial Statements* and Investor.gov, plus CFPB, the Federal Reserve Board and FDIC [23]–[30].
  - *Online Statistics Education* (Rice University), which its authors have put in the public domain [31].
- **The best CC BY textbook for accounting** is Hermanson, Edwards and Maher, *Accounting Principles: A Business Perspective* (Global Text edition, **CC BY 3.0**) [20]. It is dated but broad. Avoid the "Textbook Equity" repackaging, which is relabelled NC-SA [21].
- **CC BY-SA sources (commercial use allowed, but "copyleft")** fill the gaps:
  - Jonick, *Principles of Financial Accounting*, for bookkeeping mechanics [22]
  - *OpenIntro Statistics* [32]
  - Wikipedia [37]

  Any Lesson text adapted from them must itself be released under CC BY-SA [15 §3(b)].
- **They look free but forbid commercial use:**
  - current OpenStax editions
  - Khan Academy (its terms say fee-based programmes are not "non-commercial") [38]
  - MIT OpenCourseWare and Open Yale Courses (both NC-SA) [39][40]
  - the Saylor-hosted Flat World texts, Lyryx *Introduction to Financial Accounting*, and most new university finance OER (NC or NC-ND) [41]–[45]
  - FINRA [46], FRED and other regional Federal Reserve Bank material [47], and the Seeing Theory visualisations [33]
- **Glossary conflict to resolve.** `GLOSSARY.md` says Source material is "never credited by name in the product". That works for Damodaran, who asked not to be named and gave separate permission. CC-licensed sources **legally require credit** [14 §3(a)], so the rule should be narrowed to Damodaran.

## Ranked recommendation

Ranked by how safely a **paid, AI-drafted** product can use each source.

| # | Source | Topics | Licence | Commercial OK? | Attribution |
|---|---|---|---|---|---|
| 1 | US federal education material: SEC *Beginners' Guide to Financial Statements* and Investor.gov; CFPB; Federal Reserve Board; FDIC Money Smart | Reading financial statements; investing basics (compounding, risk, diversification, fees, scams); personal finance; banking | US government work, public domain [28][29]; agency policies allow copying [23][26][27] | **Yes** | Not legally required; agencies ask for a citation. No seals or logos, and nothing implying endorsement [23][26][27][28] |
| 2 | *Online Statistics Education: A Multimedia Course of Study* (D. Lane et al., Rice) | Statistics, with simulations | **Public domain** [31] | **Yes** | Not required; a citation is "appreciated" [31] |
| 3 | Hermanson, Edwards, Maher, *Accounting Principles: A Business Perspective*, First Global Text Edition | Financial and managerial accounting | **CC BY 3.0** [20] | **Yes** | TASL, including the title (3.0 licences require it) [18]. Use the Global Text copy, not Textbook Equity's NC-SA repack [21] |
| 4 | OpenStax **CC BY snapshots**: *Principles of Finance* (1e) at commit `3b7fc65`; *Introductory Statistics 2e* and *Introductory Business Statistics 2e* at commit `50ec917`; *Statistics* (TEA adaptation, still CC BY) | Foundations of finance, corporate finance, intro valuation, statistics | **CC BY 4.0**, irrevocable for those versions [7][8][10][14][17] | **Legally yes**, but OpenStax now objects to commercial and AI use [2][5]. Get permission or legal sign-off first | OpenStax's credit line ("Access for free at openstax.org/…") on each Lesson that uses it; no OpenStax logo or covers [5][6] |
| 5 | Robison, Hanson, Black, *Financial Management for Small Businesses* (MSU); Carr, *Principles of Financial Management* (Aurora U, 2026) | Time value of money, present-value models, statements, ratios, capital budgeting | **CC BY 4.0** [34][35] | **Yes** | TASL [18] |
| 6 | CC BY-SA set: Jonick, *Principles of Financial Accounting* (UNG Press); *OpenIntro Statistics* and *Introduction to Modern Statistics*; Boundless *Finance* and *Accounting*; Wikipedia | Bookkeeping mechanics; statistics; general finance; reference | **CC BY-SA** 3.0 or 4.0 [22][32][36][37] | **Yes, with ShareAlike**: adapted Lesson text must be CC BY-SA [15 §3(b)] | TASL, licence link, and a note of changes [15 §3(a)][37] |

## The licences in one page

From the CC legal code and FAQ:

- **BY (Attribution).**
  - If you share the material or an adaptation, you must keep the creator credit, copyright notice, licence notice and a link to the source "to the extent reasonably practicable". You must also say if you modified it [14 §3(a)(1)].
  - These conditions can be met "in any reasonable manner based on the medium", for example "providing a URI or hyperlink to a resource that includes the required information" [14 §3(a)(2)]. A credits page linked from each Lesson qualifies.
  - You may not imply the licensor endorses you [14 §2(a)(6)].
- **SA (ShareAlike).** If you share Adapted Material, you must license it under the same licence (or a compatible one) and may not add restrictions [15 §3(b)]. That would make the adapted Lesson text openly reusable by anyone, competitors included.
- **NC (NonCommercial).** Use must be "not primarily intended for or directed towards commercial advantage or monetary compensation" [16 §1]. A paid app fails this. CC notes NC "applies to all uses requiring permission under copyright", not only to sharing [19]. So NC text should not be copied into a commercial AI drafting pipeline at all.
- **"Adapted Material"** means material "derived from or based upon" the work and "modified in a manner requiring permission under … copyright" [14 §1]. Facts and ideas are not covered: "use of the facts and ideas embedded within the contents will not require attribution (or compliance with other applicable license conditions)" [17]. If the AI produces original explanations that are not substantially similar to the source's expression, licence conditions may not be triggered [19]. Attribute anyway: it is cheap and it defends the provenance of each Lesson.
- **Irrevocable.** "CC licenses are not revocable… anyone who has access to a copy of the material may continue to redistribute it under the CC license terms" [17]. A licensor's notes outside the licence are "separate from and independent of" it [14 §7(b)].
- **ND (NoDerivatives).** No adaptations may be shared. That makes ND useless for writing Lessons [18].

## Detail by Topic

### Accounting (first Topic)

The backbone course's *Accounting 101* teaches accounting from a finance user's angle. It covers what accounting is for, then income statements (accrual versus cash), balance sheets, cash-flow statements, cleaning up accounting numbers, and ratios, with a life-cycle comparison session after each. It does **not** teach bookkeeping mechanics. The open sources below fill that gap and add beginner-friendly framing.

**SEC, *Beginners' Guide to Financial Statements*.** Public domain; **use.**
- A plain-English brochure aimed at people who can "read a nutrition label or a baseball box score" [24].
- Covers the balance sheet, income statement, cash-flow statement (operating, investing and financing) and how the statements tie together [24].
- The SEC says content on sec.gov "may be copied or further distributed … without the SEC's permission". It asks for citation and forbids use of the SEC seal and logos [23]. US government works have no US copyright [28][29].
- Fit: an ideal source for the first two or three Lessons. Short, so it is a framing source, not a full Topic.

**Hermanson, Edwards, Maher, *Accounting Principles: A Business Perspective* (Global Text, 2010–11).** CC BY 3.0; **use with care.**
- Licence: the title page says "This book is licensed under a Creative Commons Attribution 3.0 License" [20].
- Content: comprehensive coverage from financial through managerial accounting, illustrated with real annual reports [49]. Reviewers call it comprehensive. One notes there is no index or glossary and finds the breadth "a bit of a negative" [49].
- Caution: the text derives from the 1998 Irwin/McGraw-Hill commercial edition [50], so standards and examples are dated. Verify every number and rule against current US GAAP and IFRS during review.
- Avoid the Textbook Equity reprint. It repackages the book under "CC-BY-NC-SA" [21]. Take your copy from the Global Text PDF [20].

**Jonick, *Principles of Financial Accounting* (University of North Georgia Press, 2017).** CC BY-SA 4.0; **use selectively.**
- Licence: the book is "licensed under a Creative Commons Attribution-ShareAlike 4.0 International License … even commercially, as long as you credit this original source … and license the new creation under identical terms". Credit goes to the University System of Georgia [22].
- Content: a straightforward, example-heavy walk through the accounting cycle, from cash basis to accrual to merchandising [22]. Useful for debit and credit Widgets.
- ShareAlike means any Step text adapted from it must be CC BY-SA. Use it for ideas and for isolated, clearly credited Steps.

**The CC BY *Principles of Finance* snapshot** (see Foundations below) also has accounting chapters: accrual accounting, financial statements and measures of financial health [7]. It is a usable accounting source if the OpenStax question is cleared.

**OpenStax, *Principles of Accounting* Vol 1 and 2.** CC BY-NC-SA 4.0; **do not use.**
- The books are licensed CC BY-NC-SA and carry the no-LLM notice [4].
- The source repository has been NC-SA since its first commit in 2021 [9]. There is no CC BY version to fall back on.

**Lyryx, *Introduction to Financial Accounting* (Annand, Dauderis, Jensen).** CC BY-NC-SA; **do not use** [42].

**Saylor / Flat World, *Financial Accounting* (Hoyle et al.) and *Managerial Accounting* (Heisinger and Hoyle).** CC BY-NC-SA 3.0; **do not use** [41].
- Note that Saylor's *own* course framing is CC BY [41]. Only the hosted texts are NC.

### Statistics

The backbone *Statistics 101* runs from the essence of statistics through samples and populations, data descriptives, distributions, relationships, probability, decision trees and simulation.

**Online Statistics Education (Lane et al.).** Public domain; **use.**
- "This work is in the public domain. Therefore, it can be copied and reproduced without limitation." A citation is requested [31].
- Includes the original Rice Virtual Lab simulations [31], a strong source of Widget ideas: sampling distributions, regression and so on.

**OpenStax CC BY statistics.** CC BY 4.0, frozen; **use only after an OpenStax or legal check.**
- *Introductory Statistics* (1e): the preface still says "licensed under a Creative Commons Attribution 4.0 International (CC BY) license" [11].
- *Introductory Statistics 2e* and *Introductory Business Statistics 2e*: per-book licence metadata was CC BY 4.0 until commit `592cff1` (2026-03-19) switched them to NC-SA [8]. The last CC BY state is commit `50ec917` (2026-03-17) [8]. I could not load an archived copy of the 2e web preface, so the CC BY status of 2e rests on the repository metadata alone.
- *Statistics* (Illowsky and Dean, an adaptation of a Texas Education Agency book): still "licensed under a Creative Commons Attribution 4.0 International (CC BY) license". Its repository LICENSE is CC BY 4.0 [10].
- The site-wide boilerplate on these pages contradicts itself. It says "This book uses the Creative Commons Attribution License, which means that you can reuse and modify the material only for noncommercial purposes" [10][11]. CC BY has no such restriction [14]. Treat the boilerplate as a statement of OpenStax's wishes, not a licence term [14 §7(b)].

**OpenIntro Statistics and Introduction to Modern Statistics.** CC BY-SA 3.0; **use for ideas or BY-SA Steps.**
- "Most of OpenIntro's resources, including the Statistics textbooks, are released under a Creative Commons BY-SA 3.0 license" [32].
- Derivatives may not be branded as OpenIntro or reuse its titles [32].
- Good college-level quality with real datasets.

**Seeing Theory (Brown University).** **Do not reuse the visuals.** The code is Apache-2.0 on GitHub, but the README says "we ask that you do not use the visualizations for commerical use" [33]. Take inspiration only.

### Foundations of finance and corporate finance

The backbone *Foundations of Finance* covers time value of money, bonds and equity. *Corporate Finance* covers investment, financing and dividend decisions.

**OpenStax *Principles of Finance* (1e, 2022), CC BY snapshot.** CC BY 4.0; **best quality, needs a permission or legal check.**
- An archived February 2023 preface reads: "*Principles of Finance* is licensed under a Creative Commons Attribution 4.0 International (CC BY) license" [6].
- The source repository's LICENSE was CC BY until commit `c802474` ("updating license from CC BY to CC BY NC SA", 2026-04-08). The last CC BY state is commit `3b7fc65`, whose collection metadata is `by/4.0` [7].
- Content: a use-case approach using FRED data, company statements and Excel exercises [5][44]. Its 20 chapters [7] are the closest open match to the backbone's foundations and corporate finance sequence:
  - accrual accounting, financial statements and measures of financial health
  - three chapters on time value of money, then bonds and stocks with their valuation
  - historical market performance, plus statistics and regression in finance
  - how investors and companies think about investing, and how firms raise capital
  - forecasting, working capital and risk management
- *Principles of Finance 2e* (2026) is NC-SA [1]. Note that the Open Textbook Library still lists 2e as "CC BY" [44]. Catalogues lag, so always check the publisher.

**Robison, Hanson, Black, *Financial Management for Small Businesses*.** CC BY 4.0; **use.**
- "licensed under a Creative Commons Attribution 4.0 International License" [34].
- Strong on present-value models, loans and statements. It has a small-business and agribusiness slant [34].

**Carr, *Principles of Financial Management* (Aurora University, 2026).** CC BY 4.0; **use with heavier review.**
- Shared under CC BY 4.0 on LibreTexts [35].
- Its scope runs from markets through statements, time value of money, bonds, stocks, risk and return, and capital budgeting [35].
- New, with no peer reviews yet, so review it more heavily.

**Boundless *Finance*.** CC BY-SA 4.0; **ideas or BY-SA Steps only.**
- Pages credit "Boundless.com. License: CC BY-SA" and draw on Wikipedia and Wikibooks [36].
- The original publisher is defunct, so quality is uneven.

**Not usable:**
- Bigel, *Introduction to Financial Analysis* and *Corporate Finance* (Open Touro): now CC BY-NC [43]. The 2022 PDF of *Introduction to Financial Analysis* says CC BY 4.0, so it was **relicensed**. A frozen CC BY copy exists [43], but its quality does not justify the risk.
- Deakin *Fundamentals of Finance* and *Business Finance*: CC BY-NC [45].
- Embry-Riddle *Corporate Finance*: CC BY-NC-ND [45].
- CUNY *Principles of Financial Management*: CC BY-NC [45].
- LibreTexts *Business Finance Essentials*: CC BY-NC, with 71% of pages "Undeclared" [45].

### Valuation

I found no strong openly licensed beginner valuation text. The CC BY *Principles of Finance* snapshot covers stock valuation basics [6][7], and Carr has a stock valuation chapter [35]. Valuation Lessons will lean almost entirely on the backbone course plus original writing.

### Investing / investment philosophies

**Investor.gov and SEC investor publications.** Public domain; **use.**
- Investor.gov is run by the SEC's Office of Investor Education and Assistance [25].
- Its "Introduction to Investing" covers compound growth, managing risk, asset allocation and diversification [25].
- Covered by the SEC's copying policy [23] and the federal public-domain rule [28][29].

**CFPB.** Public domain; **use.** "Information created by the CFPB is in the public domain and you may reproduce, publish, or otherwise use it without the Bureau's permission" [26].

**Federal Reserve Board.** Public domain; **use.** "information on Board's website is in the public domain and may be copied and distributed without permission" [27].

**FDIC Money Smart.** **Use.**
- FDIC Archive content is public domain [30].
- The Money Smart for Small Business curriculum is described as "fully customizable and copyright-free" [30].

**Not usable:**
- **FINRA.** Prior written permission is required, reprints must be unchanged, and site content is for "your own non-commercial personal or professional use" [46].
- **St. Louis Fed and FRED.** Use is non-commercial by default, and commercial use needs permission from data owners. The St. Louis Fed site may be used "for research and informational purposes only" [47]. Regional Reserve Banks are **not** covered by the Board's public-domain statement [27][47].

### Corporate life cycle

I found no open equivalent. This Topic stays backbone-only.

## Sources that look free but are not commercially usable

| Source | Why it fails for a paid product |
|---|---|
| **OpenStax, all current editions** (e.g. *Principles of Accounting*, *Principles of Finance 2e*, *Introductory Statistics 2e*, *Principles of Economics 3e*) | CC BY-NC-SA 4.0 since the April 2026 library-wide change [1][2]. Plus a "no LLM / generative AI ingestion without permission" notice [4][5][12]. OpenStax: "OpenStax content may not be used for commercial purposes" [3] |
| **Khan Academy** | Content is for "personal, non-commercial purposes". CC items default to BY-NC-SA 4.0. The terms add that "a non-profit entity's use … in connection with a fee-based training or educational program is NOT 'non-commercial'" [38] |
| **MIT OpenCourseWare** (e.g. finance and accounting courses) | CC BY-NC-SA 4.0. "A commercial education or training business may not offer courses based on OCW materials if students pay a fee". AI models trained on it must be non-commercial [39] |
| **Open Yale Courses** (e.g. *Financial Markets*) | CC BY-NC-SA 3.0. Use "for the purpose of deriving profit or promoting a profit-based enterprise" is prohibited [40] |
| **Saylor-hosted Flat World texts** (Hoyle *Financial Accounting*, Heisinger and Hoyle *Managerial Accounting*) | CC BY-NC-SA 3.0 [41] |
| **Lyryx *Introduction to Financial Accounting*** | CC BY-NC-SA [42] |
| **Open Touro (Bigel) finance books** | Relicensed from CC BY to CC BY-NC [43] |
| **Deakin, Embry-Riddle, CUNY finance OER; LibreTexts *Business Finance Essentials*** | CC BY-NC or CC BY-NC-ND [45] |
| **Textbook Equity reprints** of CC BY books | Re-labelled CC BY-NC-SA [21]; use the original CC BY copy instead |
| **Seeing Theory** | The authors ask that the visualisations not be used commercially [33] |
| **FINRA investor education** | Permission required; no modification; non-commercial use only [46] |
| **FRED and regional Federal Reserve Bank education** | Non-commercial or personal use by default [47] |
| **LibreTexts, as a platform** | Not a licence. Licences are per page, and remixes can be "undeclared". Check each book's *Detailed Licensing* page [48] |
| **Open Textbook Library listings** | A catalogue that can lag. It still lists OpenStax *Principles of Finance 2e* and Bigel's book as "CC BY" [44][43] |

## How attribution would look in-product

CC allows attribution "in any reasonable manner based on the medium", including a link to a page holding the details [14 §3(a)(2)]. CC's best-practice checklist is **TASL**: Title, Author, Source, Licence, plus a note of changes [18]. A workable pattern:

1. **Per-Lesson credit line.** A small footer or "Sources" chip on Lessons that adapt a CC source, for example:
   > Parts of this lesson are adapted from *Accounting Principles: A Business Perspective* by Hermanson, Edwards & Maher (Global Text Project), CC BY 3.0. Changes: rewritten, condensed, interactive examples added.

   > Adapted from *Principles of Finance* (Dahlquist & Knight, OpenStax), CC BY 4.0. Access for free at openstax.org/books/principles-finance. Changes: rewritten and condensed.
2. **A global Credits page.** Lists every source with TASL, links to each licence, and the warranty disclaimer [18]. Each credit line links here.
3. **BY-SA material.** Mark the specific Step or Widget text as "CC BY-SA 4.0" with a licence link [15 §3(b)(2)][37]. Keep it separable so ShareAlike does not reach the rest of the Lesson. ShareAlike attaches to Adapted Material [15 §1, §3(b)]. My reading is that separate works merely shown alongside it are not adapted. LibreTexts draws the same collection-versus-remix line [48].
4. **Public domain.** Credit is optional but recommended, for example "Based on the U.S. SEC's *Beginners' Guide to Financial Statements*". Never use agency seals or logos, and never imply endorsement [23][26][27][28].
5. **Damodaran.** Not credited, at his request. Keep his written permission on file. This is separate from, and does not override, the CC duties above.
6. **No endorsement.** Never suggest OpenStax, OpenIntro or any licensor endorses the product [14 §2(a)(6)][32]. Do not use OpenStax or OpenIntro names, logos or covers as branding [5][32].

## Practical recommendations

1. **Make public-domain and CC BY sources the only text the AI pipeline ingests.** NC and ND material should never be copied into prompts, because NC covers every use that needs permission [19]. A human can still read anything for ideas, since ideas and facts are free [17].
2. **Freeze evidence for every source.** Licences are drifting toward NC (OpenStax in 2026, Open Touro). For each source, store the exact file, its licence page and a timestamp in the private source repo:
   - for OpenStax snapshots, the git commit hashes `3b7fc65` and `50ec917` [7][8]
   - for other sources, a Wayback Machine URL
3. **Before using any OpenStax CC BY snapshot**, either submit OpenStax's content reuse request [3][5] or get a lawyer's view. The CC BY grant is irrevocable [17], but OpenStax's AI notice and its website terms [13] create relationship and contract-law risk that a solo founder should not absorb unknowingly.
4. **Narrow the glossary rule.** "Source material … never credited by name" should apply to the backbone course only. Openly licensed sources need credit. This is a change to `GLOSSARY.md` for the parent session to decide.
5. **Review dated material.** Hermanson is roughly 15 years old and descends from a 1990s edition. Reviewers must check standards and numbers.

## Sources

1. OpenStax CMS API, book list with licence fields (queried 2026-12-02): https://openstax.org/apps/cms/api/v2/pages/?type=books.Book&fields=title,license_name,license_url,book_state&limit=250
2. OpenStax, "An update on OpenStax licensing" (2026-04-22): https://openstax.org/blog/openstax-licensing
3. OpenStax Help, "Commercial use under the Creative Commons License": https://help.openstax.org/s/article/Commercial-use-under-the-Creative-Commons-License ; "OpenStax textbook licensing and customization": https://help.openstax.org/s/article/Openstax-textbook-licensing-and-customization
4. OpenStax, *Principles of Accounting Vol 1*, preface and attribution box: https://openstax.org/books/principles-financial-accounting/pages/preface
5. OpenStax, *Principles of Finance*, current preface: https://openstax.org/books/principles-finance/pages/preface
6. Wayback Machine, *Principles of Finance* preface, 2023-02-05: http://web.archive.org/web/20230205141320/https://openstax.org/books/principles-finance/pages/preface
7. GitHub openstax/osbooks-principles-finance. Licence change commit: https://github.com/openstax/osbooks-principles-finance/commit/c802474325f10146c2ba1ca9af727b7940c19772 ; last CC BY tree: https://github.com/openstax/osbooks-principles-finance/tree/3b7fc65c527ef51dbee24689691f19947fb72fb2
8. GitHub openstax/osbooks-introductory-statistics-bundle. Licence change commit: https://github.com/openstax/osbooks-introductory-statistics-bundle/commit/592cff1f07c4fda4800180503d540158f7f48638 ; last CC BY tree: https://github.com/openstax/osbooks-introductory-statistics-bundle/tree/50ec91749080bb040b57bb40c34337cacc994cba
9. GitHub openstax/osbooks-principles-accounting-bundle, LICENSE history: https://github.com/openstax/osbooks-principles-accounting-bundle/commits/main/LICENSE
10. OpenStax, *Statistics* preface: https://openstax.org/books/statistics/pages/preface ; repo (LICENSE CC BY 4.0): https://github.com/openstax/osbooks-statistics
11. OpenStax, *Introductory Statistics* (1e) preface: https://openstax.org/books/introductory-statistics/pages/preface
12. OpenStax, *Introductory Statistics 2e* preface: https://openstax.org/books/introductory-statistics-2e/pages/preface
13. OpenStax Terms of Use: https://openstax.org/tos
14. Creative Commons, Attribution 4.0 legal code: https://creativecommons.org/licenses/by/4.0/legalcode.en
15. Creative Commons, Attribution-ShareAlike 4.0 legal code: https://creativecommons.org/licenses/by-sa/4.0/legalcode.en
16. Creative Commons, Attribution-NonCommercial-ShareAlike 4.0 legal code: https://creativecommons.org/licenses/by-nc-sa/4.0/legalcode.en
17. Creative Commons FAQ: https://creativecommons.org/faq/
18. Creative Commons wiki, Recommended practices for attribution: https://wiki.creativecommons.org/wiki/Recommended_practices_for_attribution
19. Creative Commons, Using CC-licensed works for AI training: https://creativecommons.org/using-cc-licensed-works-for-ai-training/
20. Hermanson, Edwards, Maher, *Accounting Principles: A Business Perspective*, First Global Text Edition Vol 1 (PDF): https://openlibrary-repo.ecampusontario.ca/jspui/bitstream/123456789/425/1/Accounting%20Principles%20A%20Business%20Perspective.pdf
21. Textbook Equity reprint, *Accounting Principles: A Business Perspective, Managerial Accounting* (licence page, CC-BY-NC-SA): https://resources.saylor.org/wwwresources/archived/site/wp-content/uploads/2012/09/TBQ_PA_Accounting_managerial.pdf
22. Jonick, *Principles of Financial Accounting*, University of North Georgia Press (PDF, licence on p. 2): https://web.ung.edu/media/university-press/Principles-of-Financial-Accounting.pdf
23. SEC, Privacy Information, "Website Dissemination": https://www.sec.gov/about/privacy-information
24. SEC, *Beginners' Guide to Financial Statements*: https://www.sec.gov/about/reports-publications/beginners-guide-financial-statements
25. Investor.gov, About Us: https://www.investor.gov/about-us ; Introduction to Investing: https://www.investor.gov/introduction-investing
26. CFPB, Website privacy policy and legal notices: https://www.consumerfinance.gov/privacy/website-privacy-policy
27. Federal Reserve Board, Disclaimer (Copyright/trademark): https://www.federalreserve.gov/disclaimer.htm
28. USA.gov, Copyright and federal government materials: https://www.usa.gov/government-copyright
29. GPO, Copyright and use policies of GovInfo content (quotes 17 U.S.C. § 105): https://ask.gpo.gov/s/article/What-are-the-copyright-and-use-policies-of-govinfo-content
30. FDIC, Money Smart for Small Business: https://www.fdic.gov/resources/consumers/money-smart/money-smart-for-small-business/index.html ; FDIC Archive, Content and Copyright: https://archive.fdic.gov/Content%20and%20Copyright
31. *Online Statistics Education*: https://onlinestatbook.com/
32. OpenIntro, License: https://www.openintro.org/license ; repo LICENSE: https://github.com/OpenIntroStat/openintro-statistics
33. Seeing Theory, README "Copyright and License": https://github.com/seeingtheory/Seeing-Theory
34. Robison, Hanson, Black, *Financial Management for Small Businesses* (MSU): https://openbooks.lib.msu.edu/financialmanagement1ed
35. Carr, *Principles of Financial Management* (Business LibreTexts): https://biz.libretexts.org/Courses/Aurora_University/Principles_of_Financial_Management
36. Boundless *Finance* (Lumen), "Introducing Finance", Licenses and Attributions: https://courses.lumenlearning.com/boundless-finance/chapter/introducing-finance
37. Wikipedia:Copyrights: https://en.wikipedia.org/wiki/Wikipedia:Copyrights
38. Khan Academy Terms of Service, §8.3–8.6: https://www.khanacademy.org/about/tos
39. MIT OpenCourseWare, Privacy and Terms of Use: https://ocw.mit.edu/pages/privacy-and-terms-of-use/
40. Open Yale Courses, Terms of Use: https://oyc.yale.edu/terms
41. Saylor, *Financial Accounting* licensing page: https://saylordotorg.github.io/text_financial-accounting/s00-license.html ; Saylor Academy Licensing Information: https://www.saylor.org/open/licensing-information ; Open Textbook Library, *Managerial Accounting*: https://open.umn.edu/opentextbooks/textbooks/137
42. Open Textbook Library, *Introduction to Financial Accounting* (Lyryx): https://open.umn.edu/opentextbooks/textbooks/introduction-to-financial-accounting
43. Open Touro, *Introduction to Financial Analysis* (current CC BY-NC): https://touro.pressbooks.pub/introductiontofinancialanalysis ; 2022 PDF (CC BY 4.0): https://touroscholar.touro.edu/cgi/viewcontent.cgi?article=1001&context=opentextbooks ; *Corporate Finance* (CC BY-NC): https://touro.pressbooks.pub/corporatefinance/ ; Open Textbook Library listing (still CC BY): https://open.umn.edu/opentextbooks/textbooks/introduction-to-financial-analysis
44. Open Textbook Library, *Principles of Finance 2e* listing: https://open.umn.edu/opentextbooks/textbooks/principles-of-finance
45. Deakin, *Fundamentals of Finance* (CC BY-NC): https://oercollective.caul.edu.au/fundamental-finance/open/download?type=print_pdf ; Deakin, *Business Finance* (CC BY-NC): https://open.umn.edu/opentextbooks/textbooks/1816 ; Embry-Riddle, *Corporate Finance* (CC BY-NC-ND): https://commons.erau.edu/cgi/viewcontent.cgi?article=1068&context=oer-main ; CUNY, *Principles of Financial Management* (CC BY-NC): https://academicworks.cuny.edu/cgi/viewcontent.cgi?article=1100&context=kb_oers ; LibreTexts, *Business Finance Essentials* detailed licensing: https://batch.libretexts.org/print/Letter/Finished/biz-108434/Full.pdf
46. FINRA, Terms of Use: https://www.finra.org/terms-of-use ; Investor Insights Reprint Policy: https://www.finra.org/investors/investor-alert-reprint-policy
47. FRED, Legal notices and terms: https://fred.stlouisfed.org/legal/terms ; St. Louis Fed, Legal notices: https://www.stlouisfed.org/about-us/legal-information
48. LibreTexts, License Compatibility: https://commons.libretexts.org/insight/license-compatibility ; Terms & Conditions: https://libretexts.org/terms-conditions
49. Open Textbook Library, *Accounting Principles: A Business Perspective* listing and reviews: https://open.umn.edu/opentextbooks/textbooks/accounting-principles-a-business-perspective
50. Saylor BUS103 edition of Hermanson et al. (notes its 1998 Irwin/McGraw-Hill origin and CC licence): https://resources.saylor.org/BUS/BUS103/Textbook/AccountingPrinciples.pdf
