<script setup>
import { ref } from 'vue'
import { useRouter } from 'vue-router'

import apiCall, { Response } from '@/scripts/api-call'
import { storePlayer } from '@/scripts/store-player'
import { notifyInfo } from '@/scripts/store-popups'

/* =========================
   상태 변수
========================= */
const playerId = ref('')
const playerPassword = ref('')
const isNewPlayer = ref(false)

/* =========================
   라우터
========================= */
const router = useRouter()

/* =========================
   로그인
========================= */
const login = async () => {
  const response = await apiCall.post(
    '/api/players/login',
    null,
    {
      playerId: playerId.value,
      playerPassword: playerPassword.value
    }
  )

  if (response.result === Response.SUCCESS) {
    storePlayer(response.body)
    isNewPlayer.value = false
    await router.push('/stock')
  } else {
    notifyInfo('로그인에 실패했습니다. 회원가입을 진행해주세요.')
    isNewPlayer.value = true
  }
}

/* =========================
   회원가입
========================= */
const signup = async () => {
  const response = await apiCall.post(
    '/api/players',
    null,
    {
      playerId: playerId.value,
      playerPassword: playerPassword.value
    }
  )

  if (response.result === Response.SUCCESS) {
    isNewPlayer.value = false
    await login() // ✅ 자동 로그인
  } else {
    notifyInfo(response.message || '회원가입에 실패했습니다.')
  }
}
</script>

<template>
  <div class="container-sm mt-3 border border-2 p-1" style="max-width: 600px">
    <div class="bss-background p-1">

      <!-- 타이틀 -->
      <div class="mt-3 d-flex justify-content-center" style="height: 230px;">
        <span class="text-center text-danger fs-1 fw-bold mt-4">
          SKALA STOCK Market
        </span>
      </div>

      <!-- 입력 영역 -->
      <div class="row bg-info-subtle p-2 m-1" style="opacity: 95%;">
        <div class="col">
          <InlineInput
            label="플레이어ID"
            class="mb-1"
            type="text"
            placeholder="플레이어ID"
            v-model="playerId"
          />

          <InlineInput
            label="비밀번호"
            class="mb-1"
            type="password"
            placeholder="비밀번호"
            v-model="playerPassword"
          />
        </div>

        <!-- 버튼 영역 -->
        <div class="d-flex justify-content-end gap-2">
          <button
            v-if="isNewPlayer"
            class="btn btn-primary btn-sm"
            @click="signup"
          >
            회원가입
          </button>

          <button
            v-else
            class="btn btn-primary btn-sm"
            @click="login"
          >
            로그인
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.bss-background {
  width: 590px;
  height: 380px;
  background-image: url('/logo.png');
  background-size: cover;
  background-position: center;
  background-repeat: no-repeat;
}
</style>
