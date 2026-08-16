<template>
<v-button v-model:show="isShow" :disabled="auth">
  <i class="iconfont" :class="`icon-${action === 'add' && 'anonymous-iconfont'}`" />{{action === 'edit'? "编辑": "新增内容"}}
</v-button>
<v-drawer ref="drawer" v-model:show="isShow" :action="action" :title="action === 'edit' ? '编辑内容' : '新增内容'" :style="{width: 500}" :data="{...data, coding: data.coding}" :param="detail" :render="render" :submit="submit">
  <template v-slot:extra>
    <v-space>
      <label class="relative mr15 mt10 mb5" style="display: inline-block; line-height: 17px;">
        <input type="checkbox" v-model="detail.checked" :checked="detail.checked" class="mr5" style="float: left;"><span>显示</span>
      </label>
    </v-space>
  </template>   
  <template v-slot:content v-if="isShow">
    <ul class="form-wrap-box">
      <li class="li">
        <span class="label">标题</span>
        <input v-model="detail.title" type="text" placeholder="请输入标题" class="input-sm input-full" :style="[detail.style]" />
      </li>
      <li class="li">
        <span class="label">日期类型</span>
        <v-radio label="阳历" name="date_type" value="0" v-model:checked="detail.date_type" />
        <v-radio label="阴历" name="date_type" value="1" v-model:checked="detail.date_type" />
      </li>
      <li class="li">
        <span class="label">日期</span>
        <input v-model="detail.festival_date" type="text" placeholder="请输入日期" class="input-sm input-150" />
      </li>
      <li class="li">
        <span class="label">提示方式</span>
        <v-radiobutton name="prompt_type" v-model:checked="detail.prompt_type" :enums="[{label: '弹窗', value: 'dialog'}, {label: '窗口', value: 'window'}, {label: '消息', value: 'message'}]" v-model:value="detail.message" />
      </li>
      <li class="li">
        <input v-model="detail.prompt_title" type="text" placeholder="请输入提示标题" class="input-sm input-full" :style="[detail.style]" />
      </li>    
      <li class="li">
        <span class="label">详情地址</span>
        <input v-model="detail.path" type="text" placeholder="请输入详情地址" class="input-sm input-full" />
      </li> 
      <li class="li">
        <span class="label">主题绑定</span>
        <span class="mr15">{{detail.theme_name}}</span>
        <v-choose :data="{item: detail, coding: theme}" v-model:checked="detail.theme" type="radio" @choose="choose" />
      </li> 
      <li class="li">
        <span class="label">tag标签</span>
        <v-tag v-model:tags="detail.tag" />
      </li>
      <li class="li" style="overflow: auto;">
        <span class="label">图片</span>
        <v-upload ref="upload" :data="{id: detail.id, cover: detail.cover,  coding: data.coding.art}" :dataList="detail.img || []" uploadtype="commonSense" @imgList="image" :style="'width: 135px'" />
      </li>
      <li class="li">
        <span class="label">内容</span>
        <v-editor v-model:contentsss="detail.markdown" :detail="detail" />
      </li>
    </ul>
  </template>
</v-drawer>
</template>

<script setup lang="ts">
import {
  marked
} from 'marked';
import {
  defineComponent,
  ref,
  useStore,
  watch,
  useProps,
  codings
} from '@/utils'
const props: any = defineProps(useProps)
    const store = useStore()
    const theme: any = codings.user.theme
    const isShow: any = ref(false)
    const drawer: any = ref(null)
    const upload: any = ref(null);
    const detail: any = ref({})
    const img: any = ref("")
    // 监听
    watch([isShow], async (newValues, prevValues) => {
      if (isShow.value) {
        detail.value = await drawer.value.init()
        if (props.action === 'edit') {
          let style = JSON.parse(detail.value.style || '{}')
          detail.value.style = style instanceof Object ? style : {}
        } else {
          detail.value.style = {}
        }
      }
    })

    function choose(param: any) {
      const {
        data
      } = param
      detail.value.theme = data.id
      detail.value.theme_name = data.name
    }

    // 监听图片上传
    function image(a: any) {
      img.value = a
    }

    function submit(params: any) {
      const {
        id,
        fid,
        title,
        markdown,
        tag,
        prompt_type,
        prompt_title,
        path,
        theme,
        date_type,
        festival_date,
        end_date,
        checked
      } = detail.value
      
      const param: any = {
        fid: fid || props.data.fid,
        title,
        content: markdown ? marked.parse(markdown) : "",
        markdown,
        tag: tag ? tag.join(',') : "",
        prompt_type,
        prompt_title,
        path,
        theme,
        date_type,
        festival_date,
        end_date,
        checked,
        img: img.value
      }
      if (props.action === 'edit') {
        param.id = id
      }

      store.dispatch('common/Fetch', {
        api: props.action !== 'add' ? 'update' : 'insert',
        data: {
          coding: props.data.coding,
          ...param
        }
      }).then(() => {
        props.render()
        params.message()
        params.cancel()
      })
    }
</script>
