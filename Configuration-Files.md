`Coming Soon`

Supported versions `1.0.16 and higher`

- [Libraries](#Libraries)
- [Executables](#Executables)
- [Functions](#Functions)

### Libraries

```c++
using { LibraryName }
```

```c++
using { FileSystem }
using { Kernel }
```

| Library | Description |
| --- | --- |
| Kernel | This library needs to be included by default |
| FileSystem | Access ressources of the FileSystem |
| VisualData | Includes the variables containing the phone data and other variables related to that |

### Executables

```c++
using { exe : FileName }
```

```c++
using { exe : main }
using { exe : thor2 }
```

### Functions

```c++
FunctioName
FunctionName [ Argument1 : Argument1Content ]
FunctionName [ Argument1 : Argument1Content | Argument2 : Argument2Content ]
```

```c++
ShowPhoneInfo
ShowPhoneInfo [ SaveFileTo : "C:\phoneInfo.txt" ]
UnlockBootloader [ ffuFilePath : VisualData.ffuFilePath | edeFilePath = VisualData.edeFilePath | edpFilePath = VisualData.edpFilePath ]
```