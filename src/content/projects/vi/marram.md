---
title: "Marram - Design System"
role: "Lead Product Designer"
year: "2025"
summary: "Design system dùng chung cho nhiều dự án, dựng cho một team design trước đó chưa từng làm việc với design system. Mỗi dự án có màu sắc riêng mà không phải sửa component."
cover: "/projects/marram/cover.jpg"
facts:
  Năm: "2025"
  Thời gian: "6 tuần"
  Vai trò: "Lead Product Designer"
  GitHub: "https://github.com/nguucode/marram"
  Storybook: "https://marram.ontheshore.biz/storybook/"
  Figma: "https://www.figma.com/community/file/1703248516247985173/marram-design-system"
order: 1
draft: false
---

Công ty cũ của tôi nhận làm nhiều dự án, nhưng team design chưa hề có design system. Dự án nào các bạn cũng ngồi vẽ lại từ đầu, từ cái nút bấm cho đến cả bảng dữ liệu. Design system là gì, gồm những gì, các bạn còn chưa nắm được, nói gì đến chuyện đem một bộ áp dụng cho nhiều dự án. Tôi xây dựng Marram để giải quyết hai vấn đề đó.

## Dự án nào cũng vẽ lại từ đầu

Dự án nào cũng khởi đầu bằng một file trống. Cần nút thì vẽ nút, cần ô chọn ngày thì vẽ ô chọn ngày, ai phụ trách màn hình nào thì tự vẽ cho màn hình nấy. Thành ra cùng một cái nút mà mỗi file một kiểu, developer mở trúng file nào thì code theo file đó. Mỗi lần khách hàng muốn chỉnh sửa, cả team không ai dám chắc mình đã sửa hết các màn hình liên quan hay chưa.

Trong team cũng chưa ai từng làm việc với design system. Một design system gồm những phần nào, phần nào phải có trước, phần nào xây trên phần nào, các bạn đều mơ hồ. Có muốn bắt tay vào làm cũng chẳng biết bắt đầu từ đâu.

## Không phải dự án nào cũng đều giống nhau

Mỗi dự án lại có một nhận diện riêng. Màu thương hiệu khác nhau đã đành, khách hàng này chuộng góc vuông vức, khách hàng kia lại thích bo tròn mềm mại. Bộ component vẽ cho dự án này mang sang dự án khác là không dùng được nữa. Còn nếu dự án nào cũng phải vẽ riêng một bộ thì có design system cũng bằng thừa.

<figure class="shot">
  <img src="/projects/marram/rieng.vi.svg" alt="Sơ đồ so sánh ba dự án theo bốn thứ. Màu thương hiệu: xanh dương, xanh lục, tím. Tông xám: xám trung tính, xám ấm, xám lạnh. Bo góc: bo nhẹ, bo tròn, vuông vức. Giao diện: sáng, sáng, tối." loading="lazy" />
  <figcaption>Bốn thứ mỗi dự án có riêng: màu thương hiệu, tông xám, bo góc và giao diện sáng hay tối.</figcaption>
</figure>

## Để giải quyết vấn đề này, tôi cần...

Tôi đặt ra hai yêu cầu cho Marram. Một người chưa biết gì về design system, mở ra vẫn phải hiểu được nó gồm những gì và tìm được ngay thứ mình cần. Cả công ty chỉ dùng chung một bộ component, dự án nào cần màu sắc hay kiểu dáng riêng thì tuỳ chỉnh được mà không phải đụng vào component.

Designer làm việc trên Figma, developer làm việc trên code. Vì vậy Figma tổ chức ra sao thì code cũng phải tổ chức y như vậy.

<figure class="shot">
  <img src="/projects/marram/cau-truc.vi.svg" alt="Sơ đồ cấu trúc của Marram, ba lớp xếp chồng. Dưới cùng là Foundations: Color, Typography, Spacing, Sizing, Radius, Elevation, Motion, Focus, Layering, Breakpoints, Cursors, Icons. Ở giữa là Token: tên gọi theo công dụng, trỏ về giá trị trong Foundations. Trên cùng là Components, chia nhóm: Atomic Elements, Buttons, Controls, Inputs, Data Display, Navigation, Notifications, Overlays, Loaders, States, Charts. Bên phải là Theme, gồm màu chủ đạo, tông xám, sáng tối, bo góc, đổi token theo từng dự án." loading="lazy" />
  <figcaption>Cấu trúc của Marram: Foundations ở dưới, token ở giữa, Components ở trên; Theme đổi token theo từng dự án.</figcaption>
</figure>

## Foundations và Components

Tôi chia Marram thành hai tầng. Foundations là tầng nền móng, gồm màu sắc, kiểu chữ, khoảng cách, bo góc và đổ bóng. Components là tầng nằm trên, gồm nút bấm, ô nhập liệu, bảng, thông báo cùng nhiều thành phần khác, tôi gom thành từng nhóm theo công dụng. Component nào cũng xây từ những gì có sẵn trong Foundations.

Cách chia này thống nhất ở cả ba nơi team làm việc hằng ngày: tài liệu trên Storybook, thư mục code và file Figma.

Marram áp dụng nguyên lý design token. Lấy màu sắc làm ví dụ. Bảng màu gốc chỉ gồm các dải màu chạy từ nhạt đến đậm, chưa cho biết màu nào dùng vào việc gì. Phần đó do token đảm nhận. Mỗi token mang tên đúng công dụng của nó, chẳng hạn màu nền của nút chính hay màu viền của ô đang nhập, rồi trỏ về một màu trong bảng màu gốc. Component chỉ dùng token, tuyệt đối không lấy màu trực tiếp từ bảng màu gốc.

<figure class="shot">
  <img src="/projects/marram/token.vi.svg?v=2" alt="Sơ đồ ba cột nối nhau bằng mũi tên. Component gồm một nút bấm và một ô nhập liệu, dùng token. Token mang tên công dụng: màu nền của nút chính, màu viền của ô đang nhập, và trỏ về một màu trong bảng màu gốc. Đường đứt nét màu đỏ ghi: component không lấy màu trực tiếp từ bảng màu gốc." loading="lazy" />
  <figcaption>Component dùng token, token trỏ về một màu trong bảng màu gốc.</figcaption>
</figure>

Để quy tắc này được tuân thủ, tôi giao luôn cho công cụ kiểm soát. Trong Figma, bảng màu gốc bị ẩn khỏi bảng chọn màu, designer mở ra chỉ thấy token. Trong code, component cũng chỉ được phép gọi token.

Với người mới, tài liệu đã vạch sẵn trình tự đọc: bắt đầu từ trang Overview của Foundations, đọc hết Foundations rồi mới chuyển sang Components. Trang của component nào cũng trình bày theo ba phần:

- Overview: giới thiệu component và công dụng của nó.
- Specs: hình vẽ từng bộ phận, có đánh số, kèm kích thước và màu sắc.
- Guidelines: khi nào nên dùng, khi nào không nên.

Figma cũng trình bày đúng theo ba phần này. Đọc quen một component rồi thì đọc component nào cũng nhanh.

<figure class="shot">
  <img src="/projects/marram/trang-component.jpg" alt="Trang Button trong file Figma của Marram. Bên trái là toàn bộ biến thể của nút. Ở giữa là phần Specs với hình vẽ các bộ phận có đánh số và các bảng kích thước, màu sắc. Bên phải là phần Guidelines với mục khi nào nên dùng, khi nào không, ví dụ nên và không nên, và ghi chú về accessibility." loading="lazy" />
  <figcaption>Trang Button trong Figma: các biến thể của nút, bên cạnh là Specs và Guidelines.</figcaption>
</figure>

## Một design system, Mọi dự án

Vì component chỉ dùng token, muốn một dự án có màu sắc riêng, tôi chỉ cần cho token của dự án đó trỏ sang một màu khác. Component vẫn giữ nguyên, không phải sửa gì.

Mọi tuỳ chỉnh đều thực hiện qua Theme. Mỗi dự án thiết lập trong Theme màu chủ đạo, tông xám, giao diện sáng hay tối và độ bo góc. Thiết lập xong, toàn bộ component của dự án tự thay đổi theo. Nếu một khu vực trong ứng dụng cần màu sắc khác với phần còn lại, chỉ việc đặt thêm một Theme cho riêng khu vực đó.

<figure class="shot">
  <img src="/projects/marram/ba-theme.jpg?v=2" alt="Cùng một nhóm component gồm tab, nút chọn, ô chọn, công tắc, ô nhập liệu và nút Save, hiển thị dưới ba Theme. Theme thứ nhất màu xanh dương, góc bo vừa. Theme thứ hai màu xanh lục, góc bo tròn. Theme thứ ba màu tím trên giao diện tối, góc vuông." loading="lazy" />
  <figcaption>Cùng một nhóm component dưới ba Theme, khác nhau ở màu chủ đạo, tông xám, độ bo góc và giao diện sáng tối.</figcaption>
</figure>

Màu chủ đạo do từng dự án tự chọn, nên tôi không thể kiểm tra trước từng màu xem chữ đặt lên có dễ đọc hay không. Tôi giao việc này cho máy. Toàn bộ màu sắc của Marram được lưu trong một bộ file gốc. Từ bộ file đó, một chương trình tự động tạo ra bảng màu cho code và bộ biến màu cho Figma, nhờ vậy hai bên luôn khớp nhau. Chương trình còn đo độ tương phản của từng màu chủ đạo với chữ trắng và chữ đen, rồi chọn ra cặp màu nền và màu chữ đủ tương phản để dễ đọc. Màu nào không tìm được cặp đạt yêu cầu, chương trình sẽ báo lỗi và dừng lại.

<figure class="shot">
  <img src="/projects/marram/nguon-mau.vi.svg?v=2" alt="Sơ đồ quy trình. Bộ file gốc chứa toàn bộ màu sắc của Marram. Một chương trình đọc bộ file ấy, tạo bảng màu, đo độ tương phản và chọn màu chữ dễ đọc, rồi tạo ra bảng màu cho code và bộ biến màu cho Figma, hai bên luôn khớp nhau. Màu không đủ tương phản thì chương trình báo lỗi và dừng lại." loading="lazy" />
  <figcaption>Một bộ file gốc tạo ra bảng màu cho code và bộ biến màu cho Figma.</figcaption>
</figure>

## Cả team làm trên một design system (và các biến thể nhỏ hơn)

Cả team design chuyển sang sử dụng Marram. Nút bấm, ô chọn ngày, bảng dữ liệu, mỗi thứ chỉ còn duy nhất một phiên bản. Designer cần gì thì lấy ra dùng, không ai phải vẽ lại, nên màn hình của người này đặt cạnh màn hình của người kia vẫn liền mạch như cùng một người làm. Developer không còn phải băn khoăn file nào mới là bản đúng, vì Figma và code dùng chung một cách gọi tên.

Khi khách hàng muốn chỉnh sửa, team chỉ sửa ở một nơi, tất cả màn hình dùng component đó tự cập nhật theo.

Dự án mới không còn khởi đầu bằng một file trống. Team lấy bộ component có sẵn, thiết lập Theme cho dự án là xong phần màu sắc và kiểu dáng. Người mới vào team chỉ cần đọc tài liệu từ Foundations đến Components là nắm được design system gồm những gì.
