# Part I — Foundations of Data Systems (Nền tảng của các Hệ thống Dữ liệu)

Bốn chương đầu tiên đi qua những ý tưởng nền tảng áp dụng cho mọi data system (hệ thống dữ liệu), dù chạy trên một máy đơn lẻ hay phân tán trên một cụm (cluster) gồm nhiều máy:

1. Chương 1 giới thiệu thuật ngữ và cách tiếp cận mà chúng ta sẽ dùng xuyên suốt cuốn sách này. Nó xem xét những gì chúng ta thực sự muốn nói qua các từ như reliability (độ tin cậy), scalability (khả năng mở rộng), và maintainability (khả năng bảo trì), và cách chúng ta có thể cố gắng đạt được những mục tiêu này.
2. Chương 2 so sánh một số data model (mô hình dữ liệu) và ngôn ngữ truy vấn khác nhau — yếu tố phân biệt dễ thấy nhất giữa các cơ sở dữ liệu (database) dưới góc nhìn của một lập trình viên. Chúng ta sẽ thấy các mô hình khác nhau phù hợp với những tình huống khác nhau như thế nào.
3. Chương 3 chuyển sang phần bên trong của các storage engine (công cụ lưu trữ) và xem các cơ sở dữ liệu bố trí dữ liệu trên đĩa ra sao. Các storage engine khác nhau được tối ưu cho những workload (khối lượng công việc) khác nhau, và việc chọn đúng công cụ có thể có ảnh hưởng rất lớn đến hiệu năng.
4. Chương 4 so sánh các định dạng khác nhau cho việc mã hóa dữ liệu (data encoding, tức serialization — tuần tự hóa) và đặc biệt xem xét chúng hoạt động ra sao trong một môi trường nơi các yêu cầu của ứng dụng thay đổi và schema (lược đồ) cần phải thích nghi theo thời gian.

Sau đó, Phần II sẽ chuyển sang những vấn đề riêng của các distributed data system (hệ thống dữ liệu phân tán).

# Chapter 1 — Reliable, Scalable, and Maintainable Applications (Ứng dụng Tin cậy, Khả mở rộng và Dễ bảo trì)

> Bản dịch tiếng Việt sách **"Designing Data-Intensive Applications"** (Martin Kleppmann, O'Reilly 2017). Dịch **đầy đủ, không lược bỏ** (đã qua bước verify đối chiếu); giữ nguyên thuật ngữ chuyên ngành tiếng Anh, kèm giải thích _in nghiêng_ ở những chỗ khó. Phần References được lược bỏ. Dùng cho mục đích học cá nhân.

> Internet đã được làm tốt đến mức hầu hết mọi người nghĩ về nó như một tài nguyên thiên nhiên giống như Thái Bình Dương, chứ không phải như một thứ do con người tạo ra. Lần gần đây nhất mà một công nghệ với quy mô như vậy lại ít lỗi đến thế là khi nào?
>
> — Alan Kay, trong cuộc phỏng vấn với Dr Dobb's Journal (2012)

Nhiều ứng dụng ngày nay là data-intensive (thâm dụng dữ liệu), trái ngược với compute-intensive (thâm dụng tính toán). Sức mạnh CPU thô hiếm khi là yếu tố giới hạn đối với các ứng dụng này — những vấn đề lớn hơn thường là khối lượng dữ liệu, độ phức tạp của dữ liệu, và tốc độ mà nó đang thay đổi.

Một ứng dụng data-intensive điển hình được xây dựng từ các khối dựng tiêu chuẩn (standard building blocks) cung cấp những chức năng thường cần đến. Ví dụ, nhiều ứng dụng cần:

- Lưu trữ dữ liệu để chính chúng, hoặc một ứng dụng khác, có thể tìm lại nó sau này (cơ sở dữ liệu — databases)
- Ghi nhớ kết quả của một thao tác tốn kém, để tăng tốc các lần đọc (bộ đệm — caches)
- Cho phép người dùng tìm kiếm dữ liệu theo từ khóa hoặc lọc nó theo nhiều cách khác nhau (chỉ mục tìm kiếm — search indexes)
- Gửi một thông điệp tới một tiến trình khác, để được xử lý bất đồng bộ (xử lý luồng — stream processing)
- Định kỳ xử lý (crunch) một lượng lớn dữ liệu đã tích lũy (xử lý lô — batch processing)

Nếu điều đó nghe có vẻ hiển nhiên đến mức nhàm chán, thì đó chỉ là vì các data system này là một sự trừu tượng hóa (abstraction) thành công đến vậy: chúng ta dùng chúng mọi lúc mà không suy nghĩ quá nhiều. Khi xây dựng một ứng dụng, hầu hết các kỹ sư sẽ không bao giờ mơ tới việc viết một storage engine mới từ đầu, bởi vì các cơ sở dữ liệu là một công cụ hoàn toàn tốt cho công việc này.

Nhưng thực tế không đơn giản như vậy. Có rất nhiều hệ thống cơ sở dữ liệu với những đặc tính khác nhau, bởi vì các ứng dụng khác nhau có những yêu cầu khác nhau. Có nhiều cách tiếp cận khác nhau đối với việc caching, một số cách xây dựng search index, v.v. Khi xây dựng một ứng dụng, chúng ta vẫn cần phải tìm ra những công cụ nào và những cách tiếp cận nào là phù hợp nhất cho nhiệm vụ trước mắt. Và có thể sẽ khó khăn khi kết hợp các công cụ lại khi bạn cần làm một việc gì đó mà một công cụ đơn lẻ không thể tự mình làm được.

Cuốn sách này là một hành trình đi qua cả các nguyên lý lẫn các khía cạnh thực tiễn của các data system, và cách bạn có thể dùng chúng để xây dựng các ứng dụng data-intensive. Chúng ta sẽ khám phá những điểm chung giữa các công cụ khác nhau, điều gì phân biệt chúng, và chúng đạt được các đặc tính của mình bằng cách nào.

Trong chương này, chúng ta sẽ bắt đầu bằng việc khám phá những điều cơ bản về thứ mà chúng ta đang cố gắng đạt được: các data system reliable (tin cậy), scalable (có khả năng mở rộng), và maintainable (có khả năng bảo trì). Chúng ta sẽ làm rõ những điều đó có nghĩa là gì, phác thảo một số cách suy nghĩ về chúng, và đi qua những kiến thức cơ bản mà chúng ta sẽ cần cho các chương sau. Trong các chương tiếp theo, chúng ta sẽ tiếp tục đi từng lớp một, xem xét những quyết định thiết kế khác nhau cần được cân nhắc khi làm việc trên một ứng dụng data-intensive.

## Thinking About Data Systems (Suy nghĩ về các Hệ thống Dữ liệu)

Chúng ta thường nghĩ về cơ sở dữ liệu, hàng đợi (queue), bộ đệm (cache), v.v. như những loại công cụ rất khác nhau. Mặc dù một cơ sở dữ liệu và một message queue (hàng đợi thông điệp) có một số điểm tương đồng bề ngoài — cả hai đều lưu trữ dữ liệu trong một khoảng thời gian — chúng có những access pattern (mẫu truy cập) rất khác nhau, điều đó có nghĩa là những đặc tính hiệu năng khác nhau, và do đó có những cách hiện thực (implementation) rất khác nhau.

Vậy tại sao chúng ta lại nên gộp tất cả chúng lại với nhau dưới một thuật ngữ ô (umbrella term) như data systems? Nhiều công cụ mới cho việc lưu trữ và xử lý dữ liệu đã xuất hiện trong những năm gần đây. Chúng được tối ưu cho nhiều use case (trường hợp sử dụng) khác nhau, và chúng không còn khớp một cách gọn gàng vào các loại truyền thống nữa [1]. Ví dụ, có các kho dữ liệu (datastore) cũng được dùng làm message queue (Redis), và có các message queue với những đảm bảo về độ bền (durability) giống như cơ sở dữ liệu (Apache Kafka). Ranh giới giữa các loại đang dần trở nên mờ nhạt.

Thứ hai, ngày càng có nhiều ứng dụng hiện nay có những yêu cầu khắt khe hoặc đa dạng đến mức một công cụ đơn lẻ không còn có thể đáp ứng tất cả các nhu cầu xử lý và lưu trữ dữ liệu của nó nữa. Thay vào đó, công việc được chia nhỏ thành các tác vụ mà mỗi tác vụ có thể được thực hiện một cách hiệu quả trên một công cụ đơn lẻ, và những công cụ khác nhau đó được khâu nối (stitch together) với nhau bằng mã ứng dụng (application code).

Ví dụ, nếu bạn có một lớp caching được quản lý bởi ứng dụng (dùng Memcached hoặc tương tự), hoặc một máy chủ tìm kiếm toàn văn (full-text search server, chẳng hạn như Elasticsearch hoặc Solr) tách biệt khỏi cơ sở dữ liệu chính của bạn, thì thông thường trách nhiệm của mã ứng dụng là giữ cho các cache và index đó đồng bộ với cơ sở dữ liệu chính. Hình 1-1 cho thấy một cái nhìn thoáng qua về việc này có thể trông như thế nào (chúng ta sẽ đi vào chi tiết trong các chương sau).

_(Hình 1-1: Sơ đồ một kiến trúc khả dĩ cho data system, trong đó yêu cầu của client đi qua mã ứng dụng; mã ứng dụng đọc/ghi cơ sở dữ liệu chính, cập nhật cache (ví dụ Memcached) và search index (ví dụ Elasticsearch), gửi các sự kiện ghi vào message queue để các worker bất đồng bộ xử lý, và trả kết quả phản hồi về cho client.)_

Hình 1-1. Một kiến trúc khả dĩ cho một data system kết hợp nhiều thành phần.

Khi bạn kết hợp nhiều công cụ lại với nhau để cung cấp một dịch vụ, giao diện của dịch vụ — hay giao diện lập trình ứng dụng (application programming interface, API) — thường che giấu những chi tiết hiện thực đó khỏi các client. Giờ đây về cơ bản bạn đã tạo ra một data system mới, chuyên dụng, từ những thành phần nhỏ hơn, đa dụng. Data system tổng hợp (composite) của bạn có thể cung cấp những đảm bảo nhất định: ví dụ, rằng cache sẽ được làm mất hiệu lực (invalidate) hoặc cập nhật một cách chính xác khi có ghi, để các client bên ngoài thấy được những kết quả nhất quán (consistent). Giờ đây bạn không chỉ là một nhà phát triển ứng dụng (application developer), mà còn là một người thiết kế data system (data system designer).

Nếu bạn đang thiết kế một data system hoặc dịch vụ, rất nhiều câu hỏi hóc búa sẽ nảy sinh. Làm thế nào để bạn đảm bảo rằng dữ liệu vẫn đúng đắn và đầy đủ, ngay cả khi mọi thứ trở nên trục trặc bên trong? Làm thế nào để bạn cung cấp hiệu năng tốt một cách nhất quán cho các client, ngay cả khi các phần của hệ thống của bạn bị suy giảm (degraded)? Làm thế nào để bạn scale (mở rộng) nhằm xử lý một sự gia tăng về load (tải)? Một API tốt cho dịch vụ trông như thế nào?

Có nhiều yếu tố có thể ảnh hưởng đến việc thiết kế một data system, bao gồm các kỹ năng và kinh nghiệm của những người liên quan, các phụ thuộc vào hệ thống cũ (legacy system), khung thời gian cho việc bàn giao, mức độ chịu đựng của tổ chức của bạn đối với các loại rủi ro khác nhau, các ràng buộc pháp lý, v.v. Những yếu tố đó phụ thuộc rất nhiều vào tình huống.

Trong cuốn sách này, chúng ta tập trung vào ba mối quan tâm quan trọng trong hầu hết các hệ thống phần mềm:

### Reliability (Độ tin cậy)

Hệ thống nên tiếp tục hoạt động một cách đúng đắn (thực hiện đúng chức năng ở mức hiệu năng mong muốn) ngay cả khi đối mặt với nghịch cảnh (các fault — lỗi — về phần cứng hoặc phần mềm, và thậm chí cả lỗi do con người). Xem mục "Reliability" ở trang 6.

### Scalability (Khả năng mở rộng)

Khi hệ thống phát triển (về khối lượng dữ liệu, khối lượng lưu lượng, hoặc độ phức tạp), nên có những cách hợp lý để đối phó với sự tăng trưởng đó. Xem mục "Scalability" ở trang 10.

### Maintainability (Khả năng bảo trì)

Theo thời gian, nhiều người khác nhau sẽ làm việc trên hệ thống (kỹ thuật và vận hành — engineering and operations, vừa duy trì hành vi hiện tại vừa điều chỉnh hệ thống cho các use case mới), và tất cả họ đều nên có thể làm việc trên đó một cách hiệu quả. Xem mục "Maintainability" ở trang 18.

Những từ này thường được dùng lung tung mà không có một sự hiểu biết rõ ràng về ý nghĩa của chúng. Vì lợi ích của một lối kỹ thuật có suy nghĩ thấu đáo, chúng ta sẽ dành phần còn lại của chương này để khám phá những cách suy nghĩ về reliability, scalability, và maintainability. Sau đó, trong các chương tiếp theo, chúng ta sẽ xem xét những kỹ thuật, kiến trúc, và thuật toán khác nhau được dùng để đạt được những mục tiêu đó.


## Reliability (Độ tin cậy)

Mọi người đều có một ý niệm trực giác về việc một thứ gì đó là đáng tin cậy (reliable) hay không đáng tin cậy (unreliable). Đối với phần mềm, những kỳ vọng điển hình bao gồm:

- Ứng dụng thực hiện đúng chức năng mà người dùng mong đợi.
- Nó có thể chịu được việc người dùng phạm sai lầm hoặc sử dụng phần mềm theo những cách bất ngờ.
- Hiệu năng của nó đủ tốt cho trường hợp sử dụng (use case) yêu cầu, dưới mức load (tải) và khối lượng dữ liệu được kỳ vọng.
- Hệ thống ngăn chặn mọi truy cập trái phép và lạm dụng.

Nếu tất cả những điều đó gộp lại có nghĩa là "hoạt động đúng đắn", thì ta có thể hiểu reliability (độ tin cậy) một cách đại khái là "tiếp tục hoạt động đúng đắn, ngay cả khi mọi thứ trở nên trục trặc".

Những thứ có thể trở nên trục trặc được gọi là fault (lỗi/sai sót), và những hệ thống dự liệu trước các fault và có thể xử lý được chúng thì được gọi là fault-tolerant (chịu lỗi) hay resilient (có sức bền/dẻo dai). Thuật ngữ đầu tiên hơi gây hiểu lầm một chút: nó gợi ý rằng ta có thể làm cho một hệ thống chịu được mọi loại fault có thể xảy ra, điều mà trong thực tế là không khả thi. Nếu toàn bộ hành tinh Trái Đất (và mọi máy chủ trên đó) bị một hố đen nuốt chửng, thì để chịu được fault đó sẽ cần phải đặt web hosting ngoài không gian vũ trụ — chúc may mắn với việc duyệt được khoản ngân sách đó. Vậy nên chỉ có ý nghĩa khi nói về việc chịu được những loại fault nhất định.

Lưu ý rằng một fault không giống với một failure (hỏng hóc/sự cố) [2]. Một fault thường được định nghĩa là một thành phần (component) của hệ thống đi chệch khỏi đặc tả (spec) của nó, trong khi một failure là khi hệ thống xét như một tổng thể ngừng cung cấp dịch vụ được yêu cầu cho người dùng. Không thể giảm xác suất của một fault xuống bằng không; do đó thông thường tốt nhất là thiết kế các cơ chế fault-tolerance (chịu lỗi) nhằm ngăn các fault gây ra failure. Trong cuốn sách này chúng ta sẽ đề cập đến một số kỹ thuật để xây dựng các hệ thống đáng tin cậy từ những bộ phận không đáng tin cậy.

Trái với trực giác, trong những hệ thống fault-tolerant như vậy, việc chủ động làm tăng tỉ lệ fault bằng cách kích hoạt chúng một cách có chủ đích lại có thể hợp lý — ví dụ, bằng cách ngẫu nhiên giết (kill) các tiến trình (process) riêng lẻ mà không báo trước. Nhiều bug nghiêm trọng thực ra là do xử lý lỗi (error handling) kém [3]; bằng cách cố ý gây ra fault, bạn đảm bảo rằng bộ máy fault-tolerance được vận hành và kiểm thử liên tục, điều này có thể làm tăng sự tự tin của bạn rằng các fault sẽ được xử lý đúng đắn khi chúng xảy ra một cách tự nhiên. Netflix Chaos Monkey [4] là một ví dụ cho cách tiếp cận này.

Mặc dù nhìn chung ta ưa chuộng việc chịu (tolerating) các fault hơn là ngăn chặn (preventing) các fault, vẫn có những trường hợp mà phòng bệnh tốt hơn chữa bệnh (ví dụ, vì không tồn tại cách chữa nào cả). Đây là trường hợp đối với các vấn đề bảo mật (security), chẳng hạn: nếu một kẻ tấn công đã xâm nhập một hệ thống và giành được quyền truy cập vào dữ liệu nhạy cảm, thì sự kiện đó không thể bị đảo ngược. Tuy nhiên, cuốn sách này chủ yếu xử lý các loại fault có thể chữa được, như được mô tả trong các phần sau.

### Hardware Faults (Lỗi phần cứng)

Khi nghĩ về các nguyên nhân gây failure của hệ thống, hardware faults (lỗi phần cứng) nhanh chóng hiện lên trong đầu. Ổ cứng hỏng, RAM trở nên lỗi, lưới điện bị mất điện, ai đó rút nhầm dây cáp mạng. Bất kỳ ai từng làm việc với các trung tâm dữ liệu (datacenter) lớn đều có thể cho bạn biết rằng những chuyện này xảy ra suốt khi bạn có nhiều máy.

Ổ cứng được báo cáo là có thời gian trung bình đến khi hỏng (mean time to failure — MTTF) khoảng 10 đến 50 năm [5, 6]. Như vậy, trên một cụm lưu trữ (storage cluster) có 10.000 ổ đĩa, ta nên kỳ vọng trung bình một ổ đĩa chết mỗi ngày.

Phản ứng đầu tiên của chúng ta thường là thêm dư thừa (redundancy) vào từng thành phần phần cứng riêng lẻ nhằm giảm tỉ lệ failure của hệ thống. Các ổ đĩa có thể được cấu hình theo kiểu RAID, các máy chủ có thể có nguồn điện kép (dual power supplies) và CPU có thể tráo nóng (hot-swappable), và các datacenter có thể có pin và máy phát điện diesel để dự phòng nguồn. Khi một thành phần chết, thành phần dư thừa có thể thế chỗ nó trong khi thành phần bị hỏng được thay thế. Cách tiếp cận này không thể hoàn toàn ngăn chặn các vấn đề phần cứng gây ra failure, nhưng nó được hiểu rõ và thường có thể giữ cho một cỗ máy chạy liên tục trong nhiều năm.

Cho đến gần đây, sự dư thừa của các thành phần phần cứng là đủ cho hầu hết các ứng dụng, vì nó làm cho failure toàn bộ của một cỗ máy đơn lẻ trở nên khá hiếm. Miễn là bạn có thể khôi phục một bản backup (sao lưu) lên một cỗ máy mới khá nhanh chóng, thì thời gian ngừng hoạt động (downtime) trong trường hợp failure không phải là thảm họa đối với hầu hết các ứng dụng. Như vậy, sự dư thừa đa máy (multi-machine redundancy) chỉ được yêu cầu bởi một số ít ứng dụng mà tính sẵn sàng cao (high availability) là tuyệt đối thiết yếu.

Tuy nhiên, khi khối lượng dữ liệu và nhu cầu tính toán của các ứng dụng đã tăng lên, ngày càng nhiều ứng dụng bắt đầu sử dụng số lượng máy lớn hơn, điều này làm tăng tỉ lệ hardware faults một cách tương ứng. Hơn nữa, trên một số nền tảng đám mây (cloud platform) như Amazon Web Services (AWS), việc các thực thể (instance) máy ảo trở nên không khả dụng mà không báo trước là khá phổ biến [7], vì các nền tảng này được thiết kế để ưu tiên tính linh hoạt (flexibility) và tính co giãn (elasticity)[^i] hơn là độ tin cậy của từng máy đơn lẻ.

Do đó có một xu hướng dịch chuyển sang các hệ thống có thể chịu được việc mất nguyên cả các cỗ máy, bằng cách sử dụng các kỹ thuật fault-tolerance bằng phần mềm thay cho, hoặc bổ sung thêm cho, sự dư thừa phần cứng. Những hệ thống như vậy cũng có các lợi thế về mặt vận hành: một hệ thống máy chủ đơn lẻ đòi hỏi downtime theo kế hoạch nếu bạn cần khởi động lại (reboot) cỗ máy (ví dụ, để áp dụng các bản vá bảo mật hệ điều hành), trong khi một hệ thống có thể chịu được failure của máy thì có thể được vá từng node một, mà không cần downtime của toàn bộ hệ thống (một bản nâng cấp cuốn chiếu — rolling upgrade; xem Chương 4).

### Software Errors (Lỗi phần mềm)

Chúng ta thường nghĩ về hardware faults như là ngẫu nhiên và độc lập với nhau: ổ đĩa của một máy bị hỏng không có nghĩa là ổ đĩa của một máy khác sắp hỏng. Có thể có các tương quan yếu (ví dụ do một nguyên nhân chung, chẳng hạn như nhiệt độ trong rack máy chủ), nhưng ngoài ra thì khó có khả năng một số lượng lớn các thành phần phần cứng sẽ hỏng cùng một lúc.

Một lớp fault khác là một lỗi mang tính hệ thống (systematic error) bên trong hệ thống [8]. Những fault như vậy khó dự liệu hơn, và bởi vì chúng có tương quan xuyên suốt các node, nên chúng có xu hướng gây ra nhiều failure của hệ thống hơn rất nhiều so với các hardware faults không tương quan [5]. Các ví dụ bao gồm:

- Một bug phần mềm khiến mọi instance của một máy chủ ứng dụng (application server) sụp đổ (crash) khi được cấp một đầu vào tồi (bad input) cụ thể nào đó. Ví dụ, hãy xét giây nhuận (leap second) vào ngày 30 tháng 6 năm 2012, đã khiến nhiều ứng dụng bị treo (hang) đồng thời do một bug trong nhân Linux (Linux kernel) [9].
- Một tiến trình mất kiểm soát (runaway process) ngốn hết một tài nguyên dùng chung nào đó — thời gian CPU, bộ nhớ, dung lượng đĩa, hoặc băng thông mạng.
- Một dịch vụ mà hệ thống phụ thuộc vào bị chậm lại, trở nên không phản hồi, hoặc bắt đầu trả về các phản hồi bị hỏng (corrupted responses).
- Các failure dây chuyền (cascading failures), trong đó một fault nhỏ ở một thành phần kích hoạt một fault ở một thành phần khác, đến lượt nó lại kích hoạt thêm các fault khác [10].

Các bug gây ra những loại software faults này thường nằm im lìm trong một thời gian dài cho đến khi chúng bị kích hoạt bởi một tập hợp các hoàn cảnh bất thường. Trong những hoàn cảnh đó, lộ ra rằng phần mềm đang đưa ra một kiểu giả định (assumption) nào đó về môi trường của nó — và trong khi giả định đó thường đúng, thì cuối cùng nó cũng ngừng đúng vì một lý do nào đó [11].

Không có giải pháp nhanh chóng nào cho vấn đề systematic faults trong phần mềm. Rất nhiều thứ nhỏ nhặt có thể giúp ích: suy nghĩ cẩn thận về các giả định và tương tác trong hệ thống; kiểm thử (testing) kỹ lưỡng; cô lập tiến trình (process isolation); cho phép các tiến trình crash rồi khởi động lại; đo lường, giám sát (monitoring), và phân tích hành vi của hệ thống trong môi trường production (sản xuất/vận hành thật). Nếu một hệ thống được kỳ vọng cung cấp một sự bảo đảm nào đó (ví dụ, trong một hàng đợi thông điệp — message queue, rằng số thông điệp đi vào bằng số thông điệp đi ra), thì nó có thể liên tục tự kiểm tra chính mình trong khi đang chạy và phát ra một cảnh báo nếu phát hiện thấy sự khác biệt [12].

### Human Errors (Lỗi do con người)

Con người thiết kế và xây dựng các hệ thống phần mềm, và những người vận hành (operator) giữ cho các hệ thống chạy cũng là con người. Ngay cả khi họ có ý định tốt đẹp nhất, con người vẫn được biết đến là không đáng tin cậy. Ví dụ, một nghiên cứu về các dịch vụ internet lớn đã phát hiện rằng các lỗi cấu hình (configuration errors) do operator gây ra là nguyên nhân hàng đầu của các sự cố gián đoạn dịch vụ (outage), trong khi hardware faults (máy chủ hoặc mạng) chỉ đóng vai trò trong khoảng 10–25% các outage [13].

Làm thế nào để chúng ta làm cho các hệ thống của mình đáng tin cậy, bất chấp những con người không đáng tin cậy? Các hệ thống tốt nhất kết hợp nhiều cách tiếp cận:

- Thiết kế các hệ thống theo cách giảm thiểu các cơ hội phạm lỗi. Ví dụ, các phép trừu tượng hóa (abstraction), API, và giao diện quản trị (admin interface) được thiết kế tốt làm cho việc "làm điều đúng" trở nên dễ dàng và làm nản lòng việc "làm điều sai". Tuy nhiên, nếu các giao diện quá hạn chế thì người ta sẽ tìm cách lách qua chúng, triệt tiêu lợi ích của chúng, nên đây là một sự cân bằng khó nắm bắt cho đúng.
- Tách rời (decouple) những nơi mà con người phạm nhiều sai lầm nhất khỏi những nơi mà họ có thể gây ra failure. Cụ thể, hãy cung cấp các môi trường sandbox phi-production đầy đủ tính năng, nơi con người có thể khám phá và thử nghiệm một cách an toàn, dùng dữ liệu thật, mà không ảnh hưởng đến người dùng thật.
- Kiểm thử kỹ lưỡng ở mọi cấp độ, từ kiểm thử đơn vị (unit test) đến kiểm thử tích hợp toàn-hệ-thống (whole-system integration test) và kiểm thử thủ công (manual test) [3]. Kiểm thử tự động (automated testing) được sử dụng rộng rãi, được hiểu rõ, và đặc biệt có giá trị trong việc bao phủ các trường hợp hi hữu (corner case) hiếm khi phát sinh trong vận hành bình thường.
- Cho phép phục hồi nhanh chóng và dễ dàng khỏi các human errors, để giảm thiểu tác động trong trường hợp xảy ra failure. Ví dụ, hãy làm cho việc hoàn tác (roll back) các thay đổi cấu hình diễn ra nhanh chóng, triển khai (roll out) mã mới một cách dần dần (sao cho bất kỳ bug bất ngờ nào cũng chỉ ảnh hưởng đến một tập con nhỏ người dùng), và cung cấp các công cụ để tính toán lại dữ liệu (đề phòng trường hợp hóa ra phép tính cũ là sai).
- Thiết lập việc giám sát (monitoring) chi tiết và rõ ràng, chẳng hạn như các chỉ số hiệu năng (performance metrics) và tỉ lệ lỗi (error rates). Trong các ngành kỹ thuật khác, điều này được gọi là đo lường từ xa (telemetry). (Một khi một tên lửa đã rời mặt đất, telemetry là thiết yếu để theo dõi xem điều gì đang diễn ra, và để hiểu các failure [14].) Monitoring có thể cho chúng ta thấy các tín hiệu cảnh báo sớm và cho phép chúng ta kiểm tra xem có bất kỳ giả định hay ràng buộc nào đang bị vi phạm hay không. Khi một vấn đề xảy ra, các chỉ số (metrics) có thể vô cùng quý giá trong việc chẩn đoán vấn đề.
- Triển khai các thực hành quản lý (management practices) và đào tạo tốt — một khía cạnh phức tạp và quan trọng, và nằm ngoài phạm vi của cuốn sách này.

### How Important Is Reliability? (Reliability quan trọng đến mức nào?)

Reliability không chỉ dành cho các nhà máy điện hạt nhân và phần mềm điều khiển không lưu — những ứng dụng đời thường hơn cũng được kỳ vọng sẽ hoạt động một cách đáng tin cậy. Các bug trong các ứng dụng nghiệp vụ (business applications) gây mất năng suất (và các rủi ro pháp lý nếu các con số được báo cáo không chính xác), và các outage của các trang thương mại điện tử có thể có chi phí khổng lồ về mặt doanh thu bị mất và tổn hại danh tiếng.

Ngay cả trong các ứng dụng "không trọng yếu" (noncritical), chúng ta vẫn có trách nhiệm với người dùng của mình. Hãy xét một bậc cha mẹ lưu trữ tất cả ảnh và video về con cái của họ trong ứng dụng ảnh của bạn [15]. Họ sẽ cảm thấy thế nào nếu cơ sở dữ liệu đó đột nhiên bị hỏng? Liệu họ có biết cách khôi phục nó từ một bản backup không?

Có những tình huống trong đó chúng ta có thể chọn hy sinh reliability nhằm giảm chi phí phát triển (ví dụ, khi phát triển một sản phẩm nguyên mẫu — prototype — cho một thị trường chưa được kiểm chứng) hoặc chi phí vận hành (ví dụ, cho một dịch vụ có biên lợi nhuận rất hẹp) — nhưng chúng ta nên hết sức ý thức được khi nào mình đang cắt xén.

[^i]: Được định nghĩa trong mục "Approaches for Coping with Load" (Các cách tiếp cận để đối phó với Load) ở trang 17.


## Scalability (Khả năng mở rộng)

Ngay cả khi một hệ thống đang hoạt động một cách reliable (đáng tin cậy) ở thời điểm hiện tại, điều đó không có nghĩa là nó nhất thiết sẽ tiếp tục hoạt động một cách reliable trong tương lai. Một lý do phổ biến dẫn đến suy giảm là sự gia tăng load (tải): có lẽ hệ thống đã tăng trưởng từ 10.000 người dùng đồng thời (concurrent users) lên 100.000 người dùng đồng thời, hoặc từ 1 triệu lên 10 triệu. Có lẽ nó đang xử lý khối lượng dữ liệu lớn hơn nhiều so với trước đây.

Scalability (khả năng mở rộng) là thuật ngữ chúng ta dùng để mô tả khả năng của một hệ thống trong việc đối phó với load gia tăng. Tuy nhiên, hãy lưu ý rằng đây không phải là một nhãn một chiều mà ta có thể gắn vào một hệ thống: thật vô nghĩa khi nói "X có thể scale được" hoặc "Y không scale được". Đúng hơn, bàn về scalability nghĩa là cân nhắc những câu hỏi như "Nếu hệ thống tăng trưởng theo một cách cụ thể nào đó, chúng ta có những lựa chọn nào để đối phó với sự tăng trưởng đó?" và "Chúng ta có thể bổ sung các tài nguyên tính toán (computing resources) như thế nào để xử lý phần load tăng thêm?"

### Describing Load (Mô tả load)

Trước tiên, chúng ta cần mô tả một cách súc tích load hiện tại trên hệ thống; chỉ khi đó chúng ta mới có thể bàn về các câu hỏi tăng trưởng (điều gì xảy ra nếu load của chúng ta tăng gấp đôi?). Load có thể được mô tả bằng một vài con số mà chúng ta gọi là load parameters (tham số tải). Lựa chọn tốt nhất cho các tham số phụ thuộc vào kiến trúc (architecture) của hệ thống của bạn: nó có thể là số request mỗi giây tới một web server, tỷ lệ giữa reads và writes (đọc so với ghi) trong một cơ sở dữ liệu, số người dùng hoạt động đồng thời trong một phòng chat, tỷ lệ hit (hit rate) trên một cache, hoặc một thứ gì đó khác. Có lẽ trường hợp trung bình (average case) là điều quan trọng đối với bạn, hoặc có lẽ điểm nghẽn (bottleneck) của bạn bị chi phối bởi một số lượng nhỏ các trường hợp cực đoan.

Để làm cho ý tưởng này cụ thể hơn, hãy xem xét Twitter như một ví dụ, sử dụng dữ liệu được công bố vào tháng 11 năm 2012 [16]. Hai trong số các thao tác chính của Twitter là:

**Post tweet (Đăng tweet)**
Một người dùng có thể đăng một thông điệp mới cho những người theo dõi (followers) của họ (4,6k requests/giây tính trung bình, hơn 12k requests/giây ở mức đỉnh).

**Home timeline (Dòng thời gian trang chủ)**
Một người dùng có thể xem các tweet được đăng bởi những người mà họ theo dõi (300k requests/giây).

Đơn giản chỉ xử lý 12.000 lần ghi mỗi giây (tốc độ đỉnh để đăng tweet) sẽ khá là dễ dàng. Tuy nhiên, thách thức về scaling của Twitter không chủ yếu nằm ở khối lượng tweet, mà nằm ở fan-out[^ii]—mỗi người dùng theo dõi nhiều người, và mỗi người dùng được theo dõi bởi nhiều người. Nhìn chung có hai cách để hiện thực hóa hai thao tác này:

1. Đăng một tweet đơn giản chỉ là chèn tweet mới vào một bộ sưu tập tweet toàn cục (global collection of tweets). Khi một người dùng yêu cầu home timeline của họ, ta tra cứu tất cả những người mà họ theo dõi, tìm tất cả các tweet của mỗi người trong số đó, và trộn (merge) chúng lại với nhau (sắp xếp theo thời gian). Trong một cơ sở dữ liệu quan hệ (relational database) như trong Figure 1-2, bạn có thể viết một truy vấn (query) như sau:

```
SELECT tweets.*, users.* FROM tweets
JOIN users
ON tweets.sender_id
= users.id
JOIN follows ON follows.followee_id = users.id
WHERE follows.follower_id = current_user
```

2. Duy trì một cache cho home timeline của mỗi người dùng—giống như một hộp thư (mailbox) chứa các tweet cho mỗi người dùng nhận (xem Figure 1-3). Khi một người dùng đăng một tweet, ta tra cứu tất cả những người theo dõi người dùng đó, và chèn tweet mới vào từng cache home timeline của họ. Khi đó request để đọc home timeline trở nên rẻ, bởi vì kết quả của nó đã được tính toán sẵn từ trước.

_(Hình 1-2: Sơ đồ schema quan hệ đơn giản gồm ba bảng — tweets, users và follows — với các khóa liên kết sender_id, followee_id, follower_id dùng để dựng home timeline của Twitter bằng các phép JOIN.)_

Figure 1-2. Schema quan hệ đơn giản để hiện thực hóa một home timeline của Twitter.

_(Hình 1-3: Đường ống dữ liệu (data pipeline) của Twitter để phân phối tweet đến followers. Một người dùng đăng tweet ở tốc độ 4,6k requests/giây; tweet được fan-out vào các cache home timeline của followers; người dùng đọc home timeline ở tốc độ 300k requests/giây, lấy kết quả đã được tính sẵn từ cache.)_

Figure 1-3. Đường ống dữ liệu của Twitter để phân phối tweet đến followers, với các load parameters tính đến tháng 11 năm 2012 [16].

Phiên bản đầu tiên của Twitter sử dụng cách tiếp cận 1, nhưng các hệ thống chật vật để theo kịp load của các truy vấn home timeline, nên công ty đã chuyển sang cách tiếp cận 2. Cách này hoạt động tốt hơn bởi vì tốc độ trung bình của các tweet được đăng thấp hơn gần hai bậc độ lớn (two orders of magnitude) so với tốc độ đọc home timeline, và do đó trong trường hợp này, sẽ tốt hơn nếu làm nhiều việc hơn ở thời điểm ghi (write time) và ít việc hơn ở thời điểm đọc (read time).

Tuy nhiên, nhược điểm của cách tiếp cận 2 là việc đăng một tweet bây giờ đòi hỏi rất nhiều công việc bổ sung. Tính trung bình, một tweet được phân phối đến khoảng 75 followers, nên 4,6k tweet mỗi giây trở thành 345k lần ghi mỗi giây vào các cache home timeline. Nhưng con số trung bình này che giấu thực tế rằng số lượng followers trên mỗi người dùng biến thiên rất dữ dội, và một số người dùng có hơn 30 triệu followers. Điều này có nghĩa là một tweet đơn lẻ có thể dẫn đến hơn 30 triệu lần ghi vào các home timeline! Thực hiện điều này một cách kịp thời—Twitter cố gắng phân phối tweet đến followers trong vòng năm giây—là một thách thức đáng kể.

Trong ví dụ về Twitter, sự phân bố của số followers trên mỗi người dùng (có lẽ được tính trọng số theo mức độ thường xuyên mà những người dùng đó đăng tweet) là một load parameter then chốt để bàn về scalability, vì nó quyết định fan-out load (tải fan-out). Ứng dụng của bạn có thể có những đặc tính rất khác, nhưng bạn có thể áp dụng các nguyên tắc tương tự để lập luận về load của nó.

Khúc ngoặt cuối cùng của câu chuyện về Twitter: giờ đây khi cách tiếp cận 2 đã được hiện thực hóa một cách vững chắc, Twitter đang chuyển sang một dạng lai (hybrid) của cả hai cách tiếp cận. Tweet của hầu hết người dùng vẫn tiếp tục được fan-out vào các home timeline tại thời điểm chúng được đăng, nhưng một số nhỏ người dùng có lượng followers cực lớn (tức là những người nổi tiếng, celebrities) được loại trừ khỏi cơ chế fan-out này. Các tweet từ bất kỳ người nổi tiếng nào mà một người dùng có thể theo dõi sẽ được lấy về (fetch) riêng và được trộn vào home timeline của người dùng đó khi nó được đọc, giống như trong cách tiếp cận 1. Cách tiếp cận lai này có khả năng mang lại hiệu năng tốt một cách nhất quán. Chúng ta sẽ quay lại xem xét ví dụ này trong Chương 12 sau khi đã đề cập đến một số nền tảng kỹ thuật chuyên sâu hơn.

[^ii]: Một thuật ngữ vay mượn từ kỹ thuật điện tử (electronic engineering), nơi nó mô tả số lượng đầu vào (inputs) của các cổng logic (logic gate) được nối vào đầu ra (output) của một cổng khác. Đầu ra cần cung cấp đủ dòng điện để điều khiển tất cả các đầu vào được nối tới. Trong các hệ thống xử lý giao dịch (transaction processing systems), chúng ta dùng nó để mô tả số lượng request tới các dịch vụ khác mà ta cần thực hiện để phục vụ một request đến.


### Describing Performance (Mô tả hiệu năng)

Một khi bạn đã mô tả được load (tải) trên hệ thống của mình, bạn có thể tìm hiểu điều gì xảy ra khi load tăng lên. Bạn có thể nhìn nhận nó theo hai cách:

- Khi bạn tăng một load parameter (tham số tải) và giữ nguyên các tài nguyên hệ thống (CPU, bộ nhớ, băng thông mạng, v.v.), hiệu năng của hệ thống của bạn bị ảnh hưởng như thế nào?
- Khi bạn tăng một load parameter, bạn cần tăng tài nguyên lên bao nhiêu nếu muốn giữ cho hiệu năng không đổi?

Cả hai câu hỏi đều đòi hỏi những con số về hiệu năng, vì vậy hãy cùng xem xét sơ qua cách mô tả hiệu năng của một hệ thống.

Trong một hệ thống xử lý theo lô (batch processing system) chẳng hạn như Hadoop, chúng ta thường quan tâm đến throughput (thông lượng) — số bản ghi (records) mà chúng ta có thể xử lý mỗi giây, hoặc tổng thời gian cần để chạy xong một công việc (job) trên một tập dữ liệu (dataset) có kích thước nhất định.[^iii] Trong các hệ thống trực tuyến (online systems), điều thường quan trọng hơn là response time (thời gian phản hồi) của dịch vụ — tức là khoảng thời gian giữa lúc một client gửi một request (yêu cầu) và lúc nhận được một response (phản hồi).

> **Latency và response time**
>
> Latency (độ trễ) và response time (thời gian phản hồi) thường được dùng đồng nghĩa với nhau, nhưng chúng không phải là một. Response time là cái mà client nhìn thấy: ngoài thời gian thực tế để xử lý request (service time — thời gian phục vụ), nó còn bao gồm các độ trễ mạng (network delays) và các độ trễ xếp hàng (queueing delays). Latency là khoảng thời gian mà một request đang chờ được xử lý — trong khoảng thời gian đó nó ở trạng thái tiềm ẩn (latent), đang chờ được phục vụ [17].

Ngay cả khi bạn chỉ thực hiện cùng một request lặp đi lặp lại, bạn vẫn sẽ nhận được một response time hơi khác nhau ở mỗi lần thử. Trong thực tế, ở một hệ thống xử lý nhiều loại request khác nhau, response time có thể dao động rất nhiều. Vì vậy chúng ta cần nghĩ về response time không phải như một con số đơn lẻ, mà như một phân phối (distribution) các giá trị mà bạn có thể đo được.

Trong Hình 1-4, mỗi thanh màu xám đại diện cho một request đến một dịch vụ, và chiều cao của nó cho thấy request đó mất bao lâu. Hầu hết các request đều khá nhanh, nhưng thỉnh thoảng có những điểm ngoại lai (outliers) mất nhiều thời gian hơn hẳn. Có lẽ những request chậm về bản chất là tốn kém hơn, ví dụ vì chúng xử lý nhiều dữ liệu hơn. Nhưng ngay cả trong một kịch bản mà bạn nghĩ rằng tất cả các request đều nên mất cùng một khoảng thời gian, bạn vẫn nhận được sự biến thiên: độ trễ phụ ngẫu nhiên có thể được tạo ra bởi một context switch (chuyển ngữ cảnh) sang một tiến trình chạy nền, việc mất một gói tin mạng (network packet) và phải truyền lại TCP (TCP retransmission), một lần tạm dừng để thu gom rác (garbage collection pause), một page fault (lỗi trang) buộc phải đọc từ đĩa, các rung động cơ học trong giá đỡ máy chủ (server rack) [18], hoặc nhiều nguyên nhân khác.

_(Hình 1-4: Biểu đồ thanh cho thấy response time của một mẫu gồm 100 request đến một dịch vụ; phần lớn các thanh thấp, một vài thanh ngoại lai cao vọt lên; có đánh dấu giá trị trung bình (mean) và các đường percentile như p50, p95, p99.)_

Figure 1-4. Minh họa giá trị trung bình (mean) và các percentile: response time cho một mẫu gồm 100 request đến một dịch vụ.

Người ta thường thấy response time trung bình (average) của một dịch vụ được báo cáo. (Nói một cách chặt chẽ, thuật ngữ "average" không ám chỉ một công thức cụ thể nào, nhưng trong thực tế nó thường được hiểu là trung bình cộng (arithmetic mean): cho n giá trị, cộng tất cả các giá trị lại, rồi chia cho n.) Tuy nhiên, mean không phải là một thước đo (metric) tốt nếu bạn muốn biết response time "điển hình" của mình, bởi vì nó không cho bạn biết có bao nhiêu người dùng thực sự đã trải nghiệm độ trễ đó.

Thông thường, dùng các percentile (phân vị) sẽ tốt hơn. Nếu bạn lấy danh sách các response time của mình và sắp xếp nó từ nhanh nhất đến chậm nhất, thì median (trung vị) là điểm nằm giữa: ví dụ, nếu response time median của bạn là 200 ms, điều đó có nghĩa là một nửa số request của bạn trả về trong dưới 200 ms, và một nửa số request của bạn mất nhiều thời gian hơn mức đó.

Điều này khiến median trở thành một thước đo tốt nếu bạn muốn biết người dùng thường phải chờ bao lâu: một nửa số request của người dùng được phục vụ trong khoảng thời gian ít hơn response time median, và nửa còn lại mất nhiều thời gian hơn median. Median còn được gọi là percentile thứ 50 (50th percentile), và đôi khi được viết tắt là p50. Lưu ý rằng median ám chỉ một request đơn lẻ; nếu người dùng thực hiện nhiều request (trong suốt một phiên làm việc, hoặc vì nhiều tài nguyên được gộp trong một trang duy nhất), thì xác suất để ít nhất một trong số chúng chậm hơn median sẽ lớn hơn 50% rất nhiều.

Để tìm hiểu xem những điểm ngoại lai (outliers) của bạn tệ đến mức nào, bạn có thể xem xét các percentile cao hơn: percentile thứ 95, thứ 99, và thứ 99.9 là phổ biến (viết tắt là p95, p99, và p999). Chúng là các ngưỡng response time mà tại đó 95%, 99%, hoặc 99.9% số request nhanh hơn cái ngưỡng cụ thể đó. Ví dụ, nếu response time của percentile thứ 95 là 1.5 giây, điều đó có nghĩa là 95 trên 100 request mất ít hơn 1.5 giây, và 5 trên 100 request mất từ 1.5 giây trở lên. Điều này được minh họa trong Hình 1-4.

Các percentile cao của response time, còn được gọi là tail latencies (độ trễ đuôi), rất quan trọng bởi vì chúng ảnh hưởng trực tiếp đến trải nghiệm của người dùng đối với dịch vụ. Ví dụ, Amazon mô tả các yêu cầu về response time cho các dịch vụ nội bộ theo percentile thứ 99.9, mặc dù nó chỉ ảnh hưởng đến 1 trong 1.000 request. Lý do là những khách hàng có request chậm nhất thường là những người có nhiều dữ liệu nhất trên tài khoản của họ vì họ đã thực hiện nhiều giao dịch mua — tức là, họ là những khách hàng giá trị nhất [19]. Việc giữ cho những khách hàng đó hài lòng bằng cách đảm bảo website nhanh đối với họ là điều quan trọng: Amazon cũng đã quan sát thấy rằng response time tăng thêm 100 ms làm giảm doanh số bán hàng 1% [20], và những người khác báo cáo rằng sự chậm đi 1 giây làm giảm một thước đo về mức độ hài lòng của khách hàng (customer satisfaction metric) tới 16% [21, 22].

Mặt khác, việc tối ưu hóa percentile thứ 99.99 (1 trong 10.000 request chậm nhất) bị cho là quá tốn kém và không mang lại đủ lợi ích cho các mục đích của Amazon. Việc giảm response time ở các percentile rất cao là khó khăn bởi vì chúng dễ dàng bị ảnh hưởng bởi các sự kiện ngẫu nhiên nằm ngoài tầm kiểm soát của bạn, và lợi ích thì ngày càng giảm dần.

Ví dụ, các percentile thường được dùng trong các service level objectives (SLOs — mục tiêu mức dịch vụ) và service level agreements (SLAs — thỏa thuận mức dịch vụ), tức là các hợp đồng định nghĩa hiệu năng và độ sẵn sàng (availability) được kỳ vọng của một dịch vụ. Một SLA có thể quy định rằng dịch vụ được coi là hoạt động (up) nếu nó có response time median dưới 200 ms và percentile thứ 99 dưới 1 giây (nếu response time dài hơn, thì cũng coi như nó không hoạt động (down)), và dịch vụ có thể được yêu cầu phải hoạt động ít nhất 99.9% thời gian. Những thước đo này đặt ra kỳ vọng cho các client của dịch vụ và cho phép khách hàng đòi hoàn tiền nếu SLA không được đáp ứng.

Các queueing delays (độ trễ xếp hàng) thường chiếm một phần lớn của response time ở các percentile cao. Vì một server chỉ có thể xử lý song song một số lượng nhỏ các tác vụ (bị giới hạn, ví dụ, bởi số lượng lõi CPU của nó), nên chỉ cần một số lượng nhỏ các request chậm là đủ để giữ chân việc xử lý các request kế tiếp — một hiệu ứng đôi khi được gọi là head-of-line blocking (tắc nghẽn đầu hàng đợi). Ngay cả khi những request kế tiếp đó được xử lý nhanh trên server, client vẫn sẽ thấy một response time tổng thể chậm do thời gian phải chờ request trước hoàn thành. Do hiệu ứng này, việc đo response time ở phía client là điều quan trọng.

Khi tạo load một cách nhân tạo nhằm kiểm thử khả năng scalability (mở rộng) của một hệ thống, client tạo tải (load-generating client) cần phải tiếp tục gửi các request một cách độc lập với response time. Nếu client chờ request trước hoàn thành rồi mới gửi request kế tiếp, thì hành vi đó có tác dụng giữ cho các hàng đợi (queues) ngắn một cách giả tạo trong bài kiểm thử so với mức mà chúng vốn dĩ sẽ có trong thực tế, điều này làm sai lệch các phép đo [23].

> **Các percentile trong thực tế (Percentiles in Practice)**
>
> Các percentile cao trở nên đặc biệt quan trọng trong các dịch vụ backend được gọi nhiều lần như một phần của việc phục vụ một request duy nhất của người dùng cuối. Ngay cả khi bạn thực hiện các lời gọi (calls) song song, request của người dùng cuối vẫn cần phải chờ lời gọi song song chậm nhất hoàn thành. Chỉ cần một lời gọi chậm là đủ để làm cho toàn bộ request của người dùng cuối trở nên chậm, như được minh họa trong Hình 1-5. Ngay cả khi chỉ một phần trăm nhỏ các lời gọi backend bị chậm, thì khả năng gặp phải một lời gọi chậm sẽ tăng lên nếu một request của người dùng cuối đòi hỏi nhiều lời gọi backend, và như vậy một tỷ lệ cao hơn các request của người dùng cuối rốt cuộc bị chậm (một hiệu ứng được gọi là tail latency amplification — khuếch đại độ trễ đuôi [24]).
>
> Nếu bạn muốn thêm các percentile của response time vào các bảng điều khiển giám sát (monitoring dashboards) cho các dịch vụ của mình, bạn cần tính toán chúng một cách hiệu quả trên cơ sở liên tục. Ví dụ, bạn có thể muốn giữ một cửa sổ trượt (rolling window) chứa response time của các request trong 10 phút gần nhất. Mỗi phút, bạn tính median và các percentile khác nhau trên các giá trị trong cửa sổ đó và vẽ những thước đo đó lên một đồ thị.
>
> Cách triển khai ngây thơ (naïve) là giữ một danh sách các response time cho tất cả các request trong khung thời gian đó và sắp xếp danh sách đó mỗi phút. Nếu cách đó quá kém hiệu quả đối với bạn, có những thuật toán có thể tính toán một giá trị xấp xỉ tốt của các percentile với chi phí CPU và bộ nhớ tối thiểu, chẳng hạn như forward decay [25], t-digest [26], hoặc HdrHistogram [27]. Hãy cẩn thận rằng việc lấy trung bình các percentile, ví dụ để giảm độ phân giải thời gian hoặc để kết hợp dữ liệu từ nhiều máy, là vô nghĩa về mặt toán học — cách đúng để tổng hợp dữ liệu response time là cộng các histogram (biểu đồ tần suất) lại với nhau [28].

_(Hình 1-5: Sơ đồ cho thấy một request của người dùng cuối phân nhánh (fan-out) thành nhiều lời gọi backend song song; chỉ một lời gọi backend chậm cũng làm chậm toàn bộ response trả về cho người dùng cuối.)_

Figure 1-5. Khi cần đến nhiều lời gọi backend để phục vụ một request, chỉ cần một lời gọi backend chậm duy nhất cũng đủ để làm chậm toàn bộ request của người dùng cuối.

### Approaches for Coping with Load (Các phương pháp để ứng phó với Load)

Bây giờ khi đã thảo luận về các tham số để mô tả load và các thước đo để đo lường hiệu năng, chúng ta có thể bắt đầu thảo luận một cách nghiêm túc về scalability: làm thế nào để chúng ta duy trì hiệu năng tốt ngay cả khi các load parameter của chúng ta tăng lên một lượng nào đó?

Một kiến trúc (architecture) phù hợp với một mức load này thì khó có khả năng ứng phó được với mức load gấp 10 lần như vậy. Nếu bạn đang làm việc trên một dịch vụ tăng trưởng nhanh, thì rất có thể bạn sẽ cần phải suy nghĩ lại về kiến trúc của mình mỗi khi load tăng lên một bậc độ lớn (order of magnitude) — hoặc thậm chí còn thường xuyên hơn thế.

Người ta thường nói về một sự phân đôi (dichotomy) giữa scaling up (mở rộng theo chiều dọc — vertical scaling, chuyển sang một máy mạnh hơn) và scaling out (mở rộng theo chiều ngang — horizontal scaling, phân phối load qua nhiều máy nhỏ hơn). Việc phân phối load qua nhiều máy còn được gọi là kiến trúc shared-nothing (không chia sẻ gì). Một hệ thống có thể chạy trên một máy đơn thường đơn giản hơn, nhưng các máy cao cấp có thể trở nên rất đắt đỏ, vì vậy những khối lượng công việc (workloads) cực kỳ nặng thường không thể tránh khỏi việc phải scaling out. Trong thực tế, những kiến trúc tốt thường bao gồm một sự pha trộn thực dụng giữa các phương pháp: ví dụ, việc dùng một vài máy khá mạnh vẫn có thể đơn giản hơn và rẻ hơn so với một số lượng lớn các máy ảo (virtual machines) nhỏ.

Một số hệ thống có tính co giãn (elastic), nghĩa là chúng có thể tự động thêm tài nguyên tính toán khi phát hiện một sự gia tăng load, trong khi các hệ thống khác được mở rộng thủ công (một con người phân tích năng lực và quyết định thêm máy vào hệ thống). Một hệ thống elastic có thể hữu ích nếu load cực kỳ khó dự đoán, nhưng những hệ thống được mở rộng thủ công thì đơn giản hơn và có thể ít gây bất ngờ về mặt vận hành hơn (xem "Rebalancing Partitions" ở trang 209).

Trong khi việc phân phối các dịch vụ phi trạng thái (stateless services) qua nhiều máy là khá đơn giản, thì việc đưa các data system có trạng thái (stateful data systems) từ một node đơn lên một thiết lập phân tán (distributed setup) có thể đem lại rất nhiều sự phức tạp bổ sung. Vì lý do này, quan niệm phổ biến cho đến gần đây là giữ cơ sở dữ liệu (database) của bạn trên một node đơn (scale up) cho đến khi chi phí mở rộng hoặc các yêu cầu về tính sẵn sàng cao (high-availability) buộc bạn phải làm cho nó trở nên phân tán.

Khi các công cụ và sự trừu tượng hóa (abstractions) cho các hệ thống phân tán ngày càng tốt hơn, quan niệm phổ biến này có thể thay đổi, ít nhất là đối với một số loại ứng dụng. Có thể hình dung rằng các data system phân tán sẽ trở thành mặc định trong tương lai, ngay cả đối với những trường hợp sử dụng (use cases) không xử lý khối lượng dữ liệu hay lưu lượng (traffic) lớn. Trong suốt phần còn lại của cuốn sách này, chúng ta sẽ đề cập đến nhiều loại data system phân tán, và thảo luận xem chúng thể hiện ra sao không chỉ về mặt scalability, mà còn về sự dễ sử dụng và maintainability (khả năng bảo trì).

Kiến trúc của các hệ thống vận hành ở quy mô lớn thường rất đặc thù cho từng ứng dụng — không có cái gọi là một kiến trúc có khả năng mở rộng chung chung, kiểu "một cỡ vừa cho tất cả" (one-size-fits-all) (mà người ta hay gọi vui là magic scaling sauce — "nước sốt mở rộng thần kỳ"). Vấn đề có thể là khối lượng đọc (volume of reads), khối lượng ghi (volume of writes), khối lượng dữ liệu cần lưu trữ, độ phức tạp của dữ liệu, các yêu cầu về response time, các mẫu truy cập (access patterns), hoặc (thường là) một sự pha trộn nào đó của tất cả những thứ này cộng với nhiều vấn đề khác nữa.

Ví dụ, một hệ thống được thiết kế để xử lý 100.000 request mỗi giây, mỗi request có kích thước 1 kB, trông sẽ rất khác so với một hệ thống được thiết kế cho 3 request mỗi phút, mỗi request có kích thước 2 GB — mặc dù hai hệ thống có cùng throughput dữ liệu (data throughput).

Một kiến trúc mở rộng tốt cho một ứng dụng cụ thể được xây dựng xoay quanh các giả định về thao tác nào sẽ phổ biến và thao tác nào sẽ hiếm gặp — chính là các load parameter. Nếu những giả định đó hóa ra là sai, thì công sức kỹ thuật bỏ ra cho việc mở rộng tốt nhất là bị lãng phí, và tệ nhất là phản tác dụng. Trong một startup ở giai đoạn đầu hoặc một sản phẩm chưa được kiểm chứng, thường thì việc có khả năng lặp đi lặp lại (iterate) nhanh chóng trên các tính năng của sản phẩm là quan trọng hơn so với việc mở rộng để đáp ứng một mức load giả định nào đó trong tương lai.

Mặc dù chúng đặc thù cho một ứng dụng cụ thể, các kiến trúc có khả năng mở rộng tuy vậy thường được xây dựng từ những khối xây dựng (building blocks) đa năng, được sắp xếp theo các mẫu (patterns) quen thuộc. Trong cuốn sách này, chúng ta thảo luận về những khối xây dựng và những mẫu đó.

[^iii]: Trong một thế giới lý tưởng, thời gian chạy của một batch job bằng kích thước của dataset chia cho throughput. Trong thực tế, thời gian chạy thường dài hơn, do skew (sự lệch — dữ liệu không được trải đều giữa các tiến trình xử lý) và việc cần phải chờ tác vụ chậm nhất hoàn thành.


## Maintainability (Khả năng bảo trì)

Một điều ai cũng biết là phần lớn chi phí của phần mềm không nằm ở giai đoạn phát triển ban đầu, mà ở việc bảo trì liên tục về sau — sửa lỗi (bug), giữ cho các hệ thống vận hành được, điều tra các failure (sự cố/hỏng hóc), thích nghi nó với các nền tảng (platform) mới, sửa đổi nó cho các use case (trường hợp sử dụng) mới, trả nợ kỹ thuật (technical debt), và bổ sung các tính năng mới.

Tuy nhiên, đáng tiếc là nhiều người làm việc với các hệ thống phần mềm lại không thích việc bảo trì những hệ thống cũ kỹ, gọi là legacy system (hệ thống di sản/lỗi thời) — có lẽ vì nó liên quan đến việc sửa chữa sai lầm của người khác, hoặc làm việc với những nền tảng giờ đã lỗi thời, hoặc với những hệ thống bị ép phải làm những việc mà chúng vốn chưa bao giờ được thiết kế để làm. Mỗi legacy system lại khó chịu theo một kiểu riêng của nó, và vì vậy rất khó để đưa ra những khuyến nghị chung cho việc xử lý chúng.

Tuy nhiên, chúng ta có thể và nên thiết kế phần mềm theo cách mà hy vọng sẽ giảm thiểu nỗi đau trong quá trình bảo trì, và nhờ đó tránh cho chính mình tạo ra phần mềm legacy. Với mục đích này, chúng ta sẽ đặc biệt chú ý đến ba nguyên tắc thiết kế dành cho các hệ thống phần mềm:

**Operability (khả năng vận hành)**
Làm cho các đội ngũ vận hành (operations team) dễ dàng giữ cho hệ thống chạy trơn tru.

**Simplicity (sự đơn giản)**
Làm cho các kỹ sư mới dễ dàng hiểu được hệ thống, bằng cách loại bỏ càng nhiều complexity (sự phức tạp) khỏi hệ thống càng tốt. (Lưu ý đây không phải là sự đơn giản của giao diện người dùng.)

**Evolvability (khả năng tiến hóa)**
Làm cho các kỹ sư dễ dàng thực hiện những thay đổi cho hệ thống trong tương lai, thích nghi nó với những use case không lường trước được khi các yêu cầu (requirement) thay đổi. Còn được gọi là extensibility (khả năng mở rộng tính năng), modifiability (khả năng sửa đổi), hoặc plasticity (tính dẻo/khả biến).

Cũng như với reliability và scalability trước đó, không có giải pháp dễ dàng nào để đạt được những mục tiêu này. Thay vào đó, chúng ta sẽ cố gắng suy nghĩ về các hệ thống với operability, simplicity và evolvability trong tâm trí.

### Operability: Making Life Easy for Operations (Operability: Làm cho cuộc sống của đội ngũ vận hành dễ dàng hơn)

Đã có ý kiến cho rằng "vận hành tốt thường có thể khắc phục được những hạn chế của phần mềm tồi (hoặc chưa hoàn chỉnh), nhưng phần mềm tốt không thể chạy một cách reliable (đáng tin cậy) với việc vận hành tồi" [12]. Mặc dù một số khía cạnh của việc vận hành có thể và nên được tự động hóa, nhưng vẫn là con người mới là người phải thiết lập việc tự động hóa đó ngay từ đầu và bảo đảm rằng nó hoạt động đúng đắn.

Các đội ngũ vận hành (operations team) có vai trò sống còn trong việc giữ cho một hệ thống phần mềm chạy trơn tru. Một đội ngũ vận hành tốt thường chịu trách nhiệm cho những việc sau đây, và còn nhiều hơn nữa [29]:

- Giám sát (monitoring) tình trạng sức khỏe của hệ thống và nhanh chóng khôi phục dịch vụ nếu nó rơi vào trạng thái xấu
- Truy tìm nguyên nhân của các vấn đề, chẳng hạn như các failure (sự cố) của hệ thống hoặc hiệu năng (performance) bị suy giảm
- Giữ cho phần mềm và các nền tảng (platform) luôn được cập nhật, bao gồm cả các bản vá bảo mật (security patch)
- Theo dõi sát sao cách các hệ thống khác nhau ảnh hưởng lẫn nhau, để có thể tránh được một thay đổi gây vấn đề trước khi nó gây ra thiệt hại
- Lường trước các vấn đề trong tương lai và giải quyết chúng trước khi chúng xảy ra (ví dụ, lập kế hoạch dung lượng — capacity planning)
- Thiết lập các thực hành tốt và các công cụ tốt cho việc triển khai (deployment), quản lý cấu hình (configuration management), và còn nhiều hơn nữa
- Thực hiện các tác vụ bảo trì phức tạp, chẳng hạn như di chuyển một ứng dụng từ nền tảng này sang nền tảng khác
- Duy trì tính bảo mật của hệ thống khi các thay đổi về cấu hình được thực hiện
- Định nghĩa các quy trình giúp việc vận hành trở nên có thể dự đoán được và giúp giữ cho môi trường production (môi trường vận hành thực tế) ổn định
- Bảo tồn tri thức của tổ chức về hệ thống, ngay cả khi từng cá nhân đến rồi đi

Operability tốt có nghĩa là làm cho các tác vụ thường nhật trở nên dễ dàng, cho phép đội ngũ vận hành tập trung nỗ lực của họ vào những hoạt động có giá trị cao. Các data system (hệ thống dữ liệu) có thể làm nhiều việc để khiến các tác vụ thường nhật trở nên dễ dàng, bao gồm:

- Cung cấp khả năng nhìn rõ (visibility) vào hành vi lúc chạy (runtime behavior) và phần nội tại (internals) của hệ thống, với việc monitoring tốt
- Cung cấp sự hỗ trợ tốt cho việc tự động hóa và tích hợp với các công cụ tiêu chuẩn
- Tránh sự phụ thuộc vào từng máy riêng lẻ (cho phép tắt các máy để bảo trì trong khi hệ thống xét như một tổng thể vẫn tiếp tục chạy không bị gián đoạn)
- Cung cấp tài liệu (documentation) tốt và một mô hình vận hành dễ hiểu ("Nếu tôi làm X, thì Y sẽ xảy ra")
- Cung cấp hành vi mặc định tốt, nhưng cũng trao cho các quản trị viên (administrator) quyền tự do ghi đè (override) các giá trị mặc định khi cần
- Tự chữa lành (self-healing) ở những nơi phù hợp, nhưng cũng trao cho các quản trị viên quyền điều khiển thủ công đối với trạng thái của hệ thống khi cần
- Thể hiện hành vi có thể dự đoán được, giảm thiểu những bất ngờ

### Simplicity: Managing Complexity (Simplicity: Quản lý sự phức tạp)

Những dự án phần mềm nhỏ có thể có mã nguồn (code) đơn giản và giàu tính biểu đạt một cách thú vị, nhưng khi các dự án lớn lên, chúng thường trở nên rất phức tạp và khó hiểu. Sự phức tạp (complexity) này làm chậm lại tất cả những ai cần làm việc với hệ thống, càng làm tăng thêm chi phí bảo trì. Một dự án phần mềm sa lầy trong sự phức tạp đôi khi được mô tả như một quả cầu bùn khổng lồ (big ball of mud) [30].

Có nhiều triệu chứng khác nhau có thể có của sự phức tạp: sự bùng nổ của không gian trạng thái (state space), sự ghép chặt (tight coupling) giữa các module, các phụ thuộc (dependency) rối rắm, việc đặt tên và thuật ngữ thiếu nhất quán, những mẹo vặt (hack) nhằm giải quyết các vấn đề về performance, việc xử lý đặc biệt cho từng trường hợp riêng (special-casing) để né tránh các vấn đề ở nơi khác, và còn nhiều thứ nữa. Đã có rất nhiều điều được nói ra về chủ đề này rồi [31, 32, 33].

Khi sự phức tạp khiến việc bảo trì trở nên khó khăn, ngân sách và tiến độ thường bị vượt quá. Trong phần mềm phức tạp, cũng có nguy cơ lớn hơn về việc đưa vào (introduce) các lỗi (bug) khi thực hiện một thay đổi: khi hệ thống trở nên khó hiểu và khó lập luận hơn đối với các lập trình viên, thì những giả định ẩn (hidden assumption), những hệ quả không lường trước (unintended consequence), và những tương tác bất ngờ (unexpected interaction) dễ bị bỏ sót hơn. Ngược lại, việc giảm bớt sự phức tạp cải thiện rất nhiều khả năng bảo trì (maintainability) của phần mềm, và do đó simplicity nên là một mục tiêu cốt lõi của các hệ thống mà chúng ta xây dựng.

Làm cho một hệ thống đơn giản hơn không nhất thiết có nghĩa là giảm bớt chức năng của nó; nó cũng có thể có nghĩa là loại bỏ sự phức tạp tình cờ (accidental complexity). Moseley và Marks [32] định nghĩa sự phức tạp là tình cờ (accidental) nếu nó không vốn có (inherent) trong vấn đề mà phần mềm giải quyết (như được nhìn nhận bởi người dùng) mà chỉ nảy sinh từ cách hiện thực (implementation).

Một trong những công cụ tốt nhất mà chúng ta có để loại bỏ sự phức tạp tình cờ là phép trừu tượng hóa (abstraction). Một abstraction (sự trừu tượng) tốt có thể giấu đi rất nhiều chi tiết hiện thực (implementation detail) đằng sau một mặt tiền (façade) sạch sẽ, đơn giản, dễ hiểu. Một abstraction tốt cũng có thể được dùng cho một loạt rộng các ứng dụng khác nhau. Việc tái sử dụng (reuse) này không chỉ hiệu quả hơn so với việc hiện thực lại một thứ tương tự nhiều lần, mà nó còn dẫn đến phần mềm có chất lượng cao hơn, bởi vì những cải thiện về chất lượng trong thành phần đã được trừu tượng hóa sẽ mang lại lợi ích cho tất cả các ứng dụng dùng đến nó.

Ví dụ, các ngôn ngữ lập trình bậc cao là những abstraction giấu đi mã máy (machine code), các thanh ghi CPU (CPU register), và các lời gọi hệ thống (syscall). SQL là một abstraction giấu đi các cấu trúc dữ liệu phức tạp trên ổ đĩa và trong bộ nhớ, các yêu cầu đồng thời (concurrent request) từ các client khác, và những sự không nhất quán (inconsistency) sau khi xảy ra sự cố sập (crash). Tất nhiên, khi lập trình bằng một ngôn ngữ bậc cao, chúng ta vẫn đang dùng mã máy; chỉ là chúng ta không dùng nó một cách trực tiếp, bởi vì abstraction của ngôn ngữ lập trình giúp chúng ta khỏi phải suy nghĩ về nó.

Tuy nhiên, việc tìm ra những abstraction tốt là rất khó. Trong lĩnh vực các hệ thống phân tán (distributed system), mặc dù có nhiều thuật toán (algorithm) tốt, nhưng việc làm sao chúng ta nên đóng gói chúng vào các abstraction giúp ta giữ sự phức tạp của hệ thống ở mức có thể quản lý được thì lại ít rõ ràng hơn nhiều.

Xuyên suốt cuốn sách này, chúng ta sẽ luôn để mắt tìm kiếm những abstraction tốt cho phép chúng ta tách các phần của một hệ thống lớn ra thành các thành phần (component) được định nghĩa rõ ràng, có thể tái sử dụng.

### Evolvability: Making Change Easy (Evolvability: Làm cho việc thay đổi trở nên dễ dàng)

Cực kỳ khó có khả năng rằng các yêu cầu (requirement) của hệ thống của bạn sẽ vẫn giữ nguyên không đổi mãi mãi. Nhiều khả năng hơn là chúng sẽ liên tục biến động: bạn học được những sự thật mới, những use case trước đây không lường trước được xuất hiện, các ưu tiên kinh doanh thay đổi, người dùng yêu cầu các tính năng mới, các nền tảng mới thay thế các nền tảng cũ, các yêu cầu pháp lý hoặc quy định thay đổi, sự tăng trưởng của hệ thống buộc phải có các thay đổi về kiến trúc, v.v.

Xét về mặt các quy trình tổ chức, các mô hình làm việc Agile cung cấp một khung sườn (framework) cho việc thích nghi với sự thay đổi. Cộng đồng Agile cũng đã phát triển các công cụ và mô hình kỹ thuật hữu ích khi phát triển phần mềm trong một môi trường thay đổi thường xuyên, chẳng hạn như phát triển hướng kiểm thử (test-driven development — TDD) và tái cấu trúc (refactoring).

Hầu hết các thảo luận về những kỹ thuật Agile này tập trung vào một quy mô khá nhỏ, cục bộ (một vài tập tin mã nguồn trong cùng một ứng dụng). Trong cuốn sách này, chúng ta tìm kiếm những cách để gia tăng tính linh hoạt (agility) ở cấp độ của một data system lớn hơn, có lẽ bao gồm vài ứng dụng hoặc dịch vụ khác nhau với những đặc tính khác nhau. Ví dụ, bạn sẽ "refactor" (tái cấu trúc) kiến trúc của Twitter dùng để lắp ráp các dòng thời gian trang chủ (home timeline) ("Describing Load" ở trang 11) từ cách tiếp cận 1 sang cách tiếp cận 2 như thế nào?

Mức độ dễ dàng mà bạn có thể sửa đổi một data system, và thích nghi nó với các yêu cầu đang thay đổi, có liên hệ mật thiết với simplicity của nó và các abstraction của nó: các hệ thống đơn giản và dễ hiểu thường dễ sửa đổi hơn các hệ thống phức tạp. Nhưng vì đây là một ý tưởng quan trọng đến vậy, chúng ta sẽ dùng một từ khác để chỉ tính linh hoạt (agility) ở cấp độ một data system: evolvability (khả năng tiến hóa) [34].


## Summary (Tóm tắt)

Trong chương này, chúng ta đã khám phá một số cách tư duy nền tảng về các ứng dụng data-intensive (ứng dụng thiên về dữ liệu). Những nguyên tắc này sẽ dẫn dắt chúng ta xuyên suốt phần còn lại của cuốn sách, nơi chúng ta đi sâu vào các chi tiết kỹ thuật.

Một ứng dụng phải đáp ứng nhiều yêu cầu khác nhau để trở nên hữu ích. Có những functional requirements (yêu cầu chức năng — những gì nó cần làm, chẳng hạn như cho phép dữ liệu được lưu trữ, truy xuất, tìm kiếm và xử lý theo nhiều cách khác nhau), và một số nonfunctional requirements (yêu cầu phi chức năng — những thuộc tính tổng quát như security (bảo mật), reliability (độ tin cậy), compliance (tuân thủ), scalability (khả năng mở rộng), compatibility (khả năng tương thích) và maintainability (khả năng bảo trì)). Trong chương này, chúng ta đã thảo luận chi tiết về reliability, scalability và maintainability.

Reliability nghĩa là làm cho các hệ thống hoạt động đúng đắn, ngay cả khi có fault (lỗi cục bộ) xảy ra. Fault có thể nằm ở phần cứng (thường mang tính ngẫu nhiên và không tương quan với nhau), ở phần mềm (bug thường mang tính hệ thống và khó xử lý), và ở con người (những người chắc chắn sẽ phạm sai lầm theo thời gian). Các kỹ thuật fault-tolerance (chịu lỗi) có thể che giấu một số loại fault nhất định khỏi người dùng cuối.

Scalability nghĩa là có các chiến lược để giữ cho hiệu năng tốt, ngay cả khi load (tải) tăng lên. Để thảo luận về scalability, trước hết chúng ta cần những cách mô tả load và performance (hiệu năng) một cách định lượng. Chúng ta đã xem xét sơ qua các home timeline của Twitter như một ví dụ về việc mô tả load, và các response time percentile (bách phân vị thời gian phản hồi) như một cách đo lường performance. Trong một hệ thống scalable, bạn có thể bổ sung năng lực xử lý để duy trì độ tin cậy dưới tải cao.

Maintainability có nhiều khía cạnh, nhưng về bản chất, nó là việc làm cho cuộc sống tốt đẹp hơn cho các đội ngũ kỹ thuật và vận hành (engineering and operations teams) cần làm việc với hệ thống. Các abstraction (sự trừu tượng hóa) tốt có thể giúp giảm bớt độ phức tạp và làm cho hệ thống dễ sửa đổi cũng như dễ thích ứng hơn với các tình huống sử dụng mới. Operability (khả năng vận hành) tốt nghĩa là có khả năng quan sát rõ ràng tình trạng sức khỏe của hệ thống, và có những cách thức hiệu quả để quản lý nó.

Đáng tiếc là không có cách khắc phục dễ dàng nào để làm cho các ứng dụng trở nên reliable, scalable hay maintainable. Tuy nhiên, có những pattern (khuôn mẫu) và kỹ thuật nhất định cứ tái xuất hiện trong nhiều loại ứng dụng khác nhau. Trong vài chương tiếp theo, chúng ta sẽ xem xét một số ví dụ về các data system (hệ thống dữ liệu) và phân tích xem chúng vận hành như thế nào để hướng tới những mục tiêu đó.

Về sau trong cuốn sách, ở Phần III, chúng ta sẽ xem xét các pattern dành cho những hệ thống bao gồm nhiều thành phần phối hợp làm việc cùng nhau, chẳng hạn như hệ thống trong Hình 1-1.


