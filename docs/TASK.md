# TASK — Redesign README in 靜謐 × 文人 · 西城閒人 Style

> 本文件为一次性任务指令。请严格按「执行步骤」操作，不要自由发挥文案。
> 使用前请将 `` 占位符替换为仓库实际内容。
> 完成后删除本文件或移至 `docs/` 留档皆可。

---

## 〇 角色与目标

你是一名熟悉 Git、Markdown、文件系统的执行型 Agent。目标：将仓库根目录 `README.md` **整体替换**为下文「§1 README 成品」所给内容；并在 `docs/assets/` 下创建素材占位文件（见「§2 素材清单」）。最后按「§3 提交」给出 commit。

---

## 〇 风格规则（仅供校验产出，不需再次创作）

- 全文繁体中文，技术名词与路径保留英文。
- 底色宣纸白 `#F4EFE3`，主墨 `#141414`，唯一点缀色朱砂 `#9C2A2A`。
- 章节名取单字或双字（如：序 · 器 · 案 · 法 · 问），按仓库主题自行定义。
- 项目/工具编号用汉字（〇一 至 一二 等）。
- 徽章统一 `flat-square` 单色。
- 全文仅允许 `—` `·` `※` `✦` 与一枚朱印 SVG，禁用彩色 emoji。
- FAQ 用 `<details>` 折叠，文体取浅文言。
- 页脚落款「西城閒人 · 識」。

---

## §1 README 成品（请整体覆盖 `README.md`）

> **使用说明**：将下方所有 `` 替换为仓库实际内容后再交给 Agent 执行。

````markdown
<div align="center"><br><br>

<img src="docs/assets/banner-xicheng.png" alt="<REPO_NAME>" width="720"/>

<br><br>

# <PROJECT_TITLE_CN>

<sub><PROJECT_SUBTITLE_EN></sub>

<br>

<sub>― <TAGLINE_PART1> ―</sub>
<sub><TAGLINE_PART2></sub>

<br>

<BADGES_PLACEHOLDER>

<br>

<sub><NAV_LINKS></sub>

<br><br>

<img src="docs/assets/seal-xicheng.svg" alt="西城閒人" width="56"/>

<br></div>

---

## <SECTION_1> <a id="<SECTION_1_ID>"></a>

<SECTION_1_CONTENT>

<br>

## <SECTION_2> <a id="<SECTION_2_ID>"></a>

<sub>※ <TABLE_NOTE></sub>

| <COL_1> | <COL_2> | <COL_3> | <COL_4> |
|---|---|---|---|
| 〇一 | <ITEM_1_NAME> | <ITEM_1_DESC> | <ITEM_1_ENV> |
| 〇二 | <ITEM_2_NAME> | <ITEM_2_DESC> | <ITEM_2_ENV> |
| …   | …             | …       | …       |

<br>

## <SECTION_3> <a id="<SECTION_3_ID>"></a>

| <COL_A> | <COL_B> | <COL_C> |
|---|---|---|
| <ROW_1_A> | <ROW_1_B> | <ROW_1_C> |
| <ROW_2_A> | <ROW_2_B> | <ROW_2_C> |

<br>

## <SECTION_4> <a id="<SECTION_4_ID>"></a>

```bash
# macOS / Linux
curl -fsSL <INSTALL_URL_SH> | bash
```

```powershell
# Windows
iwr -useb <INSTALL_URL_PS1> | iex
```

<sub>※ <INSTALL_NOTE></sub>

<br>

### 环境变量

```ini
<ENV_KEY_1>=xxxxxxxx
<ENV_KEY_2>=xxxxxxxx
```

<sub>※ `.env` 已入 `.gitignore`，密钥不可付梓。</sub>

<br>

### 前置依赖

| 依 | 所需 | 取之之法 |
|---|---|---|
| <DEP_1> | <DEP_1_SCOPE> | <DEP_1_HOW> |
| <DEP_2> | <DEP_2_SCOPE> | <DEP_2_HOW> |

<br>

### 自订

<CUSTOMIZATION_CONTENT>

<br>

## <SECTION_5> <a id="<SECTION_5_ID>"></a>

<details>
<summary><FAQ_1_Q></summary>
<br><FAQ_1_A>
</details>

<details>
<summary><FAQ_2_Q></summary>
<br><FAQ_2_A>
</details>

<br>

---

<div align="center">

<img src="docs/assets/seal-xicheng.svg" alt="西城閒人" width="48"/>

<br>

<sub><FOOTER_LINE_1></sub>
<br><sub>西城閒人 · 識</sub>
<br><sub><LICENSE> © <YEAR> ・ <AUTHOR></sub>

</div>
````

---

## §2 素材清单（请在 `docs/assets/` 下创建）

### 2.1 `docs/assets/banner-xicheng.png`

- **用途**：README 顶部横幅
- **尺寸**：1440 × 420 px
- **占位方式**：创建 1×1 米白 PNG 占位，待后续替换
- **生成提示词**（供 image model 使用）：

> traditional Chinese washi/xuan paper background, aged ivory #F4EFE3 texture with subtle fibers, vertical calligraphy "<PROJECT_TITLE_CN>" in deep sumi ink at upper-left, slender shoujin script horizontal subtitle "<TAGLINE>" at right, vast empty negative space in the center, a single cinnabar-red #9C2A2A square seal "西城閒人" at lower-right with slight -3° tilt, museum-quality, ultra minimal, no extra elements, 4k

### 2.2 `docs/assets/seal-xicheng.svg`

- **用途**：页首与页尾的朱印
- **尺寸**：256 × 256 px（SVG 可缩放）
- **内容**：朱砂方印一枚，刻「西城閒人」四字，两行两字布局
- **颜色**：fill: `#9C2A2A`，描边 4px，圆角 2px，旋转 -3°
- **占位 SVG**（可直接写入文件）：

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 256 256">
  <rect x="8" y="8" width="240" height="240" rx="6"
        fill="none" stroke="#9C2A2A" stroke-width="10"
        transform="rotate(-3 128 128)"/>
  <text x="128" y="118" text-anchor="middle"
        font-family="serif" font-size="64" font-weight="700"
        fill="#9C2A2A" transform="rotate(-3 128 128)">西城</text>
  <text x="128" y="200" text-anchor="middle"
        font-family="serif" font-size="64" font-weight="700"
        fill="#9C2A2A" transform="rotate(-3 128 128)">閒人</text>
</svg>
```

### 2.3 `docs/assets/demo.gif`（可选）

- **用途**：演示安装/使用过程
- **尺寸**：720 宽，帧率 12–15 fps，时长 ≤ 15 s
- **占位方式**：创建同名空文件即可

---

## §3 提交

### 执行步骤

1. 创建目录 `docs/assets/`（若不存在）。
2. 依 §2 创建素材占位文件。
3. 用 §1 内容整体覆盖 `README.md`（保留 BOM-free UTF-8）。
4. `git add -A`。
5. Commit message：

```
docs: redesign README in seihitsu × literati style, signed by 西城閒人
```

### 完成后输出三件事

1. **修改文件列表**
2. **`git diff --stat`**
3. **一段不超过 80 字的中文验收说明**

---

## 严禁事项

- 改动配色（#F4EFE3 / #141414 / #9C2A2A）
- 新增彩色 emoji
- 改动徽章样式（flat-square）
- 改动 commit message
- 落款必须为「西城閒人 · 識」
