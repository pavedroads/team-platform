# Decisions

What we chose for our own work, since when, and why. We don't rewrite a decision. A new one goes on top and names the old one. What every team follows stands [in the handbook](https://pavedroads.github.io/company-handbook/decisions/).

## Pave asks GitHub, and GitHub never calls us

**Since 24 December 2026.** Pave looks once a minute whether there is something new.

**Why:** this way the platform needs no address on the internet, and what has none can't be attacked from there. One minute is soon enough.

**We also looked at** letting GitHub call us at each change. It is faster by some seconds, and it needs an open door.

## Pave is the clock

**Since 24 December 2026.** Pave starts each timed run at GitHub, within a minute of its time. GitHub's own timer is only the second way. The jobs of the apps have their own clock in the cluster, so payouts leave also while Pave is down.

**Why:** GitHub's timer can come hours late, or not at all. We measured four public projects. In two of them it was 7 hours late on a usual day, and 20 or more on the worst. And a check that did not run looks like a check that found nothing.

**We also looked at** GitHub's timer alone. It is one thing less to run, until the night when it matters.

## A broken path comes before a new one

**Since 24 December 2026.** A path has to keep its promise in 99 of its last 100 runs. If it does not, we mend it before we build anything new.

**Why:** a team that was let down twice builds its own way around us. It is hard to win back.

**We also looked at** the repair day alone. We have it, one day a week. But a day does not say when it is not enough. A number does.

## The next path is the one that gives back the most hours

**Since 24 December 2026.** We count how often a task comes, and how long people wait for it today.

**Why:** the loudest wish is not always the biggest one.

**We also looked at** a path for exports of data that are needed once. It would give back 20 hours a year. Another one would give back 108, so that one is first.

## We put nobody else's app live

**Since 24 December 2026.** Two people do it, from the team or its buddy team. We are not a third step.

**Why:** we can't know whether 120 days for a refund are right. The team does.

**We also looked at** a last look by Platform at each release. It sounds safe. After some weeks we would say yes without looking, and five teams would wait for it.
