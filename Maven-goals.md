Asset minification and preprocessing of SASS/LESS files can not only be done on-the-fly in developement mode, but also via Maven goals, e.g. in your build process.

The following command minifies CSS and JS files

```
mvn mangooio:minify
```

The following command preprocesses SASS/LESS files

```
mvn mangooio:preprocess
```

Please note, that all preprocessed SASS/LESS and minified CSS files will, by convention, result in a file with the same name as the SASS/LESS/CSS file and a .min.css suffix in the following folder

```
/src/main/resources/files/assets/stylesheet
```

Minified JS files will will, by conecntion, result in a file with the same name as the JS file and a .min.js suffice in the following folder

```
/src/main/resources/files/assets/javascript
```

If you are using minification and preprocessing it is mandatory to first use preprocessing and do minification in a second step.

