# 33CRM for Claude

The 33CRM Team is the product team of TriMed 33, the publisher of this integration. Official product and service domain: https://crm.trimed33.com. The GitHub repository is maintained under the Trimed33 organization.

33CRM connects authorized company administrators to business intelligence and operational workflows using their existing CRM account. This plugin includes twelve skills that guide Claude through the eligible 33CRM MCP tools, with explanations of data limitations, reporting semantics and secure approval workflows. It is intended for business operations, not clinical decisions or medical advice.

## Connect and get started

Install the plugin in Claude, then connect 33CRM from its Connectors tab and sign in through the first-party OAuth flow. In Claude Code, use the plugin's remote MCP connection. An active 33CRM account, authorized company administrator access, and appropriate permissions are required. No API keys or credentials are bundled. The existing 33CRM connector is referenced by the same remote URL; a second backend is not required.

The server supports up to 76 public tools in owner-approval mode: 65 read-only operations (including two write-scoped readers) and 11 proposal mutations. Read-only mode exposes 63 tools; proposals mode exposes up to 66. Actual discovery and execution depend on OAuth scopes, owner permission, server configuration, company eligibility and directory review.

## Skills

| Skill | Example request |
| --- | --- |
| Business brief | Summarize our business performance for the last 30 days. |
| Sales and funnel | Where are leads dropping off this month? |
| Record review | Review an eligible non-sensitive deal by its reference. |
| Team operations | Summarize overdue follow-up workload by team. |
| Bookings and conversations | Summarize eligible aggregate attendance and response metrics. |
| Marketing performance | Compare stored Meta and TikTok campaign spend. |
| Attribution and finance | Report eligible revenue and collections by currency. |
| Alerts and data quality | Which operational alerts need attention? |
| Assistant and knowledge readiness | How complete is our approved business knowledge? |
| Knowledge change requests | Request a catalog price/disclosure/offer change or resolve an eligible gap. |
| Knowledge and instruction changes | Request an eligible document, instruction, lifecycle or batch change. |
| Conversation rules | Draft one-situation, one-question rules and request owner approval. |

## Permissions and limitations

The connector reads eligible data through OAuth. An eligible owner-authorized connection can create supported knowledge, catalog, assistant instruction, conversation-rule and document lifecycle proposals or batches; no business change is applied by the call. Review, identity verification, approval or rejection and execution occur in first-party 33CRM. Check the request status before claiming a change was applied. No direct customer messaging, booking changes, campaign launches, payments or immediate domain changes are supported.

Do not submit authentication secrets or restricted data to Claude or the MCP. For healthcare, mixed or unclassified data, use only independently eligible nonclinical business information or qualified aggregate reports; person-level workflows belong in first-party CRM. Consent and masking alone are not proof of eligibility. Skill guidance is an additional safeguard, not a substitute for server-side controls. Stored provider reports may be delayed or incomplete; honor eligibility, withholding and suppression warnings. Availability depends on the account and connected integrations.

## Resources

- [33CRM](https://crm.trimed33.com)
- [Support](https://crm.trimed33.com/support)
- [Privacy policy](https://crm.trimed33.com/privacy)
- [Terms of service](https://crm.trimed33.com/terms)

This repository contains only the integration bundle, not the 33CRM application, its infrastructure or customer data. The license applies to the bundle files only; the hosted service and its terms remain separate.
