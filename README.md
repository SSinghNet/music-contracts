# music-contracts

gRPC contracts shared by the music services, with generated Go code.

| Package | Served by |
| --- | --- |
| `music.metadata.v1` | [music-metadata](https://github.com/SSinghNet/music-metadata) |

```sh
go get github.com/SSinghNet/music-contracts
```

```go
import metadatav1 "github.com/SSinghNet/music-contracts/gen/go/music/metadata/v1"
```

## Change a contract

Edit the files in `proto/`, then run:

```sh
go tool -modfile=tools/go.mod buf lint
go tool -modfile=tools/go.mod buf generate
```

Commit `gen/` with the proto change and tag a new version. CI rejects breaking changes, so add a `v2` package for those.
