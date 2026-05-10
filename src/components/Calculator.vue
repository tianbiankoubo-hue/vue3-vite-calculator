<template>
  <div class="calculator">
    <div class="calculator-header">
      <div class="header-left">
        <span class="calc-icon">🔢</span>
        <span class="calc-title">计算器</span>
      </div>
      <div class="header-right">
        <button class="window-btn" title="最小化">—</button>
        <button class="window-btn" title="最大化">□</button>
        <button class="window-btn close-btn" title="关闭">×</button>
      </div>
    </div>

    <div class="calculator-toolbar">
      <button class="toolbar-btn">☰ 标准</button>
      <button class="toolbar-btn">⊞</button>
      <div class="toolbar-spacer"></div>
      <button class="toolbar-btn">↻</button>
    </div>

    <div class="calculator-display">
      <span class="display-value">0</span>
    </div>

    <div class="calculator-memory">
      <button class="memory-btn">MC</button>
      <button class="memory-btn">MR</button>
      <button class="memory-btn">M+</button>
      <button class="memory-btn">M-</button>
      <button class="memory-btn">MS</button>
      <button class="memory-btn">M⇅</button>
    </div>

    <div class="calculator-buttons">
      <button class="btn btn-function">%</button>
      <button class="btn btn-function">CE</button>
      <button class="btn btn-function">C</button>
      <button class="btn btn-operator">⌫</button>
      
      <button class="btn btn-function">1/x</button>
      <button class="btn btn-function">x²</button>
      <button class="btn btn-function">√x</button>
      <button class="btn btn-operator">÷</button>
      
      <button class="btn btn-number">7</button>
      <button class="btn btn-number">8</button>
      <button class="btn btn-number">9</button>
      <button class="btn btn-operator">×</button>
      
      <button class="btn btn-number">4</button>
      <button class="btn btn-number">5</button>
      <button class="btn btn-number">6</button>
      <button class="btn btn-operator">−</button>
      
      <button class="btn btn-number">1</button>
      <button class="btn btn-number">2</button>
      <button class="btn btn-number">3</button>
      <button class="btn btn-operator">+</button>
      
      <button class="btn btn-number">±</button>
      <button class="btn btn-number">0</button>
      <button class="btn btn-number">.</button>
      <button class="btn btn-equals">=</button>
    </div>
  </div>
</template>

<script setup>
</script>

<style scoped>
.calculator {
  width: 340px;
  background-color: #f0f2f5;
  border-radius: 8px;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.15);
  overflow: hidden;
  border: 1px solid #d1d5db;
}

.calculator-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 8px 12px;
  background: linear-gradient(to bottom, #ffffff, #f3f4f6);
  border-bottom: 1px solid #e5e7eb;
}

.header-left {
  display: flex;
  align-items: center;
  gap: 6px;
}

.calc-icon {
  font-size: 16px;
}

.calc-title {
  font-size: 14px;
  font-weight: 500;
  color: #374151;
}

.header-right {
  display: flex;
  gap: 1px;
}

.window-btn {
  width: 24px;
  height: 24px;
  border: none;
  background: transparent;
  color: #6b7280;
  font-size: 12px;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
}

.window-btn:hover {
  background-color: #e5e7eb;
}

.close-btn:hover {
  background-color: #dc2626;
  color: white;
}

.calculator-toolbar {
  display: flex;
  align-items: center;
  padding: 8px 12px;
  gap: 8px;
}

.toolbar-btn {
  background: transparent;
  border: none;
  color: #374151;
  font-size: 14px;
  cursor: pointer;
  padding: 4px 8px;
  border-radius: 4px;
}

.toolbar-btn:hover {
  background-color: #e5e7eb;
}

.toolbar-spacer {
  flex: 1;
}

.calculator-display {
  padding: 24px 16px;
  background-color: #ffffff;
  text-align: right;
}

.display-value {
  font-size: 48px;
  font-weight: 300;
  color: #111827;
  font-family: 'Segoe UI', 'Helvetica Neue', sans-serif;
}

.calculator-memory {
  display: flex;
  border-bottom: 1px solid #e5e7eb;
}

.memory-btn {
  flex: 1;
  padding: 10px;
  background: transparent;
  border: none;
  color: #6b7280;
  font-size: 12px;
  cursor: pointer;
}

.memory-btn:hover {
  background-color: #e5e7eb;
}

.calculator-buttons {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
}

.btn {
  padding: 16px;
  font-size: 18px;
  border: none;
  cursor: pointer;
  transition: background-color 0.15s ease;
}

.btn-number {
  background-color: #ffffff;
  color: #111827;
  border-bottom: 1px solid #e5e7eb;
  border-right: 1px solid #e5e7eb;
}

.btn-number:hover {
  background-color: #f3f4f6;
}

.btn-function {
  background-color: #f9fafb;
  color: #374151;
  border-bottom: 1px solid #e5e7eb;
  border-right: 1px solid #e5e7eb;
}

.btn-function:hover {
  background-color: #f3f4f6;
}

.btn-operator {
  background-color: #f3f4f6;
  color: #374151;
  border-bottom: 1px solid #e5e7eb;
}

.btn-operator:hover {
  background-color: #e5e7eb;
}

.btn-equals {
  background-color: #1a73e8;
  color: white;
  border-bottom: none;
}

.btn-equals:hover {
  background-color: #1557b0;
}

.btn:nth-child(4n) {
  border-right: none;
}

.btn:nth-child(n+21) {
  border-bottom: none;
}
</style>
