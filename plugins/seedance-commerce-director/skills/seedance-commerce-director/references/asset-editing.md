# 纯净参考素材生成规范

## 人物图

将上传的正脸图作为唯一身份参考，执行图片编辑而非从零创造相似人物。

编辑目标：

- 保持人物身份、原始面部辨识度和真实年龄。
- 精确保留骨骼结构、颅面比例、眼间距、眉眼形状、鼻梁、鼻翼、唇形、耳朵、脸型及下颌线几何形状。
- 保持肤色、发际线、发型和真实皮肤纹理。
- 正面看镜头，头部端正，肩颈放松。
- 自然站姿，双臂向下、双手自然下垂；不抱臂、不插兜、不遮挡躯干。
- 胸部以上特写，人物居中，双肩完整。
- 纯白无缝背景，均匀柔和正面光，高分辨率。

负面约束：

- 不美化、不磨皮、不瘦脸、不放大眼睛、不幼化。
- 不改变年龄、性别、五官比例、骨骼结构或表情习惯。
- 不增加首饰、道具、文字、水印、边框或额外人物。
- 不裁切下颌、头顶或肩部。

图片编辑提示语核心：

> Preserve the exact identity from the uploaded reference. Keep the original craniofacial geometry, inter-eye distance, jawline, age, skin texture, hairline and hairstyle. Do not beautify or rejuvenate. Edit only pose, framing, lighting and background.

## 产品图

产品必须采用“主体提取 + 背景替换”思路，避免重新设计。

编辑目标：

- 完整单独提取产品，移除人物、手部、桌面、道具和原背景。
- 保持原始造型、角度、比例、厚度、颜色、材质、纹理、反光、透明部件、接口、按键与所有细节。
- 产品居中，四周留均匀安全空间，不裁切、不变形。
- 纯白无缝背景；仅保留极轻微自然接触阴影。

最高优先级约束：

- 品牌名称、Logo、中文、英文、数字、型号、标签和包装信息保持原样。
- 不重绘、不补写、不翻译、不纠错、不模糊、不虚构产品文字。
- 不增加不存在的部件，不修改产品色彩和材质。

图片编辑提示语核心：

> Extract the original product pixels and replace only the background with pure white. Preserve every logo, letter, number, label, color, material, reflection and structural detail exactly as shown. Do not redraw or regenerate the product surface.

## 输出与核验

- 分别输出人物图和产品图，不拼图。
- 展示图片后，只要求用户检查身份、姿态、边缘和产品文字。
- 若生成式编辑导致产品文字变化，立即改用非生成式抠图思路；不要继续用不同提示词反复重绘文字。
