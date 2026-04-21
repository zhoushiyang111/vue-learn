<template>
  <div class="interactive-demo">
    <h2 class="demo-title">Vue 3 交互式演示</h2>
    
    <!-- 演示标签页 -->
    <div class="demo-tabs">
      <button 
        v-for="(tab, index) in tabs" 
        :key="index"
        @click="activeTab = index"
        :class="['tab-btn', { active: activeTab === index }]"
      >
        {{ tab.name }}
      </button>
    </div>
    
    <!-- 响应式数据演示 -->
    <div v-if="activeTab === 0" class="demo-content">
      <div class="demo-section">
        <h3>1. 响应式数据演示</h3>
        <p class="demo-description">
          点击按钮或修改输入框，观察数据变化如何实时反映到视图中。
        </p>
        
        <div class="demo-playground">
          <div class="playground-controls">
            <div class="control-group">
              <label>用户名:</label>
              <input 
                v-model="user.name" 
                type="text" 
                placeholder="请输入用户名"
                class="form-input"
              />
            </div>
            
            <div class="control-group">
              <label>年龄:</label>
              <input 
                v-model.number="user.age" 
                type="number" 
                placeholder="请输入年龄"
                class="form-input"
              />
            </div>
            
            <div class="control-group">
              <label>状态:</label>
              <button 
                @click="toggleStatus" 
                :class="['status-btn', { active: user.isActive }]"
              >
                {{ user.isActive ? '活跃' : '非活跃' }}
              </button>
            </div>
            
            <div class="control-group">
              <label>计数器:</label>
              <div class="counter-controls">
                <button @click="count--" class="btn-small">-</button>
                <span class="count-display">{{ count }}</span>
                <button @click="count++" class="btn-small">+</button>
              </div>
            </div>
          </div>
          
          <div class="playground-result">
            <h4>实时结果展示:</h4>
            <div class="result-card">
              <p><strong>用户名:</strong> {{ user.name || '未设置' }}</p>
              <p><strong>年龄:</strong> {{ user.age || '未设置' }}</p>
              <p><strong>状态:</strong> 
                <span :class="['status-badge', { active: user.isActive }]">
                  {{ user.isActive ? '活跃' : '非活跃' }}
                </span>
              </p>
              <p><strong>计数器:</strong> 
                <span class="count-value">{{ count }}</span>
              </p>
            </div>
          </div>
        </div>
        
        <!-- 代码片段展示 -->
        <div class="code-section">
          <h4>关键代码片段:</h4>
          <div class="code-container">
            <pre><code>{{ reactiveCode }}</code></pre>
          </div>
          <button @click="copyCode(reactiveCode)" class="copy-btn">
            复制代码
          </button>
        </div>
      </div>
    </div>
    
    <!-- 计算属性演示 -->
    <div v-else-if="activeTab === 1" class="demo-content">
      <div class="demo-section">
        <h3>2. 计算属性演示</h3>
        <p class="demo-description">
          计算属性会根据依赖的响应式数据自动更新。修改数量或单价，观察总价的变化。
        </p>
        
        <div class="demo-playground">
          <div class="playground-controls">
            <div class="control-group">
              <label>商品名称:</label>
              <input 
                v-model="product.name" 
                type="text" 
                placeholder="请输入商品名称"
                class="form-input"
              />
            </div>
            
            <div class="control-group">
              <label>单价 (元):</label>
              <input 
                v-model.number="product.price" 
                type="number" 
                placeholder="请输入单价"
                class="form-input"
              />
            </div>
            
            <div class="control-group">
              <label>数量:</label>
              <div class="counter-controls">
                <button 
                  @click="decreaseQuantity" 
                  class="btn-small"
                >-</button>
                <span class="count-display">{{ product.quantity }}</span>
                <button @click="product.quantity++" class="btn-small">+</button>
              </div>
            </div>
            
            <div class="control-group">
              <label>折扣 (%):</label>
              <input 
                v-model.number="product.discount" 
                type="number" 
                min="0" 
                max="100"
                placeholder="请输入折扣"
                class="form-input"
              />
            </div>
          </div>
          
          <div class="playground-result">
            <h4>实时计算结果:</h4>
            <div class="result-card">
              <p><strong>商品:</strong> {{ product.name || '未设置' }}</p>
              <p><strong>单价:</strong> ¥{{ product.price || 0 }}</p>
              <p><strong>数量:</strong> {{ product.quantity }}</p>
              <p><strong>折扣:</strong> {{ product.discount }}%</p>
              <hr />
              <p><strong>原价:</strong> ¥{{ originalPrice }}</p>
              <p><strong>折扣金额:</strong> ¥{{ discountAmount }}</p>
              <p class="final-price"><strong>最终价格:</strong> ¥{{ finalPrice }}</p>
            </div>
          </div>
        </div>
        
        <!-- 代码片段展示 -->
        <div class="code-section">
          <h4>关键代码片段:</h4>
          <div class="code-container">
            <pre><code>{{ computedCode }}</code></pre>
          </div>
          <button @click="copyCode(computedCode)" class="copy-btn">
            复制代码
          </button>
        </div>
      </div>
    </div>
    
    <!-- 表单操作演示 -->
    <div v-else-if="activeTab === 2" class="demo-content">
      <div class="demo-section">
        <h3>3. 表单操作演示</h3>
        <p class="demo-description">
          演示受控表单的操作，包括添加、编辑、删除功能，以及实时验证。
        </p>
        
        <div class="demo-playground">
          <div class="playground-controls">
            <h4>添加/编辑任务:</h4>
            <div class="control-group">
              <label>任务标题:</label>
              <input 
                v-model="taskForm.title" 
                type="text" 
                placeholder="请输入任务标题"
                class="form-input"
              />
              <p v-if="formErrors.title" class="error-text">{{ formErrors.title }}</p>
            </div>
            
            <div class="control-group">
              <label>任务描述:</label>
              <textarea 
                v-model="taskForm.description" 
                placeholder="请输入任务描述"
                rows="3"
                class="form-textarea"
              ></textarea>
            </div>
            
            <div class="control-group">
              <label>优先级:</label>
              <select v-model="taskForm.priority" class="form-select">
                <option value="low">低</option>
                <option value="medium">中</option>
                <option value="high">高</option>
              </select>
            </div>
            
            <div class="form-actions">
              <button 
                @click="editingTaskIndex === -1 ? addTask() : updateTask()" 
                class="btn-primary"
              >
                {{ editingTaskIndex === -1 ? '添加任务' : '更新任务' }}
              </button>
              <button v-if="editingTaskIndex !== -1" @click="cancelEdit" class="btn-secondary">
                取消
              </button>
            </div>
          </div>
          
          <div class="playground-result">
            <h4>任务列表 ({{ tasks.length }} 个任务):</h4>
            <div v-if="tasks.length === 0" class="empty-list">
              暂无任务，请添加...
            </div>
            <div v-else class="task-list">
              <div 
                v-for="(task, index) in tasks" 
                :key="index"
                :class="['task-item', { completed: task.completed }]"
              >
                <div class="task-info">
                  <h5>
                    <input 
                      type="checkbox" 
                      v-model="task.completed"
                      class="task-checkbox"
                    />
                    {{ task.title }}
                    <span :class="['priority-badge', task.priority]">
                      {{ getPriorityLabel(task.priority) }}
                    </span>
                  </h5>
                  <p v-if="task.description">{{ task.description }}</p>
                  <span class="task-time">{{ formatTime(task.createdAt) }}</span>
                </div>
                <div class="task-actions">
                  <button @click="editTask(index)" class="btn-small btn-edit">
                    编辑
                  </button>
                  <button @click="deleteTask(index)" class="btn-small btn-delete">
                    删除
                  </button>
                </div>
              </div>
            </div>
          </div>
        </div>
        
        <!-- 代码片段展示 -->
        <div class="code-section">
          <h4>关键代码片段:</h4>
          <div class="code-container">
            <pre><code>{{ formCode }}</code></pre>
          </div>
          <button @click="copyCode(formCode)" class="copy-btn">
            复制代码
          </button>
        </div>
      </div>
    </div>
    
    <!-- 方法与事件演示 -->
    <div v-else-if="activeTab === 3" class="demo-content">
      <div class="demo-section">
        <h3>4. 方法与事件演示</h3>
        <p class="demo-description">
          演示 Vue 3 中方法定义和事件处理，包括点击事件、键盘事件、事件修饰符等。
        </p>
        
        <div class="demo-playground">
          <div class="playground-controls">
            <h4>事件演示:</h4>
            
            <div class="control-group">
              <label>点击计数:</label>
              <button @click="handleClick" class="btn-primary">
                点击我 ({{ clickCount }} 次)
              </button>
            </div>
            
            <div class="control-group">
              <label>键盘事件:</label>
              <input 
                v-model="keyboardInput"
                @keyup.enter="handleEnter"
                @keyup.space="handleSpace"
                placeholder="按 Enter 或 Space 键"
                class="form-input"
              />
              <p class="hint">按 Enter 提交，按 Space 清空</p>
            </div>
            
            <div class="control-group">
              <label>事件修饰符:</label>
              <div class="event-demo-box" @click="handleParentClick">
                <p>父元素 (点击我)</p>
                <button @click.stop="handleChildClick" class="btn-small">
                  子元素 (stop 修饰符)
                </button>
              </div>
              <p class="event-log">事件日志: {{ eventLog }}</p>
            </div>
            
            <div class="control-group">
              <label>防抖/节流演示:</label>
              <input 
                v-model="debounceInput"
                @input="handleDebounceInput"
                placeholder="输入内容观察防抖效果"
                class="form-input"
              />
              <p class="hint">实际处理值: {{ debouncedValue }}</p>
            </div>
          </div>
          
          <div class="playground-result">
            <h4>事件处理结果:</h4>
            <div class="result-card">
              <p><strong>点击次数:</strong> {{ clickCount }}</p>
              <p><strong>键盘输入:</strong> {{ keyboardInput || '无' }}</p>
              <p><strong>防抖输入:</strong> {{ debouncedValue || '无' }}</p>
              <hr />
              <h5>事件历史:</h5>
              <ul class="event-history">
                <li v-for="(event, index) in eventHistory" :key="index">
                  {{ event }}
                </li>
              </ul>
            </div>
          </div>
        </div>
        
        <!-- 代码片段展示 -->
        <div class="code-section">
          <h4>关键代码片段:</h4>
          <div class="code-container">
            <pre><code>{{ methodsCode }}</code></pre>
          </div>
          <button @click="copyCode(methodsCode)" class="copy-btn">
            复制代码
          </button>
        </div>
      </div>
    </div>
    
    <!-- 复制成功提示 -->
    <div v-if="copySuccess" class="copy-toast">
      代码已复制到剪贴板!
    </div>
  </div>
</template>

<script setup>
import { ref, reactive, computed, watch } from 'vue'

// 标签页配置
const tabs = [
  { name: '响应式数据' },
  { name: '计算属性' },
  { name: '表单操作' },
  { name: '方法与事件' }
]

const activeTab = ref(0)

// ==================== 响应式数据演示 ====================
const user = reactive({
  name: '',
  age: null,
  isActive: false
})

const count = ref(0)

const toggleStatus = () => {
  user.isActive = !user.isActive
}

// 响应式数据代码片段
const reactiveCode = `// 使用 ref 创建响应式基础数据
const count = ref(0)

// 使用 reactive 创建响应式对象
const user = reactive({
  name: '',
  age: null,
  isActive: false
})

// 修改响应式数据
count.value++
user.name = '新用户名'

// 在模板中使用
<div>{{ count }}</div>
<input v-model="user.name" />`

// ==================== 计算属性演示 ====================
const product = reactive({
  name: '',
  price: 0,
  quantity: 1,
  discount: 0
})

// 减少数量（至少为1）
const decreaseQuantity = () => {
  if (product.quantity > 1) {
    product.quantity--
  }
}

// 计算属性 - 会自动追踪依赖
const originalPrice = computed(() => {
  return (product.price * product.quantity).toFixed(2)
})

const discountAmount = computed(() => {
  return (product.price * product.quantity * (product.discount / 100)).toFixed(2)
})

const finalPrice = computed(() => {
  const price = product.price * product.quantity * (1 - product.discount / 100)
  return price.toFixed(2)
})

// 计算属性代码片段
const computedCode = `// 创建响应式数据
const product = reactive({
  name: '商品A',
  price: 100,
  quantity: 2,
  discount: 10
})

// 计算属性 - 自动追踪依赖
const originalPrice = computed(() => {
  return product.price * product.quantity
})

const discountAmount = computed(() => {
  return originalPrice.value * (product.discount / 100)
})

const finalPrice = computed(() => {
  return originalPrice.value - discountAmount.value
})

// 使用计算属性
console.log(finalPrice.value) // 180`

// ==================== 表单操作演示 ====================
const tasks = ref([])
const editingTaskIndex = ref(-1)

const taskForm = reactive({
  title: '',
  description: '',
  priority: 'medium'
})

const formErrors = reactive({
  title: ''
})

// 验证表单
const validateForm = () => {
  formErrors.title = ''
  
  if (!taskForm.title.trim()) {
    formErrors.title = '请输入任务标题'
    return false
  }
  
  return true
}

// 添加任务
const addTask = () => {
  if (!validateForm()) return
  
  tasks.value.push({
    title: taskForm.title,
    description: taskForm.description,
    priority: taskForm.priority,
    completed: false,
    createdAt: new Date()
  })
  
  resetTaskForm()
}

// 编辑任务
const editTask = (index) => {
  const task = tasks.value[index]
  taskForm.title = task.title
  taskForm.description = task.description
  taskForm.priority = task.priority
  editingTaskIndex.value = index
}

// 更新任务
const updateTask = () => {
  if (!validateForm()) return
  
  tasks.value[editingTaskIndex.value] = {
    ...tasks.value[editingTaskIndex.value],
    title: taskForm.title,
    description: taskForm.description,
    priority: taskForm.priority
  }
  
  resetTaskForm()
}

// 取消编辑
const cancelEdit = () => {
  resetTaskForm()
}

// 删除任务
const deleteTask = (index) => {
  if (confirm('确定要删除这个任务吗？')) {
    tasks.value.splice(index, 1)
  }
}

// 重置任务表单
const resetTaskForm = () => {
  taskForm.title = ''
  taskForm.description = ''
  taskForm.priority = 'medium'
  editingTaskIndex.value = -1
  formErrors.title = ''
}

// 获取优先级标签
const getPriorityLabel = (priority) => {
  const labels = {
    low: '低',
    medium: '中',
    high: '高'
  }
  return labels[priority] || priority
}

// 格式化时间
const formatTime = (date) => {
  if (!(date instanceof Date)) {
    date = new Date(date)
  }
  return date.toLocaleString('zh-CN')
}

// 表单操作代码片段
const formCode = `// 表单数据
const taskForm = reactive({
  title: '',
  description: '',
  priority: 'medium'
})

// 表单错误
const formErrors = reactive({
  title: ''
})

// 任务列表
const tasks = ref([])

// 添加任务
const addTask = () => {
  // 验证表单
  if (!taskForm.title.trim()) {
    formErrors.title = '请输入任务标题'
    return
  }
  
  // 添加到列表
  tasks.value.push({
    title: taskForm.title,
    description: taskForm.description,
    priority: taskForm.priority,
    completed: false,
    createdAt: new Date()
  })
  
  // 重置表单
  resetTaskForm()
}

// 编辑任务
const editTask = (index) => {
  const task = tasks.value[index]
  taskForm.title = task.title
  taskForm.description = task.description
  taskForm.priority = task.priority
}

// 删除任务
const deleteTask = (index) => {
  tasks.value.splice(index, 1)
}`

// ==================== 方法与事件演示 ====================
const clickCount = ref(0)
const keyboardInput = ref('')
const debounceInput = ref('')
const debouncedValue = ref('')
const eventLog = ref('等待事件...')
const eventHistory = ref([])

// 防抖计时器
let debounceTimer = null

// 点击事件处理
const handleClick = () => {
  clickCount.value++
  addEventHistory(`点击按钮，当前计数: ${clickCount.value}`)
}

// 键盘事件 - Enter
const handleEnter = () => {
  addEventHistory(`按 Enter 键，内容: ${keyboardInput.value}`)
}

// 键盘事件 - Space
const handleSpace = () => {
  keyboardInput.value = ''
  addEventHistory('按 Space 键，清空输入')
}

// 父元素点击
const handleParentClick = () => {
  eventLog.value = '父元素被点击'
  addEventHistory('父元素点击事件')
}

// 子元素点击 (使用 stop 修饰符)
const handleChildClick = () => {
  eventLog.value = '子元素被点击 (阻止冒泡)'
  addEventHistory('子元素点击事件 (stop 修饰符)')
}

// 防抖输入处理
const handleDebounceInput = () => {
  // 清除之前的计时器
  if (debounceTimer) {
    clearTimeout(debounceTimer)
  }
  
  // 设置新的计时器
  debounceTimer = setTimeout(() => {
    debouncedValue.value = debounceInput.value
    addEventHistory(`防抖处理完成: ${debounceInput.value}`)
  }, 500)
}

// 添加事件历史
const addEventHistory = (event) => {
  const time = new Date().toLocaleTimeString()
  eventHistory.value.unshift(`[${time}] ${event}`)
  
  // 只保留最近10条
  if (eventHistory.value.length > 10) {
    eventHistory.value.pop()
  }
}

// 方法与事件代码片段
const methodsCode = `// 点击事件
const handleClick = () => {
  console.log('按钮被点击')
}

// 键盘事件
const handleKeyup = (event) => {
  console.log('按键:', event.key)
}

// 事件修饰符
@click.stop="handleClick"  // 阻止事件冒泡
@click.prevent="handleClick"  // 阻止默认行为
@keyup.enter="handleEnter"  // 只监听 Enter 键
@keyup.space="handleSpace"  // 只监听 Space 键

// 防抖实现
let debounceTimer = null
const handleDebounceInput = () => {
  if (debounceTimer) {
    clearTimeout(debounceTimer)
  }
  
  debounceTimer = setTimeout(() => {
    // 实际处理逻辑
    console.log('防抖处理')
  }, 500)
}`

// ==================== 代码复制功能 ====================
const copySuccess = ref(false)

const copyCode = async (code) => {
  try {
    await navigator.clipboard.writeText(code)
    copySuccess.value = true
    
    setTimeout(() => {
      copySuccess.value = false
    }, 2000)
  } catch (err) {
    console.error('复制失败:', err)
  }
}
</script>

<style scoped>
.interactive-demo {
  max-width: 1200px;
  margin: 20px auto;
  padding: 20px;
  font-family: Arial, sans-serif;
}

.demo-title {
  text-align: center;
  color: #333;
  margin-bottom: 30px;
}

.demo-tabs {
  display: flex;
  gap: 10px;
  margin-bottom: 20px;
  flex-wrap: wrap;
}

.tab-btn {
  padding: 10px 20px;
  border: 2px solid #ddd;
  background: white;
  border-radius: 8px;
  cursor: pointer;
  font-size: 14px;
  transition: all 0.3s;
}

.tab-btn:hover {
  border-color: #4CAF50;
}

.tab-btn.active {
  background: #4CAF50;
  color: white;
  border-color: #4CAF50;
}

.demo-content {
  animation: fadeIn 0.3s ease;
}

@keyframes fadeIn {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}

.demo-section {
  background: #f9f9f9;
  border-radius: 12px;
  padding: 20px;
  margin-bottom: 20px;
}

.demo-section h3 {
  color: #333;
  margin-top: 0;
}

.demo-description {
  color: #666;
  margin-bottom: 20px;
}

.demo-playground {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 30px;
  margin-bottom: 30px;
}

@media (max-width: 768px) {
  .demo-playground {
    grid-template-columns: 1fr;
  }
}

.playground-controls,
.playground-result {
  background: white;
  border-radius: 8px;
  padding: 20px;
  border: 1px solid #ddd;
}

.playground-controls h4,
.playground-result h4 {
  margin-top: 0;
  color: #333;
}

.control-group {
  margin-bottom: 15px;
}

.control-group label {
  display: block;
  margin-bottom: 5px;
  font-weight: bold;
  color: #555;
}

.form-input,
.form-textarea,
.form-select {
  width: 100%;
  padding: 8px 12px;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 14px;
  box-sizing: border-box;
}

.form-input:focus,
.form-textarea:focus,
.form-select:focus {
  outline: none;
  border-color: #4CAF50;
  box-shadow: 0 0 5px rgba(76, 175, 80, 0.3);
}

.form-textarea {
  resize: vertical;
  min-height: 80px;
}

.counter-controls {
  display: flex;
  align-items: center;
  gap: 10px;
}

.count-display {
  min-width: 40px;
  text-align: center;
  font-size: 18px;
  font-weight: bold;
}

.count-value {
  font-size: 24px;
  font-weight: bold;
  color: #4CAF50;
}

.status-btn {
  padding: 8px 16px;
  border: 2px solid #ddd;
  background: white;
  border-radius: 4px;
  cursor: pointer;
  transition: all 0.3s;
}

.status-btn.active {
  background: #4CAF50;
  color: white;
  border-color: #4CAF50;
}

.status-badge {
  padding: 2px 8px;
  border-radius: 12px;
  font-size: 12px;
  background: #ddd;
  color: #666;
}

.status-badge.active {
  background: #d4edda;
  color: #155724;
}

.result-card {
  background: #f8f9fa;
  border-radius: 8px;
  padding: 15px;
}

.result-card p {
  margin: 10px 0;
  color: #333;
}

.result-card hr {
  border: none;
  border-top: 1px solid #ddd;
  margin: 15px 0;
}

.final-price {
  font-size: 18px;
  font-weight: bold;
  color: #e53935;
}

.form-actions {
  display: flex;
  gap: 10px;
  margin-top: 15px;
}

.btn-primary,
.btn-secondary,
.btn-small {
  padding: 8px 16px;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 14px;
  transition: all 0.3s;
}

.btn-primary {
  background: #4CAF50;
  color: white;
}

.btn-primary:hover {
  background: #45a049;
}

.btn-secondary {
  background: #f0f0f0;
  color: #333;
  border: 1px solid #ddd;
}

.btn-secondary:hover {
  background: #e0e0e0;
}

.btn-small {
  padding: 5px 10px;
  font-size: 12px;
}

.btn-edit {
  background: #2196F3;
  color: white;
}

.btn-edit:hover {
  background: #1976D2;
}

.btn-delete {
  background: #f44336;
  color: white;
}

.btn-delete:hover {
  background: #d32f2f;
}

.error-text {
  color: #f44336;
  font-size: 12px;
  margin-top: 5px;
}

.empty-list {
  text-align: center;
  padding: 20px;
  color: #999;
}

.task-list {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.task-item {
  background: white;
  border: 1px solid #ddd;
  border-radius: 8px;
  padding: 12px;
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  gap: 10px;
}

.task-item.completed {
  opacity: 0.7;
  background: #f9f9f9;
}

.task-item.completed h5 {
  text-decoration: line-through;
}

.task-info {
  flex: 1;
}

.task-info h5 {
  margin: 0 0 5px 0;
  color: #333;
  display: flex;
  align-items: center;
  gap: 8px;
}

.task-info p {
  margin: 5px 0;
  color: #666;
  font-size: 13px;
}

.task-time {
  font-size: 11px;
  color: #999;
}

.task-actions {
  display: flex;
  gap: 5px;
}

.task-checkbox {
  cursor: pointer;
}

.priority-badge {
  padding: 2px 6px;
  border-radius: 4px;
  font-size: 11px;
}

.priority-badge.low {
  background: #e8f5e9;
  color: #2e7d32;
}

.priority-badge.medium {
  background: #fff3e0;
  color: #ef6c00;
}

.priority-badge.high {
  background: #ffebee;
  color: #c62828;
}

.event-demo-box {
  background: #e3f2fd;
  border: 2px dashed #2196F3;
  border-radius: 8px;
  padding: 15px;
  text-align: center;
}

.event-demo-box p {
  margin: 0 0 10px 0;
  color: #1976D2;
}

.event-log {
  margin-top: 10px;
  font-size: 12px;
  color: #666;
  background: #f5f5f5;
  padding: 8px;
  border-radius: 4px;
}

.hint {
  font-size: 11px;
  color: #999;
  margin-top: 5px;
}

.event-history {
  list-style: none;
  padding: 0;
  margin: 0;
  max-height: 200px;
  overflow-y: auto;
}

.event-history li {
  font-size: 12px;
  color: #666;
  padding: 5px 0;
  border-bottom: 1px solid #eee;
}

.event-history li:last-child {
  border-bottom: none;
}

.code-section {
  margin-top: 30px;
}

.code-section h4 {
  color: #333;
  margin-bottom: 10px;
}

.code-container {
  background: #2d2d2d;
  border-radius: 8px;
  padding: 15px;
  overflow-x: auto;
}

.code-container pre {
  margin: 0;
}

.code-container code {
  color: #f8f8f2;
  font-family: 'Consolas', 'Monaco', 'Courier New', monospace;
  font-size: 13px;
  line-height: 1.5;
  white-space: pre-wrap;
}

.copy-btn {
  margin-top: 10px;
  padding: 6px 12px;
  background: #607d8b;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 12px;
  transition: all 0.3s;
}

.copy-btn:hover {
  background: #455a64;
}

.copy-toast {
  position: fixed;
  bottom: 20px;
  right: 20px;
  background: #4CAF50;
  color: white;
  padding: 12px 20px;
  border-radius: 8px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
  animation: slideIn 0.3s ease;
  z-index: 1000;
}

@keyframes slideIn {
  from { transform: translateY(20px); opacity: 0; }
  to { transform: translateY(0); opacity: 1; }
}
</style>