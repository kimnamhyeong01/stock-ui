<script setup lang="ts">
import { ref, reactive, watch, onMounted } from 'vue'
import apiCall, { Response } from '@/scripts/api-call'

// ===============================
// 상태(state)
// ===============================
const stockName = ref('')
const stockPrice = ref<number | null>(null)

const table = reactive({
  headers: [
    { label: '주식ID', value: 'id' },
    { label: '주식명', value: 'stockName' },
    { label: '주식가격', value: 'stockPrice' },
  ],
  items: [] as any[],
})

const page = reactive({
  total: 0,
  current: 1,
  count: 10,
})

const COUNT_ALL = 10000

// ===============================
// 주식 목록 조회
// ===============================
const getStockList = async () => {
  const response = await apiCall.get(
    '/api/stocks/list',
    null,
    {
      current: 1,
      count: COUNT_ALL,
    }
  )

  if (response.result !== Response.SUCCESS) {
    console.error('GET STOCK LIST FAIL', response)
    return
  }

  const body = response.body || {}
  const items =
    body.list ??
    body.items ??
    body.stocks ??
    []

  const safeItems = Array.isArray(items) ? items : []

  page.total =
    typeof body.total === 'number'
      ? body.total
      : typeof body.totalCount === 'number'
        ? body.totalCount
        : safeItems.length

  // 프론트 페이징
  const start = (page.current - 1) * page.count
  const end = start + page.count
  table.items = safeItems.slice(start, end)
}

// ===============================
// 주식 추가
// ===============================
const addStock = async () => {
  if (!stockName.value.trim()) return
  if (stockPrice.value === null) return

  const response = await apiCall.post(
    '/api/stocks',
    null,
    {
      stockName: stockName.value.trim(),
      stockPrice: Number(stockPrice.value),
    }
  )

  if (response.result !== Response.SUCCESS) return

  stockName.value = ''
  stockPrice.value = null

  page.current = 1
  await getStockList()
}

// ===============================
// 갱신 버튼
// ===============================
const refreshStockList = async () => {
  await getStockList()
}

// ===============================
// 페이지 이동
// ===============================
const movePage = (pageNum: number) => {
  page.current = pageNum
}

// ===============================
// 반응형 감시 (실습 슬라이드 3)
// ===============================
watch(() => page.current, getStockList)

watch(() => page.count, () => {
  page.current = 1
  getStockList()
})

// ===============================
// 최초 로딩
// ===============================
onMounted(getStockList)
</script>

<template>
  <div class="container">
    <h2 class="mb-3">📈 SKALA STOCK Market</h2>

    <!-- 갱신 버튼 -->
    <div class="mb-2 text-end">
      <button class="btn btn-sm btn-outline-primary" @click="refreshStockList">
        🔄 갱신
      </button>
    </div>

    <!-- 주식 목록 -->
    <table class="table table-bordered">
      <thead>
        <tr>
          <th v-for="h in table.headers" :key="h.value">
            {{ h.label }}
          </th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="stock in table.items" :key="stock.id">
          <td>{{ stock.id }}</td>
          <td>{{ stock.stockName }}</td>
          <td>{{ stock.stockPrice }}</td>
        </tr>
        <tr v-if="table.items.length === 0">
          <td colspan="3" class="text-center text-muted">
            데이터 없음
          </td>
        </tr>
      </tbody>
    </table>

    <!-- 페이지네이션 -->
    <div class="mt-2">
      <button
        v-for="p in Math.ceil(page.total / page.count)"
        :key="p"
        class="btn btn-sm me-1"
        :class="p === page.current ? 'btn-primary' : 'btn-outline-primary'"
        @click="movePage(p)"
      >
        {{ p }}
      </button>
    </div>

    <!-- 주식 추가 -->
    <div class="mt-4">
      <h4>➕ 주식 추가</h4>
      <input
        v-model="stockName"
        class="form-control mb-2"
        placeholder="주식명"
      />
      <input
        v-model.number="stockPrice"
        class="form-control mb-2"
        type="number"
        placeholder="주식가격"
      />
      <button class="btn btn-success" @click="addStock">
        주식 추가
      </button>
    </div>
  </div>
</template>
