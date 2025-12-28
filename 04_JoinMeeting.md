# Activity Diagram: Join Meeting & End Meeting

## Mô tả
Quy trình tham gia và kết thúc cuộc họp với WebRTC video streaming.

## Activity Diagram: Join Meeting

```mermaid
flowchart TD
    Start([User click 'Join Meeting']) --> InputMethod{Phương thức join?}
    
    InputMethod -->|Join Code| EnterCode[Nhập 6-digit join code]
    InputMethod -->|Direct Link| HasMeetingId[Có meeting ID trong URL]
    
    EnterCode --> SubmitCode[Click 'Join']
    HasMeetingId --> FE_CheckAuth
    SubmitCode --> FE_CheckAuth
    
    FE_CheckAuth{User đã<br/>login?} -->|No| RedirectLogin[Redirect to Login<br/>với returnUrl]
    RedirectLogin --> End1([End])
    
    FE_CheckAuth -->|Yes| RequestMedia[Request camera/mic<br/>getUserMedia]
    RequestMedia --> MediaGranted{Permission<br/>granted?}
    
    MediaGranted -->|No| ShowMediaError[Hiển thị lỗi:<br/>'Cần cấp quyền camera/mic']
    ShowMediaError --> RetryMedia{Retry?}
    RetryMedia -->|Yes| RequestMedia
    RetryMedia -->|No| End2([End])
    
    MediaGranted -->|Yes| InitLocalStream[Khởi tạo local media stream]
    InitLocalStream --> ConnectSocket[Connect SocketIO<br/>to server:9092]
    ConnectSocket --> SocketConnected{Socket<br/>connected?}
    
    SocketConnected -->|No| ShowSocketError[Hiển thị lỗi kết nối]
    ShowSocketError --> End3([End])
    
    SocketConnected -->|Yes| EmitJoinRoom[Socket emit 'join-room':<br/>roomId, userId<br/>username, authId]
    
    EmitJoinRoom --> BE_ReceiveJoin[Backend nhận join-room event]
    BE_ReceiveJoin --> BE_ValidateMeeting{Meeting<br/>exists?}
    
    BE_ValidateMeeting -->|No| BE_SendError1[Emit 'error':<br/>'Meeting not found']
    BE_SendError1 --> FE_ShowError1[Hiển thị lỗi]
    FE_ShowError1 --> End4([End])
    
    BE_ValidateMeeting -->|Yes| BE_CheckStatus{Meeting status<br/>= ACTIVE?}
    BE_CheckStatus -->|No| BE_SendError2[Emit 'error':<br/>'Meeting not started']
    BE_SendError2 --> FE_ShowError2[Hiển thị lỗi]
    FE_ShowError2 --> End5([End])
    
    BE_CheckStatus -->|Yes| BE_CheckCapacity{Participants<br/>\u003c maxParticipants?}
    BE_CheckCapacity -->|No| BE_SendError3[Emit 'error':<br/>'Meeting full']
    BE_SendError3 --> FE_ShowError3[Hiển thị lỗi]
    FE_ShowError3 --> End6([End])
    
    BE_CheckCapacity -->|Yes| BE_JoinRoom[Client.joinRoom<br/>Socket.IO room]
    BE_JoinRoom --> BE_AddToRoomManager[RoomManager.addParticipant<br/>track in memory]
    BE_AddToRoomManager --> BE_SaveParticipant[Save to DB:<br/>meeting_participants table]
    
    BE_SaveParticipant --> BE_GetExisting[Get existing participants<br/>trong room]
    BE_GetExisting --> BE_NotifyExisting["Broadcast to existing:<br/>'user-joined' event"]
    
    BE_NotifyExisting --> BE_SendToNewUser[Send to new user:<br/>existing participants list]
    BE_SendToNewUser --> FE_ReceiveParticipants[Frontend nhận participants]
    
    FE_ReceiveParticipants --> FE_CreatePeers[For each existing participant:<br/>createPeerConnection]
    FE_CreatePeers --> FE_CreateOffers[Tạo SDP offers]
    FE_CreateOffers --> FE_SendOffers[Socket emit 'offer'<br/>to each peer]
    
    FE_SendOffers --> WebRTCNegotiation[WebRTC negotiation:<br/>offer/answer/ICE]
    WebRTCNegotiation --> PeerConnected{All peers<br/>connected?}
    
    PeerConnected -->|Yes| ShowVideoGrid[Hiển thị video grid:<br/>local + remote videos]
    ShowVideoGrid --> EnableControls[Enable controls:<br/>mute/unmute, camera]
    EnableControls --> End7([End: User in meeting])
    
    PeerConnected -->|No| WaitForConnection[Hiển thị connecting...]
    WaitForConnection --> Timeout{Timeout<br/>30s?}
    Timeout -->|Yes| ShowPartialError[Một số kết nối thất bại]
    ShowPartialError --> ShowVideoGrid
    Timeout -->|No| PeerConnected
    
    style Start fill:#90EE90
    style End1 fill:#FFB6C1
    style End2 fill:#FFB6C1
    style End3 fill:#FFB6C1
    style End4 fill:#FFB6C1  
    style End5 fill:#FFB6C1
    style End6 fill:#FFB6C1
    style End7 fill:#90EE90
    style WebRTCNegotiation fill:#87CEEB
    style BE_AddToRoomManager fill:#FFD700
```

## Activity Diagram: End Meeting

```mermaid
flowchart TD
    Start([User click 'Leave Meeting'<br/>hoặc Close tab]) --> CheckHost{User là<br/>host?}
    
    CheckHost -->|No - Participant| LeaveProcess[Participant leave process]
    CheckHost -->|Yes - Host| ShowConfirm{Hiển thị<br/>confirmation?}
    
    ShowConfirm -->|Yes| ConfirmDialog[Modal: 'End meeting<br/>for everyone?']
    ConfirmDialog --> HostChoice{Host chọn}
    
    HostChoice -->|Cancel| End1([End])
    HostChoice -->|Leave only| TransferHost[Transfer host<br/>to another participant]
    TransferHost --> LeaveProcess
    HostChoice -->|End for all| EndForAll[End meeting process]
    
    ShowConfirm -->|No| EndForAll
    
    LeaveProcess --> StopLocalStream[Stop local media stream]
    StopLocalStream --> EmitLeaveRoom[Socket emit 'leave-room']
    EmitLeaveRoom --> ClosePeerConnections[Close all PeerConnections]
    ClosePeerConnections --> BE_ReceiveLeave[Backend nhận leave-room]
    
    BE_ReceiveLeave --> BE_RemoveFromRoom[RoomManager.removeParticipant<br/>from memory]
    BE_RemoveFromRoom --> BE_UpdateStatus[Update participant status<br/>left_at timestamp]
    BE_UpdateStatus --> BE_NotifyOthers["Broadcast 'user-left'<br/>to remaining participants"]
    
    BE_NotifyOthers --> FE_OthersReceive[Others: nhận user-left event]
    FE_OthersReceive --> FE_RemovePeer[Xóa peer connection]
    FE_RemovePeer --> FE_RemoveVideo[Xóa video element từ grid]
    FE_RemoveVideo --> DisconnectSocket[Disconnect SocketIO]
    DisconnectSocket --> Navigate[Navigate to<br/>Meeting list page]
    Navigate --> End2([End: Left meeting])
    
    EndForAll --> EmitEndMeeting[Socket emit 'end-meeting']
    EmitEndMeeting --> BE_ReceiveEnd[Backend nhận end-meeting]
    BE_ReceiveEnd --> BE_CheckHostAuth{Request từ<br/>host?}
    
    BE_CheckHostAuth -->|No| BE_Reject[Reject: Only host can end]
    BE_Reject --> End3([End])
    
    BE_CheckHostAuth -->|Yes| BE_UpdateMeetingStatus[Update meeting:<br/>status = ENDED<br/>end_time = now]
    BE_UpdateMeetingStatus --> BE_UpdateSession[Update live_session:<br/>status = ENDED]
    
    BE_UpdateSession --> BE_BroadcastEnd["Broadcast 'meeting-ended'<br/>to all participants"]
    BE_BroadcastEnd --> BE_ClearRoom[Clear room từ RoomManager]
    BE_ClearRoom --> FE_AllReceiveEnd[All participants:<br/>nhận meeting-ended]
    
    FE_AllReceiveEnd --> FE_StopAll[Stop local streams<br/>Close peer connections]
    FE_StopAll --> FE_ShowMessage[Hiển thị:<br/>'Meeting has ended']
    FE_ShowMessage --> FE_AutoRedirect[Auto redirect sau 3s]
    FE_AutoRedirect --> End4([End: Meeting ended])
    
    style Start fill:#90EE90
    style End1 fill:#FFB6C1
    style End2 fill:#90EE90
    style End3 fill:#FFB6C1
    style End4 fill:#90EE90
    style BE_UpdateMeetingStatus fill:#FFD700
    style EmitEndMeeting fill:#FF6B6B
```

## Socket Events

### Join Room Event
```javascript
// Frontend emit
socket.emit('join-room', {
  roomId: 'uuid-meeting-123',
  userId: socket.id,
  authId: 'uuid-user-456',
  username: 'John Doe'
})

// Backend broadcast to existing
socket.to(roomId).emit('user-joined', {
  socketId: newUserSocketId,
  username: 'John Doe',
  userId: 'uuid-user-456'
})
```

### Leave Room Event
```javascript
// Frontend emit
socket.emit('leave-room', {
  roomId: 'uuid-meeting-123',
  userId: socket.id
})

// Backend broadcast
socket.to(roomId).emit('user-left', {
  userId: leavingUserSocketId,
  username: 'John Doe'
})
```

### End Meeting Event
```javascript
// Frontend emit (host only)
socket.emit('end-meeting', {
  roomId: 'uuid-meeting-123',
  hostId: socket.id
})

// Backend broadcast to all
socket.to(roomId).emit('meeting-ended', {
  roomId: 'uuid-meeting-123',
  endedBy: 'Host Name'
})
```

## WebRTC Signaling Flow

```
New User A joins room with existing User B:

1. A → Server: join-room
2. Server → A: user-joined (B's info)
3. A creates PeerConnection for B
4. A → Server → B: offer (SDP)
5. B creates PeerConnection for A
6. B → Server → A: answer (SDP)
7. A ↔ Server ↔ B: ice-candidates (multiple)
8. WebRTC P2P connection established
9. A and B exchange video/audio streams directly
```

## Business Rules

### Join Meeting
- Meeting must be in ACTIVE status
- User must have valid JWT token
- Participants count \u003c maxParticipants
- Media permissions required (camera/mic)
- SocketIO connection to port 9092 required

### Leave Meeting
- Participant can leave anytime
- Host leaving doesn't auto-end meeting (transferable)
- Peer connections closed gracefully
- User marked as left in database with timestamp

### End Meeting
- Only host can end meeting for everyone
- All participants disconnected immediately
- Meeting status changed to ENDED
- Live session marked as ENDED
- Room cleared from RoomManager memory
