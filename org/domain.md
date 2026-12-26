# The domain

`pavedroads.dev` ends on **24 December 2028**. It was bought at GoDaddy on 24 December 2026, for two years. The owner renews it.

## Renew it

1. Do it from 24 November 2028 on. The way into the account at GoDaddy stands in [the owner's private note](without-the-owner.md#what-the-owners-private-note-has-to-hold).
2. Look at the price there before you pay.
3. Write the new last day into [calendar.yaml](calendar.yaml) and at the top of this page.

**The day has passed? Renew it before day 26.** Afterwards somebody else can take the name.

| Days after the last day | What happens |
|---|---|
| 5 | the site stops, and every link to it |
| 18 | to renew costs a fee on top |
| 26 | others can bid for the name |
| 30 | **has somebody bid? Then we can't renew it any more** |
| 72 | the name leaves our account |

These days are GoDaddy's own, read on 25 December 2026: [after the last day](https://www.godaddy.com/en/help/renewing-my-expired-domain-name-609) and [the auction](https://www.godaddy.com/en/help/timeline-for-godaddy-auctions-expired-domains-42743). What the account shows for our name wins.

**What stops without the domain:** the site with the handbook, and every link to it. The platform itself uses other names and goes on.

## The records

| Name | Type | Value | What for |
|---|---|---|---|
| `_github-pages-challenge-pavedroads` | TXT | GitHub shows it in step 1 | proof for the site. It stays for ever |
| GitHub shows it in step 2 | TXT | GitHub shows it in step 2 | proof of the organisation |
| the bare name | A | `185.199.108.153` | the site |
| the bare name | A | `185.199.109.153` | the site |
| the bare name | A | `185.199.110.153` | the site |
| the bare name | A | `185.199.111.153` | the site |
| the bare name | AAAA | `2606:50c0:8000::153` | the site |
| the bare name | AAAA | `2606:50c0:8001::153` | the site |
| the bare name | AAAA | `2606:50c0:8002::153` | the site |
| the bare name | AAAA | `2606:50c0:8003::153` | the site |
| `www` | CNAME | `pavedroads.github.io` | `www` leads to the site |
| the bare name | CAA | `0 issue "letsencrypt.org"` | nobody else may make a certificate for us |
| the bare name | TXT | `v=spf1 -all` | nobody sends mail in our name |
| `_dmarc` | TXT | `v=DMARC1; p=reject;` | mail that says it is from us is thrown away |

GoDaddy writes the bare name as `@`.

## Set them, in this order

**First the two proofs, then the addresses.** An address record says "GitHub serves this name". Without the proof, anybody on GitHub can give our name to a site of their own, and our visitors see their page. With the proof only our organisation can.

1. GitHub, settings of the organisation, **Pages**, "Add a domain". Write the TXT record that it shows. Wait up to a day, then "Continue verifying" and "Verify".
2. GitHub, settings of the organisation, **Verified and approved domains**, "Add a domain". Again one TXT record, again "Verify". This can take three days.
3. GitHub, settings of the repository `company-handbook`, **Pages**, custom domain: `pavedroads.dev`.
4. At GoDaddy, take away the records that GoDaddy made for the bare name and for `www`. With them GitHub may get no certificate.
5. Write all other records of the table.
6. Wait up to a day. Then tick "Enforce HTTPS" in the settings of `company-handbook`.

You are done when `https://pavedroads.dev` and `https://www.pavedroads.dev` both show the handbook.

## Never

- Never take away the first proof, and never the domain in the settings of `company-handbook` while the address records stand.
- Never write a record for all names (`*`). GitHub [warns](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/verifying-your-custom-domain-for-github-pages): with it a stranger can take a name of ours, proof or not.
- Never let the running demo answer at `pavedroads.dev`. The site is public, the demo is not.

## An address of its own for the demo

Today the demo answers at `pavedroads.localhost:7080`, and only through [the door](machine.md#the-door). Whoever wants a real address needs three things: a private network between the laptops and the computer, a certificate, and a yes from Security.

- The address stands as `ADDRESS` in [settings.env](https://github.com/pavedroads/platform-clusters/blob/main/settings.env). Some files can't read it and carry it themselves. A test compares them, so change them all in one pull request. Then [bring it in](machine.md#how-a-change-gets-in).
- Afterwards everybody has to make new passkeys. A passkey belongs to its address.

## Not there yet

On 25 December 2026 **none of these records is set**. The name still leads to GoDaddy's own addresses. Until that changes, the address of the handbook is `https://pavedroads.github.io/company-handbook`.
