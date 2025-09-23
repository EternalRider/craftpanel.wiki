Welcome to the craftpanel wiki!

本mod主要特色是使用元素属性作为合成需求（当然也可以使用特定物品）。

目前包含4种合成界面：调和、烹饪、锻造和附魔。

所有的元素属性均需要先由元素材料配置界面进行定义。

# 基础使用

所有的界面均为日志条目，且没有隐藏。

## 使用按钮

本mod在右侧界面的物品栏部分增加了制造面板按钮：

![1-1](https://github.com/EternalRider/craftpanel/blob/main/wiki/1-1.png)

GM点击后将显示：

![1-2](https://github.com/EternalRider/craftpanel/blob/main/wiki/1-2.png)

在这里可以创建元素材料配置界面以及各个合成界面，也可以进入合成界面的编辑状态。

如果选中了一个token，在进入合成界面的制作状态时默认使用该角色。

玩家点击后将显示：

![1-3](https://github.com/EternalRider/craftpanel/blob/main/wiki/1-3.png)

在这里可以查看各个至少具有“限制”级别权限的合成界面，选择后进入制作状态。

如果选中了一个token，在进入合成界面的制作状态时默认使用该角色。

## API

本mod也提供了api用于直接打开合成界面，从而用于宏栏或者物品宏等。

要访问这些函数，请使用`game.modules.get('craftpanel')?.api.<functionName>`

### openCraftPanelManager

这个函数即为GM用于查看、创建和编辑所有合成界面的界面。宏示例：
```
game.modules.get('craftpanel')?.api.openCraftPanelManager();
```

### selectCraftPanel

这个函数即为玩家用于查看和使用所有具有权限的合成界面的界面。宏示例：
```
game.modules.get('craftpanel')?.api.selectCraftPanel();
```

### openCraftPanel

这个函数用于直接打开指定的合成界面。
```
/**
 * 打开制造面板界面
 * @param {Object} options - 选项
 * @param {JournalEntry} options.panel - 制造面板
 * @param {string} options.mode - 打开模式，craft为制造，edit为编辑
 * @param {Actor} options.actor - 使用制造面板的角色
 * @returns {CraftPanelBlend | CraftPanelCook | CraftPanelForge | CraftPanelEnchant} - 制造面板
 */
game.modules.get('craftpanel')?.api.openCraftPanel(options = {});
```
宏示例：
```
let craftPanel = await fromUuid("JournalEntry.aKp6szdMZ1K2yVi6");
let options = {
  panel: craftPanel,
  mode: craft,
  actor: actor
};
game.modules.get('craftpanel')?.api.openCraftPanel(options);
```

### chooseImage

这个函数是一个用于从预设的大量图片中选择图片的界面。
```
/**
 * 选择图片
 * @param {string[] | {src: string, name: string}[]} images 选择的图片
 * @param {"edit" | "choose"} mode 模式
 * @param {Object} options 其他选项
 * @returns {Promise<string[] | {src: string, name: string}[] | false>}
 */
game.modules.get('craftpanel')?.api.chooseImage(images = [], mode = "choose", options = {});
```