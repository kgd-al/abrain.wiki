# Build summary
Generated on Sat Apr 22 06:16:37 UTC 2023
| | macosx<br>(x86_64) | manylinux<br>(i686) | manylinux<br>(x86_64) | musllinux<br>(i686) | musllinux<br>(x86_64) | win32 | win<br>(amd64) |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| CPython 3.10 | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| CPython 3.11 | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| CPython 3.8 | [:x:](https://github.com/kgd-al/abrain/wiki/wheels/##cp38-macosx_x86_64) | [:x:](https://github.com/kgd-al/abrain/wiki/wheels/##cp38-manylinux_i686) | [:x:](https://github.com/kgd-al/abrain/wiki/wheels/##cp38-manylinux_x86_64) | [:x:](https://github.com/kgd-al/abrain/wiki/wheels/##cp38-musllinux_i686) | [:x:](https://github.com/kgd-al/abrain/wiki/wheels/##cp38-musllinux_x86_64) | [:x:](https://github.com/kgd-al/abrain/wiki/wheels/##cp38-win32) | [:x:](https://github.com/kgd-al/abrain/wiki/wheels/##cp38-win_amd64) |
| CPython 3.9 | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| PyPy 3.8 | [:x:](https://github.com/kgd-al/abrain/wiki/wheels/##pp38-macosx_x86_64) | [:x:](https://github.com/kgd-al/abrain/wiki/wheels/##pp38-manylinux_i686) | [:x:](https://github.com/kgd-al/abrain/wiki/wheels/##pp38-manylinux_x86_64) | :black_circle: | :black_circle: | :black_circle: | [:x:](https://github.com/kgd-al/abrain/wiki/wheels/##pp38-win_amd64) |
| PyPy 3.9 | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :black_circle: | :black_circle: | :black_circle: | :heavy_check_mark: |

<details><summary>Matrix build log</summary><p>
Input lines:
cp38-manylinux_x86_64|CPython 3.8|manylinux<br>(x86_64)|1
cp39-manylinux_x86_64|CPython 3.9|manylinux<br>(x86_64)|0
cp310-manylinux_x86_64|CPython 3.10|manylinux<br>(x86_64)|0
cp311-manylinux_x86_64|CPython 3.11|manylinux<br>(x86_64)|0
cp38-manylinux_i686|CPython 3.8|manylinux<br>(i686)|1
cp39-manylinux_i686|CPython 3.9|manylinux<br>(i686)|0
cp310-manylinux_i686|CPython 3.10|manylinux<br>(i686)|0
cp311-manylinux_i686|CPython 3.11|manylinux<br>(i686)|0
pp38-manylinux_x86_64|PyPy 3.8|manylinux<br>(x86_64)|1
pp39-manylinux_x86_64|PyPy 3.9|manylinux<br>(x86_64)|0
pp38-manylinux_i686|PyPy 3.8|manylinux<br>(i686)|1
pp39-manylinux_i686|PyPy 3.9|manylinux<br>(i686)|0
cp38-musllinux_x86_64|CPython 3.8|musllinux<br>(x86_64)|1
cp39-musllinux_x86_64|CPython 3.9|musllinux<br>(x86_64)|0
cp310-musllinux_x86_64|CPython 3.10|musllinux<br>(x86_64)|0
cp311-musllinux_x86_64|CPython 3.11|musllinux<br>(x86_64)|0
cp38-musllinux_i686|CPython 3.8|musllinux<br>(i686)|1
cp39-musllinux_i686|CPython 3.9|musllinux<br>(i686)|0
cp310-musllinux_i686|CPython 3.10|musllinux<br>(i686)|0
cp311-musllinux_i686|CPython 3.11|musllinux<br>(i686)|0
cp38-macosx_x86_64|CPython 3.8|macosx<br>(x86_64)|1
cp39-macosx_x86_64|CPython 3.9|macosx<br>(x86_64)|0
cp310-macosx_x86_64|CPython 3.10|macosx<br>(x86_64)|0
cp311-macosx_x86_64|CPython 3.11|macosx<br>(x86_64)|0
pp38-macosx_x86_64|PyPy 3.8|macosx<br>(x86_64)|1
pp39-macosx_x86_64|PyPy 3.9|macosx<br>(x86_64)|0
cp38-win32|CPython 3.8|win32|1
cp38-win_amd64|CPython 3.8|win<br>(amd64)|1
cp39-win32|CPython 3.9|win32|0
cp39-win_amd64|CPython 3.9|win<br>(amd64)|0
cp310-win32|CPython 3.10|win32|0
cp310-win_amd64|CPython 3.10|win<br>(amd64)|0
cp311-win32|CPython 3.11|win32|0
cp311-win_amd64|CPython 3.11|win<br>(amd64)|0
pp38-win_amd64|PyPy 3.8|win<br>(amd64)|1
pp39-win_amd64|PyPy 3.9|win<br>(amd64)|0
Processed as:
d[CPython 3.8][manylinux<br>(x86_64)] = 1; r[CPython 3.8] = 1; c[manylinux<br>(x86_64)] = 1; b[CPython 3.8][manylinux<br>(x86_64)] = cp38-manylinux_x86_64d[CPython 3.9][manylinux<br>(x86_64)] = 0; r[CPython 3.9] = 1; c[manylinux<br>(x86_64)] = 1; b[CPython 3.9][manylinux<br>(x86_64)] = cp39-manylinux_x86_64d[CPython 3.10][manylinux<br>(x86_64)] = 0; r[CPython 3.10] = 1; c[manylinux<br>(x86_64)] = 1; b[CPython 3.10][manylinux<br>(x86_64)] = cp310-manylinux_x86_64d[CPython 3.11][manylinux<br>(x86_64)] = 0; r[CPython 3.11] = 1; c[manylinux<br>(x86_64)] = 1; b[CPython 3.11][manylinux<br>(x86_64)] = cp311-manylinux_x86_64d[CPython 3.8][manylinux<br>(i686)] = 1; r[CPython 3.8] = 1; c[manylinux<br>(i686)] = 1; b[CPython 3.8][manylinux<br>(i686)] = cp38-manylinux_i686d[CPython 3.9][manylinux<br>(i686)] = 0; r[CPython 3.9] = 1; c[manylinux<br>(i686)] = 1; b[CPython 3.9][manylinux<br>(i686)] = cp39-manylinux_i686d[CPython 3.10][manylinux<br>(i686)] = 0; r[CPython 3.10] = 1; c[manylinux<br>(i686)] = 1; b[CPython 3.10][manylinux<br>(i686)] = cp310-manylinux_i686d[CPython 3.11][manylinux<br>(i686)] = 0; r[CPython 3.11] = 1; c[manylinux<br>(i686)] = 1; b[CPython 3.11][manylinux<br>(i686)] = cp311-manylinux_i686d[PyPy 3.8][manylinux<br>(x86_64)] = 1; r[PyPy 3.8] = 1; c[manylinux<br>(x86_64)] = 1; b[PyPy 3.8][manylinux<br>(x86_64)] = pp38-manylinux_x86_64d[PyPy 3.9][manylinux<br>(x86_64)] = 0; r[PyPy 3.9] = 1; c[manylinux<br>(x86_64)] = 1; b[PyPy 3.9][manylinux<br>(x86_64)] = pp39-manylinux_x86_64d[PyPy 3.8][manylinux<br>(i686)] = 1; r[PyPy 3.8] = 1; c[manylinux<br>(i686)] = 1; b[PyPy 3.8][manylinux<br>(i686)] = pp38-manylinux_i686d[PyPy 3.9][manylinux<br>(i686)] = 0; r[PyPy 3.9] = 1; c[manylinux<br>(i686)] = 1; b[PyPy 3.9][manylinux<br>(i686)] = pp39-manylinux_i686d[CPython 3.8][musllinux<br>(x86_64)] = 1; r[CPython 3.8] = 1; c[musllinux<br>(x86_64)] = 1; b[CPython 3.8][musllinux<br>(x86_64)] = cp38-musllinux_x86_64d[CPython 3.9][musllinux<br>(x86_64)] = 0; r[CPython 3.9] = 1; c[musllinux<br>(x86_64)] = 1; b[CPython 3.9][musllinux<br>(x86_64)] = cp39-musllinux_x86_64d[CPython 3.10][musllinux<br>(x86_64)] = 0; r[CPython 3.10] = 1; c[musllinux<br>(x86_64)] = 1; b[CPython 3.10][musllinux<br>(x86_64)] = cp310-musllinux_x86_64d[CPython 3.11][musllinux<br>(x86_64)] = 0; r[CPython 3.11] = 1; c[musllinux<br>(x86_64)] = 1; b[CPython 3.11][musllinux<br>(x86_64)] = cp311-musllinux_x86_64d[CPython 3.8][musllinux<br>(i686)] = 1; r[CPython 3.8] = 1; c[musllinux<br>(i686)] = 1; b[CPython 3.8][musllinux<br>(i686)] = cp38-musllinux_i686d[CPython 3.9][musllinux<br>(i686)] = 0; r[CPython 3.9] = 1; c[musllinux<br>(i686)] = 1; b[CPython 3.9][musllinux<br>(i686)] = cp39-musllinux_i686d[CPython 3.10][musllinux<br>(i686)] = 0; r[CPython 3.10] = 1; c[musllinux<br>(i686)] = 1; b[CPython 3.10][musllinux<br>(i686)] = cp310-musllinux_i686d[CPython 3.11][musllinux<br>(i686)] = 0; r[CPython 3.11] = 1; c[musllinux<br>(i686)] = 1; b[CPython 3.11][musllinux<br>(i686)] = cp311-musllinux_i686d[CPython 3.8][macosx<br>(x86_64)] = 1; r[CPython 3.8] = 1; c[macosx<br>(x86_64)] = 1; b[CPython 3.8][macosx<br>(x86_64)] = cp38-macosx_x86_64d[CPython 3.9][macosx<br>(x86_64)] = 0; r[CPython 3.9] = 1; c[macosx<br>(x86_64)] = 1; b[CPython 3.9][macosx<br>(x86_64)] = cp39-macosx_x86_64d[CPython 3.10][macosx<br>(x86_64)] = 0; r[CPython 3.10] = 1; c[macosx<br>(x86_64)] = 1; b[CPython 3.10][macosx<br>(x86_64)] = cp310-macosx_x86_64d[CPython 3.11][macosx<br>(x86_64)] = 0; r[CPython 3.11] = 1; c[macosx<br>(x86_64)] = 1; b[CPython 3.11][macosx<br>(x86_64)] = cp311-macosx_x86_64d[PyPy 3.8][macosx<br>(x86_64)] = 1; r[PyPy 3.8] = 1; c[macosx<br>(x86_64)] = 1; b[PyPy 3.8][macosx<br>(x86_64)] = pp38-macosx_x86_64d[PyPy 3.9][macosx<br>(x86_64)] = 0; r[PyPy 3.9] = 1; c[macosx<br>(x86_64)] = 1; b[PyPy 3.9][macosx<br>(x86_64)] = pp39-macosx_x86_64d[CPython 3.8][win32] = 1; r[CPython 3.8] = 1; c[win32] = 1; b[CPython 3.8][win32] = cp38-win32d[CPython 3.8][win<br>(amd64)] = 1; r[CPython 3.8] = 1; c[win<br>(amd64)] = 1; b[CPython 3.8][win<br>(amd64)] = cp38-win_amd64d[CPython 3.9][win32] = 0; r[CPython 3.9] = 1; c[win32] = 1; b[CPython 3.9][win32] = cp39-win32d[CPython 3.9][win<br>(amd64)] = 0; r[CPython 3.9] = 1; c[win<br>(amd64)] = 1; b[CPython 3.9][win<br>(amd64)] = cp39-win_amd64d[CPython 3.10][win32] = 0; r[CPython 3.10] = 1; c[win32] = 1; b[CPython 3.10][win32] = cp310-win32d[CPython 3.10][win<br>(amd64)] = 0; r[CPython 3.10] = 1; c[win<br>(amd64)] = 1; b[CPython 3.10][win<br>(amd64)] = cp310-win_amd64d[CPython 3.11][win32] = 0; r[CPython 3.11] = 1; c[win32] = 1; b[CPython 3.11][win32] = cp311-win32d[CPython 3.11][win<br>(amd64)] = 0; r[CPython 3.11] = 1; c[win<br>(amd64)] = 1; b[CPython 3.11][win<br>(amd64)] = cp311-win_amd64d[PyPy 3.8][win<br>(amd64)] = 1; r[PyPy 3.8] = 1; c[win<br>(amd64)] = 1; b[PyPy 3.8][win<br>(amd64)] = pp38-win_amd64d[PyPy 3.9][win<br>(amd64)] = 0; r[PyPy 3.9] = 1; c[win<br>(amd64)] = 1; b[PyPy 3.9][win<br>(amd64)] = pp39-win_amd64CPython 3.10 macosx<br>(x86_64) 0 :heavy_check_mark:
CPython 3.10 manylinux<br>(i686) 0 :heavy_check_mark:
CPython 3.10 manylinux<br>(x86_64) 0 :heavy_check_mark:
CPython 3.10 musllinux<br>(i686) 0 :heavy_check_mark:
CPython 3.10 musllinux<br>(x86_64) 0 :heavy_check_mark:
CPython 3.10 win32 0 :heavy_check_mark:
CPython 3.10 win<br>(amd64) 0 :heavy_check_mark:
CPython 3.11 macosx<br>(x86_64) 0 :heavy_check_mark:
CPython 3.11 manylinux<br>(i686) 0 :heavy_check_mark:
CPython 3.11 manylinux<br>(x86_64) 0 :heavy_check_mark:
CPython 3.11 musllinux<br>(i686) 0 :heavy_check_mark:
CPython 3.11 musllinux<br>(x86_64) 0 :heavy_check_mark:
CPython 3.11 win32 0 :heavy_check_mark:
CPython 3.11 win<br>(amd64) 0 :heavy_check_mark:
CPython 3.8 macosx<br>(x86_64) 1 [:x:](https://github.com/kgd-al/abrain/wiki/wheels/##cp38-macosx_x86_64)
CPython 3.8 manylinux<br>(i686) 1 [:x:](https://github.com/kgd-al/abrain/wiki/wheels/##cp38-manylinux_i686)
CPython 3.8 manylinux<br>(x86_64) 1 [:x:](https://github.com/kgd-al/abrain/wiki/wheels/##cp38-manylinux_x86_64)
CPython 3.8 musllinux<br>(i686) 1 [:x:](https://github.com/kgd-al/abrain/wiki/wheels/##cp38-musllinux_i686)
CPython 3.8 musllinux<br>(x86_64) 1 [:x:](https://github.com/kgd-al/abrain/wiki/wheels/##cp38-musllinux_x86_64)
CPython 3.8 win32 1 [:x:](https://github.com/kgd-al/abrain/wiki/wheels/##cp38-win32)
CPython 3.8 win<br>(amd64) 1 [:x:](https://github.com/kgd-al/abrain/wiki/wheels/##cp38-win_amd64)
CPython 3.9 macosx<br>(x86_64) 0 :heavy_check_mark:
CPython 3.9 manylinux<br>(i686) 0 :heavy_check_mark:
CPython 3.9 manylinux<br>(x86_64) 0 :heavy_check_mark:
CPython 3.9 musllinux<br>(i686) 0 :heavy_check_mark:
CPython 3.9 musllinux<br>(x86_64) 0 :heavy_check_mark:
CPython 3.9 win32 0 :heavy_check_mark:
CPython 3.9 win<br>(amd64) 0 :heavy_check_mark:
PyPy 3.8 macosx<br>(x86_64) 1 [:x:](https://github.com/kgd-al/abrain/wiki/wheels/##pp38-macosx_x86_64)
PyPy 3.8 manylinux<br>(i686) 1 [:x:](https://github.com/kgd-al/abrain/wiki/wheels/##pp38-manylinux_i686)
PyPy 3.8 manylinux<br>(x86_64) 1 [:x:](https://github.com/kgd-al/abrain/wiki/wheels/##pp38-manylinux_x86_64)
PyPy 3.8 musllinux<br>(i686)  :black_circle:
PyPy 3.8 musllinux<br>(x86_64)  :black_circle:
PyPy 3.8 win32  :black_circle:
PyPy 3.8 win<br>(amd64) 1 [:x:](https://github.com/kgd-al/abrain/wiki/wheels/##pp38-win_amd64)
PyPy 3.9 macosx<br>(x86_64) 0 :heavy_check_mark:
PyPy 3.9 manylinux<br>(i686) 0 :heavy_check_mark:
PyPy 3.9 manylinux<br>(x86_64) 0 :heavy_check_mark:
PyPy 3.9 musllinux<br>(i686)  :black_circle:
PyPy 3.9 musllinux<br>(x86_64)  :black_circle:
PyPy 3.9 win32  :black_circle:
PyPy 3.9 win<br>(amd64) 0 :heavy_check_mark:
</p></details>
Successfully built 69% of wheels

## Unsuccessful builds:
|     | Build | Error |
| :-: | :---- | ----- |
| :x: | [cp38-macosx_x86_64](https://github.com/kgd-al/abrain/wiki/wheels/#cp38-macosx_x86_64) | Command ['/bin/sh', '-c', 'pytest /Users/runner/work/abrain/abrain/tests -ra --small-scale --test-evolution\n'] failed with code 2. None |
| :x: | [pp38-macosx_x86_64](https://github.com/kgd-al/abrain/wiki/wheels/#pp38-macosx_x86_64) | Command ['/bin/sh', '-c', 'pytest /Users/runner/work/abrain/abrain/tests -ra --small-scale --test-evolution\n'] failed with code 2. None |
| :x: | [cp38-manylinux_i686](https://github.com/kgd-al/abrain/wiki/wheels/#cp38-manylinux_i686) | Command ['sh', '-c', 'pytest /project/tests -ra --small-scale --test-evolution\n'] failed with code 2.  |
| :x: | [cp38-manylinux_x86_64](https://github.com/kgd-al/abrain/wiki/wheels/#cp38-manylinux_x86_64) | Command ['sh', '-c', 'pytest /project/tests -ra --small-scale --test-evolution\n'] failed with code 2.  |
| :x: | [cp38-musllinux_i686](https://github.com/kgd-al/abrain/wiki/wheels/#cp38-musllinux_i686) | Command ['sh', '-c', 'pytest /project/tests -ra --small-scale --test-evolution\n'] failed with code 2.  |
| :x: | [cp38-musllinux_x86_64](https://github.com/kgd-al/abrain/wiki/wheels/#cp38-musllinux_x86_64) | Command ['sh', '-c', 'pytest /project/tests -ra --small-scale --test-evolution\n'] failed with code 2.  |
| :x: | [pp38-manylinux_i686](https://github.com/kgd-al/abrain/wiki/wheels/#pp38-manylinux_i686) | Command ['sh', '-c', 'pytest /project/tests -ra --small-scale --test-evolution\n'] failed with code 2.  |
| :x: | [pp38-manylinux_x86_64](https://github.com/kgd-al/abrain/wiki/wheels/#pp38-manylinux_x86_64) | Command ['sh', '-c', 'pytest /project/tests -ra --small-scale --test-evolution\n'] failed with code 2.  |
| :x: | [cp38-win32](https://github.com/kgd-al/abrain/wiki/wheels/#cp38-win32) | Command pytest D:\a\abrain\abrain/tests -ra --small-scale --test-evolution failed with code 2. None |
| :x: | [cp38-win_amd64](https://github.com/kgd-al/abrain/wiki/wheels/#cp38-win_amd64) | Command pytest D:\a\abrain\abrain/tests -ra --small-scale --test-evolution failed with code 2. None |
| :x: | [pp38-win_amd64](https://github.com/kgd-al/abrain/wiki/wheels/#pp38-win_amd64) | Command pytest D:\a\abrain\abrain/tests -ra --small-scale --test-evolution failed with code 2. None |

### Details:
#### cp38-macosx_x86_64
______________________ ERROR collecting tests/test_ann.py ______________________
        logger     = <Logger abrain.core.genome.mutations (WARNING)>
_____________________ ERROR collecting tests/test_cppn.py ______________________
___________________ ERROR collecting tests/test_evolution.py ___________________
____________________ ERROR collecting tests/test_genome.py _____________________
ERROR ../../../../../../../../../Users/runner/work/abrain/abrain/tests/test_ann.py - TypeError: 'type' object is not subscriptable
ERROR ../../../../../../../../../Users/runner/work/abrain/abrain/tests/test_cppn.py - KeyError: 'abrain'
ERROR ../../../../../../../../../Users/runner/work/abrain/abrain/tests/test_evolution.py - KeyError: 'abrain'
ERROR ../../../../../../../../../Users/runner/work/abrain/abrain/tests/test_genome.py - KeyError: 'abrain'
Command ['/bin/sh', '-c', 'pytest /Users/runner/work/abrain/abrain/tests -ra --small-scale --test-evolution\n'] failed with code 2. None
#### cp38-manylinux_i686
WARNING: The requested image's platform (linux/386) does not match the detected host platform (linux/amd64) and no specific platform was requested
______________________ ERROR collecting tests/test_ann.py ______________________
        logger     = <Logger abrain.core.genome.mutations (WARNING)>
_____________________ ERROR collecting tests/test_cppn.py ______________________
___________________ ERROR collecting tests/test_evolution.py ___________________
____________________ ERROR collecting tests/test_genome.py _____________________
ERROR ../../../project/tests/test_ann.py - TypeError: 'type' object is not su...
ERROR ../../../project/tests/test_cppn.py - KeyError: 'abrain'
ERROR ../../../project/tests/test_evolution.py - KeyError: 'abrain'
ERROR ../../../project/tests/test_genome.py - KeyError: 'abrain'
Command ['sh', '-c', 'pytest /project/tests -ra --small-scale --test-evolution\n'] failed with code 2. 
#### cp38-manylinux_x86_64
http://mirror.nl.leaseweb.net/epel/7/x86_64/repodata/b8e14eec6d545c158f0aee0e6a3c2ce60733eebe6e91d6406e790511a330b774-updateinfo.xml.bz2: [Errno 14] HTTP Error 404 - Not Found
______________________ ERROR collecting tests/test_ann.py ______________________
        logger     = <Logger abrain.core.genome.mutations (WARNING)>
_____________________ ERROR collecting tests/test_cppn.py ______________________
___________________ ERROR collecting tests/test_evolution.py ___________________
____________________ ERROR collecting tests/test_genome.py _____________________
ERROR ../../../project/tests/test_ann.py - TypeError: 'type' object is not su...
ERROR ../../../project/tests/test_cppn.py - KeyError: 'abrain'
ERROR ../../../project/tests/test_evolution.py - KeyError: 'abrain'
ERROR ../../../project/tests/test_genome.py - KeyError: 'abrain'
Command ['sh', '-c', 'pytest /project/tests -ra --small-scale --test-evolution\n'] failed with code 2. 
#### cp38-musllinux_i686
WARNING: The requested image's platform (linux/386) does not match the detected host platform (linux/amd64) and no specific platform was requested
______________________ ERROR collecting tests/test_ann.py ______________________
        logger     = <Logger abrain.core.genome.mutations (WARNING)>
_____________________ ERROR collecting tests/test_cppn.py ______________________
___________________ ERROR collecting tests/test_evolution.py ___________________
____________________ ERROR collecting tests/test_genome.py _____________________
ERROR ../../../project/tests/test_ann.py - TypeError: 'type' object is not su...
ERROR ../../../project/tests/test_cppn.py - KeyError: 'abrain'
ERROR ../../../project/tests/test_evolution.py - KeyError: 'abrain'
ERROR ../../../project/tests/test_genome.py - KeyError: 'abrain'
Command ['sh', '-c', 'pytest /project/tests -ra --small-scale --test-evolution\n'] failed with code 2. 
#### cp38-musllinux_x86_64
______________________ ERROR collecting tests/test_ann.py ______________________
        logger     = <Logger abrain.core.genome.mutations (WARNING)>
_____________________ ERROR collecting tests/test_cppn.py ______________________
___________________ ERROR collecting tests/test_evolution.py ___________________
____________________ ERROR collecting tests/test_genome.py _____________________
ERROR ../../../project/tests/test_ann.py - TypeError: 'type' object is not su...
ERROR ../../../project/tests/test_cppn.py - KeyError: 'abrain'
ERROR ../../../project/tests/test_evolution.py - KeyError: 'abrain'
ERROR ../../../project/tests/test_genome.py - KeyError: 'abrain'
Command ['sh', '-c', 'pytest /project/tests -ra --small-scale --test-evolution\n'] failed with code 2. 
#### cp38-win32
  D:\a\abrain\abrain\src\abrain\_cpp\phenotype\eshn.cpp(121,14): warning C4244: 'initializing': conversion from 'double' to 'float', possible loss of data [D:\a\abrain\abrain\build\temp.win32-cpython-38\Release\abrain._cpp\_cpp.vcxproj]
  C:\Program Files\Microsoft Visual Studio\2022\Enterprise\VC\Tools\MSVC\14.34.31933\include\xutility(231,77): warning C4244: 'argument': conversion from 'float' to 'uint', possible loss of data (compiling source file D:\a\abrain\abrain\src\abrain\_cpp\phenotype\eshn.cpp) [D:\a\abrain\abrain\build\temp.win32-cpython-38\Release\abrain._cpp\_cpp.vcxproj]
Attempt to use original download file name failed for 'C:\ProgramData\chocolatey\lib\Graphviz\tools\graphviz-8.0.3 (64-bit) EXE installer.exe'.
_____________________ ERROR collecting tests/test_ann.py ______________________
        logger     = <Logger abrain.core.genome.mutations (WARNING)>
_____________________ ERROR collecting tests/test_cppn.py _____________________
__________________ ERROR collecting tests/test_evolution.py ___________________
____________________ ERROR collecting tests/test_genome.py ____________________
ERROR D:\a\abrain\abrain\tests\test_ann.py - TypeError: 'type' object is not subscriptable
ERROR D:\a\abrain\abrain\tests\test_cppn.py - KeyError: 'abrain'
ERROR D:\a\abrain\abrain\tests\test_evolution.py - KeyError: 'abrain'
ERROR D:\a\abrain\abrain\tests\test_genome.py - KeyError: 'abrain'
Command pytest D:\a\abrain\abrain/tests -ra --small-scale --test-evolution
 failed with code 2. None
#### cp38-win_amd64
  D:\a\abrain\abrain\src\abrain\_cpp\phenotype\eshn.cpp(121,14): warning C4244: 'initializing': conversion from 'double' to 'float', possible loss of data [D:\a\abrain\abrain\build\temp.win-amd64-cpython-38\Release\abrain._cpp\_cpp.vcxproj]
  C:\Program Files\Microsoft Visual Studio\2022\Enterprise\VC\Tools\MSVC\14.34.31933\include\xutility(231,77): warning C4244: 'argument': conversion from 'float' to 'uint', possible loss of data (compiling source file D:\a\abrain\abrain\src\abrain\_cpp\phenotype\eshn.cpp) [D:\a\abrain\abrain\build\temp.win-amd64-cpython-38\Release\abrain._cpp\_cpp.vcxproj]
Attempt to use original download file name failed for 'C:\ProgramData\chocolatey\lib\Graphviz\tools\graphviz-8.0.3 (64-bit) EXE installer.exe'.
_____________________ ERROR collecting tests/test_ann.py ______________________
        logger     = <Logger abrain.core.genome.mutations (WARNING)>
_____________________ ERROR collecting tests/test_cppn.py _____________________
__________________ ERROR collecting tests/test_evolution.py ___________________
____________________ ERROR collecting tests/test_genome.py ____________________
ERROR D:\a\abrain\abrain\tests\test_ann.py - TypeError: 'type' object is not subscriptable
ERROR D:\a\abrain\abrain\tests\test_cppn.py - KeyError: 'abrain'
ERROR D:\a\abrain\abrain\tests\test_evolution.py - KeyError: 'abrain'
ERROR D:\a\abrain\abrain\tests\test_genome.py - KeyError: 'abrain'
Command pytest D:\a\abrain\abrain/tests -ra --small-scale --test-evolution
 failed with code 2. None
#### pp38-macosx_x86_64
______________________ ERROR collecting tests/test_ann.py ______________________
        logger     = <Logger abrain.core.genome.mutations (WARNING)>
_____________________ ERROR collecting tests/test_cppn.py ______________________
___________________ ERROR collecting tests/test_evolution.py ___________________
____________________ ERROR collecting tests/test_genome.py _____________________
ERROR ../../../../../../../../../Users/runner/work/abrain/abrain/tests/test_ann.py - TypeError: 'type' object is not subscriptable (key 'Genome')
ERROR ../../../../../../../../../Users/runner/work/abrain/abrain/tests/test_cppn.py - KeyError: 'abrain'
ERROR ../../../../../../../../../Users/runner/work/abrain/abrain/tests/test_evolution.py - KeyError: 'abrain'
ERROR ../../../../../../../../../Users/runner/work/abrain/abrain/tests/test_genome.py - KeyError: 'abrain'
Command ['/bin/sh', '-c', 'pytest /Users/runner/work/abrain/abrain/tests -ra --small-scale --test-evolution\n'] failed with code 2. None
#### pp38-manylinux_i686
WARNING: The requested image's platform (linux/386) does not match the detected host platform (linux/amd64) and no specific platform was requested
______________________ ERROR collecting tests/test_ann.py ______________________
        logger     = <Logger abrain.core.genome.mutations (WARNING)>
_____________________ ERROR collecting tests/test_cppn.py ______________________
___________________ ERROR collecting tests/test_evolution.py ___________________
____________________ ERROR collecting tests/test_genome.py _____________________
ERROR ../../../project/tests/test_ann.py - TypeError: 'type' object is not su...
ERROR ../../../project/tests/test_cppn.py - KeyError: 'abrain'
ERROR ../../../project/tests/test_evolution.py - KeyError: 'abrain'
ERROR ../../../project/tests/test_genome.py - KeyError: 'abrain'
Command ['sh', '-c', 'pytest /project/tests -ra --small-scale --test-evolution\n'] failed with code 2. 
#### pp38-manylinux_x86_64
______________________ ERROR collecting tests/test_ann.py ______________________
        logger     = <Logger abrain.core.genome.mutations (WARNING)>
_____________________ ERROR collecting tests/test_cppn.py ______________________
___________________ ERROR collecting tests/test_evolution.py ___________________
____________________ ERROR collecting tests/test_genome.py _____________________
ERROR ../../../project/tests/test_ann.py - TypeError: 'type' object is not su...
ERROR ../../../project/tests/test_cppn.py - KeyError: 'abrain'
ERROR ../../../project/tests/test_evolution.py - KeyError: 'abrain'
ERROR ../../../project/tests/test_genome.py - KeyError: 'abrain'
Command ['sh', '-c', 'pytest /project/tests -ra --small-scale --test-evolution\n'] failed with code 2. 
#### pp38-win_amd64
  D:\a\abrain\abrain\src\abrain\_cpp\phenotype\eshn.cpp(121,14): warning C4244: 'initializing': conversion from 'double' to 'float', possible loss of data [D:\a\abrain\abrain\build\temp.win-amd64-pypy38\Release\abrain._cpp\_cpp.vcxproj]
  C:\Program Files\Microsoft Visual Studio\2022\Enterprise\VC\Tools\MSVC\14.34.31933\include\xutility(231,77): warning C4244: 'argument': conversion from 'float' to 'uint', possible loss of data (compiling source file D:\a\abrain\abrain\src\abrain\_cpp\phenotype\eshn.cpp) [D:\a\abrain\abrain\build\temp.win-amd64-pypy38\Release\abrain._cpp\_cpp.vcxproj]
Attempt to use original download file name failed for 'C:\ProgramData\chocolatey\lib\Graphviz\tools\graphviz-8.0.3 (64-bit) EXE installer.exe'.
_____________________ ERROR collecting tests/test_ann.py ______________________
        logger     = <Logger abrain.core.genome.mutations (WARNING)>
_____________________ ERROR collecting tests/test_cppn.py _____________________
__________________ ERROR collecting tests/test_evolution.py ___________________
____________________ ERROR collecting tests/test_genome.py ____________________
ERROR D:\a\abrain\abrain\tests\test_ann.py - TypeError: 'type' object is not subscriptable (key 'Genome')
ERROR D:\a\abrain\abrain\tests\test_cppn.py - KeyError: 'abrain'
ERROR D:\a\abrain\abrain\tests\test_evolution.py - KeyError: 'abrain'
ERROR D:\a\abrain\abrain\tests\test_genome.py - KeyError: 'abrain'
Command pytest D:\a\abrain\abrain/tests -ra --small-scale --test-evolution
 failed with code 2. None

