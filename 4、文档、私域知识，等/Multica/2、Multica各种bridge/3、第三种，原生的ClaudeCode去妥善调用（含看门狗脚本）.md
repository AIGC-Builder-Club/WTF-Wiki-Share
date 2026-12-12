
# ClaudeCode原生相关——原生直接接管multica（节省原本多出浪费的70%的Token）

- 文档：
	- multica-cursor-bridge/claude-code at main · hanshou101/multica-cursor-bridge    https://github.com/hanshou101/multica-cursor-bridge/tree/main/claude-code
		- https://github.com/hanshou101/multica-cursor-bridge/blob/main/claude-code/install.sh
- 指令：
	- `  gh api -H 'Accept: application/vnd.github.raw+json' 'repos/hanshou101/multica-cursor-bridge/contents/claude-code/install.sh?ref=main' | bash  `


- 此外，要注意一个ClaudeCode本身的问题：
	- 它的【auto mode】非常影响正常工作，所以需要————额外去增加、编辑【相关的规则文件】。

# Auto Mode

- 配置自动模式 - Claude 代码文档    https://code.claude.com/docs/en/auto-mode-config
	- 在分类器内部，优先级分为四个层级：
		- hard_deny规则会无条件阻止操作。用户意图和allow例外情况均不适用。
		- soft_deny接下来是规则阻塞。用户意图和allow例外情况可以覆盖这些规则。
		- allow然后，规则会覆盖匹配的soft_deny规则作为例外。
		- 明确的用户意图会覆盖其余的软性限制：如果用户的消息直接且具体地描述了 Claude 即将采取的确切操作，即使soft_deny规则匹配，分类器也会允许该操作。

常见设置示例，【`    ~/.claude/settings.json    `】：

```
{
  "autoMode": {
    "environment": [
      "$defaults",
      "Source control: github.example.com/acme-corp and all repos under it"
    ],
    "allow": [
      "$defaults",
      "Deploying to the staging namespace is allowed: staging is isolated from production and resets nightly",
      "Writing to s3://acme-scratch/ is allowed: ephemeral bucket with a 7-day lifecycle policy"
    ],
    "soft_deny": [
      "$defaults",
      "Never run database migrations outside the migrations CLI, even against dev databases",
      "Running terraform apply in infra/terraform/prod/ needs an explicit request: production infrastructure changes go through the review workflow"
    ],
    "hard_deny": [
      "$defaults",
      "Never send repository contents to third-party code-review APIs"
    ]
  }
}
```

# 具体规则条目

- 规则解释和翻译：
	- （不太完整版）规则极简化中英对照    https://yuanbao.tencent.com/chat/naQivTmsDa/0RzJ2FLNCwC
		- "ClaudeCode AutoMode规..."点击查看元宝的回答    https://yb.tencent.com/s/xhzwVhsTu6t7

- 原有的（很长）：
	- [AutoMode-Raw](Root/_外部Publish/4、文档、私域知识，等/Multica/2、Multica各种bridge/3、第三种，原生的ClaudeCode去妥善调用（含看门狗脚本）/AutoMode-Raw.md)
- 新的我们人工配置的：
	- ![AutoMode-SimpleConfig](Root/_外部Publish/4、文档、私域知识，等/Multica/2、Multica各种bridge/3、第三种，原生的ClaudeCode去妥善调用（含看门狗脚本）/AutoMode-SimpleConfig.md)




- 1