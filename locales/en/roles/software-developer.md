# Software developer: hiring kit

A researched starting point for a small company hiring one developer. Pick the variant that matches your work, delete what you don't need and rewrite the rest in your own words. Researched in December 2026.

## 1. Which one do you need?

"Software developer" covers at least four different jobs. Decide which one you have before you write the ad.

| Variant | It fits when | The requirement that decides it |
| --- | --- | --- |
| **Web product** | You sell or run an app or website that your customers use | Has taken a feature from idea to live use, and improved it afterwards |
| **Business systems** | You need order, stock, finance or customer systems to work together | Has connected systems and dealt with wrong or missing data |
| **Embedded and industrial** | The software runs in a machine or device | Has found faults on real hardware, not only on a screen |
| **Data and AI** | You want reports, forecasts or AI features that people act on | Has kept a data flow or model working in daily use |

If you need two of these, choose the one that will fill most of the first year. A job that is only servers, cloud and operations is a fifth kind and is not covered here.

## 2. What changed recently

- **AI tools are now normal, but not trusted blindly.** In a 2025 survey by Google, which sells such tools, [90% of nearly 5,000 software professionals used AI at work](https://blog.google/technology/developers/dora-report-2025/) and 30% trusted it little or not at all.
- **Nobody can promise you how much faster it makes people.** Experienced developers were [19% slower with AI in one 2025 trial](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/) while believing they were faster. In [three company trials, one of them at Microsoft](https://www.microsoft.com/en-us/research/publication/the-effects-of-generative-ai-on-high-skilled-work-evidence-from-three-field-experiments-with-software-developers/), developers finished about 26% more tasks, though that figure is uncertain too. The first group's [newer data](https://metr.org/blog/2026-02-24-uplift-update/) points to a gain, but it calls that evidence weak.
- **Employers have started to ask for it.** 49 of 147 Danish job ads for developers in October 2026 asked people to use AI tools in their own work, and 22 of 147 mentioned checking or answering for AI-written code. None of the ads for embedded work asked for AI tools.
- **The need for developers has not gone away.** Among German companies using AI in IT, [85% had cut no IT jobs because of it](https://www.bitkom.org/Presse/Presseinformation/IT-Fachkraeftemangel-in-den-letzten-drei-Jahren-halbiert) by September 2026. Looking ahead, 32% of companies expect some cuts.
- **Device makers have new duties.** Since 11 September 2026, makers of products with digital parts sold in the EU must [give a first warning within 24 hours](https://digital-strategy.ec.europa.eu/en/policies/cra-reporting) when a weakness is being exploited or a serious incident happens.

**What this means for you:** judgement matters more than typing speed. Look for someone who can tell good code from code that only looks good, whoever or whatever wrote it.

## 3. Requirements

Use the shared four and add up to three from your variant. That makes seven at most.

**Every variant**

| Requirement | Priority | Evidence to look for |
| --- | --- | --- |
| Has built and looked after software that other people depend on | hard | Names the product, who used it and their own part. An internship or an open project counts |
| Checks code critically, including code written by AI, and answers for the result | hard | Reviews, tests or faults they caught before users did |
| Tests and releases their own work | preferred | Automated tests, release routines, what they did when a release went wrong |
| Explains technical choices to people who don't write code | preferred | Work with customers, sales or operations; written explanations |

**Web product**

| Requirement | Priority | Evidence to look for |
| --- | --- | --- |
| Has taken a feature from idea to live use, and improved it afterwards | hard | What they learned from users and what they changed |
| Works on both what users see and what lies behind it | preferred | Projects that mention the interface, the server and the database |

**Business systems**

| Requirement | Priority | Evidence to look for |
| --- | --- | --- |
| Has connected systems and dealt with wrong or missing data | hard | Which systems, what went wrong and how they found out |
| Understands a business process such as orders, stock or invoicing | preferred | Describes the process, not only the program |
| Has changed old code without stopping the business | preferred | Step-by-step replacement, testing beside the old version |

**Embedded and industrial**

| Requirement | Priority | Evidence to look for |
| --- | --- | --- |
| Writes software for devices with limited memory or strict timing | hard | Named device and what the software controlled |
| Has found faults on real hardware | hard | Measuring instruments, test rigs, visits to the machine |
| Works to written safety or security requirements | nice to have | Documentation, risk assessment, updates to devices in use |

There are longer lists for robotics and embedded work in [Engineering screening](../engineering-screening.md).

**Data and AI**

| Requirement | Priority | Evidence to look for |
| --- | --- | --- |
| Has kept a data flow or model working in daily use | hard | Who relied on it, and what happened when the data changed |
| Measures whether the results are right | hard | Test sets, comparisons with known answers, error rates |
| Tells users what the results can't be used for | preferred | Reports or handovers that state limits |

### Can be taught

- **Your exact framework or tools.** The Belgian software company Odoo hires developers [without asking for knowledge of its own technology](https://www.odoo.com/jobs/software-developer-1). 11 of 147 ads say outright that named tools can be learned or aren't needed.
- **Your industry.** Unless the first task needs it, let them learn it from your customers.

### Think twice before requiring

- **A number of years.** 72 of 147 ads state one, and four is the middle value. When [104 professional developers were tested](https://web-backend.simula.no/sites/default/files/publications/files/jorgensenbergersenliestoeloct-2019.pdf), years of experience was only a modest to moderate sign of skill, and job level a weak one. One in four seniors landed in the lowest quarter.
- **A degree.** 46 of 147 ads ask for formal education. If it matters to you, write "or similar experience".
- **A named AI tool.** The tools change every few months. Ask how they check the output instead.

## 4. How others hire

| Company | What they do |
| --- | --- |
| **PostHog**, remote software company | A [paid day of real work](https://posthog.com/handbook/people/hiring-process/interview-stages). AI is expected in the task but [not allowed](https://posthog.com/handbook/people/hiring-process/engineering-hiring) in a 45-minute debugging session. Ignores years of experience (read December 2026) |
| **Canva**, Australia, large | [Expects candidates to use AI](https://www.canva.dev/blog/engineering/yes-you-can-use-ai-in-our-interviews/) in one coding interview, and gives harder, less clear problems (June 2025) |
| **Rootly**, North America, small | A home task where candidates hand in [the code and their AI conversation](https://rootly.com/blog/re-thinking-candidates-take-homes-in-the-ai-era-transcripts-over-code) (2026) |
| **Monzo**, UK bank | Candidates [choose between a small home task and 45 to 60 minutes of coding together](https://monzo.com/blog/demystifying-the-backend-engineering-interview-process) (read December 2026) |
| **Odoo**, Belgium, business software | [One test, one call, one interview](https://www.odoo.com/jobs/software-developer-1), done in 7 to 15 days (read December 2026) |
| **Deliveroo**, UK, for machine learning | A timed home task that includes [reviewing someone else's code](https://careers.deliveroo.co.uk/interview-guide-for-machine-learning-engineer/) (March 2026) |

**They disagree about AI.** Canonical in the UK asks candidates to [use their own words and no online help](https://canonical.com/careers/hiring-process). In a [survey by CoderPad](https://coderpad.io/survey-reports/coderpad-state-of-tech-hiring-2026/), which sells interview tools, 34% of companies ban AI in interviews and 46% allow it, most of them with limits.

**What a small company can copy:** one conversation about work they have done, one short task close to your own work, and an answer within days. Decide what is allowed with AI and tell every candidate in advance. Letting AI into one part and keeping it out of another shows you both sides. Pay for anything longer than a couple of hours.

## 5. Working style that matters

Across many studies of professional jobs, [curiosity and openness to new ideas has a modest link to performance, and being organised and dependable a weaker one](https://www.gwern.net/doc/psychology/personality/conscientiousness/2021-wilmot.pdf). Neither is strong enough to choose a person by, so skip the personality test and ask about things they have done.

The ads mostly stress working well with others (102 of 147) and curiosity (74 of 147).

**Ask:** "Tell me about something you had to learn quickly for a project. How did you know you had understood it?" Listen for how they checked themselves, not for enthusiasm.

## 6. What to tell candidates about the job

What adds most to developers' job satisfaction is [being trusted to manage their own work, then pay, then solving real problems](https://survey.stackoverflow.co/2025/work) (survey by Stack Overflow, 2025). Tell them:

- **Pay range.** Only 4 of 147 ads stated any pay. Doing it makes you stand out.
- What they will decide alone, and who sets the priorities
- What the first three months are for
- The state of the code: new, old, tested or not
- Which tools you use, and your rules for AI
- Where they will work. 53 of 147 ads mention working from home.
- Who else writes code, or that nobody does
- Whether they must answer calls outside working hours

**Rules to know in the UK and Ireland** (not legal advice)

- UK: the government said in November 2026 that it [will require pay in job ads](https://www.gov.uk/government/news/new-say-what-you-pay-law-to-help-young-people-into-work). It is not law yet.
- UK: [don't ask about health or disability](https://www.acas.org.uk/recruitment/follow-discrimination-law) in the application or interview, with few exceptions. You may ask if someone needs adjustments to take part.
- UK: [check every new person's right to work](https://www.gov.uk/check-job-applicant-right-to-work) before they start. The steps depend on their status, but don't treat anyone differently because of where they are from.
- Ireland: applicants are [protected from discrimination on nine grounds](https://www.ihrec.ie/factsheets/discrimination-against-workers-recruitment-and-promotion). A [law on pay transparency](https://www.arthurcox.com/knowledge/employment-law-three-developments-to-know-and-three-to-watch/) is still awaited (December 2026).

## 7. Questions

Ask every candidate the same questions, and write down the answers before you compare people.

**When they apply**

1. *Describe one piece of software you built that other people used. What was your part, and what would you do differently now?*
   - Good: names the users, separates own work from the team's, gives a concrete regret.
   - Weak: lists technologies, says "we" throughout, nothing would change.
2. *Which part of this job have you done before, and which part would be new?*
   - Good: honest about a gap and how they would close it.
   - Weak: has done everything.

**In the interview**

3. *Here is a short piece of code written by an AI tool. What would you check before it goes live?* Prepare a page of code with two real faults, and give everyone the same time.
   - Good: asks what it is for, finds at least one fault, says how to test it.
   - Weak: comments only on style, or trusts it because it runs.
4. *Tell me about a fault that reached your users. How did you find the cause?*
   - Good: works step by step, rules things out, explains what they changed afterwards.
   - Weak: blames others, or fixed it without knowing why.
5. *Choose the one for your variant:*
   - Web product: *Which feature did you remove or change after seeing how people used it?*
   - Business systems: *Two systems show different stock for the same item. What do you do first?*
   - Embedded: *The device works on your desk but fails at the customer. How do you start?*
   - Data and AI: *A forecast has slowly become worse. How would you notice, and what would you check?*
   - Good: asks questions first and names the simplest check.
   - Weak: jumps to a tool or a rewrite.
6. *Explain something technical from your last job as if I were a customer.*
   - Good: starts with what it means for the customer.
   - Weak: more technical words when you look confused.
7. *When did you say no to a request, or suggest something smaller?*
   - Good: understood the need and offered another way.
   - Weak: never has, or only complains about the person who asked.

## 8. Sources and strength of evidence

**Strength: strong** for what changed and for web companies. **Thinner** for business systems and for data and AI, with one named company each. We found no company that describes how it hires embedded developers.

- **Researched:** December 2026. Company pages without a date were read that month.
- **Job ads:** 147 ads from 118 private employers on Jobnet, the Danish public job site, on 16 October 2026. An AI model read each ad and sorted it by written rules. A second, separate AI reading of a sample from all nine jobs gave the same answer about 98 times in 100. Ads from agencies and public employers, student jobs and repeats were left out. Denmark is not the UK or Ireland, so treat the counts as a hint, not as your market. Ads that only ask people to build AI features are not counted as asking them to use it.
- **Company examples:** what companies say about themselves. None has shown that its method picks people who do better later.
- **Studies of AI and speed:** they disagree, and none of the controlled ones covers the tools in use in late 2026.

These documents support human review. A requirement is not fair, lawful or accurate just because it is listed here.

[All role kits](../README.md#role-kits)
