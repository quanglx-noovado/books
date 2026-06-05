# Phần III — Practices (Thực hành)

Nói một cách đơn giản, các SRE (Site Reliability Engineer — kỹ sư đảm bảo độ tin cậy của hệ thống) vận hành các service (dịch vụ) — một tập hợp các hệ thống có liên quan, được vận hành để phục vụ người dùng, dù là người dùng nội bộ hay bên ngoài — và rốt cuộc chịu trách nhiệm về "sức khỏe" của các service này. Vận hành thành công một service đòi hỏi một loạt các hoạt động đa dạng: phát triển các hệ thống monitoring (giám sát), lập kế hoạch capacity (năng lực phục vụ), responding to incidents (ứng phó với sự cố), đảm bảo các root cause (nguyên nhân gốc rễ) của outage (sự cố gián đoạn dịch vụ) được xử lý triệt để, v.v. Phần này bàn về lý thuyết và thực hành trong công việc hằng ngày của một SRE: xây dựng và vận hành các hệ thống điện toán phân tán quy mô lớn.

Chúng ta có thể mô tả đặc điểm "sức khỏe" của một service — theo cách rất giống với cách Abraham Maslow phân loại các nhu cầu của con người [Mas43] — từ những yêu cầu cơ bản nhất cần thiết để một hệ thống hoạt động được như một service, cho đến các cấp độ chức năng cao hơn — cho phép tự hiện thực hóa (self-actualization) và chủ động kiểm soát hướng đi của service thay vì bị động chữa cháy. Cách hiểu này nền tảng đến mức ăn sâu vào cách chúng tôi đánh giá các service tại Google, nhưng nó đã không được phát triển một cách tường minh cho đến khi một số SRE của Google, bao gồm cả người đồng nghiệp cũ của chúng tôi Mikey Dickerson,¹ tạm thời gia nhập một nền văn hóa khác biệt hoàn toàn là chính phủ Hoa Kỳ để giúp vận hành (launch) trang healthcare.gov vào cuối năm 2013 và đầu năm 2014: họ cần một cách để giải thích làm thế nào để tăng độ tin cậy (reliability) của các hệ thống.

Chúng tôi sẽ dùng thứ bậc (hierarchy) này, được minh họa trong Hình III-1, để xem xét các yếu tố góp phần làm cho một service trở nên đáng tin cậy, từ cơ bản nhất đến nâng cao nhất.

_(Hình III-1: Thứ bậc độ tin cậy của service — Service Reliability Hierarchy)_

## Monitoring (Giám sát)

Nếu không có monitoring, bạn không có cách nào để biết liệu service có đang hoạt động hay không; thiếu một hạ tầng monitoring được thiết kế chu đáo, bạn đang "bay mù". Có thể tất cả những ai cố gắng dùng website đều gặp lỗi, hoặc cũng có thể không — nhưng bạn muốn nhận biết được các vấn đề trước khi người dùng của bạn để ý thấy chúng. Chúng tôi bàn về các công cụ và triết lý trong Chương 10, Practical Alerting from Time-Series Data (Cảnh báo thực tiễn từ dữ liệu chuỗi thời gian).

## Incident Response (Ứng phó sự cố)

Các SRE không trực on-call (trực ca xử lý sự cố) chỉ vì lợi ích của việc đó: thay vào đó, sự hỗ trợ on-call là một công cụ mà chúng tôi dùng để hoàn thành sứ mệnh lớn hơn của mình và giữ liên hệ với cách các hệ thống điện toán phân tán thực sự hoạt động (và hỏng hóc!). Nếu có thể tìm ra cách để tự giải thoát mình khỏi việc mang theo pager (máy nhắn tin báo sự cố), chúng tôi sẽ làm. Trong Chương 11, Being On-Call (Trực on-call), chúng tôi giải thích cách chúng tôi cân bằng nhiệm vụ on-call với các trách nhiệm khác của mình.

Một khi bạn đã nhận biết được rằng có vấn đề, làm thế nào để bạn khiến nó biến mất? Điều đó không nhất thiết có nghĩa là sửa nó một lần cho dứt điểm — có thể bạn chỉ cần "cầm máu" bằng cách giảm độ chính xác (precision) của hệ thống hoặc tạm thời tắt một số tính năng, cho phép nó suy giảm một cách "nhẹ nhàng" (gracefully degrade), hoặc có thể bạn chuyển hướng traffic (lưu lượng) sang một instance khác của service đang hoạt động bình thường. Chi tiết của giải pháp mà bạn chọn để triển khai tất yếu sẽ đặc thù cho service và tổ chức của bạn. Tuy nhiên, responding effectively to incidents (ứng phó hiệu quả với sự cố) là điều áp dụng được cho mọi đội nhóm.

Tìm ra điều gì đang trục trặc là bước đầu tiên; chúng tôi đưa ra một cách tiếp cận có cấu trúc trong Chương 12, Effective Troubleshooting (Troubleshooting hiệu quả — chẩn đoán và khắc phục sự cố).

Trong một incident, người ta thường bị cám dỗ buông xuôi theo adrenalin và bắt đầu ứng phó một cách tùy tiện (ad hoc). Chúng tôi khuyên không nên chiều theo cám dỗ này trong Chương 13, Emergency Response (Ứng phó khẩn cấp), và khuyến nghị trong Chương 14, Managing Incidents (Quản lý sự cố), rằng việc quản lý sự cố một cách hiệu quả sẽ giảm thiểu tác động của chúng và hạn chế sự lo lắng do outage gây ra.

## Postmortem and Root-Cause Analysis (Phân tích hậu sự cố và nguyên nhân gốc rễ)

Chúng tôi đặt mục tiêu chỉ nhận cảnh báo (alert) và xử lý thủ công những vấn đề mới mẻ và thú vị mà service của chúng tôi gặp phải; "sửa" cùng một vấn đề hết lần này đến lần khác là điều buồn tẻ đến đáng thương. Trên thực tế, tư duy này là một trong những điểm khác biệt then chốt giữa triết lý SRE và một số môi trường thiên về vận hành (operations-focused) theo lối truyền thống hơn. Chủ đề này được khám phá trong hai chương.

Xây dựng một văn hóa postmortem (phân tích hậu sự cố) không đổ lỗi (blameless) là bước đầu tiên để hiểu điều gì đã trục trặc (và điều gì đã diễn ra tốt đẹp!), như được mô tả trong Chương 15, Postmortem Culture: Learning from Failure (Văn hóa Postmortem: Học hỏi từ thất bại).

Liên quan đến phần thảo luận đó, trong Chương 16, Tracking Outages (Theo dõi các sự cố gián đoạn), chúng tôi mô tả ngắn gọn một công cụ nội bộ, outage tracker (công cụ theo dõi sự cố), cho phép các đội SRE theo dõi các incident production gần đây, nguyên nhân của chúng, và các hành động đã thực hiện để ứng phó với chúng.

## Testing (Kiểm thử)

Một khi đã hiểu điều gì thường hay trục trặc, bước tiếp theo của chúng tôi là cố gắng ngăn chặn nó, bởi vì "phòng bệnh hơn chữa bệnh". Các bộ kiểm thử (test suite) mang lại một phần đảm bảo rằng phần mềm của chúng tôi không phạm phải một số loại lỗi nhất định trước khi nó được phát hành lên production; chúng tôi bàn về cách dùng chúng tốt nhất trong Chương 17, Testing for Reliability (Kiểm thử để đảm bảo độ tin cậy).

## Capacity Planning (Lập kế hoạch năng lực phục vụ)

Trong Chương 18, Software Engineering in SRE (Kỹ thuật phần mềm trong SRE), chúng tôi trình bày một case study (nghiên cứu tình huống) về kỹ thuật phần mềm trong SRE với Auxon, một công cụ để tự động hóa việc capacity planning.

Tiếp nối tự nhiên sau capacity planning, load balancing (cân bằng tải) đảm bảo chúng tôi sử dụng đúng cách phần capacity mà mình đã xây dựng. Chúng tôi bàn về cách các request đến service của chúng tôi được gửi tới các datacenter (trung tâm dữ liệu) trong Chương 19, Load Balancing at the Frontend (Cân bằng tải ở tầng frontend). Sau đó chúng tôi tiếp tục thảo luận trong Chương 20, Load Balancing in the Datacenter (Cân bằng tải trong datacenter) và Chương 21, Handling Overload (Xử lý quá tải), cả hai đều thiết yếu để đảm bảo độ tin cậy của service.

Cuối cùng, trong Chương 22, Addressing Cascading Failures (Xử lý các hỏng hóc dây chuyền), chúng tôi đưa ra lời khuyên để xử lý các cascading failure (hỏng hóc dây chuyền), cả trong thiết kế hệ thống lẫn trong trường hợp service của bạn bị cuốn vào một cascading failure.

## Development (Phát triển)

Một trong những khía cạnh then chốt trong cách tiếp cận Site Reliability Engineering của Google là chúng tôi thực hiện đáng kể công việc thiết kế hệ thống quy mô lớn và kỹ thuật phần mềm ngay bên trong tổ chức.

Trong Chương 23, Managing Critical State: Distributed Consensus for Reliability (Quản lý trạng thái trọng yếu: Đồng thuận phân tán để đảm bảo độ tin cậy), chúng tôi giải thích về distributed consensus (đồng thuận phân tán), thứ mà (dưới hình hài của Paxos) nằm ở lõi của nhiều hệ thống phân tán của Google, bao gồm cả hệ thống Cron phân tán toàn cầu của chúng tôi. Trong Chương 24, Distributed Periodic Scheduling with Cron (Lập lịch định kỳ phân tán với Cron), chúng tôi phác thảo một hệ thống có khả năng mở rộng quy mô tới cả những datacenter trọn vẹn và xa hơn nữa, vốn không phải là một nhiệm vụ dễ dàng.

Chương 25, Data Processing Pipelines (Các pipeline xử lý dữ liệu), thảo luận về các dạng thức khác nhau mà data processing pipeline có thể mang lấy: từ các tác vụ MapReduce chạy một lần theo định kỳ cho đến các hệ thống vận hành gần như thời gian thực (near real-time). Các kiến trúc khác nhau có thể dẫn đến những thách thức bất ngờ và phản trực giác.

Đảm bảo rằng dữ liệu bạn đã lưu vẫn còn đó khi bạn muốn đọc nó chính là cốt lõi của data integrity (tính toàn vẹn dữ liệu); trong Chương 26, Data Integrity: What You Read Is What You Wrote (Tính toàn vẹn dữ liệu: Cái bạn đọc đúng là cái bạn đã ghi), chúng tôi giải thích cách giữ cho dữ liệu được an toàn.

## Product (Sản phẩm)

Cuối cùng, sau khi đã leo lên đỉnh kim tự tháp độ tin cậy, chúng ta nhận thấy mình đang ở vị trí có một sản phẩm dùng được. Trong Chương 27, Reliable Product Launches at Scale (Ra mắt sản phẩm một cách đáng tin cậy ở quy mô lớn), chúng tôi viết về cách Google thực hiện việc ra mắt sản phẩm một cách đáng tin cậy ở quy mô lớn nhằm cố gắng mang lại cho người dùng trải nghiệm tốt nhất có thể ngay từ Ngày Số Không (Day Zero).

## Further Reading from Google SRE (Đọc thêm từ Google SRE)

Như đã thảo luận trước đó, testing là một việc tinh tế, và thực thi nó không đúng cách có thể gây ra những ảnh hưởng lớn đến độ ổn định tổng thể. Trong một bài báo trên ACM [Kri12], chúng tôi giải thích cách Google thực hiện việc kiểm thử khả năng chống chịu (resilience testing) trên toàn công ty để đảm bảo chúng tôi đủ sức trụ vững trước những điều bất ngờ, kể cả khi một cuộc "tận thế zombie" hay một thảm họa nào khác ập đến.

Mặc dù nó thường bị xem như một thứ "ma thuật hắc ám", đầy những bảng tính bí hiểm dùng để "tiên đoán" tương lai, capacity planning dù sao đi nữa vẫn là việc thiết yếu, và như [Hix15a] cho thấy, bạn thực sự không cần đến một quả cầu pha lê để làm đúng việc này.

Cuối cùng, một cách tiếp cận thú vị và mới mẻ đối với bảo mật mạng doanh nghiệp được trình bày chi tiết trong [War14], một sáng kiến nhằm thay thế các mạng intranet đặc quyền (privileged intranet) bằng thông tin xác thực (credential) của thiết bị và người dùng. Được dẫn dắt bởi các SRE ở tầng hạ tầng, đây chắc chắn là một cách tiếp cận đáng ghi nhớ khi bạn xây dựng mạng tiếp theo của mình.

---

¹ Mikey rời Google vào mùa hè năm 2014 để trở thành quản trị viên đầu tiên của US Digital Service (https://www.whitehouse.gov/digital/united-states-digital-service), một cơ quan được lập ra (một phần) nhằm mang các nguyên tắc và thực hành SRE vào các hệ thống CNTT của chính phủ Hoa Kỳ.


# Chương 10 · Practical Alerting from Time-Series Data (Cảnh báo thực tiễn từ dữ liệu time-series)

> Bản dịch tiếng Việt sách **"Site Reliability Engineering"** (Google, O'Reilly 2016). Dịch **đầy đủ, không lược bỏ** (đã qua verify đối chiếu); giữ nguyên thuật ngữ kỹ thuật/SRE tiếng Anh (monitoring, alerting, time-series, Borgmon, rule evaluation, label, vector), kèm giải thích _in nghiêng_ ở chỗ cần ngữ cảnh. Dùng cho mục đích học cá nhân.



_Tác giả: Jamie Wilkinson_
_Biên tập: Kavita Guliani_

_Mong cho các query luôn tuôn chảy, và pager mãi lặng im._
_—Lời chúc truyền thống của dân SRE_

Monitoring (giám sát), tầng đáy của Hierarchy of Production Needs (tháp nhu cầu vận hành production — xem Chương 3), là nền tảng để vận hành một service ổn định. Monitoring cho phép những người sở hữu service đưa ra các quyết định hợp lý về tác động của những thay đổi lên service, áp dụng phương pháp khoa học vào incident response (ứng phó sự cố), và tất nhiên là bảo đảm lý do tồn tại của chính nó: đo lường mức độ phù hợp của service với các mục tiêu kinh doanh (xem Chương 6).

Bất kể một service có được SRE hỗ trợ hay không, nó nên được vận hành trong mối quan hệ cộng sinh với hệ thống monitoring của mình. Nhưng vì gánh trên vai trách nhiệm tối hậu đối với Google Production, các SRE phát triển một hiểu biết đặc biệt sâu sắc về hạ tầng monitoring nâng đỡ service của họ.

Monitoring một hệ thống rất lớn là một thách thức vì một vài lý do:

- Số lượng thành phần (component) cần phân tích quá lớn
- Nhu cầu duy trì gánh nặng bảo trì (maintenance burden) ở mức thấp một cách hợp lý cho các kỹ sư chịu trách nhiệm về hệ thống

Các hệ thống monitoring của Google không chỉ đo lường những metric (chỉ số đo lường) đơn giản, chẳng hạn thời gian phản hồi trung bình của một web server ở châu Âu khi không tải; chúng tôi còn cần hiểu sự phân bố (distribution) của những thời gian phản hồi đó trên toàn bộ các web server trong vùng (region) ấy. Hiểu biết này cho phép chúng tôi nhận diện những yếu tố góp phần tạo nên cái đuôi latency (độ trễ) — latency tail.

> _**Giải thích:** "Latency tail" (đuôi latency) chỉ phần đuôi của biểu đồ phân bố latency — tức một tỷ lệ nhỏ các request chậm bất thường (vd như nhóm 1% chậm nhất, gọi là phân vị thứ 99 hay p99). Giá trị trung bình (average) thường che giấu nhóm này, nên dù trung bình trông đẹp, vẫn có thể có một nhóm người dùng đang phải chịu trải nghiệm tệ._

Ở quy mô mà các hệ thống của chúng tôi vận hành, việc bị cảnh báo (alert) về những lỗi của từng máy đơn lẻ là không thể chấp nhận được, bởi dữ liệu kiểu đó quá nhiễu để có thể hành động được (actionable). Thay vào đó, chúng tôi cố gắng xây dựng những hệ thống đủ vững chãi (robust) trước các lỗi trong những hệ thống mà chúng phụ thuộc vào. Thay vì đòi hỏi phải quản lý nhiều thành phần riêng lẻ, một hệ thống lớn nên được thiết kế để gộp (aggregate) các tín hiệu (signal) lại và tỉa bớt những giá trị ngoại lai (outlier). Chúng tôi cần những hệ thống monitoring cho phép mình alert dựa trên các mục tiêu service ở mức cao (high-level service objective), nhưng vẫn giữ được độ chi tiết (granularity) để khi cần thì soi vào từng thành phần riêng lẻ.

Các hệ thống monitoring của Google đã tiến hóa trong suốt 10 năm, từ mô hình truyền thống gồm các script tùy biến chuyên kiểm tra phản hồi rồi alert — vốn hoàn toàn tách rời khỏi phần hiển thị trực quan các xu hướng — sang một mô hình mới (paradigm mới). Mô hình mới này biến việc thu thập time-series (chuỗi thời gian) thành một vai trò hạng nhất (first-class role) của hệ thống monitoring, và thay thế các script kiểm tra đó bằng một ngôn ngữ giàu khả năng để biến đổi time-series thành các biểu đồ (chart) và alert.

## Sự trỗi dậy của Borgmon (The Rise of Borgmon)

Ít lâu sau khi hạ tầng lập lịch job (job scheduling) là Borg [Ver15] ra đời năm 2003, một hệ thống monitoring mới — Borgmon — được xây dựng để bổ trợ cho nó.

## Time-Series Monitoring bên ngoài Google (Time-Series Monitoring Outside of Google)

Chương này mô tả kiến trúc và giao diện lập trình của một công cụ monitoring nội bộ vốn là nền móng cho sự tăng trưởng và độ tin cậy (reliability) của Google trong gần 10 năm… nhưng điều đó giúp ích gì cho bạn, độc giả thân mến của chúng tôi?

Trong những năm gần đây, monitoring đã trải qua một cuộc Bùng nổ Cambri (Cambrian Explosion — ý chỉ sự bùng nổ đa dạng đột ngột): Riemann, Heka, Bosun, và Prometheus đã xuất hiện như những công cụ mã nguồn mở (open source) rất giống với kiểu alerting dựa trên time-series của Borgmon. Đặc biệt, Prometheus¹ có nhiều điểm tương đồng với Borgmon, nhất là khi bạn so sánh hai ngôn ngữ rule (luật) của chúng. Các nguyên lý về thu thập biến (variable collection) và đánh giá rule (rule evaluation) vẫn giữ nguyên xuyên suốt tất cả những công cụ này, và cung cấp một môi trường để bạn có thể thử nghiệm, và hy vọng là đưa được vào production, những ý tưởng mà chương này gợi mở.

Thay vì chạy các script tùy biến để phát hiện lỗi hệ thống, Borgmon dựa vào một định dạng phơi bày dữ liệu chung (common data exposition format); điều này cho phép thu thập dữ liệu hàng loạt (mass data collection) với overhead (chi phí phụ trội) thấp và tránh được các chi phí của việc chạy tiến trình con (subprocess) và thiết lập kết nối mạng. Chúng tôi gọi đây là white-box monitoring (giám sát hộp trắng — giám sát từ bên trong dựa trên các metric mà chính ứng dụng phơi bày ra; xem Chương 6 để so sánh white-box và black-box monitoring).

Dữ liệu này được dùng vừa để vẽ biểu đồ vừa để tạo alert, cả hai đều được thực hiện bằng các phép số học đơn giản. Vì việc thu thập không còn nằm trong một tiến trình tồn tại ngắn ngủi (short-lived process) nữa, lịch sử dữ liệu đã thu thập cũng có thể được dùng cho việc tính toán alert đó. Những đặc tính này giúp đạt được mục tiêu đơn giản (simplicity) đã mô tả ở Chương 6. Chúng cho phép giữ overhead của hệ thống ở mức thấp, để những người vận hành các service có thể duy trì sự nhanh nhẹn (agile) và phản ứng kịp với những thay đổi liên tục trong hệ thống khi nó lớn lên.

Để tạo điều kiện cho việc thu thập hàng loạt, định dạng metric đã phải được chuẩn hóa. Một phương pháp cũ hơn để export (xuất) trạng thái nội bộ (gọi là varz)² đã được chính thức hóa nhằm cho phép thu thập tất cả metric từ một target (mục tiêu) trong một lần fetch HTTP duy nhất. Ví dụ, để xem một trang metric một cách thủ công, bạn có thể dùng lệnh sau:

```
% curl http://webserver:80/varz
http_requests 37
errors_total 12
```

Một Borgmon có thể thu thập dữ liệu từ những Borgmon khác,³ nên chúng tôi có thể xây dựng các phân cấp (hierarchy) đi theo topology (cấu trúc liên kết) của service, gộp và tóm lược thông tin rồi loại bỏ bớt một số dữ liệu một cách có chiến lược ở mỗi tầng. Thông thường, một team chạy một Borgmon duy nhất cho mỗi cluster, và một cặp ở mức global (toàn cục). Một số service rất lớn còn phân mảnh (shard) xuống dưới mức cluster thành nhiều Borgmon thu gom (scraper Borgmon), rồi những Borgmon này lại đẩy dữ liệu lên Borgmon ở mức cluster.

## Trang bị đo đạc cho ứng dụng (Instrumentation of Applications)

Bộ xử lý HTTP `/varz` chỉ đơn giản liệt kê tất cả các biến đã export dưới dạng văn bản thuần (plain text), gồm các cặp key và value cách nhau bằng dấu cách, mỗi cặp một dòng. Một phần mở rộng về sau đã thêm vào kiểu biến ánh xạ (mapped variable), cho phép bên export định nghĩa nhiều label (nhãn) trên một tên biến, rồi export ra một bảng các giá trị hoặc một histogram (biểu đồ phân bố). Một biến kiểu map trông như sau, thể hiện 25 phản hồi HTTP 200 và 12 phản hồi HTTP 500:

```
http_responses map:code 200:25 404:0 500:12
```

Việc thêm một metric vào chương trình chỉ cần một khai báo (declaration) duy nhất ngay tại chỗ trong code nơi cần metric đó.

Nhìn lại, có thể thấy rõ rằng giao diện văn bản không lược đồ (schemaless textual interface) này khiến rào cản để thêm instrumentation (trang bị đo đạc) mới trở nên rất thấp, đây là một điểm tích cực cho cả team kỹ thuật phần mềm lẫn team SRE. Tuy nhiên, điều này phải đánh đổi với công sức bảo trì về lâu dài; việc tách rời định nghĩa biến khỏi cách dùng nó trong các rule của Borgmon đòi hỏi quản lý thay đổi (change management) cẩn thận. Trên thực tế, sự đánh đổi này tỏ ra thỏa đáng, vì các công cụ để xác thực (validate) và sinh ra rule cũng đã được viết.⁴

## Export các biến (Exporting Variables)

Gốc rễ "web" của Google ăn rất sâu: mỗi ngôn ngữ chính được dùng tại Google đều có một bản hiện thực (implementation) của giao diện biến export, thứ tự động đăng ký một cách "thần kỳ" với HTTP server vốn được tích hợp sẵn vào mọi binary của Google theo mặc định.⁵ Các thực thể (instance) của biến cần export cho phép người viết server thực hiện những thao tác hiển nhiên như cộng thêm một lượng vào giá trị hiện tại, gán một key về một giá trị cụ thể, v.v. Thư viện `expvar` của Go⁶ cùng dạng output JSON của nó có một biến thể của API này.

## Thu thập dữ liệu đã export (Collection of Exported Data)

Để tìm ra các target của mình, một instance Borgmon được cấu hình với một danh sách target sử dụng một trong nhiều phương pháp phân giải tên (name resolution).⁷ Danh sách target thường có tính động (dynamic), nên việc dùng service discovery (khám phá dịch vụ) làm giảm chi phí duy trì nó và cho phép việc monitoring mở rộng quy mô (scale).

Theo các khoảng thời gian định trước, Borgmon fetch URI `/varz` trên từng target, giải mã (decode) kết quả, và lưu các giá trị vào bộ nhớ. Borgmon còn rải việc thu thập từ mỗi instance trong danh sách target ra trên toàn bộ khoảng thời gian, sao cho việc thu thập từ mỗi target không diễn ra đồng loạt nhịp bước (in lockstep) với các target ngang hàng.

Borgmon cũng ghi lại những biến "tổng hợp" (synthetic variable) cho mỗi target nhằm xác định:

- Tên có được phân giải ra một host và port hay không
- Target có phản hồi một lần thu thập hay không
- Target có phản hồi một health check (kiểm tra sức khỏe) hay không
- Thời điểm việc thu thập kết thúc

Những biến synthetic này giúp dễ dàng viết các rule để phát hiện xem các task đang được monitor có bị mất khả dụng (unavailable) hay không.

Một điều thú vị là varz khá khác biệt so với SNMP (Simple Networking Monitoring Protocol — Giao thức Giám sát Mạng Đơn giản), thứ vốn "được thiết kế […] để có yêu cầu truyền tải tối thiểu và để tiếp tục hoạt động khi hầu hết các ứng dụng mạng khác đã hỏng" [Mic03]. Việc scrape (cào, thu gom) các target qua HTTP dường như đi ngược lại nguyên lý thiết kế này; tuy nhiên, kinh nghiệm cho thấy điều này hiếm khi là vấn đề.⁸ Bản thân hệ thống vốn đã được thiết kế để vững chãi trước các lỗi mạng và lỗi máy, và Borgmon cho phép các kỹ sư viết những rule alert thông minh hơn bằng cách dùng chính lỗi thu thập (collection failure) làm một tín hiệu.

---

¹ Prometheus là một hệ thống monitoring và cơ sở dữ liệu time-series mã nguồn mở, có tại http://prometheus.io.

² Google ra đời ở Mỹ, nên chúng tôi phát âm từ này là "var-zee".

³ Dạng số nhiều của Borgmon vẫn là Borgmon, giống như từ "sheep" (cừu).

⁴ Nhiều team không thuộc SRE dùng một bộ sinh code (generator) để tạo ra phần khung mẫu (boilerplate) ban đầu cùng các bản cập nhật về sau, và họ thấy bộ sinh này dễ dùng hơn nhiều (dù kém mạnh mẽ hơn) so với chỉnh sửa trực tiếp các rule.

⁵ Nhiều ứng dụng khác cũng dùng chính giao thức dịch vụ của chúng để export trạng thái nội bộ. OpenLDAP export thông qua cây con `cn=Monitor`; MySQL có thể báo cáo trạng thái bằng một truy vấn `SHOW VARIABLES`; Apache có bộ xử lý `mod_status` của nó.

⁶ https://golang.org/pkg/expvar/

⁷ Borg Name System (BNS) được mô tả ở Chương 2.



## Lưu trữ trong Time-Series Arena (Storage in the Time-Series Arena)

Một service (dịch vụ) thường được tạo thành từ nhiều binary chạy dưới dạng nhiều task, trên nhiều máy, trong nhiều cluster (cụm máy). Borgmon cần giữ cho toàn bộ dữ liệu đó được sắp xếp ngăn nắp, đồng thời cho phép truy vấn (query) và cắt lát (slice) dữ liệu đó một cách linh hoạt.

Borgmon lưu toàn bộ dữ liệu trong một in-memory database (cơ sở dữ liệu nằm trong bộ nhớ), được checkpoint (chụp ảnh trạng thái) định kỳ xuống đĩa. Các data point (điểm dữ liệu) có dạng `(timestamp, value)` (mốc thời gian, giá trị), và được lưu trong những danh sách theo thứ tự thời gian gọi là time-series (chuỗi thời gian), và mỗi time-series được đặt tên bằng một tập label (nhãn) duy nhất, có dạng `name=value`.

Như trình bày ở Hình 10-1, một time-series về mặt khái niệm là một ma trận số một chiều, tiến triển theo thời gian. Khi bạn thêm các hoán vị của label vào time-series này, ma trận trở thành đa chiều.

> _**Giải thích:** Hãy hình dung time-series như một dòng số đo ghi lại theo từng phút (ví dụ: số lỗi mỗi phút) — đó là "một chiều". Nếu bạn ghi riêng số lỗi cho từng máy chủ, từng vùng, từng loại lỗi... thì mỗi tổ hợp label tạo thêm một "trục", biến nó thành bảng số đa chiều — giống như từ một sổ ghi tổng nhiệt độ phòng, bạn tách thành nhiều cột theo từng phòng, từng tầng, từng tòa nhà._

_(Hình 10-1: Một time-series cho các lỗi, được gán label theo host gốc nơi mỗi lỗi được thu thập.)_

Trên thực tế, cấu trúc này là một khối bộ nhớ có kích thước cố định, gọi là time-series arena (vùng nhớ chứa time-series), kèm một garbage collector (bộ dọn rác) sẽ loại bỏ các entry cũ nhất khi arena đã đầy. Khoảng thời gian giữa entry mới nhất và entry cũ nhất trong arena là horizon (tầm chứa), cho biết có bao nhiêu dữ liệu truy vấn được giữ trong RAM. Thông thường, Borgmon ở cấp datacenter (trung tâm dữ liệu) và Borgmon toàn cục được định cỡ để giữ khoảng 12 giờ dữ liệu⁹ phục vụ việc render (vẽ) các console, và giữ ít thời gian hơn nhiều nếu chúng là các collector shard (mảnh thu thập) ở cấp thấp nhất. Yêu cầu bộ nhớ cho một data point đơn lẻ khoảng 24 byte, nên ta có thể chứa 1 triệu time-series duy nhất trong 12 giờ ở mức lấy mẫu 1 phút/lần với chưa tới 17 GB RAM.

Định kỳ, trạng thái nằm trong bộ nhớ được lưu trữ (archive) sang một hệ thống bên ngoài gọi là Time-Series Database (TSDB — cơ sở dữ liệu time-series). Borgmon có thể query TSDB để lấy dữ liệu cũ hơn, và tuy chậm hơn, TSDB rẻ hơn và lớn hơn RAM của một Borgmon.

## Label và Vector (Labels and Vectors)

Như minh họa ở time-series ví dụ trong Hình 10-2, các time-series được lưu dưới dạng các chuỗi số và timestamp, mà ta gọi là vector. Giống như các vector trong đại số tuyến tính, các vector này là những lát cắt và mặt cắt ngang của ma trận data point đa chiều trong arena. Về mặt khái niệm, có thể bỏ qua các timestamp, bởi vì các giá trị được chèn vào vector tại những khoảng thời gian đều đặn — ví dụ: cách nhau 1 giây, 10 giây, hoặc 1 phút.

_(Hình 10-2: Một time-series ví dụ.)_

Tên của một time-series là một labelset (tập label), bởi vì nó được hiện thực hóa dưới dạng một tập các label biểu diễn thành các cặp `key=value`. Một trong các label này chính là tên biến (variable name), tức key xuất hiện trên trang varz.

Một vài tên label được khai báo là quan trọng. Để một time-series trong time-series database có thể nhận diện được, nó phải có ít nhất các label sau:

`var`

Tên của biến (variable)

`job`

Tên đặt cho loại server đang được monitor (giám sát)

`service`

Một tập hợp các job được định nghĩa khá lỏng lẻo, cùng cung cấp một service cho người dùng, dù là nội bộ hay bên ngoài

`zone`

Một quy ước (convention) của Google, chỉ vị trí (thường là datacenter) của Borgmon đã thực hiện việc thu thập biến này

Gộp lại, các biến này trông đại khái như sau, gọi là variable expression (biểu thức biến):

```
{var=http_requests,job=webserver,instance=host0:80,service=web,zone=us-west}
```

Một truy vấn cho một time-series không đòi hỏi phải chỉ định toàn bộ các label này, và một lần tìm kiếm theo labelset sẽ trả về tất cả các time-series khớp dưới dạng một vector. Vậy nên ta có thể trả về một vector kết quả bằng cách bỏ label `instance` khỏi truy vấn phía trên, nếu trong cluster có nhiều hơn một instance. Ví dụ:

```
{var=http_requests,job=webserver,service=web,zone=us-west}
```

có thể cho ra kết quả gồm năm hàng trong một vector, với giá trị mới nhất trong time-series như sau:

```
{var=http_requests,job=webserver,instance=host0:80,service=web,zone=us-west} 10
{var=http_requests,job=webserver,instance=host1:80,service=web,zone=us-west} 9
{var=http_requests,job=webserver,instance=host2:80,service=web,zone=us-west} 11
{var=http_requests,job=webserver,instance=host3:80,service=web,zone=us-west} 0
{var=http_requests,job=webserver,instance=host4:80,service=web,zone=us-west} 10
```

Label có thể được thêm vào một time-series từ:

- Tên của target (mục tiêu), ví dụ: `job` và `instance`
- Bản thân target, ví dụ: thông qua các biến có giá trị dạng map (map-valued variable)
- Cấu hình (configuration) của Borgmon, ví dụ: các chú thích về vị trí hoặc việc đặt lại label (relabeling)
- Các Borgmon rule (luật Borgmon) đang được đánh giá (evaluate)

Ta cũng có thể truy vấn time-series theo thời gian, bằng cách chỉ định một khoảng thời lượng (duration) cho variable expression:

```
{var=http_requests,job=webserver,service=web,zone=us-west}[10m]
```

Câu này trả về lịch sử 10 phút gần nhất của các time-series khớp với biểu thức. Nếu ta đang thu thập data point mỗi phút một lần, ta sẽ kỳ vọng trả về 10 data point trong một cửa sổ 10 phút, như sau:¹⁰

```
{var=http_requests,job=webserver,instance=host0:80, ...} 0 1 2 3 4 5 6 7 8 9 10
{var=http_requests,job=webserver,instance=host1:80, ...} 0 1 2 3 4 4 5 6 7 8 9
{var=http_requests,job=webserver,instance=host2:80, ...} 0 1 2 3 5 6 7 8 9 9 11
{var=http_requests,job=webserver,instance=host3:80, ...} 0 0 0 0 0 0 0 0 0 0 0
{var=http_requests,job=webserver,instance=host4:80, ...} 0 1 2 3 4 5 6 7 8 9 10
```

## Đánh giá luật (Rule Evaluation)

Borgmon thực ra chỉ là một chiếc máy tính có thể lập trình được, với một chút "syntactic sugar" (cú pháp đường, tức cú pháp viết cho tiện) cho phép nó tạo ra các alert (cảnh báo). Các thành phần thu thập và lưu trữ dữ liệu đã mô tả ở trên chỉ là những "cái ác cần thiết" để chiếc máy tính lập trình được ấy cuối cùng phù hợp với mục đích làm một hệ thống monitoring. :)

> Việc tập trung hóa (centralize) khâu đánh giá luật vào trong một hệ thống monitoring, thay vì ủy thác nó cho các subprocess (tiến trình con) được fork ra, có nghĩa là các phép tính có thể chạy song song trên nhiều target tương tự nhau. Cách làm này giữ cho cấu hình tương đối nhỏ về kích thước (ví dụ: bằng cách loại bỏ sự trùng lặp mã), nhưng vẫn mạnh mẽ hơn nhờ khả năng biểu đạt của nó.

Mã chương trình Borgmon, còn gọi là Borgmon rule, gồm các biểu thức đại số đơn giản tính ra time-series từ các time-series khác. Các luật này có thể khá mạnh mẽ bởi vì chúng có thể truy vấn lịch sử của một time-series đơn lẻ (tức trục thời gian), truy vấn nhiều tập con label khác nhau từ nhiều time-series cùng lúc (tức trục không gian), và áp dụng nhiều phép toán.

Các luật chạy trong một threadpool (nhóm luồng) song song nếu có thể, nhưng phụ thuộc vào thứ tự khi dùng các luật đã định nghĩa trước đó làm đầu vào. Kích thước của các vector mà các biểu thức truy vấn của chúng trả về cũng quyết định tổng thời gian chạy (runtime) của một luật. Do đó, thông thường người ta có thể thêm tài nguyên CPU vào một Borgmon task để đáp ứng khi nó chạy chậm. Để hỗ trợ phân tích chi tiết hơn, các internal metric (chỉ số nội bộ) về runtime của các luật được export ra ngoài nhằm phục vụ việc debug hiệu năng và monitoring chính hệ thống monitoring.

Aggregation (tổng hợp) là nền tảng của khâu đánh giá luật trong một môi trường phân tán. Aggregation đòi hỏi lấy tổng của một tập time-series từ các task trong một job để xử lý job đó như một khối thống nhất. Từ các tổng đó, có thể tính ra các tỷ lệ (rate) tổng thể. Ví dụ, tổng tỷ lệ queries-per-second (truy vấn mỗi giây) của một job trong một datacenter là tổng của tất cả các rate of change (tỷ lệ thay đổi)¹¹ của tất cả các bộ đếm (counter) truy vấn.¹²

> _**Giải thích:** Một job gồm nhiều task chạy song song; mỗi task chỉ thấy phần lưu lượng của riêng nó. Aggregation chính là phép "cộng dồn" số liệu của tất cả các task lại để có bức tranh toàn cảnh của cả job — giống như muốn biết tổng doanh thu của một chuỗi cửa hàng thì phải cộng doanh thu của từng chi nhánh._

> Counter (bộ đếm) là bất kỳ biến nào không-giảm-một-cách-đơn-điệu — nói cách khác, counter chỉ tăng giá trị. Còn gauge (đồng hồ đo) thì có thể nhận bất kỳ giá trị nào tùy thích. Counter đo các giá trị tăng dần, chẳng hạn tổng số kilômét đã đi, trong khi gauge thể hiện trạng thái hiện tại, chẳng hạn lượng nhiên liệu còn lại hay tốc độ hiện thời. Khi thu thập dữ liệu kiểu Borgmon, dùng counter thì tốt hơn, bởi vì chúng không mất đi ý nghĩa khi có sự kiện xảy ra giữa các khoảng lấy mẫu (sampling interval). Nếu có bất kỳ hoạt động hay thay đổi nào xảy ra giữa các khoảng lấy mẫu, một lần thu thập gauge nhiều khả năng sẽ bỏ sót hoạt động đó.

> _**Giải thích:** Counter giống như công-tơ-mét trên ô tô — luôn cộng dồn, không bao giờ giảm; dù bạn chỉ đọc nó mỗi giờ một lần, hiệu số giữa hai lần đọc vẫn cho biết chính xác đã đi bao nhiêu km. Gauge giống như kim báo tốc độ — nếu giữa hai lần liếc nhìn bạn có vọt ga rồi phanh lại, kim đã trở về cũ và bạn không hề hay biết đợt vọt ga đó._

Với một web server ví dụ, ta có thể muốn alert khi cluster web server bắt đầu phục vụ nhiều lỗi hơn — tính theo phần trăm số request — so với mức ta cho là bình thường; hay nói chính xác hơn về mặt kỹ thuật, là khi tổng tỷ lệ của các mã trả về khác HTTP-200 trên mọi task trong cluster, chia cho tổng tỷ lệ của các request đến mọi task trong cluster đó, lớn hơn một giá trị nào đó.

Điều này được thực hiện bằng cách:

1. Aggregate các tỷ lệ của các response code (mã phản hồi) trên tất cả các task, xuất ra một vector các tỷ lệ tại thời điểm đó, mỗi tỷ lệ cho một mã.
2. Tính tổng tỷ lệ lỗi (total error rate) bằng tổng của vector đó, xuất ra một giá trị duy nhất cho cluster tại thời điểm đó. Tổng tỷ lệ lỗi này loại trừ mã 200 ra khỏi tổng, vì nó không phải là lỗi.
3. Tính tỷ lệ lỗi-trên-request cho toàn cluster, bằng cách chia tổng tỷ lệ lỗi cho tỷ lệ các request đã đến, và một lần nữa xuất ra một giá trị duy nhất cho cluster tại thời điểm đó.

Mỗi đầu ra này tại một thời điểm sẽ được nối thêm (append) vào variable expression được đặt tên của nó, qua đó tạo ra time-series mới. Nhờ vậy, sau này ta sẽ có thể xem lại lịch sử của các tỷ lệ lỗi (error rate) và tỷ số lỗi (error ratio) vào lúc khác.

Các luật tính tỷ lệ request sẽ được viết bằng ngôn ngữ luật của Borgmon như sau:

```
rules <<<
# Compute the rate of requests for each task from the count of requests
{var=task:http_requests:rate10m,job=webserver} =
  rate({var=http_requests,job=webserver}[10m]);
# Sum the rates to get the aggregate rate of queries for the cluster;
# ‘without instance’ instructs Borgmon to remove the instance label
# from the right hand side.
{var=dc:http_requests:rate10m,job=webserver} =
  sum without instance({var=task:http_requests:rate10m,job=webserver})
>>>
```

---

⁸ Nhắc lại ở Chương 6 về sự phân biệt giữa việc alert dựa trên triệu chứng (symptom) và alert dựa trên nguyên nhân (cause).

⁹ Con số horizon 12 giờ này là một "magic number" (con số định sẵn theo kinh nghiệm), nhằm có đủ thông tin để debug một incident (sự cố) ngay trong RAM phục vụ truy vấn nhanh mà không tốn quá nhiều RAM.

¹⁰ Các label `service` và `zone` được lược bỏ ở đây cho gọn, nhưng chúng vẫn hiện diện trong biểu thức trả về.

¹¹ Việc tính tổng của các tỷ lệ (sum of rates) thay vì tỷ lệ của tổng (rate of sums) giúp bảo vệ kết quả khỏi tình trạng counter bị reset hoặc dữ liệu bị thiếu, có lẽ do một task khởi động lại hoặc một lần thu thập dữ liệu thất bại.

¹² Mặc dù không định kiểu (untyped), phần lớn các varz là các counter đơn giản. Hàm `rate` của Borgmon xử lý tất cả các trường hợp biên (corner case) của việc counter bị reset.


Hàm `rate()` nhận biểu thức bên trong và trả về tổng delta (độ chênh lệch) chia cho tổng thời gian giữa giá trị sớm nhất và muộn nhất.

Với dữ liệu time-series (chuỗi thời gian) ví dụ từ truy vấn ở phần trước, kết quả cho rule (quy tắc) `task:http_requests:rate10m` sẽ trông như sau:[^13]

```
{var=task:http_requests:rate10m,job=webserver,instance=host0:80, ...} 1
{var=task:http_requests:rate10m,job=webserver,instance=host2:80, ...} 0.9
{var=task:http_requests:rate10m,job=webserver,instance=host3:80, ...} 1.1
{var=task:http_requests:rate10m,job=webserver,instance=host4:80, ...} 0
{var=task:http_requests:rate10m,job=webserver,instance=host5:80, ...} 1
```

và kết quả cho rule `dc:http_requests:rate10m` sẽ là:

```
{var=dc:http_requests:rate10m,job=webserver,service=web,zone=us-west} 4
```

bởi vì rule thứ hai dùng rule thứ nhất làm đầu vào.

Label (nhãn) `instance` giờ đây không còn xuất hiện trong kết quả đầu ra, đã bị aggregation rule (quy tắc tổng hợp) loại bỏ. Nếu nó vẫn còn trong rule, thì Borgmon sẽ không thể cộng năm hàng lại với nhau.

> _**Giải thích:** Khi tổng hợp (sum) nhiều time-series lại thành một, ta phải gỡ bỏ những label làm chúng khác biệt nhau (như `instance` — định danh từng máy). Nếu giữ `instance`, mỗi hàng vẫn mang một định danh riêng nên Borgmon coi chúng là các chuỗi tách biệt và không gộp được; gỡ bỏ `instance` để toàn bộ năm hàng trở thành "cùng một nhóm" và cộng dồn được._

Trong các ví dụ này, chúng ta dùng một cửa sổ thời gian (time window) bởi vì ta đang làm việc với các điểm rời rạc trong time-series, chứ không phải với các hàm liên tục. Cách làm này khiến việc tính toán rate dễ dàng hơn so với việc thực hiện phép tính vi tích phân, nhưng cũng có nghĩa là để tính một rate, ta cần chọn một số lượng điểm dữ liệu đủ lớn. Chúng ta cũng phải tính đến khả năng một vài lần thu thập (collection) gần đây đã thất bại. Hãy nhớ lại rằng ký pháp biểu thức biến lịch sử (historical variable expression notation) dùng khoảng `[10m]` để tránh việc thiếu hụt các điểm dữ liệu do lỗi thu thập gây ra.

Ví dụ này cũng dùng một quy ước của Google nhằm giúp dễ đọc hơn. Mỗi tên biến được tính toán chứa một bộ ba thành phần ngăn cách bởi dấu hai chấm, chỉ ra mức độ tổng hợp (aggregation level), tên biến, và phép toán đã tạo ra tên đó. Trong ví dụ này, các biến ở vế trái là "task HTTP requests 10-minute rate" (rate HTTP requests trong 10 phút ở mức task) và "datacenter HTTP requests 10-minute rate" (rate HTTP requests trong 10 phút ở mức datacenter).

Giờ đây khi đã biết cách tạo ra một rate của các truy vấn, ta có thể dựa trên đó để cũng tính được một rate của các lỗi, và sau đó ta có thể tính tỷ lệ (ratio) giữa số phản hồi và số yêu cầu để hiểu dịch vụ đang làm được bao nhiêu công việc hữu ích. Ta có thể so sánh rate của tỷ lệ lỗi này với service level objective (SLO — mục tiêu mức dịch vụ) của mình (xem Chương 4) và phát cảnh báo (alert) nếu mục tiêu này bị bỏ lỡ hoặc có nguy cơ bị bỏ lỡ:

[^13]: Các label `service` và `zone` được lược bỏ cho gọn.

```
rules <<<
# Compute a rate per task and per ‘code’ label
{var=task:http_responses:rate10m,job=webserver} =
  rate by code({var=http_responses,job=webserver}[10m]);
# Compute a cluster level response rate per ‘code’ label
{var=dc:http_responses:rate10m,job=webserver} =
  sum without instance({var=task:http_responses:rate10m,job=webserver});
# Compute a new cluster level rate summing all non 200 codes
{var=dc:http_errors:rate10m,job=webserver} = sum without code(
  {var=dc:http_responses:rate10m,job=webserver,code=!/200/};
# Compute the ratio of the rate of errors to the rate of requests
{var=dc:http_errors:ratio_rate10m,job=webserver} =
  {var=dc:http_errors:rate10m,job=webserver}
    /
  {var=dc:http_requests:rate10m,job=webserver};
>>>
```

Một lần nữa, phép tính này thể hiện quy ước thêm hậu tố vào tên biến time-series mới bằng chính phép toán đã tạo ra nó. Kết quả này được đọc là "datacenter HTTP errors 10 minute ratio of rates" (tỷ lệ giữa các rate của lỗi HTTP trong 10 phút ở mức datacenter).

Đầu ra của các rule này có thể trông như sau:[^14]

```
{var=task:http_responses:rate10m,job=webserver}
{var=task:http_responses:rate10m,job=webserver,code=200,instance=host0:80, ...} 1
{var=task:http_responses:rate10m,job=webserver,code=500,instance=host0:80, ...} 0
{var=task:http_responses:rate10m,job=webserver,code=200,instance=host1:80, ...} 0.5
{var=task:http_responses:rate10m,job=webserver,code=500,instance=host1:80, ...} 0.4
{var=task:http_responses:rate10m,job=webserver,code=200,instance=host2:80, ...} 1
{var=task:http_responses:rate10m,job=webserver,code=500,instance=host2:80, ...} 0.1
{var=task:http_responses:rate10m,job=webserver,code=200,instance=host3:80, ...} 0
{var=task:http_responses:rate10m,job=webserver,code=500,instance=host3:80, ...} 0
{var=task:http_responses:rate10m,job=webserver,code=200,instance=host4:80, ...} 0.9
{var=task:http_responses:rate10m,job=webserver,code=500,instance=host4:80, ...} 0.1

{var=dc:http_responses:rate10m,job=webserver}
{var=dc:http_responses:rate10m,job=webserver,code=200, ...} 3.4
{var=dc:http_responses:rate10m,job=webserver,code=500, ...} 0.6

{var=dc:http_responses:rate10m,job=webserver,code=!/200/}
{var=dc:http_responses:rate10m,job=webserver,code=500, ...} 0.6

{var=dc:http_errors:rate10m,job=webserver}
{var=dc:http_errors:rate10m,job=webserver, ...} 0.6

{var=dc:http_errors:ratio_rate10m,job=webserver}
{var=dc:http_errors:ratio_rate10m,job=webserver} 0.15
```

Đầu ra ở trên cho thấy truy vấn trung gian trong rule `dc:http_errors:rate10m` lọc ra các error code (mã lỗi) khác 200. Mặc dù giá trị của các biểu thức là như nhau, hãy để ý rằng label `code` được giữ lại ở chuỗi này nhưng bị loại bỏ ở chuỗi kia.

Như đã đề cập trước đó, các rule của Borgmon tạo ra time-series mới, vì vậy kết quả của các phép tính được lưu giữ trong khu vực time-series (time-series arena) và có thể được kiểm tra giống hệt như các time-series nguồn. Khả năng này cho phép truy vấn, đánh giá và khám phá theo kiểu ad hoc (tùy biến tức thời) dưới dạng bảng hoặc biểu đồ. Đây là một tính năng hữu ích để debug (gỡ lỗi) khi đang on-call (trực hệ thống), và nếu các truy vấn ad hoc này tỏ ra hữu ích, chúng có thể được biến thành các biểu đồ trực quan cố định trên một service console (bảng điều khiển dịch vụ).

[^14]: Các label `service` và `zone` được lược bỏ cho gọn.


## Alerting (Cảnh báo)

Khi một alerting rule (quy tắc cảnh báo) được một Borgmon đánh giá, kết quả sẽ hoặc là true (đúng) — trong trường hợp đó alert được kích hoạt — hoặc là false (sai). Kinh nghiệm cho thấy các alert có thể "flap" (rung — bật/tắt trạng thái liên tục rất nhanh); do đó, các rule cho phép thiết lập một khoảng thời gian tối thiểu mà alerting rule phải đúng trước khi alert được gửi đi. Thông thường, khoảng thời gian này được đặt bằng ít nhất hai chu kỳ đánh giá rule (rule evaluation cycle) để đảm bảo không có lần thu thập nào bị bỏ lỡ gây ra cảnh báo sai.

Ví dụ sau đây tạo ra một alert khi tỷ lệ lỗi trong 10 phút vượt quá 1% và tổng số lỗi vượt quá 1:

```
rules <<<
  {var=dc:http_errors:ratio_rate10m,job=webserver} > 0.01
    and by job, error
  {var=dc:http_errors:rate10m,job=webserver} > 1
  for 2m
    => ErrorRatioTooHigh
  details "webserver error ratio at [[trigger_value]]"
  labels {severity=page};
>>>
```

Ví dụ của chúng ta giữ rate của tỷ lệ (ratio rate) ở mức 0.15, vốn vượt khá xa ngưỡng 0.01 trong alerting rule. Tuy nhiên, số lỗi tại thời điểm này không lớn hơn 1, nên alert sẽ không kích hoạt. Một khi số lỗi vượt quá 1, alert sẽ chuyển sang trạng thái pending (chờ) trong hai phút để đảm bảo đây không phải là một trạng thái thoáng qua, và chỉ khi đó nó mới fire (phát đi).

Alert rule chứa một template (mẫu) nhỏ để điền vào một thông điệp chứa thông tin ngữ cảnh: alert này dành cho job nào, tên của alert, giá trị số của rule kích hoạt, v.v. Thông tin ngữ cảnh được Borgmon điền vào khi alert fire và được gửi đi trong Alert RPC (lời gọi thủ tục từ xa cho cảnh báo).

Borgmon được kết nối với một dịch vụ chạy tập trung, gọi là Alertmanager, dịch vụ này nhận các Alert RPC khi rule lần đầu kích hoạt, rồi nhận lại lần nữa khi alert được coi là đang "firing" (đang phát). Alertmanager chịu trách nhiệm định tuyến thông báo alert đến đúng đích. Alertmanager có thể được cấu hình để làm những việc sau:

- Ức chế (inhibit) một số alert nhất định khi những alert khác đang active (đang hoạt động)
- Khử trùng lặp (deduplicate) các alert đến từ nhiều Borgmon mà có cùng labelset (tập nhãn)
- Gom vào (fan-in) hoặc tỏa ra (fan-out) các alert dựa trên labelset của chúng khi nhiều alert có labelset tương tự nhau cùng fire

Như đã mô tả trong Chương 6, các nhóm gửi những alert đáng phát pager (page-worthy alert) của họ đến lượt trực on-call (on-call rotation), và gửi những alert quan trọng nhưng dưới mức nghiêm trọng (subcritical) đến hàng đợi ticket (ticket queue) của họ. Tất cả các alert khác nên được giữ lại làm dữ liệu mang tính thông tin cho các status dashboard (bảng theo dõi trạng thái).

Một hướng dẫn toàn diện hơn về thiết kế alert có thể được tìm thấy trong Chương 4.


## Phân mảnh hình trạng giám sát (Sharding the Monitoring Topology)

Một Borgmon cũng có thể nhập (import) dữ liệu time-series từ các Borgmon khác. Mặc dù người ta có thể thử thu thập từ tất cả các task trong một dịch vụ trên phạm vi toàn cục (globally), nhưng làm như vậy sẽ nhanh chóng trở thành nút thắt cổ chai về khả năng mở rộng (scaling bottleneck) và đưa một điểm lỗi đơn lẻ (single point of failure) vào trong thiết kế. Thay vào đó, một giao thức streaming (truyền theo luồng) được dùng để truyền dữ liệu time-series giữa các Borgmon, giúp tiết kiệm thời gian CPU và số byte mạng so với định dạng `varz` dựa trên văn bản. Một mô hình triển khai điển hình kiểu này dùng hai Borgmon toàn cục (global) trở lên cho việc tổng hợp ở tầng cao nhất (top-level aggregation) và một Borgmon trong mỗi datacenter để giám sát tất cả các job đang chạy tại địa điểm đó. (Google chia mạng production thành các zone (vùng) cho các thay đổi production, nên việc có hai bản sao (replica) toàn cục trở lên mang lại sự đa dạng trước những đợt bảo trì và sự cố ngừng hoạt động cho cái mà — nếu không vậy — sẽ là một điểm lỗi đơn lẻ.)

Như được minh họa trong Hình 10-3, các mô hình triển khai phức tạp hơn còn phân mảnh (shard) Borgmon ở mức datacenter thêm nữa, tách thành một tầng chỉ chuyên cào dữ liệu (purely scraping-only layer) — thường là do các ràng buộc về RAM và CPU trong một Borgmon đơn lẻ đối với những dịch vụ rất lớn — và một tầng tổng hợp ở mức DC (DC aggregation layer) chủ yếu thực hiện việc đánh giá rule để tổng hợp. Đôi khi tầng toàn cục được chia tách giữa việc đánh giá rule và việc dựng dashboard. Các Borgmon ở tầng trên có thể lọc dữ liệu mà chúng muốn nhận theo luồng từ các Borgmon ở tầng dưới, để cho Borgmon toàn cục không lấp đầy arena của nó bằng tất cả các time-series ở mức từng task từ các tầng dưới. Nhờ đó, hệ thống phân cấp tổng hợp (aggregation hierarchy) xây dựng nên các bộ nhớ đệm (cache) cục bộ chứa những time-series có liên quan, mà ta có thể đào sâu vào (drill down) khi cần.

_(Hình 10-3: Một mô hình luồng dữ liệu của một hệ thống phân cấp các Borgmon trong ba cluster.)_


## Black-Box Monitoring (Giám sát kiểu hộp đen)

Borgmon là một hệ thống white-box monitoring (giám sát kiểu hộp trắng) — nó xem xét trạng thái nội bộ của service mục tiêu, và các rule được viết dựa trên hiểu biết về cấu trúc bên trong đó. Bản chất "trong suốt" của mô hình này mang lại sức mạnh rất lớn để nhanh chóng xác định component nào đang lỗi, queue (hàng đợi) nào đang đầy, và bottleneck (điểm nghẽn cổ chai) xảy ra ở đâu — cả khi đang xử lý một incident lẫn khi kiểm thử một lần triển khai tính năng mới.

Tuy nhiên, white-box monitoring không cung cấp bức tranh đầy đủ về hệ thống đang được giám sát; chỉ dựa hoàn toàn vào white-box monitoring có nghĩa là bạn không biết được điều mà người dùng nhìn thấy. Bạn chỉ thấy những query (truy vấn) đi tới được mục tiêu; những query không bao giờ tới nơi vì lỗi DNS thì vô hình, còn những query bị mất do server crash (sập) thì cũng chẳng phát ra tiếng động nào. Bạn chỉ có thể alert (cảnh báo) trên những lỗi mà bạn đã lường trước.

> _**Giải thích:** white-box là kiểu giám sát "nhìn từ bên trong" — bạn biết rõ ruột gan hệ thống nên đo được trạng thái từng bộ phận. Nhưng giống như một bác sĩ chỉ đọc kết quả xét nghiệm máu của bệnh nhân mà không bao giờ hỏi bệnh nhân có thấy đau hay không: nếu cuộc gọi của khách hàng còn chưa kết nối được tới tổng đài (lỗi DNS), hoặc rớt giữa chừng vì server sập, thì bên trong hệ thống không hề ghi nhận gì cả. Black-box thì ngược lại — đứng "ngoài cửa" mô phỏng đúng trải nghiệm của người dùng thật._

Các team ở Google giải quyết vấn đề "vùng phủ" này bằng Prober, một công cụ chạy kiểm tra giao thức (protocol check) đối với một mục tiêu rồi báo cáo thành công hay thất bại. Prober có thể gửi alert trực tiếp tới Alertmanager, hoặc varz của chính nó có thể được một Borgmon thu thập. Prober có thể xác thực phần payload phản hồi của giao thức (ví dụ nội dung HTML của một HTTP response) và kiểm tra xem nội dung có đúng như mong đợi không, thậm chí trích xuất và export (xuất ra) các giá trị thành time-series. Các team thường dùng Prober để export histogram (biểu đồ phân bố) của thời gian phản hồi theo từng loại thao tác và kích thước payload, nhờ đó họ có thể "cắt lát" và phân tích hiệu năng dưới góc nhìn của người dùng. Prober là một dạng lai giữa mô hình check-and-test (kiểm tra và thử) với một số khả năng trích xuất biến phong phú hơn để tạo time-series.

Prober có thể được trỏ tới domain frontend (giao diện đầu vào) hoặc trỏ vào phía sau load balancer (bộ cân bằng tải). Bằng cách dùng cả hai mục tiêu, ta có thể phát hiện các lỗi cục bộ và chặn (suppress) các alert. Ví dụ, ta có thể vừa giám sát địa chỉ www.google.com đã được cân bằng tải, vừa giám sát các web server trong từng datacenter nằm phía sau load balancer. Cách bố trí này cho phép ta hoặc biết được rằng lưu lượng vẫn được phục vụ khi một datacenter gặp sự cố, hoặc nhanh chóng cô lập một cạnh (edge) trong đồ thị luồng lưu lượng nơi lỗi đã xảy ra.

> _**Giải thích:** đặt Prober ở hai vị trí giống như vừa đo chất lượng phục vụ ở "cửa chính" của cả chuỗi cửa hàng (load balancer / www.google.com), vừa đo riêng từng chi nhánh (web server trong mỗi datacenter). Nếu một chi nhánh đóng cửa nhưng cửa chính vẫn phục vụ khách bình thường (nhờ chuyển khách sang chi nhánh khác), bạn biết sự cố là cục bộ và không cần báo động toàn hệ thống._

## Maintaining the Configuration (Duy trì phần cấu hình)

Cấu hình của Borgmon tách rời phần định nghĩa các rule khỏi các mục tiêu đang được giám sát. Điều này có nghĩa là cùng một bộ rule có thể được áp dụng cho nhiều mục tiêu cùng lúc, thay vì phải viết đi viết lại những đoạn cấu hình gần như giống hệt nhau. Việc tách bạch các mối quan tâm (separation of concerns) này thoạt nhìn có vẻ chỉ là chuyện phụ, nhưng nó giảm đáng kể chi phí duy trì monitoring nhờ tránh được vô số lần lặp lại khi mô tả các hệ thống mục tiêu.

Borgmon cũng hỗ trợ template ngôn ngữ (language template). Hệ thống kiểu macro này cho phép kỹ sư xây dựng các thư viện rule có thể tái sử dụng. Chức năng này một lần nữa giúp giảm sự lặp lại, từ đó giảm khả năng phát sinh bug trong cấu hình.

Tất nhiên, bất kỳ môi trường lập trình bậc cao nào cũng tạo ra cơ hội cho sự phức tạp, nên Borgmon cung cấp một cách để xây dựng các unit test (kiểm thử đơn vị) và regression test (kiểm thử hồi quy) sâu rộng bằng cách tổng hợp (synthesize) ra dữ liệu time-series, nhằm đảm bảo các rule hoạt động đúng như tác giả nghĩ. Team Production Monitoring vận hành một dịch vụ continuous integration (tích hợp liên tục) thực thi một bộ các test này, đóng gói cấu hình, rồi chuyển cấu hình tới tất cả các Borgmon trong production; các Borgmon này sau đó xác thực cấu hình trước khi chấp nhận nó.

Trong kho thư viện template dùng chung khổng lồ đã được tạo ra, hai lớp cấu hình monitoring đã nổi lên. Lớp thứ nhất chỉ đơn giản là mã hóa (codify) cái schema (lược đồ) phát sinh từ các biến được export bởi một thư viện code nào đó, sao cho bất kỳ ai dùng thư viện đó đều có thể tái sử dụng template các varz của nó. Những template như vậy tồn tại cho thư viện HTTP server, cho cấp phát bộ nhớ (memory allocation), cho thư viện storage client (client lưu trữ), và cho các dịch vụ RPC tổng quát, cùng nhiều thứ khác. (Mặc dù giao diện varz không khai báo schema nào, nhưng thư viện rule đi kèm với thư viện code rốt cuộc lại khai báo ra một schema.)

Lớp thư viện thứ hai nổi lên khi chúng tôi xây dựng các template để quản lý việc aggregation (tổng hợp) dữ liệu từ một task chạy trên một server đơn lẻ lên tới phạm vi toàn cục của service. Các thư viện này chứa những aggregation rule tổng quát cho các biến được export, mà kỹ sư có thể dùng để mô hình hóa topology (cấu trúc liên kết) của service mình.

Ví dụ, một service có thể cung cấp một API toàn cục duy nhất, nhưng lại được đặt (homed) tại nhiều datacenter. Trong mỗi datacenter, service được cấu thành từ vài shard (mảnh phân tách dữ liệu), và mỗi shard lại được cấu thành từ vài job với số lượng task khác nhau. Một kỹ sư có thể mô hình hóa sự phân tách này bằng các Borgmon rule, sao cho khi debug (gỡ lỗi), các thành phần con có thể được cô lập khỏi phần còn lại của hệ thống. Những cách nhóm này thường đi theo "số phận chung" (shared fate) của các component; ví dụ, các task riêng lẻ chung số phận vì cùng dùng một file cấu hình, các job trong một shard chung số phận vì chúng cùng được đặt trong một datacenter, và các site (địa điểm) vật lý chung số phận do hạ tầng mạng.

> _**Giải thích:** "shared fate" (chung số phận) nghĩa là một nhóm thành phần có xu hướng cùng sống cùng chết: khi một thứ chung gặp sự cố thì cả nhóm cùng ngã. Giống như các căn hộ trong cùng một tòa nhà chung một đường điện — mất điện đường dây đó thì cả tầng tối đèn. Nhóm dữ liệu giám sát theo "số phận chung" giúp khi gỡ lỗi bạn nhìn ngay ra rằng cả một datacenter (chứ không phải từng task lẻ) mới là nơi đang trục trặc._

Các quy ước gán nhãn (labeling convention) làm cho việc phân chia như vậy trở nên khả thi: một Borgmon thêm các label cho biết tên instance của mục tiêu cùng với shard và datacenter mà nó nằm trong đó, các label này có thể được dùng để nhóm và tổng hợp các time-series đó lại với nhau.

Như vậy, ta có nhiều cách sử dụng label trên một time-series, dù tất cả đều có thể hoán đổi cho nhau:

- Những label định nghĩa cách phân tách (breakdown) của chính dữ liệu (ví dụ HTTP response code trên biến `http_responses` của chúng ta)
- Những label định nghĩa nguồn của dữ liệu (ví dụ tên instance hoặc tên job)
- Những label cho biết vị trí cục bộ (locality) hoặc mức độ tổng hợp của dữ liệu trong toàn bộ service (ví dụ label `zone` mô tả một vị trí vật lý, label `shard` mô tả một cách nhóm các task theo logic)

Bản chất "template hóa" của các thư viện này cho phép sự linh hoạt khi sử dụng. Cùng một template có thể được dùng để tổng hợp từ mỗi tầng (tier).

## Ten Years On… (Mười năm nhìn lại…)

Borgmon đã chuyển hóa mô hình check-and-alert (kiểm tra rồi cảnh báo) trên từng mục tiêu thành mô hình thu thập biến hàng loạt cùng với việc đánh giá rule tập trung trên toàn bộ time-series, phục vụ cho cả alerting lẫn chẩn đoán (diagnostics).

Sự tách rời (decoupling) này cho phép kích thước của hệ thống đang được giám sát mở rộng độc lập với số lượng alerting rule. Các rule này tốn ít chi phí duy trì hơn vì chúng được trừu tượng hóa trên một định dạng time-series chung. Các ứng dụng mới ra đời đã sẵn có sẵn các metric export trong mọi component và thư viện mà chúng liên kết tới, cùng với các template aggregation và console (bảng điều khiển) đã được dùng nhiều, điều này càng làm giảm gánh nặng triển khai.

Đảm bảo rằng chi phí bảo trì tăng dưới mức tuyến tính (sublinearly) so với kích thước của service chính là chìa khóa để giữ cho việc monitoring (và mọi công việc vận hành duy trì) còn có thể bảo trì được. Chủ đề này lặp đi lặp lại trong mọi công việc của SRE, khi các SRE nỗ lực để mở rộng quy mô (scale) mọi khía cạnh công việc của mình lên tầm toàn cầu.

> _**Giải thích:** "tăng dưới mức tuyến tính" nghĩa là khi service lớn gấp 10 lần thì công sức bảo trì monitoring KHÔNG được phép tăng gấp 10. Nếu mỗi server mới lại bắt bạn viết thêm một bộ rule riêng (tuyến tính), đến lúc có hàng vạn server thì con người không gánh nổi. Bí quyết của Borgmon là viết rule một lần rồi áp cho cả vạn mục tiêu — thêm server gần như "miễn phí" về mặt cấu hình._

Mười năm là một quãng thời gian dài, và tất nhiên ngày nay diện mạo của bức tranh monitoring bên trong Google đã tiến hóa qua các thử nghiệm và thay đổi, không ngừng phấn đấu để cải tiến liên tục khi công ty lớn dần lên.

Mặc dù Borgmon vẫn là công cụ nội bộ của Google, ý tưởng xem dữ liệu time-series như một nguồn dữ liệu để sinh ra alert giờ đây đã đến được với tất cả mọi người thông qua các công cụ mã nguồn mở như Prometheus, Riemann, Heka, và Bosun — và có lẽ còn nhiều công cụ khác nữa vào lúc bạn đọc những dòng này.


