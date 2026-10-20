<template>
  <div class="bg-white">
    <v-tabs :tabs="tabsCheckin">
      <template v-slot:extra>
        <Detail :data="{ coding: coding.cate }" :render="init" />
      </template>
      <template v-slot:content1>
        <List
          :render="init"
          :data="{ coding }"
          :dataList="dataList"
          :tabsIndex="tabsIndex"
        />
      </template>
      <template v-slot:content2>
        <List2
          :render="init"
          :data="{ coding }"
          :dataList="dataList"
          :tabsIndex="tabsIndex"
        />
      </template>
      <template v-slot:content3>
        <List3
          :render="checkinList"
          :data="{ coding, ...detail }"
          :tabsIndex="tabsIndex"
        />
      </template>
    </v-tabs>
  </div>
</template>

<script setup lang="ts">
import { onMounted, ref, watch, useRoute, useStore, codings } from "@/utils";
import { tabsCheckin } from "@/assets/const";
import List from "./components/list.vue";
import List2 from "./components/list2.vue";
import List3 from "./checkinList.vue";
import Detail from "./components/detail.vue";
const store = useStore();
const route = useRoute();
const coding: any = codings.user.checkin;
const dataList: any = ref([]);
const detail: any = ref({});
const pagesize: any = 25;
const tabsIndex: any = ref(route.query.type || 0);

// 监听路由
watch(route, (newValues, prevValues) => {
  if (route.path === "/admin/talk/checkin") {
    tabsIndex.value = route.query.type;
    init();
  }
});

function checkinList(param: any = {}) {
  const params: any = {
    page: 1,
    pagesize: pagesize,
  };

  Object.assign(params, param);

  store
    .dispatch("basic/Fetch", {
      data: {
        coding: coding.content,
        ...params,
      },
    })
    .then((res) => {
      detail.value = res.result;
    });
}

// 初始化
function init() {
  console.log(tabsIndex.value);

  if (tabsIndex.value === "0") {
    store
      .dispatch("common/Fetch", {
        api: "checkinCateList",
      })
      .then((res) => {
        dataList.value = res.result;
      });
  } else if (tabsIndex.value === "1") {
    store
      .dispatch("common/Fetch", {
        data: {
          coding: coding.list,
          system: 0,
        },
      })
      .then((res) => {
        dataList.value = res.result;
      });
  } else {
    checkinList();
  }
}

onMounted(init);
</script>
