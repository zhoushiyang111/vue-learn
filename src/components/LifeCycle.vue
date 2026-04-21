<template>
    <div class="expense-tracker">
        <div class="header">
            <img src="https://trae-api-cn.mchost.guru/api/ide/v1/text_to_image?prompt=notebook%20icon%20simple%20flat%20design&image_size=square" alt="记账本" class="icon">
            <h2>个人记账本</h2>
        </div>
        
        <div class="input-section">
            <input 
                v-model="newExpense" 
                type="text" 
                placeholder="记录一笔支出（如: 吃饭 20）"
                class="expense-input"
            >
            <button @click="addExpense" class="save-btn">保存账单</button>
        </div>
        
        <div class="records-section">
            <h3>账单记录</h3>
            <ul v-if="expenses.length > 0" class="expense-list">
                <li v-for="(expense, index) in expenses" :key="index" class="expense-item">
                    <span class="expense-desc">{{ expense.description }}</span>
                    <span class="expense-amount">{{ expense.amount }}</span>
                    <button @click="editExpense(index)" class="edit-btn">修改</button>
                </li>
            </ul>
            <div v-else class="empty-records">
                暂无账单记录
            </div>
        </div>
        
        <div class="total-section">
            <h3>总支出: ¥{{ totalExpense }}</h3>
        </div>
        
        <button @click="closeTracker" class="close-btn">关闭记账本</button>
    </div>
</template>

<script setup>
import { ref, computed, onMounted, onBeforeUnmount } from 'vue'

const emit = defineEmits(['close'])

const newExpense = ref('')
const expenses = ref([])
const isEditing = ref(false)
const editingIndex = ref(-1)

// 计算总支出
const totalExpense = computed(() => {
    return expenses.value.reduce((total, expense) => total + expense.amount, 0)
})

// 添加支出
function addExpense() {
    if (!newExpense.value.trim()) return
    
    const [description, amount] = newExpense.value.split(' ')
    if (!description || !amount || isNaN(Number(amount))) {
        alert('请按格式输入: 描述 金额')
        return
    }
    
    if (isEditing.value && editingIndex.value >= 0) {
        // 修改现有支出
        expenses.value[editingIndex.value] = {
            description: description.trim(),
            amount: Number(amount)
        }
        isEditing.value = false
        editingIndex.value = -1
    } else {
        // 添加新支出
        expenses.value.push({
            description: description.trim(),
            amount: Number(amount)
        })
    }
    
    newExpense.value = ''
    saveToLocalStorage()
}

// 编辑支出
function editExpense(index) {
    const expense = expenses.value[index]
    newExpense.value = `${expense.description} ${expense.amount}`
    isEditing.value = true
    editingIndex.value = index
    // 聚焦输入框
    setTimeout(() => {
        document.querySelector('.expense-input').focus()
    }, 100)
}

// 关闭记账本
function closeTracker() {
    // 通知父组件关闭记账本
    emit('close')
}

// 保存到本地存储
function saveToLocalStorage() {
    localStorage.setItem('expenses', JSON.stringify(expenses.value))
}

// 从本地存储加载数据
function loadFromLocalStorage() {
    const saved = localStorage.getItem('expenses')
    if (saved) {
        expenses.value = JSON.parse(saved)
    }
}

// 生命周期钩子
onMounted(() => {
    console.log('记账本组件挂载完成')
    // 组件挂载时加载数据
    loadFromLocalStorage()
    console.log('已从本地存储加载数据:', expenses.value)
})

onBeforeUnmount(() => {
    console.log('记账本组件卸载前')
    // 组件卸载前保存数据
    saveToLocalStorage()
    console.log('数据已保存到本地存储')
})

// 初始化示例数据
if (expenses.value.length === 0) {
    expenses.value = [
        { description: '早餐', amount: 10 },
        { description: '交通', amount: 5 },
        { description: '购物', amount: 50 }
    ]
    saveToLocalStorage()
}
</script>

<style scoped>
.expense-tracker {
    max-width: 500px;
    margin: 40px auto;
    padding: 30px;
    background: white;
    border-radius: 12px;
    box-shadow: 0 4px 20px rgba(0, 0, 0, 0.1);
    font-family: 'Arial', sans-serif;
}

.header {
    display: flex;
    align-items: center;
    margin-bottom: 30px;
    padding-bottom: 20px;
    border-bottom: 2px solid #f0f0f0;
}

.icon {
    width: 40px;
    height: 40px;
    margin-right: 15px;
}

.header h2 {
    font-size: 24px;
    color: #333;
    margin: 0;
}

.input-section {
    display: flex;
    margin-bottom: 30px;
    gap: 10px;
}

.expense-input {
    flex: 1;
    padding: 12px 16px;
    border: 2px solid #ddd;
    border-radius: 8px;
    font-size: 16px;
    outline: none;
    transition: border-color 0.3s;
}

.expense-input:focus {
    border-color: #667eea;
    box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.1);
}

.save-btn {
    padding: 0 24px;
    background: #667eea;
    color: white;
    border: none;
    border-radius: 8px;
    font-size: 16px;
    font-weight: 600;
    cursor: pointer;
    transition: all 0.3s;
}

.save-btn:hover {
    background: #5a6edb;
    transform: translateY(-2px);
    box-shadow: 0 4px 12px rgba(102, 126, 234, 0.3);
}

.records-section {
    margin-bottom: 30px;
}

.records-section h3 {
    font-size: 18px;
    color: #333;
    margin-bottom: 15px;
}

.expense-list {
    list-style: none;
    padding: 0;
    margin: 0;
}

.expense-item {
    display: flex;
    align-items: center;
    padding: 12px 16px;
    background: #f8f9fa;
    border-radius: 8px;
    margin-bottom: 10px;
    transition: background 0.3s;
}

.expense-item:hover {
    background: #f0f2f5;
}

.expense-desc {
    flex: 1;
    font-size: 16px;
    color: #333;
}

.expense-amount {
    margin-right: 20px;
    font-size: 16px;
    font-weight: 600;
    color: #333;
}

.edit-btn {
    padding: 6px 12px;
    background: #ffc107;
    color: #333;
    border: none;
    border-radius: 4px;
    font-size: 14px;
    cursor: pointer;
    transition: all 0.3s;
}

.edit-btn:hover {
    background: #e0a800;
    transform: translateY(-1px);
}

.empty-records {
    padding: 20px;
    text-align: center;
    color: #666;
    background: #f8f9fa;
    border-radius: 8px;
}

.total-section {
    margin-bottom: 30px;
    padding: 20px;
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    border-radius: 8px;
    color: white;
    text-align: center;
}

.total-section h3 {
    font-size: 20px;
    margin: 0;
    font-weight: 600;
}

.close-btn {
    width: 100%;
    padding: 14px;
    background: #28a745;
    color: white;
    border: none;
    border-radius: 8px;
    font-size: 16px;
    font-weight: 600;
    cursor: pointer;
    transition: all 0.3s;
}

.close-btn:hover {
    background: #218838;
    transform: translateY(-2px);
    box-shadow: 0 4px 12px rgba(40, 167, 69, 0.3);
}
</style>
