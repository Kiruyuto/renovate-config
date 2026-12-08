<div align="center">
  <h1>@Kiruyuto renovate-config</h1>
  <p>
    <small>Personally fine-tuned <a href="https://www.mend.io/renovate-free/">Mend Renovate</a> configuration</small>
  </p>
<!--  <img alt="Latest Release" src="https://img.shields.io/github/v/release/kiruyuto/renovate-config"/> -->
</div>

## Usage
Add `"github>kiruyuto/renovate-config"` to `extends` array in your `renovate.json` file, so it looks like this:
```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": [ "github>kiruyuto/renovate-config" ]
}
```

### How to configure it further?
You can override any of the [settings](https://docs.renovatebot.com/configuration-options/) in this configuration by adding them to your `renovate.json` file.  
Dependency updates use an unscoped prefix, for example `build: Update Node.js to v24.23.0`. To use `build(dependencies):` in your repository, set `semanticCommitScope` in `renovate.json`.

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": [ "github>kiruyuto/renovate-config" ],
  "semanticCommitScope": "dependencies"
}
```

## Validate the configuration
You can validate the configuration in this repo by running the following command:
```bash
bun install && bun run validate
```
or check the official docs on how to [validate](https://docs.renovatebot.com/config-validation/) your own file!

## Useful Links
- [Renovate Docs](https://docs.renovatebot.com/)
- [Configuration Options](https://docs.renovatebot.com/configuration-options/)
