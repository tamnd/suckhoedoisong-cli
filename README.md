# suckhoedoisong

A command line for suckhoedoisong.

`suckhoedoisong` is a single pure-Go binary. It reads public suckhoedoisong data
over plain HTTPS, shapes it into clean records, and prints output that pipes
into the rest of your tools. No API key, nothing to run alongside it.

The same package is also a [resource-URI driver](#use-it-as-a-resource-uri-driver),
so a host program like [ant](https://github.com/tamnd/ant) can address
suckhoedoisong as `suckhoedoisong://` URIs.

## Install

```bash
go install github.com/tamnd/suckhoedoisong-cli/cmd/suckhoedoisong@latest
```

Or grab a prebuilt binary from the [releases](https://github.com/tamnd/suckhoedoisong-cli/releases), or run
the container image:

```bash
docker run --rm ghcr.io/tamnd/suckhoedoisong:latest --help
```

## Usage

```bash
suckhoedoisong page <path>                      # fetch one page as a record
suckhoedoisong page <path> -o json              # as JSON, ready for jq
suckhoedoisong page <path> --template '{{.Body}}'  # just the readable body text
suckhoedoisong links <path>                     # the pages it links to, one per line
suckhoedoisong --help                           # the whole command tree
```

Every command shares one output contract: `-o table|json|jsonl|csv|tsv|url|raw`,
`--fields` to pick columns, `--template` for a custom line, and `-n` to limit.
The default adapts to where output goes (a table on a terminal, JSONL in a
pipe), so the same command reads well by hand and parses cleanly downstream.

This is a fresh scaffold. It ships one example resource type, `page`, wired end
to end. Model the real suckhoedoisong records in `suckhoedoisong/` and declare their
operations in `suckhoedoisong/domain.go`; each one becomes a command, an HTTP
route, and an MCP tool at once.

## Serve it

The same operations are available over HTTP and as an MCP tool set for agents,
with no extra code:

```bash
suckhoedoisong serve --addr :7777    # GET /v1/page/<path>  returns NDJSON
suckhoedoisong mcp                   # speak MCP over stdio
```

## Use it as a resource-URI driver

`suckhoedoisong` registers a `suckhoedoisong` domain the way a program registers a
database driver with `database/sql`. A host enables it with one blank import:

```go
import _ "github.com/tamnd/suckhoedoisong-cli/suckhoedoisong"
```

Then [ant](https://github.com/tamnd/ant) (or any program that links the package)
dereferences `suckhoedoisong://` URIs without knowing anything about suckhoedoisong:

```bash
ant get suckhoedoisong://page/<path>   # fetch the record
ant cat suckhoedoisong://page/<path>   # just the body text
ant ls  suckhoedoisong://page/<path>   # the pages it links to, each addressable
ant url suckhoedoisong://page/<path>   # the live https URL
```

## Development

```
cmd/suckhoedoisong/   thin main: hands cli.NewApp to kit.Run
cli/                 assembles the kit App from the suckhoedoisong domain
suckhoedoisong/                the library: HTTP client, data models, and domain.go (the driver)
docs/                tago documentation site
```

```bash
make build      # ./bin/suckhoedoisong
make test       # go test ./...
make vet        # go vet ./...
```

## Releasing

Push a version tag and GitHub Actions runs GoReleaser, which builds the
archives, Linux packages, the multi-arch GHCR image, checksums, SBOMs, and a
cosign signature:

```bash
git tag v0.1.0
git push --tags
```

The Homebrew and Scoop steps self-disable until their tokens exist, so the first
release works with no extra secrets.

## License

Apache-2.0. See [LICENSE](LICENSE).
