# How to use

Buttons give to user simple way to do any actions in your application. Button should be instantly recognizable and well placed into your application. 

# Button roles

Button component support separation by role:
* `default` - button with simple action. Also this role uses for "Cancel" buttons
* `primary` - button with general effect. For instance, "Submit" or "Apply"
* `success` - button with success effect (if you have another primary button)
* `danger` - button with dangerous effect. For instance, "Delete".

# Properties
> extends Omit<React.HTMLProps<HTMLButtonElement>, 'style' | 'target' | 'size'>

| Property name | Required | Type  | Default  | Description |
|---|---|---|---|---|
| **`children`** | ✅ | `Children`  | `null`  | Button content  |
| **`role`**  | | `Role`  | `Role.default`  | Button role     |
| **`variant`**  | | `ButtonVariant`  | `ButtonVariant.default`  | Style of button. Possible variants: `default`, `borders`, `transparent`, `text`  |
| **`href`**  | | `string`  | `undefined`  | Transform button into link with this link  |
| **`target`**  | | `string`  | `_self`  | This property can be used if you set `href`. This prop specifies where to open the linked document.    |
| **`fluid`**  | | `boolean`  | `false`  | Stretches the button to the full width of the container |
| **`leftIcon`**  | | `JSX.Element`  | `null`  | Left icon of button. You can you Altrone `<Icon>` component or your own icon |
| **`rightIcon`**  | | `JSX.Element`  | `null`  | Right icon of button. You can you Altrone `<Icon>` component or your own icon |
| **`size`**  | | `Size`  | `Size.medium`  | Size of button. Possible sizes: `small`, `medium` or `large` |
| **`dropdown`**  | | `ContextMenuType`  | `[]`  | If this prop is set then the context menu will be showed when clicked |
| **`isIcon`**  | | `boolean`  | `false`  | The property indicates that the button contains only one icon. It changes the style of the button. You cannot use this prop with `leftIcon` or `rightIcon` |

# Callbacks
> extends Omit<React.HTMLProps<HTMLButtonElement>, 'style' | 'target' | 'size'>

You can use default `onClick`, `onFocus`, `onBlur` callback from `React.HTMLProps<HTMLButtonElement>`

# History
### 1. Angry Acromantula
* **`1.0.0`**
  - Component released