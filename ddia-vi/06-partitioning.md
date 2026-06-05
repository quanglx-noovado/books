# Chapter 6 — Partitioning (Phân vùng)

> Bản dịch tiếng Việt sách **"Designing Data-Intensive Applications"** (Martin Kleppmann, O'Reilly 2017). Dịch **đầy đủ, không lược bỏ** (đã qua bước verify đối chiếu); giữ nguyên thuật ngữ chuyên ngành tiếng Anh, kèm giải thích _in nghiêng_ ở những chỗ khó. Phần References được lược bỏ. Dùng cho mục đích học cá nhân.

> Rõ ràng, chúng ta phải thoát khỏi lối tư duy tuần tự và không tự giới hạn mình vào những chiếc máy tính. Chúng ta phải phát biểu các định nghĩa và đưa ra các thứ tự ưu tiên cũng như các mô tả về dữ liệu. Chúng ta phải phát biểu các mối quan hệ (relationships), chứ không phải các thủ tục (procedures).
>
> — Grace Murray Hopper, *Management and the Computer of the Future* (1962)

Trong Chương 5 chúng ta đã thảo luận về replication (sao chép) — tức là việc có nhiều bản sao của cùng một dữ liệu trên các node (nút) khác nhau. Đối với những tập dữ liệu rất lớn, hoặc lượng truy vấn (query throughput) rất cao, điều đó là chưa đủ: chúng ta cần chia nhỏ dữ liệu thành các partition (phân vùng), còn được gọi là sharding (phân mảnh).[^i]

> **Sự nhầm lẫn về thuật ngữ**
>
> Cái mà ở đây chúng ta gọi là partition thì được gọi là *shard* trong MongoDB, Elasticsearch và SolrCloud; nó được gọi là *region* trong HBase, là *tablet* trong Bigtable, là *vnode* trong Cassandra và Riak, và là *vBucket* trong Couchbase. Tuy nhiên, *partitioning* là thuật ngữ phổ biến và được công nhận rộng rãi nhất, nên chúng ta sẽ dùng thuật ngữ này.

Thông thường, các partition được định nghĩa theo cách sao cho mỗi mẩu dữ liệu (mỗi record, mỗi hàng, hoặc mỗi document) thuộc về đúng một partition duy nhất. Có nhiều cách khác nhau để đạt được điều này, và chúng ta sẽ thảo luận sâu trong chương này. Trên thực tế, mỗi partition giống như một cơ sở dữ liệu nhỏ độc lập của riêng nó, mặc dù cơ sở dữ liệu vẫn có thể hỗ trợ những thao tác tác động đến nhiều partition cùng một lúc.

Lý do chính khiến ta muốn partition dữ liệu là khả năng mở rộng (scalability). Các partition khác nhau có thể được đặt trên các node khác nhau trong một cụm (cluster) theo kiến trúc shared-nothing (không chia sẻ tài nguyên) (xem phần giới thiệu của Phần II để biết định nghĩa về shared nothing). Nhờ vậy, một tập dữ liệu lớn có thể được phân tán trên nhiều ổ đĩa, và tải truy vấn có thể được phân tán trên nhiều bộ xử lý.

Đối với những truy vấn chỉ thao tác trên một partition duy nhất, mỗi node có thể độc lập thực thi truy vấn cho partition của riêng nó, nên có thể mở rộng query throughput (lượng truy vấn xử lý được) bằng cách thêm nhiều node hơn. Những truy vấn lớn và phức tạp có khả năng được song song hóa (parallelized) trên nhiều node, mặc dù việc này khó hơn đáng kể.

Các cơ sở dữ liệu được partition đã được tiên phong từ những năm 1980 bởi các sản phẩm như Teradata và Tandem NonStop SQL [1], và gần đây được khám phá lại bởi các cơ sở dữ liệu NoSQL và các kho dữ liệu (data warehouse) dựa trên Hadoop. Một số hệ thống được thiết kế cho các tải công việc giao dịch (transactional workloads), số khác cho phân tích (analytics) (xem mục “Transaction Processing or Analytics?” ở trang 90): sự khác biệt này ảnh hưởng đến cách hệ thống được tinh chỉnh, nhưng các nguyên lý cơ bản của partitioning đều áp dụng cho cả hai loại tải công việc.

Trong chương này, đầu tiên chúng ta sẽ xem xét các cách tiếp cận khác nhau để partition những tập dữ liệu lớn, và quan sát cách việc lập chỉ mục (indexing) dữ liệu tương tác với partitioning. Sau đó chúng ta sẽ nói về rebalancing (tái cân bằng), điều cần thiết nếu bạn muốn thêm hoặc bớt node trong cụm của mình. Cuối cùng, chúng ta sẽ có một cái nhìn tổng quan về cách các cơ sở dữ liệu định tuyến (route) các yêu cầu đến đúng partition và thực thi truy vấn.

## Partitioning and Replication (Phân vùng và Sao chép)

Partitioning thường được kết hợp với replication sao cho các bản sao của mỗi partition được lưu trữ trên nhiều node. Điều này có nghĩa là, mặc dù mỗi record thuộc về đúng một partition duy nhất, nó vẫn có thể được lưu trữ trên một vài node khác nhau để có khả năng chịu lỗi (fault tolerance).

Một node có thể lưu trữ nhiều hơn một partition. Nếu sử dụng mô hình replication leader–follower (chủ–theo sau), thì sự kết hợp giữa partitioning và replication có thể trông giống như Hình 6-1. Leader của mỗi partition được gán cho một node, còn các follower của nó được gán cho các node khác. Mỗi node có thể là leader cho một số partition và là follower cho các partition khác.

Mọi điều chúng ta đã thảo luận trong Chương 5 về replication của các cơ sở dữ liệu đều áp dụng tương tự cho replication của các partition. Việc lựa chọn lược đồ partitioning (partitioning scheme) phần lớn độc lập với việc lựa chọn lược đồ replication, nên chúng ta sẽ giữ mọi thứ đơn giản và bỏ qua replication trong chương này.

_(Hình 6-1: Kết hợp replication và partitioning — mỗi node vừa đóng vai trò leader cho một số partition, vừa đóng vai trò follower cho các partition khác. Sơ đồ minh họa nhiều node, mỗi node chứa các partition, trong đó có partition là leader và có partition là follower được sao chép từ các node khác.)_

**Hình 6-1. Kết hợp replication và partitioning: mỗi node đóng vai trò leader cho một số partition và follower cho các partition khác.**

## Partitioning of Key-Value Data (Phân vùng dữ liệu Key-Value)

Giả sử bạn có một lượng dữ liệu lớn, và bạn muốn partition nó. Làm thế nào để bạn quyết định lưu record nào trên node nào?

Mục tiêu của chúng ta khi partitioning là phân tán dữ liệu và tải truy vấn một cách đồng đều trên các node. Nếu mỗi node nhận một phần công bằng, thì — về mặt lý thuyết — 10 node lẽ ra phải có khả năng xử lý lượng dữ liệu gấp 10 lần và lượng đọc/ghi (read and write throughput) gấp 10 lần so với một node đơn lẻ (tạm thời bỏ qua replication).

Nếu việc partitioning không công bằng, khiến một số partition có nhiều dữ liệu hoặc nhiều truy vấn hơn các partition khác, thì ta gọi đó là skewed (lệch, mất cân bằng). Sự hiện diện của skew (độ lệch) làm cho partitioning kém hiệu quả hơn nhiều. Trong trường hợp cực đoan, toàn bộ tải có thể dồn hết vào một partition, khiến 9 trong số 10 node ở trạng thái nhàn rỗi và nút thắt cổ chai (bottleneck) của bạn chính là cái node duy nhất đang bận rộn. Một partition có tải cao một cách không cân xứng được gọi là hot spot (điểm nóng).

Cách tiếp cận đơn giản nhất để tránh hot spot là gán các record cho các node một cách ngẫu nhiên. Cách đó sẽ phân tán dữ liệu khá đồng đều trên các node, nhưng nó có một nhược điểm lớn: khi bạn cố đọc một mục cụ thể nào đó, bạn không có cách nào biết được nó nằm trên node nào, nên bạn phải truy vấn tất cả các node song song.

Chúng ta có thể làm tốt hơn. Hãy tạm giả định rằng bạn có một mô hình dữ liệu key-value đơn giản, trong đó bạn luôn truy cập một record thông qua khóa chính (primary key) của nó. Ví dụ, trong một cuốn bách khoa toàn thư bằng giấy kiểu cũ, bạn tra cứu một mục từ theo tiêu đề của nó; vì tất cả các mục từ đều được sắp xếp theo thứ tự bảng chữ cái theo tiêu đề, nên bạn có thể nhanh chóng tìm thấy mục mình đang cần.

### Partitioning by Key Range

Một cách để partition là gán một dải khóa liên tục (key range — từ một giá trị nhỏ nhất nào đó đến một giá trị lớn nhất nào đó) cho mỗi partition, giống như các tập sách của một bộ bách khoa toàn thư bằng giấy (Hình 6-2). Nếu bạn biết ranh giới giữa các dải, bạn có thể dễ dàng xác định partition nào chứa một khóa cho trước. Và nếu bạn còn biết partition nào được gán cho node nào, thì bạn có thể gửi yêu cầu trực tiếp đến đúng node cần thiết (hoặc, trong trường hợp bộ bách khoa toàn thư, chọn đúng cuốn sách trên kệ).

_(Hình 6-2: Một bộ bách khoa toàn thư bản in được partition theo key range. Mỗi tập sách bao quát một dải các chữ cái bắt đầu, ví dụ tập 1 chứa các từ bắt đầu bằng A và B, còn tập 12 chứa các từ bắt đầu bằng T, U, V, X, Y, Z.)_

**Hình 6-2. Một bộ bách khoa toàn thư bản in được partition theo key range.**

Các dải khóa không nhất thiết phải có khoảng cách đều nhau, vì dữ liệu của bạn có thể không được phân bố đồng đều. Ví dụ, trong Hình 6-2, tập 1 chứa các từ bắt đầu bằng A và B, nhưng tập 12 lại chứa các từ bắt đầu bằng T, U, V, X, Y và Z. Nếu chỉ đơn giản là mỗi tập sách ứng với hai chữ cái của bảng chữ cái thì sẽ dẫn đến việc một số tập dày hơn hẳn các tập khác. Để phân bố dữ liệu đồng đều, các ranh giới partition cần phải thích ứng với dữ liệu.

Các ranh giới partition có thể được chọn thủ công bởi người quản trị (administrator), hoặc cơ sở dữ liệu có thể tự động chọn chúng (chúng ta sẽ thảo luận chi tiết hơn về các lựa chọn ranh giới partition trong mục “Rebalancing Partitions” ở trang 209). Chiến lược partitioning này được sử dụng bởi Bigtable, phiên bản mã nguồn mở tương đương của nó là HBase [2, 3], RethinkDB, và MongoDB ở các phiên bản trước 2.4 [4].

Trong mỗi partition, chúng ta có thể giữ các khóa theo thứ tự đã sắp xếp (sorted order) (xem mục “SSTables and LSM-Trees” ở trang 76). Điều này có ưu điểm là việc quét theo dải (range scans) trở nên dễ dàng, và bạn có thể coi khóa như một chỉ mục ghép (concatenated index) để lấy về nhiều record có liên quan trong một truy vấn duy nhất (xem mục “Multi-column indexes” ở trang 87). Ví dụ, hãy xem xét một ứng dụng lưu trữ dữ liệu từ một mạng lưới các cảm biến (sensors), trong đó khóa là dấu thời gian (timestamp) của lần đo (năm-tháng-ngày-giờ-phút-giây). Range scans rất hữu ích trong trường hợp này, vì chúng cho phép bạn dễ dàng lấy về, chẳng hạn, tất cả các số đo trong một tháng cụ thể.

Tuy nhiên, nhược điểm của việc partitioning theo key range là một số mẫu truy cập (access patterns) nhất định có thể dẫn đến hot spot. Nếu khóa là một timestamp, thì các partition tương ứng với các dải thời gian — ví dụ, mỗi partition ứng với một ngày. Đáng tiếc là, vì chúng ta ghi dữ liệu từ các cảm biến vào cơ sở dữ liệu ngay khi các lần đo diễn ra, nên tất cả các thao tác ghi đều dồn hết vào cùng một partition (partition của ngày hôm nay), khiến partition đó có thể bị quá tải vì ghi trong khi các partition khác lại nhàn rỗi [5].

Để tránh vấn đề này trong cơ sở dữ liệu cảm biến, bạn cần sử dụng một thứ gì đó khác thay vì timestamp làm thành phần đầu tiên của khóa. Ví dụ, bạn có thể thêm tiền tố (prefix) là tên cảm biến vào trước mỗi timestamp, sao cho việc partitioning được thực hiện trước tiên theo tên cảm biến và sau đó mới theo thời gian. Giả sử bạn có nhiều cảm biến cùng hoạt động đồng thời, thì tải ghi rốt cuộc sẽ được trải đều hơn trên các partition. Bây giờ, khi bạn muốn lấy về giá trị của nhiều cảm biến trong một khoảng thời gian, bạn cần thực hiện một range query (truy vấn theo dải) riêng cho mỗi tên cảm biến.

[^i]: Partitioning, như được thảo luận trong chương này, là một cách cố ý chia nhỏ một cơ sở dữ liệu lớn thành những cơ sở dữ liệu nhỏ hơn. Nó hoàn toàn không liên quan đến network partitions (netsplits) — một loại lỗi trong mạng giữa các node. Chúng ta sẽ thảo luận về những lỗi như vậy trong Chương 8.


### Partitioning by Hash of Key (Phân vùng theo hàm băm của khóa)

Vì rủi ro skew (lệch dữ liệu) và hot spot (điểm nóng) này, nhiều distributed datastore (kho dữ liệu phân tán) sử dụng một hash function (hàm băm) để xác định partition cho một khóa cho trước.

Một hash function tốt sẽ nhận dữ liệu bị skew và làm cho nó phân bố đều. Giả sử bạn có một hash function 32-bit nhận đầu vào là một chuỗi. Mỗi khi bạn đưa cho nó một chuỗi mới, nó trả về một con số dường như ngẫu nhiên nằm trong khoảng từ 0 đến 2³² − 1. Ngay cả khi các chuỗi đầu vào rất giống nhau, các giá trị băm của chúng vẫn được phân bố đều trên toàn bộ dải số đó.

Đối với mục đích phân vùng, hash function không cần phải đủ mạnh về mặt mật mã (cryptographically strong): ví dụ, Cassandra và MongoDB dùng MD5, còn Voldemort dùng hàm Fowler–Noll–Vo. Nhiều ngôn ngữ lập trình có sẵn các hash function đơn giản tích hợp (vì chúng được dùng cho hash table — bảng băm), nhưng những hàm này có thể không phù hợp cho việc phân vùng: ví dụ, trong `Object.hashCode()` của Java và `Object#hash` của Ruby, cùng một khóa có thể có giá trị băm khác nhau ở các process (tiến trình) khác nhau [6].

Khi đã có một hash function phù hợp cho các khóa, bạn có thể gán cho mỗi partition một dải các giá trị băm (thay vì một dải các khóa), và mỗi khóa có giá trị băm rơi vào dải của một partition sẽ được lưu trong partition đó. Điều này được minh họa trong Figure 6-3.

_(Hình 6-3: Sơ đồ minh họa việc phân vùng theo hàm băm của khóa. Khóa đầu vào — ví dụ tên người dùng — được đưa qua hàm băm MD5 để cho ra một giá trị băm; mỗi partition phụ trách một dải giá trị băm liên tục, ví dụ partition 0 giữ dải 0x0000…đến 0x3FFF, partition 1 giữ dải 0x4000…đến 0x7FFF, và cứ thế tiếp tục, nhờ đó các khóa được rải đều giữa các partition.)_

**Figure 6-3. Partitioning by hash of key.** _(Phân vùng theo hàm băm của khóa.)_

Kỹ thuật này phân bố các khóa khá đều giữa các partition. Các ranh giới partition (partition boundaries) có thể được đặt cách đều nhau, hoặc chúng có thể được chọn theo kiểu giả ngẫu nhiên (pseudorandomly) (trong trường hợp đó kỹ thuật này đôi khi được gọi là consistent hashing — băm nhất quán).

> **Consistent Hashing (Băm nhất quán)**
>
> Consistent hashing, theo định nghĩa của Karger và cộng sự [7], là một cách phân bố tải đồng đều trên một hệ thống cache (bộ nhớ đệm) quy mô toàn Internet, chẳng hạn như một content delivery network (CDN — mạng phân phối nội dung). Nó sử dụng các ranh giới partition được chọn ngẫu nhiên để tránh nhu cầu phải có sự điều khiển tập trung hoặc distributed consensus (đồng thuận phân tán). Lưu ý rằng từ "consistent" (nhất quán) ở đây không liên quan gì đến replica consistency (tính nhất quán của bản sao, xem Chương 5) hay ACID consistency (tính nhất quán ACID, xem Chương 7), mà thay vào đó mô tả một cách tiếp cận cụ thể đối với việc rebalancing (tái cân bằng).
>
> Như chúng ta sẽ thấy trong mục "Rebalancing Partitions" ở trang 209, cách tiếp cận cụ thể này thực ra không hoạt động tốt lắm đối với các cơ sở dữ liệu [8], nên nó hiếm khi được dùng trong thực tế (tài liệu của một số cơ sở dữ liệu vẫn còn nhắc đến consistent hashing, nhưng thường là không chính xác). Vì điều này gây nhầm lẫn nhiều như vậy, tốt nhất nên tránh thuật ngữ consistent hashing và chỉ gọi nó là hash partitioning (phân vùng theo hàm băm) mà thôi.

Tuy nhiên, đáng tiếc là khi dùng hàm băm của khóa để phân vùng, chúng ta đánh mất một tính chất hay ho của key-range partitioning (phân vùng theo dải khóa): khả năng thực hiện range query (truy vấn theo dải) một cách hiệu quả. Những khóa từng nằm kề nhau giờ đây bị rải rác trên tất cả các partition, nên thứ tự sắp xếp (sort order) của chúng bị mất. Trong MongoDB, nếu bạn đã bật chế độ hash-based sharding (sharding dựa trên hàm băm), thì bất kỳ range query nào cũng phải được gửi tới tất cả các partition [4]. Range query trên primary key (khóa chính) không được hỗ trợ bởi Riak [9], Couchbase [10], hay Voldemort.

Cassandra đạt được một sự thỏa hiệp giữa hai chiến lược phân vùng [11, 12, 13]. Một bảng trong Cassandra có thể được khai báo với một compound primary key (khóa chính phức hợp) gồm nhiều cột. Chỉ phần đầu tiên của khóa đó được băm để xác định partition, còn các cột khác được dùng như một concatenated index (chỉ mục nối) để sắp xếp dữ liệu trong các SSTable của Cassandra. Do đó, một truy vấn không thể tìm kiếm trên một dải giá trị trong cột đầu tiên của một compound key, nhưng nếu nó chỉ định một giá trị cố định cho cột đầu tiên, thì nó có thể thực hiện một range scan (quét theo dải) hiệu quả trên các cột còn lại của khóa.

Cách tiếp cận concatenated index cho phép xây dựng một mô hình dữ liệu thanh lịch cho các quan hệ một-nhiều (one-to-many). Ví dụ, trên một trang mạng xã hội, một người dùng có thể đăng nhiều bài cập nhật. Nếu primary key cho các bài cập nhật được chọn là `(user_id, update_timestamp)`, thì bạn có thể truy xuất hiệu quả tất cả các bài cập nhật do một người dùng cụ thể tạo ra trong một khoảng thời gian nào đó, được sắp xếp theo timestamp. Những người dùng khác nhau có thể được lưu trên các partition khác nhau, nhưng trong phạm vi mỗi người dùng, các bài cập nhật được lưu theo thứ tự timestamp trên một partition duy nhất.

### Skewed Workloads and Relieving Hot Spots (Workload bị lệch và làm dịu các điểm nóng)

Như đã thảo luận, việc băm một khóa để xác định partition của nó có thể giúp giảm hot spot. Tuy nhiên, nó không thể tránh được hot spot hoàn toàn: trong trường hợp cực đoan khi mọi thao tác đọc và ghi đều nhắm vào cùng một khóa, bạn vẫn rốt cuộc có tất cả các request được định tuyến tới cùng một partition.

Loại workload (khối lượng công việc) này có lẽ là bất thường, nhưng không phải là chưa từng nghe nói tới: ví dụ, trên một trang mạng xã hội, một người dùng nổi tiếng với hàng triệu người theo dõi có thể gây ra một cơn bão hoạt động khi họ làm điều gì đó [14]. Sự kiện này có thể dẫn đến một lượng lớn thao tác ghi vào cùng một khóa (mà khóa ở đây có lẽ là user ID của người nổi tiếng, hoặc ID của hành động mà mọi người đang bình luận về nó). Việc băm khóa không giúp ích được, vì giá trị băm của hai ID giống hệt nhau thì vẫn giống nhau.

Ngày nay, hầu hết các hệ thống dữ liệu không có khả năng tự động bù trừ cho một workload bị skew nghiêm trọng đến vậy, nên trách nhiệm giảm skew thuộc về ứng dụng. Ví dụ, nếu biết rằng một khóa nào đó rất "nóng", một kỹ thuật đơn giản là thêm một con số ngẫu nhiên vào đầu hoặc cuối của khóa. Chỉ cần một con số ngẫu nhiên thập phân hai chữ số là đủ để chia đều các thao tác ghi vào khóa đó ra thành 100 khóa khác nhau, cho phép những khóa đó được phân bố tới các partition khác nhau.

Tuy nhiên, khi đã chia các thao tác ghi ra thành các khóa khác nhau, thì bất kỳ thao tác đọc nào giờ đây cũng phải làm thêm việc, vì chúng phải đọc dữ liệu từ cả 100 khóa rồi kết hợp lại. Kỹ thuật này cũng đòi hỏi thêm công việc ghi chép theo dõi (bookkeeping): chỉ hợp lý khi gắn con số ngẫu nhiên cho một số ít khóa "nóng" mà thôi; còn đối với phần lớn các khóa có throughput ghi (write throughput) thấp thì điều này sẽ là chi phí phụ trội không cần thiết. Do đó, bạn cũng cần có cách nào đó để theo dõi xem những khóa nào đang được chia tách.

Có lẽ trong tương lai, các hệ thống dữ liệu sẽ có khả năng tự động phát hiện và bù trừ cho các workload bị skew; nhưng hiện tại, bạn cần phải cân nhắc kỹ các đánh đổi (trade-off) cho ứng dụng của riêng mình.


## Partitioning and Secondary Indexes (Phân vùng và Secondary Index)

Các sơ đồ partitioning (phân vùng) mà chúng ta đã thảo luận cho đến nay đều dựa trên mô hình dữ liệu key-value (khóa-giá trị). Nếu các bản ghi (record) chỉ được truy cập thông qua primary key (khóa chính) của chúng, ta có thể xác định partition từ key đó và dùng nó để định tuyến (route) các yêu cầu đọc và ghi đến đúng partition chịu trách nhiệm cho key đó.

Tình huống trở nên phức tạp hơn nếu có liên quan đến secondary index (chỉ mục phụ) (xem thêm phần "Other Indexing Structures" ở trang 85). Một secondary index thường không định danh một bản ghi một cách duy nhất, mà đúng hơn là một cách để tìm kiếm các lần xuất hiện của một giá trị cụ thể: tìm tất cả các hành động của user 123, tìm tất cả các bài viết chứa từ _hogwash_, tìm tất cả những chiếc xe có màu đỏ, v.v.

Secondary index là thứ thiết yếu (bread and butter) của các cơ sở dữ liệu quan hệ (relational database), và chúng cũng phổ biến trong các document database (cơ sở dữ liệu tài liệu) nữa. Nhiều key-value store (chẳng hạn như HBase và Voldemort) đã tránh dùng secondary index vì độ phức tạp triển khai gia tăng của chúng, nhưng một số (chẳng hạn như Riak) đã bắt đầu thêm chúng vào vì chúng rất hữu ích cho việc mô hình hóa dữ liệu. Và cuối cùng, secondary index chính là lý do tồn tại (raison d'être) của các search server (máy chủ tìm kiếm) như Solr và Elasticsearch.

Vấn đề với secondary index là chúng không ánh xạ một cách gọn gàng sang các partition. Có hai cách tiếp cận chính để partitioning một cơ sở dữ liệu có secondary index: document-based partitioning (phân vùng dựa trên tài liệu) và term-based partitioning (phân vùng dựa trên term).

### Partitioning Secondary Indexes by Document (local index)

Ví dụ, hãy tưởng tượng bạn đang vận hành một website bán xe ô tô đã qua sử dụng (được minh họa trong Figure 6-4). Mỗi listing (mục rao bán) có một ID duy nhất—gọi nó là document ID—và bạn partitioning cơ sở dữ liệu theo document ID (ví dụ, các ID từ 0 đến 499 nằm trong partition 0, các ID từ 500 đến 999 nằm trong partition 1, v.v.).

Bạn muốn cho phép người dùng tìm kiếm xe, cho phép họ lọc theo màu sắc và theo hãng (make), vì vậy bạn cần một secondary index trên màu sắc và hãng (trong một document database thì đây sẽ là các field; trong một relational database thì chúng sẽ là các column). Nếu bạn đã khai báo index, cơ sở dữ liệu có thể thực hiện việc lập chỉ mục một cách tự động.[^ii] Ví dụ, mỗi khi một chiếc xe màu đỏ được thêm vào cơ sở dữ liệu, partition của cơ sở dữ liệu sẽ tự động thêm nó vào danh sách các document ID cho mục index `color:red`.

_(Hình 6-4: Phân vùng secondary index theo document — mỗi partition lưu trữ document ID kèm secondary index cục bộ của riêng nó trên color và make, chỉ bao trùm các xe nằm trong partition đó.)_

**Figure 6-4. Partitioning secondary indexes by document (Phân vùng secondary index theo document).**

Trong cách tiếp cận lập chỉ mục này, mỗi partition là hoàn toàn tách biệt: mỗi partition duy trì các secondary index của riêng nó, chỉ bao trùm các tài liệu nằm trong partition đó. Nó không quan tâm dữ liệu nào được lưu trữ trong các partition khác. Mỗi khi bạn cần ghi vào cơ sở dữ liệu—để thêm, xóa, hoặc cập nhật một tài liệu—bạn chỉ cần làm việc với partition chứa document ID mà bạn đang ghi. Vì lý do đó, một index được phân vùng theo tài liệu (document-partitioned index) còn được gọi là một local index (chỉ mục cục bộ) (trái ngược với global index (chỉ mục toàn cục), được mô tả trong phần tiếp theo).

Tuy nhiên, việc đọc từ một document-partitioned index đòi hỏi sự cẩn trọng: trừ khi bạn đã làm điều gì đó đặc biệt với các document ID, không có lý do gì để tất cả những chiếc xe có một màu cụ thể hay một hãng cụ thể lại nằm trong cùng một partition. Trong Figure 6-4, các xe màu đỏ xuất hiện ở cả partition 0 và partition 1. Do đó, nếu bạn muốn tìm kiếm xe màu đỏ, bạn cần gửi query (truy vấn) đến tất cả các partition, và kết hợp tất cả các kết quả mà bạn nhận về.

Cách tiếp cận này đối với việc truy vấn một cơ sở dữ liệu đã được partitioning đôi khi được gọi là scatter/gather (phát tán/thu gom), và nó có thể khiến các read query (truy vấn đọc) trên secondary index trở nên khá tốn kém. Ngay cả khi bạn truy vấn các partition song song, scatter/gather vẫn dễ bị tail latency amplification (khuếch đại độ trễ đuôi) (xem phần "Percentiles in Practice" ở trang 16). Tuy nhiên, nó vẫn được sử dụng rộng rãi: MongoDB, Riak [15], Cassandra [16], Elasticsearch [17], SolrCloud [18], và VoltDB [19] tất cả đều dùng secondary index được phân vùng theo document (document-partitioned). Hầu hết các nhà cung cấp cơ sở dữ liệu đều khuyến nghị rằng bạn nên cấu trúc sơ đồ partitioning của mình sao cho các truy vấn secondary index có thể được phục vụ từ một partition duy nhất, nhưng điều đó không phải lúc nào cũng khả thi, đặc biệt là khi bạn đang sử dụng nhiều secondary index trong một truy vấn duy nhất (chẳng hạn như lọc xe theo màu và theo hãng cùng một lúc).

_(Hình 6-5: Phân vùng secondary index theo term — global index gom các xe đỏ từ mọi partition vào `color:red`, rồi tự nó được phân vùng theo dải chữ cái của term.)_

**Figure 6-5. Partitioning secondary indexes by term (Phân vùng secondary index theo term).**

### Partitioning Secondary Indexes by Term (global index)

Thay vì mỗi partition có secondary index của riêng nó (một local index), chúng ta có thể xây dựng một global index bao trùm dữ liệu trong tất cả các partition. Tuy nhiên, chúng ta không thể chỉ đơn giản lưu index đó trên một node duy nhất, vì nó có khả năng trở thành một bottleneck (nút thắt cổ chai) và làm mất đi mục đích của việc partitioning. Một global index cũng phải được partitioning, nhưng nó có thể được phân vùng theo cách khác với index của primary key.

Figure 6-5 minh họa điều này có thể trông như thế nào: các xe màu đỏ từ tất cả các partition đều xuất hiện dưới `color:red` trong index, nhưng index được phân vùng sao cho các màu bắt đầu bằng các chữ cái từ _a_ đến _r_ xuất hiện trong partition 0 và các màu bắt đầu bằng _s_ đến _z_ xuất hiện trong partition 1. Index trên hãng (make) của xe cũng được phân vùng tương tự (với ranh giới partition nằm giữa _f_ và _h_).

Chúng ta gọi loại index này là term-partitioned (được phân vùng theo term), bởi vì term mà chúng ta đang tìm kiếm sẽ quyết định partition của index. Ở đây, một term sẽ là `color:red`, ví dụ vậy. Cái tên _term_ đến từ full-text index (chỉ mục toàn văn) (một loại secondary index cụ thể), trong đó các term chính là tất cả các từ xuất hiện trong một tài liệu.

Như trước đây, chúng ta có thể partitioning index theo chính term đó, hoặc dùng một hash của term. Phân vùng theo chính term có thể hữu ích cho các range scan (quét theo dải) (ví dụ, trên một thuộc tính dạng số, chẳng hạn như giá rao bán của chiếc xe), trong khi đó phân vùng theo hash của term lại cho phép phân bố tải đồng đều hơn.

Ưu điểm của một global index (term-partitioned) so với một document-partitioned index là nó có thể khiến việc đọc trở nên hiệu quả hơn: thay vì phải thực hiện scatter/gather trên tất cả các partition, một client chỉ cần gửi một yêu cầu đến partition chứa term mà nó muốn. Tuy nhiên, nhược điểm của một global index là việc ghi chậm hơn và phức tạp hơn, bởi vì một thao tác ghi vào một tài liệu duy nhất giờ đây có thể ảnh hưởng đến nhiều partition của index (mỗi term trong tài liệu có thể nằm trên một partition khác nhau, trên một node khác nhau).

Trong một thế giới lý tưởng, index sẽ luôn được cập nhật, và mọi tài liệu được ghi vào cơ sở dữ liệu sẽ ngay lập tức được phản ánh trong index. Tuy nhiên, trong một term-partitioned index, điều đó sẽ đòi hỏi một distributed transaction (giao dịch phân tán) trên tất cả các partition bị ảnh hưởng bởi một thao tác ghi, điều mà không phải mọi cơ sở dữ liệu đều hỗ trợ (xem Chương 7 và Chương 9).

Trên thực tế, các cập nhật đối với global secondary index thường là bất đồng bộ (asynchronous) (nghĩa là, nếu bạn đọc index ngay sau một thao tác ghi, thay đổi mà bạn vừa thực hiện có thể chưa được phản ánh trong index). Ví dụ, Amazon DynamoDB nói rằng global secondary index của họ được cập nhật trong vòng một phần nhỏ của giây trong các tình huống bình thường, nhưng có thể gặp độ trễ lan truyền (propagation delay) dài hơn trong các trường hợp có lỗi (fault) ở hạ tầng [20].

Các ứng dụng khác của global term-partitioned index bao gồm tính năng tìm kiếm của Riak [21] và kho dữ liệu (data warehouse) Oracle, vốn cho phép bạn lựa chọn giữa local indexing và global indexing [22]. Chúng ta sẽ quay trở lại chủ đề triển khai term-partitioned secondary index ở Chương 12.

[^ii]: Nếu cơ sở dữ liệu của bạn chỉ hỗ trợ mô hình key-value, bạn có thể bị cám dỗ để tự mình triển khai một secondary index bằng cách tạo ra một ánh xạ từ các giá trị đến các document ID trong code ứng dụng. Nếu bạn đi theo hướng này, bạn cần hết sức cẩn trọng để đảm bảo rằng các index của bạn luôn nhất quán với dữ liệu nền tảng. Các điều kiện tranh chấp (race condition) và các lỗi ghi gián đoạn (intermittent write failure) (nơi mà một số thay đổi đã được lưu nhưng một số khác thì không) có thể rất dễ dàng khiến cho dữ liệu bị mất đồng bộ—xem phần "The need for multi-object transactions" ở trang 231.


## Rebalancing Partitions (Tái cân bằng phân vùng)

Theo thời gian, mọi thứ trong một database đều thay đổi:

- Query throughput (thông lượng truy vấn) tăng lên, vì vậy bạn muốn thêm CPU để xử lý tải.
- Kích thước tập dữ liệu tăng lên, vì vậy bạn muốn thêm disk và RAM để lưu trữ nó.
- Một máy gặp sự cố, và các máy khác cần phải tiếp quản các trách nhiệm của máy bị hỏng.

Tất cả những thay đổi này đều đòi hỏi dữ liệu và các request phải được di chuyển từ node (nút) này sang node khác. Quá trình di chuyển tải từ một node trong cluster (cụm) sang một node khác được gọi là _rebalancing_ (tái cân bằng).

Bất kể sử dụng scheme phân vùng (partitioning scheme) nào, rebalancing thường được kỳ vọng phải đáp ứng một số yêu cầu tối thiểu:

- Sau khi rebalancing, tải (lưu trữ dữ liệu, các request đọc và ghi) phải được chia sẻ một cách công bằng giữa các node trong cluster.
- Trong khi rebalancing đang diễn ra, database phải tiếp tục chấp nhận các thao tác đọc và ghi.
- Không nên di chuyển nhiều dữ liệu giữa các node hơn mức cần thiết, để rebalancing diễn ra nhanh chóng và để giảm thiểu tải I/O của network và disk.

### Strategies for Rebalancing (Các chiến lược tái cân bằng)

Có một vài cách khác nhau để gán các partition cho các node [23]. Hãy thảo luận ngắn gọn lần lượt từng cách.

#### How not to do it: hash mod N (Cách KHÔNG nên làm: hash mod N)

Khi phân vùng theo hash của một key, trước đó chúng ta đã nói (Hình 6-3) rằng tốt nhất là chia các giá trị hash khả dĩ thành các khoảng (range) và gán mỗi khoảng cho một partition (ví dụ, gán key cho partition 0 nếu 0 ≤ hash(key) < b0, gán cho partition 1 nếu b0 ≤ hash(key) < b1, v.v.).

> _**Giải thích:** Văn bản gốc bị lỗi OCR đảo ký tự thành "0 % hash(key) < b0"; thực chất ý nghĩa là điều kiện "0 ≤ hash(key) < b0", tức mỗi partition phụ trách một khoảng giá trị hash liên tiếp._

Có lẽ bạn từng thắc mắc tại sao chúng ta không đơn giản chỉ dùng phép mod (toán tử % trong nhiều ngôn ngữ lập trình). Ví dụ, hash(key) mod 10 sẽ trả về một số nằm giữa 0 và 9 (nếu chúng ta viết hash dưới dạng số thập phân, thì hash mod 10 chính là chữ số cuối cùng). Nếu chúng ta có 10 node, được đánh số từ 0 đến 9, thì đó có vẻ là một cách dễ dàng để gán mỗi key cho một node.

Vấn đề với cách tiếp cận mod N là nếu số lượng node N thay đổi, thì hầu hết các key sẽ cần được di chuyển từ node này sang node khác. Ví dụ, giả sử hash(key) = 123456. Nếu ban đầu bạn có 10 node, thì key đó khởi đầu nằm trên node 6 (vì 123456 mod 10 = 6). Khi bạn tăng lên 11 node, key cần phải chuyển sang node 3 (123456 mod 11 = 3), và khi bạn tăng lên 12 node, nó cần chuyển sang node 0 (123456 mod 12 = 0). Những lần di chuyển thường xuyên như vậy khiến cho rebalancing trở nên cực kỳ tốn kém.

Chúng ta cần một cách tiếp cận không di chuyển dữ liệu loanh quanh nhiều hơn mức cần thiết.

#### Fixed number of partitions (Số lượng partition cố định)

May mắn thay, có một giải pháp khá đơn giản: tạo ra nhiều partition hơn rất nhiều so với số node hiện có, và gán nhiều partition cho mỗi node. Ví dụ, một database chạy trên một cluster gồm 10 node có thể được chia thành 1.000 partition ngay từ đầu, sao cho khoảng 100 partition được gán cho mỗi node.

Bây giờ, nếu một node được thêm vào cluster, node mới có thể "đánh cắp" (steal) một vài partition từ mỗi node hiện có cho đến khi các partition lại được phân bố công bằng một lần nữa. Quá trình này được minh họa trong Hình 6-6. Nếu một node bị loại khỏi cluster, điều tương tự xảy ra theo chiều ngược lại.

Chỉ có các partition nguyên vẹn (entire partition) là được di chuyển giữa các node. Số lượng partition không thay đổi, việc gán các key cho các partition cũng không thay đổi. Thứ duy nhất thay đổi là việc gán các partition cho các node. Sự thay đổi gán này không phải tức thời — phải mất một khoảng thời gian để truyền một lượng lớn dữ liệu qua network — vì vậy việc gán partition cũ vẫn được dùng cho bất kỳ thao tác đọc và ghi nào xảy ra trong khi quá trình truyền đang diễn ra.

_(Hình 6-6: Thêm một node mới vào một cluster database có nhiều partition trên mỗi node.)_

**Hình 6-6.** _Thêm một node mới vào một cluster database có nhiều partition trên mỗi node._

Về nguyên tắc, bạn thậm chí có thể tính đến phần cứng không đồng đều (mismatched hardware) trong cluster của mình: bằng cách gán nhiều partition hơn cho những node mạnh hơn, bạn có thể buộc những node đó gánh một phần tải lớn hơn.

Cách tiếp cận rebalancing này được sử dụng trong Riak [15], Elasticsearch [24], Couchbase [10], và Voldemort [25].

Trong cấu hình này, số lượng partition thường được cố định khi database được thiết lập lần đầu và không thay đổi về sau. Mặc dù về nguyên tắc thì có thể split (tách) và merge (gộp) các partition (xem mục tiếp theo), nhưng một số lượng partition cố định lại đơn giản hơn về mặt vận hành, và vì vậy nhiều database dùng số partition cố định chọn không triển khai việc split partition. Như vậy, số lượng partition được cấu hình ngay từ đầu chính là số node tối đa mà bạn có thể có, nên bạn cần chọn con số này đủ cao để đáp ứng cho sự tăng trưởng trong tương lai. Tuy nhiên, mỗi partition cũng có overhead (chi phí phụ trội) về quản lý, nên việc chọn một con số quá cao lại phản tác dụng.

Việc chọn đúng số lượng partition là điều khó khăn nếu tổng kích thước của tập dữ liệu biến động mạnh (ví dụ, nếu nó khởi đầu nhỏ nhưng có thể tăng trưởng lớn hơn rất nhiều theo thời gian). Vì mỗi partition chứa một tỷ lệ cố định của tổng dữ liệu, nên kích thước của mỗi partition tăng lên tỷ lệ thuận với tổng lượng dữ liệu trong cluster. Nếu các partition rất lớn, thì việc rebalancing và phục hồi từ sự cố node trở nên tốn kém. Nhưng nếu các partition quá nhỏ, chúng lại gây ra quá nhiều overhead. Hiệu năng tốt nhất đạt được khi kích thước của các partition là "vừa phải" (just right), không quá lớn cũng không quá nhỏ; điều này có thể khó đạt được nếu số lượng partition cố định nhưng kích thước tập dữ liệu lại biến động.

#### Dynamic partitioning (Phân vùng động)

Đối với các database sử dụng key range partitioning (phân vùng theo khoảng key) (xem "Partitioning by Key Range" ở trang 202), một số lượng partition cố định với các ranh giới (boundary) cố định sẽ rất bất tiện: nếu bạn đặt sai các ranh giới, bạn có thể kết thúc với toàn bộ dữ liệu nằm trong một partition còn tất cả các partition khác thì rỗng. Việc cấu hình lại các ranh giới partition một cách thủ công sẽ rất tẻ nhạt.

Vì lý do đó, các database phân vùng theo key range như HBase và RethinkDB tạo ra các partition một cách động (dynamically). Khi một partition tăng kích thước vượt quá một mức cấu hình (trên HBase, mặc định là 10 GB), nó được split thành hai partition sao cho khoảng một nửa dữ liệu nằm về mỗi phía của điểm split [26]. Ngược lại, nếu nhiều dữ liệu bị xóa và một partition co lại dưới một ngưỡng nào đó, nó có thể được merge với một partition liền kề. Quá trình này tương tự như những gì xảy ra ở tầng cao nhất của một B-tree (xem "B-Trees" ở trang 79).

Mỗi partition được gán cho một node, và mỗi node có thể xử lý nhiều partition, giống như trong trường hợp số lượng partition cố định. Sau khi một partition lớn đã được split, một trong hai nửa của nó có thể được chuyển sang một node khác nhằm cân bằng tải. Trong trường hợp của HBase, việc chuyển các tập tin partition diễn ra thông qua HDFS, distributed filesystem (hệ thống tập tin phân tán) nằm bên dưới [3].

Một ưu điểm của dynamic partitioning là số lượng partition tự thích nghi với tổng dung lượng dữ liệu. Nếu chỉ có một lượng nhỏ dữ liệu, thì một số lượng nhỏ partition là đủ, nên overhead nhỏ; nếu có một lượng dữ liệu khổng lồ, thì kích thước của mỗi partition riêng lẻ được giới hạn ở một mức tối đa có thể cấu hình được [23].

Tuy nhiên, một điểm cần lưu ý là một database rỗng khởi đầu chỉ với một partition duy nhất, vì không có thông tin tiên nghiệm (a priori) về việc nên vẽ các ranh giới partition ở đâu. Trong khi tập dữ liệu còn nhỏ — cho đến lúc nó chạm tới điểm mà partition đầu tiên bị split — tất cả các thao tác ghi đều phải được xử lý bởi một node duy nhất trong khi các node khác ngồi không. Để giảm thiểu vấn đề này, HBase và MongoDB cho phép cấu hình một tập partition ban đầu trên một database rỗng (việc này được gọi là _pre-splitting_ — tách trước). Trong trường hợp phân vùng theo key range, pre-splitting yêu cầu rằng bạn đã biết trước phân bố của key sẽ trông như thế nào [4, 26].

Dynamic partitioning không chỉ phù hợp với dữ liệu phân vùng theo key range, mà cũng có thể được dùng tốt như vậy với dữ liệu phân vùng theo hash (hash-partitioned). MongoDB kể từ phiên bản 2.4 hỗ trợ cả phân vùng theo key-range lẫn phân vùng theo hash, và nó split các partition một cách động trong cả hai trường hợp.

#### Partitioning proportionally to nodes (Phân vùng tỷ lệ thuận với số node)

Với dynamic partitioning, số lượng partition tỷ lệ thuận với kích thước của tập dữ liệu, vì các quá trình split và merge giữ cho kích thước của mỗi partition nằm giữa một mức tối thiểu và một mức tối đa cố định nào đó. Mặt khác, với một số lượng partition cố định, kích thước của mỗi partition tỷ lệ thuận với kích thước của tập dữ liệu. Trong cả hai trường hợp này, số lượng partition độc lập với số lượng node.

Một lựa chọn thứ ba, được Cassandra và Ketama sử dụng, là làm cho số lượng partition tỷ lệ thuận với số lượng node — nói cách khác, có một số lượng partition cố định trên mỗi node [23, 27, 28]. Trong trường hợp này, kích thước của mỗi partition tăng lên tỷ lệ thuận với kích thước tập dữ liệu trong khi số lượng node giữ nguyên không đổi, nhưng khi bạn tăng số lượng node, các partition lại trở nên nhỏ hơn. Vì một dung lượng dữ liệu lớn hơn nói chung đòi hỏi một số lượng node lớn hơn để lưu trữ, nên cách tiếp cận này cũng giữ cho kích thước của mỗi partition khá ổn định.

Khi một node mới gia nhập cluster, nó chọn ngẫu nhiên một số lượng partition cố định trong số các partition hiện có để split, sau đó nó tiếp quản quyền sở hữu một nửa của mỗi partition đã split đó, trong khi để lại nửa còn lại của mỗi partition nguyên vị trí. Việc ngẫu nhiên hóa có thể tạo ra những lần split không công bằng, nhưng khi lấy trung bình trên một số lượng lớn partition (trong Cassandra, mặc định là 256 partition trên mỗi node), thì node mới rốt cuộc gánh một phần tải công bằng từ các node hiện có. Cassandra 3.0 đã giới thiệu một thuật toán rebalancing thay thế để tránh những lần split không công bằng [29].

Việc chọn các ranh giới partition một cách ngẫu nhiên đòi hỏi phải sử dụng phân vùng dựa trên hash (hash-based partitioning) (để các ranh giới có thể được chọn từ khoảng các con số do hàm hash tạo ra). Thật vậy, cách tiếp cận này tương ứng sát nhất với định nghĩa ban đầu của consistent hashing [7] (xem "Consistent Hashing" ở trang 204). Các hàm hash mới hơn có thể đạt được hiệu ứng tương tự với overhead về metadata thấp hơn [8].


### Operations: Automatic or Manual Rebalancing (Vận hành: Rebalancing tự động hay thủ công)

Có một câu hỏi quan trọng liên quan đến rebalancing mà chúng ta đã lướt qua: liệu việc rebalancing diễn ra tự động (automatically) hay thủ công (manually)?

Tồn tại một dải liên tục (gradient) giữa rebalancing hoàn toàn tự động (fully automatic — hệ thống tự quyết định khi nào di chuyển partition từ node này sang node khác, mà không cần bất kỳ sự can thiệp nào của quản trị viên) và rebalancing hoàn toàn thủ công (fully manual — việc gán partition cho các node được quản trị viên cấu hình một cách tường minh, và chỉ thay đổi khi quản trị viên cấu hình lại một cách tường minh). Ví dụ, Couchbase, Riak và Voldemort tạo ra một đề xuất gán partition (suggested partition assignment) một cách tự động, nhưng đòi hỏi quản trị viên phải xác nhận (commit) nó trước khi nó có hiệu lực.

Rebalancing hoàn toàn tự động có thể tiện lợi, vì có ít công việc vận hành (operational work) cần làm hơn đối với bảo trì thông thường. Tuy nhiên, nó có thể khó lường trước (unpredictable). Rebalancing là một thao tác tốn kém, vì nó đòi hỏi phải định tuyến lại các request và di chuyển một lượng lớn dữ liệu từ node này sang node khác. Nếu không được thực hiện cẩn thận, quá trình này có thể làm quá tải mạng (network) hoặc các node và gây hại cho hiệu năng của các request khác trong khi việc rebalancing đang diễn ra.

Kiểu tự động hóa như vậy có thể nguy hiểm khi kết hợp với cơ chế phát hiện lỗi tự động (automatic failure detection). Ví dụ, giả sử một node bị quá tải và tạm thời chậm phản hồi các request. Các node khác kết luận rằng node bị quá tải đó đã chết (dead), và tự động rebalance cluster để di chuyển tải (load) ra khỏi nó. Điều này đặt thêm tải lên node đã quá tải, lên các node khác, và lên mạng — khiến tình hình tệ hơn và có khả năng gây ra lỗi dây chuyền (cascading failure).

Vì lý do đó, có một con người trong vòng lặp (human in the loop) cho việc rebalancing có thể là một điều tốt. Nó chậm hơn so với một quy trình hoàn toàn tự động, nhưng nó có thể giúp ngăn ngừa những bất ngờ trong vận hành (operational surprises).

## Request Routing (Định tuyến yêu cầu)

Bây giờ chúng ta đã phân hoạch (partition) tập dữ liệu của mình trên nhiều node chạy trên nhiều máy. Nhưng vẫn còn một câu hỏi bỏ ngỏ: khi một client muốn đưa ra một request, làm sao nó biết được cần kết nối tới node nào? Khi các partition được rebalance, việc gán partition cho các node thay đổi. Ai đó cần phải nắm bắt được những thay đổi này để trả lời được câu hỏi: nếu tôi muốn đọc hoặc ghi key “foo”, tôi cần kết nối tới địa chỉ IP và số cổng (port number) nào?

Đây là một trường hợp cụ thể của một vấn đề tổng quát hơn được gọi là service discovery (khám phá dịch vụ), không chỉ giới hạn ở các cơ sở dữ liệu. Bất kỳ phần mềm nào có thể truy cập được qua mạng đều có vấn đề này, đặc biệt nếu nó hướng tới tính sẵn sàng cao (high availability — chạy ở cấu hình dư thừa trên nhiều máy). Nhiều công ty đã tự viết các công cụ service discovery nội bộ của riêng họ, và nhiều công cụ trong số này đã được phát hành dưới dạng mã nguồn mở (open source) [30].

Ở mức tổng quát, có một vài cách tiếp cận khác nhau cho vấn đề này (được minh họa trong Hình 6-7):

1. Cho phép các client liên hệ với bất kỳ node nào (ví dụ, qua một bộ cân bằng tải kiểu round-robin — round-robin load balancer). Nếu node đó tình cờ sở hữu partition mà request áp dụng tới, nó có thể xử lý request trực tiếp; nếu không, nó chuyển tiếp (forward) request tới node thích hợp, nhận phản hồi, và chuyển phản hồi đó tới client.
2. Gửi tất cả các request từ client tới một tầng định tuyến (routing tier) trước, tầng này xác định node nào nên xử lý mỗi request và chuyển tiếp request đó tương ứng. Bản thân tầng định tuyến này không xử lý bất kỳ request nào; nó chỉ đóng vai trò như một bộ cân bằng tải có nhận biết partition (partition-aware load balancer).
3. Yêu cầu các client phải nhận biết được việc partitioning và việc gán partition cho các node. Trong trường hợp này, một client có thể kết nối trực tiếp tới node thích hợp, mà không cần bất kỳ trung gian nào.

Trong mọi trường hợp, vấn đề mấu chốt là: làm sao thành phần đưa ra quyết định định tuyến (routing decision) — có thể là một trong các node, hoặc tầng định tuyến, hoặc client — biết được về những thay đổi trong việc gán partition cho các node?

_(Hình 6-7: Ba cách khác nhau để định tuyến một request tới đúng node — (1) client liên hệ bất kỳ node nào và node đó forward khi cần; (2) các request đi qua một routing tier; (3) client tự nhận biết partition và kết nối trực tiếp.)_

**Figure 6-7. Ba cách khác nhau để định tuyến một request tới đúng node.**

Đây là một vấn đề đầy thách thức, bởi vì điều quan trọng là tất cả những bên tham gia phải đồng thuận (agree) — nếu không thì các request sẽ bị gửi tới sai node và không được xử lý đúng. Có các giao thức (protocol) để đạt được đồng thuận (consensus) trong một hệ phân tán, nhưng chúng rất khó để hiện thực hóa cho đúng (xem Chương 9).

Nhiều hệ thống dữ liệu phân tán dựa vào một dịch vụ điều phối (coordination service) riêng biệt như ZooKeeper để theo dõi metadata của cluster này, như được minh họa trong Hình 6-8. Mỗi node tự đăng ký (register) chính nó vào ZooKeeper, và ZooKeeper duy trì ánh xạ có thẩm quyền (authoritative mapping) từ partition tới node. Các tác nhân (actor) khác, chẳng hạn như tầng định tuyến hoặc client có nhận biết partition (partitioning-aware client), có thể đăng ký nhận (subscribe) thông tin này trong ZooKeeper. Bất cứ khi nào một partition thay đổi quyền sở hữu (ownership), hoặc một node được thêm vào hay bị loại bỏ, ZooKeeper sẽ thông báo cho tầng định tuyến để nó có thể giữ cho thông tin định tuyến của mình luôn được cập nhật.

_(Hình 6-8: Sử dụng ZooKeeper để theo dõi việc gán partition cho các node — các node đăng ký vào ZooKeeper, routing tier subscribe ánh xạ partition-tới-node và định tuyến request của client cho phù hợp.)_

**Figure 6-8. Sử dụng ZooKeeper để theo dõi việc gán partition cho các node.**

Ví dụ, Espresso của LinkedIn dùng Helix [31] để quản lý cluster (mà bản thân Helix lại dựa vào ZooKeeper), hiện thực một tầng định tuyến như được mô tả trong Hình 6-8. HBase, SolrCloud và Kafka cũng dùng ZooKeeper để theo dõi việc gán partition. MongoDB có một kiến trúc tương tự, nhưng nó dựa vào hiện thực config server của riêng nó và các tiến trình nền mongos (mongos daemon) làm tầng định tuyến.

Cassandra và Riak đi theo một cách tiếp cận khác: chúng dùng một giao thức gossip (gossip protocol) giữa các node để lan truyền (disseminate) bất kỳ thay đổi nào trong trạng thái của cluster. Request có thể được gửi tới bất kỳ node nào, và node đó chuyển tiếp chúng tới node thích hợp cho partition được yêu cầu (cách tiếp cận 1 trong Hình 6-7). Mô hình này đặt nhiều độ phức tạp hơn vào các node của cơ sở dữ liệu nhưng tránh được sự phụ thuộc vào một dịch vụ điều phối bên ngoài như ZooKeeper.

Couchbase không rebalance một cách tự động, điều này đơn giản hóa thiết kế. Thông thường nó được cấu hình với một tầng định tuyến gọi là moxi, vốn học về các thay đổi định tuyến từ các node của cluster [32].

Khi dùng một tầng định tuyến hoặc khi gửi các request tới một node ngẫu nhiên, các client vẫn cần tìm được các địa chỉ IP để kết nối tới. Những địa chỉ này không thay đổi nhanh như việc gán partition cho các node, nên thường là đủ khi dùng DNS cho mục đích này.

### Parallel Query Execution (Thực thi truy vấn song song)

Cho đến giờ, chúng ta đã tập trung vào những truy vấn (query) rất đơn giản chỉ đọc hoặc ghi một key đơn lẻ (cộng thêm các truy vấn scatter/gather trong trường hợp secondary index được phân hoạch theo document — document-partitioned secondary index). Đây gần như là mức độ truy cập (level of access) được hỗ trợ bởi hầu hết các kho dữ liệu phân tán NoSQL (NoSQL distributed datastore).

Tuy nhiên, các sản phẩm cơ sở dữ liệu quan hệ xử lý song song quy mô lớn (massively parallel processing — MPP), thường được dùng cho phân tích (analytics), thì tinh vi hơn nhiều về các loại truy vấn mà chúng hỗ trợ. Một truy vấn kho dữ liệu (data warehouse query) điển hình chứa nhiều thao tác join, filtering (lọc), grouping (gom nhóm) và aggregation (tổng hợp). Bộ tối ưu hóa truy vấn MPP (MPP query optimizer) chia nhỏ truy vấn phức tạp này thành một số giai đoạn thực thi (execution stages) và partition, nhiều trong số đó có thể được thực thi song song trên các node khác nhau của cluster cơ sở dữ liệu. Các truy vấn có liên quan đến việc quét (scanning) qua những phần lớn của tập dữ liệu được hưởng lợi đặc biệt từ kiểu thực thi song song như vậy.

Việc thực thi song song nhanh chóng các truy vấn kho dữ liệu là một chủ đề chuyên biệt, và do tầm quan trọng về mặt kinh doanh của phân tích, nó nhận được rất nhiều sự quan tâm thương mại. Chúng ta sẽ thảo luận một số kỹ thuật cho việc thực thi truy vấn song song trong Chương 10. Để có cái nhìn tổng quan chi tiết hơn về các kỹ thuật được dùng trong các cơ sở dữ liệu song song (parallel database), vui lòng xem các tài liệu tham khảo [1, 33].


## Summary (Tóm tắt)

Trong chương này, chúng ta đã khám phá những cách khác nhau để phân vùng (partitioning) một tập dữ liệu lớn thành các tập con nhỏ hơn. Partitioning là cần thiết khi bạn có quá nhiều dữ liệu đến mức việc lưu trữ và xử lý nó trên một máy duy nhất không còn khả thi nữa.

Mục tiêu của partitioning là phân bố dữ liệu và tải truy vấn (query load) đều khắp nhiều máy, tránh các hot spot (điểm nóng — những node có tải cao bất cân xứng). Điều này đòi hỏi phải chọn một sơ đồ phân vùng (partitioning scheme) phù hợp với dữ liệu của bạn, và rebalancing (tái cân bằng) các partition khi node được thêm vào hoặc gỡ bỏ khỏi cluster (cụm máy).

Chúng ta đã thảo luận hai phương pháp partitioning chính:

- **Key range partitioning** (phân vùng theo dải khóa), trong đó các khóa được sắp xếp, và một partition sở hữu tất cả các khóa từ một giá trị nhỏ nhất nào đó cho tới một giá trị lớn nhất nào đó. Việc sắp xếp có ưu điểm là cho phép thực hiện các range query (truy vấn theo dải) một cách hiệu quả, nhưng lại có rủi ro xảy ra hot spot nếu ứng dụng thường xuyên truy cập những khóa nằm gần nhau theo thứ tự đã sắp xếp.

   Trong cách tiếp cận này, các partition thường được rebalance một cách động (dynamically) bằng cách chia dải (range) thành hai dải con khi một partition trở nên quá lớn.

- **Hash partitioning** (phân vùng theo hàm băm), trong đó một hàm băm (hash function) được áp dụng lên mỗi khóa, và một partition sở hữu một dải các giá trị băm (range of hashes). Phương pháp này phá hủy thứ tự (ordering) của các khóa, khiến cho range query trở nên kém hiệu quả, nhưng có thể phân bố tải đều hơn.

   Khi partitioning theo hash, người ta thường tạo trước một số lượng partition cố định, gán nhiều partition cho mỗi node, và di chuyển toàn bộ các partition từ node này sang node khác khi node được thêm vào hoặc gỡ bỏ. Dynamic partitioning (phân vùng động) cũng có thể được sử dụng.

Các cách tiếp cận lai (hybrid) cũng khả thi, ví dụ với một compound key (khóa phức hợp): dùng một phần của khóa để xác định partition và một phần khác để xác định thứ tự sắp xếp.

Chúng ta cũng đã thảo luận về sự tương tác giữa partitioning và secondary index (chỉ mục thứ cấp). Một secondary index cũng cần được phân vùng, và có hai phương pháp:

- **Document-partitioned indexes** (chỉ mục phân vùng theo tài liệu, hay local indexes — chỉ mục cục bộ), trong đó các secondary index được lưu trữ trong cùng partition với primary key (khóa chính) và giá trị của nó. Điều này có nghĩa là chỉ một partition duy nhất cần được cập nhật khi ghi (write), nhưng việc đọc (read) secondary index lại đòi hỏi một thao tác scatter/gather (phân tán/thu gom) trên tất cả các partition.

- **Term-partitioned indexes** (chỉ mục phân vùng theo từ khóa, hay global indexes — chỉ mục toàn cục), trong đó các secondary index được phân vùng riêng biệt, dựa trên các giá trị được lập chỉ mục. Một mục (entry) trong secondary index có thể bao gồm các bản ghi (record) từ tất cả các partition của primary key. Khi một tài liệu được ghi, nhiều partition của secondary index cần được cập nhật; tuy nhiên, một thao tác đọc có thể được phục vụ từ một partition duy nhất.

Cuối cùng, chúng ta đã thảo luận các kỹ thuật để định tuyến (routing) các truy vấn đến đúng partition, từ những kỹ thuật đơn giản như cân bằng tải có nhận biết partition (partition-aware load balancing) cho đến những engine thực thi truy vấn song song (parallel query execution engines) tinh vi.

Theo thiết kế, mỗi partition hoạt động gần như độc lập — đó chính là điều cho phép một cơ sở dữ liệu được phân vùng có thể mở rộng (scale) ra nhiều máy. Tuy nhiên, các thao tác cần ghi vào nhiều partition có thể khó suy luận: ví dụ, điều gì sẽ xảy ra nếu thao tác ghi vào một partition thành công, nhưng thao tác ghi vào một partition khác lại thất bại? Chúng ta sẽ giải quyết câu hỏi đó trong các chương tiếp theo.


