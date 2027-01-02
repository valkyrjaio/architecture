# Version Support

The support policy for each Valkyrja version line, and the runtime that each
language port needs.

[`VERSIONING.md`](VERSIONING.md) tells you how a version number is built and how
a release is cut. This document tells you how long a version line receives
patches, and which runtime version it runs on.

## The policy

Two rules set every date in this document:

- **Bug fixes.** The project patches a defect until three months after it
  releases the next major version. The window gives an application time to
  migrate before the previous version becomes unsupported.
- **Security fixes.** The project patches a vulnerability for two years from the
  initial release date of the major version. After that date, the project
  patches nothing.

Each version line therefore has a security-only tail. Version 28 releases in Q1
2028, so version 27 stops receiving bug fixes in Q2 2028. Version 27 keeps
receiving security fixes until Q1 2029. The tail is nine months.

Warning: an unsupported version receives no patch for a defect and no patch for a
vulnerability. Upgrade an application that runs an end-of-life version.

## Release and support schedule

Every language shares one version line. From version 27, every language also
shares these dates.

**Version 26 is supported in PHP only.** Java, TypeScript, Go and Python have
version 26 releases, but that line is a preview, and the project promises no
patch for it. Support for those ports starts with version 27.

| Version | Release             | Bug Fixes Until | Security Fixes Until |
| :------ | :------------------ | :-------------- | :------------------- |
| 25 (*)  | December 11th, 2025 | March 31, 2026  | March 31, 2026       |
| 26 (†)  | March 31, 2026      | Q2 2027         | Q1 2028              |
| 27      | Q1 2027             | Q2 2028         | Q1 2029              |
| 28      | Q1 2028             | Q2 2029         | Q1 2030              |

(*) Version 25 was a pre-release line, and PHP is the only port that has one. It
is no longer supported, because version 26 has shipped.

(†) These dates apply to PHP only.

## Runtime requirements

Each port names the runtime versions that it supports. From version 27, the
runtime is the only column that differs between the ports.

A runtime in the version 26 row is not a support promise for a port other than PHP.
It is the runtime that the preview needs.

| Version | PHP               | Java    | Node (TypeScript) | Go    | Python |
| :------ | :---------------- | :------ | :---------------- | :---- | :----- |
| 25 (*)  | 8.4 – 8.6         | —       | —                 | —     | —      |
| 26      | 8.4.27 – 8.6 (**) | 21 – 25 | 22+               | 1.26+ | 3.14+  |
| 27      | 8.5 – 8.6         | 23 – 25 | 24.13+ (****)     | (***) | (***)  |
| 28      | 8.6+              | 25+     | (***)             | (***) | (***)  |

(*) PHP is the only port with a version 25 line. Every other port starts at
version 26.

(**) PHP 8.4.27 fixes CVE-2026-109618 and CVE-2026-109619. A Valkyrja 26 PHP
package does not install on an earlier 8.4 release.

(***) This document sets no runtime range for the version. The mark does not mean
"unsupported".

(****) Each earlier release of Node 24 refuses a part of a `multipart/form-data` body whose
field name has no quotes, and a part with both `filename` and `filename*`.

## Where each port publishes this

Each framework repository repeats the schedule in its own `README.md`, because a
consumer reads the repository, not this document. A port can also repeat it in a
`VERSIONING_AND_RELEASE_PROCESS.md` in its source tree. Search each framework
repository for that file name.

Warning: a date that changes here must change in every one of those files in the
same batch of pull requests. A stale copy tells a consumer that a version still receives
patches when it does not.
