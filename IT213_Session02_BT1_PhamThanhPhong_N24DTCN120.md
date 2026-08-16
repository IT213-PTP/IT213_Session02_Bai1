# Bài tập 1: Phân tích & Lựa chọn — Cấu hình đa môi trường (Profiles) trong Spring Boot AI

**Thông tin sinh viên:**
- **Họ và tên:** Phạm Thanh Phong
- **Mã sinh viên / Lớp:** N24DTCN120
- **Môn học:** IT213
- **Session:** Session 02 - Bài tập 1

---

## 1. Kết luận & Phương án tối ưu nhất

> **ĐÁP ÁN TỐI ƯU NHẤT: PHƯƠNG ÁN B**

### Lý do lựa chọn:
1. **Tuân thủ cơ chế chuẩn của Spring Boot Profiles:** Spring Boot tự động kích hoạt và ghi đè (override) các thuộc tính dựa trên file cấu hình theo định dạng chuẩn `application-{profile}.properties` (hoặc `.yml`). Khi profile `local` hoặc `cloud` được kích hoạt (thông qua `spring.profiles.active` hoặc biến môi trường `SPRING_PROFILES_ACTIVE`), Spring Boot sẽ tự động nạp các tệp tương ứng.
2. **Tính đóng gói và Tách biệt môi trường (Encapsulation & Separation of Concerns):**
   - Môi trường `local` chỉ khai báo các thuộc tính phục vụ cho Ollama (Qwen2.5 Coder chạy local).
   - Môi trường `cloud` chỉ khai báo các thuộc tính dành riêng cho OpenRouter / Gemini API.
   - Tránh việc nạp thừa biến môi trường (như `${OPENROUTER_API_KEY}`) ở môi trường `local`, tránh lỗi ứng dụng khởi động thất bại do thiếu API Key khi làm việc offline/local development.
3. **Khai báo chuẩn thuộc tính Spring AI (Spring AI Standard Properties):**
   - Sử dụng chính xác các key mặc định của Spring AI Auto-Configuration: `spring.ai.ollama.base-url`, `spring.ai.ollama.chat.options.model`, `spring.ai.openai.api-key`, `spring.ai.openai.base-url`, `spring.ai.openai.chat.options.model`.
4. **Không cần thay đổi mã nguồn Java (Zero Java Code Change):**
   - Spring AI tự động kích hoạt Bean `ChatModel` tương ứng dựa trên cấu hình properties khả dụng của từng profile mà không cần lập trình viên phải viết thêm các `@Configuration` phức tạp hay `@ConditionalOnProperty`.

---

## 2. Phân tích chi tiết Phương án B (Tối ưu)

### Cấu trúc tổ chức:
- `application.properties`: Chứa cấu hình mặc định hoặc chung cho toàn ứng dụng. Việc đặt `spring.profiles.active=local` giúp ứng dụng mặc định chạy ở môi trường local khi phát triển.
- `application-local.properties`: Chứa cấu hình kết nối Ollama (chạy Qwen2.5 Coder tại `http://localhost:11434`).
- `application-cloud.properties`: Chứa cấu hình kết nối OpenRouter API (chạy Gemini 2.5 Flash).

### Cơ chế hoạt động của Spring Boot:
Khi `spring.profiles.active=local` (hoặc được ghi đè khi deploy sang `cloud` bằng `-Dspring.profiles.active=cloud` / `SPRING_PROFILES_ACTIVE=cloud`):
- Khi profile = `local`: Spring Boot nạp `application.properties` và `application-local.properties`. Spring AI chỉ thấy thuộc tính `spring.ai.ollama.*`, từ đó **chỉ tự động khởi tạo (Auto-configure) `OllamaChatModel`**.
- Khi profile = `cloud`: Spring Boot nạp `application.properties` và `application-cloud.properties`. Spring AI chỉ thấy thuộc tính `spring.ai.openai.*`, từ đó **chỉ tự động khởi tạo `OpenAiChatModel`**.

---

## 3. Phân tích điểm hạn chế & Lỗi kỹ thuật của các Phương án còn lại

### 3.1. Phương án A: Gộp chung cấu hình trong 1 file `application.properties`

```properties
# application.properties (gộp chung cấu hình)
spring.profiles.active=local
spring.ai.ollama.base-url=http://localhost:11434
spring.ai.ollama.chat.options.model=qwen2.5-coder:7b
spring.ai.openai.api-key=${OPENROUTER_API_KEY}
spring.ai.openai.base-url=https://openrouter.ai/api/v1
spring.ai.openai.chat.options.model=google/gemini-2.5-flash
```

#### ❌ Lỗi kỹ thuật & Hạn chế:
1. **Xung đột Bean (Bean Conflict / Multiple ChatModel Beans):**
   - Trong Spring AI, khi cả thuộc tính `spring.ai.ollama.*` và `spring.ai.openai.*` cùng hiện diện đồng thời trong cấu hình, Spring Boot Auto-Configuration sẽ cố gắng khởi tạo **cả 2 Bean `ChatModel`**: `OllamaChatModel` và `OpenAiChatModel`.
   - Nếu trong mã nguồn Java bạn autowire `ChatModel` (interface chung) mà không có `@Qualifier` hoặc chỉ định `@Primary`, Spring Boot sẽ quăng ngoại lệ `NoUniqueBeanDefinitionException` ngay khi khởi động.
2. **Khởi động thất bại do thiếu Biến môi trường (Unresolved Placeholder Failure):**
   - Phương án A khai báo `spring.ai.openai.api-key=${OPENROUTER_API_KEY}` ngay trong file chung. Khi lập trình viên chạy ứng dụng ở máy local mà chưa thiết lập biến môi trường `OPENROUTER_API_KEY` (do local dùng Ollama), Spring Boot sẽ báo lỗi `IllegalArgumentException` / `Could not resolve placeholder 'OPENROUTER_API_KEY'` và dừng ứng dụng ngay lập tức.
3. **Vi phạm tính Đóng gói & Quản lý Môi trường:**
   - Việc gộp tất cả cấu hình môi trường vào một nơi làm tăng nguy cơ rò rỉ cấu hình, khó quản lý và làm nhầm lẫn giữa các cấu hình dành cho môi trường Development và Production.

---

### 3.2. Phương án C: Tự thiết lập Key cấu hình riêng

```properties
# application.properties (tự thiết lập key cấu hình riêng)
spring.ai.active-model-type=ollama
spring.ai.ollama.url=http://localhost:11434
spring.ai.openai.url=https://openrouter.ai/api/v1
```

#### ❌ Lỗi kỹ thuật & Hạn chế:
1. **Vi phạm yêu cầu "Không sửa đổi mã nguồn Java":**
   - `spring.ai.active-model-type` là một key tự chế (custom key), không nằm trong tiêu chuẩn của Spring Boot hay Spring AI.
   - Để ứng dụng nhận biết key này và khởi tạo đúng mô hình, lập trình viên bắt buộc phải viết thêm mã nguồn Java (các lớp `@Configuration`, `@Bean`, sử dụng `@ConditionalOnProperty` hoặc `Environment` API để đọc key và tự khởi tạo `ChatModel`). Điều này **vi phạm trực tiếp yêu cầu đề bài** (chuyển đổi môi trường mà *không cần sửa đổi bất kỳ dòng mã nguồn Java nào*).
2. **Sai tên thuộc tính chuẩn (Properties Key Mismatch):**
   - Spring AI sử dụng key chuẩn là `spring.ai.ollama.base-url` và `spring.ai.openai.base-url`.
   - Phương án C dùng `spring.ai.ollama.url` và `spring.ai.openai.url`. Vì đặt sai tên key chuẩn, cơ chế Auto-Configuration của Spring AI sẽ **hoàn toàn bỏ qua** các cấu hình này.
3. **Thiếu thông tin cấu hình bắt buộc:**
   - Cấu hình hoàn toàn thiếu các tham số quan trọng như tên mô hình (`chat.options.model`) và API Key (`api-key`), dẫn đến ứng dụng không đủ thông tin để kết nối tới mô hình AI.

---

## 4. Bảng so sánh tổng hợp

| Tiêu chí | Phương án A | Phương án B (Tối ưu) | Phương án C |
| :--- | :--- | :--- | :--- |
| **Phân tách Profile** | ❌ Gộp chung 1 file | ✅ Tách riêng file theo profile | ❌ Gộp chung 1 file |
| **Sử dụng Key chuẩn Spring AI** | ✅ Đúp key chuẩn | ✅ Đúp key chuẩn | ❌ Sai key (`.url` thay vì `.base-url`) |
| **Nguy cơ Xung đột Bean (Bean Conflict)** | ⚠️ Rất cao (`NoUniqueBean`) | ✅ Không (Auto-config nạp theo Profile) | ⚠️ Có (nếu không viết Java code xử lý) |
| **Không cần sửa Java Code** | ⚠️ Cần thêm Qualifier/Primary | ✅ Không cần sửa dòng code nào | ❌ Bắt buộc phải viết Java Code mới chạy được |
| **Lỗi placeholder biến môi trường** | ❌ Dễ bị crash nếu thiếu API key | ✅ An toàn (chỉ nạp key ở Profile cloud) | ❌ Thiếu cấu hình API key |

---

## 5. Kết luận

**Phương án B** là giải pháp tối chuẩn nhất trong hệ sinh thái Spring Boot & Spring AI. Phương án này khai thác triệt để sức mạnh của **Spring Boot Profiles**, giữ cho mã nguồn sạch sẽ, linh hoạt, đảm bảo an toàn bảo mật và tuân thủ đúng nguyên lý phát triển phần mềm hiện đại (Clean Architecture / 12-Factor App).
