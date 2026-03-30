# Requirements of online delivery protocol

The DAISY Technical Strategies Forum has prepared the first draft of the requirements for the next-generation protocol for delivering accessible content, and we are inviting the broader DAISY community to review it, and provide your feedback. Please read the draft and tell us if we’ve missed any requirements that are important to you, or if there are items you’d like us to clarify, expand, or refine.

To provide feedback, please open an [issue](https://github.com/daisy/technical-strategies/issues) in the project’s GitHub repository or email us at (Dominic.labbe@humanware.com).

Comments provided by email can be found at [comments page](https://github.com/daisy/technical-strategies/wiki/Comments-received)

[Potential solutions comparison table](https://github.com/daisy/technical-strategies/wiki/Solutions-evaluation-table)

## General
### Based on open source technology (Must)
Stakeholders want to ensure that the required technology would not be based on proprietary components that might limit the development of multiple solutions.
### No technologies requiring royalties (Must)
Stakeholders want to ensure that Reading Systems can be developed at affordable costs and open to various developers.
### Investment required to update (Should)
Stakeholders want to ensure that the selected solution can be afforded by all. Migration costs could hinder the transition / adoption.
## Implementation
### The protocol should not require the reading system to have a browser (Must)
End users want to be able to use a library on multiple types of devices including those without a browser. This might put constraints on certain authorization schemes that require using a browser.
### Multi platforms support (Must)
End users want to be able to use a library on multiple types of devices with various types of operating systems.
### Performance concerns (Should)
End users want to be able to use a library on multiple types of devices with various performance level
### Server performance (Should)
Libraries want to operate the service at a reasonable cost. For example, reducing number of calls to server and increasing payload in each call improves efficiency and reduces the cost.
### Include meta data with results (Must)
End Users and libraries want to get information regarding the results of search or browse to allow them to make a decision about this content. Title, author, description are some examples of such information.
### Internationalization (Must)
In countries where there is more than one official language, End Users want to be able to use the service in their own language.
## Organization requirements 
### Allow libraries to indicate permission to copy content (Could)
Libraries need a way to inform the Reading Systems whether the content can be copied by the End Users.
### Allow libraries to control the structure of the local bookshelf (Could)
Libraries want to be able to provide guidelines on how the content should be presented to the End Users. For example, a library may want to have the newspapers in chronological order but novels in alphabetical order.
### Allow libraries to indicate the type of user names and passwords (Could)
Libraries want to be able to indicate the style of user names and passwords so the login prompts can be customised.
### Allow libraries to control the amount of content to be kept locally (Could)
Libraries want to be able to limit the amount of content an End Users can download when the device if configured in automatic mode.
### Support Acquisition mode (Must)
Libraries want to be able to distribute content that the End Users can keep without the need to return it.
### Support Lending mode (Must)
Libraries want to be able to distribute content that the End Users must return after reading. This could be to manage a number of digital copies or trigger the issuance of a new book.
### Content type independence (Must)
Librairies want to be able to send any kind of digital content and be ready for future content types that may not exist yet. That implies that the information about the content like metadata should be provided through the protocol and not rely on the content format.
### Support download (Must)
Libraries want to allow their End Users to be able to download content to allow reading when not connected to the internet
### Support streaming (Must)
Libraries want to allow their End Users to be able to stream content to allow reading without having to go through the download process.
### Libraries should be able to send notifications to End Users (Must)
Libraries need a way to communicate important information to End Users—such as new book availability, account issues, service updates, or messages related to loans. This feature ensures that Reading Systems can receive and display these notifications.
### Support for optional or mandatory End Users acknowledgment of notifications (Should)
Some notifications, like overdue reminders, or critical alerts may require the End User to confirm that they have read the message. This feature allows libraries to send messages that End Users must acknowledge before continuing to use the service.
### Ability to present Terms of Service and capture the required End User acceptance (Should)
For accessing a library’s services, End User may need to accept legal or policy agreements. This feature ensures that Reading Systems can display the library’s Terms of Service and record that the End User has agreed to them.
### Support for content expiration, including reminders or automatic removal (Should as reminder, Could as enforcement) 
In lending models, borrowed books may expire after a set period. The protocol should allow devices to receive information about expiration dates and handle them appropriately—by reminding End Users when a book is about to expire, or automatically removing content when the loan period ends. in some cases to free a digital copy.
### Support accessibility metadata for the content/publications (Must)
Accessible books may provide different ways of reading like text-only, audio books, audio synchronized with text, and may contain features such as alternative text, extended descriptions, MathML etc. This information is provided through accessibility metadata. The protocol need to support the accessibility metadata so that the End Users—especially people with disabilities can easily determine whether a book meets their accessibility needs.
### The system should allow End Users to discover multiple libraries through a single aggregated access service (Could)
Instead of manually configuring each library one by one, End Users could access a central service that lists all participating libraries, where each participating library has provided the End User its own credentials.
### The protocol should allow End Users to submit credentials provided by different libraries to a aggregated access service (Out of scope, part of service maybe not the protocol)
This feature would allow a End Users’ authentication information to be securely shared by an aggregated access service, so the End Users does not need to enter their username and password repeatedly for each library. We need to evaluate security concerns with this feature.
### Guess mode (could)
The protocol should allow the implementation of an anonymous usage of the library with in a limited scope as defined by the library
### Search and Browse (Should)
The protocol should allow to request a certain number of results. The protocol should also allow to apply filter to some search
### Online bookshelf (Must)
The protocol should the library to maintain an online bookshelf of content selected by or for the user. This requirement could be addressed through the used of library defined lists.
### Discoverabilty (Should)
Users should be able to discover libraries and add access to libraries in their reading systems. This may be implemented at protocol level or at reading system level.
## Security
### Library content access could be secured (Must) 
Access to publications should be secured so only registered readers can access them
### Libraries want to use multiple autorisation schemes (Must)
### Libraries want to be able to use schemes that do not require a browser/webview (Should)
### Libraries want to be able to use schemes that follow current best practices (Should)

### Libraries want to use their existing authentication mechanisms to authenticate readers (Must, but possibly a finite list of option to be supported)
"Mechanisms can include
* plain username/password
* username / password with 2FA
* OAuth/OIDC flows
* federated authentication
* ..."
### The API shoud use secured authentication standards (Must)
* Use of Authorization header
* Bearer tokens
* Basic auth
* The protocol must use a secure transport protocol (such as HTTPS)

### DRM protected contents possible (Must)
Content exchanged can be protected by DRM
### Key exchanges should be possible (Must)
The API should allow key exchange so that encrypted books can be decrypted by the Reading System.
### Device should able to saved key information (Out of scope, not protocol related)
End Users want to be able to acquire and keep any DRM objects required for more than one library.
### Watermarked content should be possible (Must)
It should be possible to watermark a publication shared with a reader so that its content can be traced back to the original reader.
# End User experience
## Library defined interaction (Must)
It should be possible for the Service Provider to define menu options for the Reading System to present to the End Users. For example, current DODP dynamic menus.
### Text search (Must)
It should be possible for a Reading System to submit a text search query to the Service Provider and receive the results.
### Voice search (Could)
It should be possible for a Reading System to submit a voice search query to the Service Provider and receive the results.
### Online Bookshelf (Must)
It should be possible for End Users to have a bookshelf of titles with the Service Provider, to select and read their chosen titles.
### Predefined lists (Could)
It should be possible for the Reading System to obtain from the Service Provider predefined lists such as most popular and most recent.
### Automatic mode (push model) (Must)
It should be possible for the Service Provider to push content to an End User's Reading System.
### Manual mode (pull model) (Must)
It should be possible for an End User's Reading System to request content from their Service Provider.
### Storage of reading position( Must)
It should be possible for an End Users's reading position to be stored with the service provider.
### Storage of bookmarks of all types (Should)
It should be possible for an End Users' bookmarks, highlights and notes to be stored with the service provider.
### Teacher assigned readings (to be reviewed)
It should be possible for titles to be assigned to an End Users's bookshelf by a third-party such as a teacher.
### Contextual browsing (Must)
It should be possible for a End Users to browse the collection based on results from a search.
### Metadata information (Must)
It should be possible for a Reading System to obtain metadata about a title from the Service Provider before selecting the title or downloading it. Meta data should be extensive to cover future needs but also library specific information.
### Ability to control the amount of data (No)  
It should be possible for a Reading System to constrain how much information is returned by queries submitted to the Service Provider.
### Reading Systems ability to declare its capabilities (Should)
It should be possible for a Reading System to inform the Service Provider about its capabilities to offer the possibility to customise the titles and features offered to the End Users.
## Remote support
### Get assistance (Not)
End Users must be able to access assistance through multiple accessible modes, including text messaging, live chat, email, and telephone support, to ensure inclusive and flexible communication. 
### Push configuration (Not)
A library can push or update a configuration on a device by sending a structured payload through a secure communication channel, allowing the device to automatically apply new settings without manual intervention. This ensures consistent, centralized management and seamless updates across multiple devices.
### Technical support information (Must)
The protocal support discoverability of technical support through links.
### End Users able to report error to the library (to be reviewed)
End Users can report issues directly through the system’s reporting tool, which prompts them to enter the content ID along with details of the exact location where the error occurs. They should also provide a clear description of the nature of the issue, such as incorrect metadata, missing catalog entries, or bookshelf access errors. This ensures that the support team can quickly identify, track, and resolve the problem with precision.
### Library error reporting to the End Users (Must, must be rephrased)
Libraries have a responsibility to keep End Users informed about issues that affect access to services, such as planned outages, system maintenance, or unexpected disruptions. Clear communication also extends to account-related information, including due dates, fines, or policy updates. To ensure reliability, the End User's device must directly support these communications so that important notices are delivered promptly and without interruption.