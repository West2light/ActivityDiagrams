# Activity Diagram: Logout Process

## Mô tả
Quy trình đăng xuất người dùng khỏi hệ thống.

## Activity Diagram

```mermaid
flowchart TD
    Start([User click Logout button]) --> FE_Confirm{Hiển thị<br/>confirmation?}
    
    FE_Confirm -->|Yes| ShowConfirm[Hiển thị modal<br/>'Bạn có chắc muốn đăng xuất?']
    ShowConfirm --> UserDecision{User chọn}
    UserDecision -->|Cancel| End1([End: Không logout])
    UserDecision -->|Confirm| Proceed[Tiếp tục logout]
    
    FE_Confirm -->|No| Proceed
    
    Proceed --> CheckMeeting{User đang trong<br/>meeting?}
    
    CheckMeeting -->|Yes| LeaveRoom[Socket.IO emit<br/>'leave-room']
    LeaveRoom --> StopStreams[Dừng local media stream<br/>camera/mic]
    StopStreams --> ClosePeers[Đóng tất cả<br/>PeerConnections]
    ClosePeers --> DisconnectSocket[Disconnect SocketIO]
    DisconnectSocket --> ClearLocalData
    
    CheckMeeting -->|No| ClearLocalData[Xóa localStorage:<br/>- accessToken<br/>- user info]
    
    ClearLocalData --> ClearStore[Clear Redux/Zustand store:<br/>- user state<br/>- auth state]
    ClearStore --> ClearSessionData[Clear session data:<br/>- active meeting ID<br/>- cached videos]
    
    ClearSessionData --> OptionalBackend{Call backend<br/>logout endpoint?}
    
    OptionalBackend -->|Yes| CallLogout[POST /api/auth/logout<br/>với old token]
    CallLogout --> BE_Receive[Backend nhận request]
    BE_Receive --> BE_Invalidate[Invalidate token<br/>trong blacklist]
    BE_Invalidate --> BE_Return200[Return 200 OK]
    BE_Return200 --> FE_Redirect
    
    OptionalBackend -->|No| FE_Redirect[Redirect đến<br/>Login page]
    
    FE_Redirect --> ShowMessage[Hiển thị toast<br/>'Đăng xuất thành công']
    ShowMessage --> End2([End: User logged out])
    
    style Start fill:#90EE90
    style End1 fill:#FFB6C1
    style End2 fill:#90EE90
    style ClearLocalData fill:#FFD700
    style LeaveRoom fill:#FF6B6B
```

## Implementation Notes

### Frontend Cleanup Checklist
```javascript
// 1. Xóa localStorage
localStorage.removeItem('accessToken')
localStorage.removeItem('user')
localStorage.removeItem('refreshToken') // nếu có

// 2. Clear Zustand store
useAuthStore.getState().logout()
useMeetingStore.getState().reset()

// 3. Disconnect SocketIO
socket.disconnect()

// 4. Stop media streams
localStream?.getTracks().forEach(track => track.stop())

// 5. Close peer connections
Object.values(peers).forEach(pc => pc.close())

// 6. Navigate to login
navigate('/login', { replace: true })
```

### Backend Logout (Optional)
```java
@PostMapping("/auth/logout")
public ResponseEntity<Void> logout(
    @RequestHeader("Authorization") String authHeader
) {
    String token = authHeader.replace("Bearer ", "");
    
    // Add token to blacklist (Redis)
    tokenBlacklistService.addToBlacklist(token);
    
    return ResponseEntity.ok().build();
}
```

## Security Notes
- Token vẫn valid cho đến khi hết hạn (24h) nếu không implement token blacklist
- Nếu cần immediate invalidation, implement Redis-based token blacklist
- Clear tất cả sensitive data khỏi browser memory
- Redirect với `replace: true` để prevent back button issues
