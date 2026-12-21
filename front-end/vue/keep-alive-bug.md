---
description: vue3 KeepAlive 组件缓存失效 bug 分析，可手动声明name选项，也可外包视图组件以统一声明name选项
head:
  - - meta
    - name: keywords
      content: KeepAlive,缓存失效,include,name,推导
created: '2024-09-27'
badge: 'BUG'
---

# vue3 KeepAlive 组件缓存失效 bug 分析

vue3 组合式 API 风格中，使用 setup 语法糖创建的组件出现缓存失效的 bug

## 分析

路由设置了 name 属性，KeepAlive 组件中设置了排除项（exclude），核验无误，但排除失效了

经网络方案搜寻，根源在于 KeepAlive 组件的 include/exclude 指的并不是路由名称，而是组件名称

> 官网说明
>
> [keep-alive](https://cn.vuejs.org/guide/built-ins/keep-alive.html#include-exclude)
>
> [组件 name 选项](https://cn.vuejs.org/api/options-misc.html#name)

::: tip
在 3.2.34 或以上的版本中，使用 setup 语法糖的单文件组件会自动根据文件名生成对应的 [name](https://cn.vuejs.org/api/options-misc.html#name) 选项，无需再手动声明。
:::

使用 vue devtools 调试可以很清楚的看到哪些组件被缓存了：

![keepalive-bug](./assets/keep-alive-1.jpg)

以排除的“Home”组件为例，路由及对应文件如下：

```js{4}
{
  path: 'home',
  component: () => import('@/views/Dashboard/Home/index.vue'),
  name: 'Home'
}
```

`KeepAlive` 组件中缓存的组件 name 是 `Index`

::: tip
有些脚手架下，index.vue的name推导会取上级文件夹名。

- `@/views/Dashboard/Home/index.vue`: Home
- `@/views/release-history/index.vue`: ReleaseHistory
:::

## 解决方案

> 参考
>
> [vue keep-alive](https://cn.vuejs.org/guide/built-ins/keep-alive.html)
>
> [vue3 中使用 keepAlive 缓存路由组件不生效的情况记录](https://blog.csdn.net/weixin_40451732/article/details/139744930)
>
> [vue3 中使用 keepAlive 缓存路由组件不生效的问题解决](https://www.cnblogs.com/suducn/p/18331108)

不要相信组件名称自动推导机制

### 1. 唯一命名单文件组件

单文件组件命名时就考虑其唯一性

```text
src/xxx/index.vue -> src/xxx/xxxIndex.vue
src/xxx/list.vue -> src/xxx/xxxList.vue
src/yyy/index.vue -> src/xxx/yyyIndex.vue
src/yyy/list.vue -> src/xxx/yyyList.vue
```

有人愿意为此更改代码规范吗？🤣

### 2. 设置组件 name 选项

#### • vue2 & vue3 非 setup 语法糖

显示声明 `name` 选项即可

```js
export default {
  name: 'Home',
  // ...
}
```

#### • vue3 setup 语法糖

既然 vue 3.2.34 及以上的版本中 setup 语法糖创建的单文件组件会自动生成的 name 选项

如果单文件组件命名无法保证其唯一性

要么，手动附加一个 script 声明 name 选项

或者，使用宏[defineOptions](https://cn.vuejs.org/api/sfc-script-setup.html#defineoptions)在组件内声明 name 选项

::: code-group

```vue [组件内声明]
<script setup>
defineOptions({ name: 'Home' })
</script>
<template>
  <!-- ... -->
</template>
```

```vue [附加script声明]
<script>
export default { name: 'Home' }
</script>
<script setup>
// ...
</script>
<template>
  <!-- ... -->
</template>
```

:::

script 的 lang 属性如有需保持一致

#### • jsx/tsx

可使用 [defineComponent](https://cn.vuejs.org/api/general.html#definecomponent)，例如：

::: code-group

```jsx [函数语法]
import { ref } from 'vue'

export default defineComponent(
  props => {
    const count = ref(0)
    const handleAdd = () => count.value++

    return () => (
      <div>
        <p>count: {count.value}</p>
        <button onClick={handleAdd}>Add</button>
      </div>
    )
  },
  { name: 'TestJsxComp' }
)
```

```jsx [选项式语法]
import { ref } from 'vue'

export default defineComponent({
  name: 'TestJsxComp',
  setup() {
    const count = ref(0)
    const handleAdd = () => count.value++

    return () => (
      <div>
        <p>count: {count.value}</p>
        <button onClick={handleAdd}>Add</button>
      </div>
    )
  },
})
```

:::

#### 借助社区插件

借助社区插件拓展 `<script setup>` 语法糖，实现 name 选项的快速声明。例如：`<script setup name="Home">`

- [vite-plugin-vue-setup-extend](https://github.com/vbenjs/vite-plugin-vue-setup-extend)
- [unplugin-vue-setup-extend-plus](https://github.com/chenxch/unplugin-vue-setup-extend-plus)

> vue@3.3+ 的话，建议还是使用 `defineOptions`，也就是一行代码

### 3. 外包一层组件声明 name 选项

在 Component 组件中渲染包裹后的组件

```vue
<script setup>
import { h, computed } from 'vue'

const excludeKeepAlive = computed(() => /* ... */)

function formatComponentInstance(comp, route) {
  if (!route.name || !excludeKeepAlive.value.includes(route.name)) return comp
  return {
    name: route.name,
    render() {
      return h(comp)
    }
  }
}
</script>

<template>
  <router-view>
    <template #default="{ Component, route }">
      <keep-alive :exclude="excludeKeepAlive">
        <component :is="formatComponentInstance(Component, route)" :key="route.fullPath" />
      </keep-alive>
    </template>
  </router-view>
</template>
```

### 4. 更改缓存管理策略

如果根源在于 `include/exclude` 与页面名称不匹配，有没有可能更新缓存管理策略，避免手动指定名称呢？

例如，在路由中增加 meta 信息指定是否需要缓存，再在 RouterView 中自动排除。

::: code-group

```js{10,21} [@/router/index.js]
import Layout from '@/layout'

/**
 * redirect: noRedirect           if set noRedirect will no redirect in the breadcrumb
 * name:'router-name'             the name is used by <keep-alive> (must set!!!)
 * meta : {
    title: 'title'               the name show in sidebar and breadcrumb (recommend set)
    breadcrumb: false            if set false, the item will hidden in breadcrumb(default is true)
    activeMenu: '/example/list'  if set path, the sidebar will highlight the path you set. 'parent-2': 高亮上两级路由
    noCache: true                该页面不进入 <KeepAlive> 缓存（仅对 Layout 下的页面生效）
  }
 */
const routes = [
  {
    path: '/redirect',
    component: Layout,
    children: [
      {
        path: '/redirect/:path(.*)',
        component: () => import('@/views/redirect/index'),
        meta: { noCache: true },
      },
    ],
  },
  { path: '/login', component: () => import('@/views/login/index') },
  { path: '/404', component: () => import('@/views/404') },
  // ...
  { path: '/:pathMatch(.*)*', redirect: '/404' }
]
```

```vue{3-10,14-33} [@/layout/components/AppMain.vue]
<template>
  <section class="app-main">
    <router-view v-slot="{ Component, route }">
      <KeepAlive :max="30" :exclude="noCachePageName">
        <component
          :is="route.meta.noCache ? NoCachePage : Component"
          v-bind="route.meta.noCache ? { component: Component } : null"
        />
      </KeepAlive>
    </router-view>
  </section>
</template>
<script setup>
import { cloneVNode, defineComponent } from 'vue'

/**
 * <KeepAlive> 的 exclude 只能按组件名匹配，
 * 因此不缓存的页面（路由 meta.noCache）外包一层统一命名的包装组件，再整体排除。
 * 包装组件不产生额外 DOM，路由 props 仍透传给原页面组件。
 *
 * 注意：此处不能用 v-if / v-else 分支渲染，编译器会给分支自动添加 key，
 * 导致所有普通页面共用同一个 <KeepAlive> 缓存键而互相串用。
 */
const noCachePageName = 'NoCachePage'
const NoCachePage = defineComponent({
  name: noCachePageName,
  props: {
    component: { type: Object, required: true },
  },
  render() {
    return cloneVNode(this.component)
  },
})
</script>
```

:::

自动缓存页面，而非手动设置页面名称并保证与实际一致

### 小结

第一种方案最简单，但对组件命名有要求。

第二种方案更标准，需要一一声明好组件 name 选项。

第三种方法统一外包一层，根据路由名称声明包裹组件 name 选项。

第四种简练而优雅，但需考虑缓存管理方案是否支持

::: details 个人推荐

个人推荐第四种

不支持的话再考虑使用第二种方法，且组件名称与路由名称保持一致，这样有利于进行**动态**缓存管理

固定 KeepAlive 的 include 列表是比较繁琐且易出错的，在全局路由守卫中可以很方便的进行动态收集：

```js
// 全局路由拦截
router.afterEach((to) => {
  // 当进入一个新页面时，把它的名字加入缓存池
  if (to.meta.keepAlive) {
    useCacheStore().addCachedView(to.name)
    // 👆 注意这里！我们能最轻易拿到的标识，是路由对象的 to.name
  }
})
```

如果组件名称与路由名称不一致，那么动态收集时需要再去查找组件名称。要么将组件名存储在路由meta信息中，要么维护一套映射关系。

:::

## 其他

Vue3 中缓存失效还有一种场景，那就是项目中使用了嵌套/多级路由，详见文章 [Vue 进阶：破解嵌套路由 KeepAlive 缓存失效的架构级指南](./keep-alive-nested-routes)
