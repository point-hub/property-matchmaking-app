<script setup lang="ts">
import { watchDebounced } from '@vueuse/core';
import { computed, ref } from 'vue';

import { getCitiesApi } from '@/composables/api/locations/get-cities.api';
import { getDistrictsApi } from '@/composables/api/locations/get-districts.api';
import { getVillagesApi } from '@/composables/api/locations/get-villages.api';
import { useCustomerPreferenceStore } from '@/stores/customer-preference.store';

type ILocationType = 'city' | 'district' | 'village';

/** What gets saved in the store for each chosen location */
interface ILocation {
  key: string; // unique, e.g. "district:3578010"
  type: ILocationType;
  code: string;
  name: string; // "Sukolilo"
  label: string; // "Sukolilo, Surabaya" (shown in the chip)
  village_name?: string;
  district_name?: string;
  city_name?: string;
  province_name?: string;
}

interface ILocationOption {
  _id: string;
  label: string;
  value: string; // same as location.key, so base-select gets a unique value
  type: string; // display label used by the template
  parent?: string;
  location: ILocation;
}

const MAX_LOCATIONS = 3;

const TYPE_LABEL: Record<ILocationType, string> = {
  city: 'Kota / Kabupaten',
  district: 'Kecamatan',
  village: 'Kelurahan',
};

const TYPE_ORDER: Record<ILocationType, number> = { city: 0, district: 1, village: 2 };

const preference = useCustomerPreferenceStore();
const isLoading = defineModel<boolean>('is-loading', { default: false });

const city = ref('');
const searchCity = ref('');
const optionsCity = ref<ILocationOption[]>([]);
const showErrors = ref(false);

// make sure the list exists so push/filter always work
if (!preference.data.locations) preference.data.locations = [];

const isMaxReached = computed(() => preference.data.locations.length >= MAX_LOCATIONS);

// hide options that are already selected
const availableOptions = computed(() =>
  optionsCity.value.filter(
    option => !preference.data.locations.some(item => item.key === option.location.key),
  ),
);

let requestId = 0;

const toOption = (location: ILocation, id: string, parent?: string): ILocationOption => ({
  _id: id,
  label: location.name,
  value: location.key,
  type: TYPE_LABEL[location.type],
  parent,
  location,
});

const getCities = async () => {
  const currentId = ++requestId;
  const keyword = searchCity.value.trim();

  try {
    isLoading.value = true;

    const [cities, districts, villages] = await Promise.allSettled([
      getCitiesApi({ search: { city_name: keyword }, page: 1, page_size: 10 }),
      getDistrictsApi({ search: { district_name: keyword }, page: 1, page_size: 10 }),
      getVillagesApi({ search: { village_name: keyword }, page: 1, page_size: 10 }),
    ]);

    // ignore stale responses (user kept typing)
    if (currentId !== requestId) return;

    const result: ILocationOption[] = [];

    if (cities.status === 'fulfilled') {
      for (const item of cities.value.data) {
        result.push(toOption({
          key: `city:${item.city_code}`,
          type: 'city',
          code: item.city_code,
          name: item.city_name,
          label: item.city_name,
          city_name: item.city_name,
          province_name: item.province_name,
        }, item._id, item.province_name));
      }
    }

    if (districts.status === 'fulfilled') {
      for (const item of districts.value.data) {
        result.push(toOption({
          key: `district:${item.district_code}`,
          type: 'district',
          code: item.district_code,
          name: item.district_name,
          label: `${item.district_name}, ${item.city_name}`,
          district_name: item.district_name,
          city_name: item.city_name,
          province_name: item.province_name,
        }, item._id, item.city_name));
      }
    }

    if (villages.status === 'fulfilled') {
      for (const item of villages.value.data) {
        result.push(toOption({
          key: `village:${item.village_code}`,
          type: 'village',
          code: item.village_code,
          name: item.village_name,
          label: `${item.village_name}, ${item.district_name}, ${item.city_name}`,
          village_name: item.village_name,
          district_name: item.district_name,
          city_name: item.city_name,
          province_name: item.province_name,
        }, item._id, `${item.district_name}, ${item.city_name}`));
      }
    }

    // exact match first, then prefix match, then city > district > village
    const lower = keyword.toLowerCase();
    const rank = (o: ILocationOption) => {
      const name = o.location.name.toLowerCase();
      if (name === lower) return 0;
      if (name.startsWith(lower)) return 1;
      return 2;
    };
    result.sort((a, b) =>
      rank(a) - rank(b)
      || TYPE_ORDER[a.location.type] - TYPE_ORDER[b.location.type]
      || a.location.name.localeCompare(b.location.name),
    );

    optionsCity.value = result;
  } finally {
    if (currentId === requestId) isLoading.value = false;
  }
};

const selectLocation = () => {
  if (!city.value) return;

  // city.value is the option's unique key, so we can find the full object
  const selected = optionsCity.value.find(option => option.value === city.value);

  if (
    selected
    && !isMaxReached.value
    && !preference.data.locations.some(item => item.key === selected.location.key)
  ) {
    preference.data.locations.push(selected.location);
  }

  city.value = '';
  searchCity.value = '';
  optionsCity.value = [];
};

const removeLocation = (key: string) => {
  preference.data.locations = preference.data.locations.filter(item => item.key !== key);
};

watchDebounced(
  searchCity,
  async () => {
    if (!isMaxReached.value && searchCity.value.trim().length >= 2) {
      await getCities();
    } else {
      requestId++; // invalidate any request still in flight
      isLoading.value = false;
      optionsCity.value = [];
    }
  },
  { debounce: 300, maxWait: 500 },
);

const continueWithValidation = () => {
  showErrors.value = true;
};

const typeBadgeClass = (type: string) =>
  type === 'Kecamatan'
    ? 'bg-orange-100 text-orange-800'
    : type === 'Kota / Kabupaten'
      ? 'bg-blue-100 text-blue-800'
      : 'bg-green-100 text-green-800';
</script>

<template>
  <main class="mx-auto w-full max-w-3xl px-4 py-6 sm:px-6 sm:py-10 lg:px-8 lg:py-12">
    <!-- Progress -->
    <div class="mb-10 sm:mb-16">
      <div class="mb-3 flex justify-between text-xs text-slate-500 sm:text-sm">
        <span>20% Complete</span>
        <span>1 / 5</span>
      </div>

      <div class="h-2 overflow-hidden rounded-full bg-slate-200">
        <div class="h-full w-1/5 rounded-full bg-blue-600"></div>
      </div>
    </div>

    <!-- Title -->
    <div class="mb-8 sm:mb-12">
      <h1 class="text-3xl font-bold tracking-tight text-slate-900 sm:mt-3 sm:text-4xl lg:text-5xl">
        Pilih Lokasi <span class="text-red-500">*</span>
      </h1>

      <p class="mt-4 text-base leading-7 text-slate-500 sm:mt-5 sm:text-lg sm:leading-8">
        Pilih lokasi yang Anda inginkan (maksimal {{ MAX_LOCATIONS }}), dan kami akan membantu menemukan
        properti yang tepat.
      </p>
    </div>

    <!-- Search -->
    <div class="mb-8 sm:mb-10">
      <div
        class="w-full rounded-2xl border border-slate-300 py-1 text-base outline-none transition focus-within:border-blue-600 focus-within:ring-2 focus-within:ring-blue-100 sm:text-lg"
        :class="isMaxReached ? 'bg-slate-100' : 'bg-white'"
      >
        <base-select
          v-model="city"
          v-model:search="searchCity"
          :placeholder="isMaxReached
            ? `Maksimal ${MAX_LOCATIONS} lokasi tercapai`
            : 'Cari kota, kecamatan, atau kelurahan / desa'"
          :options="availableOptions"
          :disabled="isMaxReached"
          @select="selectLocation"
          border="none"
        >
          <template #option="{ option, active }">
            <div
              class="flex items-center gap-3 border-slate-300!"
              :class="{ 'rounded-sm': active }"
            >
              <base-icon
                icon="i-fa-solid:location-dot"
                class="shrink-0 text-blue-900"
              />

              <div class="min-w-0 flex-1">
                <div class="text-sm font-semibold text-gray-900">
                  {{ option.label }}
                </div>
                <div class="text-sm text-gray-500">
                  {{ option.parent }}
                </div>
              </div>

              <span
                class="shrink-0 rounded-full px-3 py-1 text-xs font-medium"
                :class="typeBadgeClass(option.type)"
              >
                {{ option.type }}
              </span>
            </div>
          </template>

          <template #empty="{ search }">
            <div class="px-4 py-6 text-center text-sm text-gray-500">
              Tidak ada lokasi ditemukan untuk "{{ search }}".
            </div>
          </template>
        </base-select>
      </div>

      <p
        v-if="showErrors && !preference.data.locations?.length"
        class="mt-2 -mx-4 bg-red-100 px-4 py-2 text-xs leading-5 sm:mx-0 sm:text-sm"
      >
        <base-icon icon="i-fa7-solid:warning" class="bg-red" />
        Lokasi wajib diisi.
      </p>

      <p v-if="isMaxReached" class="mt-2 text-xs leading-5 text-slate-500 sm:text-sm">
        Anda sudah memilih {{ MAX_LOCATIONS }} lokasi. Hapus salah satu untuk memilih lokasi lain.
      </p>

      <!-- Selected Locations -->
      <div v-if="preference.data.locations?.length" class="mt-5">
        <p class="mb-3 text-sm font-medium text-slate-600">
          Lokasi pilihan Anda ({{ preference.data.locations.length }} / {{ MAX_LOCATIONS }})
        </p>

        <div class="flex flex-wrap gap-2 sm:gap-3">
          <div
            v-for="location in preference.data.locations"
            :key="location.key"
            class="flex max-w-full items-center gap-2 rounded-full bg-blue-50 py-2 pl-3 pr-2 text-sm font-medium text-blue-700 sm:pl-4"
          >
            <span class="break-words">
              {{ location.label }}
            </span>

            <span
              class="shrink-0 rounded-full px-2 py-0.5 text-[10px] font-medium"
              :class="typeBadgeClass(TYPE_LABEL[location.type])"
            >
              {{ TYPE_LABEL[location.type] }}
            </span>

            <base-button
              class="shrink-0 rounded-full bg-red-100"
              @click="removeLocation(location.key)"
            >
              <span class="h-3 w-3 i-fa7-solid:x"></span>
            </base-button>
          </div>
        </div>
      </div>
    </div>

    <!-- Footer -->
    <div class="mt-12 flex items-center justify-between gap-3 border-t border-slate-200 pt-6 sm:mt-20 sm:pt-8">
      <router-link
        to="/"
        class="inline-flex min-h-11 items-center justify-center rounded-xl border border-slate-300 px-5 py-3 text-sm font-medium transition hover:bg-slate-100 sm:px-6 sm:text-base"
      >
        Back
      </router-link>

      <router-link
        v-if="preference.data.locations?.length"
        to="/customer-preferences/budget"
        class="inline-flex min-h-11 items-center justify-center rounded-xl bg-primary px-6 py-3 text-sm font-semibold text-white transition sm:px-8 sm:text-base"
      >
        Continue
      </router-link>

      <button
        v-else
        type="button"
        class="inline-flex min-h-11 items-center justify-center rounded-xl bg-gray-300 px-6 py-3 text-sm font-semibold text-white sm:px-8 sm:text-base"
        @click="continueWithValidation"
      >
        Continue
      </button>
    </div>
  </main>
</template>