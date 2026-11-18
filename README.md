# Bài 3 – Giao tiếp thời gian thực với SignalR

Bộ project gồm hai solution theo yêu cầu bài giảng:
- `PingSignalR`: minh họa Echo, Broadcast, Group và vòng đời kết nối.
- `RealtimeSubmissionSystem`: REST của EduSubmit kết hợp SignalR theo nhóm `submission:{id}`.

## Yêu cầu
- .NET SDK 10.0.x
- Visual Studio Code (khuyến nghị cài extension C# Dev Kit)
- Kết nối Internet lần đầu để restore NuGet.

## Mở trong VS Code
Giải nén ZIP, mở thư mục `Bai3_SignalR_Complete` bằng VS Code:
`File -> Open Folder...`

## 1. Chạy PingSignalR
Mở 2 terminal trong VS Code.

Terminal 1:
```powershell
cd PingSignalR
dotnet restore
dotnet build
dotnet run --project src/Ping.Api/Ping.Api.csproj --urls http://localhost:5001
```

Terminal 2:
```powershell
cd PingSignalR
dotnet run --project src/Ping.Client/Ping.Client.csproj
```

Client tự kết nối và thực hiện:
1. Start kết nối.
2. Gọi Echo và nhận kết quả.
3. Gửi Broadcast.
4. Tham gia group `demo-room`.
5. Gửi thông điệp đến group.
6. Thử ngắt/kết nối lại bằng Ctrl+C rồi chạy client lại.
7. Quan sát log kết nối ở API.

Có thể mở nhiều client terminal để quan sát Broadcast và Group. Khi chạy client, nhập `y` nếu muốn gửi broadcast/group; client demo sẽ tự gửi một thông điệp mẫu.

## 2. Chạy EduSubmit realtime
Mở 2 terminal mới.

Terminal 1:
```powershell
cd RealtimeSubmissionSystem
dotnet restore
dotnet build
dotnet run --project src/Submission.RealtimeApi/Submission.RealtimeApi.csproj --urls http://localhost:5000
```

Terminal 2:
```powershell
cd RealtimeSubmissionSystem
dotnet run --project src/Submission.RealtimeClient/Submission.RealtimeClient.csproj
```

Client thực hiện đúng thứ tự:
`On(...) -> StartAsync() -> POST -> WatchSubmission(id) -> GET`
và quan sát `received -> processing -> graded`.

## 3. Kiểm thử HTTP
Cài extension **REST Client** của Huachao Mao trong VS Code, mở:
`RealtimeSubmissionSystem/requests.http`
Bấm `Send Request` phía trên từng request. Một số request dùng biến `submissionId` lấy từ response POST hợp lệ; cập nhật giá trị GUID thực tế để chạy GET.

Các mã mong đợi:
- GET `/`: 200
- GET `/api/assignments`: 200
- POST hợp lệ: 201
- GET lượt nộp hợp lệ: 200
- POST thiếu dữ liệu: 400
- POST assignment không tồn tại: 404
- GET GUID không tồn tại: 404
- negotiate hub đúng: 200
- negotiate sai đường dẫn: 404

## 4. Build cả 4 project
Từ thư mục gốc:
```powershell
dotnet build .\PingSignalR\PingSignalR.slnx
dotnet build .\RealtimeSubmissionSystem\RealtimeSubmissionSystem.slnx
```

## 5. Cấu trúc
```text
Bai3_SignalR_Complete/
├── README.md
├── .gitignore
├── PingSignalR/
│   ├── PingSignalR.slnx
│   └── src/
│       ├── Ping.Api/
│       └── Ping.Client/
└── RealtimeSubmissionSystem/
    ├── RealtimeSubmissionSystem.slnx
    ├── requests.http
    └── src/
        ├── Submission.RealtimeApi/
        └── Submission.RealtimeClient/
```

## 6. Ba câu hỏi đầu giờ
1. **Máy chủ có thể chủ động báo không?** Có. Khi máy khách mở kết nối lâu dài qua SignalR, máy chủ gửi bằng `Clients.Group(...).SendAsync`; nếu gửi từ ngoài Hub thì dùng `IHubContext`.
2. **REST và SignalR chia việc thế nào?** REST tạo và đọc tài nguyên với mã trạng thái rõ ràng. SignalR đẩy các thay đổi phát sinh sau yêu cầu ban đầu. SignalR không thay thế REST.
3. **Đứt mạng đúng lúc báo graded?** Tin có thể bị lỡ. Khi kết nối lại, `ConnectionId` mới; máy khách Watch lại và gọi `GET /api/submissions/{id}` để lấy trạng thái cuối.

## 7. Năm thí nghiệm phân tán
| Thí nghiệm | Dự đoán | Kết quả cần quan sát | Giải thích |
|---|---|---|---|
| 1. Đóng client trước khi trạng thái đổi | Client không nhận push khi offline | REST vẫn trả trạng thái mới nhất | SignalR không lưu tin đã lỡ |
| 2. Không gọi WatchSubmission | Không nhận thông báo của lượt nộp | REST vẫn chuyển received → processing → graded | Kết nối chưa thuộc group |
| 3. Watch sai ID | Không nhận thông báo của lượt nộp đúng | GET theo ID đúng vẫn thấy trạng thái | Group được định danh theo submission ID |
| 4. Ngắt mạng rồi kết nối lại | ConnectionId thay đổi, có thể lỡ event | Watch lại và GET để đồng bộ | Reconnect không đảm bảo phát lại event |
| 5. Watch muộn sau khi đã graded | Không nhận event processing/graded đã phát | GET trả graded | Push để nhanh, REST để chắc |

## Ghi chú
Đây là bản thực hành dùng dữ liệu trong bộ nhớ và `Task.Delay` để mô phỏng chấm bài, không phải hệ thống production. Khi triển khai thật cần cơ sở dữ liệu, hàng đợi/worker, xác thực và phân quyền nhóm.
