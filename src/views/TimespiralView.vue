<template lang="pug">
div
  h1 Спіраль часу (Timespiral)
  b-alert(show, variant="info")
    | Це експериментальна функція, яка знаходиться в процесі розробки.
  div Сховище: {{ bucketId }}
  div Записи: {{ events.length }}
  Timespiral(:events="events")
</template>

<script lang="ts">
import { useBucketsStore } from '~/stores/buckets';
import Timespiral from '~/visualizations/Timespiral.vue';

export default {
  name: 'TimespiralView',
  components: {
    Timespiral,
  },
  data() {
    return {
      events: [],
      bucketId: '',
    };
  },
  async mounted() {
    const bucketStore = useBucketsStore();
    await bucketStore.ensureLoaded();
    const buckets = bucketStore.bucketsAFK(bucketStore.hosts[0]);
    if (buckets.length == 0) {
      console.warn("Не вдалося знайти відповідне сховище");
      return;
    }
    this.bucketId = buckets[0];

    const bucket = await bucketStore.getBucketWithEvents({
      id: this.bucketId,
      start: new Date('2022-08-08'),
    });
    this.events = bucket.events;
    console.log('Отримано записи:', this.events);
    console.log('Перший/останній запис:', this.events[0], this.events[this.events.length - 1]);
  },
  methods: {
    onEventClick(event) {
      this.$store.commit('setSelectedEvent', event);
      this.$router.push({ name: 'EventView' });
    },
  },
};
</script>