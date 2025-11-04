The mid-level API is built as a pipeline intended to mirror a data transformation pipeline such as the ones in tidyr and pandas/polars.

This description is a little bit "PL-ish" as the mid-level API is basically constructed as a lifted, continuation-passing transformation of the low-level API.

It is built on the following types:

- `Mark<T> := (d: T) => GoFishNode`
- `Operator<T, U> := (cont: Mark<U>) => Mark<T>`

The data flow is basically `data -> op1 -> op2 -> ... -> opn -> mark` which we represent as `chart(data).flow(op1, op2, ..., opn).mark(mark)` where the types are
- `data: T_in`
- `op1: Operator<T_in, T_1>`
- `op2: Operator<T_1, T_2>`
- ...
- `opn: Operator<T_n-1, T_n>`
- `mark: Mark<T_n>`

At first it may seem a bit weird. Why are `U` and `T` reversed in `Operator`? Well it's because of the _continuation_. (The continuation passing style makes me think there could be a monad here, but monads can be very restrictive and my PL-brain is atrophied, so I'll ignore that for now. Some more info: https://stackoverflow.com/a/6974256)

If we write out the operator type more explicitly, we get: `Operator<T, U> := (cont: Mark<U>) => Mark<T> === (cont: (d: U) => GoFishNode) => (d: T) => GoFishNode`

If we reverse the order of the arguments so that it's `(d: T) => (cont: (d: U) => GoFishNode) => GoFishNode`, then this basically says if you give me a `T` and a way to produce a `GoFishNode` given a `U`, then I can give you a `GoFishNode`! So everything is written in a continuation passing style where the return type is `GoFishNode`.

Here are two simplified examples of instances of `Mark` and `Operator`.

**Mark**

`rect: Mark<T[]>`

```ts
rect(opts) := (data: T[]) => Rect(elaborateOpts(opts, data))
```

**Operator**

`spread: Operator<T[], T[]>`

```ts
spread(field, opts) := (mark: Mark<T[]>) => (data: T[]) => Spread(For(groupBy(data, field), mark)
```


There's another way to create an `Operator`, which is to [lift](https://stackoverflow.com/a/2395956) a normal function. This is what `derive` does.

`derive: (fn: (d: T) => U) => Operator<T, U>`

The implementation of `derive` can be derived (hah) by following the types:

```ts
derive(fn: (d: T) => U) := (mark: (d: U) => GoFishNode) => (d: T) => mark(fn(d))
```

This is basically how the system actually works (with the exception of passing keys/ids around to keep track of things... that part isn't totally figured out yet, but is slowly taking shape!)

**Creating an operator from a relation**

There is probably a systematic way to lift a standard relation to an operator.

For example, `Spread: (children: GoFishNode[]) => GoFish` and `spread(field): Operator<T[], T[]>`

It works as follows:

`spread(field) := (mark: Mark<T[]>) => (data: T[]) => Spread(For(groupBy(data, field), (d) => mark(d)))`

or equivalently

`spread(field) := (mark: Mark<T[]>) => (data: T[]) => Spread(For(groupBy(data, field), mark))`

So in general we have

`lift: (rel: (children: GoFishNode[]) => GoFish) => Operator<T[], T[]>`

where

`lift(rel) := (mark: Mark<T[]>) => (data: T[]) => rel(For(groupBy(data, field), mark))`