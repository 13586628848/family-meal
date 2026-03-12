<script setup>
import { ref, computed, onMounted, watch } from 'vue'
import { dishes } from './data.js'

// 状态
const currentPage = ref('order')
const currentCategory = ref('all')
const searchQuery = ref('')
const todayMenu = ref([])
const shoppingItems = ref({})
const showRecipes = ref(false)
const servingSize = ref(2) // 几个人吃
const showToast = ref('') // 提示信息
const favorites = ref([]) // 收藏

// 分类体系
const categories = [
  { id: 'meat-red', name: '🥩 红肉', parent: 'meat' },
  { id: 'meat-white', name: '🍗 禽类', parent: 'meat' },
  { id: 'sea-fish', name: '🐟 鱼类', parent: 'seafood' },
  { id: 'sea-shrimp', name: '🦐 虾蟹', parent: 'seafood' },
  { id: 'veg-leaf', name: '🥬 叶菜', parent: 'vegetable' },
  { id: 'veg-root', name: '🥔 根茎', parent: 'vegetable' },
  { id: 'veg-mush', name: '🍄 菌菇', parent: 'vegetable' },
  { id: 'soup', name: '🍲 汤类', parent: 'soup' },
  { id: 'staple', name: '🍚 主食', parent: 'staple' },
  { id: 'cold', name: '🥗 凉菜', parent: 'cold' },
]

const categoryIcons = {
  'meat-red': '🥩', 'meat-white': '🍗', 'sea-fish': '🐟', 'sea-shrimp': '🦐',
  'veg-leaf': '🥬', 'veg-root': '🥔', 'veg-mush': '🍄', 'soup': '🍲',
  'staple': '🍚', 'cold': '🥗', 'meat': '🥩', 'seafood': '🦐', 'vegetable': '🥬',
}

// 常用菜品（根据点菜次数排序）
const frequentDishes = computed(() => {
  const counts = {}
  todayMenu.value.forEach(d => {
    counts[d.id] = (counts[d.id] || 0) + 1
  })
  return Object.entries(counts).sort((a, b) => b[1] - a[1]).slice(0, 5).map(([id]) => dishes.find(d => d.id == id)).filter(Boolean)
})

// 加载保存的数据
onMounted(() => {
  const today = new Date().toDateString()
  const savedDate = localStorage.getItem('familyMeal_date')
  
  if (savedDate !== today) {
    shoppingItems.value = {}
    localStorage.setItem('familyMeal_date', today)
  }
  
  const savedMenu = localStorage.getItem('familyMeal_todayMenu')
  if (savedMenu) todayMenu.value = JSON.parse(savedMenu)
  
  const savedShopping = localStorage.getItem('familyMeal_shoppingItems')
  if (savedShopping) shoppingItems.value = JSON.parse(savedShopping)
  
  const savedFavorites = localStorage.getItem('familyMeal_favorites')
  if (savedFavorites) favorites.value = JSON.parse(savedFavorites)
})

// 保存
watch(todayMenu, () => localStorage.setItem('familyMeal_todayMenu', JSON.stringify(todayMenu.value)), { deep: true })
watch(shoppingItems, () => localStorage.setItem('familyMeal_shoppingItems', JSON.stringify(shoppingItems.value)), { deep: true })
watch(favorites, () => localStorage.setItem('familyMeal_favorites', JSON.stringify(favorites.value)), { deep: true })

// 计算属性
const filteredDishes = computed(() => {
  let result = dishes
  if (currentCategory.value !== 'all') {
    result = result.filter(d => d.subCategory === currentCategory.value || d.category === currentCategory.value)
  }
  if (searchQuery.value) {
    result = result.filter(d => d.name.includes(searchQuery.value))
  }
  return result
})

// 今日菜单菜谱
const todayMenuRecipes = computed(() => {
  return todayMenu.value.map(menuItem => dishes.find(d => d.id === menuItem.id) || menuItem).filter(d => d && d.steps)
})

// 采购清单 - 按类别分组
const shoppingListGrouped = computed(() => {
  const list = {}
  todayMenu.value.forEach(dish => {
    const dishData = dishes.find(d => d.id === dish.id)
    if (dishData && dishData.ingredients) {
      const ingredients = dishData.ingredients.split(',').map(i => i.trim())
      ingredients.forEach(ing => {
        // 提取类别
        let category = '其他'
        if (ing.includes('肉') || ing.includes('鸡') || ing.includes('鸭')) category = '肉类'
        else if (ing.includes('鱼') || ing.includes('虾') || ing.includes('蟹')) category = '海鲜'
        else if (ing.includes('菜') || ing.includes('青') || ing.includes('椒')) category = '蔬菜'
        else if (ing.includes('豆腐') || ing.includes('豆芽')) category = '豆制品'
        else if (ing.includes('盐') || ing.includes('酱') || ing.includes('油')) category = '调料'
        
        if (!list[category]) list[category] = []
        const existing = list[category].find(x => x.name === ing)
        if (existing) existing.count++
        else list[category].push({ name: ing, count: 1 })
      })
    }
  })
  return Object.entries(list).map(([cat, items]) => ({ category: cat, items }))
})

// 方法
function showMessage(msg) {
  showToast.value = msg
  setTimeout(() => showToast.value = '', 2000)
}

function addToMenu(dish) {
  if (!todayMenu.value.find(d => d.id === dish.id)) {
    todayMenu.value.push(dish)
    showMessage(`✅ 已添加：${dish.name}`)
  } else {
    showMessage('⚠️ 已经点过了')
  }
}

function removeFromMenu(dishId) {
  const dish = todayMenu.value.find(d => d.id === dishId)
  todayMenu.value = todayMenu.value.filter(d => d.id !== dishId)
  if (dish) showMessage(`❌ 已移除：${dish.name}`)
}

function toggleFavorite(dish) {
  const idx = favorites.value.findIndex(f => f.id === dish.id)
  if (idx >= 0) {
    favorites.value.splice(idx, 1)
    showMessage('⭐ 已取消收藏')
  } else {
    favorites.value.push(dish)
    showMessage('⭐ 已收藏')
  }
}

function isFavorite(dishId) {
  return favorites.value.some(f => f.id === dishId)
}

function toggleBought(item) {
  shoppingItems.value[item.name] = !shoppingItems.value[item.name]
}

function clearMenu() {
  if (confirm('确定清空今日菜单吗？')) {
    todayMenu.value = []
    shoppingItems.value = {}
  }
}

function copyShoppingList() {
  if (shoppingListGrouped.value.length === 0) {
    showMessage('还没有点菜呢！')
    return
  }
  let text = '🛒 采购清单 (' + servingSize.value + '人份)：\n\n'
  shoppingListGrouped.value.forEach(group => {
    text += '📦 ' + group.category + ':\n'
    group.items.forEach(item => {
      if (!shoppingItems.value[item.name]) {
        text += `  ☐ ${item.name} ×${item.count}\n`
      }
    })
    text += '\n'
  })
  
  // 兼容的复制方式
  const textarea = document.createElement('textarea')
  textarea.value = text
  textarea.style.position = 'fixed'
  textarea.style.opacity = '0'
  document.body.appendChild(textarea)
  textarea.select()
  try {
    document.execCommand('copy')
    showMessage('✅ 已复制到剪贴板！')
  } catch (e) {
    showMessage('❌ 请长按采购清单手动复制')
  }
  document.body.removeChild(textarea)
}

function selectCategory(catId) {
  currentCategory.value = catId
}

// 计算烹饪时间
function getCookTime(steps) {
  if (!steps) return '20分钟'
  const lines = steps.split('\n').length
  return Math.max(20, lines * 10) + '分钟'
}

// 计算分量
function getScaledAmount(ingredient) {
  // 简单缩放逻辑
  const match = ingredient.match(/(\d+)(g|ml|个)/)
  if (match) {
    const num = parseInt(match[1]) * servingSize.value / 2
    return ingredient.replace(match[1], num) + ' (2人份基础)'
  }
  return ingredient
}
</script>

<template>
  <div class="h-screen flex flex-col bg-gray-50">
    <!-- 顶部 -->
    <header class="bg-orange-500 px-4 py-3 flex-shrink-0">
      <div class="flex items-center gap-3">
        <h1 class="text-white font-bold text-lg">🍽️ 点菜</h1>
        <div class="flex-1 relative">
          <input v-model="searchQuery" type="text" placeholder="🔍 搜索菜品" class="w-full px-4 py-2 rounded-full bg-white/90 text-sm" />
        </div>
      </div>
    </header>

    <!-- 分类标签 -->
    <div class="bg-white border-b flex-shrink-0 overflow-x-auto">
      <div class="flex px-2 py-2 gap-1">
        <button @click="currentCategory = 'all'" :class="['px-3 py-1.5 rounded-full text-sm whitespace-nowrap transition', currentCategory === 'all' ? 'bg-orange-500 text-white' : 'bg-gray-100 text-gray-700']">
          全部
        </button>
        <button v-for="cat in categories" :key="cat.id" @click="selectCategory(cat.id)" :class="['px-3 py-1.5 rounded-full text-sm whitespace-nowrap transition', currentCategory === cat.id ? 'bg-orange-500 text-white' : 'bg-gray-100 text-gray-700']">
          {{ cat.name }}
        </button>
      </div>
    </div>

    <!-- 主内容 -->
    <div class="flex-1 overflow-y-auto pb-28">
      
      <!-- 人数选择 -->
      <div class="px-3 pt-2 flex items-center gap-3">
        <span class="text-sm text-gray-600">👥 几人吃：</span>
        <div class="flex items-center gap-1">
          <button @click="servingSize = Math.max(1, servingSize - 1)" class="w-8 h-8 rounded-full bg-gray-200 text-lg">-</button>
          <span class="w-8 text-center font-bold text-orange-500">{{ servingSize }}</span>
          <button @click="servingSize = Math.min(10, servingSize + 1)" class="w-8 h-8 rounded-full bg-gray-200 text-lg">+</button>
        </div>
      </div>

      <!-- 常用/收藏 -->
      <div v-if="!searchQuery && favorites.length > 0" class="px-3 pt-2">
        <div class="text-sm font-bold text-gray-600 mb-2">⭐ 收藏</div>
        <div class="flex gap-2 overflow-x-auto pb-2">
          <button v-for="dish in favorites" :key="dish.id" @click="addToMenu(dish)" class="flex-shrink-0 px-3 py-2 bg-yellow-50 border border-yellow-200 rounded-full text-sm">
            {{ categoryIcons[dish.subCategory] || '🍳' }} {{ dish.name }}
          </button>
        </div>
      </div>

      <!-- 菜品列表 -->
      <div class="p-3">
        <div class="text-sm text-gray-500 mb-2">共 {{ filteredDishes.length }} 道菜</div>
        
        <div class="grid grid-cols-3 gap-2">
          <div v-for="dish in filteredDishes" :key="dish.id" class="bg-white rounded-xl overflow-hidden shadow-sm border border-gray-100 relative">
            <!-- 收藏按钮 -->
            <button @click.stop="toggleFavorite(dish)" class="absolute top-1 right-1 z-10 text-xl">
              {{ isFavorite(dish.id) ? '⭐' : '☆' }}
            </button>
            
            <div class="h-16 bg-gradient-to-br from-orange-50 to-orange-100 flex items-center justify-center text-3xl">
              {{ categoryIcons[dish.subCategory] || '🍳' }}
            </div>
            <div class="p-2">
              <div class="font-medium text-xs text-center truncate">{{ dish.name }}</div>
              <div class="text-xs text-gray-400 text-center">{{ getCookTime(dish.steps) }}</div>
              <button @click="addToMenu(dish)" class="w-full mt-1 bg-orange-500 text-white py-1 rounded-lg text-xs">点菜</button>
            </div>
          </div>
        </div>
      </div>

      <!-- 今日菜单 -->
      <div v-if="todayMenu.length > 0" class="px-3 pb-2">
        <div class="bg-orange-50 rounded-xl p-3 border border-orange-100">
          <div class="flex justify-between items-center mb-2">
            <span class="font-bold text-orange-800">今日已点 {{ todayMenu.length }} 道菜</span>
            <button @click="showRecipes = true" class="text-orange-600 text-sm">查看菜谱 →</button>
          </div>
          <div class="flex flex-wrap gap-1">
            <span v-for="dish in todayMenu" :key="dish.id" class="px-2 py-0.5 bg-orange-500 text-white rounded-full text-xs flex items-center gap-1">
              {{ dish.name }}
              <button @click="removeFromMenu(dish.id)" class="opacity-70">✕</button>
            </span>
          </div>
        </div>
      </div>
    </div>

    <!-- 底部栏 -->
    <div class="fixed bottom-0 left-0 right-0 bg-white border-t border-gray-200 flex-shrink-0">
      <div class="flex items-center justify-between px-4 py-2">
        <button @click="showRecipes = true" :disabled="todayMenu.length === 0" :class="['flex flex-col items-center', todayMenu.length > 0 ? 'text-orange-500' : 'text-gray-300']">
          <span class="text-xl">📋</span>
          <span class="text-xs">菜谱</span>
        </button>
        
        <div class="flex items-center gap-3">
          <button v-if="todayMenu.length > 0" @click="clearMenu" class="px-3 py-1.5 bg-red-100 text-red-600 rounded-full text-xs font-medium">
            🗑️ 清空
          </button>
          
          <div class="text-right">
            <div class="text-lg font-bold text-orange-500">{{ todayMenu.length }}</div>
            <div class="text-xs text-gray-400">道菜</div>
          </div>
          
          <button @click="showRecipes = true" :disabled="todayMenu.length === 0" :class="['px-6 py-2 rounded-full font-medium', todayMenu.length > 0 ? 'bg-orange-500 text-white' : 'bg-gray-300 text-gray-500']">
            查看
          </button>
        </div>
      </div>
    </div>

    <!-- 弹窗 -->
    <div v-if="showRecipes" class="fixed inset-0 bg-black/50 z-50" @click.self="showRecipes = false">
      <div class="absolute bottom-0 left-0 right-0 bg-white rounded-t-2xl max-h-[85vh] overflow-y-auto">
        <div class="sticky top-0 bg-white border-b px-4 py-3 flex justify-between items-center">
          <h2 class="font-bold text-lg">🛒 采购清单 + 菜谱</h2>
          <button @click="showRecipes = false" class="text-gray-400 text-2xl">✕</button>
        </div>

        <div class="p-4 space-y-4">
          <!-- 采购清单 - 按类别 -->
          <div v-if="shoppingListGrouped.length > 0" class="bg-green-50 rounded-xl p-4 border border-green-200">
            <div class="flex justify-between items-center mb-3">
              <h3 class="font-bold text-green-800">🛒 采购清单 ({{ servingSize }}人份) <span class="text-sm font-normal">(点击标记)</span></h3>
              <button @click="copyShoppingList" class="text-xs text-green-600 bg-white px-2 py-1 rounded">📋 复制</button>
            </div>
            <div v-for="group in shoppingListGrouped" :key="group.category" class="mb-3">
              <div class="text-sm font-bold text-green-700 mb-1">{{ group.category }}</div>
              <div class="grid grid-cols-2 gap-2">
                <div v-for="item in group.items" :key="item.name" @click="toggleBought(item)" :class="['p-2 rounded-lg text-sm cursor-pointer transition', shoppingItems[item.name] ? 'bg-green-200 text-green-700 line-through' : 'bg-white border border-green-100']">
                  {{ shoppingItems[item.name] ? '✅' : '⬜' }} {{ item.name }} ×{{ item.count }}
                </div>
              </div>
            </div>
          </div>

          <!-- 菜谱 -->
          <div v-for="dish in todayMenuRecipes" :key="dish.id" class="bg-white rounded-xl p-4 border border-gray-200">
            <div class="font-bold text-lg mb-2 flex items-center gap-2">
              <span class="text-2xl">{{ categoryIcons[dish.subCategory] || '🍳' }}</span>
              {{ dish.name }}
              <span class="text-xs bg-orange-100 text-orange-600 px-2 py-0.5 rounded-full">⏱️ {{ getCookTime(dish.steps) }}</span>
            </div>
            
            <div class="mb-3 p-2 bg-gray-50 rounded-lg">
              <div class="text-xs font-bold text-gray-500 mb-1">🥬 食材 ({{ servingSize }}人份)</div>
              <div class="text-sm text-gray-700">{{ dish.ingredients }}</div>
            </div>
            
            <div class="p-2 bg-orange-50 rounded-lg">
              <div class="text-xs font-bold text-orange-600 mb-1">👨‍🍳 做法</div>
              <div class="text-sm text-gray-700 whitespace-pre-line">{{ dish.steps }}</div>
            </div>
          </div>

          <div v-if="todayMenuRecipes.length === 0" class="text-center py-8 text-gray-400">
            还没有点菜呢
          </div>
        </div>
      </div>
    </div>

    <!-- 提示 -->
    <div v-if="showToast" class="fixed top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2 bg-black/80 text-white px-6 py-3 rounded-full text-sm z-50">
      {{ showToast }}
    </div>
  </div>
</template>

<style>
::-webkit-scrollbar { width: 0; height: 0; }
</style>
