# Link

https://github.com/type-challenges/type-challenges/blob/main/questions/00191-medium-append-argument/README.md

# Solution

This does not throw err if Fn is not a function.
```ts

type AppendArgument<Fn, A> = Fn extends (...args: infer Args) => infer Res ? (...args: [...Args, A]) => Res : never;


```

So, modified it to this

```ts
type AppendArgument<Fn extends (...args: any[]) => any, A> = Fn extends (...args: infer Args) => infer Res ? (...args: [...Args, A]) => Res : never;
```

Another solution that I came across which was pretty neat.

```ts

type AppendArgument<Fn extends (...args: any[]) => any, A> = (...args: [...Parameters<Fn>, A]) => ReturnType<Fn>
```