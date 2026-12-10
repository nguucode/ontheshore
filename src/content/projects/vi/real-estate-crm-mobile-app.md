---
title: "Real-estate CRM Mobile App"
role: "Senior Product Designer"
year: "2026"
cover: "/projects/real-estate-crm-mobile-app/cover.jpg"
summary: "App CRM trên điện thoại cho sales bất động sản sơ cấp ở Việt Nam: nhận lead, xem bảng hàng, tính trả góp, tạo phiếu quan tâm. Flutter theo iOS 27, có bản web."
facts:
  Năm: "2026"
  Thời gian: "2 tuần"
  Vai trò: "Product, BA, design"
  Team: "Tôi, cùng agent AI viết code"
  Nền tảng: "Flutter, iOS 27: iPhone, iPad, iPhone Duo"
  Dữ liệu: "Dữ liệu mẫu, không có backend"
  Demo: "https://re.ontheshore.biz"
  Figma: "https://www.figma.com/design/0sQH0JaUfSFxtl4ZvvyJ0t/Real-estate-Sale-Mobile-App"
order: 2
draft: false
---

Sales bất động sản sơ cấp làm việc gần như cả ngày ngoài văn phòng: ở nhà mẫu, ở sự kiện mở bán, ở quán cà phê với khách. Máy tính để ở công ty, còn thứ luôn trong tay là chiếc điện thoại. Tôi muốn thử xem một sales chỉ cần mở điện thoại thì có chăm khách và tư vấn được trọn vẹn hay không, từ lúc nhận lead đến lúc khách ký hợp đồng mua bán.

Dự án làm một mình trong hai tuần, bắt đầu ngày 28/11/2026. Tôi viết spec, quyết nghiệp vụ và thiết kế; agent AI viết phần lớn code Flutter theo spec ấy, tôi duyệt từng thay đổi. App chỉ có front-end và dữ liệu mẫu, không có backend, không đăng nhập thật.

## Nghiệp vụ trước màn hình

Trước khi vẽ gì, tôi cho chạy một đợt research về luồng giao dịch sơ cấp ở Việt Nam: lead đi từ đâu đến, công ty phân bổ lead cho sales ra sao, ngân hàng cho vay mua nhà dự án theo điều kiện nào (tôi lấy gói của Techcombank làm mẫu), và Luật Kinh doanh bất động sản 2023 cho phép thu tiền ở bước nào. Đọc xong, tôi chốt tám quyết định trong một buổi, rồi viết spec v0.1 gồm phạm vi, kiến trúc thông tin, data model, máy trạng thái cho lead, căn hộ và phiếu quan tâm, cùng công thức tính trả góp.

Vài quyết định trong số đó định hình cả app. Lead hệ thống giao có 15 phút để nhận, quá hạn thì chuyển cho người khác, nên màn đầu tiên phải cho sales thấy đồng hồ đang chạy. Phiếu quan tâm không thu tiền, chỉ ghi nhận nguyện vọng của khách với một căn hoặc một sự kiện mở bán. Một lead chỉ thành khách khi ký hợp đồng mua bán; đã đặt cọc vẫn còn là lead, vì cọc còn có thể huỷ. KPI chỉ giữ hai chỉ số chính là số khách chốt căn và doanh số, phần còn lại xếp xuống dưới.

## Năm tab

App có năm tab: Hôm nay, Khách, Dự án, Tin nhắn và KPI. Hôm nay trả lời câu hỏi "giờ phải làm gì trước": lead chờ nhận kèm đồng hồ đếm ngược, việc trong ngày, KPI tóm tắt và phiếu đang chờ duyệt. Khách gộp lead và khách đã mua vào một danh sách có ô tìm kiếm, vì sales tìm người theo tên hoặc số điện thoại chứ ít khi theo trạng thái. Dự án đi từ danh sách xuống chi tiết dự án, bảng hàng theo toà và tầng, rồi đến từng căn. Tin nhắn cho sales gửi thẳng thẻ căn, bảng trả góp hay phiếu quan tâm vào hội thoại với khách.

Các công cụ dùng ở nhiều nơi mở dạng sheet: tính trả góp, tạo phiếu quan tâm, yêu cầu dịch vụ giấy tờ và thêm lead. Tính trả góp mở từ chi tiết căn thì điền sẵn giá căn và gói vay của dự án.

## Luật nằm trong app

Phần tôi dành nhiều thời gian nhất là đưa luật vào chính các thao tác, để sales khỏi phải nhớ. Điều 23 Luật Kinh doanh bất động sản 2023 chỉ cho thu cọc khi dự án đã đủ điều kiện kinh doanh. Vì thế với dự án chưa đủ điều kiện, app không cho tạo phiếu quan tâm căn, chỉ cho đăng ký sự kiện mở bán, kèm một dòng giải thích lý do.

Bảng hàng cũng có luật riêng. Chỉ căn còn trống mới tạo phiếu được. Một căn không thể bị hai lead cùng cọc: khi sales chuyển lead sang "Đã cọc", app chỉ lấy căn khách quan tâm mà còn trống, không còn căn nào thì từ chối và báo lý do. Lead đã cọc đổi sang trạng thái khác trước khi ký hợp đồng thì căn trở về còn trống.

Máy tính trả góp theo giới hạn của ngân hàng: vay để ở tối đa 80% giá trị, vay tích sản 75%, thời hạn và ân hạn gốc cũng có trần riêng. Gói vay của dự án chỉ được siết chặt hơn giới hạn của ngân hàng, không được nới ra. Lãi suất sau ưu đãi là giả định để demo, vì ngân hàng không công bố con số này.

## Một app, ba khung máy

App dựng theo hướng dẫn thiết kế iOS 27, chạy được trên iPhone, iPad và iPhone Duo, máy gập có màn ngoài và màn trong. Trên iPad, danh sách nằm cạnh chi tiết. Trên iPhone Duo, tôi theo bộ kit iOS 27 của Apple: thanh trên bỏ hẳn, mọi nút của trang và tab bar dồn vào một cột dọc bên phải, mỗi nút một hình tròn 48pt. Quyết định này kéo theo việc rà lại mọi trang, vì nút Lưu, nút Quay lại hay thông báo toast trước đây đều giả định có thanh trên và thanh dưới.

Bản web trên re.ontheshore.biz đặt app trong một khung thiết bị, có nút đổi iPhone, iPad, iPhone Duo, đổi Sáng và Tối, đổi tiếng Việt và tiếng Anh. Ảnh dự án và nhà mẫu là ảnh có giấy phép mở, ghi rõ tác giả; tôi không dùng ảnh quảng cáo của chủ đầu tư.

## Cách làm với AI

Agent viết code nhanh hơn tôi đọc, nên tôi dựa vào các bước kiểm hơn là vào trí nhớ của mình. Mỗi phần giao diện làm xong được review theo DESIGN.md của dự án ba lượt, review rồi sửa rồi review lại, trước khi coi là xong. Sau mỗi đợt lớn tôi cho một agent khác audit toàn bộ repo rồi tự kiểm lại từng phát hiện; hai đợt audit đầu tìm ra 22 lỗi, trong đó có lỗi để hai lead cùng cọc một căn trong dữ liệu mẫu. Bộ test hiện có 103 test, gồm cả test bấm qua cả năm tab.

Có những thứ chỉ thấy khi chạy trên máy. Trên iOS simulator, bàn phím đẩy tab bar nổi lên nằm giữa ô nhập và bàn phím, nút quay lại của hội thoại ghi sai tên tab khi mở từ Khách. Các lỗi ấy không lộ ra trên bản web.

## Demo

Bản chạy thử ở [re.ontheshore.biz](https://re.ontheshore.biz). Toàn bộ khách, dự án và căn hộ trong app là dữ liệu mẫu.
