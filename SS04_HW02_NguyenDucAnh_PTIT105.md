# Bài tập 2

## BÀI 2: Tối ưu Prompt (Thực hành viết Prompt giải nghĩa Stack Trace và gỡ lỗi)

### 1. Nội dung Prompt sau khi tối ưu

Dựa trên nguyên tắc cấu trúc 5 thành phần, prompt thô được xây dựng lại một cách chuyên nghiệp như sau nhằm định hướng AI xử lý đúng vấn đề, không "ảo giác" và tuân thủ chặt chẽ nguyên lý OOP:

**[Prompt Tối Ưu]**
```text
Hãy đóng vai trò là một chuyên gia gỡ lỗi Java (Java Debugger) dày dặn kinh nghiệm. 

Nhiệm vụ của bạn là phân tích nguyên nhân và khắc phục triệt để lỗi NullPointerException đang xảy ra trong class `UserManager`.

Dưới đây là ngữ cảnh bao gồm đoạn mã nguồn và Stack Trace báo lỗi trên console:

[Mã nguồn hiện tại]
import java.util.List;
public class UserManager {
    private List<String> users; // Lỗi: Danh sách chưa được khởi tạo (null)
    public void addUser(String user) {
        users.add(user); // Dòng gây lỗi NullPointerException
    }
}

[Stack Trace]
Exception in thread "main" java.lang.NullPointerException: Cannot invoke "java.util.List.add(Object)" because "this.users" is null
 	at UserManager.addUser(UserManager.java:7)
 	at Main.main(Main.java:6)

Yêu cầu và Ràng buộc:
1. Giải thích cụ thể và ngắn gọn nguyên nhân gốc rễ (Root Cause) của lỗi trên dựa vào đoạn Stack Trace.
2. Đề xuất cách sửa chữa an toàn nhất (khởi tạo danh sách bằng `ArrayList`).
3. Đảm bảo mã nguồn sau khi sửa không phá vỡ tính bao đóng (Encapsulation) của Lập trình hướng đối tượng (OOP) (tức là không được mở quyền truy cập `public` cho thuộc tính `users`).

Định dạng đầu ra:
Trình bày phần giải thích lỗi bằng tiếng Việt, sau đó cung cấp đoạn mã nguồn Java hoàn chỉnh và an toàn đã được sửa chữa trong một khối code (markdown code block).
```

---

### 2. Kết quả trả về mô phỏng từ AI (Theo đúng Prompt trên)

**Nguyên nhân gốc rễ (Root Cause):**
Dựa vào Stack Trace `Cannot invoke "java.util.List.add(Object)" because "this.users" is null`, lỗi xảy ra ở dòng 7 (`users.add(user);`) là do biến `users` chỉ mới được khai báo kiểu dữ liệu `List<String>` nhưng chưa bao giờ được khởi tạo vùng nhớ thực tế. Trong Java, mọi object không được khởi tạo đều mang giá trị mặc định là `null`. Việc gọi phương thức `.add()` từ một đối tượng `null` sẽ lập tức gây ra lỗi `NullPointerException`.

**Mã nguồn Java hoàn chỉnh và an toàn:**

```java
import java.util.List;
import java.util.ArrayList;

public class UserManager {
    
    // Thuộc tính vẫn giữ nguyên modifier "private" để đảm bảo tính bao đóng (Encapsulation).
    // Giải pháp an toàn nhất: Khởi tạo sẵn một ArrayList ngay tại thời điểm khai báo
    // (hoặc khởi tạo thông qua Constructor).
    private List<String> users = new ArrayList<>();

    public void addUser(String user) {
        // [Tùy chọn bổ sung] Đảm bảo phần tử thêm vào cũng không được phép null
        if (user != null) {
            users.add(user);
        }
    }
    
    // Nếu muốn lấy danh sách từ bên ngoài, nên trả về một danh sách chỉ đọc (unmodifiable)
    // để không phá vỡ Encapsulation.
    /*
    public List<String> getUsers() {
        return java.util.Collections.unmodifiableList(users);
    }
    */
}
```
