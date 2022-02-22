# Class: DeliveryCustomer

A class that extends [[`Customer`]].

## Hierarchy

- [`Customer`](../wiki/Customer)

  ↳ **`DeliveryCustomer`**

## Table of contents

### Constructors

- [constructor](../wiki/DeliveryCustomer#constructor)

### Properties

- [id](../wiki/DeliveryCustomer#id)
- [name](../wiki/DeliveryCustomer#name)
- [contactName](../wiki/DeliveryCustomer#contactname)
- [preferredCourierId](../wiki/DeliveryCustomer#preferredcourierid)
- [subscriptionType](../wiki/DeliveryCustomer#subscriptiontype)

### Accessors

- [nextOrderNumber](../wiki/DeliveryCustomer#nextordernumber)

### Methods

- [onOrderPlaced](../wiki/DeliveryCustomer#onorderplaced)
- [onOrderPlacedArrowFunction](../wiki/DeliveryCustomer#onorderplacedarrowfunction)
- [isValid](../wiki/DeliveryCustomer#isvalid)

## Constructors

### constructor

• **new DeliveryCustomer**(`id`, `name`, `nextOrderNumber`, `subscriptionType`)

The constructor of the `DeliveryCustomer` class.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `id` | `number` | the customer's database ID |
| `name` | `string` | the customer's name |
| `nextOrderNumber` | `string` \| `number` | the next number to use when this customer places an order |
| `subscriptionType` | ``"basic"`` \| ``"enterprise"`` | whether this customer has a basic or enterprise subscription |

#### Overrides

[Customer](../wiki/Customer).[constructor](../wiki/Customer#constructor)

#### Defined in

[typedoc/example/src/classes/Customer.ts:96](https://github.com/TypeStrong/typedoc/blob/1e0e38cf/example/src/classes/Customer.ts#L96)

## Properties

### id

• `Readonly` **id**: `number`

A public readonly property.

#### Inherited from

[Customer](../wiki/Customer).[id](../wiki/Customer#id)

#### Defined in

[typedoc/example/src/classes/Customer.ts:8](https://github.com/TypeStrong/typedoc/blob/1e0e38cf/example/src/classes/Customer.ts#L8)

___

### name

• **name**: `string`

A public property that can be reassigned.

#### Inherited from

[Customer](../wiki/Customer).[name](../wiki/Customer#name)

#### Defined in

[typedoc/example/src/classes/Customer.ts:11](https://github.com/TypeStrong/typedoc/blob/1e0e38cf/example/src/classes/Customer.ts#L11)

___

### contactName

• `Protected` `Optional` **contactName**: `string`

An optional protected property.

#### Inherited from

[Customer](../wiki/Customer).[contactName](../wiki/Customer#contactname)

#### Defined in

[typedoc/example/src/classes/Customer.ts:14](https://github.com/TypeStrong/typedoc/blob/1e0e38cf/example/src/classes/Customer.ts#L14)

___

### preferredCourierId

• `Optional` **preferredCourierId**: `number`

A property defined on the subclass.

#### Defined in

[typedoc/example/src/classes/Customer.ts:83](https://github.com/TypeStrong/typedoc/blob/1e0e38cf/example/src/classes/Customer.ts#L83)

___

### subscriptionType

• `Readonly` **subscriptionType**: ``"basic"`` \| ``"enterprise"``

Another property defined on the subclass.

#### Defined in

[typedoc/example/src/classes/Customer.ts:86](https://github.com/TypeStrong/typedoc/blob/1e0e38cf/example/src/classes/Customer.ts#L86)

## Accessors

### nextOrderNumber

• `get` **nextOrderNumber**(): `string`

A getter that prepends a number sign to the private `_nextOrderNumber`
property.

#### Returns

`string`

#### Inherited from

Customer.nextOrderNumber

#### Defined in

[typedoc/example/src/classes/Customer.ts:23](https://github.com/TypeStrong/typedoc/blob/1e0e38cf/example/src/classes/Customer.ts#L23)

• `set` **nextOrderNumber**(`value`): `void`

A setter that takes in either a string or a number and sets the private
`_nextOrderNumber` property.

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `string` \| `number` |

#### Returns

`void`

#### Inherited from

Customer.nextOrderNumber

#### Defined in

[typedoc/example/src/classes/Customer.ts:31](https://github.com/TypeStrong/typedoc/blob/1e0e38cf/example/src/classes/Customer.ts#L31)

## Methods

### onOrderPlaced

▸ **onOrderPlaced**(): `void`

A public method. To be called when an order is placed for this customer.

#### Returns

`void`

#### Inherited from

[Customer](../wiki/Customer).[onOrderPlaced](../wiki/Customer#onorderplaced)

#### Defined in

[typedoc/example/src/classes/Customer.ts:54](https://github.com/TypeStrong/typedoc/blob/1e0e38cf/example/src/classes/Customer.ts#L54)

___

### onOrderPlacedArrowFunction

▸ **onOrderPlacedArrowFunction**(): `void`

A public method that's defined using an arrow function.

TypeDoc knows to document this as a method rather than a property.

#### Returns

`void`

#### Inherited from

[Customer](../wiki/Customer).[onOrderPlacedArrowFunction](../wiki/Customer#onorderplacedarrowfunction)

#### Defined in

[typedoc/example/src/classes/Customer.ts:63](https://github.com/TypeStrong/typedoc/blob/1e0e38cf/example/src/classes/Customer.ts#L63)

___

### isValid

▸ `Protected` **isValid**(): `boolean`

An example of overriding a protected method.

A `DeliveryCustomer` can only have a preferred courier if its
subscription type is enterprise.

#### Returns

`boolean`

#### Overrides

[Customer](../wiki/Customer).[isValid](../wiki/Customer#isvalid)

#### Defined in

[typedoc/example/src/classes/Customer.ts:112](https://github.com/TypeStrong/typedoc/blob/1e0e38cf/example/src/classes/Customer.ts#L112)
