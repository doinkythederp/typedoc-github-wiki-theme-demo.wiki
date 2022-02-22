# Interface: AdminUser

An interface that extends [[`User`]] and adds more properties.

Notice how TypeDoc automatically shows the inheritance hierarchy and where
each property was originally defined.

## Hierarchy

- [`User`](../wiki/User)

  ↳ **`AdminUser`**

## Table of contents

### Properties

- [id](../wiki/AdminUser#id)
- [email](../wiki/AdminUser#email)
- [name](../wiki/AdminUser#name)
- [administrativeArea](../wiki/AdminUser#administrativearea)
- [jobTitle](../wiki/AdminUser#jobtitle)

## Properties

### id

• **id**: `number`

The user's ID.

#### Inherited from

[User](../wiki/User).[id](../wiki/User#id)

#### Defined in

[typedoc/example/src/types.ts:19](https://github.com/TypeStrong/typedoc/blob/1e0e38cf/example/src/types.ts#L19)

___

### email

• **email**: `string`

The user's email address.

#### Inherited from

[User](../wiki/User).[email](../wiki/User#email)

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

#### Inherited from

[User](../wiki/User).[name](../wiki/User#name)

#### Defined in

[typedoc/example/src/types.ts:25](https://github.com/TypeStrong/typedoc/blob/1e0e38cf/example/src/types.ts#L25)

___

### administrativeArea

• **administrativeArea**: ``"sales"`` \| ``"delivery"`` \| ``"billing"``

#### Defined in

[typedoc/example/src/types.ts:41](https://github.com/TypeStrong/typedoc/blob/1e0e38cf/example/src/types.ts#L41)

___

### jobTitle

• **jobTitle**: `string`

#### Defined in

[typedoc/example/src/types.ts:42](https://github.com/TypeStrong/typedoc/blob/1e0e38cf/example/src/types.ts#L42)
