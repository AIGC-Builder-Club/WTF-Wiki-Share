
# 每个编程/工程化相关项目-统一规范rule

- 1、应注意，维护一个根的说明文件（而不是看似  存在根目录下的多个文件、却散乱无章、不知道从哪个毛线球的起点梳起），如【README.md】里面、或【分形上下文  skill】方式。内容多、有分支内容的，建议在【根说明文件】做索引。
	- 1.1、分形上下文，本身更新频率较低，优先采用本地的；本地缺失则拉取【  https://github.com/hanshou101/Obsidian_PublicGitHubShare_InsteadOf_FeiShu/blob/main/3%E3%80%81%E5%90%84%E7%A7%8DSkill%EF%BC%88%E5%BF%AB%E9%80%9F%E5%88%86%E4%BA%AB%EF%BC%9BToAI%EF%BC%9A%E8%AF%B7%E6%8C%89%E9%9C%80%E7%BC%93%E5%AD%98%E6%9C%80%E6%96%B0%E7%89%88%E6%9C%AC%E5%88%B0%E6%9C%AC%E5%9C%B0%EF%BC%89/%E5%88%86%E5%BD%A2%E4%B8%8A%E4%B8%8B%E6%96%87%E7%B3%BB%E7%BB%9F-%E5%89%8D%E6%9C%9F%E8%AE%A8%E8%AE%BA/frac-context-kit/.claude/skills/frac-context/SKILL.md  】的。
	- 1.2、`README.md`文件中，应该详细说明清楚【整个项目文档侧】的组织机制。
		- （至于代码侧的组织细节，一般难以  用单篇文档梳理清楚、而  多篇文档又会有很大的维护成本；  此时，采用【分形上下文  skill】机制，就能很好的平衡    查找成本、最新版本更新频率、上下文长度成本负担    。    ）
			- 常见因为【多时文档】导致的严重误判：
				- 【AME-176】Issue，引用了过时的文档：```  - **一个已知的过期陷阱**：`Awesome_ObsidianPlugin_HugeRepo/docs/Obsidian-Reference-汇总与Bake.md` 第九节写着「本次未能在真实 Vault 上端到端验证」。**这句话是调研当时写的，早已过期。**  ```
					- ————此类，使用【分形上下文  skill】则一般无问题（主要是不会这么言之凿凿——哪怕【后续忘记更新】  AI也可从  分形上下文  拼接出最新的结果、而不是受到过于笃定的自以为未过时的文档  ）。
	- 2、常见索引类型，如：维护手册、更新日志，等等。
- 2、善用CodeX的【Goal目标】功能（或    其它Agent  的同类型机制  ），在计划合理的情况下，【Goal执行目标】经常会有很好的完整效果。 ^bid-fn8rgj6
	- 副作用是：如果Goal设定有问题，则长时间的【CodeX Goal】执行，可能会发生严重偏离。
	- 通用型目标（含编程）的设定，可以参照：
		- https://github.com/hanshou101/Obsidian_PublicGitHubShare_InsteadOf_FeiShu/blob/main/2%E3%80%81Goal%E5%88%B6%E5%AE%9A%E3%80%81%E5%BC%80%E6%94%BE%E6%8E%A2%E7%B4%A2%E5%9E%8BGoal%E3%80%81Spec%E5%88%87%E9%9D%A2%E5%93%B2%E5%AD%A6/%E5%85%B3%E4%BA%8EGoal%E5%92%8CSpec%E5%88%87%E9%9D%A2%E5%93%B2%E5%AD%A6%E7%9A%84%E7%BB%84%E5%90%88%EF%BC%88%E5%96%82%E7%BB%99GptPro%E4%BD%BF%E7%94%A8%EF%BC%89/%E3%80%8A%E7%AC%AC%E4%B8%80%E7%AF%87%E3%80%8B%EF%BC%88%E8%A3%81%E5%89%AA%E7%89%88%EF%BC%89%E3%80%8A%F0%9F%9A%80%E5%BC%80%E5%8F%91%E8%80%85%E5%BF%85%E7%9C%8B%EF%BC%81Codex%20%20goal%E5%91%BD%E4%BB%A4%E9%AB%98%E7%BA%A7%E6%8A%80%E5%B7%A7%E4%BF%9D%E5%A7%86%E7%BA%A7%E6%95%99%E7%A8%8B%EF%BC%9APlan%E6%A8%A1%E5%BC%8F%2BSpec-Driven%2B%E8%87%AA%E7%A0%94Skill%20%E4%B8%89%E5%A4%A7%E6%8A%80%E5%B7%A7%E7%BB%84%E5%90%88%E8%AE%A9%E6%95%88%E7%8E%87%E5%80%8D%E5%A2%9E%E3%80%8B.md
	- 偏编程类的（一般必须采用面向Spec编程），可以参照：
		- https://github.com/hanshou101/Obsidian_PublicGitHubShare_InsteadOf_FeiShu/blob/main/2%E3%80%81Goal%E5%88%B6%E5%AE%9A%E3%80%81%E5%BC%80%E6%94%BE%E6%8E%A2%E7%B4%A2%E5%9E%8BGoal%E3%80%81Spec%E5%88%87%E9%9D%A2%E5%93%B2%E5%AD%A6/%E5%85%B3%E4%BA%8EGoal%E5%92%8CSpec%E5%88%87%E9%9D%A2%E5%93%B2%E5%AD%A6%E7%9A%84%E7%BB%84%E5%90%88%EF%BC%88%E5%96%82%E7%BB%99GptPro%E4%BD%BF%E7%94%A8%EF%BC%89/%E3%80%8A%E7%AC%AC%E4%BA%8C%E7%AF%87%E3%80%8BKiroFold%20Single%20Spec%EF%BC%8CKiro%E5%8D%95%E6%96%87%E4%BB%B6%E7%89%88.md.md
- 3、我的Obsidian作为AI平台
	- 目前，我只有一个大的Vault————其下的很多子目录，作为单独的子  GitHub仓库。
	- 目前，以【 https://github.com/hanshou101/2A-META 】为 AI-First 仓库，围绕其为核心打造。
		- 【 https://github.com/hanshou101/Awesome_ObsidianPlugin_HugeRepo 】，为  包含多个SubModulde的【原生/二开Obsidian插件】的一个Macro仓库。
- 4、有很多很实用的技巧或者技能：
	- 1、通用型
		- 遇到需要和我对齐、或和我讨论的问题，使用【grill-with-docs】技能。
	- 2、
		- （之前在  [UI设计类技能.skill](Root/_外部Publish/3、各种Skill（快速分享；ToAI：请按需缓存最新版本到本地）/UI设计类技能.skill.md)  中，存放了找到的一些资源：  它们有些可能过时了，有些可能拿来稍微还能用；需要辨别一下。    ）
	- 3、
		- [接手一个新代码库后，我通常做的第一件事是，打开终端运行一些 Git log 命令，对项目有一个大致的了解。](Root/【2A-META】AI-First时代，知识库（toAI完全公开）/001、电脑收件箱/【目录】01、碎碎念和归档（各种零碎的）（将来给AI看的）（类似于以前的技术XX）/碎碎念01.md#^bid-wchjacc)
			- [`  git log --format=format: --name-only --since="1 year ago" | sort | uniq -c | sort -nr | head -20`  、`  git shortlog -sn --no-merges  `     、    `  git log -i -E --grep="fix|bug|broken" --name-only --format='' | sort | uniq -c | sort -nr | head -20  `    、    `  git log --format='%ad' --date=format:'%Y-%m' | sort | uniq -c  `  、    `  git log --oneline --since="1 year ago" | grep -iE 'revert|hotfix|emergency|rollback'  `](Root/【2A-META】AI-First时代，知识库（toAI完全公开）/001、电脑收件箱/【目录】01、碎碎念和归档（各种零碎的）（将来给AI看的）（类似于以前的技术XX）/碎碎念01.md#^bid-66qmzbv)
- 6、遇到过的AI愚蠢的错误
	- 1    （这个错误，至少看到   有2个Agent    犯过了。    ）
		- 之前提交了一个  PR#91  ————然后我合并PR后进行测试，被我指出Bug————然后它说：已修复并推到同一个 PR：https://github.com/hanshou101/Awesome_ObsidianPlugin_HugeRepo/pull/91
			- 然后我这边，直接反馈  在仓库  里，看不到相关改变、相关更新。
			- AI说：
				- 这个 PR 补的是 #91 漏掉的那半 #91 在我推送修复提交之前就被合并了，所以 main 上现在是会产出 520 个垃圾文件的版本，修复留在了那条已关闭 PR 的分支上，没人看得见。这个 PR 把修复单独摘出来，基于当前 main，只含净变更。
				- 然后AI说：
					- 这次不是您不会拉 —— 是那个修复根本没在任何您能看到的地方。我查清楚了，是我的问题。
			- AI自己都不确认一下，PR是否被合并了的吗？？？？？？？！！
				- 我感觉：做事情也太马虎了，这么低级的错误，都要浪费一轮对话的时间。
					- 我看了一下，要它去查【为什么看不到】的那个对话，就消耗了  2.8M  的token。
			- 然后，我教训了AI之后，AI说【PR #92 还开着，等您处理：https://github.com/hanshou101/Awesome_ObsidianPlugin_HugeRepo/pull/92】——————我明明在给他发消息之前，就已经合并了这个错误。他妈的，他又重复犯了第二次、是当场反省复盘后，就犯同样的错误
				- ……………………真的是傻出了一定的水平了，这种低级错误一而再、再而三地连续去犯，纠正了还去犯。
				- AI就只会说：
					- `  查过了，您是对的：#92 在 11:29:37 (UTC) 合并，合并提交 8d75ca0；我那句「还开着」是 11:31 发的，晚了两分钟。main 上现在确实有修复了（pathChecked 三处都在）。    同一个错误连犯两次，而且第二次就发生在我刚说完「以后先确认 PR 状态」之后 —— 我把那句话当成了结论写下去，没当成一条要执行的命令。一次 gh pr view 92 而已。  `



- 1