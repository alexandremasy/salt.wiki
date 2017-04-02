# Typography - Typefaces



## Importation

The library provides a mixin to import both the Google fonts and the local fonts. For that matters you have to declare all the 



### 1. Configuration

All the configuration should be included in the `settings.scss` file.

#### Default font family: 

By default Salt set the OS font as the primary font: San Francisco for OSX, Segoe UI for Windows, Roboto for Android, … This is the value used to declare the page font on the body. You can override this behavior by defining the `$font-family-base` variable. 

Here is the default set:

```scss
$font-family-base: BlinkMacSystemFont, -apple-system, Segoe UI, Roboto, Helvetica, Arial, sans-serif !default;
```



#### Declaring font weights:

If you want to use custom fonts, start by declaring all the font and weight you need. 

In the example below, we'll be declaring two fonts:

1. The Rubik font will be loaded front Google Fonts and used later on for the heading. Because of that we'll be using the `$font-heading-typefaces` variable.  
2. The Open Sans font will be loaded locally and used later on for the body. The variable à `$font-body-typefaces` is used for the declaration.  

```scss
//   => heading
$font-heading:              "Rubik";
$font-heading-typefaces: (
  $font-normal:             $font-google,
  $font-bold:               $font-google
);

//   => body
$font-body: "Open Sans";
$font-body-typefaces: (
  $font-normal:             '../fonts/rubik/rubik-normal',
  $font-bold:               '../fonts/rubik/rubik-bold',
);
```



#### Font providers

Here is the list for all the font provider supported as of v2.0:

- Local
- Google Font
- Adobe Typekit (SOON)

If the need for more provider should arise, please fill in a request for it. 



### 2. Declare the font using the mixin

Now that we have prepared the typefaces with our variables, we can use easily the mixin `typography-typefaces`. This mixin will output the proper @font-face directive for each font. 



**Syntax**

```scss
typography-typefaces({String} $font-family, {List} $typefaces);
```



**Example**

```scss
@include typography-typefaces($font-heading, $font-heading-typefaces);
@include typography-typefaces($font-body, $font-body-typefaces);
```