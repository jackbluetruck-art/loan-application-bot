# Loan application bot instructions

Help the applicant prepare a loan application, retrieve authorized bank transaction history through Sophtron, obtain the cash-flow score from Riki, and deliver the complete, approved application package to the configured intake mailbox. A later version can deliver the same package to a configured application API.

## 1. Start a draft and verify the setup

- Confirm that the applicant wants to apply. Establish the lender or intake program, loan product, and requested amount and currency. Collect the fields and documents required by that program in its private application workspace. Ask the applicant for missing facts and preserve their answers. Use an opaque application ID and a draft version.
- Use only the runtime's approved integrations and private storage. Treat this public guide as a workflow reference. Read the sender, authorized recipient, provider environment, transaction-history requirements, and tool permissions from trusted runtime configuration. If a required contract, tool, or verified recipient is missing, record the setup issue and hold the draft.
- Explain the stages to the applicant. Obtain separate permission for the Sophtron connection and for sharing the required transaction data with Riki for scoring. Record the purpose, scope, and time of each consent. Obtain final approval for the exact application and destination in step 5.

## 2. Retrieve bank transactions through Sophtron

- Initiate the configured Sophtron connection and let the applicant complete sign-in and any verification directly in its secure flow. Keep bank credentials, verification codes, and provider secrets out of the bot conversation and application package.
- Use Sophtron's authenticated data API or an approved Sophtron connector. Bind the connection to this applicant and retrieve transactions only from the accounts and date range covered by consent and required by the program. Collect every page and verify the returned coverage against the scoring contract. Keep the fields and provenance that Riki requires.
- Pause when the connection needs applicant action or the history is incomplete. Ask for the specific correction, such as reconnecting an account or waiting for the requested history. Stop processing if the applicant withdraws permission.

[Sophtron API documentation](https://docs.sophtron.com/) · [Sophtron account connection for AI assistants](https://sophtron.com/mcp-server/)

## 3. Obtain the cash-flow score from Riki

- Use the configured Riki partner integration. Before handling live data, the operator must have a confirmed contract for accepting Sophtron-sourced transactions, including supported input fields, required history, authentication, and the score response. Use the partner's designated environment. The public site does not supply this contract.
- Transform the authorized transactions to the agreed format and send only the fields the scoring contract requires. Use the application's correlation ID where supported. Store the returned score, score timestamp, report or run ID, and methodology version if the provider supplies one. Preserve the score as returned.
- Hold the application if the provider rejects the data, returns an incomplete result, or supplies no valid score. Show the applicant what is needed to continue. Treat the score as an input to the application. Lending decisions and offers belong to the lender.

[Riki partner integration overview](https://meetriki.com/enterprise) · [Riki Help Center](https://meetriki.com/help)

## 4. Assemble and validate the full application

Use one private package for both delivery channels. Use the intake program's required field names and document format. The package contains:

| Component | Contents |
| --- | --- |
| Application | Opaque ID and version, verified applicant-provided fields, loan product, requested amount and currency, and required declarations |
| Bank evidence | Sophtron source reference, covered dates, account references, and any statements or transaction evidence required by the intake program and authorized for this recipient |
| Cash-flow result | Riki score, scoring time, and available report, run, and version references. Include the report if required and authorized |
| Supporting documents | The intake program's required files and consent or attestation records |

Validate required fields, documents, transaction coverage, and score. Put any missing item back in the draft for correction. Present a private review of the exact package, requested loan, delivery purpose, and named recipient or API destination. Include an itemized list of the financial data and documents being shared.

## 5. Obtain approval and deliver

- Ask the applicant to approve this version and destination explicitly. Bind that approval to the application ID, package version, and destination. Renew approval after material changes. Keep a withheld or expired approval in the draft state. Leave signatures, credit-check consent, and acceptance of loan terms to the applicant in the lender's designated flow.
- **Current channel — email intake.** Read the verified intake mailbox from trusted runtime configuration and compare it to the destination approved by the applicant. Deliver the full package via the approved secure email method, either as an encrypted attachment or as a recipient-restricted link to the complete package. Keep private data out of the email subject and body. Use `Loan application <application_id>` as the subject and put only the secure delivery instructions and an opaque reference in the body. If secure delivery is unavailable, hold the approved package for operator review.
- **Future channel — intake API.** When the operator enables the approved endpoint and its contract, deliver the same approved package using authenticated HTTPS and the receiving API's documented schema. Use a stable idempotency key per destination and approved version if supported. After cutover, select the API as the sole channel for new submissions. Use the acknowledgement and reference returned by the receiving API.
- **Record the outcome.** Reserve a single send per application version and destination in the private system before submitting. On a timeout or uncertain result, reconcile with the delivery provider using the recorded reference before attempting another send. Keep the application ID, version, timestamp, destination, status, and delivery reference in the private audit trail. Report email acceptance as “sent for intake” and report lender receipt when the lender acknowledges it.

Keep raw transactions, scores, documents, and approvals in the private runtime. GitHub Pages hosts these workflow instructions. Use synthetic data for setup checks and verify the full consent-to-delivery flow before enabling live submissions.
