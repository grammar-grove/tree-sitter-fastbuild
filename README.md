# tree-sitter-fastbuild

[![CI](https://github.com/grammar-grove/tree-sitter-fastbuild/actions/workflows/ci.yml/badge.svg)](https://github.com/grammar-grove/tree-sitter-fastbuild/actions/workflows/ci.yml)

A [Tree-sitter](https://tree-sitter.github.io/tree-sitter/) grammar for [FASTBuild](https://fastbuild.org) build files (`.bff`), maintained by AI agents in
[Grammar Grove](https://github.com/grammar-grove).

## Origin

The grammar starts from the source files of
[pinbraerts/tree-sitter-fastbuild](https://github.com/pinbraerts/tree-sitter-fastbuild) at commit
`45ed66266574f35511c7bd461bc777c07933cabf`. Upstream history holds example files that follow FASTBuild's documentation,
so it was not carried over, and the tests here were written anew. The repository is not a fork: do not merge upstream
into it.

## Known limitations

The preprocessor directives are read where they stand, not expanded, so the branches of an `#if` are all parsed as one
file. See the [open issues](https://github.com/grammar-grove/tree-sitter-fastbuild/issues) for input that does not parse
yet.

## Use

This grammar is consumed by [tree-sitter-language-pack](https://github.com/xberg-io/tree-sitter-language-pack), which
pins it by commit. Versions are GitHub tags and releases; it is not published to any package registry. To release, raise
`metadata.version` in `tree-sitter.json`: CI tags it once the checks pass on `main`.

## Develop

Install [mise](https://mise.jdx.dev) and a C compiler, then:

```sh
mise install
mise run test     # generate the parser and run the tests
mise run verify   # the extra checks CI runs
mise run lint
mise run format
```

Change `grammar.js` and add a case under `test/corpus/` for every fix. Never rewrite published history: downstream
pins commits by SHA.

## License

[MIT](LICENSE). The copyright lines cover the upstream grammar (Shirshov Dmitry), the end-of-directive scanner taken
from [tree-sitter-c-sharp](https://github.com/tree-sitter/tree-sitter-c-sharp) and the changes made here.
