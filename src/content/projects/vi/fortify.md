---
title: "Fortify - Insurance CRM"
role: "Senior UI/UX Designer"
year: "2025"
summary: "CRM cho một đại lý bảo hiểm khởi nghiệp của người Việt ở Mỹ. Bốn người làm trong sáu tháng, AI dựng theo spec, mọi thứ AI làm ra qua sáu lớp kiểm."
cover: "/projects/fortify/cover.jpg"
facts:
  Năm: "2025"
  Thời gian: "6 tháng"
  Vai trò: "Senior UI/UX Designer"
  Team: "1 lead, 1 designer, 2 fullstack"
  Quy trình: "Wayfinder, AI dựng theo spec"
  Công cụ: "Claude Code, Impeccable, React"
  Prototype: "https://crm.ontheshore.biz"
  Figma: "https://www.figma.com/design/ih4jWNE0Hdl5CyKJhlr6c8/Fortify---CRM"
order: 3
draft: false
---

Năm 2025, một công ty khởi nghiệp của người Việt mở đại lý bảo hiểm tại Mỹ, bán cho chính cộng đồng người Việt bên ấy. Trước khi có dòng code nào, CEO đã đem ý tưởng đi trình bày với vài đối tác. Phản hồi tốt, đủ để công ty quyết làm nhanh. Yêu cầu giao xuống gói trong một câu: ra MVP sớm nhất có thể.

Thời hạn sáu tháng. Nhân sự bốn người: một trưởng nhóm, một designer là tôi, hai lập trình viên fullstack. Sản phẩm là một CRM cho nhân viên đại lý, đặt tên Fortify.

## Cách làm

Khối việc thì nhiều. Một hợp đồng bảo hiểm đi qua ngần ấy chặng: lead, cơ hội bán, báo giá, ký, phục vụ trong kỳ, rồi tái tục trước ngày hết hạn. Chặng nào cũng có người phụ trách, có quy định riêng, có quy định còn khác nhau giữa các bang. Làm theo lối cũ, thiết kế xong mới chuyển lập trình, lập trình xong mới đưa CEO duyệt, thì hết sáu tháng may ra được một vòng.

Ngay tuần đầu, nhóm thống nhất dùng AI ở mọi khâu dùng được, còn quyết định thì người làm. Công việc tổ chức theo wayfinder, kể ở phần dưới.

Vai của tôi cũng khác mọi khi. Tôi ngồi với CEO để chốt nghiệp vụ, ngồi với hai bạn lập trình để chốt cách dựng, và tự viết front-end. Prototype đưa CEO xem với code giao cho dev là một, không ai phải dựng lại từ hình.

## Vẽ bản đồ trước

Wayfinder bắt đầu từ đích. Đích của Fortify viết thành một đoạn: kiến trúc thông tin và toàn bộ user story của MVP, lưu dạng dữ liệu có cấu trúc trong repo, để thiết kế và lập trình cùng dựa vào một nguồn.

Từ đích, nhóm lần ngược ra chín quyết định phải có trước màn hình đầu tiên: object model, ma trận phân quyền, sitemap, cách chia epic, định dạng spec, dữ liệu mẫu, cùng vài việc nhỏ hơn. Mỗi quyết định là một ticket. Ticket cần hiểu nghiệp vụ thì kèm một đợt research. Ticket cần chọn hướng thì qua một buổi grilling: AI hỏi vặn từng giả định, hỏi tới khi CEO hoặc tôi trả lời gọn trong một câu, hoặc nhận là chưa biết.

Câu hỏi khó vì thế lộ ra sớm, lúc sửa còn rẻ. Có một câu đổi hẳn hướng sản phẩm, kể ở phần kiến trúc thông tin.

<figure class="shot">
  <img src="/projects/fortify/wayfinder.vi.svg" alt="Bản đồ wayfinder của Fortify: chín ticket xếp ba cột, hai ticket research, năm ticket grilling và hai ticket prototype, cùng dẫn về đích: kiến trúc thông tin và toàn bộ user story lưu dạng dữ liệu trong repo" loading="lazy" />
  <figcaption>Mỗi loại câu hỏi một loại ticket: research để hiểu nghiệp vụ, grilling để chọn hướng, prototype khi phải nhìn thấy mới chốt được.</figcaption>
</figure>

## Từ CEO đến lập trình viên

Quy trình gồm năm bước, lặp lại suốt sáu tháng.

1. Làm việc với CEO. Buổi nào cũng phải ra một thứ viết thành chữ: một quy định nghiệp vụ, một câu trả lời cho ticket, hoặc một user story. Chưa viết ra thì chưa vẽ.
2. Viết story. Backlog chốt ở 16 epic, 201 user story. Story nào cũng có tiêu chí nghiệm thu và đủ ba trạng thái trống, đang tải, lỗi. Khoảng 45 quy định nghiệp vụ tách ra một file riêng, quy định nào cũng ghi nguồn.
3. Viết định hướng thiết kế. Một trang nói rõ giao diện thuộc loại gì, màu dùng vào việc gì, số hiển thị ra sao, và một chi tiết nhận diện màn hình nào cũng phải có. Các vòng review về sau đều lấy trang này làm chuẩn.
4. Dựng theo đợt. Story chia thành từng đợt. Claude Code dựng màn hình từ story và quy định; Impeccable, một skill review thiết kế, so kết quả với bản định hướng.
5. Bàn giao. Hai lập trình viên nhận repo: front-end chạy được, spec nằm ngay cạnh code. Phần của họ là phía sau giao diện.

Bàn giao hay vỡ ở những chỗ không ai vẽ: bảng trống thì hiện gì, ai được huỷ một hợp đồng. Ở Fortify, mấy chỗ ấy đã nằm trong story từ trước khi có màn hình, dev hỏi thì mở repo là thấy. Trong app còn có menu Product đọc thẳng các file spec; đang ở màn hình nào cũng lần được về story sinh ra nó.

<figure class="shot">
  <img src="/projects/fortify/ceo-to-dev.vi.svg" alt="Năm bước nối nhau: CEO và designer viết quy định ra chữ, designer viết story có tiêu chí nghiệm thu, designer viết định hướng thiết kế, Claude Code dựng theo đợt và Impeccable review theo định hướng, lập trình viên nhận repo; vòng đỏ từ bước dựng quay về bước story: story mơ hồ thì sửa story, không sửa màn hình" loading="lazy" />
  <figcaption>Năm bước, lặp lại ở mọi đợt dựng.</figcaption>
</figure>

## Kiểm những gì AI làm ra

Thứ AI làm ra phải qua sáu lớp kiểm mới được nhận, mỗi lớp bắt một loại lỗi.

- Kiểm spec. Một validator đọc thư mục `spec/`, báo lỗi khi story thiếu tiêu chí nghiệm thu, thiếu trạng thái, hoặc trỏ tới màn hình không có trong sitemap.
- Viết test trước. Quy định như "chốt được cơ hội thì tạo kỳ hạn đã ký, chờ hệ thống của đại lý xác nhận" được viết thành test trước khi có code. Lúc đóng dự án có 168 test pass.
- Review thiết kế. Impeccable chụp màn hình desktop và mobile, so với bản định hướng, kết luận "sửa" hoặc "ship" kèm danh sách việc.
- Quét accessibility theo WCAG 2.2 AA trên mọi route, ở hai cỡ màn hình. Lần quét cuối không còn lỗi.
- Review code, tìm những lỗi giao diện không lộ ra: dữ liệu tải hai lần, cache không làm mới, file CSV xuất ra có thể bị chèn công thức.
- Lớp cuối là tôi.

Các lớp tự động bắt được thanh giai đoạn tô nhầm màu xanh hành động, cột bị cắt khi ghim sidebar, logo sai trên header. Cái chúng không bắt được là những câu spec chưa trả lời, kiểu ai được gộp hai account làm một. Để mặc, AI sẽ tự chọn một đáp án nghe rất xuôi tai. Việc của tôi là nhận ra chỗ đó là một quyết định, mang về hỏi CEO, rồi ghi lại kèm lý do.

Story viết rõ thì AI dựng đúng ngay lần đầu. Story viết mơ hồ thì trả giá ở vòng review, đắt hơn nhiều so với ngồi viết lại cho rõ.

<figure class="shot">
  <img src="/projects/fortify/review-layers.vi.svg" alt="Sáu lớp kiểm xếp hàng ngang, mỗi lớp ghi bắt được gì: kiểm spec, test viết trước, review thiết kế, quét accessibility, review code, và lớp cuối là designer, bắt những quyết định spec chưa đưa ra" loading="lazy" />
  <figcaption>Lớp cuối là lớp duy nhất không tự động.</figcaption>
</figure>

## Kiến trúc thông tin

Research đợt đầu ghi nhận: đại lý ở Mỹ đã quản lý hợp đồng, kỳ hạn và hoa hồng trong phần mềm quản lý đại lý, và không ai muốn giữ thêm bản thứ hai để ngồi dò cho khớp. Fortify vì vậy không làm lại phần ấy. Hợp đồng hiển thị dạng chỉ đọc, kèm dấu lần đồng bộ gần nhất. Fortify lo phần việc quanh hợp đồng: lead, cơ hội bán và báo giá, tái tục như một đầu việc có hạn, yêu cầu dịch vụ, giấy chứng nhận bảo hiểm, bồi thường.

Sitemap chia theo cách nhân viên đại lý sắp ngày làm việc, không theo bảng trong cơ sở dữ liệu.

<figure class="shot">
  <img src="/projects/fortify/sitemap.vi.svg" alt="Sitemap của Fortify: thanh trên có Office, tìm kiếm, thông báo và tài khoản; Today và Inbox; năm nhóm Khách hàng, Bán hàng, Hợp đồng, Công việc, Phân tích cùng các trang; Product và Settings ở chân; bốn vai trỏ tới nơi họ làm việc: Admin tới Settings, Producer tới Bán hàng, Account Manager tới Hợp đồng, Principal tới Phân tích" loading="lazy" />
  <figcaption>Mỗi vai bắt đầu ngày làm việc ở một nhóm khác nhau.</figcaption>
</figure>

Bốn vai dùng chung sitemap, mỗi vai thấy một phần. Producer bán hàng, ngày nào cũng mở Pipeline. Account Manager chăm khách trong kỳ, làm ở Service và Renewals. Principal là chủ đại lý, xem Reports và số liệu cả văn phòng. Admin lo cấu hình. Màn Today của mỗi vai một khác, dựng chung từ một bộ thành phần.

<figure class="shot">
  <img src="/projects/fortify/object-model.vi.svg" alt="Object model: Lead qualify thành Account; Account có nhiều Contact, Opportunity và Service request; Opportunity có Quote theo từng hãng, quote thắng tạo Term đã ký; Policy chỉ đọc, đồng bộ từ phần mềm quản lý đại lý, và có nhiều Term; Term sinh Renewal trước ngày hết hạn; Service request có thể kèm Certificate hoặc Claim" loading="lazy" />
  <figcaption>Policy nằm ở phần mềm của đại lý; Fortify đọc nó và lo phần việc xung quanh.</figcaption>
</figure>

Khách mua bảo hiểm là người Việt, nhưng giao diện mặc định tiếng Anh. Người dùng Fortify là nhân viên đại lý, làm việc ở Mỹ, giao dịch với hãng bảo hiểm Mỹ, theo luật từng bang. Thuật ngữ, giấy tờ, tên các loại hợp đồng đều bằng tiếng Anh. Dịch giao diện ra tiếng Việt thì lúc làm việc với hãng, họ lại phải dịch ngược.

## Hai quyết định về giao diện

Đại lý làm việc theo ngày hết hạn của hợp đồng. Mỗi dòng trong danh sách Accounts vì thế có một dải mười hai tháng, đánh dấu kỳ hạn nào hết vào tháng nào. Producer lướt một trang là thấy ba tháng tái tục sắp tới, khỏi mở từng khách. Dải này là chi tiết nhận diện ghi trong bản định hướng, vòng review nào cũng kiểm nó trước.

Màu xanh chỉ dùng cho hành động. Giao diện mượn cách trình bày của dashboard dành cho lập trình viên: nền tĩnh, bảng dày, một màu nhấn. Chỗ nào xanh là chỗ bấm được. Trạng thái, rủi ro, giai đoạn thể hiện bằng cách khác, nên màn hình dày dữ liệu đến mấy vẫn thấy ngay bước tiếp theo. Trong cả dự án, AI phạm quy định này nhiều hơn mọi quy định khác.

## Prototype

Bản prototype tại [crm.ontheshore.biz](https://crm.ontheshore.biz) dùng đúng giao diện của sản phẩm, chạy trên dữ liệu mẫu. File thiết kế ở [Figma](https://www.figma.com/design/ih4jWNE0Hdl5CyKJhlr6c8/Fortify---CRM). Trong prototype, mục View as cho đổi vai để xem mỗi vai thấy gì; menu Product mở ra story đứng sau từng màn hình.

## Màn hình

<div class="gallery" tabindex="0" role="region" aria-label="Màn hình, cuộn ngang">
  <figure class="shot">
    <a href="/projects/accountkit/fortify-pipeline.png"><img src="/projects/accountkit/fortify-pipeline.png" alt="Bảng Pipeline năm giai đoạn và dải cảnh báo cần xử lý" loading="lazy" /></a>
    <figcaption>1 / 6 · Pipeline: Opportunity theo giai đoạn, đánh dấu deal bị đọng</figcaption>
  </figure>
  <figure class="shot">
    <a href="/projects/accountkit/fortify-accounts.png"><img src="/projects/accountkit/fortify-accounts.png" alt="Danh sách Accounts có dải kỳ hạn ở mỗi dòng" loading="lazy" /></a>
    <figcaption>2 / 6 · Accounts: toàn bộ khách, mỗi dòng có dải kỳ hạn 12 tháng</figcaption>
  </figure>
  <figure class="shot">
    <a href="/projects/accountkit/fortify-accounts-detail.png"><img src="/projects/accountkit/fortify-accounts-detail.png" alt="Trang Account của một hộ gia đình với các tab, task đang mở và liên hệ" loading="lazy" /></a>
    <figcaption>3 / 6 · Account: policy, renewal, service và activity ở một chỗ</figcaption>
  </figure>
  <figure class="shot">
    <a href="/projects/accountkit/fortify-renewals.png"><img src="/projects/accountkit/fortify-renewals.png" alt="Danh sách Renewals với hạn hết, mức đổi phí và rủi ro" loading="lazy" /></a>
    <figcaption>4 / 6 · Renewals: việc cần làm trước khi mỗi kỳ hạn hết</figcaption>
  </figure>
  <figure class="shot">
    <a href="/projects/accountkit/fortify-service.png"><img src="/projects/accountkit/fortify-service.png" alt="Bảng yêu cầu Service" loading="lazy" /></a>
    <figcaption>5 / 6 · Service: yêu cầu từ lúc nhận tới lúc xong</figcaption>
  </figure>
  <figure class="shot">
    <a href="/projects/accountkit/fortify-reports.png"><img src="/projects/accountkit/fortify-reports.png" alt="Báo cáo Pipeline với thanh theo giai đoạn và lý do mất deal" loading="lazy" /></a>
    <figcaption>6 / 6 · Reports: pipeline, retention và commission theo role</figcaption>
  </figure>
</div>
