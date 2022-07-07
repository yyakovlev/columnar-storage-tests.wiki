# Notes / experience in using VS Code for Spring Boot Java projects

## Links

https://code.visualstudio.com/docs/java/java-spring-boot

## Installation and set up

* Install VS Code - Java Pack https://code.visualstudio.com/docs/languages/java#_install-visual-studio-code-for-java
* Add extensions:
    * Spring Boot Extension Pack
    * IntelliJ IDEA Keybindings
    * Lombok Annotations Support


## User experience hints

### Open a maven project from filesystem

   File -> Open folder -> select folder with root pom.xml

### Enable auto save

  File -> Auto Save

### Build Java projects in current workspace

    "Java projects" tab -> "hammer/screwdriver" icon

### Run maven goals

   "Maven" tab -> select maven module -> lifecycle -> select goal -> "run" button

### Create run/debug configuration

https://code.visualstudio.com/docs/editor/debugging#_launch-configurations

   Add launch.json to your project
   Your run configuration may be represented by a json snippet.
   Press Ctrl+Space to see all available fields.
```
{"version": "0.2.0",
"configurations": [
    {
        "type": "java",
        "name": "Run My Application",
        "request": "launch",
        "mainClass": "your.main.class",
        "vmArgs": [
            "-DsomeArg=someValue"
        ],
        "args": ["someArg"]
    }
]}
```

### Run and debug application
    * For Spring Boot application
    Select 'Spring' icon (screw sign), then Spring  Boot dashboard, then your application -> run icon or debug icon
    * For generic Java application
    Select run config (invoke that screen via Shift-Alt-F9)
    Press Shift-F9 (Run without debugging) or F5 (Start debugging)

### Highlight current file in left panel tree 

   Right click on file's tab -> Reveal in explorer view

### Insert Java import statement for a class
   Alt-Enter

