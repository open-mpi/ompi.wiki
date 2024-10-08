# Open MPI Weekly Telecon ---
* Dialup Info: (Do not post to public mailing list or public wiki)


## Attendees (on Web-ex)
* TBA


---
# v4.1.x
* [v4.1.x Issues](https://github.com/open-mpi/ompi/issues?q=is%3Aopen+is%3Aissue+label%3A%22Target%3A+v4.1.x%22+-label%3A%22Target%3A+v5.0.x%22+-label%3A%22Target%3A+main%22+-label%3Aquestion); [v4.1.x Questions](https://github.com/open-mpi/ompi/issues?q=is%3Aopen+is%3Aissue+label%3A%22Target%3A+v4.1.x%22+-label%3A%22Target%3A+v5.0.x%22+-label%3A%22Target%3A+main%22+label%3Aquestion+)
* [v4.1.x Open PRs](https://github.com/open-mpi/ompi/pulls?q=is%3Aopen+is%3Apr+label%3A%22Target%3A+v4.1.x%22)
* Next release when cycles allow it, or if there is a emergency


# v5.0.x
* [New issues](https://github.com/open-mpi/ompi/issues?q=is%3Aissue+is%3Aopen+created%3A%3E%3D2024-08-13+label%3A%22Target%3A+v5.0.x%22+)
* [New PRs](https://github.com/open-mpi/ompi/pulls?q=is%3Apr+is%3Aopen+created%3A%3E%3D2024-08-13+label%3A%22Target%3A+v5.0.x%22+)
* [Closed/Merged PRs](https://github.com/open-mpi/ompi/pulls?q=is%3Apr+is%3Aclosed+created%3A%3E%3D2024-08-13+label%3A%22Target%3A+v5.0.x%22+)
* [v5.0.x Open PRs](https://github.com/open-mpi/ompi/pulls?q=is%3Aopen+is%3Apr+label%3A%22Target%3A+v5.0.x%22)
* [v5.0.x Issues](https://github.com/open-mpi/ompi/issues?q=is%3Aopen+is%3Aissue+label%3A%22Target%3A+v5.0.x%22+-label%3Aquestion+); [v5.0.x Questions](https://github.com/open-mpi/ompi/issues?q=is%3Aopen+is%3Aissue+label%3A%22Target%3A+v5.0.x%22+label%3Aquestion)

# Main branch
* [Main Issues](https://github.com/open-mpi/ompi/issues?q=is%3Aissue+is%3Aopen+-label%3A%22Target%3A+v5.0.x%22+-label%3A%22Target%3A+v4.1.x%22+-label%3A%22MPI+4.1%22+)
* [Main PRs](https://github.com/open-mpi/ompi/pulls?page=1&q=is%3Aopen+is%3Apr+-label%3A%22Target%3A+v5.0.x%22+-label%3A%22Target%3A+v4.1.x%22+-label%3A%22%E2%9A%A0%EF%B8%8F+WIP-DNM%21%22)

# Follow-up Topics
* Revisit v6.0.x feature list to estimate branch off timeline.

# Discussed Topics
* NUMA support in v6.0
    * Ditch hwloc v1.x support
    * Deprecate NUMA to Package with a warning to users about numa behavior.

* v5.0.x next release
    * AMD needs a relatively quick release, will reach out on a potential date, before SC.

https://github.com/open-mpi/ompi/pull/12836
* PMIx, PRRTE build versions, --internal, vs update submodule pointers

# Additional Agenda Items
    * setup hdf test suite

* Response to https://github.com/open-mpi/ompi/issues/12815
* https://github.com/open-mpi/ompi/pull/12122

# TODO
* [ ] Explore cherry-pick bots
* [ ] Explore an MTT alternative
* [ ] v6.0 feature set revisit
* [ ] MPI 4.1 revisit

# Notes