# NASA Chat with Claude Desktop

> **Experimental / unvalidated.** This guide has only been tried on a single macOS machine for a basic connection test. Multi-turn Chat/Cowork/Code sessions (including extended thinking and tool use) have not yet been confirmed to work against Ask Sage — see the open items in [issue #1](https://github.com/GEOS-ESM/si-agent-setup/issues/1). Expect to troubleshoot.

Use this guide only if you are authorized to use NASA Chat. Claude Desktop connects to NASA Chat's Anthropic-compatible gateway through its **Third-Party Inference (3P)** mode without signing into `claude.ai`. It does not configure Mission Intelligence.

Before configuring Claude Desktop, [request NASA Chat access and create an API key](api-key.md) and review [Security](../../SECURITY.md). Confirm with the service owner that `Claude.app` and its non-inference traffic are approved for your device and data.

Claude Desktop does **not** use `~/.claude/settings.json`, `ANTHROPIC_BASE_URL`, or `ANTHROPIC_API_KEY` from [Claude Code](claude-code.md) for provider routing; it overrides those variables for its embedded Claude Code sessions.

## Install

On macOS with Homebrew:

```bash
brew install claude
```

Alternatively, install Claude Desktop from Anthropic's installer (or use Anthropic's offline installer if your environment restricts `downloads.claude.ai` egress).

## Configure

1. Open Claude Desktop. Do not sign into `claude.ai`.
2. From the macOS menu bar (or the application menu `☰` on Windows/Linux), select **Help → Troubleshooting → Enable Developer Mode**.
3. Open **Developer → Configure Third-Party Inference…**.
4. Either import the redacted template or fill in the fields manually:
   - **Import template (recommended):** open the configuration picker at the top right, select **Import configuration…**, and choose a local copy of the [NASA Chat Claude Desktop 3P template](../../templates/nasa-chat/claude-desktop-3p.json.example).
   - **Manual entry:** under **Connection**, set:
     - **Inference provider:** `Gateway`
     - **Gateway base URL:** `https://api.asksage.ai.nasa.gov/server/anthropic` (no trailing `/v1`)
     - **Gateway auth scheme:** `x-api-key`
     - **Model discovery:** Off, then add the approved NASA Chat Claude models (`claude-sonnet-5-5-gov`, `claude-haiku-5-5`, `claude-opus-5-5-gov`, `claude-fable-5-2`) with their family tiers (`sonnet`, `haiku`, `opus`, `fable`)
5. Supply your [NASA Chat API key](api-key.md) using one of the supported credential modes:
   - **Static API key** (default in the template): enter your key in **Gateway API key**. On current Claude Desktop versions, the app stores the key encrypted for your OS user account in its local `Claude-3p/configLibrary/` directory.
   - **Helper script** (avoids storing a static key in Claude Desktop): change **Credential kind** to **Helper script** and point it to an approved executable that prints your NASA Chat API key to stdout with no extra output.
6. Verify the privacy and gateway-compatibility toggles (already set in the template):
   - **Server-side Auto mode checks:** Off (`inferenceGatewayAutoModeServerChecks: false`)
   - **Skip WebFetch domain check:** On (`skipWebFetchPreflight: true`)
   - **Block essential telemetry:** On (`disableEssentialTelemetry: true`)
   - **Block nonessential telemetry:** On (`disableNonessentialTelemetry: true`)
   - Optionally enable **Block nonessential services** (`disableNonessentialServices: true`) if you do not need hosted previews or connector icons.
7. Click **Test connection**, then click **Apply Changes** and relaunch Claude Desktop.
8. Send a harmless prompt to verify access.

## Credential and storage notes

- Do not commit or share an exported **JSON config** after entering an API key; exported JSON holds a static key in plain text.
- Do not copy files from `~/Library/Application Support/Claude-3p/configLibrary/` across devices or user accounts; saved API keys are encrypted for the OS user account that created them.
- This is a single-machine local configuration. If your device has an IT-managed MDM profile for Claude Desktop that sets inference keys, the managed profile overrides local settings.

## Gateway and security notes

- **Base URL:** use `https://api.asksage.ai.nasa.gov/server/anthropic` with no trailing `/v1`. Claude Desktop appends `/v1/messages`; adding `/v1` causes request errors.
- **Other traffic:** third-party mode routes model inference through NASA Chat, but a standard `Claude.app` installation can still contact `downloads.claude.ai` for app updates, the embedded Claude Code binary, and the Cowork VM. Check [Security](../../SECURITY.md) and confirm network policy with the service owner.
- **Multi-turn and thinking compatibility:** Claude Desktop disables experimental beta headers by default for gateway deployments, which helps with Ask Sage compatibility. Watch for `400` errors on multi-turn Chat, Cowork, or Code sessions if the gateway modifies thinking blocks or request fields, and report issues without sharing keys or unredacted logs.
- **Unverified: `inferenceGatewayAutoModeServerChecks: false`.** The equivalent Claude Code CLI flag (`CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS`) turned out to disable auto mode's server-side safety checks entirely, with no compatibility benefit, once tested against this same Ask Sage gateway — see the template fix in `templates/nasa-chat/claude-code-settings.json.example`. This Desktop toggle may be carrying the same unnecessary tradeoff rather than a real requirement. Needs testing before being treated as a recommended default.
- **3P mode limitations:** cloud environments, Remote Control, and the `claude.ai` connector directory are not available in third-party inference mode.

## References

- [Claude Desktop on 3P: in-app configuration](https://claude.com/docs/third-party/claude-desktop/in-app-configuration)
- [Claude Desktop on 3P: LLM gateway](https://claude.com/docs/third-party/claude-desktop/gateway)
- [Claude Desktop on 3P: configuration reference](https://claude.com/docs/third-party/claude-desktop/configuration)
- [Claude Desktop on 3P: configuration implementation](https://claude.com/docs/third-party/claude-desktop/configuration-format)
- [NASA Chat Claude Code integration reference](https://docs.asksage.ai/integrations/claude-code/)
