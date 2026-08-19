# Graphic Plant Totems


根据具体植物名称或植物照片，对植物的叶片、枝干与生长形态进行图形化重构，以高对比色彩和手绘肌理，生成鲜明而富有生命力的植物插画。


## 效果预览

### 文字输入：仙洞龟背竹

<table>
  <tr>
    <th width="33%">输入</th>
    <th width="33%">抽象模式</th>
    <th width="33%">具象模式</th>
  </tr>
  <tr>
    <td align="center"><strong>仙洞龟背竹</strong></td>
    <td><img src="examples/text-abstract.png" alt="仙洞龟背竹抽象模式" width="100%"></td>
    <td><img src="examples/text-concrete.png" alt="仙洞龟背竹具象模式" width="100%"></td>
  </tr>
</table>

### 图片输入

<table>
  <tr>
    <th width="33%">植物形态参考</th>
    <th width="33%">抽象模式</th>
    <th width="33%">具象模式</th>
  </tr>
  <tr>
    <td><img src="examples/reference-img.png" alt="植物形态参考图" width="100%"></td>
    <td><img src="examples/img-abstract.png" alt="图片输入抽象模式" width="100%"></td>
    <td><img src="examples/img-concrete.png" alt="图片输入具象模式" width="100%"></td>
  </tr>
</table>

---



## 视觉语言

1. **图腾式单株**：植物与容器正面、完整、居中呈现，形成可独立识别的徽章或平面雕塑。
2. **重复器官模块**：叶、花、果与种荚由少量母版重复、镜像、旋转或弯曲，建立强烈节奏。
3. **装配式生长**：粗壮枝干、清楚节点、套环与插接关系取代自然枝条的随机细碎感。
4. **民艺式天真造型**：保留手工的不规整、略带超现实的比例和直率的几何概括，但不退回儿童涂鸦。
5. **角色化对比色**：主体、结构、容器和内部标记各自承担色彩角色，以反常但协调的综合色关系形成系列感。
6. **干性平版触感**：暖象牙纸底、哑光色块、细暖轮廓、干铅笔颗粒和轻微套印偏差共同取代写实光影。

---


## 两种模式

- **抽象模式（默认）**：把植物器官强烈模块化，并映射到受控的图腾构图家族；强调节奏、轮廓与装配关系。
- **具象模式（明确指定）**：保留更多植物诊断特征和原生生长方向，同时继续使用相同的图形构造、色彩和印刷语言。

照片只作为植物形态依据。原房间、支架、手、花盆、摄影视角、光线和物体摆放不会被保留。

---

## 安装方式

```text
git clone --depth 1 https://github.com/qianyuning/graphic-plant-totems.git ~/.codex/skills/graphic-plant-totems
```

---


## 使用方式

抽象模式为默认模式：

```text
用 $graphic-plant-totems 画仙洞龟背竹。
```

明确指定具象模式：

```text
用 $graphic-plant-totems 的具象模式画仙洞龟背竹。
```

使用植物照片：

```text
用 $graphic-plant-totems 根据这张植物照片分别生成抽象模式和具象模式。
```

只需要提示词时，请明确说明“仅输出 Prompt，不生图”。

---


## 输出内容

- 植物身份和需要保留的关键形态
- Abstract Mode 或 Concrete Mode
- 完整 Variation Recipe
- 实际提交给 ImageGen 的提示词
- 最终方形插画
- 简短质量检查与保存路径

 ---


## 目录结构

```text
graphic-plant-totems/
├── SKILL.md
├── README.md
├── LICENSE
├── .gitignore
├── agents/
│   └── openai.yaml
├── examples/
│   ├── reference-img.png
│   ├── text-abstract.png
│   ├── text-concrete.png
│   ├── img-abstract.png
│   └── img-concrete.png
└── references/
    ├── style-model.md
    ├── variation-library.md
    ├── color-engine.md
    └── concrete-mode.md
```

---


## 质量边界

- 输入必须包含可识别的植物名称或植物照片，不以纯情绪主题替代植物身份。
- 抽象模式不得追随照片原布局；具象模式不得退回摄影或自然主义植物图谱。
- 不生成透视、渐变、写实光影、环境场景、真实花盆、文字、标签、签名、水印或边框。
- 不以复现某位艺术家的某件具体作品为目标。

---


## 灵感来源与独立性声明

本项目的建立源于个人对韩国艺术家 Taehyoung Jeon 植物插画创作的视觉研究。

Skill 将该艺术风格转化为一套独立的植物插画生成方法。其目标是生成新的植物构图，而非复制任何一件具体作品。

本项目为独立、非官方项目，与 Taehyoung Jeon 不存在隶属、合作、赞助、认可或授权关系。本仓库不收录或再分发艺术家的原始作品；艺术家原作的相关权利仍归艺术家及相应权利人所有。

艺术家网站：https://marimarijeon.com/

如您认为本仓库存在版权问题，请直接联系仓库维护者，可在必要时删除相关内容或下架整个仓库。

---


## License

本项目以 [MIT License](LICENSE) 发布。该许可适用于本仓库原创的 Skill 指令、配置与说明文字，不授予任何第三方艺术作品、姓名、商标或外部链接内容的使用权。
