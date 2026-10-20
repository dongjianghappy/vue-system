<template>
<v-button v-model:show="isShow" :disabled="auth">
  <i class="iconfont" :class="`icon-${action === 'add' && 'anonymous-iconfont'}`" />{{action === 'edit'? "编辑": "推送消息"}}
</v-button>
<v-drawer ref="drawer" v-model:show="isShow" :action="action" :title="action === 'edit' ? '编辑消息' : '推送消息' " :data="data" :param="detail" :submitApi="{insert: 'sendSystemMessage', update: 'update'}" :render="render">
  <template v-slot:content v-if="isShow"> 
    <ul class="form-wrap-box">
      <li class="li">
        <span class="label">标题</span>
        <div style="display: flex;">
          <div class="w150 mr10"><input v-model="detail.title" type="text" placeholder="请输入伙伴名称" class="input-sm input-full" sty /></div>
          <div style="flex: 1"><input v-model="detail.url" type="text" placeholder="请输入网址" class="input-sm input-full" /></div>
        </div>
      </li>
      <li class="li">
        <span class="label">类型</span>
        <input v-model="detail.sort" type="text" placeholder="请输入顺序" class="input-sm input-150" />
      </li>
      <li class="li">
        <span class="label">公众号文章</span>
          <textarea placeholder="公众号文章链接" v-model="detail.article_url" class="w-full" style="background: rgb(248, 248, 250);"></textarea>
      </li>
        <li class="li">
          <span class="label">展示站点</span>
          <span class="mr15">{{ detail.website_name || (detail.website && detail.website[0]?.name) }}</span>
          <v-choose
            :data="{
              item: detail,
              coding: coding.site.list,
              condition: { status: 1 },
            }"
            v-model:checked="detail.website"
            type="radio"
            @choose="choose"
          />
        </li>
    </ul>
    <div class="edit-article">
      <v-editor v-model:contentsss="detail.content" :data="detail" />
    </div>
  </template>
</v-drawer>
</template>

<script setup lang="ts">
import {
  codings,
  defineProps,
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
    },
    render: {
      type: Function,
      default: () => {
        return 'Default function'
      }
    },
    auth: {
      type: Boolean,
      default: false
    }
  })
    const isShow: any = ref(false)
    const drawer: any = ref(null)
    const detail: any = ref({})
    const coding = codings

    // 监听
    watch([isShow], async (newValues, prevValues) => {
      if (isShow.value) {
        detail.value = await drawer.value.init()
      }
    })

  function choose(param: any) {
    const { data } = param;
    detail.value.website = data.id;
    detail.value.website_name = data.name;
  }
</script>
