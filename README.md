# Company Email Setup

Find out why a domain's email lands in spam, and what to change. Two skills for your AI assistant:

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

Adding this plugin also adds the Lifetree Email connector, which set-up-email uses. You sign in to it on Lifetree's own page. If you have no account yet, you make one there with your email address: no password and no card. email-check works without it.

For other AI apps, see the [setup steps on GitHub](https://github.com/lifetree-email/company-email-setup).

## What email-check looks at

Only records that anyone can look up. For that, your assistant sends the domain name, and nothing else, to a public DNS service: Google Public DNS (dns.google), or the DNS tool it already has. Nothing goes to Lifetree. email-check changes nothing: you add the records at the company that holds your DNS.

It can't see blocklists, how many people report your mail as spam, or what your messages say. Right records are needed for the inbox and don't promise it.

## What Lifetree Email does today

- **The free trial** takes one domain. Every address on it can receive mail from anyone. It **sends only to addresses that have confirmed they agree**, up to 100 credits a day, so it can't write to your customers. One credit sends to one recipient, the express lane costs three, and an attachment over 1 MB costs more.
- **Paid plans** are listed on [lifetree.email](https://lifetree.email/?utm_source=github&utm_medium=readme&utm_campaign=company-email-setup) and are not open yet.
- **Your domain's DNS moves to Lifetree**, on Cloudflare, when you set it up. Lifetree copies the records it finds, and can miss ones with unusual names. If you choose to receive at Lifetree, your present mail service stops getting new mail for the domain.
- **No bulk mail:** the connector doesn't send it, and Lifetree bans mail to people who didn't ask for it.
- You must be 18 or older.

## What your assistant can do with the Lifetree Email connector

You choose what it may use when you sign in: which domains and mailboxes, and whether it may add domains and addresses. You can take that back at any time in your Lifetree account.

| | |
|---|---|
| **Send** | From your own domain on Lifetree, an email your assistant sends really goes out. The skill shows it to you and waits for your yes each time. From a mailbox you connected from elsewhere, and for every reply, nothing leaves until you approve it on Lifetree's page |
| **Read** | The mail in your Lifetree mailboxes and in mailboxes you connected: a brief of what is new, lists, search and the full text. The messages you sent and their delivery. Your domains and whether they are ready. Your plan, credits and sending counts |
| **Change** | Add a domain, choose where its mail arrives (once), add addresses, and mark an email as handled, which leaves it out of the next brief |
| **Pay** | Nothing. No tool buys a plan or credits. Sending uses the credits you have |
| **Delete** | Nothing |

## What Lifetree receives and keeps

- **From your assistant:** only what it sends to Lifetree's tools, not your conversation.
- **Your account:** your email address and account name, the devices you are signed in on with their approximate place, which AI tools you connected and what you allowed them.
- **Mail you send:** the text and attachments are deleted 24 hours after sending, unless you choose otherwise (0 to 7 days). The record of each message is kept for 7 years, and after 60 days it holds recipients only as a code and a domain name.
- **Mail you receive at Lifetree:** kept until you ask for it to be deleted or close your account.
- **A mailbox you connect:** its password, sealed, until you remove it. Its mail stays where it is. A draft from it waits up to an hour for your approval and is then deleted.
- **Your domains:** their names, DNS status, and counts from DMARC reports.
- **Technical logs:** the address of each request, browser details and IP address, for up to 7 days. They never hold the content of mail.
- **Who else handles it:** Cloudflare runs the servers, the mail and the DNS. Google, only if you choose to sign in with it. Mail you send goes to the mail servers of the people you write to.
- Lifetree doesn't sell data, use mail for advertising, or train models on it.
- To see, correct, export or delete your data, or to close your account, write to privacy@lifetree.email.

Read before using it: [privacy policy](https://lifetree.email/legal/privacy), [terms](https://lifetree.email/legal/terms), [acceptable use](https://lifetree.email/legal/aup).

## Our own promotion in answers

Lifetree Email's makers wrote these skills. email-check mentions Lifetree Email once, in one line, and only when a domain has no mail service or you want to change yours. It says that Lifetree is ours and that others do this too. set-up-email works only with Lifetree Email.

## Support

support@lifetree.email. Made by OSHER MEVIN, INC. MIT license.
