LÍ THUYẾT TỔ HỢP, ZACH, VÀ CHESS.COM TỪ CHỐI LƯU TRỮ 🐧

Nếu ván cờ chiếu hết nhanh nhất lịch sử chỉ tốn đúng 2 nước (Fool's Mate – ngắn đến mức hệ thống của Chess.com từ chối lưu vì nhận định người chơi chưa kịp làm nóng máy), thì nghiên cứu này tiếp cận ở thái cực đối lập: Tối ưu hóa độ dài ván đấu đến mức máy chủ của Chess.com phải trả về đường dẫn lỗi (Link: .../undefined) vì vượt quá khả năng lưu trữ.
Đối tượng thử nghiệm: bot Zach (Elo 1, thuật toán ngẫu nhiên, chuyên né thắng). Để duy trì ván đấu qua hàng nghìn nước đi hợp lệ mà không kích hoạt cơ chế xử hòa tự động của luật FIDE (Luật 50 nước không ăn quân/đẩy tốt, Luật lặp lại thế cờ 3 lần, luật hòa do hết nước đi hợp lệ), bàn cờ 64 ô đã được tái cấu trúc thành một bài toán tổ hợp hoán vị và hình học không gian khép kín:

1. Chiến dịch "Vườn không nhà trống" bằng kỵ binh 🐎
Giữ nguyên dàn sao Hậu - Xe - Tượng án binh bất động ở nhà, chỉ thả đúng 2 quân Mã chạy "lóc cóc" đi dọn sạch toàn bộ lực lượng của đối phương. Chừa lại duy nhất Vua Đen bơ vơ giữa bàn cờ rồi rút ngựa về chuồng (b1, g1).

=> Mục tiêu: Bảo toàn nguyên vẹn 8 quân tốt ở tuyến xuất phát, đóng vai trò là nguồn tài nguyên dự trữ để reset bộ đếm 50 nước về sau.

2. Thiết lập "Vạn Lý Trường Thành" hàng 3 và hành lang tổ hợp (Mở rộng Chess960)
Toàn bộ 8 quân tốt được đẩy đồng loạt lên hàng ngang số 3, giải quyết đồng thời hai bài toán:

• Phân vùng hình học: Dàn tốt hàng 3 kiểm soát trọn vẹn hàng ngang số 4, chia đôi bàn cờ thành hai khu vực độc lập. Vua Đen sở hữu nguyên nửa trên bàn cờ (32 ô trống) để tự do di chuyển, loại bỏ hoàn toàn nguy cơ bị chiếu nhầm hoặc rơi vào thế hết nước đi (Stalemate).

• Giải phóng không gian trạng thái (tận dung lí thuyết Chess960): Biến thể Chess960 tiêu chuẩn vốn bị giới hạn bởi 2 quy tắc (2 Tượng khác màu và Vua nằm giữa 2 Xe). Trong mô hình này, quy tắc Vua nằm giữa 2 Xe bị loại bỏ hoàn toàn – Vua Trắng có thể đứng ở bất kỳ đâu. Hàng ngang số 2 trống trải đóng vai trò như một hành lang trung chuyển, cho phép Vua Trắng cùng Hậu, Xe, Tượng (và có thể có cả Mã) tự do trượt qua lại và hoán đổi vị trí. Theo tính toán tổ hợp, 16 ô ở hai hàng cuối tạo ra 34.594.560 cấu hình hợp lệ, đảm bảo thực hiện hàng nghìn nước đi mà không bao giờ lặp lại thế cờ cũ.

3. Đẩy tốt cuốn chiếu một chiều & Phong thuần Mã (=N) 🦄

Cứ đúng nhịp thứ 49.5 múa quạt ở hậu phương, lại nhích 1 ô tốt để reset đồng hồ. Quy tắc bất di bất dịch là đẩy dứt điểm từng con tốt từ hàng 3 lên hàng 8 theo kiểu cuốn chiếu một chiều duy nhất (ví dụ quét từ cột h sang cột a), và Tốt chỉ được phong thành Mã vì một số lý do sống còn:

• Chống "thất thoát tài nguyên": Bot Elo 1 di chuyển hoàn toàn ngẫu nhiên. Nếu đẩy dàn trải nhiều tốt lên cùng lúc, Zach rất dễ đi lạc rồi "luộc" nhầm một con tốt đứng lẻ loi — làm bay màu ngay 5 nhịp reset (~250 nước) và phá hỏng toàn bộ bảng tính tổ hợp. Tập trung hộ tống dứt điểm từng con một giúp dàn Mã dễ dàng bảo kê đến tận vạch đích.

• Kiểm soát không gian liền mạch (Chống Pat): Đẩy cuốn chiếu một phía giúp mở rộng khoảng trống cho Vua Đen theo một khối thống nhất thay vì đục lỗ nham nhở khắp bàn cờ, tránh tạo ra các góc chết dễ bị tia quét khóa cứng, đồng thời giữ nguyên sự vững chắc của phần tường hàng 3 còn lại.

• Triệt tiêu bán kính hoạt động: Quân Mã khi bị ép sát biên dưới chỉ kiểm soát từ 1 đến 4 ô, hoàn toàn không vươn tới khu vực hoạt động của Vua Đen.

• Thiết lập "bình phong" chống tia quét: Khi hàng 3 thưa dần tốt, đội hình Mã sẽ đứng chắn trực tiếp phía trước Hậu, Xe và Tượng, chặn đứng mọi tia quét đường thẳng hoặc đường chéo vô tình bắn sang sân Zach gây hòa oan uổng. Lúc này, Vua Trắng cùng dàn ngựa vẫn tự do đổi chỗ cho nhau để sinh thêm vô số tổ hợp nước đi mới mà không làm lộ hỏa lực.

4. Đánh giá sai số từ 2 lần thử nghiệm thực tế

• Thử nghiệm 1 (1.437 nước): Bỏ quên tia quét ở giai đoạn cuối dẫn đến khóa hết đường di chuyển của Vua Đen → Kết thúc hòa do hết nước đi.

• Thử nghiệm 2 (1.846 nước): Mải mê điều 10 con ngựa múa quạt dưới nhà nên... quên mất vẫn còn 2 con tốt cuối cùng ở cột a và b chưa đẩy, để trôi qua đúng 50 nước không nhích tốt → Hòa theo luật 50 nước (lãng phí oan ~250 nước tiềm năng). 💀
