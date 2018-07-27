When in dev mode, mangoo I/O offers you the ability to preprocess SASS and LESS resources on-the-fly, giving a front-end developer the opportunity to work in the raw SASS and LESS files and have the raw CSS file available for minification or raw use in a template in the framework.

By default preprocessing of SASS and LESS files is disabled and has to be enabled with the following options

```
application:
    preprocess:
          less     : true
          sass     : true
```

By convention, if on-the-fly preprocessing is activated mangoo I/O will check for changes in all files ending with .sass or .less which are located in the following folder or and of its sub-folder

```
/src/main/resources/files/
```

Once a file is changed, mangoo I/O will automatically preprocess the file and create a corresponding file with the same name and .css as ending. Already existing files will be overwriten. The output files will, by convention, be placed in the following folder

```
/src/main/resources/files/assets/stylsheet
```



