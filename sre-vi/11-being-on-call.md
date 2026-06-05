# Chương 11 · Being On-Call (Trực On-Call)

> Bản dịch tiếng Việt sách **"Site Reliability Engineering"** (Google, O'Reilly 2016). Dịch **đầy đủ, không lược bỏ** (đã qua verify đối chiếu); giữ nguyên thuật ngữ kỹ thuật/SRE tiếng Anh (on-call, pager, incident, operational load, error budget), kèm giải thích _in nghiêng_ ở chỗ cần ngữ cảnh. Dùng cho mục đích học cá nhân.



_Tác giả: Andrea Spadaccini¹_

_Biên tập: Kavita Guliani_

Trực on-call (on-call: ở chế độ trực sẵn sàng để được gọi xử lý sự cố bất cứ lúc nào) là một nhiệm vụ trọng yếu mà nhiều đội vận hành (operations) và đội kỹ thuật (engineering) phải đảm nhận để giữ cho dịch vụ của mình luôn đáng tin cậy (reliable) và sẵn sàng (available). Tuy nhiên, có một số cạm bẫy trong cách tổ chức các ca trực on-call (on-call rotation: lịch luân phiên trực) cũng như phân chia trách nhiệm, mà nếu không tránh được thì có thể gây ra những hậu quả nghiêm trọng cho cả dịch vụ lẫn các đội. Chương này mô tả những nguyên tắc cốt lõi trong cách tiếp cận on-call mà các Site Reliability Engineer (SRE: kỹ sư đảm bảo độ tin cậy của hệ thống) của Google đã phát triển qua nhiều năm, đồng thời giải thích cách tiếp cận đó đã giúp tạo ra những dịch vụ đáng tin cậy và một khối lượng công việc bền vững theo thời gian như thế nào.

## Giới thiệu (Introduction)

Một số nghề nghiệp đòi hỏi nhân viên phải thực hiện một dạng nhiệm vụ on-call nào đó, tức là phải luôn sẵn sàng nhận cuộc gọi trong cả giờ làm việc lẫn ngoài giờ làm việc. Trong bối cảnh ngành IT, các hoạt động on-call trước nay vốn được thực hiện bởi các đội Ops (Operations: vận hành) chuyên trách, với trách nhiệm chính là giữ cho (các) dịch vụ mà họ phụ trách luôn ở trạng thái khỏe mạnh.

Nhiều dịch vụ quan trọng ở Google, ví dụ như Search, Ads và Gmail, đều có các đội SRE chuyên trách chịu trách nhiệm về hiệu năng (performance) và độ tin cậy (reliability) của những dịch vụ này. Do đó, SRE phải trực on-call cho các dịch vụ mà họ hỗ trợ. Các đội SRE khác biệt khá nhiều so với các đội thuần vận hành (purely operational team) ở chỗ họ đặt trọng tâm rất lớn vào việc dùng kỹ thuật (engineering) để giải quyết vấn đề. Những vấn đề này, vốn thường thuộc về phạm trù vận hành (operational domain), tồn tại ở một quy mô (scale) mà nếu không có các giải pháp kỹ thuật phần mềm (software engineering) thì sẽ không thể xử lý nổi.

Để thực thi kiểu giải quyết vấn đề này, Google tuyển vào các đội SRE những người có nền tảng đa dạng về kỹ thuật hệ thống (systems engineering) và kỹ thuật phần mềm (software engineering). Chúng tôi giới hạn lượng thời gian mà SRE dành cho công việc thuần vận hành (purely operational work) ở mức tối đa 50%; tối thiểu 50% thời gian của một SRE phải được phân bổ cho các dự án kỹ thuật (engineering project) nhằm tiếp tục mở rộng tầm ảnh hưởng của đội thông qua tự động hóa (automation), bên cạnh việc cải thiện chính dịch vụ.

## Cuộc sống của một kỹ sư trực On-Call (Life of an On-Call Engineer)

Mục này mô tả các hoạt động điển hình của một kỹ sư trực on-call và cung cấp một số bối cảnh nền cho phần còn lại của chương.

Với vai trò là người gác cổng cho các hệ thống production (production system: hệ thống đang chạy thật, phục vụ người dùng), các kỹ sư trực on-call chăm lo cho phần vận hành được giao bằng cách quản lý các sự cố ngừng dịch vụ (outage) ảnh hưởng đến đội, cũng như thực hiện và/hoặc kiểm duyệt (vet) các thay đổi trên production.

Khi đang trực on-call, kỹ sư phải sẵn sàng thực hiện các thao tác trên hệ thống production trong vòng vài phút, theo đúng thời gian phản hồi pager (paging response time: thời gian đáp ứng khi nhận tín hiệu báo gọi) mà đội và các chủ sở hữu hệ thống nghiệp vụ (business system owner) đã thống nhất. Các giá trị điển hình là 5 phút cho những dịch vụ trực tiếp hướng đến người dùng (user-facing) hoặc đặc biệt nhạy cảm về thời gian, và 30 phút cho những hệ thống ít nhạy cảm về thời gian hơn. Công ty cung cấp thiết bị nhận pager (page-receiving device), thường là một chiếc điện thoại. Google có các hệ thống gửi cảnh báo (alert) linh hoạt, có thể phát đi các pager qua nhiều cơ chế khác nhau (email, SMS, cuộc gọi tự động bằng robot, ứng dụng) trên nhiều thiết bị.

> _**Giải thích:** "Page" hay "pager" bắt nguồn từ máy nhắn tin thời xưa; trong SRE, "page" nghĩa là một cảnh báo khẩn cấp đánh thức người trực để xử lý ngay, khác với cảnh báo thông thường chỉ ghi vào dashboard. "Nhận một page" ~ "bị gọi đi chữa cháy."_

Thời gian phản hồi có liên hệ với mức độ sẵn sàng (availability) mong muốn của dịch vụ, như được minh họa qua ví dụ đơn giản sau đây: nếu một hệ thống user-facing phải đạt mức sẵn sàng 4 con chín trong một quý (99,99%), thì lượng thời gian downtime (downtime: thời gian dịch vụ ngừng hoạt động) cho phép trong quý chỉ vào khoảng 13 phút (Phụ lục A). Ràng buộc này hàm ý rằng thời gian phản ứng của các kỹ sư trực on-call phải nằm ở mức cỡ vài phút (nói chính xác là 13 phút). Đối với những hệ thống có SLO (Service Level Objective: mục tiêu mức độ dịch vụ) thoải mái hơn, thời gian phản ứng có thể ở mức cỡ vài chục phút.

> _**Giải thích:** "4 con chín" (99,99%) là cách nói về mục tiêu availability — càng nhiều số 9 thì downtime cho phép càng ít. 99,99%/quý ≈ 13 phút, nên người trực gần như phải phản ứng tức thì._

Ngay khi một page được nhận và xác nhận (acknowledge), kỹ sư trực on-call được kỳ vọng sẽ phân loại mức độ ưu tiên của vấn đề (triage) rồi bắt tay vào xử lý để giải quyết nó, có thể lôi kéo thêm các thành viên khác trong đội và leo thang (escalate: chuyển vấn đề lên cấp cao hơn) khi cần.

Các sự kiện production không-gây-page (nonpaging production event), chẳng hạn như các cảnh báo có mức độ ưu tiên thấp hơn hoặc các đợt phát hành phần mềm (software release), cũng có thể được kỹ sư trực on-call xử lý và/hoặc kiểm duyệt trong giờ làm việc. Những hoạt động này ít khẩn cấp hơn các sự kiện gây page — vốn được ưu tiên hơn gần như mọi tác vụ khác, kể cả công việc dự án. Để hiểu rõ hơn về các interrupt (gián đoạn) và những sự kiện không-gây-page khác góp phần tạo nên tải vận hành (operational load), hãy xem Chương 29.

Nhiều đội có cả ca trực on-call sơ cấp (primary) lẫn thứ cấp (secondary). Cách phân chia nhiệm vụ giữa primary và secondary thay đổi tùy theo từng đội. Một đội có thể dùng secondary làm phương án dự phòng (fall-through) cho những page mà người trực primary bỏ lỡ. Một đội khác lại có thể quy định rằng người trực primary chỉ xử lý các page, còn secondary xử lý tất cả các hoạt động production không khẩn cấp khác.

Ở những đội mà ca trực secondary không thực sự bắt buộc phải có để phân chia nhiệm vụ, một cách làm phổ biến là hai đội có liên quan đến nhau sẽ làm secondary on-call cho nhau, đảm nhận vai trò xử lý dự phòng (fall-through). Cách bố trí này loại bỏ nhu cầu phải có một ca trực secondary on-call riêng biệt.

Có rất nhiều cách để tổ chức các ca trực on-call; để có phân tích chi tiết, hãy tham khảo chương "Oncall" của [Lim14].

## On-Call cân bằng (Balanced On-Call)

Các đội SRE có những ràng buộc cụ thể về số lượng (quantity) và chất lượng (quality) của các ca trực on-call. Số lượng on-call có thể được tính bằng tỷ lệ phần trăm thời gian mà các kỹ sư dành cho nhiệm vụ on-call. Chất lượng on-call có thể được tính bằng số lượng incident (sự cố) xảy ra trong một ca trực on-call.

Các quản lý SRE (SRE manager) có trách nhiệm giữ cho khối lượng công việc on-call luôn cân bằng và bền vững trên cả hai trục này.

### Cân bằng về Số lượng (Balance in Quantity)

Chúng tôi tin tưởng mạnh mẽ rằng chữ "E" trong "SRE" là một đặc điểm định danh của tổ chức chúng tôi, nên chúng tôi nỗ lực đầu tư ít nhất 50% thời gian của SRE vào engineering: trong phần thời gian còn lại, không quá 25% được phép dành cho on-call, để lại tối đa 25% nữa cho các loại công việc vận hành, phi-dự-án (nonproject) khác.

Áp dụng quy tắc 25% on-call, chúng ta có thể suy ra số lượng SRE tối thiểu cần thiết để duy trì một ca trực on-call 24/7. Giả định rằng luôn có hai người trực on-call cùng lúc (primary và secondary, với nhiệm vụ khác nhau), số kỹ sư tối thiểu cần thiết cho nhiệm vụ on-call của một đội đặt tại một địa điểm (single-site) là tám: giả sử mỗi ca kéo dài một tuần, thì mỗi kỹ sư sẽ trực on-call (primary hoặc secondary) một tuần mỗi tháng. Đối với các đội đặt tại hai địa điểm (dual-site), kích thước tối thiểu hợp lý của mỗi đội là sáu, vừa để tôn trọng quy tắc 25% vừa để đảm bảo có một khối lượng kỹ sư đủ lớn và trọng yếu cho đội.

Nếu một dịch vụ kéo theo đủ nhiều công việc để biện minh cho việc mở rộng một đội single-site, chúng tôi ưu tiên tạo ra một đội đa địa điểm (multi-site). Một đội multi-site có lợi vì hai lý do:

• Các ca trực đêm có tác động xấu đến sức khỏe con người [Dur05], và một ca luân phiên kiểu "đi theo mặt trời" (follow the sun) trên nhiều địa điểm cho phép các đội tránh hoàn toàn các ca trực đêm.

> _**Giải thích:** "Follow the sun" (đi theo mặt trời): các đội ở các múi giờ khác nhau (ví dụ Mỹ và châu Âu) lần lượt trực vào ban ngày của mình, nên không ai phải thức đêm — ca trực "đi vòng quanh địa cầu" theo mặt trời._

• Việc giới hạn số kỹ sư trong ca luân phiên on-call đảm bảo rằng các kỹ sư không bị mất kết nối với các hệ thống production (xem "Một kẻ thù nguy hiểm: Tải vận hành quá thấp" (A Treacherous Enemy: Operational Underload) ở trang 132).

Tuy nhiên, các đội multi-site phải gánh thêm chi phí phụ trội (overhead) về giao tiếp và phối hợp. Do đó, quyết định đi theo hướng multi-site hay single-site nên dựa trên những đánh đổi (trade-off) mà mỗi lựa chọn kéo theo, mức độ quan trọng của hệ thống, và khối lượng công việc mà mỗi hệ thống tạo ra.

### Cân bằng về Chất lượng (Balance in Quality)

Với mỗi ca trực on-call, một kỹ sư cần có đủ thời gian để xử lý mọi incident cũng như các hoạt động tiếp nối (follow-up) như viết postmortem (postmortem: bản phân tích/báo cáo hậu sự cố) [Loo10]. Hãy định nghĩa một incident là một chuỗi các sự kiện và cảnh báo có liên quan đến cùng một root cause (nguyên nhân gốc rễ) và sẽ được thảo luận như một phần của cùng một bản postmortem. Chúng tôi nhận thấy rằng tính trung bình, việc xử lý các tác vụ liên quan đến một incident on-call — phân tích root cause, khắc phục (remediation), và các hoạt động follow-up như viết postmortem và sửa bug — mất 6 giờ. Từ đó suy ra số lượng incident tối đa mỗi ngày là 2 incident cho mỗi ca trực on-call 12 giờ. Để giữ trong giới hạn trên này, phân bố các sự kiện gây page nên rất phẳng theo thời gian, với giá trị trung vị (median) nhiều khả năng bằng 0: nếu một thành phần (component) hay một vấn đề nào đó gây ra page mỗi ngày (số incident trung vị/ngày > 1), thì nhiều khả năng đến một lúc nào đó sẽ có thứ khác hỏng, từ đó gây ra nhiều incident hơn mức được phép.

> _**Giải thích:** Trung vị (median) số incident/ngày = 0 nghĩa là phần lớn các ngày KHÔNG có incident nào. Nếu ngày nào cũng có ít nhất một page thì đội đã "kín lịch chữa cháy", không còn dư địa cho lúc thứ khác hỏng thêm — dấu hiệu hệ thống quá mong manh._

Nếu giới hạn này tạm thời bị vượt quá, ví dụ trong một quý, thì cần áp dụng các biện pháp chấn chỉnh (corrective measure) để đảm bảo rằng tải vận hành (operational load) quay trở lại trạng thái bền vững (xem "Quá tải vận hành" (Operational Overload) ở trang 130 và Chương 30).

## Đãi ngộ (Compensation)

Cần phải xem xét đến chế độ đãi ngộ (compensation) thỏa đáng cho việc hỗ trợ ngoài giờ. Các tổ chức khác nhau xử lý chuyện đãi ngộ on-call theo những cách khác nhau; Google đưa ra lựa chọn nghỉ bù (time-off-in-lieu) hoặc trả thẳng bằng tiền mặt, với mức trần (cap) là một tỷ lệ nào đó so với tổng lương. Trong thực tế, mức trần đãi ngộ này thể hiện một giới hạn về lượng công việc on-call mà bất kỳ cá nhân nào sẽ đảm nhận. Cấu trúc đãi ngộ này vừa đảm bảo tạo động lực để mọi người tham gia vào nhiệm vụ on-call theo đúng yêu cầu của đội, vừa thúc đẩy một sự phân bổ công việc on-call cân bằng, đồng thời hạn chế những mặt trái tiềm tàng của việc on-call quá mức, chẳng hạn như burnout (kiệt sức) hoặc không có đủ thời gian cho công việc dự án.

---

¹ Một phiên bản trước đó của chương này đã xuất hiện dưới dạng một bài báo trên ;login: (tháng 10 năm 2015, tập 40, số 5).


## Cảm giác An toàn (Feeling Safe)

Như đã đề cập trước đó, các team SRE hỗ trợ những hệ thống quan trọng nhất của Google. Việc làm SRE on-call (trực hệ thống) thường đồng nghĩa với việc đảm nhận trách nhiệm đối với các hệ thống hướng đến người dùng, có vai trò sống còn về doanh thu, hoặc với hạ tầng cần thiết để giữ cho các hệ thống đó luôn hoạt động. Phương pháp luận của SRE trong việc suy nghĩ và xử lý các vấn đề là yếu tố thiết yếu cho việc vận hành đúng đắn các dịch vụ.

Nghiên cứu hiện đại xác định hai cách suy nghĩ khác biệt mà một cá nhân có thể lựa chọn, một cách có ý thức hoặc vô thức, khi đối mặt với thử thách [Kah11]:

- Hành động mang tính trực giác, tự động và nhanh chóng
- Các chức năng nhận thức mang tính lý trí, tập trung và có chủ đích

Khi xử lý những sự cố (outage) liên quan đến các hệ thống phức tạp, lựa chọn thứ hai trong hai cách này có nhiều khả năng tạo ra kết quả tốt hơn và dẫn đến việc xử lý incident (sự cố) được lên kế hoạch kỹ lưỡng.

Để đảm bảo rằng các kỹ sư đang ở trong trạng thái tinh thần phù hợp nhằm tận dụng được cách tư duy thứ hai, điều quan trọng là phải giảm bớt sự căng thẳng liên quan đến việc on-call. Tầm quan trọng và tác động của các dịch vụ, cùng với hậu quả của những sự cố tiềm tàng, có thể tạo ra áp lực đáng kể lên các kỹ sư on-call, gây tổn hại đến sự khỏe mạnh tinh thần (well-being) của từng thành viên trong team và có thể khiến các SRE đưa ra những lựa chọn sai lầm gây nguy hiểm cho tính sẵn sàng (availability) của dịch vụ. Các hormone gây căng thẳng như cortisol và hormone giải phóng corticotropin (corticotropin-releasing hormone — CRH) được biết là gây ra những hệ quả về hành vi — bao gồm cả nỗi sợ hãi — có thể làm suy giảm các chức năng nhận thức và dẫn đến việc ra quyết định kém tối ưu [Chr09].

Dưới ảnh hưởng của các hormone gây căng thẳng này, cách tiếp cận nhận thức có chủ đích hơn thường bị thay thế bởi hành động thiếu suy xét và thiếu cân nhắc (nhưng tức thì), dẫn đến khả năng lạm dụng các phương pháp suy nghiệm (heuristic). Heuristic là những hành vi rất dễ bị cám dỗ thực hiện khi đang on-call. Ví dụ, khi cùng một alert (cảnh báo) gửi pager (máy nhắn tin báo trực) đến lần thứ tư trong tuần, và ba lần page trước đó đều bắt nguồn từ một hệ thống hạ tầng bên ngoài, người ta sẽ cực kỳ dễ bị cám dỗ để mắc phải thiên kiến xác nhận (confirmation bias) bằng cách tự động gán lần xuất hiện thứ tư của vấn đề này với nguyên nhân của những lần trước.

> _**Giải thích:** Heuristic là "lối đi tắt" tư duy — kết luận nhanh dựa trên kinh nghiệm thay vì phân tích đầy đủ. Confirmation bias là xu hướng chỉ tin vào bằng chứng khớp với giả định sẵn có. Trong on-call, mặc định "lại là lỗi cũ" có thể khiến bạn bỏ lỡ một nguyên nhân hoàn toàn mới đang ẩn nấp._

Mặc dù trực giác và phản ứng nhanh có vẻ là những đặc tính đáng mong muốn giữa lúc đang xử lý incident, chúng cũng có những mặt trái. Trực giác có thể sai và thường ít được hỗ trợ bởi dữ liệu rõ ràng. Vì vậy, đi theo trực giác có thể khiến một kỹ sư lãng phí thời gian theo đuổi một hướng lập luận vốn đã sai ngay từ đầu. Phản ứng nhanh bắt rễ sâu trong thói quen, và những phản ứng theo thói quen là thiếu cân nhắc, đồng nghĩa với việc chúng có thể dẫn đến thảm họa. Phương pháp luận lý tưởng trong việc xử lý incident đạt được sự cân bằng hoàn hảo giữa việc thực hiện các bước với nhịp độ mong muốn khi đã có đủ dữ liệu để đưa ra một quyết định hợp lý, đồng thời xem xét một cách phản biện các giả định của bạn.

Điều quan trọng là các SRE on-call hiểu rằng họ có thể dựa vào một số nguồn lực giúp cho trải nghiệm on-call bớt đáng sợ hơn so với vẻ bề ngoài. Những nguồn lực on-call quan trọng nhất là:

- Các lộ trình leo thang (escalation path) rõ ràng
- Các quy trình xử lý incident được định nghĩa rõ ràng
- Một văn hóa postmortem (báo cáo phân tích sau sự cố) không đổ lỗi (blameless) ([Loo10], [All12])

Các team phát triển (developer team) của những hệ thống được SRE hỗ trợ thường tham gia vào một vòng trực on-call 24/7, và luôn luôn có thể leo thang (escalate) lên các team đối tác này khi cần thiết. Việc leo thang sự cố một cách phù hợp nhìn chung là một cách phản ứng có nguyên tắc đối với những sự cố nghiêm trọng có nhiều khía cạnh chưa rõ.

Khi xử lý các incident, nếu vấn đề đủ phức tạp đến mức liên quan đến nhiều team, hoặc nếu sau một số bước điều tra mà vẫn chưa thể ước lượng được giới hạn trên cho khoảng thời gian kéo dài của incident, thì việc áp dụng một giao thức xử lý incident chính thức có thể hữu ích. SRE của Google sử dụng giao thức được mô tả trong Chương 14, vốn cung cấp một bộ các bước dễ làm theo và được định nghĩa rõ ràng, hỗ trợ kỹ sư on-call theo đuổi một cách hợp lý việc giải quyết incident một cách thỏa đáng cùng với toàn bộ sự trợ giúp cần thiết. Giao thức này được hỗ trợ nội bộ bởi một công cụ trên nền web, vốn tự động hóa hầu hết các hành động xử lý incident, chẳng hạn như chuyển giao vai trò, ghi lại và truyền đạt các cập nhật trạng thái. Công cụ này cho phép những người quản lý incident tập trung vào việc xử lý incident, thay vì dành thời gian và công sức nhận thức cho những hành động đơn điệu như định dạng email hay cập nhật nhiều kênh liên lạc cùng một lúc.

Cuối cùng, khi một incident xảy ra, điều quan trọng là phải đánh giá điều gì đã sai, nhận ra điều gì đã làm tốt, và hành động để ngăn những lỗi tương tự tái diễn trong tương lai. Các team SRE phải viết postmortem sau những incident nghiêm trọng và mô tả chi tiết một dòng thời gian đầy đủ về những sự kiện đã xảy ra. Bằng cách tập trung vào các sự kiện thay vì con người, những postmortem này mang lại giá trị đáng kể. Thay vì quy lỗi cho các cá nhân, chúng rút ra giá trị từ việc phân tích có hệ thống các incident trên production (môi trường vận hành thực tế). Sai lầm vẫn xảy ra, và phần mềm cần đảm bảo rằng chúng ta mắc càng ít sai lầm càng tốt. Nhận ra các cơ hội tự động hóa là một trong những cách tốt nhất để ngăn ngừa lỗi do con người [Loo10].

## Tránh Tải vận hành Không phù hợp (Avoiding Inappropriate Operational Load)

Như đã đề cập trong mục "On-Call Cân bằng" ở trang 127, các SRE dành tối đa 50% thời gian của họ cho công việc vận hành. Điều gì xảy ra nếu các hoạt động vận hành vượt quá giới hạn này?

### Quá tải vận hành (Operational Overload)

Team SRE và ban lãnh đạo có trách nhiệm đưa các mục tiêu cụ thể vào trong việc lập kế hoạch công việc hằng quý nhằm đảm bảo rằng khối lượng công việc trở về mức bền vững. Việc tạm thời "cho mượn" một SRE giàu kinh nghiệm sang một team đang quá tải, được thảo luận trong Chương 30, có thể tạo ra đủ khoảng thở để team đó có thể đạt được tiến triển trong việc giải quyết các vấn đề.

Lý tưởng nhất, các triệu chứng của tình trạng quá tải vận hành nên đo lường được, để các mục tiêu có thể được định lượng (ví dụ: số lượng ticket mỗi ngày < 5, số sự kiện paging mỗi ca trực < 2).

Việc cấu hình monitoring (giám sát) sai là một nguyên nhân phổ biến của tình trạng quá tải vận hành. Các paging alert nên được căn chỉnh khớp với những triệu chứng đe dọa đến các SLO (Service Level Objective — mục tiêu mức độ dịch vụ) của một dịch vụ. Tất cả các paging alert cũng nên có thể hành động được (actionable). Các alert mức ưu tiên thấp làm phiền kỹ sư on-call mỗi giờ (hoặc thường xuyên hơn) sẽ làm gián đoạn năng suất, và sự mệt mỏi mà những alert như vậy gây ra cũng có thể khiến các alert nghiêm trọng bị xử lý với ít sự chú ý hơn mức cần thiết. Xem Chương 29 để thảo luận thêm.

Việc kiểm soát số lượng alert mà các kỹ sư on-call nhận được cho một incident đơn lẻ cũng rất quan trọng. Đôi khi một tình trạng bất thường đơn lẻ có thể sinh ra nhiều alert, vì vậy điều quan trọng là phải điều tiết sự phát tán alert (alert fan-out) bằng cách đảm bảo rằng các alert có liên quan được nhóm lại với nhau bởi hệ thống monitoring hoặc alerting (cảnh báo). Nếu vì bất kỳ lý do gì mà các alert trùng lặp hoặc không cung cấp thông tin được sinh ra trong một incident, thì việc tắt tiếng (silence) những alert đó có thể tạo ra sự yên tĩnh cần thiết để kỹ sư on-call tập trung vào chính incident đó. Những alert gây nhiễu (noisy) vốn thường xuyên sinh ra nhiều hơn một alert cho mỗi incident nên được tinh chỉnh để tiệm cận tỷ lệ 1:1 giữa alert và incident. Làm như vậy cho phép kỹ sư on-call tập trung vào incident thay vì phải triage (phân loại, sàng lọc) các alert trùng lặp.

Đôi khi những thay đổi gây ra quá tải vận hành lại không nằm trong tầm kiểm soát của các team SRE. Ví dụ, các developer ứng dụng có thể đưa vào những thay đổi khiến hệ thống trở nên nhiễu hơn, kém tin cậy hơn, hoặc cả hai. Trong trường hợp này, việc hợp tác cùng các developer ứng dụng để đặt ra những mục tiêu chung nhằm cải thiện hệ thống là điều phù hợp.

Trong những trường hợp cực đoan, các team SRE có thể có lựa chọn "trả lại pager" — SRE có thể yêu cầu team developer phải on-call độc quyền cho hệ thống cho đến khi nó đáp ứng được các tiêu chuẩn của team SRE đang xét. Việc trả lại pager không xảy ra thường xuyên lắm, bởi vì gần như luôn luôn có thể hợp tác với team developer để giảm tải vận hành và làm cho một hệ thống nhất định trở nên đáng tin cậy hơn. Tuy nhiên, trong một số trường hợp, có thể cần đến những thay đổi phức tạp hoặc mang tính kiến trúc trải dài qua nhiều quý để làm cho một hệ thống trở nên bền vững từ góc độ vận hành. Trong những trường hợp như vậy, team SRE không nên phải chịu một mức tải vận hành quá mức. Thay vào đó, việc thương lượng để tái tổ chức các trách nhiệm on-call với team phát triển là điều phù hợp, có thể bằng cách định tuyến một phần hoặc toàn bộ các paging alert đến developer on-call. Một giải pháp như vậy thường là một biện pháp tạm thời, trong khoảng thời gian đó team SRE và team developer hợp tác với nhau để đưa dịch vụ vào tình trạng tốt hơn nhằm được team SRE tiếp nhận (on-board) trở lại.

Khả năng thương lượng lại các trách nhiệm on-call giữa team SRE và team phát triển sản phẩm chứng tỏ sự cân bằng quyền lực giữa các team.[^2] Mối quan hệ làm việc này cũng minh họa cách mà sự căng thẳng lành mạnh giữa hai team này cùng những giá trị mà chúng đại diện — độ tin cậy (reliability) so với tốc độ ra tính năng (feature velocity) — thường được giải quyết theo hướng mang lại lợi ích to lớn cho dịch vụ, và rộng hơn là cho cả công ty nói chung.

### Một Kẻ thù Nguy hiểm: Tải vận hành Quá thấp (A Treacherous Enemy: Operational Underload)

On-call cho một hệ thống yên ắng là điều thật hạnh phúc, nhưng điều gì xảy ra nếu hệ thống quá yên ắng, hoặc khi các SRE không on-call đủ thường xuyên? Tình trạng tải vận hành quá thấp (operational underload) là điều không đáng mong muốn đối với một team SRE. Việc mất kết nối với production trong những khoảng thời gian dài có thể dẫn đến các vấn đề về sự tự tin, cả về mặt tự tin thái quá lẫn thiếu tự tin, trong khi những lỗ hổng kiến thức chỉ được phát hiện ra khi một incident xảy ra.

Để chống lại khả năng này, các team SRE nên được định cỡ quy mô (size) sao cho mỗi kỹ sư đều được on-call ít nhất một hoặc hai lần mỗi quý, qua đó đảm bảo rằng mỗi thành viên trong team được tiếp xúc với production một cách đầy đủ. Các bài tập "Wheel of Misfortune" ("Vòng quay Bất hạnh", được thảo luận trong Chương 28) cũng là những hoạt động team hữu ích, có thể giúp mài giũa và cải thiện các kỹ năng troubleshooting (gỡ rối, chẩn đoán sự cố) cũng như kiến thức về dịch vụ. Google cũng có một sự kiện khôi phục sau thảm họa (disaster recovery) thường niên trên toàn công ty mang tên DiRT (Disaster Recovery Training — Huấn luyện Khôi phục sau Thảm họa), kết hợp các bài tập lý thuyết và thực hành để thực hiện việc kiểm thử kéo dài nhiều ngày trên các hệ thống hạ tầng và các dịch vụ riêng lẻ; xem [Kri12].

## Kết luận (Conclusions)

Cách tiếp cận on-call được mô tả trong chương này đóng vai trò như một bộ hướng dẫn cho tất cả các team SRE ở Google và là chìa khóa để nuôi dưỡng một môi trường làm việc bền vững và có thể quản lý được. Cách tiếp cận on-call của Google đã giúp chúng tôi sử dụng công việc kỹ thuật (engineering work) như là phương tiện chính để mở rộng quy mô (scale) các trách nhiệm về production và duy trì độ tin cậy cùng tính sẵn sàng ở mức cao, bất chấp sự phức tạp ngày càng tăng và số lượng ngày càng nhiều các hệ thống và dịch vụ mà các SRE phải chịu trách nhiệm.

Mặc dù cách tiếp cận này có thể không áp dụng được ngay lập tức cho mọi bối cảnh mà ở đó các kỹ sư cần phải on-call cho các dịch vụ IT, chúng tôi tin rằng nó đại diện cho một mô hình vững chắc mà các tổ chức có thể áp dụng khi mở rộng quy mô để đáp ứng một khối lượng công việc on-call ngày càng tăng.

[^2]: Để thảo luận thêm về sự căng thẳng tự nhiên giữa team SRE và team phát triển sản phẩm, xem Chương 1.


