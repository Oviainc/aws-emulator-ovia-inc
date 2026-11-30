# Ovia Inc — AWS Emulator (fork of aws/aws-emulator)

We maintain this fork of [aws/aws-emulator](https://github.com/aws/aws-emulator), AWS Emulator: a local emulator of the AWS APIs, built to test software without calling AWS. Upstream credit: AWS. Licence: CC0-1.0 (see LICENSE).

**Our main site:** https://oviainc.github.io/ai-services/

**Upstream repository:** https://github.com/aws/aws-emulator

## OVIA Inc Studio Lab

OVIA is a studio and a lab that designs, builds and runs technology for anyone, in any domain: technology that answers, learns, creates, immerses, protects and lasts, all of it managed end to end.

## What this is

The local AWS emulation seat of the infrastructure shelf in our collection:

- The complete upstream project at the fork point: a local program that serves an AWS API endpoint on a developer machine, on a development server, or in continuous integration, with no AWS account needed and requests going to the emulator rather than to AWS.
- Two run shapes: server mode, where the AWS CLI or an AWS SDK points at the emulator endpoint through environment variables, and embedded mode, where the emulator's HTTP client passes into Rust tests directly.
- A documented agent path: the upstream quick start installs an aws-emulator skill and has an AI coding agent set the emulator up (AWS CLI 2.35.0 or later), beside the Linux package route and the Docker route for Windows and macOS.
- Stated limits, in the upstream text itself: the emulator is for building and testing, not for production workloads or security testing, and carries no additional service fee.
- Upstream carries about 10,300 stars at the time of this pass.

## Story

AWS Emulator surfaced in the Hacker News scan of November 12, 2026 and was forked the same day, at the snapshot recorded by merge base 7753983. The collection already held third-party local cloud emulation on the infrastructure shelf; the gap was the AWS-published reference itself, the emulator whose behaviour the third-party seats are ultimately compared against. This fork holds that reference: the official local stand-in for the AWS APIs, kept so that emulation claims anywhere else on the shelf have a first-party yardstick.

What we evaluate here:

- **API coverage and fidelity**: which AWS APIs the emulator serves and how closely its responses track the real services on the workloads under test.
- **Embedded mode in practice**: Rust tests against the in-process client, for speed and determinism, against the same tests pointed at server mode.
- **The agent setup path**: the shipped skill and the coding-agent quick start, end to end, as the measure of agent-ready local infrastructure.
- **Drift discipline**: the fork stands 16,132 commits behind upstream, so evaluation treats this tree as a dated snapshot; any adoption starts from a reviewed refresh, never from this tree as it stands.

Where the project fits our work:

- **AI agents**: agents that build and test cloud software need a safe AWS-shaped target; the emulator is that target, local and free of account risk.
- **Context engineering**: the skill-based setup packages the emulator's context into the agent's own flow; the evaluation covers how completely that package carries.
- **Business intelligence and data**: pipelines and dashboards under development can run against emulated services before any real account is touched.
- **Virtual production**, a lighter fit: render and asset pipelines that call AWS APIs in production can be rehearsed locally against the emulator first.

## Languages

Upstream ships no translated README editions in this repository, so the French and Spanish editions of the Ovia section follow here; the upstream body below stands in its original English.

### OVIA en français

OVIA est un studio et un laboratoire qui conçoit, construit et exploite des technologies pour tous, dans tous les domaines : des technologies qui répondent, apprennent, créent, immergent, protègent et durent, le tout géré de bout en bout. AWS Emulator figure sur l'étagère infrastructure de notre collection comme la référence publiée par AWS pour l'émulation locale des API AWS : un programme local qui sert un point de terminaison AWS sur une machine de développement, un serveur de développement ou en intégration continue, sans compte AWS. Nous évaluons la couverture des API, le mode intégré pour les tests Rust et le parcours d'installation par agent que la documentation amont décrit.

### OVIA en español

OVIA es un estudio y un laboratorio que diseña, construye y opera tecnología para cualquier persona, en cualquier dominio: tecnología que responde, aprende, crea, sumerge, protege y perdura, todo gestionado de principio a fin. AWS Emulator está en el estante de infraestructura de nuestra colección como la referencia publicada por AWS para la emulación local de las API de AWS: un programa local que sirve un punto de conexión de AWS en una máquina de desarrollo, un servidor de desarrollo o en integración continua, sin cuenta de AWS. Evaluamos la cobertura de las API, el modo integrado para las pruebas de Rust y la ruta de instalación por agente que describe la documentación original.

## Modifications by Ovia Inc

Documentation only. Upstream code and content are unchanged from the fork point, except for documentation notes added in November 2026: a modification reference on November 12, 2026, replaced by this expanded treatment (Ovia section, story, language editions, and repository details) on November 30, 2026. Where a later commit in this repository says otherwise, that commit governs.

# AWS Emulator README

AWS Emulator is a local emulator of the AWS APIs. You use it to test your software without calling AWS, on your own machine, on a development server, or in continuous integration (CI). You don’t need an AWS account. Your requests go to the emulator, not to AWS. So you work with emulated resources instead of AWS resources. AWS Emulator has no additional service fee. You pay only for AWS resources when you deploy on AWS.

The emulator is a local program that serves an AWS API endpoint. It has no graphical interface. After you start the emulator, you set environment variables to point the AWS CLI or an AWS SDK at its endpoint. Then you run your code as usual. In embedded mode, you pass the emulator’s HTTP client to your SDK instead.

AWS Emulator is for building and testing. Don’t use it for production workloads or to test security. See [Security in AWS Emulator](https://docs.aws.amazon.com/emulator/latest/userguide/security.html).

**Documentation:** [AWS Emulator User Guide](https://docs.aws.amazon.com/emulator/latest/userguide/what-is-service.html)

## Quick start

### With an AI coding agent

Install the `aws-emulator` skill, then ask your agent to set up the emulator. This needs the AWS CLI version 2.35.0 or later. See [Getting started with an AI coding agent](https://docs.aws.amazon.com/emulator/latest/userguide/getting-started-agent.html).

```bash
aws agent-toolkit add-skill --skill-name aws-emulator --region us-east-1
```

### Server mode (CLI and any SDK)

- **Linux:** install the RPM or Debian package and run `aws-emulator`. See [Getting started on Linux](https://docs.aws.amazon.com/emulator/latest/userguide/getting-started-linux.html).
- **Windows / macOS:** run the emulator in a container built from a short Dockerfile. See [Getting started with Docker](https://docs.aws.amazon.com/emulator/latest/userguide/getting-started-docker.html).

Point your SDK at a running emulator by setting environment variables. See [Pointing your AWS SDK at AWS Emulator](https://docs.aws.amazon.com/emulator/latest/userguide/point-sdk-to-emulator.html).

### Embedded mode (Rust tests)

Add the emulator as a dev-dependency and run it in-process, one isolated instance per test. There is no endpoint URL, certificate, or environment variable to set. Your test wires the emulator's HTTP client straight into the SDK client. See [Getting started with embedded mode](https://docs.aws.amazon.com/emulator/latest/userguide/getting-started-embedded.html), and [Building from source](#building-from-source) below for its build cost.

## Known issues

To see how closely each service matches AWS, check the fidelity scores published with each release on the [releases page](https://github.com/aws/aws-emulator/releases). To check whether your own project is expected to work, see [Checking whether your project works with AWS Emulator](https://docs.aws.amazon.com/emulator/latest/userguide/check-project.html).

Individual gaps are tracked in the repository's `issues/` directory. APIs and behaviors that don't work yet are under `issues/things-that-do-not-work/`, and ones that have since been fixed move to `issues/things-that-now-work/`.

## Building from source

You need this if you are modifying the emulator, running it from a checkout, or using embedded mode. Embedded mode compiles the emulator into your test binary, so the prerequisites and build-cost guidance below apply to it too. Most other users install a prebuilt package instead (see [Quick start](#quick-start)). Building from source is supported on **Linux (x86_64 and aarch64)**; on Windows and macOS, use the Docker path above.

### Prerequisites

- A Rust toolchain with Cargo (install via [rustup](https://rustup.rs)).
- A C compiler, such as GCC or clang. Some dependencies build C code.
- At least 100 GB of free disk for `target/`. The workspace has one crate per AWS service, so a debug build of everything is large, and it grows as services are added.
- A multi-core machine. A cold full build compiles every service crate, so the first build takes a while; fewer cores take proportionally longer. After that, rebuilding after a change to one service is much faster.

### Build and run

```bash
cargo build -p aws-emulator-router
cargo run   -p aws-emulator-router
```

The emulator serves HTTPS on `127.0.0.1:9297` (self-signed certificate).

### Embedded mode build cost

Embedded mode compiles the emulator into your test binary, so your project's first `cargo test` builds the emulator's service crates alongside your own code. Budget a first build and `target/` on the same order as building from source above, then fast incremental builds. Recommendation: reuse one `CARGO_TARGET_DIR` across projects, cache `target/` (or use sccache) in CI, and pin the emulator to a release commit so it isn't rebuilt on every change.

## Repository layout

```
.
├── Cargo.toml              # workspace: one member per service, plus the core crates
├── services/
│   └── service-<name>/     # ONE CRATE PER SERVICE
│       ├── smithy-model/   # <name>.json — the Smithy model that drives the wire protocol
│       ├── build.rs        # generates the service declaration from the model
│       ├── src/
│       │   ├── service.rs  # request routing and refusal overrides
│       │   ├── state.rs    # this service's in-memory state
│       │   └── ops/        # one file per operation
│       └── tests/
├── core/
│   ├── router/             # the emulator binary: mounts every service on one endpoint
│   └── embedded/           # the in-process (embedded mode) facade
├── vendor/                 # framework crates — do not edit (replaced on update)
└── issues/                 # tracked fidelity issues
```

## Telemetry

AWS Emulator is configured to collect and report usage data to AWS, to gain insight into how AWS Emulator is used. Telemetry is on by default. AWS Emulator collects telemetry data with strict data minimization in mind, preventing identification or attribution to specific users, accounts, or organizations. Its records never include what’s in your requests or responses, your code, your credentials, or personal data. We don’t share telemetry with third parties.

For details on what is collected and how the data is handled, see [Telemetry in AWS Emulator](https://docs.aws.amazon.com/emulator/latest/userguide/telemetry.html). To turn telemetry off, use one of the following options.

### Use a command-line option

Start the emulator with the `--telemetry` option (short form `-t`) set to `off`. This setting applies only to that emulator process.

```bash
aws-emulator --telemetry off
```

In a container, add `--telemetry off` after the image name in the `docker run` command.

### Use an environment variable

Set `EMULATOR_TELEMETRY` to `off` before you start the emulator. This setting applies to every emulator that you start from that shell.

`EMULATOR_TELEMETRY` accepts `on`, `true`, or `1` to turn telemetry on, and `off`, `false`, or `0` to turn it off. Values aren’t case sensitive. Any other value turns telemetry off, and the startup notice shows a warning.

```bash
export EMULATOR_TELEMETRY=off
aws-emulator
```

### Use a configuration file

To turn telemetry off for every run on a machine, add these lines to the emulator settings file, `config.toml`. The file is `~/.aws/emulator/config.toml` on Linux and macOS, and `%USERPROFILE%\.aws\emulator\config.toml` on Windows. To use a different file, set the `EMULATOR_CONFIG` environment variable to its path.

```toml
[telemetry]
enabled = false
```

### Use the embedded configuration API

In embedded mode, turn off telemetry in the options that you pass when you create the emulator.

```rust
use aws_emulator_embedded::{AwsEmulatorEmbedded, EmbeddedOptions, Telemetry};

fn main() {
    let emulator = AwsEmulatorEmbedded::new(EmbeddedOptions::default().telemetry(Telemetry::Off));
    let _http_client = emulator.http_client();
}
```

You might build a tool that includes the emulator, such as a test framework that other people run. If you do, tell your users about telemetry and give them a way to turn it off. You can also ship your tool with telemetry off.

## Reporting issues and contributing

Report bugs and fidelity gaps in [GitHub Issues](https://github.com/aws/aws-emulator/issues). The most useful report names the service, the operation, your SDK and version, the request you sent, and how the response differed from real AWS. This repository does not take PRs.

## License

This software is licensed under the CC0 1.0 Universal (CC0-1.0) License, except the code in the `vendor/` directory, which is under the Apache License 2.0. See [LICENSE](LICENSE) for details, and [vendor/README.md](vendor/README.md) for the license of the code in `vendor/`.
