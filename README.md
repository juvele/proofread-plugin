# proofread-plugin

> **Status: learning project, in active development.**
> This plugin was built as a course exercise. It is not a production tool.
> Errors will occur. Always review the output manually before using any
> corrections in published work.

A Claude Code plugin that proofreads Finnish and English text for grammar
and typo errors without changing style, terminology, or content. Designed
for journalists working bilingually.

## What it does

The plugin adds a single slash command, `/proofread-plugin:proofread`, that:

- Corrects clear typos and grammar errors
- Leaves style, word choice, sentence structure, and quotations untouched
- Preserves established terminology, proper nouns, and URLs
- Flags uncertain cases instead of guessing
- Returns a change log alongside the corrected text

## What it does not do

- It does not rewrite or improve style
- It does not translate
- It does not correct quotations (the original error belongs to the source)
- It does not invent grammar rules to justify corrections (when working as
  intended)

## Known limitations

This is a learning project. The following limitations have been observed
during testing and may or may not be addressed in future versions:

- **Finnish morphology is unreliable.** The plugin sometimes flags
  Finnish inflection errors correctly, sometimes corrects them
  incorrectly, and sometimes misses them entirely. When in doubt,
  it should flag rather than correct, but this is not guaranteed.

- **Silent hallucinations are possible.** The plugin may occasionally
  introduce changes to the corrected text that are not listed in the
  change log. This is a fundamental limitation of large language models,
  not a bug specific to this plugin. Always compare the corrected text
  to the original word by word — do not rely on the change log alone.

- **Output varies between runs.** The same input may produce slightly
  different output on different runs. This is normal LLM behaviour
  and not a sign that something is broken.

- **English performs more reliably than Finnish.** Mechanical English
  errors (typos, basic grammar) are detected more consistently than
  Finnish equivalents.

## How to use responsibly

Treat the plugin as a second pair of eyes, not a replacement for
proofreading. Concretely:

1. Run the plugin on the text you want to check.
2. Read the corrected output side by side with the original.
3. Verify each change in the change log against the corresponding
   line in the original.
4. Look for changes that are not listed in the change log — these
   are the most dangerous because they are silent.
5. Make the final decision yourself.

## Installation

(Instructions will be added once the plugin is published to a marketplace
or GitHub repository.)

## Background

This plugin was built as part of the Knight Center course
*Advanced Prompt Engineering for Journalists* (Module 2, Joe Amditis,
spring 2026). It is a learning artefact: the production version of any
bilingual proofreading workflow lives elsewhere and is treated as a
separate project.

## License

MIT
