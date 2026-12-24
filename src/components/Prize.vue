<template>

    <section class="prize">
        <div class="container">
            <div class="prize__row">
            <p class="prize__title">
                Награждение и розыгрыш призов
            </p>
            <p class="prize__desc">На закрытии фестиваля будет проведено награждение победителей конкурсов и спортивных соревнований, разыграны призы для гостей и участников мероприятия. Каждый купивший билет автоматически станет участником розыгрыша. Главным призом фестиваля станет автомобиль.</p>
        </div>
        </div>
    </section>

</template>

<style scoped>

.prize {
    margin-top: 60px;
}

    .prize__row {
        display: flex;
        flex-direction: column;
        gap: 20px;
        align-items: center;
        border: 2px solid var(--color-blue);
        border-radius: 50px;
        padding: 60px 100px;
    }

    .prize__title {
        font-weight: 500;
        font-size: 30px;
        line-height: 150%;
        color: var(--color-blue);
    }

    .prize__desc {
        font-weight: 400;
        font-size: 16px;
        line-height: 150%;
        text-align: center;
        color: var(--color-blue);
    }

</style>