# Eclipse configuration

For Eclipse version 4.9 (2018-09)

Run Eclipse and from menu choose Window → Preferences. Set:

* General → Network Connections
   - Select HTTP and HTTPS _Proxy entries_ → Edit
   - Add _Proxy bypass_ hosts for intranet
* Code Recommenders → Completions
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
  - Auto activation triggers for Java: `.abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ`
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