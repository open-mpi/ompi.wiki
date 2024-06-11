# Open MPI Weekly Telecon ---
* Dialup Info: (Do not post to public mailing list or public wiki)


## Attendees (on Web-ex)
* Tommy Janjusic (NVIDIA)
* Jeff Squyres (CISCO)
* Luke Robison (Amazon)
* Edgar Gabriel (AMD)
* Todd Kordenbrock
* Manu Shantharam (AMD)
* Howard Pritchard (LANL)
* Wenduo Wang (Amazon)
* George Bosilca (NVIDIA)
* Josheph Schuhart (SBU)
* Todd Kordenbrock
* Aurelien Bouteiller (UTK)


---
# v4.1.x
* [v4.1.x Issues](https://github.com/open-mpi/ompi/issues?q=is%3Aopen+is%3Aissue+label%3A%22Target%3A+v4.1.x%22+-label%3A%22Target%3A+v5.0.x%22+-label%3A%22Target%3A+main%22+-label%3Aquestion); [v4.1.x Questions](https://github.com/open-mpi/ompi/issues?q=is%3Aopen+is%3Aissue+label%3A%22Target%3A+v4.1.x%22+-label%3A%22Target%3A+v5.0.x%22+-label%3A%22Target%3A+main%22+label%3Aquestion+)
* [v4.1.x Open PRs](https://github.com/open-mpi/ompi/pulls?q=is%3Aopen+is%3Apr+label%3A%22Target%3A+v4.1.x%22)
* Next release when cycles allow it, or if there is a emergency


# v5.0.x
* [New issues since v5.0.3](https://github.com/open-mpi/ompi/issues?q=is%3Aissue+is%3Aopen+created%3A%3E%3D2024-04-09+label%3A%22Target%3A+v5.0.x%22+)
* [Open PRs since v5.0.3](https://github.com/open-mpi/ompi/pulls?q=is%3Apr+is%3Aopen+created%3A%3E%3D2024-04-09+label%3A%22Target%3A+v5.0.x%22+)
* [Closed/Merged PRs since v5.0.3](https://github.com/open-mpi/ompi/pulls?q=is%3Apr+is%3Aclosed+created%3A%3E%3D2024-04-09+label%3A%22Target%3A+v5.0.x%22+)
* [v5.0.x Open PRs](https://github.com/open-mpi/ompi/pulls?q=is%3Aopen+is%3Apr+label%3A%22Target%3A+v5.0.x%22)
* [v5.0.x Issues](https://github.com/open-mpi/ompi/issues?q=is%3Aopen+is%3Aissue+label%3A%22Target%3A+v5.0.x%22+-label%3Aquestion+); [v5.0.x Questions](https://github.com/open-mpi/ompi/issues?q=is%3Aopen+is%3Aissue+label%3A%22Target%3A+v5.0.x%22+label%3Aquestion)

* PRTE issue if PMIx upgrades from v4.x to v5.x without also rebuilding PRTE
    * PMIx changed some internal data structures between v4.x and v5.x (specifically, they are not part of the PMIx public API).
    * The PMIx public API did not change between v4.x and v5.x, so the libpmix .so number did not change to reflect an incompatibility.
    * PRTE uses the internal PMIx data structures, however, and is affected by the changes between PMIx v4.x and v5.x.
    * Meaning: if you build+install PRTE against PMIx v4.x and then upgrade to PMIx v5.x without also re-building PRTE, PRTE will almost certainly segv.
    * Since PRTE is the back-end of mpirun, this affects Open MPI as well.
    * Upstream PRTE is likely to put in a run-time check to print an error and abort (before segv'ing) when detecting this case.
    * See https://github.com/openpmix/prrte/pull/1982 , **pull this PR into our fork**
    * Runtime test suite, from IBM check with Josh H.
        * Check requirements, there was an IBM CI running on PRRTE (sept. 2023), 

# Main branch
* [Main Issues](https://github.com/open-mpi/ompi/issues?q=is%3Aissue+is%3Aopen+-label%3A%22Target%3A+v5.0.x%22+-label%3A%22Target%3A+v4.1.x%22+-label%3A%22MPI+4.1%22+)
* [Main PRs](https://github.com/open-mpi/ompi/pulls?page=1&q=is%3Aopen+is%3Apr+-label%3A%22Target%3A+v5.0.x%22+-label%3A%22Target%3A+v4.1.x%22+-label%3A%22%E2%9A%A0%EF%B8%8F+WIP-DNM%21%22)

# Additional Agenda Items
* Now we have our own PRRTE. People should watch out for pull requests https://github.com/open-mpi/prrte/pulls
* [ompi/pull/12356](https://github.com/open-mpi/ompi/pull/12356#issuecomment-2147519153)
* cuda reduction, cuda mem topic (Joseph)
    * https://github.com/open-mpi/ompi/pull/12356 , merge
    * Add CUDA/HIP implementations of reduction operators #12569 (large PR, needs reviewers)
        * only have the CUDA backend, generate HIP
            * 
* acoll PR, needs to be merged for v6.0
    * https://github.com/open-mpi/ompi/pull/12484
        * needs to be reviewed, disabled by default
* Large count stuff before fork
* **Fork sometime in v6.0 July **

* Introduce new JSON parser utility #12531
 
# TODO
* [X] Need to discuss MPI 4.1
* [X] Need to discuss MPI 4.0
* [X] Discuss set v5.0.4 timeline
* [ ] Discuss v6.0 feature list and timeline
* [X] Discuss 6.0: BigCount
* [ ] Explore cherry-pick bots
* [ ] Explore an MTT alternative

# Notes