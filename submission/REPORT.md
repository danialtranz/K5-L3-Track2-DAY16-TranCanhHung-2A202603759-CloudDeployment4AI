# Báo cáo Day 16 · Triển khai chatbot trên cloud

## Lượt chạy

| Trường | Giá trị |
| --- | --- |
| Họ tên và MSSV | Tran Canh Hung · 2A202603759 |
| Cloud và cách triển khai | AWS · CLI (`./aws/lab.sh`) — **CP1 cloud bị chặn bởi Org SCP**; đã hoàn tất **smoke local** bằng Docker |
| Tên lab và Region dự kiến | `day16-2a202603759` · `us-east-1` |
| Release, provider và model | `local` · `gemini` · `gemini-3.1-flash-lite` |
| Image digest (local build) | `sha256:96bdb44e1382fabe1c83fce976e3fc377431a518e493b05953fcb60beffb9fa8` (`day16-chatbot:local`) |

## Deploy và kiểm chứng API

### Phần đã xác minh (local)

1. Docker Engine `29.6.1`, build image thành công:
   - `docker buildx build --load -t day16-chatbot:local app`
2. Chạy container local với key từ `.env` (không đưa key vào báo cáo):
   - Health: `GET /healthz` → `{"status":"ok"}`
3. Kết quả `DAY16_SMOKE` (file `submission/local_smoke.txt`):

```text
DAY16_SMOKE {"status": "ok", "version": "local", "model": "gemini-3.1-flash-lite", "provider": "gemini", "request_id": "bf4a7024ece44b5ebe5113472f820947", "reply": "Theo ghi chú Day 16, việc triển khai chatbot trên cloud (AWS hoặc GCP) bao gồm các bước chính sau:\n\n**Trên AWS:**\n1. **ECR (Elastic Container Registry):** Lưu trữ Docker image của chatbot.\n2. **ECS (Elastic Container Service):** Quản lý và điều phối các service.\n3. **Fargate:** Cung cấp hạ tầng tính toán (serverless).\n4. **CloudWatch:** Thu thập và lưu trữ log của ứng dụng.\n\n**Trên GCP:**\n1. **Artifact Registry:** Lưu trữ Docker image.\n2. **Cloud Run:** Triển khai và phục vụ container.\n3. **Cloud Logging:** Thu thập và lưu trữ log của ứng dụng.\n\nNgoài ra, bạn cần lưu ý quản lý các biến môi trường nhạy cảm (secrets) thông qua các dịch vụ bảo mật chuyên dụng của từng nền tảng thay vì hardcode trực tiếp vào mã nguồn."}
```

### Bước cloud bị chặn (CP1)

Đăng nhập CLI được với IAM user trên account org trường:

- Identity: `arn:aws:iam::873072308372:user/day16aw`
- Account: `873072308372`
- IAM policy gắn user: `AdministratorAccess`

Nhưng **Service Control Policy** của Organization explicit deny các API bắt buộc của lab:

`arn:aws:organizations::710249944251:policy/o-mjd91clpy7/service_control_policy/p-q589lhj4`

Bị chặn (bằng chứng `submission/scp_block_evidence.txt`):

- `secretsmanager:CreateSecret` / `ListSecrets`
- `ssm:PutParameter`
- `cloudformation:ListStacks`
- `ecr:DescribeRepositories`
- `ecs:ListClusters`

Vì vậy không chạy được `create-secret` → `deploy v1` trên account này. Học viên không đăng ký thêm AWS account cá nhân / GCP trong lần nộp này.

## Đối chiếu log

Log container local khớp cùng `request_id` với smoke (`submission/local_chat_log.txt`):

```text
INFO:     agent_ready version=local provider=gemini model=gemini-3.1-flash-lite
INFO:     chat_ok request_id=bf4a7024ece44b5ebe5113472f820947 version=local latency_ms=6079 tool_calls=3
```

- `request_id`: `bf4a7024ece44b5ebe5113472f820947` (khớp response)
- `version` / release: `local`
- `tool_calls`: `3`
- `latency_ms`: `6079`

Không có dòng `chat_ok` trên CloudWatch vì ECS chưa deploy được.

## Danh tính, đường request và secret

### Đã xác minh trên máy / account hiện có

- **Danh tính deploy (CLI):** IAM user `day16aw` qua profile `day16` (không dùng root).
- **Key LLM:** lưu local trong `.env` (đã gitignore); provider `gemini`.

### Theo thiết kế lab (`aws/infra.yaml`) — đường chạy khi deploy cloud thành công

- **Danh tính runtime:** ECS task **execution role** (`TaskExecutionRole`) do stack tạo; chatbot **không** cần ECS task role vì chỉ gọi LLM HTTPS ra ngoài.
- **Quyền execution role:** kéo image từ ECR repo của stack, ghi log group `/ecs/${StackName}`, đọc đúng ARN key (`secretsmanager:GetSecretValue` hoặc `ssm:GetParameters`).
- **Secret:** học viên tự tạo secret → ARN truyền vào task definition `Secrets` → ECS inject biến môi trường `LLM_API_KEY` lúc start container (không nhúng key vào image).
- **Đường request:** máy học viên (IPv4 trong `STUDENT_CIDR` /32) → public IP của task Fargate → Security Group TCP **8080** → container → LLM provider HTTPS (egress 443) → stdout → CloudWatch Logs (`awslogs`).

## Dọn tài nguyên

- **Cloud:** không tạo được stack / ECR / ECS / secret trên account bị SCP → không có tài nguyên lab cần `./aws/lab.sh destroy`.
- **Local:** đã `docker rm -f day16-local` sau smoke; image `day16-chatbot:local` chỉ nằm trên máy học viên.
- Không có dòng `cleanup_ok lab=...` vì chưa có lượt deploy cloud thành công.

## Phần tự chọn hoặc lỗi còn gặp

**Root cause:** Org SCP `p-q589lhj4` chặn CloudFormation, ECR, ECS, Secrets Manager, SSM dù IAM user có `AdministratorAccess`. Không thể hoàn tất CP1–CP4 cloud trên account `873072308372` nếu không đổi sang account/project không bị SCP hoặc được admin nới policy.

**Phần đã hoàn tất không cần đăng ký account mới:**

- CP0 setup (Docker, `.env`, AWS CLI identity, `LAB_NAME`, đọc template)
- Build image local + digest
- Smoke API local (`/healthz`, `/version`, `/chat`) với Gemini
- Đối chiếu `chat_ok` local theo `request_id`
- Giải thích IAM / mạng / secret theo `aws/infra.yaml`
- Báo cáo + bằng chứng trong `submission/`

**File đính kèm (không chứa key):**

- `submission/local_smoke.txt`
- `submission/local_chat_log.txt`
- `submission/scp_block_evidence.txt`
- `submission/aws_identity.json`
