## Typography Functions

### Type-style 

### Type-scale 

### Type-scale-category 

## Typography Mixins

### Type-style 

The **type-style** mixin accept a type category as a parameter and includes all category related styles into a style block. For instance, the following code will add all **h1** styles to the **custom-h1** class:

```html
.custom-h1 {
   @include type-style('h1');
   color: red;
}
```

### Type-style-vars 

The **type-style-vars** mixin transforms a type style map into css font variables. It takes two parameters: **$name** - The custom CSS variable name; **$type-style** - A type style map reference as produced by type-style. The following examle demonstrates how to assign the **h1** styles to custom CSS property:

```html
$h1-style: type-scale-category($type-scale, 'h1');
@include type-style-vars('h1', $h1-style);
```

### Type-style-classes 

The **type-style-classes** mixin creates CSS classes with style rules for all categories in the ITypeScale map.

### Type-style-elements 

The **type-style-elements** styles all native elements that match the IElementCategories map.

### Typography 

The **typography** mixin adds typography styles for all categories and creates custom typography class selectors. The produced styles are based on the passed parameters for:     

$font-family - The font family to be used across all typographic elements.       

$type-scale - A type scale map as produced by the type-scale function.     

Example:   

```html
// Includes typography variables based on Roboto typeface and Material type scale
@include typography('Roboto, sans-serif', $material-type-scale);
```

## Typography Types

### ITypeScale

The type system in Ignite UI Theming is a type scale consisting of 13 different category type styles, defined in the **$ITypeScale** list:

```html
$ITypeScale: (
    h1,
    h2,
    h3,
    h4,
    h5,
    h6,
    subtitle-1,
    subtitle-2,
    body-1,
    body-2,
    button,
    caption,
    overline
);
```

### ITypeStyle

The **$ITypeStyle** map represents a set of styles, the same for all categories:

```html
$ITypeStyle: (
    font-family: var(--ig-font-family),
    font-size: null,
    font-weight: normal,
    font-style: normal,
    line-height: normal,
    letter-spacing: normal,
    text-transform: none,
    margin-top: 0,
    margin-bottom: 0
);
```

### IElementCategories

The **$IElementCategories** is a list of all category type styles that can be maped to native elements:

```html
$IElementCategories: (
    h1: 'h1',
    h2: 'h2',
    h3: 'h3',
    h4: 'h4',
    h5: 'h5',
    h6: 'h6',
    body-1: 'p',
);
```

Users can modify all of the aforementioned lists, adding new categories or type styles as well as update the mapping to native elements.