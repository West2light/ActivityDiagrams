# Activity Diagram: View Video (VOD Streaming)

## Mô tả
Quy trình xem video đã ghi lại (Video on Demand) với HLS adaptive streaming.

## Activity Diagram

```mermaid
flowchart TD
    Start([User click video<br/>to watch]) --> CheckAuth{Video<br/>visibility?}
    
    CheckAuth -->|PUBLIC| LoadPublic[Load video không<br/>cần authentication]
    CheckAuth -->|PRIVATE/UNLISTED| CheckLogin{User đã<br/>login?}
    
    CheckLogin -->|No| RedirectLogin[Redirect to Login<br/>với returnUrl]
    RedirectLogin --> End1([End])
    
    CheckLogin -->|Yes| CheckPermission{User có<br/>quyền xem?}
    
    CheckPermission -->|No| ShowError1[Hiển thị lỗi:<br/>'Không có quyền xem video']
    ShowError1 --> End2([End])
    
    CheckPermission -->|Yes| LoadPrivate[Proceed to load]
    LoadPublic --> FetchMetadata
    LoadPrivate --> FetchMetadata[GET /api/videos/{id}<br/>với Bearer token]
    
    FetchMetadata --> BE_Receive[Backend nhận request]
    BE_Receive --> BE_ValidateJWT{JWT valid?<br/>nếu required}
    
    BE_ValidateJWT -->|No| Return401[Return 401<br/>Unauthorized]
    Return401 --> FE_ShowError2[Hiển thị session expired]
    FE_ShowError2 --> RedirectLogin
    
    BE_ValidateJWT -->|Yes| BE_GetVideo[Load video từ DB]
    BE_GetVideo --> BE_CheckExists{Video<br/>exists?}
    
    BE_CheckExists -->|No| Return404[Return 404<br/>Not Found]
    Return404 --> FE_ShowError3[Hiển thị 'Video not found']
    FE_ShowError3 --> End3([End])
    
    BE_CheckExists -->|Yes| BE_CheckDeleted{isDeleted<br/>= FALSE?}
    BE_CheckDeleted -->|No| Return410[Return 410<br/>Gone]
    Return410 --> FE_ShowError4[Hiển thị 'Video deleted']
    FE_ShowError4 --> End4([End])
    
    BE_CheckDeleted -->|Yes| BE_CheckHLS{HLS files<br/>exist?}
    
    BE_CheckHLS -->|No - Original only| GenerateHLS[Trigger HLS conversion<br/>async process]
    GenerateHLS --> ReturnOriginal[Return video metadata<br/>với original MP4 URL]
    ReturnOriginal --> FE_ShowConverting
    
    BE_CheckHLS -->|Yes| GenerateURLs[Generate presigned URLs:<br/>- HLS playlist (.m3u8)<br/>- Original download]
    
    GenerateURLs --> AddAuthToken{Private<br/>video?}
    AddAuthToken -->|Yes| InjectToken[Inject Bearer token<br/>vào HLS loader]
    AddAuthToken -->|No| CreateResponse
    InjectToken --> CreateResponse[Create VideoDto response]
    
    CreateResponse --> BE_Return200[Return 200 OK<br/>với video data]
    BE_Return200 --> FE_ReceiveMetadata[Frontend nhận metadata]
    
    FE_ReceiveMetadata --> InitPlayer[Initialize video player:<br/>Video.js hoặc HLS.js]
    InitPlayer --> CheckHLSUrl{HLS URL<br/>available?}
    
    CheckHLSUrl -->|No| FE_ShowConverting[Hiển thị:<br/>'Video đang xử lý...'<br/>Show progress]
    FE_ShowConverting --> PollStatus[Poll conversion status<br/>mỗi 5 giây]
    PollStatus --> CheckProgress{Complete?}
    CheckProgress -->|No| PollStatus
    CheckProgress -->|Yes| RefreshMetadata[Refresh video metadata]
    RefreshMetadata --> CheckHLSUrl
    
    CheckHLSUrl -->|Yes| LoadHLS[Load HLS playlist<br/>master.m3u8]
    LoadHLS --> HLSRequest[Request playlist<br/>với auth header]
    
    HLSRequest --> BE_HLSEndpoint[GET /api/videos/{id}/stream<br/>/master.m3u8]
    BE_HLSEndpoint --> BE_ValidateToken{Token<br/>valid?}
    
    BE_ValidateToken -->|No| Return403[Return 403<br/>Forbidden]
    Return403 --> FE_ShowError5[Hiển thị auth error]
    FE_ShowError5 --> End5([End])
    
    BE_ValidateToken -->|Yes| BE_ReadPlaylist[Read playlist từ MinIO]
    BE_ReadPlaylist --> BE_ReturnM3U8[Return .m3u8 file<br/>Content-Type: application/vnd.apple.mpegurl]
    
    BE_ReturnM3U8 --> FE_ParsePlaylist[HLS.js parse playlist:<br/>- Quality levels<br/>- Segment URLs]
    
    FE_ParsePlaylist --> LoadSegments[Load video segments<br/>.ts files]
    LoadSegments --> AdaptiveStreaming[HLS adaptive bitrate:<br/>- Monitor bandwidth<br/>- Switch quality]
    
    AdaptiveStreaming --> RenderVideo[Render video<br/>trong player]
    RenderVideo --> ShowControls[Hiển thị controls:<br/>- Play/Pause<br/>- Volume<br/>- Quality selector<br/>- Fullscreen<br/>- Progress bar]
    
    ShowControls --> UserWatch[User watching video]
    UserWatch --> TrackProgress{Theo dõi<br/>watch time?}
    
    TrackProgress -->|Yes| SendAnalytics[Send analytics:<br/>- Watch duration<br/>- Quality selected<br/>- Completion rate]
    TrackProgress -->|No| VideoEnd
    SendAnalytics --> VideoEnd{Video<br/>ended?}
    
    VideoEnd -->|No| UserWatch
    VideoEnd -->|Yes| ShowSuggestions[Hiển thị:<br/>- Related videos<br/>- Replay button<br/>- Next video]
    ShowSuggestions --> End6([End: Video watched])
    
    style Start fill:#90EE90
    style End1 fill:#FFB6C1
    style End2 fill:#FFB6C1
    style End3 fill:#FFB6C1
    style End4 fill:#FFB6C1
    style End5 fill:#FFB6C1
    style End6 fill:#90EE90
    style LoadHLS fill:#87CEEB
    style AdaptiveStreaming fill:#FFD700
```

## API Endpoints

### Get Video Metadata
```http
GET /api/videos/{videoId}
Authorization: Bearer eyJhbGci... (if private)
```

### Response (Success - 200 OK)
```json
{
  "id": "uuid-video-123",
  "title": "Weekly Meeting Recording",
  "description": "Team sync meeting",
  "meetingId": "uuid-meeting-456",
  "filePath": "videos/uuid-video-123.mp4",
  "format": "mp4",
  "durationSec": 3600,
  "sizeMB": 450.5,
  "visibility": "PRIVATE",
  "uploadedAt": "2025-12-28T10:00:00Z",
  "hlsStatus": "COMPLETED",
  "streamUrl": "https://api.example.com/api/videos/uuid-video-123/stream/master.m3u8",
  "downloadUrl": "https://minio.example.com/videos/uuid-video-123.mp4?X-Amz-Signature=...",
  "thumbnailUrl": "https://minio.example.com/thumbnails/uuid-video-123.jpg",
  "qualityLevels": [
    { "height": 1080, "bitrate": 5000000 },
    { "height": 720, "bitrate": 2500000 },
    { "height": 480, "bitrate": 1000000 },
    { "height": 360, "bitrate": 600000 }
  ]
}
```

### Get HLS Playlist
```http
GET /api/videos/{videoId}/stream/master.m3u8
Authorization: Bearer eyJhbGci...
```

### Response (HLS Playlist)
```m3u8
#EXTM3U
#EXT-X-VERSION:3
#EXT-X-STREAM-INF:BANDWIDTH=5000000,RESOLUTION=1920x1080
1080p.m3u8
#EXT-X-STREAM-INF:BANDWIDTH=2500000,RESOLUTION=1280x720
720p.m3u8
#EXT-X-STREAM-INF:BANDWIDTH=1000000,RESOLUTION=854x480
480p.m3u8
#EXT-X-STREAM-INF:BANDWIDTH=600000,RESOLUTION=640x360
360p.m3u8
```

## Frontend Video Player Implementation

### Using HLS.js
```jsx
import Hls from 'hls.js'

const VideoPlayer = ({ videoId }) => {
  const videoRef = useRef(null)
  const hlsRef = useRef(null)
  const { token } = useAuth()
  
  useEffect(() => {
    const loadVideo = async () => {
      // Fetch video metadata
      const video = await videoService.getVideo(videoId)
      
      if (!video.streamUrl) {
        // HLS not ready, show converting message
        setStatus('converting')
        startPolling()
        return
      }
      
      if (Hls.isSupported()) {
        // HLS.js for browsers without native HLS support
        const hls = new Hls({
          xhrSetup: (xhr, url) => {
            // Add auth token to all HLS requests
            xhr.setRequestHeader('Authorization', `Bearer ${token}`)
          },
          enableWorker: true,
          lowLatencyMode: false,
          backBufferLength: 90
        })
        
        hls.loadSource(video.streamUrl)
        hls.attachMedia(videoRef.current)
        
        hls.on(Hls.Events.MANIFEST_PARSED, () => {
          console.log('HLS manifest loaded')
          videoRef.current.play().catch(e => {
            console.log('Autoplay prevented:', e)
          })
        })
        
        hls.on(Hls.Events.ERROR, (event, data) => {
          if (data.fatal) {
            switch(data.type) {
              case Hls.ErrorTypes.NETWORK_ERROR:
                console.error('Network error')
                hls.startLoad()
                break
              case Hls.ErrorTypes.MEDIA_ERROR:
                console.error('Media error')
                hls.recoverMediaError()
                break
              default:
                console.error('Fatal error')
                hls.destroy()
                break
            }
          }
        })
        
        hlsRef.current = hls
      } else if (videoRef.current.canPlayType('application/vnd.apple.mpegurl')) {
        // Native HLS support (Safari)
        videoRef.current.src = video.streamUrl
      }
    }
    
    loadVideo()
    
    return () => {
      if (hlsRef.current) {
        hlsRef.current.destroy()
      }
    }
  }, [videoId])
  
  return (
    <div className="video-player">
      <video
        ref={videoRef}
        controls
        width="100%"
        poster={video.thumbnailUrl}
      />
      
      {status === 'converting' && (
        <div className="converting-overlay">
          <Spinner />
          <p>Video đang được xử lý...</p>
          <p>Vui lòng chờ trong giây lát</p>
        </div>
      )}
    </div>
  )
}
```

### Using Video.js
```jsx
import videojs from 'video.js'
import 'video.js/dist/video-js.css'

const VideoJsPlayer = ({ videoId }) => {
  const videoRef = useRef(null)
  const playerRef = useRef(null)
  const { token } = useAuth()
  
  useEffect(() => {
    const loadVideo = async () => {
      const video = await videoService.getVideo(videoId)
      
      if (!playerRef.current) {
        const player = videojs(videoRef.current, {
          controls: true,
          autoplay: false,
          preload: 'auto',
          fluid: true,
          html5: {
            vhs: {
              overrideNative: true
            },
            nativeVideoTracks: false,
            nativeAudioTracks: false,
            nativeTextTracks: false
          }
        })
        
        // Add auth to all requests
        player.tech().vhs.xhr.beforeRequest = (options) => {
          options.headers = {
            ...options.headers,
            'Authorization': `Bearer ${token}`
          }
          return options
        }
        
        player.src({
          src: video.streamUrl,
          type: 'application/x-mpegURL'
        })
        
        playerRef.current = player
      }
    }
    
    loadVideo()
    
    return () => {
      if (playerRef.current) {
        playerRef.current.dispose()
        playerRef.current = null
      }
    }
  }, [videoId])
  
  return (
    <div data-vjs-player>
      <video
        ref={videoRef}
        className="video-js vjs-big-play-centered"
      />
    </div>
  )
}
```

## Backend HLS Streaming Endpoint

```java
@GetMapping("/videos/{id}/stream/{filename}")
public ResponseEntity<byte[]> streamHLS(
    @PathVariable String id,
    @PathVariable String filename,
    @RequestHeader("Authorization") String authHeader
) {
    // Validate token
    String token = authHeader.replace("Bearer ", "");
    UserEntity user = jwtUtil.validateToken(token);
    
    // Get video
    VideosEntity video = videoRepository.findById(id)
        .orElseThrow(() -> new ResourceNotFoundException("Video not found"));
    
    // Check permission
    if (video.getVisibility() == Visibility.PRIVATE) {
        // Check if user has access
        if (!hasAccess(user, video)) {
            throw new ForbiddenException("No access to this video");
        }
    }
    
    // Construct HLS file path
    String hlsPath = String.format("hls/%s/%s", id, filename);
    
    // Get from MinIO
    try (InputStream stream = minioService.getFile(hlsPath)) {
        byte[] content = stream.readAllBytes();
        
        // Determine content type
        String contentType = filename.endsWith(".m3u8") 
            ? "application/vnd.apple.mpegurl"
            : "video/mp2t"; // .ts segments
        
        return ResponseEntity.ok()
            .contentType(MediaType.parseMediaType(contentType))
            .header("Cache-Control", "max-age=3600")
            .body(content);
    } catch (Exception e) {
        throw new InternalServerErrorException("Failed to stream video");
    }
}
```

## HLS Conversion (FFmpeg)

```java
@Async
public void convertToHLS(String videoId) {
    VideosEntity video = videoRepository.findById(videoId)
        .orElseThrow(() -> new ResourceNotFoundException("Video not found"));
    
    // Download original from MinIO
    InputStream inputStream = minioService.getFile(video.getFilePath());
    File inputFile = File.createTempFile("video_", ".mp4");
    FileUtils.copyInputStreamToFile(inputStream, inputFile);
    
    // Output directory
    File outputDir = new File("/tmp/hls/" + videoId);
    outputDir.mkdirs();
    
    // FFmpeg command
    String[] command = {
        "ffmpeg",
        "-i", inputFile.getAbsolutePath(),
        "-profile:v", "baseline",
        "-level", "3.0",
        "-start_number", "0",
        "-hls_time", "10",
        "-hls_list_size", "0",
        "-f", "hls",
        "-hls_segment_filename", outputDir + "/segment_%03d.ts",
        
        // Multiple quality levels
        "-vf", "scale=-2:1080", "-b:v", "5000k", outputDir + "/1080p.m3u8",
        "-vf", "scale=-2:720", "-b:v", "2500k", outputDir + "/720p.m3u8",
        "-vf", "scale=-2:480", "-b:v", "1000k", outputDir + "/480p.m3u8",
        "-vf", "scale=-2:360", "-b:v", "600k", outputDir + "/360p.m3u8"
    };
    
    Process process = Runtime.getRuntime().exec(command);
    process.waitFor();
    
    // Upload HLS files to MinIO
    for (File file : outputDir.listFiles()) {
        String objectName = "hls/" + videoId + "/" + file.getName();
        minioService.uploadFile(new FileInputStream(file), objectName, 
            "application/octet-stream", file.length());
    }
    
    // Update video status
    video.setHlsStatus(HLSStatus.COMPLETED);
    videoRepository.save(video);
    
    // Cleanup
    FileUtils.deleteDirectory(outputDir);
    inputFile.delete();
}
```

## Features
- **Adaptive Bitrate:** Auto-switch quality based on bandwidth
- **Multiple Qualities:** 360p, 480p, 720p, 1080p
- **Resume Playback:** Save progress, resume from last position
- **Thumbnails:** Preview frames on progress bar hover
- **Subtitles:** Support for .vtt subtitle files
- **Analytics:** Track watch time, quality switches, buffering events
- **DRM (Future):** Content protection with encryption
