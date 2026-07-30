<template>
  <div>
    <!-- Window stats row (above progress bar) -->
    <div
      v-if="windowStats && (windowStats.requests > 0 || windowStats.tokens > 0)"
      class="mb-0.5 flex items-center"
    >
      <div class="flex items-center gap-1.5 text-[9px] text-gray-500 dark:text-gray-400">
        <span class="rounded bg-gray-100 px-1.5 py-0.5 dark:bg-gray-800">
          {{ formatRequests }} req
        </span>
        <span class="rounded bg-gray-100 px-1.5 py-0.5 dark:bg-gray-800">
          {{ formatTokens }}
        </span>
        <span class="rounded bg-gray-100 px-1.5 py-0.5 dark:bg-gray-800" :title="t('usage.accountBilled')">
          A ${{ formatAccountCost }}
        </span>
        <span
          v-if="windowStats?.user_cost != null"
          class="rounded bg-gray-100 px-1.5 py-0.5 dark:bg-gray-800"
          :title="t('usage.userBilled')"
        >
          U ${{ formatUserCost }}
        </span>
        <span
          v-if="estimatedTotalCost != null"
          data-test="estimated-total-cost"
          class="rounded bg-gray-100 px-1.5 py-0.5 dark:bg-gray-800"
          :title="t('admin.accounts.usageWindow.estimatedTotalCostTooltip')"
        >
          {{ t('admin.accounts.usageWindow.estimatedTotalCost', { cost: estimatedTotalCost.toFixed(2) }) }}
        </span>
      </div>
    </div>

    <!-- Wide variant: single-bar layout (e.g. Kiro credits). The bar stretches to
         fill the cell and the secondary metadata moves to its own row, so nothing
         competes for space on the bar line. -->
    <template v-if="variant === 'wide'">
      <div class="flex items-center gap-2">
        <span
          :class="['shrink-0 rounded px-1.5 py-0.5 text-[10px] font-medium leading-none', labelClass]"
        >
          {{ label }}
        </span>

        <div class="h-1.5 min-w-0 flex-1 overflow-hidden rounded-full bg-gray-200 dark:bg-gray-700">
          <div
            :class="['h-full rounded-full transition-all duration-300', barClass]"
            :style="{ width: barWidth }"
          ></div>
        </div>

        <span :class="['shrink-0 text-right text-[10px] font-semibold tabular-nums', textClass]">
          {{ displayPercent }}
        </span>
      </div>

      <div
        v-if="footnote || shouldShowResetTime"
        class="mt-1 flex items-baseline justify-between gap-2 text-[10px] text-gray-500 dark:text-gray-400"
      >
        <span v-if="footnote" class="truncate tabular-nums" :title="footnote">{{ footnote }}</span>
        <span v-else></span>
        <span v-if="shouldShowResetTime" class="shrink-0 tabular-nums text-gray-400 dark:text-gray-500">
          {{ formatResetTime }}
        </span>
      </div>
    </template>

    <!-- Default variant: compact fixed widths so stacked bars (5h / 7d / …) stay
         vertically aligned across rows. -->
    <div v-else class="flex items-center gap-1">
      <!-- Label badge: minimum width for compact labels, or capped/truncated auto mode. -->
      <span :class="[labelSizeClass, labelClass]">
        {{ label }}
      </span>

      <!-- Progress bar container -->
      <div class="h-1.5 w-8 shrink-0 overflow-hidden rounded-full bg-gray-200 dark:bg-gray-700">
        <div
          :class="['h-full transition-all duration-300', barClass]"
          :style="{ width: barWidth }"
        ></div>
      </div>

      <!-- Percentage -->
      <span :class="['w-[32px] shrink-0 text-right text-[10px] font-medium', textClass]">
        {{ displayPercent }}
      </span>

      <!-- Reset time -->
      <span v-if="shouldShowResetTime" class="shrink-0 text-[10px] text-gray-400">
        {{ formatResetTime }}
      </span>
    </div>
  </div>
</template>

<script setup lang="ts">
import { computed, onMounted, onUnmounted, ref, watch } from 'vue'
import { useIntervalFn } from '@vueuse/core'
import { useI18n } from 'vue-i18n'
import type { WindowStats } from '@/types'
import { formatCompactNumber } from '@/utils/format'

const props = withDefaults(
  defineProps<{
    label: string
    utilization: number // Percentage (0-100+)
    utilizationUnknown?: boolean
    resetsAt?: string | null
    color: 'indigo' | 'emerald' | 'purple' | 'amber'
    windowStats?: WindowStats | null
    estimatedTotalCost?: number | null
    showNowWhenIdle?: boolean
    remainingCapacity?: boolean
    /** fixed: 最小宽度居中徽章；auto: 限宽截断左对齐（监控页组合标签） */
    labelWidth?: 'fixed' | 'auto'
    precisePercent?: boolean
    // 'wide' 用于单条进度条场景（Kiro credits）：进度条撑满宽度，重置时间与
    // footnote 下移到第二行。默认 'compact' 保持多条堆叠时的固定宽度对齐。
    variant?: 'compact' | 'wide'
    // 仅 wide 变体渲染：与重置时间同行的补充说明（如剩余额度 / 上限）。
    footnote?: string | null
  }>(),
  {
    labelWidth: 'fixed',
    variant: 'compact',
    footnote: null,
  }
)

const { t } = useI18n()

// Reactive clock for countdown — only runs when a reset time is shown,
// to avoid creating many idle timers across large account lists.
const now = ref(new Date())
const { pause: pauseClock, resume: resumeClock } = useIntervalFn(
  () => {
    now.value = new Date()
  },
  60_000,
  { immediate: false },
)
if (props.resetsAt) resumeClock()
const refreshClockWhenVisible = () => {
  if (!document.hidden && props.resetsAt) now.value = new Date()
}
onMounted(() => document.addEventListener('visibilitychange', refreshClockWhenVisible))
onUnmounted(() => document.removeEventListener('visibilitychange', refreshClockWhenVisible))
watch(
  () => props.resetsAt,
  (val) => {
    if (val) {
      now.value = new Date()
      resumeClock()
    } else {
      pauseClock()
    }
  },
)

// Label background colors
const labelClass = computed(() => {
  const colors = {
    indigo: 'bg-indigo-100 text-indigo-700 dark:bg-indigo-900/40 dark:text-indigo-300',
    emerald: 'bg-emerald-100 text-emerald-700 dark:bg-emerald-900/40 dark:text-emerald-300',
    purple: 'bg-purple-100 text-purple-700 dark:bg-purple-900/40 dark:text-purple-300',
    amber: 'bg-amber-100 text-amber-700 dark:bg-amber-900/40 dark:text-amber-300'
  }
  return colors[props.color]
})

// Keep short labels aligned, but let longer labels reserve space before the bar.
const labelSizeClass = computed(() =>
  props.labelWidth === 'auto'
    ? 'max-w-[72px] shrink-0 truncate rounded px-1 text-left text-[10px] font-medium'
    : 'min-w-[32px] shrink-0 whitespace-nowrap rounded px-1 text-center text-[10px] font-medium'
)

// Progress bar color based on utilization
const barClass = computed(() => {
  if (props.remainingCapacity) {
    if (props.utilization <= 20) {
      return 'bg-red-500'
    } else if (props.utilization <= 50) {
      return 'bg-amber-500'
    }
    return 'bg-green-500'
  }
  if (props.utilization >= 90) {
    return 'bg-red-500'
  } else if (props.utilization >= 75) {
    return 'bg-amber-500'
  } else {
    return 'bg-green-500'
  }
})

// Text color based on utilization
const textClass = computed(() => {
  if (props.remainingCapacity) {
    if (props.utilization <= 20) {
      return 'text-red-600 dark:text-red-400'
    } else if (props.utilization <= 50) {
      return 'text-amber-600 dark:text-amber-400'
    }
    return 'text-gray-600 dark:text-gray-400'
  }
  if (props.utilization >= 90) {
    return 'text-red-600 dark:text-red-400'
  } else if (props.utilization >= 75) {
    return 'text-amber-600 dark:text-amber-400'
  } else {
    return 'text-gray-600 dark:text-gray-400'
  }
})

// Bar width (capped at 100%)
const barWidth = computed(() => {
  if (props.utilizationUnknown) return '0%'
  return `${Math.min(Math.max(props.utilization, 0), 100)}%`
})

// Display percentage (cap at 999% for readability)
const displayPercent = computed(() => {
  if (props.utilizationUnknown) return '—'
  if (props.precisePercent && props.utilization > 0 && props.utilization < 100) {
    return props.utilization < 0.01 ? '<0.01%' : `${props.utilization.toFixed(2)}%`
  }
  const percent = Math.round(
    props.remainingCapacity
      ? Math.min(Math.max(props.utilization, 0), 100)
      : props.utilization
  )
  return percent > 999 ? '>999%' : `${percent}%`
})

const shouldShowResetTime = computed(() => {
  if (props.utilizationUnknown) return false
  if (props.resetsAt) return true
  return Boolean(props.showNowWhenIdle && props.utilization <= 0)
})

// Format reset time
const formatResetTime = computed(() => {
  if (!props.resetsAt) {
    // Idle rolling window without a known reset time: treat as immediately available.
    return props.showNowWhenIdle && props.utilization <= 0 ? t('usage.resetNow') : '-'
  }

  const date = new Date(props.resetsAt)
  const diffMs = date.getTime() - now.value.getTime()

  // resetsAt 已过期：utilization>0 说明后端窗口数据还没刷新（active poll 没回写），
  // 显示「待刷新」以区别于真正可用的「现在」。
  if (diffMs <= 0) {
    return props.utilization > 0 ? t('usage.resetPending') : t('usage.resetNow')
  }

  const diffHours = Math.floor(diffMs / (1000 * 60 * 60))
  const diffMins = Math.floor((diffMs % (1000 * 60 * 60)) / (1000 * 60))

  if (diffHours >= 24) {
    const days = Math.floor(diffHours / 24)
    return `${days}d ${diffHours % 24}h`
  } else if (diffHours > 0) {
    return `${diffHours}h ${diffMins}m`
  } else {
    return `${diffMins}m`
  }
})

// Window stats formatters
const formatRequests = computed(() => {
  if (!props.windowStats) return ''
  return formatCompactNumber(props.windowStats.requests, { allowBillions: false })
})

const formatTokens = computed(() => {
  if (!props.windowStats) return ''
  return formatCompactNumber(props.windowStats.tokens)
})

const formatAccountCost = computed(() => {
  if (!props.windowStats) return '0.00'
  return props.windowStats.cost.toFixed(2)
})

const formatUserCost = computed(() => {
  if (!props.windowStats || props.windowStats.user_cost == null) return '0.00'
  return props.windowStats.user_cost.toFixed(2)
})

</script>
