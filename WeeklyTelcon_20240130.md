# Open MPI Weekly Telecon ---
* Dialup Info: (Do not post to public mailing list or public wiki)

## Attendees (on Web-ex)
* Tommy Janjusic (NVIDIA)
* Christoph Niethammer (HLRS)
* Joseph Schuchart (UTK)
* Todd Kordenbrock 
* Luke Robison (AWS)
* Jeff Squyres (CISCO)
* Edgar Gabriel (AMD)
* Thomas Huber (Cornelis)
* Wenduo Wang (AWS)
* David Bernholdt (ORNL)
* Thomas Naughton (ORNL)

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
* Jeff: Progress on testing using automation to close tickets where we need user to reply, but they don't reply
   * Use two different bots:
     * https://github.com/marketplace/actions/close-stale-issues
     * https://github.com/marketplace/actions/close-issues-after-no-reply
   * Requirements:
     * Only do this automation on github issues where we apply a specific label (e.g., "needs-reply")
     * If anyone replies who does not have write perms to the repo, automation remotes the "needs-reply" label
     * If X time goes by with no replies, bot adds a polite comment "We're still waiting for a reply; if Y more time goes by with no reply, we'll close this issue"
     * If Y more time goes by with no replies, bot adds a polite comment "We're assuming this issue has been abandoned, and will close it", and then actually closes the issue.
   * Testing on Jeff's fork.
     * [Issue with no label, so it won't go stale/close](https://github.com/jsquyres/ompi/issues/16)
     * [Issue with label, so it should get stale and eventually close](https://github.com/jsquyres/ompi/issues/19)
     * [Issue showing automation remove the label when user replied to the issue](https://github.com/jsquyres/ompi/issues/20) -- should go stale/auto-close because I **re-applied** the `needs-reply` label
* Luke: Looking for ideas on how we can cache SMSC endpoints for use in hierarchy-aware collectives. [Draft PR](https://github.com/open-mpi/ompi/pull/12272)
* Edgar: face-to-face engineering meeting in Spring in Austin?

# TODO
* [ ] Need to discuss MPI 4.1
* [ ] Need to discuss MPI 4.0
* [X] Discuss set v5.0.2 timeline
* [ ] Discuss v5.1.x feature list and timeline
* [ ] Dig into libcudadir
* [ ] F2F

# Notes
[Slow MPI_Group_difference · Issue #12286 · open-mpi/ompi (github.com)](https://github.com/open-mpi/ompi/issues/12286)
Short explanation no promises

V4.1 btl_smcuda hang - reproduce in main? Luke is looking into it next week
Maybe Edgar can also reproduce, will check

[[v4.1.x] fix atomic operations opal_atomic_compare_exchange_strong_ in arm64 by yuncliu · Pull Request #12005 · open-mpi/ompi (github.com)](https://github.com/open-mpi/ompi/pull/12005) keep open until resolution on main

^ critical, but not marked as blocker yet

[Newer versions of OpenMPI are unable to locate CUDA support. · Issue #12264 · open-mpi/ompi (github.com)](https://github.com/open-mpi/ompi/issues/12264)

Config/opal_check_cuda check for with-cuda-libdir

[smsc/xpmem: Refactor reg-cache to use tree's find() instead of iterate() by gkatev · Pull Request #11358 · open-mpi/ompi (github.com)](https://github.com/open-mpi/ompi/pull/11358)
Probably needs merged, and maybe solve: [WIP: Add smsc endpoints to HAN by lrbison · Pull Request #12272 · open-mpi/ompi (github.com)](https://github.com/open-mpi/ompi/pull/12272)
Luke will take a look at smsc reg