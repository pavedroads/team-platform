# The first five minutes

Production is built to go on without Pave, without GitHub and without the sign-in. If customers are served, you have time.

Tell a second person in one sentence what you see. If nobody answers, go on alone: to stop something, or to go back, one person is enough.

A link to `pavedroads.dev` does not open? Take the same path behind `https://pavedroads.github.io/company-handbook`.

| What you see | Go to |
|---|---|
| No page opens at all | [Nothing answers](#nothing-answers) |
| The pages open, but the sign-in does not work | [Nobody can sign in](#nobody-can-sign-in) |
| `pave` and the portal do not answer | [Pave is silent](#pave-is-silent) |
| People say yes, and nothing happens | [No yes goes through](#no-yes-goes-through) |
| Some apps of production wait or fail, and others are well | [One node of production is gone](#one-node-of-production-is-gone) |
| One app does worse than before | [An app fails](#an-app-fails) |
| A database is gone, or an app has forgotten everything | [A database is lost](#a-database-is-lost) |
| A key, a password or a laptop is gone | [A key may be known](#a-key-may-be-known) |
| Something was done in our name, and nobody of us did it | [A stranger is inside](#a-stranger-is-inside) |

## Nothing answers

1. Are you connected? The pages open only through SSH: [the door](machine.md#the-door).
2. On the computer, `machine status`. Seven lines have to say "Up". If not: `machine up`, then wait five minutes.
3. Seven are up, and the computer or the machine was restarted? Its clusters start by themselves within five minutes. If they did not: `power on` inside `clusters`. **It first stops all three clusters, production too, for some minutes.** Without a restart do not begin with it.
4. In all other cases: `machine check` on the computer, then `check` inside `clusters`. The first bad line names the part.

The data lies on the disks and stays there.

## Nobody can sign in

1. Look at [GitHub's own status](https://www.githubstatus.com). People sign in through GitHub. If GitHub is down, wait.
2. Only one person can't sign in: see [People](people.md#somebody-can-not-come-in).
3. Open `http://login.pavedroads.localhost:7080/realms/pavedroads/.well-known/openid-configuration`. A page full of words in brackets means that Keycloak answers: go to [The sign-in](sign-in.md#nobody-can-sign-in).
4. No such page? Keycloak or its database is down: `check` inside `clusters` says which one. The bare address says "not found" also when all is well, so do not test with it.

While this lasts nobody can say yes either. Production goes on.

## Pave is silent

1. Look at [GitHub's own status](https://www.githubstatus.com). Without GitHub no new version goes out: wait.
2. `check` inside `clusters`. Then [start Pave's programs again](machine.md#talk-to-a-cluster): in `pave` and, for the one that brings versions to the clusters, in `flux-system`.
3. An app has to go back now, or to stop: open `http://by-hand.production.pavedroads.localhost:7080` and touch your emergency key. [How it goes](https://pavedroads.github.io/company-handbook/do/go-back-by-hand/). **On 25 December 2026 no real person has such a key yet.** Without one, wait for Pave. It harms customers, and you can't wait? Then two things are left. The first: [block its image](#a-stranger-is-inside), and take its pods in production away, so that no new one starts. Nobody has tried that with a real app. The last one is `power off` inside `clusters`: it stops all of production.
4. A new version has to go out now: **not there yet either.** It waits for Pave.

The approval page still works. Everything that waited goes on when Pave is back.

## No yes goes through

1. `machine status`: is `approval` up? If not: `machine up`.
2. Open `http://approve.pavedroads.localhost:7080`. If it does not open, read the console: `machine compose logs approval`. "Waiting for the key" means: `machine key take`, and [the copy of its key](keys.md#the-copy-of-the-key-that-opens-the-approval-machine).
3. The page opens, but the check `approval` on GitHub stays open: see [An App of ours does not work](github.md#an-app-of-ours-does-not-work).

**While the approval machine is down, one alarm rings and no other:** [Nobody looks from outside](https://pavedroads.github.io/company-handbook/alarms/nobody-looks/), after an hour and a half at the latest. A small program on GitHub opens it, and Pave starts that program each hour. So somebody has to look at the figures in the portal every hour.

Never switch off a rule on GitHub to get a change through. That is what a stranger would ask you to do.

## One node of production is gone

Production stands on two nodes. Each app has copies on both, and each database stands on one of them. On 25 December 2026 we switched one off for eight minutes, and nobody could finish a payment for ten: [what happened, minute by minute](https://pavedroads.github.io/company-handbook/understand/when-something-is-down/#one-machine-of-production).

1. Inside `clusters`, Docker's list of containers has to name `k3d-production-server-0` and `k3d-production-agent-0`, both with "Up".
2. One is missing? **Start it within five minutes.** After that Kubernetes moves its programs to the other node. That one has no room for them, and then almost nothing answers. The program `k3d` in `/srv/tools` starts it, with its words `cluster start` and the name `production`. `power on` would stop all three clusters first.
3. The five minutes are over? Start it all the same. On that day the payments that had waited went through after two minutes, and all was well after four and a half.
4. **Never give the other node more memory with Docker alone.** Kubernetes goes on counting with the old number, and sends more programs away. We did it, and took it back.
5. Both are up again? Look where the copies of the apps stand. All copies of one app can be on the same node now. When one copy after the other starts anew, they stand on both again. No script in `platform-clusters` does that yet.

## An app fails

1. Something went live in the last hour: go back. One person is enough: [Go back a version](https://pavedroads.github.io/company-handbook/do/go-back-a-version/).
2. It harms customers, and there is no good version: [Stop something](https://pavedroads.github.io/company-handbook/do/stop-something/).
3. You have an alarm: its word has a page, such as [calls fail](https://pavedroads.github.io/company-handbook/alarms/calls-fail/).
4. All apps fail at once: it is not the app. Go to [Nothing answers](#nothing-answers).

## A database is lost

The copies lie outside the clusters, and for seven days the store lets nobody delete one. So take the time to read. **Only `down --with-data` takes them all away: never type that on such a day.**

1. `copies/back` inside `clusters`, with nothing behind it, says for every database whether it lives. It changes nothing.
2. `SILENT`: it does not answer, but its disk is still there. Nothing is lost. Look why it does not start, and take no disk away.
3. `LOST`, or `NEW` when an empty one stands in its place already: that line of the answer is what you type next. It says from when on everything is lost. It still changes nothing.
4. The same with `now` behind it brings the database back. A small one answers after a minute, under its old name, and nobody has to point an app to it. For `NEW` it is `now instead`: that takes the empty one away first.
5. Tell the team which minutes are lost. It is five at most, as long as the copies left until the end. If they had stopped before, it is everything since then, and an alarm has told Platform.

- **It was the sign-in?** Whoever was put out in the lost minutes is out again within ten minutes, because the list of who is out stands beside the database. [One line](https://github.com/pavedroads/platform-clusters/blob/main/copies/README.md) does it at once.
- **It was Pave's?** Its run records of the lost minutes still stand in the copy of the records. The next night Security hears that the two differ, and that is right.

Everything else about that day stands [beside the script](https://github.com/pavedroads/platform-clusters/blob/main/copies/README.md).

## A key may be known

Do not wait until you are sure. Go to [the first move for each key](keys.md#a-key-may-be-known).

## A stranger is inside

1. Put the person out whose account it is. Security does this alone: [Somebody has to go now](people.md#in-a-hurry).
2. Stop what the stranger can reach. Take the smallest switch that is large enough:

| Switch | What it stops | What goes on |
|---|---|---|
| [Stop one app](https://pavedroads.github.io/company-handbook/do/stop-something/) | that app | everything else |
| Block one image: one person of Security, on [the page for a bad hour](http://approve.pavedroads.localhost:7080/hurry/block). The clusters hear of it from `main` of [`blocked.yaml`](https://github.com/pavedroads/security-guardrails/blob/main/blocked.yaml), within five minutes. Pave or GitHub is down? See [below](#block-an-image-by-hand) | every new start of that image | a copy that runs already |
| Suspend the App `platform` on GitHub (an owner, in the settings of the organisation) | everything that Pave does on GitHub | production |
| `machine compose stop approval` | every new version in production, every alarm | production |
| Set Keycloak to [0 copies](machine.md#talk-to-a-cluster) | every sign-in, within five minutes | production |
| `power off` inside `clusters` | all three clusters, also production | the approval machine |
| `machine down` on the computer | everything | the data stays |

3. Delete nothing, and clean nothing. Write down what you saw, and when.
4. Speak about it. Do not write it into an issue, a board or a wiki: they are public.
5. Then go through [Keys](keys.md#a-key-may-be-known): everything the stranger could read counts as known.

### Block an image by hand

For the hour in which Pave or GitHub is down. Somebody from Platform does it inside `clusters`, in `/srv/clusters`. An image has a number: `sha256:` and 64 letters. Each pod of the app shows it in its line `Image`.

1. `blocked/add` with that number, and `R-` with the number of the run record if there is one. All three clusters refuse the image in the same second.
2. `blocked/ask` with the number says for each cluster whether it would start the image, and who runs it now. It starts nothing.
3. As soon as GitHub answers, the same line goes onto `main` of `blocked.yaml`: two people bring it in, one of them from Security. Without it an alarm asks after an hour why the line stands only here.
4. To take a block back: first the line leaves `main`, then `blocked/lift` with the number. While it still stands on `main`, the script refuses.

[Read the scripts](https://github.com/pavedroads/platform-clusters/blob/main/blocked/README.md) first.

## Not there yet

On 25 December 2026:

- Nobody has followed this page in earnest, but for "A database is lost": that was done three times with a database made for it. Pave, its database, the platform cluster, GitHub, our store of images, staging, the approval machine and one node of production were each away once, for ten minutes at most, and [the handbook says what went on](https://pavedroads.github.io/company-handbook/understand/when-something-is-down/#what-we-have-seen). Scripts made for that day stopped them and started them again, not somebody with this page. The next time somebody follows the page meanwhile: [the calendar](calendar.md) has a day for it.
- When one node of production is gone, the other one has no room for its programs. Kubernetes has to be told how much memory a node needs for itself. That is not done yet.
- Nobody has the emergency key. The door for it stands, and a practice app went back through it in two seconds, with a key made for the test.
- A new version without Pave has no way yet.
- An image was blocked by hand in all three clusters and freed again, with a number that no image has. Nobody has done it with GitHub really down.
- When the whole computer is off, nobody is called. A small program at GitHub looks for that. GitHub's own clock should start it, but comes hours late or not at all. So Pave starts it each hour, and Pave is off then too.
