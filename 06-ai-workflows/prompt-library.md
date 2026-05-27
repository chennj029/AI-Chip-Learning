# AI Prompt Library

## Repository Code Map

```text
请基于这个仓库，帮我建立代码地图。

要求：
- 先给整体模块分层
- 标出入口文件、核心目录、构建入口和测试入口
- 区分核心逻辑、平台适配、测试、工具代码
- 给出适合初学者的阅读顺序，最多 10 个文件
- 对不确定的地方明确标注，不要猜
- 最后给出 5 个我应该继续追问的问题
```

## Read One Subsystem

```text
我正在阅读这个子系统。请帮我解释：

1. 这个子系统负责什么？
2. 它对外暴露哪些接口？
3. 它依赖哪些其他模块？
4. 核心数据结构是什么？
5. 主要执行路径是什么？
6. 哪些地方涉及操作系统、驱动、硬件或后端？
7. 初学者最容易误解的地方是什么？

请引用具体文件和函数名。无法确定的地方请标注“不确定”。
```

## Build And Run

```text
请帮我在本地跑通这个项目。

要求：
- 先阅读 README、构建脚本和 examples
- 判断最小依赖
- 给出最小可运行路径
- 每一步说明预期输出
- 遇到错误时先解释原因，再给修复方案
- 不要跳到复杂配置，优先选择官方最小示例
```

## Debug Build Or Runtime Error

```text
下面是构建或运行错误日志。请按以下格式分析：

- 最可能原因
- 日志中的证据
- 还需要确认的信息
- 最小修复步骤
- 如何验证修复成功

请避免一次性给出过多无关方案。
```

## Kernel Driver Reading

```text
请帮我阅读这个 Linux driver/kernel module 示例。

重点回答：
- module init 和 exit 在哪里？
- 设备或接口在哪里注册？
- user space 如何触发 kernel space 代码？
- file_operations 或 ioctl 如何连接到具体函数？
- copy_to_user/copy_from_user 或类似边界在哪里？
- 资源在哪里申请和释放？
- 有哪些典型错误风险？
```

## Inference Runtime Reading

```text
请帮我阅读这个推理 runtime 项目。

重点回答：
- 模型在哪里加载？
- tensor 或 graph 如何表示？
- graph 如何执行？
- operator/kernel 如何注册或选择？
- backend 如何选择？
- 一次最小推理路径经过哪些文件和函数？
```

## Daily Review

```text
请根据我今天的代码阅读和笔记，帮我整理：

- 今天真正理解的 5 个点
- 仍然模糊的 5 个问题
- 和芯片软件工程岗位的关系
- 明天最应该继续看的文件
- 3 个自测问题
```
