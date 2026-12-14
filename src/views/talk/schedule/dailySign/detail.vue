<template>
<v-button v-model:show="isShow" :disabled="true">
  <i class="iconfont" :class="`icon-${action == 'edit' ? 'edit' : 'anonymous-iconfont'}`" />
</v-button>
<v-drawer ref="drawer" v-model:show="isShow" :action="action" title="添加" :style="{width: '350'}" :data="{...data, coding: data.coding.daily_sign}" :param="detail" :submit="submit">
  <template v-slot:content v-if="isShow">
    <ul class="form-wrap-box">
      <li class="li">
        <span class="label">内容</span>
        <textarea placeholder="请输入内容" v-model="detail.content" class="w-full h50"></textarea>
      </li>
    </ul>
  </template>
</v-drawer>
</template>

<script setup lang="ts">
import {
  defineComponent,
  ref,
  useStore,
  watch,
} from '@/utils'
import {
  tabsSetting
} from '@/assets/const'

  const props: any = defineProps({
    action: {
      type: String,
      default: "add"
    },
    data: {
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
    }
  })
    const store = useStore()
    const isShow: any = ref(false)
    const drawer: any = ref(null)
    const upload: any = ref(null);
    const fileInfo: any = ref({})
    const detail: any = ref({})
    const show_video: any = ref(null)
    const isplay: any = ref(false)
    const kindList: any = ref([])

    // 监听
    watch([isShow], async (newValues, prevValues) => {
      if (isShow.value) {
        fileInfo.value = {}
        detail.value = await drawer.value.init()
      }
    })

    // 监听
    watch([() => fileInfo.value.fileUrl], async (newValues: any, prevValues) => {
      setTimeout(() => {
        detail.value.title = fileInfo.value.name.substring(0, fileInfo.value.name.lastIndexOf("."))
        isplay.value = false
      }, 10)
    })

    function onPlay() {
      isplay.value = !isplay.value
      show_video.value.play()
      if (isplay.value) {
        show_video.value.play()
      } else {
        show_video.value.pause()
      }
    }


    function handleChange(e: any, param: any) {
      param.broadcast = e.currentTarget.checked ? '1' : '0'
    }

    function submit(cancel: any) {
      const {
        content
      } = detail.value

      const param: any = {
        content
      }

      if (props.action !== "add") {
        param.id = detail.value.id
      }

      store.dispatch('common/Fetch', {
        api: props.action !== "add" ? 'update' : "insert",
        data: {
          coding: props.data.coding.daily_sign,
          ...param
        }
      }).then(() => {
        props.render()
        isShow.value = false
      })
    }
</script>
