# Vue3 + Vite 计算器开发文档

## 一、项目概述

本项目基于 Vue3 + Vite 构建了一个功能完整的计算器应用，严格对标 Windows 标准计算器的交互逻辑。

### 技术栈
- **框架**: Vue 3 (Composition API)
- **构建工具**: Vite 5.2.0
- **语言**: JavaScript
- **样式**: CSS3

### 项目结构
```
vue3+vite-calculator/
├── src/
│   ├── components/
│   │   └── Calculator.vue    # 计算器核心组件
│   ├── App.vue               # 根组件
│   ├── main.js               # 入口文件
│   └── style.css             # 全局样式
├── index.html                # HTML入口
├── vite.config.js            # Vite配置
└── package.json              # 项目配置
```

---

## 二、界面布局

### 2.1 界面结构
计算器界面包含以下区域：

| 区域 | 描述 | 初始状态 |
|------|------|----------|
| 标题栏 | 窗口标题和控制按钮 | 显示"计算器"标题 |
| 工具栏 | 功能菜单和切换按钮 | 标准模式 |
| 预览区 | 显示运算表达式 | 空白 |
| 结果区 | 显示当前数值/结果 | 显示"0" |
| 记忆栏 | 记忆功能按钮 | MC/MR/M+/M-/MS/M∨ |
| 按钮区 | 数字和运算符按钮 | 4x6网格布局 |

### 2.2 按钮布局
```
┌────┬────┬────┬────┐
│ %  │ CE │ C  │ ⌫ │
├────┼────┼────┼────┤
│1/x │ x² │ √x │ ÷  │
├────┼────┼────┼────┤
│ 7  │ 8  │ 9  │ ×  │
├────┼────┼────┼────┤
│ 4  │ 5  │ 6  │ −  │
├────┼────┼────┼────┤
│ 1  │ 2  │ 3  │ +  │
├────┼────┼────┼────┤
│ ±  │ 0  │ .  │ =  │
└────┴────┴────┴────┘
```

---

## 三、核心交互逻辑

### 3.1 数字输入规则
- 初始状态结果区显示"0"
- 输入数字时预览区保持空白
- 前置0自动省略（如按0再按5直接显示5）
- 小数点只能输入一个

### 3.2 运算符触发规则
- 按运算符时，将当前结果区数字+运算符写入预览区
- 结果区保持当前数字不变，等待输入第二个数
- 小数格式化同步：0.、0.0、0.00等自动规整为0

### 3.3 等号运算规则
- 正常运算：预览区显示完整表达式+等号，结果区显示计算结果
- 特殊场景：输入第一个数字→按运算符→直接按等号，用第一个数字自身运算

### 3.4 退格键逻辑
| 状态 | 行为 |
|------|------|
| 普通输入 | 逐位删除结果区数字 |
| 已输运算符未输第二个数 | 锁定无反应 |
| 已算出结果（第一次按） | 清空预览区 |
| 已算出结果（第二次及以后） | 完全禁用 |
| 错误状态 | 恢复初始状态 |

### 3.5 清除类按键
- **C键（全清）**: 清空预览区，结果区恢复为0
- **CE键（清除当前）**: 仅清空结果区，保留预览区

### 3.6 高级运算
| 按钮 | 功能 | 预览区显示 |
|------|------|------------|
| 1/x | 倒数 | 1/(数字) |
| x² | 平方 | sqr(数字) |
| √x | 平方根 | √(数字) |
| % | 百分比 | 结果区显示 |
| ± | 正负切换 | 不改变预览区 |

---

## 四、错误处理机制

### 4.1 报错类型
1. **除数不能为0**：除数为0时显示此错误
2. **数值溢出**：运算结果为Infinity/-Infinity时显示此错误

### 4.2 错误处理行为
- 错误状态下禁止所有输入操作
- 按退格键可清空错误并恢复初始状态
- 按C键也可恢复初始状态

### 4.3 结果锁定状态
- 正常算出结果后进入锁定状态
- 锁定状态下第一下退格清空预览区
- 第二下及以后退格键完全禁用

---

## 五、显示区域自动字体缩小

### 5.1 实现原理
监听显示字符长度，自动调整字体大小以适应固定容器宽度。

### 5.2 结果区字体大小规则
| 字符长度 | 字体大小 |
|----------|----------|
| ≤8 | 48px |
| ≤10 | 40px |
| ≤12 | 32px |
| ≤14 | 28px |
| ≤16 | 24px |
| >16 | 20px |

### 5.3 预览区字体大小规则
| 字符长度 | 字体大小 |
|----------|----------|
| ≤12 | 18px |
| ≤16 | 16px |
| ≤20 | 14px |
| >20 | 12px |

### 5.4 样式特性
- 固定宽高容器，禁止被内容撑开
- 右对齐，单行不换行
- 超出部分隐藏

---

## 六、按钮样式美化

### 6.1 布局优化
- 统一水平/垂直间距（gap: 6px）
- 按钮与边界保持统一留白（padding: 8px）

### 6.2 颜色规则
| 按钮类型 | 默认背景色 | Hover背景色 |
|----------|------------|-------------|
| 普通按钮 | #FFFFFF | #FCFCFC |
| 等号按钮 | #0067C0 | #1975C5 |

### 6.3 视觉效果
- 圆角：border-radius: 6px
- 阴影：box-shadow: 0 1px 3px rgba(0,0,0,0.08)

---

## 七、关键代码实现

### 7.1 动态字体大小计算
```javascript
const resultFontSize = computed(() => {
  const length = displayValue.value.length
  if (length <= 8) return '48px'
  if (length <= 10) return '40px'
  if (length <= 12) return '32px'
  if (length <= 14) return '28px'
  if (length <= 16) return '24px'
  return '20px'
})
```

### 7.2 退格键逻辑
```javascript
const handleBackspace = () => {
  if (isError.value) {
    // 错误状态：恢复初始状态
    preview.value = ''
    displayValue.value = '0'
    // ...重置所有状态
    return
  }
  
  if (preview.value.includes('=')) {
    // 已算出结果：第一下清空预览区
    if (!hasClearedPreview.value) {
      preview.value = ''
      hasClearedPreview.value = true
    }
    return  // 第二下及以后禁用
  }
  
  if (preview.value !== '' && operator.value !== null && isNewNumber.value) {
    return  // 仅按运算符未输第二个数：锁定
  }
  
  // 普通输入：逐位删除
  if (displayValue.value.length > 1) {
    displayValue.value = displayValue.value.slice(0, -1)
  } else {
    displayValue.value = '0'
  }
}
```

### 7.3 等号运算
```javascript
const handleEquals = () => {
  const secondOperand = isNewNumber.value ? firstOperand.value : parseFloat(displayValue.value)
  let result
  
  switch (operator.value) {
    case '+': result = firstOperand.value + secondOperand; break
    case '-': result = firstOperand.value - secondOperand; break
    case '*': result = firstOperand.value * secondOperand; break
    case '/':
      if (secondOperand === 0) {
        displayValue.value = '除数不能为0'
        isError.value = true
        return
      }
      result = firstOperand.value / secondOperand
      break
  }
  
  if (result === Infinity || result === -Infinity) {
    displayValue.value = '数值溢出'
    isError.value = true
    return
  }
  
  // 更新预览区和结果区
}
```

---

## 八、项目运行

### 8.1 安装依赖
```bash
npm install --legacy-peer-deps
```

### 8.2 开发模式
```bash
npm run dev
```

### 8.3 生产构建
```bash
npm run build
```

---

## 九、功能测试清单

| 测试项 | 预期结果 | 状态 |
|--------|----------|------|
| 数字输入 | 正确显示，前置0自动省略 | ✅ |
| 小数点输入 | 只能输入一个小数点 | ✅ |
| 运算符输入 | 预览区显示"数字+运算符" | ✅ |
| 等号运算 | 预览区显示完整表达式+等号 | ✅ |
| 连续运算 | 自动计算前一结果再运算 | ✅ |
| 除数为0 | 显示"除数不能为0"错误 | ✅ |
| 数值溢出 | 显示"数值溢出"错误 | ✅ |
| 退格键 | 按规则正确响应 | ✅ |
| C键 | 完全重置计算器 | ✅ |
| CE键 | 仅清除当前输入 | ✅ |
| 高级运算 | 正确计算并显示 | ✅ |
| 字体缩小 | 长数字自动缩小字体 | ✅ |
| 按钮样式 | 圆角、阴影、间距正确 | ✅ |

---

## 十、版本历史

| 版本 | 日期 | 修改内容 |
|------|------|----------|
| v1.0 | 2026-05-10 | 初始版本，完成基本布局 |
| v1.1 | 2026-05-10 | 添加交互逻辑 |
| v1.2 | 2026-05-10 | 修复退格键逻辑 |
| v1.3 | 2026-05-10 | 添加自动字体缩小 |
| v1.4 | 2026-05-10 | 按钮样式美化 |

---

**文档生成日期**: 2026-05-10  
**项目位置**: `d:\vue3+vite-calculator`