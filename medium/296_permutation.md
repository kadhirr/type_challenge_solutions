# Problem

https://github.com/type-challenges/type-challenges/blob/main/questions/00296-medium-permutation/README.md


Probably the best explaination that I saw
https://github.com/type-challenges/type-challenges/issues/614

Learnt a lot about Set Theory and TS from this problem actually


# Solution

```ts


type Permutation<T,K=T> =  [T] extends [never]
      ? []
      : K extends K
        ? [K, ...Permutation<Exclude<T, K>>]
        : never


```