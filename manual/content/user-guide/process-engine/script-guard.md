---

title: 'Script Guard'
description: "Script Guard checks the text of scripts and expressions and the Java classes they use while they run, and blocks or audits what could lead to remote code execution or data exfiltration."
weight: 82

menu:
  main:
    identifier: "user-guide-process-engine-script-guard"
    parent: "user-guide-process-engine"

---

Script Guard is an EximeeBPMS feature that blocks — or audits — scripts and expressions that could lead to remote code execution, data exfiltration, or other security incidents. It checks them twice:

1. **The text**, before a script or expression runs, against a list of [blocked patterns](#blocked-patterns).
2. **The classes and members that it uses**, at the moment it uses them. See [What Is Checked While a Script Runs](#runtime-check).

{{< note title="Enterprise Edition after 1.4.5-ee" class="warning" >}}
The check while a script runs is available in Enterprise Edition after 1.4.5-ee. Up to 1.4.5-ee, and in the Community Edition 1.4, Script Guard checks only the text. Before you upgrade, read [Check Your Processes Before the Upgrade](#before-upgrade): in `ENFORCE` mode, a script that passed until now can be blocked.
{{< /note >}}

Script Guard applies to all scripts executed by the process engine: Script Tasks, Execution Listeners, Task Listeners, Condition Expressions, and Input/Output Mappings, as well as scripts submitted dynamically via the REST API or Java API.

Script Guard also checks JUEL expressions (`${...}`, `#{...}`) when the engine evaluates them: expressions in a process model — for example an assignee, a delegate expression, a sequence-flow condition without a `language`, or a listener `expression` — and expressions in stored filters and queries sent through the REST API or Java API. A sequence-flow condition with a `language` attribute is a script, and its inline text is also checked at deployment; an expression is checked each time it is evaluated, not when the process is deployed: a forbidden expression in an assignee, for example, deploys without error and is blocked in `ENFORCE` mode when the task is created. This applies to the built-in expression managers of the Tomcat and WildFly distributions, EximeeBPMS Run, Spring Boot, and the CDI and Quarkus integrations; an expression manager of your own is checked only if it receives the policy through `ScriptSecurityAware` and applies it when an expression is evaluated, as the built-in ones do. A violation in an expression is recorded with source type `EXPRESSION`.

The rules match the text of an expression, bean and method names included. For JUEL — expressions, and scripts and conditions in language `juel` — the rules for constructs that JUEL cannot name, marked *JUEL: string literals only* under [Blocked Patterns](#blocked-patterns), such as `load(` or `HttpClient`, are matched only in string literals: `${orderService.load(execution)}` and `${httpClient.post(request)}` pass, while `${''.getClass().forName('groovy.lang.GroovyShell')}` is blocked. These rules look only at the text; what an expression really uses is checked [while it runs](#runtime-check). Every other rule matches the whole text: `${order.getClass().getClassLoader()}` is blocked, and so is a bean called `system` used as `${system.exit(0)}`.

{{< note title="Enterprise Edition 1.4.4-ee and later" class="warning" >}}
Checking JUEL expressions on Run, Spring Boot, Spring XML, CDI and Quarkus (Tomcat already checked them) and matching the rules marked *JUEL: string literals only* only in string literals are available in Enterprise Edition 1.4.4-ee and later.
{{< /note >}}

# What Is Checked at Deployment

At deployment, Script Guard checks every script that the engine reads from the BPMN file: Script Tasks, Execution Listeners on any element, Task Listeners of User Tasks, conditions of sequence flows and conditional events with a `language`, input and output parameters (also nested in a `map` or `list`), and the parameters of a connector. A forbidden script blocks the deployment in `ENFORCE` mode. The same check runs when the engine loads a definition that is already deployed.

A script file referenced with `camunda:resource`, and a script whose source or resource is an expression, are checked only when they run.

# What Is Checked While a Script Runs {#runtime-check}

While a script or expression runs, the engine asks Script Guard about each Java class, method, constructor, field and property that it uses, before it is used. The spelling in the script does not matter, only what the script really reaches. This applies wherever the engine evaluates a script or expression: in processes, decisions, filters and queries.

{{< note title="Enterprise Edition after 1.4.5-ee" class="warning" >}}
Everything in this section is available in Enterprise Edition after 1.4.5-ee.
{{< /note >}}

## What a Script May Use

| A script may use | Examples |
| --- | --- |
| variables and ordinary data | texts, numbers, dates, lists, maps, JSON and XML with Spin |
| classes and beans of your application | `${orderService.approve(order)}`, a class in your process application |
| ordinary classes of the JDK | `java.lang.*`, `java.util.*`, `java.math.*`, `java.text.*`, `java.time.*`, `java.util.regex.*` |
| the public API of the engine | `execution`, `task`, `execution.processEngineServices.runtimeService` |
| Connect | `Connectors.http()` with its request and response |

Everything else in the JDK, the engine and the libraries that are shipped with it is refused unless it is on the list of allowed classes. A few members of allowed classes are refused as well, for example `System.getenv()` or `Class.forName()`.

The [blocked patterns](#blocked-patterns) apply as well: in Groovy, import a class and write `new ArrayList()`, not `new java.util.ArrayList()`. In JavaScript, `Java.type('java.util.ArrayList')` is blocked unless [`allowed-classes`](#runtime-settings) names this class.

Some well-known libraries belong to a blocked group even if your application brings them, such as JDBC drivers, jOOQ, OkHttp and other script languages.

The code of your application is not checked. If a script calls `orderService.approve(order)`, the method can use whatever it needs, such as a database or a file. This is the recommended way to give a script something that it may not use itself: put it in a bean or a delegate, and call that.

## Groups {#groups}

Everything that is refused belongs to a group. You can change what happens for most groups with [`rule-actions`](#runtime-settings).

<table class="table desc-table">
  <tr>
    <th>Group</th>
    <th>Rule code</th>
    <th>What belongs to it</th>
    <th>Default</th>
    <th>Can be changed</th>
  </tr>
  <tr><td><code>code-execution</code></td><td><code>SCRIPT_ACCESS_CODE_EXECUTION</code></td><td>Operating system processes, reflection, class loaders, script engines, Spring's application context, JNDI, JMX and other ways to run code outside the check</td><td>blocked</td><td>no</td></tr>
  <tr><td><code>engine-internals</code></td><td><code>SCRIPT_ACCESS_ENGINE_INTERNALS</code></td><td>Internal classes of the engine and the controls of Script Guard itself</td><td>blocked</td><td>no</td></tr>
  <tr><td><code>database</code></td><td><code>SCRIPT_ACCESS_DATABASE</code></td><td>Data sources, JDBC, Hibernate and other direct access to a database, native queries of the engine, deployments made by a script</td><td>blocked</td><td>yes</td></tr>
  <tr><td><code>shell-task</code></td><td><code>SCRIPT_ACCESS_SHELL_TASK</code></td><td>The <a href="#shell-task">shell task</a></td><td>blocked</td><td>yes</td></tr>
  <tr><td><code>files</code></td><td><code>SCRIPT_ACCESS_FILES</code></td><td>Files, environment variables, system properties and other state of the JVM, also Spring's <code>Environment</code></td><td>blocked</td><td>yes</td></tr>
  <tr><td><code>other-classes</code></td><td><code>SCRIPT_ACCESS_OTHER_CLASSES</code></td><td>Every other class of the JDK, the engine and the shipped libraries that is not on the list of allowed classes</td><td>blocked</td><td>yes</td></tr>
  <tr><td><code>network-and-threads</code></td><td><code>SCRIPT_ACCESS_NETWORK_AND_THREADS</code></td><td>Network connections and threads</td><td>blocked</td><td>yes</td></tr>
  <tr><td><code>unchecked-languages</code></td><td><code>SCRIPT_ACCESS_UNCHECKED_LANGUAGES</code></td><td>Scripts in a <a href="#languages">language that Script Guard cannot check</a></td><td>blocked</td><td>yes</td></tr>
  <tr><td><code>application-classes</code></td><td><code>SCRIPT_ACCESS_APPLICATION_CLASSES</code></td><td>Classes of your application</td><td>allowed</td><td>yes</td></tr>
</table>

In `ENFORCE` mode, using something of a blocked group ends the script with a `ScriptSecurityException`, even if the script catches the exception. The violation names the class and member, for example `Direct access to the database or a deployment is forbidden: org.h2.jdbcx.JdbcDataSource.getPassword`.

## Languages {#languages}

<table class="table desc-table">
  <tr>
    <th>Language</th>
    <th>Checked while it runs</th>
    <th>What to know</th>
  </tr>
  <tr>
    <td>JUEL</td>
    <td>yes</td>
    <td>Expressions, and scripts and conditions in the language <code>juel</code>.</td>
  </tr>
  <tr>
    <td>FEEL</td>
    <td>yes</td>
    <td>Decisions, and scripts and conditions in FEEL. If an expression returns, compares or prints a whole object of the platform, FEEL reads all its properties. If one of them is refused, the expression fails. Read only the property you need. The text of a FEEL expression in a decision is not matched against the blocked patterns.</td>
  </tr>
  <tr>
    <td>Groovy</td>
    <td>yes</td>
    <td>See <a href="#groovy">Groovy</a>.</td>
  </tr>
  <tr>
    <td>JavaScript (GraalJS)</td>
    <td>yes</td>
    <td>See <a href="#javascript">JavaScript</a>.</td>
  </tr>
  <tr>
    <td>FreeMarker</td>
    <td>yes</td>
    <td>A template can create objects of your application with <code>?new</code>, but only a few classes of FreeMarker itself. Models that open any class, such as <code>getStaticModels()</code>, are refused.</td>
  </tr>
  <tr>
    <td>Every other language, for example Python (Jython), Ruby (JRuby), Velocity, XSLT or a JavaScript engine other than GraalJS</td>
    <td>no</td>
    <td>Blocked by default, because the engine cannot see what such a script uses. See <a href="#unchecked-languages">Languages That Cannot Be Checked</a>.</td>
  </tr>
</table>

### Groovy {#groovy}

A script gives the same result as before, unless it uses something that is refused. These points can need a change in a script:

- **Running a text as code:** `evaluate(text)` works, and the text is checked as a part of the script. `Eval`, `GroovyShell`, `ConfigSlurper` and Groovy's template engines are refused.
- **Annotations:** those of Groovy that only add ordinary code work, such as `@Canonical`, `@ToString`, `@Immutable` or `@Field`. `@Bindable`, `@Vetoable`, `@WithReadLock`, `@WithWriteLock`, `@Lazy(soft = true)` and `@AutoClone` with serialization are refused.
- **`@CompileStatic` has no effect.** Type errors appear when the script runs, and between overloaded methods the type of the value decides, not the declared type.
- **`@Grab` loads nothing.** Put the library on the classpath.
- **A `package` line** in a script is refused. Remove it; the script does not need it.
- **An object as an interface or trait** (`x as MyInterface`, `x.withTraits(MyTrait)`) works for objects of the script and of your application, dates, lists and maps. For a text, most numbers and objects of the engine such as `execution`, the conversion itself is refused, and the violation can name a method that your script does not mention. A closure or a map as an interface works as before.
- **Files:** a script that gets a `File` from your application can pass it on, but not read it. A loop over a `File` counts as reading it, because Groovy then goes through its lines. In a text such as `"${file}"` it is its path, in `ENFORCE` mode also in the XML that a script writes.
- **JSON:** `JsonSlurper`, `JsonOutput` and `JsonBuilder` work. Write `list.collect { JsonOutput.toJson(it) }` instead of `list.collect(JsonOutput.&toJson)`.

### JavaScript {#javascript}

- In `ENFORCE` mode, a refused class or member does not exist for the script. The violation names it when the script uses it in one of the usual ways, such as `a.b`, `a.b()`, `new A()` or `const {b} = a`. If it is reached in a less usual way, the script can end with an ordinary JavaScript error, or go on with the value `undefined`.
- For the same reason, neither `AUDIT` nor a group set to `report` records every such use. Test your JavaScript scripts in `ENFORCE` mode on a test environment as well.
- Even a test such as `if (user.password)` counts as a use.
- A Jackson `ObjectMapper` cannot write objects in JavaScript. Use Spin, for example `JSON(value)`.
- A process application that brings its own GraalJS: its checked scripts run in the GraalJS of the engine.
- Code that uses the engine's script engine for JavaScript directly can no longer cast it to `Invocable`.

### Languages That Cannot Be Checked {#unchecked-languages}

A script in such a language does not run in `ENFORCE` mode. The engine logs a warning (`ENGINE-21010`) once for each language. If you need one, choose the narrowest option:

1. Put the process on the [allowlist](#allowlisting-process-definitions). Script Guard then checks nothing in this process.
2. Set the group `unchecked-languages` to `report` or `allow`. Only the text of these scripts is then checked, in every process.

The same applies to a script engine that a process application brings itself, also for FEEL or FreeMarker, but not to its GraalJS.

It also applies to every script engine of your own `ScriptEngineResolver`, even GraalJS and Groovy, if the resolver implements the interface itself or overrides the public method `getScriptEngine`. If it extends `DefaultScriptEngineResolver` and overrides only protected methods, GraalJS and the engines that this class creates are checked.

## Objects Written as JSON or XML

To write an object as JSON or XML, a library reads all its properties. While a script runs, Script Guard therefore checks each object that Spin (`S(…)`, `JSON(…)`, `XML(…)`), Groovy's JSON classes or a Jackson mapper write for it. Variables, collections and objects of your application are written as before. An object of the platform (the JDK, the engine or a shipped library) that is not plain data, such as a data source, is refused, even inside a list or a map.

The class named in Spin's `mapTo(…)`, and the class of an object value that a script reads, are checked in the same way. They can be any class of your application. The [type validation for Spin]({{< ref "/user-guide/security.md#jsonxml-serialized-objects-using-spin" >}}) is an additional check that also covers Java code.

## Shell Task {#shell-task}

The shell task (`camunda:type="shell"`) runs a command of the operating system. In `ENFORCE` mode it is blocked by default:

- A process definition with a shell task cannot be deployed.
- A definition that is **already deployed** no longer loads, nor do the other processes in the same BPMN file. Their running instances cannot continue until you allow the shell task.

If you use shell tasks, prepare one of these:

- Put the processes on the [allowlist](#allowlisting-process-definitions) **before** the upgrade.
- Set the group `shell-task` to `allow` in the configuration that you deploy **together with** the new version. Do not add the new settings to an older engine: on Tomcat and WildFly it does not start with them.

## Performance

For most scripts and expressions the difference cannot be noticed: an operation takes a fraction of a microsecond more. It can matter in a script that runs a loop over tens of thousands of elements. In our measurements, a loop with 20,000 rounds took 10 to 30 ms instead of 1 to 10 ms. Move such a calculation to a Java delegate if its time matters.

# DMN Decisions

Script Guard checks the scripts and expressions of a decision — input expressions, input entries, output entries and literal expressions — each time they are evaluated, not when the decision is deployed. For FEEL it checks what an expression [uses while it runs](#runtime-check), but not its text. In `ENFORCE` mode, a forbidden one fails the evaluation of the decision. The [allowlist](#allowlisting-process-definitions) applies to a decision evaluated by an allowlisted process, also when its delegate calls the Decision Service. It cannot exempt a decision evaluated outside a process, for example through the REST API.

Each check takes a few microseconds, and each forbidden expression is a separate violation. Both add up in a decision table with thousands of JUEL or script cells.

{{< note title="Enterprise Edition after 1.4.5-ee" class="warning" >}}
Up to 1.4.5-ee, Script Guard does not check decisions, and the check at deployment is less complete; the text of a script in a process is still checked each time it runs.
{{< /note >}}

# Enforcement Modes

Script Guard operates in three modes:

<table class="table desc-table">
  <tr>
    <th>Mode</th>
    <th>Behavior</th>
  </tr>
  <tr>
    <td><code>ENFORCE</code></td>
    <td>Scripts containing forbidden patterns are <strong>rejected</strong> before they execute. A script that uses a forbidden class or member is <strong>stopped</strong> at that point. Both throw a <code>ScriptSecurityException</code>, and the transaction is rolled back.</td>
  </tr>
  <tr>
    <td><code>AUDIT</code></td>
    <td>Violations are <strong>recorded</strong> but execution continues. Use this mode to inspect existing processes before enabling enforcement.</td>
  </tr>
  <tr>
    <td><code>DISABLED</code></td>
    <td>No checks are performed. Script Guard is inactive.</td>
  </tr>
</table>

On Tomcat, Run and Spring Boot, and on WildFly in Enterprise Edition after 1.4.5-ee, the mode is by default only *read* from static configuration once — the first time the engine starts against a database with no Script Guard configuration stored yet. From then on the database is authoritative, and the mode can only be changed at runtime via the [REST API](#rest-api), without restarting the engine — see [Configuration](#configuration) for exactly how that works, and for how to let the static configuration decide instead. All engine nodes pick up a REST-driven change within 30 seconds.

# Blocked Patterns

The built-in policy checks the script source (case-insensitively) against the following patterns. Rules marked *JUEL: string literals only* match a JUEL script or expression only in its string literals:

<table class="table desc-table">
  <tr>
    <th>Rule code</th>
    <th>Blocked construct</th>
    <th>Risk</th>
  </tr>
  <tr><td><code>SCRIPT_SECURITY_LOAD</code></td><td><code>load(</code></td><td>External script loading (JUEL: string literals only)</td></tr>
  <tr><td><code>SCRIPT_SECURITY_CLASS_FOR_NAME</code></td><td><code>Class.forName(</code>, <code>getClass().forName(</code></td><td>Dynamic class loading</td></tr>
  <tr><td><code>SCRIPT_SECURITY_CLASS_LOADER</code></td><td><code>getClassLoader(</code></td><td>Class loader access</td></tr>
  <tr><td><code>SCRIPT_SECURITY_REFLECTION</code></td><td><code>java.lang.reflect.</code></td><td>Reflection API</td></tr>
  <tr><td><code>SCRIPT_SECURITY_REFLECTION_METHOD</code></td><td><code>getDeclaredMethod(</code></td><td>Method reflection</td></tr>
  <tr><td><code>SCRIPT_SECURITY_REFLECTION_FIELD</code></td><td><code>getDeclaredField(</code></td><td>Field reflection</td></tr>
  <tr><td><code>SCRIPT_SECURITY_PROCESS_BUILDER</code></td><td><code>ProcessBuilder</code></td><td>OS process execution (JUEL: string literals only)</td></tr>
  <tr><td><code>SCRIPT_SECURITY_RUNTIME</code></td><td><code>java.lang.Runtime</code></td><td>JVM runtime access</td></tr>
  <tr><td><code>SCRIPT_SECURITY_RUNTIME_EXEC</code></td><td><code>Runtime.getRuntime(</code></td><td>OS command execution</td></tr>
  <tr><td><code>SCRIPT_SECURITY_JAVA_LANG_SYSTEM</code></td><td><code>java.lang.System</code></td><td>System class access</td></tr>
  <tr><td><code>SCRIPT_SECURITY_SYSTEM_EXIT</code></td><td><code>System.exit(</code></td><td>JVM shutdown</td></tr>
  <tr><td><code>SCRIPT_SECURITY_SYSTEM_GETENV</code></td><td><code>System.getenv(</code></td><td>Environment variable access</td></tr>
  <tr><td><code>SCRIPT_SECURITY_SYSTEM_GET_PROPERTY</code></td><td><code>System.getProperty(</code></td><td>System property access</td></tr>
  <tr><td><code>SCRIPT_SECURITY_JAVA_IO</code></td><td><code>java.io.*</code></td><td>File system access</td></tr>
  <tr><td><code>SCRIPT_SECURITY_JAVA_NIO_FILE</code></td><td><code>java.nio.file.*</code></td><td>NIO file system access</td></tr>
  <tr><td><code>SCRIPT_SECURITY_JAVA_NIO_FILE_CHANNEL</code></td><td>NIO file channels</td><td>Low-level file I/O</td></tr>
  <tr><td><code>SCRIPT_SECURITY_JAVA_NIO_NETWORK_CHANNEL</code></td><td>NIO network channels</td><td>Network socket access</td></tr>
  <tr><td><code>SCRIPT_SECURITY_JAVA_NET</code></td><td><code>java.net.*</code></td><td>Network access</td></tr>
  <tr><td><code>SCRIPT_SECURITY_URL_CONNECTION</code></td><td><code>URLConnection</code></td><td>HTTP/URL connections (JUEL: string literals only)</td></tr>
  <tr><td><code>SCRIPT_SECURITY_HTTP_CLIENT</code></td><td><code>HttpClient</code></td><td>HTTP client (JUEL: string literals only)</td></tr>
  <tr><td><code>SCRIPT_SECURITY_SOCKET</code></td><td><code>new Socket(</code></td><td>Raw socket creation</td></tr>
  <tr><td><code>SCRIPT_SECURITY_SERVER_SOCKET</code></td><td><code>ServerSocket</code></td><td>Server socket binding (JUEL: string literals only)</td></tr>
  <tr><td><code>SCRIPT_SECURITY_NEW_JAVA</code></td><td><code>new java.*</code></td><td>Generic Java object instantiation</td></tr>
  <tr><td><code>SCRIPT_SECURITY_GROOVY_SHELL</code></td><td><code>GroovyShell</code></td><td>Dynamic Groovy execution (JUEL: string literals only)</td></tr>
  <tr><td><code>SCRIPT_SECURITY_GROOVY_METACLASS</code></td><td><code>metaClass</code></td><td>Groovy metaclass manipulation (JUEL: string literals only)</td></tr>
  <tr><td><code>SCRIPT_SECURITY_JAVA_TYPE</code></td><td><code>java.type(</code>, <code>Packages.</code></td><td>Host class lookup (GraalVM JS) (JUEL: string literals only)</td></tr>
</table>

{{< note title="Scope of these checks" class="info" >}}
  These patterns are matched against the **script source text**. In Enterprise Edition after 1.4.5-ee, Script Guard also checks [what a script uses while it runs](#runtime-check), including a class that Spin's `mapTo(String)` finds by name. Up to 1.4.5-ee, only the text is checked, so constrain `mapTo` separately: see [type validation for Spin's `mapTo`]({{< ref "/user-guide/security.md#jsonxml-serialized-objects-using-spin" >}}).
{{< /note >}}

# Configuration

Script Guard's enforcement mode and allowlist have two representations — keeping them straight matters:

- **Static configuration** — a Spring Boot property, or a `bpm-platform.xml` property on a plain-XML deployment — supplies only the ***initial*** value. It is read exactly once: the first time the engine starts against a database that has no Script Guard configuration stored yet (a fresh install, or an upgrade from a version that predates Script Guard).
- **The database** (`ACT_GE_PROPERTY`) holds the ***current, authoritative*** value from that point on, on the engines where the [stored configuration](#stored-configuration) counts. Every later engine start reads whatever is already stored there and ignores static configuration entirely. The only way to change the mode or allowlist afterward is the [REST API](#rest-api) — `PUT /script-security/config` — or a direct write to `ACT_GE_PROPERTY`.

This is deliberate: a production deployment is usually a fleet of engine nodes (multiple Tomcat/Spring Boot instances) sharing one database, and each node's own `application.yml`/`bpm-platform.xml` is local to that node — nothing keeps those files identical or in sync across the fleet. Making the database authoritative after the first boot gives the whole fleet a single, consistent source of truth: a [`PUT`](#update-configuration) updates one shared row, and every node picks it up on its own cache refresh within 30 seconds — no per-node file edits, no rolling restart, no risk of nodes disagreeing on the mode.

{{< note title="" class="warning" >}}
Editing `mode`/`allowlisted-process-definition-keys` in `application.yml`, or `scriptSecurityMode`/`scriptSecurityAllowlistedProcessDefinitionKeys` in `bpm-platform.xml`, and restarting the engine has **no effect** once a Script Guard configuration row already exists in the database — which, in practice, means every start after the very first one, on a single-node setup too. Use [`PUT /script-security/config`](#update-configuration) to change the mode or allowlist on a running system.

There is one exception: `DISABLED` in the configuration always switches Script Guard off, whatever the database holds.
{{< /note >}}

An unrecognized `mode`/`scriptSecurityMode` value (a typo, e.g. `ENFORCEE`) is **not** silently treated as `ENFORCE` — the engine fails to start, on either deployment model, with an error naming the invalid value and the three valid ones (`ENFORCE`, `AUDIT`, `DISABLED`; matching is case-insensitive). Fix the value and restart.

## Stored or Configured Mode {#stored-configuration}

{{< note title="Enterprise Edition after 1.4.5-ee" class="warning" >}}
This setting is available in Enterprise Edition after 1.4.5-ee.
{{< /note >}}

The setting `stored-configuration` (`scriptSecurityStoredConfiguration`) decides whether the mode and allowlist in the database count, or those of the engine's own configuration:

| Engine | Default |
| --- | --- |
| Tomcat, WildFly, Run, Spring Boot | `true`: the database counts, as described above |
| Quarkus, plain Spring, CDI, embedded engine | `false`: the configuration counts |

Set it to `false` if the mode and allowlist should depend on nothing but the deployed configuration. Then nobody can change them through the REST API or the database, and `PUT /script-security/config` answers with `400`. You also need `false` for an allowlist of more than 300 characters, which does not fit in the database.

**On WildFly**, the mode and allowlist stored in the database start to count with this version, and then replace the configured ones. If they were stored earlier, when they had no effect, they take effect with the upgrade. Look them up before you upgrade: `SELECT NAME_, VALUE_ FROM ACT_GE_PROPERTY WHERE NAME_ IN ('script.security.mode', 'script.security.allowlist')`.

## Spring Boot

Configured via Spring Boot application properties under the `eximeebpms.bpm.script-security` prefix:

```yaml
eximeebpms:
  bpm:
    script-security:
      mode: ENFORCE
      allowlisted-process-definition-keys:
        - my-trusted-process
        - legacy-migration-process
      retention-days: 30
      # Enterprise Edition after 1.4.5-ee
      allowed-classes:
        - com.google.common.collect.ImmutableList
        - com.google.common.base.*
      rule-actions:
        shell-task: allow
        network-and-threads: report
```

<table class="table desc-table">
  <tr>
    <th>Property</th>
    <th>Type</th>
    <th>Default</th>
    <th>Description</th>
  </tr>
  <tr>
    <td><code>mode</code></td>
    <td><code>ENFORCE</code> | <code>AUDIT</code> | <code>DISABLED</code></td>
    <td><code>ENFORCE</code></td>
    <td>Initial enforcement mode — read once on first start, as described above. Change it afterward via the REST API.</td>
  </tr>
  <tr>
    <td><code>allowlisted-process-definition-keys</code></td>
    <td><code>list</code></td>
    <td>empty</td>
    <td>Initial allowlist — process definition keys whose scripts skip all security checks, read once on first start. Extend it afterward via the REST API.</td>
  </tr>
  <tr>
    <td><code>violation-store-size</code></td>
    <td><code>integer</code></td>
    <td><code>1000</code></td>
    <td>Has no effect at present.</td>
  </tr>
  <tr>
    <td><code>retention-days</code></td>
    <td><code>integer</code></td>
    <td><code>0</code></td>
    <td>Number of days to retain violation records in the database. <code>0</code> disables automatic cleanup.</td>
  </tr>
  <tr>
    <td><code>stored-configuration</code></td>
    <td><code>boolean</code></td>
    <td><code>true</code></td>
    <td>Whether the mode and allowlist in the database count. See <a href="#stored-configuration">Stored or Configured Mode</a>. <em>Enterprise Edition after 1.4.5-ee.</em></td>
  </tr>
  <tr>
    <td><code>allowed-classes</code></td>
    <td><code>list</code></td>
    <td>empty</td>
    <td>Classes and packages that scripts may use in addition. See <a href="#runtime-settings">Settings of the Check While a Script Runs</a>. <em>Enterprise Edition after 1.4.5-ee.</em></td>
  </tr>
  <tr>
    <td><code>rule-actions</code></td>
    <td><code>map</code></td>
    <td>empty</td>
    <td>What happens for a group: <code>block</code>, <code>report</code> or <code>allow</code>. See <a href="#runtime-settings">Settings of the Check While a Script Runs</a>. <em>Enterprise Edition after 1.4.5-ee.</em></td>
  </tr>
</table>

## Tomcat / plain XML (`bpm-platform.xml`)

A deployment that doesn't use the Spring Boot starter — the Tomcat distribution, or any other container driven by `bpm-platform.xml` — configures the same initial mode and allowlist as plain process-engine properties, no custom `ProcessEnginePlugin` required:

```xml
<property name="scriptSecurityMode">AUDIT</property>
<property name="scriptSecurityAllowlistedProcessDefinitionKeys">my-trusted-process,legacy-migration-process</property>
<property name="scriptViolationRetentionDays">30</property>
<!-- Enterprise Edition after 1.4.5-ee -->
<property name="scriptSecurityAllowedClasses">com.google.common.collect.ImmutableList, com.google.common.base.*</property>
<property name="scriptSecurityRuleActions">shell-task=allow, network-and-threads=report</property>
```

<table class="table desc-table">
  <tr>
    <th>Property</th>
    <th>Type</th>
    <th>Default</th>
    <th>Description</th>
  </tr>
  <tr>
    <td><code>scriptSecurityMode</code></td>
    <td><code>ENFORCE</code> | <code>AUDIT</code> | <code>DISABLED</code></td>
    <td><code>ENFORCE</code></td>
    <td>Initial enforcement mode — same one-time-read, database-authoritative-afterward behavior as the Spring Boot <code>mode</code> property above.</td>
  </tr>
  <tr>
    <td><code>scriptSecurityAllowlistedProcessDefinitionKeys</code></td>
    <td>comma-separated list</td>
    <td>empty</td>
    <td>Initial allowlist, read once on first start. Extend it afterward via the REST API.</td>
  </tr>
  <tr>
    <td><code>scriptViolationRetentionDays</code></td>
    <td><code>integer</code></td>
    <td><code>0</code></td>
    <td>Same as Spring Boot's <code>retention-days</code> — number of days to retain violation records. <code>0</code> disables automatic cleanup. Unlike <code>scriptSecurityMode</code>, this is read fresh from the engine configuration at every cleanup run (see below), not database-authoritative — there's no REST endpoint to change it at runtime on either deployment model.</td>
  </tr>
  <tr>
    <td><code>scriptSecurityStoredConfiguration</code></td>
    <td><code>boolean</code></td>
    <td><code>true</code> on Tomcat and WildFly</td>
    <td>Same as Spring Boot's <code>stored-configuration</code>. <em>Enterprise Edition after 1.4.5-ee.</em></td>
  </tr>
  <tr>
    <td><code>scriptSecurityAllowedClasses</code></td>
    <td>comma-separated list</td>
    <td>empty</td>
    <td>Same as Spring Boot's <code>allowed-classes</code>. <em>Enterprise Edition after 1.4.5-ee.</em></td>
  </tr>
  <tr>
    <td><code>scriptSecurityRuleActions</code></td>
    <td>comma-separated list of <code>group=action</code></td>
    <td>empty</td>
    <td>Same as Spring Boot's <code>rule-actions</code>. <em>Enterprise Edition after 1.4.5-ee.</em></td>
  </tr>
</table>

On WildFly, set the same properties among the `<properties>` of the engine in `standalone.xml`.

A Tomcat/plain-XML deployment persists violations to `ACT_RU_SCRIPT_VIOLATION`, forwards them to the business-event/SIEM outbox, and answers `PUT /script-security/config` exactly like a Spring Boot deployment — no custom `ProcessEnginePlugin` needed for any of it. `violation-store-size` remains a Spring Boot–only YAML property with no equivalent here.

{{< note title="" class="info" >}}
Violation retention/cleanup runs as a single engine-native background job (not a Spring `@Scheduled` task), so it behaves identically regardless of deployment model: it's created automatically on first engine start whenever `scriptViolationRetentionDays`/`retention-days` is greater than zero, deletes expired rows roughly once a day — at most 1,000 per run, running again at once after a full batch (since 1.4.2-ee, Enterprise Edition only) — and keeps rescheduling itself even while the value is `0` — so raising it later takes effect on the next run, without a restart.
{{< /note >}}

{{< note title="" class="info" >}}
Script Guard stores its runtime configuration and violation records in the database. The `ACT_RU_SCRIPT_VIOLATION` table is created automatically during the schema migration (Community Edition: shipped in [1.3.0]({{< ref "/release-notes/release-notes-1.3.0.md" >}}#script-guard); Enterprise Edition: shipped in [1.2.13-ee]({{< ref "/release-notes/release-notes-1.2-ee.md" >}}#12-13-ee)).
{{< /note >}}

## Settings of the Check While a Script Runs {#runtime-settings}

{{< note title="Enterprise Edition after 1.4.5-ee" class="warning" >}}
These settings are available in Enterprise Edition after 1.4.5-ee.
{{< /note >}}

Both settings are read when the engine starts, on every node, and are never stored in the database. An entry that is not valid stops the start.

**`allowed-classes`** (`scriptSecurityAllowedClasses`) names classes and packages that scripts may use in addition:

| Entry | Allows |
| --- | --- |
| `a.b.C` | the class `C` and its nested classes |
| `a.b.*` | the classes of the package `a.b` |
| `a.b.**` | everything in the package `a.b` and in the packages below it |

- The blocked patterns skip these names, too, if the class belongs to the JDK, the engine or a shipped library. They still match the name of a class of your application, such as `com.example.HttpClient`.
- Classes of the groups `code-execution` and `engine-internals` stay blocked.
- You do not need an entry for classes of your application, unless you block `application-classes`.
- Allow single classes rather than whole packages. Before you allow one, look at what its methods can do: with a class that reads files or runs a query, every script can do the same.

**`rule-actions`** (`scriptSecurityRuleActions`) sets what happens in `ENFORCE` mode when a script uses something of a [group](#groups):

| Action | Effect |
| --- | --- |
| `block` | stops the script and records a violation |
| `report` | lets the script go on and records a violation, once per process definition, activity and class on each node |
| `allow` | lets the script go on and records nothing |

In `AUDIT` mode, `allow` also records nothing; `block` and `report` both record a violation in every run.

`report` suits a transition: keep `ENFORCE` for everything else while you change the scripts that need one group.

**Choose the narrowest setting that is enough:**

| You need | Use |
| --- | --- |
| one more class for scripts | `allowed-classes` |
| a file, a database or a service in one place | a bean or delegate of your application, which needs no setting |
| a whole kind of access in all processes, such as shell tasks | `rule-actions` |
| one trusted process that needs many forbidden things | the [allowlist](#allowlisting-process-definitions) |

# Allowlisting Process Definitions

Processes that intentionally use constructs blocked by the policy can be placed on an allowlist. Scripts belonging to allowlisted processes skip all security checks. Expressions in stored filters and queries have no process definition key, so the allowlist cannot exempt them.

The key that counts is that of the process definition in which the script or expression stands.

The allowlist's *initial* value can be set statically — in `application.yml` (Spring Boot) or `bpm-platform.xml` (Tomcat/plain XML) — see [Configuration](#configuration). Where the [stored configuration](#stored-configuration) counts, it lives from the first engine start onward in the `ACT_GE_PROPERTY` table and can only be changed via the [REST API](#rest-api); static configuration is not consulted again. Updates propagate to all engine nodes within 30 seconds.

{{< note title="" class="warning" >}}
Allowlisting disables all Script Guard checks for the listed processes. Prefer enabling `AUDIT` mode first to identify which patterns are actually used before committing to an allowlist.
{{< /note >}}

# Violation Monitoring

Whenever a script triggers a rule — in either `ENFORCE` or `AUDIT` mode — Script Guard records a **violation event** containing:

- Timestamp of the violation
- Process definition key and activity ID of the offending script, when available. An expression in a filter or query has neither. Up to 1.4.5-ee, no violation of an expression has an activity ID
- Scripting language (e.g., `groovy`, `javascript`)
- Source type: `INLINE_SOURCE`, `DYNAMIC_SOURCE`, `RESOURCE`, `DYNAMIC_RESOURCE`, `EXPRESSION`, or `UNKNOWN`
- Script origin: `USER`, `PROCESS_APPLICATION`, or `PLATFORM`
- Rule code and a human-readable reason. Codes that start with `SCRIPT_SECURITY_` come from the [blocked patterns](#blocked-patterns), and those that start with `SCRIPT_ACCESS_` from the [check while a script runs](#groups), whose reason names the class and member

Each run of a script or expression records at most one violation for its text and one for each forbidden class, with the first member that was used. A loop does not add more.

Violations are persisted in the `ACT_RU_SCRIPT_VIOLATION` table and can be queried via the [REST API](#rest-api). In Enterprise Edition after 1.4.5-ee, every engine does this, unless its configured mode is `DISABLED`. With `databaseSchemaUpdate=false`, an engine that is not `DISABLED` does not start without this table. Up to 1.4.5-ee it holds for EximeeBPMS Run, Spring Boot and the Tomcat distribution, and any other engine reports violations only in the log and to `ScriptViolationListener`s unless you set a violation store. An `InMemoryScriptViolationStore`, if you configure one, keeps a fixed number of recent entries in memory instead.

{{< note title="Enterprise Edition after 1.4.5-ee" class="info" >}}
A blocked script or expression rolls back its transaction, but its violation is kept: the engine writes the violation, and its business event, again in the background, shortly after the rollback. If that write fails, or too many of them are waiting, the engine logs an error (`ENGINE-21006` or `ENGINE-21007`). A violation is not kept when only a savepoint is rolled back (a Spring transaction with `NESTED` propagation). Up to 1.4.5-ee, a violation blocked inside an engine command, for example during process execution, is neither in `ACT_RU_SCRIPT_VIOLATION` nor sent as a business event; only the log and other `ScriptViolationListener`s report it.
{{< /note >}}

{{< note title="" class="info" >}}
If application monitoring is enabled, violations are also exposed as Micrometer meters — see [Application Monitoring]({{< ref "/user-guide/process-engine/application-monitoring.md#script-guard" >}}).
{{< /note >}}

# REST API

The Script Guard REST API is available at:

- `/engine-rest/script-security` — for the default engine
- `/engine-rest/engine/{name}/script-security` — for a named engine

All endpoints require the `ALL` permission on the `SYSTEM` resource (i.e., the `eximeebpms-admin` role). Requests without this permission receive an HTTP `403` response.

## Get Configuration

Returns the mode and allowlist that count on this engine: the stored ones, or those of its configuration (see [Stored or Configured Mode](#stored-configuration)). Up to 1.4.5-ee, it returns the stored values even on an engine where they do not count, and an empty allowlist if none is stored.

**`GET /script-security/config`**

**Response** (`200 OK`):

```json
{
  "mode": "ENFORCE",
  "allowlistedKeys": ["my-trusted-process"]
}
```

<table class="table desc-table">
  <tr><th>Field</th><th>Type</th><th>Description</th></tr>
  <tr><td><code>mode</code></td><td><code>string</code></td><td>Current enforcement mode: <code>ENFORCE</code>, <code>AUDIT</code>, or <code>DISABLED</code>.</td></tr>
  <tr><td><code>allowlistedKeys</code></td><td><code>array&lt;string&gt;</code></td><td>Process definition keys that skip all security checks.</td></tr>
</table>

## Update Configuration

Updates the Script Guard configuration at runtime. Changes take effect on all engine nodes within 30 seconds without a restart.

**`PUT /script-security/config`**

**Request body:**

```json
{
  "mode": "AUDIT",
  "allowlistedKeys": ["my-trusted-process", "legacy-migration-process"]
}
```

<table class="table desc-table">
  <tr><th>Field</th><th>Type</th><th>Required</th><th>Description</th></tr>
  <tr><td><code>mode</code></td><td><code>string</code></td><td>yes</td><td>New enforcement mode: <code>ENFORCE</code>, <code>AUDIT</code>, or <code>DISABLED</code>.</td></tr>
  <tr><td><code>allowlistedKeys</code></td><td><code>array&lt;string&gt;</code></td><td>no</td><td>Updated allowlist. It replaces the existing list entirely. <strong>If you leave it out, the allowlist becomes empty.</strong> To change only the mode, read the configuration first and send its <code>allowlistedKeys</code> back.</td></tr>
</table>

**Response** (`200 OK`): the updated configuration (same structure as [Get Configuration](#get-configuration)).

In Enterprise Edition after 1.4.5-ee, the response is `400 Bad Request` if a stored mode has no effect: [`stored-configuration`](#stored-configuration) is `false`, the configured mode is `DISABLED`, or the engine has a `ScriptSecurityPolicy` of its own. It is also `400` if the allowlist, with its commas, is longer than 300 characters. The properties cannot be changed through `ManagementService.setProperty` either.

## List Violations

Returns recent Script Guard violations in descending timestamp order.

**`GET /script-security/violations`**

**Query parameters:**

<table class="table desc-table">
  <tr><th>Parameter</th><th>Type</th><th>Default</th><th>Description</th></tr>
  <tr><td><code>firstResult</code></td><td><code>integer</code></td><td><code>0</code></td><td>Pagination offset.</td></tr>
  <tr><td><code>maxResults</code></td><td><code>integer</code></td><td><code>50</code></td><td>Maximum number of results returned.</td></tr>
</table>

**Response** (`200 OK`):

```json
[
  {
    "timestamp": "2026-01-15T10:30:00.000Z",
    "processDefinitionKey": "payment-process",
    "activityId": "scriptTask_1",
    "language": "groovy",
    "sourceType": "INLINE_SOURCE",
    "origin": "PROCESS_APPLICATION",
    "ruleCode": "SCRIPT_SECURITY_RUNTIME_EXEC",
    "reason": "Access to Runtime.getRuntime() is forbidden"
  }
]
```

<table class="table desc-table">
  <tr><th>Field</th><th>Type</th><th>Description</th></tr>
  <tr><td><code>timestamp</code></td><td><code>string</code></td><td>ISO 8601 timestamp of the violation.</td></tr>
  <tr><td><code>processDefinitionKey</code></td><td><code>string</code></td><td>Key of the process definition containing the offending script.</td></tr>
  <tr><td><code>activityId</code></td><td><code>string</code></td><td>ID of the BPMN element that triggered the violation.</td></tr>
  <tr><td><code>language</code></td><td><code>string</code></td><td>Scripting language (e.g., <code>groovy</code>, <code>javascript</code>).</td></tr>
  <tr><td><code>sourceType</code></td><td><code>string</code></td><td><code>INLINE_SOURCE</code>, <code>DYNAMIC_SOURCE</code>, <code>RESOURCE</code>, <code>DYNAMIC_RESOURCE</code>, <code>EXPRESSION</code>, or <code>UNKNOWN</code>.</td></tr>
  <tr><td><code>origin</code></td><td><code>string</code></td><td><code>USER</code>, <code>PROCESS_APPLICATION</code>, <code>PLATFORM</code>, or <code>UNKNOWN</code>.</td></tr>
  <tr><td><code>ruleCode</code></td><td><code>string</code></td><td>Machine-readable rule code that matched (see <a href="#blocked-patterns">Blocked Patterns</a> and <a href="#groups">Groups</a>).</td></tr>
  <tr><td><code>reason</code></td><td><code>string</code></td><td>Human-readable description of why the script was flagged.</td></tr>
</table>

## Get Violation Count

Returns the number of recorded violations.

**`GET /script-security/violations/count`**

**Response** (`200 OK`):

```json
{
  "count": 42
}
```

# External Validation Module

The same rule set Script Guard enforces inside the engine is also available as a standalone library, with no dependency on the process engine. Add it to a process-design tool, a CI pipeline, or any other pre-deployment tooling to check a script or expression before ever attempting to deploy the process definition that contains it — instead of only finding out from a rejected deployment or, for a JUEL expression, from a failure when the engine evaluates it.

## Adding the Dependency

```xml
<dependency>
  <groupId>org.eximeebpms.commons</groupId>
  <artifactId>eximeebpms-commons-script-guard-rules</artifactId>
</dependency>
```

## Usage

```java
ScriptSecurityRuleSet ruleSet = DefaultScriptSecurityRuleSet.INSTANCE;
ScriptValidationResult result = ruleSet.validate(scriptSource, ScriptOrigin.USER);

if (!result.isClean()) {
  for (ScriptSecurityRuleMatch match : result.getMatches()) {
    System.out.println(match.ruleCode() + ": " + match.reason());
  }
}
```

To check a JUEL expression or script as the engine does, pass its language, so the rules marked *JUEL: string literals only* match only its string literals: `ruleSet.validate(expression, ScriptOrigin.USER, "juel")`.

{{< note title="" class="info" >}}
The module checks only the text. What a script uses while it runs can only be checked by the engine that runs it. `ScriptValidationResult` reports rule matches only — it never returns an `ENFORCE`/`AUDIT`/`DENY` outcome. Whether a match actually blocks deployment — or, for a JUEL expression, its evaluation at runtime — depends on the target engine instance's own configured [mode](#enforcement-modes), which this module has no way to know. Use it to catch a violation before deploying; the engine's own enforcement is still authoritative.
{{< /note >}}

Rule codes and reasons reported here are identical to the ones in [Blocked Patterns](#blocked-patterns) and the ones recorded in [Violation Monitoring](#violation-monitoring) — the engine and this module share one rule set. The engine can still accept a script that this module reports, if [`allowed-classes`](#runtime-settings) names the class.

# Recommended Rollout

{{< img src="../img/script-guard-rollout.svg" title="Script Guard rollout flow" >}}

1. **Audit first** — enable Script Guard with mode `AUDIT`. Existing processes continue to run but violations are recorded.
2. **Review violations** — use the REST API to identify which processes, patterns and classes are flagged.
3. **Change, allow or allowlist** — move forbidden access into a bean or delegate, allow single classes, or add trusted processes to the allowlist. See [which setting to choose](#runtime-settings).
4. **Enforce** — switch mode to `ENFORCE` once all violations are resolved or allowlisted.

## Check Your Processes Before the Upgrade {#before-upgrade}

This applies to an upgrade from 1.4.5-ee or earlier to a later Enterprise Edition. In `ENFORCE` mode, the new version blocks scripts and expressions that passed until now. Find them on a test environment first:

1. **Search your models** for what is blocked by default:
   - shell tasks (`camunda:type="shell"`, or a `camunda:class` with `ShellActivityBehavior`), because already deployed definitions no longer load;
   - scripts in Python, Ruby or another [language that cannot be checked](#unchecked-languages);
   - in Groovy: `Eval`, `GroovyShell`, `ConfigSlurper`, template engines, `package` lines and `@CompileStatic`;
   - scripts and expressions that open files, URLs, database connections or threads, read environment variables, or use Spring's `environment`;
   - scripts that use the XML classes of the JDK (`javax.xml.parsers`, `javax.xml.transform`). Use Spin, or `XmlSlurper.parseText` in Groovy;
   - scripts and expressions that use internal classes of the engine (`org.eximeebpms.bpm.engine.impl`), `getProcessEngineConfiguration()`, Spring's application context, JNDI, JMX or reflection. No setting opens these: change the script or use the allowlist;
   - a `ScriptEngineResolver`, `ScriptSecurityPolicy` or JavaScript engine of your own. A policy that does not implement `isAccessChecked` still checks only the text (`ENGINE-21009` in the log).
2. **Look at the database.** On WildFly, [look up the stored mode and allowlist](#stored-configuration). If there are any, correct them with `PUT /script-security/config` before the upgrade, or set `scriptSecurityStoredConfiguration` to `false` in the configuration of the new version. Otherwise they replace your configured mode and allowlist. With `databaseSchemaUpdate=false`, make sure that the table `ACT_RU_SCRIPT_VIOLATION` exists.
3. **Install the new version on a test environment** with a copy of your models, and set the mode to `AUDIT`. If a mode is already stored in the database, use `PUT /script-security/config`. Always send the allowlist too; without it, the allowlist becomes empty.
4. **Run your processes and decisions**, including rare paths, filters and listeners. A script is only checked when it runs.
5. **Read the violations** with `GET /script-security/violations?maxResults=1000`; without `maxResults` you get the latest 50. For most rule codes that start with `SCRIPT_ACCESS_`, the reason names the class and, if there is one, the member. Only the first member of each class is named, so look at the whole script.
6. **Decide for each one** whether to change the script or to [use a setting](#runtime-settings). Repeat until no violation is left that you do not expect.
7. **Switch the test environment to `ENFORCE`** and run the processes again. This matters most for [JavaScript](#javascript), where `AUDIT` does not record everything.
8. **Upgrade production.** Before the upgrade, set the allowlist and, if you want to be careful, the mode `AUDIT`: with `PUT /script-security/config` on Tomcat, Run and Spring Boot, and in the configuration on all other engines. Deploy `allowed-classes` and `rule-actions` together with the new version. Switch to `ENFORCE` when no new violations appear.

{{< note title="" class="warning" >}}
In `AUDIT` mode nothing is blocked, neither by the new check nor by the blocked patterns. Do not leave a production system in this mode longer than you need.
{{< /note >}}
