# Báo cáo Day 16 · Triển khai chatbot trên cloud

## Lượt chạy

| Trường | Giá trị |
| --- | --- |
| Cloud và cách triển khai | AWS · CLI (CloudFormation, ECS Fargate) |
| Tên lab và Region | `day16-hdu` · `us-east-1` |
| Release, provider và model | `v1` · `openai` · `gpt-6-luna` |
| Image digest | `sha256:ec40e5381cff0603349c7678b80d00e1c137574e5e686f5aeb48fc848c525ae6` |

## Deploy và kiểm chứng API

Dán dòng xác nhận deploy và kết quả `DAY16_SMOKE` từ lượt chạy cloud.

```text
Successfully created/updated stack - day16-hdu
Deployed v1 (sha256:ec40e5381cff0603349c7678b80d00e1c137574e5e686f5aeb48fc848c525ae6). Run aws/lab.sh endpoint to get the task URL.
```

```text
DAY16_SMOKE {"status": "ok", "version": "v1", "model": "gpt-6-luna", "provider": "openai", "request_id": "6cc68f11fdb342678ea0839211ce6a64", "reply": "Theo ghi chú Day 16, quy trình gồm:\n\n1. Đóng gói chatbot thành container image.\n2. Đẩy image lên registry: **ECR** trên AWS hoặc **Artifact Registry** trên Google Cloud.\n3. Triển khai container: **ECS trên Fargate** (AWS) hoặc **Cloud Run** (Google Cloud).\n4. Theo dõi log bằng **CloudWatch** (AWS) hoặc **Cloud Logging** (Google Cloud)."}
```

- **Dịch vụ chạy trên cloud:** service ECS `day16-hdu` có task Fargate `9c5283c8795d435abb657856f6af0ae9` ở trạng thái `RUNNING` / `HEALTHY`, endpoint public IPv4 cổng 8080 (lấy bằng `./aws/lab.sh endpoint`).
- **Health:** `verify` gọi `/healthz` trước và chỉ in `DAY16_SMOKE` khi health trả `status: ok`; gọi thử `/healthz` trực tiếp cũng trả HTTP 200.
- **Release/provider/model:** `/chat` và `/version` cùng báo `v1` · `openai` · `gpt-6-luna` (script kiểm tra hai endpoint khớp nhau).
- **`/chat`:** có câu trả lời thật từ model và `request_id=6cc68f11fdb342678ea0839211ce6a64`.

## Đối chiếu log

Dán dòng `chat_ok` khớp `request_id`. Ghi lại release và `tool_calls`.

```text
2026-11-30T09:54:12.206000+00:00 ecs/chatbot/9c5283c8795d435abb657856f6af0ae9 INFO:     chat_ok request_id=6cc68f11fdb342678ea0839211ce6a64 version=v1 latency_ms=7365 tool_calls=2
```

`request_id` khớp với `DAY16_SMOKE`; release `v1`; `tool_calls=2`; `latency_ms=7365`.

## Danh tính, đường request và secret

- **Danh tính deploy.** IAM user `hdu_vinai` chạy `./aws/lab.sh` bằng AWS CLI. Script ghi key vào SSM Parameter Store, tạo/cập nhật stack CloudFormation `day16-hdu` (VPC, ECR, CloudWatch Logs, ECS cluster, IAM role, task definition, service) và build/push image lên ECR của stack. Chỉ danh tính này cần quyền tạo hạ tầng.
- **Danh tính runtime.** ECS dùng **task execution role** do stack tạo, với quyền tối thiểu: `ecr:GetAuthorizationToken` (`Resource: '*'` vì action này không hỗ trợ scope), kéo image chỉ từ ECR repo của stack, `logs:CreateLogStream`/`PutLogEvents` chỉ vào log group của stack, và `ssm:GetParameters` chỉ trên ARN parameter chứa key. Task definition không khai báo task role: mã chatbot chỉ gọi provider LLM qua HTTPS, không gọi API AWS nào.
- **Đường request.** Máy học viên → HTTP tới public IPv4 của task Fargate, cổng 8080 → Security group chỉ cho TCP 8080 từ IP `/32` của học viên → container (health check `/healthz`, API `/version`, `/chat`) → HTTPS outbound (443) qua Internet Gateway tới OpenAI API. Task chạy trong một trong hai public subnet ở hai AZ, `AssignPublicIp: ENABLED` để kéo image và gọi provider.
- **Secret.** Key gốc nằm trong `.env` trên máy cá nhân (không commit, không nộp). Khi deploy, script ghi key vào SSM Parameter Store dạng `SecureString` dưới prefix `/day16/day16-hdu/...`. Lúc khởi động task, ECS agent dùng execution role đọc parameter và bơm vào container qua mục `Secrets` thành biến môi trường `LLM_API_KEY`; key không nằm trong image hay trong task definition dạng plaintext.

## Dọn tài nguyên

Ghi lệnh, tên lab và bằng chứng hoàn tất.

Lệnh: `./aws/lab.sh destroy` (cùng checkout, `AWS_REGION=us-east-1`, `LAB_NAME=day16-hdu`).

```text
cleanup_ok lab=day16-hdu
```

Kiểm tra thêm sau khi dọn: `describe-stacks day16-hdu` báo stack không tồn tại, ECR repo `day16-hdu` không còn, không còn SSM parameter dưới `/day16/day16-hdu`.

## Phần tự chọn hoặc lỗi còn gặp

Nếu có, ghi kết quả `v1 → v2 → v1` hoặc bước bị chặn cùng thông báo lỗi và phần đã xác minh.

- Lần `verify` đầu báo `API verification failed (URLError)`. Task ECS `RUNNING`/`HEALTHY`, security group đúng `/32`, nhưng mạng của học viên ra Internet qua hai IP luân phiên nên kết nối tới cổng 8080 bị timeout khi đi bằng IP không có trong rule. Đã thêm rule ingress TCP 8080 thứ hai cho IP còn lại (`/32`), sau đó `verify` đạt.
