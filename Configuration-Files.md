`Coming Soon`

Supported versions `1.0.16 and higher`

- [Libraries](#Libraries)
- [Executables](#Executables)

### Libraries

```c++
using { LibraryName }
```

**Examples**

```c++
using { FileSystem }
using { Kernel }
```

### Executables

**Description**

You access executables by embedding them into the configuration file like the following

**Definition**

```c++
using { exe : FileName }
```

**Examples**

```c++
using { exe : main }
using { exe : thor2 }
```