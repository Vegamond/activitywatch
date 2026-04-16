<template lang="pug">
div
  b-alert(v-if="isVisible", variant="info", show)
    | Доступна нова версія програми (v{{ latestVersion }}) для
    | #[a(href="https://activitywatch.net/downloads/" target="_blank" class="alert-link") завантаження].
    | Ви також можете #[a(href="javascript:void(0);" class="alert-link" @click="disableCheck") вимкнути]
    | майбутні нагадування та автоматичну перевірку оновлень.
    button(type="button", class="close", @click="isVisible=false") &times;

  b-alert(v-if="isFollowUpVisible", variant="success", show)
    | Автоматичну перевірку нових версій вимкнено. Ви зможете знову увімкнути її на
    | #[router-link(to="/settings" class="alert-link" @click.native="isFollowUpVisible=false") сторінці налаштувань].
    button(type="button", class="close", @click="isFollowUpVisible=false") &times;
</template>

<script lang="ts">
import axios from 'axios';
import moment from 'moment';
import semver from 'semver';
import { mapWritableState } from 'pinia';

import { useSettingsStore, LONG_BACKOFF_PERIOD, SHORT_BACKOFF_PERIOD } from '~/stores/settings';
import { getClient } from '~/util/awclient';

// Після нагадування користувачеві кожні SHORT_BACKOFF_PERIOD днів протягом BACKOFF_THRESHOLD разів, перемикаємося на LONG_BACKOFF_PERIOD
const BACKOFF_THRESHOLD = 5;

export default {
  name: 'new-release-notification',
  data() {
    return {
      isVisible: false,
      isFollowUpVisible: false,
      currentVersion: null,
      latestVersion: null,
      latestVersionDate: null,
      SHORT_BACKOFF_PERIOD: SHORT_BACKOFF_PERIOD,
      LONG_BACKOFF_PERIOD: LONG_BACKOFF_PERIOD,
    };
  },
  computed: {
    ...mapWritableState(useSettingsStore, { data: 'newReleaseCheckData' }),
  },
  async mounted() {
    await useSettingsStore().ensureLoaded();
    if (this.data && (!this.data.isEnabled || moment() < moment(this.data.nextCheckTime))) return;

    await this.retrieveCurrentVersion();
    await this.retrieveLatestVersion();
    this.isVisible = this.getHasNewRelease() && this.getReleaseIsReady();

    if (this.isVisible && this.data) {
      const _timesChecked = Math.min(this.data.timesChecked + 1, BACKOFF_THRESHOLD);
      const _howOftenToCheck =
        _timesChecked > BACKOFF_THRESHOLD - 1 ? LONG_BACKOFF_PERIOD : SHORT_BACKOFF_PERIOD;
      this.data = {
        isEnabled: true,
        nextCheckTime: moment().add(_howOftenToCheck, 'seconds'),
        howOftenToCheck: _howOftenToCheck,
        timesChecked: _timesChecked,
      };
    } else {
      this.data = {
        isEnabled: true,
        nextCheckTime: moment().add(SHORT_BACKOFF_PERIOD, 'seconds'),
        howOftenToCheck: SHORT_BACKOFF_PERIOD,
        timesChecked: this.isVisible ? 1 : 0,
      };
    }
  },
  methods: {
    async retrieveCurrentVersion() {
      try {
        const response = await getClient().getInfo();
        this.currentVersion = this.cleanVersionTag(response.version);
      } catch (err) {
        console.error('не вдалося підключитися до aw-server: ', err);
      }
    },
    async retrieveLatestVersion() {
      try {
        const response = await axios.get(
          'https://api.github.com/repos/ActivityWatch/activitywatch/releases/latest'
        );
        this.latestVersion = this.cleanVersionTag(response.data.tag_name);
        this.latestVersionDate = moment(response.data.published_at);
      } catch (err) {
        console.error('не вдалося підключитися до GitHub API для перевірки версії: ', err);
      }
    },
    cleanVersionTag(tag) {
      tag = tag.trim();
      const plus_idx = tag.indexOf('+');
      tag = tag.substring(0, plus_idx != -1 ? plus_idx : tag.length);
      const space_idx = tag.indexOf(' ');
      tag = tag.substring(0, space_idx != -1 ? space_idx : tag.length);

      return semver.valid(tag);
    },
    getHasNewRelease() {
      if (!this.currentVersion || !this.latestVersion) return false;
      return semver.gt(this.latestVersion, this.currentVersion);
    },
    getReleaseIsReady() {
      if (!this.latestVersionDate) return false;
      return moment().diff(this.latestVersionDate, 'hours') > 24;
    },
    disableCheck() {
      this.data = { ...this.data, isEnabled: false };
      this.isVisible = false;
      this.isFollowUpVisible = true;
    },
  },
};
</script>