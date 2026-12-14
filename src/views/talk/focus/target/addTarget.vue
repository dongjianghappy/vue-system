<template>
<v-button v-model:show="isShow" :disabled="true">
  <i class="iconfont" :class="`icon-${action == 'edit' ? 'edit' : 'anonymous-iconfont'}`" />
</v-button>
<v-drawer ref="drawer" v-model:show="isShow" :action="action" title="设置" :style="{width: '350'}" :data="{...data, coding: data.coding.target}" :param="detail" :submit="submit">
  <template v-slot:content v-if="isShow">
    <audio ref="show_video" :src="fileInfo.fileUrl || detail.file" type="video/mp4">
    </audio>
    <div class="pt50 hide" style="text-align: center;">
      <v-upload ref="upload" @imgList="image" v-model:haschoose="file" :show="false" file="music" v-model:file="fileInfo" uploadtype="system" format=".mp3, .wav" />
    </div>
    <ul class="form-wrap-box">
      <li class="li">
        <span class="label">名称</span>
        <input type="text" v-model="detail.name" placeholder="请输入名称" class="input-sm input-full" />
      </li>
      <li class="li">
        <span class="label">字段</span>
        <input type="text" v-model="detail.field_name" placeholder="请输入字段" class="input-sm input-full" />
      </li>
      <li class="li">
        <span class="label">目标值</span>
        <input type="text" v-model="detail.value" placeholder="请输入默认值" class="input-sm input-full" />
      </li>
      <li class="li">
        <span class="label">单位</span>
        <input type="text" v-model="detail.unit" placeholder="请输入单位" class="input-sm input-full" />
      </li>
      <li class="li">
        <span class="label">说明</span>
        <textarea placeholder="请输入说明" v-model="detail.description" class="w-full h50"></textarea>
      </li>
      <li class="li">
        <span class="label">是否通用</span>
        <v-radiobutton name="is_common" v-model:checked="detail.is_common" :enums="[{label: '是', value: '1'}, {label: '否', value: '0'}]"  />
      </li>
      <li class="li">
        <span class="label">分类标签</span>
        <v-select :enums='kindList' v-model:value="detail.kind_id" :defaultValue="detail.kind_id = detail.kind_id ? detail.kind_id : 'select'" />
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
        getKindList()
        if(!detail.value.enums){
          detail.value.enums = []
        }else{
          detail.value.enums = JSON.parse(detail.value.enums)
        }
        isplay.value = false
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

    function getKindList(){
      store.dispatch('common/Fetch', {
        data: {
          coding: props.data.coding.kind,
        }
      }).then((res) => {
        kindList.value = [{
          name: '未分类',
          value: '0'
        }]
         res.result.map((item: any) => {
          kindList.value.push({
            name: item.name,
            value: item.id
          })
         })
      })
    }

    function handleChange(e: any, param: any) {
      param.broadcast = e.currentTarget.checked ? '1' : '0'
    }

    function submit(cancel: any) {
      const {
        kind_id,
        name,
        field_name,
        value,
        unit,
        is_common,
        description
      } = detail.value

      const param: any = {
        kind_id: kind_id || props.data.kind_id,
        name,
        field_name,
        value,
        unit,
        is_common,
        description
      }

      if (props.action !== "add") {
        param.id = detail.value.id
      }

      store.dispatch('common/Fetch', {
        api: props.action !== "add" ? 'update' : "insert",
        data: {
          coding: props.data.coding.target,
          ...param
        }
      }).then(() => {
        props.render()
        isShow.value = false
      })
    }
</script>
