# 01. Phân loại biến đầu vào theo khả năng can thiệp (Feature Taxonomy & Actionability)

> **Trạng thái:** BẢN ĐỀ XUẤT ĐẦY ĐỦ, cần người hướng dẫn xác nhận (đặc biệt các biến có mức chắc chắn Thấp/Trung bình).
> **Phục vụ:** RQ3 và Actionable Interpretability Gap.
> **Bộ dữ liệu:** Telco Customer Churn (IBM sample), bỏ `customerID` và `Churn`, còn 19 biến đầu vào.
> **Lưu ý:** Phân loại là *quyết định thiết kế* dựa trên lập luận, không phải sự thật khách quan. Xem mục 6 và 7.

---

## 1. Mục đích của tài liệu

SHAP cho biết biến nào ảnh hưởng nhiều đến xác suất churn, nhưng không phải biến quan trọng nào cũng can thiệp được. Nếu biến quan trọng nhất là giới tính hay tuổi, người quản lý không làm gì được với nó. Tài liệu này tách 19 biến thành hai nhóm (can thiệp được / không can thiệp được) để:

1. So sánh "biến quan trọng theo mô hình" với "biến hành động được" (liên hệ Actionable Interpretability Gap, em đối chiếu cách phát biểu trong đề cương).
2. Khai báo biến nào được phép thay đổi, và thay đổi trong phạm vi nào, khi sinh giải thích phản thực (counterfactual) phục vụ RQ3.

## 2. Định nghĩa hai nhóm

| Nhóm | Định nghĩa |
|---|---|
| **Actionable** (can thiệp được) | Biến mà doanh nghiệp có thể đề xuất, cung cấp hoặc điều chỉnh cho khách hàng (gói dịch vụ, hợp đồng, thanh toán, giá) trong khuôn khổ khả thi và công bằng. |
| **Non-actionable** (không can thiệp được) | Biến mô tả đặc điểm nhân khẩu học, lịch sử đã xảy ra hoặc giá trị dẫn xuất từ biến khác. Doanh nghiệp không thể hoặc không nên đề xuất thay đổi. |

## 3. Tiêu chí phân loại (áp dụng lần lượt cho từng biến)

- **C1. Quyền kiểm soát:** doanh nghiệp có thể đề xuất, cung cấp hoặc thay đổi giá trị này cho khách không?
- **C2. Tính khả thi:** thay đổi có thực hiện được trong thời gian hợp lý không?
- **C3. Công bằng và đạo đức:** biến có thuộc nhóm thuộc tính nhạy cảm không?
- **C4. Quan hệ nhân quả:** biến là nguyên nhân độc lập, hay là hệ quả/biến dẫn xuất của biến khác?
- **C5. Ràng buộc phụ thuộc:** thay đổi biến này kéo theo biến nào khác?

**Quy tắc quyết định:**
- C1 hoặc C2 trả lời "không" → **Non-actionable**.
- C3 trả lời "có (nhạy cảm)" → **Non-actionable**, kể cả khi về kỹ thuật đổi được.
- C4 cho thấy biến là dẫn xuất → **Non-actionable** (không chỉnh trực tiếp).
- Còn lại → **Actionable**, kèm ràng buộc theo C5.

## 4. Bảng phân loại 19 biến

Mức chắc chắn: **Cao** = ít tranh cãi; **Trung bình** / **Thấp** = nên bàn lại với người hướng dẫn (xem mục 6).

| # | Biến | Ý nghĩa | Kiểu dữ liệu | Giá trị | Nhóm | Lý do (tiêu chí) | Đòn bẩy kinh doanh / ràng buộc | Mức chắc chắn |
|---|---|---|---|---|---|---|---|---|
| 1 | `gender` | Giới tính | Categorical | Male / Female | **Non-actionable** | C2, C3: thuộc tính nhân khẩu học nhạy cảm, không thể và không nên đề xuất thay đổi | Không có. Chỉ dùng để kiểm tra công bằng | Cao |
| 2 | `SeniorCitizen` | Khách có phải người cao tuổi | Binary | 0 / 1 | **Non-actionable** | C2, C3: tuổi không thay đổi được, thuộc tính nhạy cảm | Không có. Chỉ dùng để phân khúc và kiểm tra công bằng | Cao |
| 3 | `Partner` | Có vợ/chồng hoặc bạn đời | Categorical | Yes / No | **Non-actionable** | C1, C2: sự kiện đời sống riêng của khách | Không có. Có thể dùng để thiết kế phân khúc (ví dụ gói gia đình) | Cao |
| 4 | `Dependents` | Có người phụ thuộc | Categorical | Yes / No | **Non-actionable** | C1, C2: sự kiện đời sống riêng của khách | Không có. Dùng phân khúc | Cao |
| 5 | `tenure` | Số tháng đã gắn bó | Numeric | 0 đến 72 | **Non-actionable** | C1, C2, C4: là lịch sử, chỉ tăng theo thời gian. "Giữ chân lâu hơn" là kết quả mong muốn, không phải hành động | Không chỉnh trực tiếp. Dùng để chọn thời điểm can thiệp (khách mới) | Trung bình |
| 6 | `PhoneService` | Có dịch vụ điện thoại | Categorical | Yes / No | **Actionable** | C1: doanh nghiệp có thể bán hoặc gói kèm dịch vụ | Gói combo. Nếu chuyển sang No thì `MultipleLines` phải là "No phone service" | Trung bình |
| 7 | `MultipleLines` | Có nhiều đường dây | Categorical | No phone service / No / Yes | **Actionable** | C1: có thể đề xuất thêm đường dây | Chỉ đổi Yes/No khi `PhoneService` = Yes | Cao |
| 8 | `InternetService` | Loại dịch vụ internet | Categorical | DSL / Fiber optic / No | **Actionable** | C1, C2: đổi gói là hành động thật nhưng lớn, tốn chi phí và có điều kiện kỹ thuật | Nâng cấp/đổi loại gói. Không đề xuất đổi sang "No" (hủy). Nếu đổi sang No, 6 dịch vụ bổ sung thành "No internet service" | Trung bình |
| 9 | `OnlineSecurity` | Dịch vụ bảo mật trực tuyến | Categorical | Yes / No / No internet service | **Actionable** | C1: có thể dùng thử miễn phí hoặc gói kèm | Chỉ đổi Yes/No khi `InternetService` khác No | Cao |
| 10 | `OnlineBackup` | Dịch vụ sao lưu | Categorical | Yes / No / No internet service | **Actionable** | C1: tương tự | Như dòng 9 | Cao |
| 11 | `DeviceProtection` | Bảo vệ thiết bị | Categorical | Yes / No / No internet service | **Actionable** | C1: tương tự | Như dòng 9 | Cao |
| 12 | `TechSupport` | Hỗ trợ kỹ thuật | Categorical | Yes / No / No internet service | **Actionable** | C1: doanh nghiệp cung cấp trực tiếp | Như dòng 9 | Cao |
| 13 | `StreamingTV` | Dịch vụ truyền hình | Categorical | Yes / No / No internet service | **Actionable** | C1: có thể gói kèm | Như dòng 9 | Cao |
| 14 | `StreamingMovies` | Dịch vụ xem phim | Categorical | Yes / No / No internet service | **Actionable** | C1: có thể gói kèm | Như dòng 9 | Cao |
| 15 | `Contract` | Loại hợp đồng | Categorical | Month-to-month / One year / Two year | **Actionable** | C1: doanh nghiệp đề xuất ưu đãi để chuyển sang hợp đồng dài hạn | Chỉ cho phép đổi sang kỳ hạn dài hơn (tháng → 1 năm → 2 năm). Không đề xuất đổi ngược | Cao |
| 16 | `PaperlessBilling` | Hóa đơn điện tử | Categorical | Yes / No | **Actionable** | C1, C2: thay đổi dễ thực hiện. C4: có thể chỉ là tương quan chứ không phải nguyên nhân thật | Đề xuất chuyển phương thức nhận hóa đơn. Ý nghĩa kinh doanh yếu, cần diễn giải thận trọng | Trung bình |
| 17 | `PaymentMethod` | Phương thức thanh toán | Categorical | Electronic check / Mailed check / Bank transfer (automatic) / Credit card (automatic) | **Actionable** | C1: có thể khuyến khích chuyển sang thanh toán tự động | Cho phép đổi giữa 4 giá trị; ưu tiên hướng tới thanh toán tự động | Cao |
| 18 | `MonthlyCharges` | Phí hàng tháng | Numeric | Số dương (USD) | **Actionable** (có điều kiện) | C1: doanh nghiệp điều chỉnh qua giảm giá hoặc đổi gói. C4: phụ thuộc vào dịch vụ khách đã chọn nên không nên chỉnh độc lập | Chỉ cho giảm trong mức giảm giá tối đa mà doanh nghiệp cho phép; phải nhất quán với bộ dịch vụ. Cách an toàn: coi là hệ quả của các dịch vụ, không chỉnh trực tiếp | Thấp |
| 19 | `TotalCharges` | Tổng tiền đã trả | Numeric | Số dương (USD) | **Non-actionable** | C4: biến dẫn xuất (xấp xỉ `tenure` × `MonthlyCharges`), là tổng đã phát sinh trong quá khứ | Không có. Khi sinh phản thực, tính lại từ các biến khác hoặc giữ cố định | Cao |

**Thống kê:** 6 biến Non-actionable (gender, SeniorCitizen, Partner, Dependents, tenure, TotalCharges), 13 biến Actionable (trong đó MonthlyCharges là có điều kiện).

## 5. Các ràng buộc phụ thuộc giữa biến (cho bước counterfactual)

| Ràng buộc | Nội dung | Cách xử lý khi sinh phản thực |
|---|---|---|
| R1 | `PhoneService` = No thì `MultipleLines` = "No phone service" | Đổi hai biến cùng lúc, không đổi riêng lẻ |
| R2 | `InternetService` = No thì 6 biến dịch vụ bổ sung (`OnlineSecurity`, `OnlineBackup`, `DeviceProtection`, `TechSupport`, `StreamingTV`, `StreamingMovies`) = "No internet service" | Nếu khách không có internet, không đề xuất bật các dịch vụ này |
| R3 | `Contract` chỉ đổi theo hướng dài hạn hơn | Giới hạn miền giá trị theo thứ tự tháng → 1 năm → 2 năm |
| R4 | `MonthlyCharges` phụ thuộc bộ dịch vụ đã chọn | Hoặc cố định, hoặc chỉ cho giảm trong khung giảm giá, và tính nhất quán với dịch vụ |
| R5 | `TotalCharges` ≈ `tenure` × `MonthlyCharges` | Cố định hoặc tính lại, không để thuật toán chỉnh tự do |
| R6 | Biến Non-actionable giữ nguyên (immutable) | Khai báo cố định hoàn toàn |

*Em kiểm tra R1, R2, R5 bằng dữ liệu thật khi làm bước khám phá dữ liệu (ví dụ đếm số dòng vi phạm).*

## 6. Nhật ký quyết định thiết kế (Design Decision Log)

| Biến | Phương án A | Phương án B | Quyết định hiện tại | Lý do | Người xác nhận |
|---|---|---|---|---|---|
| `tenure` | Non-actionable | Actionable (mục tiêu giữ chân) | A | Là lịch sử, không phải hành động; "tăng tenure" chỉ là hệ quả của việc giữ chân | (chờ người hướng dẫn) |
| `MonthlyCharges` | Actionable có điều kiện | Non-actionable (hệ quả của dịch vụ) | A | Giá là đòn bẩy thực tế (giảm giá), nhưng cần ràng buộc | (chờ người hướng dẫn) |
| `InternetService` | Actionable | Non-actionable (dịch vụ lõi) | A | Doanh nghiệp có thể đề xuất đổi gói, nhưng chi phí lớn | (chờ người hướng dẫn) |
| `PhoneService` | Actionable | Non-actionable (dịch vụ lõi) | A | Tương tự InternetService | (chờ người hướng dẫn) |
| `PaperlessBilling` | Actionable | Non-actionable (ít ý nghĩa nhân quả) | A | Đổi được dễ dàng, nhưng cần diễn giải thận trọng | (chờ người hướng dẫn) |

## 7. Kiểm tra độ nhạy (Sensitivity check)

Mục đích: chứng minh kết luận RQ3 không phụ thuộc quá nhiều vào một quyết định chủ quan.

| Kịch bản | Thay đổi so với phân loại gốc | Việc cần làm |
|---|---|---|
| S0 | Phân loại ở mục 4 | Chạy RQ3 làm kết quả chính |
| S1 | Chuyển `MonthlyCharges` sang Non-actionable | Chạy lại, so sánh kết luận |
| S2 | Chuyển `InternetService` và `PhoneService` sang Non-actionable (chỉ giữ add-on) | Chạy lại, so sánh |
| S3 | Chuyển `PaperlessBilling` sang Non-actionable | Chạy lại, so sánh |

Nếu kết luận chính không đổi qua S0-S3, em ghi "kết quả bền vững với cách phân loại". Nếu đổi, em thảo luận vì sao trong phần hạn chế.

## 8. Liên hệ với RQ3 và Actionable Interpretability Gap

- **Với SHAP:** tính tỷ lệ tổng độ quan trọng SHAP thuộc về nhóm Non-actionable so với Actionable, và xem trong top-k biến quan trọng nhất có bao nhiêu biến Actionable. Đây là gợi ý để định lượng khoảng trống; em chọn cách đo khớp với định nghĩa trong đề cương.
- **Với counterfactual:** chỉ cho phép thay đổi biến Actionable, cố định biến Non-actionable, áp dụng ràng buộc R1-R6.
- **Trong luận văn:** bảng ở mục 4 đưa vào phần Methodology; mục 6 và 7 đưa vào phần thảo luận hạn chế.

## 9. Tài liệu tham khảo cho phần này

- Ustun, Spangher & Liu (2019), *Actionable Recourse in Linear Classification*: ý tưởng tách biến bất biến và biến có thể thay đổi.
- Wachter, Mittelstadt & Russell (2017): giải thích phản thực.
- Karimi et al., khảo sát về *algorithmic recourse*: tính khả thi và nhân quả của hành động đề xuất.
- Mothilal et al. (2020), DiCE: khai báo biến được phép thay đổi và khoảng giá trị.
- Oprea & Bâra (2025), JTAER 20(2), 129: phản thực có ràng buộc nghiệp vụ trong churn (đã có trong Zotero).
