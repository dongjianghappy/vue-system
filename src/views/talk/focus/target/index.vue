<template>
<v-button v-model:show="isShow" :disabled="true">
  目标设置
</v-button>
<v-drawer ref="drawer" v-model:show="isShow" :action="action" title="目标设置管理" :style="{width: '650'}" :hasfooter="false">
  <template v-slot:extra>
    <AddTarget action="add" :data="{coding}" :render="init" />
  </template>  
  <template v-slot:content v-if="isShow">
    <v-collapse :title="item.name" v-for="(item, index) in dataList" :key="index">
      <template v-slot:extra>
        <AddKind action="edit" :data="{id: item.id, coding: coding.kind}" v-if="item.id !='0'" :render="init" />
      </template>
      <ul class="form-wrap-box" style="padding-left: 50px;">
        <li class="li mb15" v-for="(item, i) in item.list" :key="i">
          <span class="label">
            {{item.name}}
            <AddTarget :data="{id: item.id, coding}" :render="init" action="edit" />
          </span>
          <v-switch :data="{ item, field: 'status', coding: coding.config}" @toggle="getValue" className="right" :auth="true" />
        </li>
      </ul>
    </v-collapse>
    <!-- <ul class="form-wrap-box">
      <li class="li mb15" v-for="(item, i) in dataList" :key="i">
        <span class="label">
          {{item.name}}
          {{item.value}}
          {{item.unit}}
          <AddTarget :data="{id: item.id, coding}" :render="init" action="edit" />
        </span>
        <v-switch :data="{ item, field: 'status', coding: coding.target}" @toggle="getValue" className="right" :auth="true" />
      </li>
    </ul> -->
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

import AddTarget from './addTarget.vue'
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
        api: 'getScheduleTarget',
      }).then(res => {
        console.log("ccccccccccccc");
        
        dataList.value = res.result || []
      })
    }
</script>
