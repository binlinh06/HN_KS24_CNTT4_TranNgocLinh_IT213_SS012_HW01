# Bài 1: Phân Tích & Lựa Chọn Phương Thức Truyền Tải (Transport) Cho MCP Server

## 1. Ma trận so sánh Stdio Transport và SSE Transport

| Tiêu chí | Stdio Transport | SSE Transport |
|---|---|---|
| **Kênh truyền thông vật lý** | Giao tiếp qua `Standard Input / Standard Output` (`stdin/stdout`) giữa các tiến trình | Giao tiếp qua mạng bằng HTTP/S, sử dụng kết nối SSE |
| **Phạm vi triển khai mạng** | Phù hợp nhất khi Client và MCP Server chạy trên cùng một máy | Phù hợp khi Client và Server nằm trên các máy khác nhau, qua LAN, Internet hoặc Cloud |
| **Độ trễ (Latency)** | Thường thấp do giao tiếp trực tiếp giữa các process, không cần HTTP hay network stack | Cao hơn tương đối do phải qua HTTP, network I/O và hạ tầng mạng |
| **Security / Auth Overhead** | Thấp hơn, chủ yếu dựa vào quyền của hệ điều hành và tiến trình local | Cao hơn do thường cần HTTPS/TLS, API Key, OAuth/JWT, Firewall, Authentication và Authorization |

---

## 2. Lựa chọn Transport cho từng kịch bản

### Kịch bản A: Local IDE Tooling

**Lựa chọn: Stdio Transport**

#### Lý do kỹ thuật

- IDE và MCP Server đều chạy trên máy tính cá nhân của lập trình viên.
- IDE có thể khởi chạy MCP Server dưới dạng một `child process`.
- Hai tiến trình giao tiếp trực tiếp thông qua `stdin/stdout`.
- Không cần mở HTTP port.
- Độ trễ thấp và cấu hình đơn giản.
- Giảm bề mặt tấn công vì MCP Server không cần public ra mạng.
- Phù hợp với việc đọc PostgreSQL local và hỗ trợ sinh SQL trong môi trường phát triển.

**Kiến trúc:**

```text
Cursor / Antigravity IDE
          │
          │ Stdio (stdin/stdout)
          ▼
   Local MCP Server
          │
          ▼
  Local PostgreSQL