<template>
  <div class="container">
    <vue-slot :slotStyles="slotStyles">
      <template v-slot:[headerSlot]>
        <div class="slot-content header" :style="contentStyles">
          {{ headerContent }}
        </div>
      </template>
      <template v-slot:[middleSlot]>
        <div class="slot-content middle" :style="contentStyles">
          {{ middleContent }}
        </div>
      </template>
      <template v-slot:[footerSlot]>
        <div class="slot-content footer" :style="contentStyles">
          {{ footerContent }}
        </div>
      </template>
    </vue-slot>
    
    <div class="button-container">
      <button @click="updateContent" class="btn">更新内容</button>
      <button @click="resetContent" class="btn">还原原样</button>
    </div>
    
    <!-- 表单组件 -->
    <FormComponent />
    
    <!-- 交互式演示组件 -->
    <InteractiveDemo />
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'
import VueSlot from './components/vue-slot.vue'
import FormComponent from './components/FormComponent.vue'
import InteractiveDemo from './components/InteractiveDemo.vue'

// 插槽名称
const headerSlot = ref('header')
const middleSlot = ref('middle')
const footerSlot = ref('footer')

// 插槽内容
const headerContent = ref('这是默认的头部')
const middleContent = ref('这是默认的中间')
const footerContent = ref('这是默认的尾部')

// 是否更新状态
const isUpdated = ref(false)

// 插槽样式
const slotStyles = ref({
  header: {
    backgroundColor: 'white',
    color: '#333'
  },
  middle: {
    backgroundColor: '#e0e0e0',
    color: '#333'
  },
  footer: {
    backgroundColor: '#f0f0f0',
    color: '#333'
  }
})

// 内容样式
const contentStyles = computed(() => {
  return {
    textAlign: isUpdated.value ? 'center' : 'left'
  }
})

// 更新内容
function updateContent() {
  headerContent.value = '这是新的头部'
  middleContent.value = '这是新的中间'
  footerContent.value = '这是新的尾部'
  
  slotStyles.value = {
    header: {
      backgroundColor: 'green',
      color: 'white'
    },
    middle: {
      backgroundColor: 'pink',
      color: 'black'
    },
    footer: {
      backgroundColor: 'yellow',
      color: 'black'
    }
  }
  
  isUpdated.value = true
}

// 还原原样
function resetContent() {
  headerContent.value = '这是默认的头部'
  middleContent.value = '这是默认的中间'
  footerContent.value = '这是默认的尾部'
  
  slotStyles.value = {
    header: {
      backgroundColor: 'white',
      color: '#333'
    },
    middle: {
      backgroundColor: '#e0e0e0',
      color: '#333'
    },
    footer: {
      backgroundColor: '#f0f0f0',
      color: '#333'
    }
  }
  
  isUpdated.value = false
}
</script>

<style scoped>
.container {
  max-width: 100%;
  margin: 0;
  padding: 0;
  font-family: Arial, sans-serif;
}

.button-container {
  display: flex;
  justify-content: center;
  padding: 10px;
  gap: 20px;
  margin-top: 0;
}

.btn {
  width: 120px;
  height: 35px;
  margin: 10px;
  border-radius: 10px;
  border: 1px solid #ddd;
  background: #f0f0f0;
  color: #333;
  font-size: 14px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s;
}

.btn:hover {
  background: #e0e0e0;
  transform: translateY(-2px);
}

.slot-content {
  padding: 10px;
  font-size: 16px;
  font-weight: normal;
  margin: 0;
}

.header {
  min-height: 40px;
  display: block;
}

.middle {
  min-height: 300px;
  display: block;
}

.footer {
  min-height: 40px;
  display: block;
}
</style>
