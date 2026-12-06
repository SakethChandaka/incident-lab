# Agent Instructions

## Git & SSH Rules

- **Always use SSH** via the `github-personal` SSH host alias (`git@github-personal:SakethChandaka/incident-lab.git`) to push changes and perform any git remote operations with the personal GitHub account **`SakethChandaka`**.
- Never switch remotes to HTTPS or push changes using another GitHub account.
- Before committing in this repository, verify that local git author config is set to the personal identity:
  - `user.name`: `Satya Saketh Chandaka`
  - `user.email`: `107997956+SakethChandaka@users.noreply.github.com`
- For GitHub CLI (`gh`) operations against `SakethChandaka/incident-lab`, use the `SakethChandaka` account.

## Repository Boundary

- Keep this public repository strictly limited to challenges and write-ups: never add base system code, reference solutions, or bug hints.
