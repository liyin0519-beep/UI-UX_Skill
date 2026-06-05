---
name: ui-ux
description: 为 UI/UX 设计师提供日常工作所需的专业知识、模板和最佳实践。支持 Guide 模式（设计规则）和 Review 模式（界面评审）。
version: 1.0.0
author: UI/UX Design Team
tags:
  - ui-design
  - ux-design
  - accessibility
  - design-review
  - templates
---

# UI/UX Design Skill

## 技能描述
为 UI/UX 设计师提供日常工作所需的专业知识、模板和最佳实践。

## 工作模式

### 📖 Guide 模式
**用途**: 获取简洁、可执行的设计规则

**输出格式**:
- ✅ 该做 (Do)
- ❌ 不该做 (Don't)

**示例**:
```
skill: "ui-ux" - 请用 guide 模式告诉我表单设计的最佳实践
```

### 🔍 Review 模式
**用途**: 评审现有界面并输出优先级修复清单

**输出格式**:
- 🔴 P0 - 严重问题（必须修复）
- 🟡 P1 - 重要问题（建议修复）
- 🟢 P2 - 优化建议（可选）

**示例**:
```
skill: "ui-ux" - 请用 review 模式评审这个登录页面 [附截图/描述]
```

---

## 核心能力

### 1. 任务优先 (Task Priority)
- 主任务与主操作在 3 秒内可识别
- 核心功能视觉层级最高
- 减少干扰元素，聚焦用户目标
- CTA 按钮清晰、突出、易点击

### 2. 提示分层 (Hint Hierarchy)
- 只保留必要信息
- 减少长期平铺文案
- 使用渐进式披露 (Progressive Disclosure)
- 次要信息可折叠/延后展示

### 3. 状态闭环 (State Coverage)
- ✅ 默认状态 (Default)
- ⏳ 加载状态 (Loading)
- 📭 空状态 (Empty)
- ❌ 错误状态 (Error)
- ✅ 成功状态 (Success)
- 🔒 权限状态 (Permission)

### 4. 诊断方法 (Diagnosis)
- **执行鸿沟 (Gulf of Execution)**: 用户不知道如何操作
- **评估鸿沟 (Gulf of Evaluation)**: 用户不知道操作结果
- **Slip**: 无意识的错误操作
- **Mistake**: 有意识但错误的决策

### 5. 视觉规范 (Visual Standards)
- **CRAP 原则**:
  - Contrast (对比)
  - Repetition (重复)
  - Alignment (对齐)
  - Proximity (亲密性)
- 间距规整（8px 基准系统）
- 色彩对比度 ≥ 4.5:1 (WCAG AA)

### 6. 图标规范 (Icon Standards)
- ❌ 禁止使用 emoji 作为功能图标
- ✅ 使用统一图标集（如 Material Icons、Feather、SF Symbols）
- 图标语义清晰一致
- 图标尺寸标准化（16/24/32/48px）

### 7. 用户研究 (User Research)
- 用户画像创建 (Personas)
- 用户旅程地图 (User Journey Maps)
- 可用性测试计划
- 竞品分析框架

### 8. 设计交付 (Design Handoff)
- Figma 使用技巧
- 设计协作流程
- 设计交付规范
- 版本控制建议

## 使用方法

```bash
skill: "ui-ux"
```

### 模式切换
```
# Guide 模式 - 获取设计规则
skill: "ui-ux" - guide: 表单设计

# Review 模式 - 评审界面
skill: "ui-ux" - review: [界面描述/截图]
```

## 可用模板

| 模板 | 用途 |
|------|------|
| `templates/persona.md` | 用户画像模板 |
| `templates/journey-map.md` | 用户旅程地图 |
| `templates/usability-test.md` | 可用性测试计划 |
| `templates/design-brief.md` | 设计需求简报 |

## 可用清单

| 清单 | 用途 |
|------|------|
| `checklists/design-review.md` | 设计评审清单 |
| `checklists/accessibility.md` | 可访问性检查清单 |
| `checklists/handoff.md` | 设计交付清单 |

## 设计原则

1. **以用户为中心** - 所有设计决策都应基于用户需求和行为
2. **一致性** - 保持跨平台、跨页面的设计一致性
3. **简洁性** - 减少认知负荷，让用户专注于核心任务
4. **可访问性** - 确保所有用户都能使用产品
5. **数据驱动** - 用数据验证设计假设

## 输出规范

- 设计文档使用 Markdown 格式
- 原型说明包含交互状态和边界情况
- 设计交付包含完整的标注和资源
- 所有设计决策应有明确的理由说明
