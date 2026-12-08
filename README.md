# Tradify API integration and MCP server: connect Tradify to ChatGPT, Claude and any AI agent

Tradify API integration and MCP server, unofficial, by Cotlet. Your AI works in your own signed-in Tradify account: jobs, quotes, invoices, customers, the Scheduler, bills and timesheets, on the same screens your login opens. Cotlet has 23 ready Tradify tools for AI agents, and the Cloud Browser does the rest. No developer and no Tradify API key needed. Cotlet is independent and is not affiliated with Tradify.

**Does Tradify have an API or an MCP server?** Tradify has no public API, no self-service API keys and no webhooks; its API page only collects interest (checked 22 Nov 2026). It has no MCP server, no ChatGPT or Claude app and no Zapier app. Its own integrations are Xero, MYOB, QuickBooks Online, Sage, Stripe and a one-way Google Calendar sync, and its own AI tools are SmartRead and SmartWrite.

## What trades business owners ask their AI to do in Tradify

| Job | Ask your AI | Make it repeat |
|---|---|---|
| Quotes from notes or emails | "Quote the bathroom rewire at 14 Elm Rd from my notes: 6 hours labour, 6 LED downlights at $24. Show me before you save it." | When a quote request arrives |
| Enquiries into jobs | "Read today's new enquiries, pull out name, address and the work, and fill in the enquiry fields." | Every morning |
| Unanswered quotes | "List quotes sent more than 7 days ago with no answer and draft a polite text for each. Send nothing yet." | Weekly |
| Overdue invoices | "Which invoices are overdue? Total them per customer, oldest first, and draft a reminder for each." | Weekly |
| Deposit invoices | "Turn every quote accepted this week into a 30% deposit invoice." | Weekly |
| Xero, MYOB or QuickBooks checks | "List this month's Tradify invoices and bills that are missing in Xero, and show any duplicates." | Before month end |
| Supplier bills into jobs | "Add the costs from these supplier invoices to the right jobs as bills. Show me before you save." | When bills arrive |
| Price lists from CSV | "Import my wholesaler's price list from this CSV into my Tradify price list." | When prices change |
| Exports | "Export all jobs, quotes and invoices from this year to a spreadsheet." | Monthly |
| Job profit | "Which jobs this month lost money? Show labour, materials and invoiced amount per job." | Monthly |
| Schedule | "What is on tomorrow's schedule per staff member? Flag any double bookings." | Every evening |
| Timesheets for payroll | "Download last week's timesheets and total the hours per staff member for payroll." | Every Monday |
| Several jobs on one invoice | "Put this customer's three finished jobs on one invoice and show it to me before you save." | When jobs finish |

Your AI asks you before it sends, books or changes anything, and quote and invoice email waits for your OK. Payments stay in your hands: Cotlet refuses payments.

## Your own Tradify API, built with Cotlet

Tradify gives you no public API and no API keys. With Cotlet you build your own: your AI does the job once in your Cloud Browser, you save it as an endpoint, and you call it from Google Sheets, n8n, Make, Zapier, GoHighLevel, HubSpot, your own code.

Examples you can build in a few minutes (none of them exists until you build it):

| Endpoint you build | What it returns or does |
|---|---|
| `overdue-invoices` | customer, invoice number, amount due and days overdue |
| `unanswered-quotes` | quotes sent with no answer, with customer, value and date sent |
| `new-enquiries` | enquiries since a date, with name, address and the work asked for |
| `staff-schedule` | jobs per staff member for a date |
| `job-profit` | labour, materials, invoiced amount and margin per job |
| `timesheets` | hours per staff member between two dates |
| `jobs-export` | jobs with status, customer and value for a period |
| `invoices-export` | invoices with number, customer, total and status for a period |
| `add-enquiry` | adds an enquiry with name, phone, address and the work, from a form or an ad lead (writes only after you allow it) |
| `add-bill` | adds a supplier bill to a job (writes only after you allow it) |
| `draft-quote` | saves a draft quote from the lines you send (writes only after you allow it) |

Call it with your Cotlet API key, JSON in and JSON out:

```bash
curl -X POST https://cotlet.dev/api/v1/custom/overdue-invoices \
  -H "Authorization: Bearer $COTLET_API_KEY" -H "Content-Type: application/json" -d '{}'
```

Limits: one call runs up to 90 seconds, writes wait for your consent, payments are blocked. Start here: https://cotlet.dev/app/custom-api/new?app=tradify

## Connect in 2 minutes

Sign up at https://cotlet.dev, sign in to Tradify once in your Cloud Browser, then add Cotlet to your AI.

### Claude

Settings → Connectors → Add custom connector, paste `https://cotlet.dev/mcp/v1` and sign in with Cotlet.dev.

### ChatGPT

Open Plugins in ChatGPT, choose Create as a plugin, paste `https://cotlet.dev/mcp/v1` and sign in with Cotlet.dev. No API key needed.

### Claude Code

```bash
claude mcp add --transport http cotlet https://cotlet.dev/mcp/v1 --header "Authorization: Bearer $COTLET_API_KEY"
```

### Cursor

Copy `.cursor/mcp.json` from this repo into your project:

```json
{
  "mcpServers": {
    "cotlet": {
      "url": "https://cotlet.dev/mcp/v1",
      "headers": {
        "Authorization": "Bearer ${COTLET_API_KEY}"
      }
    }
  }
}
```

## Run it locally (stdio)

This repo is a real MCP server. It speaks MCP over stdio, lists its Tradify tools without any key, and forwards every tool call to the hosted Cotlet.dev server. The hosted URL above stays the recommended way. Use this when your client only starts local servers.

```json
{"mcpServers":{"tradify":{"command":"uvx","args":["tradify-api-mcp"],"env":{"COTLET_API_KEY":"your-key"}}}}
```

Or with Docker:

```bash
docker build -t tradify-mcp .
docker run -i --rm -e COTLET_API_KEY tradify-mcp
```

Tools: `tradify_guide`, `tradify_status`, `tradify_open`, `tradify_read`, `tradify_click`, `tradify_type`, `tradify_close`. Without `COTLET_API_KEY` a tool call answers: "Set COTLET_API_KEY. Get a key at https://cotlet.dev/app".

## Command line

Python 3.10+, nothing else to install. From PyPI:

```bash
pip install tradify-api-mcp        # or run it once: uvx tradify-api-mcp connect
tradify-api-mcp connect
```

Or straight from this repo:

```bash
export COTLET_API_KEY="your-key"
python3 tradify_agent.py connect   # ready config for Claude Code, Cursor, ChatGPT
python3 tradify_agent.py status    # is Tradify ready in your Cotlet.dev account
python3 tradify_agent.py guide     # Tradify screens and sign-in link
python3 tradify_agent.py read      # open Tradify, read the page, close the browser
python3 tradify_agent.py tools     # list Cotlet.dev tools
python3 tradify_agent.py serve     # start the stdio MCP server (same as no argument)
```

## What you can ask your AI to do in Tradify

These are real jobs Tradify users asked about. Cotlet lets ChatGPT, Claude or any MCP client do them in your own signed-in Tradify account.

### Quotes and enquiries

#### Can Claude draft a quote from a customer's email and put it into Tradify for me to send?

Yes. With Cotlet, Claude or ChatGPT reads the customer's email, finds the items in your Tradify price list and builds a draft quote in your signed-in Tradify account. Nothing is sent until you say yes.

Ask your agent: "Read this customer email and build a draft quote in Tradify with the right items from my price list. Do not send it."

#### Can an AI read my new Tradify enquiries, pull out name, address and what they want, and fill in the enquiry fields?

Yes. With Cotlet, your agent opens each new enquiry in Tradify, reads the message and fills in the customer name, site address and job description. Nothing changes until you say yes.

Ask your agent: "Go through today's new Tradify enquiries and fill in name, site address and job description from each message. Show me before saving."

As an API endpoint: Yes. Save the enquiry check as an endpoint in Cotlet and call it every hour from n8n, Make or a script.

#### Can ChatGPT chase my unanswered quotes in Tradify with a polite text each week?

Yes. With Cotlet, ChatGPT or Claude lists the Tradify quotes still waiting for an answer and drafts a short follow-up for each customer. Nothing is sent until you say yes.

Ask your agent: "List Tradify quotes sent more than 7 days ago with no answer and draft a polite follow-up for each customer."

As an API endpoint: Yes. Save the open-quote list as an endpoint in Cotlet and call it every Monday from n8n, Make or Zapier to send the texts.

#### How do I connect Tradify to GoHighLevel so enquiries from my ads become Tradify enquiries?

Yes. Tradify has no Zapier app or API. With Cotlet, your agent reads new leads in GoHighLevel and creates each one as an enquiry in Tradify, both signed in in your Cloud Browser. Nothing is created until you say yes.

Ask your agent: "Take today's new GoHighLevel leads and create a Tradify enquiry for each with name, phone, address and what they asked for."

As an API endpoint: Yes. Save the lead-to-enquiry step as an endpoint in Cotlet and call it from n8n or Make whenever GoHighLevel gets a new lead.

### Xero, MYOB and invoices

#### Tradify keeps doubling up invoices and payments in Xero. How do I find and fix the duplicates?

Yes. With Cotlet, your agent compares this month's Tradify invoices with the ones in Xero, both signed in in your Cloud Browser, and lists the doubles with numbers and amounts. Nothing changes in Xero until you say yes.

Ask your agent: "Compare this month's Tradify invoices and payments with Xero and list every duplicate with number, customer and amount."

As an API endpoint: Yes. Save the comparison as an endpoint in Cotlet and call it weekly from n8n, Make or Zapier to catch new doubles early.

#### Why are my Tradify invoices not showing up in MYOB, and how do I make them sync again?

Partly. Cotlet cannot repair Tradify's MYOB connection. With Cotlet, your agent lists the Tradify invoices missing in MYOB and enters them in MYOB one by one, both signed in in your Cloud Browser. Nothing is entered until you say yes. Why the connection stopped is not shown on any Tradify screen.

Ask your agent: "List Tradify invoices from the last 30 days that are not in MYOB, with number, customer and total."

As an API endpoint: Yes. Save the missing-invoice check as an endpoint in Cotlet and call it every week from n8n or Make.

#### How do I combine several Tradify jobs into one invoice and control when payment reminders go out?

Yes. With Cotlet, your agent gathers one customer's finished Tradify jobs with their totals, builds the combined invoice and sets when payment reminders go out for it. Every day an automation in the cloud sends reminders for unpaid invoices. Nothing is sent until you say yes to the rule once. After that it runs on its own.

Ask your agent: "List this customer's finished Tradify jobs with totals, then list their unpaid invoices and draft one reminder for each."

#### How do I send a customer a job report with photos from Tradify, and attach it to the invoice?

Yes. With Cotlet, your agent collects the job notes and photos in Tradify, writes a short job report and attaches it to the job's invoice. Nothing is sent to the customer until you say yes.

Ask your agent: "Write a job report for this Tradify job with its notes and photos and attach it to the invoice. Do not send yet."

#### How do I stop Tradify sending every contact at a customer's business the invoices and service reports, and add separate accounts and site contacts?

Yes. Tradify decides who gets invoices from each customer's contact settings. With Cotlet, your agent goes through a customer's contacts and sets who receives invoices and who is only a site contact. Nothing is changed until you say yes. After that it does the rest of your customers on its own.

Ask your agent: "Open this customer's contacts in Tradify and set only the accounts person to receive invoices. Show me the changes first."

### Job costs and profit

#### Can AI tell me which of my Tradify jobs lost money and why?

Yes. With Cotlet, ChatGPT or Claude reads the costs, labour and invoiced totals of your finished Tradify jobs and lists the ones that lost money, with the line that caused it, such as extra hours or materials not charged.

Ask your agent: "List my Tradify jobs finished last month that made a loss and say for each what pushed the cost over the invoice."

As an API endpoint: Yes. Save the job profit list as an endpoint in Cotlet and call it from n8n, Make or a script at each month's end.

#### How do I get an itemised profit report per job out of Tradify that I can print or export?

Yes. With Cotlet, your agent reads each job's quoted, costed and invoiced lines in Tradify and gives you one table per job as a CSV or a printable sheet.

Ask your agent: "Build an itemised profit table for each Tradify job finished this month with costs, labour, invoiced total and margin."

As an API endpoint: Yes. Save the report as an endpoint in Cotlet that returns JSON per job, and send it to Google Sheets from n8n or Make.

#### Can ChatGPT read my supplier invoices and add the costs to the right Tradify job?

Yes. With Cotlet, your agent reads each supplier invoice, matches it to the Tradify job by job number or site address and adds the costs to that job. Nothing is added until you say yes.

Ask your agent: "Read these supplier invoices, match each to its Tradify job and add the costs. Show me the matches first."

#### How do I import my wholesaler's price list into Tradify? Mine won't send me a CSV.

Yes. With Cotlet, your agent reads the prices from your wholesaler's trade website or PDF and adds or updates the items in your Tradify price list. Nothing changes until you say yes.

Ask your agent: "Read the prices from my wholesaler's trade account and update the matching items in my Tradify price list. Show me the changes first."

### Crew, schedule and timesheets

#### Can Claude schedule my crew in Tradify and warn me about double bookings?

Yes. With Cotlet, Claude or ChatGPT reads your Tradify schedule, lists clashes and gaps for each worker and proposes where to put the new jobs. Nothing is booked until you say yes.

Ask your agent: "Check next week's Tradify schedule, list any double bookings per worker and propose slots for the unscheduled jobs."

As an API endpoint: Yes. Save the clash check as an endpoint in Cotlet and call it every evening from n8n, Make or Zapier.

#### Can an AI log Tradify jobs from my emails, check on my crew's times and keep me updated?

Yes. With Cotlet, your agent turns job requests from your inbox into Tradify jobs, reads the crew's timesheets and sends you a short daily update in the chat. Nothing is created until you say yes.

Ask your agent: "Create Tradify jobs from today's job emails, then tell me who on my crew has logged time today and on which job."

As an API endpoint: Yes. Save the daily update as an endpoint in Cotlet and call it every afternoon from n8n or Make.

#### How do I send Tradify timesheets to my payroll system every Monday without exporting files by hand?

Yes. With Cotlet, your agent reads last week's timesheets in Tradify and enters the hours in your payroll system, signed in in the same Cloud Browser. Nothing is submitted until you say yes.

Ask your agent: "Read last week's Tradify timesheets and fill the hours into my payroll system for each worker. Stop before submitting."

As an API endpoint: Yes. Save the timesheet read as an endpoint in Cotlet and call it every Monday from n8n, Make or Zapier.

#### How do I sync my Tradify schedule both ways with Google Calendar so my wife sees my week?

Yes. Tradify brings Google Calendar into Tradify one way only. With Cotlet, an automation in the cloud copies your Tradify week into Google Calendar every 15 minutes, signed in in the same Cloud Browser, so your wife sees it. Nothing is added until you say yes to the rule once. After that it runs on its own.

Ask your agent: "Copy my Tradify schedule for next week into my Google Calendar, one event per job with site address."

As an API endpoint: Yes. Save the week read as an endpoint in Cotlet and call it daily from n8n or Make to update Google Calendar.

### Exports, imports and other tools

#### How do I export all my Tradify jobs, quotes and customers to Excel before I switch?

Yes. With Cotlet, your agent goes through your signed-in Tradify account and saves jobs, quotes and customers as spreadsheets you keep.

Ask your agent: "Export all my Tradify customers, jobs and quotes into three CSV files I can open in Excel."

#### How do I get new Tradify jobs and customers into Google Sheets automatically every week?

Yes. Tradify has no Zapier or n8n app. With Cotlet, your agent reads the week's new Tradify jobs and customers and adds them as rows to your Google Sheet. Nothing is added until you say yes.

Ask your agent: "Add this week's new Tradify jobs and customers to my Google Sheet, one row each."

As an API endpoint: Yes. Save the weekly read as an endpoint in Cotlet and call it every Friday from n8n, Make or Zapier to fill the sheet.

#### How do I connect Tradify to Mailchimp or HubSpot so new customers get added without retyping?

Yes. With Cotlet, your agent reads new customers in Tradify and adds them to Mailchimp or HubSpot, both signed in in your Cloud Browser. Nothing is added until you say yes.

Ask your agent: "Add every Tradify customer created this month to my Mailchimp audience with name and email."

As an API endpoint: Yes. Save the new-customer read as an endpoint in Cotlet and call it daily from n8n or Make to push them to Mailchimp or HubSpot.

#### How do I bring my old customers and jobs into Tradify from my previous system?

Yes. With Cotlet, your agent reads your old system or its export and adds the customers and jobs in Tradify one by one. Nothing is created until you say yes to the first batch.

Ask your agent: "Take the customers in this spreadsheet and add each to Tradify with address and contact details. Show me the first five first."

#### How do I move my Tradify job history into ServiceM8?

Yes. With Cotlet, your agent reads your job history in Tradify and adds it to ServiceM8, both signed in in your Cloud Browser. ServiceM8's own import may suit large volumes better. Nothing is created until you say yes. After that it moves the whole history on its own.

Ask your agent: "Read my Tradify jobs from this year and add them to ServiceM8 with customer, address and total. Show me the first five first."

## Questions from Tradify users
**Is there a ChatGPT or Claude connector for Tradify?**

Not from Tradify. Its own AI tools, SmartRead and SmartWrite, work inside Tradify. With Cotlet, ChatGPT and Claude work in your own Tradify account, in their phone apps too.

**How do I connect Tradify to Zapier or Make without an API key?**

Tradify has no Zapier app and gives no API keys. With Cotlet you build your own Tradify endpoints, such as `new-enquiries` or `add-enquiry`, and call them from Zapier, Make or n8n.

**How do I get new Tradify jobs and customers into Google Sheets every week?**

Build a `jobs-export` endpoint once, then call it from Google Sheets or n8n on a schedule. Or ask your AI to download the export as a spreadsheet each week.

**How do I connect Tradify to GoHighLevel, HubSpot or Mailchimp?**

Call your own `add-enquiry` endpoint from a GoHighLevel or HubSpot workflow, so ad leads become Tradify enquiries. In the other direction, a `jobs-export` or customer list endpoint feeds HubSpot or Mailchimp.

**Why are my Tradify invoices missing in Xero or MYOB?**

Cotlet does not change how the Tradify and Xero or MYOB sync works. Your AI can list the invoices and bills that are missing on the accounting side, and any duplicates, so you fix them in minutes.

**Can Claude draft a quote from a customer's email and put it into Tradify?**

Yes. Paste the email or forward its text, and your AI saves a draft quote with labour and material lines. You check it and send it from Tradify.

**Can ChatGPT chase my unanswered quotes?**

Yes. Your AI lists the quotes with no answer and drafts a text for each, and sends nothing until you say yes. Tradify's own quote reminders still work alongside.

**Can AI tell me which of my Tradify jobs lost money?**

Yes. It reads labour, materials and invoiced amounts per job and shows the jobs with the lowest margin, so you see where the money went.

**How do I import my wholesaler's price list into Tradify?**

Give your AI the CSV from your wholesaler. It imports the items into your Tradify price list and shows you what changed.

**Can I sync my Tradify schedule with Google Calendar both ways?**

Tradify's own calendar sync runs one way. Cotlet does not run a live two-way sync; your AI can send each day's jobs per staff member to a shared calendar, a sheet or a message.

**How do I export all my Tradify data before I switch?**

Tradify's help center explains exporting your data. Your AI can also download every export your login can make: jobs, quotes, invoices, customers and timesheets.

**Is Cotlet affiliated with Tradify?**

No. Cotlet is independent and not affiliated with Tradify.

## Find it on

- [Tradify MCP server on Cotlet.dev](https://cotlet.dev/integrations/tradify-api-mcp-server?utm_source=github&utm_medium=readme&utm_campaign=tradify&utm_content=find)
- [Tradify API with Cotlet](https://cotlet.dev/integrations/api/tradify?utm_source=github&utm_medium=readme&utm_campaign=tradify&utm_content=find)
- [Does Tradify have an API or MCP server?](https://cotlet.dev/api-status/tradify?utm_source=github&utm_medium=readme&utm_campaign=tradify&utm_content=find)
- [PyPI package tradify-mcp](https://pypi.org/project/tradify-mcp/)

## More trade and field service apps on Cotlet

- [Joist MCP](https://github.com/cotlet-connect/joist-mcp)
- [Buildertrend MCP](https://github.com/cotlet-connect/buildertrend-mcp)
- [Housecall Pro MCP](https://github.com/cotlet-connect/housecall-pro-mcp)
- [Service Autopilot MCP](https://github.com/cotlet-connect/service-autopilot-mcp)
- [FieldEdge MCP](https://github.com/cotlet-connect/fieldedge-mcp)
- [RazorSync MCP](https://github.com/cotlet-connect/razorsync-mcp)
- [Invoice2go MCP](https://github.com/cotlet-connect/invoice2go-mcp)
- [Contractor+ MCP](https://github.com/cotlet-connect/contractor-plus-mcp)
