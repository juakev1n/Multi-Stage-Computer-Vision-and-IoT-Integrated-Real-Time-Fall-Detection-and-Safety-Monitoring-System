<div align="center">

<img src="./assets/readme_banner.png" alt="SafeGuard AI — Monochrome Architectural Hero Banner" width="100%" />

<br />
<br />

### Hệ thống Phát hiện Té ngã & Giám sát An toàn Thời gian thực Tích hợp Thị giác Máy tính Đa tầng và IoT

*Nền tảng giám sát ưu tiên xử lý cục bộ và quyền riêng tư, kết hợp lõi AI lọc báo giả 3 tầng, không gian 3D Digital Twin offline, chế độ Ban Đêm LiDAR 0-Lux, trạm phần cứng đặt bàn không dây ESP32 và kênh cứu hộ 2 chiều.*

<p>
  <img src="https://img.shields.io/badge/Tr%E1%BA%A1ng%20th%C3%A1i-WIP-F4F4F5?style=flat-square&labelColor=0B0D10" alt="Trạng thái: Đang phát triển" />
  <img src="https://img.shields.io/badge/Python-3.9%2B-181B20?style=flat-square&labelColor=0B0D10&logo=python&logoColor=white" alt="Python 3.9+" />
  <img src="https://img.shields.io/badge/FastAPI-Backend-181B20?style=flat-square&labelColor=0B0D10&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/PyTorch-BiLSTM-181B20?style=flat-square&labelColor=0B0D10&logo=pytorch&logoColor=white" alt="PyTorch" />
  <img src="https://img.shields.io/badge/Pose-YOLOv8%20%26%20MediaPipe-181B20?style=flat-square&labelColor=0B0D10" alt="YOLOv8 & MediaPipe" />
  <img src="https://img.shields.io/badge/Three.js-3D%20Offline-181B20?style=flat-square&labelColor=0B0D10&logo=threedotjs&logoColor=white" alt="Three.js" />
  <img src="https://img.shields.io/badge/ESP32-Radar%2024GHz-181B20?style=flat-square&labelColor=0B0D10&logo=espressif&logoColor=white" alt="ESP32 + Radar 24GHz" />
  <img src="https://img.shields.io/badge/macOS-Apple%20Silicon-181B20?style=flat-square&labelColor=0B0D10&logo=apple&logoColor=white" alt="macOS Apple Silicon" />
</p>

<p>
  <a href="./README.md">English</a> &nbsp;/&nbsp; <strong>Tiếng Việt</strong>
</p>

<p>
  <a href="#tổng-quan">Tổng quan</a> &nbsp;·&nbsp;
  <a href="#kiến-trúc-hệ-thống">Kiến trúc</a> &nbsp;·&nbsp;
  <a href="#tính-năng-cốt-lõi">Tính năng</a> &nbsp;·&nbsp;
  <a href="#phần-cứng-desktop-pod">Phần cứng</a> &nbsp;·&nbsp;
  <a href="#công-nghệ-sử-dụng">Công nghệ</a> &nbsp;·&nbsp;
  <a href="#lộ-trình-phát-triển">Lộ trình</a> &nbsp;·&nbsp;
  <a href="#hướng-dẫn-chạy-nhanh">Chạy nhanh</a>
</p>

</div>

---

> [!NOTE]
> **Đang trong quá trình phát triển (Work in Progress):** Repository này thuộc đề tài **Đồ án Chuyên ngành Nâng cao**. Ở giai đoạn hiện tại, bản commit đầu tiên trình bày **tổng quan ý tưởng, kiến trúc Full-Stack, ảnh render CAD vỏ thiết bị và lộ trình hoàn thiện** để báo cáo Giảng viên hướng dẫn. Mã nguồn nguyên mẫu cục bộ (`CODE/`), kết quả huấn luyện `FallBiLSTM` trên bộ dữ liệu chuẩn và bảng thực nghiệm Ablation Study sẽ được cập nhật dần trong các mốc tiếp theo.

---

## Tổng quan

Té ngã là một trong những nguyên nhân hàng đầu gây chấn thương nghiêm trọng ở **người cao tuổi hoặc bệnh nhân sống một mình**, đặc biệt khi nạn nhân bị ngất hoặc không thể tự gọi người trợ giúp trong "thời gian vàng". Các giải pháp hiện nay vẫn tồn tại **3 điểm nghẽn lớn**:

| Điểm nghẽn | Hạn chế của giải pháp truyền thống | Hướng giải quyết của SafeGuard AI |
| :--- | :--- | :--- |
| **Thiết bị đeo (Wearables)** | Người cao tuổi dễ quên đeo, quên sạc pin, cảm thấy vướng víu hoặc tháo ra khi sinh hoạt trong nhà. | **Giám sát không tiếp xúc** kết hợp thị giác máy tính, cảm biến Radar vi sóng 24 GHz và loa/nút bấm đặt tại bàn. |
| **Báo động giả cao** | Camera AI 1 tầng dùng ngưỡng tĩnh dễ báo nhầm khi ngồi nhanh, cúi nhặt đồ, tập thể dục, nằm nghỉ trên giường/sofa, đổi góc camera hoặc bị che khuất. | **Lõi AI lọc báo giả 3 tầng** (sinh cơ học chuẩn hóa → `Bi-LSTM + Attention` chuỗi thời gian → VLM bất đồng bộ fail-safe) kèm **Vùng An Toàn (Safe Zone)**. |
| **Quyền riêng tư & cứu hộ 1 chiều** | Đẩy video liên tục lên đám mây gây lo ngại riêng tư; không thể lắp camera trong nhà vệ sinh; thiếu nút hủy báo giả và đàm thoại tức thì tại chỗ. | **Ưu tiên xử lý cục bộ (Edge-first)**, không đặt camera trong WC (theo dõi gián tiếp bằng ngưỡng thời gian cửa WC + định hướng Radar 60 GHz), nút **`TÔI ỔN` / `SOS`** và **Zalo/Telegram 2 chiều phát giọng tiếng Việt**. |

### Bốn trụ cột kỹ thuật

1. **Lõi AI phát hiện té ngã 3 tầng:** Đặc trưng sinh cơ học bất biến khoảng cách & máy trạng thái 4 cấp → Học sâu chuỗi thời gian `FallBiLSTM + Attention` → Xác minh ngữ cảnh bất đồng bộ bằng VLM (fail-safe).
2. **Không gian 3D Digital Twin & Hiệu chỉnh hình học Camera:** Mô phỏng căn phòng offline bằng Three.js, tự động đề xuất bộ ngưỡng sinh cơ học theo góc lắp đặt camera, Auto-Follow Digital PTZ và chế độ Ban Đêm LiDAR 0-Lux.
3. **Trạm phần cứng đặt bàn không dây (`SafeGuard Desktop Pod`):** Vỏ in 3D nghiêng công thái học 15°, tích hợp `ESP32`, màn hình `OLED 0.96"`, 3 LED, còi Buzzer dự phòng, loa 3W I2S phát tiếng Việt, Radar hiện diện/nhịp thở 24 GHz và 2 nút cơ lớn **`TÔI ỔN` / `SOS`**.
4. **Cứu hộ tương tác 2 chiều & Bằng chứng sự cố:** Bộ đệm vòng tự ghép clip ~6.5 giây (3.5s trước + 3.0s sau khi ngã) lưu SQLite; người thân có thể xác nhận, hủy báo giả, chụp ảnh nhanh hoặc **phát lời nhắn giọng nói trực tiếp qua loa 3W** từ Zalo/Telegram.

---

## Kiến trúc hệ thống

```mermaid
flowchart TB
    subgraph INPUT["Tầng Thu thập & Cảm biến"]
        CAM["Camera RGB / ESP32-CAM / RTSP / MP4"]
        LIDAR["iPhone 15 Pro LiDAR<br/>(Record3D USB, tùy chọn)"]
        POD_IN["SafeGuard Desktop Pod<br/>(ESP32 + Radar 24GHz + TÔI ỔN / SOS)"]
    end

    subgraph EDGE["Edge AI Server (FastAPI + Python — Xử lý cục bộ)"]
        T1["Tầng 1: Dual Pose Engine<br/>(YOLOv8n-pose / MediaPipe Pose)<br/>5 đặc trưng sinh cơ học + EMA + Visibility Gate<br/>Safe / Intrusion Zone + FSM 4 cấp"]
        T2["Tầng 2: Học sâu chuỗi thời gian<br/>(FallBiLSTM + Attention, 30 frames × 44D)<br/>NORMAL / ADL / FALL (~500 KB, <1.5 ms)"]
        FUSION["Hợp nhất Cảm biến & Ghi Bằng chứng<br/>(Camera + Radar + Chế độ Ban Đêm LiDAR 0-Lux)<br/>Ring-Buffer MP4 6.5s + SQLite Event Log"]
        T1 --> T2 --> FUSION
    end

    subgraph CLOUD["Tầng 3: Xác minh Ngữ cảnh Cloud (Bất đồng bộ & Fail-Safe)"]
        VLM["Vision-Language Model<br/>(Gemini / OpenAI-Compatible API)<br/>Chỉ kích hoạt khi có sự kiện nghi ngã"]
    end

    subgraph UI["Giao diện Web & Ứng dụng Desktop"]
        WEB["Obsidian Spatial Web Console<br/>(HUD Trực tiếp + Đồ thị Telemetry + FSM)"]
        TWIN["Không gian 3D Digital Twin Offline<br/>(Three.js + Gợi ý ngưỡng + Point Cloud)"]
        MAC["Ứng dụng macOS Gốc<br/>(pywebview / WKWebView / .dmg)"]
    end

    subgraph RESCUE["Cứu hộ 2 chiều & Phản hồi tại chỗ"]
        BOT["Zalo Caregiver Bot & Telegram<br/>(Cảnh báo + Clip + OK / HUY / ANH / ALO)"]
        POD_OUT["Đầu ra Trạm Đặt Bàn<br/>(OLED + 3 LED + Buzzer + Loa 3W I2S TTS)"]
    end

    CAM --> T1
    LIDAR --> FUSION
    POD_IN <-->|"Wi-Fi HTTP / USB Serial"| FUSION
    FUSION -.->|"Clip 4.5s hoặc lưới 3×2 (Fail-Safe)"| VLM
    VLM -.->|"Kết luận + Tự hủy báo giả"| FUSION
    FUSION -->|"MJPEG + REST + WS /ws/pointcloud"| WEB
    FUSION --> TWIN
    WEB --- MAC
    FUSION <--> BOT
    FUSION --> POD_OUT
```

---

## Tính năng cốt lõi

### 1. Lõi AI phát hiện té ngã 3 tầng

- **Tầng 1 — Ước lượng tư thế & Sinh cơ học bất biến khoảng cách:**
  - **Dual Pose Engine** chuyển đổi trực tiếp giữa `YOLOv8n-pose` (theo dõi đa đối tượng theo ID, tối ưu MPS GPU / CPU) và `MediaPipe Pose` (tối ưu CPU đơn đối tượng), kèm bảng đo FPS & độ trễ thời gian thực.
  - **5 đặc trưng sinh cơ học** chuẩn hóa theo chiều cao tham chiếu cơ thể: vận tốc rơi hông ($V_{\text{hip}}$), vận tốc rơi đầu ($V_{\text{head}}$), góc nghiêng trục thân ($\theta_{\text{torso}}$), tỷ lệ khung bao ($W/H$) và tương quan hông–cổ chân.
  - Làm mượt bằng bộ lọc **EMA** kết hợp **Visibility Gate** chống nhiễu khi khớp bị che khuất.
  - Khoanh đa giác trực tiếp cho **Safe Zone** (giường/sofa để tránh báo giả khi nằm nghỉ) và **Intrusion ROI** (giám sát vùng cấm an ninh theo thời gian lưu trú).
  - **Máy trạng thái 4 cấp:** `SAFE` → `IMPACT_CHECK` (kiểm tra bất động 1.5s) → `WARNING_COUNTDOWN` (đếm ngược 10s kèm giọng hỏi thăm cho phép tự hủy) → `CRITICAL_ALARM` (khóa báo động đến khi người thân xác nhận cứu hộ).
- **Tầng 2 — Học sâu chuỗi thời gian (`FallBiLSTM + Attention`):**
  - Trích xuất vector **44 chiều/khung hình** (13 khớp giải phẫu chuẩn hóa theo tâm hông × 3 + 5 đặc trưng động học) đưa qua cửa sổ trượt **30 frames** (~1 giây).
  - Kiến trúc **Bi-LSTM 2 lớp + Temporal Attention Pooling** gọn nhẹ (~500 KB, suy luận cục bộ `<1.5 ms`), phân loại 3 lớp: `NORMAL`, `ADL`, `FALL`.
  - Tăng cường dữ liệu bằng *Horizontal Mirror Flip* và *Random Keypoint Dropout (15–30%)* để giữ độ ổn định khi nửa người dưới bị bàn ghế che khuất.
  - *Lưu ý học thuật:* Pipeline kiến trúc và tích hợp suy luận đã được kiểm chứng cục bộ; việc huấn luyện và đánh giá trên các bộ dữ liệu chuẩn công khai đang trong quá trình thực hiện.
- **Tầng 3 — Xác minh ngữ cảnh VLM (Bất đồng bộ & Fail-Safe):**
  - Đảm bảo quyền riêng tư: **không gửi video liên tục lên Cloud**. Chỉ kích hoạt bất đồng bộ khi Tầng 1–2 ghi nhận sự kiện nghi ngã.
  - Gửi clip MP4 nén (~4.5s) hoặc ảnh lưới **3×2 theo thứ tự thời gian** kèm số liệu sinh cơ học tới **Google Gemini** hoặc API chuẩn **OpenAI-compatible** để phân biệt té thật trên sàn cứng với sinh hoạt thường ngày.
  - **Fail-Safe 100%:** Khi mất mạng hoặc hết hạn mức API, hệ thống tự vận hành an toàn theo Tầng 1–2.

### 2. Không gian 3D Digital Twin, Hình học Camera & Chế độ Ban Đêm LiDAR 0-Lux

- **Mô phỏng phòng 3D offline (`Three.js`):** Nhập kích thước thực ($D \times R \times C$), kéo thả trực tiếp vị trí camera ($X, Y, Z$), chỉnh góc `pitch / yaw / FOV` hoặc chọn preset *Trên bàn* / *Góc tường cao*.
- **Gợi ý ngưỡng theo hình học camera (`POST /api/camera_geometry/suggest`):** Mô hình pinhole bậc 1 ước lượng góc quan sát (elevation) và đề xuất bộ ngưỡng sinh cơ học tương ứng; tự cảnh báo khi góc nhìn quá dốc (`>70°`) và chỉ áp dụng khi người dùng xác nhận.
- **Auto-Follow Digital PTZ:** Tự động phóng đại và căn giữa đối tượng cần theo dõi (*Center Stage*).
- **Tùy chọn iPhone 15 Pro LiDAR & Night Vision 0-Lux:** Truyền luồng point cloud 3D qua WebSocket (`/ws/pointcloud`) từ Record3D USB; hỗ trợ **Auto / Manual Night Mode** có hysteresis, hiển thị bóng hình người sạch nhiễu và phát hiện hình học thuần LiDAR ngay trong bóng tối hoàn toàn.

### 3. Phần cứng Desktop Pod

- **Vỏ hộp công thái học 3D:** Thiết kế CAD góc nghiêng 15°, xuất sẵn file `.STEP` / `.STL` kín nước để in FDM (đế không cần support, nắp phím 2 màu nổi bật).
- **Cấu hình linh kiện:** `ESP32 DevKit V1` (30 chân) + `OLED 0.96" I2C (SSD1306)` + cụm 3 LED (Xanh / Vàng / Đỏ) + còi `Buzzer` dự phòng + mạch I2S `MAX98357A` & loa `3W 4Ω` + Radar vi sóng 24 GHz `HLK-LD2410C` + 2 nút cơ lớn `Ø16mm` (**`TÔI ỔN`** & **`SOS / Reset`**) + tùy chọn `ESP32-CAM` (OV2640).
- **Bố trí linh hoạt:** Đặt trạm ở tủ đầu giường (`0.6–1.0 m`) trong tầm tay bấm nút và nghe loa; có thể tách mắt camera lên góc tường cao (`2.0–2.3 m`) để giảm góc khuất.
- **Đổi nhanh Wi-Fi không cần nạp lại code:** Cập nhật thông tin Wi-Fi/Hotspot ngay trên giao diện phần mềm qua USB (`POST /api/pod/wifi_provision`), lưu vĩnh viễn vào bộ nhớ Flash (`Preferences`) và hiển thị IP trực tiếp trên OLED.
- **Chiến lược Nhà vệ sinh (Privacy-by-Design):** **Tuyệt đối không lắp camera trong WC** để bảo vệ quyền riêng tư và tránh mờ ống kính do hơi nước; theo dõi gián tiếp vùng cửa bằng ngưỡng **WC Timeout**, hướng mở rộng tích hợp node Radar 60 GHz gắn trần độc lập và nút SOS tầm thấp (`30–50 cm`).

### 4. Cứu hộ 2 chiều & Bằng chứng sự cố

- **Ghi bằng chứng tự động (Ring-Buffer):** Tự động ghép **3.5s trước khi ngã + 3.0s sau khi ngã** thành video `.mp4` ~6.5 giây kèm ảnh chụp, lưu trong **SQLite** và hỗ trợ xuất **CSV**.
- **Zalo Caregiver Bot 2 chiều & Telegram:** Gửi cảnh báo tức thì kèm hình ảnh/video và trạng thái cảm biến Radar; người thân có thể nhắn lệnh điều khiển ngược về phòng:
  - `1` hoặc `OK` — Xác nhận đã nắm thông tin cứu hộ & tắt còi báo động.
  - `0` hoặc `HUY` — Hủy báo giả, đưa hệ thống về trạng thái `SAFE`.
  - `ANH` — Chụp nhanh ảnh phòng hiện tại kèm chỉ số Radar.
  - `ALO <lời nhắn>` — Chuyển văn bản thành giọng nói tiếng Việt và **phát trực tiếp qua loa 3W** tại phòng.

### 5. Giao diện Obsidian Spatial, Ứng dụng macOS & Kiểm thử tự động

- **Obsidian Spatial UI (Dark & Light Mode):** Bố cục lưới chấm kỹ thuật tích hợp đồ thị dao động tín hiệu (`15s / 60s / 5 phút`), bảng theo dõi đa đối tượng, widget benchmark AI và mô phỏng **ESP32 Digital Twin** trực quan (OLED, LED, còi, chân GPIO).
- **Đóng gói Desktop macOS gốc:** Ứng dụng Apple Silicon độc lập chạy trên `pywebview` (`WKWebView`), có splash screen và script đóng gói `.dmg` (`CODE/build_dmg.sh`).
- **Kiểm thử tự động:** 9 module `pytest` kiểm tra thuật toán phát hiện té ngã, pipeline Bi-LSTM, hình học camera, VLM verifier, LiDAR 3D / Night Mode, tích hợp Zalo/Pod, giao diện và tối ưu hiệu năng.

---

## Phần cứng Desktop Pod

Dưới đây là ảnh render CAD tổng thể và bản vẽ tháo rời của vỏ hộp **`SafeGuard Desktop Pod`** *(quá trình in 3D, hàn lắp thực tế và thử nghiệm hợp nhất cảm biến đang được triển khai)*.

<table>
  <tr>
    <td align="center" width="50%">
      <img src="./assets/enclosure_studio.png" alt="Ảnh render tổng thể SafeGuard Desktop Pod" width="100%" />
      <br />
      <sub><strong>Render ngoại quan Studio</strong> — Mặt nghiêng công thái học 15°, khe OLED, 3 đèn LED trạng thái, khung camera mặt trước và 2 phím bấm lớn <code>TÔI ỔN</code> / <code>SOS</code> Ø16mm.</sub>
    </td>
    <td align="center" width="50%">
      <img src="./assets/enclosure_exploded.png" alt="Ảnh render lắp ráp tháo rời SafeGuard Desktop Pod" width="100%" />
      <br />
      <sub><strong>Bản vẽ lắp ráp tháo rời (Exploded View)</strong> — Vỏ trên/dưới kín nước, gá lắp <code>ESP32 DevKit</code>, khoang loa <code>MAX98357A</code> + 3W và khoảng hở cho Radar 24 GHz.</sub>
    </td>
  </tr>
</table>

> [!TIP]
> **Ảnh giao diện & Video Demo sẽ được cập nhật sau:** Ảnh chụp màn hình **Obsidian Spatial Web Console**, **Không gian 3D Three.js**, **Chế độ Ban Đêm LiDAR 0-Lux** và video thực nghiệm các kịch bản té ngã sẽ được bổ sung trong các bản cập nhật tiếp theo.

---

## Công nghệ sử dụng

| Tầng hệ thống | Công nghệ & Thành phần chính |
| :--- | :--- |
| **AI & Deep Learning** | `PyTorch` (`FallBiLSTM + Temporal Attention`), `YOLOv8n-pose` (`Ultralytics`), `MediaPipe Pose`, Cloud VLM (`Gemini API` / `OpenAI-compatible`) |
| **Thị giác & Chiều sâu** | `OpenCV`, `NumPy`, đặc trưng sinh cơ học chuẩn hóa, bộ lọc `EMA`, `iPhone 15 Pro LiDAR` (`Record3D USB`), Night Vision thuần LiDAR 0-Lux |
| **3D & Mô phỏng** | `Three.js` (bundle offline), xấp xỉ hình học camera pinhole, luồng point cloud WebSocket thời gian thực |
| **Backend & API** | `Python 3.9+`, `FastAPI`, `Uvicorn`, `Pydantic`, `WebSockets`, luồng `MJPEG`, `SQLite` |
| **Frontend & Desktop** | HTML5 / CSS3 (*Obsidian Spatial Design System*), Vanilla ES Modules, đồ thị Canvas, `pywebview` (`WKWebView` macOS `.dmg`) |
| **Nhúng & IoT** | `ESP32 DevKit V1`, `ESP32-CAM (OV2640)`, Radar `HLK-LD2410C` 24 GHz, `MAX98357A` I2S + loa 3W, `SSD1306` OLED, `pyserial`, HTTP Wi-Fi, Flash `Preferences` |
| **Tích hợp Cứu hộ** | `Zalo Bot Platform` (2 chiều & phát thoại trực tiếp), `Telegram Bot API`, Vietnamese TTS |
| **CAD Cơ khí & Kiểm thử** | Python CAD tham số (`.STEP` / `.STL` kín nước / `.blend`), `pytest` (9 bộ test) |

---

## Chi tiết API & Cấu trúc dự kiến

<details>
<summary><strong>Các endpoint REST & WebSocket chính</strong></summary>

| Method | Endpoint | Chức năng |
| :---: | :--- | :--- |
| `GET` | `/api/health` | Kiểm tra trạng thái sẵn sàng của hệ thống |
| `GET` | `/api/telemetry` | Trả về KPI, chỉ số động học, cấp độ FSM, danh sách đối tượng, benchmark & trạng thái ESP32 |
| `GET / POST` | `/api/config` | Đọc / cập nhật ngưỡng sinh cơ học, phân vùng, góc camera, VLM, Zalo, Telegram & LiDAR |
| `POST` | `/api/camera_geometry/suggest` | Tính toán và gợi ý bộ ngưỡng theo hình học camera 3D |
| `POST` | `/api/action/{action_name}` | Bật/tắt giám sát, hủy báo giả, xác nhận cứu hộ hoặc kích hoạt SOS |
| `POST` | `/api/vlm/analyze` · `/api/vlm/test` | Gọi xác minh ngữ cảnh VLM hoặc kiểm tra kết nối API |
| `POST` | `/api/pod/speak` · `/api/pod/wifi_provision` | Phát giọng nói tiếng Việt hoặc nạp Wi-Fi nhanh xuống Desktop Pod |
| `POST` | `/api/zalo/test` · `/api/zalo/discover_chat` | Kiểm tra Zalo Caregiver Bot và tự bắt Chat ID người thân |
| `POST` | `/api/telegram_test` | Gửi thông báo kiểm thử Telegram Bot |
| `GET / DELETE` | `/api/events` · `/api/events/export.csv` | Truy vấn, xóa hoặc xuất CSV nhật ký sự kiện và bằng chứng SQLite |
| `GET` | `/api/video_feed` · `/api/frame.jpg` | Luồng video MJPEG trực tiếp và ảnh chụp nhanh JPEG |
| `GET` | `/api/lidar/devices` | Liệt kê thiết bị LiDAR khả dụng |
| `WS` | `/ws/pointcloud` | Luồng dữ liệu point cloud 3D LiDAR tới khung hình Three.js |

</details>

<details>
<summary><strong>Cấu trúc thư mục dự kiến (khi công bố mã nguồn)</strong></summary>

```text
.
├── assets/                          # Ảnh render & tài nguyên hiển thị công khai trên README
│   ├── enclosure_studio.png
│   └── enclosure_exploded.png
├── CODE/                            # Mã nguồn Full-Stack (sẽ đẩy lên ở các mốc tiếp theo)
│   ├── app.py / desktop_app.py      # Điểm vào Web server & ứng dụng macOS WKWebView
│   ├── server.py / config.py        # Máy chủ FastAPI REST/WS & quản lý cấu hình SystemConfig
│   ├── core/                        # Lõi AI & hình học (pose, tracker, FSM, BiLSTM, LiDAR, zone)
│   ├── services/                    # Ring-buffer, VLM, Zalo, Telegram, TTS, cầu nối ESP32
│   ├── training/                    # Kiến trúc FallBiLSTM & notebook huấn luyện Colab T4
│   ├── web/                         # Giao diện Obsidian Spatial & Three.js 3D Digital Twin
│   ├── hardware/                    # Firmware ESP32, ESP32-CAM, hướng dẫn nối dây & CAD/STL 3D
│   ├── tests/                       # 9 bộ kiểm thử tự động pytest
│   ├── build_dmg.sh                 # Script đóng gói ứng dụng macOS Apple Silicon (.dmg)
│   └── requirements.txt
├── Training/                        # Kết quả huấn luyện & báo cáo đánh giá mô hình (WIP)
├── README.md                        # Giới thiệu tiếng Anh (Bản chính)
└── README.vi.md                     # Giới thiệu tiếng Việt (Bản phụ)
```

</details>

---

## Lộ trình phát triển

| Giai đoạn | Hạng mục chính | Trạng thái | Sản phẩm đầu ra |
| :---: | :--- | :---: | :--- |
| **0** | **Nguyên mẫu Phần mềm & CAD** | 🟡 *Đã chạy cục bộ* | Dual Pose Engine, FSM 4 cấp, pipeline `FallBiLSTM`, VLM verifier, 3D Digital Twin, Zalo/Telegram bot, firmware ESP32, file CAD/STL vỏ hộp, 9 bộ `pytest` *(chờ push công khai)*. |
| **1** | **Huấn luyện `FallBiLSTM` đa bộ dữ liệu** | 🚧 *Đang thực hiện* | Huấn luyện bài bản trên **UR Fall**, **Le2i**, **CAUCAFall** và video tự quay thực tế (chia tập theo **video-level split** chống rò rỉ dữ liệu). |
| **2** | **Lắp ráp Phần cứng & Sensor Fusion** | 🚧 *Đang thực hiện* | In 3D và lắp ráp hoàn chỉnh `SafeGuard Desktop Pod`; tích hợp hợp nhất dữ liệu Camera + Radar 24 GHz vào máy trạng thái và khung 3D. |
| **3** | **Thực nghiệm & Ablation Study** | 📋 *Kế hoạch* | So sánh định lượng *Tầng 1* vs. *Tầng 1+2* vs. *Tầng 1+2+3* (Precision, Recall, F1, tỷ lệ báo giả FAR, độ trễ, thử nghiệm thiếu sáng & che khuất). |
| **4** | **Công bố mã nguồn & Bảo vệ đồ án** | 📋 *Kế hoạch* | Đẩy mã nguồn theo từng mốc, quay video demo thực tế, hoàn thiện quyển báo cáo và slide bảo vệ. |

---

## Hướng dẫn chạy nhanh

> [!IMPORTANT]
> **Chờ công bố mã nguồn:** Các câu lệnh dưới đây mô tả quy trình khởi chạy của bản nguyên mẫu cục bộ và sẽ sử dụng được ngay sau khi thư mục `CODE/` được đẩy lên repository.

```bash
# 1. Tải repository
git clone https://github.com/juakev1n/Multi-Stage-Computer-Vision-and-IoT-Integrated-Real-Time-Fall-Detection-and-Safety-Monitoring-System.git
cd Multi-Stage-Computer-Vision-and-IoT-Integrated-Real-Time-Fall-Detection-and-Safety-Monitoring-System/CODE

# 2. Tạo môi trường ảo và cài thư viện
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

# 3a. Chạy giao diện Web Console (mở http://localhost:8000)
python app.py

# 3b. Hoặc chạy ứng dụng Desktop macOS gốc (WKWebView)
python desktop_app.py

# 4. Chạy bộ kiểm thử tự động
pytest
```

Chi tiết sơ đồ đấu nối chân ESP32, thông số cắt lớp in 3D, cách nạp firmware và cài đặt Zalo Bot xem tại `CODE/hardware/WIRING_AND_FLASHING.md` (sẽ được phát hành kèm mã nguồn).

---

## Thông tin đồ án

| Hạng mục | Nội dung |
| :--- | :--- |
| **Tên đề tài** | Hệ thống Phát hiện Té ngã & Giám sát An toàn Thời gian thực Tích hợp Thị giác Máy tính Đa tầng và IoT (**SafeGuard AI**) |
| **Học phần** | Đồ án Chuyên ngành Nâng cao (*Advanced Major Project*) |
| **Sinh viên thực hiện** | Võ Văn Thành ([@juakev1n](https://github.com/juakev1n)) |
| **MSSV** | `42200264` |
| **Trường** | Ton Duc Thang University (Đại học Tôn Đức Thắng) |
| **Giảng viên hướng dẫn** | Huynh Thanh Thien, Ph.D. |
| **Kho lưu trữ** | [github.com/juakev1n/Multi-Stage-Computer-Vision-and-IoT-Integrated-Real-Time-Fall-Detection-and-Safety-Monitoring-System](https://github.com/juakev1n/Multi-Stage-Computer-Vision-and-IoT-Integrated-Real-Time-Fall-Detection-and-Safety-Monitoring-System) |

<div align="center">
  <sub>Thiết kế hướng tới độ tin cậy cao, bảo vệ quyền riêng tư và khả năng ứng dụng thực tiễn cho an toàn người cao tuổi.</sub>
</div>
