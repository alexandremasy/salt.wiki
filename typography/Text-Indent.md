> The **text-indent** property specifies the amount of indentation (empty space) should be left before lines of text in a block. By default, this controls the indentation of only the first formatted line of the block, but the `hanging` and `each-line` keywords can be used to change this behavior.
>
> Source: [Mozilla developper](https://developer.mozilla.org/en/docs/Web/CSS/text-indent)



## Mixin

### Syntax

```scss
@include text-indent($value, $breakpoint:null);
```


The `text-indent` mixin accepts two parameters:

| Parameter   | Type     | Required     | Description                              |
| ----------- | -------- | ------------ | ---------------------------------------- |
| **$value**  | *String* | **Required** | One of the allowed values listed below.  |
| $breakpoint | *String* | Optionnal    | Restrict the value to the given breakpoint. The default value is null, which means the value will be applied without a breakpoint restriction. |



### **Values**

Accepted values:

| Value       | Description                              | Version |
| ----------- | ---------------------------------------- | ------- |
| `each-line` | Indentation affects the first line of the block container as well as each line after a *forced line break* , but does not affect lines after a *soft wrap break* . | `@TODO` |
| `hanging`   | Inverts which lines are indented. All lines *except* the first line will be indented. | `@TODO` |
| `xxs`       | The `xxs` value defined in the settings  | `1.0`   |
| `xs`        | The `xs` value defined in the settings   | `1.0`   |
| `s`         | The `s` value defined in the settings    | `1.0`   |
| `m`         | The `m` value defined in the settings    | `1.0`   |
| `l`         | The `l` value defined in the settings    | `1.0`   |
| `xl`        | The `xl` value defined in the settings   | `1.0`   |
| `xxl`       | The `xxl` value defined in the settings  | `1.0`   |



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
[.|%]ti-[xxs|xs|s|m|l|xl|xxl]?-?[xxs|xs|s|m|l|xl|xxl]
```



## Settings

A map stored in the `$typography-text-indent` variable defines the scale. The helpers are generated for each and every values available in the map. Feel free to ajusts it as you need it. 

**Default values**

```scss
$typography-text-indent: (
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

**Extra-extra-large text indentation**

```scss
div{
  @include text-indent(xxl);
}
```



**Extra-extra-large spacing for medium size and up**

```scss
div{
  @include text-indent(xxl, m);
}
```

or

```scss
div{
  @include media('>m')
  {
    @include text-indent(xxl);
  }
}
```



**Define the letter spacing directly in the html**

```html
<div class=".ti-xxl">...</div>
<div class=".ti-xxl .ti-s-m">...</div>
```

