<template>
  <div class="category">
    <h3>{{ title }}</h3>
    <div class="content">
    <slot>
        <ul>
            <li v-for="item in items" :key="item.id">
                {{ item.name }}
            </li>
        </ul>
    </slot>
    </div>
  </div>
</template>
<script setup>
import { ref } from 'vue'

const props = defineProps({
    title: {
        type: String,
        default: 'xxx分类'
    },
    items: {
        type: Array,
        default: () => []
    }
})
const msg = ref('hahha')
</script>
<style scoped>
.category {
    width: 250px;
    background-color: skyblue;
    border-radius: 8px;
    overflow: hidden;
    box-shadow: 0 4px 15px rgba(0, 0, 0, 0.2);
}
h3{
    background-color: orange;
    text-align: center;
    margin: 0;
    padding: 15px;
    color: white;
    font-size: 18px;
}
.content {
    padding: 15px;
}
ul {
    list-style: none;
    padding: 0;
    margin: 0;
}
li {
    padding: 10px 0;
    border-bottom: 1px solid rgba(255, 255, 255, 0.3);
    color: #333;
    font-size: 14px;
}
li:last-child {
    border-bottom: none;
}
:deep(video) {
    width: 100%;
    display: block;
    border-radius: 4px;
}
:deep(img) {
    width: 100%;
    display: block;
    border-radius: 4px;
}
</style>
