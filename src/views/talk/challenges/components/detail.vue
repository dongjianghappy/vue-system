<template>
  <v-button v-model:show="isShow">
    <i
      class="iconfont"
      :class="`icon-${action === 'add' ? 'anonymous-iconfont' : 'edit'}`"
    />{{ action === "edit" ? "" : "添加挑战" }}
  </v-button>
  <v-drawer
    ref="drawer"
    v-model:show="isShow"
    :action="action"
    :title="action === 'edit' ? '编辑挑战' : '新增挑战'"
    :data="{ ...data, coding: data.coding.challenges }"
    :render="render"
    :submit="submit"
  >
    <template v-slot:content v-if="isShow">
      <ul class="form-wrap-box">
        <li class="li">
          <span class="label">名称</span>
          <input
            v-model="detail.name"
            type="text"
            placeholder="请输入名称"
            class="input-sm input-full"
          />
        </li>
        <li class="li">
          <span class="label">标签</span>
          <v-tag v-model:tags="detail.tag" />
        </li>
        <li class="li">
          <span class="label">图标</span>
          <input
            v-model="detail.icon_emoji"
            type="text"
            placeholder="请输入图标"
            class="input-sm input-150"
          />
          <input
            v-model="detail.color"
            type="text"
            placeholder="请输入颜色"
            class="input-sm input-150"
          />
        </li>
        <li class="li">
          <span class="label">顺序</span>
          <input
            v-model="detail.sort"
            type="text"
            placeholder="请输入顺序"
            class="input-sm input-150"
          />
        </li>
        <li class="li">
          <span class="label">挑战类型</span>
          <v-radiobutton
            name="status"
            v-model:checked="detail.type"
            :enums="[
              { label: '打卡', value: '0' },
              { label: '专注', value: '1' },
            ]"
          />
        </li>
        <li class="li">
          <span class="label">分类标签</span>
          <v-select :enums='kindList' v-model:value="detail.fid" :defaultValue="detail.fid = detail.fid ? detail.fid : 'select'" />
        </li>
        <li class="li">
          <span class="label">目标天数</span>
          <input
            v-model="detail.target_days"
            type="text"
            placeholder="例如：7/21/30"
            class="input-sm input-full"
          />
        </li>
        <li class="li" v-if="detail.type == '1'">
          <span class="label">专注时长(分钟)</span>
          <input
            v-model="detail.duration"
            type="text"
            placeholder="例如：15"
            class="input-sm input-full"
          />
        </li>
        <li class="li">
          <span class="label">打卡时间范围</span>
          <div class="flex">
            <div style="flex: 1">
              <input
                v-model="detail.start_time"
                type="text"
                placeholder="例如：06:00"
                class="input-sm input-150"
              />
            </div>
            <div style="flex: 1">
              <input
                v-model="detail.end_time"
                type="text"
                placeholder="例如：08:00"
                class="input-sm input-150"
              />
            </div>
          </div>
        </li>
        <li class="li">
          <span class="label">报名时间范围</span>
          <div class="flex">
            <div style="flex: 1">
              <input
                v-model="detail.signup_start_time"
                type="text"
                placeholder="例如：2026-8-10"
                class="input-sm input-150"
              />
              <v-timepicker :data="detail" attr="signup_start_time" />
            </div>
            <div style="flex: 1">
              <input
                v-model="detail.signup_end_time"
                type="text"
                placeholder="例如：2026-8-25"
                class="input-sm input-150"
              />
              <v-timepicker :data="detail" attr="signup_end_time" />
            </div>
          </div>
        </li>
        <li class="li">
          <span class="label">挑战时间范围</span>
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
          <span class="label">是否显示</span>
          <v-radiobutton
            name="status"
            v-model:checked="detail.status"
            :enums="[
              { label: '是', value: '1' },
              { label: '否', value: '0' },
            ]"
          />
        </li>
        <li class="li">
          <span class="label">描述</span>
          <textarea
            v-model="detail.description"
            placeholder="请输描述"
            class="w-full"
          ></textarea>
        </li>
        <li class="li">
          <span class="label">勋章</span>
          <span class="mr15">{{detail.medal_name}}</span>
          <v-choose :data="{item: detail, coding: coding.medal.list, condition: {fid: 6}}" v-model:checked="detail.medal_id" type="radio" @choose="choose" />
        </li> 
        <li class="li">
          <span class="label">标记</span>
          <v-radiobutton name="method" v-model:checked="detail.flag" :enums="[{label: '无', value: ''}, {label: '新', value: 'new'}, {label: '热', value: 'hot'}]" />
        </li> 
        <li class="li">
          <span class="label">预览图</span>
          <div style="overflow: hidden;">
            <v-upload ref="upload" :data="{id: detail.id, coding: data.coding.challenges}" :dataList="detail.img" uploadtype="challenges" @imgList="image" :style="'width: 135px'" />
          </div>
        </li>
      </ul>
    </template>
  </v-drawer>
</template>

<script setup lang="ts">
import { defineProps, ref, useStore, watch, codings } from "@/utils";

const props: any = defineProps({
  action: {
    type: String,
    default: "add",
  },
  data: {
    type: Object,
    default: () => {
      return {};
    },
  },
  render: {
    type: Function,
    default: () => {
      return "Default function";
    },
  },
});
const store: any = useStore();
const coding: any = codings;
const isShow: any = ref(false);
const drawer: any = ref(null);
const upload: any = ref(null);
const detail: any = ref({});
const kindList: any = ref([]);
const img: any = ref("");

// 监听
watch([isShow], async (newValues, prevValues) => {
  if (isShow.value) {
    detail.value = await drawer.value.init();
    getKindList()
  }
});

function choose(param: any) {
  const {
    data
  } = param
  detail.value.medal_id = data.id
  detail.value.medal_name = data.name
}

function getKindList(){
  store.dispatch('common/Fetch', {
    data: {
      coding: props.data.coding.challenges_cate,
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
  let arr = [];
  if (detail.value.form) {
    for (let i = 0; i < detail.value.form.length; i++) {
      arr.push(detail.value.form[i].id);
    }
  }

  const {
    id,
    fid,
    name,
    tag,
    description,
    sort,
    icon_emoji,
    color,
    duration,
    type,
    flag,
    target_days,
    medal_id,
    reward_name,
    reward_icon,
    signup_start_time,
    signup_end_time,
    start_date,
    end_date,
    start_time,
    end_time,
    system,
    status,
  } = detail.value;

  const param: any = {
    fid,
    name,
    img: img.value,
    tag: tag ? tag.join(",") : "",
    description,
    sort,
    icon_emoji,
    color,
    duration,
    type,
    flag,
    target_days,
    medal_id,
    reward_name,
    reward_icon,
    signup_start_time,
    signup_end_time,
    start_date,
    end_date,
    start_time,
    end_time,
    status,
    coding: props.data.coding.challenges,
  };
  if (props.action === "edit") {
    param.id = id;
  }else{
    param.system = 1
  }

  store
    .dispatch("common/Fetch", {
      api: props.action !== "add" ? "update" : "insert",
      data: {
        ...param,
        form: arr.join(","),
      },
    })
    .then(() => {
      props.render();
      isShow.value = false;
    });
}

// 监听图片上传
function image(a: any) {
  img.value = a;
}
</script>
