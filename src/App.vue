<template>
  <div class="app">
    <div class="header">
      <h1>🌟 小学生奖励日历 🌟</h1>
      <div class="month-navigation">
        <button @click="previousMonth" :disabled="!canGoToPreviousMonth">
          ◀
        </button>
        <h2>{{ currentYear }}年{{ currentMonth + 1 }}月</h2>
        <button @click="nextMonth" :disabled="!canGoToNextMonth">
          ▶
        </button>
      </div>
    </div>

    <!-- 日历部分 -->
    <div class="calendar-container">
      <div class="calendar">
        <div class="weekdays">
          <div v-for="day in weekdays" :key="day" class="weekday">
            {{ day }}
          </div>
        </div>
        <div class="days">
          <div 
            v-for="day in calendarDays" 
            :key="day.date"
            :class="[
              'day', 
              day.isCurrentMonth ? 'current-month' : 'other-month',
              day.isToday ? 'today' : '',
              day.isFuture ? 'future' : '',
              day.isPast ? 'past' : '',
              selectedDate === day.date ? 'selected' : '',
              getEvaluationClass(day.date)
            ]"
            @click="selectDate(day)"
          >
            <div class="day-number">{{ day.dayNumber }}</div>
            <div class="evaluation-indicator">
              <span v-if="getEvaluation(day.date) === 'star'">⭐</span>
              <span v-else-if="getEvaluation(day.date) === 'triangle'">🔺</span>
              <span v-else-if="getEvaluation(day.date) === 'cross'">❌</span>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- 评价部分 -->
    <div class="evaluation-section" v-if="selectedDate">
      <h3>{{ selectedDateDisplay }}的评价</h3>
      
      <!-- 显示当前评价状态 -->
      <div v-if="currentEvaluation" class="current-evaluation">
        <div class="evaluation-display">
          <span class="evaluation-icon">
            <span v-if="currentEvaluation === 'star'">⭐</span>
            <span v-else-if="currentEvaluation === 'triangle'">🔺</span>
            <span v-else-if="currentEvaluation === 'cross'">❌</span>
          </span>
          <span class="evaluation-text">
            <span v-if="currentEvaluation === 'star'">优秀表现</span>
            <span v-else-if="currentEvaluation === 'triangle'">良好表现</span>
            <span v-else-if="currentEvaluation === 'cross'">需要改进</span>
          </span>
        </div>
      </div>
      
      <!-- 只在可以评价的日期显示评价按钮 -->
      <div v-if="canEvaluateSelectedDate" class="evaluation-buttons">
        <button 
          @click="setEvaluation('star')"
          :class="{ active: currentEvaluation === 'star' }"
        >
          ⭐ 五角星
        </button>
        <button 
          @click="setEvaluation('triangle')"
          :class="{ active: currentEvaluation === 'triangle' }"
        >
          🔺 三角星
        </button>
        <button 
          @click="setEvaluation('cross')"
          :class="{ active: currentEvaluation === 'cross' }"
        >
          ❌ 大叉
        </button>
        <button 
          @click="clearEvaluation"
          class="clear-btn"
        >
          清除
        </button>
      </div>
      
      <!-- 不能评价的日期显示提示 -->
      <div v-else class="evaluation-disabled-hint">
        <p v-if="selectedDate < today">📅 只能查看过去的评价记录，无法修改</p>
        <p v-else-if="selectedDate > today">🔮 还不能评价未来的日期</p>
        <p v-else-if="currentEvaluation">🎯 今天已评价完成，评价后无法修改</p>
        <p v-else>📝 请对今天的表现进行评价</p>
      </div>
    </div>

    <!-- 月度统计 -->
    <div class="monthly-stats">
      <h3>本月统计</h3>
      <div class="stats-grid">
        <div class="stat-item">
          <div class="stat-icon">⭐</div>
          <div class="stat-number">{{ monthlyStats.star }}</div>
          <div class="stat-label">五角星</div>
          <div v-if="monthlyStats.star >= 5" class="reward-badge">🎉 可领奖励</div>
        </div>
        <div class="stat-item">
          <div class="stat-icon">🔺</div>
          <div class="stat-number">{{ monthlyStats.triangle }}</div>
          <div class="stat-label">三角星</div>
          <div v-if="monthlyStats.triangle >= 10" class="reward-badge">🎉 可领奖励</div>
        </div>
        <div class="stat-item">
          <div class="stat-icon">❌</div>
          <div class="stat-number">{{ monthlyStats.cross }}</div>
          <div class="stat-label">大叉</div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import { ref, computed, onMounted, watch } from 'vue'

export default {
  name: 'App',
  setup() {
    const currentDate = new Date()
    const currentYear = ref(currentDate.getFullYear())
    const currentMonth = ref(currentDate.getMonth())
    const selectedDate = ref(null)
    const evaluations = ref({})

    const weekdays = ['日', '一', '二', '三', '四', '五', '六']

    const today = computed(() => {
      const now = new Date()
      return `${now.getFullYear()}-${String(now.getMonth() + 1).padStart(2, '0')}-${String(now.getDate()).padStart(2, '0')}`
    })

    const calendarDays = computed(() => {
      const firstDay = new Date(currentYear.value, currentMonth.value, 1)
      const lastDay = new Date(currentYear.value, currentMonth.value + 1, 0)
      const prevLastDay = new Date(currentYear.value, currentMonth.value, 0)
      
      const startDay = firstDay.getDay()
      const endDay = lastDay.getDate()
      const prevEndDay = prevLastDay.getDate()

      const days = []

      // 上个月的日期
      for (let i = startDay - 1; i >= 0; i--) {
        const date = new Date(currentYear.value, currentMonth.value - 1, prevEndDay - i)
        days.push({
          date: formatDate(date),
          dayNumber: prevEndDay - i,
          isCurrentMonth: false,
          isToday: isDateToday(date),
          isFuture: date > new Date(),
          isPast: date < new Date()
        })
      }

      // 当前月的日期
      for (let i = 1; i <= endDay; i++) {
        const date = new Date(currentYear.value, currentMonth.value, i)
        days.push({
          date: formatDate(date),
          dayNumber: i,
          isCurrentMonth: true,
          isToday: isDateToday(date),
          isFuture: date > new Date(),
          isPast: date < new Date()
        })
      }

      // 下个月的日期
      const remainingDays = 42 - days.length
      for (let i = 1; i <= remainingDays; i++) {
        const date = new Date(currentYear.value, currentMonth.value + 1, i)
        days.push({
          date: formatDate(date),
          dayNumber: i,
          isCurrentMonth: false,
          isToday: isDateToday(date),
          isFuture: date > new Date(),
          isPast: date < new Date()
        })
      }

      return days
    })

    const selectedDateDisplay = computed(() => {
      if (!selectedDate.value) return ''
      const [, month, day] = selectedDate.value.split('-')
      return `${month}月${day}日`
    })

    const currentEvaluation = computed(() => {
      if (!selectedDate.value) return null
      return evaluations.value[selectedDate.value] || null
    })

    const canEvaluateSelectedDate = computed(() => {
      if (!selectedDate.value) return false
      // 只能评价当天的日期，且一旦评价了就不能再修改
      const isToday = selectedDate.value === today.value
      const hasEvaluation = evaluations.value[selectedDate.value]
      return isToday && !hasEvaluation
    })

    const canGoToPreviousMonth = computed(() => {
      return true // 允许查看任何月份
    })

    const canGoToNextMonth = computed(() => {
      return true // 允许查看任何月份
    })

    const monthlyStats = computed(() => {
      const stats = { star: 0, triangle: 0, cross: 0 }
      
      Object.entries(evaluations.value).forEach(([date, evaluation]) => {
        const [year, month] = date.split('-')
        if (parseInt(year) === currentYear.value && parseInt(month) - 1 === currentMonth.value) {
          stats[evaluation]++
        }
      })
      
      return stats
    })

    function formatDate(date) {
      return `${date.getFullYear()}-${String(date.getMonth() + 1).padStart(2, '0')}-${String(date.getDate()).padStart(2, '0')}`
    }

    function isDateToday(date) {
      return formatDate(date) === today.value
    }

    function getEvaluation(date) {
      return evaluations.value[date] || null
    }

    function getEvaluationClass(date) {
      const evaluation = getEvaluation(date)
      if (evaluation) {
        return `evaluated-${evaluation}`
      }
      return ''
    }

    function selectDate(day) {
      selectedDate.value = day.date
    }

    function setEvaluation(type) {
      if (selectedDate.value && canEvaluateSelectedDate.value) {
        evaluations.value[selectedDate.value] = type
        saveToLocalStorage()
      }
    }

    function clearEvaluation() {
      if (selectedDate.value && canEvaluateSelectedDate.value) {
        delete evaluations.value[selectedDate.value]
        saveToLocalStorage()
      }
    }

    function previousMonth() {
      if (currentMonth.value === 0) {
        currentYear.value--
        currentMonth.value = 11
      } else {
        currentMonth.value--
      }
    }

    function nextMonth() {
      if (currentMonth.value === 11) {
        currentYear.value++
        currentMonth.value = 0
      } else {
        currentMonth.value++
      }
    }

    function saveToLocalStorage() {
      localStorage.setItem('reward-h5-evaluations', JSON.stringify(evaluations.value))
    }

    function loadFromLocalStorage() {
      const stored = localStorage.getItem('reward-h5-evaluations')
      if (stored) {
        evaluations.value = JSON.parse(stored)
      }
    }

    // 自动选择今天
    onMounted(() => {
      loadFromLocalStorage()
      selectedDate.value = today.value
    })

    // 保存数据到本地存储
    watch(evaluations, saveToLocalStorage, { deep: true })

    return {
      currentYear,
      currentMonth,
      selectedDate,
      selectedDateDisplay,
      currentEvaluation,
      canEvaluateSelectedDate,
      canGoToPreviousMonth,
      canGoToNextMonth,
      weekdays,
      calendarDays,
      monthlyStats,
      getEvaluation,
      getEvaluationClass,
      selectDate,
      setEvaluation,
      clearEvaluation,
      previousMonth,
      nextMonth
    }
  }
}
</script>

<style scoped>
.app {
  background: rgba(255, 255, 255, 0.95);
  border-radius: 20px;
  padding: 20px;
  box-shadow: 0 20px 40px rgba(0, 0, 0, 0.1);
}

.header {
  text-align: center;
  margin-bottom: 20px;
}

.header h1 {
  font-size: 24px;
  color: #5e72e4;
  margin-bottom: 10px;
  font-weight: bold;
}

.month-navigation {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 15px;
}

.month-navigation h2 {
  font-size: 20px;
  color: #333;
  min-width: 120px;
}

.month-navigation button {
  background: #5e72e4;
  color: white;
  border: none;
  width: 35px;
  height: 35px;
  border-radius: 50%;
  cursor: pointer;
  font-size: 16px;
  transition: all 0.3s ease;
}

.month-navigation button:hover:not(:disabled) {
  background: #4c63d2;
  transform: scale(1.1);
}

.month-navigation button:disabled {
  background: #ccc;
  cursor: not-allowed;
  opacity: 0.5;
}

.calendar-container {
  margin-bottom: 20px;
}

.calendar {
  background: white;
  border-radius: 15px;
  padding: 12px 8px;
  box-shadow: 0 5px 15px rgba(0, 0, 0, 0.08);
  overflow: hidden;
}

.weekdays {
  display: grid;
  grid-template-columns: repeat(7, 1fr);
  gap: 2px;
  margin-bottom: 8px;
}

.weekday {
  text-align: center;
  font-weight: bold;
  color: #5e72e4;
  font-size: 13px;
  padding: 6px 2px;
}

.days {
  display: grid;
  grid-template-columns: repeat(7, 1fr);
  gap: 2px;
}

.day {
  aspect-ratio: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  border-radius: 8px;
  cursor: pointer;
  position: relative;
  transition: all 0.3s ease;
  border: 1px solid transparent;
  min-height: 0;
}

.day:hover:not(.future) {
  background: #f0f4ff;
  transform: scale(1.05);
  cursor: pointer;
}

.day.current-month {
  background: #fafafa;
}

.day.other-month {
  opacity: 0.3;
  cursor: pointer;
}

.day.today {
  background: #5e72e4;
  color: white;
  font-weight: bold;
  border: 2px solid #4c63d2;
  position: relative;
}

.day.future {
  opacity: 0.6;
  cursor: not-allowed;
}

.day.past:not(.other-month) {
  opacity: 0.9;
  cursor: pointer;
}

.day-number {
  font-size: 12px;
  font-weight: 500;
  line-height: 1;
}

.evaluation-indicator {
  font-size: 14px;
  margin-top: 1px;
  line-height: 1;
}

.evaluated-star {
  background: #fff3cd !important;
  border: 2px solid #ffc107 !important;
}

.evaluated-triangle {
  background: #d4edda !important;
  border: 2px solid #28a745 !important;
}

.evaluated-cross {
  background: #f8d7da !important;
  border: 2px solid #dc3545 !important;
}

/* 选中的日期样式 */
.day.selected {
  border: 3px solid #5e72e4 !important;
  background: #e8ecff !important;
  transform: scale(1.05);
  z-index: 10;
  box-shadow: 0 2px 8px rgba(94, 114, 228, 0.3);
}

/* 当天有评价时的特殊样式 */
.day.today.evaluated-star {
  background: linear-gradient(135deg, #5e72e4 0%, #4c63d2 100%) !important;
  border: 2px solid #4c63d2 !important;
}

.day.today.evaluated-triangle {
  background: linear-gradient(135deg, #5e72e4 0%, #4c63d2 100%) !important;
  border: 2px solid #4c63d2 !important;
}

.day.today.evaluated-cross {
  background: linear-gradient(135deg, #5e72e4 0%, #4c63d2 100%) !important;
  border: 2px solid #4c63d2 !important;
}

/* 确保当天日期的数字始终可见 */
.day.today .day-number {
  color: white !important;
  font-weight: bold !important;
  text-shadow: 0 1px 2px rgba(0, 0, 0, 0.3);
}

.day.today .evaluation-indicator {
  filter: brightness(1.2);
}

.evaluation-section {
  background: white;
  border-radius: 15px;
  padding: 20px;
  margin-bottom: 20px;
  box-shadow: 0 5px 15px rgba(0, 0, 0, 0.08);
}

.evaluation-section h3 {
  text-align: center;
  color: #333;
  margin-bottom: 15px;
  font-size: 18px;
}

.evaluation-buttons {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 10px;
}

.evaluation-buttons button {
  padding: 15px 10px;
  border: 2px solid #ddd;
  background: white;
  border-radius: 10px;
  cursor: pointer;
  font-size: 14px;
  transition: all 0.3s ease;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 5px;
}

.evaluation-buttons button:hover:not(:disabled) {
  border-color: #5e72e4;
  background: #f0f4ff;
  transform: translateY(-2px);
}

.evaluation-buttons button.active {
  background: #5e72e4;
  color: white;
  border-color: #5e72e4;
}

.evaluation-buttons button:disabled {
  opacity: 0.5;
  cursor: not-allowed;
  transform: none !important;
}

.evaluation-buttons button span {
  font-size: 20px;
}

.clear-btn {
  grid-column: span 2;
  background: #f8f9fa !important;
  color: #6c757d !important;
  border-color: #dee2e6 !important;
}

.clear-btn:hover:not(:disabled) {
  background: #e9ecef !important;
}

.monthly-stats {
  background: white;
  border-radius: 15px;
  padding: 20px;
  box-shadow: 0 5px 15px rgba(0, 0, 0, 0.08);
}

.monthly-stats h3 {
  text-align: center;
  color: #333;
  margin-bottom: 15px;
  font-size: 18px;
}

.stats-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 15px;
}

.stat-item {
  text-align: center;
  padding: 15px;
  border-radius: 10px;
  background: #f8f9fa;
  position: relative;
  border: 2px solid transparent;
  transition: all 0.3s ease;
}

.stat-item:hover {
  transform: translateY(-2px);
  border-color: #5e72e4;
}

.stat-icon {
  font-size: 24px;
  margin-bottom: 5px;
}

.stat-number {
  font-size: 24px;
  font-weight: bold;
  color: #333;
  margin-bottom: 5px;
}

.stat-label {
  font-size: 12px;
  color: #666;
}

.reward-badge {
  position: absolute;
  top: -8px;
  right: -8px;
  background: #ff6b6b;
  color: white;
  padding: 3px 8px;
  border-radius: 12px;
  font-size: 10px;
  font-weight: bold;
  white-space: nowrap;
  animation: pulse 2s infinite;
}

@keyframes pulse {
  0% {
    transform: scale(1);
  }
  50% {
    transform: scale(1.05);
  }
  100% {
    transform: scale(1);
  }
}

@media (max-width: 480px) {
  .app {
    border-radius: 0;
    padding: 12px;
  }
  
  .header h1 {
    font-size: 18px;
    margin-bottom: 8px;
  }
  
  .month-navigation h2 {
    font-size: 16px;
  }
  
  .month-navigation button {
    width: 30px;
    height: 30px;
    font-size: 14px;
  }
  
  .calendar {
    padding: 8px 4px;
  }
  
  .weekday {
    font-size: 11px;
    padding: 4px 1px;
  }
  
  .day-number {
    font-size: 11px;
  }
  
  .evaluation-indicator {
    font-size: 12px;
  }
  
  .day.selected {
    border: 2px solid #5e72e4 !important;
    transform: scale(1.02);
  }
  
  .evaluation-section {
    padding: 15px;
  }
  
  .evaluation-buttons {
    grid-template-columns: 1fr;
  }
  
  .clear-btn {
    grid-column: span 1;
  }
}

.current-evaluation {
  text-align: center;
  margin-bottom: 20px;
  padding: 20px;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  border-radius: 15px;
  color: white;
}

.evaluation-display {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 15px;
}

.evaluation-icon {
  font-size: 32px;
}

.evaluation-text {
  font-size: 18px;
  font-weight: bold;
}

.evaluation-disabled-hint {
  text-align: center;
  padding: 20px;
  background: #f8f9fa;
  border-radius: 10px;
  color: #666;
  font-size: 14px;
  border: 2px dashed #dee2e6;
}

.evaluation-disabled-hint p {
  margin: 0;
}
</style>