# Truyện Dịch 0.3.2: hướng dẫn dùng

App đọc truyện trên Windows. Bạn thả ảnh vào, app tự đọc chữ, tự nhận nhân vật, tự dịch rồi hiện bản tiếng Việt đè lên trang. Ảnh gốc không bị sửa.

## Lần đầu mở app

1. Đặt `TruyenDich.exe` ở một thư mục bạn được quyền ghi, ví dụ Documents. Đừng để trong Program Files, vì app sẽ không tự cập nhật được.
2. Bấm đúp để mở. App chưa có chữ ký số nên Windows có thể hiện bảng xanh "Windows protected your PC". Bấm **More info**, rồi **Run anyway**. Cần Windows 10 hoặc 11 bản 64-bit.
3. App hỏi key Gemini, chỉ một lần:
   - Bấm **Mở trang lấy key**, đăng nhập Google, bấm **Create API key** rồi bấm nút chép.
   - Quay lại app. App tự nhận key vừa chép. Nếu chưa thấy gì thì bấm **Dán key**.
   - App hỏi Google xem key có dùng được không rồi mới lưu.

**Nếu Google không nhận key:** chép lại đủ cả key. Nếu vẫn bị, tạo key mới trong một project mới ở aistudio.google.com/apikey. Nhiều người dùng báo key mới bắt đầu bằng "AQ." bị từ chối, và Google chưa nêu nguyên nhân chính thức. Đừng gửi key cho ai hoặc dán vào khung chat.

## Dịch

Kéo ảnh hoặc cả thư mục thả vào cửa sổ. Bấm **Mở ảnh** hay **Mở thư mục** cũng được. Hết, phần còn lại app tự làm:

- Tự đoán truyện tiếng Anh hay tiếng Nhật.
- Tự nhận nhân vật và cách xưng hô, rồi giữ nguyên cho các chương sau của cùng bộ.
- Model Gemini nào chậm, bận hoặc hết lượt thì tự đổi sang model khác. Mọi model đều kẹt thì app chờ rồi tự thử lại, bạn không cần bấm gì.
- Trang nào dịch xong thì hiện ngay. Tắt app giữa chừng thì lần sau thả lại ảnh đó, app dịch tiếp phần còn lại.

Để ảnh theo kiểu `Tên truyện\Tập 01\01.png` thì app tự lấy tên bộ từ tên thư mục và nhớ nhân vật theo bộ. App nhận PNG, JPG, WebP và BMP.

## Sửa khi thấy chưa đúng

- **Một câu:** bấm vào câu đó để sửa lời dịch, người nói hoặc kiểu chữ. Câu có chấm vàng là câu app chưa chắc ai nói.
- **Tên hoặc xưng hô:** bấm **Nhân vật**.
- **Muốn duyệt nhân vật trước khi dịch:** bấm **Cách dịch**, chọn **Hỏi tôi về nhân vật trước khi dịch**.

## Nền phía sau chữ

App chỉ xóa nét chữ gốc rồi lấp bằng nền ngay bên cạnh: nền trơn, nền chuyển màu hoặc nền chấm. Câu bạn tự gõ cũng vậy. Chữ nằm trên tranh thì có viền mảnh cho dễ đọc, không còn ô trắng che nhân vật. Nét tranh nằm đúng dưới chữ gốc thì vốn đã bị chữ che mất, nên chỗ đó chỉ còn nền. Nhấn phím cách để xem lại trang gốc.

## Kiểu chữ

App tự chọn font theo loại chữ: thoại, suy nghĩ và lời dẫn, thì thầm (nhỏ), la hét (to, in hoa), tiêu đề và sfx. Từ được nhấn trong câu cũng đổi font. App chọn sai thì bấm vào câu rồi đổi ở ô **Kiểu chữ**.

## Làm nét ảnh

App tự chỉnh ảnh lúc hiển thị cho dễ đọc: san đều chỗ sáng chỗ tối, trả giấy ố vàng về màu trắng, tăng tương phản, giảm nhiễu, làm nét nhẹ và xoay thẳng trang bị nghiêng. Trang đã rõ sẵn thì app giữ nguyên và nút ghi "Ảnh đã rõ sẵn".

Tắt nút **Làm nét ảnh** ở góc dưới (hoặc nhấn phím N) để xem ảnh gốc. App không vẽ thêm phần bị thiếu, không sửa file ảnh và không lưu ảnh đã chỉnh.

## Cập nhật

Mỗi lần mở, app tự xem có bản mới không và tải sẵn. Tải xong thì hiện thanh **Cập nhật ngay**. Bấm **Để sau** thì lần mở tới app tự lên bản mới. Key, bản dịch và nhân vật được giữ nguyên. File tải về được đối chiếu với bản gốc trước khi thay, và nếu bản mới không mở được thì app quay về bản cũ.

## Các cách dịch khác

Đổi ở nút **Cách dịch**.

| Cách | Chi phí | Ghi chú |
|---|---|---|
| Gemini (mặc định) | Có gói miễn phí, giới hạn số lượt mỗi ngày | App dùng Gemini 3.5 Flash-Lite trước vì nhanh và nhiều lượt. Bản Flash có thể dịch kỹ hơn, nhưng ở gói miễn phí hay chậm và ít lượt. Ở gói miễn phí, Google được dùng nội dung bạn gửi để cải thiện sản phẩm. |
| Claude | Trả theo lượng dùng | Key lấy tại platform.claude.com, phải nạp tiền và tách riêng với gói Claude để chat. Ước tính 20 trang: Opus 5.6 khoảng 1,2 USD, Sonnet 5.6 khoảng 0,6 USD, Haiku 5.5 khoảng 0,03 USD. Đây là số tính từ bảng giá, chưa đo bằng lượt dịch thật. Opus 5.6 yêu cầu Anthropic lưu dữ liệu gửi lên 30 ngày. |
| Tự chép và dán | Miễn phí | Không cần key nhưng không tự động. |

## Phím tắt

| Phím | Việc |
|---|---|
| ← → | Lật trang theo chiều đọc của truyện |
| Page Up, Page Down | Trang trước, trang sau |
| Phím cách | Đổi qua lại giữa bản dịch và bản gốc |
| N | Bật tắt làm nét ảnh |
| Z | Đổi cỡ trang |
| Ctrl + lăn chuột | Phóng to, thu nhỏ |
| Esc | Bỏ chọn câu đang sửa |

## Những chỗ còn yếu

- **Phần dịch mới được thử bằng câu trả lời mẫu**, chưa thử bằng key thật, nên chưa biết chất lượng dịch thực tế. App được thử trên bộ giả lập Windows trước khi đăng.
- Tiếng động vẽ nghiêng hoặc cách điệu hay bị bỏ sót hoặc đọc sai.
- Hai bóng thoại dính nhau của cùng một người có thể bị gộp thành một câu.
- Tiếng Nhật là thử nghiệm.
- Ảnh mờ hoặc chụp nghiêng làm app đọc sai nhiều hơn. Phần làm nét chỉ giúp mắt nhìn rõ hơn, không lấy lại được chi tiết đã mất.
- App chỉ để đọc, không xuất trang đã dịch.

## Dữ liệu nằm ở đâu

`%LOCALAPPDATA%\TruyenDich\` chứa bản dịch, nhân vật và cài đặt. Key được mã hóa bằng tài khoản Windows của bạn. Muốn gỡ sạch thì xóa thư mục đó và file .exe.

Khi dịch, ảnh trang truyện và chữ trong trang được gửi tới dịch vụ AI bạn chọn. Khi mở, app tải thông tin bản mới từ GitHub. Ngoài hai việc đó, app không gửi gì đi.
