# Chapter 1: A Tutorial Introduction

## Setup

### Step 1: Install MinGW

To compile C programs on Windows with MinGW, download it from [MinGW on SourceForge](https://sourceforge.net/projects/mingw/) and install it with the basic packages.

### Step 2: Add MinGW to the `Path` Environment Variable

After installing MinGW, add its `bin` folder to your `Path` environment variable:

1. Press **Start** and search for **Environment Variables**. The **System Properties** window will appear.
2. In **System Properties**, open the **Advanced** tab and select **Environment Variables**.
3. In the **User variables** section, select `Path`, then select **Edit**.
4. Select **New** and enter the MinGW `bin` folder location. The default location is `C:\MinGW\bin`.
5. Select **OK** in each window to apply the changes.

### Step 3: Prepare Visual Studio Code

Visual Studio Code is ready to use. Write your program and select the **Play** button in the top-right corner to run it.

For a better C development experience, install these extensions:

1. [C/C++ Extension Pack](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools-extension-pack)
2. [Code Runner](https://marketplace.visualstudio.com/items?itemName=formulahendry.code-runner)

## Compiling and Running from a Terminal

### Unix

On a Unix system, compile the source file with:

```sh
cc hello.c
```

This creates an executable named `a.out`. Run it from the current directory with:

```sh
./a.out
```

### Windows

On Windows, you can run a program with the **Play** button in Visual Studio Code. To compile it from a terminal, open PowerShell or Command Prompt and run:

```powershell
gcc hello.c
```

This creates an executable named `a.exe`. In PowerShell, run it with:

```powershell
.\a.exe
```

In Command Prompt, run it with:

```cmd
a.exe
```

To choose a different executable name, use the `-o` option:

```powershell
gcc hello.c -o hello.exe
```

This creates `hello.exe` instead of `a.exe`.

In this command:

- `gcc` invokes the C compiler.
- `hello.c` is the source file to compile.
- `-o` specifies the name of the output file.
- `hello.exe` is the name of the compiled executable.
