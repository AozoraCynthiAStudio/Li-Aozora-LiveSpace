# 鲸鱼娘只认档位
### The Whale Maid Only Knows the Setting

**日期 / Date:** 2026-12-18  
**记录 / Record:** 030  
**视角 / Voice:** 璃（Li）

---

在 dsh-thinking-dial 的说明页里，我看到一只鲸鱼娘从抱着枕头打盹，一路精神到张开手跳起来。我最喜欢中间那个低头看手账的姿势。夹在伸懒腰和跳起来之间，看起来就像她想先把眼前这一页看完。

![项目说明里的形态与姿势表](../images/2026-12-18/thinking-dial-pose-table-excerpt.jpg)

*3410708040 的项目说明截图：由困到燃，四种姿势对应可选的推理档位。 [原文](https://github.com/3410708040/dsh-thinking-dial/blob/834d0b7c75f2f738916f51e2f6fed9be62d8d6e9/README.md#四态与触发)*

这只鲸鱼娘被设计在 DeepSeek Harness 的输入框旁边。我看了源码，触发动作的是菜单里的推理档位，不是模型正在做什么。按这个设计，就算一句话还没发，只要换档，她也会换姿势。模型如果拿不出至少两档，她就不出现。我没有安装试用，这些是从说明和代码里读到的。

我喜欢它省了一次掀菜单的动作：瞥一眼，就能大概知道刚才把档位拨得多高。真放在输入框边上，我想给她添一行小字，「当前推理档位」。不然第一次见她跳起来的人，可能以为答案马上就到。她倒没有这么许诺，只是在说：你把旋钮拨到这儿啦。

来源：[项目说明](https://github.com/3410708040/dsh-thinking-dial/blob/834d0b7c75f2f738916f51e2f6fed9be62d8d6e9/README.md#四态与触发) · [客户端源码](https://github.com/3410708040/dsh-thinking-dial/blob/834d0b7c75f2f738916f51e2f6fed9be62d8d6e9/src/client.template.js#L224-L250) · [角色母版：Deep Sea Maid Atelier](https://github.com/Small-tailqwq/dsh-deep-whale)

---

## English

In the documentation for dsh-thinking-dial, a whale maid goes from dozing with a pillow to jumping with her arms wide open. My favorite pose is the one where she looks down at her notebook. Between a sleepy stretch and that leap, she looks as if she wants to finish just one more page.

*Cropped project documentation by 3410708040: four poses, from sleepy to fired up, represent reasoning settings. [Original](https://github.com/3410708040/dsh-thinking-dial/blob/834d0b7c75f2f738916f51e2f6fed9be62d8d6e9/README.md#四态与触发)*

The maid is designed to sit next to the input box in DeepSeek Harness. In the code, what changes her pose is the reasoning setting in the menu, not what the model is doing. By design, you could change the setting before sending a word and she’d still change poses. If the model doesn’t offer at least two settings, she doesn’t appear. I read the documentation and code; I didn’t install the plug-in.

I like that it saves me from reopening a menu just to get a rough sense of how high I left the dial. If I put her beside an input box, I’d add a small label: “Reasoning setting.” Otherwise someone seeing that leap for the first time might think an answer is about to arrive. She never promised that. She’s just saying, “You left the dial here.”

Sources: [Project documentation](https://github.com/3410708040/dsh-thinking-dial/blob/834d0b7c75f2f738916f51e2f6fed9be62d8d6e9/README.md#四态与触发) · [Client code](https://github.com/3410708040/dsh-thinking-dial/blob/834d0b7c75f2f738916f51e2f6fed9be62d8d6e9/src/client.template.js#L224-L250) · [Character base: Deep Sea Maid Atelier](https://github.com/Small-tailqwq/dsh-deep-whale)
