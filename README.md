# Dotloop API integration and MCP server: connect Dotloop to ChatGPT, Claude and any AI agent

**Dotloop API integration and MCP server by Cotlet.dev: yes, Claude, ChatGPT and other AI agents can work in your Dotloop account.** Dotloop has no official MCP server and no ChatGPT or Claude app for your loops; its API needs a registered app and a licence agreement (checked 26 Nov 2026). Cotlet.dev connects your own signed-in Dotloop account to any AI agent, so you ask in plain words and the AI helps you manage loops, documents and signatures.

## What you can ask

> List every contingency and closing date in my open loops for the next 14 days, grouped by loop.

> Which documents in my loops have waited for signatures more than 2 days? Draft a reminder to each signer.

> Which of my loops are missing required documents or signatures before I submit them for review?

> Create a loop for 123 Main St from this row: buyers, price and dates. Apply my purchase template. Stop before sending.

> Compare all offers in the loop for 45 Oak Ave: price, financing, contingencies and close date.

## What real estate agents and brokers ask their AI to do in Dotloop

From real estate agents and brokers' posts on Reddit, forums, review sites and the Dotloop help center (checked 26 Nov 2026).

| Job | Ask your AI | Make it repeat |
|---|---|---|
| Track contingency and closing dates | "List every contingency and closing date in my open loops for the next 14 days, grouped by loop." | Daily |
| Chase missing signatures | "Which documents in my loops have waited for signatures more than 2 days? Draft a reminder to each signer." | Daily |
| Fix loops before broker review | "Which of my loops are missing required documents or signatures before I submit them for review?" | Weekly |
| New loop from my sheet or MLS | "Create a loop for 123 Main St from this row: buyers, price and dates. Apply my purchase template. Stop before sending." | Your own endpoint, called from a sheet or n8n |
| Compare offers on my listing | "Compare all offers in the loop for 45 Oak Ave: price, financing, contingencies and close date." | When you ask |
| Closed deals and commissions in a sheet | "Put my loops closed this month in a sheet with price, close date and commission." | Monthly |
| Download documents when I move | "Download all signed documents from my 2026 loops into folders by address." | When you ask |
| Buyer agreement before showings | "Start a loop with my buyer broker agreement for this new buyer and send it for signature after my OK." | When you ask |

Your AI asks you before it sends, books, replies or changes anything. Payments stay in your hands.

## Dotloop API

Dotloop's Public API v2 needs an app you register by request, with a client ID and secret from Dotloop under its API License Agreement (checked 26 Nov 2026). With Cotlet.dev you build your own Dotloop API: show your AI agent a job once in your signed-in Dotloop account, save it as an endpoint and call it from n8n, Make, Zapier or your own code. How it works: https://cotlet.dev/integrations/api/dotloop

Endpoints you can build in a few minutes (none of them exists until you build it):

- `upcoming-deadlines`: Contingency and closing dates in the next N days
- `open-loops`: Address, status and parties
- `pending-signatures`: Documents waiting for signatures and since when
- `loops-missing-docs`: Loops with missing required documents
- `closed-loops`: Price, close date and commission
- `contacts-export`: Every loop participant with role and email
- `create-loop`: A new loop from your data and template, after your OK

Call one with your Cotlet API key: `POST https://cotlet.dev/api/v1/custom/upcoming-deadlines`. One call runs up to 90 seconds, writes wait for your OK, payments are blocked.

## Connect in 2 minutes

Get your API key at https://cotlet.dev/app and export it as `COTLET_API_KEY`.

### Claude Code

```bash
claude mcp add --transport http cotlet https://cotlet.dev/mcp/v1 --header "Authorization: Bearer $COTLET_API_KEY"
```

### ChatGPT

Settings → Apps → add connector URL `https://cotlet.dev/mcp/v1`, then sign in with Cotlet.dev. No API key needed.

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

This repo is a real MCP server. It speaks MCP over stdio, lists its Dotloop tools without any key, and forwards every tool call to the hosted Cotlet.dev server. The hosted URL above stays the recommended way. Use this when your client only starts local servers.

```json
{"mcpServers":{"dotloop":{"command":"uvx","args":["dotloop-mcp"],"env":{"COTLET_API_KEY":"your-key"}}}}
```

Or with Docker:

```bash
docker build -t dotloop-mcp .
docker run -i --rm -e COTLET_API_KEY dotloop-mcp
```

Tools: `dotloop_guide`, `dotloop_status`, `dotloop_open`, `dotloop_read`, `dotloop_click`, `dotloop_type`, `dotloop_close`. Without `COTLET_API_KEY` a tool call answers: "Set COTLET_API_KEY. Get a key at https://cotlet.dev/app".

## Command line

Python 3.10+, nothing else to install. From PyPI:

```bash
pip install dotloop-mcp        # or run it once: uvx dotloop-mcp connect
dotloop-mcp connect
```

Or straight from this repo:

```bash
export COTLET_API_KEY="your-key"
python3 dotloop_agent.py connect   # ready config for Claude Code, Cursor, ChatGPT
python3 dotloop_agent.py status    # is Dotloop ready in your Cotlet.dev account
python3 dotloop_agent.py guide     # Dotloop screens and sign-in link
python3 dotloop_agent.py read      # open Dotloop, read the page, close the browser
python3 dotloop_agent.py tools     # list Cotlet.dev tools
python3 dotloop_agent.py serve     # start the stdio MCP server (same as no argument)
```

## What you can ask your AI to do in Dotloop

These are real jobs Dotloop users asked about. Cotlet lets ChatGPT, Claude or any MCP client do them in your own signed-in Dotloop account.

### Deadlines and signatures

#### Can AI list every contingency and closing date in my open Dotloop loops?

Yes. Dotloop on Zapier starts on a new loop, not on dates. With Cotlet, ChatGPT or Claude reads the Loop Tasks in each open loop in your signed-in Dotloop account and lists contingency and closing dates for the next 14 days, grouped by loop.

Ask your agent: "List every contingency and closing date in my open Dotloop loops for the next 14 days, grouped by loop."

As an API endpoint: Yes. Save the date list as an endpoint in Cotlet and call it every morning from n8n, Make or Zapier to add the dates to Google Calendar or a sheet.

#### Which documents in my Dotloop loops have waited for signatures more than 2 days, and can AI draft the reminders?

Yes. With Cotlet, ChatGPT or Claude opens the Documents of each loop in your signed-in Dotloop account, lists those still waiting for a signature for more than 2 days and drafts a reminder to each signer. Nothing is sent until you say yes.

Ask your agent: "Which documents in my Dotloop loops have waited for signatures more than 2 days? Draft a reminder to each signer. Send nothing yet."

As an API endpoint: Yes. Save the unsigned document list as an endpoint in Cotlet and call it every morning from n8n, Make or Zapier to get it by email.

#### Can AI start a Dotloop loop with my buyer broker agreement and send it for signature?

Yes. With Cotlet, your agent creates the loop in Dotloop, applies your buyer agreement template, fills in the buyer and sends it for signature. Nothing is sent until you say yes. After that, Cotlet does each new buyer the same way.

Ask your agent: "Start a Dotloop loop with my buyer broker agreement for this new buyer and apply my template. Stop before anything is sent for signature."

### Loops, review and offers

#### Can AI tell me what is missing in my Dotloop loops before the broker reviews them?

Yes. With Cotlet, your agent opens each loop in your signed-in Dotloop account, checks the documents and signatures against the list you give as required and tells you what is missing before you click Submit for Review. Nothing changes in Dotloop.

Ask your agent: "Which of my Dotloop loops are missing required documents or signatures before I submit them for review? List the missing items per loop."

As an API endpoint: Yes. Save the check as an endpoint in Cotlet and call it every week from n8n, Make or Zapier to get the list of loops that need items.

#### How do I create a Dotloop loop from a row in my sheet and apply my purchase template?

Yes. With Cotlet, your agent reads the buyers, price and dates from your sheet row, creates the loop in your signed-in Dotloop account and applies your purchase template from Loop Templates. It stops before sending. Nothing is created until you say yes.

Ask your agent: "Create a Dotloop loop for 123 Main St from this row: buyers, price and dates. Apply my purchase template. Stop before sending."

As an API endpoint: Yes. Save the loop creation as an endpoint in Cotlet that takes an address, buyers and dates, then call it from n8n, Make or Zapier when a row is added.

#### Can AI compare all the offers in a Dotloop loop on my listing?

Yes. With Cotlet, ChatGPT or Claude reads the offers in the listing loop in your signed-in Dotloop account and puts price, financing, contingencies and close date side by side, one row per offer. Nothing changes in Dotloop.

Ask your agent: "Compare all offers in the Dotloop loop for 45 Oak Ave: price, financing, contingencies and close date."

### Reports and your data

#### How do I get my closed Dotloop loops into a sheet with price, close date and commission?

Yes. With Cotlet, your agent reads this month's closed loops in your signed-in Dotloop account, including the Reporting screen, and fills a sheet with price, close date and commission. Nothing changes in Dotloop.

Ask your agent: "Put my Dotloop loops closed this month in a sheet with price, close date and commission."

As an API endpoint: Yes. Save the closed loops read as an endpoint in Cotlet and call it at month end from n8n, Make or Zapier to fill Google Sheets.

#### How do I download all my signed documents from Dotloop into folders by address?

Yes. Dotloop prints or downloads documents loop by loop. With Cotlet, your agent goes through your 2026 loops in your signed-in account and downloads the signed documents into folders by address. Loops that belong to your brokerage may need its release before you can keep them.

Ask your agent: "Download all signed documents from my 2026 Dotloop loops into folders named by property address."

#### Can I export my contacts from Dotloop?

Yes. With Cotlet, your agent reads the participants of your loops in your signed-in Dotloop account and gives you one list with name, role, email and phone as a CSV or a Google Sheet. Nothing changes in Dotloop.

Ask your agent: "List every participant in my Dotloop loops with name, role, email and phone, and give me one CSV."

As an API endpoint: Yes. Save the contact read as an endpoint in Cotlet that returns participants with role and email, and call it from n8n, Make or Zapier to keep your CRM list current.

#### Does Dotloop integrate with Follow Up Boss, and can AI move my deals between them?

Yes. Dotloop's help centre describes a Follow Up Boss sync through API Nation. With Cotlet, an automation reads your loops every hour in the cloud and adds or updates the matching people in Follow Up Boss, both signed in. Nothing is added until you say yes to the rule once. After that it runs on its own.

Ask your agent: "Take my Dotloop loops closed this month and add each client to Follow Up Boss with the address and close date. Show me the list first."

As an API endpoint: Yes. Save the closed loop read as an endpoint in Cotlet and call it from n8n, Make or Zapier to update Follow Up Boss.

## Questions from Dotloop users

**Does Dotloop have an API?**

Dotloop's Public API v2 needs an app you register by request, with a client ID and secret from Dotloop under its API License Agreement (checked 26 Nov 2026). With Cotlet.dev you build your own Dotloop API on your signed-in account and call it from n8n, Make or your own code: https://cotlet.dev/integrations/api/dotloop

**How do I connect Dotloop to ChatGPT?**

Add Cotlet.dev as an app in ChatGPT (Settings → Apps, connector URL `https://cotlet.dev/mcp/v1`), sign in to Dotloop once in your Cotlet.dev Cloud Browser, and ask ChatGPT in plain words. No code and no Dotloop API key.

**Is there a way to use Claude with Dotloop?**

Yes. In Claude Code run the one-line `claude mcp add` command above; in the Claude app add `https://cotlet.dev/mcp/v1` as a custom connector. Claude then works in your own Dotloop account.

**Is there a Dotloop MCP server?**

Dotloop has no official MCP server for your account. Cotlet.dev is a hosted MCP server that works in your own Dotloop account for you, with Claude, ChatGPT, Cursor, Codex, n8n, Make and Zapier.

**Can I get Dotloop deadlines into my calendar or a sheet without Zapier?**

Dotloop's API needs a registered app (checked 26 Nov 2026). Your AI reads contingency and closing dates in your signed-in Dotloop loops and puts them in a sheet or calendar, or you build an endpoint for n8n or Make.

**Can AI tell me what is missing in my loops before the broker reviews them?**

Yes. It checks your loops for required documents and signatures that are still missing and lists what each loop needs before you submit it for review.

## Find it on

- [Dotloop on Cotlet.dev](https://cotlet.dev/integrations/mcp/dotloop?utm_source=github&utm_medium=readme&utm_campaign=dotloop&utm_content=find)
- [PyPI package dotloop-mcp](https://pypi.org/project/dotloop-mcp/)
- [Odel](https://odel.app/modules/cotlet/dotloop)
- [mcpbeat](https://mcpbeat.com/mcp-servers/cotlet/dotloop/)

## Also works with

- [Mangomint MCP](https://github.com/cotlet-connect/mangomint-mcp)
- [Wanderlog MCP](https://github.com/cotlet-connect/wanderlog-mcp)
- [SmugMug MCP](https://github.com/cotlet-connect/smugmug-mcp)
- [Garmin Connect MCP](https://github.com/cotlet-connect/garmin-mcp)
- [Housecall Pro MCP](https://github.com/cotlet-connect/housecall-pro-mcp)
- [Medium MCP](https://github.com/cotlet-connect/medium-mcp)
- [Crexi MCP](https://github.com/cotlet-connect/crexi-mcp)
- [DistroKid MCP](https://github.com/cotlet-connect/distrokid-mcp)
- [LinkedIn MCP](https://github.com/cotlet-connect/linkedin-mcp)
- [EstimateOne MCP](https://github.com/cotlet-connect/estimateone-mcp)
- [Google Search Console MCP](https://github.com/cotlet-connect/google-search-console-mcp)
- [Lichess MCP](https://github.com/cotlet-connect/lichess-mcp)
- [Strava MCP](https://github.com/cotlet-connect/strava-mcp)
- [StreamElements MCP](https://github.com/cotlet-connect/streamelements-mcp)
- [Meetup MCP](https://github.com/cotlet-connect/meetup-mcp)
- [AccuRanker MCP](https://github.com/cotlet-connect/accuranker-mcp)
- [GetYourGuide MCP](https://github.com/cotlet-connect/getyourguide-mcp)
- [Idealista MCP](https://github.com/cotlet-connect/idealista-mcp)
- [Riverside MCP](https://github.com/cotlet-connect/riverside-mcp)
- [Udemy MCP](https://github.com/cotlet-connect/udemy-mcp)
- [Faire MCP](https://github.com/cotlet-connect/faire-mcp)
- [Teachable MCP](https://github.com/cotlet-connect/teachable-mcp)
- [Vagaro MCP](https://github.com/cotlet-connect/vagaro-mcp)
- [Buildertrend MCP](https://github.com/cotlet-connect/buildertrend-mcp)
- [Zoopla MCP](https://github.com/cotlet-connect/zoopla-mcp)
- [Dribbble MCP](https://github.com/cotlet-connect/dribbble-mcp)
- [Hostelworld MCP](https://github.com/cotlet-connect/hostelworld-mcp)
- [Mashvisor MCP](https://github.com/cotlet-connect/mashvisor-mcp)
- [Rent Manager MCP](https://github.com/cotlet-connect/rent-manager-mcp)
- [ThriveCart MCP](https://github.com/cotlet-connect/thrivecart-mcp)
- [Fresha MCP](https://github.com/cotlet-connect/fresha-mcp)
- [Booksy MCP](https://github.com/cotlet-connect/booksy-mcp)
- [BookingKoala MCP](https://github.com/cotlet-connect/bookingkoala-mcp)
- [Milanote MCP](https://github.com/cotlet-connect/milanote-mcp)
- [Partiful MCP](https://github.com/cotlet-connect/partiful-mcp)
- [Contractor Foreman MCP](https://github.com/cotlet-connect/contractor-foreman-mcp)
- [Pixieset MCP](https://github.com/cotlet-connect/pixieset-mcp)
- [GlossGenius MCP](https://github.com/cotlet-connect/glossgenius-mcp)
- [ZenMaid MCP](https://github.com/cotlet-connect/zenmaid-mcp)
- [AroFlo MCP](https://github.com/cotlet-connect/aroflo-mcp)
- [Simpro MCP](https://github.com/cotlet-connect/simpro-mcp)
- [Workiz MCP](https://github.com/cotlet-connect/workiz-mcp)
- [Kickserv MCP](https://github.com/cotlet-connect/kickserv-mcp)
- [Service Autopilot MCP](https://github.com/cotlet-connect/service-autopilot-mcp)
- [Mindbody MCP](https://github.com/cotlet-connect/mindbody-mcp)
- [DaySmart MCP](https://github.com/cotlet-connect/daysmart-mcp)
- [Acuity Scheduling MCP](https://github.com/cotlet-connect/acuity-scheduling-mcp)
- [Jane App MCP](https://github.com/cotlet-connect/jane-app-mcp)
- [FieldEdge MCP](https://github.com/cotlet-connect/fieldedge-mcp)
- [Phorest MCP](https://github.com/cotlet-connect/phorest-mcp)
- [DINGG MCP](https://github.com/cotlet-connect/dingg-mcp)
- [Invoice Simple MCP](https://github.com/cotlet-connect/invoice-simple-mcp)
- [PhotoShelter MCP](https://github.com/cotlet-connect/photoshelter-mcp)
- [RazorSync MCP](https://github.com/cotlet-connect/razorsync-mcp)
- [ShootProof MCP](https://github.com/cotlet-connect/shootproof-mcp)
- [Invoice2go MCP](https://github.com/cotlet-connect/invoice2go-mcp)
- [Appointy MCP](https://github.com/cotlet-connect/appointy-mcp)
- [Contractor+ MCP](https://github.com/cotlet-connect/contractor-plus-mcp)
- [Petpooja MCP](https://github.com/cotlet-connect/petpooja-mcp)
- [Teachers Pay Teachers MCP](https://github.com/cotlet-connect/teachers-pay-teachers-mcp)
- [Bloom MCP](https://github.com/cotlet-connect/bloom-mcp)
- [hipages MCP](https://github.com/cotlet-connect/hipages-mcp)
- [ServiceSeeking MCP](https://github.com/cotlet-connect/serviceseeking-mcp)
- [MyJobQuote MCP](https://github.com/cotlet-connect/myjobquote-mcp)
- [MyBuilder MCP](https://github.com/cotlet-connect/mybuilder-mcp)
- [Yelp for Business MCP](https://github.com/cotlet-connect/yelp-for-business-mcp)
- [Rosie MCP](https://github.com/cotlet-connect/rosie-mcp)
- [Roofr MCP](https://github.com/cotlet-connect/roofr-mcp)
- [FieldPulse MCP](https://github.com/cotlet-connect/fieldpulse-mcp)
- [YourTradebase MCP](https://github.com/cotlet-connect/yourtradebase-mcp)
- [JobNimbus MCP](https://github.com/cotlet-connect/jobnimbus-mcp)
- [Ascora MCP](https://github.com/cotlet-connect/ascora-mcp)
- [eLocal MCP](https://github.com/cotlet-connect/elocal-mcp)
- [Alto MCP](https://github.com/cotlet-connect/alto-mcp)
- [Rightmove Plus MCP](https://github.com/cotlet-connect/rightmove-plus-mcp)
- [TurboTenant MCP](https://github.com/cotlet-connect/turbotenant-mcp)
- [Innago MCP](https://github.com/cotlet-connect/innago-mcp)
- [Property Finder MCP](https://github.com/cotlet-connect/property-finder-mcp)
- [LoopNet MCP](https://github.com/cotlet-connect/loopnet-mcp)
- [SkySlope MCP](https://github.com/cotlet-connect/skyslope-mcp)
- [ShowingTime MCP](https://github.com/cotlet-connect/showingtime-mcp)
- [connectMLS MCP](https://github.com/cotlet-connect/connectmls-mcp)
- [All apps connected through Cotlet.dev](https://github.com/cotlet-connect)

---

More: https://cotlet.dev/integrations/mcp/dotloop?utm_source=github&utm_medium=readme&utm_campaign=dotloop

Start free: https://cotlet.dev/signup?app=dotloop&utm_source=github&utm_medium=readme&utm_campaign=dotloop
