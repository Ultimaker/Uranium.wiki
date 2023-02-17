> We are currently in the process of switch our builds <br>
> and pipelines to an approach which uses **[Conan]** and <br>
> pip to manage our dependencies, which are stored <br>
> on our **JFrog Artifactory** server and in the pypi.org.
>
> *Not everything has been fully ported yet, so bare with us.*


## Related

If you want to develop Cura with Uranium see the **[Cura Wiki][Cura From Source]**. 

**[Conan]** is a Python program and can be installed using pip. <br>
If you have never used it read their **[Documentation][Conan Docs]** which <br>is quite extensive and well maintained.



# System Requirements

-   CMake 3.20+
-   Conan 1.48+
-   Python 3.6+
-   Ninja 1.10+
-   venv



## ![Badge Windows]

*Execution from the **Powershell** is preferred.*


-   Visual Studio with MSVC 2019+
 

### ![Badge Ubuntu]   ![Badge Debian]   ![Badge Arch]   ![Badge Manjaro]

-   autoreconf
-   glibc 2.28+
-   gcc-9+



### ![Badge MacOS]

**M1 Mac** *users have to follow the build* *instructions using a **Rossetta** terminal.*

*It is recommended to install* *the dependencies with **brew**.*

-   apple-clang-9.0+
-   xcode 11.4+
-   automake
-   altool



# Building
## Configuring Conan

```shell
pip install conan --upgrade
conan config install https://github.com/ultimaker/conan-config.git
conan profile new default --detect --force
```

Community developers would have to remove the <br>
Conan cura repository because it requires credentials. 

Ultimaker developers need to request an <br>
account for our JFrog Artifactory server at IT.

```shell
conan remote remove cura
```

<br>

## Clone Uranium

```shell
git clone https://github.com/Ultimaker/Uranium.git
cd Uranium
```

<br>

## Environment Initialization

*Initializing the Virtual Python Development Environment.*

Install the dependencies for the development environment and initialize <br>
a virtual Python environment. Execute the following command in the root <br>
directory of the Cura repository.

```shell
conan install .             \
    --build=missing         \
    -o cura:devtools=True   \
    -g VirtualPythonEnv
```

<br>

## Running Tests

### Linux / MacOS

```shell
source venv/bin/activate
cd tests
pytest
```

### Windows

```powershell
.\venv\Scripts\activate.ps1
cd tests
pytests
```


# Developing Uranium <br> In Editable Mode

This is useful if you want to develop Cura but don't want to have to conan install after every change to Uranium. 
This will point Cura to your local copy of Uranium instead of the one in the .conan folder. 

You can use your local development repository downsteam by adding it as an editable mode package, which also means that you can test it in a consuming project without creating
a new package for this project every time.


```shell
conan editable add . \
    uranium/<version>@<username>/<channel>
```


Then in your downsteam project's ( Cura ) root directory <br>
override the package with your editable mode package.  

```shell
conan install .     \
    -build=missing  \
    --update        \
    --require-override=uranium/<version>@<username>/<channel>
```

<br>


<!----------------------------------------------------------------------------->

[Packaging]: Packaging.md
[Building]: Building.md


<!---------------------------------[ Buttons ]--------------------------------->

[Button Packaging]: https://img.shields.io/badge/Packaging-458cb5?style=for-the-badge&logoColor=white&logo=GitLFS
[Button Building]: https://img.shields.io/badge/Building-629944?style=for-the-badge&logoColor=white&logo=CurseForge



<!----------------------------------------------------------------------------->

[Cura From Source]: https://github.com/Ultimaker/Cura/wiki/Getting-Started
[Conan Docs]: https://docs.conan.io/en/latest/index.html
[Conan]: https://conan.io/

<!---------------------------------[ Badges ]---------------------------------->

[Badge Windows]: https://img.shields.io/badge/Windows-10+-0062ad.svg?style=for-the-badge&labelColor=0078D6&logoColor=white&logo=Windows
[Badge Manjaro]: https://img.shields.io/badge/Manjaro-289044.svg?style=for-the-badge&labelColor=35BF5C&logoColor=white&logo=Manjaro
[Badge Debian]: https://img.shields.io/badge/Debian-7d1627.svg?style=for-the-badge&labelColor=A81D33&logoColor=white&logo=Debian
[Badge Ubuntu]: https://img.shields.io/badge/Ubuntu-b44019.svg?style=for-the-badge&labelColor=E95420&logoColor=white&logo=Ubuntu
[Badge Arch]: https://img.shields.io/badge/Arch-116b98.svg?style=for-the-badge&labelColor=1793D1&logoColor=white&logo=ArchLinux
[Badge MacOS]: https://img.shields.io/badge/MacOS-10.15+-666666.svg?style=for-the-badge&labelColor=7d7d7d&logoColor=white&logo=Apple


