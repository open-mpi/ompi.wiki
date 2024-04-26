# Open MPI Developer's 2024 Meeting

Meeting logistics:
* Date: April 24 - 26
* Location: \
   [AMD Austin](https://www.google.com/maps/place/AMD/@30.2506667,-97.8635992,17z/data=!3m1!4b1!4m6!3m5!1s0x8644b40b9d65b055:0x3d461a296ac71c48!8m2!3d30.2506667!4d-97.8610243!16s%2Fg%2F1tj73_64?entry=ttu) \
   7171 Southwest Pkwy, Austin, TX 78735 \
   Meeting Room B500 1A.340.Peony
* Some nearby hotels:
  * [AC Hotel by Marriott Austin Hill](
    https://www.marriott.com/en-us/hotels/ausat-ac-hotel-austin-hill-country/overview/?scid=f2ae0541-1279-4f24-b197-a979c79310b0)
  * [Hampton Inn Austin/Oak Hill](
    https://www.hilton.com/en/hotels/ausohhx-hampton-austin-oak-hill/?SEO_id=GMB-AMER-HX-AUSOHHX&y_source=1_MjA4NDc0MC03MTUtbG9jYXRpb24ud2Vic2l0ZQ%3D%3D)

# Remote attendance information

The meeting rooms are integrated with MSTeams, there will be separate link for every day to attend the meeting for remote participants. 
[This is a link to a non-public repo for the info](https://github.com/open-mpi/ompi-tests/wiki/Webex-info) (posting links publicly just invites spam; sorry folks).

If you do not have access to the non-public repo, please email Jeff Squyres.

# Attendance

Please put your name down here if you plan to attend.
1. Edgar Gabriel (AMD)
1. Howard Pritchard (LANL)
1. Thomas Naughton (ORNL)
1. George Bosilca (NVidia)
1. Joseph Schuchart (UTK)
1. Kawthar Shafie Khorassani (AMD)
1. Manu Shantharam (AMD)
1. Luke Robison (AWS)
1. Jun Tang (AWS)
1. Wenduo Wang (AWS)
1. Tommy Janjusic (Nvidia)

# Agenda items

The meeting is tentatively scheduled to start on April 24 around 1pm, and is expected to finish on April 26 around lunch time.

Please add Agenda items we need to discuss here.

* Support for MPI 4.0 compliance (https://github.com/open-mpi/ompi/projects/2)
  * Big count 
    - Generate bigcount interfaces for Fortran and C - (https://github.com/open-mpi/ompi/pull/12226)

      _Jake reviewed this PR_
    - Standard ABI generation code and library refactor - (https://github.com/open-mpi/ompi/pull/12003)

      _Jake reviewed this PR.  George pointed out that the 'c' code now looks very similar to the 'c' code for f77 entry points._
      
    - COLL framework needs work to support MPI Bigcount - (https://github.com/open-mpi/ompi/pull/12478)

      _Group consensus was to go with extending mca_coll_base_comm_coll_t to add '\_c' entry points for functions that involve vector arguments of count/displacements.  There are some issues with datatype convertor functions for big count.  Discussed having a partial PR which only changes signatures of non v/w collectives._

      _Would like to get big count feature into the major release.  Discussed possible ABI break concerns.  Consensus is that it should not break ABI backward compatibility._

    - Big Count Collective Test Suite: (https://github.com/open-mpi/ompi-tests-public/pull/15)

     _these tests were merged into the public tests repo quite a while ago_

    - Related datatype PR - (https://github.com/open-mpi/ompi/pull/12351)
    - ROMIO refresh
  * MPI_T events 
    -  (https://github.com/open-mpi/ompi/pull/8057)
    _How important is this feature?  Joseph will ping ScoreP folks to see if they are planning MPI_T events._

* Support for MPI 4.1 compliance (https://github.com/open-mpi/ompi/projects/4)
  * Memory kind info objects

  _Edgar presents some slides summarizing this MPI 4.1 feature.  Discussion of mpi\_assert\_memory\_alloc\_kinds.  How would we actually use this with Open MPI?  Slides also show work items.  Some work required in prrte.  Discuss lazy init of cuda, etc.  We may not be able to do that much optimization based on memory kinds anyway out side of ptr check.  Some discussion of the complications of restrictors and how that may complicate actually using this kind info for Open MPI internally.  Also Open MPI can be configured with multiple device type support.  Do we need to support different device types concurrently?  Accelerator framework currently not set up to deal with this, it allows only one component to be active.  Discuss multiple devices of a single type.   Right now cuda and rocm not making use of APIs that use device IDs, but could, at least for cuda.  Maybe items for a 6.0 release?_

* Support for MPI 4.2(?) ABI (https://github.com/mpi-forum/mpi-issues/issues/751)
  * Operative question: when is MPI v4.2 expected to be ratified?

  _Consensus was that Forum was probably being optimistic to think v4.2 could be turned around in a year.  Don't think a release by SC24 is realistic._

  * related PR (https://github.com/open-mpi/ompi/pull/12033)

      _Jake reviewed this PR.  George pointed out that the 'c' code now looks very similar to the 'c' code for f77 entry points.  Howard explained current way we would support ABI version and 'native' Open MPI version.  Should we just switch to ABI - only George suggested?
Maybe a native version is more important to MPICH community?  Or maybe we have the same ISV support issues too?_

* Collective Operations
  * xhc/shared memory collectives
  * GPU collectives
  * Collective configuration file
  * Memory allocation caching

  _Possibly drop HCOLL in 6.0.  Could we combine/migrate some of adapt algorithms to libnbc?  No not really, they use different approaches to non-blocking collectives.  Coll framework has many components - can we possibly remove some of them?  sm?_

   _AWS focusing on optimizing collectives for EFA libfabric provider.  Using MTL.  Focus on HAN optimization - alltoall/alltoallv.  Focus on Tuned/base - allreduce, allgather, reduce. Also working on a selection algorithm.  Also considering a decision file based approach.  PRs open for many of these._

   _Quite a few PRs open right now for various collective algorithms: XHC, smdirect, acoll, coll/am.  Should we start merging some of these in? Do we need all of these?  For example, smdirect and acoll seem very similar in terms of functionality._

  _Lots of discussion about selection and priority of components._ 

  _Discuss whether to merge in https://github.com/open-mpi/ompi/pull/11418.  George will ping PR author to see about level of commitment and if author or his org will support, go ahead with merge._

  _Agree to merge in the acoll PR https://github.com/open-mpi/ompi/pull/12484 once it passes CI._

  _Could use an easy to report way to determine what component/algorithm is being used for a collective op - maybe targeted for debugging case._

  _Do we still need smdirect PR - https://github.com/open-mpi/ompi/pull/10470? (decided to leave open for now so it can be salvaged)._

  _Agree to remove coll/sm component._

* Accelerator support
  * shared memory plans for 5.1 and beyond
  * one-sided operations

  _IPC support in accelerators for 5.1.  In main no components outside of accelerator framework make cuda calls.  We do need IPC support in accelerator/cuda component._

  _GMCA parameter support?  PMIx may have something similar.  Idea would be to change priorities for accelerator related components without having to set multiple MCA parameters._

  _Joseph working on PR 12356 - https://github.com/open-mpi/ompi/pull/12356 and 12318 - https://github.com/open-mpi/ompi/pull/12318 related to accelerator support._

  _Discuss implications of RDMABUF method of memory registration.  Currently this is being used within some Libfabric providers and UCX.  At this point it does not appear that we need to handle dmabuf registration within Open MPI itself.  This might change if network providers require using dmabuf methods for memory registration._

  _Did not discuss one-sided operations._

* PRRTe future topic
  * [[Notes from PRRTE logistics discussion|Future-of-prrte-and-openpmix-at-and-beyond-Open-MPI-5.0.x]]

  _Jeff reviews where we are at with this.  Idea is to switch over to a forked/modified slightly PRRTE for a 6.0.x branch/release.  Ralph points out changing launcher (even if just switch to using a PRRTE fork) would be ill advised for the 5.0.x or even 5.1.x branch as packagers will be very unhappy.  They only want to do packaging changes at major version number changes.   So we would only do this if absolutely necessary. Discussion of debugger support.  Ralph thinks this should be okay as these tools use(or should be using) the PMIx tools interface._

* Review previously-created wiki pages for 5.1.x and 6.0.x in the context of planning for Open MPI vNEXT
  * These were made a long time ago; it would probably be good to re-evaluate, see which items are realistic, which will actually happen, etc.  Timing / version numbers may change / consolidate, too, if we re-integrate PRRTE for v6.0.x (e.g., is doing a v5.1.x worth it at all?).
  * [[Proposed v6.0.x feature list|6.0.x-Feature-List]]
  
  _Following PRRTE discussion it was decided that releasing a 5.1.x is unlikely and so discussed features targeting a 6.0.x release._

* What to do about SLURM?
  * See https://github.com/open-mpi/ompi/issues/12471
  * Ralph can attend via dialup to help with this discussion

  _The problem starts with SLURM release 23.11.  SchedMD made changes both to the environment variables describing job id, etc.  that impact the PRRTE RAS system's discovery mechanism.  Ralph has been engaging SchedMD about ways to fix this recurring problem.  Current plan is SchedMD is going to supply a supplementary library that PRRTE ras and plm components can use for allocation discovery and daemon launch._

* For OFI group
  * Adopt libfabric 2.0 API?

  _way too soon to worry about this._

  * Adopt [dma-buf API](https://github.com/ofiwg/libfabric/blob/main/man/fi_mr.3.md#dmabuf) 

   _Discussed.  At this point this is being handled internally in UCX and OFI providers of interest - certainly for CUDA, ROCM, and ZE devices now.  May need to reconsider if long term path is to require OFI?/UCX consumers to manage rdmabuf registrations._

  * mtl/ofi vs. btl/ofi performance differences

  _Edgar looking at the CXI provider and noticing the BTL/OFI pt2pt inter-node performance._

* Misc
  * MPI_Info_set handling https://github.com/open-mpi/ompi/pull/11823
  * What is the bar for merging something into main ? Just a successful CI pass ? What if there are complains from the rest of the community ? What is the solution is known to be partial and incomplete ?
  * Should we enable better downstream build pipeline security for those downloading from open-mpi.org?
     * For v5.0.x, we have md5, sha1, and sha256 checksums in the HTML on the download page.
     * Should we have these values in (more easily) machine-readable formats somewhere?
     * Should we be to cryptographically signing releases somehow?  (tarballs do not support signatures)
     * What do others do (e.g., GNU projects)?

* Action items
  * Joseph will ping ScoreP folks about interest in MPI_T events. (**DONE**).  Marc Andre says on the list for ScoreP.  Tau using it and some unreleased version of MPI Advisor.  
  * George will ping author of PR 11418 about level of commitment to determine whether to merge this PR into main.
  * Howard will work with Edgar on OFI BTL performance issues.  