<template lang="pug">
div
  div
    b-alert(v-if="invalidDaterange", variant="warning", show)
      | Вибраний діапазон дат недійсний. Кінцева дата має бути більшою або дорівнювати початковій.
    b-alert(v-if="daterangeTooLong", variant="warning", show)
      | Вибраний період занадто великий. Максимум — {{ maxDuration/(24*60*60) }} днів.

  div.d-flex.justify-content-between
    table
      tr
        td.pr-2
          label.col-form-label.col-form-label-sm Показати за останні
        td(colspan=2)
          .btn-group(role="group")
            template(v-for="(dur, idx) in durations")
              input(
                type="radio"
                :id="'dur' + idx"
                :value="dur.seconds"
                v-model="duration"
                @change="applyLastDuration"
              ).d-none
              label(:for="'dur' + idx" v-html="dur.label").btn.btn-light.btn-sm

      tr
        td.pr-2
          label.col-form-label.col-form-label-sm Режим вибору
        td
          select(id="mode", v-model="mode", @change="valueChanged")
            option(value='last_duration') Проміжок часу
            option(value='range') Діапазон дат
      tr(v-if="mode == 'last_duration'")
        th.pr-2
          label(for="duration") Показати за:
        td
          select(id="duration", v-model="duration", @change="valueChanged")
            option(:value="15*60") 15 хв
            option(:value="30*60") 30 хв
            option(:value="60*60") 1 год
            option(:value="2*60*60") 2 год
            option(:value="4*60*60") 4 год
            option(:value="6*60*60") 6 год
            option(:value="12*60*60") 12 год
            option(:value="24*60*60") 24 год
      tr(v-if="mode == 'range'")
        th.pr-2 Період:
        td
          input(type="date", v-model="start")
          input(type="date", v-model="end")
          button(
            class="btn btn-outline-dark btn-sm",
            type="button",
            :disabled="invalidDaterange || emptyDaterange || daterangeTooLong",
            @click="applyRange"
          ) Застосувати

    div.text-muted.d-none.d-md-block(style="text-align:right" v-if="showUpdate")
      b-button.mt-2.px-2(@click="refresh()", variant="outline-dark", size="sm", style="opacity: 0.7")
        icon(name="sync")
        span.d-none.d-md-inline
          | Оновити
      div.mt-2.small(v-if="lastUpdate")
        | Останнє оновлення: #[time(:datetime="lastUpdate.format()") {{lastUpdate | friendlytime}}]
</template>

<style scoped lang="scss">
.btn-group {
  input[type='radio']:checked + label {
    background-color: #aaa;
  }
}
</style>

<script lang="ts">
import moment from 'moment';
import 'vue-awesome/icons/sync';
export default {
  name: 'input-timeinterval',
  props: {
    defaultDuration: {
      type: Number,
      default: 60 * 60,
    },
    maxDuration: {
      type: Number,
      default: null,
    },
    showUpdate: {
      type: Boolean,
      default: true,
    },
  },
  data() {
    return {
      duration: null,
      mode: 'last_duration',
      start: null,
      end: null,
      lastUpdate: null,
      durations: [
        { seconds: 0.25 * 60 * 60, label: '&frac14; год' },
        { seconds: 0.5 * 60 * 60, label: '&frac12; год' },
        { seconds: 60 * 60, label: '1 год' },
        { seconds: 2 * 60 * 60, label: '2 год' },
        { seconds: 3 * 60 * 60, label: '3 год' },
        { seconds: 4 * 60 * 60, label: '4 год' },
        { seconds: 6 * 60 * 60, label: '6 год' },
        { seconds: 12 * 60 * 60, label: '12 год' },
        { seconds: 24 * 60 * 60, label: '24 год' },
        { seconds: 48 * 60 * 60, label: '48 год' },
      ],
    };
  },
  computed: {
    value: {
      get() {
        if (this.mode == 'range' && this.start && this.end) {
          return [moment(this.start), moment(this.end).add(1, 'day')];
        } else {
          return [moment().subtract(this.duration, 'seconds'), moment()];
        }
      },
    },
    emptyDaterange() {
      return !(this.start && this.end);
    },
    invalidDaterange() {
      return moment(this.start) > moment(this.end);
    },
    daterangeTooLong() {
      return moment(this.start).add(this.maxDuration, 'seconds').isBefore(moment(this.end));
    },
  },
  mounted() {
    this.duration = this.defaultDuration;
    this.valueChanged();

    // We want our lastUpdated text to update every ~500ms
    // We can do this by setting it to null and then the previous value.
    this.lastUpdateTimer = setInterval(() => {
      const _lastUpdate = this.lastUpdate;
      this.lastUpdate = null;
      this.lastUpdate = _lastUpdate;
    }, 500);
  },
  beforeDestroy() {
    clearInterval(this.lastUpdateTimer);
  },
  methods: {
    valueChanged() {
      if (
        this.mode == 'last_duration' ||
        (!this.emptyDaterange && !this.invalidDaterange && !this.daterangeTooLong)
      ) {
        this.lastUpdate = moment();
        this.$emit('input', this.value);
      }
    },
    refresh() {
      const tmpMode = this.mode;
      this.mode = '';
      this.mode = tmpMode;
      this.valueChanged();
    },
    applyRange() {
      this.mode = 'range';
      this.duration = 0;
      this.valueChanged();
    },
    applyLastDuration() {
      this.mode = 'last_duration';
      this.valueChanged();
    },
  },
};
</script>