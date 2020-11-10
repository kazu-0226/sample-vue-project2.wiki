### Component template should contain exactly one root element. If you are using v-if on multiple elements, use v-else-if to chain them instead.
`Component template should contain exactly one root element. If you are using v-if on multiple elements, use v-else-if to chain them instead.`
### 原因
コンポーネントテンプレートには、ルートエレメントを1つだけ含める必要があります。
###　対処
<template>タグの中のルートエレメントは1つだけにする必要がある。
```
<template>
    <p>いいね{{ number }}</p>
    <button @click="increment">+1</button>
</template>
```

```
<div>
   <p>いいね{{ number }}</p>
   <button @click="increment">+1</button>
</div>
```

***


