With configuration files everyone can make their own scripts

### Libraries

```c++
using { LibraryName }
```

Examples

```c++
using { FileSystem }
using { Kernel }
```

### Executables

You access executables by embedding them into the configuration file like the following

```c++
using { exe : FileName }
```

Examples

```c++
using { exe : main }
using { exe : thor2 }
```