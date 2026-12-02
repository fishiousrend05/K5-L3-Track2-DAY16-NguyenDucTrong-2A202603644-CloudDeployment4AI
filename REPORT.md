# Báo cáo Day 16 · Triển khai chatbot trên cloud
 
## Lượt chạy
 
| Trường | Giá trị |
| --- | --- |
| Cloud và cách triển khai | AWS · Terraform (`./aws/lab.sh deploy-tf v1` / `destroy-tf`) — ECR, ECS Fargate, CloudWatch |
| Tên lab và Region | `day16-2a202603644-tf` · `ap-southeast-2` (Sydney) |
| Release, provider và model | `v1` · `gemini` · `gemini-3.5-flash-lite` |
| Image digest | `sha256:e0d4b4672fc61d1944b2b3658666fed04ceb8e89105eaaab9f90a297aabb6106` |
 
Ghi chú: tài khoản AWS được tạo theo kiểu "Sign up for AWS (new)", project mặc định nằm ở `ap-southeast-2`, nên toàn bộ lượt chạy dùng region này thay cho `us-east-1` trong ví dụ của GUIDE.md.
 
## Deploy và kiểm chứng API
 
Image đã deploy (lấy từ task definition `day16-2a202603644-tf:1`):
 
```text
718688959636.dkr.ecr.ap-southeast-2.amazonaws.com/day16-2a202603644-tf@sha256:e0d4b4672fc61d1944b2b3658666fed04ceb8e89105eaaab9f90a297aabb6106
```
 
<!-- TODO: nếu còn dòng "Deployed ..." trên terminal thì dán vào đây -->
 
Kết quả `./aws/lab.sh verify`:
 
```text
DAY16_SMOKE {"status": "ok", "version": "v1", "model": "gemini-3.5-flash-lite", "provider": "gemini", "request_id": "05f6bc3bfd42467eaebadaa67b4aa72c", "reply": "Theo ghi chú Day 16, việc triển khai chatbot trên cloud gồm các bước chính sau:\n\n1. **Chuẩn bị ứng dụng chatbot** (đảm bảo container hóa được).\n2. **Cấu hình bảo mật và quản lý thông tin xác thực (Secrets):** Cung cấp credentials khi container khởi động, đồng thời giữ giá trị của chúng tách biệt hoàn toàn khỏi image và nhật ký (logs) của ứng dụng.\n3. **Triển khai container** lên dịch vụ cloud phù hợp (ví dụ trên AWS hoặc Google Cloud)."}
```
 
- `status: ok`, release `v1`, provider `gemini`, model `gemini-3.5-flash-lite` đúng với cấu hình trong `.env`.
- `request_id`: `05f6bc3bfd42467eaebadaa67b4aa72c`.
## Đối chiếu log
 
Kết quả `./aws/lab.sh logs` (CloudWatch log group `/ecs/day16-2a202603644-tf`):
 
```text
<!-- TODO: dán dòng chat_ok có request_id 05f6bc3bfd42467eaebadaa67b4aa72c -->
```
 
- `request_id` khớp với `DAY16_SMOKE`: `05f6bc3bfd42467eaebadaa67b4aa72c`
- Release: `v1`
- `tool_calls`: <!-- TODO -->
- `latency_ms`: <!-- TODO -->
## Danh tính, đường request và secret
 
- **Ai deploy (deploy identity):** IAM user `arn:aws:iam::718688959636:user/day16-cli` (profile CLI `day16`). Danh tính này tạo VPC, ECR, ECS, IAM role, CloudWatch log group và secret.
- **Runtime dùng danh tính nào:** ECS task execution role `arn:aws:iam::718688959636:role/day16-2a202603644-tf-execution`, chỉ được assume bởi `ecs-tasks.amazonaws.com` trong account `718688959636`. Role có hai inline policy với phạm vi hẹp:
  - `PullImageAndWriteLogs`: `ecr:GetAuthorizationToken`, kéo image chỉ từ repo `day16-2a202603644-tf`, và `logs:CreateLogStream`/`PutLogEvents` chỉ vào log group `/ecs/day16-2a202603644-tf`.
  - `ReadChatbotKey`: `secretsmanager:GetSecretValue` chỉ cho đúng secret của lab.
- **Runtime nhận key từ đâu:** key LLM nằm trong AWS Secrets Manager, tên `day16/day16-2a202603644-tf/llm-api-key/gemini`. Task definition khai báo `secrets: LLM_API_KEY ← valueFrom <ARN secret>`, nên ECS đọc secret bằng execution role và đưa vào container dưới dạng biến môi trường khi container khởi động. Key không có trong image, không có trong Terraform state dưới dạng giá trị và không được ghi ra log.
- **Đường request tới container:** máy sinh viên (IPv4 `14.162.38.169`) → Internet → Internet Gateway → public subnet (`10.16.1.0/24` hoặc `10.16.2.0/24`) → security group `day16-2a202603644-tf-chatbot` (ingress chỉ cho TCP 8080 từ `14.162.38.169/32`) → Fargate task (public IP) → container `chatbot:8080`. Chiều đi ra, container gọi Gemini API qua egress TCP 443 tới `0.0.0.0/0`.
## Dọn tài nguyên
 
Lệnh:
 
```bash
./aws/lab.sh destroy-tf
aws secretsmanager delete-secret --secret-id "$AWS_LLM_SECRET_ARN" --recovery-window-in-days 7
```
 
Bằng chứng:
 
```text
Destroy complete! Resources: 18 destroyed.
cleanup_ok lab=day16-2a202603644-tf
```
 
```json
{
    "ARN": "arn:aws:secretsmanager:ap-southeast-2:718688959636:secret:day16/day16-2a202603644-tf/llm-api-key/gemini-bvHFyZ",
    "Name": "day16/day16-2a202603644-tf/llm-api-key/gemini",
    "DeletionDate": "2026-12-10T01:54:40.947000+07:00"
}
```
 
## Phần tự chọn hoặc lỗi còn gặp
 
Không làm phần L4 (`v1 → v2 → v1`).
 
Lỗi đã gặp và cách xử lý:
 
- **`/usr/bin/env: 'bash\r': No such file or directory`:** repo được clone bằng Windows nên các script có kiểu xuống dòng CRLF. Đã sửa bằng `git config core.autocrlf input` và chuyển các file văn bản về LF (`sed -i 's/\r$//'`).
- **Build image lỗi `failed to connect to the docker API at unix:///var/run/docker.sock`:** Docker daemon trong WSL chưa chạy. Đã chạy `sudo service docker start` rồi chạy lại `deploy-tf v1`; Terraform giữ nguyên 15 tài nguyên đã tạo, chỉ build, push và tạo service.
- **`aws login` báo `TOKEN_EXPIRED`:** không đăng nhập CLI được bằng phiên console. Đã chuyển sang IAM user `day16-cli` có access key và chạy `aws configure --profile day16`.