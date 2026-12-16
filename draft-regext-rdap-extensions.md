%%%
Title = "Registration Data Access Protocol (RDAP) Extensions"
area = "Applications and Real-Time Area (ART)"
workgroup = "Registration Protocols Extensions (regext)"
abbrev = "rdap-extensions"
ipr= "trust200902"
updates = [7480, 9082, 9083]

[seriesInfo]
name = "Internet-Draft"
value = "draft-ietf-regext-rdap-extensions-22"
stream = "IETF"
status = "standard"
date = 2026-12-16T00:00:00Z

[[author]]
initials="A."
surname="Newton"
fullname="Andy Newton"
organization="ICANN"
[author.address]
email = "andy@hxr.us"

[[author]]
initials="J."
surname="Singh"
fullname="Jasdip Singh"
organization="ARIN"
[author.address]
email = "jasdips@arin.net"

[[author]]
initials="T."
surname="Harrison"
fullname="Tom Harrison"
organization="APNIC"
[author.address]
email = "tomh@apnic.net"

%%%

.# Abstract

This document describes, clarifies, and further specifies the usage of extensions in Registration Data Access Protocol (RDAP).

This document updates RFCs 7480, 9082, and 9083.

{mainmatter}

# Background

The Registration Data Access Protocol (RDAP) [@!STD95] defines a uniform protocol
for accessing data from Internet operations registries, specifically
Domain Name Registries (DNRs), Regional Internet Registries
(RIRs), and other registries in the Internet Number Registry System (INRS).
RDAP queries are defined in RFC 9082 [@!STD95] while RDAP responses are defined
in RFC 9083 [@!STD95].

RDAP supports means to define extensions for queries found in
RFC 9082 [@!STD95], new queries not found in RFC 9082 [@!STD95], for responses 
found in RFC 9083 [@!STD95], and new responses not found in RFC 9083 [@!STD95]. RDAP extensions are
also described in RFC 7480 [@!STD95].

This document describes the
requirements for RDAP extension definition and use, clarifying
ambiguities and defining additional semantics and options that were
previously implicit or under-specified, and places some constraints
on the definition of future RDAP extensions to prevent collisions with
various extension mechanisms.

As deployed, RDAP is an ecosystem of servers operated by separate
authorities of information, where information is interlinked from
one authority to another. Bootstrap servers issue HTTP redirects to
authoritative Top-Level Domain (TLD) and RIR servers, which may directly refer
to information held by domain registrars or other Internet Number
registries. Each redirect and referral must be correctly interpreted
and followed by a client for the query to be successful. Therefore, RDAP extensions must be constructed with regard
to the whole ecosystem and be specified to
accommodate these interconnections and the various paths and mechanisms
used by clients to navigate them.

## Summary of Updates {#summary_of_updates}

This document updates RFCs 7480, 9082, and 9083 [@!STD95] by constraining how RDAP extensions are defined and interpreted. However, this document does
not update any core RDAP requests or responses nor does it update or obsolete
any existing RDAP extensions.
This document gives guidance to implementations regarding the processing of RDAP extensions.

This document describes the following methods for extending RDAP by registered extensions:

1. JSON Names: The most common RDAP extension point is the definition of new JSON names. Guidance for JSON names is provided in this document with regard to RFC 7480 and RFC 9083 [@!STD95].
1. URL Paths: New lookups and searches are defined using URL paths. This document clarifies the practice as described in RFC 9082 [@!STD95].
1. Query Strings and Parameters: Many queries use URL query strings and parameters to scope and/or enhance RDAP results. This document clarifies the practice described in RFC 9082 [@!STD95].
1. HTTP Headers: Some extensions may use HTTP headers or header parameters not explicitly enumerated by RFC 7480 [@!STD95].
1. HTTP Status Codes: Some extensions may use HTTP status codes not explicitly enumerated by RFC 7480 [@!STD95].
1. Media Type Parameters: Some extensions may define additional media type parameters for the "application/rdap+json" media type (Section 10.1 of RFC 9083 [@!STD95]).
1. Object Classes: Extensions may define new types of objects to be queried. This document clarifies this method as described in RFC 9082 and RFC 9083 [@!STD95].

Additionally, this document updates the IANA registry practices for RDAP. See (#iana_considerations).

## Definitions and Terminology

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT",
"SHOULD", "SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED",
"MAY", and "OPTIONAL" in this document are to be interpreted as
described in BCP 14 [@!RFC2119] [@!RFC8174] when, and only when, they
appear in all capitals, as shown here.

The document makes use of the terms defined in RFCs 7480, 9082, and 9083 [@!STD95].

# Extension Identifiers {#extension_identifiers}

## Purpose {#purpose}

Section 6 of RFC 7480 [@!STD95] describes identifiers used to signify RDAP
extensions (called, extension identifiers). In addition, Section 8.1 of RFC 7480 [@!STD95] creates the IANA registry ([@iana-rdap-extensions-registry]) used for RDAP extensions.

When in use in RDAP, extension identifiers are prepended to URL path
segments, URL query parameters, and JSON object member names.
RDAP extension identifiers are also included in the "rdapConformance" array (Section 4.1 of RFC 9083 [@!STD95]) member of each
response that relies upon the
extension, so that clients can determine the extensions being used by
the server for that response.  The "/help" query returns a response with an
"rdapConformance" member containing the identifiers for all extensions
used by the server.

The main purpose of the extension identifier is to act as a namespace,
preventing collisions between elements from different extensions.
Additionally, implementers and operators can use the extension
identifiers to find extension definitions via [@iana-rdap-extensions-registry].

### Profile Extensions {#profiles}

While the RDAP extension mechanism was created to extend RDAP queries
and/or responses, extensions can also be used to signal server policy
(for example, specifying the conditions of use for existing response
structures). Extensions that signal server
policy are called "profiles". Profile extensions are often used
by a class of RDAP server operators, such as [@icann-profile] used
by Generic Top-Level Domain (gTLD) registries and registrars and [@nro-profile] used by RIRs.

Profile extensions MAY:

* Specify the required use of specific extensions (and versions thereof) and their usage.
* Specify specific optional or required queries, object classes, or JSON structures defined in RFC 9082 and RFC 9083 [@!STD95].
* Limit, restrict, or require the values of specific data in queries and responses defined in RFC 9082 and RFC 9083 [@!STD95].

Profiles MUST NOT define new RDAP protocol elements.

Some profile extensions exist to denote the usage of values placed into an
IANA registry, such as the IANA RDAP registries, or the usage of
extensions for specifications used in RDAP responses, such as extended
vCard/jCard properties.

Figure 1 provides an example to illustrate how an extension may be used to signal desired processing of
a "rel" attribute in a "links" array, where the "rel" value is
registered in [@iana-link-relations].

!---
    {
      "rdapConformance": [
        "rdap_level_0",
        "exampleExt"
      ],
      "objectClassName": "domain",
      "ldhName": "example.com",
      "links": [
        {
          "value": "https://example.com/domain/example.com",
          "href": "https://example.com/sideways_href",
          "rel": "sideways",
          "type": "application/rdap+json"
        }
      ]
    }
!---
Figure 1: Example of "sideways" Link Relation.

Profile extensions 
leverage the appearance of their identifier in the "rdapConformance"
array to signal to clients that a profile is in use.
Profile extensions that mandate the implementation of another
extension MUST require that the implementers include the extension
identifier for that other extension in the "rdapConformance" array.

Section 7 of RFC 7480 [@!STD95] mandates support of HTTPS but does not mandate
its use. Some profile extensions, especially those used by classes of
server operators, specify the required use of HTTPS and disallow the
use of unencrypted HTTP. Similarly, some profile extensions specify
the availability of service over IPv6.

These characteristics are not exclusive to profile
extensions and may be found in extensions defining new queries, JSON member names, and
other RDAP extension points (see (#summary_of_updates)).

### Multiple Identifiers in Single Extension

An extension specification MAY define more than one extension identifier.
The server MUST list all extension identifiers used to generate a response
in the "rdapConformance" array. The server MUST list all supported
extension identifiers in the "rdapConformance" array of a response to a "/help" request.

## Syntax {#syntax}

In brief, Section 6 of RFC 7480 [@!STD95] specifies that RDAP extension
identifiers start with a US-ASCII alphabetic character, may contain
US-ASCII alphanumeric characters and "_" (underscore) characters,
and should not begin with "xml". This formulation was chosen to
allow compatibility with variable names in programming languages
and transliteration with XML. Section 2.1 of RFC 9083 [@!STD95] applies the
same limits to JSON member names.

RDAP extension identifiers have no explicit structure; extension identifiers are opaque
insofar as no inner-meaning can be "seen" in them.

RDAP extensions MUST NOT define an extension identifier that is
identical to an existing extension identifier or identical to the
part of an existing extension identifier that precedes any of its
underscore characters. For example, if there were a pre-existing
identifier of "example1_bar", another extension could not define the
identifier "example1". However, an extension could define
"exampleThing" if there were a pre-existing definition of
"exampleThingOther", and vice versa.

This document updates the guidance of RFC 7480 [@!STD95] regarding underscore
characters: RDAP extensions MUST NOT use an underscore character in
their RDAP extension identifier. Because an extension identifier is
joined to URI path segments, URI query parameter names, and JSON member names
with an underscore, an identifier that itself contains an underscore
could be mistaken for one of those names. Implementers should be
aware that existing extension identifiers do contain underscore
characters.

RFC 7480 [@!STD95] does not explicitly state that extension identifiers are
case-sensitive. This document clarifies the formulation in Section 6 of RFC 7480 [@!STD95]
to explicitly note that extension identifiers are case-sensitive, and
extension identifiers MUST NOT be registered where a new identifier is
a mixed-case version of an existing identifier (see (#rdap_extensions_registry)). For example, given
"lunarNIC" is already registered as an identifier, then a new registration
with "lunarNic" (note the lowercase "ic" in "Nic") would not be
allowed.

Extension identifiers containing the word "ietf" in any mixed capitalization
MUST have IETF consensus.

Extension identifiers MUST NOT start with "example" in any mixed capitalization because these
identifiers are reserved for use as examples in documentation.

Extension identifiers starting with "draft" are reserved for descriptions of works in-progress
and MUST NOT be registered in [@iana-rdap-extensions-registry].

### Bare Extension Identifiers

A "bare" extension identifier is one that is used without a prefix
(e.g., "exampleExt" instead of "exampleExt_author").

Section 6 of RFC 7480 [@!STD95] establishes the ABNF "name" rule for
"prefixes used in JSON data serialization and URI path segments"
as well as for "production of JSON names".

Section 2.1 of RFC 9083 [@!STD95] states the following when using the names of
JSON members:

{: quote}
>  Clients of these JSON responses SHOULD ignore unrecognized JSON
>  members in responses.  Servers can insert members into the JSON
>  responses, which are not specified in this document, but that does
>  not constitute an error in the response.  Servers that insert such
>  unspecified members into JSON responses SHOULD have member names
>  prefixed with a short identifier followed by an underscore
>  followed by a meaningful name.  It has been observed that these
>  short identifiers aid software implementers with identifying the
>  specification of the JSON member, and failure to use one could
>  cause an implementer to assume the server is erroneously using a
>  name from this specification.  This allowance does not apply to
>  jCard [RFC7095] objects.  The full JSON name (the prefix plus the
>  underscore plus the meaningful name) SHOULD adhere to the
>  character and name limitations of the prefix registry described in
>  [RFC7480].  Failure to use these limitations could result in
>  slower adoption as these limitations have been observed to aid
>  some client programming models.

However, some RDAP extensions define only one JSON value and do
not prefix it with their RDAP extension identifier. Instead, these extensions use the
extension identifier as the JSON name for that JSON value.  That is,
the extension identifier is used "bare" and not appended with an
underscore character and subsequent names.

Consider the example in (#child_json_values). Using the bare extension identifier pattern,
that example could be written as depicted in Figure 2.

!---
    {
      "rdapConformance": [
        "rdap_level_0",
        "exampleExt"
      ],
      "objectClassName": "domain",
      "ldhName": "example.com",
      "remarks":
      [
        {
          "description":
          [
            "Query the database.",
            "JSON replaces the Whois.",
            "Structured data flows."
          ]
        }
      ],
      "exampleExt":
      {
        "firstInitial": "R",
        "lastName": "SomePerson"
      }
    }
!---
Figure 2: Example of a Bare Identifier.

While RFC 9083 [@!STD95] is specific to JSON, the use of a bare extension identifier also applies
to other identifiers of RDAP extensions (see RFC 7480 [@!STD95]), such as query parameters and object class names.
Identifiers of an RDAP extension which need a prefix to avoid name collision with identifiers
of other RDAP extensions or RDAP as specified in [@!STD95] are
referred to as namespaced identifiers.

Usage of a bare extension identifier conflicts with the guidance in Section 2.1 of RFC 9083 [@!STD95]
and the intended usage of extension identifiers specified in Section 6 of RFC 7480 [@!STD95].
Previously, extension authors have used this pattern when only one query path, JSON name,
and/or object class is being defined by an extension.

Implementation experience has shown that an extension using a bare identifier can be interoperable,
though more difficult to process and parse in some instances. Furthermore, prefixed identifiers
are clearly syntactically distinguishable from identifiers defined by the core RDAP specifications,
which provides more flexibility to implementers and helps with debugging and similar.
Due to these considerations, the bare extension identifier pattern MUST NOT be used for any namespaced identifier.

Implementers should be aware that some existing extensions use bare extension identifiers.

## Usage in Requests {#usage_in_requests}

### Usage in Paths {#usage_in_paths}

Section 5 of RFC 9082 [@!STD95] describes the use of extension identifiers in
formulating URLs for RDAP queries. The extension identifiers are
to be prepended to the path segments they use. For example, if an
extension uses the identifier "exampleExt", then the path segments used in
that extension are prepended with "exampleExt_".  If the "exampleExt"
extension defines paths "fizz" and "fazz", the URLs for this extension
would be like so:

    https://base.example/exampleExt_fizz
    https://base.example/exampleExt_fazz

While RFC 9082 [@!STD95] describes the extension identifier as a prepended
string to a path segment, it does not describe the usage of the
extension identifier as a path segment.

Extensions defining new URL paths MUST explicitly define the expected
responses for each new URL path. New URL paths may return existing
object classes or search results as defined in RFC 9083 [@!STD95] , object
classes or search results defined by the extension (see
(#object_classes_in_extensions) and (#search_results_in_extensions)), or object classes or search results from other extensions.

Additionally, RDAP extensions MUST NOT append a path segment to an
existing path segment as this practice increases the likelihood of collisions
with the queries defined by an extension (e.g., extension "example2" defining
"/domain/example2" or "/example1_fazz/example2").

### Usage in Query Parameters {#usage_in_query_parameters}

Although RFC 9082 [@!STD95] describes the use of URL query strings, it does
not define their use with extensions. RFC 7480 [@!STD95] instructs servers to
ignore unknown query parameters, where a query parameter is defined
as an explicitly named value in a query string. Therefore, the use
of query parameters, whether prefixed with an extension identifier or
not, is not specified by RFC 7480 and RFC 9082 [@!STD95].

Furthermore, [@!RFC3986] and [@!RFC9110] do not define the `name=value`
pair format of a query string. This is defined in [@!WHATWG].

However, there are several extensions that do specify query
parameters. This document updates RFC 9082 [@!STD95] by specifying the use
of query strings in extensions.

When an RDAP extension defines the use of query strings as a set
of query parameters, these parameters MUST follow the form for the form-urlencoded
media type as defined in [@!WHATWG]. The query
parameter names MUST be constructed in the same manner as URL path
segments (that is, extension identifier + '_' + parameter name).

See (#redirects_author) and (#referrals) for other guidance on the use of
query parameters, and see (#security_considerations) and
(#privacy_considerations) regarding constraints on the usage of query
parameters.

RDAP extensions MAY define other forms of URL query strings, but they
will be incompatible with RDAP extensions using query parameters and the
searches defined in RFC 9082 [@!STD95]. The reverse is also true:
RDAP extensions using query parameters will be incompatible with extensions
using other forms of URL query strings.

## Usage in Responses {#usage_in_responses}

### Basic Requirements {#usage_in_responses}

Section 2 of RFC 9083 [@!STD95] describes the use of extension identifiers in
the JSON returned by RDAP servers. Just as in URLs, the extension
identifier is prepended to JSON names to create a namespace so that
the JSON name from one extension will not collide with the JSON name
from another extension.

RFC 9083 [@!STD95] states:

{: quote}
> Clients of these JSON responses SHOULD ignore unrecognized JSON members in responses.

This document updates this guidance: clients MUST ignore unknown JSON names.

The example given in Section 2 of RFC 9083 [@!STD95], which incorrectly omits the "rdapConformance" array
and "objectClassName" string, is as follows:

!---
    {
     "handle": "ABC123",
     "lunarNIC_beforeOneSmallStep": "TRUE THAT!",
     "remarks":
     [
       {
         "description":
         [
           "She sells sea shells down by the sea shore.",
           "Originally written by Terry Sullivan."
         ]
       }
     ],
     "lunarNIC_harshMistressNotes":
     [
       "In space,",
       "nobody can hear you scream."
     ]
    }
!---
Figure: Example from RFC 9083.

In the example above, the extension identified by "lunarNIC" is prepended
to the member names of both a JSON string ("lunarNic_beforeOneSmallStep")
and a JSON array ("lunarNIC_harshMistressNotes").

As Section 4.1 of RFC 9083 [@!STD95] requires the use of the "rdapConformance"
data structure, and the "objectClassName" string is required of all
object class instances, a complete example based on the example from
RFC 9083 would be:

!---
    {
      "rdapConformance": [
        "rdap_level_0",
        "lunarNIC"
      ],
      "objectClassName": "domain",
      "handle": "ABC123",
      "ldhName": "example.com",
      "lunarNIC_beforeOneSmallStep": "TRUE THAT!",
      "remarks":
      [
        {
          "description":
          [
            "She sells sea shells down by the sea shore.",
            "Originally written by Terry Sullivan."
          ]
        }
      ],
      "lunarNIC_harshMistressNotes":
      [
        "In space,",
        "nobody can hear you scream."
      ]
    }
!---
Figure: Corrected Example from RFC 9083.

### Child JSON Values {#child_json_values}

Prefixing with the extension identifier is not required for children of
a prefixed JSON object defined by an RDAP extension.

The following example shows this use with a JSON object:

!---
    {
      "rdapConformance": [
        "rdap_level_0",
        "exampleExt"
      ],
      "objectClassName": "domain",
      "ldhName": "example.com",
      "remarks":
      [
        {
          "description":
          [
            "Query the database.",
            "JSON replaces the Whois.",
            "Structured data flows."
          ]
        }
      ],
      "exampleExt_author":
      {
        "firstInitial": "R",
        "lastName": "SomePerson"
      }
    }
!---
Figure: Usage of Child JSON Members.

In this example, the JSON name "exampleExt_author" will separate the JSON from other
extensions that may have an "author" structure. But the JSON contained
within "exampleExt_author" need not be prepended, as collision is
avoided by the use of "exampleExt_author".

### Object Classes in Extensions {#object_classes_in_extensions}

As described in RFC 9082 [@!STD95] and (#usage_in_requests), an extension may
define new paths in URLs.  If the extension describes the behavior of
an RDAP query using that path to return an instance of a new class of
RDAP object, the JSON names are not required to be prepended with the
extension identifier as described in (#child_json_values). However,
the extension MUST define the value for the "objectClassName" string
which is used by clients to evaluate the type of the response.  To
avoid collisions with object classes defined in other extensions, the
value for the "objectClassName" MUST be prepended with the extension
identifier, in the same way as for URL paths, query parameters, and
JSON names:

!---
    {
      "rdapConformance": [
        "rdap_level_0",
        "exampleExt"
      ],
      "objectClassName": "exampleExt_author",
      "author":
      {
        "firstInitial": "R",
        "lastName": "SomePerson"
      }
    }
!---
Figure: Example Object Class Name with Extension Identifier.

Extension authors are encouraged to use the "camel case" style described
in (#camel_casing).

Though "objectClassName" is a string and RFC 9083 [@!STD95] does
define one object class name with a space separator (i.e., "ip
network"), this document disallows further use of
a space character in object class names. Extensions MUST NOT define
object class names using the space character or any other character that
requires URL-encoding.

### Search Results in Extensions {#search_results_in_extensions}

As described in RFC 9082 [@!STD95] and (#usage_in_requests), an extension may define
new paths in URLs.  If the extension describes the behavior of an
RDAP query using the path to return an RDAP search result for a
new object class, the JSON name of the search result MUST be
prepended with the extension identifier to avoid collision with
search results defined in other extensions.

If the search result contains object class instances
defined by the extension, each instance MUST have an "objectClassName"
string as defined in (#object_classes_in_extensions).  For example:

!---
    {
      "rdapConformance": [
        "rdap_level_0",
        "exampleExt"
      ],
      "exampleExt_authorSearchResult": [
        {
          "objectClassName": "exampleExt_author",
          "author":
          {
            "firstInitial": "R",
            "lastName": "SomePerson"
          }
        },
        {
          "objectClassName": "exampleExt_author",
          "author":
          {
            "firstInitial": "J",
            "lastName": "SomePerson"
          }
        }
      ]
    }
!---
Figure: Example Search Result Name with Extension Identifier.

### rdapConformance Population

Section 4.1 of RFC 9083 [@!STD95] offers the following guidance on including
extension identifiers in the "rdapConformance" member of an RDAP
response:

{: quote}
> A response to a "help" request will include identifiers for all of
> the specifications supported by the server. A response to any
> other request will include only identifiers for the specifications
> used in the construction of the response.

A strict interpretation of this wording where "construction of the
response" refers only to the JSON structure would rule out the use of
profile extensions (see (#profiles)), which are in common use
in RDAP.  This document clarifies the guidance. For responses to queries
other than "/help", a response MUST include in the "rdapConformance"
array only those extension identifiers necessary for a client to
deserialize the JSON and understand the semantic meaning of the
content within the JSON, which includes profile extension identifiers (see (#profiles)).
Each extension identifier MUST be free from conflict with the other identifiers
with respect to their syntax and semantics.

Note that this document does not update the guidance from Section 4.1 of RFC 9083 [@!STD95]
regarding "/help" responses and the "rdapConformance" array.

### Camel Casing {#camel_casing}

The styling convention used in RFC 9083 [@!STD95] for JSON names is often
called "camel casing", in reference to the hump of a camel. In this
style, the first letter of every word, except the first word,
composing a name is capitalized.  This convention was adopted to
visually separate the namespace from the name, with an underscore
between them (e.g., "example_someData").  Extension authors are encouraged to use camel casing for JSON
names defined in extensions.

# Usage with HTTP

Extensions MUST NOT redefine the meaning of HTTP semantics.
Extensions MAY require the use of specific HTTP headers but
MUST NOT redefine their meanings.

Extensions MAY require the use of HTTP status codes not explicitly enumerated
in RFC 7480 [@!STD95]. However, extensions MUST NOT redefine the meaning of any HTTP
status codes in [@iana-http-status-codes].

Extensions MAY define new media type parameters for the "application/rdap+json" media
type. Extensions MUST NOT redefine the meaning of existing media type parameters.
Media type parameters MUST be prefixed with an extension identifier
(see (#syntax)).

RDAP extensions defining the use of new HTTP headers, HTTP status codes,
or media type parameters MUST have IETF consensus.

# Extension Implementer Considerations {#extension_implementer_considerations}

## Redirects {#redirects_implementer}

RFC 7480 [@!STD95] describes the use of redirects in RDAP. Redirects are
prominent in the discovery of authoritative RIR servers, as the
process outlined in RFC 9224 [@!STD95], which uses IANA allocations, does not
account for transfers of resources between RIRs.

Section 4.3 of RFC 7480 [@!STD95] instructs servers to ignore unknown query parameters, where
"unknown" generally means no defined implementation behavior. As it
relates to issuing URLs for redirects, servers MUST NOT blindly copy
query parameters from a request to a redirect URL as query parameters
may contain sensitive information, such as security credentials, not
relevant to the target server of the URL. Following the advice in
RFC 7480 [@!STD95], servers MUST only place query parameters in redirect URLs
when it is known by the origin server (the server issuing the
redirect) that the target server (the server referenced by the
redirect) can process the query parameter and is a proper target for
the contents of the query parameter.

## Referral and Redirect Loops {#referral_and_redirect_loops}

A redirect loop will occur if a server issues a redirect causing a client to follow
redirects back to a previous resource queried during the processing of the same query.
Clients MUST cancel any queries when a redirect loop is detected. Servers MUST NOT
issue responses that cause redirect loops.

The same is also true of referrals. Clients MUST cancel any query when a referral loop
is detected. Servers MUST NOT issue responses that cause referral loops.

## Interpretation of IANA Registry Values

RDAP clients SHOULD match values of "rdapConformance" array with the
values in [@iana-rdap-extensions-registry] using case-insensitive
matching to handle server implementations incorrectly using the wrong
case. Servers MUST use the registered values.

RDAP clients SHOULD match values in [@iana-rdap-json-values-registry]
using case-insensitive matching to handle scenarios in which servers
incorrectly use the wrong case. Servers MUST use the case of the registered values.

# Extension Author Considerations {#extension_author_considerations}

## Redirects {#redirects_author}

As it is unlikely that every server in a cross-authority, redirect
scenario will be upgraded to process every new extension, extensions
should not rely on query parameters alone to convey information about
a resource, as query parameters are not guaranteed to survive a
redirect.

This does not mean extensions are prohibited from using query
parameters, but rather that the use of query parameters must be
applied for the scenarios appropriate for the use of the extension.
Therefore, extensions MUST NOT rely on query parameters when the
extension is to be used in scenarios requiring clients to find
authoritative servers, or other scenarios using redirects among
servers of differing authorities.

Extensions MAY use query parameters in scenarios where the client has
a priori knowledge of the authoritative server to which queries are to
be sent and will be sending queries to that server directly.
Searches (Section 8 of RFC 9083 [@!STD95]) are an example scenario where a
client will be operating in this way.

In general, extension authors should be mindful of situations
requiring clients to directly handle redirects at the RDAP layer. Some
clients may not be utilizing HTTP libraries that provide such an
option, and some HTTP client libraries that do provide the option do
not provide it as a default behavior.

While HTTP does allow RDAP content to be returned in a redirect,
some clients will not have access to that content, in particular
browser-based clients.

Additionally, requiring clients
to handle redirects at the RDAP layer adds complexity to the client in
that additional logic must be implemented to handle redirect loops,
parameter deconfliction, and URL encoding. The guidance given in
Section 5.2 of RFC 7480 [@!STD95] exists to simplify clients, especially those
constructed with shell scripts and HTTP command-line utilities.

Where extensions specify redirects, especially among servers operated
by separate authorities, extensions MUST NOT create the conditions
in which those servers cause a redirect loop. See (#referral_and_redirect_loops).

## Referrals {#referrals}

It is common in the RDAP ecosystem to link from one RDAP resource to
another, such as can be found in domain registrations in gTLD DNRs.
These are typically conveyed in the link structure defined in
Section 4.2 of RFC 9083 [@!STD95] and use the "application/rdap+json" media
type. For example:

!---
    {
      "value": "https://regy.example/domain/foo.example",
      "rel": "related",
      "href": "https://regr.example/domain/foo.example",
      "type": "application/rdap+json"
    }
!---
Figure: Example of a Referral in a Link Object.

Extensions MUST explicitly define any required behavioral changes to
the processing of referrals.  If an extension does not make any
provision in this respect, clients MUST assume the information
provided by referrals requires no additional processing or
modification to use in the dereferencing of the referral.

Extensions MAY define referral processing behaviors of referrals
defined in other extensions or in RFC 9083 [@!STD95].

Servers MUST NOT use multiple extensions in a response with processing
requirements over the same referrals where clients would not
be able to process the referrals in a deterministic way.

Extensions MUST register new link relations in [@iana-link-relations] registry.
Designated expert reviewers of this registry may require the relationship name
be prepended with "rdap-".

When defining the usage of link relations, extensions MUST specify
the media types expected to be used with those link relations.

Where extensions specify referrals, especially among servers operated
by separate authorities, extensions MUST NOT create the conditions
in which those servers cause a referral loop. See (#referral_and_redirect_loops).

## Extensions Referencing Other Extensions {#extension_referencing}

As stated for profile extensions (see (#profiles)), extensions may rely on other extensions by stipulating
the usage of those other extensions.
Dependencies between extensions MUST be defined using a normative reference
in the dependent extension and MUST include an explicit description of the dependency.

For example, the extension "exampleExt1" may require the usage of structures defined
in "exampleExt2" instead of redefining new, equivalent structures:

!---
    {
      "rdapConformance": [
        "rdap_level_0",
        "exampleExt1",
        "exampleExt2"
      ],
      "objectClassName": "autnum",
      "startAutnum": 64496,
      "endAutnum": 64497,
      "exampleExt1_cones": [64498, 64499],
      "exampleExt2_adjacents": [64500, 64501]
    }
!---
Figure: Example of an Extension Using Another Extension.

## Extension Versioning {#versioning}

As stated in (#purpose), RDAP extension identifiers and RDAP
conformance strings are opaque, and
they possess no explicit version despite the fact that some extension
identifiers include trailing numbers. That is, RDAP extensions without
an explicitly-defined versioning scheme are opaquely versioned.

For example, "exampleExt1" may be the successor to "exampleExt0", but it
may also be an extension for a completely separate purpose. Only
consultation of the definition of "exampleExt1" will determine its
relationship with "exampleExt0". Additionally, "exampleExt99" may be the
predecessor to "exampleExt0".

The following terms are used to describe an
extension that takes the place of another:

 - A revision is an extension that succeeds another extension where
   both the successor and the predecessor use the same extension identifier.
 - A superseder is an extension that succeeds another extension where
   the successor uses an extension identifier different from the one used by the predecessor. 

Compatibility of revisions and superseders with their predecessors is
taken from the rules in RFC 7480,  RFC 9082, and RFC 9083 regarding
the recognition of protocol elements, where a protocol element is 
considered to be, but not limited to, JSON names, JSON values, query parameters, query paths, etc.
Some of these rules are explicit, such as ignoring unknown query parameters and
JSON names, while others are implicit to the operation of HTTP and JSON, such as
when a JSON name is specified to have a specific data type.

RDAP [@!STD95] does not have mechanisms
to enable a client to signal to a server the client's preferred extensions or versions of
extensions, structures describing meta-data of extensions, discovery mechanisms
requiring clients to obtain a priori knowledge of server capabilities, and other
facilities that might enhance the interaction of clients and servers with regard to
RDAP extensions. However, it is possible that future updates to RDAP,
definitions of Best Current Practices, and/or the specification of new capability-enhancing
RDAP extensions could add such features.

Because there is no relationship between an RDAP client and an RDAP
server, there is no way to absolutely determine if a breaking change will have no
impact on all clients. Therefore, breaking changes described in this document
concern only interoperability and not policy. Changes in policy may
result in breakage of interoperability. Such policy changes cannot be outright forbidden,
and the description of breaking changes and non-breaking changes in this document
serves to inform policy-makers of interoperability concerns. The decision to use
the methods described in the sections below and the transition practices for each
are a matter of policy and not defined in this document.

### Breaking Changes in Revisions {#breaking_changes_revisions}

A breaking change (also known as a backwards-incompatible change) occurs
when a modification in a revision causes clients conforming to the predecessor to
malfunction, experience degradation of functionality, or fail to
interoperate in some other manner.

Determining that a change is a breaking change will generally be trivial
when the change is syntactical, like with the deprecation of a member in a
response. It may be more difficult with non-syntactical elements, like referrals
(see (#referrals)). Extension authors should take care when determining whether a
change is a breaking change.

Another breaking change is to introduce a new object class where a client
previously expected another, such as:

 - A query using a path and/or query parameters
   (e.g., "/domain/foo.example" produces "example_domain" instead of "domain");
 - A referral (e.g., "related" produces "example_domain" instead of "domain");
 - Search results; and
 - Other JSON arrays and JSON members that may contain object classes.

Breaking changes may occur in requirements for processing of data in
protocol elements that appear in both a predecessor and a revision.
For example, a profile extension (see (#profiles)) may require domain names
always end with a dot ("."). Should its successor remove this requirement,
this could be considered a breaking change.

The following is a non-exhaustive list of other types of breaking changes:

 - Changing the data type of a protocol element (e.g., "hello": 1 to "hello": "world");
 - Changing the name of a protocol element;
 - Changing the interpreted or semantic meaning of a protocol element (e.g., "secure" changes from signed to encrypted);
 - Changing the inferences to be drawn from the absence of a protocol element (e.g., a default changes from true to false);
 - Expanding the expected range (e.g., 0 to 9 becomes 0 to 10) to
   be found in a protocol element in a response;
 - Contracting the expected range (e.g., 0 to 10 becomes 0 to 9) to
   be found in a protocol element in a request;
 - Expanding a set of values when that set is not defined in an IANA registry to
   be found in a protocol element in a response;
 - Contracting a set of values when that set is not defined in an IANA registry to
   be found in a protocol element in a request;
 - Removing a required protocol element from a response;
 - Changing a required protocol element in a response to optional; and
 - Requiring new protocol elements in a request.

### Non-breaking Changes in Revisions {#nonbreaking_changes}

The following are considered non-breaking changes between a revision and
its predecessor:

 - New referrals
 - New JSON members
 - New URL paths
 - New, optional query parameters
 - New link relations

The use of a new HTTP header (i.e., one previously not in-use with the predecessor),
may either be a breaking change or a non-breaking change, depending on the usage of
the header with underlying HTTP software and infrastructure.

### Considerations for Superseders

A superseder is indistinguishable from a new, unrelated
extension and is not backwards-compatible with its predecessor due to the rules of
RDAP namespaced identifiers (see (#syntax)).
Implementers of such changes should consider the following:

 - Whether a superseder can be provided alongside
   the predecessor, so that a service can simply
   support both during a transition period;
 - Whether some sort of client signaling should be supported, so that
   clients can opt for the predecessor or superseder of the extension in
   responses that they receive (see
   [@?I-D.ietf-regext-rdap-x-media-type] for an example of how this
   might work); and
 - Whether the extension itself should define how versioning is
   handled within the extension documentation (see [@?I-D.ietf-regext-rdap-versioning] for an example of how this might work).

If a predecessor and superseder can apply simultaneously to the same request or
response, their processing requirements MUST NOT conflict in a way that prevents
deterministic processing. Using the rules for RDAP namespaced identifiers
(see (#syntax)) will typically prevent identifier collisions. However, namespaces
do not prevent conflicts involving behavior or protocol elements outside those
namespaces, such as referral processing (see (#referrals)). The specification
defining the superseder MUST describe the methods for resolving such conflicts,
which may include the use of mechanisms described in other specifications.

Some strategies using the mechanisms already defined in RDAP are
described below. Other strategies may be feasible, including those
possible with updates to RDAP, definitions of Best Current
Practices, and/or the specification of new capability-enhancing RDAP
extensions.

#### Non-overlapping Superseders {#non_overlapping_superseders}

Should an extension author desire to create a successor extension,
one method is to create a superseder
that replicates some or all of the functionality of the predecessor.

Take for example this RDAP response for "example0":

!---
    {
      "rdapConformance": [
        "rdap_level_0",
        "example0"
      ],
      "objectClassName": "domain",
      "ldhName": "example.com",
      "example0_malwareReputationId": 1234
    }
!---
Figure: Example with "example0_malwareReputationId".

A superseder may define the same functionality with
equivalent structures:

!---
    {
      "rdapConformance": [
        "rdap_level_0",
        "example1"
      ],
      "objectClassName": "domain",
      "ldhName": "example.com",
      "example1_malwareReputationId": 1234,
      "example1_spamReputationId": 7890
    }
!---
Figure: Example Where "example1" Replicates "example0" and Adds New Members.

During a transition period, both extensions could be in use to have interoperability
with clients with processing logic specific to the superseder and clients with processing logic only specific
to the predecessor.

!---
    {
      "rdapConformance": [
        "rdap_level_0",
        "example0",
        "example1"
      ],
      "objectClassName": "domain",
      "ldhName": "example.com",
      "example0_malwareReputationId": 1234,
      "example1_malwareReputationId": 1234,
      "example1_spamReputationId": 7890
    }
!---
Figure: Example Where "example0" and "example1" Both Have "malwareReputationId".

A non-overlapping superseder may replicate all the functionality of the predecessor,
or it may replicate only parts of the predecessor. The specification for a superseder MUST
specify how clients are to process the protocol elements from a predecessor. It is RECOMMENDED
that the specifications for a superseder instruct clients to cease processing the predecessor
and treat it as if it were an unknown RDAP extension.

#### Overlapping Superseders {#overlapping_superseders}

If extension authors are concerned about the size of responses for
superseders using non-overlapping structures (see (#non_overlapping_superseders)),
they may overlap the functionality by requiring the use of the
previous extension. For example:

!---
    {
      "rdapConformance": [
        "rdap_level_0",
        "example0",
        "example1"
      ],
      "objectClassName": "domain",
      "ldhName": "example.com",
      "example0_malwareReputationId": 1234,
      "example1_spamReputationId": 7890
    }
!---
Figure: Example Where "example0" is Required and "example1" Adds a New Member.

And at some future time, another overlapping superseder such as "example9" may no longer
need the function provided by "example0" and may cease to reference it.

Note that because RDAP extension identifiers are opaque, an overlapping
superseder is indistinguishable from one extension referencing another
extension (see (#extension_referencing)).

### Evolving Extensions without Describing Changes

Because RDAP clients ignore unrecognized JSON names, and RDAP servers ignore unknown
query parameters, it is
possible to extend an RDAP extension by adding new JSON names or query parameters
within the same namespace of an existing RDAP extension without changing the
extension identifier (i.e., a revision) or using other signaling methods.

In this scenario, clients that are not updated to recognize the new elements
would simply ignore them. This is true for all non-breaking changes
(see (#nonbreaking_changes)).

However, when such changes are made, the extension MUST describe
mechanisms for the clients to recognize and properly process
such a changed response (e.g., by way of a
method like [@?I-D.ietf-regext-rdap-versioning]).

## Extension Specification Content

The primary purpose of an RDAP extension specification is to aid in
the implementation of RDAP clients. Extension authors should consider
the following content guidelines:

1. Examples of RDAP JSON should be generously given, especially in
areas of the specification which may be complex or difficult to describe
with prose.
2. Normative references, i.e., references to materials that are
required for the interoperability of the extension, MUST be stable
and non-changing and MUST NOT be denoted as a "work in progress"
or similar description.
3. Extension specifications MUST NOT define request and response
exchanges over an unencrypted HTTP connection. Extensions
should also be compliant with the security considerations of RFC 7481.
4. Extension specifications MUST NOT forbid the use of RDAP services over IPv6.
5. The use of the various RDAP extension points, as described in (#summary_of_updates),
should be clearly delineated.

Extension specifications should also consider if [@!RFC9839, section 2.2] is
applicable to the JSON data conveyed by the extension.

When generically describing interactions with other extensions, specifications
may use extension identifiers beginning with "example".

## Extension Definitions

Extensions must be documented in an RFC or in some other permanent, stable, and
readily available reference, in sufficient detail that
interoperability between independent implementations is possible.

Though RDAP gives each extension its own namespace, the definition of
an extension may reuse definitions found in the base RDAP
specification or in any other registered extension.

RFC 9083 notes that the extension identifiers provide a "hint" to
the client as to how to interpret the response. This wording does not
intentionally restrict the extension to defining only JSON values
within the extension's namespace.  Therefore, an extension may define
the use of its own JSON values together with the use of JSON values
from other extensions or RDAP specifications. As with [@icann-profile] and [@nro-profile] extensions, the extension may 
simply signal policy applied to previously defined RDAP structures
(see (#profiles)).

# Existing Extension Registrations {#existing_extension_registrations}

The following extensions have been registered with IANA, but do not
comply with the requirements set out in the base specifications, as
clarified by this document:

 - Extension identifier: fred
    - RDAP conformance value: fred\_version\_0
    - Field/path prefix: fred

 - Extension identifier: artRecord
    - RDAP conformance value: artRecord\_level\_0
    - Field/path prefix: artRecord

 - Extension identifier: platformNS
    - RDAP conformance value: platformNS\_level\_0
    - Field/path prefix: platformNS

 - Extension identifier: regType
    - RDAP conformance value: regType\_level\_0
    - Field/path prefix: regType

Client authors should be aware that responses that make use of these
extensions may require special handling on the part of the client.
Also, while these extensions will be retained in the registry, future
extensions that are similarly non-compliant will not be registered.

# IANA Considerations {#iana_considerations}

## RDAP Extensions Registry {#rdap_extensions_registry}

RFC 7480 [@!STD95] defines the "RDAP Extensions" registry [@iana-rdap-extensions-registry].
This document does not change the purpose of this registry but does
update the structure and procedures to be used by its designated experts.

### Deprecation Date

IANA is instructed to add a new "Deprecation Date" column to the "RDAP Extensions" registry.
The "Deprecation Date" field should use the full-date ABNF rule specified in [@!RFC3339].
The "Deprecation Date" field of a registration must be empty unless IANA is given a date to
place in the field for that registration entry. A registrant, as denoted by the contact field of the registry,
may request of IANA to deprecate their RDAP extension.
The IESG may request of the IANA to deprecate any RDAP extension in the registry.

IANA is requested to record the RDAP extensions "icann_rdap_response_profile_0" and
"icann_rdap_technical_implementation_guide_0", currently marked as obsolete,
with the deprecation date of 2025-08-21.

This document requests IANA to update the reference of the "RDAP Extensions" registry
to also list this document as an additional reference.

### Registration Procedures

Extension authors are encouraged, but not required, to seek for an informal review
of their extension by sending a request for review to regext@ietf.org or its
successor.

The registration template of the "RDAP Extensions" registry [@iana-rdap-extensions-registry] can be found in Section 8.1 of RFC 7480 [@!STD95]; it is unchanged by this document.
It is requested of the IANA that all registration requests from both IETF and non-IETF origins be copied to regext@ietf.org
or its successor.

Extensions must be documented in a stable, non-changing, and
readily available reference, in sufficient detail that
interoperability between independent implementations is possible,
and must not be denoted as a "work in progress" or similar descriptions.

### Expert Review

The "RDAP Extensions" registry [@iana-rdap-extensions-registry] should have as a minimum three designated experts
and ideally four or five, with one expert designated
as the "primary" expert and given the additional role of coordinating
expert reviews.  A designated expert assigned to
the review of an RDAP extension registration request must have another designated expert
double-check the registration request.

Designated expert have to use the following criteria for extensions
defined in this document and [@!STD95].
The following is a non-exhaustive checklist:

1. Does the extension define an extension identifier following the naming
conventions described in (#syntax) and (#camel_casing)?
2. If the extension defines new queries, does it clearly describe the
expected results of each new query?
3. Does the extension follow the JSON naming requirements as described in (#usage_in_responses)?
4. If the extension is a newer version of an older extension, does
the extension specification clearly describe if it is backwards-compatible
(see (#versioning))?
5. If the extension registers new values in an IANA registry used by RDAP,
does it describe how a client is to use those values?
6. If the extension is a new registration, is it a case-variant of an
existing registration (see (#syntax))?

As noted in (#syntax):

* Any new registration that is a case-variant of an existing registration must be rejected.
* Any registration containing the word "ietf" must have IETF consensus.
* Registrations must not start with "example".
* Registrations must not start with "draft".

As designated experts are considered to be RDAP experts,
they are also expected to use their good technical judgement when evaluating requests.

The designated experts must use the existing regext mailing list (regext@ietf.org) or its
successor for public discussion of registration requests. Issues discovered during the evaluation must be shared with, and can be corrected by, the
registrant until the designated experts explicitly decide to accept
or reject the registration request.

## RDAP JSON Values Registry {#rdap_json_values_registry}

Section 10.2 of RFC 9083 [@!STD95] created the "RDAP JSON Values" registry [@iana-rdap-json-values-registry].
This registry contains values to be used in the JSON values of RDAP responses.

### Registration Procedures

Registrations into this registry may occur in IETF-defined RDAP extensions
or via requests to the IANA. Authors of RDAP extensions not defined by the
IETF may register values in this registry via requests to the IANA. IANA
is requested to send a copy of all requests to
regext@ietf.org or its successor (i.e., requests from both IETF and non-IETF origins).

This document does not change the "RDAP JSON Values" registry [@iana-rdap-json-values-registry] nor its purpose.
However, this document updates the procedures for registrations and the
processes to be used by its designated experts.

In addition to the registration of values, RDAP extensions defined by
the IETF and other IETF specifications may define additional value
types (the "type" field).  These specifications must describe the
specific JSON field to be used for each new value type.

Section 10.2 of RFC 9083 [@!STD95] defines the criteria for the values. Of these, criteria two
states:

{: quote}
> Values must be strings. They should be multiple words separated by single
> space characters. Every character should be lowercased. If possible, every
> word should be given in English and each character should be US-ASCII.

All registrations should meet these requirements. However, there may be scenarios
in which it is more appropriate for the values to follow other
requirements such as for values also used in other documents.
In such cases, the registration must include the justification when these
requirements are not followed.

Registrations must not contain problematic code points as defined in [@!RFC9839, section 2.2].

Registrations containing the word "ietf" must have IETF consensus.

Registrations must not start with "example" because these JSON values
are reserved for use as examples in documentation.

In all cases, it should be understood that additional registrations of RDAP JSON values occurring
after the specification of the value's type in the registry may not be
recognized by clients, and therefore either ignored or passed on to users
without processing.

### Expert Review

Designated experts must reject any registration that is a duplicate
of an existing registration where a duplicate is defined as having
the same type and value, and all registrations are to be
considered case-insensitive. That is, any new registration with a value
that is a case-variant of an existing registration value must be rejected.

Definitions of new types (see above) may additionally constrain the
format of values for those new types beyond the specification of this
document and RFC 9083.  Definition of new types requires IETF consensus.

[@iana-rdap-json-values-registry] should have as a minimum three designated experts
and ideally four or five, with one expert designated as the "primary"
expert and given the additional role of coordinating expert reviews.
A designated expert assigned to the review of an RDAP
JSON values registration must have another designated expert double-check the
submitted registration.

Designated experts have to use the criteria defined in Section 10.2 of RFC 9083 [@!STD95].

As  designated experts are considered to be RDAP experts,
they are also expected to use their good technical judgement when evaluating requests.

Issues discovered during the evaluation must be shared with, and can be corrected by, the
registrant until the designated experts explicitly decide to accept
or reject the registration request.

# Security Considerations {#security_considerations}

(#usage_in_query_parameters) describes the usage of query parameters and (#redirects_author) describes
the restrictions extensions must follow to use them.
Section 4.3 of RFC 7480 [@!STD95] instructs servers to ignore
unknown query parameters. As it relates to issuing URLs for redirects, servers
MUST NOT blindly copy query parameters from a request to a redirect URL as
query parameters may contain sensitive information, such as security credentials
or tracking information, not relevant to the target server of the URL. Following the advice in RFC 7480 [@!STD95],
servers MUST only place query parameters in redirect URLs when it is known
by the origin server (the server issuing the redirect) that the target server
(the server referenced by the redirect) can process the query parameter and the
contents of the query parameter are appropriate to be received by the target.

# Privacy Considerations {#privacy_considerations}

(#usage_in_query_parameters) describes the usage of query parameters
and (#redirects_author) describes the restrictions extensions must follow to
use them. As query parameters have been known to be used to subvert
the privacy preferences of users in HTTP-based protocols, servers MUST
NOT blindly copy query parameters from a request to a redirect URL as
described in (#security_considerations) and extensions MUST follow the
constraints of query parameter usage as defined in (#redirects_author).

# Acknowledgments

The following individuals have provided feedback and contributions to the
content and direction of this document: James Gould, Scott Hollenbeck,
Ties de Kock, Pawel Kowalik, Kaveh Ranjbar, Daniel Keathley, Mario Loffredo,
Gavin Brown, and Sue Hares.

{backmatter}

<reference anchor='icann-profile' target='https://www.icann.org/gtld-rdap-profile'>
    <front>
        <title>gTLD RDAP Profile</title>
        <author>
            <organization>ICANN</organization>
        </author>
        <date year='2024'/>
    </front>
</reference>

<reference anchor='nro-profile' target='https://bitbucket.org/nroecg/nro-rdap-profile/raw/v1/nro-rdap-profile.txt'>
    <front>
        <title>NRO RDAP Profile</title>
        <author>
            <organization>NRO</organization>
        </author>
        <date year='2021'/>
    </front>
</reference>

<reference anchor='iana-link-relations' target='https://www.iana.org/assignments/link-relations/link-relations.xhtml'>
    <front>
        <title>Link Relations</title>
        <author>
            <organization>IANA</organization>
        </author>
    </front>
</reference>

<reference anchor='iana-rdap-extensions-registry' target='https://www.iana.org/assignments/rdap-extensions/rdap-extensions.xhtml'>
    <front>
        <title>RDAP Extensions</title>
        <author>
            <organization>IANA</organization>
        </author>
    </front>
</reference>

<reference anchor='iana-rdap-json-values-registry' target='https://www.iana.org/assignments/rdap-json-values/rdap-json-values.xhtml'>
    <front>
        <title>RDAP JSON Values</title>
        <author>
            <organization>IANA</organization>
        </author>
    </front>
</reference>

<reference anchor='iana-http-status-codes' target='https://www.iana.org/assignments/http-status-codes/http-status-codes.xhtml'>
    <front>
        <title>Hypertext Transfer Protocol (HTTP) Status Code Registry</title>
        <author>
            <organization>IANA</organization>
        </author>
    </front>
</reference>

<reference anchor='WHATWG' target='https://url.spec.whatwg.org/commit-snapshots/4f461b81a748443b235840599cea6290df40329a'>
    <front>
        <title>WHATWG Living Standard, https://url.spec.whatwg.org/</title>
        <author>
            <organization>WHATWG</organization>
        </author>
    </front>
</reference>
