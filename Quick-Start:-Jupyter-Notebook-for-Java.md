## Overview

Jupyter Notebook is an open-source web application that allows you to create and share documents that contain live code, equations, visualizations and narrative text. It is very popular for learning program languages, data analysis and machine learning, etc. Jupyter Notebook can be used with many programming languages, including Python, R, Julia, and Java too! If you&#39;re interested in trying it out with Java, please follow the installation steps below. We look forward to hearing your [feedback](https://www.surveymonkey.com/r/32LTMJ5)!

##

## Installation

**Step 1.** Install [VS Code Insiders](https://code.visualstudio.com/insiders/).

**Step 2.** Install pre-built binary of Java language kernel for Jupyter notebook, called **IJava**

> **Prerequisites** :

> - **JDK version 9 or above** is required; You can check your JDK version by running &quot;java --version&quot; in command window.
> - **Python 3** is required to install the Java language kernel. Can be installed from [here](https://www.python.org/downloads/).

1. Run &quot; **pip install jupyter-client**&quot;
2. Download the release from the [release tab](https://github.com/SpencerPark/IJava/releases). A prepackaged distribution will be in an artifact named ijava-$version.zip.
3. Unzip it into a temporary location. It should have at least the **install.py** and **java** folder extracted in there.
4. Open terminal and enter into the root directory of the temporary location.
5. Run &quot; **python install.py --user**&quot; to install the Java language kernel.

> **Note:** for more details on IJava, you can refer [here](https://github.com/SpencerPark/IJava#ijava)

**Step 3.** Install the [Jupyter Extension](https://marketplace.visualstudio.com/items?itemName=ms-toolsai.jupyter)

**Step 4.** Open or create a notebook file

1. To create a new notebook open the command palette ( **Windows: Ctrl + Shift + P; macOS: Command + Shift + P** ) and select the command &quot; **Jupyter: Create New Blank Jupyter** Notebook&quot;

2. Select **Java** as kernel by clicking on the kernel picker in the bottom right of the status bar **OR** by invoking the &quot; **Notebook: Select Notebook Kernel**&quot; command.
![Picture1](https://user-images.githubusercontent.com/54611965/117531870-51eaa280-b017-11eb-9224-296236ae4c1d.png)

3. Change the cell language to **Java** by clicking the language picker **OR** by invoking the &quot; **Notebook: Change Cell Language**&quot; command.
![Picture2](https://user-images.githubusercontent.com/54611965/117531929-8d856c80-b017-11eb-8fcd-ffee27788780.png)

4. Type &#39;**System.out.println(&quot;Hello, Java&quot;);**&#39; and click run. You should see &quot;Hello, Java&quot; is printed out below your code.
![Picture3](https://user-images.githubusercontent.com/54611965/117531960-b0b01c00-b017-11eb-9e64-c9636bdf9d35.png)

**Step 5.** Happy coding with Jupyter!

## Feedback

We look forward to your [feedback](https://www.surveymonkey.com/r/32LTMJ5).

## Useful commands

Open the Command Palette ( **Command+Shift+P on macOS** and **Ctrl+Shift+P on Windows/Linux** ) and type in one of the following commands:

| **Command** | **Description** |
| --- | --- |
| Jupyter: Create New Blank Jupyter Notebook | Create a new blank Jupyter Notebook |
| Notebook: Select Notebook Kernel | Select or switch kernels within your notebook |
| Notebook: Change Cell Language | Change the language of the cell currently in focus |
| Jupyter: Export to HTML Jupyter: Export to PDF | Create a presentation-friendly version of your notebook in HTML or PDF |