# Open MPI Weekly Telecon
---
* Dialup Info: (Do not post to public mailing list or public wiki)

## Attendees (on Web-ex)
* Akshay Venkatesh (NVIDIA)
* Brendan Cunningham (Intel)
* Harumi Kuno (HPE)
* Howard Pritchard (LANL)
* Jeff Squyres (Cisco)
* Matthew Dosanjh (Sandia)
* Michael Heinz (Intel)
* Ralph Castain (Intel)
* Todd Kordenbrock (Sandia)
* Artem Polyakov (Mellanox)
* Brandon Yates (Intel)
* Josh Hursey (IBM)

### not there today (I keep this for easy cut-n-paste for future notes)
* Brian Barrett (AWS)
* David Bernhold (ORNL)
* Edgar Gabriel (UH)
* George Bosilca (UTK)
* Joshua Ladd (Mellanox)
* Mark Allen (IBM)
* Matias Cabral (Intel)
* Nathan Hjelm (Google)
* Noah Evans (Sandia)
* Thomas Naughton (ORNL)
* Xin Zhao (Mellanox)
* mohan (AWS)

---
## Agenda/New Business

## Discuss some of the recent pull requests submitted by Erik Zeiske

* One was merged, the other (in ompi-scripts) is still waiting on
  Brian Barrett (the drop-in shell script for Jenkins --
  https://github.com/open-mpi/ompi-scripts/pull/22).
* https://github.com/open-mpi/ompi/pull/6803: OSC 32-bit fixes.  Seems
  like a no-brainer; try to get @bosilca and/or @hjelmn to reply.  If
  not, merge next week.
* No other PRs seem to be pending.

## Discuss PR 6915

Specifically: https://github.com/open-mpi/ompi/pull/6915#issuecomment-524992073

Concluded:

1. Let's re-open and merge this regex/naieve component for v4.0.x.
   Josh Hursey made good arguments for it:
   - It's a simple, passthru component that will _always_ work,
     *guaranteed* (especially good since we know the default one may
     fail in some cases).
   - Remember: we removed regex on master because we determined that
     it's a losing battle.  So this is a v4.0.x-only issue.
1. Consensus was that we should *also* have a zlib-based component for
   v4.0.x.  That will be a future feature request, and will not block
   any release (E.g., it _could_ make it to v4.0.2, but it could just
   as easily slip to a future v4.0.x).

---
## Infrastrastructure

### Process enforcement bots
* No update (Brian on vacation)

### Submodule prototype
* Merged `--recurse-submodules` update into `ompi-scripts` Jenkins
  script as first step.  Let's see if that works.

---
## Release Branches
### Blockers [All Open Blockers](https://github.com/open-mpi/ompi/labels/blocker)
### Review v3.0.x [Milestones v3.0.4](https://github.com/open-mpi/ompi/milestone/99)
* No new news
### Review v3.1.x [Milestones v3.1.4](https://github.com/open-mpi/ompi/milestone/99)
* No new news

### Review v4.0.x [Milestones v4.0.2](https://github.com/open-mpi/ompi/milestone/27)

* Rolled 4.0.2rc1 this morning.  Still need to send the email.
* Still have some issues; we expect to still have to do an rc2, e.g.,
  https://github.com/open-mpi/ompi/issues/6932.
* [See older weekday notes for prior items](WeeklyTelecon_20190827).


### Review Master [Master Pull Requests](https://github.com/open-mpi/ompi/pulls?utf8=%E2%9C%93&q=is%3Apr+is%3Aopen+base%3Amaster)
* IBM's PGI test has NEVER worked.  Is it a real issue or local to IBM.
* nVidia bought PGI, perhaps someone there could take a look?
   * Akshay said he'd talk to a PGI person at nVidia to see.
* PR6556 and 6621 should go to the release branches.
   * no update


### CI status
* Cray running into problems again.  :frown:


### v5.0.0
* No discussion this week.
* [See older weekday notes for prior items](WeeklyTelecon_20190827).

---
## Depdendancies
### PMIx Update
* No discussion this week.
* [See older weekday notes for prior items](WeeklyTelecon_20190827).

## ORTE/PRRTE
* No discussion this week.
* [See older weekday notes for prior items](WeeklyTelecon_20190827).


---
## Next face to face


## MTT
* IBM has to triage some failures on master and v4.0.x and some test
  build issues.  Josh Hursey thought they might be accidentally mixing
  XLC and PGI compilers.  Will investigate.
* Cisco has a build failure to investigate.

---
### Back to 2019 [[WeeklyTelcon-2019]]
