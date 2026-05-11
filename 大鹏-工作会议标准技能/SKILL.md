---
name: 大鹏-工作会议标准技能
description: |
  翟猛老师专属会议文档生成技能。当用户发送会议录音文字、会议纪要需求、要求生成会议相关文档时触发本技能。
  本技能能够将会议录音文字转换为三份专业文档：
  1. 会议纪要（Word .docx格式）- 使用docx-js生成专业Word文档
  2. 各部门主要工作（HTML格式）- 含可视化时间轴、发言人摘要、任务分工表
  3. 向上级汇报PPT（.pptx格式）- 使用pptxgenjs生成专业演示文稿
  本技能生成内容遵循翟猛老师的专业培训师风格，语言专业、结构清晰、务实落地。
agent_created: true
---

# 大鹏-工作会议标准技能

## 技能概述

一键将会议录音文字转换为三份专业文档。输入录音文字，自动输出：
- **会议纪要** → Word文档（.docx）
- **各部门工作分工** → HTML网页（含可视化时间轴）
- **向上级汇报PPT** → PowerPoint文件（.pptx）

## 触发条件

当用户出现以下意图时触发本技能：
- 发送会议录音文字/转录文字
- 要求生成会议纪要、会议文档
- 提到"会议"、"纪要"、"分工"、"汇报PPT"等关键词
- 直接粘贴长段会议录音内容

## 输入要求

- **会议录音文字**（必需）：完整会议转录文字，或初步整理的会议记录
- **额外信息**（可选）：参会人员名单、会议主题背景等

---

## 完整执行流程

### Step 1: 接收与理解会议录音文字

仔细阅读用户提供的录音文字，提取：
- 会议主题和背景
- 参会人员及各自角色/部门
- 会议讨论的各个议题
- 各发言人核心观点
- 形成的各项决议
- 后续工作任务、责任人、监督人、完成时限
- 时间节点和推进计划

如果用户提供的是文件路径，先用 Read 工具读取。

### Step 2: 创建任务列表（TaskCreate）

创建以下任务跟踪进度：
1. 信息提取与分析
2. 生成会议纪要（Word .docx）
3. 生成各部门工作分工（HTML）
4. 生成汇报PPT（.pptx）
5. 交付三份文档

### Step 3: 生成文档一 — 会议纪要（Word .docx）

**⚠️ 必须是Word文档，不是HTML！**

#### 3.1 环境准备

```bash
cd <workspace> && npm list docx 2>/dev/null || npm install docx
```

> **踩坑记录**：npm 全局安装（`-g`）在 Node.js v24 下可能无法在项目目录 resolve，必须在项目目录下 `npm install docx` 本地安装。

#### 3.2 编写生成脚本 `create_docx.js`

参照下方「docx-js 完整模板」编写脚本，将提取的会议信息填入模板。

#### 3.3 执行生成

```bash
node create_docx.js
```

#### 3.4 docx-js 完整模板

以下为经过实战验证的完整代码模板，**直接复制并替换数据部分即可使用**：

```javascript
const fs = require("fs");
const {
  Document, Packer, Paragraph, TextRun, Table, TableRow, TableCell,
  Header, Footer, AlignmentType, LevelFormat, HeadingLevel,
  BorderStyle, WidthType, ShadingType, PageNumber, PageBreak
} = require("docx");

// ─── 配色常量（三份文档统一配色） ───
const NAVY = "1a5276";
const BLUE = "2980b9";
const GOLD = "f39c12";
const GREEN = "27ae60";
const DARK = "2c3e50";
const MID_GRAY = "7f8c8d";
const LIGHT_BLUE_BG = "eaf2f8";
const BORDER_COLOR = "e0e6ed";

// ─── 边框 ───
const thinBorder = { style: BorderStyle.SINGLE, size: 1, color: BORDER_COLOR };
const borders = { top: thinBorder, bottom: thinBorder, left: thinBorder, right: thinBorder };

// ─── 工具函数（直接复用） ───
function labelCell(text, width) {
  return new TableCell({
    width: { size: width, type: WidthType.DXA },
    shading: { fill: LIGHT_BLUE_BG, type: ShadingType.CLEAR },
    borders,
    margins: { top: 80, bottom: 80, left: 150, right: 150 },
    children: [new Paragraph({ children: [
      new TextRun({ text, bold: true, font: "Microsoft YaHei", size: 21, color: NAVY })
    ]})]
  });
}

function valueCell(text, width) {
  return new TableCell({
    width: { size: width, type: WidthType.DXA },
    borders,
    margins: { top: 80, bottom: 80, left: 150, right: 150 },
    children: [new Paragraph({ children: [
      new TextRun({ text, font: "Microsoft YaHei", size: 21, color: DARK })
    ]})]
  });
}

function sectionTitle(text) {
  return new Paragraph({
    spacing: { before: 300, after: 200 },
    children: [
      new TextRun({ text: "\u2588\u2588 ", font: "Microsoft YaHei", size: 22, color: BLUE }),
      new TextRun({ text, font: "Microsoft YaHei", size: 24, bold: true, color: NAVY })
    ]
  });
}

function topicTitle(text) {
  return new Paragraph({
    spacing: { before: 240, after: 120 },
    children: [new TextRun({ text, font: "Microsoft YaHei", size: 22, bold: true, color: DARK })]
  });
}

function bodyPara(runs) {
  if (typeof runs === "string") {
    runs = [new TextRun({ text: runs, font: "Microsoft YaHei", size: 21, color: DARK })];
  }
  return new Paragraph({ spacing: { after: 80 }, children: runs });
}

function boldLabel(label, text) {
  return bodyPara([
    new TextRun({ text: label, bold: true, font: "Microsoft YaHei", size: 21, color: DARK }),
    new TextRun({ text, font: "Microsoft YaHei", size: 21, color: DARK })
  ]);
}

function resolutionItem(num, text) {
  return new Paragraph({
    spacing: { before: 100, after: 100 }, indent: { left: 360 },
    children: [
      new TextRun({ text: `${num}. `, font: "Microsoft YaHei", size: 21, bold: true, color: GOLD }),
      new TextRun({ text, font: "Microsoft YaHei", size: 21, color: DARK })
    ]
  });
}

function actionItem(label, text) {
  return new Paragraph({
    spacing: { before: 80, after: 80 }, indent: { left: 360 },
    children: [
      new TextRun({ text: label, bold: true, font: "Microsoft YaHei", size: 21, color: "1e8449" }),
      new TextRun({ text, font: "Microsoft YaHei", size: 21, color: DARK })
    ]
  });
}

// ─── 页面设置 (A4) ───
const CONTENT_W = 9026;
const LABEL_W = 1800;
const VALUE_W = CONTENT_W - LABEL_W;

// ─── 【替换区域】填入实际会议数据 ───
const MEETING_TITLE = "会议副标题（如：XX项目讨论会）";
const HEADER_TEXT = "公司名 · 会议纪要";
const MEETING_DATE = "2026年X月X日";

// 信息表数据：[[标签, 值], ...]
const infoRows = [
  ["会议时间", "YYYY年M月D日 HH:MM - HH:MM"],
  ["会议地点", "XX会议室"],
  ["主 持 人", "姓名（职务）"],
  ["记 录 人", "姓名（职务）"],
  ["缺席人员", "无"],
  ["参会人员", "姓名1（部门）、姓名2（部门）、..."],
];

// 决议数据：["决议内容", ...]
const resolutions = [
  "第一条决议内容",
  "第二条决议内容",
];

// 行动项：[["标签：", "内容"], ...]
const actions = [
  ["部门A（姓名）：", "具体行动内容"],
];

// 议题讨论内容：使用 topicTitle() + boldLabel() + bodyPara() 组合
const discussionContent = [
  topicTitle("议题一：XXX"),
  boldLabel("发言人姓名", "发言要点摘要"),
  boldLabel("发言人姓名", "发言要点摘要"),
  topicTitle("议题二：XXX"),
  boldLabel("发言人姓名", "发言要点摘要"),
];

// ─── 构建文档 ───
const doc = new Document({
  styles: {
    default: { document: { run: { font: "Microsoft YaHei", size: 21, color: DARK } } },
    paragraphStyles: [
      { id: "Heading1", name: "Heading 1", basedOn: "Normal", next: "Normal", quickFormat: true,
        run: { size: 28, bold: true, font: "Microsoft YaHei", color: NAVY },
        paragraph: { spacing: { before: 360, after: 200 }, outlineLevel: 0 } },
      { id: "Heading2", name: "Heading 2", basedOn: "Normal", next: "Normal", quickFormat: true,
        run: { size: 24, bold: true, font: "Microsoft YaHei", color: DARK },
        paragraph: { spacing: { before: 240, after: 120 }, outlineLevel: 1 } },
    ]
  },
  sections: [{
    properties: {
      page: { size: { width: 11906, height: 16838 }, margin: { top: 1440, right: 1440, bottom: 1440, left: 1440 } }
    },
    headers: {
      default: new Header({ children: [new Paragraph({
        alignment: AlignmentType.RIGHT,
        children: [new TextRun({ text: HEADER_TEXT, font: "Microsoft YaHei", size: 16, color: MID_GRAY })]
      })] })
    },
    footers: {
      default: new Footer({ children: [new Paragraph({
        alignment: AlignmentType.CENTER,
        children: [
          new TextRun({ text: "— ", size: 16, color: MID_GRAY }),
          new TextRun({ children: [PageNumber.CURRENT], size: 16, color: MID_GRAY }),
          new TextRun({ text: " —", size: 16, color: MID_GRAY })
        ]
      })] })
    },
    children: [
      // 标题
      new Paragraph({ spacing: { before: 600, after: 60 }, alignment: AlignmentType.CENTER, children: [
        new TextRun({ text: "会 议 纪 要", font: "Microsoft YaHei", size: 36, bold: true, color: NAVY })
      ]}),
      new Paragraph({ spacing: { after: 200 }, alignment: AlignmentType.CENTER, children: [
        new TextRun({ text: MEETING_TITLE, font: "Microsoft YaHei", size: 22, color: MID_GRAY })
      ]}),
      // 分隔线
      new Paragraph({ spacing: { after: 300 }, border: { bottom: { style: BorderStyle.SINGLE, size: 6, color: NAVY, space: 1 } }, children: [] }),
      // 基本信息表
      new Table({
        width: { size: CONTENT_W, type: WidthType.DXA },
        columnWidths: [LABEL_W, VALUE_W],
        rows: infoRows.map(([label, value]) => new TableRow({ children: [labelCell(label, LABEL_W), valueCell(value, VALUE_W)] }))
      }),
      // 一、会议主题
      sectionTitle("一、会议主题"),
      bodyPara("【从录音中提取的会议主题描述】"),
      // 二、议题讨论内容
      sectionTitle("二、议题讨论内容"),
      ...discussionContent,
      // 三、决议事项
      sectionTitle("三、决议事项"),
      ...resolutions.map((t, i) => resolutionItem(i + 1, t)),
      // 四、下一步行动
      sectionTitle("四、下一步行动"),
      ...actions.map(([label, text]) => actionItem(label, text)),
      // 页脚
      new Paragraph({ spacing: { before: 400 }, border: { top: { style: BorderStyle.SINGLE, size: 3, color: BORDER_COLOR, space: 1 } }, children: [] }),
      new Paragraph({ spacing: { before: 200, after: 60 }, alignment: AlignmentType.CENTER, children: [
        new TextRun({ text: `记录人：${infoRows[3][1]}`, font: "Microsoft YaHei", size: 20, color: MID_GRAY })
      ]}),
      new Paragraph({ spacing: { after: 60 }, alignment: AlignmentType.CENTER, children: [
        new TextRun({ text: `整理日期：${MEETING_DATE}`, font: "Microsoft YaHei", size: 20, color: MID_GRAY })
      ]}),
      new Paragraph({ spacing: { after: 100 }, alignment: AlignmentType.CENTER, children: [
        new TextRun({ text: "本纪要经主持人审核确认后生效", font: "Microsoft YaHei", size: 20, color: MID_GRAY })
      ]}),
    ]
  }]
});

// ─── 输出 ───
const outputPath = "会议纪要_" + MEETING_DATE.replace(/[^0-9]/g, "").slice(0, 8) + ".docx";
Packer.toBuffer(doc).then(buffer => {
  fs.writeFileSync(outputPath, buffer);
  console.log("OK: " + outputPath);
}).catch(err => { console.error("ERROR:", err); process.exit(1); });
```

#### 3.5 docx-js 关键API注意事项（踩坑记录）

| 要点 | 正确写法 | 错误写法 |
|------|---------|---------|
| 表格填充 | `ShadingType.CLEAR` | `ShadingType.SOLID`（会黑屏） |
| 宽度单位 | `WidthType.DXA` | `WidthType.PERCENTAGE`（Google Docs错乱） |
| 表格双宽度 | `columnWidths` + 每个Cell的`width` 都要设置 | 只设一个会渲染异常 |
| 页码 | `new TextRun({ children: [PageNumber.CURRENT] })` | 直接写 `PageNumber.CURRENT` |
| 分隔线 | 在Paragraph上设 `border: { bottom: {...} }` | 用空表格做分隔线（会有最小高度） |
| npm安装 | `npm install docx`（项目目录下） | `npm install -g docx`（Node v24无法resolve） |

---

### Step 4: 生成文档二 — 各部门主要工作（HTML）

直接使用 Write 工具生成 HTML 文件。

#### 4.1 必须包含的5个部分

**第1部分：会议概况信息**
- 信息卡片式布局，包含时间/地点/主题/参会人员/主持人/记录人

**第2部分：各发言人主要发言**
- 按发言人或议题组织，提炼核心观点
- 用不同颜色区分不同部门发言人
- 保留有价值的建议和反对意见

**第3部分：形成的主要决议**
- 编号列表，每条决议清晰明确
- 可标注优先级

**第4部分：任务分工表**
| 编号 | 责任部门 | 任务内容 | 负责人 | 监督人 | 完成时限 |
|------|---------|---------|--------|--------|---------|
| 001 | XX部门 | 具体任务描述 | 姓名 | 姓名 | XX日前 |

**第5部分：时间轴工作安排**
- CSS可视化时间轴（竖线+圆点+卡片）
- 以时间为主线，标注各阶段关键节点和里程碑

#### 4.2 HTML样式要求

```css
/* 渐变色头部 */
background: linear-gradient(135deg, #2c5aa0, #4a7bc8);
/* 信息卡片 */
max-width: 1000px; border-radius: 8px; box-shadow;
/* 表格 */
深蓝表头白字，斑马纹交替行（#f8f9fa / #fff）
/* 时间轴 */
左侧竖线 + 圆点 + 右侧内容卡片
/* 字体 */
font-family: "Microsoft YaHei", "PingFang SC", sans-serif;
```

#### 4.3 交付方式

用 `preview_url` 预览 HTML 文件。

---

### Step 5: 生成文档三 — 向上级汇报PPT（.pptx）

#### 5.1 环境准备

```bash
cd <workspace> && npm list pptxgenjs 2>/dev/null || npm install pptxgenjs
```

#### 5.2 编写生成脚本 `create_pptx.js`

参照下方「pptxgenjs 完整模板」编写脚本。

#### 5.3 执行生成

```bash
node create_pptx.js
```

#### 5.4 pptxgenjs 完整模板

以下为经过实战验证的完整代码模板：

```javascript
const pptxgen = require("pptxgenjs");

const pres = new pptxgen();
pres.layout = "LAYOUT_16x9";
pres.author = "公司名称";
pres.title = "会议汇报标题";

// ─── 配色（与docx统一） ───
const C = {
  navy:   "1A3C5E",
  blue:   "2980B9",
  ice:    "EBF5FB",
  white:  "FFFFFF",
  dark:   "1C2833",
  gray:   "566573",
  lgray:  "F2F4F4",
  orange: "E67E22",
  green:  "27AE60",
  red:    "C0392B",
  gold:   "F39C12",
  purple: "8E44AD",
};

// ─── 辅助函数 ───
// 添加页面顶部深蓝色带
function headerBar(s, title) {
  s.addShape(pres.shapes.RECTANGLE, { x:0, y:0, w:10, h:0.8, fill:{color:C.navy}, line:{type:"none"} });
  s.addText(title, { x:0.8, y:0.1, w:8, h:0.6, fontSize:22, fontFace:"Microsoft YaHei", color:C.white, bold:true, margin:0 });
}

// ─── 【替换区域】填入实际数据 ───
const MEETING_TITLE = "会议标题";
const REPORTER = "汇报人姓名（职务）";
const MEETING_TIME = "YYYY年M月D日 HH:MM-HH:MM";
const MEETING_PLACE = "会议地点";

// ==================== SLIDE 1: COVER ====================
{
  let s = pres.addSlide();
  s.background = { color: C.navy };
  s.addShape(pres.shapes.RECTANGLE, { x:0, y:0, w:10, h:0.06, fill:{color:C.blue}, line:{type:"none"} });
  s.addShape(pres.shapes.RECTANGLE, { x:0.6, y:1.2, w:0.06, h:2.8, fill:{color:C.blue}, line:{type:"none"} });
  s.addText(MEETING_TITLE, { x:1.0, y:1.3, w:7.5, h:0.9, fontSize:36, fontFace:"Microsoft YaHei", color:C.white, bold:true, margin:0 });
  s.addText("会议汇报", { x:1.0, y:2.15, w:7.5, h:0.55, fontSize:24, fontFace:"Microsoft YaHei", color:C.blue, bold:true, margin:0 });
  s.addShape(pres.shapes.LINE, { x:1.0, y:2.78, w:4, h:0, line:{color:C.blue, width:2} });
  s.addText([
    { text: "汇报人：" + REPORTER, options:{ breakLine:true } },
    { text: "会议时间：" + MEETING_TIME, options:{ breakLine:true } },
    { text: "会议地点：" + MEETING_PLACE, options:{} },
  ], { x:1.0, y:3.05, w:6, h:1.1, fontSize:14, fontFace:"Microsoft YaHei", color:"B0BEC5", lineSpacing:26, margin:0 });
}

// ==================== SLIDE 2: AGENDA ====================
{
  let s = pres.addSlide();
  s.background = { color: C.white };
  headerBar(s, "报  告  提  纲");
  // agendaItems: [["编号","标题","说明"], ...]
  const agendaItems = [
    ["01", "会议概况", "时间、地点、参会人员"],
    ["02", "会议背景与目标", "召开原因和目的"],
    ["03", "核心讨论内容", "主要议题和观点"],
    ["04", "主要决议事项", "会议确定的决定"],
    ["05", "部门任务分工", "各部门工作任务"],
    ["06", "推进时间表", "后续工作计划"],
  ];
  agendaItems.forEach((it, i) => {
    const y = 1.1 + i * 0.72;
    s.addShape(pres.shapes.RECTANGLE, { x:0.8, y, w:8.4, h:0.62, fill:{color: i%2===0?C.ice:C.white}, line:{color:"D5DBDB",width:0.5} });
    s.addText(it[0], { x:0.9, y, w:0.7, h:0.62, fontSize:22, fontFace:"Arial", color:C.blue, bold:true, valign:"middle", align:"center", margin:0 });
    s.addText(it[1], { x:1.7, y, w:2.5, h:0.62, fontSize:16, fontFace:"Microsoft YaHei", color:C.dark, bold:true, valign:"middle", margin:0 });
    s.addText(it[2], { x:4.2, y, w:4.5, h:0.62, fontSize:13, fontFace:"Microsoft YaHei", color:C.gray, valign:"middle", margin:0 });
  });
}

// ==================== SLIDE 3+: 内容页 ====================
// 根据实际会议内容，按以下模式添加更多幻灯片：
// - 会议概况（信息表格 + 部门标签）
// - 会议背景与目标（左右双栏 + 数据卡片）
// - 核心讨论内容（2x2卡片矩阵）
// - 决议事项（编号列表）
// - 部门任务分工（可分2页，每页3个部门卡片）
// - 推进时间表（水平时间轴 + 阶段卡片）
// - CEO/领导强调要求（编号卡片）
// - 结语页（深蓝背景 + 金句 + 请领导指示）

// ==================== LAST SLIDE: CLOSING ====================
{
  let s = pres.addSlide();
  s.background = { color: C.navy };
  s.addShape(pres.shapes.RECTANGLE, { x:0, y:0, w:10, h:0.06, fill:{color:C.blue}, line:{type:"none"} });
  s.addShape(pres.shapes.RECTANGLE, { x:0, y:5.565, w:10, h:0.06, fill:{color:C.blue}, line:{type:"none"} });
  s.addText("请领导指示", { x:1, y:1.5, w:8, h:0.8, fontSize:32, fontFace:"Microsoft YaHei", color:C.white, bold:true, align:"center", margin:0 });
  s.addShape(pres.shapes.LINE, { x:3.5, y:2.38, w:3, h:0, line:{color:C.blue, width:2} });
  s.addText([
    { text: "汇报人：" + REPORTER, options:{ breakLine:true } },
    { text: "日期：" + MEETING_TIME.split(" ")[0], options:{} },
  ], { x:2.5, y:4.2, w:5, h:0.8, fontSize:14, fontFace:"Microsoft YaHei", color:"78909C", align:"center", lineSpacing:24, margin:0 });
}

// ==================== SAVE ====================
const outPath = "会议汇报_" + MEETING_TIME.replace(/[^0-9]/g, "").slice(0, 8) + ".pptx";
pres.writeFile({ fileName: outPath })
  .then(() => console.log("PPTX saved: " + outPath))
  .catch(err => { console.error("Error:", err); process.exit(1); });
```

#### 5.5 pptxgenjs 关键API注意事项（踩坑记录）

| 要点 | 正确写法 | 错误写法 |
|------|---------|---------|
| Shape引用 | `pres.shapes.RECTANGLE` | `ShapeType.RECTANGLE`（不存在） |
| Shape引用 | `pres.shapes.OVAL` | `pptxgen.ShapeType.OVAL` |
| Shape引用 | `pres.shapes.LINE` | `const ShapeType = pptxgen.ShapeType` |
| 无边框形状 | `line: { type: "none" }` | `line: { style: "none" }` |
| 形状填充 | `fill: { color: "1A3C5E" }` | `fill: "1A3C5E"` |
| 圆角矩形 | `rectRadius: 0.08` | `cornerRadius: 0.08` |
| 多行文字 | `{ text: "行1", options: { breakLine: true } }` | 在text里用 `\n` |
| npm安装 | `npm install pptxgenjs`（本地） | `npm install -g pptxgenjs`（Node v24问题） |

> **重要踩坑**：`pres.shapes` 是实例属性（在 `new pptxgen()` 之后才有），不是类级枚举。不要试图用 `const ShapeType = pptxgen.ShapeType` 这种写法，会报 undefined。

---

### Step 6: 交付

生成完毕后，按以下顺序交付：

1. **会议纪要**（.docx）→ `open_result_view`
2. **各部门工作分工**（.html）→ `preview_url`
3. **汇报PPT**（.pptx）→ `open_result_view`
4. **全部文件** → `deliver_attachments` 一次性交付所有三个文件

---

## 文件命名规范

| 文档 | 命名格式 | 示例 |
|------|---------|------|
| 会议纪要 | `会议纪要_YYYYMMDD.docx` | 会议纪要_20260509.docx |
| 各部门工作分工 | `各部门工作分工_YYYYMMDD.html` | 各部门工作分工_20260509.html |
| 汇报PPT | `会议汇报_YYYYMMDD.pptx` | 会议汇报_20260509.pptx |

日期取会议实际日期，无法确定则取当前日期。

## 统一配色方案（三份文档一致）

| 颜色角色 | 色值 | 用途 |
|---------|------|------|
| 主色 NAVY | `#1a5276` / `#1A3C5E` | 标题、表头、封面背景 |
| 辅色 BLUE | `#2980b9` | 装饰、圆点、标记 |
| 强调色 GOLD/ACCENT | `#f39c12` / `#E67E22` | 决议编号、重点标注 |
| 成功色 GREEN | `#27ae60` | 行动项、进度标记 |
| 正文 DARK | `#2c3e50` | 正文文字 |
| 辅助灰 MID_GRAY | `#7f8c8d` | 副标题、注释 |
| 浅蓝背景 | `#eaf2f8` | 信息表标签列 |
| 边框 | `#e0e6ed` | 表格边框 |

## 铁律

1. **会议纪要必须是Word文档**（.docx），不是HTML
2. **所有内容必须来源于录音文字**，严禁AI编造
3. **任务分工必须明确"谁干"和"谁监督"**
4. **时间轴必须标注具体日期和天数**
5. **三份文档配色保持一致**
6. **npm包在项目目录下本地安装**，不要全局安装
7. **生成后用 TaskUpdate 标记完成**，然后交付给用户
8. **交付后询问用户是否需要调整**

---
*本Skill由翟猛老师定制，用于高效生成会议相关文档。版本：3.0（2026-05-09，基于实战代码完善，含完整模板和踩坑记录）*
