# Pele model diagrams

[한국어](https://github.com/KimSeogyu/specification-guided-development/wiki/Model-Visualizations) · [English](https://github.com/KimSeogyu/specification-guided-development/wiki/Model-Visualizations-English)

The SGD plugin renders model IR with Pele to show structure and transitions. The diagram below combines the committed Architecture and Order examples from this repository. A separate link below provides the actual Parangsae models.

![Pele Architecture and Order example](https://raw.githubusercontent.com/KimSeogyu/specification-guided-development/528443351deeb944a308cfca39a1d6e55b3753c8/examples/visualization/structure.svg)

[SVG](https://raw.githubusercontent.com/KimSeogyu/specification-guided-development/528443351deeb944a308cfca39a1d6e55b3753c8/examples/visualization/structure.svg)

## Output files

The `sgd_visualize` tool and CLI generate `index.html`, `structure.svg`, `structure.mmd`, and `models.json` from the same IR. SVG provides a static diagram for documentation; HTML provides an offline model explorer.

This Wiki displays the SVG output. Download the HTML file for model selection, zoom, and transition filters. Open that file in a browser to run the explorer; GitHub links to HTML files display their source.

[Compiler documentation](https://github.com/KimSeogyu/specification-guided-development/blob/528443351deeb944a308cfca39a1d6e55b3753c8/docs/compiler.md) · [Example files](https://github.com/KimSeogyu/specification-guided-development/tree/528443351deeb944a308cfca39a1d6e55b3753c8/examples/visualization)

## Parangsae models

The [Parangsae model diagrams](https://github.com/KimSeogyu/parangsae/wiki/Model-Visualizations-English) use committed IR and the SDK revision selected by that project. Read each diagram with its source revision, and consult the corresponding TLC record for model-verification results.
