# Test Plan

## Basic
1. Verify:
   - Can trigger command `Java: Create Java Project` to create java project from navigation command bar following the instructions
   - Can not create java projects with conflicts name in same location
   - Can press F5 to run the java project
   - Can set breakpoints to debug the java project
   - Can view all dependencies of the opened java project  
   - Can jump accurately if i click a class or method under java file
   - Can open a non-java file (eg: open the language server log file: .vscode\extension\dependencies\dist\extension.js)
   - In dependencies view, make sure three buttons work well.

## Simple project
1. Open the project: https://github.com/microsoft/vscode-java-dependency/tree/master/test/simple
2. Verify:
   - Can show the package of the source code
   - Can open source file
   - Can show the external **JRE System Library**
   - Can show the jar under the library
   - Can show the package under the jar with both hierarchical and flat package representation.
   - Can show the hierarchical tree view
   - Can show the classfile under the package and can open the classfile
   - Can show the symbols in the explorer
  
## Maven project
1. Open the project: https://github.com/microsoft/vscode-java-dependency/tree/master/test/maven
2. Verify:
   - Can show the package of the source code
   - Can open source file
   - Can show the external **Maven dependencies**
   - Can show the jar under the library
   - Can show the package under the jar with both hierarchical and flat package representation.
   - Can show the classfile under the package and open the classfile
   - Can show the symbols in the explorer
  
## Gradle project
1. Open the project: https://github.com/microsoft/vscode-java-dependency/tree/master/test/gradle
2. Verify:
   - Can show the package of the source code
   - Can open source file
   - Can show the external **Project and External Dependencies**
   - Can show the jar under the library
   - Can show the package under the jar with both hierarchical and flat package representation.
   - Can show the classfile under the package and open the classfile
   - Can show the symbols in the explorer
   
## Multiple project
1. Open the project: https://github.com/microsoft/vscode-java-dependency/tree/master/test/multiple
2. Should have correct behavior for both projects in the following scenarios:
   - Can show the package of the source code
   - Can open source file
   - Can show the external **JRE System Library**
   - Can show the jar under the library
   - Can show the package under the jar with both hierarchical and flat package representation.
   - Can show the classfile under the package and can open the classfile
   - Can show the symbols in the explorer

## Symlink Folder
1. Create a symlink folder with following commands:
   - On Windows: `Mklink /D <ShareFolder Location> <SourceFolder>`
   - On Mac/Linux: `ln -s <SourceFolder> <ShareFolder Location>`
2. Create java project and select the symlink folder as the location.
3. in the symlink folder VSCode window, verify that all java dependencies can be shown in the explorer.

## Invisble project
1. Git clone https://github.com/ZhengJun003/invisble-project.git
2. Should have correct behavior for both projects in the following scenarios:
    - Can show the package of the source code
    - Can open source file
    - Can show the external **JRE System Library**
    - Can show the jar under the library
    - Can show the package under the jar with both hierarchical and flat package representation.
    - Can show the classfile under the package and can open the classfile
    - Can show the symbols in the explorer

## Auto refresh
1. Setting the java.dependency.refreshDelay "10000".
2. Open `App.java`, add a `Test()` method to the code.
3. Verify that explorer can auto refresh to show the changes after 10s.
4. Open the simple project, change `HelloWorld.java` name to `App.java`.
5. Quick Fix the error: choose `Rename type to 'App'`, use `Ctrl+s` to save project.
6. Verify that explorer can auto refresh to show changes.

## Verify BI
- activation
- java.view.package.revealFileInOS
- java.view.package.copyFilePath
- java.view.package.copyRelativeFilePath
- java.view.package.unlinkWithFolderExplorer
- java.view.package.linkWithFolderExplorer
- java.view.package.changeToFlatPackageView
- java.view.package.changeToHierarchicalPackageView
- java.view.package.refresh
- java.view.package.enableAutoRefresh
- java.view.package.disableAutoRefresh
- java.project.create
- java.view.package.openFile
- java.view.package.outline
- vscode.executeDocumentSymbolProvider