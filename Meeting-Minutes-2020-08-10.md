# 2020-08-10 Open MPI virtual face-to-face meeting

Attendees:

* Jeff Squyres
* Austen Lauria
* Brian Barrett
* Brice Goglin
* Christoph Niethammer
* Howard Pritchard
* Joseph Schuchart
* Josh Hursey
* Matthew Dosanjh
* Nysal Jan
* Raghu Raja
* Tom Naughton
* Ralph Castain
* Shinji Sumimoto
* Todd Kordenbrock
* Nathan Hjelm

# Notes

## Make a list of v5.0.0 user-noticeable changes

* 5.0 Breaks BW compat
    * ABI / SO version change
    * mpirun command line arguments change
    * MPIR is gone from v5.0, there is a shim library that users can use.
        * If you need the shim, go get it yourself
    * Totalview and DDT are both working on releasing -- they're waiting for Open MPI v5.0, so we don't have TV/DDT version numbers that support this yet.
    * PMI1/PMI2 from Slurm and cray: gone
    * ORTE is gone
        * Most noticeable via MCA params that are gone and/or other mpirun CLI args
    * mpirun: most args are double-dash now (single-dash is largely gone)
        * Would be good to make a list of the params that are gone
    * PMIx symbols are now visible to user applications
        * Be careful to not link in another PMIx!
    * Multiple different MCA layers -- three different namespaces of MCA params
        * PMIx
        * PRRTE
        * OMPI
        --> Need to document these somehow
    * Similar issue for the MCA config files
    * Similar issue for configure params
        * E.g., how to get to configure CLI options for underlying packages (e.g., expose PRRTE / PMIx configure CLI options through Open MPI's configure)

    * Cross reference to https://github.com/open-mpi/ompi/wiki/Webex-affinity-discussions-2019-09 wiki page for many CLI options that now exist in v5.0 (including listing deprecated options)
    * Josh is working on prte.1.md man page.

* Qthreads / Argobots
    * This is a compile-time only decision
    * We should describe this specifically somewhere (README?)
    * There is only a very small subset of people who can/should use these options.
    * ...need some docs from Qthreads/Argobots people here.
    * NOTE: UCX PML does not use the synchronization object, so Argobots/Qthreads will effectively be stuck.
        * Joseph cites #7702 (issue)

* ULFM:
    * Point off to their documentation

* openib:
    * Use UCX

* Vader:
    * Use sm. vader name going away eventually (6.0?)

* ADAPT and HAN
    * More details on how to configure these yourselves if you want to.  Advanced users only.

* Connectivity map
    * ob1: will show the BTLs
    * cm: *might* show the MTLs...?  Need to check
        * Assuming it does not go into Libfabric, etc.
    * UCX: shows ucx
    * Talk to Josh with suggestions for mpirun CLI options
        * Spectrum is "--prot" (and "--prot-lazy")

* Tell people that they need to update their auto-completion stuff (bash, etc.) because the format of stuff [may have] changed in 5.0 ompi_info output

* 5.0 general messaging
    * We really recommend you use external:
        * hwloc
        * libevent
        * pmix
        * prrte (see note below)
    * If you use the internal ones, you won't get the headers
    * sidenote: we do not (yet?) recommend using external PRRTE (because you won't get the trivial mpirun wrapper for PRRTE; you can "prun ..." yourself, of course)

* How do we communicate this to users?
    * v5.0 release guide
        * Analogous to: https://www.open-mpi.org/software/ompi/major-changes.php
            * ...but perhaps we can make this a little easier to find!
            * Maybe make it "before" vs "after"?
        * "Nice to have", but will we actually have time to do this?
        * Needs to be google-able
    * Point to the EasyBuild videos / slides
    * Make error messages "google-able"
        * ...maybe FAQ style?
        * Maybe something better...?
        --> Brian points out that making something google-able is pretty darn easy.  We just need the content that is linked to from somewhere.

# To-dos

* Sidenotes:
    * Still need ompi_info work to see PMIx/PRRTE/etc. (???)
    * Still need PRRTE pass-thru of configure params from OMPI configure (Josh)

* Raghu: pointed out that only recent versions of HDF5 (as of Aug 2020) deleted their MPI-1 functionality
    * What are distro/packagers doing?
    * Did they silently enable --enable-mpi-compatibility so that packages didn't notice?
    * Might be worth checking the community on this -- last time we talked/checked this was Oct 2018 -- see https://github.com/open-mpi/ompi/wiki/5.0.x-FeatureList

* 
