<template>
<div class="module-wrap">
  <div class="module-head">
    <v-optionsbar title="字体图标">
      <template v-slot:extraright>
        <v-space>
          <Instructions module="partner" />
          <Detail :data="{ coding }" :render="init" :auth="true" />
        </v-space>
      </template>
    </v-optionsbar>
  </div>
  <div class="module-content plr15">
    <div class="col-md-1" v-for="(item, index) in dataList" :key="index">
      <i class="iconfont" :class="`icon-${item.name}`" />
      <Detail action="edit" :data="{ id: item.id, coding }" :render="init" :auth="true" />
    </div>
  </div>
</div>
</template>

<script lang="ts">
import {
  defineComponent,
  getCurrentInstance,
  onMounted,
  computed,
  ref,
  useStore,
  useRoute,
  useRouter,
  watch,
  codings
} from '@/utils'

import {
  tabsPattern
} from '@/assets/const'

import Detail from './components/detail.vue'
import Album from './components/album.vue'
export default defineComponent({
  name: 'PartnerView',
  components: {
    Detail,
    Album
  },
  setup(props, context) {
    const {
      proxy
    }: any = getCurrentInstance();
    const store = useStore();
    const route = useRoute();
    const router: any = useRouter();
    const dataList: any = ref([])
    const coding: any = codings.iconfont;
    const checkedList: any = ref([])

    // 监听路由
    watch(router.currentRoute, (newValues, prevValues) => {
      if (newValues.path === prevValues.path) {
        init()
      }
    })

    function init() {
      const {
        type
      }: any = route.query
      store.dispatch('basic/Fetch', {
        data: {
          coding
        }
      }).then((res: any) => {
        dataList.value = res.result || []
      })
    }

    onMounted(() => {
      init()
    })

    return {
      coding,
      tabsPattern,
      dataList,
      checkedList,
      init
    }
  }
})
</script>
