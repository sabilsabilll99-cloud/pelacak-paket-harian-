<script setup lang="ts">
import { computed, onMounted, ref } from 'vue'
import { useRouter } from 'vue-router'

import { createGroup, listGroups, type Group } from '@/api'

const router = useRouter()
const groups = ref<Group[]>([])
const name = ref('')
const error = ref('')
const loading = ref(true)
const creating = ref(false)
const search = ref('')
const sort = ref<'newest' | 'oldest' | 'name'>('newest')
const sortItems = [
  { label: 'Terbaru', value: 'newest' },
  { label: 'Terlama', value: 'oldest' },
  { label: 'Nama A–Z', value: 'name' },
]

const visible = computed(() => {
  const q = search.value.trim().toLowerCase()
  const list = groups.value.filter((g) => g.name.toLowerCase().includes(q))
  return list.sort((a, b) =>
    sort.value === 'name'
      ? a.name.localeCompare(b.name)
      : sort.value === 'newest'
        ? new Date(b.createdAt).getTime() - new Date(a.createdAt).getTime()
        : new Date(a.createdAt).getTime() - new Date(b.createdAt).getTime(),
  )
})

const formatDate = (t: string | number) =>
  new Date(t).toLocaleDateString('id-ID', {
    day: 'numeric',
    month: 'short',
    year: 'numeric',
  })

async function load() {
  loading.value = true
  error.value = ''
  try {
    groups.value = await listGroups()
  } catch {
    error.value = 'Gagal memuat daftar sesi pengiriman.'
  } finally {
    loading.value = false
  }
}

async function create() {
  const val = name.value.trim()
  if (!val || creating.value) return
  creating.value = true
  error.value = ''
  try {
    const g = await createGroup(val)
    name.value = ''
    await router.push(`/groups/${g.id}`)
  } catch {
    error.value = 'Gagal membuat sesi pengiriman baru.'
  } finally {
    creating.value = false
  }
}

onMounted(load)
</script>

<template>
  <div class="mx-auto flex w-full max-w-2xl flex-col gap-6">
    <div>
      <h1 class="text-2xl font-bold">📦 Pelacak Paket Harian</h1>
      <p class="text-sm text-muted">
        Catat rute pengiriman, paket COD, dan kendala retur harian dengan cepat.
      </p>
    </div>

    <UCard>
      <form class="flex gap-2" @submit.prevent="create">
        <UInput
          v-model="name"
          class="flex-1"
          :maxlength="60"
          placeholder="Nama Sesi / Rute (misal: Senin 1 Des - Rute Pasar)"
        />
        <UButton type="submit" icon="i-lucide-plus" :loading="creating" :disabled="!name.trim()">
          Buat Sesi
        </UButton>
      </form>
    </UCard>

    <UAlert
      v-if="error"
      color="error"
      variant="subtle"
      icon="i-lucide-triangle-alert"
      :title="error"
    >
      <template #actions>
        <UButton size="xs" color="error" variant="outline" @click="load">Coba lagi</UButton>
      </template>
    </UAlert>

    <div class="flex flex-col gap-3">
      <div class="flex gap-2">
        <UInput
          v-model="search"
          class="flex-1"
          icon="i-lucide-search"
          placeholder="Cari tanggal atau rute pengiriman..."
        />
        <USelect v-model="sort" :items="sortItems" class="w-36" />
      </div>

      <div v-if="loading" class="space-y-2">
        <USkeleton v-for="i in 3" :key="i" class="h-16 w-full" />
      </div>

      <UEmpty
        v-else-if="!visible.length"
        icon="i-lucide-package"
        title="Belum ada sesi pengiriman"
        description="Buat sesi atau rute pengiriman baru di kotak atas untuk mulai mencatat paket."
      />

      <div v-else class="grid gap-2">
        <UCard
          v-for="g in visible"
          :key="g.id"
          class="cursor-pointer transition hover:border-primary"
          @click="router.push(`/groups/${g.id}`)"
        >
          <div class="flex items-center justify-between gap-3">
            <div class="min-w-0 flex-1">
              <p class="truncate font-semibold">{{ g.name }}</p>
              <p class="text-xs text-muted">Dibuat: {{ formatDate(g.createdAt) }}</p>
            </div>
            <UButton
              icon="i-lucide-chevron-right"
              color="neutral"
              variant="ghost"
              size="sm"
              aria-label="Buka sesi"
            />
          </div>
        </UCard>
      </div>
    </div>
  </div>
</template>
