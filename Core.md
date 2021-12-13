# Namespace:  ```Core.File ```

- [FileDirSearcher](#FileDirSearcher)
  - [Get Files](#Get-Files)
  - [Get Folders](#Get-Folders)
- [](#usage)

***

# FileDirSearcher

Searchs for files and directories . It has many useful options, which make this an indispensable class.

# Get Files

- VB

```vb
Dim files As List(Of FileInfo) = FileDirSearcher.GetFiles("C:\Windows\System32", SearchOption.AllDirectories).ToList
```

```vb
Dim files As List(Of String) = FileDirSearcher.GetFilePaths("C:\Windows\System32", SearchOption.AllDirectories).ToList
```

```vb
Dim files As IEnumerable(Of FileInfo) = FileDirSearcher.GetFiles(dirPath:="C:\Windows\System32",
                                                                 searchOption:=SearchOption.TopDirectoryOnly,
                                                                 fileNamePatterns:={"*"},
                                                                 fileExtPatterns:={"*.dll", "*.exe"},
                                                                 ignoreCase:=True,
                                                                 throwOnError:=True)
```

- C#

```c#
    List<FileInfo> files = FileDirSearcher.GetFiles(@"C:\Windows\System32", SearchOption.AllDirectories).ToList;
```

```vb
    List<string> files = FileDirSearcher.GetFilePaths(@"C:\Windows\System32", SearchOption.AllDirectories).ToList;
```

```vb
  IEnumerable<FileInfo> files = FileDirSearcher.GetFiles(dirPath: @"C:\Windows\System32", searchOption: SearchOption.TopDirectoryOnly, fileNamePatterns:
    {
        "*"
    }, fileExtPatterns:
    {
        "*.dll",
        "*.exe"
    }, ignoreCase: true, throwOnError: true);
```

# Get Folders


***

