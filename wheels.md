# Build summary
Generated on Fri Apr 14 09:44:01 UTC 2023
| | win<br>(amd64) |
| --- | :---: |
| CPython 3.10 | [:x:](https://github.com/kgd-al/abrain/wiki/wheels/##cp310-win_amd64) |

<details><summary>Matrix build log</summary><p>
Input lines:
cp310-win_amd64|CPython 3.10|win<br>(amd64)|1
Processed as:
d[CPython 3.10][win<br>(amd64)] = 1; r[CPython 3.10] = 1; c[win<br>(amd64)] = 1; b[CPython 3.10][win<br>(amd64)] = cp310-win_amd64CPython 3.10 win<br>(amd64) 1 [:x:](https://github.com/kgd-al/abrain/wiki/wheels/##cp310-win_amd64)
</p></details>
Successfully built 0% of wheels

## Unsuccessful builds:
|     | Build | Error |
| :-: | :---- | ----- |
| :x: | [cp310-win_amd64](https://github.com/kgd-al/abrain/wiki/wheels/#cp310-win_amd64) | Command pytest D:\a\abrain\abrain/tests -ra --small-scale --test-evolution -k test_empty_perceptrons -s failed with code 1. None |

### Details:
#### cp310-win_amd64
  D:\a\abrain\abrain\src\abrain\_cpp\phenotype\../misc/point.hpp(67,26): warning C4244: '=': conversion from 'float' to '_Ty', possible loss of data [D:\a\abrain\abrain\build\temp.win-amd64-cpython-310\Release\abrain._cpp\_cpp.vcxproj]
  D:\a\abrain\abrain\src\abrain\_cpp\phenotype\ann.cpp(155,69): warning C4267: '=': conversion from 'size_t' to 'uint', possible loss of data [D:\a\abrain\abrain\build\temp.win-amd64-cpython-310\Release\abrain._cpp\_cpp.vcxproj]
  D:\a\abrain\abrain\src\abrain\_cpp\phenotype\ann.cpp(167,25): warning C4267: '+=': conversion from 'size_t' to 'uint', possible loss of data [D:\a\abrain\abrain\build\temp.win-amd64-cpython-310\Release\abrain._cpp\_cpp.vcxproj]
  D:\a\abrain\abrain\src\abrain\_cpp\phenotype\../misc/point.hpp(67,26): warning C4244: '=': conversion from 'float' to '_Ty', possible loss of data [D:\a\abrain\abrain\build\temp.win-amd64-cpython-310\Release\abrain._cpp\_cpp.vcxproj]
  D:\a\abrain\abrain\src\abrain\_cpp\phenotype\eshn.cpp(45,38): warning C4244: '+=': conversion from 'double' to 'float', possible loss of data [D:\a\abrain\abrain\build\temp.win-amd64-cpython-310\Release\abrain._cpp\_cpp.vcxproj]
  D:\a\abrain\abrain\src\abrain\_cpp\phenotype\eshn.cpp(121,14): warning C4244: 'initializing': conversion from 'double' to 'float', possible loss of data [D:\a\abrain\abrain\build\temp.win-amd64-cpython-310\Release\abrain._cpp\_cpp.vcxproj]
  D:\a\abrain\abrain\src\abrain\_cpp\phenotype\eshn.cpp(122,14): warning C4244: 'initializing': conversion from 'uint' to 'float', possible loss of data [D:\a\abrain\abrain\build\temp.win-amd64-cpython-310\Release\abrain._cpp\_cpp.vcxproj]
  D:\a\abrain\abrain\src\abrain\_cpp\phenotype\../misc/point.hpp(67,26): warning C4244: '=': conversion from 'float' to '_Ty', possible loss of data [D:\a\abrain\abrain\build\temp.win-amd64-cpython-310\Release\abrain._cpp\_cpp.vcxproj]
  C:\Program Files\Microsoft Visual Studio\2022\Enterprise\VC\Tools\MSVC\14.34.31933\include\xutility(231,77): warning C4244: 'argument': conversion from 'float' to 'uint', possible loss of data (compiling source file D:\a\abrain\abrain\src\abrain\_cpp\phenotype\eshn.cpp) [D:\a\abrain\abrain\build\temp.win-amd64-cpython-310\Release\abrain._cpp\_cpp.vcxproj]
  D:\a\abrain\abrain\src\abrain\_cpp\phenotype\../misc/point.hpp(67,26): warning C4244: '=': conversion from 'float' to '_Ty', possible loss of data [D:\a\abrain\abrain\build\temp.win-amd64-cpython-310\Release\abrain._cpp\_cpp.vcxproj]
Attempt to use original download file name failed for 'C:\ProgramData\chocolatey\lib\Graphviz\tools\graphviz-8.0.2 (64-bit) EXE installer.exe'.
FAILED D:\a\abrain\abrain\tests\test_ann.py::test_empty_perceptrons[m_10-s_0] - assert (not True or False)
FAILED D:\a\abrain\abrain\tests\test_ann.py::test_empty_perceptrons[m_10-s_1] - assert (not True or False)
=============== 2 failed, 126 skipped, 1586 deselected in 0.78s ===============
Command pytest D:\a\abrain\abrain/tests -ra --small-scale --test-evolution -k test_empty_perceptrons -s
 failed with code 1. None

