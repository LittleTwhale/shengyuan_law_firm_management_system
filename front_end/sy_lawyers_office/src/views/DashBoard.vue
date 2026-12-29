<template>
  <div class="dashboard-container">
    <header class="top-bar">
      <div class="left-section">
        <button
          class="toggle-btn"
          type="button"
          :aria-label="isMobile ? '打开导航菜单' : isCollapse ? '展开导航菜单' : '收起导航菜单'"
          @click="toggleMenu"
        >
          <el-icon>
            <Fold v-if="!isCollapse && !isMobile" />
            <Expand v-else-if="isCollapse && !isMobile" />
            <Operation v-else />
          </el-icon>
        </button>

        <div class="logo-section" v-if="!isMobile">
          <img
            src="@/assets/img/logo.png"
            alt="湖南生元律师事务所Logo"
            class="logo-image"
          />
        </div>
        <span class="brand-divider" v-if="!isMobile"></span>

        <span class="page-title">{{ pageTitle }}</span>
      </div>

      <div class="user-section">
        <span v-if="!isMobile" class="top-date">{{ todayLabel }}</span>

        <el-tooltip content="公告中心" placement="bottom" :show-after="400">
          <button
            type="button"
            class="icon-btn"
            aria-label="公告中心"
            @click="router.push('/main/announcements')"
          >
            <el-icon><Bell /></el-icon>
            <span v-if="unreadCount > 0" class="icon-btn__badge">
              {{ unreadCount > 99 ? '99+' : unreadCount }}
            </span>
          </button>
        </el-tooltip>

        <el-dropdown trigger="click" @command="handleCommand">
          <span class="user-dropdown-link">
            <el-avatar :size="32" class="user-avatar">
              {{ currentUser ? currentUser.charAt(0) : 'U' }}
            </el-avatar>
            <span v-if="!isMobile" class="username">{{ currentUser }}</span>
            <el-icon class="el-icon--right" v-if="!isMobile"><CaretBottom /></el-icon>
          </span>
          <template #dropdown>
            <el-dropdown-menu>
              <el-dropdown-item command="profile">
                <el-icon><Postcard /></el-icon>个人信息
              </el-dropdown-item>
              <el-dropdown-item divided command="logout" class="logout-item">
                <el-icon><SwitchButton /></el-icon>退出登录
              </el-dropdown-item>
            </el-dropdown-menu>
          </template>
        </el-dropdown>
      </div>
    </header>

    <div class="main-content">
      <el-menu
        v-show="!isMobile"
        class="sidebar"
        :collapse="isCollapse"
        :default-active="activeMenu"
        router
      >
        <template v-for="group in visibleMenuGroups" :key="group.title">
          <div class="menu-group-title">{{ group.title }}</div>
          <el-menu-item v-for="item in group.items" :key="item.path" :index="item.path">
            <el-icon><component :is="item.icon" /></el-icon>
            <template #title>
              <span class="menu-label">{{ item.label }}</span>
              <em v-if="item.tag" class="menu-tag">{{ item.tag }}</em>
              <el-badge
                v-if="item.badge"
                :value="unreadCount"
                :hidden="unreadCount <= 0"
                class="menu-badge"
              />
            </template>
          </el-menu-item>
        </template>
      </el-menu>

      <el-drawer
        v-model="drawerVisible"
        direction="ltr"
        size="260px"
        :with-header="false"
        class="mobile-drawer"
      >
        <div class="drawer-logo">
          <img src="@/assets/img/logo.png" alt="Logo" class="logo-image mobile-drawer-logo" />
        </div>
        <el-menu
          class="mobile-sidebar"
          :default-active="activeMenu"
          router
          @select="drawerVisible = false"
        >
          <template v-for="group in visibleMenuGroups" :key="group.title">
            <div class="menu-group-title">{{ group.title }}</div>
            <el-menu-item v-for="item in group.items" :key="item.path" :index="item.path">
              <el-icon><component :is="item.icon" /></el-icon>
              <template #title>
                <span class="menu-label">{{ item.label }}</span>
                <em v-if="item.tag" class="menu-tag">{{ item.tag }}</em>
                <el-badge
                  v-if="item.badge"
                  :value="unreadCount"
                  :hidden="unreadCount <= 0"
                  class="menu-badge"
                />
              </template>
            </el-menu-item>
          </template>
        </el-menu>
      </el-drawer>

      <div class="content-area">
        <div class="breadcrumb-container" v-if="!isMobile && currentBreadcrumbs.length > 1">
          <el-breadcrumb :separator-icon="ArrowRight">
            <el-breadcrumb-item
              v-for="(crumb, index) in currentBreadcrumbs"
              :key="index"
              :to="index === currentBreadcrumbs.length - 1 ? undefined : { path: crumb.path }"
            >
              {{ crumb.title }}
            </el-breadcrumb-item>
          </el-breadcrumb>
        </div>

        <div class="content-wrapper">
          <router-view v-slot="{ Component }">
            <transition name="fade-transform" mode="out-in">
              <component :is="Component" />
            </transition>
          </router-view>
        </div>
      </div>
    </div>

    <el-dialog
      v-model="noticeDialogVisible"
      :show-close="false"
      :close-on-click-modal="false"
      :close-on-press-escape="false"
      class="premium-notice-dialog"
      center
      align-center
    >
      <template #header>
        <div class="notice-header">
          <el-button
            class="notice-close-btn"
            type="default"
            text
            circle
            @click="closeNoticeDialog"
          >
            <el-icon :size="20"><Close /></el-icon>
          </el-button>
          <div class="notice-icon-wrapper" :class="currentNotice?.type">
            <el-icon v-if="currentNotice?.type === 'update_log'"><Promotion /></el-icon>
            <el-icon v-else-if="currentNotice?.type === 'case_review'"><Warning /></el-icon>
            <el-icon v-else><Notification /></el-icon>
          </div>
          <h2 class="notice-title">
            {{ currentNotice?.type === 'update_log' ? '🎉 系统更新说明' : currentNotice?.type === 'case_review' ? '⚠ 审核驳回通知' : '📢 系统公告' }}
          </h2>
          <span class="notice-version" v-if="currentNotice?.version"
            >v{{ currentNotice.version }}</span
          >
        </div>
      </template>

      <div class="notice-body" v-if="currentNotice">
        <h3 class="notice-subtitle">{{ currentNotice.title }}</h3>
        <div class="notice-meta">
          <span>发布人：{{ currentNotice.publisher_name || '系统管理员' }}</span>
          <span>发布时间：{{ formatDate(currentNotice.created_at) }}</span>
        </div>
        <el-divider border-style="dashed" />
        <div class="rich-text-notice-content" v-html="currentNotice.content"></div>
      </div>

      <template #footer>
        <div class="notice-footer">
          <div class="notice-progress" v-if="unreadNoticeQueue.length > 1">
            <el-tag effect="plain" type="info" round>
              第 {{ currentIndex + 1 }} / {{ unreadNoticeQueue.length }} 条
            </el-tag>
          </div>

          <div class="notice-actions">
            <el-button v-if="currentIndex > 0" @click="prevNotice" class="nav-btn" size="large">
              上一条
            </el-button>

            <el-button
              v-if="currentIndex < unreadNoticeQueue.length - 1"
              type="primary"
              @click="nextNotice"
              class="nav-btn"
              size="large"
            >
              下一条
            </el-button>

            <el-button
              v-else
              type="primary"
              size="large"
              @click="handleConfirmAllRead"
              class="confirm-btn"
            >
              全部标为已读并关闭
            </el-button>
          </div>
        </div>
      </template>
    </el-dialog>
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted, computed } from 'vue'
import { ElMessage, ElNotification } from 'element-plus'
import { useRouter, useRoute } from 'vue-router'
import request from '@/utils/request'
import {
  Briefcase,
  DocumentChecked,
  Collection,
  User,
  OfficeBuilding,
  Money,
  DocumentCopy,
  Stamp,
  Flag,
  Postcard,
  Bell,
  Setting,
  Fold,
  Expand,
  Operation,
  CaretBottom,
  SwitchButton,
  ArrowRight,
  ChatDotRound,
  Notification,
  Promotion,
  Close,
  Warning,
  WarningFilled,
  MagicStick,
  Notebook,
  EditPen,
} from '@element-plus/icons-vue'

const router = useRouter()
const route = useRoute()
const currentUser = ref(localStorage.getItem('username'))
// 侧栏高亮项：独立卷宗详情页归位到「电子卷宗」父级菜单，避免下钻后高亮丢失
const activeMenu = computed(() => {
  const path = route.path
  return path.startsWith('/main/standalone-volume/') ? '/main/volumes' : path
})
const role = localStorage.getItem('role')

const isCollapse = ref(false)
const isMobile = ref(false)
const drawerVisible = ref(false)

const menuTitleMap = {
  '/main/cases': '业务管理',
  '/main/case_review': '业务审核',
  '/main/volumes': '电子卷宗',
  '/main/legal-search': '法律知识库',
  '/main/ai-analysis': '智能分析',
  '/main/complaint-form': '文书要素提取',
  '/main/lawyers': '人员管理',
  '/main/cases/bank_cases': '银行案件',
  '/main/finance': '财务管理',
  '/main/document_template': '文书模板',
  '/main/electronic_seal': '电子用印',
  '/main/party_building': '党建资料',
  '/main/user_profile': '个人信息',
  '/main/reminders': '事项提醒',
  '/main/announcements': '公告中心',
  '/main/admin/settings': '后台管理',
}

// 当前页面标题：优先路由 meta，其次菜单映射表，顶栏与面包屑共用
const pageTitle = computed(() => {
  const path = route.path
  if (path.startsWith('/main/standalone-volume/')) return '电子卷宗详情'
  return route.meta?.title || menuTitleMap[path] || '工作台'
})

// 顶栏日期：律师常按日期核对日程，比纯装饰更有用
const todayLabel = computed(() => {
  const date = new Date()
  const weekday = ['周日', '周一', '周二', '周三', '周四', '周五', '周六'][date.getDay()]
  return `${date.getFullYear()}年${date.getMonth() + 1}月${date.getDate()}日 ${weekday}`
})

const currentBreadcrumbs = computed(() => {
  const path = route.path
  const title = pageTitle.value

  const crumbs = [{ title: '首页', path: '/main/cases' }]

  if (path !== '/main/cases') {
    if (path === '/main/cases/bank_cases') {
      crumbs.push({ title: '业务管理', path: '/main/cases' })
    }
    if (path.startsWith('/main/standalone-volume/')) {
      crumbs.push({ title: '电子卷宗', path: '/main/volumes' })
    }
    crumbs.push({ title, path })
  }

  return crumbs
})

const checkDeviceType = () => {
  const width = window.innerWidth
  if (width < 768) {
    isMobile.value = true
    isCollapse.value = false
  } else if (width >= 768 && width < 992) {
    isMobile.value = false
    isCollapse.value = true
    drawerVisible.value = false
  } else {
    isMobile.value = false
    isCollapse.value = false
    drawerVisible.value = false
  }
}

const toggleMenu = () => {
  if (isMobile.value) {
    drawerVisible.value = !drawerVisible.value
  } else {
    isCollapse.value = !isCollapse.value
  }
}

let permissions = {}
try {
  permissions = JSON.parse(localStorage.getItem('permissions') || '{}')
} catch (e) {
  console.error('解析权限失败', e)
  ElMessage.error('解析权限失败')
}

const hasAdminAccess = computed(() => {
  return role === 'owner' || permissions.can_access_admin === true
})
const hasReviewAccess = computed(() => {
  return role === 'owner' || permissions.can_review_case === true
})

// ===== 侧栏菜单配置（桌面侧栏与移动抽屉共用同一份数据源）=====
// need：权限标识（review=业务审核 / staff=人员管理 / admin=后台管理）
// tag：行内小标签；badge：显示公告未读角标
const menuGroups = [
  {
    title: '业务办理',
    items: [
      { path: '/main/cases', label: '业务管理', icon: Briefcase },
      { path: '/main/cases/bank_cases', label: '银行案件', icon: OfficeBuilding },
      { path: '/main/case_review', label: '业务审核', icon: DocumentChecked, need: 'review' },
      { path: '/main/volumes', label: '电子卷宗', icon: Collection },
    ],
  },
  {
    title: '智能助手',
    items: [
      { path: '/main/legal-search', label: '法律知识库', icon: Notebook },
      { path: '/main/ai-analysis', label: '智能分析', icon: MagicStick, tag: '试运行' },
      { path: '/main/complaint-form', label: '文书要素提取', icon: EditPen, tag: '试运行' },
      { path: '/main/document_template', label: '文书模板', icon: DocumentCopy },
      { path: '/main/electronic_seal', label: '电子用印', icon: Stamp },
    ],
  },
  {
    title: '综合管理',
    items: [
      { path: '/main/finance', label: '财务管理', icon: Money },
      { path: '/main/lawyers', label: '人员管理', icon: User, need: 'staff' },
      { path: '/main/party_building', label: '党建资料', icon: Flag },
      { path: '/main/error-analyses', label: '错误分析', icon: WarningFilled },
      { path: '/main/admin/settings', label: '后台管理', icon: Setting, need: 'admin' },
    ],
  },
  {
    title: '个人中心',
    items: [
      { path: '/main/announcements', label: '公告中心', icon: ChatDotRound, badge: true },
      { path: '/main/reminders', label: '事项提醒', icon: Bell },
      { path: '/main/user_profile', label: '个人信息', icon: Postcard },
    ],
  },
]

// 权限过滤：与原 v-if 判断逐一等价，避免越权显示
const canShowMenu = (item) => {
  if (item.need === 'review') return hasReviewAccess.value
  if (item.need === 'staff') return role === 'owner' || role === 'admin'
  if (item.need === 'admin') return hasAdminAccess.value
  return true
}

// 过滤后仍保留分组结构，空分组自动剔除
const visibleMenuGroups = computed(() =>
  menuGroups
    .map((group) => ({ ...group, items: group.items.filter(canShowMenu) }))
    .filter((group) => group.items.length > 0),
)

const handleCommand = (command) => {
  if (command === 'logout') {
    handleLogout()
  } else if (command === 'profile') {
    router.push('/main/user_profile')
  }
}

const handleLogout = () => {
  const userId = localStorage.getItem('user_id')
  if (userId) {
    localStorage.removeItem(`has_shown_urgent_reminder_${userId}`)
  }

  localStorage.removeItem('token')
  localStorage.removeItem('username')
  localStorage.removeItem('role')
  localStorage.removeItem('userId')
  localStorage.removeItem('user_id')
  localStorage.removeItem('permissions')
  router.push('/')
  ElMessage.success('已退出登录')
}

const checkUrgentReminders = async () => {
  const userId = localStorage.getItem('user_id')
  if (!userId) return

  const reminderKey = `has_shown_urgent_reminder_${userId}`
  if (localStorage.getItem(reminderKey)) {
    return
  }

  try {
    const res = await request.get('/user/profile/reminders', {
      params: { days: 7, limit: 100 },
    })

    let urgentEvents = []
    if (res.data && res.data.items !== undefined) {
      urgentEvents = res.data.items
    } else {
      urgentEvents = res.data || []
    }

    if (urgentEvents.length > 0) {
      const messageHtml = `
        <div class="urgent-wrapper">
          ${urgentEvents
            .map(
              (e) => `
                <div class="urgent-card">
                  <div class="urgent-header">
                    <span class="urgent-type">${e.event_type}</span>
                    <span class="urgent-date">${e.event_date}</span>
                  </div>
                  <div class="urgent-body">
                    <div class="urgent-case">${e.case_number ? e.case_number : e.source === 'custom' ? '自定义日程' : '--'}</div>
                    <div class="urgent-client">${e.client_name ? e.client_name : e.description || '无详细备注'}</div>
                  </div>
                  <div class="urgent-footer">
                    剩余 <span class="urgent-days">${e.days_remaining}</span> 天
                  </div>
                </div>
              `,
            )
            .join('')}
        </div>
      `

      ElNotification({
        title: `⚠ 紧急事项提醒（${urgentEvents.length}）`,
        dangerouslyUseHTMLString: true,
        message: messageHtml,
        duration: 0, // 不自动关闭
        type: 'warning',
        customClass: 'urgent-notification',
        showClose: true,
        onClick: () => {
          router.push('/main/reminders')
        },
      })
    }

    localStorage.setItem(reminderKey, 'true')
  } catch (error) {
    console.error('检查提醒失败', error)
  }
}

// === 公告相关状态（已重构为走马灯序列逻辑） ===
const noticeDialogVisible = ref(false)
const unreadNoticeQueue = ref([])
const currentIndex = ref(0) // 当前浏览的公告索引
const currentNotice = computed(() => unreadNoticeQueue.value[currentIndex.value] || null) // 动态计算当前展示内容
const unreadCount = ref(0) // 菜单角标用
let pollingTimer = null

const formatDate = (dateStr) => {
  if (!dateStr) return ''
  const date = new Date(dateStr)
  return `${date.getFullYear()}-${String(date.getMonth() + 1).padStart(2, '0')}-${String(date.getDate()).padStart(2, '0')} ${String(date.getHours()).padStart(2, '0')}:${String(date.getMinutes()).padStart(2, '0')}`
}

const fetchUnreadCount = async () => {
  try {
    const res = await request.get('/system/announcements/unread/count')
    unreadCount.value = res.data?.count || 0
  } catch (error) {
    // 静默失败，角标不更新
    console.error('获取未读公告数量失败', error)
  }
}

const checkSystemAnnouncements = async () => {
  // 如果弹窗已打开，或者当前页面不在用户的可视层（被隐藏或切到后台），则不发请求
  if (noticeDialogVisible.value || document.hidden) return

  try {
    const res = await request.get('/system/announcements/unread')
    const unreadList = res.data || []
    unreadCount.value = unreadList.length
    if (unreadList.length > 0) {
      unreadNoticeQueue.value = unreadList
      currentIndex.value = 0
      noticeDialogVisible.value = true
    }
  } catch (error) {
    console.error('获取系统未读公告失败', error)
  }
}

// 翻页操作：上一条
const prevNotice = () => {
  if (currentIndex.value > 0) {
    currentIndex.value--
  }
}

// 翻页操作：下一条
const nextNotice = () => {
  if (currentIndex.value < unreadNoticeQueue.value.length - 1) {
    currentIndex.value++
  }
}

// 直接关闭弹窗（不标记已读）
const closeNoticeDialog = () => {
  noticeDialogVisible.value = false
}

// 翻到底部时的操作：全部标记已读
const handleConfirmAllRead = async () => {
  if (!unreadNoticeQueue.value.length) return

  try {
    // 遍历队列中所有未读公告，并发请求标记已读
    const promises = unreadNoticeQueue.value.map((notice) =>
      request.post(`/system/announcements/${notice.id}/read`),
    )
    await Promise.all(promises)
  } catch (e) {
    console.error('批量标记公告已读失败', e)
  }

  // 清空队列并关闭弹窗
  unreadNoticeQueue.value = []
  currentIndex.value = 0
  unreadCount.value = 0
  noticeDialogVisible.value = false
}

onMounted(() => {
  checkUrgentReminders()
  checkSystemAnnouncements()
  fetchUnreadCount()

  // 轮询时间为 5 分钟 (300000 毫秒)
  pollingTimer = setInterval(checkSystemAnnouncements, 300000)

  // 监听页面可见性变化：用户切回标签页时，主动查一次
  document.addEventListener('visibilitychange', () => {
    if (!document.hidden) {
      checkSystemAnnouncements()
      fetchUnreadCount()
    }
  })

  checkDeviceType()
  window.addEventListener('resize', checkDeviceType)
})

onUnmounted(() => {
  window.removeEventListener('resize', checkDeviceType)
  // 移除监听器
  document.removeEventListener('visibilitychange', checkSystemAnnouncements)
  if (pollingTimer) {
    clearInterval(pollingTimer)
  }
})
</script>

<style>
/* 全局样式区域，无 scoped */

/* ==========================================================================
   设计令牌（Design Tokens）
   统一品牌色、中性色、圆角、阴影与动效；同时接管 Element Plus 主色，
   消除「侧栏深蓝 vs 按钮浅蓝」的同屏两套蓝问题。
   ========================================================================== */
:root {
  /* 品牌色阶 */
  --app-primary: #165dff;
  --app-primary-hover: #4080ff;
  --app-primary-active: #0e4bd6;
  --app-accent: #ffb020;

  /* 中性色 */
  --app-bg: #f5f7fb;
  --app-surface: #ffffff;
  --app-text-1: #1f2329;
  --app-text-2: #4e5969;
  --app-text-3: #86909c;
  --app-border: #e9edf5;

  /* 侧栏渐变 */
  --app-sidebar-from: #165dff;
  --app-sidebar-to: #0f47cf;

  /* 形状与层级 */
  --app-radius-lg: 14px;
  --app-radius-md: 10px;
  --app-radius-sm: 6px;
  --app-shadow-sm:
    0 1px 2px rgba(16, 24, 40, 0.04),
    0 1px 3px rgba(16, 24, 40, 0.06);
  --app-shadow-md: 0 4px 12px rgba(16, 24, 40, 0.06);

  /* 动效 */
  --app-ease: cubic-bezier(0.4, 0, 0.2, 1);
  --app-duration: 200ms;

  /* 交互与装饰色 */
  --app-hover-soft: rgba(22, 93, 255, 0.08);
  --app-menu-active-bg: #ffffff;
  --app-menu-active-color: var(--app-primary);

  /* 接管 Element Plus 主色 */
  --el-color-primary: var(--app-primary);
  --el-color-primary-light-3: #5585ff;
  --el-color-primary-light-5: #8aaaff;
  --el-color-primary-light-7: #bfd0ff;
  --el-color-primary-light-8: #d6e1ff;
  --el-color-primary-light-9: #edf2ff;
  --el-color-primary-dark-2: var(--app-primary-active);
}

/* 优化后的通知整体样式，保留深度适配移动端 */
.urgent-notification {
  position: fixed !important;
  top: 50% !important;
  left: 50% !important;
  transform: translate(-50%, -50%) scale(1);
  margin: 0 !important;
  z-index: 3000 !important;

  background: linear-gradient(135deg, #ffffff, #fafdff) !important;
  border: 1px solid #eef2f7 !important;
  border-radius: 16px !important;
  box-shadow: 0 24px 56px rgba(0, 0, 0, 0.16) !important;
  max-width: 480px;
  width: 90%; /* 移动端自适应宽度 */
  padding: 24px 28px !important;
  animation: fadeInScale 0.35s cubic-bezier(0.25, 0.8, 0.25, 1);
}

@keyframes fadeInScale {
  from {
    opacity: 0;
    transform: translate(-50%, -48%) scale(0.95);
  }
  to {
    opacity: 1;
    transform: translate(-50%, -50%) scale(1);
  }
}

.urgent-wrapper {
  max-height: 380px;
  overflow-y: auto;
  padding-right: 8px;
  margin-top: 10px;
}

/* 自定义紧急提醒滚动条 */
.urgent-wrapper::-webkit-scrollbar {
  width: 6px;
}
.urgent-wrapper::-webkit-scrollbar-thumb {
  background: #dcdfe6;
  border-radius: 3px;
}

.urgent-card {
  background: #ffffff;
  border-radius: 12px;
  padding: 14px 16px;
  margin-bottom: 14px;
  border: 1px solid #eef2f7;
  transition: all 0.25s ease;
}

.urgent-card:hover {
  transform: translateY(-3px);
  box-shadow: 0 8px 20px rgba(22, 93, 255, 0.15);
}

.urgent-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 6px;
}

.urgent-type {
  background: #ffecec;
  color: #f56c6c;
  font-weight: 600;
  font-size: 13px;
  padding: 2px 8px;
  border-radius: 20px;
}

.urgent-date {
  font-size: 12px;
  color: #909399;
}

.urgent-body {
  margin-bottom: 8px;
}

.urgent-case {
  font-weight: 600;
  font-size: 14px;
  color: #303133;
}

.urgent-client {
  font-size: 13px;
  color: #606266;
  margin-top: 2px;
}

.urgent-footer {
  font-size: 12px;
  color: #e6a23c;
}

.urgent-days {
  font-size: 14px;
  font-weight: bold;
  color: #f56c6c;
}

/* 抽屉无内边距样式覆盖 */
.mobile-drawer .el-drawer__body {
  padding: 0;
  background: linear-gradient(180deg, var(--app-sidebar-from) 0%, var(--app-sidebar-to) 100%);
  display: flex;
  flex-direction: column;
}

/* --- 高级系统公告弹窗样式保留自适应 --- */
.premium-notice-dialog {
  border-radius: 16px !important;
  overflow: hidden;
  box-shadow: 0 24px 64px rgba(0, 0, 0, 0.2) !important;
  width: 650px !important;
  max-width: 92vw !important; /* 核心：限制最大宽度供移动端适配 */
}

.premium-notice-dialog .el-dialog__header {
  padding: 0 !important;
  margin: 0 !important;
}

.premium-notice-dialog .el-dialog__body {
  padding: 0 !important;
}

.notice-header {
  padding: 30px 20px 20px;
  background: linear-gradient(135deg, #f4f7ff 0%, #ffffff 100%);
  text-align: center;
  position: relative;
  border-bottom: 1px solid #ebeef5;
}

.notice-close-btn {
  position: absolute !important;
  top: 12px;
  right: 12px;
  z-index: 10;
  color: #909399 !important;
  transition: all 0.25s ease;
}
.notice-close-btn:hover {
  color: #303133 !important;
  background-color: rgba(0, 0, 0, 0.06) !important;
  transform: rotate(90deg);
}

.notice-icon-wrapper {
  width: 56px;
  height: 56px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 28px;
  margin: 0 auto 15px;
  color: #fff;
}
.notice-icon-wrapper.update_log {
  background: linear-gradient(135deg, #85d655, #67c23a);
  box-shadow: 0 8px 16px rgba(103, 194, 58, 0.3);
}
.notice-icon-wrapper.general_notice {
  background: linear-gradient(135deg, #4080ff, #165dff);
  box-shadow: 0 8px 16px rgba(22, 93, 255, 0.3);
}
.notice-icon-wrapper.case_review {
  background: linear-gradient(135deg, #f6a742, #e6a23c);
  box-shadow: 0 8px 16px rgba(230, 162, 60, 0.35);
}

.notice-title {
  font-size: 22px;
  font-weight: 600;
  color: #303133;
  margin: 0;
}

.notice-version {
  position: absolute;
  top: 20px;
  right: 20px;
  background: #e1eaff;
  color: #165dff;
  padding: 4px 10px;
  border-radius: 12px;
  font-size: 12px;
  font-weight: bold;
}

.notice-body {
  padding: 24px 30px;
}

.notice-subtitle {
  font-size: 18px;
  color: #303133;
  margin-top: 0;
  margin-bottom: 12px;
  text-align: center;
}

.notice-meta {
  display: flex;
  justify-content: center;
  gap: 20px;
  font-size: 13px;
  color: #909399;
}

.rich-text-notice-content {
  max-height: 40vh;
  overflow-y: auto;
  overflow-x: hidden;
  padding: 10px 10px 10px 0;
  color: #303133;
  line-height: 1.8;
  font-size: 15px;
}

/* 彻底解决富文本内部图片溢出弹窗的问题 */
.rich-text-notice-content img,
.rich-text-notice-content video,
.rich-text-notice-content iframe {
  max-width: 100% !important;
  height: auto !important;
  border-radius: 8px;
  margin: 10px auto;
  display: block;
  object-fit: contain;
}

.rich-text-notice-content p {
  margin: 10px 0;
}
.rich-text-notice-content h1,
.rich-text-notice-content h2,
.rich-text-notice-content h3 {
  margin: 15px 0 10px;
  color: #1f2329;
}

/* 自定义滚动条 */
.rich-text-notice-content::-webkit-scrollbar {
  width: 6px;
}
.rich-text-notice-content::-webkit-scrollbar-thumb {
  background: #dcdfe6;
  border-radius: 3px;
}

.notice-footer {
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 0 24px 24px;
}

.notice-progress {
  margin-bottom: 16px;
}

.notice-actions {
  display: flex;
  gap: 15px;
  justify-content: center;
  width: 100%;
}

.nav-btn {
  width: 120px;
  border-radius: 20px;
  font-weight: bold;
}

.confirm-btn {
  flex: 1;
  max-width: 260px;
  border-radius: 20px;
  font-weight: bold;
  background: linear-gradient(135deg, #165dff, #4080ff) !important;
  border: none !important;
  box-shadow: 0 4px 12px rgba(22, 93, 255, 0.3) !important;
  color: #fff !important;
  transition: all 0.3s ease;
}

.confirm-btn:hover {
  box-shadow: 0 6px 16px rgba(22, 93, 255, 0.4) !important;
  transform: translateY(-2px);
}

/* 针对公告弹窗的专属移动端优化 */
@media (max-width: 768px) {
  .notice-body {
    padding: 20px;
  }
  .notice-meta {
    flex-direction: column;
    align-items: center;
    gap: 8px;
  }
  .notice-version {
    top: 8px;
    right: 40px;
    padding: 4px 8px;
    font-size: 12px;
  }
  .notice-close-btn {
    top: 6px !important;
    right: 6px !important;
  }
  .rich-text-notice-content {
    max-height: 55vh;
  }
  .notice-actions {
    flex-direction: row;
  }
  .nav-btn {
    flex: 1;
    width: auto;
  }
}
</style>

<style scoped>
/* ====== 布局骨架 ====== */
.dashboard-container {
  display: flex;
  flex-direction: column;
  height: 100vh;
  background-color: var(--app-bg);
}

/* ====== 顶栏：白底细描边，与深色侧栏拉开层次 ====== */
.top-bar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  height: 60px;
  flex-shrink: 0;
  padding: 0 20px 0 12px;
  /* 磨砂玻璃：半透明冷白底，让页面底色透出极淡的灰蓝，与下方内容区拉开材质差异 */
  background-color: rgba(248, 250, 254, 0.72);
  -webkit-backdrop-filter: blur(18px) saturate(165%);
  backdrop-filter: blur(18px) saturate(165%);
  /* 上层是分形噪声颗粒（磨砂感的来源），下层是上缘受光带 */
  background-image:
    url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='140' height='140'%3E%3Cfilter id='grain'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.85' numOctaves='3' stitchTiles='stitch'/%3E%3CfeColorMatrix type='saturate' values='0'/%3E%3C/filter%3E%3Crect width='140' height='140' filter='url(%23grain)' opacity='0.09'/%3E%3C/svg%3E"),
    linear-gradient(
      180deg,
      rgba(255, 255, 255, 0.7) 0%,
      rgba(255, 255, 255, 0) 46%
    );
  background-size:
    140px 140px,
    auto;
  /* 玻璃厚度：顶部内高光、底部内暗边；最外层一道柔和投影让玻璃板“浮”在内容之上 */
  box-shadow:
    inset 0 1px 0 rgba(255, 255, 255, 0.9),
    inset 0 -1px 0 rgba(16, 24, 40, 0.05),
    0 4px 12px -4px rgba(16, 24, 40, 0.1);
  color: var(--app-text-1);
  z-index: 10;
  position: relative;
}

/* 顶部品牌渐变细线：左端实色、向右淡出，几乎不抢注意力但打破纯白 */
.top-bar::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 2px;
  background: linear-gradient(
    90deg,
    var(--app-primary) 0%,
    #4d8bff 18%,
    rgba(22, 93, 255, 0.26) 46%,
    rgba(22, 93, 255, 0) 82%
  );
}

/* 微线性边框：1px 渐变线替代实色 border，左端带一点品牌蓝、向右淡成中性灰 */
.top-bar::after {
  content: '';
  position: absolute;
  left: 0;
  right: 0;
  bottom: 0;
  height: 1px;
  background: linear-gradient(
    90deg,
    rgba(22, 93, 255, 0.34) 0%,
    rgba(22, 93, 255, 0.14) 18%,
    rgba(16, 24, 40, 0.16) 46%,
    rgba(16, 24, 40, 0.12) 100%
  );
  pointer-events: none;
}

.left-section {
  display: flex;
  align-items: center;
  gap: 12px;
  flex: 1 1 auto;
  min-width: 0;
}

/* 折叠按钮：使用 button 语义，保留键盘可达性 */
.toggle-btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 36px;
  height: 36px;
  flex-shrink: 0;
  padding: 0;
  border: none;
  border-radius: var(--app-radius-md);
  background: transparent;
  color: var(--app-text-2);
  font-size: 19px;
  cursor: pointer;
  transition:
    background-color var(--app-duration) var(--app-ease),
    color var(--app-duration) var(--app-ease);
}
.toggle-btn:hover {
  background-color: var(--app-hover-soft);
  color: var(--app-primary);
}
.toggle-btn:focus-visible {
  outline: 2px solid var(--app-primary);
  outline-offset: 1px;
}

.logo-section {
  display: flex;
  align-items: center;
}
.logo-image {
  height: 34px;
  object-fit: contain;
}
/* 白底 logo 图压在带花纹的白栏上会露出一块死白的方块，
   用 multiply 让白色与底色相乘自动“透”出花纹，红色标志只轻微加深 */
.logo-section .logo-image {
  mix-blend-mode: multiply;
}

/* logo 与页面标题之间的竖分隔线 */
.brand-divider {
  width: 1px;
  height: 18px;
  flex-shrink: 0;
  background-color: var(--app-border);
}

/* 顶栏当前页面标题 */
.page-title {
  font-size: 15px;
  font-weight: 600;
  color: var(--app-text-1);
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

/* ====== 顶栏右侧用户区 ====== */
.user-section {
  display: flex;
  align-items: center;
  justify-content: flex-end;
  gap: 4px;
  flex: 1 1 auto;
}

/* 顶栏日期（右侧，与公告铃铛之间用细分隔线断开） */
.top-date {
  margin-right: 4px;
  padding-right: 12px;
  border-right: 1px solid var(--app-border);
  color: var(--app-text-3);
  font-size: 12px;
  white-space: nowrap;
}

/* ====== 顶栏图标按钮（公告快捷入口） ====== */
.icon-btn {
  position: relative;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 36px;
  height: 36px;
  padding: 0;
  border: none;
  border-radius: 50%;
  background: transparent;
  color: var(--app-text-2);
  font-size: 18px;
  cursor: pointer;
  transition:
    background-color var(--app-duration) var(--app-ease),
    color var(--app-duration) var(--app-ease);
}
.icon-btn:hover {
  background-color: var(--app-hover-soft);
  color: var(--app-primary);
}
.icon-btn:focus-visible {
  outline: 2px solid var(--app-primary);
  outline-offset: 1px;
}
.icon-btn__badge {
  position: absolute;
  top: 3px;
  right: 2px;
  box-sizing: border-box;
  min-width: 16px;
  height: 16px;
  padding: 0 4px;
  border-radius: 8px;
  background-color: #f56c6c;
  color: #fff;
  font-size: 10px;
  font-weight: 600;
  line-height: 16px;
  text-align: center;
  box-shadow: 0 0 0 2px var(--app-surface);
}
.user-dropdown-link {
  display: flex;
  align-items: center;
  cursor: pointer;
  padding: 4px 8px 4px 4px;
  border-radius: 999px;
  color: var(--app-text-1);
  transition: background-color var(--app-duration) var(--app-ease);
}
.user-dropdown-link:hover {
  background-color: var(--app-hover-soft);
}
.user-avatar {
  margin-right: 8px;
  flex-shrink: 0;
  background: linear-gradient(135deg, var(--app-primary-hover), var(--app-primary)) !important;
  color: #fff !important;
  font-weight: 600;
}
.username {
  font-size: 14px;
  font-weight: 500;
  margin-right: 4px;
  color: var(--app-text-1);
  max-width: 120px;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}
.logout-item {
  color: #f56c6c;
}
.logout-item:hover {
  background-color: #fef0f0 !important;
  color: #f56c6c !important;
}

/* ====== 主体 ====== */
.main-content {
  display: flex;
  flex: 1;
  min-height: 0;
  overflow: hidden;
}

/* ====== 侧栏：品牌蓝渐变 + 胶囊高亮 ====== */
.sidebar {
  height: 100%;
  flex-shrink: 0;
  border-right: none;
  padding: 6px 0 12px;
  background: linear-gradient(180deg, var(--app-sidebar-from) 0%, var(--app-sidebar-to) 100%);
  overflow-y: auto;
  overflow-x: hidden;
  /* 接管 Element Plus 菜单变量，替代模板里的 background-color 等属性 */
  --el-menu-bg-color: transparent;
  --el-menu-text-color: rgba(255, 255, 255, 0.78);
  --el-menu-active-color: #ffffff;
  --el-menu-hover-bg-color: rgba(255, 255, 255, 0.12);
  --el-menu-item-height: 38px;
}
.sidebar:not(.el-menu--collapse) {
  width: 232px;
}

/* 分组标题：折叠时隐藏 */
.menu-group-title {
  padding: 12px 22px 4px;
  font-size: 11px;
  font-weight: 600;
  letter-spacing: 0.08em;
  color: rgba(255, 255, 255, 0.46);
  white-space: nowrap;
  overflow: hidden;
}
.sidebar.el-menu--collapse .menu-group-title {
  display: none;
}

/* 菜单项：圆角胶囊 */
:deep(.el-menu-item) {
  height: 38px;
  line-height: 38px;
  margin: 1px 10px;
  padding: 0 12px !important;
  border-radius: var(--app-radius-md);
  font-size: 14px;
  transition:
    background-color var(--app-duration) var(--app-ease),
    color var(--app-duration) var(--app-ease);
}
:deep(.el-menu-item .el-icon) {
  width: 18px;
  margin-right: 10px;
  font-size: 18px;
  flex-shrink: 0;
}
:deep(.el-menu-item.is-active) {
  background-color: var(--app-menu-active-bg) !important;
  color: var(--app-menu-active-color) !important;
  font-weight: 600;
  box-shadow: 0 4px 12px rgba(6, 40, 120, 0.18);
}
:deep(.el-menu-item.is-active .el-icon) {
  color: var(--app-menu-active-color);
}

/* 折叠态：图标居中；Element Plus 会把菜单项文字色重置为深灰，
   在蓝色渐变上几乎不可见，因此显式指定为白色系 */
:deep(.el-menu--collapse .el-menu-item) {
  margin: 1px 8px;
  padding: 0 !important;
  justify-content: center;
  color: rgba(255, 255, 255, 0.85);
}
:deep(.el-menu--collapse .el-menu-item .el-menu-tooltip__trigger) {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 100%;
  height: 100%;
}
:deep(.el-menu--collapse .el-menu-item .el-icon) {
  width: auto;
  margin-right: 0;
  font-size: 19px;
  color: inherit;
}

/* 菜单文字与行内标签 */
.menu-label {
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}
.menu-tag {
  margin-left: 6px;
  padding: 0 5px;
  height: 17px;
  line-height: 16px;
  font-size: 10px;
  font-style: normal;
  color: #ffe3a3;
  background-color: rgba(255, 210, 92, 0.16);
  border: 1px solid rgba(255, 210, 92, 0.32);
  border-radius: 4px;
  flex-shrink: 0;
}

/* ====== 移动端抽屉侧栏 ====== */
.mobile-sidebar {
  border-right: none;
  flex: 1;
  overflow-y: auto;
  padding: 6px 0 12px;
  --el-menu-bg-color: transparent;
  --el-menu-text-color: rgba(255, 255, 255, 0.78);
  --el-menu-active-color: #ffffff;
  --el-menu-hover-bg-color: rgba(255, 255, 255, 0.12);
  --el-menu-item-height: 38px;
}
.drawer-logo {
  height: 60px;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
  border-bottom: 1px solid rgba(255, 255, 255, 0.12);
  padding: 0 15px;
}
.mobile-drawer-logo {
  height: 32px;
}

/* ====== 内容区 ====== */
.content-area {
  flex: 1;
  min-width: 0;
  display: flex;
  flex-direction: column;
  padding: 16px 20px 20px;
  overflow-y: auto;
  box-sizing: border-box;
}

.breadcrumb-container {
  margin-bottom: 12px;
  padding: 0 2px;
}
:deep(.el-breadcrumb__inner),
:deep(.el-breadcrumb__inner a) {
  color: var(--app-text-3);
  font-weight: 500;
  transition: color var(--app-duration) var(--app-ease);
}
:deep(.el-breadcrumb__inner a:hover) {
  color: var(--app-primary);
}
:deep(.el-breadcrumb__item:last-child .el-breadcrumb__inner) {
  color: var(--app-text-1);
  font-weight: 600;
}

.content-wrapper {
  flex: 1 0 auto;
  background-color: var(--app-surface);
  border: 1px solid var(--app-border);
  border-radius: var(--app-radius-lg);
  box-shadow: var(--app-shadow-sm);
  padding: 20px;
  box-sizing: border-box;
  overflow-x: hidden;
}

/* ====== 路由切换：轻微上浮淡入，替代左右推屏 ====== */
.fade-transform-leave-active,
.fade-transform-enter-active {
  transition:
    opacity 220ms var(--app-ease),
    transform 220ms var(--app-ease);
}
.fade-transform-enter-from {
  opacity: 0;
  transform: translateY(6px);
}
.fade-transform-leave-to {
  opacity: 0;
  transform: translateY(-6px);
}

/* ====== 侧栏滚动条（细窄、低对比，避免打断蓝色渐变） ====== */
.sidebar::-webkit-scrollbar,
.mobile-sidebar::-webkit-scrollbar {
  width: 4px;
}
.sidebar::-webkit-scrollbar-thumb,
.mobile-sidebar::-webkit-scrollbar-thumb {
  background: rgba(255, 255, 255, 0.22);
  border-radius: 4px;
}
.sidebar::-webkit-scrollbar-thumb:hover,
.mobile-sidebar::-webkit-scrollbar-thumb:hover {
  background: rgba(255, 255, 255, 0.35);
}
.sidebar::-webkit-scrollbar-track,
.mobile-sidebar::-webkit-scrollbar-track {
  background: transparent;
}

/* 菜单未读角标 */
.menu-badge {
  margin-left: 8px;
}
.menu-badge :deep(.el-badge__content) {
  font-size: 11px;
  height: 18px;
  line-height: 18px;
  padding: 0 5px;
  border: none;
}

@media (max-width: 768px) {
  .top-bar {
    padding: 0 12px;
  }
  .left-section {
    gap: 8px;
  }
  .toggle-btn {
    width: 34px;
    height: 34px;
    margin-right: 0;
  }
  .page-title {
    font-size: 15px;
  }
  .icon-btn {
    width: 34px;
    height: 34px;
  }
  .content-area {
    padding: 10px;
  }
  .content-wrapper {
    padding: 14px;
    border-radius: var(--app-radius-md);
  }
}
</style>
