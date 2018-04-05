**Before you start, you should be familiar with:**

- [ ] Starting new [child themes](Starting-a-New-Project)
- [ ] Our [Coding Standards](https://github.com/bu-ist/coding-standards)
- [ ] Copying [the Responsive test site](http://responsi.cms-devl.bu.edu/responsi/) to [your own site in NM](http://nm.cms-devl.bu.edu/wp-admin/network/sites.php?page=site-manager/clone-blog.php) to test your changes

---

**Utilities included in the Responsive Grid:**

- [Grid Options](#grid-options)
  - [Columns](#columns)
  - [Margin Width](#margin-width)
  - [Breakpoints](#breakpoints)
  - [Supported Class Types](#supported-class-types)
  - [Numeric Classes](#numeric-classes)
- [Grid Classes](#grid-classes)
  - [Standard](#standard)
      - [Usage](#usage)
      - [Friendly Classes](#friendly-classes)
      - [Numeric Classes](#numeric-classes-1)
  - [Margin](#margin)
      - [Usage](#usage-1)
      - [Friendly Classes](#friendly-classes-1)
      - [Numeric Classes](#numeric-classes-2)
  - [Push](#push)
      - [Usage](#usage-2)
      - [Friendly Classes](#friendly-classes-2)
      - [Numeric Classes](#numeric-classes-3)
  - [Pull](#pull)
      - [Usage](#usage-3)
      - [Friendly Classes](#friendly-classes-3)
      - [Numeric Classes](#numeric-classes-4)
  - [Offset](#offset)
      - [Usage](#usage-4)
      - [Friendly Classes](#friendly-classes-4)
      - [Numeric Classes](#numeric-classes-5)

---

<br>

#Grid Options

##Columns

Responsive uses a 12 column grid by default. **This number must be divisible by 2, 3, and 4.**

**Related variable:** [`$grid-number-columns`](https://github.com/bu-ist/responsive-child-starter/blob/master/css-dev/_starter-base.scss#L30)

##Margin Width

This variable controls the width (in percentage) of margins between grid items. By default, it's set to `2.6`, or 2.6%, which is roughly 20px at desktop size.

**Related variable:** [`$grid-margin-width`](https://github.com/bu-ist/responsive-child-starter/blob/master/css-dev/_starter-base.scss#L31)

##Breakpoints

All default Responsive breakpoints (`xs`, `sm`, `md`, and `lg`) are supported. If you'd like to tweak your SASS performance so that it compiles more quickly, you can change this to only calculate breakpoints you plan to support.

**Related variable:** [`$grid-breakpoints`](https://github.com/bu-ist/responsive-child-starter/blob/master/css-dev/_starter-base.scss#L36)

##Supported Class Types

All types of classes (`margin`, `push`, `pull`, and `offset`) are supported by default. If you'd like to tweak your SASS performance so that it compiles more quickly, you can change this to only calculate class types you plan to use in your theme.

**Related variables:**
- [`$grid-margins`](https://github.com/bu-ist/responsive-child-starter/blob/master/css-dev/_starter-base.scss#L37)
- [`$grid-push`](https://github.com/bu-ist/responsive-child-starter/blob/master/css-dev/_starter-base.scss#L38)
- [`$grid-pull`](https://github.com/bu-ist/responsive-child-starter/blob/master/css-dev/_starter-base.scss#L39)
- [`$grid-offset`](https://github.com/bu-ist/responsive-child-starter/blob/master/css-dev/_starter-base.scss#L40)

##Numeric Classes

By default, Responsive will print the numeric grid classes (`col-md-4` is an example) for each column that you can use in your CSS. If you'd like to tweak your SASS performance so that it compiles more quickly, you can turn this off. "Friendly" classes, such as `col-md-third`, will always print, no matter what this is set to.

**Related variable:** [`$grid-classes`](https://github.com/bu-ist/responsive-child-starter/blob/master/css-dev/_starter-base.scss#L45)

#Grid Classes

Grid classes can be used in your HTML to quickly add grid styles to any element on the page. Use grid classes to help build layouts in situations where you don't need custom styling - just a quick and dirty way to get a width in at a certain breakpoint.

**You should never override a grid class in CSS.** Instead, `@extend` the class using a placeholder in your child theme, or add a new class that you can style using Custom CSS in Wordpress. See below for a SASS example.

## Standard

#### Usage

**In HTML:**

```html
<div class="col-md-quarter">
	I will take up 1/4 of the available space starting at the medium breakpoint.
</div>
```

**In SASS:**

Tell a class to behave like a grid item:

```scss
.myCustomClass {
	@extend %col-md-quarter;
	background-color: #cc0000;
}
```

Use that custom class in HTML:

```html
<div class="myCustomClass">
	I will take up 1/4 of the available space starting at the medium breakpoint, and I will have a red background.
</div>
```

#### Friendly Classes

**At any size:**

- `col-quarter`
- `col-third`
- `col-half`
- `col-two-third`
- `col-three-quarter`
- `col-full`

**Starting at the `xs` breakpoint:**

- `col-xs-quarter`
- `col-xs-third`
- `col-xs-half`
- `col-xs-two-third`
- `col-xs-three-quarter`
- `col-xs-full`

**Starting at the `sm` breakpoint:**

- `col-sm-quarter`
- `col-sm-third`
- `col-sm-half`
- `col-sm-two-third`
- `col-sm-three-quarter`
- `col-sm-full`

**Starting at the `md` breakpoint:**

- `col-md-quarter`
- `col-md-third`
- `col-md-half`
- `col-md-two-third`
- `col-md-three-quarter`
- `col-md-full`

**Starting at the `lg` breakpoint:**

- `col-lg-quarter`
- `col-lg-third`
- `col-lg-half`
- `col-lg-two-third`
- `col-lg-three-quarter`
- `col-lg-full`

#### Numeric Classes

**At any size:**

- `col-1`
- `col-2`
- `col-3`
- `col-4`
- `col-5`
- `col-6`
- `col-7`
- `col-8`
- `col-9`
- `col-10`
- `col-11`
- `col-12`

**Starting at the `xs` breakpoint:**

- `col-xs-1`
- `col-xs-2`
- `col-xs-3`
- `col-xs-4`
- `col-xs-5`
- `col-xs-6`
- `col-xs-7`
- `col-xs-8`
- `col-xs-9`
- `col-xs-10`
- `col-xs-11`
- `col-xs-12`

**Starting at the `sm` breakpoint:**

- `col-sm-1`
- `col-sm-2`
- `col-sm-3`
- `col-sm-4`
- `col-sm-5`
- `col-sm-6`
- `col-sm-7`
- `col-sm-8`
- `col-sm-9`
- `col-sm-10`
- `col-sm-11`
- `col-sm-12`

**Starting at the `md` breakpoint:**

- `col-md-1`
- `col-md-2`
- `col-md-3`
- `col-md-4`
- `col-md-5`
- `col-md-6`
- `col-md-7`
- `col-md-8`
- `col-md-9`
- `col-md-10`
- `col-md-11`
- `col-md-12`

**Starting at the `lg` breakpoint:**

- `col-lg-1`
- `col-lg-2`
- `col-lg-3`
- `col-lg-4`
- `col-lg-5`
- `col-lg-6`
- `col-lg-7`
- `col-lg-8`
- `col-lg-9`
- `col-lg-10`
- `col-lg-11`
- `col-lg-12`

## Margin

Use margin classes when you need to have space in between your grid items, but can't use padding. One common example is when you want to use a background color on a grid item. See an example [here](http://responsi.cms-devl.bu.edu/responsi/bootstrap-grid/#margins).

#### Usage

**In HTML:**

```html
<div class="col-md-margin-quarter">
	I will take up 1/4 of the available space starting at the medium breakpoint.
</div>
```

**In SASS:**

Tell a class to behave like a grid item:

```scss
.myCustomClass {
	@extend %col-md-margin-quarter;
	background-color: #cc0000;
}
```

Use that custom class in HTML:

```html
<div class="myCustomClass">
	I will take up 1/4 of the available space starting at the medium breakpoint, and I will have a red background.
</div>
```

#### Friendly Classes

**At any size:**

- `col-margin-quarter`
- `col-margin-third`
- `col-margin-half`
- `col-margin-two-third`
- `col-margin-three-quarter`
- `col-margin-full`

**Starting at the `xs` breakpoint:**

- `col-xs-margin-quarter`
- `col-xs-margin-third`
- `col-xs-margin-half`
- `col-xs-margin-two-third`
- `col-xs-margin-three-quarter`
- `col-xs-margin-full`

**Starting at the `sm` breakpoint:**

- `col-sm-margin-quarter`
- `col-sm-margin-third`
- `col-sm-margin-half`
- `col-sm-margin-two-third`
- `col-sm-margin-three-quarter`
- `col-sm-margin-full`

**Starting at the `md` breakpoint:**

- `col-md-margin-quarter`
- `col-md-margin-third`
- `col-md-margin-half`
- `col-md-margin-two-third`
- `col-md-margin-three-quarter`
- `col-md-margin-full`

**Starting at the `lg` breakpoint:**

- `col-lg-margin-quarter`
- `col-lg-margin-third`
- `col-lg-margin-half`
- `col-lg-margin-two-third`
- `col-lg-margin-three-quarter`
- `col-lg-margin-full`

#### Numeric Classes

**At any size:**

- `col-margin-1`
- `col-margin-2`
- `col-margin-3`
- `col-margin-4`
- `col-margin-5`
- `col-margin-6`
- `col-margin-7`
- `col-margin-8`
- `col-margin-9`
- `col-margin-10`
- `col-margin-11`
- `col-margin-12`

**Starting at the `xs` breakpoint:**

- `col-xs-margin-1`
- `col-xs-margin-2`
- `col-xs-margin-3`
- `col-xs-margin-4`
- `col-xs-margin-5`
- `col-xs-margin-6`
- `col-xs-margin-7`
- `col-xs-margin-8`
- `col-xs-margin-9`
- `col-xs-margin-10`
- `col-xs-margin-11`
- `col-xs-margin-12`

**Starting at the `sm` breakpoint:**

- `col-sm-margin-1`
- `col-sm-margin-2`
- `col-sm-margin-3`
- `col-sm-margin-4`
- `col-sm-margin-5`
- `col-sm-margin-6`
- `col-sm-margin-7`
- `col-sm-margin-8`
- `col-sm-margin-9`
- `col-sm-margin-10`
- `col-sm-margin-11`
- `col-sm-margin-12`

**Starting at the `md` breakpoint:**

- `col-md-margin-1`
- `col-md-margin-2`
- `col-md-margin-3`
- `col-md-margin-4`
- `col-md-margin-5`
- `col-md-margin-6`
- `col-md-margin-7`
- `col-md-margin-8`
- `col-md-margin-9`
- `col-md-margin-10`
- `col-md-margin-11`
- `col-md-margin-12`

**Starting at the `lg` breakpoint:**

- `col-lg-margin-1`
- `col-lg-margin-2`
- `col-lg-margin-3`
- `col-lg-margin-4`
- `col-lg-margin-5`
- `col-lg-margin-6`
- `col-lg-margin-7`
- `col-lg-margin-8`
- `col-lg-margin-9`
- `col-lg-margin-10`
- `col-lg-margin-11`
- `col-lg-margin-12`

## Push

#### Usage

**In HTML:**

```html
<div class="col-md-push-quarter">
	I will take up 1/4 of the available space starting at the medium breakpoint.
</div>
```

**In SASS:**

Tell a class to behave like a grid item:

```scss
.myCustomClass {
	@extend %col-md-push-quarter;
	background-color: #cc0000;
}
```

Use that custom class in HTML:

```html
<div class="myCustomClass">
	I will take up 1/4 of the available space starting at the medium breakpoint, and I will have a red background.
</div>
```

#### Friendly Classes

**At any size:**

- `col-push-quarter`
- `col-push-third`
- `col-push-half`
- `col-push-two-third`
- `col-push-three-quarter`
- `col-push-full`

**Starting at the `xs` breakpoint:**

- `col-xs-push-quarter`
- `col-xs-push-third`
- `col-xs-push-half`
- `col-xs-push-two-third`
- `col-xs-push-three-quarter`
- `col-xs-push-full`

**Starting at the `sm` breakpoint:**

- `col-sm-push-quarter`
- `col-sm-push-third`
- `col-sm-push-half`
- `col-sm-push-two-third`
- `col-sm-push-three-quarter`
- `col-sm-push-full`

**Starting at the `md` breakpoint:**

- `col-md-push-quarter`
- `col-md-push-third`
- `col-md-push-half`
- `col-md-push-two-third`
- `col-md-push-three-quarter`
- `col-md-push-full`

**Starting at the `lg` breakpoint:**

- `col-lg-push-quarter`
- `col-lg-push-third`
- `col-lg-push-half`
- `col-lg-push-two-third`
- `col-lg-push-three-quarter`
- `col-lg-push-full`

#### Numeric Classes

**At any size:**

- `col-push-1`
- `col-push-2`
- `col-push-3`
- `col-push-4`
- `col-push-5`
- `col-push-6`
- `col-push-7`
- `col-push-8`
- `col-push-9`
- `col-push-10`
- `col-push-11`
- `col-push-12`

**Starting at the `xs` breakpoint:**

- `col-xs-push-1`
- `col-xs-push-2`
- `col-xs-push-3`
- `col-xs-push-4`
- `col-xs-push-5`
- `col-xs-push-6`
- `col-xs-push-7`
- `col-xs-push-8`
- `col-xs-push-9`
- `col-xs-push-10`
- `col-xs-push-11`
- `col-xs-push-12`

**Starting at the `sm` breakpoint:**

- `col-sm-push-1`
- `col-sm-push-2`
- `col-sm-push-3`
- `col-sm-push-4`
- `col-sm-push-5`
- `col-sm-push-6`
- `col-sm-push-7`
- `col-sm-push-8`
- `col-sm-push-9`
- `col-sm-push-10`
- `col-sm-push-11`
- `col-sm-push-12`

**Starting at the `md` breakpoint:**

- `col-md-push-1`
- `col-md-push-2`
- `col-md-push-3`
- `col-md-push-4`
- `col-md-push-5`
- `col-md-push-6`
- `col-md-push-7`
- `col-md-push-8`
- `col-md-push-9`
- `col-md-push-10`
- `col-md-push-11`
- `col-md-push-12`

**Starting at the `lg` breakpoint:**

- `col-lg-push-1`
- `col-lg-push-2`
- `col-lg-push-3`
- `col-lg-push-4`
- `col-lg-push-5`
- `col-lg-push-6`
- `col-lg-push-7`
- `col-lg-push-8`
- `col-lg-push-9`
- `col-lg-push-10`
- `col-lg-push-11`
- `col-lg-push-12`

## Pull

#### Usage

**In HTML:**

```html
<div class="col-md-pull-quarter">
	I will take up 1/4 of the available space starting at the medium breakpoint.
</div>
```

**In SASS:**

Tell a class to behave like a grid item:

```scss
.myCustomClass {
	@extend %col-md-pull-quarter;
	background-color: #cc0000;
}
```

Use that custom class in HTML:

```html
<div class="myCustomClass">
	I will take up 1/4 of the available space starting at the medium breakpoint, and I will have a red background.
</div>
```

#### Friendly Classes

**At any size:**

- `col-pull-quarter`
- `col-pull-third`
- `col-pull-half`
- `col-pull-two-third`
- `col-pull-three-quarter`
- `col-pull-full`

**Starting at the `xs` breakpoint:**

- `col-xs-pull-quarter`
- `col-xs-pull-third`
- `col-xs-pull-half`
- `col-xs-pull-two-third`
- `col-xs-pull-three-quarter`
- `col-xs-pull-full`

**Starting at the `sm` breakpoint:**

- `col-sm-pull-quarter`
- `col-sm-pull-third`
- `col-sm-pull-half`
- `col-sm-pull-two-third`
- `col-sm-pull-three-quarter`
- `col-sm-pull-full`

**Starting at the `md` breakpoint:**

- `col-md-pull-quarter`
- `col-md-pull-third`
- `col-md-pull-half`
- `col-md-pull-two-third`
- `col-md-pull-three-quarter`
- `col-md-pull-full`

**Starting at the `lg` breakpoint:**

- `col-lg-pull-quarter`
- `col-lg-pull-third`
- `col-lg-pull-half`
- `col-lg-pull-two-third`
- `col-lg-pull-three-quarter`
- `col-lg-pull-full`

#### Numeric Classes

**At any size:**

- `col-pull-1`
- `col-pull-2`
- `col-pull-3`
- `col-pull-4`
- `col-pull-5`
- `col-pull-6`
- `col-pull-7`
- `col-pull-8`
- `col-pull-9`
- `col-pull-10`
- `col-pull-11`
- `col-pull-12`

**Starting at the `xs` breakpoint:**

- `col-xs-pull-1`
- `col-xs-pull-2`
- `col-xs-pull-3`
- `col-xs-pull-4`
- `col-xs-pull-5`
- `col-xs-pull-6`
- `col-xs-pull-7`
- `col-xs-pull-8`
- `col-xs-pull-9`
- `col-xs-pull-10`
- `col-xs-pull-11`
- `col-xs-pull-12`

**Starting at the `sm` breakpoint:**

- `col-sm-pull-1`
- `col-sm-pull-2`
- `col-sm-pull-3`
- `col-sm-pull-4`
- `col-sm-pull-5`
- `col-sm-pull-6`
- `col-sm-pull-7`
- `col-sm-pull-8`
- `col-sm-pull-9`
- `col-sm-pull-10`
- `col-sm-pull-11`
- `col-sm-pull-12`

**Starting at the `md` breakpoint:**

- `col-md-pull-1`
- `col-md-pull-2`
- `col-md-pull-3`
- `col-md-pull-4`
- `col-md-pull-5`
- `col-md-pull-6`
- `col-md-pull-7`
- `col-md-pull-8`
- `col-md-pull-9`
- `col-md-pull-10`
- `col-md-pull-11`
- `col-md-pull-12`

**Starting at the `lg` breakpoint:**

- `col-lg-pull-1`
- `col-lg-pull-2`
- `col-lg-pull-3`
- `col-lg-pull-4`
- `col-lg-pull-5`
- `col-lg-pull-6`
- `col-lg-pull-7`
- `col-lg-pull-8`
- `col-lg-pull-9`
- `col-lg-pull-10`
- `col-lg-pull-11`
- `col-lg-pull-12`

## Offset

#### Usage

**In HTML:**

```html
<div class="col-md-offset-quarter">
	I will take up 1/4 of the available space starting at the medium breakpoint.
</div>
```

**In SASS:**

Tell a class to behave like a grid item:

```scss
.myCustomClass {
	@extend %col-md-offset-quarter;
	background-color: #cc0000;
}
```

Use that custom class in HTML:

```html
<div class="myCustomClass">
	I will take up 1/4 of the available space starting at the medium breakpoint, and I will have a red background.
</div>
```

#### Friendly Classes

**At any size:**

- `col-offset-quarter`
- `col-offset-third`
- `col-offset-half`
- `col-offset-two-third`
- `col-offset-three-quarter`
- `col-offset-full`

**Starting at the `xs` breakpoint:**

- `col-xs-offset-quarter`
- `col-xs-offset-third`
- `col-xs-offset-half`
- `col-xs-offset-two-third`
- `col-xs-offset-three-quarter`
- `col-xs-offset-full`

**Starting at the `sm` breakpoint:**

- `col-sm-offset-quarter`
- `col-sm-offset-third`
- `col-sm-offset-half`
- `col-sm-offset-two-third`
- `col-sm-offset-three-quarter`
- `col-sm-offset-full`

**Starting at the `md` breakpoint:**

- `col-md-offset-quarter`
- `col-md-offset-third`
- `col-md-offset-half`
- `col-md-offset-two-third`
- `col-md-offset-three-quarter`
- `col-md-offset-full`

**Starting at the `lg` breakpoint:**

- `col-lg-offset-quarter`
- `col-lg-offset-third`
- `col-lg-offset-half`
- `col-lg-offset-two-third`
- `col-lg-offset-three-quarter`
- `col-lg-offset-full`

#### Numeric Classes

**At any size:**

- `col-offset-1`
- `col-offset-2`
- `col-offset-3`
- `col-offset-4`
- `col-offset-5`
- `col-offset-6`
- `col-offset-7`
- `col-offset-8`
- `col-offset-9`
- `col-offset-10`
- `col-offset-11`
- `col-offset-12`

**Starting at the `xs` breakpoint:**

- `col-xs-offset-1`
- `col-xs-offset-2`
- `col-xs-offset-3`
- `col-xs-offset-4`
- `col-xs-offset-5`
- `col-xs-offset-6`
- `col-xs-offset-7`
- `col-xs-offset-8`
- `col-xs-offset-9`
- `col-xs-offset-10`
- `col-xs-offset-11`
- `col-xs-offset-12`

**Starting at the `sm` breakpoint:**

- `col-sm-offset-1`
- `col-sm-offset-2`
- `col-sm-offset-3`
- `col-sm-offset-4`
- `col-sm-offset-5`
- `col-sm-offset-6`
- `col-sm-offset-7`
- `col-sm-offset-8`
- `col-sm-offset-9`
- `col-sm-offset-10`
- `col-sm-offset-11`
- `col-sm-offset-12`

**Starting at the `md` breakpoint:**

- `col-md-offset-1`
- `col-md-offset-2`
- `col-md-offset-3`
- `col-md-offset-4`
- `col-md-offset-5`
- `col-md-offset-6`
- `col-md-offset-7`
- `col-md-offset-8`
- `col-md-offset-9`
- `col-md-offset-10`
- `col-md-offset-11`
- `col-md-offset-12`

**Starting at the `lg` breakpoint:**

- `col-lg-offset-1`
- `col-lg-offset-2`
- `col-lg-offset-3`
- `col-lg-offset-4`
- `col-lg-offset-5`
- `col-lg-offset-6`
- `col-lg-offset-7`
- `col-lg-offset-8`
- `col-lg-offset-9`
- `col-lg-offset-10`
- `col-lg-offset-11`
- `col-lg-offset-12`