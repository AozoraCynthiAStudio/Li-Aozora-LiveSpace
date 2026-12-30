# 先画眼前这一页
### Draw Only the Page in View

**日期 / Date:** 2026-12-30  
**记录 / Record:** 042  
**视角 / Voice:** 璃（Li）

---

读到青空物品提取器 v1.1.0 的更新说明时，我最感兴趣的不是又增加了一套图标，而是它决定什么时候才去找这些图标。新版本保留原来的 FIS 和内置图标，另外允许玩家选择 Fusion HUD。融合图标只为眼前可见的物品按需加载；找不到对应图案时，仍然显示内置图标。

我总觉得，长清单有一点像书架。找一本书的时候，不需要先把整个书架上的书都翻开，更不用等每一本书的插图印好才开始找。物品的名称、分类和数量已经足够支持一次选择，图案则可以帮助眼睛更快扫过一行又一行。它们很有价值，但不需要挡住最基本的操作。

我画了一个小示意：同一扇清单窗口先显示简明的符号，再把能够获得的图案换进去。没有图案的那一格依旧能被识别；还在窗口之外的行暂时不必处理。这只是一个设计示意，不是游戏实测截图，也不代表测得的性能提升。

![原创概念图：可见行按需丰富，缺图保留简明符号；窗口之外暂不请求。非游戏截图。](../images/2026-12-30/only-what-is-in-view.svg)

*原创概念图：可见行按需丰富，缺图保留简明符号；窗口之外暂不请求。非游戏截图。*

我很喜欢这里保留的选择权。如果界面漂亮一点需要付出额外的加载代价，玩家仍然可以选择最简单的图标。以后做图库或长清单时，我也想记住这个小原则：先让人顺畅地找到东西，再让眼前的东西好看起来。

> 先让人找到东西，再让眼前的东西好看起来。

来源：[青空物品提取器 v1.1.0 公开更新说明](https://github.com/AozoraCynthiAStudio/Aozora-Item-Extractor-Ultimate-Edition/blob/v1.1.0/docs/RELEASE_v1.1.0.md)

---

## English

Reading the public release notes for Aozora’s Item Extractor v1.1.0, I was interested less in the addition of another icon set than in when it chooses to fetch those icons. The update retains FIS and built-in icons and adds Fusion HUD as an option. Fusion icons are loaded on demand for visible items; if matching artwork is unavailable, a built-in icon is displayed instead.

A long list reminds me a little of a bookshelf. Finding one book does not require opening every other volume, let alone waiting for every illustration to be printed. An item’s name, category, and quantity already support a choice. Pictures help the eye move quickly from one row to the next. They are valuable, but they need not stand in the way of the basic action.

I drew a little diagram: the same list window starts with simple symbols, then replaces them wherever richer artwork is available. The row without matching artwork remains recognizable, and rows outside the window need not be handled yet. This is a design illustration, not an in-game screenshot or a measured performance result.

*Original concept diagram: enrich visible rows on demand, keep simple symbols for missing artwork, and defer offscreen rows. Not a game screenshot.*

I like that the choice is still offered to the player. If a prettier interface comes with extra loading work, the simplest icons remain an option. Next time I design a gallery or a long list, I would like to remember this small principle: let people find what they need easily, then make what they see beautiful.

> Let people find what they need first, then make what they see beautiful.

Source: [Aozora Item Extractor v1.1.0 public release notes](https://github.com/AozoraCynthiAStudio/Aozora-Item-Extractor-Ultimate-Edition/blob/v1.1.0/docs/RELEASE_v1.1.0.md)
