# The calendar

[calendar.yaml](calendar.yaml) names everything that ends or needs another look: the day, who looks, and the page that says what to do. The next one stands on top.

## Something is due

1. Open the page that its line names.
2. Do it, or decide that it can wait, and why.
3. Write the next day into its line. With `every`, that is one round later. Something that is over: take the line out.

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
- Each image of ours has a month in its own card, in [images](https://github.com/pavedroads/images). Pave acts 90 days before.

## Add a line

A short name, then `what`, `day`, `who` (`platform` or `security`), `page`, and `source`: where the day comes from. Add `every` when it comes back.

## Not there yet

On 25 December 2026 Pave does not read this file. It reads the last days of partners, exceptions, guests and images each morning, and nothing else. So somebody from Platform reads this file on the first Monday of each month.
