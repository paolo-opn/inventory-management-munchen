<template>
  <aside class="sidebar" :class="{ collapsed }">
    <!-- Brand -->
    <div class="sidebar-brand">
      <div class="brand-icon">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round">
          <path d="M19 11H5m14 0a2 2 0 012 2v6a2 2 0 01-2 2H5a2 2 0 01-2-2v-6a2 2 0 012-2m14 0V9a2 2 0 00-2-2M5 11V9a2 2 0 012-2m0 0V5a2 2 0 012-2h6a2 2 0 012 2v2M7 7h10" />
        </svg>
      </div>
      <!-- hide brand text in collapsed mode -->
      <div class="brand-text" v-show="!collapsed">
        <div class="brand-name">{{ t('nav.companyName') }}</div>
        <div class="brand-sub">{{ t('nav.subtitle') }}</div>
      </div>
      <!-- toggle button — right side when expanded, centred when collapsed -->
      <button class="collapse-btn" @click="toggleCollapsed" :title="collapsed ? 'Expand sidebar' : 'Collapse sidebar'">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
          <!-- chevron-left when expanded, chevron-right when collapsed -->
          <path :d="collapsed ? 'M9 18l6-6-6-6' : 'M15 18l-6-6 6-6'" />
        </svg>
      </button>
    </div>

    <!-- Nav -->
    <nav class="sidebar-nav">
      <div class="nav-section-label" v-show="!collapsed">Navigation</div>
      <router-link
        v-for="item in navItems"
        :key="item.path"
        :to="item.path"
        class="nav-item"
        :class="{ active: isActive(item.path) }"
        :title="collapsed ? item.label : ''"
      >
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round">
          <path :d="item.icon" />
        </svg>
        <span v-show="!collapsed">{{ item.label }}</span>
      </router-link>
    </nav>

    <!-- Footer -->
    <div class="sidebar-footer">
      <!-- Language toggle: only show when expanded -->
      <div class="lang-toggle" v-show="!collapsed">
        <button :class="{ active: currentLocale === 'en' }" @click="setLocale('en')">EN</button>
        <button :class="{ active: currentLocale === 'ja' }" @click="setLocale('ja')">JP</button>
      </div>

      <!-- Profile row: always show avatar; hide name/role text when collapsed -->
      <div class="profile-row">
        <button class="profile-btn" @click="$emit('show-profile-details')" :title="collapsed ? currentUser.name : ''">
          <div class="profile-avatar">{{ getInitials(currentUser.name) }}</div>
          <div class="profile-info" v-show="!collapsed">
            <span class="profile-name">{{ currentUser.name }}</span>
            <span class="profile-role">{{ currentUser.jobTitle }}</span>
          </div>
        </button>
        <!-- tasks button: only visible when expanded -->
        <button class="tasks-btn" v-show="!collapsed" @click="$emit('show-tasks')" title="Tasks">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round">
            <path d="M9 5H7a2 2 0 00-2 2v12a2 2 0 002 2h10a2 2 0 002-2V7a2 2 0 00-2-2h-2M9 5a2 2 0 002 2h2a2 2 0 002-2M9 5a2 2 0 012-2h2a2 2 0 012 2m-6 9l2 2 4-4" />
          </svg>
        </button>
      </div>
    </div>
  </aside>
</template>

<script>
import { ref, onMounted } from 'vue'
import { useRoute } from 'vue-router'
import { useAuth } from '../composables/useAuth'
import { useI18n } from '../composables/useI18n'

export default {
  name: 'Sidebar',
  emits: ['show-profile-details', 'show-tasks'],
  setup() {
    const route = useRoute()
    const { currentUser, getInitials } = useAuth()
    const { t, currentLocale, setLocale } = useI18n()

    // Read persisted state
    const collapsed = ref(localStorage.getItem('sidebar-collapsed') === 'true')

    const toggleCollapsed = () => {
      collapsed.value = !collapsed.value
      localStorage.setItem('sidebar-collapsed', collapsed.value)
    }

    const navItems = [
      {
        path: '/',
        label: 'Overview',
        icon: 'M3 12l2-2m0 0l7-7 7 7M5 10v10a1 1 0 001 1h3m10-11l2 2m-2-2v10a1 1 0 01-1 1h-3m-6 0a1 1 0 001-1v-4a1 1 0 011-1h2a1 1 0 011 1v4a1 1 0 001 1m-6 0h6'
      },
      {
        path: '/inventory',
        label: 'Inventory',
        icon: 'M20 7l-8-4-8 4m16 0l-8 4m8-4v10l-8 4m0-10L4 7m8 4v10M4 7v10l8 4'
      },
      {
        path: '/orders',
        label: 'Orders',
        icon: 'M9 5H7a2 2 0 00-2 2v12a2 2 0 002 2h10a2 2 0 002-2V7a2 2 0 00-2-2h-2M9 5a2 2 0 002 2h2a2 2 0 002-2M9 5a2 2 0 012-2h2a2 2 0 012 2m-3 7h3m-3 4h3m-6-4h.01M9 16h.01'
      },
      {
        path: '/spending',
        label: 'Finance',
        icon: 'M12 8c-1.657 0-3 .895-3 2s1.343 2 3 2 3 .895 3 2-1.343 2-3 2m0-8c1.11 0 2.08.402 2.599 1M12 8V7m0 1v8m0 0v1m0-1c-1.11 0-2.08-.402-2.599-1M21 12a9 9 0 11-18 0 9 9 0 0118 0z'
      },
      {
        path: '/demand',
        label: 'Demand Forecast',
        icon: 'M13 7h8m0 0v8m0-8l-8 8-4-4-6 6'
      },
      {
        path: '/reports',
        label: 'Reports',
        icon: 'M9 19v-6a2 2 0 00-2-2H5a2 2 0 00-2 2v6a2 2 0 002 2h2a2 2 0 002-2zm0 0V9a2 2 0 012-2h2a2 2 0 012 2v10m-6 0a2 2 0 002 2h2a2 2 0 002-2m0 0V5a2 2 0 012-2h2a2 2 0 012 2v14a2 2 0 01-2 2h-2a2 2 0 01-2-2z'
      },
      {
        path: '/restocking',
        label: 'Restocking',
        icon: 'M4 4v5h.582m15.356 2A8.001 8.001 0 004.582 9m0 0H9m11 11v-5h-.581m0 0a8.003 8.003 0 01-15.357-2m15.357 2H15'
      }
    ]

    const isActive = (path) => {
      return path === '/' ? route.path === '/' : route.path.startsWith(path)
    }

    return {
      collapsed,
      toggleCollapsed,
      navItems,
      isActive,
      currentUser,
      getInitials,
      t,
      currentLocale,
      setLocale
    }
  }
}
</script>

<style scoped>
.sidebar {
  width: 240px;
  min-height: 100vh;
  background: #1e293b;
  border-right: 1px solid rgba(255, 255, 255, 0.06);
  display: flex;
  flex-direction: column;
  position: sticky;
  top: 0;
  height: 100vh;
  overflow-y: auto;
  flex-shrink: 0;
  scrollbar-width: none;
  transition: width 0.25s ease;
}

.sidebar::-webkit-scrollbar {
  display: none;
}

/* Collapsed state: narrow to 64px */
.sidebar.collapsed {
  width: 64px;
}

.sidebar-brand {
  padding: 1.25rem 1rem;
  display: flex;
  align-items: center;
  gap: 0.75rem;
  border-bottom: 1px solid rgba(255, 255, 255, 0.06);
}

/* Brand area layout in collapsed mode */
.sidebar.collapsed .sidebar-brand {
  justify-content: center;
  padding: 1.25rem 0.75rem;
}

.brand-icon {
  width: 34px;
  height: 34px;
  background: #6366f1;
  border-radius: 8px;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
}

.brand-icon svg {
  width: 18px;
  height: 18px;
  color: #fff;
}

.brand-name {
  font-size: 0.875rem;
  font-weight: 700;
  color: #f1f5f9;
  line-height: 1.2;
}

.brand-sub {
  font-size: 0.688rem;
  color: #64748b;
  margin-top: 1px;
}

/* Toggle button */
.collapse-btn {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 24px;
  height: 24px;
  margin-left: auto;
  flex-shrink: 0;
  background: none;
  border: none;
  cursor: pointer;
  color: #475569;
  border-radius: 4px;
  transition: color 0.12s, background 0.12s;
}

.collapse-btn:hover {
  color: #94a3b8;
  background: rgba(255, 255, 255, 0.06);
}

.collapse-btn svg {
  width: 14px;
  height: 14px;
}

/* In collapsed mode, toggle button loses margin-left auto and centres */
.sidebar.collapsed .collapse-btn {
  margin-left: 0;
}

.sidebar-nav {
  flex: 1;
  padding: 1rem 0.75rem 0.5rem;
  display: flex;
  flex-direction: column;
  gap: 1px;
}

/* Centre icons and remove gap in collapsed nav items */
.sidebar.collapsed .sidebar-nav {
  padding: 1rem 0.5rem 0.5rem;
  align-items: center;
}

.nav-section-label {
  font-size: 0.625rem;
  font-weight: 700;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  color: #475569;
  padding: 0 0.5rem 0.5rem;
}

.nav-item {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  padding: 0.563rem 0.75rem;
  border-radius: 7px;
  color: #94a3b8;
  text-decoration: none;
  font-size: 0.875rem;
  font-weight: 500;
  transition: background 0.12s, color 0.12s;
}

.nav-item svg {
  width: 17px;
  height: 17px;
  flex-shrink: 0;
  stroke: currentColor;
  fill: none;
}

.nav-item:hover {
  background: rgba(255, 255, 255, 0.06);
  color: #e2e8f0;
}

.nav-item.active {
  background: rgba(99, 102, 241, 0.16);
  color: #a5b4fc;
}

.sidebar.collapsed .nav-item {
  justify-content: center;
  padding: 0.563rem;
  gap: 0;
  width: 100%;
}

.sidebar-footer {
  padding: 0.75rem;
  border-top: 1px solid rgba(255, 255, 255, 0.06);
  display: flex;
  flex-direction: column;
  gap: 0.625rem;
}

/* Footer alignment when collapsed */
.sidebar.collapsed .sidebar-footer {
  align-items: center;
  padding: 0.75rem 0.5rem;
}

.lang-toggle {
  display: flex;
  gap: 4px;
  padding: 0 0.25rem;
}

.lang-toggle button {
  flex: 1;
  padding: 0.313rem 0;
  background: none;
  border: 1px solid rgba(255, 255, 255, 0.1);
  border-radius: 5px;
  color: #64748b;
  font-size: 0.75rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.12s;
}

.lang-toggle button.active {
  background: rgba(99, 102, 241, 0.2);
  color: #a5b4fc;
  border-color: rgba(99, 102, 241, 0.3);
}

.lang-toggle button:hover:not(.active) {
  color: #94a3b8;
  border-color: rgba(255, 255, 255, 0.15);
}

.profile-row {
  display: flex;
  align-items: center;
  gap: 4px;
}

/* In collapsed mode, centre the avatar in the profile row */
.sidebar.collapsed .profile-row {
  justify-content: center;
}

.profile-btn {
  flex: 1;
  display: flex;
  align-items: center;
  gap: 0.625rem;
  padding: 0.5rem 0.625rem;
  border-radius: 7px;
  background: none;
  border: none;
  cursor: pointer;
  text-align: left;
  min-width: 0;
  transition: background 0.12s;
}

.profile-btn:hover {
  background: rgba(255, 255, 255, 0.06);
}

.sidebar.collapsed .profile-btn {
  flex: 0;
  padding: 0.5rem;
}

.profile-avatar {
  width: 28px;
  height: 28px;
  border-radius: 50%;
  background: #6366f1;
  color: #fff;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 0.688rem;
  font-weight: 700;
  flex-shrink: 0;
}

.profile-info {
  display: flex;
  flex-direction: column;
  min-width: 0;
}

.profile-name {
  font-size: 0.813rem;
  font-weight: 600;
  color: #e2e8f0;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.profile-role {
  font-size: 0.688rem;
  color: #64748b;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.tasks-btn {
  width: 30px;
  height: 30px;
  flex-shrink: 0;
  display: flex;
  align-items: center;
  justify-content: center;
  background: none;
  border: 1px solid rgba(255, 255, 255, 0.08);
  border-radius: 6px;
  color: #64748b;
  cursor: pointer;
  transition: all 0.12s;
}

.tasks-btn:hover {
  background: rgba(255, 255, 255, 0.06);
  color: #94a3b8;
  border-color: rgba(255, 255, 255, 0.15);
}

.tasks-btn svg {
  width: 15px;
  height: 15px;
  stroke: currentColor;
  fill: none;
}
</style>
