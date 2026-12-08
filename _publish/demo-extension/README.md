# Dashboard theo dõi chuyến tàu (bản demo tự dựng)

> Đây là bản demo mình tự dựng lại từ một ý tưởng nghiệp vụ, chạy trên tài khoản thử với **toàn bộ dữ liệu giả** (khách A, B, C…; mã chuyến DEMO-001…). Không dùng mã nguồn hay dữ liệu của công ty nào.

## Bài toán
Một công ty xuất khẩu có nhiều chuyến tàu chạy cùng lúc. Mỗi chuyến đi qua nhiều bước: đặt tàu, đóng hàng và làm hải quan, tàu chạy, duyệt bộ chứng từ, gửi kế toán. Thông tin nằm rải rác ở nhiều người, nên câu hỏi hằng ngày rất khó trả lời:

- Chuyến nào đang trễ? Chuyến nào sắp cập cảng?
- Phiếu nào đang chờ duyệt hay chờ ai báo tin?
- Tháng này bán được bao nhiêu, chi phí và lãi gộp ước tính thế nào?

## Mình làm gì
Mình làm hai phần nối với nhau:

1. **Quy trình trên Base BPM.** Mỗi chuyến là một phiếu, đi qua 9 bước. Nếu tàu trễ quá 3 ngày thì hệ thống tự báo cho người bán hàng. Bước duyệt chứng từ có nhánh từ chối để quay lại bước tàu chạy. Phiếu còn ghi rõ ai đặt tàu (mình hay bên mua), vì có những đơn bên mua tự đặt tàu mà mình vẫn phải theo dõi hàng.
2. **Tiện ích Chrome (thư mục này).** Một bảng điều khiển mở ngay trên trang BPM, đọc dữ liệu phiếu và cho **sửa trực tiếp**, không cần mở từng phiếu.

## Bảng điều khiển có gì
| Tab | Dùng để làm gì |
|---|---|
| **Tổng quan** | Sản lượng, số chuyến, đúng hạn hay trễ, doanh thu, chi phí, lãi gộp ước tính, ai đặt tàu, top khách và cảng |
| **Phiếu cần chú ý** | Bảng kiểu kanban theo bước. Chỉ hiện phiếu có vấn đề (tàu trễ, quá hạn cập cảng, chưa có ngày tàu đến, chờ duyệt). Sửa ngay trên thẻ, bấm tên phiếu để mở đầy đủ trong BPM. Có ô tìm kiếm và lọc theo ai đặt tàu |
| **Báo cáo của tôi** | Người dùng tự tạo báo cáo: chọn nhóm theo gì, tính số chuyến hay tổng hay trung bình, hiển thị dạng cột, tròn hoặc bảng. Lưu trong trình duyệt |
| **Bảng điều hành** | Bảng tất cả phiếu, tự chọn và sắp xếp cột, sửa trực tiếp từng ô |

Mọi tab dùng chung bộ lọc thời gian (tuần này, tháng này, tháng trước, khoảng tự chọn) và lọc nhiều lựa chọn theo mặt hàng, hãng tàu, khách.

## Mình đã cân nhắc và chọn
- **Sửa ngay trên bảng hay mở sang BPM?** Việc nhỏ (nhập ngày, số, chọn trạng thái) thì sửa ngay để khỏi mất thời gian. Việc nặng (tải tệp, đọc đầy đủ lịch sử) thì mở sang BPM. Nên thẻ nào cũng có nút mở phiếu gốc.
- **Chuyển bước phải bấm 2 lần.** Sai một cú bấm là phiếu sang bước khác, nên mình thêm bước xác nhận.
- **Chỉ hiện đúng trường mà bước đó cho sửa.** Bảng không "mở khoá" thêm quyền nào, nó theo đúng cấu hình của quy trình.
- **Ai đặt tàu là một trường, không tách nhánh.** Giữ một quy trình duy nhất cho dễ bảo trì; đơn bên mua đặt tàu chỉ khác ở nhãn, cước bằng 0 và lời nhắc chờ bên mua báo tàu.
- **Báo cáo tự tạo thay vì làm sẵn 20 biểu đồ.** Mỗi người cần góc nhìn khác nhau; cho họ ghép từ các trường có sẵn.

## Giới hạn cần nói thẳng
- Đây là bản demo, không phải sản phẩm. Nó gọi các đường dẫn nội bộ của BPM chưa công bố, nên có thể ngừng chạy khi BPM đổi.
- Số liệu doanh thu, chi phí, lãi gộp là số giả để minh hoạ, chỉ tính cước và chi phí khác nhập trên phiếu.
- Chưa có phân quyền riêng: dùng đúng phiên đăng nhập và quyền của người đang mở.
- Chưa kiểm thử tự động; mình kiểm tra bằng cách chạy thật trên tài khoản thử.

## Cài đặt
1. Mở `chrome://extensions`, bật **Developer mode**.
2. Bấm **Load unpacked** (Tải tiện ích đã giải nén), chọn thư mục này.
3. Vào trang BPM, bấm nút **🚢 Chuyến tàu** ở góc trái dưới, hoặc biểu tượng tiện ích.

Sửa mã xong: bấm biểu tượng tải lại ở thẻ tiện ích rồi F5 trang BPM.

## Dữ liệu và quyền riêng tư
Tiện ích chỉ chạy trên `bpm.base.com.vn`, dùng phiên đăng nhập sẵn có và **không gửi dữ liệu ra ngoài**. Cấu hình cột và báo cáo tự tạo lưu trong trình duyệt của bạn.

## Tệp trong thư mục
- `manifest.json`, `background.js`, `content.js`: toàn bộ tiện ích.
- `../demo-theo-doi-chuyen-tau.spec.md`: bản đặc tả quy trình (các bước, trường theo từng bước, dữ liệu giả).
