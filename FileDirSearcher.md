# Namespace:  ```Core.File ```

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

```c#
    List<string> files = FileDirSearcher.GetFilePaths(@"C:\Windows\System32", SearchOption.AllDirectories).ToList;
```

```c#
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

- VB

```vb
Dim dirs As List(Of DirectoryInfo) = FileDirSearcher.GetDirs("C:\Windows\System32", SearchOption.AllDirectories).ToList
```

```vb
Dim dirs As List(Of String) = FileDirSearcher.GetDirPaths("C:\Windows\System32", SearchOption.AllDirectories).ToList
```

```vb
Dim dirs As IEnumerable(Of DirectoryInfo) = FileDirSearcher.GetDirs(dirPath:="C:\Windows\System32",
                                                                    searchOption:=SearchOption.TopDirectoryOnly,
                                                                    dirPathPatterns:={"*"},
                                                                    dirNamePatterns:={"*Microsoft*"},
                                                                    ignoreCase:=True,
                                                                    throwOnError:=True)
```

- C#

```c#
    List<DirectoryInfo> dirs = FileDirSearcher.GetDirs(@"C:\Windows\System32", SearchOption.AllDirectories).ToList;
```

```c#
     List<string> dirs = FileDirSearcher.GetDirPaths(@"C:\Windows\System32", SearchOption.AllDirectories).ToList;
```

```c#
    IEnumerable<DirectoryInfo> dirs = FileDirSearcher.GetDirs(dirPath: @"C:\Windows\System32", searchOption: SearchOption.TopDirectoryOnly, dirPathPatterns:
    {
        "*"
    }, dirNamePatterns:
    {
        "*Microsoft*"
    }, ignoreCase: true, throwOnError: true);
```

