**English** · [Русский](README.ru.md)

# Mermaid diagrams as Markdown attachments

This is a GitHub copy of [hmajid2301’s Markdown converter](https://gitlab.com/hmajid2301/markdown-mermaid-to-images). The original tool renders each fenced `mermaid` block as a PNG. I [adapted the output for the mark converter](https://github.com/gulldan/markdown-mermaid-to-images/commit/c82887d76f35b146316f0adfe8abda6db10e405a) so it can pick up each image as an attachment.

This is the PNG the converter produced from the request and response in the [sample file](tests/data/example.md). A reader can see the exchange even if their Markdown viewer cannot render Mermaid.

<img src="docs/preview/request.png" width="380" alt="The client sends a POST request. Flask responds with HTTP 400 Validation Error.">

## What changes in the file

The [sample Markdown](tests/data/example.md) contains two graphs, a sequence diagram and a JSON block. The converter renders the three diagrams and leaves the JSON as code.

For each image, the [Python implementation](src/markdown_mermaid_to_images/cli.py#L256-L275) adds an attachment declaration at the top of the document and an image reference where the diagram was. With a shortened filename, the pair looks like this.

```markdown
<!-- Attachment: output/diagram.png -->

![Image](attachment://output/diagram.png)
```

Actual filenames use a random identifier. The [original test fixture](tests/data/expected/example.md) still shows plain PNG paths. The attachment links require a reader that understands `attachment://`.

## Convert the sample

Use a fresh checkout with [uv](https://docs.astral.sh/uv/), Pandoc and Mermaid CLI (`mmdc`) on your path. Run from the repository root. The tool writes and removes a temporary `input.mmd` in the working directory. If it cannot find `mmdc`, it tries to install it with npm under your home directory.

```bash
mkdir output
uv run --no-project --with . markdown_mermaid_to_images --file tests/data/example.md --output output
```

Look in `output/` for `example.md` and three PNGs. Use a separate output directory for each run. The folder mode flattens paths, so two files with the same name can overwrite each other.

[Package metadata](setup.py) uses [README.rst](README.rst) as the original package description. [Apache License 2.0](LICENSE)
