<template>
<v-button v-model:show="isShow" :disabled="auth">
  推送消息
</v-button>
<v-drawer ref="drawer" v-model:show="isShow" action="推送消息" :style="{width: '450'}" :data="data" :param="detail" :submitApi="{insert: 'sendSystemMessage', update: 'update'}" :submit="submit">
  <template v-slot:content v-if="isShow"> 
      <div class="bg-f9f9f9 p10">
        累计打卡：{{ data.checkinDay }} 天，总榜排行：第 {{ data.rank }} 名
      </div>
    <ul class="form-wrap-box">
      <li class="li">
        <span class="label">类型</span>
        <v-select :enums="message_type" v-model:value="detail.text_type" :defaultValue="0" @onChange="handleChoose" />
      </li>
      <li class="li">
        <span class="label">标题</span>
        <input v-model="detail.title" type="text" placeholder="请输入消息标题" class="input-sm input-full" />
      </li>
      <li class="li">
        <span class="label">消息内容</span>
          <textarea placeholder="请输入消息内容" v-model="detail.content" class="w-full h250" style="background: rgb(248, 248, 250);"></textarea>
      </li>
    </ul>
  </template>
</v-drawer>
</template>

<script setup lang="ts">
import {
  MESSAGE_TYPE
} from '@/assets/enum'
import {
  codings,
  defineProps,
  useStore,
  ref,
  watch
} from '@/utils'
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
    }
  })
    const store = useStore()
    const message_type = MESSAGE_TYPE
    const isShow: any = ref(false)
    const drawer: any = ref(null)
    const detail: any = ref({})

    // 监听
    watch([isShow], async (newValues, prevValues) => {
      if (isShow.value) {
        detail.value = await drawer.value.init()
      }
    })

    function handleChoose(param: any) {
      let arr = message_type.filter((item: any) => item.value == param)
      detail.value.title = arr[0].title
      detail.value.content = arr[0].content.replace('YYY', props.data.checkinDay).replace('XXX', props.data.rank)
    }

function submit(params: any) {
      const {
        title,
        content
      } = detail.value
      
      store.dispatch('common/Fetch', {
        api: "sendSystemMessage",
        data: {
          uid: props.data.account,
          title,
          content

        }
      }).then(res => {
        isShow.value  =false
      })
    }
</script>
