# skills

公司/个人的 DSH（DeepSeek Harness）技能库。每个技能一个目录，目录里一份 `SKILL.md`。

## 怎么用

把整个仓库（或其中某个技能目录）放到你的 DSH 技能根目录下：

```sh
# 方式一：整个仓库克隆过去（推荐，之后 git pull 就能更新）
git clone https://github.com/luolwuderen/skills.git /tmp/dsh-skills
cp -R /tmp/dsh-skills/skills/* ~/.dsh/skills/

# 方式二：只装某一个技能
cp -R /tmp/dsh-skills/skills/studio-bulk-experts-and-routing ~/.dsh/skills/
```

技能根目录就是 `<DSH_HOME>/skills/<name>/SKILL.md`，默认 `DSH_HOME=~/.dsh`。
放好之后：

- 同一台机器上的**所有 agent** 立刻能用 `skill` 工具加载它（名字就是目录名）；
- 要让**看板派单的专家**用上，还得把技能名挂进该专家的 `skills` 数组，否则它只是躺在库里。

## 目录

| 技能 | 什么时候用 |
|---|---|
| [studio-bulk-experts-and-routing](skills/studio-bulk-experts-and-routing/SKILL.md) | 批量新增看板专家、挂到列的候选池、验证领域路由真的生效 |
