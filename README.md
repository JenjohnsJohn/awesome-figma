# awesome-figma

Figma resources and an evaluation exercise.

**Developer preview · MIT**

## Reference shelf

- [developers.figma.com](https://developers.figma.com/)
- [help.figma.com](https://help.figma.com/)
- [figma/plugin-samples](https://github.com/figma/plugin-samples)
- [figma/code-connect](https://github.com/figma/code-connect)

## Practical comparison

Use a disposable component library to map a button variant to code. Rename a property and inspect the resulting mismatch.

Compare manually written usage snippets with a maintained code mapping.

Record both implementations, input fixtures, exact versions and observed results in a pull request. The [resource file](resources.json) is searchable with `python3 check.py keyword`. Checks validate local formatting and README coverage. External availability and versions need separate review.

## Check locally

```sh
python3 check.py
```

See [next steps](ROADMAP.md) and [contribution guidance](CONTRIBUTING.md).
