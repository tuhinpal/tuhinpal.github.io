---
name: RevenueBee.ai
slogan: AI Revenue Agents on an AI-native CRM
description: RevenueBee.ai is an AI-native CRM with two AI revenue agents, Max and Grace. They find revenue opportunities, sell, follow up, answer business calls and handle billing questions across phone, email, website chat and WhatsApp, inside the rules and approvals the business sets.
website: https://revenuebee.ai?utm_source=portfolio_tuhin&utm_medium=portfolio_tuhin&utm_campaign=portfolio_tuhin
logo: /images/works/revenuebee/logo.png
role: Technology Lead & Full Stack Developer
seoKeywords: revenuebee, revenuebee.ai, ai native crm, ai crm, ai revenue agents, ai sales agent, ai receptionist, ai voice agent, stripe crm, paddle crm, shopify crm, failed payment recovery, churn prevention, omnichannel inbox, whatsapp crm
published: 19 December 2026
lastUpdated: 19 December 2026
tldr:
  [
    "Led the engineering of the whole product, from the first commit to production.",
    "Built the AI-native CRM that fills itself from Stripe, Paddle and Shopify data instead of manual entry.",
    "Built the AI agents with per-job autonomy levels, human approvals and outreach limits.",
    "Built real-time AI voice agents for inbound and outbound business calls.",
    "Built one inbox for phone, email, website chat and WhatsApp, with an embeddable chat and voice widget.",
    "Built Insights: revenue recovered, retained and generated, conversation quality review, and coaching for both AI and human team members.",
    "Shipped a public REST API, a TypeScript SDK, developer docs and a landing site in five languages.",
  ]
---

## What is RevenueBee.ai?

RevenueBee.ai is an AI-native CRM with AI revenue agents built in. A traditional CRM stores what your customers did and waits for a person to act on it. RevenueBee reads the same data, decides what is worth doing, and then does the work: it follows up on a trial, chases a failed payment, answers the phone, replies to a chat and opens a task for a human when a human is the right answer.

The two agents are called Max and Grace. A business picks one, gives it a tone, and switches on the jobs it should do.

![RevenueBee dashboard](/images/works/revenuebee/dashboard.webp)

## How it is started?

After Devi and Bookeeping.ai, we kept seeing the same thing in small businesses. The revenue was already there in Stripe: trials that never converted, cards that failed, customers who went quiet. Nobody had the time to follow up, and nobody wanted to keep a CRM up to date by hand. So together with [Danish Soomro](https://www.linkedin.com/in/danishsoomro/) we started building a CRM that fills itself from payment data and has agents that act on it. The first commit landed in September 2026.

## What is the tech stack?

RevenueBee is written in TypeScript end to end. The web app is built with React and Tailwind CSS, the backend runs on Node.js with PostgreSQL, and the landing site is built with Next.js. We use Stripe for billing, Twilio for phone, and Google Cloud and Cloudflare as infrastructure providers.

## A CRM that fills itself!

Connect Stripe, Paddle or Shopify and RevenueBee builds the contact list for you: who pays, who is on a trial, whose payment failed, who cancelled and who is a VIP. Conversations from every channel attach to the same contact, so the agents and the team see one history.

An agent can have an opinion about a customer, but it can never overwrite what actually happened.

## AI jobs, not a chatbot!

Work is organised as jobs under four goals: Recover, Retain, Grow and Engage. Failed payment recovery, trial conversion, upsell, churn prevention, win-back, onboarding, review and referral requests are all separate jobs that can be switched on one by one.

Each job has its own level of autonomy. The agent can hand the work to a human, draft it and wait for approval, or act on its own within limits. Every draft comes with a "Why did I do this?" explanation, and one click turns an approval into a rule for similar tasks.

![A task drafted by Grace](/images/works/revenuebee/tasks.webp)

## AI voice agents!

A business can buy a phone number inside RevenueBee and put an agent on it in a few minutes. The agent answers 24/7, recognises existing customers from the CRM, qualifies new leads, uses tools during the call and transfers to a person when it should. Calls are recorded, transcribed and reviewed.

This was the hardest part to build, because a phone call has to feel natural in real time. The same agent can be tested from the editor before it goes live.

![Voice agent editor](/images/works/revenuebee/voice-agent.webp)

## One inbox for every channel!

Phone calls, emails, website chats and WhatsApp messages land in one inbox. The agents and the team work in the same threads, so a human can take over a conversation at any point and hand it back later. The chat widget is a small embeddable script that also supports voice from the browser.

![Unified inbox](/images/works/revenuebee/inbox.webp)

![Website chat agent](/images/works/revenuebee/chat-agent.webp)

## Insights and coaching!

Insights answers one question first: what did the work bring in? Revenue is split into generated, recovered and retained, and it is counted by deterministic rules on verified payment events, never by an AI guess. Estimated hours saved are shown separately from measured money.

On top of that, every conversation is reviewed for quality, objections, complaints and buying signals. The same review scores human team members and AI agents, and turns into shoutouts and coaching suggestions.

![Insights](/images/works/revenuebee/insights.webp)

## Safety and human control!

Letting an AI talk to your customers only works if you can trust the limits around it, so a lot of the engineering went here.

- Stripe access is read-only by default
- Permissions and limits are enforced by the software, not left to the AI
- Each job has its own autonomy level and can be switched off on its own
- Outreach limits cap how often a customer can be contacted
- Text inside an incoming email or chat cannot override the agent's instructions
- Every decision, message and tool call is logged and open for review

## For developers

RevenueBee has a public REST API, a TypeScript SDK and docs at [docs.revenuebee.ai](https://docs.revenuebee.ai). You can upsert contacts, send events from your own product, manage goals and tasks, and mint credentials for chat and calls.

## Billing model

There is a free plan for using the CRM by hand, with trial credits to try an agent. Paid plans start at $99 per month for solo founders and $199 per month for teams, with monthly AI credits and allowances for calls, emails and WhatsApp messages included. [Give it a try today](https://revenuebee.ai?utm_source=portfolio_tuhin&utm_medium=portfolio_tuhin&utm_campaign=portfolio_tuhin).
