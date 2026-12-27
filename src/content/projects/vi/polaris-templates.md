---
title: "Polaris UI Templates - Built for Shopify"
role: "Senior Product Designer"
year: "2025"
summary: "Bộ template giao diện dành cho ứng dụng chạy trong trang quản trị Shopify, giúp team phát triển đáp ứng sẵn yêu cầu thiết kế của huy hiệu Built for Shopify ngay từ đầu."
cover: "/projects/polaris-templates/cover.png"
facts:
  Năm: "2025"
  Thời gian: "6 tháng"
  Vai trò: "Senior Product Designer"
  Figma: "https://www.figma.com/community/file/1717931363910500796"
  Prototype: "https://claude.ai/artifact/4t3Rx6ySNNFuvgf2BpoBAa"
order: 4
draft: false
---

Trên Shopify App Store, những ứng dụng được Shopify đánh giá là đạt chất lượng cao nhất sẽ được gắn huy hiệu Built for Shopify. Ứng dụng có huy hiệu này được xếp hạng cao hơn trong kết quả tìm kiếm, đồng thời còn được Shopify giới thiệu ngay trong trang quản trị của chủ cửa hàng. Vậy một ứng dụng cần đáp ứng những gì để được gắn huy hiệu? Bên cạnh các điều kiện về số lượt cài đặt, điểm đánh giá và tốc độ phản hồi, ứng dụng còn phải vượt qua một loạt yêu cầu về thiết kế, trong đó mỗi yêu cầu lại đi kèm một danh sách các lý do khiến ứng dụng bị từ chối. Trong khi đó, nhiều ứng dụng trên Shopify do những team nhỏ phát triển, có team thậm chí không có designer, và họ thường chỉ mở bản yêu cầu ra xem khi ứng dụng đã hoàn thiện. Tôi xây dựng bộ Polaris UI Templates để một team như vậy có thể bắt đầu công việc từ những màn hình đã đáp ứng sẵn các yêu cầu nói trên.

## Bản yêu cầu chỉ được xem đến khi ứng dụng đã hoàn thiện

Tôi từng thiết kế một ứng dụng phân tích lợi nhuận dành cho chủ cửa hàng Shopify, vì vậy tôi hiểu một team phát triển ứng dụng thường dồn phần lớn công sức vào tính năng. Giao diện được xây dựng dần dần theo từng tính năng, màn hình nào cần đến thành phần gì thì team bổ sung thành phần đó. Phải đến ngày nộp hồ sơ xin huy hiệu, team mới đem ứng dụng ra đối chiếu với bản yêu cầu của Shopify.

Nếu đọc riêng từng dòng, các lý do từ chối đều có vẻ là những chuyện nhỏ nhặt: biểu mẫu có nút lưu riêng thay vì sử dụng thanh lưu thay đổi của trang quản trị, thông báo lỗi tự biến mất sau vài giây, hai banner thông báo nằm sát nhau, màu đỏ được sử dụng cho một nội dung vốn chẳng phải là lỗi, hay trang con thiếu đường dẫn quay về trang cha. Chỉnh sửa một lỗi như vậy thì không có gì khó khăn. Nhưng nếu cùng một lỗi lặp lại trên hai mươi màn hình thì sao? Khi đó, team buộc phải rà soát lại toàn bộ ứng dụng, mà dù đã chỉnh sửa xong, họ vẫn chưa dám chắc là không còn bỏ sót, bởi trước đó mỗi màn hình được xây dựng theo một cách khác nhau.

## Chủ cửa hàng làm việc cả ngày trong trang quản trị

Hãy thử nhìn nhận vấn đề từ phía chủ cửa hàng. Họ làm việc cả ngày trong trang quản trị Shopify, từ xử lý đơn hàng, cập nhật sản phẩm cho đến theo dõi báo cáo, và ứng dụng mà họ cài đặt thêm cũng được mở ra ngay bên trong trang quản trị ấy. Giả sử ứng dụng có thanh điều hướng riêng, nút lưu nằm ở một vị trí khác và bảng dữ liệu hoạt động theo một kiểu khác, chủ cửa hàng sẽ phải làm quen lại từ đầu với cách sử dụng của riêng ứng dụng đó. Mà liệu có cửa hàng nào chỉ cài đặt duy nhất một ứng dụng hay không?

Khi đọc kỹ bản yêu cầu thiết kế của Built for Shopify, tôi nhận thấy phần lớn các yêu cầu đều xuất phát từ chính mong muốn ấy của chủ cửa hàng: mở ứng dụng ra mà vẫn cảm thấy quen thuộc như đang làm việc trong trang quản trị. Những yêu cầu còn lại nhằm ngăn chặn các yếu tố gây phiền hà, chẳng hạn như cửa sổ tự động bật lên khi trang vừa tải xong, đồng hồ đếm ngược thúc giục chủ cửa hàng nâng cấp, hay nội dung quảng cáo không thể tắt đi.

## Hai yêu cầu đối với bộ template

Vậy bộ template cần làm được những gì để các team không còn rơi vào tình trạng nói trên? Từ những điều đã tìm hiểu, tôi đặt ra hai yêu cầu như sau.

- Mỗi yêu cầu của Built for Shopify phải được giải quyết một lần duy nhất ngay trong template, để người xây dựng màn hình mới không cần phải ghi nhớ yêu cầu đó nữa.
- Khi Shopify thay đổi giao diện của trang quản trị, ứng dụng phải tự động thay đổi theo mà team không cần thiết kế lại bất kỳ màn hình nào.

Bên cạnh hai yêu cầu này còn có một ràng buộc mà tôi phải tuân thủ. Polaris, tức design system của Shopify, không cho phép ứng dụng thay đổi màu sắc hay kiểu chữ của component. Thoạt nghe, đây có vẻ là một hạn chế đối với người làm thiết kế. Thế nhưng, một khi màu sắc và kiểu chữ đã do Polaris quyết định, các template chỉ còn khác nhau ở cách sắp xếp bố cục, ở nội dung và ở các trạng thái của màn hình, và tôi tập trung toàn bộ công sức vào ba phần đó.

## Ứng dụng là người thuê trong toà nhà của Shopify

Tôi hình dung ứng dụng giống như một người thuê văn phòng trong toà nhà của Shopify. Hành lang, thang máy và biển chỉ dẫn đều thuộc về toà nhà, còn người thuê chỉ sắp xếp đồ đạc bên trong căn phòng của mình. Vậy hình dung này được áp dụng vào ứng dụng như thế nào? Thanh điều hướng, thanh tiêu đề, thanh lưu thay đổi, hộp thoại và thông báo ngắn đều do trang quản trị hiển thị. Ứng dụng chỉ khai báo nội dung cho những phần này thông qua App Bridge, tức bộ công cụ mà Shopify cung cấp để ứng dụng trao đổi thông tin với trang quản trị. Trong bộ template, không có màn hình nào tự thiết kế lại những phần đó.

Lấy thanh lưu thay đổi làm ví dụ. Khi chủ cửa hàng chỉnh sửa một biểu mẫu mà chưa lưu lại, thanh lưu thay đổi của trang quản trị sẽ tự động xuất hiện ở đầu trang, đúng tại vị trí mà họ vẫn nhìn thấy mỗi khi chỉnh sửa thông tin của một sản phẩm. Nhờ vậy, người xây dựng biểu mẫu mới không cần phải bổ sung thêm bất kỳ nút lưu nào.

Còn ở bên trong căn phòng, mọi nội dung đều được đặt trong các khung chứa của Polaris, và không có màn hình nào tự thiết lập màu sắc hay kiểu chữ riêng. Nhờ cách làm này, mỗi khi Shopify cập nhật giao diện của trang quản trị, ứng dụng cũng tự động thay đổi theo.

<figure class="shot">
  <img src="/projects/polaris-templates/nguoi-thue.vi.svg" alt="Sơ đồ một màn hình ứng dụng nằm trong trang quản trị Shopify: thanh điều hướng, thanh lưu thay đổi, thanh tiêu đề, hộp thoại và thông báo ngắn do trang quản trị hiển thị; phần nội dung ở giữa do ứng dụng sắp xếp bằng component của Polaris" loading="lazy" />
  <figcaption>Phần do trang quản trị hiển thị và phần do ứng dụng sắp xếp.</figcaption>
</figure>

## Kiểu trang nào cũng đi kèm đầy đủ trạng thái

Trang quản trị Shopify sử dụng lặp đi lặp lại một vài kiểu trang, gồm trang chủ, trang danh sách, trang chi tiết và trang thiết lập. Tôi xây dựng template theo đúng bốn kiểu trang này, sau đó bổ sung thêm những kiểu trang mà ứng dụng nào cũng cần đến nhưng Shopify chưa cung cấp mẫu, bao gồm hướng dẫn thiết lập lần đầu, bảng phân tích số liệu, biểu mẫu nhiều bước, chỉnh sửa hàng loạt và trang thông báo lỗi.

Mỗi template đều đi kèm đầy đủ các trạng thái như chưa có dữ liệu, đang tải dữ liệu và xảy ra lỗi. Vì sao tôi phải xây dựng sẵn cả các trạng thái này? Bởi vì có nhiều lý do từ chối rơi đúng vào những thời điểm màn hình không ở trạng thái bình thường, mà trang chủ là một ví dụ điển hình. Shopify yêu cầu trang chủ phải cho biết tình trạng hoạt động của ứng dụng và phải hiển thị số liệu. Phần hướng dẫn thiết lập phải đóng lại được sau khi chủ cửa hàng đã hoàn tất các bước, và sau khi phần này được đóng lại, trang chủ không được phép chỉ còn lại những nội dung tĩnh. Template trang chủ đã được sắp xếp sẵn theo đúng thứ tự đó: cảnh báo cần xử lý nằm trên cùng, tiếp theo là phần hướng dẫn thiết lập, và bên dưới là các số liệu chính.

<div class="gallery" tabindex="0" role="region" aria-label="Trang chủ ở ba trạng thái, cuộn ngang">
  <figure class="shot">
    <a href="/projects/polaris-templates/home-first-run.jpg"><img src="/projects/polaris-templates/home-first-run.jpg" alt="Trang chủ trong lần đầu sử dụng: phần hướng dẫn thiết lập gồm bốn bước chưa hoàn tất, các ô số liệu ghi chưa có dữ liệu" loading="lazy" /></a>
    <figcaption>1 / 3 · Lần đầu sử dụng: hướng dẫn thiết lập nằm trên cùng, số liệu chưa có dữ liệu</figcaption>
  </figure>
  <figure class="shot">
    <a href="/projects/polaris-templates/home-syncing.jpg"><img src="/projects/polaris-templates/home-syncing.jpg" alt="Trang chủ khi ứng dụng đang đồng bộ dữ liệu đơn hàng từ cửa hàng" loading="lazy" /></a>
    <figcaption>2 / 3 · Đang đồng bộ dữ liệu</figcaption>
  </figure>
  <figure class="shot">
    <a href="/projects/polaris-templates/home.jpg"><img src="/projects/polaris-templates/home.jpg" alt="Trang chủ ở trạng thái bình thường với các số liệu chính của ba mươi ngày gần nhất" loading="lazy" /></a>
    <figcaption>3 / 3 · Bình thường: các số liệu chính của ba mươi ngày gần nhất</figcaption>
  </figure>
</div>

## Màu đỏ chỉ dành cho lỗi

Ứng dụng mẫu mà tôi xây dựng là một ứng dụng phân tích lợi nhuận. Khi nhắc đến lợi nhuận, hẳn ai cũng nghĩ ngay rằng khoản lãi thì hiển thị bằng màu xanh, còn khoản lỗ thì hiển thị bằng màu đỏ. Thế nhưng, Built for Shopify chỉ cho phép sử dụng màu đỏ cho lỗi và cho những thao tác xoá bỏ dữ liệu. Vậy một đơn hàng bị lỗ có được xem là một lỗi hay không? Hẳn là không, bởi đó chỉ là một thông tin mà chủ cửa hàng cần nắm được. Vì vậy, đơn hàng bị lỗ được gắn nhãn màu cam kèm theo chữ "Loss", sản phẩm thiếu giá vốn được gắn nhãn màu vàng, còn màu đỏ chỉ xuất hiện khi thật sự có lỗi, chẳng hạn như khi việc đồng bộ dữ liệu thất bại. Riêng biểu đồ và bảng báo cáo lãi lỗ thì không sử dụng màu sắc để phân biệt kết quả tốt hay xấu.

Thông báo lỗi cũng tuân theo một quy định chung. Lỗi của ô nhập liệu nào thì được hiển thị ngay bên dưới ô nhập liệu đó, kèm theo nội dung giải thích rõ sai ở đâu và cần chỉnh sửa như thế nào. Trong trường hợp biểu mẫu không lưu lại được, một banner thông báo ở đầu trang sẽ cho biết còn bao nhiêu ô nhập liệu cần chỉnh sửa. Lỗi không bao giờ được đưa vào loại thông báo ngắn tự biến mất sau vài giây, bởi chủ cửa hàng có thể chưa kịp đọc hết nội dung.

<figure class="shot">
  <img src="/projects/polaris-templates/orders.jpg" alt="Danh sách đơn hàng sắp xếp theo lợi nhuận tăng dần: đơn hàng bị lỗ mang nhãn Loss màu cam, đơn hàng thiếu giá vốn mang nhãn Missing cost màu vàng, đơn hàng có lãi mang nhãn Profitable màu xanh" loading="lazy" />
  <figcaption>Danh sách đơn hàng: nhãn màu cam cho đơn hàng bị lỗ, màu vàng cho đơn hàng thiếu giá vốn.</figcaption>
</figure>

<figure class="shot">
  <img src="/projects/polaris-templates/form-error.jpg" alt="Trang thiết lập khi biểu mẫu không lưu lại được: banner thông báo màu đỏ ở đầu trang cho biết có hai ô nhập liệu cần chỉnh sửa, lỗi của từng ô nhập liệu hiển thị ngay bên dưới ô đó" loading="lazy" />
  <figcaption>Biểu mẫu thông báo lỗi: banner ở đầu trang và lỗi ngay bên dưới từng ô nhập liệu.</figcaption>
</figure>

## Biểu đồ trên màn hình điện thoại

Ngoài máy tính, chủ cửa hàng còn mở ứng dụng trên điện thoại. Shopify yêu cầu trang không được cuộn theo chiều ngang, và bố cục hai cột phải tự xếp chồng lên nhau khi màn hình thu hẹp lại. Đối với bảng dữ liệu, Polaris đã xử lý sẵn vấn đề này: trên màn hình hẹp, bảng tự động chuyển thành dạng danh sách.

Biểu đồ thì khó xử lý hơn, bởi Polaris không có component biểu đồ nên tôi phải tự thiết kế. Nếu chỉ đơn thuần thu nhỏ biểu đồ theo chiều rộng của màn hình, chữ trên các trục sẽ nhỏ đến mức không thể đọc được. Vì vậy, tôi thiết kế sẵn mỗi biểu đồ thành hai phiên bản, một phiên bản dành cho màn hình rộng và một phiên bản dành cho màn hình hẹp, còn trang sẽ tự động lựa chọn phiên bản vừa với vị trí hiển thị. Riêng biểu đồ thác nước có quá nhiều cột, cho nên trên màn hình hẹp, tôi thay thế hẳn biểu đồ này bằng một bảng số liệu.

<figure class="shot">
  <img src="/projects/polaris-templates/analytics.jpg" alt="Trang Analytics trên màn hình máy tính và trên màn hình điện thoại: trên điện thoại, các số liệu xếp thành một cột và biểu đồ sử dụng phiên bản dành cho màn hình hẹp" loading="lazy" />
  <figcaption>Trang Analytics trên màn hình máy tính và trên màn hình điện thoại.</figcaption>
</figure>

## Xây dựng thử một ứng dụng phân tích lợi nhuận

Một template đúng hay sai, chỉ khi đưa nội dung vào thì mới có thể biết được. Tôi lựa chọn xây dựng một ứng dụng phân tích lợi nhuận, cũng là loại ứng dụng mà tôi đã từng thiết kế, bởi nó hội tụ đủ những phần khó: bảng dữ liệu nhiều số liệu, biểu mẫu nhập chi phí, kết nối tài khoản quảng cáo và nhập dữ liệu từ file qua nhiều bước. Số liệu mẫu khớp với nhau trên tất cả các màn hình, nghĩa là doanh thu sau khi trừ đi các khoản chi phí sẽ cho ra đúng con số lợi nhuận. Trong dữ liệu mẫu có cả đơn hàng bị lỗ lẫn sản phẩm thiếu giá vốn. Nếu dữ liệu mẫu chỉ toàn những trường hợp thuận lợi thì làm sao biết được màn hình xử lý các trường hợp xấu ra sao?

Để có thể xem ứng dụng mà không cần đến một cửa hàng thật, tôi xây dựng thêm một khung giả lập trang quản trị bao quanh ứng dụng. Sau đó, tôi đem từng màn hình ra đối chiếu với danh sách lý do từ chối của Shopify, trên cả màn hình máy tính lẫn màn hình điện thoại. Chính lần kiểm tra trên màn hình điện thoại đã cho thấy chữ trong biểu đồ bị thu nhỏ quá mức, và cách thiết kế hai phiên bản cho mỗi biểu đồ mà tôi kể ở trên đã được đưa ra từ đó.

Ngoài ra, bộ template còn có một bản trên Figma, đi kèm phần hướng dẫn thiết kế được đúc rút từ chính các yêu cầu của Built for Shopify.

## Màn hình mới đáp ứng yêu cầu ngay từ khi được xây dựng

Một team bắt đầu công việc từ bộ template sẽ không còn phải chờ đến ngày nộp hồ sơ mới mở bản yêu cầu ra xem. Thanh điều hướng, thanh lưu thay đổi, hộp thoại, thông báo lỗi và cách sử dụng màu sắc đều đã đúng quy định từ trước khi màn hình đầu tiên có nội dung. Khi cần bổ sung một màn hình, team chỉ việc lựa chọn kiểu trang phù hợp rồi thay thế nội dung và dữ liệu, còn các trạng thái chưa có dữ liệu, đang tải dữ liệu và xảy ra lỗi thì đều đã có sẵn.

Về phía chủ cửa hàng, khi mở ứng dụng ra, họ sẽ gặp lại những gì mình đã quen thuộc ở trang quản trị: thanh lưu thay đổi nằm ở vị trí cũ, lỗi được thông báo ở vị trí cũ, và dù mở ứng dụng trên điện thoại, họ vẫn sử dụng được đầy đủ các chức năng.

Còn khi Shopify cập nhật giao diện của trang quản trị thì sao? Ứng dụng xây dựng từ bộ template không tự thiết lập bất kỳ màu sắc hay kiểu chữ nào, cho nên ứng dụng cũng tự động thay đổi theo mà team không phải thiết kế lại gì cả.

## Màn hình

<div class="gallery" tabindex="0" role="region" aria-label="Màn hình, cuộn ngang">
  <figure class="shot">
    <a href="/projects/polaris-templates/gallery-products.jpg"><img src="/projects/polaris-templates/gallery-products.jpg" alt="Danh sách sản phẩm kèm giá vốn, giá bán và biên lợi nhuận; banner thông báo ở đầu trang nhắc một sản phẩm chưa có giá vốn" loading="lazy" /></a>
    <figcaption>1 / 7 · Products: giá vốn và biên lợi nhuận của từng sản phẩm</figcaption>
  </figure>
  <figure class="shot">
    <a href="/projects/polaris-templates/gallery-order.jpg"><img src="/projects/polaris-templates/gallery-order.jpg" alt="Trang chi tiết một đơn hàng có lãi: bảng sản phẩm trong đơn, cơ cấu chi phí và phần tóm tắt lợi nhuận" loading="lazy" /></a>
    <figcaption>2 / 7 · Chi tiết đơn hàng: cơ cấu chi phí và lợi nhuận của một đơn</figcaption>
  </figure>
  <figure class="shot">
    <a href="/projects/polaris-templates/gallery-expenses.jpg"><img src="/projects/polaris-templates/gallery-expenses.jpg" alt="Danh sách các khoản chi phí một lần và định kỳ, kèm phân loại và lịch lặp lại" loading="lazy" /></a>
    <figcaption>3 / 7 · Expenses: các khoản chi phí ngoài đơn hàng</figcaption>
  </figure>
  <figure class="shot">
    <a href="/projects/polaris-templates/gallery-marketing.jpg"><img src="/projects/polaris-templates/gallery-marketing.jpg" alt="Trang Marketing với chi phí quảng cáo, chỉ số ROAS và các tài khoản quảng cáo đã kết nối" loading="lazy" /></a>
    <figcaption>4 / 7 · Marketing: chi phí quảng cáo và tài khoản đã kết nối</figcaption>
  </figure>
  <figure class="shot">
    <a href="/projects/polaris-templates/gallery-profit-and-loss.jpg"><img src="/projects/polaris-templates/gallery-profit-and-loss.jpg" alt="Báo cáo lãi lỗ: biểu đồ thác nước đi từ doanh thu đến lợi nhuận ròng và bảng số liệu theo từng dòng chi phí" loading="lazy" /></a>
    <figcaption>5 / 7 · Profit and loss: báo cáo lãi lỗ theo kỳ</figcaption>
  </figure>
  <figure class="shot">
    <a href="/projects/polaris-templates/gallery-import.jpg"><img src="/projects/polaris-templates/gallery-import.jpg" alt="Bước đầu tiên trong bốn bước nhập giá vốn từ file: tải file lên" loading="lazy" /></a>
    <figcaption>6 / 7 · Import costs: nhập giá vốn từ file qua bốn bước</figcaption>
  </figure>
  <figure class="shot">
    <a href="/projects/polaris-templates/gallery-setup.jpg"><img src="/projects/polaris-templates/gallery-setup.jpg" alt="Hướng dẫn thiết lập lần đầu gồm bốn bước, đang ở bước đồng bộ đơn hàng" loading="lazy" /></a>
    <figcaption>7 / 7 · Setup: hướng dẫn thiết lập lần đầu</figcaption>
  </figure>
</div>
