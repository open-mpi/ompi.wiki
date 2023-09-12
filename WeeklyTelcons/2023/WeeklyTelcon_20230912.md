## Attendees (on Web-ex)
* Tommy Janjusic [NVIDIA]
* Jeff Squyres [Cisco]
* Luke Robison [AWS]
* Quincey Koziol [AWS]
* Edgar Gabriel [AMD]
* Wenduo Wang [AWS]
* Thomas Huber [Cornelis]
* David Bernholdt [ORNL]
* Todd Kordenbkrock
* Arun Chandran
* Ralph (Call-In)

## v4.1
* Not released yet, there was a last PR, need to cut another RC
    * Lack of BW to finish steps

## v5.0
* mpirun manpage - 99% done
	* Couple of other issues, fixed
    * Got the PRRTE PR merged after a discussion with Ralph
    * Still needs some content fix in PRRTE but not a blocker
    * Should be good after Ralph reviews Jeffs' PR, content fixup not a blocker for v5.0

* Issue 7668: ORTE -> PRRTE users educated on changes [DONE]

* Regression #11928 Regression in MPI_Comm_create_from_group
    *  Howard self-assigned

* MPI IO regression, Edgar looking into it. Probably not a blocker for v5.0.0, but to be addressed in v5.0.1
