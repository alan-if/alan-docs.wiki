[![Document status][status badge]][status link]

Reference documentation about the adopted strategy for publishing and updating documents on the ALAN Docs website:

- https://git.io/alan-docs

> **JOIN THE DISCUSSION** on the strategies presented in this document by visiting **[Discussions » Policies]**.

-----

**Table of Contents**

<!-- MarkdownTOC autolink="true" bracket="round" autoanchor="false" lowercase="only_ascii" uri_encoding="true" levels="1,2,3" -->

- [Introduction](#introduction)
- [The Website](#the-website)
- [The Repository](#the-repository)

<!-- /MarkdownTOC -->

-----

# Introduction

Since April 2021, the [ALAN Docs website] has become the official site of reference for any ALAN-related documentation, where Alan users can download the documents in various formats.

Since 2018, the [ALAN Docs repository] is the official repository for developing and maintaining ALAN-related documentation, in AsciiDoc format.
Most of the original documents, previously written in Word or HTML, have already been ported to AsciiDoc.

The website actually stores the document files (mainly in PDF and HTML) built from the AsciiDoc sources found in the repository, or taken from other projects.

This documents describes the strategy and technical aspects of updating the documents on the website, from within the source repository, as well as the policies regarding documents from other sources, linking to external documents, etc.

<!---------------------------------------------------------------------------->

# The Website

The [ALAN Docs website] is hosted through the [GitHub Pages] service, using the [Jekyll] CMS (markdown based).
The website is reachable via the following URLs:

- https://alan-if.github.io/alan-docs
- https://git.io/alan-docs (posh link alias)

Website contents are served from the [`published`][published] branch of the repository, which is an orphan branch.


<!-- MarkdownTOC:excluded -->
## TODO

This section needs to expand on:

- [ ] orphan branches:
    + [ ] explain how the `published` orphan branch differs from the other (normal) branches of the repository (or maybe this should go in the repository section?).
    + [ ] add links to orphan branch documentation/articles (non found on Git website and book).
- [ ] third party documents:
    + [ ] what's the policy for documents created elsewhere? (e.g. the StdLib Documentation is build within the StdLib repository, because it needs access to the library sources and examples)
        * [ ] linking vs hosting — if a third party document is still actively developed, should we host it or just link to it?
    + [ ] should third party documents be discussed here or in a dedicated section?

<!-- MarkdownTOC:excluded -->
## References

- [GitHub Pages website][GitHub Pages]
- [GitHub Docs » GitHub Pages Documentation]

<!---------------------------------------------------------------------------->

# The Repository

> **TBD!**

<!-- MarkdownTOC:excluded -->
## TODO

This section needs to cover:

- [ ] How publishing from the repository to the `published` orphan branch works (technical aspects, etc.).
- [ ] _ALAN Manual_ Beta vs Alpha editions (and branches).

<!-----------------------------------------------------------------------------
                               REFERENCE LINKS
------------------------------------------------------------------------------>

[ALAN Docs repository]: https://github.com/alan-if/alan-docs
[ALAN Docs website]: https://alan-if.github.io/alan-docs/

[published]: https://github.com/alan-if/alan-docs/tree/published "View 'published' branch of alan-docs repository"
[Discussions » Policies]: https://github.com/alan-if/alan-docs/discussions/categories/policies "View category"

<!-- GitHub Pages -->

[GitHub Pages]: https://pages.github.com "Visit GitHub Pages website"
[GitHub Docs » GitHub Pages Documentation]: https://docs.github.com/en/pages

<!-- 3rd party tools and services -->

[Jekyll]: https://jekyllrb.com/

<!-- badges -->

[status badge]: https://img.shields.io/badge/status-WIP_Draft-orange "This document is still work in progress"
[status link]: https://github.com/alan-if/alan-docs/discussions/125

<!-- EOF -->
