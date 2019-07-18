## Getting Started
ATT uses 2 part test cases: 
* first part is __input data__ that ATT sends to tested program (input data is read by tested program from stdin),
* second part is __test case__ that is correct output that program should be writing on stdout

```
    input data
        |
        ˇ
    standard input --> tested program
                            |
                            ˇ
    output data  <--   standard output
        |
        ˇ
    diff    <-- test case
        |
        ˇ
    diff file --> result
```

## Input data
Input data should be saved in subdirectory of ATT project path (recommended path is _./input_). Files can have different names, but we reccomended that they are called same (recommended: _testXX.txt_). 

__All input data has to have _.txt_ extension.__

## Test cases
Test cases should be saved in subdirectory of ATT project path (recommended path is _./testcases_). Files can have different names, but we reccomended that they are called same (recommended: _testXX.txt_). 

__All input data has to have _.txt_ extension.__

> ### Importnant:
> __Matching input data and test cases has to have same _*.txt_ file name!__


## Example _(example6 in repository)_

1. Firstly we create new subdirectory in _/examples/example6_. Then we create _/input_ and _/testcases_ subdirectories.

```
|---att
|---examples
    |---example6
        |---input
        |---testcases
```

2. __Prepering input data__: we prepare 10 input data for 10 test cases. We name them _testX.txt_ and store them in _input_ subdirectory.

>test3.txt
>```
>square
>80
>```

3. __Preparing test cases__: we prepare 10 test cases for every input data one. Test case includes everything that tested program should print to standard output.

>test3.txt
>```
>320
>6400
>```

4. __Running ATT__: refer to [Getting started](https://github.com/JakMar17/ATT---Automatic-Testing-Tool/wiki/Getting-started/)

```bash
bash att Program -p examples/example6
```

>Console output
>```
>❔  Testing: Program.java
>✔  Compiling: OK
>
>✔  test0.txt     OK 
>✔  test1.txt     OK 
>✔  test2.txt     OK 
>✔  test3.txt     OK 
>✔  test4.txt     OK 
>✔  test5.txt     OK 
>✔  test6.txt     OK 
>✔  test7.txt     OK 
>✔  test8.txt     OK 
>✔  test9.txt     OK 
>Result: 10/10 (100%) � � �
>```

## Understanding results

* __OK__: _test case file_ and _output test file_ are the same, __test passed__
* __NOK__: _test case file_ and _output test file_ are not the same, __test did not passed__
* __Timeout__: timeout value is shorter then time to finnish running test, refer to [Troubleshooting](https://github.com/JakMar17/ATT---Automatic-Testing-Tool/wiki/Troubleshooting)

> All error messeges are save in _programOutput/error.txt_
> 
> If test did not pass you can check differences in _diff_ folder