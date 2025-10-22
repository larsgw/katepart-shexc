# ShExC for Kate

This extension provides editing and syntax highlighting support for the [ShExC file format](https://www.wikidata.org/wiki/Q130868730) of [ShEx](https://shex.io/) to the [Kate](https://kate-editor.org/) text editor and the KDE/KatePart [Syntax Highlighting Engine](https://invent.kde.org/frameworks/syntax-highlighting).

![Syntax highlighted version of example.shex](docs/example.svg)

See [`docs/example.shex`](docs/example.shex).

## Installation

- Identify the directory in which custom syntax highlighting files are located. See [the corresponding section of Chapter 6](https://docs.kde.org/stable5/en/kate/katepart/highlight.html#katehighlight-xml-format) of [The KatePart Handbook](https://docs.kde.org/stable5/en/kate/katepart/). On Linux this is usually `$HOME/.local/share/org.kde.syntax-highlighting/syntax/`.

- Download [`shexc.xml`](shexc.xml) and copy it into the aformentioned directory.

- You may need to register the file type with Kate ("Settings" > "Configure Kate" > "Open/Save" > "Modes & Filetypes").

- Restart Kate. Alternatively, press <kbd>F7</kbd>, type `reload-highlighting`, and press enter.
