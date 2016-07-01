Issues to fix:

`apxs -cia mod_evasive20.c`

 `apxs -cia mod_evasive24.c `
`/usr/lib64/apr-1/build/libtool --silent --mode=compile gcc -std=gnu99 -prefer-pic -O2 -g -pipe -Wall -Wp,-D_FORTIFY_SOURCE=2 -fexceptions -fstack-protector --param=ssp-buffer-size=4 -m64 -mtune=generic  -DLINUX -D_REENTRANT -D_GNU_SOURCE -pthread -I/usr/include/httpd  -I/usr/include/apr-1   -I/usr/include/apr-1   -c -o mod_evasive24.lo mod_evasive24.c && touch mod_evasive24.slo`
`mod_evasive24.c: In function 'create_hit_list':`
`mod_evasive24.c:122:1: warning: no return statement in function returning non-void [-Wreturn-type]`
 `}`
 `^`
`mod_evasive24.c: In function 'destroy_hit_list':`
`mod_evasive24.c:305:1: warning: no return statement in function returning non-void [-Wreturn-type]`
 `}`
 `^`
`mod_evasive24.c: In function 'access_checker':`
`mod_evasive24.c:233:21: warning: ignoring return value of 'system', declared with attribute warn_unused_result [-Wunused-result]`
               `system(filename);`
                     `^`
`/usr/lib64/apr-1/build/libtool --silent --mode=link gcc -std=gnu99 -Wl,-z,relro,-z,now   -o mod_evasive24.la  -rpath /usr/lib64/httpd/modules -module -avoid-version    mod_evasive24.lo`
`/usr/lib64/httpd/build/instdso.sh SH_LIBTOOL='/usr/lib64/apr-1/build/libtool' mod_evasive24.la /usr/lib64/httpd/modules`
`/usr/lib64/apr-1/build/libtool --mode=install install mod_evasive24.la /usr/lib64/httpd/modules/`
`libtool: install: install .libs/mod_evasive24.so /usr/lib64/httpd/modules/mod_evasive24.so`
`libtool: install: install .libs/mod_evasive24.lai /usr/lib64/httpd/modules/mod_evasive24.la`
`libtool: install: install .libs/mod_evasive24.a /usr/lib64/httpd/modules/mod_evasive24.a`
`libtool: install: chmod 644 /usr/lib64/httpd/modules/mod_evasive24.a`
`libtool: install: ranlib /usr/lib64/httpd/modules/mod_evasive24.a`
`libtool: finish: PATH="/usr/local/sbin:/usr/local/bin:/sbin:/bin:/usr/sbin:/usr/bin:/opt/aws/bin:/root/bin:/sbin" ldconfig -n /usr/lib64/httpd/modules`
`----------------------------------------------------------------------`
`Libraries have been installed in:`
   `/usr/lib64/httpd/modules`

`If you ever happen to want to link against installed libraries`
`in a given directory, LIBDIR, you must either use libtool, and`
`specify the full pathname of the library, or use the `-LLIBDIR'`
`flag during linking and do at least one of the following:`
   `- add LIBDIR to the `LD_LIBRARY_PATH' environment variable`
     `during execution`
   `- add LIBDIR to the `LD_RUN_PATH' environment variable`
     `during linking`
   `- use the `-Wl,-rpath -Wl,LIBDIR' linker flag`
   `- have your system administrator add LIBDIR to `/etc/ld.so.conf'`

`See any operating system documentation about shared libraries for`
`more information, such as the ld(1) and ld.so(8) manual pages.`
`----------------------------------------------------------------------`
`chmod 755 /usr/lib64/httpd/modules/mod_evasive24.so`
`[activating module `evasive20' in /etc/httpd/conf/httpd.conf]`