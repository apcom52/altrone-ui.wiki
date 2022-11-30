# How to use?

`Form` component it is a wrapper for form components. There are three levels of hierarchy: `Form`, `FormGroup` and `FormField`. 

# Components

## Form
This is a root wrapper, which wraps all children elements into `<form>`

### Properties
> extends Omit<React.HTMLProps<HTMLFormElement>, 'required' | 'disabled'>, FormContextProps

## FormGroup
This is a wrapper for one or several `FormField`. You can set a different layout for each `FormGroup`. 

### Properties
> extends React.HTMLProps<HTMLDivElement>, FormContextProps

| Property name | Required | Type  | Default  | Description |
|---|---|---|---|---|
| **`children`** | ✅ | `Children`  | `null`  | FormGroup content  |
| **`variant`**  | | `FormGroupVariant`  | `default`  | layout of FormGroup. Can be: `default`, `linear` or `row` |
| **`align`**  | | `Align`  | `start`  | Alignment of inner FormFields. Can be: `start`, `center` or `end` |
| **`weights`**  | | `number[]`  | `[]`  | You can use this prop if your `variant` = `linear`. This prop specifies weight of each column |

## FormField
This is a wrapper for form component. Use any form component (or component with another purpose) as children.

### Properties
> extends React.HTMLProps<HTMLDivElement>, FormContextProps

| Property name | Required | Type  | Default  | Description |
|---|---|---|---|---|
| **`children`** | ✅ | `Children`  | `null`  | FormField content  |
| **`label`**  | | `string`  | `undefined`  | Label of form component |
| **`required`**  | | `boolean`  | `false`  | Form component is required |


# History
### 1. Angry Acromantula
* **`1.0.0`**
  - Component released