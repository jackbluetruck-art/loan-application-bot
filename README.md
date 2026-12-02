# Loan application bot guide

This repository is a static GitHub Pages site. Its home page explains the workflow and links to the full instructions the bot should use. The bot, provider integrations, and application delivery run in a separate private environment.

## Publish

Put these files at the root of the repository's publishing branch. Under **Settings → Pages**, select **Deploy from a branch**, choose the branch and **/ (root)**, and save. Once deployed, use the Pages URL as the human-facing guide and link the bot to `AGENTS.md` at that URL. Pin a reviewed revision when supplying the workflow to a production bot. [GitHub Pages publishing documentation](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

## Configure the private runtime

| Integration | Required configuration |
| --- | --- |
| Application intake | Lender or program, required fields and documents, private workspace, consent and review interface |
| Sophtron | Authorized environment and read-only connection, supported accounts, required transaction coverage |
| Riki | Partner-scoring access, permission to send Sophtron-sourced data, input and response contract, sandbox |
| Delivery | Authorized sender and verified intake mailbox in private configuration, approved secure email method, and private submission status storage |
| Future intake API | Trusted endpoint, authentication, package and attachment format, and acknowledgement or reconciliation contract |

Keep secrets in the runtime's secret store. Use synthetic applicant records to test complete delivery, missing scores, revoked consent, and uncertain send outcomes.
