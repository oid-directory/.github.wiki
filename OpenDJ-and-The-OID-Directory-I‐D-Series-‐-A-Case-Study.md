# OpenDJ and The OID Directory I-D Series - A Case Study

  - Author: Jesse Coretta [<sup>[EMAIL]</sup>](mailto:jesse.coretta@icloud.com)
  - Date: September 9, 2024

## Introduction

This study covers the highlights of an implementation of the EXPERIMENTAL OID Directory I-D series using **OpenDJ** -- an open source Java-based LDAPv3 compliant directory service. [<sup>[SITE]</sup>](https://www.openidentityplatform.org/opendj)<sup>, </sup>[<sup>[REPO]</sup>](https://github.com/OpenIdentityPlatform/OpenDJ)

  - [Disclaimers](#Disclaimers)
    - [Unapproved Internet-Draft](#Unapproved-Internet-Draft)
    - [Not an Endorsement](#Not-an-Endorsement)
  - [About this study](#About-this-study)
    - [Target Audience](#Target-Audience)
    - [Scope](#Scope)
    - [Why OpenDJ?](#Why-OpenDJ?)
    - [Methodology](#Methodology)
      - [Data Collection](#Data-Collection)
      - [Environment and Tools](#Environment-and-Tools)
  - [Implementation](#Implementation)
    - [Installation](#Installation)
    - [Schema Generation and Updates](#Schema-Generation-and-Updates)
    - [Root DSE amendments](#Root-DSE-amendments)
    - [Indices](#Indices)
    - [Content Load](#Content-Load)
      - [Registrations](#Registrations)
      - [Registrants](#Registrants)
  - [Post-implementation challenges](#Post-implementation-challenges)
    - [DN Complexity](#DN-Complexity)
    - [Navigation](#Navigation)
    - [Content Efficiency](#Content-Efficiency)
    - [Performance](#Performance)
  - [Results](#Results)
  - [Bug Reports](#Bug-Reports)
  - [Special Thanks](#Special-Thanks)
  - [Literature](#Literature)

## Disclaimers

### Unapproved Internet-Draft

As stated throughout all materials related the series ad nauseam, the concepts described and demonstrated here are for EXPERIMENTAL and TESTING use only. The OID Directory I-D series is not yet approved by any formal body, nor should it be used in any mission-critical capacity at this time.

Absolutely NO WARRANTY is implied.

### Not an Endorsement

This study is not an endorsement of OpenDJ, nor its parent company "3A Systems, LLC.", in any way.

### Inquiries

If you have questions, comments, concerns, etc., please contact the [author directly](mailto:jesse.coretta@icloud.com).

## About this study

### Target audience

This document is written in a sort of "directory professional shorthand", thus it is intended for those individuals with a decent understanding of the bulk of the aforementioned [literature](#Literature) **and** are comfortable with recent versions of OpenDJ.

Specifically, seasoned directory professionals of varying strata -- such as product developers, subject matter experts, architects, system administrators and operators -- are considered ideal audience members. Additionally, individuals who have, at some point, had to maintain and/or navigate large OID registration sets (by any means) are also applicable.

To prevent this study from becoming prohibitively long, basic minutia such as procedures for installing Java, managing OpenDJ indices, coping with SELinux, etc., are not covered, nor is the subject of directory services approached in an "ABC" or "ELI5" context.

### Scope

The scope of this study is as follows:

  - Basic overview of DSA and DIB setup
  - Engagement and description of select server-side features deemed critical
  - Creation, maintenance and interrogation of relevant RA DIT content
  - Overview of challenges, pain-points and the means for their mitigation

Given a finished implementation, the following secondary objectives will be possible:

  - Allow for proof (or disproof!) of concept and general viability with regards to potential real-life implementations of the proposed standard
  - Allow for design flaws or perceived shortcomings within the proposed standard to be more easily fleshed-out than by virtue of theory alone
  - To _**simply get the point of the proposed standard**_ across to LDAP professionals who don't necessarily want to read 130+ pages of an extremely dry technical document series related to esoteric subject matters

While this document can aid those with a cursory interest in "the nuances of OID maintenance" (perhaps limited to private allocations only), it caters more to large and potentially public implementations simply because those scenarios will be far more likely to expose flaws (or at least shortcomings) in the overall philosophy of the series. Only with the approval of such institutions and organizations can this I-D series ever come to fruition.

It is also worth mentioning that large scale registries of this form have _always_ represented the _primary intended use case_ of the I-D series. [<sup>[RADIR § 1.4]</sup>](https://datatracker.ietf.org/doc/html/draft-coretta-oiddir-roadmap#section-1.4)

### Methodology

#### Data collection

Data samples related to this study are derived from numerous sources. Among them:

  - ITU-T Rec. X.660 [<sup>[DOC]</sup>](https://www.itu.int/rec/T-REC-X.660)
  - IANA SMI-Registry [<sup>[SITE]</sup>](https://www.iana.org/assignments/smi-numbers/smi-numbers.xhtml)
  - OID-Info [<sup>[SITE]</sup>](https://oid-info.com/)
  - Alvestrand [<sup>[SITE]</sup>](https://www.alvestrand.no/objectid/)
  - The OID Directory I-D series [<sup>[SITE]</sup>](https://oid.directory)<sup>, </sup>[<sup>[RADIR § 1.6]</sup>](https://datatracker.ietf.org/doc/html/draft-coretta-oiddir-roadmap#section-1.6)<sup>, </sup>[<sup>[RASCHEMA § 2]</sup>](https://datatracker.ietf.org/doc/html/draft-coretta-oiddir-schema#section-2)<sup>, </sup>[<sup>[RADIT § 3]</sup>](https://datatracker.ietf.org/doc/html/draft-coretta-oiddir-radit#section-3)

The collected samples comprise the overall (example) "RA DIT" structure, from root contexts to various leaf registrations. Note that only public registrations of a particularly well-known nature, and registrations derived from the I-D series itself, were chosen. No private, proprietary or privileged registration content is included.

These files can be accessed through their respective <sup>[TYPE]</sup> links throughout this study, and will be used as a starting point for DIT content assembly. Some assembly is required.

#### Environment and tools

The environment for this study is as follows:

  - Native Linux OS (Ubuntu 22, AMD64, no virtualization)
  - Hardware: Dell Inspiron 3511 (i5-1135G7, 32GB DDR4 RAM)

OpenDJ (`>=v4.8.1`) is installed within `/opt/opendj`, which is its default install root. Beyond the tools included with OpenDJ, such as `/opt/opendj/bin/control-panel` and the included `ldap<X>` binaries, additional tools leveraged in this case study are as follows:

  - [`oiddir-schema-extract.py`](https://github.com/oid-directory/util/blob/main/schema/oiddir-schema-extract.py)
  - OpenLDAP's `ldap-utils` package for CLI DUA interaction (due to popularity, and for compatibility checks)
  - Apache's "Directory Studio" application for GUI DUA (secondary) interaction
  - `vim` for configuration edits and manual creation of new text-based files

This study assumes that either or both of the above directory clients have been installed on a system from which LDAP operations, such as Search, Modify, Add, et al, are to be conducted.

Additionally, it is assumed the system on which the `99-oiddir.ldif` file is _generated_ (not necessarily _used_) already has an active `python3` installation available, which is required by the  [`oiddir-schema-extract.py`](https://github.com/oid-directory/util/blob/main/schema/oiddir-schema-extract.py) utility.

## Implementation

### Installation

OpenDJ installation was completed using a download of the desired release [<sup>[RELEASES]</sup>](https://github.com/OpenIdentityPlatform/OpenDJ/releases) (`.deb`) followed by:

```
$ sudo dpkg -i <deb file>
```

Next, an non-interactive text setup process was triggered.

```
$ sudo /opt/opendj/setup --cli \
          --backendType je \
          --baseDN o=rA \
          --ldapPort 389 \
          --adminConnectorPort 4444 \
          --rootUserDN cn=Registration\ Authority \
          --rootUserPassword secret \
          --doNotStart \
          --no-prompt \
          --noPropertiesFile
```

> [!NOTE]
> Root privileges may not necessarily be required.
> 
> If the `--ldapPort` value is not privileged (>1023), **and** the OpenDJ install root does not require root privileges for reading and writing files, the setup process can likely omit use of privilege escalation altogether.
> 
> Adjust the `setup` command as needed, but plan your changes carefully and consistently.

For a fresh install, the above command should trigger the creation of several files and directories below `/opt/opendj`, namely the `config` directory.  This directory is particularly important, as it contains the `config.ldif` file and a `schema` subdirectory in which we will deposit the schema definitions set forth through the I-D series.

Though the above `setup` process was instructed not to initialize the service upon completion, it may be wise to check if it is running and stop the service if needed.

```
$ ps -ef | grep opendj
$ sudo /opt/opendj/bin/stop-ds
```

For an implementation that is to exist separately but _in parallel to_ one or more other DITs on the same DSA, it is recommended one simply create a new **backend** instead, and scope their ministrations to that context accordingly, for instance:

```
sudo /opt/opendj/bin/dsconfig \
    create-backend \
    -D "cn=Registration Authority" \
    -w secret \
    --backend-name=rA \
    -t je \
    --set=base-dn:o=rA \
    --set=enabled:true \
    --no-prompt \
    --trustAll
```

However, for safety reasons, it is strongly recommended that this study be tested separately, and NOT using production resources of any kind.

### Schema Generation and Updates

To use the `oiddir-schema-extract.py` [<sup>[UTIL]</sup>](https://github.com/oid-directory/util/blob/main/schema/oiddir-schema-extract.py) python script, a copy of the most recent revision of the schema specifications [<sup>[RASCHEMA]</sup>](https://datatracker.ietf.org/doc/html/draft-coretta-oiddir-schema) is required.

The script operates by way of applying a regular expression statement to the text form of the document. The result is a clean extraction of the needed definitions from the appropriate sections [<sup>[RASCHEMA § 2.3]</sup>](https://datatracker.ietf.org/doc/html/draft-coretta-oiddir-schema#section-2.3)<sup>, </sup>[<sup>[§ 2.5]</sup>](https://datatracker.ietf.org/doc/html/draft-coretta-oiddir-schema#section-2.5)<sup>, </sup>[<sup>[§ 2.7]</sup>](https://datatracker.ietf.org/doc/html/draft-coretta-oiddir-schema#section-2.7), thus producing a complete OID Directory schema, ready for integration. An alternative to using this script would be to simply extract all 123 definitions by hand.

Download the text form of the above document and place it anywhere (here we use `./` for simplicity). Once the aforementioned script is copied to a python3-enabled system, run:

```
$ chmod 0555 ./oiddir-schema-extract.py
$ ./oiddir-schema-extract.py -t opendj -f ./draft-coretta-oiddir-schema-NN.txt > 99-oiddir.ldif
```
... where `NN` signifies the two digit revision number, e.g. `02`.  The output will be written to `99-oiddir.ldif`.

> [!TIP]
> Use `-n` to omit newlines and hanging indents
> 
> Use `-x` to omit eXtensions
>
> Use `-s` to leverage OpenDJ's "custom `ldapSyntaxes`" feature. Doing so can address many concerns regarding suitable value constraints for critical attribute types [<sup>[RASCHEMA § 2.1]</sup>](https://datatracker.ietf.org/doc/html/draft-coretta-oiddir-schema#section-2.1) by replacing the standard LDAP syntaxes used by those attribute types with custom-tailored expression matchers based directly on the ABNF productions set forth in the draft.

When generated, place the resultant `99-oiddir.ldif` file within `/opt/opendj/config/schema` on the appropriate OpenDJ server(s).

Though this schema file is not confidential, it need only be owned and readable by the POSIX service account that runs the OpenDJ service, and (optionally) any POSIX group that contains other users -- whether automated or human -- tasked with managing the system in a manner which requires select privileges for such content. YMMV.

> [!WARNING]
> DIT Structure Rule incorporation advisory
> 
> See Section 16.5.4 of the OpenDJ administration guide for ***important*** considerations with regards to implementing `dITStructureRules` definitions within an _established_ DIT vs. an _empty_ DIT.
> 
> `nameForms` definitions NOT referenced by any `dITStructureRules` instances can be freely implemented with no complications.

### Root DSE amendments

The OID Directory I-D series introduces so-called "autoconfigration" abstracts, allowing optimized clients and scripts to "self-configure" [<sup>[RADUA § 2.2.2]</sup>](https://datatracker.ietf.org/doc/html/draft-coretta-oiddir-radua#section-2.2.2) using optimal settings advertised [<sup>[RADSA § 2.3.6]</sup>](https://datatracker.ietf.org/doc/html/draft-coretta-oiddir-radsa#section-2.3.6) by the RA DSA meant to guide subsequent interactions with an RA DIT efficiently.

Alternatively, these settings may simply be consumed by individuals directly for manual input into any relevant applications.

For this to work, an edit needs to be made to the OpenDJ configuration LDIF to add select attribute types extended by way of the "[`rADUAConfig`](https://datatracker.ietf.org/doc/html/draft-coretta-oiddir-schema#section-2.5.17)" AUXILIARY class.

On or around line 1532 of `/opt/opendj/config/config.ldif` (as of `>=v4.8.0`), the `cn=Root DSE,cn=config` entry should be modified as indicated [<sup>[LDIF]</sup>](https://github.com/oid-directory/examples/blob/main/opendj/ldif/dse/modified.txt). Depending on system configuration, the file may require root privileges to access and modify.

Be sure NOT to remove any of the Root DSE's _preexisting_ values.

> [!TIP]
> No RA DUA? Skip the Root DSE edits!

For those that are following along using their own environment, the Root DSE amendments may be _skipped entirely_ if no RA DUAs, simple client scripts or even personnel are present to consume these settings.

Lack of these settings has no impact upon the behavior of the RA DSA itself. But, keep in mind that lack of such settings will result in unpredictable and inefficient user behavior should clients become part of the equation at some point. This may become especially problematic if the users also intend to make changes to DIT content.

### Indices

Registration-specific performance indices [<sup>[FILES]</sup>](https://github.com/oid-directory/examples/tree/main/opendj/indices) SHOULD be implemented alongside the factory-default OpenDJ indices within the same file edited during the last section, `/opt/opendj/config/config.ldif`. Be sure to organize them with any preexisting indices.

Note that performance indices here will mainly only benefit clients who are performing filter-based searches of the specified Attribute Types. While certain filters are necessary during certain allocation phases, as well as for administrative activities, this is generally discouraged as a matter of "general policy".  In short, filters should not be needed 90% of the time.

On the other hand, implementing indices for _unused_ types -- a practice referred to as _negative indexing_ -- can speed up response times for searches targeting type instances that do not exist in the directory.

For example, if the directory does not contain "[`iRI`](https://datatracker.ietf.org/doc/html/draft-coretta-oiddir-schema#section-2.3.3)" values, and a user crafts a search filter to target instances of this type, configuring an "[`iRI`](https://datatracker.ietf.org/doc/html/draft-coretta-oiddir-schema#section-2.3.3)" search index will return 0 entries _faster_, thus leading to wasted resources (readers) being freed sooner.

As such, ones indexing policy should reflect the DIT content policies put in place in service to the I-D series, and should allow for periodic re-tuning based on typical user activities observed in monitoring systems and logs.

### Content Load

Starting from the very top, we'll add this simple LDIF [<sup>[FILE]</sup>](https://github.com/oid-directory/examples/blob/main/opendj/ldif/content/roots.ldif), which defines the top-level `o=rA` suffix and two (2) immediate children -- `ou=Registrations` and `ou=Registrants`.

> [!NOTE]
> Depending on preference, LDIF content may be submitted via `ldapadd`, or by way of an offline `import-ldif` run. This study has no specific position on the manner in which DIT content is loaded, so long that all intended entries are present and intact  within the directory.

#### Registrations

First, we'll tackle the `ou=Registrations,o=rA` directory branch, which serves as the root context for all OID allocations. Descending exactly one (1) level below this context should yield any or all of the official root arcs linked below as directory entries. Each of these root arcs bears a single RDN number form ("[`n`](https://datatracker.ietf.org/doc/html/draft-coretta-oiddir-schema#section-2.3.1)") -- of which there can **only** be three (3) values at this hierarchy:

  - ITU-T (`n=0,ou=Registrations,o=rA`) [<sup>[FILE]<sup/>](https://github.com/oid-directory/examples/blob/main/opendj/ldif/content/itu-t.ldif) 
  - ISO (`n=1,ou=Registrations,o=rA`) [<sup>[FILE]</sup>](https://github.com/oid-directory/examples/blob/main/opendj/ldif/content/iso.ldif)
  - Joint-ISO-ITU-T (`n=2,ou=Registrations,o=rA`) [<sup>[FILE]</sup>](https://github.com/oid-directory/examples/blob/main/opendj/ldif/content/joint-iso-itu-t.ldif)

These are the only roots that should ever exist within an RA DIT -- identified not only by the specific naming conventions and values of these entries but also based on the presence of the "[`rootArc`](https://datatracker.ietf.org/doc/html/draft-coretta-oiddir-schema#section-2.5.2)" STRUCTURAL class. _No other form of entry shall ever bear instances of this class under any circumstances_.

Subsequent **non root** allocations, bearing the "[`arc`](https://datatracker.ietf.org/doc/html/draft-coretta-oiddir-schema#section-2.5.3)" STRUCTURAL class instead, are organized based on the leading numerical component of the effective "[`dotNotation`](https://datatracker.ietf.org/doc/html/draft-coretta-oiddir-schema#section-2.3.2)" or "[`aSN1Notation`](https://datatracker.ietf.org/doc/html/draft-coretta-oiddir-schema#section-2.3.4)" value ultimately corresponding to one (1) of the aforementioned roots. This manner of organization is common to both of the [standard directory models](https://datatracker.ietf.org/doc/html/draft-coretta-oiddir-radit#section-3), at least at this level of the hierarchy.
  
For example, the allocation for "Identified-Organization" (1.3) would manifest as a new "[`registration`](https://datatracker.ietf.org/doc/html/draft-coretta-oiddir-schema#section-2.5.1)" entry (`n=3,n=1,ou=Registrations,o=rA`) directly subordinate to the ISO "1" (`n=1,ou=Registrations,o=rA`) root entry.

Similarly, a child of "Identified-Organization", such as the registration for the "Department of Defense" (1.3.6), would manifest as a similarly-composed direct subordinate entry, bearing a DN of `n=6,n=3,n=1,ou=Registrations,o=rA`.

> [!NOTE]
> Take time to add (or simply amass) more data!

Using other files present within the above LDIF example entries [<sup>[FILES]</sup>](https://github.com/oid-directory/examples/tree/main/opendj/ldif/content), or by browsing public OID registry sites across the web, continue to build-out your tree as demonstrated thus far.

Additionally, take a look at IANA's SMI Numbers registry [<sup>[SITE]</sup>](https://www.iana.org/assignments/smi-numbers/smi-numbers.xhtml), and make an attempt to marshal their downloadable data files into proper LDIF entries. This may be an especially important resource for some readers, as there are many RANGED allocations [<sup>[LDIF]</sup>](https://github.com/oid-directory/examples/blob/main/opendj/ldif/content/dit_oid_1_3_6_1_2_1_10.ldif) present, which make use of the "[`registrationRange`](https://datatracker.ietf.org/doc/html/draft-coretta-oiddir-schema#section-2.3.13)" type.

> [!WARNING]
> Never _edit_ registrations that are not under your authority!

During the inevitable online registry browsing and content incorporation users will embark upon, informational errors may be perceived. These may include spelling errors, dead email addresses and other such imperfections.

**DO NOT ATTEMPT TO REMEDY THESE ISSUES UNILATERALLY**. Instead:
  
  1. **OPEN A TICKET WITH, OR OTHERWISE CONTACT, THE PROPER REGISTRANTS (AUTHORITIES)**
  2. **INCORPORATE THIS CONTENT AS-IS, OR DELAY ITS INCORPORATION UNTIL SUCH TIME THAT THE AMENDMENT IS OFFICIATED**

Furthermore, regarding content for which a user IS authoritative -- if errors for ones own registration(s) are found, it is critical that a remedy or a notice is propagated to all registries in which the flawed content presently resides. OID registries serve little purpose if they contain and serve conflicting data with inconsistent gaps.

#### Registrants

All registrant content is stored within `ou=Registrants,o=rA`. Also known as "authorities", registrants are individuals, documents, entities or bodies to which one or more OIDs have been allocated OR are responsible for in some way.

There are three (3) such authority forms, as defined in ITU-T Rec. X.660 [<sup>[DOC]</sup>](https://www.itu.int/rec/T-REC-X.660):

  - First (and/or "previous") authorities
  - Current authorities
  - Sponsors

This I-D series implements two (2) styles of authority management: DEDICATED [<sup>[RADIT § 3.2.1.1.1](https://datatracker.ietf.org/doc/html/draft-coretta-oiddir-radit#section-3.2.1.1.1) or COMBINED [<sup>[RADIT § 3.2.1.1.2]</sup>](https://datatracker.ietf.org/doc/html/draft-coretta-oiddir-radit#section-3.2.1.1.2).
  
For the purposes of this study, the DEDICATED [<sup>[RADIT § 3.2.1.1.1]</sup>](https://datatracker.ietf.org/doc/html/draft-coretta-oiddir-radit#section-3.2.1.1.1) style is used, which involves use of the "[`registrant`](https://datatracker.ietf.org/doc/html/draft-coretta-oiddir-schema#section-2.5.16)" STRUCTURAL class. This choice has the merit of being the more scalable solution.

At the risk of oversimplification, within the terms of this I-D series, "[`registrant`](https://datatracker.ietf.org/doc/html/draft-coretta-oiddir-schema#section-2.5.16)" entries are basically just address book entries. Most seasoned LDAP professionals testing an implementation of this series will regard the overall management of these entries to be among the easier elements in the series.

Each "[`registrant`](https://datatracker.ietf.org/doc/html/draft-coretta-oiddir-schema#section-2.5.16)" entry should have at least one (1) of the following AUXILIARY classes, each of which extend a variety of contact-focused Attribute Types:

  - "[`firstAuthorityContext`](https://datatracker.ietf.org/doc/html/draft-coretta-oiddir-schema#section-2.5.13)"
  - "[`currentAuthorityContext`](https://datatracker.ietf.org/doc/html/draft-coretta-oiddir-schema#section-2.5.14)"
  - "[`sponsorContext`](https://datatracker.ietf.org/doc/html/draft-coretta-oiddir-schema#section-2.5.15)"

All OIDs have registrants of some form. For example, the IANA PEN number [<sup>[SITE]</sup>](https://www.iana.org/assignments/enterprise-numbers) "56521" which forms the complete OID "1.3.6.1.4.1.56521" allocated to the author of the I-D series (and this study), making her the "[`registrant`](https://gist.github.com/oid-directory/96ceec7da6b4ed8d171c1ce203c42f4a#file-dit_registrant_jesse_coretta-ldif)".

The "[`registrant`](https://datatracker.ietf.org/doc/html/draft-coretta-oiddir-schema#section-2.5.16)" entry in the above LDIF is referenced by the associated "[`registration`](https://datatracker.ietf.org/doc/html/draft-coretta-oiddir-schema#section-2.5.1)" entry by way of a "[`firstAuthority`](https://datatracker.ietf.org/doc/html/draft-coretta-oiddir-schema#section-2.3.54)" DN value. When composing "[`registrant`](https://datatracker.ietf.org/doc/html/draft-coretta-oiddir-schema#section-2.5.16)" entries, users may also leverage "[`currentAuthority`](https://datatracker.ietf.org/doc/html/draft-coretta-oiddir-schema#section-2.3.35)" and "[`sponsor`](https://datatracker.ietf.org/doc/html/draft-coretta-oiddir-schema#section-2.3.74)", as well as the COLLECTIVE variants of these types, if supported in the given environment.

As shown in the "[`registration`](https://datatracker.ietf.org/doc/html/draft-coretta-oiddir-schema#section-2.5.1)" LDIF, a "[`registrant`](https://datatracker.ietf.org/doc/html/draft-coretta-oiddir-schema#section-2.5.16)" entry can also link back to any number of "[`registration`](https://datatracker.ietf.org/doc/html/draft-coretta-oiddir-schema#section-2.5.1)" entries using the "[`seeAlso`](https://www.rfc-editor.org/rfc/rfc4519.html#section-2.30)" Attribute Type, thereby facilitating _reverse authority lookups_ through bidirectional references between "[`registration`](https://datatracker.ietf.org/doc/html/draft-coretta-oiddir-schema#section-2.5.1)" and "[`registrant`](https://datatracker.ietf.org/doc/html/draft-coretta-oiddir-schema#section-2.5.16)" entries alike.

While this is not an exciting feature, it can be _extremely valuable_ in directory audit scenarios, and negates the need for potentially costly reverse searches, such as:

  `(|(firstAuthority=<regID>)(c-firstAuthority=<regID>)(currentAuthority=<regID>)(c-currentAuthority=<regID>)(sponsor=<regID>)(c-sponsor=<regID>))`
  
The downside of the "[`seeAlso`](https://www.rfc-editor.org/rfc/rfc4519.html#section-2.30)" approach is the effort required to _maintain_ those necessary instances, as well as a proportional increase of storage utilization.

The manner in which "[`registrant`](https://datatracker.ietf.org/doc/html/draft-coretta-oiddir-schema#section-2.5.16)" entries are stored within the `ou=Registrants,o=rA` branch is of little concern. These entries can be divided and organized within dedicated OUs in any manner desired. This is because, ultimately, they are linked unambiguously by their DN, allowing direct access to the associated entry regardless of its location.

The manner in which "[`registrant`](https://datatracker.ietf.org/doc/html/draft-coretta-oiddir-schema#section-2.5.16)" entries are **named**, however, is a point of significant concern. Depending on the size of the implementation, managing a larger number of authorities is a daunting task. Therefore, use of the "[`registrantID`](https://datatracker.ietf.org/doc/html/draft-coretta-oiddir-schema#section-2.3.34)" type is required by entries of this class, and is the recommend RDN type.

In most cases, the ideal value for instances of the "[`registrantID`](https://datatracker.ietf.org/doc/html/draft-coretta-oiddir-schema#section-2.3.34)" type are UUIDs. However, authorities of **significant** note, such as a formal RFC or an IESG Study Group, MAY be named according to that official designation as opposed to a random generated value, e.g.:

  - `registrantID=SG17,ou=Registrants,o=rA`

... versus ...

  - `registrantID=a467c6b2-20d4-4120-8af2-f8cfbd80b74e,ou=Registrants,o=rA`

... although the safest approach is always to use randomly generated values as shown.

> [!TIP]
> Test implementations of a _purely internal_ nature, such as an in-company registry housing only private allocations, may implement any "[`registrant`](https://datatracker.ietf.org/doc/html/draft-coretta-oiddir-schema#section-2.5.16)" naming convention seen fit.

## Post-implementation challenges

At this point, users following along may have amassed quite a few entries for their RA DIT. With an ever-increasing number of entries, certain challenges come to light, each of which are covered in the following subsections.

### DN Complexity

With respect to interaction with an RA DIT, relying upon a traditional LDAP CLI utility, such as OpenLDAP's `ldap-utils` package or OpenDJ's included tools will be extremely tedious, mainly due to the nature of how DNs are formed within implementations of this series.

Although necessary, the DNs of "[`registration`](https://datatracker.ietf.org/doc/html/draft-coretta-oiddir-schema#section-2.5.1)" entries -- particularly in "3D" implementations [<sup>[RADIT § 3.1.3]</sup>](https://datatracker.ietf.org/doc/html/draft-coretta-oiddir-radit#section-3.1.3) like this -- are _long_ and very prone to typographical errors. And, worse yet, the OIDs described within a DN will manifest in _reverse order_ to accommodate the descending structure of DNs. :dizzy_face:

For example, the OID:

  - `1.3.6.1.4.1.56521`

... is equivalent to the DN:

  - `n=56521,n=1,n=4,n=1,n=6,n=3,n=1,<REGISTRATION BASE>`

Under these conditions, manual RA DIT navigation quickly becomes a frustrating exercise. And, unfortunately, using a graphical LDAP client application -- such as Apache's Directory Studio -- will only ease the tedium _slightly_.

To help mitigate this difficulty, at least from a CLI standpoint, two (2) Bash-based OID/DN converters [<sup>[SCRIPT]</sup>](https://github.com/oid-directory/util/blob/main/converters/OIDConverter.bash) have been devised.

To offer a simple demonstration, consider that instead of doing this:
```
$ ldapsearch -xb n=94,n=3,n=2,n=101,n=56521,n=1,n=4,n=1,n=6,n=3,n=1,ou=Registrations,o=rA -s base
```
... one can instead use `oid2dn` to convert an OID to a DN, making the target MUCH easier to read:
```
$ ldapsearch -xb $(oid2dn 1.3.6.1.4.1.56521.101.2.3.94) -s base
```
The reverse also works, converting a DN to an OID using `dn2oid`:
```
$ dn2oid n=94,n=3,n=2,n=101,n=56521,n=1,n=4,n=1,n=6,n=3,n=1,ou=Registrations,o=rA
1.3.6.1.4.1.56521.101.2.3.94
```
To utilize these functions, simply source the Bash script linked above from your local `.bashrc` or `.bash_profile` file. 

**Be sure** to set (`export`) the `REGISTRATION_BASE` environment variable with the appropriate "[`rARegistrationBase`](https://datatracker.ietf.org/doc/html/draft-coretta-oiddir-schema#section-2.3.95)" DN. Otherwise, the default `ou=Registrations,o=rA` value will apply.

See also the [Java](https://gist.github.com/oid-directory/57f28b2303c5ee53bca1ea76b34c4364#file-oiddir_converters-java), [Javascript](https://gist.github.com/oid-directory/57f28b2303c5ee53bca1ea76b34c4364#file-main_oiddir_converters-js), [Go](https://gist.github.com/oid-directory/57f28b2303c5ee53bca1ea76b34c4364#file-oiddir_converters-go), [Python](https://gist.github.com/oid-directory/57f28b2303c5ee53bca1ea76b34c4364#file-oiddir_converters-py) and [C](https://gist.github.com/oid-directory/57f28b2303c5ee53bca1ea76b34c4364#file-main_oiddir_converters-c) variants of the above Bash script.

Alternatively, for those looking for a full-fledged framework to aid in such matters, there is an EXPERIMENTAL Go-based SDK which implements various subsets of the OID Directory I-D series: go-radir [<sup>[REPO]</sup>](https://github.com/oid-directory/go-radir)<sup>, </sup>[<sup>[GODOC]</sup>](https://pkg.go.dev/github.com/oid-directory/go-radir)

### Navigation

Using conventional means, navigating an extensive OID tree expressed as LDAP content is very, _very_ tedious. To assist clients in effective navigation, as well as to allow administrators to enforce the sequential (number form) association between sibling "[`registration`](https://datatracker.ietf.org/doc/html/draft-coretta-oiddir-schema#section-2.5.1)" entries, eleven (11) **Spatial Attribute Types** were introduced in the series:

  - "[`topArc`](https://datatracker.ietf.org/doc/html/draft-coretta-oiddir-schema#section-2.3.23)" (or, COLLECTIVE "[`c-topArc`](https://datatracker.ietf.org/doc/html/draft-coretta-oiddir-schema#section-2.3.24)")
  - "[`supArc`](https://datatracker.ietf.org/doc/html/draft-coretta-oiddir-schema#section-2.3.21)" (or, COLLECTIVE "[`c-supArc`](https://datatracker.ietf.org/doc/html/draft-coretta-oiddir-schema#section-2.3.22)")
  - "[`minArc`](https://datatracker.ietf.org/doc/html/draft-coretta-oiddir-schema#section-2.3.27)" (or, COLLECTIVE "[`c-minArc`](https://datatracker.ietf.org/doc/html/draft-coretta-oiddir-schema#section-2.3.28)")
  - "[`maxArc`](https://datatracker.ietf.org/doc/html/draft-coretta-oiddir-schema#section-2.3.30)" (or, COLLECTIVE "[`c-maxArc`](https://datatracker.ietf.org/doc/html/draft-coretta-oiddir-schema#section-2.3.31)")
  - "[`leftArc`](https://datatracker.ietf.org/doc/html/draft-coretta-oiddir-schema#section-2.3.26)"
  - "[`rightArc`](https://datatracker.ietf.org/doc/html/draft-coretta-oiddir-schema#section-2.3.29)"
  - "[`subArc`](https://datatracker.ietf.org/doc/html/draft-coretta-oiddir-schema#section-2.3.21)"

Generally speaking, users interact with OIDs in an "TOP/UP/DOWN/LEFT/FAR-LEFT/RIGHT/FAR-RIGHT" context using popular OID management applications, or slick interfaces touted by certain OID registry sites. The types shown above implement a feasible means for implementing effective _translation_ between adjacent or ancestral "[`registration`](https://datatracker.ietf.org/doc/html/draft-coretta-oiddir-schema#section-2.5.1)" entries in a similar manner.

With the exception of COLLECTIVE attributes, the above spatial types are extended by way of the "[`spatialContext`](https://datatracker.ietf.org/doc/html/draft-coretta-oiddir-schema#section-2.5.11)" AUXILIARY class. An RA DUA, encountering an entry bearing this class, is able to take certain measures:

  - Shift to the previous (left) or next (right) sibling
  - Leap to the minimum (far left) or maximum (far right) sibling
  - Descend into, or enumerate, immediate subordinate(s) (down)
  - Ascend to the root of the ancestry (top)

See also **Spatial References** [<sup>[RADIT § 3.2.4.19]</sup>](https://datatracker.ietf.org/doc/html/draft-coretta-oiddir-radit#section-3.2.4.19).

### Content Efficiency

Continuing the topic of the previous section, [Navigation](#navigation), unless the RA DIT in question is fairly small, as convenient as these "[`spatialContext`](https://datatracker.ietf.org/doc/html/draft-coretta-oiddir-schema#section-2.5.11)"-extended types are, it may still be a considerable effort to effectively implement these associations (and _even more effort_ to ensure they remain accurate). Consider a horizontal set of siblings subordinate to the OID "1.3.6.1.4.1.56521.999", numbered "0" through "9999":

```
[0][1][2][3]...[9996][9997][9998][9999]
```
This means that if a reference to the parent entry "1.3.6.1.4.1.56521.999" is desired, it will involve the direct modification of all 10000 of those entries to add a "[`supArc`](https://datatracker.ietf.org/doc/html/draft-coretta-oiddir-schema#section-2.3.21)" DN reference to `n=999,n=56521,n=1,n=4,n=1,n=6,n=3,n=1,ou=Registrations,o=rA`. That is a LOT of churn for something so simple!

We face the same problem again with regards to the "[`topArc`](https://datatracker.ietf.org/doc/html/draft-coretta-oiddir-schema#section-2.3.23)" type, which allows a vertical association between the bearer and the absolute root DN (in this case, `n=1,ou=Registrations,o=rA`). **10000 times**. :open_mouth:

And _yet again_, same problem applies to the "[`minArc`](https://datatracker.ietf.org/doc/html/draft-coretta-oiddir-schema#section-2.3.27)" and "[`maxArc`](https://datatracker.ietf.org/doc/html/draft-coretta-oiddir-schema#section-2.3.30)" types, which respectively define the minimum and maximum number forms (or "extremes") within a set of siblings. That is **two values x 10000 entries**. :scream:

So, to recap, for this _single_ set of siblings, there are **_40000 values needing to be set_**. And we're not even done yet.

This is where Collective Attributes [<sup>[RFC3671]</sup>](https://www.rfc-editor.org/rfc/rfc3671.html) tend to shine in directory services. Given specific satisfied criterion (which we'll cover later), a preset Collective value can be stored in a "[`subentry`](https://www.rfc-editor.org/rfc/rfc3672.html#section-2.4)" instance bearing the "[`collectiveAttributeSubentry`](https://www.rfc-editor.org/rfc/rfc3671.html#section-2.1)" AUXILIARY class, and then linked -- _not written_ -- to any qualifying entries in "virtual fashion".

Consider the scenario above, where we need to assign the following to **_10000 entries_**:

  - `minArc: n=0,n=999,n=56521,n=1,n=4,n=1,n=6,n=3,n=1,ou=Registrations,o=rA`
  - `maxArc: n=9999,n=999,n=56521,n=1,n=4,n=1,n=6,n=3,n=1,ou=Registrations,o=rA`
  - `supArc: n=999,n=56521,n=1,n=4,n=1,n=6,n=3,n=1,ou=Registrations,o=rA`
  - `topArc: n=1,ou=Registrations,o=rA`

It is a good idea to decide on a "[`subentry`](https://www.rfc-editor.org/rfc/rfc3672.html#section-2.4)" naming convention, as large implementations may end up creating a great many of these kinds of entries. Ideally, the "[`subentry`](https://www.rfc-editor.org/rfc/rfc3672.html#section-2.4)" should be named according to the "[`identifier`](https://datatracker.ietf.org/doc/html/draft-coretta-oiddir-schema#section-2.3.7)" assigned to the parent (`n=999,n=56521,n=1,n=4,n=1,n=6,n=3,n=1,ou=Registrations,o=rA`). But if the parent in question lacks such a name, use of "[`description`](https://datatracker.ietf.org/doc/html/rfc4519#section-2.5)" content or even "[`unicodeValue`](https://datatracker.ietf.org/doc/html/draft-coretta-oiddir-schema#section-2.3.5)" may be necessary. Failing that, it is up to the directory architect(s) involved.

For instance, the "[`registration`](https://datatracker.ietf.org/doc/html/draft-coretta-oiddir-schema#section-2.5.1)" for "1.3.6.1.4.1.56521.999" were named "`xyzRegistration`", our new "[`subentry`](https://www.rfc-editor.org/rfc/rfc3672.html#section-2.4)" should manifest as follows:

```
dn: cn=xyzRegistration,n=999,n=56521,n=1,n=4,n=1,n=6,n=3,n=1,ou=Registrations,o=rA
objectClass: extensibleObject
objectClass: subentry
objectClass: top
objectClass: collectiveAttributeSubentry
c-minArc;collective: n=0,n=999,n=56521,n=1,n=4,n=1,n=6,n=3,n=1,ou=Registrations,o=rA
c-maxArc;collective: n=9999,n=999,n=56521,n=1,n=4,n=1,n=6,n=3,n=1,ou=Registrations,o=rA
c-supArc;collective: n=999,n=56521,n=1,n=4,n=1,n=6,n=3,n=1,ou=Registrations,o=rA
subtreeSpecification: {minimum 1, maximum 1}
```
The Collective values held within this single entry will be applied to any number of "[`subtreeSpecification`](https://datatracker.ietf.org/doc/html/rfc3672#section-2.1)"-qualifying entries.

> [!WARNING]
> [ITU-T Rec. X.501, clause 14.2](https://www.itu.int/rec/T-REC-X.501) requires use of "[`cn`](https://datatracker.ietf.org/doc/html/rfc4519#section-2.3)" for all subentries.
>
> But due to an implementation flaw in OpenDJ `<=v4.8.1`, subentries [<sup>[RFC 3672]</sup>](https://datatracker.ietf.org/doc/html/rfc3672)  are wrongly subjected to DIT structure rule and name form governance where it should NOT be. This will be an issue for DITs which employ both collective attributes and DIT structure rules, and may or may not be resolved in a future release of OpenDJ. See the section on [Working With DIT Structure Rules & Name Forms
](https://doc.openidentityplatform.org/opendj/admin-guide/chap-schema#nf-dsr-schema) in the OpenDJ administrators guide for details on mitigating this issue.

In order to utilize Collective Attributes, the types involved must be labeled `COLLECTIVE` within their schema of origin. Also note that OpenDJ requires use of the `;collective` attribute tag, which MUST be present in "[`subentry`](https://www.rfc-editor.org/rfc/rfc3672.html#section-2.4)" instances as shown.

For conformity with recommended procedures relating to collective attributes, all types defined within the I-D series utilize the recommended `c-` prefix to allow easy identification of `COLLECTIVE` types.

With the exception of "[`topArc`](https://datatracker.ietf.org/doc/html/draft-coretta-oiddir-schema#section-2.3.23" (or what will become "[`c-topArc`](https://datatracker.ietf.org/doc/html/draft-coretta-oiddir-schema#section-2.3.24)", all of these newly added instances should really only apply to the _local_ horizontal sibling range (for instance, _not_ the children _below_ those siblings). Additionally, we do not want these values being applied to the _parent_.

Therefore, we use `minimum` and `maximum` "base distances" of "1" within a "[`subtreeSpecification`](https://datatracker.ietf.org/doc/html/rfc3672#section-2.1)" instance to limit the influence of these directives to a _single level_ below the prescribed parent entry `n=999,n=56521,n=1,n=4,n=1,n=6,n=3,n=1,ou=Registrations,o=rA`.

To apply the "[`c-topArc`](https://datatracker.ietf.org/doc/html/draft-coretta-oiddir-schema#section-2.3.24)" Attribute Type to ALL entries below its DN, we create another "[`subentry`](https://www.rfc-editor.org/rfc/rfc3672.html#section-2.4)" instance as before, only in a different location. Here, it is only sensible to label it "iso", as it will be placed directly beneath the ISO "[`rootArc`](https://datatracker.ietf.org/doc/html/draft-coretta-oiddir-schema#section-2.5.2)" entry:

```
dn: cn=iso,n=1,ou=Registrations,o=rA
objectClass: extensibleObject
objectClass: subentry
objectClass: top
objectClass: collectiveAttributeSubentry
c-topArc;collective: n=1,ou=Registrations,o=rA
subtreeSpecification: {minimum 1}
```

Here, we want to apply the "[`c-topArc`](https://datatracker.ietf.org/doc/html/draft-coretta-oiddir-schema#section-2.3.24)" attribute type to ALL entries _below_ `n=1,ou=Registrations,o=rA` -- **without** applying the value to the parent itself. As such, we need only use the `minimum` base distance value of "1". This means that, starting _one level below the parent_, the value will be applied to all children _indefinitely_.

Once successfully added, Collective Attributes sourced by qualifying entries will begin to appear in subsequent search results. Restarting the OpenDJ process is not necessary.

> [!IMPORTANT]
> Avoid collective insanity

Collective Attributes are **exceptionally useful**, especially in large directories in which many entries share common values. 
  
However, these should not be used too liberally, as not all situations call for for Collective Attributes, and (sometimes) more memory is used to facilitate these types as opposed to non-Collective types stored within a database in the traditional manner.

Directory architects and administrators should formulate criteria meant to help determine when a context is to be collectively managed, and when not.

Often, this can involve setting thresholds which might indicate that sets of sibling registrations less than 100 entries in length (for example) are to be _manually managed_, while sets greater or equal to that threshold might qualify for Collective Attribute intervention. This is just one possible avenue, and such policies will vary wildly among various organizations.

It is also worth mentioning that a few of the types mentioned previously are NOT eligible for Collective population due to their relative and unique nature. Consider the following scenario:

One encounters a set of ten (10) sibling registrations, bearing number forms "0" through "9". No matter which individual registration is queried, each one will have _separate_ and _distinct_ "[`leftArc`](https://datatracker.ietf.org/doc/html/draft-coretta-oiddir-schema#section-2.3.26)" and "[`rightArc`](https://datatracker.ietf.org/doc/html/draft-coretta-oiddir-schema#section-2.3.29)" values. Thus, there is no feasible means for Collective population in this scenario, thus no `c-` variants exist for these types.

Similarly, consider a registration with ten (10) subordinate (child) registrations. Each of these subordinate registration have their DN recorded as a "[`subArc`](https://datatracker.ietf.org/doc/html/draft-coretta-oiddir-schema#section-2.3.25)" value assigned to the parent entry. Because children are unique and relative to their parent, again, Collective Attributes cannot serve any purpose here.

As such, this remains a **definite challenge of note** to which there is likely no simple, universal solution. The act of managing literal "[`leftArc`](https://datatracker.ietf.org/doc/html/draft-coretta-oiddir-schema#section-2.3.26)", "[`rightArc`](https://datatracker.ietf.org/doc/html/draft-coretta-oiddir-schema#section-2.3.29)" and "[`subArc`](https://datatracker.ietf.org/doc/html/draft-coretta-oiddir-schema#section-2.3.25)" instances for potentially large numbers of entries _individually_ will almost certainly require scripted automation, and perhaps maintenance of "incremental number form pools" to avoid costly searches and tedious trial-and-error to identify adjacent number forms.

### Performance

The OID Directory I-D philosophy is such that the more costly (non-administrative) operations are _discouraged_ precisely because there are better ways of achieving the same effect.

The most obvious example of this is the continued discouragement of any Search Scope that is NOT `baseObject`. Requesting singular entries in **Read** context as opposed to **List** or **Search** context is a _much easier_ pill for the RA DSA to swallow. This is **especially true** for entries with a great many direct subordinates.

This approach also has the added benefit of reducing the importance of _performance indices_. When performing a **Read** operation upon a single entry with no filter, nothing (besides `objectClass`) is compared internally. The result is a fast return at essentially the lowest cost possible.

These savings can be stretched even further by limiting the values that are transmitted over the wire through use of `AttributeSelection`, or by use of `typesOnly` to omit values entirely [<sup>[RFC4511 § 4.5.1]</sup>](https://datatracker.ietf.org/doc/html/rfc4511#section-4.5.1). Such techniques are ideal in situations where verifying the mere _presence_ of an entry is the focus, as opposed the _disclosure_ of its contents. One practical example of this is the Number Form Uniqueness check [<sup>[RADUA § 2.2.4.1.2]</sup>](https://datatracker.ietf.org/doc/html/draft-coretta-oiddir-radua#section-2.2.4.1.2) exercised by the RA DUA during the pre-allocation phase [<sup>[RADUA § 2.2.4]</sup>](https://datatracker.ietf.org/doc/html/draft-coretta-oiddir-radua#section-2.2.4).

Consider the act of enumerating **60000 immediate subordinate entries**. While this may sound extreme, this is not dissimilar to the number of IANA PEN registrations in existence at this moment.

The most common and _inefficient_ means for this is doing something like a **List Operation** or **singleLevel Search Operation**:

```
$ ldapsearch -xb $(oid2dn 1.3.6.1.4.1) -s one dn
```

Even if one limits their attribute selector to something singular like `dn` as shown, AND disables extra frills like result comments, the operation is still **hugely inefficient**. Users normally query a _single_ OID and move on from there in incremental steps. Getting a massive list in this manner is typically unhelpful outside of administrative or audit activities, and otherwise is a waste of resources from most standpoints.

Therefore, the OID Directory schema offers an alternative: the "[`subArc`](https://datatracker.ietf.org/doc/html/draft-coretta-oiddir-schema#section-2.3.25)" attribute type. By maintaining an effective "list" of immediate subordinate DNs assigned directly to the parent, the enumeration of child DNs is notably faster and imposes less strain upon the RA DSA because only the `baseObject` is requested:

```
$ ldapsearch -xb $(oid2dn 1.3.6.1.4.1) -s base
```

Thus, given the previous mention of the IANA PEN registry, such an entry might appear as follows:

```
dn: n=1,n=4,n=1,n=6,n=3,n=1,ou=Registrations,o=rA
objectClass: x680Context
objectClass: spatialContext
objectClass: registration
objectClass: arc
objectClass: top
dotNotation: 1.3.6.1.4.1
description: IANA PEN Registry
iRI: /ISO/Identified-Organization/6/1/4/1
subArc: n=0,n=1,n=4,n=1,n=6,n=3,n=1,ou=Registrations,o=rA
subArc: n=1,n=1,n=4,n=1,n=6,n=3,n=1,ou=Registrations,o=rA
subArc: n=2,n=1,n=4,n=1,n=6,n=3,n=1,ou=Registrations,o=rA
subArc: n=3,n=1,n=4,n=1,n=6,n=3,n=1,ou=Registrations,o=rA
<tens of thousands of child DNs omitted>
subArc: n=59999,n=1,n=4,n=1,n=6,n=3,n=1,ou=Registrations,o=rA
```
Given this _single entry_, an RA DUA can simply perform a subsequent **Read** upon a DN of their choice, again returning a _single entry_ of `baseObject` scope.

This can be further streamlined simply by requesting "[`subArc`](https://datatracker.ietf.org/doc/html/draft-coretta-oiddir-schema#section-2.3.25)" through selection:
```
$ ldapsearch -xb $(oid2dn 1.3.6.1.4.1) -s base subArc
```

Of course, this lower utilization and improved user experience come at the cost of administrative tedium. As mentioned in the previous subsection, the "[`subArc`](https://datatracker.ietf.org/doc/html/draft-coretta-oiddir-schema#section-2.3.25)" type is not eligible for Collective population.
  
It is also worth mentioning that this style of entry interaction is likely to produce more individual log events, _even with_ reduced utilization compared to that of `singleLevel` or `wholeSubtree` scoped contexts. As heavy log events can, in some cases, diminish DSA performance, appropriate safeguards SHOULD be implemented.

## Results

Based on the actual implementation upon which this study is based, as well as the impressions of the author, the results were _exactly_ as hoped and expected.

OpenDJ's support for features that were necessary -- even critical -- for large installations of this I-D series is indeed suitable.

Part of the difficulty in not only writing this study, but also the I-D series as a whole, was the profound lack of suitable directory products for use in service to any PoC. This required an unfortunate degree of reliance upon ITU-T X-Series 500 documents, which are largely focused on abstract theory as opposed to offering practical content.

And while this isn't meant to suggest that those directory products that were evaluated and subsequently dismissed from the study are "bad", the whole point of the I-D series was (primarily) to cater to particularly large and official registries. In this context, the very features that would allow the series to live up to that claim were either partially implemented, or missing altogether.
  
## Bug reports

In performing this study, certain OpenDJ bugs came to light, were reported by the author and addressed by the OpenDJ maintainers:

  - ~~[#382 - dITStructureRules implementation](https://github.com/OpenIdentityPlatform/OpenDJ/issues/382)~~
  - ~~[#383 - Documentation error](https://github.com/OpenIdentityPlatform/OpenDJ/issues/383)~~
  - ~~[#384 - Control Panel: empty help URL values](https://github.com/OpenIdentityPlatform/OpenDJ/issues/384)~~
  - ~~[#392 - Root DSE missing objectClass additions](https://github.com/OpenIdentityPlatform/OpenDJ/issues/392)~~
  - ~~[#393 - Schema parser for DITStructureRules violates RFC 4512 Section 4.1.7.1](https://github.com/OpenIdentityPlatform/OpenDJ/issues/393)~~
  - ~~[#394 - dsconfig --help options inconsistent](https://github.com/OpenIdentityPlatform/OpenDJ/issues/394)~~

## Literature

The following documents are particularly relevant to this study:

  - The OID Directory I-D series [<sup>[RADIR]</sup>](https://datatracker.ietf.org/doc/html/draft-coretta-oiddir-roadmap)<sup>, </sup>[<sup>[RADIT]</sup>](https://datatracker.ietf.org/doc/html/draft-coretta-oiddir-radit)<sup>, </sup>[<sup>[RADSA]</sup>](https://datatracker.ietf.org/doc/html/draft-coretta-oiddir-radsa)<sup>, </sup>[<sup>[RADUA]</sup>](https://datatracker.ietf.org/doc/html/draft-coretta-oiddir-radua)<sup>, </sup>[<sup>[RASCHEMA]</sup>](https://datatracker.ietf.org/doc/html/draft-coretta-oiddir-schema)
  - OpenDJ Documentation [<sup>[INSTALL]</sup>](https://github.com/OpenIdentityPlatform/OpenDJ/wiki/Installation-Guide)<sup>, </sup>[<sup>[ADMIN]</sup>](https://github.com/OpenIdentityPlatform/OpenDJ/wiki/Administration)
  - ITU-T X-Series [<sup>[500]</sup>](https://www.itu.int/rec/T-REC-X.500)<sup>, </sup>[<sup>[501]</sup>](https://www.itu.int/rec/T-REC-X.501)<sup>, </sup>[<sup>[511]</sup>](https://www.itu.int/rec/T-REC-X.511)<sup>, </sup>[<sup>[660]</sup>](https://www.itu.int/rec/T-REC-X.660)<sup>, </sup>[<sup>[680]</sup>](https://www.itu.int/rec/T-REC-X.680)
  - Request for Comments [<sup>[3671]</sup>](https://datatracker.ietf.org/doc/html/rfc3671)<sup>, </sup>[<sup>[3672]</sup>](https://datatracker.ietf.org/doc/html/rfc3672)<sup>, </sup>[<sup>[4370]</sup>](https://datatracker.ietf.org/doc/html/rfc4370)<sup>, </sup>[<sup>[4511]</sup>](https://datatracker.ietf.org/doc/html/rfc4511)<sup>, </sup>[<sup>[4512]</sup>](https://datatracker.ietf.org/doc/html/rfc4512)