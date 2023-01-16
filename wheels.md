# Build summary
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
| :x: | [cp310-win32](#cp310-win32) |  failed with code 1. None |
| :x: | [cp310-win_amd64](#cp310-win_amd64) |  failed with code 1. None |
| :x: | [cp311-win32](#cp311-win32) |  failed with code 1. None |
| :x: | [cp311-win_amd64](#cp311-win_amd64) |  failed with code 1. None |
| :x: | [cp38-win32](#cp38-win32) |  failed with code 1. None |
| :x: | [cp38-win_amd64](#cp38-win_amd64) |  failed with code 1. None |
| :x: | [cp39-win32](#cp39-win32) |  failed with code 1. None |
| :x: | [cp39-win_amd64](#cp39-win_amd64) |  failed with code 1. None |
| :x: | [pp38-win_amd64](#pp38-win_amd64) |  failed with code 2. None |
| :x: | [pp39-win_amd64](#pp39-win_amd64) |  failed with code 2. None |
| :x: | [pp38-macosx_x86_64](#pp38-macosx_x86_64) | Command ['/bin/sh', '-c', 'pytest /Users/runner/work/abrain/abrain/tests -ra --small-scale --test-evolution\n'] failed with code 2. None |
| :x: | [pp39-macosx_x86_64](#pp39-macosx_x86_64) | Command ['/bin/sh', '-c', 'pytest /Users/runner/work/abrain/abrain/tests -ra --small-scale --test-evolution\n'] failed with code 2. None |
| :x: | [cp310-musllinux_i686](#cp310-musllinux_i686) | Command ['pip', 'install', '/tmp/cibuildwheel/repaired_wheel/abrain-0.1b0-cp310-cp310-musllinux_1_1_i686.whl[tests]'] failed with code 1.  |
| :x: | [cp311-musllinux_i686](#cp311-musllinux_i686) | Command ['pip', 'install', '/tmp/cibuildwheel/repaired_wheel/abrain-0.1b0-cp311-cp311-musllinux_1_1_i686.whl[tests]'] failed with code 1.  |
| :x: | [cp38-musllinux_i686](#cp38-musllinux_i686) | Command ['pip', 'install', '/tmp/cibuildwheel/repaired_wheel/abrain-0.1b0-cp38-cp38-musllinux_1_1_i686.whl[tests]'] failed with code 1.  |
| :x: | [cp39-musllinux_i686](#cp39-musllinux_i686) | Command ['pip', 'install', '/tmp/cibuildwheel/repaired_wheel/abrain-0.1b0-cp39-cp39-musllinux_1_1_i686.whl[tests]'] failed with code 1.  |
| :x: | [cp310-manylinux_i686](#cp310-manylinux_i686) | Command ['sh', '-c', 'pytest /project/tests -ra --small-scale --test-evolution\n'] failed with code 1.  |
| :x: | [cp311-manylinux_i686](#cp311-manylinux_i686) | Command ['sh', '-c', 'pytest /project/tests -ra --small-scale --test-evolution\n'] failed with code 1.  |
| :x: | [cp38-manylinux_i686](#cp38-manylinux_i686) | Command ['sh', '-c', 'pytest /project/tests -ra --small-scale --test-evolution\n'] failed with code 1.  |
| :x: | [cp39-manylinux_i686](#cp39-manylinux_i686) | Command ['sh', '-c', 'pytest /project/tests -ra --small-scale --test-evolution\n'] failed with code 1.  |
| :x: | [pp38-manylinux_i686](#pp38-manylinux_i686) | Command ['sh', '-c', 'pytest /project/tests -ra --small-scale --test-evolution\n'] failed with code 2.  |
| :x: | [pp38-manylinux_x86_64](#pp38-manylinux_x86_64) | Command ['sh', '-c', 'pytest /project/tests -ra --small-scale --test-evolution\n'] failed with code 2.  |
| :x: | [pp39-manylinux_i686](#pp39-manylinux_i686) | Command ['sh', '-c', 'pytest /project/tests -ra --small-scale --test-evolution\n'] failed with code 2.  |
| :x: | [pp39-manylinux_x86_64](#pp39-manylinux_x86_64) | Command ['sh', '-c', 'pytest /project/tests -ra --small-scale --test-evolution\n'] failed with code 2.  |

### Details:
#### cp38-manylinux_i686
FAILED ../../../project/tests/test_cppn.py::test_outputs_equals[s_0] - assert...
FAILED ../../../project/tests/test_cppn.py::test_outputs_equals[s_1] - assert...
================= 2 failed, 69 passed, 1190 skipped in 32.51s ==================
Command ['sh', '-c', 'pytest /project/tests -ra --small-scale --test-evolution\n'] failed with code 1. 
#### cp39-manylinux_i686
FAILED ../../../project/tests/test_cppn.py::test_outputs_equals[s_0] - assert...
FAILED ../../../project/tests/test_cppn.py::test_outputs_equals[s_1] - assert...
================= 2 failed, 69 passed, 1190 skipped in 32.45s ==================
Command ['sh', '-c', 'pytest /project/tests -ra --small-scale --test-evolution\n'] failed with code 1. 
#### cp310-manylinux_i686
FAILED ../../../project/tests/test_cppn.py::test_outputs_equals[s_0] - assert...
FAILED ../../../project/tests/test_cppn.py::test_outputs_equals[s_1] - assert...
================= 2 failed, 69 passed, 1190 skipped in 38.45s ==================
Command ['sh', '-c', 'pytest /project/tests -ra --small-scale --test-evolution\n'] failed with code 1. 
#### cp311-manylinux_i686
FAILED ../../../project/tests/test_cppn.py::test_outputs_equals[s_0] - assert...
FAILED ../../../project/tests/test_cppn.py::test_outputs_equals[s_1] - assert...
================= 2 failed, 69 passed, 1190 skipped in 36.96s ==================
Command ['sh', '-c', 'pytest /project/tests -ra --small-scale --test-evolution\n'] failed with code 1. 
#### pp38-manylinux_x86_64
collected 587 items / 1 error
_____________________ ERROR collecting tests/test_cppn.py ______________________
ERROR ../../../project/tests/test_cppn.py - ImportWarning: can't resolve pack...
!!!!!!!!!!!!!!!!!!!! Interrupted: 1 error during collection !!!!!!!!!!!!!!!!!!!!
=============================== 1 error in 1.19s ===============================
Command ['sh', '-c', 'pytest /project/tests -ra --small-scale --test-evolution\n'] failed with code 2. 
#### pp39-manylinux_x86_64
collected 587 items / 1 error
_____________________ ERROR collecting tests/test_cppn.py ______________________
ERROR ../../../project/tests/test_cppn.py - ImportWarning: can't resolve pack...
!!!!!!!!!!!!!!!!!!!! Interrupted: 1 error during collection !!!!!!!!!!!!!!!!!!!!
=============================== 1 error in 1.32s ===============================
Command ['sh', '-c', 'pytest /project/tests -ra --small-scale --test-evolution\n'] failed with code 2. 
#### pp38-manylinux_i686
collected 587 items / 1 error
_____________________ ERROR collecting tests/test_cppn.py ______________________
ERROR ../../../project/tests/test_cppn.py - ImportWarning: can't resolve pack...
!!!!!!!!!!!!!!!!!!!! Interrupted: 1 error during collection !!!!!!!!!!!!!!!!!!!!
=============================== 1 error in 2.36s ===============================
Command ['sh', '-c', 'pytest /project/tests -ra --small-scale --test-evolution\n'] failed with code 2. 
#### pp39-manylinux_i686
collected 587 items / 1 error
_____________________ ERROR collecting tests/test_cppn.py ______________________
ERROR ../../../project/tests/test_cppn.py - ImportWarning: can't resolve pack...
!!!!!!!!!!!!!!!!!!!! Interrupted: 1 error during collection !!!!!!!!!!!!!!!!!!!!
=============================== 1 error in 1.56s ===============================
Command ['sh', '-c', 'pytest /project/tests -ra --small-scale --test-evolution\n'] failed with code 2. 
#### cp38-musllinux_i686
  Building wheel for Pillow (setup.py): finished with status 'error'
  error: subprocess-exited-with-error
  note: This error originates from a subprocess, and is likely not a problem with pip.
  ERROR: Failed building wheel for Pillow
Failed to build Pillow
  Running setup.py install for Pillow: finished with status 'error'
  error: subprocess-exited-with-error
  note: This error originates from a subprocess, and is likely not a problem with pip.
error: legacy-install-failure
× Encountered error while trying to install package.
Command ['pip', 'install', '/tmp/cibuildwheel/repaired_wheel/abrain-0.1b0-cp38-cp38-musllinux_1_1_i686.whl[tests]'] failed with code 1. 
#### cp39-musllinux_i686
  Building wheel for Pillow (setup.py): finished with status 'error'
  error: subprocess-exited-with-error
  note: This error originates from a subprocess, and is likely not a problem with pip.
  ERROR: Failed building wheel for Pillow
Failed to build Pillow
  Running setup.py install for Pillow: finished with status 'error'
  error: subprocess-exited-with-error
  note: This error originates from a subprocess, and is likely not a problem with pip.
error: legacy-install-failure
× Encountered error while trying to install package.
Command ['pip', 'install', '/tmp/cibuildwheel/repaired_wheel/abrain-0.1b0-cp39-cp39-musllinux_1_1_i686.whl[tests]'] failed with code 1. 
#### cp310-musllinux_i686
  Building wheel for Pillow (setup.py): finished with status 'error'
  error: subprocess-exited-with-error
  note: This error originates from a subprocess, and is likely not a problem with pip.
  ERROR: Failed building wheel for Pillow
Failed to build Pillow
  Running setup.py install for Pillow: finished with status 'error'
  error: subprocess-exited-with-error
  note: This error originates from a subprocess, and is likely not a problem with pip.
error: legacy-install-failure
× Encountered error while trying to install package.
Command ['pip', 'install', '/tmp/cibuildwheel/repaired_wheel/abrain-0.1b0-cp310-cp310-musllinux_1_1_i686.whl[tests]'] failed with code 1. 
#### cp311-musllinux_i686
  Building wheel for Pillow (setup.py): finished with status 'error'
  error: subprocess-exited-with-error
  note: This error originates from a subprocess, and is likely not a problem with pip.
  ERROR: Failed building wheel for Pillow
Failed to build Pillow
  Running setup.py install for Pillow: finished with status 'error'
  error: subprocess-exited-with-error
  note: This error originates from a subprocess, and is likely not a problem with pip.
error: legacy-install-failure
× Encountered error while trying to install package.
Command ['pip', 'install', '/tmp/cibuildwheel/repaired_wheel/abrain-0.1b0-cp311-cp311-musllinux_1_1_i686.whl[tests]'] failed with code 1. 
#### pp38-macosx_x86_64
collected 587 items / 1 error
_____________________ ERROR collecting tests/test_cppn.py ______________________
ERROR ../../../../../../../../../Users/runner/work/abrain/abrain/tests/test_cppn.py - ImportWarning: can't resolve package from __spec__ or __package__, falling back on __name__ and __path__
!!!!!!!!!!!!!!!!!!!! Interrupted: 1 error during collection !!!!!!!!!!!!!!!!!!!!
=============================== 1 error in 9.75s ===============================
Command ['/bin/sh', '-c', 'pytest /Users/runner/work/abrain/abrain/tests -ra --small-scale --test-evolution\n'] failed with code 2. None
#### pp39-macosx_x86_64
collected 587 items / 1 error
_____________________ ERROR collecting tests/test_cppn.py ______________________
ERROR ../../../../../../../../../Users/runner/work/abrain/abrain/tests/test_cppn.py - ImportWarning: can't resolve package from __spec__ or __package__, falling back on __name__ and __path__
!!!!!!!!!!!!!!!!!!!! Interrupted: 1 error during collection !!!!!!!!!!!!!!!!!!!!
=============================== 1 error in 4.17s ===============================
Command ['/bin/sh', '-c', 'pytest /Users/runner/work/abrain/abrain/tests -ra --small-scale --test-evolution\n'] failed with code 2. None
#### cp38-win32
Attempt to use original download file name failed for 'C:\ProgramData\chocolatey\lib\Graphviz\tools\graphviz-7.0.6 (64-bit) EXE installer.exe'.
FAILED D:\a\abrain\abrain\tests\test_ann.py::test_view_neurons_interactive[1-10] - UnicodeEncodeError: 'charmap' codec can't encode character '\u25c4' in position 276398: character maps to <undefined>
============ 1 failed, 70 passed, 1190 skipped in 72.46s (0:01:12) ============
Command pytest D:\a\abrain\abrain/tests -ra --small-scale --test-evolution
 failed with code 1. None
#### cp38-win_amd64
Attempt to use original download file name failed for 'C:\ProgramData\chocolatey\lib\Graphviz\tools\graphviz-7.0.6 (64-bit) EXE installer.exe'.
FAILED D:\a\abrain\abrain\tests\test_ann.py::test_view_neurons_interactive[1-10] - UnicodeEncodeError: 'charmap' codec can't encode character '\u25c4' in position 276398: character maps to <undefined>
================= 1 failed, 70 passed, 1190 skipped in 42.11s =================
Command pytest D:\a\abrain\abrain/tests -ra --small-scale --test-evolution
 failed with code 1. None
#### cp39-win32
Attempt to use original download file name failed for 'C:\ProgramData\chocolatey\lib\Graphviz\tools\graphviz-7.0.6 (64-bit) EXE installer.exe'.
FAILED D:\a\abrain\abrain\tests\test_ann.py::test_view_neurons_interactive[1-10] - UnicodeEncodeError: 'charmap' codec can't encode character '\u25c4' in position 276398: character maps to <undefined>
================= 1 failed, 70 passed, 1190 skipped in 51.11s =================
Command pytest D:\a\abrain\abrain/tests -ra --small-scale --test-evolution
 failed with code 1. None
#### cp39-win_amd64
Attempt to use original download file name failed for 'C:\ProgramData\chocolatey\lib\Graphviz\tools\graphviz-7.0.6 (64-bit) EXE installer.exe'.
FAILED D:\a\abrain\abrain\tests\test_ann.py::test_view_neurons_interactive[1-10] - UnicodeEncodeError: 'charmap' codec can't encode character '\u25c4' in position 276398: character maps to <undefined>
================= 1 failed, 70 passed, 1190 skipped in 45.26s =================
Command pytest D:\a\abrain\abrain/tests -ra --small-scale --test-evolution
 failed with code 1. None
#### cp310-win32
Attempt to use original download file name failed for 'C:\ProgramData\chocolatey\lib\Graphviz\tools\graphviz-7.0.6 (64-bit) EXE installer.exe'.
FAILED D:\a\abrain\abrain\tests\test_ann.py::test_view_neurons_interactive[1-10] - UnicodeEncodeError: 'charmap' codec can't encode character '\u25c4' in position 276398: character maps to <undefined>
================= 1 failed, 70 passed, 1190 skipped in 46.25s =================
Command pytest D:\a\abrain\abrain/tests -ra --small-scale --test-evolution
 failed with code 1. None
#### cp310-win_amd64
Attempt to use original download file name failed for 'C:\ProgramData\chocolatey\lib\Graphviz\tools\graphviz-7.0.6 (64-bit) EXE installer.exe'.
FAILED D:\a\abrain\abrain\tests\test_ann.py::test_view_neurons_interactive[1-10] - UnicodeEncodeError: 'charmap' codec can't encode character '\u25c4' in position 276398: character maps to <undefined>
================= 1 failed, 70 passed, 1190 skipped in 42.86s =================
Command pytest D:\a\abrain\abrain/tests -ra --small-scale --test-evolution
 failed with code 1. None
#### cp311-win32
Attempt to use original download file name failed for 'C:\ProgramData\chocolatey\lib\Graphviz\tools\graphviz-7.0.6 (64-bit) EXE installer.exe'.
FAILED D:\a\abrain\abrain\tests\test_ann.py::test_view_neurons_interactive[1-10] - UnicodeEncodeError: 'charmap' codec can't encode character '\u25c4' in position 276398: character maps to <undefined>
================= 1 failed, 70 passed, 1190 skipped in 31.80s =================
Command pytest D:\a\abrain\abrain/tests -ra --small-scale --test-evolution
 failed with code 1. None
#### cp311-win_amd64
Attempt to use original download file name failed for 'C:\ProgramData\chocolatey\lib\Graphviz\tools\graphviz-7.0.6 (64-bit) EXE installer.exe'.
FAILED D:\a\abrain\abrain\tests\test_ann.py::test_view_neurons_interactive[1-10] - UnicodeEncodeError: 'charmap' codec can't encode character '\u25c4' in position 276398: character maps to <undefined>
================= 1 failed, 70 passed, 1190 skipped in 41.00s =================
Command pytest D:\a\abrain\abrain/tests -ra --small-scale --test-evolution
 failed with code 1. None
#### pp38-win_amd64
Attempt to use original download file name failed for 'C:\ProgramData\chocolatey\lib\Graphviz\tools\graphviz-7.0.6 (64-bit) EXE installer.exe'.
collected 587 items / 1 error
_____________________ ERROR collecting tests/test_cppn.py _____________________
ERROR D:\a\abrain\abrain\tests\test_cppn.py - ImportWarning: can't resolve package from __spec__ or __package__, falling back on __name__ and __path__
!!!!!!!!!!!!!!!!!!! Interrupted: 1 error during collection !!!!!!!!!!!!!!!!!!!!
============================== 1 error in 2.74s ===============================
Command pytest D:\a\abrain\abrain/tests -ra --small-scale --test-evolution
 failed with code 2. None
#### pp39-win_amd64
Attempt to use original download file name failed for 'C:\ProgramData\chocolatey\lib\Graphviz\tools\graphviz-7.0.6 (64-bit) EXE installer.exe'.
collected 587 items / 1 error
_____________________ ERROR collecting tests/test_cppn.py _____________________
ERROR D:\a\abrain\abrain\tests\test_cppn.py - ImportWarning: can't resolve package from __spec__ or __package__, falling back on __name__ and __path__
!!!!!!!!!!!!!!!!!!! Interrupted: 1 error during collection !!!!!!!!!!!!!!!!!!!!
============================== 1 error in 1.84s ===============================
Command pytest D:\a\abrain\abrain/tests -ra --small-scale --test-evolution
 failed with code 2. None
## Matrix summary test
 | win (amd64](#pp38-win_amd64)) | win (amd64](#cp310-win_amd64)) | macosx (x86_64](#pp38-macosx_x86_64)) | musllinux (i686](#cp39-musllinux_i686)) | musllinux (i686](#cp310-musllinux_i686)) | win32](#cp39-win32) | macosx (x86_64) | musllinux (x86_64) | manylinux (i686](#pp39-manylinux_i686)) | win32](#cp311-win32) | win (amd64](#cp39-win_amd64)) | manylinux (i686](#cp310-manylinux_i686)) | manylinux (x86_64](#pp39-manylinux_x86_64)) | manylinux (i686](#cp39-manylinux_i686)) | win (amd64](#pp39-win_amd64)) | win32](#cp38-win32) | musllinux (i686](#cp38-musllinux_i686)) | win (amd64](#cp311-win_amd64)) | manylinux (x86_64](#pp38-manylinux_x86_64)) | win32](#cp310-win32) | musllinux (i686](#cp311-musllinux_i686)) | macosx (x86_64](#pp39-macosx_x86_64)) | manylinux (i686](#pp38-manylinux_i686)) | win (amd64](#cp38-win_amd64)) | manylinux (i686](#cp311-manylinux_i686)) | manylinux (i686](#cp38-manylinux_i686)) | manylinux (x86_64) |
[cp 3.10 | :black_circle: | :x: | :black_circle: | :black_circle: | :x: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :x: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :x: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: |
[pp 3.8 | :x: | :black_circle: | :x: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :x: | :black_circle: | :black_circle: | :black_circle: | :x: | :black_circle: | :black_circle: | :black_circle: | :black_circle: |
[cp 3.11 | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :x: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :x: | :black_circle: | :black_circle: | :x: | :black_circle: | :black_circle: | :black_circle: | :x: | :black_circle: | :black_circle: |
[pp 3.9 | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :x: | :black_circle: | :black_circle: | :black_circle: | :x: | :black_circle: | :x: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :x: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: |
CPython 3.10 | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :heavy_check_mark: | :heavy_check_mark: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :heavy_check_mark: |
CPython 3.11 | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :heavy_check_mark: | :heavy_check_mark: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :heavy_check_mark: |
CPython 3.8 | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :heavy_check_mark: | :heavy_check_mark: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :heavy_check_mark: |
[cp 3.8 | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :x: | :x: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :x: | :black_circle: | :x: | :black_circle: |
CPython 3.9 | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :heavy_check_mark: | :heavy_check_mark: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :heavy_check_mark: |
[cp 3.9 | :black_circle: | :black_circle: | :black_circle: | :x: | :black_circle: | :x: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :x: | :black_circle: | :black_circle: | :x: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: | :black_circle: |
