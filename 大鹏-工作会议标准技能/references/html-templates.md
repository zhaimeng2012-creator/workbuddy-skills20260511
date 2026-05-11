# 各部门工作分工 HTML 模板参考

> ⚠️ 注意：会议纪要已改为 Word (.docx) 格式，不再使用 HTML。此模板仅用于"各部门工作分工"文档。

## 各部门工作分工HTML模板

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>各部门主要工作 - {会议主题}</title>
    <style>
        body {
            font-family: "Microsoft YaHei", "PingFang SC", sans-serif;
            max-width: 1000px;
            margin: 0 auto;
            padding: 40px 20px;
            line-height: 1.8;
            color: #333;
        }
        .header {
            text-align: center;
            background: linear-gradient(135deg, #1A3A5C, #2D6A9F);
            color: white;
            padding: 30px;
            border-radius: 10px;
            margin-bottom: 30px;
        }
        .header h1 { margin: 0; }
        .info-card {
            background: #F0F5FA;
            border-radius: 8px;
            padding: 20px;
            margin: 20px 0;
        }
        .info-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 15px;
        }
        .info-item {
            display: flex;
            border-bottom: 1px dashed #DDE4ED;
            padding: 8px 0;
        }
        .info-label {
            font-weight: bold;
            width: 100px;
            color: #1A3A5C;
        }
        .section {
            margin: 30px 0;
        }
        .section h2 {
            color: #1A3A5C;
            border-bottom: 2px solid #1A3A5C;
            padding-bottom: 10px;
        }
        .section h3 {
            color: #2D6A9F;
            margin-top: 20px;
        }
        .task-table {
            width: 100%;
            border-collapse: collapse;
            margin: 15px 0;
        }
        .task-table th, .task-table td {
            border: 1px solid #DDE4ED;
            padding: 12px;
            text-align: left;
        }
        .task-table th {
            background: #1A3A5C;
            color: white;
        }
        .task-table tr:nth-child(even) {
            background: #F9FAFB;
        }
        .priority-high {
            color: #D04848;
            font-weight: bold;
        }
        .priority-medium {
            color: #D4920A;
            font-weight: bold;
        }
        .timeline {
            position: relative;
            padding-left: 30px;
        }
        .timeline::before {
            content: '';
            position: absolute;
            left: 10px;
            top: 0;
            bottom: 0;
            width: 3px;
            background: #2D6A9F;
        }
        .timeline-item {
            position: relative;
            margin-bottom: 20px;
        }
        .timeline-item::before {
            content: '';
            position: absolute;
            left: -24px;
            top: 5px;
            width: 12px;
            height: 12px;
            background: #2D6A9F;
            border-radius: 50%;
        }
        .timeline-date {
            font-weight: bold;
            color: #1A3A5C;
            margin-bottom: 5px;
        }
        .timeline-content {
            background: #F0F5FA;
            padding: 10px 15px;
            border-radius: 5px;
        }
    </style>
</head>
<body>
    <div class="header">
        <h1>各部门主要工作安排</h1>
        <p>{会议主题}</p>
    </div>

    <!-- 1. 会议概况信息 -->
    <div class="info-card">
        <h2 style="margin-top:0;">📋 会议概况</h2>
        <div class="info-grid">
            <div class="info-item">
                <span class="info-label">会议时间</span>
                <span>{YYYY年MM月DD日 HH:MM}</span>
            </div>
            <div class="info-item">
                <span class="info-label">会议地点</span>
                <span>{地点}</span>
            </div>
            <div class="info-item">
                <span class="info-label">会议主题</span>
                <span>{主题}</span>
            </div>
            <div class="info-item">
                <span class="info-label">参会人员</span>
                <span>{人员列表}</span>
            </div>
        </div>
    </div>

    <!-- 2. 各发言人主要发言 -->
    <div class="section">
        <h2>👥 各发言人主要发言</h2>
        
        <h3>{发言人1} - {部门/职务}</h3>
        <p>{发言要点：核心观点和建议}</p>
        
        <h3>{发言人2} - {部门/职务}</h3>
        <p>{发言要点：核心观点和建议}</p>
    </div>

    <!-- 3. 形成的主要决议 -->
    <div class="section">
        <h2>✅ 形成的主要决议</h2>
        <ol>
            <li><strong>{决议一}</strong> - {说明}</li>
            <li><strong>{决议二}</strong> - {说明}</li>
        </ol>
    </div>

    <!-- 4. 任务分工表 -->
    <div class="section">
        <h2>📌 任务分工</h2>
        <table class="task-table">
            <thead>
                <tr>
                    <th style="width:60px;">编号</th>
                    <th>任务内容</th>
                    <th style="width:100px;">负责部门/人</th>
                    <th style="width:100px;">监督人</th>
                    <th style="width:100px;">完成时限</th>
                </tr>
            </thead>
            <tbody>
                <tr>
                    <td>001</td>
                    <td>{任务描述}</td>
                    <td>{部门}</td>
                    <td>{监督人}</td>
                    <td>{日期}</td>
                </tr>
            </tbody>
        </table>
    </div>

    <!-- 5. 时间轴工作安排 -->
    <div class="section">
        <h2>📅 时间轴工作安排</h2>
        <div class="timeline">
            <div class="timeline-item">
                <div class="timeline-date">{阶段一：MM月DD日前}</div>
                <div class="timeline-content">
                    <strong>{部门A}</strong>：{具体工作内容}
                </div>
            </div>
            <div class="timeline-item">
                <div class="timeline-date">{阶段二：MM月DD日前}</div>
                <div class="timeline-content">
                    <strong>{部门B}</strong>：{具体工作内容}
                </div>
            </div>
            <div class="timeline-item">
                <div class="timeline-date">{阶段三：MM月DD日前}</div>
                <div class="timeline-content">
                    <strong>{部门C}</strong>：{具体工作内容}
                </div>
            </div>
        </div>
    </div>

</body>
</html>
```

## 配色统一说明

HTML 文档配色已更新为与 Word 和 PPT 统一：
- 主色：`#1A3A5C`（NAVY）— 标题、表头
- 辅色：`#2D6A9F`（BLUE）— 副标题、时间轴
- 浅背景：`#F0F5FA`（LIGHT_BG）— 卡片背景
- 边框：`#DDE4ED`（BORDER_COLOR）
- 高优先级：`#D04848`（红色）
- 中优先级：`#D4920A`（橙色）

---
*以上为HTML模板参考，实际生成时根据会议内容进行填充和调整*
