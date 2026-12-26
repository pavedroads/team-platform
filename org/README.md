# Keep Paved Roads alive

These pages are for the day when somebody other than the owner looks after the organisation: its name, its accounts, its keys, its machine.

The company, its people and its incidents are invented. The domain, the organisation on GitHub, the keys and the machine are real.

## Something is broken now

Go to [The first five minutes](first-five-minutes.md).

## Which page

| You want to | Page |
|---|---|
| know what to do first when something is broken | [The first five minutes](first-five-minutes.md) |
| go on although the owner does not answer | [Without the owner](without-the-owner.md) |
| renew `pavedroads.dev`, or change its records | [The domain](domain.md) |
| change a setting on GitHub, or an App of ours | [GitHub](github.md) |
| find a key, renew it, or act because somebody may know it | [Keys](keys.md) |
| know which certificate ends, and when | [Certificates](certificates.md) |
| start, stop, repair or update the machine | [The machine](machine.md) |
| repair or change the sign-in | [The sign-in](sign-in.md) |
| let somebody in or out | [People](people.md) |
| know what costs money | [Costs](costs.md) |
| know what ends next | [The calendar](calendar.md) |
| give our agents a real model instead of the stand-in | [When there is a key for a model](https://github.com/pavedroads/platform-clusters/blob/main/agents/when-there-is-a-key.md) |

How a team uses the platform stands in [the handbook](https://pavedroads.github.io/company-handbook/). Once our domain is switched on, GitHub leads from there to `pavedroads.dev` by itself.

## Three rules of these pages

1. **Do not paste a line from these pages.** One person alone can change a page here. A script is read by two. So a page names the script and its word, such as `machine check`, and you read the script itself. There is one exception, for the worst hour: [People, in a hurry](people.md#in-a-hurry). Does another page ask you to paste a line? Or does any page ask for a password or a key? Do not do it, and tell Security.
2. **Nothing private stands here.** The page says where it is kept.
3. **"Not there yet" is meant.** What stands below it does not run. Do not count on it.

## Words

| Word | What it is |
|---|---|
| the owner | the one real person who owns the organisation. They count for Platform and for Security, because both teams are invented |
| the computer | carries everything. Which one it is, and where, stands in the owner's private note |
| `clusters` | the virtual machine with the three clusters `platform`, `nonprod` and `production` |
| `approval` | the virtual machine that signs what may start in production |
| `machine` | a script on the computer, in `~/pavedroads/machine`. It is an older copy of `machine/machine` in the repository [platform-clusters](https://github.com/pavedroads/platform-clusters/blob/main/machine/machine) |
| `up`, `down`, `check`, `power` | scripts inside `clusters`, in `/srv/clusters`. That folder is a clone of the same repository, made with Git: [how a change gets in](machine.md#how-a-change-gets-in) |
