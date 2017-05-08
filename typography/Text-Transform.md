> The **text-transform** CSS property specifies how to capitalize an element's text. It can be used to make text appear in all-uppercase or all-lowercase, or with each word capitalized.
>
> Source: [Mozilla developper](https://developer.mozilla.org/en/docs/Web/CSS/text-transform)



## Mixin

### Syntax

```scss
@include text-transform($value, $breakpoint:null);
```


The `text-tranform` mixin accepts two parameters:

| Parameter   | Type     | Required     | Description                              |
| ----------- | -------- | ------------ | ---------------------------------------- |
| **$value**  | *String* | **Required** | One of the allowed values listed below.  |
| $breakpoint | *String* | Optionnal    | Restrict the value to the given breakpoint. The default value is null, which means the value will be applied without a breakpoint restriction. |



### **Values**

Accepted values

| $value     | Version              |
| ---------- | -------------------- |
| none       | Added in version 1.0 |
| lowercase  | Added in version 1.0 |
| uppercase  | Added in version 1.0 |
| capitalize | Added in version 1.0 |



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
[.|%]tt-[xxs|xs|s|m|l|xl|xxl]-[none|lowercase|uppercase|capitalize]
```



## Examples

**Transform to uppercase**

```scss
a{
  @include text-transform(uppercase);
}
```



**Define directly in the html**

```html
<a href="#" class=".tt-uppercase">...</a>
```
