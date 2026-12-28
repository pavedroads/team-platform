# The sign-in

People sign in with their GitHub account. Our own sign-in, Keycloak, runs in the cluster `platform`, namespace `sign-in`. The program `people` beside it reads [company-org](https://github.com/pavedroads/company-org) every 30 seconds and lets in who stands there.

Its files are in [`sign-in/`](https://github.com/pavedroads/platform-clusters/tree/main/sign-in) of `platform-clusters`.

## Nobody can sign in

| You see | Do |
|---|---|
| GitHub itself is down | wait |
| [the test page](#is-keycloak-well) does not open | `check` inside `clusters`. Then `sign-in/up`: it is safe to repeat |
| GitHub says that the address does not fit | the callback address in the App is wrong, see [1](#1-the-app-that-people-sign-in-with) |
| the sign-in comes back from GitHub with an error | the secret of the App is wrong or gone, or its number and its secret belong to two Apps, see [1](#1-the-app-that-people-sign-in-with) |
| "Your GitHub account is known now, and nothing is open yet" | the sign-in is well. This account has no line in `company-org`, see [People](people.md#somebody-can-not-come-in) |
| "HTTPS required" | in the realm file, `sslRequired` has to be `none`. We come in through SSH |
| `people` prints `HELD` | many would go at once, so it took nobody out. See [People](people.md#somebody-goes) |
| the password of an invented person is right, and does not work | five wrong tries lock for a minute. Wait |

**Nothing helps?** There is a second way without the database: `SIGN_IN_FILES_ONLY=yes` in `settings.env`, then `sign-in/up`. Everybody comes from files then. Take it back afterwards.

### Is Keycloak well?

Open `http://login.pavedroads.localhost:7080/realms/pavedroads/.well-known/openid-configuration`. A page full of words in brackets means that Keycloak answers. The bare address says "not found" also when all is well.

## 1. The App that people sign in with

That is [`sign-in`](github.md#our-six-apps). It is there for nothing else. Anybody on GitHub can prove to it who they are, and our own sign-in then lets in only who stands in our files.

- Its callback address has to be exactly `http://login.pavedroads.localhost:7080/realms/pavedroads/broker/github/endpoint`.
- It has no right at all, and never gets one. Its tokens end after eight hours ("Optional features"), and "Device flow" stays off.
- It stays public on GitHub. A private App lets in only members of the organisation, and then nobody new could sign in.
- Its client number lies in `/srv/secrets/sign-in/github-client-id` on `clusters`, beside its secret.

A new client secret, or another App:

1. An owner makes a new client secret on the page of the App.
2. In `/srv/secrets/sign-in` on `clusters`, keep the old one: `cp -p github-client-secret github-client-secret.before`. Type `read -rs w; ( umask 077; printf %s "$w" > github-client-secret ); unset w`, and paste the new one: it shows nowhere. Never into a chat, never into a command line. Another App has another number too, so do the same with `github-client-id`.
3. In `/srv/clusters`: `sign-in/up`. Two minutes later Keycloak has both. It need not start again.
4. Sign in once yourself. It does not work? Put the `.before` files back, and do step 3 once more.
5. It works? Delete the old secret on GitHub, and the `.before` files.

## 2. You want to change something

1. Edit `sign-in/pavedroads-realm.json`. Never click in Keycloak: the file wins.
2. `sign-in/check/try.sh` tries it with a Keycloak of its own.
3. Pull request. Then [bring it in](machine.md#how-a-change-gets-in) with `sign-in/up settings`.

## 3. We are locked out

Nobody is administrator of Keycloak. That is on purpose. The way back needs two people, one from Platform and one from Security:

1. Stop Keycloak: [0 copies](machine.md#talk-to-a-cluster).
2. Run Keycloak's own `kc.sh bootstrap-admin service` once, with the same settings for the database.
3. Start Keycloak, and mend what is broken with this one account.
4. **Delete that account again**, both of you looking.

## 4. Somebody has to go now

[In a hurry](people.md#in-a-hurry) says how one person goes.

If the sign-in itself may be in wrong hands, set Keycloak to [0 copies](machine.md#talk-to-a-cluster). Within five minutes nobody has a pass any more. Production goes on.

## 5. A new seed

The passwords of all invented people come from one file. To change them all:

1. Take away `/srv/secrets/sign-in/seed`.
2. `sign-in/up`, then [start `people` again](machine.md#talk-to-a-cluster). Half a minute later all of them are new.

Real people are not touched.

## 6. After an update of OpenRiti's signals

Run `sign-in/up observer`. The update takes away the way in which the program `observer` proves who it is, and the portal then shows no logs.

## 7. After a cluster was made again

It has new keys. Pave has to know their public halves, or it does not believe that cluster. `up programs` writes them, for Pave's programs in both of their namespaces. A whole `up` does it too. By hand there is nothing to do.

## 8. Where our address stands

`ADDRESS` in [settings.env](https://github.com/pavedroads/platform-clusters/blob/main/settings.env) is the one place. Keycloak and OpenRiti's charts can't read it, so their files carry it too, and a test compares them. Change all of them in one pull request, then [bring it in](machine.md#how-a-change-gets-in) with a whole `up` and `sign-in/up settings`. Nobody has tried a move yet. Afterwards all passkeys have to be made again. More: [An address of its own](domain.md#an-address-of-its-own-for-the-demo).

## 9. Before each update of Keycloak, and twice a year

Read the [list of changes](https://www.keycloak.org/docs/latest/upgrading/). Three of the last four small versions changed something that we use. Keycloak mends only its newest small version, so waiting is no way out.

## Not there yet

On 28 December 2026:

- Only one real person has come in so far: the owner, on 28 December 2026, with GitHub and a passkey.
- The database of the sign-in was never lost. It has its copies since 25 December 2026. The first one was brought back beside it, and every table had as many rows. [The way back after a loss](first-five-minutes.md#a-database-is-lost) was tried with other databases.
- Nobody has tried the way back in when we are locked out.
