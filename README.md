# GHCR mirror for the 10-instance SWE-bench Lite pilot

Why: the HPC login node can pull from `ghcr.io` and `quay.io` (verified), but
**Docker Hub is blocked** there. The official SWE-bench images live only on
Docker Hub (`swebench/sweb.eval.x86_64.<instance>:latest`). This workflow copies
the 10 pilot images from Docker Hub to GHCR once, using a GitHub runner (which
does have Docker Hub access), so the HPC can pull them with Singularity.

## What the owner does (once, ~15 minutes)

1. Create a **public** repository on GitHub, e.g. `swe-mirror` (owner `saakolch`).
2. In that repository create the file `.github/workflows/mirror.yml` with the
   content of [`mirror.yml`](mirror.yml) from this folder.
3. Commit. Then open **Actions → mirror-swebench-images → Run workflow**.
   10 jobs run in parallel; each pulls ~2 GB and pushes it to
   `ghcr.io/saakolch/swebench/<instance>:latest`.
4. After the run: GitHub → your profile → **Packages** → each of the 10
   `swebench/<instance>` packages → *Package settings* → **Change visibility →
   Public**. (Anonymous pulls from the HPC then work; otherwise give me a
   read-only `read:packages` token and I pull with credentials.)

Accepted instances are listed in [`instances.txt`](instances.txt).

## What the HPC side does (me, no action from the owner)

```bash
singularity pull swe_pytest-dev__pytest-11143.sif \
  docker://ghcr.io/saakolch/swebench/pytest-dev__pytest-11143:latest
singularity exec --containall --writable-tmpfs \
  --bind <task-dir>:/testbed swe_pytest-dev__pytest-11143.sif bash -lc '...'
```

Then the Apptainer executor and the official grading run per instance, and the
10-task H0 pilot starts.

## Image tag format

Official SWE-bench image name (from `swebench.harness.constants`):
`swebench/sweb.eval.x86_64.<instance_id>:latest` — the repo part is
`sweb.eval.<arch>.<instance_id>`, so the workflow builds it as
`swebench/sweb.eval.x86_64.${instance}:latest`.
