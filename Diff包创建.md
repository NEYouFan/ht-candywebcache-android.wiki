# Diff包创建


1.无压缩、无property zip包创建

可以使用如下的命令来为整个webapp创建无压缩、无property的zip包：

```
NetEasedeiMac-2:web_app netease$ zip -r -0 -X web_app_old.zip web_app_old
```

2.Diff包创建

bsdiff 用法：

```
bsdiff: usage: bsdiff oldfile newfile patchfile
```

如：

```
NetEasedeiMac-2:web_app netease$ bsdiff web_app_old.zip web_app_new.zip web_app_zip.diff
```

3.bsdiff工具的编译及安装

bsdiff github repo主页：https://github.com/mendsley/bsdiff

(1). 下载bsdiff代码

```
NetEasedeiMac-2:bsdiff_origin netease$ git clone https://github.com/mendsley/bsdiff.git
Cloning into 'bsdiff'...
remote: Counting objects: 224, done.
remote: Total 224 (delta 0), reused 0 (delta 0), pack-reused 224
Receiving objects: 100% (224/224), 52.42 KiB | 0 bytes/s, done.
Resolving deltas: 100% (86/86), done.
Checking connectivity... done.
NetEasedeiMac-2:bsdiff_origin netease$ ls
bsdiff
```

(2). 编译bsdiff工具

```
NetEasedeiMac-2:bsdiff_origin netease$ cd bsdiff/
NetEasedeiMac-2:bsdiff netease$ ls
LICENSE			Makefile.am		autogen.sh		bsdiff.h		bspatch.h
Makefile-bsdiff.am	README.md		bsdiff.c		bspatch.c		configure.ac
NetEasedeiMac-2:bsdiff netease$ ./autogen.sh 
configure.ac:11: installing './compile'
configure.ac:8: installing './install-sh'
configure.ac:8: installing './missing'
Makefile.am: installing './INSTALL'
Makefile.am: installing './depcomp'
NetEasedeiMac-2:bsdiff netease$ ./configure 
checking for a BSD-compatible install... /usr/local/bin/ginstall -c
checking whether build environment is sane... yes
checking for a thread-safe mkdir -p... /usr/local/bin/gmkdir -p
checking for gawk... gawk
checking whether make sets $(MAKE)... yes
checking whether make supports nested variables... yes
checking for gcc... gcc
checking whether the C compiler works... yes
checking for C compiler default output file name... a.out
checking for suffix of executables... 
checking whether we are cross compiling... no
checking for suffix of object files... o
checking whether we are using the GNU C compiler... yes
checking whether gcc accepts -g... yes
checking for gcc option to accept ISO C89... none needed
checking whether gcc understands -c and -o together... yes
checking for style of include used by make... GNU
checking dependency style of gcc... gcc3
checking for BZ2_bzReadOpen in -lbz2... yes
checking how to run the C preprocessor... gcc -E
checking for grep that handles long lines and -e... /usr/bin/grep
checking for egrep... /usr/bin/grep -E
checking for ANSI C header files... yes
checking for sys/types.h... yes
checking for sys/stat.h... yes
checking for stdlib.h... yes
checking for string.h... yes
checking for memory.h... yes
checking for strings.h... yes
checking for inttypes.h... yes
checking for stdint.h... yes
checking for unistd.h... yes
checking fcntl.h usability... yes
checking fcntl.h presence... yes
checking for fcntl.h... yes
checking limits.h usability... yes
checking limits.h presence... yes
checking for limits.h... yes
checking stddef.h usability... yes
checking stddef.h presence... yes
checking for stddef.h... yes
checking for stdint.h... (cached) yes
checking for stdlib.h... (cached) yes
checking for string.h... (cached) yes
checking for unistd.h... (cached) yes
checking for int64_t... yes
checking for off_t... yes
checking for size_t... yes
checking for uint8_t... yes
checking for stdlib.h... (cached) yes
checking for GNU libc compatible malloc... yes
checking for memset... yes
checking that generated files are newer than configure... done
configure: creating ./config.status
config.status: creating Makefile
config.status: creating config.h
config.status: executing depfiles commands
NetEasedeiMac-2:bsdiff netease$ make 
/Applications/Xcode.app/Contents/Developer/usr/bin/make  all-am
gcc -DHAVE_CONFIG_H -I.    -DBSDIFF_EXECUTABLE -g -O2 -MT bsdiff-bsdiff.o -MD -MP -MF .deps/bsdiff-bsdiff.Tpo -c -o bsdiff-bsdiff.o `test -f 'bsdiff.c' || echo './'`bsdiff.c
mv -f .deps/bsdiff-bsdiff.Tpo .deps/bsdiff-bsdiff.Po
gcc -DBSDIFF_EXECUTABLE -g -O2   -o bsdiff bsdiff-bsdiff.o  -lbz2 
gcc -DHAVE_CONFIG_H -I.    -DBSPATCH_EXECUTABLE -g -O2 -MT bspatch-bspatch.o -MD -MP -MF .deps/bspatch-bspatch.Tpo -c -o bspatch-bspatch.o `test -f 'bspatch.c' || echo './'`bspatch.c
mv -f .deps/bspatch-bspatch.Tpo .deps/bspatch-bspatch.Po
gcc -DBSPATCH_EXECUTABLE -g -O2   -o bspatch bspatch-bspatch.o  -lbz2 
NetEasedeiMac-2:bsdiff netease$ ls
AUTHORS			Makefile		README			bsdiff			bspatch-bspatch.o	config.h.in		depcomp
COPYING			Makefile-bsdiff.am	README.md		bsdiff-bsdiff.o		bspatch.c		config.log		install-sh
ChangeLog		Makefile.am		aclocal.m4		bsdiff.c		bspatch.h		config.status		missing
INSTALL			Makefile.in		autogen.sh		bsdiff.h		compile			configure		stamp-h1
LICENSE			NEWS			autom4te.cache		bspatch			config.h		configure.ac
```

(3). 安装bsdiff工具

```
NetEasedeiMac-2:bsdiff netease$ sudo make install
Password:
 /usr/local/bin/gmkdir -p '/usr/local/bin'
  /usr/local/bin/ginstall -c bsdiff bspatch '/usr/local/bin'
make[1]: Nothing to be done for `install-data-am'.
```