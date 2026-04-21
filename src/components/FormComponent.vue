<template>
  <div class="form-container">
    <h2>表单与请求功能</h2>
    
    <!-- 表单区域 -->
    <form @submit.prevent="handleSubmit" class="form">
      <div class="form-group">
        <label for="textContent">文字内容:</label>
        <textarea
          id="textContent"
          v-model="formData.textContent"
          placeholder="请输入文字内容..."
          rows="4"
          class="form-textarea"
        ></textarea>
        <div v-if="errors.textContent" class="error-message">
          {{ errors.textContent }}
        </div>
      </div>
      
      <div class="form-actions">
        <button 
          type="submit" 
          :disabled="isSubmitting" 
          class="btn btn-primary"
        >
          {{ isSubmitting ? '提交中...' : '提交' }}
        </button>
        <button 
          type="button" 
          @click="resetForm" 
          class="btn btn-secondary"
        >
          重置
        </button>
      </div>
    </form>
    
    <!-- 提交状态提示 -->
    <div v-if="submitStatus === 'success'" class="status-message success">
      提交成功！
    </div>
    <div v-else-if="submitStatus === 'error'" class="status-message error">
      提交失败，请重试！
    </div>
    
    <!-- 已添加的文字列表 -->
    <div class="text-list-container">
      <h3>已添加的文字列表</h3>
      <div v-if="textList.length === 0" class="empty-message">
        暂无文字内容，请添加...
      </div>
      <div v-else class="text-list">
        <div 
          v-for="(item, index) in textList" 
          :key="index" 
          class="text-item"
        >
          <div class="text-content">
            <p>{{ item.content }}</p>
            <span class="text-time">{{ formatTime(item.createdAt) }}</span>
          </div>
          <div class="text-actions">
            <button 
              @click="editText(index)" 
              class="btn btn-small btn-edit"
            >
              编辑
            </button>
            <button 
              @click="deleteText(index)" 
              class="btn btn-small btn-delete"
            >
              删除
            </button>
          </div>
        </div>
      </div>
    </div>
    
    <!-- 编辑弹窗 -->
    <div v-if="isEditing" class="modal-overlay">
      <div class="modal">
        <h3>编辑文字</h3>
        <textarea
          v-model="editingContent"
          rows="4"
          class="form-textarea"
        ></textarea>
        <div class="modal-actions">
          <button @click="saveEdit" class="btn btn-primary">保存</button>
          <button @click="cancelEdit" class="btn btn-secondary">取消</button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, reactive, computed } from 'vue'

// 表单数据 - 受控表单
const formData = reactive({
  textContent: ''
})

// 表单错误
const errors = reactive({
  textContent: ''
})

// 提交状态
const isSubmitting = ref(false)
const submitStatus = ref('') // 'success', 'error', ''

// 文字列表
const textList = ref([])

// 编辑相关状态
const isEditing = ref(false)
const editingIndex = ref(-1)
const editingContent = ref('')

// 计算属性 - 表单是否有效
const isFormValid = computed(() => {
  return formData.textContent.trim() !== ''
})

// 验证表单
const validateForm = () => {
  errors.textContent = ''
  
  if (!formData.textContent.trim()) {
    errors.textContent = '请输入文字内容'
    return false
  }
  
  return true
}

// 模拟API请求
const mockApiRequest = async (data) => {
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      // 模拟90%成功率
      if (Math.random() > 0.1) {
        resolve({
          success: true,
          message: '提交成功',
          data: data
        })
      } else {
        reject(new Error('网络错误'))
      }
    }, 1000)
  })
}

// 处理表单提交
const handleSubmit = async () => {
  if (!validateForm()) {
    return
  }
  
  isSubmitting.value = true
  submitStatus.value = ''
  
  try {
    // 模拟API请求
    const response = await mockApiRequest({
      content: formData.textContent
    })
    
    // 提交成功，添加到列表
    textList.value.push({
      content: formData.textContent,
      createdAt: new Date()
    })
    
    submitStatus.value = 'success'
    resetForm()
    
    // 3秒后清除成功状态
    setTimeout(() => {
      submitStatus.value = ''
    }, 3000)
    
  } catch (error) {
    submitStatus.value = 'error'
    
    // 3秒后清除错误状态
    setTimeout(() => {
      submitStatus.value = ''
    }, 3000)
  } finally {
    isSubmitting.value = false
  }
}

// 重置表单
const resetForm = () => {
  formData.textContent = ''
  errors.textContent = ''
}

// 编辑文字
const editText = (index) => {
  editingIndex.value = index
  editingContent.value = textList.value[index].content
  isEditing.value = true
}

// 保存编辑
const saveEdit = () => {
  if (editingContent.value.trim() === '') {
    alert('文字内容不能为空')
    return
  }
  
  textList.value[editingIndex.value].content = editingContent.value
  isEditing.value = false
  editingIndex.value = -1
  editingContent.value = ''
}

// 取消编辑
const cancelEdit = () => {
  isEditing.value = false
  editingIndex.value = -1
  editingContent.value = ''
}

// 删除文字
const deleteText = (index) => {
  if (confirm('确定要删除这条文字吗？')) {
    textList.value.splice(index, 1)
  }
}

// 格式化时间
const formatTime = (date) => {
  if (!(date instanceof Date)) {
    date = new Date(date)
  }
  return date.toLocaleString('zh-CN', {
    year: 'numeric',
    month: '2-digit',
    day: '2-digit',
    hour: '2-digit',
    minute: '2-digit',
    second: '2-digit'
  })
}
</script>

<style scoped>
.form-container {
  max-width: 800px;
  margin: 20px auto;
  padding: 20px;
  font-family: Arial, sans-serif;
}

h2, h3 {
  color: #333;
  margin-bottom: 15px;
}

.form {
  background: #f9f9f9;
  padding: 20px;
  border-radius: 8px;
  margin-bottom: 20px;
}

.form-group {
  margin-bottom: 15px;
}

.form-group label {
  display: block;
  margin-bottom: 5px;
  font-weight: bold;
  color: #555;
}

.form-textarea {
  width: 100%;
  padding: 10px;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 14px;
  resize: vertical;
  box-sizing: border-box;
}

.form-textarea:focus {
  outline: none;
  border-color: #4CAF50;
  box-shadow: 0 0 5px rgba(76, 175, 80, 0.3);
}

.error-message {
  color: #f44336;
  font-size: 12px;
  margin-top: 5px;
}

.form-actions {
  display: flex;
  gap: 10px;
}

.btn {
  padding: 8px 16px;
  border: none;
  border-radius: 4px;
  font-size: 14px;
  cursor: pointer;
  transition: all 0.3s;
}

.btn:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}

.btn-primary {
  background-color: #4CAF50;
  color: white;
}

.btn-primary:hover:not(:disabled) {
  background-color: #45a049;
}

.btn-secondary {
  background-color: #f0f0f0;
  color: #333;
  border: 1px solid #ddd;
}

.btn-secondary:hover {
  background-color: #e0e0e0;
}

.btn-small {
  padding: 5px 10px;
  font-size: 12px;
}

.btn-edit {
  background-color: #2196F3;
  color: white;
}

.btn-edit:hover {
  background-color: #1976D2;
}

.btn-delete {
  background-color: #f44336;
  color: white;
}

.btn-delete:hover {
  background-color: #d32f2f;
}

.status-message {
  padding: 10px;
  border-radius: 4px;
  margin-bottom: 20px;
  text-align: center;
}

.status-message.success {
  background-color: #d4edda;
  color: #155724;
  border: 1px solid #c3e6cb;
}

.status-message.error {
  background-color: #f8d7da;
  color: #721c24;
  border: 1px solid #f5c6cb;
}

.text-list-container {
  background: #f9f9f9;
  padding: 20px;
  border-radius: 8px;
}

.empty-message {
  color: #999;
  text-align: center;
  padding: 20px;
}

.text-list {
  display: flex;
  flex-direction: column;
  gap: 15px;
}

.text-item {
  background: white;
  padding: 15px;
  border-radius: 4px;
  border: 1px solid #ddd;
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  gap: 15px;
}

.text-content {
  flex: 1;
}

.text-content p {
  margin: 0 0 5px 0;
  color: #333;
  line-height: 1.5;
}

.text-time {
  font-size: 12px;
  color: #999;
}

.text-actions {
  display: flex;
  gap: 8px;
  flex-shrink: 0;
}

.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(0, 0, 0, 0.5);
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 1000;
}

.modal {
  background: white;
  padding: 20px;
  border-radius: 8px;
  width: 90%;
  max-width: 500px;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
}

.modal h3 {
  margin-top: 0;
  margin-bottom: 15px;
}

.modal-actions {
  display: flex;
  justify-content: flex-end;
  gap: 10px;
  margin-top: 15px;
}
</style>