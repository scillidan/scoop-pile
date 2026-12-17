# scoop-pile

[![Tests](https://github.com/scillidan/scoop-pile/actions/workflows/ci.yml/badge.svg)](https://github.com/scillidan/scoop-pile/actions/workflows/ci.yml) [![Excavator](https://github.com/scillidan/scoop-pile/actions/workflows/excavator.yml/badge.svg)](https://github.com/scillidan/scoop-pile/actions/workflows/excavator.yml)

Manifests meeting the official criteria will be upstreamed via PR and removed from this bucket upon merge.

## Usage

```pwsh
scoop bucket add pile https://github.com/scillidan/scoop-pile
scoop install pile/<app>
```

```pwsh
# Optional
scoop config virustotal_api_key <key>
scoop virustotal <app>
```
