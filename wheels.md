# Build summary
## Matrix summary test
| | macosx<br>(x86_64) | manylinux<br>(i686) | manylinux<br>(x86_64) | musllinux<br>(i686) | musllinux<br>(x86_64) | win32 | win<br>(amd64) |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| CPython 3.10 | :heavy_check_mark: | :x: | :heavy_check_mark: | :x: | :heavy_check_mark: | :x: | :x: |
| CPython 3.11 | :heavy_check_mark: | :x: | :heavy_check_mark: | :x: | :heavy_check_mark: | :x: | :x: |
| CPython 3.8 | :heavy_check_mark: | :x: | :heavy_check_mark: | :x: | :heavy_check_mark: | :x: | :x: |
| CPython 3.9 | :heavy_check_mark: | :x: | :heavy_check_mark: | :x: | :heavy_check_mark: | :x: | :x: |
| PyPy 3.8 | :x: | :x: | :x: | :black_circle: | :black_circle: | :black_circle: | :x: |
| PyPy 3.9 | :x: | :x: | :x: | :black_circle: | :black_circle: | :black_circle: | :x: |

## Sucessfully built wheels
|     | Build |
| :-: | :---- |
| :heavy_check_mark: | cp38-manylinux_x86_64 |
| :heavy_check_mark: | cp39-manylinux_x86_64 |
| :heavy_check_mark: | cp310-manylinux_x86_64 |
| :heavy_check_mark: | cp311-manylinux_x86_64 |
| :heavy_check_mark: | cp38-musllinux_x86_64 |
| :heavy_check_mark: | cp39-musllinux_x86_64 |
| :heavy_check_mark: | cp310-musllinux_x86_64 |
| :heavy_check_mark: | cp311-musllinux_x86_64 |
| :heavy_check_mark: | cp38-macosx_x86_64 |
| :heavy_check_mark: | cp39-macosx_x86_64 |
| :heavy_check_mark: | cp310-macosx_x86_64 |
| :heavy_check_mark: | cp311-macosx_x86_64 |

Successfully built 33% of wheels

## Unsuccessful builds:
|     | Build | Error |
| :-: | :---- | ----- |
| :x: | [pp38-macosx_x86_64](#pp38-macosx_x86_64) | Command ['/bin/sh', '-c', 'pytest /Users/runner/work/abrain/abrain/tests -ra --small-scale --test-evolution\n'] failed with code 2. None |
| :x: | [pp39-macosx_x86_64](#pp39-macosx_x86_64) | Command ['/bin/sh', '-c', 'pytest /Users/runner/work/abrain/abrain/tests -ra --small-scale --test-evolution\n'] failed with code 2. None |
| :x: | [cp310-manylinux_i686](#cp310-manylinux_i686) | Command ['sh', '-c', 'pytest /project/tests -ra --small-scale --test-evolution\n'] failed with code 1.  |
| :x: | [cp310-musllinux_i686](#cp310-musllinux_i686) | Command ['sh', '-c', 'pytest /project/tests -ra --small-scale --test-evolution\n'] failed with code 1.  |
| :x: | [cp311-manylinux_i686](#cp311-manylinux_i686) | Command ['sh', '-c', 'pytest /project/tests -ra --small-scale --test-evolution\n'] failed with code 1.  |
| :x: | [cp311-musllinux_i686](#cp311-musllinux_i686) | Command ['sh', '-c', 'pytest /project/tests -ra --small-scale --test-evolution\n'] failed with code 1.  |
| :x: | [cp38-manylinux_i686](#cp38-manylinux_i686) | Command ['sh', '-c', 'pytest /project/tests -ra --small-scale --test-evolution\n'] failed with code 1.  |
| :x: | [cp38-musllinux_i686](#cp38-musllinux_i686) | Command ['sh', '-c', 'pytest /project/tests -ra --small-scale --test-evolution\n'] failed with code 1.  |
| :x: | [cp39-manylinux_i686](#cp39-manylinux_i686) | Command ['sh', '-c', 'pytest /project/tests -ra --small-scale --test-evolution\n'] failed with code 1.  |
| :x: | [cp39-musllinux_i686](#cp39-musllinux_i686) | Command ['sh', '-c', 'pytest /project/tests -ra --small-scale --test-evolution\n'] failed with code 1.  |
| :x: | [pp38-manylinux_i686](#pp38-manylinux_i686) | Command ['sh', '-c', 'pytest /project/tests -ra --small-scale --test-evolution\n'] failed with code 2.  |
| :x: | [pp38-manylinux_x86_64](#pp38-manylinux_x86_64) | Command ['sh', '-c', 'pytest /project/tests -ra --small-scale --test-evolution\n'] failed with code 2.  |
| :x: | [pp39-manylinux_i686](#pp39-manylinux_i686) | Command ['sh', '-c', 'pytest /project/tests -ra --small-scale --test-evolution\n'] failed with code 2.  |
| :x: | [pp39-manylinux_x86_64](#pp39-manylinux_x86_64) | Command ['sh', '-c', 'pytest /project/tests -ra --small-scale --test-evolution\n'] failed with code 2.  |
| :x: | [cp310-win32](#cp310-win32) | Command pytest D:\a\abrain\abrain/tests -ra --small-scale --test-evolution failed with code 1. None |
| :x: | [cp310-win_amd64](#cp310-win_amd64) | Command pytest D:\a\abrain\abrain/tests -ra --small-scale --test-evolution failed with code 1. None |
| :x: | [cp311-win32](#cp311-win32) | Command pytest D:\a\abrain\abrain/tests -ra --small-scale --test-evolution failed with code 1. None |
| :x: | [cp311-win_amd64](#cp311-win_amd64) | Command pytest D:\a\abrain\abrain/tests -ra --small-scale --test-evolution failed with code 1. None |
| :x: | [cp38-win32](#cp38-win32) | Command pytest D:\a\abrain\abrain/tests -ra --small-scale --test-evolution failed with code 1. None |
| :x: | [cp38-win_amd64](#cp38-win_amd64) | Command pytest D:\a\abrain\abrain/tests -ra --small-scale --test-evolution failed with code 1. None |
| :x: | [cp39-win32](#cp39-win32) | Command pytest D:\a\abrain\abrain/tests -ra --small-scale --test-evolution failed with code 1. None |
| :x: | [cp39-win_amd64](#cp39-win_amd64) | Command pytest D:\a\abrain\abrain/tests -ra --small-scale --test-evolution failed with code 1. None |
| :x: | [pp38-win_amd64](#pp38-win_amd64) | Command pytest D:\a\abrain\abrain/tests -ra --small-scale --test-evolution failed with code 2. None |
| :x: | [pp39-win_amd64](#pp39-win_amd64) | Command pytest D:\a\abrain\abrain/tests -ra --small-scale --test-evolution failed with code 2. None |

### Details:
#### cp38-manylinux_i686
WARNING: The requested image's platform (linux/386) does not match the detected host platform (linux/amd64) and no specific platform was requested
FAILED ../../../project/tests/test_cppn.py::test_outputs_equals[s_0] - assert...
FAILED ../../../project/tests/test_cppn.py::test_outputs_equals[s_1] - assert...
================= 2 failed, 69 passed, 1190 skipped in 39.70s ==================
Command ['sh', '-c', 'pytest /project/tests -ra --small-scale --test-evolution\n'] failed with code 1. 
#### cp39-manylinux_i686
WARNING: The requested image's platform (linux/386) does not match the detected host platform (linux/amd64) and no specific platform was requested
FAILED ../../../project/tests/test_cppn.py::test_outputs_equals[s_0] - assert...
FAILED ../../../project/tests/test_cppn.py::test_outputs_equals[s_1] - assert...
================= 2 failed, 69 passed, 1190 skipped in 32.41s ==================
Command ['sh', '-c', 'pytest /project/tests -ra --small-scale --test-evolution\n'] failed with code 1. 
#### cp310-manylinux_i686
WARNING: The requested image's platform (linux/386) does not match the detected host platform (linux/amd64) and no specific platform was requested
FAILED ../../../project/tests/test_cppn.py::test_outputs_equals[s_0] - assert...
FAILED ../../../project/tests/test_cppn.py::test_outputs_equals[s_1] - assert...
================= 2 failed, 69 passed, 1190 skipped in 31.42s ==================
Command ['sh', '-c', 'pytest /project/tests -ra --small-scale --test-evolution\n'] failed with code 1. 
#### cp311-manylinux_i686
WARNING: The requested image's platform (linux/386) does not match the detected host platform (linux/amd64) and no specific platform was requested
FAILED ../../../project/tests/test_cppn.py::test_outputs_equals[s_0] - assert...
FAILED ../../../project/tests/test_cppn.py::test_outputs_equals[s_1] - assert...
================= 2 failed, 69 passed, 1190 skipped in 31.02s ==================
Command ['sh', '-c', 'pytest /project/tests -ra --small-scale --test-evolution\n'] failed with code 1. 
#### pp38-manylinux_x86_64
http://mirror.uv.es/mirror/fedora-epel/7/x86_64/repodata/d3cb051a9c3e1228f4f27f9a0811dd82cd60d766c4ec0c2b637fb3dc30de406f-updateinfo.xml.bz2: [Errno 14] HTTP Error 404 - Not Found
collected 587 items / 1 error
_____________________ ERROR collecting tests/test_cppn.py ______________________
ERROR ../../../project/tests/test_cppn.py - ImportWarning: can't resolve pack...
!!!!!!!!!!!!!!!!!!!! Interrupted: 1 error during collection !!!!!!!!!!!!!!!!!!!!
=============================== 1 error in 1.27s ===============================
Command ['sh', '-c', 'pytest /project/tests -ra --small-scale --test-evolution\n'] failed with code 2. 
#### pp39-manylinux_x86_64
collected 587 items / 1 error
_____________________ ERROR collecting tests/test_cppn.py ______________________
ERROR ../../../project/tests/test_cppn.py - ImportWarning: can't resolve pack...
!!!!!!!!!!!!!!!!!!!! Interrupted: 1 error during collection !!!!!!!!!!!!!!!!!!!!
=============================== 1 error in 1.28s ===============================
Command ['sh', '-c', 'pytest /project/tests -ra --small-scale --test-evolution\n'] failed with code 2. 
#### pp38-manylinux_i686
WARNING: The requested image's platform (linux/386) does not match the detected host platform (linux/amd64) and no specific platform was requested
collected 587 items / 1 error
_____________________ ERROR collecting tests/test_cppn.py ______________________
ERROR ../../../project/tests/test_cppn.py - ImportWarning: can't resolve pack...
!!!!!!!!!!!!!!!!!!!! Interrupted: 1 error during collection !!!!!!!!!!!!!!!!!!!!
=============================== 1 error in 2.10s ===============================
Command ['sh', '-c', 'pytest /project/tests -ra --small-scale --test-evolution\n'] failed with code 2. 
#### pp39-manylinux_i686
WARNING: The requested image's platform (linux/386) does not match the detected host platform (linux/amd64) and no specific platform was requested
collected 587 items / 1 error
_____________________ ERROR collecting tests/test_cppn.py ______________________
ERROR ../../../project/tests/test_cppn.py - ImportWarning: can't resolve pack...
!!!!!!!!!!!!!!!!!!!! Interrupted: 1 error during collection !!!!!!!!!!!!!!!!!!!!
=============================== 1 error in 1.57s ===============================
Command ['sh', '-c', 'pytest /project/tests -ra --small-scale --test-evolution\n'] failed with code 2. 
#### cp38-musllinux_i686
WARNING: The requested image's platform (linux/386) does not match the detected host platform (linux/amd64) and no specific platform was requested
Warning: No loadimage plugin for "svg:cairo"
Warning: No loadimage plugin for "svg:cairo"
Warning: No loadimage plugin for "svg:cairo"
Warning: No loadimage plugin for "svg:cairo"
FAILED ../../../project/tests/test_cppn.py::test_outputs_equals[s_0] - assert...
FAILED ../../../project/tests/test_cppn.py::test_outputs_equals[s_1] - assert...
================= 2 failed, 69 passed, 1190 skipped in 24.03s ==================
Command ['sh', '-c', 'pytest /project/tests -ra --small-scale --test-evolution\n'] failed with code 1. 
#### cp39-musllinux_i686
WARNING: The requested image's platform (linux/386) does not match the detected host platform (linux/amd64) and no specific platform was requested
Warning: No loadimage plugin for "svg:cairo"
Warning: No loadimage plugin for "svg:cairo"
Warning: No loadimage plugin for "svg:cairo"
Warning: No loadimage plugin for "svg:cairo"
FAILED ../../../project/tests/test_cppn.py::test_outputs_equals[s_0] - assert...
FAILED ../../../project/tests/test_cppn.py::test_outputs_equals[s_1] - assert...
================= 2 failed, 69 passed, 1190 skipped in 29.37s ==================
Command ['sh', '-c', 'pytest /project/tests -ra --small-scale --test-evolution\n'] failed with code 1. 
#### cp310-musllinux_i686
WARNING: The requested image's platform (linux/386) does not match the detected host platform (linux/amd64) and no specific platform was requested
Warning: No loadimage plugin for "svg:cairo"
Warning: No loadimage plugin for "svg:cairo"
Warning: No loadimage plugin for "svg:cairo"
Warning: No loadimage plugin for "svg:cairo"
FAILED ../../../project/tests/test_cppn.py::test_outputs_equals[s_0] - assert...
FAILED ../../../project/tests/test_cppn.py::test_outputs_equals[s_1] - assert...
================= 2 failed, 69 passed, 1190 skipped in 24.40s ==================
Command ['sh', '-c', 'pytest /project/tests -ra --small-scale --test-evolution\n'] failed with code 1. 
#### cp311-musllinux_i686
WARNING: The requested image's platform (linux/386) does not match the detected host platform (linux/amd64) and no specific platform was requested
Warning: No loadimage plugin for "svg:cairo"
Warning: No loadimage plugin for "svg:cairo"
Warning: No loadimage plugin for "svg:cairo"
Warning: No loadimage plugin for "svg:cairo"
FAILED ../../../project/tests/test_cppn.py::test_outputs_equals[s_0] - assert...
FAILED ../../../project/tests/test_cppn.py::test_outputs_equals[s_1] - assert...
================= 2 failed, 69 passed, 1190 skipped in 24.30s ==================
Command ['sh', '-c', 'pytest /project/tests -ra --small-scale --test-evolution\n'] failed with code 1. 
#### pp38-macosx_x86_64
collected 587 items / 1 error
_____________________ ERROR collecting tests/test_cppn.py ______________________
ERROR ../../../../../../../../../Users/runner/work/abrain/abrain/tests/test_cppn.py - ImportWarning: can't resolve package from __spec__ or __package__, falling back on __name__ and __path__
!!!!!!!!!!!!!!!!!!!! Interrupted: 1 error during collection !!!!!!!!!!!!!!!!!!!!
=============================== 1 error in 9.37s ===============================
Command ['/bin/sh', '-c', 'pytest /Users/runner/work/abrain/abrain/tests -ra --small-scale --test-evolution\n'] failed with code 2. None
#### pp39-macosx_x86_64
collected 587 items / 1 error
_____________________ ERROR collecting tests/test_cppn.py ______________________
ERROR ../../../../../../../../../Users/runner/work/abrain/abrain/tests/test_cppn.py - ImportWarning: can't resolve package from __spec__ or __package__, falling back on __name__ and __path__
!!!!!!!!!!!!!!!!!!!! Interrupted: 1 error during collection !!!!!!!!!!!!!!!!!!!!
=============================== 1 error in 3.77s ===============================
Command ['/bin/sh', '-c', 'pytest /Users/runner/work/abrain/abrain/tests -ra --small-scale --test-evolution\n'] failed with code 2. None
#### cp38-win32
Attempt to use original download file name failed for 'C:\ProgramData\chocolatey\lib\Graphviz\tools\graphviz-7.0.6 (64-bit) EXE installer.exe'.
D:\a\abrain\abrain\tests\test_evolution.py Warning: No loadimage plugin for "svg:cairo"
Warning: No loadimage plugin for "svg:cairo"
Warning: No loadimage plugin for "svg:cairo"
Warning: No loadimage plugin for "svg:cairo"
FAILED D:\a\abrain\abrain\tests\test_ann.py::test_view_neurons_interactive[1-10] - UnicodeEncodeError: 'charmap' codec can't encode character '\u25c4' in position 276398: character maps to <undefined>
================= 1 failed, 70 passed, 1190 skipped in 42.53s =================
Command pytest D:\a\abrain\abrain/tests -ra --small-scale --test-evolution
 failed with code 1. None
#### cp38-win_amd64
Attempt to use original download file name failed for 'C:\ProgramData\chocolatey\lib\Graphviz\tools\graphviz-7.0.6 (64-bit) EXE installer.exe'.
D:\a\abrain\abrain\tests\test_evolution.py Warning: No loadimage plugin for "svg:cairo"
Warning: No loadimage plugin for "svg:cairo"
Warning: No loadimage plugin for "svg:cairo"
FAILED D:\a\abrain\abrain\tests\test_ann.py::test_view_neurons_interactive[1-10] - UnicodeEncodeError: 'charmap' codec can't encode character '\u25c4' in position 276398: character maps to <undefined>
================= 1 failed, 70 passed, 1190 skipped in 42.79s =================
Command pytest D:\a\abrain\abrain/tests -ra --small-scale --test-evolution
 failed with code 1. None
#### cp39-win32
Attempt to use original download file name failed for 'C:\ProgramData\chocolatey\lib\Graphviz\tools\graphviz-7.0.6 (64-bit) EXE installer.exe'.
D:\a\abrain\abrain\tests\test_evolution.py Warning: No loadimage plugin for "svg:cairo"
Warning: No loadimage plugin for "svg:cairo"
Warning: No loadimage plugin for "svg:cairo"
Warning: No loadimage plugin for "svg:cairo"
FAILED D:\a\abrain\abrain\tests\test_ann.py::test_view_neurons_interactive[1-10] - UnicodeEncodeError: 'charmap' codec can't encode character '\u25c4' in position 276398: character maps to <undefined>
================= 1 failed, 70 passed, 1190 skipped in 44.95s =================
Command pytest D:\a\abrain\abrain/tests -ra --small-scale --test-evolution
 failed with code 1. None
#### cp39-win_amd64
Attempt to use original download file name failed for 'C:\ProgramData\chocolatey\lib\Graphviz\tools\graphviz-7.0.6 (64-bit) EXE installer.exe'.
D:\a\abrain\abrain\tests\test_evolution.py Warning: No loadimage plugin for "svg:cairo"
Warning: No loadimage plugin for "svg:cairo"
Warning: No loadimage plugin for "svg:cairo"
Warning: No loadimage plugin for "svg:cairo"
FAILED D:\a\abrain\abrain\tests\test_ann.py::test_view_neurons_interactive[1-10] - UnicodeEncodeError: 'charmap' codec can't encode character '\u25c4' in position 276398: character maps to <undefined>
================= 1 failed, 70 passed, 1190 skipped in 46.04s =================
Command pytest D:\a\abrain\abrain/tests -ra --small-scale --test-evolution
 failed with code 1. None
#### cp310-win32
Attempt to use original download file name failed for 'C:\ProgramData\chocolatey\lib\Graphviz\tools\graphviz-7.0.6 (64-bit) EXE installer.exe'.
D:\a\abrain\abrain\tests\test_evolution.py Warning: No loadimage plugin for "svg:cairo"
Warning: No loadimage plugin for "svg:cairo"
Warning: No loadimage plugin for "svg:cairo"
Warning: No loadimage plugin for "svg:cairo"
FAILED D:\a\abrain\abrain\tests\test_ann.py::test_view_neurons_interactive[1-10] - UnicodeEncodeError: 'charmap' codec can't encode character '\u25c4' in position 276398: character maps to <undefined>
================= 1 failed, 70 passed, 1190 skipped in 53.48s =================
Command pytest D:\a\abrain\abrain/tests -ra --small-scale --test-evolution
 failed with code 1. None
#### cp310-win_amd64
Attempt to use original download file name failed for 'C:\ProgramData\chocolatey\lib\Graphviz\tools\graphviz-7.0.6 (64-bit) EXE installer.exe'.
D:\a\abrain\abrain\tests\test_evolution.py Warning: No loadimage plugin for "svg:cairo"
Warning: No loadimage plugin for "svg:cairo"
Warning: No loadimage plugin for "svg:cairo"
FAILED D:\a\abrain\abrain\tests\test_ann.py::test_view_neurons_interactive[1-10] - UnicodeEncodeError: 'charmap' codec can't encode character '\u25c4' in position 276398: character maps to <undefined>
================= 1 failed, 70 passed, 1190 skipped in 51.38s =================
Command pytest D:\a\abrain\abrain/tests -ra --small-scale --test-evolution
 failed with code 1. None
#### cp311-win32
Attempt to use original download file name failed for 'C:\ProgramData\chocolatey\lib\Graphviz\tools\graphviz-7.0.6 (64-bit) EXE installer.exe'.
D:\a\abrain\abrain\tests\test_evolution.py Warning: No loadimage plugin for "svg:cairo"
Warning: No loadimage plugin for "svg:cairo"
Warning: No loadimage plugin for "svg:cairo"
Warning: No loadimage plugin for "svg:cairo"
FAILED D:\a\abrain\abrain\tests\test_ann.py::test_view_neurons_interactive[1-10] - UnicodeEncodeError: 'charmap' codec can't encode character '\u25c4' in position 276398: character maps to <undefined>
================= 1 failed, 70 passed, 1190 skipped in 52.53s =================
Command pytest D:\a\abrain\abrain/tests -ra --small-scale --test-evolution
 failed with code 1. None
#### cp311-win_amd64
Attempt to use original download file name failed for 'C:\ProgramData\chocolatey\lib\Graphviz\tools\graphviz-7.0.6 (64-bit) EXE installer.exe'.
D:\a\abrain\abrain\tests\test_evolution.py Warning: No loadimage plugin for "svg:cairo"
Warning: No loadimage plugin for "svg:cairo"
Warning: No loadimage plugin for "svg:cairo"
FAILED D:\a\abrain\abrain\tests\test_ann.py::test_view_neurons_interactive[1-10] - UnicodeEncodeError: 'charmap' codec can't encode character '\u25c4' in position 276398: character maps to <undefined>
================= 1 failed, 70 passed, 1190 skipped in 43.64s =================
Command pytest D:\a\abrain\abrain/tests -ra --small-scale --test-evolution
 failed with code 1. None
#### pp38-win_amd64
Attempt to use original download file name failed for 'C:\ProgramData\chocolatey\lib\Graphviz\tools\graphviz-7.0.6 (64-bit) EXE installer.exe'.
collected 587 items / 1 error
_____________________ ERROR collecting tests/test_cppn.py _____________________
ERROR D:\a\abrain\abrain\tests\test_cppn.py - ImportWarning: can't resolve package from __spec__ or __package__, falling back on __name__ and __path__
!!!!!!!!!!!!!!!!!!! Interrupted: 1 error during collection !!!!!!!!!!!!!!!!!!!!
============================== 1 error in 1.83s ===============================
Command pytest D:\a\abrain\abrain/tests -ra --small-scale --test-evolution
 failed with code 2. None
#### pp39-win_amd64
Attempt to use original download file name failed for 'C:\ProgramData\chocolatey\lib\Graphviz\tools\graphviz-7.0.6 (64-bit) EXE installer.exe'.
collected 587 items / 1 error
_____________________ ERROR collecting tests/test_cppn.py _____________________
ERROR D:\a\abrain\abrain\tests\test_cppn.py - ImportWarning: can't resolve package from __spec__ or __package__, falling back on __name__ and __path__
!!!!!!!!!!!!!!!!!!! Interrupted: 1 error during collection !!!!!!!!!!!!!!!!!!!!
============================== 1 error in 1.78s ===============================
Command pytest D:\a\abrain\abrain/tests -ra --small-scale --test-evolution
 failed with code 2. None

