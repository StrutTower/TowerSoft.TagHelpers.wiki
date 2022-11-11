Simple tag helper that will disable a link if the supplied boolean is false. This is done by adding the class `disable-link`. The CSS below is required.

## Usage
```html
<a href="#" asp-enabled="@Boolean">Link</a>
```

#### Output

```html
<a href="#" class="disable-link">Link</a>
```

## Attributes

| Name | Required | Data Type | Descirption |
|-|:-:|:-:|-|
| asp-enabled | Required | Boolean | Boolean that sets if the link is enabled or not |


## CSS
Requires the following CSS class:

```css
a.disable-link {
    pointer-events: none;
    cursor: default;
    color: [Your font color];
}
```

or using Sass:

```scss
a.disable-link {
    pointer-events: none;
    cursor: default;
    color: $body-color;
}
```