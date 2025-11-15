# QTcreate_Guide

````markdown
# Qt Creator on Windows – Beginner’s Guide

A step-by-step guide you can use directly as a `README.md` on GitHub.

---

## 1. What Is Qt Creator?

**Qt Creator** is the official IDE for building applications with the **Qt framework** (C++ and QML). It offers:

- Smart C++/QML code editor  
- Project and build management  
- Drag-and-drop GUI designer  
- Integrated debugger  
- Cross-platform support (Windows, macOS, Linux)

This guide focuses on **Windows**.

---

## 2. Requirements

Before installing, make sure you have:

- **Windows 10 or 11** (64-bit recommended)  
- At least **8 GB RAM** (16 GB ideal)  
- **10–20 GB free disk space**  
- Internet connection (to download Qt and tools)

### 2.1 C++ Compiler Options

Qt uses C++, so you need a compiler. Common choices:

1. **MinGW (beginner-friendly)**
   - Comes with Qt via the installer.
   - Easy to set up.

2. **MSVC (Microsoft Visual C++ – advanced)**
   - Installed via **Visual Studio** or **Build Tools for Visual Studio**.
   - Choose the workload: **Desktop development with C++**.

> If you are just starting out, use **MinGW** through the Qt installer.

---

## 3. Installing Qt and Qt Creator on Windows

### 3.1 Download the Qt Online Installer

1. Go to the official Qt website.
2. Download the **Qt Online Installer for Windows** (`.exe`), typically named like:

   ```text
   qt-unified-windows-x64-online.exe
````

### 3.2 Run the Installer

1. Double-click the downloaded `.exe` file.
2. Allow it to run when Windows asks via SmartScreen/UAC.
3. Log in with your **Qt account** (create a free one if needed).
4. Accept the **Open Source** license (or commercial if applicable).

### 3.3 Choose Install Location

Pick a folder such as:

```text
C:\Qt
```

Avoid unusual paths or special characters.

### 3.4 Select Components

On the **Select Components** screen, choose at least:

* A **Qt version** (for example, `Qt 6.x.x`)

  * Under that version, select:

    * `MinGW 64-bit` (recommended for beginners), **or**
    * A matching MSVC kit (for example, `MSVC 2019 64-bit`)
* **Qt Creator** (the IDE itself)
* Optional: Documentation, Examples, Additional Tools

**Minimum setup for new users:**

* `Qt 6.x.x` → `MinGW 64-bit`
* `Qt Creator`

### 3.5 Install

1. Click **Next** → **Install**.
2. Wait for the components to download and install.
3. Leave **Run Qt Creator** checked and click **Finish**.

---

## 4. First Launch of Qt Creator

When Qt Creator opens:

1. It might ask about usage statistics → choose as you prefer.
2. It scans for installed **Kits** (Qt version + compiler + debugger).

To verify:

* Go to **Tools → Options… → Kits**.
* Ensure you see a kit like:

  * `Desktop Qt 6.x.x MinGW 64-bit`

If **no kits** show, you likely:

* Didn’t install a Qt version, or
* Don’t have a compiler installed.

In that case:

* Re-run the Qt installer and add a Qt version + MinGW/MSVC.
* Restart Qt Creator.

---

## 5. Creating Your First Qt Project

We’ll create a basic desktop GUI app using **Qt Widgets**.

### 5.1 New Project Wizard

1. Go to **File → New File or Project…**
2. In the left panel, choose:
   **Projects → Applications → Qt Widgets Application**
3. Click **Choose…**
4. Enter a **Project Name** (for example, `HelloQt`) and a **Location**.
5. Click **Next**.

### 5.2 Select a Kit

On the **Kits** page:

1. Select your desktop kit (for example, `Desktop Qt 6.x.x MinGW 64-bit`).
2. Click **Next**.

### 5.3 Class Information

Keep defaults for now:

* **Class name**: `MainWindow`
* **Base class**: `QMainWindow`

Click **Next** until you reach **Finish**, then click **Finish**.

Qt Creator will generate a simple starter project.

---

## 6. Project Structure Overview

A typical Qt Widgets project looks like this:

```text
HelloQt/
 ├─ CMakeLists.txt or HelloQt.pro   # Build configuration (CMake or qmake)
 ├─ main.cpp                        # Application entry point
 ├─ mainwindow.h                    # Main window class declaration
 ├─ mainwindow.cpp                  # Main window implementation
 └─ mainwindow.ui                   # UI definition (drag & drop form)
```

Qt Creator will open some of these files automatically.

---

## 7. Designing the UI with Qt Designer

### 7.1 Open the Form Designer

1. In the **Projects** pane, double-click `mainwindow.ui`.
2. Qt switches to **Design** mode and shows a window mockup.

### 7.2 Add a Button

1. On the left, find the **Widget Box**.
2. Drag a **Push Button** onto the window.
3. On the right, in the **Properties** panel:

   * Set **objectName** → `pushButton`
   * Set **text** → `Click me!`

### 7.3 Save the Form

* Press **Ctrl+S** or go to **File → Save All**.

---

## 8. Connecting a Button to Code

Let’s make the button show a message when clicked.

### 8.1 Open `mainwindow.cpp`

In the **Projects** pane:

* Double-click `mainwindow.cpp`.

You’ll see something like:

```cpp
#include "mainwindow.h"
#include "ui_mainwindow.h"

MainWindow::MainWindow(QWidget *parent)
    : QMainWindow(parent)
    , ui(new Ui::MainWindow)
{
    ui->setupUi(this);
}

MainWindow::~MainWindow()
{
    delete ui;
}
```

### 8.2 Add an Action on Click

Modify the constructor to connect the button:

```cpp
#include "mainwindow.h"
#include "ui_mainwindow.h"
#include <QMessageBox>

MainWindow::MainWindow(QWidget *parent)
    : QMainWindow(parent)
    , ui(new Ui::MainWindow)
{
    ui->setupUi(this);

    // When the button is clicked, show a message box
    connect(ui->pushButton, &QPushButton::clicked, this, [this]() {
        QMessageBox::information(this, "Hello", "Hello from Qt!");
    });
}

MainWindow::~MainWindow()
{
    delete ui;
}
```

Save the file.

---

## 9. Building and Running the Application

### 9.1 Build

* Click the **hammer icon**, or
* Use **Build → Build Project "HelloQt"**

If everything is set up correctly, the build should succeed.

### 9.2 Run

* Click the **green play button**, or
* Use **Build → Run**

A window will open with your `Click me!` button.
Clicking it should show a **Hello** message box.

🎉 **You’ve just built your first Qt GUI app on Windows!**

---

## 10. `main.cpp` Reference

Here’s what a typical `main.cpp` looks like:

```cpp
#include <QApplication>
#include "mainwindow.h"

int main(int argc, char *argv[])
{
    QApplication a(argc, argv);
    MainWindow w;
    w.show();
    return a.exec();
}
```

You usually don’t need to change this much for small apps.

---

## 11. Opening an Existing Qt Project

If you ever clone or download a Qt project:

1. Open Qt Creator.
2. Go to **File → Open File or Project…**
3. Select the `.pro` (qmake) or `CMakeLists.txt` (CMake) file.
4. Choose a **Build directory** (a separate `build` folder is recommended).
5. Select a **Kit** when asked.
6. Click **Configure Project**, then **Build** and **Run** as usual.

---

## 12. Useful Qt Creator Shortcuts

Some handy default shortcuts:

* **Ctrl + N** – New file/project
* **Ctrl + O** – Open file/project
* **Ctrl + S** – Save file
* **Ctrl + Shift + S** – Save all
* **Ctrl + R** – Run
* **Ctrl + B** – Build
* **F5** – Start debugging
* **Ctrl + /** – Comment/uncomment line
* **F4** – Switch between **Editor** and **Design** modes

---

## 13. Common Issues and Fixes

### 13.1 No Kit Found

**Symptoms:**

* Error messages like:

  > “No suitable kits found”
  > “No compiler set in kit”

**Fix:**

* Re-run the Qt installer and ensure:

  * A Qt version (for example, Qt 6.x MinGW 64-bit) is installed.
  * The MinGW or MSVC tools are installed.
* Restart Qt Creator, then check **Tools → Options → Kits**.

### 13.2 Build Fails Due to Missing Compiler

**Symptoms:**

* Errors complaining about `cl.exe` or `g++` not found.

**Fix:**

* If using MinGW:

  * Ensure you installed the MinGW kit in the Qt installer.
* If using MSVC:

  * Install **Visual Studio** or **Build Tools** with
    **Desktop development with C++** workload.

### 13.3 Application Crashes on Another PC

If you copy only the `.exe` to another Windows machine, it may not run:

* Use `windeployqt` to bundle all necessary Qt DLLs.
* This is a deployment topic – more advanced but important later.

---

## 14. Next Steps

Once you’re comfortable with the basics:

* Explore **Qt Quick / QML** for modern, fluid UIs.
* Learn more about:

  * **Signals and Slots**
  * Layouts (vertical, horizontal, grid)
  * Dialogs and menus
* Read the official Qt docs and follow sample projects.
* Try:

  * Adding menus and toolbars.
  * Using **QTimer**, **QFile**, and other core Qt classes.
  * Building **Release** vs **Debug** versions.

---

## 15. Summary

In this guide, you learned how to:

* Install **Qt + Qt Creator** on Windows
* Configure and verify **Kits**
* Create your **first Qt Widgets project**
* Design a UI using the built-in **form designer**
* Connect a button to code and show a message box
* Build and run the application

