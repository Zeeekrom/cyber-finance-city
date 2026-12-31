# Cyber Finance City

[English](README.md) · **简体中文**

Cyber Finance City（赛博金融都市）把金融课的练习题做成一座能走进去的 3D 城市：八个机器人各出一道题，随时可以问 AI 导师。**已完成的本科毕业设计**，软件工程专业，2026 年。

**30 秒看懂**

| | |
|---|---|
| **问题** | 金融课多靠讲授，很多学生觉得抽象。我看过的教学工具往往只做好一件事：有的 3D 场景好看，进去却没什么可做；有的接了 AI 对话，却不了解这门课。 |
| **这是什么** | 一局走一遍城市街区，找到八个机器人，每个出一道四选一的题。答错有提示、可以再试，最后给出得分。按 E 就能用自己的话问 AI 导师。 |
| **关键取舍** | 答题和计分不用模型，也不用联网；AI 只负责讲解，改不了分数。它先照课程自己的题库回答，并在末尾附上章节和题号，方便核对。 |
| **结果** | 题库 115 道题，每局随机抽 8 道。26 条成文的测试用例全部通过；连续问 AI 导师 50 次没有失败，平均 10 秒。另有一个在 Pico 头显上运行的简化 VR 版。 |
| **我做的部分** | 教学设计、题目数据表、随机出题、计分与结算、AI 导师界面、后端服务和测试。城市场景和对话框用的是商城素材，对话框按答题流程改过；VR 版从头显厂商的官方示例改起。 |
| **局限** | 只验证了功能正常，这一版没有测过学生是不是学得更好。换个说法或很长的问题，检索有时排不准；AI 导师可能答错。VR 版只是简化演示。游戏界面和题库都是中文的。 |
| **用了什么** | Unreal Engine 5（蓝图）· Python（FastAPI）· GLM-4 · Pico 头显 |

<table>
<tr>
<td><a href="https://zeeekrom.github.io/cyber-finance-city/film/"><img src="film/preview.jpg" alt="播放 System Scan：Cyber Finance City 的 84 秒讲解短片" width="520"></a></td>
<td><a href="media/poster.zh.jpg"><img src="media/poster.zh.jpg" alt="Cyber Finance City 一页海报" width="207"></a></td>
</tr>
<tr>
<td align="center"><a href="https://zeeekrom.github.io/cyber-finance-city/film/">讲解短片，84 秒，英文旁白（合成语音）</a></td>
<td align="center"><a href="media/poster.zh.jpg">一页海报</a> · <a href="media/poster.en.jpg">English</a></td>
</tr>
</table>

- **演示视频**：[完整的游戏录屏](https://zeeekrom.github.io/cyber-finance-city/demo/)，3 分 28 秒，无声。
- **相关论文**：[Exploring User Experience and Learning Motivation as Key Mediators in Metaverse-Based Financial Big Data Education](https://doi.org/10.1145/3802133.3802247)，IECA 2026（ACM），我是合著者之一。

<img src="media/preview.gif" alt="玩家走到站在发光圆环里的机器人 NPC 前，打开对话" width="560">

*玩家走到发光圆环里的机器人前，按 F 打开它的题目。*

## 一局从头到尾

```mermaid
flowchart TD
    S["开始界面<br/>操作说明"] --> E["探索城市街区"]
    E --> N["走近 NPC，按 F"]
    N --> Q["四选一题目"]
    Q -- "答错" --> F["给出提示，尝试次数 +1"] --> Q
    Q -- "答对" --> K["显示知识点<br/>NPC 标记为已完成"]
    K --> D{"8 个 NPC 都完成了吗？"}
    D -- "没有" --> E
    D -- "完成" --> R["结算界面<br/>得分，重新开始或退出"]
    E -. "随时按 E" .-> T["AI 导师<br/>回答并注明来源"]
    T -.-> E
```

得分是题目数除以总作答次数。答错会拉低分数，但不会结束这一局，坚持改对的初学者也能拿到合理的分数。

## 界面

| | |
|---|---|
| ![城市街区](media/screenshots/13-scene-wide.jpg) | ![城市街区与 NPC 点位](media/screenshots/02-city-and-npc.jpg) |
| **城市街区**，街道视角 | **答题点。** 引导环标出还没完成的机器人 |
| ![四选一题目](media/screenshots/03-question.jpg) | ![回答正确](media/screenshots/05-correct-answer.jpg) |
| **题目。** 四个选项，答错给提示，可以再试 | **答对。** 显示这道题背后的知识点 |
| ![AI 导师回答](media/screenshots/06-ai-tutor-answer.jpg) | ![AI 导师来源](media/screenshots/07-ai-tutor-source.jpg) |
| **AI 导师。** 讲解 ARCH/GARCH 模型 | **同一段回答的末尾。** 附有来源章节和题号 |
| ![结算界面](media/screenshots/09-results.jpg) | ![场景顶视图](media/screenshots/14-scene-top-view.jpg) |
| **结算。** 得分，可以重新开始或退出 | **编辑器里的顶视图。** 道路、动线和地标 |
| ![头显上运行 VR 版本](media/screenshots/11-vr-headset-session.jpg) | ![头显内画面与瞬移抛物线](media/screenshots/12-vr-teleport.jpg) |
| **VR 版在头显上运行。** 头显画面同步显示在显示器上 | **头显里看到的。** 手柄、瞬移抛物线和放在场景里的操作说明 |

## AI 导师怎么回答

```mermaid
flowchart LR
    A["游戏<br/>场景、答题、界面、计分"] -- "玩家的问题" --> B["后端服务"]
    B --> C["课程题库<br/>115 道题"]
    C --> D["找出最匹配的 5 道"]
    D --> E["大语言模型"]
    E --> B
    B -- "回答 + 章节和题号" --> A
```

后端从题库里找出最匹配的五道题，模型照着它们作答，题库里没有时才补充通用金融知识。游戏只负责发出问题、显示回答，所以换模型或换检索方式都不用改游戏。

题目、反馈和每个机器人从哪一章出题，都在表格里改，教师不用动程序。

## 两段自己写的蓝图

| | |
|---|---|
| ![随机出题](media/blueprints/random-question-assignment.jpg) | ![触发结算](media/blueprints/results-trigger.jpg) |
| **随机出题。** 每局开始时，从每个机器人对应的章节里抽一道题 | **触发结算。** 答对数达到目标后弹出结算界面 |

## 测试

| 模块 | 用例数 | 覆盖内容 |
|---|---|---|
| 教学场景 | 5 | 加载、交互触发、点位能不能走到、完成后不可重复作答、连续重开五次的随机出题 |
| 对话答题 | 5 | 题目显示、对错判定、重试、连点、长文本 |
| 统计结算 | 3 | 结算触发、得分计算、重新开始后归零 |
| AI 导师 | 11 | 原题、换个说法、口语、和金融无关、超出题库、空输入和超长输入、模型服务断开、题库缺失 |
| VR | 2 | 瞬移、浏览时的稳定性 |

26 条都由我编写并执行，全部通过。AI 导师的响应时间在 5 到 20 秒之间，大部分花在模型生成上。

## 从屏幕搬到头显

菜单、鼠标点击和连续移动都不适合头显。VR 版改用手柄瞬移，减少眩晕；题目和反馈以文字放在场景里，玩家向左走或向右走来作答，地面的黄线把人引到下一题。

## 版权与条款

本仓库只放展示材料，不含 Unreal 工程、后端源码、题库和毕业论文。

© 2026 Cyber Finance City，保留所有权利，见 [LICENSE](LICENSE)。未经书面许可，不得复制、转载或改编本仓库的任何内容，也不得用手工、自动化工具或 AI 克隆工具重建项目的代码和设计；除法律允许的情形外，不得对代码进行逆向工程；不得抓取、批量下载这些内容，或把它们用于训练、评测 AI 模型。法律本身允许的使用（如为评论、新闻报道合理引用）不受影响。欢迎分享链接。第三方内容的来源和许可写在 LICENSE 和条款页里。条款、许可与隐私：[条款页](https://zeeekrom.github.io/cyber-finance-city/film/terms.html)（英文）。

联系方式：[LinkedIn](https://www.linkedin.com/in/evan-h-165976301/)
