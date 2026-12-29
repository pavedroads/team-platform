# GitHub

The organisation is [pavedroads](https://github.com/pavedroads), on the plan Free, without a paid seat.

## Change a setting

Settings are files in `settings/` of the repository [company-org](https://github.com/pavedroads/company-org). Open a pull request there. After the merge a program sets it on GitHub, and once an hour it puts back what somebody clicked. [Is its last run green?](https://github.com/pavedroads/company-org/actions/workflows/settings.yml) If not, [read why](https://github.com/pavedroads/company-org/blob/main/docs/a-setting-has-to-change.md). Until it is, an owner sets it by hand as well, exactly as the file says.

| You want to change | File in `company-org` |
|---|---|
| a setting of the whole organisation | `settings/organization.yaml` |
| what workflows may do | `settings/actions.yaml` |
| the search for flaws and for leaked keys | `settings/security.yaml` |
| when newer versions of other people's software are offered to us | `settings/dependabot.yml` |
| how every repository is set | `settings/repository.yaml` |
| the name of one of our own repositories. The one of an app keeps its name for good | its line in `repositories.yaml`. [What goes on with the new name, and what does not](https://github.com/pavedroads/company-org/blob/main/docs/a-repository-gets-a-new-name.md) |
| what the boards of the teams look like | `settings/board.yaml` |
| the rules on `main`, on versions and on wikis | `settings/rules/` |
| where a rule stands | `settings/rules/where.yaml`. Its comment says in which order rules go on, so that nobody is locked out |
| the Apps that may be here | `settings/apps.yaml` |
| the list of buttons below | `settings/buttons.yaml` |

[What each file is for](https://github.com/pavedroads/company-org/tree/main/settings#readme), with a picture of our Apps. [How the programs behind it work](https://github.com/pavedroads/company-org/tree/main/programs#readme).

## Buttons that only an owner can press

GitHub lets no program press them. The check reads the first nine every hour and tells us when one is wrong.

1. Everybody needs a second factor.
2. Only owners delete or move a repository.
3. Only owners make one public or private.
4. Only owners create a team.
5. Only owners delete an issue.
6. The first branch is called `main`.
7. The Apps that are installed are those in `settings/apps.yaml`, without `sign-in`: that one is installed nowhere.
8. No personal token is let in, and none waits.
9. Everybody can read each of our images.

GitHub shows the next ten to no program. Security looks at them **once a month**:

1. Personal tokens are off.
2. Only owners ask for an App or install one.
3. Each App sits where the table below says, and trusts the workflow there and no other. We have a key for `platform` and `approval` only, and a client secret for `sign-in` only. [Three things more](sign-in.md#1-the-app-that-people-sign-in-with) are right at `sign-in`: its address, the end of its tokens, and "Device flow".
4. Nobody has a right on every board.
5. Only owners change who sees a board.
6. Members publish public containers only.
7. Alarms about harmful packages are on.
8. No rule of ours closes such an alarm by itself.
9. Our picture is our own mark, and the six repositories that a visitor should open first stand on top.
10. "Only allow secure two-factor methods" is off until the owner has decided. We suggest to switch it on: then no code by text message counts.

**On the same day** an owner downloads GitHub's log of who did what (settings of the organisation, Logs). GitHub keeps it for 180 days only.

**An image that nobody can read?** The hourly check names it. An owner opens it: the page of the package, "Package settings", "Change visibility". Never switch on a clean-up of versions without a name: our signatures are such versions.

## Our six Apps

On GitHub their names begin with `pavedroads-`, and each has [its own icon](https://github.com/pavedroads/company-org/tree/main/settings#the-icons). Our programs go by numbers, never by these names. The number of each App stands in [`settings/apps.yaml`](https://github.com/pavedroads/company-org/blob/main/settings/apps.yaml). The number of its account, which GitHub shows at whatever an App writes, stands under `robots` in [`company-specs`](https://github.com/pavedroads/company-specs#a-robot-goes-by-its-number). The two are not the same.

| App | What it may do | How it proves who it is |
|---|---|---|
| `platform` | write code, pull requests, workflows, issues and deployments. Read checks, runs and proofs | a key. It lies in the key service of the cluster `platform` |
| `approval` | write checks and issues. Read code, pull requests and proofs | a key. It lies in the key service of the approval machine |
| `org-admin` | write members, repositories, pages and boards | no key. Trusts `people.yml` on `main` of `company-org`, started by a push, by the clock or by Pave |
| `org-settings` | write the settings of the organisation and of repositories. See which personal tokens are let in | no key. Trusts `settings.yml` on `main` of `company-org`, started by a push, by the clock or by Pave |
| `security-scanning` | read code, write issues and proofs, in `security-scanning` and `security-scanning-results` only. Our scanner works with it | no key. Trusts `look.yml` on `main` of `security-scanning`, started by the clock or by Pave |
| `sign-in` | nothing. It says who somebody is when they [sign in](sign-in.md#1-the-app-that-people-sign-in-with), and is installed nowhere | no key. Our sign-in shows a client secret, which lies on the machine `clusters` |

Never give an App one more right to make an error go away. A new right is a change in `settings/apps.yaml`, and Security agrees to it.

## An App of ours does not work

1. Is it still there, and not suspended? Settings of the organisation, GitHub Apps.
2. `platform` or `approval`: is its key still on its page on GitHub? If not, it needs a new one, see below.
3. `org-admin`, `org-settings` or `security-scanning`, with the words "Federated credential authentication failed": its trust does not fit the run. Compare repository, file, branch and event with the table above. Settings of the organisation, GitHub Apps, the App, Credentials, "Workload federation".
4. `sign-in`: it is installed nowhere, so it is not on the page of step 1. An owner finds it in the settings of the organisation, Developer settings, GitHub Apps. What to do stands in [Nobody can sign in](sign-in.md#nobody-can-sign-in).

## An App needs a new key

Only an owner can do this. GitHub does not let anybody delete the last key of an App, so the new one comes first.

1. The page of the App, Credentials, Key pairs, "New key". A file is downloaded.
2. If somebody may know the old key, delete it on the same page **now**. From then on it opens nothing, and the App stands still until step 4 is done.
3. The key service takes a key for each App once, and never a second time. So the service has to be made again from nothing: see [Keys](keys.md#make-a-key-service-again).
4. Bring the file in with `up pave_key` in [platform-clusters](https://github.com/pavedroads/platform-clusters), or with `key-service/up app` in the folder `approval` of [security-guardrails](https://github.com/pavedroads/security-guardrails). Hand the file over by standard input, as the script says.
5. Delete the file. Then delete the old key on GitHub.

For `org-admin`, `org-settings` and `security-scanning`: do step 1, delete the older key, and delete the file without using it. Then nobody has a key for this App. With `sign-in` that was done on its first day. Never make one for it.

## If GitHub ends the way without a key

It is a [public preview](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/workload-federation-in-github-apps), so it can change. Then the hourly checks and the daily look stand still, and nothing else. The way out: `org-admin`, `org-settings` and `security-scanning` each get a key again, in a key service and never in a secret of GitHub.

## Not there yet

On 28 December 2026:

- The hourly check of [settings](https://github.com/pavedroads/company-org/actions/workflows/settings.yml) ends well. The one of [people](https://github.com/pavedroads/company-org/actions/workflows/people.yml) ends red until an owner has done by hand what its last lines name.
- The check on people only adds. An owner takes somebody out by hand.
- The rules on `main` stand in every public repository of ours. The check `approval` is needed for a merge in the five apps, in each new app, in `platform-deployments` and, since 28 December 2026, in `company-specs`. In the others it only shows, and GitHub merges without it. What the owner wrote alone in our own repositories [passes it without a key](https://github.com/pavedroads/security-guardrails#who-says-yes), until a second real person is there.
- The rule for versions is missing in our seven tools: `platform-agents`, `platform-archetypes`, `platform-cli`, `platform-clusters`, `platform-workflows`, `security-guardrails` and `security-scanning`. Each has its first version since 26 December 2026, and a person made it. A tool gets the rule once Pave has brought out a version of it with `pave release promote`. That needs the yes of a real person, and no tool has gone this way yet.
- `sign-in` is there since 27 December 2026. Nobody from outside the organisation has come through it yet.
- Nobody has renewed the key of an App in this way yet.
