# Chapter 1: A Tutorial Introduction

### Setup
**Step 1:** 
To run C programs, MinGW is requied. Click here to download -> [MinGW](https://sourceforge.net/projects/mingw/)
Download MinGW and install it with the basic packages.

**Step 2:**
Once MinGW is installed add environment variable path for MinGW bin folder. Follow the steps below:
1. Press Start and search "Environment Variable". System Properties PopUp will apperar. 
2. In System Properties, Go to Advance Tab and click "Environment Variable" button below. New PopUp will appear for Environment Variable.
3. Double Click on Path variable in the User Variables table to open new PopUp for Edit Environment Variable and click on "New" button.
4. Paste MinGW bin folder location, by default at `C:\MinGW\bin`. 
5. Click Ok in all the PopUps to apply setting.
6. You are good to go.

**Step 3:**
The VS code is ready to use. Write a code and run it using the Play button at the top right to run the code. 

Install following extensions as well for coding experience. 
1. [C/C++ Extension Pack](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools-extension-pack)
2. [Code Runner](https://marketplace.visualstudio.com/items?itemName=formulahendry.code-runner)



## Code Runing using Terminal

In UNIX System, to compile the code the command used is

```powershell
cc hello.c
```

which gives `a.out` compiled file, which can be run in the terminal of UNIX by directly running the file
```powershell
a.out
```

But we will be using Windows for out coding and compilation. 
In Windows, we can either run the code directly using the Play button in the top right of VS code. But if using terminal to compile code, use the below mentioned way.

In terminal, Powershell/Command Prompt, to compile the C code, use the following command
```cmd
gcc hello.c
```

this creates `a.exe` file. you can run this file directly in the terminal to get the output of the code. 
```cmd
a.exe
```

Using `gcc hello.c` creates `a.exe` file by default in the Windows. If you want a specific file name, run the command
```cmd
gcc hello.c -o hello.exe
```

This creates `hello.exe file` instead of `a.exe`

In the command above
- gcc : use the C compiler
- hello.c : Compile the file hello.c (Source file)
- -o : Specify the compiled file name
- hello.exe : The compiled file name
