# Grid // Breakpoints

The breakpoints mixins are based on the library [include-media](http://include-media.com/). It has been adapted to accommodate the Salt way of doing. 

## Usage

This is kinda a repetition of the include-media documentation. I've included it here for convenience.
Please be advises, some have been added, some adapted from the original one. 



### Basics

The conjuction of both predefined operator and [logical disjunctions](https://en.wikipedia.org/wiki/Logical_disjunction) enabled you to write easily maintainable breakpoints. The only entry point is a mixin called `media`

**Usage**

```scss
@include media($conditions...){
 	@content; 
}
```

An unlimited quantity of arguments is accepted. Each *string* argument is composed of either an *operator* and a *breakpoint* or a *predefined media expression*. 

**E.g.**

```scss
@include media(">m", "<=l") {
	width: 100%;
}
```



### Breakpoints

Here is the list of breakpoint available by default. These are customisable in the `_settings.scss` file. They are based on the most commonly used devices ratio available.

| Name | Size   |
| ---- | ------ |
| xxs  | 320px  |
| xs   | 375px  |
| s    | 425px  |
| m    | 768px  |
| l    | 1024px |
| xl   | 1200px |
| xxl  | 1440px |

Must read on the subject:

- <https://medium.freecodecamp.com/the-100-correct-way-to-do-css-breakpoints-88d6a5ba1862>



### Operators

The use of prefined operators induces the use of a min-width or max-width media query. 

| Operator | Operation |
| -------- | --------- |
| `<` `<=` | min-width |
| `>` `>=` | max-width |

 

### Supported units

Depending on the unit used for declaring the breakpoints, and the operator used we decrease or increase the breakpoint with an interval. 

Here is a list of the supported units and the related interval added or substracted. By default the `_settings.scss` file is configured to take advantage of the em unit.  

| Unit    | Interval |
| ------- | -------- |
| px      | 1        |
| em      | 0.01     |
| rem     | 0.1      |
| default | 0        |



### Predefined media expressions

Expressions containing logical disjunctions, such as [Chris Coyier's retina declaration](http://css-tricks.com/snippets/css/retina-display-media-query/), are correctly handled, even when combined with other media types or breakpoints.

```scss
@include media("retina2x", ">m") {
	width: 100%;
}
```



Here is the list of available media expressions

| Name      | Value                                    |
| --------- | ---------------------------------------- |
| screen    | "screen"                                 |
| print     | "print"                                  |
| handheld  | "handheld"                               |
| landscape | "(orientation: landscape)"               |
| portrait  | "(orientation: portrait)"                |
| retina2x  | "(-webkit-min-device-pixel-ratio: 2), (min-resolution: 192dpi), (min-resolution: 2dppx)" |
| retina3x  | "(-webkit-min-device-pixel-ratio: 3), (min-resolution: 350dpi), (min-resolution: 3dppx)" |



### Height based media queries

All expressions result in a `min-width` expression by default, but you can explicitly use any breakpoint with `min-height` instead

```scss
@include media("height>s", "height<=m") {
	height: 50%;
}
```

