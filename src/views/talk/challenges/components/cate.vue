<template>
<v-button v-model:show="isShow" :disabled="auth">
  挑战种类
</v-button>
<v-drawer ref="drawer" v-model:show="isShow" :action="action" title="挑战种类" :data="data" :style="{width: '650'}" :submit="submit">
  <template v-slot:extra>
    <Detail :data="{coding: coding}" :render="init" />
  </template>
  <template v-slot:content v-if="isShow">
  <div class="module-content plr15">
    <table class="table-striped table-hover col-left-1">
      <tr class="th">
        <td class="col-md-8">名称</td>
        <td class="col-md-1">状态</td>
        <td class="col-md-2">操作</td>
      </tr>
      <template v-for="(item, index) in dataList" :key="index">
        <tr>
          <td>
            {{item.name}}
          </td>
          <td>
            <v-switch :data="{ item, field: 'status', coding: coding }" :auth="true" />
          </td>
          <td>
            <Detail action="edit" :data="{id: item.id, coding: coding }" :render="init" :auth="true" />
          </td>
        </tr>
      </template>
    </table>
      <!-- <div class="mb15 p15" v-for="(item, index) in dataList" :key="index" style="background: var(--card-background); border-radius: 4px;">
        <div class="mb15">
          {{item.name}}
          <span class="right">
            <Detail action="edit" :data="{id: item.id, coding: coding }" :render="init" :auth="true" />
          </span>
        </div>
      </div> -->
    <v-nodata :data="dataList" />
  </div>
  </template>
</v-drawer>
</template>

<script setup lang="ts">
import {
    codings,
  getCurrentInstance,
  onMounted,
  watch,
  ref,
  useStore
} from '@/utils'
import Detail from './cateDetail.vue'
    const {
      proxy
    }: any = getCurrentInstance();
    const store = useStore();
    const isShow: any = ref(false)
    const dataList: any = ref([]);
    const coding: any = codings.user.schedule.challenges_cate;
    const checkedList: any = ref([])

    // 监听
    watch([isShow], async (newValues, prevValues) => {
      if (isShow.value) {
        init()
      }
    })

    function init() {
      store.dispatch('common/Fetch', {
        data: {
          coding
        }
      }).then(res => {
        dataList.value = res.result || []
      })
    }
</script>
