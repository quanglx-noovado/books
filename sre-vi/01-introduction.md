# Phần I — Introduction (Giới thiệu)

Phần này cung cấp một số hướng dẫn ở mức tổng quan về SRE là gì và vì sao nó khác với những thông lệ thường thấy hơn trong ngành IT. Ben Treynor Sloss — phó chủ tịch cấp cao phụ trách technical operations (vận hành kỹ thuật) tại Google, đồng thời là người khởi xướng thuật ngữ "Site Reliability Engineering" — trình bày góc nhìn của ông về SRE nghĩa là gì, hoạt động ra sao, và so với những cách làm khác trong ngành như thế nào, ở Chương 1. Chúng tôi cung cấp một hướng dẫn về môi trường production (môi trường vận hành thực tế) tại Google ở Chương 2 nhằm giúp bạn làm quen với vô số thuật ngữ và hệ thống mới mà bạn sắp gặp trong phần còn lại của cuốn sách.

---

# Chương 1 · Introduction (Giới thiệu)

> Bản dịch tiếng Việt sách **"Site Reliability Engineering"** (Google, O'Reilly 2016). Dịch **đầy đủ, không lược bỏ** (đã qua bước verify đối chiếu); giữ nguyên thuật ngữ kỹ thuật/SRE tiếng Anh (SRE, SLO, toil, on-call…), kèm giải thích _in nghiêng_ ở chỗ cần ngữ cảnh. Dùng cho mục đích học cá nhân.



_Viết bởi Benjamin Treynor Sloss¹_
_Biên tập bởi Betsy Beyer_

_Hy vọng không phải là một chiến lược._
_—Câu nói truyền thống của SRE_

Có một sự thật được mọi người công nhận rằng các hệ thống không tự vận hành chính nó. Vậy thì, một hệ thống — đặc biệt là một hệ thống tính toán phức tạp hoạt động ở quy mô lớn — nên được vận hành như thế nào?

## Cách tiếp cận của Sysadmin đối với Quản lý Dịch vụ (The Sysadmin Approach to Service Management)

Trong lịch sử, các công ty đã thuê các systems administrator (quản trị viên hệ thống) để vận hành những hệ thống tính toán phức tạp.

Cách tiếp cận theo kiểu systems administrator, hay sysadmin, bao gồm việc lắp ghép các thành phần phần mềm có sẵn và triển khai chúng để phối hợp với nhau nhằm tạo ra một dịch vụ. Sau đó, các sysadmin được giao nhiệm vụ vận hành dịch vụ và phản ứng với các sự kiện cũng như cập nhật khi chúng xảy ra. Khi hệ thống tăng độ phức tạp và lưu lượng truy cập, kéo theo sự gia tăng tương ứng về số lượng sự kiện và cập nhật, đội ngũ sysadmin cũng phình to ra để gánh thêm khối lượng công việc bổ sung. Vì vai trò sysadmin đòi hỏi một bộ kỹ năng khác biệt rõ rệt so với những kỹ năng cần có ở các developer (lập trình viên) của sản phẩm, nên developer và sysadmin được chia thành hai đội riêng biệt: "development" (phát triển) và "operations" hay "ops" (vận hành).

Mô hình quản lý dịch vụ kiểu sysadmin có một vài ưu điểm. Đối với các công ty đang cân nhắc cách vận hành và bố trí nhân sự cho một dịch vụ, cách tiếp cận này tương đối dễ triển khai: vì là một mô hình (paradigm) quen thuộc trong ngành, có rất nhiều ví dụ để học hỏi và làm theo. Một nguồn nhân lực tài năng phù hợp đã có sẵn rộng rãi. Hàng loạt công cụ, thành phần phần mềm (có sẵn trên thị trường hoặc tự xây dựng) và các công ty tích hợp đều sẵn sàng hỗ trợ vận hành những hệ thống được lắp ghép đó, nên một đội sysadmin mới vào nghề không phải phát minh lại bánh xe và thiết kế hệ thống từ con số không.

Cách tiếp cận sysadmin và sự phân chia development/ops đi kèm với nó có một số nhược điểm và cạm bẫy. Chúng được chia thành hai nhóm chính: chi phí trực tiếp và chi phí gián tiếp.

Chi phí trực tiếp thì không hề tinh vi hay mơ hồ. Việc vận hành một dịch vụ với một đội ngũ phụ thuộc vào can thiệp thủ công cho cả việc quản lý thay đổi (change management) lẫn xử lý sự kiện sẽ trở nên tốn kém khi dịch vụ và/hoặc lưu lượng truy cập đến dịch vụ tăng lên, bởi vì quy mô của đội ngũ tất yếu phải tăng theo tải (load) mà hệ thống tạo ra.

Chi phí gián tiếp của sự phân chia development/ops có thể tinh vi hơn, nhưng thường lại tốn kém cho tổ chức hơn so với chi phí trực tiếp. Những chi phí này phát sinh từ thực tế rằng hai đội ngũ khá khác nhau về nền tảng, bộ kỹ năng và động lực (incentive). Họ dùng những từ vựng khác nhau để mô tả tình huống; họ mang những giả định khác nhau về cả rủi ro lẫn các khả năng cho giải pháp kỹ thuật; họ có những giả định khác nhau về mức độ ổn định mục tiêu của sản phẩm. Sự chia rẽ giữa hai nhóm có thể dễ dàng trở thành chia rẽ không chỉ về động lực, mà còn về giao tiếp, mục tiêu, và cuối cùng là sự tin tưởng và tôn trọng. Kết cục này là một dạng "bệnh lý" (pathology).

> _**Giải thích:** Hãy hình dung như một gia đình mà bố mẹ (dev) liên tục muốn đập đi xây lại căn nhà cho đẹp hơn, còn ông bà (ops) thì chỉ muốn "đừng động vào gì cả, nhà đang yên ổn". Lúc đầu chỉ là khác quan điểm, nhưng lâu dần hai bên không thèm nói chuyện, mỗi bên giữ một "ngôn ngữ" riêng và mất luôn lòng tin vào nhau — đó là lúc tổ chức bị "bệnh"._

Vì vậy, các đội operations truyền thống và những người đồng cấp của họ bên phía product development thường rơi vào xung đột, mà rõ ràng nhất là xung đột về việc phần mềm có thể được phát hành (release) ra production nhanh đến mức nào. Về bản chất, các đội development muốn ra mắt tính năng mới và thấy chúng được người dùng đón nhận. Về bản chất, các đội ops muốn đảm bảo dịch vụ không bị hỏng trong lúc họ đang cầm máy nhắn tin (pager — tức đang trực sự cố). Vì hầu hết các outage (sự cố ngừng hoạt động) đều do một dạng thay đổi nào đó gây ra — một cấu hình mới, một lần ra mắt tính năng mới, hoặc một loại lưu lượng người dùng mới — nên mục tiêu của hai đội về cơ bản là mâu thuẫn với nhau.

Cả hai nhóm đều hiểu rằng sẽ không thể chấp nhận được nếu phát biểu lợi ích của mình theo cách trắng trợn nhất có thể ("Chúng tôi muốn ra mắt bất cứ thứ gì, bất cứ lúc nào, không bị cản trở" so với "Chúng tôi không bao giờ muốn thay đổi bất cứ thứ gì trong hệ thống một khi nó đã chạy được"). Và vì từ vựng cùng các giả định về rủi ro của họ khác nhau, cả hai nhóm thường viện đến một hình thức quen thuộc của "chiến tranh chiến hào" (trench warfare) để thúc đẩy lợi ích của mình. Đội ops cố gắng bảo vệ hệ thống đang chạy khỏi rủi ro của sự thay đổi bằng cách dựng lên các cổng kiểm soát ra mắt và thay đổi (launch and change gates). Ví dụ, các buổi launch review (rà soát trước khi ra mắt) có thể chứa một mục kiểm tra rõ ràng cho mọi vấn đề từng gây ra outage trong quá khứ — đó có thể là một danh sách dài tùy ý, với không phải mọi mục đều mang lại giá trị như nhau. Đội dev nhanh chóng học được cách phản ứng. Họ có ít "lần ra mắt" (launch) hơn và nhiều "lần lật cờ" (flag flip), "cập nhật tăng dần" (incremental update), hoặc "cherry-pick" hơn. Họ áp dụng các chiến thuật như sharding (chia nhỏ) sản phẩm sao cho ít tính năng phải chịu sự rà soát của launch review hơn.

> _**Giải thích:** "Chiến tranh chiến hào" ý nói hai bên cố thủ, không bên nào chịu nhường. Thay vì cãi nhau thẳng, đội dev "lách luật": đáng lẽ ra mắt một tính năng lớn (phải qua rà soát ngặt nghèo) thì họ chia nhỏ thành nhiều thay đổi tí hon, hoặc giấu tính năng sau một "công tắc" (flag) để khỏi bị soi. Đây là cuộc rượt đuổi vô bổ giữa hai bên._

## Cách tiếp cận của Google đối với Quản lý Dịch vụ: Site Reliability Engineering (Google's Approach to Service Management: Site Reliability Engineering)

Xung đột không phải là một phần tất yếu của việc cung cấp một dịch vụ phần mềm. Google đã chọn vận hành các hệ thống của mình theo một cách tiếp cận khác: các đội Site Reliability Engineering của chúng tôi tập trung vào việc tuyển dụng các software engineer (kỹ sư phần mềm) để vận hành các sản phẩm của chúng tôi và để tạo ra những hệ thống nhằm hoàn thành những công việc mà lẽ ra sẽ do các sysadmin thực hiện, thường là thủ công.

Vậy chính xác thì Site Reliability Engineering là gì, theo cách nó đã được định nghĩa tại Google? Lời giải thích của tôi rất đơn giản: SRE là những gì xảy ra khi bạn yêu cầu một software engineer thiết kế một đội operations. Khi tôi gia nhập Google vào năm 2003 và được giao nhiệm vụ vận hành một "Production Team" (đội vận hành production) gồm bảy kỹ sư, toàn bộ cuộc đời tôi cho đến thời điểm đó đều là software engineering. Vì vậy, tôi đã thiết kế và quản lý nhóm theo cách mà tôi sẽ muốn nó vận hành nếu bản thân tôi làm việc với tư cách một SRE. Nhóm đó từ đó đã trưởng thành để trở thành đội SRE của Google ngày nay, vẫn trung thành với nguồn gốc của nó như được hình dung bởi một người làm software engineer suốt đời.

Một viên gạch nền tảng chính trong cách tiếp cận quản lý dịch vụ của Google là thành phần cấu tạo của mỗi đội SRE. Xét tổng thể, SRE có thể được chia thành hai nhóm chính. 50–60% là Google Software Engineer, hay nói chính xác hơn, là những người được tuyển dụng thông qua quy trình tiêu chuẩn dành cho Google Software Engineer. 40–50% còn lại là những ứng viên rất sát với tiêu chuẩn của Google Software Engineering (tức là đạt 85–99% bộ kỹ năng yêu cầu), và ngoài ra còn sở hữu một tập hợp các kỹ năng kỹ thuật hữu ích cho SRE nhưng hiếm thấy ở phần lớn software engineer. Cho đến nay, chuyên môn về system internals của UNIX (cơ chế hoạt động bên trong của UNIX) và mạng (Layer 1 đến Layer 3) là hai loại kỹ năng kỹ thuật thay thế phổ biến nhất mà chúng tôi tìm kiếm.

Điểm chung của tất cả các SRE là niềm tin vào và năng khiếu phát triển các hệ thống phần mềm để giải quyết những vấn đề phức tạp. Trong nội bộ SRE, chúng tôi theo dõi sát sao sự tiến triển trong sự nghiệp của cả hai nhóm, và cho đến nay vẫn chưa tìm thấy sự khác biệt thực tế nào về hiệu suất giữa các kỹ sư từ hai lộ trình. Trên thực tế, nền tảng có phần đa dạng của đội SRE thường tạo ra những hệ thống thông minh, chất lượng cao mà rõ ràng là sản phẩm của sự tổng hợp nhiều bộ kỹ năng khác nhau.

Kết quả của cách tiếp cận tuyển dụng cho SRE của chúng tôi là cuối cùng chúng tôi có được một đội ngũ gồm những người (a) sẽ nhanh chóng chán ngán việc thực hiện các tác vụ bằng tay, và (b) có bộ kỹ năng cần thiết để viết phần mềm thay thế cho công việc thủ công trước đây của họ, ngay cả khi giải pháp phức tạp. Các SRE cũng có chung nền tảng học thuật và trí tuệ với phần còn lại của tổ chức development. Do đó, về cơ bản SRE đang làm công việc mà trong lịch sử vẫn do một đội operations đảm nhiệm, nhưng bằng các kỹ sư có chuyên môn phần mềm, và đặt cược vào thực tế rằng những kỹ sư này vốn dĩ vừa có thiên hướng, vừa có khả năng thiết kế và triển khai automation (tự động hóa) bằng phần mềm để thay thế sức lao động của con người.

Theo thiết kế, điều cốt yếu là các đội SRE phải tập trung vào engineering (công việc kỹ thuật/xây dựng). Nếu không có hoạt động engineering liên tục, khối lượng công việc operations sẽ tăng lên và các đội sẽ cần thêm người chỉ để theo kịp khối lượng công việc đó. Cuối cùng, một nhóm thiên về ops theo kiểu truyền thống sẽ mở rộng quy mô tuyến tính (scale linearly) theo kích thước dịch vụ: nếu các sản phẩm được dịch vụ hỗ trợ thành công, thì khối lượng công việc vận hành sẽ tăng theo lưu lượng truy cập. Điều đó có nghĩa là phải tuyển thêm người để làm đi làm lại cùng những tác vụ giống nhau.

Để tránh số phận này, đội ngũ được giao nhiệm vụ quản lý một dịch vụ cần phải biết viết code, nếu không họ sẽ chết chìm. Do đó, Google đặt ra giới hạn trần 50% cho tổng khối lượng công việc "ops" của tất cả các SRE — gồm ticket (phiếu yêu cầu/sự cố), on-call (trực sự cố), các tác vụ thủ công, v.v. Giới hạn trần này đảm bảo rằng đội SRE có đủ thời gian trong lịch trình để làm cho dịch vụ ổn định và dễ vận hành. Đây là một giới hạn trên; theo thời gian, nếu để tự nhiên, đội SRE rốt cuộc sẽ chỉ còn rất ít công việc vận hành và gần như hoàn toàn tham gia vào các tác vụ development, bởi vì dịch vụ về cơ bản tự vận hành và tự sửa chữa: chúng tôi muốn những hệ thống tự động (automatic), chứ không chỉ là được tự động hóa (automated). Trên thực tế, quy mô và các tính năng mới luôn khiến các SRE phải luôn cảnh giác, bận rộn.

> _**Giải thích:** Khác biệt giữa "automated" và "automatic": "automated" là bạn viết một script để khi có sự cố thì bấm nút chạy nó (vẫn cần con người ra quyết định và bấm nút); "automatic" là hệ thống tự phát hiện sự cố và tự sửa, con người không cần can thiệp gì cả. SRE hướng tới mức "automatic"._

Quy tắc kinh nghiệm (rule of thumb) của Google là một đội SRE phải dành 50% thời gian còn lại để thực sự làm công việc development. Vậy chúng tôi thực thi ngưỡng đó như thế nào? Trước hết, chúng tôi phải đo lường thời gian của SRE được sử dụng ra sao. Với phép đo đó trong tay, chúng tôi đảm bảo rằng các đội nào liên tục dành dưới 50% thời gian cho công việc development sẽ phải thay đổi cách làm việc. Thường thì điều này có nghĩa là chuyển một phần gánh nặng operations trở lại cho đội development, hoặc bổ sung nhân sự cho đội mà không giao cho đội đó thêm trách nhiệm vận hành nào. Việc chủ động duy trì sự cân bằng giữa công việc ops và development cho phép chúng tôi đảm bảo rằng các SRE có đủ băng thông (bandwidth) để tham gia vào hoạt động engineering sáng tạo, tự chủ, trong khi vẫn giữ được sự khôn ngoan đúc kết từ khía cạnh vận hành của việc chạy một dịch vụ.

Chúng tôi nhận thấy rằng cách tiếp cận của Google SRE đối với việc vận hành các hệ thống quy mô lớn có nhiều ưu điểm. Vì các SRE trực tiếp sửa đổi code trong nỗ lực làm cho các hệ thống của Google tự vận hành, nên các đội SRE được đặc trưng bởi cả tốc độ đổi mới nhanh chóng lẫn mức độ chấp nhận thay đổi cao. Những đội như vậy tương đối rẻ — việc hỗ trợ cùng một dịch vụ bằng một đội thiên về ops sẽ đòi hỏi số lượng người lớn hơn đáng kể. Thay vào đó, số lượng SRE cần thiết để vận hành, bảo trì và cải thiện một hệ thống mở rộng quy mô dưới mức tuyến tính (sublinearly) theo kích thước của hệ thống. Cuối cùng, SRE không chỉ né tránh được sự rối loạn chức năng (dysfunctionality) của việc phân chia dev/ops, mà cấu trúc này còn cải thiện các đội product development của chúng tôi: việc luân chuyển dễ dàng giữa các đội product development và SRE giúp đào tạo chéo (cross-train) cho toàn bộ nhóm, và cải thiện kỹ năng của các developer mà lẽ ra có thể gặp khó khăn trong việc học cách xây dựng một hệ thống phân tán hàng triệu lõi (million-core distributed system).

Bất chấp những lợi ích ròng này, mô hình SRE cũng có những thách thức riêng biệt của nó. Một thách thức liên tục mà Google phải đối mặt là việc tuyển dụng SRE: SRE không chỉ cạnh tranh cùng nguồn ứng viên với đường ống tuyển dụng (hiring pipeline) của product development, mà việc chúng tôi đặt ra tiêu chuẩn tuyển dụng cao đến vậy về cả kỹ năng coding lẫn kỹ năng system engineering còn đồng nghĩa với việc nguồn ứng viên của chúng tôi tất yếu bị thu hẹp. Vì lĩnh vực của chúng tôi còn tương đối mới và độc đáo, nên không có nhiều thông tin trong ngành về cách xây dựng và quản lý một đội SRE (mặc dù hy vọng cuốn sách này sẽ tạo được những bước tiến theo hướng đó!). Và một khi đội SRE đã được thiết lập, những cách tiếp cận có phần không chính thống của họ đối với việc quản lý dịch vụ đòi hỏi sự hỗ trợ mạnh mẽ từ ban quản lý. Ví dụ, quyết định dừng các đợt release cho phần còn lại của quý một khi error budget (ngân sách lỗi) đã cạn kiệt có thể sẽ không được một đội product development chấp nhận trừ khi điều đó được ban quản lý của họ ra lệnh.

> _**Giải thích:** error budget là một khái niệm cốt lõi của SRE: nếu mục tiêu là dịch vụ "đúng" 99,9% thời gian, thì 0,1% còn lại chính là "ngân sách lỗi" được phép tiêu trong một khoảng thời gian (ví dụ một quý). Mỗi lần ra mắt gây sự cố là tiêu một phần ngân sách này. Khi tiêu hết ngân sách, các đợt ra mắt mới bị dừng lại cho đến hết quý — biến độ tin cậy thành một con số khách quan thay vì những cuộc tranh cãi cảm tính giữa dev và ops._

### DevOps hay SRE?

Thuật ngữ "DevOps" xuất hiện trong ngành vào cuối năm 2008 và tính đến thời điểm viết cuốn sách này (đầu năm 2016) vẫn đang trong trạng thái biến động. Các nguyên tắc cốt lõi của nó — sự tham gia của chức năng IT vào từng giai đoạn thiết kế và phát triển của một hệ thống, sự phụ thuộc nhiều vào automation thay vì sức người, việc áp dụng các thực hành và công cụ kỹ thuật vào các tác vụ operations — đều nhất quán với nhiều nguyên tắc và thực hành của SRE. Người ta có thể xem DevOps như một sự khái quát hóa (generalization) của một vài nguyên tắc cốt lõi của SRE sang một phạm vi rộng hơn các tổ chức, cấu trúc quản lý và nhân sự. Một cách tương đương, người ta cũng có thể xem SRE như một sự hiện thực hóa (implementation) cụ thể của DevOps với một số phần mở rộng đặc thù riêng.

---

¹ Phó Chủ tịch, Google Engineering, người sáng lập Google SRE.



## Các nguyên lý cốt lõi của SRE (Tenets of SRE)

Mặc dù những sắc thái về quy trình làm việc (workflow), thứ tự ưu tiên và các hoạt động hằng ngày khác nhau giữa các SRE team, nhưng tất cả đều cùng chia sẻ một tập hợp những trách nhiệm cơ bản đối với (các) service mà họ hỗ trợ, và đều tuân theo cùng một bộ nguyên lý cốt lõi. Nhìn chung, một SRE team chịu trách nhiệm về availability (khả năng sẵn sàng phục vụ), latency (độ trễ), performance (hiệu năng), efficiency (hiệu suất sử dụng tài nguyên), change management (quản lý thay đổi), monitoring (giám sát), emergency response (ứng phó sự cố khẩn cấp) và capacity planning (lập kế hoạch năng lực) cho (các) service của mình. Chúng tôi đã hệ thống hóa thành các quy tắc tương tác (rules of engagement) và những nguyên tắc về cách SRE team tương tác với môi trường của mình — không chỉ với production environment, mà còn với các product development team (đội phát triển sản phẩm), các testing team (đội kiểm thử), người dùng, v.v. Những quy tắc và thông lệ làm việc đó giúp chúng tôi duy trì sự tập trung vào công việc kỹ thuật (engineering work), thay vì công việc vận hành (operations work).

Phần tiếp theo sẽ thảo luận về từng nguyên lý cốt lõi của Google SRE.

### Đảm bảo tập trung bền vững vào công việc kỹ thuật (Ensuring a Durable Focus on Engineering)

Như đã thảo luận, Google giới hạn công việc vận hành (operational work) của các SRE ở mức tối đa 50% thời gian của họ. Thời gian còn lại nên được dành để sử dụng các kỹ năng lập trình của họ vào công việc dự án (project work). Trên thực tế, điều này được thực hiện bằng cách monitoring khối lượng công việc vận hành mà các SRE đang làm, và chuyển hướng phần công việc vận hành dư thừa sang các product development team: bàn giao lại các bug và ticket cho các quản lý phát triển (development manager), [tái] hòa nhập các lập trình viên vào lịch trực on-call (on-call pager rotation), v.v. Việc chuyển hướng này kết thúc khi tải vận hành (operational load) giảm trở lại mức 50% hoặc thấp hơn. Cách làm này cũng tạo ra một cơ chế phản hồi (feedback mechanism) hiệu quả, định hướng các lập trình viên xây dựng những hệ thống không cần đến sự can thiệp thủ công.

> _**Giải thích:** Hãy hình dung cơ chế này như một "van an toàn" (safety valve). Khi nồi áp suất (đội SRE) bị quá tải bởi công việc vận hành, áp lực dư thừa sẽ được xả ngược về phía những người tạo ra nó (đội phát triển). Vì lập trình viên không muốn bị kéo vào trực on-call và sửa lỗi, họ có động lực rất tự nhiên để viết phần mềm ít hỏng hơn và tự phục hồi tốt hơn ngay từ đầu._

Cách tiếp cận này hoạt động tốt khi cả tổ chức — cả SRE lẫn đội phát triển — đều hiểu vì sao cơ chế van an toàn này tồn tại, và đều ủng hộ mục tiêu là không xảy ra sự kiện "tràn" (overflow event) nào, bởi vì bản thân sản phẩm không tạo ra đủ tải vận hành để cần đến nó.

Khi tập trung vào công việc vận hành, trung bình mỗi SRE chỉ nên nhận tối đa hai sự kiện (event) trong mỗi ca trực on-call kéo dài 8–12 giờ. Mức khối lượng mục tiêu này cho phép kỹ sư on-call có đủ thời gian để xử lý sự kiện một cách chính xác và nhanh chóng, dọn dẹp và khôi phục service về trạng thái bình thường, rồi sau đó tiến hành một bản postmortem (báo cáo phân tích sau sự cố). Nếu thường xuyên có hơn hai sự kiện xảy ra trong mỗi ca on-call, thì các vấn đề sẽ không thể được điều tra một cách thấu đáo, và các kỹ sư sẽ bị quá tải đến mức không thể học hỏi được gì từ những sự kiện này. Tình trạng "mệt mỏi vì còi báo" (pager fatigue) cũng sẽ không khá hơn khi quy mô tăng lên. Ngược lại, nếu các SRE on-call liên tục nhận ít hơn một sự kiện mỗi ca, thì việc giữ họ ở vị trí trực là một sự lãng phí thời gian của họ.

Postmortem nên được viết cho tất cả các incident (sự cố) đáng kể, bất kể chúng có kích hoạt còi báo (page) hay không; những postmortem không kích hoạt còi báo thậm chí còn có giá trị hơn, bởi chúng nhiều khả năng chỉ ra những lỗ hổng rõ ràng trong monitoring. Cuộc điều tra này nên xác định một cách chi tiết những gì đã xảy ra, tìm ra tất cả các nguyên nhân gốc rễ (root cause) của sự kiện, và giao các hành động (action) để khắc phục vấn đề hoặc cải thiện cách xử lý nó trong lần sau. Google vận hành theo một văn hóa postmortem không quy trách nhiệm cá nhân (blame-free postmortem culture), với mục tiêu là phơi bày các lỗi và áp dụng kỹ thuật để sửa những lỗi này, thay vì né tránh hay giảm nhẹ chúng.

> _**Giải thích:** "Blame-free" (không đổ lỗi) nghĩa là khi mổ xẻ một sự cố, ta hỏi "hệ thống và quy trình nào đã cho phép sai lầm này xảy ra?" thay vì hỏi "ai là người đáng trách?". Khi con người không sợ bị trừng phạt, họ sẽ trung thực kể lại đầy đủ những gì đã thực sự diễn ra, nhờ đó tổ chức mới tìm ra và sửa được nguyên nhân thực sự._

### Theo đuổi tốc độ thay đổi tối đa mà không vi phạm SLO của service (Pursuing Maximum Change Velocity Without Violating a Service's SLO)

Đội phát triển sản phẩm và SRE team có thể tận hưởng một mối quan hệ làm việc hiệu quả bằng cách loại bỏ xung đột mang tính cấu trúc (structural conflict) trong các mục tiêu tương ứng của họ. Xung đột mang tính cấu trúc này nằm giữa tốc độ đổi mới (pace of innovation) và sự ổn định của sản phẩm (product stability), và như đã mô tả trước đó, xung đột này thường được biểu hiện một cách gián tiếp. Trong SRE, chúng tôi đưa xung đột này ra ánh sáng, rồi giải quyết nó bằng cách giới thiệu khái niệm error budget (ngân sách lỗi).

Error budget bắt nguồn từ một quan sát: 100% là mục tiêu reliability (độ tin cậy) sai lầm cho về cơ bản mọi thứ (máy tạo nhịp tim và phanh chống bó cứng là những ngoại lệ đáng chú ý). Nhìn chung, đối với bất kỳ phần mềm service hay hệ thống nào, 100% không phải là mục tiêu reliability đúng đắn, bởi không người dùng nào có thể phân biệt được sự khác biệt giữa một hệ thống đạt 100% availability và một hệ thống đạt 99,999% availability. Có rất nhiều hệ thống khác nằm trên đường đi giữa người dùng và service (chiếc laptop của họ, mạng WiFi nhà họ, ISP của họ, lưới điện…), và tất cả những hệ thống đó cộng lại có availability thấp hơn 99,999% rất nhiều. Do đó, sự khác biệt biên (marginal difference) giữa 99,999% và 100% bị chìm lấp trong "tiếng ồn" của những phần không sẵn sàng (unavailability) khác, và người dùng chẳng nhận được lợi ích gì từ nỗ lực khổng lồ cần thiết để thêm vào 0,001% availability cuối cùng đó.

> _**Giải thích:** Giả sử bạn dồn công sức để service của mình "không bao giờ chết". Nhưng người dùng truy cập qua WiFi nhà họ (thi thoảng rớt mạng), qua ISP (đôi khi gián đoạn), qua điện thoại (có lúc treo). Tổng hợp lại, trải nghiệm của họ vốn đã không thể đạt 99,999% rồi. Vậy nên việc bạn nâng từ 99,999% lên 100% gần như vô hình với họ — như đánh bóng một viên gạch nằm khuất sau bức tường loang lổ._

Nếu 100% là mục tiêu reliability sai lầm cho một hệ thống, vậy thì mục tiêu reliability đúng đắn cho hệ thống là gì? Đây thực ra hoàn toàn không phải là một câu hỏi kỹ thuật — nó là một câu hỏi về sản phẩm (product question), và cần cân nhắc những yếu tố sau:

- Mức availability nào sẽ làm người dùng hài lòng, xét theo cách họ sử dụng sản phẩm?
- Người dùng không hài lòng với availability của sản phẩm có những lựa chọn thay thế nào?
- Điều gì xảy ra với mức độ sử dụng sản phẩm của người dùng ở các mức availability khác nhau?

Bộ phận kinh doanh hoặc sản phẩm phải thiết lập mục tiêu availability của hệ thống. Một khi mục tiêu đó được thiết lập, error budget chính là một trừ đi mục tiêu availability. Một service đạt 99,99% availability thì có 0,01% không sẵn sàng. 0,01% không sẵn sàng được phép đó chính là error budget của service. Chúng ta có thể tiêu ngân sách này vào bất cứ thứ gì mình muốn, miễn là không tiêu vượt mức.

Vậy chúng ta muốn tiêu error budget vào việc gì? Đội phát triển muốn ra mắt các tính năng và thu hút người dùng mới. Lý tưởng nhất, chúng ta sẽ tiêu toàn bộ error budget vào việc chấp nhận rủi ro với những thứ mình ra mắt, nhằm ra mắt chúng thật nhanh. Tiền đề cơ bản này mô tả toàn bộ mô hình của error budget. Ngay khi các hoạt động SRE được khái niệm hóa trong khuôn khổ này, việc giải phóng error budget thông qua những chiến thuật như triển khai theo từng giai đoạn (phased rollout) và các thử nghiệm trên 1% người dùng (1% experiment) có thể được tối ưu hóa để ra mắt nhanh hơn.

Việc sử dụng error budget giải quyết được xung đột cấu trúc về động lực (incentive) giữa đội phát triển và SRE. Mục tiêu của SRE không còn là "không có sự cố ngừng dịch vụ (outage)" nữa; thay vào đó, cả SRE lẫn đội phát triển sản phẩm cùng nhắm tới việc tiêu error budget để đạt được change velocity (tốc độ thay đổi) và feature velocity tối đa. Sự thay đổi này tạo nên tất cả sự khác biệt. Một outage không còn là điều "xấu" nữa — nó là một phần được dự kiến trước trong quá trình đổi mới, và là một sự việc mà cả đội phát triển lẫn SRE team cùng quản lý, thay vì sợ hãi.

> _**Giải thích:** Error budget biến quan hệ "đối đầu" thành "cùng tiêu chung một ví tiền". Thay vì SRE cố ngăn mọi thay đổi còn đội phát triển cố đẩy mọi thứ ra càng nhanh càng tốt, giờ cả hai cùng nhìn vào "ngân sách lỗi" còn lại trong tháng: còn nhiều ngân sách thì cứ mạnh dạn ra mắt nhanh, tiêu gần hết ngân sách thì cùng nhau chậm lại để giữ ổn định._

### Monitoring (Giám sát)

Monitoring là một trong những phương tiện chính mà những người sở hữu service dùng để theo dõi tình trạng sức khỏe (health) và availability của một hệ thống. Vì vậy, chiến lược monitoring cần được xây dựng một cách thận trọng. Một cách tiếp cận kinh điển và phổ biến đối với monitoring là canh chừng một giá trị hoặc một điều kiện cụ thể, rồi kích hoạt một cảnh báo qua email khi giá trị đó bị vượt quá hoặc điều kiện đó xảy ra. Tuy nhiên, kiểu cảnh báo qua email này không phải là một giải pháp hiệu quả: một hệ thống đòi hỏi con người phải đọc một email rồi quyết định xem có cần thực hiện một hành động nào đó để đáp lại hay không, là một hệ thống có khiếm khuyết ở tận gốc. Monitoring không bao giờ nên đòi hỏi con người phải diễn giải bất kỳ phần nào của miền cảnh báo (alerting domain). Thay vào đó, phần mềm nên đảm nhiệm việc diễn giải, và con người chỉ nên được thông báo khi họ cần thực hiện hành động.

> _**Giải thích:** Ý ở đây là: đừng bắt con người làm công việc "đọc dữ liệu rồi suy luận xem có sự cố không" — đó là việc máy móc làm tốt hơn và không bao giờ mệt. Hãy để phần mềm tự phân tích các con số, và chỉ "gọi" con người dậy khi đã chắc chắn rằng cần đến bàn tay con người để xử lý._

Có ba loại đầu ra hợp lệ của monitoring:

Alerts (Cảnh báo khẩn)
: Báo hiệu rằng một con người cần thực hiện hành động ngay lập tức để đáp lại một việc gì đó đang xảy ra hoặc sắp xảy ra, nhằm cải thiện tình hình.

Tickets (Phiếu công việc)
: Báo hiệu rằng một con người cần thực hiện hành động, nhưng không phải ngay lập tức. Hệ thống không thể tự động xử lý tình huống, nhưng nếu một con người ra tay trong vài ngày tới thì sẽ không có thiệt hại nào xảy ra.

Logging (Ghi nhật ký)
: Không ai cần phải xem thông tin này, nhưng nó được ghi lại cho mục đích chẩn đoán (diagnostic) hoặc điều tra truy vết (forensic). Kỳ vọng là sẽ không ai đọc log trừ khi có một việc khác thúc đẩy họ làm vậy.

### Emergency Response (Ứng phó sự cố khẩn cấp)

Reliability là một hàm của mean time to failure (MTTF — thời gian trung bình giữa các lần hỏng hóc) và mean time to repair (MTTR — thời gian trung bình để sửa chữa) [Sch15]. Thước đo phù hợp nhất để đánh giá hiệu quả của emergency response là việc đội ứng phó có thể đưa hệ thống trở về trạng thái khỏe mạnh nhanh đến mức nào — tức là MTTR.

Con người làm tăng độ trễ (latency). Ngay cả khi một hệ thống nào đó gặp nhiều lần hỏng hóc thực tế hơn, thì một hệ thống có thể tránh được những tình huống khẩn cấp đòi hỏi sự can thiệp của con người vẫn sẽ có availability cao hơn một hệ thống cần đến sự can thiệp thủ công. Khi con người là cần thiết, chúng tôi nhận thấy rằng việc suy nghĩ thấu đáo và ghi lại trước các best practice (thông lệ tốt nhất) trong một cuốn "playbook" (sổ tay quy trình xử lý) mang lại sự cải thiện khoảng 3 lần về MTTR so với chiến lược "vừa làm vừa tính" (winging it). Kiểu kỹ sư on-call "anh hùng đa-zi-năng" (jack-of-all-trades) thì cũng làm được việc, nhưng một kỹ sư on-call đã được rèn luyện và được trang bị một cuốn playbook thì làm tốt hơn nhiều. Dù không một cuốn playbook nào, dù toàn diện đến đâu, có thể thay thế cho những kỹ sư thông minh có khả năng ứng biến tại chỗ, nhưng các bước khắc phục sự cố (troubleshooting) và mẹo xử lý rõ ràng, thấu đáo vẫn rất có giá trị khi phải ứng phó với một còi báo (page) có tính rủi ro cao hoặc nhạy cảm về thời gian. Do đó, Google SRE dựa vào các on-call playbook, bên cạnh những bài tập như "Wheel of Misfortune"² (Vòng quay vận rủi), để chuẩn bị cho các kỹ sư phản ứng với các sự kiện on-call.

### Change Management (Quản lý thay đổi)

SRE nhận thấy rằng khoảng 70% các outage là do những thay đổi trên một hệ thống đang chạy (live system). Các best practice trong lĩnh vực này sử dụng tự động hóa (automation) để thực hiện những việc sau:

- Triển khai các đợt rollout dần dần (progressive rollout)
- Phát hiện vấn đề một cách nhanh chóng và chính xác
- Rollback (quay lui) các thay đổi một cách an toàn khi vấn đề phát sinh

Bộ ba thông lệ này giúp giảm thiểu một cách hiệu quả tổng số người dùng và số thao tác bị phơi nhiễm với những thay đổi xấu (bad change). Bằng cách loại con người ra khỏi vòng lặp (removing humans from the loop), những thông lệ này tránh được các vấn đề thường gặp như mệt mỏi, sự chủ quan do quen tay/coi thường, và sự thiếu chú ý đối với những tác vụ lặp đi lặp lại nhiều lần. Kết quả là cả release velocity (tốc độ phát hành) lẫn độ an toàn đều tăng lên.

### Dự báo nhu cầu và lập kế hoạch năng lực (Demand Forecasting and Capacity Planning)

Demand forecasting (dự báo nhu cầu) và capacity planning (lập kế hoạch năng lực) có thể được xem như việc đảm bảo rằng có đủ năng lực (capacity) và dự phòng (redundancy) để phục vụ nhu cầu được dự kiến trong tương lai với mức availability theo yêu cầu. Chẳng có gì đặc biệt về những khái niệm này, ngoại trừ việc một số lượng đáng ngạc nhiên các service và đội nhóm lại không thực hiện những bước cần thiết để đảm bảo rằng năng lực cần thiết đã sẵn sàng vào đúng thời điểm cần đến. Capacity planning nên tính đến cả tăng trưởng hữu cơ (organic growth — bắt nguồn từ việc khách hàng tự nhiên chấp nhận và sử dụng sản phẩm) lẫn tăng trưởng vô cơ (inorganic growth — phát sinh từ những sự kiện như ra mắt tính năng, chiến dịch marketing, hoặc những thay đổi khác do hoạt động kinh doanh thúc đẩy).

Có một số bước bắt buộc trong capacity planning:

- Một bản dự báo nhu cầu hữu cơ (organic demand forecast) chính xác, kéo dài vượt qua khoảng thời gian chờ (lead time) cần thiết để có được năng lực
- Sự tích hợp chính xác các nguồn nhu cầu vô cơ (inorganic demand) vào bản dự báo nhu cầu
- Việc kiểm thử tải (load testing) hệ thống một cách định kỳ để tương quan năng lực thô (raw capacity — máy chủ, ổ đĩa, v.v.) với năng lực phục vụ (service capacity)

Bởi vì capacity có vai trò then chốt đối với availability, nên một cách tự nhiên, SRE team phải là người phụ trách capacity planning, điều này cũng có nghĩa là họ phải là người phụ trách việc provisioning (cấp phát năng lực).

### Provisioning (Cấp phát năng lực)

Provisioning kết hợp cả change management lẫn capacity planning. Theo kinh nghiệm của chúng tôi, provisioning phải được tiến hành nhanh chóng và chỉ khi cần thiết, bởi capacity rất đắt đỏ. Công việc này cũng phải được thực hiện một cách chính xác, nếu không năng lực sẽ không hoạt động khi cần đến. Việc thêm năng lực mới thường liên quan đến việc khởi tạo (spinning up) một instance hoặc một địa điểm (location) mới, thực hiện những chỉnh sửa đáng kể đối với các hệ thống hiện có (file cấu hình, load balancer, mạng), và xác nhận rằng năng lực mới hoạt động tốt và trả về kết quả chính xác. Do đó, đây là một thao tác rủi ro hơn so với việc chuyển dịch tải (load shifting) — vốn thường được thực hiện nhiều lần mỗi giờ — và phải được đối xử với một mức độ thận trọng bổ sung tương ứng.

### Efficiency và Performance (Hiệu suất và Hiệu năng)

Việc sử dụng tài nguyên một cách hiệu quả là điều quan trọng bất cứ khi nào một service có liên quan đến tiền bạc. Bởi vì SRE rốt cuộc là bên kiểm soát việc provisioning, nên họ cũng phải tham gia vào bất kỳ công việc nào liên quan đến mức độ sử dụng tài nguyên (utilization), bởi utilization là một hàm của việc một service hoạt động như thế nào và được provisioning ra sao. Từ đó suy ra rằng việc chú ý kỹ lưỡng đến chiến lược provisioning cho một service — và do đó là mức utilization của nó — tạo ra một đòn bẩy rất, rất lớn lên tổng chi phí của service.

Việc sử dụng tài nguyên (resource use) là một hàm của nhu cầu (demand — tức tải), năng lực (capacity), và hiệu suất của phần mềm (software efficiency). Các SRE dự báo nhu cầu, provisioning năng lực, và có thể chỉnh sửa phần mềm. Ba yếu tố này chiếm một phần lớn (dù không phải toàn bộ) hiệu suất của một service.

Các hệ thống phần mềm trở nên chậm hơn khi tải được thêm vào chúng. Sự chậm lại của một service tương đương với việc mất đi năng lực. Tới một thời điểm nào đó, một hệ thống đang chậm dần sẽ ngừng phục vụ, điều này tương ứng với mức chậm vô hạn (infinite slowness). Các SRE thực hiện provisioning để đáp ứng một mục tiêu năng lực (capacity target) ở một tốc độ phản hồi (response speed) cụ thể, và do đó họ đặc biệt quan tâm đến performance của một service. Các SRE và đội phát triển sản phẩm sẽ (và nên) monitoring cũng như chỉnh sửa một service để cải thiện performance của nó, qua đó tăng thêm năng lực và nâng cao hiệu suất.³

> _**Giải thích:** Vì sao "chậm" lại bằng "mất năng lực"? Vì nếu mỗi yêu cầu (request) mất gấp đôi thời gian để xử lý, thì cùng một số lượng máy chủ chỉ phục vụ được một nửa số request mỗi giây — tức là năng lực hữu dụng đã giảm một nửa mà chẳng cần máy nào hỏng cả. Đẩy tới cực điểm, một hệ thống chậm đến mức không bao giờ trả lời thì xem như "đã chết"._

## Phần kết của Phần khởi đầu (The End of the Beginning)

Site Reliability Engineering đại diện cho một sự đoạn tuyệt đáng kể với các best practice hiện hành trong ngành về việc quản lý những service lớn và phức tạp. Khởi nguồn ban đầu từ sự quen thuộc — "với tư cách một software engineer (kỹ sư phần mềm), đây là cách tôi muốn đầu tư thời gian của mình để hoàn thành một tập các tác vụ lặp đi lặp lại" — nó đã trở thành một thứ lớn hơn nhiều: một tập hợp các nguyên tắc, một tập hợp các thông lệ, một tập hợp các động lực (incentive), và một lĩnh vực hoạt động riêng nằm trong bộ môn software engineering rộng lớn hơn. Phần còn lại của cuốn sách sẽ khám phá chi tiết về "Con đường SRE" (the SRE Way).

---

² Xem "Disaster Role Playing" (Nhập vai diễn tập thảm họa) ở trang 401.

³ Để thảo luận sâu hơn về cách sự hợp tác này có thể vận hành trên thực tế, xem "Communications: Production Meetings" (Giao tiếp: Các cuộc họp Production) ở trang 426.


