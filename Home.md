# Introduction to the project

## About Wiki
Welcome to the TheMind wiki, this is the official software wiki written by the TheMind Developer. In this section of the repository you'll be able to find all the information you need about the software. Including how to install it and how to play it.

## Disclaimer
**I do not own any of the rights to this game**. This is only a software inspired to Wolfgang Warsch's game called "The Mind". The public availability of this code it is meant **just for educational purposes and it is not to be modified and/or run by anyone**, especially by those who do not own a physical copy of the game. This previous sectence is not to be intended as allowing those who indeed own a physical copy of the game to download and run and compile any of the source code or the binaries provided in this repository or any modifications of them; yet specifies the severity of running the software without permission.

> [!CAUTION]
> Due to copyright restrictions, **you are only allowed to look at the code**. You are strictly **forbidden from modifying, compiling and/or running either the source code or the binaries provided in this repository** on any device unless authorized otherwise.





# Download and installation
There are **two ways** of downloading and installing the software, the first one is adaptable to every user and **needs to have g++ installed on the PC**, the **second one** is instead specific for Windows users.

### Common start
Go to the [releases section](https://github.com/the-blue-lord/TheMind/releases) of this reposiotry and download the latest release available by:
1. **Scrolling down to the bottom of the relaese you want to download**
2. **Uncollapsing the `Assets` menu**
3. **Choosing the asset you want to download and downloading**

>[!TIP]
>If you choose the latest version you may download an alfa or beta version, so check if the version is labeled as Pre-release. If it is it may have minor bugs and problems, therefore it is not recommended to downlaod that one unless you would like to contribuite to the project and report the bugs in the [issues section](https://github.com/the-blue-lord/TheMind/issues) of the repository. **Summarizing, if you would just like to play the game, download the latest non-pre-release version if existent, otherwise download the latest one**.

### First way (OS independent)
To choose the right asset you need to search for an asset called `Source Code` and select the one with the proper extension for your OS `.zip` for Windows and `.tar.gz` for Linux\
In order to install the software you need to do the following steps:
1. Extract the zip folder in the folder where you want to put the game folder (e.g. move `TheMind-1.0.0.zip` in your `Documents/` folder and extract there your zip file in order to find the game source code at `Documents/TheMind-1.0.0/client/client.cpp`)
2. Compile the code based on your OS:
    - If you have **Linux**
        1. Open the terminal
        2. Change directory to the one wich has the `themind-sfml.hpp` file
        3. Run `./linux_compilation.sh client/client.cpp client/client.out SFML-2.6.1_LX/lib SFML-2.6.1_LX/include`\
    - If you have **Windows**
        1. Install g++ compiler
        2. On the file explorer go to the folder with the file `themind-sfml.hpp`
        3. Copy the path to the folder from the path bar (double click on it)
        4. Open the command prompt
        5. Run `cd {{THE-PATH-YOU-COPIED-WITHOUT-ANY-CURLY-BRACES}}` (e.g. `cd Documents\TheMind-1.0.0\`)
        6. Run `g++ client\client.cpp -o client\client.exe -I SFML-2.6.1_WIN\include -L SFML-2.6.1_WIN\lib -lsfml-system -lsfml-network`
        7. Open the `client` folder
        8. Go to the 3<sup>rd</sup> point of the "[Second way](https://github.com/the-blue-lord/TheMind/wiki#second-way-only-windows)" section of this wiki

>[!NOTE]
>***LINUX:*** Note that no `-` arguments are request compiling because it is a bash script wich then calls the compiler\
>***LINUX:*** To comile for the server side just replace `client` with `server`

>[!TIP]
>***WINDOWS:*** Replace `client\client.cpp` and `client\client.exe` with respectively `server\server.cpp` and `server\server.exe` to install the server side application\
>***LINUX:*** To run the program change directory (`cd`) to `client/` or `server/` depending on what you want to execute and run `./client.out` or `./server.out` always based on what you want to execute

>[!WARNING]
>***LINUX:*** Moving the `*.out` binary file from it's orignal complation location may cause problems with the execution

### Second way (only Windows)
To choose the right asset first of all you do not want to downlaod the zip folder with the source code, you are searching instead for a file wich name starts by `themind-server` or `themind-client` based on weather you want to run the server or play the game on your PC as the client. Proceeding further on the filename there will be the version you are downloading, and after that the platform wich the binariy in the zip folder is compiled for (just `windows` so far) wich must be compatible with your computer.

Once you downloaded the right release zip folder do the following steps to complete the installation:
1. Extract the zip folder in the folder where you want to put the game folder (e.g. move `themind-client_v1.0.0_windows_x86-64.zip` in your `Documents\` folder and extract there your zip file in order to find the game file at `Documents\themind-client_v1.0.0_windows_x86-64\client.exe`)
2. Open the `themind-client_v1.0.0_windows_x86-64\` you just extracted
3. Right click on `client.exe` and select `Create shortcut`
4. Rename the ***shortcut*** with the name you want for the game (e.g. from `client.exe - shortcut` to `TheMind`)
5. Move the shortcut to `%ProgramData%\Microsoft\Windows\Start Menu\Programs` in order to install it for every user (you will need administrator privileges) or to `%AppData%\Microsoft\Windows\Start Menu\Programs` just for the user you are logged in as (no administrator privileges needed)

The installation is complete you should find it when you search for the app on the start menu.