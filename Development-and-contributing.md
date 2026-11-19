# Development and contributing

The repository's [contributor guide](https://github.com/hormuz-labs/agentshot/blob/main/CONTRIBUTING.md) is the source of truth for setup, architecture, and contribution terms.

## Desktop development

Use **Node 22.19.0 or newer**, npm, Git, CMake, and a native C/C++ compiler.

For macOS and Linux:

```sh
git clone https://github.com/hormuz-labs/agentshot.git
cd agentshot
npm install
npm run setup:native
npm run dev
```

Windows development uses native x64 Node, CMake, and Visual Studio 2022 Build Tools with the C++ workload. Follow the [Windows setup instructions](https://github.com/hormuz-labs/agentshot/blob/main/CONTRIBUTING.md#windows-x64-configured-not-yet-validated) for the baseline native build. Optional GPU build details are in the [transcription guide](https://github.com/hormuz-labs/agentshot/blob/main/docs/transcription-performance.md).

Mobile development needs Flutter and the appropriate Android or Xcode toolchain. See [mobile/README.md](https://github.com/hormuz-labs/agentshot/blob/main/mobile/README.md).

## Repository map

| Directory | Purpose |
| --- | --- |
| `src/main/` | Desktop services, editing agent, media tools, projects, and mobile bridge |
| `src/preload/` | Electron bridge |
| `src/renderer/` | Desktop React interface |
| `src/shared/` | Shared types and timeline logic |
| `mobile/` | Flutter phone companion |
| `resources/` | Bundled skills, fonts, runtime assets, and native tools |
| `scripts/` | Native builds, packaging, and development utilities |
| `test/` | Unit, integration, and desktop E2E tests |
| `docs/` | User and technical documentation |

## Verify a change

From the repository root:

```sh
npm run typecheck
npm test
npm run test:packaging
```

Use the relevant E2E suites for changes to editing workflows, exports, packaging, or mobile behavior. Native packages are built and tested on their target operating system and architecture.

- [Integration testing](https://github.com/hormuz-labs/agentshot/blob/main/docs/integration-testing.md)
- [Phone connection testing](https://github.com/hormuz-labs/agentshot/blob/main/docs/phone-connection-testing.md)
- [Release process](https://github.com/hormuz-labs/agentshot/blob/main/RELEASING.md)

## Send a contribution

1. Check [open issues](https://github.com/hormuz-labs/agentshot/issues) and the [roadmap](https://github.com/hormuz-labs/agentshot/blob/main/ROADMAP.md).
2. Discuss architecture changes before implementing them.
3. Keep the change focused and add appropriate tests and documentation.
4. Read the [contributor agreement](https://github.com/hormuz-labs/agentshot/blob/main/CONTRIBUTING.md#contributor-agreement) and complete the acknowledgment in your pull request when you agree.

The project is licensed under [GNU GPL v3 or later](https://github.com/hormuz-labs/agentshot/blob/main/LICENSE). Names and artwork have separate [trademark rules](https://github.com/hormuz-labs/agentshot/blob/main/TRADEMARKS.md).
