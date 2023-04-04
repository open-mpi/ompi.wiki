# Open MPI Weekly Telecon ---
* Dialup Info: (Do not post to public mailing list or public wiki)

## Attendees (on Web-ex)
* Brendan Cunningham (Cornelis Networks)
* Christoph Nietham
* David Bernholdt
* Edgar Gabriel (AMD)
* Geoffrey Paulsen (IBM)
* Jeff Squyres (Cisco)
* Josh Fisher (Cornelis Networks)
* Luke Robison (Amazon)
* Matthew Dosanjh (Sandia)
* Quincey Koziol
* Thomas Huber
* Todd Kordenbrock (Sandia)
* Tomislav Janjusic (nVidia)


---
#### Not here today, but keep here for easy cut-n-paste for future.
* Austen Lauria (IBM)
* Brian Barrett (Amazon)
* Howard Pritchard (LANL)
* Joseph Schuchart (UTK)
* Josh Hursey (IBM)
* Thomas Naughton (ORNL)
* William Zhang (AWS)

# New Items 
* Issue 11532 somehow related to Issue 11459
  * Summary: Something that was in v4.x (CLI and MCA params) is now broken.
  * We probably either need a code fix or a doc fix.
  * We need an answer by v5.0.0 as this is a break in ShellScripts compatibility.

* OAC submodule needs update by rc11

* FAQ changes - Anything else that needs progress.
  * Not a blocker for v5.0.0

* MPIR Shim (https://github.com/openpmix/mpir-to-pmix-guide) went away.
  * Howard pushed repo to somewhere.
  * Howard will hook it up to CI for some testing.
  * MPIR shim has some docs 12.7, it just need some new URL and info.

# v5.0.x
* DONE - 11510 - New Blocker because of Wrong answers - Will investigate soon.
  * Merged to Master and v5.0.x
* Hoping for RC11 this week using PMIx and PRRTE they're currently pointing to.
  * Looks good no hangs yet.
* Issue 11542 - Cuda BTL?
  * What's the status of cudasm - Issue 11542
  * There's a main PR 11549 that will addresses this when merged to v5.0.x

* We'd talked about supplying some docs about how HAN is great, and why we're enabling it for v5.0.0 by default.
  * Like to include instructions on how to reproduce as well for users.
  * Section 5 Open MPI specific Features - good to highlight
    * Geoff emailed George, asking if they can.
    * George just linked in #general slack channel.  6x increase in speed.

* CI topic
  * Testing a new way (not ancient Github Builder Plugin for Jenkins) using a Jenkins file Pipelines
  * Want to switch over ASAPly  been more or less ready for the last month, but now we need to change.
  * A little different of how to get the details.
  * Infrastructure for driving the tests are now in the ompi repo.

# Main branch
* Quincey presented MPI Slides for MPI ABI across implementations.


# Administration Topics
* No travel planned.


