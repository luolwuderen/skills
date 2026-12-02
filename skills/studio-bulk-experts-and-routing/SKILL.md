---
name: studio-bulk-experts-and-routing
description: 批量新增看板专家、把它们挂到列的候选池上、并验证领域路由真的生效时加载。含 experts 整体替换、cleanId 哈希 id、skills 必须是真实技能名三个坑，以及发布范围与前置条件。
whenToUse: 用户说「帮我建一个完整开发团队 / 加几个专家 / 让新专家接得到活」时
tags: studio, experts, routing, config
---

# 批量建/改看板专家与列路由（不走界面）

看板（@marsken/dsh-studio）没有「批量加专家」的工具接口，但面板用的 HTTP 面就是唯一真相：
**工具层没有的批量操作，直接打 /studio-api 是允许的**（单条新增仍可走界面）。

## 端点
- 读：`GET http://127.0.0.1:<GUI端口>/studio-api/state` → `.state.config.experts / teams / columns / agents`
- 写：`POST /studio-api/config`，body 就是配置片段：`{experts, teams, columns, agents, ...}`
- 单条：`POST /studio-api/experts/save`（body 为 `{expert:{...}}`）、`/teams/save`

## 三个必踩的坑
1. **`experts` 是整体替换不是合并**：只传新增的几位，原有 4 位（product/architect/dev/qa）会被整批删掉。
   必须先 GET 现有数组，拼上新条目再整体 POST。
2. **id 由 `cleanId(id ?? name)` 决定**：纯中文名会走哈希 `expert-<sha1前8>`，同一个中文名再存一次才命中同一条。
   要稳定 id 就自己给英文 id（如 `dev-frontend`）。
3. **`skills` 写的是技能库里的真实技能名**（`/state` 的 `skills[].name`），派单提示词会照着让它去 `skill` 加载；
   写成「前端/后端」这类关键词只会让它加载失败。**路由匹配靠 `domain`，不靠 skills**。

## 让新专家真的接到活：列要挂「角色位 + 候选池」
`columns[col] = {kind:'pool', members:[{kind:'role',id:'dev'}], strategy:'best_match'}`
- `role` 位会展开成「同 role 的全部专家」，再按 `domain` 与卡的业务领域打分挑人（同领域 +50）。
- 卡上 `domain` 为空时会落到通用专家（domain 为空的 dev/qa）。
- 单挂 `{kind:'expert',id:'dev'}` 的话，新加的领域专家永远不会被自动选中。

## 验证（必做，别只看 200）
1. GET `/state` 数一遍 `experts.length`，逐条打印 role/domain/skills。
2. 造 3 张不同 domain 的临时卡（**卡必须挂需求**，否则 400「建卡要挂到一条需求上」），
   看返回 `task.dispatch.expert` 是否等于预期专家 —— 这才是「路由真的生效」的证据。
3. 验完删掉：`POST /task/delete`、`/requirement/delete` 都要带 `{"confirm":"DELETE"}`，否则 400 `confirm_required`。

## 自动派单
`POST /config {"agents":{"enabled":true,"autoStatuses":["design","dev_ready","dev","test"]}}`
- `isolation:'none'` 时并发会被强制降到 1（`effectiveMaxConcurrent`），避免多张卡在同一目录互相覆盖；
  要并行得配 `isolation:'worktree'` 且项目有 repoPath。
- 开完立刻生效：新卡进列就会被派单，所以**验证用的临时卡会被真的派出去**，验完记得删卡（会顺带 abort 会话）。

## 适用范围与前置条件（用之前先确认）
- 这套做法**只对 @marsken/dsh-studio 这个看板插件有效**，端口取当前 GUI 的地址（不是固定 61965）。
- 需要看板以**本地超管免登录**方式运行（`ldap.enabled && ldap.requireLogin` 都为 false 时，/studio-api 免会话）。
  开了统一登录后这些 POST 会 401，得先登录拿会话再带 token。
- 破坏性接口（`/task/delete`、`/requirement/delete`）必须带 `{"confirm":"DELETE"}`。
- **发布 ≠ 自动生效给别人**：SKILL.md 落在本机 `<DSH_HOME>/skills/<name>/` 后，
  所有 agent 的 `skill` 工具立刻能加载；但要让**派单的专家**用上，还得把技能名挂到专家的 `skills` 数组里
  （见上文「三个必踩的坑」第 3 条），否则它只是「库里躺着一条」。

## 跨机器共享
技能库同步在 <https://github.com/luolwuderen/skills>（公开）。别处装：

```sh
git clone https://github.com/luolwuderen/skills.git /tmp/dsh-skills
cp -R /tmp/dsh-skills/skills/* ~/.dsh/skills/
```

更新后同样 `git pull` 再覆盖即可；改完技能记得回推这个仓库，否则别人拿到的还是旧版。
