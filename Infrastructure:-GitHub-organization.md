* [Owners](https://github.com/orgs/sagemath/people?query=role%3Aowner) as of 2024-06: @fchapoton, @haraldschilly, @jhpalmieri, @jplab, @mkoeppe, @nthiery, @roed314, @saraedum, @vbraun, @williamstein

* Maintainers role: Duties, privileges, appointment procedure

- Duty (daily): Approve [workflow runs for PRs by new contributors that are waiting for approval](https://github.com/sagemath/sage/actions?query=is%3Aaction_required++)
  - this requires at least "Write" privileges, see https://docs.github.com/en/actions/managing-workflow-runs/approving-workflow-runs-from-public-forks#about-workflow-runs-from-public-forks
  - to batch-delete workflow runs that never got approved and do not need to be run any more: `gh run list --status action_required --branch pol-quotient-deg --limit 200 --json databaseId --jq '.[].databaseId' | xargs -n 1 gh run delete`
- Duty (weekly): Assign [closed issues, merged PRs without release milestone](https://github.com/sagemath/sage/issues?q=is%3Aissue+is%3Aclosed+no%3Amilestone+) to the current milestone
- Duty (weekly): Monitor the workflows [CI Linux](https://github.com/sagemath/sage/actions/workflows/ci-linux.yml) (default), [push to Docker Hub](https://github.com/sagemath/sage/actions/workflows/push_to_docker_hub.yml), [publish to GH Releases and PyPI](https://github.com/sagemath/sage/actions/workflows/dist.yml); hot-fix and restart if necessary
- Duty (weekly): Monitor the long-running CI workflows of development releases (check for broken portability)
- Duty (monthly): Monitor the long-running CI workflows of development releases (check for broken optional packages)
- Duty (monthly): Organize preparation of [Release Tours](https://wiki.sagemath.org/ReleaseTours)
- Duty (monthly): Open a new release milestone when it is time
- Duty: Add people to the Triage role when appropriate
- Duty: Create new labels when appropriate
- Duty: Monitor/configure the GH Actions workflow that updates labels https://groups.google.com/g/sage-devel/c/sulCa-6EZRA/m/6P6ZCCzkAAAJ