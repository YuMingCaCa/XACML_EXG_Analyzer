XACML EXG Analyzer - v5.9 Final Stability

A Graph-Based Framework for Explainable Decision Analysis in XACML Access Control Policies

Công cụ này là một trình phân tích chính sách truy cập dựa trên đồ thị, được thiết kế để giải quyết bài toán minh bạch (transparency) trong các hệ thống điều khiển truy cập dựa trên thuộc tính (ABAC) sử dụng chuẩn XACML 3.0. Dự án được xây dựng dựa trên khung lý thuyết của bài báo khoa học nghiên cứu về đồ thị giải thích quyết định (EXG).

🚀 Tính năng cốt lõi (Core Features)

Policy Parsing & Hierarchy Visualization: Tự động đọc và phân tích các cấu trúc chính sách XACML phức tạp bao gồm PolicySet, Policy, và Rule. Hiển thị cấu trúc dưới dạng cây logic trực quan.

EXG Construction (Algorithm 1): Xây dựng đồ thị Evaluation Explanation Graph (EXG) đệ quy, phản ánh chính xác sự phụ thuộc và cơ chế lan truyền quyết định của chính sách.

Backward Traversal Explanation (Algorithm 2): Duyệt ngược đồ thị từ kết quả cuối cùng để xác định đường dẫn nguyên nhân (Explanation Path), chỉ ra Rule chủ đạo (Dominant Rule) gây ra quyết định.

High-Definition Visualizer:

Zoom & Pan: Khả năng kéo trượt và phóng to/thu nhỏ linh hoạt.

Precision Scaling: Khung Node tự động ôm khít nội dung chữ, đảm bảo thẩm mỹ cho các báo cáo nghiên cứu.

Integrated Status Tags: Hiển thị kết quả Permit, Deny, và NotApplicable ngay trên đồ thị với độ tương phản cao.

Experimental Data Export: Lưu trữ kết quả phân tích dưới dạng file .json bao gồm thời gian thực thi (latency), số lượng node và kết quả quyết định để phục vụ thống kê thực nghiệm.

🔬 Cơ sở thuật toán (Theoretical Background)

Công cụ cài đặt hoàn chỉnh hai thuật toán chính từ nghiên cứu:

Algorithm 1 (EXG Construction): Duyệt đệ quy qua các phần tử chính sách, thiết lập các cạnh (edges) dựa trên quan hệ chứa đựng (containment) và thuật toán kết hợp (combining algorithms).

Algorithm 2 (Explanation Extraction): Sau khi có kết quả từ PDP, engine thực hiện duyệt ngược (backward traversal) từ node gốc để lọc ra các nhánh "active" đóng góp vào quyết định cuối cùng.

🛠️ Hướng dẫn sử dụng (How to Use)

Khởi động: Mở file analyzer.html bằng bất kỳ trình duyệt hiện đại nào (Chrome, Edge, Firefox).

Bước 1 - Import XACML: Nhấn nút "1. Import" để tải lên file chính sách XACML (.xml). Cấu trúc sẽ hiện lên ở cột Structure bên trái.

Bước 2 - Cấu hình Request: Nhập các thuộc tính truy vấn (Subject, Resource, Action,...) vào bảng Context Request.

Bước 3 - Phân tích: Nhấn nút "2. Analyze". Đồ thị EXG sẽ được render tự động ở cột giữa.

Bước 4 - Xuất dữ liệu: Nhấn "3. Export Data" để lưu kết quả thực nghiệm về máy tính.

Chế độ Fullscreen: Nhấn nút "Fullscreen" để mở rộng đồ thị ra toàn màn hình, sử dụng nút "Auto-Fit" để căn chỉnh sơ đồ vừa khít khung nhìn.

📁 Cấu trúc dữ liệu Export (JSON Data Structure)

Dữ liệu xuất ra được thiết kế để khớp với các bảng thống kê thực nghiệm (ví dụ: Table 2 trong bài báo):

{
  "dataset": "Tên bộ quy tắc",
  "outcome": "Permit / Deny / NotApplicable",
  "latency": "Thời gian xử lý (ms)",
  "nodes": "Tổng số node trong EXG",
  "dominant_rule": "ID của Rule gây ra quyết định",
  "timestamp": "Thời gian thực hiện"
}


💻 Công nghệ sử dụng (Tech Stack)

Tailwind CSS: Giao diện người dùng hiện đại, đáp ứng tốt trên các kích thước màn hình.

Mermaid.js (v11.12.2): Thư viện render đồ thị mạnh mẽ, hỗ trợ Flowchart phức tạp.

Native DOM Parser: Phân tích XML trực tiếp trên trình duyệt mà không cần Server-side.

JavaScript (ES6+): Xử lý thuật toán duyệt đồ thị và logic lan truyền quyết định.

📌 Lưu ý cho nghiên cứu viên

Để chụp ảnh sơ đồ rõ nhất cho bài báo, hãy sử dụng chế độ Fullscreen và phóng to vào các nhánh Decision Path (được đánh dấu viền đậm).

Chức năng Reset ở bảng thuộc tính giúp xóa nhanh các giá trị cũ để bắt đầu một kịch bản truy vấn mới.

Các file Dataset mẫu (FMS, HACS, SIS) đi kèm đã được tối ưu hóa để hiển thị độ sâu và sự phức tạp của đồ thị EXG.