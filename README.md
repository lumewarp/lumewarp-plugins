# lumewarp-plugins

Example and test WASM plugins for the [Lumewarp](https://github.com/lumewarp/lumewarp) gateway: router strategies, upstream auth, A2A middleware and LLM middleware (guardrails).

This repository is a git submodule of `lumewarp/lumewarp`, mounted at `gateway/plugins`. The crates depend on the plugin SDK by a relative path (`../../../crates/lumewarp-plugin-sdk`), so they build only inside a Lumewarp checkout:

```bash
git clone --recurse-submodules https://github.com/lumewarp/lumewarp.git
cd lumewarp
bash gateway/plugins/build.sh          # examples  -> gateway/target/plugins/<kind>/<name>.wasm
bash gateway/plugins/build.sh --tests  # also the test fixtures -> gateway/target/plugins-test/
```

The released examples are also published as the `ghcr.io/lumewarp/lumewarp-plugins` image. See the [plugin manual](https://lumewarp.github.io/lumewarp/plugins) for the plugin kinds, the loading rules and how to write your own; to start a plugin in your own repository, use the templates of the `lumewarp-plugin-dev` skill, which depend on the SDK by release tag.

Licensed under Apache-2.0.
