# Build summary
Successfully built 33% of wheels
## Details:
| ID  | Ok  | Build | Error |
| :-: | :-: | :---- | ----- |
|     1 | :heavy_check_mark: | cp310-macosx_x86_64 |   |
|     2 | :heavy_check_mark: | cp310-manylinux_x86_64 |   |
|     3 | :heavy_check_mark: | cp310-musllinux_x86_64 |   |
|     4 | :heavy_check_mark: | cp311-macosx_x86_64 |   |
|     5 | :heavy_check_mark: | cp311-manylinux_x86_64 |   |
|     6 | :heavy_check_mark: | cp311-musllinux_x86_64 |   |
|     7 | :heavy_check_mark: | cp38-macosx_x86_64 |   |
|     8 | :heavy_check_mark: | cp38-manylinux_x86_64 |   |
|     9 | :heavy_check_mark: | cp38-musllinux_x86_64 |   |
|    10 | :heavy_check_mark: | cp39-macosx_x86_64 |   |
|    11 | :heavy_check_mark: | cp39-manylinux_x86_64 |   |
|    12 | :heavy_check_mark: | cp39-musllinux_x86_64 |   |
|    13 | :x: | [cp310-win32](#cp310-win32) |  failed with code 1. None |
|    14 | :x: | [cp310-win_amd64](#cp310-win_amd64) |  failed with code 1. None |
|    15 | :x: | [cp311-win32](#cp311-win32) |  failed with code 1. None |
|    16 | :x: | [cp311-win_amd64](#cp311-win_amd64) |  failed with code 1. None |
|    17 | :x: | [cp38-win32](#cp38-win32) |  failed with code 1. None |
|    18 | :x: | [cp38-win_amd64](#cp38-win_amd64) |  failed with code 1. None |
|    19 | :x: | [cp39-win32](#cp39-win32) |  failed with code 1. None |
|    20 | :x: | [cp39-win_amd64](#cp39-win_amd64) |  failed with code 1. None |
|    21 | :x: | [pp38-win_amd64](#pp38-win_amd64) |  failed with code 2. None |
|    22 | :x: | [pp39-win_amd64](#pp39-win_amd64) |  failed with code 2. None |
|    23 | :x: | [pp38-macosx_x86_64](#pp38-macosx_x86_64) | ::error::Command ['/bin/sh', '-c', 'pytest /Users/runner/work/abrain/abrain/tests -ra --small-scale --test-evolution\n'] failed with code 2. None |
|    24 | :x: | [pp39-macosx_x86_64](#pp39-macosx_x86_64) | ::error::Command ['/bin/sh', '-c', 'pytest /Users/runner/work/abrain/abrain/tests -ra --small-scale --test-evolution\n'] failed with code 2. None |
|    25 | :x: | [cp310-musllinux_i686](#cp310-musllinux_i686) | ::error::Command ['pip', 'install', '/tmp/cibuildwheel/repaired_wheel/abrain-0.1b0-cp310-cp310-musllinux_1_1_i686.whl[tests]'] failed with code 1.  |
|    26 | :x: | [cp311-musllinux_i686](#cp311-musllinux_i686) | ::error::Command ['pip', 'install', '/tmp/cibuildwheel/repaired_wheel/abrain-0.1b0-cp311-cp311-musllinux_1_1_i686.whl[tests]'] failed with code 1.  |
|    27 | :x: | [cp38-musllinux_i686](#cp38-musllinux_i686) | ::error::Command ['pip', 'install', '/tmp/cibuildwheel/repaired_wheel/abrain-0.1b0-cp38-cp38-musllinux_1_1_i686.whl[tests]'] failed with code 1.  |
|    28 | :x: | [cp39-musllinux_i686](#cp39-musllinux_i686) | ::error::Command ['pip', 'install', '/tmp/cibuildwheel/repaired_wheel/abrain-0.1b0-cp39-cp39-musllinux_1_1_i686.whl[tests]'] failed with code 1.  |
|    29 | :x: | [cp310-manylinux_i686](#cp310-manylinux_i686) | ::error::Command ['sh', '-c', 'pytest /project/tests -ra --small-scale --test-evolution\n'] failed with code 1.  |
|    30 | :x: | [cp311-manylinux_i686](#cp311-manylinux_i686) | ::error::Command ['sh', '-c', 'pytest /project/tests -ra --small-scale --test-evolution\n'] failed with code 1.  |
|    31 | :x: | [cp38-manylinux_i686](#cp38-manylinux_i686) | ::error::Command ['sh', '-c', 'pytest /project/tests -ra --small-scale --test-evolution\n'] failed with code 1.  |
|    32 | :x: | [cp39-manylinux_i686](#cp39-manylinux_i686) | ::error::Command ['sh', '-c', 'pytest /project/tests -ra --small-scale --test-evolution\n'] failed with code 1.  |
|    33 | :x: | [pp38-manylinux_i686](#pp38-manylinux_i686) | ::error::Command ['sh', '-c', 'pytest /project/tests -ra --small-scale --test-evolution\n'] failed with code 2.  |
|    34 | :x: | [pp38-manylinux_x86_64](#pp38-manylinux_x86_64) | ::error::Command ['sh', '-c', 'pytest /project/tests -ra --small-scale --test-evolution\n'] failed with code 2.  |
|    35 | :x: | [pp39-manylinux_i686](#pp39-manylinux_i686) | ::error::Command ['sh', '-c', 'pytest /project/tests -ra --small-scale --test-evolution\n'] failed with code 2.  |
|    36 | :x: | [pp39-manylinux_x86_64](#pp39-manylinux_x86_64) | ::error::Command ['sh', '-c', 'pytest /project/tests -ra --small-scale --test-evolution\n'] failed with code 2.  |
## cp38-manylinux_i686
FAILED ../../../project/tests/test_cppn.py::test_outputs_equals[s_0] - assert...
FAILED ../../../project/tests/test_cppn.py::test_outputs_equals[s_1] - assert...
================= 2 failed, 69 passed, 1190 skipped in 31.19s ==================
::error::Command ['sh', '-c', 'pytest /project/tests -ra --small-scale --test-evolution\n'] failed with code 1. 
## cp39-manylinux_i686
FAILED ../../../project/tests/test_cppn.py::test_outputs_equals[s_0] - assert...
FAILED ../../../project/tests/test_cppn.py::test_outputs_equals[s_1] - assert...
================= 2 failed, 69 passed, 1190 skipped in 31.89s ==================
::error::Command ['sh', '-c', 'pytest /project/tests -ra --small-scale --test-evolution\n'] failed with code 1. 
## cp310-manylinux_i686
FAILED ../../../project/tests/test_cppn.py::test_outputs_equals[s_0] - assert...
FAILED ../../../project/tests/test_cppn.py::test_outputs_equals[s_1] - assert...
================= 2 failed, 69 passed, 1190 skipped in 31.25s ==================
::error::Command ['sh', '-c', 'pytest /project/tests -ra --small-scale --test-evolution\n'] failed with code 1. 
## cp311-manylinux_i686
FAILED ../../../project/tests/test_cppn.py::test_outputs_equals[s_0] - assert...
FAILED ../../../project/tests/test_cppn.py::test_outputs_equals[s_1] - assert...
================= 2 failed, 69 passed, 1190 skipped in 30.71s ==================
::error::Command ['sh', '-c', 'pytest /project/tests -ra --small-scale --test-evolution\n'] failed with code 1. 
## pp38-manylinux_x86_64
collected 587 items / 1 error
_____________________ ERROR collecting tests/test_cppn.py ______________________
ERROR ../../../project/tests/test_cppn.py - ImportWarning: can't resolve pack...
!!!!!!!!!!!!!!!!!!!! Interrupted: 1 error during collection !!!!!!!!!!!!!!!!!!!!
=============================== 1 error in 1.28s ===============================
::error::Command ['sh', '-c', 'pytest /project/tests -ra --small-scale --test-evolution\n'] failed with code 2. 
## pp39-manylinux_x86_64
collected 587 items / 1 error
_____________________ ERROR collecting tests/test_cppn.py ______________________
ERROR ../../../project/tests/test_cppn.py - ImportWarning: can't resolve pack...
!!!!!!!!!!!!!!!!!!!! Interrupted: 1 error during collection !!!!!!!!!!!!!!!!!!!!
=============================== 1 error in 1.26s ===============================
::error::Command ['sh', '-c', 'pytest /project/tests -ra --small-scale --test-evolution\n'] failed with code 2. 
## pp38-manylinux_i686
collected 587 items / 1 error
_____________________ ERROR collecting tests/test_cppn.py ______________________
ERROR ../../../project/tests/test_cppn.py - ImportWarning: can't resolve pack...
!!!!!!!!!!!!!!!!!!!! Interrupted: 1 error during collection !!!!!!!!!!!!!!!!!!!!
=============================== 1 error in 1.51s ===============================
::error::Command ['sh', '-c', 'pytest /project/tests -ra --small-scale --test-evolution\n'] failed with code 2. 
## pp39-manylinux_i686
collected 587 items / 1 error
_____________________ ERROR collecting tests/test_cppn.py ______________________
ERROR ../../../project/tests/test_cppn.py - ImportWarning: can't resolve pack...
!!!!!!!!!!!!!!!!!!!! Interrupted: 1 error during collection !!!!!!!!!!!!!!!!!!!!
=============================== 1 error in 2.16s ===============================
::error::Command ['sh', '-c', 'pytest /project/tests -ra --small-scale --test-evolution\n'] failed with code 2. 
## cp38-musllinux_i686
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
::error::Command ['pip', 'install', '/tmp/cibuildwheel/repaired_wheel/abrain-0.1b0-cp38-cp38-musllinux_1_1_i686.whl[tests]'] failed with code 1. 
## cp39-musllinux_i686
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
::error::Command ['pip', 'install', '/tmp/cibuildwheel/repaired_wheel/abrain-0.1b0-cp39-cp39-musllinux_1_1_i686.whl[tests]'] failed with code 1. 
## cp310-musllinux_i686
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
::error::Command ['pip', 'install', '/tmp/cibuildwheel/repaired_wheel/abrain-0.1b0-cp310-cp310-musllinux_1_1_i686.whl[tests]'] failed with code 1. 
## cp311-musllinux_i686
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
::error::Command ['pip', 'install', '/tmp/cibuildwheel/repaired_wheel/abrain-0.1b0-cp311-cp311-musllinux_1_1_i686.whl[tests]'] failed with code 1. 
## pp38-macosx_x86_64
collected 587 items / 1 error
_____________________ ERROR collecting tests/test_cppn.py ______________________
ERROR ../../../../../../../../../Users/runner/work/abrain/abrain/tests/test_cppn.py - ImportWarning: can't resolve package from __spec__ or __package__, falling back on __name__ and __path__
!!!!!!!!!!!!!!!!!!!! Interrupted: 1 error during collection !!!!!!!!!!!!!!!!!!!!
=============================== 1 error in 9.31s ===============================
::error::Command ['/bin/sh', '-c', 'pytest /Users/runner/work/abrain/abrain/tests -ra --small-scale --test-evolution\n'] failed with code 2. None
## pp39-macosx_x86_64
collected 587 items / 1 error
_____________________ ERROR collecting tests/test_cppn.py ______________________
ERROR ../../../../../../../../../Users/runner/work/abrain/abrain/tests/test_cppn.py - ImportWarning: can't resolve package from __spec__ or __package__, falling back on __name__ and __path__
!!!!!!!!!!!!!!!!!!!! Interrupted: 1 error during collection !!!!!!!!!!!!!!!!!!!!
=============================== 1 error in 3.54s ===============================
::error::Command ['/bin/sh', '-c', 'pytest /Users/runner/work/abrain/abrain/tests -ra --small-scale --test-evolution\n'] failed with code 2. None
## cp38-win32
Attempt to use original download file name failed for 'C:\ProgramData\chocolatey\lib\Graphviz\tools\graphviz-7.0.6 (64-bit) EXE installer.exe'.
FAILED D:\a\abrain\abrain\tests\test_ann.py::test_view_neurons_interactive[1-10] - UnicodeEncodeError: 'charmap' codec can't encode character '\u25c4' in position 276398: character maps to <undefined>
================= 1 failed, 70 passed, 1190 skipped in 45.74s =================
::error::Command pytest D:\a\abrain\abrain/tests -ra --small-scale --test-evolution
 failed with code 1. None
## cp38-win_amd64
Attempt to use original download file name failed for 'C:\ProgramData\chocolatey\lib\Graphviz\tools\graphviz-7.0.6 (64-bit) EXE installer.exe'.
FAILED D:\a\abrain\abrain\tests\test_ann.py::test_view_neurons_interactive[1-10] - UnicodeEncodeError: 'charmap' codec can't encode character '\u25c4' in position 276398: character maps to <undefined>
================= 1 failed, 70 passed, 1190 skipped in 51.59s =================
::error::Command pytest D:\a\abrain\abrain/tests -ra --small-scale --test-evolution
 failed with code 1. None
## cp39-win32
Attempt to use original download file name failed for 'C:\ProgramData\chocolatey\lib\Graphviz\tools\graphviz-7.0.6 (64-bit) EXE installer.exe'.
FAILED D:\a\abrain\abrain\tests\test_ann.py::test_view_neurons_interactive[1-10] - UnicodeEncodeError: 'charmap' codec can't encode character '\u25c4' in position 276398: character maps to <undefined>
================= 1 failed, 70 passed, 1190 skipped in 43.46s =================
::error::Command pytest D:\a\abrain\abrain/tests -ra --small-scale --test-evolution
 failed with code 1. None
## cp39-win_amd64
Attempt to use original download file name failed for 'C:\ProgramData\chocolatey\lib\Graphviz\tools\graphviz-7.0.6 (64-bit) EXE installer.exe'.
FAILED D:\a\abrain\abrain\tests\test_ann.py::test_view_neurons_interactive[1-10] - UnicodeEncodeError: 'charmap' codec can't encode character '\u25c4' in position 276398: character maps to <undefined>
================= 1 failed, 70 passed, 1190 skipped in 45.35s =================
::error::Command pytest D:\a\abrain\abrain/tests -ra --small-scale --test-evolution
 failed with code 1. None
## cp310-win32
Attempt to use original download file name failed for 'C:\ProgramData\chocolatey\lib\Graphviz\tools\graphviz-7.0.6 (64-bit) EXE installer.exe'.
FAILED D:\a\abrain\abrain\tests\test_ann.py::test_view_neurons_interactive[1-10] - UnicodeEncodeError: 'charmap' codec can't encode character '\u25c4' in position 276398: character maps to <undefined>
================= 1 failed, 70 passed, 1190 skipped in 47.41s =================
::error::Command pytest D:\a\abrain\abrain/tests -ra --small-scale --test-evolution
 failed with code 1. None
## cp310-win_amd64
Attempt to use original download file name failed for 'C:\ProgramData\chocolatey\lib\Graphviz\tools\graphviz-7.0.6 (64-bit) EXE installer.exe'.
FAILED D:\a\abrain\abrain\tests\test_ann.py::test_view_neurons_interactive[1-10] - UnicodeEncodeError: 'charmap' codec can't encode character '\u25c4' in position 276398: character maps to <undefined>
================= 1 failed, 70 passed, 1190 skipped in 53.76s =================
::error::Command pytest D:\a\abrain\abrain/tests -ra --small-scale --test-evolution
 failed with code 1. None
## cp311-win32
Attempt to use original download file name failed for 'C:\ProgramData\chocolatey\lib\Graphviz\tools\graphviz-7.0.6 (64-bit) EXE installer.exe'.
FAILED D:\a\abrain\abrain\tests\test_ann.py::test_view_neurons_interactive[1-10] - UnicodeEncodeError: 'charmap' codec can't encode character '\u25c4' in position 276398: character maps to <undefined>
================= 1 failed, 70 passed, 1190 skipped in 46.05s =================
::error::Command pytest D:\a\abrain\abrain/tests -ra --small-scale --test-evolution
 failed with code 1. None
## cp311-win_amd64
Attempt to use original download file name failed for 'C:\ProgramData\chocolatey\lib\Graphviz\tools\graphviz-7.0.6 (64-bit) EXE installer.exe'.
FAILED D:\a\abrain\abrain\tests\test_ann.py::test_view_neurons_interactive[1-10] - UnicodeEncodeError: 'charmap' codec can't encode character '\u25c4' in position 276398: character maps to <undefined>
================= 1 failed, 70 passed, 1190 skipped in 32.28s =================
::error::Command pytest D:\a\abrain\abrain/tests -ra --small-scale --test-evolution
 failed with code 1. None
## pp38-win_amd64
Attempt to use original download file name failed for 'C:\ProgramData\chocolatey\lib\Graphviz\tools\graphviz-7.0.6 (64-bit) EXE installer.exe'.
collected 587 items / 1 error
_____________________ ERROR collecting tests/test_cppn.py _____________________
ERROR D:\a\abrain\abrain\tests\test_cppn.py - ImportWarning: can't resolve package from __spec__ or __package__, falling back on __name__ and __path__
!!!!!!!!!!!!!!!!!!! Interrupted: 1 error during collection !!!!!!!!!!!!!!!!!!!!
============================== 1 error in 1.85s ===============================
::error::Command pytest D:\a\abrain\abrain/tests -ra --small-scale --test-evolution
 failed with code 2. None
## pp39-win_amd64
Attempt to use original download file name failed for 'C:\ProgramData\chocolatey\lib\Graphviz\tools\graphviz-7.0.6 (64-bit) EXE installer.exe'.
collected 587 items / 1 error
_____________________ ERROR collecting tests/test_cppn.py _____________________
ERROR D:\a\abrain\abrain\tests\test_cppn.py - ImportWarning: can't resolve package from __spec__ or __package__, falling back on __name__ and __path__
!!!!!!!!!!!!!!!!!!! Interrupted: 1 error during collection !!!!!!!!!!!!!!!!!!!!
============================== 1 error in 1.84s ===============================
::error::Command pytest D:\a\abrain\abrain/tests -ra --small-scale --test-evolution
 failed with code 2. None
