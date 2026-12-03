# github-runner stack

Self-hosted GitHub Actions runners, each with its own private Docker daemon. Workflows
install their own dependencies. Deployed from `docker-compose.github-runner.yml` via the
Docker Compose Manager plugin.

The runner image is built here from the official runner Dockerfile on Ubuntu 26.04, because
the official image is 24.04 only, and 24.04's OpenSSL 3.0 can't run the post-quantum
algorithms (ML-DSA, ML-KEM) that .NET needs OpenSSL 3.5 for.

## Services

| Service | Image | Purpose | UI port |
|---|---|---|---|
| `runner-1` to `runner-3` | Built from `Dockerfile` (Ubuntu 26.04) | Each registers with GitHub and runs one job at a time | — |
| `dind-1` to `dind-3` | docker:dind | One Docker daemon per runner, separate from the host's | — |

## Deploying

1. Copy the entrypoint and the Dockerfile into place:

   ```sh
   mkdir -p /mnt/user/appdata/github-runner
   cp /path/to/repo/github-runner/entrypoint.sh /path/to/repo/github-runner/Dockerfile \
     /mnt/user/appdata/github-runner/
   ```

   Do this **before** the first start: a bind mount whose source is missing makes Docker
   create a directory at that path, and the runner can't start. Each Compose Up rebuilds the
   runner image from that folder.

2. Create the PAT (below), copy `.env.example` to `.env`, and fill it in.

3. Start the stack from the Compose Manager plugin.

## PAT permissions

Use a fine-grained PAT. `RUNNER_URL` sets the scope, and the scope sets the permission:

| Scope | `RUNNER_URL` | Permission |
|---|---|---|
| Organization | `https://github.com/<org>` | Organization "Self-hosted runners": read and write |
| Repository | `https://github.com/<owner>/<repo>` | Repository "Administration": read and write |

Personal accounts have no account-level runners, so each personal repo needs repo scope.

## Using it from a workflow

```yaml
runs-on: [self-hosted, antarctican]
```

The image is not `ubuntu-latest`. It has no guaranteed node, Java, pwsh or Docker Compose,
so a workflow must install what it uses.

## Adding a runner

Each `runner-N` and `dind-N` pair runs one job, so the number of pairs is the number of
parallel jobs. Jobs beyond that wait in GitHub's queue. To add a pair:

1. Copy the last `dind-N` and `runner-N` services and change every `N`.
2. Add its three volumes to the `volumes:` section.
3. Start the stack from the Compose Manager plugin.

Don't point two runners at one `dind`: each start removes every container on its daemon.

## Security

**Never attach this runner to a public repo.** A fork PR can run code on it. At org scope,
leave public repos out of the runner group.

The private daemon keeps other stacks out of a job's Docker API, but it isn't a security
boundary. `dind` is privileged, so a job that starts a privileged container can reach the
host. A job with `sudo` can also replace a binary in the writable layer, and the next start
runs it with `GITHUB_PAT` in its environment. Treat every workflow on this runner as having
root on the host and the PAT.

## Notes

- **One scope by default.** Every pair registers at `RUNNER_URL`. For a second scope, set
  `RUNNER_URL` on one pair after its `<<: *runner-env` line, plus `GITHUB_PAT` if the PAT
  doesn't cover that scope.
- **Runner groups, if this moves to org scope.** Repo-scoped runners don't use groups. At org
  scope, a group limits which repos can use the runners. Add `--runnergroup <name>` to
  `config.sh` in `entrypoint.sh`, because a runner moved in GitHub's UI returns to the default
  group the next time it registers. Check that your plan allows custom groups first.
- **Resource limits.** `cpu_shares` makes runners yield CPU to Plex and other stacks only when
  the host is busy. `mem_limit` caps each `dind` at 4 GB and each runner at 12 GB, so a job over
  the limit is killed. Change them in `x-dind` and `x-runner`, which apply to every pair.
- **DNS skips Pi-hole.** `x-dind` sets public resolvers. Every container on the host reaches
  Pi-hole as one client, so a large restore can hit its rate limit and fail DNS for all of them.
- **Each pair has its own image cache.** GitHub gives a job to any idle runner, so an image
  can be pulled once per pair, and each copy uses vdisk space.
- **Each job starts clean, with exceptions.** The runner is ephemeral: it exits after one
  job, `restart: unless-stopped` restarts the same container, and the entrypoint resets the
  files and the daemon before registering again. The writable layer survives that restart,
  so a `sudo apt install` from a job, or a non-hidden file in the home directory, persists
  until the container is recreated.
- **Cleanup runs before each job.** Workspace, hidden home files, temp files, containers and
  volumes are cleared every time. Images are removed 7 days after they were pulled, and
  build cache after 7 days. Change `168h` in `entrypoint.sh` to adjust both.
- **Size the Docker vdisk for this stack.** The named volumes live inside Unraid's Docker
  vdisk, shared with every other stack. Cleanup has no size limit and can't interrupt a
  running job, so leave room for a week of images plus your largest job's workspace, per pair.
- **Editing `entrypoint.sh`** means copying it to appdata again and restarting the runners.
- **Editing `Dockerfile`** means copying it to appdata again and running Compose Up, which
  rebuilds the image; a restart keeps the old one.
- **Runner version.** `RUNNER_VERSION` in `Dockerfile` sets the version the image ships. A
  runner updates itself when GitHub requires a newer one, so a bump only saves that download.
