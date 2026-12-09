<script setup lang="ts">
  import '@/assets/radnik-shop.css'

  import { computed, onBeforeUnmount, onMounted, ref } from 'vue'
  import {
    ArrowDownRight,
    ChevronDown,
    ChevronUp,
    Search,
    SlidersHorizontal,
    X,
  } from 'lucide-vue-next'

  import ProductCard from '@/components/shop/ProductCard.vue'
  import { shopService } from '@/services/shopService'
  import type { ShopProduct } from '@/types/shop'
  import { getShopImageUrl } from '@/utils/shop'

  type SortOption = 'newest' | 'price-asc' | 'price-desc'

  const products = ref<ShopProduct[]>([])
  const loading = ref(true)
  const error = ref('')

  const search = ref('')
  const featuredProducts = computed(() =>
    products.value.filter(product => product.is_new || product.is_bestseller).slice(0, 4)
  )
  const catalog = ref<HTMLElement | null>(null)

  function browseCategory(slug: string) {
    setCategory(slug)
    catalog.value?.scrollIntoView()
  }

  const activeCategory = ref<string>('all')
  const selectedSizes = ref<string[]>([])
  const onlyAvailable = ref(false)
  const sortBy = ref<SortOption>('newest')

  const categoryFilterOpen = ref(true)
  const sizeFilterOpen = ref(true)
  const priceFilterOpen = ref(false)
  const availabilityFilterOpen = ref(false)

  const mobileFiltersOpen = ref(false)

  async function loadProducts() {
    loading.value = true
    error.value = ''

    try {
      const response = await shopService.getProducts()
      products.value = response.data
    } catch (e) {
      console.error(e)
      error.value = 'Trenutno nije moguće učitati proizvode.'
    } finally {
      loading.value = false
    }
  }

  onMounted(loadProducts)

  /* =========================================================
 HELPERS
 ========================================================= */

  function productAvailableQuantity(product: ShopProduct) {
    return product.variants.reduce((total, variant) => {
      return total + Math.max(0, variant.stock_quantity - variant.reserved_quantity)
    }, 0)
  }

  function productPrice(product: ShopProduct) {
    return Number(product.sale_price ?? product.price)
  }

  /* =========================================================
 CATEGORIES
 ========================================================= */

  const categories = computed(() => {
    const categoryMap = new Map<
      string,
      {
        name: string
        slug: string
        count: number
        image: ReturnType<typeof getShopImageUrl>
      }
    >()

    products.value.forEach(product => {
      const category = product.category

      if (!category) return

      const existing = categoryMap.get(category.slug)

      if (existing) {
        existing.count += 1
        existing.image ||= getShopImageUrl(product.main_image)
        return
      }

      categoryMap.set(category.slug, {
        name: category.name,
        slug: category.slug,
        count: 1,
        image: getShopImageUrl(product.main_image),
      })
    })

    return Array.from(categoryMap.values())
  })

  function setCategory(slug: string) {
    activeCategory.value = slug
  }

  /* =========================================================
 SIZES
 ========================================================= */

  const availableSizes = computed(() => {
    const sizes = new Set<string>()

    products.value.forEach(product => {
      product.variants.forEach(variant => {
        if (variant.is_active) {
          sizes.add(variant.size)
        }
      })
    })

    return Array.from(sizes)
  })

  function toggleSize(size: string) {
    if (selectedSizes.value.includes(size)) {
      selectedSizes.value = selectedSizes.value.filter(item => item !== size)

      return
    }

    selectedSizes.value.push(size)
  }

  /* =========================================================
 FILTER + SORT
 ========================================================= */

  const filteredProducts = computed(() => {
    const query = search.value.trim().toLocaleLowerCase('sr-Latn')
    let result = [...products.value]

    if (query) {
      result = result.filter(product => product.name.toLocaleLowerCase('sr-Latn').includes(query))
    }

    if (activeCategory.value !== 'all') {
      result = result.filter(product => product.category?.slug === activeCategory.value)
    }

    if (selectedSizes.value.length) {
      result = result.filter(product =>
        product.variants.some(
          variant =>
            selectedSizes.value.includes(variant.size) &&
            variant.is_active &&
            variant.stock_quantity - variant.reserved_quantity > 0
        )
      )
    }

    if (onlyAvailable.value) {
      result = result.filter(product => productAvailableQuantity(product) > 0)
    }

    switch (sortBy.value) {
      case 'price-asc':
        result.sort((a, b) => productPrice(a) - productPrice(b))
        break

      case 'price-desc':
        result.sort((a, b) => productPrice(b) - productPrice(a))
        break

      case 'newest':
      default:
        result.sort((a, b) => {
          if (a.is_new !== b.is_new) {
            return Number(b.is_new) - Number(a.is_new)
          }

          return a.sort_order - b.sort_order
        })
        break
    }

    return result
  })

  const filtersActive = computed(() => {
    return (
      !!search.value.trim() ||
      activeCategory.value !== 'all' ||
      selectedSizes.value.length > 0 ||
      onlyAvailable.value
    )
  })

  function clearFilters() {
    search.value = ''
    activeCategory.value = 'all'
    selectedSizes.value = []
    onlyAvailable.value = false
  }

  /* =========================================================
 MOBILE FILTERS
 ========================================================= */

  let previousOverflow = ''

  function openMobileFilters() {
    previousOverflow = document.body.style.overflow
    mobileFiltersOpen.value = true
    document.body.style.overflow = 'hidden'
  }

  function closeMobileFilters() {
    mobileFiltersOpen.value = false
    document.body.style.overflow = previousOverflow
  }
  onBeforeUnmount(() => {
    if (mobileFiltersOpen.value) closeMobileFilters()
  })
</script>

<template>
  <div class="radnik-shop shop-page min-h-screen bg-[#f8fafc]">
    <section class="shop-hero relative isolate overflow-hidden bg-[#071630] text-white">
      <img
        src="/club/web-shop-hero.png"
        alt=""
        class="absolute inset-0 -z-20 h-full w-full object-cover object-center"
      />
      <div class="absolute inset-0 -z-10 bg-[#071630]/75" />
      <div
        class="mx-auto flex min-h-[360px] max-w-[1440px] items-end px-4 py-10 sm:px-6 md:min-h-[440px] lg:px-10 lg:py-16"
      >
        <div>
          <p
            class="inline-block border-l-4 border-[#2563eb] bg-[#071630] px-3 py-2 text-xs font-bold uppercase tracking-[0.15em]"
          >
            FK Radnik Bijeljina · Zvanični webshop
          </p>
          <h1
            class="shop-heading mt-4 text-5xl font-extrabold uppercase leading-[0.9] sm:text-7xl lg:text-[88px]"
          >
            Za Nas<br />Za Klub<br />
            Za grad
          </h1>
          <p class="mt-4 max-w-sm text-sm text-white/90">
            Klupski dresovi, oprema i artikli za plavo-bijele.
          </p>
          <button
            type="button"
            class="radnik-primary mt-6 inline-flex min-h-12 items-center gap-3 px-5"
            @click="browseCategory('all')"
          >
            Pogledaj kolekciju <ArrowDownRight :size="18" />
          </button>
        </div>
      </div>
    </section>

    <section
      v-if="categories.length"
      aria-labelledby="shop-categories"
      class="mx-auto max-w-[1440px] px-4 pt-8 sm:px-6 lg:px-10"
    >
      <h2 id="shop-categories" class="radnik-section-title shop-heading">Kategorije opreme</h2>
      <div class="mt-4 grid grid-cols-2 gap-3 md:grid-cols-3 lg:grid-cols-4">
        <button
          v-for="(category, index) in categories"
          :key="category.slug"
          type="button"
          class="group grid grid-rows-[auto_1fr] overflow-hidden border border-slate-200 bg-white text-left hover:border-[#0052cc]"
          @click="browseCategory(category.slug)"
        >
          <span class="relative aspect-[2/1] bg-[#e9edff]">
            <img
              v-if="category.image"
              :src="category.image"
              alt=""
              loading="lazy"
              class="absolute inset-0 h-full w-full object-cover"
            />
            <span
              class="absolute left-2 top-2 bg-[#071630] px-2 py-1 text-xs font-bold text-white"
              >{{ String(index + 1).padStart(2, '0') }}</span
            >
          </span>
          <span class="flex items-center justify-between gap-2 p-3">
            <span
              class="shop-heading min-w-0 break-words text-xl font-bold uppercase leading-none"
              >{{ category.name }}</span
            >
            <ArrowDownRight :size="16" class="shrink-0 text-[#0052cc]" />
          </span>
        </button>
      </div>
    </section>

    <section
      v-if="featuredProducts.length"
      aria-labelledby="shop-featured"
      class="mx-auto max-w-[1440px] px-4 py-8 sm:px-6 lg:px-10"
    >
      <h2 id="shop-featured" class="radnik-section-title shop-heading">Izdvojena oprema</h2>
      <div class="mt-4 grid grid-cols-2 gap-3 sm:gap-5 lg:grid-cols-4">
        <ProductCard v-for="product in featuredProducts" :key="product.id" :product="product" />
      </div>
    </section>

    <div
      id="radnik-katalog"
      ref="catalog"
      class="mx-auto mt-8 max-w-[1440px] scroll-mt-24 px-4 pb-5 sm:px-6 lg:px-10"
    >
      <h2 class="radnik-section-title shop-heading">Katalog</h2>
      <label
        class="mt-4 flex min-h-12 max-w-md items-center gap-3 border border-slate-300 bg-white px-3 focus-within:border-[#0052cc]"
      >
        <Search :size="18" class="shrink-0 text-[#0052cc]" />
        <span class="sr-only">Pretraži proizvode</span>
        <input
          v-model="search"
          type="search"
          placeholder="Pretraži proizvode"
          class="min-w-0 flex-1 bg-transparent py-3 text-sm"
        />
      </label>
    </div>

    <!-- =====================================================
         CATEGORY BAR
         ===================================================== -->
    <div class="sticky top-20 z-30 border-b border-[#071630] bg-[#071630]">
      <div class="no-scrollbar mx-auto max-w-[1440px] overflow-x-auto px-4 sm:px-6">
        <div class="flex min-w-max items-center gap-7 lg:gap-9">
          <button
            type="button"
            class="category-tab"
            :class="{
              'category-tab--active': activeCategory === 'all',
            }"
            @click="setCategory('all')"
          >
            Sve
          </button>

          <button
            v-for="category in categories"
            :key="category.slug"
            type="button"
            class="category-tab"
            :class="{
              'category-tab--active': activeCategory === category.slug,
            }"
            @click="setCategory(category.slug)"
          >
            {{ category.name }}
          </button>
        </div>
      </div>
    </div>

    <!-- =====================================================
         SHOP CONTENT
         ===================================================== -->
    <main class="mx-auto min-h-[600px] max-w-[1440px] px-4 py-8 sm:px-6 lg:py-10">
      <!-- Mobile controls -->
      <div class="mb-6 flex items-center justify-between gap-4 lg:hidden">
        <button
          type="button"
          class="flex items-center gap-2 border border-[#e2e8f0] bg-white px-4 py-3 text-xs font-black uppercase tracking-[0.08em] text-[#0b1c3d]"
          @click="openMobileFilters"
        >
          <SlidersHorizontal :size="17" />

          Filteri

          <span
            v-if="filtersActive"
            class="flex h-5 min-w-5 items-center justify-center bg-[#0052cc] px-1 text-[10px] text-white"
          >
            {{
              selectedSizes.length +
              (activeCategory !== 'all' ? 1 : 0) +
              (onlyAvailable ? 1 : 0) +
              (search.trim() ? 1 : 0)
            }}
          </span>
        </button>

        <select
          v-model="sortBy"
          class="border border-[#e2e8f0] bg-white px-3 py-3 text-xs font-bold text-[#0b1c3d] outline-none"
        >
          <option value="newest">Najnovije</option>

          <option value="price-asc">Cijena: rastuće</option>

          <option value="price-desc">Cijena: padajuće</option>
        </select>
      </div>

      <div class="flex items-start gap-8">
        <!-- =================================================
             DESKTOP FILTERS
             ================================================= -->
        <aside class="hidden w-[230px] flex-shrink-0 lg:block">
          <div class="sticky top-[148px] border border-[#e2e8f0] bg-white p-5">
            <div class="mb-5 flex items-center justify-between border-b border-[#e2e8f0] pb-4">
              <h2 class="shop-heading text-xl font-black uppercase text-[#0b1c3d]">Filteri</h2>

              <button
                v-if="filtersActive"
                type="button"
                class="text-[10px] font-bold uppercase tracking-wider text-[#0052cc] hover:underline"
                @click="clearFilters"
              >
                Očisti
              </button>
            </div>

            <!-- Category filter -->
            <div class="border-b border-[#e2e8f0] pb-5">
              <button
                type="button"
                class="flex w-full items-center justify-between text-left"
                @click="categoryFilterOpen = !categoryFilterOpen"
              >
                <span class="text-[11px] font-black uppercase tracking-[0.08em] text-[#0b1c3d]">
                  Kategorija
                </span>

                <ChevronUp v-if="categoryFilterOpen" :size="15" class="text-[#526179]" />

                <ChevronDown v-else :size="15" class="text-[#526179]" />
              </button>

              <div v-show="categoryFilterOpen" class="mt-4 space-y-2.5">
                <label class="filter-checkbox">
                  <input
                    type="radio"
                    name="shop-category"
                    value="all"
                    :checked="activeCategory === 'all'"
                    @change="setCategory('all')"
                  />

                  <span> Sve ({{ products.length }}) </span>
                </label>

                <label v-for="category in categories" :key="category.slug" class="filter-checkbox">
                  <input
                    type="radio"
                    name="shop-category"
                    :value="category.slug"
                    :checked="activeCategory === category.slug"
                    @change="setCategory(category.slug)"
                  />

                  <span>
                    {{ category.name }}
                    ({{ category.count }})
                  </span>
                </label>
              </div>
            </div>

            <!-- Size filter -->
            <div v-if="availableSizes.length" class="border-b border-[#e2e8f0] py-5">
              <button
                type="button"
                class="flex w-full items-center justify-between text-left"
                @click="sizeFilterOpen = !sizeFilterOpen"
              >
                <span class="text-[11px] font-black uppercase tracking-[0.08em] text-[#0b1c3d]">
                  Veličina
                </span>

                <ChevronUp v-if="sizeFilterOpen" :size="15" class="text-[#526179]" />

                <ChevronDown v-else :size="15" class="text-[#526179]" />
              </button>

              <div v-show="sizeFilterOpen" class="mt-4 flex flex-wrap gap-2">
                <button
                  v-for="size in availableSizes"
                  :key="size"
                  type="button"
                  class="flex h-9 min-w-9 items-center justify-center border px-2 text-[11px] font-black transition"
                  :class="
                    selectedSizes.includes(size)
                      ? 'border-[#0052cc] bg-[#0052cc] text-white'
                      : 'border-[#e2e8f0] bg-white text-[#0b1c3d] hover:border-[#0052cc]'
                  "
                  @click="toggleSize(size)"
                >
                  {{ size }}
                </button>
              </div>
            </div>

            <!-- Price -->
            <div class="border-b border-[#e2e8f0] py-5">
              <button
                type="button"
                class="flex w-full items-center justify-between text-left"
                @click="priceFilterOpen = !priceFilterOpen"
              >
                <span class="text-[11px] font-black uppercase tracking-[0.08em] text-[#0b1c3d]">
                  Cijena
                </span>

                <ChevronUp v-if="priceFilterOpen" :size="15" class="text-[#526179]" />

                <ChevronDown v-else :size="15" class="text-[#526179]" />
              </button>

              <div v-show="priceFilterOpen" class="mt-4 text-xs leading-5 text-[#526179]">
                Sortiranje po cijeni možeš odabrati iznad proizvoda.
              </div>
            </div>

            <!-- Availability -->
            <div class="pt-5">
              <button
                type="button"
                class="flex w-full items-center justify-between text-left"
                @click="availabilityFilterOpen = !availabilityFilterOpen"
              >
                <span class="text-[11px] font-black uppercase tracking-[0.08em] text-[#0b1c3d]">
                  Dostupnost
                </span>

                <ChevronUp v-if="availabilityFilterOpen" :size="15" class="text-[#526179]" />

                <ChevronDown v-else :size="15" class="text-[#526179]" />
              </button>

              <label v-show="availabilityFilterOpen" class="filter-checkbox mt-4">
                <input v-model="onlyAvailable" type="checkbox" />

                <span> Samo proizvodi na stanju </span>
              </label>
            </div>
          </div>
        </aside>

        <!-- =================================================
             PRODUCTS
             ================================================= -->
        <section class="min-w-0 flex-1">
          <!-- Toolbar -->
          <div
            class="mb-7 hidden items-center justify-between border-b border-[#e2e8f0] pb-4 lg:flex"
          >
            <p class="text-xs text-[#526179]">
              Prikazano

              <span class="font-bold text-[#0b1c3d]">
                {{ filteredProducts.length }}
              </span>

              {{ filteredProducts.length === 1 ? 'proizvod' : 'proizvoda' }}
            </p>

            <div class="flex items-center gap-3">
              <label
                for="shop-sort"
                class="text-[10px] font-black uppercase tracking-[0.08em] text-[#0b1c3d]"
              >
                Sortiraj po:
              </label>

              <select
                id="shop-sort"
                v-model="sortBy"
                class="min-w-[150px] border border-[#e2e8f0] bg-white px-3 py-2 text-xs font-medium text-[#0b1c3d] outline-none transition focus:border-[#0052cc]"
              >
                <option value="newest">Najnovije</option>

                <option value="price-asc">Cijena: rastuće</option>

                <option value="price-desc">Cijena: padajuće</option>
              </select>
            </div>
          </div>

          <!-- Loading -->
          <div v-if="loading" class="grid grid-cols-2 gap-3 sm:gap-5 lg:grid-cols-3 xl:grid-cols-4">
            <div
              v-for="index in 8"
              :key="index"
              class="overflow-hidden border border-[#e2e8f0] bg-white"
            >
              <div class="aspect-[4/5] animate-pulse bg-[#e9edff]"></div>

              <div class="space-y-3 p-4">
                <div class="h-4 w-4/5 animate-pulse bg-slate-200"></div>

                <div class="h-4 w-20 animate-pulse bg-slate-200"></div>
              </div>
            </div>
          </div>

          <!-- Error -->
          <div v-else-if="error" class="border border-red-200 bg-white px-6 py-14 text-center">
            <p class="font-semibold text-[#071630]">
              {{ error }}
            </p>

            <button
              type="button"
              class="mt-5 bg-[#071630] px-6 py-3 text-xs font-black uppercase tracking-wider text-white transition hover:bg-[#0052cc]"
              @click="loadProducts"
            >
              Pokušaj ponovo
            </button>
          </div>

          <!-- Products -->
          <div
            v-else-if="filteredProducts.length"
            class="grid grid-cols-2 gap-3 sm:gap-5 lg:grid-cols-3 xl:grid-cols-4"
          >
            <ProductCard v-for="product in filteredProducts" :key="product.id" :product="product" />
          </div>

          <!-- Empty -->
          <div v-else class="border border-[#e2e8f0] bg-white px-6 py-16 text-center">
            <p class="shop-heading text-xl font-black uppercase text-[#0b1c3d]">Nema proizvoda</p>

            <p class="mt-2 text-sm text-[#526179]">
              Nema proizvoda koji odgovaraju izabranim filterima.
            </p>

            <button
              v-if="filtersActive"
              type="button"
              class="mt-5 text-xs font-black uppercase tracking-wider text-[#0052cc]"
              @click="clearFilters"
            >
              Očisti filtere
            </button>
          </div>
        </section>
      </div>
    </main>

    <!-- =====================================================
         MOBILE FILTER OVERLAY
         ===================================================== -->
    <div
      v-if="mobileFiltersOpen"
      class="fixed inset-0 z-[10000] bg-black/55 lg:hidden"
      @click.self="closeMobileFilters"
      @keydown.esc="closeMobileFilters"
    >
      <div
        role="dialog"
        aria-label="Filteri proizvoda"
        class="absolute bottom-0 left-0 right-0 max-h-[85vh] overflow-y-auto bg-white"
      >
        <div
          class="sticky top-0 z-10 flex items-center justify-between border-b border-[#e2e8f0] bg-white px-5 py-4"
        >
          <h2 class="shop-heading text-xl font-black uppercase text-[#0b1c3d]">Filteri</h2>

          <button
            type="button"
            aria-label="Zatvori filtere"
            class="flex h-11 w-11 items-center justify-center bg-[#f8fafc] text-[#0b1c3d]"
            @click="closeMobileFilters"
          >
            <X :size="18" />
          </button>
        </div>

        <div class="space-y-7 p-5">
          <!-- Category -->
          <div>
            <h3 class="mb-4 text-[11px] font-black uppercase tracking-[0.08em] text-[#0b1c3d]">
              Kategorija
            </h3>

            <div class="space-y-3">
              <label class="filter-checkbox">
                <input
                  type="radio"
                  name="mobile-shop-category"
                  :checked="activeCategory === 'all'"
                  @change="setCategory('all')"
                />

                <span> Sve ({{ products.length }}) </span>
              </label>

              <label v-for="category in categories" :key="category.slug" class="filter-checkbox">
                <input
                  type="radio"
                  name="mobile-shop-category"
                  :checked="activeCategory === category.slug"
                  @change="setCategory(category.slug)"
                />

                <span>
                  {{ category.name }}
                  ({{ category.count }})
                </span>
              </label>
            </div>
          </div>

          <!-- Sizes -->
          <div v-if="availableSizes.length" class="border-t border-[#e2e8f0] pt-6">
            <h3 class="mb-4 text-[11px] font-black uppercase tracking-[0.08em] text-[#0b1c3d]">
              Veličina
            </h3>

            <div class="flex flex-wrap gap-2">
              <button
                v-for="size in availableSizes"
                :key="size"
                type="button"
                class="flex h-10 min-w-10 items-center justify-center border px-3 text-xs font-black"
                :class="
                  selectedSizes.includes(size)
                    ? 'border-[#0052cc] bg-[#0052cc] text-white'
                    : 'border-[#e2e8f0] text-[#0b1c3d]'
                "
                @click="toggleSize(size)"
              >
                {{ size }}
              </button>
            </div>
          </div>

          <!-- Availability -->
          <div class="border-t border-[#e2e8f0] pt-6">
            <label class="filter-checkbox">
              <input v-model="onlyAvailable" type="checkbox" />

              <span> Samo proizvodi na stanju </span>
            </label>
          </div>

          <!-- Buttons -->
          <div class="flex gap-3 border-t border-[#e2e8f0] pt-5">
            <button
              type="button"
              class="flex-1 border border-[#e2e8f0] px-4 py-3 text-xs font-black uppercase tracking-wider text-[#0b1c3d]"
              @click="clearFilters"
            >
              Očisti
            </button>

            <button
              type="button"
              class="flex-1 bg-[#0052cc] px-4 py-3 text-xs font-black uppercase tracking-wider text-white"
              @click="closeMobileFilters"
            >
              Prikaži
              {{ filteredProducts.length }}
            </button>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
  .shop-page {
    font-family: Inter, system-ui, sans-serif;
  }

  .shop-heading {
    font-family: 'Barlow Condensed', 'Arial Narrow', Arial, sans-serif;
  }

  /* =========================================================
 HERO
 ========================================================= */

  /* =========================================================
 CATEGORY BAR
 ========================================================= */

  .category-tab {
    position: relative;

    padding: 1rem 0;

    color: rgba(255, 255, 255, 0.62);

    font-size: 10px;
    line-height: 1;
    font-weight: 900;
    letter-spacing: 0.07em;
    text-transform: uppercase;

    transition:
      color 200ms ease,
      opacity 200ms ease;
  }

  .category-tab:hover {
    color: #ffffff;
  }

  .category-tab::after {
    content: '';

    position: absolute;
    left: 0;
    right: 0;
    bottom: 0;

    height: 2px;

    background: #b2c5ff;

    transform: scaleX(0);
    transform-origin: center;

    transition: transform 200ms ease;
  }

  .category-tab--active {
    color: #ffffff;
  }

  .category-tab--active::after {
    transform: scaleX(1);
  }

  /* =========================================================
 FILTERS
 ========================================================= */

  .filter-checkbox {
    display: flex;
    align-items: center;
    gap: 0.65rem;

    cursor: pointer;

    color: #526179;

    font-size: 12px;
    line-height: 1.4;
  }

  .filter-checkbox:hover {
    color: #0b1c3d;
  }

  .filter-checkbox input {
    width: 14px;
    height: 14px;

    cursor: pointer;

    accent-color: #0052cc;
  }

  /* =========================================================
 SCROLLBAR
 ========================================================= */

  .no-scrollbar {
    scrollbar-width: none;
  }

  .no-scrollbar::-webkit-scrollbar {
    display: none;
  }
</style>
