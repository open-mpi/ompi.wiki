# Open MPI Weekly Telecon ---
* Dialup Info: (Do not post to public mailing list or public wiki)


## Attendees (on Web-ex)
* Tommy Janjusic (Nvidia)
* Ralph Castain
* Todd Kordenbrock
* Matthew Dosanjh (SNL)
* Thomas Huber (Cornelis)
* Aurelian Bouteiller (UTK)
* Edgar Gabriel (AMD)
* Joseph Schuchart (SBU)
* Jeff Squyres (Cisco)
* George Bosilca (Nvidia)
* Howard Pritchard (LANL)

---
# v4.1.x
* [v4.1.x Issues](https://github.com/open-mpi/ompi/issues?q=is%3Aopen+is%3Aissue+label%3A%22Target%3A+v4.1.x%22+-label%3A%22Target%3A+v5.0.x%22+-label%3A%22Target%3A+main%22+-label%3Aquestion); [v4.1.x Questions](https://github.com/open-mpi/ompi/issues?q=is%3Aopen+is%3Aissue+label%3A%22Target%3A+v4.1.x%22+-label%3A%22Target%3A+v5.0.x%22+-label%3A%22Target%3A+main%22+label%3Aquestion+)
* [v4.1.x Open PRs](https://github.com/open-mpi/ompi/pulls?q=is%3Aopen+is%3Apr+label%3A%22Target%3A+v4.1.x%22)

# v5.0.x
* [New issues](https://github.com/open-mpi/ompi/issues?q=is%3Aissue+is%3Aopen+created%3A%3E%3D2024-08-13+label%3A%22Target%3A+v5.0.x%22+)
* [New PRs](https://github.com/open-mpi/ompi/pulls?q=is%3Apr+is%3Aopen+created%3A%3E%3D2024-08-13+label%3A%22Target%3A+v5.0.x%22+)
* [Closed/Merged PRs](https://github.com/open-mpi/ompi/pulls?q=is%3Apr+is%3Aclosed+created%3A%3E%3D2024-08-13+label%3A%22Target%3A+v5.0.x%22+)
* [v5.0.x Open PRs](https://github.com/open-mpi/ompi/pulls?q=is%3Aopen+is%3Apr+label%3A%22Target%3A+v5.0.x%22)
* [v5.0.x Issues](https://github.com/open-mpi/ompi/issues?q=is%3Aopen+is%3Aissue+label%3A%22Target%3A+v5.0.x%22+-label%3Aquestion+); [v5.0.x Questions](https://github.com/open-mpi/ompi/issues?q=is%3Aopen+is%3Aissue+label%3A%22Target%3A+v5.0.x%22+label%3Aquestion)
* v5.0.7rc1 released a month ago or longer - timeline for v5.0.7

# Main branch
* [Main Issues](https://github.com/open-mpi/ompi/issues?q=is%3Aissue+is%3Aopen+-label%3A%22Target%3A+v5.0.x%22+-label%3A%22Target%3A+v4.1.x%22+-label%3A%22MPI+4.1%22+)
* [Main PRs](https://github.com/open-mpi/ompi/pulls?page=1&q=is%3Aopen+is%3Apr+-label%3A%22Target%3A+v5.0.x%22+-label%3A%22Target%3A+v4.1.x%22+-label%3A%22%E2%9A%A0%EF%B8%8F+WIP-DNM%21%22)

# Discussed PRs / Issues / Misc. stuff
* [6.0.0 feature list discussion](https://github.com/open-mpi/ompi/wiki/6.0.x-Feature-List)
* v5.0.7rc2 ??
* Build issues
* SLURM versioning issues due to packagers allowed to rebrand and tag different versions for their product
* Relocated builds and SLURM
* https://github.com/open-mpi/ompi/issues/13134
* -lto flag issue, discussed, and going to have a PR soonish
* v6.0.0 branching
   * Don't wait for MPI_T events for v6.0
   * Don't refresh ROMIO, just remove it
   * big count PR - reviews needed!

After the meeting
* Had followup discussion about `--prefix` issues
  * [[Meeting-2025-03-14.md]]

# TODO
* [ ] Explore cherry-pick bots
* [ ] Explore an MTT alternative
* [ ] MPI 4.1 revisit
* [ ] Revisit v6.0.x feature list to estimate branch off timeline.
* [ ] Mailing list...

# Notes
