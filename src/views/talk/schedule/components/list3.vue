<template>
<v-button v-model:show="isShow" :disabled="true">
  日程({{data.num || 0}})
</v-button>
<v-drawer ref="drawer" v-model:show="isShow" :action="action" :title="`日程`" :style="{width: '650'}" :hasfooter="false">
  <template v-slot:extra>
    <Detail :data="data" :render="init" />
  </template>
  <template v-slot:content v-if="isShow">
    <div style="height: 461px">
      <table class="table-striped table-hover col-left-1">
        <tr class="th">
          <td class="col-md-8">名称</td>
          <td class="col-md-2">状态</td>
          <td class="col-md-2">操作</td>
        </tr>
        <tr v-for="(item, index) in dataList.list" :key="index">
          <td>
            {{item.name}}
          </td>
          <td>
            <v-switch :data="{ item, field: 'status', coding: data.coding.cate }" :auth="true" />
          </td>
          <td>
            <!-- <Detail action="edit" :data="{id: item.id, ...data}" :render="init" /> -->
            <Detail action="edit" :data="{ id: item.id, coding: data.coding }" :render="init" />
          </td>
        </tr>
      </table>
      <v-nodata :data="dataList" />
    </div>
  </template>
</v-drawer>
</template>

<script setup lang="ts">
import {
  defineProps,
  ref,
  useStore,
  watch,
} from '@/utils'
import Detail from "./detail.vue"


  const props: any = defineProps({
    data: {
      type: Object,
      default: () => {
        return {}
      }
    }
  })
    const store = useStore()
    const isShow: any = ref(false)
    const dataList: any = ref([])

    // 监听
    watch([isShow], async (newValues, prevValues) => {
      console.log("uuuuuuuuuuuuuu");
      
      if (isShow.value) {
        dataList.value = []
        init()
      }
    })

    function init(param: any = {}) {
      console.log("ccccccccccc");
      
      store.dispatch('common/Fetch', {
        data: {
          coding: props.data.coding.cate,
          kind: props.data.fid,
          page: 1,
          pagesize: 100
        }
      }).then(res => {
        dataList.value = res.result
      })
    }
</script>
