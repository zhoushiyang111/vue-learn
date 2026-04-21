<template>
  <li>
    <h2>{{ friendName }}{{isFavoriate?'(密友)':''}}</h2>
    <button @click="ToggleFavoriate"> 切换朋友状态</button>
    <button @click="toggleDetails">{{ detailsAreVisible ? '隐藏' : '显示' }} 详情</button>
    <button @click="dupdateName"> 修改昵称</button>
    <ul v-if="detailsAreVisible">

      <li>
        <strong>电话:</strong>
        {{ phoneNumber }}
      </li>
      <li>
        <strong>邮箱:</strong>
        {{ emailAddress }}
      </li>
    </ul>
  </li>

</template>
<script setup>
import {ref} from 'vue'

let detailsAreVisible = ref(false)

const props = defineProps({
  friendName: {
    type: String,
    required: true
  },
  phoneNumber: {
    type: String,
    required: true
  },
  emailAddress: {
    type: String,
    required: true
  },
  isFavoriate: {
    type: Boolean,
    required: true
  }
})

const emit = defineEmits(['toggle-favoriate', 'update-name'])

function toggleDetails() {
  detailsAreVisible.value = !detailsAreVisible.value
}

function ToggleFavoriate() {
  emit('toggle-favoriate')
}

function dupdateName() {
  emit('update-name')
}
</script>
<style scoped>
  li{border:1px solid red}
</style>