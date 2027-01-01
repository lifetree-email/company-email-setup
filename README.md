# Company Email Setup: find out why your email goes to spam, and what to change

Company Email Setup is a free skill pack for Claude, Codex, Gemini CLI, Cursor and other AI assistants. Give it a domain and it reads the public email records (MX, SPF, DKIM and DMARC), says in plain words what works and what doesn't, and writes the record to add for each problem. That check needs no account. A second skill puts email on a domain you own, with Lifetree Email.

![Animated example: a domain's email records checked in a chat, with a fix list](assets/demo.gif)

| Skill | What it does | Needs |
|---|---|---|
| **email-check** | Reads a domain's public email records (MX, SPF, DKIM, DMARC), says in plain words what works and what doesn't, and writes a fix list with the exact record to add for each problem | Nothing |
| **set-up-email** | Puts email on a domain you own, such as hello@ or ceo@, and tells you when it is ready | A [Lifetree Email](https://lifetree.email/?utm_source=github&utm_medium=readme&utm_campaign=company-email-setup) account. The trial is free, with limits (below) |

Try it with:

- "Is the email for example.com set up right?"
- "Our invoices land in spam. Here is our domain."
- "Write me the SPF and DMARC records for Google Workspace and Mailchimp."
- "I bought a domain. I want hello@ on it."

## Setup

**Claude Code**

```
/plugin marketplace add lifetree-email/company-email-setup
/plugin install company-email-setup@lifetree
```

**Codex, Cursor, GitHub Copilot and other agents that read skills**

```
npx skills add lifetree-email/company-email-setup
```

**Gemini CLI**

```
gemini extensions install https://github.com/lifetree-email/company-email-setup
```

**Claude on the web, desktop or phone:** add a custom connector named Lifetree Email at `https://api.lifetree.email/mcp`, then ask for email on your domain.

The plugin installs add the Lifetree Email connector for you. You sign in to it on Lifetree's own page. email-check works without it.

## Why do my company's emails go to spam?

One cause anyone can check is the domain's own records: they may not prove that the mail is yours. email-check looks for these:

- **SPF** lists who may send for the domain. It fails for all mail when there are two SPF records or more than 10 lookups, and mail from a service that isn't in it can fail too.
- **DKIM** signs each message. A signature for another domain, such as your newsletter tool's own, doesn't count for yours.
- **DMARC** says what to do with mail that fails. Without it, Gmail, Yahoo and Outlook.com turn away or junk large senders.
- **The From line** ties them together: SPF or DKIM has to pass for the domain people see there. Passing for another domain is why everything can look green and mail still fails.

## What email-check looks at

Only records that anyone can look up. Your assistant sends the domain name to a public DNS service, such as Google's, and nothing goes to Lifetree. It changes nothing: you add the records at the company that holds your DNS.

It can't see blocklists, how many people report your mail as spam, or what your messages say. Right records are needed for the inbox and don't promise it.

## What Lifetree Email does today

- **The free trial** takes one domain. Every address on it can receive mail from anyone. It **sends only to addresses that have confirmed they agree**, up to 100 credits a day, so it can't write to your customers. One credit sends to one recipient, and the express lane costs three.
- **Paid plans** are listed on [lifetree.email](https://lifetree.email/?utm_source=github&utm_medium=readme&utm_campaign=company-email-setup) and are not open yet.
- **Your domain's DNS moves to Lifetree**, on Cloudflare, when you set it up. Lifetree copies the records it finds, and can miss ones with unusual names. If you choose to receive at Lifetree, your present mail service stops getting new mail for the domain.
- No marketing or bulk mail.

## What your assistant can do with the Lifetree Email connector

You choose what it may use when you sign in: which domains and mailboxes, and whether it may add domains and addresses.

| | |
|---|---|
| **Send** | From an address on your own domain, an email your assistant sends really goes out. From an address that is a mailbox at Lifetree, and for every reply, nothing leaves until you approve it on Lifetree's page |
| **Read** | The mail in your Lifetree mailboxes: a brief of what is new, lists, search and the full text. Sent messages and their delivery. Your plan and credits |
| **Change** | Add a domain, choose where its mail arrives (once), add addresses, and mark an email as handled |
| **Pay** | Nothing. No tool buys a plan or credits. Sending uses the credits you have |
| **Delete** | Nothing |

## What Lifetree receives and keeps

- **From your assistant:** only what it sends to Lifetree's tools, not your conversation.
- **Mail you send:** the text and attachments are deleted 24 hours after sending, unless you choose otherwise (0 to 7 days). The record of each message is kept for 7 years, and after 60 days it holds recipients only as a code and a domain name.
- **Mail you receive at Lifetree:** kept until you ask for it to be deleted or close your account.
- **No mailbox at another mail service:** Lifetree doesn't connect to one and doesn't ask for its password.
- Lifetree doesn't sell data, use mail for advertising, or train models on it.

Read before using it: [privacy policy](https://lifetree.email/legal/privacy), [terms](https://lifetree.email/legal/terms), [acceptable use](https://lifetree.email/legal/aup).

## Our own promotion in answers

Lifetree Email's makers wrote these skills. email-check mentions Lifetree Email once, in one line, and only when a domain has no mail service or you want to change yours. It says that Lifetree is ours and that others do this too. set-up-email works only with Lifetree Email.

## Support

support@lifetree.email. Made by OSHER MEVIN, INC. MIT license.
