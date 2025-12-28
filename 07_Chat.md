# Activity Diagram: Chat trong Meeting

## Mô tả
Quy trình gửi và nhận tin nhắn chat real-time trong cuộc họp sử dụng SocketIO.

## Activity Diagram

```mermaid
flowchart TD
    Start([User trong meeting room]) --> ChatUI[Chat panel hiển thị<br/>bên cạnh video grid]
    ChatUI --> TypeMessage[User nhập tin nhắn<br/>trong text input]
    
    TypeMessage --> ClickSend[Click Send hoặc<br/>Press Enter]
    ClickSend --> FE_Validate{Validation}
    
    FE_Validate -->|Empty| ShowError1[Hiển thị lỗi:<br/>'Message cannot be empty']
    ShowError1 --> TypeMessage
    
    FE_Validate -->|Too long| ShowError2[Hiển thị lỗi:<br/>'Max 1000 characters']
    ShowError2 --> TypeMessage
    
    FE_Validate -->|Valid| CheckConnection{SocketIO<br/>connected?}
    
    CheckConnection -->|No| ShowError3[Hiển thị lỗi:<br/>'Connection lost']
    ShowError3 --> Retry{Retry?}
    Retry -->|Yes| Reconnect[Reconnect SocketIO]
    Reconnect --> CheckConnection
    Retry -->|No| End1([End])
    
    CheckConnection -->|Yes| PrepareData[Chuẩn bị message data:<br/>roomId, senderId<br/>senderName, content<br/>timestamp]
    
    PrepareData --> EmitMessage[Socket emit<br/>'send-message']
    EmitMessage --> AddToLocalUI[Thêm message vào UI<br/>trạng thái 'Sending...']
    
    AddToLocalUI --> BE_Receive[Backend nhận<br/>send-message event]
    BE_Receive --> BE_Validate{Validate}
    
    BE_Validate -->|Invalid room| BE_SendError1[Emit 'message-error'<br/>to sender]
    BE_SendError1 --> FE_ShowError4[Hiển thị lỗi]
    FE_ShowError4 --> UpdateUIFailed[Update message:<br/>trạng thái 'Failed']
    UpdateUIFailed --> RetryOption{Retry?}
    RetryOption -->|Yes| EmitMessage
    RetryOption -->|No| End2([End])
    
    BE_Validate -->|User not in room| BE_SendError2[Emit error:<br/>'Not in room']
    BE_SendError2 --> FE_ShowError5[Hiển thị lỗi]
    FE_ShowError5 --> End3([End])
    
    BE_Validate -->|Valid| BE_CreateMessage[Tạo ChatMessageEntity:<br/>- Generate UUID<br/>- Set meeting_id<br/>- Set sender_id<br/>- Set content<br/>- Set sentAt]
    
    BE_CreateMessage --> BE_SaveDB[Save to PostgreSQL<br/>chat_messages table]
    BE_SaveDB --> BE_CheckSave{Save<br/>success?}
    
    BE_CheckSave -->|No| BE_LogError[Log error]
    BE_LogError --> BE_Continue[Continue anyway<br/>broadcast in-memory]
    BE_CheckSave -->|Yes| BE_Continue
    
    BE_Continue --> BE_Broadcast["Broadcast to room:<br/>'new-message' event"]
    BE_Broadcast --> FE_AllReceive[All participants<br/>nhận message]
    
    FE_AllReceive --> FE_IsSender{Message từ<br/>bản thân?}
    
    FE_IsSender -->|Yes| UpdateUISent[Update message:<br/>trạng thái 'Sent'<br/>show checkmark]
    UpdateUISent --> ScrollToBottom
    
    FE_IsSender -->|No| AddToChat[Thêm message vào<br/>chat history]
    AddToChat --> PlaySound{Notification<br/>enabled?}
    
    PlaySound -->|Yes| PlayNotification[Play sound<br/>show badge]
    PlaySound -->|No| ScrollToBottom
    PlayNotification --> ScrollToBottom[Auto scroll to bottom<br/>nếu đang ở cuối]
    
    ScrollToBottom --> UpdateBadge{Tab đang<br/>focus?}
    UpdateBadge -->|No| IncrementBadge[Increment unread count<br/>hiển thị badge]
    UpdateBadge -->|Yes| MarkAsRead[Mark as read]
    
    IncrementBadge --> End4([End: Message delivered])
    MarkAsRead --> End4
    
    style Start fill:#90EE90
    style End1 fill:#FFB6C1
    style End2 fill:#FFB6C1
    style End3 fill:#FFB6C1
    style End4 fill:#90EE90
    style BE_Broadcast fill:#87CEEB
    style BE_SaveDB fill:#FFD700
```

## Socket Events

### Send Message
```javascript
// Frontend emit
socket.emit('send-message', {
  roomId: 'uuid-meeting-123',
  senderId: socket.id,
  senderName: 'John Doe',
  content: 'Hello everyone!',
  timestamp: new Date().toISOString()
})
```

### Receive Message
```javascript
// Backend broadcast to all in room
socket.to(roomId).emit('new-message', {
  id: 'uuid-msg-456',
  meetingId: 'uuid-meeting-123',
  senderId: 'uuid-user-789',
  senderName: 'John Doe',
  content: 'Hello everyone!',
  sentAt: '2025-12-28T22:30:45Z',
  type: 'TEXT' // TEXT, SYSTEM, FILE
})
```

### System Messages
```javascript
// Meeting started
socket.to(roomId).emit('new-message', {
  id: 'uuid-system-msg',
  type: 'SYSTEM',
  content: 'Meeting has started',
  sentAt: '2025-12-28T22:30:00Z'
})

// User joined
socket.to(roomId).emit('new-message', {
  id: 'uuid-system-msg',
  type: 'SYSTEM',
  content: 'John Doe joined the meeting',
  sentAt: '2025-12-28T22:30:15Z'
})
```

## Backend Implementation

```java
@OnEvent("send-message")
public void handleSendMessage(SocketIOClient client, ChatMessageData data) {
    String roomId = data.getRoomId();
    String senderId = data.getSenderId();
    
    // Validate user in room
    if (!roomManager.getRoomParticipants(roomId).contains(client.getSessionId())) {
        client.sendEvent("message-error", "You are not in this room");
        return;
    }
    
    // Create chat message entity
    ChatMessageEntity message = new ChatMessageEntity();
    message.setMeetingId(roomId);
    message.setSenderId(roomManager.getAuthId(client.getSessionId()));
    message.setSenderName(roomManager.getUsername(client.getSessionId()));
    message.setContent(data.getContent());
    message.setType(MessageType.TEXT);
    message.setSentAt(LocalDateTime.now());
    
    // Save to database (async)
    try {
        chatMessageRepository.save(message);
    } catch (Exception e) {
        log.error("Failed to save chat message", e);
        // Continue anyway, broadcast the message
    }
    
    // Broadcast to all in room (including sender for confirmation)
    ChatMessageDto dto = ChatMessageDto.fromEntity(message);
    server.getRoomOperations(roomId).sendEvent("new-message", dto);
}
```

## Frontend Implementation

```jsx
const ChatPanel = ({ roomId }) => {
  const [messages, setMessages] = useState([])
  const [inputValue, setInputValue] = useState('')
  const [isTyping, setIsTyping] = useState(false)
  const messagesEndRef = useRef(null)
  const { socket } = useSocket()
  const { user } = useAuth()
  
  useEffect(() => {
    // Listen for new messages
    socket.on('new-message', (message) => {
      setMessages(prev => [...prev, message])
      
      // Play notification if not from self
      if (message.senderId !== user.id) {
        playNotificationSound()
      }
    })
    
    // Listen for typing indicator
    socket.on('user-typing', (data) => {
      setIsTyping(data.isTyping)
    })
    
    return () => {
      socket.off('new-message')
      socket.off('user-typing')
    }
  }, [socket])
  
  useEffect(() => {
    // Auto scroll to bottom
    messagesEndRef.current?.scrollIntoView({ behavior: 'smooth' })
  }, [messages])
  
  const handleSendMessage = () => {
    if (!inputValue.trim()) return
    
    const tempId = `temp-${Date.now()}`
    const message = {
      id: tempId,
      roomId,
      senderId: user.id,
      senderName: user.fullname,
      content: inputValue,
      timestamp: new Date().toISOString(),
      status: 'sending'
    }
    
    // Add to UI immediately (optimistic update)
    setMessages(prev => [...prev, message])
    
    // Send via socket
    socket.emit('send-message', message, (ack) => {
      // Update status on acknowledgment
      setMessages(prev => prev.map(msg => 
        msg.id === tempId 
          ? { ...msg, status: 'sent', id: ack.messageId }
          : msg
      ))
    })
    
    setInputValue('')
  }
  
  const handleTyping = useDebouncedCallback(() => {
    socket.emit('typing-indicator', {
      roomId,
      userId: user.id,
      isTyping: true
    })
    
    setTimeout(() => {
      socket.emit('typing-indicator', {
        roomId,
        userId: user.id,
        isTyping: false
      })
    }, 3000)
  }, 300)
  
  return (
    <div className="chat-panel">
      <div className="messages-container">
        {messages.map((msg) => (
          <ChatMessage 
            key={msg.id}
            message={msg}
            isOwn={msg.senderId === user.id}
          />
        ))}
        <div ref={messagesEndRef} />
      </div>
      
      {isTyping && (
        <div className="typing-indicator">
          Someone is typing...
        </div>
      )}
      
      <div className="input-container">
        <input
          type="text"
          value={inputValue}
          onChange={(e) => {
            setInputValue(e.target.value)
            handleTyping()
          }}
          onKeyPress={(e) => {
            if (e.key === 'Enter' && !e.shiftKey) {
              e.preventDefault()
              handleSendMessage()
            }
          }}
          placeholder="Type a message..."
          maxLength={1000}
        />
        <button onClick={handleSendMessage}>
          Send
        </button>
      </div>
    </div>
  )
}
```

## Database Schema

```sql
CREATE TABLE chat_messages (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    meeting_id UUID NOT NULL REFERENCES meetings(id) ON DELETE CASCADE,
    sender_id UUID NOT NULL REFERENCES users(id),
    sender_name VARCHAR(255) NOT NULL,
    content TEXT NOT NULL,
    type VARCHAR(50) DEFAULT 'TEXT', -- TEXT, SYSTEM, FILE
    sent_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    edited_at TIMESTAMP,
    is_deleted BOOLEAN DEFAULT FALSE,
    
    INDEX idx_meeting_id (meeting_id),
    INDEX idx_sent_at (sent_at)
);
```

## Features

### Message Types
- **TEXT:** Normal user messages
- **SYSTEM:** Auto-generated (user joined/left, meeting started/ended)
- **FILE:** File sharing (future feature)

### Rich Features
- **Typing Indicator:** Show when others are typing
- **Read Receipts:** Show message delivery status (sent, delivered, read)
- **Emoji Support:** Full Unicode emoji support
- **Link Preview:** Auto-detect and preview URLs
- **Mentions:** @username mentions with notifications
- **Message Editing:** Edit sent messages (within 5 minutes)
- **Message Deletion:** Delete messages (soft delete)

### Optimizations
- **Lazy Loading:** Load older messages on scroll up
- **Pagination:** 50 messages per page
- **Virtual Scrolling:** For performance with 1000+ messages
- **Debounced Typing:** 300ms debounce for typing indicator
- **Message Batching:** Batch multiple rapid messages

## Business Rules
- Max message length: 1000 characters
- Messages saved to database for history
- System messages not savable (real-time only)
- Chat history available after meeting ends
- Can export chat transcript (future feature)
