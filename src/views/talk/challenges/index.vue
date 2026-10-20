<template>
<div class="module-wrap">
  <div class="module-head">
    <v-optionsbar title="挑战">
      <template v-slot:extraright>
        <v-space>
          <CateList />
          <Detail :data="{ coding }" :render="init" :auth="auth.checked('add')" />
        </v-space>
      </template>
    </v-optionsbar>
  </div>
  <div class="module-content plr15">
    <table class="table-striped table-hover col-left-1">
      <tr class="th">
        <td class="col-md-5">名称</td>
        <td class="col-md-2">勋章</td>
        <td class="col-md-2">开始时间</td>
        <td class="col-md-1">状态</td>
        <td class="col-md-2">操作</td>
      </tr>
      <tr v-for="(item, index) in dataList.list" :key="index" :index="index">
        <td>
          {{item.name}}
        </td>
        <td>
          {{item.medal_name}}
        </td>
        <td>{{item.start_time}}</td>
        <td>
          <v-switch :data="{ item, field: 'status', coding: coding.challenges }" :auth="auth.checked('edit')" />
        </td>
        <td>
          <v-space class="relative">
            <span>
              <Detail action="edit" :data="{id: item.id, coding}" :render="init" :auth="auth.checked('edit')" />
            </span>
            <span>
              <v-confirm name="删除" :data="{id: item.id, coding}" api="delete" :render="init" operating="delete" :auth="auth.checked('del')"></v-confirm>
            </span>
          </v-space>
        </td>
      </tr>
    </table>
    <v-nodata :data="dataList.list" />
    <v-buttongroup :checkedList="checkedList" :data="{id: checkedList, coding }" :pagination="{total: 10, page: 10, pagesize: 10}" :sorceData="dataList.list" :render="init" v-if="dataList.list && dataList.list.length > 0" :auth="auth" />
  </div>
</div>
</template>

<script setup lang="ts">
import {
  getCurrentInstance,
  onMounted,
  computed,
  ref,
  useStore,
  codings
} from '@/utils'
import CateList from './components/cate.vue'
import Detail from './components/detail.vue'
    const {
      proxy
    }: any = getCurrentInstance();
    const store = useStore();
    const dataList = computed(() => store.getters['basic/partner']);
    const coding: any = codings.user.schedule;
    const checkedList: any = ref([])
    const auth: any = proxy.$auth.init('partner')

    function init() {
      store.dispatch('basic/Fetch', {
        state: 'partner',
        data: {
          coding: coding.challenges,
          page: 1,
          pagesize: 150
        }
      })
    }

    onMounted(() => {
      init()
    })
</script>
