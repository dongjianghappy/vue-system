<template>
<v-button v-model:show="isShow" :disabled="true">
  <i class="iconfont" :class="`icon-${action === 'add' ? 'anonymous-iconfont' : 'edit'}`" />
</v-button>
<v-dialog ref="dialog" v-model:show="isShow" :action="action" :data="data" title="新增模块" :style="{width: 520, height: index==='2' ? 5000 : 450}" @submit="submit">
  <template v-slot:content v-if="isShow">
    <ul class="form-wrap-box">
      <li class="li">
        <span class="label">名称</span>
        <input type="text" v-model="detail.name" placeholder="请输入名称" class="input-sm input-full" />
      </li>
      <li class="li" v-if="action !== 'add'">
        <span class="label">模块</span>
        <v-select :enums="enums" v-model:value="detail.fid" :defaultValue="detail.fid = detail.fid ? detail.fid : '1'" />
      </li>
      <li class="li">
        <span class="label">类型</span>
        <v-radiobutton name="type" v-model:checked="detail.type" :enums="[{label: '路由', value: '0'}, {label: '链接', value: '1'}, {label: '按钮', value: '2'}]"  />
      </li>
      <li class="li">
        <span class="label">{{detail.type === '0' ? '字段' : 'URL地址'}}</span>
        <input type="text" v-model="detail.value" placeholder="请输入字段" class="input-sm input-full" />
      </li>
      <li class="li">
        <span class="label">icon图标</span>
        <input type="text" v-model="detail.icon" placeholder="请输入icon图标" class="input-sm input-full" />
      </li>
      <li class="li">
        <span class="label">颜色</span>
        <input type="text" v-model="detail.color" placeholder="请输入颜色值" class="input-sm input-full" />
      </li>
      <li class="li">
        <span class="label">标记</span>
        <v-radiobutton name="method" v-model:checked="detail.flag" :enums="[{label: '无', value: ''}, {label: '新', value: 'new'}, {label: '热', value: 'hot'}]" />
      </li>      
      <li class="li" v-if="index === '2'">
        <span class="label">可禁言</span>
        <v-radio label="否" name="is_write" value="0" v-model:checked="detail.is_write" />
        <v-radio label="是" name="is_write" value="1" v-model:checked="detail.is_write" />
      </li>
      <li class="li" v-if="index === '2'">
        <span class="label">提示信息</span>
        <textarea placeholder="请输入信息" v-model="detail.tips" class="w-full"></textarea>
      </li>
    </ul>
  </template>
</v-dialog>
</template>

<script lang="ts">
import {
  computed,
  defineComponent,
  ref,
  useStore,
  watch,
} from '@/utils'

export default defineComponent({
  name: 'v-Search',
  props: {
    index: {
      type: String,
      default: '0',
    },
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
    dataList: {
      type: Array,
      default: []
    },    
    render: {
      type: Function,
      default: () => {
        return 'Default function'
      }
    }
  },
  setup(props, context) {
    const store = useStore()
    const isShow: any = ref(false)
    const dialog: any = ref(null)
    const detail: any = ref({})
    const enums: any = ref([])

    // 监听
    watch([isShow], async (newValues, prevValues) => {
      if (isShow.value) {
        detail.value = await dialog.value.init()
        enums.value = []
        props.dataList.map((item: any) => {
          enums.value.push({
            name: item.name,
            value: item.id
          })
        })
      }
    })

    function submit(cancel: any) {
      const {
        name,
        value,
        type,
        is_write,
        icon,
        color,
        flag,
        sort,
        tips,
        remark
      } = detail.value

      const param: any = {
        name,
        value,
        type,
        is_write,
        sort,
        icon,
        color,
        flag,
        tips,
        remark
      }

      if (props.action !== "add") { //  && props.param
        param.id = detail.value.id
        param.fid = detail.value.fid
      }

      store.dispatch('common/Fetch', {
        api: props.action !== "add" ? 'update' : "insert",
        data: {
          ...props.data,
          ...param
        }
      }).then(() => {
        props.render()
        isShow.value = false
      })
    }

    return {
      isShow,
      enums,
      detail,
      dialog,
      submit
    }
  }
})
</script>
