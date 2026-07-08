# Bài tập: Phân rã Shopee theo Khả năng kinh doanh

## Danh sách module/service chính của Shopee theo Business Capability

| STT | Module / Service             | Trách nhiệm chính                                                                                                   |
| --- | ---------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| 1   | User Management Service      | Quản lý tài khoản người dùng, đăng ký, đăng nhập, thông tin cá nhân, địa chỉ nhận hàng và trạng thái tài khoản.     |
| 2   | Seller Management Service    | Quản lý người bán, thông tin shop, trạng thái shop, hồ sơ người bán và các thiết lập liên quan đến gian hàng.       |
| 3   | Product Catalog Service      | Quản lý sản phẩm, danh mục sản phẩm, mô tả, hình ảnh, giá bán, biến thể sản phẩm và trạng thái sản phẩm.            |
| 4   | Search & Discovery Service   | Hỗ trợ người dùng tìm kiếm sản phẩm, lọc sản phẩm, sắp xếp kết quả và gợi ý sản phẩm phù hợp.                       |
| 5   | Cart Service                 | Quản lý giỏ hàng của người mua, bao gồm thêm sản phẩm, xóa sản phẩm, cập nhật số lượng và lưu trạng thái giỏ hàng.  |
| 6   | Order Management Service     | Quản lý vòng đời đơn hàng, bao gồm tạo đơn, xác nhận đơn, cập nhật trạng thái, hủy đơn và lưu lịch sử đơn hàng.     |
| 7   | Payment Service              | Xử lý thanh toán, quản lý phương thức thanh toán, xác nhận giao dịch, xử lý thanh toán thất bại và hoàn tiền.       |
| 8   | Shipping / Logistics Service | Quản lý vận chuyển, tính phí giao hàng, tạo mã vận đơn, kết nối đơn vị vận chuyển và cập nhật trạng thái giao hàng. |
| 9   | Promotion & Voucher Service  | Quản lý mã giảm giá, voucher, flash sale, chương trình khuyến mãi và kiểm tra điều kiện áp dụng ưu đãi.             |
| 10  | Review & Rating Service      | Quản lý đánh giá sản phẩm, chấm điểm, bình luận, hình ảnh đánh giá và phản hồi của người bán.                       |
| 11  | Notification Service         | Gửi thông báo cho người dùng qua email, SMS, push notification hoặc thông báo trong ứng dụng.                       |
| 12  | Customer Support Service     | Quản lý yêu cầu hỗ trợ, khiếu nại, đổi trả, hoàn tiền và lịch sử trao đổi với khách hàng.                           |

## Giải thích ranh giới trách nhiệm để tránh chồng chéo

| Module / Service             | Chịu trách nhiệm                   | Không nên chịu trách nhiệm                                 |
| ---------------------------- | ---------------------------------- | ---------------------------------------------------------- |
| User Management Service      | Thông tin tài khoản người dùng     | Quản lý đơn hàng, thanh toán, sản phẩm                     |
| Seller Management Service    | Thông tin shop và người bán        | Quản lý chi tiết sản phẩm hoặc đơn hàng                    |
| Product Catalog Service      | Dữ liệu gốc của sản phẩm           | Tìm kiếm nâng cao, giỏ hàng, đơn hàng                      |
| Search & Discovery Service   | Tìm kiếm và gợi ý sản phẩm         | Quản lý dữ liệu gốc của sản phẩm                           |
| Cart Service                 | Giỏ hàng trước khi đặt mua         | Tạo đơn hàng hoặc xử lý thanh toán                         |
| Order Management Service     | Trạng thái và vòng đời đơn hàng    | Thanh toán chi tiết hoặc vận chuyển chi tiết               |
| Payment Service              | Giao dịch thanh toán và hoàn tiền  | Quản lý vòng đời đơn hàng                                  |
| Shipping / Logistics Service | Vận chuyển và trạng thái giao hàng | Thanh toán hoặc quản lý sản phẩm                           |
| Promotion & Voucher Service  | Khuyến mãi, voucher, giảm giá      | Thanh toán hoặc tạo đơn hàng                               |
| Review & Rating Service      | Đánh giá sản phẩm và shop          | Quản lý sản phẩm gốc                                       |
| Notification Service         | Gửi thông báo                      | Xử lý nghiệp vụ chính của đơn hàng, thanh toán, vận chuyển |
| Customer Support Service     | Hỗ trợ, khiếu nại, đổi trả         | Tự thay thế Order, Payment hoặc Shipping Service           |

## Nhận xét ngắn

Cách phân rã trên dựa vào các khả năng kinh doanh chính của Shopee. Mỗi service đảm nhận một nhóm nghiệp vụ riêng, có ranh giới rõ ràng và hạn chế chồng chéo chức năng. Đây là cách chia phù hợp hơn so với việc chia theo kỹ thuật như controller, database hoặc giao diện.
