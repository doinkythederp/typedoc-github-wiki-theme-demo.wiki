# Class: CancellablePromise<T\>

This example shows off how TypeDoc handles

- Complex method signatures
- Static methods
- A method with 10 overload signatures. Wow!
    - Only the implementation signature has a doc comment. TypeDoc
      automatically copies the comment from the implementation signature to
      each of the visible signatures if they don't have one.

A promise with a `cancel` method.  If canceled, the `CancellablePromise` will
reject with a `Cancellation` object. Originally from
[real-cancellable-promise](https://github.com/srmagura/real-cancellable-promise).

## Type parameters

| Name | Description |
| :------ | :------ |
| `T` | what the `CancellablePromise` resolves to |

## Table of contents

### Methods

- [resolve](../wiki/CancellablePromise#resolve)
- [reject](../wiki/CancellablePromise#reject)
- [all](../wiki/CancellablePromise#all)
- [allSettled](../wiki/CancellablePromise#allsettled)
- [race](../wiki/CancellablePromise#race)
- [delay](../wiki/CancellablePromise#delay)
- [then](../wiki/CancellablePromise#then)
- [catch](../wiki/CancellablePromise#catch)
- [finally](../wiki/CancellablePromise#finally)

### Constructors

- [constructor](../wiki/CancellablePromise#constructor)

### Properties

- [promise](../wiki/CancellablePromise#promise)
- [cancel](../wiki/CancellablePromise#cancel)

## Methods

### resolve

▸ `Static` **resolve**(): [`CancellablePromise`](../wiki/CancellablePromise)<`void`\>

Analogous to `Promise.resolve`.

The returned promise should resolve even if it is canceled. The idea is
that the promise is resolved instantaneously, so by the time the promise
is canceled, it has already resolved.

#### Returns

[`CancellablePromise`](../wiki/CancellablePromise)<`void`\>

#### Defined in

[typedoc/example/src/classes/CancellablePromise.ts:179](https://github.com/TypeStrong/typedoc/blob/1e0e38cf/example/src/classes/CancellablePromise.ts#L179)

▸ `Static` **resolve**<`T`\>(`value`): [`CancellablePromise`](../wiki/CancellablePromise)<`T`\>

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `T` |

#### Returns

[`CancellablePromise`](../wiki/CancellablePromise)<`T`\>

#### Defined in

[typedoc/example/src/classes/CancellablePromise.ts:181](https://github.com/TypeStrong/typedoc/blob/1e0e38cf/example/src/classes/CancellablePromise.ts#L181)

___

### reject

▸ `Static` **reject**<`T`\>(`reason?`): [`CancellablePromise`](../wiki/CancellablePromise)<`T`\>

Analogous to `Promise.reject`.

Like `CancellablePromise.resolve`, canceling the returned
`CancellablePromise` is a no-op.

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `reason?` | `unknown` | this should probably be an `Error` object |

#### Returns

[`CancellablePromise`](../wiki/CancellablePromise)<`T`\>

#### Defined in

[typedoc/example/src/classes/CancellablePromise.ts:195](https://github.com/TypeStrong/typedoc/blob/1e0e38cf/example/src/classes/CancellablePromise.ts#L195)

___

### all

▸ `Static` **all**<`T1`, `T2`, `T3`, `T4`, `T5`, `T6`, `T7`, `T8`, `T9`, `T10`\>(`values`): [`CancellablePromise`](../wiki/CancellablePromise)<[`T1`, `T2`, `T3`, `T4`, `T5`, `T6`, `T7`, `T8`, `T9`, `T10`]\>

Analogous to `Promise.all`.

#### Type parameters

| Name |
| :------ |
| `T1` |
| `T2` |
| `T3` |
| `T4` |
| `T5` |
| `T6` |
| `T7` |
| `T8` |
| `T9` |
| `T10` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `values` | readonly [`T1` \| `PromiseLike`<`T1`\>, `T2` \| `PromiseLike`<`T2`\>, `T3` \| `PromiseLike`<`T3`\>, `T4` \| `PromiseLike`<`T4`\>, `T5` \| `PromiseLike`<`T5`\>, `T6` \| `PromiseLike`<`T6`\>, `T7` \| `PromiseLike`<`T7`\>, `T8` \| `PromiseLike`<`T8`\>, `T9` \| `PromiseLike`<`T9`\>, `T10` \| `PromiseLike`<`T10`\>] | an array that may contain `CancellablePromise`s, promises, thenables, and resolved values |

#### Returns

[`CancellablePromise`](../wiki/CancellablePromise)<[`T1`, `T2`, `T3`, `T4`, `T5`, `T6`, `T7`, `T8`, `T9`, `T10`]\>

a [[`CancellablePromise`]], which, if canceled, will cancel each
of the promises passed in to `CancellablePromise.all`.

#### Defined in

[typedoc/example/src/classes/CancellablePromise.ts:199](https://github.com/TypeStrong/typedoc/blob/1e0e38cf/example/src/classes/CancellablePromise.ts#L199)

▸ `Static` **all**<`T1`, `T2`, `T3`, `T4`, `T5`, `T6`, `T7`, `T8`, `T9`\>(`values`): [`CancellablePromise`](../wiki/CancellablePromise)<[`T1`, `T2`, `T3`, `T4`, `T5`, `T6`, `T7`, `T8`, `T9`]\>

Analogous to `Promise.all`.

#### Type parameters

| Name |
| :------ |
| `T1` |
| `T2` |
| `T3` |
| `T4` |
| `T5` |
| `T6` |
| `T7` |
| `T8` |
| `T9` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `values` | readonly [`T1` \| `PromiseLike`<`T1`\>, `T2` \| `PromiseLike`<`T2`\>, `T3` \| `PromiseLike`<`T3`\>, `T4` \| `PromiseLike`<`T4`\>, `T5` \| `PromiseLike`<`T5`\>, `T6` \| `PromiseLike`<`T6`\>, `T7` \| `PromiseLike`<`T7`\>, `T8` \| `PromiseLike`<`T8`\>, `T9` \| `PromiseLike`<`T9`\>] | an array that may contain `CancellablePromise`s, promises, thenables, and resolved values |

#### Returns

[`CancellablePromise`](../wiki/CancellablePromise)<[`T1`, `T2`, `T3`, `T4`, `T5`, `T6`, `T7`, `T8`, `T9`]\>

a [[`CancellablePromise`]], which, if canceled, will cancel each
of the promises passed in to `CancellablePromise.all`.

#### Defined in

[typedoc/example/src/classes/CancellablePromise.ts:214](https://github.com/TypeStrong/typedoc/blob/1e0e38cf/example/src/classes/CancellablePromise.ts#L214)

▸ `Static` **all**<`T1`, `T2`, `T3`, `T4`, `T5`, `T6`, `T7`, `T8`\>(`values`): [`CancellablePromise`](../wiki/CancellablePromise)<[`T1`, `T2`, `T3`, `T4`, `T5`, `T6`, `T7`, `T8`]\>

Analogous to `Promise.all`.

#### Type parameters

| Name |
| :------ |
| `T1` |
| `T2` |
| `T3` |
| `T4` |
| `T5` |
| `T6` |
| `T7` |
| `T8` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `values` | readonly [`T1` \| `PromiseLike`<`T1`\>, `T2` \| `PromiseLike`<`T2`\>, `T3` \| `PromiseLike`<`T3`\>, `T4` \| `PromiseLike`<`T4`\>, `T5` \| `PromiseLike`<`T5`\>, `T6` \| `PromiseLike`<`T6`\>, `T7` \| `PromiseLike`<`T7`\>, `T8` \| `PromiseLike`<`T8`\>] | an array that may contain `CancellablePromise`s, promises, thenables, and resolved values |

#### Returns

[`CancellablePromise`](../wiki/CancellablePromise)<[`T1`, `T2`, `T3`, `T4`, `T5`, `T6`, `T7`, `T8`]\>

a [[`CancellablePromise`]], which, if canceled, will cancel each
of the promises passed in to `CancellablePromise.all`.

#### Defined in

[typedoc/example/src/classes/CancellablePromise.ts:228](https://github.com/TypeStrong/typedoc/blob/1e0e38cf/example/src/classes/CancellablePromise.ts#L228)

▸ `Static` **all**<`T1`, `T2`, `T3`, `T4`, `T5`, `T6`, `T7`\>(`values`): [`CancellablePromise`](../wiki/CancellablePromise)<[`T1`, `T2`, `T3`, `T4`, `T5`, `T6`, `T7`]\>

Analogous to `Promise.all`.

#### Type parameters

| Name |
| :------ |
| `T1` |
| `T2` |
| `T3` |
| `T4` |
| `T5` |
| `T6` |
| `T7` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `values` | readonly [`T1` \| `PromiseLike`<`T1`\>, `T2` \| `PromiseLike`<`T2`\>, `T3` \| `PromiseLike`<`T3`\>, `T4` \| `PromiseLike`<`T4`\>, `T5` \| `PromiseLike`<`T5`\>, `T6` \| `PromiseLike`<`T6`\>, `T7` \| `PromiseLike`<`T7`\>] | an array that may contain `CancellablePromise`s, promises, thenables, and resolved values |

#### Returns

[`CancellablePromise`](../wiki/CancellablePromise)<[`T1`, `T2`, `T3`, `T4`, `T5`, `T6`, `T7`]\>

a [[`CancellablePromise`]], which, if canceled, will cancel each
of the promises passed in to `CancellablePromise.all`.

#### Defined in

[typedoc/example/src/classes/CancellablePromise.ts:241](https://github.com/TypeStrong/typedoc/blob/1e0e38cf/example/src/classes/CancellablePromise.ts#L241)

▸ `Static` **all**<`T1`, `T2`, `T3`, `T4`, `T5`, `T6`\>(`values`): [`CancellablePromise`](../wiki/CancellablePromise)<[`T1`, `T2`, `T3`, `T4`, `T5`, `T6`]\>

Analogous to `Promise.all`.

#### Type parameters

| Name |
| :------ |
| `T1` |
| `T2` |
| `T3` |
| `T4` |
| `T5` |
| `T6` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `values` | readonly [`T1` \| `PromiseLike`<`T1`\>, `T2` \| `PromiseLike`<`T2`\>, `T3` \| `PromiseLike`<`T3`\>, `T4` \| `PromiseLike`<`T4`\>, `T5` \| `PromiseLike`<`T5`\>, `T6` \| `PromiseLike`<`T6`\>] | an array that may contain `CancellablePromise`s, promises, thenables, and resolved values |

#### Returns

[`CancellablePromise`](../wiki/CancellablePromise)<[`T1`, `T2`, `T3`, `T4`, `T5`, `T6`]\>

a [[`CancellablePromise`]], which, if canceled, will cancel each
of the promises passed in to `CancellablePromise.all`.

#### Defined in

[typedoc/example/src/classes/CancellablePromise.ts:253](https://github.com/TypeStrong/typedoc/blob/1e0e38cf/example/src/classes/CancellablePromise.ts#L253)

▸ `Static` **all**<`T1`, `T2`, `T3`, `T4`, `T5`\>(`values`): [`CancellablePromise`](../wiki/CancellablePromise)<[`T1`, `T2`, `T3`, `T4`, `T5`]\>

Analogous to `Promise.all`.

#### Type parameters

| Name |
| :------ |
| `T1` |
| `T2` |
| `T3` |
| `T4` |
| `T5` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `values` | readonly [`T1` \| `PromiseLike`<`T1`\>, `T2` \| `PromiseLike`<`T2`\>, `T3` \| `PromiseLike`<`T3`\>, `T4` \| `PromiseLike`<`T4`\>, `T5` \| `PromiseLike`<`T5`\>] | an array that may contain `CancellablePromise`s, promises, thenables, and resolved values |

#### Returns

[`CancellablePromise`](../wiki/CancellablePromise)<[`T1`, `T2`, `T3`, `T4`, `T5`]\>

a [[`CancellablePromise`]], which, if canceled, will cancel each
of the promises passed in to `CancellablePromise.all`.

#### Defined in

[typedoc/example/src/classes/CancellablePromise.ts:264](https://github.com/TypeStrong/typedoc/blob/1e0e38cf/example/src/classes/CancellablePromise.ts#L264)

▸ `Static` **all**<`T1`, `T2`, `T3`, `T4`\>(`values`): [`CancellablePromise`](../wiki/CancellablePromise)<[`T1`, `T2`, `T3`, `T4`]\>

Analogous to `Promise.all`.

#### Type parameters

| Name |
| :------ |
| `T1` |
| `T2` |
| `T3` |
| `T4` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `values` | readonly [`T1` \| `PromiseLike`<`T1`\>, `T2` \| `PromiseLike`<`T2`\>, `T3` \| `PromiseLike`<`T3`\>, `T4` \| `PromiseLike`<`T4`\>] | an array that may contain `CancellablePromise`s, promises, thenables, and resolved values |

#### Returns

[`CancellablePromise`](../wiki/CancellablePromise)<[`T1`, `T2`, `T3`, `T4`]\>

a [[`CancellablePromise`]], which, if canceled, will cancel each
of the promises passed in to `CancellablePromise.all`.

#### Defined in

[typedoc/example/src/classes/CancellablePromise.ts:274](https://github.com/TypeStrong/typedoc/blob/1e0e38cf/example/src/classes/CancellablePromise.ts#L274)

▸ `Static` **all**<`T1`, `T2`, `T3`\>(`values`): [`CancellablePromise`](../wiki/CancellablePromise)<[`T1`, `T2`, `T3`]\>

Analogous to `Promise.all`.

#### Type parameters

| Name |
| :------ |
| `T1` |
| `T2` |
| `T3` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `values` | readonly [`T1` \| `PromiseLike`<`T1`\>, `T2` \| `PromiseLike`<`T2`\>, `T3` \| `PromiseLike`<`T3`\>] | an array that may contain `CancellablePromise`s, promises, thenables, and resolved values |

#### Returns

[`CancellablePromise`](../wiki/CancellablePromise)<[`T1`, `T2`, `T3`]\>

a [[`CancellablePromise`]], which, if canceled, will cancel each
of the promises passed in to `CancellablePromise.all`.

#### Defined in

[typedoc/example/src/classes/CancellablePromise.ts:283](https://github.com/TypeStrong/typedoc/blob/1e0e38cf/example/src/classes/CancellablePromise.ts#L283)

▸ `Static` **all**<`T1`, `T2`\>(`values`): [`CancellablePromise`](../wiki/CancellablePromise)<[`T1`, `T2`]\>

Analogous to `Promise.all`.

#### Type parameters

| Name |
| :------ |
| `T1` |
| `T2` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `values` | readonly [`T1` \| `PromiseLike`<`T1`\>, `T2` \| `PromiseLike`<`T2`\>] | an array that may contain `CancellablePromise`s, promises, thenables, and resolved values |

#### Returns

[`CancellablePromise`](../wiki/CancellablePromise)<[`T1`, `T2`]\>

a [[`CancellablePromise`]], which, if canceled, will cancel each
of the promises passed in to `CancellablePromise.all`.

#### Defined in

[typedoc/example/src/classes/CancellablePromise.ts:291](https://github.com/TypeStrong/typedoc/blob/1e0e38cf/example/src/classes/CancellablePromise.ts#L291)

▸ `Static` **all**<`T`\>(`values`): [`CancellablePromise`](../wiki/CancellablePromise)<`T`[]\>

Analogous to `Promise.all`.

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `values` | readonly (`T` \| `PromiseLike`<`T`\>)[] | an array that may contain `CancellablePromise`s, promises, thenables, and resolved values |

#### Returns

[`CancellablePromise`](../wiki/CancellablePromise)<`T`[]\>

a [[`CancellablePromise`]], which, if canceled, will cancel each
of the promises passed in to `CancellablePromise.all`.

#### Defined in

[typedoc/example/src/classes/CancellablePromise.ts:295](https://github.com/TypeStrong/typedoc/blob/1e0e38cf/example/src/classes/CancellablePromise.ts#L295)

___

### allSettled

▸ `Static` **allSettled**<`T`\>(`values`): [`CancellablePromise`](../wiki/CancellablePromise)<{ -readonly [P in string \| number \| symbol]: PromiseSettledResult<T[P] extends PromiseLike<U\> ? U : T[P]\> }\>

Creates a `CancellablePromise` that is resolved with an array of results
when all of the provided `Promises` resolve or reject.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends readonly `unknown`[] \| readonly [`unknown`] |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `values` | `T` | An array of `Promises`. |

#### Returns

[`CancellablePromise`](../wiki/CancellablePromise)<{ -readonly [P in string \| number \| symbol]: PromiseSettledResult<T[P] extends PromiseLike<U\> ? U : T[P]\> }\>

A new `CancellablePromise`.

#### Defined in

[typedoc/example/src/classes/CancellablePromise.ts:321](https://github.com/TypeStrong/typedoc/blob/1e0e38cf/example/src/classes/CancellablePromise.ts#L321)

▸ `Static` **allSettled**<`T`\>(`values`): [`CancellablePromise`](../wiki/CancellablePromise)<`PromiseSettledResult`<`T` extends `PromiseLike`<`U`\> ? `U` : `T`\>[]\>

Creates a `CancellablePromise` that is resolved with an array of results
when all of the provided `Promise`s resolve or reject.

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `values` | `Iterable`<`T`\> | An array of `Promise`s. |

#### Returns

[`CancellablePromise`](../wiki/CancellablePromise)<`PromiseSettledResult`<`T` extends `PromiseLike`<`U`\> ? `U` : `T`\>[]\>

A new `CancellablePromise`. Canceling it cancels all of the input
promises.

#### Defined in

[typedoc/example/src/classes/CancellablePromise.ts:337](https://github.com/TypeStrong/typedoc/blob/1e0e38cf/example/src/classes/CancellablePromise.ts#L337)

___

### race

▸ `Static` **race**<`T`\>(`values`): [`CancellablePromise`](../wiki/CancellablePromise)<`Awaited`<`T`\>\>

Creates a `CancellablePromise` that is resolved or rejected when any of
the provided `Promises` are resolved or rejected.

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `values` | readonly `T`[] | An array of `Promises`. |

#### Returns

[`CancellablePromise`](../wiki/CancellablePromise)<`Awaited`<`T`\>\>

A new `CancellablePromise`. Canceling it cancels all of the input
promises.

#### Defined in

[typedoc/example/src/classes/CancellablePromise.ts:362](https://github.com/TypeStrong/typedoc/blob/1e0e38cf/example/src/classes/CancellablePromise.ts#L362)

___

### delay

▸ `Static` **delay**(`ms`): [`CancellablePromise`](../wiki/CancellablePromise)<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `ms` | `number` |

#### Returns

[`CancellablePromise`](../wiki/CancellablePromise)<`void`\>

a `CancellablePromise` that resolves after `ms` milliseconds.

#### Defined in

[typedoc/example/src/classes/CancellablePromise.ts:377](https://github.com/TypeStrong/typedoc/blob/1e0e38cf/example/src/classes/CancellablePromise.ts#L377)

___

### then

▸ **then**<`TResult1`, `TResult2`\>(`onFulfilled?`, `onRejected?`): [`CancellablePromise`](../wiki/CancellablePromise)<`TResult1` \| `TResult2`\>

Analogous to `Promise.then`.

`onFulfilled` on `onRejected` can return a value, a normal promise, or a
`CancellablePromise`. So you can make a chain a `CancellablePromise`s
like this:

```
const overallPromise = cancellableAsyncFunction1()
    .then(cancellableAsyncFunction2)
    .then(cancellableAsyncFunction3)
    .then(cancellableAsyncFunction4)
```

Then if you call `overallPromise.cancel`, `cancel` is called on all
`CancellablePromise`s in the chain! In practice, this means that
whichever async operation is in progress will be canceled.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `TResult1` | `T` |
| `TResult2` | `never` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `onFulfilled?` | ``null`` \| (`value`: `T`) => `TResult1` \| `PromiseLike`<`TResult1`\> |
| `onRejected?` | ``null`` \| (`reason`: `any`) => `TResult2` \| `PromiseLike`<`TResult2`\> |

#### Returns

[`CancellablePromise`](../wiki/CancellablePromise)<`TResult1` \| `TResult2`\>

a new CancellablePromise

#### Defined in

[typedoc/example/src/classes/CancellablePromise.ts:95](https://github.com/TypeStrong/typedoc/blob/1e0e38cf/example/src/classes/CancellablePromise.ts#L95)

___

### catch

▸ **catch**<`TResult`\>(`onRejected?`): [`CancellablePromise`](../wiki/CancellablePromise)<`T` \| `TResult`\>

Analogous to `Promise.catch`.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `TResult` | `never` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `onRejected?` | ``null`` \| (`reason`: `any`) => `TResult` \| `PromiseLike`<`TResult`\> |

#### Returns

[`CancellablePromise`](../wiki/CancellablePromise)<`T` \| `TResult`\>

#### Defined in

[typedoc/example/src/classes/CancellablePromise.ts:146](https://github.com/TypeStrong/typedoc/blob/1e0e38cf/example/src/classes/CancellablePromise.ts#L146)

___

### finally

▸ **finally**(`onFinally?`): [`CancellablePromise`](../wiki/CancellablePromise)<`T`\>

Attaches a callback that is invoked when the Promise is settled
(fulfilled or rejected). The resolved value cannot be modified from the
callback.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `onFinally?` | ``null`` \| () => `void` | The callback to execute when the Promise is settled (fulfilled or rejected). |

#### Returns

[`CancellablePromise`](../wiki/CancellablePromise)<`T`\>

A Promise for the completion of the callback.

#### Defined in

[typedoc/example/src/classes/CancellablePromise.ts:163](https://github.com/TypeStrong/typedoc/blob/1e0e38cf/example/src/classes/CancellablePromise.ts#L163)

## Constructors

### constructor

• **new CancellablePromise**<`T`\>(`promise`, `cancel`)

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `promise` | `PromiseLike`<`T`\> | a normal promise or thenable |
| `cancel` | (`reason?`: `string`) => `void` | a function that cancels `promise`. **Calling `cancel` after `promise` has resolved must be a no-op.** |

#### Defined in

[typedoc/example/src/classes/CancellablePromise.ts:70](https://github.com/TypeStrong/typedoc/blob/1e0e38cf/example/src/classes/CancellablePromise.ts#L70)

## Properties

### promise

• `Protected` `Readonly` **promise**: `Promise`<`T`\>

As a consumer of the library, you shouldn't ever need to access
`CancellablePromise.promise` directly.

If you are subclassing `CancellablePromise` for some reason, you
can access this property.

#### Defined in

[typedoc/example/src/classes/CancellablePromise.ts:54](https://github.com/TypeStrong/typedoc/blob/1e0e38cf/example/src/classes/CancellablePromise.ts#L54)

___

### cancel

• `Readonly` **cancel**: (`reason?`: `string`) => `void`

#### Type declaration

▸ (`reason?`): `void`

Cancel the `CancellablePromise`.

##### Parameters

| Name | Type |
| :------ | :------ |
| `reason?` | `string` |

##### Returns

`void`

#### Defined in

[typedoc/example/src/classes/CancellablePromise.ts:63](https://github.com/TypeStrong/typedoc/blob/1e0e38cf/example/src/classes/CancellablePromise.ts#L63)
