# Enumeration: EnumLikeObject

Since TypeScript's `enum` can be inconvenient to work with, some packages define their own enum-like objects:

```
export const EnumLikeObject = {
    Pending: 'pending',
    InProgress: 'inProgress',
    Completed: 'completed'
} as const
```

Use the `@enum` tag to make TypeDoc document this object as an enum.

## Table of contents

### Enumeration members

- [Pending](../wiki/EnumLikeObject#pending)
- [InProgress](../wiki/EnumLikeObject#inprogress)
- [Completed](../wiki/EnumLikeObject#completed)

## Enumeration members

### Pending

• **Pending** = `"pending"`

#### Defined in

[typedoc/example/src/enums.ts:47](https://github.com/TypeStrong/typedoc/blob/1e0e38cf/example/src/enums.ts#L47)

___

### InProgress

• **InProgress** = `"inProgress"`

Indicates that a courier is en route delivering this order.

#### Defined in

[typedoc/example/src/enums.ts:50](https://github.com/TypeStrong/typedoc/blob/1e0e38cf/example/src/enums.ts#L50)

___

### Completed

• **Completed** = `"completed"`

#### Defined in

[typedoc/example/src/enums.ts:52](https://github.com/TypeStrong/typedoc/blob/1e0e38cf/example/src/enums.ts#L52)
