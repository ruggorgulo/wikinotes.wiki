# Eclipse configuration

For Eclipse version
* 4.9 (2018-09)
* 4.11 (2019-03)

## Menu Window → Preferences

* General → Editors → Text Editors →  Spelling
   - [ ] Enable spell checking
* General → Network Connections (Windows only; Linux uses env vars `http_proxy`, `https_proxy` and `no_proxy`)
   - _Active provider_: Manual
   - Select HTTP and HTTPS _Proxy entries_ → Edit
   - Add _Proxy bypass_ hosts for intranet (e.g. **internal git server**)
* _(only 4.9)_ General → News
   - [ ] Enable automatic news polling
      - This indeed seems to be an issue when Eclipse is run with Java 11.
* _(only 4.9)_ Code Recommenders → Completions
   - [X] Subtypes - Completion Processor
* Java → Code Coverage
   - [X] Remove coverage sessions for removed launches
* Java → Code style → Code templates → Configure generated ...  →  Code  → Catch block body
   ```
   throw new RuntimeException(${exception_var}.getMessage());
   ```
* Java → Editor
   - [X] Light bulb for quick assists
* Java → Editor → Content Assist
   - [ ] Insert single proposals automatically
   - [X] Disable insertion triggers except 'Enter' _(only 4.10+)_
   - [X] Hide deprecated references
   - Auto activation triggers for Java: `.abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ`
* Java → Editor → Content Assist → Advanced
   - untick all except these, order cycling in bottom part:
   - [X] Template Proposals
   - [X] Adaptive Template Proposals (Code Recommenders) _(only 4.9)_
   - [X] Java Proposals
   - [X] Java Proposals (Task-Focused) _(only 4.11)_
   - [X] Java Type Proposals _(only 4.11)_
   - [X] Java Non-Type Proposals _(only 4.11)_
   - [X] Word Proposals _(only 4.11)_
* Java → Editor → Templates
  - edit **try_catch**:
    ```
    try {
        ${line_selection}${cursor}
    } catch (${Exception} ${exception_variable_name}) {
        throw new RuntimeException(${exception_var}.getMessage());
    }
    ```
  - new **sopl**:
    ```
    System.out.println(${word_selection}${});${cursor}
       ```
* Java → Installed JREs
   - Add  → Standard VM:
      - JRE Home: `/opt/jdk8` (Add via _Directory_ button, all the rest is filled automatically)
   - [X] Tick it as the default


## Menu Help → Eclipse Marketplace
* _Find:_ buildship
   - Install _Buildship Gradle Integration_ if not installed yet
* _Find:_ batch
   - Install _Batch Editor_
* _Find:_ bash
   - Install _Bash Editor_
* _Find:_ LiClipseText
  - Install _LiClipseText_
* _Find:_ cucumber
  - Install _Natural_
