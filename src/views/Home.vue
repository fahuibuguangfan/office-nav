<template>
  <div class="home">
    <header class="header">
      <div class="controls">
        <SearchDropdown
          :links="searchableLinks"
          @select="handleQuickSelect"
          @search="handleSearch"
          class="search"
        />

        <a-radio-group v-model:value="store.viewMode" button-style="solid">
          <a-radio-button value="grid">卡片</a-radio-button>
          <a-radio-button value="list">列表</a-radio-button>
        </a-radio-group>

        <a-checkbox v-model:checked="store.showHidden">
          显示隐藏项
        </a-checkbox>

        <a-button
          :type="store.batchMode ? 'primary' : 'default'"
          @click="toggleBatchMode"
        >
          {{ store.batchMode ? '退出批量编辑' : '批量编辑' }}
        </a-button>

        <template v-if="store.batchMode && store.selectedUrls.size > 0">
          <a-button @click="handleBatchHide">
            隐藏已选 ({{ store.selectedUrls.size }})
          </a-button>
          <a-button @click="handleBatchShow">
            显示已选 ({{ store.selectedUrls.size }})
          </a-button>
        </template>

        <a-button @click="showLocalModal = true">
          本地服务
        </a-button>

        <a-dropdown>
          <a-button>
            配置
            <DownOutlined />
          </a-button>
          <template #overlay>
            <a-menu @click="handleConfigMenu">
              <a-menu-item key="export">
                <ExportOutlined /> 导出配置
              </a-menu-item>
              <a-menu-item key="import">
                <ImportOutlined /> 导入配置
              </a-menu-item>
              <a-menu-item key="checkUpdate">
                <CheckCircleOutlined /> 检查更新
              </a-menu-item>
            </a-menu>
          </template>
        </a-dropdown>

        <a-button type="primary" :loading="store.loading" @click="handleRefresh">
          更新数据
        </a-button>
      </div>
    </header>

    <div class="content">
      <!-- 本地服务分组 -->
      <div v-if="store.localGroups.length > 0" class="local-section">
        <div v-for="group in filteredLocalGroups" :key="'local-' + group.name" class="group">
          <h3 class="group-title local-title">
            {{ group.name }} ({{ group.links.length }})
            <a-tag color="green" class="local-tag">本地</a-tag>
          </h3>
          <div class="cards">
            <ProjectCard
              v-for="item in groupByOrigin(group.links)"
              :key="item.type === 'project' ? item.project!.key : item.link!.url"
              :project="item.type === 'project' ? item.project! : singleToProject(item.link!)"
              :highlight="filterQuery"
            />
          </div>
        </div>
      </div>

      <div v-if="store.viewMode === 'grid'" class="grid-view">
        <div v-for="group in filteredGroups" :key="group.name" class="group">
          <h3 class="group-title">{{ group.name }} ({{ group.links.length }})</h3>
          <div class="cards">
            <ProjectCard
              v-for="item in groupByOrigin(group.links)"
              :key="item.type === 'project' ? item.project!.key : item.link!.url"
              :project="item.type === 'project' ? item.project! : singleToProject(item.link!)"
              :highlight="filterQuery"
            />
          </div>
        </div>
      </div>

      <div v-else class="list-view">
        <div class="list-header">
          <span class="list-count">
            显示 {{ filteredLinks.length }} / {{ store.links.length }} 条
          </span>
        </div>
        <div v-for="group in filteredGroups" :key="group.name" class="group list-group">
          <h3 class="group-title">{{ group.name }} ({{ group.links.length }})</h3>
          <NavList :links="group.links" :highlight="filterQuery" />
        </div>
      </div>
    </div>

    <footer class="footer">
      <span>共 {{ store.links.length + store.localLinks.length }} 个服务（本地 {{ store.localLinks.length }}）</span>
      <span v-if="store.updatedAt">
        更新时间：{{ formatTime(store.updatedAt) }}
      </span>
      <span>来源：{{ store.sourceUrl }}</span>
    </footer>

    <TauriUpdateModal v-model:open="showUpdateModal" />
    <LocalLinksModal v-model:open="showLocalModal" />
  </div>
</template>

<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'
import { message, Modal } from 'ant-design-vue'
import { DownOutlined, ExportOutlined, ImportOutlined, CheckCircleOutlined } from '@ant-design/icons-vue'
import { open } from '@tauri-apps/plugin-shell'
import { save as saveDialog, open as openDialog } from '@tauri-apps/plugin-dialog'
import { useNavStore } from '../stores/nav'
import type { NavLink } from '../api/data'
import { exportConfig, importConfig } from '../api/local'
import { getGlobalConfig } from '../api/config'
import SearchDropdown from '../components/SearchDropdown.vue'
import NavList from '../components/NavList.vue'
import ProjectCard from '../components/ProjectCard.vue'
import TauriUpdateModal from '../components/TauriUpdateModal.vue'
import LocalLinksModal from '../components/LocalLinksModal.vue'
import { pinyinMatch } from '../utils/pinyin'
import { groupByOrigin, splitOrigin, type OriginGroup } from '../utils/origin'
import dayjs from 'dayjs'

const store = useNavStore()
const filterQuery = ref('')
const showUpdateModal = ref(false)
const showLocalModal = ref(false)
// 版本更新地址：从全局配置读取，默认用 GitHub raw；请求失败后端自动回退 Fastly CDN
const updateUrl = ref('https://raw.githubusercontent.com/fahuibuguangfan/office-nav/master/public/app-version.json')

onMounted(async () => {
  // 加载全局配置
  try {
    const config = await getGlobalConfig()
    if (config.update_url) {
      updateUrl.value = config.update_url
    }
  } catch (error) {
    console.error('加载全局配置失败:', error)
  }

  await store.loadCache()
  // 如果没有缓存数据，自动刷新一次
  if (store.links.length === 0) {
    await store.refresh()
  }

  // 应用启动时自动检查更新（静默检查，仅当有新版本时提示）
  await checkUpdateOnStartup()
})

// 处理搜索输入
function handleSearch(query: string) {
  filterQuery.value = query
}

// 筛选后的链接列表
const filteredLinks = computed(() => {
  const visibleLinks = store.visibleLinks
  if (!filterQuery.value.trim()) return visibleLinks

  const q = filterQuery.value.toLowerCase()
  return visibleLinks.filter(link => {
    return pinyinMatch(link.name, q) ||
           link.url.toLowerCase().includes(q) ||
           link.group.toLowerCase().includes(q)
  })
})

// 搜索下拉框的数据源：始终排除隐藏项（不受"显示隐藏项"开关影响）
const searchableLinks = computed(() =>
  store.linksWithHidden.filter(link => !link.hidden)
)

// 筛选后的分组
const filteredGroups = computed(() => {
  if (!filterQuery.value.trim()) return store.groups

  const links = filteredLinks.value
  const map = new Map<string, NavLink[]>()

  for (const link of links) {
    const group = link.group || '未分组'
    if (!map.has(group)) {
      map.set(group, [])
    }
    map.get(group)!.push(link)
  }

  return Array.from(map.entries()).map(([name, links]) => ({ name, links }))
})

// 筛选后的本地分组
const filteredLocalGroups = computed(() => {
  const visibleLinks = store.visibleLocalLinks
  if (!filterQuery.value.trim()) return store.localGroups

  const q = filterQuery.value.toLowerCase()
  const links = visibleLinks.filter(link =>
    pinyinMatch(link.name, q) ||
    link.url.toLowerCase().includes(q) ||
    link.group.toLowerCase().includes(q)
  )
  const map = new Map<string, NavLink[]>()
  for (const link of links) {
    const group = link.group || '未分组'
    if (!map.has(group)) {
      map.set(group, [])
    }
    map.get(group)!.push(link)
  }
  return Array.from(map.entries()).map(([name, links]) => ({ name, links }))
})

// 单条链接转为入口数=1的项目结构，统一样式
function singleToProject(link: NavLink): OriginGroup {
  const { key, name } = splitOrigin(link.url)
  return {
    key,
    name,
    links: [link]
  }
}

// 配置菜单（导出/导入/检查更新）
async function handleConfigMenu({ key }: { key: string | number }) {
  if (key === 'export') {
    await handleExportConfig()
  } else if (key === 'import') {
    await handleImportConfig()
  } else if (key === 'checkUpdate') {
    showUpdateModal.value = true
  }
}

// 导出配置
async function handleExportConfig() {
  try {
    const path = await saveDialog({
      title: '导出配置',
      defaultPath: `office-nav-config-${dayjs().format('YYYYMMDD-HHmmss')}.json`,
      filters: [{ name: 'JSON', extensions: ['json'] }],
    })
    if (!path) return

    const saved = await exportConfig(path)
    message.success(`配置已导出到：${saved}`)
  } catch (e: any) {
    console.error('导出配置失败:', e)
    message.error(`导出失败: ${e?.message ?? e}`)
  }
}

// 导入配置（导入后重新加载本地数据）
async function handleImportConfig() {
  try {
    const selected = await openDialog({
      title: '导入配置',
      multiple: false,
      filters: [{ name: 'JSON', extensions: ['json'] }],
    })
    if (!selected) return

    Modal.confirm({
      title: '确认导入配置',
      content: '导入将覆盖同名的备注、上传配置和本地服务，远程导航数据不受影响。是否继续？',
      okText: '确认导入',
      cancelText: '取消',
      async onOk() {
        try {
          const count = await importConfig(selected)
          message.success(`已导入 ${count} 项配置`)
          // 重新加载（本地链接等可能已被导入更新）
          await store.loadCache()
        } catch (e: any) {
          message.error(`导入失败: ${e?.message ?? e}`)
        }
      },
    })
  } catch (e: any) {
    if (String(e).includes('用户取消') || String(e).includes('cancel')) return
    console.error('导入配置失败:', e)
    message.error(`导入失败: ${e?.message ?? e}`)
  }
}

// 快速选择处理
async function handleQuickSelect(link: NavLink) {
  try {
    // 使用 Tauri shell 插件打开链接
    await open(link.url)
    message.success(`已打开：${link.name}`)
  } catch (error) {
    console.error('打开链接失败:', error)
    message.error('打开链接失败')
  }
}

// 批量编辑模式切换
function toggleBatchMode() {
  store.batchMode = !store.batchMode
  if (!store.batchMode) {
    store.selectedUrls.clear()
  }
}

// 批量隐藏
async function handleBatchHide() {
  const urls = Array.from(store.selectedUrls)
  // 区分远程和本地链接
  const remoteUrls = urls.filter(url =>
    store.linksWithHidden.some(link => link.url === url)
  )
  const localUrls = urls.filter(url =>
    store.localLinks.some(link => link.url === url)
  )

  try {
    if (remoteUrls.length) await store.batchHideRemote(remoteUrls)
    if (localUrls.length) await store.batchToggleLocal(localUrls, true)

    store.selectedUrls.clear()
    message.success(`已隐藏 ${urls.length} 项`)
  } catch (error) {
    console.error('批量隐藏失败:', error)
    message.error('批量隐藏失败')
  }
}

// 批量显示
async function handleBatchShow() {
  const urls = Array.from(store.selectedUrls)
  const remoteUrls = urls.filter(url =>
    store.linksWithHidden.some(link => link.url === url)
  )
  const localUrls = urls.filter(url =>
    store.localLinks.some(link => link.url === url)
  )

  try {
    if (remoteUrls.length) await store.batchShowRemote(remoteUrls)
    if (localUrls.length) await store.batchToggleLocal(localUrls, false)

    store.selectedUrls.clear()
    message.success(`已显示 ${urls.length} 项`)
  } catch (error) {
    console.error('批量显示失败:', error)
    message.error('批量显示失败')
  }
}

// 刷新数据处理
async function handleRefresh() {
  const result = await store.refresh()
  if (result.success) {
    message.success(result.message)
  } else {
    message.error(result.message)
  }
}

// 应用启动时静默检查更新
async function checkUpdateOnStartup() {
  try {
    const { invoke } = await import('@tauri-apps/api/core')

    // 获取当前版本和最新版本信息
    const currentVersion = await invoke<string>('get_current_version')
    const versionInfo = await invoke<any>('fetch_app_version_info', { url: updateUrl.value })

    // 比较版本
    const compareResult = await invoke<number>('compare_versions', {
      current: currentVersion,
      latest: versionInfo.version
    })

    // 如果有新版本，显示更新弹窗
    if (compareResult < 0) {
      showUpdateModal.value = true
    }
  } catch (error) {
    // 静默失败，不打扰用户
    console.log('启动时检查更新失败:', error)
  }
}

function formatTime(timestamp: number) {
  return dayjs(timestamp * 1000).format('YYYY-MM-DD HH:mm:ss')
}
</script>

<style scoped>
.home {
  height: 100vh;
  display: flex;
  flex-direction: column;
  overflow: hidden;
}

.header {
  background: var(--bg-elevated);
  padding: 16px 24px;
  border-bottom: 1px solid var(--border-color);
  position: sticky;
  top: 0;
  z-index: 100;
}

.controls {
  display: flex;
  gap: 12px;
  align-items: center;
}

.search {
  flex: 1;
  max-width: 500px;
}

.content {
  flex: 1;
  padding: 24px;
  overflow-y: auto;
}

.grid-view .group {
  margin-bottom: 32px;
}

.group-title {
  font-size: 16px;
  font-weight: 600;
  margin: 0 0 16px 0;
  color: var(--text-primary);
}

.local-section {
  margin-bottom: 32px;
  padding-bottom: 8px;
  border-bottom: 1px dashed var(--border-color);
}

.local-title {
  display: flex;
  align-items: center;
  gap: 8px;
}

.local-tag {
  font-weight: 400;
}

.cards {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: 16px;
}

.list-view {
  .list-header {
    margin-bottom: 12px;
    display: flex;
    justify-content: flex-end;
  }

  .list-count {
    font-size: 13px;
    color: var(--text-tertiary);
  }

  .list-group {
    margin-bottom: 24px;
  }

  .list-group + .list-group {
    margin-top: 8px;
  }
}

.footer {
  background: var(--bg-elevated);
  padding: 12px 24px;
  border-top: 1px solid var(--border-color);
  display: flex;
  gap: 24px;
  font-size: 13px;
  color: var(--text-secondary);
}
</style>
