# Interface: MakeHttpCallAOptions

The options type for [[`makeHttpCallA`]].

## Table of contents

### Properties

- [url](../wiki/MakeHttpCallAOptions#url)
- [method](../wiki/MakeHttpCallAOptions#method)
- [headers](../wiki/MakeHttpCallAOptions#headers)
- [body](../wiki/MakeHttpCallAOptions#body)
- [mode](../wiki/MakeHttpCallAOptions#mode)

## Properties

### url

• **url**: `string`

#### Defined in

[typedoc/example/src/functions.ts:48](https://github.com/TypeStrong/typedoc/blob/1e0e38cf/example/src/functions.ts#L48)

___

### method

• **method**: `string`

e.g. GET, POST, PUT, DELETE

#### Defined in

[typedoc/example/src/functions.ts:51](https://github.com/TypeStrong/typedoc/blob/1e0e38cf/example/src/functions.ts#L51)

___

### headers

• **headers**: `Record`<`string`, `string`\>

e.g. `{ 'Authorization': 'Bearer <access token>' }`

#### Defined in

[typedoc/example/src/functions.ts:54](https://github.com/TypeStrong/typedoc/blob/1e0e38cf/example/src/functions.ts#L54)

___

### body

• **body**: `string` \| `Blob` \| `FormData`

#### Defined in

[typedoc/example/src/functions.ts:55](https://github.com/TypeStrong/typedoc/blob/1e0e38cf/example/src/functions.ts#L55)

___

### mode

• **mode**: ``"cors"`` \| ``"no-cors"`` \| ``"same-origin"``

#### Defined in

[typedoc/example/src/functions.ts:56](https://github.com/TypeStrong/typedoc/blob/1e0e38cf/example/src/functions.ts#L56)
