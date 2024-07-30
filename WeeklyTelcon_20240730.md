# Open MPI Weekly Telecon
* Dialup Info: (Do not post to public mailing list or public wiki)


## Attendees (on Web-ex)
* TBD

---

# New Agenda Items
* C11 related: https://github.com/open-mpi/ompi/pull/12660
  * Attendees have a consensus that we want to require C11 on main branch, and as a result RHEL 7 with the default GCC will not be supported. The user must upgrade their GCC or switch to a different OS with newer GCC.
  * In order to avoid surprised, we would like to send out a notice in advance.
* Large-count topic: datatype engine https://github.com/open-mpi/ompi/pull/12351
  * While we want to support the large count APIs, we do not expect real applications to use UINT64_MAX counts.
  * We want to be careful with changing internal data structures, e.g. ABI compatibility, cacheline alignment, etc.
  * Will continue the discussion offline. Should schedule a separate call to discuss. 
* OFI accelerator topic: NIC selection https://github.com/open-mpi/ompi/pull/11716
  * Thomas(ORNL) is interested in testing out the feature.
* ~~accelerator topic: ZE support question~~
* mca parameter aliasing across projects (instead of components)
  * This is a continued discussion from slack. The issue was exposed in https://github.com/open-mpi/ompi/issues/12682. It is a release blocker for 5.0.6.
  * Accelerator framework also missed MCA parameter naming, see [#12721](https://github.com/open-mpi/ompi/pull/12721)

# Follow-up Topics From Previous Meeting
* Revisit v6.0.x feature list to estimate branch off timeline.



# v4.1.x
* [v4.1.x Issues](https://github.com/open-mpi/ompi/issues?q=is%3Aopen+is%3Aissue+label%3A%22Target%3A+v4.1.x%22+-label%3A%22Target%3A+v5.0.x%22+-label%3A%22Target%3A+main%22+-label%3Aquestion); [v4.1.x Questions](https://github.com/open-mpi/ompi/issues?q=is%3Aopen+is%3Aissue+label%3A%22Target%3A+v4.1.x%22+-label%3A%22Target%3A+v5.0.x%22+-label%3A%22Target%3A+main%22+label%3Aquestion+)
* [v4.1.x Open PRs](https://github.com/open-mpi/ompi/pulls?q=is%3Aopen+is%3Apr+label%3A%22Target%3A+v4.1.x%22)
* Next release when cycles allow it, or if there is a emergency


# v5.0.x
* [New issues since last meeting](https://github.com/open-mpi/ompi/issues?q=is%3Aissue+is%3Aopen+created%3A%3E%3D2024-07-09+label%3A%22Target%3A+v5.0.x%22+)
* [Open PRs since last meeting](https://github.com/open-mpi/ompi/pulls?q=is%3Apr+is%3Aopen+created%3A%3E%3D2024-07-09+label%3A%22Target%3A+v5.0.x%22+)
* [Closed/Merged PRs since last meeting](https://github.com/open-mpi/ompi/pulls?q=is%3Apr+is%3Aclosed+created%3A%3E%3D2024-07-09+label%3A%22Target%3A+v5.0.x%22+)
* [v5.0.x Open PRs](https://github.com/open-mpi/ompi/pulls?q=is%3Aopen+is%3Apr+label%3A%22Target%3A+v5.0.x%22)
* [v5.0.x Issues](https://github.com/open-mpi/ompi/issues?q=is%3Aopen+is%3Aissue+label%3A%22Target%3A+v5.0.x%22+-label%3Aquestion+); [v5.0.x Questions](https://github.com/open-mpi/ompi/issues?q=is%3Aopen+is%3Aissue+label%3A%22Target%3A+v5.0.x%22+label%3Aquestion)

# Main branch
* [Main Issues](https://github.com/open-mpi/ompi/issues?q=is%3Aissue+is%3Aopen+-label%3A%22Target%3A+v5.0.x%22+-label%3A%22Target%3A+v4.1.x%22+-label%3A%22MPI+4.1%22+)
* [Main PRs](https://github.com/open-mpi/ompi/pulls?page=1&q=is%3Aopen+is%3Apr+-label%3A%22Target%3A+v5.0.x%22+-label%3A%22Target%3A+v4.1.x%22+-label%3A%22%E2%9A%A0%EF%B8%8F+WIP-DNM%21%22)


# TODO
* [ ] Explore cherry-pick bots
* [ ] Explore an MTT alternative
* [ ] v6.0 feature set revisit
* [ ] MPI 4.1 revisit
* [ ] Check requirements, there was an IBM CI running on PRRTE (sept. 2023)