Text is the main way for users to visualize content. It is the angular stone of the interaction in an application. Therefor it is important to have a typographic landscape that provides flexibility and precision. Salt provide you with a extensible set of helpers and mixins to assists you in this matters. These helpers are designed to help you applied in the creation of your application styles by reusing pre-defined rules. 

## Settings

All the values behind the mixins and helpers are yours to define. It's up to your taste. 

### Syntax

@TODO: Being able to disable an font extension

```scss
(
  [name:        <string>,]?
  family:       <string>,
  typefaces:    ([<weight> <style>? default? [url | <provider>]!]#),
  sizes:        ([<scale>: <length> <length>]#),
  line-height:  ([<scale>: <length> <length>]#)
);

where
  weight =      thin | ultra-light | light | normal | medium | semi-bold | bold | extra-bold | black
  provider =    <url> | google
  scale =       xxs | xs | s | m | l | xl | xxl
```

The font definition setting is used by [@font-face](font-face), [font-family](font-family), [font-size](font-size), [line-height](line-height) properties. 



### Values

| Property                   | Type   | Description                              |
| -------------------------- | ------ | ---------------------------------------- |
| `name` *optional*          | String | The name of the font set. This is value used to generate the helpers. If not provided, the `family` is used. |
| `family` **required**      | String | The font-family name.                    |
| `typefaces` **required**   | Map    | A map containing all the weight and associated information on how to load the font. More information in the [typeface definition](#typeface) section. |
| `sizes` **required**       | Map    | A map containing the size definition for each scale. More information in the [size definition](#size) section |
| `line-height` **required** | Map    | A map containing the line-height definition for each scale. More information in the [line-height definition](#line-height) section. |



### Typeface

| Property   | Description                              |
| ---------- | ---------------------------------------- |
| `weight`   | The [weight](#weight) of the declared font. |
| `style`    | The [style](#font-style) of the declared font. |
| `default`  | Set the given font as the default font. The font will be declared on the body as the font-family. |
| `url`      | The path and file name to the font files without the extension. The generated font-face will output an include for each  available font format (`eot`,`woff`, `woff2`, `ttf`, `svg`). |
| `provider` | One of the supported [font provider](#font-provider). |



### Weight

Here is the list of allowed weight. Use the values listed bellow as a key in the `typefaces` map. 

| Value         | Description                        |
| ------------- | ---------------------------------- |
| `thin`        | Set the font-weight value to `100` |
| `ultra-light` | Set the font-weight value to `200` |
| `light`       | Set the font-weight value to `300` |
| `normal`      | Set the font-weight value to `400` |
| `medium`      | Set the font-weight value to `500` |
| `semi-bold`   | Set the font-weight value to `600` |
| `bold`        | Set the font-weight value to `700` |
| `extra-bold`  | Set the font-weight value to `800` |
| `black`       | Set the font-weight value to `900` |



### Style

Here is the list of the allowed font-style. 

| Value     | Description                 |
| --------- | --------------------------- |
| `normal`  | Label the font as *normal*. |
| `italic`  | Label the font as *italic*  |
| `oblique` | Label the font as *oblique* |



### Font-provider

Here is the list of the supported font-provider. 

| Value   | Description                      |
| ------- | -------------------------------- |
| google  | A font from Google Font          |
| typekit | A font from Adobe Typekit `soon` |



## Default body font

By default Salt set the native system font as the default font: San Francisco for OSX, Segoe UI for Windows, Roboto for Android in order to keep content simple and consistent across systems. You are able to override this behavior by defining one of your font as the default. Take a look at the typography font definition syntax for more information on this matter. 



## Properties

1. Font-Family
2. Font-Size
3. [Text-Align](text-align)
4. Color
5. [Text-Decoration](text-decoration)
6. [Text-Transform](text-transform)
7. [Text-Indent](text-indent)
8. Line-Height
9. [Letter-Spacing](letter-spacing)
10. [Word-Break](word-break)
11. Font-Style
12. Font-Weight





