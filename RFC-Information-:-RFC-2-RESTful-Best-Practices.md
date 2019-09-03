1.  [RFC Information](index.html)

<span id="title-text"> RFC Information : RFC-2 RESTful Best Practices </span>
=============================================================================

Created by <span class="author"> Andres March</span>, last modified on
Apr 09, 2019

<span
class="aui-icon aui-icon-small aui-iconfont-error confluence-information-macro-icon"></span>

**Thanks for reading!**

We really appreciate your feedback! [We've set up a page just for
comments](https://cimpress-support.atlassian.net/wiki/spaces/RFC/pages/260079849/RFC-2+Comments) on
the overall draft that should let us more easily record them and get
input.

You can also put comments on the individual section pages, or this
document. Confluence also supports in-line comments, but we've found
those to be difficult to use to facilitate conversations and feedback -
feel free to use them if you want to point out something specific, but
be aware that Confluence sometimes loses those comments when the text
around or under them changes so we'd advise you to use [the comments
page](https://cimpress-support.atlassian.net/wiki/spaces/RFC/pages/260079849/RFC-2+Comments)
to keep things simple.

You can
also email <a href="mailto:rfc-cimpress-2-feedback@cimpress.com" class="external-link">rfc-cimpress-2-feedback@cimpress.com</a> or
stop by
<a href="https://cimpress.slack.com/messages/CDCFAF05B/" class="external-link">#rfc-cimpress-2</a>.

  

We're tracking items for detailed discussion by the working group (and
CT developers) in
a <a href="https://cimpress-support.atlassian.net/secure/RapidBoard.jspa?rapidView=95&amp;projectKey=RFC2&amp;selectedIssue=RFC2-19" class="external-link">Jira project</a>.
Please feel free to browse and comment there as well.

<span
class="aui-icon aui-icon-small aui-iconfont-info confluence-information-macro-icon"></span>

If you'd like a PDF version of this document to print or read, you can
[download it here](attachments/260014233/329128914.pdf).

Abstract
========

Status

<span
class="aui-icon aui-icon-small aui-iconfont-info confluence-information-macro-icon"></span>

This document is in <span
class="status-macro aui-lozenge aui-lozenge-current">OPEN
REVIEW</span> status. Please contact the [API Standards Working
Group](https://cimpress-support.atlassian.net/wiki/spaces/RFC/pages/177831952/API+Standards+Working+Group) by
emailing
<a href="mailto:rfc-cimpress-2-feedback@cimpress.com" class="external-link">rfc-cimpress-2-feedback@cimpress.com</a> or
stopping by
<a href="https://cimpress.slack.com/messages/CDCFAF05B/" class="external-link">#rfc-cimpress-2</a>
if you have comments or questions.

**Version draft-0.3**

This document recommends best practices for development of REST APIs at
Cimpress. Our goals in offering these best practices are:

-   To build an API platform that is easy for our customers to use —
    recognizing that our customers come first.
-   To foster consistency among independently developed APIs —
    recognizing that our platform is built by many different squads with
    different backgrounds and technology stacks.
-   To help avoid common maintainability and compatibility pitfalls —
    recognizing that our customers should expect long term stability of
    our services and their interfaces.

Scope
=====

All RESTful JSON APIs developed by Cimpress Technology and exposed to
businesses outside of the Cimpress Technology Organization.

All RESTful JSON APIs developed by Cimpress-owned businesses and exposed
to businesses as part of Cimpress Technology managed software products
(such as ABC or MCP).

APIs that are required to comply or match 3rd party API specifications
are exempt from these requirements.

Context
=======

**Why are we doing this?**

-   Our interfaces to customers are not consistent between teams or
    business domains, and that means they are not easy to use. Customers
    like things that are easy to use.
-   Our customer base will continue to grow.
-   We aspire to take our APIs public and charge for them. People won't
    pay for things that aren't easy to use or consistent. 
-   Designing an API is hard, and we've all messed it up. A set of best
    practices will increase shared knowledge around the subject.

**Why is this important?**

-   Our platform is maturing, and ease of use is becoming a bigger
    barrier to adoption. We believe by having base levels of consistency
    across our interfaces, we're able to improve usability and increase
    adoption.
-   Consistency is important for perception. Even if our software is
    great and solves exactly the needs our business needs solved, if the
    interfaces are inconsistent or hard to use the very developers
    charged with developing against it will message that it's difficult
    to use. While we can't remove that pain entirely, increasing
    consistency and providing common patterns will lessen the adoption
    costs.

**Why should I listen?**

-   Customers desire consistency to drive business value. Driving
    business value for our customers is more important than any
    particular design choice in an API.
-   Designing good APIs is hard. We want to provide direction for the
    average developer, and a yardstick to measure against. Designing
    good APIs also takes a lot of time, and debating the finer points of
    RESTful design tradeoffs is time not spent actually implementing
    what our customers need from us. Our desire is to focus the time
    spent on API design around how to model specific domains and
    business concepts.
-   When crafting this document we made no judgement of styles, or base
    our decisions off existing APIs. We believe these patterns are
    generally applicable and appropriate to all REST APIs, and have
    tried to justify our reasoning. The drafters of the document often
    specifically made choices they didn't like at a personal level, but
    would agree it was right for Cimpress as a whole.

**Why did you chose *X* over *Y* when Z/Fielding/HATEOS/W3C/Bill Gates
says...?**

-   We've specifically chosen to be pragmatists given our experience
    with many of our customers. <span style="color: rgb(23,43,77);">Mass
    customization</span> businesses are generally not technology
    organizations, and we have tried to keep that in mind by adopting
    simple and pragmatic choices. In some cases, complexity is required
    to solve a particular problem, but we always should strive to chose
    the most pragmatic choice for our customers. Where we've chosen a
    more complex option, we've typically done it to help avoid common
    maintainability or compatibility concerns. 

**Why an RFC? How should I use this document? How will this be
enforced?**

-   This document should be considered a list of best practices that
    developers can consult.
-   We want to provide [example
    APIs](https://cimpress-support.atlassian.net/wiki/spaces/RFC/pages/260605352/RFC-2+Examples).
-   We want to consult with teams and provide them specific guidance on
    how to make their APIs conform.
-   We would like to provide a swagger validator in the developer portal
    to help validate elements of this RFC, and let you issue a "grade"
    for your API. 

Timeline
========

All existing REST API versions that are exposed externally in the portal
as of the ratification date are grandfathered in and do not have to
comply with these requirements. Changes to those APIs are expected to be
consistent within the existing API. At this time, there is no plan or
timeline to require existing interfaces to change.

3 months after ratification of this RFC, any new REST APIs being exposed
outside of Cimpress Technology **MUST** follow these best practices.
This includes but is not limited to:

-   All future versions of existing REST APIs
-   All new roots within existing APIs endpoints
-   All new REST APIs created

  

Contents
========

### [1 Terminology](1-Terminology_259981486.html)

### [2 API Versioning](2-API-Versioning_260112520.html)

### [3 JSON Conventions](3-JSON-Conventions_260047013.html)

### [4 Resource Names and Locations](4-Resource-Names-and-Locations_259850345.html)

### [5 Resource Relationships](5-Resource-Relationships_259817573.html)

### [6 Resource Operations](6-Resource-Operations_260112524.html)

### [7 Asynchronous Requests](7-Asynchronous-Requests_260374689.html)

### [8 Error Responses](8-Error-Responses_260047024.html)

### [9 Response Status Codes](9-Response-Status-Codes_260112534.html)

### [10 Headers](10-Headers_259981498.html)

### [RFC-2 Changelog](RFC-2-Changelog_296812649.html)

### [Archive](https://cimpress-support.atlassian.net/wiki/spaces/RFC/pages/259981507/Archive)

Authors
=======

[API Standards Working
Group](https://cimpress-support.atlassian.net/wiki/spaces/RFC/pages/177831952/API+Standards+Working+Group)  
  

| Author                                                       | Approved                                                                                   |
|--------------------------------------------------------------|--------------------------------------------------------------------------------------------|
| Andres March                                                 | <img src="assets/images/icons/emoticons/check.png" alt="(tick)" class="emoticon emoticon-tick" /> |
| Ben Masters                                                  | <img src="assets/images/icons/emoticons/check.png" alt="(tick)" class="emoticon emoticon-tick" /> |
| Christian Roy                                                | <img src="assets/images/icons/emoticons/check.png" alt="(tick)" class="emoticon emoticon-tick" /> |
| Warren Parad                                                 | <img src="assets/images/icons/emoticons/check.png" alt="(tick)" class="emoticon emoticon-tick" /> |
| David Greenberg                                              | <img src="assets/images/icons/emoticons/check.png" alt="(tick)" class="emoticon emoticon-tick" /> |
| Andreea Bancila                                              | <img src="assets/images/icons/emoticons/check.png" alt="(tick)" class="emoticon emoticon-tick" /> |
| Zachary Marois                                               | <img src="assets/images/icons/emoticons/check.png" alt="(tick)" class="emoticon emoticon-tick" /> |
| Dan Rosen                                                    | <img src="assets/images/icons/emoticons/check.png" alt="(tick)" class="emoticon emoticon-tick" /> |
| Chris Wise                                                   | <img src="assets/images/icons/emoticons/check.png" alt="(tick)" class="emoticon emoticon-tick" /> |
| <span style="color: rgb(51,51,51);">Shekhar Sivaraman</span> | <img src="assets/images/icons/emoticons/check.png" alt="(tick)" class="emoticon emoticon-tick" /> |
| Brandon McGlynn                                              | <img src="assets/images/icons/emoticons/check.png" alt="(tick)" class="emoticon emoticon-tick" /> |

References
==========

-   The
    <a href="https://docs.commercetools.com/http-api.html" class="external-link">commercetools API documentation</a>
    is a great example of a well-documented set of APIs that follows
    RESTful practices where possible but also has pragmatic views on
    things that are difficult in REST.
-   The
    <a href="https://cloud.google.com/apis/design/" class="external-link">Google Cloud API Design Guide</a>
    provided inspiration for parts of this document.
-   The
    <a href="https://stripe.com/docs/api" class="external-link">stripe API</a>
    is very consistent and has some great thoughts around how to support
    common features across a varied domain, but has some quirks that
    complicate it's use (Expansion, Idempotency, Versioning). 
-   Apigee's
    <a href="https://pages.apigee.com/rs/apigee/images/api-design-ebook-2012-03.pdf" class="external-link">API Design book</a>
    has some good background on API designs, though it is a bit dated.
-   <a href="https://tools.ietf.org/html/rfc7231" class="external-link">RFC-7231</a>
    provides some clarity around how RESTful APIs should work with HTTP.

Attachments:
------------

<img src="assets/images/icons/bullet_blue.gif" width="8" height="8" />
[image2018-6-14\_14-35-21.png](attachments/260014233/259817568.png)
(image/png)  
<img src="assets/images/icons/bullet_blue.gif" width="8" height="8" /> [RFC-2
on 2018-10-17.pdf](attachments/260014233/266240218.pdf)
(application/pdf)  
<img src="assets/images/icons/bullet_blue.gif" width="8" height="8" /> [RFC-2
draft v1.2 2019-02-12.pdf](attachments/260014233/329128914.pdf)
(application/pdf)  

Document generated by Confluence on Jul 02, 2019 08:52

[Atlassian](http://www.atlassian.com/)
