# Java Environment Setup

Download latest version of JDK from the Java website www.java.com and install it from an executable file.
By default, JDK is installed in “C:\Program Files\Java\jdk1.8.x.xx” folder in the windows environment. This folder has subfolder .\bin that has javac.exe to compile a java program and java.exe to execute a java class.
You can verify your java installation by executing following command.

`C:\>java –version`

If you get following output text then congratulations your java has been successfully installed.

`java version "1.8.x.x.x"`

If java –version command does not work then check environment variable PATH. It should contain java executable folder `“C:\Program Files\Java\jdk1.8.x\bin”.`

If path does not contain JDK executable folder then edit PATH and append it by following command.

`SET PATH = %PATH%; C:\Program Files\Java\jdk1.8.x\bin`

## Set JAVA Home

Many JAVA Servers ( TOMCAT, JBoss ) and Java Tools use JAVA_HOME environment variable to locate java.exe to execute class files.  It is advisable you to set JAVA_HOME environment variable  to execute java based servers and tools.
JAVA_HOME contains the installation path of JAVA.

Set environment variable JAVA_HOME to  installation path C:\Program Files\java\ jdk-1.8.x   using following steps
Right Click on My Computer ->Properties -> Advanced -> Environment Variables -> User Variables  -> New

Set JAVA_HOME to value C:\Program Files\java\ jdk-1.8.x

## Set Java PATH

In order to run Java from a command prompt, you need to set JAVA_HOME\bin folder in PATH environment variable.

Use following command at Command Prompt to set PATH.

`Set PATH environment variable to %PATH%;%JAVA_HOME%\bin.`

Or you can set from Environment Variable popup window.

# Installing  JAVA Editor – Eclipse

Eclipse is a Java-based open source integrated development environment (IDE) to develop Java applications. It allows software developers to customize development environment by using plug-in components build by Eclipse community members.

1. Download latest version of “Eclipse IDE for JAVA EE Developers” from http://www.eclipse.org/downloads/.
1. Unzip downloaded eclipse-jee-xxx-xx-winxx.zip into C:\java\ folder. It will create directory c:\java\eclipse.
1. To start editor, go to c:\eclipse folder and double click on eclipse.exe.
1. Eclipse will pop-up a window and will ask for a workspace.  Workspace is the folder where your projects and their source files are created and stored.
1. Eclipse will be started and show Welcome screen
1. Close the Welcome page and start working on Eclipse by creating a new project.