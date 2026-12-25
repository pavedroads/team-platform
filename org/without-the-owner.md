# Without the owner

Production needs nobody and goes on. But today one real person holds every door, so most of this page becomes true with the second one.

Something is broken right now? First [The first five minutes](first-five-minutes.md).

## What a second person can do without them

| What | Who |
|---|---|
| Go back a version, stop an app | one person who is on call |
| Let somebody into a team, or out of it | an approver of the team, and Security |
| Put somebody out at once | one person from Security |
| Block an image, close a partner | one person from Security |
| Change a page, a rule or a script | the team that owns it, with a second person |

**Today nobody except the owner is real**, so today every line waits for the owner.

## What only the owner can do today

- **Come to the computer**, and into both virtual machines.
- **Press an owner's button on GitHub**, and make a new key for an App.
- **Open the approval machine** after a repair of the computer. The copy of its key opens only with the owner's own SSH key.
- **Renew the domain.**

## They do not answer

**For a day.** Change nothing that can wait.

**For a week.** Look at [the calendar](calendar.md): what ends in the next 30 days?

**For good.** Somebody has the owner's private note, or knows where it lies. With it, in this order:

1. The account on GitHub. Make a second owner on the same day.
2. The computer. See that `machine status` and `machine check` are good, and make a new copy of the approval machine's key.
3. The account at the registrar. See that the renewal is paid.
4. All keys that only the owner had: renew them, one after the other. See [Keys](keys.md).

**For good, and there is no note.** Then the organisation, the domain and the machine are lost to us, but the work is not:

- GitHub says it itself: with one owner who can't be reached, the projects of an organisation [can become inaccessible](https://docs.github.com/en/organizations/managing-peoples-access-to-your-organization-with-roles/maintaining-ownership-continuity-for-your-organization). Ask GitHub's support, and do not wait for the answer.
- The 13 repositories of the platform that are public have the licence MIT. Copy them into a new organisation. It needs five Apps of its own, and its own name in the files where ours stands today.
- The clusters come up from nothing in about an hour, on a Linux computer with Docker and `/dev/kvm`. New keys are made on the way. [How](https://github.com/pavedroads/clusters#try-it).
- What is really gone: the data of the demo, all yeses and passkeys, and the name `pavedroads.dev` after its last day.

## What the owner's private note has to hold

It lies in a place that is not on the computer and not on GitHub. Two people know where.

- Which computer it is, where it stands, how to switch it on, and who can walk to it.
- How to come in through SSH, and where that key lies.
- Where the clone of [clusters](https://github.com/pavedroads/clusters) lies on that computer.
- The way into the GitHub account of the owner when its second factor is gone: the recovery codes.
- The way into the account at the registrar, and how it is paid.
- Where the two copies of the approval machine's key lie, the SSH key that opens them, and that the program `age` does it: [three steps](keys.md#the-copy-of-the-key-that-opens-the-approval-machine).
- The second person: how to reach them at night.

## Not there yet

On 25 December 2026:

- **There is no second owner.** Every line in `strong-accounts.yaml` of [org](https://github.com/pavedroads/org) says "no second person". This is our largest risk.
- **The private note is not written.**
- A copy of the approval machine's key that only two people together can open is planned. Today one person opens it.
- Nobody has built all of this in a second organisation.
- The five wikis have no licence yet, and these pages are in one of them. Until the owner adds one, nobody else may take them along.
