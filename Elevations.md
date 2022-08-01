The **elevetions** are all about **box-shadow**, the mixin `@mixin elevations()` provide you whit a way to generate custom CSS properties for your own elevations.

## Elevations

The elevations mixin accepts an SCSS list of elevations as shown in the example below.

```SCSS
$elevations: (
    small: box-shadow(0 .125rem .25rem rgba(0 0 0 / 75%)),
    medium: box-shadow(0 .25rem .5rem rgba(0 0 0 / 85%)),
    large: box-shadow(0 .75rem 1rem rgba(0 0 0 / 95%)),
);
```

Each item in the list has to have a name and a box-shadow

```SCSS
(
   small: box-shadow(0 .125rem .25rem #333)
)
```

Now to use the mixin you can simply include it where you need it like this: 

```SCSS
:root {
    @include elevations($elevations);
}
```

The mixin will produce CSS variables for each shadow in the elevation list.

```SCSS
-ig-elevation-small: ...
-ig-elevation-medium: ...
-ig-elevation-large: ...
```

Now you can use your newly produced CSS properties as you usually do.

```SCSS
.my-class {
   box-shadow: var(-ig-elevation-medium)
}
```

## Elevation mixin

You can also use the **ig-elevation** mixin to do the same thing. The mixin accepts only one argument: the shadow name.


```SCSS
.my-class {
   @include elevation(small);
```

# Elevation functions

## box-shadow();

The box-shadow function is used to sort out a list of valid only box-shadows. It accepts a list of shadows and returns a transformed list based on the value of the ig-elevation-factor variable.

```SCSS
var(--ig-elevation-factor, 1);

// Input
box-shadow((0 0 2px 3px black, 0 6px 9px orange))

// Output
(
  0 0 calc(--ig-elevation-factor * 2px) calc(--ig-elevation-factor * 3px) black,
  0 calc(--ig-elevation-factor * 6px) calc(--ig-elevation-factor * 9px) orange
)
```

Using the factor variable you can modify all your shadows by changing a single value.