<template>
<div>
  <table class="table-striped table-hover col-left-1">
    <tr class="th">
      <td class="col-md-9">名称</td>
      <td class="col-md-1">状态</td>
      <td class="col-md-2">操作</td>
    </tr>
    <tr v-for="(item, index) in dataList" :key="index" :index="index">
      <td>
        {{item.name}}
      </td>
      <td>
        <v-switch :data="{ item, field: 'status', coding: data.coding.cate }" :auth="true" />
      </td>
      <td>
        <List :data="{ ...item, fid: item.id, coding: data.coding }" />
        <!-- <Detail action="edit" :data="{ id: item.id, coding: data.coding }" :render="render" /> -->
      </td>

    </tr>
  </table>
</div>
</template>

<script setup lang="ts">
import {
  defineProps,
} from '@/utils'
import List from '../list/index.vue'
  const props: any = defineProps({
    dataList: {
      type: Object,
      default: () => {
        return {}
      }
    },
    data: {
      type: Object,
      default: () => {
        return {}
      }
    },
    type: {
      type: String,
      default: 0
    },
    render: {
      type: Function,
      default: () => {
        return
      }
    }
  })
</script>
