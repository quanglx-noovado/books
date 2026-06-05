# Chương 15 · Postmortem Culture: Learning from Failure (Văn hóa Postmortem: Học từ thất bại)

> Bản dịch tiếng Việt sách **"Site Reliability Engineering"** (Google, O'Reilly 2016). Dịch **đầy đủ, không lược bỏ** (đã qua verify đối chiếu); giữ nguyên thuật ngữ kỹ thuật/SRE tiếng Anh (postmortem, blameless, root cause, action item), kèm giải thích _in nghiêng_ ở chỗ cần ngữ cảnh. Dùng cho mục đích học cá nhân.



_Viết bởi John Lunney và Sue Lueder_
_Biên tập bởi Gary O'Connor_

> The cost of failure is education.
> — Devin Carraway
>
> _(Cái giá của thất bại chính là sự học hỏi. — Devin Carraway)_

Với tư cách là các SRE (Site Reliability Engineer — kỹ sư đảm bảo độ tin cậy của hệ thống), chúng tôi làm việc với những hệ thống phân tán (distributed system) quy mô lớn và phức tạp. Chúng tôi không ngừng nâng cao dịch vụ của mình bằng các tính năng mới và bổ sung các hệ thống mới. Incident (sự cố) và outage (gián đoạn dịch vụ) là điều không thể tránh khỏi do quy mô và tốc độ thay đổi của chúng tôi. Khi một incident xảy ra, chúng tôi khắc phục vấn đề gốc rễ bên dưới, và các dịch vụ trở lại điều kiện vận hành bình thường. Trừ khi chúng tôi có sẵn một quy trình chính thức nào đó để học hỏi từ những incident này, chúng có thể tái diễn vô tận. Nếu không được kiểm soát, các incident có thể nhân lên về độ phức tạp hoặc thậm chí gây hiệu ứng dây chuyền (cascade), làm quá tải một hệ thống cùng những người vận hành nó và cuối cùng ảnh hưởng đến người dùng của chúng tôi. Vì vậy, postmortem (bản phân tích sau sự cố) là một công cụ thiết yếu đối với SRE.

Khái niệm postmortem đã rất quen thuộc trong ngành công nghệ [All12]. Một postmortem là bản ghi chép thành văn về một incident, tác động của nó, các hành động đã thực hiện để giảm thiểu hoặc giải quyết nó, (các) root cause (nguyên nhân gốc rễ), và các hành động tiếp theo (follow-up action) nhằm ngăn incident tái diễn. Chương này mô tả các tiêu chí để quyết định khi nào nên tiến hành postmortem, một số best practice (thực hành tốt nhất) xoay quanh postmortem, và lời khuyên về cách nuôi dưỡng một văn hóa postmortem dựa trên kinh nghiệm mà chúng tôi đã tích lũy qua nhiều năm.

## Triết lý postmortem của Google (Google's Postmortem Philosophy)

Các mục tiêu chính của việc viết một postmortem là để đảm bảo rằng incident được ghi chép lại, rằng tất cả (các) root cause góp phần gây ra sự cố đều được hiểu rõ, và đặc biệt là, các hành động phòng ngừa (preventive action) hiệu quả được đưa vào áp dụng nhằm giảm khả năng và/hoặc tác động của việc tái diễn. Một khảo sát chi tiết về các kỹ thuật phân tích root-cause nằm ngoài phạm vi của chương này (thay vào đó, xem [Roo04]); tuy nhiên, các bài viết, best practice và công cụ thì rất phong phú trong lĩnh vực chất lượng hệ thống (system quality). Các đội của chúng tôi sử dụng nhiều kỹ thuật khác nhau để phân tích root-cause và chọn kỹ thuật phù hợp nhất với dịch vụ của mình. Postmortem được kỳ vọng phải có sau bất kỳ sự kiện không mong muốn đáng kể nào. Viết một postmortem không phải là hình phạt — đó là một cơ hội học hỏi cho toàn công ty. Quy trình postmortem quả thực có một cái giá nội tại về mặt thời gian hoặc công sức, vì vậy chúng tôi cân nhắc thận trọng khi nào nên viết một bản. Các đội có một mức linh hoạt nội bộ nhất định, nhưng những yếu tố kích hoạt (trigger) postmortem phổ biến bao gồm:

- Thời gian gián đoạn (downtime) hoặc suy giảm chất lượng (degradation) mà người dùng nhìn thấy được, vượt quá một ngưỡng nhất định
- Mất dữ liệu (data loss) dưới bất kỳ hình thức nào
- Sự can thiệp của kỹ sư on-call (trực sự cố) (rollback bản phát hành, định tuyến lại lưu lượng, v.v.)
- Thời gian giải quyết vượt quá một ngưỡng nào đó
- Một sự cố giám sát (monitoring failure) (thường ngụ ý rằng incident được phát hiện thủ công)

Điều quan trọng là phải định nghĩa các tiêu chí postmortem trước khi một incident xảy ra, để mọi người đều biết khi nào cần có postmortem. Ngoài những trigger khách quan này, bất kỳ stakeholder (bên liên quan) nào cũng có thể yêu cầu một postmortem cho một sự kiện.

Blameless postmortem (postmortem không quy trách nhiệm cá nhân) là một nguyên lý cốt lõi của văn hóa SRE. Để một postmortem thực sự blameless, nó phải tập trung vào việc xác định các nguyên nhân góp phần gây ra incident mà không quy tội cho bất kỳ cá nhân hay đội nào vì hành vi sai trái hoặc không phù hợp. Một postmortem được viết một cách blameless giả định rằng tất cả những người liên quan đến một incident đều có thiện chí và đã làm điều đúng đắn với những thông tin họ có. Nếu một văn hóa chỉ trỏ (finger pointing) và làm bẽ mặt các cá nhân hay đội vì đã làm điều "sai" chiếm ưu thế, mọi người sẽ không đưa các vấn đề ra ánh sáng vì sợ bị trừng phạt.

Văn hóa blameless bắt nguồn từ ngành y tế và ngành hàng không (avionics), nơi mà sai lầm có thể gây chết người. Những ngành này nuôi dưỡng một môi trường mà ở đó mỗi "sai lầm" đều được xem là một cơ hội để củng cố hệ thống. Khi các postmortem chuyển từ việc phân bổ trách nhiệm sang việc điều tra những lý do mang tính hệ thống vì sao một cá nhân hay đội có thông tin không đầy đủ hoặc không chính xác, thì các kế hoạch phòng ngừa hiệu quả mới có thể được đưa vào áp dụng. Bạn không thể "sửa" con người, nhưng bạn có thể sửa các hệ thống và quy trình để hỗ trợ tốt hơn cho con người trong việc đưa ra những lựa chọn đúng đắn khi thiết kế và bảo trì các hệ thống phức tạp.

> _**Giải thích:** Tư tưởng cốt lõi là: lỗi của con người thường là triệu chứng của một hệ thống được thiết kế kém, chứ không phải nguyên nhân thực sự. Thay vì hỏi "ai làm sai", ta hỏi "vì sao hệ thống lại để người đó dễ dàng làm sai đến vậy" và sửa chính hệ thống đó._

Khi một outage xảy ra, postmortem không được viết ra như một thủ tục hình thức để rồi bị quên lãng. Thay vào đó, postmortem được các kỹ sư xem như một cơ hội không chỉ để khắc phục một điểm yếu, mà còn để làm cho Google trở nên kiên cường (resilient) hơn về tổng thể. Trong khi một blameless postmortem không đơn thuần xả nỗi bực dọc bằng cách chỉ trỏ, nó nên chỉ ra ở đâu và bằng cách nào các dịch vụ có thể được cải thiện. Dưới đây là hai ví dụ:

**Chỉ trỏ (Pointing fingers)**
"Chúng ta cần viết lại toàn bộ cái hệ thống backend phức tạp đó! Nó đã hỏng hàng tuần suốt ba quý vừa qua và tôi chắc rằng tất cả chúng ta đều đã chán ngấy việc sửa lặt vặt từng chút một. Nói thật, nếu tôi còn bị page (gọi báo sự cố) thêm một lần nữa thì tôi sẽ tự mình viết lại nó…"

**Blameless (Không quy trách nhiệm cá nhân)**
"Một action item (hạng mục hành động) viết lại toàn bộ hệ thống backend thực sự có thể ngăn những cuộc page khó chịu này tiếp tục xảy ra, và sổ tay bảo trì cho phiên bản hiện tại khá dài và thực sự rất khó để được đào tạo đầy đủ. Tôi chắc rằng những người on-call trong tương lai của chúng ta sẽ cảm ơn chúng ta!"

### Best Practice: Tránh quy trách nhiệm và giữ tính xây dựng (Avoid Blame and Keep It Constructive)

Blameless postmortem có thể khó viết, bởi vì định dạng postmortem nêu rõ ràng những hành động đã dẫn đến incident. Việc loại bỏ sự quy trách nhiệm khỏi một postmortem mang lại cho mọi người sự tự tin để escalate (báo lên cấp cao hơn) các vấn đề mà không sợ hãi. Cũng quan trọng không kém là không nên kỳ thị việc một người hay một đội thường xuyên tạo ra postmortem. Một bầu không khí quy trách nhiệm có nguy cơ tạo ra một văn hóa mà ở đó các incident và vấn đề bị giấu nhẹm đi, dẫn đến rủi ro lớn hơn cho tổ chức [Boy13].

## Cộng tác và chia sẻ kiến thức (Collaborate and Share Knowledge)

Chúng tôi đề cao sự cộng tác (collaboration), và quy trình postmortem cũng không ngoại lệ. Quy trình làm việc (workflow) của postmortem bao gồm sự cộng tác và chia sẻ kiến thức ở mọi giai đoạn.

Các tài liệu postmortem của chúng tôi là Google Docs, sử dụng một template (mẫu) nội bộ (xem Phụ lục D). Bất kể bạn dùng công cụ cụ thể nào, hãy tìm những tính năng then chốt sau đây:

### Cộng tác thời gian thực (Real-time collaboration)

Cho phép thu thập nhanh chóng dữ liệu và ý tưởng. Thiết yếu trong giai đoạn đầu tạo ra một postmortem.

### Một hệ thống bình luận/chú thích mở (An open commenting/annotation system)

Giúp việc crowdsourcing (huy động ý tưởng từ đám đông) các giải pháp trở nên dễ dàng và cải thiện độ bao phủ.

### Thông báo qua email (Email notifications)

Có thể được gửi đến các cộng tác viên trong tài liệu hoặc được dùng để lôi kéo những người khác cùng đóng góp ý kiến.

Việc viết một postmortem cũng bao gồm khâu review (rà soát) chính thức và publication (công bố). Trên thực tế, các đội chia sẻ bản nháp postmortem đầu tiên trong nội bộ và mời một nhóm các kỹ sư cấp cao đánh giá bản nháp về mức độ đầy đủ. Các tiêu chí review có thể bao gồm:

- Dữ liệu incident then chốt có được thu thập để lưu lại cho hậu thế không?
- Các đánh giá tác động (impact assessment) đã đầy đủ chưa?
- Root cause đã được đào sâu đầy đủ chưa?
- Kế hoạch hành động có phù hợp không và các bản vá lỗi (bug fix) phát sinh có được đặt ở mức độ ưu tiên (priority) phù hợp không?
- Chúng ta đã chia sẻ kết quả với các stakeholder liên quan chưa?

Sau khi đợt review ban đầu hoàn tất, postmortem được chia sẻ rộng rãi hơn, thường là với đội kỹ sư lớn hơn hoặc trên một mailing list (danh sách email) nội bộ. Mục tiêu của chúng tôi là chia sẻ các postmortem đến lượng khán giả rộng nhất có thể, những người sẽ hưởng lợi từ kiến thức hoặc bài học được truyền đạt. Google có những quy tắc nghiêm ngặt xung quanh việc truy cập bất kỳ mẩu thông tin nào có thể nhận dạng một người dùng,[^1] và ngay cả những tài liệu nội bộ như postmortem cũng không bao giờ chứa thông tin như vậy.

### Best Practice: Không để postmortem nào không được review (No Postmortem Left Unreviewed)

Một postmortem không được review thì cũng coi như chưa từng tồn tại. Để đảm bảo rằng mỗi bản nháp hoàn chỉnh đều được review, chúng tôi khuyến khích các buổi review postmortem định kỳ. Trong những buổi họp này, điều quan trọng là phải khép lại mọi cuộc thảo luận và bình luận đang diễn ra, ghi lại các ý tưởng, và chốt lại trạng thái cuối cùng.

Một khi những người liên quan đã hài lòng với tài liệu và các action item của nó, postmortem sẽ được thêm vào kho lưu trữ (repository) các incident trong quá khứ của đội hoặc tổ chức.[^2] Việc chia sẻ minh bạch giúp người khác dễ dàng tìm thấy và học hỏi từ postmortem hơn.

[^1]: Xem http://www.google.com/policies/privacy/.
[^2]: Nếu bạn muốn tự xây kho lưu trữ của riêng mình, Etsy đã phát hành Morgue, một công cụ để quản lý postmortem.


## Giới thiệu văn hóa Postmortem (Introducing a Postmortem Culture)

Giới thiệu một văn hóa postmortem vào tổ chức của bạn thì nói dễ hơn làm; một nỗ lực như vậy đòi hỏi sự bồi đắp và củng cố liên tục. Chúng tôi củng cố văn hóa postmortem có tính cộng tác thông qua sự tham gia tích cực của ban lãnh đạo cấp cao vào quá trình review (rà soát) và cộng tác. Ban quản lý có thể khuyến khích văn hóa này, nhưng những blameless postmortem (postmortem không quy trách nhiệm) lý tưởng nhất là sản phẩm từ sự tự thúc đẩy của chính các kỹ sư. Trên tinh thần nuôi dưỡng văn hóa postmortem, các SRE chủ động tạo ra những hoạt động nhằm phổ biến những gì chúng tôi học được về hạ tầng hệ thống. Một vài ví dụ về các hoạt động đó bao gồm:

Postmortem của tháng (Postmortem of the month)

Trong một bản tin (newsletter) hằng tháng, một postmortem thú vị và được viết tốt sẽ được chia sẻ với toàn bộ tổ chức.

Nhóm postmortem trên Google+ (Google+ postmortem group)

Nhóm này chia sẻ và thảo luận các postmortem nội bộ lẫn bên ngoài, các best practice (thực hành tốt nhất), cùng những bình luận về postmortem.

Các câu lạc bộ đọc postmortem (Postmortem reading clubs)

Các nhóm tổ chức những câu lạc bộ đọc postmortem định kỳ, trong đó một postmortem thú vị hoặc có tác động lớn được mang ra bàn luận (kèm theo vài món ăn nhẹ ngon miệng) để đối thoại cởi mở giữa những người tham gia incident (sự cố), những người không tham gia, và các Googler (nhân viên Google) mới về chuyện gì đã xảy ra, sự cố đó mang lại những bài học gì, và hệ quả sau sự cố ra sao. Thông thường, postmortem đang được review đã có từ vài tháng hoặc thậm chí vài năm trước!

Wheel of Misfortune (Vòng quay Bất hạnh)

Các SRE mới thường được trải nghiệm bài tập Wheel of Misfortune (xem mục "Disaster Role Playing" ở trang 401), trong đó một postmortem trước đây được tái hiện với một dàn kỹ sư đóng các vai như được mô tả trong postmortem. Vị incident commander (chỉ huy sự cố) gốc cũng tham dự để giúp trải nghiệm trở nên "thật" nhất có thể.

> _**Giải thích:** "Wheel of Misfortune" là một bài tập diễn tập sự cố mang tính trò chơi: người dẫn dắt mô phỏng lại một outage (sự cố ngừng dịch vụ) đã từng xảy ra, còn các kỹ sư phải phản ứng như thể đang xử lý sự cố thật để rèn luyện kỹ năng on-call._

Một trong những thách thức lớn nhất khi giới thiệu postmortem vào một tổ chức là một số người có thể nghi ngờ giá trị của chúng khi cân nhắc đến chi phí chuẩn bị. Những chiến lược sau đây có thể giúp đối mặt với thách thức này:

- Đưa postmortem vào quy trình làm việc (workflow) một cách từ tốn. Một giai đoạn thử nghiệm với vài postmortem hoàn chỉnh và thành công có thể giúp chứng minh giá trị của chúng, đồng thời giúp xác định những tiêu chí nào nên kích hoạt việc viết một postmortem.
- Đảm bảo rằng việc viết những postmortem hiệu quả là một thực hành được tưởng thưởng và tôn vinh, cả công khai qua các phương thức xã hội đã đề cập ở trên, lẫn thông qua quản lý hiệu suất (performance management) cá nhân và nhóm.
- Khuyến khích sự ghi nhận và tham gia của ban lãnh đạo cấp cao. Ngay cả Larry Page cũng nói về giá trị to lớn của postmortem!

> **Best Practice (Thực hành tốt nhất): Tưởng thưởng một cách rõ ràng cho những người làm điều đúng đắn**
>
> Hai nhà sáng lập Google là Larry Page và Sergey Brin chủ trì TGIF, một buổi họp toàn công ty (all-hands) hằng tuần được tổ chức trực tiếp tại trụ sở của chúng tôi ở Mountain View, California, và phát sóng đến các văn phòng Google trên khắp thế giới. Một buổi TGIF năm 2014 đã tập trung vào chủ đề "The Art of the Postmortem" (Nghệ thuật viết Postmortem), với phần thảo luận của SRE về các sự cố có tác động lớn. Một SRE đã kể về một bản release (phát hành) mà anh ấy vừa đẩy lên gần đây; dù đã test (kiểm thử) kỹ lưỡng, một tương tác ngoài dự kiến đã vô tình làm sập một dịch vụ trọng yếu trong bốn phút. Sự cố chỉ kéo dài bốn phút vì vị SRE đã đủ tỉnh táo để rollback (quay lui) thay đổi ngay lập tức, ngăn chặn một outage dài hơn và quy mô lớn hơn nhiều. Không chỉ ngay sau đó kỹ sư này nhận được hai peer bonus³ (thưởng từ đồng nghiệp) để ghi nhận cách xử lý sự cố nhanh nhạy và điềm tĩnh của anh, mà anh còn nhận được một tràng pháo tay lớn từ khán giả TGIF, trong đó có cả các nhà sáng lập công ty và hàng nghìn Googler. Ngoài một diễn đàn công khai như vậy, Google còn có một loạt mạng xã hội nội bộ giúp lan tỏa lời khen của đồng nghiệp dành cho những postmortem được viết tốt và cách xử lý sự cố xuất sắc. Đây là một trong nhiều ví dụ cho thấy sự ghi nhận những đóng góp này đến từ đồng nghiệp, từ các CEO, và từ tất cả mọi người ở giữa.⁴

> **Best Practice (Thực hành tốt nhất): Hỏi xin phản hồi về tính hiệu quả của postmortem**
>
> Tại Google, chúng tôi nỗ lực giải quyết các vấn đề ngay khi chúng phát sinh và chia sẻ những cải tiến trong nội bộ. Chúng tôi thường xuyên khảo sát các nhóm về việc quy trình postmortem đang hỗ trợ mục tiêu của họ ra sao và quy trình đó có thể được cải thiện như thế nào. Chúng tôi đặt những câu hỏi như: Văn hóa này có đang hỗ trợ công việc của bạn không? Việc viết một postmortem có kéo theo quá nhiều toil (công việc lặp đi lặp lại, xem Chương 5) không? Nhóm của bạn khuyến nghị những best practice nào cho các nhóm khác? Bạn muốn thấy những loại công cụ nào được phát triển? Kết quả khảo sát mang lại cho các SRE đang trực tiếp "lăn lộn ngoài chiến hào" cơ hội đề xuất những cải tiến nhằm tăng tính hiệu quả của văn hóa postmortem.

Vượt ra ngoài các khía cạnh vận hành của quản lý sự cố (incident management) và việc theo dõi xử lý hậu sự cố, thực hành postmortem đã được dệt vào văn hóa của Google: giờ đây đã trở thành một chuẩn mực văn hóa rằng bất kỳ sự cố đáng kể nào cũng được tiếp nối bằng một postmortem toàn diện.

## Kết luận và những cải tiến không ngừng (Conclusion and Ongoing Improvements)

Chúng tôi có thể tự tin nói rằng nhờ khoản đầu tư liên tục vào việc bồi đắp văn hóa postmortem, Google hứng chịu ít outage hơn và mang lại trải nghiệm người dùng tốt hơn. Nhóm làm việc "Postmortems at Google" (Postmortem tại Google) của chúng tôi là một ví dụ về cam kết của chúng tôi đối với văn hóa blameless postmortem. Nhóm này điều phối các nỗ lực postmortem trên toàn công ty: tập hợp các template (mẫu) postmortem, tự động hóa việc tạo postmortem bằng dữ liệu từ những công cụ được sử dụng trong một sự cố, và giúp tự động hóa việc trích xuất dữ liệu từ các postmortem để chúng tôi có thể thực hiện phân tích xu hướng (trend analysis). Chúng tôi đã có thể cộng tác về các best practice từ những sản phẩm khác biệt nhau như YouTube, Google Fiber, Gmail, Google Cloud, AdWords và Google Maps. Mặc dù các sản phẩm này khá đa dạng, tất cả đều tiến hành postmortem với mục tiêu chung là học hỏi từ những giờ phút đen tối nhất của mình.

Với số lượng lớn postmortem được tạo ra mỗi tháng trên khắp Google, các công cụ để tổng hợp postmortem đang ngày càng trở nên hữu ích hơn. Những công cụ này giúp chúng tôi nhận diện các chủ đề chung và những lĩnh vực cần cải thiện vượt qua ranh giới giữa các sản phẩm. Để hỗ trợ việc đọc hiểu và phân tích tự động, gần đây chúng tôi đã nâng cấp template postmortem (xem Phụ lục D) với những trường metadata (siêu dữ liệu) bổ sung. Công việc trong tương lai ở lĩnh vực này bao gồm machine learning (học máy) để giúp dự đoán các điểm yếu của chúng tôi, hỗ trợ việc điều tra sự cố theo thời gian thực, và giảm bớt những sự cố trùng lặp.

---

¹ Xem http://www.google.com/policies/privacy/.

² Nếu bạn muốn bắt đầu repository (kho lưu trữ) của riêng mình, Etsy đã phát hành Morgue, một công cụ để quản lý các postmortem.

³ Chương trình Peer Bonus của Google là một cách để các Googler ghi nhận lẫn nhau về những nỗ lực xuất sắc của đồng nghiệp, và đi kèm một khoản thưởng tiền mặt mang tính tượng trưng.

⁴ Để thảo luận sâu hơn về sự cố cụ thể này, xem Chương 13.



