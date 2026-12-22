---
title: "Real-estate CRM Mobile App"
role: "Senior Product Designer"
year: "2025"
cover: "/projects/real-estate-crm-mobile-app/cover.jpg"
summary: "App CRM trên điện thoại cho sales bất động sản sơ cấp. Lead trước chia bằng file Excel, nay về thẳng điện thoại: sales chạm một lần là nhận, công ty biết ngay ai đã nhận."
facts:
  Năm: "2025"
  Thời gian: "1 năm"
  Vai trò: "Senior Product Designer"
  Nền tảng: "Phone, Tablet"
  Prototype: "https://re.ontheshore.biz"
  Figma: "https://www.figma.com/design/0sQH0JaUfSFxtl4ZvvyJ0t/Real-estate-Sale-Mobile-App"
order: 2
draft: false
---

Ở dự án bất động sản này, trước khi có app, lead được chia bằng file Excel. Quản lý chia lead theo quy định của công ty, rồi nhắn cho mỗi sales một file danh sách khách phải gọi. Cách ấy có hai cái dở: sales nhận lead chậm, còn công ty thì không biết chắc lead nào đã có người nhận.

## Những file Excel không đồng bộ

Sales bất động sản sơ cấp ít khi ngồi một chỗ. Cả ngày họ ở ngoài, khi thì trực nhà mẫu, khi thì chạy sự kiện mở bán, khi thì ngồi cà phê với khách. Thứ theo họ suốt ngày chỉ có chiếc điện thoại. Mà đang dở câu chuyện với khách, điện thoại báo có một file Excel thì mấy ai mở ra xem ngay. Có mở thì bảng tính trên màn hình bé cũng khó đọc. Lead vì thế nằm chờ trong tin nhắn cho tới lúc sales rảnh tay.

Phía công ty còn bí hơn. File gửi đi rồi thì mỗi người giữ một bản, ai ghi gì vào bản của mình thì chỉ người ấy biết. Quản lý không nhìn thấy sales đã mở file chưa, đã nhận lead nào, đã gọi cho ai. Muốn biết chỉ còn cách nhắn hỏi từng người.

## Chi nhánh nào cũng để rơi khoảng hai phần ba số lead

Lead chia xuống rồi bị sót, mà không ai biết sót ở tay người nào để lấy lại giao cho người khác.

Nhìn vào đó, tôi gom bài toán lại còn hai việc. Sales phải nhận được lead ngay trên điện thoại. Và công ty phải biết chắc lead nào đã có người nhận.

Muốn vậy thì việc nhận lead phải diễn ra trong app và có giờ giấc hẳn hoi: mỗi đợt lead giao xuống đều có hạn nhận, quá hạn mà sales chưa trả lời thì lead chuyển sang người khác. Lead lại hay về đúng lúc sales đang tiếp khách, nên màn hình đầu tiên phải cho họ biết ngay bốn điều, chỉ bằng một cái liếc mắt:

- Có bao nhiêu lead mới.
- Trong đó mấy lead nóng.
- Lead thuộc dự án nào.
- Còn bao lâu thì hết hạn nhận.

## Ba cách bày lead chờ nhận

Cả nhóm đưa ra ba cách rồi ngồi lại cân từng cách. Thước đo chỉ có một câu hỏi: đang tiếp khách, sales phải chạm mấy lần mới nhận xong lead?

- **Từng lead một.** Lead nào cũng có một dòng riêng, một đồng hồ đếm ngược riêng và hai nút Nhận, Từ chối.
- **Ba lead gấp nhất.** Màn Hôm nay chỉ báo tổng số lead đang chờ và đưa lên ba lead sắp hết hạn. Muốn xem số còn lại thì vào trang Xem tất cả.
- **Một chạm nhận hết.** Tất cả lead mới gom vào một thông báo, chung một đồng hồ, bên dưới là hai nút Từ chối và Nhận tất cả.

<figure class="shot">
  <img src="/projects/real-estate-crm-mobile-app/ba-cach.vi.png" alt="Ba màn hình đặt cạnh nhau. Từng lead một: mỗi lead một dòng có đồng hồ và hai nút. Ba lead gấp nhất: tổng số lead và ba dòng có nút Nhận. Một chạm nhận hết: một thông báo tám lead mới với hai nút Từ chối và Nhận tất cả." loading="lazy" />
  <figcaption>Cùng tám lead mới, bày theo ba cách: từng lead, ba lead gấp nhất, một thông báo.</figcaption>
</figure>

## Hai cách đầu vướng cùng một chỗ

Cách thứ nhất nhìn trên giấy thì rõ ràng, lead nào ra lead ấy. Nhưng một sales có thể được giao hơn mười lead một ngày. Mười lead là mười dòng, mười cái đồng hồ cùng chạy, mười lần bấm Nhận, trong lúc khách đang ngồi ngay trước mặt.

<figure class="shot">
  <img src="/projects/real-estate-crm-mobile-app/cach-1.vi.png" alt="Cách từng lead một. Ưu điểm: thấy rõ từng lead, nhận hay từ chối riêng từng lead. Nhược điểm: mười đồng hồ chạy cùng lúc, mười lead là mười lần chạm, danh sách dài đẩy các mục khác xuống dưới." loading="lazy" />
  <figcaption>Từng lead một: rõ và chọn được từng lead, đổi lại mỗi lead một lần chạm.</figcaption>
</figure>

Cách thứ hai gọn mắt hơn hẳn. Có điều sales vẫn phải duyệt từng lead, y như cách thứ nhất, chỉ là ít dòng hơn. Màn hình chỉ có ba dòng còn dễ gây hiểu lầm: sales tưởng mình chỉ có ba lead, còn số lead ở trang sau thì dễ bị bỏ quên.

<figure class="shot">
  <img src="/projects/real-estate-crm-mobile-app/cach-2.vi.png" alt="Cách ba lead gấp nhất. Ưu điểm: tám lead chỉ chiếm một thẻ, lead sắp hết hạn nằm trên cùng. Nhược điểm: vẫn phải bấm Nhận cho từng lead, dễ tưởng mình chỉ có ba lead, lead thứ tư trở đi nằm ở trang khác." loading="lazy" />
  <figcaption>Ba lead gấp nhất: màn hình gọn, nhưng vẫn nhận từng lead và khuất lead thứ tư.</figcaption>
</figure>

Ngồi so hai cách, chúng tôi mới nhận ra cả hai cùng dựa trên một giả định, rằng sales là người chọn lead. Thực tế thì ngược lại. Lead đã được hệ thống chia sẵn theo quy định của công ty, phần của ai người nấy nhận, nhận xong là đi chăm khách. Sales đâu cần ngồi chọn.

Cách thứ ba đi thẳng từ chỗ đó: đã chia sẵn rồi thì nhận chỉ cần một lần chạm. Cách này nhanh, đổi lại sales không còn quyền lựa từng lead, đã nhận là nhận hết, đã từ chối là trả lại hết cho hệ thống.

<figure class="shot">
  <img src="/projects/real-estate-crm-mobile-app/cach-3.vi.png" alt="Cách một chạm nhận hết. Ưu điểm: một đồng hồ và một hạn nhận chung, một lần chạm cho mọi lead, đúng cách công ty đang chia lead. Nhược điểm: không chọn được từng lead, không thấy tên từng lead trước khi nhận." loading="lazy" />
  <figcaption>Một chạm nhận hết: một hạn, một lần chạm, đổi lại không chọn được từng lead.</figcaption>
</figure>

Chúng tôi chấp nhận để sales mất quyền lựa từng lead, và chọn cách thứ ba.

## Tỉ lệ nhận phân bổ 100%, không còn sót lead

Bây giờ sales mở app là thấy ngay một thông báo ở đầu màn Hôm nay: có bao nhiêu lead mới sắp về tay mình, trong đó mấy lead nóng, thuộc dự án nào, còn bao lâu thì hết hạn. Bên dưới là hai nút Từ chối và Nhận tất cả. Bấm Nhận tất cả, toàn bộ lead vào thẳng danh sách khách với trạng thái Mới, sales quay lại tiếp khách.

Phía công ty, mọi lần nhận hay từ chối đều được ghi lên hệ thống ngay lúc sales bấm, nên quản lý biết lead nào đang ở tay ai mà khỏi phải nhắn hỏi từng người. Lead bị từ chối hoặc quá hạn thì hệ thống chuyển cho người khác, rốt cuộc lead nào cũng có người nhận.

<figure class="shot">
  <img src="/projects/real-estate-crm-mobile-app/ket-qua-iphone-2.vi.jpg" alt="Ba màn hình của app đặt cạnh nhau. Màn thứ nhất: thông báo 8 lead mới sẽ được phân bổ, kèm hai nút Từ chối và Nhận tất cả. Màn thứ hai: sau khi nhận, hiện dòng Đã nhận 8 lead. Màn thứ ba: danh sách lý do từ chối gồm Đang quá tải, Ngoài khu vực phụ trách, Không phù hợp dự án." loading="lazy" />
  <figcaption>Từ trái sang: thông báo lead mới, nhận thành công, chọn lý do khi từ chối.</figcaption>
</figure>

## Những màn hình khác

<div class="gallery" tabindex="0" role="region" aria-label="Những màn hình khác, cuộn ngang">
  <figure class="shot">
    <a href="/projects/real-estate-crm-mobile-app/man-hinh-1.vi.jpg"><img src="/projects/real-estate-crm-mobile-app/man-hinh-1.vi.jpg" alt="Ba màn hình của app. Danh sách khách hàng, hồ sơ của một lead, và danh sách trạng thái để đổi cho lead đó." loading="lazy" /></a>
    <figcaption>1 / 5 · Khách hàng: danh sách, hồ sơ một lead, đổi trạng thái lead</figcaption>
  </figure>
  <figure class="shot">
    <a href="/projects/real-estate-crm-mobile-app/man-hinh-2.vi.jpg"><img src="/projects/real-estate-crm-mobile-app/man-hinh-2.vi.jpg" alt="Ba màn hình của app. Danh sách dự án, trang chi tiết một dự án đang mở bán, và bảng hàng xếp theo toà và tầng." loading="lazy" /></a>
    <figcaption>2 / 5 · Dự án: danh sách, chi tiết dự án, bảng hàng theo toà và tầng</figcaption>
  </figure>
  <figure class="shot">
    <a href="/projects/real-estate-crm-mobile-app/man-hinh-3.vi.jpg"><img src="/projects/real-estate-crm-mobile-app/man-hinh-3.vi.jpg" alt="Ba màn hình của app. Trang chi tiết một căn hộ, bảng tính trả góp, và mẫu tạo phiếu quan tâm." loading="lazy" /></a>
    <figcaption>3 / 5 · Căn hộ: chi tiết căn, tính trả góp, tạo phiếu quan tâm</figcaption>
  </figure>
  <figure class="shot">
    <a href="/projects/real-estate-crm-mobile-app/man-hinh-4.vi.jpg"><img src="/projects/real-estate-crm-mobile-app/man-hinh-4.vi.jpg" alt="Ba màn hình của app. Danh sách tin nhắn, một hội thoại với khách, và mẫu thêm lead mới." loading="lazy" /></a>
    <figcaption>4 / 5 · Liên lạc: danh sách tin nhắn, hội thoại với khách, thêm lead mới</figcaption>
  </figure>
  <figure class="shot">
    <a href="/projects/real-estate-crm-mobile-app/man-hinh-5.vi.jpg"><img src="/projects/real-estate-crm-mobile-app/man-hinh-5.vi.jpg" alt="Ba màn hình của app. Lịch hẹn theo tuần, trang tài khoản của sales, và KPI tháng." loading="lazy" /></a>
    <figcaption>5 / 5 · Theo dõi: lịch hẹn, tài khoản của sales, KPI tháng</figcaption>
  </figure>
</div>
