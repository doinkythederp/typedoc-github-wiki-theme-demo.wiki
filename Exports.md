# typedoc-example

## Table of contents

### Collection Functions

- [lodashSortBy](../wiki/Exports#lodashsortby)

### Other Functions

- [sqrt](../wiki/Exports#sqrt)
- [sqrtArrowFunction](../wiki/Exports#sqrtarrowfunction)
- [concat](../wiki/Exports#concat)
- [makeHttpCallA](../wiki/Exports#makehttpcalla)
- [makeHttpCallB](../wiki/Exports#makehttpcallb)
- [overloadedFunction](../wiki/Exports#overloadedfunction)
- [anInternalFunction](../wiki/Exports#aninternalfunction)
- [CardA](../wiki/Exports#carda)
- [CardB](../wiki/Exports#cardb)
- [EasyFormDialog](../wiki/Exports#easyformdialog)
- [markdownShowcase](../wiki/Exports#markdownshowcase)
- [syntaxHighlightingShowcase](../wiki/Exports#syntaxhighlightingshowcase)

### Classes

- [CancellablePromise](../wiki/CancellablePromise)
- [Customer](../wiki/Customer)
- [DeliveryCustomer](../wiki/DeliveryCustomer)
- [StringArray](../wiki/StringArray)

### Enumerations

- [SimpleEnum](../wiki/SimpleEnum)
- [CrazyEnum](../wiki/CrazyEnum)
- [EnumLikeObject](../wiki/EnumLikeObject)

### Interfaces

- [MakeHttpCallAOptions](../wiki/MakeHttpCallAOptions)
- [CardAProps](../wiki/CardAProps)
- [EasyFormDialogProps](../wiki/EasyFormDialogProps)
- [User](../wiki/User)
- [AdminUser](../wiki/AdminUser)

### Type aliases

- [SimpleTypeAlias](../wiki/Exports#simpletypealias)
- [ComplexGenericTypeAlias](../wiki/Exports#complexgenerictypealias)

### Variables

- [PI](../wiki/Exports#pi)
- [STRING\_CONSTANT](../wiki/Exports#string_constant)
- [ObjectConstant](../wiki/Exports#objectconstant)
- [E](../wiki/Exports#e)

## Collection Functions

### lodashSortBy

▸ **lodashSortBy**<`T`\>(`collection`, ...`iteratees`): `T`[]

Creates an array of elements, sorted in ascending order by the results of
running each element in a collection through each iteratee. This method
performs a stable sort, that is, it preserves the original sort order of
equal elements. The iteratees are invoked with one argument: (value).

**`example`**

var users = [
  { 'user': 'fred',   'age': 48 },
  { 'user': 'barney', 'age': 36 },
  { 'user': 'fred',   'age': 42 },
  { 'user': 'barney', 'age': 34 }
];

_.sortBy(users, function(o) { return o.user; });
// => objects for [['barney', 36], ['barney', 34], ['fred', 48], ['fred', 42]]

_.sortBy(users, ['user', 'age']);
// => objects for [['barney', 34], ['barney', 36], ['fred', 42], ['fred', 48]]

_.sortBy(users, 'user', function(o) {
  return Math.floor(o.age / 10);
});
// => objects for [['barney', 36], ['barney', 34], ['fred', 48], ['fred', 42]]

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `collection` | `undefined` \| ``null`` \| `List`<`T`\> | The collection to iterate over. |
| `...iteratees` | `Many`<`ListIteratee`<`T`\>\>[] | - |

#### Returns

`T`[]

Returns the new sorted array.

#### Defined in

node_modules/.pnpm/@types+lodash@4.14.178/node_modules/@types/lodash/common/collection.d.ts:1900

▸ **lodashSortBy**<`T`\>(`collection`, ...`iteratees`): `T`[keyof `T`][]

**`see`** _.sortBy

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends `object` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `collection` | `undefined` \| ``null`` \| `T` |
| `...iteratees` | `Many`<`ObjectIteratee`<`T`\>\>[] |

#### Returns

`T`[keyof `T`][]

#### Defined in

node_modules/.pnpm/@types+lodash@4.14.178/node_modules/@types/lodash/common/collection.d.ts:1904

___

## Other Functions

### sqrt

▸ **sqrt**(`x`): `number`

Calculates the square root of a number.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `x` | `number` | the number to calculate the root of. |

#### Returns

`number`

the square root if `x` is non-negative or `NaN` if `x` is negative.

#### Defined in

[typedoc/example/src/functions.ts:7](https://github.com/TypeStrong/typedoc/blob/1e0e38cf/example/src/functions.ts#L7)

___

### sqrtArrowFunction

▸ **sqrtArrowFunction**(`x`): `number`

Calculates the square root of a number.

`sqrtArrowFunction` is defined using a variable declaration:

```
export const sqrtArrowFunction = (x: number): number => Math.sqrt(x);
```

TypeDoc is smart and documents `sqrtArrowFunction` as a function rather than a variable.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `x` | `number` | the number do calculate the root of. |

#### Returns

`number`

the square root if `x` is non-negative or `NaN` if `x` is negative.

#### Defined in

[typedoc/example/src/functions.ts:25](https://github.com/TypeStrong/typedoc/blob/1e0e38cf/example/src/functions.ts#L25)

___

### concat

▸ **concat**<`T`\>(`array1`, `array2`): `T`[]

A simple generic function that concatenates two arrays.

Use [`@typeParam <param
name>`](https://typedoc.org/guides/doccomments/#%40typeparam-%3Cparam-name%3E-or-%40template-%3Cparam-name%3E)
to document generic type parameters, e.g.

```text
@typeParam T the element type of the arrays
```

#### Type parameters

| Name | Description |
| :------ | :------ |
| `T` | the element type of the arrays |

#### Parameters

| Name | Type |
| :------ | :------ |
| `array1` | `T`[] |
| `array2` | `T`[] |

#### Returns

`T`[]

#### Defined in

[typedoc/example/src/functions.ts:40](https://github.com/TypeStrong/typedoc/blob/1e0e38cf/example/src/functions.ts#L40)

___

### makeHttpCallA

▸ **makeHttpCallA**(`options`): `Promise`<`Response`\>

A function that takes in an options object that is defined as a separate
interface and makes an HTTP call.

**Make sure to export the options type when using this pattern.** Otherwise,
TypeDoc will not document the options.

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | [`MakeHttpCallAOptions`](../wiki/MakeHttpCallAOptions) |

#### Returns

`Promise`<`Response`\>

#### Defined in

[typedoc/example/src/functions.ts:66](https://github.com/TypeStrong/typedoc/blob/1e0e38cf/example/src/functions.ts#L66)

___

### makeHttpCallB

▸ **makeHttpCallB**(`options`): `Promise`<`Response`\>

A function that takes in an options object and makes an HTTP call.

The options type is written directly in the function definition.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `options` | `Object` | - |
| `options.url` | `string` | - |
| `options.method` | `string` | e.g. GET, POST, PUT, DELETE |
| `options.headers` | `Record`<`string`, `string`\> | e.g. `{ 'Authorization': 'Bearer <access token>' }` |
| `options.body` | `string` \| `Blob` \| `FormData` | - |
| `options.mode` | ``"cors"`` \| ``"no-cors"`` \| ``"same-origin"`` | - |

#### Returns

`Promise`<`Response`\>

#### Defined in

[typedoc/example/src/functions.ts:79](https://github.com/TypeStrong/typedoc/blob/1e0e38cf/example/src/functions.ts#L79)

___

### overloadedFunction

▸ **overloadedFunction**(`a`, `b`): `string`

Stringifies and concatenates two numbers into a single string.

The documentation site allows you to toggle between the different overloads
of a function. The implementation signature of the overloaded function is not
included in the documentation.

#### Parameters

| Name | Type |
| :------ | :------ |
| `a` | `number` |
| `b` | `number` |

#### Returns

`string`

#### Defined in

[typedoc/example/src/functions.ts:103](https://github.com/TypeStrong/typedoc/blob/1e0e38cf/example/src/functions.ts#L103)

▸ **overloadedFunction**(`a`, `b`): `string`

Concatenates two strings.

The documentation site allows you to toggle between the different overloads
of a function. The implementation signature of the overloaded function is not
included in the documentation.

#### Parameters

| Name | Type |
| :------ | :------ |
| `a` | `string` |
| `b` | `string` |

#### Returns

`string`

#### Defined in

[typedoc/example/src/functions.ts:112](https://github.com/TypeStrong/typedoc/blob/1e0e38cf/example/src/functions.ts#L112)

___

### anInternalFunction

▸ **anInternalFunction**(): `void`

**`internal`**

Use `@internal` to indicate that something is for internal use. If the
`--excludeInternal` option is passed, TypeDoc will not document the given
code.

#### Returns

`void`

#### Defined in

[typedoc/example/src/internals.ts:8](https://github.com/TypeStrong/typedoc/blob/1e0e38cf/example/src/internals.ts#L8)

___

### CardA

▸ **CardA**(`__namedParameters`): `ReactElement`

Renders a card around some content.

```tsx
<CardA variant="secondary">
    <h5>My Title</h5>
    <p>My content</p>
</CardA>
```

The props type is defined as a separate interface **which must be exported!**

```
export interface CardAProps {
    // ...
}

export function CardA({
    children,
    variant = "primary",
}: PropsWithChildren<CardAProps>): ReactElement {
    // ...
}
```

This is our recommended way to define React components as it makes your code
more readable. The minor drawback is you must click the `CardAProps` link to
see the component's props.

#### Parameters

| Name | Type |
| :------ | :------ |
| `__namedParameters` | `PropsWithChildren`<[`CardAProps`](../wiki/CardAProps)\> |

#### Returns

`ReactElement`

#### Defined in

[typedoc/example/src/reactComponents.tsx:40](https://github.com/TypeStrong/typedoc/blob/1e0e38cf/example/src/reactComponents.tsx#L40)

___

### CardB

▸ **CardB**(`__namedParameters`): `ReactElement`

Renders a card around some content.

```tsx
<CardB variant="secondary">
    <h5>My Title</h5>
    <p>My content</p>
</CardB>
```

The props type is written directly in the function definition:

```
export function CardB({
    children,
    variant = "primary",
}: PropsWithChildren<{
    variant: "primary" | "secondary" | "success" | "danger" | "light" | "dark";
}>): ReactElement {
    // ...
}
```

This can make the TypeDoc documentation a bit cleaner for very simple components,
but it makes your code less readable.

#### Parameters

| Name | Type |
| :------ | :------ |
| `__namedParameters` | `PropsWithChildren`<{ `variant`: ``"primary"`` \| ``"secondary"`` \| ``"success"`` \| ``"danger"`` \| ``"light"`` \| ``"dark"``  }\> |

#### Returns

`ReactElement`

#### Defined in

[typedoc/example/src/reactComponents.tsx:70](https://github.com/TypeStrong/typedoc/blob/1e0e38cf/example/src/reactComponents.tsx#L70)

___

### EasyFormDialog

▸ **EasyFormDialog**(`props`): `ReactElement`

An example of a complex React component.

A wrapper around `ActionDialog` that removes a lot of the boilerplate needed
for dialogs that contain a form.

```tsx
interface ExampleProps {
    onSuccess(responseData: number): Promise<void>
    onClose(): void
}

export function Example({
    onSuccess,
    onClose,
}: ExampleProps): ReactElement {
    const { onChildValidChange, allFieldsValid } = useFieldValidity()
    const [showValidation, setShowValidation] = useState(false)
    const vProps = { showValidation, onValidChange: onChildValidChange }

    const [myNumber, setMyNumber] = useState('')

    async function submit() {
        await api.product.performOperation()

        return {
            responseData: parseInt(myNumber),
        }
    }

    return (
        <EasyFormDialog
            title="Enter a Number"
            submitButtonText="Submit"
            formIsValid={allFieldsValid}
            showValidation={showValidation}
            onShowValidationChange={setShowValidation}
            onSubmit={submit}
            onSuccess={onSuccess}
            onClose={onClose}
        >
            <FormGroup label="My number">
                {(id) => (
                    <ValidatedInput
                        id={id}
                        name="myNumber"
                        validators={[Validators.required(), Validators.integer()]}
                        value={myNumber}
                        onChange={setMyNumber}
                        {...vProps}
                    />
                )}
            </FormGroup>
        </EasyFormDialog>
    )
}
```

#### Parameters

| Name | Type |
| :------ | :------ |
| `props` | `PropsWithChildren`<[`EasyFormDialogProps`](../wiki/EasyFormDialogProps)\> |

#### Returns

`ReactElement`

#### Defined in

[typedoc/example/src/reactComponents.tsx:249](https://github.com/TypeStrong/typedoc/blob/1e0e38cf/example/src/reactComponents.tsx#L249)

___

### markdownShowcase

▸ **markdownShowcase**(): `void`

# Markdown Showcase

All comments are parsed as **Markdown**. TypeDoc uses the
[Marked](https://github.com/markedjs/marked) markdown parser to _convert
comments to HTML_.

## Symbol References

You can link to other classes, members or functions using double square
brackets or an inline link tag. See the [TypeDoc
documentation](https://typedoc.org/guides/doccomments/#symbol-references) for
details.

## Code in Doc Comments

Some inline code: `npm install --save-dev typedoc`

A TypeScript code block:

```
// A fabulous variable
const x: number | string = 12
```

See [[`syntaxHighlightingShowcase`]] for more code blocks.

## A List

- 🥚 ~~Eggs~~
- 🍞 Bread
- 🧀 Swiss cheese

## A Table

| Package | Version |
| ------- | ------- |
| lodash  | 4.17.21 |
| react   | 17.0.2  |
| typedoc | 0.22.4  |

A Random Shakespeare Quote
--------------------------

> Rebellious subjects, enemies to peace, Profaners of this neighbour-stained
> steel,-- Will they not hear? What, ho! you men, you beasts, That quench the
> fire of your pernicious rage With purple fountains issuing from your veins

## An Image

<img src="../wiki/media/typescript-logo.svg" width="120" />

This requires the [media option](https://typedoc.org/guides/options/#media)
to be set.

#### Returns

`void`

#### Defined in

[typedoc/example/src/showcase.ts:56](https://github.com/TypeStrong/typedoc/blob/1e0e38cf/example/src/showcase.ts#L56)

___

### syntaxHighlightingShowcase

▸ **syntaxHighlightingShowcase**(): `void`

TypeDoc supports code blocks in Markdown and uses
[Shiki](https://shiki.matsu.io/) to provide syntax highlighting.

If no language is specified, the code block is assumed to be TypeScript:

```
// A fabulous variable
const x: number | string = 12
```

You can specify the language at the start of your code block like this:

 ```text
 ```rust
 ```

Use the `tsx` language to get JSX support:

```tsx
function BasicComponent(): ReactElement {
    return <div>Test</div>
}
```

You might want to write code in the language your backend uses. Here's some
Python:

```python
for i in range(30):
    print(i + 1)
```

And some CSS:

```css
.card {
    background-color: white;
    padding: 1rem;
    border: 1px solid lightgray;
}
```

If you don't want syntax highlighting, use the `text` language:

```text
package.json
src/
    index.ts
    __tests__/
        index.test.ts
```

[**View the full list of supported
languages.**](https://github.com/shikijs/shiki/blob/main/docs/languages.md#all-languages)
You can also get this list by running `typedoc --help`.

#### Returns

`void`

#### Defined in

[typedoc/example/src/showcase.ts:117](https://github.com/TypeStrong/typedoc/blob/1e0e38cf/example/src/showcase.ts#L117)

## Type aliases

### SimpleTypeAlias

Ƭ **SimpleTypeAlias**: `string` \| `number` \| `boolean`

A simple type alias defined using the `type` keyword.

#### Defined in

[typedoc/example/src/types.ts:2](https://github.com/TypeStrong/typedoc/blob/1e0e38cf/example/src/types.ts#L2)

___

### ComplexGenericTypeAlias

Ƭ **ComplexGenericTypeAlias**<`T`\>: `T` \| `T`[] \| `Promise`<`T`\> \| `Promise`<`T`[]\> \| `Record`<`string`, `Promise`<`T`\>\>

A complex generic type.

#### Type parameters

| Name |
| :------ |
| `T` |

#### Defined in

[typedoc/example/src/types.ts:5](https://github.com/TypeStrong/typedoc/blob/1e0e38cf/example/src/types.ts#L5)

## Variables

### PI

• `Const` **PI**: ``3.14159265359``

A simple numeric constant.

#### Defined in

[typedoc/example/src/variables.ts:2](https://github.com/TypeStrong/typedoc/blob/1e0e38cf/example/src/variables.ts#L2)

___

### STRING\_CONSTANT

• `Const` **STRING\_CONSTANT**: ``"FOOBAR"``

A simple string constant.

#### Defined in

[typedoc/example/src/variables.ts:5](https://github.com/TypeStrong/typedoc/blob/1e0e38cf/example/src/variables.ts#L5)

___

### ObjectConstant

• `Const` **ObjectConstant**: `Object`

An plain JavaScript object using `as const`.

#### Type declaration

| Name | Type |
| :------ | :------ |
| `library` | ``"typedoc"`` |
| `version` | ``"1.2.3"`` |
| `githubStars` | ``1000000`` |

#### Defined in

[typedoc/example/src/variables.ts:8](https://github.com/TypeStrong/typedoc/blob/1e0e38cf/example/src/variables.ts#L8)

___

### E

• **E**: `number` = `2.718281828459045235`

An exported variable defined with `let`.

This pattern should generally be avoided because the variable can be reassigned.

#### Defined in

[typedoc/example/src/variables.ts:22](https://github.com/TypeStrong/typedoc/blob/1e0e38cf/example/src/variables.ts#L22)
