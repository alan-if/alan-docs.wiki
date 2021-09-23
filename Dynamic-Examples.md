
Usually ALAN books and tutorials will contain code and transcripts examples, used to illustrate how to implement a specific task and providing a sample of its in-game output.

Manually editing similar code and transcript examples is not a reliable method, because its error prone.
Copying and pasting excerpts from real sample adventures and their transcripts is more reliable, but only in the short term — as times goes by, the code example might stop working if it depends on a library or extension which was updated, and the generated transcript might no longer match the actual in-game text, for the same reasons or because of internal changes to the ALAN language itself.

So, what's the solution to this problem?

Meet "Dynamic Examples and Transcripts", a novel method to ensure that code and transcript in ALAN documents always mirror the latest state of their library dependencies and the ALAN language.

# Dynamic Examples and Transcripts

When we decided to port the StdLib documentation from PDF to AsciiDoc, we realized that many examples were residual from older versions of the library and no longer worked with its latest version.
So we decided to adopt a novel approach to the problem by exploiting Asciidoctor [`include::` directive][include directive] to extract the required code and transcripts dynamically, from real source examples and their auto-generated transcripts, to ensure that every time we rebuild the documentation these snippets would mirror the current state of the library.

We named this technique "Dynamic Examples and Transcripts".

The benefits of adopting this approach is twofold:

1. Documentation code examples and transcripts will always mirror their real world usage, even if the examples sources were updated, or the library or extension they depend on were updated in the meantime.

    This "set it and forget" approach frees documentation maintainers from the burden of having to manually updated documentation examples and library excerpts, separating concerns between code and documentation entertainment (especially regarding external libraries which might be maintained by someone else than the documentation curator).

2. If a code example ceases to work due to changes in its library or extension dependencies, or due to changes in the ALAN language, the documentation toolchain will abort due to the ALAN compiler error, bringing the issues immediately to the attention of the document maintainer, who'll be able to solve the problem by updating the code examples accordingly, or contact the maintainer of the library or extension about the breaking changes.

This article will describe how this technique works, providing practical examples of its usage and implementation details.
We strongly advise all ALAN documentation maintainers to adopt this method in their AsciiDoc workflow.

# Selective Contents Inclusion

Selectively including certain parts of a source file can be done in two ways in Asciidoctor:

1. [By providing line ranges][Include Content by Line Ranges].
2. [Via tagged regions][Tagging regions].

## Including by Line Ranges

The first solution doesn't require changing the sources in any way, it's enough to provide the desired line range to import from the target source:

```asciidoc
include::lib_verbs.i[lines="1..10,15..20"]
```

but its obvious downside is that whenever the target source changes the line ranges might need to be adjusted, because the desired code snippet might have shifted up or down in the source.


## Including by Tagged Regions

The second solution is much better because it allows to tag specific regions of interest in the target sources using their native comments, which can than be imported via their tag name.

This system is already being used to handle dynamically the code examples in the _StdLib Manual_, in order to include the examples snippets from real sources, which are then compiled and run with a commands script, and then snippets of the actual game-play are included in the Manual via the same system.

Here's a real example from [`_variations1.alan`][_variations1.alan]:

```alan
--------------------------------------------------------------------------------
-- §6.1.3. DOOR
--------------------------------------------------------------------------------
-- tag::front_door[]
THE front_door ISA DOOR AT garden
  NAME front door
  DESCRIPTION ""
END THE front_door.
-- end::front_door[]
```

where the comment lines `-- tag::front_door[]` and `-- end::front_door[]` delimit the `front_door` tagged region, which is then imported into the manual (in [`StdLibMan_06.adoc`][StdLibMan_06.adoc]) via:

```asciidoc
[source,alan]
--------------------------------------------------------------------------------
include::{utf8dir}/_variations1.alan[tag=front_door]
--------------------------------------------------------------------------------
```

In the final Manual, the reader will just see a normal ALAN code block, but for us maintainers it means that whenever we change the example sources, or their output changes due library changes, the Manual is self-updated without need of any cut-&-paste operations.
It's a slightly more laborious approach, but it's worth it because it only needs to be done once (_set it and forget it_).

The obvious downside of this approach is that it requires adding the region-tags comments in the StdLib sources.
Whereas these comments are not a problem in the examples files (which either are not shared with end users, or if they are they get stripped of these comments in the release archive), adding these comments to the library sources is another issue altogether.

Our solution regarding the presence of tag-region comments in the library sources was to filter them out in the final end-user release.
This adds an extra layer of complexity, because the library sources need to be preprocessed for the end users (using `sed`), but it has already been adopted in the Alan-Docs repository, for the _The Alan Beginner's Guide_ (which extensively imports snippets from the example adventure, which is then made available to end users after stripping the tag-comments line).


# Sanitizing Sources in Releases

Here we'll describe how to strip region-tags comments from library sources and code examples before including them in release packages.

> **TBD!** — This section still needs to be written.

-------------------------------------------------------------------------------

# References

- [AsciiDoc Language Documentation]:
    + [Include Directive]
        * [Tagging regions]
        * [Include Content by Line Ranges]


[AsciiDoc Language Documentation]: https://docs.asciidoctor.org/asciidoc/latest/ "See Asciidoctor Manual"
[include directive]: https://docs.asciidoctor.org/asciidoc/latest/directives/include/ "See Asciidoctor Manual on include directive"
[Tagging regions]: https://docs.asciidoctor.org/asciidoc/latest/directives/include-tagged-regions/#tagging-regions "See Asciidoctor Manual on tagged regions inclusion"
[Include Content by Line Ranges]: https://docs.asciidoctor.org/asciidoc/latest/directives/include-lines/ "See Asciidoctor Manual on line-ranges inclusion"


[_variations1.alan]: https://github.com/AnssiR66/AlanStdLib/blob/f6d5f08fc7400c0f1aeb270ee3c2f2ef7b326bc1/extras_src/manual/_variations1.alan#L46 "View source file"
[StdLibMan_06.adoc]: https://github.com/AnssiR66/AlanStdLib/blame/f6d5f08fc7400c0f1aeb270ee3c2f2ef7b326bc1/extras_src/manual/StdLibMan_06.adoc#L372 "View source file"

<!-- EOF -->
