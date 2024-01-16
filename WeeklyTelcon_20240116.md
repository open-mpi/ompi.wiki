# Open MPI Weekly Telecon ---
* Dialup Info: (Do not post to public mailing list or public wiki)

## Attendees (on Web-ex)
* Tommy Janjusic (NVIDIA)
* Howard Pritchard (LANL)
* Christoph Niethammer (HLRS)
* Jeff Squyres (CISCO)
* Jacob Tronge (LANL)
* Todd Kordenbrock 
* Edgar Gabriel (AMD)
* Thomas Huber (Cornelis)
* Thomas Naughton (ORNL)
* Luke Robison (AWS)

---
# v4.1.x
* [v4.1.x Issues](https://github.com/open-mpi/ompi/issues?q=is%3Aopen+is%3Aissue+label%3A%22Target%3A+v4.1.x%22+-label%3A%22Target%3A+v5.0.x%22+-label%3A%22Target%3A+main%22+-label%3Aquestion); [v4.1.x Questions](https://github.com/open-mpi/ompi/issues?q=is%3Aopen+is%3Aissue+label%3A%22Target%3A+v4.1.x%22+-label%3A%22Target%3A+v5.0.x%22+-label%3A%22Target%3A+main%22+label%3Aquestion+)
    * [12005](https://github.com/open-mpi/ompi/pull/12005), Luke: maybe missing memory barrier, awaiting reproducer, likely to affect main, and v5.0.x
* [v4.1.x Open PRs](https://github.com/open-mpi/ompi/pulls?q=is%3Aopen+is%3Apr+label%3A%22Target%3A+v4.1.x%22)
* Next release end of Q1.

# v5.0.x
* [New issues since v5.0.1](https://github.com/open-mpi/ompi/issues?q=is%3Aissue+is%3Aopen+created%3A%3E%3D2023-12-20+label%3A%22Target%3A+v5.0.x%22)
    * [12233](https://github.com/open-mpi/ompi/issues/12233) Fixed in main
    * [Eror handler issue](https://github.com/open-mpi/ompi/issues/12201), [fixed in PRRTE](https://github.com/openpmix/prrte/pull/1905)
    * [Indexed types slow on IB](https://github.com/open-mpi/ompi/issues/12202), probably a feature for a later release, being worked on
* [v5.0.x Open PRs](https://github.com/open-mpi/ompi/pulls?q=is%3Aopen+is%3Apr+label%3A%22Target%3A+v5.0.x%22)
    * [12135](https://github.com/open-mpi/ompi/pull/12135), awaiting review on main, then good to merge
* [v5.0.x Issues](https://github.com/open-mpi/ompi/issues?q=is%3Aopen+is%3Aissue+label%3A%22Target%3A+v5.0.x%22+-label%3Aquestion+); [v5.0.x Questions](https://github.com/open-mpi/ompi/issues?q=is%3Aopen+is%3Aissue+label%3A%22Target%3A+v5.0.x%22+label%3Aquestion)
    * [12090](https://github.com/open-mpi/ompi/issues/12090) Check if this was ported over

# Main branch
* [Main Issues <1month old](https://github.com/open-mpi/ompi/issues?q=is%3Aissue+is%3Aopen+created%3A%3E%3D2023-12-16+-label%3A%22Target%3A+v5.0.x%22+-label%3A%22Target%3A+v4.1.x%22+-label%3A%22MPI+4.1%22+)
    * [12195](https://github.com/open-mpi/ompi/issues/12195), fixed in pmix, can be closed after advancing ptrs
* [Main Issues 1-3months old](https://github.com/open-mpi/ompi/issues?q=is%3Aissue+is%3Aopen+created%3A2023-09-16..2023-12-16+-label%3A%22Target%3A+v5.0.x%22+-label%3A%22Target%3A+v4.1.x%22+-label%3A%22MPI+4.1%22+)
    * Lots of MacOS fixes in, need to update and close
* [Older **Main** issues](https://github.com/open-mpi/ompi/issues?q=is%3Aissue+is%3Aopen+created%3A%3C%3D2023-09-16+-label%3A%22Target%3A+v5.0.x%22+-label%3A%22Target%3A+v4.1.x%22+-label%3A%22MPI+4.1%22)
    * [10988](https://github.com/open-mpi/ompi/issues/10988) will sync up with IBM on reproducer
* [Main PRs](https://github.com/open-mpi/ompi/pulls?page=1&q=is%3Aopen+is%3Apr+-label%3A%22Target%3A+v5.0.x%22+-label%3A%22Target%3A+v4.1.x%22+-label%3A%22%E2%9A%A0%EF%B8%8F+WIP-DNM%21%22)

# Additional Agenda Items
* Maybe this? [Issue 12228](https://github.com/open-mpi/ompi/issues/12228) "Proposal: provide mpiacc wrapper script"

Likely a moot point - need Gonzalo to provide a clearer justification and how-to for this.

* Discuss the MPI4PY PR and advancing the prrte/pmix shas to fix the regression on main introduced by the last sha advance

Will advance ptrs, should be good to go then.

# Misc.
* Moving forward we'll close issues which haven't received user responses in a while. Using bots to remove tagged issues with "awatting user info". Look into [1](https://github.com/marketplace/actions/close-issues-after-no-reply) or [2](https://docs.github.com/en/github-ae@latest/actions/managing-issues-and-pull-requests/closing-inactive-issues)


# TODO
* [ ] Need to discuss MPI 4.1
* [ ] Need to discuss MPI 4.0
* [ ] Discuss set v5.0.2 timeline
* [ ] Discuss v5.1.x feature list and timeline