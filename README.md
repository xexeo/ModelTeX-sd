![ModelTeX-sd](logo.svg)

# ModelTeX-sd

**In development.** System Dynamics diagrams for LaTeX/TikZ on [ModelTeX-base](https://github.com/xexeo/ModelTeX-base) 0.6.5 or later. Draw causal loop diagrams and stock and flow diagrams. Select `notation=vensim` or `notation=stella` for the same model declarations, and use `monochrome` for black-and-white figures.

- [Project site](https://xexeo.github.io/ModelTeX-sd/) · [Português](https://xexeo.github.io/ModelTeX-sd/pt/)
- [Manual and examples](docs/manual.pdf)
- [OASIS XMILE 1.0](https://docs.oasis-open.org/xmile/xmile/v1.0/xmile-v1.0.html), sections 4–6 for the variables and views that inform the SFD vocabulary. The package is a diagram authoring tool.

## Specialized stock diagrams

Use `stock type=queue`, `stock type=oven` or `stock type=conveyor` on `\SDStock`. The same declarations produce separate symbols in the Stella/iThink profile or labelled levels in the Vensim profile. See the [shared example](sd-sfd-specialized.tex).

## Build and verify

Keep the generated `modeltex-sd.sty` and the ModelTeX-base distribution on your TeX search path. The `.dtx` is the source of the implementation, manual, tests and examples.

```sh
latex modeltex-sd.ins
pdflatex -halt-on-error modeltex-sd-tests.tex
lualatex -halt-on-error modeltex-sd-tests.tex
pdflatex -halt-on-error modeltex-sd.dtx
lualatex -halt-on-error modeltex-sd.dtx
```

## License

Geraldo Xexéo. LaTeX Project Public License 1.3c or later.
