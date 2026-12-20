<script setup>
    defineProps({
        icon: String,
        title: String,
    })    
</script>

<template>
    <div class="section-title">
        <img :src="icon" alt="">
        <h3>{{ title }}</h3>
    </div>
</template>

<style scoped>
    
    .section-title {
        display: flex;
        gap: 40px;
        align-items: center;
    }


.section-title img {
  width: 85px;
  height: 85px;
  flex-shrink: 0;
}

.section-title h3 {
    font-weight: 500;
    font-size: 50px;
    line-height: 100%;
}
</style>