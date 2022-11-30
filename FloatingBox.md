# How to use?

This component is required for pop-up elements: tooltips, dropdowns, popup elements and etc. It provides a large number of settings for different cases. Pay attention for mobile devices: it will be more comfortable if user works with modals intead of popup elements. 

# Properties
> extends PropsWithChildren

| Property name | Required | Type  | Default  | Description |
|---|---|---|---|---|
| **`target`** | ✅ | `Element`  | `null`  | The key element around which positioning is calculated |
| **`offset`** | | `number`  | `4`  | Offset between `FloatingBox` and `target` |
| **`placement`** | | `string`  | `auto`  | Placement of FloatingBox. You can specify one of sides: `top`, `bottom`, `left`, `right` or edge (for example, `bottom-start`) |
| **`popperProps`** | | `Omit<Popper.Options, modifiers>`  | `undefined`  | Additional properties for popper.js |
| **`useParentWidth`** | | `boolean`  | `false`  | If this prop is enabled then width of `FloatingBox` depends on `target` width |
| **`minWidth`** | | `number`  | `undefined`  | Minimal width of `FloatingBox` |
| **`maxHeight`** | | `number` or `string`  | `auto`  | Maximal height of `FloatingBox`. If content doesn't fit then scrollbar appears. |
| **`useParentRef`** | | `boolean`  | `false`  | If this prop is enabled then `FloatingBox` will place as child of `.altrone` element or `document.body` |
| **`preventClose`** | | `(e: MouseEvent) => boolean`  | `undefined`  | If the callback returns `true`, then the click prevents the popup from closing |
| **`mobileBehaviour`** | | `FloatingBoxMobileBehaviour`  | `FloatingBoxMobileBehaviour.default`  | Behavior for mobile devices. Possible variants: `default` or `modal`. |

# Callbacks
> extends PropsWithChildren

| Property name | Required | Type  | Description |
|---|---|---|---|
| **`onClose`** | ✅ | `() => void` | Callback when user clicks outside `FloatingBox` or when `preventClose` returns `false` |

# History
* **`1.0.0`**
  - Component released
