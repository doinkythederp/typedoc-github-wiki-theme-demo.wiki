# Interface: User

A simple interface. Each property has its own doc comment.

TypeDoc even supports doc comments on nested type definitions, as shown by the `name` property.

## Hierarchy

- **`User`**

  ↳ [`AdminUser`](../wiki/AdminUser)

## Table of contents

### Properties

- [id](../wiki/User#id)
- [email](../wiki/User#email)
- [name](../wiki/User#name)

## Properties

### id

• **id**: `number`

The user's ID.

#### Defined in

[typedoc/example/src/types.ts:19](https://github.com/TypeStrong/typedoc/blob/1e0e38cf/example/src/types.ts#L19)

___

### email

• **email**: `string`

The user's email address.

#### Defined in

[typedoc/example/src/types.ts:22](https://github.com/TypeStrong/typedoc/blob/1e0e38cf/example/src/types.ts#L22)

___

### name

• **name**: `Object`

The user's name.

#### Type declaration

| Name | Type | Description |
| :------ | :------ | :------ |
| `first` | `string` | The person's given name. |
| `last` | `string` | The person's family name. |

#### Defined in

[typedoc/example/src/types.ts:25](https://github.com/TypeStrong/typedoc/blob/1e0e38cf/example/src/types.ts#L25)
