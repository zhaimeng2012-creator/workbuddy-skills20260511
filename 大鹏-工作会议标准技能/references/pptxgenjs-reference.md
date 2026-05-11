# pptxgenjs 生成汇报PPT参考脚本

> 使用 `pptxgenjs` npm 包生成专业 PowerPoint 演示文稿

## 安装依赖

```bash
npm install pptxgenjs
```

## 核心配置

### 1. 基础设置
```javascript
const pptxgen = require("pptxgenjs");
const pres = new pptxgen();
pres.layout = "LAYOUT_16x9";  // 16:9 宽屏
pres.author = "公司名";
pres.title = "会议标题";
```

### 2. 配色方案
```javascript
const C = {
  navy: "1A3A5C",       // 主色 - 标题栏、封面背景
  blue: "2D6A9F",       // 辅色 - 装饰、圆点、卡片标记
  lightBlue: "4A90C4",  // 浅蓝
  ice: "CADBF0",        // 冰蓝 - 表格交替行
  white: "FFFFFF",
  offWhite: "F4F6FA",   // 浅灰白 - 页面背景
  dark: "1E2D3D",       // 深色文字
  gray: "6B7B8D",       // 灰色文字
  lightGray: "E8ECF1",  // 浅灰 - 表格边框
  accent: "E8793A",     // 强调色 - 橙色
  green: "2A9D6F",      // 绿色 - 进度标记
  red: "D04848",        // 红色 - 高优先级
};
```

### 3. 通用阴影
```javascript
const cardShadow = () => ({
  type: "outer", blur: 6, offset: 2, angle: 135, color: "000000", opacity: 0.12
});
```

## 页面模板

### 封面页（深蓝背景）
```javascript
const slide = pres.addSlide();
slide.background = { color: C.navy };
// 橙色装饰条
slide.addShape(pres.shapes.RECTANGLE, { x: 0, y: 0, w: 10, h: 0.12, fill: { color: C.accent } });
slide.addShape(pres.shapes.RECTANGLE, { x: 0, y: 5.505, w: 10, h: 0.12, fill: { color: C.accent } });
// 左侧蓝色竖条
slide.addShape(pres.shapes.RECTANGLE, { x: 0, y: 0.12, w: 0.5, h: 5.385, fill: { color: C.blue } });
// 主标题
slide.addText("会议主题", {
  x: 0.8, y: 1.3, w: 8.4, h: 1.2,
  fontSize: 36, fontFace: "Arial Black", color: C.white, bold: true
});
// 分隔线
slide.addShape(pres.shapes.LINE, {
  x: 0.8, y: 3.4, w: 3.5, h: 0,
  line: { color: C.accent, width: 3 }
});
```

### 内容页（白底+深蓝标题栏）
```javascript
const slide = pres.addSlide();
slide.background = { color: C.offWhite };
// 顶部深蓝色带
slide.addShape(pres.shapes.RECTANGLE, { x: 0, y: 0, w: 10, h: 0.9, fill: { color: C.navy } });
slide.addText("页面标题", {
  x: 0.6, y: 0.15, w: 8, h: 0.6,
  fontSize: 24, fontFace: "Arial", color: C.white, bold: true
});
```

### 信息卡片列表
```javascript
const items = [
  ["会议主题", "主题内容"],
  ["会议时间", "时间内容"],
];
items.forEach((item, i) => {
  const y = 1.15 + i * 0.7;
  // 卡片背景
  slide.addShape(pres.shapes.RECTANGLE, {
    x: 0.6, y, w: 8.8, h: 0.55, fill: { color: C.white }, shadow: cardShadow()
  });
  // 左侧蓝色标记条
  slide.addShape(pres.shapes.RECTANGLE, {
    x: 0.6, y, w: 0.06, h: 0.55, fill: { color: C.blue }
  });
  // 标签
  slide.addText(item[0], {
    x: 0.85, y, w: 1.8, h: 0.55, fontSize: 13, fontFace: "Arial",
    color: C.navy, bold: true, valign: "middle"
  });
  // 内容
  slide.addText(item[1], {
    x: 2.7, y, w: 6.5, h: 0.55, fontSize: 13, fontFace: "Arial",
    color: C.dark, valign: "middle"
  });
});
```

### 2×2 卡片矩阵
```javascript
const topics = [
  { title: "标题1", content: "内容1", color: C.blue },
  { title: "标题2", content: "内容2", color: C.green },
  { title: "标题3", content: "内容3", color: C.accent },
  { title: "标题4", content: "内容4", color: C.red },
];
topics.forEach((t, i) => {
  const col = i % 2;
  const row = Math.floor(i / 2);
  const x = 0.6 + col * 4.55;
  const y = 1.15 + row * 2.15;
  // 卡片
  slide.addShape(pres.shapes.RECTANGLE, {
    x, y, w: 4.25, h: 1.95, fill: { color: C.white }, shadow: cardShadow()
  });
  // 顶部彩色条
  slide.addShape(pres.shapes.RECTANGLE, {
    x, y, w: 4.25, h: 0.06, fill: { color: t.color }
  });
  slide.addText(t.title, { x: x+0.2, y: y+0.15, w: 3.85, h: 0.4,
    fontSize: 14, fontFace: "Arial", color: C.navy, bold: true });
  slide.addText(t.content, { x: x+0.2, y: y+0.6, w: 3.85, h: 1.2,
    fontSize: 12, fontFace: "Arial", color: C.gray, valign: "top" });
});
```

### 表格（决策/分工）
```javascript
const headerRow = [
  { text: "列1", options: { fill: { color: C.navy }, color: C.white, bold: true, fontSize: 12, align: "center", valign: "middle" } },
  { text: "列2", options: { fill: { color: C.navy }, color: C.white, bold: true, fontSize: 12, align: "center", valign: "middle" } },
];
const dataRows = data.map((d, i) => [
  { text: d[0], options: { fill: { color: i % 2 === 0 ? C.ice : C.white }, bold: true, fontSize: 11, color: C.navy, valign: "middle" } },
  { text: d[1], options: { fill: { color: i % 2 === 0 ? C.ice : C.white }, fontSize: 11, color: C.dark, valign: "middle" } },
]);
slide.addTable([headerRow, ...dataRows], {
  x: 0.5, y: 1.1, w: 9, h: 4.2,
  colW: [2.2, 6.8],
  border: { pt: 0.5, color: C.lightGray },
  rowH: 0.38,
});
```

### 水平时间轴
```javascript
// 时间轴线条
slide.addShape(pres.shapes.RECTANGLE, { x: 0.8, y: 2.6, w: 8.4, h: 0.06, fill: { color: C.blue } });

const phases = [
  { label: "阶段1", date: "5/10-5/23", color: C.blue, detail: "详情...", x: 0.9 },
  { label: "阶段2", date: "5/24-6/9", color: C.green, detail: "详情...", x: 3.2 },
  { label: "阶段3", date: "6/10-6/16", color: C.accent, detail: "详情...", x: 5.5 },
  { label: "阶段4", date: "6/17起", color: C.red, detail: "详情...", x: 7.8 },
];
phases.forEach((p) => {
  // 圆点
  slide.addShape(pres.shapes.OVAL, { x: p.x+0.35, y: 2.4, w: 0.4, h: 0.4, fill: { color: p.color } });
  // 阶段名
  slide.addText(p.label, { x: p.x, y: 1.3, w: 1.1, h: 0.45,
    fontSize: 13, fontFace: "Arial", color: p.color, bold: true, align: "center" });
  // 日期
  slide.addText(p.date, { x: p.x, y: 1.75, w: 1.1, h: 0.35,
    fontSize: 10, fontFace: "Arial", color: C.gray, align: "center" });
  // 下方详情卡片
  slide.addShape(pres.shapes.RECTANGLE, { x: p.x-0.05, y: 3.05, w: 1.2, h: 2.1, fill: { color: C.white }, shadow: cardShadow() });
  slide.addShape(pres.shapes.RECTANGLE, { x: p.x-0.05, y: 3.05, w: 1.2, h: 0.05, fill: { color: p.color } });
  slide.addText(p.detail, { x: p.x+0.05, y: 3.2, w: 1.0, h: 1.8,
    fontSize: 9, fontFace: "Arial", color: C.dark, valign: "top" });
});
```

### 结语页（深蓝背景）
```javascript
const slide = pres.addSlide();
slide.background = { color: C.navy };
slide.addShape(pres.shapes.RECTANGLE, { x: 0, y: 0, w: 10, h: 0.12, fill: { color: C.accent } });
slide.addShape(pres.shapes.RECTANGLE, { x: 0, y: 5.505, w: 10, h: 0.12, fill: { color: C.accent } });
slide.addText("金句标题", {
  x: 1, y: 1.5, w: 8, h: 1.2,
  fontSize: 36, fontFace: "Arial Black", color: C.white, bold: true, align: "center"
});
slide.addShape(pres.shapes.LINE, {
  x: 3.5, y: 2.9, w: 3, h: 0,
  line: { color: C.accent, width: 3 }
});
slide.addText([
  { text: "总结说明1", options: { breakLine: true } },
  { text: "总结说明2", options: { breakLine: true } },
  { text: "", options: { breakLine: true, fontSize: 8 } },
  { text: "恳请领导批示指导", options: { bold: true, color: C.accent } },
], {
  x: 1.5, y: 3.2, w: 7, h: 1.8,
  fontSize: 16, fontFace: "Arial", color: C.ice, align: "center", valign: "top"
});
```

### 输出文件
```javascript
pres.writeFile({ fileName: outputPath }).then(() => {
  console.log("PPT生成成功：" + outputPath);
}).catch(err => {
  console.error("PPT生成失败：", err);
});
```

## 坐标体系

- 16:9 布局：宽 10 英寸 × 高 5.625 英寸
- x 从左到右，y 从上到下
- 标题栏高度 0.9
- 内容区从 y=1.15 开始
- 左右边距通常 0.5-0.6

---
*参考版本：pptxgenjs@3.x API*
