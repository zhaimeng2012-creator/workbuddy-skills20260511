---
name: content-distribution-workflow
description: >
  文案分发工作流技能。输入原始文案，AI自动生成适配小红书、公众号、短视频（3-5分钟）三个平台的版本，
  经过专家审核通过后交给运营团队分发，不通过则返回修改（对话式确认具体修改部分），
  实现"输入→生成→审核→分发/修改"的完整闭环。
trigger:
  - "文案分发"
  - "帮我分发文案"
  - "生成多平台文案"
  - "文案多平台适配"
  - "把这段文案改成多平台版本"
  - 用户输入"原始文案"+ 要求生成多平台版本
output_format:
  xiaohongshu: "HTML格式，卡片式排版，适配手机端，带话题标签和emoji"
  gongzhonghao: "HTML格式，专业排版，含标题/导语/正文/结尾互动"
  video_script: "Word文档（.docx格式），含5列表格，3-5分钟时长"
  distribution_plan: "HTML格式，含发布渠道、负责人、时间轴"
version: "1.0.0"
metadata:
  clawdbot:
    emoji: "📢"
    category: "内容创作"
agent_created: true
---

# 文案分发工作流技能

## 技能目标

为翟猛老师提供标准化的文案分发工作流。用户输入原始文案，系统自动完成从多平台改写、专家审核到运营分发的全流程，支持条件分支（通过/不通过）和迭代优化循环。

---

## 完整工作流（6个步骤）

### 步骤1：接收与理解原始文案

**目标**：读取用户提供的原始文案，提取关键信息

**执行方法**：
1. 读取用户提供的原始文案（直接输入或文件）
2. 提取关键信息：
   - 主题：文案核心议题
   - 目标受众：面向哪些人群
   - 核心卖点：最想传达的信息
   - 字数要求：各平台预期字数
3. 如信息不足，使用 `AskUserQuestion` 询问用户

**信息提取模板**：
```markdown
## 文案信息确认

- **主题**：[从文案中提取]
- **目标受众**：[从文案中推断]
- **核心卖点**：[最想传达的信息]
- **文案风格**：[专业/轻松/情感/幽默]

是否准确？如需修改请告诉我。
```

**输出要求**：
- 向用户确认提取的信息是否准确
- 允许用户补充或修正
- 确认后进入下一步

---

### 步骤2：AI生成三平台版本

**目标**：根据各平台特点，生成适配的三个版本

**并行生成**（使用 Agent 工具创建子代理）：

#### 2.1 小红书版本

**平台特点**：
- 字数：300-800字
- 风格：轻松、亲切、emoji丰富
- 结构：吸引人的标题 + 正文 + 话题标签

**生成要求**：
1. **标题设计**：必须包含钩子（数字/反问/emoji）
2. **正文节奏**：
   - 开头3行必须抓人（冲突/悬念/共鸣）
   - 段落短小（每段不超过3行）
   - 适当使用emoji增强可读性（🎯🔥💡✅）
3. **话题标签**：文末添加5-10个相关话题（#话题名）
4. **互动引导**：结尾提问，引导评论

**输出格式**：HTML格式（卡片式排版，适配手机端）

**HTML模板**：
```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>小红书文案_[关键词]</title>
    <style>
        * { margin:0; padding:0; box-sizing: border-box; }
        body { max-width: 680px; margin:0 auto; padding: 20px 16px; font-family: 'Microsoft YaHei', sans-serif; background: #fff5f5; color: #2c2c2c; line-height: 1.8; }
        .card { background: #fff; border-radius: 12px; padding: 24px 20px; box-shadow: 0 2px 12px rgba(0,0,0,0.06); }
        h1 { font-size: 20px; color: #e74c3c; margin-bottom: 16px; line-height: 1.6; }
        .content { font-size: 15px; line-height: 1.8; }
        .content p { margin-bottom: 12px; }
        .tags { margin-top: 20px; padding-top: 16px; border-top: 1px solid #eee; }
        .tag { display: inline-block; background: #fff0f0; color: #e74c3c; padding: 4px 10px; border-radius: 20px; font-size: 13px; margin: 4px 4px 4px 0; }
        .interaction { margin-top: 20px; background: #f8f9fa; padding: 12px 16px; border-radius: 8px; font-style: italic; color: #666; }
        @media (max-width: 680px) { body { padding: 12px 10px; } .card { padding: 16px 14px; } h1 { font-size: 18px; } }
    </style>
</head>
<body>
<div class="card">
    <h1>[标题带emoji]</h1>
    <div class="content">
        <p>[正文段落1]</p>
        <p>[正文段落2]</p>
        <p>[正文段落3]</p>
    </div>
    <div class="tags">
        <span class="tag">#话题1</span>
        <span class="tag">#话题2</span>
        <span class="tag">#话题3</span>
    </div>
    <div class="interaction">
        [结尾互动问题]
    </div>
</div>
</body>
</html>
```

#### 2.2 公众号版本

**平台特点**：
- 字数：800-1500字
- 风格：专业、深度、结构化
- 结构：标题 + 导语 + 正文（含小标题）+ 结尾互动

**生成要求**：
1. **标题设计**：专业且吸引人（数字/反问/痛点）
2. **导语**：前100字概括全文核心价值
3. **正文节奏**：
   - 每300-400字设置一个小结
   - 使用2-3个小标题分割
   - 段落不超过4行
4. **金句标注**：核心观点用**加粗**或<mark>高亮</mark>
5. **结尾互动**：引导关注+留言互动

**输出格式**：HTML格式（专业排版）

**HTML模板**：
```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>公众号文案_[关键词]</title>
    <style>
        * { margin:0; padding:0; box-sizing: border-box; }
        body { max-width: 680px; margin:0 auto; padding: 24px 20px; font-family: 'Microsoft YaHei', sans-serif; background: #fafafa; color: #2c2c2c; line-height: 1.9; }
        .card { background: #fff; border-radius: 12px; padding: 28px 24px; box-shadow: 0 2px 12px rgba(0,0,0,0.06); }
        h1 { font-size: 22px; text-align: center; color: #1a1a1a; margin-bottom: 20px; line-height: 1.5; }
        .intro { background: #f8f9fa; padding: 16px; border-radius: 8px; margin-bottom: 24px; color: #555; font-size: 14px; line-height: 1.8; }
        .section-title { font-size: 17px; font-weight: bold; color: #333; margin: 24px 0 12px; padding-left: 10px; border-left: 3px solid #1a5276; }
        .highlight { color: #e74c3c; font-weight: bold; }
        mark { background: #fff3cd; padding: 2px 4px; border-radius: 3px; }
        .interaction { margin-top: 32px; padding-top: 20px; border-top: 1px solid #eee; text-align: center; color: #666; }
        @media (max-width: 680px) { body { padding: 16px 12px; } .card { padding: 20px 16px; } h1 { font-size: 20px; } }
    </style>
</head>
<body>
<div class="card">
    <h1>[专业标题]</h1>
    <div class="intro">
        [导语：概括全文核心价值，100字左右]
    </div>
    <div class="section-title">一、[小标题1]</div>
    <p>[正文段落]</p>
    <p class="highlight">[金句标注]</p>
    
    <div class="section-title">二、[小标题2]</div>
    <p>[正文段落]</p>
    
    <div class="interaction">
        [引导关注+留言互动]
    </div>
</div>
</body>
</html>
```

#### 2.3 短视频脚本（3-5分钟）

**平台特点**：
- 时长：3-5分钟（根据内容复杂度调整）
- 格式：Word文档（.docx）
- 结构：时间段 + 画面动作 + 台词 + 情绪节奏 + 备注

**生成要求**：
1. **时长控制**：
   - 内容简单/单线叙事：3-4分钟
   - 内容复杂/多反转：4-5分钟
   - 不要为了凑时长而注水，也不要为了压缩而丢失关键信息
2. **节奏设计（四段式）**：
   - **冷启动**（0-15%时长）：画面+设问抓人
   - **升温**（15%-45%时长）：铺设背景
   - **爆发**（45%-80%时长）：核心冲突引爆
   - **沉淀**（80%-100%时长）：升华主题+互动
3. **台词设计**：完整逐字稿，包含语气提示
4. **情绪标记**：标注每个段落的情绪节奏

**输出格式**：Word文档（.docx格式），使用 `docx-js` 生成

**Word文档表格结构**（5列）：
| 时间段 | 画面动作 | 台词 | 情绪节奏 | 备注 |
|---------|---------|------|---------|------|
| 0:00-0:40 | [镜头语言+人物动作] | [完整逐字稿] | 🔴 冷静/🟡 升温/🔴 高潮/🔵 沉淀 | [拍摄要点] |

**技术要求**：
- 使用 `docx-js` 库生成Word文档
- 表格宽度适配A4纸
- 标题：黑体，16号
- 正文：微软雅黑，11号
- 表头：加粗，背景色浅灰

---

### 步骤3：生成输出文件

**目标**：将生成的三个版本保存为文件

**3.1 环境准备**

```bash
cd <workspace> && npm list docx 2>/dev/null || npm install docx
```

**3.2 编写生成脚本 `create_video_script.js`**

参照"大鹏-工作会议标准技能"中的 `docx-js` 完整模板，编写短视频脚本生成脚本。

**关键代码参考**：
```javascript
const fs = require("fs");
const { Document, Packer, Paragraph, Table, TableRow, TableCell, 
       AlignmentType, HeadingLevel, BorderStyle, WidthType, ShadingType } = require("docx");

// 配色常量
const NAVY = "1a5276";
const BLUE = "2980b9";
const LIGHT_BLUE_BG = "eaf2f8";
const BORDER_COLOR = "e0e6ed";

// 边框
const thinBorder = { style: BorderStyle.SINGLE, size: 1, color: BORDER_COLOR };
const borders = { top: thinBorder, bottom: thinBorder, left: thinBorder, right: thinBorder };

// 工具函数
function labelCell(text, width) {
  return new TableCell({
    width: { size: width, type: WidthType.DXA },
    shading: { fill: LIGHT_BLUE_BG, type: ShadingType.CLEAR },
    borders,
    margins: { top: 80, bottom: 80, left: 150, right: 150 },
    children: [new Paragraph({ children: [new TextRun({ text, bold: true, font: "Microsoft YaHei", size: 20, color: NAVY })] })]
  });
}

function valueCell(text, width) {
  return new TableCell({
    width: { size: width, type: WidthType.DXA },
    borders,
    margins: { top: 80, bottom: 80, left: 150, right: 150 },
    children: [new Paragraph({ children: [new TextRun({ text, font: "Microsoft YaHei", size: 20, color: "2c3e50" })] })]
  });
}

// 页面设置 (A4)
const CONTENT_W = 9026;
const COL1_W = 1500;  // 时间段
const COL2_W = 2500;  // 画面动作
const COL3_W = 2500;  // 台词
const COL4_W = 1300;  // 情绪节奏
const COL5_W = 1226;  // 备注

// 表格行数据（从AI生成的内容中提取）
const scriptRows = [
  ["0:00-0:40", "画面内容", "台词内容", "🔵 冷静开场", "拍摄要点"],
  // ... 更多行
];

// 构建文档
const doc = new Document({
  sections: [{
    properties: {
      page: { size: { width: 11906, height: 16838 }, margin: { top: 1440, right: 1440, bottom: 1440, left: 1440 } }
    },
    children: [
      new Paragraph({ text: "短视频拍摄脚本", heading: HeadingLevel.HEADING_1, alignment: AlignmentType.CENTER }),
      new Paragraph({ text: "文案主题：[主题]", spacing: { before: 200, after: 200 } }),
      new Paragraph({ text: "预计时长：3-5分钟", spacing: { after: 200 } }),
      new Table({
        width: { size: CONTENT_W, type: WidthType.DXA },
        columnWidths: [COL1_W, COL2_W, COL3_W, COL4_W, COL5_W],
        rows: [
          // 表头
          new TableRow({ children: ["时间段", "画面动作", "台词", "情绪节奏", "备注"].map((t, i) => labelCell(t, [COL1_W, COL2_W, COL3_W, COL4_W, COL5_W][i])) }),
          // 数据行
          ...scriptRows.map(([time, action, dialogue, emotion, note]) => new TableRow({
            children: [time, action, dialogue, emotion, note].map((t, i) => valueCell(t, [COL1_W, COL2_W, COL3_W, COL4_W, COL5_W][i]))
          }))
        ]
      })
    ]
  }]
});

// 输出
const outputPath = "短视频脚本_" + Date.now() + ".docx";
Packer.toBuffer(doc).then(buffer => {
  fs.writeFileSync(outputPath, buffer);
  console.log("OK: " + outputPath);
}).catch(err => { console.error("ERROR:", err); process.exit(1); });
```

**3.3 保存HTML文件**

使用 `Write` 工具直接生成HTML文件：
- 小红书版本：`小红书_[关键词].html`
- 公众号版本：`公众号_[关键词].html`

**3.4 文件命名规范**

| 文档 | 命名格式 | 示例 |
|------|---------|------|
| 小红书版本 | `小红书_[关键词].html` | `小红书_AI工具推荐.html` |
| 公众号版本 | `公众号_[关键词].html` | `公众号_AI赋能职场.html` |
| 短视频脚本 | `短视频脚本_[关键词].docx` | `短视频脚本_AI应用案例.docx` |

---

### 步骤4：专家审核

**目标**：对生成的三个版本进行质量与合规性审核

**4.1 创建审核子代理**

使用 `Agent` 工具创建审核专家代理：

```javascript
Agent({
  description: "文案审核专家",
  prompt: `
你是资深文案审核专家，请从以下维度审核三份文案：

审核维度：
1. 内容一致性：是否忠实于原始文案的核心信息
2. 平台适配性：是否符合各平台的风格和规则
3. 吸引力：标题和开头是否足够吸引人
4. 合规性：是否存在违规内容风险（敏感话题、夸大宣传等）
5. 可读性：段落结构、标点符号是否合适

请输出：
- 审核结论：通过 / 不通过（需修改）
- 各平台文案的审核意见（逐条列出优点和不足）
- 修改建议（如需要）

文案内容：
【原始文案】
${原始文案}

【小红书版本】
${生成的小红书文案}

【公众号版本】
${生成的公众号文案}

【短视频脚本】
${生成的短视频脚本摘要}
`
})
```

**4.2 解析审核结果**

等待审核子代理完成后，解析返回结果：

```javascript
// 假设审核结果格式如下：
let reviewResult = {
  conclusion: "通过" | "不通过（需修改）",
  xiaohongshuComments: "小红书版本的审核意见",
  gongzhonghaoComments: "公众号版本的审核意见",
  videoScriptComments: "短视频脚本的审核意见",
  suggestions: "修改建议"
};

// 判断审核结果
if (reviewResult.conclusion === "通过") {
  // 进入步骤6：执行分发
  执行分发流程();
} else {
  // 进入步骤5：迭代优化循环
  执行修改循环(reviewResult);
}
```

**4.3 审核不通过的处理**

如果审核不通过，进入步骤5的迭代优化循环。

---

### 步骤5：迭代优化循环（审核不通过时）

**目标**：根据审核意见，针对性优化文案，最多重试2次

**5.1 初始化重试计数器**

```javascript
let retryCount = 0;
const MAX_RETRY = 2;
```

**5.2 报告审核意见**

使用 `AskUserQuestion` 进行对话式确认：

```javascript
AskUserQuestion({
  questions: [{
    question: `专家审核未通过，审核意见如下：\n\n【小红书版本】\n${reviewResult.xiaohongshuComments}\n\n【公众号版本】\n${reviewResult.gongzhonghaoComments}\n\n【短视频脚本】\n${reviewResult.videoScriptComments}\n\n【修改建议】\n${reviewResult.suggestions}\n\n请问如何处理？`,
    header: "审核未通过",
    options: [
      { label: "重新生成全部", description: "根据审核意见重新生成三个平台版本" },
      { label: "仅修改问题版本", description: "只重新生成审核不通过的版本" },
      { label: "人工介入", description: "跳过审核，直接输出当前版本" },
      { label: "取消", description: "终止流程" }
    ]
  }]
})
```

**5.3 根据用户选择执行**

```javascript
// 等待用户选择
let userChoice = [用户的选择];

if (userChoice === "重新生成全部") {
  // 将审核意见附加到提示词
  let reviewFeedback = `
上一版审核未通过，意见如下：
- 小红书版本：${reviewResult.xiaohongshuComments}
- 公众号版本：${reviewResult.gongzhonghaoComments}
- 短视频脚本：${reviewResult.videoScriptComments}

修改建议：${reviewResult.suggestions}

请基于以上意见重新生成。
`;
  
  // 重新调用步骤2的AI生成
  retryCount++;
  
} else if (userChoice === "仅修改问题版本") {
  // 询问用户哪个版本有问题
  AskUserQuestion({
    questions: [{
      question: "请问哪个版本需要修改？",
      header: "选择修改版本",
      options: [
        { label: "仅小红书版本", description: "重新生成小红书版本" },
        { label: "仅公众号版本", description: "重新生成公众号版本" },
        { label: "仅短视频脚本", description: "重新生成短视频脚本" },
        { label: "多个版本", description: "选择多个版本重新生成" }
      ],
      multiSelect: true
    }]
  });
  
  // 根据选择重新生成对应版本
  retryCount++;
  
} else if (userChoice === "人工介入") {
  // 跳过审核，直接进入分发
  console.log("用户选择人工介入，跳过审核");
  break;
  
} else if (userChoice === "取消") {
  // 终止流程
  console.log("用户取消流程");
  return;
}
```

**5.4 循环逻辑**

```javascript
while (reviewResult.conclusion !== "通过" && retryCount < MAX_RETRY) {
  // 显示审核意见
  // 询问用户是否修改
  // 根据用户选择执行相应操作
  retryCount++;
}

// 达到最大重试次数后的处理
if (retryCount >= MAX_RETRY && reviewResult.conclusion !== "通过") {
  AskUserQuestion({
    questions: [{
      question: "已重试2次仍未通过审核，请选择后续操作：",
      header: "达到最大重试次数",
      options: [
        { label: "继续修改", description: "再给一次机会" },
        { label: "人工介入", description: "跳过审核，使用当前版本" },
        { label: "终止流程", description: "放弃本次分发" }
      ]
    }]
  });
}
```

---

### 步骤6：执行分发（审核通过后）

**目标**：生成运营分发计划，交付所有文件

**6.1 更新任务状态**

```javascript
TaskUpdate({
  taskId: [对应的taskId],
  status: "completed",
  description: "文案审核通过，开始执行分发"
})
```

**6.2 生成分发计划**

创建运营分发计划（HTML格式），包含：

| 发布渠道 | 负责人 | 发布时间 | 注意事项 |
|---------|--------|---------|---------|
| 小红书 | [姓名] | YYYY-MM-DD HH:MM | [注意事项] |
| 公众号 | [姓名] | YYYY-MM-DD HH:MM | [注意事项] |
| 抖音/视频号 | [姓名] | YYYY-MM-DD HH:MM | [注意事项] |

**6.3 分发计划HTML模板**

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>运营分发计划_[关键词]</title>
    <style>
        * { margin:0; padding:0; box-sizing: border-box; }
        body { max-width: 1000px; margin:0 auto; padding: 24px 20px; font-family: 'Microsoft YaHei', sans-serif; background: #f8f9fa; color: #2c2c2c; line-height: 1.6; }
        .header { background: linear-gradient(135deg, #1a5276, #2980b9); color: white; padding: 24px; border-radius: 12px; margin-bottom: 24px; }
        h1 { font-size: 24px; margin-bottom: 8px; }
        .card { background: #fff; border-radius: 12px; padding: 24px; box-shadow: 0 2px 12px rgba(0,0,0,0.06); margin-bottom: 20px; }
        h2 { font-size: 18px; color: #1a5276; margin-bottom: 16px; padding-left: 10px; border-left: 3px solid #2980b9; }
        table { width: 100%; border-collapse: collapse; }
        th { background: #1a5276; color: white; padding: 12px; text-align: left; font-size: 14px; }
        td { padding: 12px; border-bottom: 1px solid #eee; font-size: 14px; }
        tr:hover { background: #f8f9fa; }
        .status-ready { background: #d4edda; color: #155724; padding: 4px 8px; border-radius: 4px; font-size: 12px; }
        .timeline { margin-top: 20px; }
        .timeline-item { display: flex; margin-bottom: 16px; }
        .timeline-dot { width: 12px; height: 12px; background: #2980b9; border-radius: 50%; margin-top: 4px; margin-right: 12px; flex-shrink: 0; }
        .timeline-content { flex: 1; }
        .timeline-time { font-weight: bold; color: #1a5276; margin-bottom: 4px; }
    </style>
</head>
<body>
    <div class="header">
        <h1>运营分发计划</h1>
        <p>文案主题：[主题] | 生成日期：YYYY-MM-DD</p>
    </div>
    
    <div class="card">
        <h2>发布渠道与负责人</h2>
        <table>
            <tr>
                <th>发布渠道</th>
                <th>负责人</th>
                <th>发布时间</th>
                <th>状态</th>
                <th>注意事项</th>
            </tr>
            <tr>
                <td>小红书</td>
                <td>[姓名]</td>
                <td>YYYY-MM-DD HH:MM</td>
                <td><span class="status-ready">待发布</span></td>
                <td>[注意事项]</td>
            </tr>
            <!-- 更多行 -->
        </table>
    </div>
    
    <div class="card">
        <h2>发布时间轴</h2>
        <div class="timeline">
            <div class="timeline-item">
                <div class="timeline-dot"></div>
                <div class="timeline-content">
                    <div class="timeline-time">第一阶段：YYYY-MM-DD</div>
                    <p>小红书首发 + 公众号同步</p>
                </div>
            </div>
            <div class="timeline-item">
                <div class="timeline-dot"></div>
                <div class="timeline-content">
                    <div class="timeline-time">第二阶段：YYYY-MM-DD+1</div>
                    <p>抖音/视频号发布</p>
                </div>
            </div>
        </div>
    </div>
</body>
</html>
```

**6.4 交付文件**

使用 `deliver_attachments` 一次性交付所有文件：

```javascript
deliver_attachments({
  attachments: JSON.stringify([
    "/path/to/小红书_[关键词].html",
    "/path/to/公众号_[关键词].html",
    "/path/to/短视频脚本_[关键词].docx",
    "/path/to/运营分发计划_[关键词].html"
  ]),
  explanation: "文案分发工作流已完成，请查收三平台文案版本和运营分发计划"
})
```

**6.5 预览文件**

```javascript
// 预览HTML文件
preview_url({
  url: "/path/to/小红书_[关键词].html",
  explanation: "预览小红书版本"
})

// 预览Word文档
open_result_view({
  target_file: "/path/to/短视频脚本_[关键词].docx",
  explanation: "预览短视频脚本"
})
```

---

## 完整输出清单

完成所有步骤后，必须输出以下文件：

1. **小红书版本**（HTML格式）：
   - 完整的HTML文件，可直接在浏览器打开
   - 卡片式排版，手机端适配
   - 带话题标签和emoji

2. **公众号版本**（HTML格式）：
   - 完整的HTML文件，可直接在浏览器打开
   - 专业排版，含标题/导语/正文/结尾互动
   - 金句高亮标注

3. **短视频脚本**（Word文档）：
   - 完整的3-5分钟脚本表格
   - 包含：时间段/画面动作/台词/情绪节奏/备注
   - 使用 `docx-js` 生成

4. **运营分发计划**（HTML格式）：
   - 发布渠道、负责人、发布时间
   - 可视化时间轴
   - 注意事项

5. **流程记录文档**（Markdown格式，可选）：
   - 原始文案
   - 三个版本生成记录
   - 审核意见和修改记录
   - 最终发布计划

---

## 任务状态管理（TaskCreate/TaskUpdate）

### 创建任务列表

在流程开始时，使用 `TaskCreate` 创建任务列表：

```javascript
// 任务1：接收与理解原始文案
TaskCreate({
  subject: "接收与理解原始文案",
  description: "读取用户提供的原始文案，提取关键信息，如信息不足则询问用户",
  activeForm: "接收与理解原始文案"
})

// 任务2：AI生成三平台版本
TaskCreate({
  subject: "AI生成三平台版本",
  description: "生成小红书/公众号/短视频脚本三个版本",
  activeForm: "AI生成三平台版本"
})

// 任务3：生成输出文件
TaskCreate({
  subject: "生成输出文件",
  description: "将生成的三个版本保存为HTML和Word文档",
  activeForm: "生成输出文件"
})

// 任务4：专家审核
TaskCreate({
  subject: "专家审核",
  description: "对生成的文案进行质量与合规性审核",
  activeForm: "专家审核中"
})

// 任务5：根据审核结果处理
TaskCreate({
  subject: "根据审核结果处理",
  description: "通过则分发，不通过则返回修改（最多2次）",
  activeForm: "处理审核结果"
})

// 任务6：执行分发
TaskCreate({
  subject: "执行分发",
  description: "生成运营分发计划，交付所有文件",
  activeForm: "执行分发"
})
```

### 更新任务状态

在每个步骤完成时，使用 `TaskUpdate` 标记完成：

```javascript
TaskUpdate({
  taskId: [对应的taskId],
  status: "completed",
  description: "[步骤名称]已完成"
})
```

在步骤开始时，标记为进行中：

```javascript
TaskUpdate({
  taskId: [对应的taskId],
  status: "in_progress",
  description: "[步骤名称]进行中..."
})
```

---

## 条件分支逻辑（通过/不通过）

### 审核通过流程

```
专家审核返回结果
    ↓
解析"审核结论"字段
    ↓
结论 == "通过"
    ↓
更新任务状态（TaskUpdate）
    ↓
进入步骤6：执行分发
    ↓
生成运营分发计划
    ↓
交付所有文件（deliver_attachments）
    ↓
完成
```

### 审核不通过流程

```
专家审核返回结果
    ↓
解析"审核结论"字段
    ↓
结论 == "不通过（需修改）"
    ↓
使用 AskUserQuestion 进行对话式确认
    ↓
显示审核意见（逐条列出）
    ↓
询问用户选择：
    ├─ 重新生成全部 → 返回步骤2（retryCount++）
    ├─ 仅修改问题版本 → 询问哪个版本 → 返回步骤2（retryCount++）
    ├─ 人工介入 → 跳过审核，进入步骤6
    └─ 取消 → 终止流程
    ↓
检查 retryCount < MAX_RETRY (2次)
    ↓
是 → 重新执行审核
    ↓
否 → 强制人工介入或终止
```

---

## 对话式确认（AskUserQuestion使用规范）

### 使用场景

1. **信息不足时询问用户**（步骤1）
   - 询问文案主题、目标受众、核心卖点等
   
2. **审核不通过时询问是否修改**（步骤5）
   - 显示审核意见
   - 询问用户选择：重新生成/仅修改问题版本/人工介入/取消
   
3. **选择修改版本时**（步骤5）
   - 询问用户哪个版本需要修改（多选）
   
4. **达到最大重试次数时**（步骤5）
   - 询问用户：继续修改/人工介入/终止流程
   
5. **分发前最终确认**（步骤6）
   - 询问用户是否可以分发

### 问题设计原则

1. **问题简洁明确**：直接说明情况，不要绕弯子
2. **选项不超过4个**：太多选项会让用户困惑
3. **每个选项都有清晰的label和description**：
   - label：简短的按钮文字（2-5个字）
   - description：说明这个选项会做什么
4. **支持多选（multiSelect: true）**：当需要选择多个版本修改时
5. **始终提供"取消"选项**：让用户有退出的权利

### 示例：审核不通过时的对话式确认

```javascript
AskUserQuestion({
  questions: [{
    question: `专家审核未通过，审核意见如下：\n\n【小红书版本】\n${reviewResult.xiaohongshuComments}\n\n【公众号版本】\n${reviewResult.gongzhonghaoComments}\n\n【短视频脚本】\n${reviewResult.videoScriptComments}\n\n【修改建议】\n${reviewResult.suggestions}\n\n请问如何处理？`,
    header: "审核未通过",
    options: [
      { label: "重新生成全部", description: "根据审核意见重新生成三个平台版本" },
      { label: "仅修改问题版本", description: "只重新生成审核不通过的版本" },
      { label: "人工介入", description: "跳过审核，直接输出当前版本" },
      { label: "取消", description: "终止流程" }
    ]
  }]
})
```

---

## 注意事项

### 内容合规

- 严格遵守平台内容规范，不涉及政治敏感话题
- 不生成低俗、煽动性、虚假宣传内容
- 短视频脚本内容必须健康向上

### 数据真实

- **严禁AI编造任何数据和事实**
- 引用数据必须注明来源
- 如无法确认数据真实性，使用"约"、"据不完全统计"等表述

### 用户体验

- 每个步骤完成后，向用户简要汇报进度
- 如遇工具调用失败，立即告知用户并给出替代方案
- 最终交付文件前，自查格式是否符合规范
- **审核不通过时，必须明确告知用户哪个部分不符合要求**

### 技能依赖

- `docx-js`：生成Word文档（短视频脚本）
- `AskUserQuestion`：对话式确认
- `TaskCreate/TaskUpdate/TaskList`：任务状态管理
- `Agent`：创建生成子代理和审核子代理
- `preview_url`：预览HTML文件
- `open_result_view`：预览Word文档
- `deliver_attachments`：交付所有文件

### 文件格式规范

- 小红书/公众号版本：HTML格式，适配手机端
- 短视频脚本：Word .docx格式，含5列表格
- 运营分发计划：HTML格式，含可视化时间轴

### 迭代优化规范

- 最多重试2次（`MAX_RETRY = 2`）
- 每次重试都必须将审核意见传给生成子代理
- 达到最大重试次数后，强制人工介入或终止流程
- **不允许静默修改，必须等待用户确认**

---

## 故障排查

### 问题1：docx-js 生成Word文档报错

**解决方案**：
- 检查是否已安装 `docx` 库：`npm install docx`
- 如仍报错，改用 `python-docx`（Python版本）
- 检查表格宽度设置是否正确（使用 `WidthType.DXA`）

### 问题2：Agent工具创建的子代理无响应

**解决方案**：
- 检查子代理的prompt是否过于复杂
- 将复杂任务拆分为多个子代理
- 使用 `run_in_background: false` 确保等待子代理完成

### 问题3：AskUserQuestion 选项显示异常

**解决方案**：
- 确保每个选项的label不超过10个字
- 确保每个选项的description不超过50个字
- 不要使用特殊字符（如emoji）在label中

### 问题4：HTML文件在手机端显示异常

**解决方案**：
- 确保CSS中包含 `@media (max-width: 680px)` 响应式设计
- 使用相对单位（如 `%`、`rem`）而非固定像素
- 测试时在手机浏览器中预览

### 问题5：审核子代理返回结果格式不正确

**解决方案**：
- 在prompt中明确要求返回JSON格式
- 提供返回格式的示例
- 使用正则表达式解析返回结果

---

## 版本历史

### v1.0.0 (2026-05-10)

- 初始版本
- 完整工作流：输入→生成→审核→分发/修改
- 支持条件分支（通过/不通过）
- 支持迭代优化循环（最多2次）
- 使用 TaskCreate/TaskUpdate 管理任务状态
- 使用 AskUserQuestion 进行对话式确认

---

**技能创建者**：小黑（工作流搭档型AI）
**最后更新**：2026-05-10
**联系人**：翟猛老师（大鹏讲培训）
