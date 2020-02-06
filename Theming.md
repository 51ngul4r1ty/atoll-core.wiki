Atoll uses CSS modules to style components.  The theming is handled via custom properties (variables).  This page will list the variables and their default values.

Theme variable naming follows this convention: --{modifier}[-{action}]-{object}-{type}

For example, modifier could be "normal" or "inverted", with an object like "page" or "pen", and a type being "color" or "size".

In some cases an action is required, for example, "hover" to indicate that this variable is only applied for the case where the user hovers over the element.

| Color Name | Normal Variable                          | Inverted Variable                 |
|------------|------------------------------------------|-----------------------------------|
| Page Color | --normal-page-color=white                | --inverted-page-color=black       |
| Pen Color  | --normal-pen-color=black                 | --inverted-pen-color=white        |
|            | --normal-active-page-color=#ddd          | --inverted-active-page-color=#555 |
|            | --normal-focus-page-color=#eee           | --inverted-focus-page-color=#444  |
|            | --normal-hover-shadow=rgba(0, 0, 0, 0.4) | N/A                               |
|            | --normal-hover-shadow-size=0.6rem        | N/A
|            | --medium-font-size=1.0rem                | N/A
|            | --large-font-size=1.25rem                | N/A
