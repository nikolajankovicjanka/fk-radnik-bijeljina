<script setup lang="ts">
  import { ArrowRight, Check, Mail, PackageCheck, ShoppingBag } from 'lucide-vue-next'
  import { computed } from 'vue'
  import { useRoute } from 'vue-router'
  import '@/assets/radnik-shop.css'

  const route = useRoute()
  const orderNumber = computed(() => String(route.query.order ?? ''))
  const total = computed(() => {
    const value = Number(route.query.total ?? 0)
    return `${value.toFixed(2).replace('.', ',')} KM`
  })
  const isPickup = computed(() => route.query.delivery === 'pickup')
</script>

<template>
  <main class="radnik-shop min-h-[75vh] bg-[#f2f3ff] px-4 py-12 sm:px-6 lg:py-20">
    <div class="mx-auto max-w-2xl border border-slate-200 bg-white">
      <div
        class="flex items-center gap-2 bg-[#071630] px-5 py-3 text-xs font-bold uppercase tracking-wide text-white sm:px-8"
      >
        <ShoppingBag :size="16" aria-hidden="true" />
        Zvanični klupski webshop · FK Radnik Bijeljina
      </div>

      <div class="p-5 sm:p-8">
        <span class="inline-grid h-12 w-12 place-items-center bg-[#0052cc] text-white">
          <Check :size="24" :stroke-width="3" aria-hidden="true" />
        </span>
        <p class="mt-5 text-xs font-bold uppercase tracking-wide text-[#003d9b]">
          Narudžba je zaprimljena
        </p>
        <h1
          class="radnik-heading mt-1 text-4xl font-extrabold uppercase leading-none text-[#003d9b] sm:text-5xl"
        >
          Hvala vam na podršci Radniku!
        </h1>

        <dl class="mt-6 grid gap-px border border-slate-200 bg-slate-200 sm:grid-cols-3">
          <div class="bg-slate-50 p-3">
            <dt class="text-xs font-bold text-slate-600">Broj narudžbe</dt>
            <dd class="mt-1 break-words font-bold text-[#003d9b]">{{ orderNumber }}</dd>
          </div>
          <div class="bg-slate-50 p-3">
            <dt class="text-xs font-bold text-slate-600">Ukupno</dt>
            <dd class="mt-1 font-bold">{{ total }}</dd>
          </div>
          <div class="bg-slate-50 p-3">
            <dt class="flex items-center gap-1 text-xs font-bold text-slate-600">
              <PackageCheck :size="15" aria-hidden="true" /> Preuzimanje
            </dt>
            <dd class="mt-1 text-sm font-bold">
              {{ isPickup ? 'Lično preuzimanje' : 'Kurirska dostava' }}
            </dd>
          </div>
        </dl>

        <p
          class="mt-5 flex items-start gap-2 border-l-4 border-[#0052cc] bg-slate-50 p-3 text-sm text-slate-700"
        >
          <Mail :size="17" class="mt-0.5 shrink-0 text-[#0052cc]" aria-hidden="true" />
          Sačuvajte broj narudžbe. Potvrdu narudžbe dobićete putem e-maila.
        </p>

        <RouterLink
          to="/shop"
          class="radnik-primary mt-6 inline-flex min-h-12 items-center gap-2 px-5"
        >
          Nazad u webshop
          <ArrowRight :size="17" aria-hidden="true" />
        </RouterLink>
      </div>
    </div>
  </main>
</template>
