> The **word-break** CSS property is used to specify whether to break lines within words.
>
> Source: [Mozilla developper](https://developer.mozilla.org/en/docs/Web/CSS/word-break)



## Mixin

### Syntax

```scss
@include word-break($value, $breakpoint:null);
```



The `word-break` mixin accepts two parameters:

| Parameter   | Type     | Required     | Description                              |
| ----------- | -------- | ------------ | ---------------------------------------- |
| **$value**  | *String* | **Required** | One of the allowed values listed below.  |
| $breakpoint | *String* | Optionnal    | Restrict the value to the given breakpoint. The default value is null, which means the value will be applied without a breakpoint restriction. |



### **Values**

Accepted values

| Value       | Version |
| ----------- | ------- |
| `normal`    | `1.0`   |
| `break-all` | `1.0`   |
| `keep-all`  | `1.0`   |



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
[.|%]wb-[xxs|xs|s|m|l|xl|xxl]*-*[normal|break-all|keep-all]
```



## Examples

**Break all**

```scss
div{
  @include word-break(break-all);
}
```



**Break all only medium size and up**

```scss
div{
  @include word-break(break-all, m);
}
```

or

```scss
div{
  @include media('>m')
  {
    @include word-break(break-all);
  }
}
```



**Define the alignement directly in the html**

```html
<div class=".wb-break-all">...</div>
<div class=".wb-normal .wb-m-break-all">...</div>
```
