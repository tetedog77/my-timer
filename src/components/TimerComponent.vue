  <template>
    <div class="timer-container">
      <div class="timer-display">
        <div class="digit">{{ hours }}</div>
        <span class="colon">:</span>
        <div class="digit">{{ minutes }}</div>
        <span class="colon">:</span>
        <div class="digit">{{ seconds }}</div>
      </div>
      <div class="btn-group">
        <button class="btn start-btn" @click="startTimer" :disabled="isRunning">开始</button>
        <button class="btn stop-btn" @click="stopTimer" :class="{ 'enabled': isRunning }" :disabled="!isRunning">停止</button>
        <button class="btn reset-btn" @click="resetTimer">重置</button>
      </div>
    </div>
  </template>

  <script>
  export default {
    name: 'TimerComponent',
    data() {
      return {
        totalSeconds: 0,
        isRunning: false,
        timerId: null
      }
    },
    computed: {
      hours() {
        return String(Math.floor(this.totalSeconds / 3600)).padStart(2, '0')
      },
      minutes() {
        return String(Math.floor((this.totalSeconds % 3600) / 60)).padStart(2, '0')
      },
      seconds() {
        return String(this.totalSeconds % 60).padStart(2, '0')
      }
    },
    methods: {
      startTimer() {
        if (!this.isRunning) {
          this.isRunning = true
          this.timerId = setInterval(() => {
            this.totalSeconds++
          }, 1000)
        }
      },
      stopTimer() {
        if (this.isRunning) {
          this.isRunning = false
          clearInterval(this.timerId)
        }
      },
      resetTimer() {
        this.isRunning = false
        clearInterval(this.timerId)
        this.totalSeconds = 0
      }
    },
    beforeUnmount() {
      clearInterval(this.timerId)
    }
  }
  </script>

  <style scoped>
  .timer-container {
    background-color: #fff;
    padding: 30px;
    border-radius: 10px;
    box-shadow: 0 2px 10px rgba(0,0,0,0.1);
    text-align: center;
    width: 90%;
    max-width: 500px;
    margin: 0 auto;
  }
  .timer-display {
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 48px;
    font-weight: bold;
    color: #333;
    margin-bottom: 30px;
  }
  .digit {
    background-color: #fff;
    padding: 20px 30px;
    border-radius: 8px;
    box-shadow: 0 1px 5px rgba(0,0,0,0.1);
    margin: 0 5px;
  }
  .colon {
    font-size: 36px;
    color: #999;
    margin: 0 5px;
  }
  .btn-group {
    display: flex;
    justify-content: center;
    gap: 15px;
  }
  .btn {
    padding: 12px 24px;
    font-size: 16px;
    border: none;
    border-radius: 6px;
    color: #fff;
    cursor: pointer;
    transition: background-color 0.3s;
  }
  .start-btn { background-color: #1890ff; }
  .start-btn:hover { background-color: #40a9ff; }
  .stop-btn { 
    background-color: #999; 
    cursor: not-allowed;
  }
  .stop-btn.enabled { 
    background-color: #f50; 
    cursor: pointer;
  }
  .stop-btn.enabled:hover { background-color: #ff7875; }
  .reset-btn { background-color: #ff4d4f; }
  .reset-btn:hover { background-color: #ff7875; }
  </style>