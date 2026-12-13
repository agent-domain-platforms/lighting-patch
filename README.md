# Compare an MVR stage lighting design with a DMX patch CSV

Reconcile an MVR fixture list with a venue patch by UUID or explicit mapping. Check DMX address conflicts and export a verified CSV with a local Python CLI. The workflow runs offline and sends no commands to a console.

agent-domain-lighting 0.1.0a1 is an experimental alpha. This source distribution is maintained from the [Agent Domain Platforms monorepo](https://github.com/agent-domain-platforms/agent-domain-platforms) and uses the same package and public release archives.

## Try the included example

After installation, start at the root of this checkout.

```sh
cd packages/lighting
python examples/run_demo.py demo-output
```

Use a fresh output directory. The demo exercises a valid patch and a rejected update.

## Supported inputs

- MVR 1.6 scene fixtures in the supported single-break profile
- UTF-8 field CSV with field_id, uuid, name, universe, address and footprint, plus optional explicit mapping

## Compose operations

- Import both files, resolve fixture identity, inspect the proposed patch and export the review.
- Check a rejected update, recover the prior receipt and verify the committed CSV.

The [CLI reference and worked examples](packages/lighting/README.md) show how to pass state, validation, artifact and operation references between commands. The [capability contract](packages/lighting/src/adp_lighting/capabilities.json) defines the exact request and response fields. The [platform overview](https://github.com/agent-domain-platforms/agent-domain-platforms/blob/a17a11d8a16fa0d82dbd6ec70ff1261b13236445/docs/tasks/lighting.md) describes release verification.

### Choose another workflow in these cases

- The task requires a physical transform merge, multipatch fixtures, extracting a GDTF footprint or live console control

## Install a verified release

Use Python 3.11 or newer in a fresh virtual environment. Writing an artifact requires an existing local output directory with hard link support.

Download the Python wheel listed below. Check its SHA-256 against the [published checksums](https://github.com/agent-domain-platforms/agent-domain-platforms/releases/download/v0.1.0-alpha.7/SHA256SUMS) and [release manifest](https://github.com/agent-domain-platforms/agent-domain-platforms/releases/download/v0.1.0-alpha.7/release-manifest.json). Run these commands in an activated virtual environment. Adjust the archive path to match its download location.

```sh
python -m pip install ./agent_domain_lighting-0.1.0a1-py3-none-any.whl
adp-lighting capabilities
```

| Archive | SHA-256 |
| --- | --- |
| [agent_domain_lighting-0.1.0a1-py3-none-any.whl](https://github.com/agent-domain-platforms/agent-domain-platforms/releases/download/v0.1.0-alpha.7/agent_domain_lighting-0.1.0a1-py3-none-any.whl) | `0dc411d502a5154e187ceff0ad0f75ce02b5908c5762f5c0fd9460550fdd241c` |
| [agent_domain_lighting-0.1.0a1.tar.gz](https://github.com/agent-domain-platforms/agent-domain-platforms/releases/download/v0.1.0-alpha.7/agent_domain_lighting-0.1.0a1.tar.gz) | `93891c948edf3b74ea07d1f93c30e2cd199ef5e92a26a411d8b4e0f117192f1f` |

[Canonical release](https://github.com/agent-domain-platforms/agent-domain-platforms/releases/tag/v0.1.0-alpha.7)

## Test this checkout

Use Python 3.11 or newer in a fresh virtual environment. Writing an artifact requires an existing local output directory with hard link support. Start at the root of the checkout.

```sh
cd packages/lighting
python -m pip install . pytest
python -m pytest -q
```

See the [package README](packages/lighting/README.md) for setup and the [domain index](capabilities.json) for machine-readable release information.

## Source and contributions

The checked-in package source, tests and fixtures come from the tagged monorepo release. Contribute changes to the [canonical monorepo](https://github.com/agent-domain-platforms/agent-domain-platforms/blob/main/CONTRIBUTING.md) under packages/lighting. The [source manifest](source-manifest.json) records source commits and file digests. To regenerate, use the recorded version of the [generator](https://github.com/agent-domain-platforms/agent-domain-platforms/blob/main/tools/build_domain_distributions.py) in a canonical checkout with the referenced tags and run the following from its root. Replace new-output-directory with a path that does not exist.

```sh
python tools/build_domain_distributions.py --domain lighting --output new-output-directory
```

The generated checkout is under lighting-patch in the output directory. Generation uses local Git objects.

[Apache-2.0 license](LICENSE) · [Package third-party notices](packages/lighting/THIRD_PARTY_NOTICES.md)
