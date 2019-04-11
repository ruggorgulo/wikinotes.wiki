🠂 🠆 🠊 🠒 🠖 🠚 🠞 🠢 🠦 🠪 🠮 🠲 🠺 🠾 🡂 🡆 🡒 🡢 🡪 🡲 🡺 🢂 🢂

# Kotlin classes in Java maven project

see https://stackoverflow.com/questions/42496708/cant-get-kotlin-classes-in-java-maven-project-to-work-eclipse

First install Kotlin  plugin:
1. menu Help 🠊 Eclipse Marketplace ...
1. search for Kotlin
1. install "Kotlin Plugin for Eclipse"

Eclipse doesn't recognize `src/main/kotlin` as source directory.
1. add the directory to the classpath manually:
   1. right-click on the project 🠊 Properties ...
   1. properties of project 🠊 Java Build Path 🠊 Source tab 🠊 Add Folder...
1. Remove and Add Kotlin Nature to reindex Kotlin files in the project.
   1. right-click on the project 🠊 Configure Kotlin 🠊 Remove Kotlin Nature
   1. right-click on the project 🠊 Configure Kotlin 🠊 Add Kotlin Nature

# Running Junit Tests from Eclipse

see https://www.toolsqa.com/java/junit-framework/running-junit-tests-eclipse/

1. Open Junit Perspective:
   1. menu **Window** 🠆 **Show View** 🠆 **Other...**
   1. In the pop up window select **Java**. In the options under Java select **Junit** and click **OK**
   1. _Junit test runner_ is in the left eclipse view explorer
1. Run Configuration settings
   1. Go to _Package explorer_ and right click on your project. From the menu that comes up select **Run As** 🠆 **Run Configurations**
   1. In a _Run Configuration window_, in the left pane right click on the **Junit** option and select **New**
   1. In a new configuration set up window select ‘**Run all tests in the selected project**‘ radio button and browse to the folder where all your units tests are.
   1. Click on **Apply** and then **Run** your project.