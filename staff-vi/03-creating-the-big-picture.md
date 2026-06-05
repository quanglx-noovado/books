# Chương 3 · Creating the Big Picture (Tạo dựng bức tranh toàn cảnh)

> Bản dịch tiếng Việt sách **"The Staff Engineer's Path"** (Tanya Reilly, O'Reilly 2022). Dịch **đầy đủ, không lược bỏ** (đã qua bước verify đối chiếu); giữ nguyên thuật ngữ ngành/chức danh tiếng Anh (staff engineer, IC, sponsor, scope, vision, strategy…), kèm giải thích _in nghiêng_ ở chỗ cần ngữ cảnh. Dùng cho mục đích học cá nhân.



Đây là câu chuyện tôi thích nhất về một nhóm thiếu mất bức tranh tổng thể (big picture). Một tổ chức tôi từng làm việc sắp có một buổi họp toàn thể (all-hands meeting). Mọi người có thể đề xuất chủ đề trước, và đã có một câu hỏi về một hệ thống trọng yếu — cứ gọi nó là SystemX — vốn đã gây ra một vài sự cố ngừng hoạt động (outage). Tôi được chỉ định (tag) để trả lời. Trong lúc chuẩn bị các luận điểm của mình, tôi nhận được ba tin nhắn riêng (DM) gần như cùng một lúc:

- Tin thứ nhất: "Làm ơn trấn an mọi người rằng chúng ta biết SystemX đã là một vấn đề, nhưng chúng ta đang bổ sung nhân sự cho nhóm hỗ trợ nó và thêm các bản sao (replica) để giúp nó mở rộng quy mô (scale). Chúng ta không dự đoán sẽ có thêm sự cố ngừng hoạt động nữa."
- Cùng lúc đó: "Mừng quá vì có người hỏi câu đó! Chúng ta nên nhấn mạnh rằng SystemX đã bị ngừng hỗ trợ (deprecated) và mọi người nên lên kế hoạch chuyển khỏi nó."
- Và: "Này, bạn có thể nói với mọi người rằng tôi đã lập một nhóm làm việc (working group) để khám phá cách phát triển (evolve) SystemX không. Chúng tôi sẽ công bố kế hoạch vào quý sau. Nếu ai muốn tham gia nhóm làm việc thì liên hệ với tôi nhé."

Diễn đàn công khai (public forum) lẽ ra đã là một cơ hội tuyệt vời để lan tỏa nhận thức về bất kỳ con đường nào trong ba con đường rất hợp lý phía trước đó. Nhưng tại sao lại có tới ba kế hoạch khác nhau?

Ở cuối Chương 2, chúng ta đã hoàn tất việc khám phá tấm bản đồ kho báu hiện có của tổ chức bạn. Nếu nhóm của bạn đã có sẵn một trong số đó — một mục tiêu duy nhất, hấp dẫn, được mọi người hiểu rõ, kèm theo một kế hoạch để đạt tới nó — thì bức tranh tổng thể của bạn đã hoàn chỉnh. Bạn có thể nhảy thẳng tới Phần II, nơi tôi sẽ nói về cách thực thi (execute) các dự án lớn. Nhưng phần lớn thời gian, các staff engineer lại thấy rằng mục tiêu không rõ ràng, hoặc kế hoạch còn đang tranh cãi. Nếu đó là tình huống bạn đang gặp, hãy đọc tiếp.

Trong chương cuối cùng này của Phần I, chúng ta sẽ nói về việc tạo ra bức tranh tổng thể. Khi con đường còn chưa được định hình và gây bối rối, đôi khi bạn cần khiến cả nhóm đồng thuận về một kế hoạch và tạo ra tấm bản đồ còn thiếu. Tấm bản đồ này thường có dạng một technical vision (tầm nhìn kỹ thuật), mô tả một trạng thái tương lai mà bạn muốn đạt tới, hoặc một technical strategy (chiến lược kỹ thuật), phác ra cách bạn dự định vượt qua các thách thức và đạt được những mục tiêu cụ thể. Tôi sẽ mở đầu bằng việc mô tả cả hai tài liệu này, bao gồm lý do bạn muốn có từng loại, chúng có thể mang những hình hài nào, và bạn có thể đưa những thứ gì vào trong đó. Sau đó chúng ta sẽ xem cách làm việc theo nhóm để tạo ra loại tài liệu này. Chúng ta sẽ xem xét ba giai đoạn của việc tạo tài liệu: cách tiếp cận (approach), việc viết (writing), và việc ra mắt (launch).[^1] Cuối cùng, chúng ta sẽ cùng đi qua một tình huống nghiên cứu hư cấu (case study) để thấy một số kỹ thuật đó vận hành thực tế. Hãy phác ra tình huống đó ngay bây giờ, để bạn có thể bắt đầu suy nghĩ xem mình sẽ tiếp cận nó như thế nào.

## Tình Huống: SockMatcher Cần Một Kế Hoạch (The Scenario: SockMatcher Needs a Plan)

SockMatcher được hình thành cách đây vài năm dưới dạng một startup hai người, nhắm tới việc giải quyết một vấn đề quan trọng: những chiếc tất lẻ. Người bị mất một chiếc tất sẽ tải lên một bức ảnh hoặc video qua ứng dụng di động của công ty, và một thuật toán machine learning (học máy) tinh vi ở phía backend sẽ cố tìm một người dùng khác cũng đã mất một chiếc trong cùng một đôi giống hệt. Nếu một trong hai chủ tất muốn bán chiếc tất lẻ của mình cho người kia, thuật toán khi đó sẽ đề xuất một mức giá. Mọi thay đổi về quyền sở hữu tất đều được theo dõi trong một sổ cái sockchain phân tán (distributed sockchain ledger).

> _**Giải thích:** "sockchain ledger" là cách chơi chữ của tác giả, ghép "sock" (tất) với "blockchain". Ý là họ áp dụng công nghệ sổ cái phân tán kiểu blockchain để ghi nhận ai sở hữu chiếc tất nào — một chi tiết cường điệu hài hước, ám chỉ kiểu startup thích "đính" công nghệ thời thượng vào mọi thứ._

Như bạn có thể hình dung, các nhà đầu tư mạo hiểm (venture capitalist) phát cuồng vì nó.[^2] SockMatcher nhanh chóng phát triển thành sàn giao dịch tất lẻ lớn nhất trên internet. Công ty đã mở rộng để thêm các quan hệ đối tác (partnership) với một số nhà sản xuất tất may đo riêng, các gợi ý tất cá nhân hóa, và thậm chí cả găng tay lẫn cúc áo. Nó ra mắt một API bên ngoài (external API) để các bên thứ ba có thể dùng cho việc phân tích tất dưới dạng nền tảng (sock analysis as a platform — SaaaP). Khách hàng rất thích các tính năng mới.

> _**Giải thích:** "SaaaP" là cách chơi chữ nhại theo "SaaS" (Software as a Service — phần mềm dạng dịch vụ). Tác giả thêm các chữ "a" để thành "Sock analysis as a Platform", đùa về việc các công ty công nghệ hay đặt tên mô hình kinh doanh theo kiểu "X as a Service/Platform"._

Kiến trúc (architecture) của công ty đã phát triển một cách tự phát (organically). Tất cả đều được xây dựng quanh một cơ sở dữ liệu trung tâm duy nhất cùng một mô hình dữ liệu (data model), với một binary nguyên khối (monolithic binary) quản lý đăng nhập, đăng ký tài khoản (account subscription), thanh toán (billing), so khớp (matching), cá nhân hóa (personalization), tải lên ảnh và video, v.v. Logic riêng cho từng sản phẩm được nhúng vào trong mỗi hàm này. Chẳng hạn, đoạn code thanh toán bao gồm logic về cách tính phí khách hàng: tính theo mỗi lần so khớp thành công đối với tất, nhưng tính theo gói đăng ký hàng quý đối với cúc áo. Dữ liệu tất và dữ liệu khách hàng được lưu trong cùng một kho dữ liệu (datastore) lớn, vốn chứa cả thông tin định danh cá nhân nhạy cảm (personally identifiable information — PII) về khách hàng, như tên, số thẻ tín dụng, và cỡ giày của họ.

Vì lý do cạnh tranh, SockMatcher đã ưu tiên đưa các tính năng mới vào ứng dụng thật nhanh, thay vì xây dựng theo kiểu có thể mở rộng quy mô hay tái sử dụng được. Ví dụ, nhóm đã hiện thực tính năng găng tay như một trường hợp đặc biệt (special case) của chức năng so khớp tất hiện có, bằng cách thêm một trường vào mô hình dữ liệu tất để cho phép đánh dấu một món đồ là "trái" hoặc "phải". Khi người dùng tải lên ảnh một chiếc găng tay, phần mềm tạo ra một ảnh phản chiếu (mirror image), rồi đối xử với chiếc găng tay đó như thể nó chỉ là một loại tất khác.

Khi công ty quyết định thêm chức năng so khớp cúc áo, một vài senior engineer đã tranh luận rằng đã đến lúc tái kiến trúc (rearchitect) và tạo ra một hệ thống dạng mô-đun (modular system), nơi việc thêm các loại đối tượng có thể so khớp mới sẽ trở nên dễ dàng. Tuy nhiên, áp lực kinh doanh đã thắng thế, và chức năng so khớp cúc áo cũng được hiện thực như một trường hợp đặc biệt của tất, với các trường mới trong mô hình dữ liệu để cho phép xác định số lượng cúc trong một bộ và số lỗ trên mỗi cúc. Đoạn code thanh toán, hệ thống con cá nhân hóa (personalization subsystem), và các thành phần khác chứa logic tùy biến được hardcode (mã hóa cứng) để xử lý các khác biệt giữa tất, găng tay, và cúc áo, hầu hết được hiện thực dưới dạng các câu lệnh if rải rác khắp codebase.

Giờ đây có một mục tiêu kinh doanh mới được đề xuất: công ty muốn mở rộng sang so khớp các hộp đựng thực phẩm và nắp của chúng. Sản phẩm này sẽ có những đặc tính khác với các sản phẩm hiện tại. Không như tất, hộp đựng và nắp của chúng không giống hệt nhau. Nhóm sẽ cần các mô hình và logic so khớp khác, cùng cả một tập hợp các nhà cung cấp (vendor) và quan hệ đối tác mới, để có thể cung cấp cho khách hàng một chiếc nắp hoặc hộp đựng thay thế hoàn toàn mới khi không tìm được kết quả so khớp nào. Bản trình bày chiến lược sản phẩm (product strategy deck) gần đây nhất của công ty còn phỏng đoán về việc trong tương lai sẽ thêm khuyên tai, các mảnh ghép hình (jigsaw-puzzle piece), nắp chụp bánh xe (hubcap), và nhiều thứ khác nữa.

Nhóm phụ trách hộp đựng thực phẩm mới đã sẵn sàng bắt đầu xác định phạm vi (scope) cho tính năng. Họ không hào hứng việc bắt đầu làm việc bên trong khối nguyên khối (monolith) hiện có: họ thực sự muốn xây dựng một microservice so khớp độc lập của riêng mình với kho dữ liệu của riêng mình. Nhưng kể cả khi họ làm vậy, họ vẫn sẽ cần code cho xác thực (authentication), thanh toán, cá nhân hóa, xử lý PII một cách an toàn, và các chức năng dùng chung (shared functionality) khác — tất cả những thứ này hiện đang được tối ưu cho mô hình tất. Nếu họ muốn làm việc một cách tự chủ (autonomously), họ sẽ cần phơi bày (expose) những chức năng này ra từ khối nguyên khối hoặc hiện thực lại chúng. Cả hai cách đều tốn thời gian, nên họ dự đoán sẽ có một chút áp lực buộc phải tuyên bố rằng hộp đựng thực phẩm là một loại tất và phải làm việc trong code hiện có, thêm các trường hợp biên (edge case) bên cạnh găng tay và cúc áo ở những chỗ cần thiết. Nhóm bị chia rẽ về việc đâu là bước tiếp theo đúng đắn.

Còn có một số thách thức khác:

- API từng được chia sẻ với các bên thứ ba lại không được đánh phiên bản (versioned), nên rất khó thay đổi nó; với các tích hợp (integration) mới đang được lên kế hoạch, vấn đề này càng để lâu sẽ càng khó giải quyết hơn.
- Chức năng đăng nhập tự xây dựng (homegrown login functionality) thì, mượn lời kỹ sư đã xây nó ba năm trước, lúc nào cũng "hơi cọc cạch (kind of janky)". Nó còn vài năm "tuổi thọ" để phát triển thêm, nhưng đó không phải đoạn code mà ai đó tự hào.
- Chức năng so khớp là tốt nhất trên thị trường và làm khách hàng hài lòng, nhưng có những lúc nó không tìm được kết quả so khớp dù thực ra có sẵn một kết quả.
- Một thành viên trong nhóm có ý tưởng về một thuật toán và hệ thống mới sẽ tìm ra các kết quả so khớp chỉ trong một phần nhỏ thời gian hiện tại. Họ thực sự rất hào hứng về nó.
- Nhóm chịu trách nhiệm vận hành khối nguyên khối đã không thể theo kịp đà phát triển của nó và liên tục phải phản ứng (react) với các vấn đề về mở rộng quy mô. Họ bị gọi (paged) nhiều lần mỗi ngày vì đĩa đầy, deploy thất bại, và lỗi phần mềm.
- Khi càng ngày càng có nhiều kỹ sư làm việc trong cùng một codebase và tái sử dụng các chức năng hiện có, càng có nhiều hành vi ngoài dự kiến, và các lỗi mà người dùng nhìn thấy được đẩy lên (push) thường xuyên hơn. Hầu như mọi nhóm và mọi người dùng đều bị ảnh hưởng bởi hầu như mọi sự cố ngừng hoạt động.
- Những người nổi tiếng (celebrity) và người có ảnh hưởng (influencer) bán tất của họ đã gây ra các đợt tăng vọt lưu lượng người dùng gấp 100 lần, dẫn tới ngừng hoạt động hoàn toàn. Việc ra mắt hộp đựng thực phẩm có thể thu hút các đầu bếp nổi tiếng (celebrity chef) lên nền tảng, càng làm tăng nhu cầu.
- Mỗi mẩu chức năng mới lại làm chậm thời gian build (build time) của khối nguyên khối, và các bài kiểm thử không có chủ sở hữu, chập chờn (unowned, flaky test) cũng chẳng giúp ích gì: thường mất ba tiếng đồng hồ để build và deploy một phiên bản mới, kéo dài hầu hết các sự cố.
- Các đánh giá trên App Store cho ứng dụng di động đã bắt đầu có xu hướng đi xuống; nhiều đánh giá một sao ghi nhận rằng độ sẵn sàng (availability) của dịch vụ đã kém đi.

Mặc dù tình huống này bao gồm rất nhiều vấn đề, nhiều vấn đề trong số đó lại có các giải pháp kỹ thuật rõ ràng, dễ thấy. Mỗi người mới gia nhập công ty đều đề xuất các thay đổi: phân mảnh (shard) các kho dữ liệu, đánh phiên bản các API, tách (extract) chức năng ra khỏi khối nguyên khối, v.v. Nhiều nhóm làm việc khác nhau đã được khởi động. Chúng luôn bắt đầu như một căn phòng gồm 20 người quan tâm sâu sắc nhưng không đồng thuận với nhau, rồi sa lầy vì chẳng ai có thời gian để tập trung vào chúng. Suy cho cùng, vẫn còn việc làm tính năng (feature work) đang chờ, mà những việc đó cảm thấy quan trọng hơn hoặc có nhiều khả năng thành công hơn. Tổ chức kỹ thuật dường như không thể tạo được đà (momentum) phía sau bất kỳ sáng kiến (initiative) đơn lẻ nào.

Bạn sẽ làm gì? Chúng ta sẽ quay lại tình huống này ở cuối chương.

[^1]: Chúng ta đang tập trung vào vision và strategy, nhưng các kỹ thuật này có thể áp dụng cho bất kỳ quyết định lớn nào của một nhóm: các giá trị kỹ thuật (engineering value), tiêu chuẩn viết code (coding standard), kế hoạch dự án xuyên tổ chức (cross-organization project plan), v.v.

[^2]: Nếu có ai muốn bàn về vốn hạt giống (seed funding) thì cứ nhắn cho tôi.


> ### Tài Nguyên Để Viết Một Technical Vision
>
> Nếu bạn bắt tay vào viết một tài liệu technology vision (tầm nhìn công nghệ), đây là một số tài nguyên tôi muốn giới thiệu:
>
> - _Fundamentals of Software Architecture_ của Mark Richards và Neal Ford (O'Reilly)
> - Chương 4 của _Making Things Happen_ của Scott Berkun (O'Reilly)
> - "How to Set the Technical Direction for Your Team", của James Hood thuộc Amazon
> - "Writing Our 3-Year Technical Vision", của Daniel Micol thuộc Eventbrite
>
> Không có một chuẩn mực cụ thể nào quy định một vision phải trông như thế nào. Nó có thể là một câu "vision statement" (tuyên ngôn tầm nhìn) ngắn gọn đầy cảm hứng, một bài luận dài 20 trang, hoặc một bộ slide. Nó có thể bao gồm:
>
> - Mô tả về các giá trị và mục tiêu ở cấp độ cao
> - Một tập hợp các nguyên tắc dùng để đưa ra quyết định
> - Bản tóm tắt những quyết định đã được đưa ra
> - Một sơ đồ kiến trúc
>
> Nó có thể rất chi tiết và đi sâu vào các lựa chọn công nghệ, hoặc nó có thể giữ ở mức cao và để lại toàn bộ chi tiết cho bất kỳ ai sẽ triển khai nó.
>
> Dù bạn tạo ra cái gì, nó cũng nên rõ ràng và có chính kiến (opinionated), nó nên mô tả một tương lai tốt đẹp hơn nhưng thực tế, và nó nên đáp ứng được nhu cầu của tổ chức bạn. Nếu bạn có thể vẫy một cây đũa thần và hoàn thành ngay lập tức, thì kiến trúc, quy trình, các team, văn hóa, hay năng lực của bạn sẽ là gì? Đó chính là vision của bạn.

## Technical Strategy Là Gì? (WHAT'S A TECHNICAL STRATEGY?)

Một strategy (chiến lược) là một kế hoạch hành động. Nó là cách bạn dự định đạt được các mục tiêu của mình, vượt qua những chướng ngại bạn sẽ gặp trên đường đi. Điều đó có nghĩa là hiểu được nơi bạn muốn đến (cái này có thể chính là vision mà chúng ta vừa bàn đến!) cũng như những thách thức nằm trên con đường của bạn. Khi tôi dùng từ strategy trong chương này, tôi luôn ám chỉ một tài liệu cụ thể, chứ không chỉ đơn thuần là một kiểu tư duy mang tính chiến lược.

Một technology strategy có thể làm nền tảng cho một business strategy (chiến lược kinh doanh) hoặc product strategy (chiến lược sản phẩm). Nó có thể là một tài liệu đi kèm với một technical vision, hoặc nó có thể giải quyết một phần nhỏ (subset) của vision đó, có lẽ cho một trong các tổ chức, sản phẩm, hoặc lĩnh vực công nghệ mà vision bao trùm. Hoặc nó cũng có thể đứng hoàn toàn độc lập.

Cũng giống như một technical vision, một technical strategy nên mang lại sự rõ ràng — không phải về đích đến, mà về con đường đi tới đó. Nó nên giải quyết những thách thức cụ thể theo những cách thực tế, đưa ra định hướng mạnh mẽ, và xác định những hành động mà nhóm nên ưu tiên trên đường đi. Một strategy sẽ không đưa ra tất cả các quyết định, nhưng nó nên có đủ thông tin để vượt qua bất cứ khó khăn nào đang ngăn cản nhóm đến được nơi nhóm cần đến.

> ### Tài Nguyên Để Viết Một Technical Strategy
>
> Cuốn sách kinh điển về strategy là _Good Strategy/Bad Strategy_ của Richard Rumelt (Currency). Tôi khuyên bạn nên dành thời gian đọc nó nếu có thể. Những tài nguyên tuyệt vời khác bao gồm:
>
> - "Technical Strategy Power Chords" của Patrick Shields
> - "Getting to Commitment: Tackling Broad Technical Problems in Large Organizations" của Mattie Toia
> - "A Survey of Engineering Strategies" của Will Larson
> - _Technology Strategy Patterns_ của Eben Hewitt (O'Reilly)
> - Rands Leadership Slack, cụ thể là các kênh #technical-strategy và #books-good-strategy-bad-strategy

Cũng giống như một technology vision, một strategy có thể chỉ dài một hai trang hoặc có thể là một con quái vật 60 trang. Nó sẽ có khả năng bao gồm một chẩn đoán (diagnosis) về tình trạng hiện tại của thế giới, bao gồm những thách thức cụ thể cần phải vượt qua, và một con đường rõ ràng phía trước để giải quyết những thách thức đó. Nó có thể bao gồm một danh sách các dự án được sắp xếp theo thứ tự ưu tiên cần được xử lý, có lẽ kèm theo tiêu chí thành công (success criteria) cho những dự án đó. Tùy thuộc vào scope (phạm vi) của nó, nó có thể bao gồm định hướng rộng ở cấp độ cao hoặc các quyết định về một tập hợp cụ thể các lựa chọn khó khăn, giải thích các trade-off (sự đánh đổi) cho từng cái một.

Trong _Good Strategy/Bad Strategy_, Rumelt mô tả "phần lõi của một strategy" (the kernel of a strategy): một chẩn đoán về các vấn đề, một guiding policy (chính sách dẫn đường), và những hành động sẽ vượt qua các thách thức. Hãy cùng xem xét từng cái một.

### Chẩn Đoán (The diagnosis)

"Chuyện gì đang diễn ra ở đây?" Chẩn đoán về tình huống của bạn cần phải đơn giản hơn so với thực tế hỗn độn, có lẽ bằng cách tìm ra các mẫu hình (pattern) trong mớ nhiễu loạn, hoặc bằng cách dùng các phép ẩn dụ hay các mô hình tư duy (mental model) để làm cho vấn đề trở nên dễ hiểu. Bạn đang cố gắng chắt lọc tình huống mình đang ở trong đó xuống còn những đặc tính cốt lõi nhất của nó, để thực sự có thể thấu hiểu nó. Việc này khó. Nó sẽ tốn thời gian.

### Guiding Policy (Guiding policy)

Guiding policy là cách tiếp cận của bạn để vượt qua những chướng ngại được mô tả trong phần chẩn đoán. Nó nên cho bạn một định hướng rõ ràng và làm cho các quyết định tiếp theo trở nên dễ dàng hơn. Rumelt nói rằng nó nên ngắn gọn và rõ ràng, "một tấm biển chỉ đường, đánh dấu hướng đi về phía trước."

### Các Hành Động Mạch Lạc (Coherent actions)

Một khi bạn đã có một chẩn đoán và một guiding policy, bạn có thể đi vào cụ thể về những hành động bạn sẽ thực hiện — và cả những hành động bạn sẽ không làm. Các hành động của bạn gần như chắc chắn sẽ liên quan đến nhiều thứ hơn là công nghệ: bạn có thể sẽ có những thay đổi về tổ chức, những quy trình hoặc team mới, hay những thay đổi đối với các dự án. Tôi thực sự không thể nhấn mạnh điều này đủ: bạn sẽ cam kết thời gian và con người cho những hành động này thay vì cho cái danh sách dài những ý tưởng khác từng nằm trên bàn cân lúc khởi đầu. Kiểu tập trung này nhiều khả năng sẽ đồng nghĩa với việc bạn và những người khác không được làm một số thứ mà các bạn đã từng rất hào hứng. Nó là như vậy đấy (it is what it is).

Một strategy nên tận dụng các lợi thế của bạn. Ví dụ, khi Isaac Perez Moncho, một engineering manager ở London, đang viết một engineering strategy cho một công ty, anh tìm cách tạo ra những vòng phản hồi tích cực (positive feedback loop). Các team product engineering của công ty đó đang đối mặt với nhiều vấn đề, anh kể với tôi: thiếu công cụ (tooling), quá nhiều sự cố (incident), và những lần deploy tồi tệ. Nhưng anh có một lợi thế: một team DevOps tuyệt vời có thể giải quyết những vấn đề đó, miễn là họ có thêm thời gian. Guiding policy của anh là giải phóng bớt một phần thời gian của team DevOps. Việc tạo ra khoảng trống cho họ cho phép họ tự động hóa các quy trình và giải phóng thêm nhiều thời gian hơn nữa, tạo ra một vòng phản hồi tích cực khiến họ rảnh tay để giải quyết những vấn đề khác. Hãy nghĩ về những cách để khuếch đại các lợi thế của bạn theo một cách tự củng cố (self-reinforcing).

Cuối cùng, một strategy không phải là một bản mô tả đầy khát vọng về những gì một ai đó khác sẽ làm trong một thế giới hoàn hảo. Nó phải thực tế và thừa nhận những ràng buộc (constraint) của tình huống bạn đang ở trong. Một strategy mà không thể được bố trí nhân sự (staffed) trong tổ chức của bạn là một sự lãng phí thời gian của bạn.

## Bạn Có Thực Sự Cần Các Tài Liệu Vision Và Strategy Không? (DO YOU REALLY NEED VISION AND STRATEGY DOCUMENTS?)

Các technical vision và strategy mang lại sự rõ ràng, nhưng chúng có thể là quá mức cần thiết (overkill) trong rất nhiều tình huống. Đừng tự tạo ra công việc không cần thiết cho bản thân. Nếu việc mô tả trạng thái mà bạn đang cố gắng đạt tới hoặc vấn đề mà bạn đang cố gắng giải quyết là dễ dàng, thì thứ bạn thực sự cần có lẽ giống với phần mục tiêu (goals section) của một tài liệu thiết kế (design document), hoặc thậm chí là phần mô tả của một pull request hơn.[^4] Nếu mọi người đều có thể đạt được sự đồng thuận về định hướng (get aligned) mà không cần đến tài liệu đó, thì có lẽ bạn không cần nó.[^5]

Nếu bạn chắc chắn rằng mình cần một thứ gì đó, hãy nghĩ xem nó nên có hình hài như thế nào. Hãy thích nghi với những gì tổ chức của bạn cần và sẽ ủng hộ. Ví dụ, nếu việc thiếu định hướng đang làm chậm tất cả các bạn lại, bạn có thể muốn tập hợp một nhóm lại để tạo ra một vision trừu tượng ở cấp độ cao, rồi sau đó đi vào cụ thể hơn về cách triển khai nó. Nếu bạn đang chuẩn bị cho sự tăng trưởng của công ty, CTO của bạn có thể yêu cầu bạn tập hợp một nhóm từ khắp các bộ phận engineering lại và mô tả xem kiến trúc cùng các quy trình của các bạn sẽ trông như thế nào trong ba năm tới. Nhưng nếu nhóm của bạn cứ liên tục bị kẹt ở một quyết định kiến trúc cụ thể nào đó còn thiếu, đừng dành quá nhiều thời gian cho triết lý: hãy đưa ra một quyết định dứt khoát về cái hạng mục cụ thể đang chặn đường bạn.

Việc viết một technical vision hay strategy tốn thời gian. Nếu bạn có thể đạt được cùng một kết quả theo một cách nhẹ nhàng hơn, hãy làm cách đó để thay thế. Hãy tạo ra đúng những gì tổ chức của bạn cần và không hơn.

[^4]: Tôi sẽ nói về những loại tài liệu này khi chúng ta xem xét đến phần thực thi dự án (project execution) trong Chương 5.

[^5]: Dù vậy, Patrick Shields, một staff engineer tại Stripe, có lần đã nói với tôi rằng anh khuyến khích mọi người viết các strategy nhỏ cho đủ thứ chuyện, bởi vì "bạn cần học chơi bóng rổ nghiệp dư trước khi nhảy vào NBA." Đó là một quan điểm rất hay.

> _**Giải thích:** NBA (National Basketball Association) là giải bóng rổ nhà nghề đỉnh cao của Mỹ. Ý của câu này là: hãy luyện tập viết những strategy nhỏ, ít rủi ro (như chơi bóng nghiệp dư) để rèn kỹ năng, trước khi bắt tay vào những strategy lớn, áp lực cao (như thi đấu ở giải nhà nghề). Tương tự như việc một lập trình viên nên làm vài project nhỏ để luyện tay nghề trước khi nhận lãnh một hệ thống trọng yếu của cả công ty._



### Cách Tiếp Cận (The Approach)

Tạo ra một vision, một strategy, hay bất kỳ dạng tài liệu liên-nhóm (cross-team) nào khác đều là một dự án lớn. Sẽ có một đống công việc chuẩn bị, rồi một đống vòng lặp chỉnh sửa (iteration) và căn chỉnh đồng thuận (alignment). Hãy nhớ rằng việc khiến mọi người đồng ý không phải là một việc vặt nằm chắn giữa bạn và công việc thật sự là giải quyết vấn đề: chính sự đồng thuận ấy mới là công việc. Bất kỳ insight (hiểu biết sâu sắc) hay vision táo bạo nào bạn mang đến cho dự án cũng chỉ có giá trị nếu bạn có thể đưa được mọi người cùng đồng hành trên hành trình với mình. Cũng giống như bạn sẽ không trầm trồ trước thời gian dành cho một giải pháp kỹ thuật phớt lờ các định luật vật lý, việc đi vận động cho một dự án mà bạn biết mình sẽ không thể nào thuyết phục được tổ chức của mình làm theo cũng không phải là cách dùng thời gian khôn ngoan.

Dù cho tới giờ tôi đã nói về strategy và vision một cách riêng rẽ, nhưng trong phần còn lại của chương này tôi sẽ không phân biệt chúng nhiều nữa. Chúng là hai thứ rất khác nhau,⁴ nhưng cả hai đều liên quan đến việc tập hợp mọi người lại, ra quyết định, đưa tổ chức của bạn cùng tiến lên, và kể một câu chuyện.⁵ Bạn có thể dùng cùng một cách tiếp cận để tạo ra các tài liệu mang tính bức tranh tổng thể (big-picture) khác, như một bản technology radar (radar công nghệ) hay một bộ engineering values (các giá trị kỹ thuật).

Tạo ra bất kỳ tài liệu nào trong số này đều là một nỗ lực kinh điển kiểu "1 phần trăm cảm hứng và 99 phần trăm đổ mồ hôi", nhưng nếu bạn chuẩn bị đúng cách, bạn sẽ tăng cơ hội ra mắt được một thứ thực sự được dùng đến. Tôi sẽ nói về một số công việc chuẩn bị có thể đặt nền cho thành công của bạn, rồi tôi sẽ mời bạn ngẫm nghĩ kỹ về các đầu ra (output) của công việc chuẩn bị đó, đánh giá xem liệu bạn có thể thành công hay không, và quyết định có nên chính thức hóa dự án hay không.

### Đón Nhận Những Ý Tưởng Nhàm Chán (Embrace the Boring Ideas)

Tôi không biết bạn thế nào, nhưng khi tôi mới vào ngành, tôi từng nghĩ rằng những kỹ sư rất senior là những phù thủy dành cả ngày để nghĩ ra các giải pháp đầy insight làm thay đổi cuộc chơi cho những vấn đề kỹ thuật sâu đến đáng sợ. Tôi tưởng tượng nó giống như một tập phim _Star Trek: The Next Generation_, nơi sắp xảy ra một sự cố mất khả năng chứa phản vật chất ở lõi warp hay đại loại vậy, ai nấy đều hết ý tưởng và hoảng loạn, nhưng rồi đột nhiên Geordi La Forge hay Wesley Crusher reo lên: "Khoan đã! Hay là chúng ta thử <một tràng thuật ngữ kỹ thuật cực kỳ rối rắm>" rồi gõ tám ký tự trên màn hình cảm ứng, và tàu Enterprise được cứu chỉ với vài giây sót lại. Phù!

> _**Giải thích:** Star Trek là loạt phim khoa học viễn tưởng Mỹ rất nổi tiếng. "Technobabble" là kiểu thuật ngữ kỹ thuật bịa ra nghe có vẻ cao siêu nhưng vô nghĩa, thường được nhân vật trong phim nói ra để "giải quyết" khủng hoảng trong tích tắc. Ý tác giả: ngoài đời thực, kỹ sư senior hiếm khi cứu cả dự án bằng một ý tưởng thiên tài bất ngờ kiểu phim ảnh._

Đời thực thì hơi khác. Được rồi, đôi khi "hay là chúng ta thử <một tràng technobabble>" thật sự là câu trả lời: đặc biệt ở các công ty rất nhỏ, đôi khi bạn quả thật bị kẹt cho đến khi một người dày dạn kinh nghiệm xuất hiện để mô tả một giải pháp và cứu cả ngày hôm đó. Nhưng nếu xung quanh đã có những người senior, thì nhiều khả năng đã sẵn có khối ý tưởng hay rồi. Khoảng trống nằm ở chỗ làm sao để mọi người đồng ý với nhau về việc cần làm.

Khi bước vào dự án tạo ra một vision hay một strategy, hãy chuẩn bị tinh thần rằng công việc của bạn sẽ xoay quanh những ý tưởng đã có sẵn, chứ không phải những ý tưởng hoàn toàn mới tinh. Như Camille Fournier, tác giả cuốn _The Manager's Path_, đã viết:

> Tôi nghĩ viết về engineering strategy là việc khó bởi một strategy tốt thì khá nhàm chán, và viết về nó cũng khá nhàm chán. Tôi cũng cho rằng khi nghe đến chữ "strategy", người ta lại nghĩ đến "innovation" (đổi mới sáng tạo). Nếu bạn viết ra điều gì đó thú vị, thì nó có lẽ là sai. Điều này có vẻ đúng về mặt định hướng; chắc chắn phần lớn strategy là sự tổng hợp (synthesis), và điểm này lại ít khi được nói ra!

Will Larson bổ sung: "Nếu bạn không kìm được thôi thúc muốn đưa những ý tưởng tài tình nhất của mình vào quá trình này, thì bạn có thể đưa chúng vào phần chuẩn bị trước (prework). Hãy viết tất cả những ý tưởng hay nhất của bạn vào một tài liệu khổng lồ, xóa nó đi, và đừng bao giờ nhắc lại bất kỳ ý tưởng nào trong đó nữa. Giờ thì… đầu óc bạn đã được dọn trống để sẵn sàng cho công việc phía trước."

Tạo ra một thứ có cảm giác "hiển nhiên" có thể khiến bạn thấy hụt hẫng khi đang viết nó: ai trong chúng ta cũng muốn xuất hiện với một ý tưởng vision thiên tài và cứu lấy tàu USS Enterprise! Nhưng thứ thường cần đến lại là một người sẵn lòng cân nhắc tất cả các giải pháp khả dĩ, lập luận cho việc nên làm gì và không nên làm gì, căn chỉnh đồng thuận cho mọi người, và đủ can đảm để đưa ra quyết định (mà rất có thể là sai!).

### Tham Gia Vào Một Cuộc Thám Hiểm Đang Diễn Ra (Join an Expedition in Progress)

Nếu đã có người đang làm chính loại tài liệu mà bạn muốn tạo ra, đừng cạnh tranh, hãy tham gia vào hành trình của họ. Dưới đây là ba cách để làm điều đó:

#### Chia sẻ vai trò dẫn dắt (Share the lead)

Bạn có thể mang sự dẫn dắt (leadership) vào một dự án đang có sẵn mà không cần giành lấy nó. Hãy đề xuất một sự phân chia chính thức, trao cho mỗi người một cơ hội được dẫn dắt theo cách hấp dẫn. Chẳng hạn, một người phụ trách toàn bộ dự án, trong khi người kia dẫn dắt một vài sáng kiến (initiative) riêng lẻ bên trong công việc đó. Bạn cũng có thể đề xuất đồng-dẫn-dắt (co-leading): thay phiên nhau làm tác giả chính, và chia nhỏ công việc khi nó phát sinh. Nếu những người dẫn dắt đều hào hứng với ý tưởng của nhau và tất cả cùng đẩy về một hướng, thì cách này có thể tạo nên một đội ngũ rất hiệu quả.

#### Đi theo sự dẫn dắt của họ (Follow their lead)

Hãy gạt cái tôi sang một bên và đi theo kế hoạch của họ. Nếu họ ít kinh nghiệm hơn bạn, bạn có thể tạo ra tác động to lớn bằng cách hích nhẹ họ đi đúng hướng và giúp công việc đạt mức tốt nhất có thể. Làm một diễn viên phụ xuất sắc dày dạn từng trải là một vai diễn tuyệt vời.⁶ Bạn có thể dùng kiến thức kỹ thuật chuyên sâu của mình để lấp những khoảng trống trong kỹ năng của họ, ví dụ như chui vào một codebase cũ (legacy codebase) để hiểu chính xác một thứ gì đó hoạt động ra sao. Bạn cũng có thể đi vận động cho kế hoạch ở những phòng họp mà họ không có mặt. Hãy chống lưng cho họ và giúp biến mọi việc thành hiện thực.

#### Rút lui (Step away)

Một cách thứ ba, dĩ nhiên, là quyết định rằng công việc đó sẽ thành công mà không cần đến bạn, hãy cứ nhiệt tình ủng hộ nó, và đi tìm việc khác để làm. Nếu dự án không cần bạn, hãy tìm một dự án cần bạn.

Việc để người khác dẫn dắt khi hướng đi của họ không phải là nơi bạn đã dự định đến có thể là điều khó khăn. Hệ thống thăng tiến (promotion system) ở các công ty công nghệ có thể tạo ra động cơ khiến các kỹ sư cảm thấy mình cần phải "thắng" một định hướng kỹ thuật nào đó, hoặc phải là gương mặt đại diện của một dự án. Sự cạnh tranh này có thể dẫn đến "ape games" (trò chơi của loài khỉ): những màn phô trương sự thống trị và đấu đá chính trị, nơi mỗi người cố gắng tự khẳng định mình là người dẫn đầu trong lĩnh vực đó, và coi ý tưởng của người khác là mối đe dọa. Điều này độc hại cho sự cộng tác và khiến thành công trở nên khó đạt được hơn nhiều.

> _**Giải thích:** "Ape games" (trò chơi của loài khỉ/vượn) ám chỉ kiểu hành vi tranh giành ngôi thứ, phô trương quyền lực giống như các loài linh trưởng tranh nhau làm con đầu đàn, áp dụng vào môi trường công sở._

Bạn tôi, Robert Konigsberg, một staff engineer kiêm tech lead tại Google, luôn nói: "Đừng quên rằng chỉ vì một điều gì đó nảy ra từ đầu óc của bạn thì không có nghĩa nó là ý tưởng tốt nhất." Nếu bạn có xu hướng đánh đồng việc mình đúng với việc "chiến thắng", hãy lùi lại một bước và tập trung vào mục tiêu thực sự. Hãy luyện tập việc nhìn nhận đa chiều (perspective): hướng đi của họ là sai, hay chỉ là khác đi? Liệu bạn có vận động hăng hái y như vậy cho con đường mình muốn nếu đó vốn là ý tưởng của một đồng nghiệp? Ngay cả khi con đường của bạn tốt hơn, hãy cẩn trọng với việc tranh đấu cho một con đường chỉ nhỉnh hơn chút ít mà phải trả giá bằng việc rốt cuộc chẳng ra được quyết định nào cả. Như Will Larson viết: "Hãy nhanh chóng dành sự ủng hộ của bạn cho những leader khác đang nỗ lực tạo ra cải tiến. Ngay cả khi bạn không đồng tình với cách tiếp cận ban đầu của họ, một người đáng tin cậy dẫn dắt một dự án thì gần như luôn luôn sẽ đi đến một kết quả tốt."

Vậy nếu bạn cho rằng ý tưởng hay sự dẫn dắt của người đó không thể nào thành công được, kể cả khi có sự hỗ trợ của bạn, thì sao? Dù đôi lúc bạn cần linh hoạt, nhưng sự linh hoạt đó không nên kéo dài đến mức ủng hộ những ý tưởng mà bạn cho là nguy hiểm hoặc gây hại. Ngay cả trong trường hợp đó, hãy cố tham gia vào hành trình đang diễn ra và thay đổi hướng đi của nó, thay vì dựng lên một sáng kiến cạnh tranh từ đầu: bạn sẽ có sẵn đồng minh tại chỗ và đà tiến (momentum) đã được tạo dựng, đồng thời bạn sẽ học được từ bất kỳ điều gì họ đã làm cho tới giờ.

Nếu thực sự không có cách nào để nhiều người cùng thành công trên cùng một dự án mà không phải chơi ape games, hãy cân nhắc chuyển đến một nơi có nhiều scope (phạm vi ảnh hưởng) sẵn có hơn (và một văn hóa lành mạnh hơn).

### Tìm Một Sponsor (Get a Sponsor)

Trừ những nền văn hóa mang tính tự phát từ cơ sở (grassroots) nhất, bất kỳ nỗ lực lớn nào không có sự ủng hộ từ cấp cao đều khó lòng thành công. Một vision hay strategy có thể bắt đầu mà không cần sponsorship (sự bảo trợ), nhưng việc biến nó thành hiện thực về sau sẽ là một thử thách. Ngay cả ở giai đoạn đầu, một sponsor (người bảo trợ/đỡ đầu) cũng giúp làm rõ và biện minh cho công việc. Nếu director hoặc VP (phó chủ tịch) của bạn ủng hộ các kế hoạch của bạn ngay từ đầu, thì thứ bạn đang tạo ra mặc nhiên trở thành tấm bản đồ kho báu của cả tổ chức, chứ không chỉ của riêng bạn, qua đó giảm bớt rủi ro rằng bạn đang phí thời gian. Sponsorship cũng có thể bổ sung thêm tính thứ bậc (hierarchy) cho những nhóm mà nếu không thì sẽ bị mắc kẹt trong việc cố đạt consensus (sự đồng thuận tuyệt đối). Sponsor có thể đặt ra các tiêu chí thành công (success criteria) và đóng vai trò là người phân xử khi các quyết định bị bế tắc trong ủy ban. Họ có thể chỉ định một người dẫn dắt hay một "decider" (người ra quyết định) — đôi khi được gọi là directly responsible individual (cá nhân chịu trách nhiệm trực tiếp), hay DRI — người sẽ có tiếng nói cuối cùng khi cả nhóm bị kẹt. Bạn không nhất thiết phải cần đến điều đó, nhưng hãy ghi nhớ nó như một lựa chọn sẵn có cho bạn.

Tìm được một sponsor có thể không dễ. Các lãnh đạo cấp cao (executive) đều bận rộn, và bạn đang ngầm yêu cầu họ cam kết nguồn lực, con người, và thời gian cho đề xuất của bạn thay vì cho một việc khác mà họ đã định làm. Hãy tối đa hóa cơ hội của mình bằng cách mang đến cho sponsor tiềm năng một thứ mà họ muốn. Dù một đề xuất tốt cho công ty là một khởi đầu tuyệt vời, bạn sẽ đi xa hơn với một đề xuất khớp với chính các mục tiêu của vị director đó, hoặc giải quyết được một vấn đề mà họ quan tâm. Hãy tìm hiểu xem điều gì đang cản trở các mục tiêu của họ, và xem liệu vấn đề bạn đang cố giải quyết có ăn khớp với những điều đó không. Sponsor cũng sẽ có một số "mục tiêu luôn luôn đúng": nếu bạn có thể làm cho các nhóm của họ làm việc hiệu quả hơn hoặc (thực sự) hạnh phúc hơn, thì đó có thể là một lý do thuyết phục để họ ủng hộ công việc của bạn.

Hãy suy nghĩ và luyện tập "elevator pitch" (lời chào hàng trong thang máy) của bạn trước khi cố thuyết phục một sponsor tham gia cùng dự án: nếu bạn không thể thuyết phục họ trong vòng 50 từ, thì có lẽ bạn sẽ chẳng thể thuyết phục họ chút nào.

> _**Giải thích:** "Elevator pitch" là lời giới thiệu ý tưởng cực ngắn gọn, súc tích, đủ để trình bày trọn vẹn trong khoảng thời gian đi chung một chuyến thang máy (vài chục giây) với người bạn cần thuyết phục._

Có lần tôi đã cố gắng thuyết phục Melissa Binde, khi đó là một director of engineering tại Google, bảo trợ cho một dự án mà tôi rất tâm huyết. Tôi đi vào đủ thứ chi tiết khi cố làm cho nó trở nên quan trọng với cả bà nữa. Bài thuyết trình của tôi chẳng thuyết phục chút nào, nhưng Melissa đã tử tế nhân cơ hội đó để huấn luyện (coach) tôi: "Cái cách cậu kể câu chuyện này không khiến tôi thấy quan tâm, và nó cũng sẽ không khiến bất kỳ ai khác quan tâm đâu. Thử lại đi — kể câu chuyện đó từ một góc độ khác xem." Bà để tôi thử vài lý do biện hộ khác nhau cho dự án, và nói cho tôi biết những lý do nào tạo được tiếng vang. Bạn gần như sẽ chẳng bao giờ có được một cơ hội như thế đâu, nên hãy bước vào với bài pitch đã được mài giũa sẵn.

Liệu một staff+ engineer có thể là sponsor của dự án không? Theo kinh nghiệm của tôi thì không, không trực tiếp được. Một sponsor cần có quyền quyết định một tổ chức sẽ dành thời gian và nhân sự vào việc gì, và những quyết định như vậy thường thuộc về vị director hay VP tại địa phương đó.

Một khi bạn đã có được sự bảo trợ, hãy thường xuyên kiểm tra lại đủ để chắc chắn rằng bạn vẫn còn giữ được nó. Sean Rees, principal engineer tại Reddit, nói rằng một trong những sai lầm lớn nhất mà một staff+ engineer có thể mắc phải là không duy trì được sự bảo trợ từ cấp lãnh đạo (executive sponsorship) của mình: "Tôi nghĩ cái này nguy hiểm âm thầm bởi bạn có thể bắt đầu với sự bảo trợ rồi thấy nó phai nhạt dần khi thực tế thay đổi… để rồi sau đó phải chèo lái qua vùng nước hiểm trở để trở lại trạng thái alignment."

---

⁴ Tôi sẽ nói về những loại tài liệu này khi chúng ta xem xét việc thực thi dự án (project execution) ở Chương 5.

⁵ Dù vậy, Patrick Shields, một staff engineer tại Stripe, có lần nói với tôi rằng anh khuyến khích mọi người viết những bản strategy nhỏ cho đủ thứ chuyện, bởi vì "bạn cần học chơi bóng rổ nghiệp dư trước khi nhảy thẳng vào NBA." Đó là một quan điểm rất hay.

⁶ Một lưu ý: nếu bạn là kiểu người luôn ngồi ghế sau và cổ vũ người khác, hãy chắc rằng tổ chức của bạn ghi nhận sự dẫn dắt đó. Nếu không, hãy chắc rằng bạn cũng có một vài cơ hội để tỏa sáng. Tôi sẽ nói về uy tín (credibility) và vốn xã hội (social capital) ở Chương 4.


## Chọn Nhóm Nòng Cốt Của Bạn (CHOOSE YOUR CORE GROUP)

Một số người rất kỷ luật trong việc lên đường cho một hành trình mà không bị phân tâm bởi những "nhiệm vụ phụ" (side quest), nhưng phần lớn chúng ta được hưởng lợi từ một chút trách nhiệm giải trình (accountability). Làm việc cùng người khác sẽ mang lại cho bạn sự trách nhiệm giải trình đó. Khi một người bị phân tâm hoặc đuối sức, những người còn lại sẽ giữ cho đà tiến (momentum) không bị mất đi, và việc biết rằng bạn sẽ phải báo cáo tiến độ công việc có thể là một động lực mạnh mẽ. Làm việc theo nhóm cũng cho phép bạn gộp chung các mối quan hệ, vốn xã hội (social capital) và uy tín của mọi người lại với nhau, để bạn có thể vươn tới một phạm vi rộng hơn trong tổ chức. Bạn sẽ phải nỗ lực để đưa mọi người về cùng một hướng (align), nhưng vì cuối cùng dù sao bạn cũng sẽ cần phải đạt được sự đồng thuận (align) với toàn bộ tổ chức của mình, nên việc khiến nhóm nòng cốt đồng ý có thể giúp bạn phát hiện ra những bất đồng tiềm tàng từ sớm.

Hãy đặt mục tiêu tuyển một nhóm nòng cốt (core group) nhỏ để giúp bạn tạo ra tài liệu, cùng với một nhóm rộng hơn gồm những đồng minh và người ủng hộ nói chung. Tất nhiên, nếu bạn đã tham gia vào hành trình của người khác, thì thay vào đó bạn sẽ là một phần trong nhóm nòng cốt của họ. (Để cho đơn giản, phần còn lại của chương này giả định rằng chính bạn là người dẫn dắt nỗ lực này.)

Bạn muốn ai trong nhóm của mình? Hãy lấy ra tấm bản đồ địa hình (topographic map) của bạn. Bạn cần ai về phe mình? Ai sẽ phản đối? Nếu có những người bất đồng quan điểm (dissenter) mà sẽ ghét bất kỳ quyết định nào được đưa ra mà không có họ, bạn có hai lựa chọn: hoặc đảm bảo chắc chắn rằng bạn có đủ sự ủng hộ để chống lại những lời gièm pha của họ, hoặc kéo họ tham gia ngay từ đầu. Việc kéo họ tham gia sẽ dễ dàng hơn nếu bạn hiểu được vì sao họ phản đối công việc này và họ muốn thấy điều gì xảy ra thay vào đó.

Mặc dù bạn có thể có nhiều đồng nghiệp quan tâm đến những gì bạn đang viết và muốn giúp đỡ, hãy giữ cho nhóm nòng cốt ở mức có thể quản lý được: hai đến bốn người (bao gồm cả bạn) là lý tưởng. Một cam kết về thời gian có thể giúp bạn ở đây: nếu mọi người trong nhóm nòng cốt đều cần cam kết 8 hoặc 12 giờ mỗi tuần cho công việc này, bạn sẽ có thể giữ nhóm nhỏ mà không phải loại trừ bất kỳ ai. (Đây cũng là một cách hay để giữ những "khách du lịch" (tourist) tránh xa.) Bên ngoài nhóm nòng cốt, bạn có thể đề nghị một mức độ tham gia nhẹ nhàng hơn: bạn sẽ phỏng vấn họ, cố gắng thể hiện quan điểm của họ trong công việc của mình, và để họ xem xét các bản nháp đầu tiên.

> _**Giải thích:** "side quest" và "tourist" là cách nói vui mượn từ game nhập vai (RPG). "Side quest" là nhiệm vụ phụ làm bạn xao nhãng khỏi mục tiêu chính; "tourist" (khách du lịch) là người chỉ ghé qua xem cho biết, muốn có mặt trong dự án nhưng không thật sự bỏ công sức — yêu cầu cam kết 8-12 giờ/tuần chính là cách lịch sự để lọc những người này ra._

Một khi đã có nhóm nòng cốt, hãy sẵn sàng để họ làm việc! Hãy nói rõ ngay từ đầu liệu bạn coi mình là người dẫn dắt (lead) và người ra quyết định cuối cùng của dự án này, hay giống một "người đứng đầu giữa những người ngang hàng" (first among equals) hơn. Nếu sau này bạn sẽ muốn dùng đến quyền quyết định phá thế cân bằng (tiebreaker) hoặc dùng đến cấp bậc của mình, hãy làm nổi bật vai trò lead của bạn ngay từ đầu, có lẽ bằng cách thêm một mục "vai trò" (roles) vào bất kỳ tài liệu khởi động (kickoff documentation) nào mà bạn đang tạo.

> _**Giải thích:** "first among equals" (tiếng Latin: primus inter pares) chỉ một người dẫn dắt trên danh nghĩa nhưng về cơ bản vẫn ngang hàng với những người còn lại — họ điều phối nhưng không có quyền áp đặt quyết định. Đây là điểm trái ngược với một lead có quyền "phá thế cân bằng" khi nhóm bế tắc._

Nhưng dù bạn là lead hay không, hãy để nhóm của bạn có ý tưởng riêng, thúc đẩy dự án tiến lên, và bàn luận về nó mà không phải chuyển hướng mọi câu hỏi về phía bạn. Hãy trao cho họ cơ hội để dẫn dắt, và đảm bảo rằng bạn ủng hộ họ khi họ chủ động đứng ra. Đà tiến của họ sẽ giúp bạn di chuyển nhanh hơn, vì vậy đừng kìm hãm họ lại.

Còn về nhóm đồng minh rộng hơn của bạn, hãy giữ cho họ luôn gắn kết: phỏng vấn họ và sử dụng thông tin họ cung cấp cho bạn. Gửi cho họ các bản cập nhật về tiến triển của tài liệu. Mời họ góp ý cho các bản nháp đầu tiên. Con đường của bạn sẽ dễ dàng hơn nhiều nếu bạn có một nhóm những người có tầm ảnh hưởng ủng hộ việc bạn đang làm, và kiến thức mà họ mang đến từ khắp tổ chức cũng sẽ đem lại kết quả tốt hơn.

## Xác Định Phạm Vi (SET SCOPE)

Khi suy nghĩ về vấn đề hoặc những vấn đề cụ thể mà bạn đang cố giải quyết, hãy cân nhắc xem chúng lan rộng đến đâu trong tổ chức. Bạn muốn tạo ảnh hưởng lên toàn bộ bộ phận kỹ thuật (engineering), một team, hay một tập hợp các hệ thống? Phạm vi (scope) của kế hoạch có thể trùng khớp với scope thuộc vai trò staff engineer của bạn, nhưng cũng có thể vươn xa hơn thế rất nhiều.[^7]

Hãy đặt mục tiêu bao quát đủ phạm vi để thực sự giải quyết được vấn đề của mình, nhưng phải ý thức được trình độ kỹ năng của bạn và phạm vi ảnh hưởng (sphere of influence) của bạn. Nếu bạn đang cố thực hiện một thay đổi lớn đối với, chẳng hạn, hệ thống mạng (networks) của mình, thì khôn ngoan là nên đưa một người từ team networks vào nhóm nòng cốt và xây dựng uy tín với team đó. Nếu không, bạn đang tự đặt mình vào thế xung đột và thất bại. Nếu bạn đang cố viết một kế hoạch cho những mảng của công ty nằm hoàn toàn ngoài phạm vi ảnh hưởng của bạn, hãy đảm bảo bạn có một sponsor (người bảo trợ/đỡ đầu) có tầm ảnh hưởng ở đó—và lý tưởng nhất là có thêm vài thành viên nhóm nòng cốt khác nắm rõ bản đồ của những phần đó trong tổ chức.

Hãy thực tế về những gì khả thi. Nếu tầm nhìn (vision) của bạn về tương lai liên quan đến một điều gì đó hoàn toàn nằm ngoài tầm kiểm soát của bạn, như việc thay đổi CEO hay sự điều chỉnh trong thói quen mua hàng của khách hàng, thì bạn đã bước sang địa hạt của lối "suy nghĩ kiểu phép thuật" (magical thinking) rồi. Hãy xoay xở xung quanh những ràng buộc cố định (fixed constraint) của bạn, thay vì phớt lờ chúng hay mơ mộng rằng chúng khác đi.

> _**Giải thích:** "magical thinking" (suy nghĩ kiểu phép thuật) là kiểu lập kế hoạch dựa trên những điều mình không thể kiểm soát, như thể chỉ cần mong ước là chúng sẽ tự xảy ra — giống đứa trẻ tin rằng ước một điều gì đó thì điều đó sẽ thành hiện thực._

Dù vậy, nếu bạn đang viết một vision hay strategy (chiến lược) chỉ cho riêng phần công ty của mình, hãy hiểu rằng một kế hoạch ở cấp cao hơn có thể làm đảo lộn kế hoạch của bạn. Ngay cả khi bạn đang viết cho phạm vi toàn bộ bộ phận engineering, một sự thay đổi trong định hướng kinh doanh cũng có thể khiến mọi quyết định của bạn trở nên vô hiệu. Hãy sẵn sàng xem lại vision của mình theo từng giai đoạn và đảm bảo rằng nó vẫn còn phù hợp với tổ chức. Khi bạn đạt được tiến triển trên vision hay strategy của mình, bạn có thể nhận ra rằng scope của mình thay đổi. Điều đó không sao cả! Chỉ cần làm rõ rằng nó đã thay đổi.

Cũng hãy làm rõ về loại tài liệu mà bạn dự định tạo ra. Tôi khuyên bạn nên bắt đầu bằng việc để mỗi thành viên trong nhóm nòng cốt nói thật rõ ràng về những tài liệu, bài thuyết trình, hay những "khẩu hiệu dán cản xe" (bumper sticker) mà họ hy vọng sẽ tồn tại khi công việc kết thúc. Sau đó hãy chọn một loại tài liệu và định dạng hợp lý đối với bạn và, quan trọng nhất, đối với sponsor của bạn. Nếu họ hào hứng với một cách tiếp cận cụ thể nào đó, hãy tự vấn lương tâm thật kỹ trước khi làm theo cách khác. Đừng làm cho cuộc sống của bạn khó khăn hơn mức cần thiết.

> _**Giải thích:** "bumper sticker" (khẩu hiệu dán cản xe ô tô) ở Mỹ là những câu khẩu hiệu ngắn gọn, dễ nhớ. Ở đây tác giả ví von một thông điệp chiến lược cô đọng đến mức có thể tóm gọn trong một câu slogan — thứ mà mọi người đều nhớ và lặp lại được._

## Đảm Bảo Nó Khả Thi (MAKE SURE IT'S ACHIEVABLE)

Khi suy nghĩ thấu đáo về dự án sắp tới, bạn thấy có bao nhiêu vấn đề lớn? Có những quyết định mà bạn thực sự không biết cách đưa ra, hay những khó khăn kỹ thuật khổng lồ nào không? Việc có một hai vấn đề mà bạn chưa biết cách giải quyết không có nghĩa là bạn không nên bắt tay vào, nhưng hãy suy nghĩ xem liệu vấn đề đó có giải quyết được hay không.

Một bước thực tế mà bạn có thể làm ở đây là trò chuyện với một người đã từng làm điều gì đó tương tự trước đây. Hãy hỏi đại loại như: "Tôi đang viết một vision/strategy và hiện tại tôi thấy phía trước có ba vấn đề mà tôi chưa biết cách xử lý. Tôi sẵn sàng thử, nhưng tôi không muốn lãng phí thời gian nếu việc này không giải quyết được. Bạn có thể cho tôi một cảm nhận trực giác (gut check) xem liệu tôi có đâm vào ngõ cụt hay không?" Hoặc có lẽ: "Mọi thứ phía trước có vẻ làm được và tôi chỉ có đúng một vấn đề, nhưng vấn đề đó là sếp tôi cho rằng đây là chuyện lãng phí thời gian và muốn tôi tập trung vào một việc hoàn toàn khác. Liệu việc này có đáng để tiếp tục không?"[^8]

Có thể bạn nghĩ rằng vấn đề này quan trọng và có thể giải quyết được, nhưng hiện tại không phải bởi chính bạn. Liệu có một huấn luyện viên (coach) hay mentor (người cố vấn) nào có thể giúp bạn vươn lên để làm được điều đó không? Hay việc này đơn giản là quá lớn so với vị trí hiện tại của bạn trong sự nghiệp? Nếu bạn là một staff engineer chùn bước trước một vấn đề được định cỡ cho một principal engineer, thì điều đó không hề phản ánh xấu về bạn: thực ra bạn đang phân tích rủi ro khá tốt đấy.

Nếu, ở cuối quá trình phân tích này, bạn quyết định rằng vấn đề không giải quyết được, hay ít nhất là không thể bởi bạn, thì bạn có năm lựa chọn:

- Tự dối lòng mình, bắt chéo ngón tay cầu may, và cứ làm bừa.
- Tuyển một người có những kỹ năng mà bạn đang thiếu, rồi hoặc làm việc cùng họ hoặc nhờ họ dẫn dắt dự án (và giao cho bạn một phần nhỏ trong đó để mài giũa kỹ năng của mình).
- Thu hẹp scope, đưa thêm các ràng buộc cố định vào, và bắt đầu lại chương này với một vấn đề có hình hài khác để giải quyết.
- Chấp nhận rằng sẽ không ai viết một vision/strategy để giải quyết những vấn đề mà bạn thấy, kết luận rằng công ty của bạn có lẽ vẫn sẽ ổn mà không cần đến nó, và đi làm việc khác.
- Chấp nhận rằng sẽ không ai viết một vision/strategy để giải quyết những vấn đề mà bạn thấy, kết luận rằng công ty của bạn sẽ không ổn nếu thiếu nó, và cập nhật lại CV của bạn.

> _**Giải thích:** "bắt chéo ngón tay" (cross your fingers) là cử chỉ cầu may của phương Tây. Lựa chọn cuối cùng — "cập nhật lại CV" — là cách nói hài hước ngụ ý: nếu công ty cần một vision sống còn mà không ai chịu làm, thì đã đến lúc bạn nên tìm việc ở nơi khác._

## Chính Thức Hóa Nó (MAKE IT OFFICIAL)

Trước khi chúng ta đi tiếp, hãy điểm lại những câu hỏi mà ta đã đặt ra dọc đường. Dưới đây là một danh sách kiểm tra (checklist) cần cân nhắc trước khi bắt đầu tạo ra một technical vision hay strategy.

☐ Chúng ta cần điều này.
☐ Tôi biết rằng giải pháp sẽ buồn tẻ và hiển nhiên.
☐ Chưa có một nỗ lực nào đang tồn tại (hoặc tôi đã tham gia vào nó).
☐ Có sự ủng hộ từ phía tổ chức.
☐ Chúng ta đồng thuận về thứ mà mình đang tạo ra.
☐ Vấn đề là có thể giải quyết được (bởi tôi).
☐ Tôi không tự dối lòng mình ở bất kỳ điều nào trong số trên.

Hãy tự vấn (introspect) một chút về câu hỏi cuối cùng đó. Nếu bạn không thể đánh dấu vào tất cả các ô này, thì theo ý kiến của tôi, bạn không nên tiếp tục. Có một chi phí cơ hội (opportunity cost) rất lớn nếu bạn dành thời gian cho một vision hay strategy thay vì cho bất kỳ công việc nào khác đang cần đến một staff+ engineer.

Tuy nhiên, nếu bạn thực sự cảm thấy đã sẵn sàng để bắt đầu, thì đây là một câu hỏi cuối cùng: bạn đã sẵn sàng cam kết với công việc này và bắt đầu làm việc một cách "công khai" (out loud) chưa? Đây có thể là thời điểm thích hợp để chính thức thiết lập việc tạo ra vision hay strategy thành một dự án, với tài liệu khởi động (kickoff documentation), các cột mốc (milestone), các mốc thời gian (timeline), và những kỳ vọng về việc báo cáo tiến độ. Nếu bạn có bất kỳ xu hướng nào hay trì hoãn hoặc dễ bị xao nhãng, thì những cấu trúc này lại càng đặc biệt quan trọng.

Mức độ minh bạch (transparency) của bạn ở đây sẽ phụ thuộc vào hiểu biết của bạn về tổ chức của mình: hãy nghĩ về tấm bản đồ địa hình mà bạn đã vẽ ở chương trước. Nếu bạn có thể cởi mở về công việc kiểu này, thì người khác sẽ dễ dàng mang thông tin đến cho bạn và tìm đến bạn để giúp đỡ hơn. Nếu bạn cảm thấy mình cần phải tạo ra một vision hay strategy trong bí mật, hãy hiểu vì sao lại như vậy. Liệu nó có nghĩa là bạn không có đủ sự ủng hộ? Liệu bạn có đang không chắc chắn về chính mức độ tự tin và cam kết của bản thân? Nếu bạn cần làm một chút công việc trước để tự thuyết phục bản thân rằng mình sẽ kiên trì với nó, thì thôi được, tôi sẽ không phán xét, nhưng hãy chính thức hóa nó ngay khi có thể. Nếu bạn đặt ra kỳ vọng cho mọi người, bạn sẽ ít có khả năng vấp phải những nỗ lực cạnh tranh hơn—hoặc ít nhất bạn cũng sẽ phát hiện ra chúng từ sớm.

[^7]: Nếu bạn nhảy thẳng đến chương về strategy này và bỏ qua toàn bộ phần tự vấn "Rốt cuộc công việc của bạn là gì?" ở phần trước của cuốn sách, thì scope của bạn chính là lĩnh vực (domain), team, hay các team mà bạn cảm thấy mình có trách nhiệm. Nó thường bao trùm cùng một khu vực mà manager của bạn phụ trách, nhưng không phải lúc nào cũng vậy.

[^8]: Câu trả lời cho câu hỏi này thường là không.



## Việc Viết (The Writing)

Phần chuẩn bị đã xong, dự án đã chính thức, bạn đã có sponsor (người bảo trợ/đỡ đầu), bạn đã có một core group (nhóm nòng cốt), và bạn đã chọn được một định dạng tài liệu. Công việc bạn đang làm đã được định khung và xác định scope (phạm vi). Đã đến lúc bắt đầu viết tài liệu một cách thực sự.

### Vòng Lặp Viết (THE WRITING LOOP)

Trong phần này, tôi sẽ trình bày một số kỹ thuật để thực sự tạo ra vision (tầm nhìn), strategy (chiến lược), hoặc tài liệu diện rộng khác của bạn. Chúng ta sẽ xem xét việc viết, phỏng vấn mọi người, suy nghĩ, và ra quyết định, cũng như giữ alignment (sự đồng thuận/cùng hướng) trong khi làm những việc đó. Những kỹ thuật này không nhất thiết diễn ra theo thứ tự tôi đang liệt kê. Thực tế, có lẽ bạn sẽ làm hầu hết chúng nhiều lần (xem Hình 3-2), thậm chí thỉnh thoảng còn quay ngược lại các bước trong phần "Approach" (Cách tiếp cận) khi góc nhìn của bạn thay đổi.

Sẽ luôn có thêm thông tin, vậy nên hãy để ý khi bạn bắt đầu thu được lợi ích giảm dần (diminishing returns) từ vòng lặp này. Một vision hay một strategy rất dễ bị kéo dài lê thê, đặc biệt nếu nó không phải dự án chính của bạn, vậy nên hãy timebox (đóng khung thời gian) cho công việc này và tự đặt cho mình một vài deadline. Nếu bạn đã thiết lập các milestone (cột mốc), hãy dùng chúng như một lời nhắc để ngừng lặp đi lặp lại và kết thúc. Đừng ngại dừng lại, ngay cả khi nó chưa "hoàn hảo": bạn có thể — và nên — xem lại tài liệu một cách đều đặn để xem context (bối cảnh) nào đã thay đổi. Nếu bạn bỏ sót điều gì đó, sẽ có những cơ hội để bổ sung nó sau này.

_(Hình 3-2: Lặp đi lặp lại trong việc viết một vision hay strategy.)_

#### Những ý tưởng ban đầu

Dưới đây là một số câu hỏi bạn có thể đặt ra khi mới bắt đầu nghĩ đến việc tạo một vision hay strategy. Những câu hỏi này chỉ là điểm khởi đầu: sẽ có nhiều stakeholder (bên liên quan) và nhiều góc nhìn, và đây chỉ là một bài tập giúp bạn sắp xếp suy nghĩ của mình trước khi trao đổi với người khác.

Đã có sẵn những tài liệu nào? Nếu đã có những vision hay strategy bao trùm cái của bạn, chẳng hạn như mục tiêu hay giá trị của công ty hoặc một định hướng sản phẩm đã công bố, bạn nên "kế thừa" mọi ràng buộc mà chúng đã đặt ra. Đây là lúc góc nhìn từ locator map (bản đồ định vị) của bạn sẽ phát huy tác dụng. Nếu bạn đang viết một technical vision (tầm nhìn kỹ thuật) ở quy mô rộng, bạn nên biết tổ chức của mình hy vọng đạt được điều gì trong vài năm tới. Tương lai mà bạn đang hình dung nên bao gồm cả sự thành công của những kế hoạch hiện hữu đó lẫn những thay đổi kỹ thuật phải xảy ra để làm nền tảng cho chúng.

Nếu có những tài liệu ở cấp team hoặc cấp group với scope nhỏ hơn của bạn, hãy cũng để tâm đến chúng. Đôi khi một vision hay strategy có scope rộng hơn chắc chắn sẽ buộc một cái có scope hẹp hơn phải thay đổi, nhưng hãy hiểu rõ sự xáo trộn mà điều đó gây ra và cân nhắc nó khi bạn nghĩ về các trade-off (đánh đổi).

Điều gì cần thay đổi? Hiện tại điều gì đang khó khăn? Nếu các team của bạn đang phàn nàn rằng họ bị tắc nghẽn bởi sự phụ thuộc (dependencies) vào các team khác, bạn có thể muốn nhấn mạnh quyền tự chủ (autonomy). Nếu các tính năng mới ra mắt (ship) chậm chạp, có lẽ điều bạn muốn là tốc độ lặp (iteration speed) nhanh. Nếu sản phẩm của bạn sập (down) nhiều ngang với lúc chạy được (up), có lẽ bạn cần tập trung vào độ tin cậy (reliability).

Với những gì bạn biết về công ty mình, group của bạn nên đầu tư vào đâu? Mark Richards và Neal Ford bàn về "architectural characteristics" (các đặc tính kiến trúc) trong phần mềm: khả năng mở rộng quy mô (scalability), khả năng mở rộng tính năng (extensibility), tính sẵn sàng (availability), v.v.⁹ Đặc tính nào trong số đó bạn sẽ cần đầu tư khi doanh nghiệp mở rộng hoặc thay đổi?

Hãy nghĩ lớn. Nếu bạn đang làm việc trong một codebase mà mất cả ngày để build và deploy, có thể bạn sẽ bị cám dỗ ước ao một sự cải thiện từng bước. "Cái này chỉ nên mất nửa ngày thôi!" Nhưng hãy đi xa hơn thế. Nếu bạn đặt ra mục tiêu deploy trong 20 phút, các team đang hướng tới mục tiêu đó sẽ có động lực để nghĩ ra những ý tưởng lớn hơn, táo bạo hơn. Có lẽ họ sẽ cân nhắc thay thế hệ thống CI/CD, hoặc loại bỏ một test framework vốn không bao giờ có thể tương thích với mục tiêu đó. Hãy truyền cảm hứng để mọi người sáng tạo. (Nhưng, như tôi sẽ bàn ở phần sau của chương này, đừng đặt ra những mục tiêu bất khả thi đối với tổ chức của bạn.)

Điều gì đang tuyệt vời như nó vốn có? Nếu bạn có hiệu năng nhanh nhạy, độ tin cậy vững như bàn thạch, và một UI đơn giản, gọn gàng, hãy chắc chắn rằng trạng thái tương lai của bạn bao gồm việc giữ lại những thứ đang vận hành tốt. Có thể rốt cuộc bạn sẽ cố ý đánh đổi một phần sự tuyệt vời đó để lấy thứ khác mà bạn muốn hơn, nhưng đừng làm điều đó một cách vô thức.

Điều gì là quan trọng? Có lẽ bạn đang nhận ra một mô-típ ở đây — câu hỏi này đã xuất hiện trong mọi chương cho đến giờ (và nó cũng sẽ còn xuất hiện nữa). Vision hay strategy của bạn sẽ ảnh hưởng đến công việc của nhiều người senior. Đừng lãng phí thời gian của họ hay của bạn vào những thứ không quan trọng. Chẳng hạn, nếu bạn yêu cầu các team thực hiện một cuộc migration (di chuyển/chuyển đổi) tốn kém từ hệ thống này sang hệ thống khác, thì tốt hơn hết là phải có một kho báu ở cuối chặng đường. Nỗ lực bỏ ra càng nhiều, kho báu càng cần phải xứng đáng.

Future You (Bạn của Tương lai) sẽ ước Present You (Bạn của Hiện tại) đã làm gì? Câu cuối đây! Tôi rất thích kỹ thuật hình dung một cuộc trò chuyện với Future Me (Tôi của Tương lai), già hơn hai hay ba tuổi (và hy vọng là khôn ngoan hơn). Tôi sẽ hỏi thế giới trông ra sao, chúng ta đã làm gì, và chúng ta ước gì mình đã làm. Vấn đề nào đang tệ đi một chút mỗi quý và sẽ trở thành một mớ hỗn độn thực sự nếu bị phớt lờ? Hãy giúp đỡ chính bản thân tương lai của bạn nếu có thể, và đừng phớt lờ những vấn đề đó. Tôi gọi những việc làm tốt này là "gửi một chiếc bánh quy vào tương lai": đó là một món quà nhỏ nhưng chân thành từ con người hiện tại của bạn dành cho con người tương lai của bạn.

> _**Giải thích:** "Sending a cookie into the future" là một cách nói hình tượng kiểu Mỹ. Hình dung như hôm nay bạn dành thời gian dọn dẹp, viết tài liệu rõ ràng, sửa một lỗi nhỏ trước khi nó thành lỗi lớn — giống như để dành sẵn một chiếc bánh ngon cho chính mình ăn vào ngày mai. Một việc nhỏ làm hôm nay sẽ khiến "bạn của tương lai" biết ơn._

#### Việc viết

Sau khi suy nghĩ thấu đáo qua những câu hỏi này, bạn có thể bắt đầu nhận ra các chủ đề (theme) và có quan điểm về điều gì là cấp bách nhất. Đây có thể là thời điểm tốt để bắt đầu một bản nháp (first draft) sơ bộ. Tuy vậy, hãy sẵn sàng để người khác làm bạn đổi ý, và có lẽ đổi ý rất nhiều. Bạn sẽ chỉnh sửa và lặp lại khi trao đổi với người khác và quyết định việc tiếp theo cần làm.

Viết theo nhóm có thể là việc rắc rối. Dưới đây là hai cách tiếp cận:

Để người dẫn dắt viết bản nháp đầu tiên để thảo luận

Một lựa chọn là người dẫn dắt của nhóm (một lần nữa, tôi giả định đó là bạn) viết một bản nháp đầu tiên để thảo luận. Cách tiếp cận này rất hữu ích trong việc mang lại cho tài liệu một giọng văn (voice) và một tập hợp các mối quan tâm nhất quán. Tuy nhiên, hãy lưu ý rằng bản nháp này chắc chắn sẽ bị ảnh hưởng bởi sở thích và mối liên hệ của tác giả. Những người review và biên tập sẽ bị thiên lệch bởi những gì đã có sẵn trong đó, đặc biệt nếu người viết có nhiều ảnh hưởng hoặc thâm niên (seniority) hơn họ.

Bạn có thể giúp giảm thiểu hiệu ứng này bằng cách dành nhiều thời gian trao đổi như một nhóm trước khi bắt đầu viết. Nếu bạn không có quan điểm mạnh mẽ về một số quyết định, hoặc thậm chí đã chọn một cách tùy tiện, hãy nói rõ điều đó: "Tôi gieo xúc xắc và chọn hướng này. Tôi nghĩ đây là một lựa chọn mặc định hợp lý nếu chúng ta không thể đi đến quyết định nào. Nhưng tôi cá là chúng ta có thể làm tốt hơn." Hãy chắc chắn tuyệt đối rằng bất kỳ ai có hiểu biết về hệ thống này nhiều hơn bạn sẽ cảm thấy an toàn khi bất đồng với bạn. "Strong ideas weakly held" (ý tưởng mạnh mẽ nhưng giữ một cách lỏng lẻo) chỉ có tác dụng nếu bạn thể hiện rõ như pha lê rằng đó chính là điều đang diễn ra.

> _**Giải thích:** "Strong ideas weakly held" là một câu châm ngôn quen thuộc trong giới kỹ sư: cứ mạnh dạn đưa ra quan điểm rõ ràng (strong), nhưng sẵn sàng buông bỏ ngay khi có bằng chứng tốt hơn (weakly held). Giống như khi bạn đề xuất một phương án thiết kế chắc nịch, nhưng đồng nghiệp đưa ra dữ liệu phản bác, bạn vui vẻ đổi ý thay vì bảo vệ đến cùng._

Tổng hợp nhiều bản nháp đầu tiên

Cách tiếp cận còn lại là mỗi người trong core group tự viết bản nháp đầu tiên của riêng mình, rồi sau đó có một người tổng hợp lại.¹⁰ Mojtaba Hosseini, một director of engineering tại Zapier, kể cho tôi nghe về một nhóm đã dùng cách tiếp cận này ở một công ty trước đây. Ông nói, việc có nhiều tài liệu là một cách tuyệt vời để thu được ý kiến không thiên lệch của mọi người, nhưng một số người tham gia rốt cuộc lại trở nên gắn bó về mặt cảm xúc với tài liệu của riêng mình, và quay sang chỉ trích tài liệu của người khác thay vì đóng góp cho chúng. Nhóm đó đã không chỉ định ai để gộp các bản nháp lại hoặc đóng vai trò phân xử khi hai bên bất đồng. Hosseini khuyên nên nói rõ ngay từ đầu rằng tất cả những tài liệu này đều là đầu vào (input) cho một tài liệu cuối cùng duy nhất mà mọi người đều được review ở cuối cùng — sẽ không có một tài liệu nào là "kẻ chiến thắng". Hãy đặt kỳ vọng rõ ràng về việc ai sẽ viết phiên bản cuối cùng đó và làm trung gian hòa giải các bất đồng.

#### Phỏng vấn

Ý tưởng và quan điểm của core group của bạn sẽ chỉ phản ánh trải nghiệm của những người trong nhóm đó. Bạn có thể không biết những gì mình không biết về những khó khăn ở các team khác ngoài team của mình — vậy nên hãy gạt định kiến sang một bên và trò chuyện với mọi người. Thật nhiều người. Đừng chỉ chọn những đồng nghiệp bạn vốn đã quen biết và quý mến: nhiều khả năng họ ở khá gần bạn về mặt tổ chức. Hãy tìm đến các leader, những người có sức ảnh hưởng (influencer), và những người sát với công việc ở các mảng khác.

Ban đầu, bạn có thể đặt những câu hỏi rộng, mở (open-ended) trong các buổi phỏng vấn của mình.

- "Chúng tôi đang xây dựng một kế hoạch cho X. Điều gì quan trọng cần đưa vào?"
- "Làm việc với… thì như thế nào?"
- "Nếu bạn có thể vung một cây đũa thần, bạn sẽ thay đổi điều gì về…?"

Khi bạn đã xác định scope và định khung công việc của mình, bạn có thể giới hạn scope của cuộc trò chuyện bằng cách mô tả cách bạn đang nghĩ về chủ đề, chia sẻ một tài liệu đang trong quá trình hoàn thiện (work-in-progress), hoặc xin phản ứng của họ về một cách tiếp cận straw man (phương án "bù nhìn" đưa ra để mọi người mổ xẻ, phản biện).

Hãy tối ưu hóa để thu được càng nhiều thông tin hữu ích càng tốt và để người được phỏng vấn cảm thấy mình là một phần của việc bạn đang làm. Tôi luôn kết thúc kiểu phỏng vấn này bằng câu: "Còn điều gì lẽ ra tôi nên hỏi bạn? Có điều gì quan trọng tôi đã bỏ sót không?"

Việc phỏng vấn còn có một lợi ích khác: nó cho người được phỏng vấn thấy rằng bạn coi trọng ý tưởng của họ và có ý định đưa chúng vào những gì bạn viết. Bạn sẽ nghe được về những vấn đề mà bạn chưa từng cân nhắc đến và những quan điểm mới về những vấn đề bạn vốn đã biết. Người khác có thể bất đồng với bạn về đâu là những vấn đề lớn nhất. Hãy giữ một tâm trí cởi mở và xem trọng suy nghĩ của họ.

#### Thời gian suy nghĩ

Dù bạn và nhóm của bạn thích xử lý thông tin theo cách nào (vẽ lên bảng trắng, viết, vẽ sơ đồ, tranh luận có cấu trúc, ngồi im lặng và nhìn chằm chằm vào bức tường), hãy chắc chắn dành cho mình thật nhiều thời gian để làm việc đó. Tôi suy nghĩ tốt nhất bằng cách viết, vậy nên khi làm việc trên một vision hay strategy, tôi cần viết các suy nghĩ của mình ra, rồi tinh chỉnh và biên tập chúng trong một thời gian dài cho đến khi chúng trở nên có ý nghĩa hơn đối với tôi. Tôi cũng thu được rất nhiều từ việc chỉ đơn giản là trò chuyện về các ý tưởng với đồng nghiệp, tự đặt cho nhau những câu hỏi và cố gắng mổ xẻ các sắc thái. Đồng nghiệp của tôi, Carl, thì ngược lại, thích nạp đầy thông tin vào não rồi để qua một đêm: thường thì sáng hôm sau anh ấy sẽ có những hiểu biết mới (insight). Trong một số trường hợp, bạn sẽ có thể xây dựng các nguyên mẫu (prototype) để thử nghiệm ý tưởng của mình. Trong những trường hợp khác, strategy sẽ mang tính tổng quát (high-level) hơn và thay vào đó bạn sẽ phải lần theo các hệ quả như một thí nghiệm tư duy (thought experiment).

Hãy cởi mở với những thay đổi trong suy nghĩ của bạn. Khi bạn tiến triển trong việc xác định các mảng cần tập trung hoặc các thử thách cần giải quyết, bạn sẽ nhận thấy mình đang tìm ra những cách mới để nói về chúng. Hãy dấn vào điều này và giúp nó diễn ra. Các mô hình tư duy (mental model) và các trừu tượng hóa (abstraction) mà bạn xây dựng sẽ giúp bạn nghĩ những suy nghĩ lớn hơn.

Thời gian suy nghĩ cũng là lúc tốt để kiểm tra lại động cơ của bạn. Hãy để ý xem bạn có đang mô tả một vấn đề theo lăng kính của một giải pháp mà bạn đã chọn sẵn hay không — đây có thể là một rào cản tâm lý đối với rất nhiều kỹ sư. Chúng ta bắt đầu bằng việc so sánh các vấn đề cần giải quyết, nhưng rồi lại thấy mình đang nói theo lăng kính của một công nghệ hoặc kiến trúc mà chúng ta "nên" dùng và sẽ làm mọi thứ tốt đẹp hơn. Như Cindy Sridharan nói: "Một kỹ sư có sức lôi cuốn hoặc giỏi thuyết phục có thể bán thành công dự án tâm huyết của mình như một dự án có lợi cho tổ chức, trong khi lợi ích thật sự, cùng lắm, có thể chỉ là hời hợt bề ngoài." Hãy đặc biệt cẩn trọng với những gì bạn đang tự bán cho chính mình! Khi nhìn vào công việc bạn đang định đề xuất làm, hãy hỏi "Đúng, nhưng tại sao?" hết lần này đến lần khác cho đến khi bạn chắc chắn rằng lời giải thích quay trở lại khớp với mục tiêu bạn đang cố đạt được. Nếu mối liên hệ đó mong manh, hãy trung thực về điều đó. Sẽ đến lúc dành cho dự án cưng (pet project) của bạn. Nhưng không phải lúc này.

---

⁹ Họ có một danh sách đầy đủ trong Chương 4 của cuốn sách _Fundamentals of Software Architecture_ (O'Reilly).

¹⁰ Sarah Grey, biên tập viên phát triển (development editor) của cuốn sách này, nói rằng đây có thể là một cơn ác mộng về mặt biên tập nếu không được xử lý cẩn thận, và rằng chỉ nghĩ đến việc tổng hợp tất cả những bản nháp này thôi đã khiến bà nhức đầu. Nếu bạn đi theo con đường này, hãy biết rõ mình đang dấn thân vào điều gì.



## Ra Quyết Định (MAKE DECISIONS)

Ở mỗi giai đoạn của việc tạo ra một vision (tầm nhìn) hay một strategy (chiến lược), bạn sẽ phải ra quyết định. Chương này đã bàn đến nhiều quyết định ở giai đoạn đầu: tạo loại tài liệu nào, lôi kéo ai vào cuộc, nhờ ai làm sponsor (người bảo trợ/đỡ đầu), khoanh vùng tham vọng của mình ra sao, tập trung vào mục tiêu hay vấn đề nào, phỏng vấn ai, và đóng khung công việc như thế nào. Khi triển khai vision hay strategy của mình, bạn sẽ cần cân nhắc các trade-off (đánh đổi), quyết định cách giải quyết một vấn đề, và quyết định nhóm người nào sẽ không đạt được điều họ mong muốn.

### Trade-off

Lý do khiến các quyết định trở nên khó khăn là vì mọi lựa chọn đều có ưu và nhược điểm. Dù bạn chọn gì, vẫn sẽ có những bất lợi đi kèm. Việc cân nhắc trước các ưu tiên của bạn có thể giúp bạn quyết định những bất lợi nào bạn sẵn sàng chấp nhận. Điều tương tự cũng đúng với ưu điểm: mọi giải pháp có lẽ đều tốt cho một thứ gì đó!

Một trong những cách hay nhất mà tôi từng thấy để làm rõ các trade-off là so sánh hai thuộc tính tích cực của kết quả bạn muốn. Tôi từng nghe người ta gọi đây là những "even over statement" (câu khẳng định kiểu "ưu tiên cái này hơn cả cái kia"). Khi bạn nói "Chúng ta sẽ tối ưu cho sự dễ dùng, ngay cả khi phải hy sinh hiệu năng" (optimize for ease of use even over performance) hay "Chúng ta sẽ chọn khả năng hỗ trợ dài hạn, ngay cả khi phải hy sinh thời gian ra thị trường" (long-term support even over time to market), bạn đang nói (mượn lời "The Agile Manifesto"): "Dù các mục ở bên phải vẫn có giá trị, chúng ta coi trọng các mục ở bên trái hơn." Cách đóng khung này làm cho các trade-off trở nên rõ ràng.

> _**Giải thích:** "Even over statement" là cách diễn đạt buộc bạn phải nói thẳng thứ tự ưu tiên. Thay vì nói "chúng ta muốn cả dễ dùng lẫn hiệu năng cao" (ai chẳng muốn vậy), bạn nói "dễ dùng > hiệu năng". Cả hai vế đều là điều tốt, nhưng khi xung đột, bạn đã biết trước sẽ chọn vế nào. Giống như khi đi mua nhà mà tự nhủ: "Gần chỗ làm, ngay cả khi phải hy sinh diện tích" — vậy là khi phải chọn giữa căn xa rộng và căn gần chật, bạn không phải đắn đo nữa._

### Xây Dựng Consensus

Đôi khi không một lựa chọn nào trên bàn có thể làm hài lòng tất cả mọi người. Hãy cố gắng đạt alignment (sự đồng thuận về định hướng), nhưng đừng kẹt lại để chờ full consensus (đồng thuận tuyệt đối): bạn có thể chờ mãi mãi, và thế là bạn lại ngầm chọn nguyên trạng (status quo). Hãy học một chiến thuật từ Internet Engineering Task Force (IETF), nơi có những nguyên tắc ra quyết định nổi tiếng là khước từ "vua chúa, tổng thống và bỏ phiếu" (kings, presidents, and voting) để chọn cái mà họ gọi là "rough consensus" (đồng thuận đại thể), với luận điểm rằng "việc không có ai phản đối còn quan trọng hơn việc tất cả cùng đồng ý." Nói cách khác, hãy nắm bắt cảm nhận chung của nhóm, nhưng đừng khăng khăng đòi mọi người phải hoàn toàn nhất trí. Thay vì hỏi "Mọi người có ổn với lựa chọn A không?", hãy hỏi "Có ai không thể chấp nhận sống chung với lựa chọn A không?"

Khi các working group (nhóm làm việc) của IETF ra quyết định, họ tìm kiếm sự đồng ý của một đa số lớn trong nhóm, và tìm cách bảo đảm rằng các điểm bất đồng chính đã được đề cập và tranh luận, dù không phải ai cũng hài lòng. Có thể không có một kết quả nào làm vui lòng tất cả, và họ chấp nhận điều đó. Trong lời tựa của Mark Nottingham cho cuốn _Learning HTTP/2_ của Stephen Ludin và Javier Garza (O'Reilly), ông ghi lại trải nghiệm của mình trong một nhóm như vậy: "Trong một vài trường hợp, mọi người nhất trí rằng việc tiến lên phía trước quan trọng hơn việc lập luận của một cá nhân nào đó giành phần thắng, nên chúng tôi ra quyết định bằng cách tung đồng xu."

Nếu rough consensus không thể đưa bạn đến một kết luận và bạn chưa sẵn sàng tung đồng xu, thì sẽ phải có ai đó đứng ra quyết định. Đây chính là lý do tốt nhất nên xác định ngay từ đầu rằng bạn, hoặc ai đó khác, có thẩm quyền lãnh đạo rõ ràng và có thể đóng vai trò người phá thế cân bằng (tiebreaker). Nếu không có ai ở vai trò đó, bạn có thể nhờ sponsor của mình phân xử, nhưng hãy xem đây là phương án cuối cùng. Sponsor của bạn nhiều khả năng ở quá xa quyết định này đến mức họ không có đủ ngữ cảnh, bạn sẽ phải xin rất nhiều thời gian của họ, và rốt cuộc họ có thể chọn một hướng đi mà chẳng ai vừa lòng.

#### Không quyết định cũng là một quyết định (mà thường là một quyết định tồi)

Khi bạn đang chọn giữa Phương án A và Phương án B, luôn có một phương án thứ ba ngầm ẩn, Phương án C: không quyết định. Người ta thường mặc định chọn Phương án C, vì nó cho phép họ đứng ngồi nước đôi và không làm mếch lòng ai. Đây là điều tệ nhất bạn có thể làm. Các quyết định giới hạn lại những khả năng và làm cho việc tiến lên trở nên khả thi. Không quyết định bản thân nó chính là một quyết định duy trì status quo, cùng với tất cả sự bất định bao quanh nó. Dù việc giữ cho các lựa chọn của mình mở ra vô hạn định có thể tạo cảm giác đem lại cho bạn sự linh hoạt, về lâu dài không gian giải pháp của bạn vẫn cứ rộng mãi. Những quyết định khác phụ thuộc vào quyết định này sẽ phải phòng hờ (hedge) để chuẩn bị cho bất kỳ hướng đi nào trong số các hướng mà bạn có thể chọn sau này.

Nếu bạn nhận ra mình sẽ cần thêm thông tin để ra một quyết định sáng suốt, thì thông tin thêm đó là gì, và bạn lấy nó bằng cách nào? Nếu bạn chọn chờ đợi, thì bạn đang chờ điều gì? Hãy nhớ rằng thường thì bạn không cần ra quyết định tốt nhất, mà chỉ cần một quyết định đủ tốt. Nếu bị mắc kẹt, hãy đặt một khung thời gian (timebox). Thay vì nói "Chúng ta sẽ chọn hệ thống lưu trữ tốt nhất hành tinh", hãy thử "Hãy nghiên cứu các hệ thống lưu trữ trong hai tuần tới và chọn vào cuối thời hạn đó."

Đôi khi có những lập luận chính đáng để trì hoãn một quyết định. Trang web ra quyết định tuyệt vời The Decider liệt kê một vài trường hợp: khi thời gian và công sức bạn phải đầu tư để quyết định không đáng so với bất kỳ lợi ích nào mà quyết định đó mang lại, khi quyết định sai dẫn đến hậu quả nặng nề còn quyết định đúng lại đem lại phần thưởng ít ỏi, hoặc khi bạn nghi ngờ rằng tình huống có thể tự nó biến mất. Nhưng điểm mấu chốt là bạn _quyết định không quyết định_. Bạn thêm "không ra quyết định nào (giữ status quo)" vào danh sách các lựa chọn của mình và cố tình chọn nó. Bạn không chỉ đơn giản là giơ tay đầu hàng rồi bỏ đi.

Khi bạn không thể chắc chắn rằng quyết định của mình là một quyết định tuyệt vời, hãy nghĩ xem điều gì có thể trục trặc. Bạn có thể đưa vào những cách để điều chỉnh hướng đi (course-correct) hoặc giảm thiểu bất kỳ kết quả tiêu cực nào không? Hãy làm sao để nếu bạn sai, thì đó không phải là một thảm họa.

### Trình Bày Quá Trình Suy Luận Của Bạn

Dù bạn ra quyết định bằng cách nào, hãy ghi chép lại nó, bao gồm cả các trade-off mà bạn đã cân nhắc và cách bạn đi đến quyết định cuối cùng. Đừng lờ đi các nhược điểm: hãy nói thật rõ về chúng và giải thích vì sao bạn vẫn quyết định đây là con đường đúng đắn. Trong một số trường hợp, sẽ thật sự không thể làm vừa lòng tất cả mọi người, nhưng ít nhất bạn có thể cho thấy mình đã hiểu và cân nhắc tất cả các lập luận. Việc cung cấp cho đồng nghiệp thông tin này không chỉ là một sự tôn trọng, mà còn giảm rủi ro phải mang quyết định ra "xét xử lại" mỗi khi có một người mới gia nhập dự án và cho rằng bạn chưa nhận ra những nhược điểm mà họ nhìn thấy.

Việc làm cho một ai đó không hài lòng, đáng tiếc thay, là điều không thể tránh khỏi khi bạn tạo ra một strategy hay vision. Nếu ai cũng đạt được điều mình muốn, thì nhiều khả năng là bạn chẳng đưa ra quyết định thực sự nào cả. Hãy đồng cảm và cố gắng giải quyết vấn đề của mọi người khi có thể, nhưng hãy đưa ra một phán quyết dứt khoát và cho thấy vì sao bạn đã chọn điều bạn chọn.

## Đạt Được Alignment Và Duy Trì Alignment (GET ALIGNED AND STAY ALIGNED)

Hãy hiểu rõ ai sẽ là đối tượng cuối cùng của bạn. Bạn sẽ cần thuyết phục một số ít developer (lập trình viên) đồng nghiệp? Cả công ty? Hay những người bên ngoài công ty bạn? Hãy nghĩ xem làm thế nào để đưa được mỗi nhóm cùng lên đường với bạn.

Hãy luôn cập nhật cho sponsor của bạn về những gì bạn đang lên kế hoạch và mọi việc đang tiến triển ra sao. Điều đó không có nghĩa là bạn nên gửi cho họ một tài liệu 20 trang chưa biên tập trong khi bản thân bạn còn đang loay hoay tìm xem mình muốn nói lên điều gì. Hãy dành thời gian sắp xếp lại suy nghĩ để bạn có thể đem đến cho họ một bản tóm tắt về cách bạn đang tiếp cận các vấn đề khác nhau và các lựa chọn của bạn là gì. Trừ khi họ muốn xem bản đang làm dở, hãy chia sẻ những điểm nổi bật trong những gì bạn đang viết, thay vì những chi tiết tủn mủn rườm rà. Cụ thể, nếu bạn đang viết một strategy, hãy đảm bảo bạn đạt được alignment ít nhất tại các cột mốc chính: sau khi bạn đã đóng khung phần chẩn đoán (diagnosis), sau khi bạn đã chọn một guiding policy (chính sách định hướng), và một lần nữa sau khi bạn đã đề xuất một số hành động. Nếu sponsor của bạn tin rằng bạn đang đi sai đường, bạn sẽ muốn biết điều đó trước khi đổ thêm nhiều thời gian vào nó.

### Hãy Hợp Lý

Con đường của bạn nên mang tính khát vọng, nhưng không phải là bất khả thi. Một số thay đổi quá tốn kém đến mức không đáng để biện minh cho khoản đầu tư. Những nỗ lực khác thì đơn giản là sẽ không giành được sự ủng hộ trong tổ chức của bạn. Có một khái niệm trong khoa học chính trị gọi là Overton window (cửa sổ Overton) (Hình 3-3): phạm vi những ý tưởng được dung thứ trong diễn ngôn công khai mà không bị xem là quá cực đoan, ngớ ngẩn hay rủi ro. Nếu các ý tưởng của bạn quá viễn tưởng đối với những người mà bạn cần họ tin vào chúng, đồng nghiệp sẽ gạt bỏ tài liệu của bạn và bạn sẽ mất uy tín (sẽ bàn kỹ hơn ở Chương 4). Hãy ý thức về những gì tổ chức của bạn sẽ chấp nhận, và đừng dấn thân vào một trận chiến không thể thắng.

> _**Giải thích:** Overton window là khái niệm chỉ "vùng ý tưởng được xã hội chấp nhận nói ra vào một thời điểm". Một ý tưởng có thể ban đầu nằm ngoài cửa sổ này (bị coi là điên rồ), rồi theo thời gian dịch dần vào trong (trở nên hợp lý, thậm chí thành chính sách). Trong công ty cũng vậy: đề xuất "viết lại toàn bộ hệ thống bằng ngôn ngữ mới toanh" có thể nằm ngoài cửa sổ ở thời điểm này, nhưng sau vài năm và vài sự cố, nó có thể trở thành điều ai cũng gật gù._

_(Hình 3-3: Overton window cho thấy những ý tưởng nào được chấp nhận về mặt chính trị tại một thời điểm nhất định (nguồn: dựa trên một hình ảnh từ Toronto Guardian).)_

### Nemawashi

Nếu bạn liên tục giữ cho các stakeholder (bên liên quan) cùng alignment trong suốt quá trình, thì tài liệu của bạn sẽ không bao giờ có một thời điểm mà bạn chia sẻ một bản hoàn chỉnh cho một nhóm người vốn lần đầu tiên mới biết đến nó. Khi tôi trò chuyện với Zach Millman, pillar tech lead tại Asana, về việc tạo ra một strategy ở đó, anh kể rằng anh đã dùng quy trình _nemawashi_, một trong những trụ cột của Toyota Production System. Nó có nghĩa là chia sẻ thông tin và đặt nền móng trước, để đến lúc một quyết định được đưa ra thì đã sẵn có sự đồng thuận về quan điểm.[^11] Nếu có một ai đó sẽ phải "gật đầu" thông qua kế hoạch của bạn, bạn sẽ muốn những người đó bước vào bất kỳ cuộc họp ra quyết định nào với tâm thế đã được thuyết phục rằng thay đổi này là điều đúng đắn nên làm. Tôi luôn diễn đạt điều này là "Đừng kêu gọi bỏ phiếu khi chưa biết chắc mình đã có đủ phiếu", nhưng tôi đã rất vui khi biết được rằng có hẳn một từ để gọi nó.

> _**Giải thích:** "Nemawashi" (根回し) là một từ tiếng Nhật. Nghĩa đen của nó trong nghề làm vườn là "đào quanh gốc rễ" — trước khi bứng một cái cây đi trồng chỗ khác, người ta cẩn thận đào và quấn bọc bộ rễ từ trước để cây không bị sốc và sống được. Trong văn hóa doanh nghiệp Nhật, nemawashi chỉ việc đi gặp riêng từng người liên quan để bàn bạc và tạo đồng thuận âm thầm từ trước, sao cho khi vào cuộc họp chính thức thì quyết định gần như đã được "chốt ngầm" và chỉ còn việc công bố. Nói nôm na kiểu Việt: "đi tiền trạm", "lót đường", "đánh tiếng trước với mọi người"._

Keavy McMinn cũng kể một câu chuyện tương tự về một strategy mà cô tạo ra hồi còn ở Github. Đến lúc cô sẵn sàng chia sẻ tài liệu với cả công ty, cô đã có được sự ủng hộ trọn vẹn (buy-in) từ sếp của mình và sếp của sếp, và cô đã làm cả đống công việc chuẩn bị hậu trường. Những người ra quyết định đã biết trước rằng công việc này nên được bố trí nhân sự. Việc công bố tài liệu vẫn tạo ra động lực và sự hào hứng quanh công việc đó, đồng thời giúp một lượng khán giả rộng hơn làm rõ các chi tiết và đồng thuận với những quyết định.

Đừng quên rằng việc đạt alignment không chỉ có nghĩa là thuyết phục người khác về điều gì đó. Nó là con đường hai chiều. Khi bạn thảo luận về kế hoạch cho một vision hay strategy, những kế hoạch đó có thể thay đổi. Bạn có thể nhận ra rằng nhiều người đang mắc kẹt ở một khía cạnh nào đó trong tài liệu mà thật ra không quan trọng lắm đối với bạn, nên rốt cuộc bạn loại bỏ nó đi. Bạn có thể nhượng bộ ở một điểm vốn là nguồn gốc của xung đột, hoặc tô đậm thêm một thứ gì đó vốn không quá quan trọng với bạn nhưng lại thật sự gây tiếng vang với khán giả của bạn. Bạn thậm chí có thể tìm ra một đích đến tốt hơn để nhắm tới một cách hoàn toàn chính đáng. Tất cả những điều này đều ổn cả, và đó là lý do vì sao việc viết một tài liệu như thế này tốn thời gian.

### Trau Chuốt Câu Chuyện Của Bạn

Một vision hay strategy mà không phải ai cũng biết đến thì chẳng có mấy giá trị đối với bạn. Bạn sẽ biết định hướng đã được hiểu thấu đáo nếu mọi người tiếp tục đi đúng hướng ngay cả khi bạn không có mặt trong phòng để tác động lên các quyết định của họ. Nhưng để điều đó xảy ra, bạn sẽ cần đưa được thông tin vào đầu mọi người. Bạn không thể làm vậy nếu bạn đưa cho cả tổ chức một tài liệu dài để học thuộc; bạn sẽ cần phải giúp họ. Đây chính là chỗ mà câu nói súc tích một dòng hay khẩu hiệu kiểu "miếng dán cản xe" (bumper sticker) mà tôi đã nhắc đến trước đó có thể thật sự tỏa sáng. Trong bài viết "Making the Case for Cloud Only", Mark Barnes kể về việc nghĩ ra khẩu hiệu "Cloud only 2020" như một cách đầy sức mạnh để giúp mọi người ở Financial Times dễ dàng ghi nhớ chiến lược cloud của họ. Sarah Wells, khi nói về cùng cuộc di trú (migration) đó, bổ sung thêm: "Đó chắc chắn là điều duy nhất trong chiến lược kỹ thuật của chúng tôi mà các developer có thể đọc vanh vách." Nếu các team của bạn biết, hiểu, và cứ tiếp tục nhắc đi nhắc lại câu chuyện về nơi họ đang hướng tới, thì khả năng bạn đến được đó cao hơn rất nhiều.

> _**Giải thích:** "Bumper sticker" là miếng dán nhỏ người Mỹ hay dán ở cản sau (ba-đờ-sốc) xe hơi, thường in một câu khẩu hiệu cực ngắn, dễ nhớ, đọc lướt qua là hiểu. Ý ở đây là chiến lược của bạn nên gói gọn được thành một câu ngắn gọn như vậy — kiểu "Cloud only 2020" — để ai cũng nhớ và lặp lại được, thay vì một tài liệu dài lê thê._

Dự án của bạn cũng có nhiều khả năng thành công hơn — và tốn ít vốn xã hội (social capital) hơn — nếu bạn có thể thuyết phục được mọi người rằng họ _muốn_ đến nơi mà bạn đang mô tả. Khi viết, hãy nghĩ về việc lời lẽ của bạn sẽ được tiếp nhận ra sao và hãy rõ ràng về câu chuyện mà bạn đang cố kể. Quay lại với ý tưởng vẽ một tấm bản đồ kho báu, hãy hình dung rằng bạn đã vẽ xong, và giờ bạn đang ngồi trong quán bar của dân hải tặc, trải tấm bản đồ kho báu ra trên bàn và cố làm cho những người khác cùng bàn muốn lên đường với bạn. Bạn sẽ nói gì với họ?

Bạn cần một câu chuyện dễ hiểu, gần gũi, và dễ chấp nhận (comprehensible, relatable, and comfortable).

Trước hết, bạn sẽ muốn bảo đảm câu chuyện _dễ hiểu_. Một câu chuyện ngắn gọn, mạch lạc thì có sức lôi cuốn hơn nhiều so với một danh sách các đầu việc rời rạc, không liên kết. Rất khó làm cho người ta hào hứng với một thứ mà họ không hiểu, và bạn đang bỏ lỡ cơ hội để họ kể lại câu chuyện đó khi bạn không có ở đó. Ngay cả khi họ bị cuốn theo nhờ sự nhiệt huyết của bạn, nếu họ không thật sự hiểu kế hoạch, họ cũng không thể trở thành người cổ vũ cho nó.

Hãy bảo đảm câu chuyện _gần gũi_. Lý do khiến kho báu trở nên hấp dẫn đối với bạn có thể chẳng hề hấp dẫn chút nào đối với người khác, nên cách bạn đóng khung câu chuyện thật sự rất quan trọng. Nếu vision của bạn là chính team của bạn sẽ giải quyết được những vấn đề khó chịu nhất, sống vui vẻ hơn, và ăn kem, thì điều đó khá hấp dẫn… đối với những người trong team bạn. Nếu việc đạt được vision đó sẽ cần đến công sức từ các team khác, bạn sẽ cần nhiều hơn thế. Hãy cho thấy công việc của bạn sẽ làm cho cuộc sống của họ tốt hơn nữa.

Tương tự, hãy nhớ tới Overton window và bảo đảm câu chuyện _dễ chấp nhận_. Một câu chuyện hấp dẫn đưa người ta lên hành trình từ A đến B chỉ có tác dụng nếu họ thật sự đang ở điểm A. Nếu họ đang ở một nơi cách A rất xa về phía sau, có lẽ bạn sẽ thành công hơn khi thuyết phục họ về A trước, rồi chờ cho đến khi ý tưởng đó được coi là hợp lý và được chấp nhận rộng rãi, mới đưa họ sang bước tiếp theo.

Câu chuyện của bạn cũng sẽ giúp ích cho mọi người khi họ thực thi kế hoạch. Như Mojtaba Hosseini nói với tôi: "Khi mọi chuyện trở nên khó khăn, ai cũng cần biết rằng những khó khăn này là điều đã được lường trước, và rằng chúng có thể vượt qua được. Đừng chỉ kể câu chuyện về hũ vàng ở cuối hành trình. Khi có vấn đề phát sinh, bạn cần có khả năng nhấn mạnh rằng đây chính là phân đoạn trong câu chuyện mà các anh hùng bị rơi xuống hố… nhưng rồi họ lại thoát ra được!"

[^11]: Như anh viết, bạn muốn nghe những "ý kiến nảy lửa" (spicy opinions) trong các cuộc họp một-một (one-on-one) và điều chỉnh kế hoạch của mình khi cần trước khi những người ra quyết định họp với nhau thành một nhóm.


## Tạo Bản Thảo Cuối Cùng (CREATE THE FINAL DRAFT)

Khi bạn đã bỏ ra hàng tuần hoặc hàng tháng để soạn một tài liệu, có thể bạn khó tin nổi điều này, nhưng không phải ai cũng hào hứng đọc nó. Đừng tự ái! Dù người ta có thiện chí đến đâu, một tài liệu dài vẫn có thể nằm im trong một tab trình duyệt suốt một thời gian rất, rất dài. Hãy nghĩ xem làm thế nào để tài liệu dễ đọc, hoặc chia sẻ những điểm nổi bật bằng một cách khác. Tránh những khối chữ dày đặc. Hãy dùng hình ảnh, gạch đầu dòng, và thật nhiều khoảng trắng. Nếu bạn tìm được cách trình bày các luận điểm sao cho rõ ràng và dễ nhớ, sẽ có nhiều người nắm bắt được chúng hơn.

Một cách là sử dụng "personas" (chân dung người dùng/nhân vật đại diện): mô tả một số người chịu ảnh hưởng bởi vision hoặc strategy của bạn — developers, end users, hay bất kỳ stakeholder nào của bạn — và mô tả trải nghiệm của họ trước và sau khi công việc hoàn thành. Một cách tiếp cận khác là mô tả một kịch bản thực tế đang khó khăn, tốn kém, hoặc thậm chí bất khả thi đối với doanh nghiệp ở hiện tại, rồi cho thấy điều đó sẽ thay đổi ra sao. Hãy cụ thể nhất có thể. Trừ khi bạn chỉ đang trình bày cho các kỹ sư trong cùng lĩnh vực, hãy tránh dùng biệt ngữ (jargon). Một số người đọc sẽ bắt đầu lơ đãng ngay khi gặp vài từ viết tắt hoặc thuật ngữ kỹ thuật mà họ không hiểu.

Bạn có thể thấy hữu ích khi có thêm một loại tài liệu thứ hai đi kèm với tài liệu mà bạn đã viết. Nếu bạn sắp trình bày tại một buổi all-hands (họp toàn thể) hoặc sự kiện tương tự, bạn sẽ cần một bộ slide. Bạn có thể muốn có cả một tài liệu chi tiết theo dạng tiểu luận hoặc gạch đầu dòng, lẫn một "elevator pitch" (bài chào hàng ngắn gọn cô đọng trong vài câu) dài một trang chứa các ý tưởng ở mức cao. Nếu bạn thoải mái chia sẻ với người ngoài công ty, bạn có thể viết một bài blog đăng bên ngoài: đây cũng có thể là một cơ hội nữa để tiếp cận cả những độc giả nội bộ.

> _**Giải thích:** "Elevator pitch" là cách nói ví von ở Mỹ: tưởng tượng bạn tình cờ gặp sếp lớn trong thang máy và chỉ có khoảng 30 giây trước khi cửa mở — bạn phải tóm tắt ý tưởng của mình thật ngắn gọn, hấp dẫn để họ "mua" ngay. Ở đây nó chỉ một bản tóm lược cực ngắn nêu được tinh thần chính của vision/strategy._

### Ra Mắt (The Launch)

Có một sự khác biệt giữa một tài liệu vision chỉ là ý tưởng của một cá nhân, và một vision đã trở thành kim chỉ nam (north star) được công ty hay tổ chức chính thức tán thành, với các team đang nỗ lực để hiện thực hóa nó. Tôi đã chứng kiến rất nhiều tài liệu "chết yểu" ngay tại điểm này, bởi vì tác giả không biết cách biến chúng thành hiện thực.

#### Biến Nó Thành Chính Thức (MAKE IT OFFICIAL)

Đâu là khác biệt giữa việc tài liệu là của bạn và việc nó là của tổ chức? Phần lớn nằm ở niềm tin (belief). Niềm tin đó bắt đầu bằng sự tán thành (endorsement) từ bất kỳ ai là người có thẩm quyền cao nhất đối với scope mà tài liệu của bạn cần. Thường thì đó là người đứng đầu chuỗi people-manager (chuỗi quản lý con người): director, các VP, CTO, hoặc một lãnh đạo cấp cao khác của bạn. Nếu bạn đã áp dụng nemawashi và duy trì alignment với những người có ý kiến quan trọng, có thể người đó đã sẵn sàng ủng hộ rồi. Nếu vậy, hãy xem họ có sẵn lòng gửi một email, thêm tên mình vào tài liệu như một sự tán thành, nhắc đến nó khi mô tả các mục tiêu của quý tới, mời bạn trình bày kế hoạch tại một buổi all-hands có quy mô phù hợp, hay thực hiện một cử chỉ công khai nào khác thể hiện việc chấp nhận kế hoạch như một điều có thật hay không. Nếu bạn chưa có được sự ủng hộ của họ, hãy nhờ sponsor (người bảo trợ/đỡ đầu) giúp bạn "bán" ý tưởng.

Hãy đảm bảo tài liệu của bạn trông giống một thứ chính thức. Hãy đặt nó trên một website nội bộ trông có vẻ chính thống. Đóng lại mọi bình luận còn sót và xóa mọi mục to-do. Cân nhắc gỡ bỏ khả năng thêm bình luận, và thay vào đó để lại một địa chỉ liên hệ để nhận phản hồi. Nếu bạn có thể đưa người đứng đầu phòng ban hoặc cấp tương tự vào làm đầu mối liên hệ, điều đó sẽ có sức nặng lớn hơn nhiều so với việc trên đầu tài liệu chỉ có tên các kỹ sư.

Một tài liệu được chính thức tán thành sẽ trao cho mọi người một công cụ để ra quyết định. Tuy nhiên, còn một phần quan trọng khác trong việc biến tài liệu thành hiện thực: thực sự bố trí nhân sự (staffing) cho công việc trong đó. Nếu bạn đã đề xuất các dự án mới hoặc công việc xuyên tổ chức (cross-organization), bạn có thể cần headcount (chỉ tiêu nhân sự) — và những con người thực sự để lấp đầy chỉ tiêu đó. Nếu bạn cần ngân sách, năng lực tính toán, hoặc các nguồn lực khác để công việc diễn ra, nhu cầu đó lẽ ra đã được nêu lên trong quá trình thống nhất về hướng đi, nhưng giờ đây bạn sẽ phải đối mặt với thực tế của việc thực sự xin được chúng. Hãy trao đổi với sponsor về cách làm việc trong khuôn khổ các quy trình ưu tiên (prioritization), headcount, OKR, hoặc ngân sách thông thường của bạn.

Tùy vào tổ chức của bạn, có thể bạn sẽ tự mình chịu trách nhiệm bắt đầu thực thi strategy, hoặc bạn sẽ bàn giao nó cho người khác để họ làm. Theo kinh nghiệm của tôi, tất cả các bạn sẽ thành công hơn nếu bạn ở lại đồng hành với nó, đảm bảo công việc duy trì được động lực (momentum) và kế hoạch vẫn rõ ràng khi vision hay strategy chuyển hóa thành các dự án thực tế.

#### Giữ Cho Nó Luôn Tươi Mới (KEEP IT FRESH)

Việc cho ra mắt (shipping) một vision hay strategy không có nghĩa là bạn có thể ngừng suy nghĩ về nó. Hướng đi của doanh nghiệp hoặc bối cảnh kỹ thuật rộng hơn có thể thay đổi, và bạn sẽ cần thích nghi. Bạn cũng có thể đơn giản là phát hiện ra rằng hướng đi mình đã chọn là sai. Chuyện đó vẫn xảy ra. Hãy sẵn sàng xem lại tài liệu của mình sau một năm, hoặc sớm hơn nếu bạn nhận ra nó không hiệu quả. Nếu vision hay strategy không còn giải quyết được các vấn đề kinh doanh của bạn, đừng ngại lặp (iterate) lại trên nó. Hãy giải thích bạn có thông tin gì mới hoặc điều gì đã thay đổi, cập nhật nó, và kể một câu chuyện mới.

## Case Study: SockMatcher

Đã đến lúc quay lại với những người bạn của chúng ta ở SockMatcher. Khi đọc kịch bản ở đầu chương, có thể bạn đã có sẵn vài ý tưởng về những gì họ nên làm. Xét trên một số khía cạnh, các vấn đề kỹ thuật thì dễ giải quyết. Nhưng thực hiện một thay đổi tác động đến nhiều người thì hoàn toàn không hề dễ.

Hãy tưởng tượng bạn là một staff engineer làm việc tại SockMatcher. Dưới đây là câu chuyện về cách bạn tiếp cận (approach), viết tài liệu, và ra mắt.

#### Cách Tiếp Cận (APPROACH)

Dự án trước của bạn vừa khép lại, và bạn đang tìm kiếm một việc gì đó có tác động (impactful) để làm tiếp theo, lý tưởng nhất là một việc hơi vượt quá tầm với hiện tại của bạn một chút. Việc xây dựng một kế hoạch cho phần core architecture (kiến trúc lõi) gây tranh cãi nhất công ty chắc chắn đáp ứng được tiêu chí đó. Nó cũng có vẻ là một vấn đề quan trọng, một vấn đề có thể tạo tác động to lớn lên doanh nghiệp.

Manager của bạn thì dè dặt. Nhiều người khác đã từng cố giải quyết phần kiến trúc này trước đây — đây có thể là một sa mạc không thể nào băng qua nổi! Bạn đề xuất rằng mình sẽ dành ra một vài tuần để hiểu vì sao các nỗ lực trước đó đã thất bại. Nếu bạn không có một lý do thuyết phục để tin rằng hành trình của mình có thể khác đi, bạn sẽ không làm nó.

##### Vì sao các nỗ lực trước đó không thành công?

Bạn bắt đầu bằng việc trò chuyện với hai staff engineer từng thử tái cấu trúc (re-architecting) khối monolith trong quá khứ.

Người thứ nhất, Pierre, đã dành ba tháng để tạo ra một bản thiết kế kỹ thuật chi tiết cho khối monolith và phần kiến trúc xung quanh. Các team khác chẳng mấy ấn tượng: họ không đồng tình với một số trade-off (đánh đổi) mà Pierre đã chọn, hướng đi đó không khớp với kế hoạch riêng của họ cho các component của mình, và họ không thích bị dúi cho một giải pháp đã định sẵn để buộc phải triển khai. Không thể khơi dậy được nhiệt huyết của mọi người, Pierre kết luận rằng vấn đề này không thể giải quyết được (ít nhất là không thể với đội ngũ kỹ sư hiện tại). Anh ta đến giờ vẫn còn khá cáu kỉnh về chuyện đó.

Kỹ sư còn lại, Geneva, đặt mục tiêu xây dựng một liên minh (coalition) trước khi bắt tay vào việc tái cấu trúc. Cô lập ra một working group (nhóm làm việc) và đã có rất nhiều người quan tâm. Các thành viên ban đầu hăng hái muốn hợp tác với nhau, nhưng working group lại sa lầy vào tranh luận và không thể thống nhất được một con đường nào. Hàng giờ họp hành trở thành một "hố đen" ngốn thời gian, và người ta ngừng tham gia, bao gồm cả Geneva.

Khi trò chuyện với những kỹ sư này và những kỹ sư khác có ý kiến về việc "giải quyết" khối monolith, bạn nhận ra hai khuôn mẫu (pattern). Khuôn mẫu thứ nhất là hầu hết mọi người đều có sẵn trong đầu một giải pháp cụ thể: "Vấn đề là chúng ta không có microservices" hoặc "Chúng ta chỉ cần shard các data store là xong." Ai cũng muốn giải pháp của mình "thắng," nên consensus (sự đồng thuận) là điều bất khả thi. Khuôn mẫu thứ hai là mọi người chỉ chăm chăm tập trung vào các vấn đề kỹ thuật. Có rất nhiều ý tưởng vững vàng về mặt kỹ thuật, nhưng lại không có kế hoạch nào về việc làm sao để cả tổ chức đồng thuận đi theo một con đường tiến lên phía trước.

Bạn cho rằng mình có thể thành công hơn nếu xem việc tạo alignment trong tổ chức (organizational alignment) là mấu chốt (crux) của vấn đề. Bạn quyết tâm tìm được một executive sponsor (người bảo trợ ở cấp lãnh đạo) và đảm bảo rằng bất kỳ hướng đi nào bạn đề xuất không chỉ là những giải pháp kỹ thuật tốt, mà còn phải khả thi trong nội bộ tổ chức này. Bạn sẽ thực dụng (pragmatic) và bỏ bớt cái tôi (low-ego), giúp những ý tưởng sẵn có thành công thay vì cố gắng để hướng đi của riêng mình giành phần thắng.


### Sponsorship (Sự bảo trợ)

Sau dự án vừa rồi, bạn đã có một ít social capital (vốn xã hội) và uy tín (xem Chương 4) tích lũy được, nhưng bạn biết chừng đó vẫn chưa đủ để thuyết phục tất cả các team đang quan tâm tới monolith. Bạn cũng biết rằng mình sẽ phải đưa ra một số quyết định, và bạn không thể làm hài lòng tất cả mọi người. Nếu bạn cần consensus (sự đồng thuận) hoàn toàn, bạn sẽ không thành công. Hơn nữa, bất kỳ kế hoạch nào bạn lập ra cũng có khả năng tạo ra các engineering project (dự án kỹ thuật). Nếu bạn không thể bố trí được nhân lực cho công việc đó, bạn thà biết điều này sớm, trước khi phí phạm thời gian của mình. Bạn cần một executive sponsor (sponsor cấp lãnh đạo — người bảo trợ/đỡ đầu ở cấp điều hành).

Bạn bắt đầu với Jody, vị director (giám đốc) có các team đang vận hành monolith: bà ấy có lợi ích thiết thân trong việc làm cho nó dễ bảo trì hơn. Nhưng bà đã chứng kiến người của mình bị cuốn vào hai lần nỗ lực thay đổi kiến trúc trước đây, và bà muốn bảo vệ quỹ thời gian của họ. Họ có các dự án riêng, và bà không muốn họ bị phân tâm bởi lại thêm một sáng kiến mới. Dù bà ủng hộ việc tái kiến trúc, nhưng đó là kiểu ủng hộ "Sang năm chăng, hy vọng vậy, có thể". Bà không hứng thú với việc cam kết bất kỳ ai cho công việc này.

Điểm dừng tiếp theo của bạn là Jesse, vị director đang đảm nhận việc ra mắt dòng sản phẩm hộp đựng thực phẩm. Với dự án nổi bật này sắp đi vào hoạt động, Jesse có thể có khả năng tiếp cận nhân lực dễ dàng hơn, và nếu bạn có thể align (đồng bộ/gióng thẳng hàng) các success metric (chỉ số thành công) của ông ấy với của bạn, thì nhiều khả năng ông sẽ ủng hộ công việc này. Khi bạn trò chuyện với Jesse, bạn mô tả một tương lai nơi các product team (đội sản phẩm) có thể làm việc một cách tự chủ, các product engineer hạnh phúc hơn, và các tính năng mới được giao nhanh chóng. Jesse chưa chắc chắn. Đó là một tương lai đẹp, nhưng dòng hộp đựng thực phẩm cần phải ra mắt ngay trong năm nay; họ không thể chờ một cuộc tái kiến trúc khổng lồ. Bạn đồng ý: bất kỳ giải pháp nào cũng phải để nhóm hộp đựng thực phẩm ra mắt với ít trở ngại nhất. Jesse đã được thuyết phục. Ông đồng ý bảo trợ và hỗ trợ công việc của bạn.

### Other Engineers (Những kỹ sư khác)

Bạn tìm kiếm những coauthor (đồng tác giả), một vài đồng nghiệp có thể mang đến những góc nhìn và kiến thức khác nhau cho công việc. Bạn cũng muốn xây dựng các đồng minh (ally) khắp tổ chức của mình và lôi kéo bất kỳ ai sẽ hoài nghi hoặc cản trở kế hoạch của bạn.

Bạn bắt đầu với Pierre, vị staff engineer đã đề xuất giải pháp chi tiết trước đây. Anh ấy vẫn còn cảm thấy hơi tổn thương sau khi dốc hết tâm huyết tạo ra một giải pháp kỹ lưỡng mà chỉ nhận lại sự thờ ơ hoàn toàn. Anh nói vài điều đầy thất vọng (và có phần cay nghiệt) về ban lãnh đạo công ty, và tỏ rõ rằng anh nghĩ công việc của bạn chỉ là phí thời gian. Bạn hỏi liệu có thể dùng kế hoạch trước đây của anh làm đầu vào (input) cho một phần công việc bạn đang làm hay không, ghi nhận công lao của anh cho bất kỳ phần nào của anh mà bạn dùng đến — dù bạn đã đặt kỳ vọng rõ ràng rằng bạn sẽ scope (xác định phạm vi) dự án của mình theo cách khác. Ý tưởng rằng công sức của anh được sử dụng khiến anh sẵn lòng giúp đỡ hơn một chút. Anh vẫn không tham gia nhóm của bạn, nhưng anh đồng ý cho phỏng vấn và review (rà soát) các kế hoạch của bạn sau này.

Bạn có nhiều hy vọng hơn khi mời Geneva tham gia cùng. Cô ấy đồng ý. Bạn ngạc nhiên khi cô cho biết nhóm làm việc (working group) trước đây của cô vẫn còn tồn tại, đại loại vậy: ba senior engineer gặp nhau và bàn về kiến trúc mỗi tuần. Họ đã suy nghĩ rất nhiều về vấn đề monolith, và bạn biết họ sẽ có thể nhìn ra những sắc thái tinh tế mà bạn không dễ thấy ngay. Bạn mời họ hợp lực, đề nghị họ cam kết hai ngày mỗi tuần trong ít nhất hai tháng. Một kỹ sư, Fran, đồng ý; hai người còn lại muốn tư vấn nhưng không thể cam kết một khối thời gian lớn. Bạn đồng ý sẽ quay lại buổi họp của working group sau mỗi vài tuần với các cập nhật.

Bạn kiểm tra tình hình (check in) với một số đồng minh tiềm năng khác:

- Vị team lead của dự án hộp đựng thực phẩm có xu hướng nhìn các vấn đề là dễ giải quyết hơn so với thực tế, đặc biệt là khi đụng tới phần việc giao cho team bảo trì monolith. "Sao họ không xây luôn các module độc lập (isolated module) ngay bên trong monolith?", cô hỏi. Nhưng nếu có một kế hoạch, cô sẵn sàng tham gia.
- Vị lead mảng database thì dè chừng rằng dự án của bạn sẽ trút những công việc bất ngờ lên team của anh. (Điều này có lý: đã có tiền lệ.) Bạn hứa sẽ giữ cho anh luôn nắm thông tin (keep him in the loop) và để anh review các kế hoạch ngay từ sớm.
- Vị staff engineer đã viết code so khớp tất (sock matching) ban đầu thì rất kỳ cựu và rất có sức ảnh hưởng. Nếu cô được thuyết phục, nhiều người khác cũng sẽ được thuyết phục theo. Cô có một vài ý tưởng và cũng muốn làm một reviewer sớm.

### Scope (Phạm vi)

Nhóm nòng cốt của bạn — bạn, Geneva và Fran — bàn về những gì bạn muốn làm và điều gì có thể thành công. Fran háo hức muốn tạo ra một technical vision (tầm nhìn kỹ thuật) cho việc toàn bộ kiến trúc của bạn sẽ tiến hóa ra sao, nhưng đó không phải là lựa chọn phù hợp cho tình huống của bạn: bạn không có scope of influence (phạm vi ảnh hưởng) lớn đến vậy, và sponsor của bạn cũng không. Hơn nữa, một dự án ở quy mô đó không thể kịp sẵn sàng cho đợt ra mắt hộp đựng thực phẩm.

Vậy còn một vision cho riêng kiến trúc monolith nòng cốt thì sao? Điều đó sẽ làm rõ tất cả các bạn đang hướng tới đâu, nhưng các team vẫn sẽ bất đồng về cách đi tới đó. Bạn quyết định mình cần một kế hoạch kiến trúc tổng thể (broad architectural plan) cho monolith và một strategy (chiến lược) về cách đạt tới đó, trong đó bao gồm một cách rõ ràng cả đợt ra mắt hộp đựng thực phẩm. Bạn sẽ nhắm tới việc mô tả khối lượng công việc của một năm và giữ ở mức tổng quát (high level). Bạn cam kết thi thoảng sẽ đưa ra những quyết định kỹ thuật ở mức chi tiết hơn, nhưng chỉ khi quyết định đó không có owner (người sở hữu/chịu trách nhiệm): bạn sẽ để hầu hết các chi tiết triển khai (implementation detail) lại cho các team sẽ trực tiếp làm việc đó. Và strategy của bạn phải mang tính chính thức (official): nó không thể chỉ là một bản kế hoạch; nó phải là kế hoạch được tổ chức lựa chọn, nếu không bạn sẽ không coi dự án là thành công.

Một khi tất cả các bạn đã cùng chung quan điểm, bạn viết ra điều mình sắp làm: "Tạo ra một technical strategy tổng quát kéo dài một năm nhằm tạo điều kiện cho đợt ra mắt hộp đựng thực phẩm trong khi tiến hóa kiến trúc monolith nòng cốt của chúng ta." Nó hơi mơ hồ một chút, nhưng đó là một khởi đầu!

Bạn bàn thêm về scope và các vấn đề, thu thập các đường link tới những nỗ lực trước đây và các ghi chú của working group, đồng thời giúp chính các bạn (và vốn từ vựng chung của các bạn) align với nhau. Tài liệu của bạn còn thô và không phải thứ bạn muốn chia sẻ ra ngoài nhóm nòng cốt, nhưng nó giữ các ý tưởng của bạn ở cùng một nơi và cho phép tất cả mọi người bổ sung thêm các suy nghĩ khi chúng nảy ra.

Một khi đã có một elevator pitch (bài giới thiệu ngắn gọn, súc tích — đủ ngắn để trình bày trong một chuyến thang máy) về điều bạn đang nhắm tới, bạn kiểm tra tình hình với Jesse, sponsor của bạn. Ông tán thành scope và loại tài liệu mà bạn đang tạo ra. Gợi ý của ông để biến kế hoạch của bạn thành chính thức là thêm cho nó một OKR (Objectives and Key Results — Mục tiêu và Kết quả Then chốt) cấp tổ chức, với tên bạn là directly responsible individual (DRI — cá nhân chịu trách nhiệm trực tiếp). Điều đó hơi đáng sợ một chút, nhưng nó chắc chắn sẽ mang lại sự công nhận chính thức mà bạn đang mong đợi. Ông đề nghị sẽ đảm bảo Jody và các director khác cảm thấy thoải mái với nó, và lo việc thêm OKR đó vào.

> _**Giải thích:** "elevator pitch" là bài thuyết trình ngắn đến mức bạn có thể trình bày trọn vẹn ý tưởng trong khoảng thời gian đi chung một chuyến thang máy với sếp hay nhà đầu tư (vài chục giây). Giống như khi bạn chỉ có một câu để rủ bạn bè đi ăn món gì đó hấp dẫn — phải gãy gọn và đủ "đắt" để người nghe gật đầu ngay._

Bạn tạo một kênh thảo luận (discussion channel) cho nỗ lực này, thông báo về nó ở các kênh khác có khả năng có những người quan tâm, và chia sẻ các ghi chú về scope của bạn cùng những prior art (thành quả/công trình đã có từ trước) mà bạn đang kế thừa. Bạn nhấn mạnh rằng bạn muốn trò chuyện với những người có ý kiến riêng, và vẫn đang chào đón các cộng tác viên (collaborator) có thể dành ít nhất hai ngày mỗi tuần cho việc này. Có rất nhiều người thuộc nhóm đầu — và không có ai thuộc nhóm sau. Bạn bắt đầu liệt kê những người cần trò chuyện và bắt tay vào viết strategy của mình.


## Viết Ra (THE WRITING)

Trước khi lao vào các giải pháp, bạn cần thật rõ ràng về việc bạn đang giải quyết những vấn đề nào. Scope (phạm vi) ban đầu của bạn — "Tạo ra một technical strategy (chiến lược kỹ thuật) cấp cao kéo dài một năm nhằm hỗ trợ việc ra mắt mảng food storage trong khi vẫn tiến hóa kiến trúc monolith lõi của chúng ta" — cần rõ ràng hơn, nhưng bạn cũng không muốn vội nhảy sang phần giải pháp (solutioning). Bạn cần chẩn đoán (diagnose) tình hình và mô tả chính xác chuyện gì đang diễn ra.

### Chẩn Đoán (Diagnosis)

Có rất nhiều sự thật mà bạn có thể cân nhắc:

- Có một nhu cầu sản phẩm cấp bách là phải hỗ trợ các hộp đựng thực phẩm (food storage container), và có những dấu hiệu cho thấy các dòng sản phẩm sẽ còn mở rộng thêm trong tương lai.
- Đội vận hành monolith đang bị "page" (gọi báo sự cố) quá nhiều: điều đó không bền vững và cần phải thay đổi.
- Thuật toán matching (ghép cặp) của bạn hơi chậm và lẽ ra có thể đạt hit rate (tỉ lệ ghép trúng) cao hơn.
- Các hệ thống của bạn hiện không xử lý được những đợt tăng vọt lưu lượng (spike in traffic).
- Người dùng không hài lòng với độ sẵn sàng (availability) của bạn.
- Hệ thống login đã cũ và có nhiều technical debt (nợ kỹ thuật).
- Việc triển khai (deploy) code mới chậm chạp và gây bực bội.
- Người dùng bên ngoài đang phụ thuộc vào những API mà bạn ước gì mình có thể thay đổi.
- Việc thêm sản phẩm mới để ghép cặp đòi hỏi những thay đổi logic lớn ở nhiều thành phần lõi (core component).
- Nhiều lập trình viên đơn giản là không thích làm việc trong monolith.

Và đó còn chưa phải toàn bộ danh sách! Bạn đặt mục tiêu chọn ra những sự thật quan trọng nhất và kể một câu chuyện đơn giản hơn nhiều. Nhóm của bạn dành chút thời gian để brainstorm (động não) về điều gì là quan trọng, điều gì đang không ổn, và điều gì vốn đã tốt rồi. Bạn hình dung phiên bản tương lai của chính mình nhìn vào cùng codebase đó nhưng với số lượng kỹ sư gấp đôi và thêm năm sản phẩm nữa. Nếu những sản phẩm đó cũng được triển khai dưới dạng các trường hợp ngoại lệ (edge case), thì việc lần mò trong business logic (logic nghiệp vụ) của từng tính năng sẽ trở nên kinh khủng, và việc thay đổi bất cứ thứ gì trong kịch bản đó sẽ phức tạp và đầy rủi ro. Builds (quá trình build) sẽ chậm hơn và deploy sẽ thất bại thường xuyên hơn. Càng nhiều người dùng nổi tiếng (celebrity user) thì càng nhiều sự cố ngừng dịch vụ (outage). Nếu bạn không hành động gì, đây chính là tương lai. Bạn nên hành động thì hơn!

Mặc dù sau buổi brainstorm bạn đã có rất nhiều ý tưởng, bạn không muốn cam kết quá sâu với chúng ngay lúc này. Thay vào đó, bạn đi trò chuyện với một vài thành viên trong các đội sản phẩm của bạn, cũng như với các leader (lãnh đạo) và những người thực hành (practitioner) bên kỹ thuật, với mục tiêu hiểu xem điều gì là quan trọng với họ. Bạn học được vài thông tin mới:

- Trong khi bạn từng phỏng đoán rằng các đợt tăng vọt lưu lượng từ những lượt quảng bá của người nổi tiếng (celebrity endorsement) có thể là nguyên nhân khiến availability giảm, thì hóa ra các outage do quá tải (overload) thực ra hiếm và ngắn: chỉ vài phút downtime (thời gian ngừng hoạt động) mỗi tháng. Dù chắc chắn bạn nên cải thiện ở điểm này, những outage đó không phải là tác nhân lớn nhất gây ra tình trạng availability kém của bạn.[^12] Hóa ra thiệt hại thực sự lại đến từ những lỗi code chẳng có gì đặc biệt, và từ thực tế là phải mất ba tiếng đồng hồ mới deploy được một bản vá. Những nỗ lực cải thiện độ tin cậy (reliability) trước đây đều xoay quanh việc thêm nhiều testing hơn vào đường ra mắt (release path) — nhưng điều này thực ra lại làm chậm thời gian deploy và kéo dài các outage.
- Nhiều đội kỹ thuật phàn nàn về việc làm trong monolith, nhưng thứ họ thực sự ghét là việc phát hành code. Một tỉ lệ rất lớn các thay đổi có hành vi ngoài dự kiến. Khó mà chắc chắn rằng thay đổi của bạn không làm hỏng việc của người khác, và việc đưa một bản vá ra ngoài mất nửa ngày. Các đội đang căng thẳng vì phải phản ứng với hết outage này đến outage khác.
- Hai hệ thống con (subsystem) billing (thanh toán) và personalization (cá nhân hóa) cho đến nay là những phần bị tranh giành nhiều nhất trong codebase. Hầu hết các thay đổi tính năng lớn đều kèm theo một thay đổi tương ứng ở một hoặc cả hai phần chức năng đó, và logic của chúng phức tạp đến mức rất dễ gây ra những tác dụng phụ (side effect) ngoài dự kiến ngay cả khi chỉ thực hiện những thay đổi đơn giản.

Bạn còn học được nhiều hơn nữa: mỗi người bạn trò chuyện đều có một chủ đề khác nhau muốn kể cho bạn nghe. Nhưng các cuộc phỏng vấn dần dựng nên một khuôn mẫu (pattern) và giúp bạn thấy được chuyện gì đang diễn ra. Bạn chọn ra tập con quan trọng nhất trong số các sự thật và kể một câu chuyện đơn giản hơn nhiều.

Đây là chẩn đoán của bạn:

> Mỗi thay đổi tính năng mới đều cần những thay đổi logic phức tạp trong một tập hợp các thành phần dùng chung (shared component). Việc sửa đổi các thành phần này chậm và khó khăn. Những tương tác ngoài dự kiến khiến các đội liên tục làm gián đoạn công việc của nhau và gây ra các outage kéo dài. Mỗi loại item (vật phẩm) cần ghép cặp mới sẽ làm tăng số điểm kết dính (point of coupling) bên trong các thành phần dùng chung này và khiến vấn đề tồi tệ thêm. Các hệ thống của chúng ta cần có khả năng xử lý được nhiều thành phần matching hơn và nhiều đội bổ sung chúng vào hơn mà không khiến quá trình phát triển bị đình trệ.

Việc chọn trọng tâm có thể là một trong những phần đau đớn nhất khi viết một chiến lược. Trong trường hợp này, các API chưa được đánh phiên bản (unversioned) vẫn là một vấn đề, đoạn code login khó chịu rồi cuối cùng cũng sẽ trở thành vấn đề, và việc cải thiện chức năng matching là một cơ hội thực sự mà bạn lại sẽ không theo đuổi ngay lúc này. Những vấn đề và cơ hội đó là có thật, nhưng bạn đang đưa ra một quyết định khó khăn và tạm gác chúng lại lúc này.

Với bản chẩn đoán này, bạn kiểm tra lại với sponsor (người bảo trợ/đỡ đầu) của mình, Jesse, và đảm bảo rằng anh ấy đồng ý rằng bạn đang tập trung vào đúng khu vực. Bạn cũng cho anh ấy xem danh sách các thách thức mà bạn không tập trung vào, để nói rõ rằng bạn có thấy chúng nhưng không nghĩ chúng nên được ưu tiên trước. Jesse đồng ý.

### Chính Sách Định Hướng (Guiding policy)

Giờ thì bạn đã có cảm nhận rõ ràng về chuyện đang diễn ra, bạn có thể quyết định nên làm gì với nó.

Đã có sẵn một guiding policy (chính sách định hướng) được đề xuất trên bàn: một số đồng nghiệp của bạn đang thúc đẩy việc phá vỡ hoàn toàn monolith. Họ nói rằng việc tái kiến trúc (rearchitecture) sẽ giúp dễ dàng thêm sản phẩm mới hơn, cũng như giảm số lần hỏng hóc ngoài ý muốn và giảm thời gian để build và deploy một bản vá code khi có gì đó hỏng. Nhưng các đội vẫn sẽ cần thực hiện những thay đổi rủi ro lên các thành phần dùng chung. Nó cũng đồng nghĩa với việc tất cả các đội sẽ bắt đầu tự vận hành dịch vụ (service) của riêng mình, đặt một số người trong số họ vào diện on call (trực sự cố) lần đầu tiên trong đời. Cuối cùng, một thay đổi như vậy cũng sẽ mất ít nhất ba năm, mà trong thời gian đó lại không có giải pháp nào để ship (xuất xưởng) sản phẩm. Vậy nên, dù "hãy chạy microservices thay thế" có thể là giải pháp hoàn hảo cho một công ty có những ràng buộc khác, nó lại không thừa nhận tình hình hiện tại.

Thay vào đó, bạn nhìn vào những chỗ mà một lượng công việc nhỏ có thể tạo ra tác động vượt trội. Một điểm đòn bẩy (point of leverage) rõ ràng là hai thành phần dùng chung then chốt nơi việc tích hợp đang làm chậm các đội: billing và personalization. Nếu hai thành phần đó dễ bổ sung vào, thay vì có logic hardcode (mã hóa cứng) cho từng sản phẩm, thì các đội khác có thể an toàn thêm vào những loại item có thể ghép cặp mới. Sẽ có ít outage hơn, giải phóng các đội để họ dành thời gian cho công việc tính năng và cải thiện hệ thống thêm nữa. Đó là một vòng lặp tích cực (virtuous cycle).

Đây là guiding policy của bạn:

> Các hệ thống billing và personalization nên dễ dàng và an toàn để tích hợp.

Bạn cũng viết ra vài ghi chú về những guiding policy mà bạn đã không chọn. Bạn mô tả lý do bạn đã cân nhắc microservices, và những lợi thế mà con đường đó sẽ mang lại, nhưng giải thích vì sao chúng sẽ không giải quyết được các vấn đề của bạn.

### Hành Động (Actions)

Bạn bắt tay vào phác thảo những hành động mà nhóm của bạn sẽ cần thực hiện để vượt qua các thách thức và triển khai guiding policy của mình.

Điều quan trọng là các hành động của bạn phải thực tế, nên bạn kiểm tra lại với đội billing và đội personalization cùng ban lãnh đạo, và xác nhận rằng họ đồng thuận với hướng đi của bạn. Đội billing vốn đã có sẵn một số công việc trong backlog (danh sách việc tồn đọng) xoay quanh việc cung cấp một "thực đơn" các chức năng billing mà các đội khác có thể chọn bằng cách thiết lập các tùy chọn cấu hình (configuration option). Còn nhóm personalization thì từng nghịch thử ý tưởng về một kiến trúc plug-in (cắm thêm) với phần chức năng lõi ổn định và logic được tách biệt cho từng loại item có thể ghép cặp. Các đội thêm item mới chỉ phải sửa đổi thành phần plug-in của riêng mình. Cả hai thay đổi này đều sẽ giúp các thành phần dùng chung trở nên module hóa (modular) hơn và cho phép truy cập tự phục vụ (self-service) vào chúng, và các đội sẽ vui mừng vì có một lý do để dành thời gian cho chúng.

Tuy nhiên, có một vấn đề về khởi động (bootstrapping): đây là những thay đổi lớn và rủi ro. Việc refactor (tái cấu trúc) các thành phần lõi này nhiều khả năng sẽ gây ra nhiều outage, nên các đội đã không ưu tiên cho công việc này. Bạn đề xuất bổ sung khả năng phát hành các thay đổi đứng sau feature flag (cờ tính năng), để một bước thụt lùi (regression) có thể được khắc phục bằng một cú gạt công tắc nhanh chóng, thay vì lại phải deploy lần nữa. Việc deploy an toàn hơn sẽ giảm chi phí và rủi ro của công việc.

Công việc tách biệt (isolation) sẽ không xong trong một sớm một chiều, và đội food storage trong thời gian đó sẽ cần tích hợp với cả hai thành phần này. Đội personalization và đội billing sẵn lòng xem food storage như một khách hàng thí điểm (pilot customer) và tối ưu để giúp họ thành công, bao gồm cả việc viết phiên bản đầu tiên của các tích hợp ngay trong hệ thống hiện có của họ và sau đó di trú (migrate) chúng sang mô hình self-service khi mô hình đó sẵn sàng. Nhưng với nhân sự hiện tại, các đội đó không thể đảm đương cùng lúc cả công việc isolation lẫn công việc tích hợp. Jesse đồng ý nhường lại một phần headcount (số lượng nhân sự được duyệt) vốn đã được phân bổ cho dự án food storage và cho phép cả hai đội đó mở rộng.

Đây là các hành động của bạn:

- Bổ sung một hệ thống feature flagging cho phép triển khai theo từng giai đoạn (staged rollout) và rollback (quay lui) nhanh.
- Thêm hai kỹ sư vào đội payment (thanh toán) và một kỹ sư vào đội personalization.
- Sửa đổi các hệ thống con billing và personalization để cho phép việc thêm các item có thể ghép cặp mới một cách dễ dàng, an toàn và tự phục vụ.
- Để đội billing và đội personalization tích hợp (onboard) sản phẩm food storage vào hệ thống của họ, sau đó di trú chúng thành khách hàng thí điểm của cách tiếp cận self-service mới.

Các hành động này ở cấp cao và các đội liên quan có quyền tự chủ (autonomy) để thiết kế giải pháp và đưa ra nhiều quyết định. Nhưng cách tiếp cận này trao cho họ một hướng đi và vài bước đi tiếp theo cụ thể. Có rất, rất nhiều đề xuất hành động khác: mỗi người bạn trò chuyện đều có một danh sách dài dằng dặc những việc mà họ nghĩ nên làm để khiến monolith khỏe mạnh hơn. Nhưng guiding policy của bạn cho phép bạn tập trung nỗ lực và giữ cho danh sách của mình ngắn gọn.

Bạn đề cử Fran làm tác giả chính để viết ra kế hoạch, với bạn và Geneva đóng góp nhiều chỉnh sửa được đề xuất. Tài liệu này trung thực về các trade-off (đánh đổi) trong kế hoạch của bạn cũng như về những phương án thay thế (alternative) mà bạn đã cân nhắc và lý do bạn không chọn chúng.

Sau khi bạn đã đạt được sự đồng thuận (align) với sponsor của mình (anh ấy gợi ý vài chỉnh sửa câu chữ nhưng nhìn chung rất hào hứng), bạn đem kế hoạch ra "chạy thử trên đường" (road test) bằng cách chia sẻ bản nháp đầu tiên với một vài đồng minh (ally) của mình. Một số người để lại bình luận. Bạn phỏng vấn trực tiếp những người khác và làm bật ra một số mối lo ngại.

Câu chuyện của bạn trở nên chặt chẽ hơn một chút sau mỗi lần bạn kể nó. Bạn chia sẻ tài liệu với các nhóm ngày càng rộng hơn và bắt đầu trình bày về nó tại một số cuộc họp.

## Ra Mắt (THE LAUNCH)

Hãy thành thật: kế hoạch của bạn không được tất cả mọi người yêu thích. Một số đồng nghiệp của bạn thấy nó nhạt nhẽo (và, có lẽ, hơi tức giận): tài liệu của bạn chẳng "có tầm nhìn" (visionary) hơn bất kỳ ý tưởng nào của họ; nó hơi nhàm chán! Một số người khăng khăng rằng vấn đề này chẳng cần đến một chiến lược; bạn chỉ cần "cứ quyết định" phải làm gì là được, và con đường này là quyết định hiển nhiên.

Những phe lớn tiếng khác lại không đồng ý rằng con đường của bạn là hiển nhiên: họ cho rằng nó đơn giản là sai. Một nhóm vẫn đang tranh luận đòi chuyển mọi thứ sang microservices. Một nhóm khác muốn tập trung nhiều hơn vào việc xử lý các đợt tăng vọt tải (load spike). Và mặc dù đội hộp đựng thực phẩm có thể xây dựng một phần chức năng của họ dưới dạng microservice, họ vẫn sẽ phải phát triển rất nhiều bên trong monolith — một số người trong họ không vui về điều đó. Tuy nhiên, vì bạn đã dành thời gian ghi lại những bất lợi đã biết và các phương án thay thế mà bạn đã cân nhắc, nên chẳng có điều nào trong số này là tin mới cả. Những lời càu nhàu không làm thay đổi kế hoạch.

May thay, những tiếng nói tích cực lại to hơn. Hầu hết mọi người được tiếp thêm năng lượng nhờ có một hướng đi duy nhất, chính thức, và đã được nhất trí. Bạn nhận được sự ủng hộ (buy-in) đặc biệt mạnh mẽ từ những đồng minh đã đồng hành trong hành trình ngay từ đầu. OKR cấp toàn bộ phận kỹ thuật của bạn đã nâng cao mức độ hiện diện (visibility) của bạn, và sponsor cùng các đồng cấp của anh ấy đều align với công việc này và sẵn lòng bố trí nhân sự cho nó. Kế hoạch của bạn sẽ gánh bớt tải cho đội bảo trì monolith mà không cần một cam kết quá lớn từ họ, nên Jody bất ngờ đề nghị giúp đỡ một phần: họ sẽ cung cấp hệ thống feature flag.

Bạn ở lại với dự án trong suốt năm tiếp theo, trực tiếp làm việc trên dự án module hóa billing và đóng vai trò cố vấn (adviser) cho công việc personalization. Ngay sau khi đội food storage ăn mừng một đợt ra mắt thành công, đội sản phẩm công bố một nỗ lực mới nhằm ghép cặp các mảnh board game (trò chơi cờ bàn) bị thiếu. Công việc của bạn đồng nghĩa với việc đội board game sẽ có thể sử dụng chức năng đã được tách biệt mới và cứ thế bắt đầu xây dựng. Với các hệ thống ổn định, đội bảo trì monolith không còn liên tục phải "chữa cháy" nữa: họ đã bắt đầu làm việc để cải thiện trải nghiệm lập trình viên (developer experience) và khiến các hệ thống có khả năng chống chịu (resilient) tốt hơn trước các đợt tăng vọt tải.

Bằng cách tập trung các nỗ lực của mình, bạn đã loại bỏ một trở ngại cho sự tăng trưởng, và một rào cản đang làm chậm tất cả mọi người. Và bạn đã sẵn sàng cho một dự án khác.

## Tóm Tắt Lại (To Recap)

- Một technical vision (tầm nhìn kỹ thuật) mô tả một trạng thái tương lai. Một technical strategy mô tả một kế hoạch hành động.
- Một tài liệu như thế này thường là sản phẩm của cả nhóm. Mặc dù nhóm cốt lõi tạo ra nó thường nhỏ, bạn cũng sẽ muốn có thông tin, ý kiến và thiện chí chung từ một nhóm rộng hơn.
- Hãy có sẵn một kế hoạch ngay từ đầu về cách biến tài liệu thành hiện thực. Điều đó thường có nghĩa là có một cấp điều hành (executive) làm sponsor.
- Hãy thật chủ đích trong việc thống nhất về loại tài liệu và scope của công việc.
- Việc viết tài liệu sẽ bao gồm nhiều vòng lặp trò chuyện với người khác, tinh chỉnh ý tưởng, đưa ra quyết định, viết, và tái align. Nó sẽ tốn thời gian.
- Vision hay strategy của bạn chỉ tốt ngang với câu chuyện mà bạn có thể kể về nó.

[^12]: Nếu việc từ chối bớt một phần lưu lượng từ người nổi tiếng (celebrity traffic) bị coi là PR xấu hoặc là một cơ hội bị bỏ lỡ, thì có lẽ bạn vẫn sẽ ưu tiên xử lý nó. Ngữ cảnh là tất cả.


