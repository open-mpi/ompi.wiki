# Open MPI fall/winter 2018 developer meeting

(yes, the "2018 09" title on this wiki page is a bit of a lie -- cope)

* 9am, Tuesday, Oct 16, 2018 - noonish Thursday, Oct 18, 2018.
* Cisco buildings 2 and 3 (right next to each other), San Jose, CA, USA.
  * Tuesday: [Cisco building 2](https://goo.gl/maps/QrU1PrSaHVp) (Google Maps link)
    * ***NOTE 1:*** The Tuesday meeting is immediately after the weekly Webex.  You're welcome to show up after 7:30am US Pacific to be in the Cisco conference room for the weekly Webex.
    * ***NOTE 2:*** There is no Lobby Ambassador in Cisco building 2.  You need to iMessage or SMS text Jeff Squyres, and I'll come escort you to the meeting room.
  * Wednesday, Thursday: [Cisco building 3](https://goo.gl/maps/A16GYM1K9Ap) (Google Maps link)
    * There is a Lobby Ambassador in Cisco building 3; they will alert me when you arrive (but iMessaging or SMS texting me wouldn't hurt, either).

# Attendees

Please put your name on this list if you plan to attend any/all of the meeting so that Jeff can register you for a Cisco guest badge+wifi.

1. Jeff Squyres, Cisco
1. George Bosilca, UTK
1. Arm Thananon Patinyasakdikul, UTK
1. Andrew Friedley, Intel
1. Geoff Paulsen, IBM
1. Howard Pritchard, LANL
1. Edgar Gabriel, UH
1. Shinji Sumimoto, Fujitsu
1. Thomas Naughton, ORNL
1. Matias Cabral, Intel (16th only)
1. Neil Spruit , Intel (16th only)
1. Brian Barrett, Amazon (16th only)
1. Akshay Venkatesh, NVIDIA
1. Xin Zhao, Mellanox
1. Artem Polyakov, Mellanox

# Agenda items

## Didn't get to

* Nathan/Brian: Vader bug cleanups
  * Want to strengthen the recent vader fixes to be fully bulletproof

## Done

[Meeting minutes](Meeting-Minutes-2018-09)

* OFI (Libfabric):
     * [OFI Presentation](https://github.com/open-mpi/ompi/wiki/Meeting-2018-10-attachments/OMPI_OFI_2018_09.pdf)
     * Scalable endpoints support in MTL and BTL
     * Registering specialized communication functions based on provider capabilities 
         * m4 generated C code to avoid code duplication?
     * Discussion: OFI components to set their priority based on the provider found. 
     * OFI Common module creation. 
* PR 5241: Add MCA param for multithread opal_progress() (George, Arm)
  * https://github.com/open-mpi/ompi/pull/5241
* Multithreading stuff (George, Arm)
* r2 / BTLs are initialized even when they are not used (Jeff)
  * https://github.com/open-mpi/ompi/issues/5599
* [4.0.x status / roadmap](https://github.com/open-mpi/ompi/wiki/4.0.x-FeatureList)
* TCP bric-a-brac:
  * Discuss [TCP multilink support](https://github.com/open-mpi/ompi-www/pull/23). What is possible, what we want to do and how can we do it.
  * Discuss [TCP multiple IP on the same interface](https://github.com/open-mpi/ompi/issues/5815). What we want to do, and how we plan to do it.
  * [TCP BTL progress thread](https://github.com/open-mpi/ompi/issues/5902).  Does 1 IP interface vs. >1 IP interface matter?
* Should we limit the number of C compilers that can be used to compile the OMPI core (e.g., limit the amount of assembly/atomic stuff we need to support).
  * E.g., PGI doesn't give us the guarantees we need
  * Probably need to add some extra wrapper glue: e.g., compile OMPI core with C compiler X and use C compiler Y in `mpicc`.
    * Are there any implications for Fortran?  Probably not, but Jeff worries that there may be some assumption(s) about LDFLAGS/LIBS (and/or other things?) such that: "if it works for the C compiler, it works for the Fortran compiler".
* PMIx as "first class" citizen?
  * Shall we remove the OPAL pmix framework and directly call PMIx functions?
    * Require all with non-PMIx environments to provide a plugin that implements PMIx functions with their non-PMIx library
    * In other words, invert the current approach that abstracted all PMIx-related interfaces
* ORTE support model
  * See https://docs.google.com/document/d/1VwqUVAhkeJt7PmaQCBQpUXBYdy9Elg5m-TBzY-6lLQY/edit
  * Should we remove ORTE from the Open MPI repo and make it a separate project?
  * How do we resolve the "one package" philosophy we have embraced from day one?
* Should we publish Open MPI release tarballs to https://github.com/open-mpi/ompi/releases?
  * Per https://github.com/open-mpi/ompi/issues/5604, I posted a bunch of "Official releases aren't here..." on the github releases page.
* Remove orte-dvm and redirect users to PRRTE? (Ralph)
* public ompi-tests repository for easier sharing of testsuites among collaborators (Edgar)
* Ralph+Jeff: discuss PMIx compatibility issues and how to communicate them
  * https://pmix.org/support/faq/how-does-pmix-work-with-containers/ addresses (some of) PMIx-to-PMIx compatibility issues.
  * But what about OMPI to PMIx compatibility?
  * And what about RM to PMIx compatibility?
  * How do we convey what this multi-dimensional variable space means to users in terms of delivered MPI features?
  * Case in point: https://github.com/open-mpi/ompi/issues/5260#issuecomment-421407400 (OMPI v3.0.x used with external PMIx 1.2.5, which resulted in some OMPI features not working).
* Discuss memory utilization/scalability (ThomasN)
* Mellanox/Xin: Performance optimization on OMPI/OSC/UCX multithreading
  * [Optimizing Multithreading Performance (pptx)](https://raw.githubusercontent.com/wiki/open-mpi/ompi/Meeting-2018-10-attachments/20181017-osc-ucx-mt-perf.pptx)
* Fujitsu's status
  * [Fujitsu MPI](https://github.com/open-mpi/ompi/wiki/Meeting-2018-10-attachments/20181016_Fujitsu-OMPI-Dev-Meeting.pdf) for Post-K Computer
  * Development Status in Fujitsu [Going ARM](https://github.com/open-mpi/ompi/wiki/Meeting-2018-10-attachments/2018-09-Going-ARM-WS-Fujitsu-1.pdf)
  * QA Activity in Fujitsu
* [5.0.x roadmap](https://github.com/open-mpi/ompi/wiki/5.0.x-FeatureList)
* PMIx Roadmap
  * Review of v3 and v4 features
  * Outline changes in OMPI required to support them
  * Outline changes for minimizing footprint (modex pointers instead of copies)
  * Decide which features OMPI wants to use
* Mail service (mailman, etc.) discussion - here are the lists we could consolidate down to:
  * OMPI core
  * OMPI devel/packagers
  * OMPI users/announce
  * OMPI commits
  * HWLOC commits
  * HWLOC devel/users/announce
  * MTT users/devel
  * Do we want to move to a commercial hosting site? Would cost about $21/month, or about $250/year
    * https://www.mailmanhost.com/pricing/
  * Additionally: The Mail Archive is going through some changes.  Unclear yet as to whether this will impact us or not
    * https://www.mail-archive.com/gossip@mail-archive.com/msg01586.html
  * As of 4 Sep 2018, Open MPI has $575 in our account at SPI.
* Debugger transition from MPIR to PMIx
  * How to orchestrate it?
* ABI-changing commit on master (after v4.0.x branch) which will affect future v5.0.x branch: https://github.com/open-mpi/ompi/commit/11ab621555876e3f116d65f954a6fe184ff9d522.
  * Do we want to keep it?  It's a minor update / could easily be deferred.
* Need vendors to reply to their issues on the github issue tracker
* openib: persistent error reported by multiple users
  * https://github.com/open-mpi/ompi/issues/5914
  * Feels like this should be easy to fix...?
