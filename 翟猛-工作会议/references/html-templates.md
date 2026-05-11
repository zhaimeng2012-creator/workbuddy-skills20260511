# HTML模板参考

## 会议纪要HTML模板

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>会议纪要 - {会议主题}</title>
    <style>
        body {
            font-family: "Microsoft YaHei", "PingFang SC", sans-serif;
            max-width: 900px;
            margin: 0 auto;
            padding: 40px 20px;
            line-height: 1.8;
            color: #333;
        }
        .header {
            text-align: center;
            border-bottom: 2px solid #2c5aa0;
            padding-bottom: 20px;
            margin-bottom: 30px;
        }
        .header h1 {
            color: #2c5aa0;
            margin: 0 0 10px 0;
        }
        .info-table {
            width: 100%;
            border-collapse: collapse;
            margin: 20px 0;
        }
        .info-table th, .info-table td {
            border: 1px solid #ddd;
            padding: 12px 15px;
            text-align: left;
        }
        .info-table th {
            background: #f5f7fa;
            width: 120px;
            font-weight: bold;
        }
        .section {
            margin: 25px 0;
        }
        .section h2 {
            color: #2c5aa0;
            border-left: 4px solid #2c5aa0;
            padding-left: 12px;
            margin-bottom: 15px;
        }
        .section ul {
            margin: 0;
            padding-left: 25px;
        }
        .section li {
            margin: 8px 0;
        }
        .footer {
            margin-top: 40px;
            padding-top: 20px;
            border-top: 1px solid #ddd;
            color: #666;
            font-size: 14px;
        }
    </style>
</head>
<body>
    <div class="header">
        <h1>会议纪要</h1>
        <p>编号：{MM-YYYY-XXX}</p>
    </div>

    <table class="info-table">
        <tr>
            <th>会议主题</th>
            <td colspan="3">{会议主题}</td>
        </tr>
        <tr>
            <th>会议时间</th>
            <td>{YYYY年MM月DD日 HH:MM - HH:MM}</td>
            <th>会议地点</th>
            <td>{地点}</td>
        </tr>
        <tr>
            <th>主持人</th>
            <td>{主持人姓名}</td>
            <th>记录人</th>
            <td>{记录人姓名}</td>
        </tr>
        <tr>
            <th>参会人员</th>
            <td colspan="3">{部门1}：{姓名1}、{姓名2}；{部门2}：{姓名3}...</td>
        </tr>
    </table>

    <div class="section">
        <h2>一、会议背景</h2>
        <p>{会议背景说明}</p>
    </div>

    <div class="section">
        <h2>二、会议议题</h2>
        <ul>
            <li><strong>议题一：{议题名称}</strong> - {讨论内容概要}</li>
            <li><strong>议题二：{议题名称}</strong> - {讨论内容概要}</li>
        </ul>
    </div>

    <div class="section">
        <h2>三、决议事项</h2>
        <ul>
            <li>{决议一}</li>
            <li>{决议二}</li>
        </ul>
    </div>

    <div class="section">
        <h2>四、下一步行动</h2>
        <ul>
            <li><strong>{行动事项}</strong> - 负责人：{姓名} - 完成时间：{时间}</li>
        </ul>
    </div>

    <div class="footer">
        <p>生成时间：{YYYY年MM月DD日 HH:MM}</p>
    </div>
</body>
</html>
```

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
            background: linear-gradient(135deg, #2c5aa0, #4a7bc8);
            color: white;
            padding: 30px;
            border-radius: 10px;
            margin-bottom: 30px;
        }
        .header h1 { margin: 0; }
        .info-card {
            background: #f5f7fa;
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
            border-bottom: 1px dashed #ddd;
            padding: 8px 0;
        }
        .info-label {
            font-weight: bold;
            width: 100px;
            color: #2c5aa0;
        }
        .section {
            margin: 30px 0;
        }
        .section h2 {
            color: #2c5aa0;
            border-bottom: 2px solid #2c5aa0;
            padding-bottom: 10px;
        }
        .section h3 {
            color: #4a7bc8;
            margin-top: 20px;
        }
        .task-table {
            width: 100%;
            border-collapse: collapse;
            margin: 15px 0;
        }
        .task-table th, .task-table td {
            border: 1px solid #ddd;
            padding: 12px;
            text-align: left;
        }
        .task-table th {
            background: #2c5aa0;
            color: white;
        }
        .task-table tr:nth-child(even) {
            background: #f9fafb;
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
            background: #2c5aa0;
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
            background: #2c5aa0;
            border-radius: 50%;
        }
        .timeline-date {
            font-weight: bold;
            color: #2c5aa0;
            margin-bottom: 5px;
        }
        .timeline-content {
            background: #f5f7fa;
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

---

*以上为HTML模板参考，实际生成时根据会议内容进行填充和调整*
