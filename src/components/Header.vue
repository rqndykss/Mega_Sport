<script setup>
import { ref } from 'vue';
import logo from '../assets/logo.svg';

const isOpen = ref(false);

const links = [
  { title: 'Участники', href: '#participants' },
  { title: 'Расписание', href: '#schedule' },
  { title: 'Активности', href: '#activities' },
  { title: 'Билеты', href: '#tickets' },
];

const closeMenu = () => {
  isOpen.value = false;
};
</script>

<template>
  <header class="header">
    <div class="container">
      <div class="header__row">
        <a href="#" class="header__logo" @click="closeMenu">
          <img
            :src="logo"
            width="159"
            height="38"
            alt="Road on Load и Ласточка"
          />
        </a>

        <nav
          id="main-menu"
          class="menu"
          :class="{ 'menu--open': isOpen }"
        >
          <a
            v-for="link in links"
            :key="link.href"
            :href="link.href"
            class="menu__link"
            @click="closeMenu"
          >
            {{ link.title }}
          </a>
        </nav>

        <button
          class="burger"
          :class="{ 'burger--open': isOpen }"
          type="button"
          :aria-label="isOpen ? 'Закрыть меню' : 'Открыть меню'"
          :aria-expanded="isOpen"
          aria-controls="main-menu"
          @click="isOpen = !isOpen"
        >
          <span></span>
          <span></span>
          <span></span>
        </button>
      </div>
    </div>
  </header>
</template>

<style scoped>
a {
  text-decoration: none;
}

.header {
  position: relative;
  padding: 38px 0;
}

.header__row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding-bottom: 50px;
  border-bottom: 1px solid var(--color-stroke);
}

.header__logo {
  display: block;
  width: 159px;
  height: 38px;
  flex-shrink: 0;
}

.header__logo img {
  display: block;
  width: 100%;
  height: 100%;
  object-fit: contain;
}


.menu {
  display: flex;
  align-items: center;
  gap: 70px;
}

.menu__link {
  font-size: 14px;
  line-height: 1;
  color: var(--color-dark);
  white-space: nowrap;
  transition: color 0.2s ease;
}

.menu__link:hover {
  color: var(--color-blue);
}

.burger {
  display: none;
  flex-direction: column;
  justify-content: space-between;
  width: 23px;
  height: 18px;
  padding: 0;
  background: none;
  border: none;
  cursor: pointer;
}

.burger span {
  display: block;
  width: 23px;
  height: 2px;
  border-radius: 2px;
  background: var(--color-dark);
  transition:
    transform 0.2s ease,
    opacity 0.2s ease;
}

.burger--open span:nth-child(1) {
  transform: translateY(8px) rotate(45deg);
}

.burger--open span:nth-child(2) {
  opacity: 0;
}

.burger--open span:nth-child(3) {
  transform: translateY(-8px) rotate(-45deg);
}

/* Планшеты */
@media (max-width: 1024px) {
  .header {
    padding: 30px 0;
  }

  .menu {
    gap: 50px;
  }
}

/* Мобилки */
@media (max-width: 768px) {
  .header {
    padding: 20px 0;
  }

  .burger {
    display: flex;
    position: relative;
    z-index: 11;
  }

  .menu {
    display: none;
    position: absolute;
    top: 100%;
    left: 0;
    right: 0;
    flex-direction: column;
    align-items: flex-end;
    gap: 30px;
    padding: 30px 18px;
    background: var(--color-bg);
    z-index: 10;
  }

  .menu--open {
    display: flex;
  }

  .menu__link {
    font-size: 16px;
  }
}
</style>