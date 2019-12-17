# Open MPI Developer's Face-to-Face Meeting

Piggybacking on an MPI Forum meeting in order to reduce travel for people.

Location: Portland, Oregon (US Pacific time zone)<br />
Overall dates: Feb 17-18, 2020

* Open MPI
    * Mon, Feb 17: 2pm-6pm
    * Tue, Feb 18: 9am-2pm (or up to 6pm, if we need it)
* MPI Forum
    * [Starting Tue Feb 18, 2pm](https://www.mpi-forum.org/meetings/)

# Specific location

[Cisco Portland office](https://goo.gl/maps/pALACdJo2TYm5uKV9)

# Attendance

Please put your name and affiliation down so that Cisco can register you as a guest.

1. Jeff Squyres, Cisco
1. Brian Barrett, AWS
1. William Zhang, AWS
1. Ralph Castain, Intel
1. Thomas Naughton, ORNL
1. Geoff Paulsen, IBM (budget not yet approved)
1. Austen Lauria, IBM (budget not yet approved)
1. Brice Goglin, INRIA

# Agenda

* It is assumed that v5.0 will be a major discussion point of this meeting
    * [See the wiki page for v5.0](https://github.com/open-mpi/ompi/wiki/5.0.x-FeatureList)
    * [Also keep v6.0 plans in min](https://github.com/open-mpi/ompi/wiki/6.0.x-FeatureList) (because some things are planned to sunset in v6.0, ...etc.)
* Also need to discuss PRTE vs. ORTE (e.g., proposal to effectively re-create PRRTE in ORTE ourselves)
* MTT Database cleanup:
    * How much history do we need to keep?
    * Archive the tables or just drop them?
* Ralph has some PRRTE questions.
    * Here's a question about: what should the default of `mpirun` (i.e., `prun`) be w.r.t. the DVM?  Here's an image to help understand the question.
    * ![](prun-and-mpirun-question.png)
* Shall we set a minimum supported version for PMIx, as we do for hwloc, libevent, and autotools?