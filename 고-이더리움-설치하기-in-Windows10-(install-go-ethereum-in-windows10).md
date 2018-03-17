1. install chocolatey(https://chocolatey.org/install) <br/>
    1.1. run CMD  with administrator privileges <br/>
    1.2. write this code
 ```
@"%SystemRoot%\System32\WindowsPowerShell\v1.0\powershell.exe" -NoProfile -InputFormat None -ExecutionPolicy Bypass -Command "iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))" && SET "PATH=%PATH%;%ALLUSERSPROFILE%\chocolatey\bin"
```


2. install go lang (https://golang.org/doc/install) <br/>
    2.1. install .msi <br/>
    2.2. run

3. install solidity <br/>
    3.1. install visual studio code <br/>
      3.1.1. case in homepage download (https://code.visualstudio.com/) <br/>
      3.1.2. case using choco <br/>
      3.1.2.1. run CMD with administrator privileges <br/>
      3.1.2.2. write <br/>
``` choco install VisualstudioCode -y ```

    3.2. run visual studio code  <br/>
    3.3. click extension icon or ctrl + shift + x   <br/>
    3.4. search solidity and install <br/>

4. clone ethereum <br/>
    4.1. **path is GOPATH/src/github.com/ethereum/** << important <br/>
      4.1.1. if you get error "gcc":executable file not found in %PATH%, install MinGW (https://sourceforge.net/projects/mingw-w64/?source=typ_redirect) <br/>
      4.1.2. configure environment variable <br/>
    4.2. go install -v ./...
