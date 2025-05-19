This document will describe supported authentication capabilities in DODP and OPDSv2 protocols.
As of now, it is a work-in-progress 🚧 

# DODP v1

SOAP based protocol

Specification: https://daisy.org/activities/standards/dodp/specification-for-the-daisy-online-delivery-protocol-v1/#fundamentals_session_initializationSequence

3-step login procedure via HTTP POST based SOAP operations.

Procedure:
1. Call `logOn` operation with Username & Password in SOAP body.
2. Call `getServiceAttributes` SOAP operation.
3. Call `setReadingSystemAttributes` SOAP operation with accepted attributes.
4. Authentication completed.

Downsides:
* Login is a stateful operation in an otherwise stateless service.

# DODP v2.0.2

Specification: https://daisy.org/activities/standards/dodp/specification-for-the-daisy-online-delivery-protocol-v2-0-2/#the-logon-operation

Improved the login procedure, by making it a single-step operation.

Procedure:
1. Send `logOn` operation containing all parameters from the 3-step v1 login procedure in SOAP body.
2. Authentication completed.

Downsides:
* Supports only username & password logins, using cookies for session handling. No OAuth2 or other alternatives.

# OPDS v2.0

JSON based protocol, very data focused.

Specification: https://drafts.opds.io/opds-2.0

OPDS v2 itself does not contain any specification for authentication , but a widely adopted extension for Authentication has been created.
This extension is supported in for example Thorium Reader.

## Authentication for OPDS 1.0

Specification: https://drafts.opds.io/authentication-for-opds-1.0.html

Authentication options are described via an "Authentication Document", which can be returned on any OPDSv2 service endpoint, if authentication is required to access the catalog.

One such document (for Nota's ODPS service) could look like this: https://merkur.nota.dk/opds2/authentication

The document describes which OAuth2 flows are supported and at which URL.

Currently the specification only supports the following OAuth2 flows:
1. Basic Auth
2. Implicit Flow

Procedure:
1. Client must fetch the Authentication Document (JSON) from a known catalog endpoint.
2. Client must choose a supported OAuth2 flow and redirect user to the given URL.
3. Once user has provided credentials for the chosen flow, a redirect to the URL `opds://authorize/` occurs.
4. Client must pick up on the redirect and store provided authentication tokens
5. Client can now access protected catalog feeds by providing the authentication token in the HTTP Authentication header.

Discussion:
* A lot of work is put on the client with this very loose specification.
* No support for "Authorisation + Code" OAuth2 flow, which is most commonly used by native apps. Readium have discussed adding this flow, could investigate how far this effort has come.