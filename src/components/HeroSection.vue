<script setup>
import mega_sport_logo from '../assets/mega_sport_logo.svg';
import arrow from '../assets/arrow.svg';
import down_arrow from '../assets/down_arrow.svg';
import hero_img from '../assets/hero_img.png';

</script>

<template>

    <section class="hero">
        <div class="container">
            <img :src="mega_sport_logo" alt="" class="hero__logo">

            <div class="hero__top">

                <h1 class="hero__title">Автовыходные <br>
на Гребном канале</h1>

                    <a href="#tickets" class="hero__btn">
                        <span class="btn__text">Купить билет</span>
                        <img :src="arrow" alt="" class="btn__arrow">
                    </a>

            </div>

            <div class="hero__image">

                <img :src="hero_img" alt="" class="hero_img">

                <div class="hero__date">
          <span class="tag">Май</span>
          <span class="tag">13 − 14</span>
        </div>

            </div>

<img class="hero__down" :src="down_arrow" alt="" />

        </div>
    </section>

</template>

<style scoped>

.hero {
    padding-top: 40px;
}

.hero__logo {
    margin-bottom: 40px;
}

.hero__top {
    display: flex;
    justify-content: space-between;
    align-items: flex-end;
    gap: 40px;
}

.hero__title{
    font-family: var(--font-family);
font-weight: 500;
font-size: 86px;
line-height: 100%;
max-width: 1188px;
color: var(--color-dark);
}



.hero__btn {
    display: inline-flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
  gap: 20px;
  height: 56px;
  padding: 0 36px;
  background: var(--color-blue);
  color: var(--color-white);
  border-radius: 44px;
  font-size: 14px;
  line-height: 1.4;
  font-weight: 500;
  letter-spacing: 0.2em;
  text-transform: uppercase;
  text-decoration: none;
  white-space: nowrap;
}

.btn__text,
.btn__arrow {
  transition: transform 0.3s;
}

.hero__btn:hover .btn__arrow { transform: translateX(10px); }

.hero__image {
  position: relative;
  height: 544px;
  margin-top: 40px;
  border-radius: 60px;
  overflow: hidden;
}

.hero__image > img {
  display: block;
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.hero__date {
  position: absolute;
  left: 40px;
  bottom: 40px;
  display: flex;
  gap: 10px;
}

.tag {
  padding: 11px 27px;
  border: 3px solid var(--color-white);
  border-radius: 70px;
  font-size: 20px;
  line-height: 1.2;
  font-weight: 500;
  color: var(--color-white);
  text-transform: uppercase;
  white-space: nowrap;
}

.hero__down {
    display: block;
    width: 28px;
  height: 7px;
  margin: 40px auto 120px;
}

/* планшик)) */
@media (max-width: 1024px) {
  .hero { padding-top: 30px; }
  .hero__top { margin-top: 30px; }
  .hero__title { max-width: 610px; font-size: 50px; }

  .hero__btn { height: 50px; gap: 15px; font-size: 12px; }

  .hero__image { height: 347px; margin-top: 30px; border-radius: 40px; }
  .hero__date { left: 30px; bottom: 30px; gap: 8px; }
  .tag { padding: 5px 18px; border-width: 2px; font-size: 14px; line-height: 1.5; }
}

/* мабилка) */
@media (max-width: 768px) {
  .hero { padding-top: 18px; }
  .hero__logo { width: 152px; height: auto; }

  .hero__top {
    flex-direction: column;
    align-items: flex-start;
    gap: 20px;
    margin-top: 18px;
  }
  .hero__title { font-size: 30px; }
  .hero__btn { padding: 0 30px; }
  .hero__image { height: 178px; border-radius: 20px; }
  .hero__date { left: 20px; bottom: 20px; gap: 6px; }
  .tag { padding: 4px 12px; font-size: 12px; line-height: 1.3; }
  .hero__down { margin-top: 20px; }
}

</style>