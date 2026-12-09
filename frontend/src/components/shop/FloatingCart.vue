<script setup lang="ts">
  import { computed } from 'vue'
  import { useRoute } from 'vue-router'
  import { ChevronRight, ShoppingBag } from 'lucide-vue-next'
  import { useCartStore } from '@/stores/cart'
  import '@/assets/radnik-shop.css'

  const route = useRoute()
  const cartStore = useCartStore()

  const shouldShow = computed(
    () => route.path.startsWith('/shop') && !cartStore.isEmpty && route.name !== 'ShopCart'
  )

  const itemLabel = computed(() =>
    cartStore.totalItems === 1 ? '1 artikal' : `${cartStore.totalItems} artikla`
  )
</script>

<template>
  <Transition name="floating-cart">
    <RouterLink
      v-if="shouldShow"
      :to="{ name: 'ShopCart' }"
      :aria-label="`Otvori korpu · ${itemLabel}`"
      class="radnik-floating-cart group fixed z-[60] inline-flex min-h-12 items-center gap-2 border border-[#003d9b] bg-[#0052cc] px-3 text-white hover:bg-[#071630] sm:gap-3 sm:px-4"
    >
      <ShoppingBag :size="20" aria-hidden="true" />
      <span class="radnik-heading hidden text-lg font-bold uppercase sm:inline">Korpa</span>
      <span class="min-w-6 border border-white/40 px-1 text-center text-xs font-bold leading-6">
        {{ cartStore.totalItems > 99 ? '99+' : cartStore.totalItems }}
      </span>
      <ChevronRight :size="16" class="hidden sm:inline" aria-hidden="true" />
    </RouterLink>
  </Transition>
</template>

<style scoped>
  .radnik-floating-cart {
    right: max(16px, env(safe-area-inset-right));
    bottom: max(16px, env(safe-area-inset-bottom));
  }

  .floating-cart-enter-active,
  .floating-cart-leave-active {
    transition:
      opacity 180ms ease,
      transform 180ms ease;
  }

  .floating-cart-enter-from,
  .floating-cart-leave-to {
    opacity: 0;
    transform: translateY(8px);
  }
</style>
