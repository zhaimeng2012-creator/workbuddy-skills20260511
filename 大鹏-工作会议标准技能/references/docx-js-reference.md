# docx-js 生成会议纪要参考脚本

> 使用 `docx` npm 包生成专业 Word 文档

## 安装依赖

```bash
npm install docx
```

## 核心 API 及注意事项

### 1. 页面设置
```javascript
page: {
  size: { width: 11906, height: 16838 }, // A4 (DXA单位)
  margin: { top: 1440, right: 1200, bottom: 1440, left: 1200 }
}
```

### 2. 配色常量
```javascript
const NAVY = "1A3A5C";        // 主色 - 标题
const BLUE = "2D6A9F";        // 辅色 - 副标题
const LIGHT_BG = "F0F5FA";    // 浅蓝背景
const BORDER_COLOR = "DDE4ED"; // 边框颜色
```

### 3. 表格边框定义
```javascript
const border = { style: BorderStyle.SINGLE, size: 1, color: BORDER_COLOR };
const borders = { top: border, bottom: border, left: border, right: border };
const cellMargins = { top: 60, bottom: 60, left: 120, right: 120 };
```

### 4. 信息表行（标签+内容两列）
```javascript
function infoRow(label, value, labelW = 1800, valueW = 7200) {
  return new TableRow({
    children: [
      new TableCell({
        borders,
        width: { size: labelW, type: WidthType.DXA },
        shading: { fill: LIGHT_BG, type: ShadingType.CLEAR },  // ⚠️ 必须用 CLEAR 不是 SOLID
        margins: cellMargins,
        children: [new Paragraph({
          children: [new TextRun({ text: label, bold: true, font: "Microsoft YaHei", size: 24, color: NAVY })]
        })]
      }),
      new TableCell({
        borders,
        width: { size: valueW, type: WidthType.DXA },
        margins: cellMargins,
        children: [new Paragraph({
          children: [new TextRun({ text: value, font: "Microsoft YaHei", size: 24, color: "333333" })]
        })]
      })
    ]
  });
}
```

### 5. 编号列表配置
```javascript
numbering: {
  config: [
    {
      reference: "agenda-list",
      levels: [{
        level: 0, format: LevelFormat.DECIMAL, text: "%1.",
        alignment: AlignmentType.LEFT,
        style: { paragraph: { indent: { left: 720, hanging: 360 } } }
      }]
    },
    {
      reference: "decision-list",
      levels: [{
        level: 0, format: LevelFormat.DECIMAL, text: "%1.",
        alignment: AlignmentType.LEFT,
        style: { paragraph: { indent: { left: 720, hanging: 360 } } }
      }]
    },
  ]
}
```

### 6. 使用编号列表
```javascript
new Paragraph({
  numbering: { reference: "agenda-list", level: 0 },
  spacing: { after: 80 },
  children: [new TextRun({ text: "议程内容", font: "Microsoft YaHei", size: 24, color: "444444" })]
})
```

### 7. 富文本段落（加粗混合）
```javascript
function richPara(runs, options = {}) {
  return new Paragraph({
    spacing: { after: 120 },
    indent: options.indent ? { left: 360 } : undefined,
    children: runs.map(r => new TextRun({ font: "Microsoft YaHei", size: 24, color: "444444", ...r }))
  });
}

// 使用示例
richPara([
  { text: "策划部方案：", bold: true },
  { text: "定位为\"轻量化知识科普+趣味互动\"" }
])
```

### 8. 行动表（带优先级颜色）
```javascript
// 表头行
new TableRow({
  children: ["序号", "行动事项", "负责部门/人", "完成时限", "优先级"].map((h, i) =>
    new TableCell({
      borders,
      width: { size: [700, 3600, 1700, 1200, 900][i], type: WidthType.DXA },
      shading: { fill: NAVY, type: ShadingType.CLEAR },
      margins: cellMargins,
      verticalAlign: "center",
      children: [new Paragraph({
        alignment: AlignmentType.CENTER,
        children: [new TextRun({ text: h, bold: true, font: "Microsoft YaHei", size: 22, color: "FFFFFF" })]
      })]
    })
  )
})

// 数据行 - 优先级颜色
children: [new TextRun({
  text: cell,
  font: "Microsoft YaHei", size: 22,
  color: ci === 4 ? (cell === "高" ? "D04848" : "D4920A") : "333333",
  bold: ci === 4
})]
```

### 9. 页眉页脚
```javascript
headers: {
  default: new Header({
    children: [new Paragraph({
      alignment: AlignmentType.CENTER,
      children: [new TextRun({ text: "会议名称 · 会议纪要", font: "Microsoft YaHei", size: 18, color: "999999" })]
    })]
  })
},
footers: {
  default: new Footer({
    children: [new Paragraph({
      alignment: AlignmentType.CENTER,
      children: [
        new TextRun({ text: "公司名 · 部门 · 日期    ", font: "Microsoft YaHei", size: 18, color: "999999" }),
        new TextRun({ text: "第 ", font: "Microsoft YaHei", size: 18, color: "999999" }),
        new TextRun({ children: [PageNumber.CURRENT], font: "Microsoft YaHei", size: 18, color: "999999" }),
        new TextRun({ text: " 页", font: "Microsoft YaHei", size: 18, color: "999999" }),
      ]
    })]
  })
}
```

### 10. 输出文件
```javascript
Packer.toBuffer(doc).then(buffer => {
  fs.writeFileSync(outputPath, buffer);
  console.log("Word文档生成成功：" + outputPath);
}).catch(err => {
  console.error("Word文档生成失败：", err);
});
```

## 常见陷阱

1. ❌ `ShadingType.SOLID` → ✅ `ShadingType.CLEAR`（表格填充必须用CLEAR）
2. ❌ 省略 `type: WidthType.DXA` → ✅ 必须指定宽度类型
3. ❌ 富文本中直接拼接字符串 → ✅ 使用 TextRun 数组分别设置样式
4. ❌ 用 `\n` 换行 → ✅ 使用新的 Paragraph 实现换行
5. ❌ 编号列表不定义 numbering config → ✅ 必须在 Document 的 numbering.config 中预先定义

---
*参考版本：docx@9.x API*
