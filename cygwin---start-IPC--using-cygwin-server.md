

https://book.huihoo.com/cygwin-user-guide/using-cygserver.html
https://cygwin.com/cygwin-ug-net/using-cygserver.html

run as administrator to configure cygwin server

[Error "Function not implemented" in semget using cygwin](https://stackoverflow.com/questions/68198857/error-function-not-implemented-in-semget-using-cygwin)


Use cygcheck to find the package:

$ cygcheck -p bin/cygrunsrv
Found 4 matches for bin/cygrunsrv
...
cygrunsrv-1.62-1 - cygrunsrv: NT/W2K service initiator (installed binaries and support files)

so you need to install the cygrunsrv package

After the installation and configuration of cygserver, you can run it with:

$ cygrunsrv -S cygserver
and with your program

$ gcc -Wall prova.c -o prova

$ ./prova.exe
ID = 65536

$ ./prova.exe
ID = 65537



