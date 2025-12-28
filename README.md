# 📊 Activity Diagrams - Live Streaming Meeting Platform

> Comprehensive activity diagrams for all major business processes

## 📑 Table of Contents

1. [Login Process](01_Login.md)
2. [Logout Process](02_Logout.md)
3. [Create Meeting](03_CreateMeeting.md)
4. [Join & End Meeting](04_JoinMeeting.md)
5. [Delete Meeting](05_DeleteMeeting.md)
6. [View Meeting List](06_ViewMeetingList.md)
7. [Chat in Meeting](07_Chat.md)
8. [View Video (VOD Streaming)](08_ViewVideo.md)

---

## 🎯 Overview

Các activity diagrams này mô tả chi tiết các quy trình nghiệp vụ chính trong hệ thống Live Streaming Meeting Platform. Mỗi diagram được vẽ bằng Mermaid syntax và đi kèm với:

- **Mô tả chi tiết:** Giải thích rõ ràng về quy trình
- **Flowchart:** Sơ đồ luồng hoàn chỉnh với các nhánh xử lý
- **API Documentation:** Request/Response examples
- **Implementation Code:** Backend và Frontend code samples
- **Business Rules:** Các quy tắc và ràng buộc nghiệp vụ

---

## 🔐 Authentication & Authorization

### [01. Login Process](01_Login.md)
- JWT-based authentication
- Form validation
- Token generation and storage
- Error handling (401, 403, 404)

### [02. Logout Process](02_Logout.md)
- Cleanup process (localStorage, streams, sockets)
- Meeting room exit handling
- Optional backend token invalidation
- Redirect logic

---

## 📅 Meeting Management

### [03. Create Meeting](03_CreateMeeting.md)
- Role-based access control (ADMIN, HOST)
- Meeting metadata input
- Join code generation
- Live session creation

### [04. Join & End Meeting](04_JoinMeeting.md)
**Join Meeting:**
- Media permission handling
- SocketIO connection
- WebRTC peer negotiation
- Video grid rendering

**End Meeting:**
- Host vs Participant flows
- Cleanup and disconnect
- Database status updates
- Broadcast notifications

### [05. Delete Meeting](05_DeleteMeeting.md)
- Authorization checks
- Cascade deletion (participants, chat, sessions)
- Video handling options
- Soft delete alternative

### [06. View Meeting List](06_ViewMeetingList.md)
- Filtering and pagination
- Permission-based visibility
- Search functionality
- Sort options

---

## 💬 Real-time Communication

### [07. Chat in Meeting](07_Chat.md)
- SocketIO real-time messaging
- Message persistence
- Typing indicators
- System messages
- Optimistic UI updates

---

## 🎥 Video Streaming

### [08. View Video (VOD)](08_ViewVideo.md)
- HLS adaptive streaming
- Authentication for private videos
- Multiple quality levels
- FFmpeg conversion process
- Player implementations (HLS.js, Video.js)

---

## 🏗️ System Architecture References

### Technology Stack
- **Backend:** Spring Boot, SocketIO, PostgreSQL, MinIO
- **Frontend:** React, SocketIO Client, HLS.js/Video.js
- **Infrastructure:** Docker, Nginx, Google Cloud, Vercel

### Key Components
- **Authentication:** JWT with role-based authorization
- **Real-time:** SocketIO for WebRTC signaling and chat
- **Storage:** PostgreSQL for metadata, MinIO for video files
- **Streaming:** HLS with adaptive bitrate, CDN-ready

---

## 📊 Diagram Conventions

### Colors
- 🟢 **Green:** Start/Success endpoints
- 🔴 **Red:** Error/Failure endpoints
- 🔵 **Blue:** Important backend operations
- 🟡 **Yellow:** Database operations

### Shapes
- **Rounded Rectangle:** Start/End points
- **Rectangle:** Process steps
- **Diamond:** Decision points
- **Parallelogram:** Input/Output operations

---

## 🔗 Related Documentation

### Backend (BE_LSM/adds)
- `JWT_SECURITY_QUICKSTART.md` - Authentication setup
- `ARCHITECTURE_DIAGRAM.md` - System architecture
- `SERVICE_ARCHITECTURE_DIAGRAM.md` - Service layer design
- `HLS_BACKEND_IMPLEMENTATION.md` - Video streaming setup

### Frontend (FE_LSM/adds)
- `FRONTEND_WEBRTC_REQUIREMENTS.md` - WebRTC implementation
- `VIDEOJS_HLS_GUIDE.md` - Video player setup
- `HLS_TECHNOLOGY_ANALYSIS.md` - Streaming technology analysis

### Deployment
- `FE_LSM/deploy/deployment.md` - Deployment guide with screenshots

---

## 📝 Usage Guide

### For Developers
1. **Before Implementation:** Study the relevant activity diagram to understand the complete flow
2. **During Development:** Reference the API documentation and code samples
3. **Testing:** Follow the error scenarios to ensure proper error handling
4. **Review:** Verify all business rules are implemented

### For Product/Business
1. **Requirements:** Use diagrams to validate business requirements
2. **User Stories:** Map user stories to specific diagram flows
3. **Testing:** Create test cases from decision points and error paths
4. **Documentation:** Reference for user guides and training materials

### For QA/Testing
1. **Test Cases:** Each decision point represents a test case
2. **Error Scenarios:** All error paths must be tested
3. **Integration:** Verify frontend-backend communication matches diagrams
4. **Performance:** Test edge cases (timeouts, disconnections, etc.)

---

## 🔄 Workflow Examples

### Complete User Journey: Join and Participate in Meeting
```
1. Login (01_Login.md)
   ↓
2. View Meeting List (06_ViewMeetingList.md)
   ↓
3. Join Meeting (04_JoinMeeting.md)
   ↓
4. Send Chat Messages (07_Chat.md)  [During Meeting]
   ↓
5. End/Leave Meeting (04_JoinMeeting.md#end-meeting)
   ↓
6. View Recorded Video (08_ViewVideo.md)
```

### Host Workflow: Create and Manage Meeting
```
1. Login as HOST/ADMIN (01_Login.md)
   ↓
2. Create Meeting (03_CreateMeeting.md)
   ↓
3. Share Join Code with participants
   ↓
4. Join Own Meeting (04_JoinMeeting.md)
   ↓
5. Manage meeting (Chat, Screen share)
   ↓
6. End Meeting for All (04_JoinMeeting.md#end-meeting)
   ↓
7. [Optional] Delete Meeting (05_DeleteMeeting.md)
```

---

## 🎯 Next Steps

### Potential Extensions
- **Recording:** Diagram for starting/stopping meeting recording
- **Screen Sharing:** Detailed screen share workflow
- **File Sharing:** Upload/download files in chat
- **Breakout Rooms:** Split meeting into sub-rooms
- **Polls/Reactions:** Interactive features during meeting
- **Waiting Room:** Host approval for participants

---

**Created:** 2025-12-28  
**Version:** 1.0  
**Status:** ✅ Complete

For questions or updates, refer to the main project documentation.
