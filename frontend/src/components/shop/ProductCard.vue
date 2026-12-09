<script setup lang="ts">
  import { computed } from 'vue'
  import { ArrowUpRight } from 'lucide-vue-next'
  import type { ShopProduct } from '@/types/shop'
  import { getShopImageUrl } from '@/utils/shop'
  import '@/assets/radnik-shop.css'

  const props = defineProps<{ product: ShopProduct }>()

  const name = computed(() => props.product.name.trim())
  const target = computed(() => ({ name: 'ShopProduct', params: { slug: props.product.slug } }))
  const image = computed(() => getShopImageUrl(props.product.main_image))
  const alternateImage = computed(() =>
    (props.product.images ?? [])
      .map(entry => getShopImageUrl(entry.image_path))
      .find(url => url && url !== image.value)
  )
  const available = computed(() =>
    props.product.variants.some(
      variant => variant.is_active && variant.stock_quantity > variant.reserved_quantity
    )
  )
  const price = computed(() => props.product.sale_price ?? props.product.price)
  const hasDiscount = computed(() => Number(price.value) < Number(props.product.price))

  function formatPrice(value: string) {
    return `${Number(value).toFixed(2).replace('.', ',')} KM`
  }
</script>

<template>
  <article
    class="radnik-shop flex h-full min-w-0 border border-slate-200 bg-white hover:border-[#0052cc] focus-within:border-[#0052cc]"
  >
    <RouterLink :to="target" class="group flex w-full min-w-0 flex-col">
      <div class="relative aspect-[4/5] overflow-hidden border-b border-slate-200 bg-slate-50">
        <img v-if="image" :src="image" alt="" loading="lazy" class="h-full w-full object-cover" />
        <div v-else class="grid h-full place-items-center">
          <img
            src="/logo/FK_Radnik_logo.png"
            alt=""
            loading="lazy"
            class="w-2/5 max-w-24 opacity-20 grayscale"
          />
        </div>
        <img
          v-if="image && alternateImage"
          :src="alternateImage"
          alt=""
          loading="lazy"
          class="absolute inset-0 hidden h-full w-full object-cover opacity-0 transition-opacity sm:block sm:group-hover:opacity-100"
        />

        <div class="absolute left-2 top-2 flex flex-col items-start gap-1 sm:left-3 sm:top-3">
          <span
            v-if="!available"
            class="radnik-heading bg-[#071630] px-2 py-1 text-xs font-bold uppercase tracking-wide text-white"
            >Rasprodato</span
          >
          <span
            v-else-if="product.is_new"
            class="radnik-heading bg-[#0052cc] px-2 py-1 text-xs font-bold uppercase tracking-wide text-white"
            >Novo</span
          >
          <span
            v-else-if="product.is_bestseller"
            class="radnik-heading bg-[#071630] px-2 py-1 text-xs font-bold uppercase tracking-wide text-white"
            >Najprodavanije</span
          >
          <span
            v-if="hasDiscount"
            class="radnik-heading bg-red-700 px-2 py-1 text-xs font-bold uppercase tracking-wide text-white"
            >Akcija</span
          >
        </div>
      </div>

      <div class="flex flex-1 flex-col p-3 sm:p-4">
        <p
          v-if="product.category"
          class="truncate text-[10px] font-bold uppercase tracking-wide text-slate-600"
        >
          {{ product.category.name }}
        </p>
        <h3
          class="radnik-heading mb-3 mt-1 line-clamp-2 text-lg font-bold uppercase leading-none sm:text-[22px]"
        >
          {{ name }}
        </h3>
        <div class="mt-auto flex items-end justify-between gap-1.5">
          <div class="min-w-0">
            <p v-if="hasDiscount" class="text-[11px] text-slate-600 line-through">
              {{ formatPrice(product.price) }}
            </p>
            <p class="text-[13px] font-bold leading-tight text-[#003d9b] sm:text-lg">
              {{ formatPrice(price) }}
            </p>
          </div>
          <span
            class="grid h-6 w-6 shrink-0 place-items-center border border-slate-200 text-[#0052cc] group-hover:border-[#0052cc] group-hover:bg-[#0052cc] group-hover:text-white sm:h-8 sm:w-8"
          >
            <ArrowUpRight :size="15" aria-hidden="true" />
          </span>
        </div>
      </div>
    </RouterLink>
  </article>
</template>
