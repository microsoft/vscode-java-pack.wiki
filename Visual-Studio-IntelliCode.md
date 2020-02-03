## Pre-requisites
* Java Runtime: >= 8u151
* VS Code: latest
* Language Support for Java: >=0.32

## Usage
1. Open a Java project in VS Code.
2. Wait the Language server to complete the initialization. Icons in the status bar indicate the status:<br>
    * :arrows_counterclockwise:: initializing.
    * :thumbsup:: initialized.
3. Input some code, see whether the completion works. Recommended items are starred and of the list.

## Test cases
Open a Java project in VS Code, input the code snippet in each test case, and verify whether the completion works as expected.

▮-Cursor position

### Should show static methods

- Steps
  ```
  String.▮
  ```
- Expected<br>
  Static members are listed, likely with starred items on top of the list.

### Should include parameters in method completion
- Steps
  ```
  String a = "";
  a.▮
  ```
  Select an item, e.g. `equals(anObject)`

- Expected
  The code is completed with parameters, the first parameter is selected, as the following:
  ```
  String a = "";
  a.equals(anObject▮)
  ```

### Should complete package name as before
- Steps
  ```
  import java.▮
  ```
- Expected<br>
  Packages are listed in alphabetical order.

### Should work well with method chaining
- Steps
  ```
  import java.util.Arrays;

  ...

  Arrays.asList("a", "b").▮
  ```
- Expected<br>
  Completion items are listed, with starred items on the top.

### Correct icons
- Steps
  Write some simple code, e.g.
  ```
  import java.util.ArrayList;
  import java.util.List;

  public class DemoApplication {
    public static void main(String[] args) {
      String message = String.join(" ", args);
      System.out.println(message);
      List<String> stringList = new ArrayList<>();
      stringList.add(message);
    }
  }
  ```
- Expected<br>
  Icons of completion items should be correct. <br>
  e.g
  * `java.util.ArrayList` should have the package icon
  * `String` should have the class icon
  * `join` should have the method icon.

### In if conditional
- Steps<br>
  In a simple application, write following code:<br>
  a)
  ```
  String a = "";
  a.▮
  ```
  b)
  ```
  String a = "";
  if (a.▮)
  ```
- Expected<br>
  a) and b) should have **different** recommendations.

### Recommendation comes only from previous two invocations
- Steps<br>
  In a simple application, write following code:<br>
  a)
  ```
  String a = "[a,b,c]";
  if (a.startsWith("[") && a.endsWith("]")) {
  a.▮
  }
  ```
  b)
  ```
  String a = "[a,b,c]";

  if (a.contains(",")) {
    String[] arr = a.split(",");
    System.out.println(String.join("\n", arr));
  }

  if (a.startsWith("[") && a.endsWith("]")) {
    a.▮
  }
  ```
  c)
  ```
  String a = "[a,b,c]";

  if (a.startsWith("[") && a.endsWith("]")) {
    a.▮
  }

  if (a.contains(",")) {
    String[] arr = a.split(",");
    System.out.println(String.join("\n", arr));
  }
  ```
- Expected<br>
  a) b) and c)should have the **same** recommendations.

### “class” snippet is correctly resolved
- Steps<br>
  Create a new .java file, e.g. `HelloWorld.java` .
  ```
  class▮
  ```
  From the completion item list, select the one of the type "Snippet".

- Expected<br>
  It should generate following code according to the package.
  ```
  /**
  * HelloWorld
  */
  public class HelloWorld {
    ▮
  }
  ```