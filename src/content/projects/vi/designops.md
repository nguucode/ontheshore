---
title: "DesignOps - Xây một team design"
role: "Senior Designer as Consultant"
year: "2024"
summary: "Chuyện một team design tám người chưa có quy trình chung, mỗi bạn làm theo một cách riêng, và chúng tôi đã tập làm việc theo cùng một cách như thế nào."
cover: "/projects/designops/cover.jpg"
facts:
  Năm: "2024"
  Thời gian: "Khoảng 1 năm"
  Vai trò: "Senior Designer as Consultant"
  Prototype: "https://designops.ontheshore.biz"
order: 1.5
draft: false
---

Ngày tôi bắt đầu làm việc với team design với vai trò tư vấn, team đã có khoảng tám bạn, mỗi bạn theo một squad làm dự án cho khách hàng. Team khi ấy chưa có quy trình làm việc chung, cũng chưa có lộ trình nghề nghiệp cho các bạn. Mấy tuần đầu ngồi quan sát các bạn làm việc, tôi nhận ra mỗi bạn đang làm theo một cách riêng. Cũng là một yêu cầu thiết kế, bạn này đi hỏi người dùng trước rồi mới bắt tay vào thiết kế, lại chuẩn bị đủ cả màn hình lúc chưa có dữ liệu lẫn lúc báo lỗi. Bạn kia thì gửi lên mấy màn hình rất đẹp, và chỉ có thế. Vậy bản thiết kế tốt hay chưa tốt là do đâu? Hóa ra chỉ tuỳ vào việc hôm đó ai là người nhận việc.

Có phải chỉ riêng team tôi mới như vậy không? Sau này đọc [khảo sát của Nielsen Norman Group](https://www.nngroup.com/articles/designops-maturity-low/), tôi mới biết rất nhiều team cũng gặp chuyện này. Trong 557 người làm design được hỏi, chỉ 17% nói team mình có một quy trình design viết ra hẳn hoi và cả team cùng sử dụng. Số team có cách đánh giá chất lượng thiết kế thống nhất còn ít hơn nữa, chỉ 6%.

## Khi nào thì "xong" thiết kế?

Việc đầu tiên tôi làm là xin mỗi người khoảng nửa tiếng để ngồi nói chuyện riêng, từ các bạn designer, các anh chị project manager cho đến các bạn engineer vẫn nhận file của team, tập trung vào 1 câu chuyện duy nhất: theo bạn, một bản thiết kế thế nào thì gọi là xong?

Các bạn designer cho rằng khách hàng duyệt là xong. Các anh chị project manager lại cho rằng kịp ngày đã hẹn với khách hàng là xong. Còn các bạn engineer thì bảo bao giờ mở file ra làm được luôn, không phải nhắn tin hỏi lại, thì mới gọi là xong. Cả ba nhóm ngày nào cũng làm chung một dự án, vậy mà chỉ một chữ "xong" thôi đã mỗi nhóm hiểu một kiểu. Như thế thì làm sao tránh khỏi cảnh bàn giao rồi lại phải chỉnh sửa?

Để nhìn cho rõ hơn, tôi theo dõi quá trình thiết kế từ các bạn vừa làm xong rồi lần lại từng bước, từ lúc nhận brief cho đến lúc engineer triển khai xong màn hình. Phân tích kỹ lưỡng tôi thấy mỗi quá trình lại đi những con đường chẳng giống nhau. Có quá trình yêu cầu bạn designer bắt tay vào thiết kế khi chưa ai viết ra mình đang giải quyết vấn đề gì. Trong khi đó quá trình khác lại chỉ có đúng một phương án và được gửi thẳng cho khách hàng. Còn có quá trình yêu cầu bàn giao xong xuôi rồi, đến lúc triển khai engineer mới thấy thiếu màn hình lúc chưa có dữ liệu và lúc báo lỗi, thế là bạn designer phải quay lại thiết kế bổ sung trong khi tay đang dở việc khác.

<figure class="shot">
  <img src="/projects/designops/ba-duong.vi.svg" alt="Sơ đồ ba yêu cầu thiết kế đi qua năm việc: viết ra vấn đề, khám phá, nhiều phương án, đủ trạng thái, bàn giao. Yêu cầu A chưa viết ra vấn đề đã bắt tay vào thiết kế. Yêu cầu B chỉ có một phương án. Yêu cầu C thiếu trạng thái của màn hình, bàn giao rồi phải quay lại thiết kế bổ sung." loading="lazy" />
  <figcaption>Ba yêu cầu thiết kế, mỗi yêu cầu đi một đường; chỗ màu đỏ là việc bị bỏ qua hoặc phải làm lại.</figcaption>
</figure>

Ngoài ra tôi còn thấy 1 điểm là chẳng ai nói cho các bạn biết việc nào cần làm trước, làm đến đâu thì được đi tiếp, nên các bạn cứ nhìn đồng nghiệp ngồi cạnh mà làm theo. Mà mỗi người một thói quen, thành ra có cả tá quy trình không chuẩn chỉ để áp dụng.

Đặc biệt là khâu góp ý cho thiết kế, câu các bạn nghe nhiều nhất là "chưa ổn/chưa wow". Chưa ổn ở chỗ nào? So với cái gì thì chưa ổn? Các bạn không biết, và nói thật là nhiều khi chính người góp ý cũng khó mà nói cho rõ ràng.

## Cả team cần 1 hệ thống chung

Tôi ghi chú từng ý rồi tổ chức workshop cả team cùng sắp xếp những vấn đề giống nhau lại gần nhau. Sau khi sắp xếp, nhóm nhiều giấy nhất đều chỉ rõ 1 vấn đề: team chưa có một quy trình chuẩn. Vì chưa có nên mỗi người tự quyết định mình làm bước nào, bỏ bước nào, và tự quyết định lúc nào thì coi là xong. Những chuyện còn lại, từ bàn giao rồi vẫn phải sửa, góp ý theo cảm tính cho đến các bạn lúng túng, lần ngược lên đều về chỗ này.

<figure class="shot">
  <img src="/projects/designops/affinity.vi.svg?v=2" alt="Affinity diagram. Các tờ ghi chú được sắp xếp thành nhóm. Nhóm lớn nhất ở giữa là chưa có quy trình chuẩn. Bốn nhóm nhỏ xung quanh: bàn giao rồi vẫn phải sửa, góp ý theo cảm tính, không biết việc nào trước, mỗi người một thói quen. Mũi tên từ bốn nhóm nhỏ đều chỉ về nhóm lớn." loading="lazy" />
  <figcaption>Các vấn đề sau khi sắp xếp thành nhóm: bốn nhóm nhỏ đều dẫn về nhóm lớn nhất, chưa có quy trình chuẩn.</figcaption>
</figure>

Tôi viết lại thành một câu hỏi lớn để cả team cùng nghĩ: làm sao để yêu cầu nào, vào tay bạn nào, cũng đi qua những bước như nhau, và chữ "xong" thì designer, project manager, engineer đều hiểu như nhau?

Team cần giải pháp, và giải pháp này phải đủ dễ hiểu để bất kì ai trong team hoặc vừa vào team, đọc xong là biết mình đang ở bước nào và còn thiếu những gì.

## Quy trình năm bước, và lộ trình nghề nghiệp để đi tiếp

Cả team ngồi lại liệt kê ra những việc có thể làm: viết một quy trình chung, lập checklist để rà soát trước khi bàn giao, duy trì một buổi design review cố định mỗi tuần, soạn mẫu brief, mua thêm tool quản lý công việc. Việc nào nghe cũng có lý, vậy nên bắt đầu từ việc nào? Chúng tôi chấm điểm từng việc theo hai điều: nó giải quyết được bao nhiêu phần của vấn đề, và thực hiện nó thì tốn bao nhiêu công sức. Sau khi thảo luận xong và thống nhất ý kiến, quy trình chung và checklist bàn giao đứng đầu bảng, nên chúng tôi tập trung vào hai việc đó trước.

<figure class="shot">
  <img src="/projects/designops/uu-tien.vi.svg?v=2" alt="Bảng bốn ô, trục dọc là mức giải quyết vấn đề, trục ngang là công sức bỏ ra. Ô giải quyết được nhiều, tốn ít công sức ghi làm trước, gồm checklist bàn giao và quy trình chung. Ô giải quyết được nhiều, tốn nhiều công sức ghi lên kế hoạch, gồm design review hằng tuần. Ô giải quyết được ít, tốn ít công sức ghi làm khi rảnh, gồm mẫu brief. Ô giải quyết được ít, tốn nhiều công sức ghi chưa làm, gồm tool quản lý công việc." loading="lazy" />
  <figcaption>Các việc có thể làm, chấm điểm theo mức giải quyết vấn đề và công sức bỏ ra.</figcaption>
</figure>

Quy trình của chúng tôi có năm bước: tiếp nhận yêu cầu, khám phá, tìm hướng, hoàn thiện, rồi bàn giao và QA. Ở mỗi bước, chúng tôi viết ra ba thứ: cần có gì thì mới bắt đầu, trong bước đó làm những việc gì, và có đủ những gì thì coi là hoàn thành. Giữa hai bước có một cửa kiểm, chưa vượt qua thì chưa được đi tiếp. Giả sử một bạn designer đang ở bước tìm hướng. Bạn ấy chỉ hoàn thành bước này khi đã có ít nhất hai phương án, mới phác thảo thôi cũng được, đã ghi lại mình chọn hướng nào, vì sao lựa chọn, và khách hàng đã đồng ý với hướng đó. Nếu mới có một phương án thì sao? Bạn ấy chưa được chuyển sang bước hoàn thiện.

<figure class="shot">
  <img src="/projects/designops/quy-trinh.vi.svg?v=2" alt="Sơ đồ quy trình năm bước xếp hàng ngang: tiếp nhận yêu cầu, khám phá, tìm hướng, hoàn thiện, bàn giao và QA. Giữa hai bước là một cửa kiểm hình thoi, bên dưới ghi điều kiện phải có thì mới được sang bước sau. Cửa kiểm 1: đúng là bài toán design, nằm trong phạm vi dự án. Cửa kiểm 2: đã nêu rõ vấn đề, có bằng chứng đi kèm. Cửa kiểm 3: có từ hai phương án, đã chọn một hướng, khách hàng đồng ý. Cửa kiểm 4: bản thiết kế đã qua checklist ở buổi design review." loading="lazy" />
  <figcaption>Quy trình năm bước. Mỗi cửa kiểm ghi điều kiện phải có thì mới được sang bước sau.</figcaption>
</figure>

Chiều thứ Sáu hằng tuần, team có buổi design review, và checklist được rà soát ở đó. Các anh chị Senior góp ý dựa vào checklist và bộ nguyên tắc design của team. Nhờ vậy bạn trình bày nghe xong là biết mình còn thiếu dòng nào, không còn phải đoán ý người góp ý.

## Bắt đầu trước ở một squad

Bản đầu tiên của quy trình chỉ dài đúng một trang giấy. Tôi nhờ một squad dùng thử trong một tháng, với chính những yêu cầu thật của dự án các bạn đang làm.

Nếu hôm đó tôi áp dụng ngay cho cả team thì sao? Cũng may là thử nghiệm trước, vì tháng đó bộc lộ hai chỗ tôi chưa lường trước. Bản đầu bắt buộc yêu cầu nào cũng phải đi đủ năm bước. Chẳng lẽ chỉnh sửa chữ trên một cái nút cũng cần khám phá, cũng cần hai phương án? Các bạn thấy phiền phức, bắt đầu làm tắt mà không báo với ai. Tôi điều chỉnh lại: thay đổi nhỏ thì được bỏ qua bước khám phá, còn thay đổi nào khiến người dùng phải thao tác khác đi thì vẫn phải qua bước này cho đầy đủ. Chỗ còn lại nằm ở lúc bàn giao. Các bạn engineer đọc file một mình thì vẫn bỏ sót câu hỏi, đến lúc triển khai mới vướng mắc. Chúng tôi thêm một buổi review ngắn để designer và engineer cùng xem qua bản thiết kế trước khi triển khai.

<figure class="shot">
  <img src="/projects/designops/truoc-sau.vi.svg?v=2" alt="Hai hàng so sánh. Bản đầu: yêu cầu nào cũng phải đi đủ năm bước. Sau tháng dùng thử, quy trình có một khối rẽ nhánh sau bước tiếp nhận: thay đổi nhỏ thì đi thẳng sang tìm hướng, không phải thay đổi nhỏ thì qua bước khám phá rồi mới sang tìm hướng. Giữa hoàn thiện và bàn giao có thêm một bước cùng engineer xem qua bản thiết kế." loading="lazy" />
  <figcaption>Hai chỗ điều chỉnh sau tháng dùng thử.</figcaption>
</figure>

Cả hai chỗ điều chỉnh đều được team thống nhất trong buổi retro cuối tháng. Sau buổi đó, các squad còn lại mới bắt đầu áp dụng quy trình. Từ đấy chúng tôi giữ luôn thói quen này: ai muốn thay đổi quy trình thì đem ra buổi retro hằng tháng, cả team cùng bàn bạc rồi mới thay đổi.

## Mọi thứ bắt đầu ngăn nắp hơn

Bây giờ yêu cầu vào tay bạn nào cũng đi qua cùng năm bước. Các anh chị project manager nhìn ticket là biết việc đang ở bước nào, còn thiếu gì thì mới đi tiếp được, không còn phải nhắn tin hỏi từng bạn.

Chữ "xong" giờ tất cả mọi người hiểu như nhau. File đến tay engineer đã có đủ các trạng thái của màn hình, lại được designer ngồi giải thích trước, nên các bạn ít phải hỏi lại. Các bạn designer cũng bớt hẳn cảnh đang làm việc mới thì bị gọi về chỉnh sửa việc cũ.

Còn buổi design review thì sao? Nhẹ nhàng hơn trước nhiều. Mọi người góp ý theo checklist và nguyên tắc, nên bạn trình bày ra về với một danh sách những việc cần chỉnh sửa, rõ ràng từng việc một.

Đặc biệt là các bạn Junior. Bạn nào mới vào cũng chỉ cần đọc một trang quy trình là biết việc nào làm trước, làm đến đâu thì được đi tiếp, và dù về squad nào các bạn cũng học được cùng một cách làm việc.

Nếu bạn muốn tìm hiểu kỹ hơn, tôi đã dựng lại quy trình năm bước, checklist và lịch các buổi họp trong [bản prototype](https://designops.ontheshore.biz), với một team minh hoạ.
