# Mastra Realtime Voice Chat

## 🌟 Giới thiệu / Overview

**Mastra Realtime Voice Chat** là một ứng dụng chat bằng giọng nói thời gian thực được xây dựng với công nghệ OpenAI Realtime API và framework Mastra. Ứng dụng cho phép người dùng giao tiếp bằng giọng nói trực tiếp với AI một cách tự nhiên và mượt mà.

### ✨ Tính năng chính / Key Features

- ** Chat giọng nói thời gian thực**: Trò chuyện với AI bằng giọng nói không cần chờ đợi
- **🌍 Hỗ trợ đa ngôn ngữ**: Giao diện hỗ trợ tiếng Việt, English, 日本語, 한국어
- **⚡ Phản hồi tức thì**: Sử dụng OpenAI Realtime API để có phản hồi nhanh chóng
- **🎯 Giao diện thân thiện**: Frontend được xây dựng với React và Vite
- **🔧 Dễ dàng tùy chỉnh**: Backend sử dụng Mastra framework linh hoạt

### 🎯 Mục đích sử dụng / Use Cases

- **Demo công nghệ**: Trải nghiệm khả năng của OpenAI Realtime API
- **Học tập**: Tìm hiểu cách tích hợp voice chat với AI
- **Phát triển**: Làm nền tảng cho các ứng dụng voice chat phức tạp hơn
- **Thử nghiệm**: Test các tính năng AI voice trong môi trường development

## 📋 Prerequisites

- Node.js 20.9.0 or higher
- pnpm package manager
- OpenAI API key

## 🔧 Installation

1. Clone the repository:

```bash
git clone <repository-url>
cd mastra-realtime-voice-api-demo
```

2. Install dependencies:

```bash
# Frontend
cd frontend
pnpm install

# Backend
cd ../mastra-voice-app
pnpm install
```

3. Set up environment variables:

Configure your OpenAI API key in the `.env` file.

```bash
# Create .env file in mastra-voice-app directory
OPENAI_API_KEY=sk-proj-xxxx
```

## 🚀 Usage

### Hướng dẫn sử dụng / Development Mode

**Bước 1: Khởi động server backend**
```bash
cd mastra-voice-app
pnpm run dev
```

**Bước 2: Khởi động frontend**
```bash
cd frontend
pnpm run dev
```

**Bước 3: Truy cập ứng dụng**
- Mở trình duyệt và truy cập địa chỉ được hiển thị (thường là `http://localhost:5173`)
- Cho phép quyền truy cập microphone khi được yêu cầu
- Nhấn nút mic để bắt đầu nói chuyện với AI
- AI sẽ phản hồi bằng giọng nói một cách tự nhiên

### Development Mode

1. Start the backend server:

```bash
cd mastra-voice-app
pnpm run dev
```

2. Start the frontend:

```bash
cd frontend
pnpm run dev
```

3. Access in your browser

### Production Build

**Để build cho production:**

```bash
# Backend
cd mastra-voice-app
pnpm build

# Frontend
cd frontend
pnpm build
```

## 📁 Project Structure

**Cấu trúc dự án / Project Structure:**

```
mastra-realtime-voice-api-demo/
├── frontend/                 # React frontend - Giao diện người dùng
│   ├── src/
│   │   ├── App.tsx          # Ứng dụng chính
│   │   ├── i18n/            # Cài đặt đa ngôn ngữ
│   │   └── ...
│   ├── package.json
│   └── vite.config.ts
├── mastra-voice-app/        # Mastra backend - Server xử lý
│   ├── src/
│   │   └── mastra/          # Cấu hình và tính năng Mastra
│   ├── package.json
│   └── .mastra/
└── README.md
```

### Mastra Configuration

**Cấu hình Mastra:**
Mastra configuration is managed in the `mastra-voice-app/src/mastra/` directory.

Cấu hình Mastra được quản lý trong thư mục `mastra-voice-app/src/mastra/`. Đây là nơi chứa:

- **Cấu hình API**: Kết nối với OpenAI Realtime API
- **Xử lý audio**: Quản lý luồng audio input/output  
- **Logic chat**: Xử lý cuộc hội thoại và phản hồi

## 🔧 Yêu cầu kỹ thuật / Technical Requirements

- **Node.js**: Phiên bản 20.9.0 trở lên
- **Package Manager**: pnpm (khuyến nghị) hoặc npm
- **OpenAI API Key**: Cần có tài khoản OpenAI và API key
- **Trình duyệt**: Chrome, Firefox, Safari, Edge (hỗ trợ Web Audio API)
- **Microphone**: Cần có microphone để sử dụng tính năng voice chat

## 📝 License

This project is licensed under the MIT License.

## ⚠️ Disclaimer

**Lưu ý quan trọng / Important Notes:**

This project is created for demonstration purposes and is not recommended for production use. Please note the following points when using this application:

Dự án này được tạo ra nhằm mục đích demo và không được khuyến nghị sử dụng trong môi trường production. Vui lòng lưu ý các điểm sau khi sử dụng ứng dụng:

- **API Usage Costs**: This application uses OpenAI's Realtime API. API usage incurs charges. Please check [OpenAI's pricing](https://openai.com/pricing) for details.
- **Chi phí API**: Ứng dụng sử dụng OpenAI Realtime API và sẽ phát sinh chi phí. Vui lòng kiểm tra [bảng giá OpenAI](https://openai.com/pricing) để biết chi tiết.

- **Data Processing**: Voice data is sent to OpenAI servers. Avoid conversations containing confidential or personal information.
- **Xử lý dữ liệu**: Dữ liệu giọng nói được gửi đến server OpenAI. Tránh các cuộc hội thoại chứa thông tin bí mật hoặc cá nhân.

- **Support**: This demo project is provided for educational and experimental purposes, and continuous support is not guaranteed.
- **Hỗ trợ**: Dự án demo này được cung cấp cho mục đích giáo dục và thử nghiệm, không đảm bảo hỗ trợ liên tục.

Users are responsible for using this project at their own risk, and the developers assume no responsibility for any costs or issues that may arise.

Người dùng có trách nhiệm sử dụng dự án này với rủi ro của chính mình, và các nhà phát triển không chịu trách nhiệm về bất kỳ chi phí hoặc vấn đề nào có thể phát sinh.

## 🆘 Support

**Hỗ trợ / Support:**

If you have any issues or questions, please report them on the GitHub Issues page.

Nếu bạn gặp bất kỳ vấn đề hoặc có câu hỏi nào, vui lòng báo cáo trên trang GitHub Issues.

## 🔗 Related Links

**Liên kết liên quan / Useful Links:**

- [Mastra Official Website](https://mastra.ai) - Trang web chính thức của Mastra
- [OpenAI Realtime API](https://openai.com/blog/introducing-the-realtime-api) - Tài liệu OpenAI Realtime API
- [React Documentation](https://react.dev/) - Tài liệu React
- [Vite Documentation](https://vitejs.dev/) - Tài liệu Vite

## 🚀 Bắt đầu nhanh / Quick Start

1. **Clone repository:**
   ```bash
   git clone <repository-url>
   cd mastra-realtime-voice-api-demo
   ```

2. **Cài đặt dependencies:**
   ```bash
   cd frontend && pnpm install
   cd ../mastra-voice-app && pnpm install
   ```

3. **Thiết lập API key:**
   ```bash
   # Tạo file .env trong thư mục mastra-voice-app
   echo "OPENAI_API_KEY=sk-proj-xxxx" > mastra-voice-app/.env
   ```

4. **Chạy ứng dụng:**
   ```bash
   # Terminal 1: Backend
   cd mastra-voice-app && pnpm run dev
   
   # Terminal 2: Frontend  
   cd frontend && pnpm run dev
   ```

5. **Truy cập:** Mở `http://localhost:5173` và bắt đầu chat bằng giọng nói!
