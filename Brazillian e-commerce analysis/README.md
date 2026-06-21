# 🚚 Brazilian E-Commerce Logistics & Review Score Analysis

## 📌 Tổng quan dự án
 Duy trì điểm số đánh giá (Review Score) cao là mục tiêu sống còn của các sàn thương mại điện tử[cite: 301].  Sử dụng bộ dữ liệu thực tế từ hệ thống E-commerce Brazil (Olist), dự án này tập trung giải quyết bài toán chiến lược: **"Làm thế nào để cân bằng giữa chi phí ship, thời gian giao hàng mà vẫn đảm bảo trải nghiệm tốt nhất cho khách hàng?"**[cite: 302]. 

 Thông qua các kỹ thuật làm sạch và khoan sâu dữ liệu (Drill-down), dự án nhận diện các xu hướng phân hóa điểm số theo ngành hàng, phát hiện điểm nhiễu hệ thống, từ đó đưa ra các khuyến nghị phân tầng mang tính thực thi cao trên hệ thống thông tin quản lý (MIS)[cite: 303].

---

## 📊 Phát hiện cốt lõi từ dữ liệu (Key Insights)

### 1. Tương quan giữa Chi phí Ship & Điểm Review
*  Khoảng chi phí giao hàng chiếm **10% - 20%** giá trị đơn hàng là "vùng làm hài lòng khách hàng nhất", giữ điểm review ổn định từ **3.8 đến 4.5 điểm**[cite: 312, 313].
*  Xuất hiện điểm dị biệt ở cột 5.0 sao nhưng chi phí ship cao ngất ngưỡng (**35% - 48%**)[cite: 314].  Qua phân tích độ lớn doanh thu (Revenue), đây là các ngành hàng độc quyền/cấp bách hoặc do **nhiễu quy mô dữ liệu** (chỉ phát sinh 1-2 đơn hàng/năm, mang lại doanh thu rất ít)[cite: 316, 317, 318].

### 2. Sự phân hóa trải nghiệm theo Đặc thù Ngành hàng
*  **Nhóm Khủng hoảng (Hàng cồng kềnh & Điện tử):** Các ngành như `furniture_bedroom`, `home_appliances_2` có tỷ lệ 1-2 sao áp đảo do rủi ro va đập chặng cuối[cite: 388, 389, 450]. Ngành `audio` & `air_conditioning` cũng dính sắc đỏ lớn vì người mua cực kỳ nhạy cảm với lỗi kỹ thuật do vận chuyển[cite: 390, 391, 392].
*  **Nhóm An toàn (Hàng gọn nhẹ):** `computers`, `food`, `drinks`, `christmas_supplies` đạt sắc xanh gần như 100% nhờ giá thành rẻ, đóng gói đơn giản, vận chuyển nhanh[cite: 394, 395].
*  **Nhóm Phân cực (Sách & Nghệ thuật):** `art`, `books_general_interest` thể hiện sự cực đoan (chỉ có 1 sao hoặc 5 sao, không có trung tính)[cite: 397, 398, 399].  Khách sẵn sàng hạ 1 sao ngay nếu sản phẩm bị dính nước, gãy góc móp cạnh do bảo quản[cite: 400].

### 3. "Giới hạn kiên nhẫn" về Thời gian giao hàng (Delivery Days)
*  Điểm review trung bình duy trì mức cao (**4.5 - 5 sao**) nếu hàng được giao trong vòng **1-7 ngày**[cite: 457].
*  Điểm số sẽ lập tức lao dốc thẳng đứng xuống sát mốc **2 sao** nếu thời gian ngâm hàng kéo dài từ **10 đến 25 ngày**[cite: 457].
*  **Điểm gãy khúc bất thường:** Tại mốc 55 ngày, đồ thị bật lên 3.5 sao là do **nhiễu dữ liệu (Missing/Null data)**, phân tích sâu cho thấy chỉ có đúng 2 phản hồi (1 người chấm 2 sao, 1 người chấm 5 sao) gây sai lệch mô hình dự báo của hệ thống BI[cite: 462, 463, 464].

---

## 🎯 Giải pháp phân tầng chiến lược (Actionable Recommendations)

### 1. Chuẩn hóa Quy trình Logistics và Đóng gói chuyên biệt
*  **Đối với nhóm Đỏ (Nội thất/Gia dụng lớn/Điện tử):** Ban hành quy định bắt buộc bọc mút xốp chống sốc dày tối thiểu 5cm tại các góc và đóng khung gỗ[cite: 402, 452].  Bắt buộc chuyển hướng các đơn hàng này sang đối tác vận tải chuyên trách hàng nặng có bảo hiểm hư hại[cite: 402, 453, 455].
*  **Đối với nhóm Giao thoa (Sách/Nghệ thuật):** Tập trung vào khâu chống thấm nước bằng cách sử dụng màng co PE bọc kín trước khi đóng hộp carton[cite: 403].

### 2. Tối ưu hóa tốc độ giao hàng chặng cuối (Last-mile Optimization)
*  **Mô hình Kho vệ tinh (Dark Stores / Fulfillment Centers):** Khuyến khích các nhà bán hàng nhóm Xanh (đồ tiêu dùng, điện tử nhỏ) ký gửi hàng tại các kho trung tâm đặt gần đô thị lớn để rút ngắn thời gian giao vận[cite: 404, 460].
*  **Tối ưu thuật toán định tuyến:** Cải tiến hệ thống MIS điều phối shipper, ưu tiên gom đơn theo tuyến phố để giữ chặt thời gian giao hàng dưới 7 ngày ("vùng an toàn")[cite: 461].

### 3. Hệ thống hóa cơ chế thu thập dữ liệu Review đầu vào
*  **Gamification kích thích phản hồi:** Tự động gửi thông báo tặng xu thưởng/voucher (giảm 5%) ngay khi khách hoàn thành chấm điểm nhằm xóa bỏ tình trạng "im lặng dữ liệu" gây nhiễu mô hình[cite: 464, 466].
*  **Chuẩn hóa cấu trúc dữ liệu:** Tách biểu mẫu đánh giá trên hệ thống MIS thành 3 mục độc lập: *(1) Chất lượng sản phẩm, (2) Tốc độ giao hàng, (3) Thái độ shipper*[cite: 467].  Giúp thuật toán BI tự động phân loại chính xác nguyên nhân gây giảm sút điểm số[cite: 468].

---

## 🛠️ Công nghệ & Phương pháp sử dụng
*  **Data Analytics & BI:** Drill-down Analysis (Khoan sâu dữ liệu), Phân tích xu hướng (Trend Analysis), Nhận diện điểm nhiễu (Anomaly Detection)[cite: 303].
*  **Hệ thống ứng dụng:** Định hướng tối ưu hóa cấu trúc dữ liệu và thuật toán trên hệ thống MIS / BI Dashboard[cite: 303, 464, 467].

---
*Báo cáo được thực hiện dựa trên dữ liệu vận hành thực tế từ hệ thống E-commerce Brazil (Olist).*