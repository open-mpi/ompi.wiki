# Open MPI Weekly Telecon ---
* Dialup Info: (Do not post to public mailing list or public wiki)


## Attendees (on Web-ex)
* Jeff Squyres
* Christoph Niethammer
* David Bernholdt
* Edgar Gabriel
* George Bosilca
* Howard Pritchard
* Jacob Tronge
* Joseph Schuchart
* Manu Shantharam
* Thomas Huber
* Thomas Naughton
* Todd Kordenbrock
* Wenduo Wang

---
# v4.1.x
* [v4.1.x Issues](https://github.com/open-mpi/ompi/issues?q=is%3Aopen+is%3Aissue+label%3A%22Target%3A+v4.1.x%22+-label%3A%22Target%3A+v5.0.x%22+-label%3A%22Target%3A+main%22+-label%3Aquestion); [v4.1.x Questions](https://github.com/open-mpi/ompi/issues?q=is%3Aopen+is%3Aissue+label%3A%22Target%3A+v4.1.x%22+-label%3A%22Target%3A+v5.0.x%22+-label%3A%22Target%3A+main%22+label%3Aquestion+)
* [v4.1.x Open PRs](https://github.com/open-mpi/ompi/pulls?q=is%3Aopen+is%3Apr+label%3A%22Target%3A+v4.1.x%22)
* Next release when cycles allow it, or if there is a emergency


# v5.0.x
* [New issues since last meeting](https://github.com/open-mpi/ompi/issues?q=is%3Aissue+is%3Aopen+created%3A%3E%3D2024-06-11+label%3A%22Target%3A+v5.0.x%22+)
* [Open PRs since last meeting](https://github.com/open-mpi/ompi/pulls?q=is%3Apr+is%3Aopen+created%3A%3E%3D2024-06-11+label%3A%22Target%3A+v5.0.x%22+)
* [Closed/Merged PRs since last meeting](https://github.com/open-mpi/ompi/pulls?q=is%3Apr+is%3Aclosed+created%3A%3E%3D2024-06-11+label%3A%22Target%3A+v5.0.x%22+)
* [v5.0.x Open PRs](https://github.com/open-mpi/ompi/pulls?q=is%3Aopen+is%3Apr+label%3A%22Target%3A+v5.0.x%22)
* [v5.0.x Issues](https://github.com/open-mpi/ompi/issues?q=is%3Aopen+is%3Aissue+label%3A%22Target%3A+v5.0.x%22+-label%3Aquestion+); [v5.0.x Questions](https://github.com/open-mpi/ompi/issues?q=is%3Aopen+is%3Aissue+label%3A%22Target%3A+v5.0.x%22+label%3Aquestion)

# Main branch
* [Main Issues](https://github.com/open-mpi/ompi/issues?q=is%3Aissue+is%3Aopen+-label%3A%22Target%3A+v5.0.x%22+-label%3A%22Target%3A+v4.1.x%22+-label%3A%22MPI+4.1%22+)
* [Main PRs](https://github.com/open-mpi/ompi/pulls?page=1&q=is%3Aopen+is%3Apr+-label%3A%22Target%3A+v5.0.x%22+-label%3A%22Target%3A+v4.1.x%22+-label%3A%22%E2%9A%A0%EF%B8%8F+WIP-DNM%21%22)

# Follow-up Topics
* Revisit v6.0.x feature list to estimate branch off timeline.


# Discussed Topics
* Timeline and blockers for the next release branch.
  * The community is biased toward branching off only after main branch is feature-complete for the next release
  * The original timeline was before SC 2024 in September.
* Script wrapper, see https://github.com/open-mpi/ompi/issues/12609
  * Jeff suggested adding a test to catch this edge case.
* Big count https://github.com/open-mpi/ompi/pull/12621
  * Close to merge. Need a final review.
  * Beside this change we also need to modify the datatype engine to support large count.
* json parser https://github.com/open-mpi/ompi/pull/12531
  * Ralph brought up a problem with `--enable-visibility=no` which will expose more symbols. Wenduo will check the current state of the symbols with visibility disabled.
* acoll https://github.com/open-mpi/ompi/pull/12484
  * Need an owner file
  * Need to remove standalone license file
* Require C11 (needed for https://github.com/open-mpi/ompi/pull/12658)
  * Consensus is that C11 should be enforced for v6.0.x

# Additional Agenda Items
* N/A

# TODO
* [ ] Explore cherry-pick bots
* [ ] Explore an MTT alternative
* [ ] v6.0 feature set revisit
* [ ] MPI 4.1 revisit
* [ ] Check requirements, there was an IBM CI running on PRRTE (sept. 2023)

# Notes