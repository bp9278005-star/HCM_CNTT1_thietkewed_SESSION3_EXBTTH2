# BÀI LÀM THIẾT KẾ TRẢI NGHIỆM ĐẶT VÉ XEM PHIM MOBILE

> **Lưu ý triển khai trên FigJam:** Tài liệu này cung cấp đầy đủ phân tích, cấu trúc User Flow, bản đặc tả đo đạc & bố cục cho 3 màn hình + 2 biến thể (khung `375px`, thang xám, không code), ghi chú Heuristic, bộ Prompt C.R.A.F.T, đếm ký tự, đối soát tính tiền 2 kịch bản và hướng dẫn dựng nhanh lên FigJam theo đúng 5 khu vực yêu cầu.

---

## KHU VỰC 1: PHÂN TÍCH VÀ USER FLOW

### 1.1. Danh sách các điểm rẽ nhánh & Mã nhánh (`R1` – `R4`)

| Mã nhánh | Câu hỏi rẽ nhánh (Hình thoi) | Các lối ra có thể xảy ra |
| :--- | :--- | :--- |
| **R1** | **Phim có gắn nhãn T18 không?** | • **Có (T18):** Yêu cầu tích chọn hộp kiểm xác nhận đủ 18 tuổi; nếu chưa tích thì **khóa nút Tiếp tục** (chờ người dùng tích hoặc quay lại đổi suất). Đã tích thì mở khóa nút Tiếp tục.<br>• **Không:** Đi thẳng tới bước chọn ghế / xác nhận tiếp tục. |
| **R2** | **Ghế đã chọn còn trống khi bấm Tiếp tục không?** | • **Còn trống:** Giữ nguyên danh sách ghế đã chọn và chuyển sang màn **Tóm tắt đơn**.<br>• **Đã bán (xung đột):** Quay về màn **Chọn ghế**, đánh dấu ghế bị bán xung đột, giữ nguyên các ghế còn lại còn trống, hiển thị lý do và lối ra (chọn lại ghế khác hoặc bỏ ghế xung đột). |
| **R3** | **Tổng số ghế chọn có vượt quá 4 ghế không?** | • **Không vượt ($\le 4$ ghế):** Thêm/bỏ ghế bình thường, cập nhật thanh đếm ghế và tổng tạm tính.<br>• **Vượt quá (> 4 ghế / chọn ghế thứ 5):** Không thêm ghế thứ 5, hiển thị thông báo giới hạn tối đa 4 ghế/đơn và lối ra (giữ nguyên $\le 4$ ghế hiện tại hoặc bỏ bớt ghế để đổi ghế khác). |
| **R4** | **Suất chiếu là ngày thường (T2–T6) và khách là HSSV không?** | • **Có (Ngày thường T2–T6 + HSSV):** Áp dụng giảm **20%** trên giá vé cơ bản ngày thường ($90.000\text{đ} \times 0,8 = 72.000\text{đ}$/ghế thường; ghế VIP cộng thêm $+15.000\text{đ}$).<br>• **Không (Cuối tuần T7–CN hoặc không phải HSSV):** Không giảm giá HSSV; tính theo giá cơ bản ngày thường ($90.000\text{đ}$) hoặc cuối tuần ($110.000\text{đ}$), cộng thêm $+15.000\text{đ}$ nếu là ghế VIP. |

---

### 1.2. User Flow (Chỉ dùng 4 ký hiệu: `Oval`, `Hình chữ nhật`, `Hình thoi`, `Mũi tên` — Hướng từ trên xuống dưới)

Quy ước ký hiệu khi vẽ trên FigJam:
- **[Oval]**: Điểm bắt đầu / Điểm kết thúc.
- **[Hình chữ nhật]**: Hành động / Trạng thái màn hình.
- **[Hình thoi + Mã R1..R4]**: Điểm quyết định / Rẽ nhánh.
- **[Mũi tên]**: Hướng luồng đi & lối ra của mọi nhánh (kể cả nhánh lỗi).

```text
                        (Oval) Bắt đầu đặt vé
                                |
                                v
               [Hình chữ nhật] Màn 1: Chọn suất chiếu
                                |
                                v
                 <Hình thoi R1> Phim nhãn T18?
                 /                       \
          [Không]                         [Có]
               |                           |
               |                           v
               |        [Hình chữ nhật] Hiển thị hộp kiểm T18
               |         & khóa nút Tiếp tục (chờ tích chọn)
               |                           |
               |                 (Đã tích hộp kiểm?)
               |                    /            \
               |             [Chưa tích]      [Đã tích]
               |                  |                |
               |                  +--> (Lối ra: giữ khóa nút /
               |                        Quay lại chọn suất)
               |                                   |
               +-----------------+-----------------+
                                 |
                                 v
                  [Hình chữ nhật] Màn 2: Chọn ghế
         (Chạm ô ghế 48x48px; có nút Quay lại giữ lựa chọn)
                                 |
                                 v
               <Hình thoi R3> Số ghế chọn vượt 4?
               /                                   \
       [Không (1-4 ghế)]                   [Có (Ghế thứ 5)]
               |                                   |
               v                                   v
[Hình chữ nhật] Thêm/bỏ ghế,          [Hình chữ nhật] Không thêm ghế,
cập nhật số ghế & tạm tính            hiện thông báo giới hạn 4 ghế
               |                        & lối ra (Đóng / Bỏ ghế cũ)
               |                                   |
               +-----------------+-----------------+
                                 |
                                 v
          [Hình chữ nhật] Bấm nút "Tiếp tục" (đáy màn hình)
                                 |
                                 v
            <Hình thoi R2> Mọi ghế chọn còn trống?
            /                                         \
    [Có (Tất cả trống)]                    [Không (Có ghế vừa bị đặt)]
            |                                           |
            v                                           v
 [Hình chữ nhật] Màn 3:             [Hình chữ nhật] Quay về Màn 2,
    Tóm tắt đơn                     đánh dấu ghế đã bán, giữ ghế khác,
            |                         hiện lý do & lối ra (Chọn lại)
            v                                           |
<Hình thoi R4> Ngày thường                            +---> (Quay lại bước chọn/
  (T2-T6) & khách HSSV?                                      xác nhận ghế trên Màn 2)
  /                   \
[Có]                 [Không]
  |                     |
  v                     v
[Hình chữ nhật]     [Hình chữ nhật]
Tính giảm 20%      Tính giá chuẩn
giá cơ bản T2-T6    (T2-T6 / T7-CN)
& cộng VIP nếu có   & cộng VIP nếu có
  |                     |
  +----------+----------+
             |
             v
[Hình chữ nhật] Hiển thị tổng tiền
& nút chuyển sang Thanh toán
             |
             v
    (Oval) Sang Thanh toán
```

> **Kiểm tra tính đầy đủ của lối ra lỗi:**
> - **Lỗi T18 (`R1` chưa tích):** Khóa nút Tiếp tục, giữ nguyên trạng thái hoặc cho phép bấm **Quay lại** chọn suất chiếu khác.
> - **Lỗi vượt 4 ghế (`R3` chọn ghế thứ 5):** Không thêm ghế thứ 5, giữ nguyên danh sách $\le 4$ ghế đã chọn và có lối ra đóng thông báo / điều chỉnh ghế.
> - **Lỗi ghế vừa bị đặt (`R2` ghế đã bán):** Quay về sơ đồ ghế, đánh dấu rõ ghế bị bán, giữ nguyên các ghế còn trống đã chọn, báo lý do và cho lối ra chọn lại ghế khác trước khi bấm Tiếp tục lại.
> - **Quay lại giữa các màn:** Mọi màn đều có nút **Quay lại** giữ nguyên lựa chọn đã có (không mất số vé, loại vé, suất chiếu).

---

## KHU VỰC 2: WIREFRAME MOBILE (3 MÀN HÌNH + 2 BIẾN THỂ)

### 2.1. Thông số chuẩn bắt buộc cần ghi chú trực tiếp trên FigJam (Thang xám)

- **Khung màn hình (Frame):** Rộng `375px` × Cao `812px` (hoặc chiều cao phù hợp nội dung, giữ bề rộng chuẩn `375px`).
- **Lưới 4 cột (4-Column Grid):**
  - Lề trái/phải (`Margin`): `16px` mỗi bên.
  - Khoảng cách cột (`Gutter`): `16px`.
  - Vùng nội dung (`Content Width`): $375 - 16 \times 2 = 343\text{px}$.
  - Độ rộng mỗi cột: $(343 - 16 \times 3) / 4 = 73,75\text{px}$ (kẻ bằng các dải hình chữ nhật mờ / đường dóng trên FigJam).
- **Quy tắc 8pt & Vùng chạm tối thiểu 48dp/px:**
  - Mọi nút bấm, hộp kiểm/ô chạm, thẻ tương tác, ô ghế đều đạt tối thiểu `48px` × `48px`.
  - Nút hành động chính cố định ở đáy màn hình: rộng `343px`, cao `48px`, cách lề trái/phải `16px`.
  - Màn Chọn ghế: mỗi hàng `6` ghế, ô ghế `48px` × `48px`, khoảng cách giữa các ô (`gap`) `8px` $\rightarrow$ tổng bề rộng hàng ghế $= 6 \times 48 + 5 \times 8 = 288 + 40 = 328\text{px}$ (nằm gọn trong `343px`, canh giữa hoặc canh trái trong vùng nội dung `343px`).
- **Cỡ chữ (Typography):**
  - `H1`: `24px` (Chữ chính `#212121`)
  - `H2`: `20px` (Chữ chính `#212121`)
  - `Body`: `16px` (Chữ chính `#212121` / Chữ phụ `#595959`)
  - `Caption`: `12px` (Chữ phụ `#595959` hoặc `#212121`)
- **Bảng màu thang xám (Grayscale only):**
  - Nền chính: `#FFFFFF`
  - Chữ chính: `#212121`
  - Chữ phụ: `#595959`
  - Viền nút, ô chạm, ô ghế: `#757575`
  - Mảng nền phụ / thẻ / trạng thái xám: dùng các sắc xám trung tính nhạt/đậm như `#F5F5F5`, `#E0E0E0`, `#BDBDBD`, `#757575`, `#212121` (luôn ghi mã hex cạnh mỗi mảng màu trên FigJam).

---

### 2.2. Đặc tả chi tiết 3 màn hình chính (Khung `375px`)

#### Màn hình (1): Chọn suất chiếu
- **Header (cao `56px`):**
  - Nút **Quay lại** (`48px` × `48px`, viền `#757575`, chữ `16px` `#212121`) ở góc trái.
  - Tiêu đề trang (`H1`, `24px`, `#212121`): `Chọn suất chiếu`.
- **Thông tin phim & Nhãn độ tuổi (`R1`):**
  - Tên phim (`H2`, `20px`, `#212121`), nhãn phân loại (`Caption`, `12px`, viền `#757575` hoặc nền `#E0E0E0`, chữ `#212121`): ví dụ `T18 - Cấm khán giả dưới 18 tuổi`.
- **Danh sách 3 thẻ suất chiếu (mỗi thẻ cao tối thiểu `64px`, rộng `343px`, khoảng cách `16px`):**
  - Thẻ 1: `Thứ Sáu • 19:30` | `90.000đ` (`Body` `16px`, `#212121`; ghi chú phụ `Caption` `12px`, `#595959`).
  - Thẻ 2: `Chủ Nhật • 09:00` | `110.000đ` (`Body` `16px`, `#212121`).
  - Thẻ 3: `Thứ Tư • 14:15` | `90.000đ` (`Body` `16px`, `#212121`).
  - Vùng chạm toàn thẻ $\ge 48\text{px}$ cao, viền `#757575` (khi chọn đổi sang viền đậm `#212121` và nền `#F5F5F5`).
- **Hộp kiểm xác nhận T18 (gắn nhãn mã `[R1]`):**
  - Ô chạm hộp kiểm kích thước `48px` × `48px` (viền `#757575`), nhãn bên cạnh (`Body` `16px`, `#212121`): `Tôi xác nhận đủ 18 tuổi cho suất T18.`
- **Thanh hành động cố định đáy màn hình:**
  - Nút chính rộng `343px`, cao `48px`, cách đáy `16px`, lề trái/phải `16px`: nhãn `Tiếp tục chọn ghế`.
  - Khi chưa tích hộp kiểm T18: nút ở trạng thái **khóa** (nền `#E0E0E0`, viền `#757575`, chữ `#595959` — gắn ghi chú **Heuristic #5**).

#### Màn hình (2): Chọn ghế (Trạng thái chuẩn)
- **Header (cao `56px`):**
  - Nút **Quay lại** (`48px` × `48px`, viền `#757575`) — giữ nguyên suất chiếu và các lựa chọn khi quay lại (gắn ghi chú **Heuristic #3**).
  - Tiêu đề (`H1`, `24px`, `#212121`): `Chọn ghế`.
  - Dòng phụ (`Caption`, `12px`, `#595959`): hiển thị suất chiếu đã chọn (ví dụ `Thứ Sáu, 19:30 • Người lớn`).
- **Màn hình chiếu & Sơ đồ ghế (`2` hàng × `6` cột):**
  - Thanh/dải `Màn hình` rộng `343px`, cao `32px`, nền `#F5F5F5`, viền `#757575`, chữ `Caption` `12px` `#595959`.
  - **Hàng A (Ghế thường):** `A1`, `A2`, `A3`, `A4`, `A5`, `A6` — mỗi ô `48px` × `48px`, khoảng cách ngang `8px` (tổng ngang `328px`), khoảng cách dọc xuống hàng B là `8px` hoặc `16px` (tuân thủ quy tắc 8pt).
  - **Hàng B (Ghế thường & VIP):** `B1`, `B2`, `B3` (VIP), `B4` (VIP), `B5`, `B6` — mỗi ô `48px` × `48px`, khoảng cách ngang `8px`.
- **Chú giải 3 trạng thái ghế (mỗi mục có ô mẫu chạm/nhìn rõ, `Caption` `12px`):**
  1. `Trống` (nền `#FFFFFF`, viền `#757575`, chữ `#212121`)
  2. `Đã chọn` (nền `#212121`, viền `#212121`, chữ `#FFFFFF`)
  3. `Đã bán` (nền `#E0E0E0`, viền `#757575`, chữ `#595959`, có gạch chéo/dấu `×`)
  *(Có thể thêm ký hiệu `VIP` nhỏ bằng chữ `12px` `#595959` dưới/trong nhóm ghế VIP để phân biệt rõ hạng ghế).*
- **Thanh đếm số ghế đã chọn & Dòng tổng tạm tính (gắn ghi chú Heuristic #1):**
  - Thanh đếm ghế (`Body` `16px`, `#212121`): `Đã chọn: 2/4 ghế (B2, B3 VIP)`.
  - Dòng tổng tạm tính (`H2` `20px`, `#212121`): `Tạm tính: 195.000đ` (kèm chú thích `Caption` `12px` `#595959`: `Cập nhật tức thì theo ghế & loại vé`).
- **Nút hành động chính cố định đáy màn hình:**
  - Rộng `343px`, cao `48px`, viền `#757575`, nền `#212121`, chữ `#FFFFFF` (`16px`): `Tiếp tục`.

#### Màn hình (3): Tóm tắt đơn
- **Header (cao `56px`):**
  - Nút **Quay lại** (`48px` × `48px`, viền `#757575`) — quay về màn Chọn ghế vẫn giữ nguyên ghế đã chọn (gắn ghi chú **Heuristic #3**).
  - Tiêu đề (`H1`, `24px`, `#212121`): `Tóm tắt đơn`.
- **Khối chi tiết suất chiếu & đối tượng vé (gắn mã `[R4]` ở phần tính giá/ưu đãi):**
  - Suất chiếu (`Body` `16px`, `#212121`): `Thứ Sáu, 19:30` (hoặc `Chủ Nhật, 09:00`).
  - Đối tượng khách (`Body` `16px`, `#212121`): `Người lớn` hoặc `HSSV` (kèm trạng thái áp dụng ưu đãi theo `[R4]`).
- **Bảng kê chi tiết từng ghế & giá:**
  - Mỗi dòng hiển thị mã ghế, loại ghế (`Thường` / `VIP`), đơn giá áp dụng (`Body` `16px`, `#212121` & `Caption` `12px`, `#595959`).
- **Tổng thanh toán:**
  - Dòng tổng tiền (`H2` `20px`, `#212121`): `Tổng cộng: 195.000đ` (hoặc `220.000đ`).
- **Nút hành động chính cố định đáy màn hình:**
  - Rộng `343px`, cao `48px`, viền `#757575`, nền `#212121`, chữ `#FFFFFF` (`16px`): `Sang thanh toán`.

---

### 2.3. Hai biến thể của màn Chọn ghế (Chỉ vẽ phần thay đổi trên FigJam)

1. **Biến thể A — Ghế vừa bị đặt xung đột (Gắn thẻ mã `[R2]`):**
   - **Phần thay đổi trên sơ đồ ghế:** Ghế vừa bị người khác đặt (ví dụ `B3`) chuyển sang trạng thái `Đã bán` (nền `#E0E0E0`, viền đậm `#212121`, có ký hiệu cảnh báo/dấu `×`), trong khi các ghế còn trống khác (`B2`) vẫn giữ nguyên trạng thái `Đã chọn` (nền `#212121`, chữ `#FFFFFF`).
   - **Khối thông báo lý do & lối ra (thẻ nhỏ `[R2]`):** Khung thông báo rộng `343px`, viền `#757575`, nền `#F5F5F5`, gắn thẻ `[R2]`:
     - Nội dung báo lý do (`Body` `16px`, `#212121`): `Ghế B3 vừa được đặt. Đã giữ ghế còn lại, hãy chọn ghế khác.`
     - Lối ra (`48px` cao): nút/hành động `Chọn lại ghế` (đóng thông báo, cho phép chạm chọn ghế khác và bấm `Tiếp tục` lại).

2. **Biến thể B — Khách chọn ghế thứ 5 / vượt giới hạn 4 ghế (Gắn thẻ mã `[R3]`):**
   - **Phần thay đổi trên sơ đồ ghế & thanh đếm:** Chạm vào ghế thứ 5 không làm tăng số ghế chọn; thanh đếm vẫn giữ `4/4 ghế` và tổng tạm tính không đổi.
   - **Khối thông báo giới hạn & lối ra (thẻ nhỏ `[R3]`):** Khung thông báo rộng `343px`, viền `#757575`, nền `#F5F5F5`, gắn thẻ `[R3]`:
     - Nội dung giới hạn (`Body` `16px`, `#212121`): `Mỗi đơn chỉ chọn tối đa 4 ghế. Bỏ 1 ghế để chọn ghế khác.`
     - Lối ra (`48px` cao): nút/hành động `Đã hiểu` (giữ nguyên 4 ghế hiện tại hoặc cho phép người dùng chạm vào 1 ghế đang chọn để bỏ chọn).

---

## KHU VỰC 3: GHI CHÚ HEURISTIC (TRÊN BẢN VẼ)

- **Heuristic #1 (Visibility of System Status — Khả năng hiển thị trạng thái hệ thống):**
  - *Vị trí trên bản vẽ:* Thanh đếm số ghế đã chọn và dòng tổng tạm tính trên màn **Chọn ghế**.
  - *Giải thích:* Mỗi khi chạm chọn hoặc bỏ chọn ghế hợp lệ ($\le 4$ ghế), số lượng ghế và tổng tạm tính cập nhật ngay lập tức bằng chữ rõ ràng, giúp người dùng cầm một tay nắm bắt chính xác trạng thái đơn mà không cần đoán.
- **Heuristic #3 (User Control and Freedom — Tự do và làm chủ của người dùng):**
  - *Vị trí trên bản vẽ:* Nút **Quay lại** ở đầu các màn hình (và lối ra khi gặp xung đột ghế `R2` hoặc giới hạn `R3`).
  - *Giải thích:* Người dùng có thể quay lại đổi suất chiếu hoặc điều chỉnh ghế bất cứ lúc nào mà không bị mất số vé, loại vé hay lựa chọn đã thao tác trước đó.
- **Heuristic #5 (Error Prevention — Phòng ngừa lỗi):**
  - *Vị trí trên bản vẽ:* Hộp kiểm xác nhận phim `T18` và nút **Tiếp tục chọn ghế** đang bị khóa (`R1`), cùng nút chạm tối thiểu `48px` cách nhau `8px`.
  - *Giải thích:* Khóa nút tiếp tục khi chưa xác nhận độ tuổi T18 ngăn người dùng đi nhầm vào suất chiếu không phù hợp; đồng thời vùng chạm `48px` × `48px` và khoảng cách `8px` ngăn chạm nhầm sang ghế kế bên.

---

## KHU VỰC 4: PROMPT AI (C.R.A.F.T) & ĐẾM KÝ TỰ

### 4.1. Bộ Prompt C.R.A.F.T

#### Prompt 1: Thông báo ghế vừa bị đặt (Tối đa `90` ký tự)
- **C (Context):** Ứng dụng đặt vé xem phim trên điện thoại, người dùng vừa bấm Tiếp tục trên màn chọn ghế thì một ghế bị người khác đặt trước; hệ thống quay lại sơ đồ ghế, đánh dấu ghế đó, giữ các ghế còn lại.
- **R (Role):** UX Writer chuyên viết microcopy tiếng Việt ngắn gọn, rõ ràng cho giao diện di động thang xám.
- **A (Action):** Viết 3 phương án thông báo ngắn nêu rõ ghế đã bị đặt, ghế khác được giữ lại và gợi ý chọn lại.
- **F (Format):** Danh sách đánh số, kèm số ký tự (tính cả khoảng trắng) ở cuối mỗi dòng.
- **T (Tone & Constraints):** Khách quan, bình tĩnh, dễ hiểu khi cầm một tay; **tối đa 90 ký tự**, không dùng emoji hay dấu chấm than dồn dập.

#### Prompt 2: Thông báo giới hạn 4 ghế (Tối đa `70` ký tự)
- **C (Context):** Người dùng đang chọn ghế trên điện thoại và chạm vào ghế thứ 5 trong khi mỗi đơn chỉ được chọn tối đa 4 ghế.
- **R (Role):** UX Writer thiết kế sản phẩm số cho ứng dụng rạp chiếu phim mobile.
- **A (Action):** Viết 3 phương án thông báo ngắn gọn báo giới hạn tối đa 4 ghế/đơn và cách xử lý tiếp theo.
- **F (Format):** Danh sách đánh số, ghi rõ số ký tự (kể cả khoảng trắng) của từng câu.
- **T (Tone & Constraints):** Rõ ràng, lịch sự, trực diện; **tối đa 70 ký tự**, không viết hoa toàn bộ.

#### Prompt 3: Nhãn nút hành động chính (Tối đa `24` ký tự)
- **C (Context):** Nút hành động chính đặt cố định ở đáy màn hình (`343px` × `48px`) trên luồng đặt vé xem phim mobile.
- **R (Role):** UX Writer cho ứng dụng đặt chỗ trên di động.
- **A (Action):** Đề xuất nhãn nút cho bước chuyển từ chọn ghế sang tóm tắt đơn và bước chuyển sang thanh toán.
- **F (Format):** Bảng hoặc danh sách ngắn gọn, kèm số ký tự (bao gồm khoảng trắng).
- **T (Tone & Constraints):** Động từ hành động rõ nghĩa, ngắn gọn; **tối đa 24 ký tự** mỗi nhãn.

---

### 4.2. Phương án chọn & Đếm ký tự (tính cả khoảng trắng)

1. **Thông báo ghế vừa bị đặt (Giới hạn $\le 90$ ký tự):**
   - Phương án chọn: `"Ghế đã chọn vừa có người đặt. Đã giữ ghế còn lại, hãy chọn ghế khác."`
   - Đếm ký tự: `71` ký tự (tính cả khoảng trắng) $\rightarrow$ **Đạt** ($\le 90$).

2. **Thông báo giới hạn 4 ghế (Giới hạn $\le 70$ ký tự):**
   - Phương án chọn: `"Mỗi đơn tối đa 4 ghế. Bỏ bớt ghế đã chọn để thêm ghế khác."`
   - Đếm ký tự: `59` ký tự (tính cả khoảng trắng) $\rightarrow$ **Đạt** ($\le 70$).

3. **Nhãn nút hành động (Giới hạn $\le 24$ ký tự):**
   - Nút chuyển sang tóm tắt đơn: `"Tiếp tục"` $\rightarrow$ `8` ký tự $\rightarrow$ **Đạt** ($\le 24$).
   - Nút chuyển sang thanh toán: `"Sang thanh toán"` $\rightarrow$ `15` ký tự $\rightarrow$ **Đạt** ($\le 24$).

---

### 4.3. Phương án AI viết sai / quá dài và Cách sửa

- **Phương án AI viết sai / quá dài (ví dụ cho thông báo ghế vừa bị đặt):**
  - `"Rất tiếc! Một trong những ghế mà bạn vừa bấm chọn trước đó đã vừa được khách hàng khác hoàn tất đặt vé rồi, vui lòng quay lại chọn ghế trống khác nhé!"`
  - **Vấn đề:** Dài `155` ký tự (vượt quá giới hạn `90` ký tự), giọng văn dài dòng/cảm thán ("Rất tiếc!", "nhé!") và **sai nghiệp vụ/trạng thái** vì không nói rõ hệ thống *đã giữ nguyên các ghế còn lại* mà bảo người dùng chọn lại như thể mất hết.
- **Cách sửa của bạn:**
  - `"Ghế đã chọn vừa có người đặt. Đã giữ ghế còn lại, hãy chọn ghế khác."` (`71` ký tự) — rút gọn còn một nửa độ dài, giữ đúng ngữ cảnh nghiệp vụ (ghế kia bị đặt, các ghế còn lại được giữ, hướng dẫn chọn ghế khác) và giữ giọng điệu trung tính, rõ ràng.

---

## KHU VỰC 5: TÍNH TIỀN HAI KỊCH BẢN KIỂM THỬ

### Quy tắc giá áp dụng (`R4`)
- Giá vé cơ bản ngày thường (Thứ Hai – Thứ Sáu): `90.000đ`
- Giá vé cơ bản cuối tuần (Thứ Bảy – Chủ Nhật): `110.000đ`
- Phụ thu ghế VIP: `+15.000đ` / ghế VIP
- Ưu đãi HSSV: giảm `20%` giá vé cơ bản **chỉ áp dụng ngày thường** (không áp dụng cuối tuần).

### Kịch bản 1: Thứ Sáu 19:30, Người lớn, 2 ghế: `B2` (thường) và `B3` (VIP)
- **Phân tích điều kiện (`R4`):** Thứ Sáu là ngày thường (`90.000đ`), khách là Người lớn (không áp dụng giảm giá HSSV).
- **Ghế `B2` (thường):** `90.000đ`
- **Ghế `B3` (VIP):** `90.000đ + 15.000đ = 105.000đ`
- **Tổng tiền Kịch bản 1:**
  $$90.000\text{đ} + (90.000\text{đ} + 15.000\text{đ}) = 195.000\text{đ}$$

### Kịch bản 2: Chủ Nhật 09:00, HSSV, 2 ghế thường: `C1` và `C2`
- **Phân tích điều kiện (`R4`):** Chủ Nhật là cuối tuần (`110.000đ`); dù khách là HSSV nhưng quy tắc chỉ giảm giá HSSV vào ngày thường $\rightarrow$ **ưu đãi HSSV không áp dụng**.
- **Ghế `C1` (thường, cuối tuần):** `110.000đ`
- **Ghế `C2` (thường, cuối tuần):** `110.000đ`
- **Tổng tiền Kịch bản 2:**
  $$110.000\text{đ} \times 2 = 220.000\text{đ}$$

---

## HƯỚNG DẪN DỰNG NHANH TRÊN FIGJAM (THEO ĐÚNG 5 KHU VỰC)

1. Mở 1 board FigJam mới, bật quyền **"Anyone with the link can view"** khi hoàn tất.
2. Chia board thành **5 khu vực rõ ràng** có tiêu đề lớn:
   - **Khu vực 1 — User Flow & Điểm rẽ (`R1`–`R4`)**
   - **Khu vực 2 — Wireframe Mobile (3 màn + 2 biến thể, khung `375px`, lưới 4 cột, thang xám)**
   - **Khu vực 3 — Ghi chú Heuristic (#1, #3, #5)**
   - **Khu vực 4 — Prompt AI (C.R.A.F.T), Đếm ký tự & Sửa phương án lỗi**
   - **Khu vực 5 — Tính tiền 2 kịch bản**
3. Khi dựng 3 màn hình (`375px`), dùng các dải chữ nhật xám nhạt làm lưới 4 cột (`16px` lề, `16px` rãnh), dán ghi chú kích thước (`375px`, `343px`, `48px × 48px`, khoảng cách `8px` giữa 6 ô ghế = `328px`), cỡ chữ (`24px`, `20px`, `16px`, `12px`), mã màu thang xám (`#FFFFFF`, `#212121`, `#595959`, `#757575`...) và gắn thẻ mã nhánh `R1`–`R4` nối từ hình thoi User Flow sang thành phần tương ứng trên wireframe.