# For module developers

Yui's features are built as **modules** on public contracts. The developer documentation lives with the code:

| Repository | What you find there |
| --- | --- |
| [Yui-SDK](https://github.com/nimauria/Yui-SDK) | The `@nimauria/yui-sdk` contracts and the developer guides: [module authoring](https://github.com/nimauria/Yui-SDK/blob/dev/docs/module-authoring.md), [manifest reference](https://github.com/nimauria/Yui-SDK/blob/dev/docs/manifest-reference.md), [configuration schema](https://github.com/nimauria/Yui-SDK/blob/dev/docs/config-schema.md), [platform capabilities](https://github.com/nimauria/Yui-SDK/blob/dev/docs/platform-capabilities.md), [templates](https://github.com/nimauria/Yui-SDK/blob/dev/docs/templates.md), [versioning](https://github.com/nimauria/Yui-SDK/blob/dev/docs/versioning.md). |
| [Yui-Modules](https://github.com/nimauria/Yui-Modules) | The official modules, which are the best examples, and the [contribution and review process](https://github.com/nimauria/Yui-Modules/blob/dev/CONTRIBUTING.md). |
| [Yui-Community](https://github.com/nimauria/Yui-Community) | Proposals, feature requests and discussion. |

## Important to know first

- **Yui is hosted only by Nimauria.** You cannot self-host Yui or upload code to it.
- **Only reviewed and approved modules run.** Propose a module in Yui-Community, then submit it to Yui-Modules for
  review. Nimauria decides whether and when an approved module is deployed.
- **A manifest is a declaration, not a sandbox.** The core enforces declared permissions, events and commands, and
  review makes sure the code does nothing else.
- **Running third-party code outside this review process is not supported.** It may be considered in the future and is
  not planned for any particular release.
- **The SDK is 0.x.** Contracts may change between minor versions until 1.0.
