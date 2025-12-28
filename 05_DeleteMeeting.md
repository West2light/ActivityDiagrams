# Activity Diagram: Delete Meeting

## Mô tả
Quy trình xóa cuộc họp. Chỉ HOST (owner) và ADMIN có quyền xóa meeting.

## Activity Diagram

```mermaid
flowchart TD
    Start([User click 'Delete Meeting']) --> CheckAuth{User đã<br/>login?}
    
    CheckAuth -->|No| RedirectLogin[Redirect to Login]
    RedirectLogin --> End1([End])
    
    CheckAuth -->|Yes| CheckPermission{User là HOST<br/>hoặc ADMIN?}
    
    CheckPermission -->|No| ShowError1[Hiển thị lỗi:<br/>'Không có quyền xóa']
    ShowError1 --> End2([End])
    
    CheckPermission -->|Yes| CheckMeetingStatus{Meeting<br/>status?}
    
    CheckMeetingStatus -->|ACTIVE| ShowWarning1[Cảnh báo:<br/>'Meeting đang diễn ra']
    ShowWarning1 --> ConfirmActive{Confirm end<br/>và xóa?}
    ConfirmActive -->|No| End3([End])
    ConfirmActive -->|Yes| EndMeetingFirst[End meeting process]
    EndMeetingFirst --> ProceedDelete
    
    CheckMeetingStatus -->|SCHEDULED/ENDED| ShowConfirm[Modal confirmation:<br/>'Xác nhận xóa meeting?']
    ShowConfirm --> UserChoice{User chọn}
    
    UserChoice -->|Cancel| End4([End])
    UserChoice -->|Confirm| ProceedDelete[Proceed with delete]
    
    ProceedDelete --> SendRequest[DELETE /api/meetings/{id}<br/>với Bearer token]
    SendRequest --> BE_Receive[Backend nhận request]
    
    BE_Receive --> BE_ValidateJWT{JWT token<br/>valid?}
    BE_ValidateJWT -->|No| Return401[Return 401<br/>Unauthorized]
    Return401 --> FE_ShowError2[Hiển thị session expired]
    FE_ShowError2 --> RedirectLogin
    
    BE_ValidateJWT -->|Yes| BE_GetMeeting[Load meeting từ DB]
    BE_GetMeeting --> BE_CheckExists{Meeting<br/>exists?}
    
    BE_CheckExists -->|No| Return404[Return 404<br/>Not Found]
    Return404 --> FE_ShowError3[Hiển thị 'Meeting không tồn tại']
    FE_ShowError3 --> End5([End])
    
    BE_CheckExists -->|Yes| BE_CheckOwner{User = host<br/>hoặc ADMIN?}
    
    BE_CheckOwner -->|No| Return403[Return 403<br/>Forbidden]
    Return403 --> FE_ShowError4[Hiển thị 'Không có quyền']
    FE_ShowError4 --> End6([End])
    
    BE_CheckOwner -->|Yes| BE_CheckActive2{Meeting<br/>ACTIVE?}
    
    BE_CheckActive2 -->|Yes| BE_EndMeetingFirst[End meeting:<br/>- Kick all participants<br/>- Update status ENDED]
    BE_EndMeetingFirst --> BE_ProceedDelete
    
    BE_CheckActive2 -->|No| BE_ProceedDelete[Proceed with delete]
    
    BE_ProceedDelete --> DeleteAssociated[Xóa associated data:<br/>- meeting_participants<br/>- live_session<br/>- chat_messages]
    
    DeleteAssociated --> CheckVideos{Có videos<br/>liên quan?}
    
    CheckVideos -->|Yes| DeleteOption{Delete<br/>videos?}
    DeleteOption -->|Yes| DeleteVideos[Xóa videos:<br/>- DB records<br/>- MinIO files<br/>- HLS segments]
    DeleteOption -->|No| UnlinkVideos[Unlink videos:<br/>set meeting_id = NULL]
    
    DeleteVideos --> BE_DeleteMeeting
    UnlinkVideos --> BE_DeleteMeeting[Delete meeting<br/>từ DB]
    CheckVideos -->|No| BE_DeleteMeeting
    
    BE_DeleteMeeting --> BE_Success{Delete<br/>success?}
    
    BE_Success -->|No| Return500[Return 500<br/>Database error]
    Return500 --> FE_ShowError5[Hiển thị lỗi hệ thống]
    FE_ShowError5 --> End7([End])
    
    BE_Success -->|Yes| BE_Return204[Return 204<br/>No Content]
    BE_Return204 --> FE_Receive[Frontend nhận response]
    
    FE_Receive --> FE_UpdateCache[Xóa meeting từ:<br/>- Local cache<br/>- Meeting list state]
    FE_UpdateCache --> FE_ShowSuccess[Hiển thị toast:<br/>'Meeting deleted']
    FE_ShowSuccess --> FE_RefreshList[Refresh meeting list]
    FE_RefreshList --> End8([End: Meeting deleted])
    
    style Start fill:#90EE90
    style End1 fill:#FFB6C1
    style End2 fill:#FFB6C1
    style End3 fill:#FFB6C1
    style End4 fill:#FFB6C1
    style End5 fill:#FFB6C1
    style End6 fill:#FFB6C1
    style End7 fill:#FFB6C1
    style End8 fill:#90EE90
    style BE_DeleteMeeting fill:#FF6B6B
    style DeleteVideos fill:#FFD700
```

## Request & Response

### Request
```http
DELETE /api/meetings/{meetingId}
Authorization: Bearer eyJhbGci...
```

### Response (Success - 204 No Content)
```
Status: 204 No Content
(No body)
```

### Response (Error - 403 Forbidden)
```json
{
  "error": "Only meeting host or admin can delete this meeting"
}
```

### Response (Error - 409 Conflict)
```json
{
  "error": "Cannot delete active meeting. End it first."
}
```

## Backend Implementation

```java
@DeleteMapping("/meetings/{id}")
@PreAuthorize("hasAnyRole('ADMIN', 'HOST')")
public ResponseEntity<Void> deleteMeeting(
    @PathVariable String id,
    Authentication auth
) {
    UserEntity user = (UserEntity) auth.getPrincipal();
    MeetingsEntity meeting = meetingRepository.findById(id)
        .orElseThrow(() -> new ResourceNotFoundException("Meeting not found"));
    
    // Check ownership (ADMIN can delete any, HOST only their own)
    if (!user.getRole().equals(Role.ADMIN) && 
        !meeting.getHostId().equals(user.getId())) {
        throw new ForbiddenException("Not authorized");
    }
    
    // Cannot delete active meeting
    if (meeting.getStatus() == MeetingStatus.ACTIVE) {
        // Option 1: Reject
        throw new ConflictException("End meeting before deleting");
        
        // Option 2: Auto-end then delete
        // meetingService.endMeeting(id, user.getId());
    }
    
    // Delete cascade
    // 1. Delete participants
    participantRepository.deleteByMeetingId(id);
    
    // 2. Delete chat messages
    chatRepository.deleteByMeetingId(id);
    
    // 3. Delete live session
    liveSessionRepository.deleteByMeetingId(id);
    
    // 4. Handle videos (optional)
    List<VideosEntity> videos = videoRepository.findByMeetingId(id);
    if (!videos.isEmpty()) {
        // Option A: Delete videos too
        videos.forEach(video -> videoService.deleteVideoPermanently(video.getId()));
        
        // Option B: Unlink only
        // videos.forEach(video -> { video.setMeetingId(null); videoRepository.save(video); });
    }
    
    // 5. Delete meeting
    meetingRepository.delete(meeting);
    
    return ResponseEntity.noContent().build();
}
```

## Frontend Confirmation Dialog

```jsx
const handleDeleteMeeting = async (meetingId) => {
  const meeting = meetings.find(m => m.id === meetingId)
  
  // Check if active
  if (meeting.status === 'ACTIVE') {
    const endConfirm = await confirmDialog({
      title: 'Meeting đang diễn ra',
      message: 'Meeting sẽ bị kết thúc cho tất cả participants. Tiếp tục?',
      confirmText: 'End & Delete',
      cancelText: 'Cancel',
      type: 'danger'
    })
    
    if (!endConfirm) return
  }
  
  // Normal delete confirmation
  const confirmed = await confirmDialog({
    title: 'Xác nhận xóa meeting',
    message: `Xóa "${meeting.title}"? Hành động này không thể hoàn tác.`,
    confirmText: 'Delete',
    cancelText: 'Cancel',
    type: 'danger'
  })
  
  if (!confirmed) return
  
  try {
    await meetingService.deleteMeeting(meetingId)
    toast.success('Meeting deleted successfully')
    
    // Update local state
    setMeetings(prev => prev.filter(m => m.id !== meetingId))
  } catch (error) {
    if (error.response?.status === 403) {
      toast.error('Bạn không có quyền xóa meeting này')
    } else if (error.response?.status === 409) {
      toast.error('Không thể xóa meeting đang active')
    } else {
      toast.error('Lỗi khi xóa meeting')
    }
  }
}
```

## Business Rules
- **Authorization:** Only HOST (owner) or ADMIN can delete
- **Active Meeting:** Cannot delete active meeting (must end first, or auto-end option)
- **Cascade Delete:** Automatically delete participants, chat messages, live session
- **Videos:** Configurable - either delete or unlink
- **Soft Delete Option:** Alternative to hard delete (set isDeleted flag)
- **Audit Trail:** Log deletion in audit_logs table (optional)

## Alternative: Soft Delete
Instead of permanent deletion, mark as deleted:

```java
meeting.setIsDeleted(true);
meeting.setDeletedAt(LocalDateTime.now());
meeting.setDeletedBy(user.getId());
meetingRepository.save(meeting);
```

This allows recovery and maintains referential integrity.
