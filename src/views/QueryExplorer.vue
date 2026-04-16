<template lang="pug">
div
  h3 Конструктор запитів (Query Explorer)

  | Дивіться #[a(href="https://docs.activitywatch.net/en/latest/examples/querying-data.html") документацію] (англ.), щоб дізнатися, як писати запити.

  hr

  div.alert.alert-danger(v-if="error")
    | {{error}}

  form
    div.form-row
      div.form-group.col-md-6
        | Початок
        input.form-control(type="date", :max="today", v-model="startdate")
      div.form-group.col-md-6
        | Кінець
        input.form-control(type="date", :max="tomorrow", v-model="enddate")

    div.form-group
      textarea.form-control(v-model="query_code", @keypress.ctrl.enter="query()" style="font-family: monospace", rows=10)
    div.form-inline
      div.form-group
        button.btn.btn-success(type="button", @click="query()") Виконати запит
      span(style="padding-left: 1em;")
      | {{eventcount_str}}

  hr

  aw-selectable-eventview(:events="events", :event_type="event_type")
</template>

<style scoped lang="scss"></style>

<script lang="ts">
import moment from 'moment';
import _ from 'lodash';
import { useCategoryStore } from '~/stores/categories';

const today = moment().startOf('day');
const tomorrow = moment(today).add(24, 'hours');

export default {
  name: 'QueryExplorer',
  data() {
    // дозволяємо зберігати запити в параметрах URL
    let queryCode = this.$route.query.q;

    if (_.isEmpty(this.$route.query.q)) {
      queryCode = `
# Отримуємо дані про активність та вікна
afk_events = query_bucket(find_bucket("aw-watcher-afk_"));
window_events = query_bucket(find_bucket("aw-watcher-window_"));

# Фільтруємо вікна, залишаючи лише час, коли користувач НЕ був AFK
window_events = filter_period_intersect(window_events, filter_keyvals(afk_events, "status", ["not-afk"]));

# Об'єднуємо події за назвою програми та заголовком
merged_events = merge_events_by_keys(window_events, ["app", "title"]);

# Класифікуємо за категоріями, визначеними в налаштуваннях
merged_events = categorize(merged_events, __CATEGORIES__);

# Повертаємо результат, відсортований за тривалістю
RETURN = sort_by_duration(merged_events);
`.trim();
    }

    return {
      query_code: queryCode,
      event_type: 'currentwindow',
      events: [],
      today: today.format(),
      tomorrow: tomorrow.format(),
      error: '',
      startdate: today.format('YYYY-MM-DD'),
      enddate: tomorrow.format('YYYY-MM-DD'),
    };
  },
  computed: {
    eventcount_str: function () {
      if (Array.isArray(this.events)) return 'Кількість знайдених записів: ' + this.events.length;
      else return '';
    },
  },
  methods: {
    query: async function () {
      let query = this.query_code;

      // заміна магічного рядка `__CATEGORIES__` актуальними правилами з магазину категорій
      if (_.includes(query, '__CATEGORIES__')) {
        const categoryRules = useCategoryStore().classes_for_query;

        if (useCategoryStore().classes_for_query.length === 0) {
          this.error = 'У запиті використано __CATEGORIES__, але категорії ще не визначені в налаштуваннях.';
          return;
        }

        query = query.replace('__CATEGORIES__', JSON.stringify(categoryRules));
      }

      // aw-client очікує масив команд з очищеними пропусками
      query = query.split(';').map(s => s.trim() + ';');
      const timeperiods = [moment(this.startdate).format() + '/' + moment(this.enddate).format()];

      try {
        const data = await this.$aw.query(timeperiods, query);
        this.events = data[0];
        this.error = '';
      } catch (e) {
        this.error = e.response.data.message;
      }
    },
  },
};
</script>