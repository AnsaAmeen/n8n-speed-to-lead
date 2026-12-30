# Speed-to-Lead: AI Lead Response System (n8n)

An n8n workflow that scores a new lead with AI, alerts the team, and sends a personal reply within seconds. Built as a demo for an HVAC company, and easy to adapt to other service businesses.

**4.7 seconds** from form submission to personal email reply, measured in the recorded demo run.

🎥 **Demo video:** [Watch on LinkedIn] https://www.linkedin.com/feed/update/urn:li:activity:7543725511408087040/

![Workflow overview] https://github.com/AnsaAmeen/n8n-speed-to-lead/blob/main/workflow.png

## The problem

Service businesses often lose jobs because they reply to new leads too late. This workflow sends the first reply automatically and makes sure urgent leads reach a person right away.

## How it works

1. **Capture:** a form or website webhook receives the lead. The workflow checks the details and skips exact duplicates.
2. **Qualify:** AI scores the lead from 0 to 100 and sets the urgency.
3. **Respond:** the customer gets an email about their problem with a booking link. Hot leads also trigger a Slack alert.
4. **Log:** the lead is saved in HubSpot and Google Sheets with the response time.
5. **Follow up:** if there is no reply, one reminder is sent, then it stops.

| Tier | Rule | What happens |
|---|---|---|
| Hot | Score 75+ or high urgency | Slack alert, urgent email and one follow-up |
| Warm | Score 40 to 74 | Email with booking link and one follow-up |
| Cold | Score below 40 | Email only |
| Spam | Flagged by AI | Logged, no reply sent |

## Built for real situations

- **Safety check:** messages about gas, smoke or carbon monoxide skip the booking link. The customer is told to leave and call emergency services, and no automatic follow-up is sent.
- **AI backup plan:** if the AI fails, the lead is sent to a person for review.
- **Safe replies:** AI text containing links or prices is replaced with a standard sentence.
- **Error alerts:** workflow failures are posted to Slack.

## Screenshots

| Slack alert | Email reply |
|---|---|
| ![Slack alert]
https://github.com/AnsaAmeen/n8n-speed-to-lead/blob/main/slack-alert.png
| ![Email reply]
https://github.com/AnsaAmeen/n8n-speed-to-lead/blob/main/email-reply.png

## Tools

n8n, OpenAI, Slack, Gmail, Google Sheets, HubSpot, Twilio (optional, off by default)

## Setup

1. In n8n, import `speed-to-lead-workflow.json`.
2. Create a Google Sheet with a tab named `Leads` and import `leads-template.csv`.
3. Open the **CONFIG - Edit Me** node and add your company name, booking link, Sheet ID and Slack channel ID.
4. Add the same Slack channel ID to the **Slack Error Alert** node.
5. Connect your credentials for OpenAI, Slack, Gmail, Google Sheets and HubSpot.
6. In the **OpenAI Chat Model** node, choose a model available on your account.
7. Set `followup_minutes` to `2` for testing, then back to `1440` (24 hours).
8. Test with the form, then publish.

> **Before going live:** the website webhook has no authentication by default. Add header authentication, or deactivate it if you only use the form.

## Note

This is a demo project. The company, leads and phone numbers are fictional.

## Contact

**Ansa Ameen**, AI Automation Expert

Connect with me on LinkedIn
https://www.linkedin.com/in/ansa-ameen/
