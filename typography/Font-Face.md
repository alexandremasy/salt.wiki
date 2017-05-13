> The @font-face CSS at-rule allows authors to specify online fonts to display text on their web pages. By allowing authors to provide their own fonts, @font-face eliminates the need to depend on the limited number of fonts users have installed on their computers. The @font-face at-rule may be used not only at the top level of a CSS, but also inside any CSS conditional-group at-rule.
>
> Source: [Mozilla developper](https://developer.mozilla.org/en/docs/Web/CSS/@font-face)



## Import

Salt provide a way to import fonts from both providers and local fonts. Take a look at the [font definition](typography) format.

```scss
@include font-face($typography-font-definition);
```

```





The library provides a mixin to import both the Google fonts and the local fonts. For that matters you have to declare all the



### 1. Configuration

All the configuration should be included in the `settings.scss` file.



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

```
typography-typefaces({String} $font-family, {List} $typefaces);
```



**Example**

```scss
@include typography-typefaces($font-heading, $font-heading-typefaces);
@include typography-typefaces($font-body, $font-body-typefaces);
```
