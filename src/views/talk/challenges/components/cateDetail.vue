<template>
    <v-button v-model:show="isShow" :disabled="true">
        种类
    </v-button>
    <v-drawer ref="drawer" v-model:show="isShow" :action="action" title="种类" :style="{width: '350'}" :data="{...data}" :param="detail" :submit="submit">
        <template v-slot:content v-if="isShow">
            <ul class="form-wrap-box">
                <li class="li">
                    <span class="label">名称</span>
                    <input type="text" v-model="detail.name" placeholder="例如:运动" class="input-sm input-full" />
                </li>
                <li class="li">
                  <span class="label">顺序</span>
                  <input v-model="detail.sort" type="text" placeholder="请输入顺序" class="input-sm input-150" />
                </li>
                <li class="li">
                    <span class="label">emoji图标</span>
                    <input v-model="detail.icon_emoji" type="text" placeholder="请输入emoji图标" class="input-sm input-full" />
                </li>
                <li class="li">
                    <span class="label">状态</span>
                    <v-radio label="是" name="status" value="1" v-model:checked="detail.status" />
                    <v-radio label="否" name="status" value="0" v-model:checked="detail.status" />
                </li>
            </ul>
        </template>
    </v-drawer>
</template>

<script setup lang="ts">
import { defineComponent, ref, useStore, watch } from "@/utils";
import EnumList from "./enum.vue";
import { tabsSetting } from "@/assets/const";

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
const store = useStore();
const isShow: any = ref(false);
const drawer: any = ref(null);
const upload: any = ref(null);
const fileInfo: any = ref({});
const detail: any = ref({});
const show_video: any = ref(null);
const isplay: any = ref(false);
const kindList: any = ref([]);

// 监听
watch([isShow], async (newValues, prevValues) => {
    if (isShow.value) {
        detail.value = await drawer.value.init();
        isplay.value = false;
    }
});

function submit(cancel: any) {
    const { sort, name, icon_emoji, status } = detail.value;

    const param: any = {
      sort,
      name,
      icon_emoji,
      status,
    };

    if (props.action !== "add") {
        param.id = detail.value.id;
    }

    store
        .dispatch("common/Fetch", {
            api: props.action !== "add" ? "update" : "insert",
            data: {
                coding: props.data.coding,
                ...param,
            },
        })
        .then(() => {
            props.render();
            isShow.value = false;
        });
}
</script>
