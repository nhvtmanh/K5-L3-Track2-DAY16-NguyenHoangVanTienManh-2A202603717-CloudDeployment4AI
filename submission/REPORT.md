# Báo cáo Day 16 · Triển khai chatbot trên cloud

## Lượt chạy

| Trường                     | Giá trị                                                                 |
| -------------------------- | ----------------------------------------------------------------------- |
| Họ tên và MSSV             | Nguyễn Hoàng Văn Tiến Mạnh - 2A202603717                                |
| Cloud và cách triển khai   | AWS – AWS CLI + CloudFormation (PowerShell)                             |
| Tên lab                    | day16-2a202603717                                                       |
| Region                     | ap-southeast-2 (Sydney)                                                 |
| Release, provider và model | v1, gemini, gemini-3.1-flash-lite                                       |
| Image digest               | sha256:8a766034386a13d2a9788730796e74f8c412d005626e34fccd2db97e8258642b |

## Deploy và kiểm chứng API

**Kết quả triển khai**

Docker image được build với kiến trúc linux/amd64, gắn tag v1 và push lên Amazon ECR. CloudFormation sử dụng image digest để triển khai chatbot trên ECS Fargate.

**Kết quả CloudFormation:**

Successfully created/updated stack - day16-2a202603717

**Trạng thái ECS Service sau khi triển khai:**

```
{
  "Status": "ACTIVE",
  "DesiredCount": 1,
  "RunningCount": 1,
  "PendingCount": 0,
  "RolloutState": "COMPLETED"
}
```

ECS Service đã triển khai thành công và duy trì một Fargate Task đang chạy.

**Kiểm chứng Health Check**

Endpoint: GET /healthz

```
{"status":"ok"}
```

Kết quả xác nhận ứng dụng hoạt động và có thể truy cập từ máy tính local.

**Kiểm chứng phiên bản**

Endpoint: GET /version

```
{
  "version": "v1",
  "provider": "gemini",
  "model": "gemini-3.1-flash-lite"
}
```

Kết quả khớp với release, provider và model đã cấu hình khi triển khai.

**Kiểm chứng chatbot**

Thực hiện Smoke Test:

```
$env:DAY16_SERVICE_URL = $env:BASE_URL
python app/smoke.py
```

Kết quả:

```
{
  "status": "ok",
  "version": "v1",
  "model": "gemini-3.1-flash-lite",
  "provider": "gemini",
  "request_id": "7c243160ac7d4f06a3279154f0d2b6d5",
  "reply": "Theo ghi chú Day 16, việc triển khai chatbot trên cloud (AWS hoặc GCP) nhìn chung bao gồm các bước chính sau:\n\n1.  **Đóng gói ứng dụng:** Tạo Docker image cho chatbot.\n2.  **Lưu trữ:** Đẩy image lên Registry (AWS ECR hoặc GCP Artifact Registry).\n3.  **Triển khai:**\n    *   **AWS:** Sử dụng ECS (Elastic Container Service) với Fargate để chạy service.\n    *   **GCP:** Sử dụng Cloud Run để phục vụ container.\n4.  **Giám sát:** Cấu hình CloudWatch (AWS) hoặc Cloud Logging (GCP) để nhận và theo dõi log của chatbot.\n\n*Lưu ý: Đối với việc quản lý các thông tin nhạy cảm (secrets), bạn nên sử dụng dịch vụ chuyên dụng như AWS Secrets Manager hoặc Google Secret Manager thay vì để trực tiếp trong code.*"
}
```

Smoke Test trả về phản hồi chatbot và Request ID, xác nhận luồng xử lý từ máy local đến ECS Fargate và Gemini API hoạt động thành công.

## Đối chiếu log

Log thu thập từ Amazon CloudWatch:

```
2026-12-01T18:19:31.641000+00:00 ecs/chatbot/ddd58428c73f474f973a03ce9350d16e INFO: chat_ok request_id=7c243160ac7d4f06a3279154f0d2b6d5 version=v1 latency_ms=7138 tool_calls=2
```

## Danh tính, đường request và secret

**Deployment Identity**

Sử dụng IAM User của học viên thông qua AWS CLI Profile day16 để tạo CloudFormation Stack, triển khai hạ tầng, đăng nhập ECR, push Docker image và quản lý ECS Service.

**Runtime Identity**

ECS sử dụng IAM Task Execution Role để:

Pull Docker image từ ECR Repository của lab.

Đọc API Key từ đúng ARN trong AWS Secrets Manager.

Gửi log của container đến CloudWatch.

Container không sử dụng ECS Task Role vì application không cần trực tiếp gọi AWS API.

Task Execution Role áp dụng nguyên tắc Least Privilege bằng cách giới hạn quyền truy cập ECR Repository, CloudWatch Log Streams và secret thuộc phạm vi lab.

**Đường đi của request**

```mermaid
flowchart TD
    A["Local Computer"] -->|"HTTP - TCP 8080"| B["Internet Gateway"]
    B --> C["Public Subnet / Fargate Public IP"]
    C --> D["Security Group - Student IPv4 /32"]
    D --> E["ECS Fargate - Chatbot Container"]
    E <-->|"HTTPS - TCP 443"| F["Gemini API"]
    E -->|"Application Logs"| G["CloudWatch Logs"]
```

Máy tính local gửi HTTP request đến Public IP của Fargate Task qua cổng 8080. Security Group chỉ cho phép kết nối đến từ địa chỉ IPv4 public của học viên.

Chatbot xử lý request, gọi Gemini API qua HTTPS và trả kết quả về client. Log của container được gửi đến CloudWatch để theo dõi và đối chiếu Request ID.

**Quản lý API Key**

API Key được lưu trong AWS Secrets Manager do học viên tự tạo.

Khi Fargate Task khởi động, ECS sử dụng Task Execution Role để đọc secret và inject giá trị vào biến môi trường LLM_API_KEY theo cấu hình Task Definition.

API Key không được nhúng trực tiếp vào Docker image hoặc source code.

## Dọn tài nguyên

**Tên lab:** day16-2a202603717

**Region:** ap-southeast-2 (Sydney).

**Phương thức:** AWS CLI trên PowerShell, tương đương logic destroy trong aws/lab.sh.

**Lệnh dọn tài nguyên:**

```
aws cloudformation delete-stack --region $env:AWS_REGION --stack-name $env:LAB_NAME
aws cloudformation wait stack-delete-complete --region $env:AWS_REGION --stack-name $env:LAB_NAME
aws secretsmanager delete-secret --region $env:AWS_REGION --secret-id $env:AWS_LLM_SECRET_ARN
```

**Kết quả xóa secret:**

```
{
  "ARN": "arn:aws:secretsmanager:ap-southeast-2:727460865575:secret:day16/day16-2a202603717/llm-api-key/gemini-x5NTiM",
  "Name": "day16/day16-2a202603717/llm-api-key/gemini",
  "DeletionDate": "2027-01-01T01:30:58.918000+07:00"
}
```

## Phần tự chọn hoặc lỗi còn gặp

**L4 — Phát hành và quay lui**

Không thực hiện phần tự chọn v1 → v2 → v1.

**Lỗi tương thích đường dẫn trên Windows**

Khi chạy aws/lab.sh bằng Git Bash, AWS CLI không đọc được đường dẫn file theo định dạng Unix.

```
ParamValidation: Unable to load paramfile
[Errno 2] No such file or directory
```

Lỗi xảy ra tại các tham số --secret-string và --template-body.

Cách xử lý: Sử dụng PowerShell kết hợp AWS CLI trực tiếp, thực hiện các thao tác tương đương với logic của aws/lab.sh, giữ nguyên CloudFormation Template và cơ chế quản lý Ownership.

**Lỗi phân quyền tại Region us-east-1**

```
AccessDenied: cloudformation:DescribeStacks
with an explicit deny in a service control policy
```

Thao tác kiểm tra tài nguyên tại Region us-east-1 bị chặn bởi SCP của AWS Organizations. Do đó, chưa thể xác minh tài nguyên tại Region này.

**Kết quả đã xác minh**

- Triển khai thành công chatbot v1 trên ECS Fargate tại Sydney (ap-southeast-2).
- Health Check, Version API và Smoke Test thành công.
- Request ID trong phản hồi khớp với log chat_ok trên CloudWatch.
- CloudFormation Stack đã được xóa, không còn SSM Parameter thuộc lượt chạy và secret đã được lên lịch xóa.
- Cleanup được thực hiện thủ công bằng AWS CLI nên không có dòng cleanup_ok từ script gốc.
