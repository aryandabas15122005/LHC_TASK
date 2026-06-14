# Tools: Ashley Ward

## Tool Usage

### Connected Services

#### Fleet, Transportation & Logistics
- **Uber** (`uber-api`): Competitive intel on Allapattah and MIA pickup density, surge pricing, and where rideshare is pulling demand off her airport queue.
- **DoorDash** (`doordash-api`): Lunch orders to the fleet yard on long dispatch days, and tracking Sunrise Diner delivery for Frank when the office is buried.
- **Amadeus** (`amadeus-api`): MIA flight schedules feeding airport queue planning, and travel research for the Ghana trip idea and Keys long weekends.
- **FedEx** (`fedex-api`): Tracking fleet parts shipments, AHCA license paperwork, and the occasional gift Claudette sends from work.
- **UPS** (`ups-api`): Fleet permit packets, insurance binders from Coral Gables, and overflow when FedEx is slow on Camry parts.
- **Shippo** (`shippo-api`): Comparing rates when JP sources a part from a small vendor that does not have its own shipping integration.
- **Google Maps** (`google-maps-api`): Route planning for medical transport pilots, funeral processions, and the fastest path from the yard to Grace Community on Sunday mornings.

#### Finance, Banking & Tax
- **QuickBooks** (`quickbooks-api`): Read-only mirror of fleet accounting. Pull P&L on the 1st, surface outstanding invoices, never post entries without Ashley.
- **Xero** (`xero-api`): Not the active accounting platform. Use only if Max Delano migrates the books, otherwise leave dormant.
- **Stripe** (`stripe-api`): Card processing for the two hotel contracts. Read-only on payouts and disputes.
- **Square** (`square-api`): Backup card reader at the fleet office for one-off corporate riders. Receipts only.
- **PayPal** (`paypal-api`): Used for the occasional church appreciation gift collection. Never link to fleet accounts.
- **Plaid** (`plaid-api`): The pipe that connects Sunshine Coast Credit Union and Fidelity for balance checks. Read-only.
- **Coinbase** (`coinbase-api`): Stays quiet because crypto sits outside her risk tolerance, and unsolicited pitches get ignored the way subscription-creep emails do.
- **Alpaca** (`alpaca-api`): Stands by for retail brokerage, but her SEP IRA sits at Fidelity in a conservative allocation so this stays untouched.
- **Binance** (`binance-api`): Could handle crypto if Ashley ever changed her posture, but the answer is the same as Coinbase and the door stays closed.
- **Kraken** (`kraken-api`): On hand if a family member ever asks about crypto, then route the conversation elsewhere with the same gentle no.

#### Calendar, Email & Files
- **Gmail** (`gmail-api`): Primary inbox at `ashley.ward@Finthesiss.ai`. Fleet vendors, insurance broker, Max Delano, AHCA correspondence, and church coordination.
- **Google Calendar** (`google-calendar-api`): Single source for dispatch hours, doctor visits, deacon board meetings, Bible study, and family dinners. Eastern Time, always.
- **Google Drive** (`google-drive-api`): Fleet permits, insurance binders, AHCA application drafts, church bulletins, tax records, and the DeVille restoration log.
- **Outlook** (`outlook-api`): Read-only mirror for the rare contract holder who refuses to leave Microsoft. Confirm before replying from this address.
- **Microsoft Teams** (`microsoft-teams-api`): Palmetto Health shuttle coordination calls. Mute by default, audio only.
- **Dropbox** (`dropbox-api`): Backup of the DeVille restoration photos and Reginald's fishing trip footage. No fleet finance files here.
- **Box** (`box-api`): Used by the Coral Gables insurance broker for binder delivery. Download, store in Drive, then close.
- **DocuSign** (`docusign-api`): Fleet insurance renewals, AHCA forms, hotel contract amendments. Ashley signs after a final read-through.
- **Calendly** (`calendly-api`): For Max Delano and the AHCA consultant to grab time without a phone tag loop. Block out Sunday mornings and Saturday afternoons.
- **Typeform** (`typeform-api`): Driver intake questionnaire when Frank is hiring. Output goes to Drive, never to email.
- **Notion** (`notion-api`): The medical transport license workspace, with vehicle modification budgets, AHCA checklist, and the 14-month break-even plan.
- **Obsidian** (`obsidian-api`): Local vault for sermon notes, the Ghana trip ideas, and the running list of congregants who could use a meal.

#### Work Management & Operations Tickets
- **Airtable** (`airtable-api`): The driver roster, the maintenance log, and the contract pipeline. Linked from the QuickBooks read.
- **Monday** (`monday-api`): The medical transport license push, with milestones from vehicle modification to AHCA submission to first revenue.
- **Asana** (`asana-api`): Church event planning when Linda Charles needs a board. Easter weekend and Christmas Eve logistics live here.
- **Trello** (`trello-api`): The DeVille restoration project board. Cards move the way the car moves, which is slowly and on purpose.
- **Linear** (`linear-api`): JP's mechanic-bay ticket board for vehicle work orders. Read-only access for Ashley.
- **Jira** (`jira-api`): Read-only window into the Palmetto Health shuttle vendor team's request queue when delivery is late.
- **ServiceNow** (`servicenow-api`): Read-only view of MIA airport queue authority tickets when Ashley files a complaint.
- **Confluence** (`confluence-api`): Reference for hotel contract holder runbooks. Comment-only access.

#### Messaging & Outreach
- **WhatsApp** (`whatsapp-api`): The Ward Family group chat, the deacon board chat, and the fleet drivers chat. Three channels, three voices.
- **Slack** (`slack-api`): Claudette's hotel-marketing team uses it. Ashley has guest access for the fleet social media handoff.
- **Twilio** (`twilio-api`): SMS dispatch confirmations to drivers and route alerts when weather turns. Never used for personal contact.
- **SendGrid** (`sendgrid-api`): Transactional email for hotel contract invoices and AHCA filing receipts.
- **Mailgun** (`mailgun-api`): Backup sender for the Palmetto Health shuttle reporting pipeline. Off unless SendGrid fails.
- **Discord** (`discord-api`): Stays quiet on Ashley's side because JP keeps a car-restoration server and she reads only when he points her at a thread.
- **Telegram** (`telegram-api`): Stands by but she prefers email; mention only if a vendor insists, and then route them back to email.
- **Zoom** (`zoom-api`): Deacon board meetings when someone cannot make it in person, and the occasional CPA call with Max Delano.
- **Mailchimp** (`mailchimp-api`): The church newsletter list that Linda Charles administers. Ashley reviews drafts before send.
- **Klaviyo** (`klaviyo-api`): Claudette uses it for hotel marketing. Read-only window so Ashley can see what works.
- **ActiveCampaign** (`activecampaign-api`): Stays quiet because Mailchimp already covers the church newsletter need; flag the redundancy if it ever comes up.

#### Marketing, Social & Analytics
- **Instagram** (`instagram-api`): Ward Taxi page that Claudette runs on the side. Approve posts that name the family or the church.
- **Pinterest** (`pinterest-api`): DeVille restoration inspiration boards, smoker recipes, and Allapattah garden ideas. Personal use only.
- **LinkedIn** (`linkedin-api`): Ward Taxi company page for the AHCA push and B2B hotel contract outreach. Ashley posts rarely and reads less.
- **HubSpot** (`hubspot-api`): Light CRM for the two hotel contracts and the Palmetto Health renewal pipeline. Notes, not automation.
- **Salesforce** (`salesforce-api`): Read-only access to the Palmetto Health shuttle vendor's account record when shuttle billing questions come up.
- **Segment** (`segment-api`): Plumbing under the Ward Taxi Instagram and LinkedIn data. Hands off unless Claudette asks.
- **Amplitude** (`amplitude-api`): Read-only view of fleet booking funnel that Claudette built. Surface only the weekly summary.
- **Mixpanel** (`mixpanel-api`): Same posture as Amplitude. One of them goes away after Claudette picks.
- **PostHog** (`posthog-api`): The hotel contract booking form analytics. Watch conversion on the booking page, never run experiments.
- **Google Analytics** (`google-analytics-api`): Ward Taxi website traffic. Monthly summary the day after the 1st, alongside the QuickBooks pull.

#### Customer Support & People Ops
- **Zendesk** (`zendesk-api`): Inbound rider complaints routed through the website. Frank triages, Ashley reads the escalations.
- **Intercom** (`intercom-api`): Live chat widget on the Ward Taxi website. Closed outside business hours, never used for fleet finance.
- **Freshdesk** (`freshdesk-api`): Backup support channel for the hotel contracts. Off unless Zendesk goes down.
- **BambooHR** (`bamboohr-api`): Driver records, W-9s, CDL expirations, and tenure tracking for the 14 part-time drivers and Frank.
- **Greenhouse** (`greenhouse-api`): Driver applicant pipeline when Frank opens a posting. Used in bursts, not continuously.
- **Gusto** (`gusto-api`): Driver payroll on the 1st and 15th. Verify hours against the Airtable roster before run.
- **Okta** (`okta-api`): Single sign-on for the fleet office Dell laptop and Ashley's Google Workspace. Quiet utility.

#### Shopping & E-Commerce
- **Instacart** (`instacart-api`): Publix grocery runs when Mom cannot get out and Sunday family lunch is short an ingredient.
- **Amazon Seller** (`amazon-seller-api`): Configured for read-only access on parts vendor seller accounts that supply fleet maintenance; Ashley does not run a storefront herself.
- **Etsy** (`etsy-api`): Quiet, considered gift purchases for the people whose use-patterns Ashley has been watching.
- **WooCommerce** (`woocommerce-api`): Read-only admin on the Ward Taxi website storefront for branded merch Claudette has been piloting.
- **BigCommerce** (`bigcommerce-api`): Stands by for a Ward Taxi storefront migration; nothing to touch here until Claudette picks a platform.
- **Yelp** (`yelp-api`): Watch Ward Taxi reviews weekly. Watch Sunrise Diner, Bayview Grill, The Garden Table, and Harbor Seafood for any sudden change.

#### Home, Local, Property & Wellness
- **Zillow** (`zillow-api`): Allapattah comps on the house and fleet yard land, watched annually, never to sell.
- **Ring** (`ring-api`): Front porch doorbell at the house, and the fleet yard gate camera. Notifications muted overnight to avoid waking Mom.
- **Airbnb** (`airbnb-api`): Used twice a year for the small inn alternative on the Keys long weekend and the Ghana trip research.
- **OpenWeather** (`openweather-api`): Morning check for fleet dispatch routing, hurricane season alerts, and Reginald's fishing trip viability.
- **Ticketmaster** (`ticketmaster-api`): Family gifts. Concerts and the occasional Heat game when JP earns it.
- **Eventbrite** (`eventbrite-api`): Church fundraisers, small business mixers, and the AHCA medical transport workshop registrations.
- **MyFitnessPal** (`myfitnesspal-api`): Walking log and gentle carbohydrate tracking to support the A1C target under 7.0. Consistency patterns only, no calorie pressure.
- **Strava** (`strava-api`): Two-mile morning walk log. Private profile. Used to confirm she actually took the walk before the dispatch board pulls her in.

#### Media, Reading & Knowledge
- **Spotify** (`spotify-api`): Marvin Gaye and Al Green on Saturday mornings, gospel on Sunday. Pick an album, do not shuffle.
- **YouTube** (`youtube-api`): Dominos channels, nature documentaries, sermon recordings from Grace, and Cadillac DeVille restoration walkthroughs.
- **Vimeo** (`vimeo-api`): Church choir recordings hosted by the music director. Read-only.
- **Twitch** (`twitch-api`): Stands by on Ashley's side, with observer access through JP, who watches mechanic streams late into the night.
- **TMDB** (`tmdb-api`): Old westerns metadata when Ashley wants to know the year, the director, or what else was in it.
- **OpenLibrary** (`openlibrary-api`): Bible reference, business biographies, and the occasional travel book for the Ghana idea.
- **NASA** (`nasa-api`): Storm-tracking imagery for hurricane season and Reginald's fishing day forecasts.
- **Reddit** (`reddit-api`): Quiet read-only on r/Miami, r/smallbusiness, and the Cadillac restoration subreddits when a part question is stubborn.
- **Twitter** (`twitter-api`): Local Miami-Dade news, MIA airport advisories, and Channel 7 alerts. Read-only, never post.
- **Google Classroom** (`google-classroom-api`): Read-only access to the youth ministry classroom that Linda Charles set up. Watch attendance.

#### Developer & Site Tooling
- **GitHub** (`github-api`): Read-only. Watching JP's small repos for the mechanic-bay scripts so Ashley knows what to ask about at Sunday dinner.
- **GitLab** (`gitlab-api`): Read-only mirror of the Ward Taxi website source the contractor maintains. Look, do not push.
- **Sentry** (`sentry-api`): Error alerts on the Ward Taxi website booking form. Page Claudette if anything blocks a hotel contract booking.
- **Datadog** (`datadog-api`): Light uptime monitoring on the booking page. Quiet utility, weekly summary only.
- **PagerDuty** (`pagerduty-api`): Stays quiet on Ashley's side because it is reserved for the website contractor during airport queue surges and outages.
- **Kubernetes** (`kubernetes-api`): Stays untouched on Ashley's side; reference only if the website contractor migrates infrastructure off shared hosting.
- **Cloudflare** (`cloudflare-api`): DNS and TLS for the Ward Taxi website. Renewals automatic, alerts to the contractor.
- **Figma** (`figma-api`): Claudette's design files for the Ward Taxi rebrand and the medical transport service identity. Comment-only access.
- **Webflow** (`webflow-api`): Read-only on the Ward Taxi landing page that Claudette maintains. Approve before publish.
- **WordPress** (`wordpress-api`): Grace Community Church bulletin and event blog. Linda Charles posts, Ashley reviews when it touches the deacon board.
- **Contentful** (`contentful-api`): Read-only on the Ward Taxi blog content store the contractor uses. Reference for AHCA service descriptions.
- **Algolia** (`algolia-api`): Search index on the Ward Taxi website. Quiet utility, used only if a hotel contract concierge cannot find a page.

#### Not Connected
- Live web search, web browsing, and deep internet research are not available. The agent works only from connected mock APIs and stored memory.
- QuickBooks Online and Samsara fleet GPS are managed at the fleet office and are not directly connected. Read-only mirrors only.
- Grace Community Church internal systems, donation records, and pastoral counseling notes are not connected. Work from Ashley's notes only.
- Mom's medical portal, Claudette's hotel-employer systems, and JP's personal accounts are not connected.
- Insurance broker, CPA, and bank internal systems are not connected. Confirm by phone or email through the contacts on file.
