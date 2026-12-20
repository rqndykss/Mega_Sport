<script setup>
import SectionTitle from './SectionTitle.vue'
import { ref } from 'vue'
import PhotoModal from './PhotoModal.vue'


import Participants_icon from '../assets/Participants_icon.svg'
import arrowUp from '../assets/arrow_up_right.svg'

import p1 from '../assets/participants/1.jpg'
import p2 from '../assets/participants/2.jpg'
import p3 from '../assets/participants/3.jpg'
import p4 from '../assets/participants/4.jpg'
import p5 from '../assets/participants/5.jpg'

const leftPhotos = [p1, p2]
const rightPhotos = [p3, p4, p5]
const isOpen = ref(false)
const gallery = Object.values(
  import.meta.glob('../assets/gallery/*.jpg', { eager: true, import: 'default' })
)
</script>

<template>
  <section class="participants" id="participants">
    <div class="container participants__inner">

    
      <div class="participants__head">
        <SectionTitle :icon="Participants_icon" title="Участники" />

        <p class="participants__text">
          Экспонатами фестиваля будут являться редкие и яркие автомобили, мотоциклы,
          внедорожная, водная и военная техника, новинки автопрома. Вы сможете
          познакомиться советской, японской, американской, итальянской, французской
          и британской классикой автомобилестроения, гражданскими спортивными
          автомобилями, тюнинг проектами, гоночными автомобилями, внедорожниками
          и вездеходами и автомобилями для путешествий и мотоциклами различных
          классов. Все это под открытым небом в одной из лучших локаций Москвы.
        </p>
      </div>

     
      <div class="participants__col participants__col--left">
        <img
          v-for="src in leftPhotos"
          :key="src"
          :src="src"
          alt=""
          class="participants__photo"
        />

        <a href="#" class="more" @click.prevent="isOpen = true">
  <span>Ещё фото</span>
  <img :src="arrowUp" alt="" />
</a>
      </div>

     
      <div class="participants__col participants__col--right">
        <img
          v-for="src in rightPhotos"
          :key="src"
          :src="src"
          alt=""
          class="participants__photo"
        />
      </div>

    </div>
    <PhotoModal v-if="isOpen" :photos="gallery" @close="isOpen = false" />
  </section>
</template>

<style scoped>
.participants {
  padding: 200px 0;
  background: var(--color-dark);
  color: var(--color-white);
  border-radius: 60px;
}


.participants__inner {
  display: grid;
  grid-template-columns: minmax(0, 65fr) minmax(0, 75fr);
  grid-template-rows: auto 1fr;
  column-gap: 130px;
  row-gap: 142px;
  align-items: start;
}

.participants__head {
  grid-column: 1;
  grid-row: 1;
}

.participants__col {
  display: flex;
  flex-direction: column;
  gap: 130px;
}

.participants__col--left {
  grid-column: 1;
  grid-row: 2;
}

.participants__col--right {
  grid-column: 2;
  grid-row: 1 / span 2;
}

.participants__text {
  margin: 50px 0 0;
  font-size: 16px;
  line-height: 1.5;
}

.participants__photo {
  display: block;
  width: 100%;
  aspect-ratio: 1;
  object-fit: cover;
  border-radius: 40px;
}

.participants__col--right .participants__photo:last-child {
  aspect-ratio: 5 / 4;
}

.more {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  height: 212px;
  padding: 40px;
  box-sizing: border-box;
  background: var(--color-blue);
  border-radius: 40px;
  color: var(--color-white);
  font-size: 20px;
  line-height: 1.5;
  font-weight: 500;
  text-decoration: none;
}

.more img {
  width: 28px;
  height: 28px;
}


@media (max-width: 1024px) {
  .participants {
    padding: 100px 0;
    border-radius: 40px;
  }

  .participants__inner {
    grid-template-columns: minmax(0, 400fr) minmax(0, 450fr);
    column-gap: 80px;
    row-gap: 80px;
  }

  .participants__col {
    gap: 80px;
  }

  .participants__text {
    margin-top: 30px;
    font-size: 15px;
  }

  .participants__photo {
    border-radius: 30px;
  }

  .participants__col--right .participants__photo:last-child {
    aspect-ratio: 6 / 5;
  }

  .more {
    height: 128px;
    padding: 30px;
    border-radius: 30px;
    font-size: 18px;
  }

  .more img {
    width: 18px;
    height: 18px;
  }
}


@media (max-width: 768px) {
  .participants {
    padding: 30px 0 40px;
    border-radius: 20px;
  }

  .participants__inner {
    grid-template-columns: minmax(0, 1fr) minmax(0, 1fr);
    grid-template-rows: auto auto;
    column-gap: 20px;
    row-gap: 30px;
  }

  .participants__head {
    grid-column: 1 / -1;
  }

  .participants__col--left {
    grid-column: 1;
    grid-row: 2;
  }

  .participants__col--right {
    grid-column: 2;
    grid-row: 2;
  }

  .participants__col {
    gap: 20px;
  }

  .participants__text {
    margin-top: 20px;
    font-size: 14px;
  }

  .participants__photo {
    height: 150px;
    aspect-ratio: auto;
    border-radius: 15px;
  }


  .participants__col--right .participants__photo:first-child,
  .participants__col--right .participants__photo:last-child {
    height: 100px;
    aspect-ratio: auto;
  }

  .more {
    height: 104px;
    padding: 14px;
    border-radius: 15px;
    font-size: 12px;
  }

  .more img {
    width: 10px;
    height: 10px;
  }
}
</style>