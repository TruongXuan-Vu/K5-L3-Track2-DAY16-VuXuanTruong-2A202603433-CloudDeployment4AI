# Báo cáo Day 16 · Triển khai chatbot trên cloud

## Lượt chạy

| Trường | Giá trị |
| --- | --- |
| Lớp | L3 |
| Cloud và cách triển khai | AWS · CLI (`./aws/lab.sh deploy v1` / `./aws/lab.sh destroy`) |
| Tên lab và Region | `day16-2a202603433` · `ap-southeast-2` |
| Release, provider và model | `v1` · `openrouter` · `openai/gpt-4.1-mini` |
| Image digest | `sha256:6ae70b517ae4a9a813cff2b51373b74050eea230ba6e20a5d0d5a8bff843ebdd` |

## Deploy và kiểm chứng API

Dòng xác nhận deploy:

```
Deployed v1 (sha256:6ae70b517ae4a9a813cff2b51373b74050eea230ba6e20a5d0d5a8bff843ebdd). Run aws/lab.sh endpoint to get the task URL.
```

Endpoint của task (public IPv4 gán cho task Fargate): `http://16.179.179.115:8080`

Kết quả `./aws/lab.sh verify`:

```
DAY16_SMOKE {"status": "ok", "version": "v1", "model": "openai/gpt-4.1-mini", "provider": "openrouter", "request_id": "c5fa7cdbb6cc406fae4e30d561578766", "reply": "Theo ghi chú Day 16, triển khai chatbot trên cloud gồm các bước chính sau:\n\n- Trên AWS: Đóng gói chatbot thành image và lưu vào ECR (Elastic Container Registry). Dùng ECS (Elastic Container Service) để lập lịch và quản lý dịch vụ chatbot. Fargate cung cấp tài nguyên tính toán để chạy chatbot. CloudWatch tiếp nhận và quản lý logs.\n  \n- Trên Google Cloud: Lưu image chatbot vào Artifact Registry. Dùng Cloud Run để triển khai và phục vụ container chatbot. Cloud Logging nhận và quản lý logs từ dịch vụ.\n\nBạn muốn tôi hướng dẫn chi tiết từng bước trên nền tảng nào?"}
```

Các mốc đã kiểm chứng: health check `/healthz` → 200 OK, `/version` → `v1`, provider `openrouter`, model `openai/gpt-4.1-mini`, `/chat` trả câu trả lời thật từ model kèm `request_id`.

## Đối chiếu log

Dòng `chat_ok` từ CloudWatch log group `/ecs/day16-2a202603433` (`./aws/lab.sh logs`), khớp `request_id` với response ở trên:

```
2026-12-01T07:34:58.062000+00:00 ecs/chatbot/b213263a411046adbe2d1d0154ba2046 INFO:     chat_ok request_id=c5fa7cdbb6cc406fae4e30d561578766 version=v1 latency_ms=5989 tool_calls=2
```

Release: `v1` · `tool_calls`: `2` · `latency_ms`: `5989`.

## Danh tính, đường request và secret

- **Danh tính deploy:** phiên đăng nhập AWS tạm thời của lớp, profile `day16`, danh tính `arn:aws:sts::079214217905:assumed-role/AccountFullAccessRole/...` trong account `079214217905`. Quyền này cho phép tạo CloudFormation stack và các tài nguyên lab (VPC, ECR, ECS, IAM, SSM, CloudWatch).
- **Danh tính runtime:** ECS task chạy bằng **task execution role** (được CloudFormation tạo, trust `ecs-tasks.amazonaws.com`). Role này chỉ kéo image từ đúng ECR repo của stack (`ecr:GetAuthorizationToken` dùng `Resource: '*'` vì action không hỗ trợ resource scope; các action kéo layer/image giới hạn ở ARN repo) và ghi log vào đúng log group/stream (`logs:CreateLogStream`, `logs:PutLogEvents`). Không có ECS task role vì chatbot chỉ gọi provider LLM qua HTTPS.
- **Đường request:** máy gọi (IP công khai của học viên, nằm trong `STUDENT_CIDR` = `203.205.17.217/32`) → Internet Gateway → route table → public subnet → Security Group mở TCP 8080 từ đúng IP `/32` → task Fargate (public IPv4 `16.179.179.115:8080`). Container health check gọi `/healthz` qua `127.0.0.1:8080`. Egress HTTPS cho phép task gọi API OpenRouter.
- **Secret:** OpenRouter API key được script đọc từ `.env`, ghi vào **SSM Parameter Store** dưới dạng `SecureString` tại `/day16/day16-2a202603433/<owner>/llm-api-key/openrouter`. Lúc khởi động, ECS inject key vào container qua trường `Secrets` của task definition dưới tên biến `LLM_API_KEY`. Key không nằm trong image, không ghi vào log. Logs stdout/stderr đi qua driver `awslogs` tới CloudWatch.

## Dọn tài nguyên

Lệnh đã chạy từ gốc repo, sau khi lưu bằng chứng:

```bash
./aws/lab.sh destroy
```

Kết quả:

```
cleanup_ok lab=day16-2a202603433
```

Lệnh chờ xóa CloudFormation stack (ECS service/task, ECR images, CloudWatch log group, VPC) rồi thu hồi luôn SSM Parameter Store do solution tạo. Không tạo Secrets Manager secret riêng nên không có bước xóa secret bổ sung.

## Phần tự chọn hoặc lỗi còn gặp

- Đã thử lượt chạy với key Gemini (`gemini` / `gemini-3.6-flash`) trước đó: deploy và verify đầu tiên thành công, nhưng các lần verify sau gặp `GoogleRateLimitError` (502) do hết hạn mức API Gemini. Chuyển sang OpenRouter (`openai/gpt-4.1-mini`) thì verify thành công ổn định. Báo cáo dùng lượt chạy OpenRouter làm bằng chứng chính.
- Lớp L3 chỉ yêu cầu phần core (CP0–CP4), nên không thực hiện phần tự chọn `v1 → v2 → v1` (dành cho L4).
- Môi trường chạy trên Windows/Git Bash nên `aws/lab.sh` được điều chỉnh để convert đường dẫn Windows cho Python/CLI, ghi ECR auth thẳng vào Docker config (thay vì `docker login` bị lỗi Windows Credential Manager) và truyền SSM filter/delete qua file JSON. Các thay đổi này chỉ nhằm tương thích môi trường, không đổi logic triển khai.
