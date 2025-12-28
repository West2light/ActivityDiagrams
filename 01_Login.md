# Activity Diagram: Login Process

## Mô tả
Quy trình đăng nhập người dùng vào hệ thống với JWT authentication.

## Activity Diagram

```mermaid
flowchart TD
    Start([User truy cập trang Login]) --> InputCredentials[Nhập Email và Password]
    InputCredentials --> ClickLogin[Click nút Login]
    ClickLogin --> FE_Validate{Frontend<br/>validate form}
    
    FE_Validate -->|Invalid| ShowError1[Hiển thị lỗi validation]
    ShowError1 --> InputCredentials
    
    FE_Validate -->|Valid| SendRequest[Frontend gửi POST<br/>/api/auth/login]
    SendRequest --> BE_Receive[Backend nhận request]
    
    BE_Receive --> BE_CheckUser{User tồn tại<br/>trong DB?}
    BE_CheckUser -->|No| Return404[Return 404<br/>User not found]
    Return404 --> FE_ShowError2[Hiển thị 'Email không đúng']
    FE_ShowError2 --> InputCredentials
    
    BE_CheckUser -->|Yes| BE_CheckPassword{Password<br/>đúng?}
    BE_CheckPassword -->|No| Return401[Return 401<br/>Unauthorized]
    Return401 --> FE_ShowError3[Hiển thị 'Password sai']
    FE_ShowError3 --> InputCredentials
    
    BE_CheckPassword -->|Yes| BE_CheckStatus{User status<br/>= ACTIVE?}
    BE_CheckStatus -->|No| Return403[Return 403<br/>Account disabled]
    Return403 --> FE_ShowError4[Hiển thị 'Tài khoản bị khóa']
    FE_ShowError4 --> End1([End])
    
    BE_CheckStatus -->|Yes| BE_GenerateJWT[Generate JWT token<br/>với userId, role]
    BE_GenerateJWT --> BE_CreateResponse[Tạo LoginResponse:<br/>accessToken, user info]
    BE_CreateResponse --> BE_Return200[Return 200 OK<br/>với LoginResponse]
    
    BE_Return200 --> FE_Receive[Frontend nhận response]
    FE_Receive --> FE_SaveToken[Lưu accessToken vào<br/>localStorage]
    FE_SaveToken --> FE_SaveUser[Lưu user info vào<br/>Redux/Zustand store]
    FE_SaveUser --> FE_Redirect[Redirect đến Dashboard]
    FE_Redirect --> End2([End: User logged in])
    
    style Start fill:#90EE90
    style End1 fill:#FFB6C1
    style End2 fill:#90EE90
    style BE_GenerateJWT fill:#87CEEB
    style FE_SaveToken fill:#FFD700
```

## Request & Response

### Request
```json
POST /api/auth/login
Content-Type: application/json

{
  "email": "user@example.com",
  "password": "password123"
}
```

### Response (Success - 200 OK)
```json
{
  "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "tokenType": "Bearer",
  "user": {
    "id": "uuid-123",
    "email": "user@example.com",
    "fullname": "John Doe",
    "role": "USER",
    "status": "ACTIVE"
  }
}
```

### Response (Error - 401 Unauthorized)
```json
{
  "error": "Invalid credentials"
}
```

## Notes
- JWT token có thời hạn 24 giờ (configurable)
- Token được lưu trong localStorage và tự động gửi kèm mọi API request
- Failed login attempts không được track (có thể implement rate limiting sau)
