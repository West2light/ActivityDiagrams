# Activity Diagram: View Meeting List

## Mô tả
Quy trình xem danh sách các cuộc họp với filter và pagination.

## Activity Diagram

```mermaid
flowchart TD
    Start([User navigate to<br/>Meetings page]) --> CheckAuth{User đã<br/>login?}
    
    CheckAuth -->|No| ShowPublic[Hiển thị public meetings<br/>không cần login]
    ShowPublic --> LoadPublic
    
    CheckAuth -->|Yes| DetermineView{View nào?}
    
    DetermineView -->|My Meetings| LoadMyMeetings[Load meetings<br/>user là host]
    DetermineView -->|Joined| LoadJoined[Load meetings<br/>user đã tham gia]
    DetermineView -->|All| LoadAll[Load all meetings<br/>có quyền xem]
    
    LoadMyMeetings --> SendRequest
    LoadJoined --> SendRequest
    LoadAll --> SendRequest
    LoadPublic --> SendRequest[GET /api/meetings<br/>với filters]
    
    SendRequest --> BE_Receive[Backend nhận request]
    BE_Receive --> BE_ValidateJWT{JWT token<br/>valid?}
    
    BE_ValidateJWT -->|Optional| BE_GetUser[Get user from token]
    BE_ValidateJWT -->|No token| BE_PublicOnly[Chỉ return public meetings]
    
    BE_GetUser --> BE_BuildQuery[Build query với filters:<br/>- status<br/>- hostId<br/>- participant<br/>- visibility]
    BE_PublicOnly --> BE_BuildQuery
    
    BE_BuildQuery --> BE_ApplyFilters{Apply<br/>filters?}
    
    BE_ApplyFilters -->|Status filter| FilterStatus[WHERE status IN<br/>SCHEDULED, ACTIVE]
    BE_ApplyFilters -->|Date range| FilterDate[WHERE scheduledStart<br/>BETWEEN start AND end]
    BE_ApplyFilters -->|Search| FilterSearch[WHERE title LIKE<br/>%keyword%]
    BE_ApplyFilters -->|Host filter| FilterHost[WHERE hostId = ?]
    BE_ApplyFilters -->|Participant| FilterParticipant[JOIN participants<br/>WHERE userId = ?]
    
    FilterStatus --> BE_ExecuteQuery
    FilterDate --> BE_ExecuteQuery
    FilterSearch --> BE_ExecuteQuery
    FilterHost --> BE_ExecuteQuery
    FilterParticipant --> BE_ExecuteQuery
    BE_ApplyFilters -->|No filters| BE_ExecuteQuery[Execute query<br/>with pagination]
    
    BE_ExecuteQuery --> BE_Paginate[Apply LIMIT/OFFSET<br/>page, pageSize]
    BE_Paginate --> BE_FetchResults[Fetch from PostgreSQL]
    
    BE_FetchResults --> BE_MapToDTO[Map entities to DTOs:<br/>- Basic meeting info<br/>- Host name<br/>- Participant count<br/>- Status]
    
    BE_MapToDTO --> BE_CheckPermissions{Per-meeting<br/>permissions?}
    
    BE_CheckPermissions -->|Yes| BE_AddPermissions[Add canJoin, canEdit<br/>canDelete flags]
    BE_CheckPermissions -->|No| BE_CreateResponse
    BE_AddPermissions --> BE_CreateResponse[Create PagedResponse:<br/>content, totalElements<br/>totalPages, pageNumber]
    
    BE_CreateResponse --> BE_Return200[Return 200 OK<br/>với meeting list]
    BE_Return200 --> FE_Receive[Frontend nhận response]
    
    FE_Receive --> FE_UpdateState[Update state:<br/>meetings, pagination]
    FE_UpdateState --> FE_RenderList[Render meeting cards/table]
    
    FE_RenderList --> FE_DisplayItems[For each meeting:<br/>- Title, description<br/>- Host name<br/>- Schedule time<br/>- Status badge<br/>- Participant count<br/>- Actions]
    
    FE_DisplayItems --> FE_ShowFilters[Hiển thị filters UI:<br/>- Status dropdown<br/>- Date pickers<br/>- Search box<br/>- Sort options]
    
    FE_ShowFilters --> FE_ShowPagination[Hiển thị pagination:<br/>- Page numbers<br/>- Next/Previous<br/>- Items per page]
    
    FE_ShowPagination --> UserInteraction{User<br/>interaction?}
    
    UserInteraction -->|Change filter| UpdateFilters[Update filter state]
    UpdateFilters --> SendRequest
    
    UserInteraction -->|Change page| UpdatePage[Update page number]
    UpdatePage --> SendRequest
    
    UserInteraction -->|Refresh| SendRequest
    
    UserInteraction -->|Click meeting| NavigateDetail[Navigate to<br/>meeting detail page]
    NavigateDetail --> End1([End])
    
    UserInteraction -->|Join| NavigateJoin[Navigate to<br/>meeting room]
    NavigateJoin --> End2([End])
    
    UserInteraction -->|None| End3([End: Viewing list])
    
    style Start fill:#90EE90
    style End1 fill:#90EE90
    style End2 fill:#90EE90
    style End3 fill:#90EE90
    style BE_FetchResults fill:#FFD700
    style FE_RenderList fill:#87CEEB
```

## API Endpoints

### Get Meetings List
```http
GET /api/meetings?page=0&size=20&status=ACTIVE&sort=scheduledStart,desc
Authorization: Bearer eyJhbGci... (optional)
```

### Query Parameters
| Parameter | Type | Description | Example |
|-----------|------|-------------|---------|
| `page` | integer | Page number (0-based) | `0` |
| `size` | integer | Items per page | `20` |
| `status` | string | Filter by status | `ACTIVE`, `SCHEDULED` |
| `hostId` | string | Filter by host | `uuid-123` |
| `searchKeyword` | string | Search in title/description | `weekly` |
| `startDate` | datetime | Filter from date | `2025-12-28T00:00:00Z` |
| `endDate` | datetime | Filter to date | `2025-12-31T23:59:59Z` |
| `sort` | string | Sort field and direction | `scheduledStart,desc` |

### Response (Success - 200 OK)
```json
{
  "content": [
    {
      "id": "uuid-meeting-123",
      "title": "Weekly Team Sync",
      "description": "Discuss project progress",
      "hostId": "uuid-user-456",
      "hostName": "John Doe",
      "scheduledStart": "2025-12-30T10:00:00Z",
      "scheduledEnd": "2025-12-30T11:00:00Z",
      "status": "SCHEDULED",
      "participantCount": 5,
      "maxParticipants": 50,
      "joinCode": "ABC123",
      "visibility": "PUBLIC",
      "createdAt": "2025-12-28T10:00:00Z",
      "permissions": {
        "canJoin": true,
        "canEdit": false,
        "canDelete": false
      }
    }
  ],
  "totalElements": 45,
  "totalPages": 3,
  "pageNumber": 0,
  "pageSize": 20,
  "isFirst": true,
  "isLast": false
}
```

## Backend Implementation

```java
@GetMapping("/meetings")
public ResponseEntity<Page<MeetingDto>> getMeetings(
    @RequestParam(defaultValue = "0") int page,
    @RequestParam(defaultValue = "20") int size,
    @RequestParam(required = false) String status,
    @RequestParam(required = false) String hostId,
    @RequestParam(required = false) String searchKeyword,
    @RequestParam(required = false) LocalDateTime startDate,
    @RequestParam(required = false) LocalDateTime endDate,
    @RequestParam(defaultValue = "scheduledStart,desc") String[] sort,
    Authentication auth
) {
    // Build pageable
    Pageable pageable = PageRequest.of(page, size, 
        Sort.by(Sort.Direction.fromString(sort[1]), sort[0]));
    
    // Build query spec
    Specification<MeetingsEntity> spec = Specification.where(null);
    
    // Apply filters
    if (status != null) {
        spec = spec.and((root, query, cb) -> 
            cb.equal(root.get("status"), MeetingStatus.valueOf(status)));
    }
    
    if (hostId != null) {
        spec = spec.and((root, query, cb) -> 
            cb.equal(root.get("hostId"), hostId));
    }
    
    if (searchKeyword != null) {
        spec = spec.and((root, query, cb) -> 
            cb.or(
                cb.like(cb.lower(root.get("title")), "%" + searchKeyword.toLowerCase() + "%"),
                cb.like(cb.lower(root.get("description")), "%" + searchKeyword.toLowerCase() + "%")
            ));
    }
    
    if (startDate != null && endDate != null) {
        spec = spec.and((root, query, cb) -> 
            cb.between(root.get("scheduledStart"), startDate, endDate));
    }
    
    // Execute query
    Page<MeetingsEntity> meetings = meetingRepository.findAll(spec, pageable);
    
    // Map to DTOs with permissions
    UserEntity currentUser = auth != null ? (UserEntity) auth.getPrincipal() : null;
    Page<MeetingDto> dtos = meetings.map(meeting -> {
        MeetingDto dto = toDto(meeting);
        dto.setPermissions(calculatePermissions(meeting, currentUser));
        return dto;
    });
    
    return ResponseEntity.ok(dtos);
}

private MeetingPermissions calculatePermissions(
    MeetingsEntity meeting, 
    UserEntity user
) {
    if (user == null) {
        return MeetingPermissions.builder()
            .canJoin(meeting.getVisibility() == Visibility.PUBLIC)
            .canEdit(false)
            .canDelete(false)
            .build();
    }
    
    boolean isHost = meeting.getHostId().equals(user.getId());
    boolean isAdmin = user.getRole() == Role.ADMIN;
    
    return MeetingPermissions.builder()
        .canJoin(true)
        .canEdit(isHost || isAdmin)
        .canDelete(isHost || isAdmin)
        .build();
}
```

## Frontend Implementation

```jsx
const MeetingListPage = () => {
  const [meetings, setMeetings] = useState([])
  const [pagination, setPagination] = useState({
    page: 0,
    size: 20,
    totalPages: 0,
    totalElements: 0
  })
  const [filters, setFilters] = useState({
    status: '',
    searchKeyword: '',
    startDate: null,
    endDate: null
  })
  
  const loadMeetings = async () => {
    try {
      const params = {
        page: pagination.page,
        size: pagination.size,
        ...filters
      }
      
      const response = await meetingService.getMeetings(params)
      
      setMeetings(response.content)
      setPagination(prev => ({
        ...prev,
        totalPages: response.totalPages,
        totalElements: response.totalElements
      }))
    } catch (error) {
      toast.error('Failed to load meetings')
    }
  }
  
  useEffect(() => {
    loadMeetings()
  }, [pagination.page, filters])
  
  return (
    <div>
      {/* Filters */}
      <MeetingFilters 
        filters={filters}
        onFilterChange={setFilters}
      />
      
      {/* Meeting Grid/List */}
      <MeetingGrid 
        meetings={meetings}
        onJoin={handleJoinMeeting}
        onEdit={handleEditMeeting}
        onDelete={handleDeleteMeeting}
      />
      
      {/* Pagination */}
      <Pagination
        currentPage={pagination.page}
        totalPages={pagination.totalPages}
        onPageChange={(page) => setPagination(prev => ({ ...prev, page }))}
      />
    </div>
  )
}
```

## UI Components

### Meeting Card
- **Header:** Title, status badge
- **Body:** Description (truncated), host name, participant count
- **Footer:** Schedule time, join button, action menu
- **Status Colors:**
  - SCHEDULED: Blue
  - ACTIVE: Green
  - ENDED: Gray
  - CANCELLED: Red

### Filters
- Status dropdown (All, Scheduled, Active, Ended)
- Date range picker
- Search box (title/description)
- Sort by (Newest, Oldest, Title A-Z)

### Pagination
- Items per page: 10, 20, 50
- Page numbers with ellipsis (1 2 3 ... 10)
- Previous/Next buttons
- Total count display

## Performance Optimizations
- **Database Indexes:** On status, scheduledStart, hostId
- **Lazy Loading:** Load more on scroll (infinite scroll option)
- **Caching:** Cache recent query results (5 minutes)
- **Debounce:** Search input debounced (300ms)
