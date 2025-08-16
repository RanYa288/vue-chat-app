<!--
  聊天室主组件
  提供实时聊天功能，包括消息显示、发送和用户管理
-->
<template>
  <div class="chat-container">
    <!-- 聊天室头部 -->
    <div class="chat-header">
      <div class="header-left">
        <h2 class="room-title">💬 在线聊天室</h2>
        <span class="user-info">欢迎，{{ currentUser }}</span>
      </div>
      <div class="header-right">
        <span class="online-count">在线用户: {{ onlineUsers.length }}</span>
        <button @click="logout" class="btn btn-logout">退出</button>
      </div>
    </div>

    <div class="chat-main">
      <!-- 在线用户列表 -->
      <div class="users-sidebar">
        <h3 class="sidebar-title">在线用户</h3>
        <div class="users-list">
          <div 
            v-for="user in onlineUsers" 
            :key="user.id"
            class="user-item"
            :class="{ 'current-user': user.name === currentUser }"
          >
            <div class="user-avatar">{{ user.name.charAt(0).toUpperCase() }}</div>
            <span class="user-name">{{ user.name }}</span>
            <span v-if="user.name === currentUser" class="user-badge">我</span>
          </div>
        </div>
      </div>

      <!-- 聊天区域 -->
      <div class="chat-area">
        <!-- 消息列表 -->
        <div class="messages-container" ref="messagesContainer">
          <div 
            v-for="message in messages" 
            :key="message.id"
            class="message-item"
            :class="{ 'own-message': message.user === currentUser }"
          >
            <div class="message-header">
              <span class="message-user">{{ message.user }}</span>
              <span class="message-time">{{ formatTime(message.timestamp) }}</span>
            </div>
            <div class="message-content">{{ message.content }}</div>
          </div>
          
          <!-- 空状态 -->
          <div v-if="messages.length === 0" class="empty-state">
            <p>🎉 开始你的第一条消息吧！</p>
          </div>
        </div>

        <!-- 消息输入区域 -->
        <div class="message-input-area">
          <form @submit.prevent="sendMessage" class="message-form">
            <input
              v-model="newMessage"
              type="text"
              class="input message-input"
              placeholder="输入消息..."
              maxlength="500"
              :disabled="!isConnected"
            />
            <button 
              type="submit" 
              class="btn btn-primary send-btn"
              :disabled="!newMessage.trim() || !isConnected"
            >
              发送
            </button>
          </form>
          <div class="input-info">
            <span class="connection-status" :class="{ 'connected': isConnected }">
              {{ isConnected ? '🟢 已连接' : '🔴 连接中...' }}
            </span>
            <span class="char-count">{{ newMessage.length }}/500</span>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
/**
 * 聊天室组件类
 * 管理聊天消息、用户状态和实时通信
 */
export default {
  name: 'ChatRoom',
  
  data() {
    return {
      currentUser: '', // 当前用户名
      newMessage: '', // 新消息输入
      messages: [], // 消息列表
      onlineUsers: [], // 在线用户列表
      isConnected: false, // 连接状态
      messageIdCounter: 1 // 消息ID计数器
    }
  },
  
  methods: {
    /**
     * 发送消息
     */
    sendMessage() {
      try {
        const messageContent = this.newMessage.trim()
        
        if (!messageContent) {
          return
        }
        
        // 创建新消息对象
        const message = {
          id: this.messageIdCounter++,
          user: this.currentUser,
          content: messageContent,
          timestamp: new Date()
        }
        
        // 添加到消息列表
        this.messages.push(message)
        
        // 清空输入框
        this.newMessage = ''
        
        // 滚动到底部
        this.$nextTick(() => {
          this.scrollToBottom()
        })
        
        // 模拟其他用户的回复（演示用）
        this.simulateReply()
        
      } catch (error) {
        console.error('发送消息时发生错误:', error)
        alert('发送失败，请重试')
      }
    },
    
    /**
     * 模拟其他用户回复（演示功能）
     */
    simulateReply() {
      const replies = [
        '你好！👋',
        '很高兴见到你！',
        '今天天气不错呢 ☀️',
        '你在做什么？',
        '这个聊天室很棒！',
        '我也在学习Vue 📚',
        '有什么好玩的推荐吗？',
        '晚安！🌙'
      ]
      
      const botUsers = ['小助手', '机器人', 'AI助手', '系统']
      
      // 随机延迟回复
      setTimeout(() => {
        if (Math.random() > 0.3) { // 70%概率回复
          const reply = replies[Math.floor(Math.random() * replies.length)]
          const botUser = botUsers[Math.floor(Math.random() * botUsers.length)]
          
          const message = {
            id: this.messageIdCounter++,
            user: botUser,
            content: reply,
            timestamp: new Date()
          }
          
          this.messages.push(message)
          
          this.$nextTick(() => {
            this.scrollToBottom()
          })
        }
      }, Math.random() * 3000 + 1000) // 1-4秒随机延迟
    },
    
    /**
     * 滚动消息列表到底部
     */
    scrollToBottom() {
      const container = this.$refs.messagesContainer
      if (container) {
        container.scrollTop = container.scrollHeight
      }
    },
    
    /**
     * 格式化时间显示
     * @param {Date} timestamp - 时间戳
     * @returns {string} 格式化后的时间字符串
     */
    formatTime(timestamp) {
      const now = new Date()
      const messageTime = new Date(timestamp)
      const diffInMinutes = Math.floor((now - messageTime) / (1000 * 60))
      
      if (diffInMinutes < 1) {
        return '刚刚'
      } else if (diffInMinutes < 60) {
        return `${diffInMinutes}分钟前`
      } else {
        return messageTime.toLocaleTimeString('zh-CN', {
          hour: '2-digit',
          minute: '2-digit'
        })
      }
    },
    
    /**
     * 退出登录
     */
    logout() {
      try {
        localStorage.removeItem('chatUsername')
        this.$router.push('/login')
      } catch (error) {
        console.error('退出登录时发生错误:', error)
      }
    },
    
    /**
     * 初始化聊天室
     */
    initializeChatRoom() {
      // 模拟连接状态
      setTimeout(() => {
        this.isConnected = true
      }, 1000)
      
      // 初始化在线用户列表
      this.onlineUsers = [
        { id: 1, name: this.currentUser },
        { id: 2, name: '小助手' },
        { id: 3, name: '机器人' }
      ]
      
      // 添加欢迎消息
      this.messages.push({
        id: this.messageIdCounter++,
        user: '系统',
        content: `欢迎 ${this.currentUser} 加入聊天室！`,
        timestamp: new Date()
      })
    }
  },
  
  /**
   * 组件挂载时的初始化
   */
  mounted() {
    // 获取当前用户名
    this.currentUser = localStorage.getItem('chatUsername')
    
    // 如果没有用户名，跳转到登录页
    if (!this.currentUser) {
      this.$router.push('/login')
      return
    }
    
    // 初始化聊天室
    this.initializeChatRoom()
  }
}
</script>

<style scoped>
.chat-container {
  width: 100%;
  height: 100vh;
  display: flex;
  flex-direction: column;
  background: #f5f7fa;
}

.chat-header {
  background: white;
  padding: 16px 24px;
  border-bottom: 1px solid #e2e8f0;
  display: flex;
  justify-content: space-between;
  align-items: center;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.header-left {
  display: flex;
  align-items: center;
  gap: 16px;
}

.room-title {
  font-size: 20px;
  font-weight: 600;
  color: #2d3748;
  margin: 0;
}

.user-info {
  font-size: 14px;
  color: #718096;
}

.header-right {
  display: flex;
  align-items: center;
  gap: 16px;
}

.online-count {
  font-size: 14px;
  color: #4a5568;
}

.btn-logout {
  background: #e53e3e;
  color: white;
  padding: 8px 16px;
  font-size: 14px;
}

.btn-logout:hover {
  background: #c53030;
}

.chat-main {
  flex: 1;
  display: flex;
  overflow: hidden;
}

.users-sidebar {
  width: 250px;
  background: white;
  border-right: 1px solid #e2e8f0;
  padding: 20px;
  overflow-y: auto;
}

.sidebar-title {
  font-size: 16px;
  font-weight: 600;
  color: #2d3748;
  margin-bottom: 16px;
}

.users-list {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.user-item {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 12px;
  border-radius: 8px;
  transition: background-color 0.2s;
}

.user-item:hover {
  background: #f7fafc;
}

.user-item.current-user {
  background: #e6fffa;
  border: 1px solid #38b2ac;
}

.user-avatar {
  width: 32px;
  height: 32px;
  border-radius: 50%;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: 600;
  font-size: 14px;
}

.user-name {
  flex: 1;
  font-size: 14px;
  color: #2d3748;
}

.user-badge {
  background: #38b2ac;
  color: white;
  padding: 2px 8px;
  border-radius: 12px;
  font-size: 12px;
}

.chat-area {
  flex: 1;
  display: flex;
  flex-direction: column;
  background: white;
}

.messages-container {
  flex: 1;
  padding: 20px;
  overflow-y: auto;
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.message-item {
  display: flex;
  flex-direction: column;
  max-width: 70%;
}

.message-item.own-message {
  align-self: flex-end;
  align-items: flex-end;
}

.message-header {
  display: flex;
  gap: 8px;
  margin-bottom: 4px;
  font-size: 12px;
  color: #718096;
}

.own-message .message-header {
  flex-direction: row-reverse;
}

.message-content {
  background: #f7fafc;
  padding: 12px 16px;
  border-radius: 16px;
  font-size: 14px;
  line-height: 1.5;
  color: #2d3748;
  word-wrap: break-word;
}

.own-message .message-content {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
}

.empty-state {
  text-align: center;
  color: #a0aec0;
  font-size: 16px;
  margin-top: 40px;
}

.message-input-area {
  padding: 20px;
  border-top: 1px solid #e2e8f0;
  background: #f8f9fa;
}

.message-form {
  display: flex;
  gap: 12px;
  margin-bottom: 8px;
}

.message-input {
  flex: 1;
}

.send-btn {
  padding: 12px 24px;
  white-space: nowrap;
}

.send-btn:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}

.input-info {
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-size: 12px;
  color: #718096;
}

.connection-status.connected {
  color: #38a169;
}

.char-count {
  color: #a0aec0;
}

/* 响应式设计 */
@media (max-width: 768px) {
  .users-sidebar {
    display: none;
  }
  
  .message-item {
    max-width: 85%;
  }
  
  .chat-header {
    padding: 12px 16px;
  }
  
  .room-title {
    font-size: 18px;
  }
}
</style>