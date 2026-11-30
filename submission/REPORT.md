# Báo cáo Day 16 · Triển khai chatbot trên cloud

## Lượt chạy

| Trường | Giá trị |
| --- | --- |
| Họ tên và MSSV | Dư Văn Hùng · 2A202603975 |
| Cloud và cách triển khai | AWS · CLI (`aws/lab.sh`, CloudFormation, ECS Fargate) |
| Tên lab và Region | `day16-2a202603975` · `us-east-1` |
| Release, provider và model | `v1` · `openai` · `gpt-6-luna` |
| Image digest | `sha256:ec40e5381cff0603349c7678b80d00e1c137574e5e686f5aeb48fc848c525ae6` |

## Deploy và kiểm chứng API

Secret tự tạo trước khi deploy:

```text
$ export AWS_LLM_SECRET_ARN="$(./aws/lab.sh create-secret)"
arn:aws:secretsmanager:us-east-1:<account>:secret:day16/day16-2a202603975/llm-api-key/openai-162840
```

Deploy:

```text
$ ./aws/lab.sh deploy v1
Successfully created/updated stack - day16-2a202603975
Deployed v1 (sha256:ec40e5381cff0603349c7678b80d00e1c137574e5e686f5aeb48fc848c525ae6). Run aws/lab.sh endpoint to get the task URL.
```

Verify:

```text
$ ./aws/lab.sh verify
DAY16_SMOKE {"status": "ok", "version": "v1", "model": "gpt-6-luna", "provider": "openai", "request_id": "5383a951aaba4ba8aaf3b272a4daedaa", "reply": "Theo ghi chú Day 16, quy trình triển khai gồm:\n\n1. Đóng gói chatbot thành container image.\n2. Đẩy image lên registry: **ECR** trên AWS hoặc **Artifact Registry** trên Google Cloud.\n3. Chạy chatbot: **ECS với Fargate** trên AWS hoặc **Cloud Run** trên Google Cloud.\n4. Theo dõi log bằng **CloudWatch** (AWS) hoặc **Cloud Logging** (Google Cloud).\n5. Cung cấp thông tin xác thực khi container khởi chạy; không đưa chúng vào image hay log ứng dụng."}
```

- **Dịch vụ chạy trên cloud:** ECS cluster `day16-2a202603975`, task Fargate `2c32e4de4e5442559b31f37cb8360714` ở trạng thái `RUNNING` / `HEALTHY`, endpoint public IPv4 cổng 8080 (lấy bằng `./aws/lab.sh endpoint`).
- **Health:** `verify` gọi `/healthz` trước và chỉ in `DAY16_SMOKE` khi health trả `status: ok`.
- **Release/provider/model:** `/chat` và `/version` cùng báo `v1` · `openai` · `gpt-6-luna` (script kiểm tra hai endpoint khớp nhau).
- **`/chat`:** có câu trả lời thật từ model và `request_id=5383a951aaba4ba8aaf3b272a4daedaa`.

## Đối chiếu log

```text
$ ./aws/lab.sh logs
2026-11-30T10:14:07.605000+00:00 ecs/chatbot/2c32e4de4e5442559b31f37cb8360714 INFO:     chat_ok request_id=5383a951aaba4ba8aaf3b272a4daedaa version=v1 latency_ms=8496 tool_calls=4
```

Dòng `chat_ok` lấy từ CloudWatch Logs của task trên ECS, `request_id` khớp với `DAY16_SMOKE`; release `v1`; `tool_calls=4`; `latency_ms=8496`.

## Danh tính, đường request và secret

- **Danh tính deploy.** IAM user cá nhân của học viên (`hdu_vinai`) chạy `./aws/lab.sh` bằng AWS CLI: tự tạo secret trong Secrets Manager, tạo/cập nhật stack CloudFormation `day16-2a202603975` (VPC, ECR, CloudWatch Logs, ECS cluster, IAM role, task definition, service) và build/push image lên ECR của stack. Chỉ danh tính này cần quyền tạo hạ tầng.
- **Danh tính runtime.** ECS dùng **task execution role** do stack tạo, với quyền tối thiểu: `ecr:GetAuthorizationToken` (`Resource: '*'` vì action này không hỗ trợ scope), kéo image chỉ từ ECR repo của stack, `logs:CreateLogStream`/`PutLogEvents` chỉ vào log group của stack, và `secretsmanager:GetSecretValue` chỉ trên đúng ARN secret của học viên. Task definition không khai báo task role: mã chatbot chỉ gọi provider LLM qua HTTPS, không gọi API AWS nào.
- **Đường request.** Máy học viên → HTTP tới public IPv4 của task Fargate, cổng 8080 → Security group chỉ cho TCP 8080 từ IP `/32` của học viên → container (health check `/healthz`, API `/version`, `/chat`) → HTTPS outbound (443) qua Internet Gateway tới OpenAI API. Task chạy trong một trong hai public subnet ở hai AZ, `AssignPublicIp: ENABLED` để kéo image và gọi provider.
- **Secret.** Key gốc nằm trong `.env` trên máy cá nhân (không commit, không nộp). Học viên tự tạo secret Secrets Manager `day16/day16-2a202603975/llm-api-key/openai` bằng `./aws/lab.sh create-secret` (lệnh chỉ in ARN, không in key). Task definition tham chiếu secret qua trường `Secrets`: `LLM_API_KEY` ← `arn:aws:secretsmanager:us-east-1:<account>:secret:day16/day16-2a202603975/llm-api-key/openai-162840`. Khi task khởi động, ECS dùng execution role đọc secret và inject vào container thành biến môi trường `LLM_API_KEY`; key không nằm trong image hay task definition dạng plaintext.

## Dọn tài nguyên

Lệnh dọn đúng nhánh (cùng checkout, `AWS_REGION=us-east-1`, `LAB_NAME=day16-2a202603975`):

```text
$ ./aws/lab.sh destroy
cleanup_ok lab=day16-2a202603975
```

Xóa secret tự tạo:

```text
$ aws secretsmanager delete-secret --region "$AWS_REGION" --secret-id "$AWS_LLM_SECRET_ARN"
{
    "ARN": "arn:aws:secretsmanager:us-east-1:<account>:secret:day16/day16-2a202603975/llm-api-key/openai-162840",
    "Name": "day16/day16-2a202603975/llm-api-key/openai",
    "DeletionDate": "2026-12-30T17:16:36.958000+07:00"
}
```

Kiểm tra thêm sau khi dọn: `describe-stacks day16-2a202603975` báo stack không tồn tại, ECR repo `day16-2a202603975` không còn.

## Phần tự chọn hoặc lỗi còn gặp

- Mạng của học viên ra Internet qua hai IP luân phiên, trong khi security group chỉ mở TCP 8080 cho một IP `/32` (`STUDENT_CIDR`). Ở lượt chạy thử trước, `verify` báo `API verification failed (URLError)` dù task `RUNNING`/`HEALTHY`. Ở lượt này đã thêm rule ingress TCP 8080 thứ hai cho IP còn lại (vẫn `/32`) trước khi `verify`; rule bị xóa cùng security group khi `destroy`.
- Không làm phần L4 `v1 → v2 → v1`.
