> The **letter-spacing** CSS property specifies spacing behavior between text characters.
>
> Source: [Mozilla developper](https://developer.mozilla.org/en/docs/Web/CSS/letter-spacing)



## Mixin

### Syntax

```scss
@include letter-spacing($value, $breakpoint:null);
```


The `letter-spacing` mixin accepts two parameters:

| Parameter   | Type     | Required     | Description                              |
| ----------- | -------- | ------------ | ---------------------------------------- |
| **$value**  | *String* | **Required** | One of the allowed values listed below.  |
| $breakpoint | *String* | Optionnal    | Restrict the value to the given breakpoint. The default value is null, which means the value will be applied without a breakpoint restriction. |



### **Values**

Accepted values:

| Value    | Description                              | Version |
| -------- | ---------------------------------------- | ------- |
| `normal` | The spacing is the normal spacing for the current font. Unlike a value of 0, this value allows the user agent to alter the space between characters in order to justify text. | `1.0`   |
| `xxs`    | The `xxs` value defined in the settings  | `1.0`   |
| `xs`     | The `xs` value defined in the settings   | `1.0`   |
| `s`      | The `s` value defined in the settings    | `1.0`   |
| `m`      | The `m` value defined in the settings    | `1.0`   |
| `l`      | The `l` value defined in the settings    | `1.0`   |
| `xl`     | The `xl` value defined in the settings   | `1.0`   |
| `xxl`    | The `xxl` value defined in the settings  | `1.0`   |



### **Breakpoint**

| $breakpoint | Description                              |
| ----------- | ---------------------------------------- |
| `xxs`       | Will be applied for the size `xxs` and up |
| `xs`        | Will be applied for the size `xs` and up |
| `s`         | Will be applied for the size `s` and up  |
| `m`         | Will be applied for the size `m` and up  |
| `l`         | Will be applied for the size `l` and up  |
| `xl`        | Will be applied for the size `xl` and up |
| `xxl`       | Will be applied for the size `xxl` and up |



## Helpers

### Syntax

```scss
[.|%]ls-[xxs|xs|s|m|l|xl|xxl]*-*[normal|xxs|xs|s|m|l|xl|xxl]
```



## Settings

A map stored in the `$typography-letter-spacing` variable defines the scale. The helpers are generated for each and every values available in the map. Feel free to ajusts it as you need it. 

**Default values**

```scss
$typography-letter-spacing: (
  xxs:    .05em,
  xs:     .075em,
  s:      .01em,
  m:      .0125em,
  l:      .015em,
  xl:     .0175em,
  xxl:    .02em
);
```



## Examples

**Extra-extra-large letter spacing**

```scss
div{
  @include letter-spacing(xxl);
}
```



**Normal medium size and up**

```scss
div{
  @include letter-spacing(normal, m);
}
```

or

```scss
div{
  @include media('>m')
  {
    @include letter-spacing(normal);
  }
}
```



**Define the letter spacing directly in the html**

```html
<div class=".ls-xxl">...</div>
<div class=".ls-xxl .ls-s-normal">...</div>
```
