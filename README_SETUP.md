# Data Science in Human Biology - Python Data Science Course

Welcome to the Python course **Data Science in Human Biology**.

In this course, we use Python to analyze, visualize, and scientifically evaluate biological data.

We work with:

- **Python** – programming language for data analysis
- **Visual Studio Code (VS Code)** – development environment
- **Jupyter Notebooks** – interactive environment for data analysis
- **Git** – for downloading and updating course materials
- **uv** – management of the Python environment and required packages

The installation only needs to be performed **once before the practical course starts**. Plan about one hour for it.

Please follow all steps in the order given. You do not need any previous experience: every command is given, and every step says what you should see.

---

# Overview

After successful installation, your workflow will look like this:

```
GitHub Repository
        |
        ↓
Visual Studio Code
        |
        ↓
Python environment (`.venv`)
        |
        ↓
+----------------+
|                |
VS Code      JupyterLab
|                |
+----------------+
        |
        ↓
Data analysis
```

---


# Requirements

You need:

☑ Computer running Windows, macOS, or Linux  
☑ Internet connection (for the installation; the course notebooks themselves work offline)  
☑ About 2 GB of free disk space

The following software will be installed:

☑ Visual Studio Code  
☑ Git  
☑ uv  
☑ Required VS Code extensions  

The Python version and all Python packages are automatically managed by `uv`.

---

# Before You Start: Working with the Terminal

Some steps use the **terminal**: a window in which you type commands instead of clicking. If you have never used it, read this section first. It takes five minutes.

## Opening a terminal

### Windows

Click the Start button, type `PowerShell` and press Enter.

### macOS

Press `Cmd + Space`, type `Terminal` and press Enter.
(Or: Finder → Applications → Utilities → Terminal.)

### Linux

Press `Ctrl + Alt + T`, or open "Terminal" from the application menu.

## Running a command

1. Copy the command from a grey box in this guide (only the command, nothing else).
2. Paste it into the terminal:
   - Windows: `Ctrl + V` or right-click
   - macOS: `Cmd + V`
   - Linux: `Ctrl + Shift + V`
3. Press **Enter**.
4. Wait until the command has finished. You know it has finished when the line with the blinking cursor appears again (for example `PS C:\Users\anna>` on Windows or `anna@MacBook ~ %` on macOS).

Grey boxes that are introduced with "You should see" show the expected **output**. Do not type them.

## Where am I? The home folder

A terminal always works in one folder, the **current folder**. A new terminal always starts in your **home folder**:

| System | Home folder (example for the user name `anna`) |
|---|---|
| Windows | `C:\Users\anna` |
| macOS | `/Users/anna` |
| Linux | `/home/anna` |

This command shows the current folder (it works on all three systems):

```bash
pwd
```

Three more commands are all you need:

| Command | What it does |
|---|---|
| `cd data_science_human_biology_course_material` | go into the folder with this name |
| `cd ..` | go up one folder |
| `cd ~` | go back to your home folder, wherever you are |

**Tip:** type the first letters of a folder name and press the `Tab` key. The terminal completes the name for you and avoids typos.

## Where the course folder will be

In this guide, the course folder is created **directly in your home folder**. You do not need to navigate anywhere, and you avoid two common problems:

- **Spaces and special characters** in folder names (for example `My Documents` or `Übungen`) break commands unless the name is put in quotes. The course folder has no spaces.
- **Synchronised folders** (OneDrive, iCloud Drive, Dropbox) can block or slow down the installation. On many computers the folders `Documents` and `Desktop` are synchronised. Your home folder itself is not.

If you choose a different location anyway, put the folder name in quotes when it contains a space, for example `cd "My Courses"`.

---

# Step 1 - Install Visual Studio Code

Download Visual Studio Code:

[Visual Studio Code](https://code.visualstudio.com/)

Install VS Code using the default settings.

- **Windows:** leave the option "Add to PATH" switched on (it is on by default).
- **macOS:** after the download, drag "Visual Studio Code" into the "Applications" folder. Do not start it from the "Downloads" folder.

Open VS Code once after installation to make sure it works correctly.

---

# Step 2 - Install Git

Git is required to download the course materials and update them later.

### Windows

Download Git:

[Git](https://git-scm.com/downloads)

Run the installer and click "Next" on every page without changing anything, then "Install".

### macOS

Open a terminal and enter:

```bash
git --version
```

If Git is not installed yet, macOS opens a window offering to install the "command line developer tools". Click **Install**, accept the licence, and wait until the installation has finished (this can take 10 minutes or more). Then enter `git --version` again.

### Linux

Install Git with your package manager, for example on Ubuntu or Debian:

```bash
sudo apt install git -y
```

(The terminal asks for your password. While you type it, nothing appears on the screen. This is normal; type it and press Enter.)

---

## Test Git installation

Close all terminals, then open a **new** terminal (see "Opening a terminal" above). A terminal only knows about programs that were installed before it was opened.

Enter:

```bash
git --version
```

You should see output similar to:

```
git version 2.x.x
```

If a version number appears, Git has been installed successfully.

---

# Step 3 - Install uv

uv manages the complete Python environment for this course.

It:

* installs the correct Python version
* creates an isolated environment
* installs all required packages
* ensures that all students use the same environment

You do **not** need to install Python yourself.

---

## Windows

Open PowerShell and run:

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

If this does not work, you can try `winget` instead:

```powershell
winget install --id=astral-sh.uv -e
```

---

## macOS and Linux

Open a terminal and run:

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

If `curl` is missing on Linux (Ubuntu or Debian):

```bash
sudo apt install curl -y
```

---

Close the terminal completely and open a new terminal.

Test the installation:

```bash
uv --version
```

You should see output similar to:

```
uv 0.x.x
```

If you see "command not found" (macOS, Linux) or "is not recognized" (Windows) instead, close **all** terminals and open a new one. If it still does not work, restart the computer and try again.

---

# Step 4 - Install VS Code Extensions

Open VS Code.

Click the "Extensions" icon on the left:

![Extensions](assets/extensions.svg)

Type the extension ID into the search field at the top, click the extension with the correct publisher, and click "Install". Install the following extensions:


| Extension | Publisher | Extension ID (Search for) | Purpose |
|---|---|---|---|
| Python | Microsoft | `ms-python.python` | Python support, selecting the interpreter, running Python code |
| Jupyter | Microsoft | `ms-toolsai.jupyter` | Opening and running Jupyter notebooks (`.ipynb`) |
| Data Wrangler | Microsoft | `ms-toolsai.datawrangler` | Interactive exploration and preparation of datasets |
| Ruff | Astral Software | `charliermarsh.ruff` | Automatic code analysis and formatting |

---


# Step 5 - Download Course Materials

Open a **new** terminal. It starts in your home folder (see "Where am I? The home folder" above). You can check this with:

```bash
pwd
```

You should see your home folder, for example `C:\Users\anna`, `/Users/anna` or `/home/anna`.

Download the repository:

```bash
git clone https://github.com/MarcoMernberger/data_science_human_biology_course_material.git
```

This creates the course folder `data_science_human_biology_course_material` in your home folder.

Change into the course directory:

```bash
cd data_science_human_biology_course_material
```

Check the contents:

Linux or macOS:

```bash
ls
```

Windows:

```powershell
dir
```

You should see files and folders including:

```
README.md
pyproject.toml
uv.lock
notebooks
data
assets
outputs
```

**Where is the course folder on my computer?** In your home folder:

- **Windows:** in the File Explorer, click into the address bar, type `%USERPROFILE%` and press Enter.
- **macOS:** in the Finder, press `Cmd + Shift + H`.
- **Linux:** open the file manager; it starts in your home folder.

---


# Step 6 - Create the Python Environment

Stay in the same terminal. You must be **inside the course directory** (the last part of the line with the cursor is `data_science_human_biology_course_material`). If you opened a new terminal in the meantime, first run:

```bash
cd ~
cd data_science_human_biology_course_material
```

Then run:

```bash
uv sync
```

This command:

- downloads the correct Python version
- creates a dedicated Python environment
- installs all required Python packages
- installs exactly the versions used in the course

The first installation may take several minutes. It is finished when the line with the cursor appears again. The last lines look similar to:

```
Installed 127 packages in 25s
```

(The number of packages and the time can differ.)

If you see the warning "Failed to hardlink files; falling back to full copy", you can ignore it. The installation still worked.

After successful installation, a new folder exists:

```
.venv
```

This folder contains your course environment. Please do not delete or modify this folder.

**You may not see `.venv` in your file manager**, because folders whose names start with a dot are hidden:

- **macOS Finder:** press `Cmd + Shift + .` (Command, Shift and the full stop key) to show hidden folders. Press it again to hide them.
- **Linux file manager:** press `Ctrl + H`.
- **Windows File Explorer:** `.venv` is usually visible. If not: View → Show → Hidden items.

You can also check it in the terminal:

Linux or macOS:

```bash
ls -a
```

Windows:

```powershell
dir -Force
```

The list must contain `.venv`. You do not need to open this folder; VS Code will find it.

---

# Step 7 - Open the Course in VS Code

Open the **course folder** in VS Code (not a single file, and not your home folder):

1. Open VS Code.
2. Select:

```
File → Open Folder...
```

(macOS: `File → Open Folder...` or `File → Open...`)

3. In the window that opens, go to your home folder:
   - **Windows:** click into the address bar at the top, type `%USERPROFILE%` and press Enter.
   - **macOS:** press `Cmd + Shift + H`.
   - **Linux:** click "Home" on the left.
4. Click **once** on the folder

```
data_science_human_biology_course_material
```

and then click "Select Folder" (Windows) or "Open" (macOS, Linux).

5. VS Code asks: "Do you trust the authors of the files in this folder?" Click **"Yes, I trust the authors"**. Otherwise, VS Code opens the folder in "Restricted Mode", and notebooks cannot run.

6. If VS Code shows a message such as "We noticed a new environment has been created. Do you want to select it for the workspace folder?", click **Yes**.

**Check:** the file explorer on the left of VS Code shows the course folder name at the top, and directly below it the folders `assets`, `data`, `notebooks` and `outputs`. If you see only one file or a different folder, repeat this step.

### Alternative: open VS Code from the terminal

In the terminal, inside the course directory:

```bash
code .
```

(`code`, a space, and a full stop.)

If you see "command not found" (macOS):

1. Open VS Code.
2. Press `Cmd + Shift + P`.
3. Type `shell command` and select **"Shell Command: Install 'code' command in PATH"**.
4. Close the terminal, open a new one, go into the course directory again (`cd data_science_human_biology_course_material`) and run `code .` again.

On Windows and Linux, `code .` works after the installation of VS Code. If it does not, close all terminals and open a new one, or simply use `File → Open Folder...` as described above.

---

# Step 8 - Select the Python Environment in VS Code

VS Code needs to know which Python environment should be used: the one in the `.venv` folder of the course.

Press:

## Windows/Linux

```
Ctrl + Shift + P
```

## macOS

```
Cmd + Shift + P
```

A search field appears at the top of the window (the **Command Palette**). Type:

```
Python: Select Interpreter
```

and select this command.

A list of Python environments appears. Select the entry whose **path contains `.venv`**. It is often marked as "Recommended" and looks similar to:

macOS or Linux:

```
data-science-human-biology (3.13.x)   ./.venv/bin/python
```

Windows:

```
data-science-human-biology (3.13.x)   .\.venv\Scripts\python.exe
```

The name, the version number and the layout can differ between computers and VS Code versions (for example `Python 3.13.x ('.venv': venv)`). What matters is **`.venv`** in the entry. Do **not** select entries without `.venv`, such as `/usr/bin/python3` or a Python from the Microsoft Store.

The picture below shows an example; your list may look different.

![Select Python Interpreter](assets/select_interpreter.svg)

**If no entry with `.venv` appears:**

1. Check that VS Code shows the course folder (see the check at the end of Step 7).
2. Check that Step 6 was successful (`.venv` exists).
3. Close VS Code completely and open it again. Then repeat this step.

---

# Step 9 - Test JupyterLab

Depending on the number of installed extensions and available resources, VS Code can use a considerable amount of system resources.

If VS Code runs slowly on your computer, the course can also be completed directly using JupyterLab.

JupyterLab runs in your web browser and requires fewer resources than a full development environment.


## Start JupyterLab

You need a terminal **inside the course directory**. The easiest way is the terminal built into VS Code: select `Terminal → New Terminal` in the VS Code menu. It opens at the bottom of the window and automatically starts in the course folder.

(Alternatively, open a new terminal and run `cd data_science_human_biology_course_material` first.)

Run:

```bash
uv run jupyter lab
```

A browser window with JupyterLab will open automatically.

If no browser opens automatically, copy the displayed URL into your browser.

Example:

[http://localhost:8888/lab](http://localhost:8888/lab)

**Keep the terminal open while you work in JupyterLab.** Closing the terminal stops JupyterLab.

In JupyterLab, the kernel `Python 3 (ipykernel)` is the correct one, because JupyterLab was started with `uv run`.

## Stop JupyterLab

Save your notebooks. Then press in the terminal (on macOS also with `Ctrl`, not `Cmd`):

`Ctrl + C`

If the terminal asks "Shutdown this Jupyter server (y/[n])?", type `y` and press Enter.

---


# Step 10 - Test the Installation

In VS Code, open the file explorer on the left and double-click:

```
notebooks/00_setup_test.ipynb
```

Click "Select Kernel" in the upper right corner of the notebook, then:

```
Python Environments...
```

and select the same entry as in Step 8, the one with **`.venv`**, for example:

```
data-science-human-biology (3.13.x)   .venv
```

![Select Kernel](assets/select_kernel.svg)

If VS Code offers to install `ipykernel` or other packages, you have selected the wrong environment. Click "Cancel" and select the entry with `.venv`.

Then click:

```
Run All
```

The notebook should run without errors.

At the end, a success message should appear and the test plot should be visible.

If you can see the plot:

🎉 Your Python environment has been successfully configured.

---


# Working During the Course

## Opening notebooks

The course notebooks are provided as files with the extension:

```
.ipynb
```

These files can be opened directly in VS Code or in JupyterLab.

Code can be executed using the ▶ button.

## Opening a terminal in the course folder

For all commands during the course (copying folders, `git pull`, `uv run jupyter lab`), use the terminal built into VS Code: `Terminal → New Terminal`. It starts in the course folder automatically.

## Work in your own copy

Please do **not** work directly in the folder `notebooks`. Otherwise your changes can collide with updates of the course material (see "Updating Course Materials" below).

Instead, copy the folder of the day to the folder `my_work` and work there. For example for day 1:

Linux or macOS:

```bash
mkdir -p my_work
cp -r notebooks/day01 my_work/
```

Windows (PowerShell):

```powershell
New-Item -ItemType Directory -Force my_work
Copy-Item -Recurse notebooks\day01 my_work\
```

You can also copy and paste the folder in the VS Code file explorer.

Important:

- Keep the folder structure: `my_work/day01`, not `my_work` directly. The notebooks load their data using relative paths (`../../data/...`), which only work at this depth.
- The folder `my_work` is ignored by Git. Your own work is never changed or deleted by updates.
- Do the same with the folder `notebooks/practice`, if you want to work on the practice exercises.

---

# Updating Course Materials

If new or updated materials are provided:

Open a terminal inside the course directory (in VS Code: `Terminal → New Terminal`) and run:

```bash
git pull
```

---

# Updating Python Packages

The course environment is centrally managed using `pyproject.toml` and `uv.lock`.

If new Python packages are added to the course, they will be provided through the course repository.

After updating the course materials:

```bash
git pull
uv sync
```

# Adding Your Own Python Packages

During the course, please do not add packages yourself. All students must have exactly the same environment.

If you want to use additional packages later for your own projects, create a separate project folder outside the course folder and use `uv` there:

```bash
uv init my_project
cd my_project
uv add <package>
```

`uv add` automatically updates `pyproject.toml` and `uv.lock` of that project.

If you share your own project with others, both files must be included:

```
pyproject.toml
uv.lock
```

---

# Important Rules

## Do not install packages using other methods

Please do not use:

```bash
pip install <package>
```

The course environment is managed automatically through:

```
pyproject.toml
```

and

```
uv.lock
```

Manual installations may cause compatibility problems.

---

## Do not delete the .venv folder

The folder:

```
.venv
```

contains your personal Python environment for this course.

---

# Troubleshooting

## Problem: "command not found" or "is not recognized"

The terminal does not know the program (`git`, `uv` or `code`).

1. Close **all** terminals and open a new one. A terminal only knows programs that were installed before it was opened.
2. If that does not help, restart the computer.
3. For `code` on macOS: see "Alternative: open VS Code from the terminal" in Step 7.

---

## Problem: "No such file or directory" or "Cannot find path"

You are in the wrong folder. Check the current folder with:

```bash
pwd
```

Go back to your home folder and into the course folder:

```bash
cd ~
cd data_science_human_biology_course_material
```

If a folder name contains spaces, put it in quotes, for example `cd "My Courses"`.

---

## Problem: `git clone` reports "destination path ... already exists"

The course folder has already been downloaded. Do not download it again; continue with `cd data_science_human_biology_course_material`.

---

## Problem: VS Code cannot find Python

Open the Command Palette:

Windows/Linux:

```
Ctrl + Shift + P
```

macOS:

```
Cmd + Shift + P
```

Select:

```
Python: Select Interpreter
```

and choose the entry that contains:

```
.venv
```

If there is no such entry, see "If no entry with `.venv` appears" in Step 8.

---

## Problem: A notebook cannot find a data file (`FileNotFoundError`)

The notebooks load their data using relative paths. Check that your copy is located at the correct depth, for example `my_work/day01/` and not directly in `my_work/`.

---

## Problem: `git pull` reports "Your local changes would be overwritten"

You have changed a file in the folder `notebooks`. Copy your changed notebook into your folder `my_work` first (see "Work in your own copy"). Then run:

```bash
git restore notebooks
git pull
```

---

## Problem: Something does not work

Try first:

```bash
uv sync
```

and restart VS Code.

If the problem persists, note:

1. Operating system:
   - Windows
   - macOS
   - Linux

2. The command you executed

3. The complete error message (a screenshot is fine)

---

# Checklist Before the Practical Course

Before the course starts, the following should be completed:

☑ VS Code installed

☑ Git installed

☑ uv installed

☑ Python VS Code extension installed

☑ Jupyter VS Code extension installed

☑ Course repository downloaded

☑ uv sync completed successfully

☑ VS Code and JupyterLab started once

☑ Test notebook executed successfully

You are now ready for the course!
