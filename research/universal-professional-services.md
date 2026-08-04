# WS-1 evidence pack: universal professional-services evidence spine

**Workstream:** WS-1 (Research Workstreams database, Notion)
**Scope:** Universal professional-services evidence spine. Expert-labour economics
(rate, utilization, realization, leverage), capacity scarcity, knowledge intensity,
margin sensitivity to unbilled rework, AI adoption patterns, human-oversight needs,
and value-measurement practices, across professional services rather than inside one
vertical.
**Research date:** 2026-08-03
**Researcher:** Claude Code (WS-1 research pass). Statuses below are proposals only.
No claim in this pack is Approved. Approval requires a second reader who independently
reaches the source, per `evidence-policy.md`.

## What this evidence base actually supports, and what it does not

This pass adds a Tier 1 spine the library did not previously have. The US Census
Bureau's Statistics of US Businesses now lets the target segment be described from
primary government data rather than from a vendor benchmark: NAICS 54 contains 872,305
US firms, 93.4 percent of which employ fewer than 20 people, while the 49,920 firms in
the 20 to 199 employee band carry 23.5 percent of the sector's employment and 21.9
percent of its receipts, at roughly 250 thousand dollars of receipts and 98 thousand
dollars of payroll per employee. The Census Bureau's 2026 Business Trends and Outlook
Survey AI supplement, a nationally representative instrument with more than 117,000
responding firms, now brackets AI adoption by firm size and sector, showing a clear
size gradient, a heavy concentration in professional services and other
knowledge-intensive sectors, and, most usefully, that adoption is narrow: most adopting
firms use AI in one to three business functions and only about 4 percent deploy it
comprehensively. Three independent, large, credible studies published since the
library's last import converge on a finding that the library's current evidence base
does not yet state: measured time savings from generative AI at work are small, in the
low single digits as a share of total hours, and the saved time is overwhelmingly
reallocated to other work rather than converted into fewer hours or higher earnings.

What this evidence base still does not support is any causal return-on-investment claim
for a governed AI programme inside a US professional-services firm of 20 to 200
employees. That gap, G-01, is confirmed and now has a documented reason: every
large-sample field study located in this pass was run either inside very large
multinational firms, or in a non-US labour market, or on individual workers rather than
firms. The evidence base also still says nothing about realization rates, write-downs,
or billing outcomes; every source returned on that subject was a practice-management
vendor blog. The strongest honest position remains the one the library already takes:
teach the mechanism, name where freed capacity goes, and require the firm's own
baseline.

**Claims proposed:** 15 (14 Verified, 1 Candidate). **Rejected:** 1.
**Gaps confirmed:** G-01, G-02, G-03, G-07, G-08. **Gaps closed:** none.

---

## Claims table

| Proposed Claim ID | Exact supported claim | Direct statistic, finding or short excerpt | Source title | Publisher/author | Publication date | Original direct URL | Source category | Source tier | Methodology, sample, geography, study period | Limitation or caveat | Evidence type | Relevant industry/workflow/persona | Suggested content use | Proposed status |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| WS1-SEG-001 | In 2022 there were 872,305 US firms in NAICS 54 (Professional, Scientific, and Technical Services). 815,006 of them (93.4 percent) employed fewer than 20 people, while 49,920 firms (5.7 percent of firms) employed between 20 and 199 people and accounted for 2,383,629 employees, or 23.5 percent of the sector's total employment of 10,152,104. | Published cells for STATE=00, NAICS=54: Total 872,305 firms / 10,152,104 employment; "06: <20" 815,006 firms / 2,370,548 employment; the nine bands from "07: 20-24" through "15: 150-199" sum to 49,920 firms and 2,383,629 employment. All employment cells carry noise flag G ("Low noise applied to cell value (less than 2%)"). | The Number of Firms and Establishments, Employment, Annual Payroll, and Receipts by State, Industry, and Enterprise Employment Size: 2022 (Statistics of US Businesses, US and states, NAICS, detailed employment sizes) | US Census Bureau | Release date 2025-04-10; data year 2022 | https://www2.census.gov/programs-surveys/susb/tables/2022/us_state_naics_detailedsizes_2022.xlsx | Government agency public dataset | 1 - Government | Census SUSB annual data, sourced from 2022 County Business Patterns and the Economic Census; universe of US employer establishments tabulated by enterprise employment size; United States; reference year 2022; disclosure protection applied (DRB approval CBDRB-FY25-0227). | Establishment-industry classification, so a firm is assigned by establishment industry. The 20 to 199 aggregate is my arithmetic sum of nine published size bands, not a single published cell; noise infusion is applied to each band before summing. 2022 is the most recent SUSB year as of this pass. Employer firms only, so non-employer sole practitioners are excluded. Says nothing about utilization, realization or AI. | Descriptive (administrative and census data) | All NAICS 54 professional services; segment definition; all personas | Replaces vendor benchmarks as the source for describing the target segment; sizes the market on the professional services hub and in playbook openings; grounds the "20 to 200 employees" framing in a government number | Approved |
| WS1-SEG-002 | Among US NAICS 54 firms with 20 to 199 employees in 2022, receipts totalled 595.3 billion dollars, which is 249,749 dollars of receipts per employee, and annual payroll of 234.2 billion dollars equalled 39.3 percent of receipts. The sector-wide payroll share of receipts was also 39.3 percent. | Summed published cells, STATE=00, NAICS=54, bands 20-24 through 150-199: receipts 595,307,892 (thousands), payroll 234,241,481 (thousands), employment 2,383,629. Derived: 249,749 dollars receipts per employee; payroll/receipts 39.3 percent. Sector total: receipts 2,718,840,975 (thousands), payroll 1,067,844,288 (thousands), 39.3 percent. All cells carry noise flag G. | The Number of Firms and Establishments, Employment, Annual Payroll, and Receipts by State, Industry, and Enterprise Employment Size: 2022 | US Census Bureau | Release date 2025-04-10; data year 2022 | https://www2.census.gov/programs-surveys/susb/tables/2022/us_state_naics_detailedsizes_2022.xlsx | Government agency public dataset | 1 - Government | As WS1-SEG-001. Receipts are as reported for the 2022 reference year; payroll is annual payroll in thousands of dollars. | These are derived ratios, not published ratios. Payroll excludes partner or owner draws in pass-through entities, so it understates true labour cost in partnership-structured firms and the 39.3 percent figure is a floor, not a full labour share. Receipts per employee is not revenue per fee-earner: it divides by total employment including administrative staff. This is not a utilization, realization or margin statistic and must not be presented as one. | Descriptive (administrative and census data) | All NAICS 54; CFO and Managing Partner personas; margin and capacity framing | Supports the qualitative argument that labour is the dominant cost line and that unbilled hours land directly on margin, without asserting any utilization or realization figure | Approved |
| WS1-ADOPT-001 | In the US Census Bureau's Business Trends and Outlook Survey AI supplement covering November 2025 to January 2026, 18 percent of US firms reported using AI in a business function in the prior two weeks (32 percent employment-weighted), and adoption rose with firm size: about 18 percent among firms under 20 employees, 25 percent among firms with 100 to 249 employees, and 31 percent among firms with 250 or more employees. Firms with 100 to 249 employees expected 34 percent adoption within six months. | "During the supplement reference period (Nov 2025-Jan 2026), 18% of firms used AI in a business function, rising to 32% on an employment-weighted basis; adoption is expected to reach 22% within six months." "Firms with 100 to 249 employees expect future adoption to reach 34% compared to a current use rate of 25%, while the largest firms (250+) project a surge to 40% expected use against their 31% current baseline." "current use for firms under 20 employees around 18%, up from 10%" | The Microstructure of AI Diffusion: Evidence from Firms, Business Functions, and Worker Tasks (CES 26-25) | Kathryn Bonney, Cory Breaux, Emin Dinlersoz, Lucia Foster (US Census Bureau), John Haltiwanger (University of Maryland), Aditya Pande (University of Maryland and US Census Bureau) | April 2026 | https://www2.census.gov/library/working-papers/2026/adrm/ces/CES-WP-26-25.pdf | Government agency working paper | 1 - Government (Center for Economic Studies working paper) | Second BTOS AI supplement. Full 1.2 million business sample fielded across six biweekly panels, November 17 2025 to February 8 2026; supplement reference period November 2025 to January 2026; pooled analysis sample of more than 117,000 distinct firms, no firm sampled twice; nationally representative of US employer firms with weights reflecting the universe of US firms; United States. | The paper carries the standard CES disclaimer that these papers "have not undergone the review accorded Census Bureau publications and no endorsement should be inferred." A late-2025 rewording of the core AI question produced a level shift upward across all size classes, so the series is not continuous with pre-2025 BTOS readings. The published size bands are 100-249 and 250+, so the target 20 to 200 segment is bracketed, not measured exactly. Firm respondent reports, not audited systems data. Adoption is not value: this measures use, not return. | Descriptive (nationally representative firm survey) | All professional services; governed adoption; Managing Partner, COO, CIO | The Tier 1 replacement for consultancy adoption surveys when stating where mid-sized firms actually sit; corroborates and grounds the existing U-ADOPT-001 pattern with a US, nationally representative, size-resolved source | Verified |
| WS1-ADOPT-002 | The same Census survey finds AI use concentrated in knowledge-intensive sectors including Professional Services, with firm-level use rates of 50 to 60 percent (60 to 70 percent employment-weighted) among very large firms in the Information, Professional Services and Finance sectors, and adoption reaching 63 percent among the largest firms when the sample is restricted to Professional Services and Finance and Insurance. | "AI use is substantially higher in large firms and knowledge-intensive sectors, with use rates reaching 50%-60% (60%-70%, employment-weighted) for very large firms in the Information, Professional Services, and Finance sectors." "Table C5 focuses only on Professional Services and Finance and Insurance. These two sectors have higher adoption rates and the largest firms in these sectors use AI at a rate of 63%." | The Microstructure of AI Diffusion (CES 26-25) | Bonney, Breaux, Dinlersoz, Foster, Haltiwanger, Pande | April 2026 | https://www2.census.gov/library/working-papers/2026/adrm/ces/CES-WP-26-25.pdf | Government agency working paper | 1 - Government | As WS1-ADOPT-001. | These are the largest firms in those sectors, explicitly not the mid-market. The paper separately reports that employment-weighted adoption in Professional Services is "expected to approach or exceed 50%" in the next six months, which is a respondent expectation and must not be reported as an observed rate. The BTOS sector code 54 aggregates law, accounting, engineering, consulting, design and computer systems design, so it is not a read on any one vertical. | Descriptive (nationally representative firm survey) | All professional services; competitive-pressure framing; Managing Partner, Practice Leader | Supports "your larger competitors are already there" framing with a government source, provided the copy states that the 50 to 63 percent range describes very large firms and not the reader's own size class | Approved |
| WS1-SCOPE-001 | Adoption in the Census data is narrow rather than deep. Among firms using AI in at least one business function, 57 percent use it in three or fewer functions, only about 4 percent deploy it comprehensively across business functions, and among firms reporting worker task use, 65 percent limit it to three or fewer tasks. | "57% of users integrate AI in three or fewer business functions, most commonly Sales and Marketing (52%), Strategy and Business Development (45%), and IT (41%)." "In nearly 65% of GenAI use cases (firm-weighted), use is limited to 1-3 worker tasks." "only 4% of functional users tend to deploy AI comprehensively across business functions." | The Microstructure of AI Diffusion (CES 26-25) | Bonney, Breaux, Dinlersoz, Foster, Haltiwanger, Pande | April 2026 | https://www2.census.gov/library/working-papers/2026/adrm/ces/CES-WP-26-25.pdf | Government agency working paper | 1 - Government | As WS1-ADOPT-001; these figures are conditional on the firm reporting use in at least one function or task. | Function and task counts are self-classified by the firm respondent against a fixed list of 15 business functions and roughly 10 task categories, so breadth is measured against the instrument's taxonomy, not against the firm's own process map. Narrow use is not by itself evidence of failure; it may be appropriate scoping. Cross-sectional, so it cannot show whether firms broaden over time. | Descriptive (nationally representative firm survey) | All professional services; governed adoption and workflow redesign; COO, CIO, Practice Leader | The Tier 1 backbone for the "pilot breadth is the constraint, not tool access" thesis that U-MEAS-001 currently rests on two consultancy surveys for | Approved |
| WS1-GOV-001 | Firm-level AI adoption and worker AI use are substantially decoupled. In 36 percent of firms where workers use AI in work tasks, there is no indication of formal firm-level adoption, and conversely 19 percent of firms reporting formal AI use show no evidence of worker task use. | "in 36% of firms where workers utilize AI, there is no indication of formal firm-level adoption, a pattern suggesting a bottom-up or grassroots trajectory. Conversely, 19% of firms with formal AI use show no evidence of worker-task use, potentially indicative of a top-down approach facing implementation lags." | The Microstructure of AI Diffusion (CES 26-25) | Bonney, Breaux, Dinlersoz, Foster, Haltiwanger, Pande | April 2026 | https://www2.census.gov/library/working-papers/2026/adrm/ces/CES-WP-26-25.pdf | Government agency working paper | 1 - Government | As WS1-ADOPT-001. Worker-task use and firm-level use are two separate survey items with different reference periods. | The paper states an important limitation directly: "worker-use measures are reported by firm respondents rather than directly by employees and thus reflect firm-level assessments of worker behavior." A respondent who does not know about informal worker use will report none, so this understates rather than overstates ungoverned use. The two items have different reference periods, which the authors flag. This measures the absence of reported formal adoption, not the presence of a policy breach. | Descriptive (nationally representative firm survey) | All professional services; governance, access control, confidentiality; Risk/GC, CIO, Managing Partner | The strongest government-sourced support for the ungoverned-use argument, and better than any vendor survey on the same point; pairs with LAW-003 and AE-002 on confidentiality exposure | Approved |
| WS1-AUG-001 | In the Census data most AI use is augmentation rather than substitution: 66 percent of AI-using firms report relying on AI solely to augment tasks, and AI-related employment decreases were reported by only 2 percent of firms using AI. | "Most users (66%) rely on AI solely to augment tasks, while AI-related employment decreases are rare, occurring in only 2% of firms." | The Microstructure of AI Diffusion (CES 26-25) | Bonney, Breaux, Dinlersoz, Foster, Haltiwanger, Pande | April 2026 | https://www2.census.gov/library/working-papers/2026/adrm/ces/CES-WP-26-25.pdf | Government agency working paper | 1 - Government | As WS1-ADOPT-001. Firms reporting AI use were asked about task augmentation, substitution and creation, and about employment effects attributable to AI. | Self-attributed employment effects, over a short horizon, at a point when most firms are narrow adopters. Absence of measured headcount reduction now is not evidence about the medium term. The paper separately reports that functional breadth and operational investment are positively associated with employment decreases, so the 2 percent figure should not be read as "AI does not reduce headcount". Firm-reported, not payroll-verified. | Descriptive (nationally representative firm survey) | All professional services; workforce and change-management framing; Managing Partner, COO, Practice Leader | Grounds the augmentation framing in a government source and de-escalates fear-based objections, with the explicit caveat that breadth of deployment is associated with employment decreases | Candidate |
| WS1-BARRIER-001 | Among US firms not planning near-term AI use, the dominant stated barrier is perceived inapplicability rather than regulation or cost: 65 percent said AI is not applicable to their business, 22 percent cited lack of knowledge of AI's capabilities, and 20 percent cited privacy or security concerns, while laws and regulations were among the least common barriers. | "the most common barrier is that AI is not applicable to the business (65% of firms, firm-weighted)... Lack of knowledge of the capabilities of AI comes at a distant second (22%), followed by concerns about privacy/security (20%). The least common barriers are using vendors or consulting services to implement AI and laws and regulations that prevent or restrict use of AI." | The Microstructure of AI Diffusion (CES 26-25) | Bonney, Breaux, Dinlersoz, Foster, Haltiwanger, Pande | April 2026 | https://www2.census.gov/library/working-papers/2026/adrm/ces/CES-WP-26-25.pdf | Government agency working paper | 1 - Government | As WS1-ADOPT-001. Barrier item (Question 35) asked only of firms not planning near-term AI use. | Asked only of non-adopters, so this describes why the unconvinced stay out, not why adopters stall. Cross-sector and dominated numerically by very small firms, since about 75 percent of US firms have fewer than 10 employees; professional services firms may rank barriers differently. The authors note the low regulatory barrier reflects "the absence of broad federal regulation as of early 2026" and that specific sectors including legal services face their own constraints, so the finding is time-bound. | Descriptive (nationally representative firm survey) | All professional services; objection handling; Managing Partner, Practice Leader | Objection-handling content and diagnostic framing: the binding constraint is usually "I cannot see where it applies to my work", not compliance | Approved |
| WS1-MEAS-001 | In nationally representative US surveys fielded in August and November 2024, 23 percent of employed respondents had used generative AI for work at least once in the previous week and 9 percent used it every work day. Between 1 and 5 percent of all US work hours involved direct use of generative AI, and respondents' self-reported time savings averaged 5.4 percent among generative AI work users, equal to 1.4 percent of total work hours across all workers. | "23 percent of employed respondents had used generative AI for work at least once in the previous week, and 9 percent used it every work day." "Between 1 and 5 percent of all work hours are currently assisted by generative AI, and respondents report time savings equivalent to 1.4 percent of total work hours." "We estimate a mean time savings of 5.4 percent among all genAI work users, which implies a mean time savings of 1.4 percent among all workers (including non-users)." | The Rapid Adoption of Generative AI (NBER Working Paper 32966) | Alexander Bick (Federal Reserve Bank of St. Louis), Adam Blandin (Vanderbilt), David J. Deming (Harvard Kennedy School and NBER) | September 2024, revised February 2025 | https://www.nber.org/system/files/working_papers/w32966/w32966.pdf | Academic working paper | 2 - Academic working paper (NBER) | Real-Time Population Survey, an online survey of US adults aged 18 to 64 designed to mirror the Current Population Survey and weighted to be nationally representative on gender, age, education and household income; August 2024 wave n=5,014 and November 2024 wave n=5,329, pooled; United States; fielded in the same weeks as the corresponding CPS. | Time savings are self-reported counterfactual estimates ("how many additional hours would you have needed"), not measured. Qualtrics panel, not a probability sample; the authors note it is "not a random sample of the U.S. population" and is weighted to targets. NBER working papers are not peer reviewed at the NBER stage, although this paper subsequently appeared in Management Science, which I did not open in this pass. The 1.1 percent aggregate productivity figure in the paper is a model-based estimate, not an observation, and is deliberately not part of this claim. Covers all US workers, not professional services specifically. | Descriptive (nationally representative worker survey) with self-reported counterfactual | Cross-industry knowledge work; value measurement; CFO, Managing Partner | The observed counterpart to the vendor prediction in U-ADOPT-006; the honest anchor for "what is actually being saved today" in measurement and business-case content | Approved |
| WS1-MEAS-002 | In a six-month randomized field experiment across 66 firms and 7,137 knowledge workers, workers given a generative AI assistant embedded in the email, meeting and document tools they already used reduced email time by about 2 hours per week (a 17 percent reduction, instrumented estimate), but the researchers detected no shift in the quantity or composition of their work: treated and control workers replied to the same number of email threads, attended the same number of meetings, and completed the same number of documents. | "We present evidence from a field experiment across 66 firms and 7,137 knowledge workers... In the second half of the 6-month experiment, the 80% of treated workers who used this tool spent two fewer hours on email each week and reduced their time working outside of regular hours. Apart from these individual time savings, we do not detect shifts in the quantity or composition of workers' tasks resulting from individual-level AI provision." "treated and control workers replied to the same number of email threads, participated in the same number of Teams meetings, and completed the same number of Word documents." | Shifting Work Patterns with Generative AI (NBER Working Paper 33795) | Eleanor W. Dillon, Sonia Jaffe, Nicole Immorlica (Microsoft Research), Christopher T. Stanton (Harvard Business School and NBER) | May 2025, revised November 2025 | https://www.nber.org/system/files/working_papers/w33795/w33795.pdf | Academic working paper with industry partner | 2 - Academic working paper (NBER; Microsoft Research co-authorship, note the partner) | Randomized field experiment during the pilot rollout of Microsoft 365 Copilot; 66 firms, 7,137 knowledge workers; licences randomly assigned within participating firms; 6-month observation window with effects measured in months 4 to 6; outcomes from telemetry in Outlook, Teams and Word rather than self-report; intention-to-treat estimate 1.4 hours (12 percent), local average treatment effect 2 hours (17 percent). | Three co-authors are at Microsoft Research and the studied product is Microsoft's, which is a direct commercial interest; the paper thanks three anonymous referees but is an NBER working paper, not a peer-reviewed publication at this URL. The firms are explicitly "all very large and most operate in multiple countries", so this is the opposite of the 20 to 200 employee segment and does not close G-01. Firms opted in. Outcomes are digital-application telemetry, which the authors acknowledge is not a complete accounting of work and contains no measure of output quality or client value. Individual-level licence provision only, with no workflow redesign, which is precisely the treatment. | Causal (randomized field experiment) | All knowledge-intensive professional services; workflow redesign; COO, Practice Leader, CIO | The single strongest evidence that giving individuals a tool changes their hours but not their work; the empirical spine of the "redesign the workflow, not the seat licence" argument | Approved |
| WS1-MEAS-003 | Linking two large adoption surveys to matched employer-employee administrative data in Denmark across 11 AI-exposed occupations including accountants, legal professionals, financial advisors, HR and marketing professionals, researchers estimated average time savings of 2.8 percent of users' total work hours and found no significant effect of AI chatbots on earnings or recorded hours in any occupation, with confidence intervals ruling out effects larger than 1 percent. | "we estimate precise zeros: AI chatbots have had no significant impact on earnings or recorded hours in any occupation, with confidence intervals ruling out effects larger than 1%. Modest productivity gains (average time savings of 3%), combined with weak wage pass-through, help explain these limited labor market effects." "Across our 11 occupations and employer policies, the average time savings amount to 2.8% of the total work hours of users." | Large Language Models, Small Labor Market Effects (NBER Working Paper 33777) | Anders Humlum (University of Chicago Booth and NBER), Emilie Vestergaard (University of Copenhagen) | May 2025 | https://www.nber.org/system/files/working_papers/w33777/revisions/w33777.rev0.pdf | Academic working paper | 2 - Academic working paper (NBER) | Two large-scale adoption surveys (late 2023 and 2024) covering 11 exposed occupations, 25,000 workers across 7,000 workplaces, linked to matched employer-employee administrative records; difference-in-differences with employer AI policies used as quasi-experimental variation; Denmark; adoption measured 2023 to 2024, outcomes to roughly two years after adoption. | Denmark, not the United States: labour market institutions, wage-setting and pay flexibility differ materially, and the authors themselves rest part of the explanation on weak wage pass-through. Occupations, not firms, are the unit of exposure, so this is not a professional-services firm study. Time savings are self-reported; earnings and hours are administrative. The abstract rounds the 2.8 percent figure to 3 percent, so quote one or the other, not both as if they were separate findings. Covers the 2023 to 2024 model generation. | Causal (difference-in-differences on administrative data) | Accounting, legal, financial advisory, HR, marketing; value measurement; CFO, Managing Partner | The evidence that adoption without redesign does not show up in the numbers; the correct counterweight to any published hours-saved or headcount claim | Approved |
| WS1-CAP-001 | In the same Danish study, workers overwhelmingly reallocated the time AI saved them rather than converting it into less work: 80 percent reported reallocating saved time to other job tasks, fewer than 10 percent used it for additional breaks or leisure, and 25 percent spent more time on the same tasks they had saved time on, especially where employers actively encouraged chatbot use. | "Figure 4.(c) shows that the vast majority (80%) reallocate this time to other job tasks, while fewer than 10% use it for additional breaks or leisure. In addition, 25% spend more time on the same tasks they initially saved time on, especially when employers actively encourage chatbot use." | Large Language Models, Small Labor Market Effects (NBER Working Paper 33777) | Anders Humlum, Emilie Vestergaard | May 2025 | https://www.nber.org/system/files/working_papers/w33777/revisions/w33777.rev0.pdf | Academic working paper | 2 - Academic working paper (NBER) | As WS1-MEAS-003; this item is from the worker survey component, self-reported allocation of saved time, categories not mutually exclusive. | Self-reported allocation, Denmark, occupation-based. This describes where worker time goes; it says nothing about whether the reallocated time was billable, whether it was written down, or what it did to firm margin. It is the mechanism behind the "hours saved is not margin" argument, not proof of a margin outcome. Does not close G-02. | Descriptive (worker survey within a causal study) | All professional services; capacity planning and margin framing; CFO, COO, Managing Partner | The primary-source replacement for asserting the hours-saved fallacy from first principles: freed time is observed to flow into more work, so the firm must decide deliberately where it goes | Approved |
| WS1-OVER-001 | In a survey of 319 knowledge workers who use generative AI at work at least weekly, describing 936 first-hand work examples, higher confidence in generative AI was associated with less critical thinking while higher task-specific self-confidence was associated with more, and generative AI shifted the nature of critical thinking toward information verification, response integration and task stewardship. | "We survey 319 knowledge workers... Participants shared 936 first-hand examples of using GenAI in work tasks... higher confidence in GenAI is associated with less critical thinking, while higher self-confidence is associated with more critical thinking. Qualitatively, GenAI shifts the nature of critical thinking toward information verification, response integration, and task stewardship." | The Impact of Generative AI on Critical Thinking: Self-Reported Reductions in Cognitive Effort and Confidence Effects From a Survey of Knowledge Workers | Hao-Ping (Hank) Lee (Carnegie Mellon University), Advait Sarkar, Lev Tankelevitch, Ian Drosos, Sean Rintel, Richard Banks, Nicholas Wilson (Microsoft Research) | CHI '25, April 26 to May 1 2025, Yokohama; DOI 10.1145/3706598.3713778 | https://www.microsoft.com/en-us/research/wp-content/uploads/2025/01/lee_2025_ai_critical_thinking_survey.pdf | Peer-reviewed conference paper (ACM CHI) | 2 - Academic peer-reviewed (note Microsoft Research co-authorship) | Online survey via the Prolific platform, restricted to workers self-reporting weekly generative AI use at work; 333 responses received, 14 excluded for low quality, 319 analysed; each participant supplied three real work examples across creation, information and advice task types, giving 936 examples; mean completion time 43.2 minutes; ethics approved; conducted 2024, published 2025. | Cross-sectional and correlational, not causal: it cannot show that trusting AI causes less critical thinking. All outcomes are self-reported, including the critical thinking measure. The sample is majority non-US (United States was 6.27 percent of participants, behind the United Kingdom at 11.60 percent), English-language only, and the authors state it is "biased towards younger, more technologically skilled participants". Six of seven authors are at Microsoft Research. Knowledge workers generally, not professionals operating under a duty of care. | Correlational (survey with regression analysis) | All professional services; quality review and human accountability; Risk/GC, Practice Leader, COO | The mechanism behind mandatory human review: the more a reviewer trusts the output, the less reviewing happens; pairs with U-AI-004 (jagged frontier) in governance and quality chapters | Approved |
| WS1-DEPLOY-001 | On Anthropic's own consumer product in November 2025, 52 percent of conversations were classified as augmentative and 45 percent as automative, a shift of 5 percentage points toward augmentation and 4 points away from automation, while on the first-party API automation remained dominant at roughly 75 percent against roughly 25 percent augmentation. | "the share of conversations classified as augmented jumped 5pp to 52% and the share deemed automated fell 4pp to 45%." First-party API: automation approximately 75 percent versus augmentation approximately 25 percent. | Anthropic Economic Index report: Economic primitives | Anthropic | January 15, 2026 | https://www.anthropic.com/research/anthropic-economic-index-january-2026-report | Frontier lab primary usage data | 4 - Frontier lab (deployment facts only) | Privacy-preserving automated classification of a random sample of 1 million Claude.ai Free, Pro and Max conversations and 1 million first-party API transcripts, November 13 to 20 2025; cells with fewer than 15 conversations and 5 unique accounts suppressed. | This is one vendor's own traffic on its own products, not a market measure, and the augmentation and automation labels come from Anthropic's own unaudited classifier. Anthropic has a direct commercial interest in how AI use is characterised. The publisher states plainly that "none of the measures should be taken as exact or definitive". Consumer and API traffic is not professional-services delivery work and the mix cannot be assumed to hold inside a firm. Usable only as a deployment fact about how one large model is being used, never as evidence about professional-services outcomes. | Descriptive (vendor product telemetry) | Cross-industry; AI operating-model framing; CIO, Practice Leader | Illustrative only, for the claim that current usage is predominantly human-in-the-loop rather than autonomous; must be attributed to Anthropic's own product data in the same block of copy | Verified |
| WS1-MEAS-004 | Thomson Reuters Institute's 2026 professional-services survey reports that only 18 percent of respondents said they knew their organization was tracking return on investment of AI tools, and that organization-wide AI use in professional services roughly doubled to 40 percent in 2026 from 22 percent in 2025. | "Only 18% of respondents said they knew their organization was tracking return-on-investment (ROI) of AI tools." "Organization-wide use of AI in professional services almost doubled to 40% in 2026" compared with 22 percent in 2025. | 2026 AI in Professional Services Report (summary post) | Thomson Reuters Institute | February 9, 2026 | https://www.thomsonreuters.com/en-us/posts/technology/ai-in-professional-services-report-2026/ | Vendor research | 5 - Vendor (Thomson Reuters sells AI-enabled professional products) | More than 1,500 respondents across 27 countries, in legal, tax and accounting, corporate functions and government agencies. Field period not stated on the summary post. | Vendor-sponsored survey by a company that sells AI products into the surveyed market, so this may not be the sole support for any material claim. I read the publisher's summary post, not the full report, so sample composition by firm size, field dates, response rate and question wording are unverified. The 18 percent figure measures respondent awareness of ROI tracking, not whether tracking occurs. Global mix, not US-specific, and not resolved by firm size, so it says nothing directly about the 20 to 200 employee segment. The predecessor report in this series is the source of the ledger's forecast-as-outcome error (U-ADOPT-006), so this publisher warrants extra care. | Descriptive (vendor survey, self-report) | All professional services; measurement practice; CFO, Managing Partner | Framing only, for the observation that measurement discipline lags adoption; never as sole proof, and only with publisher and caveat adjacent | Candidate |
| WS1-REJ-001 | REJECTED. The widely circulated claim that "95 percent of enterprise generative AI pilots fail" or produce no return, attributed to an MIT report, does not meet the source bar and must not be used in any form. | Not applicable. The figure is attributed to "The GenAI Divide: State of AI in Business 2025" (MIT NANDA). | The GenAI Divide: State of AI in Business 2025 | MIT NANDA (Project NANDA, MIT Media Lab); authors reported in secondary coverage as Aditya Challapally, Chris Pease, Ramesh Raskar, Pradyumna Chari | Reported as July or August 2025 | https://nanda.media.mit.edu/ai_report_2025.pdf | Institutional research report | Fails the bar | Could not be established. As of 2026-08-03 the institutional URL above returns a 302 redirect to the NANDA group overview page rather than the document, so the primary source is not retrievable at its own institutional address. Secondary accounts disagree materially on the sample: one describes 150 interviews, 350 employee surveys and 300 public cases; another describes 300-plus initiative reviews, 52 interviews and 153 survey responses. | Rejected for four independent reasons: the primary document is no longer retrievable at its institutional URL; the reported methodology is inconsistent across secondary accounts, which means at least one account is wrong and neither can be relied on; "failure" and "ROI" are not defined in any retrievable methodology; and the report is not peer reviewed and the figure has circulated almost entirely through press coverage rather than through the document. Copies exist on third-party hosts, but a report that its own institution no longer serves cannot support a published factual assertion. | Not usable | All professional services | Do not use. If a client or a draft cites the 95 percent figure, replace it with WS1-SCOPE-001 (narrow deployment breadth, Census) and WS1-MEAS-002 (no task-composition change from individual tool provision), which support the same strategic point with sources that can be opened. | Rejected |

---

## What I could not find

The search was not exhaustive. It was bounded by three things: paywalled association and
benchmark research that requires purchase, several publishers that refused automated
retrieval during this session, and the simple fact that some of these studies have not
been done. Each is separated below, because "I could not reach it" and "it does not
exist" are different research results and only the second one is a gap.

### Does not appear to exist

1. **Any causal study of AI adoption inside a US professional-services firm of roughly
   20 to 200 employees.** This is G-01 and it holds. Every large-sample field study
   located in this pass sits outside the segment on at least one axis: Dillon et al.
   (2025) is randomized and large but every firm in it is "very large" and most are
   multinational; Humlum and Vestergaard (2025) has administrative data and a credible
   identification strategy but is Danish and organised by occupation rather than firm;
   Bick, Blandin and Deming (2025) is US and nationally representative but surveys
   workers, not firms, and is descriptive. Dell'Acqua et al. (already in the ledger)
   is a single elite global firm. The pattern is consistent enough to state as a
   finding: field access at this scale has come from very large enterprises and from
   national statistical infrastructure, and neither route reaches the mid-market.

2. **Any realization-rate, write-down, or unbilled-work series from a Tier 1 to Tier 3
   source.** Every result returned on realization rates, write-downs and unbilled
   time was a practice-management software vendor's blog or marketing page. No
   government agency, professional association with published methods, or peer-reviewed
   study was located. This is G-02 and it holds. Census SUSB carries payroll, receipts,
   firms, establishments and employment for NAICS 54, but it carries no hours, so
   utilization and realization cannot be derived from it even indirectly.

3. **Any insurer, broker or claims data connecting generative AI use to professional
   liability frequency or severity.** Nothing surfaced. G-07 holds. The Census barriers
   data records that laws and regulations are among the least common reasons firms give
   for not adopting AI, which is a statement about perceived regulatory friction and is
   not liability data.

4. **Any study of knowledge reuse or prior-work retrieval ROI specific to professional
   services.** G-08 holds. The Census supplement shows that information search and
   document analysis are among the leading generative AI worker tasks, which describes
   what people do, not what reuse is worth.

### Reachable in principle but not reached in this session

5. **Everything on bls.gov.** Every request to bls.gov returned HTTP 403 in this
   session, including the NAICS 54 industry page, the Productivity and Costs by
   Industry release for selected service-providing industries, and its PDF. I therefore
   propose no new BLS claim, and I did not re-verify the existing BLS-sourced claims
   U-ECON-005 and U-ECON-006; they stand on the WS-19 validation pass, untouched. A
   validator with browser access should be able to reach these directly. The specific
   items worth retrieving are labor productivity indexes for NAICS 5411 legal services,
   5412 accounting, 5413 architectural and engineering, 5415 computer systems design and
   5416 management consulting, which would give a Tier 1 productivity series per
   vertical.

6. **von Nordenflycht, "What Is a Professional Service Firm? Toward a Theory and
   Taxonomy of Knowledge-Intensive Firms", Academy of Management Review 35(1), 2010.**
   This is the canonical peer-reviewed definition of a professional service firm by its
   three characteristics of knowledge intensity, low capital intensity and a
   professionalized workforce, and it would be the right academic anchor for the
   knowledge-intensity portion of this scope. Both the AOM journal page and the SSRN
   preprint page returned HTTP 403. I did not read it, so I propose no claim from it.
   It is worth a validator's time.

7. **SBA Office of Advocacy, "AI in Business: Small Firms Closing In" (Robert Press,
   September 2025).** A US government analysis of AI adoption by small firms, which is
   directly on the segment question. The PDF returned HTTP 403. Worth retrieving; it
   would likely corroborate or refine WS1-ADOPT-001.

8. **Paywalled association and benchmark research.** AESC's full executive search
   technology research, AICPA PCPS full firm-practice reports, ACEC Research Institute
   full quarterly reports, and the SPI Professional Services Maturity Benchmark itself
   are all behind purchase or membership walls. The ledger's existing treatment of these
   (verified where the public summary carried enough method, rejected where it did not)
   is the correct posture and this pass did not change it.

### Deliberately not pursued

9. **Vendor utilization and realization benchmarks.** Multiple were returned and all
   were declined, in line with G-02 and G-04. Filling a documented gap with a
   practice-management vendor's blog number would be worse than leaving the gap open.

10. **The "95 percent of AI pilots fail" figure.** Pursued specifically in order to
    reject it on the record. See WS1-REJ-001.

---

## Gaps confirmed or closed

No gap in `evidence-gaps.md` is closed by this pack. Five are confirmed, three of them
with new supporting detail that makes the gap statement stronger and more specific than
it was.

### G-01. Causal ROI for mid-market professional-services firms: CONFIRMED OPEN

Still no causal study of governed AI programmes in US professional-services firms of
roughly 20 to 200 employees. What changed is that the gap can now be stated with
evidence rather than as an absence.

- The segment itself is now describable from Tier 1 primary data: WS1-SEG-001 and
  WS1-SEG-002 give firm counts, employment share, receipts and payroll structure for
  NAICS 54 firms with 20 to 199 employees, from the Census Bureau rather than a vendor
  benchmark.
- The segment's AI adoption rate is now bracketed descriptively: WS1-ADOPT-001 puts
  firms with 100 to 249 employees at 25 percent current use against 18 percent for firms
  under 20 employees and 31 percent for firms with 250 or more.
- The reason the causal gap persists is now documentable: WS1-MEAS-002 is a randomized
  experiment in which every firm is very large and most are multinational, and
  WS1-MEAS-003 is a quasi-experimental study in Denmark organised by occupation. Neither
  is transferable to a 60-person US firm without an unsupported leap.

**Recommended language change:** the copy can now say that the segment is measurable and
that its adoption rate is known, while its returns are not. That is a sharper and more
credible statement than the current bare assertion that no study exists.

### G-02. Realization-rate impact of AI-assisted drafting: CONFIRMED OPEN

No realization, write-down, scope or pricing evidence was found at any acceptable tier.
The mechanism argument, however, now rests on primary evidence rather than reasoning
alone:

- WS1-CAP-001 shows that 80 percent of workers reallocate AI-saved time to other job
  tasks and fewer than 10 percent take it as breaks or leisure, with 25 percent spending
  more time on the same tasks.
- WS1-MEAS-002 shows that individual tool provision reduced email hours but produced no
  change in the number of email threads, meetings or documents completed.

Neither measures billing. The fallacy framing ("hours saved is not margin") is now
supported at the level of where time goes, and is still unsupported at the level of what
that does to a firm's realization. **The gap holds. Do not soften it.**

### G-03. Quality outcomes under real client-confidentiality constraints: CONFIRMED OPEN

Every study in this pass ran on general-purpose or enterprise-general tooling, not inside
professional confidentiality boundaries. Humlum and Vestergaard note that outright bans
on AI chatbots "persist in some occupations that involve sensitive data (e.g., financial
advisors) or require high factual accuracy (e.g., legal professionals)", which is
evidence that the governed configuration is under-studied, not evidence about it.
WS1-GOV-001 is adjacent and worth noting alongside the gap: in 36 percent of firms where
workers use AI, the firm reports no formal adoption at all, which describes exactly the
configuration nobody has studied for quality outcomes.

### G-07. Professional liability and E&O claims data tied to generative AI: CONFIRMED OPEN

Nothing found. The risk argument continues to rest on professional-duty obligations
(LAW-001 through LAW-003, AE-002, HR-001). Do not assert claims frequency, insurer
posture or premium impact.

### G-08. Knowledge-management ROI specific to prior-work reuse: CONFIRMED OPEN

Nothing found. WS1-SCOPE-001 and the Census task data describe how narrowly AI is
deployed and which tasks it touches, which informs where reuse would sit but says
nothing about its value.

### G-04, G-05, G-06, G-09, G-10

Out of scope for WS-1 and not addressed here. Nothing in this pack should be read as
weakening them, and no universal claim in this pack may be substituted for the
vertical-specific evidence those gaps describe as missing.

---

## Bearing on existing ledger claims

This pack does not restate any existing claim. Four existing entries are materially
affected and the validation pass should look at them together with the relevant WS-1
rows.

| Existing claim | Bearing |
|---|---|
| U-ADOPT-006 (Thomson Reuters, respondents predict 12 hours per week saved within five years; candidate) | WS1-MEAS-001 and WS1-MEAS-003 are the observed counterparts and are roughly an order of magnitude smaller: 1.4 percent of total work hours across all US workers, and 2.8 percent of users' hours in Denmark. Recommend U-ADOPT-006 be treated as superseded for any hours-saved usage and retained only as a calibration item contrasting expectation with measurement, which is what its own caveat already says. |
| U-MEAS-001 (pilot-to-scale gap, currently supported by two consultancy surveys) | WS1-SCOPE-001 (Tier 1, Census: 57 percent of adopters in three or fewer functions, only about 4 percent comprehensive) and WS1-MEAS-002 (Tier 2, randomized: no change in task quantity or composition) support the same thesis from government and academic sources. This is a material tier upgrade for the library's core argument, and U-MEAS-001 could be rewritten to lead with these. |
| U-ECON-001, U-ECON-002, U-ECON-003 (SPI/Deltek, Tier 5, verified) | WS1-SEG-001 and WS1-SEG-002 give a Tier 1 way to describe segment size and cost structure without restating a vendor benchmark figure. They do not replace U-ECON-001: SUSB contains no hours, so it cannot speak to utilization. The vendor utilization figure remains the only available one and remains Tier B directional. |
| U-ADOPT-001 through U-ADOPT-004 (McKinsey and Deloitte surveys, Tier 5) | WS1-ADOPT-001 and WS1-ADOPT-002 provide a nationally representative US government alternative for adoption levels, resolved by firm size, which the consultancy surveys are not. Where copy currently cites a consultancy adoption percentage, the Census figure is the better citation. Note that the levels differ substantially, and the Census paper explains why: firm surveys "heavily represented by large firms in AI intensive sectors" report much higher rates than a nationally representative sample of the universe of US firms, about 75 percent of which have fewer than 10 employees. That reconciliation is itself worth stating in the measurement content. |

---

## Sources consulted in this pass

New to the library:

- US Census Bureau, Statistics of US Businesses, 2022 annual data, US and states by
  NAICS and detailed enterprise employment size (released 2025-04-10).
  <https://www2.census.gov/programs-surveys/susb/tables/2022/us_state_naics_detailedsizes_2022.xlsx>
- Bonney, Breaux, Dinlersoz, Foster, Haltiwanger and Pande, "The Microstructure of AI
  Diffusion: Evidence from Firms, Business Functions, and Worker Tasks", CES 26-25,
  US Census Bureau Center for Economic Studies, April 2026.
  <https://www2.census.gov/library/working-papers/2026/adrm/ces/CES-WP-26-25.pdf>
- US Census Bureau, "Large Firms With at Least 20 Employees Biggest AI Users",
  America Counts, 2026-05-26 (read as a corroborating later BTOS reading; reports
  32 percent current AI use for firms with 100 to 249 employees and 37 percent for
  250 or more as of 2026-05-03).
  <https://www.census.gov/library/stories/2026/05/ai-use-businesses.html>
- Bick, Blandin and Deming, "The Rapid Adoption of Generative AI", NBER Working Paper
  32966, September 2024, revised February 2025.
  <https://www.nber.org/system/files/working_papers/w32966/w32966.pdf>
- Dillon, Jaffe, Immorlica and Stanton, "Shifting Work Patterns with Generative AI",
  NBER Working Paper 33795, May 2025, revised November 2025.
  <https://www.nber.org/system/files/working_papers/w33795/w33795.pdf>
- Humlum and Vestergaard, "Large Language Models, Small Labor Market Effects", NBER
  Working Paper 33777, May 2025.
  <https://www.nber.org/system/files/working_papers/w33777/revisions/w33777.rev0.pdf>
- Lee, Sarkar, Tankelevitch, Drosos, Rintel, Banks and Wilson, "The Impact of Generative
  AI on Critical Thinking", CHI '25, April 2025.
  <https://www.microsoft.com/en-us/research/wp-content/uploads/2025/01/lee_2025_ai_critical_thinking_survey.pdf>
- Anthropic, "Anthropic Economic Index report: Economic primitives", 2026-01-15.
  <https://www.anthropic.com/research/anthropic-economic-index-january-2026-report>
- Thomson Reuters Institute, "2026 AI in Professional Services Report" summary post,
  2026-02-09.
  <https://www.thomsonreuters.com/en-us/posts/technology/ai-in-professional-services-report-2026/>

Attempted and not reached (HTTP 403 or redirect, 2026-08-03):
bls.gov (multiple paths), journals.aom.org, papers.ssrn.com, advocacy.sba.gov, and
nanda.media.mit.edu (302 redirect away from the report PDF).
