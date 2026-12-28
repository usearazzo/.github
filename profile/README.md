<div align="center">

<h1>UseArazzo</h1>

### Run Arazzo workflows. See what happened at each step.

A JavaScript/TypeScript toolkit for **Arazzo**, the OpenAPI Initiative's specification for multi-step API workflows.

<br/>

[![Website](https://img.shields.io/badge/Website-usearazzo.com-5E8A1F?style=for-the-badge&logoColor=white)](https://usearazzo.com)
[![Toolkit](https://img.shields.io/badge/arazzo--toolkit-17210D?style=for-the-badge&logo=github&logoColor=white)](https://github.com/usearazzo/arazzo-toolkit)
[![Discussions](https://img.shields.io/badge/Discussions-17210D?style=for-the-badge&logo=github&logoColor=white)](https://github.com/orgs/usearazzo/discussions)

</div>

<br/>

<div align="center">
  <a href="https://spec.openapis.org/arazzo/latest.html"><img height="36" alt="Arazzo" src="https://raw.githubusercontent.com/usearazzo/.github/main/profile/assets/arazzo-logo.png" /></a>&nbsp;&nbsp;
  <a href="https://www.openapis.org/"><img height="36" alt="OpenAPI" src="https://raw.githubusercontent.com/usearazzo/.github/main/profile/assets/openapi-logo.png" /></a>
</div>

Validate and run workflows from the command line with `@usearazzo/cli`, on your machine or in CI. Embed runs in your own code with `@usearazzo/runner`.

```sh
npx @usearazzo/cli run-workflow https://usearazzo.com/petstore-order.arazzo.yaml \
  -w authenticateAndOrderPet --inputs '{"username":"theUser","password":"12345"}'
```

You need Node.js 18 or newer, and 22.15 or newer is recommended.

<a href="https://usearazzo.com/cli/"><img alt="usearazzo run-workflow runs authenticateAndOrderPet from the Petstore order document against the public Petstore: all five steps pass their success criteria and the workflow completes" src="https://raw.githubusercontent.com/usearazzo/arazzo-toolkit/main/packages/cli/assets/run-workflow-demo.svg"></a>

## Why API workflows still get improvised

Making one API call is easy. OpenAPI describes it, and your tools do the rest.

Real tasks take several calls. To refund a customer, you find the order, look up its payment, and issue the refund. Something has to know which call comes first, what to pass to the next one, and when the job is done.

Today that knowledge sits in a script, in someone's head, or in an AI agent that works it out again on every run. It is rarely reviewed, and when the API changes, it breaks quietly.

## Features

With UseArazzo, the workflow is a plain [Arazzo](https://spec.openapis.org/arazzo/latest.html) document in your repository. The toolkit gives you:

| Feature | What it means |
| :------ | :------------ |
| [**Deterministic&nbsp;execution**](https://usearazzo.com/runner/#handles) | Every run follows the workflow as you wrote it, branches and retries included. |
| [**OpenAPI-driven&nbsp;requests**](https://usearazzo.com/docs/runner/connecting-to-apis/) | Name the operation, and the Runner builds the request from the OpenAPI description you already have. |
| [**Workflow&nbsp;validation**](https://usearazzo.com/validator/#checks) | One command finds mistakes before any request is sent, each with its line and column. |
| [**Step-by-step&nbsp;trace**](https://usearazzo.com/docs/runner/workflows/#result) | See which steps ran, which criteria passed or failed, how many attempts it took, and how long each one lasted. |
| [**CI/CD&nbsp;integration**](https://usearazzo.com/cli/#ci) | A broken document or a failed workflow fails the job. No plugin is needed. |
| [**Environment&nbsp;switching**](https://usearazzo.com/docs/cli/#run-servers) | Run the same workflow against a local, staging, or production server. The document stays as it is. |
| [**Credential&nbsp;isolation**](https://usearazzo.com/docs/runner/connecting-to-apis/#authentication) | Each API in a workflow gets its own credentials, and no other API ever sees them. |
| [**Secret&nbsp;masking**](https://usearazzo.com/docs/cli/#run-secrets) | The CLI prints credentials and passwords as `REDACTED`, on screen and in report files. |
| [**Retries&nbsp;and&nbsp;branching**](https://usearazzo.com/docs/runner/workflows/#control-flow) | Retry a failed step, jump to another one, or end early. The rules live in the workflow, not in your code. |
| [**Composable&nbsp;workflows**](https://usearazzo.com/docs/runner/workflows/#composing) | Keep shared steps, such as a login, in a workflow of their own, and call it from any other. |
| [**OpenTelemetry&nbsp;tracing**](https://usearazzo.com/docs/runner/observability/#opentelemetry) | Each workflow and each step becomes a span in the tracing you already have. |
| [**CLI&nbsp;and&nbsp;library**](https://usearazzo.com/docs/#packages) | Start with one `npx` command, then call the same Validator and Runner from JavaScript or TypeScript. |

## How it works

Plenty of tools will tell you whether an [Arazzo](https://spec.openapis.org/arazzo/latest.html) document is well formed. Far fewer will run it. UseArazzo does both, and tells you what happened:

1. **Validate** the document against the Arazzo specification.
2. **Run** the workflow against live APIs.
3. **Read the trace** of each step in run order: whether it succeeded, which action was selected, and how many attempts it took, alongside the workflow's outputs and final status. What happened at each step, not just a pass or fail at the end.

## The tools

Five packages, all on npm as alphas. The toolkit is pre-1.0, and APIs may change before the stable release.

| Package                                                                                   | Description |
|:------------------------------------------------------------------------------------------| :---------- |
| [**CLI**](https://github.com/usearazzo/arazzo-toolkit/tree/main/packages/cli)             | `@usearazzo/cli` — one command-line interface across the toolchain: validate and run workflows on your machine and in CI. Start here. |
| [**Validator**](https://github.com/usearazzo/arazzo-toolkit/tree/main/packages/validator) | `@usearazzo/validator` — the same validation the CLI runs, as a library: every violation against the Arazzo specification, with the location that caused it. |
| [**Runner**](https://github.com/usearazzo/arazzo-toolkit/tree/main/packages/runner)       | `@usearazzo/runner` — executes workflows step by step: criteria evaluation, output mapping, failure actions, and retries, returning a per-step record of the run. Reach for it when you want execution embedded in your own program. |

Lower-level packages are published for anyone building Arazzo tooling of their own:

- [`@usearazzo/parser`](https://github.com/usearazzo/arazzo-toolkit/tree/main/packages/parser)
- [`@usearazzo/resolver`](https://github.com/usearazzo/arazzo-toolkit/tree/main/packages/resolver)

## Compatibility

| Document | Versions | Validate | Run |
| :------- | :------- | :------- | :-- |
| Workflow Document: [Arazzo](https://spec.openapis.org/arazzo/latest.html) | [1.1.0](https://spec.openapis.org/arazzo/v1.1.0), [1.0.1](https://spec.openapis.org/arazzo/v1.0.1), [1.0.0](https://spec.openapis.org/arazzo/v1.0.0) | yes | yes |
| Source Description: [OpenAPI](https://www.openapis.org/) | [3.2.x](https://spec.openapis.org/oas/v3.2.0), [3.1.x](https://spec.openapis.org/oas/v3.1.2), [3.0.x](https://spec.openapis.org/oas/v3.0.4), [2.0](https://spec.openapis.org/oas/v2.0) | yes | yes |
| Source Description: [Arazzo](https://spec.openapis.org/arazzo/latest.html) | [1.1.0](https://spec.openapis.org/arazzo/v1.1.0), [1.0.1](https://spec.openapis.org/arazzo/v1.0.1), [1.0.0](https://spec.openapis.org/arazzo/v1.0.0) | yes | yes |
| Source Description: [AsyncAPI](https://www.asyncapi.com/) | any | no | no |

## Enterprise ready

For teams where security, compliance, and operational independence are not negotiable:

- **Your documents never leave your environment.** Validation and runs happen on your own machine or CI runner. There is no account, no hosted service, and no telemetry. The only network calls are to the documents you name and the APIs your workflow calls.
- **Open to audit, line by line.** Every package and the pipeline that releases it are Apache 2.0, in one public repository.
- **Signed releases for regulated supply chains.** Every release is built and signed by GitHub Actions. Each package carries Sigstore-signed provenance at SLSA Build Level 3 and a signed SPDX Software Bill of Materials. One command verifies what is installed.
- **An open standard, no lock-in.** Workflows are plain Arazzo documents, kept in your own repository. They stay portable, even if you leave UseArazzo.
- **Runs on the Node.js you already have.** Every package runs on Node.js 18 and newer, so adopting UseArazzo never forces a runtime upgrade.

The [security page](https://usearazzo.com/security/) covers what is sent where and how to verify a release.

## Community

UseArazzo is free to use and built in the open under Apache 2.0. Contributions, issues, and questions are welcome.

Questions, ideas, and bug reports belong in [Discussions](https://github.com/orgs/usearazzo/discussions). For anything else, reach the maintainers directly.

- **Website**: https://usearazzo.com
- **Email**: info@usearazzo.com
- **Frequently asked questions**: https://usearazzo.com/#faq

## On the roadmap

| Layer | Description |
| :---- | :---------- |
| **Language&nbsp;Service** | An LSP-compatible library bringing Arazzo intelligence to any editor or tool — validation, completion, hover, go-to-definition, and find references. |
| **Editor** | A browser-based editor for authoring and validating Arazzo workflows with real-time feedback. |
| **VS&nbsp;Code&nbsp;Extension** | Arazzo authoring inside VS Code — real-time validation, semantic linting, autocompletion, and live preview. |
| **GitHub&nbsp;Actions** | Validation and run results reported where the work happens — violations annotated on the diff, the step-by-step run trace rendered into the job summary, and the check status driven by step outcomes rather than a single pass or fail. |
| **Agent&nbsp;Skills** | A set of task-shaped skills teaching agents to work the toolchain — authoring workflows from an API description, validating and fixing them, and reading a run trace when a step fails. |
| **MCP&nbsp;Server** | A generic [Model Context Protocol](https://modelcontextprotocol.io/) server exposing validation and execution over any Arazzo document, so agents can check and run workflows with no build step. |
| **MCP&nbsp;Compiler** | Compiles a specific workflow into a dedicated MCP server — one typed tool per workflow, with real input schemas, for production agent deployments. |
| **Arazzo&nbsp;Transformers** | Explicit, versioned transformations for reshaping data between steps — declared as ordinary API calls the toolchain can validate, rather than arbitrary code that needs a sandbox to run. |

## Who we are

UseArazzo was founded by [Vladimir Gorej](https://vladimirgorej.com/) and [Francesco Tumanischvili](https://github.com/frantuma), two industry veterans with over 15 years of combined experience building and maintaining core tools in the Swagger/OpenAPI ecosystem.

## Built on SpecLynx

<a href="https://github.com/speclynx"><img align="left" height="80" alt="SpecLynx" src="https://raw.githubusercontent.com/usearazzo/.github/main/profile/assets/speclynx-logo.png" /></a>

UseArazzo is built end to end on [SpecLynx](https://github.com/speclynx) — the semantic parsing core, reference resolution, and standards discipline behind years of Swagger/OpenAPI tooling. The toolkit sits on that foundation, which is why it handles malformed documents, external references, and specification edge cases from day one rather than learning them the hard way.

---

<div align="center">
  <sub>Describe the workflow once. Run it anywhere — by hand, in CI, or through an agent.</sub>
</div>
