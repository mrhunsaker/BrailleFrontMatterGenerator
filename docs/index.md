# Braille Front Matter Generator

A project description for a proposed JavaFX desktop application intended to replace front-matter generation functions that were available in BrailleBlaster v1. The current repository does not yet contain buildable application source.

[Source repository](https://github.com/mrhunsaker/BrailleFrontMatterGenerator)

## Purpose

Braille transcription workflows commonly require standardized front matter before the body of a document. This project aims to provide a dedicated GUI for generating that material without depending on the removed BrailleBlaster v1 functions.

The repository's current README provides only a short project description. Detailed feature lists, supported input/output formats, exact field requirements, build instructions, and supported Java/JavaFX versions are not documented there yet. This guide therefore describes the stated purpose and points users to the source rather than inventing UI steps or output behavior.

## Getting started

1. Open the [repository](https://github.com/mrhunsaker/BrailleFrontMatterGenerator) and review its current source files and any release assets.
2. Check the project build configuration to identify the required JDK and JavaFX dependencies.
3. If a packaged release is available, follow its included instructions; otherwise use the build method defined by the project configuration.
4. Test generated front matter against the intended Braille production workflow before using it for a production transcription.

## Validation

Before distributing generated files, verify that names, titles, pagination or volume details, and any other required front-matter elements match the source document and applicable transcription standards. The generator should be treated as a productivity aid; the resulting document still requires review by a qualified transcriber or proofreader.

## Contributing documentation

Useful additions to this guide as the project develops include a screenshot-free step-by-step workflow, a field reference, supported output formats, build/run commands, and representative sample output. Report problems through the [GitHub repository](https://github.com/mrhunsaker/BrailleFrontMatterGenerator).

## Current source status

- [Source and implementation status](source-status.md) — the repository currently contains a project description but no buildable JavaFX source or release artifact.
