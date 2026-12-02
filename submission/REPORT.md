# Báo cáo Day 16 · Triển khai chatbot trên cloud

## Lượt chạy

| Trường | Giá trị |
| --- | --- |
| Họ tên và MSSV | Tran Canh Hung · 2A202603759 |
| Cloud và cách triển khai | AWS · CLI (`./aws/lab.sh deploy v1`) |
| Tên lab và Region | `day16-2a202603759` · `us-east-1` |
| Release, provider và model | `v1` · `gemini` · `gemini-3.1-flash-lite` |
| Image digest | `sha256:069948434bae2ab1af7729c29cc96bda23ae82c989187f15f6b18c4bf726503e` |
| Endpoint | `http://32.199.201.51:8080` |
| Account deploy | `740906614437` · `arn:aws:iam::740906614437:user/Hung-day16-lab` |

## Deploy và kiểm chứng API

1. Tạo secret LLM: `export AWS_LLM_SECRET_ARN="$(./aws/lab.sh create-secret)"`
2. Deploy: `./aws/lab.sh deploy v1`
3. Xác nhận:

```text
Deployed v1 (sha256:069948434bae2ab1af7729c29cc96bda23ae82c989187f15f6b18c4bf726503e). Run aws/lab.sh endpoint to get the task URL.
```

4. Kết quả `./aws/lab.sh verify` (file `submission/cloud_smoke.txt`):

```text
DAY16_SMOKE {"status": "ok", "version": "v1", "model": "gemini-3.1-flash-lite", "provider": "gemini", "request_id": "9cd863d3a53244b29253e5bf175a226e", "reply": "Dựa trên ghi chú Day 16 cho AWS, các bước triển khai chatbot trên cloud bao gồm:\n\n1.  **Lưu trữ Image:** Đẩy Docker image của chatbot lên **Amazon ECR** (Elastic Container Registry).\n2.  **Thiết lập dịch vụ:** Sử dụng **Amazon ECS** (Elastic Container Service) để quản lý và lập lịch chạy dịch vụ chatbot.\n3.  **Cung cấp hạ tầng:** Sử dụng **AWS Fargate** để cung cấp tài nguyên tính toán (compute) mà không cần quản lý máy chủ.\n4.  **Giám sát:** Sử dụng **Amazon CloudWatch** để theo dõi và nhận các log từ chatbot."}
```

## Đối chiếu log

Dòng `chat_ok` trên CloudWatch (`submission/cloud_logs.txt`) khớp cùng `request_id`:

```text
INFO:     chat_ok request_id=9cd863d3a53244b29253e5bf175a226e version=v1 latency_ms=8959 tool_calls=1
INFO:     14.238.145.227:54023 - "POST /chat HTTP/1.1" 200 OK
```

- `request_id`: `9cd863d3a53244b29253e5bf175a226e` (khớp response verify)
- `version` / release: `v1`
- `tool_calls`: `1`
- `latency_ms`: `8959`

## Danh tính, đường request và secret

- **Danh tính deploy:** IAM user `Hung-day16-lab` trên account `740906614437` (policy `AdministratorAccess`, không thuộc Organization nên không bị SCP).
- **Danh tính runtime:** ECS task execution role do stack CloudFormation tạo; container không dùng task role vì chỉ gọi LLM qua HTTPS.
- **Secret:** AWS Secrets Manager `day16/day16-2a202603759/llm-api-key/gemini` → ARN được inject vào task definition field `Secrets` → biến môi trường `LLM_API_KEY` lúc start (không nhúng key vào image).
- **Đường request:** máy học viên (`STUDENT_CIDR=14.238.145.227/32`) → public IPv4 task Fargate (`32.199.201.51:8080`) → Security Group TCP 8080 → container → Gemini HTTPS → stdout → CloudWatch Logs group `/ecs/day16-2a202603759`.

## Dọn tài nguyên

Đã thu hồi sau khi lưu bằng chứng CP1–CP3.

```bash
./aws/lab.sh destroy
aws secretsmanager delete-secret --region us-east-1 --secret-id "$AWS_LLM_SECRET_ARN"
```

- Tên lab: `day16-2a202603759`
- Bằng chứng destroy (`submission/cleanup_ok.txt`):

```text
cleanup_ok lab=day16-2a202603759
```

- Bằng chứng xóa secret (`submission/delete_secret.json`):

```json
{
    "ARN": "arn:aws:secretsmanager:us-east-1:740906614437:secret:day16/day16-2a202603759/llm-api-key/gemini-J5y55I",
    "Name": "day16/day16-2a202603759/llm-api-key/gemini",
    "DeletionDate": "2027-01-01T17:02:37.461000+07:00"
}
```

## Phần tự chọn hoặc lỗi còn gặp

### Lượt account trường trước đó (bị SCP)

Account `873072308372` / user `day16aw` bị Org SCP `p-q589lhj4` explicit deny CloudFormation, ECR, ECS, Secrets Manager (bằng chứng `submission/scp_block_evidence.txt`). Đã chuyển sang account cá nhân `740906614437` để hoàn tất CP1–CP3.

### Ghi chú Windows

Trên Git Bash + AWS CLI native Windows, đã chỉnh `aws/lab.sh` để dùng đường dẫn Windows (`cygpath -m`) cho `--secret-string file://...`, CloudFormation template, và `MSYS2_ARG_CONV_EXCL` cho log group `/ecs/...`.

### File đính kèm (không chứa key)

- `submission/cloud_smoke.txt`
- `submission/cloud_logs.txt`
- `submission/aws_identity.json`
- `submission/cleanup_ok.txt`
- `submission/delete_secret.json`
- `submission/scp_block_evidence.txt` (lượt account trường bị chặn)
- `submission/local_smoke.txt` / `local_chat_log.txt` (smoke local trước đó)
