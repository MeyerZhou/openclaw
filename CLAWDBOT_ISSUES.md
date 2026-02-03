# Clawdbot使用问题记录

## 问题1：Gateway重启后WebSocket断开，消息队列积压

### 症状
- Gateway重启后自动连接WhatsApp
- WebUI显示"准备输出"
- 消息积压在队列中
- 必须刷新WebUI才能看到新消息

### 日志
```
[ws] webchat disconnected code=1001 reason=n/a
[ws] webchat connected conn=xxx
Gateway继续运行，但WebSocket连接未正确恢复
```

### 影响
- WhatsApp消息延迟送达
- 用户体验差
- Telegram可能也有同样问题

### 重现步骤
1. kill Gateway进程（PID）
2. LaunchAgent自动重启
3. Gateway恢复运行
4. WebSocket连接断开
5. 消息队列积压

### 期望行为
- Gateway重启后自动恢复WebSocket连接
- 消息队列正确推送
- 无需刷新页面

### 状态
🔴 待修复

---

## 问题2：LaunchAgent配置和自动重启

### 症状
- 终端意外关闭 → Gateway进程终止
- 需要手动重启Gateway

### 日志
```
14:05:51 [gateway] signal SIGTERM received
14:05:51 [gateway] received SIGTERM; shutting down
```

### 解决方案
配置KeepAlive和RunAtLoad：
```xml
<key>RunAtLoad</key>
<true/>
<key>KeepAlive</key>
<true/>
```

### 测试结果
- kill进程后LaunchAgent自动重启 ✅
- 进程PID更新
- Gateway恢复运行 ✅

### 状态
✅ 已解决

---

## 问题3：Brave Search API配置

### 症状
web_search工具无法使用

### 日志
```
missing_brave_api_key
```

### 解决方案
1. 在Brave官网申请API Key：https://brave.com/search/api/
2. 配置到Clawdbot：
```bash
# 在配置文件中添加
{
  "tools": {
    "web": {
      "search": {
        "provider": "brave",
        "apiKey": "YOUR_API_KEY"
      }
    }
  }
}
```

### 状态
✅ 已解决

---

## 问题4：WhatsApp多渠道消息

### 配置
- Telegram：已配置
- WhatsApp：已配置

### 状态
✅ 已配置

---

## 问题5：exec命令执行失败

### 症状
```
[tools] exec failed: Command exited with code 1
```

### 可能原因
- 命令不存在
- 权限问题
- 命令返回错误

### 日志
```
14:11:44 [tools] exec failed: Command exited with code 1
```

### 状态
🔴 待排查

---

## 问题6：MiniMax模型切换

### 配置
- 之前：GLM-4.7
- 现在：MiniMax-M2.1

### 优势
- 上下文长度：100万token
- 适合长文档处理

### 状态
✅ 已切换

---

## 建议改进

1. **WebSocket持久化**
   - 实现消息队列持久化
   - 改进重连机制
   - 自动恢复未送达消息

2. **进程监控**
   - 确保KeepAlive正常工作
   - 监控进程健康状态

3. **错误处理**
   - 改进exec命令错误提示
   - 记录详细错误日志

---

## 相关配置

### LaunchAgent路径
```
~/Library/LaunchAgents/com.clawdbot.gateway.plist
```

### Gateway日志
```
~/.clawdbot/logs/gateway.log
~/.clawdbot/logs/gateway.err.log
```

### Clawdbot配置
```
~/.clawdbot/clawdbot.json
```

---

## 环境信息

- OS: macOS ARM64
- Clawdbot版本: 2026.1.24-3
- Node版本: v22.22.0
- Gateway端口: 18789

---

## 创建时间
2026-02-03

## 作者
MeyerZhou
