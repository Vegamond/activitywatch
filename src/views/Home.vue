<template lang="pug">
div
  b-alert(v-if="$isAndroid" show)
    | #[b Примітка:] ActivityWatch для Android знаходиться на ранній стадії розробки. Можливі помилки, але ми сподіваємося на ваше розуміння, поки ми вдосконалюємо додаток до рівня десктопної версії (яку вам теж варто спробувати!).

  h3 Вітаємо!
  p
    | ActivityWatch продовжує активно розвиватися#[span(v-if="$isAndroid") (особливо на Android!)]. Ми пройшли довгий шлях, але нам потрібен зворотний зв'язок від користувачів (таких як ви!),
    | щоб перетворити ActivityWatch на успішний проект.
    | Ваші відгуки дуже важливі для нас, і ми сподіваємося, що ви поділитеся своїми ідеями щодо покращення!
  p
    | Якщо ви розробник, ми будемо раді вашому внеску: створенню нових трекерів, візуалізацій або чогось іншого. Діліться цим на нашому форумі!
  p
    div Дякуємо, що використовуєте ActivityWatch!
    small Якщо у вас є вільна хвилинка, будь ласка, пройдіть наше #[a(href="https://forms.gle/q2N9K5RoERBV8kqPA") опитування користувачів] або #[a(href="https://forum.activitywatch.net/c/features") проголосуйте за нові функції на форумі].

  hr

  div.row
    div.col-md-6
      h4 Розкажіть про нас
      p
        | Ніщо так не мотивує, як бачити, що ActivityWatch допомагає людям.
        | Розповідаючи про нас, ви допомагаєте зробити ActivityWatch ще кращим!
      ul
        li Поставте лайк та залиште відгук на #[a(href="https://alternativeto.net/software/activitywatch/") AlternativeTo]
        li Проголосуйте за нас на #[a(href="https://www.producthunt.com/posts/activitywatch") ProductHunt]
        li Читайте нас та діліться новинами у #[a(href="https://twitter.com/ActivityWatchIt") Twitter] та #[a(href="https://www.facebook.com/ActivityWatch") Facebook]
        li Поставте зірочку на #[a(href="https://github.com/ActivityWatch/activitywatch") GitHub]

    div.col-md-6
      h4 Підтримайте нас!
      p
        | Вам подобається ActivityWatch? Він допоміг вам? Допоможіть нам розвивати його далі!
        | Ви можете підтримати нас через:
      ul
        li #[a(href="https://www.patreon.com/erikbjare") Patreon]
        li #[a(href="https://opencollective.com/activitywatch") Open Collective]
        li #[a(href="https://liberapay.com/ActivityWatch/") Liberapay]
        li #[a(href="https://activitywatch.net/donate/") Інші способи] (вкл. криптовалюту)
      p
        | Для отримання додаткової інформації відвідайте #[a(href="https://activitywatch.net/donate/") сторінку підтримки на нашому сайті].

  hr

  div.row
    div.col-md-6
      h4 Корисні ресурси
      p
        ul
          li #[a(href="https://activitywatch.net/") Вебсайт]
          li #[a(href="https://activitywatch.readthedocs.org/") Документація]
          li #[a(href="https://forum.activitywatch.net/") Форум]
          li #[a(href="https://discord.gg/vDskV9q") Discord]
          li #[a(href="https://github.com/ActivityWatch/activitywatch") GitHub]
          li #[a(href="/api/") Перегляд API (API Browser)]

    div.col-md-6
      h4 Хочете знати, над чим ми працюємо?
      p
        | Читайте про #[a(href="https://forum.activitywatch.net/c/news") останні оновлення розробки]!

  hr

  p
    small
      i
        | Ви можете змінити стартову сторінку (щоб відкривалася не ця сторінка) у #[router-link(to="/settings") налаштуваннях].

</template>

<script lang="ts">
export default {
  name: 'Home',
};
</script>