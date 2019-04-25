# Season of Docs 2019 - Projects for Open MPI Documentation

This wiki page describes project ideas for [Open MPI](https://www.open-mpi.org/) for Google's Season of Docs 2019.

The Open MPI Project is an open source implementation of the [Message Passing Interface](http://www.mpi-forum.org) (MPI)
that is developed and maintained by a consortium of
academic, research, and industry partners.  Open MPI is therefore able
to combine the expertise, technologies, and resources from all across
the High Performance Computing (HPC) community in order to build the best
MPI library available.  Open MPI offers advantages for system and
software vendors, application developers and computer science
researchers.

MPI is used primarily, but not exclusively, in the area of High Performance Computing.  Typically, HPC
applications are compute-intensive, and often work with data sets and computer simulation sizes that require 
many computers to complete calculations in a practical amount of time.  Often, the calculations being carried out on the individual computers are tightly coupled with the calculations being carried out on the other computers working on the same simulation, meaning that they need to be able to exchange data between the individual processes frequently during the course of a calculation.  It is not atypical for such calculations to require millions of data exchanges per second.  This puts a special burden on the software are responsible for managing these data exchanges.  MPI implementations such as Open MPI are designed to fill that role.

Although we have many active developers working on the Open MPI source code and build infrastructure, documentation
development and maintenance both for end users as well as new developers has lagged behind work on the implementation
itself.  We have a number of documentation project ideas that may be of interest to participants in Google's Season of Docs.

## Modernize the [Open MPI FAQ](https://www.open-mpi.org/faq/) pages

(medium complexity)

The project's FAQ pages are in need of significant modernization.  Among the issues with the FAQ pages currently are:

* quite a lot of outdated content that either needs to be removed or updated.  We realize a lot of the content is pretty technical and would require a good deal of mentoring to get started.
* not easy to search.  It would be great if we could have the FAQ reorganized to be context based and have a query facility for faster lookup. 
* FAQ like data has ended up on the project's GitHub [wiki pages](https://github.com/open-mpi/ompi/wiki).  This data should ideally be incorporated in a refactored FAQ.
* FAQ and documentation should be tagged with the releases of Open MPI they apply to. MCA parameters should be listed accordingly, and the stable versions they apply to (including their synonyms) should be clearly indicated.

Ideally a refactored FAQ webpage framework would be portable to other webpage frameworks and publishing schemes.

This project should be doable within the timeframe of **Season of Docs**.

## Refactor the Open MPI [Contributing to Open MPI](https://www.open-mpi.org/community/contribute/) web pages

The contributing to the Open MPI web pages on the project's main website has also gotten dated.  A lot of content of interest to developers is now incorporated in a set of some loosely coupled [wiki pages](https://github.com/open-mpi/ompi/wiki) which are not that easy to navigate.  These deficiencies have contributed to the difficulty developers new to the Open MPI project have encountered trying to get up to speed on the code base and procedures for getting bug fixes and enhancements into the code base.

This proposed project would focus on reworking the contributor section within the current Open MPI webpage framework to be more helpful to newbie Open MPI developers.  It should be doable within the timeframe of **Season of Docs**.


## Modernize the Open MPI web site

The Open MPI web site is somewhat dated in appearance and organization (it is hand-written PHP).  It would be great if the project could have a more modern appearance.  For example, sister projects to Open MPI including [PMIx](https://pmix.org/) and  the middleware testing tool [MTT](https://open-mpi.github.io/mtt/) the Open MPI project uses have much more modern appearances (mainly by using WordPress).

This project would be too large to complete in the **Season of Docs** timeframe.  Rather than a completed website, the goal of this project would be to setup one or two prototypes of a modernized web-site that members of the Open MPI project could evaluate.  The existing website has some significant functionality that would be need to be supportable by a proposed website framework.


## Augment the [MPI API documentation webpages](https://www.open-mpi.org/doc/v4.0/) with examples.

Most of the text available on these webpages are copied verbatim from the [MPI standard](https://www.mpi-forum.org/docs/mpi-3.1/mpi31-report.pdf) document, and should remain in sycn with the standardization efforts. However, many of the concepts could be better explained with small examples so that potential users can use the documentation as a learning tool.

This project would be too large and complex to complete in the **Season of Docs** timeframe. However, any infrastructure built to facilitate the integration (and certainly the validation) of these examples, could provide significant boost to our user-friendliness of the website, and maintenance and continued support could be transferred to our user and developers communities.