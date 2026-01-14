# 🚦 Smart Traffic Light System on STM32
---
## 📖 Overview

Dự án **Smart Traffic Light System** thiết kế và mô phỏng một **hệ thống điều khiển đèn giao thông ngã tư hoàn chỉnh** sử dụng vi điều khiển **STM32F103**.

Khác với cách tiếp cận truyền thống dựa trên các vòng lặp `delay()` gây lãng phí tài nguyên CPU, hệ thống này áp dụng:

* **Finite State Machine (FSM)** để quản lý logic điều khiển
* **Simple Real‑Time Scheduler** để hỗ trợ đa nhiệm

Mục tiêu của dự án là xây dựng một hệ thống:

* Hoạt động **ổn định**
* **Không blocking**, tối ưu CPU
* **Dễ mở rộng**, dễ bảo trì
* Phù hợp với tư duy **Embedded Systems hiện đại**

---

## 🚀 Key Features

* 🔄 **Đa chế độ hoạt động**

  * `AUTO` – Tự động theo chu kỳ thời gian
  * `MANUAL` – Điều khiển thủ công
  * `CONFIG` – Cài đặt thời gian đèn

* ⏱ **Scheduler tối ưu O(1)**

  * Sử dụng **Linked List (Delay‑based)**
  * Chỉ cập nhật **node head** trong mỗi ngắt Timer

* 🎛 **Chống rung nút nhấn (Software Debouncing)**

  * Đảm bảo tín hiệu đầu vào chính xác

* 📟 **Giao diện trực quan**

  * Hiển thị trạng thái đèn và thời gian đếm ngược
  * Hỗ trợ **LCD hoặc LED 7 đoạn**

* ⚙️ **Cấu hình linh hoạt**

  * Thay đổi thời gian từng màu đèn trực tiếp trên hệ thống

---

## 🛠 System Architecture

### 1️⃣ Hardware

* **MCU:** STM32F103 (ARM Cortex‑M3)
* **Input:**

  * 3 nút nhấn chức năng
* **Output:**

  * Cụm đèn giao thông 2 hướng:

    * Đông – Tây
    * Nam – Bắc
  * LCD hoặc LED 7 đoạn hiển thị

---

### 2️⃣ Software Design


```
Application Layer
 ├─ FSM Auto Mode
 ├─ FSM Manual Mode
 ├─ FSM Config Mode
 └─ FSM Control Mode

Service Layer
 ├─ Scheduler (Linked List)
 └─ Button Debouncing

Hardware Abstraction Layer
 ├─ GPIO
 ├─ Timer
 └─ Display Driver
```

---

## 🔁 Finite State Machine (FSM)

Hệ thống được quản lý bởi các trạng thái chính:

### 🔹 AUTO Mode

* Hệ thống chạy tự động theo chu kỳ:

[
T_{cycle} = T_{Red} + T_{Yellow} + T_{Green}
]

* Tự động chuyển pha đèn cho hai hướng giao thông

---

### 🔹 CONFIG Mode

* Cho phép cấu hình thời gian từng màu đèn:

  * Red → Yellow → Green
* Giá trị thời gian hiển thị trực tiếp trên màn hình
* Nếu **tổng thời gian > 99s** → reset về mặc định

---

### 🔹 MANUAL Mode

* Người dùng chủ động chuyển trạng thái đèn
* Phù hợp cho debug, demo hoặc tình huống đặc biệt

---

## ⏰ Scheduler Design

Scheduler được thiết kế để **tối ưu chi phí xử lý**:

* **Cấu trúc:** Linked List (Delay tương đối)
* **Độ phức tạp:**

  * Thêm task: `O(1)`
  * Update mỗi tick: `O(1)`

### 🔧 Nguyên lý hoạt động

* Danh sách task được sắp xếp theo **delay tương đối**
* Trong mỗi ngắt Timer:

  * Chỉ giảm `Delay` của **node head**

### 🧩 Các hàm chính

* `SCH_Update()`

  * Gọi trong ISR Timer
  * Giảm delay của task đầu danh sách

* `SCH_Dispatch()`

  * Gọi trong vòng lặp `while(1)`
  * Thực thi task khi delay = 0

---

## 🎮 User Manual

Hệ thống sử dụng **3 nút nhấn**, chức năng thay đổi theo từng chế độ:

| Nút          | AUTO Mode                                                   | CONFIG Mode                 | MANUAL Mode           |
| ------------ | ----------------------------------------------------------- | --------------------------- | --------------------- |
| **Button 1** | Chuyển chế độ (Auto → Config Red → Yellow → Green → Manual) | Chuyển loại đèn cần cài đặt | Chuyển chế độ         |
| **Button 2** | Không dùng                                                  | Tăng thời gian cài đặt      | Chuyển trạng thái đèn |
| **Button 3** | Reset mặc định                                              | Lưu & quay về Auto          | Quay về Auto          |

### 📌 Lưu ý

* Hệ thống **khởi động mặc định ở AUTO mode**
* Trong CONFIG mode:

  * Nếu tổng thời gian > 99s → reset về giá trị mặc định

---

## 📂 Source Code Structure

```
Core/
 ├─ scheduler.c              // Scheduler O(1) dùng Linked List
 ├─ fsm_auto_mode.c          // Logic chế độ AUTO
 ├─ fsm_manual_mode.c        // Logic chế độ MANUAL
 ├─ fsm_config_mode.c        // Logic chế độ CONFIG
 ├─ fsm_control_mode.c       // Điều khiển chuyển mode
 └─ button_debounce.c        // Chống rung nút nhấn
```

