# Class: Customer

An abstract base class for the customer entity in our application.

Notice how TypeDoc shows the inheritance hierarchy for our class.

## Hierarchy

- **`Customer`**

  ↳ [`DeliveryCustomer`](../wiki/DeliveryCustomer)

## Table of contents

### Constructors

- [constructor](../wiki/Customer#constructor)

### Properties

- [id](../wiki/Customer#id)
- [name](../wiki/Customer#name)
- [contactName](../wiki/Customer#contactname)
- [\_nextOrderNumber](../wiki/Customer#_nextordernumber)

### Accessors

- [nextOrderNumber](../wiki/Customer#nextordernumber)

### Methods

- [onOrderPlaced](../wiki/Customer#onorderplaced)
- [onOrderPlacedArrowFunction](../wiki/Customer#onorderplacedarrowfunction)
- [isValid](../wiki/Customer#isvalid)
- [doInternalStuff](../wiki/Customer#dointernalstuff)

## Constructors

### constructor

• **new Customer**(`id`, `name`, `nextOrderNumber`)

The constructor of the `Customer` class.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `id` | `number` | the customer's database ID |
| `name` | `string` | the customer's name |
| `nextOrderNumber` | `string` \| `number` | the next number to use when this customer places an order |

#### Defined in

[typedoc/example/src/classes/Customer.ts:46](https://github.com/TypeStrong/typedoc/blob/1e0e38cf/example/src/classes/Customer.ts#L46)

## Properties

### id

• `Readonly` **id**: `number`

A public readonly property.

#### Defined in

[typedoc/example/src/classes/Customer.ts:8](https://github.com/TypeStrong/typedoc/blob/1e0e38cf/example/src/classes/Customer.ts#L8)

___

### name

• **name**: `string`

A public property that can be reassigned.

#### Defined in

[typedoc/example/src/classes/Customer.ts:11](https://github.com/TypeStrong/typedoc/blob/1e0e38cf/example/src/classes/Customer.ts#L11)

___

### contactName

• `Protected` `Optional` **contactName**: `string`

An optional protected property.

#### Defined in

[typedoc/example/src/classes/Customer.ts:14](https://github.com/TypeStrong/typedoc/blob/1e0e38cf/example/src/classes/Customer.ts#L14)

___

### \_nextOrderNumber

• `Private` **\_nextOrderNumber**: `number` = `0`

A private property that is accessed via a getter and setter.

#### Defined in

[typedoc/example/src/classes/Customer.ts:17](https://github.com/TypeStrong/typedoc/blob/1e0e38cf/example/src/classes/Customer.ts#L17)

## Accessors

### nextOrderNumber

• `get` **nextOrderNumber**(): `string`

A getter that prepends a number sign to the private `_nextOrderNumber`
property.

#### Returns

`string`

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

#### Defined in

[typedoc/example/src/classes/Customer.ts:31](https://github.com/TypeStrong/typedoc/blob/1e0e38cf/example/src/classes/Customer.ts#L31)

## Methods

### onOrderPlaced

▸ **onOrderPlaced**(): `void`

A public method. To be called when an order is placed for this customer.

#### Returns

`void`

#### Defined in

[typedoc/example/src/classes/Customer.ts:54](https://github.com/TypeStrong/typedoc/blob/1e0e38cf/example/src/classes/Customer.ts#L54)

___

### onOrderPlacedArrowFunction

▸ **onOrderPlacedArrowFunction**(): `void`

A public method that's defined using an arrow function.

TypeDoc knows to document this as a method rather than a property.

#### Returns

`void`

#### Defined in

[typedoc/example/src/classes/Customer.ts:63](https://github.com/TypeStrong/typedoc/blob/1e0e38cf/example/src/classes/Customer.ts#L63)

___

### isValid

▸ `Protected` **isValid**(): `boolean`

A protected method.

#### Returns

`boolean`

#### Defined in

[typedoc/example/src/classes/Customer.ts:68](https://github.com/TypeStrong/typedoc/blob/1e0e38cf/example/src/classes/Customer.ts#L68)

___

### doInternalStuff

▸ `Private` **doInternalStuff**(): `void`

A private method.

#### Returns

`void`

#### Defined in

[typedoc/example/src/classes/Customer.ts:73](https://github.com/TypeStrong/typedoc/blob/1e0e38cf/example/src/classes/Customer.ts#L73)
