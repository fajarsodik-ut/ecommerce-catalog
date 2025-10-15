<template>
  <div
    class="product-viewer"
    :class="{
      'men-theme': categoryState === 'men',
      'women-theme': categoryState === 'women',
      'unavail-theme': categoryState === 'unavailable'
    }"
  >
    <div class="controls">
      <button @click="prevProduct" :disabled="loading" class="prev-btn" aria-label="Produk Sebelumnya">
        <span v-if="!loading">Sebelumnya</span>
        <span v-else>Memuat...</span>
      </button>
      <button @click="nextProduct" :disabled="loading" class="next-btn">
        <span v-if="!loading">Produk Selanjutnya</span>
        <span v-else>Memuat...</span>
      </button>
      <span class="index">#{{ index }}</span>
      <label class="skip-toggle">
        <input type="checkbox" v-model="autoSkip" />
        <span>Lewati non-pakaian</span>
      </label>
    </div>

    <transition name="fade" mode="out-in">
      <section
        v-if="product"
        :key="product.id + '-' + categoryState"
        class="product-card"
        :class="{
          'men-design': categoryState === 'men',
          'women-design': categoryState === 'women',
          'unavailable-design': categoryState === 'unavailable'
        }"
      >
        <header class="header" v-if="categoryState !== 'unavailable'">
          <h2 class="title">{{ product.title }}</h2>
          <div class="meta-row">
            <span class="category-label">{{ product.category }}</span>
            <div v-if="product.rating" class="rating-row">
              <span class="rating-text">{{ product.rating.rate }}/5</span>
              <span class="rating-dots" aria-hidden="true">
                <span v-for="n in 5" :key="n" :class="['dot', { filled: n <= ratingDots }]"></span>
              </span>
            </div>
          </div>
          <hr class="divider" />
        </header>

        <div class="content" v-if="categoryState !== 'unavailable'">
          <img :src="product.image" :alt="product.title" class="image" />
          <p class="description">{{ product.description }}</p>
        </div>
        <hr v-if="categoryState !== 'unavailable'" class="divider" />

        <div v-if="categoryState !== 'unavailable'" class="actions">
          <div class="price-big">{{ formattedPrice }}</div>
          <div class="cta-buttons">
            <button class="primary-btn" @click="buyNow">Beli Sekarang</button>
            <button class="outline-btn" @click="nextProduct">Produk Selanjutnya</button>
          </div>
        </div>

        <div class="unavailable" v-else>
          <h3>Produk Tidak Tersedia</h3>
          <p>Produk ini bukan termasuk kategori pakaian pria atau wanita.</p>
          <p class="category-chip">Kategori: {{ product.category }}</p>
        </div>
      </section>

      <section v-else key="empty" class="product-card skeleton">
        <div class="header">
          <div class="skeleton-line w-70"></div>
          <div class="skeleton-line w-30"></div>
        </div>
        <div class="content">
          <div class="skeleton-image"></div>
          <div class="skeleton-line w-90"></div>
          <div class="skeleton-line w-80"></div>
        </div>
      </section>
    </transition>

    <p v-if="error" class="error">{{ error }}</p>
  </div>
</template>

<script>
export default {
  name: 'ProductCard',
  data() {
    return {
      index: 1,
      product: null,
      loading: false,
      error: null,
      autoSkip: true,
      cache: Object.create(null)
    };
  },
  computed: {
    categoryState() {
      const cat = this.product?.category || '';
      if (cat === "men's clothing") return 'men';
      if (cat === "women's clothing") return 'women';
      return 'unavailable';
    },
    ratingDots() {
      const rate = this.product?.rating?.rate ?? 0;
      return Math.round(Math.max(0, Math.min(5, rate)));
    },
    formattedPrice() {
      if (!this.product) return '';
      try {
        return new Intl.NumberFormat('en-US', { style: 'currency', currency: 'USD' }).format(this.product.price);
      } catch (e) {
        return `$${this.product.price}`;
      }
    }
  },
  mounted() {
    this.fetchProduct(this.index);
  },
  methods: {
    stepIndex(current, direction) {
      if (direction === 'backward') {
        return current <= 1 ? 20 : current - 1;
      }
      return current >= 20 ? 1 : current + 1;
    },
    async fetchProduct(i, attempts = 0, direction = 'forward') {
      if (attempts === 0) this.loading = true;
      this.error = null;
      try {
        let data = this.cache[i];
        if (!data) {
          const res = await fetch(`https://fakestoreapi.com/products/${i}`);
          if (!res.ok) throw new Error(`HTTP ${res.status}`);
          data = await res.json();
          this.cache[i] = data;
        }
        this.product = data;

        if (this.autoSkip && this.categoryState === 'unavailable' && attempts < 20) {
          const nextIdx = this.stepIndex(this.index, direction);
          this.index = nextIdx;
          return this.fetchProduct(nextIdx, attempts + 1, direction);
        }
      } catch (err) {
        console.error(err);
        this.error = 'Gagal memuat produk. Silakan coba lagi.';
      } finally {
        if (attempts === 0) this.loading = false;
      }
    },
    nextProduct() {
      this.index = this.stepIndex(this.index, 'forward');
      this.fetchProduct(this.index, 0, 'forward');
    },
    prevProduct() {
      this.index = this.stepIndex(this.index, 'backward');
      this.fetchProduct(this.index, 0, 'backward');
    },
    buyNow() {
      const title = this.product?.title || 'produk ini';
      alert(`Membeli ${title} — aksi demo`);
    }
  }
};
</script>

<style scoped>
.product-viewer {
  display: grid;
  gap: 1rem;
}
.controls {
  display: flex;
  align-items: center;
  gap: 0.75rem;
}
.prev-btn, .next-btn {
  padding: 0.6rem 1rem;
  border: none;
  border-radius: 8px;
  background: var(--btn-bg, #333);
  color: #fff;
  cursor: pointer;
  transition: transform 160ms ease, box-shadow 160ms ease, background 160ms ease;
}
.prev-btn:hover:not(:disabled), .next-btn:hover:not(:disabled) { transform: translateY(-1px); box-shadow: 0 8px 20px rgba(0,0,0,0.12); }
.prev-btn:active:not(:disabled), .next-btn:active:not(:disabled) { transform: translateY(0); box-shadow: 0 4px 10px rgba(0,0,0,0.12); }
.prev-btn:disabled, .next-btn:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}
.index { opacity: 0.7; }
.skip-toggle {
  margin-left: auto;
  display: inline-flex;
  align-items: center;
  gap: 0.35rem;
  font-size: 0.9rem;
  opacity: 0.85;
}
.product-card {
  border-radius: 16px;
  overflow: hidden;
  transition: background 300ms ease, color 300ms ease, transform 300ms ease, box-shadow 300ms ease, border-color 300ms ease;
  padding: 1rem;
  border: 1px solid rgba(0,0,0,0.06);
  /* Consistent sizing */
  width: 100%;
  max-width: var(--card-max-width, 900px);
  min-height: var(--card-height, 420px);
  margin-inline: auto;
}
.product-card:hover { transform: translateY(-2px); }
.header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 1rem;
}
.title {
  font-size: 1.1rem;
  line-height: 1.3;
  margin: 0;
  /* Clamp to prevent height growth */
  display: -webkit-box;
  line-clamp: 2;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
}
.price-rating { display: flex; align-items: center; gap: 0.75rem; }
.meta-row { display: flex; align-items: center; justify-content: space-between; gap: 0.75rem; margin-top: 0.35rem; }
.category-label { font-size: 0.9rem; opacity: 0.85; }
.rating-row { display: inline-flex; align-items: center; gap: 0.5rem; opacity: 0.9; }
.rating-text { font-size: 0.9rem; }
.rating-dots { display: inline-flex; gap: 4px; }
.dot { width: 10px; height: 10px; border-radius: 50%; background: rgba(0,0,0,0.15); display: inline-block; }
.product-viewer.men-theme .dot.filled { background: var(--men-primary); }
.product-viewer.women-theme .dot.filled { background: var(--women-primary); }
.product-viewer.unavail-theme .dot.filled { background: #6b7280; }
.divider { border: 0; height: 1px; background: rgba(0,0,0,0.08); margin: 0.75rem 0; }
.content {
  display: grid;
  grid-template-columns: var(--image-size, 320px) 1fr;
  gap: 1rem;
  align-items: start;
  margin-top: 1rem;
}
.image {
  width: var(--image-size, 320px);
  height: var(--image-size, 320px);
  object-fit: contain;
  border-radius: 12px;
  background: rgba(0,0,0,0.05);
  transition: transform 220ms ease;
}
.image:hover { transform: scale(1.03); }
.description {
  margin: 0;
  opacity: 0.9;
  /* Clamp to keep content height stable */
  display: -webkit-box;
  line-clamp: 6;
  -webkit-line-clamp: 6;
  -webkit-box-orient: vertical;
  overflow: hidden;
}
.actions { display: flex; align-items: center; justify-content: space-between; gap: 1rem; margin-top: 0.5rem; }
.price-big { font-size: 1.6rem; font-weight: 800; }
.product-viewer.men-theme .price-big { color: var(--men-primary); }
.product-viewer.women-theme .price-big { color: var(--women-primary); }
.product-viewer.unavail-theme .price-big { color: #374151; }
.cta-buttons { display: inline-flex; gap: 0.75rem; }
.primary-btn, .outline-btn { padding: 0.7rem 1.25rem; border-radius: 8px; font-weight: 600; cursor: pointer; border: 2px solid transparent; transition: background 160ms ease, color 160ms ease, border-color 160ms ease, box-shadow 160ms ease; }
.primary-btn { color: #fff; }
.outline-btn { background: transparent; }
.product-viewer.men-theme .primary-btn { background: var(--men-primary); }
.product-viewer.men-theme .outline-btn { color: var(--men-primary); border-color: var(--men-primary); }
.product-viewer.men-theme .outline-btn:hover { background: rgba(31,58,95,0.06); }
.product-viewer.women-theme .primary-btn { background: var(--women-primary); }
.product-viewer.women-theme .outline-btn { color: var(--women-primary); border-color: var(--women-primary); }
.product-viewer.women-theme .outline-btn:hover { background: rgba(233,30,99,0.06); }
.product-viewer.unavail-theme .primary-btn { background: #6b7280; }
.product-viewer.unavail-theme .outline-btn { color: #6b7280; border-color: #6b7280; }
.product-viewer.unavail-theme .outline-btn:hover { background: rgba(107,114,128,0.08); }
.unavailable { text-align: center; padding: 2rem 1rem; }
.category-chip { display: inline-block; margin-top: 0.5rem; background: rgba(0,0,0,0.08); padding: 0.25rem 0.5rem; border-radius: 999px; }
.error { color: #b00020; }

/* Skeleton */
.skeleton .skeleton-line {
  height: 14px;
  background: linear-gradient(90deg, rgba(0,0,0,0.08), rgba(0,0,0,0.12), rgba(0,0,0,0.08));
  background-size: 200% 100%;
  animation: shimmer 1.2s infinite;
  border-radius: 6px;
}
.skeleton .w-70 { width: 70%; }
.skeleton .w-30 { width: 30%; }
.skeleton .w-80 { width: 80%; }
.skeleton .w-90 { width: 90%; }
.skeleton .skeleton-image {
  width: var(--image-size, 320px);
  height: var(--image-size, 320px);
  border-radius: 12px;
  background: linear-gradient(90deg, rgba(0,0,0,0.08), rgba(0,0,0,0.12), rgba(0,0,0,0.08));
  background-size: 200% 100%;
  animation: shimmer 1.2s infinite;
}
@keyframes shimmer {
  0% { background-position: 200% 0; }
  100% { background-position: -200% 0; }
}

/* Transition */
.fade-enter-active, .fade-leave-active { transition: opacity 250ms ease; }
.fade-enter-from, .fade-leave-to { opacity: 0; }

/* Card shadows per category */
.product-card.men-design { box-shadow: 0 10px 28px rgba(107,112,92,0.18); }
.product-card.women-design { box-shadow: 0 10px 28px rgba(154,140,152,0.18); }
.product-card.unavailable-design { box-shadow: 0 8px 24px rgba(0,0,0,0.08); }

/* Themed controls (buttons reflect category) */
.product-viewer.men-theme .prev-btn, .product-viewer.men-theme .next-btn { background: var(--men-primary); }
.product-viewer.men-theme .prev-btn:hover, .product-viewer.men-theme .next-btn:hover { background: #5e6452; }
.product-viewer.women-theme .prev-btn, .product-viewer.women-theme .next-btn { background: var(--women-primary); }
.product-viewer.women-theme .prev-btn:hover, .product-viewer.women-theme .next-btn:hover { background: #8b7f8e; }
.product-viewer.unavail-theme .prev-btn, .product-viewer.unavail-theme .next-btn { background: #6b7280; }
.product-viewer.unavail-theme .prev-btn:hover, .product-viewer.unavail-theme .next-btn:hover { background: #5b616e; }

@media (max-width: 640px) {
  .product-card { min-height: var(--card-height-mobile, 620px); }
  .content { grid-template-columns: 1fr; }
  .image { width: 100%; height: 300px; }
}
</style>
