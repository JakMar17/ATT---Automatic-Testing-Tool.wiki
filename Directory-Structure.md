Input data, test cases and source code of tested program should be in same directory. By default that is _"."_ current directory that also includes ATT script. Project directory can differ, and could be set using _path argument ```-p```_.

For more informations refer to [Examples](https://github.com/JakMar17/ATT---Automatic-Testing-Tool/wiki/Examples).

## Directory structure

```
|---(att)
|
|---Program(source code for testing)
|
|---testCases*
|    |---test01**.txt
|    |---test02**.txt
|    |---...
|
|---input*
|    |---test01**.txt
|    |---test02**.txt
|    |---...
|
|---output*
     |---programOutput*
     |    |---test01**.txt
     |    |---test02**.txt
     |    |---...
     |
     |---diff*
          |---test01**.txt
          |---test02**.txt
          |---...
```
```
* can be change using arguments
** can be different, but associated input and test case has to have same name (files in programOutput and diff folders will have same name also)
```