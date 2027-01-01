<template>
  <el-scrollbar class="scroll">
    <div>
      <div class="title" >
        <Icon icon="mdi:cloud-outline" width="24" height="24" />
        <div>{{settingStore.settings.title}}</div>
      </div>
      <el-menu :collapse="false" text-color="#fff" active-text-color="#fff" style="margin-top: 10px">
        <el-menu-item @click="router.push({name: 'email'})" index="email"
                      :class="route.meta.name === 'email' ? 'choose-item' : ''">
          <span class="icon-chip" style="background:rgba(45,212,191,.16)"><Icon icon="hugeicons:mailbox-01" width="17" height="17" style="color:#5eead4" /></span>
          <span class="menu-name" style="margin-left: 12px">{{$t('inbox')}}</span>
        </el-menu-item>
        <el-menu-item @click="router.push({name: 'send'})" index="send" v-perm="'email:send'"
                      :class="route.meta.name === 'send' ? 'choose-item' : ''">
          <span class="icon-chip" style="background:rgba(167,139,250,.16)"><Icon icon="cil:send" width="17" height="17" style="color:#c4b5fd" /></span>
          <span class="menu-name" style="margin-left: 12px">{{$t('sent')}}</span>
        </el-menu-item>
        <el-menu-item @click="router.push({name: 'draft'})" index="draft" v-perm="'email:send'"
                      :class="route.meta.name === 'draft' ? 'choose-item' : ''">
          <span class="icon-chip" style="background:rgba(148,163,184,.16)"><Icon icon="ep:document" width="17" height="17" style="color:#a8bdd0" /></span>
          <span class="menu-name" style="margin-left: 12px">{{$t('drafts')}}</span>
        </el-menu-item>
        <el-menu-item @click="router.push({name: 'star'})" index="star"
                      :class="route.meta.name === 'star' ? 'choose-item' : ''">
          <span class="icon-chip" style="background:rgba(251,191,36,.15)"><Icon icon="solar:star-line-duotone" width="17" height="17" style="color:#fbbf24" /></span>
          <span class="menu-name" style="margin-left: 12px">{{$t('starred')}}</span>
        </el-menu-item>
        <el-menu-item @click="router.push({name: 'setting'})" index="setting"
                      :class="route.meta.name === 'setting' ? 'choose-item' : ''">
          <span class="icon-chip" style="background:rgba(148,163,184,.16)"><Icon icon="fluent:settings-48-regular" width="17" height="17" style="color:#a8bdd0" /></span>
          <span class="menu-name" style="margin-left: 12px">{{$t('settings')}}</span>
        </el-menu-item>
        <div class="manage-title" v-perm="['all-email:query','user:query','role:query','setting:query','analysis:query','reg-key:query']">
          <div>{{$t('manage')}}</div>
        </div>
        <el-menu-item @click="router.push({name: 'analysis'})" index="analysis" v-perm="'analysis:query'"
                      :class="route.meta.name === 'analysis' ? 'choose-item' : ''">
          <span class="icon-chip" style="background:rgba(56,189,248,.15)"><Icon icon="fluent:data-pie-20-regular" width="17" height="17" style="color:#7dd3fc" /></span>
          <span class="menu-name" style="margin-left: 12px">{{$t('analytics')}}</span>
        </el-menu-item>
        <el-menu-item @click="router.push({name: 'user'})" index="user" v-perm="'user:query'"
                      :class="route.meta.name === 'user' ? 'choose-item' : ''">
          <span class="icon-chip" style="background:rgba(244,114,182,.14)"><Icon icon="si:user-alt-2-line" width="17" height="17" style="color:#f9a8d4" /></span>
          <span class="menu-name" style="margin-left: 12px">{{$t('allUsers')}}</span>
        </el-menu-item>
        <el-menu-item @click="router.push({name: 'all-email'})" index="all-email" v-perm="'all-email:query'"
                      :class="route.meta.name === 'all-email' ? 'choose-item' : ''">
          <span class="icon-chip" style="background:rgba(45,212,191,.14)"><Icon icon="fluent:mail-list-28-regular" width="17" height="17" style="color:#5eead4" /></span>
          <span class="menu-name" style="margin-left: 12px">{{$t('allMail')}}</span>
        </el-menu-item>
        <el-menu-item @click="router.push({name: 'role'})" index="role" v-perm="'role:query'"
                      :class="route.meta.name === 'role' ? 'choose-item' : ''">
          <span class="icon-chip" style="background:rgba(251,146,60,.14)"><Icon icon="fluent:lock-closed-16-regular" width="17" height="17" style="color:#fdba74" /></span>
          <span class="menu-name" style="margin-left: 12px">{{$t('permissions')}}</span>
        </el-menu-item>
        <el-menu-item @click="router.push({name: 'reg-key'})" index="reg-key" v-perm="'reg-key:query'"
                      :class="route.meta.name === 'reg-key' ? 'choose-item' : ''">
          <span class="icon-chip" style="background:rgba(52,211,153,.14)"><Icon icon="fluent:fingerprint-20-filled" width="17" height="17" style="color:#6ee7b7" /></span>
          <span class="menu-name" style="margin-left: 12px">{{$t('inviteCode')}}</span>
        </el-menu-item>
        <el-menu-item @click="router.push({name: 'sys-setting'})" index="sys-setting" v-perm="'setting:query'"
                      :class="route.meta.name === 'sys-setting' ? 'choose-item' : ''">
          <span class="icon-chip" style="background:rgba(148,163,184,.16)"><Icon icon="eos-icons:system-ok-outlined" width="17" height="17" style="margin-left: 2px" style="color:#a8bdd0" /></span>
          <span class="menu-name" style="margin-left: 12px">{{$t('SystemSettings')}}</span>
        </el-menu-item>
      </el-menu>
    </div>
  </el-scrollbar>
</template>

<script setup>
import router from "@/router/index.js";
import { useRoute } from "vue-router";
import {Icon} from "@iconify/vue";
import {useSettingStore} from "@/store/setting.js";

const settingStore = useSettingStore();
const route = useRoute();

</script>

<style lang="scss" scoped>

.title {
  margin: 15px 10px;
  height: 45px;
  border-radius: 6px;
  display: flex;
  position: relative;
  font-size: 16px;
  font-weight: bold;
  align-items: center;
  justify-content: center;
  gap: 5px;
  color: #ffffff;
  background: linear-gradient(135deg, #1890ff, #3a80dd);
  transition: all 0.3s ease;
  max-width: 188px;
  padding: 0 10px;
  > div {
    overflow: hidden;
    white-space: nowrap;
    text-overflow: ellipsis;
    max-width: calc(188px - 20px - 30px);
  }

  :deep(.el-icon) {
    flex-shrink: 0;
    font-size: 20px;
  }

  .user-right-icon {
    align-self: center;
    position: absolute;
    font-size: 12px;
    right: 8px;
    color: #ffffff;
  }

}


.manage-title {
  margin-top: 10px;
  padding-left: 20px;
  color: #fff;
}

.el-menu-item {
  margin: 3px 10px !important;
  border-radius: 6px;
  height: 36px;
  padding: 10px !important;
}

.choose-item {
  font-weight: 400;
  background: var(--aside-menu-active-background) !important;
  backdrop-filter: blur(4px);
}

@media (hover: hover) {
  .el-menu-item:hover {
    background: rgba(255, 255, 255, 0.08) !important;
  }
}

.icon-chip {
  width: 30px; height: 30px; border-radius: 10px; flex: none;
  display: inline-flex; align-items: center; justify-content: center;
}

.menu-name {
  user-select: none;
}


:deep(.el-scrollbar__wrap--hidden-default ) {
  background: var(--aside-backgound) !important;
}

:deep(.el-menu-item) {
  background: var(--aside-backgound);
}

:deep(.el-menu) {
  background: var(--aside-backgound);
}

.el-menu {
  border-right: 0;
  width: 208px;
}

:deep(.el-divider__text) {
  background: var(--aside-backgound);
  color: #FFFFFF;
}

.scroll {

}
</style>
