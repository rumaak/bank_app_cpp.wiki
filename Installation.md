The installation is written only for Windows as of now.
- clone this repository

### Client
##### wxWidgets
- open `Developer command prompt for VS 2019`
- navigate to the wxWidgets library folder - `<repo_directory>\ruman\semestral_work\bank-application-client\lib\wxWidgets-3.1.4\build\msw`
- execute `nmake /f makefile.vc BUILD=release`

##### Build program
- open the project in VS 2019
- build as `Release`, `x86`

##### Run program
- run the executable

### Server
##### libcurl
- open `Developer command prompt for VS 2019`
- navigate to the libcurl library folder - `<repo_directory>\ruman\semestral_work\bank-application-server\lib\curl-7.76.0\winbuild`
- execute `Set RTLIBCFG=static`
- execute `nmake /f MakeFile.vc mode=static DEBUG=no`
- head over to `<repo_directory>\ruman\semestral_work\bank-application-server\mail_client.h` and modify `FROM`, `USER` and `PASSWORD` to some gmail account from which the server will send emails (or don't, the server will just skip sending emails)
    - note that gmail by default doesn't allow this, but this can be solved by turning on "Less secure app access" - see [here](https://support.google.com/accounts/answer/6010255?hl=en)

##### Build program
- open the project in VS 2019
- build as `Release`, `x86`

##### Run program
- run the executable
