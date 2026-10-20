<template>
<div>
  <table class="table-striped table-hover col-left-3">
    <tr class="th">
      <td class="col-md-1">用户</td>
      <td class="col-md-1">名称</td>
      <td class="col-md-5">描述</td>
      <td class="col-md-1">状态</td>
      <td class="col-md-2">完成状况</td>
      <td class="col-md-2">操作</td>
    </tr>
    <tr v-for="(item, index) in dataList" :key="index" :index="index">
      <td>
        {{item.nickname}}
      </td>
      <td>
        {{item.name}}
      </td>
      <td>
        {{item.description}}
      </td>
      <td>
        <v-switch :data="{ item, field: 'status', coding: data.coding.cate }" :auth="true" />
      </td>
      <td>
        {{item.complete === '0' ? '已完成' : '进行中' }}        
      </td>
      <td>
        <Detail action="edit" :data="{ id: item.id, coding: data.coding }" :render="render" />
      </td>
    </tr>
  </table>
</div>
</template>

<script setup lang="ts">
import {
  defineProps,
} from '@/utils'
import Detail from '../list/detail.vue'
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
