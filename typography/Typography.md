Text is the main way for users to visualize content. It is the angular stone for the majority of the interaction in an application. Therefor it is important to have a typographic landscape that provides flexibility and precision. Salt provide you with a extensible set of helpers and mixins to assists you in this matters.   

## Settings

All the values behind the mixins and helpers are yours to define. It's up to your taste. 

### Syntax

@TODO: Add a way to include font-style

@TODO: Define the default body font/weight

```scss
(
  family: 		<string>,
  typefaces: 	([<weight>: url | <provider>]*),
  sizes: 		([<scale>: <length> <length>]*),
  line-height:  ([<scale>: <length> <length>]*)
);

where
  weight = [thin | ultra-light | light | normal | medium | semi-bold | bold | extra-bold | black]
  provider = <url> || google
  scale = [xxs | xs | s | m | l | xl | xxl ]
```

The font definition setting is used by [@font-face](font-face), [font-family](font-family), [font-size](font-size), [line-height](line-height) properties. 



#### Default font family:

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





