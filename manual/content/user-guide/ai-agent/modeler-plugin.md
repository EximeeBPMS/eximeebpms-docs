---
title: 'EximeeBPMS Plugin for Camunda Modeler'
description: "Model ad-hoc subprocesses and AI agents in Camunda Modeler without editing XML: properties panel, element template defaults, conversion of older files and checks of what the engine rejects at deployment."
weight: 5
menu:
  main:
    identifier: 'ai-agent-modeler-plugin'
    parent: 'ai-agent-element-templates'
---

{{< note title="Enterprise Edition only" class="warning" >}}
The plugin models features of the Enterprise engine: the ad-hoc subprocess,
the AI agent's worker-driven mode and the identity links of a user task. It works in Camunda Modeler's **Camunda 7**
mode; Camunda 8 diagrams are left alone. Tested with Camunda Modeler 5.53.0.
{{< /note >}}

Without the plugin, Camunda Modeler has no fields for the ad-hoc subprocess's
`adHoc` element, which you then write in the
[XML]({{< ref "/user-guide/ai-agent/ad-hoc-in-xml.md" >}}). With it:

* the properties panel of an ad-hoc subprocess edits how it runs — elements
  activated by the engine, or an external worker such as the AI agent with its
  topic and task priority — its active elements, its output collection and
  output element, and the turn history the worker reads;
* applying the **AI Agent** [element template]({{< ref "/user-guide/ai-agent/element-templates.md" >}})
  also creates the output collection `toolCallResults` and the output element
  the agent expects;
* the *Problems* view reports what the engine would reject at deployment —
  start or end events inside the subprocess, a completion condition beside a
  worker topic, an output collection named as an engine variable, `fromAi`
  declarations that contradict each other and more — and warns of a tool
  without documentation, which the model needs to choose it;
* the properties panel of a user task edits its
  [identity links]({{< ref "/reference/bpmn20/tasks/user-task.md#identity-links" >}}) in the
  group *Identity links*, in plugin versions after 1.0.0;
* a file that contains `camunda:adHoc` or `activiti:adHoc` is converted to
  `eximeebpms:adHoc` when it is opened, so that nothing is lost on save;
  plugin versions after 1.0.0 convert the `identityLink` of a user task likewise.

## Install the plugin

1. Obtain `camunda-modeler-plugin-eximeebpms-<version>.zip`, released with the
   EximeeBPMS Modeler packages, through the channel you receive Enterprise
   artifacts from.
2. Unpack it into the `resources/plugins` folder of Camunda Modeler's
   installation directory, or of its user data directory:
   `%APPDATA%\camunda-modeler\resources\plugins` on Windows,
   `~/Library/Application Support/camunda-modeler/resources/plugins` on macOS,
   `~/.config/camunda-modeler/resources/plugins` on Linux. The folder
   `camunda-modeler-plugin-eximeebpms` must contain `index.js`.
3. Restart Camunda Modeler.

Install the element templates of the AI agent and the connectors as described in
[Modeling and Element Templates]({{< ref "/user-guide/ai-agent/element-templates.md" >}}).

## Model an AI agent

1. Create a BPMN diagram for **Camunda 7**, draw an expanded subprocess and
   change its type to *Ad-hoc sub-process*. Model its tools inside it, without
   incoming sequence flows, each with a documentation that tells the model what
   it does. In the version selector of the status bar, keep the latest
   Camunda 7 version, 7.24: Camunda Modeler picks its own checks by this
   version, and the EximeeBPMS engine ignores it. The *Default Camunda 7
   version* in Camunda Modeler's settings sets it for new diagrams.
2. Select the subprocess, choose *Template* › *Select* and pick **AI Agent**.
   The template sets the worker topic; the plugin adds the output collection and
   its output element. Fill in the provider and the prompts in the template's
   groups.
3. Check the *Implementation*, *Output collection* and *Turn history* groups. An
   external worker decides when the subprocess completes, so the *Completion*
   group is hidden; the plugin removes a completion condition when a topic is set.

{{< img src="../img/modeler-plugin-properties.png" title="An ad-hoc subprocess with the AI Agent template applied: the worker's topic and the output collection the agent expects" >}}

For an ad-hoc subprocess whose elements are activated by the engine or through
the API, keep *Type* at *BPMN* and set the active elements, the output collection
and the completion condition. The
[BPMN reference]({{< ref "/reference/bpmn20/subprocesses/ad-hoc-subprocess.md" >}})
describes each setting.

## Choose values from the worker's catalog

The fields of the AI templates are free text. Connected to a worker, the plugin
also offers the worker's
[catalog for modelers]({{< ref "/user-guide/ai-agent/providers.md#the-catalog-for-modelers" >}})
as choices: the configured providers, the models of the chosen provider, the
memory stores, the MCP clients, the tools of an MCP client and the names of the
secrets.

1. Click **AI catalog** in the status bar.
2. Enter the catalog URL,
   `https://<worker>/actuator/aiagentcatalog`. Plain `http` is accepted only
   for `localhost`, `127.0.0.1` and `[::1]`.
3. In *Authentication*, choose one of the following. The user needs the
   worker's `catalog` role.

   * *Engine username and password*.
   * *Bearer token*: a token you obtained from your identity provider.
   * *Single sign-on (browser)*: enter the identity provider's issuer URL, the
     client ID and the scope.

4. Click **Connect**, or **Sign in** for single sign-on. For single sign-on,
   Camunda Modeler shows a code and opens the identity provider's sign-in page
   in your browser. Sign in there and confirm the code. The dialog connects
   when you finish; **Cancel** stops waiting.

After a successful connection the plugin saves only the URL, the
authentication mode and the single sign-on settings. The password or token is
kept until Camunda Modeler closes or you click **Disconnect**. Single sign-on
renews its token while the identity provider allows; after that, sign in
again. Camunda Modeler sends its requests without an `Origin` header, so
neither the worker nor the identity provider needs a CORS setting for it.

Single sign-on uses the OAuth 2.0 device authorization grant. In the identity
provider, register a public client with that grant enabled, and add mappers
that put the worker's audience and the user's groups into the access token
(see the worker's OIDC settings in
[Who may call the endpoint]({{< ref "/user-guide/ai-agent/jdbc-storage.md#who-may-call-the-endpoint" >}})).
The issuer URL must use `https`, except on `localhost`, `127.0.0.1` and
`[::1]`, and the identity provider must publish its device authorization and
token endpoints on the issuer's origin (same scheme, host and port).

An administrator can preset the dialog for everyone: a `catalog.json` file
next to the plugin's `index.js` gives the URL, the authentication mode and the
single sign-on settings. What a user saves in the dialog overrides it.
Credentials in the file are ignored.

```json
{
  "url": "https://worker.example.com/actuator/aiagentcatalog",
  "mode": "oidc",
  "oidc": {
    "issuer": "https://login.example.com/realms/bpms",
    "clientId": "eximeebpms-modeler",
    "scope": "openid"
  }
}
```

`mode` is `basic`, `bearer` or `oidc`.

Each field shows the list or a text field, not both: choose *Enter manually…*
in the list to type a value, and *Choose from the catalog* to go back. A value
the list does not offer opens as text. *None* at the top of the list clears a
value the list shows. Clearing the provider reference turns the model into
text and keeps its value; when the worker allows inline provider settings, the
inline provider fields come back. A list of more than ten entries also
gets a search field.

Choosing a provider from the list also empties the other filled provider
fields, the model included, because they belonged to the previous provider.
Choose the model again: without one, the agent uses the new provider's
default model. One undo restores all the values.

Names that contain `${` or `#{` are not listed, because the engine would
evaluate them as expressions. A field with a list whose value is a script, a
list or a map in the BPMN file is shown as such and not edited; *Remove it*
deletes it, except in *Included tools*. A list of tool names is read into the
checklist.

If a list cannot be read, the field says so and stays free text; if the worker
cannot be reached at all, the fields are plain text again. Once the catalog is
loaded, the empty inline provider fields are hidden when the worker does not
allow inline provider settings or a provider reference is chosen; the models
then come from the referenced provider. A filled inline field next to a
reference is marked, because the worker rejects an element with both: clear
one of them. The *Included tools* and *Excluded tools* fields of the **MCP
Client** template offer the client's tools; an expression such as `${...}` in
them stays free text. In *Included tools*, *All tools of the server* is a
choice of its own: the last selected tool cannot be cleared, because an empty
list exposes every tool.

## Check the model

The *Problems* view lists the deployment errors the engine would report, on the
element the engine would name. Correct them before you deploy.

{{< img src="../img/modeler-plugin-problems.png" title="The Problems view with an output collection named as a variable the engine keeps, and a tool without documentation" >}}

The checks are a preview; the engine's checks at deployment remain the
reference. The script check assumes the engine's script guard in `ENFORCE` mode.

## Open older diagrams

A diagram written with `camunda:adHoc`, as the XML recipe of earlier releases
showed, is converted to `eximeebpms:adHoc` when it is opened, and the
subprocess's panel says so. Camunda Modeler writes the converted form only
after a change — until then *Save* does nothing and *Save As* writes the file as
it was opened — so make an edit and save. The engine reads
both forms; `eximeebpms:adHoc` is the one Camunda Modeler without the plugin
keeps.

The diagrams the plugin saves open in Camunda Modeler without the plugin, which
keeps the `eximeebpms:` elements unchanged but cannot edit them.

{{< note title="Plugin 1.0.0 drops identity links" class="warning" >}}
Plugin version 1.0.0 does not know `eximeebpms:identityLink` and drops it from a user task when
it saves the diagram. Update the plugin before you open such a diagram. Camunda Modeler without the
plugin keeps the element.
{{< /note >}}

## Embed the same support in a web modeler

The plugin is built from `bpmn-js` packages that a web application embedding
`bpmn-js` registers the same way: `@eximeebpms/bpmn-moddle`,
`@eximeebpms/bpmn-js-adhoc`, `@eximeebpms/bpmn-js-identity-links`,
`@eximeebpms/bpmnlint-plugin-eximeebpms` and the
element templates as `@eximeebpms/element-templates`, from the EximeeBPMS npm
repository. Ask your EximeeBPMS contact for access and for the integration guide.
A web modeler with `@eximeebpms/bpmn-moddle` 1.0.0 drops identity links on save, as the plugin of that version does.
