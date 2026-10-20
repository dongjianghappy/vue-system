<template>
<v-button v-model:show="isShow">
  <i class="iconfont" :class="`icon-${action === 'add' ? 'anonymous-iconfont' : 'edit'}`" />{{action === 'edit'? "": "添加签到"}}
</v-button>
<v-drawer ref="drawer" v-model:show="isShow" :action="action" :title="action === 'edit' ? '编辑签到' : '新增签到' " :data="{...data, coding: data.coding.list}" :render="render" :submit="submit">
  <template v-slot:content v-if="isShow">
    <ul class="form-wrap-box">
      <li class="li">
        <span class="label">签到名称</span>
        <input v-model="detail.name" type="text" placeholder="请输入名称" class="input-sm input-full" />
      </li>
      <li class="li">
        <span class="label">签到简称</span>
        <input v-model="detail.short_name" type="text" placeholder="请输入简称" class="input-sm input-full" />
      </li>
      <li class="li">
        <span class="label">颜色</span>
        <input v-model="detail.icon_emoji" type="text" placeholder="请输入图标" class="input-sm input-150" />
        <input v-model="detail.color" type="text" placeholder="请输入颜色" class="input-sm input-150" />
      </li>
      <li class="li">
        <span class="label">签到类型</span>
        <v-radiobutton name="type" v-model:checked="detail.type" :enums="[{label: '单次签到', value: '0'}, {label: '临时签到', value: '1'}, {label: '长期签到', value: '2'}, {label: '自由签到', value: '3'}]" />
      </li>
      <li class="li">
        <span class="label">签到描述</span>
        <textarea v-model="detail.description" placeholder="请输描述" class="w-full"></textarea>
      </li>
      <li class="li">
        <span class="label">日期范围</span>
        <div class="flex">
          <div style="flex: 1">
            <input
              v-model="detail.start_date"
              type="text"
              placeholder="例如：2026-8-10"
              class="input-sm input-150"
            />
            <v-timepicker :data="detail" attr="start_date" />
          </div>
          <div style="flex: 1">
            <input
              v-model="detail.end_date"
              type="text"
              placeholder="例如：2026-8-25"
              class="input-sm input-150"
            />
            <v-timepicker :data="detail" attr="end_date" />
          </div>
        </div>
      </li>
      <li class="li">
        <span class="label">时间范围
          <span @click="handleAddTime">添加时段</span>
        </span>
        <div class="flex" v-for="(item, index) in detail.time_period"
            :key="index">
                      <div style="flex: 1">
              <input
                v-model="item.name"
                type="text"
                placeholder="例如：上午"
                class="input-sm input-150"
              />
            </div>

          <div style="flex: 1">
            <input
              v-model="item.start_time"
              type="text"
              placeholder="例如：06:00"
              class="input-sm input-150"
            />
          </div>
          <div style="flex: 1">
            <input
              v-model="item.end_time"
              type="text"
              placeholder="例如：08:00"
              class="input-sm input-150"
            />
          </div>
          <div class="w50">
            <span @click="handleRemove(item, index)">删除</span>
          </div>
        </div>
      </li>
      <li class="li">
        <span class="label">验证方式</span>
        <v-radiobutton name="method" v-model:checked="detail.method" :enums="[{label: '无', value: 'none'}, {label: '拍照', value: 'photo'}, {label: '定位', value: 'location'}]"  />
      </li>
      <li class="li">
        <span class="label">分类标签</span>
        <v-select :enums='kindList' v-model:value="detail.fid" :defaultValue="detail.fid = detail.fid ? detail.fid : '0'" />
      </li>
      <li class="li">
        <span class="label">是否是系统</span>
        <v-radiobutton name="method" v-model:checked="detail.system" :enums="[{label: '是', value: '1'}, {label: '否', value: '0'}]" />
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

    function handleAddTime(){
      if(!detail.value.time_period){
        detail.value.time_period = []
      }
      detail.value.time_period.push({
        name: "",
        start_time: "06:00",
        end_time: "18:00",
      });
    }

    function handleRemove(param: any, index: any) {
  detail.value.time_period.splice(index, 1);
};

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
    short_name,
    icon_emoji,
    color,
    type,
    description,
    start_date,
    end_date,
    time_period,
    method,
    system
  } = detail.value;

  const param: any = {
    fid,
    name,
    short_name,
    icon_emoji,
    color,
    type,
    description: description || "",
    start_date,
    end_date,
    time_period: JSON.stringify(time_period),
    method,
    system,
    coding: props.data.coding.list
  };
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
