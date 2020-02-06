### Java profilers
 * [VisualVM](https://visualvm.github.io/) Works ok even with Azul Zulu
 * [Zulu Mission Control](https://www.azul.com/products/zulu-mission-control/)
 * [JProfiler](https://www.ej-technologies.com/products/jprofiler/overview.html) does not even start on Ubuntu 18.04
 * [YourKit](https://www.yourkit.com/java/profiler/) requires registration from the very beginning

see also https://www.baeldung.com/java-profilers

### Java app - remote or in Docker

Set parameters for java
   ```
   -Dcom.sun.management.jmxremote.ssl=false
   -Dcom.sun.management.jmxremote.authenticate=false
   -Dcom.sun.management.jmxremote.port=9010
   -Dcom.sun.management.jmxremote.rmi.port=9011
   -Djava.rmi.server.hostname=localhost
   -Dcom.sun.management.jmxremote.local.only=false
   ```
### Java app in Docker
In addition to java parameters also expose the ports
   ```
    ports:
      - 9010:9010
      - 9011:9011
   ```
