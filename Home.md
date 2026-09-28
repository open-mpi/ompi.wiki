# Open MPI developer wiki

This wiki is intended for the developers working on the internals of Open MPI itself.  If you are a user or developer of MPI applications, this wiki likely doesn't have much information that is relevant for you.

The Open MPI slack workspace is at [open-mpi.slack.com](open-mpi.slack.com).

## Using Git and Github

Extremely common topic:

* [[Github CI testing (e.g., "bot:" and "/azp" commands) | PRJenkins]]

Open MPI Git / Github usage:

* [[Initial Git setup|InitialGitSetup]]
* [[Initial GitHub setup|InitialGitHubSetup]]
* [[Open MPI's Git repositories on Github|GithubRepos]]
* [[Open MPI Git best practices|GitBestPractices]]
* [[Using Git submodules|GitSubmodules]]
* [[How to make Git (Github) commit messages affect Github issues|GithubCommitMessages]]
* [[How to submit a bug or enhancement|SubmittingBugs]]
* [[Pull Request best practices|SubmittingPullRequests]]
* [[How to submit an RFC|SubmittingRFCs]]
* [[How bugs will be managed by the Release Managers|RMManagementOfBugs]]
* [[How pull requests get processed by the Gatekeeper(s)|ProcessingPullRequests]]
* [[Cheat sheet of Github emoji|http://www.emoji-cheat-sheet.com/]] :+1: :bowtie:

Generic Git information:

* [Awesome flow chart on how to get out of Git messes](http://justinhileman.info/article/git-pretty/)
* ["How to undo almost anything in Git"](https://github.com/blog/2019-how-to-undo-almost-anything-with-git)
* [Visual Git cheatsheet](http://www.ndpsoftware.com/git-cheatsheet.html)

## Development Documents
* [[Issues Snapshot 2026-09-28|Issues-Snapshot-2026-09-28]]
* [[Issues Snapshot 2026-09-24|Issues-Snapshot-2026-09-24]]
* [[PRs Snapshot 2026-09-23|PR-Snapshot-2026-09-23]]
* [[Proposed v6.0.x feature list|6.0.x-Feature-List]]
* [[Proposed v5.0.x feature list|5.0.x-FeatureList]]
* [[Proposed v4.1.x feature list|4.1.x-FeatureList]]
* [[Old proposed v4.0.x feature list|4.0.x-FeatureList]]
* [[Are you a new developer to the Open MPI project?|NewDeveloper]]
* [[Open MPI project infrastructure|infrastructure]]
* [[Mailing lists used by the Open MPI development team|MailingLists]]
* [[Development Process|DevProcess]]
* [[Coding Style|CodingStyle]]
* [[Developer Configure Options|developer-ConfigureOptions]]
* [[Using Compiler Attributes|CompilerAttributes]]
* [[Development Docs|DevelDocs]]
* [[Technical Guidelines (draft)|TechnicalGuidelines]]
* [[MPI Conformance|MPIConformance]]
* [[Coverity Prevent web tool guidelines|Coverity]]
* [[Everything you wanted to know about linkers but were too afraid to ask|Linkers]]
* [[How to write / add FAQ entries to the Open MPI web site|OMPIFAQEntries]]
* [[The role of autogen.pl in components and frameworks|devel-Autogen]]
* [[How to add a new component to Open MPI|devel-CreateComponent]]
* [[How to add a new framework to Open MPI|devel-CreateFramework]]
* [[How to add an experimental MPI interface in Open MPI|MPIExtensions]]
* [[Guidelines for MCA / MPI_T parameter levels|MCAParamLevels]]
* [[Owners of each component (i.e., owner.txt file table)|ComponentOwners]]
* [[Command Line and Envar Processing|Command-Line-Envar-Parsing]]
* [[Accessing the HWLOC topology tree from inside the MPI/OPAL layers|Accessing-the-HWLOC-topology-tree]]

## Weekly Telecon Agendas / Meetings
* [[Weekly Telecons - 2026|WeeklyTelcon-2026]]
* [[Weekly Telecons - 2025|WeeklyTelcon-2025]]
* [[Weekly Telecons - 2024|WeeklyTelcon-2024]]
* [[Weekly Telecons - 2023|WeeklyTelcon-2023]]
* [[Weekly Telecons - 2022|WeeklyTelcon-2022]]
* [[Weekly Telecons - 2021|WeeklyTelcon-2021]]
* [[Weekly Telecons - 2020|WeeklyTelcon-2020]]
* [[Weekly Telecons - 2019|WeeklyTelcon-2019]]
* [[Weekly Telecons - 2018|WeeklyTelcon-2018]]
* [[Weekly Telecons - 2017|WeeklyTelcon-2017]]
* [[Weekly Telecons - 2016|WeeklyTelcon-2016]]
* [[Weekly Telecons - 2015|WeeklyTelcon-2015]]

## Engineering / developer meetings
* [[2024 Developer Meeting|https://github.com/open-mpi/ompi/wiki/Meeting-2024]]
* [[2022 Developer Meeting|https://github.com/open-mpi/ompi/wiki/Meeting-2022]] (NEVER HAPPENED)
* [[July 2021 Developer Meeting|https://github.com/open-mpi/ompi/wiki/Meeting-2021-07]]
  * [[Meeting Minutes|Meeting-2021-07_Minutes]]
* [[Week of 10 Aug, 2020, Webex/Virtual|Meeting-2020-08]]
  * [[Meeting Minutes|Meeting-Minutes-2020-08-10]]
* [[Week of 17 Feb, 2020, Portland OR|Meeting-2020-02]]
* [[September 19, 2019: Webex discussion affinity options|Webex-affinity-discussions-2019-09]]
* [[Fall 2019 ORTE/PRRTE discussions|Face-to-face:-ORTE---PRRTE-issues]]
   * Happened in Webex; notes were not taken
* [[Fall 2019 meeting|Meeting-2019-Fall]]
   * Cancelled
* [[Week of Apr 21, 2019, San Jose CA|Meeting-2019-04]]
   * Cancelled
* [[Week of Oct 16, 2018, San Jose CA|Meeting-2018-09]]
   * [[Meeting Minutes - Geoff|Meeting-Minutes-2018-09]]
* [[Week of Mar 21, 2018, Dallas, TX|Meeting-2018-03]]
   * [[Meeting Minutes - Geoff|Meeting-Minutes-2018-03]]
* [[Week of Jul 11, 2017, Chicago, IL USA|Meeting-2017-07]]
   * [[Meeting Minutes - Geoff|Meeting-Minutes-2017-07]]
* [[Week of Jan 23, 2017, San Jose, CA USA|Meeting-2017-01]]
   * [[Meeting Minutes - Geoff|Meeting-Minutes-2017-01]]
* [[Aug 16-18, 2016, Dallas, TX USA|Meeting-2016-08]]
   * [[Meeting Minutes - Geoff|Meeting-Minutes-2016-08]]
* [[Feb 22-25, 2016, Dallas, TX USA|Meeting-2016-02]]
   * [[Meeting Minutes - Geoff|Meeting-2016-02-Minutes]]
* [[June 22-25, 2015, San Jose, CA USA|Meeting-2015-06]]
* [[January 27-29, 2015, Dallas, TX USA|Meeting-2015-01]]
* [[June 24-26, 2014, Chicago, IL USA|Meeting-2014-06]]
* [[December 12-13, 2013, Chicago, IL USA|Meeting-2013-12]]
* [[June 3-4, 2013, San Jose CA USA|Meeting-2014-06]]
* [[December 2012, San Jose CA USA|Meeting-2012-12]]
* [[June 6-8 2012, San Jose, CA USA|Meeting-2012-06]]
* [[May 3-5 2011, Oak Ridge, TN, USA|Meeting-2011-05]]
* [[Sep 8-10 2010, Stuttgart, Germany|Meeting-2010-09]]
* [[Feb 25-27 2009, Louisville, KY, USA|Meeting-2009-02]]
* [[Feb 11, 2009, San Jose, CA USA|Meeting-2009-02-sjc]]
* [[Dec 2008, Menlo Park, CA, USA|Meeting-2008-12]]
  * [[Meeting notes|Meeting-2008-12-notes]]
* [[September 1-2 2008, Dublin, Ireland|Meeting-2008-09]]
* [[mid-July 2008, Louisville, KY, USA|Meeting-2008-07]]
* [[June-July 2008, Menlo Park, CA, USA|Meeting-2008-06]]

## Open MPI Portability

* [[Third Party Packages in Open MPI|OMPI-Third-Party-Packages]]
* [[General notes on writing portable code|GeneralPortability]]
* [[Escape sequences for printf()-like functions|PrintfCodes]]

## Administrative documents

* [[Administrative rules|Administrative-rules]]

## Archived wiki pages 

These wiki pages are probably very out of date, but kept for posterity.

* [[Archived wiki pages|Archived Wiki pages]]

## Archived Pull Requests 

These Pull Requests did not find their way into Open MPI, and might never will, but they are kept for posterity.

* [[Archived PR|Archived PR]]
