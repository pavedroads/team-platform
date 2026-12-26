# Certificates

Most of them renew themselves. Two need a person: restart the clusters once between 28 August and 24 December 2027, and renew the one of our store by 28 March 2029.

| Certificate for | Ends | Who renews it |
|---|---|---|
| `https://pavedroads.dev` | after 90 days at most | GitHub, by itself, from Let's Encrypt |
| the machines of the three clusters | 25 December 2027 | Kubernetes itself, **at a restart** in the last 120 days |
| our store of signed images | 29 March 2029, at two in the morning | a person, see below |
| the maker of that certificate (our own) | 22 December 2036 | a person, see below |
| the link between the clusters | 22 December 2036 | a person, see below |
| the makers of the clusters' own certificates | 22 December 2036 | nobody: make the clusters again before that |
| everything else inside the clusters | weeks | cert-manager, by itself |

The pages of the demo are plain HTTP at `pavedroads.localhost`. They have no certificate and need none: nothing leaves your computer except through SSH.

## The site shows a warning

1. Is the record for `letsencrypt.org` still there, and is no other address record beside ours? See [The domain](domain.md#the-records).
2. Settings of the repository `company-handbook`, Pages: take the domain out, and write it in again at once. GitHub then asks for a new certificate. This is GitHub's [own advice](https://docs.github.com/en/pages/getting-started-with-github-pages/securing-your-github-pages-site-with-https).

Names that end in `.dev` never open without a certificate. So there is no way around it.

## The clusters

`power off`, then `power on`, once between 28 August and 24 December 2027. Everything is away for a few minutes, production too. Every other restart in that time counts as well. Source: [K3s](https://docs.k3s.io/cli/certificate).

## Our store of signed images

When its certificate has ended, no new copy of an app starts. What runs goes on.

1. In the machine `clusters`, folder `/srv/secrets/store`: take away `tls.crt` and `tls.key`.
2. In `/srv/clusters`: `up signed_store`. It makes a new certificate from the same maker, and starts the store again. [Read it](https://github.com/pavedroads/platform-clusters/blob/main/steps/signed_store.sh).
3. `rules/up look`. It says whether everything that runs would start again.

**Its maker has to be new too?** Then take away `ca.crt`, `ca.key` and the container `filler` as well in step 1. After step 2 comes `rules/up kyverno`. The approval machine gets the new `ca.crt` with [`approval/up store`](keys.md#files-on-the-machine-clusters).

## The link between the clusters

The cluster `platform` keeps the public half of this certificate. A new certificate breaks the link until `up link` has run. OpenRiti's own setting is 90 days, and then all links break at once after 75. So ours are made for ten years. If you change `clusterAgent.tls` in `openriti/`, that is why.

## Not there yet

On 25 December 2026 nobody has renewed one of these by hand. The days above were read from the certificates themselves on that day. After a renewal they are different.
