## Installing on Windows 7 with Cygwin
  
1. Install Cygwin. 
  
  In Cygwin, install packages:
  * git
  * make
  * curl
  * unzip
  * patch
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
