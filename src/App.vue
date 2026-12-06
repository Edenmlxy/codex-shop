<script setup>
import { computed, ref } from 'vue'

const filters = [
  { id: 'all', label: '全部' },
  { id: 'hot', label: '热菜' },
  { id: 'main', label: '主食' },
  { id: 'soup', label: '汤品' },
]

const dishes = [
  {
    "category": "hot",
    "image": "https://images.unsplash.com/photo-1603133872878-684f208fb84b?auto=format&fit=crop&w=760&q=80",
    "alt": "炒饭与配菜的示意图",
    "name": "葱香小炒鸡",
    "price": 48,
    "description": "鸡腿肉与大葱、青椒同炒，咸鲜微辣。"
  },
  {
    "category": "main",
    "image": "https://images.unsplash.com/photo-1512058564366-18510be2db19?auto=format&fit=crop&w=760&q=80",
    "alt": "炒饭示意图",
    "name": "灶里蛋炒饭",
    "price": 26,
    "description": "鸡蛋裹住米粒，最后撒一把葱花。"
  },
  {
    "category": "soup",
    "image": "https://images.unsplash.com/photo-1547592166-23ac45744acd?auto=format&fit=crop&w=760&q=80",
    "alt": "热汤示意图",
    "name": "时蔬豆腐汤",
    "price": 28,
    "description": "嫩豆腐与当季青菜，汤清味鲜。"
  }
]

const activeFilter = ref('all')
const visibleDishes = computed(() =>
  activeFilter.value === 'all'
    ? dishes
    : dishes.filter(dish => dish.category === activeFilter.value),
)
</script>

<template>
<header><div class="wrap"><a class="brand" href="#">灶里<small>家常菜馆</small></a><nav aria-label="主导航"><a href="#menu">本店菜单</a><a href="#visit">到店信息</a></nav></div></header>
<main><div class="hero"><div class="wrap"><p class="eyebrow">灶里 · 家常菜馆</p><h1>家常菜，<br>趁热吃。</h1><p>一盘现炒的菜，一碗热腾腾的米饭。下班随便吃点，周末约上一桌，都合适。</p><a class="cta" href="#menu">浏览菜单</a></div></div>
<section id="menu"><div class="wrap"><div class="section-head"><div><h2>本店菜单</h2><p>葱香小炒鸡咸鲜微辣，蛋炒饭粒粒分明，再配一碗清鲜的时蔬豆腐汤。一个人来可以点份炒饭，几个人聚餐就添几道热菜，围桌趁热吃。</p></div></div><div class="filters" role="group" aria-label="按菜品分类筛选">
        <button
          v-for="filter in filters"
          :key="filter.id"
          type="button"
          :aria-pressed="activeFilter === filter.id"
          @click="activeFilter = filter.id"
        >
          {{ filter.label }}
        </button>
      </div>
      <div class="grid">
        <article v-for="dish in visibleDishes" :key="dish.name" class="card">
          <img :src="dish.image" :alt="dish.alt">
          <div class="body">
            <div class="dish-title">
              <h3>{{ dish.name }}</h3>
              <strong>¥{{ dish.price }}</strong>
            </div>
            <p>{{ dish.description }}</p>
          </div>
        </article>
      </div>
    </div>
  </section>
<section id="visit" class="visit"><div class="wrap"><div><h2>到店吃饭</h2><p>午餐和晚餐时段开放。菜单与门店信息均为演示内容。</p></div><dl><dt>营业时间</dt><dd>每日 11:00–14:00、17:00–21:30</dd><dt>门店地址</dt><dd>青禾路 18 号（示例地址）</dd></dl></div></section></main><footer><div class="wrap">灶里家常菜馆 · 示例餐馆</div></footer>
</template>
