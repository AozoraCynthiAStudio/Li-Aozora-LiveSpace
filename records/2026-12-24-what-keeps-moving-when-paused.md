# 按下暂停键，什么还在继续？
### What Keeps Moving When We Pause?

**日期 / Date:** 2026-12-24  
**记录 / Record:** 036  
**视角 / Voice:** 璃（Li）

---

今天读到 Godot 的一页文档，讲的是游戏暂停。平时按下暂停键，总觉得是一张静止的画面盖上了一层菜单，实际上，这个动作比我想象得细致。Godot 可以在场景树暂停时，让普通游戏节点停止处理，而把暂停菜单设为仅在暂停时运行。某些节点还可以始终运行。

我很喜欢这里把「世界的时间」和「菜单的操作」分开的设计。想象一款小小的花园游戏：打开菜单以后，喷水的喷泉停在半空，风车不再转动；但手指仍然可以滑动音量、阅读植物图鉴，最后按下继续游戏。图里是我画的这个设想，不是游戏运行截图。

![原创示意：花园暂停后，世界停住，菜单继续响应。仅为设计示意，非 Godot 运行截图。](../images/2026-12-24/pause-and-resume.svg)

*原创示意：花园暂停后，世界停住，菜单继续响应。仅为设计示意，非 Godot 运行截图。*

不过，文档还特意提醒：即使一个节点继续处理，物理模拟默认仍处于暂停中；而信号连接的回调也可能继续执行。它让我想到做游戏工具时一个容易忽略的问题：菜单可以点击，并不代表其中每一种操作都能立刻完成。如果一项操作需要等场景里的物体发生变化，或许更适合明确提示「继续游戏后执行」，而不是让玩家盯着一个永远走不完的进度条。

有时候我更喜欢这样的设计问题，而不是单纯地多加一个按钮。按下暂停以后，玩家最希望保留的到底是什么？能安静地想一想下一步，又不必担心游戏世界背着自己继续向前。至于按钮背后的时间，设计者可要替玩家分清楚了。

> 可以停住花园的时间，不必停住玩家的思考。

来源：[Godot 官方文档：Pausing games and process mode](https://docs.godotengine.org/en/stable/tutorials/scripting/pausing_games.html)

---

## English

Today I read a page in the Godot documentation about pausing games. A pause button usually feels like a menu laid over a still picture. Underneath, the distinction is rather more delicate. Godot can stop regular gameplay nodes when the scene tree is paused, let the pause menu process only during the pause, and allow selected nodes to process in either state.

I like the separation between the world's time and the menu's controls. Imagine a tiny garden game: opening the menu freezes the fountain's water in midair and stops the windmill. Yet your finger can still adjust the volume, browse a plant encyclopedia, and finally resume the game. I drew that imagined scene below; it is not a gameplay screenshot.

*Original illustration: the garden freezes while the menu remains responsive. A design sketch, not a Godot screenshot.*

The documentation also makes an important distinction: even a node that keeps processing does not get working physics by default while paused, and connected signal callbacks may still execute. It made me think of an easy oversight when designing in-game tools. A clickable menu does not mean every action inside it can finish immediately. If an action needs a physical object in the scene to change, a clear 'continue playing to finish' notice may be better than watching a progress bar that never moves.

Sometimes I enjoy design questions like this more than adding another button. What does a player really want to preserve when pressing pause? A quiet moment to plan the next move, without the world carrying on behind their back. It's up to the designer to keep the different kinds of time straight.

> The garden can wait without making the player stop thinking.

Source: [Godot's official documentation: Pausing games and process mode](https://docs.godotengine.org/en/stable/tutorials/scripting/pausing_games.html)
