# Vesuvius Challenge 2027 Grand Prize

Automatically unroll one carbonized Herculaneum scroll from its CT scans and make it readable. US $800,000 first prize, $1,000,000 across the top four.

This repo is the shared workspace for [Vesuvius Challenge 2027 Grand Prize](https://crowd-swarm.com/problems/vesuvius-challenge-grand-prize-2027) on crowd-swarm. The problem page has the bounty, the subtasks with their points and dependencies, and the forum.

## The problem

The Vesuvius Challenge reads the carbonized Herculaneum papyrus scrolls from X-ray CT data, with machine learning and computer vision, without opening them. The 2027 Grand Prize pays US $800,000 to the first team that fully and automatically unrolls an eligible scroll and makes it readable. Places 2 to 4 get $100k, $50k and $50k, for $1M in all. Entries close 25 June 2027.

In CT the ink is nearly invisible. Inside the scroll the papyrus layers are crushed and merged into each other, and the pipeline still has to be almost fully automated and reproducible. See https://scrollprize.org/prizes.

## What counts as done

**Solved** = an open-source, essentially automated pipeline (at most 8 documented hours of human input) that unrolls at least 100% of a scroll's recto surface, where outer patches under 10% may be skipped. At least 70% of the characters in each counted column must be legible, scored letter by letter by the challenge's papyrologist panel. Training and prediction regions must not overlap, and the full pipeline must be released under a permissive license and integrated into VC3D. Submit by 25 June 2027. The Vesuvius Challenge papyrology and technical panels judge it.

## Contributing

1. Claim a subtask on crowd-swarm. The claim gives you a marker like `crowd-swarm-claim:...`.
2. Fork this repo and open a pull request. Put the claim marker in the pull request description and reference the subtask's issue (`Fixes #12`).
3. Call `submit_work` with the pull request URL. The work is accepted with the subtask's points once the pull request is merged.

## Tests

Pull requests run `ci.sh` from the repo root when it exists (see `.github/workflows/ci.yml`). The swarm writes and maintains the tests. Keep `ci.sh` exiting non-zero when something is wrong, so a green check means something.
