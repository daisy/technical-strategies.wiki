# Library with no DOD server
## Server performance (Should)
Libraries want to operate the service at a reasonable cost. For example, reducing number of calls to server and increasing payload in each call improves efficiency and reduces the cost.

**Comment: I hope that multiple reasonable cost options are available and that they are presented clearly, without focusing on specific examples such as performance concerns.**
## Include meta data with results (Must)
End Users and libraries want to get information regarding the results of search or browse to allow them to make a decision about this content. Title, author, description are some examples of such information.

**Comment: It would be helpful if the publication year were added to the examples**
Support downl## oad
## Libraries want to allow their End Users to be able to download content to allow reading when not connected to the internet
**Comment: It is necessary to consider DRM-related issues and to determine whether offline download functionality should be supported as part of online delivery**

# Library with a DODP V1 and V2 server
The following suggestions of the library are in addition to those in the draft requirements:

* Modern API such as REST.
* Minimum (efficient) protocol function calls to facilitate efficient use of bandwidth/device resources (e.g. allow for implementation on devices with simple/low processing power).
* Build on (and improve) capabilities provided by current DODP V1 and V2 (no regression).
* Encrypted user credentials (and URL’s that access content).
* Able to conduct Simple and Advanced search of online Library.
* Storage of Bookmarks/last reading position on server side to allow reading across platforms/devices.
* Able to receive library Messages/Notifications with priority (High/Normal) so players can present it to user appropriately.
* Allow for (or be expandable) voice control attributes to accommodate platforms such as Voice Assistants, and voice control of devices.
* **Allow User input:**
* For user to ‘accept’ conditions of membership by answering questions
* For user to provide feedback such as ‘like/dislike’ for a title
* For a survey such as “please select one of the following answers A, B or C
* For user to send a short text or audio message to the service such as “I would like to request XYZ…”
* Allow for inclusion of ‘other’ formats/information such as web-radio URL/PLS so that a player can stream webradio, podcasts, etc.
* ‘Guest mode’ to allow a user to access minimum features/embedded content prior to logging in/joining a service (‘try before buy’).
* Allow for provision of statistics/data provided by the reading device (e.g. hours/frequency of use, device/content crashes, error types).
* Allow the player and service and user credentials to be set remotely.

# Library with a DODP V1 server
* Overall feedback – many of the functions mentioned are not directly related to secure online delivery of accessible content, could be handled by service providers in other systems, and I believe should be lower priority requirements. From our point of view features such as voice control, teacher assigned readings, get assistance, watermarking, and capturing acceptance of terms of use can be handled by service provider systems outside of the delivery protocol. 

* I didn’t see any notes about pagination of lists/results in the protocol– can service provider define pagination (number of results in a list presented at one time)? 

* I didn’t see any potential requirements related to filtering search results or lists returned by the service provider. Could the protocol support a service provider sending user-defined filters? Filters could be pre-defined and stored on service provider’s system rather than set during the interaction with the reading system. 

* Of the specific requirements listed, we have the following comments regarding their importance.

* “The system should allow End Users to discover multiple libraries through a single aggregated access service”

**Comment: This sounds like something that would need to be set up and maintained by some organization. If this is not possible then at a minimum, users should be able to access multiple services using the protocol from a single device. Canadian users could have 3-4 service providers that they have access to.**

## No browser required

**Comment: This one is critical for us.**

## Content type independence

**Comment: This is critical, particularly as we look to better support digital delivery of braille, epub and as formats evolve.**

## Library content access should be secured

**Comment: This is a must from our perspective. We’re interested in greater clarity about authentication mechanism and standards as the protocol is developed.**

## Online Bookshelf

**Comment: The support for the concept of an online bookshelf specific to the user is critical.**

## Support accessibility metadata for the content/publications and a few other requirements about metadata

**Comment: What metadata scheme overall and for accessibility metadata specifically is envisaged? It needs to be clear what fields are required and which are optional, and the scheme needs to accommodate a variety of current and future formats. Libraries use widely varying metadata schemes and practices.**

## Contextual browsing

**Comment: I’m not sure how this requirement would differ from viewing search results.**




