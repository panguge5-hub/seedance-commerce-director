# Seedance 带货导演

面向即梦 Seedance 2.0 的 Codex 原生 AI 带货视频工作流。

它使用当前 Codex 语言模型创作文案与分镜，并在图片工具可用时调用 Codex 的图片生成/编辑能力处理人物和产品参考图。

## 功能

- 根据正脸参考图制作纯白背景人物标准图
- 无损提取产品，尽量保留产品材质、Logo和文字
- 提供4个亲和、真诚、有网感的文案方向
- 等待用户确认方向后再生成最终方案
- 生成约160字、30秒中文口播
- 输出上下两段各15秒的 Seedance 2.0 逐秒分镜提示词
- 保持人物、产品、服装、场景、光线和声音连续

## 安装

在 Codex CLI 中执行：

```bash
codex plugin marketplace add panguge5-hub/seedance-commerce-director
codex plugin add seedance-commerce-director@panguge5-hub
```

然后完全退出并重新打开 Codex，新建一个线程。

也可以打开 Codex 的 Plugins，选择 `Panguge5 Hub` 市场，再安装 `Seedance 带货导演`。

## 使用

在新线程中输入：

```text
@seedance-commerce-director 开始制作AI带货视频
```

准备以下资料：

- 明星或主角的清晰正脸参考图
- 产品参考图
- 产品名称
- 2—5个核心卖点
- 目标人群

可选资料：

- 主角气质
- 服装和拍摄场景
- 促单机制
- 必须出现或禁止出现的表达

## 工作流程

1. 生成纯净人物参考图和产品参考图。
2. 提供4个文案创意方向。
3. 用户选择、融合或修改方向。
4. 生成约160字完整口播。
5. 输出上下两段独立15秒 Seedance 2.0 提示词。
6. 根据反馈局部修改文案、动作、场景或镜头。

## 注意事项

- 图片生成和编辑能力取决于使用者当前 Codex 版本、账号和可用工具。
- 产品图上的文字和Logo请在生成后人工核对。要求绝对准确时，应优先使用原图抠图换背景，而不是重绘产品表面。
- 使用可识别的真实人物形象制作商业内容前，请确认已获得必要授权。

## 仓库结构

```text
.agents/plugins/marketplace.json
plugins/seedance-commerce-director/
├── .codex-plugin/plugin.json
├── assets/
└── skills/seedance-commerce-director/
    ├── SKILL.md
    ├── agents/openai.yaml
    ├── assets/
    └── references/
```

## 作者

GitHub：[@panguge5-hub](https://github.com/panguge5-hub)
