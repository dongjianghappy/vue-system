<template>
<table class="table-striped table-hover col-left-12">
  <tr class="th">
    <td class="col-md-2">用户</td>
    <td class="col-md-8">打卡内容</td>
    <td class="col-md-2">打卡时间</td>
  </tr>
  <tr class="tr-list" v-for="(item, index) in data.list" :key="index">
    <td>
      {{item.nickname}}
    </td>
    <td>
      {{item.content}}
    </td>
    <td>{{item.times}}</td>
  </tr>
</table>
<v-buttongroup :checkedList="checkedList" :disabled="false" :data="{coding: 'U0700055' }" :pagination="{total: data.total, pages: data.pages, page: data.page ||  1, pagesize: data.pagesize}" :sorceData="data" :render="render" :auth="auth" />
</template>

<script setup lang="ts">
import {
  defineProps,
  getCurrentInstance,
  useStore,
  useRoute,
  useRouter,
  ref,
  computed
} from '@/utils'

  const props: any = defineProps({
    data: {
      type: Object,
      default: () => {
        return {}
      }
    },
    auth: {
      type: Object,
      default: () => {
        return {}
      }
    },
    render: {
      type: Function,
      default: () => {
        return 'Default function'
      }
    },
  })
    const {
      proxy
    }: any = getCurrentInstance();
    
</script>
