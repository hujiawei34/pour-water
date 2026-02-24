# 使用 Cocos Creator 制作倒水动画并导出微信小游戏

## 1. 环境准备
- 安装最新 LTS 版 Cocos Creator（3.x 建议）与微信开发者工具。
- 准备 PNG/SVG 水瓶、液体、多彩方块等素材，确保透明背景。
- 在微信公众平台获取小游戏 AppID，并在 Cocos Creator 的 Project Settings 中填好 `WeChat Mini Game` 相关字段。

## 2. 创建项目与场景
1. 打开 Creator，`Dashboard -> New Project -> 2D` 创建工程，例如 `PourWater`。
2. 在 `assets/` 下建立 `textures/`、`prefabs/`、`scripts/` 等目录，将水瓶与液体贴图导入 `textures/`。
3. 打开默认场景 `assets/scene/main.scene`，在层级管理器中新建一个 `Canvas`（若默认已存在则复用），设置参考分辨率（例如 750x1334）。

## 3. 构建水瓶与液体 Prefab
1. 新建空节点 `Bottle`，作为 prefab 母体，并调整锚点到瓶底（`AnchorY = 0`）方便旋转。
2. `Bottle` 下添加 `Sprite` 节点绘制瓶子外壳，可使用 9-slice 拉伸保持瓶口比例。
3. 添加子节点 `LiquidMask`（组件 `Mask`），再在其下添加多个 `LiquidLayer` 节点，每个套 `Sprite` 并设置不同颜色；通过修改 `LiquidLayer` 的 `height`/`position` 模拟液面高低。
4. 将 `Bottle` 拖入 `prefabs/`，后续布置关卡直接实例化。

## 4. 编写控制脚本
- 在 `scripts/` 中创建 `BottleController.ts`，暴露方法 `pourTo(targetBottle, amount)`，内部使用 `tween` 控制旋转与液体高度；将脚本挂载到 `Bottle` prefab。
- 再创建 `GameController.ts`，维护瓶子数组、关卡数据与输入状态；在场景 `Canvas` 节点上绑定该脚本，并在 `onLoad` 中实例化多个瓶子 prefab，摆放在两行网格上。

## 5. 制作倒水动画
1. **倾斜动作**：在 `BottleController` 中用 `tween(this.node).by(0.2, { angle: -40 })` 让瓶子指向目标，再 tween 回 0°。
2. **液面下降/上升**：同时对源瓶的 `LiquidLayer` 执行高度 tween；目标瓶相应增加并更改父节点。
3. **水流特效**：在两瓶之间生成 `WaterStream` 节点（细长 sprite 或粒子），设置 `Tween` 改变透明度与缩放，模拟水流过渡。
4. 动画播放中禁用交互，待 Promise/回调完成后恢复输入并触发状态检查（是否所有瓶子同色）。

## 6. UI/交互
- 使用 `Button` 或监听 `Node` 的 `touchend`，实现“选择源瓶 -> 选择目标瓶”的操作，高亮当前选中瓶子。
- 添加“撤销”“提示”按钮：为操作历史维护栈，回退时反向调用 `pour`。
- 在场景内放置关卡指示、剩余操作步数等 UI 节点。

## 7. 构建与调试微信小游戏
1. 打开 `Project -> Project Settings -> Build`，选择 `WeChat Mini Game`，配置 `Game Name`、`AppID`、资源压缩等信息。
2. 进入 `Project -> Build...`，新增 WeChat 构建任务，勾选 `Use open data context`（如需要排行榜），点击 Build。
3. 构建完成后，Creator 会在 `build/wechatgame/` 下生成小游戏包。
4. 打开微信开发者工具，选择“小游戏”，导入该目录，填写 AppID，开启本地调试、真机预览。
5. 调试通过后，即可在微信平台提交审核；如要继续导出 H5/原生 App，只需在 Build 面板切换目标平台，重复构建流程。

## 8. 迭代建议
- 若追求真实液体效果，可在 `LiquidLayer` 使用自定义 shader 或 `sp.Skeleton` 播放制作好的动画。
- 利用 `Asset Bundle` 管理关卡与皮肤资源，减小游戏首包体积。
- 在微信小游戏环境中测试不同机型性能，必要时开启帧率显示与性能分析，调整贴图尺寸、节点数量。
