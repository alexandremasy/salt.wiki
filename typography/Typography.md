Text is the main way for users to visualize content. It is the angular stone of the interaction in an application. Therefor it is important to have a typographic landscape that provides flexibility and precision. Salt provide you with a extensible set of helpers and mixins to assists you in this matters. These helpers are designed to help you applied in the creation of your application styles by reusing pre-defined rules. 



## Settings

All the values behind the mixins and helpers are yours to define. It's up to your taste. 

### Syntax

The font definition setting is used by [@font-face](font-face), [font-family](font-family), [font-size](font-size), [line-height](line-height) properties. 

```scss
(
  [name:        <string>,]?
  family:       <string>,
  typefaces:    ([<weight> <style>? default? [url | <provider>]!]#),
  sizes:        ([<scale>: <length> | <length> <length>]#),
  line-height:  ([<scale>: <length> | <length> <length>]#)
);

where
  weight =      thin | ultra-light | light | normal | medium | semi-bold | bold | extra-bold | black
  provider =    <url> | google
  scale =       xxs | xs | s | m | l | xl | xxl
```



| Property                   | Type   | Description                              |
| -------------------------- | ------ | ---------------------------------------- |
| `name` *optional*          | String | The name of the font set. This is value used to generate the helpers. If not provided, the `family` is used. |
| `family` **required**      | String | The font-family name.                    |
| `typefaces` **required**   | Map    | A map containing all the weight and associated information on how to load the font. More information in the [typefaces definition](#typefaces-definition) section. |
| `sizes` **required**       | Map    | A map containing the size definition for each scale. More information in the [size definition](#sizes-definition) section |
| `line-height` **required** | Map    | A map containing the line-height definition for each scale. More information in the [line-height definition](#line-height-definition) section. |



#### Typefaces definition

|            | Description                              |
| ---------- | ---------------------------------------- |
| `weight`   | The [weight](#weight) of the declared font. |
| `style`    | The [style](#style) of the declared font. |
| `default`  | Set the given font as the default font. The font will be declared on the body as the font-family. |
| `url`      | The path and file name to the font files without the extension. The generated font-face will output an include for each  available font format (`eot`,`woff`, `woff2`, `ttf`, `svg`). |
| `provider` | One of the supported [font provider](#font-provider). |



##### Weight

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



##### Style

Here is the list of the allowed font-style. 

| Value     | Description                 |
| --------- | --------------------------- |
| `normal`  | Label the font as *normal*. |
| `italic`  | Label the font as *italic*  |
| `oblique` | Label the font as *oblique* |



##### Font-provider

Here is the list of the supported font-provider. 

| Value   | Description                      |
| ------- | -------------------------------- |
| google  | A font from Google Font          |
| typekit | A font from Adobe Typekit `soon` |



#### Sizes definition

|          | Description                              |
| -------- | ---------------------------------------- |
| `scale`  | The scale for which the size is declared |
| `length` | The font-size value for the given scale. If two css [length value](https://developer.mozilla.org/en-US/docs/Web/CSS/length) are provided then the first one is used as the minimum breakpoint's boundery (<=xxs) while the second one is used as the maximum breakpoint's boundery (>xxl). Everything in between is proportional. |



#### Line-Height definition

|          | Description                              |
| -------- | ---------------------------------------- |
| `scale`  | The scale for which the line-height is declared |
| `length` | The line-height value for the given scale. If two css [length value](https://developer.mozilla.org/en-US/docs/Web/CSS/length) are provided then the first one is used as the minimum breakpoint's boundery (<=xxs) while the second one is used as the maximum breakpoint's boundery (>xxl). Everything in between is proportional. |



### Example

#### With the *Rubik* Google font

```scss
$heading: (
  name: heading,
  family:  "Rubik",
  typefaces: (
    normal default google,
    bold google,
  ),
  sizes:(
    xxs:    (.512,  .579),
    xs:     (.64,   .694),
    s:      (.8,    .833),
    m:      (1,     1),
    l:      (1.25,  1.2),
    xl:     (1.563, 1.44),
    xxl:    (1.953, 1.728)
  ),
  line-height: (
    xxs:    (1.2,   1.2),
    xs:     (1.2,   1.2),
    s:      (1.2,   1.2),
    m:      (1.3,   1.2),
    l:      (1.35,  1.3),
    xl:     (1.4,   1.4),
    xxl:    (1.45,  1.4)
  )
);
```



## Default body

### Font-Family

By default Salt set the native system font as the default font: *San Francisco* for *OSX*, *Segoe UI* for *Windows*, *Roboto* for *Android* in order to keep content simple and consistent across systems. You are able to override this behavior by defining one of your font as the default. Take a look at the [typeface definition](#typefaces-definition) syntax for more information on this matter. 

### Font-Size

@TODO

Font size set at 16px.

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





