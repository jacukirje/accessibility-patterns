# 手风琴组件无障碍优化报告

## 优化前问题
- 标题元素无交互角色标识
- 缺少 aria-expanded 状态
- 仅支持鼠标点击

## 优化方案
- 添加 role='button' 和 tabindex='0'
- 动态切换 aria-expanded
- 绑定 Enter 和 Space 键盘事件
