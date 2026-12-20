<template>
  <section class="IntroSection">
    <div class="container">
      <div class="IntroSection__wrapper">
        <h2 class="IntroSection__title">
          Выходные <br> в атмосфере драйва и веселья
        </h2>

        <p class="IntroSection__desc">
          Идеология выставки объединяет многочисленные ветви автомобильной
          культуры и технических видов спорта в России на одной площадке.
        </p>
      </div>
    </div>
  </section>
</template>

<style scoped>
.IntroSection {
  margin-top: 120px;
  margin-bottom: 150px;
}

.IntroSection__wrapper {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  gap: 40px;
}

.IntroSection__title {
  max-width: 620px;
  margin: 0;
  font-weight: 500;
  font-size: 50px;
  line-height: 100%;
  color: var(--color-dark);
}

.IntroSection__desc {
  max-width: 750px;
  margin: 200px 0 0;
  font-weight: 400;
  font-size: 16px;
  line-height: 150%;
  color: var(--color-dark);
}

@media (max-width: 1024px) {
  .IntroSection { margin-top: 80px; margin-bottom: 80px; }
  .IntroSection__title { max-width: 480px; font-size: 40px; }
  .IntroSection__desc { max-width: 450px; margin-top: 130px; font-size: 15px; }
}

@media (max-width: 768px) {
  .IntroSection { margin-top: 40px; margin-bottom: 28px; }
  .IntroSection__wrapper { flex-direction: column; gap: 20px; }
  .IntroSection__title { max-width: none; font-size: 22px; }
  .IntroSection__desc { max-width: none; margin-top: 0; font-size: 14px; }
}
</style>
