# repoforge

Status: work in progress.

`repoforge` is planned as a local-first CLI for creating agent-friendly open
source repositories with the boring setup already done.

The current local CLI command is:

```sh
repoforge new <name>
```

## Usage Today

The local generator CLI is implemented. From a checkout, run it directly with
Node to create and initialize a project scaffold in the current directory:

```sh
node bin/repoforge.js new my-project
```

The command works locally without network access. To inspect the project's
planning and scaffold design, use:

```sh
git clone https://github.com/rogerchappel/repoforge.git
cd repoforge
sed -n '1,220p' docs/PRD.md
sed -n '1,220p' ROADMAP.md
```

The executable smoke test creates a temporary project and checks README
substitution, git initialization, and a generated setup issue. The Node test
suite also covers scaffold creation and invalid names/destinations.

## Planned V1

The current PRD scopes `repoforge` around deterministic repository generation:

- read `repoforge.config.json`
- copy the bundled repository scaffold
- replace project variables
- initialize git
- optionally create a GitHub repository only when explicitly requested
- generate first issues from a setup checklist

## Current State

This repository contains the local `repoforge new <name>` CLI, its scaffold,
operating docs, and the PRD. GitHub repository creation and generated issue
submission are not part of the current CLI command; scaffold issue templates
are created locally.

The source PRD is at [docs/PRD.md](docs/PRD.md).

## Verification Target

The local generator can be verified with `npm test` and `npm run smoke`; both
run without creating a GitHub repository or submitting issues.

## Limitations

- The current CLI creates a local scaffold and initializes its git repository;
  it does not create a GitHub repository or submit issues.
- Review and customize generated project details before using a scaffold for a
  production repository.
- Any future GitHub integration must remain opt-in and document its network
  side effects.

## Development

Use small, reviewable commits and keep behavior local-first by default. Network
or GitHub actions must be explicit through flags and documented inputs.

Run the complete template check before submitting scaffold changes. It copies
and normalizes both executable scaffolds, tests and inspects the npm package,
builds the docs site, and verifies malformed scaffold source is rejected:

```sh
bash scripts/validate-template.sh
```

To run only the executable scaffold checks:

```sh
bash scripts/smoke-scaffolds.sh
bash scripts/test-smoke-scaffolds.sh
```

For repository workflow rules, see [AGENTS.md](AGENTS.md).

## License

MIT.

## Local generator

Install dependencies are not required for the bundled generator. From the
repository root, run:

```sh
node bin/repoforge.js new my-project
```

This creates `my-project` in the current directory, substitutes the core project
name and common defaults, and initializes a local Git repository. It performs
no network operations; GitHub creation is not implemented. Generated reusable
`.template` files may retain placeholders for later customization.

Run `npm test` and `npm run smoke` to verify the generator locally.
