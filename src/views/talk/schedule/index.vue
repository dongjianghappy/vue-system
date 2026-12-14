<template>
<div class="bg-white">
  <v-tabs :tabs="tabsSchedule">
    <template v-slot:extra>
      <DailySign />
      <Motivation />
      <Target />
      <Setting />
      <Detail :data="{ coding }" :render="init" />
    </template>
    <template v-slot:content1>
      <List :render="init" :data="{ coding }" :dataList="dataList" :tabsIndex='tabsIndex' />
    </template>
    <template v-slot:content2>
      <List2 :render="init" :data="{ coding }" :dataList="dataList" :tabsIndex='tabsIndex' />
    </template>
    <template v-slot:content3>
      <List3 :render="checkinList" :data="{ coding, ...detail }" :tabsIndex='tabsIndex' />
    </template>
  </v-tabs>
</div>
</template>

<script setup lang="ts">
import {
  onMounted,
  ref,
  watch,
  useRoute,
  useStore,
  codings
} from '@/utils'
import {
  tabsSchedule
} from '@/assets/const'
import List from './components/list.vue'
import List2 from './components/list2.vue'
import List3 from './checkinList.vue'
import Detail from './components/detail.vue'
import Target from './target/index.vue'
import Motivation from './motivation/index.vue'
import DailySign from './dailySign/index.vue'
import Setting from './setting/index.vue'
    const store = useStore();
    const route = useRoute();
    const coding: any = codings.user.schedule
    const dataList: any = ref([])
    const detail: any = ref({})
    const pagesize: any = 25
    const tabsIndex: any = ref(route.query.type || 0)

    // 监听路由
    watch(route, (newValues, prevValues) => {
      if (route.path === '/admin/talk/schedule') {
        tabsIndex.value = route.query.type
        init()
      }
    })

function checkinList(param: any = {}) {
  const params: any = {
    page: 1,
    pagesize: pagesize
  }

  Object.assign(params, param)

  store.dispatch('basic/Fetch', {
    data: {
      coding: coding.content,
      ...params
    }
  }).then((res) => {
    console.log("sssssssssssssssssssssss")
    detail.value = res.result
  })
}

    // 初始化
    function init() {
      console.log(tabsIndex.value);

      if(tabsIndex.value === '0'){
        store.dispatch('common/Fetch', {
          api: 'systemScheduleList'
        }).then(res => {
          dataList.value = res.result
        })
      }
      else if(tabsIndex.value === '1'){
        store.dispatch('common/Fetch', {
          data: {
            coding: coding.cate,
            system: tabsIndex.value === "1" ? 0 : 1
          }
        }).then(res => {
          dataList.value = res.result
        })
      }else{
        checkinList()
      }
    }

    onMounted(init)
</script>
