## Setting up the stage

For the course we will use workspaces provided by [Coder](https://coder.com/). Coder is a cloud-based development environment that allows you to code and execute code remotely. It provides a web-based IDE and terminal interface that you can access from any device with a web browser. Coder workspaces are hosted on a remote server, so you can access your development environment from anywhere. In our case, coder is hosted in the clouds provided by [deNBI](https://cloud.denbi.de/). Each user will have access to a workspace with 5 cores and 100GB of RAM.

> We recommend using [Google Chrome](https://www.google.com/chrome/) to access Coder workspaces.

### Access Your Workspaces

First go to the URL provided by the course organizers. You will be asked to sign in using your credentials:

<p align="center">
<img src="images/day0-1.png" width=50% height=50%>
</p>

After signing in, you'll be taken to your Coder dashboard. This is where you can manage your workspaces.

<p align="center">
<img src="images/day0-2.png" width=50% height=50%>
</p>


### Connect to a Workspace

Click on the workspace with the name **aegenomics** and you will be directed to the workspace details page, you'll find information about the workspace, including its name, description, and status.

<p align="center">
<a href="images/day0-3.png" target="_blank"><img src="images/day0-3.png" width=100% height=50%></a>
</p>

On this page, you will see a top bar with several buttons:

<p align="center">
<img src="images/day0-4.png" width=50% height=50%>
</p>

The one you might want to use are:

- **VS Code Desktop**: This button will open a new tab in your browser and launch the VS Code desktop application. Will install the Coder remote extension and you will be able to access your workspace from your desktop.
- **VS Code Web**: This button will open a new tab in your browser and launch the VS Code web application and you will be able to access your workspace from your browser. This is the recommended way to access your workspace.
- **Terminal**: This button will open a new tab in your browser and launch a terminal application. You will be able to access your workspace from your browser.

Let's click the **VS Code Web** button. You will be taken to the VS Code web application. The first time you access your workspace, you will be asked to trust the authors of the files in the folder:

<p align="center">
<img src="images/day0-5.png" width=50% height=50%>
</p>

Click on **Trust** and you will be taken to the VS Code web application. You will see a welcome page with some information about the application. You can choose the apearance of the application or follow a small tutorial. You can skip this step by closing the welcome page.

<p align="center">
<img src="images/day0-6.png" width=50% height=50%>
</p>

Spend some seconds exploring this window if this the first time using VS Code. You can open a terminal by clicking on the bottom-left buttons, and select the **TERMINAL** tab.

<p align="center">
<a href="images/day0-7.png" target="_blank"><img src="images/day0-7.png" width=100% height=50%></a>
</p>

Let's open a terminal by clicking on the bottom-left buttons, and select the **TERMINAL** tab.



<p align="center">
<img src="images/day0-8.png" width=50% height=50%>
</p>



<p align="center">
<img src="images/day0-9.png" width=50% height=50%>
</p>

Using the buttons on the right side, you can split, open or close new terminals.

<p align="center">
<img src="images/day0-10.png" width=50% height=50%>
</p>

On the left panel you can access to the file explorer, search, git, extensions and other tools.
<p align="center">
<img src="images/day0-11.png" width=50% height=50%>
</p>

If you press **Ctrl+Shift+P** or **Cmd+Shift+P** you will open the command palette. This is a very useful tool to access to all the commands available in VS Code. You can search for commands, extensions, settings, etc.

<p align="center">
<img src="images/day0-12.png" width=50% height=50%>
</p>

### Install the Coder Remote Extension
We pre-installed some extensions that you will be using during the course. You can check the installed extensions by clicking on the **Extensions** button on the left panel. In case you want to install more extensions, you can do it by clicking on the **Extensions** button on the left panel and search for the extension you want to install. For example, let's install the Coder Remote Extension. Search for **coder** and click on the **Install** button.

### Using the R extension
We pre-installed the R extension, so VS Coder will behave like RStudio. In a terminal, type the following command to open an R session:

```bash
conda activate r
radian
```

This will open an R session that is attached to the terminal. You can open a new R file by clicking on the **File** button on the top-left corner and select **New File**. Then, save the file as **test.R**. You can run the code by pressing **Ctrl+Enter** or **Cmd+Enter** as you would do it on Rstudio.