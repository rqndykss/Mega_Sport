<script setup>
import {ref, computed} from 'vue';
import SectionTitle from './SectionTitle.vue';
import schedule_icon from '@/assets/schedule_icon.svg';

const tabs = [{
    id: 'static',
    label: 'Статичная зона',
    items: [                            
        {time: '10:00', text: 'Открытие выставки'},
        {time: '11:00', text:'DJ на главной сцене'},
        {time: '14:00', text: 'Конкурс и лекция на главной сцене'},
        {time: '15:00', text: 'Перерыв'},
        { time: '16:00', text: 'Конкурс/лекция на главной сцене' },
        { time: '17:00 — 18:00', text: 'Выступление приглашенного артиста' },
        { time: '18:00 — 19:00', text: 'DJ / Живая музыка' },
        { time: '21:00', text: 'Закрытие фестиваля и розыгрыш автомобиля' },
    ],
},
    {
        id:'dynamic',
        label: 'Динамическая зона',
        items: [
            {time: '10:00', text: 'Открытие выставки'},
            {time: '11:00 — 13:00', text: 'Тренировочные дрифт заезды'},
            {time: '13:00 — 14:00', text: 'Заезды внедорожников'},
            {time: '14: 30 — 15:30', text: 'Заезды на воде'},
            {time: '16:00 — 17:00', text: 'Заезды внедорожников'},
            {time: '17:00 — 19:00', text: 'ТОП 32 Дрифт'},
        ],
    },
]

const activeId = ref(tabs[0].id)
const activeTab = computed(() => tabs.find(t => t.id === activeId.value))

</script>

<template>
    <section class="schedule">
        <div class="container">
            <SectionTitle :icon="schedule_icon" title="Расписание" />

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
                <li v-for="item in activeTab.items" :key="item.time + item.text" class="row">
                    <span class="time">{{ item.time }}</span>
                    <span class="text">{{ item.text }}</span>
                </li>
            </ul>


        </div>
    </section>
</template>

<style scoped>
    .schedule {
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
 margin: 0;
 padding: 0;
 list-style: none;
}

.row {
    display: grid;
    grid-template-columns: 30% 1fr;
    align-items: center;
    padding: 14px 0;
    border-bottom: 1px solid rgba(0, 0, 0, 0.08);
    font-weight: 500;
    font-size: 20px;
    line-height: 120%;
}

.time {
    font-weight: 500;
font-size: 20px;
line-height: 120%;
color: var(--color-gray);
}

@media (max-width: 1024px) {
  .row { grid-template-columns: 25% 1fr; }  
}

@media (max-width: 600px) {
  .row { grid-template-columns: 130px 1fr; }
}
</style>