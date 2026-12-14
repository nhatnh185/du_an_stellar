# AnchorRemit v7 — Global USDC Escrow & Stellar Testnet DApp

## Tính năng nổi bật
1. **Cổng Đăng nhập / Đăng ký chuẩn Web App (`Auth Gateway`):**
   - Yêu cầu người dùng đăng nhập hoặc tạo tài khoản mới trước khi truy cập không gian làm việc.
   - Khi đăng ký tài khoản mới, hệ thống tự động tạo cặp khóa **Stellar Testnet** thật và gọi **Friendbot** cấp `10,000 XLM` thử nghiệm.
2. **Tích hợp Stellar SDK, Freighter & Horizon Testnet API:**
   - Kết nối ví **Freighter** hoặc sử dụng ví Testnet tích hợp sẵn.
   - Thiết lập **Trustline USDC Testnet** (`Operation.changeTrust`).
   - Chuyển khoản on-chain thật (`Operation.payment`) giữa các ví Stellar Testnet và tra cứu trực tiếp trên **Stellar Expert Explorer**.
3. **Smart Contract Soroban (`contracts/escrow_penalty/src/lib.rs`):**
   - Ký quỹ USDC, tự động giải ngân khấu trừ phí dịch vụ `2%`, và xử lý tranh chấp với phí khởi tạo khiếu nại `0.5%`.

## Hướng dẫn đưa lên Link Online miễn phí (Render.com / Vercel / GitHub Pages)
- Đẩy thư mục dự án lên GitHub.
- Trên **Render.com**: chọn **New → Static Site**, kết nối repo và đặt **Publish Directory** là `frontend` (hoặc dùng sẵn file `render.yaml` đi kèm).
- Ngay khi deploy xong, bạn sẽ nhận được đường link công khai `https://...onrender.com` để gửi cho mọi người mở và giao dịch trực tiếp trên Stellar Testnet.


## Bổ sung Dual-Wallet Bridge và tiêu đề theo vai trò

Bản cập nhật bổ sung mà không thay thế bố cục hiện tại:

- Kết nối ví Stellar ngoài bằng Varial/Freighter API tương thích.
- Liên kết Public Key `G...` ở chế độ chỉ xem; địa chỉ này có thể nhận USDC nhưng không thể tự ký giao dịch gửi đi.
- Tạo ví nội bộ Stellar Testnet bằng Friendbot, mở trustline USDC và chuyển USDC Testnet hai chiều giữa ví ngoài và ví nội bộ.
- Hiển thị địa chỉ, số dư USDC và liên kết tra cứu giao dịch trên Stellar Expert Testnet.
- Tiêu đề tab tự cập nhật theo vai trò: Client, Freelancer hoặc Arbitrator.
- Bộ chuyển vai trò là chế độ demo dùng các tài khoản đã đăng ký trong Local Storage; không phải hệ thống phân quyền bảo mật cho môi trường production.

### Lưu ý an toàn

Tính năng này chỉ cấu hình cho Stellar Testnet. Không dùng ví nội bộ trên trình duyệt để giữ tài sản Mainnet. Khóa bí mật của ví nội bộ chỉ được lưu trong `sessionStorage` của phiên trình duyệt; nếu đóng phiên hoặc xóa dữ liệu trang, có thể mất quyền truy cập ví. Public Key không phải khóa ký. Cả hai tài khoản phải có trustline USDC và đủ XLM Testnet để trả phí mạng. Giao dịch chỉ thực hiện sau khi ví nguồn ký và gửi thành công lên Testnet.
