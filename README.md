# Compare an MVR stage lighting design with a DMX patch CSV

Run offline MVR patch validation against a CSV, match fixtures and check DMX overlaps. The CLI leaves the live console alone.

## Which DMX slots collide?

Three fixtures match by UUID or an explicit mapping. The update overlaps slots 5–8 in universe 1, so the original handoff stays intact. This example uses synthetic inputs.

[handoff.csv](examples/verified/lighting/sample/handoff.csv) · [review-rejected.json](examples/verified/lighting/sample/review-rejected.json) · [Check results](examples/verified/lighting/sample/workflow-result.json) · [How it works](examples/verified/lighting/README.md)

Reconcile a grandMA3 Patch2PDF CSV with MVR fixtures using explicit mapping. Read single-break GDTF mode footprints to detect understated DMX ranges and hidden overlaps.

agent-domain-lighting 0.1.0a3 is an experimental alpha. This source distribution is maintained from the [Agent Domain Platforms monorepo](https://github.com/agent-domain-platforms/agent-domain-platforms) and uses the same package and public release archives.

[Input limits and commands](packages/lighting/README.md) · [Agent guide](skills/mvr-dmx-patch/SKILL.md) · [Machine-readable index](capabilities.json)

## Check your inputs

Use [first-check.json](first-check.json) to compare your files with this version's supported inputs.
The [online guide](https://agent-domain-platforms.github.io/agent-domain-platforms/tasks/lighting/#your-files) also links to the release and examples.
Before opening files, run the version check in the JSON guide. Stop if
`/version` is missing or differs from
`0.1.0a3`.

For a local trial, start with these synthetic source files. Source digests in the JSON guide cover the
originals. Use fresh copies and review all conditions before running each command.

- [examples/design.mvr](packages/lighting/examples/design.mvr) → venue-design.mvr. Copy the MVR 1.6 archive unchanged for import-mvr. It supplies the fixture UUIDs and design locations.
- [examples/field-ok.csv](packages/lighting/examples/field-ok.csv) → venue-patch.csv. Copy the UTF-8 field CSV unchanged for import-patch. The address and footprint are measured in DMX slots within one universe.
- [examples/mapping.json](packages/lighting/examples/mapping.json) → fixture-map.json. Keep the map for propose --mapping fixture-map.json after both imports. The sample's front-02 row has no UUID. Stop if a row cannot be matched to a unique MVR UUID.

## Check the example offline

Use Python 3.12 at the root of this checkout. These commands show requirements and compare the bundled files with the saved receipt. They need no package installation.

```sh
python tools/try_workflow.py lighting --plan
python tools/try_workflow.py lighting --verify examples/verified/lighting/sample
```

### Run from this source tree

With Python 3.12 and a trusted checkout, run these commands from its root. The first creates a new directory. All three run offline, without installing the package.

```sh
python -I -S -B tools/try_workflow.py lighting --checkout --out local-lighting
python -I -S -B tools/try_workflow.py lighting --verify local-lighting
python -I -S -B tools/try_workflow.py lighting --summary local-lighting
```

To work on your own inputs, use `python -I -S -B tools/source_cli.py lighting --help` and check the [supported profile](packages/lighting/README.md).

### Repeat the workflow with the release archive

Use a fresh output directory. The run downloads and checks the archive, installs dependencies temporarily and writes local files. It uploads nothing.

```sh
python tools/try_workflow.py lighting --out trial-lighting
python tools/try_workflow.py lighting --verify trial-lighting
python tools/try_workflow.py lighting --summary trial-lighting
```

The summary checks the bundled run locally. It leaves out personal paths and file contents. You can [report an outcome or a blocker](https://github.com/agent-domain-platforms/agent-domain-platforms/issues/new?template=workflow.yml). Reports are public. Omit private files, paths and personal details. Agents need user permission to post.

## Try the included example

After installation, start at the root of this checkout.

```sh
cd packages/lighting
python examples/run_demo.py demo-output
```

Use a fresh output directory. The demo exercises a valid patch and a rejected update.

## Existing-tool integration example

[Match an MVR design to the handoff CSV with pymvr](https://agent-domain-platforms.github.io/agent-domain-platforms/integrations/pymvr-lighting/) provides runnable source, tested versions and explicit interoperability limits. The maintainers publish the [example source](https://github.com/agent-domain-platforms/agent-domain-platforms/tree/main/integrations/pymvr-lighting) separately from this release snapshot.

## Supported inputs

- MVR 1.6 scene fixtures in the supported single-break profile
- UTF-8 field CSV with field_id, uuid, name, universe, address and footprint, plus optional explicit mapping
- Supported Patch2PDF CSV and explicit mapping with compatible MVR fixture types and modes

## Compose operations

- Compare two patch validations against one MVR design.
- Experimental. Find contiguous free DMX slots within one universe.
- Reconcile a grandMA3 Patch2PDF CSV with MVR fixtures using explicit mapping.
- Experimental — Read single-break GDTF mode footprints to detect understated DMX ranges and hidden overlaps.
- Import both files, resolve fixture identity, inspect the proposed patch and export the review.
- Check a rejected update, recover the prior receipt and verify the committed CSV.

The [CLI reference and worked examples](packages/lighting/README.md) show how to pass state, validation, artifact and operation references between commands. The [capability contract](packages/lighting/src/adp_lighting/capabilities.json) defines the exact request and response fields. The [platform overview](https://github.com/agent-domain-platforms/agent-domain-platforms/blob/97a2e0eb0d74e0ac1db9382f36e0e327d1e75ee8/docs/tasks/lighting.md) describes release verification.

### Choose another workflow in these cases

- Physical transform merging, multi-break or multi-patch fixtures, unsupported modes or live console control

## Install a verified release

Use Python 3.11 or newer in a fresh virtual environment. Writing an artifact requires an existing local output directory with hard link support.

Download the Python wheel listed below. Check its SHA-256 against the [published checksums](https://github.com/agent-domain-platforms/agent-domain-platforms/releases/download/v0.1.0-alpha.10/SHA256SUMS) and [release manifest](https://github.com/agent-domain-platforms/agent-domain-platforms/releases/download/v0.1.0-alpha.10/release-manifest.json). Run these commands in an activated virtual environment. Adjust the archive path to match its download location.

```sh
python -m pip install ./agent_domain_lighting-0.1.0a3-py3-none-any.whl
adp-lighting capabilities
```

| Archive | SHA-256 |
| --- | --- |
| [agent_domain_lighting-0.1.0a3-py3-none-any.whl](https://github.com/agent-domain-platforms/agent-domain-platforms/releases/download/v0.1.0-alpha.10/agent_domain_lighting-0.1.0a3-py3-none-any.whl) | `b9721d39b42eab40bb955048a62cafab8dafccb55f4fd210d58e05b9c2d4de2e` |
| [agent_domain_lighting-0.1.0a3.tar.gz](https://github.com/agent-domain-platforms/agent-domain-platforms/releases/download/v0.1.0-alpha.10/agent_domain_lighting-0.1.0a3.tar.gz) | `58cc2c56d0e3bb3ffaf9d8d9283d0a022ebcfa3c0c4dba0699f879ce984e5368` |

[Canonical release](https://github.com/agent-domain-platforms/agent-domain-platforms/releases/tag/v0.1.0-alpha.10)

## Test this checkout

Use Python 3.11 or newer in a fresh virtual environment. Writing an artifact requires an existing local output directory with hard link support. Start at the root of the checkout.

```sh
cd packages/lighting
python -m pip install . pytest
python -m pytest -q
```

See the [package README](packages/lighting/README.md) for setup and the [domain index](capabilities.json) for machine-readable release information.

## Source and contributions

Package code, capability data, tests and fixtures come from the tagged release. The [reviewed setup guide](https://github.com/agent-domain-platforms/agent-domain-platforms/blob/19b845fbe2f8b7c17875456193a65ed743322352/packages/lighting/README.md) may contain later documentation fixes. Contribute changes to the [canonical monorepo](https://github.com/agent-domain-platforms/agent-domain-platforms/blob/main/CONTRIBUTING.md) under packages/lighting. The [source manifest](source-manifest.json) records source commits and file digests. To regenerate, use the recorded version of the [generator](https://github.com/agent-domain-platforms/agent-domain-platforms/blob/main/tools/build_domain_distributions.py) in a canonical checkout with the referenced tags and run the following from its root. Replace new-output-directory with a path that does not exist.

```sh
python tools/build_domain_distributions.py --domain lighting --output new-output-directory
```

The generated checkout is under lighting-patch in the output directory. Generation uses local Git objects.

[Apache-2.0 license](LICENSE) · [Package third-party notices](packages/lighting/THIRD_PARTY_NOTICES.md)
