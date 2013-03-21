Currently, mruby compiles and runs under the platforms reported hereafter.

**Note**: this is not an exhaustive list: if your preferred system is missing in the table, add it!

|SHA      |OS                 |CPU          |Toolchain          |Compiles|
|---------|-------------------|-------------|-------------------|--------|
|cb8b4691 |Apple OS X 10.7    |Unknown      |Xcode 4.3          |YES     |
|cb8b4691 |Apple OS X 10.8    |Unknown      |Xcode 4.4          |YES     |
|cb8b4691 |Debian Linux 6.0.3 |Unknown      |GCC 4.5            |YES     |
|cb8b4691 |Ubuntu Linux 12.04 |Unknown      |GCC 4.5            |YES     |
|cb8b4691 |Ubuntu Linux 12.04 |Unknown      |GCC 4.6.3          |YES     |
|4c01f002 |Archlinux          |Unknown      |GCC 4.7.0          |YES     |
|59da9f6  |FreeBSD 9.0-STABLE |Unknown      |GCC 4.2.1          |YES     |
|59da9f6  |FreeBSD 9.0-STABLE |Unknown      |Clang 3.0          |YES     |
|unknown  |Win7               |Unknown      |MinGW64            |YES     |
|3e1dd77b |OpenSUSE 12.2      |Intel i5-2410|GCC 4.7            |YES     |
|3e1dd77b |OpenSUSE 12.2      |Intel i5-2410|Solaris Studio 12.3|NO      |
|75dd4a5a |Win XP / Cygwin    |Q6600        |GCC + Android NDK  |YES     |

## Building on Cygwin ## 
Building on Cygwin is not well supported, because of the way paths are treated (slash vs. backslash, /cygdrive/c/ vs. C:\, etc.) However, some users successfully built under Cygwin.

The key is to set up the NDK environment like so:

```export ANDROID_STANDALONE_TOOLCHAIN=\`cygpath -w /tmp/android-14-toolchain\```

After this, it should build if you run `make`.
