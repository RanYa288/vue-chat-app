<!--
  用户登录组件
  提供用户名输入和登录功能
-->
<template>
  <div class="login-container">
    <div class="login-card card">
      <h1 class="login-title">欢迎来到聊天室</h1>
      <p class="login-subtitle">请输入您的用户名开始聊天</p>
      
      <form @submit.prevent="handleLogin" class="login-form">
        <div class="form-group">
          <label for="username" class="form-label">用户名</label>
          <input
            id="username"
            v-model="username"
            type="text"
            class="input form-input"
            placeholder="请输入用户名"
            required
            maxlength="20"
          />
        </div>
        
        <button 
          type="submit" 
          class="btn btn-primary login-btn"
          :disabled="!username.trim()"
        >
          进入聊天室
        </button>
      </form>
      
      <div class="login-info">
        <p>💡 提示：输入用户名后即可开始聊天</p>
      </div>
    </div>
  </div>
</template>

<script>
/**
 * 登录组件类
 * 处理用户登录逻辑和用户名验证
 */
export default {
  name: 'Login',
  
  data() {
    return {
      username: '' // 用户输入的用户名
    }
  },
  
  methods: {
    /**
     * 处理用户登录
     * 验证用户名并跳转到聊天室
     */
    handleLogin() {
      try {
        const trimmedUsername = this.username.trim()
        
        // 验证用户名
        if (!trimmedUsername) {
          alert('请输入用户名')
          return
        }
        
        if (trimmedUsername.length < 2) {
          alert('用户名至少需要2个字符')
          return
        }
        
        // 保存用户名到本地存储
        localStorage.setItem('chatUsername', trimmedUsername)
        
        // 跳转到聊天室
        this.$router.push('/chat')
        
      } catch (error) {
        console.error('登录过程中发生错误:', error)
        alert('登录失败，请重试')
      }
    }
  },
  
  /**
   * 组件挂载时检查是否已有用户名
   */
  mounted() {
    const savedUsername = localStorage.getItem('chatUsername')
    if (savedUsername) {
      this.username = savedUsername
    }
  }
}
</script>

<style scoped>
.login-container {
  width: 100%;
  height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
}

.login-card {
  width: 100%;
  max-width: 400px;
  text-align: center;
}

.login-title {
  font-size: 28px;
  font-weight: 700;
  color: #2d3748;
  margin-bottom: 8px;
}

.login-subtitle {
  font-size: 16px;
  color: #718096;
  margin-bottom: 32px;
}

.login-form {
  margin-bottom: 24px;
}

.form-group {
  margin-bottom: 24px;
  text-align: left;
}

.form-label {
  display: block;
  font-size: 14px;
  font-weight: 600;
  color: #4a5568;
  margin-bottom: 8px;
}

.form-input {
  width: 100%;
}

.login-btn {
  width: 100%;
  font-size: 18px;
  padding: 16px;
}

.login-btn:disabled {
  opacity: 0.6;
  cursor: not-allowed;
  transform: none;
}

.login-info {
  padding: 16px;
  background: #f7fafc;
  border-radius: 8px;
  border-left: 4px solid #667eea;
}

.login-info p {
  font-size: 14px;
  color: #4a5568;
  margin: 0;
}
</style>