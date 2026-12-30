行星贴图：Solar System Scope（INOVE），CC BY 4.0。基于 NASA 影像与高程数据。

素材页：https://www.solarsystemscope.com/textures/

授权：https://creativecommons.org/licenses/by/4.0/

说明：发布者表示，未测绘区域已作补全，颜色略增饱和；这些地图用于视觉展示，不是未经处理的科学观测原图。

改动：由 8K 原图（金星 4K，天王星、海王星 2K）缩小并转换为 WebP，没有改动地图内容。

- `4k/`：4096 × 2048，电脑上的完整贴图；天王星、海王星没有更大的公开版本，用 2K。
- `2k/`：2048 × 1024，手机与“轻量渲染”使用。
- `preview/`：1024 × 512，首屏即显示，完整贴图载入后替换。
- `thumbs/`：128 × 64，列表与资料面板。
- `saturn-ring.webp`：土星环沿半径方向的颜色与不透明度，由 8k_saturn_ring_alpha.png 取一行得到。

地球夜景灯光与云层也来自 Solar System Scope；云层只用作不透明度，叠加在地表之上并投下影子。每个文件的来源、尺寸与校验值见 `manifest.json`。
