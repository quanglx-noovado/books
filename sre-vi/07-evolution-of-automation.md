# Chương 7 · The Evolution of Automation at Google (Sự tiến hóa của Automation tại Google)

> Bản dịch tiếng Việt sách **"Site Reliability Engineering"** (Google, O'Reilly 2016). Dịch **đầy đủ, không lược bỏ** (đã qua verify đối chiếu); giữ nguyên thuật ngữ kỹ thuật/SRE tiếng Anh (automation, toil, idempotent, cluster turnup, Borg), kèm giải thích _in nghiêng_ ở chỗ cần ngữ cảnh. Dùng cho mục đích học cá nhân.



_Tác giả: Niall Murphy cùng John Looney và Michael Kacirek_

_Biên tập: Betsy Beyer_

> _Ngoài ma thuật ra, chỉ còn lại automation và cơ giới hóa._
> _—Federico García Lorca (1898–1936), nhà thơ và nhà soạn kịch người Tây Ban Nha_

Đối với SRE, automation (tự động hóa) là một bộ khuếch đại lực (force multiplier), chứ không phải thuốc chữa bách bệnh. Tất nhiên, chỉ khuếch đại lực thôi thì tự nó không làm thay đổi độ chính xác của nơi mà lực đó được tác động vào: làm automation một cách thiếu suy nghĩ có thể tạo ra ngần ấy vấn đề như nó giải quyết được. Do đó, mặc dù chúng tôi tin rằng automation dựa trên phần mềm vượt trội hơn vận hành thủ công trong phần lớn các tình huống, thì tốt hơn cả hai lựa chọn đó là một thiết kế hệ thống ở cấp độ cao hơn, không đòi hỏi đến bất kỳ phương án nào trong hai — một hệ thống tự trị (autonomous system). Hay nói cách khác, giá trị của automation đến từ cả hai yếu tố: nó làm được gì và nó được áp dụng một cách sáng suốt ra sao. Chúng ta sẽ bàn về cả giá trị của automation lẫn cách thái độ của chúng tôi đã thay đổi theo thời gian.

## Giá trị của Automation (The Value of Automation)

Vậy chính xác thì giá trị của automation là gì?¹

### Tính nhất quán (Consistency)

Mặc dù quy mô (scale) là một động lực hiển nhiên cho automation, nhưng còn nhiều lý do khác để sử dụng nó. Hãy lấy ví dụ về các hệ thống máy tính ở trường đại học, nơi mà nhiều người làm systems engineering bắt đầu sự nghiệp của mình. Các systems administrator (quản trị viên hệ thống) xuất thân từ môi trường đó nhìn chung được giao nhiệm vụ vận hành một tập hợp máy móc hay một phần mềm nào đó, và họ đã quen với việc thực hiện thủ công đủ loại thao tác trong khi làm tròn bổn phận ấy. Một ví dụ phổ biến là tạo tài khoản người dùng; những ví dụ khác bao gồm các nhiệm vụ thuần túy vận hành như đảm bảo việc sao lưu (backup) diễn ra, quản lý chuyển đổi dự phòng cho server (server failover), và các thao tác chỉnh sửa dữ liệu nhỏ như thay đổi tệp `resolv.conf` của các upstream DNS server, dữ liệu zone của DNS server, và những hoạt động tương tự. Tuy nhiên, rốt cuộc, sự phổ biến của các tác vụ thủ công này là điều không thỏa đáng đối với cả các tổ chức lẫn chính những con người duy trì hệ thống theo cách đó. Trước hết, bất kỳ thao tác nào do một người hay nhiều người thực hiện hàng trăm lần sẽ không được thực hiện y hệt nhau mỗi lần: ngay cả với thiện chí tốt nhất trên đời, rất ít người trong chúng ta có thể nhất quán như một cỗ máy. Sự thiếu nhất quán không thể tránh khỏi này dẫn đến sai sót, sơ suất, các vấn đề về chất lượng dữ liệu, và, đúng vậy, cả những vấn đề về reliability (độ tin cậy). Trong lĩnh vực này — việc thực thi các quy trình đã được giới hạn rõ ràng và đã biết — giá trị của tính nhất quán xét theo nhiều khía cạnh chính là giá trị cốt lõi của automation.

### Một Nền tảng (A Platform)

Automation không chỉ mang lại tính nhất quán. Nếu được thiết kế và thực hiện đúng cách, các hệ thống tự động còn cung cấp một nền tảng (platform) có thể được mở rộng, áp dụng cho nhiều hệ thống hơn, hoặc thậm chí có thể được tách ra để kiếm lời.² (Phương án thay thế, tức là không có automation, vừa không hiệu quả về chi phí lại vừa không thể mở rộng: thay vào đó nó là một thứ thuế đánh vào việc vận hành một hệ thống.)

Một nền tảng cũng tập trung hóa các sai sót. Nói cách khác, một bug được sửa trong code sẽ được sửa ở đó một lần và mãi mãi, không giống như một tập hợp đủ lớn những con người cùng thực hiện một quy trình, như đã bàn ở phần trước. Một nền tảng có thể được mở rộng để thực hiện thêm các tác vụ một cách dễ dàng hơn so với việc hướng dẫn con người thực hiện chúng (hoặc đôi khi thậm chí là để con người nhận ra rằng chúng cần phải được thực hiện). Tùy vào bản chất của tác vụ, nền tảng có thể chạy liên tục hoặc thường xuyên hơn nhiều so với mức mà con người có thể hoàn thành tác vụ đó một cách phù hợp, hoặc chạy vào những thời điểm bất tiện cho con người. Hơn nữa, một nền tảng có thể xuất ra các số liệu (metric) về hiệu năng của chính nó, hoặc bằng cách khác cho phép bạn khám phá ra những chi tiết về quy trình của mình mà trước đây bạn không hề biết, bởi vì những chi tiết này dễ đo lường hơn trong bối cảnh của một nền tảng.

### Sửa chữa Nhanh hơn (Faster Repairs)

Có thêm một lợi ích nữa đối với các hệ thống mà automation được dùng để xử lý những lỗi (fault) phổ biến trong hệ thống (một tình huống thường gặp đối với automation do SRE tạo ra). Nếu automation chạy đều đặn và đủ thành công, thì kết quả là mean time to repair (MTTR — thời gian trung bình để sửa chữa) đối với những lỗi phổ biến đó sẽ giảm xuống. Khi ấy bạn có thể dành thời gian của mình cho các tác vụ khác thay vì việc đó, qua đó đạt được developer velocity (tốc độ làm việc của lập trình viên) cao hơn, bởi vì bạn không phải bỏ thời gian ra để ngăn chặn một vấn đề hoặc (thường gặp hơn) để dọn dẹp hậu quả sau khi nó xảy ra.

Như giới công nghiệp đã hiểu rõ, một vấn đề càng được phát hiện muộn trong vòng đời sản phẩm thì việc sửa nó càng tốn kém; xem Chương 17. Nhìn chung, những vấn đề xảy ra trong production thực tế là tốn kém nhất để sửa, cả về thời gian lẫn tiền bạc, điều đó có nghĩa là một hệ thống tự động tìm kiếm vấn đề ngay khi chúng phát sinh có cơ hội tốt để hạ thấp tổng chi phí của hệ thống, với điều kiện hệ thống đủ lớn.

### Hành động Nhanh hơn (Faster Action)

Trong những tình huống hạ tầng (infrastructural) mà automation của SRE thường được triển khai, con người thường không phản ứng nhanh như máy móc. Trong phần lớn các trường hợp phổ biến, ví dụ khi failover hay chuyển đổi lưu lượng (traffic switching) có thể được định nghĩa rõ ràng cho một ứng dụng cụ thể, thì việc thực chất bắt một con người phải thi thoảng nhấn một cái nút mang tên "Cho phép hệ thống tiếp tục chạy" là điều vô nghĩa. (Đúng vậy, đôi khi các quy trình tự động có thể khiến một tình huống xấu trở nên tồi tệ hơn, nhưng đó chính là lý do vì sao những quy trình như vậy nên được giới hạn trong các phạm vi (domain) đã được định nghĩa rõ ràng.) Google có một lượng lớn automation; trong nhiều trường hợp, các dịch vụ mà chúng tôi hỗ trợ sẽ không thể tồn tại lâu nếu thiếu automation này, bởi vì chúng đã vượt qua ngưỡng có thể quản lý được bằng vận hành thủ công từ lâu rồi.

### Tiết kiệm Thời gian (Time Saving)

Cuối cùng, tiết kiệm thời gian là một lý do thường được viện dẫn cho automation. Mặc dù người ta viện dẫn lý do này cho automation nhiều hơn các lý do khác, nhưng xét theo nhiều khía cạnh, lợi ích đó thường khó tính toán ngay lập tức hơn. Các kỹ sư thường lưỡng lự về việc liệu một đoạn automation hay một đoạn code cụ thể có đáng để viết hay không, xét trên công sức tiết kiệm được nhờ không phải thực hiện một tác vụ một cách thủ công so với công sức cần bỏ ra để viết nó.³ Người ta dễ bỏ qua thực tế rằng một khi bạn đã đóng gói (encapsulate) một tác vụ nào đó vào automation, thì bất kỳ ai cũng có thể thực thi tác vụ đó. Do đó, sự tiết kiệm thời gian áp dụng cho bất kỳ ai có khả năng sử dụng đoạn automation ấy. Việc tách rời người vận hành (operator) khỏi thao tác vận hành (operation) là điều cực kỳ mạnh mẽ.

> Joseph Bironas, một SRE từng dẫn dắt các nỗ lực khởi tạo datacenter (datacenter turnup) của Google trong một thời gian, đã lập luận một cách mạnh mẽ:
>
> "Nếu chúng ta đang thiết kế các quy trình và giải pháp không thể tự động hóa được, thì chúng ta sẽ tiếp tục phải bố trí con người để duy trì hệ thống. Nếu chúng ta phải bố trí con người để làm công việc đó, thì chúng ta đang nuôi máy móc bằng máu, mồ hôi và nước mắt của con người. Hãy hình dung bộ phim The Matrix nhưng với ít kỹ xảo hơn và nhiều System Administrator điên tiết hơn."

## Giá trị đối với SRE của Google (The Value for Google SRE)

Tất cả những lợi ích và sự đánh đổi (trade-off) này áp dụng cho chúng tôi không kém gì so với bất kỳ ai khác, và Google quả thực có một thiên hướng mạnh mẽ nghiêng về automation. Một phần sở thích của chúng tôi đối với automation bắt nguồn từ những thách thức kinh doanh đặc thù của mình: các sản phẩm và dịch vụ mà chúng tôi chăm nom có quy mô trải rộng khắp hành tinh, và thông thường chúng tôi không có thời gian để tham gia vào kiểu nâng niu, chăm bẵm từng cỗ máy hay từng dịch vụ vốn phổ biến ở các tổ chức khác.⁴ Đối với những dịch vụ thực sự lớn, các yếu tố nhất quán, nhanh chóng và reliability chi phối phần lớn các cuộc thảo luận về sự đánh đổi của việc thực hiện automation.

Một lập luận khác ủng hộ automation, đặc biệt là trong trường hợp của Google, chính là môi trường production phức tạp nhưng đồng nhất một cách đáng ngạc nhiên của chúng tôi, được mô tả ở Chương 2. Trong khi các tổ chức khác có thể sở hữu một thiết bị quan trọng mà không có API dễ truy cập, hay một phần mềm không có sẵn mã nguồn, hoặc một trở ngại khác cản trở việc kiểm soát hoàn toàn các hoạt động production, thì Google nhìn chung tránh được những kịch bản như vậy. Chúng tôi đã xây dựng các API cho hệ thống khi nhà cung cấp không có sẵn API nào. Mặc dù việc mua phần mềm cho một tác vụ cụ thể sẽ rẻ hơn nhiều trong ngắn hạn, chúng tôi vẫn chọn tự viết các giải pháp của riêng mình, bởi vì làm như vậy tạo ra các API có tiềm năng mang lại lợi ích lớn hơn nhiều trong dài hạn. Chúng tôi đã bỏ ra rất nhiều thời gian để vượt qua các trở ngại đối với việc quản lý hệ thống tự động, rồi sau đó kiên định phát triển chính việc quản lý hệ thống tự động ấy. Với cách Google quản lý mã nguồn của mình [Pot16], việc có sẵn mã nguồn đó cho gần như bất kỳ hệ thống nào mà SRE chạm tới cũng có nghĩa là sứ mệnh "sở hữu sản phẩm trong production" của chúng tôi trở nên dễ dàng hơn nhiều, bởi vì chúng tôi kiểm soát toàn bộ stack.

Tất nhiên, mặc dù về mặt tư tưởng Google nghiêng hẳn về việc dùng máy móc để quản lý máy móc bất cứ khi nào có thể, thực tế vẫn đòi hỏi phải điều chỉnh phần nào cách tiếp cận của chúng tôi. Việc tự động hóa mọi thành phần của mọi hệ thống là không phù hợp, và không phải ai cũng có khả năng hay khuynh hướng phát triển automation tại một thời điểm cụ thể. Một số hệ thống thiết yếu khởi đầu chỉ là những bản prototype (nguyên mẫu) nhanh, không được thiết kế để tồn tại lâu dài hay để giao tiếp với automation. Các đoạn văn trước trình bày một góc nhìn cực đại (maximalist) về quan điểm của chúng tôi, nhưng đó là một góc nhìn mà chúng tôi đã thành công ở mức độ rộng rãi trong việc đưa vào hành động trong bối cảnh của Google. Nhìn chung, chúng tôi đã chọn tạo ra các nền tảng ở những nơi có thể, hoặc tự định vị bản thân để có thể tạo ra các nền tảng theo thời gian. Chúng tôi xem cách tiếp cận dựa trên nền tảng (platform-based) này là điều cần thiết cho khả năng quản lý (manageability) và khả năng mở rộng (scalability).

---

¹ Đối với những độc giả đã cảm thấy mình hiểu chính xác giá trị của automation, hãy nhảy thẳng tới mục "Giá trị đối với SRE của Google" ở trang 70. Tuy nhiên, lưu ý rằng phần mô tả của chúng tôi có chứa một số sắc thái tinh tế có thể hữu ích để ghi nhớ trong khi đọc phần còn lại của chương.

² Bản thân chuyên môn có được trong quá trình xây dựng automation như vậy cũng có giá trị tự thân; các kỹ sư vừa hiểu sâu sắc những quy trình hiện hữu mà họ đã tự động hóa, vừa có thể tự động hóa các quy trình mới mẻ nhanh hơn về sau.

³ Xem bức tranh biếm họa XKCD sau đây: http://xkcd.com/1205/.


## Các trường hợp sử dụng của Automation (The Use Cases for Automation)

Trong ngành, automation (tự động hóa) là thuật ngữ thường được dùng để chỉ việc viết code nhằm giải quyết rất nhiều loại vấn đề khác nhau, mặc dù động cơ viết những đoạn code này, cũng như chính các giải pháp, thường khá khác biệt. Nhìn rộng hơn, theo cách nhìn này, automation là "metasoftware" (siêu phần mềm) — phần mềm tác động lên phần mềm.[^4]

Như chúng tôi đã ngụ ý ở phần trước, có một số trường hợp sử dụng cho automation. Sau đây là một danh sách (không đầy đủ) các ví dụ:

- Tạo tài khoản người dùng (user account creation)
- Khởi tạo và tắt cụm (cluster turnup and turndown) cho các dịch vụ
- Chuẩn bị cài đặt và ngừng sử dụng (decommissioning) phần mềm hoặc phần cứng
- Triển khai (rollouts) các phiên bản phần mềm mới
- Thay đổi cấu hình lúc chạy (runtime configuration changes)
- Một trường hợp đặc biệt của thay đổi cấu hình lúc chạy: thay đổi các dependency (thành phần phụ thuộc) của bạn

Danh sách này về cơ bản có thể kéo dài đến vô hạn.

### Các trường hợp sử dụng Automation của Google SRE (Google SRE's Use Cases for Automation)

Tại Google, chúng tôi có tất cả các trường hợp sử dụng vừa liệt kê, và còn nhiều hơn nữa.

Tuy nhiên, trong nội bộ Google SRE, mối quan tâm chủ yếu của chúng tôi thường là vận hành hạ tầng (infrastructure), trái ngược với việc quản lý chất lượng của dữ liệu đi qua hạ tầng đó. Ranh giới này không hoàn toàn rõ ràng — ví dụ, chúng tôi rất quan tâm nếu một nửa tập dữ liệu (dataset) biến mất sau một lần push (đẩy thay đổi), và do đó chúng tôi alert (cảnh báo) về những khác biệt ở mức thô (coarse-grain) như vậy, nhưng hiếm khi chúng tôi viết những thứ tương đương như thay đổi thuộc tính của một tập con tùy ý các tài khoản trên một hệ thống. Vì vậy, bối cảnh automation của chúng tôi thường là automation để quản lý vòng đời (lifecycle) của các hệ thống, chứ không phải dữ liệu của chúng: ví dụ, việc triển khai (deployment) một dịch vụ trong một cụm mới.

Ở mức độ này, các nỗ lực automation của SRE không khác xa lắm so với những gì nhiều người và tổ chức khác làm, ngoại trừ việc chúng tôi dùng các công cụ khác nhau để quản lý nó và có một trọng tâm khác (như chúng tôi sẽ thảo luận).

Những công cụ phổ biến rộng rãi như Puppet, Chef, cfengine, và thậm chí cả Perl — tất cả đều cung cấp các cách để tự động hóa những tác vụ cụ thể — chủ yếu khác nhau ở mức độ trừu tượng (level of abstraction) của các thành phần được cung cấp để hỗ trợ hành động tự động hóa. Một ngôn ngữ đầy đủ như Perl cung cấp các tiện ích (affordances) ở mức POSIX, về lý thuyết mang lại một phạm vi automation gần như không giới hạn trên các API mà hệ thống có thể truy cập,[^5] trong khi Chef và Puppet cung cấp các phép trừu tượng (abstractions) sẵn dùng (out-of-the-box) mà qua đó các dịch vụ hoặc các thực thể cấp cao hơn khác có thể được thao tác. Sự đánh đổi (trade-off) ở đây là điển hình: các phép trừu tượng ở cấp cao hơn thì dễ quản lý và dễ suy luận hơn, nhưng khi bạn gặp phải một "leaky abstraction" (phép trừu tượng bị rò rỉ), bạn thất bại một cách có hệ thống, lặp đi lặp lại, và có khả năng không nhất quán. Ví dụ, chúng tôi thường giả định rằng việc push một binary (tệp nhị phân) mới vào một cụm là atomic (nguyên tử); cụm sẽ kết thúc hoặc với phiên bản cũ, hoặc với phiên bản mới. Tuy nhiên, hành vi trong thực tế thì phức tạp hơn: mạng của cụm đó có thể lỗi giữa chừng; máy móc có thể hỏng; việc liên lạc với lớp quản lý cụm (cluster management layer) có thể lỗi, khiến hệ thống rơi vào trạng thái không nhất quán; tùy theo tình huống, các binary mới có thể đã được staging (chuẩn bị sẵn) nhưng chưa push, hoặc đã push nhưng chưa restart (khởi động lại), hoặc đã restart nhưng không thể xác minh được. Rất ít phép trừu tượng mô hình hóa thành công những loại kết cục này, và hầu hết nói chung sẽ tự dừng lại và kêu gọi sự can thiệp. Những hệ thống automation thực sự tệ thì thậm chí còn không làm cả điều đó.

> _**Giải thích:** "Leaky abstraction" là một khái niệm quan trọng: một lớp trừu tượng được cho là che giấu sự phức tạp bên dưới, nhưng các chi tiết "thực tế lộn xộn" của tầng dưới vẫn "rò rỉ" ra ngoài và làm hỏng giả định của bạn. Đoạn này minh họa rằng giả định "push binary là atomic" (hoặc thành công hoàn toàn, hoặc thất bại hoàn toàn) là sai trong thực tế — có hàng loạt trạng thái trung gian "nửa vời" mà công cụ automation phải lường trước, nếu không nó sẽ để hệ thống ở trạng thái hỏng._

SRE có một số triết lý và sản phẩm trong lĩnh vực automation, một số trong đó trông giống các công cụ rollout chung chung mà không mô hình hóa chi tiết các thực thể cấp cao, và một số khác thì trông giống các ngôn ngữ để mô tả việc triển khai dịch vụ (và những thứ tương tự) ở mức rất trừu tượng. Công việc thuộc loại sau có xu hướng tái sử dụng được nhiều hơn và mang tính nền tảng chung (common platform) hơn loại trước, nhưng độ phức tạp của môi trường production (môi trường vận hành thực) của chúng tôi đôi khi có nghĩa là cách tiếp cận thứ nhất lại là lựa chọn khả thi nhất ngay lập tức.

### Một hệ thống phân cấp các lớp Automation (A Hierarchy of Automation Classes)

Mặc dù tất cả các bước automation này đều có giá trị, và thực ra bản thân một nền tảng automation cũng đã có giá trị, nhưng trong một thế giới lý tưởng, chúng ta sẽ không cần đến automation được đặt bên ngoài (externalized). Thực vậy, thay vì có một hệ thống buộc phải có logic kết dính (glue logic) bên ngoài, thậm chí sẽ tốt hơn nữa nếu có một hệ thống không cần bất kỳ glue logic nào cả — không chỉ bởi vì việc nội bộ hóa (internalization) hiệu quả hơn (mặc dù hiệu quả đó là hữu ích), mà bởi vì nó đã được thiết kế ngay từ đầu để không cần đến glue logic. Để đạt được điều đó cần phải lấy các trường hợp sử dụng của glue logic — nói chung là những thao tác "bậc nhất" (first order) trên một hệ thống, như thêm tài khoản hoặc thực hiện turnup hệ thống — và tìm cách xử lý những trường hợp đó trực tiếp ngay bên trong ứng dụng.

> _**Giải thích:** "Glue logic" (logic kết dính) là những đoạn code/script đứng giữa, gắn kết các hệ thống lại với nhau để chúng phối hợp hoạt động. Tầm nhìn lý tưởng của SRE ở đây là: thay vì viết automation bên ngoài để vá víu cho hệ thống, hãy thiết kế chính hệ thống đó sao cho nó tự xử lý được các tác vụ này — automation tốt nhất là automation bạn không cần phải viết riêng._

Lấy một ví dụ chi tiết hơn, phần lớn automation cho việc turnup tại Google đều có vấn đề bởi vì nó rốt cuộc được bảo trì tách biệt khỏi hệ thống lõi (core system) và do đó chịu cảnh "bit rot" (mục rữa bit), tức là không thay đổi theo khi các hệ thống nền tảng thay đổi. Bất chấp những ý định tốt đẹp nhất, việc cố gắng gắn kết chặt chẽ hơn hai thứ này (automation turnup và hệ thống lõi) thường thất bại do các ưu tiên không đồng nhất, vì các product developer (lập trình viên phát triển sản phẩm) sẽ — một cách không phải vô lý — phản đối yêu cầu phải triển khai thử nghiệm cho mỗi thay đổi. Thứ hai, automation tuy quan trọng nhưng chỉ được thực thi ở những khoảng thời gian không thường xuyên và do đó khó kiểm thử thì thường đặc biệt mong manh, bởi vì chu kỳ phản hồi (feedback cycle) bị kéo dài. Cluster failover (chuyển đổi dự phòng cụm) là một ví dụ kinh điển về automation được thực thi không thường xuyên: các lần failover có thể chỉ xảy ra vài tháng một lần, hoặc không thường xuyên đến mức các sự không nhất quán giữa các instance bị du nhập vào. Sự tiến hóa của automation đi theo một lộ trình như sau:

1) Không có automation (No automation)
   Database master được failover thủ công giữa các vị trí (location).
2) Automation đặc thù cho hệ thống, được bảo trì bên ngoài (Externally maintained system-specific automation)
   Một SRE có một failover script trong thư mục home của mình.
3) Automation chung chung, được bảo trì bên ngoài (Externally maintained generic automation)
   SRE thêm hỗ trợ database vào một script "generic failover" (failover chung chung) mà mọi người đều dùng.
4) Automation đặc thù cho hệ thống, được bảo trì nội bộ (Internally maintained system-specific automation)
   Database đi kèm với failover script của riêng nó.
5) Các hệ thống không cần bất kỳ automation nào (Systems that don't need any automation)
   Database tự nhận biết các vấn đề, và tự động failover mà không cần con người can thiệp.

SRE ghét các thao tác thủ công (manual operations), nên hiển nhiên chúng tôi cố gắng tạo ra các hệ thống không đòi hỏi chúng. Tuy nhiên, đôi khi các thao tác thủ công là không thể tránh khỏi.

Ngoài ra, còn có một biến thể phụ (subvariety) của automation, áp dụng các thay đổi không phải trên phạm vi cấu hình liên quan đến một hệ thống cụ thể, mà trên phạm vi của toàn bộ production nói chung. Trong một môi trường production độc quyền (proprietary) và có mức độ tập trung cao như của Google, có một số lượng lớn các thay đổi mang phạm vi không đặc thù cho một dịch vụ (non–service-specific) — ví dụ, thay đổi các Chubby server thượng nguồn (upstream), một thay đổi flag (cờ) cho thư viện client của Bigtable để làm cho việc truy cập đáng tin cậy hơn, v.v. — những thứ này dù sao vẫn cần được quản lý một cách an toàn và rollback (quay lui) nếu cần thiết. Vượt quá một khối lượng thay đổi nhất định, việc thực hiện các thay đổi trên phạm vi toàn production một cách thủ công là bất khả thi, và ở một thời điểm nào đó trước khi đạt đến ngưỡng đó, việc giám sát thủ công một quy trình mà trong đó phần lớn các thay đổi hoặc là tầm thường, hoặc được hoàn thành thành công bằng các chiến lược cơ bản kiểu relaunch-and-check (khởi chạy lại rồi kiểm tra), là một sự lãng phí.

Hãy dùng các nghiên cứu tình huống (case study) nội bộ để minh họa chi tiết một số điểm vừa nêu trên. Nghiên cứu tình huống đầu tiên nói về việc, nhờ một số công việc cần mẫn và có tầm nhìn xa, chúng tôi đã xoay xở để đạt được cảnh giới niết bàn (nirvana) mà SRE tự nhận: tự động hóa để loại bỏ chính công việc của mình (to automate ourselves out of a job).

[^4]: Xem, ví dụ, http://blog.engineyard.com/2014/pets-vs-cattle.

[^5]: Tất nhiên, không phải hệ thống nào cần được quản lý cũng thực sự cung cấp các API có thể gọi được để quản lý — điều này buộc một số công cụ phải dùng đến, ví dụ, các lệnh gọi CLI hoặc các thao tác click website tự động.


## Xoa dịu nỗi đau: Áp dụng automation vào việc bật cụm (Soothing the Pain: Applying Automation to Cluster Turnups)

Mười năm trước, đội Cluster Infrastructure SRE (SRE hạ tầng cụm) dường như cứ vài tháng lại có một nhân sự mới. Hóa ra, đó cũng gần như chính là tần suất chúng tôi bật (turn up) một cụm (cluster) mới. Bởi vì việc bật một service trong một cụm mới giúp nhân sự mới được tiếp xúc với phần lõi bên trong (internals) của một service, nên công việc này có vẻ là một công cụ huấn luyện tự nhiên và hữu ích.

Các bước để chuẩn bị cho một cụm sẵn sàng sử dụng đại khái như sau:

1. Trang bị cho một tòa nhà datacenter (trung tâm dữ liệu) về điện và làm mát.
2. Lắp đặt và cấu hình các switch lõi (core switch) cùng các kết nối tới đường trục mạng (backbone).
3. Lắp đặt một vài rack (giá đỡ) máy chủ ban đầu.
4. Cấu hình các service cơ bản như DNS và các trình cài đặt (installer), sau đó cấu hình một lock service (dịch vụ khóa), storage (lưu trữ) và computing (tính toán).
5. Triển khai các rack máy còn lại.
6. Phân bổ tài nguyên cho các service hướng người dùng (user-facing service), để các đội của chúng có thể thiết lập các service đó.

Bước 4 và bước 6 cực kỳ phức tạp. Trong khi các service cơ bản như DNS tương đối đơn giản, thì các phân hệ storage và compute tại thời điểm đó vẫn đang được phát triển mạnh mẽ, nên các flag (cờ), thành phần (component) và tối ưu hóa (optimization) mới được thêm vào hàng tuần.

Một số service có hơn một trăm phân hệ thành phần (component subsystem) khác nhau, mỗi cái lại có một mạng lưới phụ thuộc (dependency) phức tạp. Việc cấu hình sai một phân hệ, hoặc cấu hình một hệ thống hay thành phần khác đi so với các deployment (triển khai) khác, là một sự cố mất dịch vụ (outage) gây ảnh hưởng đến khách hàng chỉ chực chờ xảy ra.

Trong một trường hợp, một cụm Bigtable nhiều petabyte đã được cấu hình để không sử dụng đĩa đầu tiên (đĩa logging) trên các hệ thống 12 đĩa, vì lý do latency (độ trễ). Một năm sau, một đoạn automation (tự động hóa) nào đó giả định rằng nếu đĩa đầu tiên của một máy không được sử dụng, thì máy đó không có storage nào được cấu hình; do đó, có thể an toàn xóa sạch máy và thiết lập lại từ đầu. Toàn bộ dữ liệu Bigtable đã bị xóa sạch, ngay lập tức. May mắn thay, chúng tôi có nhiều bản sao thời gian thực (real-time replica) của tập dữ liệu này, nhưng những bất ngờ kiểu như vậy là điều không ai mong muốn. Automation cần phải thận trọng khi dựa vào các tín hiệu "an toàn" ngầm định (implicit).

> _**Giải thích:** Bài học cốt lõi ở đây là automation không nên suy luận trạng thái thực tế từ những tín hiệu gián tiếp (như "đĩa đầu tiên trống nghĩa là máy chưa cấu hình gì"). Một quyết định cấu hình hợp lý ở một nơi (bỏ qua đĩa logging vì latency) lại trở thành cái bẫy chết người khi một hệ thống khác diễn giải sai tín hiệu đó. Automation phá hoại nhanh và trên quy mô lớn hơn nhiều so với con người._

Automation thời kỳ đầu tập trung vào việc đẩy nhanh quá trình bàn giao cụm. Cách tiếp cận này có xu hướng dựa vào việc sử dụng SSH một cách sáng tạo để xử lý các vấn đề phân phối gói (package distribution) và khởi tạo service (service initialization) tẻ nhạt. Chiến lược này là một thắng lợi ban đầu, nhưng những script tự do (free-form script) đó dần trở thành một lớp "cholesterol" của technical debt (nợ kỹ thuật).

### Phát hiện sự không nhất quán bằng Prodtest (Detecting Inconsistencies with Prodtest)

Khi số lượng cụm tăng lên, một số cụm đòi hỏi các flag và thiết lập được tinh chỉnh thủ công (hand-tuned). Kết quả là, các đội lãng phí ngày càng nhiều thời gian để truy tìm những cấu hình sai (misconfiguration) khó phát hiện. Nếu một flag khiến GFS phản hồi tốt hơn với việc xử lý log lọt vào các template (mẫu) mặc định, thì các cell (ô) có nhiều file có thể hết bộ nhớ khi tải nặng. Những cấu hình sai gây bực mình và tốn thời gian len lỏi vào theo gần như mọi thay đổi cấu hình lớn.

Những shell script sáng tạo - dù mong manh - mà chúng tôi dùng để cấu hình cụm vừa không mở rộng được theo số người muốn thực hiện thay đổi, vừa không mở rộng được theo số lượng khổng lồ các hoán vị cụm (cluster permutation) cần được dựng. Những shell script này cũng thất bại trong việc giải quyết những mối lo ngại quan trọng hơn trước khi tuyên bố rằng một service đã sẵn sàng nhận traffic hướng khách hàng (customer-facing traffic), chẳng hạn như:

- Liệu tất cả các dependency của service đã sẵn có và được cấu hình đúng chưa?
- Liệu tất cả các cấu hình và gói có nhất quán với các deployment khác không?
- Liệu đội có thể xác nhận rằng mọi ngoại lệ cấu hình (configuration exception) đều là cố ý hay không?

Prodtest (Production Test) là một giải pháp tài tình cho những bất ngờ không mong muốn này. Chúng tôi đã mở rộng framework unit test (kiểm thử đơn vị) của Python để cho phép unit test các service trong thế giới thực. Những unit test này có các dependency, cho phép tạo thành một chuỗi test, và một thất bại ở một test sẽ nhanh chóng hủy bỏ (abort) cả chuỗi. Lấy bài test thể hiện trong Hình 7-1 làm ví dụ.

_(Hình 7-1: ProdTest cho DNS Service, minh họa cách một test thất bại làm hủy bỏ chuỗi các test tiếp theo)_

Prodtest của một đội nhất định được cung cấp tên cụm, và nó có thể kiểm chứng (validate) các service của đội đó trong cụm ấy. Những bổ sung về sau cho phép chúng tôi tạo ra một đồ thị (graph) của các unit test cùng trạng thái của chúng. Tính năng này cho phép một kỹ sư nhanh chóng thấy được liệu service của họ có được cấu hình đúng trên tất cả các cụm hay không, và nếu không thì tại sao. Đồ thị làm nổi bật bước thất bại, và unit test Python bị lỗi sẽ xuất ra một thông báo lỗi chi tiết hơn.

Bất cứ khi nào một đội gặp phải sự chậm trễ do cấu hình sai ngoài dự kiến của một đội khác, một bug (lỗi) có thể được tạo ra để mở rộng Prodtest của họ. Điều này đảm bảo rằng một vấn đề tương tự sẽ được phát hiện sớm hơn trong tương lai. Các SRE tự hào khi có thể đảm bảo với khách hàng của mình rằng tất cả các service - cả các service vừa được bật lẫn các service hiện có với cấu hình mới - sẽ phục vụ traffic production (production traffic) một cách đáng tin cậy.

Lần đầu tiên, các project manager (quản lý dự án) của chúng tôi có thể dự đoán được khi nào một cụm có thể "go live" (đi vào hoạt động), và có được sự thấu hiểu trọn vẹn về lý do tại sao mỗi cụm lại mất sáu tuần trở lên để đi từ trạng thái "sẵn sàng về mạng" (network-ready) đến trạng thái "phục vụ traffic trực tiếp" (serving live traffic). Bất thình lình, SRE nhận được một nhiệm vụ từ ban lãnh đạo cấp cao: Trong ba tháng nữa, năm cụm mới sẽ đạt trạng thái network-ready trong cùng một ngày. Hãy bật chúng lên trong vòng một tuần.

### Giải quyết sự không nhất quán một cách idempotent (Resolving Inconsistencies Idempotently)

"Bật cụm trong một tuần" (One Week Turnup) là một nhiệm vụ đáng sợ. Chúng tôi có hàng chục nghìn dòng shell script thuộc sở hữu của hàng chục đội. Chúng tôi có thể nhanh chóng cho biết một cụm bất kỳ chưa sẵn sàng đến mức nào, nhưng việc sửa nó có nghĩa là hàng chục đội sẽ phải tạo ra hàng trăm bug, và sau đó chúng tôi phải hy vọng rằng những bug này sẽ được sửa kịp thời.

Chúng tôi nhận ra rằng việc tiến hóa từ "unit test Python phát hiện cấu hình sai" sang "mã Python sửa cấu hình sai" có thể giúp chúng tôi khắc phục các vấn đề này nhanh hơn. Unit test đã biết được chúng tôi đang xem xét cụm nào và bài test cụ thể nào đang thất bại, nên chúng tôi ghép mỗi test với một bản sửa (fix). Nếu mỗi bản sửa được viết sao cho idempotent (lũy đẳng — chạy bao nhiêu lần cũng cho cùng một kết quả), và có thể giả định rằng tất cả các dependency đều đã được đáp ứng, thì việc giải quyết vấn đề lẽ ra phải dễ dàng - và an toàn - để xử lý. Việc yêu cầu các bản sửa phải idempotent có nghĩa là các đội có thể chạy "script sửa" (fix script) của họ mỗi 15 phút mà không sợ làm hỏng cấu hình của cụm. Nếu test của đội DNS bị chặn lại bởi việc đội Machine Database cấu hình một cụm mới, thì ngay khi cụm đó xuất hiện trong cơ sở dữ liệu, các test và bản sửa của đội DNS sẽ bắt đầu hoạt động.

> _**Giải thích:** idempotent (lũy đẳng) là tính chất mà một thao tác có thể được áp dụng lặp đi lặp lại nhiều lần mà vẫn cho ra cùng một kết quả như khi chỉ áp dụng một lần. Đây là tính chất tối quan trọng trong automation: vì script có thể chạy lặp lại (ví dụ mỗi 15 phút), nó phải đảm bảo không gây hại nếu trạng thái đã đúng — chỉ sửa khi cần và bỏ qua khi mọi thứ đã ổn._

Lấy bài test thể hiện trong Hình 7-2 làm ví dụ. Nếu `TestDnsMonitoringConfigExists` thất bại, như được minh họa, chúng tôi có thể gọi `FixDnsMonitoringCreateConfig`, hàm này lấy (scrape) cấu hình từ một cơ sở dữ liệu, rồi check (đưa) một file cấu hình khung sườn (skeleton configuration file) vào hệ thống quản lý phiên bản (revision control system) của chúng tôi. Sau đó `TestDnsMonitoringConfigExists` vượt qua khi thử lại, và bài test `TestDnsMonitoringConfigPushed` có thể được thử. Nếu test đó thất bại, bước `FixDnsMonitoringPushConfig` chạy. Nếu một bản sửa thất bại nhiều lần, automation giả định rằng bản sửa đã thất bại và dừng lại, thông báo cho người dùng.

Được trang bị những script này, một nhóm nhỏ các kỹ sư có thể đảm bảo rằng chúng tôi có thể đi từ "Mạng hoạt động, và các máy được liệt kê trong cơ sở dữ liệu" đến "Phục vụ 1% traffic của websearch và ads" chỉ trong một hoặc hai tuần. Vào thời điểm đó, điều này dường như là đỉnh cao của công nghệ automation.

Nhìn lại, cách tiếp cận này có khiếm khuyết sâu sắc; độ trễ (latency) giữa test, bản sửa, rồi đến một test thứ hai đã tạo ra những test chập chờn (flaky test) lúc thì chạy được lúc thì thất bại. Không phải tất cả các bản sửa đều idempotent một cách tự nhiên, nên một flaky test được theo sau bởi một bản sửa có thể khiến hệ thống rơi vào trạng thái không nhất quán (inconsistent state).

_(Hình 7-2: ProdTest cho DNS Service, minh họa rằng một test thất bại chỉ dẫn đến việc chạy một bản sửa duy nhất)_

### Khuynh hướng chuyên môn hóa (The Inclination to Specialize)

Các quy trình automation có thể khác nhau ở ba khía cạnh:

- Năng lực (Competence), tức là độ chính xác của chúng
- Latency (độ trễ), mức độ nhanh chóng mà tất cả các bước được thực thi khi được khởi động
- Mức độ liên quan (Relevance), hay tỷ lệ quy trình thực tế được automation bao phủ

Chúng tôi bắt đầu với một quy trình có năng lực rất cao (được duy trì và vận hành bởi các chủ sở hữu service), độ trễ cao (các chủ sở hữu service thực hiện quy trình trong thời gian rảnh hoặc giao cho các kỹ sư mới), và rất liên quan (các chủ sở hữu service biết khi nào thế giới thực thay đổi, và có thể sửa automation cho phù hợp).

Để giảm độ trễ của việc bật cụm (turnup latency), nhiều đội sở hữu service đã hướng dẫn cho một "đội turnup" (turnup team) duy nhất biết cần chạy automation nào. Đội turnup sử dụng ticket để bắt đầu mỗi giai đoạn trong quá trình turnup, để chúng tôi có thể theo dõi các tác vụ còn lại, và những tác vụ đó được giao cho ai. Nếu những tương tác giữa người với người liên quan đến các module automation diễn ra giữa những người trong cùng một phòng, thì việc bật cụm có thể diễn ra trong thời gian ngắn hơn nhiều. Cuối cùng, chúng tôi đã có một quy trình automation có năng lực, chính xác và kịp thời!

Nhưng trạng thái này không kéo dài được lâu. Thế giới thực thì hỗn loạn: phần mềm, cấu hình, dữ liệu, v.v. đều thay đổi, dẫn đến hơn một nghìn thay đổi riêng lẻ mỗi ngày đối với các hệ thống bị ảnh hưởng. Những người chịu ảnh hưởng nhiều nhất bởi các bug của automation không còn là chuyên gia trong lĩnh vực đó nữa, nên automation trở nên kém liên quan hơn (nghĩa là các bước mới bị bỏ sót) và kém năng lực hơn (các flag mới có thể đã khiến automation thất bại). Tuy nhiên, phải mất một thời gian thì sự sụt giảm chất lượng này mới ảnh hưởng đến tốc độ (velocity).

Mã automation, cũng giống như mã unit test, sẽ chết khi đội duy trì không ám ảnh với việc giữ cho mã đồng bộ với codebase mà nó bao phủ. Thế giới thay đổi xung quanh đoạn mã: đội DNS thêm các tùy chọn cấu hình mới, đội storage đổi tên gói của họ, và đội networking cần hỗ trợ các thiết bị mới.

Bằng cách giải phóng các đội vận hành service khỏi trách nhiệm duy trì và chạy mã automation của họ, chúng tôi đã tạo ra những động lực tổ chức (organizational incentive) xấu xí:

- Một đội mà nhiệm vụ chính là đẩy nhanh việc bật cụm hiện tại thì không có động lực để giảm technical debt của đội sở hữu service - những người sẽ vận hành service đó trong production về sau.
- Một đội không chạy automation thì không có động lực để xây dựng các hệ thống dễ tự động hóa.
- Một product manager mà lịch trình không bị ảnh hưởng bởi automation chất lượng kém thì sẽ luôn ưu tiên các tính năng mới hơn là sự đơn giản và automation.

Những công cụ hữu dụng nhất thường được viết bởi chính những người sử dụng chúng. Một lập luận tương tự cũng áp dụng cho lý do tại sao các đội phát triển sản phẩm (product development team) được lợi khi giữ ít nhất một phần nhận thức vận hành (operational awareness) về các hệ thống của họ trong production.

Việc bật cụm một lần nữa lại trở nên có độ trễ cao, thiếu chính xác và kém năng lực - tệ nhất trong mọi thế giới. Tuy nhiên, một mệnh lệnh về bảo mật (security mandate) không liên quan lại giúp chúng tôi thoát khỏi cái bẫy này. Phần lớn automation phân tán tại thời điểm đó dựa vào SSH. Điều này vụng về xét từ góc độ bảo mật, vì người ta phải có quyền root trên nhiều máy để chạy hầu hết các lệnh.

Nhận thức ngày càng tăng về các mối đe dọa bảo mật dai dẳng và tinh vi (advanced, persistent security threat) đã thúc đẩy chúng tôi giảm các đặc quyền (privilege) mà SRE được hưởng xuống mức tối thiểu tuyệt đối mà họ cần để làm công việc của mình. Chúng tôi phải thay thế việc sử dụng `sshd` bằng một Local Admin Daemon (tiến trình quản trị cục bộ) dựa trên RPC, có xác thực và điều khiển bằng ACL (danh sách kiểm soát truy cập), còn được gọi là Admin Server, vốn có quyền thực hiện những thay đổi cục bộ đó. Kết quả là, không ai có thể cài đặt hay sửa đổi một máy chủ mà không để lại dấu vết kiểm toán (audit trail). Các thay đổi đối với Local Admin Daemon và Package Repo (kho gói) đều bị ràng buộc bởi code review, khiến cho việc một người vượt quá thẩm quyền trở nên rất khó khăn; việc trao cho ai đó quyền cài đặt gói sẽ không cho phép họ xem các log đặt cùng vị trí (colocated log). Admin Server ghi lại bên gửi RPC (RPC requestor), mọi tham số, và kết quả của tất cả các RPC để tăng cường khả năng debug (gỡ lỗi) và kiểm toán bảo mật.

### Bật cụm theo hướng dịch vụ (Service-Oriented Cluster-Turnup)

Ở vòng lặp tiếp theo, các Admin Server trở thành một phần trong workflow (luồng công việc) của các đội service, vừa liên quan đến các Admin Server gắn với máy cụ thể (machine-specific) (để cài đặt gói và khởi động lại máy), vừa liên quan đến các Admin Server ở cấp cụm (cluster-level) (cho các hành động như rút cạn — drain — hoặc bật một service). Các SRE chuyển từ việc viết shell script trong thư mục home của mình sang việc xây dựng các RPC server được peer-review (đồng nghiệp rà soát) với các ACL chi tiết (fine-grained).

Về sau, sau khi nhận thức rằng các quy trình turnup phải thuộc sở hữu của các đội sở hữu service đã thực sự thấm nhuần, chúng tôi nhìn nhận đây là một cách để tiếp cận việc bật cụm như một bài toán Service-Oriented Architecture (SOA — kiến trúc hướng dịch vụ): các chủ sở hữu service sẽ chịu trách nhiệm tạo ra một Admin Server để xử lý các RPC bật/tắt cụm (cluster turnup/turndown RPC), được gửi đi bởi hệ thống vốn biết khi nào các cụm đã sẵn sàng. Đổi lại, mỗi đội sẽ cung cấp bản hợp đồng (contract — tức API) mà automation turnup cần, trong khi vẫn được tự do thay đổi phần triển khai (implementation) bên dưới. Khi một cụm đạt trạng thái "network-ready", automation gửi một RPC tới mỗi Admin Server có vai trò trong việc bật cụm đó.

Giờ đây chúng tôi đã có một quy trình có độ trễ thấp, có năng lực và chính xác; quan trọng nhất, quy trình này vẫn giữ được sức mạnh trong khi tốc độ thay đổi, số lượng đội, và số lượng service dường như tăng gấp đôi mỗi năm.

Như đã đề cập trước đó, sự tiến hóa của automation turnup của chúng tôi đã đi theo một lộ trình:

1. Hành động thủ công do người vận hành kích hoạt (không có automation)
2. Automation đặc thù theo hệ thống, do người vận hành viết
3. Automation tổng quát, được duy trì từ bên ngoài
4. Automation đặc thù theo hệ thống, được duy trì từ bên trong
5. Các hệ thống tự trị (autonomous system) không cần sự can thiệp của con người

Mặc dù về cơ bản sự tiến hóa này đã là một thành công, nhưng case study (nghiên cứu tình huống) về Borg lại minh họa một cách nghĩ khác mà chúng tôi đã dần tiếp cận đối với bài toán automation.



## Borg: Sự ra đời của Warehouse-Scale Computer (máy tính quy mô nhà kho)

Một cách khác để hiểu sự phát triển trong thái độ của chúng tôi đối với automation (tự động hóa), cũng như khi nào và ở đâu thì automation được triển khai tốt nhất, là xem xét lịch sử phát triển của các hệ thống quản lý cluster (cụm máy) của chúng tôi.[^6] Giống như MySQL on Borg, vốn đã chứng minh sự thành công của việc chuyển các thao tác thủ công thành tự động, và quy trình cluster turnup (khởi tạo cluster), vốn đã cho thấy mặt trái của việc không suy nghĩ đủ kỹ về nơi nào và cách nào automation được triển khai, thì việc phát triển hệ thống quản lý cluster cũng rốt cuộc đã chứng minh thêm một bài học nữa về cách thức automation nên được thực hiện. Giống như hai ví dụ trước, một thứ gì đó khá tinh vi đã được tạo ra như là kết quả cuối cùng của quá trình tiến hóa liên tục từ những khởi đầu đơn giản hơn.

Các cluster của Google ban đầu được triển khai khá giống với những mạng nhỏ của mọi người vào thời đó: các rack máy (giá chứa máy) với những mục đích cụ thể và cấu hình không đồng nhất. Các kỹ sư sẽ đăng nhập vào một máy "master" (máy chủ điều khiển) nổi tiếng nào đó để thực hiện các tác vụ quản trị; các binary "golden" (bản nhị phân chuẩn) và cấu hình nằm trên các máy master này. Vì chúng tôi chỉ có một nhà cung cấp colo (cơ sở đặt máy chủ — colocation), nên hầu hết logic đặt tên đều ngầm giả định vị trí đó. Khi production (môi trường vận hành thực) phát triển, và chúng tôi bắt đầu sử dụng nhiều cluster, các domain (tên cluster) khác nhau xuất hiện. Việc có một tệp mô tả mỗi máy làm gì trở nên cần thiết, tệp này nhóm các máy lại theo một chiến lược đặt tên lỏng lẻo nào đó. Tệp mô tả này, kết hợp với thứ tương đương như một công cụ parallel SSH (SSH song song), cho phép chúng tôi (ví dụ) khởi động lại tất cả các máy search trong một lần. Vào khoảng thời gian này, người ta thường nhận được những ticket kiểu như "search đã xong với máy x1, crawl có thể lấy máy đó bây giờ."

Quá trình phát triển automation bắt đầu. Ban đầu automation bao gồm các script Python đơn giản cho các thao tác như sau:

- Service management (quản lý dịch vụ): giữ cho các dịch vụ tiếp tục chạy (ví dụ, khởi động lại sau khi gặp segfault)
- Theo dõi xem dịch vụ nào được cho là phải chạy trên máy nào
- Phân tích thông điệp log: SSH vào từng máy và tìm kiếm các regexp (biểu thức chính quy)

Automation rốt cuộc biến đổi thành một cơ sở dữ liệu đúng nghĩa để theo dõi trạng thái máy, và cũng tích hợp các công cụ monitoring (giám sát) tinh vi hơn. Với tập hợp gộp lại của những gì automation cung cấp, giờ đây chúng tôi có thể tự động quản lý phần lớn vòng đời của các máy: nhận biết khi nào máy bị hỏng, gỡ bỏ các dịch vụ, gửi chúng đi sửa chữa, và khôi phục cấu hình khi chúng quay về sau khi sửa.

Nhưng nếu lùi lại một bước, automation này tuy hữu ích nhưng lại bị giới hạn sâu sắc, do thực tế là các abstraction (lớp trừu tượng) của hệ thống bị trói buộc một cách dai dẳng vào các máy vật lý. Chúng tôi cần một cách tiếp cận mới, và thế là Borg [Ver15] ra đời: một hệ thống tách rời khỏi cách gán host/port/job tương đối tĩnh của thế giới trước đó, hướng tới việc xem một tập hợp máy như một biển tài nguyên được quản lý. Điều cốt lõi dẫn tới thành công của nó — và cả ý niệm về nó — là quan niệm biến việc quản lý cluster thành một thực thể mà ta có thể gửi các API call (lệnh gọi API) tới một bộ điều phối trung tâm nào đó. Điều này giải phóng thêm những chiều kích về hiệu quả, tính linh hoạt, và reliability (độ tin cậy): không giống mô hình "sở hữu" máy trước đây, Borg có thể cho phép các máy lập lịch, ví dụ, các tác vụ batch (xử lý theo lô) và các tác vụ phục vụ người dùng trên cùng một máy.

> _**Giải thích:** Đây là bước nhảy về abstraction quan trọng nhất. Thay vì kỹ sư phải nghĩ "job A chạy trên máy số 5, cổng 8080", họ chỉ cần khai báo "tôi cần chạy job A với chừng này CPU/RAM" và để Borg tự quyết định đặt nó ở đâu trong cả "biển" máy. Nhờ đó cùng một máy vật lý có thể vừa chạy tác vụ batch chạy ngầm (ví dụ xử lý log đêm) vừa chạy tác vụ phục vụ người dùng (ví dụ trả kết quả tìm kiếm), tận dụng tài nguyên tối đa — điều bất khả thi với mô hình mỗi máy có một "chủ sở hữu" cố định._

Chức năng này rốt cuộc dẫn tới việc nâng cấp hệ điều hành liên tục và tự động với một lượng nỗ lực constant[^7] rất nhỏ — nỗ lực không tăng theo tổng quy mô của các đợt triển khai production. Những sai lệch nhỏ trong trạng thái máy giờ đây được tự động sửa chữa; tình trạng hỏng hóc và việc quản lý vòng đời về cơ bản là no-op (thao tác rỗng, không cần làm gì) đối với SRE tại thời điểm này. Hàng nghìn máy được sinh ra, chết đi, và đi sửa chữa mỗi ngày mà không cần nỗ lực nào của SRE. Để nhắc lại lời của Ben Treynor Sloss: bằng cách tiếp cận theo hướng rằng đây là một bài toán phần mềm, automation ban đầu đã mua cho chúng tôi đủ thời gian để biến việc quản lý cluster thành một thứ gì đó tự trị (autonomous), trái ngược với chỉ tự động (automated). Chúng tôi đạt được mục tiêu này bằng cách mang các ý tưởng liên quan đến phân phối dữ liệu, API, kiến trúc hub-and-spoke (trục và nan hoa), và việc phát triển phần mềm hệ phân tán kinh điển áp dụng vào lĩnh vực quản lý hạ tầng.

> _**Giải thích:** Ở đây tác giả phân biệt hai cấp độ: "automated" là máy móc làm thay con người một thao tác con người vẫn nắm rõ; "autonomous" (tự trị) là hệ thống tự vận hành, tự ra quyết định mà về cơ bản không cần con người can thiệp ở mức thao tác. Kiến trúc "hub-and-spoke" là mô hình một trung tâm điều phối (hub) kết nối tới nhiều thành phần (spoke) — chính là vai trò của bộ điều phối trung tâm trong Borg._

Một sự loại suy thú vị có thể thực hiện ở đây: chúng ta có thể tạo một ánh xạ trực tiếp giữa trường hợp một máy đơn lẻ và việc phát triển các abstraction quản lý cluster. Theo cách nhìn này, việc lập lịch lại (rescheduling) trên một máy khác trông rất giống một tiến trình chuyển từ CPU này sang CPU khác: tất nhiên, những tài nguyên tính toán đó tình cờ lại nằm ở đầu kia của một liên kết mạng, nhưng điều đó thực sự quan trọng đến mức nào? Suy nghĩ theo những thuật ngữ này, rescheduling trông giống như một tính năng nội tại của hệ thống hơn là thứ mà người ta sẽ "tự động hóa" — dù sao thì con người cũng không thể phản ứng đủ nhanh. Tương tự trong trường hợp cluster turnup: theo ẩn dụ này, cluster turnup chỉ đơn giản là dung lượng có thể lập lịch được tăng thêm, hơi giống việc thêm đĩa hay RAM vào một máy tính đơn lẻ. Tuy nhiên, một máy tính một-node nói chung không được kỳ vọng là sẽ tiếp tục hoạt động khi một số lượng lớn linh kiện hỏng. Còn máy tính toàn cục (global computer) thì có — nó phải tự sửa chữa (self-repairing) để vận hành được một khi vượt qua một kích thước nhất định, do số lượng lớn các sự cố hỏng hóc xảy ra mỗi giây về cơ bản là được bảo đảm về mặt thống kê. Điều này hàm ý rằng khi chúng ta đưa các hệ thống đi lên trong thứ bậc từ chỗ được kích hoạt thủ công, đến chỗ được kích hoạt tự động, đến chỗ tự trị, thì cần phải có một năng lực tự nội quan (self-introspection) nào đó để sống sót.

## Reliability Là Tính Năng Nền Tảng (Reliability Is the Fundamental Feature)

Tất nhiên, để troubleshooting (xử lý sự cố) hiệu quả, các chi tiết về vận hành nội bộ mà sự nội quan dựa vào cũng cần phải được phơi bày ra cho những con người đang quản lý toàn bộ hệ thống. Những cuộc thảo luận tương tự về tác động của automation trong lĩnh vực phi máy tính — ví dụ, trong lĩnh vực bay của máy bay[^8] hay các ứng dụng công nghiệp — thường chỉ ra mặt trái của automation có hiệu quả cao:[^9] những người vận hành (human operators) ngày càng dần bị tước đi sự tiếp xúc trực tiếp hữu ích với hệ thống khi automation bao phủ ngày càng nhiều hoạt động hằng ngày theo thời gian. Rồi tất yếu, một tình huống nảy sinh trong đó automation thất bại, và những con người giờ đây không còn khả năng vận hành thành công hệ thống nữa.

Sự nhanh nhạy trong các phản ứng của họ đã mất đi do thiếu thực hành, và các mô hình tư duy (mental model) của họ về việc hệ thống nên làm gì không còn phản ánh đúng thực tế hệ thống đang làm gì nữa.[^10] Tình huống này nảy sinh nhiều hơn khi hệ thống là phi-tự-trị (nonautonomous) — tức là, khi automation thay thế các thao tác thủ công, và các thao tác thủ công được giả định là luôn có thể thực hiện được và sẵn có hệt như trước đây. Đáng buồn thay, theo thời gian, điều này rốt cuộc trở nên sai: những thao tác thủ công đó không phải lúc nào cũng thực hiện được vì chức năng cho phép chúng không còn tồn tại nữa.

Chúng tôi, cũng vậy, đã trải qua những tình huống mà automation đã gây hại một cách chủ động trong một số dịp — xem "Automation: Tạo Điều Kiện Cho Thất Bại Ở Quy Mô Lớn" ở trang 85 — nhưng theo kinh nghiệm của Google, có nhiều hệ thống hơn mà với chúng automation hay hành vi tự trị không còn là những thứ thêm vào tùy chọn nữa. Khi bạn mở rộng quy mô, tất nhiên đây là điều đương nhiên, nhưng vẫn có những lập luận mạnh mẽ ủng hộ hành vi tự trị hơn của các hệ thống bất kể kích thước. Reliability là tính năng nền tảng, và hành vi tự trị, có khả năng phục hồi (resilient) là một cách hữu ích để đạt được điều đó.

## Khuyến nghị (Recommendations)

Bạn có thể đọc các ví dụ trong chương này và quyết định rằng bạn cần phải đạt quy mô cỡ Google thì mới có bất cứ việc gì liên quan đến automation. Điều này không đúng, vì hai lý do: automation đem lại nhiều hơn là chỉ tiết kiệm thời gian, nên nó đáng được triển khai trong nhiều trường hợp hơn so với những gì một phép tính đơn giản về thời gian bỏ ra so với thời gian tiết kiệm được có thể gợi ý. Nhưng cách tiếp cận có đòn bẩy cao nhất thực ra lại diễn ra ở giai đoạn thiết kế: việc ship (phát hành) và lặp lại (iterate) nhanh có thể cho phép bạn triển khai chức năng nhanh hơn, nhưng hiếm khi tạo ra một hệ thống có khả năng phục hồi. Vận hành tự trị rất khó để cơi nới vào một cách thuyết phục cho các hệ thống đủ lớn, nhưng các thực hành tốt tiêu chuẩn trong software engineering (kỹ thuật phần mềm) sẽ giúp ích đáng kể: có các hệ thống con được tách rời (decoupled subsystems), giới thiệu các API, giảm thiểu side effect (tác dụng phụ), v.v.

> Automation: Tạo Điều Kiện Cho Thất Bại Ở Quy Mô Lớn (Automation: Enabling Failure at Scale)
>
> Google vận hành hơn một tá datacenter lớn của riêng mình, nhưng chúng tôi cũng phụ thuộc vào các máy trong nhiều cơ sở colocation của bên thứ ba (hay "colo"). Các máy của chúng tôi tại những colo này được dùng để kết thúc (terminate) hầu hết các kết nối đến, hoặc làm cache cho Content Delivery Network (mạng phân phối nội dung — CDN) của chính chúng tôi, nhằm giảm latency (độ trễ) cho người dùng cuối. Tại bất kỳ thời điểm nào, một số rack trong số này đang được cài đặt hoặc gỡ bỏ (decommission); cả hai quy trình này phần lớn đều được tự động hóa. Một bước trong quá trình decommission liên quan đến việc ghi đè toàn bộ nội dung đĩa của tất cả các máy trong rack, sau đó một hệ thống độc lập sẽ xác minh việc xóa đã thành công. Chúng tôi gọi quy trình này là "Diskerase."
>
> Ngày xửa ngày xưa, automation phụ trách việc decommission một rack cụ thể đã thất bại, nhưng chỉ sau khi bước Diskerase đã hoàn tất thành công. Sau đó, quy trình decommission được khởi động lại từ đầu, để debug (gỡ lỗi) sự cố. Trong lần lặp đó, khi cố gửi tập hợp các máy trong rack tới Diskerase, automation đã xác định rằng tập hợp các máy vẫn còn cần được Diskerase là (đúng đắn) rỗng. Đáng tiếc, tập rỗng lại được dùng làm một giá trị đặc biệt, được diễn giải có nghĩa là "tất cả mọi thứ." Điều này có nghĩa là automation đã gửi gần như toàn bộ các máy mà chúng tôi có trong tất cả các colo tới Diskerase.
>
> Chỉ trong vài phút, Diskerase có hiệu quả cao đã xóa sạch đĩa trên tất cả các máy trong CDN của chúng tôi, và các máy không còn khả năng kết thúc các kết nối từ người dùng (hay làm bất cứ điều gì hữu ích khác) nữa. Chúng tôi vẫn có thể phục vụ tất cả người dùng từ các datacenter của riêng mình, và sau vài phút thì hiệu ứng duy nhất thấy được từ bên ngoài là một mức tăng nhẹ về latency. Theo những gì chúng tôi có thể nhận biết, rất ít người dùng để ý đến vấn đề này, nhờ vào việc capacity planning (hoạch định dung lượng) tốt (ít nhất thì chúng tôi đã làm đúng điều đó!). Trong khi đó, chúng tôi đã dành phần lớn thời gian của hai ngày để cài đặt lại các máy trong những rack colo bị ảnh hưởng; rồi chúng tôi dành những tuần sau đó để rà soát (audit) và thêm nhiều kiểm tra hợp lý (sanity check) hơn — bao gồm cả rate limiting (giới hạn tốc độ) — vào automation của mình, và làm cho workflow decommission của chúng tôi trở nên idempotent (bất biến khi lặp lại).

[^6]: Chúng tôi đã nén lại và đơn giản hóa lịch sử này để giúp việc hiểu được dễ dàng hơn.

[^7]: Theo nghĩa là một con số nhỏ, không thay đổi.

[^8]: Xem, ví dụ, https://en.wikipedia.org/wiki/Air_France_Flight_447.

[^9]: Xem, ví dụ, [Bai83] và [Sar97].

[^10]: Đây lại là một lý do tốt nữa để tổ chức diễn tập thực hành thường xuyên; xem "Disaster Role Playing" (Đóng vai thảm họa) ở trang 401.



