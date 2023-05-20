## Prerequisites

1) [Install Git](#install-git)
1) [Install the Toolchain](#install-the-toolchain)

### Install Git

#### Linux

##### Debian / Ubuntu

```shell
sudo apt update
sudo apt install git
```

##### Fedora

```shell
sudo dnf install git
```

#### Windows

##### GUI

Download and install the latest Git version from https://git-scm.com/download/win.

##### CLI

```powershell
winget install --id Git.Git -e --source winget
```

### Install the Toolchain

#### Linux

##### Debian / Ubuntu

```shell
sudo apt update
sudo apt install build-essential \
  cmake \
  gcc-arm-none-eabi \
  libnewlib-arm-none-eabi \
  libstdc++-arm-none-eabi-newlib
```

##### Fedora

```shell
sudo dnf install gcc-arm-linux-gnu \
  arm-none-eabi-gcc-cs-c++ \
  arm-none-eabi-gcc-cs \
  arm-none-eabi-binutils \
  arm-none-eabi-newlib
```

#### Windows

Download and install:

- [ARM GNU Toolchain](https://developer.arm.com/tools-and-software/open-source-software/developer-tools/gnu-toolchain/gnu-rm/downloads)
- [CMake](https://cmake.org/download/)
- [Build Tools for Visual Studio 2019](https://visualstudio.microsoft.com/downloads/#build-tools-for-visual-studio-2019)
- [Python 3.9](https://www.python.org/downloads/windows/)

### Create a new project from the template

#### Using GitHub templates

See [Creating a repository from a template] for more detailed instructions.

##### GitHub - Web

1) Go to the RP2040 Project Template repository page [GitHub repository].
1) Above the file list, click `Use this template`.
1) Select `Create a new repository`.<br/>
   ![Use this template button][template-button]
1) Use the `Owner` dropdown menu to select the account you want to own the repository.
   ![Screenshot of the owner menu for a new GitHub repository][repository-owner]
1) Type a name for your repository, and an optional description.
   ![Screenshot of a the first step in creating a GitHub repository][repository-name]
1) Choose a repository visibility. For more information, see "[About repositories]".
1) Leave `Include all branches` unchecked.
   We use other branches for development od future versions of the template.
1) Optionally, if the personal account or organization in which you're creating 
   uses any GitHub Apps from GitHub Marketplace,
   select any apps you'd like to use in the repository.
1) Click `Create repository from template`.

##### GitHub - CLI

See [gh repo create] manual for more information.

```shell
gh repo create <name> --template tomas-pecserke/rp2040-project-template [flags]

# Examples:
# gh repo create rp2040_example --template tomas-pecserke/rp2040-project-template --private --clone
```

#### Using git clone

1) Clone the repository.
```shell
git clone <project_path> https://github.com/tomas-pecserke/rp2040-project-template
```
2) Delete `.git` directory.

#### Using source code ZIP archive

1) Download the source code ZIP form [the latest release](https://github.com/tomas-pecserke/rp2040-project-template/releases/latest).
1) Extract the ZIP archive to the project path.

[GitHub repository]: https://github.com/tomas-pecserke/rp2040-project-template
[Creating a repository from a template]: https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-repository-from-a-template
[About repositories]: https://docs.github.com/en/repositories/creating-and-managing-repositories/about-repositories#about-repository-visibility
[gh repo create]: https://cli.github.com/manual/gh_repo_create

[template-button]: https://docs.github.com/assets/cb-77734/mw-1440/images/help/repository/use-this-template-button.webp
[repository-owner]: https://docs.github.com/assets/cb-26658/mw-1440/images/help/repository/create-repository-owner.webp
[repository-name]: https://docs.github.com/assets/cb-61138/mw-1440/images/help/repository/create-repository-name.webp