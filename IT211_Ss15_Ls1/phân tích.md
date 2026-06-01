# Phân tích logic bài IT211_Ss15_Ls1

## 1. Vấn đề của cấu hình ban đầu

Trong cấu hình Spring Security ban đầu, hệ thống chỉ cho phép truy cập công khai vào đường dẫn `/`, còn tất cả các đường dẫn khác đều sử dụng cấu hình:

```java
.anyRequest().authenticated()
```

Điều này có nghĩa là mọi request khác ngoài `/` chỉ cần người dùng đăng nhập thành công là được phép truy cập. Cấu hình này mới chỉ giải quyết phần **xác thực (Authentication)**, tức là kiểm tra người dùng đã đăng nhập hay chưa. Tuy nhiên, nó chưa xử lý phần **phân quyền (Authorization)**, tức là kiểm tra người dùng đó có quyền truy cập tài nguyên hay không.

Vì vậy, nếu một tài khoản thông thường như `user` đăng nhập thành công, hệ thống sẽ coi tài khoản này là hợp lệ. Khi đó, tài khoản `user` vẫn có thể truy cập vào `/admin/orders` vì đường dẫn này không có rule riêng yêu cầu quyền `ADMIN`. Đây là nguyên nhân khiến khu vực quản trị bị truy cập bởi người dùng không có quyền quản trị.

---

## 2. Nguyên nhân gốc rễ

Nguyên nhân chính là do `SecurityFilterChain` thiếu cấu hình phân quyền cụ thể cho nhóm URL `/admin/**`.

Cấu hình cũ:

```java
.requestMatchers("/").permitAll()
.anyRequest().authenticated()
```

Với cấu hình này:

* `/` được truy cập công khai.
* `/public/products` vẫn yêu cầu đăng nhập vì chưa được `permitAll()`.
* `/admin/orders` chỉ yêu cầu đăng nhập, không yêu cầu quyền `ADMIN`.
* `/user/profile` cũng chỉ yêu cầu đăng nhập.

Như vậy, hệ thống không phân biệt được tài khoản `USER` và tài khoản `ADMIN` khi truy cập khu vực quản trị. Đây là lỗi bảo mật vì chức năng quản lý đơn hàng là chức năng nhạy cảm, chỉ nên dành cho quản trị viên.

---

## 3. Cách khắc phục

Để khắc phục, cần bổ sung rule phân quyền theo vai trò trong `SecurityFilterChain`.

Cấu hình đúng:

```java
.authorizeHttpRequests(auth -> auth
        .requestMatchers("/", "/public/**").permitAll()
        .requestMatchers("/admin/**").hasRole("ADMIN")
        .anyRequest().authenticated()
)
```

Ý nghĩa:

* `requestMatchers("/", "/public/**").permitAll()`
  Cho phép mọi người truy cập trang chủ và tài nguyên công khai mà không cần đăng nhập.

* `requestMatchers("/admin/**").hasRole("ADMIN")`
  Chỉ cho phép người dùng có vai trò `ADMIN` truy cập các đường dẫn bắt đầu bằng `/admin/`.

* `anyRequest().authenticated()`
  Tất cả các đường dẫn còn lại đều yêu cầu người dùng phải đăng nhập.

---

## 4. Vì sao thứ tự rule quan trọng?

Spring Security đọc các rule theo thứ tự từ trên xuống dưới. Vì vậy, các rule cụ thể cần được đặt trước rule tổng quát.

Thứ tự đúng:

```java
.requestMatchers("/", "/public/**").permitAll()
.requestMatchers("/admin/**").hasRole("ADMIN")
.anyRequest().authenticated()
```

Nếu đặt:

```java
.anyRequest().authenticated()
```

lên trước, thì mọi request sẽ bị bắt bởi rule này trước khi Spring Security kịp kiểm tra các rule phía sau. Điều đó có thể làm cho các đường dẫn public vẫn bị yêu cầu đăng nhập hoặc các rule phân quyền không hoạt động đúng như mong muốn.

---

## 5. Phân biệt Authentication và Authorization trong bài này

Trong bài này có hai khái niệm quan trọng:

**Authentication** là xác thực danh tính người dùng.
Nó trả lời câu hỏi: “Bạn là ai?”
Ví dụ: người dùng nhập username và password để đăng nhập.

**Authorization** là phân quyền truy cập.
Nó trả lời câu hỏi: “Bạn được phép làm gì?”
Ví dụ: tài khoản `admin` có thể truy cập `/admin/orders`, còn tài khoản `user` thì không.

Cấu hình ban đầu chỉ có Authentication nhưng thiếu Authorization cho `/admin/**`, nên người dùng thường vẫn truy cập được trang quản trị sau khi đăng nhập.

---

## 6. Người dùng kiểm thử

Để kiểm tra cấu hình, hệ thống tạo hai tài khoản in-memory:

```java
UserDetails user = User.builder()
        .username("user")
        .password(passwordEncoder().encode("password"))
        .roles("USER")
        .build();

UserDetails admin = User.builder()
        .username("admin")
        .password(passwordEncoder().encode("password"))
        .roles("ADMIN")
        .build();
```

Tài khoản kiểm thử:

| Username | Password | Role  |
| -------- | -------- | ----- |
| user     | password | USER  |
| admin    | password | ADMIN |

Lưu ý: khi dùng `.roles("ADMIN")`, Spring Security sẽ tự hiểu authority thực tế là `ROLE_ADMIN`. Vì vậy, khi cấu hình:

```java
.hasRole("ADMIN")
```

thì tài khoản cần có role `ADMIN`.

---

## 7. Kết quả mong đợi sau khi sửa

| Trạng thái                      | URL                | Kết quả                   |
| ------------------------------- | ------------------ | ------------------------- |
| Chưa đăng nhập                  | `/`                | Truy cập được             |
| Chưa đăng nhập                  | `/public/products` | Truy cập được             |
| Chưa đăng nhập                  | `/user/profile`    | Bị chuyển đến trang login |
| Chưa đăng nhập                  | `/admin/orders`    | Bị chuyển đến trang login |
| Đăng nhập bằng `user/password`  | `/user/profile`    | Truy cập được             |
| Đăng nhập bằng `user/password`  | `/admin/orders`    | Bị từ chối, 403 Forbidden |
| Đăng nhập bằng `admin/password` | `/admin/orders`    | Truy cập được             |

---

## 8. Kết luận

Sau khi bổ sung cấu hình:

```java
.requestMatchers("/admin/**").hasRole("ADMIN")
```

hệ thống đã phân quyền đúng theo nghiệp vụ. Người dùng thông thường chỉ có thể truy cập các trang yêu cầu đăng nhập thông thường, còn khu vực quản trị `/admin/**` chỉ dành cho tài khoản có vai trò `ADMIN`.

Việc cấu hình `SecurityFilterChain` đúng giúp ứng dụng bảo mật hơn, tránh tình trạng người dùng không đủ quyền truy cập vào chức năng quản trị quan trọng như quản lý đơn hàng.
