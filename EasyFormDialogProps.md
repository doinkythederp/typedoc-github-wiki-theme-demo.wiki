# Interface: EasyFormDialogProps

The props type of [[`EasyFormDialog`]].

## Table of contents

### Properties

- [title](../wiki/EasyFormDialogProps#title)
- [submitButtonText](../wiki/EasyFormDialogProps#submitbuttontext)
- [submitButtonClass](../wiki/EasyFormDialogProps#submitbuttonclass)
- [cancelButtonText](../wiki/EasyFormDialogProps#cancelbuttontext)
- [submitEnabled](../wiki/EasyFormDialogProps#submitenabled)
- [formIsValid](../wiki/EasyFormDialogProps#formisvalid)
- [showValidation](../wiki/EasyFormDialogProps#showvalidation)
- [closeRef](../wiki/EasyFormDialogProps#closeref)
- [modalClass](../wiki/EasyFormDialogProps#modalclass)
- [focusFirst](../wiki/EasyFormDialogProps#focusfirst)
- [showFooter](../wiki/EasyFormDialogProps#showfooter)

### Methods

- [onShowValidationChange](../wiki/EasyFormDialogProps#onshowvalidationchange)
- [onSuccess](../wiki/EasyFormDialogProps#onsuccess)
- [onClose](../wiki/EasyFormDialogProps#onclose)
- [onSubmit](../wiki/EasyFormDialogProps#onsubmit)
- [onCancel](../wiki/EasyFormDialogProps#oncancel)

## Properties

### title

• **title**: `ReactNode`

The title of the dialog. Can be a JSX element.

#### Defined in

[typedoc/example/src/reactComponents.tsx:83](https://github.com/TypeStrong/typedoc/blob/1e0e38cf/example/src/reactComponents.tsx#L83)

___

### submitButtonText

• **submitButtonText**: `string`

The text of the submit button.

#### Defined in

[typedoc/example/src/reactComponents.tsx:86](https://github.com/TypeStrong/typedoc/blob/1e0e38cf/example/src/reactComponents.tsx#L86)

___

### submitButtonClass

• `Optional` **submitButtonClass**: `string`

The CSS class of the submit button.

#### Defined in

[typedoc/example/src/reactComponents.tsx:89](https://github.com/TypeStrong/typedoc/blob/1e0e38cf/example/src/reactComponents.tsx#L89)

___

### cancelButtonText

• `Optional` **cancelButtonText**: `string`

The text of the cancel button. Defaults to "Cancel".

#### Defined in

[typedoc/example/src/reactComponents.tsx:92](https://github.com/TypeStrong/typedoc/blob/1e0e38cf/example/src/reactComponents.tsx#L92)

___

### submitEnabled

• `Optional` **submitEnabled**: `boolean`

Allows you to disable the submit button even if `getSubmitEnabled()`
would return true.

This can be useful if you want to disable the submit button while a query
is in progress.

#### Defined in

[typedoc/example/src/reactComponents.tsx:101](https://github.com/TypeStrong/typedoc/blob/1e0e38cf/example/src/reactComponents.tsx#L101)

___

### formIsValid

• **formIsValid**: `boolean`

A boolean indicating if the form is valid.

#### Defined in

[typedoc/example/src/reactComponents.tsx:104](https://github.com/TypeStrong/typedoc/blob/1e0e38cf/example/src/reactComponents.tsx#L104)

___

### showValidation

• **showValidation**: `boolean`

A boolean indicating if validation feedback is being shown.

#### Defined in

[typedoc/example/src/reactComponents.tsx:107](https://github.com/TypeStrong/typedoc/blob/1e0e38cf/example/src/reactComponents.tsx#L107)

___

### closeRef

• `Optional` **closeRef**: `MutableRefObject`<() => `void`\>

This prop accepts a ref object that holds a function of type `() =>
void`. You can execute the function to programmatically close the dialog:

```
closeRef.current()
```

#### Defined in

[typedoc/example/src/reactComponents.tsx:173](https://github.com/TypeStrong/typedoc/blob/1e0e38cf/example/src/reactComponents.tsx#L173)

___

### modalClass

• `Optional` **modalClass**: `string`

The CSS class added to the underlying Bootstrap modal.

#### Defined in

[typedoc/example/src/reactComponents.tsx:176](https://github.com/TypeStrong/typedoc/blob/1e0e38cf/example/src/reactComponents.tsx#L176)

___

### focusFirst

• `Optional` **focusFirst**: `boolean`

Set to `false` to disable the default behavior of focusing the first
input.

#### Defined in

[typedoc/example/src/reactComponents.tsx:182](https://github.com/TypeStrong/typedoc/blob/1e0e38cf/example/src/reactComponents.tsx#L182)

___

### showFooter

• `Optional` **showFooter**: `boolean`

Set to `false` to hide the modal footer, which contains the submit and
cancel buttons.

#### Defined in

[typedoc/example/src/reactComponents.tsx:188](https://github.com/TypeStrong/typedoc/blob/1e0e38cf/example/src/reactComponents.tsx#L188)

## Methods

### onShowValidationChange

▸ **onShowValidationChange**(`showValidation`): `void`

A callback that fires when the dialog is submitted.

#### Parameters

| Name | Type |
| :------ | :------ |
| `showValidation` | `boolean` |

#### Returns

`void`

#### Defined in

[typedoc/example/src/reactComponents.tsx:110](https://github.com/TypeStrong/typedoc/blob/1e0e38cf/example/src/reactComponents.tsx#L110)

___

### onSuccess

▸ **onSuccess**(`payload`): `Promise`<`void`\>

A callback that fires after the `submit` function succeeds.

If the `submit` function returned `responseData`, it is passed to your
`onSuccess` function.

Your `onSuccess` callback must return a promise. The submit button will
continue showing a loading indicator until the promise resolves. This is
to support refetching the data that was updated by the form submission.

#### Parameters

| Name | Type |
| :------ | :------ |
| `payload` | `unknown` |

#### Returns

`Promise`<`void`\>

#### Defined in

[typedoc/example/src/reactComponents.tsx:122](https://github.com/TypeStrong/typedoc/blob/1e0e38cf/example/src/reactComponents.tsx#L122)

___

### onClose

▸ **onClose**(): `void`

A callback that fires when the dialog has completely closed. Your
`onClose` callback should update call, for example,
`setDialogVisible(false)` so that the `EasyFormDialog` is no longer
rendered.

#### Returns

`void`

#### Defined in

[typedoc/example/src/reactComponents.tsx:130](https://github.com/TypeStrong/typedoc/blob/1e0e38cf/example/src/reactComponents.tsx#L130)

___

### onSubmit

▸ **onSubmit**(`formData`): `Promise`<`void`\> \| `Promise`<`undefined` \| { `shouldClose?`: `boolean` ; `responseData`: `unknown`  }\>

A callback that fires when the form is submitted. You will typically
perform an API call in your `submit` function.

Your `submit` function can optionally return an object in the shape

```
{
    shouldClose?: boolean
    responseData: unknown
}
```

Using `formData` is deprecated. Use controlled components instead.

`formData` will be `{}` if the optional peer dependency `jquery` is not
installed.

#### Parameters

| Name | Type |
| :------ | :------ |
| `formData` | `Record`<`string`, `string` \| `boolean`\> |

#### Returns

`Promise`<`void`\> \| `Promise`<`undefined` \| { `shouldClose?`: `boolean` ; `responseData`: `unknown`  }\>

#### Defined in

[typedoc/example/src/reactComponents.tsx:150](https://github.com/TypeStrong/typedoc/blob/1e0e38cf/example/src/reactComponents.tsx#L150)

___

### onCancel

▸ `Optional` **onCancel**(): `void`

An uncommonly-used callback that fires when the user clicks the cancel button.

#### Returns

`void`

#### Defined in

[typedoc/example/src/reactComponents.tsx:163](https://github.com/TypeStrong/typedoc/blob/1e0e38cf/example/src/reactComponents.tsx#L163)
