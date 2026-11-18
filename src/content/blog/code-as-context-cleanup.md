---
title: "代码是最好的上下文，文档只是产出：我为什么开始大规模清理代码"
description: "软件工程即提示词：清理死代码、立住分层边界、治理 AI 废话注释、把文档退回成产出，并用会自动失败的门禁守住底线。"
published: 2026-11-18T16:26:02+08:00
updated: 2026-11-18T16:26:02+08:00
draft: false
category: Engineering
tags:
  - 软件工程
  - 重构
  - 代码清理
  - AI工作流
featured: false
author: nabunana
readingTime: "6 min"
---

# 代码是最好的上下文，文档只是产出：我为什么开始大规模清理代码

---

## 引子：为什么文档越补越多，代码却越来越乱？

说点真实的体会。最近在迭代多个后端项目的时候，发现一个很别扭的现象——repo 中的文档越来越多，代码注释也密密麻麻，但真要完成一个需求或者做 Code Review 时，反而越来越无处下手。800 行的长方法找不到头绪（是的，人脑的上下文是有限的）、`Service` 中大量出现拼接 SQL、文档中写着很多已经作废的逻辑……

说明文档的本意本来是为了降低代码的理解成本，注释也是为了服务 CR，但冗余的文档本身又成了一种屎山的呈现方式。AI 开始在文档中“防御性编程”，一个具体表现：为了证明某个改动是对的，它会在文档中反复辩解。别的 Agent 读到了以为是一种长期决策，导致代码一直在往一种混沌的方向发散。久而久之，人开始 lose control……复杂的业务下，开始失去对代码的掌控。

事实上，以现在 LLM 的能力，可以针对任何通用任务生成疑似正确（注意是疑似）的方案和代码，但是这种似是而非的原型，到实际经得起考验的产品，仍然存在 AI 无法覆盖的鸿沟。换一个视角来说，以现在的 AI 能力，为什么现在的软件，无论是 App 还是 Web 网页，还是那么难用？大型架构下，软件工程的实践决定一个产品的上限。在这里我想引入一个概念：

> **软件工程即提示词，代码本身才是最好的上下文。**

---

## 一、先破幻觉：为什么文档和注释都会“撒谎”？

长期工程里，文档和注释往往是最先失效的那部分上下文。问题不在谁不够勤快，主要卡在两件事上。

### 1.1 写文档本身就是“有损压缩”

无论是人还是 AI 写的文档，本质上都是对实现逻辑的浓缩，即使写得再细，也很难把边界条件、异常分支、并发状态和数据库约束全装进去。写文档是在做压缩，而开发和 Agent 拿文档当上下文时，却是在反向解压——压缩时丢掉的细节读不到，要么被迫重新去翻源码，要么只能靠猜，猜错了就是隐蔽 Bug。

有人会反驳：那每次改完同步维护文档不就行了？可现实是，让 Agent（或者人）每次改代码都顺手对齐文档，本来就是个看概率的事。只要漏过一两次，新旧口径混在一起，比没有文档更误事。

![写文档是有损压缩，拿文档当上下文只能反向盲拼](/media/posts/code-cleanup/01-lossy-docs-v1.jpg)

### 1.2 注释本质上是散落在代码里的微型文档

既然外部文档容易滞后，把解释直接写进代码注释里总该同步了吧？并没有。人类程序员常犯的毛病是懒得写注释，AI 恰恰相反，习惯往代码里填满语法工整、看起来毫无破绽，却没有任何增量信息的废话注释——不过是把方法名或注解上的话换个语序复述一遍。

刚写完时它只占屏幕空间、干扰视线；等过两周改了代码、顺手漏改了那几行注释，它就立刻退化成“代码内部的滞后文档”，在最不该撒谎的地方误导下一次阅读和修改。

外面的详设会过期，里面的注释会误导，绕一圈下来，工程里唯一能对齐真相的东西，只剩下还在编译运行的代码本身。但前提是——**代码本身得干净到“不用解释也能看懂”。**

---

## 二、清理核心：让代码干净到“自己就是上下文”

代码治理，首先就是保证基本架构的干净。巨型类的拆分、死代码的清理、数据模型的收敛、过度设计的删减……这是一项大工程，但原则很清楚：**把不该存在的东西清出去，把错位的职责归回原位。**

**第一步是做减法。** 仓库里留着大量不参与运行的旧框架模块和废弃控制器，它们除了污染检索结果、把 Agent 带偏，没有任何价值，直接整块删掉。同时砍掉掩盖问题的默认假存储——缺配置就让它启动失败，不留假实现制造“跑通了”的幻觉。

**第二步是立分层边界。** 之前在 `Service` 里见过裸拼 `JdbcTemplate`，也见过近两百行的控制器兜住所有管理端逻辑。这次直接把巨型控制器一拆为五，把五百多行的核心 `Service` 按职责拆开，并把规矩写死：

- **Controller**：只管接参、校验和返回；
- **Service**：只管业务和事务；
- **Mapper**：SQL 全部收进 Mapper XML。

![拆掉跨层偷窥的管子，只保留清晰的垂直分层](/media/posts/code-cleanup/06-layer-boundary-v1.jpg)

当死代码删了、分层立住了、方法名和注解本身已经把业务说明白时，再回头看以前那些厚重的注释和成堆的文档，就到了顺理成章做“二次清理”的时候。

---

## 三、顺势收口：治理注释，把文档退回成“产出”

代码结构理顺之后，注释和文档的清理就水到渠成了。

### 3.1 注释治理：砍掉两类噪音，只留给人 Review 看的

注释治理的原则很简单：**代码、类型和注解已经说清的事，绝不写第二遍。** 具体砍掉两类噪音：

**第一类是“复读机注释”。** AI 写代码时尤其喜欢在方法头上写一段工整的 Javadoc，把下面 `@Operation` 注解里的话原封不动再抄一遍。

清理前：

```java
/**
 * 分页查询场景：name 为大小写不敏感的子串过滤（空串表示不过滤），limit 1~100，按创建时间倒序。
 */
@Operation(summary = "分页查询场景", description = "name 为大小写不敏感的子串过滤（空串表示不过滤），limit 1~100，按创建时间倒序")
@GetMapping("/scenes")
public Map<String, Object> list(...)
```

清理后（只留类级一句话职责定位，方法级重复 Javadoc 全删）：

```java
/** 管理场景信息和审计查询，业务规则由 SceneService 处理。 */
@Operation(summary = "分页查询场景", description = "name 为大小写不敏感的子串过滤（空串表示不过滤），limit 1~100，按创建时间倒序")
@GetMapping("/scenes")
public Map<String, Object> list(...)
```

这种注释没有任何增量信息，一旦后续只改了注解忘了改 Javadoc，立刻变成误导。

**第二类是“为捷径辩护的解释性注释”。** AI 写了绕开分层或硬编码兜底的坏代码时，往往会在上面正儿八经地补几行“为了避免引入额外复杂度”，把偷懒包装成深思熟虑的取舍：

```java
// 为避免引入额外的 Service 层封装开销，此处直接在 Controller 中调用 Mapper 查询，保证接口轻量与响应速度。
return Result.ok(assetMapper.selectById(id));
```

默认不为捷径写解释性注释——有写这几行辩护的精力，不如直接把写法改对。

最后留下来的，只有服务于人工 Review 的极简说明：解释不可直观推导的业务取舍、状态不变量或外部协议约束。到了新整合的后端仓库里，我甚至走得更彻底——直接在 Checkstyle 里把 Java 注释物理禁掉了，逼着代码靠命名和可执行测试表达意图。

### 3.2 文档收敛：只留两类，其余从代码产出

外部文档同样做减法。接口文档不再手写维护，直接由 `@Operation` 和 `knife4j` 注解生成 Swagger 页面，部署后用浏览器实测可用；完整建库 SQL 直接从迁移脚本导出。

至于仓库里的手写文档，我在一次收口中直接删掉了重复详设、架构概览、历史 ADR、同步台账和排障流水，整个后端仓库最后只保留 5 份手写文件。归结起来，手写文档只该留两类：

1. 需要人花时间 Review 的**使用与契约文档**；
2. 每次开发、发布都要对照执行的**流程文档**。

其余的，全部退回到“代码产出”的位置。

![剪掉多余噪音后，文档只是干净代码自然长出的产出](/media/posts/code-cleanup/02-pruning-to-output-v1.jpg)

---

## 四、最后一道防线：别靠 `AGENTS.md` 叮嘱，让错误“自动失败”

代码、注释和文档都清理干净了，但只要继续用 AI 写新功能，用不了两周，跨层调用和冗余写法又会冒出来。

### 4.1 为什么往 `AGENTS.md` 里加规则没用？

过去遇到坏写法，习惯在对话里纠正，或者往 `AGENTS.md` 里加一句“禁止 Controller 直接调 Mapper”。但自然语言规则越写越长，占满上下文不说，换个新会话模型照样会忘。

在这次收口里，我把 `AGENTS.md` 也砍薄了——**只保留授权边界、仓库入口和模块写表所有权**，其余所有工程红线全部移出文档，写进会自动失败的代码检查里。

![纸条叮嘱会被风吹散，硬门禁才会直接拦下错误](/media/posts/code-cleanup/03-gatekeeper-v1.jpg)

### 4.2 把每一次纠正固化成“会报错的门禁”

口头叮嘱会失效，编译和测试报错不会。以本次后端仓库落地的两条硬门禁为例：

**第一条是 `ArchUnit` 架构边界门禁。** 直接用规则把分层和跨模块调用锁死，一旦有人在 Controller 里注入 Mapper、或者跨模块偷查别人家的表，测试直接红：

```java
private static final ArchRule CONTROLLER_BOUNDARY = denyDependencies(
        "keep Controllers independent of repositories and Mappers",
        dependency -> isController(dependency.getOriginClass()) && isPersistence(dependency.getTargetClass()));
```

**第二条是 SQL 投影门禁。** 为了防止列表查询顺手写 `SELECT *` 或者把大段 `JSONB` 字段全拉出来，直接解析 MyBatis 的 `BoundSql` 做检查；而且门禁本身也必须经过验证——专门写了负例测试，证明就算给列加了表前缀或换了别名，照样会被拦住：

```java
@ParameterizedTest(name = "{0}: rejects {1}")
@MethodSource("forbiddenProjections")
void rejectsWildcardsAndJsonColumnsEvenWhenQualifiedOrRenamed(String statement, String projection) {
    String sql = replaceProjection(boundSql(statement, true, true).getSql(), projection);
    assertThatThrownBy(() -> assertLightweightProjection(sql, statement))
            .isInstanceOf(AssertionError.class);
}
```

**第三条是 `Checkstyle` 静态禁令。** 前面提到的“不写废话注释”，以及 AI 遇到并发问题时最爱随手写的 `synchronized` 本地锁，直接用 XPath 规则在构建期拦死：

```xml
<module name="MatchXpath">
    <property name="id" value="noJavaComments"/>
    <property name="query" value="//SINGLE_LINE_COMMENT | //BLOCK_COMMENT_BEGIN"/>
    <message key="matchxpath.match" value="Express intent in names and executable tests, not Java comments."/>
</module>
<module name="MatchXpath">
    <property name="id" value="productionSynchronization"/>
    <property name="query" value="//LITERAL_SYNCHRONIZED"/>
    <message key="matchxpath.match" value="Use database concurrency controls instead of process-local synchronized locks."/>
</module>
```


每次纠正都不再是一句“下次注意”，而是一道实打实的构建门禁。

---

## 结语

大规模清理代码不是为了追求形式上的整齐，而是为了在 AI 高速产出代码的时代，把系统的理解成本压回可控范围——**代码承担真实上下文，注释只为 Review 服务，文档从代码里产出，规矩立住了，代码才不烧心。**
