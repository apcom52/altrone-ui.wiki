# How to use?
If you have some buttons in one place - you should wrap them into <ButtonContainer>. Also you can specify direction of ButtonContainer. 


# Properties
> extends React.HTMLProps<HTMLDivElement>

| Property name  | Required | Type  | Default  | Description |
|---|---|---|---|---|
| **`children`**  | ✅ | `Children`  | `null`  | Button list  |
| **`direction`**  | | `Direction`  | `Direction.horizontal`  | Directions of buttons. Possible variants: `horizontal` or `vertical`  |
| **`align`**  | | `Align`  | `Align.start`  | Alignment of children buttons. Possible variants: `start`, `center` or `end`.  |
| **`mobileFluid`** | | `boolean`  | `false`  | Makes the width of all mobile buttons fit the full width of the container |


# History
### 1. Angry Acromantula
* **`1.0.0`**
  - Component released