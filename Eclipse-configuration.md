# Eclipse configuration

For Eclipse version 4.9 (2018-09)

## Menu Window → Preferences

* General → Editors → Text Editors →  Spelling
   - [ ] Enable spell checking
* General → Network Connections
   - _Active provider_: Manual
   - Select HTTP and HTTPS _Proxy entries_ → Edit
   - Add _Proxy bypass_ hosts for intranet (e.g. **internal git server**)
* General → News _(not in 4.10+)_
   - [ ] Enable automatic news polling
      - This indeed seems to be an issue when Eclipse is run with Java 11.
* Code Recommenders → Completions  _(not in 4.10+)_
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
   - [X] Hide deprecated references
   - Auto activation triggers for Java: `.abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ`
* Java → Editor → Content Assist
   - [ ] Insert single proposals automatically
   - [X] Disable insertion triggers except 'Enter' _(only Eclipse 4.10+)_
* Java → Editor → Content Assist → Advanced
   - untick all except these, order cycling in bottom part:
   - [X] Template Proposals
   - [X] Adaptive Template Proposals (Code Recommenders) _(not in 4.10+)_
   - [X] Java Proposals (Code Recommenders)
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

## Menu Help → Eclipse Marketplace
* _Find:_ buildship
   - Install _Buildship Gradle Integration_ if not installed yet
* _Find:_ batch
   - Install _Batch Editor_
* _Find:_ bash
   - Install _Bash Editor_
* _Find:_ LiClipseText

