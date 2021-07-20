# Open MPI Developer's July 2021 Virtual Meeting

(due to COVID-19, this will be virtual instead of a face-to-face meeting)

The meeting will be determined by most availability.  See https://doodle.com/poll/rd7szze3agmyq4m5?utm_source=poll&utm_medium=link

Meeting dates:

* Thursday, July 22, 2021
  * 12-2pm US Pacific time.
  * 3-5pm US Eastern time.
  * 8-10pm GMT
* Thursday, July 29, 2021
  * 8-10am US Pacific
  * 11am-1pm US Eastern
  * 4-6pm GMT

# Webex information

[This is a link to a non-public repo for the Webex info](https://github.com/open-mpi/ompi-tests/wiki/Webex-info) (posting Webex links publicly just invites spam; sorry folks).

If you do not have access to the non-public repo, please email Jeff Squyres to get the Webex info.

# Attendance

Please put your name down here if you plan to attend.  All rumors of snacks were greatly exaggerated.
1. Geoff Paulsen (IBM)
2. Josh Hursey (IBM)
3. Jeff Squyres (Cisco)
4. Michael Heinz, Brendan Cunningham (Cornelis)
5. Raghu Raja (Enfabrica)
6. Howard Pritchard (LANL)
7. Ralph Castain (Nanook) (partial attendance)
8. Austen Lauria (IBM)
9. William Zhang (AWS)
10. Brian Barrett (AWS, July 22 only)

# Agenda items
Please add Agenda items we need to discuss here.

* [Owner?] MPI 4.0 Compliance
* [Howard] PMIx Event handling - which events do we want to handle?
  * Don't have a default error handler (blocker) - Could have hung procs.  Actually in the Sessions PR https://github.com/open-mpi/ompi/pull/9097 we do have a default error handler.
  * Places we could do better (instead of tearing down the job) - ASPIRE
* [Owner?] Uniform application of OFI and UCX component selection mechanisms
    * What is the strategy that should be used for OFI and UCX components?
    * E.g., https://github.com/open-mpi/ompi/issues/9123
* [Jeff] Per discussion on https://github.com/open-mpi/ompi/issues/9123, we should resurrect the topic of simplifying network selection for users.
    * @jsquyres + @jjhursey should resurrect their proposal from 1.5 years ago and see if there's any useful ideas in there that can be combined with the current discussion.
* [no particular owner] Plans for better support for GPU offload - do we have any?  How important is this to our users?
* [Ralph] Disable Intel GPU support in PMIx and PRRTE by default - see https://github.com/oneapi-src/level-zero/issues/36 for details