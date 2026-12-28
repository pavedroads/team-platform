# The machine

One computer carries two virtual machines. `clusters` holds the three clusters. `approval` signs what may start in production, and sends the alarms. Which computer it is stands in [the owner's private note](without-the-owner.md#what-the-owners-private-note-has-to-hold).

`machine` is a script on the computer. `up`, `down`, `check` and `power` are scripts inside `clusters`, in `/srv/clusters`. [Where they lie](README.md#words). `machine`, `up` and `power` say what they can do when you give them a word that they do not know. **Never try that with `down`: it deletes at once.**

## Is it well?

1. `machine status`: seven lines, each with "Up".
2. `machine check` tries the walls from outside and from inside. The last line has to say "All is well."
3. `machine ssh clusters`, then `check` there. No line may say `BAD`.

## After a restart of the computer

You typed `machine down` before? Then everything stays off until you type `machine up`. You did not? Then Docker starts both machines by itself.

`machine up` ends after 20 seconds and says "ready". That means the machines, not yet the pages: customers can pay after about two minutes, and every program runs after about four. Until then a page says "Not there right now". Then go through "Is it well?" above.

- Fewer than seven are up: `machine up`. It is safe to repeat, and leaves alone what is well.
- `check` is good, but one program has a copy fewer than it should: wait. Kubernetes wanted to make that copy before Kyverno was up, was refused, and asks again, later each time. On 25 December 2026 it was the second copy of the door for staff, and it came after 13 minutes. The first one serves meanwhile.
- All are up, but no page opens: `power on` inside `clusters`. The clusters are up, but the names inside them are broken until this has run. **It first stops all three clusters, production too, for some minutes.** The machine does this by itself after each start, so you need it only when that did not work.

## Before you restart the computer

The computer gives Docker 90 seconds to stop. The clusters needed 84 of them on 25 December 2026, and may need 125. So stop them first.

1. `machine down`, about a minute and a half. It has ended when the last network is removed.
2. Restart the computer.
3. `machine up`, 20 seconds. Four minutes later "Is it well?".

**Forgot the first step?** Then nothing is lost either. A database ends within ten seconds. One that has no time for that reads again what it wrote down last, and goes on. The one on the second node of production does that after each stop, and it takes a second.

Only one machine has to restart? `machine restart clusters` or `machine restart approval`.

The machine stops and starts its clusters by itself because `power install` has run there. `up` runs it again when you [build the clusters again](#build-the-clusters-again).

## The door

No port is open to any network. You come in through SSH:

1. Your SSH program carries port 7080 of the computer to yours, for `127.0.0.1` and for `::1`.
2. Open `http://pavedroads.localhost:7080`. That page leads to all others.

Somebody who needs only the pages gets a key that opens this door and nothing else. The owner adds it on the computer, with `restrict`, `port-forwarding` and a `permitopen` for port 7080 alone. How to reach the computer stands in the private note.

## Up, down, restart

| You want | Word | Good to know |
|---|---|---|
| start everything | `machine up` | safe to repeat. What is well stays as it is |
| stop everything | `machine down` | the disks stay |
| stop one | `machine compose stop approval` | or `clusters`. `machine up` starts it again |
| restart one | `machine restart clusters` | or `approval` |
| read the console of one | `machine compose logs approval` | or `clusters` |
| stop only the clusters | `power off`, later `power on` | inside `clusters` |
| a shell in one | `machine ssh clusters` | or `approval` |

**Never** `machine compose down -v`: it deletes both disks, and the key of the approval machine.

## How a change gets in

A merged pull request in [platform-clusters](https://github.com/pavedroads/platform-clusters) changes nothing here by itself. Inside the machine `clusters` the folder `/srv/clusters` is a clone of that repository. Each time, in that folder:

1. Bring it up to `main` with Git.
2. The step that the page names, such as `up programs`.
3. `check`.

Without step 1 the script runs with the old files and says that all is well.

A change in the folder `machine/` is for the computer itself. No clone lies there: fetch the repository with Git first, then use the script in it.

## Talk to a cluster

Inside `clusters` the program `kubectl` lies in `/srv/tools`. Your shell does not look there, so name the whole path. Each cluster has a context: `k3d-platform`, `k3d-nonprod`, `k3d-production`.

| Program | Context | Namespace | Deployment |
|---|---|---|---|
| Keycloak, our sign-in | `k3d-platform` | `sign-in` | `keycloak` |
| `people`, lets people in and out | `k3d-platform` | `sign-in` | `people` |
| Pave: how much of the calls a new version gets | `k3d-platform` | `pave` | `pave-releases` |
| Pave: brings versions into the clusters | `k3d-platform` | `flux-system` | `pave-cells` |
| Pave: answers the command and the portal | `k3d-platform` | `pave` | `pave-api` |
| the portal | `k3d-platform` | `openriti-control-plane` | `backstage` |
| the letterbox of production, takes a secret to its app | `k3d-production` | `openbao` | `letterbox-production` |
| the other two letterboxes | `k3d-nonprod` | `openbao` | `letterbox-development`, `letterbox-staging` |

With 0 copies a program stands still, with 1 it runs. To start one again: 0, then 1. Never 2: two would write at once.

## Build the clusters again

`down`, then `up`, inside `clusters`. It takes about ten minutes, and it is the last way out. The files in `/srv/secrets`, the copies of data and our images stay.

- **Comes back:** the databases, but for their last minutes. `up` brings those of Pave and of the sign-in back from their copies. Those of the apps come with one line each: [A database is lost](first-five-minutes.md#a-database-is-lost).
- **Gone for good:** all secrets in the key services there, all lines and figures.
- **`down --with-data` deletes the copies too.** Never type that one, unless nothing here shall ever come back.

Afterwards:

1. An owner makes [a new key for the App `platform`](github.md#an-app-needs-a-new-key). So do not begin without an owner.
2. `up letters`. If it prints a public half, that goes into `letterbox/keys/` of [platform-clusters](https://github.com/pavedroads/platform-clusters) by a pull request, and into a new version of the command `pave`.
3. `copies/back`, and then one line for each database of an app that says `NEW`.
4. Every team sets its secrets again. The passkeys for a yes stay: they lie on `approval`.

## Before a risky change

`machine snap clusters before-the-change` takes a picture of the disk. The machine is off for a moment. `machine back` brings that disk back, `machine drop` throws the picture away.

- The picture lies on the same disk. It helps against a bad change, not against a broken disk.
- Never go back on `approval` once real people have said yes there. It would forget passkeys and every yes since then. Did it happen anyway? The sign-in notices it: whoever was put out since then stays out by a line by hand, and the log of the program `people` says who. Put them out on [the page](http://approve.pavedroads.localhost:7080/hurry/out) once more.

## Copies of data

Databases and files of apps are copied into a box of their own. For seven days nobody can change or delete a copy there. A change leaves its database after four minutes at the latest, and a whole copy is made every night. How one comes back: [A database is lost](first-five-minutes.md#a-database-is-lost).

**Once a month somebody tries it.** `copies/try` inside `clusters` brings a copy back beside its database, compares, and takes it away again. The database goes on working. Do it for the one of Pave, the one of the sign-in and one of an app. On 25 December 2026 all three kinds came back, those of the sign-in and of two apps within a minute each.

**That box lies on the same disk.** If the disk of the computer dies, the data and its copies are both gone. What is not lost: everything on GitHub.

## The disk is full

1. `machine disk clusters` shows the size and the pictures. Throw old pictures away first.
2. Inside `clusters` the large folders are `/var/lib/docker`, `/srv/store`, `/srv/signed-store` and `/srv/files`.
3. **Never delete by hand in `/var/lib/docker`.** The disks of the three clusters are in there, with the databases of the apps. Nor in `/srv/signed-store`: an app whose image is missing there does not start again.

## Updates

| What | How it gets a new version |
|---|---|
| the systems in both machines | security updates come in every day by themselves. `machine up` says when a restart is needed. [A person does it](#before-you-restart-the-computer) |
| QEMU, its network library and the base image that carries them | a pull request for `machine/Dockerfile` in [platform-clusters](https://github.com/pavedroads/platform-clusters). Fetch the repository onto the computer, then `machine up` with the script in it. Look once a month |
| the first system of a new machine | a pull request for `machine/machine`. It counts only when a disk is made |
| OpenRiti and everything else in the clusters | a pull request in [platform-clusters](https://github.com/pavedroads/platform-clusters). Read the maker's list of changes first. Take a picture of the disk, then [bring it in](#how-a-change-gets-in) |
| Kubernetes itself | a pull request for the files in `k3d/` and for `NODE_IMAGE` in `lib.sh`. `up` leaves a cluster alone that is there, so the new version comes only when you [build the clusters again](#build-the-clusters-again) |
| the bases of our apps, and the images that we copy, such as Node, Java, PostgreSQL, `barman-cloud` | a pull request for the card in [platform-images](https://github.com/pavedroads/platform-images): [how](https://github.com/pavedroads/platform-images/blob/main/add-an-image.md) |

What is out of its maker's care stands in [the calendar](calendar.md).

## It says something strange

| You see | It means | Do |
|---|---|---|
| "waiting for the key openbao.seal" | the approval machine did not get its key | `machine key take`, with [the copy](keys.md#the-copy-of-the-key-that-opens-the-approval-machine) |
| "The chip does not open the key" | the computer has a new mainboard, or its chip was cleared | the same, then `machine key relock` |
| a line with `walls` is not healthy | without its walls a machine switches itself off. That is on purpose | read the log of that container, then `machine up` |
| pods stay "Pending" | there is no memory left | `measure`, and compare with `sizes.list` |
| a page is slow, then gone | the cluster reached its limit of memory | the same |

"The chip does not open the key" stands in the console of `approval-key`, not in that of `approval`.

## Not there yet

On 25 December 2026:

- The whole computer was never restarted with all of this on it. What was tried: `machine down` and `machine up` for everything, and `machine restart` for each machine alone. After the first restart the second node of production was too full: everything from the first one had moved there while production switched off, and three programs of the figures started again and again. We moved twelve programs back by hand. Now both nodes take nothing new while they switch off. Since then all came back by itself, four times.
- No clone of the repository lies on the computer, and nobody has started the machines from one. The first `machine up` from there makes their containers new, so both machines restart once.
- Kubernetes was never moved to a newer version here.
- The three clusters may take 1,536 MiB more memory together than the machine has. That holds only as long as not all of them are full at once. The line `shared` in [`sizes.list`](https://github.com/pavedroads/platform-clusters/blob/main/sizes.list) says so, and `measure` shows what is in use. More room means a larger machine, or fewer versions of the apps side by side.
- No copy of data leaves the computer.
- `down` and `up` with everything on it: only a single database was lost and brought back on purpose, never all of them at once.
