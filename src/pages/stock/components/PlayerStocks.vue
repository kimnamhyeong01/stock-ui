<script setup>
import { ref, reactive, onMounted } from 'vue'
import apiCall, { Response } from '@/scripts/api-call'
import { usePlayer } from '@/scripts/store-player'

/* =========================
   1. 상태(state)
========================= */
const stockId = ref('')
const stockQuantity = ref('')
const playerMoney = ref('')

const table = reactive({
  headers: [
    { label: '주식ID', value: 'stockId' },
    { label: '주식명', value: 'stockName' },
    { label: '주식가격', value: 'stockPrice' },
    { label: '보유수량', value: 'quantity' },
  ],
  items: [],
}) 

const player = usePlayer() 

/* =========================
   2. 플레이어 정보 조회
========================= */
const getPlayerInfo = async () => {
  if (!player.playerId) return

  const response = await apiCall.get(
    `/api/players/${player.playerId}`,
    null,
    null
  )

  if (response.result !== Response.SUCCESS) {
    playerMoney.value = ''
    table.items = []
    return
  }

  const body = response.body || {}
  playerMoney.value = body.playerMoney ?? 0
  table.items = Array.isArray(body.stocks) ? body.stocks : []
}

/* =========================
   3. 주식 구매
========================= */
const buyPlayerStock = async () => {
  if (!stockId.value || !stockQuantity.value) return

  const response = await apiCall.post(
    '/api/players/buy',
    null,
    {
      stockId: Number(stockId.value),
      stockQuantity: Number(stockQuantity.value),
    }
  )

  if (response.result !== Response.SUCCESS) return

  stockId.value = ''
  stockQuantity.value = ''
  await getPlayerInfo()
}

/* =========================
   4. 주식 판매
========================= */
const sellPlayerStock = async () => {
  if (!stockId.value || !stockQuantity.value) return

  const response = await apiCall.post(
    '/api/players/sell',
    null,
    {
      playerId: player.playerId,
      stockId: Number(stockId.value),
      stockQuantity: Number(stockQuantity.value),
    }
  )

  if (response.result !== Response.SUCCESS) return

  stockId.value = ''
  stockQuantity.value = ''
  await getPlayerInfo()
}

/* =========================
   주식 선택 (테이블 클릭)
========================= */
const selectStock = (item) => {
  if (!item || !item.stockId) return
  stockId.value = String(item.stockId)
}

/* =========================
   5. 라이프사이클
========================= */
onMounted(getPlayerInfo) 
</script>

<template>
  <!-- 제목 -->
  <div class="row mt-2">
    <span class="fs-4">
      <i class="bi bi-person m-2"></i>{{ player.playerId }} 플레이어
    </span>
  </div>

  <!-- 갱신 버튼 -->
  <div class="row border-bottom">
    <div class="col d-flex justify-content-end">
      <button class="btn btn-sm btn-primary m-1" @click="getPlayerInfo">
        <i class="bi bi-arrow-counterclockwise me-2"></i>갱신
      </button>
    </div>
  </div>

  <!-- 플레이어 정보 -->
  <div class="row">
    <div class="col">
      <InlineInput
        class="m-2"
        label="플레이어ID"
        v-model="player.playerId"
        :disabled="true"
      />
      <InlineInput
        class="m-2"
        label="보유금액"
        v-model="playerMoney"
        :disabled="true"
      />
    </div>
  </div>

  <!-- 보유 주식 목록 -->
  <div class="row g-2 align-items-center m-2 mt-0">
    <div class="col-2 d-flex justify-content-end">
      <label class="col-form-label form-control-sm p-1">
        보유주식목록
      </label>
    </div>
    <div class="col">
      <ItemsTable
        :headers="table.headers"
        :items="table.items"
        :nosetting="true"
      />
    </div>
  </div>

  <!-- 주식 거래 -->
  <div class="row g-2 align-items-center m-2 mt-0">
    <div class="col-2 d-flex justify-content-end">
      <label class="col-form-label form-control-sm p-1">
        주식거래
      </label>
    </div>

    <div class="col">
      <InlineInput v-model="stockId" placeholder="주식ID" />
    </div>

    <div class="col">
      <InlineInput v-model="stockQuantity" placeholder="주식수량" />
    </div>

    <div class="col d-flex justify-content-start">
      <button
        class="btn btn-sm btn-outline-primary me-2"
        @click="buyPlayerStock"
      >
        주식 구매
      </button>
      <button
        class="btn btn-sm btn-outline-primary"
        @click="sellPlayerStock"
      >
        주식 판매
      </button>
    </div>
  </div>
</template>
