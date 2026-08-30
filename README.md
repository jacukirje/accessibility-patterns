
# 无障碍设计模式实践

> 10 个常见 UI 组件的无障碍重构与最佳实践研究

本项目系统地梳理了 Web 应用中高频使用的交互组件，从键盘可访问性、ARIA 语义化和焦点管理三个维度进行重构，形成一套可复用的无障碍设计模式，为公共网站无障碍合规改造提供组件级参考实现。

## 原创声明

本项目所有代码修复、文档分析、组件重构方案均为本人独立完成。项目参考了 WAI-ARIA 规范及 WCAG 标准，所有实现代码、优化思路、修复报告均由本人编写，不涉及对任何现有课程作业或他人项目的直接复制。

## 组件清单

| 组件 | 核心优化点 |
|------|-----------|
| 手风琴 (Accordion) | `aria-expanded`、键盘 Enter/Space 触发 |
| 选项卡 (Tabs) | `role="tablist"`、方向键切换、焦点循环 |
| 轮播图 (Carousel) | `aria-live="polite"`、自动播放暂停控制 |
| 树形菜单 (Tree) | `role="treeitem"`、上下左右方向键导航 |
| 导航菜单 (Menu) | `aria-current="page"`、跳过导航链接 |
| 滑块 (Slider) | `role="slider"`、`aria-valuenow`、PageUp/Down 调节 |
| 工具提示 (Tooltip) | `role="tooltip"`、延迟显示与键盘触发 |
| 自动补全 (Suggest) | `aria-autocomplete="list"`、`aria-activedescendant` |
| 可排序列表 (Sortable) | 拖拽键盘替代方案、`aria-grabbed` |
| 进度条 (Progressbar) | `role="progressbar"`、`aria-valuenow` 动态更新 |

## 修复方法论

每个组件遵循以下 5 步优化流程：

1. 语义审查 — 检查 HTML 标签语义是否准确，不恰当处用 ARIA 补充
2. 键盘路径 — 确保仅用键盘可完成全部操作，无焦点陷阱
3. 状态表达 — 使用正确的 ARIA 属性向辅助技术传达状态变化
4. 焦点管理 — 合理控制焦点移动，符合用户预期
5. 辅助验证 — 使用 NVDA / VoiceOver / Chrome DevTools 验证

## 项目结构

```
accessibility-patterns/
├── index.html          # 组件展示主页
├── css/                # 样式文件
├── js/                 # 组件逻辑（已优化）
├── docs/               # 每个组件的详细优化报告
│   ├── accordion.md
│   ├── tabs.md
│   └── ...
└── assets/             # 静态资源
```

## 本地预览

```bash
npx serve .
```

或

```bash
python3 -m http.server 8080
```

打开浏览器访问 `http://localhost:8080` 即可查看所有组件。

## 优化案例：手风琴组件

### 优化前问题

- 标题元素不可被辅助技术识别为交互控件
- 展开/收起状态无 ARIA 属性表达
- 仅支持鼠标点击，键盘无法操作

### 优化后方案

- 添加 `role="button"` 和 `tabindex="0"`
- 动态切换 `aria-expanded="true/false"`
- 绑定键盘事件支持 Enter 和 Space
- 通过 `aria-controls` 关联内容面板

更多组件修复详情请查看 `docs/` 目录。

## 测试方法

- 键盘导航：使用 Tab / Shift+Tab 遍历所有可交互元素，验证焦点顺序合理
- 屏幕阅读器：使用 NVDA (Windows) 或 VoiceOver (macOS) 朗读验证 ARIA 状态
- 自动化扫描：使用 Chrome DevTools Lighthouse 或 axe DevTools 进行扫描

## 参考资料

- WAI-ARIA Authoring Practices Guide (APG)
- WCAG 2.2 成功标准
- MDN Web 无障碍文档
- ADA Title II 公共实体数字无障碍合规要求

## 关于作者

刘鑫成，悉尼大学计算机科学硕士，数字无障碍工程专家。主攻 ADA Title II 公共实体数字无障碍合规，研究基于静态分析加 DOM 规则引擎的确定性无障碍自动化审计技术、残障与老年群体大规模实证评估体系。产出学术论文、团体标准、多部实操技术导则及系统架构设计成果，构建了"自动化审计-人工评审-用户实证评估"三位一体评估实施框架，面向公共网站场景输出完整可落地的合规工程解决方案。

GitHub: [@jacukirje](https://github.com/jacukirje)
邮箱: liuxincheng@boyiim.com

## 许可

本项目仅供学习与研究使用，代码可自由参考，请保留作者署名。
