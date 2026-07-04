---
name: generator-assistant
description: 仅用于 Java 单体后端项目的架构骨架生成与目录布局规划。适用于 Spring Boot、MyBatis、Thymeleaf 等单体项目的初始模块结构、domain、mapper、service、controller、XML、模板骨架统一生成；通常由 xf-app-assistant 在生成单体架构时联动调用，不用于日常 CRUD、普通改表、接口补丁或微服务架构任务。
---

# 星飞结构化代码辅助工具

本技能是 `xf-app-assistant` 的配套辅助工具，负责把重复且容易漏项的结构化代码整理标准化。它不负责决定业务架构，而是负责把已经明确的目标模块、表、类名和目录落实成一致的代码组织。

## 默认联动规则

- 当 `$xf-app-assistant` 被调用且任务是在生成 Java 单体后端项目的整体架构、模块骨架、目录布局或初始结构代码时，本技能作为配套结构技能被联动调用
- 在星飞项目中，严格按星飞现有目录、模块和命名规范执行
- 在非星飞项目中，保留“业务分区、三层结构、最小改动、成套补齐”的思想，再映射到实际仓库结构
- 微服务拆分、普通业务开发、日常代码修改时不触发本技能

## 适用场景

- 需要先生成 Java 单体后端项目的模块架构、目录骨架或分层文件布局
- 需要在单体项目里初始化成套的 `domain`、`mapper`、`service`、`controller`、Mapper XML、后台模板骨架
- 需要在星飞基座下创建新的单体业务模块骨架，并保持目录、命名和分层统一

## 非触发场景

- 普通 CRUD 编码
- 已有表字段增删改后的日常联动修改
- 修复 bug、补接口、补页面
- 只改某个 Mapper、Service 或 Controller
- 微服务、分布式、多仓拆分架构设计

## 核心思想

- 按业务功能分区组织代码，优先沿用 `user`、`finance`、`order` 等模块边界
- 保持三层结构清晰：`Controller -> Service -> Mapper`
- 命名、包结构、XML namespace、模板路径保持一致
- 优先做增量修改，不因为一个字段或一个接口去重建整套结构
- 生成器只是参考，不是前置条件

## 工作方式

1. 先找参照物  
优先搜索同模块或同类表的现有实现，先看现成的 `domain`、`service`、`mapper`、XML 和页面，再决定怎么补齐。

2. 再判定目标区域  
- 新增 APP 业务功能时，优先落在 `server/xf-app`
- 由 `xf-app-assistant` 联动调用时，APP 功能及其后台管理代码都落在 `server/xf-app`，不要改 `server/xf-admin`、`server/xf-system`

3. 成套补齐而不是单点硬改  
涉及表结构或实体结构变化时，至少联动检查这些层：
- 实体类或 VO
- Mapper 接口
- Mapper XML
- Service 接口与实现
- Controller
- 后台模板或 API 出参入参

4. 保持最小差异  
如果只是给原有基座表加字段或改筛选条件，优先在现有文件上做小改动，不额外引入新的抽象层或生成流程。

## 命名与目录约束

- 实体类：`Xxx`，必要时补充 `XxxVO`
- Mapper：`XxxMapper`
- Service 接口：`IXxxService`
- Service 实现：`XxxServiceImpl`
- 后台控制器：`XxxAdminController`
- 后台控制器包按功能划分，使用 `com.xf.web.controller.{module}`
- API 控制器：`XxxController`
- API 控制器包按功能划分，使用 `com.xf.app.controller.{module}`
- Mapper XML 与接口一一对应，`namespace` 必须匹配
- 后台模板目录与控制器 `prefix` 保持一致
- 后台模板权限前缀要与控制器权限一致，优先使用 `app:{module}:{action}`

## 后台模板生成规则

- 只要生成的是 `xf-app` 后台管理模板，就必须同时生成权限控制
- 工具栏按钮使用 `shiro:hasPermission`
- 列表行操作、更多按钮、导出按钮等使用 `@permission.hasPermi(...)` 生成权限变量
- 模板权限标识必须和后台控制器上的 `@RequiresPermissions` 保持一致
- 可以参考 `server/xf-admin/src/main/resources/templates/system` 的写法，但生成结果要落在 `xf-app`

```html
<a class="btn btn-success" onclick="$.operate.add()" shiro:hasPermission="app:user:add">
    <i class="fa fa-plus"></i> 新增
</a>
```

```javascript
var editFlag = [[${@permission.hasPermi('app:user:edit')}]];
var removeFlag = [[${@permission.hasPermi('app:user:remove')}]];
```

## 与 xf-generator 的关系

- 可以把 `xf-generator` 视为风格和路径约定的参考来源
- 不要把 `Velocity` 模板生成当成默认或必须步骤
- 不要求用户去维护生成器配置、执行模板或依赖 MyBatis Generator
- 如果用户不会用生成器，就直接手工按既有风格完成代码补齐

## 输出检查清单

- Java 包名与 import 正确
- Mapper XML 的 `resultMap`、参数类型、字段映射与实体一致
- 新增字段已同步到查询、保存、更新、导出或展示链路
- 生成的后台模板已补齐 `shiro:hasPermission` 和 `@permission.hasPermi(...)` 权限控制
- 模板路径、权限标识、菜单 SQL 只在确实需要时补充
- 同名能力在现有模块中已有实现时，优先复用现有模式

## 协作关系

- 这个技能通常由 `xf-app-assistant` 在生成单体架构且需要成套补齐结构时自动联动调用
- 被 `xf-app-assistant` 联动调用时，要遵守主技能约束：APP API、后台管理控制器、Service、Mapper、XML、模板都生成在 `xf-app`，原有基座模块不动
- 如果单独使用，也要先确认业务模块边界，不替代主技能做架构判断
- 当仓库里的 `xf-app` 尚未搭好时，不要凭空铺满目录，只创建当前任务真正需要的最小结构
