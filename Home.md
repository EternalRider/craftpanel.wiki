Welcome to the craftpanel wiki!

本mod主要特色是使用元素属性作为合成需求（当然也可以使用特定物品）。

目前包含4种合成界面：调和、烹饪、锻造和附魔。

所有的元素属性均需要先由元素材料配置界面进行定义。

# 基础
所有的界面均为日志条目，且没有隐藏。

本mod在右侧界面的物品栏部分增加了制造面板按钮：

<img width="328" height="591" alt="image" src="https://github.com/user-attachments/assets/c7acea4b-6234-4d6b-bd77-10c2067b3731" />

GM点击后将显示：

![alt](url)

在这里可以创建元素材料配置界面以及各个合成界面，也可以进入合成界面的编辑状态。

玩家点击后将显示：

![alt](url)

在这里可以查看各个至少具有“限制”级别权限的合成界面，选择后进入制作状态。

此外，本mod也提供了api用于直接打开合成界面，从而用于宏栏或者物品宏等。

```
const craftpanel = game.modules.get('craftpanel')?.api
/**
 * 打开编辑所有制造面板的界面
 */
craftpanel.openCraftPanelManager();
/**
 * 显示并选择所有具有权限的制造面板
 */
craftpanel.selectCraftPanel();
/**
 * 打开制造面板界面
 * @param {Object} options - 选项
 * @param {JournalEntry} options.panel - 制造面板
 * @param {string} options.mode - 打开模式，craft为制造，edit为编辑
 * @param {Actor} options.actor - 使用制造面板的角色
 * @returns {CraftPanelBlend | CraftPanelCook | CraftPanelForge | CraftPanelEnchant} - 制造面板
 */
craftpanel.openCraftPanel(options = {});
```

# 元素材料配置
这个界面用于定义各种元素属性，

# 调和界面

# 烹饪界面

# 锻造界面

# 附魔界面