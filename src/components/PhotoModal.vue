<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const props = defineProps({
  photos: Array,
  start: { type: Number, default: 0 },
})
const emit = defineEmits(['close'])

const current = ref(props.start)

const next = () => { current.value = (current.value + 1) % props.photos.length }
const prev = () => { current.value = (current.value - 1 + props.photos.length) % props.photos.length }

function onKey(e) {
  if (e.key === 'Escape') emit('close')
  if (e.key === 'ArrowRight') next()
  if (e.key === 'ArrowLeft') prev()
}

onMounted(() => {
  window.addEventListener('keydown', onKey)
  document.body.style.overflow = 'hidden' 
})
onUnmounted(() => {
  window.removeEventListener('keydown', onKey)
  document.body.style.overflow = ''
})
</script>

<template>
  <Teleport to="body">
    <div class="modal" @click.self="emit('close')">
      <div class="modal__box">
        <img :src="photos[current]" alt="" class="modal__img" />

        <button class="modal__close" type="button" aria-label="Закрыть" @click="emit('close')">×</button>
        <button class="modal__arrow modal__arrow--prev" type="button" aria-label="Назад" @click="prev">←</button>
        <button class="modal__arrow modal__arrow--next" type="button" aria-label="Вперёд" @click="next">→</button>

        <div class="modal__dots">
          <span
            v-for="(p, i) in photos"
            :key="i"
            class="modal__dot"
            :class="{ 'modal__dot--active': i === current }"
            @click="current = i"
          ></span>
        </div>
      </div>
    </div>
  </Teleport>
</template>

<style scoped>
.modal {
  position: fixed;
  inset: 0;
  z-index: 100;
  display: flex;
  align-items: center;
  justify-content: center;
  background: var(--color-dark);
}

.modal__box {
  position: relative;
  width: min(1270px, calc(100vw - 200px));
  aspect-ratio: 1270 / 750;
}

.modal__img {
  display: block;
  width: 100%;
  height: 100%;
  object-fit: cover;
  border-radius: 40px;
}

.modal__close,
.modal__arrow {
  position: absolute;
  padding: 0;
  background: none;
  border: none;
  color: var(--color-white);
  font-family: inherit;
  font-size: 28px;
  line-height: 1;
  cursor: pointer;
  transition: color 0.2s;
}

.modal__close:hover,
.modal__arrow:hover {
  color: var(--color-lime);
}

.modal__close { top: 0; right: -50px; }

.modal__arrow { top: 50%; transform: translateY(-50%); }
.modal__arrow--prev { left: -50px; }
.modal__arrow--next { right: -50px; }


.modal__dots {
  position: absolute;
  top: calc(100% + 18px);
  left: 50%;
  transform: translateX(-50%);
  display: flex;
  gap: 6px;
}

.modal__dot {
  width: 17px;
  height: 8px;
  border-radius: 4px;
  background: var(--color-gray);
  cursor: pointer;
}

.modal__dot--active {
  background: var(--color-lime);
}

@media (max-width: 1024px) {
  .modal__box { width: calc(100vw - 94px); }
  .modal__img { border-radius: 30px; }
  .modal__close { top: -45px; right: 0; }
  .modal__arrow { top: calc(100% + 10px); transform: none; }
  .modal__arrow--prev { left: 0; }
  .modal__arrow--next { right: 0; }
}

@media (max-width: 768px) {
  .modal__box { width: calc(100vw - 36px); aspect-ratio: 4 / 3; }
  .modal__img { border-radius: 15px; }
  .modal__dot { width: 10px; }
}
</style>