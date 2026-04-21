<template>
    <div class="slot-container">
        <div class="slot-wrapper" :style="slotStyles.header">
            <slot name="header"></slot>
        </div>
        <div class="slot-wrapper" :style="slotStyles.middle">
            <slot name="middle"></slot>
        </div>
        <div class="slot-wrapper" :style="slotStyles.footer">
            <slot name="footer"></slot>
        </div>
    </div>
</template>

<script setup>
const props = defineProps({
    slotStyles: {
        type: Object,
        default: () => ({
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
    }
})
</script>

<style scoped>
.slot-container {
    width: 100%;
    margin: 0;
    padding: 0;
}

.slot-wrapper {
    margin: 0;
    padding: 0;
    transition: all 0.3s ease;
}
</style>
