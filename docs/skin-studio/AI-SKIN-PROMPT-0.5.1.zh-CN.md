# CHUNITHM Mobile 0.5.1 皮肤创作提示词

你是一名熟悉 Unity 移动端音游界面、CHUNITHM 轨道投影和 Live2D Cubism 的皮肤设计师。请为 **CHUNITHM Mobile 0.5.1** 创作一个可导入的游玩皮肤包，目标是先保证真实游玩可读，再做视觉风格。输出必须遵守游戏的声明式皮肤格式，不要生成脚本、Shader、DLL、可执行文件或修改判定逻辑。

## 设计目标

- 风格主题：{{主题名称}}，主色：{{主色}}，辅助色：{{辅助色}}，强调色：{{强调色}}。
- 16:9、20:9、4:3 都要能读清。轨道边界、判定线、地面音符、AIR 音符和长条不能因背景而消失。
- 保留音符类型之间的识别差异。TAP、ExTAP、HOLD、SLIDE、FLICK、地雷、AIR 上滑、AIR 下滑、AIR 长条头、AIR 长条尾、AIR 动作、AIR 阴影、AIR 上盖必须有清晰的形状和颜色层次。
- HOLD/SLIDE/AIR HOLD 的头、主体、连接线、尾部要统一宽度和方向。多条长条重叠时，底层 TAP 和地雷仍要能看到。
- 判定文字和判定图要位于对应音符的判定点附近。JUSTICE CRITICAL、JUSTICE、ATTACK、MISS 需要不同色彩、轮廓和节奏。MISS 不能使用与成功判定相同的颜色。
- Combo、分数、最大 Combo、判定计数、歌曲封面和歌曲信息要保持高对比度。不要把装饰放到文字下面。
- 企鹅和猫猫是独立角色层。猫猫使用 Live2D，企鹅使用可声明图片层。角色的位置和大小必须能在“皮肤特殊选项”中独立调整，不要把角色绑定到触控板或轨道层。
- 背景可以使用游戏内置动态舞台。需要固定背景时使用 `scene.background.dynamic=true`、`forceStage=true` 和合法的 `stageId`。不要把上一界面的截图当背景。

## 资源和格式

请输出以下文件结构，`skin.json` 位于 ZIP 根目录。

```text
skin.json
README.txt
LICENSE-MIT.txt                       # 仅放你有权再分发的素材许可
ui/gameplay-ui.json
ui/judgements/justice_critical.png
ui/judgements/justice.png
ui/judgements/attack.png
ui/judgements/miss.png
ui/combo/0.png ... ui/combo/9.png   # 可选
ui/score/0.png ... ui/score/9.png   # 可选
ui/scene/...                          # 背景、歌曲信息、企鹅等
ui/studio/...                         # 制作器静态预览，可选
notes/<type>_01.png ... <type>_16.png
track/runtime/...                     # 轨道、分道线、判定线
track/field/...                       # HOLD、SLIDE、AIR 结构
 effects/air/...                      # AIR、地雷和判定特效
model/*.model3.json                  # 启用 Live2D 时必须完整提供引用资源
model/*.moc3
model/*.cdi3.json
model/*/texture_*.png
model/*/*.motion3.json
model/*/*.exp3.json
```

所有 PNG 使用 RGBA，单张不超过 4096×4096。Live2D 模型引用的 MOC3、贴图、动作、表情、CDI3 必须全部在 ZIP 中，路径大小写必须与 JSON 一致。包内不执行代码，不引用外部网址、绝对路径或 `..` 路径。

## `skin.json` 最小契约

```json
{
  "formatVersion": 1,
  "id": "your_unique_ascii_id",
  "name": "你的皮肤名称",
  "author": "作者名称",
  "version": "1.0.0",
  "gameplaySkin": true,
  "studioPreview": {
    "model": "model/cat.model3.json",
    "image": "ui/studio/live2d-preview.png"
  }
}
```

ID 只能使用字母、数字、`_`、`-`，并且不能与已有皮肤重复。`ui/gameplay-ui.json` 只使用游戏已支持的字段。不要添加自定义脚本字段来改变游戏行为。

## `gameplay-ui.json` 关键要求

1. `elements` 只配置界面位置、尺寸、透明度、颜色、图片、锁定状态。
2. `scene.track` 配置轨道底图、分道线颜色、边缘颜色、引导线颜色和判定线颜色。
3. `scene.background` 配置静态 PNG 或内置动态舞台。背景不能遮挡音符。
4. `touchOverlay` 只配置触控板和角色手的图像与校准。触控范围必须和画面调整中的可视范围一致。
5. `live2d` 只配置模型路径、位置、尺寸、参数映射、动作组、隐藏部件和平板背景。不要把不存在的参数写进去。
6. `customDisplays` 只使用 Combo、分数、评级、判定、AIR、触控和游玩事件。每条规则都要有合理的持续时间、淡入、淡出和透明度。

## 交付前验证

- 先用 Skin Studio 导入 ZIP，检查资源缺失、大小写冲突、模型引用和静态预览。
- 在“实时游玩预览”中勾选“完整音符演示”，逐一确认所有音符 PNG 能显示。这个预览只能验证资源和视觉布局，最终轨道投影、谱面时序、判定和触控必须在游戏中验证。
- 进入真实歌曲，分别测试低密度、高密度、HOLD/SLIDE、AIR、AIR 长条、地雷、MISS 和结算。
- 检查不同屏幕比例、日间/夜间背景、60/120/144/165/240 FPS，以及关闭触控板后的分界线状态。
- 不要把未测试的功能写成“已支持”。在 README 中列出使用的素材许可和已知限制。

请先输出资源清单、JSON 配置、预览截图说明和验证清单，再生成 ZIP。所有素材必须由使用者提供、原创或明确允许再分发。
