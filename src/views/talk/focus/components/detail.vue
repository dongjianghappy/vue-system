<template>
<v-button v-model:show="isShow">
  <i class="iconfont" :class="`icon-${action === 'add' ? 'anonymous-iconfont' : 'edit'}`" />{{action === 'edit'? "": "添加专注"}}
</v-button>
<v-drawer ref="drawer" v-model:show="isShow" :action="action" :title="action === 'edit' ? '编辑专注' : '新增专注' " :data="{...data, coding: data.coding.list}" :render="render" :submit="submit">
  <template v-slot:content v-if="isShow">
    <ul class="form-wrap-box">
      <li class="li">
        <span class="label">专注名称</span>
        <input v-model="detail.name" type="text" placeholder="请输入网站名称" class="input-sm input-full" />
      </li>
      <li class="li">
        <span class="label">标签</span>
        <v-tag v-model:tags="detail.tag" />
      </li>
      <li class="li">
        <span class="label">图标</span>
        <input v-model="detail.icon_emoji" type="text" placeholder="请输入图标" class="input-sm input-150" />
        <input v-model="detail.color" type="text" placeholder="请输入颜色" class="input-sm input-150" />
      </li>
      <li class="li">
        <span class="label">顺序</span>
        <input v-model="detail.sort" type="text" placeholder="请输入emoji" class="input-sm input-150" />
      </li>
      <li class="li">
        <span class="label">是否是系统</span>
        <v-radiobutton name="method" v-model:checked="detail.system" :enums="[{label: '是', value: '1'}, {label: '否', value: '0'}]" />
      </li>
      <li class="li">
        <span class="label">描述</span>
        <textarea v-model="detail.description" placeholder="请输描述" class="w-full"></textarea>
      </li>
      <li class="li">
        <span class="label">分类标签</span>
        <v-select :enums='kindList' v-model:value="detail.kind" :defaultValue="detail.kind = detail.kind ? detail.kind : 'select'" />
      </li>
      <li class="li">
        <span class="label">标记</span>
        <v-radiobutton name="method" v-model:checked="detail.flag" :enums="[{label: '无', value: ''}, {label: '新', value: 'new'}, {label: '热', value: 'hot'}]" />
      </li>
    </ul>
  </template>
</v-drawer>
</template>

<script setup lang="ts">
import {
  defineProps,
  ref,
  useStore,
  watch,
  codings
} from '@/utils'
import FromList from './formList.vue'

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
    const store: any = useStore()
    const coding: any = codings
    const isShow: any = ref(false)
    const drawer: any = ref(null)
    const upload: any = ref(null);
    const detail: any = ref({})
    const kindList: any = ref([])
    const img: any = ref("")

    // 监听
    watch([isShow], async (newValues, prevValues) => {
      if (isShow.value) {
        detail.value = await drawer.value.init()
        getKindList()
      }
    })

    function getKindList(){
      store.dispatch('common/Fetch', {
        data: {
          coding: props.data.coding.cate,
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

    function submit(params: any) {

      let arr = []
      if(detail.value.form){
        for (let i = 0; i < detail.value.form.length; i++) {
          arr.push(detail.value.form[i].id)
        }
      }

      const {
        id,
        fid,
        name,
        tag,
        value,
        sort,
        icon,
        color,
        flag,
        description,
        system
      } = detail.value

      const param: any = {
        fid,
        name,
        tag: tag ? tag.join(',') : "",
        value,
        icon,
        sort,
        color,
        flag,
        description,
        system,
        coding: props.data.coding.list
      }
      if (props.action === 'edit') {
        param.id = id
      }

      store.dispatch('common/Fetch', {
        api: props.action !== 'add' ? 'update' : 'insert',
        data: {
          ...param,
          form: arr.join(',')
        }
      }).then(() => {
        props.render()
        isShow.value = false
      })
    }
</script>
