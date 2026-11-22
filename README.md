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
