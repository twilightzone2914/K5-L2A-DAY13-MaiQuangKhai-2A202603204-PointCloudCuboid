# Báo cáo Day 13 — Mai Quang Khải, 2A202603204

## 1. Kết luận trước

- **Thông tin chung:** MSSV `2A202603204`, task `D13-2A202603204`, 10 frame được giao: `s01f31`, `s01f57`, `s02f02`, `s02f24`, `s03f04`, `s03f21`, `s04f30`, `s04f52`, `s05f07`, `s05f34`. Môi trường: Arch Linux, trình duyệt Brave và Chromium, CVAT phiên bản `2.81.1`. Làm bài độc lập.
- **Tổng quan kết quả:** Tổng cộng **107 cuboid** trên 10 frame (`s01f31=4`, `s01f57=7`, `s02f02=5`, `s02f24=6`, `s03f04=12`, `s03f21=22`, `s04f30=12`, `s04f52=10`, `s05f07=20`, `s05f34=9`). Frame có ít cuboid nhất là `s01f31` (4 cuboid) vì mật độ xe phía trước đông gây che khuất mạnh và tín hiệu LiDAR ở xa rất yếu, chỉ phát hiện rõ 3 xe gần nhất và 1 xe phía sau ở \~44,7 m. Phiếu tự kiểm `selfcheck` gắn cờ **16/107 cuboid** (chủ yếu là cờ `width` của Car hơi vượt ngưỡng 2,30 m của bộ lọc và 2 cờ khoảng hở mặt đường ở xe xa/bị che). Phần tin nhất là nhận diện hướng đầu xe (`yaw_deg`) và phân loại class ở tầm gần (`≤ 20 m`); phần còn yếu nhất là ước lượng kích thước chiều rộng và độ cao đáy hộp với các vật ở xa `30–50 m` có ít điểm.
- **Cách dùng CVAT 3D:**
    1. Đổi góc nhìn: kéo chuột trái để xoay khung 3D (xoay thẳng từ trên xuống để quét 360°), kéo chuột phải để dời, cuộn con lăn để phóng to/thu nhỏ, nháy đúp chỗ trống để về góc mặc định.
    2. Vẽ và chỉnh cuboid: chọn nhãn → bấm **Shape** → nháy đúp lên cụm điểm để đặt hộp; chọn hộp để căn tâm, dài, rộng, yaw ở khung **Top**, và chỉ kéo lên/xuống chỉnh đáy và chiều cao ở **Side**, **Front** (không xoay ở Side/Front).
    3. Kiểm tra hướng và đối chiếu ảnh: bật **Appearance → Cuboid orientation** để căn vạch đỏ ngắn (`+X` của hộp) chỉ về đầu xe, bấm Save (`Ctrl+S`), rồi chạy `python scripts/lab.py preview` để kiểm tra cuboid chiếu lên 7 ảnh camera.

## 2. Đọc frame (Bước 2)

Hai frame đọc kỹ: `s01f31` và `s01f57`. Ảnh: `t1-s01f31-3d.png`, `t1-s01f31-top.png`, `t1-s01f57-3d.png`, `t1-s01f57-top.png` (ảnh nhìn từ trên xuống có đánh dấu phía trước `-y`, `+x`, `+y`).

| Frame | Phía trước xe ở cạnh nào của ảnh nhìn từ trên xuống; `+x`, `+y` chỉ về đâu | Mặt đường (phẳng/dốc; thấp hơn LiDAR \~ m) | Vật xa nhất đọc được (\~ m) | Loại vật thấy | Vật phía sau / hai bên | Cụm chưa đọc được |
| --- | --- | --- | --- | --- | --- | --- |
| `s01f31` | Phía trước (`-y`) ở cạnh trên; `+x` (trái xe) chỉ sang trái; `+y` (sau xe) chỉ xuống dưới | Phẳng; thấp hơn LiDAR khoảng `1,7 m` (`z ≈ -1,7 m`) | Khoảng `45 m` (`s01f31 #4` ở `44,66 m`) | Car (xe con cùng chiều) | Có xe con bên trái phía trước (`#1`), phía sau bên phải (`#2`, `8,90 m`), phía sau bên trái (`#3`, `17,14 m`) và 1 xe xa phía sau (`#4`, `44,66 m`, kiểm qua `cam09`) | Cụm xe ở xa phía trước bị các xe gần che khuất nên điểm LiDAR quá thưa, không tách được từng xe riêng lẻ |
| `s01f57` | Phía trước (`-y`) ở cạnh trên; `+x` (trái xe) chỉ sang trái; `+y` (sau xe) chỉ xuống dưới | Phẳng; thấp hơn LiDAR khoảng `1,7 m` (`z ≈ -1,7 m`) | Khoảng `32 m` (`s01f57 #7` ở `32,43 m`) | Car (xe con cùng chiều) | Có xe con sát bên trái (`#1`, `3,41 m`), phía sau thẳng (`#2`, `7,14 m`) và phía sau bên trái ở xa (`#7`, `32,43 m`, kiểm qua `cam05`/`cam09`) | Cụm điểm thưa của các xe phía trước bị xe đi ngay trước đầu che khuất (chỉ thấy qua camera, LiDAR không đủ điểm để tách hộp) và cụm điểm thưa ở vùng `s01f57 #7` xa phía sau |

- **3 điều chỉ camera cho biết** (từ `s01f31` và `s01f57`):
    1. Thấy được cả đoàn xe đông phía trước bị che khuất một phần mà tia LiDAR bị xe gần chắn không tới được.
    2. Phân biệt rõ đầu xe / đuôi xe, đèn phanh, màu sơn và loại thân xe (sedan, SUV hay bán tải).
    3. Nhận biết vạch kẻ làn đường và ngữ cảnh giao thông (ùn tắc, đang dừng hay di chuyển).
- **3 điều chỉ LiDAR cho biết** (từ `s01f31` và `s01f57`):
    1. Khoảng cách chính xác theo mét từ tâm LiDAR đến từng xe (ví dụ `3,41 m`, `8,90 m`, `44,66 m`).
    2. Kích thước hình học 3D thực tế (`length`, `width`, `height`) và độ cao mặt đường (`z ≈ -1,7 m`) tính bằng mét.
    3. Tầm bao phủ 360° liên tục quanh xe (phát hiện cả vật nằm ở góc mù giữa các camera).

Tám frame lướt:

| Frame | Phía trước ở cạnh nào của ảnh nhìn từ trên xuống | Điều lạ (nếu có) |
| --- | --- | --- |
| `s02f02` | Cạnh trên (`-y` lên trên, `+x` sang trái, `+y` xuống dưới) | Không có |
| `s02f24` | Cạnh trên (`-y` lên trên, `+x` sang trái, `+y` xuống dưới) | Không có |
| `s03f04` | Cạnh trên (`-y` lên trên, `+x` sang trái, `+y` xuống dưới) | Không có |
| `s03f21` | Cạnh trên (`-y` lên trên, `+x` sang trái, `+y` xuống dưới) | Không có |
| `s04f30` | Cạnh trên (`-y` lên trên, `+x` sang trái, `+y` xuống dưới) | Không có |
| `s04f52` | Cạnh trên (`-y` lên trên, `+x` sang trái, `+y` xuống dưới) | Không có |
| `s05f07` | Cạnh trên (`-y` lên trên, `+x` sang trái, `+y` xuống dưới) | Không có |
| `s05f34` | Cạnh trên (`-y` lên trên, `+x` sang trái, `+y` xuống dưới) | có |

## 3. Ba cuboid có hướng dẫn (Bước 3)

Ảnh: `t2-a-car.png`, `t2-b-bus-truck.png`, `t2-c-ped-cyclist.png`.

| Vật | Frame, idx | Class | Mũi tên yaw đúng hướng? | Đáy chạm đường? | Đã kiểm Top/Side/Front + ảnh? | Kích thước trong bảng 4.3? |
| --- | --- | --- | --- | --- | --- | --- |
| (a) xe con gần | `s01f57`, `#3` | `Car` | Đúng (`yaw_deg = 270,0°`, cùng chiều phía trước) | Chạm đường (`z_bottom = -1,765 m`, `ground_gap_m = 0,10 m`) | Đã kiểm đủ Top/Side/Front và `preview` | `5,114 × 1,854 × 1,527 m` — nằm trong khoảng SUV/sedan bảng 4.3 (`length` hơi nhỉnh hơn trần Sedan `5,0 m` nhưng trong khoảng SUV `4,4–5,3 m`) |
| (b) xe buýt hoặc xe tải | `s02f02`, `#1` | `Bus` | Đúng (`yaw_deg = 271,0°`, cùng chiều phía trước) | Chạm đường (`z_bottom = -1,574 m`, `ground_gap_m = 0,27 m`) | Đã kiểm đủ Top/Side/Front và `preview` | `12,839 × 2,987 × 3,096 m` — chiều cao trong khoảng `3,0–3,5 m`, chiều dài và rộng hơi nhỉnh hơn bảng 4.3 (`10,0–12,5 m`, `2,5–2,6 m`) do bao phần gương/nhiễu mép ở cự ly rất gần (`3,32 m`) |
| (c) người đi bộ hoặc xe hai bánh | `s05f07`, `#1` | `Cyclist` | Đúng (`yaw_deg = 276,9°`, cùng chiều phía trước) | Chạm đường (`z_bottom = -1,692 m`, `ground_gap_m = 0,06 m`) | Đã kiểm đủ Top/Side/Front và `preview` | `2,293 × 0,780 × 1,561 m` — nằm trọn trong khoảng xe máy có người bảng 4.3 (`1,8–2,3 × 0,70–0,95 × 1,40–1,80 m`) |

- **Vòng hiệu chuẩn và vật bỏ qua:** Làm bài độc lập nên tập trung tự hiệu chuẩn theo bảng 4.3, hệ trục VF (`-y` là phía trước, `yaw ≈ 270°` cùng chiều) và kiểm chéo bằng `preview` + `selfcheck`. Các vật bỏ qua vì không đủ cơ sở: trong `s01f31` và `s01f57`, các xe ở phía trước nằm sau lớp xe gần bị che khuất gần như hoàn toàn trên LiDAR (chỉ thấy qua camera, không đạt ngưỡng 15–20% thể tích trên point cloud → bỏ qua, ghi `LOW_VISIBILITY`).

## 4. Bốn hiện tượng chất lượng (Bước 4)

| Hiện tượng | Frame / tên ảnh / nguồn | Nguyên nhân (giả thuyết) | Thấy gì trên point cloud | Hệ quả khi gán (theo guideline) |
| --- | --- | --- | --- | --- |
| 1. Bóng che | `s02f24` (`#2`) / `t4-1-bong-che.png` / frame của tôi | Giả thuyết: thân xe đi trước hoặc vật cản chắn chùm tia laser chiếu về phía sau nó | Phía sau cụm điểm xe xuất hiện vùng trống/thiếu điểm rõ rệt (phần bị che không có điểm phản xạ), trong khi khu vực không bị chắn vẫn dày điểm | Vùng trống là khu vực chưa quan sát được (không phải đường trống); với vật bị che một phần thì bật thuộc tính `occluded` (phím `Q`) và kéo cuboid bao trọn phần thân suy luận được |
| 2. Thưa ở xa | `s05f34` (`#2`) / `t4-2-thua-o-xa.png` / frame của tôi | Giả thuyết: tia LiDAR 40 tia phân kỳ theo góc nên ở khoảng cách xa (`56,50 m`), mật độ tia trúng thân xe giảm mạnh | Xe `s05f34 #2` ở `56,50 m` chỉ còn `80` điểm rời rạc, khó thấy rõ biên cạnh sắc nét như xe ở tầm gần | Chỉ vẽ khi quan sát được khoảng `15–20%` thể tích hoặc đủ cơ sở đối chiếu camera + bảng 4.3 (lưu ý vật ngoài `50 m` không nằm trong phạm vi chấm điểm); nếu quá thưa không đủ cơ sở thì bỏ qua và ghi `LOW_VISIBILITY` |
| 3. Phản xạ thấp / ít điểm bất thường | `s01f31` (`#2`) / `t4-3-phan-xa-thap.png` / frame của tôi | Giả thuyết: bề mặt sơn tối màu / kính xe hấp thụ hoặc phản xạ gương tia laser (góc tới xiên) làm cường độ phản xạ yếu hơn bình thường | Trên bề mặt thân/kính của xe `s01f31 #2` (`8,90 m`) các điểm phản xạ có cường độ thấp (tối màu) và có khoảng trống điểm ở vùng kính dù ở cự ly gần | Ghi nguyên nhân là giả thuyết (không khẳng định); đối chiếu ảnh camera và bảng 4.3 để bao trọn thân xe, không thu nhỏ cuboid chỉ theo các điểm sáng |
| 4. Điểm lạ | `s02f35` / `t4-4-diem-la.png` / task chung `D13-HC485087` | Giả thuyết: phản xạ đa đường (multipath) từ mặt đường/bề mặt bóng hoặc nhiễu cảm biến làm LiDAR tính sai thời gian bay của tia | Xuất hiện cụm khoảng 46 điểm nằm phía sau bên trái (\~`29 m`) ở độ cao `z ≈ -13,5 m`, tức thấp hơn mặt đường quanh đó khoảng `11 m` | Đây là nhiễu hình học chắc chắn: **không gán thành vật**, bỏ qua hoàn toàn |

## 5. Số từ cuboid của tôi (Bước 5)

Lấy từ `submission/D13-2A202603204-bangA.csv` và cột `points_in` của `submission/D13-2A202603204-tukiem.csv`. Mặt đường quanh `z ≈ -1,7 m` (lệch quá `0,3 m` là dấu hiệu lơ lửng hoặc chìm).

| Cuboid (frame, idx, class) | `z` (m) | `h` (m) | `z_bottom = z − h/2` (m) | `dist_m` (m) | `r = √(x²+y²+z²)` (m) | `yaw_deg` (°) | Nhận xét (lơ lửng / chìm / chạm đường) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| `s01f57`, `#1`, `Car` | `-0,910 m` | `1,562 m` | `-1,692 m` | `3,41 m` | `3,53 m` | `268,1°` | Chạm đường (`z_bottom` gần `-1,7 m`, `ground_gap_m = 0,12 m`) |
| `s04f30`, `#10`, `Car` | `-0,897 m` | `1,445 m` | `-1,620 m` | `8,10 m` | `8,15 m` | `270,3°` | Chạm đường (`z_bottom` lệch `0,08 m` so với `-1,7 m`, `ground_gap_m = 0,09 m`) |
| `s05f07`, `#18`, `Car` | `-1,322 m` | `1,439 m` | `-2,042 m` | `39,82 m` | `39,84 m` | `89,0°` | Hơi thấp hơn `-1,7 m` (`-2,042 m`) do độ dốc/mặt đường ở xa `~40 m`, nhưng so với mặt đường cục bộ quanh hộp (`ground_gap_m = 0,17 m`) vẫn chạm đường, không chìm |

- **(a) Cuboid gần nhất và xa nhất:**
    - **Gần nhất:** `s02f02 #1` (`Bus`) — `dist_m = 3,32 m`, khoảng cách 3D `r = 3,32 m` (`x = 3,322 m`, `y = 0,059 m`, `z = -0,025 m`).
    - **Xa nhất:** `s05f34 #2` (`Car`) — `dist_m = 56,50 m`, khoảng cách 3D `r = 56,50 m` (`x = -3,919 m`, `y = -56,359 m`, `z = -0,924 m`; nằm trong bin `>=50 m`, không tính vào điểm).
- **(b) So kích thước với bảng 4.3:**
    - **Xe hai bánh có người (`s05f07 #1`,** **`Cyclist`):** `l = 2,293 m`, `w = 0,780 m`, `h = 1,561 m` — cả 3 chiều đều nằm gọn trong khoảng xe máy có người của bảng 4.3 (`l: 1,8–2,3 m`, `w: 0,70–0,95 m`, `h: 1,40–1,80 m`).
    - **Xe con (`s01f57 #1`,** **`Car`):** `l = 4,642 m`, `w = 1,929 m`, `h = 1,562 m` — chiều dài và chiều cao nằm trong khoảng Sedan (`3,8–5,0 m`, `1,40–1,60 m`), chiều rộng `1,929 m` hơi vượt ngưỡng trên của Sedan (`1,90 m`) khoảng `0,03 m` (nhưng nằm trong khoảng SUV `1,80–2,10 m`) do bao cả hai gương chiếu hậu bên hông.
- **(c) Góc** **`yaw_deg`** **xe cùng chiều và ngược chiều:**
    - Xe cùng chiều phía trước (`s04f30 #10`, `Car`): `yaw_deg = 270,3°` — rất sát `270°`.
    - Xe đi ngược chiều (`s02f24 #1`, `Car`): `yaw_deg = 87,2°` — rất sát `90°`.

**Mật độ điểm theo khoảng cách** (4 cuboid cùng class `Car` trong `s05f07` ở các `dist_m` khác nhau):

| Cuboid (frame, idx, class) | `dist_m` (m) | Số điểm (`points_in`) |
| --- | ---: | ---: |
| `s05f07`, `#4`, `Car` | `4,87 m` | `4945` |
| `s05f07`, `#5`, `Car` | `14,97 m` | `863` |
| `s05f07`, `#8`, `Car` | `26,84 m` | `129` |
| `s05f07`, `#18`, `Car` | `39,82 m` | `85` |

- **Quy luật mật độ:** Khi khoảng cách tăng gấp `~3 lần` (từ `4,87 m` lên `14,97 m`), số điểm giảm còn khoảng `1/6` (`4945` → `863`); khi xa gấp `~8 lần` (`39,82 m`), số điểm chỉ còn khoảng `1/58` (`85` điểm). Xu hướng giảm mạnh theo khoảng cách (gần quy luật nghịch đảo bình phương do góc mở tia laser) này khớp sát đường cong bài giảng (trung vị xe con: `1968` điểm ở `0–10 m`, `718` ở `10–20 m`, `214` ở `20–30 m`, `72` ở `30–40 m`, `19` ở `60–80 m`).
- **Tự kiểm và sửa cuboid sau** **`preview`** **/** **`selfcheck`:**
    - **Đã sửa 3 cuboid** và lưu, chạy lại `sync`:
        1. `s05f07 #20` (`Car`): nâng đáy hộp (`z_bottom` từ `-1,991 m` lên `-1,809 m`, `height` từ `1,861 m` xuống `1,679 m`), hết hẳn cờ chìm mặt đường (`ground_gap_m` từ `-0,37 m` về `-0,19 m`).
        2. `s05f07 #14` (`Car`): thu gọn kích thước sát cụm điểm hơn (`l×w×h` từ `5,208×2,210×1,769 m` xuống `4,315×1,845×1,519 m`) và nâng đáy (`z_bottom` từ `-1,629 m` lên `-1,402 m`, cải thiện `ground_gap_m` từ `-1,12 m` lên `-0,89 m`).
        3. `s05f07 #18` (`Car`): tinh chỉnh chiều cao và đáy (`height` từ `1,553 m` xuống `1,439 m`, `z_bottom` từ `-2,118 m` lên `-2,042 m`).
    - **Cảnh báo giữ nguyên (16/107 cuboid):** 14 cờ thuộc dạng `width` của `Car` nằm trong `2,32–2,49 m` (hơi vượt ngưỡng `2,30 m` của `selfcheck`) và `s03f21 #14` (`Pedestrian`, `length = 1,38 m` vượt nhẹ `1,30 m`), `s05f07 #11` (`Truck`, `width = 3,35 m` vượt nhẹ `3,20 m`) — giữ nguyên vì hộp đang bao sát các điểm phản xạ thực tế (gương/mép/đồ mang theo) trên point cloud. Hai cờ `ground_gap_m` ở `s05f07 #14` (`-0,89 m`) và `s05f34 #7` (`0,49 m`) giữ nguyên vì mặt đường xung quanh có ít điểm/chênh cao cục bộ ở cự ly xa.
- **Đổi kiểm:** Làm bài độc lập (không có bạn ngồi cạnh để đổi kiểm); tự đối chiếu lại các con số trong mục 5 trực tiếp với `submission/D13-2A202603204-bangA.csv` và `submission/D13-2A202603204-tukiem.csv`, mọi số liệu đều khớp.

## 6. Ý nghĩa của nhãn, cách dùng AI và điều còn chưa chắc

- **(a) Từ phía mô hình học trên nhãn này:**
    - Nhãn 3D phải đo bằng **mét** trong hệ tọa độ thực thay vì pixel vì mô hình nhận thức 3D (3D object detection) và hệ thống lập kế hoạch/phanh của xe tự lái cần biết chính xác khoảng cách vật lý, kích thước thực và hướng chuyển động để tính quỹ đạo tránh va chạm — những đại lượng mà tọa độ pixel 2D bị méo theo phối cảnh không thể cung cấp trực tiếp.
    - Vật thưa điểm cần **quy tắc riêng** (ngưỡng 15–20% thể tích, không đoán khi thiếu cơ sở) vì nếu người gán nhãn đoán bừa vị trí/kích thước của những cụm chỉ có vài điểm nhiễu, mô hình sẽ học phải nhãn sai (label noise), dẫn đến tăng báo động giả (false positive) hoặc lệch hộp 3D có hệ thống ở tầm xa.
- **(b) Cách dùng AI:**
    - Công cụ: Antigravity (trợ lý lập trình AI).
    - Câu hỏi chính: cách thiết lập môi trường `.venv` Python 3.12 và lệnh shell `fish`, giải thích hệ tọa độ VF / hướng 7 camera / bảng kích thước 4.3, cài công cụ hiển thị tăng tương phản điểm 3D cục bộ cho CVAT, và rà soát cấu trúc báo cáo theo rubric.
    - Cách sử dụng: dùng để cài đặt môi trường, tra nhanh quy tắc guideline và kiểm tra lại cấu trúc báo cáo; không đưa dữ liệu VF, ảnh camera hay ảnh chụp màn hình lên AI, toàn bộ việc đọc cảnh và vẽ 107 cuboid trong CVAT do tôi tự thực hiện.
- **(c) Điều còn chưa chắc:**
    - Có 5 cuboid có `dist_m > 50 m` (`s03f21 #3`, `s03f21 #12`, `s04f52 #10`, `s05f07 #19`, `s05f34 #2`) nằm sát ngoài ranh giới `50 m` (không được chấm theo rubric).
    - Một số xe con ở xa `30–50 m` và `s05f34 #7` (`ground_gap_m = 0,49 m`), `s05f07 #14` (`ground_gap_m = -0,89 m`) còn có thể chênh nhẹ về chiều rộng và độ cao đáy hộp do điểm LiDAR ở xa thưa.
