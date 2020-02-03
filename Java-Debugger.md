# Test Plan

## Hello World
1. Create a new folder `helloworld`, create a file named `App.java` in this folder and filling the following codes:
    <pre>
    public class App 
    {
        public static void main( String[] args )
        {        
            System.out.println( "Hello World!" );
        }
    }
    </pre>
2. Set BP on println
3. Press F5, verify for launch.json generated with right  `mainClass`
4. Press F5, verify for BP to be hit, verify variable args shows like `String[0] (id=%d)`
5. Add watch `args.toString() + " test"`, verify the result like `[Ljava.lang.String;@726f3b58 test`
6. Input `args.toString() + " test"` in debug console, verify the same result in debug console and it is expandable.
7. Verify stack with thread list and on paused thread and one stack:
     `App.main(String[]) (App.java:5)`
8. Press F10, verify  `Hello World!` in Terminal.
9. Press F5, verify program terminates.

## Call Stack
1. Open test project `2.callstack`
2. Open `Bar.java`, set BP on line 3
3. Press F5, verify for launch.json generated with right `projectName` and `mainClass`
4. Press F5, verify for BP to be hit, verify variable args shows `i: 20` and `this: Bar (id=^d)`
5. Verify the stackframe shows:
    <pre>
    Bar.testBar(int) (Bar.java:3)
    Foo.testFoo(int) (Foo.java:6)
    CallStack.main(String[]) (CallStack.java:4)
    </pre>
6. Click the testFoo line in the call stack view, verify vscode views verify variable args shows `j: 10` and `this: Foo (id=^d)` and `this` is expandable with only member `bar: Bar (id=^d)`, the bar should not be expandable.
7. Change `j` to `32` and switch to stackframe `Bar.testBar(int) (Bar.java:3)` and switch back to `Foo.testFoo(int) (Foo.java:6)`, input `j + 1` in debug console and verify `33` is displayed.
8. Add watch `this.bar.toString()` and verify the result `"Bar@^d" (id=^d)`
9. Add watch `"test" + new Bar().hashCode()` and verify the result `"test^d" (id=^d)`
10. Add watch `bar.testBar(j + 10)` and verify there is a message `This is test method in bar.` printed in Terminal.
11. Press F5, verify program terminates.

## Multiple Thread
1. Open test project `3.thread`
2. Set 2 BPs on println statement
3. Press F5, verify for launch.json generated with right `projectName` and `mainClass`
4. Press F5 to start debug
5. Keep F5 down, and verify 2 BPs to be hit in turn.
6. Stop press F5 down, verify stackframe:
    <pre>
    ThreadTest.lambda$1(AtomicInteger,Object) (ThreadTest.java:22^(or 13))
    ^d.run() (Unknown Source:-1) 
    Thread.run() (Thread.java:748)
    </pre>
7. Click stop button, verify program terminates.

## Variables
1. Open test project `4.variable`
1. Set BP on the last statement of `VariableTest#test`
1. Press F5 to generate `launch.json` and press F5  again to start debug and wait for BP to be hit
1. Verify 
    1. `i` should be `111`
    1.  `nullstr` should be `null` 
    1.  `str` should be full displayed with 1000 `a` 
    1.  `obj` should be `Object (@^d)` and not expandable
    1.  `test` should be `VariableTest (@^d)` and expandable with  `i:19099` and `x (Foo): 0`
    1.  `a` is not expandable
    1.  `b` is displayed as `Class (A) (@^d)` and expand `b->classLoader`, there should be no errors on logs
    1.  `intarray` should have 3 integers `1, 2, 3`
    1.  `strList` should have a long string `string test aaaaaaa...` 
    1.  `map` should show the logical structure view `HashMap$Node` .
    1.  `t` should have one element `hello`
    1.  `genericArray` should be displayed `String[10][] (@^d)` with first non-empty element
    1. `multi` should be displayed `String[5][][] (@^d)` and two levels expandable tree nodes.
    1. `d` should not be expandable
    1. `dd` should be displayed as `GenericsFoo (@^d)` and should have one child `x: Foo (@^d)` with only one child `x: 0`
    1. `list` should have only one element of `int[1] (@^d)` at index `0`
    1.  `this` variable should be displayed
1. Open user settings and set 
    <pre>
    "java.debug.settings.showHex": true,
    "java.debug.settings.maxStringLength": 10,
    "java.debug.settings.showQualifiedNames": true,
    "java.debug.settings.showStaticVariables": true, 
    </pre>
1. Step over and verify 
    * Numbers are displayed in hex
    * Static variable is shown
    * Class names have been changed to fully qualified
    * `str` should be changed to `"string ..." (@0x^d)`
1. Set value on `test->x (VariableTest)`, input value `1`, verify `this->x (VariableTest)` has also been changed to `0x1`
1. Add watch `this.hashCode()` verify the result should be hex format.
1. Add watch `str + str.length()` in debug console, verify the result `"string ..." (@0x^d)`
1. Press F5, verify program terminates.

## Breakpoint and inner class
1. Open test project `5.breakpoint`
2. Change the code to:
   ```
   class A {

    void m() {
        System.out.println("outer");
    }

    String n() {
        return "outer";
    }
   }

    public class BreakPointTest {
        public static void main(String[] args) {
            new BreakPointTest().go();
            int j = 0;
            new A() {
                @Override
                void m() {
                    System.out.println("anonymous");
                }
            }.m();
            for (int i = 1; i <= 100; i++) {
                if (i <= 99) {
                    j++;
                } else {
                    System.out.println(j);
                }

            }
        }

    void go() {
        new A().m();
        class A {
            String n() {
                return "inner";
            }

            void m() {
                System.out.println("inner");
            }
        }
        new A().m();
    }

    static class A {
        String n() {
            return "middle";
        }

        void m() {
            System.out.println("middle");
        }
    }
   }
   ```
3. Set BP on each `println` statement
4. Press F5 to generate `launch.json` and add watch `new A().n()`
5. Press F5 to start debug, verify the line `System.out.println("middle");` is hit, verify the watch result is `middle`
6. Press F5 again, verify the line `System.out.println("inner");` is hit, verify the watch result is displayed with red error message
7. press F5 again and verify the line `System.out.println("anonymous");` is hit and the watch result is `middle`
8. press F5 again and verify the line `System.out.println(j);` is hit and the watch result is `middle`
9.  Press F5, verify the program stops, verify no error in logs. 
10. verify the following messages in Terminal
    ```
    middle
    inner
    anonymous
    99
    ```

## Big stack frame
1. Open test project `6. recursivefunction`
2. Open `RecursiveTest.java`, and set BP on line 8: return 1
1. Press F5 to generate `launch.json` and press F5  again to start debug and wait for BP to be hit
1. Add watch `number + 100` and verify the call stack list is a long list, and you can switch between them freely with changed arguments number and changed watch values
1. Click on the `Load More Stack Frames` button, verify you can click on it continually, verify there is no PERFORMANCE issue (no delay more than 1 second during the test steps. The total stack frame count is 1000, and vscode will load 20 of them in one page, so you can click Load More Stack Frames button about 50 times.)
2. Press F5, verify program terminates.

## Variable Performance Test
1. Open test project `7.variableperformance`
2. Open `TooManyVariables.java`, and set BP on `System.out.println("variable perf test.")`
1. Press F5 to generate `launch.json` and press F5  again to start debug
1. Open debug view and expand the `this` variable in variable view.
1. Verify the time for expanding are less than 5 seconds
1. Press F5, verify program terminates.

## No Debug Information Test
1. Open test project `8.nosource`
1. Open `NoSourceTest.java`, and set breakpoint on line 4: `System.out.println(i+10);`
1. Press F5 to generate `launch.json`  
1. Press F5 again to start debug, verify the BP is hit
1. Verify the following stack frames:
    <pre>
    NoSourceTest.lambda$0(Integer) (NoSourceTest.java:4)
    ^d.accept(Object) (Unknown Source:-1)
    Foo.bar(int,int,Consumer) (Unknown Source:-1)
    NoSourceTest.main(String[]) (NoSourceTest.java:3)
    </pre>
1. Select stack frame `Foo.bar(int,int,Consumer) (Unknown Source:-1)`, add watch `this.hashCode() - arg0` and verify an integer as the result, verify watch `new Foo()` results in  `Foo (id=^d)`
1. Press F5, verify program terminates.

## Maven Test
1. Open cmd.exe and create an empty folder and run `mvn archetype:generate –DarchetypeArtifactId:maven-archetype-quickstart`
    1. On `Define value for property 'groupId'` please input `com.ms.samples`
    1. On `Define value for property 'artifactId'` please input `simple-app`
    1. For other options, press Enter
1. Open generated `simple-app` folder using vscode
1. Wait and verify `.project` and `.classpath` files and `target` folder are generated.
1. Set BP on the `println`
1. Press F5 to generate `launch.json` and press F5  again to start debug, verify the BP is hit
1. Press F5, verify program terminates with output `Hello World!`

## Gradle Test
1. Create a new folder and create file `build.gradle` with the following text:
    ```
    apply plugin: 'java'

    // Redefine where to look for app and test code 
    // In this example, our code is structured as:
    // project
    //   └── src
    //       ├── main
    //       │   ├── java
    //       │   └── resources
    sourceSets {
        main.java.srcDirs = ['src/main/java']    
    }
    ```
1. Copy the src/main folder from previous test case `Maven Test` to this folder.
1. Open this folder using vscode and set BP on the `println`
1. Press F5 to generate `launch.json` and press F5  again to start debug, verify the BP is hit
1. Press F5, verify program terminates with output `Hello World!`

## PetClinic
1. Clone code from `https://github.com/spring-projects/spring-petclinic.git`
1. Open the cloned project and verify `.project` and `.classpath` files and `target` folder are generated.
1. Set BP on `WelcomeController.java` on line `return "welcome";` and `main` on `PetClinicApplication.java`
1. Press F5 to generate `launch.json` and press F5  again to start debug, verify the BP on `main` is hit.
1. Press F5 and verify the BP on `main` is hit again.
1. Wait for output `2017-11-23 20:23:25.230  INFO 9448 --- [  restartedMain] s.b.c.e.t.TomcatEmbeddedServletContainer : Tomcat started on port(s): 8080 (http)`
1. Open IE and navigate to `http://localhost:8080`, verify the `welcome` method is hit
1. Press F5 and verify page like `spring-petclinic/target/classes/templates/welcome.html` is displayed on IE with `bad` css.
1. STOP debug and do the test again from step 4

## TODO application
1. Clone code from `https://github.com/Microsoft/todo-app-java-on-azure.git`
1. Open the cloned project and verify `.project` and `.classpath` files and `target` folder are generated.
1. Open file `todo-app-java-on-azure\src\main\resources\application.properties` and replaces it with a test configuration(see my email attachment)
1. Set BP on `TodoListController.java` on `addNewTodoItem(@RequestBody TodoItem item)` and `main` on `TodoApplication.java`
1. Press F5 to generate `launch.json` and press F5  again to start debug, verify the BP on `main` is hit.
1. Press F5 to continue, open IE and open `http://localhost:8080/#/TodoList` and add a todo, press Button `Add` and verify the BP on addNewTodoItem is hit, wait a little time to load the stack frame.
1. Press F10 and then Press F5, verify the todo item is added.


## Single file build
1. Open file in folder `21.single-file`. (`Open folder` or `Open file`)
2. Press F5, make sure it debugs well.
3. Update the src to introduce a compilation error. For example, change `String s = "1";` to `String s = 1;`. Then hit F5, check whether vscode pop out an error message "Build failed, do you want to continue?", click `Fix...`, make sure it can show some solution.

## Console application
1. Open project `23.console-app` in vscode.
2. Press `F5` choose java and make sure `launch.json` is generated.
3. Press `F5` again to start debug.
4. See VSCode `TERMINAL` view, and user can input his/her name there and the program continue to run.
5. Terminate debugger.
6. Go to `launch.json`, change the option `console` to `internalConsole`.
7. Press `F5` again.
8. See VSCode `DEBUG CONSOLE` view, verify the program is blocking at the line `Please input your name:`.
9. Terminate debugger.
10. Go to `launch.json`, change the option `console` to `externalTerminal`.
11. Press `F5` again, and the debugger will pop up an external terminal (e.g. cmd.exe).
12. User can input his/her name there and the program continue to run.

## Java 9 modular application
1. In your PC, install a java version higher than 8, configure `JAVA_HOME`.
2. Open project `19.java9-app` in vscode.
3. Press `F5` choose java and verify `launch.json` is auto generated.
4. Press `F5` to start debug.
5. Verify `breakpoint` and `step` work.
6. Click `Call Stack`, it will open the associated source file in VSCode correctly.

## Multi-root
1. Clone code from https://github.com/spring-projects/spring-petclinic.git
2. Clone code https://github.com/Microsoft/todo-app-java-on-azure.git
3. Open both above projects in the same VSCode windows under workspace features
4. Navigate to the Debug view
5. Generate configuration for sprint-PetClinic
6. Generate configuration for TODO
7. Check both launch.json to see the selected project's main are generated. 

## Step Filters
1. Open project `14.encoding` in vscode.
2. Add a breakpoint at line11
3. Follow gif to do similar steps to verify filter function.
![stepfilters](https://github.com/microsoft/vscode-java-debug/blob/master/images/docs/34507770-69597114-f074-11e7-8f32-027ad1d7a4fd.gif)

## Hot Code Replace
- Manually trigger hot code replace
1. Open project `24.hotCodeReplace` in vscode.
2. Set breakpoints:  NameProvider.java line 12; Person.java line 13.
3. Press `F5`  to start debug.
4. The program stopped at the Person.java line 13.
5. Change the value of the line "old" to "new", and save the document.
6. Click the "Hot Code Replace" icon in the debug toolbar to trigger HCR. Check the breakpoint will stop at line 12 .
7. Click F10 to step over, check the value of `res` on the debug view of local variable which should be `new`.

- Automatically trigger hot code replace
1. Repeat step 1 ~ 4 above.
2. Change `java.debug.settings.hotCodeReplace` to `auto`.
3. Change the value of the line "old" to "new", and save the document.
4. HCR will be automatically triggered. Check the breakpoint will stop at line 12 .
5. Click F10 to step over, check the value of `res` on the debug view of local variable which should be `new`.

- Disable hot code replace
1. Repeat step 1 ~ 4 above.
2. Change `java.debug.settings.hotCodeReplace` to `never`.
3. Change the value of the line "old" to "new", and save the document.
4. Click F10 to step over, check the value of `res` on the debug view of local variable which should be `old`.

## Conditional Breakpoints
1. Open project `simple-java` in vscode, write the following code:
    ```
    package com.ms.samples;

    /**
    * Hello world!
    *
    */
    public class App {
        public static void main( String[] args ) {
            int i = 0;
            for (; i <= 1000; i++) {
                if (i == 1000)  {
                    System.out.println( "Hello World!" );        
                }
            }
            System.out.println( "Hello World!" );
        }

        static boolean run1() {
            boolean t = true;
            boolean f = false;
            System.out.println(f);
            return t;
        }
        
        static boolean thread1() {        
            Thread thread = new Thread() {
                public void run() {
                    System.out.println("Thread Running");                
                }
            };
            thread.start(); 
            return true;  
        }    
    }  
    ```
1. set conditional breakpoint on line 11  with condition `i == 1000`, F5 and wait the breakpoint to be hit
1. verify i equals 1000 in variable window.
1. F5 and wait for program to exit.
![java-conditional-bp-demo](https://github.com/microsoft/vscode-java-debug/blob/master/images/docs/37269785-0ffef8e6-2607-11e8-955f-93548ad5a0ad.gif)
1. Set conditional breakpoint on line 12  with condition `i.toString()`, 
1. Press F5, wait the breakpoint to be hit and pop out an error message: `Breakpoint condition 'i.toString()' error: Cannot invoke toString() on the primitive type int`
1. F5 and wait for program to exit.
1. Set conditional breakpoint on line 12  with condition `i < 0` 
1. Press F5, verify the breakpoint cannot be hit and the program to exit.
1. Set conditional breakpoint on line 12  with condition `1`
1. Press F5 wait the breakpoint to be hit and pop out an warning message: `Result of breakpoint conditional 'l' is not a boolean, please correct your expression.`  
1. F5 and wait for program to exit.
1. Set conditional breakpoint on line 12  with condition `run1()` and set a breakpoint on line 21
1. Press F5, wait the conditional breakpoint to be hit
1. F5 again and wait for program to exit.
1. Set conditional breakpoint on line 12  with condition `thread1()` and set a breakpoint on line 28
1. Press F5, verify there are two threads paused on breakpoint
    ```
        Thread[main]       PAUSED ON BREAKPOINT
            App.main(String[])  App.java 12
        Thread[Thread-0]   PAUSED ON BREAKPOINT
            App$1.run App,java
    ```
1. F5 again and wait for program to exit.


## Restart Frame
1. Open project `25.restartFrame` in vscode.
2. Set breakpoint:  Person.java line 28
3. Press `F5`  to start debug.
4. The program stopped at the Person.java line 28
5. Open the debug view, find the call stack of current breakpoint
6. Right click the `HelloWorld$1.run()`, choose `Restart Frame`.  Result: It should fail with error message in the right corner.
7. Right click the `Persona.getInternalName()`, choose `Restart Frame`. Result: The program stop at the entry of getInternalName 
7. Right click the `Persona.getName()`, choose `Restart Frame`. Result: The program stop at the entry of getName. The above call stacks are popped.

## Encoding Test for project under chinese directory
1. Find some project under chinese characters directory.
2. Open it in vscode.
3. Press `F5` to start debug.
4. Verify the program can be launched normally.


## Encoding Test for text file encoding
1. Open a maven project, and print `System.out.println("中文字符3323")`.
2. Press F5 to start debug.
3. Verify the output in Terminal view is correctly displayed.


## Caught and Uncaught exceptions test
1. Open project `simple-java` in vscode, change code from line12 to line16 with following code:
    ```
    for (; i <= 1000; i++) {
        if (i == 1)  {
            throw new IllegalStateException();
        }
    }
    ```
2. Open debug view and tick both Uncaught exceptions and Caught exceptions
3. Press F5, verify progress stop at line 14
4. Press F5 again, verify following messages in Terminal
    ```
    Exception in thread "main" java.lang.IllegalStateException
        at com.ms.samples.App.main(App.java:14)
    ```


## Debug console intellisense 
1. Open project `25.restartFrame` in vscode.
2. Set breakpoint:  Person.java line 28
3. Press `F5`  to start debug.
4. The program stopped at the Person.java line 28
5. Open the debug console, input `s` or `g` , the auto complete window will pop up with intellisense support.

## Logpoint
1. Open a project in vscode, and add a logpoint. The log message is the simple text message. If you want to print the expression, you need wrap it with a curly bracket `{javaExpression}`.
2.  Launch java debugger and continue your program.
3. When the logpoint code branch is hit, it just log the message to the console and doesn't stop your program.
![logpoint](https://github.com/microsoft/vscode-java-debug/blob/master/images/docs/41949312-77627a40-79f3-11e8-9fd2-def4fa06e28d.gif)


## Start without debugging
1. Open a Hello world project in VS Code.
2. Set a breakpoint.
3. Press `Ctrl+F5 `to start without debugging.
4. Verify that the program starts without hitting the breakpoint. 
5. Open a spring-boot project in VS Code.
6. Go to `launch.json`, change the option `console` to `internalConsole`.
6. Press `Ctrl+F5` to start without debugging.
7. Verify that the program starts, and there is no information in "watch" and "callstack" view.
8. Click the "pause" button in the toolbar, it should NOT pause the program.
9. Click the "stop" button in the toolbar, it should stop the program.


## Environment Variables
1. Open `26.environmentVariables` in vscode.
2. Press `F5` to start.
3. Verify the output in Terminal should be as following:
    ```
    CustomEnv: This env is for test plan.
    SystemPath: <value of PATH >
    ```

## Runtime classpath entry
1. Open `27.runtimeClassEntry` in vscode.
2. Press `F5` to start.
3. Verify the output in Terminal should be as following:
    ```
      Tomcat started on port(s): 8080 (http)
    ```

## Resolve Variables
1. Open `17.argstest` in vscode.
2. Change the launch.json as following:
    ```
    "mainClass": "test.${fileBasenameNoExtension}",
    "args": [  "\"${execPath}\"",
            "${env:APPDATA}",
            "${fileExtname}",
            "${workspaceRootFolderName}"
    ],
    ```
3. Make a BP at line one of main method, Keep ArgsTest.java open and press `F5` to start.
3. Verify the `args` has the values:
    -  "C:\Users\xxx\AppData\Local\Programs\Microsoft VS Code\Code.exe"
    -  "C:\Users\xxx\AppData\Roaming"
    -  ". java"
    -  "17.argstest"

## Args and vmArgs test
1. Open `17.argstest` in vscode.
2. Change the launch.json as following:
    ```
    "mainClass": "test.ArgsTest",
    "args": ["a b", "foo \\\"bar"],
    "vmArgs": ["-Xms64M",  "-Xmx128M",  "-Dfoo= \\bar"]
    ```
3. Add the following statement to get the properties:
    ```
    String foo = (String) System.getProperties().get("foo");
    ```
4. Make a BP at the last statement of main method and press F5
5. Verify the variables should be like this:<br>
![args](https://github.com/microsoft/vscode-java-debug/blob/master/images/docs/args.PNG)

## Classpath shortener for long classpath project
1. Open `longclasspath` project in VS Code.
2. Append the following config to the launch.json:
    ```
    "shortenCommandLine": "none"
    ```
3. Click Run or Debug CodeLens.
    - On Windows, it should pop up an error box saying "CreateProcess error"=206, The filename or extension is too long".
    - On Linux and Macos, it may succeed.
4. On Windows/Linux/Macos, modify the launch.json with the following combinations. Click Run/Debug both should succeed.
    ```
    "shortenCommandLine": ""/"auto"/"jarmanifest"/"argfile", // argfile requires your Java version is 9 and higher.
    "console": ""/"internalConsole"/"integratedTerminal"/"externalTerminal"

    ```

## Jump to source code when clicking stack trace in DEBUG CONSOLE
1. Open `28.debugfeatures` project in VS Code.
2. Open `StackTrace.java` file.
3. Click Run or Debug CodeLens, check the DEBUG CONSOLE(make sure the setting `console` is `internalConsole`). It's expected to render the source link for each stack trace line, and clicking the link should open the associated Java file in the editor.
![image](https://user-images.githubusercontent.com/14052197/56104487-7ecc4880-5f6a-11e9-89aa-b9c66b6f318b.png)

## Show the logical structure view for the Map and List variables
1. Open `28.debugfeatures` project in VS Code.
2. Open `LogicalStructure.java` file, and add a breakpoint at line 30.
3. Click Debug CodeLens, check the Variable viewlet.
    - emptyMap - non-expandable
    - bookset - Show two children (0: LinkedHashMap\$Entry, 1: LinkedHashMap\$Entry)
    - bigStore - Lazy loading the children and show the index range first `[0..9999]` ...
    - emptyList - non-expandable
    - list - Show two children (0: LogicalStructure\$Foo, 1: LogicalStructure\$Foo).
    - bigList - Lazy loading the children and show the index range first `[0..9999]` ...<br>
    ![image](https://user-images.githubusercontent.com/14052197/56104630-1e89d680-5f6b-11e9-87a5-8a17a2ed33b5.png)

## Show toString object view
1. Open `28.debugfeatures` project in VS Code.
2. Open `Variables.java` file, and add a breakpoint at line 39.
3. Click Debug CodeLens, check the Variable viewlet.
4. Verify the highlight value in the screenshot below.<br>
![image](https://user-images.githubusercontent.com/14052197/58676978-c9741980-838c-11e9-9f0e-48658fa06bd7.png)

## Enable Java 12 preview for standalone Java files
1. Install JDK-12.
2. Open `28.debugfeatures` project in VS Code, and open `Java12Preview.java` file.
3. Uncomment `"java.home"` in `./vscode/settings.json`.
4. Run VS Code command `Java: clean Java language server workspace`, and click `Restart and delete` button in the prompted message box to reload VS Code.
5. Add a breakpoint at line 7 of `Java12Preview.java`, and click Debug CodeLens. The debugger should run successfully.
6. Open VS Code menu `Help -> Open Process Explorer`, find the Java Debugger process in the `Process Explorer`. And its command line string should contain `--enable-preview` flag.<br>
![image](https://user-images.githubusercontent.com/14052197/56105328-40d12380-5f6e-11e9-94bc-8f3f3d298750.png)

## Auto resolve classpath for maven projects
1. Open `resolveClasspath` project in VS Code and wait for Java extensions are activated.
2. Open `kie-client/src/main/java/client/EmbedMain.java` file, and click `Run` or `Debug` CodeLens to launch the application. Check Terminal view to verify it is launched successfully.
> If local Java version > 8<br>
> You need to comment the following code in `EmbedMain.java` first
>    ```
>    URL[] urls= ((URLClassLoader) cl).getURLs();
>  
>    for (URLurl: urls) {
>    System.out.println(url.getFile());
>    }​
>    ```
3. Open `insurance-decision/src/test/java/testscenario/Launch.java` file, and click `Run` or `Debug` CodeLens to launch the application. Check whether the message `Main Class in Test Folder!` is printed in Terminal view.

## Telemetry
1. Set local logs location by environment variables
   - Windows: VSCODE_LOGS = `<your log folder path>`
   - MacOS/Linux: export VSCODE_LOGS = `<your log folder path>`
2. Start VSCode by command `code --verbose` under the log folder
3. Do operations and verify in `vscode-java-debug.txt` log file:
   1. There are telemetry data in the file.
   2. Activation event
       - The extension is activated.
   3. Session usage info.
       - Record the debug request hit number in the whole debug session.
       - Debug request contains launch/attach/breakpoint/step…
   4. The message box info (Level >= Warning) the user could see in VS Code.
       - This kind of error can be reproduced through setting an incorrect value in the launch.json. 
       - For example, the user sets an incorrect mainClass and projectName in the launch.json, the debugger will pop an error message, then the telemetry should capture the error. 
   5. The troubleshooting link click event. 
       - When the debugger throws an error message in the UI, and the user clicks the `Learn More` button, the telemetry should capture the click event.
   6. The exception info for the error response. 
       - The telemetry should log all the failed info so long as the user doesn’t get a success response for his operation. 
   7. User error
       - setVariable
       - evaluation
       - completion on DEBUG CONSOLE
       - HCR
       - Conditional breakpoint
       - Logpoint operation
   8. Debug entry
       - When you run Run/Debug via codelens shortcut, the telemetry should record an operation like `java.debug.runCodeLens`, `java.debug.debugCodeLens`.
       - When you run Run/Debug via context menu, the telemetry should record an operation like `java.debug.runJavaFile`, `java.debug.debugJavaFile`.