# Open MPI Weekly Telecon ---
* Dialup Info: (Do not post to public mailing list or public wiki)

## Attendees (on Web-ex)
* Tommy Janjusic (NVIDIA)
* Jeff Squyres (CISCO)
* Aurelien Bouteiller (UTK)
* Christoph Niethammer (HLRS)
* David Bernholdt (ORNL)
* Luke Robison (AWS)
* Matthew Dosanjih
* Thomas Huber (Cornelis)
* Todd Kordenbrock
* Wendua Wang (AWS)

---
# v4.1.x
* [v4.1.x Issues](https://github.com/open-mpi/ompi/issues?q=is%3Aopen+is%3Aissue+label%3A%22Target%3A+v4.1.x%22+-label%3A%22Target%3A+v5.0.x%22+-label%3A%22Target%3A+main%22+-label%3Aquestion); [v4.1.x Questions](https://github.com/open-mpi/ompi/issues?q=is%3Aopen+is%3Aissue+label%3A%22Target%3A+v4.1.x%22+-label%3A%22Target%3A+v5.0.x%22+-label%3A%22Target%3A+main%22+label%3Aquestion+)
    * [12270](https://github.com/open-mpi/ompi/issues/12270): btl smcuda hang in v4.1.5
* [v4.1.x Open PRs](https://github.com/open-mpi/ompi/pulls?q=is%3Aopen+is%3Apr+label%3A%22Target%3A+v4.1.x%22)
* Next release end of Q1.

# v5.0.x
* [New issues since v5.0.2](https://github.com/open-mpi/ompi/issues?q=is%3Aissue+is%3Aopen+created%3A%3E%3D2024-02-06+label%3A%22Target%3A+v5.0.x%22+)
* [Open PRs since v5.0.2](https://github.com/open-mpi/ompi/pulls?q=is%3Apr+is%3Aopen+created%3A%3E%3D2024-02-06+label%3A%22Target%3A+v5.0.x%22+)
* [Closed/Merged PRs since v5.0.2](https://github.com/open-mpi/ompi/pulls?q=is%3Apr+is%3Aclosed+created%3A%3E%3D2024-02-07+label%3A%22Target%3A+v5.0.x%22+)
* [v5.0.x Open PRs](https://github.com/open-mpi/ompi/pulls?q=is%3Aopen+is%3Apr+label%3A%22Target%3A+v5.0.x%22)
* [v5.0.x Issues](https://github.com/open-mpi/ompi/issues?q=is%3Aopen+is%3Aissue+label%3A%22Target%3A+v5.0.x%22+-label%3Aquestion+); [v5.0.x Questions](https://github.com/open-mpi/ompi/issues?q=is%3Aopen+is%3Aissue+label%3A%22Target%3A+v5.0.x%22+label%3Aquestion)
* [#7795](https://github.com/open-mpi/ompi/issues/7795) HDF5 old issue, discuss
* [#7693](https://github.com/open-mpi/ompi/issues/7693)
* TODO, link oldest issues

# Main branch
* [Main Issues <1month old](https://github.com/open-mpi/ompi/issues?q=is%3Aissue+is%3Aopen+created%3A%3E%3D2024-01-01+-label%3A%22Target%3A+v5.0.x%22+-label%3A%22Target%3A+v4.1.x%22+-label%3A%22MPI+4.1%22)
* [Main Issues 1-3months old](https://github.com/open-mpi/ompi/issues?q=is%3Aissue+is%3Aopen+created%3A2023-10-01..2024-01-01+-label%3A%22Target%3A+v5.0.x%22+-label%3A%22Target%3A+v4.1.x%22+-label%3A%22MPI+4.1%22)
* [Older **Main** issues](https://github.com/open-mpi/ompi/issues?q=is%3Aissue+is%3Aopen+created%3A%3C%3D2023-10-01+-label%3A%22Target%3A+v5.0.x%22+-label%3A%22Target%3A+v4.1.x%22+-label%3A%22MPI+4.1%22)
* [Main PRs](https://github.com/open-mpi/ompi/pulls?page=1&q=is%3Aopen+is%3Apr+-label%3A%22Target%3A+v5.0.x%22+-label%3A%22Target%3A+v4.1.x%22+-label%3A%22%E2%9A%A0%EF%B8%8F+WIP-DNM%21%22)

# Additional Agenda Items
* Jeff: auto-close issues bot should be ready.  Example issues on Jeff's fork, where they went "stale" after 1 day, and "closed" 2 days after that:
  * Ignored by the bot / can stay open forever: https://github.com/jsquyres/ompi/issues/16
  * Opened by me, eventually stale and then closed: https://github.com/jsquyres/ompi/issues/19
  * Opened by someone else, stale, un-stale, and then stale again, and then closed: https://github.com/jsquyres/ompi/issues/20
  * Draft PR for the OMPI community repo:
    * https://github.com/open-mpi/ompi/pull/12329
    * Mark issues stale after 14 days
    * Auto-close issues 14 days after going stale
* F2F tentative dates: Wednesday, April 24 - Friday, April 26 at Austin (AMD)

# TODO
* [ ] Need to discuss MPI 4.1
* [ ] Need to discuss MPI 4.0
* [ ] Discuss set v5.0.3 timeline
* [ ] Discuss v5.1.x feature list and timeline
* [ ] Dig into libcudadir
* [ ] F2F
* [ ] 5.1.x: BigCount 

# Notes