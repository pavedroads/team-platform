# People

Who is in stands in files, in [company-org](https://github.com/pavedroads/company-org): one for each team in `teams/`, and `accounts.yaml` with the number of each real account. Every right follows from them. Nobody clicks on GitHub: the check puts it back.

How a team asks for this with Pave stands in the handbook: [Somebody joins, moves, leaves or is away](https://pavedroads.github.io/company-handbook/do/change-who-is-in/). This page is for Platform and Security.

## In a hurry

Somebody has to go **now**. One person from Security does it alone:

1. On [the page for a bad hour](http://approve.pavedroads.localhost:7080/hurry/out). It says when their sign-in has closed. A pass that they still hold ends by itself within five minutes.
2. That page is down, or it says that the sign-in does not answer? Somebody from Platform does it inside `clusters`, with the name and with their own:

    ```console
    $ /srv/tools/kubectl --context k3d-platform -n sign-in exec deploy/people -- /nodejs/bin/node /app/main.ts out owen-price amara-mensah
    ```

    A real account goes by the number that GitHub gave it, because a name can go to somebody else. The program finds the number of everybody who has a line in `company-org`. It does not know the name? Then type the number.

    It answers `owen-price is on the list of those who are out now. amara-mensah says so`. **They stay out until somebody types the same line with `in` in place of `out`.** An error that says "does not answer" means that Keycloak itself is silent: set it to [0 copies](machine.md#talk-to-a-cluster). Then nobody signs in any more, and every pass ends within five minutes.
3. On GitHub, an owner removes them from the organisation (People).
4. After the page, Pave takes their line and their number out of `company-org` by itself. **After the way by hand, do it on the same day**, or the check invites them again.
5. Did they have a [strong account](#a-strong-account), or a key for the door? Close those too.

Being out for an hour costs little. Do not wait until you are sure.

**They may come in again?** Two people say so on the same page, one of them from Security. Pave asks in `company-org` for what it took out, and somebody from Security reads that change. The page says "is in again" when all of it is done. Then they need a new passkey, because theirs are gone. Were they put out by hand too? Then they also come in by hand.

## Somebody comes

1. **They hide their e-mail address first**: GitHub, their own settings, Emails, "Keep my email addresses private". Otherwise it stands in their first commit, in public, for ever.
2. They switch on a second factor on GitHub. Without it they can't join.
3. We need the number of their account. GitHub shows it at `https://api.github.com/users/a-real-account`, as `id`. A name can go to somebody else, a number can't. Ask them on a call whether the account is theirs.
4. A pull request in `company-org`: their number in `accounts.yaml`, and their name in the file of their team. An approver of the team and somebody from Security agree. **Today all five teams are invented. There a real account stands beside the person that it plays**, such as `elin-berg: {role: platform, playedBy: a-real-account}`. A line of its own would make one more invented person: the account gets into no team, and can't sign in.
5. GitHub invites them. The invitation is good for seven days.
6. The owner lets their SSH key open [the door](machine.md#the-door), and nothing else.
7. They add two passkeys on the approval page. Security confirms the first one, after seeing or hearing them. They keep the second one in another place.

The very first passkey of all is confirmed at the console of the approval machine, by two people. On 28 December 2026 the owner did it alone, because there is no second real person yet.

## Somebody can not come in

| Look at | It may be |
|---|---|
| their team file, and `accounts.yaml` | the line or the number is missing, or in an invented team `playedBy`. Then the sign-in says "Your GitHub account is known now, and nothing is open yet". A new account has a new number |
| `away` in their line | they are marked as away until that day |
| their invitation on GitHub | it ends after seven days. An owner sends a new one |
| what `people` prints | `HELD`: see below |
| nothing of these | [The sign-in](sign-in.md#nobody-can-sign-in) |

## Somebody goes

1. A pull request in `company-org` takes out their line and their number. For good, one yes is enough for both. In an invented team only `playedBy` goes, and the invented person stays.
2. Take their name out of `rota.yaml`, `strong-accounts.yaml` and every file that has them as lead.
3. Take their SSH key off the computer.
4. An owner removes them from the organisation on GitHub (People). The check only adds so far, and takes nobody out.

**Three people, half of a team, or everybody would go at once?** Then the programs take nobody out and print `HELD` with the names. Until somebody agrees, all of them can still sign in. One of them has to go now? [The page for a bad hour](http://approve.pavedroads.localhost:7080/hurry/out) has a field for somebody whose line has gone. Read the names. If it is right, somebody from Security writes exactly these names into the ConfigMap `people-agreed`, namespace `sign-in`. If it is wrong, mend the file in `company-org`. On GitHub the check stops in the same way: [The check has stopped](https://github.com/pavedroads/company-org/blob/main/docs/the-check-has-stopped.md).

## Somebody is away

`away: 2027-01-15` in their line. Their access stops, their place stays, and on that day it ends by itself. Look whether they are in `rota.yaml` in this time.

## A guest

Somebody who may read for a while, such as an auditor.

1. A line in `guests.yaml`: the account, why, and the last day. 30 days at most.
2. Their number in `accounts.yaml`.
3. Two people agree, one of them from Security.

A guest joins no team and changes nothing.

## A strong account

Six doors can change what our own rules protect. `strong-accounts.yaml` names two people for each, one from Platform and one from Security.

1. **First the line, then the right.** Somebody from Security who did not write the line agrees to it.
2. The check takes the line only for somebody who has a number in `accounts.yaml` and stands in the file of Platform or of Security, as `playedBy` as long as these teams are invented. All three can go into one pull request.
3. The account is their own, and used for nothing else.

| Door | How somebody gets in | How they get out |
|---|---|---|
| `github` | an owner makes them owner (People, "Change role") | the same place |
| `clusters-machine`, `approval-machine` | their public SSH key goes into `authorized_keys` of the user `demo` in that machine, again each time it is made anew. `~/pavedroads/keys` on the computer is only for somebody who holds **both** doors: a key in there opens both machines | out of all these places |
| `key-services` | nobody has an account there. Whoever is root on the machine holds it | with the machine |
| `secret-stores` | through `clusters-machine` | the same |
| `sign-in` | nobody has an account there. [We are locked out](sign-in.md#3-we-are-locked-out) | |

Every six months each lead confirms their team, and Security this list, name by name.

## Who is on call

`rota.yaml` in `company-org`, week by week. To swap, one asks and the other agrees. **The list ends with the week of 11 January 2027.** Write the next weeks before that.

## Not there yet

On 25 December 2026:

- Every door has one person, the owner. So nobody hears when a strong account is used.
- The hourly check on people only adds. An owner puts somebody out by hand. [Its last run](https://github.com/pavedroads/company-org/actions/workflows/people.yml) is red until that is done, and its last lines say what is missing.
- Nobody has gone through "Somebody comes" to the end.
- Whoever has the door can sign in once before they have a line. That opens nothing. Pave does not ask the sign-in about it yet, so a person asks them whether the account is theirs.
- Who reads which app on the pages of OpenRiti stands in a file of its own, written by hand: [`openriti-rights.yaml`](https://github.com/pavedroads/platform-clusters/blob/main/sign-in/openriti-rights.yaml) in `platform-clusters`. People follow `teams/` there by themselves. A new team or a new app does not: Platform adds its lines.
