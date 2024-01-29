# Open MPI Weekly Telecon ---
* Dialup Info: (Do not post to public mailing list or public wiki)

## Attendees (on Web-ex)
* TBA

---
# v4.1.x
* [v4.1.x Issues](https://github.com/open-mpi/ompi/issues?q=is%3Aopen+is%3Aissue+label%3A%22Target%3A+v4.1.x%22+-label%3A%22Target%3A+v5.0.x%22+-label%3A%22Target%3A+main%22+-label%3Aquestion); [v4.1.x Questions](https://github.com/open-mpi/ompi/issues?q=is%3Aopen+is%3Aissue+label%3A%22Target%3A+v4.1.x%22+-label%3A%22Target%3A+v5.0.x%22+-label%3A%22Target%3A+main%22+label%3Aquestion+)
    * [12270](https://github.com/open-mpi/ompi/issues/12270): btl smcuda hang in v4.1.5
* [v4.1.x Open PRs](https://github.com/open-mpi/ompi/pulls?q=is%3Aopen+is%3Apr+label%3A%22Target%3A+v4.1.x%22)
* Next release end of Q1.

# v5.0.x
* [New issues since v5.0.1](https://github.com/open-mpi/ompi/issues?q=is%3Aissue+is%3Aopen+created%3A%3E%3D2023-12-20+label%3A%22Target%3A+v5.0.x%22)
* [Open PRs since v5.0.1](https://github.com/open-mpi/ompi/pulls?q=is%3Apr+is%3Aopen+created%3A%3E%3D2023-12-20+label%3A%22Target%3A+v5.0.x%22)
* [Closed/Merged PRs since v5.0.1](https://github.com/open-mpi/ompi/pulls?q=is%3Apr+is%3Aclosed+created%3A%3E%3D2023-12-20+label%3A%22Target%3A+v5.0.x%22+)
* [v5.0.x Open PRs](https://github.com/open-mpi/ompi/pulls?q=is%3Aopen+is%3Apr+label%3A%22Target%3A+v5.0.x%22)
    * Non-critical changes will be held back until 5.0.2 release
    * [12135](https://github.com/open-mpi/ompi/pull/12135), will merge after 5.0.2.
* [v5.0.x Issues](https://github.com/open-mpi/ompi/issues?q=is%3Aopen+is%3Aissue+label%3A%22Target%3A+v5.0.x%22+-label%3Aquestion+); [v5.0.x Questions](https://github.com/open-mpi/ompi/issues?q=is%3Aopen+is%3Aissue+label%3A%22Target%3A+v5.0.x%22+label%3Aquestion)
* v5.0.2 delayed

# Main branch
* [Main Issues <1month old](https://github.com/open-mpi/ompi/issues?q=is%3Aissue+is%3Aopen+created%3A%3E%3D2023-12-16+-label%3A%22Target%3A+v5.0.x%22+-label%3A%22Target%3A+v4.1.x%22+-label%3A%22MPI+4.1%22+)
* [Main Issues 1-3months old](https://github.com/open-mpi/ompi/issues?q=is%3Aissue+is%3Aopen+created%3A2023-09-16..2023-12-16+-label%3A%22Target%3A+v5.0.x%22+-label%3A%22Target%3A+v4.1.x%22+-label%3A%22MPI+4.1%22+)
* [Older **Main** issues](https://github.com/open-mpi/ompi/issues?q=is%3Aissue+is%3Aopen+created%3A%3C%3D2023-09-16+-label%3A%22Target%3A+v5.0.x%22+-label%3A%22Target%3A+v4.1.x%22+-label%3A%22MPI+4.1%22)
* [Main PRs](https://github.com/open-mpi/ompi/pulls?page=1&q=is%3Aopen+is%3Apr+-label%3A%22Target%3A+v5.0.x%22+-label%3A%22Target%3A+v4.1.x%22+-label%3A%22%E2%9A%A0%EF%B8%8F+WIP-DNM%21%22)

# Additional Agenda Items
* Jeff: Discuss using a label to auto-close Github issues after a timeout.
    * Moving forward we'll close issues which haven't received user responses in a while. Using bots to remove tagged issues with "awatting user info". Look into [1](https://github.com/marketplace/actions/close-issues-after-no-reply) or [2](https://docs.github.com/en/github-ae@latest/actions/managing-issues-and-pull-requests/closing-inactive-issues)
* Luke: Looking for ideas on how we can cache SMSC endpoints for use in hierarchy-aware collectives. [Draft PR](https://github.com/open-mpi/ompi/pull/12272)


# TODO
* [ ] Need to discuss MPI 4.1
* [ ] Need to discuss MPI 4.0
* [X] Discuss set v5.0.2 timeline
* [ ] Discuss v5.1.x feature list and timeline
* [ ] Dig into libcudadir
* [ ] F2F