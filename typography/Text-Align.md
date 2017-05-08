> The **text-align** CSS property describes how inline content like text is aligned in its parent block element. text-align does not control the alignment of block elements, only their inline content.
>
> Source: [Mozilla developper](https://developer.mozilla.org/en/docs/Web/CSS/text-align)



## Mixin

### Syntax

```scss
@include text-align($value, $breakpoint:null);
```


The `text-align` mixin accepts two parameters:

| Parameter   | Type     | Required     | Description                              |
| ----------- | -------- | ------------ | ---------------------------------------- |
| **$value**  | *String* | **Required** | One of the allowed values listed below.  |
| $breakpoint | *String* | Optionnal    | Restrict the value to the given breakpoint. The default value is null, which means the value will be applied without a breakpoint restriction. |



### **Values**

Accepted values

| $value  | Version              |
| ------- | -------------------- |
| center  | Added in version 1.0 |
| justify | Added in version 1.0 |
| left    | Added in version 1.0 |
| right   | Added in version 1.0 |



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
[.|%]ta-[xxs|xs|s|m|l|xl|xxl]-[center|justify|left|right]
```



## Examples

**Right alignement**

```scss
div{
  @include text-align(right);
}
```



**Center alignement only medium size and up**

```scss
div{
  @include text-align(center, m);
}
```

or

```scss
div{
  @include media('>m')
  {
    @include text-align(center);
  }
}
```



**Define the alignement directly in the html**

```html
<div class=".ta-left">...</div>
<div class=".ta-right .ta-s-center">...</div>
```
