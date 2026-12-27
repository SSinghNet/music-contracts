# music-contracts

Protobuf contracts for the music services. Generated Go code is committed so consumers can import it.

- `proto`: the contracts
- `gen`: generated code. Never edit it by hand
- `tools`: pinned versions of buf and its plugins, kept apart so consumers do not inherit them

## Commands

```sh
go tool -modfile=tools/go.mod buf lint
go tool -modfile=tools/go.mod buf format -w
go tool -modfile=tools/go.mod buf generate
go tool -modfile=tools/go.mod buf generate --template buf.gen.openapi.yaml
go vet ./...
```

Never change or reuse a field number. Never make a breaking change to a published package.

## Comments and decisions

- Write no comments in code. This includes doc comments, TODOs and commented-out code. Generated files in `gen` and `buf.lock` are exempt. The only other exceptions are functional directives such as `//go:build` and generated markers such as `// indirect` in `go.mod`.
- Use names and tests to make code clear. Check protos with `grep -rnE '(^|[[:space:]])//|/\*' --include='*.proto' .`, which should print nothing but directives.
- Record why a decision was made in `docs/adr/NNNN-title.md`, with Status, Context, Decision and Consequences. Write one only for a real decision.
- Never invent a reason. If the reason is not in the code, history or an ADR, ask.
- Read the relevant ADRs before changing behaviour they cover.
