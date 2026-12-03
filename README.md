# Sturdwell

A multi-tenant CRM for small agencies and service businesses. Leads, pipeline, follow-ups, customers, appointments, email outreach, LinkedIn content, quotes and invoices, and team leave all live in one workspace, and each business that uses it gets its own.

**Live:** [sturdwell.com](https://sturdwell.com), used in production by several businesses
**Code:** private, because it's a live product holding customer data. I'm happy to walk a reviewer through the code or give temporary read access on request.

The screenshots come from a local copy loaded with the project's invented sample data, not from a real workspace.

![Dashboard](docs/dashboard.jpg)

## What it does

- **Leads.** Server-side search, filters kept in the URL, sorting and paging. Possible duplicates are matched on email and on phone (ignoring formatting and country prefix). Deleted leads go to a recycle bin with their notes and history. If two people edit the same lead, the second save is stopped and told what changed instead of silently overwriting it.
- **CSV import and export.** Columns are matched automatically, and nothing is written until the user has seen a preview of what will be created, what already exists and which lines cannot be imported and why. Exports match exactly what is on screen.
- **Pipeline.** A drag-and-drop board with custom stages per workspace.
- **Notes, follow-ups and a communication log** on every lead and customer, plus a full activity history.
- **Appointments** with a public booking page per workspace. Slots respect each person's working hours and leave.
- **Email outreach.** Campaigns sent from the workspace's own mailbox, at most one email a minute within working hours, with tracked links, unsubscribe and a suppression list.
- **Lead finder.** Background jobs search for businesses that fit a workspace's chosen service lanes and add them as leads with the reasons they matched.
- **Social.** LinkedIn post planning, tracked links, a Friday report emailed to each person, and AI research that suggests post ideas with their source links.
- **Billing.** Quotes, invoices and manual payments, limited to owners, admins and managers.
- **People.** Team directory, working hours, annual leave balances and leave approvals.
- **Reports.** Leads created, accounts won, revenue and conversion over any period, with CSV export.
- **Developer API.** A versioned REST API (`/api/v1`) with per-workspace API keys and an IP allow-list, used by automations such as n8n.

| Leads | Pipeline |
|---|---|
| ![Leads](docs/leads.jpg) | ![Pipeline](docs/pipeline.jpg) |

| Lead | Reports |
|---|---|
| ![Lead detail](docs/lead-detail.jpg) | ![Reports](docs/reports.jpg) |

## How it's built

- **Server:** Node.js and Express, Prisma on MySQL 8 (39 models), Zod validation on every input. The code is split into 20+ feature modules (leads, pipeline, outreach, social, billing, appointments, employees, AI, webhooks and others), each with its own routes, service and validation.
- **Multi-tenancy:** every query is scoped to the signed-in workspace, and role-based permissions (owner, admin, manager, salesperson) are checked on the server.
- **Security:** bcrypt passwords, HttpOnly cookie sessions, helmet, rate limits on sign-in and public endpoints, and email verification. Each workspace's own API keys (AI providers, mailbox, LinkedIn and others) are encrypted with AES-256-GCM, shown only as their last four characters, and never used by another workspace.
- **AI:** one provider-neutral client for OpenAI and Anthropic with web search. Each workspace chooses its provider and pays with its own key.
- **Background work:** a worker runs lead finder jobs, outreach sending windows, follow-up reminders and scheduled reports. Outbound fetches go through a guard that blocks private network addresses.
- **Front end:** React, React Router and Tailwind, built with Vite, with a small chart and animated-number kit of my own.
- **Tests and CI:** 355 server tests across 24 files, run with Node's test runner against a real MySQL database, plus a browser end-to-end test. On every pull request, GitHub Actions runs the tests and checks that the migrations match the schema using a shadow database.
- **Deploy:** merging to main builds Docker images, pushes them to GitHub Container Registry, runs the migrations and rolls the app out on a Linux server. A nightly backup job keeps 14 days of database and file copies, and a restore has been tested.

## Stack

JavaScript · Node.js · Express · Prisma · MySQL · Zod · React · Tailwind CSS · Vite · OpenAI API · Anthropic API · Docker · GitHub Actions · Nginx

## My role

Built in a small team. I led the product and architecture and built the multi-tenant workspace model, encrypted per-workspace integrations, AI layer, lead finder, email outreach, social module, appointments and booking page, billing, people and leave, reports and charts, the developer API, the deploy pipeline and backups.
