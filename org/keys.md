# Keys

No key and no password stands on these pages. They say where each one lies.

## A key may be known

Do not wait until you are sure. The first move takes one person.

| What somebody may know | First move, now | Then |
|---|---|---|
| a person's GitHub account, passkey or laptop | Security [puts them out](people.md#in-a-hurry) | they come back when Security has seen or heard them |
| the owner's account on GitHub | the owner: end all sessions, new password, new recovery codes. Nobody else can do it for them | look through their SSH keys, tokens and Apps there, then through the log of the organisation |
| the account at the registrar | the owner: the same there, and see that the name is locked against a move | compare every [record](domain.md#the-records) |
| the key of the App `platform` or `approval` | an owner makes a new key on the page of the App and deletes the old one | [An App needs a new key](github.md#an-app-needs-a-new-key) |
| the secret of the App that people sign in with | an owner makes a second one there and deletes the old one | [The App that people sign in with](sign-in.md#1-the-app-that-people-sign-in-with) |
| a partner's key | the partner closes it | [set the new one](https://pavedroads.github.io/company-handbook/do/set-a-secret/) |
| a file in `/srv/secrets` | renew it: [the table](#files-on-the-machine-clusters) | look in the logs for who used it |
| an SSH key that opens the computer or a machine | take its line out of `authorized_keys`, in both machines and on the computer, and its file out of `~/pavedroads/keys` | look at who came in |
| the owner's own SSH key | the same, and lock a new [copy](#the-copy-of-the-key-that-opens-the-approval-machine) with `age` for a new key | destroy the old copies |
| the file `key` of the script `machine` | [change it](#files-on-the-computer) | look at who came in |
| the whole computer, or its disk | suspend the Apps `platform` and `approval` on GitHub | everything on it counts as known: renew all of this page |
| the key `permit` | Security, in [`/srv/clusters`](machine.md): take away `rules/trust/permit.pub`, then `rules/up rules`. No new copy of an app starts in production any more. What runs goes on. The letterbox of production trusts this key too: [0 copies](machine.md#talk-to-a-cluster), and take away its ConfigMap `permit-key` | the same in a pull request, or the old half is back as soon as somebody brings `/srv/clusters` up to `main`. Then [make the key service again](#make-a-key-service-again) |

## The four key services

All four are OpenBao. No key comes out of them again: they sign, or they hand a secret to the one app it belongs to. Nobody is administrator there. What somebody may do there is fixed at its first start.

| Where | What it holds | Who may use it |
|---|---|---|
| the machine `approval` | `permit`: without it nothing starts in production | the approval service |
| | `approval-calls`: with it the approval service proves to Pave who it is | the same |
| | `approval-app`: the key of the App `approval` | the same |
| cluster `platform` | the key of the App `platform` | the program `pave-api` |
| cluster `nonprod` | the secrets of apps in development and in staging | each app its own |
| cluster `production` | the secrets of apps in production | each app its own |

On the approval machine every question to the key service stands in `/var/log/openbao/audit.log`.

## What opens a key service

After each start a key service is locked.

- **The three in the clusters** open by themselves. The key for it is the Secret `openbao-unseal` in the namespace `openbao`, and a second time the file `/srv/secrets/openbao-CLUSTER.key`. One of the two is enough. Never make a new one for a service that stands: it would be locked for good.
- **The one on the approval machine** opens by itself too, but only on this computer: its key is locked to the security chip of the computer. With a new mainboard it stays closed, and you need the copy.

### The copy of the key that opens the approval machine

It is a file, `openbao-seal.age`. Only the owner's own SSH key opens it.

- It has to lie in **two places that are not the computer**. Which two stands in [the owner's private note](without-the-owner.md#what-the-owners-private-note-has-to-hold).
- `machine key copy` prints it, still closed, as long as the computer lives.
- Try once a year whether it opens.
- Chip and copy both lost: everything in this service is lost for good. Make it again.

**To open it:**

1. Go to a computer that has the owner's SSH key and the program [`age`](https://github.com/FiloSottile/age). Open `openbao-seal.age` with that key.
2. Out come 64 characters. They are the key itself: never into a file, a chat or a command line.
3. Hand them straight on, by standard input. `machine key take` uses them for one start, and the approval machine goes on within seconds. `machine key relock` ties them to a new chip.

## Make a key service again

You need this when its key is lost, or when an App needs a new key.

**The approval machine.** Two people, one from Platform and one from Security. First answer one question: **can somebody else ever have had the old keys?** All commands run as root on `approval`, in the folder `approval/` of [security-guardrails](https://github.com/pavedroads/security-guardrails). `public` writes two halves into its folder: `permit.pub` and `approval.jwks.json`.

*Nobody can.* You only want new keys, for example because a key gets another name. Every yes for production stays, and the page is away for some seconds.

1. `key-service/up beside` starts a second, empty key service next to the first one. It makes a new `permit` and a new `approval-calls`.
2. `BESIDE=yes key-service/up app < app.pem` brings in the key of the App, and `BESIDE=yes key-service/up public FOLDER` the two halves.
3. In `/opt/approval/now`, the next command lists the permits of production. With `sign` in place of `show` each gets a second signature, by the new key. `OLD.pub` is today's `rules/trust/permit.pub`.

   ```
   KEY_SERVICE=http://127.0.0.1:8210 NODE_EXTRA_CA_CERTS=/etc/approval/store-ca.crt /opt/node/bin/node again.ts OLD.pub show APP...
   ```

4. Both halves go to `rules/trust/` in [platform-clusters](https://github.com/pavedroads/platform-clusters), in one pull request that Security reads. A test there says where else `approval.jwks.json` stands. Then [`rules/up rules`](machine.md#how-a-change-gets-in): from now on production counts the new signature, so no release may be on its way.
5. Now without a pause: `key-service/up swap` on `approval`, start the unit `approval` again, then `up programs` and `up letters` in `/srv/clusters`, and [start again](machine.md#talk-to-a-cluster) `letterbox-production` and `pave-api`: they read the new halves only when they start. The program `people` takes them by itself within two minutes. Until then all three refuse the approval service, and what it wants to tell them waits. Last comes the outer door for looks, [`programs/look-door.yaml`](https://github.com/pavedroads/platform-clusters/blob/main/programs/look-door.yaml).
6. All is well? Take `/opt/openbao/data.before` away. Whoever has that folder and the chip of the computer has the old keys.

*Somebody can,* or the old key is lost. Then nothing that it signed counts any more. Choose a quiet hour.

1. Stop OpenBao, empty `/opt/openbao/data`, start OpenBao. It makes a new `permit` and a new `approval-calls`.
2. `key-service/up app` brings in the key of the App, from a new file.
3. Start the unit `approval` again. It would use its old pass for up to 16 minutes.
4. `key-service/up public FOLDER`, and the two halves go the way of step 4 above.
5. `up programs` and `up letters`, then start again `letterbox-production` and `pave-api`, and bring in `programs/look-door.yaml`.
6. Put every app live once more. Old permits do not count any more, so until then no new copy of an app starts in production. What runs goes on.

**In a cluster.** Nobody has tried this yet. Do it in `nonprod` first.

1. In the namespace `openbao` of that cluster take away two things: the claim `data-openbao-0`, which is the disk, and the pod `openbao-0`. **Leave the StatefulSet and the Secret `openbao-unseal`.** The StatefulSet makes both again, empty. Without it `up` would say that all is well, and make nothing.
2. In `platform`: `up pave_key`, with the new file of the App.
3. In `nonprod` or `production`: `up planes`. Then every secret has to go in again, and nobody has a list of the values: each team [sets its own](https://pavedroads.github.io/company-handbook/do/set-a-secret/).

## Files on the machine `clusters`

All in `/srv/secrets`. Only the user `demo` reads them. To renew one: take the file away, then follow its line. The step makes a new one. The steps lie in `/srv/clusters`.

| File | What it opens | A new one |
|---|---|---|
| `store/filler.password` | adds images to both of our stores | take the container `filler` away too, then `up images signed_store` |
| `store/approval.password` | adds permits to the signed store | `up images signed_store`. Then `approval/up store` on the approval machine, from [security-guardrails](https://github.com/pavedroads/security-guardrails/blob/main/approval/up). It takes by standard input the password, a new line, and `store/ca.crt` |
| `store/ca.key`, `store/tls.key` | the certificate of that store | [Certificates](certificates.md#our-store-of-signed-images) |
| `openbao-CLUSTER.key` | the key service of a cluster | never alone, see above |
| `pave/news.pem` | what [company-org](https://github.com/pavedroads/company-org) locks for Pave: who was in a team without a line, and each night a copy of the boards | `up programs`. It prints a new public half: that goes into `settings/pave.pub` of `company-org` |
| `agents/model-headers` | what the maker of a language model wants with each call of our agents, its key too. Empty today: a stand-in answers | `agents/up key`. [All steps](https://github.com/pavedroads/platform-clusters/blob/main/agents/when-there-is-a-key.md) |
| `files/` | the box with files and copies of data. `admin` reads all of it, each `copies-` account only adds | take the whole folder and the container `files` away, then `up files`. The new `copies-` values also go on the shelf `platform/copies`, with `put-secret` |
| `opensearch-admin`, `internal_users.yml` | every line that a program wrote. The second file is made from the first | no way is worked out yet |
| `signals/` | brings figures and traces of `nonprod` and `production` to `platform`, reads none | take the whole folder away, then `up door collect`. Then `check`: figures have to come from all three clusters |
| `staff-door/` | signs the cookie of our own people at the pages that an app has for them | `up programs`. Everybody signs in there once more |
| `lines-nonprod`, `lines-production` | may write lines, reads none | take the Secret `opensearch-admin-credentials` away in that cluster, then `up collect`. Then start the DaemonSet `fluent-bit` again, in `openriti-observability-plane` there: it reads the password only when it starts. `check` twice: the number of lines has to grow |
| `sign-in/seed` | the passwords of all invented people | [A new seed](sign-in.md#5-a-new-seed) |
| `sign-in/github-client-secret` | our sign-in may ask GitHub who somebody is. It belongs to the number in `github-client-id` beside it | [The App that people sign in with](sign-in.md#1-the-app-that-people-sign-in-with) |
| `portal/` | the portal and the sign-in know each other | `sign-in/up`, then `sign-in/up settings` |
| `letters/` | opens a secret that a team sent for an app | `up letters`. It prints a new public half: that goes into `letterbox/keys/` of [platform-clusters](https://github.com/pavedroads/platform-clusters), and into a new version of the command `pave`. Then [start the letterbox again](machine.md#talk-to-a-cluster) |

Choose a quiet hour for `up collect`: it can start the network inside `nonprod` and `production` anew.

## Files on the machine `approval`

| File | What it opens |
|---|---|
| `/etc/openbao/*.password` | the two users of the key service there: one signs, one brings in the key of the App |
| `/etc/approval/approval.password` | the first of these two, for the program |
| `/etc/approval/store.password` | the signed store, to add permits |
| `/etc/approval/stand-in.seed` | the passkeys of the invented people. **It must never meet** `sign-in/seed`: whoever has both can play two people |

Its memory of every yes and every passkey is `/var/lib/approval/approval.db`. It is no key, but without it everybody has to add their passkey again.

## Files on the computer

In `~/pavedroads`:

| File | What it opens |
|---|---|
| `key` | the user `demo` in both machines, for the script `machine` |
| `keys/` | nothing: public halves. But whoever has one in here can enter **both** machines, as soon as these are made again |
| `settings` | nothing: what belongs to this one computer. Never into Git |

**`key` is known?** Make a new pair beside it. Put its public half into `authorized_keys` of the user `demo` in both machines, then change the file, then take the old half out. **Do not delete `key` first:** `machine up` would make a new one that no machine knows. **It is lost?** Then only somebody with an SSH key of their own in both machines gets in, and does the same.

**Whoever may start containers on the computer can use every key on it.** That right stays with its owner alone.

## Keys of a person

- **The passkey for a yes**, at `approve.pavedroads.localhost`. Lost: [My key is gone](https://pavedroads.github.io/company-handbook/do/my-key-is-gone/).
- **The passkey for the sign-in.** Lost: [The sign-in asks for the key that is gone](https://pavedroads.github.io/company-handbook/do/my-key-is-gone/#the-sign-in-asks-for-the-key-that-is-gone).
- **The emergency key**, for whoever is on call. It can only go back a version or stop an app.

## What has no key

- Building, signing and copying images: GitHub vouches for each run. There is nothing to steal.
- Three of our six Apps: GitHub vouches for each of their runs, see [GitHub](github.md#our-six-apps). A fourth one, `sign-in`, has no key either, but it has a client secret: that is `sign-in/github-client-secret` above.
- A laptop: no secret of ours goes there.

## Not there yet

On 27 December 2026:

- Nobody has renewed a file, or opened the approval machine with the copy after a real loss.
- A key service was made again once, that day, for new names. Nobody has walked the other way yet, the one for when somebody can have had the old keys.
- A copy that only two people together can open is planned.
- The door for the emergency key stands, and no real person has a key for it.
- Whoever holds the whole computer holds its keys. Only a key service outside the computer would change that, and it [costs money](costs.md).
