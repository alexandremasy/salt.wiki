# Typography - Typefaces



## Importation

The library provides a mixin to import both the Google fonts and the local fonts. For that matters you have to declare all the 



### Configuration

#### Default font family: 

By default Salt set the OS font as the primary font: San Francisco for OSX, Segoe UI for Windows, Roboto for Android, … 
You can override this behavior by defining the `$font-family-base` variable. 

Here is the default set:

```scss
$font-family-base: BlinkMacSystemFont, -apple-system, Segoe UI, Roboto, Helvetica, Arial, sans-serif !default;
```

