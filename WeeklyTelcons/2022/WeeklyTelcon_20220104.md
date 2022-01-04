# Open MPI Weekly Telecon ---
* Dialup Info: (Do not post to public mailing list or public wiki)

## Attendees (on Web-ex)
* Austen Lauria (IBM)
* Brendan Cunningham (Cornelis Networks)
* Brian Barrett (AWS)
* Edgar Gabriel
* Harumi Kuno (HPE)
* Howard Pritchard (LANL)
* Joseph Schuchart
* Josh Hursey (IBM)
* Todd Kordenbrock (Sandia)
* William Zhang (AWS)

### not there today (I keep this for easy cut-n-paste for future notes)
* Akshay Venkatesh (NVIDIA)
* Artem Polyakov (nVidia)
* Aurelien Bouteiller (UTK)
* Brandon Yates (Intel)
* Charles Shereda (LLNL)
* Christoph Niethammer (HLRS)
* David Bernhold (ORNL)
* Erik Zeiske
* Geoffrey Paulsen (IBM)
* Geoffroy Vallee (ARM)
* George Bosilca (UTK)
* Hessam Mirsadeghi (UCX/nVidia)
* Jeff Squyres (Cisco)
* Joshua Ladd (nVidia)
* Marisa Roman (Cornelius)
* Mark Allen (IBM)
* Matias Cabral (Intel)
* Matthew Dosanjh (Sandia)
* Michael Heinz (Cornelis Networks)
* Nathan Hjelm (Google)
* Naughton III, Thomas (ORNL)
* Noah Evans (Sandia)
* Raghu Raja (AWS)
* Ralph Castain (Intel)
* Sam Gutierrez (LLNL)
* Scott Breyer (Sandia?)
* Shintaro iwasaki
* Tomislav Janjusic (nVidia)
* Xin Zhao (nVidia)

---
## 4.0.x
* Schedule: No schedule for v4.0.8 yet
  * bugfixes case-by-case basis
* sharedfp fixes. Some minor bug fixes incoming.


## v4.1.x
* Schedule: Shooting for v4.1.3 end of March/Q1.
* No other update.


## v5.0.x
* Slowly making progress on one-sided issues.
  Probably going to take another week or two,
  but making progress.

  Some PR's open that need reviewing from RM's, should
  get those in this week. Should consider rolling out an rc
  in the next week or two to capture all of these fixes to
  configure/pmix + prte branches and various other changes.


### Master
* Community Warm/Open to bringing in Sessions, but want to see Howard's PR later this week


## MTT
* Cisco test build failures still pending fixes.
* IBM has an OMPI build failure with XL compiler on ppc64le.
  * IBM's looking to workaround with Open MPI code change.

