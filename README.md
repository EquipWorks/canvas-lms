<p align="center">
  <a href="https://equipworks.org">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/EquipWorks/.github/main/banners/canvas-lms-dark.webp">
      <img src="https://raw.githubusercontent.com/EquipWorks/.github/main/banners/canvas-lms-light.webp" width="100%" alt="Church4Christ Learning — Canvas Edition, an EquipWorks project">
    </picture>
  </a>
</p>

# Church4Christ Learning — Canvas Edition

<p align="center">
  <a href="doc/church4christ/deployment.md"><b>Operations guide</b></a> ·
  <a href="https://github.com/EquipWorks/church4christ">Church4Christ</a> ·
  <a href="https://github.com/instructure/canvas-lms">Original Canvas LMS</a> ·
  <a href="https://equipworks.org">EquipWorks</a>
</p>

[![License: AGPL v3](https://img.shields.io/badge/license-AGPL--3.0-317c67?labelColor=143c35)](LICENSE)
[![Based on Canvas LMS](https://img.shields.io/badge/based%20on-Canvas%20LMS-416889?labelColor=143c35)](https://github.com/instructure/canvas-lms)

**The Canvas LMS server behind the optional Learning module of [Church4Christ](https://github.com/EquipWorks/church4christ), run as its own service.**

> **Church4Christ derivative notice:** This repository is a modified version of
> Canvas LMS, which is developed and maintained by Instructure, Inc. It is not
> affiliated with, sponsored by, or endorsed by Instructure, Inc. See
> [CHURCH4CHRIST_NOTICE.md](CHURCH4CHRIST_NOTICE.md) for upstream provenance,
> licensing obligations, the dated changes, and the non-affiliation notice.

## What this edition changes

It remains Canvas LMS under GNU AGPLv3, preserves the upstream Instructure, Inc.
copyright and license notices, and is based on exact upstream commit
[`1c9f0bb8013ed69c4f2efe11fd483025469b7e6c`](https://github.com/instructure/canvas-lms/commit/1c9f0bb8013ed69c4f2efe11fd483025469b7e6c).

The Church4Christ-specific layer deliberately uses supported Canvas extension
points rather than patching course or submission behavior:

* Canvas Theme Editor `BrandConfig` supplies the Church4Christ visual theme and
  regenerates branded descendants through Canvas's native workflow.
* An account-level Help link prominently offers the exact Corresponding Source
  required for a deployed modified network service under GNU AGPLv3.
* A deployment task validates the public HTTPS source URL, preserves effective
  default Help links, and applies the configuration idempotently.
* Canvas stays a separate service with its own PostgreSQL, Redis/job state,
  uploaded files, secrets, backups, restores, and upstream-update lifecycle.

Read [the Church4Christ Canvas operations guide](doc/church4christ/deployment.md)
before deployment and keep
[the dated modification and source-offer notice](CHURCH4CHRIST_NOTICE.md) with
every corresponding-source release.

| Church4Christ learner experience | Provider connection administration |
|---|---|
| [![Genesis 1 course in the Church4Christ learner experience](https://raw.githubusercontent.com/EquipWorks/church4christ/main/docs/images/learning/genesis-1-en.png)](https://github.com/EquipWorks/church4christ/blob/main/docs/features/learning.md) | [![Canvas and Google Classroom provider administration](https://raw.githubusercontent.com/EquipWorks/church4christ/main/docs/images/learning/admin-overview.png)](https://github.com/EquipWorks/church4christ/blob/main/docs/features/learning.md) |

## Canvas LMS

Canvas is a modern, open-source [LMS](https://en.wikipedia.org/wiki/Learning_management_system)
developed and maintained by [Instructure Inc.](https://www.instructure.com/) It is released under the
AGPLv3 license for use by anyone interested in learning more about or using
learning management systems.

[Please see our main wiki page for more information](http://github.com/instructure/canvas-lms/wiki)

### Installation

Detailed instructions for installation and configuration of Canvas are provided
on our wiki.

 * [Quick Start](http://github.com/instructure/canvas-lms/wiki/Quick-Start)
 * [Production Start](http://github.com/instructure/canvas-lms/wiki/Production-Start)

## Contributing

Ideas and problems about this edition and the Learning module are welcome in the
[Church4Christ issues](https://github.com/EquipWorks/church4christ/issues). Improvements to Canvas itself belong in the
[original project](https://github.com/instructure/canvas-lms).

## Security

Please report a security problem in the Church4Christ changes privately, through
[GitHub's private report form](https://github.com/EquipWorks/canvas-lms/security/advisories/new),
not in a public issue. Problems in Canvas itself go to Instructure, as
[`SECURITY.md`](SECURITY.md) explains.

## License

GNU Affero General Public License v3.0. See [`LICENSE`](LICENSE) and
[`COPYRIGHT`](COPYRIGHT), which keep Instructure's notices.

## About EquipWorks

Church4Christ Learning — Canvas Edition is a project of [EquipWorks](https://equipworks.org), an AI-native Christian technology ministry that equips churches, Christian ministries, and individuals with free and open-source technology to serve God’s Kingdom. EquipWorks is in its organizational formation stage.

[All projects](https://equipworks.org/portfolio) · [How we work](https://equipworks.org/how-we-work) · [Get involved](https://equipworks.org/get-involved)
