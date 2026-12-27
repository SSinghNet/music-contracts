# music-contracts

gRPC contracts shared by the music services, with generated Go code and an OpenAPI description.

| Package | Served by |
| --- | --- |
| `music.metadata.v1` | [music-metadata](https://github.com/SSinghNet/music-metadata) |
| `music.central.v1` | [music-central](https://github.com/SSinghNet/music-central) |

The web and mobile apps can generate clients from `gen/openapi/music-central.swagger.json`, which is OpenAPI 2.0.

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
go tool -modfile=tools/go.mod buf generate --template buf.gen.openapi.yaml
```

Commit `gen/` with the proto change and tag a new version. CI rejects breaking changes, so add a `v2` package for those.
