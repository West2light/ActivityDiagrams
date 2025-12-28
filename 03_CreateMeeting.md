# Activity Diagram: Create Meeting

## Mô tả
Quy trình tạo cuộc họp mới trong hệ thống. Chỉ ADMIN và HOST có quyền tạo meeting.

## Activity Diagram

```mermaid
flowchart TD
    Start([User click 'Create Meeting']) --> CheckAuth{User đã<br/>login?}
    
    CheckAuth -->|No| RedirectLogin[Redirect to Login page]
    RedirectLogin --> End1([End])
    
    CheckAuth -->|Yes| CheckRole{User role =<br/>ADMIN/HOST?}
    
    CheckRole -->|No - USER role| ShowError1[Hiển thị lỗi:<br/>'Bạn không có quyền tạo meeting']
    ShowError1 --> End2([End])
    
    CheckRole -->|Yes| ShowForm[Hiển thị form tạo meeting]
    ShowForm --> FillForm[User nhập thông tin:<br/>- Title<br/>- Description<br/>- Scheduled Start<br/>- Scheduled End<br/>- Max Participants]
    
    FillForm --> ClickCreate[Click 'Create']
    ClickCreate --> FE_Validate{Frontend<br/>validate?}
    
    FE_Validate -->|Invalid| ShowValidationError[Hiển thị lỗi validation:<br/>- Title required<br/>- End \u003e Start time]
    ShowValidationError --> FillForm
    
    FE_Validate -->|Valid| SendRequest[POST /api/meetings<br/>với Bearer token]
    SendRequest --> BE_Receive[Backend nhận request]
    
    BE_Receive --> BE_ValidateJWT{JWT token<br/>valid?}
    BE_ValidateJWT -->|No| Return401[Return 401<br/>Unauthorized]
    Return401 --> FE_ShowError2[Hiển thị 'Session hết hạn']
    FE_ShowError2 --> RedirectLogin
    
    BE_ValidateJWT -->|Yes| BE_CheckRole{User role =<br/>ADMIN/HOST?}
    BE_CheckRole -->|No| Return403[Return 403<br/>Forbidden]
    Return403 --> FE_ShowError3[Hiển thị 'Không có quyền']
    FE_ShowError3 --> End3([End])
    
    BE_CheckRole -->|Yes| BE_GenerateData[Generate:<br/>- UUID for meeting<br/>- Join code 6 digits<br/>- Stream key]
    
    BE_GenerateData --> BE_CreateEntity[Tạo MeetingsEntity:<br/>- host_id = current user<br/>- status = SCHEDULED<br/>- createdAt = now]
    
    BE_CreateEntity --> BE_SaveDB[Lưu vào PostgreSQL<br/>meetings table]
    BE_SaveDB --> BE_CheckSuccess{Save<br/>success?}
    
    BE_CheckSuccess -->|No| Return500[Return 500<br/>Database error]
    Return500 --> FE_ShowError4[Hiển thị 'Lỗi hệ thống']
    FE_ShowError4 --> End4([End])
    
    BE_CheckSuccess -->|Yes| BE_CreateLiveSession[Tạo LiveSessionEntity:<br/>- meeting_id<br/>- status = PENDING]
    BE_CreateLiveSession --> BE_SaveSession[Lưu live_session<br/>vào DB]
    
    BE_SaveSession --> BE_CreateResponse[Tạo MeetingDto response]
    BE_CreateResponse --> BE_Return201[Return 201 Created<br/>với meeting data]
    
    BE_Return201 --> FE_Receive[Frontend nhận response]
    FE_Receive --> FE_ShowSuccess[Hiển thị toast<br/>'Meeting created successfully']
    FE_ShowSuccess --> FE_UpdateList[Refresh meeting list<br/>hoặc redirect]
    
    FE_UpdateList --> Decision{Next action?}
    Decision -->|Start now| NavigateToRoom[Navigate to meeting room]
    NavigateToRoom --> End5([End: Meeting active])
    
    Decision -->|Schedule later| ShowDetails[Hiển thị meeting details<br/>với join code]
    ShowDetails --> End6([End: Meeting scheduled])
    
    style Start fill:#90EE90
    style End1 fill:#FFB6C1
    style End2 fill:#FFB6C1
    style End3 fill:#FFB6C1
    style End4 fill:#FFB6C1
    style End5 fill:#90EE90
    style End6 fill:#90EE90
    style BE_GenerateData fill:#87CEEB
    style BE_SaveDB fill:#FFD700
```

## Request & Response

### Request
```json
POST /api/meetings
Authorization: Bearer eyJhbGci...
Content-Type: application/json

{
  "title": "Weekly Team Meeting",
  "description": "Discuss project progress",
  "scheduledStart": "2025-12-30T10:00:00Z",
  "scheduledEnd": "2025-12-30T11:00:00Z",
  "maxParticipants": 50
}
```

### Response (Success - 201 Created)
```json
{
  "id": "uuid-meeting-123",
  "title": "Weekly Team Meeting",
  "description": "Discuss project progress",
  "hostId": "uuid-user-456",
  "hostName": "John Doe",
  "joinCode": "ABC123",
  "streamKey": "stream_xyz789",
  "scheduledStart": "2025-12-30T10:00:00Z",
  "scheduledEnd": "2025-12-30T11:00:00Z",
  "maxParticipants": 50,
  "status": "SCHEDULED",
  "createdAt": "2025-12-28T22:30:00Z",
  "liveSession": {
    "id": "uuid-session-789",
    "meetingId": "uuid-meeting-123",
    "status": "PENDING"
  }
}
```

### Response (Error - 403 Forbidden)
```json
{
  "error": "Only ADMIN and HOST can create meetings"
}
```

## Backend Logic

### Permission Check
```java
@PostMapping("/meetings")
@PreAuthorize("hasAnyRole('ADMIN', 'HOST')")
public ResponseEntity<MeetingDto> createMeeting(
    @RequestBody CreateMeetingRequest request,
    Authentication auth
) {
    UserEntity user = (UserEntity) auth.getPrincipal();
    
    // Generate unique join code
    String joinCode = generateJoinCode(); // ABC123
    
    // Create meeting entity
    MeetingsEntity meeting = new MeetingsEntity();
    meeting.setHostId(user.getId());
    meeting.setJoinCode(joinCode);
    meeting.setStatus(MeetingStatus.SCHEDULED);
    // ... set other fields
    
    // Save to database
    meeting = meetingRepository.save(meeting);
    
    // Create associated live session
    LiveSessionEntity session = new LiveSessionEntity();
    session.setMeetingId(meeting.getId());
    session.setStatus(SessionStatus.PENDING);
    liveSessionRepository.save(session);
    
    return ResponseEntity.status(201).body(toDto(meeting));
}
```

## Business Rules
- Only ADMIN and HOST roles can create meetings
- Join code must be unique (6 alphanumeric characters)
- Scheduled end time must be after start time
- Max participants default: 100, minimum: 2, maximum: 1000
- Meeting status starts as SCHEDULED
- Automatically creates associated LiveSession entity
