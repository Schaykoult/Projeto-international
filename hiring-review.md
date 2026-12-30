# Can a recruiter reverse an automated rejection?

**Decision brief for a hiring director and privacy counsel**  
Francisco Campos da Costa, PhD · EU and Brazil · Fictional case

**Recommendation — keep automated rejection paused.** The recruiter could see a rejected application but had no way to reverse the outcome. Before reconsidering the feature, ask the team to demonstrate that a qualified person can stop a wrong decision before it reaches the applicant. Counsel must separately assess whether the proposed process has a lawful basis.

## What the evidence showed

A fictional employer builds and uses a ranking system that profiles applicants and automatically rejects those below a threshold. For this exercise, the team assumes that EU and Brazilian privacy rules are relevant and flags two international data flows for review. In an engagement, the first step would be to verify those assumptions.

The **AI Regulatory Compliance & Assurance Engine v1.2.0** is an offline prototype. Its sample review identified 12 legal questions or follow-up actions and two voluntary measures. Seven actions were past their internal targets, and one reference had expired. These counts can overlap. The most important issue was the missing power to intervene.

## Proposed intervention test

Use a fictitious application and a test environment isolated from live recruitment. If a notification could reach a real applicant, stop the exercise.

| Responsible role | Exercise | Evidence needed to reconsider |
| --- | --- | --- |
| Hiring operations | Give the reviewer an application with a deliberately incorrect score. | The reviewer can inspect the underlying facts, challenge the score and record an independent reason. |
| Product team | Queue a rejection and ask the reviewer to stop it before dispatch. | A time-stamped record shows that the rejection was blocked and the application returned to review. |
| Privacy team | Have a fictional applicant challenge the decision. | The request reaches a named team that can explain the criteria, correct the record and communicate the result. |
| Operations lead | Repeat with the reviewer unavailable. | The case waits for an authorised decision and the system sends no automatic rejection. |

A screenshot showing a review button would establish very little. The decisive evidence is the sequence of events from the alert to the corrected outcome. A successful drill would address that operational issue while leaving the legal assessment open.

## Questions for counsel

- **EU data protection.** Under [GDPR Article 22](https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng), does the decision rely solely on automated processing and produce legal or similarly significant effects? If an exception is proposed, what supports it and which safeguards apply?
- **[EU AI Act](https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-6).** Examine the intended purpose, profiling, the employer’s roles and the applicable dates. If the high-risk framework applies, how will the team provide meaningful oversight in practice?
- **Brazil.** Under [LGPD Article 20](https://www2.camara.leg.br/legin/fed/lei/2018/lei-13709-14-agosto-2018-787077-normaatualizada-pl.html), how would the applicant request review of a solely automated decision affecting their interests? How would the controller explain the criteria and procedures while respecting protected secrets?
- **Transfers.** Map the parties, destinations and onward access for each flow separately. The expired reference concerns the Brazilian transfer inventory. Obtain current evidence before relying on it.

## Decision record

The hiring director should keep the feature disabled until the team has tested the controls and counsel has reviewed the legal questions. A 30-, 60- or 90-day work plan helps assign follow-up. It cannot extend a statutory deadline or authorise a deployment.

This is an independent illustration based on synthetic data. The proposed drill has no reported field results. The example does not evaluate a real employer, establish discrimination rates or constitute a legal opinion.

[Back to the portfolio](README.md)
