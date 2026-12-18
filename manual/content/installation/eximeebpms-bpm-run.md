---

title: "Install EximeeBPMS Run"
weight: 05

menu:
  main:
    name: "Remote Engine Distribution"
    identifier: "installation-eximeebpms-bpm-run"
    parent: "installation-guide"
    pre: "Install EximeeBPMS Run, an easy to configure remote engine distribution of EximeeBPMS. No Java knowledge necessary."
---

{{< note title="What is a Remote Engine Distribution?" class="info" >}}
If you need a Remote or Shared Engine Distribution depends on your use-case. Check out the [architecture overview]({{<ref "/introduction/architecture.md" >}}) for more information.
{{< /note >}}

This page describes the steps to execute EximeeBPMS Run.

# Requirements
Install Java 21 (Java Runtime Environment or JDK) for either edition. Enterprise Edition also supports Java 25.
See [Supported environments]({{< ref "/introduction/supported-environments.md" >}}) for edition-specific support.
For MCP, follow the [Enterprise instructions](#optional-mcp-server-in-enterprise) before starting Run.

You can verify this by using your terminal, shell, or command line:

```sh
java -version
```
If you need to install Java Runtime Environment, you can [find the download from Oracle here](https://www.oracle.com/java/technologies/javase-downloads.html).

# Installation Procedure
1. Download the pre-packed distribution of the [community edition here](https://eximeebpms.org/download/).
1. Unpack the distro to a directory.
1. Configure the distro as described in the [User Guide]({{< ref "/user-guide/eximeebpms-bpm-run.md" >}}).
1. Start EximeeBPMS Run by executing the start script (start.bat for Windows, start.sh for Linux/Mac).
1. Access the EximeeBPMS webapps (Cockpit, Tasklist, Admin) via http://localhost:8080/eximeebpms/app/.
1. Access the [REST API]({{< ref "/reference/rest/overview/_index.md" >}}) via http://localhost:8080/engine-rest (e.g. http://localhost:8080/engine-rest/engine).

## Optional MCP server in Enterprise

Use Java 21 or 25 and unpack an Enterprise Run distribution that includes `--mcp`.
In the shell that starts Run, check the Java executable selected by the launcher.

- On Linux and macOS, if `JAVA` is set, run `"$JAVA" -version`. Otherwise, if `JAVA_HOME` is set, run `"$JAVA_HOME/bin/java" -version`.
- On Windows, if `JAVA_HOME` is set, run `"%JAVA_HOME%\bin\java.exe" -version` in Command Prompt.
- If no applicable variable is set, run `java -version` to check the Java on `PATH`.

Before starting with `./start.sh --mcp` or `start.bat --mcp`, replace the demo password and set
`eximeebpms.bpm.run.auth.enabled=true` and `eximeebpms.bpm.authorization.enabled=true`.
Follow the [MCP server setup]({{< ref "/user-guide/mcp-server.md#start-in-run" >}}) to check protection
and connect a client. This launch includes REST. Add `--webapps` to access the web applications in step 5.
