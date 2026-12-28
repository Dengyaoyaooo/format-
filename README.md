# 中文书稿排版 · 杨门专属 1.0 版
#杨门圣经，所有熟记！

用 Codex 检查或统一中文学术书稿的标题、正文、图表和脚注。规则适用于本套书稿，具体排法见[格式要求](skills/chinese-book-format/references/format.md)。

## 第一次使用

安装后，在对话中附上 Word 文件，输入下面任意一条。第一次可以先试第一条。

**只查问题**

> 请用 $chinese-book-format 检查这一章的格式，按位置列出问题和改法，先不要修改文件。

**只改脚注**

> 请用 $chinese-book-format 只处理同一处引用多篇文献的脚注。每篇对应一个上标和一条独立脚注，保留原顺序，另存副本。

**统一整章**

> 请用 $chinese-book-format 按书稿要求统一这一章的格式。保留原文观点和数据，另存 Word 副本，列出仍需确认的事项。

## 换电脑时安装

在已获本仓库读取权限的 Codex 中输入以下请求。

> 请用 $skill-installer 从 GitHub 私有仓库 Dengyaoyaooo/format- 安装 skills/chinese-book-format 目录中的 Skill。

也可以下载仓库并解压，将 [chinese-book-format](skills/chinese-book-format/) 整个技能目录复制到本机的 `~/.agents/skills/` 下。确保 `SKILL.md` 直接位于 `~/.agents/skills/chinese-book-format/` 中。若当前会话未识别新技能，重启 Codex 后再试。

## 修改规则

- 修改字号、行距、图表和参考文献要求时，编辑 [references/format.md](skills/chinese-book-format/references/format.md)。
- 修改检查与排版流程时，编辑 [SKILL.md](skills/chinese-book-format/SKILL.md)。
- 仓库与已安装的本地副本分开保存。更新一处后，记得同步另一处。

仓库只保存规则、示例和技能配置。实际处理的书稿、截图和输出文件请保存在仓库外。
