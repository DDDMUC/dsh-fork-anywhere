# Changelog

## 0.6.5

### 修：按增量索引处理大会话

- 复用事件序号索引，避免每次渲染重新扫描整条会话列表。
- 保持分叉、批量标题更新与压缩检查点的原有语义。

## 0.6.4

### 修：同一页面里被启动两次会撞注册

控制台里一次能刷出四条 `already has an entry for key ...`，看起来像四个独立故障，其实是
**同一个 apply 跑了两遍**：

```
警告: locale namespace "dsh-fork-anywhere" already has locale "zh"
警告: conversation Definition "dsh-fork-anywhere-compaction" is already registered
警告: slot registration failed: list slot "conversation.input.overlay" already has an entry
警告: 设置卡注册失败： keyed slot "plugins.bundle.config" already has an entry
```

客户端图确实会到达 apply 两次（boot 行 + 重载，以及聚合包自己挂一遍）。第二次不是「叠加」，
而是**撞车**：每个 `slots.register` 都抛。

现在 apply 在一个 document 里只生效一次，第二次直接返回并打一行说明。dispose 会把标记撤掉，
所以重载之后还能正常 apply。

### 修：dispose 时引用一个不存在的变量

`apply` 的 teardown 里有：

```js
if (toastTimer !== null) { clearTimeout(toastTimer); toastTimer = null }
```

`toastTimer` 在整个文件里**没有定义**，只有这三行引用。今天没有任何 toast 实现，所以这是
死代码，但它在 dispose 路径上 —— 一旦真的走到那里就是 `ReferenceError`。已删除。

### 测试

50 条通过，其中新增一条锁住「第二次 apply 必须退让」：注册数不变、不抛、dispose 后标记撤销。
