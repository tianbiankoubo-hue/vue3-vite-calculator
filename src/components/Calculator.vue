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
      <div class="toolbar-spacer"></div>
      <button class="toolbar-btn">↻</button>
    </div>

    <div class="calculator-display">
      <div class="preview-area" :style="{ fontSize: previewFontSize }">{{ preview }}</div>
      <div class="result-area" :style="{ fontSize: resultFontSize }">{{ displayValue }}</div>
    </div>

    <div class="calculator-memory">
      <button class="memory-btn">MC</button>
      <button class="memory-btn">MR</button>
      <button class="memory-btn">M+</button>
      <button class="memory-btn">M-</button>
      <button class="memory-btn">MS</button>
      <button class="memory-btn">M∨</button>
    </div>

    <div class="calculator-buttons">
      <button class="btn btn-function" @click="handlePercent()">%</button>
      <button class="btn btn-function" @click="handleCE()">CE</button>
      <button class="btn btn-function" @click="handleC()">C</button>
      <button class="btn btn-operator" @click="handleBackspace()">⌫</button>
      
      <button class="btn btn-function" @click="handleReciprocal()">1/x</button>
      <button class="btn btn-function" @click="handleSquare()">x²</button>
      <button class="btn btn-function" @click="handleSquareRoot()">√x</button>
      <button class="btn btn-operator" @click="handleOperator('/')">÷</button>
      
      <button class="btn btn-number" @click="handleNumber('7')">7</button>
      <button class="btn btn-number" @click="handleNumber('8')">8</button>
      <button class="btn btn-number" @click="handleNumber('9')">9</button>
      <button class="btn btn-operator" @click="handleOperator('*')">×</button>
      
      <button class="btn btn-number" @click="handleNumber('4')">4</button>
      <button class="btn btn-number" @click="handleNumber('5')">5</button>
      <button class="btn btn-number" @click="handleNumber('6')">6</button>
      <button class="btn btn-operator" @click="handleOperator('-')">−</button>
      
      <button class="btn btn-number" @click="handleNumber('1')">1</button>
      <button class="btn btn-number" @click="handleNumber('2')">2</button>
      <button class="btn btn-number" @click="handleNumber('3')">3</button>
      <button class="btn btn-operator" @click="handleOperator('+')">+</button>
      
      <button class="btn btn-number" @click="handleNegate()">±</button>
      <button class="btn btn-number" @click="handleNumber('0')">0</button>
      <button class="btn btn-number" @click="handleDot()">.</button>
      <button class="btn btn-equals" @click="handleEquals()">=</button>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

const preview = ref('')
const displayValue = ref('0')
const firstOperand = ref(null)
const operator = ref(null)
const isError = ref(false)
const isNewNumber = ref(false)
const isResultLocked = ref(false)
const hasClearedPreview = ref(false)

const resultFontSize = computed(() => {
  const length = displayValue.value.length
  if (length <= 12) return '48px'
  if (length <= 21) return '28px'
  if (length <= 25) return '24px'
  if (length <= 31) return '20px'
  if (length <= 38) return '16px'
  return '12px'
})

const previewFontSize = computed(() => {
  const length = preview.value.length
  if (length <= 28) return '18px'
  if (length <= 32) return '16px'
  if (length <= 36) return '14px'
  return '12px'
})

const formatNumber = (numStr) => {
  if (numStr === '') return '0'
  if (numStr === '.') return '0'
  
  const num = parseFloat(numStr)
  if (isNaN(num)) return numStr
  
  const str = num.toString()
  if (str.includes('.')) {
    const parts = str.split('.')
    if (parts[0] === '0' && parseFloat(parts[1]) === 0) {
      return '0'
    }
    let decimalPart = parts[1]
    while (decimalPart.length > 0 && decimalPart.endsWith('0')) {
      decimalPart = decimalPart.slice(0, -1)
    }
    if (decimalPart.length === 0) {
      return parts[0]
    }
    return parts[0] + '.' + decimalPart
  }
  return str
}

const handleNumber = (num) => {
  if (isError.value) {
    return
  }
  
  hasClearedPreview.value = false
  
  if (preview.value.includes('=')) {
    preview.value = ''
    displayValue.value = num
    firstOperand.value = null
    operator.value = null
    isResultLocked.value = false
    return
  }
  
  if (isNewNumber.value) {
    displayValue.value = num
    isNewNumber.value = false
  } else if (displayValue.value === '0') {
    displayValue.value = num
  } else {
    displayValue.value += num
  }
}

const handleDot = () => {
  if (isError.value) {
    return
  }
  
  if (!displayValue.value.includes('.')) {
    displayValue.value += '.'
  }
}

const handleOperator = (op) => {
  if (isError.value) {
    return
  }
  
  const formattedValue = formatNumber(displayValue.value)
  displayValue.value = formattedValue
  
  hasClearedPreview.value = false
  if (firstOperand.value === null) {
    firstOperand.value = parseFloat(formattedValue)
    operator.value = op
    const displayOp = op === '/' ? '÷' : op === '*' ? '×' : op
    preview.value = formattedValue + displayOp
    isNewNumber.value = true
  } else {
    handleEquals()
    const currentFormatted = formatNumber(displayValue.value)
    displayValue.value = currentFormatted
    firstOperand.value = parseFloat(currentFormatted)
    operator.value = op
    const displayOp = op === '/' ? '÷' : op === '*' ? '×' : op
    preview.value = currentFormatted + displayOp
    isNewNumber.value = true
  }
}

const handleEquals = () => {
  if (isError.value || firstOperand.value === null || operator.value === null) {
    return
  }
  
  const secondOperand = isNewNumber.value ? firstOperand.value : parseFloat(displayValue.value)
  let result
  
  switch (operator.value) {
    case '+':
      result = firstOperand.value + secondOperand
      break
    case '-':
      result = firstOperand.value - secondOperand
      break
    case '*':
      result = firstOperand.value * secondOperand
      break
    case '/':
      if (secondOperand === 0) {
        displayValue.value = '除数不能为0'
        isError.value = true
        return
      }
      result = firstOperand.value / secondOperand
      break
    default:
      return
  }
  
  if (result === Infinity || result === -Infinity) {
    displayValue.value = '数值溢出'
    isError.value = true
    return
  }
  
  const formattedResult = formatNumber(String(result))
  displayValue.value = formattedResult
  const displayOp = operator.value === '/' ? '÷' : operator.value === '*' ? '×' : operator.value
  const formattedFirstOperand = formatNumber(String(firstOperand.value))
  if (isNewNumber.value) {
    preview.value = formattedFirstOperand + displayOp + formattedFirstOperand + '='
  } else {
    const formattedSecondOperand = formatNumber(String(secondOperand))
    preview.value = formattedFirstOperand + displayOp + formattedSecondOperand + '='
  }
  firstOperand.value = null
  operator.value = null
  isNewNumber.value = false
  isResultLocked.value = true
}

const handleC = () => {
  preview.value = ''
  displayValue.value = '0'
  firstOperand.value = null
  operator.value = null
  isError.value = false
  isNewNumber.value = false
  isResultLocked.value = false
  hasClearedPreview.value = false
}

const handleCE = () => {
  if (isError.value) {
    return
  }
  displayValue.value = '0'
}

const handleBackspace = () => {
  if (isError.value) {
    preview.value = ''
    displayValue.value = '0'
    firstOperand.value = null
    operator.value = null
    isError.value = false
    isNewNumber.value = false
    isResultLocked.value = false
    hasClearedPreview.value = false
    return
  }
  
  if (preview.value.includes('=')) {
    if (!hasClearedPreview.value) {
      preview.value = ''
      hasClearedPreview.value = true
    }
    return
  }
  
  if (hasClearedPreview.value) {
    return
  }
  
  if (preview.value !== '' && operator.value !== null && isNewNumber.value) {
    return
  }
  
  if (displayValue.value.length > 1) {
    displayValue.value = displayValue.value.slice(0, -1)
  } else {
    displayValue.value = '0'
  }
}

const handleNegate = () => {
  if (isError.value) {
    return
  }
  
  if (displayValue.value === '0') {
    return
  }
  
  if (displayValue.value.startsWith('-')) {
    displayValue.value = displayValue.value.slice(1)
  } else {
    displayValue.value = '-' + displayValue.value
  }
}

const handleReciprocal = () => {
  if (isError.value) {
    return
  }
  
  const value = parseFloat(displayValue.value)
  if (value === 0) {
    displayValue.value = '除数不能为0'
    isError.value = true
    return
  }
  
  const result = 1 / value
  if (result === Infinity || result === -Infinity) {
    displayValue.value = '数值溢出'
    isError.value = true
    return
  }
  const formattedValue = formatNumber(String(value))
  const formattedResult = formatNumber(String(result))
  preview.value = `1/(${formattedValue})`
  displayValue.value = formattedResult
  firstOperand.value = null
  operator.value = null
  isNewNumber.value = true
  isResultLocked.value = true
}

const handleSquare = () => {
  if (isError.value) {
    return
  }
  
  const value = parseFloat(displayValue.value)
  const result = value * value
  if (result === Infinity || result === -Infinity) {
    displayValue.value = '数值溢出'
    isError.value = true
    return
  }
  const formattedValue = formatNumber(String(value))
  const formattedResult = formatNumber(String(result))
  preview.value = `sqr(${formattedValue})`
  displayValue.value = formattedResult
  firstOperand.value = null
  operator.value = null
  isNewNumber.value = true
  isResultLocked.value = true
}

const handleSquareRoot = () => {
  if (isError.value) {
    return
  }
  
  const value = parseFloat(displayValue.value)
  if (value < 0) {
    displayValue.value = '除数不能为0'
    isError.value = true
    return
  }
  
  const result = Math.sqrt(value)
  if (result === Infinity || result === -Infinity) {
    displayValue.value = '数值溢出'
    isError.value = true
    return
  }
  const formattedValue = formatNumber(String(value))
  const formattedResult = formatNumber(String(result))
  preview.value = `√(${formattedValue})`
  displayValue.value = formattedResult
  firstOperand.value = null
  operator.value = null
  isNewNumber.value = true
  isResultLocked.value = true
}

const handlePercent = () => {
  if (isError.value) {
    return
  }
  
  const value = parseFloat(displayValue.value)
  const result = value / 100
  const formattedResult = formatNumber(String(result))
  displayValue.value = formattedResult
}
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
  padding: 12px 16px 24px;
  background-color: #ffffff;
  text-align: right;
  overflow: hidden;
}

.preview-area {
  font-weight: 400;
  color: #6b7280;
  font-family: 'Segoe UI', 'Helvetica Neue', sans-serif;
  min-height: 24px;
  margin-bottom: 8px;
  width: 310px;
  height: 24px;
  overflow: hidden;
  white-space: nowrap;
  text-align: right;
}

.result-area {
  font-weight: 300;
  color: #111827;
  font-family: 'Segoe UI', 'Helvetica Neue', sans-serif;
  width: 310px;
  height: 56px;
  overflow: hidden;
  white-space: nowrap;
  text-align: right;
  line-height: 56px;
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
