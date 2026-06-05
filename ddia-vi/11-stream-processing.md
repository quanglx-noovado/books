# Chapter 11 — Stream Processing (Xử lý luồng)

> Bản dịch tiếng Việt sách **"Designing Data-Intensive Applications"** (Martin Kleppmann, O'Reilly 2017). Dịch **đầy đủ, không lược bỏ** (đã qua bước verify đối chiếu); giữ nguyên thuật ngữ chuyên ngành tiếng Anh, kèm giải thích _in nghiêng_ ở những chỗ khó. Phần References được lược bỏ. Dùng cho mục đích học cá nhân.



_Một hệ thống phức tạp mà hoạt động được thì luôn luôn được tìm thấy là đã tiến hóa lên từ một hệ thống đơn giản mà hoạt động được. Mệnh đề ngược lại dường như cũng đúng: Một hệ thống phức tạp được thiết kế từ đầu thì không bao giờ hoạt động được và cũng không thể làm cho nó hoạt động được._

_— John Gall, Systemantics (1975)_

Trong Chương 10 chúng ta đã thảo luận về batch processing (xử lý theo lô) — các kỹ thuật đọc một tập hợp các file làm đầu vào và tạo ra một tập hợp các file đầu ra mới. Đầu ra là một dạng derived data (dữ liệu dẫn xuất); tức là, một dataset (tập dữ liệu) có thể được tạo lại bằng cách chạy lại batch process nếu cần. Chúng ta đã thấy ý tưởng đơn giản nhưng mạnh mẽ này có thể được dùng để tạo ra search index (chỉ mục tìm kiếm), recommendation system (hệ thống gợi ý), analytics (phân tích), và nhiều thứ khác.

Tuy nhiên, có một giả định lớn vẫn được duy trì xuyên suốt Chương 10: cụ thể là, đầu vào bị giới hạn (bounded) — tức là, có kích thước đã biết và hữu hạn — nên batch process biết được khi nào nó đã đọc xong đầu vào của mình. Ví dụ, thao tác sắp xếp (sorting) vốn là cốt lõi của MapReduce phải đọc toàn bộ đầu vào trước khi nó có thể bắt đầu tạo ra đầu ra: có thể xảy ra trường hợp bản ghi đầu vào cuối cùng lại chính là bản ghi có key nhỏ nhất, và do đó cần phải là bản ghi đầu ra đầu tiên, nên việc bắt đầu xuất kết quả sớm là không khả thi.

Trong thực tế, rất nhiều dữ liệu là không giới hạn (unbounded) bởi vì nó đến dần dần theo thời gian: người dùng của bạn đã tạo ra dữ liệu hôm qua và hôm nay, và họ sẽ tiếp tục tạo ra thêm dữ liệu vào ngày mai. Trừ khi bạn ngừng kinh doanh, quá trình này không bao giờ kết thúc, và do đó dataset không bao giờ "hoàn chỉnh" theo bất kỳ nghĩa nào có ý nghĩa [1]. Vì thế, các batch processor buộc phải chia dữ liệu một cách nhân tạo thành các khối (chunk) có thời lượng cố định: ví dụ, xử lý dữ liệu của một ngày vào cuối mỗi ngày, hoặc xử lý dữ liệu của một giờ vào cuối mỗi giờ.

Vấn đề với các batch process theo ngày là những thay đổi trong đầu vào chỉ được phản ánh vào đầu ra một ngày sau đó, điều này là quá chậm đối với nhiều người dùng thiếu kiên nhẫn. Để giảm độ trễ, chúng ta có thể chạy việc xử lý thường xuyên hơn — chẳng hạn, xử lý dữ liệu của một giây vào cuối mỗi giây — hoặc thậm chí xử lý liên tục, từ bỏ hoàn toàn việc cắt theo các lát thời gian cố định và đơn giản là xử lý mỗi sự kiện ngay khi nó xảy ra. Đó chính là ý tưởng đằng sau stream processing (xử lý luồng).

Nói chung, một "stream" (luồng) chỉ dữ liệu được cung cấp một cách tăng dần (incrementally) theo thời gian. Khái niệm này xuất hiện ở nhiều nơi: trong stdin và stdout của Unix, trong các ngôn ngữ lập trình (lazy list — danh sách lười) [2], trong các filesystem API (chẳng hạn như FileInputStream của Java), trong các kết nối TCP, trong việc truyền âm thanh và video qua internet, v.v.

Trong chương này chúng ta sẽ xem xét event stream (luồng sự kiện) như một cơ chế quản lý dữ liệu: đối ứng không giới hạn, được xử lý tăng dần của dữ liệu theo lô (batch data) mà chúng ta đã thấy ở chương trước. Trước tiên chúng ta sẽ thảo luận cách các stream được biểu diễn, lưu trữ, và truyền qua mạng. Trong mục "Databases and Streams" (Cơ sở dữ liệu và Streams) ở trang 451 chúng ta sẽ tìm hiểu mối quan hệ giữa stream và database. Và cuối cùng, trong mục "Processing Streams" (Xử lý Streams) ở trang 464 chúng ta sẽ khám phá các cách tiếp cận và công cụ để xử lý các stream đó một cách liên tục, cùng những cách chúng có thể được dùng để xây dựng ứng dụng.

## Truyền tải Event Stream (Transmitting Event Streams)

Trong thế giới batch processing, đầu vào và đầu ra của một job là các file (có thể nằm trên một distributed filesystem — hệ thống file phân tán). Vậy thứ tương đương trong streaming trông như thế nào?

Khi đầu vào là một file (một chuỗi byte), bước xử lý đầu tiên thường là phân tích cú pháp (parse) nó thành một chuỗi các record (bản ghi). Trong bối cảnh stream processing, một record thường được gọi là một event (sự kiện), nhưng về cơ bản nó là cùng một thứ: một object (đối tượng) nhỏ, độc lập, bất biến (immutable) chứa các chi tiết về một điều gì đó đã xảy ra tại một thời điểm nào đó. Một event thường chứa một timestamp (dấu thời gian) cho biết khi nào nó xảy ra theo một đồng hồ thời gian-trong-ngày (time-of-day clock) (xem mục "Monotonic Versus Time-of-Day Clocks" — Đồng hồ Đơn điệu so với Đồng hồ Thời gian-trong-ngày — ở trang 288).

Ví dụ, điều đã xảy ra có thể là một hành động mà người dùng đã thực hiện, chẳng hạn như xem một trang hay thực hiện một giao dịch mua hàng. Nó cũng có thể bắt nguồn từ một máy móc, chẳng hạn như một phép đo định kỳ từ một cảm biến nhiệt độ, hoặc một metric về mức sử dụng CPU. Trong ví dụ ở mục "Batch Processing with Unix Tools" (Xử lý theo lô với các công cụ Unix) ở trang 391, mỗi dòng của web server log là một event.

Một event có thể được mã hóa (encode) dưới dạng một chuỗi văn bản, hoặc JSON, hoặc có lẽ ở một dạng nhị phân nào đó, như đã thảo luận trong Chương 4. Việc mã hóa này cho phép bạn lưu trữ một event, ví dụ bằng cách append (nối thêm) nó vào một file, chèn nó vào một relational table (bảng quan hệ), hoặc ghi nó vào một document database. Nó cũng cho phép bạn gửi event qua mạng tới một node khác để xử lý nó.

Trong batch processing, một file được ghi một lần rồi sau đó có khả năng được đọc bởi nhiều job. Tương tự như vậy, trong thuật ngữ streaming, một event được tạo ra một lần bởi một producer (nhà sản xuất; còn được gọi là publisher hoặc sender), và rồi sau đó có khả năng được xử lý bởi nhiều consumer (người tiêu thụ; subscriber hoặc recipient) [3]. Trong một filesystem, một tên file định danh một tập hợp các bản ghi có liên quan; trong một hệ thống streaming, các event có liên quan thường được nhóm lại với nhau thành một topic (chủ đề) hoặc stream.

Về nguyên tắc, một file hoặc database là đủ để kết nối các producer và consumer: một producer ghi mọi event mà nó tạo ra vào datastore (kho dữ liệu), và mỗi consumer định kỳ thăm dò (poll) datastore để kiểm tra xem có event nào đã xuất hiện kể từ lần chạy gần nhất hay không. Đây về cơ bản là điều mà một batch process làm khi nó xử lý dữ liệu của một ngày vào cuối mỗi ngày.

Tuy nhiên, khi tiến tới việc xử lý liên tục với độ trễ thấp, polling (việc thăm dò) trở nên tốn kém nếu datastore không được thiết kế cho kiểu sử dụng này. Bạn poll càng thường xuyên, thì tỷ lệ phần trăm các request trả về event mới càng thấp, và do đó chi phí (overhead) càng cao. Thay vào đó, sẽ tốt hơn nếu các consumer được thông báo (notify) khi có event mới xuất hiện.

> _**Giải thích:** Hãy hình dung bạn cứ vài giây lại mở hộp thư ra kiểm tra xem có thư mới không (polling). Nếu thư đến hiếm, thì hầu hết các lần kiểm tra đều vô ích — bạn tốn công đi ra đi vào hộp thư mà chẳng có gì. Càng kiểm tra dày thì tỷ lệ "công cốc" càng cao. Cách hiệu quả hơn là gắn một cái chuông để bưu tá bấm khi có thư (notification/được thông báo) — bạn chỉ phản ứng đúng lúc có việc thật._

Các database theo truyền thống không hỗ trợ tốt kiểu cơ chế thông báo này: các relational database thường có trigger, vốn có thể phản ứng với một thay đổi (ví dụ, một hàng được chèn vào một bảng), nhưng chúng rất hạn chế về những gì có thể làm và phần nào đã là một thứ được nghĩ tới sau cùng (afterthought) trong thiết kế database [4, 5]. Thay vào đó, các công cụ chuyên dụng đã được phát triển nhằm mục đích chuyển giao (deliver) các thông báo sự kiện (event notification).


## Messaging Systems (Hệ thống nhắn tin)

Một cách tiếp cận phổ biến để thông báo cho consumer về các event mới là sử dụng một messaging system (hệ thống nhắn tin): một producer gửi đi một message chứa event, message này sau đó được đẩy (push) tới các consumer. Chúng ta đã đề cập sơ qua đến các hệ thống này trước đây ở mục "Message-Passing Dataflow" trang 136, nhưng giờ chúng ta sẽ đi vào chi tiết hơn.

Một kênh giao tiếp trực tiếp như Unix pipe hay kết nối TCP giữa producer và consumer sẽ là một cách đơn giản để hiện thực một messaging system. Tuy nhiên, hầu hết các messaging system mở rộng thêm trên mô hình cơ bản này. Cụ thể, Unix pipe và TCP kết nối chính xác một người gửi (sender) với một người nhận (recipient), trong khi một messaging system cho phép nhiều producer node gửi message tới cùng một topic và cho phép nhiều consumer node nhận message trong một topic.

Trong mô hình publish/subscribe (đăng/nhận theo kiểu xuất bản và đăng ký) này, các hệ thống khác nhau áp dụng nhiều cách tiếp cận rất khác nhau, và không có một câu trả lời đúng duy nhất cho mọi mục đích. Để phân biệt các hệ thống, sẽ đặc biệt hữu ích nếu ta đặt ra hai câu hỏi sau:

1. Điều gì xảy ra nếu các producer gửi message nhanh hơn tốc độ các consumer có thể xử lý chúng? Nói một cách rộng rãi, có ba lựa chọn: hệ thống có thể vứt bỏ (drop) message, đệm (buffer) message vào một hàng đợi (queue), hoặc áp dụng backpressure (áp lực ngược; còn được gọi là flow control — kiểm soát luồng; tức là chặn không cho producer gửi thêm message). Ví dụ, Unix pipe và TCP sử dụng backpressure: chúng có một buffer nhỏ với kích thước cố định, và nếu buffer đầy, người gửi sẽ bị chặn cho đến khi người nhận lấy dữ liệu ra khỏi buffer (xem "Network congestion and queueing" trang 282).

   Nếu message được đệm trong một queue, điều quan trọng là phải hiểu chuyện gì xảy ra khi queue đó lớn dần. Hệ thống có bị sập (crash) nếu queue không còn vừa trong bộ nhớ (memory) nữa không, hay nó ghi message xuống đĩa? Nếu ghi xuống đĩa, việc truy cập đĩa ảnh hưởng đến hiệu năng của messaging system như thế nào [6]?

2. Điều gì xảy ra nếu các node bị sập hoặc tạm thời offline — có message nào bị mất không? Cũng giống như với database, độ bền (durability) có thể đòi hỏi một sự kết hợp nào đó giữa việc ghi xuống đĩa và/hoặc nhân bản (replication) (xem sidebar "Replication and Durability" trang 227), và điều này có cái giá của nó. Nếu bạn có thể chấp nhận đôi khi mất message, thì bạn có lẽ sẽ đạt được throughput (thông lượng) cao hơn và latency (độ trễ) thấp hơn trên cùng một phần cứng.

Việc mất message có chấp nhận được hay không phụ thuộc rất nhiều vào ứng dụng. Ví dụ, với các số đọc cảm biến (sensor readings) và các metric (chỉ số đo lường) được truyền đi theo định kỳ, thỉnh thoảng thiếu một điểm dữ liệu thì có lẽ không quan trọng, vì dù sao một giá trị cập nhật cũng sẽ được gửi đi ngay sau đó một khoảng thời gian ngắn. Tuy nhiên, hãy lưu ý rằng nếu một số lượng lớn message bị vứt bỏ, có thể sẽ không nhận ra ngay được rằng các metric đang bị sai lệch [7]. Nếu bạn đang đếm các event, thì việc chúng được giao một cách đáng tin cậy lại quan trọng hơn, vì mỗi message bị mất đồng nghĩa với việc bộ đếm (counter) bị sai.

Một thuộc tính tốt đẹp của các hệ thống batch processing (xử lý theo lô) mà chúng ta đã khám phá ở Chương 10 là chúng cung cấp một đảm bảo độ tin cậy mạnh mẽ: các task thất bại sẽ được tự động thử lại (retry), và phần đầu ra (output) còn dang dở từ các task thất bại sẽ được tự động loại bỏ. Điều này có nghĩa là đầu ra giống hệt như thể không hề có lỗi nào xảy ra, qua đó giúp đơn giản hóa mô hình lập trình. Ở phần sau của chương này, chúng ta sẽ xem xét cách chúng ta có thể cung cấp những đảm bảo tương tự trong bối cảnh streaming.

### Nhắn tin trực tiếp từ producer đến consumer (Direct messaging from producers to consumers)

Một số messaging system sử dụng giao tiếp mạng trực tiếp giữa producer và consumer mà không đi qua các node trung gian:

- UDP multicast được sử dụng rộng rãi trong ngành tài chính cho các stream như nguồn cấp dữ liệu thị trường chứng khoán (stock market feed), nơi mà latency thấp là điều quan trọng [8]. Mặc dù bản thân UDP là không đáng tin cậy (unreliable), các giao thức ở tầng ứng dụng (application-level protocol) có thể khôi phục lại các gói tin (packet) bị mất (producer phải nhớ những packet mà nó đã gửi để có thể truyền lại (retransmit) chúng khi có yêu cầu).
- Các thư viện nhắn tin không cần broker (brokerless messaging library) như ZeroMQ [9] và nanomsg áp dụng một cách tiếp cận tương tự, hiện thực việc nhắn tin theo kiểu publish/subscribe trên nền TCP hoặc IP multicast.
- StatsD [10] và Brubeck [7] sử dụng nhắn tin UDP không đáng tin cậy để thu thập các metric từ tất cả các máy trong mạng và giám sát chúng. (Trong giao thức StatsD, các metric kiểu counter chỉ chính xác nếu tất cả message đều được nhận; việc dùng UDP khiến cho các metric tốt nhất cũng chỉ ở mức xấp xỉ [11]. Xem thêm "TCP Versus UDP" trang 283.)
- Nếu consumer phơi bày (expose) một service trên mạng, các producer có thể thực hiện một request HTTP hoặc RPC trực tiếp (xem "Dataflow Through Services: REST and RPC" trang 131) để đẩy message tới consumer. Đây chính là ý tưởng đằng sau webhook [12], một mẫu thiết kế (pattern) trong đó một callback URL của một service được đăng ký với một service khác, và service kia sẽ thực hiện một request tới URL đó mỗi khi có một event xảy ra.

Mặc dù các hệ thống nhắn tin trực tiếp này hoạt động tốt trong những tình huống mà chúng được thiết kế cho, nhưng nhìn chung chúng đòi hỏi mã ứng dụng (application code) phải ý thức được khả năng message bị mất. Các lỗi mà chúng có thể chịu đựng được là khá hạn chế: ngay cả khi các giao thức có phát hiện và truyền lại những packet bị mất trong mạng, nhìn chung chúng vẫn giả định rằng các producer và consumer luôn luôn online.

Nếu một consumer ở trạng thái offline, nó có thể bỏ lỡ các message đã được gửi đi trong khoảng thời gian nó không thể truy cập được. Một số giao thức cho phép producer thử lại (retry) những lần giao message thất bại, nhưng cách tiếp cận này có thể đổ vỡ nếu producer bị sập, làm mất đi buffer chứa các message mà lẽ ra nó cần phải thử lại.

### Message broker (Trung gian môi giới message)

Một giải pháp thay thế được sử dụng rộng rãi là gửi message thông qua một message broker (trung gian môi giới message — còn được gọi là message queue), về cơ bản đây là một dạng database được tối ưu hóa để xử lý các luồng message [13]. Nó chạy như một server, với các producer và consumer kết nối tới nó như những client. Các producer ghi message vào broker, còn các consumer nhận message bằng cách đọc chúng từ broker.

> _**Giải thích:** Hãy hình dung message broker giống như một bưu điện trung tâm. Thay vì người gửi (producer) phải tự mang thư đến tận nhà người nhận (consumer) — và nếu người nhận đi vắng thì thư bị mất — thì người gửi chỉ cần bỏ thư vào bưu điện. Bưu điện giữ thư lại an toàn cho đến khi người nhận tới lấy. Nhờ vậy, người gửi và người nhận không cần phải cùng có mặt một lúc, và bưu điện gánh trách nhiệm lưu giữ thư._

Bằng cách tập trung dữ liệu tại broker, các hệ thống này có thể dễ dàng chịu đựng việc client đến rồi đi (kết nối, ngắt kết nối, và bị sập) hơn, và câu chuyện về độ bền (durability) được chuyển sang cho broker đảm nhiệm. Một số message broker chỉ giữ message trong bộ nhớ, trong khi những broker khác (tùy theo cấu hình) ghi chúng xuống đĩa để chúng không bị mất trong trường hợp broker bị sập. Khi đối mặt với những consumer chậm, nhìn chung chúng cho phép xếp hàng không giới hạn (unbounded queueing) (thay vì vứt bỏ message hoặc dùng backpressure), mặc dù lựa chọn này cũng có thể phụ thuộc vào cấu hình.

Một hệ quả của việc xếp hàng (queueing) cũng là việc các consumer nhìn chung hoạt động bất đồng bộ (asynchronous): khi một producer gửi một message, thông thường nó chỉ chờ broker xác nhận rằng broker đã đệm (buffer) message lại, chứ không chờ message được xử lý bởi các consumer. Việc giao message tới các consumer sẽ diễn ra tại một thời điểm nào đó trong tương lai chưa xác định — thường là trong vòng một phần nhỏ của một giây, nhưng đôi khi muộn hơn đáng kể nếu có một lượng lớn message tồn đọng trong queue.

#### So sánh message broker với database (Message brokers compared to databases)

Một số message broker thậm chí có thể tham gia vào các giao thức two-phase commit (commit hai pha) sử dụng XA hoặc JTA (xem "Distributed Transactions in Practice" trang 360). Đặc tính này khiến chúng có bản chất khá giống với database, mặc dù vẫn còn những khác biệt thực tế quan trọng giữa message broker và database:

- Database thường giữ dữ liệu cho đến khi nó được xóa đi một cách tường minh, trong khi hầu hết các message broker tự động xóa một message khi nó đã được giao thành công tới các consumer của nó. Những message broker như vậy không phù hợp để lưu trữ dữ liệu dài hạn.
- Vì chúng xóa message một cách nhanh chóng, hầu hết các message broker giả định rằng working set (tập dữ liệu đang làm việc) của chúng khá nhỏ — tức là các queue đều ngắn. Nếu broker cần phải đệm rất nhiều message vì các consumer chậm (có thể phải tràn (spill) message xuống đĩa nếu chúng không còn vừa trong bộ nhớ), thì mỗi message riêng lẻ sẽ tốn nhiều thời gian hơn để xử lý, và throughput tổng thể có thể bị suy giảm [6].
- Database thường hỗ trợ các secondary index (chỉ mục phụ) và nhiều cách khác nhau để tìm kiếm dữ liệu, trong khi message broker thường hỗ trợ một cách nào đó để đăng ký (subscribe) một tập con các topic khớp với một mẫu (pattern) nào đó. Cơ chế thì khác nhau, nhưng về bản chất cả hai đều là cách để client chọn ra phần dữ liệu mà nó muốn biết.
- Khi truy vấn (query) một database, kết quả thường dựa trên một ảnh chụp dữ liệu tại một thời điểm (point-in-time snapshot); nếu sau đó một client khác ghi gì đó vào database làm thay đổi kết quả truy vấn, thì client đầu tiên sẽ không phát hiện ra rằng kết quả trước đó của nó nay đã lỗi thời (trừ khi nó lặp lại truy vấn, hoặc thăm dò (poll) các thay đổi). Ngược lại, message broker không hỗ trợ các truy vấn tùy ý, nhưng chúng thực sự có thông báo cho client khi dữ liệu thay đổi (tức là khi có message mới xuất hiện).

Đây là góc nhìn truyền thống về message broker, được đúc kết trong các tiêu chuẩn như JMS [14] và AMQP [15], và được hiện thực trong các phần mềm như RabbitMQ, ActiveMQ, HornetQ, Qpid, TIBCO Enterprise Message Service, IBM MQ, Azure Service Bus, và Google Cloud Pub/Sub [16].

#### Nhiều consumer (Multiple consumers)

Khi nhiều consumer đọc message trong cùng một topic, có hai mẫu nhắn tin (messaging pattern) chính được sử dụng, như được minh họa trong Hình 11-1:

**Load balancing (Cân bằng tải)**
Mỗi message được giao tới một trong số các consumer, nhờ vậy các consumer có thể chia sẻ công việc xử lý các message trong topic. Broker có thể gán (assign) message cho các consumer một cách tùy ý. Mẫu này hữu ích khi việc xử lý các message tốn kém, và do đó bạn muốn có thể thêm consumer để song song hóa (parallelize) việc xử lý. (Trong AMQP, bạn có thể hiện thực load balancing bằng cách cho nhiều client cùng tiêu thụ (consume) từ cùng một queue, còn trong JMS thì nó được gọi là shared subscription — đăng ký dùng chung.)

**Fan-out (Phát tán ra nhiều phía)**
Mỗi message được giao tới tất cả các consumer. Fan-out cho phép nhiều consumer độc lập, mỗi consumer "bắt sóng" (tune in) cùng một luồng phát quảng bá (broadcast) các message, mà không ảnh hưởng đến nhau — đây chính là tương đương trong thế giới streaming của việc có nhiều batch job khác nhau cùng đọc một file đầu vào. (Tính năng này được cung cấp bởi topic subscription trong JMS, và bởi exchange binding trong AMQP.)

_(Hình 11-1: (a) Load balancing: chia sẻ công việc tiêu thụ một topic giữa các consumer; (b) fan-out: giao mỗi message tới nhiều consumer.)_

Hai mẫu này có thể được kết hợp với nhau: ví dụ, hai nhóm consumer riêng biệt có thể mỗi nhóm đăng ký vào một topic, sao cho mỗi nhóm xét tổng thể đều nhận được tất cả các message, nhưng trong nội bộ mỗi nhóm thì chỉ một trong các node nhận được mỗi message.

#### Báo nhận và giao lại message (Acknowledgments and redelivery)

Các consumer có thể bị sập vào bất kỳ lúc nào, nên có thể xảy ra trường hợp broker giao một message tới một consumer nhưng consumer đó lại không bao giờ xử lý nó, hoặc chỉ xử lý nó được một phần thì bị sập. Để đảm bảo rằng message không bị mất, các message broker sử dụng cơ chế báo nhận (acknowledgment): client phải báo cho broker một cách tường minh khi nó đã xử lý xong một message, để broker có thể loại bỏ message đó khỏi queue.

Nếu kết nối tới một client bị đóng hoặc bị hết thời gian chờ (time out) mà broker chưa nhận được báo nhận, thì broker sẽ giả định rằng message đó chưa được xử lý, và do đó nó giao lại message đó cho một consumer khác. (Lưu ý rằng có thể xảy ra trường hợp message thực ra đã được xử lý hoàn toàn, nhưng báo nhận lại bị mất trong mạng. Xử lý trường hợp này đòi hỏi một giao thức atomic commit (commit nguyên tử), như đã thảo luận trong "Distributed Transactions in Practice" trang 360.)

Khi được kết hợp với load balancing, hành vi giao lại (redelivery) này có một tác động thú vị lên thứ tự (ordering) của các message. Trong Hình 11-2, các consumer nhìn chung xử lý message theo đúng thứ tự mà chúng đã được gửi đi bởi các producer. Tuy nhiên, consumer 2 bị sập trong khi đang xử lý message m3, đúng vào lúc consumer 1 đang xử lý message m4. Message m3 chưa được báo nhận sau đó được giao lại cho consumer 1, với kết quả là consumer 1 xử lý các message theo thứ tự m4, m3, m5. Như vậy, m3 và m4 không được giao theo đúng thứ tự như chúng đã được gửi đi bởi producer 1.

_(Hình 11-2: Consumer 2 bị sập trong khi đang xử lý m3, nên m3 được giao lại cho consumer 1 vào một thời điểm muộn hơn.)_

Ngay cả khi message broker mặt khác vẫn cố gắng bảo toàn thứ tự của các message (như được yêu cầu bởi cả hai tiêu chuẩn JMS và AMQP), thì sự kết hợp giữa load balancing và redelivery cũng tất yếu dẫn đến việc các message bị đảo thứ tự (reorder). Để tránh vấn đề này, bạn có thể sử dụng một queue riêng cho mỗi consumer (tức là không dùng tính năng load balancing). Việc đảo thứ tự message không phải là vấn đề nếu các message hoàn toàn độc lập với nhau, nhưng nó có thể trở nên quan trọng nếu có các phụ thuộc nhân quả (causal dependency) giữa các message, như chúng ta sẽ thấy ở phần sau của chương này.

---

**Chú thích:**

[6], [7], [8], [9], [10], [11], [12], [13], [14], [15], [16] — các tham chiếu tài liệu (xem phần References ở cuối chương).


## Partitioned Logs (log được phân vùng)

Việc gửi một packet qua mạng hoặc thực hiện một request tới một network service thông thường là một thao tác tạm thời (transient) không để lại dấu vết lâu dài nào. Mặc dù có thể ghi lại nó vĩnh viễn (bằng cách bắt gói tin — packet capture — và logging), nhưng thông thường chúng ta không nghĩ về nó theo cách đó. Ngay cả các message broker (bộ trung chuyển thông điệp) có ghi message một cách bền vững (durably) xuống đĩa cũng nhanh chóng xóa chúng đi sau khi chúng đã được giao tới consumer, bởi vì chúng được xây dựng quanh một tư duy nhắn tin tạm thời (transient messaging mindset).

Database và filesystem lại tiếp cận theo hướng ngược lại: mọi thứ được ghi vào một database hay một file thông thường được kỳ vọng sẽ được ghi lại vĩnh viễn, ít nhất là cho tới khi có ai đó chủ động chọn xóa nó đi.

Sự khác biệt trong tư duy này có ảnh hưởng lớn đến cách dữ liệu phái sinh (derived data) được tạo ra. Một đặc điểm then chốt của các batch process (tiến trình xử lý theo lô), như đã thảo luận ở Chương 10, là bạn có thể chạy chúng nhiều lần lặp đi lặp lại, thử nghiệm với các bước xử lý, mà không có rủi ro làm hỏng input (vì input là chỉ-đọc — read-only). Điều này không đúng với kiểu nhắn tin AMQP/JMS: việc nhận một message mang tính phá hủy (destructive) nếu việc xác nhận (acknowledgment) khiến message đó bị xóa khỏi broker, nên bạn không thể chạy lại cùng một consumer và kỳ vọng nhận được cùng một kết quả.

Nếu bạn thêm một consumer mới vào một hệ thống nhắn tin, thông thường nó chỉ bắt đầu nhận các message được gửi sau thời điểm nó được đăng ký; mọi message trước đó đã biến mất và không thể khôi phục. Hãy đối chiếu điều này với file và database, nơi bạn có thể thêm một client mới vào bất cứ lúc nào, và nó có thể đọc dữ liệu đã được ghi từ bao xa trong quá khứ tùy ý (miễn là dữ liệu đó chưa bị ứng dụng ghi đè hoặc xóa một cách tường minh).

Tại sao chúng ta không thể có một cách tiếp cận lai (hybrid), kết hợp cách lưu trữ bền vững của database với khả năng thông báo độ trễ thấp (low-latency notification) của nhắn tin? Đây chính là ý tưởng đằng sau các log-based message broker (message broker dựa trên log).

### Dùng log để lưu trữ message (Using logs for message storage)

Một log đơn giản là một chuỗi các bản ghi (record) chỉ-ghi-thêm (append-only) trên đĩa. Trước đây chúng ta đã thảo luận về log trong ngữ cảnh của các log-structured storage engine và write-ahead log ở Chương 3, và trong ngữ cảnh của replication (sao chép) ở Chương 5.

Cùng một cấu trúc đó có thể được dùng để hiện thực một message broker: một producer (bên sản xuất) gửi một message bằng cách ghi thêm (append) nó vào cuối log, và một consumer (bên tiêu thụ) nhận message bằng cách đọc log một cách tuần tự. Nếu một consumer đọc đến cuối log, nó chờ một thông báo rằng một message mới đã được ghi thêm vào. Công cụ Unix `tail -f`, vốn theo dõi một file để phát hiện dữ liệu được ghi thêm vào, về cơ bản hoạt động như thế này.

Để mở rộng quy mô (scale) lên throughput (thông lượng) cao hơn mức một đĩa đơn lẻ có thể cung cấp, log có thể được phân vùng (partitioned — theo nghĩa ở Chương 6). Các partition (phân vùng) khác nhau khi đó có thể được lưu trữ trên các máy khác nhau, khiến mỗi partition trở thành một log riêng biệt có thể được đọc và ghi độc lập với các partition khác. Một topic (chủ đề) khi đó có thể được định nghĩa là một nhóm các partition đều mang các message cùng loại. Cách tiếp cận này được minh họa ở Hình 11-3.

Trong mỗi partition, broker gán một số thứ tự (sequence number) tăng đơn điệu (monotonically increasing), hay còn gọi là offset, cho mỗi message (trong Hình 11-3, các con số trong các ô là các message offset). Một số thứ tự như vậy là hợp lý bởi vì một partition là append-only, nên các message bên trong một partition được sắp xếp thứ tự toàn phần (totally ordered). Không có bảo đảm nào về thứ tự giữa các partition khác nhau.

_(Hình 11-3: Các producer gửi message bằng cách ghi thêm chúng vào một file topic-partition, và các consumer đọc các file này một cách tuần tự.)_

Apache Kafka [17, 18], Amazon Kinesis Streams [19], và DistributedLog của Twitter [20, 21] là các log-based message broker hoạt động như thế này. Google Cloud Pub/Sub có kiến trúc tương tự nhưng phơi bày (expose) một API kiểu JMS thay vì một trừu tượng log [16]. Mặc dù các message broker này ghi tất cả message xuống đĩa, chúng vẫn có thể đạt throughput hàng triệu message mỗi giây bằng cách phân vùng trên nhiều máy, và đạt fault tolerance (khả năng chịu lỗi) bằng cách sao chép (replicating) các message [22, 23].

### So sánh log với nhắn tin truyền thống (Logs compared to traditional messaging)

Cách tiếp cận dựa trên log hỗ trợ một cách hiển nhiên việc fan-out messaging (gửi tỏa ra nhiều bên nhận), bởi vì nhiều consumer có thể đọc log một cách độc lập mà không ảnh hưởng lẫn nhau — đọc một message không xóa nó khỏi log. Để đạt được cân bằng tải (load balancing) trên một nhóm consumer, thay vì gán từng message riêng lẻ cho các client consumer, broker có thể gán cả partition cho các node trong consumer group (nhóm consumer).

Mỗi client khi đó tiêu thụ tất cả các message trong những partition mà nó được gán. Thông thường, khi một consumer đã được gán một log partition, nó đọc các message trong partition đó một cách tuần tự, theo kiểu đơn luồng (single-threaded) trực tiếp. Cách tiếp cận cân bằng tải thô (coarse-grained) này có một số nhược điểm:

- Số node cùng chia sẻ công việc tiêu thụ một topic nhiều nhất chỉ có thể bằng số log partition trong topic đó, bởi vì các message trong cùng một partition được giao tới cùng một node.[^i]
- Nếu một message đơn lẻ xử lý chậm, nó giữ chân (hold up) việc xử lý các message tiếp theo trong partition đó (một dạng head-of-line blocking — nghẽn ở đầu hàng; xem "Describing Performance" ở trang 13).

> _**Giải thích:** head-of-line blocking giống như đứng xếp hàng ở quầy thanh toán siêu thị: nếu người đứng đầu hàng có một món hàng cần kiểm tra giá rất lâu, thì tất cả những người phía sau dù chỉ mua một món cũng phải chờ. Trong một partition, message được xử lý theo thứ tự, nên một message "khó nhằn" sẽ chặn cả dòng message phía sau nó._

Vì vậy, trong các tình huống mà message có thể tốn kém để xử lý và bạn muốn song song hóa (parallelize) việc xử lý theo từng-message-một, và nơi thứ tự message không quá quan trọng, thì message broker kiểu JMS/AMQP là lựa chọn tốt hơn. Mặt khác, trong các tình huống có throughput message cao, nơi mỗi message xử lý nhanh và nơi thứ tự message là quan trọng, thì cách tiếp cận dựa trên log hoạt động rất tốt.

### Consumer offset

Việc tiêu thụ một partition một cách tuần tự khiến cho việc xác định message nào đã được xử lý trở nên dễ dàng: tất cả các message có offset nhỏ hơn offset hiện tại của một consumer thì đã được xử lý rồi, và tất cả các message có offset lớn hơn thì chưa được nhìn thấy. Do đó, broker không cần theo dõi acknowledgment cho từng message một — nó chỉ cần định kỳ ghi lại các consumer offset. Việc giảm chi phí ghi sổ (bookkeeping overhead) cùng với các cơ hội để gộp lô (batching) và đường ống hóa (pipelining) trong cách tiếp cận này giúp tăng throughput của các hệ thống dựa trên log.

Offset này thực ra rất giống với log sequence number thường gặp trong single-leader database replication (sao chép database một leader), thứ mà chúng ta đã thảo luận ở "Setting Up New Followers" trang 155. Trong database replication, log sequence number cho phép một follower kết nối lại với một leader sau khi nó bị mất kết nối, và tiếp tục replication mà không bỏ sót bất kỳ write nào. Đúng nguyên lý y hệt được dùng ở đây: message broker hành xử như một leader database, và consumer hành xử như một follower.

Nếu một node consumer bị lỗi (fail), một node khác trong consumer group sẽ được gán các partition của consumer bị lỗi đó, và nó bắt đầu tiêu thụ message tại offset được ghi lại gần nhất. Nếu consumer đã xử lý các message tiếp theo nhưng chưa kịp ghi lại offset của chúng, thì những message đó sẽ bị xử lý lần thứ hai khi khởi động lại. Chúng ta sẽ thảo luận các cách xử lý vấn đề này ở phần sau của chương.

### Mức sử dụng dung lượng đĩa (Disk space usage)

Nếu bạn chỉ luôn ghi thêm vào log, thì cuối cùng bạn sẽ hết dung lượng đĩa. Để thu hồi (reclaim) dung lượng đĩa, log thực ra được chia thành các segment (đoạn), và thỉnh thoảng các segment cũ bị xóa đi hoặc được dời sang kho lưu trữ (archive storage). (Chúng ta sẽ thảo luận một cách giải phóng dung lượng đĩa tinh vi hơn ở phần sau.)

Điều này có nghĩa là nếu một consumer chậm không theo kịp tốc độ message, và nó tụt lại quá xa đến mức consumer offset của nó trỏ tới một segment đã bị xóa, thì nó sẽ bỏ lỡ một số message. Trên thực tế, log hiện thực một bộ đệm (buffer) có kích thước giới hạn, nó loại bỏ các message cũ khi đầy, còn được gọi là circular buffer (bộ đệm vòng) hay ring buffer (bộ đệm vành). Tuy nhiên, vì bộ đệm đó nằm trên đĩa, nó có thể khá lớn.

Hãy làm một phép tính nhẩm áng chừng (back-of-the-envelope). Tại thời điểm viết sách này, một ổ cứng lớn điển hình có dung lượng 6 TB và throughput ghi tuần tự là 150 MB/s. Nếu bạn ghi message với tốc độ nhanh nhất có thể, thì mất khoảng 11 giờ để lấp đầy ổ đĩa. Như vậy, đĩa có thể đệm lượng message trị giá 11 giờ, sau đó nó sẽ bắt đầu ghi đè các message cũ. Tỷ lệ này vẫn giữ nguyên, ngay cả khi bạn dùng nhiều ổ cứng và nhiều máy. Trên thực tế, các triển khai (deployment) hiếm khi dùng hết toàn bộ băng thông ghi của đĩa, nên log thông thường có thể giữ một bộ đệm lượng message trị giá vài ngày hoặc thậm chí vài tuần.

Bất kể bạn giữ lại message bao lâu, throughput của một log vẫn ít nhiều không đổi, vì dù sao mọi message cũng đều được ghi xuống đĩa [18]. Hành vi này trái ngược với các hệ thống nhắn tin vốn mặc định giữ message trong bộ nhớ (memory) và chỉ ghi chúng xuống đĩa nếu hàng đợi (queue) phình quá lớn: những hệ thống như vậy nhanh khi hàng đợi ngắn và trở nên chậm hơn nhiều khi chúng bắt đầu ghi xuống đĩa, nên throughput phụ thuộc vào lượng lịch sử (history) được giữ lại.

### Khi consumer không theo kịp producer (When consumers cannot keep up with producers)

Ở đầu mục "Messaging Systems" trang 441, chúng ta đã thảo luận ba lựa chọn về việc phải làm gì nếu một consumer không theo kịp tốc độ mà các producer đang gửi message: bỏ message (dropping messages), đệm (buffering), hoặc áp dụng backpressure (áp lực ngược). Trong cách phân loại này, cách tiếp cận dựa trên log là một dạng buffering với một bộ đệm lớn nhưng có kích thước cố định (bị giới hạn bởi dung lượng đĩa khả dụng).

> _**Giải thích:** backpressure là cơ chế khi bên nhận quá tải thì "đẩy ngược" áp lực lên bên gửi, buộc bên gửi chậm lại — giống như khi nước chảy vào một cái phễu nhỏ, nước phía trên dồn lại và làm dòng chảy chậm đi. Ba lựa chọn nói trên: hoặc vứt bớt nước (drop), hoặc hứng vào một cái thùng lớn (buffer), hoặc khóa bớt vòi (backpressure)._

Nếu một consumer tụt lại quá xa đến mức các message nó cần đã cũ hơn những gì còn được giữ lại trên đĩa, thì nó sẽ không thể đọc được những message đó — vậy nên broker trên thực tế đã bỏ đi các message cũ vượt ra ngoài kích thước mà bộ đệm có thể chứa. Bạn có thể giám sát (monitor) xem một consumer đang tụt lại bao xa so với đầu (head) của log, và phát cảnh báo (alert) nếu nó tụt lại đáng kể. Vì bộ đệm lớn, nên có đủ thời gian để một người vận hành (human operator) khắc phục consumer chậm và để nó bắt kịp trước khi nó bắt đầu bỏ lỡ message.

Ngay cả khi một consumer quả thực tụt lại quá xa và bắt đầu bỏ lỡ message, thì chỉ riêng consumer đó bị ảnh hưởng; nó không làm gián đoạn dịch vụ đối với các consumer khác. Sự thật này là một lợi thế vận hành (operational advantage) lớn: bạn có thể tiêu thụ một production log mang tính thử nghiệm để phục vụ mục đích phát triển (development), kiểm thử (testing) hoặc gỡ lỗi (debugging), mà không phải lo lắng nhiều về việc làm gián đoạn các dịch vụ production. Khi một consumer bị tắt hoặc sập (crash), nó dừng tiêu thụ tài nguyên — thứ duy nhất còn lại là consumer offset của nó.

Hành vi này cũng trái ngược với các message broker truyền thống, nơi bạn cần cẩn thận xóa bất kỳ hàng đợi nào mà consumer của nó đã bị tắt — nếu không chúng sẽ tiếp tục tích lũy message một cách không cần thiết và lấy đi bộ nhớ của những consumer vẫn còn đang hoạt động.

### Phát lại các message cũ (Replaying old messages)

Trước đây chúng ta đã lưu ý rằng với các message broker kiểu AMQP và JMS, việc xử lý và xác nhận (acknowledging) message là một thao tác mang tính phá hủy, vì nó khiến các message bị xóa trên broker. Mặt khác, trong một log-based message broker, việc tiêu thụ message giống như đọc từ một file hơn: đó là một thao tác chỉ-đọc, không làm thay đổi log.

Tác dụng phụ duy nhất của việc xử lý, ngoài bất kỳ output nào của consumer, là consumer offset dịch chuyển về phía trước. Nhưng offset nằm dưới sự kiểm soát của consumer, nên nó có thể dễ dàng được thao túng (manipulate) nếu cần: ví dụ, bạn có thể khởi động một bản sao của một consumer với các offset của ngày hôm qua và ghi output sang một vị trí khác, nhằm xử lý lại (reprocess) lượng message trị giá một ngày vừa qua. Bạn có thể lặp lại điều này bao nhiêu lần tùy ý, thay đổi mã xử lý.

Khía cạnh này khiến cho nhắn tin dựa trên log giống với các batch process của chương trước hơn, nơi dữ liệu phái sinh được tách bạch rõ ràng khỏi dữ liệu input thông qua một tiến trình biến đổi (transformation) có thể lặp lại. Nó cho phép thử nghiệm nhiều hơn và khôi phục dễ dàng hơn từ các lỗi (error) và bug, khiến nó trở thành một công cụ tốt để tích hợp các luồng dữ liệu (dataflow) bên trong một tổ chức [24].

---

[^i]: Có thể tạo ra một cơ chế cân bằng tải trong đó hai consumer chia sẻ công việc xử lý một partition bằng cách cả hai cùng đọc toàn bộ tập message, nhưng một consumer chỉ xét các message có offset đánh số chẵn (even-numbered) còn consumer kia xử lý các offset đánh số lẻ (odd-numbered). Một cách khác, bạn có thể phân tán việc xử lý message lên một thread pool (bể luồng), nhưng cách tiếp cận đó làm phức tạp việc quản lý consumer offset. Nói chung, xử lý đơn luồng (single-threaded) một partition là lựa chọn tốt hơn, và có thể tăng tính song song bằng cách dùng nhiều partition hơn.


## Databases và Streams (Cơ sở dữ liệu và các luồng)

Chúng ta đã rút ra một số phép so sánh giữa message broker và database (cơ sở dữ liệu). Mặc dù theo truyền thống chúng được xem là hai loại công cụ riêng biệt, chúng ta đã thấy rằng log-based message broker đã thành công trong việc lấy các ý tưởng từ database và áp dụng chúng vào messaging (truyền tin nhắn). Chúng ta cũng có thể đi theo chiều ngược lại: lấy các ý tưởng từ messaging và streams, rồi áp dụng chúng vào database.

Trước đây chúng ta đã nói rằng một event (sự kiện) là một bản ghi về một điều gì đó đã xảy ra tại một thời điểm nào đó. Điều đã xảy ra có thể là một hành động của người dùng (ví dụ, gõ một câu truy vấn tìm kiếm), hoặc một số đọc từ cảm biến, nhưng nó cũng có thể là một thao tác ghi vào database. Việc một thứ gì đó được ghi vào database là một event có thể được nắm bắt (captured), lưu trữ và xử lý. Quan sát này gợi ý rằng mối liên hệ giữa database và streams sâu sắc hơn nhiều so với chỉ là việc lưu trữ vật lý các log trên đĩa — nó khá là cơ bản.

Thực ra, một replication log (nhật ký nhân bản; xem "Implementation of Replication Logs" ở trang 158) là một stream gồm các database write event (sự kiện ghi vào cơ sở dữ liệu), được tạo ra bởi leader khi nó xử lý các transaction. Các follower áp dụng stream các thao tác ghi đó vào bản sao database của chính chúng và nhờ vậy cuối cùng có được một bản sao chính xác của cùng dữ liệu đó. Các event trong replication log mô tả những thay đổi dữ liệu đã xảy ra.

Chúng ta cũng đã gặp nguyên lý state machine replication (nhân bản máy trạng thái) trong "Total Order Broadcast" ở trang 348, nguyên lý này phát biểu rằng: nếu mỗi event đại diện cho một thao tác ghi vào database, và mỗi replica (bản sao) xử lý cùng các event đó theo cùng một thứ tự, thì tất cả các replica cuối cùng sẽ kết thúc ở cùng một trạng thái cuối. (Việc xử lý một event được giả định là một thao tác có tính tất định — deterministic.) Đây chỉ là một trường hợp khác của event stream mà thôi!

> _**Giải thích:** Hãy hình dung database như một cuốn sổ kế toán. Thay vì copy nguyên cuốn sổ cho từng chi nhánh, "trụ sở chính" (leader) chỉ đọc to ra từng dòng giao dịch theo đúng thứ tự: "dòng 1: cộng 100", "dòng 2: trừ 50"... Mỗi chi nhánh (follower) chép lại y hệt theo đúng trình tự đó. Vì các phép tính là tất định (cùng input, cùng thứ tự thì cho cùng kết quả), nên cuối cùng mọi cuốn sổ ở mọi chi nhánh đều giống hệt nhau. Đó chính là ý tưởng coi "luồng các thao tác ghi vào DB" như một event stream._

Trong mục này, trước tiên chúng ta sẽ xem xét một vấn đề nảy sinh trong các hệ thống dữ liệu không đồng nhất (heterogeneous data systems), rồi sau đó khám phá cách chúng ta có thể giải quyết nó bằng cách đưa các ý tưởng từ event stream vào database.

### Giữ các hệ thống đồng bộ (Keeping Systems in Sync)

Như chúng ta đã thấy xuyên suốt cuốn sách này, không có một hệ thống đơn lẻ nào có thể thỏa mãn mọi nhu cầu lưu trữ, truy vấn và xử lý dữ liệu. Trên thực tế, hầu hết các ứng dụng có quy mô đáng kể đều cần kết hợp nhiều công nghệ khác nhau để đáp ứng các yêu cầu của chúng: ví dụ, dùng một OLTP database để phục vụ các yêu cầu của người dùng, một cache để tăng tốc các yêu cầu phổ biến, một full-text index (chỉ mục toàn văn) để xử lý các truy vấn tìm kiếm, và một data warehouse (kho dữ liệu) để phân tích. Mỗi thành phần trong số này có bản sao dữ liệu riêng của nó, được lưu trữ theo cách biểu diễn riêng đã được tối ưu cho mục đích riêng của nó.

Khi cùng một dữ liệu (hoặc dữ liệu có liên quan) xuất hiện ở nhiều nơi khác nhau, chúng cần được giữ đồng bộ (in sync) với nhau: nếu một mục được cập nhật trong database, thì nó cũng cần được cập nhật trong cache, các search index, và data warehouse. Đối với data warehouse, việc đồng bộ hóa này thường được thực hiện bởi các ETL process (xem "Data Warehousing" ở trang 91), thường là bằng cách lấy một bản sao đầy đủ của một database, biến đổi nó, rồi nạp hàng loạt (bulk-loading) vào data warehouse — nói cách khác, đây là một batch process (tiến trình xử lý theo lô). Tương tự, chúng ta đã thấy trong "The Output of Batch Workflows" ở trang 411 cách mà các search index, hệ thống gợi ý (recommendation systems), và các hệ thống dữ liệu phái sinh (derived data systems) khác có thể được tạo ra bằng các batch process.

Nếu việc dump (kết xuất) toàn bộ database theo định kỳ là quá chậm, thì một giải pháp thay thế đôi khi được dùng là dual writes (ghi kép), trong đó mã ứng dụng ghi một cách tường minh vào từng hệ thống mỗi khi dữ liệu thay đổi: ví dụ, đầu tiên ghi vào database, rồi cập nhật search index, rồi vô hiệu hóa (invalidating) các mục cache (hoặc thậm chí thực hiện các thao tác ghi đó đồng thời).

Tuy nhiên, dual writes có một số vấn đề nghiêm trọng, một trong số đó là một race condition (tình trạng tranh chấp) được minh họa trong Figure 11-4. Trong ví dụ này, hai client đồng thời muốn cập nhật một mục X: client 1 muốn đặt giá trị thành A, và client 2 muốn đặt nó thành B. Cả hai client đều trước tiên ghi giá trị mới vào database, rồi sau đó ghi nó vào search index. Do sự trùng hợp về thời điểm không may, các yêu cầu bị xen kẽ (interleaved): database đầu tiên thấy thao tác ghi từ client 1 đặt giá trị thành A, rồi đến thao tác ghi từ client 2 đặt giá trị thành B, nên giá trị cuối cùng trong database là B. Còn search index thì đầu tiên thấy thao tác ghi từ client 2, rồi đến client 1, nên giá trị cuối cùng trong search index là A. Hai hệ thống bây giờ không nhất quán với nhau một cách vĩnh viễn, mặc dù không có lỗi nào xảy ra cả.

_(Hình 11-4: Trong database, X đầu tiên được đặt thành A rồi đến B, trong khi ở search index các thao tác ghi đến theo thứ tự ngược lại.)_

> _**Giải thích:** Race condition ở đây giống như hai người cùng nhắn tin chỉnh sửa một tài liệu chung. Người A bảo nhân viên 1 "ghi giá trị A", người B bảo nhân viên 2 "ghi giá trị B". Hai nhân viên này lại phải cập nhật vào hai cuốn sổ (database và search index) một cách riêng rẽ. Vì không ai điều phối thứ tự chung, nên cuốn sổ thứ nhất nhận lệnh A trước B (kết thúc là B), còn cuốn sổ thứ hai nhận lệnh B trước A (kết thúc là A). Không có ai báo lỗi, nhưng hai cuốn sổ giờ mãi mãi ghi hai giá trị khác nhau._

Trừ khi bạn có một cơ chế phát hiện tính đồng thời (concurrency detection) bổ sung nào đó, chẳng hạn như các version vector (vector phiên bản) mà chúng ta đã thảo luận trong "Detecting Concurrent Writes" ở trang 184, bạn thậm chí sẽ không nhận ra rằng các thao tác ghi đồng thời (concurrent writes) đã xảy ra — một giá trị sẽ chỉ đơn giản âm thầm ghi đè lên một giá trị khác.

Một vấn đề khác của dual writes là một trong các thao tác ghi có thể thất bại trong khi thao tác kia thành công. Đây là một vấn đề về fault-tolerance (khả năng chịu lỗi) chứ không phải là một vấn đề về tính đồng thời, nhưng nó cũng dẫn đến hệ quả là hai hệ thống trở nên không nhất quán với nhau. Việc đảm bảo rằng cả hai cùng thành công hoặc cùng thất bại là một trường hợp của bài toán atomic commit (commit nguyên tử), vốn rất tốn kém để giải quyết (xem "Atomic Commit and Two-Phase Commit (2PC)" ở trang 354).

Nếu bạn chỉ có một database được nhân bản với một leader duy nhất, thì leader đó sẽ quyết định thứ tự của các thao tác ghi, nên cách tiếp cận state machine replication hoạt động được giữa các replica của database. Tuy nhiên, trong Figure 11-4 không có một leader duy nhất: database có thể có một leader và search index có thể có một leader, nhưng không bên nào đi theo (follow) bên nào, và vì vậy các xung đột (conflict) có thể xảy ra (xem "Multi-Leader Replication" ở trang 168). Tình hình sẽ tốt hơn nếu thực sự chỉ có một leader duy nhất — ví dụ, database — và nếu chúng ta có thể biến search index thành một follower của database. Nhưng liệu điều này có khả thi trong thực tế không?

## Change Data Capture (thu thập dữ liệu thay đổi)

Vấn đề của replication log (nhật ký nhân bản) ở hầu hết các database là từ lâu chúng vẫn được coi là một chi tiết triển khai nội bộ của database, chứ không phải một API công khai. Client được kỳ vọng truy vấn database thông qua data model và query language của nó, chứ không phải parse replication log rồi cố gắng trích xuất dữ liệu từ đó.

Trong nhiều thập kỷ, rất nhiều database đơn giản là không có cách nào được tài liệu hóa để lấy ra log of changes (nhật ký các thay đổi) đã được ghi vào chúng. Vì lý do này, việc lấy tất cả các thay đổi được thực hiện trong một database và nhân bản chúng sang một công nghệ lưu trữ khác như search index, cache, hay data warehouse là rất khó khăn.

Gần đây hơn, ngày càng có nhiều sự quan tâm dành cho change data capture (CDC) (thu thập dữ liệu thay đổi), tức là quá trình quan sát tất cả các data change (thay đổi dữ liệu) được ghi vào một database và trích xuất chúng dưới một dạng có thể nhân bản sang các hệ thống khác. CDC đặc biệt thú vị nếu các thay đổi được cung cấp dưới dạng một stream (luồng), ngay lập tức khi chúng được ghi.

Ví dụ, bạn có thể thu thập các thay đổi trong một database và liên tục áp dụng chính những thay đổi đó vào một search index. Nếu log of changes được áp dụng theo cùng một thứ tự, bạn có thể kỳ vọng dữ liệu trong search index sẽ khớp với dữ liệu trong database. Search index và bất kỳ derived data system (hệ thống dữ liệu phái sinh) nào khác chỉ đơn giản là các consumer của change stream (luồng thay đổi), như minh họa trong Hình 11-5.

> _**Giải thích:** Hãy hình dung database là cuốn sổ cái gốc, còn search index giống như một bảng mục lục bạn tự lập để tra cứu nhanh. Mỗi khi sổ cái có thay đổi (thêm/sửa/xóa một dòng), bạn lặp lại đúng thao tác đó vào bảng mục lục theo đúng thứ tự. Miễn là làm đúng thứ tự, bảng mục lục luôn phản ánh trung thực sổ cái. CDC chính là cơ chế "đọc trộm" luồng thay đổi của sổ cái để các bảng tra cứu phụ luôn được cập nhật._

_(Hình 11-5: Lấy dữ liệu theo đúng thứ tự nó được ghi vào một database, rồi áp dụng các thay đổi vào các hệ thống khác theo cùng thứ tự đó.)_

### Triển khai change data capture (Implementing change data capture)

Chúng ta có thể gọi các log consumer (bên tiêu thụ log) là derived data system, như đã bàn trong phần giới thiệu của Part III: dữ liệu được lưu trong search index và data warehouse chỉ là một góc nhìn (view) khác lên dữ liệu trong system of record (hệ thống bản ghi gốc). Change data capture là một cơ chế đảm bảo rằng tất cả các thay đổi được thực hiện trên system of record cũng được phản ánh trong các derived data system, để các hệ thống phái sinh này có một bản sao chính xác của dữ liệu.

Về bản chất, change data capture biến một database thành leader (cái mà từ đó các thay đổi được thu thập), và biến những cái còn lại thành follower. Một log-based message broker (message broker dựa trên log) rất phù hợp để vận chuyển các change event (sự kiện thay đổi) từ database nguồn, vì nó bảo toàn thứ tự (ordering) của các message (tránh được vấn đề đảo thứ tự ở Hình 11-2).

Database trigger có thể được dùng để triển khai change data capture (xem "Trigger-based replication" ở trang 161) bằng cách đăng ký các trigger quan sát mọi thay đổi đối với các data table (bảng dữ liệu) và thêm các bản ghi tương ứng vào một changelog table (bảng nhật ký thay đổi). Tuy nhiên, các trigger thường mong manh (fragile) và có chi phí hiệu năng (performance overhead) đáng kể. Parse replication log có thể là một cách tiếp cận bền vững hơn, mặc dù nó cũng đi kèm những thách thức, chẳng hạn như việc xử lý các thay đổi schema (schema change).

Databus [25] của LinkedIn, Wormhole [26] của Facebook, và Sherpa [27] của Yahoo! sử dụng ý tưởng này ở quy mô lớn. Bottled Water triển khai CDC cho PostgreSQL bằng một API giải mã write-ahead log [28], Maxwell và Debezium làm điều tương tự cho MySQL bằng cách parse binlog [29, 30, 31], Mongoriver đọc MongoDB oplog [32, 33], còn GoldenGate cung cấp các tiện ích tương tự cho Oracle [34, 35].

Giống như message broker, change data capture thường là bất đồng bộ (asynchronous): database đóng vai trò system of record không chờ thay đổi được áp dụng vào các consumer trước khi commit nó. Thiết kế này có lợi thế về mặt vận hành là việc thêm một consumer chậm không ảnh hưởng quá nhiều đến system of record, nhưng nó có nhược điểm là tất cả các vấn đề của replication lag (độ trễ nhân bản) đều áp dụng (xem "Problems with Replication Lag" ở trang 161).

### Snapshot ban đầu (Initial snapshot)

Nếu bạn có log of all changes từng được thực hiện trên một database, bạn có thể tái dựng (reconstruct) toàn bộ trạng thái của database bằng cách replay (phát lại) log đó. Tuy nhiên, trong nhiều trường hợp, việc giữ tất cả các thay đổi mãi mãi sẽ tốn quá nhiều dung lượng đĩa, và việc replay nó sẽ mất quá nhiều thời gian, nên log cần được cắt bớt (truncate).

Ví dụ, việc xây dựng một full-text index mới đòi hỏi một bản sao đầy đủ của toàn bộ database — chỉ áp dụng một log gồm các thay đổi gần đây là không đủ, vì nó sẽ thiếu các mục không được cập nhật gần đây. Do đó, nếu bạn không có toàn bộ lịch sử log, bạn cần bắt đầu bằng một snapshot nhất quán (consistent snapshot), như đã bàn trước đó trong "Setting Up New Followers" ở trang 155.

Snapshot của database phải tương ứng với một vị trí (position) hay offset đã biết trong change log, để bạn biết cần bắt đầu áp dụng các thay đổi từ điểm nào sau khi snapshot đã được xử lý. Một số công cụ CDC tích hợp sẵn tiện ích snapshot này, trong khi số khác để nó là một thao tác thủ công.

### Log compaction (nén log)

Nếu bạn chỉ có thể giữ một lượng lịch sử log giới hạn, bạn sẽ phải thực hiện lại quá trình snapshot mỗi lần muốn thêm một derived data system mới. Tuy nhiên, log compaction (nén log) cung cấp một giải pháp thay thế tốt.

Chúng ta đã bàn về log compaction trước đó trong "Hash Indexes" ở trang 72, trong bối cảnh của các log-structured storage engine (storage engine cấu trúc log) (xem Hình 3-2 để có ví dụ). Nguyên lý rất đơn giản: storage engine định kỳ tìm các log record (bản ghi log) có cùng key, vứt bỏ mọi bản trùng lặp, và chỉ giữ lại bản cập nhật mới nhất cho mỗi key. Quá trình nén và trộn (compaction and merging) này chạy ngầm ở background.

Trong một log-structured storage engine, một bản cập nhật mang một giá trị null đặc biệt (một tombstone — bia mộ) cho biết một key đã bị xóa, và khiến nó bị loại bỏ trong quá trình log compaction. Nhưng miễn là một key chưa bị ghi đè hay xóa, nó vẫn nằm trong log mãi mãi. Dung lượng đĩa cần cho một log đã được nén như vậy chỉ phụ thuộc vào nội dung hiện tại của database, chứ không phụ thuộc vào số lượng write từng xảy ra trong database. Nếu cùng một key thường xuyên bị ghi đè, các giá trị trước đó cuối cùng sẽ bị thu gom rác (garbage-collected), và chỉ giá trị mới nhất được giữ lại.

> _**Giải thích:** Hãy tưởng tượng một bảng trắng mà mỗi người ghi tên kèm số điện thoại của mình. Nếu một người đổi số nhiều lần, thay vì giữ lại mọi lần ghi cũ, bạn chỉ cần xóa các số cũ và giữ số mới nhất. Tombstone là khi ai đó ghi "xóa tôi đi" — lúc dọn bảng, dòng đó cũng bị xóa hẳn. Nhờ vậy, kích thước bảng chỉ phụ thuộc vào số người hiện đang có mặt, chứ không phụ thuộc vào tổng số lần mọi người đã ghi/sửa._

Cùng ý tưởng đó cũng hoạt động trong bối cảnh của log-based message broker và change data capture. Nếu hệ thống CDC được thiết lập sao cho mỗi thay đổi đều có một primary key (khóa chính), và mỗi bản cập nhật cho một key sẽ thay thế giá trị trước đó của key đó, thì chỉ cần giữ lại write mới nhất cho một key cụ thể là đủ.

Bây giờ, bất cứ khi nào bạn muốn xây dựng lại một derived data system như search index, bạn có thể khởi động một consumer mới từ offset 0 của log-compacted topic (topic đã được nén log), và quét tuần tự qua tất cả các message trong log. Log được đảm bảo chứa giá trị mới nhất của mọi key trong database (và có thể một số giá trị cũ hơn) — nói cách khác, bạn có thể dùng nó để lấy một bản sao đầy đủ nội dung của database mà không cần phải chụp một snapshot khác từ database nguồn của CDC.

Tính năng log compaction này được Apache Kafka hỗ trợ. Như chúng ta sẽ thấy ở phần sau của chương này, nó cho phép message broker được dùng làm bộ lưu trữ bền vững (durable storage), chứ không chỉ để truyền message thoáng qua (transient messaging).

### Hỗ trợ API cho change stream (API support for change streams)

Ngày càng nhiều database bắt đầu hỗ trợ change stream như một interface hạng nhất (first-class interface), thay vì kiểu nỗ lực CDC chắp vá thêm và phải đảo ngược kỹ thuật (reverse-engineered) như thường thấy. Ví dụ, RethinkDB cho phép các query đăng ký nhận thông báo khi kết quả của một query thay đổi [36], Firebase [37] và CouchDB [38] cung cấp đồng bộ hóa dữ liệu (data synchronization) dựa trên một change feed (luồng thay đổi) mà cũng được cung cấp cho ứng dụng, còn Meteor dùng MongoDB oplog để đăng ký các thay đổi dữ liệu và cập nhật giao diện người dùng [39]. VoltDB cho phép các transaction liên tục export dữ liệu từ một database dưới dạng một stream [40]. Database biểu diễn một output stream (luồng đầu ra) trong relational data model (mô hình dữ liệu quan hệ) dưới dạng một table mà các transaction có thể chèn các tuple vào, nhưng không thể truy vấn. Stream khi đó bao gồm log gồm các tuple mà các transaction đã commit ghi vào bảng đặc biệt này, theo thứ tự chúng được commit. Các consumer bên ngoài có thể tiêu thụ log này một cách bất đồng bộ và dùng nó để cập nhật các derived data system.

Kafka Connect [41] là một nỗ lực tích hợp các công cụ change data capture cho nhiều loại hệ thống database khác nhau với Kafka. Một khi luồng change event đã nằm trong Kafka, nó có thể được dùng để cập nhật các derived data system như search index, và cũng đưa vào các hệ thống stream processing như sẽ bàn ở phần sau của chương này.


## Event Sourcing (lưu trữ theo sự kiện)

Có một số điểm tương đồng giữa những ý tưởng mà chúng ta đã thảo luận ở đây với event sourcing (lưu trữ theo sự kiện), một kỹ thuật được phát triển trong cộng đồng domain-driven design (DDD — thiết kế hướng theo lĩnh vực nghiệp vụ) [42, 43, 44]. Chúng ta sẽ thảo luận ngắn gọn về event sourcing, bởi vì nó tích hợp một số ý tưởng hữu ích và phù hợp cho các hệ thống streaming.

Tương tự như change data capture (thu thập thay đổi dữ liệu), event sourcing bao gồm việc lưu trữ tất cả các thay đổi đối với trạng thái ứng dụng dưới dạng một log gồm các change event (sự kiện thay đổi). Khác biệt lớn nhất là event sourcing áp dụng ý tưởng này ở một mức độ trừu tượng (level of abstraction) khác:

- Trong change data capture, ứng dụng sử dụng database theo cách có thể thay đổi (mutable), cập nhật và xóa các bản ghi tùy ý. Log các thay đổi được trích xuất từ database ở mức thấp (ví dụ, bằng cách phân tích cú pháp replication log), điều này đảm bảo rằng thứ tự các thao tác ghi được trích xuất từ database khớp với thứ tự mà chúng thực sự được ghi vào, qua đó tránh được race condition (tình trạng tranh chấp) trong Hình 11-4. Ứng dụng đang ghi vào database không cần phải biết rằng CDC đang diễn ra.
- Trong event sourcing, logic của ứng dụng được xây dựng một cách rõ ràng dựa trên các sự kiện bất biến (immutable event) được ghi vào một event log (log sự kiện). Trong trường hợp này, event store (kho lưu sự kiện) chỉ cho phép ghi nối thêm (append-only), còn các thao tác cập nhật hoặc xóa thì bị hạn chế hoặc cấm hoàn toàn. Các sự kiện được thiết kế để phản ánh những điều đã xảy ra ở mức ứng dụng (application level), thay vì các thay đổi trạng thái ở mức thấp.

Event sourcing là một kỹ thuật mạnh mẽ để mô hình hóa dữ liệu (data modeling): từ góc nhìn của ứng dụng, việc ghi lại các hành động của người dùng dưới dạng các sự kiện bất biến mang nhiều ý nghĩa hơn so với việc ghi lại tác động của những hành động đó lên một database có thể thay đổi. Event sourcing giúp việc phát triển ứng dụng theo thời gian trở nên dễ dàng hơn, hỗ trợ việc debug (gỡ lỗi) bằng cách giúp ta dễ hiểu hơn — sau khi sự việc đã xảy ra — vì sao một điều gì đó đã diễn ra, và bảo vệ chống lại các lỗi của ứng dụng (xem mục "Advantages of immutable events" ở trang 460).

> _**Giải thích:** Hãy hình dung một cuốn sổ ghi chép giao dịch ở cửa hàng. Thay vì chỉ ghi "số dư hiện tại là 100k" (rồi mỗi lần thay đổi lại tẩy xóa và viết số mới — đây là cách mutable database làm), event sourcing ghi từng dòng "nạp 50k", "chi 30k", "nạp 80k"... và không bao giờ tẩy xóa. Muốn biết số dư hiện tại thì cộng lại từ đầu. Cách này giữ được toàn bộ lịch sử và "ý định" của từng hành động, nên khi cần truy vết "tại sao số dư lại thành thế này" thì cực kỳ dễ._

Ví dụ, việc lưu trữ sự kiện "học viên đã hủy đăng ký khóa học của họ" thể hiện rõ ràng ý định (intent) của một hành động đơn lẻ theo cách trung lập, trong khi đó các tác dụng phụ (side effect) "một mục đã bị xóa khỏi bảng enrollments, và một lý do hủy đã được thêm vào bảng student feedback" lại nhúng vào trong nó rất nhiều giả định về cách dữ liệu sẽ được sử dụng về sau. Nếu một tính năng mới của ứng dụng được giới thiệu — ví dụ, "chỗ trống được dành cho người tiếp theo trong danh sách chờ" — thì cách tiếp cận event sourcing cho phép tác dụng phụ mới đó dễ dàng được móc nối (chain) vào sự kiện đã có sẵn.

> _**Giải thích:** Điểm mấu chốt là sự kiện ghi lại "người dùng muốn gì" (hủy đăng ký), còn side effect ghi lại "hệ thống đã làm gì để thực thi" (xóa dòng này, thêm dòng kia). Nếu ban đầu ta chỉ lưu side effect, thì khi nghiệp vụ thay đổi (giờ muốn tự động gọi người trong danh sách chờ), ta sẽ không có đủ thông tin để xử lý vì đã mất đi ý định gốc. Còn nếu lưu sự kiện gốc, ta chỉ cần viết thêm logic xử lý sự kiện "đã hủy" đó là xong._

Event sourcing tương tự với chronicle data model (mô hình dữ liệu biên niên sử) [45], và cũng có những điểm tương đồng giữa một event log với fact table (bảng sự kiện) mà bạn thấy trong một star schema (lược đồ hình sao) (xem mục "Stars and Snowflakes: Schemas for Analytics" ở trang 93).

Các database chuyên dụng như Event Store [46] đã được phát triển để hỗ trợ các ứng dụng sử dụng event sourcing, nhưng nhìn chung cách tiếp cận này độc lập với bất kỳ công cụ cụ thể nào. Một database thông thường hoặc một log-based message broker (message broker dựa trên log) cũng có thể được dùng để xây dựng các ứng dụng theo phong cách này.

### Suy ra trạng thái hiện tại từ event log (Deriving current state from the event log)

Bản thân một event log thì không hữu ích lắm, bởi vì người dùng nói chung mong muốn nhìn thấy trạng thái hiện tại (current state) của hệ thống, chứ không phải lịch sử các lần sửa đổi. Ví dụ, trên một website mua sắm, người dùng mong muốn có thể nhìn thấy nội dung hiện tại của giỏ hàng, chứ không phải một danh sách chỉ ghi nối thêm (append-only) của tất cả các thay đổi mà họ từng thực hiện đối với giỏ hàng.

Vì vậy, các ứng dụng sử dụng event sourcing cần lấy log các sự kiện (đại diện cho dữ liệu được ghi vào hệ thống) và biến đổi nó thành trạng thái ứng dụng (application state) phù hợp để hiển thị cho người dùng (tức là cách thức dữ liệu được đọc ra khỏi hệ thống [47]). Phép biến đổi này có thể sử dụng logic tùy ý, nhưng nó nên có tính tất định (deterministic) để bạn có thể chạy lại và suy ra cùng một trạng thái ứng dụng từ event log.

Giống như với change data capture, việc phát lại (replay) event log cho phép bạn tái dựng (reconstruct) trạng thái hiện tại của hệ thống. Tuy nhiên, log compaction (nén log) cần được xử lý theo cách khác:

- Một CDC event cho thao tác cập nhật một bản ghi thường chứa toàn bộ phiên bản mới của bản ghi đó, vì vậy giá trị hiện tại của một primary key (khóa chính) được xác định hoàn toàn bởi sự kiện gần đây nhất đối với primary key đó, và log compaction có thể loại bỏ các sự kiện trước đó cho cùng một key.
- Mặt khác, với event sourcing, các sự kiện được mô hình hóa ở mức cao hơn: một sự kiện thường thể hiện ý định của một hành động người dùng, chứ không phải cơ chế cập nhật trạng thái đã xảy ra như là kết quả của hành động đó. Trong trường hợp này, các sự kiện sau thường không ghi đè (override) các sự kiện trước, và do đó bạn cần toàn bộ lịch sử các sự kiện để tái dựng trạng thái cuối cùng. Log compaction không thể thực hiện theo cùng một cách.

> _**Giải thích:** Quay lại ví dụ cuốn sổ giao dịch. Với CDC, mỗi dòng đã là "số dư = 100k" trọn vẹn, nên ta chỉ cần giữ dòng cuối cùng và xóa hết dòng cũ (đó là log compaction). Còn với event sourcing, mỗi dòng chỉ là "+50k" hay "-30k" — không dòng nào tự nó cho biết số dư, nên xóa bất kỳ dòng nào cũng làm sai kết quả. Vì vậy event sourcing buộc phải giữ đủ lịch sử._

Các ứng dụng sử dụng event sourcing thường có một cơ chế nào đó để lưu trữ snapshot (ảnh chụp) của trạng thái hiện tại được suy ra từ log các sự kiện, để chúng không cần phải xử lý lại toàn bộ log nhiều lần. Tuy nhiên, đây chỉ là một tối ưu hóa hiệu năng (performance optimization) nhằm tăng tốc độ đọc và phục hồi sau sự cố (crash); chủ ý là hệ thống có khả năng lưu trữ tất cả các sự kiện thô (raw event) mãi mãi và xử lý lại toàn bộ event log bất cứ khi nào cần. Chúng ta thảo luận về giả định này trong mục "Limitations of immutability" ở trang 463.

### Lệnh và sự kiện (Commands and events)

Triết lý của event sourcing rất cẩn trọng trong việc phân biệt giữa các sự kiện (event) và các lệnh (command) [48]. Khi một yêu cầu từ người dùng lần đầu tiên đến, ban đầu nó là một command: tại thời điểm này nó vẫn có thể thất bại, ví dụ vì một điều kiện toàn vẹn (integrity condition) nào đó bị vi phạm. Trước tiên ứng dụng phải xác nhận rằng nó có thể thực thi command đó. Nếu việc xác nhận (validation) thành công và command được chấp nhận, nó trở thành một event (sự kiện), thứ vừa bền vững (durable) vừa bất biến (immutable).

Ví dụ, nếu một người dùng cố gắng đăng ký một username cụ thể, hoặc đặt một chỗ ngồi trên máy bay hay trong rạp hát, thì ứng dụng cần kiểm tra rằng username hoặc chỗ ngồi đó chưa bị người khác lấy. (Chúng ta đã thảo luận ví dụ này trước đó trong mục "Fault-Tolerant Consensus" ở trang 364.) Khi việc kiểm tra đó đã thành công, ứng dụng có thể sinh ra một event để biểu thị rằng một username cụ thể đã được đăng ký bởi một user ID cụ thể, hoặc rằng một chỗ ngồi cụ thể đã được đặt cho một khách hàng cụ thể.

Tại thời điểm event được sinh ra, nó trở thành một sự thật (fact). Ngay cả khi sau này khách hàng quyết định thay đổi hoặc hủy đặt chỗ, thì sự thật vẫn đúng rằng trước đó họ đã từng giữ một đặt chỗ cho một chỗ ngồi cụ thể, và việc thay đổi hoặc hủy là một event riêng biệt được thêm vào sau đó.

Một consumer của event stream không được phép từ chối một event: vào thời điểm consumer nhìn thấy event đó, nó đã là một phần bất biến của log rồi, và nó có thể đã được các consumer khác nhìn thấy. Do đó, bất kỳ việc xác nhận (validation) nào đối với một command đều cần phải diễn ra một cách đồng bộ (synchronously), trước khi nó trở thành một event — ví dụ, bằng cách sử dụng một serializable transaction (giao dịch tuần tự hóa được) vốn xác nhận command và phát hành (publish) event một cách nguyên tử (atomically).

Một cách khác, yêu cầu đặt chỗ của người dùng có thể được tách thành hai event: đầu tiên là một đặt chỗ tạm thời (tentative reservation), và sau đó là một event xác nhận (confirmation event) riêng biệt một khi việc đặt chỗ đã được xác nhận (như đã thảo luận trong mục "Implementing linearizable storage using total order broadcast" ở trang 350). Việc tách này cho phép quá trình xác nhận diễn ra trong một tiến trình bất đồng bộ (asynchronous process).


## State, Streams, and Immutability (Trạng thái, Stream và tính bất biến)

Ở Chapter 10 chúng ta đã thấy rằng batch processing (xử lý theo lô) hưởng lợi từ tính immutable (bất biến) của các input file của nó, nhờ vậy bạn có thể chạy các processing job thử nghiệm trên các input file hiện có mà không sợ làm hỏng chúng. Nguyên lý về tính bất biến này cũng chính là thứ làm cho event sourcing và change data capture (CDC — thu thập thay đổi dữ liệu) trở nên mạnh mẽ đến vậy.

Thông thường chúng ta nghĩ về database như nơi lưu trữ trạng thái hiện tại của ứng dụng — cách biểu diễn này được tối ưu cho việc đọc, và nó thường là cách thuận tiện nhất để phục vụ truy vấn. Bản chất của trạng thái là nó thay đổi, nên database hỗ trợ cả việc cập nhật (update) và xóa (delete) dữ liệu chứ không chỉ chèn (insert). Điều này khớp với tính bất biến như thế nào?

Bất cứ khi nào bạn có một trạng thái thay đổi, trạng thái đó là kết quả của các event đã làm biến đổi (mutate) nó theo thời gian. Ví dụ, danh sách các ghế hiện đang còn trống là kết quả của các đặt chỗ (reservation) mà bạn đã xử lý; số dư tài khoản hiện tại là kết quả của các khoản ghi có (credit) và ghi nợ (debit) trên tài khoản; và biểu đồ thời gian phản hồi (response time) của web server của bạn là một phép tổng hợp (aggregation) các thời gian phản hồi riêng lẻ của tất cả các web request đã xảy ra. Dù trạng thái thay đổi như thế nào đi nữa, luôn có một chuỗi các event đã gây ra những thay đổi đó. Ngay cả khi mọi thứ được làm rồi lại được hoàn tác, sự thật vẫn không thay đổi: các event đó đã từng xảy ra. Ý tưởng cốt lõi là: mutable state (trạng thái có thể thay đổi) và một append-only log (log chỉ-thêm-vào) gồm các immutable event không hề mâu thuẫn với nhau: chúng là hai mặt của cùng một đồng xu. Cái log chứa tất cả các thay đổi — changelog (nhật ký thay đổi) — biểu diễn sự tiến hóa của trạng thái theo thời gian.

Nếu bạn có thiên hướng toán học, bạn có thể nói rằng application state (trạng thái ứng dụng) là cái bạn thu được khi bạn tích phân (integrate) một event stream theo thời gian, và một change stream (luồng thay đổi) là cái bạn thu được khi bạn lấy đạo hàm (differentiate) trạng thái theo thời gian, như được minh họa trong Figure 11-6 [49, 50, 51]. Phép so sánh tương tự này có những giới hạn của nó (ví dụ, đạo hàm bậc hai của trạng thái dường như không có ý nghĩa gì), nhưng nó là một điểm khởi đầu hữu ích để suy nghĩ về dữ liệu.

> _**Giải thích:** Hãy tưởng tượng số dư tài khoản ngân hàng của bạn như "trạng thái" (state), còn từng lần nạp/rút tiền là một "event". Nếu bạn cộng dồn (tích phân) tất cả các lần nạp/rút từ đầu đến giờ, bạn ra số dư hiện tại — đó là "trạng thái = tích phân của event stream". Ngược lại, nếu bạn nhìn vào sự chênh lệch số dư giữa hai thời điểm liền nhau (đạo hàm), bạn suy ra được giao dịch nào vừa xảy ra — đó là "change stream = đạo hàm của trạng thái". Đây giống mối quan hệ giữa quãng đường (vị trí) và vận tốc trong vật lý vậy._

_(Hình 11-6: Mối quan hệ giữa trạng thái hiện tại của ứng dụng (current application state) và một event stream.)_

Nếu bạn lưu trữ changelog một cách bền vững (durably), thì điều đó đơn giản có tác dụng làm cho trạng thái trở nên có thể tái tạo lại được (reproducible). Nếu bạn coi cái log gồm các event là system of record (hệ thống nguồn-sự-thật) của mình, và coi mọi mutable state là được dẫn xuất (derived) ra từ nó, thì việc lập luận về dòng chảy của dữ liệu xuyên suốt một hệ thống trở nên dễ dàng hơn. Như Pat Helland nói [52]:

> Transaction log (nhật ký giao dịch) ghi lại tất cả các thay đổi được thực hiện trên database. Append (thêm vào) với tốc độ cao là cách duy nhất để thay đổi cái log. Từ góc nhìn này, nội dung của database giữ một bản cache của các giá trị bản ghi mới nhất trong các log. Sự thật chính là cái log. Database là một cache của một tập con (subset) của log. Cái tập con được cache đó tình cờ chính là giá trị mới nhất của mỗi bản ghi và mỗi giá trị index từ log.

Log compaction (nén log), như đã bàn ở mục "Log compaction" trang 456, là một cách để bắc cầu xóa nhòa ranh giới giữa log và database state: nó chỉ giữ lại phiên bản mới nhất của mỗi bản ghi, và loại bỏ các phiên bản đã bị ghi đè.

### Advantages of immutable events (Ưu điểm của các immutable event)

Tính bất biến trong database là một ý tưởng cũ. Ví dụ, các kế toán viên đã sử dụng tính bất biến trong việc ghi sổ tài chính (financial bookkeeping) suốt nhiều thế kỷ. Khi một giao dịch (transaction) xảy ra, nó được ghi vào một sổ cái (ledger) kiểu append-only, mà về bản chất là một log gồm các event mô tả tiền, hàng hóa, hoặc dịch vụ đã được chuyển giao. Các tài khoản (account), chẳng hạn như lãi và lỗ (profit and loss) hay bảng cân đối kế toán (balance sheet), được dẫn xuất ra từ các giao dịch trong sổ cái bằng cách cộng chúng lại [53].

Nếu có một sai sót xảy ra, các kế toán viên không tẩy xóa hay sửa giao dịch sai trong sổ cái — thay vào đó, họ thêm một giao dịch khác để bù trừ (compensate) cho sai sót đó, ví dụ hoàn lại một khoản thu sai. Giao dịch sai vẫn nằm mãi trong sổ cái, vì nó có thể quan trọng cho mục đích kiểm toán (auditing). Nếu các con số sai, được dẫn xuất từ cái sổ cái sai đó, đã được công bố rồi, thì các con số cho kỳ kế toán tiếp theo sẽ bao gồm một khoản điều chỉnh (correction). Quy trình này hoàn toàn bình thường trong kế toán [54].

Mặc dù khả năng kiểm toán (auditability) như vậy đặc biệt quan trọng trong các hệ thống tài chính, nó cũng có ích cho nhiều hệ thống khác vốn không phải chịu sự quản lý chặt chẽ như thế. Như đã bàn ở mục "Philosophy of batch process outputs" trang 413, nếu bạn vô tình triển khai (deploy) đoạn code có lỗi (buggy) ghi dữ liệu xấu vào database, thì việc khôi phục sẽ khó hơn nhiều nếu đoạn code đó có khả năng ghi đè (overwrite) dữ liệu một cách phá hủy. Với một append-only log gồm các immutable event, việc chẩn đoán xem chuyện gì đã xảy ra và khôi phục khỏi sự cố sẽ dễ dàng hơn nhiều.

Các immutable event còn nắm bắt được nhiều thông tin hơn là chỉ trạng thái hiện tại. Ví dụ, trên một website mua sắm, một khách hàng có thể thêm một món hàng vào giỏ rồi lại bỏ nó ra. Mặc dù event thứ hai triệt tiêu event thứ nhất xét từ góc độ thực hiện đơn hàng (order fulfillment), nhưng có thể vẫn hữu ích nếu biết được — cho mục đích phân tích (analytics) — rằng khách hàng đã cân nhắc một món hàng cụ thể nào đó nhưng rồi quyết định không mua. Có lẽ trong tương lai họ sẽ chọn mua nó, hoặc có lẽ họ đã tìm được một sản phẩm thay thế. Thông tin này được ghi lại trong một event log, nhưng sẽ bị mất trong một database vốn xóa các món hàng đi khi chúng bị bỏ ra khỏi giỏ [42].

### Deriving several views from the same event log (Dẫn xuất nhiều view khác nhau từ cùng một event log)

Hơn nữa, bằng cách tách mutable state ra khỏi immutable event log, bạn có thể dẫn xuất ra nhiều cách biểu diễn hướng-đọc (read-oriented) khác nhau từ cùng một log gồm các event. Cách này hoạt động giống hệt như việc có nhiều consumer của một stream (Figure 11-5): ví dụ, analytic database Druid nạp dữ liệu (ingest) trực tiếp từ Kafka theo cách tiếp cận này [55]; Pistachio là một distributed key-value store sử dụng Kafka làm commit log [56]; và các Kafka Connect sink có thể export dữ liệu từ Kafka ra nhiều database và index khác nhau [41]. Sẽ là hợp lý nếu nhiều hệ thống lưu trữ và lập chỉ mục (indexing) khác, chẳng hạn như các search server, cũng nhận đầu vào của chúng từ một distributed log theo cách tương tự (xem mục "Keeping Systems in Sync" trang 452).

Việc có một bước chuyển dịch (translation) tường minh từ một event log sang một database làm cho việc tiến hóa ứng dụng của bạn theo thời gian trở nên dễ dàng hơn: nếu bạn muốn giới thiệu một tính năng mới trình bày dữ liệu hiện có của bạn theo một cách mới nào đó, bạn có thể dùng event log để xây dựng một view được tối ưu cho việc đọc (read-optimized) riêng biệt cho tính năng mới, và chạy nó song song với các hệ thống hiện có mà không phải sửa đổi chúng. Việc chạy hệ thống cũ và mới song song với nhau thường dễ hơn là thực hiện một schema migration (di trú lược đồ) phức tạp trên một hệ thống hiện có. Một khi hệ thống cũ không còn cần thiết nữa, bạn chỉ cần tắt nó đi và thu hồi lại tài nguyên của nó [47, 57].

Việc lưu trữ dữ liệu thường khá đơn giản nếu bạn không phải bận tâm xem nó sẽ được truy vấn và truy cập như thế nào; nhiều sự phức tạp trong việc thiết kế schema, lập index, và storage engine là kết quả của việc muốn hỗ trợ một số mẫu truy vấn (query pattern) và truy cập nhất định (xem Chapter 3). Vì lý do này, bạn giành được rất nhiều sự linh hoạt bằng cách tách biệt hình thức mà dữ liệu được ghi vào ra khỏi hình thức mà nó được đọc ra, và bằng cách cho phép nhiều read view khác nhau. Ý tưởng này đôi khi được biết đến với tên gọi command query responsibility segregation (CQRS — phân tách trách nhiệm giữa lệnh và truy vấn) [42, 58, 59].

Cách tiếp cận truyền thống đối với việc thiết kế database và schema dựa trên một ngộ nhận sai lầm rằng dữ liệu phải được ghi vào theo đúng cái hình thức mà nó sẽ được truy vấn. Các cuộc tranh luận về chuẩn hóa (normalization) và phi chuẩn hóa (denormalization) (xem mục "Many-to-One and Many-to-Many Relationships" trang 33) trở nên phần lớn không còn liên quan nữa nếu bạn có thể chuyển dịch dữ liệu từ một event log được tối ưu cho việc ghi (write-optimized) sang application state được tối ưu cho việc đọc: việc phi chuẩn hóa dữ liệu trong các read-optimized view là hoàn toàn hợp lý, vì quá trình chuyển dịch cung cấp cho bạn một cơ chế để giữ cho nó nhất quán (consistent) với event log.

Ở mục "Describing Load" trang 11 chúng ta đã bàn về home timeline của Twitter, một bản cache gồm các tweet được viết gần đây bởi những người mà một user cụ thể đang theo dõi (giống như một hộp thư). Đây là một ví dụ khác về trạng thái được tối ưu cho việc đọc: home timeline được phi chuẩn hóa cao độ, vì các tweet của bạn bị nhân bản (duplicate) trong tất cả các timeline của những người đang theo dõi bạn. Tuy nhiên, dịch vụ fan-out (tỏa ra) giữ cho cái trạng thái bị nhân bản này được đồng bộ với các tweet mới và các mối quan hệ theo dõi (following) mới, nhờ đó việc nhân bản vẫn nằm trong tầm kiểm soát.

### Concurrency control (Kiểm soát tương tranh)

Nhược điểm lớn nhất của event sourcing và change data capture là các consumer của event log thường bất đồng bộ (asynchronous), nên có khả năng một user thực hiện một thao tác ghi vào log, rồi đọc từ một view được-dẫn-xuất-từ-log và phát hiện ra rằng thao tác ghi của họ vẫn chưa được phản ánh trong cái read view đó. Chúng ta đã bàn về vấn đề này cùng các giải pháp tiềm năng trước đây ở mục "Reading Your Own Writes" trang 162.

Một giải pháp sẽ là thực hiện việc cập nhật read view một cách đồng bộ (synchronously) với việc append event vào log. Điều này đòi hỏi một transaction để gộp các thao tác ghi lại thành một đơn vị nguyên tử (atomic), nên hoặc là bạn cần giữ event log và read view trong cùng một hệ thống lưu trữ, hoặc là bạn cần một distributed transaction (giao dịch phân tán) trải dài qua các hệ thống khác nhau. Một cách khác, bạn có thể dùng cách tiếp cận đã bàn ở mục "Implementing linearizable storage using total order broadcast" trang 350.

Mặt khác, việc dẫn xuất trạng thái hiện tại ra từ một event log cũng đơn giản hóa một số khía cạnh của concurrency control. Phần lớn nhu cầu cần đến multi-object transaction (giao dịch trên nhiều đối tượng) (xem mục "Single-Object and Multi-Object Operations" trang 228) bắt nguồn từ việc một thao tác của một user đơn lẻ đòi hỏi dữ liệu phải được thay đổi ở nhiều nơi khác nhau. Với event sourcing, bạn có thể thiết kế một event sao cho nó là một mô tả khép kín, tự-chứa (self-contained) về một thao tác của user. Thao tác của user khi đó chỉ đòi hỏi một thao tác ghi đơn lẻ ở một nơi — cụ thể là append các event vào log — điều này thì dễ làm cho nguyên tử.

Nếu event log và application state được phân vùng (partition) theo cùng một cách (ví dụ, việc xử lý một event cho một khách hàng ở partition 3 chỉ đòi hỏi cập nhật partition 3 của application state), thì một log consumer đơn-luồng (single-threaded) đơn giản sẽ không cần đến concurrency control nào cho việc ghi — về mặt cấu trúc, nó chỉ xử lý một event tại một thời điểm (xem thêm mục "Actual Serial Execution" trang 252). Cái log loại bỏ tính phi-định-tất (nondeterminism) của tương tranh bằng cách định nghĩa một thứ tự tuần tự (serial order) của các event trong một partition [24]. Nếu một event chạm tới nhiều state partition, thì cần thêm một chút công sức, điều mà chúng ta sẽ bàn ở Chapter 12.

### Limitations of immutability (Những giới hạn của tính bất biến)

Nhiều hệ thống không dùng mô hình event-sourced vẫn dựa vào tính bất biến: nhiều database sử dụng nội bộ các cấu trúc dữ liệu immutable hoặc dữ liệu đa-phiên-bản (multi-version) để hỗ trợ các snapshot tại-một-thời-điểm (point-in-time) (xem mục "Indexes and snapshot isolation" trang 241). Các version control system (hệ thống kiểm soát phiên bản) như Git, Mercurial, và Fossil cũng dựa vào dữ liệu immutable để bảo toàn lịch sử phiên bản của các file.

Việc giữ một lịch sử immutable của tất cả các thay đổi mãi mãi khả thi đến mức nào? Câu trả lời phụ thuộc vào lượng biến động (churn) trong tập dữ liệu. Một số workload (khối lượng công việc) chủ yếu là thêm dữ liệu và hiếm khi cập nhật hay xóa; chúng dễ dàng làm cho bất biến. Các workload khác lại có tỷ lệ cập nhật và xóa cao trên một tập dữ liệu tương đối nhỏ; trong các trường hợp này, lịch sử immutable có thể phình to đến mức không thể chấp nhận được, sự phân mảnh (fragmentation) có thể trở thành một vấn đề, và hiệu năng của compaction cùng garbage collection (thu gom rác) trở nên cốt yếu đối với tính bền vững trong vận hành (operational robustness) [60, 61].

Bên cạnh các lý do về hiệu năng, cũng có thể có những tình huống mà bạn cần dữ liệu phải bị xóa vì lý do hành chính, bất chấp mọi tính bất biến. Ví dụ, các quy định về quyền riêng tư (privacy regulation) có thể yêu cầu xóa thông tin cá nhân của một user sau khi họ đóng tài khoản; luật bảo vệ dữ liệu (data protection legislation) có thể yêu cầu gỡ bỏ thông tin sai sót; hoặc một vụ rò rỉ vô tình thông tin nhạy cảm có thể cần phải được khoanh vùng kiểm soát. Trong những tình huống này, việc chỉ append thêm một event vào log để chỉ ra rằng dữ liệu trước đó nên được coi là đã bị xóa là không đủ — bạn thực sự muốn viết lại lịch sử và giả vờ như dữ liệu đó chưa từng được ghi ngay từ đầu. Ví dụ, Datomic gọi tính năng này là excision (cắt bỏ) [62], và version control system Fossil có một khái niệm tương tự gọi là shunning (ruồng bỏ, gạt ra) [63].

Việc xóa dữ liệu thực sự khó một cách đáng ngạc nhiên [64], vì các bản sao có thể tồn tại ở rất nhiều nơi: ví dụ, các storage engine, các filesystem, và các SSD thường ghi vào một vị trí mới thay vì ghi đè tại chỗ [52], và các bản backup thường cố tình được làm immutable để ngăn việc xóa hoặc làm hỏng dữ liệu một cách vô tình. Việc xóa thiên về vấn đề "làm cho việc lấy lại dữ liệu trở nên khó hơn" hơn là thực sự "làm cho việc lấy lại dữ liệu trở nên bất khả thi". Tuy vậy, đôi khi bạn vẫn phải cố thử, như chúng ta sẽ thấy ở mục "Legislation and self-regulation" trang 542.

---

**Chú thích (footnote):**

[24], [41], [42], [47], [49], [50], [51], [52], [53], [54], [55], [56], [57], [58], [59], [60], [61], [62], [63], [64] — các số trong ngoặc vuông là tham chiếu đến danh mục References ở cuối chương (nằm ngoài phạm vi mục này nên không dịch).


## Xử lý các Stream (Processing Streams)

Cho đến thời điểm này trong chương, chúng ta đã nói về việc các stream đến từ đâu (các event hoạt động của người dùng, các cảm biến, và các thao tác ghi vào database), và chúng ta đã nói về cách các stream được vận chuyển (qua direct messaging — nhắn tin trực tiếp, qua message broker, và trong các event log). Điều còn lại cần bàn là bạn có thể làm gì với một stream khi đã có nó trong tay — cụ thể là, bạn có thể xử lý nó (process it). Nhìn chung, có ba lựa chọn:

1. Bạn có thể lấy dữ liệu trong các event và ghi nó vào một database, cache, search index, hoặc một hệ thống lưu trữ tương tự, để từ đó nó có thể được truy vấn bởi các client khác. Như được minh họa trong Hình 11-5, đây là một cách tốt để giữ cho một database luôn đồng bộ (in sync) với những thay đổi đang diễn ra ở các phần khác của hệ thống — đặc biệt nếu stream consumer là client duy nhất ghi vào database đó. Việc ghi vào một hệ thống lưu trữ chính là phiên bản streaming của những gì chúng ta đã thảo luận trong mục "The Output of Batch Workflows" ở trang 411.
2. Bạn có thể đẩy các event đến người dùng theo một cách nào đó, ví dụ bằng cách gửi cảnh báo qua email (email alert) hoặc push notification (thông báo đẩy), hoặc bằng cách stream các event đến một real-time dashboard (bảng điều khiển thời gian thực) nơi chúng được trực quan hóa. Trong trường hợp này, con người là consumer cuối cùng của stream.
3. Bạn có thể xử lý một hoặc nhiều input stream để tạo ra một hoặc nhiều output stream. Các stream có thể đi qua một pipeline gồm nhiều giai đoạn xử lý (processing stage) như vậy trước khi cuối cùng chúng kết thúc ở một đầu ra nào đó (lựa chọn 1 hoặc 2).

Trong phần còn lại của chương này, chúng ta sẽ thảo luận về lựa chọn 3: xử lý các stream để tạo ra những stream khác, có tính chất phái sinh (derived stream). Một đoạn code xử lý các stream theo kiểu này được gọi là một operator hoặc một job. Nó có liên hệ mật thiết với các tiến trình Unix (Unix process) và các MapReduce job mà chúng ta đã thảo luận trong Chương 10, và mô thức luồng dữ liệu (dataflow) cũng tương tự: một stream processor (bộ xử lý luồng) tiêu thụ (consume) các input stream theo kiểu chỉ-đọc (read-only) và ghi đầu ra của nó vào một vị trí khác theo kiểu chỉ-thêm-vào (append-only).

Các mô thức cho việc phân hoạch (partitioning) và song song hóa (parallelization) trong các stream processor cũng rất giống với những gì có trong MapReduce và các dataflow engine mà chúng ta đã thấy trong Chương 10, nên chúng ta sẽ không lặp lại những chủ đề đó ở đây. Các thao tác mapping cơ bản như biến đổi (transforming) và lọc (filtering) các record cũng hoạt động theo cùng một cách.

Khác biệt cốt lõi duy nhất so với các batch job (công việc xử lý theo lô) là một stream thì không bao giờ kết thúc. Khác biệt này kéo theo nhiều hệ quả: như đã thảo luận ở đầu chương này, việc sắp xếp (sorting) không có ý nghĩa với một tập dữ liệu vô hạn (unbounded dataset), và do đó sort-merge join (xem "Reduce-Side Joins and Grouping" ở trang 403) không thể được sử dụng. Các cơ chế chịu lỗi (fault-tolerance) cũng phải thay đổi: với một batch job đã chạy được vài phút, một task bị lỗi đơn giản là có thể được khởi động lại từ đầu, nhưng với một stream job đã chạy được vài năm, việc khởi động lại từ đầu sau khi gặp sự cố (crash) có thể không phải là một lựa chọn khả thi.

> _**Giải thích:** Hãy hình dung sự khác biệt giữa "đọc xong một cuốn sách" và "nghe radio". Batch job giống đọc một cuốn sách: nó có trang đầu và trang cuối, nếu đọc dở mà bị gián đoạn thì cùng lắm là đọc lại từ trang đầu. Còn stream job giống một đài radio phát liên tục 24/7 suốt nhiều năm: không có "trang cuối", và nếu radio hỏng thì bạn không thể "tua lại từ buổi phát đầu tiên cách đây mấy năm" để nghe lại — điều đó là bất khả thi. Vì vậy stream processor cần cơ chế lưu lại trạng thái (state) định kỳ để có thể phục hồi từ điểm gần nhất, thay vì làm lại từ con số 0._

### Các ứng dụng của Stream Processing (Uses of Stream Processing)

Stream processing từ lâu đã được sử dụng cho các mục đích giám sát (monitoring), trong đó một tổ chức muốn được cảnh báo nếu có một số sự việc nhất định xảy ra. Ví dụ:

- Các hệ thống phát hiện gian lận (fraud detection) cần xác định xem mô thức sử dụng (usage pattern) của một thẻ tín dụng có thay đổi một cách bất ngờ hay không, và khóa thẻ lại nếu nó có khả năng đã bị đánh cắp.
- Các hệ thống giao dịch (trading) cần xem xét những thay đổi về giá trên một thị trường tài chính và thực hiện các giao dịch theo những quy tắc đã được chỉ định.
- Các hệ thống sản xuất (manufacturing) cần giám sát trạng thái của các máy móc trong một nhà máy, và nhanh chóng xác định vấn đề nếu có sự cố hỏng hóc.
- Các hệ thống quân sự và tình báo (military and intelligence) cần theo dõi các hoạt động của một kẻ tấn công tiềm tàng, và phát cảnh báo nếu có dấu hiệu của một cuộc tấn công.

Các loại ứng dụng này đòi hỏi việc so khớp mẫu (pattern matching) và tương quan (correlation) khá tinh vi. Tuy nhiên, theo thời gian cũng đã xuất hiện những cách dùng khác của stream processing. Trong mục này, chúng ta sẽ so sánh và đối chiếu ngắn gọn một số trong những ứng dụng đó.

#### Complex event processing (xử lý sự kiện phức hợp)

Complex event processing (CEP — xử lý sự kiện phức hợp) là một cách tiếp cận được phát triển vào những năm 1990 để phân tích các event stream, đặc biệt hướng đến loại ứng dụng đòi hỏi việc tìm kiếm các mẫu event (event pattern) nhất định [65, 66]. Tương tự như cách một biểu thức chính quy (regular expression) cho phép bạn tìm kiếm các mẫu ký tự nhất định trong một chuỗi, CEP cho phép bạn chỉ định các quy tắc để tìm kiếm các mẫu event nhất định trong một stream.

Các hệ thống CEP thường sử dụng một ngôn ngữ truy vấn khai báo (declarative query language) cấp cao như SQL, hoặc một giao diện đồ họa người dùng, để mô tả các mẫu event cần được phát hiện. Các truy vấn này được gửi tới một processing engine (bộ máy xử lý), nó tiêu thụ các input stream và bên trong nó duy trì một máy trạng thái (state machine) thực hiện việc so khớp cần thiết. Khi tìm thấy một kết quả khớp, engine phát ra một complex event (sự kiện phức hợp — do đó mới có cái tên này) với các chi tiết về mẫu event đã được phát hiện [67].

Trong các hệ thống này, mối quan hệ giữa truy vấn và dữ liệu bị đảo ngược so với các database thông thường. Thông thường, một database lưu trữ dữ liệu một cách bền vững (persistently) và xem các truy vấn là tạm thời (transient): khi một truy vấn đến, database tìm kiếm dữ liệu khớp với truy vấn, rồi quên đi truy vấn đó khi đã xử lý xong. Các CEP engine đảo ngược các vai trò này: các truy vấn được lưu trữ dài hạn, và các event từ các input stream liên tục chảy ngang qua chúng để tìm xem có truy vấn nào khớp với một mẫu event hay không [68].

> _**Giải thích:** Với database thông thường, dữ liệu "đứng yên" còn truy vấn "đến rồi đi" — giống như bạn vào thư viện, hỏi thủ thư một câu, nhận sách rồi đi, và thủ thư quên ngay câu hỏi của bạn. CEP đảo ngược: chính câu hỏi (truy vấn) mới là thứ "đứng yên" được dán sẵn lên tường, còn dòng sách mới (các event) liên tục trôi qua trước mặt — hễ cuốn nào khớp với câu hỏi dán trên tường thì hệ thống reo chuông báo. Đây chính là tư duy "lưu truy vấn, để dữ liệu chạy qua" thay vì "lưu dữ liệu, để truy vấn chạy qua"._

Các hiện thực (implementation) của CEP bao gồm Esper [69], IBM InfoSphere Streams [70], Apama, TIBCO StreamBase, và SQLstream. Các stream processor phân tán như Samza cũng đang dần có được hỗ trợ SQL cho các truy vấn khai báo trên các stream [71].

#### Stream analytics (phân tích trên luồng)

Một lĩnh vực khác mà stream processing được sử dụng là cho việc phân tích (analytics) trên các stream. Ranh giới giữa CEP và stream analytics khá mờ nhạt, nhưng như một quy tắc chung, analytics có xu hướng ít quan tâm đến việc tìm ra các chuỗi event cụ thể, mà hướng nhiều hơn đến các phép tổng hợp (aggregation) và các chỉ số thống kê (statistical metric) trên một số lượng lớn các event — ví dụ:

- Đo lường tần suất (rate) của một loại event nào đó (nó xảy ra thường xuyên đến mức nào trong mỗi khoảng thời gian)
- Tính giá trị trung bình trượt (rolling average) của một đại lượng trong một khoảng thời gian nào đó
- So sánh các thống kê hiện tại với các khoảng thời gian trước đó (ví dụ, để phát hiện xu hướng hoặc để cảnh báo về các chỉ số cao hoặc thấp một cách bất thường so với cùng thời điểm tuần trước)

Những thống kê như vậy thường được tính trên các khoảng thời gian cố định — ví dụ, bạn có thể muốn biết số lượng truy vấn trung bình mỗi giây tới một dịch vụ trong vòng 5 phút vừa qua, và thời gian phản hồi (response time) ở phân vị thứ 99 (99th percentile) của chúng trong khoảng thời gian đó. Việc lấy trung bình trong vài phút sẽ làm phẳng đi (smooth out) những dao động không đáng kể từ giây này sang giây khác, trong khi vẫn cung cấp cho bạn một bức tranh kịp thời về bất kỳ thay đổi nào trong mô thức lưu lượng (traffic pattern). Khoảng thời gian mà bạn thực hiện tổng hợp được gọi là một cửa sổ (window), và chúng ta sẽ tìm hiểu kỹ hơn về windowing (việc chia cửa sổ) trong mục "Reasoning About Time" ở trang 468.

Các hệ thống stream analytics đôi khi sử dụng các thuật toán xác suất (probabilistic algorithm), chẳng hạn như Bloom filter (mà chúng ta đã gặp trong mục "Performance optimizations" ở trang 79) cho việc kiểm tra thuộc tập (set membership), HyperLogLog [72] cho việc ước lượng lực lượng (cardinality estimation), và nhiều thuật toán ước lượng phân vị (percentile estimation) khác nhau (xem "Percentiles in Practice" ở trang 16). Các thuật toán xác suất tạo ra các kết quả gần đúng (approximate), nhưng có lợi thế là đòi hỏi ít bộ nhớ hơn đáng kể trong stream processor so với các thuật toán cho kết quả chính xác. Việc sử dụng các thuật toán xấp xỉ này đôi khi khiến người ta tin rằng các hệ thống stream processing luôn luôn mất mát (lossy) và không chính xác (inexact), nhưng điều đó là sai: không có gì cố hữu mang tính gần đúng trong bản thân stream processing cả, và các thuật toán xác suất chỉ đơn thuần là một sự tối ưu hóa [73].

Nhiều framework stream processing phân tán mã nguồn mở được thiết kế với mục đích analytics trong đầu: ví dụ, Apache Storm, Spark Streaming, Flink, Concord, Samza, và Kafka Streams [74]. Các dịch vụ được lưu trữ (hosted service) bao gồm Google Cloud Dataflow và Azure Stream Analytics.

#### Duy trì các materialized view (Maintaining materialized views)

Chúng ta đã thấy trong mục "Databases and Streams" ở trang 451 rằng một stream gồm các thay đổi đối với một database có thể được sử dụng để giữ cho các hệ thống dữ liệu phái sinh (derived data system), chẳng hạn như các cache, search index, và data warehouse, luôn được cập nhật theo một database nguồn. Chúng ta có thể xem những ví dụ này như các trường hợp cụ thể của việc duy trì các materialized view (khung nhìn cụ thể hóa — xem "Aggregation: Data Cubes and Materialized Views" ở trang 101): tạo ra một khung nhìn thay thế trên một tập dữ liệu nào đó để bạn có thể truy vấn nó một cách hiệu quả, và cập nhật khung nhìn đó mỗi khi dữ liệu nền tảng thay đổi [50].

Tương tự, trong event sourcing, trạng thái của ứng dụng (application state) được duy trì bằng cách áp dụng một log gồm các event; ở đây application state cũng là một dạng materialized view. Khác với các kịch bản stream analytics, ở đây thường không đủ nếu chỉ xét đến các event nằm trong một cửa sổ thời gian nào đó: việc xây dựng materialized view có khả năng đòi hỏi tất cả các event trong một khoảng thời gian tùy ý, ngoại trừ bất kỳ event lỗi thời (obsolete event) nào có thể bị loại bỏ bởi log compaction (sự nén log — xem "Log compaction" ở trang 456). Trên thực tế, bạn cần một cửa sổ kéo dài hết cỡ về tận thời điểm khởi thủy (beginning of time).

> _**Giải thích:** "Window kéo dài về tận thời điểm khởi thủy" nghe có vẻ trừu tượng, nhưng hãy hình dung số dư tài khoản ngân hàng của bạn. Số dư hiện tại (materialized view) không thể tính chỉ từ vài giao dịch của tuần này — về nguyên tắc nó là kết quả của TẤT CẢ các giao dịch kể từ ngày bạn mở tài khoản. Đó là lý do tại sao stream analytics (chỉ nhìn "5 phút gần nhất") không phù hợp, mà cần một cửa sổ ôm trọn toàn bộ lịch sử. Log compaction chỉ giúp dọn bớt những bản ghi đã bị ghi đè (ví dụ giữ lại giá trị mới nhất của mỗi key), chứ không cắt ngắn cửa sổ thời gian này._

Về nguyên tắc, bất kỳ stream processor nào cũng có thể được dùng cho việc duy trì materialized view, mặc dù nhu cầu phải lưu giữ các event mãi mãi đi ngược lại với các giả định của một số framework thiên về analytics vốn chủ yếu vận hành trên các cửa sổ có thời lượng giới hạn. Samza và Kafka Streams hỗ trợ kiểu sử dụng này, dựa trên sự hỗ trợ của Kafka cho log compaction [75].

#### Tìm kiếm trên các stream (Search on streams)

Bên cạnh CEP, vốn cho phép tìm kiếm các mẫu gồm nhiều event, đôi khi cũng có nhu cầu tìm kiếm các event riêng lẻ dựa trên các tiêu chí phức tạp, chẳng hạn như các truy vấn tìm kiếm toàn văn (full-text search).

Ví dụ, các dịch vụ giám sát truyền thông (media monitoring) đăng ký (subscribe) các nguồn cấp (feed) gồm các bài báo và các bản tin phát sóng từ các hãng truyền thông, rồi tìm kiếm bất kỳ tin tức nào nhắc đến các công ty, sản phẩm, hoặc chủ đề mà họ quan tâm. Việc này được thực hiện bằng cách hình thành sẵn một truy vấn tìm kiếm từ trước, rồi liên tục so khớp stream các mục tin tức với truy vấn này. Các tính năng tương tự tồn tại trên một số website: ví dụ, người dùng các website bất động sản có thể yêu cầu được thông báo khi một bất động sản mới khớp với tiêu chí tìm kiếm của họ xuất hiện trên thị trường. Tính năng percolator của Elasticsearch [76] là một lựa chọn để hiện thực kiểu tìm kiếm trên stream này.

Các bộ máy tìm kiếm (search engine) thông thường trước tiên lập chỉ mục (index) cho các tài liệu rồi sau đó chạy các truy vấn trên chỉ mục đó. Ngược lại, việc tìm kiếm trên một stream lật ngược cách xử lý này lại: các truy vấn được lưu trữ, và các tài liệu chạy ngang qua các truy vấn, giống như trong CEP. Trong trường hợp đơn giản nhất, bạn có thể kiểm tra mọi tài liệu với mọi truy vấn, mặc dù việc này có thể trở nên chậm chạp nếu bạn có một số lượng lớn các truy vấn. Để tối ưu hóa quá trình, có thể lập chỉ mục cho cả các truy vấn lẫn các tài liệu, và nhờ đó thu hẹp lại tập hợp các truy vấn có khả năng khớp [77].

#### Truyền tin nhắn và RPC (Message passing and RPC)

Trong mục "Message-Passing Dataflow" ở trang 136, chúng ta đã thảo luận về các hệ thống truyền tin nhắn (message-passing) như một giải pháp thay thế cho RPC — tức là, như một cơ chế để các dịch vụ giao tiếp với nhau, chẳng hạn như được dùng trong mô hình actor (actor model). Mặc dù các hệ thống này cũng dựa trên các message và event, chúng ta thường không xem chúng là các stream processor:

- Các framework actor chủ yếu là một cơ chế để quản lý sự đồng thời (concurrency) và việc thực thi phân tán của các module giao tiếp với nhau, trong khi stream processing chủ yếu là một kỹ thuật quản lý dữ liệu (data management technique).
- Giao tiếp giữa các actor thường mang tính nhất thời (ephemeral) và một-đối-một (one-to-one), trong khi các event log thì bền vững (durable) và có nhiều subscriber (multi-subscriber).
- Các actor có thể giao tiếp theo những cách tùy ý (bao gồm cả các mô thức request/response có chu trình — cyclic), nhưng các stream processor thường được thiết lập trong các pipeline phi chu trình (acyclic) nơi mọi stream đều là đầu ra của một job cụ thể nào đó, và được phái sinh từ một tập hợp xác định rõ các input stream.

Dẫu vậy, vẫn có một vùng giao thoa nào đó giữa các hệ thống kiểu RPC và stream processing. Ví dụ, Apache Storm có một tính năng gọi là distributed RPC (RPC phân tán), cho phép các truy vấn của người dùng được phân bổ ra (farmed out) tới một tập hợp các node vốn cũng đang xử lý các event stream; các truy vấn này sau đó được đan xen (interleaved) với các event từ các input stream, và các kết quả có thể được tổng hợp lại rồi gửi trở về cho người dùng [78]. (Xem thêm mục "Multi-partition data processing" ở trang 514.)

Cũng có thể xử lý các stream bằng cách sử dụng các framework actor. Tuy nhiên, nhiều framework như vậy không đảm bảo việc phân phối tin nhắn (message delivery) trong trường hợp gặp sự cố (crash), nên việc xử lý sẽ không có khả năng chịu lỗi (fault-tolerant) trừ khi bạn tự hiện thực thêm logic thử lại (retry logic).


## Reasoning About Time (Lập luận về thời gian)

Các stream processor thường phải xử lý vấn đề thời gian, đặc biệt khi được dùng cho mục đích analytics (phân tích dữ liệu), vì những mục đích này thường dùng các time window (cửa sổ thời gian) như "giá trị trung bình trong năm phút vừa qua". Thoạt nhìn có vẻ ý nghĩa của "năm phút vừa qua" là rõ ràng và không mơ hồ, nhưng tiếc thay khái niệm này lại phức tạp một cách đáng ngạc nhiên.

Trong một batch process (tiến trình xử lý theo lô), các tác vụ xử lý nhanh chóng nghiền nát một tập hợp lớn các sự kiện lịch sử. Nếu cần phải phân tách theo thời gian, batch process phải nhìn vào timestamp (dấu thời gian) được nhúng trong mỗi sự kiện. Chẳng có ích gì khi nhìn vào đồng hồ hệ thống của máy đang chạy batch process, vì thời điểm tiến trình được chạy chẳng liên quan gì đến thời điểm các sự kiện thực sự xảy ra.

Một batch process có thể đọc lượng sự kiện lịch sử trị giá cả một năm chỉ trong vài phút; trong hầu hết trường hợp, dòng thời gian mà ta quan tâm là cả năm lịch sử đó, chứ không phải vài phút xử lý. Hơn nữa, việc dùng các timestamp trong sự kiện cho phép quá trình xử lý mang tính deterministic (tất định): chạy lại cùng một tiến trình trên cùng một đầu vào sẽ cho ra cùng một kết quả (xem "Fault tolerance" ở trang 422).

Mặt khác, nhiều framework stream processing dùng đồng hồ hệ thống cục bộ trên máy xử lý (gọi là processing time — thời gian xử lý) để xác định windowing (việc chia cửa sổ) [79]. Cách tiếp cận này có ưu điểm là đơn giản, và nó hợp lý nếu độ trễ giữa lúc tạo ra sự kiện và lúc xử lý sự kiện ngắn đến mức không đáng kể. Tuy nhiên, nó sụp đổ nếu có bất kỳ độ trễ xử lý (processing lag) đáng kể nào — tức là nếu việc xử lý có thể xảy ra trễ hơn rõ rệt so với thời điểm sự kiện thực sự xảy ra.

### Event time so với processing time (Thời gian sự kiện so với thời gian xử lý)

Có nhiều lý do khiến việc xử lý có thể bị trễ: xếp hàng (queueing), lỗi mạng (xem "Unreliable Networks" ở trang 277), một vấn đề về hiệu năng dẫn đến tranh chấp tài nguyên (contention) trong message broker hoặc processor, một lần khởi động lại của stream consumer, hoặc việc xử lý lại (reprocessing) các sự kiện trong quá khứ (xem "Replaying old messages" ở trang 451) khi đang phục hồi sau một lỗi hoặc sau khi sửa một bug trong code.

Hơn nữa, độ trễ của các message cũng có thể dẫn đến thứ tự message không thể đoán trước. Ví dụ, giả sử một người dùng đầu tiên gửi một web request (được xử lý bởi web server A), rồi sau đó gửi một request thứ hai (được xử lý bởi server B). A và B phát ra các sự kiện mô tả những request mà chúng đã xử lý, nhưng sự kiện của B lại đến message broker trước sự kiện của A. Bây giờ các stream processor sẽ thấy sự kiện B trước rồi mới đến sự kiện A, mặc dù trên thực tế chúng xảy ra theo thứ tự ngược lại.

Nếu một phép so sánh tương tự (analogy) giúp ích, hãy xét loạt phim Star Wars: Tập IV được phát hành năm 1977, Tập V năm 1980, và Tập VI năm 1983, tiếp theo là các Tập I, II, và III lần lượt vào các năm 1999, 2002, và 2005, và Tập VII năm 2015 [80].ii Nếu bạn xem các bộ phim theo thứ tự chúng được ra mắt, thì thứ tự bạn "xử lý" các bộ phim sẽ không nhất quán với thứ tự của cốt truyện. (Số tập phim giống như timestamp của sự kiện, còn ngày bạn xem bộ phim chính là processing time.) Là con người, chúng ta có thể xoay xở được với những sự gián đoạn (discontinuity) như vậy, nhưng các thuật toán stream processing cần được viết một cách cụ thể để thích ứng với những vấn đề về thời gian và thứ tự như thế.

> _**Giải thích:** Hãy hình dung bạn có một camera đếm số người ra vào cửa hàng mỗi phút. Camera ghi lại "lúc 10:37 có người A đi qua". Đây là event time — thời điểm sự việc thực sự diễn ra. Nhưng nếu đường truyền mạng tắc nghẽn, thông tin đó mãi đến 10:45 mới về tới máy chủ xử lý — đó là processing time. Nếu bạn đếm theo processing time, bạn sẽ tưởng nhầm là lúc 10:45 đột nhiên có cả đống người ùa vào, trong khi thực ra họ đã vào rải rác từ 10:37. Lấy event time làm chuẩn mới phản ánh đúng thực tế._

Nhầm lẫn giữa event time và processing time dẫn đến dữ liệu sai. Ví dụ, giả sử bạn có một stream processor đo tốc độ request (đếm số request mỗi giây). Nếu bạn triển khai lại (redeploy) stream processor, nó có thể bị tắt trong một phút và xử lý lượng sự kiện tồn đọng (backlog) khi nó khởi động trở lại. Nếu bạn đo tốc độ dựa trên processing time, sẽ trông như thể có một đợt tăng vọt (spike) bất thường, đột ngột về số request trong lúc đang xử lý backlog, trong khi thực ra tốc độ request thật sự vẫn ổn định (Hình 11-7).

ii. Cảm ơn Kostas Kloudas từ cộng đồng Flink đã nghĩ ra phép so sánh tương tự này.

_(Hình 11-7: Việc chia cửa sổ theo processing time tạo ra các artifact — hiện tượng sai lệch — do sự biến thiên của tốc độ xử lý.)_

### Biết khi nào bạn đã sẵn sàng (Knowing when you're ready)

Một vấn đề hóc búa khi định nghĩa các window theo event time là bạn không bao giờ có thể chắc chắn khi nào mình đã nhận được tất cả các sự kiện cho một window cụ thể, hay liệu vẫn còn một số sự kiện sắp đến.

Ví dụ, giả sử bạn đang nhóm các sự kiện vào các window dài một phút để có thể đếm số request mỗi phút. Bạn đã đếm được một số sự kiện có timestamp rơi vào phút thứ 37 của giờ, và thời gian đã trôi tiếp; bây giờ hầu hết các sự kiện đến đều rơi vào phút thứ 38 và thứ 39 của giờ. Khi nào thì bạn tuyên bố rằng mình đã hoàn tất window cho phút thứ 37, và xuất ra giá trị bộ đếm của nó?

Bạn có thể đặt một khoảng chờ (time out) và tuyên bố một window đã sẵn sàng sau khi không thấy bất kỳ sự kiện mới nào trong một lúc, nhưng vẫn có thể có chuyện một số sự kiện bị đệm lại (buffered) trên một máy nào đó ở đâu đó, bị trễ vì một sự cố gián đoạn mạng. Bạn cần có khả năng xử lý những sự kiện đến muộn (straggler — sự kiện rớt lại, đến trễ) như vậy khi chúng đến sau khi window đã được tuyên bố là hoàn tất. Nói rộng ra, bạn có hai lựa chọn [1]:

1. Bỏ qua các straggler event, vì trong điều kiện bình thường chúng có lẽ chỉ chiếm một phần trăm nhỏ trong tổng số sự kiện. Bạn có thể theo dõi số lượng sự kiện bị loại bỏ (dropped) như một chỉ số (metric), và cảnh báo nếu bạn bắt đầu loại bỏ một lượng dữ liệu đáng kể.
2. Công bố một bản hiệu chỉnh (correction), tức một giá trị đã cập nhật cho window có bao gồm cả các straggler. Bạn cũng có thể cần phải thu hồi (retract) kết quả đã xuất ra trước đó.

Trong một số trường hợp, có thể dùng một message đặc biệt để báo hiệu rằng "Từ giờ trở đi sẽ không còn message nào có timestamp sớm hơn t nữa", và message này có thể được các consumer dùng để kích hoạt (trigger) các window [81]. Tuy nhiên, nếu có nhiều producer trên các máy khác nhau đang tạo ra các sự kiện, mỗi producer với ngưỡng timestamp tối thiểu riêng của mình, thì các consumer cần phải theo dõi từng producer một cách riêng lẻ. Việc thêm và bớt producer trong trường hợp này sẽ khó khăn hơn.

### Rốt cuộc thì bạn đang dùng đồng hồ của ai? (Whose clock are you using, anyway?)

Việc gán timestamp cho các sự kiện còn khó hơn nữa khi các sự kiện có thể bị đệm lại tại nhiều điểm trong hệ thống. Ví dụ, hãy xét một ứng dụng di động (mobile app) báo cáo các sự kiện cho server để phục vụ usage metrics (các chỉ số về mức độ sử dụng). Ứng dụng có thể được dùng khi thiết bị đang offline, trong trường hợp đó nó sẽ đệm các sự kiện cục bộ trên thiết bị và gửi chúng lên server vào lần tiếp theo có kết nối internet (có thể là hàng giờ hoặc thậm chí hàng ngày sau đó). Đối với bất kỳ consumer nào của stream này, các sự kiện đó sẽ trông như những straggler đến cực kỳ muộn.

Trong bối cảnh này, timestamp trên các sự kiện đáng lẽ phải là thời điểm mà tương tác của người dùng diễn ra, theo đồng hồ cục bộ của thiết bị di động. Tuy nhiên, đồng hồ trên một thiết bị do người dùng kiểm soát thường không thể tin cậy được, vì nó có thể vô tình hoặc cố ý bị đặt sai giờ (xem "Clock Synchronization and Accuracy" ở trang 289). Thời điểm sự kiện được server nhận (theo đồng hồ của server) thì nhiều khả năng chính xác hơn, vì server nằm dưới sự kiểm soát của bạn, nhưng lại kém ý nghĩa hơn khi mô tả tương tác của người dùng.

Để điều chỉnh cho những đồng hồ thiết bị sai giờ, một cách tiếp cận là ghi lại (log) ba timestamp [82]:

- Thời điểm sự kiện xảy ra, theo đồng hồ thiết bị
- Thời điểm sự kiện được gửi đến server, theo đồng hồ thiết bị
- Thời điểm sự kiện được server nhận, theo đồng hồ server

Bằng cách lấy timestamp thứ ba trừ đi timestamp thứ hai, bạn có thể ước lượng độ lệch (offset) giữa đồng hồ thiết bị và đồng hồ server (giả định rằng độ trễ mạng là không đáng kể so với độ chính xác timestamp cần thiết). Sau đó bạn có thể áp dụng offset đó vào timestamp của sự kiện, và nhờ vậy ước lượng được thời điểm thực sự mà sự kiện đã xảy ra (giả định rằng offset của đồng hồ thiết bị không thay đổi trong khoảng từ lúc sự kiện xảy ra đến lúc nó được gửi lên server).

> _**Giải thích:** Hãy tưởng tượng điện thoại của một người chạy nhanh 10 phút so với giờ chuẩn. Ta không biết trực tiếp điều đó. Nhưng nếu ghi lại cả "lúc gửi theo đồng hồ điện thoại" lẫn "lúc nhận theo đồng hồ server", và giả sử mạng gần như tức thời, thì hiệu của hai con số này chính là độ lệch 10 phút đó. Biết được độ lệch, ta trừ đi 10 phút khỏi mọi mốc thời gian mà điện thoại tự ghi, để khôi phục lại thời điểm thật._

Vấn đề này không phải là độc nhất của stream processing — batch processing cũng gặp đúng những vấn đề tương tự về việc lập luận về thời gian. Chỉ là nó dễ nhận thấy hơn trong bối cảnh streaming, nơi chúng ta ý thức rõ hơn về sự trôi đi của thời gian.

### Các loại window (Types of windows)

Một khi bạn đã biết timestamp của một sự kiện nên được xác định như thế nào, bước tiếp theo là quyết định cách định nghĩa các window trên các khoảng thời gian. Window sau đó có thể được dùng cho các phép tổng hợp (aggregation), ví dụ để đếm sự kiện, hoặc để tính giá trị trung bình của các giá trị bên trong window. Có một số loại window thường được dùng [79, 83]:

**Tumbling window (cửa sổ lăn)**
Một tumbling window có độ dài cố định, và mỗi sự kiện thuộc về đúng một window. Ví dụ, nếu bạn có một tumbling window dài 1 phút, thì tất cả các sự kiện có timestamp nằm giữa 10:03:00 và 10:03:59 được nhóm vào một window, các sự kiện giữa 10:04:00 và 10:04:59 vào window kế tiếp, và cứ thế. Bạn có thể hiện thực một tumbling window 1 phút bằng cách lấy timestamp của mỗi sự kiện và làm tròn xuống đến phút gần nhất để xác định window mà nó thuộc về.

**Hopping window (cửa sổ nhảy)**
Một hopping window cũng có độ dài cố định, nhưng cho phép các window chồng lấn (overlap) lên nhau để tạo ra một sự làm mượt (smoothing) nào đó. Ví dụ, một window 5 phút với kích thước bước nhảy (hop size) là 1 phút sẽ chứa các sự kiện giữa 10:03:00 và 10:07:59, rồi window kế tiếp sẽ bao trùm các sự kiện giữa 10:04:00 và 10:08:59, và cứ thế. Bạn có thể hiện thực hopping window này bằng cách trước tiên tính các tumbling window 1 phút, rồi tổng hợp trên nhiều window liền kề nhau.

**Sliding window (cửa sổ trượt)**
Một sliding window chứa tất cả các sự kiện xảy ra cách nhau trong một khoảng nào đó. Ví dụ, một sliding window 5 phút sẽ bao trùm cả sự kiện lúc 10:03:39 và sự kiện lúc 10:08:12, vì chúng cách nhau chưa đến 5 phút (lưu ý rằng các tumbling window và hopping window 5 phút sẽ không xếp hai sự kiện này vào cùng một window, vì chúng dùng các ranh giới cố định). Một sliding window có thể được hiện thực bằng cách giữ một buffer các sự kiện được sắp xếp theo thời gian và loại bỏ các sự kiện cũ khi chúng hết hạn (expire) khỏi window.

**Session window (cửa sổ phiên)**
Khác với các loại window kia, một session window không có thời lượng cố định. Thay vào đó, nó được định nghĩa bằng cách nhóm lại tất cả các sự kiện của cùng một người dùng xảy ra gần nhau về mặt thời gian, và window kết thúc khi người dùng đã không hoạt động (inactive) trong một khoảng thời gian (ví dụ, nếu không có sự kiện nào trong 30 phút). Sessionization (việc phân chia thành phiên) là một yêu cầu phổ biến đối với analytics cho website (xem "GROUP BY" ở trang 406).


## Stream Joins (kết nối luồng)

Ở Chapter 10 chúng ta đã bàn về việc các batch job có thể join (kết nối) các dataset theo key như thế nào, và những phép join như vậy là một phần quan trọng của data pipeline (đường ống dữ liệu). Vì stream processing tổng quát hóa data pipeline thành việc xử lý tăng dần (incremental) trên các dataset không có giới hạn (unbounded), nên cũng có chính xác nhu cầu join trên các stream y như vậy.

Tuy nhiên, việc các event mới có thể xuất hiện bất cứ lúc nào trên một stream khiến cho việc join trên stream trở nên thách thức hơn so với trong các batch job. Để hiểu rõ tình huống hơn, hãy phân biệt ba loại join khác nhau: stream-stream join, stream-table join, và table-table join [84]. Trong các phần tiếp theo, chúng ta sẽ minh họa từng loại bằng ví dụ.

### Stream-stream join (window join — kết nối luồng-luồng / kết nối theo cửa sổ)

Giả sử bạn có một tính năng tìm kiếm trên website của mình, và bạn muốn phát hiện những xu hướng gần đây trong các URL được tìm kiếm. Mỗi lần có người gõ một search query (truy vấn tìm kiếm), bạn ghi log một event chứa truy vấn đó cùng các kết quả được trả về. Mỗi lần có người click vào một trong các kết quả tìm kiếm, bạn ghi log một event khác để ghi nhận cú click. Để tính được click-through rate (tỉ lệ nhấp chuột) cho mỗi URL trong kết quả tìm kiếm, bạn cần gộp lại các event của hành động tìm kiếm và hành động click, vốn được liên kết với nhau nhờ có cùng một session ID (mã định danh phiên). Những phân tích tương tự cũng cần thiết trong các hệ thống quảng cáo [85].

Cú click có thể sẽ không bao giờ đến nếu người dùng từ bỏ việc tìm kiếm, và ngay cả khi nó đến, khoảng thời gian giữa lúc tìm kiếm và lúc click có thể biến thiên rất lớn: trong nhiều trường hợp nó có thể chỉ là vài giây, nhưng cũng có thể kéo dài đến hàng ngày hoặc hàng tuần (nếu một người dùng chạy một truy vấn tìm kiếm, quên mất tab trình duyệt đó, rồi sau đó quay lại tab và click vào một kết quả mãi về sau). Do độ trễ mạng (network delay) biến thiên, event click thậm chí có thể đến trước event tìm kiếm. Bạn có thể chọn một window (cửa sổ) phù hợp cho phép join — ví dụ, bạn có thể quyết định join một cú click với một lần tìm kiếm nếu chúng xảy ra cách nhau tối đa một giờ.

Lưu ý rằng việc nhúng các chi tiết của lần tìm kiếm vào trong event click không tương đương với việc join các event: làm như vậy chỉ cho bạn biết về những trường hợp người dùng đã click vào một kết quả tìm kiếm, chứ không cho biết về những lần tìm kiếm mà người dùng không click vào bất kỳ kết quả nào. Để đo lường được chất lượng tìm kiếm, bạn cần các click-through rate chính xác, và muốn vậy bạn cần cả các search event lẫn các click event.

> _**Giải thích:** Hãy hình dung bạn muốn biết "trong 100 lần ai đó tìm một từ khóa rồi thấy kết quả X, có bao nhiêu lần họ thực sự bấm vào X?". Nếu bạn chỉ lưu thông tin tìm kiếm kèm theo bên trong sự kiện click, thì bạn chỉ đếm được tử số (số lần bấm), mà không có mẫu số (tổng số lần hiển thị). Để có tỉ lệ đầy đủ, bạn buộc phải ghép (join) cả hai luồng sự kiện lại với nhau dựa trên session ID._

Để hiện thực kiểu join này, một stream processor cần duy trì state (trạng thái): ví dụ, tất cả các event đã xảy ra trong vòng một giờ vừa qua, được lập chỉ mục theo session ID. Mỗi khi một search event hoặc click event xảy ra, nó được thêm vào index thích hợp, đồng thời stream processor cũng kiểm tra index còn lại để xem liệu một event khác với cùng session ID đã đến hay chưa. Nếu có một event khớp, bạn phát ra (emit) một event cho biết kết quả tìm kiếm nào đã được click. Nếu search event hết hạn (expire) mà bạn vẫn chưa thấy một click event khớp với nó, bạn phát ra một event cho biết những kết quả tìm kiếm nào đã không được click.

### Stream-table join (stream enrichment — kết nối luồng-bảng / làm giàu luồng)

Trong mục “Example: analysis of user activity events” ở trang 404 (Hình 10-2), chúng ta đã thấy một ví dụ về một batch job join hai dataset: một tập các user activity event (sự kiện hoạt động của người dùng) và một database chứa các user profile (hồ sơ người dùng). Một cách rất tự nhiên là coi các user activity event như một stream, và thực hiện cùng phép join đó một cách liên tục trong một stream processor: đầu vào là một stream các activity event chứa một user ID, và đầu ra là một stream các activity event trong đó user ID đã được bổ sung thêm thông tin profile về người dùng. Quá trình này đôi khi được gọi là enriching (làm giàu) các activity event bằng thông tin từ database.

Để thực hiện phép join này, stream process cần xem xét từng activity event một, tra cứu user ID của event đó trong database, và thêm thông tin profile vào activity event. Việc tra cứu database có thể được hiện thực bằng cách truy vấn một database từ xa; tuy nhiên, như đã bàn ở mục “Example: analysis of user activity events” trang 404, những truy vấn từ xa như vậy nhiều khả năng sẽ chậm và có nguy cơ làm quá tải database [75].

Một cách tiếp cận khác là nạp một bản sao của database vào trong stream processor để nó có thể được truy vấn cục bộ mà không cần một vòng đi-về qua mạng (network round-trip). Kỹ thuật này rất giống với hash join mà chúng ta đã bàn ở mục “Map-Side Joins” trang 408: bản sao cục bộ của database có thể là một in-memory hash table (bảng băm trong bộ nhớ) nếu nó đủ nhỏ, hoặc là một index trên đĩa cục bộ.

Điểm khác biệt so với các batch job là một batch job dùng một snapshot (ảnh chụp) tại một thời điểm của database làm đầu vào, trong khi một stream processor thì chạy liên tục lâu dài, và nội dung của database nhiều khả năng sẽ thay đổi theo thời gian, nên bản sao cục bộ của database trong stream processor cần được giữ cho luôn cập nhật. Vấn đề này có thể được giải quyết bằng change data capture (thu thập thay đổi dữ liệu): stream processor có thể subscribe (đăng ký nhận) một changelog (nhật ký thay đổi) của database user profile, song song với stream các activity event. Khi một profile được tạo hoặc bị chỉnh sửa, stream processor cập nhật bản sao cục bộ của nó. Như vậy, chúng ta thu được một phép join giữa hai stream: các activity event và các profile update.

Một stream-table join thực ra rất giống với một stream-stream join; khác biệt lớn nhất là đối với stream changelog của bảng (table changelog stream), phép join dùng một window kéo dài ngược về tận “buổi đầu của thời gian” (một window về mặt khái niệm là vô hạn), với các phiên bản record mới hơn ghi đè lên các phiên bản cũ hơn. Còn đối với đầu vào dạng stream, phép join có thể hoàn toàn không duy trì một window nào cả.

### Table-table join (materialized view maintenance — kết nối bảng-bảng / duy trì khung nhìn vật chất hóa)

Hãy xét ví dụ về Twitter timeline mà chúng ta đã bàn ở mục “Describing Load” trang 11. Chúng ta đã nói rằng khi một người dùng muốn xem home timeline (dòng thời gian trang chủ) của mình, sẽ quá tốn kém nếu phải duyệt qua tất cả những người mà người dùng đang follow (theo dõi), tìm các tweet gần đây của họ, rồi gộp chúng lại với nhau.

Thay vào đó, ta muốn có một timeline cache: một dạng “hộp thư đến” (inbox) riêng cho từng người dùng, nơi các tweet được ghi vào ngay khi chúng được gửi đi, để việc đọc timeline chỉ còn là một lần tra cứu duy nhất. Việc vật chất hóa (materializing) và duy trì cache này đòi hỏi việc xử lý event như sau:

• Khi người dùng u gửi một tweet mới, nó được thêm vào timeline của mọi người dùng đang follow u.

• Khi một người dùng xóa một tweet, nó được gỡ khỏi timeline của tất cả người dùng.

• Khi người dùng u1 bắt đầu follow người dùng u2, các tweet gần đây của u2 được thêm vào timeline của u1.

• Khi người dùng u1 unfollow (bỏ theo dõi) người dùng u2, các tweet của u2 được gỡ khỏi timeline của u1.

Để hiện thực việc duy trì cache này trong một stream processor, bạn cần các stream event cho tweet (gửi và xóa) và cho các quan hệ follow (theo dõi và bỏ theo dõi). Stream process cần duy trì một database chứa tập hợp những người follow (followers) của mỗi người dùng, để nó biết những timeline nào cần được cập nhật khi một tweet mới đến [86].

Một cách khác để nhìn nhận stream process này là nó duy trì một materialized view (khung nhìn vật chất hóa) cho một truy vấn join hai bảng (tweets và follows), đại loại như sau:

```sql
SELECT follows.follower_id AS timeline_id,
    array_agg(tweets.* ORDER BY tweets.timestamp DESC)
FROM tweets
JOIN follows ON follows.followee_id = tweets.sender_id
GROUP BY follows.follower_id
```

Phép join giữa các stream tương ứng trực tiếp với phép join giữa các bảng trong truy vấn đó. Các timeline thực chất là một cache của kết quả truy vấn này, được cập nhật mỗi khi các bảng nền tảng thay đổi.[^iii]

### Tính phụ thuộc thời gian của các phép join (Time-dependence of joins)

Ba loại join được mô tả ở đây (stream-stream, stream-table, và table-table) có rất nhiều điểm chung: tất cả đều yêu cầu stream processor duy trì một phần state nào đó (các search event và click event, các user profile, hoặc danh sách follower) dựa trên một đầu vào join, và truy vấn cái state đó khi có message đến từ đầu vào join còn lại.

Thứ tự của các event làm thay đổi state là quan trọng (việc bạn follow trước rồi unfollow sau, hay theo chiều ngược lại, sẽ tạo ra khác biệt). Trong một partitioned log (nhật ký được phân mảnh), thứ tự của các event bên trong một partition đơn lẻ được bảo toàn, nhưng thường không có bảo đảm nào về thứ tự giữa các stream hoặc partition khác nhau.

Điều này làm nảy sinh một câu hỏi: nếu các event trên những stream khác nhau xảy ra vào khoảng cùng một thời điểm, thì chúng được xử lý theo thứ tự nào? Trong ví dụ stream-table join, nếu một người dùng cập nhật profile của họ, thì những activity event nào sẽ được join với profile cũ (được xử lý trước lúc cập nhật profile), và những event nào sẽ được join với profile mới (được xử lý sau lúc cập nhật profile)? Nói cách khác: nếu state thay đổi theo thời gian, và bạn join với một state nào đó, thì bạn dùng thời điểm nào cho phép join [45]?

> _**Giải thích:** Hãy tưởng tượng hai luồng dữ liệu đi tới như hai dòng người xếp hàng ở hai quầy khác nhau, và bạn phải ghép từng người ở quầy này với thông tin tra ở quầy kia. Nếu thông tin tra cứu (state) thay đổi giữa chừng — ví dụ người dùng vừa đổi địa chỉ — thì một sự kiện đến "đúng lúc giao thời" có thể bị ghép với dữ liệu cũ hoặc dữ liệu mới tùy vào cái nào được xử lý trước. Vì hai luồng không có đồng hồ chung đảm bảo thứ tự, kết quả ghép có thể khác nhau giữa các lần chạy._

Sự phụ thuộc thời gian như vậy có thể xuất hiện ở nhiều nơi. Ví dụ, nếu bạn bán hàng, bạn cần áp đúng thuế suất (tax rate) cho các hóa đơn, mà thuế suất này lại phụ thuộc vào quốc gia hoặc tiểu bang, loại sản phẩm, và ngày bán hàng (vì thuế suất thay đổi theo thời gian). Khi join các giao dịch bán hàng với một bảng thuế suất, có lẽ bạn muốn join với thuế suất tại thời điểm bán hàng, mà thuế suất đó có thể khác với thuế suất hiện tại nếu bạn đang xử lý lại (reprocessing) dữ liệu lịch sử.

Nếu thứ tự của các event giữa các stream là không xác định, thì phép join trở nên không tất định (nondeterministic) [87], nghĩa là bạn không thể chạy lại cùng một job trên cùng một đầu vào và nhất thiết thu được cùng một kết quả: các event trên các stream đầu vào có thể bị xen kẽ (interleaved) theo một cách khác khi bạn chạy lại job đó.

Trong các data warehouse (kho dữ liệu), vấn đề này được gọi là slowly changing dimension (SCD — chiều thay đổi chậm), và nó thường được xử lý bằng cách dùng một mã định danh (unique identifier) duy nhất cho một phiên bản cụ thể của record được join: ví dụ, mỗi lần thuế suất thay đổi, nó được gán một mã định danh mới, và hóa đơn sẽ bao gồm mã định danh của thuế suất tại thời điểm bán hàng [88, 89]. Thay đổi này làm cho phép join trở nên tất định (deterministic), nhưng kéo theo hệ quả là không thể thực hiện log compaction (nén log) được, vì tất cả các phiên bản của record trong bảng đều cần được giữ lại.

[^iii]: Nếu bạn xem một stream như là đạo hàm (derivative) của một table, như trong Hình 11-6, và xem một phép join như một tích của hai table u·v, thì có một điều thú vị xảy ra: stream các thay đổi đối với join đã được vật chất hóa sẽ tuân theo quy tắc đạo hàm của tích (product rule) (u·v)′ = u′v + uv′. Diễn đạt bằng lời: bất kỳ thay đổi nào của tweets đều được join với danh sách followers hiện tại, và bất kỳ thay đổi nào của followers đều được join với các tweets hiện tại [49, 50].


## Fault Tolerance (Khả năng chịu lỗi)

Trong phần cuối cùng của chương này, hãy cùng xem xét cách các stream processor (bộ xử lý luồng) có thể chịu được lỗi (tolerate faults). Ở Chương 10, chúng ta đã thấy rằng các batch processing framework (khung xử lý theo lô) có thể chịu lỗi khá dễ dàng: nếu một task trong một MapReduce job bị thất bại, ta chỉ cần khởi động lại nó trên một máy khác, và phần output của task bị thất bại sẽ bị loại bỏ. Việc retry (thử lại) một cách trong suốt này khả thi là vì các input file là immutable (bất biến), mỗi task ghi output của nó ra một file riêng biệt trên HDFS, và output chỉ được hiển thị khi một task hoàn thành thành công.

Cụ thể hơn, cách tiếp cận theo kiểu batch để chịu lỗi đảm bảo rằng output của batch job giống hệt như khi không có gì sai sót xảy ra, ngay cả khi trên thực tế có một số task đã thất bại. Mọi thứ trông như thể mỗi input record (bản ghi đầu vào) được xử lý đúng một lần — không có record nào bị bỏ sót, và cũng không có record nào bị xử lý hai lần. Mặc dù việc khởi động lại task đồng nghĩa với việc các record trên thực tế có thể bị xử lý nhiều lần, nhưng hiệu ứng thấy được trong output thì như thể chúng chỉ được xử lý đúng một lần mà thôi. Nguyên tắc này được gọi là exactly-once semantics (ngữ nghĩa xử lý chính xác một lần), mặc dù *effectively-once* (hiệu quả như một lần) sẽ là một thuật ngữ mang tính mô tả chính xác hơn [90].

> _**Giải thích:** Hãy hình dung bạn đang nướng nhiều mẻ bánh và một mẻ bị cháy. Bạn vứt mẻ cháy đi và nướng lại từ đầu. Người ăn cuối cùng chỉ thấy những chiếc bánh ngon — họ không hề biết là có một mẻ đã từng bị nướng lại. Đó chính là ý của "exactly-once": về mặt vật lý có thể đã có việc xử lý lại (nướng lại), nhưng kết quả nhìn thấy được thì cứ như thể mọi thứ chỉ chạy đúng một lần. Vì vậy tác giả cho rằng gọi là "effectively-once" (kết quả hiệu quả như chỉ một lần) thì chính xác hơn._

Cùng một vấn đề về fault tolerance cũng nảy sinh trong stream processing, nhưng nó khó xử lý hơn: chờ cho đến khi một task hoàn thành xong rồi mới hiển thị output của nó không phải là một lựa chọn khả thi, bởi vì một stream là vô hạn nên bạn không bao giờ có thể xử lý xong nó cả.

### Microbatching và checkpointing

Một giải pháp là chia stream thành các khối nhỏ, và xử lý mỗi khối như một tiến trình batch thu nhỏ. Cách tiếp cận này được gọi là microbatching (xử lý theo các lô nhỏ), và nó được dùng trong Spark Streaming [91]. Kích thước lô thường vào khoảng một giây, đây là kết quả của một sự đánh đổi (compromise) về hiệu năng: các lô nhỏ hơn sẽ phải gánh nhiều chi phí scheduling (lập lịch) và coordination (phối hợp) hơn, trong khi các lô lớn hơn lại đồng nghĩa với một độ trễ dài hơn trước khi kết quả của stream processor trở nên hiển thị được.

Microbatching cũng ngầm cung cấp một tumbling window (cửa sổ không chồng lấn, lăn liên tiếp) có kích thước bằng đúng kích thước lô (được phân cửa sổ theo thời gian xử lý — processing time, chứ không theo event timestamp); bất kỳ job nào cần các cửa sổ lớn hơn đều phải chuyển trạng thái một cách tường minh từ microbatch này sang microbatch kế tiếp.

Một cách tiếp cận biến thể, được dùng trong Apache Flink, là định kỳ tạo ra các rolling checkpoint (điểm kiểm tra cuốn chiếu) của trạng thái và ghi chúng vào durable storage (lưu trữ bền vững) [92, 93]. Nếu một stream operator (toán tử luồng) bị crash, nó có thể khởi động lại từ checkpoint gần nhất của mình và loại bỏ bất kỳ output nào được tạo ra trong khoảng giữa checkpoint cuối cùng và lần crash đó. Các checkpoint được kích hoạt bởi các barrier (rào chắn) trong message stream, tương tự như các ranh giới giữa các microbatch, nhưng không bắt buộc phải có một kích thước cửa sổ cụ thể nào cả.

> _**Giải thích:** Hãy tưởng tượng bạn đang chơi một trò chơi điện tử dài và thỉnh thoảng game tự "lưu" (save point). Nếu nhân vật của bạn chết, bạn không phải chơi lại từ đầu mà chỉ quay lại điểm lưu gần nhất rồi chơi tiếp. Checkpointing của Flink cũng vậy: định kỳ chụp lại trạng thái và lưu xuống, khi gặp sự cố thì quay về điểm lưu gần nhất, và mọi thứ làm được sau điểm lưu đó (output sinh ra giữa checkpoint cuối và lúc crash) bị bỏ đi để làm lại._

Trong phạm vi giới hạn của stream processing framework, các cách tiếp cận microbatching và checkpointing đều cung cấp cùng một exactly-once semantics giống như batch processing. Tuy nhiên, ngay khi output rời khỏi stream processor (ví dụ như khi ghi vào một database, gửi message tới một external message broker, hoặc gửi email), thì framework không còn khả năng loại bỏ output của một lô bị thất bại nữa. Trong trường hợp này, việc khởi động lại một task bị thất bại sẽ khiến cho external side effect (tác dụng phụ ra bên ngoài) xảy ra hai lần, và chỉ riêng microbatching hay checkpointing thôi thì không đủ để ngăn chặn vấn đề này.

### Bàn lại về atomic commit (atomic commit revisited)

Để tạo ra vẻ ngoài của việc xử lý exactly-once trong điều kiện có lỗi xảy ra, chúng ta cần đảm bảo rằng tất cả các output và side effect của việc xử lý một event chỉ có hiệu lực khi và chỉ khi việc xử lý thành công. Những hiệu ứng đó bao gồm: bất kỳ message nào được gửi tới các downstream operator (toán tử ở hạ nguồn) hoặc tới các hệ thống nhắn tin bên ngoài (kể cả email hay push notification), bất kỳ thao tác ghi vào database nào, bất kỳ thay đổi nào đối với operator state (trạng thái của toán tử), và bất kỳ acknowledgment (xác nhận) nào đối với input message (bao gồm cả việc dịch consumer offset tiến lên phía trước trong một log-based message broker).

Những thứ đó hoặc là phải xảy ra một cách atomic (nguyên tử) tất cả cùng nhau, hoặc là không có cái nào được phép xảy ra, chứ chúng không được rơi vào trạng thái lệch pha (out of sync) với nhau. Nếu cách tiếp cận này nghe có vẻ quen thuộc, thì đó là vì chúng ta đã thảo luận về nó trong mục "Exactly-once message processing" ở trang 360, trong bối cảnh của distributed transactions (giao dịch phân tán) và two-phase commit (commit hai pha).

Ở Chương 9, chúng ta đã thảo luận về các vấn đề trong những cách hiện thực truyền thống của distributed transactions, chẳng hạn như XA. Tuy nhiên, trong những môi trường bị giới hạn nhiều hơn, ta hoàn toàn có thể hiện thực một cơ chế atomic commit như vậy một cách hiệu quả. Cách tiếp cận này được dùng trong Google Cloud Dataflow [81, 92] và VoltDB [94], và đã có các kế hoạch nhằm bổ sung những tính năng tương tự vào Apache Kafka [95, 96]. Không giống như XA, những cách hiện thực này không cố gắng cung cấp transaction xuyên suốt nhiều công nghệ không đồng nhất (heterogeneous), mà thay vào đó giữ chúng ở bên trong (internal) bằng cách quản lý cả các thay đổi trạng thái lẫn việc nhắn tin ngay bên trong stream processing framework. Chi phí (overhead) của transaction protocol có thể được phân bổ dần (amortized) bằng cách xử lý nhiều input message trong cùng một transaction duy nhất.

### Idempotence (tính lũy đẳng)

Mục tiêu của chúng ta là loại bỏ phần output dở dang của bất kỳ task nào bị thất bại, để chúng có thể được retry một cách an toàn mà không bị có hiệu lực hai lần. Distributed transactions là một cách để đạt được mục tiêu đó, nhưng một cách khác là dựa vào idempotence [97].

Một thao tác idempotent (lũy đẳng) là thao tác mà bạn có thể thực hiện nhiều lần, và nó mang lại cùng một hiệu ứng giống như khi bạn chỉ thực hiện nó đúng một lần. Ví dụ, việc gán một key trong một key-value store thành một giá trị cố định nào đó là idempotent (việc ghi giá trị đó thêm lần nữa chỉ đơn giản là ghi đè giá trị bằng một giá trị y hệt), trong khi việc tăng (increment) một bộ đếm (counter) thì không phải là idempotent (thực hiện thao tác tăng thêm một lần nữa nghĩa là giá trị bị tăng lên hai lần).

> _**Giải thích:** "Idempotent" nghĩa là làm đi làm lại bao nhiêu lần cũng cho cùng kết quả như làm một lần. Ví dụ đời thực: bấm nút bấm thang máy đã sáng đèn thêm vài lần nữa cũng không thay đổi gì (idempotent). Còn việc bỏ thêm một viên kẹo vào hộp mỗi lần bấm thì không idempotent — bấm hai lần thì có hai viên kẹo. Tính chất này rất hữu ích khi retry: nếu thao tác là idempotent, bạn cứ chạy lại mà không sợ làm hỏng kết quả._

Ngay cả khi một thao tác vốn dĩ không phải là idempotent, ta vẫn thường có thể biến nó thành idempotent với một chút metadata bổ sung. Ví dụ, khi consume (tiêu thụ) các message từ Kafka, mỗi message đều có một offset bền vững (persistent) và tăng đơn điệu (monotonically increasing). Khi ghi một giá trị vào một database bên ngoài, bạn có thể đính kèm vào cùng với giá trị đó cái offset của message đã kích hoạt lần ghi cuối cùng. Nhờ vậy, bạn có thể biết được liệu một bản cập nhật đã được áp dụng hay chưa, và tránh thực hiện lại cùng một bản cập nhật đó.

Việc xử lý trạng thái trong Trident của Storm dựa trên một ý tưởng tương tự [78]. Việc dựa vào idempotence ngầm kéo theo một vài giả định: việc khởi động lại một task bị thất bại phải replay (phát lại) đúng những message đó theo đúng thứ tự đó (một log-based message broker thì làm được điều này), việc xử lý phải mang tính deterministic (tất định), và không có node nào khác được phép cập nhật đồng thời (concurrently) cùng một giá trị đó [98, 99].

Khi thực hiện failover (chuyển đổi dự phòng) từ một processing node này sang một processing node khác, có thể cần đến fencing (xem mục "The leader and the lock" ở trang 301) để ngăn chặn sự can thiệp từ một node được cho là đã chết nhưng thực ra vẫn còn sống. Bất chấp tất cả những điều cần lưu ý đó, các thao tác idempotent có thể là một cách hiệu quả để đạt được exactly-once semantics với chỉ một chút overhead nhỏ.

### Xây dựng lại trạng thái sau một lần thất bại (rebuilding state after a failure)

Bất kỳ stream process nào đòi hỏi có trạng thái — ví dụ như bất kỳ windowed aggregation (phép tổng hợp theo cửa sổ) nào (chẳng hạn như counter, trung bình, và histogram) cùng bất kỳ table và index nào được dùng cho join — đều phải đảm bảo rằng trạng thái này có thể được khôi phục sau một lần thất bại.

Một lựa chọn là giữ trạng thái trong một datastore từ xa và replicate (sao chép) nó, mặc dù việc phải truy vấn một database từ xa cho từng message riêng lẻ có thể chậm, như đã thảo luận trong mục "Stream-table join (stream enrichment)" ở trang 473. Một phương án thay thế là giữ trạng thái cục bộ (local) ngay tại stream processor, và replicate nó theo định kỳ. Khi đó, lúc stream processor đang khôi phục sau một lần thất bại, task mới có thể đọc trạng thái đã được replicate và tiếp tục xử lý mà không bị mất dữ liệu.

Ví dụ, Flink định kỳ chụp lại các snapshot của operator state và ghi chúng vào durable storage chẳng hạn như HDFS [92, 93]; Samza và Kafka Streams replicate các thay đổi trạng thái bằng cách gửi chúng tới một Kafka topic chuyên dụng với log compaction (nén log), tương tự như change data capture [84, 100]. VoltDB replicate trạng thái bằng cách xử lý dư thừa (redundantly) mỗi input message trên nhiều node (xem mục "Actual Serial Execution" ở trang 252).

Trong một số trường hợp, thậm chí có thể không cần phải replicate trạng thái, bởi vì nó có thể được xây dựng lại từ các input stream. Ví dụ, nếu trạng thái bao gồm các phép aggregation trên một cửa sổ khá ngắn, thì việc chỉ đơn giản replay lại các input event tương ứng với cửa sổ đó có thể đủ nhanh. Nếu trạng thái là một bản sao cục bộ (local replica) của một database, được duy trì bằng change data capture, thì database đó cũng có thể được xây dựng lại từ change stream đã được log-compacted (xem mục "Log compaction" ở trang 456).

Tuy nhiên, tất cả những sự đánh đổi này đều phụ thuộc vào các đặc tính hiệu năng của hạ tầng nền tảng bên dưới: trong một số hệ thống, network delay (độ trễ mạng) có thể thấp hơn độ trễ truy cập đĩa (disk access latency), và network bandwidth (băng thông mạng) có thể tương đương với băng thông đĩa (disk bandwidth). Không có một sự đánh đổi nào là lý tưởng một cách phổ quát cho mọi tình huống cả, và những ưu điểm của trạng thái cục bộ so với trạng thái từ xa cũng có thể dịch chuyển khi các công nghệ lưu trữ và mạng tiến hóa.


## Tóm tắt (Summary)

Trong chương này chúng ta đã thảo luận về event streams (luồng sự kiện), mục đích chúng phục vụ, và cách xử lý chúng. Ở một số khía cạnh, stream processing (xử lý luồng) rất giống với batch processing (xử lý theo lô) mà chúng ta đã thảo luận ở Chapter 10, nhưng được thực hiện liên tục trên các stream không bị giới hạn (unbounded — không bao giờ kết thúc) thay vì trên một đầu vào có kích thước cố định. Từ góc nhìn này, message broker (bộ môi giới tin nhắn) và event log (nhật ký sự kiện) đóng vai trò tương đương với một filesystem (hệ thống file) trong thế giới streaming.

Chúng ta đã dành thời gian so sánh hai loại message broker:

**Message broker kiểu AMQP/JMS**

Broker gán từng tin nhắn riêng lẻ cho các consumer (bên tiêu thụ), và consumer xác nhận (acknowledge) từng tin nhắn riêng lẻ khi chúng đã được xử lý thành công. Tin nhắn bị xóa khỏi broker một khi chúng đã được acknowledge. Cách tiếp cận này phù hợp như một dạng RPC bất đồng bộ (asynchronous — xem thêm "Message-Passing Dataflow" ở trang 136), ví dụ trong một task queue (hàng đợi tác vụ), nơi thứ tự xử lý chính xác của các tin nhắn không quan trọng và nơi không cần phải quay lại đọc các tin nhắn cũ một lần nữa sau khi chúng đã được xử lý.

**Message broker dựa trên log (Log-based message broker)**

Broker gán tất cả tin nhắn trong một partition (phân vùng) cho cùng một consumer node, và luôn luôn giao tin nhắn theo cùng một thứ tự. Khả năng song song (parallelism) đạt được thông qua partitioning (phân vùng), và các consumer theo dõi tiến độ của mình bằng cách checkpointing (đánh dấu điểm kiểm tra) offset (vị trí) của tin nhắn cuối cùng mà chúng đã xử lý. Broker giữ lại tin nhắn trên đĩa, vì vậy có thể nhảy lùi lại và đọc lại các tin nhắn cũ nếu cần.

Cách tiếp cận dựa trên log có những điểm tương đồng với replication log (nhật ký nhân bản) được tìm thấy trong các cơ sở dữ liệu (xem Chapter 5) và các log-structured storage engine (công cụ lưu trữ có cấu trúc nhật ký — xem Chapter 3). Chúng ta đã thấy rằng cách tiếp cận này đặc biệt phù hợp với các hệ thống stream processing tiêu thụ các input stream (luồng đầu vào) và tạo ra derived state (trạng thái phái sinh) hoặc derived output stream (luồng đầu ra phái sinh).

Về việc các stream đến từ đâu, chúng ta đã thảo luận một số khả năng: các event hoạt động của người dùng (user activity events), các cảm biến cung cấp số đọc định kỳ, và các data feed (luồng dữ liệu — ví dụ, dữ liệu thị trường trong tài chính) được biểu diễn một cách tự nhiên dưới dạng stream. Chúng ta đã thấy rằng cũng có thể hữu ích khi nghĩ về các thao tác ghi (writes) vào một cơ sở dữ liệu như một stream: chúng ta có thể nắm bắt changelog (nhật ký thay đổi) — tức là lịch sử của tất cả các thay đổi được thực hiện đối với một cơ sở dữ liệu — hoặc một cách ngầm định thông qua change data capture (CDC — nắm bắt dữ liệu thay đổi) hoặc một cách tường minh thông qua event sourcing (nguồn sự kiện). Log compaction (nén nhật ký) cho phép stream giữ lại một bản sao đầy đủ nội dung của một cơ sở dữ liệu.

Biểu diễn cơ sở dữ liệu dưới dạng stream mở ra những cơ hội mạnh mẽ cho việc tích hợp các hệ thống. Bạn có thể giữ cho các derived data system (hệ thống dữ liệu phái sinh) như search index (chỉ mục tìm kiếm), cache (bộ nhớ đệm), và hệ thống analytics (phân tích) được cập nhật liên tục bằng cách tiêu thụ log của các thay đổi và áp dụng chúng vào hệ thống phái sinh. Bạn thậm chí có thể xây dựng các view (khung nhìn) hoàn toàn mới trên dữ liệu hiện có bằng cách bắt đầu lại từ đầu và tiêu thụ log của các thay đổi từ điểm khởi đầu cho đến tận hiện tại.

Các cơ chế để duy trì state (trạng thái) dưới dạng stream và phát lại (replaying) các tin nhắn cũng là nền tảng cho các kỹ thuật cho phép stream join (phép nối luồng) và fault tolerance (khả năng chịu lỗi) trong nhiều stream processing framework (khung xử lý luồng) khác nhau. Chúng ta đã thảo luận một số mục đích của stream processing, bao gồm tìm kiếm các mẫu sự kiện (complex event processing — xử lý sự kiện phức hợp), tính toán các tổng hợp theo cửa sổ (windowed aggregations — tức stream analytics, phân tích luồng), và giữ cho các derived data system được cập nhật (materialized views — khung nhìn vật chất hóa).

Sau đó chúng ta đã thảo luận về những khó khăn trong việc suy luận về thời gian trong một stream processor (bộ xử lý luồng), bao gồm sự phân biệt giữa processing time (thời gian xử lý) và event timestamp (dấu thời gian sự kiện), và vấn đề xử lý các straggler event (sự kiện lạc đàn — đến sau khi bạn nghĩ rằng cửa sổ của mình đã hoàn tất).

Chúng ta đã phân biệt ba loại join (phép nối) có thể xuất hiện trong các stream process (tiến trình luồng):

**Stream-stream join (nối luồng-luồng)**

Cả hai input stream đều bao gồm các event hoạt động, và toán tử join (join operator) tìm kiếm các event có liên quan xảy ra trong một cửa sổ thời gian nào đó. Ví dụ, nó có thể khớp hai hành động được thực hiện bởi cùng một người dùng trong vòng 30 phút của nhau. Hai đầu vào của join trên thực tế có thể là cùng một stream (một self-join — phép tự nối) nếu bạn muốn tìm các event có liên quan trong chính một stream đó.

**Stream-table join (nối luồng-bảng)**

Một input stream bao gồm các event hoạt động, trong khi cái còn lại là một changelog của cơ sở dữ liệu. Changelog giữ cho một bản sao cục bộ (local copy) của cơ sở dữ liệu được cập nhật. Với mỗi event hoạt động, toán tử join truy vấn cơ sở dữ liệu và xuất ra một event hoạt động được làm giàu (enriched activity event).

**Table-table join (nối bảng-bảng)**

Cả hai input stream đều là các changelog của cơ sở dữ liệu. Trong trường hợp này, mỗi thay đổi ở một bên được nối với state mới nhất của bên kia. Kết quả là một stream của các thay đổi đối với materialized view (khung nhìn vật chất hóa) của phép join giữa hai bảng.

Cuối cùng, chúng ta đã thảo luận các kỹ thuật để đạt được fault tolerance và ngữ nghĩa exactly-once (chính xác một lần) trong một stream processor. Cũng như với batch processing, chúng ta cần loại bỏ đầu ra một phần (partial output) của bất kỳ tác vụ nào bị thất bại. Tuy nhiên, vì một stream process chạy lâu dài (long-running) và tạo ra đầu ra một cách liên tục, chúng ta không thể đơn giản loại bỏ toàn bộ đầu ra. Thay vào đó, có thể sử dụng một cơ chế phục hồi (recovery mechanism) chi tiết hơn, dựa trên microbatching (chia lô siêu nhỏ), checkpointing, transaction (giao dịch), hoặc idempotent write (thao tác ghi lũy đẳng — ghi nhiều lần cho cùng kết quả như ghi một lần).


