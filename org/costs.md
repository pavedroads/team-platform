# Costs

Today the organisation pays for one thing: the domain. The computer and its power are the owner's. Nothing starts to cost money by itself, as long as [the budget](#look-at-it-twice-a-year) on GitHub is 0.

## What costs nothing

| What | Why |
|---|---|
| the organisation on GitHub | plan Free, without a paid seat |
| builds, images, the site, signatures | free for public repositories |
| our one private repository, `security-scanning-results` | Free holds $12 of computing and 500 MB of storage a month for private ones |
| everything that runs in the clusters | open source, on a computer of our own |
| certificates | Let's Encrypt, and our own |

## What costs money, and when

| What | When | How much |
|---|---|---|
| the domain | again by 24 December 2028 | look in the account at the registrar |
| the computer and its power | every day | the owner pays. No figure stands here |
| GitHub Team | when a private repository needs rules, or the rules have to stand for all repositories at once | $4 for each person and month |
| GitHub Enterprise Cloud | when a private repository needs signed proofs | $21 for each person and month |
| the search for leaked keys in private repositories | on top of Team | look at GitHub's page of prices |
| a key for a language model | when our agents are to work for real. Today a stand-in answers | by use. An agent stops at £2 a task. Its tests before the first real work are 226 tasks, so £452 at most. Set a limit at the maker first |
| telephone and SMS for alarms | when an issue on GitHub does not wake anybody up | by use |
| a key service outside the computer | when somebody else's money or data depends on us | by use |
| two more computers, each in a place of its own | when payments have to go on while one of them is down. [This is how it would look](https://pavedroads.github.io/company-handbook/understand/high-availability/) | once |

Prices from [GitHub](https://github.com/pricing), seen on 25 December 2026. The budgets in the files of the teams are invented, and nobody pays them.

## Before you buy something

1. Ask whether a free way is good enough for a demo. So far it was.
2. Write a decision into [the wiki of Platform](https://github.com/pavedroads/team-platform): what, how much, and until when.
3. Write its last day into [calendar.yaml](calendar.yaml).

## Look at it twice a year

GitHub, settings of the organisation, Billing: what was used, and is the budget 0 with "Stop usage when budget limit is reached"? Without that, use beyond what is included [is charged](https://docs.github.com/en/billing/reference/product-usage-included).

## Not there yet

On 25 December 2026 each budget of the organisation is 0 and stops all use beyond it. No program looks at that: a person does, twice a year.
