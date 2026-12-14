<template>
<v-button v-model:show="isShow" :disabled="true">
  每日一签
</v-button>
<v-drawer ref="drawer" v-model:show="isShow" :action="action" title="每日一签" :style="{width: '650'}" :hasfooter="false">
  <template v-slot:extra>
    <Detail action="add" :data="{coding}" :render="init" />
  </template>  
  <template v-slot:content v-if="isShow">
    <ul class="form-wrap-box">
      <li class="li mb15" v-for="(item, i) in dataList" :key="i">
        <span class="label">
          {{item.content}}
          <Detail :data="{id: item.id, coding}" :render="init" action="edit" />
        </span>
        <v-switch :data="{ item, field: 'status', coding: coding.daily_sign}" @toggle="getValue" className="right" :auth="true" />
      </li>
    </ul>
  </template>
</v-drawer>
</template>

<script setup lang="ts">
import {
    codings,
  defineProps,
  ref,
  useStore,
  watch,
} from '@/utils'

import Detail from './detail.vue'
  const props: any = defineProps({
  })
    const store = useStore()
    const coding = codings.user.schedule
    const isShow: any = ref(false)
    const dataList: any = ref([])

    // 监听
    watch([isShow], async (newValues, prevValues) => {
      if (isShow.value) {
        init()
      }
    })

    function init(param: any = {}) {
      store.dispatch('common/Fetch', {
        data: {
          coding: coding.daily_sign
        } ,
      }).then(res => {
        dataList.value = res.result || []
      })
    }
</script>
