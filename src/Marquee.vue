<script setup>
import icon from '@/assets/ticket_icon.svg'

defineProps({
    text: {type: String, default: 'Билеты'},
    repeat: {type: Number, default: 8},
})
</script>

<template> 
    <div class="marquee">
        <div class="track">
            <div v-for="g in 2" :key="g" :aria-hidden="g === 2" class="group">
                <div v-for="n in repeat" :key="n" class="item">
                    <img :src="icon" alt="" class="icon">
                    <span class="label">{{ text }}</span>
                </div>
            </div>
        </div>
    </div> 
</template>

<style scoped>
    .marquee {
        margin-top: 180px;
        overflow: hidden;
        background: var(--color-white);
        border-radius: 24px 24px 0 0;
        padding: 20px 0;
    }

    .track {
        display: flex;
        width: max-content;
        animation: scroll 30s linear infinite;
    }

    .group {
        display: flex;
        flex-shrink: 0;
    }

    .item {
        display: flex;
        align-items: center;
        gap: 30px;
        padding-right: 30px;
    }

    .icon {
        width: 85px;
        height: 85px;
        flex-shrink: 0;
    }

    .label {
        font-weight: 500;
        font-size: 86px;
        line-height: 100%;
        white-space: nowrap;
    }

    @keyframes scroll {
        to {
            transform: translateX(-50%);
        }
    }

    @media (prefers-reduced-motion: reduce) {
  .track {
    animation: none;
  }
}
</style>
