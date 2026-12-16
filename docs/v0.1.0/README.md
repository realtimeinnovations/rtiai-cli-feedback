# RTI AI CLI

`rtiai` is the Connext AI command-line tool. Use it to set up and manage
**Connext Run-Time Expert (RTE)** and launch the included **Terminal Chat** in
your terminal. You can set up either component or both.

**Run-Time Expert** helps you understand what's happening in a running
Connext DDS system and investigate why it behaves the way it does. You can
bring your own AI model through an OpenAI-compatible endpoint. Use `rtiai` to
configure the model and data sources and to start and stop RTE. While running,
RTE exposes a local Model Context Protocol (MCP) endpoint for Codex, Claude
Code, or your own MCP client. Depending on the sources and permissions you
configure, you can investigate DDS behavior and inspect live topic data. For
example, ask why a reader isn't matching a writer or what the latest reading
on a topic is.

**Terminal Chat** is an optional, built-in client. Use it to inspect a live
DDS system through RTE, get Connext product guidance, or do both in the same
conversation. Live inspection can run locally. For product guidance, Chat
connects to [Connext MCP](https://ai.rti.com/connext-mcp) using your Connext AI
sign-in. If you already use an MCP client for live inspection, you can
[connect it directly to RTE](#connect-an-mcp-client) instead.

![The rtiai CLI manages local RTE and launches Terminal Chat. Chat and external clients can use local MCP to inspect Connext DDS through RTE. They can also reach RTE on another host over remote MCP through an HTTPS gateway you configure and secure. Chat can connect to Connext AI over remote MCP for product guidance.](doc/rtiai-overview.svg)

- [Install and get started](#install-and-get-started)
- [Set up RTE and Chat](#set-up-rte-and-chat)
- [Run and manage RTE](#run-and-manage-rte)
- [Use terminal Chat](#use-terminal-chat)
- [YAML configuration](#yaml-configuration)
  - [Model settings](#model-settings)
  - [Source settings](#source-settings)
  - [Chat settings](#chat-settings)
  - [Environment references and paths](#environment-references-and-paths)
- [Update the CLI](#update-the-cli)
- [Command reference](#command-reference)
- [Troubleshooting](#troubleshooting)
- [License](#license)

## Install and get started

CLI binaries are available for macOS and Linux on x64 and Arm64, and for
Windows on x64. Choose one installation method:

**Homebrew (macOS and Linux)**

```bash
brew tap realtimeinnovations/tap
brew install realtimeinnovations/tap/rtiai
```

**Shell installer (macOS and Linux)**

```bash
curl -fsSL https://github.com/realtimeinnovations/rtiai-cli-feedback/releases/latest/download/install.sh | sh
```

**PowerShell installer (Windows)**

```powershell
irm https://github.com/realtimeinnovations/rtiai-cli-feedback/releases/latest/download/install.ps1 | iex
```

For manual installation, download the archive for your platform from
[Releases](https://github.com/realtimeinnovations/rtiai-cli-feedback/releases),
verify its SHA-256 checksum against the release checksum, and put the `rtiai`
executable on your `PATH`.

Run `rtiai --version` to confirm installation, then choose a workflow:

| What you want to do | How to get started |
| --- | --- |
| Ask questions about your running DDS system from Codex, Claude Code, GitHub Copilot, Cursor, OpenCode, or another MCP client | Run `rtiai setup` and choose **RTE**. Run `rtiai rte start`, then [connect your MCP client](#connect-an-mcp-client). |
| Inspect live DDS from Terminal Chat | Run `rtiai setup` and choose **Both**. Run `rtiai rte start`, then `rtiai chat`. As a quick check, ask “Which DDS participants can you see?” |
| Get Connext product guidance without running RTE | Save the [Chat-only example](#chat-only) as `./chat.yaml`, set your model ID and `OPENAI_API_KEY`, then run `rtiai chat --config ./chat.yaml`. |

To upgrade an existing installation, see [Update the CLI](#update-the-cli).

## Set up RTE and Chat

Run `rtiai setup` to open the setup wizard. **Both** is selected by default;
choose **RTE** or **Chat** to set up only one component. To skip the component
picker, run `rtiai rte setup` or `rtiai chat setup`.

The wizard helps you choose a model. If your provider requires an API key,
set it before setup so the wizard can list available models.
See [Models and API keys](#models-and-api-keys).

Setup saves settings to `~/.rti/ai/rtiai.yaml` unless you pass
`--config <file>`. With `rtiai setup --config <file>`, setup prepares only the
components present in the file. Component-specific setup commands preserve
the other component's settings.

### Interactive RTE setup

Sign in with your Connext AI account when prompted. If you don't have an
account, go to [Connext AI](https://ai.rti.com/) and choose **Sign Up**.
If your terminal has no access to a browser, run `rtiai rte setup --device`
and enter the displayed code on another device when prompted.

Accept the [RTE terms and data access addendum](#license) to continue. Setup
reuses a compatible Connext installation if available, installs missing
dependencies, and helps you select or obtain a Connext activation license.

On Windows, approve the Connext installer's administrator prompt if it appears.
You don't need to run the CLI as administrator.

### Models and API keys

Set model credentials in the terminal where you run RTE or Chat. For example:

```bash
export OPENAI_API_KEY="<your-provider-api-key>"
```

In PowerShell, use `$env:OPENAI_API_KEY = "<your-provider-api-key>"`.
Setup stores the variable reference, not the key. If the key is not available
during setup, you can enter the model ID manually. For HTTPS endpoints the
wizard can also accept a hidden key for a one-time model lookup without saving
it. Choose a Chat model that supports streaming and tool calling.

Both wizards offer OpenAI, OpenRouter, Google Gemini, Groq, Mistral, xAI,
DeepSeek, and custom OpenAI-compatible endpoints. If your endpoint doesn't
require an API key, choose **No authentication**. RTE can also use Connext AI
as its model provider in the [YAML configuration](#yaml-configuration).
Combined setup reuses compatible RTE model settings for Chat when possible.
If you rerun combined setup, it keeps your existing Chat model settings,
preserves a remote RTE connection, and leaves a disabled RTE connection off.

### Unattended RTE setup

Unattended RTE setup requires a service-account API key from a Connext Cloud
organization account. Personal accounts can't create these keys. Create a key
on the [Service Accounts page](https://cloud.rti.com/dashboard/service-accounts)
or ask your organization's administrator for one. Set `CONNEXT_AI_API_KEY` in
the environment where you run setup, then run setup with your complete YAML
configuration:

```bash
rtiai rte setup --config ./rte.yaml --non-interactive --accept-rte-terms
```

Setup reuses an existing shared Connext activation license. On a fresh machine,
set `RTI_LICENSE_FILE` to the path of your activation license file before
running setup to import it.

If setup needs to install Connext Professional, add `--accept-connext-license`
only if you are authorized to accept its software license agreement. This flag
does not supply an activation license. Acceptance flags apply only to the
current setup run.

`--accept-rte-terms` alone does not enable access to live DDS topic payloads.
To enable payload access in unattended setup, add the following to your RTE
YAML only if you are authorized to accept the
[AI Databus Access Addendum][ai-databus-addendum]
on behalf of your organization:

```yaml
rte:
  ai:
    topicDataConsentAccepted: true
```

On Windows, unattended setup does not open an elevation prompt. If a new
Connext installation requires elevation, run unattended setup from an
administrator terminal under the same Windows account.

## Run and manage RTE

### Start, check, and stop

| When you want to… | Run | What to expect |
| --- | --- | --- |
| Start RTE | `rtiai rte start` | RTE runs in the background and prints its MCP endpoint and log locations. |
| Check whether RTE is running | `rtiai rte status` | If RTE is running, you'll see the endpoint your MCP client can use. |
| Stop RTE when you're finished | `rtiai rte stop` | RTE shuts down. |

To keep RTE attached to your terminal instead, run `rtiai rte start --foreground`
and press **Ctrl+C** to stop it. You can't run two RTE instances side by side
under the same user account with `rtiai`.

After setup, you don't need to sign in again to start RTE. With a valid Connext
license, local DDS sources, and a local model, RTE can run without internet
access. If you configure a hosted model or RTI Cloud sources, RTE needs network
access and any credentials those services require.

The MCP endpoint is local (`127.0.0.1`) and does not require authentication.
Do not expose it directly to untrusted clients.

### Edit and apply sources

You can edit sources directly in YAML or use the interactive editor for common
changes. To configure DDS security, XML-based Spy sources, or Cloud-authenticated
Collectors, edit the configuration file directly. See
[Source settings](#source-settings) for details.

1. **Edit.** Update `rte.sources` in your YAML file, or run
   `rtiai rte sources edit` to add, change, or remove a DDS Spy or Collector
   source interactively. On macOS, Linux, and x64
   Windows, the editor can discover DDS domains. Allow discovery only on a
   trusted network: it opens a temporary, unauthenticated listener that other
   machines may be able to reach. Otherwise, or if discovery is unavailable,
   choose **Enter a DDS domain manually**.
2. **Review and save.** Make sure every source you want to keep is listed.
   Applying a configuration with an empty or omitted source list clears all
   configured sources. Saving alone changes the file, not the running RTE.
3. **Apply and verify.** If you used the editor, run the apply command it
   prints. If you edited YAML directly, run `rtiai rte apply --config <file>`
   with the file you changed. Run `rtiai rte status` and check
   **Current connection** for each source. **Configuration: applied** means
   RTE accepted the configuration, not that the source is connected.

RTE can apply source changes while running. Changing a startup setting, such
as the MCP port, may restart RTE. Applying changes won't start a stopped RTE.

### Change the model for a running RTE

- **Background RTE (default):** After changing `rte.llm` in YAML, run
  `rtiai rte apply --config <file>`. RTE restarts with the new model settings.
- **Foreground RTE:** `apply` doesn't support model changes. Press **Ctrl+C**
  and relaunch RTE with the updated YAML.
- **OpenAI-compatible model key:** If only the key's value changed, stop RTE
  and start it from the updated environment. Applying unchanged YAML won't
  reload this key.
- **RTI service-account key:** To replace the key used for Connext AI or Cloud
  sources, set the new value in your terminal, then run
  `rtiai rte apply --config <file>` from that terminal.

### Connect an MCP client

Set `rte.mcp.port` to a fixed port so your client's saved URL stays valid
(see [RTE settings](#rte-settings)). Start RTE with `rtiai rte start`, then
register the client you use. If you use a non-default configuration file, pass
`--config <file>` to both commands. These commands connect clients on the same
machine as RTE. A client on another machine cannot use RTE's local URL.

| Client | Register | Verify: look for `connext-run-time-expert` |
| --- | --- | --- |
| Codex | `rtiai rte mcp add codex` | Restart the Codex CLI and run `/mcp`. |
| Claude Code (not Claude Desktop) | `rtiai rte mcp add claude` | Restart Claude Code and run `/mcp`. |
| GitHub Copilot | `rtiai rte mcp add copilot` | Restart the Copilot CLI and run `/mcp`. In VS Code, open a local chat using the **Copilot** harness and run **MCP: List Servers** from the Command Palette. |
| Cursor | `rtiai rte mcp add cursor` | Open **Customize → MCPs** in the editor or run `agent mcp list` in the terminal. |
| OpenCode 2 | `rtiai rte mcp add opencode` | Open your project in OpenCode and run `opencode mcp list`. |

To try the connection, ask your client to use RTE to list the DDS topics it
can see.

#### Registration details

Registration does not start RTE, overwrite or rename existing entries, or
change client approval settings. If you already registered the endpoint
manually, you can keep using that entry.

- **Codex, Claude Code, and GitHub Copilot** require their respective client
  CLIs on your `PATH`. Use `--dry-run` to print the native registration command.
  Codex shares its configuration with the local desktop Codex view. Claude Code
  uses its user configuration; configure Claude Desktop separately. GitHub
  Copilot uses the Copilot CLI's user configuration. Local sessions in the
  GitHub Copilot desktop app and VS Code can use that registration. In VS Code,
  select the **Copilot** harness for the chat session.
- **Cursor** adds an entry to `~/.cursor/mcp.json`, shared by its editor and
  CLI. Use `--dry-run` to print the JSON to merge manually.
- **OpenCode 2** registers RTE across local projects in
  `~/.config/opencode/opencode.json` or `opencode.jsonc`. If you set
  `XDG_CONFIG_HOME`, it uses the `opencode` directory there instead.
  Use `--dry-run` to print the JSON to merge manually.

## Use terminal Chat

Terminal Chat is the chat client included with `rtiai`. Use it to inspect a
live DDS system through RTE and get Connext product guidance in the same
conversation, without installing a separate client. For example, ask which QoS
policies a reader and writer are using, then ask how those policies affect
whether they match.

If you already use an MCP client and only want to inspect your running system,
you can [connect your existing client to RTE](#connect-an-mcp-client).
Terminal Chat is optional.

Run `rtiai chat` in an interactive terminal. If Chat isn't configured yet, it
offers setup.

If your RTE runs on another machine, see [Chat settings](#chat-settings) to
connect to it.

Chat connects to Connext AI for product guidance when needed. This connection
uses your Connext AI sign-in, not your Chat model's API key or an RTI
service-account key. Chat asks before connecting, reuses a saved login when
possible, and asks before opening a browser to sign in. Connection or sign-in
consent is separate from tool approval:

- **RTE tools** run without approval by default. Set
  `chat.mcp.rte.requireToolApproval: true` to review those calls.
- **Connext AI tools** ask before sending their arguments to RTI or to your
  configured custom endpoint. The prompt shows the tool and arguments. You can
  deny, allow once, or allow all tools from that server during the current
  session. The same choices apply when you opt in to RTE approvals.

Choosing **Allow all** for Connext AI tools doesn't change approvals for RTE
tools, or vice versa. The choice lasts only for the current Chat session.
RTE approval settings do not determine where your configured AI model processes
data.

| Chat command | Action |
| --- | --- |
| `/help` | Show Chat commands and controls. |
| `/status` | Show connections and approval policy for each enabled expert. |
| `/reconnect` | Retry configured expert connections. |
| `/approvals ask` | Clear session-wide tool approvals and restore the configured policy. |
| `/clear` | Start a new conversation and clear the displayed transcript. |
| `/exit` | Leave Chat without stopping RTE. |

Press **Enter** to send. In the styled terminal, use **Alt+Enter** for a
newline; a trailing backslash continues on the next line in either mode.
**Ctrl+C** cancels an active turn or exits when idle. A cancelled or failed turn
does not undo completed tool actions.

## YAML configuration

The setup wizard saves your settings in `~/.rti/ai/rtiai.yaml` by default.
You can edit that file directly. Use an `rte` section for Run-Time Expert, a
`chat` section for Terminal Chat, or both. If you use another file, pass
`--config <file>` when you run setup, start RTE, apply changes, or launch Chat.

Starting from scratch? Choose one command to generate a commented template
without installing software:

| Template | Command |
| --- | --- |
| Both | `rtiai setup --init-config` |
| RTE only | `rtiai rte setup --init-config --config ./rte.yaml` |
| Chat only | `rtiai chat setup --init-config --config ./chat.yaml` |

After editing the template, use the same file for each command:

- **First RTE setup:** Run `rtiai rte setup --config ./rte.yaml`, then
  `rtiai rte start --config ./rte.yaml`.
- **RTE already running:** To apply source changes, run
  `rtiai rte apply --config ./rte.yaml`. For model changes, see
  [Change the model for a running RTE](#change-the-model-for-a-running-rte).
- **Chat:** Run `rtiai chat --config ./chat.yaml`. If Chat is already open,
  exit and relaunch it to load the changes.

Replace the example paths with your own. For a combined file, pass the same
path to RTE and Chat.

If your model requires an API key, store it in an environment variable and
reference it in YAML as `${VARIABLE_NAME}`. For example, use
`apiKey: "${OPENAI_API_KEY}"` if your key is stored in `OPENAI_API_KEY`.

### RTE only

This example uses an OpenAI-compatible model and inspects DDS domain `0`.
Replace the model URL and ID before starting RTE.

```yaml
rte:
    mcp:
        port: 3001
    llm:
        provider: openai-compatible
        baseUrl: https://model.example.com/v1
        model: your-model-id
        authentication: api-key
        apiKey: "${OPENAI_API_KEY}"
    sources:
        - kind: spy
          domainId: 0
```

### Chat only

Save this example as `./chat.yaml` and replace `your-model-id` with an OpenAI
model your account can access. Set `OPENAI_API_KEY` in your terminal for the
model, then run `rtiai chat --config ./chat.yaml`. Chat uses a separate
Connext AI sign-in for product guidance. No local RTE is needed.

```yaml
chat:
    llm:
        baseUrl: https://api.openai.com/v1
        model: your-model-id
        api: responses
        authentication: api-key
        apiKey: "${OPENAI_API_KEY}"
    mcp:
        rte:
            enabled: false
        connextAi:
            enabled: true
```

### RTE and Chat together

This example assumes a keyless, local OpenAI-compatible server with a model
that supports streaming and tool calls. Adjust its URL and model ID. RTE picks
an available MCP port, and Chat discovers it without a hard-coded URL.

```yaml
rte:
    llm:
        provider: openai-compatible
        baseUrl: http://127.0.0.1:8000/v1
        model: your-local-model-id
        authentication: none
    sources:
        - kind: spy
          domainId: 0
chat:
    llm:
        baseUrl: http://127.0.0.1:8000/v1
        model: your-local-model-id
        api: chat-completions
        authentication: none
    mcp:
        rte:
            enabled: true
        connextAi:
            enabled: false
```

### RTE settings

For both RTE and Chat, use YAML booleans and integers where shown. The CLI
rejects unknown fields and invalid types.

| Setting | Meaning and default |
| --- | --- |
| `rte.mcp.port` | Set a port from `1` to `65535` for a stable MCP URL. If that port is in use, RTE won't start. Omit this setting to use port `3001` when available. Otherwise, the operating system selects a free port. Run `rtiai rte status` to see which port RTE is using. |
| `rte.llm` | If you omit `rte.llm`, RTE uses Connext AI. Set `CONNEXT_AI_API_KEY` to your RTI service-account key. |
| `rte.sources` | Ordered source list. Each entry is a Spy or Collector. Omitted or empty means no configured sources. |
| `rte.cloud.url` | RTE uses this URL to connect to Connext Cloud databuses and observability services. Defaults to `https://cloud.rti.com`. Use HTTPS without embedded credentials, a query string, or a fragment. |
| `rte.ai.topicDataConsentAccepted` | Optional boolean. `true` records acceptance of the [AI Databus Access Addendum][ai-databus-addendum] and enables AI access to live topic payloads. |
| `rte.agentViews.expirationMinutes` | How long RTE keeps an Agent View after creating or last using it. Set a whole number of minutes, at least `1`. Default: `30`. Changing this setting restarts RTE on apply. |
| `rte.telemetry.enabled` | Usage reporting is enabled by default. Set `false` to opt out of RTE setup and runtime usage reporting. |

To answer questions about your DDS system, RTE generates code that queries a
model of the running system. RTE caches this code as an **Agent View**, not
the answer. If you ask an equivalent question later, RTE can run the same code
against the current model instead of generating it again. Each reuse resets
the expiration timer.

#### Model settings

Omit `rte.llm` to use Connext AI by default. To configure a provider
explicitly, set these fields under `rte.llm`:

| Setting | Meaning and default |
| --- | --- |
| `rte.llm.provider` | Required when `rte.llm` is present. Use `connext-ai` or `openai-compatible` (including for OpenAI itself). |
| `rte.llm.baseUrl` | API base URL, such as `https://api.openai.com/v1` for OpenAI. Required for `openai-compatible`; omit for `connext-ai`. |
| `rte.llm.model` | Model ID available to your account that supports OpenAI-compatible Chat Completions. Required for `openai-compatible`; omit for `connext-ai`. |
| `rte.llm.authentication` | Use `api-key` for OpenAI or another endpoint that requires a key; use `none` for an endpoint that does not. Required for `openai-compatible`; omit for `connext-ai`. |
| `rte.llm.apiKey` | Environment reference, not the key itself (for example, `${OPENAI_API_KEY}`). Optional for `connext-ai`; required with `authentication: api-key`; omit with `authentication: none`. |

For example, to use OpenAI, choose a model your account can access:

```yaml
rte:
    llm:
        provider: openai-compatible
        baseUrl: https://api.openai.com/v1
        model: gpt-6.2-sol
        authentication: api-key
        apiKey: "${OPENAI_API_KEY}"
```

To select Connext AI explicitly, set:

```yaml
rte:
    llm:
        provider: connext-ai
```

Connext AI still requires an RTI service-account key. If you omit `apiKey`,
RTE reads `CONNEXT_AI_API_KEY`, falling back to `CONNEXT_CLOUD_API_KEY` if
the first is unset or empty. To use a different variable, set
`apiKey: "${MY_RTI_KEY}"`. RTE then requires that variable and does not fall
back to either default.

#### Source settings

Each entry in `rte.sources` tells RTE where to get data. Choose one of two
source kinds per entry. The source tables use field names relative to that entry:

- **Spy (`kind: spy`)** — Inspect a DDS domain directly. Specify the domain
  connection in YAML, use a named RTI Cloud databus, or load an existing XML
  configuration.
- **Collector (`kind: collector`)** — Read observability telemetry. Connect to
  an existing Collector, such as one provided by an observability service, over
  WebSocket. Alternatively, let RTE manage a local Collector.

To add or edit a named RTI Cloud databus, an XML-based Spy source, or a
Cloud-authenticated Collector, edit the YAML directly. Neither interactive
setup nor `rtiai rte sources edit` supports those changes, but
`rtiai rte sources edit` can remove all three source types.

Editing a source with `rtiai rte sources edit` preserves its existing DDS
security settings. If interactive setup or `rtiai rte sources edit` marks a
source as needing DDS security, complete its
[DDS security settings](#dds-security) in YAML before starting RTE or applying
the configuration.

##### Spy settings

Set `kind: spy`. For a direct DDS connection, configure the domain and peers.
For a named RTI Cloud databus, set `databusName` instead. For an XML-based
connection, set `qosFilePath`; do not combine it with `databusName`,
`initialPeers`, or inline `security`.

| Setting | Meaning and default |
| --- | --- |
| `domainId`, `domainTag` | DDS domain ID and tag for a direct or XML-based Spy. Defaults: `0` and an empty tag. |
| `initialPeers` | Initial discovery peers for a direct connection. Defaults to `udpv4://239.255.0.1`, `udpv4://127.0.0.1`, and `shmem://`. Use `[]` for an explicitly empty list. |
| `discoveryProtocol` | Discovery protocol for a direct connection. Defaults to `SPDP`; set to `SPDP2` if your domain uses SPDP2. |
| `security` | [DDS security settings](#dds-security) for a secure direct connection. An XML-based Spy takes its security settings from its QoS instead. |
| `databusName` | Name of the RTI Cloud databus. RTE looks up the connection using [Cloud credentials](#cloud-credentials); do not put the key in the source entry. |
| `qosFilePath` | Path to the existing XML configuration for an XML-based Spy. |
| `qosProfile`, `typeParticipant` | Optional QoS profile and XML type-mapping selection for an XML-based Spy. |
| `workingDirectory` | Working directory for an XML-based Spy. Defaults to the XML file's directory. |
| `environmentVariables` | Optional environment variables with string values for an XML-based Spy. |

Example XML-based Spy:

```yaml
rte:
    sources:
        - kind: spy
          domainId: 4
          qosFilePath: ./dds/spy.xml
          qosProfile: MyLibrary::MyProfile
```

##### Collector settings

Set `kind: collector`. To connect to an existing Collector, provide its
WebSocket endpoint. To run a local Collector, select `mode: managed` and
provide a free WebSocket port.

| Setting | Meaning and default |
| --- | --- |
| `mode` | `external` (default) connects to an existing Collector; `managed` runs a local Collector. |
| `serverUrl` | Required for an external Collector. Use the WebSocket URL of the Collector or its proxy, not the observability service's dashboard URL. Omit embedded credentials, a query, and a fragment. |
| `authentication` | External Collector authentication. Defaults to `none` for `ws://` and `basic` for `wss://`. See the modes below. |
| `username`, `password` | External Collector credentials for `basic` authentication only. |
| `port` | Required for a managed Collector. Choose a free local WebSocket port from `1` to `65535`. The setup wizard uses `19098`. |
| `domainId`, `domainTag` | Managed Collector's observability domain, not the application's DDS domain. Omitted YAML fields default to `0` and an empty tag; the setup wizard uses `101` and `RTI_o11y`. |
| `security` | Managed Collector only. If the observability domain requires DDS security, add a [`security` block](#dds-security) at the same level as `port`. |

**External Collector authentication modes:**

| `authentication` | URL | Credentials |
| --- | --- | --- |
| `none` | `ws://` | No username or password. Default for `ws://`. |
| `basic` | `wss://` | Set `username` to the username and `password` to an environment reference. Default for `wss://`. |
| `cloud` | `wss://` | RTE reads the service-account key from its environment (see [Cloud credentials](#cloud-credentials)). Omit `username` and `password`. |

Example external Collector with basic authentication:

```yaml
rte:
    sources:
        - kind: collector
          serverUrl: wss://collector.example.com
          authentication: basic
          username: operator
          password: "${COLLECTOR_PASSWORD}"
```

Example managed local Collector. Its local WebSocket does not have TLS or
authentication; DDS security on the observability domain does not protect the
WebSocket. Use an external Collector when you need a protected endpoint.

```yaml
rte:
    sources:
        - kind: collector
          mode: managed
          domainId: 101
          domainTag: RTI_o11y
          port: 19098
```

Do not configure the same Spy domain ID and tag twice, or the same Collector
endpoint twice.

##### Cloud credentials

Configure the Cloud source in YAML. Set the RTI service-account key in the
environment where you start RTE, not in the YAML file. By default, RTE reads
`CONNEXT_AI_API_KEY`.

RTE needs an RTI service-account key to look up a named Cloud databus or connect
to a Collector with `authentication: cloud`. If your model provider is Connext
AI, RTE uses the same RTI key for these sources; no second key is needed.

With an OpenAI-compatible provider, supply the RTI key separately from any
model credentials. For example, for OpenAI, set both keys in the terminal where
you start RTE:

```bash
export OPENAI_API_KEY="<your OpenAI API key>"
export CONNEXT_AI_API_KEY="<your RTI service-account key>"
```

Set `rte.llm.apiKey` to `"${OPENAI_API_KEY}"` for the model. RTE reads
`CONNEXT_AI_API_KEY` from the environment for Cloud access; do not put the key
under `rte.cloud`. When RTE looks up the RTI key automatically, it falls back
to `CONNEXT_CLOUD_API_KEY` if `CONNEXT_AI_API_KEY` is unset or empty. An
explicit `${NAME}` reference uses only the named variable.

##### DDS security

For direct Spy or managed Collector sources, add `security` when the DDS
domain requires it. Use your organization's existing DDS security settings.
The field names below are relative to the source's `security` block.

| Setting | Meaning and default |
| --- | --- |
| `securityType` | Required. Choose `lightweight` for pre-shared-key security or `full` for certificate-based security. |
| `preSharedSecret.mode` | A pre-shared secret is required for lightweight security and optional for full security. Set `mode` to `data` or `file` when providing one. |
| `preSharedSecret.id`, `preSharedSecret.seed` | Required in `data` mode: the shared key's numeric ID and an environment reference for its seed. |
| `preSharedSecret.file` | Required in `file` mode: path to the pre-shared secret file. Omit `seed` in this mode. |
| `pskProtectionKind` | Lightweight only. `ENCRYPT` (default), `SIGN`, or `NONE`. |
| `pskSymmetricCipherAlgorithm` | Cipher for a configured pre-shared secret. `AUTO` (default), `AES128+GCM`, `AES256+GCM`, or `SM4+GCM`. |
| `identityCa`, `identityCertificate`, `privateKey` | Full only. Required paths to the identity CA certificate, the participant's identity certificate, and its private key. |
| `permissionsCa`, `governanceDocument`, `permissionsDocument` | Full only. Required paths to the permissions CA certificate, signed governance document, and signed permissions document. |
| `privateKeyPassword` | Full only. Optional environment reference for the participant's private-key password. |
| `crl` | Full only. Optional path to a certificate revocation list. |
| `keyEstablishmentAlgorithm` | Full only. `AUTO` (default), `DHE+MODP-2048-256`, `ECDHE-CEUM+P256`, or `ECDHE-CEUM+P384`. |
| `encryptionAlgorithm` | Full only. `AUTO` (default), `AES128+GCM`, or `AES256+GCM`. |
| `securityAdvanceNoticeExpiration` | Full only. Nonnegative integer seconds, default `3600`. |
| `keyRevisionEnabled` | Full only. Boolean, default `false`. |

Example lightweight configuration:

```yaml
rte:
    sources:
        - kind: spy
          domainId: 1
          security:
              securityType: lightweight
              preSharedSecret:
                  mode: data
                  id: 1
                  seed: "${PSK_SEED}"
```

Example full configuration:

```yaml
rte:
    sources:
        - kind: spy
          domainId: 2
          security:
              securityType: full
              identityCa: ./security/identity-ca.crt
              identityCertificate: ./security/spy.crt
              privateKey: ./security/spy.key
              permissionsCa: ./security/permissions-ca.crt
              governanceDocument: ./security/governance.p7s
              permissionsDocument: ./security/permissions.p7s
```

### Chat settings

Use `chat.llm` to choose the model that powers terminal Chat and `chat.mcp` to
choose which experts it can use: RTE, Connext AI, or both.

| Setting | Meaning and default |
| --- | --- |
| `chat.llm.baseUrl`, `chat.llm.model` | Required model endpoint and model ID. |
| `chat.llm.authentication` | Required: `api-key` or `none`. |
| `chat.llm.apiKey` | Environment reference required for `api-key`; omit for `none`. |
| `chat.llm.api` | `responses` or `chat-completions`. Handwritten YAML defaults to `responses` if omitted; the wizard selects a mode for the chosen provider. |
| `chat.mcp.rte.enabled`, `chat.mcp.connextAi.enabled` | Set both explicitly. At least one must be `true`. |
| `chat.mcp.rte.url` | Optional explicit RTE MCP URL. Omit to discover and, if needed, start local RTE. |
| `chat.mcp.rte.managed` | With `true`, Chat uses managed local discovery even if a fixed URL is recorded. Combined setup saves that URL for reference when the RTE port is fixed. |
| `chat.mcp.rte.requireToolApproval` | Default `false`. The deprecated `chat.mcp.requireToolApproval` key is an alias; the RTE-specific key takes precedence. Neither controls Connext AI approvals. |
| `chat.mcp.connextAi.url` | Default `https://ai.rti.com/mcp`. Chat does not forward RTI login credentials to custom origins. |
| `chat.mcp.toolTimeoutSeconds` | Tool timeout in whole seconds, `1`–`3600`; default `180`. |
| `chat.mcp.maxToolResultCharacters` | Maximum serialized tool-result length, `1000`–`20000000` characters; default `500000`. Oversized results are withheld from the model. |

To connect Chat to RTE on another machine, set `chat.mcp.rte.url` to its HTTPS
MCP endpoint and omit `chat.mcp.rte.managed` or set it to `false`. Chat
connects without starting RTE. If you host RTE, configure TLS and access
controls on the HTTPS gateway and keep RTE's local MCP endpoint private.
`rtiai` does not set up or secure the gateway.

Remote MCP URLs require HTTPS; HTTP is allowed for loopback MCP URLs. MCP URLs
must not include embedded credentials, a query, or a fragment. Model URLs are
separate: HTTP and HTTPS are accepted, but prefer HTTPS for remote models to
avoid exposing API keys, prompts, and data.

### Environment references and paths

Use literal YAML values except in the fields below. A reference must be the
entire value, such as `"${OPENAI_API_KEY}"`. The CLI reads the variable when
using the setting, without writing its value back to YAML.

| Setting | Meaning and default |
| --- | --- |
| `rte.llm.apiKey`, `chat.llm.apiKey` | When supplied, use an environment reference for the model key. |
| Collector `password` | Use an environment reference for the password. Write the username directly. |
| DDS `security.privateKeyPassword`, `security.preSharedSecret.seed` | When supplied, use an environment reference for the secret. |
| `rte.cloud.url` | Use a literal HTTPS URL or a reference such as `"${RUNTIME_EXPERT_CLOUD_URL}"`. Defaults to `https://cloud.rti.com`. |

When updating an existing configuration, replace inline secrets with references
and replace references in other fields with literal values. For example, use
`privateKey: ./security/spy.key`: this is a file path, not the key itself.
Partial substitutions such as `"${CERT_DIR}/spy.key"` are not supported.

Relative XML, working-directory, and DDS security file paths resolve from the
YAML file's directory. Use filesystem paths, not `file:` URLs or `~`. At
startup and apply, files must be readable and working directories must exist.

## Update the CLI

Run `rtiai update --check` to see whether an update is available. To update:

- **Homebrew:** run `brew upgrade rtiai`.
- **Standalone macOS or Linux:** run `rtiai update`.
- **Windows:** rerun the PowerShell installer.

On eligible commands, `rtiai` automatically checks for a new release at most
once a week and prints a notice if one is available. It does not install
updates automatically.

### Advanced update options

The shell and PowerShell installers accept `VERSION` to select a release and
`INSTALL_DIR` to select the destination.

Set `RTIAI_NO_UPDATE_CHECK=1` to skip the automatic check without disabling
`rtiai update --check` or `rtiai update`.

A standalone update can repair incompatible RTE dependencies. If that requires
stopping RTE, the updater asks first and prints the restart command if you
proceed. If you decline or the updater can't prompt for confirmation, it exits
without updating and leaves RTE running. Run the update interactively and
approve the stop, or stop RTE yourself and retry.

If a new Connext Professional installation is required, accept the
[Connext Professional Software License Agreement (PDF)][connext-professional-license]
when prompted. For automation, use `--accept-connext-license` with
`rtiai update` or the shell installer, or `-AcceptConnextLicense` with the
PowerShell installer.

After a Homebrew or administrator upgrade, run `rtiai rte doctor` as your
usual user. If it reports missing or incompatible dependencies, stop RTE
and run `rtiai rte setup` with the same configuration.

## Command reference

Prefix each command with `rtiai`. Use `--help` (or `-h`) on any command.
`rtiai --version` prints the installed CLI version.

| Command | Options |
| --- | --- |
| `setup` | `--config <file>`, `--force`, `--non-interactive`, `--init-config`, `--accept-connext-license`, `--accept-rte-terms`, `--device` |
| `rte setup` | Same as `setup`. |
| `chat setup` | `--config <file>`, `--non-interactive`, `--init-config` |
| `rte license` | `--config <file>`, `--non-interactive`, `--device` |
| `rte start` | `--config <file>`, `--foreground`, `--browser <path>` |
| `rte status`, `rte stop`, `rte apply`, `rte sources edit` | `--config <file>` |
| `rte logs [spy\|tool-audit]` | `--config <file>` |
| `rte mcp add <codex\|claude\|copilot\|cursor\|opencode>` | `--config <file>`, `--dry-run` |
| `chat`, `doctor`, `rte doctor` | `--config <file>` |
| `update` | `--check`, `--force`, `--accept-connext-license` |
| `logout` | No options. Clears saved CLI logins, not RTE or environment variables. |
| `clean` | `--component <rte\|chat\|both>`, `--config <file>`, `--yes` |
| `rte clean`, `chat clean`, `uninstall`, `rte uninstall` | `--config <file>`, `--yes` |

`--config` selects a YAML file. For `rte apply` and `rte doctor`, supply it
when there is no default configuration. `rtiai doctor` without a configuration
reports saved login status. `rte start --browser <path>` selects a
Chrome/Chromium executable. Setup `--force` re-provisions dependencies;
update `--force` can reinstall a matching release. Use `--init-config` to
generate a template without provisioning. Use `--device` for interactive
sign-in, not with `--non-interactive` or `--init-config`.

To inspect or replace your Connext activation license after setup, run
`rtiai rte license`. For evaluation-license sign-in without a local browser,
run `rtiai rte license --device` and enter the displayed code on another device
when prompted.

### Browse RTE logs

Run `rtiai rte logs` in a terminal to follow errors. Press `l` to open the
file picker, then use the up and down arrow keys and `Enter` to select a view.
Under **RTE runtime logs**, **View all** combines the logs from the current RTE
run or the most recent run after RTE stops. You can also open individual logs,
such as the server, RTE console, Spy, or Tool Audit. To open an installer log,
choose a file under **Setup logs**.

- Press `e` for errors, `w` for warnings and errors, or `a` for all lines.
- Press `/` to search the retained lines in the current view and severity
  filter. Type a word or phrase and press `Enter`. Use `n` or `N` to move to
  the next or previous matching line, or `Esc` to clear the search. A match
  pauses the view. Press `Space` or `End` to resume following the logs.
- Use the left and right arrow keys to switch logs. Hold `Shift` with those
  keys to scroll horizontally through long lines.
- Scroll one line with the up and down arrow keys, or one page with
  `Page Up` / `Page Down` (`Ctrl+U` / `Ctrl+D`). Press `Home` (`g`) to jump to
  the oldest retained line or `End` (`Shift+G`) to jump to the latest and
  resume following.
- Press `Space` to pause or resume, or `q` to quit. If RTE restarts while you
  are paused, press `Space` or `End` to follow the new run.
- Run `rtiai rte logs spy` or `rtiai rte logs tool-audit` to start in that view.

Redirected output prints a finite snapshot with an error summary and recent
context. Without a source argument, it falls back to setup logs when no RTE
runtime logs are available.

### Reset or uninstall

`rtiai rte clean` stops RTE and removes its YAML settings, keeping installed
software, logs, and saved credentials. `rtiai chat clean` removes Chat
settings without stopping RTE. `rtiai clean` lets you select either or both.
Review the confirmation; for scripts, specify the component and pass `--yes`
only when you intend to skip confirmation.

`rtiai uninstall` stops RTE, removes its managed installation and logs, and
clears both RTE and Chat settings from the selected YAML file. To keep Chat
settings, use `rtiai rte uninstall` instead. Both commands preserve the CLI
executable, saved credentials, the shared license, and Connext installations
still used by other software.

### Shell completion

For zsh, add this line to `~/.zshrc` after `compinit`:

```zsh
source <(rtiai completion zsh)
```

For Bash, add `source <(rtiai completion bash)` to `~/.bashrc`. For Fish,
save the script in the user completions directory:

```fish
mkdir -p ~/.config/fish/completions
rtiai completion fish > ~/.config/fish/completions/rtiai.fish
```

For PowerShell, add this line to `$PROFILE` if your execution policy permits it:

```powershell
rtiai completion powershell | Out-String | Invoke-Expression
```

## Troubleshooting

1. Run `rtiai rte status` to see whether RTE is running, its MCP URL, and
   whether the configuration applied. Status also lists the log paths.
2. Run `rtiai rte doctor` to check startup requirements and local runtime
   health. If RTE is stopped, Doctor checks prerequisites such as dependencies,
   permissions, and port availability. If RTE is running, it checks the server,
   headless browser, and local endpoints.
3. Run `rtiai rte logs` to read errors and events. The viewer opens on the
   current or most recent RTE run. Press `l` to find installer output under
   **Setup logs**. Redirected output falls back to setup logs when no runtime
   logs are available and no source argument was given. See
   [Browse RTE logs](#browse-rte-logs) for viewer controls.

| Problem | What to check |
| --- | --- |
| RTE setup or dependencies are missing | Run `rtiai rte setup` using the same configuration, then retry startup. |
| Connext license is missing or invalid | Run `rtiai rte license` to inspect or replace it. |
| Auth or model listing fails | Check the selected endpoint and the relevant model or service-account key in the invoking terminal. For Chat's Connext AI expert, check your saved login instead. |
| A DDS source is not connected | Check the domain ID, tag, peers, and DDS security. Use `rtiai rte status` for the source state and `rtiai rte logs` for the source log. |
| Source status shows **Previous instance: stopped** | This refers to the old source instance. Check **Current connection** for the current one. |
| A fixed port is occupied | Free the port or change it in YAML. Update external MCP registrations if the RTE port changes. |
| Chat's model rejects tools | Check that the selected model supports streaming and tool calling and that `chat.llm.api` matches the provider. |
| A tool result is too large | Ask for fewer rows or specific fields before raising the result limit. A higher limit does not give the model a larger context window. |

## License

Use of Connext Run-Time Expert (RTE) is subject to the
[Connext AI Terms][connext-ai-terms]. The
[AI Databus Access Addendum][ai-databus-addendum] covers AI access to live DDS
topic payloads. Accept it only if your organization authorizes you to grant
that access on its behalf.

[connext-ai-terms]: https://www.rti.com/general/connext-ai-terms-of-use
[connext-professional-license]: https://www.rti.com/hubfs/RTI%20Software%20License%20Agreement%20%234000%20%28Rev03-25%29.pdf
[ai-databus-addendum]: https://www.rti.com/general/ai-databus-access-addendum
