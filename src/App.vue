  <template>
    <div class="app-container">
      <h1 class="title">  </h1>
      <p class="description">  </p>
      <TimerComponent /> <!-- 引入计时器组件 -->
    </div>
  </template>

  <script>
  import TimerComponent from './components/TimerComponent.vue' // 导入TimerComponent组件

  export default {
    name: 'App',
    components: {
      TimerComponent // 注册组件
    }
  }
  </script>

  <style>
  .app-container {
    font-family: "微软雅黑", Arial, sans-serif;
    background-color: #f5f5f5;
    min-height: 100vh;
    padding: 20px;
    display: flex;
    flex-direction: column;
    align-items: center;
  }
  .title {
    font-size: 36px;
    color: #333;
    margin-bottom: 10px;
  }
  .description {
    font-size: 18px;
    color: #666;
    margin-bottom: 40px;
  }
  </style>