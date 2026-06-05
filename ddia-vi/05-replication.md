# Part II — Distributed Data (Dữ liệu Phân tán)

> Để một công nghệ thành công, thực tế phải được đặt lên trên quan hệ công chúng, bởi vì ta không thể đánh lừa được tự nhiên.
>
> — Richard Feynman, Báo cáo của Ủy ban Rogers (1986)

Trong Phần I của cuốn sách này, chúng ta đã thảo luận các khía cạnh của hệ thống dữ liệu áp dụng khi dữ liệu được lưu trữ trên một máy duy nhất. Bây giờ, trong Phần II, chúng ta nâng lên một tầm cao hơn và đặt câu hỏi: điều gì xảy ra nếu có nhiều máy cùng tham gia vào việc lưu trữ và truy xuất dữ liệu?

Có nhiều lý do khác nhau khiến bạn có thể muốn phân tán (distribute) một cơ sở dữ liệu trên nhiều máy:

**Scalability (Khả năng mở rộng quy mô)**

Nếu khối lượng dữ liệu, tải đọc (read load), hoặc tải ghi (write load) của bạn phát triển lớn hơn mức mà một máy duy nhất có thể xử lý, bạn có thể phân tán tải đó ra nhiều máy.

**Fault tolerance/high availability (Khả năng chịu lỗi/tính sẵn sàng cao)**

Nếu ứng dụng của bạn cần tiếp tục hoạt động ngay cả khi một máy (hoặc nhiều máy, hoặc mạng, hoặc cả một datacenter — trung tâm dữ liệu) bị hỏng, bạn có thể dùng nhiều máy để tạo sự dư thừa (redundancy). Khi một máy hỏng, một máy khác có thể tiếp quản.

**Latency (Độ trễ)**

Nếu bạn có người dùng trên khắp thế giới, bạn có thể muốn đặt các máy chủ ở nhiều vị trí khác nhau trên toàn cầu để mỗi người dùng có thể được phục vụ từ một datacenter gần với họ về mặt địa lý. Điều đó giúp người dùng không phải chờ các gói tin mạng (network packets) di chuyển nửa vòng trái đất.

## Scaling to Higher Load (Mở rộng để xử lý tải cao hơn)

Nếu tất cả những gì bạn cần là mở rộng để xử lý tải cao hơn, cách đơn giản nhất là mua một máy mạnh hơn (đôi khi được gọi là vertical scaling — mở rộng theo chiều dọc, hay scaling up — mở rộng lên trên). Nhiều CPU, nhiều chip RAM, và nhiều đĩa có thể được ghép lại với nhau dưới một hệ điều hành duy nhất, và một kết nối nội bộ (interconnect) tốc độ cao cho phép bất kỳ CPU nào cũng truy cập được bất kỳ phần nào của bộ nhớ hoặc đĩa. Trong loại kiến trúc bộ nhớ dùng chung (shared-memory architecture) này, tất cả các thành phần có thể được xem như một máy duy nhất [1].[^i]

Vấn đề với cách tiếp cận bộ nhớ dùng chung là chi phí tăng nhanh hơn tuyến tính: một máy có gấp đôi số CPU, gấp đôi dung lượng RAM, và gấp đôi dung lượng đĩa so với một máy khác thường có giá đắt hơn đáng kể so với gấp đôi. Và do các nút thắt cổ chai (bottlenecks), một máy lớn gấp đôi không nhất thiết có thể xử lý được tải gấp đôi.

Một kiến trúc bộ nhớ dùng chung có thể mang lại khả năng chịu lỗi hạn chế — các máy cao cấp có những thành phần có thể thay nóng (hot-swappable), tức là bạn có thể thay đĩa, mô-đun bộ nhớ, và thậm chí cả CPU mà không cần tắt máy — nhưng nó chắc chắn bị giới hạn trong một vị trí địa lý duy nhất.

Một cách tiếp cận khác là kiến trúc đĩa dùng chung (shared-disk architecture), sử dụng nhiều máy với các CPU và RAM độc lập, nhưng lưu dữ liệu trên một mảng đĩa được chia sẻ giữa các máy, vốn được kết nối qua một mạng tốc độ cao.[^ii] Kiến trúc này được dùng cho một số khối lượng công việc kho dữ liệu (data warehousing), nhưng sự tranh chấp (contention) và phần phụ trội (overhead) của việc khóa (locking) làm hạn chế khả năng mở rộng của cách tiếp cận đĩa dùng chung [2].

## Shared-Nothing Architectures (Kiến trúc không-dùng-chung)

Ngược lại, các kiến trúc không-dùng-chung (shared-nothing architectures) [3] (đôi khi được gọi là horizontal scaling — mở rộng theo chiều ngang, hay scaling out — mở rộng ra ngoài) đã trở nên rất phổ biến. Trong cách tiếp cận này, mỗi máy hoặc máy ảo đang chạy phần mềm cơ sở dữ liệu được gọi là một node (nút). Mỗi node sử dụng CPU, RAM, và đĩa của riêng nó một cách độc lập. Mọi sự phối hợp giữa các node đều được thực hiện ở cấp độ phần mềm, sử dụng một mạng thông thường.

Một hệ thống không-dùng-chung không đòi hỏi phần cứng đặc biệt nào, vì vậy bạn có thể sử dụng bất kỳ máy nào có tỷ lệ giá/hiệu năng tốt nhất. Bạn có thể phân tán dữ liệu trên nhiều vùng địa lý, và nhờ đó giảm độ trễ cho người dùng cũng như có khả năng sống sót qua việc mất cả một datacenter. Với việc triển khai trên các máy ảo của đám mây (cloud), bạn không cần phải vận hành ở quy mô của Google: ngay cả với các công ty nhỏ, một kiến trúc phân tán đa vùng (multi-region) giờ đây cũng đã khả thi.

Trong phần này của cuốn sách, chúng ta tập trung vào các kiến trúc không-dùng-chung — không phải vì chúng nhất thiết là lựa chọn tốt nhất cho mọi trường hợp sử dụng, mà đúng hơn là vì chúng đòi hỏi sự thận trọng nhiều nhất từ bạn, người phát triển ứng dụng. Nếu dữ liệu của bạn được phân tán trên nhiều node, bạn cần ý thức về các ràng buộc và sự đánh đổi (trade-offs) xảy ra trong một hệ thống phân tán như vậy — cơ sở dữ liệu không thể che giấu chúng khỏi bạn một cách kỳ diệu.

Mặc dù một kiến trúc phân tán không-dùng-chung có nhiều ưu điểm, nó thường cũng kéo theo sự phức tạp bổ sung cho các ứng dụng và đôi khi giới hạn khả năng biểu đạt của các mô hình dữ liệu mà bạn có thể sử dụng. Trong một số trường hợp, một chương trình đơn luồng (single-threaded) đơn giản có thể hoạt động tốt hơn đáng kể so với một cụm (cluster) có hơn 100 lõi CPU [4]. Mặt khác, các hệ thống không-dùng-chung có thể rất mạnh mẽ. Vài chương tiếp theo sẽ đi sâu vào chi tiết các vấn đề nảy sinh khi dữ liệu được phân tán.

## Replication Versus Partitioning (Sao chép so với Phân vùng)

Có hai cách phổ biến để phân tán dữ liệu trên nhiều node:

**Replication (Sao chép)**

Giữ một bản sao của cùng một dữ liệu trên nhiều node khác nhau, có thể ở các vị trí khác nhau. Replication cung cấp sự dư thừa (redundancy): nếu một số node không khả dụng, dữ liệu vẫn có thể được phục vụ từ các node còn lại. Replication cũng có thể giúp cải thiện hiệu năng. Chúng ta sẽ thảo luận về replication trong Chương 5.

**Partitioning (Phân vùng)**

Chia một cơ sở dữ liệu lớn thành các tập con nhỏ hơn gọi là các partition (phân vùng) để các partition khác nhau có thể được gán cho các node khác nhau (còn được gọi là sharding — phân mảnh). Chúng ta sẽ thảo luận về partitioning trong Chương 6.

Đây là các cơ chế riêng biệt, nhưng chúng thường đi đôi với nhau, như minh họa trong Hình II-1.

_(Hình II-1: Một cơ sở dữ liệu được chia thành hai partition, với hai replica cho mỗi partition.)_

**Hình II-1.** Một cơ sở dữ liệu được chia thành hai partition, với hai replica (bản sao) cho mỗi partition.

Với sự hiểu biết về những khái niệm đó, chúng ta có thể thảo luận về những đánh đổi khó khăn mà bạn cần phải thực hiện trong một hệ thống phân tán. Chúng ta sẽ thảo luận về các giao dịch (transactions) trong Chương 7, vì điều đó sẽ giúp bạn hiểu tất cả những thứ có thể đi sai trong một hệ thống dữ liệu, và bạn có thể làm gì với chúng. Chúng ta sẽ kết thúc phần này của cuốn sách bằng việc thảo luận về những giới hạn cơ bản của các hệ thống phân tán trong Chương 8 và 9.

Sau này, trong Phần III của cuốn sách, chúng ta sẽ thảo luận về cách bạn có thể lấy nhiều kho dữ liệu (datastore) (có thể là phân tán) và tích hợp chúng vào một hệ thống lớn hơn, đáp ứng nhu cầu của một ứng dụng phức tạp. Nhưng trước tiên, hãy nói về dữ liệu phân tán.

[^i]: Trong một máy lớn, mặc dù bất kỳ CPU nào cũng có thể truy cập bất kỳ phần nào của bộ nhớ, một số bank bộ nhớ lại gần với CPU này hơn so với các CPU khác (điều này được gọi là truy cập bộ nhớ không đồng nhất, hay nonuniform memory access — NUMA [1]). Để sử dụng kiến trúc này một cách hiệu quả, việc xử lý cần được chia nhỏ sao cho mỗi CPU chủ yếu truy cập bộ nhớ ở gần nó — điều này có nghĩa là partitioning vẫn được yêu cầu, ngay cả khi bề ngoài có vẻ như đang chạy trên một máy duy nhất.

[^ii]: Network Attached Storage (NAS — lưu trữ gắn vào mạng) hoặc Storage Area Network (SAN — mạng vùng lưu trữ).


# Chapter 5 — Replication (Sao chép)

> Bản dịch tiếng Việt sách Designing Data-Intensive Applications (Martin Kleppmann, O'Reilly 2017). Dịch đầy đủ, không lược bỏ (đã qua verify); giữ thuật ngữ tiếng Anh + giải thích in nghiêng chỗ khó. Phần References lược bỏ. Dùng cho học cá nhân.

> Khác biệt lớn giữa một thứ có thể trục trặc và một thứ không thể nào trục trặc nằm ở chỗ: khi một thứ không thể nào trục trặc lại trục trặc, thì thường hóa ra là không thể nào tiếp cận hay sửa chữa được nó.
>
> — Douglas Adams, Mostly Harmless (1992)

Replication (sao chép) nghĩa là giữ một bản sao của cùng một dữ liệu trên nhiều máy được kết nối với nhau qua mạng. Như đã bàn ở phần giới thiệu của Part II, có một số lý do vì sao bạn có thể muốn replicate dữ liệu:

- Để giữ dữ liệu ở gần người dùng của bạn về mặt địa lý (và nhờ đó giảm latency — độ trễ).
- Để cho phép hệ thống tiếp tục hoạt động ngay cả khi một số bộ phận của nó đã hỏng (và nhờ đó tăng availability — tính sẵn sàng).
- Để mở rộng (scale out) số lượng máy có thể phục vụ các read query (truy vấn đọc) (và nhờ đó tăng read throughput — thông lượng đọc).

Trong chương này, ta sẽ giả định rằng tập dữ liệu (dataset) của bạn nhỏ đến mức mỗi máy có thể chứa được một bản sao của toàn bộ dataset. Ở Chapter 6, ta sẽ nới lỏng giả định đó và bàn về partitioning (sharding) — phân vùng/phân mảnh — các dataset quá lớn so với một máy đơn lẻ. Ở các chương sau, ta sẽ bàn về nhiều loại lỗi (fault) khác nhau có thể xảy ra trong một hệ thống dữ liệu được replicate, và cách xử lý chúng.

Nếu dữ liệu mà bạn đang replicate không thay đổi theo thời gian, thì replication rất dễ: bạn chỉ cần sao chép dữ liệu đến mọi node (nút) một lần là xong. Toàn bộ cái khó của replication nằm ở việc xử lý các thay đổi đối với dữ liệu được replicate, và đó chính là nội dung của chương này. Ta sẽ bàn về ba thuật toán phổ biến để replicate các thay đổi giữa các node: single-leader (một leader), multi-leader (nhiều leader), và leaderless replication (sao chép không có leader). Hầu như mọi cơ sở dữ liệu phân tán (distributed database) đều dùng một trong ba cách tiếp cận này. Cả ba đều có nhiều ưu và nhược điểm khác nhau, mà ta sẽ xem xét chi tiết.

Có nhiều đánh đổi (trade-off) cần cân nhắc với replication: ví dụ, nên dùng synchronous (đồng bộ) hay asynchronous replication (sao chép bất đồng bộ), và xử lý các replica bị hỏng như thế nào. Đó thường là các tùy chọn cấu hình trong cơ sở dữ liệu, và mặc dù chi tiết khác nhau tùy theo từng cơ sở dữ liệu, nhưng các nguyên lý chung lại tương tự nhau giữa nhiều cách triển khai khác nhau. Ta sẽ bàn về hệ quả của những lựa chọn như vậy trong chương này.

Replication của cơ sở dữ liệu là một chủ đề cũ — các nguyên lý không thay đổi nhiều kể từ khi chúng được nghiên cứu vào những năm 1970 [1], bởi vì những ràng buộc cơ bản của mạng vẫn giữ nguyên. Tuy nhiên, ngoài giới nghiên cứu, nhiều lập trình viên trong suốt một thời gian dài vẫn tiếp tục giả định rằng một cơ sở dữ liệu chỉ gồm một node duy nhất. Việc dùng cơ sở dữ liệu phân tán một cách phổ biến (mainstream) là chuyện gần đây hơn. Vì nhiều lập trình viên ứng dụng còn mới mẻ với lĩnh vực này, nên đã có rất nhiều hiểu lầm xoay quanh các vấn đề như eventual consistency (tính nhất quán cuối cùng). Trong mục “Problems with Replication Lag” (Các vấn đề với Replication Lag) ở trang 161, ta sẽ nói chính xác hơn về eventual consistency và bàn về những thứ như các đảm bảo read-your-writes (đọc được cái mình vừa ghi) và monotonic reads (đọc đơn điệu).

## Leaders and Followers (Leader và Follower)

Mỗi node lưu một bản sao của cơ sở dữ liệu được gọi là một replica (bản sao). Khi có nhiều replica, một câu hỏi tất yếu nảy sinh: làm sao để đảm bảo rằng toàn bộ dữ liệu cuối cùng đều có mặt trên tất cả các replica?

Mọi thao tác ghi (write) vào cơ sở dữ liệu đều cần được xử lý bởi mọi replica; nếu không, các replica sẽ không còn chứa cùng dữ liệu nữa. Giải pháp phổ biến nhất cho việc này được gọi là leader-based replication (sao chép dựa trên leader, còn được biết đến với tên active/passive hay master–slave replication) và được minh họa ở Figure 5-1. Nó hoạt động như sau:

1. Một trong các replica được chỉ định làm leader (còn gọi là master hoặc primary). Khi client (máy khách) muốn ghi vào cơ sở dữ liệu, chúng phải gửi yêu cầu của mình đến leader, và leader này trước tiên ghi dữ liệu mới vào kho lưu trữ cục bộ (local storage) của nó.
2. Các replica còn lại được gọi là follower (còn gọi là read replica, slave, secondary, hoặc hot standby).[^i] Mỗi khi leader ghi dữ liệu mới vào local storage của nó, nó cũng gửi thay đổi dữ liệu đó đến tất cả các follower của mình dưới dạng một replication log (nhật ký sao chép) hoặc một change stream (luồng thay đổi). Mỗi follower nhận log từ leader và cập nhật bản sao cục bộ của cơ sở dữ liệu của mình một cách tương ứng, bằng cách áp dụng tất cả các thao tác ghi theo đúng thứ tự như chúng đã được xử lý trên leader.

3. Khi một client muốn đọc từ cơ sở dữ liệu, nó có thể truy vấn hoặc là leader hoặc là bất kỳ follower nào. Tuy nhiên, các thao tác ghi chỉ được chấp nhận trên leader (đứng từ góc nhìn của client, các follower là read-only — chỉ đọc).

_(Hình 5-1: Một leader nhận thao tác ghi từ client rồi gửi luồng thay đổi (replication stream) tới các follower; client có thể đọc từ leader hoặc từ các follower.)_

**Figure 5-1. Leader-based (master–slave) replication.** _(Sao chép dựa trên leader (master–slave).)_

Chế độ replication này là một tính năng tích hợp sẵn của nhiều cơ sở dữ liệu quan hệ (relational database), chẳng hạn như PostgreSQL (từ phiên bản 9.0), MySQL, Oracle Data Guard [2], và AlwaysOn Availability Groups của SQL Server [3]. Nó cũng được dùng trong một số cơ sở dữ liệu phi quan hệ (nonrelational), bao gồm MongoDB, RethinkDB, và Espresso [4]. Cuối cùng, leader-based replication không chỉ giới hạn ở cơ sở dữ liệu: các message broker (môi giới thông điệp) phân tán như Kafka [5] và các hàng đợi (queue) có tính sẵn sàng cao (highly available) của RabbitMQ [6] cũng dùng nó. Một số hệ thống tập tin qua mạng (network filesystem) và các thiết bị khối được replicate (replicated block device) như DRBD cũng tương tự.

### Synchronous Versus Asynchronous Replication (Replication đồng bộ và bất đồng bộ)

Một chi tiết quan trọng của một hệ thống được replicate là việc replication diễn ra một cách synchronous (đồng bộ) hay asynchronous (bất đồng bộ). (Trong các cơ sở dữ liệu quan hệ, đây thường là một tùy chọn có thể cấu hình; các hệ thống khác thì thường được hardcode (cố định cứng) thành một trong hai.)

Hãy nghĩ về chuyện gì xảy ra trong Figure 5-1, nơi người dùng của một trang web cập nhật ảnh đại diện (profile image) của họ. Tại một thời điểm nào đó, client gửi yêu cầu cập nhật đến leader; ngay sau đó, yêu cầu được leader tiếp nhận. Tại một thời điểm nào đó, leader chuyển tiếp thay đổi dữ liệu đến các follower. Cuối cùng, leader thông báo cho client rằng việc cập nhật đã thành công.

Figure 5-2 cho thấy sự giao tiếp giữa các thành phần khác nhau của hệ thống: client của người dùng, leader, và hai follower. Thời gian trôi từ trái sang phải. Một thông điệp yêu cầu (request) hoặc phản hồi (response) được biểu diễn bằng một mũi tên đậm.

_(Hình 5-2: Sơ đồ thời gian (trục thời gian từ trái sang phải) cho thấy client gửi write tới leader; leader chuyển tiếp tới follower 1 (đồng bộ) và follower 2 (bất đồng bộ); leader chỉ báo thành công (ok) cho client sau khi follower 1 xác nhận, còn follower 2 xử lý thông điệp sau một độ trễ đáng kể.)_

**Figure 5-2. Leader-based replication with one synchronous and one asynchronous follower.** _(Sao chép dựa trên leader với một follower đồng bộ và một follower bất đồng bộ.)_

Trong ví dụ ở Figure 5-2, việc replication đến follower 1 là synchronous: leader chờ cho đến khi follower 1 xác nhận rằng nó đã nhận được thao tác ghi trước khi báo thành công cho người dùng, và trước khi làm cho thao tác ghi đó hiển thị (visible) với các client khác. Việc replication đến follower 2 là asynchronous: leader gửi thông điệp, nhưng không chờ phản hồi từ follower.

Sơ đồ cho thấy có một độ trễ đáng kể trước khi follower 2 xử lý thông điệp. Thông thường, replication khá nhanh: hầu hết các hệ thống cơ sở dữ liệu áp dụng các thay đổi lên follower trong chưa đầy một giây. Tuy nhiên, không có đảm bảo nào về việc nó có thể mất bao lâu. Có những tình huống mà các follower có thể tụt lại sau leader vài phút hoặc hơn; ví dụ, nếu một follower đang phục hồi (recovering) từ một sự cố, nếu hệ thống đang vận hành gần mức công suất tối đa, hoặc nếu có sự cố mạng giữa các node.

Ưu điểm của synchronous replication là follower được đảm bảo có một bản sao dữ liệu cập nhật (up-to-date) nhất quán với leader. Nếu leader đột ngột hỏng, ta có thể chắc chắn rằng dữ liệu vẫn còn sẵn trên follower. Nhược điểm là nếu follower đồng bộ không phản hồi (vì nó đã sập, hoặc có lỗi mạng, hoặc vì bất kỳ lý do nào khác), thì thao tác ghi không thể được xử lý. Leader buộc phải chặn (block) tất cả các thao tác ghi và chờ cho đến khi replica đồng bộ sẵn sàng trở lại.

Vì lý do đó, việc để tất cả các follower đều synchronous là không thực tế: chỉ cần một node bất kỳ ngừng hoạt động (outage) là sẽ khiến cả hệ thống đình trệ. Trên thực tế, nếu bạn bật synchronous replication trên một cơ sở dữ liệu, điều đó thường có nghĩa là một trong các follower là synchronous, còn các follower khác là asynchronous. Nếu follower đồng bộ trở nên không khả dụng hoặc chậm, thì một trong các follower bất đồng bộ sẽ được chuyển thành synchronous. Điều này đảm bảo rằng bạn có một bản sao dữ liệu cập nhật trên ít nhất hai node: leader và một synchronous follower. Cấu hình này đôi khi còn được gọi là semi-synchronous (bán đồng bộ) [7].

Thường thì leader-based replication được cấu hình để hoàn toàn asynchronous. Trong trường hợp này, nếu leader hỏng và không thể phục hồi được, thì mọi thao tác ghi chưa được replicate đến các follower sẽ bị mất. Điều này có nghĩa là một thao tác ghi không được đảm bảo là durable (bền vững), ngay cả khi nó đã được xác nhận với client. Tuy nhiên, một cấu hình hoàn toàn asynchronous có ưu điểm là leader có thể tiếp tục xử lý các thao tác ghi, ngay cả khi tất cả các follower của nó đã tụt lại phía sau.

Việc làm suy yếu tính durability (độ bền vững) nghe có vẻ là một đánh đổi tồi, nhưng asynchronous replication dù sao vẫn được sử dụng rộng rãi, đặc biệt khi có nhiều follower hoặc khi chúng phân tán về mặt địa lý. Ta sẽ quay lại vấn đề này trong mục “Problems with Replication Lag” (Các vấn đề với Replication Lag) ở trang 161.

> **Research on Replication** _(Nghiên cứu về Replication)_
>
> Việc các hệ thống được replicate theo kiểu asynchronous bị mất dữ liệu nếu leader hỏng có thể là một vấn đề nghiêm trọng, nên các nhà nghiên cứu đã tiếp tục tìm hiểu những phương pháp replication không làm mất dữ liệu mà vẫn cung cấp hiệu năng (performance) và availability tốt. Ví dụ, chain replication (sao chép theo chuỗi) [8, 9] là một biến thể của synchronous replication đã được triển khai thành công trong một vài hệ thống như Microsoft Azure Storage [10, 11].
>
> Có một mối liên hệ chặt chẽ giữa consistency (tính nhất quán) của replication và consensus (đồng thuận — khiến nhiều node nhất trí về một giá trị), và ta sẽ khám phá lĩnh vực lý thuyết này chi tiết hơn ở Chapter 9. Trong chương này, ta sẽ tập trung vào những dạng replication đơn giản hơn vốn được dùng phổ biến nhất trong các cơ sở dữ liệu trên thực tế.

[^i]: Mỗi người có một định nghĩa khác nhau cho các máy chủ standby kiểu hot (nóng), warm (ấm), và cold (lạnh). Ví dụ, trong PostgreSQL, hot standby được dùng để chỉ một replica có chấp nhận các thao tác đọc từ client, trong khi một warm standby thì xử lý các thay đổi từ leader nhưng không xử lý bất kỳ truy vấn nào từ client. Đối với mục đích của cuốn sách này, sự khác biệt đó không quan trọng.


### Setting Up New Followers

Thỉnh thoảng, bạn cần thiết lập các follower mới — có thể là để tăng số lượng replica (bản sao), hoặc để thay thế các node bị hỏng. Làm thế nào để bạn đảm bảo rằng follower mới có một bản sao chính xác dữ liệu của leader?

Việc chỉ đơn giản sao chép các file dữ liệu từ một node này sang một node khác thông thường là chưa đủ: các client liên tục ghi vào cơ sở dữ liệu, và dữ liệu luôn luôn biến động, vì vậy một thao tác sao chép file tiêu chuẩn sẽ thấy các phần khác nhau của cơ sở dữ liệu tại các thời điểm khác nhau. Kết quả thu được có thể chẳng có ý nghĩa gì.

Bạn có thể làm cho các file trên đĩa trở nên nhất quán (consistent) bằng cách khóa cơ sở dữ liệu (khiến nó không thể ghi được), nhưng điều đó sẽ đi ngược lại mục tiêu high availability (tính sẵn sàng cao) của chúng ta. May mắn thay, việc thiết lập một follower thường có thể được thực hiện mà không cần downtime (thời gian ngừng hoạt động). Về mặt khái niệm, quá trình này trông như sau:

1. Chụp một snapshot (ảnh chụp nhất quán) cơ sở dữ liệu của leader tại một thời điểm nào đó — nếu có thể, thì không cần khóa toàn bộ cơ sở dữ liệu. Hầu hết các cơ sở dữ liệu đều có tính năng này, vì nó cũng cần thiết cho việc sao lưu (backup). Trong một số trường hợp, cần đến các công cụ của bên thứ ba, chẳng hạn như innobackupex cho MySQL [12].
2. Sao chép snapshot đó sang node follower mới.
3. Follower kết nối với leader và yêu cầu tất cả các thay đổi dữ liệu đã xảy ra kể từ khi snapshot được chụp. Điều này đòi hỏi snapshot phải được gắn với một vị trí chính xác trong replication log (nhật ký nhân bản) của leader. Vị trí đó có nhiều tên gọi khác nhau: ví dụ, PostgreSQL gọi nó là log sequence number (số thứ tự nhật ký), còn MySQL gọi nó là binlog coordinates (tọa độ binlog).
4. Khi follower đã xử lý xong phần tồn đọng (backlog) các thay đổi dữ liệu kể từ snapshot, ta nói rằng nó đã caught up (bắt kịp). Bây giờ nó có thể tiếp tục xử lý các thay đổi dữ liệu từ leader ngay khi chúng xảy ra.

Các bước thực hành để thiết lập một follower khác biệt đáng kể tùy theo từng cơ sở dữ liệu. Ở một số hệ thống, quá trình này được tự động hóa hoàn toàn, trong khi ở các hệ thống khác, nó có thể là một quy trình nhiều bước khá khó hiểu, cần được người quản trị viên thực hiện thủ công.

### Handling Node Outages

Bất kỳ node nào trong hệ thống cũng có thể ngừng hoạt động, có thể là một cách bất ngờ do một lỗi (fault), nhưng cũng có thể do bảo trì theo kế hoạch (ví dụ, khởi động lại một máy để cài đặt một bản vá bảo mật cho kernel). Khả năng khởi động lại từng node riêng lẻ mà không gây downtime là một lợi thế lớn cho việc vận hành và bảo trì. Vì vậy, mục tiêu của chúng ta là giữ cho toàn bộ hệ thống tiếp tục chạy bất chấp các sự cố ở từng node riêng lẻ, và giữ cho tác động của việc một node ngừng hoạt động (node outage) càng nhỏ càng tốt.

Làm thế nào để bạn đạt được high availability với leader-based replication (nhân bản dựa trên leader)?

#### Follower failure: Catch-up recovery

Trên đĩa cục bộ của mình, mỗi follower lưu giữ một log (nhật ký) các thay đổi dữ liệu mà nó đã nhận từ leader. Nếu một follower bị sập (crash) rồi được khởi động lại, hoặc nếu mạng giữa leader và follower bị gián đoạn tạm thời, thì follower có thể phục hồi khá dễ dàng: từ log của mình, nó biết được transaction (giao dịch) cuối cùng đã được xử lý trước khi sự cố xảy ra. Như vậy, follower có thể kết nối với leader và yêu cầu tất cả các thay đổi dữ liệu đã xảy ra trong khoảng thời gian follower bị mất kết nối. Khi nó đã áp dụng những thay đổi này, nó đã bắt kịp (caught up) leader và có thể tiếp tục nhận luồng các thay đổi dữ liệu như trước.

#### Leader failure: Failover

Việc xử lý một sự cố của leader thì khó khăn hơn: một trong các follower cần được thăng cấp (promote) để trở thành leader mới, các client cần được cấu hình lại để gửi các thao tác ghi của chúng đến leader mới, và các follower khác cần bắt đầu tiêu thụ (consume) các thay đổi dữ liệu từ leader mới. Quá trình này được gọi là failover (chuyển đổi dự phòng).

Failover có thể xảy ra một cách thủ công (một quản trị viên được thông báo rằng leader đã hỏng và thực hiện các bước cần thiết để tạo ra một leader mới) hoặc một cách tự động. Một quy trình failover tự động thường bao gồm các bước sau:

1. Xác định rằng leader đã hỏng. Có rất nhiều thứ có khả năng trục trặc: crash, mất điện, các vấn đề về mạng, và còn nhiều nữa. Không có cách nào hoàn toàn chắc chắn để phát hiện điều gì đã trục trặc, vì vậy hầu hết các hệ thống chỉ đơn giản sử dụng một timeout (thời gian chờ): các node thường xuyên trao đổi qua lại các thông điệp với nhau, và nếu một node không phản hồi trong một khoảng thời gian nào đó — chẳng hạn 30 giây — thì nó được giả định là đã chết. (Nếu leader được cố ý hạ xuống để bảo trì theo kế hoạch thì điều này không áp dụng.)
2. Chọn một leader mới. Việc này có thể được thực hiện thông qua một quá trình bầu cử (election process) (trong đó leader được chọn bởi đa số các replica còn lại), hoặc một leader mới có thể được chỉ định bởi một node điều khiển (controller node) đã được bầu chọn từ trước. Ứng viên tốt nhất cho vị trí lãnh đạo thường là replica có các thay đổi dữ liệu cập nhật nhất từ leader cũ (để giảm thiểu mọi mất mát dữ liệu). Việc khiến tất cả các node đồng thuận về một leader mới là một bài toán đồng thuận (consensus problem), sẽ được bàn chi tiết trong Chương 9.
3. Cấu hình lại hệ thống để sử dụng leader mới. Lúc này các client cần gửi các yêu cầu ghi của chúng đến leader mới (chúng ta sẽ thảo luận về điều này trong mục "Request Routing" ở trang 214). Nếu leader cũ quay trở lại, nó có thể vẫn tin rằng mình là leader, mà không nhận ra rằng các replica khác đã buộc nó phải thoái vị (step down). Hệ thống cần đảm bảo rằng leader cũ trở thành một follower và công nhận leader mới.

Failover chứa đầy những thứ có thể trục trặc:

- Nếu sử dụng asynchronous replication (nhân bản bất đồng bộ), leader mới có thể chưa nhận được tất cả các thao tác ghi từ leader cũ trước khi leader cũ hỏng. Nếu leader trước đây quay lại cụm (cluster) sau khi một leader mới đã được chọn, thì điều gì nên xảy ra với những thao tác ghi đó? Leader mới trong lúc đó có thể đã nhận được các thao tác ghi xung đột (conflicting writes). Giải pháp phổ biến nhất là các thao tác ghi chưa được nhân bản của leader cũ chỉ đơn giản bị loại bỏ, điều này có thể vi phạm các kỳ vọng về durability (tính bền vững) của các client.
- Việc loại bỏ các thao tác ghi đặc biệt nguy hiểm nếu các hệ thống lưu trữ khác bên ngoài cơ sở dữ liệu cần được phối hợp đồng bộ với nội dung của cơ sở dữ liệu. Ví dụ, trong một sự cố tại GitHub [13], một follower MySQL đã lỗi thời (out-of-date) được thăng cấp lên làm leader. Cơ sở dữ liệu sử dụng một bộ đếm tự tăng (autoincrementing counter) để gán các primary key (khóa chính) cho các hàng mới, nhưng vì bộ đếm của leader mới bị tụt lại phía sau bộ đếm của leader cũ, nó đã tái sử dụng một số primary key vốn đã được gán trước đó bởi leader cũ. Những primary key này cũng được sử dụng trong một kho lưu trữ Redis, vì vậy việc tái sử dụng primary key đã dẫn đến sự không nhất quán (inconsistency) giữa MySQL và Redis, gây ra việc một số dữ liệu riêng tư bị tiết lộ cho nhầm người dùng.
- Trong một số kịch bản lỗi nhất định (xem Chương 8), có thể xảy ra việc cả hai node đều tin rằng chúng là leader. Tình huống này được gọi là split brain (não phân tách), và nó rất nguy hiểm: nếu cả hai leader đều chấp nhận các thao tác ghi, và không có quy trình nào để giải quyết các xung đột (xem "Multi-Leader Replication" ở trang 168), thì dữ liệu rất có khả năng bị mất hoặc bị hỏng. Như một cơ chế an toàn (safety catch), một số hệ thống có một cơ chế để tắt một node nếu phát hiện có hai leader.[^ii] Tuy nhiên, nếu cơ chế này không được thiết kế cẩn thận, bạn có thể rơi vào tình huống cả hai node đều bị tắt [14].
- Đâu là timeout phù hợp trước khi tuyên bố leader đã chết? Một timeout dài hơn nghĩa là thời gian phục hồi lâu hơn trong trường hợp leader hỏng. Tuy nhiên, nếu timeout quá ngắn, có thể xảy ra các lần failover không cần thiết. Ví dụ, một đợt tăng tải (load spike) tạm thời có thể khiến thời gian phản hồi của một node tăng lên trên ngưỡng timeout, hoặc một trục trặc mạng (network glitch) có thể khiến các gói tin (packet) bị trễ. Nếu hệ thống vốn đã đang vật lộn với tải cao hoặc các vấn đề về mạng, thì một lần failover không cần thiết rất có khả năng làm cho tình hình tệ hơn, chứ không phải tốt hơn.

Không có giải pháp dễ dàng nào cho những vấn đề này. Vì lý do đó, một số nhóm vận hành (operations team) thích thực hiện failover một cách thủ công, ngay cả khi phần mềm hỗ trợ failover tự động.

Những vấn đề này — sự cố node (node failure); các mạng không đáng tin cậy (unreliable network); và các đánh đổi (trade-off) xoay quanh tính nhất quán (consistency), tính bền vững (durability), tính sẵn sàng (availability), và độ trễ (latency) của replica — trên thực tế là những bài toán cơ bản trong các hệ thống phân tán (distributed system). Trong Chương 8 và Chương 9, chúng ta sẽ thảo luận về chúng một cách sâu sắc hơn.


### Implementation of Replication Logs (Cách hiện thực các nhật ký replication)

Leader-based replication (replication dựa trên leader) hoạt động như thế nào ở bên dưới? Có vài phương pháp replication khác nhau được dùng trong thực tế, nên ta hãy xem xét sơ qua từng phương pháp một.

#### Statement-based replication (replication dựa trên câu lệnh)

Trong trường hợp đơn giản nhất, leader ghi nhật ký (log) mọi yêu cầu ghi (write request — tức câu lệnh, statement) mà nó thực thi, rồi gửi nhật ký câu lệnh đó tới các follower của nó. Đối với một cơ sở dữ liệu quan hệ (relational database), điều này có nghĩa là mọi câu lệnh INSERT, UPDATE, hoặc DELETE đều được chuyển tiếp tới các follower, và mỗi follower phân tích cú pháp (parse) rồi thực thi câu lệnh SQL đó như thể nó đã được nhận từ một client.

Mặc dù điều này nghe có vẻ hợp lý, nhưng có nhiều cách khiến phương pháp replication này có thể đổ vỡ:

- Bất kỳ câu lệnh nào gọi đến một hàm không tất định (nondeterministic function), chẳng hạn như NOW() để lấy ngày và giờ hiện tại hoặc RAND() để lấy một số ngẫu nhiên, thì nhiều khả năng sẽ sinh ra một giá trị khác nhau trên mỗi replica.
- Nếu các câu lệnh sử dụng một cột tự động tăng (autoincrementing column), hoặc nếu chúng phụ thuộc vào dữ liệu đang tồn tại trong cơ sở dữ liệu (ví dụ, UPDATE … WHERE <điều kiện nào đó>), thì chúng phải được thực thi theo đúng cùng một thứ tự trên mỗi replica, nếu không chúng có thể tạo ra hiệu ứng khác nhau. Điều này có thể trở thành giới hạn khi có nhiều giao dịch (transaction) đang thực thi đồng thời (concurrently).
- Các câu lệnh có tác dụng phụ (side effects) (ví dụ, trigger, stored procedure, hàm do người dùng định nghĩa) có thể dẫn đến những tác dụng phụ khác nhau xảy ra trên mỗi replica, trừ khi các tác dụng phụ đó là hoàn toàn tất định (deterministic).

Có thể tìm cách khắc phục những vấn đề này — ví dụ, leader có thể thay thế bất kỳ lời gọi hàm không tất định nào bằng một giá trị trả về cố định khi câu lệnh được ghi vào log, để tất cả các follower đều nhận được cùng một giá trị. Tuy nhiên, vì có quá nhiều trường hợp biên (edge case), nên hiện nay các phương pháp replication khác thường được ưa chuộng hơn.

Statement-based replication đã được dùng trong MySQL trước phiên bản 5.1. Nó vẫn còn đôi khi được dùng đến ngày nay, vì nó khá gọn (compact), nhưng theo mặc định thì hiện nay MySQL chuyển sang dùng row-based replication (replication dựa trên hàng, sẽ bàn ngay sau đây) nếu có bất kỳ tính không tất định nào trong một câu lệnh. VoltDB dùng statement-based replication, và làm cho nó an toàn bằng cách yêu cầu các transaction phải tất định [15].

#### Write-ahead log (WAL) shipping (vận chuyển nhật ký ghi-trước)

Trong Chương 3 ta đã bàn về cách các storage engine (cơ chế lưu trữ) biểu diễn dữ liệu trên đĩa, và ta nhận thấy rằng thông thường mọi lần ghi đều được nối thêm (append) vào một nhật ký (log):

- Trong trường hợp của một storage engine có cấu trúc nhật ký (log-structured storage engine) (xem mục “SSTables and LSM-Trees” ở trang 76), nhật ký này chính là nơi lưu trữ chính. Các đoạn nhật ký (log segment) được nén (compact) và thu gom rác (garbage-collect) ở chế độ nền.
- Trong trường hợp của một B-tree (xem mục “B-Trees” ở trang 79), vốn ghi đè (overwrite) lên từng khối đĩa (disk block) riêng lẻ, mọi sửa đổi đều được ghi trước tiên vào một write-ahead log (nhật ký ghi-trước) để cho chỉ mục (index) có thể được khôi phục về một trạng thái nhất quán (consistent state) sau khi xảy ra sự cố sập (crash).

Trong cả hai trường hợp, nhật ký là một chuỗi byte chỉ-nối-thêm (append-only) chứa toàn bộ các lần ghi vào cơ sở dữ liệu. Ta có thể dùng chính cái nhật ký đó để xây dựng một replica trên một node khác: bên cạnh việc ghi nhật ký xuống đĩa, leader còn gửi nó qua mạng tới các follower của nó. Khi follower xử lý nhật ký này, nó xây dựng một bản sao của chính những cấu trúc dữ liệu y hệt như đã có trên leader.

Phương pháp replication này được dùng trong PostgreSQL và Oracle, cùng nhiều hệ khác [16]. Nhược điểm chính là nhật ký mô tả dữ liệu ở một mức rất thấp: một WAL chứa các chi tiết về việc những byte nào đã bị thay đổi trong những khối đĩa nào. Điều này khiến cho replication bị gắn kết chặt chẽ (closely coupled) với storage engine. Nếu cơ sở dữ liệu thay đổi định dạng lưu trữ (storage format) của nó từ phiên bản này sang phiên bản khác, thì thường là không thể chạy các phiên bản phần mềm cơ sở dữ liệu khác nhau trên leader và trên các follower.

Điều đó có vẻ như là một chi tiết hiện thực nhỏ nhặt, nhưng nó có thể có một tác động vận hành (operational impact) lớn. Nếu giao thức replication cho phép follower dùng một phiên bản phần mềm mới hơn so với leader, thì bạn có thể thực hiện một cuộc nâng cấp không-thời-gian-chết (zero-downtime upgrade) của phần mềm cơ sở dữ liệu bằng cách trước tiên nâng cấp các follower rồi sau đó thực hiện một failover (chuyển đổi dự phòng) để biến một trong các node đã được nâng cấp thành leader mới. Nếu giao thức replication không cho phép sự bất khớp phiên bản (version mismatch) này, như thường thấy ở WAL shipping, thì những cuộc nâng cấp như vậy đòi hỏi phải có thời gian chết (downtime).

#### Logical (row-based) log replication (replication nhật ký logic, dựa trên hàng)

Một phương án thay thế là dùng các định dạng nhật ký khác nhau cho replication và cho storage engine, điều này cho phép nhật ký replication được tách rời (decoupled) khỏi nội bộ (internals) của storage engine. Loại nhật ký replication này được gọi là một logical log (nhật ký logic), để phân biệt với cách biểu diễn dữ liệu (vật lý, physical) của storage engine.

Một logical log cho một cơ sở dữ liệu quan hệ thường là một chuỗi các bản ghi (record) mô tả các lần ghi vào các bảng của cơ sở dữ liệu ở mức độ chi tiết của một hàng (row):

- Đối với một hàng được chèn vào (inserted row), nhật ký chứa các giá trị mới của tất cả các cột.
- Đối với một hàng bị xóa (deleted row), nhật ký chứa đủ thông tin để nhận diện duy nhất (uniquely identify) cái hàng đã bị xóa. Thông thường đây sẽ là khóa chính (primary key), nhưng nếu trên bảng không có khóa chính, thì các giá trị cũ của tất cả các cột cần phải được ghi vào nhật ký.
- Đối với một hàng được cập nhật (updated row), nhật ký chứa đủ thông tin để nhận diện duy nhất cái hàng được cập nhật, và các giá trị mới của tất cả các cột (hoặc ít nhất là các giá trị mới của tất cả các cột đã thay đổi).

Một transaction sửa đổi nhiều hàng sẽ sinh ra nhiều bản ghi nhật ký như vậy, theo sau bởi một bản ghi cho biết rằng transaction đã được commit (xác nhận hoàn tất). Binlog của MySQL (khi được cấu hình để dùng row-based replication) sử dụng phương pháp này [17].

Vì một logical log được tách rời khỏi nội bộ của storage engine, nên nó có thể dễ dàng được giữ tương thích ngược (backward compatible) hơn, cho phép leader và follower chạy các phiên bản phần mềm cơ sở dữ liệu khác nhau, hoặc thậm chí các storage engine khác nhau.

Một định dạng logical log cũng dễ cho các ứng dụng bên ngoài phân tích cú pháp (parse) hơn. Khía cạnh này hữu ích nếu bạn muốn gửi nội dung của một cơ sở dữ liệu tới một hệ thống bên ngoài, chẳng hạn như một kho dữ liệu (data warehouse) để phân tích ngoại tuyến (offline analysis), hoặc để xây dựng các chỉ mục và bộ nhớ đệm (cache) tùy biến [18]. Kỹ thuật này được gọi là change data capture (bắt giữ thay đổi dữ liệu), và ta sẽ quay lại với nó trong Chương 11.

#### Trigger-based replication (replication dựa trên trigger)

Các phương pháp replication được mô tả từ đầu đến giờ đều được hiện thực bởi chính hệ thống cơ sở dữ liệu, mà không cần đến bất kỳ mã ứng dụng (application code) nào. Trong nhiều trường hợp, đó đúng là điều bạn muốn — nhưng có một số tình huống mà cần đến nhiều sự linh hoạt hơn. Ví dụ, nếu bạn chỉ muốn replicate một tập con (subset) của dữ liệu, hoặc muốn replicate từ một loại cơ sở dữ liệu này sang một loại khác, hoặc nếu bạn cần đến logic phân giải xung đột (conflict resolution) (xem mục “Handling Write Conflicts” ở trang 171), thì bạn có thể cần phải chuyển việc replication lên tầng ứng dụng (application layer).

Một số công cụ, chẳng hạn như Oracle GoldenGate [19], có thể làm cho các thay đổi dữ liệu trở nên khả dụng đối với một ứng dụng bằng cách đọc nhật ký của cơ sở dữ liệu. Một phương án thay thế là dùng các tính năng có sẵn trong nhiều cơ sở dữ liệu quan hệ: trigger và stored procedure.

Một trigger cho phép bạn đăng ký mã ứng dụng tùy biến mà được thực thi một cách tự động khi một thay đổi dữ liệu (write transaction — giao dịch ghi) xảy ra trong một hệ thống cơ sở dữ liệu. Trigger có cơ hội để ghi (log) thay đổi này vào một bảng riêng biệt, từ đó nó có thể được đọc bởi một tiến trình bên ngoài (external process). Tiến trình bên ngoài đó sau đó có thể áp dụng bất kỳ logic ứng dụng nào cần thiết và replicate thay đổi dữ liệu sang một hệ thống khác. Databus cho Oracle [20] và Bucardo cho Postgres [21] hoạt động theo cách này, chẳng hạn vậy.

Trigger-based replication thường có chi phí phụ trội (overhead) lớn hơn so với các phương pháp replication khác, và dễ gặp lỗi cũng như giới hạn hơn so với cơ chế replication tích hợp sẵn (built-in) của cơ sở dữ liệu. Tuy nhiên, dù vậy nó vẫn có thể hữu ích nhờ vào tính linh hoạt của nó.


## Problems with Replication Lag (Các vấn đề với Replication Lag)

Khả năng chịu đựng được sự cố của node (node failures) chỉ là một trong những lý do để muốn dùng replication. Như đã đề cập trong phần giới thiệu của Part II, các lý do khác là scalability (khả năng mở rộng — xử lý nhiều request hơn mức một máy đơn lẻ có thể đảm đương) và latency (độ trễ — đặt các replica gần với người dùng hơn về mặt địa lý).

Replication dựa trên leader (leader-based replication) yêu cầu mọi thao tác ghi (write) phải đi qua một node duy nhất, nhưng các truy vấn chỉ đọc (read-only queries) có thể đi tới bất kỳ replica nào. Đối với các workload (khối lượng công việc) chủ yếu gồm các thao tác đọc và chỉ có một tỷ lệ nhỏ thao tác ghi (một mô hình phổ biến trên web), có một lựa chọn hấp dẫn: tạo ra nhiều follower, và phân phối các request đọc trên các follower đó. Cách này loại bỏ tải khỏi leader và cho phép các request đọc được phục vụ bởi các replica ở gần.

Trong kiến trúc mở rộng đọc (read-scaling architecture) này, bạn có thể tăng năng lực phục vụ các request chỉ đọc một cách đơn giản bằng cách thêm nhiều follower hơn. Tuy nhiên, cách tiếp cận này trên thực tế chỉ khả thi với replication bất đồng bộ (asynchronous replication) — nếu bạn thử replicate một cách đồng bộ (synchronous) tới tất cả các follower, thì một sự cố của một node đơn lẻ hoặc một sự cố mạng (network outage) sẽ khiến toàn bộ hệ thống không thể ghi được. Và bạn càng có nhiều node thì khả năng một trong số chúng bị hỏng càng cao, nên một cấu hình hoàn toàn đồng bộ (fully synchronous) sẽ rất kém tin cậy.

Thật không may, nếu một ứng dụng đọc từ một follower bất đồng bộ (asynchronous follower), nó có thể nhìn thấy thông tin lỗi thời (outdated) nếu follower đó đã bị tụt lại phía sau. Điều này dẫn đến những sự không nhất quán (inconsistencies) rõ rệt trong cơ sở dữ liệu: nếu bạn chạy cùng một truy vấn trên leader và trên một follower vào cùng một thời điểm, bạn có thể nhận được những kết quả khác nhau, bởi vì không phải mọi thao tác ghi đều đã được phản ánh trên follower. Sự không nhất quán này chỉ là một trạng thái tạm thời — nếu bạn ngừng ghi vào cơ sở dữ liệu và chờ một lúc, các follower rốt cuộc sẽ bắt kịp và trở nên nhất quán với leader. Vì lý do đó, hiệu ứng này được gọi là eventual consistency (nhất quán cuối cùng — tức là cuối cùng rồi cũng nhất quán) [22, 23].[^iii]

Thuật ngữ "eventually" (cuối cùng) cố tình được dùng một cách mơ hồ: nói chung, không có giới hạn nào cho mức độ mà một replica có thể bị tụt lại phía sau. Trong hoạt động bình thường, độ trễ giữa thời điểm một thao tác ghi xảy ra trên leader và thời điểm nó được phản ánh trên một follower — tức là replication lag (độ trễ replication) — có thể chỉ là một phần nhỏ của một giây, và không đáng kể trong thực tế. Tuy nhiên, nếu hệ thống đang hoạt động gần mức năng lực tối đa hoặc nếu có một vấn đề trong mạng, độ trễ có thể dễ dàng tăng lên đến vài giây hoặc thậm chí vài phút.

Khi độ trễ lớn đến vậy, những sự không nhất quán mà nó gây ra không chỉ là một vấn đề lý thuyết mà là một vấn đề thực sự đối với các ứng dụng. Trong mục này, chúng ta sẽ làm nổi bật ba ví dụ về những vấn đề có khả năng xảy ra khi có replication lag, và phác thảo một số cách tiếp cận để giải quyết chúng.

### Reading Your Own Writes (Đọc lại những gì chính bạn vừa ghi)

Nhiều ứng dụng cho phép người dùng gửi (submit) một số dữ liệu nào đó rồi sau đó xem lại những gì họ đã gửi. Đây có thể là một bản ghi (record) trong cơ sở dữ liệu khách hàng, hoặc một bình luận (comment) trên một luồng thảo luận (discussion thread), hoặc một thứ gì đó đại loại như vậy. Khi dữ liệu mới được gửi đi, nó phải được gửi tới leader, nhưng khi người dùng xem dữ liệu, nó có thể được đọc từ một follower. Điều này đặc biệt thích hợp nếu dữ liệu được xem thường xuyên nhưng chỉ thỉnh thoảng mới được ghi.

Với replication bất đồng bộ, có một vấn đề, được minh họa trong Figure 5-3: nếu người dùng xem dữ liệu ngay sau khi thực hiện một thao tác ghi, dữ liệu mới có thể vẫn chưa kịp đến replica. Đối với người dùng, có vẻ như dữ liệu họ vừa gửi đã bị mất, vì vậy họ sẽ không hài lòng — điều này hoàn toàn dễ hiểu.

_(Hình 5-3: Một người dùng thực hiện một thao tác ghi (write) đi tới leader, sau đó thực hiện một thao tác đọc (read) lại bị định tuyến tới một follower đang ở trạng thái cũ — stale replica — và do đó không thấy được dữ liệu vừa ghi.)_

**Figure 5-3.** Một người dùng thực hiện một thao tác ghi, theo sau là một thao tác đọc từ một replica cũ (stale replica). Để ngăn chặn sự bất thường (anomaly) này, chúng ta cần read-after-write consistency.

Trong tình huống này, chúng ta cần read-after-write consistency (nhất quán đọc-sau-khi-ghi), còn được gọi là read-your-writes consistency (nhất quán đọc-lại-những-gì-mình-ghi) [24]. Đây là một sự bảo đảm rằng nếu người dùng tải lại trang, họ sẽ luôn luôn nhìn thấy bất kỳ cập nhật nào mà chính họ đã gửi. Nó không đưa ra lời hứa hẹn nào về những người dùng khác: các cập nhật của những người dùng khác có thể chưa hiển thị cho đến một thời điểm muộn hơn nào đó. Tuy nhiên, nó trấn an người dùng rằng dữ liệu nhập vào của chính họ đã được lưu lại một cách chính xác.

Làm thế nào chúng ta có thể triển khai read-after-write consistency trong một hệ thống dùng replication dựa trên leader? Có nhiều kỹ thuật khả thi khác nhau. Kể ra một vài kỹ thuật:

- Khi đọc một thứ gì đó mà người dùng có thể đã sửa đổi, hãy đọc nó từ leader; nếu không thì đọc nó từ một follower. Điều này đòi hỏi bạn phải có cách nào đó để biết liệu một thứ có thể đã bị sửa đổi hay chưa, mà không cần thực sự truy vấn nó. Ví dụ, thông tin hồ sơ người dùng (user profile) trên một mạng xã hội thông thường chỉ có thể được chỉnh sửa bởi chủ sở hữu của hồ sơ đó, chứ không phải bởi bất kỳ ai khác. Do vậy, một quy tắc đơn giản là: luôn luôn đọc hồ sơ của chính người dùng từ leader, và đọc hồ sơ của bất kỳ người dùng nào khác từ một follower.

- Nếu phần lớn mọi thứ trong ứng dụng đều có khả năng được người dùng chỉnh sửa, thì cách tiếp cận đó sẽ không hiệu quả, vì phần lớn mọi thứ sẽ phải được đọc từ leader (làm mất đi lợi ích của việc mở rộng đọc). Trong trường hợp đó, có thể dùng những tiêu chí khác để quyết định liệu có nên đọc từ leader hay không. Ví dụ, bạn có thể theo dõi thời điểm của lần cập nhật gần nhất và, trong vòng một phút sau lần cập nhật gần nhất, thực hiện tất cả các thao tác đọc từ leader. Bạn cũng có thể giám sát replication lag trên các follower và ngăn không cho truy vấn trên bất kỳ follower nào tụt lại sau leader hơn một phút.

- Client (máy khách) có thể ghi nhớ timestamp (dấu thời gian) của thao tác ghi gần nhất của nó — khi đó hệ thống có thể đảm bảo rằng replica phục vụ bất kỳ thao tác đọc nào cho người dùng đó đều phản ánh các cập nhật ít nhất cho đến timestamp đó. Nếu một replica chưa được cập nhật đủ mức, thì hoặc thao tác đọc có thể được xử lý bởi một replica khác, hoặc truy vấn có thể chờ cho đến khi replica đã bắt kịp. Timestamp này có thể là một logical timestamp (dấu thời gian luận lý — một thứ gì đó cho biết thứ tự của các thao tác ghi, chẳng hạn như log sequence number — số thứ tự trong log) hoặc đồng hồ hệ thống thực tế (system clock) (trong trường hợp này, việc đồng bộ hóa đồng hồ — clock synchronization — trở nên cực kỳ quan trọng; xem "Unreliable Clocks" ở trang 287).

- Nếu các replica của bạn được phân tán trên nhiều datacenter (trung tâm dữ liệu) (để ở gần người dùng về mặt địa lý hoặc để tăng tính sẵn sàng — availability), thì có thêm sự phức tạp. Bất kỳ request nào cần được phục vụ bởi leader đều phải được định tuyến tới datacenter chứa leader.

Một sự phức tạp khác nảy sinh khi cùng một người dùng đang truy cập dịch vụ của bạn từ nhiều thiết bị, ví dụ một trình duyệt web trên máy tính để bàn (desktop) và một ứng dụng di động (mobile app). Trong trường hợp này, bạn có thể muốn cung cấp cross-device read-after-write consistency (nhất quán đọc-sau-khi-ghi xuyên thiết bị): nếu người dùng nhập một số thông tin trên một thiết bị rồi sau đó xem nó trên một thiết bị khác, họ phải nhìn thấy thông tin mà họ vừa nhập.

Trong trường hợp này, có một số vấn đề bổ sung cần cân nhắc:

- Các cách tiếp cận đòi hỏi phải ghi nhớ timestamp của lần cập nhật gần nhất của người dùng trở nên khó khăn hơn, bởi vì đoạn mã đang chạy trên một thiết bị không biết những cập nhật nào đã xảy ra trên thiết bị kia. Metadata (siêu dữ liệu) này sẽ cần được tập trung hóa (centralized).

- Nếu các replica của bạn được phân tán trên các datacenter khác nhau, thì không có gì bảo đảm rằng các kết nối từ các thiết bị khác nhau sẽ được định tuyến tới cùng một datacenter. (Ví dụ, nếu máy tính để bàn của người dùng dùng kết nối băng thông rộng tại nhà còn thiết bị di động của họ dùng mạng dữ liệu di động — cellular data network — thì tuyến mạng của các thiết bị có thể hoàn toàn khác nhau.) Nếu cách tiếp cận của bạn yêu cầu đọc từ leader, trước hết bạn có thể cần định tuyến các request từ tất cả các thiết bị của một người dùng tới cùng một datacenter.

[^iii]: Thuật ngữ eventual consistency được Douglas Terry và cộng sự đặt ra [24], được Werner Vogels [22] phổ biến rộng rãi, và đã trở thành khẩu hiệu chiến đấu của nhiều dự án NoSQL. Tuy nhiên, không chỉ các cơ sở dữ liệu NoSQL mới có tính eventually consistent: các follower trong một cơ sở dữ liệu quan hệ (relational database) được replicate một cách bất đồng bộ cũng có cùng những đặc tính như vậy.


### Monotonic Reads

Ví dụ thứ hai của chúng ta về một bất thường có thể xảy ra khi đọc từ các follower bất đồng bộ là người dùng có thể nhìn thấy mọi thứ chuyển động lùi lại trong thời gian.

Điều này có thể xảy ra nếu một người dùng thực hiện nhiều lần đọc từ các replica (bản sao) khác nhau. Ví dụ, _(Hình 5-4: người dùng 2345 thực hiện cùng một truy vấn hai lần, lần đầu tới follower có lag nhỏ, lần sau tới follower có lag lớn hơn)_ cho thấy người dùng 2345 thực hiện cùng một truy vấn hai lần, lần đầu tới một follower có lag nhỏ, sau đó tới một follower có lag lớn hơn. (Tình huống này khá dễ xảy ra nếu người dùng làm mới (refresh) một trang web, và mỗi yêu cầu được định tuyến tới một máy chủ ngẫu nhiên.) Truy vấn đầu tiên trả về một bình luận vừa được người dùng 1234 thêm vào gần đây, nhưng truy vấn thứ hai không trả về gì cả vì follower bị lag chưa nhận được lần ghi (write) đó. Trên thực tế, truy vấn thứ hai đang quan sát hệ thống tại một thời điểm sớm hơn so với truy vấn đầu tiên. Điều này sẽ không quá tệ nếu truy vấn đầu tiên không trả về gì cả, bởi vì người dùng 2345 có lẽ sẽ không biết rằng người dùng 1234 vừa mới thêm một bình luận. Tuy nhiên, sẽ rất khó hiểu đối với người dùng 2345 nếu họ thấy bình luận của người dùng 1234 xuất hiện trước, rồi sau đó lại thấy nó biến mất.

_(Hình 5-4: Một người dùng đọc từ một replica mới trước, rồi sau đó đọc từ một replica cũ. Thời gian dường như đi lùi lại.)_

**Hình 5-4.** Một người dùng đọc từ một replica mới (fresh) trước, sau đó đọc từ một replica cũ (stale). Thời gian dường như đi lùi lại. Để ngăn chặn bất thường này, chúng ta cần monotonic reads (đọc đơn điệu).

Monotonic reads (đọc đơn điệu) [23] là một bảo đảm rằng loại bất thường này không xảy ra. Đó là một bảo đảm yếu hơn so với strong consistency (nhất quán mạnh), nhưng là một bảo đảm mạnh hơn so với eventual consistency (nhất quán cuối cùng). Khi bạn đọc dữ liệu, bạn có thể nhìn thấy một giá trị cũ; monotonic reads chỉ có nghĩa là nếu một người dùng thực hiện nhiều lần đọc theo trình tự, họ sẽ không nhìn thấy thời gian đi lùi lại — tức là, họ sẽ không đọc được dữ liệu cũ hơn sau khi trước đó đã đọc được dữ liệu mới hơn.

Một cách để đạt được monotonic reads là đảm bảo rằng mỗi người dùng luôn thực hiện các lần đọc của mình từ cùng một replica (những người dùng khác nhau có thể đọc từ các replica khác nhau). Ví dụ, replica có thể được chọn dựa trên hash của ID người dùng, thay vì chọn ngẫu nhiên. Tuy nhiên, nếu replica đó bị lỗi (fail), các truy vấn của người dùng sẽ cần được định tuyến lại tới một replica khác.

### Consistent Prefix Reads

Ví dụ thứ ba của chúng ta về các bất thường do replication lag liên quan đến việc vi phạm tính nhân quả (causality). Hãy tưởng tượng đoạn đối thoại ngắn sau giữa ông Poons và bà Cake:

Mr. Poons (Ông Poons)
Bà có thể nhìn thấy bao xa vào tương lai vậy, bà Cake?

Mrs. Cake (Bà Cake)
Thường thì khoảng mười giây, ông Poons ạ.

Có một sự phụ thuộc nhân quả (causal dependency) giữa hai câu nói đó: bà Cake nghe được câu hỏi của ông Poons và trả lời nó.

Bây giờ, hãy tưởng tượng một người thứ ba đang lắng nghe cuộc trò chuyện này thông qua các follower. Những điều bà Cake nói đi qua một follower có lag nhỏ, nhưng những điều ông Poons nói lại có replication lag lớn hơn (xem Hình 5-5). Người quan sát này sẽ nghe thấy như sau:

Mrs. Cake (Bà Cake)
Thường thì khoảng mười giây, ông Poons ạ.

Mr. Poons (Ông Poons)
Bà có thể nhìn thấy bao xa vào tương lai vậy, bà Cake?

Đối với người quan sát, trông như thể bà Cake đang trả lời câu hỏi trước cả khi ông Poons thậm chí còn chưa hỏi. Những năng lực ngoại cảm như vậy thật ấn tượng, nhưng cũng rất khó hiểu [25].

_(Hình 5-5: Nếu một số partition được sao chép chậm hơn các partition khác, người quan sát có thể nhìn thấy câu trả lời trước khi nhìn thấy câu hỏi.)_

**Hình 5-5.** Nếu một số partition được replicate (sao chép) chậm hơn các partition khác, người quan sát có thể nhìn thấy câu trả lời trước khi họ nhìn thấy câu hỏi.

Ngăn chặn loại bất thường này đòi hỏi một loại bảo đảm khác: consistent prefix reads (đọc tiền tố nhất quán) [23]. Bảo đảm này nói rằng nếu một chuỗi các lần ghi (writes) xảy ra theo một thứ tự nhất định, thì bất kỳ ai đọc những lần ghi đó sẽ thấy chúng xuất hiện theo cùng thứ tự.

Đây là một vấn đề đặc thù trong các cơ sở dữ liệu được phân vùng (partitioned, hay sharded), mà chúng ta sẽ thảo luận trong Chương 6. Nếu cơ sở dữ liệu luôn áp dụng các lần ghi theo cùng một thứ tự, thì các lần đọc luôn nhìn thấy một tiền tố nhất quán (consistent prefix), nên bất thường này không thể xảy ra. Tuy nhiên, trong nhiều cơ sở dữ liệu phân tán, các partition khác nhau hoạt động độc lập, nên không có một thứ tự toàn cục (global ordering) cho các lần ghi: khi một người dùng đọc từ cơ sở dữ liệu, họ có thể nhìn thấy một số phần của cơ sở dữ liệu ở trạng thái cũ hơn và một số phần ở trạng thái mới hơn.

Một giải pháp là đảm bảo rằng bất kỳ lần ghi nào có liên quan nhân quả với nhau đều được ghi vào cùng một partition — nhưng trong một số ứng dụng, điều đó không thể thực hiện một cách hiệu quả. Cũng có những thuật toán theo dõi một cách tường minh các phụ thuộc nhân quả (causal dependencies), một chủ đề mà chúng ta sẽ quay lại trong mục “Quan hệ ‘happens-before’ và tính đồng thời (concurrency)” ở trang 186.

### Solutions for Replication Lag

Khi làm việc với một hệ thống eventually consistent (nhất quán cuối cùng), thật đáng để suy nghĩ về việc ứng dụng sẽ hành xử như thế nào nếu replication lag tăng lên tới vài phút hoặc thậm chí vài giờ. Nếu câu trả lời là “không vấn đề gì,” thì thật tuyệt. Tuy nhiên, nếu kết quả là một trải nghiệm tồi tệ cho người dùng, thì điều quan trọng là phải thiết kế hệ thống để cung cấp một bảo đảm mạnh hơn, chẳng hạn như read-after-write (đọc sau khi ghi). Giả vờ rằng việc replication là synchronous (đồng bộ) trong khi thực tế nó là asynchronous (bất đồng bộ) là công thức dẫn đến những rắc rối về sau.

Như đã thảo luận trước đó, có những cách để một ứng dụng có thể cung cấp một bảo đảm mạnh hơn so với cơ sở dữ liệu nền tảng — ví dụ, bằng cách thực hiện một số loại đọc nhất định trên leader. Tuy nhiên, việc xử lý các vấn đề này trong code ứng dụng là phức tạp và dễ mắc lỗi.

Sẽ tốt hơn nếu các lập trình viên ứng dụng không phải lo lắng về những vấn đề tinh vi của replication và có thể chỉ cần tin tưởng cơ sở dữ liệu của họ sẽ “làm điều đúng đắn.” Đây là lý do tại sao transactions (giao dịch) tồn tại: chúng là một cách để cơ sở dữ liệu cung cấp những bảo đảm mạnh hơn, nhờ đó ứng dụng có thể đơn giản hơn.

Các transaction trên một node đơn (single-node transactions) đã tồn tại từ lâu. Tuy nhiên, trong quá trình chuyển dịch sang các cơ sở dữ liệu phân tán (được replicate và partition), nhiều hệ thống đã từ bỏ chúng, viện lý do rằng transaction quá tốn kém về mặt hiệu năng và tính sẵn sàng (availability), và khẳng định rằng eventual consistency là điều không thể tránh khỏi trong một hệ thống có khả năng mở rộng (scalable). Có một phần sự thật trong tuyên bố đó, nhưng nó quá đơn giản hóa vấn đề, và chúng ta sẽ phát triển một góc nhìn nhiều sắc thái hơn trong suốt phần còn lại của cuốn sách này. Chúng ta sẽ quay lại chủ đề transaction trong Chương 7 và 9, và chúng ta sẽ thảo luận về một số cơ chế thay thế trong Phần III.


## Multi-Leader Replication (Sao chép đa Leader)

Cho đến lúc này trong chương, chúng ta mới chỉ xem xét các kiến trúc sao chép sử dụng một leader duy nhất. Mặc dù đó là một cách tiếp cận phổ biến, vẫn có những phương án thay thế thú vị.

Sao chép dựa trên leader (leader-based replication) có một nhược điểm lớn: chỉ có một leader duy nhất, và mọi thao tác ghi (write) đều phải đi qua nó.[^4] Nếu vì bất kỳ lý do gì mà bạn không thể kết nối tới leader — ví dụ do mạng giữa bạn và leader bị gián đoạn — thì bạn không thể ghi vào cơ sở dữ liệu.

Một sự mở rộng tự nhiên của mô hình sao chép dựa trên leader là cho phép nhiều hơn một node được chấp nhận các thao tác ghi. Việc sao chép (replication) vẫn diễn ra theo cùng một cách: mỗi node xử lý một thao tác ghi phải chuyển tiếp thay đổi dữ liệu đó tới tất cả các node khác. Chúng ta gọi đây là cấu hình multi-leader (đa leader, còn được gọi là sao chép master–master hoặc active/active). Trong thiết lập này, mỗi leader đồng thời đóng vai trò là follower đối với các leader khác.

### Use Cases for Multi-Leader Replication (Các trường hợp sử dụng cho Sao chép đa Leader)

Hiếm khi việc sử dụng một thiết lập multi-leader bên trong một datacenter (trung tâm dữ liệu) đơn lẻ là hợp lý, bởi vì lợi ích hiếm khi vượt trội hơn so với độ phức tạp tăng thêm. Tuy nhiên, có một số tình huống trong đó cấu hình này là hợp lý.

#### Multi-datacenter operation (Vận hành đa datacenter)

Hãy tưởng tượng bạn có một cơ sở dữ liệu với các replica (bản sao) nằm ở nhiều datacenter khác nhau (có lẽ để bạn có thể chịu đựng được sự cố của toàn bộ một datacenter, hoặc có lẽ để ở gần người dùng của bạn hơn). Với một thiết lập sao chép dựa trên leader thông thường, leader phải nằm ở một trong các datacenter, và mọi thao tác ghi đều phải đi qua datacenter đó.

Trong một cấu hình multi-leader, bạn có thể có một leader ở mỗi datacenter. Hình 5-6 cho thấy kiến trúc này có thể trông như thế nào. Bên trong mỗi datacenter, sao chép leader–follower thông thường được sử dụng; còn giữa các datacenter, leader của mỗi datacenter sao chép các thay đổi của nó tới các leader ở những datacenter khác.

_(Hình 5-6: Sao chép đa leader (multi-leader) trải rộng trên nhiều datacenter. Mỗi datacenter có một leader riêng nhận các thao tác ghi từ người dùng và thực hiện sao chép leader–follower nội bộ tới các follower của nó; giữa các datacenter, các leader sao chép thay đổi cho nhau, kèm theo bước "conflict resolution" (giải quyết xung đột) khi cùng một dữ liệu bị sửa đổi đồng thời ở các datacenter khác nhau.)_

**Hình 5-6. Sao chép đa leader (multi-leader) trải rộng trên nhiều datacenter.**

Hãy so sánh xem các cấu hình single-leader (một leader) và multi-leader (đa leader) hoạt động ra sao trong một triển khai đa datacenter:

Hiệu năng (Performance)
: Trong một cấu hình single-leader, mọi thao tác ghi đều phải đi qua internet tới datacenter chứa leader. Điều này có thể làm tăng đáng kể độ trễ (latency) cho các thao tác ghi và có thể đi ngược lại mục đích ban đầu của việc có nhiều datacenter. Trong một cấu hình multi-leader, mọi thao tác ghi có thể được xử lý tại datacenter cục bộ và được sao chép một cách bất đồng bộ (asynchronously) tới các datacenter khác. Nhờ đó, độ trễ mạng giữa các datacenter (inter-datacenter network delay) được ẩn đi khỏi người dùng, điều này có nghĩa là hiệu năng cảm nhận được (perceived performance) có thể tốt hơn.

Khả năng chịu lỗi khi datacenter ngừng hoạt động (Tolerance of datacenter outages)
: Trong một cấu hình single-leader, nếu datacenter chứa leader gặp sự cố, quá trình failover (chuyển đổi dự phòng) có thể thăng cấp một follower ở datacenter khác lên làm leader. Trong một cấu hình multi-leader, mỗi datacenter có thể tiếp tục vận hành độc lập với những datacenter khác, và việc sao chép sẽ bắt kịp (catch up) khi datacenter bị lỗi quay trở lại trực tuyến.

Khả năng chịu các vấn đề về mạng (Tolerance of network problems)
: Lưu lượng giữa các datacenter thường đi qua internet công cộng, vốn có thể kém tin cậy hơn mạng cục bộ bên trong một datacenter. Một cấu hình single-leader rất nhạy cảm với các vấn đề trên đường truyền liên-datacenter này, bởi vì các thao tác ghi được thực hiện một cách đồng bộ (synchronously) qua đường truyền đó. Một cấu hình multi-leader với sao chép bất đồng bộ (asynchronous replication) thường có thể chịu đựng các vấn đề về mạng tốt hơn: một sự gián đoạn mạng tạm thời không ngăn cản việc các thao tác ghi được xử lý.

Một số cơ sở dữ liệu hỗ trợ cấu hình multi-leader theo mặc định, nhưng nó cũng thường được hiện thực bằng các công cụ bên ngoài, chẳng hạn như Tungsten Replicator cho MySQL [26], BDR cho PostgreSQL [27], và GoldenGate cho Oracle [19].

Mặc dù sao chép multi-leader có những ưu điểm, nó cũng có một nhược điểm lớn: cùng một dữ liệu có thể bị sửa đổi đồng thời (concurrently) ở hai datacenter khác nhau, và những xung đột ghi (write conflicts) đó phải được giải quyết (được biểu thị là "conflict resolution" trong Hình 5-6). Chúng ta sẽ thảo luận vấn đề này trong mục "Handling Write Conflicts" (Xử lý các xung đột ghi) ở trang 171.

Vì sao chép multi-leader là một tính năng được "chắp vá thêm về sau" (retrofitted) trong nhiều cơ sở dữ liệu, nên thường có những cạm bẫy cấu hình tinh vi và những tương tác bất ngờ với các tính năng khác của cơ sở dữ liệu. Ví dụ, các khóa tự tăng (autoincrementing keys), các trigger và các ràng buộc toàn vẹn (integrity constraints) có thể gây ra vấn đề. Vì lý do này, sao chép multi-leader thường bị coi là vùng đất nguy hiểm nên tránh nếu có thể [28].

#### Clients with offline operation (Client với hoạt động ngoại tuyến)

Một tình huống khác mà sao chép multi-leader là phù hợp, đó là khi bạn có một ứng dụng cần tiếp tục hoạt động trong khi nó bị ngắt kết nối với internet.

Ví dụ, hãy xét các ứng dụng lịch (calendar app) trên điện thoại di động, laptop và các thiết bị khác của bạn. Bạn cần có khả năng xem các cuộc họp của mình (thực hiện các yêu cầu đọc — read requests) và nhập các cuộc họp mới (thực hiện các yêu cầu ghi — write requests) vào bất kỳ lúc nào, bất kể thiết bị của bạn hiện có kết nối internet hay không. Nếu bạn thực hiện bất kỳ thay đổi nào khi đang ngoại tuyến (offline), chúng cần được đồng bộ (synced) với một máy chủ và với các thiết bị khác của bạn vào lần tiếp theo thiết bị trực tuyến.

Trong trường hợp này, mỗi thiết bị có một cơ sở dữ liệu cục bộ đóng vai trò là leader (nó chấp nhận các yêu cầu ghi), và có một tiến trình sao chép multi-leader bất đồng bộ (sync) giữa các replica của lịch của bạn trên tất cả các thiết bị. Độ trễ sao chép (replication lag) có thể là hàng giờ hoặc thậm chí hàng ngày, tùy thuộc vào khi nào bạn có internet để truy cập.

Từ góc độ kiến trúc, thiết lập này về cơ bản giống với sao chép multi-leader giữa các datacenter, được đẩy tới mức cực đoan: mỗi thiết bị là một "datacenter", và kết nối mạng giữa chúng cực kỳ không tin cậy. Như lịch sử phong phú của những lần triển khai đồng bộ lịch bị hỏng đã cho thấy, sao chép multi-leader là một thứ khó làm cho đúng.

Có những công cụ nhắm tới việc làm cho loại cấu hình multi-leader này dễ dàng hơn. Ví dụ, CouchDB được thiết kế cho chế độ vận hành này [29].

#### Collaborative editing (Soạn thảo cộng tác)

Các ứng dụng soạn thảo cộng tác theo thời gian thực (real-time collaborative editing) cho phép nhiều người cùng chỉnh sửa một tài liệu cùng một lúc. Ví dụ, Etherpad [30] và Google Docs [31] cho phép nhiều người đồng thời (concurrently) chỉnh sửa một tài liệu văn bản hoặc một bảng tính (thuật toán cho việc này được thảo luận ngắn gọn trong mục "Automatic Conflict Resolution" — Giải quyết xung đột tự động — ở trang 174).

Chúng ta thường không nghĩ về soạn thảo cộng tác như một bài toán sao chép cơ sở dữ liệu, nhưng nó có rất nhiều điểm chung với trường hợp sử dụng soạn thảo ngoại tuyến (offline editing) đã được đề cập ở trên. Khi một người dùng chỉnh sửa một tài liệu, các thay đổi được áp dụng ngay lập tức vào replica cục bộ của họ (trạng thái của tài liệu trong trình duyệt web hoặc ứng dụng client của họ) và được sao chép một cách bất đồng bộ tới máy chủ cùng bất kỳ người dùng nào khác đang chỉnh sửa cùng tài liệu đó.

Nếu bạn muốn đảm bảo rằng sẽ không có xung đột chỉnh sửa nào, ứng dụng phải lấy được một khóa (lock) trên tài liệu trước khi một người dùng có thể chỉnh sửa nó. Nếu một người dùng khác muốn chỉnh sửa cùng tài liệu đó, trước tiên họ phải chờ cho đến khi người dùng đầu tiên đã commit (xác nhận ghi) các thay đổi của mình và giải phóng khóa. Mô hình cộng tác này tương đương với sao chép single-leader có kèm các giao dịch (transactions) trên leader.

Tuy nhiên, để cộng tác nhanh hơn, bạn có thể muốn làm cho đơn vị thay đổi trở nên rất nhỏ (ví dụ, một lần gõ phím duy nhất) và tránh việc khóa. Cách tiếp cận này cho phép nhiều người dùng chỉnh sửa đồng thời, nhưng nó cũng mang theo tất cả những thách thức của sao chép multi-leader, bao gồm cả việc đòi hỏi phải giải quyết xung đột (conflict resolution) [32].

[^4]: Nếu cơ sở dữ liệu được phân vùng (partitioned — xem Chương 6), mỗi partition (phân vùng) có một leader. Các partition khác nhau có thể có leader của chúng nằm trên các node khác nhau, nhưng dù vậy mỗi partition vẫn phải có một node leader.


### Handling Write Conflicts (Xử lý xung đột ghi)

Vấn đề lớn nhất của multi-leader replication là **write conflict** (xung đột ghi) có thể xảy ra, đồng nghĩa là cần phải có **conflict resolution** (giải quyết xung đột).

Ví dụ, hãy xem xét một trang wiki đang được hai người dùng chỉnh sửa đồng thời, như minh họa trong Hình 5-7. Người dùng 1 đổi tiêu đề trang từ A thành B, và người dùng 2 cùng lúc đổi tiêu đề từ A thành C. Thay đổi của mỗi người dùng được áp dụng thành công vào leader cục bộ (local leader) của họ. Tuy nhiên, khi các thay đổi được replicate một cách asynchronous (bất đồng bộ), một xung đột bị phát hiện [33]. Vấn đề này không xảy ra trong một database single-leader.

_(Hình 5-7: Một write conflict gây ra bởi hai leader cùng lúc cập nhật cùng một bản ghi.)_

**Figure 5-7. Một write conflict gây ra bởi hai leader đồng thời cập nhật cùng một bản ghi (record).**

#### Synchronous versus asynchronous conflict detection (Phát hiện xung đột đồng bộ so với bất đồng bộ)

Trong một database single-leader, người ghi thứ hai sẽ hoặc là bị chặn (block) và chờ thao tác ghi thứ nhất hoàn tất, hoặc là hủy bỏ (abort) transaction ghi thứ hai, buộc người dùng phải thử lại thao tác ghi. Mặt khác, trong một thiết lập multi-leader, cả hai thao tác ghi đều thành công, và xung đột chỉ được phát hiện một cách asynchronous tại một thời điểm muộn hơn nào đó. Vào thời điểm đó, có thể đã quá muộn để yêu cầu người dùng giải quyết xung đột.

Về nguyên tắc, bạn có thể làm cho việc phát hiện xung đột trở nên synchronous (đồng bộ)—tức là, chờ cho thao tác ghi được replicate đến tất cả các replica trước khi báo cho người dùng biết rằng thao tác ghi đã thành công. Tuy nhiên, làm như vậy thì bạn sẽ đánh mất ưu điểm chính của multi-leader replication: cho phép mỗi replica chấp nhận các thao tác ghi một cách độc lập. Nếu bạn muốn phát hiện xung đột synchronous, thì cũng chẳng khác gì việc bạn cứ dùng luôn single-leader replication.

#### Conflict avoidance (Tránh xung đột)

Chiến lược đơn giản nhất để đối phó với xung đột là tránh chúng: nếu ứng dụng có thể đảm bảo rằng tất cả các thao tác ghi cho một bản ghi cụ thể đều đi qua cùng một leader, thì xung đột không thể xảy ra. Vì nhiều cách triển khai multi-leader replication xử lý xung đột khá kém, nên tránh xung đột là một cách tiếp cận thường được khuyến nghị [34].

Ví dụ, trong một ứng dụng nơi người dùng có thể chỉnh sửa dữ liệu của chính họ, bạn có thể đảm bảo rằng các yêu cầu từ một người dùng cụ thể luôn được định tuyến (route) đến cùng một datacenter và sử dụng leader trong datacenter đó để đọc và ghi. Những người dùng khác nhau có thể có những datacenter "nhà" (home) khác nhau (có lẽ được chọn dựa trên mức độ gần về mặt địa lý với người dùng), nhưng từ góc nhìn của bất kỳ một người dùng nào, cấu hình về cơ bản là single-leader.

Tuy nhiên, đôi khi bạn có thể muốn thay đổi leader được chỉ định cho một bản ghi—có lẽ vì một datacenter đã hỏng và bạn cần định tuyến lại lưu lượng (traffic) sang một datacenter khác, hoặc có lẽ vì một người dùng đã di chuyển đến một địa điểm khác và bây giờ ở gần một datacenter khác hơn. Trong tình huống này, việc tránh xung đột bị phá vỡ, và bạn phải đối phó với khả năng xảy ra các thao tác ghi concurrent (đồng thời) trên các leader khác nhau.

#### Converging toward a consistent state (Hội tụ về một trạng thái nhất quán)

Một database single-leader áp dụng các thao tác ghi theo thứ tự tuần tự (sequential order): nếu có nhiều cập nhật cho cùng một trường (field), thì thao tác ghi cuối cùng quyết định giá trị cuối cùng của trường đó.

Trong một cấu hình multi-leader, không có thứ tự ghi nào được xác định, vì vậy không rõ giá trị cuối cùng nên là gì. Trong Hình 5-7, tại leader 1 tiêu đề được cập nhật trước thành B rồi sau đó thành C; tại leader 2 nó được cập nhật trước thành C rồi sau đó thành B. Không thứ tự nào "đúng hơn" thứ tự kia.

Nếu mỗi replica chỉ đơn giản áp dụng các thao tác ghi theo thứ tự mà nó nhìn thấy chúng, database sẽ rơi vào một trạng thái không nhất quán (inconsistent state): giá trị cuối cùng sẽ là C tại leader 1 và B tại leader 2. Điều đó là không thể chấp nhận được—mọi cơ chế replication đều phải đảm bảo rằng dữ liệu cuối cùng (eventually) là giống nhau trong tất cả các replica. Do đó, database phải giải quyết xung đột theo một cách hội tụ (convergent), nghĩa là tất cả các replica phải đạt đến cùng một giá trị cuối cùng khi tất cả các thay đổi đã được replicate.

Có nhiều cách khác nhau để đạt được conflict resolution hội tụ (convergent conflict resolution):

- Gán cho mỗi thao tác ghi một ID duy nhất (ví dụ, một timestamp, một số ngẫu nhiên dài, một UUID, hoặc một hash của key và value), chọn thao tác ghi có ID cao nhất làm bên thắng (winner), và loại bỏ các thao tác ghi còn lại. Nếu dùng timestamp, kỹ thuật này được gọi là **last write wins (LWW)** (ghi cuối cùng thắng). Mặc dù cách tiếp cận này phổ biến, nó có nguy cơ mất dữ liệu cao một cách nguy hiểm [35]. Chúng ta sẽ thảo luận về LWW chi tiết hơn ở cuối chương này ("Detecting Concurrent Writes" trang 184).
- Gán cho mỗi replica một ID duy nhất, và để cho các thao tác ghi bắt nguồn từ một replica có số thứ tự cao hơn luôn được ưu tiên hơn các thao tác ghi bắt nguồn từ một replica có số thứ tự thấp hơn. Cách tiếp cận này cũng kéo theo việc mất dữ liệu.
- Bằng cách nào đó hợp nhất (merge) các giá trị lại với nhau—ví dụ, sắp xếp chúng theo thứ tự bảng chữ cái rồi nối chúng lại (trong Hình 5-7, tiêu đề được hợp nhất có thể là một thứ gì đó như "B/C").
- Ghi lại xung đột trong một cấu trúc dữ liệu tường minh (explicit data structure) để bảo toàn tất cả thông tin, và viết mã ứng dụng để giải quyết xung đột vào một thời điểm muộn hơn nào đó (có lẽ bằng cách hỏi ý kiến người dùng).

#### Custom conflict resolution logic (Logic giải quyết xung đột tùy chỉnh)

Vì cách phù hợp nhất để giải quyết một xung đột có thể phụ thuộc vào ứng dụng, hầu hết các công cụ multi-leader replication cho phép bạn viết logic giải quyết xung đột bằng mã ứng dụng (application code). Mã đó có thể được thực thi khi ghi (on write) hoặc khi đọc (on read):

**On write (Khi ghi)**

Ngay khi hệ thống database phát hiện một xung đột trong nhật ký (log) các thay đổi được replicate, nó gọi trình xử lý xung đột (conflict handler). Ví dụ, Bucardo cho phép bạn viết một đoạn mã Perl ngắn cho mục đích này. Trình xử lý này thường không thể hỏi ý kiến người dùng—nó chạy trong một tiến trình nền (background process) và nó phải thực thi nhanh chóng.

**On read (Khi đọc)**

Khi một xung đột bị phát hiện, tất cả các thao tác ghi xung đột đều được lưu trữ. Lần tiếp theo dữ liệu được đọc, nhiều phiên bản (versions) này của dữ liệu được trả về cho ứng dụng. Ứng dụng có thể hỏi ý kiến người dùng hoặc tự động giải quyết xung đột, rồi ghi kết quả ngược trở lại database. CouchDB hoạt động theo cách này, chẳng hạn.

Lưu ý rằng conflict resolution thường áp dụng ở cấp độ một hàng (row) hoặc một tài liệu (document) riêng lẻ, chứ không phải cho cả một transaction [36]. Do đó, nếu bạn có một transaction thực hiện một cách atomic (nguyên tử) nhiều thao tác ghi khác nhau (xem Chương 7), thì mỗi thao tác ghi vẫn được xem xét riêng biệt cho mục đích conflict resolution.

> **Automatic Conflict Resolution (Giải quyết xung đột tự động)**
>
> Các quy tắc giải quyết xung đột có thể nhanh chóng trở nên phức tạp, và mã tùy chỉnh có thể dễ sinh lỗi (error-prone). Amazon là một ví dụ thường được trích dẫn về những hệ quả gây bất ngờ do một trình xử lý giải quyết xung đột gây ra: trong một thời gian, logic giải quyết xung đột trên giỏ hàng (shopping cart) sẽ bảo toàn các mặt hàng được thêm vào giỏ, nhưng không bảo toàn các mặt hàng bị xóa khỏi giỏ. Do đó, khách hàng đôi khi sẽ thấy các mặt hàng xuất hiện trở lại trong giỏ của họ mặc dù trước đó chúng đã bị xóa [37].
>
> Đã có một số nghiên cứu thú vị về việc tự động giải quyết các xung đột gây ra bởi các sửa đổi dữ liệu concurrent (đồng thời). Một vài hướng nghiên cứu đáng được nhắc đến:
>
> - **Conflict-free replicated datatypes (CRDTs)** (các kiểu dữ liệu được replicate không xung đột) [32, 38] là một họ các cấu trúc dữ liệu cho tập hợp (sets), ánh xạ (maps), danh sách có thứ tự (ordered lists), bộ đếm (counters), v.v. có thể được nhiều người dùng chỉnh sửa đồng thời, và tự động giải quyết xung đột theo những cách hợp lý. Một số CRDT đã được triển khai trong Riak 2.0 [39, 40].
> - **Mergeable persistent data structures** (các cấu trúc dữ liệu bền vững có thể hợp nhất) [41] theo dõi lịch sử một cách tường minh, tương tự như hệ thống quản lý phiên bản (version control) Git, và sử dụng một hàm hợp nhất ba chiều (three-way merge), (trong khi CRDT sử dụng hợp nhất hai chiều).
> - **Operational transformation** (biến đổi thao tác) [42] là thuật toán giải quyết xung đột đằng sau các ứng dụng chỉnh sửa cộng tác (collaborative editing) như Etherpad [30] và Google Docs [31]. Nó được thiết kế đặc biệt cho việc chỉnh sửa đồng thời một danh sách có thứ tự các mục, chẳng hạn như danh sách các ký tự cấu thành một tài liệu văn bản.
>
> Các cách triển khai những thuật toán này trong database vẫn còn non trẻ, nhưng nhiều khả năng chúng sẽ được tích hợp vào nhiều hệ thống dữ liệu được replicate hơn trong tương lai. Việc giải quyết xung đột tự động có thể làm cho việc đồng bộ hóa dữ liệu multi-leader trở nên đơn giản hơn nhiều đối với các ứng dụng phải xử lý.

#### What is a conflict? (Xung đột là gì?)

Một số loại xung đột là hiển nhiên. Trong ví dụ ở Hình 5-7, hai thao tác ghi đồng thời sửa đổi cùng một trường trong cùng một bản ghi, đặt nó thành hai giá trị khác nhau. Hầu như không còn nghi ngờ gì rằng đây là một xung đột.

Các loại xung đột khác có thể tinh vi hơn để phát hiện. Ví dụ, hãy xem xét một hệ thống đặt phòng họp: nó theo dõi phòng nào được đặt bởi nhóm người nào vào thời điểm nào. Ứng dụng này cần đảm bảo rằng mỗi phòng chỉ được đặt bởi một nhóm người tại bất kỳ một thời điểm nào (tức là, không được có bất kỳ lượt đặt nào chồng lấn nhau cho cùng một phòng). Trong trường hợp này, một xung đột có thể phát sinh nếu hai lượt đặt khác nhau được tạo cho cùng một phòng vào cùng một thời điểm. Ngay cả khi ứng dụng kiểm tra tình trạng còn trống (availability) trước khi cho phép một người dùng đặt phòng, vẫn có thể có xung đột nếu hai lượt đặt được thực hiện trên hai leader khác nhau.

Không có một câu trả lời nhanh chóng làm sẵn nào, nhưng trong các chương tiếp theo chúng ta sẽ lần theo một con đường để hiểu rõ vấn đề này. Chúng ta sẽ thấy thêm một số ví dụ về xung đột trong Chương 7, và trong Chương 12 chúng ta sẽ thảo luận về các cách tiếp cận có khả năng mở rộng (scalable) để phát hiện và giải quyết xung đột trong một hệ thống được replicate.


### Multi-Leader Replication Topologies (Các topology của replication đa-leader)

Một replication topology (topology nhân bản — cấu trúc các đường giao tiếp) mô tả các đường giao tiếp mà theo đó các thao tác ghi (write) được lan truyền từ một node (nút) này sang node khác. Nếu bạn có hai leader, như trong Figure 5-7, thì chỉ có một topology hợp lý duy nhất: leader 1 phải gửi tất cả các write của nó sang leader 2, và ngược lại. Với nhiều hơn hai leader, có thể có nhiều topology khác nhau. Một vài ví dụ được minh họa trong Figure 5-8.

_(Hình 5-8: Ba topology ví dụ trong đó replication đa-leader có thể được thiết lập — topology vòng tròn (circular), topology hình sao (star), và topology toàn-bộ-tới-toàn-bộ (all-to-all).)_

**Figure 5-8. Ba topology ví dụ trong đó replication đa-leader có thể được thiết lập.**

Topology tổng quát nhất là all-to-all (toàn-bộ-tới-toàn-bộ) (Figure 5-8 [c]), trong đó mỗi leader gửi các write của nó tới mọi leader khác. Tuy nhiên, các topology bị giới hạn hơn cũng được sử dụng: ví dụ, MySQL theo mặc định chỉ hỗ trợ một topology dạng vòng tròn (circular) [34], trong đó mỗi node nhận các write từ một node và chuyển tiếp (forward) những write đó (cùng với bất kỳ write nào của chính nó) tới một node khác. Một topology phổ biến khác có hình dạng của một ngôi sao (star):[^v] một node gốc (root) được chỉ định sẽ chuyển tiếp các write tới tất cả các node khác. Topology hình sao có thể được tổng quát hóa thành một cây (tree).

Trong các topology vòng tròn và hình sao, một write có thể cần đi qua nhiều node trước khi nó đến được tất cả các replica (bản sao). Do đó, các node cần phải chuyển tiếp những thay đổi dữ liệu mà chúng nhận được từ các node khác. Để ngăn chặn các vòng lặp replication vô hạn (infinite replication loops), mỗi node được gán một định danh (identifier) duy nhất, và trong replication log (nhật ký nhân bản), mỗi write được gắn thẻ (tag) với các định danh của tất cả các node mà nó đã đi qua [43]. Khi một node nhận được một thay đổi dữ liệu được gắn thẻ với chính định danh của nó, thay đổi dữ liệu đó sẽ bị bỏ qua, bởi vì node biết rằng nó đã được xử lý rồi.

Một vấn đề với các topology vòng tròn và hình sao là nếu chỉ một node bị lỗi (fail), nó có thể làm gián đoạn luồng các thông điệp replication giữa các node khác, khiến chúng không thể giao tiếp cho đến khi node đó được sửa. Topology có thể được cấu hình lại (reconfigure) để vòng tránh node bị lỗi, nhưng trong hầu hết các triển khai, việc cấu hình lại như vậy sẽ phải được thực hiện thủ công. Khả năng chịu lỗi (fault tolerance) của một topology được kết nối dày đặc hơn (chẳng hạn như all-to-all) thì tốt hơn, bởi vì nó cho phép các thông điệp di chuyển theo những đường khác nhau, tránh được một điểm lỗi đơn (single point of failure).

Mặt khác, các topology all-to-all cũng có thể gặp vấn đề. Cụ thể, một số liên kết mạng (network link) có thể nhanh hơn những liên kết khác (ví dụ, do tắc nghẽn mạng), với kết quả là một số thông điệp replication có thể "vượt mặt" (overtake) những thông điệp khác, như được minh họa trong Figure 5-9.

_(Hình 5-9: Với replication đa-leader, các write có thể đến một số replica theo thứ tự sai.)_

**Figure 5-9. Với replication đa-leader, các write có thể đến một số replica theo thứ tự sai.**

Trong Figure 5-9, client A chèn (insert) một hàng (row) vào một bảng trên leader 1, và client B cập nhật (update) hàng đó trên leader 3. Tuy nhiên, leader 2 có thể nhận các write theo một thứ tự khác: nó có thể nhận trước thao tác update (mà, từ góc nhìn của nó, là một cập nhật cho một hàng không tồn tại trong cơ sở dữ liệu) và chỉ nhận sau đó thao tác insert tương ứng (đáng lẽ phải đến trước thao tác update).

Đây là một vấn đề về quan hệ nhân quả (causality), tương tự như vấn đề mà chúng ta đã thấy trong "Consistent Prefix Reads" (đọc tiền tố nhất quán) ở trang 165: thao tác update phụ thuộc vào thao tác insert trước đó, vì vậy chúng ta cần đảm bảo rằng tất cả các node xử lý thao tác insert trước, rồi mới đến thao tác update. Việc chỉ đơn giản gắn một timestamp (dấu thời gian) vào mỗi write là không đủ, bởi vì không thể tin tưởng rằng các đồng hồ (clock) đồng bộ với nhau đủ chính xác để sắp xếp đúng thứ tự các sự kiện này tại leader 2 (xem Chương 8).

Để sắp xếp đúng thứ tự các sự kiện này, có thể sử dụng một kỹ thuật gọi là version vectors (vector phiên bản), mà chúng ta sẽ thảo luận sau trong chương này (xem "Detecting Concurrent Writes" — phát hiện các write đồng thời — ở trang 184). Tuy nhiên, các kỹ thuật phát hiện xung đột (conflict detection) lại được hiện thực một cách kém cỏi trong nhiều hệ thống replication đa-leader. Ví dụ, tại thời điểm viết cuốn sách này, PostgreSQL BDR không cung cấp việc sắp xếp thứ tự theo nhân quả (causal ordering) cho các write [27], và Tungsten Replicator dành cho MySQL thậm chí còn không cố gắng phát hiện xung đột [34].

Nếu bạn đang sử dụng một hệ thống có replication đa-leader, thì đáng để nhận thức được những vấn đề này, đọc kỹ tài liệu, và kiểm thử (test) kỹ lưỡng cơ sở dữ liệu của bạn để đảm bảo rằng nó thực sự cung cấp những đảm bảo (guarantee) mà bạn tin rằng nó có.

[^v]: Không nên nhầm lẫn với một star schema (lược đồ hình sao) (xem "Stars and Snowflakes: Schemas for Analytics" ở trang 93), vốn mô tả cấu trúc của một mô hình dữ liệu (data model), chứ không phải topology giao tiếp giữa các node.


## Leaderless Replication (Sao chép không Leader)

Các phương pháp replication mà chúng ta đã thảo luận cho đến nay trong chương này—single-leader replication (sao chép một leader) và multi-leader replication (sao chép nhiều leader)—đều dựa trên ý tưởng rằng một client gửi yêu cầu ghi (write request) đến một node (cụ thể là leader), và hệ thống cơ sở dữ liệu lo việc sao chép write đó sang các replica khác. Leader xác định thứ tự mà các write nên được xử lý, và các follower áp dụng các write của leader theo cùng thứ tự đó.

Một số hệ thống lưu trữ dữ liệu áp dụng một cách tiếp cận khác, từ bỏ khái niệm leader và cho phép bất kỳ replica nào trực tiếp chấp nhận write từ các client. Một số hệ thống dữ liệu được sao chép sớm nhất là leaderless (không có leader) [1, 44], nhưng ý tưởng này phần lớn đã bị lãng quên trong thời kỳ thống trị của các cơ sở dữ liệu quan hệ. Nó một lần nữa trở thành một kiến trúc thời thượng cho các cơ sở dữ liệu sau khi Amazon sử dụng nó cho hệ thống Dynamo nội bộ của họ [37].[^vi] Riak, Cassandra, và Voldemort là các kho dữ liệu (datastore) mã nguồn mở với mô hình leaderless replication lấy cảm hứng từ Dynamo, nên loại cơ sở dữ liệu này còn được gọi là Dynamo-style (kiểu Dynamo).

Trong một số cách triển khai leaderless, client trực tiếp gửi các write của nó đến nhiều replica, trong khi ở những cách triển khai khác, một node điều phối (coordinator node) làm việc này thay mặt cho client. Tuy nhiên, không giống như một cơ sở dữ liệu có leader, coordinator đó không áp đặt một thứ tự cụ thể nào cho các write. Như chúng ta sẽ thấy, sự khác biệt trong thiết kế này có những hệ quả sâu sắc đối với cách cơ sở dữ liệu được sử dụng.

### Writing to the Database When a Node Is Down (Ghi vào Cơ sở dữ liệu khi một Node bị hỏng)

Hãy tưởng tượng bạn có một cơ sở dữ liệu với ba replica, và một trong các replica hiện đang không khả dụng—có lẽ nó đang được khởi động lại để cài đặt một bản cập nhật hệ thống. Trong một cấu hình dựa trên leader (leader-based), nếu bạn muốn tiếp tục xử lý các write, bạn có thể cần phải thực hiện một failover (chuyển đổi dự phòng) (xem mục “Handling Node Outages” ở trang 156).

Mặt khác, trong một cấu hình leaderless, failover không tồn tại. Hình 5-10 cho thấy điều gì xảy ra: client (người dùng 1234) gửi write đến cả ba replica song song, và hai replica khả dụng chấp nhận write nhưng replica không khả dụng thì bỏ lỡ nó. Giả sử rằng chỉ cần hai trong số ba replica xác nhận (acknowledge) write là đủ: sau khi người dùng 1234 nhận được hai phản hồi ok, chúng ta coi write đó là thành công. Client đơn giản là bỏ qua thực tế rằng một trong các replica đã bỏ lỡ write.

_(Hình 5-10: Một quorum write, quorum read, và read repair sau khi một node bị mất kết nối. Người dùng 1234 ghi giá trị mới đến cả 3 replica; replica 3 không khả dụng nên bỏ lỡ write. Sau đó người dùng 2345 đọc từ cả 3 replica, nhận giá trị version 6 cũ từ replica 3 và version 7 mới từ replica 1, 2, rồi ghi giá trị mới hơn trở lại replica 3.)_

**Hình 5-10.** *Một quorum write, một quorum read, và read repair sau khi một node bị mất kết nối (node outage).*

Bây giờ hãy tưởng tượng rằng node không khả dụng quay trở lại trực tuyến (online), và các client bắt đầu đọc từ nó. Bất kỳ write nào đã xảy ra trong khi node bị hỏng đều bị thiếu khỏi node đó. Do đó, nếu bạn đọc từ node đó, bạn có thể nhận được các giá trị cũ (stale—lỗi thời) làm phản hồi.

Để giải quyết vấn đề đó, khi một client đọc từ cơ sở dữ liệu, nó không chỉ gửi yêu cầu của mình đến một replica: các yêu cầu đọc cũng được gửi đến nhiều node song song. Client có thể nhận được các phản hồi khác nhau từ các node khác nhau; tức là, giá trị cập nhật nhất từ một node và một giá trị cũ từ một node khác. Số phiên bản (version number) được dùng để xác định giá trị nào mới hơn (xem mục “Detecting Concurrent Writes” ở trang 184).

#### Read repair and anti-entropy (Sửa chữa khi đọc và chống entropy)

Cơ chế replication nên đảm bảo rằng cuối cùng toàn bộ dữ liệu sẽ được sao chép sang mọi replica. Sau khi một node không khả dụng quay trở lại trực tuyến, làm thế nào nó bắt kịp các write mà nó đã bỏ lỡ?

Hai cơ chế thường được sử dụng trong các kho dữ liệu Dynamo-style:

*Read repair (sửa chữa khi đọc)*

Khi một client thực hiện đọc từ nhiều node song song, nó có thể phát hiện bất kỳ phản hồi cũ nào. Ví dụ, trong Hình 5-10, người dùng 2345 nhận được giá trị version 6 từ replica 3 và giá trị version 7 từ replica 1 và 2. Client thấy rằng replica 3 có một giá trị cũ và ghi giá trị mới hơn trở lại replica đó. Cách tiếp cận này hoạt động tốt với các giá trị được đọc thường xuyên.

*Anti-entropy process (tiến trình chống entropy)*

Ngoài ra, một số kho dữ liệu có một tiến trình nền (background process) liên tục tìm kiếm các khác biệt trong dữ liệu giữa các replica và sao chép bất kỳ dữ liệu nào còn thiếu từ một replica sang một replica khác. Không giống như replication log (nhật ký sao chép) trong leader-based replication, tiến trình anti-entropy này không sao chép các write theo bất kỳ thứ tự cụ thể nào, và có thể có một độ trễ đáng kể trước khi dữ liệu được sao chép.

Không phải tất cả các hệ thống đều triển khai cả hai cơ chế này; ví dụ, Voldemort hiện không có tiến trình anti-entropy. Lưu ý rằng nếu không có tiến trình anti-entropy, các giá trị hiếm khi được đọc có thể bị thiếu khỏi một số replica và do đó có độ bền (durability) giảm đi, bởi vì read repair chỉ được thực hiện khi một giá trị được ứng dụng đọc.

#### Quorums for reading and writing (Quorum cho việc đọc và ghi)

Trong ví dụ ở Hình 5-10, chúng ta đã coi write là thành công mặc dù nó chỉ được xử lý trên hai trong số ba replica. Điều gì xảy ra nếu chỉ một trong số ba replica chấp nhận write? Chúng ta có thể đẩy điều này đi xa đến mức nào?

Nếu chúng ta biết rằng mọi write thành công được đảm bảo có mặt trên ít nhất hai trong số ba replica, điều đó có nghĩa là nhiều nhất một replica có thể bị cũ. Do đó, nếu chúng ta đọc từ ít nhất hai replica, chúng ta có thể chắc chắn rằng ít nhất một trong hai là cập nhật. Nếu replica thứ ba bị hỏng hoặc phản hồi chậm, các lần đọc dù vậy vẫn có thể tiếp tục trả về một giá trị cập nhật.

Tổng quát hơn, nếu có *n* replica, mọi write phải được xác nhận bởi *w* node để được coi là thành công, và chúng ta phải truy vấn ít nhất *r* node cho mỗi lần đọc. (Trong ví dụ của chúng ta, *n* = 3, *w* = 2, *r* = 2.) Miễn là *w* + *r* > *n*, chúng ta kỳ vọng nhận được một giá trị cập nhật khi đọc, bởi vì ít nhất một trong số *r* node mà chúng ta đang đọc từ đó phải là cập nhật. Các lần đọc và ghi tuân theo các giá trị *r* và *w* này được gọi là quorum read và quorum write (đọc và ghi đa số) [44].[^vii] Bạn có thể coi *r* và *w* là số phiếu tối thiểu cần thiết để lần đọc hoặc lần ghi đó hợp lệ.

Trong các cơ sở dữ liệu Dynamo-style, các tham số *n*, *w*, và *r* thường có thể cấu hình được. Một lựa chọn phổ biến là đặt *n* là một số lẻ (thường là 3 hoặc 5) và đặt *w* = *r* = (*n* + 1) / 2 (làm tròn lên). Tuy nhiên, bạn có thể thay đổi các con số tùy theo bạn thấy phù hợp. Ví dụ, một khối lượng công việc (workload) có ít write và nhiều read có thể hưởng lợi từ việc đặt *w* = *n* và *r* = 1. Điều này làm cho các lần đọc nhanh hơn, nhưng có nhược điểm là chỉ cần một node hỏng cũng khiến tất cả các write vào cơ sở dữ liệu thất bại.

> Có thể có nhiều hơn *n* node trong cluster, nhưng bất kỳ giá trị cụ thể nào cũng chỉ được lưu trữ trên *n* node. Điều này cho phép tập dữ liệu được phân vùng (partition), hỗ trợ các tập dữ liệu lớn hơn mức bạn có thể chứa trên một node. Chúng ta sẽ quay lại với partitioning (phân vùng) ở Chương 6.

Điều kiện quorum, *w* + *r* > *n*, cho phép hệ thống chịu đựng các node không khả dụng như sau:

- Nếu *w* < *n*, chúng ta vẫn có thể xử lý các write nếu một node không khả dụng.
- Nếu *r* < *n*, chúng ta vẫn có thể xử lý các read nếu một node không khả dụng.
- Với *n* = 3, *w* = 2, *r* = 2 chúng ta có thể chịu đựng được một node không khả dụng.
- Với *n* = 5, *w* = 3, *r* = 3 chúng ta có thể chịu đựng được hai node không khả dụng. Trường hợp này được minh họa trong Hình 5-11.
- Thông thường, các lần đọc và ghi luôn được gửi đến tất cả *n* replica song song. Các tham số *w* và *r* xác định chúng ta chờ bao nhiêu node—tức là, bao nhiêu trong số *n* node cần báo cáo thành công trước khi chúng ta coi lần đọc hoặc lần ghi đó là thành công.

_(Hình 5-11: Với n = 5, w = 3, r = 3. Vì w + r > n, tập hợp các node được ghi và tập hợp các node được đọc nhất định phải chồng lấn (overlap), nên ít nhất một trong các replica được đọc phải đã thấy write thành công gần nhất.)_

**Hình 5-11.** *Nếu w + r > n, ít nhất một trong số r replica mà bạn đọc từ đó nhất định phải đã thấy write thành công gần nhất.*

Nếu số node khả dụng ít hơn *w* hoặc *r* yêu cầu, các lần ghi hoặc đọc sẽ trả về lỗi. Một node có thể không khả dụng vì nhiều lý do: vì node bị hỏng (crash, tắt nguồn), do lỗi khi thực thi thao tác (không thể ghi vì đĩa đầy), do gián đoạn mạng (network interruption) giữa client và node, hoặc vì vô số lý do khác. Chúng ta chỉ quan tâm liệu node có trả về một phản hồi thành công hay không và không cần phân biệt giữa các loại lỗi khác nhau.

[^vi]: Dynamo không khả dụng cho người dùng bên ngoài Amazon. Gây nhầm lẫn ở chỗ, AWS cung cấp một sản phẩm cơ sở dữ liệu được lưu trữ (hosted) tên là DynamoDB, sử dụng một kiến trúc hoàn toàn khác: nó dựa trên single-leader replication.

[^vii]: Đôi khi loại quorum này được gọi là strict quorum (quorum nghiêm ngặt), để tương phản với sloppy quorum (quorum lỏng lẻo) (được thảo luận trong mục “Sloppy Quorums and Hinted Handoff” ở trang 183).


### Limitations of Quorum Consistency (Những hạn chế của tính nhất quán quorum)

Nếu bạn có _n_ replica (bản sao), và bạn chọn _w_ và _r_ sao cho _w_ + _r_ > _n_, thì nói chung bạn có thể kỳ vọng rằng mọi lần đọc đều trả về giá trị mới nhất được ghi cho một key. Điều này đúng bởi vì tập hợp các node mà bạn đã ghi vào và tập hợp các node mà bạn đọc từ đó bắt buộc phải có phần giao nhau. Nghĩa là, trong số các node bạn đọc, phải có ít nhất một node mang giá trị mới nhất (minh họa trong Hình 5-11).

Thông thường, _r_ và _w_ được chọn là một đa số (majority — nhiều hơn _n_/2) số node, bởi vì điều đó đảm bảo _w_ + _r_ > _n_ trong khi vẫn dung sai được tối đa _n_/2 node bị lỗi. Nhưng quorum (số phiếu tối thiểu cần thiết để một thao tác hợp lệ) không nhất thiết phải là đa số — điều duy nhất quan trọng là các tập hợp node được dùng bởi thao tác đọc và thao tác ghi phải giao nhau ở ít nhất một node. Các cách phân bổ quorum khác cũng khả thi, điều này cho phép một chút linh hoạt trong việc thiết kế các thuật toán phân tán [45].

Bạn cũng có thể đặt _w_ và _r_ thành các số nhỏ hơn, sao cho _w_ + _r_ ≤ _n_ (tức là điều kiện quorum không được thỏa mãn). Trong trường hợp này, các thao tác đọc và ghi vẫn được gửi tới _n_ node, nhưng chỉ cần một số lượng phản hồi thành công nhỏ hơn là thao tác đã thành công.

Với _w_ và _r_ nhỏ hơn, bạn có nhiều khả năng đọc phải giá trị cũ (stale value — giá trị lỗi thời) hơn, bởi vì khả năng cao hơn là lần đọc của bạn không bao gồm node mang giá trị mới nhất. Mặt tích cực là cấu hình này cho phép độ trễ thấp hơn và tính sẵn sàng (availability) cao hơn: nếu có một gián đoạn mạng (network interruption) và nhiều replica trở nên không thể truy cập được, thì có khả năng cao hơn là bạn vẫn có thể tiếp tục xử lý các thao tác đọc và ghi. Chỉ khi số replica có thể truy cập được tụt xuống dưới _w_ hoặc _r_ thì cơ sở dữ liệu mới trở nên không thể ghi hoặc không thể đọc tương ứng.

Tuy nhiên, ngay cả với _w_ + _r_ > _n_, vẫn có khả năng tồn tại các trường hợp biên (edge case) mà giá trị cũ bị trả về. Những trường hợp này phụ thuộc vào cách triển khai, nhưng các kịch bản có thể xảy ra bao gồm:

- Nếu sử dụng sloppy quorum (quorum lỏng lẻo) (xem mục "Sloppy Quorums and Hinted Handoff" ở trang 183), thì _w_ lần ghi có thể kết thúc trên các node khác với _r_ lần đọc, nên không còn được đảm bảo có phần giao nhau giữa _r_ node và _w_ node nữa [46].
- Nếu hai lần ghi xảy ra đồng thời (concurrent), thì không rõ lần nào xảy ra trước. Trong trường hợp này, giải pháp an toàn duy nhất là hợp nhất (merge) các lần ghi đồng thời (xem mục "Handling Write Conflicts" ở trang 171). Nếu bên thắng được chọn dựa trên timestamp (dấu thời gian) (last write wins — lần ghi sau cùng thắng), thì các lần ghi có thể bị mất do clock skew (lệch đồng hồ) [35]. Chúng ta sẽ quay lại chủ đề này trong mục "Detecting Concurrent Writes" ở trang 184.
- Nếu một lần ghi xảy ra đồng thời với một lần đọc, thì lần ghi đó có thể chỉ được phản ánh trên một số replica. Trong trường hợp này, không xác định được lần đọc sẽ trả về giá trị cũ hay giá trị mới.
- Nếu một lần ghi thành công trên một số replica nhưng thất bại trên các replica khác (chẳng hạn vì đĩa trên một số node đã đầy), và tính tổng thể thì thành công trên ít hơn _w_ replica, thì nó không được rollback (hoàn tác) trên các replica mà nó đã thành công. Điều này có nghĩa là nếu một lần ghi được báo cáo là thất bại, thì các lần đọc tiếp theo có thể trả về hoặc không trả về giá trị từ lần ghi đó [47].
- Nếu một node mang giá trị mới bị lỗi, và dữ liệu của nó được khôi phục từ một replica mang giá trị cũ, thì số replica lưu trữ giá trị mới có thể tụt xuống dưới _w_, phá vỡ điều kiện quorum.
- Ngay cả khi mọi thứ đều hoạt động đúng đắn, vẫn có những trường hợp biên mà bạn có thể gặp xui xẻo với vấn đề thời điểm (timing), như chúng ta sẽ thấy trong mục "Linearizability and quorums" ở trang 334.

Như vậy, mặc dù quorum có vẻ đảm bảo rằng một lần đọc trả về giá trị mới nhất được ghi, nhưng trong thực tế nó không đơn giản như vậy. Các cơ sở dữ liệu theo phong cách Dynamo (Dynamo-style) nói chung được tối ưu cho các trường hợp sử dụng có thể dung sai được eventual consistency (nhất quán cuối cùng — dữ liệu cuối cùng sẽ hội tụ về giá trị giống nhau). Các tham số _w_ và _r_ cho phép bạn điều chỉnh xác suất đọc phải giá trị cũ, nhưng khôn ngoan nhất là đừng xem chúng như những đảm bảo tuyệt đối.

Cụ thể, bạn thường không nhận được các đảm bảo đã bàn trong mục "Problems with Replication Lag" ở trang 161 (read-after-write — đọc-sau-khi-ghi, monotonic reads — đọc đơn điệu, hoặc consistent prefix reads — đọc tiền tố nhất quán), nên các bất thường (anomaly) đã đề cập trước đó có thể xảy ra trong các ứng dụng. Các đảm bảo mạnh hơn nói chung đòi hỏi transaction (giao dịch) hoặc consensus (đồng thuận). Chúng ta sẽ quay lại các chủ đề này trong Chương 7 và Chương 9.

#### Monitoring staleness (Giám sát mức độ lỗi thời)

Từ góc độ vận hành, việc giám sát xem các cơ sở dữ liệu của bạn có đang trả về kết quả cập nhật hay không là điều quan trọng. Ngay cả khi ứng dụng của bạn có thể dung sai được các lần đọc giá trị cũ, bạn vẫn cần nắm được tình trạng sức khỏe của replication. Nếu nó tụt lại phía sau đáng kể, thì nó nên cảnh báo cho bạn để bạn có thể điều tra nguyên nhân (ví dụ, một sự cố trong mạng hoặc một node bị quá tải).

Đối với replication dựa trên leader (leader-based replication), cơ sở dữ liệu thường phơi bày (expose) các chỉ số (metric) về replication lag (độ trễ sao chép), mà bạn có thể đưa vào một hệ thống giám sát. Điều này khả thi bởi vì các lần ghi được áp dụng lên leader và lên các follower theo cùng một thứ tự, và mỗi node có một vị trí trong replication log (nhật ký sao chép) (số lần ghi mà nó đã áp dụng cục bộ). Bằng cách lấy vị trí hiện tại của leader trừ đi vị trí hiện tại của một follower, bạn có thể đo được lượng replication lag.

Tuy nhiên, trong các hệ thống dùng leaderless replication (sao chép không leader), không có một thứ tự cố định nào để áp dụng các lần ghi, điều này khiến việc giám sát trở nên khó khăn hơn. Hơn nữa, nếu cơ sở dữ liệu chỉ dùng read repair (sửa lỗi khi đọc) (không dùng anti-entropy — quá trình chống phân kỳ dữ liệu nền), thì không có giới hạn nào cho mức độ cũ của một giá trị — nếu một giá trị chỉ hiếm khi được đọc, thì giá trị do một replica lỗi thời trả về có thể đã rất cổ.

Đã có một số nghiên cứu về việc đo lường mức độ lỗi thời (staleness) của replica trong các cơ sở dữ liệu dùng leaderless replication và dự đoán phần trăm kỳ vọng của các lần đọc lỗi thời tùy theo các tham số _n_, _w_, và _r_ [48]. Đáng tiếc là điều này vẫn chưa phải là thực hành phổ biến, nhưng sẽ tốt nếu đưa các phép đo mức độ lỗi thời vào bộ chỉ số tiêu chuẩn của các cơ sở dữ liệu. Eventual consistency là một đảm bảo mơ hồ một cách có chủ ý, nhưng đối với khả năng vận hành (operability) thì việc có thể định lượng được "cuối cùng" (eventual) là điều quan trọng.

### Sloppy Quorums and Hinted Handoff (Quorum lỏng lẻo và chuyển giao có gợi ý)

Các cơ sở dữ liệu với quorum được cấu hình thích hợp có thể dung sai được sự cố của từng node riêng lẻ mà không cần failover (chuyển đổi dự phòng). Chúng cũng có thể dung sai được việc từng node chạy chậm, bởi vì các request (yêu cầu) không phải đợi tất cả _n_ node phản hồi — chúng có thể trả về khi _w_ hoặc _r_ node đã phản hồi. Những đặc tính này khiến các cơ sở dữ liệu dùng leaderless replication trở nên hấp dẫn cho các trường hợp sử dụng đòi hỏi tính sẵn sàng cao và độ trễ thấp, và có thể dung sai được các lần đọc giá trị cũ thỉnh thoảng xảy ra.

Tuy nhiên, quorum (như đã mô tả cho đến giờ) không có khả năng chịu lỗi tốt như chúng có thể đạt được. Một gián đoạn mạng có thể dễ dàng cắt đứt một client (máy khách) khỏi một số lượng lớn node của cơ sở dữ liệu. Mặc dù những node đó vẫn sống, và các client khác có thể vẫn kết nối được tới chúng, nhưng đối với một client bị cắt đứt khỏi các node của cơ sở dữ liệu thì chúng cũng coi như đã chết. Trong tình huống này, có khả năng số node có thể truy cập được còn lại ít hơn _w_ hoặc _r_, nên client không còn đạt tới được một quorum nữa.

Trong một cluster (cụm) lớn (với số node nhiều hơn _n_ đáng kể), có khả năng client vẫn kết nối được tới một số node của cơ sở dữ liệu trong lúc gián đoạn mạng, chỉ là không kết nối được tới các node mà nó cần để tập hợp một quorum cho một giá trị cụ thể. Trong trường hợp đó, các nhà thiết kế cơ sở dữ liệu đối mặt với một sự đánh đổi (trade-off):

- Có nên trả về lỗi cho tất cả các request mà với chúng ta không thể đạt tới một quorum gồm _w_ hoặc _r_ node?
- Hay là ta vẫn nên chấp nhận các lần ghi, và ghi chúng vào một số node có thể truy cập được nhưng không nằm trong số _n_ node mà giá trị đó thường trú ngụ?

Cách thứ hai được gọi là sloppy quorum (quorum lỏng lẻo) [37]: các lần ghi và lần đọc vẫn đòi hỏi _w_ và _r_ phản hồi thành công, nhưng những phản hồi đó có thể bao gồm các node không nằm trong số _n_ node "nhà" (home node) được chỉ định cho một giá trị. Theo cách ví von, nếu bạn tự khóa mình ở ngoài nhà, bạn có thể gõ cửa nhà hàng xóm và hỏi xem liệu bạn có thể tạm thời ở lại trên ghế sofa của họ hay không.

Một khi gián đoạn mạng được khắc phục, mọi lần ghi mà một node tạm thời chấp nhận thay mặt cho một node khác sẽ được gửi tới các node "nhà" thích hợp. Điều này được gọi là hinted handoff (chuyển giao có gợi ý). (Một khi bạn tìm lại được chìa khóa nhà mình, người hàng xóm lịch sự yêu cầu bạn rời khỏi ghế sofa của họ và về nhà.)

Sloppy quorum đặc biệt hữu ích trong việc tăng tính sẵn sàng cho thao tác ghi (write availability): miễn là có bất kỳ _w_ node nào sẵn sàng, cơ sở dữ liệu vẫn có thể chấp nhận các lần ghi. Tuy nhiên, điều này có nghĩa là ngay cả khi _w_ + _r_ > _n_, bạn cũng không thể chắc chắn đọc được giá trị mới nhất cho một key, bởi vì giá trị mới nhất có thể đã được ghi tạm thời vào một số node nằm ngoài _n_ [47].

Như vậy, một sloppy quorum thực ra hoàn toàn không phải là một quorum theo nghĩa truyền thống. Nó chỉ là một sự đảm bảo về độ bền (durability), cụ thể là dữ liệu được lưu trữ trên _w_ node ở đâu đó. Không có gì đảm bảo rằng một lần đọc _r_ node sẽ nhìn thấy nó cho đến khi quá trình hinted handoff hoàn tất.

Sloppy quorum là tùy chọn trong tất cả các bản triển khai Dynamo phổ biến. Trong Riak chúng được bật theo mặc định, còn trong Cassandra và Voldemort thì chúng bị tắt theo mặc định [46, 49, 50].

#### Multi-datacenter operation (Vận hành đa trung tâm dữ liệu)

Trước đây chúng ta đã bàn về cross-datacenter replication (sao chép xuyên trung tâm dữ liệu) như một trường hợp sử dụng cho multi-leader replication (sao chép đa leader) (xem mục "Multi-Leader Replication" ở trang 168). Leaderless replication cũng phù hợp cho vận hành đa trung tâm dữ liệu (multi-datacenter), vì nó được thiết kế để dung sai được các lần ghi đồng thời xung đột nhau, các gián đoạn mạng, và các đợt tăng vọt độ trễ (latency spike).

Cassandra và Voldemort triển khai hỗ trợ đa trung tâm dữ liệu của chúng ngay trong mô hình leaderless thông thường: số replica _n_ bao gồm các node ở tất cả các trung tâm dữ liệu, và trong cấu hình bạn có thể chỉ định bạn muốn có bao nhiêu trong số _n_ replica ở mỗi trung tâm dữ liệu. Mỗi lần ghi từ một client được gửi tới tất cả các replica, bất kể trung tâm dữ liệu nào, nhưng client thường chỉ đợi xác nhận (acknowledgment) từ một quorum các node trong trung tâm dữ liệu cục bộ của nó, để nó không bị ảnh hưởng bởi các độ trễ và gián đoạn trên đường truyền xuyên trung tâm dữ liệu. Các lần ghi có độ trễ cao hơn tới các trung tâm dữ liệu khác thường được cấu hình để xảy ra một cách asynchronous (bất đồng bộ), mặc dù vẫn có một chút linh hoạt trong cấu hình [50, 51].

Riak giữ cho toàn bộ giao tiếp giữa các client và các node của cơ sở dữ liệu nằm cục bộ trong một trung tâm dữ liệu, nên _n_ mô tả số replica trong phạm vi một trung tâm dữ liệu. Cross-datacenter replication giữa các cluster cơ sở dữ liệu xảy ra một cách asynchronous ở chế độ nền, theo một phong cách tương tự như multi-leader replication [52].


### Detecting Concurrent Writes (Phát hiện các ghi đồng thời)

Các cơ sở dữ liệu kiểu Dynamo cho phép nhiều client đồng thời ghi vào cùng một key, điều này có nghĩa là xung đột (conflict) sẽ xảy ra ngay cả khi sử dụng strict quorum (quorum chặt chẽ). Tình huống này tương tự như multi-leader replication (xem mục "Handling Write Conflicts" ở trang 171), mặc dù trong các cơ sở dữ liệu kiểu Dynamo, xung đột cũng có thể phát sinh trong quá trình read repair hoặc hinted handoff.

Vấn đề là các sự kiện có thể đến theo thứ tự khác nhau tại các node khác nhau, do độ trễ mạng biến thiên và do các lỗi cục bộ (partial failure). Ví dụ, Figure 5-12 cho thấy hai client, A và B, đồng thời ghi vào một key X trong một kho dữ liệu (datastore) gồm ba node:

- Node 1 nhận được lệnh ghi từ A, nhưng không bao giờ nhận được lệnh ghi từ B do một sự cố tạm thời (transient outage).
- Node 2 nhận được lệnh ghi từ A trước, rồi mới đến lệnh ghi từ B.
- Node 3 nhận được lệnh ghi từ B trước, rồi mới đến lệnh ghi từ A.

_(Hình 5-12: Hai client A và B đồng thời ghi giá trị cho key X vào một datastore ba node. Lệnh ghi từ A đặt X = A, lệnh ghi từ B đặt X = B. Do độ trễ mạng và sự cố, các node nhận hai lệnh ghi này theo các thứ tự khác nhau, dẫn đến trạng thái không nhất quán: cuối cùng một lệnh get trả về kết quả khác nhau tùy node.)_

**Figure 5-12. Các ghi đồng thời (concurrent writes) trong một datastore kiểu Dynamo: không có thứ tự được xác định rõ ràng.**

Nếu mỗi node chỉ đơn giản ghi đè (overwrite) giá trị của một key mỗi khi nó nhận được một yêu cầu ghi từ một client, thì các node sẽ trở nên không nhất quán (inconsistent) vĩnh viễn, như được thể hiện bởi yêu cầu get cuối cùng trong Figure 5-12: node 2 nghĩ rằng giá trị cuối cùng của X là B, trong khi các node khác lại nghĩ rằng giá trị đó là A.

Để trở nên eventually consistent (nhất quán theo thời gian), các replica nên hội tụ (converge) về cùng một giá trị. Chúng làm điều đó bằng cách nào? Người ta có thể hy vọng rằng các cơ sở dữ liệu được replicate sẽ xử lý việc này một cách tự động, nhưng tiếc thay phần lớn các triển khai (implementation) khá kém: nếu bạn muốn tránh mất dữ liệu, thì bạn—người phát triển ứng dụng (application developer)—cần phải biết rất nhiều về phần nội bộ (internals) của cách cơ sở dữ liệu của bạn xử lý xung đột.

Chúng ta đã đề cập sơ qua một số kỹ thuật để giải quyết xung đột (conflict resolution) trong mục "Handling Write Conflicts" ở trang 171. Trước khi khép lại chương này, hãy cùng khám phá vấn đề này chi tiết hơn một chút.

#### Last write wins (discarding concurrent writes) — Ghi sau thắng (loại bỏ các ghi đồng thời)

Một cách tiếp cận để đạt được sự hội tụ theo thời gian (eventual convergence) là tuyên bố rằng mỗi replica chỉ cần lưu trữ giá trị "gần đây" (recent) nhất và cho phép các giá trị "cũ hơn" (older) bị ghi đè và loại bỏ. Khi đó, miễn là chúng ta có một cách nào đó để xác định một cách rõ ràng (unambiguous) rằng lệnh ghi nào "gần đây" hơn, và mọi lệnh ghi cuối cùng đều được sao chép sang mọi replica, thì các replica sẽ cuối cùng hội tụ về cùng một giá trị.

Như các dấu ngoặc kép quanh chữ "gần đây" đã ngụ ý, ý tưởng này thực ra khá gây hiểu lầm. Trong ví dụ của Figure 5-12, không client nào biết về client kia khi nó gửi các yêu cầu ghi của mình đến các node cơ sở dữ liệu, vì vậy không rõ cái nào xảy ra trước. Thực tế, việc nói rằng cái này hay cái kia xảy ra "trước" thực sự không có ý nghĩa gì cả: chúng ta nói rằng các lệnh ghi này là concurrent (đồng thời), nên thứ tự của chúng là không xác định (undefined).

Mặc dù các lệnh ghi không có một thứ tự tự nhiên, chúng ta vẫn có thể áp đặt một thứ tự tùy ý lên chúng. Ví dụ, chúng ta có thể gắn một timestamp (mốc thời gian) vào mỗi lệnh ghi, chọn timestamp lớn nhất làm cái "gần đây" nhất, và loại bỏ bất kỳ lệnh ghi nào có timestamp sớm hơn. Thuật toán giải quyết xung đột này, được gọi là last write wins (LWW) (ghi sau thắng), là phương pháp giải quyết xung đột duy nhất được hỗ trợ trong Cassandra [53], và là một tính năng tùy chọn trong Riak [35].

LWW đạt được mục tiêu hội tụ theo thời gian, nhưng phải trả giá bằng tính bền vững (durability): nếu có nhiều lệnh ghi đồng thời vào cùng một key, ngay cả khi tất cả chúng đều được báo cáo là thành công cho client (vì chúng đã được ghi vào w replica), thì chỉ một trong các lệnh ghi sẽ sống sót còn những lệnh còn lại sẽ bị âm thầm loại bỏ (silently discarded). Hơn nữa, LWW thậm chí có thể loại bỏ cả những lệnh ghi không phải là concurrent, như chúng ta sẽ thảo luận trong mục "Timestamps for ordering events" ở trang 291.

Có một số tình huống, chẳng hạn như caching (lưu đệm), trong đó việc mất các lệnh ghi có lẽ là chấp nhận được. Nếu việc mất dữ liệu là không chấp nhận được, thì LWW là một lựa chọn tồi cho việc giải quyết xung đột. Cách an toàn duy nhất để sử dụng một cơ sở dữ liệu với LWW là đảm bảo rằng một key chỉ được ghi đúng một lần và sau đó được coi như là bất biến (immutable), nhờ vậy tránh được mọi cập nhật đồng thời (concurrent update) vào cùng một key. Ví dụ, một cách được khuyến nghị để sử dụng Cassandra là dùng một UUID làm key, nhờ vậy mỗi thao tác ghi có một key duy nhất [53].

#### The "happens-before" relationship and concurrency — Quan hệ "happens-before" và tính đồng thời

Làm thế nào để chúng ta quyết định liệu hai thao tác có phải là concurrent hay không? Để xây dựng một trực giác, hãy cùng xem một vài ví dụ:

- Trong Figure 5-9, hai lệnh ghi không phải là concurrent: thao tác insert của A xảy ra trước (happens before) thao tác increment của B, bởi vì giá trị được B tăng lên (increment) chính là giá trị đã được A chèn vào (insert). Nói cách khác, thao tác của B được xây dựng dựa trên thao tác của A, nên thao tác của B chắc chắn phải xảy ra muộn hơn. Chúng ta cũng nói rằng B phụ thuộc nhân quả (causally dependent) vào A.
- Mặt khác, hai lệnh ghi trong Figure 5-12 là concurrent: khi mỗi client bắt đầu thao tác của mình, nó không biết rằng một client khác cũng đang thực hiện một thao tác trên cùng một key. Do đó, không có sự phụ thuộc nhân quả (causal dependency) nào giữa các thao tác.

Một thao tác A xảy ra trước (happens before) một thao tác B khác nếu B biết về A, hoặc phụ thuộc vào A, hoặc được xây dựng dựa trên A theo một cách nào đó. Việc một thao tác này có xảy ra trước một thao tác khác hay không chính là chìa khóa để định nghĩa tính đồng thời (concurrency) nghĩa là gì. Trên thực tế, chúng ta có thể đơn giản nói rằng hai thao tác là concurrent nếu không thao tác nào xảy ra trước thao tác kia (tức là không thao tác nào biết về thao tác kia) [54].

Như vậy, mỗi khi bạn có hai thao tác A và B, thì có ba khả năng: hoặc là A đã xảy ra trước B, hoặc là B đã xảy ra trước A, hoặc là A và B là concurrent. Cái mà chúng ta cần là một thuật toán cho chúng ta biết liệu hai thao tác có phải là concurrent hay không. Nếu một thao tác đã xảy ra trước thao tác kia, thì thao tác muộn hơn nên ghi đè thao tác sớm hơn, nhưng nếu các thao tác là concurrent, thì chúng ta có một xung đột cần được giải quyết.

> **Concurrency, Time, and Relativity (Tính đồng thời, Thời gian, và Thuyết tương đối)**
>
> Có vẻ như hai thao tác nên được gọi là concurrent nếu chúng xảy ra "cùng một lúc"—nhưng trên thực tế, việc liệu chúng có thực sự chồng lấn trong thời gian (overlap in time) hay không không quan trọng. Vì các vấn đề với đồng hồ (clock) trong các hệ thống phân tán, thực ra khá khó để nói liệu hai thứ có xảy ra vào đúng cùng một thời điểm hay không—một vấn đề mà chúng ta sẽ thảo luận chi tiết hơn trong Chapter 8.
>
> Để định nghĩa tính đồng thời, thời gian chính xác không quan trọng: chúng ta chỉ đơn giản gọi hai thao tác là concurrent nếu cả hai đều không biết về nhau, bất kể thời gian vật lý (physical time) mà chúng đã xảy ra. Người ta đôi khi tạo ra một mối liên hệ giữa nguyên tắc này và thuyết tương đối hẹp (special theory of relativity) trong vật lý [54], thuyết này đã giới thiệu ý tưởng rằng thông tin không thể truyền đi nhanh hơn tốc độ ánh sáng. Do đó, hai sự kiện xảy ra cách nhau một khoảng cách nào đó không thể nào ảnh hưởng lẫn nhau nếu khoảng thời gian giữa các sự kiện đó ngắn hơn thời gian ánh sáng cần để di chuyển hết khoảng cách giữa chúng.
>
> Trong các hệ thống máy tính, hai thao tác có thể là concurrent ngay cả khi về nguyên tắc tốc độ ánh sáng đã cho phép một thao tác ảnh hưởng đến thao tác kia. Ví dụ, nếu mạng bị chậm hoặc bị gián đoạn vào thời điểm đó, thì hai thao tác có thể xảy ra cách nhau một khoảng thời gian nào đó mà vẫn là concurrent, bởi vì các vấn đề về mạng đã ngăn không cho một thao tác có thể biết về thao tác kia.


#### Capturing the happens-before relationship

Hãy xem xét một thuật toán xác định liệu hai thao tác có là concurrent (đồng thời) hay không, hoặc liệu một thao tác có happened before (xảy ra trước) thao tác kia hay không. Để cho đơn giản, ta hãy bắt đầu với một cơ sở dữ liệu chỉ có một replica (bản sao). Một khi đã tìm ra cách làm điều này trên một replica đơn lẻ, ta có thể tổng quát hóa cách tiếp cận cho một cơ sở dữ liệu leaderless (không có leader) với nhiều replica.

Hình 5-13 cho thấy hai client đồng thời thêm các món vào cùng một giỏ hàng (shopping cart). (Nếu ví dụ đó với bạn có vẻ quá ngớ ngẩn, thì hãy hình dung thay vào đó là hai kiểm soát viên không lưu đồng thời thêm máy bay vào khu vực mà họ đang theo dõi.) Ban đầu, giỏ hàng rỗng. Giữa họ, các client thực hiện năm lần write (ghi) vào cơ sở dữ liệu:

1. Client 1 thêm milk (sữa) vào giỏ. Đây là write đầu tiên cho key đó, nên server lưu trữ nó thành công và gán cho nó version 1. Server cũng phản hồi (echo) giá trị về cho client, kèm theo số version.
2. Client 2 thêm eggs (trứng) vào giỏ, không hề biết rằng client 1 đồng thời đã thêm milk (client 2 cho rằng eggs của nó là món duy nhất trong giỏ). Server gán version 2 cho write này, và lưu trữ eggs và milk thành hai giá trị riêng biệt. Sau đó nó trả về cả hai giá trị cho client, kèm theo số version là 2.
3. Client 1, không hay biết gì về write của client 2, muốn thêm flour (bột) vào giỏ, nên nó nghĩ rằng nội dung hiện tại của giỏ phải là [milk, flour]. Nó gửi giá trị này tới server, kèm theo số version 1 mà server đã đưa cho client 1 trước đó. Server có thể nhận biết từ số version rằng write [milk, flour] thay thế (supersedes) giá trị trước đó là [milk] nhưng nó là concurrent với [eggs]. Vì vậy, server gán version 3 cho [milk, flour], ghi đè (overwrites) giá trị version 1 là [milk], nhưng giữ lại giá trị version 2 là [eggs] và trả về cả hai giá trị còn lại cho client.
4. Trong khi đó, client 2 muốn thêm ham (giăm bông) vào giỏ, không biết rằng client 1 vừa thêm flour. Client 2 đã nhận hai giá trị [milk] và [eggs] từ server trong phản hồi lần trước, nên giờ client merge (gộp) các giá trị đó lại và thêm ham để tạo thành một giá trị mới, [eggs, milk, ham]. Nó gửi giá trị đó tới server, kèm theo số version trước đó là 2. Server phát hiện rằng version 2 ghi đè [eggs] nhưng là concurrent với [milk, flour], nên hai giá trị còn lại là [milk, flour] với version 3, và [eggs, milk, ham] với version 4.
5. Cuối cùng, client 1 muốn thêm bacon (thịt xông khói). Trước đó nó đã nhận [milk, flour] và [eggs] từ server ở version 3, nên nó merge các giá trị đó, thêm bacon, và gửi giá trị cuối cùng [milk, flour, eggs, bacon] tới server, kèm theo số version 3. Điều này ghi đè [milk, flour] (lưu ý rằng [eggs] đã bị ghi đè ở bước trước) nhưng là concurrent với [eggs, milk, ham], nên server giữ lại hai giá trị concurrent đó.

_(Hình 5-13: Biểu đồ cho thấy hai client lần lượt thực hiện năm thao tác write lên cùng một giỏ hàng, với mỗi thao tác kèm theo số version trước đó và các giá trị mà server lưu giữ sau mỗi write.)_

**Hình 5-13.** Việc nắm bắt các phụ thuộc nhân quả (causal dependencies) giữa hai client đồng thời chỉnh sửa một giỏ hàng.

Luồng dữ liệu (dataflow) giữa các thao tác trong Hình 5-13 được minh họa bằng đồ thị trong Hình 5-14. Các mũi tên chỉ ra thao tác nào happened before thao tác nào khác, theo nghĩa là thao tác sau biết về hoặc phụ thuộc vào thao tác trước. Trong ví dụ này, các client không bao giờ hoàn toàn cập nhật (up to date) với dữ liệu trên server, vì luôn luôn có một thao tác khác đang diễn ra đồng thời. Nhưng các phiên bản cũ của giá trị rốt cuộc cũng bị ghi đè, và không có write nào bị mất.

_(Hình 5-14: Đồ thị các phụ thuộc nhân quả trong Hình 5-13, với các mũi tên nối từ thao tác trước tới thao tác sau biết về nó.)_

**Hình 5-14.** Đồ thị các phụ thuộc nhân quả (causal dependencies) trong Hình 5-13.

Lưu ý rằng server có thể xác định liệu hai thao tác có là concurrent hay không bằng cách nhìn vào các số version—nó không cần phải diễn giải bản thân giá trị (do đó giá trị có thể là bất kỳ cấu trúc dữ liệu nào). Thuật toán hoạt động như sau:

- Server duy trì một số version cho mỗi key, tăng số version mỗi khi key đó được write, và lưu trữ số version mới cùng với giá trị được ghi.
- Khi một client read (đọc) một key, server trả về tất cả các giá trị chưa bị ghi đè, cũng như số version mới nhất. Một client phải read một key trước khi writing.
- Khi một client writes một key, nó phải bao gồm số version từ lần read trước đó, và nó phải merge với nhau tất cả các giá trị mà nó đã nhận trong lần read trước đó. (Phản hồi từ một write request có thể giống như một read, trả về tất cả các giá trị hiện tại, điều này cho phép ta nối chuỗi (chain) nhiều lần write như trong ví dụ giỏ hàng.)
- Khi server nhận một write với một số version cụ thể, nó có thể ghi đè tất cả các giá trị có số version đó hoặc thấp hơn (vì nó biết rằng các giá trị đó đã được merge vào giá trị mới), nhưng nó phải giữ lại tất cả các giá trị có số version cao hơn (vì các giá trị đó là concurrent với write đang đến).

Khi một write bao gồm số version từ một lần read trước đó, điều đó cho ta biết write này dựa trên trạng thái trước đó nào. Nếu bạn thực hiện một write mà không bao gồm số version, thì nó là concurrent với tất cả các write khác, nên nó sẽ không ghi đè bất cứ thứ gì—nó chỉ đơn giản được trả về như một trong các giá trị ở những lần read sau đó.

#### Merging concurrently written values

Thuật toán này đảm bảo rằng không có dữ liệu nào bị âm thầm loại bỏ (silently dropped), nhưng đáng tiếc là nó đòi hỏi các client phải làm thêm một số việc: nếu nhiều thao tác xảy ra đồng thời, các client phải dọn dẹp sau đó bằng cách merge các giá trị được ghi đồng thời (concurrently written values). Riak gọi các giá trị concurrent này là siblings (anh chị em).

Merge các giá trị sibling về cơ bản là cùng một vấn đề như conflict resolution (giải quyết xung đột) trong multi-leader replication, mà ta đã thảo luận trước đó (xem "Handling Write Conflicts" ở trang 171). Một cách tiếp cận đơn giản là chỉ chọn một trong các giá trị dựa trên số version hoặc timestamp (dấu thời gian) (last write wins—write cuối cùng thắng), nhưng điều đó ngụ ý việc mất dữ liệu. Vì vậy, bạn có thể cần làm điều gì đó thông minh hơn trong mã ứng dụng (application code).

Với ví dụ về một giỏ hàng, một cách tiếp cận hợp lý để merge các sibling là chỉ lấy phần hợp (union). Trong Hình 5-14, hai sibling cuối cùng là [milk, flour, eggs, bacon] và [eggs, milk, ham]; lưu ý rằng milk và eggs xuất hiện ở cả hai, mặc dù mỗi món chỉ được write một lần. Giá trị đã merge có thể là một thứ như [milk, flour, eggs, bacon, ham], không có trùng lặp.

Tuy nhiên, nếu bạn muốn cho phép mọi người cũng có thể xóa các món khỏi giỏ của họ, chứ không chỉ thêm vào, thì việc lấy union của các sibling có thể không cho ra kết quả đúng: nếu bạn merge hai giỏ sibling và một món đã bị xóa chỉ trong một trong hai giỏ, thì món bị xóa đó sẽ tái xuất hiện trong union của các sibling [37]. Để ngăn chặn vấn đề này, một món không thể chỉ đơn giản bị xóa khỏi cơ sở dữ liệu khi nó được loại bỏ; thay vào đó, hệ thống phải để lại một marker (dấu) với một số version thích hợp để chỉ ra rằng món đó đã bị loại bỏ khi merge các sibling. Một marker xóa như vậy được gọi là tombstone (bia mộ — dấu đánh dấu một bản ghi đã bị xóa). (Trước đây ta đã thấy tombstone trong bối cảnh log compaction (nén log) ở "Hash Indexes" trang 72.)

Vì việc merge các sibling trong mã ứng dụng là phức tạp và dễ sai, nên có một số nỗ lực nhằm thiết kế các cấu trúc dữ liệu có thể thực hiện việc merge này một cách tự động, như đã thảo luận trong "Automatic Conflict Resolution" ở trang 174. Ví dụ, hỗ trợ kiểu dữ liệu (datatype) của Riak sử dụng một họ các cấu trúc dữ liệu gọi là CRDTs (Conflict-free Replicated Data Types — kiểu dữ liệu sao chép không xung đột) [38, 39, 55] có thể tự động merge các sibling theo những cách hợp lý, bao gồm cả việc bảo toàn các thao tác xóa.

#### Version vectors

Ví dụ trong Hình 5-13 chỉ sử dụng một replica đơn lẻ. Thuật toán thay đổi như thế nào khi có nhiều replica, nhưng không có leader?

Hình 5-13 sử dụng một số version đơn lẻ để nắm bắt các phụ thuộc giữa các thao tác, nhưng điều đó là không đủ khi có nhiều replica đồng thời chấp nhận các write. Thay vào đó, ta cần sử dụng một số version cho mỗi replica cũng như cho mỗi key. Mỗi replica tăng số version của chính nó khi xử lý một write, và cũng theo dõi các số version mà nó đã thấy từ mỗi replica khác. Thông tin này chỉ ra những giá trị nào cần ghi đè và những giá trị nào cần giữ lại như các sibling. Tập hợp các số version từ tất cả các replica được gọi là version vector (vec-tơ phiên bản) [56].

Một vài biến thể của ý tưởng này đang được sử dụng, nhưng thú vị nhất có lẽ là dotted version vector (vec-tơ phiên bản có chấm) [57], được dùng trong Riak 2.0 [58, 59]. Ta sẽ không đi vào chi tiết, nhưng cách nó hoạt động khá giống với những gì ta đã thấy trong ví dụ giỏ hàng của mình.

Giống như các số version trong Hình 5-13, các version vector được gửi từ các replica của cơ sở dữ liệu tới các client khi các giá trị được read, và cần được gửi trở lại cho cơ sở dữ liệu khi một giá trị sau đó được write. (Riak mã hóa version vector thành một chuỗi mà nó gọi là causal context—ngữ cảnh nhân quả.) Version vector cho phép cơ sở dữ liệu phân biệt giữa các overwrite (ghi đè) và các concurrent write (write đồng thời).

Ngoài ra, giống như trong ví dụ một-replica, ứng dụng có thể cần merge các sibling. Cấu trúc version vector đảm bảo rằng việc read từ một replica và sau đó write trở lại một replica khác là an toàn. Làm như vậy có thể dẫn đến việc các sibling được tạo ra, nhưng không có dữ liệu nào bị mất miễn là các sibling được merge một cách đúng đắn.

> **Version vectors và vector clocks**
>
> Một version vector đôi khi cũng được gọi là một vector clock (đồng hồ vec-tơ), mặc dù chúng không hoàn toàn giống nhau. Sự khác biệt là tinh tế—vui lòng xem các tham chiếu để biết chi tiết [57, 60, 61]. Nói ngắn gọn, khi so sánh trạng thái của các replica, version vector là cấu trúc dữ liệu đúng để sử dụng.


## Summary (Tóm tắt)

Trong chương này chúng ta đã xem xét vấn đề replication (nhân bản dữ liệu). Replication có thể phục vụ một số mục đích:

High availability (tính sẵn sàng cao)

Giữ cho hệ thống tiếp tục chạy, ngay cả khi một máy (hoặc vài máy, hoặc cả một datacenter — trung tâm dữ liệu) bị sập.

Disconnected operation (hoạt động khi mất kết nối)

Cho phép một ứng dụng tiếp tục làm việc khi có gián đoạn mạng (network interruption).

Latency (độ trễ)

Đặt dữ liệu ở vị trí địa lý gần với người dùng, để người dùng có thể tương tác với nó nhanh hơn.

Scalability (khả năng mở rộng)

Có thể xử lý một khối lượng đọc (read) lớn hơn mức mà một máy đơn lẻ có thể xử lý, bằng cách thực hiện các thao tác đọc trên các replica (bản sao).

Mặc dù là một mục tiêu đơn giản — giữ một bản sao của cùng dữ liệu trên nhiều máy — replication hóa ra lại là một bài toán cực kỳ hóc búa. Nó đòi hỏi phải suy nghĩ cẩn thận về concurrency (tính đồng thời) và về tất cả những điều có thể trở nên trục trặc, cũng như xử lý các hậu quả của những lỗi đó. Ở mức tối thiểu, chúng ta cần phải xử lý các node (nút) không sẵn sàng và các gián đoạn mạng (và đó còn chưa tính đến những kiểu lỗi nguy hiểm âm thầm hơn, chẳng hạn như sự hư hỏng dữ liệu thầm lặng do lỗi phần mềm gây ra).

Chúng ta đã thảo luận ba cách tiếp cận chính đối với replication:

Single-leader replication (nhân bản một leader)

Các client (máy khách) gửi tất cả các thao tác ghi (write) tới một node duy nhất (leader), node này gửi một luồng các sự kiện thay đổi dữ liệu (data change events) tới các replica khác (các follower). Các thao tác đọc có thể được thực hiện trên bất kỳ replica nào, nhưng các thao tác đọc từ các follower có thể trả về dữ liệu cũ (stale).

Multi-leader replication (nhân bản nhiều leader)

Các client gửi mỗi thao tác ghi tới một trong nhiều node leader, bất kỳ node nào trong số đó cũng có thể chấp nhận các thao tác ghi. Các leader gửi các luồng sự kiện thay đổi dữ liệu cho nhau và cho bất kỳ node follower nào.

Leaderless replication (nhân bản không leader)

Các client gửi mỗi thao tác ghi tới nhiều node, và đọc từ nhiều node song song nhằm phát hiện và sửa chữa các node có dữ liệu cũ (stale).

Mỗi cách tiếp cận đều có những ưu điểm và nhược điểm. Single-leader replication phổ biến bởi vì nó khá dễ hiểu và không có chuyện giải quyết xung đột (conflict resolution) nào phải lo lắng. Multi-leader và leaderless replication có thể bền vững (robust) hơn khi có sự hiện diện của các node lỗi, các gián đoạn mạng, và các đợt tăng vọt độ trễ (latency spikes) — với cái giá là khó suy luận hơn và chỉ cung cấp những bảo đảm về tính nhất quán (consistency guarantees) rất yếu.

Replication có thể là synchronous (đồng bộ) hoặc asynchronous (bất đồng bộ), điều này có ảnh hưởng sâu sắc đến hành vi của hệ thống khi có lỗi. Mặc dù asynchronous replication có thể nhanh khi hệ thống đang chạy trơn tru, điều quan trọng là phải hình dung ra điều gì sẽ xảy ra khi replication lag (độ trễ nhân bản) tăng lên và các máy chủ gặp sự cố. Nếu một leader gặp sự cố và bạn thăng cấp (promote) một follower được cập nhật theo kiểu bất đồng bộ lên làm leader mới, thì dữ liệu vừa mới được commit (xác nhận) gần đây có thể bị mất.

Chúng ta đã xem xét một số hiệu ứng kỳ lạ có thể được gây ra bởi replication lag, và chúng ta đã thảo luận một vài consistency model (mô hình nhất quán) hữu ích cho việc quyết định một ứng dụng nên hành xử như thế nào dưới điều kiện replication lag:

Read-after-write consistency (tính nhất quán đọc-sau-khi-ghi)

Người dùng luôn phải nhìn thấy dữ liệu mà chính họ đã gửi lên.

Monotonic reads (đọc đơn điệu)

Sau khi người dùng đã nhìn thấy dữ liệu tại một thời điểm nào đó, về sau họ không nên nhìn thấy dữ liệu từ một thời điểm sớm hơn.

Consistent prefix reads (đọc tiền tố nhất quán)

Người dùng nên nhìn thấy dữ liệu ở một trạng thái có ý nghĩa về mặt nhân quả (causal): ví dụ, nhìn thấy một câu hỏi và câu trả lời của nó theo đúng thứ tự.

Cuối cùng, chúng ta đã thảo luận các vấn đề concurrency vốn có trong các cách tiếp cận multi-leader và leaderless replication: bởi vì chúng cho phép nhiều thao tác ghi xảy ra một cách đồng thời (concurrently), nên các xung đột (conflict) có thể xảy ra. Chúng ta đã xem xét một thuật toán mà một cơ sở dữ liệu có thể sử dụng để xác định liệu một thao tác có happened before (xảy ra trước) một thao tác khác hay không, hoặc liệu chúng có xảy ra một cách đồng thời (concurrently) hay không. Chúng ta cũng đã đề cập sơ qua đến các phương pháp giải quyết xung đột bằng cách hợp nhất (merging) các cập nhật đồng thời lại với nhau.

Trong chương tiếp theo chúng ta sẽ tiếp tục xem xét dữ liệu được phân tán trên nhiều máy, thông qua thứ đối ứng (counterpart) với replication: việc chia một tập dữ liệu lớn thành các partition (phân vùng).


