Although anomaly is a python project, most time you don't need to write python code to repeat your everyday tasks.
Generally you may need to write two types of text scripts in assembly language style, which could save you lots of time.

## control batch file
The first type is called control batch file, with extension of .ctrl, should be stored into folder called $stock/ctrls, these ctrl files are simply a combination of exported commands describing your everyday workload. All anomaly builtin commands as well as your customized commands are supported. Just make sure those commands are executed in correct order, such that you need to update symbol list before fetch tick data, you need to update OHCL data first before you do OHCL analysis. 


## pre-proc script file
Second type is called pre-processing script file, with extension of .txt, should be stored into folder called $stock/scripts. Say when you get data, you may need to generate other columns before feed them into your model to meet some requirements for all listed symbols. Currently you can write pre-proc script to describe how to manipulate columns for a single symbol, then these scripts will be convert to corresponding pandas operations, executed in parallel. 

Header lines should exist to tell executor information about IO and parallel level.
```
PLEV:       Parallel LEVel, can be SINGLE or FOLDER, which means apply this script on single data file or all 
            files in a folder.
FIN:        File INput path. It could be a directory depend on PLEV value
PLFDOUT:    result output path, could be a directory depend on PLEV value
OUTCOLS:    list of name of OUTput COLumn
TRANSLATE:  since col name you specified may not be the col title you want to present in your report, executor 
            can help you rename columns if you provide translate rules. 
COLDESC:    COLumn DESCriptions, say if you want finally store columns of float number with .03 precision, you 
            could specify such descriptions here
```


Supported pre-proc commands are:
```
ADDC:   ADD values of different Columns, generate new column to store answer.
SUBC:   SUBtract values of different Columns from first one, generate new column to store answer.
MULC:   MULtiply values of different Columns, generate new column to store answer.
DIVC:   DIVide values of different Columns from first one, generate new column to store answer.
MODC:   calculate MOD % result of some Column, then generate new column to store answer.
SQRTC:  calculate SQRT % result of some Column, then generate new column to store answer.
EXPC:   calculate EXPonential % result of some Column, then generate new column to store answer.
SHIFT:  shift all values in a column down or up by specified rows.
JUDGE:  check whether several columns have some specified feature.
APPLYH: apply some functions to all values of column, such as max, min.
```
Functional example can be found at $stock/scripts/