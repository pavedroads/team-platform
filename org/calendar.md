# The calendar

[calendar.yaml](calendar.yaml) names everything that ends or needs another look: the day, who looks, and the page that says what to do. The next one stands on top.

## Pave reminds you

Every morning at eight Pave reads `calendar.yaml` from `main` and opens a card for each line that is near. Within the hour it stands in the Inbox of the team in `who`. Platform's cards are issues [in this repository](https://github.com/pavedroads/team-platform/issues), Security's are [in `company-org`](https://github.com/pavedroads/company-org/issues).

| When | What comes |
|---|---|
| 30 days before the day | one card: what it is about, the day, and the page that says what to do |
| 7 days before | the same, for what comes back sooner than every two months |
| the morning after the day, when nobody moved it | one more card, which says that it is late |

The same line with the same day never gives a second card. A new day gives a new one.

**A card calls nobody.** GitHub tells you of it only when you watch the repository: press "Watch" once in [team-platform](https://github.com/pavedroads/team-platform), and once in [company-org](https://github.com/pavedroads/company-org).

## Something is due

1. Open the page that its line names.
2. Do it, or decide that it can wait, and why.
3. Write the next day into its line. With `every`, that is one round later. Something that is over: take the line out.
4. Close the card.

**"No day known"** means that the maker names none. Then `day` is the day on which we look again.

## The ones that hurt

| When | What | If nobody does it |
|---|---|---|
| now | the records of the domain | no site at our own address, and a stranger could take the name on GitHub once it points there without proof |
| 11 January 2027 | the list of who is on call | the two of that week stay on call, week after week |
| 28 February 2027 | Kubernetes 1.35 | no more mends for known flaws |
| 25 December 2027 | the certificates of the clusters | the clusters stop. One restart from 28 August on is enough |
| 24 December 2028 | the domain | the site is gone, and later the name |

Kubernetes 1.36 would only help until 28 June 2027. Before you choose the next version, look at which one OpenRiti is tested with. A new version comes only when you [build the clusters again](machine.md#build-the-clusters-again), so plan a day for it.

## Older than their makers want

cert-manager 1.19 and External Secrets 2.0 get no mends any more. We run them because OpenRiti tests with them. OpenRiti itself runs here as a preview, `v1.4.0-m.4`, and Kyverno as a release candidate. So each month somebody looks whether the real release is out, and moves to it.

## What is not in this file

- A partner, an exception and a guest have a last day in their own file.
- Each image of ours has a month in its own card, in [platform-images](https://github.com/pavedroads/platform-images). Pave acts 90 days before.

## Add a line

A short name, then `what`, `day`, `who` (`platform` or `security`), `page`, and `source`: where the day comes from. Add `every` when it comes back, such as `2 weeks`, `1 month` or `1 year`.

## Not there yet

The first two cards came on 25 December 2026. No day has passed yet, so only a test has seen a late one.

Nobody checks this file when it changes. When Pave can't read a line, only its own log names that line, and no card comes for it. All the others still have theirs. So look twice at a line that you change: `day` is written as `2027-01-20`, and a `what` with a colon in it stands between quotes.
