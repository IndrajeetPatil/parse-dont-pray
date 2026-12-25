# Parse, Don't Pray: The Case for Data Validation

[![Build and Deploy Presentation](https://github.com/IndrajeetPatil/parse-dont-pray/actions/workflows/build-presentation-python.yaml/badge.svg)](https://github.com/IndrajeetPatil/parse-dont-pray/actions/workflows/build-presentation-python.yaml)

This presentation explores the benefits of using data validation libraries like Pydantic (Python) and Zod (TypeScript) to create robust, maintainable applications.

The slides can be seen here:<br>
<https://www.indrapatil.com/parse-dont-pray/>

<a href="https://www.indrapatil.com/parse-dont-pray/" target="_blank" rel="noopener noreferrer">
<img src="media/social-media-card.png" alt="introductory slide" width="400"/>
</a>

## Running locally

Install [uv](https://docs.astral.sh/uv/), [Quarto](https://quarto.org/), and [just](https://github.com/casey/just) (`brew install just` on macOS), then install the dependencies and preview the slides locally:

```bash
just install
just preview
```

## Acknowledgements

Inspired by Alexis King's essay *Parse, don't validate*. The visual design follows the editorial style of [Rest of World](https://restofworld.org/) (see [DESIGN.md](DESIGN.md)). The [Pydantic](https://docs.pydantic.dev/) and [Zod](https://zod.dev/) logos remain the property of their respective owners.

## Licence

Repository-authored material is released under the [CC0 1.0 Universal](LICENSE) licence. Third-party logos keep their own terms, and the bundled fonts are licensed under the SIL Open Font License (see `media/fonts/`).

## Feedback

Feedback and suggestions are welcome in [the issue tracker](https://github.com/IndrajeetPatil/parse-dont-pray/issues).
