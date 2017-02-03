**CAUTION**: these directions are outdated. Don't expect this to work. We will work on user-installability when we have time.

You're probably best off using a pre-built distribution from [the GitHub releases for this package](https://github.com/webb/niem-ndr-tools/releases). You may want to build from source if you want a more recent version, or if you want to tweak rules for your own environment.

## Building from source

Clone the package

```bash
git clone https://github.com/webb/niem-ndr-tools.git
cd niem-ndr-tools
````

Pick a root directory into which the tools should be installed. e.g., `$HOME/local`:

```bash
./configure --prefix=$HOME/local
make
make install
````

There are packages that these tools need that may or may not be installed on your system. Please let us know if the diagnostics provided by the tools aren't sufficient to clarify what you need to install on your system.

If you want to make the zip file:

```bash
./configure --prefix=$HOME/local
make -f prerequisites.mk
make
make zip
````

## Installing on Windows 7 with Cygwin
  
1. Install Cygwin. 
  
  In Cygwin, install packages:
  * git
  * make
  * curl
  * unzip
  * patch
  * stow
  * zip
  * m4
  * libxml2
  * libxslt
2. Clone the repository using git:
  
  In a Cygwin terminal:

  ```bash
cd
git clone https://github.com/webb/niem-ndr-tools.git
```
3. Build the toolset:

  Make sure you're on the Internet.

  In a Cygwin terminal:

    ```bash
cd ~/niem-ndr-tools
make all
````