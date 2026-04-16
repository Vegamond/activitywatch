<template lang="pug">
div
  h3.mb-0 Активність #[span.d-sm-inline.d-none за ]
    span.text-muted.d-sm-inline-block.d-block
      span(v-if="periodIsBrowseable") {{ timeperiod | friendlyperiod }}
      span(v-else) {{ {"last7d": "останні 7 днів", "last30d": "останні 30 днів"}[periodLength] }}

  div.mb-3.text-muted(style="font-size: 0.9em;")
    ul.list-group.list-group-horizontal-md
      li.list-group-item.pl-0.pr-3.py-0.border-0
        b.mr-1 ПК (Хост):
        span {{ host }}
      li.list-group-item.pl-0.pr-3.py-0.border-0
        b.mr-1 Час активності:
        span {{ activityStore.active.duration | friendlyduration }}
    ul.list-group.list-group-horizontal-md(v-if="periodLength != 'day'")
      li.list-group-item.pl-0.pr-3.py-0.border-0
        b.mr-1 Діапазон запиту:
        span {{ periodReadableRange }}

  div.mb-2.d-flex
    div
      b-input-group
        b-input-group-prepend
          b-button.px-2(:to="link_prefix + '/' + previousPeriod() + '/' + subview + '/' + currentViewId",
                   variant="outline-dark")
            icon(name="arrow-left")
        b-select.pl-2.pr-3(:value="periodLength", :options="periodLengths",
                   @change="(periodLength) => setDate(_date, periodLength)")
        b-input-group-append
          b-button.px-2(:to="link_prefix + '/' + nextPeriod() + '/' + subview + '/' + currentViewId",
                         :disabled="nextPeriod() > today", variant="outline-dark")
            icon(name="arrow-right")

    div.mx-2(v-if="periodLength === 'day'")
      input.form-control.px-2(id="date" type="date" :value="_date" :max="today"
                         @change="setDate($event.target.value, periodLength)")

    div.ml-auto
      b-button-group
        b-button.px-2(:pressed.sync="showOptions", variant="outline-dark")
          icon(name="filter")
          span.d-none.d-md-inline
            |   Фільтри
            b-badge(pill, variant="secondary" v-if="filters_set > 0").ml-2 {{ filters_set }}
        b-button.px-2(@click="refresh(true)", variant="outline-dark")
          icon(name="sync")
          span.d-none.d-md-inline
            |   Оновити

  div.row(v-if="showOptions" style="background-color: #EEE;").my-3.py-3
    div.col-md-12
      h5 Налаштування фільтрів
    div.col-md-6
      b-form-checkbox(v-model="filter_afk" size="sm")
        | Виключити час відсутності (AFK)
        | 
        icon#filterAFKHelp(name="question-circle" style="opacity: 0.4")
        b-tooltip(target="filterAFKHelp" v-b-tooltip.hover title="Приховувати проміжки часу, коли трекер не зафіксував активності.")
      b-form-checkbox(v-model="include_audible" :disabled="!filter_afk" size="sm")
        | Вважати вкладки зі звуком активними
        | 
        icon#includeAudibleHelp(name="question-circle" style="opacity: 0.4")
        b-tooltip(target="includeAudibleHelp" v-b-tooltip.hover title="Вкладки зі звуком вважатимуться активними, навіть якщо ви не рухали мишкою.")

      b-form-checkbox(v-if="devmode" v-model="include_stopwatch" size="sm")
        | Додати події з таймера (ручний ввід)
        br
        | #[b Примітка:] Тільки для режиму розробника.

    div.col-md-6.mt-2.mt-md-0
      b-form-group(label="Показати категорію" label-cols="5" label-cols-lg="4" style="font-size: 0.88em")
        b-form-select(v-model="filter_category", :options="categoryStore.category_select(true)" size="sm")


  aw-periodusage.mt-2(:periodusage_arr="periodusage", @update="setDate")

  aw-uncategorized-notification()

  ul.row.nav.nav-tabs.mt-4
    li.nav-item(v-for="view in views")
      router-link.nav-link(:to="{ name: 'activity-view', params: {...$route.params, view_id: view.id}, query: $route.query}" :class="{'router-link-exact-active': currentView.id == view.id}")
        h6 {{view.name}}

    li.nav-item(style="margin-left: auto")
      a.nav-link(@click="$refs.new_view.show()")
        h6
          icon(name="plus")
          span.d-none.d-md-inline
            |  Новий вигляд

  b-modal(id="new_view" ref="new_view" title="Створення нового вигляду" @show="resetModal" @hidden="resetModal" @ok="handleOk")
    div.my-1
      b-input-group.my-1(prepend="ID")
        b-form-input(v-model="new_view.id")
      b-input-group.my-1(prepend="Назва")
        b-form-input(v-model="new_view.name")

  div
    router-view

    aw-devonly
      b-btn(id="load-demo", @click="load_demo")
        | Завантажити демо-дані
</template>

<script lang="ts">
import { mapState } from 'pinia';
import moment from 'moment';
import { get_day_start_with_offset, get_today_with_offset } from '~/util/time';
import { periodLengthConvertMoment } from '~/util/timeperiod';
import _ from 'lodash';

import 'vue-awesome/icons/arrow-left';
import 'vue-awesome/icons/arrow-right';
import 'vue-awesome/icons/sync';
import 'vue-awesome/icons/plus';
import 'vue-awesome/icons/edit';
import 'vue-awesome/icons/times';
import 'vue-awesome/icons/save';
import 'vue-awesome/icons/question-circle';
import 'vue-awesome/icons/filter';

import { useSettingsStore } from '~/stores/settings';
import { useCategoryStore } from '~/stores/categories';
import { useActivityStore, QueryOptions } from '~/stores/activity';
import { useViewsStore } from '~/stores/views';

export default {
  name: 'Activity',
  components: {
    'aw-uncategorized-notification': () => import('~/components/UncategorizedNotification.vue'),
  },
  props: {
    host: String,
    date: {
      type: String,
    },
    periodLength: {
      type: String,
      default: 'day',
    },
  },
  data: function () {
    return {
      activityStore: useActivityStore(),
      categoryStore: useCategoryStore(),
      viewsStore: useViewsStore(),
      settingsStore: useSettingsStore(),

      today: null,
      showOptions: false,

      include_audible: true,
      include_stopwatch: false,
      filter_afk: true,
      new_view: {},
    };
  },
  computed: {
    ...mapState(useViewsStore, ['views']),
    ...mapState(useSettingsStore, ['devmode']),
    ...mapState(useSettingsStore, ['always_active_pattern']),

    filters_set() {
      return (this.filter_category ? 1 : 0) + (!this.filter_afk ? 1 : 0);
    },

    filter_category: {
      get() {
        if (!this.$route.query.category) return null;
        return this.$route.query.category.split('>');
      },
      set(value) {
        if (value == null) {
          this.$router.push({ query: _.omit(this.$route.query, 'category') });
        } else {
          this.$router.push({ query: { ...this.$route.query, category: value.join('>') } });
        }
      },
    },

    periodLengths: function () {
      const settingsStore = useSettingsStore();
      let periods: Record<string, string> = {
        day: 'день',
        week: 'тиждень',
        month: 'місяць',
      };
      if (settingsStore.showYearly) {
        periods['year'] = 'рік';
      }
      periods = {
        ...periods,
        last7d: '7 днів',
        last30d: '30 днів',
      };
      return periods;
    },
    periodIsBrowseable: function () {
      return ['day', 'week', 'month', 'year'].includes(this.periodLength);
    },
    currentView: function () {
      return this.views.find(v => v.id == this.$route.params.view_id) || this.views[0];
    },
    currentViewId: function () {
      return this.currentView !== undefined ? this.currentView.id : '';
    },
    _date: function () {
      const offset = this.settingsStore.startOfDay;
      return this.date || get_today_with_offset(offset);
    },
    subview: function () {
      return this.$route.meta.subview;
    },
    filter_categories: function () {
      if (this.filter_category) {
        const cats = this.categoryStore.classes.filter(c =>
          _.isEqual(c[0].slice(0, this.filter_category.length), this.filter_category)
        );
        return cats;
      }
      return null;
    },
    timeperiod: function () {
      const start = get_day_start_with_offset(this._date, this.settingsStore.startOfDay);
      const length = periodLengthConvertMoment(this.periodLength);
      return { start, length };
    },
    periodusage: function () {
      return this.activityStore.active.by_period;
    },
    link_prefix: function () {
      return '/activity/' + this.host;
    },
    periodReadableRange: function () {
      const start = this.timeperiod.start;
      const end = moment(start).add(this.timeperiod.length[0], this.timeperiod.length[1]);
      return start.format('LL') + ' — ' + end.format('LL');
    },
  },
  watch: {
    timeperiod: function () {
      this.refresh();
    },
    filter_afk: function () {
      this.refresh();
    },
    include_audible: function () {
      this.refresh();
    },
    filter_category: function () {
      this.refresh();
    },
    include_stopwatch: function () {
      this.refresh();
    },
  },
  mounted: async function () {
    this.today = get_today_with_offset(this.settingsStore.startOfDay);
    await this.categoryStore.load();
    await this.refresh();
  },
  methods: {
    refresh: async function (force = false) {
      const queryParams: QueryOptions = {
        timeperiod: this.timeperiod,
        host: this.host,
        force,
        filter_afk: this.filter_afk,
        include_audible: this.include_audible,
        filter_categories: this.filter_categories,
        dont_query_inactive: false,
      };
      await this.activityStore.query_active_time(queryParams);
      await this.activityStore.query_category_time_by_period(queryParams);
    },
    setDate: function (date, periodLength) {
      this.$router.push(this.link_prefix + '/' + date + '/' + (periodLength || this.periodLength));
    },
    previousPeriod: function () {
      return moment(this.timeperiod.start)
        .subtract(this.timeperiod.length[0], this.timeperiod.length[1])
        .format('YYYY-MM-DD');
    },
    nextPeriod: function () {
      return moment(this.timeperiod.start)
        .add(this.timeperiod.length[0], this.timeperiod.length[1])
        .format('YYYY-MM-DD');
    },
    load_demo: async function () {
      console.log('Завантаження демо-даних не реалізовано в цьому представленні');
    },
    resetModal() {
      this.new_view = { id: '', name: '' };
    },
    handleOk(bvModalEvt) {
      bvModalEvt.preventDefault();
      if (!this.new_view.id || !this.new_view.name) {
        alert('Будь ласка, заповніть усі поля');
        return;
      }
      this.viewsStore.addView({ view: { ...this.new_view, elements: [] } });
      this.$nextTick(() => {
        this.$refs.new_view.hide();
      });
    },
  },
};
</script>