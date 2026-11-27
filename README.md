# AI Legal Assistant

Trợ lý pháp lý thử nghiệm dành cho doanh nghiệp, hỗ trợ tra cứu văn bản pháp luật Việt Nam và xử lý hợp đồng bằng mô hình ngôn ngữ kết hợp tìm kiếm tài liệu (RAG).

> Dự án đang trong giai đoạn phát triển. Câu trả lời và hợp đồng tạo ra cần được đối chiếu với văn bản chính thức còn hiệu lực và chuyên gia pháp lý trước khi sử dụng. Không triển khai công khai hoặc đưa dữ liệu nhạy cảm vào hệ thống khi chưa hoàn thiện xác thực, phân quyền và bảo vệ dữ liệu.

## Chức năng

- Tra cứu và hỏi đáp dựa trên kho tài liệu pháp luật trong `chatbot/data_laws`.
- Phân tích hợp đồng được tải lên, hỗ trợ tạo và tải biểu mẫu hợp đồng.
- Lưu lịch sử hội thoại, ghi nhận phản hồi và hiển thị thông báo.
- Tìm kiếm kết hợp Qdrant, BM25 và mô hình embedding tiếng Việt; hỗ trợ nhiều nhà cung cấp LLM.

## Công nghệ và cấu trúc

Frontend sử dụng React, TypeScript và Vite; backend sử dụng FastAPI, SQLite, Qdrant và các thư viện xử lý tài liệu Python.

```text
app/                 Giao diện React/Vite
chatbot/             API, RAG, guardrail, dữ liệu luật và biểu mẫu
scripts/             Script kiểm thử và hỗ trợ vận hành
tests/               Bộ dữ liệu đánh giá
docs_and_references/ Tài liệu và yêu cầu dự án
docker-compose.yml   Cấu hình chạy các dịch vụ bằng Docker
```

## Chạy cục bộ

Yêu cầu Python 3.11, Node.js, npm và kết nối mạng để cài thư viện, tải mô hình và sử dụng LLM. Các lệnh bên dưới chạy từ thư mục gốc dự án trong PowerShell.

1. Tạo môi trường Python và cài thư viện:

   ```powershell
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   pip install -r chatbot/requirements.txt
   ```

2. Tạo file `.env` tại thư mục gốc. Ví dụ sử dụng Gemini và Qdrant lưu trên đĩa cục bộ:

   ```env
   LLM_PROVIDER=gemini
   GEMINI_API_KEY=your_gemini_api_key
   QDRANT_HOST=local
   API_KEY=your_local_api_key
   ```

   Không commit file `.env` hoặc khóa thật. Hệ thống cũng hỗ trợ `LLM_PROVIDER=ollama` hoặc `openrouter`; các giá trị tương ứng được cấu hình trong `chatbot/config.py`.

3. Chạy backend:

   ```powershell
   python -m uvicorn chatbot.api:app --host 127.0.0.1 --port 8000
   ```

   API và tài liệu tương tác có tại `http://localhost:8000` và `http://localhost:8000/docs`. Lần đầu khởi động có thể mất thời gian tải mô hình và tạo chỉ mục.

4. Trong một cửa sổ terminal khác, cấu hình và chạy frontend:

   ```powershell
   cd app
   npm install
   ```

   Tạo `app/.env.local` với các giá trị khớp backend:

   ```env
   VITE_API_URL=http://localhost:8000
   VITE_API_KEY=your_local_api_key
   ```

   ```powershell
   npm run dev
   ```

   Mở `http://localhost:2000`. Biến `VITE_` được đưa vào mã chạy trên trình duyệt; API key theo cách này không phải bí mật và không cung cấp xác thực người dùng an toàn.

## Docker

Sau khi tạo `.env` ở thư mục gốc, có thể thử chạy `docker compose up --build`. Cấu hình hiện tại dùng Qdrant local cho backend, đồng thời khai báo một service Qdrant riêng; frontend chạy Vite development server. Đường dẫn cache Hugging Face trong Compose gắn với máy phát triển và có thể cần điều chỉnh trên máy khác. Đây là cấu hình phát triển, chưa phải cấu hình production.

## Kiểm tra

```powershell
python scripts/test_guardrails.py
cd app
npm run build
npx tsc --noEmit
```

Script guardrail in kết quả từng trường hợp; hiện cần đọc kết quả vì script không trả mã lỗi khi có ca thất bại. Bộ dữ liệu trong `tests/evaluation_dataset.json` chưa thay thế được đánh giá chất lượng pháp lý đầu-cuối.

## Lưu ý dữ liệu và bảo mật

- Lịch sử hội thoại và phản hồi được lưu trong `feedback.db`; file này hiện đang được Git theo dõi. Kiểm tra và loại bỏ dữ liệu nhạy cảm trước khi chia sẻ repository.
- API key dùng chung và `client_id` do trình duyệt cung cấp chưa tạo được ranh giới truy cập an toàn giữa người dùng.
- Cần bổ sung kiểm soát kích thước và tên file tải lên, chính sách lưu/xóa dữ liệu, kiểm thử bảo mật và cơ chế xác thực trích dẫn trước khi dùng trong môi trường thực tế.

Tài liệu trong `docs_and_references/` có thể mô tả các phiên bản kiến trúc trước đây; ưu tiên mã nguồn và README này khi cài đặt.
