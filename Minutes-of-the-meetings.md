
## Meeting held on April 28, 2026

The meeting focused on discussing the future direction of the DAISY Online Protocol (DODP) and possibility of integration with OPDS. Participants debated whether to pursue a minor update (DODP 2.1) to address specific issues like authentication problems or develop a completely new protocol (DODP 3.0) using more modern technology. 

Dominic emphasized the need to ensure sufficient library adoption before proceeding with any changes, noting the high costs and potential device replacement requirements. 

Michi from SPS shared that their current DODP implementation is working well and doesn't require immediate changes. Addition of handful of important features should be enough for making the current system work for next 4 or 5 years.

Dominic expressed concerns about the implementation of DODPV3, fearing that without sufficient library adoption, the effort would be wasted. He emphasized the need to ensure a critical mass of interested libraries before proceeding with the new protocol. 

Avneesh suggested three potential paths forward: addressing missing critical features with a minor revision, pursuing a major revision, or evaluating feasibility of merger with OPDS, but OPDS is not under governance of DAISY. 

The discussion included a reference to past standards DAISY 2.02, users and libraries did not feel the need to move to DAISY 3 standards, in spite of many benefits.

The group explored the feasibility of incorporating AI image description capabilities into the protocol, with Dominic and Avneesh agreeing that this functionality would likely be handled by reading systems integrating with external AI APIs rather than being built into the protocol itself.

The team agreed that the next important step is to gather feedback from the libraries that have implemented DODP to determine the best path forward.

The team discussed the schedule of these meetings and decided that since the technical analysis is done, we do not need regular meetings now, instead a small group consisting of Avneesh, Dominic, George and Michi should gather information from DAISY members.

Next steps
* Avneesh, Dominic, George, Michi: Form a small team to contact libraries and gather feedback on their preferences for incremental version of DODP, or a new protocol which addresses wide spectrum of use cases.
* Dominic: Compile and share a list of libraries (with contacts) that have implemented DODP, to help the team identify who to reach out to for feedback.
* Avneesh: Inform the main group that we are pausing the main groups meetings for now.


## Meeting held on April 14, 2026


The meeting focused on comparing the DAISY Online Delivery Protocol (DODP both V1 and V2) and OPDS (Open Packaging Format for Digital Libraries) protocols, with Dominic presenting a detailed analysis of their differences and capabilities. The discussion covered various technical features including notification systems, accessibility metadata, multiple authorization schemes, and support for different technologies like SOAP vs REST. Participants reviewed both protocols' strengths and limitations. The group concluded that neither protocol has significant blockers preventing upgradation, though both would require investment from libraries, particularly for older hardware devices that might need upgrades. The conversation highlighted the need to gather feedback from libraries about the practical implications and costs of migrating to either protocol, while noting that people who are on old devices and cannot come along  is a vulnerable population to consider.

The comparison table is at: https://github.com/daisy/technical-strategies/wiki/Solutions-evaluation-table

Next steps
* Dominic: Update the solution table to correct the typo (TDB/TBD) and ensure accuracy of assessments, especially for DODP.
* All/Committee: Develop high-level scenarios outlining the steps, impacts, and requirements for libraries if moving to either an updated DODP or OPDS, including considerations for device upgrades and implementation steps.
* All/Committee: Frame specific questions for libraries (and possibly CLD) regarding the cost, investment, and practicality of migrating to either protocol, to gather feedback on real-world implications.
* All/Committee: Schedule and prepare for the next meeting on the 28th, noting absences (Hadrien, Mathieu).


## Meeting held on March 31, 2026

Topic: Candidate Ranking for existing protocols:

The team discussed ranking candidates for the identified requirements, focusing on DODP, OPDS and potentially private APIs like Bookshare. 

Hadrien raised concerns about comparing private APIs to public ones, as they serve different purposes and have different architectures. 

Dominic clarified that existing APIs like Bookshare would not be candidates but could be used to highlight potential improvements in a future phase. 

The group agreed to focus on DODP V1, DODP V2, and OPDS for now, leaving the inclusion of other potential solutions for later consideration.

Topic: Online Delivery Solutions Comparison 

Hadrien and Dominic discussed comparing different solutions, including DODP V1, V2, and OPDS. They agreed to create a three-column comparison table to rank these solutions based on their current state and support for various features. The discussion touched on the importance of interoperability and the different reasons libraries might want to update from their current solutions. They also considered how to assess support for specific features, distinguishing between protocols that are missing building blocks and those that need combinations of existing elements. 
Dominic proposed starting with a factual assessment of current support and potentially adding a second round to evaluate the ease of improving any solution to address gaps.

Topic: Missing Functionality Review Planning:

The team agreed on a plan for reviewing missing functionality, with Dominic taking responsibility for DODP and Hadrien for OPDS. They decided to work offline initially, using Google Docs for collaboration before transferring results to GitHub. The team scheduled a review meeting for April 14th to discuss preliminary findings, with an emphasis on maintaining a factual approach throughout the assessment process.

Topic: Bookshare API and Accessibility Planning

The team discussed engagement with Bookshare after the 14th to explore their API capabilities, with Dominic noting that while Bookshare isn't a primary solution, they could be interested in the technology. 

Action items:
* Dominic: Re-sort the requirements table by priority (Must, Should, etc.) and update columns to DODP V1, DODP V2, and OPDS.
* Dominic: Work offline on filling the DODP V1 and V2 columns in the requirements table, then share results with Hadrien.
* Hadrien: Fillup OPDS column
* Dominic and Hadrien: Coordinate to avoid overwriting each other's edits (e.g., via Google Doc or offline copies), then combine results for group review.
* All: Regroup on 14th April to review the preliminary results of the requirements table.


## Meeting held on March 17, 2026

Topic: Project Status and Next Steps
* The team discussed the current status of a project, with Richard suggesting they need to test appetite for the initiative before moving forward to a working group. 
* Avneesh mentioned receiving regrets from several team members including Arne and Michi for today, and noted a deadline of the 20th for receiving the feedback for the requirements. 
* Dominic joined late due to internet issues and confirmed he had incorporated feedback from Vision Australia and Canadians into the requirements list, with the next step being to create a comparison table between DAISY Online Protocol and OPDS.

Topic: Oslo Meeting Preparation:
* The team discussed preparing for an upcoming Oslo meeting where they will test investor interest in upgrading to a new protocol. 
* Dominic agreed to create a table in the wiki using proper markup for accessibility, with the option to share it with the team for review before completion. 
* The group decided to maintain their regular meeting schedule.

Topic: Meeting Scheduling and Requirements Planning:
* Avneesh and Dominic agreed to schedule a meeting for the 31st, with Avneesh committing to send a calendar invite. 
* Dominic planned to create a table of requirements and preparation by Thursday to compare different solutions, including DODP and ODPS. 
* Dominic also discussed potential travel to Oslo for a meeting, noting challenges due to the company's larger size and complex travel approval process.

Topic: Discussion for significance of online delivery protocols 
* The team discussed the importance and future of online delivery protocols, particularly for digital content access. 
* Basile shared that AVH, a French organization, has not traditionally used DODP or similar protocols, focusing instead on APIs and apps, especially for smart speakers and mobile devices. He emphasized the need for a robust search engine to help users navigate their extensive collection of over 80,000 books, highlighting challenges with vocal navigation on smart speakers. 
* Richard mentioned a smooth demonstration of the National Library Service's Alexa skill at CSUN, suggesting potential comparisons or collaborations for future protocols. 
* The discussion explored the potential benefits of standardized protocols for different devices and platforms, though no final decisions were made.
* The group discussed developing a standard protocol for managing digital devices used by visually impaired users, with Basile explaining the need to support both new and old devices while maintaining consistency in user experience. 
* Avneesh asked if the requirements were understandable and are appropriate from Basile's perspective.
* Basile confirmed that these are appropriate.
* Dominic noted the limited representation of organizations serving older age users.
* The team agreed to reach out to additional countries including Japan and Brazil for input, and to prepare for the upcoming technical meeting in Oslo.
* They also discussed the importance of achieving critical mass before proceeding with any new protocol development to avoid creating another isolated format.

## Meeting held on February 24, 2026

Topic: Comments from libraries for the requirements

The team reviewed feedback received from three libraries that have experience with DODP to ensure their needs are addressed in the new protocol.
* Dominic: Shared a wiki page with comments from three libraries
* Hadrien: Provided technical insights on protocol-level requirements versus implementation details
* Avneesh: Noted that some requirements had already been addressed in previous discussions, and some of these libraries have extensive experience of implementing DODP.
* Richard: Emphasized the importance of not neglecting feedback from libraries with extensive DAISY Online experience
* Avneesh: We should park the important requirements, may be below the existing list of requirements, and then figure out how to incorporate them.

Conclusion 
* Comments will be parked and reviewed and incorporated where appropriate before broader membership review


Topic: Guest mode/anonymous access requirement

Discussion about allowing users to access limited content without logging in.
* Dominic: Explained Vision Australia's request for a "guest mode" to allow users to access minimum features before logging in
* Hadrien: Distinguished between browsing a catalogue anonymously and accessing content without authentication
* George: Clarified the use case as allowing potential users to explore if a service meets their needs before going through registration
* Richard: Emphasized the importance of allowing users to experience services without logging on

Conclusion:
* This requirement needs further consideration in the protocol design
* The protocol should support different levels of access, including anonymous browsing

Topic: Pagination and filtering

Discussion about the need for server-side pagination and filtering capabilities.
* Dominic: Shared CILA's comment about pagination of list results and filtering search results
* Hadrien: Emphasized these are important protocol-level requirements, not just implementation details
* Hadrien: Explained that faceted search is a common pattern on the web that should be supported
* Dominic: We already have something in searching requirement, I will review and edit it.

Conclusion:
* Pagination and filtering capabilities should be explicitly included in the protocol requirements
* These features are essential for efficient catalogue browsing and search

Topic: Metadata extensibility

Discussion about metadata schemes and extensibility in the protocol.
* Dominic: Shared CILA's concerns about metadata schemes and extensibility
* Hadrien: Explained the need for a core metadata vocabulary with extensibility mechanisms
* Avneesh: Mentioned various metadata standards (Mark 21, schema.org, Onyx, Dublin Core)
* Hadrien: Noted the importance of supporting accessibility metadata in the protocol
* Avneesh: We already have the requirement of supporting metadata, including accessibility metadata. The decision for which metadata standard to use will happen in the working group when the specifications work starts.

Conclusion:
* The protocol needs to define a core metadata scheme
* Extensibility mechanisms are required to support various metadata needs
* Accessibility metadata support is particularly important

Topic: Discoverability and multiple library access

Discussion about how users can discover and access multiple libraries.
* Dominic: Shared CILA's comment about allowing users to discover multiple libraries through a single aggregated service
* Hadrien: Distinguished between aggregating a list of libraries versus aggregating data across libraries
* Dominic: Mentioned maintaining a list of known DODP servers in his implementation
* Hadrien: Emphasized the importance of allowing users to add libraries not in predefined lists

Conclusion:
* While a central registry would be ideal, it's not strictly part of the protocol
* The protocol should facilitate discovery and support accessing multiple libraries from a single device/reading app

Topic: Online bookshelf functionality

Brief discussion about the importance of online bookshelf functionality.
* Dominic: Noted CILA's comment about the critical importance of an online bookshelf specific to the user
* Dominic: Explained how this functions like a book club for older users, with suggestions in their online bookshelf

Conclusion:
* This requirement needs to be reviewed to ensure it's properly addressed in the protocol


Topic: DRM and offline reading

Discussion about handling DRM and offline reading capabilities.
* Dominic: Shared a comment about allowing end users to download content for offline reading
* Hadrien: Explained that DRM identification and discovery are important protocol considerations
* Dominic: Noted that DRM requirements vary by country and legal context

Conclusion:
* The protocol should support identification of DRM but not go in further details of DRM specifications
* Offline reading capabilities should be supported

Topic: Next meeting
* Avneesh: Two weeks from now some of us would beIN CSUN, some in London book fare and other parallel events. When should we have next meeting.
* Dominic: on March 17.
* Avneesh: North America will change clocks on March 8, so our meeting will be at 14 UTC.

Conclusion:
* Next meeting is on March 17, 2026, at 14 UTC

Action items:

Dominic 
* Make suggestions for addressing library comments by tomorrow night
* Review and clarify the "contextual browsing" requirement
* Implement approved changes to the wiki by Thursday

Avneesh 
* Announce the document for broader membership review by Monday/Tuesday next week

All 
* Review Dominic's suggestions for addressing library comments

## Meeting held on February 10, 2026

The group continued to discuss the priority of the remaining requirements.

Topic 1: Remote support requirements - Get assistance

Discussion on whether user assistance options should be part of the protocol
* Dominic: Presented the requirement about users accessing assistance through multiple modes (text messages, live chat, email, telephone)
* Hadrien: Questioned whether these communication methods should be part of the protocol itself or just discoverable through the protocol
* George: Suggested that help information already available would include how to get external support
* Hadrien: Proposed that discoverability through links would be sufficient rather than implementing the communication channels in the protocol

Conclusion 
* The group agreed this should not be a core protocol requirement
* Information about assistance options should be discoverable through the protocol but implemented outside the protocol

Topic: Push configuration requirement

Discussion about whether libraries should be able to push configuration updates to devices
* Dominic: Presented the requirement for libraries to push configuration updates to devices
* Hadrien: Argued this is out of scope as each device and reading application has its own approach to configuration
* Avneesh: Asked if this relates to hardware players specifically
* Dominic: Acknowledged it might be more relevant for simple physical devices used by people who need assistance
* George: Questioned how libraries would handle this if it's outside the protocol
* Hadrien: Suggested that good link models could handle this through discoverability without specific protocol implementation

Conclusion:
* The group determined this should be outside the core protocol
* Such functionality could be implemented through proprietary solutions between libraries and device manufacturers

Topic: Technical support information

Discussion about providing technical support information to users
* Dominic: Presented the requirement for devices to include built-in guidance on accessing technical support
* Hadrien: Suggested this is similar to previous items and is about discoverability through links
* Dominic: Emphasized the importance of users being able to find support information within the protocol
* Avneesh: Proposed rephrasing to focus on discoverability of support information

Conclusion 
* The group agreed this should be a requirement but rephrased to focus on protocol supporting discoverability of the ways to get technical support

Topic: End user reporting errors to library

Discussion about enabling users to report content errors
* Dominic: Presented the requirement for users to report issues directly through a reporting tool
* Hadrien: Argued this is another case of link discoverability rather than core protocol functionality
* George: Emphasized the importance of identifying the specific content when reporting issues
* Hadrien: Explained that the link could contain the content identifier, making it easy to report specific issues
* Dominic: Noted the importance of avoiding debugging the wrong content due to ambiguous reports

Conclusion 
* The importance of including content identifiers in error reporting was acknowledged, and we will revisit this requirement.

Topic: Library error reporting to users

Discussion about libraries communicating service issues to users
* Dominic: Presented the requirement for libraries to inform users about service issues like outages or account problems
* Hadrien: Distinguished between transaction-related errors (handled by HTTP status codes) and asynchronous notifications
* Michi: Shared their implementation where the client checks for system messages when opening
* Dominic: Emphasized the importance of proactive communication about service issues
* Hadrien: Noted the technical differences between pushing and polling for information

Conclusion 
* The group agreed this is an important requirement that must be included
* The requirement needs rephrasing to clarify it

Topic: Next steps for requirements document

Discussion about finalizing and distributing the requirements document
* Avneesh: Suggested parallel work on communicating with the broader DAISY community and creating a comparison table for existing technologies
* Dominic: Proposed circulating the document for a two-week comment period before transforming it into a comparison table
* Hadrien: Requested time to review the entire document before broader circulation
* Avneesh: Asked about the timeline for reviewing and rephrasing marked items

Conclusion 
* Two-week review period established until February 24th
* The issue tracker should be used for comments and suggestions
* The document will be updated with additional requirements that Dominic received from libraries

Action items:
* Dominic: Merge additional requirements received from libraries (within one week)
* Dominic: Update the document based on today's discussion
* All participants: Review the complete requirements document by February 24th
* All participants: Submit comments and suggestions using the issue tracker


## Meeting held on January 27, 2026

Since number of participants were traveling or were able to joined late, the group decided to focus on improving the language of existing requirements, while the discussions on the priority of remaining requirements has been moved to the next meting.

Topic: Protocol requirements refinement

The group worked on rephrasing several requirements to make them clearer and more precise.
* Dominic: Presented the first item about "no browser required" and asked how to rephrase it
* Avneesh: Suggested rephrasing from a protocol perspective: "the protocol must support devices with no browser support"
* Richard: Proposed alternative wording: "the protocol should not require the reading system to have or make use of a browser"
* Dominic: Discussed the requirement about terms of service acceptance, explaining the need for libraries to capture user agreement
* Dominic: Discussed the requirement of supporting different authentication methods.
* Avneesh: Suggested leaving technical authentication details for later technical working group discussions and focus at principle level for the requirements
* Richard: Emphasized the principle that libraries should be able to use their existing authentication mechanisms
*Michi: Pointed out that basic authentication is an HTTP-specific feature
* Richard: Suggested wording: "the protocol must use a secure transport protocol, such as HTTPS"

Topic: Reading position and bookmarks

Brief discussion about splitting requirements for reading position tracking from other features.

* Dominic: Mentioned previous agreement to split reading position (must have) from bookmarks and highlights (should have)
* Dominic: Committed to updating the document offline to reflect this split

Topic: Protocol adoption concerns:

Discussion about ensuring adoption of any new protocol that might be developed.
* Avneesh: Expressed concern that the work on requirements clearly show the gaps that we need to address but before we commit to a working group for driving next generation protocol, we need to ensure that organizations are willing to adopt a new protocol
* Dominic: Shared concerns about libraries creating their own protocols and the burden on reading system developers
* Hadrien: Noted that many libraries are unhappy with DODP but lack the means to implement something new
* Dominic: Mentioned hardware limitations as a barrier to adoption for some libraries
* Basile: Suggested that at some point a decision needs to be made to move forward even if older devices can't be updated
* Richard: Emphasized the need to get the DAISY library community behind any new protocol and suggested to utilize face to face meeting possibilities in Oslo in June to make this assessment.

Conclusion 
* Need to ensure a critical mass of libraries commit to implementing any new protocol
* Important to create both technical details and high-level executive summary to help with adoption

Topic: Next steps

Discussion about the process moving forward after completing the requirements document.
* Avneesh: Suggested next steps would be to list candidate protocols (DAISY, OPDS) and compare features
* Avneesh: Noted a critical decision would be whether to use DAISY Online as a base and merge features from OPDS, or vice versa
* Richard: Mentioned upcoming DAISY technical meeting in June and another in Tokyo in November as potential milestones
* Hadrien: Asked for clarification about the intended audience for June and November meetings
* Avneesh: Explained that technical details go to the technical staff of the members while high-level details go to board members. In a month time we would come to know how Oslo meeting is shaping up, towards technical managers side or towards technical staff side. We should prepare accordingly.

Conclusion:
* Complete the requirements document in the next meeting
* Develop arguments for convincing libraries to adopt a new protocol
* Identify and review candidate protocols
* Present work at the DAISY technical meeting in June

Action items:

Dominic:
* Update the document to split reading position (must) from bookmarks/highlights (should)
* Add comments received via email to GitHub
* Update the requirement about secure authentication based on Richard's suggestion

All participants:
* Come prepared for the next meeting in two weeks to review the remaining 5 items
* Consider providing feedback through GitHub issues

## Meeting held on January 13, 2026

Topic: Predefined lists in library-defined interaction

Discussion about whether predefined lists like "most popular" and "most recent" should be hardcoded in the protocol or handled dynamically.
* Dominic: Questioned whether common lists like "most popular" and "most recent" warrant specific protocol elements
* George: Noted that in educational contexts, these predefined lists might not be relevant and should be optional
* Hadrien: Suggested distinguishing between protocol requirements and use cases

Conclusion:
* The group agreed to classify predefined lists as "could" rather than "must" or "should"
* Libraries should have flexibility to create their own lists based on their specific needs

Topic: Automatic mode and manual mode

Discussion about how content is delivered to users - either automatically or through manual selection.
* Dominic: Explained that automatic mode is where content is pre-populated for users, while manual mode requires user action
* Hadrien: Questioned whether this was truly a protocol-level consideration
* Dominic: Clarified that this relates to how libraries inform reading systems about preferred download behavior

Conclusion 
* Both modes were classified as "must" features for the protocol
* The protocol should support both automatic (push) and manual (pull) content delivery models
* Avneesh suggested using "push model" and "pull model" terminology to reduce confusion

Topic: Storage of reading position, bookmarks and annotations

Discussion about synchronizing reading progress and annotations across devices.
* Richard: Suggested splitting this into two requirements - reading position (must) and bookmarks/highlights/notes (should)
* Hadrien: Warned that this is technically challenging, especially with media format agnosticism and synchronized text/audio
* Hadrien: Noted that W3C is working on representation formats but has excluded protocols
* Dominic: Suggested the protocol should at least enable sending and retrieving this information

Conclusion 
* Reading position synchronization was classified as "must"
* Bookmarks, highlights and notes were classified as "should"
* The protocol should enable the capability while acknowledging implementation challenges

Topic: Teacher-assigned readings

Discussion about enabling teachers to assign content to students through the protocol.
* Dominic: Described functionality where teachers can create lists for students
* George: Explained how Bookshare allows teachers to manage student accounts and assign books
* Hadrien: Argued this is an application-level feature, not a protocol requirement
* Hadrien: Suggested what's needed is user authentication and customized presentation

Conclusion 
* The item was marked for further review
* The group recognized the need to better distinguish between protocol requirements and application features

Topic: Contextual browsing

Discussion about enabling users to discover related content based on their current context.
* Hadrien: Explained this as the ability to find related books (same author, genre, series) from current search results
* George: Noted this would be valuable as many users struggle to find related content
* Dominic: Questioned whether this requires complex server implementation
* Hadrien: Clarified this is metadata-driven, not AI-based, and requires protocol support through links

Conclusion 
* Classified as "must" for the protocol
* The feature requires protocol-level support through metadata and links

Topic: Metadata information

Brief discussion about the necessity of metadata in the protocol.
* Dominic: Suggested this should be a "must" as it's essential for content discovery

Conclusion 
* Classified as "must" for the protocol

Ability to control amount of data

Discussion about whether clients should be able to limit the amount of data returned by queries.
* Dominic: Suggested this would help clients manage large result sets
* Hadrien: Strongly objected, noting this would negatively impact caching and performance
* Hadrien: Argued this is solving an implementation problem at the protocol level

Conclusion 
* No final decision was made

Topic: Reading system ability to declare capabilities

Discussion about how reading systems can communicate their capabilities to servers.
* Dominic: Explained how devices could declare support for formats and capabilities (Braille, audio, text)
* Hadrien: Noted this would be useful but tricky to implement properly
* Dominic: Provided examples of how this helps filter content for specialized devices

Conclusion 
* Classified as "should" rather than "must" due to implementation complexity
* Recognized the value for specialized devices like Braille readers

Action items
* Dominic: Rephrase the reading position and bookmarks requirements to separate them
* Dominic: Review and improve language of requirements based on meeting discussions
* Dominic: Mark teacher-assigned readings for further review

* All participants: Complete the prioritization of remaining requirements in the next meeting


## Meeting held on December 16, 2025

Topic: Email feedback on protocol requirements
* Dominic: Received three pieces of feedback, including from Korea and Andrew Furlong at Vision Australia. I had already sent feedback from Canada.
* Avneesh: Expressed interest in the feedback and was particularly glad to know that Andrew Furlong has provided feedback.
* Dominic: Indicated the feedback was supportive and constructive, and he will be putting it on wiki page.

Topic: Support for acquisition and lending modes:
* Dominic: Presented these as a pair of requirements and suggested they should be "must" items
* No objections were raised by the group

Conclusion 
* Both acquisition mode and lending mode were categorized as "must" requirements

Topic: Content type independence:
* Dominic: Explained this as the ability to distribute any kind of content, including future formats
* Dominic: Noted that metadata for content should be part of the protocol to avoid reliance on 

Conclusion 
* Content type independence was categorized as a "must" requirement

Topic: Support for download and streaming:
* Dominic: Presented these as paired requirements, noting that some libraries want download, some want streaming, and some want both
* Dominic: Clarified that libraries wouldn't be forced to implement both, but the protocol should support either option

Conclusion:
* Support for both download and streaming was categorized as a "must" requirement

Topic: Library notifications to end users
* Dominic: Described notifications for new book availability, account issues, service updates, or loan-related messages
* Avneesh: Agreed this was very important

Conclusion:
* Library notifications to end users was categorized as a "must" requirement

Topic: End-user acknowledgement of notifications
* Avneesh: Asked if there are messages that libraries need to know users have read and acknowledged
* George: Suggested it's a "must" for legal purposes related to copyright
* Richard: Questioned if it's supported in current protocols
* Dominic: Distinguished between legal acknowledgements and informational notifications
* George: Noted that legal acknowledgements typically happen during onboarding rather than on a book-by-book basis

Conclusion 
* End-user acknowledgement of notifications was categorized as a "should" requirement because we have separate requirement of accepting terms and conditions.

Topic: Terms of service acceptance
* Dominic: Described the ability to present terms of service and capture user acceptance
* Richard: Initially thought this would be a "must" requirement
* Dominic: Noted it might be addressed outside the protocol
* Hadrien: Suggested this could be handled through authentication processes
* Richard: Advocated for keeping it as a "should" to accommodate elderly users who might not 
use web interfaces

Conclusion:
* Terms of service acceptance was categorized as a "should" requirement
* A comment will be added explaining that this functionality must be implemented but may be done through authentication systems rather than the protocol itself

Topic: Content expiration and removal
* Dominic: Described support for content expiration, including reminders and automatic removal
* Hadrien: Expressed concerns about enforcing expiration at the protocol level rather than DRM level
* Hadrien: Raised concerns about losing annotations and bookmarks when content is removed
* Dominic: Clarified this is more about helping users keep their bookshelves clean

Conclusion:
* Content expiration reminders categorized as a "should" requirement
* Enforcement of expiration categorized as a "could" requirement
* The requirement will be rephrased to clarify it's about information rather than enforcement

Topic: Accessibility metadata
* Dominic: Presented MUST for accessibility metadata for content publication
* No objections were raised by the group

Conclusion 
* Support for accessibility metadata was categorized as a "must" requirement

Topic: Library discovery and aggregation
* Dominic: Described allowing users to discover multiple libraries through a single aggregated access service
* Hadrien: Noted this would be very complicated to implement
* Avneesh: Raised concerns about security issues and legal frameworks in different countries
* Dominic: Suggested this might be more of a repository of libraries rather than a protocol feature

Conclusion:
* Library discovery was categorized as a "could" requirement
* Submitting credentials to an aggregator service was marked as "out of scope" for the protocol

Topic: Security requirements
* Dominic: Presented "library content access should be secure"
* Hadrien: Suggested rephrasing to "support for securing access"
* Richard: Noted that not all content needs to be secured
* Avneesh: Clarified that the protocol should support security features, but libraries can choose whether to use them

Conclusion:
* The requirement will be rephrased to clarify that the protocol must support security features, but their use is optional

Topic: Authentication and authorization
* Hadrien: Distinguished between authentication (verifying identity) and authorization (granting access)
* Didier: Explained the intent was to avoid forcing libraries into specific authentication methods
* Hadrien: Noted the protocol will need to define authorization schemes that are compatible with various authentication methods
* Richard: Suggested focusing on high-level requirements rather than specific implementations
* Dominic: Recalled that one trigger for this process was Norwegian libraries needing alternatives to username/password

Conclusion:
* The protocol must support multiple authorization schemes
* The protocol should support schemes that don't require a browser/web view
* The protocol should support schemes that follow current security best practices

Topic: DRM and content protection
* Dominic: Presented requirements for DRM-protected content and key exchange
* Hadrien: Noted that some DRM schemes might not use key exchange
* Dominic: Clarified that the protocol should allow key exchange, but libraries aren't required to use it

Conclusion:
* Support for DRM-protected content was categorized as a "must" requirement
* Support for key exchange was categorized as a "must" requirement
/ Device ability to save key information was marked as "out of scope" for the protocol

Topic: Watermarked content
* Dominic: Presented support for watermarked content
* Hadrien: Questioned why watermarking needed to be specifically listed if the protocol is format-agnostic
* Dominic: Explained it was included to pre-emptively answer questions from readers

Conclusion:
* Support for watermarked content was categorized as a "must" requirement

Topic: Library-defined interactions
* Dominic: Presented "end user dynamic menus" as a requirement
* Hadrien: Noted this was very specific to the DODP protocol
* Richard: Suggested using more generic terminology
* Dominic: Emphasized that libraries would expect this functionality
* Avneesh: Suggested to give example of dynamic menus in DODP so that DODP users can understand.
* George: Suggested "library-defined menu" as alternative terminology
* Richard: Proposed "library-defined interactions" to be more inclusive

Conclusion:
* Renamed to "library-defined interactions" and categorized as a "must" requirement
* DODP dynamic menus will be referenced as an example

Topic: Search capabilities
* Dominic: Presented text search and voice search as requirements
* George: Asked if the protocol or device would handle speech-to-text
* Dominic: Clarified that voice search would involve sending audio to the server for processing
* Hadrien: Noted that voice could be handled at the client level and converted to text
* Richard: Suggested text search should be a "must" and would cover both keyboard input and on-device recognition

Conclusion 
* Text search was categorized as a "must" requirement
* Voice search was categorized as a "could" requirement

Topic: Online bookshelf and predefined lists
* Dominic: Described online bookshelf as allowing users to have titles with the service provider
* Hadrien: Agreed the concept of a bookshelf is important but questioned the description
* Dominic: Presented predefined lists like "most popular" and "most recent"
* Hadrien: Questioned how users would discover these lists and suggested giving catalogues flexibility
* Dominic: Expressed frustration with services like Netflix where list locations change frequently

Conclusion 
* Online bookshelf was categorized as a "must" requirement
* Discussion on predefined lists was not concluded due to time constraints

Action items
* Dominic: Create a wiki page with anonymized feedback for reference
* Dominic: Update the requirements wiki as per the discussions

## Meeting held on December 2, 2025

The [requirements of online delivery protocol](https://github.com/daisy/technical-strategies/wiki/Requirements-of-online-delivery-protocol) were discussed and prioritized.


Topic: Prioritization methodology
* Avneesh: Suggested establishing a vocabulary for prioritization so everyone is on the same page
* Dominic: Proposed using "mandatory, nice to have, and optional" from his professional experience
* Richard: Suggested using MoSCoW (Must have, Should have, Could have, Won't have)

Conclusion:
* The group agreed to use the MoSCoW method for prioritizing requirements

Topic: Feedback collection timeline:
* Avneesh: Proposed setting December 15th as the deadline for feedback, with a reminder email to be sent the following Monday
* Avneesh: Suggested not waiting for feedback to begin prioritizing the most important features
* George: Agreed with Avneesh's approach

Conclusion:
* December 15th was set as the deadline for feedback
* The group decided to proceed with prioritization without waiting for all feedback

Topic: General requirements:
* Dominic: Presented three general requirements: open source technology, no royalty requirements, and investment required to update
* Avneesh: Emphasized that open source and no royalty requirements are "no-brainers" and very important
*Richard: Noted that transition costs should not be prohibitive

Conclusion:
* Open source technology: Must have
* No technology requiring royalties: Must have
* Investment required to update: Should have (harder to quantify but important as a guideline)

Topic: Browser requirements:
* Dominic: Presented the requirement that no browser should be required, as many devices don't have browser capabilities
* George: Asked about devices like Victor Reader Stream and their browser capabilities
* Hadrien: Cautioned against limiting options, noting that authentication schemes often work differently with/without browsers
* Richard: Clarified that the requirement means a browser shouldn't be mandatory, not that browser-based solutions shouldn't exist
* Hadrien: Noted some countries have security laws that might require browser-based authentication
* Avneesh: Suggested rephrasing to support both browser and non-browser options

Conclusion :
* The group agreed to rewrite the requirement to clarify that the protocol should support both browser and non-browser options
* The requirement needs further discussion and refinement

Topic: Multi-platform support and performance
* Dominic: Presented requirements for multi-platform support and performance considerations
* Hadrien: Asked about specific device capabilities and limitations that should be considered
* Didier: Noted that some hardware players don't have screens, only audio outputs
* Dominic: Clarified that multi-platform meant not being tied to specific hardware/software solutions

Conclusion :
* Multi-platform support: Must have
* Performance considerations: Should have (as a guideline rather than a binary requirement)
* The group recognized the need for an additional requirement regarding UI flexibility

Topic: Metadata requirements
* Dominic: Presented the requirement for including metadata with results
* Didier: Connected this to the server performance requirement, noting that including metadata reduces the need for multiple server calls
* Avneesh: Questioned whether this should be a "must" requirement
* Hadrien: Agreed it should be a "must"

Conclusion:
* Including metadata with results: Must have

Topic: Internationalization
* Dominic: Presented the requirement for internationalization
* Avneesh: Emphasized this is a "must" from DAISY's perspective
* Hadrien: Clarified this is about protocol capabilities, not forcing libraries to support multiple languages

Conclusion:
* Internationalization support: Must have

Topic: Content copying permissions
* Dominic: Explained libraries need a way to inform reading systems whether content can be copied
* Hadrien: Argued this is a DRM-level feature rather than a protocol feature
* George: Suggested it's about not making copying easy rather than strict enforcement
* Michi: Noted DRM could be problematic for accessibility
* Hadrien: Suggested this should be treated as a hint rather than enforcement

Conclusion:
* Allow libraries to indicate (not enforce) copying permissions: Could have
* The group agreed to reword from "grant permission" to "indicate permission"

Topic: Bookshelf structure control
* Dominic: Presented the requirement for libraries to control bookshelf structure
* Hadrien: Questioned how this would be enforced, especially with a single bookshelf
* Dominic: Explained some libraries want different sorting for different content types (e.g., newspapers chronologically, books alphabetically)
* George: Suggested introducing a sub-bookshelf concept and including journals
* Hadrien: Noted this raises questions about content organization at the local level

Conclusion:
* Allow libraries to control bookshelf structure: Could have
* The requirement needs further clarification about implementation

Topic: Username and password type indication
* Dominic: Explained libraries want to indicate username/password format to customize login experience
* Hadrien: Added that length control and specific types (like email) are also common requests

Conclusion:
* Allow libraries to indicate username/password type: Could have
Content download limits

Topic: Discussion about controlling automatic downloads.
* Dominic: Presented the requirement for libraries to control how much content is downloaded automatically
* Hadrien: Noted this can only be a hint and raised questions about implementation details
* Dominic: Clarified this is for automatic mode only, not preventing manual downloads

Conclusion:
* Allow libraries to control automatic download amounts: Could have

Action items
* Dominic: Save and update the prioritized requirements discussed in the meeting
* Dominic: Rewrite the browser requirement to clarify support for both browser and non-browser options
* Dominic: Mark requirements with his initials and proposals for those not fully discussed
* Dominic: Consider adding a requirement about UI flexibility
* Avneesh: Send a reminder email about feedback on the following Monday with deadline of December 15.
* All participants: Continue prioritizing features between meetings


## Meeting held on November 18, 2025

Topic: Requirements list review and next steps:
* Dominic: Expressed disappointment about not receiving feedback on the requirements list that was previously circulated
* Richard: Suggested moving forward rather than reviewing the entire list again, as it was already about 90% complete
* Didier: Proposed writing use cases to detail the requirements and cross-link with reading app requirements
* Avneesh: Recommended improving language and understandability of existing features, identifying unclear requirements which should be improved through use cases, and then seeking broader feedback

Conclusion:
* The team agreed to move forward with expanding the descriptions of requirements rather than reviewing the list again
* The focus will be on making requirements clearer for broader community feedback

Topic: Assignment of responsibilities for requirements expansion:
* Richard: Volunteered to work on the user experience section (rows 40-52)
* Didier: Offered to handle the security section
* Avneesh: Volunteered to take any section except business rules
* Dominic: Took implementation section and business rules
* George: Agreed to work on remote support section

Conclusion:
* Work was divided among five volunteers with specific sections assigned to each person
* Each person will review and improve the requirement titles and add 2-3 sentence descriptions

Topic: Timeline and deadlines:

* Avneesh: Initially proposed completing the work by Friday (this week) to allow circulation to the DAISY community before Christmas holidays
* Richard: Mentioned having about 3 weeks of working time before year-end
* Didier: Indicated Friday would not be feasible due to other meetings
* Dominic: Noted it would be tight but possible if everyone else could meet the Friday deadline

Conclusion:
* The team agreed on Wednesday, November 26th as the deadline for completing the expanded requirements
* The document will be circulated to the DAISY board and membership around December 1st with the expectation of getting feedback before mid of December, when people start to leave for holidays.

Topic: Document format and collaboration approach:
* Dominic: Asked whether Google Sheets was the best format for expanding descriptions
* Didier: Suggested using markdown and a GitHub repository
* Avneesh: Confirmed GitHub would work for accessibility but proposed continuing with the spreadsheet for now and moving to wiki couple of days before we make it final.
* Richard: Asked about the format for consistency (short heading and explanation)

Conclusion:
* The team will continue using Google Sheets for collaborative editing
* A new column will be added for descriptions/explanations
* The document will be moved to a wiki on GitHub toward the end of next week when the draft is ready

Next meeting will be on December 2, 2025, at 15 UTC


## Meeting held on November 4, 2025

Topic: Requirements document refinement:

The team reviewed a spreadsheet containing requirements for evaluating online delivery protocols, organized by Dominic.
* Dominic: Shared his screen with the updated requirements document organized in columns: Level 1 (categories), requirements, additional information, and comments
* Avneesh: Suggested using this meeting to refine the list since there weren't enough participants to achieve consensus
* Dominic: Explained the high-level categories: general implementation, organization requirements, security, user experience, and remote support

Conclusion:
* The document structure was accepted with five main categories
* The team would continue refining the requirements list for review at the next meeting

Topic: Business rules requirements:

Dominic explained several business rules that libraries often request as part of their implementation. He broke down business rules into four common requirements: 
* Ability to grant/deny permission to copy content
* Control of local bookshelf structure (e.g., sorting by recency or alphabetically)
* Username/password format restrictions
* Control of locally kept content amount

Avneesh: Confirmed these were important considerations

 Conclusion:
* These business rules were accepted as valid requirements to include in the document

Topic: Content acquisition and lending modes:

The team discussed different modes of content delivery that need to be supported.
* Dominic: Explained the difference between acquisition mode (content kept forever) and lending mode (content must be returned)
* Dominic: Noted that acquisition doesn't necessarily involve financial transactions (e.g., Bookshare model)
* Avneesh: Agreed with the distinction

Conclusion:
* Both acquisition and lending modes should be supported
* Content type independence is essential (supporting EPUB3 and future formats)

Topic: Client-server communication performance and accessibility metadata:

The group discussed the importance of efficient communication between clients and servers. Accessibility metadata was also discussed.
* Didier: Raised concerns about the current DODP implementation requiring too many calls to the backend
* Avneesh: Mentioned a W3C discussion about internet on the moon in 2030, noting current internet protocols make too many client-server calls
* Dominic: Acknowledged this is a real issue in countries with limited international internet access

Conclusion:

* Added "client-server communication performance" as a requirement
* Specified the need to limit the number of exchanges required to achieve tasks

* George: Emphasized the need for accessibility metadata as required by EAA and defined in Accessibility Guidelines 2.0
* George: Mentioned specific metadata like alt text, extended descriptions, and MathML support
* Avneesh: Confirmed there is accessibility metadata for various content types (audio-only, full text, tactile publication)
* Dominic: Noted this helps users find content that matches their abilities and tools

Conclusion 

* Added support for accessibility metadata as a requirement
* Referenced Accessibility Guidelines 2.0 as the standard to follow

Topic: Multi-library credential management:

The team discussed how to handle user credentials for multiple libraries, particularly in aggregator scenarios.
* Dipendra: Described a use case where a national library shows search results from multiple sources (e.g., Bookshare) and needs to store user credentials for those services
* George: Noted this relates to federated search and raised questions about the scope
* Avneesh: Suggested focusing only on the secure sharing of credentials with the aggregator library
* Dominic: Questioned whether this belongs in the protocol or is an implementation detail

Conclusion 

Added two requirements to the organization section: 
* Discover which libraries are supported by an aggregator
* Allow users to submit credentials to libraries for storage and use with other services

Topic: Security requirements:

The team reviewed and expanded security-related requirements.
* Dominic: Listed authentication methods (username/password, OAuth2)
* George: Suggested adding multi-factor authentication as a requirement, noting it's required for Hathie Trust
* George: Mentioned the need for devices to store multiple keys from different libraries
* Avneesh: Noted that LCP works with public-private keys, the public one is on the device.

Conclusion:
* Added multi-factor authentication as a requirement
* Added requirement for devices to store multiple keys from different sources
* Maintained requirements for DRM-protected content, key exchange, and watermarked content

Topic: User experience requirements:

The team reviewed user experience requirements including customization, search, and content filtering.
* Dominic: Listed requirements like dynamic menus, text/voice search, online bookshelf options
* Dipendra: Asked about filtering content based on user capabilities (e.g., not showing audio content to braille display users)
* Didier: Suggested adding the ability for user agents to declare their capabilities to the server

Conclusion 
* Added requirement for user agents to declare their capabilities
* Maintained requirements for bookmarks, teacher-assigned reading, contextual browsing
* Added clarification about reporting errors through multiple methods (text, audio, one-button)

Topic: Next steps:

The team discussed how to proceed with finalizing the requirements list and evaluating solutions.
* Dominic: Suggested sending the updated document to the whole group for review
* Avneesh: Agreed that prioritization would be the next step
* Dominic: Mentioned evaluating DODP, OPDS, and other solutions against the requirements
* Dominic: Expressed concern about libraries developing their own APIs outside established standards

Conclusion 
* The updated document would be circulated for review
* The next meeting would focus on finalizing the list and beginning evaluation of different solutions

Topic: Action items:
* Dominic: Send email with link to the updated requirements document for review by the whole group
* Dominic: Add explanation about client-server communication performance in the document
* Dominic: Review and potentially merge the "lack of metadata in some operations" item with server performance
* Dominic: Prepare for discussion about prioritizing requirements at the next meeting
* All participants: Review the updated requirements document and provide comments before the next meeting
* All participants: Consider which solutions should be evaluated against the requirements (DODP, OPDS, Bookshare API, etc.)

## Meeting held on October 21, 2025


Topic: Requirements spreadsheet refinement:

* Dominic presented a spreadsheet with requirements for evaluating technical solutions for DAISY libraries.
* Dominic: Reviewed categories including open source technology requirements, implementation concerns, organization requirements, security, and user experience features
•* George: Suggested expanding metadata requirements to include citation information and accessibility metadata
* Richard: Recommended adding per-title user settings (size, colors, voice speed) to the requirements
* Hadrien: Raised concerns about analytics requirements being too complex for open systems
* Frank: Mentioned copyright payment requirements where libraries only pay if a certain percentage of a book is read
* Dominic: Explained the need for libraries to control content presentation and rights management

Conclusion:

The spreadsheet needs further refinement with clearer language and more specific requirements. Business rules need to be broken down into more specific categories like rights management. The group will continue refining the document offline

Topic: Potential solutions to evaluate:

The group discussed which technical solutions should be evaluated against their requirements.

* Dominic: Asked which solutions should be evaluated beyond DODP (DAISY Online Delivery Protocol)
* Hadrien: Suggested OPDS as the main alternative, noting it's increasingly used  public libraries in about 20 countries
* Richard: Proposed including the Bookshare API since it's been adopted by multiple libraries
* George: Supported including Bookshare to potentially encourage its adoption of whatever standard is eventually recommended
* Avneesh: Suggested inviting Bookshare engineers to fill in the information about their solution

Conclusion:

The group agreed to evaluate DODP (versions 1 and 2), OPDS, and the Bookshare API

Topic: Process for evaluation and prioritization:

The group discussed how to proceed with evaluating solutions against requirements.

* Avneesh: Asked whether they should first identify essential vs. nice-to-have features
* Didier: Suggested evaluating existing solutions first to see which is the closest match
* Dominic: Noted that determining the closest match depends on what's considered essential
* Hadrien: Raised the question of whether the solution should work only for specialized libraries or also for public and academic libraries
* Avneesh: Emphasized the need to get input from public libraries even if specialized libraries are the primary focus

Conclusion 

Dominic will update the document with clarifications and recirculate it. The group will review and provide feedback offline. At the next meeting in two weeks, they'll discuss next steps and decide on the evaluation process

Topic: Outreach to broader library community:

The group discussed the importance of getting feedback from a wider range of libraries.

* Avneesh: Suggested sending the refined document to all DAISY members and announcing it at the upcoming DAISY board meeting
* Hadrien: Mentioned that his organization has set up a task force on OPDS interoperability with 20-25 members including specialized, public, and academic libraries
* Dominic: Emphasized that any solution should be chosen based on how well it meets needs, not just because of its popularity

Conclusion:

The group will finalize a draft in the next two weeks that can be circulated to more libraries. They will seek input from both specialized and public libraries

Action items:
* Dominic: Update the requirements document with clarifications
* Dominic: Break down "business rules" into more specific categories
* Dominic: Add user settings as a requirement
* Dominic: Recirculate the updated document to the group
* All participants: Review the updated document offline and provide feedback
* Avneesh: Announce the draft features list at the upcoming DAISY board meeting
* Avneesh: Prepare for outreach to DAISY members once the document is finalized

## Meeting held on September 30, 2025


Dominic: Presented categories including general implementation, organization requirements, security, and user experience

Dominic: General implementation includes open source technology, no browser requirement, and multi-platform support

Dominic: Organization requirements include business rules, lending vs. acquisition modes, content type independence, downloads/streaming support, notifications, and content expiration

Dominic: Security includes username/password authentication and DRM-protected content

Dominic: User experience includes dynamic menus, text/voice search, online bookshelf, predefined lists, and bookmark/position storage

Additional features suggested 

didier.deschepper: Suggested standardizing features currently implemented via dynamic menus

Frank: Mentioned considering implementation costs for libraries switching from current DODP

arne: Suggested remote support capabilities for assisting users

Richard: Suggested adding highlights and notes alongside bookmarks

George: Proposed teacher-assigned reading lists

didier.deschepper: Suggested wishlist functionality as an example of predefined lists

Michi: Suggested watermarking as an alternative to DRM

Michi: Proposed better error handling and logging

Frank: Mentioned error reporting for content issues

didier.deschepper: Emphasized internationalization support

Hadrien: Suggested faceted search, contextual browsing, and metadata handling

arne: Proposed support for multiple library sources/accounts

Terminology and approach

Discussion about how to frame requirements in a technology-agnostic way.

Hadrien: Suggested focusing on user needs rather than specific implementation details

Hadrien: Noted some terms like "dynamic menus" are very DODP-specific

Dominic: Emphasized the need to consider what current libraries are using to ensure adoption

Avneesh: Suggested adding descriptions for technical terms to make them accessible to those unfamiliar with DODP


Discussion of specific technical aspects that should be considered.

didier.deschepper: Raised concerns about performance, particularly with search results and metadata

Hadrien: Discussed challenges with consolidating search results across multiple libraries

Hadrien: Mentioned existing standards like JSON Problem Details Document for error handling

didier.deschepper: Suggested making the API more coarse-grained to improve performance

Action items

Dominic:
* Update the feature list based on meeting discussion
* Add descriptions to technical terms
* Share the updated list for review
* Move the list to GitHub at some point

Avneesh:
* Send the link to the GitHub repository on the mailing list
* Set up meeting invite for Oct 21.

Richard:
* Share the link to the user requirements for DAISY reading apps document

All participants:
* Review the updated feature list when shared
* Continue discussions on the mailing list or GitHub issues
* Prepare for prioritization discussion at the next meeting

## Meeting held on September 9, 2025


Dominic presented a summary of the survey responses from libraries and companies regarding DAISY Online Delivery Protocol.
* Dominic: Noted that not as many libraries responded as hoped, but there was feedback from both DODP users and non-users
* Frank: Pointed out that several libraries using DODP were missing from the responses (MTM, Nota, Brands more)
* Dominic: Discovered the Excel file contained more complete data than the Word summary document
Avneesh: Agreed to suggestion of sending follow-up emails to the DAISY Members Mailing List, DAISY Technical Strategies Forum, and DAISY Friends Mailing List

Dominic mentioned that he will put together the contacts of organizations from whom we need feedback. We can contact them first and then decide if we need to do a broadcast to DAISY mailing lists.

Conclusion: 

* The survey provided valuable insights but needs additional responses
* Dominic will review and update the documents with the latest survey entries

DODP Strengths and Limitations:

Dominic presented the strengths and limitations of DODP as reported in the survey.
* Dominic: Reported strengths include seamless compatibility with assistive devices, reliable integration with library catalogues, stable content delivery, and support for bookmarks and media overlays
* Dominic: Noted that hardware devices are beneficial for less technical users, particularly older users
* Dominic: Highlighted challenges including SOAP being cumbersome (with preference for REST API and JSON), security concerns with username/password authentication, and metadata inconsistencies
* Dominic: Mentioned that some libraries in developing countries reported device compatibility issues
* Dominic: Noted dynamic menus and search limitations make the product less usable for modern browsing needs

Conclusion:

* DODP has several strengths that should be preserved in any future solution
* Technical and security limitations need to be addressed
* User experience varies significantly between implementations

Alternative Solutions:

The group discussed alternative approaches that some libraries have implemented instead of DODP.

* Dominic: Reported that New Zealand and NLS implemented custom REST APIs
* Dominic: Mentioned that Association in France chose OPDS due to faster response time and better developer support
* Dominic: Noted that the National Library of Norway is implementing OPDS for content browsing alongside their existing DODP implementation
* Hadrien: Explained that he is the creator and editor of the OPDS specification, which is actively maintained and developed
* Hadrien: Mentioned that OPDS is being considered for NISO standardization, potentially leading to ISO standardization
* Hadrien: Noted that several Scandinavian libraries have moved new apps to OPDS while maintaining DODP for legacy devices

Conclusion:
* Many libraries are exploring or implementing alternatives to DODP
* OPDS is gaining adoption in both specialized and public libraries
* Libraries would need to maintain DODP alongside newer solutions for legacy support

Feature Gap Analysis:

The group discussed the need to identify feature requirements before evaluating potential solutions.
* Avneesh: Suggested focusing on identifying high, medium, and low priority features rather than immediately comparing DODP and OPDS
* Dominic: Agreed that understanding requirements should come before evaluating solutions
* Didier: Noted that both discovery functionality and interactivity (bookmarks, reading position, wishlists) are important
* Hadrien: Mentioned the concept of "feature gap" between what's available and what's needed
* Didier: Suggested looking at the requirements from the reading app working group for alignment
* George: Proposed categorizing features as user-facing, library-facing, and implementation features
* Dominic: Added that legal/security requirements should also be considered
* Hadrien: Raised the importance of considering different client types (apps, specialized devices, web apps)
* Frank: Emphasized that all device types should be considered without exclusion

Conclusion:
* The group will create a comprehensive feature requirements list
* Features will be categorized by type (user, library, technical, legal)
* Requirements from the reading app working group will be considered
* All types of client devices should be supported

Work Plan and Next Steps:

The group discussed how to proceed with developing feature requirements.
* Dominic: Proposed that a small group draft initial feature requirements for review by the larger group
* Avneesh: Agreed that having a draft document would provide a good starting point for feedback
* Dominic: Suggested that after finalizing requirements, they could evaluate how different solutions meet those requirements
* Avneesh: Emphasized the importance of creating something that will make a difference, noting that not many people migrated from DODP 1.0 to 2.0
* Dominic: Expressed concern about creating "just another format" that won't be used
* Avneesh: Suggested meeting in 3 weeks rather than 2 weeks to allow sufficient time for preparation

Conclusion :
* Dominic and Frank will work on a draft feature requirements list
* The next meeting will be held in 3 weeks (September 30th)
* The goal is to create something that libraries will actually implement

Action items:
* Dominic : Set up wiki for document sharing
* Dominic: Review and update the survey summary document with the latest entries
* Dominic: Identify libraries that haven't responded and reach out to them specifically
* Dominic:  Work with Frank to create a draft feature requirements list
* Frank: Send Avneesh a list of specific people to contact for survey responses
* Frank: Work with Dominic on draft feature requirements list

## Meeting held on May 6, 2025

Present: arne kyrkjebo, Avneesh Singh, Michi Zaugg, David Andrews, Dipendra Manocha, Mathieu, Boris Gorousso, George Kerscher, Didier De Schepper, espen, Willow Free, Edmar Schut, Dominic Labbé, Frank Allemeersch, Daniel Dam Freiling, Guillaume Maassen, Nicolas Pavie, agaudry, Gregorio Pellegrino, Charles LaPierre

Topic 1.          Welcome.

Subtopic. Background and objective of this working group:

Arne: Background, there were many things that we talked about with humanware and Sensotec. They asked me is there a place where DAISY friends can talk with DAISY members about the technologies e.g. there is DODP, OPDS, what should happen? Can there be a uniform approach for secure login in reading systems used in DAISY community? It is all about the questions for the future of DAISY technologies. It would be better to have a joint solution instead of talking to each member separately. So, I discussed this with DAISY management, and Avneesh proposed to form the DAISY technical strategies forum.

Avneesh: Based on the requirements, we created this forum. The objective is to provide a place for discussion for DAISY technologies and figuring out the direction collectively. We will not work on final solution in this forum; we will mainly decide the direction and then delegate the work on solution to the respective project. for example, in case we decide after discussions that we should merge DAISY online delivery protocol with OPDS, we will not start the technical work for merging in this group, instead we will delegate it to another specifications working group. In this way we will have time bound discussions and decisions for multiple topics. As the starting point we heard about two topics for this group. Before we discuss them, I would like to invite your comments on the plan.

George: We just released accessibility metadata display guide. I think that this information would be useful for our members for informing their patrons the accessibility of the publications. It need to be included in discovery process of DAISY online delivery protocol. It is already in OPDS.

Topic 2.          Future of online delivery of accessible content. (DAISY online delivery protocol and OPDS.):

Avneesh: What is the objective? What problem do we want to solve in this working group?

Frank: We need one standard that everyone is using.

Dominic: There is a lot of duplication of standards. DODP need to be updated for secure login.

Frank: DAISY Consortium is not promoting DAISY standards like DODP, I understand that the focus was on EPUB 3 for years. But DAISY Consortium should also promote the standards that they created and is used by DAISY Community like DODP.

Daniel: We implemented both DODP and OPDS in NOTA. There are some good points in both of them and also bad points. OPDS is mainly for delivery, while DODP provides interactivity. We need best of both worlds.

David: One of the features that people expect is synchronization of their reading position across libraries.

Dipendra: synchronization across devices is required.

Frank: DODP already provides this feature.

Arne: DODP is not being developed further. OPDS is a living standard.

Avneesh: Another point to consider is governance behind the standard. I came to know that OPDS is mainly driven by a community on slack. It is not owned by an organization. This is also a factor to consider. I asked OPDS people to figure out which organization should provide backing to OPDS.

Avneesh: Are there key stake holders of this topic which are not in the group?

Dominic: Dolphin, NLS, RNIB, Benetech and more.

George: Palace project and James English is one of the stakeholders that should be in discussion.

Avneesh: Charles from Benetech has joined us now. I will write to Dolphin. We also have DAISY board meeting in a month, there we can talk to NLS, RNIB and others to join this forum.

Avneesh: Leads of this topic?

Frank: I can lead

Dominic: I can also do it.

Avneesh: Thanks to Frank and Dominic for taking this responsibility. What infrastructure do we need. Should I create a GitHub repository?

Frank, Dominic, Daniel and others: GitHub is fine.

George: I am ready to help people in getting started with GitHub.

David: I will need the help.

Avneesh: I will create a GitHub repository for developing documents, and we should also have discussion on the mailing list. It will help people who are not fluent with GitHub.

Topic 3.          Uniform login approach across reading systems in DAISY community:

Avneesh: What is the objective? What problem do we want to solve in this working group?

Arne: In Norway we now have Strict requirements for login. While many people are using DAISY players and the challenge is that the strict login in these are not supported. We have requirement of strict login, but it should not be too complex for users.

Frank: We are needing a standard to handle both of them, cross system authentication.

Didier: I suggest moving to open standards like OAuth for authentication and authorization. 

Avneesh: Are there key stake holders of this topic which are not in the group?

Dominic: we need involvement of members.

Daniel: It is more of research assignment to document what are the requirements in different countries.

Frank: standard is there, but we need to verify if it works with legal requirements.

Avneesh: Leads of this topic.

Avneesh: We should have someone from our members leading it.

Arne: I can lead it with Daniel.

Avneesh: Thanks to Arne and Daniel for driving it.

Guillaume: I will work with Arne and Daniel on this topic.

Avneesh: Are there some other urgent topics to cover?

Frank: DRM requirements.

Dominic and Michi: it is not so urgent, we can start with these and bring in more later.

Topic 4.          Next steps and plan for next meetings:

Avneesh: Would the leads like to have regular discussions on this bigger group call, or would you like to have separate meetings for your subgroups?

Dominic: few people working on details is good.

Frank: I agree.

Arne: Me too.

Avneesh: OK, you can do your detailed work in smaller groups and once a month we will come back to this main group call to present our work. How good is this time for our monthly meetings?

Several participants: it looks good.

Avneesh: I will work on repository and meeting minutes and also get in touch with leads for next steps. Thank you very much for such a wonderful discussion.

