<script setup>
import {ref, computed} from 'vue';
import SectionTitle from './SectionTitle.vue';
import starIcon from '@/assets/starIcon.svg';

const tabs = [{
    id: 'static',
    label: 'Статичная зона',
    items: [                            
        'Выставочные объекты и автомобили будут размещены на основной территории Гребного Канала вдоль основной набережной, с разделением на тематические подзоны.',
      'Сцена на набережной канала будет постоянно предлагать вам выступления приглашенных исполнителей, лекции, конкурсы, спонсорские программы и розыгрыши.',
      'Вас ждет множество уникальных объектов от наших спонсоров.',
    ],
},
    {
        id:'dynamic',
        label: 'Динамическая зона',
        items: ['Дрифт-площадка со звуковым оборудованием для объявления выступлений и заездов включает в себя показательные и тренироочные одиночные и парные заезды, мини-кубок фестиваля, дрифт-такси в перерывах.', 'Оффроад-подзона для проведения показательных гонок по прямому внедорожному участку среди внедорожных видов техники. Звуковое оборудование и ограждения.', ' Статичная выставка внедорожных видов техники вблизи прямого участка для гонок. Фуд-корт, состоящий из 5 фуд-траков вблизи моста.',' В зоне фуд-кортов вас будут ждать представители всех кухонь мира, которые порадуют вас и ваших детей. Подзона для кемпинга зрителей и участников выставки.',

        ],
    },

    {
        id: 'water',
        label: 'Водная зона',
        items: [
            ' Показательные заезды по прямой гоночных катеров и шоу программа на водных скутерах.',
        ],
    }
]

const activeId = ref(tabs[0].id)
const activeTab = computed(() => tabs.find(t => t.id === activeId.value))

</script>

<template>
    <section class="activities">
        <div class="container">
            <SectionTitle :icon="starIcon" title="Активности" />

            <div class="tabs" role="tablist">
                <button 
                
                v-for="tab in tabs"
                :key="tab.id"
                class="tab"
                :class="{ 'tab--active': tab.id === activeId}"
                role="tab"
                :aria-selected="tab.id === activeId"
                @click="activeId = tab.id"
                >{{ tab.label }}</button>
            </div>

            <hr class="divider" />

            <ul class="list" role="tabpanel">
                <li v-for="(item, i) in activeTab.items" :key="i">{{ item }}</li>
            </ul>


        </div>
    </section>
</template>

<style scoped>
    .activities {
        margin-top: 150px;
    }

    .tabs {
        margin: 40px 0 50px;
        display: flex;
        flex-wrap: wrap;
        gap: 20px;
    }

    .tab {
        font-family: var(--font-main);
        border-radius: 40px;
        padding: 16px 28px;
        border: 2px solid var(--color-dark);
        cursor: pointer;
        font-weight: 500;
        font-size: 14px;
        line-height: 130%;
        letter-spacing: 0.1em;
        color: var(--dark);
        transition: background-color 0.2s, color 0.2s;
    }

    .tab--active,
.tab--active:hover {
  background: var(--color-dark);
  color: var(--color-white);
}

.divider {
  margin: 50px 0;
  border: 0;
  border-top: 1px solid var(--color-gray);
}

.list {
  display: flex;
  flex-direction: column;
  gap: 30px;
  margin: 0;
  padding: 0;
  list-style: none;
  font-weight: 400;
    font-size: 16px;
    line-height: 150%;
    color: var(--dark);
}

.list li::before {
  content: '•';
  margin-right: 8px;
}
</style>