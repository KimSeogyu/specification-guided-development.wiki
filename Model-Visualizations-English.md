# Pele model diagrams

[한국어](https://github.com/KimSeogyu/specification-guided-development/wiki/Model-Visualizations) · [English](https://github.com/KimSeogyu/specification-guided-development/wiki/Model-Visualizations-English)

The SGD plugin already produces Pele diagrams. The image below is the committed Architecture and Order example. It is not the Parangsae model.

![Pele Architecture and Order example](https://raw.githubusercontent.com/KimSeogyu/specification-guided-development/528443351deeb944a308cfca39a1d6e55b3753c8/examples/visualization/structure.svg)

[SVG](https://raw.githubusercontent.com/KimSeogyu/specification-guided-development/528443351deeb944a308cfca39a1d6e55b3753c8/examples/visualization/structure.svg)

## Output files

The `sgd_visualize` tool and the CLI use the same IR. They produce `index.html`, `structure.svg`, `structure.mmd`, and `models.json`.

Use the SVG file in a Wiki. Download the HTML file and open it locally for model selection, zoom, and transition filters. A GitHub HTML source link does not run the viewer. The Wiki does not embed the interactive viewer.

[Compiler documentation](https://github.com/KimSeogyu/specification-guided-development/blob/528443351deeb944a308cfca39a1d6e55b3753c8/docs/compiler.md) · [Example files](https://github.com/KimSeogyu/specification-guided-development/tree/528443351deeb944a308cfca39a1d6e55b3753c8/examples/visualization)

## Parangsae models

[Open the actual Parangsae Pele diagrams](https://github.com/KimSeogyu/parangsae/wiki/Model-Visualizations-English). They use committed IR and the SDK revision that Parangsae selects. Rendering a diagram does not run TLC or prove the application correct.
