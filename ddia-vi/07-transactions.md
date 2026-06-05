# Chapter 7 — Transactions (Giao dịch)

> Bản dịch tiếng Việt sách **"Designing Data-Intensive Applications"** (Martin Kleppmann, O'Reilly 2017). Dịch **đầy đủ, không lược bỏ** (đã qua bước verify đối chiếu); giữ nguyên thuật ngữ chuyên ngành tiếng Anh, kèm giải thích _in nghiêng_ ở những chỗ khó. Phần References được lược bỏ. Dùng cho mục đích học cá nhân.

> Một số tác giả đã cho rằng two-phase commit (cam kết hai pha) tổng quát là quá tốn kém để hỗ trợ, vì những vấn đề về hiệu năng hoặc tính sẵn sàng (availability) mà nó mang lại. Chúng tôi tin rằng tốt hơn là để các lập trình viên ứng dụng xử lý những vấn đề hiệu năng do lạm dụng transaction khi các nút thắt cổ chai (bottleneck) phát sinh, thay vì luôn phải viết code vòng vo để bù đắp cho việc thiếu transaction.
>
> — James Corbett và cộng sự, Spanner: Google's Globally-Distributed Database (2012)

Trong thực tế khắc nghiệt của các hệ thống dữ liệu, có rất nhiều thứ có thể trục trặc:

- Phần mềm hoặc phần cứng của cơ sở dữ liệu có thể hỏng bất cứ lúc nào (kể cả ngay giữa một thao tác ghi).
- Ứng dụng có thể sập bất cứ lúc nào (kể cả khi đang làm dở một chuỗi thao tác).
- Sự gián đoạn trong mạng có thể bất ngờ cắt đứt kết nối giữa ứng dụng với cơ sở dữ liệu, hoặc giữa node cơ sở dữ liệu này với node khác.
- Nhiều client có thể ghi vào cơ sở dữ liệu cùng lúc, ghi đè lên thay đổi của nhau.
- Một client có thể đọc phải dữ liệu vô nghĩa vì nó mới chỉ được cập nhật một phần.
- Race condition (tình huống tranh chấp) giữa các client có thể gây ra những lỗi bất ngờ.

Để đáng tin cậy, một hệ thống phải xử lý được những lỗi (fault) này và đảm bảo rằng chúng không gây ra sự cố thảm khốc cho toàn bộ hệ thống. Tuy nhiên, việc triển khai các cơ chế chịu lỗi (fault-tolerance) tốn rất nhiều công sức. Nó đòi hỏi phải suy nghĩ thật cẩn thận về tất cả những thứ có thể trục trặc, và phải kiểm thử rất nhiều để đảm bảo rằng giải pháp thực sự hoạt động.

Trong nhiều thập kỷ, transaction (giao dịch) đã là cơ chế được lựa chọn để đơn giản hóa những vấn đề này. Một transaction là một cách để ứng dụng gom nhiều thao tác đọc và ghi lại với nhau thành một đơn vị logic. Về mặt khái niệm, tất cả các thao tác đọc và ghi trong một transaction được thực thi như một thao tác duy nhất: hoặc toàn bộ transaction thành công (commit, cam kết), hoặc nó thất bại (abort, hủy bỏ; rollback, quay lui). Nếu nó thất bại, ứng dụng có thể thử lại một cách an toàn. Với transaction, việc xử lý lỗi trở nên đơn giản hơn nhiều đối với một ứng dụng, vì nó không cần phải lo lắng về thất bại một phần (partial failure) — tức là trường hợp một số thao tác thành công còn một số thì thất bại (vì bất kỳ lý do gì).

Nếu bạn đã làm việc với transaction trong nhiều năm, chúng có thể có vẻ hiển nhiên, nhưng chúng ta không nên coi chúng là chuyện đương nhiên. Transaction không phải là một quy luật tự nhiên; chúng được tạo ra với một mục đích, cụ thể là để đơn giản hóa mô hình lập trình cho các ứng dụng truy cập một cơ sở dữ liệu. Bằng cách sử dụng transaction, ứng dụng được tự do bỏ qua một số kịch bản lỗi tiềm tàng và các vấn đề về concurrency (tính đồng thời), vì cơ sở dữ liệu thay nó xử lý những điều đó (chúng ta gọi đây là các bảo đảm an toàn — safety guarantee).

Không phải mọi ứng dụng đều cần transaction, và đôi khi việc nới lỏng các bảo đảm transaction hoặc từ bỏ chúng hoàn toàn lại có lợi (ví dụ, để đạt được hiệu năng cao hơn hoặc tính sẵn sàng cao hơn). Một số thuộc tính an toàn có thể đạt được mà không cần transaction.

Làm thế nào để bạn biết được liệu mình có cần transaction hay không? Để trả lời câu hỏi đó, trước hết chúng ta cần hiểu chính xác transaction có thể cung cấp những bảo đảm an toàn nào, và những chi phí nào gắn liền với chúng. Mặc dù transaction thoạt nhìn có vẻ đơn giản, thực ra có rất nhiều chi tiết tinh tế nhưng quan trọng cần được tính đến.

Trong chương này, chúng ta sẽ xem xét nhiều ví dụ về những thứ có thể trục trặc, và khám phá các thuật toán mà cơ sở dữ liệu sử dụng để phòng vệ trước những vấn đề đó. Chúng ta sẽ đi đặc biệt sâu vào lĩnh vực kiểm soát đồng thời (concurrency control), thảo luận về nhiều loại race condition khác nhau có thể xảy ra và cách cơ sở dữ liệu triển khai các isolation level (mức cô lập) như read committed, snapshot isolation, và serializability.

Chương này áp dụng cho cả cơ sở dữ liệu một node lẫn cơ sở dữ liệu phân tán; trong Chương 8 chúng ta sẽ tập trung thảo luận về những thách thức cụ thể chỉ phát sinh trong các hệ thống phân tán.

## The Slippery Concept of a Transaction (Khái niệm trơn trượt về Transaction)

Hầu hết tất cả các cơ sở dữ liệu quan hệ ngày nay, và một số cơ sở dữ liệu phi quan hệ, đều hỗ trợ transaction. Phần lớn trong số chúng đi theo phong cách được giới thiệu vào năm 1975 bởi IBM System R, cơ sở dữ liệu SQL đầu tiên [1, 2, 3]. Mặc dù một số chi tiết triển khai đã thay đổi, ý tưởng chung vẫn gần như y hệt suốt 40 năm: sự hỗ trợ transaction trong MySQL, PostgreSQL, Oracle, SQL Server, v.v., giống đến kỳ lạ với của System R.

Vào cuối những năm 2000, các cơ sở dữ liệu phi quan hệ (NoSQL) bắt đầu trở nên phổ biến. Chúng nhắm tới việc cải thiện hiện trạng của mô hình quan hệ bằng cách cung cấp một loạt các mô hình dữ liệu mới để lựa chọn (xem Chương 2), và bằng cách tích hợp sẵn replication (nhân bản — Chương 5) và partitioning (phân mảnh — Chương 6) theo mặc định. Transaction là nạn nhân chính của phong trào này: nhiều cơ sở dữ liệu thuộc thế hệ mới này đã từ bỏ transaction hoàn toàn, hoặc định nghĩa lại từ này để mô tả một tập hợp các bảo đảm yếu hơn nhiều so với cách hiểu trước đây [4].

Cùng với sự thổi phồng (hype) xung quanh lứa cơ sở dữ liệu phân tán mới này, đã xuất hiện một niềm tin phổ biến rằng transaction là thứ đối nghịch với khả năng mở rộng (scalability), và rằng bất kỳ hệ thống quy mô lớn nào cũng sẽ phải từ bỏ transaction để duy trì hiệu năng tốt và tính sẵn sàng cao [5, 6]. Mặt khác, các bảo đảm transaction đôi khi lại được các nhà cung cấp cơ sở dữ liệu trình bày như một yêu cầu thiết yếu cho những "ứng dụng nghiêm túc" với "dữ liệu giá trị". Cả hai quan điểm đều là phóng đại thuần túy.

Sự thật không đơn giản đến vậy: giống như mọi lựa chọn thiết kế kỹ thuật khác, transaction có những ưu điểm và những hạn chế. Để hiểu được những đánh đổi (trade-off) đó, hãy cùng đi sâu vào chi tiết của những bảo đảm mà transaction có thể cung cấp — cả trong vận hành bình thường lẫn trong nhiều hoàn cảnh cực đoan (nhưng thực tế) khác nhau.


### The Meaning of ACID (Ý nghĩa của ACID)

Các đảm bảo an toàn (safety guarantee) mà transaction cung cấp thường được mô tả bằng từ viết tắt nổi tiếng ACID, viết tắt của Atomicity (tính nguyên tử), Consistency (tính nhất quán), Isolation (tính cô lập) và Durability (tính bền vững). Nó được Theo Härder và Andreas Reuter đặt ra vào năm 1983 [7] trong một nỗ lực nhằm thiết lập thuật ngữ chính xác cho các cơ chế chịu lỗi (fault-tolerance) trong cơ sở dữ liệu.

Tuy nhiên, trên thực tế, cách triển khai ACID của một cơ sở dữ liệu này không giống với cách triển khai của một cơ sở dữ liệu khác. Ví dụ, như chúng ta sẽ thấy, có rất nhiều sự mơ hồ xoay quanh ý nghĩa của isolation (tính cô lập) [8]. Ý tưởng ở mức tổng quát thì hợp lý, nhưng vấn đề nằm ở các chi tiết. Ngày nay, khi một hệ thống tuyên bố là "tuân thủ ACID" (ACID compliant), không rõ bạn thực sự có thể kỳ vọng những đảm bảo nào. Đáng tiếc là ACID đã trở thành chủ yếu một thuật ngữ marketing.

(Các hệ thống không đáp ứng các tiêu chí ACID đôi khi được gọi là BASE, viết tắt của Basically Available (về cơ bản là sẵn sàng), Soft state (trạng thái mềm), và Eventual consistency (nhất quán cuối cùng) [9]. Định nghĩa này thậm chí còn mơ hồ hơn cả định nghĩa của ACID. Có vẻ như định nghĩa hợp lý duy nhất của BASE là "không phải ACID"; tức là, nó có thể mang nghĩa gần như bất cứ thứ gì bạn muốn.)

Hãy cùng đào sâu vào các định nghĩa của atomicity, consistency, isolation và durability, vì điều này sẽ cho phép chúng ta tinh chỉnh ý niệm của mình về transaction.

#### Atomicity (Tính nguyên tử)

Nói chung, atomic (nguyên tử) ám chỉ một thứ gì đó không thể bị phân tách thành các phần nhỏ hơn. Từ này mang những nghĩa tương tự nhưng khác biệt một cách tinh tế trong các nhánh khác nhau của ngành điện toán. Ví dụ, trong lập trình đa luồng (multi-threaded programming), nếu một luồng (thread) thực thi một thao tác nguyên tử (atomic operation), điều đó có nghĩa là không có cách nào để một luồng khác có thể nhìn thấy kết quả dang dở (half-finished) của thao tác đó. Hệ thống chỉ có thể ở trạng thái trước khi thao tác diễn ra hoặc sau khi thao tác diễn ra, chứ không phải ở một trạng thái nào đó nằm giữa.

Ngược lại, trong ngữ cảnh của ACID, atomicity không liên quan đến tính đồng thời (concurrency). Nó không mô tả điều gì xảy ra nếu nhiều tiến trình (process) cố gắng truy cập cùng một dữ liệu tại cùng một thời điểm, bởi vì điều đó được bao hàm dưới chữ I, đại diện cho isolation (xem "Isolation" ở trang 225).

Thay vào đó, ACID atomicity mô tả điều gì xảy ra nếu một client muốn thực hiện nhiều thao tác ghi (write), nhưng một lỗi (fault) xảy ra sau khi một số thao tác ghi đã được xử lý—ví dụ, một tiến trình bị crash, một kết nối mạng bị gián đoạn, một ổ đĩa bị đầy, hoặc một ràng buộc toàn vẹn (integrity constraint) nào đó bị vi phạm. Nếu các thao tác ghi được nhóm lại với nhau thành một atomic transaction, và transaction không thể được hoàn tất (commit) do một lỗi, thì transaction bị hủy bỏ (abort) và cơ sở dữ liệu phải loại bỏ hoặc hoàn tác (undo) bất kỳ thao tác ghi nào nó đã thực hiện cho đến thời điểm đó trong transaction ấy.

Nếu không có atomicity, khi một lỗi xảy ra giữa chừng trong quá trình thực hiện nhiều thay đổi, sẽ rất khó để biết những thay đổi nào đã có hiệu lực và những thay đổi nào thì chưa. Ứng dụng có thể thử lại, nhưng điều đó có nguy cơ thực hiện cùng một thay đổi hai lần, dẫn đến dữ liệu trùng lặp hoặc không chính xác. Atomicity đơn giản hóa vấn đề này: nếu một transaction bị hủy bỏ, ứng dụng có thể chắc chắn rằng nó đã không thay đổi bất cứ điều gì, nên có thể an toàn thử lại.

Khả năng hủy bỏ một transaction khi gặp lỗi và loại bỏ tất cả các thao tác ghi từ transaction đó chính là đặc điểm định nghĩa nên ACID atomicity. Có lẽ abortability (khả năng hủy bỏ) sẽ là một thuật ngữ hay hơn atomicity, nhưng chúng ta sẽ giữ thuật ngữ atomicity vì đó là từ thông dụng.

#### Consistency (Tính nhất quán)

Từ consistency bị quá tải ý nghĩa một cách khủng khiếp:

• Trong Chương 5, chúng ta đã thảo luận về replica consistency (tính nhất quán của bản sao) và vấn đề eventual consistency (nhất quán cuối cùng) phát sinh trong các hệ thống được nhân bản bất đồng bộ (asynchronously replicated) (xem "Problems with Replication Lag" ở trang 161).

• Consistent hashing (băm nhất quán) là một phương pháp phân vùng (partitioning) mà một số hệ thống sử dụng để tái cân bằng (rebalancing) (xem "Consistent Hashing" ở trang 204).

• Trong định lý CAP (CAP theorem) (xem Chương 9), từ consistency được dùng để chỉ linearizability (tính tuyến tính hóa) (xem "Linearizability" ở trang 324).

• Trong ngữ cảnh của ACID, consistency ám chỉ một khái niệm đặc thù của ứng dụng (application-specific) về việc cơ sở dữ liệu đang ở một "trạng thái tốt" (good state).

Thật đáng tiếc khi cùng một từ lại được dùng với ít nhất bốn nghĩa khác nhau.

Ý tưởng của ACID consistency là bạn có những phát biểu nhất định về dữ liệu của mình (các bất biến — invariants) luôn phải đúng—ví dụ, trong một hệ thống kế toán, các khoản có (credits) và các khoản nợ (debits) trên tất cả các tài khoản phải luôn cân bằng với nhau. Nếu một transaction bắt đầu với một cơ sở dữ liệu hợp lệ theo các bất biến này, và bất kỳ thao tác ghi nào trong transaction đều bảo toàn tính hợp lệ đó, thì bạn có thể chắc chắn rằng các bất biến luôn được thỏa mãn.

Tuy nhiên, ý tưởng về consistency này phụ thuộc vào khái niệm bất biến của ứng dụng, và việc định nghĩa các transaction của nó một cách đúng đắn sao cho chúng bảo toàn được consistency là trách nhiệm của ứng dụng. Đây không phải là điều mà cơ sở dữ liệu có thể đảm bảo: nếu bạn ghi dữ liệu xấu vi phạm các bất biến của mình, cơ sở dữ liệu không thể ngăn cản bạn. (Một số loại bất biến cụ thể có thể được cơ sở dữ liệu kiểm tra, ví dụ bằng cách dùng ràng buộc khóa ngoại (foreign key constraints) hoặc ràng buộc tính duy nhất (uniqueness constraints). Tuy nhiên, nói chung, ứng dụng mới là thứ định nghĩa dữ liệu nào là hợp lệ hay không hợp lệ—cơ sở dữ liệu chỉ lưu trữ nó.)

Atomicity, isolation và durability là các thuộc tính của cơ sở dữ liệu, trong khi consistency (theo nghĩa ACID) là một thuộc tính của ứng dụng. Ứng dụng có thể dựa vào các thuộc tính atomicity và isolation của cơ sở dữ liệu để đạt được consistency, nhưng nó không chỉ phụ thuộc vào riêng cơ sở dữ liệu. Do đó, chữ C thực ra không thuộc về ACID.[^i]

#### Isolation (Tính cô lập)

Hầu hết các cơ sở dữ liệu được truy cập bởi nhiều client cùng một lúc. Đó không phải là vấn đề nếu chúng đang đọc và ghi các phần khác nhau của cơ sở dữ liệu, nhưng nếu chúng đang truy cập cùng các bản ghi (record) của cơ sở dữ liệu, bạn có thể gặp phải các vấn đề về tính đồng thời (concurrency problems), tức các điều kiện tranh chấp (race conditions).

_(Hình 7-1: Một điều kiện tranh chấp giữa hai client cùng lúc tăng giá trị của một bộ đếm.)_

Figure 7-1 là một ví dụ đơn giản về loại vấn đề này. Giả sử bạn có hai client cùng lúc tăng giá trị của một bộ đếm (counter) được lưu trong một cơ sở dữ liệu. Mỗi client cần đọc giá trị hiện tại, cộng thêm 1, và ghi giá trị mới trở lại (giả sử không có thao tác tăng (increment) nào được tích hợp sẵn trong cơ sở dữ liệu). Trong Figure 7-1, bộ đếm lẽ ra phải tăng từ 42 lên 44, bởi vì đã có hai lần tăng diễn ra, nhưng thực tế nó chỉ tăng lên 43 do điều kiện tranh chấp.

Isolation theo nghĩa của ACID có nghĩa là các transaction đang thực thi đồng thời được cô lập với nhau: chúng không thể giẫm chân lên nhau. Các sách giáo khoa kinh điển về cơ sở dữ liệu hình thức hóa isolation thành serializability (khả năng tuần tự hóa), nghĩa là mỗi transaction có thể giả vờ rằng nó là transaction duy nhất đang chạy trên toàn bộ cơ sở dữ liệu. Cơ sở dữ liệu đảm bảo rằng khi các transaction đã commit, kết quả giống hệt như thể chúng đã chạy tuần tự (serially) (lần lượt cái này nối tiếp cái kia), mặc dù trong thực tế chúng có thể đã chạy đồng thời [10].

Tuy nhiên, trên thực tế, serializable isolation (cô lập tuần tự hóa) hiếm khi được sử dụng, bởi vì nó kèm theo một sự suy giảm hiệu năng (performance penalty). Một số cơ sở dữ liệu phổ biến, chẳng hạn như Oracle 11g, thậm chí còn không triển khai nó. Trong Oracle có một isolation level (mức cô lập) được gọi là "serializable", nhưng nó thực ra triển khai một thứ gọi là snapshot isolation (cô lập ảnh chụp nhanh), vốn là một đảm bảo yếu hơn serializability [8, 11]. Chúng ta sẽ khám phá snapshot isolation và các dạng isolation khác trong "Weak Isolation Levels" ở trang 233.

#### Durability (Tính bền vững)

Mục đích của một hệ thống cơ sở dữ liệu là cung cấp một nơi an toàn để dữ liệu có thể được lưu trữ mà không phải lo sợ làm mất nó. Durability là lời hứa rằng một khi một transaction đã commit thành công, bất kỳ dữ liệu nào nó đã ghi sẽ không bị quên lãng, ngay cả khi có một lỗi phần cứng (hardware fault) hoặc cơ sở dữ liệu bị crash.

Trong một cơ sở dữ liệu đơn nút (single-node), durability thường có nghĩa là dữ liệu đã được ghi vào bộ nhớ bất biến (nonvolatile storage) như ổ cứng (hard drive) hoặc SSD. Nó thường cũng bao gồm một write-ahead log (nhật ký ghi trước) hoặc thứ tương tự (xem "Making B-trees reliable" ở trang 82), cho phép phục hồi trong trường hợp các cấu trúc dữ liệu trên đĩa bị hỏng. Trong một cơ sở dữ liệu được nhân bản (replicated database), durability có thể có nghĩa là dữ liệu đã được sao chép thành công sang một số lượng nút (node) nào đó. Để cung cấp một đảm bảo về durability, một cơ sở dữ liệu phải chờ cho đến khi các thao tác ghi hoặc nhân bản này hoàn tất trước khi báo cáo rằng một transaction đã được commit thành công.

Như đã thảo luận trong "Reliability" ở trang 6, durability hoàn hảo là điều không tồn tại: nếu tất cả ổ cứng của bạn và tất cả các bản sao lưu (backup) của bạn bị phá hủy cùng một lúc, thì rõ ràng là cơ sở dữ liệu của bạn không thể làm gì để cứu bạn.

> **Replication and Durability (Nhân bản và tính bền vững)**
>
> Trước đây, durability có nghĩa là ghi vào một băng từ lưu trữ (archive tape). Sau đó, nó được hiểu là ghi vào một đĩa cứng hoặc SSD. Gần đây hơn, nó đã được điều chỉnh để mang nghĩa là nhân bản (replication). Cách triển khai nào tốt hơn?
>
> Sự thật là, không có gì là hoàn hảo:
>
> • Nếu bạn ghi vào đĩa và máy bị hỏng, mặc dù dữ liệu của bạn không bị mất, nó vẫn không thể truy cập được cho đến khi bạn hoặc sửa được máy hoặc chuyển đĩa sang một máy khác. Các hệ thống được nhân bản có thể vẫn duy trì khả năng sẵn sàng (available).
>
> • Một lỗi tương quan (correlated fault)—một sự cố mất điện hoặc một lỗi phần mềm (bug) làm crash mọi nút khi gặp một đầu vào cụ thể nào đó—có thể đánh sập tất cả các bản sao (replica) cùng một lúc (xem "Reliability" ở trang 6), làm mất bất kỳ dữ liệu nào chỉ nằm trong bộ nhớ. Do đó, việc ghi vào đĩa vẫn còn ý nghĩa đối với các cơ sở dữ liệu trong bộ nhớ (in-memory databases).
>
> • Trong một hệ thống được nhân bản bất đồng bộ (asynchronously replicated), các thao tác ghi gần đây có thể bị mất khi nút leader (nút dẫn đầu) trở nên không sẵn sàng (xem "Handling Node Outages" ở trang 156).
>
> • Khi nguồn điện bị cắt đột ngột, đặc biệt là các ổ SSD đã được chứng minh là đôi khi vi phạm các đảm bảo mà chúng được cho là phải cung cấp: ngay cả fsync cũng không đảm bảo hoạt động đúng [12]. Firmware của đĩa có thể chứa lỗi, giống như bất kỳ loại phần mềm nào khác [13, 14].
>
> • Các tương tác tinh vi giữa storage engine (bộ máy lưu trữ) và cách triển khai của hệ thống tệp (filesystem) có thể dẫn đến các lỗi khó truy vết, và có thể khiến các tệp trên đĩa bị hỏng sau một lần crash [15, 16].
>
> • Dữ liệu trên đĩa có thể dần dần bị hỏng mà không được phát hiện [17]. Nếu dữ liệu đã bị hỏng trong một thời gian, các bản sao và các bản sao lưu gần đây cũng có thể bị hỏng. Trong trường hợp này, bạn sẽ cần phải cố gắng khôi phục dữ liệu từ một bản sao lưu trong quá khứ (historical backup).
>
> • Một nghiên cứu về các ổ SSD cho thấy rằng từ 30% đến 80% số ổ phát triển ít nhất một khối hỏng (bad block) trong vòng bốn năm hoạt động đầu tiên [18]. Ổ cứng từ tính (magnetic hard drives) có tỷ lệ phát sinh các sector hỏng (bad sectors) thấp hơn, nhưng lại có tỷ lệ hỏng hoàn toàn cao hơn so với SSD.
>
> • Nếu một ổ SSD bị ngắt khỏi nguồn điện, nó có thể bắt đầu mất dữ liệu trong vòng vài tuần, tùy thuộc vào nhiệt độ [19].
>
> Trên thực tế, không có một kỹ thuật đơn lẻ nào có thể cung cấp các đảm bảo tuyệt đối. Chỉ có nhiều kỹ thuật giảm thiểu rủi ro (risk-reduction) khác nhau, bao gồm ghi vào đĩa, nhân bản sang các máy ở xa, và sao lưu—và chúng có thể và nên được sử dụng kết hợp với nhau. Như mọi khi, việc tiếp nhận bất kỳ "đảm bảo" lý thuyết nào với một thái độ hoài nghi lành mạnh là điều khôn ngoan.

[^i]: Joe Hellerstein đã nhận xét rằng chữ C trong ACID được "ném vào để cho từ viết tắt nghe xuôi tai" trong bài báo của Härder và Reuter [7], và rằng nó không được coi là quan trọng vào thời điểm đó.


### Single-Object and Multi-Object Operations (Thao tác trên một đối tượng và nhiều đối tượng)

Để tóm tắt lại, trong ACID, atomicity (tính nguyên tử) và isolation (tính cô lập) mô tả những gì cơ sở dữ liệu nên làm nếu một client thực hiện nhiều thao tác ghi (write) trong cùng một transaction:

**Atomicity (Tính nguyên tử)**

Nếu một lỗi xảy ra giữa chừng trong một chuỗi các thao tác ghi, transaction nên bị abort (hủy bỏ), và những thao tác ghi đã được thực hiện cho đến thời điểm đó nên bị loại bỏ. Nói cách khác, cơ sở dữ liệu giúp bạn không phải lo lắng về sự cố một phần (partial failure), bằng cách đưa ra một sự bảo đảm "tất-cả-hoặc-không-gì" (all-or-nothing).

**Isolation (Tính cô lập)**

Các transaction đang chạy đồng thời (concurrently) không nên can thiệp lẫn nhau. Ví dụ, nếu một transaction thực hiện nhiều thao tác ghi, thì một transaction khác nên thấy hoặc toàn bộ hoặc không gì trong số các thao tác ghi đó, chứ không phải một tập con nào đó.

Những định nghĩa này giả định rằng bạn muốn sửa đổi nhiều đối tượng (các hàng, tài liệu, bản ghi) cùng một lúc. Các multi-object transaction (transaction trên nhiều đối tượng) như vậy thường cần thiết nếu nhiều mẩu dữ liệu cần được giữ đồng bộ với nhau. Hình 7-2 cho thấy một ví dụ từ một ứng dụng email. Để hiển thị số lượng tin nhắn chưa đọc của một người dùng, bạn có thể truy vấn một thứ gì đó như:

```sql
SELECT COUNT(*) FROM emails WHERE recipient_id = 2 AND unread_flag = true
```

Tuy nhiên, bạn có thể thấy truy vấn này quá chậm nếu có nhiều email, và quyết định lưu trữ số lượng tin nhắn chưa đọc trong một trường riêng biệt (một kiểu phi chuẩn hóa - denormalization). Bây giờ, mỗi khi một tin nhắn mới đến, bạn cũng phải tăng (increment) bộ đếm chưa đọc lên, và mỗi khi một tin nhắn được đánh dấu là đã đọc, bạn cũng phải giảm (decrement) bộ đếm chưa đọc đi.

Trong Hình 7-2, người dùng 2 gặp phải một sự bất thường (anomaly): danh sách hộp thư hiển thị một tin nhắn chưa đọc, nhưng bộ đếm hiển thị không có tin nhắn chưa đọc nào bởi vì việc tăng bộ đếm vẫn chưa xảy ra.[^2] Isolation lẽ ra đã ngăn chặn được vấn đề này bằng cách đảm bảo rằng người dùng 2 thấy hoặc cả email vừa được chèn vào lẫn bộ đếm đã được cập nhật, hoặc không thấy cái nào, chứ không phải một điểm trung gian không nhất quán nào đó.

_(Hình 7-2: Sơ đồ timeline cho thấy hai transaction; một transaction đọc các thao tác ghi chưa được commit của transaction kia, dẫn đến bộ đếm chưa đọc bằng 0 trong khi danh sách hộp thư vẫn hiển thị một email chưa đọc.)_

**Hình 7-2. Vi phạm isolation: một transaction đọc các thao tác ghi chưa được commit của một transaction khác (một "dirty read" - đọc bẩn).**

Hình 7-3 minh họa nhu cầu về atomicity: nếu một lỗi xảy ra ở đâu đó trong suốt quá trình diễn ra transaction, nội dung của hộp thư và bộ đếm chưa đọc có thể trở nên mất đồng bộ. Trong một transaction nguyên tử (atomic), nếu việc cập nhật bộ đếm thất bại, transaction bị abort và email vừa được chèn vào sẽ bị rollback (cuộn lại, hoàn tác).

_(Hình 7-3: Sơ đồ timeline cho thấy một transaction trong đó email được chèn vào thành công nhưng việc cập nhật bộ đếm gặp lỗi; atomicity đảm bảo email được chèn cũng bị hoàn tác để tránh trạng thái không nhất quán.)_

**Hình 7-3. Atomicity đảm bảo rằng nếu một lỗi xảy ra thì bất kỳ thao tác ghi nào trước đó từ transaction đó đều bị hoàn tác, để tránh một trạng thái không nhất quán.**

Multi-object transaction đòi hỏi một cách nào đó để xác định những thao tác đọc và ghi nào thuộc về cùng một transaction. Trong các cơ sở dữ liệu quan hệ (relational database), điều đó thường được thực hiện dựa trên kết nối TCP của client đến máy chủ cơ sở dữ liệu: trên bất kỳ kết nối cụ thể nào, mọi thứ nằm giữa một câu lệnh `BEGIN TRANSACTION` và một câu lệnh `COMMIT` được coi là một phần của cùng một transaction.[^3]

Mặt khác, nhiều cơ sở dữ liệu phi quan hệ (nonrelational) không có một cách như vậy để nhóm các thao tác lại với nhau. Ngay cả khi có một API trên nhiều đối tượng (ví dụ, một kho lưu trữ key-value có thể có một thao tác multi-put cập nhật nhiều khóa trong một thao tác), điều đó không nhất thiết có nghĩa là nó có ngữ nghĩa transaction (transaction semantics): lệnh đó có thể thành công với một số khóa và thất bại với những khóa khác, để lại cơ sở dữ liệu trong một trạng thái được cập nhật một phần.

#### Single-object writes (Ghi trên một đối tượng)

Atomicity và isolation cũng áp dụng khi một đối tượng đơn lẻ đang bị thay đổi. Ví dụ, hãy tưởng tượng bạn đang ghi một tài liệu JSON 20 KB vào một cơ sở dữ liệu:

- Nếu kết nối mạng bị gián đoạn sau khi 10 KB đầu tiên đã được gửi đi, cơ sở dữ liệu có lưu trữ đoạn JSON 10 KB không thể phân tích cú pháp (unparseable) đó không?
- Nếu nguồn điện bị mất trong khi cơ sở dữ liệu đang ở giữa quá trình ghi đè giá trị trước đó lên đĩa, bạn có rốt cuộc nhận được giá trị cũ và giá trị mới bị ghép nối với nhau không?
- Nếu một client khác đọc tài liệu đó trong khi thao tác ghi đang diễn ra, nó có thấy một giá trị được cập nhật một phần không?

Những vấn đề này sẽ gây nhầm lẫn cực kỳ lớn, vì vậy các storage engine (động cơ lưu trữ) gần như đều nhằm mục đích cung cấp atomicity và isolation ở cấp độ của một đối tượng đơn lẻ (chẳng hạn như một cặp key-value) trên một node. Atomicity có thể được triển khai bằng cách sử dụng một log (nhật ký) để khôi phục sau sự cố (crash recovery) (xem "Making B-trees reliable" ở trang 82), và isolation có thể được triển khai bằng cách sử dụng một lock (khóa) trên mỗi đối tượng (chỉ cho phép một thread truy cập một đối tượng tại bất kỳ thời điểm nào).

Một số cơ sở dữ liệu cũng cung cấp các thao tác nguyên tử (atomic operation) phức tạp hơn,[^4] chẳng hạn như một thao tác increment (tăng), thao tác này loại bỏ nhu cầu về một chu trình đọc-sửa-ghi (read-modify-write cycle) giống như chu trình trong Hình 7-1. Một thao tác phổ biến tương tự là thao tác compare-and-set (so-sánh-và-đặt), thao tác này cho phép một thao tác ghi chỉ xảy ra nếu giá trị chưa bị thay đổi đồng thời bởi một ai đó khác (xem "Compare-and-set" ở trang 245).

Những thao tác trên một đối tượng này là hữu ích, vì chúng có thể ngăn chặn lost update (cập nhật bị mất) khi nhiều client cố gắng ghi lên cùng một đối tượng một cách đồng thời (xem "Preventing Lost Updates" ở trang 242). Tuy nhiên, chúng không phải là transaction theo nghĩa thông thường của từ này. Compare-and-set và các thao tác trên một đối tượng khác đã được đặt cho cái tên "lightweight transaction" (transaction nhẹ) hoặc thậm chí "ACID" vì mục đích tiếp thị [20, 21, 22], nhưng thuật ngữ đó gây hiểu lầm. Một transaction thường được hiểu là một cơ chế để nhóm nhiều thao tác trên nhiều đối tượng vào một đơn vị thực thi (unit of execution).

#### The need for multi-object transactions (Nhu cầu về transaction trên nhiều đối tượng)

Nhiều kho dữ liệu phân tán (distributed datastore) đã từ bỏ multi-object transaction bởi vì chúng khó triển khai xuyên qua các partition (phân vùng), và chúng có thể gây cản trở trong một số kịch bản đòi hỏi tính sẵn sàng (availability) hoặc hiệu năng (performance) rất cao. Tuy nhiên, không có gì về cơ bản ngăn cản các transaction trong một cơ sở dữ liệu phân tán, và chúng ta sẽ thảo luận về các cách triển khai của distributed transaction (transaction phân tán) trong Chương 9.

Nhưng liệu chúng ta có thực sự cần multi-object transaction hay không? Liệu có thể triển khai bất kỳ ứng dụng nào chỉ với một mô hình dữ liệu key-value và các thao tác trên một đối tượng không? Có một số trường hợp sử dụng (use case) trong đó các thao tác chèn (insert), cập nhật (update), và xóa (delete) trên một đối tượng là đủ. Tuy nhiên, trong nhiều trường hợp khác, các thao tác ghi lên nhiều đối tượng khác nhau cần được phối hợp với nhau:

- Trong một mô hình dữ liệu quan hệ, một hàng trong một bảng thường có một tham chiếu khóa ngoại (foreign key reference) đến một hàng trong một bảng khác. (Tương tự, trong một mô hình dữ liệu kiểu đồ thị - graph-like, một đỉnh (vertex) có các cạnh (edge) nối đến các đỉnh khác.) Multi-object transaction cho phép bạn đảm bảo rằng những tham chiếu này vẫn còn hợp lệ: khi chèn nhiều bản ghi tham chiếu lẫn nhau, các khóa ngoại phải đúng và được cập nhật, nếu không dữ liệu sẽ trở nên vô nghĩa.
- Trong một mô hình dữ liệu tài liệu (document data model), các trường cần được cập nhật cùng nhau thường nằm trong cùng một tài liệu, và tài liệu này được xử lý như một đối tượng đơn lẻ — không cần multi-object transaction khi cập nhật một tài liệu đơn lẻ. Tuy nhiên, các cơ sở dữ liệu tài liệu thiếu chức năng join cũng khuyến khích sự phi chuẩn hóa (denormalization) (xem "Relational Versus Document Databases Today" ở trang 38). Khi thông tin đã được phi chuẩn hóa cần được cập nhật, như trong ví dụ của Hình 7-2, bạn cần cập nhật nhiều tài liệu trong một lần. Transaction rất hữu ích trong tình huống này để ngăn chặn dữ liệu đã được phi chuẩn hóa khỏi bị mất đồng bộ.
- Trong các cơ sở dữ liệu có chỉ mục thứ cấp (secondary index) (gần như tất cả mọi thứ ngoại trừ các kho key-value thuần túy), các chỉ mục cũng cần được cập nhật mỗi khi bạn thay đổi một giá trị. Những chỉ mục này là các đối tượng cơ sở dữ liệu khác nhau xét từ góc độ transaction: ví dụ, nếu không có transaction isolation, có thể xảy ra việc một bản ghi xuất hiện trong một chỉ mục nhưng không xuất hiện trong một chỉ mục khác, bởi vì việc cập nhật chỉ mục thứ hai chưa xảy ra.

Những ứng dụng như vậy vẫn có thể được triển khai mà không cần transaction. Tuy nhiên, việc xử lý lỗi (error handling) trở nên phức tạp hơn nhiều khi không có atomicity, và việc thiếu isolation có thể gây ra các vấn đề về tính đồng thời (concurrency). Chúng ta sẽ thảo luận về những điều đó trong "Weak Isolation Levels" ở trang 233, và khám phá các phương pháp thay thế trong Chương 12.

#### Handling errors and aborts (Xử lý lỗi và việc abort)

Một tính năng quan trọng của một transaction là nó có thể bị abort và được thử lại (retry) một cách an toàn nếu một lỗi đã xảy ra. Các cơ sở dữ liệu ACID dựa trên triết lý này: nếu cơ sở dữ liệu đang ở trong tình trạng nguy cơ vi phạm sự bảo đảm của nó về atomicity, isolation, hoặc durability (tính bền vững), thì nó thà từ bỏ hoàn toàn transaction còn hơn là cho phép transaction đó tồn tại ở trạng thái dở dang.

Tuy nhiên, không phải mọi hệ thống đều tuân theo triết lý đó. Đặc biệt, các kho dữ liệu với nhân bản không-leader (leaderless replication) (xem "Leaderless Replication" ở trang 177) hoạt động nhiều hơn trên cơ sở "nỗ lực tốt nhất" (best effort), điều này có thể được tóm tắt là "cơ sở dữ liệu sẽ làm nhiều nhất có thể, và nếu nó gặp phải một lỗi, nó sẽ không hoàn tác một thứ mà nó đã làm" — vì vậy việc khôi phục sau lỗi là trách nhiệm của ứng dụng.

Lỗi chắc chắn sẽ xảy ra, nhưng nhiều lập trình viên phần mềm lại thích chỉ nghĩ về con đường suôn sẻ (happy path) hơn là về những phức tạp của việc xử lý lỗi. Ví dụ, các framework ánh xạ đối tượng-quan hệ (object-relational mapping - ORM) phổ biến như ActiveRecord của Rails và Django không thử lại các transaction đã bị abort — lỗi thường dẫn đến một exception (ngoại lệ) nổi lên dọc theo ngăn xếp (stack), vì vậy bất kỳ dữ liệu đầu vào nào của người dùng đều bị vứt bỏ và người dùng nhận được một thông báo lỗi. Điều này thật đáng tiếc, bởi vì toàn bộ mục đích của việc abort là để cho phép việc thử lại một cách an toàn.

Mặc dù việc thử lại một transaction đã bị abort là một cơ chế xử lý lỗi đơn giản và hiệu quả, nó không hoàn hảo:

- Nếu transaction thực sự đã thành công, nhưng mạng bị lỗi trong khi máy chủ cố gắng báo cho client biết về việc commit thành công (vì vậy client nghĩ rằng nó đã thất bại), thì việc thử lại transaction khiến nó được thực hiện hai lần — trừ khi bạn có một cơ chế khử trùng lặp (deduplication) bổ sung ở cấp độ ứng dụng.
- Nếu lỗi là do quá tải (overload), việc thử lại transaction sẽ làm cho vấn đề tồi tệ hơn, chứ không tốt hơn. Để tránh những chu trình phản hồi (feedback cycle) như vậy, bạn có thể giới hạn số lần thử lại, sử dụng exponential backoff (lùi lại theo cấp số nhân), và xử lý các lỗi liên quan đến quá tải một cách khác với các lỗi khác (nếu có thể).
- Việc thử lại chỉ đáng làm sau các lỗi tạm thời (transient error) (ví dụ do deadlock - bế tắc, vi phạm isolation, các gián đoạn mạng tạm thời, và failover - chuyển đổi dự phòng); sau một lỗi vĩnh viễn (permanent error) (ví dụ, vi phạm ràng buộc - constraint violation) thì việc thử lại sẽ là vô ích.
- Nếu transaction cũng có các tác dụng phụ (side effect) bên ngoài cơ sở dữ liệu, những tác dụng phụ đó có thể xảy ra ngay cả khi transaction bị abort. Ví dụ, nếu bạn đang gửi một email, bạn sẽ không muốn gửi lại email đó mỗi lần bạn thử lại transaction. Nếu bạn muốn chắc chắn rằng nhiều hệ thống khác nhau hoặc cùng commit hoặc cùng abort, thì two-phase commit (commit hai pha) có thể giúp ích (chúng ta sẽ thảo luận về điều này trong "Atomic Commit and Two-Phase Commit (2PC)" ở trang 354).
- Nếu tiến trình client thất bại trong khi đang thử lại, bất kỳ dữ liệu nào mà nó đang cố gắng ghi vào cơ sở dữ liệu đều bị mất.

[^2]: Có thể lập luận rằng một bộ đếm không chính xác trong một ứng dụng email không phải là một vấn đề đặc biệt nghiêm trọng. Thay vào đó, hãy nghĩ đến số dư tài khoản của một khách hàng thay cho bộ đếm chưa đọc, và một transaction thanh toán thay cho một email.

[^3]: Điều này không lý tưởng. Nếu kết nối TCP bị gián đoạn, transaction phải bị abort. Nếu sự gián đoạn xảy ra sau khi client đã yêu cầu một commit nhưng trước khi máy chủ xác nhận rằng commit đã xảy ra, thì client không biết liệu transaction đã được commit hay chưa. Để giải quyết vấn đề này, một trình quản lý transaction (transaction manager) có thể nhóm các thao tác theo một định danh transaction (transaction identifier) duy nhất không bị ràng buộc với một kết nối TCP cụ thể. Chúng ta sẽ trở lại chủ đề này trong "The End-to-End Argument for Databases" ở trang 516.

[^4]: Nói một cách chặt chẽ, thuật ngữ atomic increment (tăng nguyên tử) sử dụng từ "atomic" theo nghĩa của lập trình đa luồng (multi-threaded programming). Trong bối cảnh của ACID, nó thực ra nên được gọi là isolated increment hoặc serializable increment. Nhưng như vậy thì hơi xét nét quá mức.


## Weak Isolation Levels (Các mức cô lập yếu)

Nếu hai transaction không đụng đến cùng một dữ liệu, chúng có thể được chạy song song một cách an toàn, bởi vì không transaction nào phụ thuộc vào transaction kia. Các vấn đề về concurrency (tính đồng thời) — race condition (tình trạng tranh chấp) — chỉ phát sinh khi một transaction đọc dữ liệu đang đồng thời bị một transaction khác sửa đổi, hoặc khi hai transaction cùng lúc cố gắng sửa đổi cùng một dữ liệu.

Các bug về concurrency rất khó tìm ra bằng cách kiểm thử (testing), bởi vì những bug như vậy chỉ bị kích hoạt khi bạn gặp xui xẻo về thời điểm (timing). Những vấn đề về timing như vậy có thể xảy ra rất hiếm khi, và thường khó tái hiện. Concurrency cũng rất khó để suy luận, đặc biệt trong một ứng dụng lớn nơi bạn không nhất thiết biết những đoạn code nào khác đang truy cập database. Việc phát triển ứng dụng đã đủ khó nếu bạn chỉ có một người dùng tại một thời điểm; việc có nhiều người dùng đồng thời còn khiến nó khó hơn nhiều, bởi vì bất kỳ phần dữ liệu nào cũng có thể thay đổi một cách bất ngờ vào bất kỳ lúc nào.

Vì lý do đó, các database từ lâu đã cố gắng che giấu các vấn đề về concurrency khỏi các nhà phát triển ứng dụng bằng cách cung cấp transaction isolation (sự cô lập transaction). Về lý thuyết, isolation hẳn sẽ giúp cuộc sống của bạn dễ dàng hơn bằng cách cho phép bạn giả định rằng không có sự đồng thời nào đang diễn ra: serializable isolation (cô lập khả tuần tự hóa) có nghĩa là database đảm bảo rằng các transaction có cùng hiệu ứng như thể chúng được chạy một cách tuần tự (serially) (tức là từng cái một, không có bất kỳ sự đồng thời nào).

Trên thực tế, đáng tiếc là isolation không đơn giản như vậy. Serializable isolation có một cái giá về hiệu năng (performance), và nhiều database không muốn trả cái giá đó [8]. Do đó, việc các hệ thống sử dụng những mức isolation yếu hơn là phổ biến; những mức này bảo vệ chống lại một số vấn đề về concurrency, nhưng không phải tất cả. Những mức isolation đó khó hiểu hơn nhiều, và chúng có thể dẫn đến những bug tinh vi, nhưng dù vậy chúng vẫn được sử dụng trong thực tế [23].

Các bug về concurrency do transaction isolation yếu gây ra không chỉ là một vấn đề lý thuyết. Chúng đã gây ra thiệt hại đáng kể về tiền bạc [24, 25], dẫn đến việc bị các kiểm toán viên tài chính (financial auditors) điều tra [26], và làm hỏng dữ liệu của khách hàng [27]. Một bình luận phổ biến khi những vấn đề như vậy bị phát hiện là “Hãy dùng một database ACID nếu bạn đang xử lý dữ liệu tài chính!” — nhưng điều đó bỏ lỡ trọng tâm. Ngay cả nhiều hệ thống database quan hệ phổ biến (vốn thường được coi là “ACID”) cũng sử dụng isolation yếu, vậy nên chúng không nhất thiết ngăn được những bug này xảy ra.

Thay vì mù quáng dựa vào các công cụ, chúng ta cần phát triển một sự hiểu biết tốt về các loại vấn đề concurrency tồn tại, và cách ngăn chặn chúng. Khi đó chúng ta có thể xây dựng các ứng dụng đáng tin cậy và đúng đắn, bằng cách sử dụng những công cụ mà ta có trong tay.

Trong phần này, chúng ta sẽ xem xét một số mức isolation yếu (không khả tuần tự hóa — nonserializable) được sử dụng trong thực tế, và thảo luận chi tiết những loại race condition nào có thể và không thể xảy ra, để bạn có thể quyết định mức nào là phù hợp với ứng dụng của mình. Một khi đã làm xong việc đó, chúng ta sẽ thảo luận chi tiết về serializability (tính khả tuần tự hóa) (xem “Serializability” ở trang 251). Phần thảo luận của chúng ta về các mức isolation sẽ mang tính phi hình thức, sử dụng các ví dụ. Nếu bạn muốn có các định nghĩa và phân tích nghiêm ngặt về các thuộc tính của chúng, bạn có thể tìm thấy chúng trong các tài liệu học thuật [28, 29, 30].

### Read Committed (Đọc đã commit)

Mức cô lập transaction cơ bản nhất là read committed.[^v] Nó đưa ra hai sự đảm bảo:

1. Khi đọc từ database, bạn sẽ chỉ thấy dữ liệu đã được commit (không có dirty read — đọc bẩn).
2. Khi ghi vào database, bạn sẽ chỉ ghi đè lên dữ liệu đã được commit (không có dirty write — ghi bẩn).

Hãy thảo luận hai sự đảm bảo này một cách chi tiết hơn.

#### No dirty reads (Không có đọc bẩn)

Hãy hình dung một transaction đã ghi một số dữ liệu vào database, nhưng transaction đó chưa commit hoặc abort. Liệu một transaction khác có thể thấy dữ liệu chưa được commit đó không? Nếu có, thì điều đó được gọi là một dirty read (đọc bẩn) [2].

Các transaction chạy ở mức cô lập read committed phải ngăn chặn dirty read. Điều này có nghĩa là bất kỳ thao tác ghi nào của một transaction chỉ trở nên hiển thị với những transaction khác khi transaction đó commit (và khi đó tất cả các thao tác ghi của nó trở nên hiển thị cùng một lúc). Điều này được minh họa trong Hình 7-4, nơi người dùng 1 (user 1) đã đặt x = 3, nhưng lệnh get x của người dùng 2 (user 2) vẫn trả về giá trị cũ là 2, trong khi người dùng 1 chưa commit.

_(Hình 7-4: Sơ đồ timeline transaction — user 1 đặt x = 2 rồi set x = 3 nhưng chưa commit; user 2 thực hiện get x và vẫn nhận giá trị cũ 2 cho đến khi user 1 commit, sau đó get x mới trả về 3.)_

**Hình 7-4. Không có dirty read: người dùng 2 chỉ thấy giá trị mới của x sau khi transaction của người dùng 1 đã commit.**

Có một vài lý do vì sao việc ngăn chặn dirty read là hữu ích:

- Nếu một transaction cần cập nhật vài object, một dirty read có nghĩa là một transaction khác có thể thấy một số cập nhật nhưng không thấy những cập nhật khác. Ví dụ, trong Hình 7-2, người dùng thấy email chưa đọc mới nhưng không thấy bộ đếm (counter) đã được cập nhật. Đây là một dirty read của email đó. Việc thấy database ở trạng thái được cập nhật một phần khiến người dùng bối rối và có thể khiến các transaction khác đưa ra những quyết định sai.
- Nếu một transaction bị abort, mọi thao tác ghi mà nó đã thực hiện cần phải được rollback (như trong Hình 7-3). Nếu database cho phép dirty read, điều đó có nghĩa là một transaction có thể thấy dữ liệu sau đó bị rollback — tức là dữ liệu không bao giờ thực sự được commit vào database. Việc suy luận về các hệ quả nhanh chóng trở nên rối trí.

#### No dirty writes (Không có ghi bẩn)

Điều gì xảy ra nếu hai transaction đồng thời cố gắng cập nhật cùng một object trong một database? Chúng ta không biết các thao tác ghi sẽ diễn ra theo thứ tự nào, nhưng chúng ta thường giả định rằng thao tác ghi sau ghi đè lên thao tác ghi trước.

Tuy nhiên, điều gì xảy ra nếu thao tác ghi trước là một phần của một transaction chưa được commit, vậy nên thao tác ghi sau ghi đè lên một giá trị chưa được commit? Điều này được gọi là một dirty write (ghi bẩn) [28]. Các transaction chạy ở mức cô lập read committed phải ngăn chặn dirty write, thường bằng cách trì hoãn thao tác ghi thứ hai cho đến khi transaction của thao tác ghi thứ nhất đã commit hoặc abort.

Bằng cách ngăn chặn dirty write, mức cô lập này tránh được một số loại vấn đề concurrency:

- Nếu các transaction cập nhật nhiều object, dirty write có thể dẫn đến một kết cục tồi tệ. Ví dụ, hãy xem xét Hình 7-5, minh họa một website bán xe cũ trên đó hai người, Alice và Bob, đang đồng thời cố gắng mua cùng một chiếc xe. Việc mua một chiếc xe đòi hỏi hai thao tác ghi vào database: bản niêm yết (listing) trên website cần được cập nhật để phản ánh người mua, và hóa đơn bán hàng (sales invoice) cần được gửi đến người mua. Trong trường hợp của Hình 7-5, việc bán được trao cho Bob (vì anh ta thực hiện thao tác cập nhật thắng cuộc vào bảng listings), nhưng hóa đơn lại được gửi đến Alice (vì cô ta thực hiện thao tác cập nhật thắng cuộc vào bảng invoices). Read committed ngăn chặn những sự cố như vậy.
- Tuy nhiên, read committed không ngăn chặn race condition giữa hai lần tăng bộ đếm (counter increments) trong Hình 7-1. Trong trường hợp này, thao tác ghi thứ hai diễn ra sau khi transaction thứ nhất đã commit, vậy nên nó không phải là một dirty write. Nó vẫn không đúng, nhưng vì một lý do khác — trong “Preventing Lost Updates” (Ngăn chặn các cập nhật bị mất) ở trang 242, chúng ta sẽ thảo luận cách làm cho những lần tăng bộ đếm như vậy trở nên an toàn.

_(Hình 7-5: Sơ đồ timeline transaction — Alice và Bob cùng mua một chiếc xe; do dirty write, thao tác cập nhật bảng listings thắng cuộc thuộc về Bob còn thao tác cập nhật bảng invoices thắng cuộc thuộc về Alice, khiến dữ liệu bị trộn lẫn không nhất quán.)_

**Hình 7-5. Với dirty write, các thao tác ghi xung đột từ các transaction khác nhau có thể bị trộn lẫn vào nhau.**

#### Implementing read committed (Triển khai read committed)

Read committed là một mức isolation rất phổ biến. Nó là thiết lập mặc định trong Oracle 11g, PostgreSQL, SQL Server 2012, MemSQL, và nhiều database khác [8].

Phổ biến nhất, các database ngăn chặn dirty write bằng cách sử dụng row-level lock (khóa ở mức hàng): khi một transaction muốn sửa đổi một object cụ thể (một hàng — row — hoặc một document), trước tiên nó phải giành được một lock (khóa) trên object đó. Sau đó nó phải giữ lock đó cho đến khi transaction được commit hoặc abort. Chỉ một transaction có thể giữ lock cho bất kỳ object nào tại một thời điểm; nếu một transaction khác muốn ghi vào cùng object đó, nó phải chờ cho đến khi transaction thứ nhất được commit hoặc abort trước khi nó có thể giành được lock và tiếp tục. Việc khóa này được các database thực hiện một cách tự động ở chế độ read committed (hoặc các mức isolation mạnh hơn).

Làm thế nào để chúng ta ngăn chặn dirty read? Một lựa chọn sẽ là sử dụng cùng lock đó, và yêu cầu bất kỳ transaction nào muốn đọc một object phải giành lock trong chốc lát rồi giải phóng nó ngay lập tức sau khi đọc xong. Điều này sẽ đảm bảo rằng một thao tác đọc không thể xảy ra trong khi một object đang có một giá trị bẩn, chưa được commit (bởi vì trong khoảng thời gian đó lock sẽ được giữ bởi transaction đã thực hiện thao tác ghi).

Tuy nhiên, cách tiếp cận yêu cầu read lock (khóa đọc) không hoạt động tốt trong thực tế, bởi vì một transaction ghi chạy lâu (long-running write transaction) có thể buộc nhiều transaction chỉ-đọc (read-only) phải chờ cho đến khi transaction chạy lâu đó hoàn tất. Điều này gây hại cho thời gian phản hồi (response time) của các transaction chỉ-đọc và tệ cho khả năng vận hành (operability): một sự chậm lại ở một phần của ứng dụng có thể có hiệu ứng dây chuyền (knock-on effect) ở một phần hoàn toàn khác của ứng dụng, do phải chờ các lock.

Vì lý do đó, hầu hết các database[^vi] ngăn chặn dirty read bằng cách tiếp cận được minh họa trong Hình 7-4: với mỗi object được ghi, database ghi nhớ cả giá trị cũ đã được commit lẫn giá trị mới được đặt bởi transaction hiện đang giữ write lock (khóa ghi). Trong khi transaction còn đang diễn ra, bất kỳ transaction nào khác đọc object đó đơn giản là được trả về giá trị cũ. Chỉ khi giá trị mới được commit thì các transaction mới chuyển sang đọc giá trị mới.

[^v]: Một số database hỗ trợ một mức isolation thậm chí còn yếu hơn được gọi là read uncommitted (đọc chưa commit). Nó ngăn chặn dirty write, nhưng không ngăn chặn dirty read.

[^vi]: Tại thời điểm viết cuốn sách này, các database chính thống (mainstream) duy nhất sử dụng lock cho mức cô lập read committed là IBM DB2 và Microsoft SQL Server ở cấu hình read_committed_snapshot=off [23, 36].


### Snapshot Isolation and Repeatable Read (Cô lập ảnh chụp và đọc lặp lại)

Nếu bạn nhìn read committed isolation một cách hời hợt, có thể bạn sẽ nghĩ rằng nó làm được mọi thứ mà một transaction cần làm: nó cho phép abort (cần thiết cho atomicity), nó ngăn việc đọc kết quả chưa hoàn chỉnh của các transaction, và nó ngăn các thao tác ghi đồng thời (concurrent write) bị lẫn lộn vào nhau. Quả thực, đó là những tính năng hữu ích, và là những đảm bảo mạnh hơn nhiều so với những gì bạn có được từ một hệ thống không có transaction.

Tuy nhiên, vẫn còn rất nhiều cách mà bạn có thể gặp lỗi đồng thời (concurrency bug) khi sử dụng isolation level này. Ví dụ, Hình 7-6 minh họa một vấn đề có thể xảy ra với read committed.

_(Hình 7-6: Read skew — Alice quan sát cơ sở dữ liệu ở một trạng thái không nhất quán. Sơ đồ timeline cho thấy Alice đọc số dư tài khoản 1 (nhận về $500) trước khi một transaction chuyển tiền commit, rồi đọc số dư tài khoản 2 (nhận về $400) sau khi việc trừ tiền đã hoàn tất; khoản chuyển $100 từ tài khoản 1 sang tài khoản 2 nằm xen giữa hai lần đọc đó.)_

**Hình 7-6. Read skew: Alice quan sát cơ sở dữ liệu ở một trạng thái không nhất quán.**

Giả sử Alice có $1,000 tiền tiết kiệm tại một ngân hàng, được chia thành hai tài khoản, mỗi tài khoản $500. Bây giờ một transaction chuyển $100 từ một trong các tài khoản của cô sang tài khoản kia. Nếu cô không may xem danh sách số dư tài khoản của mình đúng vào thời điểm transaction đó đang được xử lý, cô có thể nhìn thấy số dư của một tài khoản tại thời điểm trước khi khoản tiền đến đã được nhận (với số dư $500), và tài khoản kia sau khi khoản tiền đi đã được chuyển (số dư mới là $400). Đối với Alice, lúc này có vẻ như cô chỉ có tổng cộng $900 trong các tài khoản của mình—dường như $100 đã biến mất vào hư không.

Sự bất thường (anomaly) này được gọi là nonrepeatable read (đọc không lặp lại) hay read skew (lệch khi đọc): nếu Alice đọc số dư của tài khoản 1 một lần nữa vào cuối transaction, cô sẽ thấy một giá trị khác ($600) so với giá trị cô đã thấy trong truy vấn trước đó. Read skew được xem là chấp nhận được dưới read committed isolation: các số dư tài khoản mà Alice nhìn thấy quả thực đã được commit tại thời điểm cô đọc chúng.

> Thuật ngữ skew (lệch) tiếc thay lại bị dùng theo nhiều nghĩa chồng chéo: trước đây chúng ta đã dùng nó theo nghĩa một khối lượng công việc mất cân bằng có các điểm nóng (hot spot) (xem "Skewed Workloads and Relieving Hot Spots" ở trang 205), trong khi ở đây nó có nghĩa là một sự bất thường về thời điểm (timing anomaly).

Trong trường hợp của Alice, đây không phải là một vấn đề dai dẳng, bởi vì rất có khả năng cô sẽ thấy số dư tài khoản nhất quán nếu cô tải lại trang web ngân hàng trực tuyến vài giây sau đó. Tuy nhiên, một số tình huống không thể dung thứ cho sự không nhất quán tạm thời như vậy:

Sao lưu (Backups)

Việc thực hiện sao lưu đòi hỏi tạo một bản sao của toàn bộ cơ sở dữ liệu, điều này có thể mất nhiều giờ trên một cơ sở dữ liệu lớn. Trong khoảng thời gian mà quá trình sao lưu đang chạy, các thao tác ghi sẽ tiếp tục được thực hiện vào cơ sở dữ liệu. Do đó, bạn có thể rốt cuộc có một số phần của bản sao lưu chứa phiên bản dữ liệu cũ hơn, và các phần khác chứa phiên bản mới hơn. Nếu bạn cần khôi phục từ một bản sao lưu như vậy, những sự không nhất quán (chẳng hạn như tiền biến mất) sẽ trở thành vĩnh viễn.

Truy vấn phân tích và kiểm tra tính toàn vẹn (Analytic queries and integrity checks)

Đôi khi, bạn có thể muốn chạy một truy vấn quét qua các phần lớn của cơ sở dữ liệu. Những truy vấn như vậy phổ biến trong phân tích (analytics) (xem "Transaction Processing or Analytics?" ở trang 90), hoặc có thể là một phần của một đợt kiểm tra tính toàn vẹn (integrity check) định kỳ để đảm bảo mọi thứ đều ổn (giám sát tình trạng hỏng dữ liệu). Những truy vấn này có khả năng trả về các kết quả vô nghĩa nếu chúng quan sát các phần của cơ sở dữ liệu tại các thời điểm khác nhau.

Snapshot isolation (cô lập ảnh chụp) [28] là giải pháp phổ biến nhất cho vấn đề này. Ý tưởng là mỗi transaction đọc từ một ảnh chụp (snapshot) nhất quán của cơ sở dữ liệu—nghĩa là, transaction nhìn thấy tất cả dữ liệu đã được commit trong cơ sở dữ liệu tại thời điểm bắt đầu transaction. Ngay cả khi dữ liệu sau đó bị thay đổi bởi một transaction khác, mỗi transaction chỉ nhìn thấy dữ liệu cũ từ thời điểm cụ thể đó.

Snapshot isolation là một điều rất có lợi cho các truy vấn chỉ-đọc (read-only) chạy lâu như sao lưu và phân tích. Rất khó để suy luận về ý nghĩa của một truy vấn nếu dữ liệu mà nó thao tác trên đó đang thay đổi cùng lúc với khi truy vấn đang thực thi. Khi một transaction có thể nhìn thấy một ảnh chụp nhất quán của cơ sở dữ liệu, được đóng băng tại một thời điểm cụ thể, thì việc hiểu nó sẽ dễ dàng hơn nhiều.

Snapshot isolation là một tính năng phổ biến: nó được hỗ trợ bởi PostgreSQL, MySQL với storage engine InnoDB, Oracle, SQL Server, và những hệ khác [23, 31, 32].

#### Implementing snapshot isolation

Giống như read committed isolation, các cách triển khai snapshot isolation thường sử dụng write lock (khóa ghi) để ngăn dirty write (xem "Implementing read committed" ở trang 236), điều này có nghĩa là một transaction thực hiện một thao tác ghi có thể chặn tiến trình của một transaction khác đang ghi vào cùng một object. Tuy nhiên, các thao tác đọc không đòi hỏi bất kỳ khóa nào. Từ quan điểm hiệu năng, một nguyên tắc then chốt của snapshot isolation là các bên đọc không bao giờ chặn các bên ghi, và các bên ghi không bao giờ chặn các bên đọc (readers never block writers, and writers never block readers). Điều này cho phép một cơ sở dữ liệu xử lý các truy vấn đọc chạy lâu trên một ảnh chụp nhất quán cùng lúc với việc xử lý các thao tác ghi một cách bình thường, mà không có bất kỳ sự tranh chấp khóa (lock contention) nào giữa hai bên.

Để triển khai snapshot isolation, các cơ sở dữ liệu sử dụng một dạng tổng quát hóa của cơ chế mà chúng ta đã thấy để ngăn dirty read trong Hình 7-4. Cơ sở dữ liệu có khả năng phải giữ vài phiên bản đã commit khác nhau của một object, bởi vì các transaction đang trong tiến trình khác nhau có thể cần nhìn thấy trạng thái của cơ sở dữ liệu tại các thời điểm khác nhau. Bởi vì nó duy trì vài phiên bản của một object cạnh nhau, kỹ thuật này được gọi là multi-version concurrency control (MVCC) (điều khiển đồng thời đa phiên bản).

Nếu một cơ sở dữ liệu chỉ cần cung cấp read committed isolation, mà không cần snapshot isolation, thì việc giữ hai phiên bản của một object sẽ là đủ: phiên bản đã commit và phiên bản đã-bị-ghi-đè-nhưng-chưa-commit. Tuy nhiên, các storage engine hỗ trợ snapshot isolation thường cũng dùng MVCC cho cả read committed isolation level của chúng. Một cách tiếp cận điển hình là read committed dùng một ảnh chụp riêng cho mỗi truy vấn, trong khi snapshot isolation dùng cùng một ảnh chụp cho toàn bộ một transaction.

Hình 7-7 minh họa cách snapshot isolation dựa trên MVCC được triển khai trong PostgreSQL [31] (các cách triển khai khác cũng tương tự). Khi một transaction được khởi động, nó được cấp một transaction ID (txid) duy nhất, luôn-tăng-dần.[^vii] Bất cứ khi nào một transaction ghi bất cứ thứ gì vào cơ sở dữ liệu, dữ liệu mà nó ghi sẽ được gắn nhãn bằng transaction ID của bên ghi.

_(Hình 7-7: Triển khai snapshot isolation bằng các object đa phiên bản. Sơ đồ cho thấy transaction 12 đọc bảng accounts trong khi transaction 13 trừ $100 từ tài khoản 2; bảng chứa các hàng với các trường created_by và deleted_by cho mỗi phiên bản của tài khoản 1 và tài khoản 2.)_

**Hình 7-7. Triển khai snapshot isolation bằng các object đa phiên bản.**

Mỗi hàng trong một bảng có một trường `created_by`, chứa ID của transaction đã chèn hàng này vào bảng. Hơn nữa, mỗi hàng có một trường `deleted_by`, ban đầu để trống. Nếu một transaction xóa một hàng, hàng đó thực ra không bị xóa khỏi cơ sở dữ liệu, mà nó được đánh dấu để xóa bằng cách đặt trường `deleted_by` thành ID của transaction đã yêu cầu việc xóa. Vào một thời điểm nào đó về sau, khi chắc chắn rằng không còn transaction nào có thể truy cập dữ liệu đã bị xóa được nữa, một tiến trình thu gom rác (garbage collection) trong cơ sở dữ liệu sẽ loại bỏ bất kỳ hàng nào được đánh dấu để xóa và giải phóng không gian của chúng.

Một thao tác cập nhật (update) về mặt nội bộ được dịch thành một thao tác xóa (delete) và một thao tác tạo (create). Ví dụ, trong Hình 7-7, transaction 13 trừ $100 từ tài khoản 2, thay đổi số dư từ $500 thành $400. Bảng accounts giờ đây thực ra chứa hai hàng cho tài khoản 2: một hàng có số dư $500 đã được đánh dấu là đã xóa bởi transaction 13, và một hàng có số dư $400 đã được tạo bởi transaction 13.

#### Visibility rules for observing a consistent snapshot

Khi một transaction đọc từ cơ sở dữ liệu, các transaction ID được dùng để quyết định object nào nó có thể nhìn thấy và object nào là vô hình (invisible). Bằng cách định nghĩa cẩn thận các quy tắc về tính nhìn thấy được (visibility rules), cơ sở dữ liệu có thể trình bày một ảnh chụp nhất quán của cơ sở dữ liệu cho ứng dụng. Việc này hoạt động như sau:

1. Tại thời điểm bắt đầu mỗi transaction, cơ sở dữ liệu lập một danh sách tất cả các transaction khác đang trong tiến trình (chưa commit hoặc chưa abort) tại thời điểm đó. Bất kỳ thao tác ghi nào mà các transaction đó đã thực hiện đều bị bỏ qua, ngay cả khi các transaction đó sau này có commit.
2. Bất kỳ thao tác ghi nào được thực hiện bởi các transaction đã abort đều bị bỏ qua.
3. Bất kỳ thao tác ghi nào được thực hiện bởi các transaction có transaction ID lớn hơn (về sau) (tức là, các transaction đã bắt đầu sau khi transaction hiện tại bắt đầu) đều bị bỏ qua, bất kể các transaction đó đã commit hay chưa.
4. Tất cả các thao tác ghi khác đều nhìn thấy được đối với các truy vấn của ứng dụng.

Những quy tắc này áp dụng cho cả việc tạo lẫn việc xóa các object. Trong Hình 7-7, khi transaction 12 đọc từ tài khoản 2, nó nhìn thấy số dư $500 bởi vì việc xóa số dư $500 đã được thực hiện bởi transaction 13 (theo quy tắc 3, transaction 12 không thể nhìn thấy một thao tác xóa được thực hiện bởi transaction 13), và việc tạo số dư $400 chưa nhìn thấy được (theo cùng quy tắc đó).

Nói cách khác, một object là nhìn thấy được nếu cả hai điều kiện sau đều đúng:

- Tại thời điểm khi transaction của bên đọc bắt đầu, transaction đã tạo object đó đã commit rồi.
- Object không bị đánh dấu để xóa, hoặc nếu có, thì transaction đã yêu cầu việc xóa chưa commit tại thời điểm khi transaction của bên đọc bắt đầu.

Một transaction chạy lâu có thể tiếp tục sử dụng một ảnh chụp trong một thời gian dài, tiếp tục đọc các giá trị mà (từ quan điểm của các transaction khác) đã bị ghi đè hoặc bị xóa từ lâu. Bằng cách không bao giờ cập nhật các giá trị tại chỗ (in place) mà thay vào đó tạo một phiên bản mới mỗi khi một giá trị bị thay đổi, cơ sở dữ liệu có thể cung cấp một ảnh chụp nhất quán trong khi chỉ phải chịu một chi phí phụ trội (overhead) nhỏ.

#### Indexes and snapshot isolation

Các index hoạt động như thế nào trong một cơ sở dữ liệu đa phiên bản? Một lựa chọn là để index chỉ đơn giản trỏ tới tất cả các phiên bản của một object và yêu cầu một truy vấn index lọc ra bất kỳ phiên bản object nào không nhìn thấy được đối với transaction hiện tại. Khi việc thu gom rác (garbage collection) loại bỏ các phiên bản object cũ không còn nhìn thấy được đối với bất kỳ transaction nào nữa, các mục index (index entry) tương ứng cũng có thể được loại bỏ.

Trên thực tế, nhiều chi tiết triển khai quyết định hiệu năng của multi-version concurrency control. Ví dụ, PostgreSQL có các tối ưu hóa để tránh các thao tác cập nhật index nếu các phiên bản khác nhau của cùng một object có thể vừa trên cùng một trang (page) [31].

Một cách tiếp cận khác được sử dụng trong CouchDB, Datomic, và LMDB. Mặc dù chúng cũng dùng B-tree (xem "B-Trees" ở trang 79), chúng dùng một biến thể append-only/copy-on-write (chỉ-thêm/sao-chép-khi-ghi) không ghi đè các trang của cây khi chúng được cập nhật, mà thay vào đó tạo một bản sao mới của mỗi trang được sửa đổi. Các trang cha, lên đến tận gốc (root) của cây, được sao chép và cập nhật để trỏ tới các phiên bản mới của các trang con của chúng. Bất kỳ trang nào không bị ảnh hưởng bởi một thao tác ghi đều không cần được sao chép, và vẫn giữ nguyên không thay đổi (immutable) [33, 34, 35].

Với các B-tree append-only, mỗi write transaction (hoặc lô (batch) các transaction) tạo một gốc B-tree mới, và một gốc cụ thể là một ảnh chụp nhất quán của cơ sở dữ liệu tại thời điểm khi nó được tạo. Không cần phải lọc ra các object dựa trên transaction ID bởi vì các thao tác ghi tiếp theo không thể sửa đổi một B-tree hiện có; chúng chỉ có thể tạo các gốc cây mới. Tuy nhiên, cách tiếp cận này cũng đòi hỏi một tiến trình nền (background process) cho việc nén (compaction) và thu gom rác.

#### Repeatable read and naming confusion

Snapshot isolation là một isolation level hữu ích, đặc biệt cho các transaction chỉ-đọc. Tuy nhiên, nhiều cơ sở dữ liệu triển khai nó lại gọi nó bằng các tên khác nhau. Trong Oracle nó được gọi là serializable, còn trong PostgreSQL và MySQL nó được gọi là repeatable read (đọc lặp lại) [23].

Lý do của sự nhầm lẫn về tên gọi này là vì chuẩn SQL không có khái niệm snapshot isolation, bởi vì chuẩn này dựa trên định nghĩa các isolation level năm 1975 của System R [2] và snapshot isolation lúc đó chưa được phát minh. Thay vào đó, nó định nghĩa repeatable read, thứ nhìn hời hợt thì có vẻ tương tự snapshot isolation. PostgreSQL và MySQL gọi snapshot isolation level của họ là repeatable read bởi vì nó đáp ứng các yêu cầu của chuẩn, và vì vậy họ có thể tuyên bố tuân thủ chuẩn (standards compliance).

Tiếc thay, định nghĩa các isolation level của chuẩn SQL có khiếm khuyết—nó mơ hồ, thiếu chính xác, và không độc lập với cách triển khai (implementation-independent) như một chuẩn nên có [28]. Mặc dù vài cơ sở dữ liệu triển khai repeatable read, có những khác biệt lớn trong các đảm bảo mà chúng thực sự cung cấp, dù bề ngoài là đã được chuẩn hóa [23]. Đã có một định nghĩa hình thức (formal definition) của repeatable read trong tài liệu nghiên cứu [29, 30], nhưng hầu hết các cách triển khai không thỏa mãn định nghĩa hình thức đó. Và để làm cho mọi chuyện tồi tệ hơn nữa, IBM DB2 dùng "repeatable read" để chỉ serializability [8].

Hệ quả là, chẳng ai thực sự biết repeatable read có nghĩa là gì.

[^vii]: Nói chính xác, các transaction ID là các số nguyên 32-bit, nên chúng tràn (overflow) sau khoảng 4 tỷ transaction. Tiến trình vacuum của PostgreSQL thực hiện việc dọn dẹp (cleanup) bảo đảm rằng việc tràn không ảnh hưởng đến dữ liệu.


### Ngăn ngừa Lost Updates (Mất cập nhật)

Các mức cô lập read committed và snapshot isolation mà chúng ta đã thảo luận cho đến nay chủ yếu nói về những đảm bảo về việc một transaction chỉ-đọc (read-only) có thể nhìn thấy gì khi có các thao tác ghi diễn ra đồng thời. Chúng ta hầu như đã bỏ qua vấn đề hai transaction ghi đồng thời — ta mới chỉ thảo luận về dirty write (xem "No dirty writes" ở trang 235), một loại xung đột ghi-ghi (write-write conflict) cụ thể có thể xảy ra.

Có một số loại xung đột thú vị khác có thể xảy ra giữa các transaction ghi đồng thời. Loại nổi tiếng nhất trong số đó là vấn đề lost update (mất cập nhật), được minh họa trong Hình 7-1 với ví dụ về hai thao tác tăng bộ đếm (counter increment) đồng thời.

Vấn đề lost update có thể xảy ra nếu một ứng dụng đọc một giá trị nào đó từ cơ sở dữ liệu, sửa đổi nó, rồi ghi giá trị đã sửa trở lại (một chu trình đọc-sửa-ghi, tức read-modify-write cycle). Nếu hai transaction làm việc này đồng thời, một trong các sửa đổi có thể bị mất, bởi vì thao tác ghi thứ hai không bao gồm sửa đổi của thao tác ghi thứ nhất. (Đôi khi ta nói rằng thao tác ghi sau đè (clobber) lên thao tác ghi trước.) Mẫu hình này xảy ra trong nhiều tình huống khác nhau:

- Tăng một bộ đếm hoặc cập nhật số dư tài khoản (đòi hỏi đọc giá trị hiện tại, tính toán giá trị mới, và ghi giá trị đã cập nhật trở lại)
- Thực hiện một thay đổi cục bộ trên một giá trị phức tạp, ví dụ, thêm một phần tử vào một danh sách bên trong một tài liệu JSON (đòi hỏi phân tích cú pháp tài liệu, thực hiện thay đổi, và ghi tài liệu đã sửa trở lại)
- Hai người dùng chỉnh sửa cùng một trang wiki tại cùng một thời điểm, trong đó mỗi người dùng lưu các thay đổi của mình bằng cách gửi toàn bộ nội dung trang lên máy chủ, ghi đè lên bất cứ thứ gì hiện đang có trong cơ sở dữ liệu

Vì đây là một vấn đề rất phổ biến, nhiều giải pháp đã được phát triển.

#### Atomic write operations (Các thao tác ghi nguyên tử)

Nhiều cơ sở dữ liệu cung cấp các thao tác cập nhật nguyên tử (atomic update operation), giúp loại bỏ nhu cầu phải hiện thực các chu trình read-modify-write trong mã ứng dụng. Chúng thường là giải pháp tốt nhất nếu mã của bạn có thể được biểu diễn theo các thao tác đó. Ví dụ, câu lệnh sau đây là an toàn với tính đồng thời (concurrency-safe) trong hầu hết các cơ sở dữ liệu quan hệ:

```
UPDATE counters SET value = value + 1 WHERE key = 'foo';
```

Tương tự, các cơ sở dữ liệu tài liệu (document database) như MongoDB cung cấp các thao tác nguyên tử để thực hiện các sửa đổi cục bộ trên một phần của tài liệu JSON, và Redis cung cấp các thao tác nguyên tử để sửa đổi các cấu trúc dữ liệu như hàng đợi ưu tiên (priority queue). Không phải mọi thao tác ghi đều có thể dễ dàng được biểu diễn dưới dạng các thao tác nguyên tử — ví dụ, các cập nhật cho một trang wiki liên quan đến việc chỉnh sửa văn bản tùy ý[^viii] — nhưng trong những tình huống mà các thao tác nguyên tử có thể được sử dụng, chúng thường là lựa chọn tốt nhất.

Các thao tác nguyên tử thường được hiện thực bằng cách lấy một khóa độc quyền (exclusive lock) trên đối tượng khi nó được đọc, sao cho không có transaction nào khác có thể đọc nó cho đến khi cập nhật đã được áp dụng. Kỹ thuật này đôi khi được biết đến là cursor stability (sự ổn định con trỏ) [36, 37]. Một lựa chọn khác là đơn giản buộc tất cả các thao tác nguyên tử phải được thực thi trên một luồng (thread) duy nhất.

Thật không may, các framework ánh xạ đối tượng-quan hệ (object-relational mapping, ORM) khiến cho việc vô tình viết mã thực hiện các chu trình read-modify-write không an toàn trở nên dễ dàng, thay vì sử dụng các thao tác nguyên tử do cơ sở dữ liệu cung cấp [38]. Điều đó không phải là vấn đề nếu bạn biết mình đang làm gì, nhưng nó tiềm ẩn là một nguồn của các lỗi tinh vi mà khó tìm ra bằng cách kiểm thử (testing).

#### Explicit locking (Khóa tường minh)

Một lựa chọn khác để ngăn ngừa lost update, nếu các thao tác nguyên tử tích hợp sẵn của cơ sở dữ liệu không cung cấp chức năng cần thiết, là để ứng dụng khóa một cách tường minh (explicitly lock) các đối tượng sắp được cập nhật. Sau đó ứng dụng có thể thực hiện một chu trình read-modify-write, và nếu bất kỳ transaction nào khác cố gắng đọc đồng thời cùng đối tượng đó, nó bị buộc phải chờ cho đến khi chu trình read-modify-write thứ nhất hoàn tất.

Ví dụ, hãy xem xét một trò chơi nhiều người chơi (multiplayer game) trong đó nhiều người chơi có thể di chuyển cùng một quân cờ đồng thời. Trong trường hợp này, một thao tác nguyên tử có thể không đủ, bởi vì ứng dụng cũng cần đảm bảo rằng nước đi của một người chơi tuân theo luật chơi, điều này liên quan đến một số logic mà bạn không thể hiện thực một cách hợp lý dưới dạng một truy vấn cơ sở dữ liệu. Thay vào đó, bạn có thể dùng một khóa (lock) để ngăn hai người chơi di chuyển đồng thời cùng một quân cờ, như được minh họa trong Ví dụ 7-1.

_Ví dụ 7-1. Khóa các hàng (row) một cách tường minh để ngăn ngừa lost update_

```
BEGIN TRANSACTION;
SELECT * FROM figures
WHERE name = 'robot' AND game_id = 222
FOR UPDATE;
-- Kiểm tra xem nước đi có hợp lệ không, sau đó cập nhật vị trí
-- của quân cờ đã được trả về bởi câu lệnh SELECT trước đó.
UPDATE figures SET position = 'c4' WHERE id = 1234;
COMMIT;
```

Mệnh đề `FOR UPDATE` cho biết rằng cơ sở dữ liệu nên lấy một khóa trên tất cả các hàng được trả về bởi truy vấn này.

Cách này hiệu quả, nhưng để làm cho nó đúng, bạn cần suy nghĩ cẩn thận về logic ứng dụng của mình. Rất dễ quên thêm một khóa cần thiết ở đâu đó trong mã, và do đó tạo ra một điều kiện tương tranh (race condition).

#### Automatically detecting lost updates (Tự động phát hiện lost update)

Các thao tác nguyên tử và các khóa là những cách ngăn ngừa lost update bằng cách buộc các chu trình read-modify-write phải diễn ra tuần tự. Một giải pháp thay thế là cho phép chúng thực thi song song và, nếu trình quản lý transaction (transaction manager) phát hiện một lost update, hủy bỏ (abort) transaction đó và buộc nó thử lại chu trình read-modify-write của mình.

Một ưu điểm của cách tiếp cận này là các cơ sở dữ liệu có thể thực hiện việc kiểm tra này một cách hiệu quả kết hợp với snapshot isolation. Thực vậy, mức repeatable read của PostgreSQL, mức serializable của Oracle, và mức snapshot isolation của SQL Server tự động phát hiện khi một lost update đã xảy ra và hủy bỏ transaction gây ra lỗi. Tuy nhiên, mức repeatable read của MySQL/InnoDB không phát hiện lost update [23]. Một số tác giả [28, 30] lập luận rằng một cơ sở dữ liệu phải ngăn ngừa lost update thì mới đủ điều kiện được coi là cung cấp snapshot isolation, vì vậy theo định nghĩa này thì MySQL không cung cấp snapshot isolation.

Phát hiện lost update là một tính năng tuyệt vời, bởi vì nó không đòi hỏi mã ứng dụng phải sử dụng bất kỳ tính năng đặc biệt nào của cơ sở dữ liệu — bạn có thể quên dùng một khóa hoặc một thao tác nguyên tử và do đó tạo ra một lỗi, nhưng việc phát hiện lost update diễn ra tự động và do đó ít gây lỗi hơn.

#### Compare-and-set (So sánh-rồi-đặt)

Trong các cơ sở dữ liệu không cung cấp transaction, đôi khi bạn tìm thấy một thao tác compare-and-set (so sánh-rồi-đặt) nguyên tử (đã được đề cập trước đó trong "Single-object writes" ở trang 230). Mục đích của thao tác này là tránh lost update bằng cách chỉ cho phép một cập nhật xảy ra nếu giá trị không thay đổi kể từ lần cuối bạn đọc nó. Nếu giá trị hiện tại không khớp với những gì bạn đã đọc trước đó, cập nhật sẽ không có tác dụng, và chu trình read-modify-write phải được thử lại.

Ví dụ, để ngăn hai người dùng cập nhật đồng thời cùng một trang wiki, bạn có thể thử một cái gì đó như thế này, kỳ vọng rằng cập nhật chỉ xảy ra nếu nội dung của trang chưa thay đổi kể từ khi người dùng bắt đầu chỉnh sửa nó:

```
-- Cách này có thể an toàn hoặc không, tùy thuộc vào cách hiện thực của cơ sở dữ liệu
UPDATE wiki_pages SET content = 'new content'
WHERE id = 1234 AND content = 'old content';
```

Nếu nội dung đã thay đổi và không còn khớp với `'old content'` nữa, cập nhật này sẽ không có tác dụng, vì vậy bạn cần kiểm tra xem cập nhật có tác dụng hay không và thử lại nếu cần. Tuy nhiên, nếu cơ sở dữ liệu cho phép mệnh đề `WHERE` đọc từ một snapshot cũ, câu lệnh này có thể không ngăn được lost update, bởi vì điều kiện có thể đúng ngay cả khi một thao tác ghi đồng thời khác đang diễn ra. Hãy kiểm tra xem thao tác compare-and-set của cơ sở dữ liệu của bạn có an toàn hay không trước khi tin cậy vào nó.

#### Conflict resolution and replication (Giải quyết xung đột và nhân bản)

Trong các cơ sở dữ liệu được nhân bản (replicated database) (xem Chương 5), việc ngăn ngừa lost update mang thêm một chiều kích khác: vì chúng có các bản sao của dữ liệu trên nhiều node, và dữ liệu có khả năng bị sửa đổi đồng thời trên các node khác nhau, một số bước bổ sung cần được thực hiện để ngăn ngừa lost update.

Các khóa và các thao tác compare-and-set giả định rằng có một bản sao duy nhất, được cập nhật mới nhất, của dữ liệu. Tuy nhiên, các cơ sở dữ liệu có nhân bản đa-leader (multi-leader) hoặc không-leader (leaderless) thường cho phép nhiều thao tác ghi xảy ra đồng thời và nhân bản chúng một cách bất đồng bộ (asynchronously), vì vậy chúng không thể đảm bảo rằng có một bản sao duy nhất, được cập nhật mới nhất, của dữ liệu. Do đó, các kỹ thuật dựa trên khóa hoặc compare-and-set không áp dụng được trong ngữ cảnh này. (Chúng ta sẽ xem xét lại vấn đề này chi tiết hơn trong "Linearizability" ở trang 324.)

Thay vào đó, như đã thảo luận trong "Detecting Concurrent Writes" ở trang 184, một cách tiếp cận phổ biến trong các cơ sở dữ liệu được nhân bản như vậy là cho phép các thao tác ghi đồng thời tạo ra một số phiên bản (version) xung đột của một giá trị (còn được gọi là siblings, tức "các anh em"), và sử dụng mã ứng dụng hoặc các cấu trúc dữ liệu đặc biệt để giải quyết và hợp nhất (merge) các phiên bản này sau khi sự việc đã xảy ra.

Các thao tác nguyên tử có thể hoạt động tốt trong ngữ cảnh nhân bản, đặc biệt nếu chúng có tính giao hoán (commutative) (tức là, bạn có thể áp dụng chúng theo một thứ tự khác nhau trên các bản sao (replica) khác nhau, mà vẫn nhận được cùng một kết quả). Ví dụ, tăng một bộ đếm hoặc thêm một phần tử vào một tập hợp (set) là các thao tác giao hoán. Đó là ý tưởng đằng sau các kiểu dữ liệu (datatype) của Riak 2.0, vốn ngăn ngừa lost update giữa các bản sao. Khi một giá trị bị cập nhật đồng thời bởi các client khác nhau, Riak tự động hợp nhất các cập nhật lại với nhau theo cách sao cho không có cập nhật nào bị mất [39].

Mặt khác, phương pháp giải quyết xung đột last write wins (LWW, "lần ghi cuối thắng") dễ bị lost update, như đã thảo luận trong "Last write wins (discarding concurrent writes)" ở trang 186. Thật không may, LWW là mặc định trong nhiều cơ sở dữ liệu được nhân bản.

[^viii]: Có thể, dù khá phức tạp, biểu diễn việc chỉnh sửa một tài liệu văn bản dưới dạng một luồng (stream) các đột biến (mutation) nguyên tử. Xem "Automatic Conflict Resolution" ở trang 174 để có một số gợi ý.


### Write Skew and Phantoms (Lệch ghi và bóng ma)

Trong các phần trước, chúng ta đã thấy dirty write và lost update, hai loại race condition (tình trạng tranh chấp) có thể xảy ra khi các transaction khác nhau đồng thời cố gắng ghi vào cùng các object. Để tránh hỏng dữ liệu, những race condition đó cần được ngăn chặn—hoặc tự động bởi database, hoặc bằng các biện pháp bảo vệ thủ công như sử dụng lock hoặc các thao tác ghi nguyên tử (atomic write operation).

Tuy nhiên, đó vẫn chưa phải là điểm kết thúc của danh sách các race condition tiềm tàng có thể xảy ra giữa những thao tác ghi đồng thời. Trong phần này, chúng ta sẽ thấy một số ví dụ tinh vi hơn về xung đột (conflict).

Để bắt đầu, hãy hình dung ví dụ này: bạn đang viết một ứng dụng cho các bác sĩ để quản lý ca trực (on-call shift) của họ tại bệnh viện. Bệnh viện thường cố gắng để có vài bác sĩ trực vào bất kỳ thời điểm nào, nhưng nó nhất thiết phải có ít nhất một bác sĩ trực. Các bác sĩ có thể từ bỏ ca trực của mình (ví dụ, nếu chính họ bị ốm), với điều kiện là vẫn còn ít nhất một đồng nghiệp trực trong ca đó [40, 41].

Bây giờ hãy hình dung rằng Alice và Bob là hai bác sĩ trực cho một ca cụ thể. Cả hai đều cảm thấy không khỏe, nên họ đều quyết định xin nghỉ. Không may, họ tình cờ nhấn nút để ngừng trực (go off call) vào gần như cùng một thời điểm. Điều xảy ra tiếp theo được minh họa trong Hình 7-8.

_(Hình 7-8: Sơ đồ timeline cho thấy hai transaction của Alice và Bob. Mỗi transaction trước tiên đếm số bác sĩ đang trực — cả hai đều thấy kết quả là 2 từ snapshot — rồi cả hai cùng cập nhật bản ghi của chính mình để ngừng trực, dẫn đến không còn bác sĩ nào trực.)_

**Hình 7-8. Ví dụ về write skew gây ra lỗi ứng dụng.**

Trong mỗi transaction, ứng dụng của bạn trước tiên kiểm tra rằng hiện có từ hai bác sĩ trở lên đang trực; nếu đúng, nó giả định rằng việc một bác sĩ ngừng trực là an toàn. Vì database đang sử dụng snapshot isolation, cả hai lần kiểm tra đều trả về 2, nên cả hai transaction đều tiến tới giai đoạn tiếp theo. Alice cập nhật bản ghi của chính mình để rời khỏi ca trực, và Bob cũng cập nhật bản ghi của chính mình tương tự. Cả hai transaction đều commit, và bây giờ không còn bác sĩ nào trực. Yêu cầu của bạn về việc có ít nhất một bác sĩ trực đã bị vi phạm.

#### Characterizing write skew (Mô tả đặc điểm của write skew)

Sự bất thường (anomaly) này được gọi là write skew (lệch ghi) [28]. Nó không phải là dirty write cũng không phải lost update, bởi vì hai transaction đang cập nhật hai object khác nhau (bản ghi trực của Alice và của Bob, tương ứng). Việc một xung đột đã xảy ra ở đây thì kém hiển nhiên hơn, nhưng nó chắc chắn là một race condition: nếu hai transaction chạy lần lượt nối tiếp nhau, thì bác sĩ thứ hai đã bị ngăn không cho ngừng trực. Hành vi bất thường này chỉ có thể xảy ra bởi vì các transaction chạy đồng thời.

Bạn có thể nghĩ về write skew như là một dạng tổng quát hóa của vấn đề lost update. Write skew có thể xảy ra nếu hai transaction đọc cùng các object, rồi cập nhật một số trong các object đó (các transaction khác nhau có thể cập nhật những object khác nhau). Trong trường hợp đặc biệt nơi các transaction khác nhau cập nhật cùng một object, bạn sẽ nhận được sự bất thường dirty write hoặc lost update (tùy thuộc vào thời điểm).

Chúng ta đã thấy rằng có nhiều cách khác nhau để ngăn chặn lost update. Với write skew, các lựa chọn của chúng ta bị hạn chế hơn:

- Các thao tác nguyên tử trên một object đơn lẻ (atomic single-object operation) không giúp được gì, vì có nhiều object liên quan.
- Việc tự động phát hiện lost update mà bạn thấy trong một số cách triển khai snapshot isolation thì không may cũng không giúp được gì: write skew không được tự động phát hiện trong repeatable read của PostgreSQL, repeatable read của MySQL/InnoDB, serializable của Oracle, hay mức snapshot isolation của SQL Server [23]. Việc tự động ngăn chặn write skew đòi hỏi isolation thực sự ở mức serializable (xem "Serializability" ở trang 251).
- Một số database cho phép bạn cấu hình các constraint (ràng buộc), rồi chúng được database thực thi (ví dụ, tính duy nhất, ràng buộc khóa ngoại, hoặc giới hạn trên một giá trị cụ thể). Tuy nhiên, để chỉ định rằng phải có ít nhất một bác sĩ trực, bạn sẽ cần một constraint liên quan đến nhiều object. Hầu hết các database không có hỗ trợ sẵn cho các constraint như vậy, nhưng bạn có thể triển khai chúng bằng trigger hoặc materialized view, tùy thuộc vào database [42].
- Nếu bạn không thể sử dụng mức isolation serializable, thì lựa chọn tốt thứ hai trong trường hợp này có lẽ là khóa một cách tường minh (explicitly lock) các hàng (row) mà transaction phụ thuộc vào. Trong ví dụ về các bác sĩ, bạn có thể viết một cái gì đó như sau:

```sql
BEGIN TRANSACTION;
SELECT * FROM doctors
WHERE on_call = true
AND shift_id = 1234 FOR UPDATE;
UPDATE doctors
SET on_call = false
WHERE name = 'Alice'
AND shift_id = 1234;
COMMIT;
```

Như trước đây, `FOR UPDATE` báo cho database khóa tất cả các hàng được trả về bởi truy vấn này.

#### More examples of write skew (Thêm các ví dụ về write skew)

Write skew thoạt đầu có vẻ như là một vấn đề khó hiểu, bí ẩn, nhưng một khi bạn đã ý thức được về nó, bạn có thể nhận thấy nhiều tình huống hơn mà nó có thể xảy ra. Dưới đây là một số ví dụ nữa:

*Hệ thống đặt phòng họp (Meeting room booking system)*

Giả sử bạn muốn thực thi rằng không thể có hai lượt đặt (booking) cho cùng một phòng họp tại cùng một thời điểm [43]. Khi ai đó muốn thực hiện một lượt đặt, bạn trước tiên kiểm tra xem có lượt đặt nào xung đột hay không (tức là, các lượt đặt cho cùng phòng với khoảng thời gian chồng lấn), và nếu không tìm thấy lượt nào, bạn tạo cuộc họp (xem Ví dụ 7-2).[^ix]

*Ví dụ 7-2. Một hệ thống đặt phòng họp cố gắng tránh đặt trùng (double-booking) (không an toàn dưới snapshot isolation)*

```sql
BEGIN TRANSACTION;
-- Kiểm tra xem có lượt đặt hiện hữu nào chồng lấn với khoảng 12 giờ trưa - 1 giờ chiều không
SELECT COUNT(*) FROM bookings
WHERE room_id = 123 AND
end_time > '2015-01-01 12:00' AND start_time < '2015-01-01 13:00';
-- Nếu truy vấn trước đó trả về số không:
INSERT INTO bookings
(room_id, start_time, end_time, user_id)
VALUES (123, '2015-01-01 12:00', '2015-01-01 13:00', 666);
COMMIT;
```

Không may, snapshot isolation không ngăn được một người dùng khác đồng thời chèn (insert) vào một cuộc họp xung đột. Để đảm bảo bạn sẽ không gặp xung đột lịch (scheduling conflict), một lần nữa bạn cần đến isolation ở mức serializable.

*Trò chơi nhiều người chơi (Multiplayer game)*

Trong Ví dụ 7-1, chúng ta đã sử dụng một lock để ngăn chặn lost update (tức là, đảm bảo rằng hai người chơi không thể di chuyển cùng một quân cờ tại cùng một thời điểm). Tuy nhiên, lock đó không ngăn được người chơi di chuyển hai quân cờ khác nhau đến cùng một vị trí trên bàn cờ, hoặc có thể thực hiện một nước đi khác vi phạm các luật của trò chơi. Tùy thuộc vào loại luật mà bạn đang thực thi, bạn có thể có khả năng sử dụng một unique constraint (ràng buộc duy nhất), nhưng ngoài ra thì bạn dễ bị tổn thương trước write skew.

*Giành lấy một tên người dùng (Claiming a username)*

Trên một website nơi mỗi người dùng có một username (tên người dùng) duy nhất, hai người dùng có thể cố gắng tạo các tài khoản với cùng một username tại cùng một thời điểm. Bạn có thể sử dụng một transaction để kiểm tra xem một tên đã bị lấy hay chưa, và nếu chưa, tạo một tài khoản với tên đó. Tuy nhiên, giống như trong các ví dụ trước, điều đó không an toàn dưới snapshot isolation. May mắn thay, một unique constraint là một giải pháp đơn giản ở đây (transaction thứ hai cố gắng đăng ký username sẽ bị abort do vi phạm constraint).

*Ngăn chặn chi tiêu hai lần (Preventing double-spending)*

Một dịch vụ cho phép người dùng chi tiêu tiền hoặc điểm cần phải kiểm tra rằng người dùng không chi tiêu nhiều hơn số họ có. Bạn có thể triển khai điều này bằng cách chèn một mục chi tiêu tạm thời (tentative spending item) vào tài khoản của người dùng, liệt kê tất cả các mục trong tài khoản, và kiểm tra rằng tổng là dương [44]. Với write skew, có thể xảy ra trường hợp hai mục chi tiêu được chèn đồng thời mà cùng nhau khiến số dư trở thành âm, nhưng không transaction nào nhận thấy transaction kia.

#### Phantoms causing write skew (Phantom gây ra write skew)

Tất cả những ví dụ này đều theo một khuôn mẫu tương tự:

1. Một truy vấn `SELECT` kiểm tra xem một yêu cầu nào đó có được thỏa mãn hay không bằng cách tìm kiếm các hàng khớp với một điều kiện tìm kiếm nào đó (có ít nhất hai bác sĩ đang trực, không có lượt đặt hiện hữu nào cho phòng đó tại thời điểm đó, vị trí trên bàn cờ chưa có một quân cờ khác trên đó, username chưa bị lấy, vẫn còn tiền trong tài khoản).
2. Tùy thuộc vào kết quả của truy vấn đầu tiên, mã ứng dụng quyết định cách tiếp tục (có lẽ là tiến hành thao tác, hoặc có lẽ là báo lỗi cho người dùng và abort).
3. Nếu ứng dụng quyết định tiến hành, nó thực hiện một thao tác ghi (`INSERT`, `UPDATE`, hoặc `DELETE`) vào database và commit transaction.

Hiệu ứng của thao tác ghi này làm thay đổi điều kiện tiên quyết (precondition) của quyết định ở bước 2. Nói cách khác, nếu bạn lặp lại truy vấn `SELECT` từ bước 1 sau khi đã commit thao tác ghi, bạn sẽ nhận được một kết quả khác, bởi vì thao tác ghi đã thay đổi tập hợp các hàng khớp với điều kiện tìm kiếm (bây giờ có ít hơn một bác sĩ đang trực, phòng họp giờ đã được đặt cho thời điểm đó, vị trí trên bàn cờ giờ đã bị chiếm bởi quân cờ vừa được di chuyển, username giờ đã bị lấy, giờ có ít tiền hơn trong tài khoản).

Các bước có thể xảy ra theo một thứ tự khác. Ví dụ, bạn có thể trước tiên thực hiện thao tác ghi, rồi đến truy vấn `SELECT`, và cuối cùng quyết định abort hay commit dựa trên kết quả của truy vấn.

Trong trường hợp ví dụ về bác sĩ trực, hàng được sửa đổi ở bước 3 là một trong các hàng được trả về ở bước 1, nên chúng ta có thể làm cho transaction an toàn và tránh write skew bằng cách khóa các hàng ở bước 1 (`SELECT FOR UPDATE`). Tuy nhiên, bốn ví dụ còn lại thì khác: chúng kiểm tra sự vắng mặt của các hàng khớp với một điều kiện tìm kiếm nào đó, và thao tác ghi thì thêm vào một hàng khớp với cùng điều kiện đó. Nếu truy vấn ở bước 1 không trả về hàng nào, thì `SELECT FOR UPDATE` không thể gắn lock vào bất cứ thứ gì.

Hiệu ứng này, nơi một thao tác ghi trong một transaction làm thay đổi kết quả của một truy vấn tìm kiếm trong một transaction khác, được gọi là phantom (bóng ma) [3]. Snapshot isolation tránh được phantom trong các truy vấn chỉ-đọc (read-only query), nhưng trong các transaction đọc-ghi (read-write transaction) như những ví dụ chúng ta đã thảo luận, phantom có thể dẫn đến những trường hợp write skew đặc biệt khó nhằn.

#### Materializing conflicts (Vật chất hóa các xung đột)

Nếu vấn đề của phantom là không có object nào để chúng ta có thể gắn lock vào, thì có lẽ chúng ta có thể đưa một object lock vào database một cách nhân tạo chăng?

Ví dụ, trong trường hợp đặt phòng họp, bạn có thể hình dung việc tạo một bảng các khung thời gian (time slot) và phòng. Mỗi hàng trong bảng này tương ứng với một phòng cụ thể cho một khoảng thời gian cụ thể (chẳng hạn, 15 phút). Bạn tạo trước các hàng cho tất cả các tổ hợp khả dĩ của phòng và khoảng thời gian, ví dụ cho sáu tháng tới.

Bây giờ một transaction muốn tạo một lượt đặt có thể khóa (`SELECT FOR UPDATE`) các hàng trong bảng tương ứng với phòng và khoảng thời gian mong muốn. Sau khi đã giành được các lock, nó có thể kiểm tra các lượt đặt chồng lấn và chèn một lượt đặt mới như trước. Lưu ý rằng bảng bổ sung này không được dùng để lưu trữ thông tin về lượt đặt—nó thuần túy là một tập hợp các lock được dùng để ngăn các lượt đặt trên cùng một phòng và khoảng thời gian khỏi bị sửa đổi đồng thời.

Cách tiếp cận này được gọi là materializing conflicts (vật chất hóa các xung đột), bởi vì nó lấy một phantom và biến nó thành một xung đột lock trên một tập hợp cụ thể các hàng tồn tại trong database [11]. Không may, có thể rất khó và dễ mắc lỗi khi tìm ra cách vật chất hóa các xung đột, và việc để cho một cơ chế kiểm soát đồng thời (concurrency control mechanism) rò rỉ vào mô hình dữ liệu của ứng dụng thì xấu xí. Vì những lý do đó, materializing conflicts nên được xem là giải pháp cuối cùng nếu không có lựa chọn thay thế nào khả dĩ. Một mức isolation serializable thì đáng mong muốn hơn nhiều trong hầu hết các trường hợp.

[^ix]: Trong PostgreSQL, bạn có thể làm điều này một cách thanh lịch hơn bằng cách sử dụng range type (kiểu khoảng), nhưng chúng không được hỗ trợ rộng rãi trong các database khác.


## Serializability (Tính tuần tự hóa)

Trong chương này, chúng ta đã thấy nhiều ví dụ về các transaction dễ gặp phải race condition (tình trạng tranh chấp do chạy đồng thời). Một số race condition được ngăn chặn bởi các isolation level read committed và snapshot isolation, nhưng một số khác thì không. Chúng ta đã gặp một vài ví dụ đặc biệt hóc búa với write skew và phantom. Đây là một tình huống đáng buồn:

- Các isolation level rất khó hiểu, và được hiện thực không nhất quán giữa các cơ sở dữ liệu khác nhau (ví dụ, ý nghĩa của "repeatable read" khác nhau đáng kể).
- Nếu bạn nhìn vào mã ứng dụng của mình, rất khó để biết liệu nó có an toàn để chạy ở một isolation level cụ thể hay không—đặc biệt là trong một ứng dụng lớn, nơi bạn có thể không nhận thức được hết tất cả những điều có thể đang xảy ra đồng thời.
- Không có công cụ tốt nào giúp chúng ta phát hiện race condition. Về nguyên tắc, phân tích tĩnh (static analysis) có thể giúp ích [26], nhưng các kỹ thuật nghiên cứu vẫn chưa được đưa vào sử dụng thực tế. Việc kiểm thử (testing) cho các vấn đề đồng thời rất khó, vì chúng thường mang tính không xác định (nondeterministic)—các vấn đề chỉ xảy ra nếu bạn không may về mặt thời điểm (timing).

Đây không phải là một vấn đề mới—nó đã như vậy kể từ những năm 1970, khi các isolation level yếu (weak isolation level) lần đầu được giới thiệu [2]. Trong suốt thời gian đó, câu trả lời từ các nhà nghiên cứu rất đơn giản: hãy dùng serializable isolation (mức cô lập tuần tự hóa)!

Serializable isolation thường được xem là isolation level mạnh nhất. Nó đảm bảo rằng mặc dù các transaction có thể thực thi song song, kết quả cuối cùng vẫn giống như khi chúng được thực thi từng cái một, theo tuần tự (serially), không có bất kỳ tính đồng thời nào. Như vậy, cơ sở dữ liệu đảm bảo rằng nếu các transaction hoạt động đúng khi chạy riêng lẻ, chúng sẽ tiếp tục đúng khi chạy đồng thời—nói cách khác, cơ sở dữ liệu ngăn chặn tất cả các race condition có thể xảy ra.

Nhưng nếu serializable isolation tốt hơn nhiều so với mớ hỗn độn của các isolation level yếu, thì tại sao không phải ai cũng dùng nó? Để trả lời câu hỏi này, chúng ta cần xem xét các lựa chọn để hiện thực serializability, và chúng hoạt động ra sao. Hầu hết các cơ sở dữ liệu cung cấp serializability ngày nay đều sử dụng một trong ba kỹ thuật, mà chúng ta sẽ khám phá trong phần còn lại của chương này:

- Thực thi transaction theo đúng nghĩa đen theo thứ tự tuần tự (serial order) (xem "Actual Serial Execution" ở trang 252)
- Two-phase locking (khóa hai pha) (xem "Two-Phase Locking (2PL)" ở trang 257), kỹ thuật mà trong nhiều thập kỷ là lựa chọn khả thi duy nhất
- Các kỹ thuật optimistic concurrency control (điều khiển đồng thời lạc quan) như serializable snapshot isolation (xem "Serializable Snapshot Isolation (SSI)" ở trang 261)

Hiện tại, chúng ta sẽ thảo luận các kỹ thuật này chủ yếu trong bối cảnh các cơ sở dữ liệu một nút (single-node); ở Chương 9, chúng ta sẽ xem xét cách chúng có thể được tổng quát hóa cho các transaction liên quan đến nhiều nút trong một hệ thống phân tán.

### Actual Serial Execution (Thực thi tuần tự thực sự)

Cách đơn giản nhất để tránh các vấn đề đồng thời là loại bỏ hoàn toàn tính đồng thời: chỉ thực thi một transaction tại một thời điểm, theo thứ tự tuần tự, trên một luồng (thread) duy nhất. Bằng cách làm như vậy, chúng ta hoàn toàn né tránh được vấn đề phát hiện và ngăn chặn xung đột (conflict) giữa các transaction: tính cô lập (isolation) thu được, theo định nghĩa, là serializable.

Mặc dù điều này có vẻ là một ý tưởng hiển nhiên, các nhà thiết kế cơ sở dữ liệu chỉ mới gần đây—vào khoảng năm 2007—quyết định rằng một vòng lặp đơn luồng (single-threaded loop) để thực thi transaction là khả thi [45]. Nếu tính đồng thời đa luồng (multi-threaded concurrency) được xem là thiết yếu để đạt hiệu năng tốt trong 30 năm trước đó, thì điều gì đã thay đổi khiến cho việc thực thi đơn luồng trở nên khả thi?

Hai diễn biến đã gây ra sự suy nghĩ lại này:

- RAM trở nên đủ rẻ đến mức trong nhiều trường hợp sử dụng, giờ đây việc giữ toàn bộ tập dữ liệu đang hoạt động (active dataset) trong bộ nhớ là khả thi (xem "Keeping everything in memory" ở trang 88). Khi tất cả dữ liệu mà một transaction cần truy cập đều ở trong bộ nhớ, các transaction có thể thực thi nhanh hơn nhiều so với khi chúng phải chờ dữ liệu được nạp từ ổ đĩa.
- Các nhà thiết kế cơ sở dữ liệu nhận ra rằng các transaction OLTP thường ngắn và chỉ thực hiện một số lượng nhỏ các thao tác đọc và ghi (xem "Transaction Processing or Analytics?" ở trang 90). Ngược lại, các truy vấn phân tích chạy lâu (long-running analytic query) thường chỉ đọc (read-only), nên chúng có thể được chạy trên một snapshot nhất quán (consistent snapshot) (sử dụng snapshot isolation) bên ngoài vòng lặp thực thi tuần tự.

Cách tiếp cận thực thi transaction theo tuần tự được hiện thực trong VoltDB/H-Store, Redis, và Datomic [46, 47, 48]. Một hệ thống được thiết kế cho thực thi đơn luồng đôi khi có thể hoạt động tốt hơn một hệ thống hỗ trợ tính đồng thời, bởi vì nó có thể tránh được chi phí phối hợp (coordination overhead) của việc khóa (locking). Tuy nhiên, thông lượng (throughput) của nó bị giới hạn ở mức của một lõi CPU (CPU core) duy nhất. Để tận dụng tối đa luồng đơn đó, các transaction cần được cấu trúc khác đi so với dạng truyền thống của chúng.

#### Encapsulating transactions in stored procedures (Đóng gói transaction trong stored procedure)

Trong những ngày đầu của cơ sở dữ liệu, ý định là một database transaction có thể bao trùm toàn bộ một luồng hoạt động của người dùng. Ví dụ, đặt vé máy bay là một quá trình nhiều giai đoạn (tìm kiếm các tuyến bay, giá vé, và ghế còn trống; quyết định một hành trình; đặt ghế trên mỗi chuyến bay của hành trình; nhập thông tin hành khách; thực hiện thanh toán). Các nhà thiết kế cơ sở dữ liệu nghĩ rằng sẽ thật gọn gàng nếu toàn bộ quá trình đó là một transaction để nó có thể được commit một cách nguyên tử (atomically).

Thật không may, con người rất chậm trong việc đưa ra quyết định và phản hồi. Nếu một database transaction cần chờ đầu vào (input) từ một người dùng, cơ sở dữ liệu cần hỗ trợ một số lượng có khả năng rất lớn các transaction đồng thời, hầu hết trong số chúng ở trạng thái nhàn rỗi (idle). Hầu hết các cơ sở dữ liệu không thể làm điều đó một cách hiệu quả, và do đó hầu như tất cả các ứng dụng OLTP đều giữ cho các transaction ngắn bằng cách tránh việc chờ đợi tương tác (interactively waiting) với người dùng bên trong một transaction. Trên web, điều này có nghĩa là một transaction được commit trong cùng một HTTP request—một transaction không trải dài qua nhiều request. Một HTTP request mới bắt đầu một transaction mới.

Mặc dù con người đã được loại ra khỏi đường dẫn quan trọng (critical path), các transaction vẫn tiếp tục được thực thi theo kiểu client/server tương tác (interactive), từng câu lệnh một. Một ứng dụng thực hiện một truy vấn, đọc kết quả, có thể thực hiện một truy vấn khác tùy thuộc vào kết quả của truy vấn đầu tiên, và cứ thế tiếp tục. Các truy vấn và kết quả được gửi qua lại giữa mã ứng dụng (chạy trên một máy) và máy chủ cơ sở dữ liệu (trên một máy khác).

Trong kiểu transaction tương tác này, rất nhiều thời gian được dành cho việc giao tiếp qua mạng (network communication) giữa ứng dụng và cơ sở dữ liệu. Nếu bạn không cho phép tính đồng thời trong cơ sở dữ liệu và chỉ xử lý một transaction tại một thời điểm, thông lượng sẽ tồi tệ vì cơ sở dữ liệu sẽ dành phần lớn thời gian của nó để chờ ứng dụng đưa ra truy vấn tiếp theo cho transaction hiện tại. Trong loại cơ sở dữ liệu này, việc xử lý nhiều transaction đồng thời là cần thiết để đạt được hiệu năng hợp lý.

Vì lý do này, các hệ thống xử lý transaction tuần tự đơn luồng (single-threaded serial transaction processing) không cho phép các transaction tương tác nhiều câu lệnh (interactive multi-statement transaction). Thay vào đó, ứng dụng phải gửi toàn bộ mã transaction đến cơ sở dữ liệu từ trước, dưới dạng một stored procedure (thủ tục lưu trữ). Sự khác biệt giữa các cách tiếp cận này được minh họa trong Hình 7-9. Miễn là tất cả dữ liệu cần thiết cho một transaction đều ở trong bộ nhớ, stored procedure có thể thực thi rất nhanh, mà không cần chờ bất kỳ I/O mạng hay I/O đĩa nào.

_(Hình 7-9: So sánh giữa một transaction tương tác và một stored procedure—transaction tương tác gửi từng câu lệnh qua lại nhiều lần giữa ứng dụng và cơ sở dữ liệu, trong khi stored procedure gửi toàn bộ logic một lần để thực thi tại cơ sở dữ liệu.)_

**Hình 7-9. Sự khác biệt giữa một transaction tương tác và một stored procedure (sử dụng transaction ví dụ của Hình 7-8).**

#### Pros and cons of stored procedures (Ưu và nhược điểm của stored procedure)

Stored procedure đã tồn tại một thời gian trong các cơ sở dữ liệu quan hệ (relational database), và chúng đã là một phần của chuẩn SQL (SQL/PSM) kể từ năm 1999. Chúng đã có một tiếng tăm khá xấu, vì nhiều lý do:

- Mỗi nhà cung cấp cơ sở dữ liệu có ngôn ngữ riêng cho stored procedure (Oracle có PL/SQL, SQL Server có T-SQL, PostgreSQL có PL/pgSQL, v.v.). Những ngôn ngữ này đã không theo kịp các phát triển trong các ngôn ngữ lập trình đa năng (general-purpose programming language), nên chúng trông khá xấu xí và cổ lỗ theo quan điểm ngày nay, và chúng thiếu hệ sinh thái thư viện (ecosystem of libraries) mà bạn tìm thấy ở hầu hết các ngôn ngữ lập trình.
- Mã chạy trong một cơ sở dữ liệu khó quản lý: so với một máy chủ ứng dụng (application server), nó khó debug hơn, vụng về hơn để giữ trong quản lý phiên bản (version control) và triển khai (deploy), khó kiểm thử hơn, và khó tích hợp với một hệ thống thu thập số liệu (metrics collection system) để giám sát (monitoring).
- Một cơ sở dữ liệu thường nhạy cảm với hiệu năng (performance-sensitive) hơn nhiều so với một máy chủ ứng dụng, bởi vì một thực thể cơ sở dữ liệu (database instance) duy nhất thường được chia sẻ bởi nhiều máy chủ ứng dụng. Một stored procedure được viết tệ (ví dụ, sử dụng nhiều bộ nhớ hoặc thời gian CPU) trong một cơ sở dữ liệu có thể gây ra rắc rối lớn hơn nhiều so với mã được viết tệ tương đương trong một máy chủ ứng dụng.

Tuy nhiên, những vấn đề đó có thể được khắc phục. Các hiện thực hiện đại của stored procedure đã từ bỏ PL/SQL và thay vào đó sử dụng các ngôn ngữ lập trình đa năng hiện có: VoltDB dùng Java hoặc Groovy, Datomic dùng Java hoặc Clojure, và Redis dùng Lua.

Với stored procedure và dữ liệu trong bộ nhớ (in-memory data), việc thực thi tất cả các transaction trên một luồng duy nhất trở nên khả thi. Vì chúng không cần chờ I/O và chúng tránh được chi phí của các cơ chế điều khiển đồng thời (concurrency control mechanism) khác, chúng có thể đạt được thông lượng khá tốt trên một luồng duy nhất.

VoltDB cũng sử dụng stored procedure cho việc nhân bản (replication): thay vì sao chép các thao tác ghi của một transaction từ nút này sang nút khác, nó thực thi cùng một stored procedure trên mỗi bản sao (replica). Do đó, VoltDB yêu cầu rằng các stored procedure phải mang tính xác định (deterministic) (khi chạy trên các nút khác nhau, chúng phải tạo ra cùng một kết quả). Ví dụ, nếu một transaction cần sử dụng ngày và giờ hiện tại, nó phải làm điều đó thông qua các API xác định (deterministic API) đặc biệt.

#### Partitioning (Phân vùng)

Việc thực thi tất cả các transaction theo tuần tự khiến cho việc điều khiển đồng thời (concurrency control) trở nên đơn giản hơn nhiều, nhưng giới hạn thông lượng transaction của cơ sở dữ liệu ở tốc độ của một lõi CPU duy nhất trên một máy duy nhất. Các transaction chỉ đọc (read-only) có thể thực thi ở nơi khác, sử dụng snapshot isolation, nhưng đối với các ứng dụng có thông lượng ghi cao, bộ xử lý transaction đơn luồng có thể trở thành một nút thắt cổ chai (bottleneck) nghiêm trọng.

Để mở rộng quy mô (scale) ra nhiều lõi CPU, và nhiều nút, bạn có thể phân vùng (partition) dữ liệu của mình (xem Chương 6), điều này được hỗ trợ trong VoltDB. Nếu bạn có thể tìm ra một cách phân vùng tập dữ liệu của mình sao cho mỗi transaction chỉ cần đọc và ghi dữ liệu trong một phân vùng (partition) duy nhất, thì mỗi phân vùng có thể có luồng xử lý transaction riêng của nó chạy độc lập với các phân vùng khác. Trong trường hợp này, bạn có thể cấp cho mỗi lõi CPU một phân vùng riêng của nó, điều này cho phép thông lượng transaction của bạn mở rộng tuyến tính (scale linearly) với số lượng lõi CPU [47].

Tuy nhiên, đối với bất kỳ transaction nào cần truy cập nhiều phân vùng, cơ sở dữ liệu phải phối hợp (coordinate) transaction đó trên tất cả các phân vùng mà nó chạm tới. Stored procedure cần được thực hiện đồng bộ từng bước (lock-step) trên tất cả các phân vùng để đảm bảo serializability trên toàn hệ thống.

Vì các transaction xuyên phân vùng (cross-partition transaction) có chi phí phối hợp bổ sung, chúng chậm hơn rất nhiều so với các transaction trong một phân vùng (single-partition transaction). VoltDB báo cáo một thông lượng khoảng 1.000 thao tác ghi xuyên phân vùng mỗi giây, thấp hơn nhiều cấp độ (orders of magnitude) so với thông lượng trong một phân vùng của nó và không thể được tăng lên bằng cách thêm nhiều máy [49].

Liệu các transaction có thể nằm trong một phân vùng hay không phụ thuộc rất nhiều vào cấu trúc của dữ liệu mà ứng dụng sử dụng. Dữ liệu key-value đơn giản thường có thể được phân vùng rất dễ dàng, nhưng dữ liệu có nhiều chỉ mục thứ cấp (secondary index) có khả năng sẽ đòi hỏi rất nhiều sự phối hợp xuyên phân vùng (xem "Partitioning and Secondary Indexes" ở trang 206).

#### Summary of serial execution (Tóm tắt về thực thi tuần tự)

Thực thi transaction theo tuần tự đã trở thành một cách khả thi để đạt được serializable isolation trong một số ràng buộc nhất định:

- Mỗi transaction phải nhỏ và nhanh, bởi vì chỉ cần một transaction chậm cũng đủ làm đình trệ toàn bộ việc xử lý transaction.
- Nó bị giới hạn ở các trường hợp sử dụng mà tập dữ liệu đang hoạt động có thể vừa với bộ nhớ. Dữ liệu hiếm khi được truy cập có khả năng được chuyển ra ổ đĩa, nhưng nếu nó cần được truy cập trong một transaction đơn luồng, hệ thống sẽ trở nên rất chậm.[^x]
- Thông lượng ghi (write throughput) phải đủ thấp để được xử lý trên một lõi CPU duy nhất, nếu không thì các transaction cần được phân vùng mà không đòi hỏi sự phối hợp xuyên phân vùng.
- Các transaction xuyên phân vùng là khả thi, nhưng có một giới hạn cứng đối với mức độ mà chúng có thể được sử dụng.

[^x]: Nếu một transaction cần truy cập dữ liệu không có trong bộ nhớ, giải pháp tốt nhất có thể là abort transaction đó, nạp dữ liệu vào bộ nhớ một cách bất đồng bộ (asynchronously) trong khi tiếp tục xử lý các transaction khác, và sau đó khởi động lại (restart) transaction khi dữ liệu đã được nạp xong. Cách tiếp cận này được gọi là anti-caching, như đã được đề cập trước đó trong "Keeping everything in memory" ở trang 88.


### Two-Phase Locking (2PL)

Trong khoảng 30 năm, chỉ có một thuật toán được sử dụng rộng rãi để đạt serializability (khả năng tuần tự hóa) trong các cơ sở dữ liệu: two-phase locking (2PL — khóa hai pha).[^xi]

> **2PL không phải là 2PC**
>
> Lưu ý rằng mặc dù two-phase locking (2PL) nghe rất giống với two-phase commit (2PC — commit hai pha), chúng là hai thứ hoàn toàn khác nhau. Chúng ta sẽ thảo luận về 2PC ở Chương 9.

Chúng ta đã thấy trước đó rằng các khóa (lock) thường được dùng để ngăn dirty write (xem "No dirty writes" ở trang 235): nếu hai transaction đồng thời cố ghi vào cùng một object, khóa đảm bảo rằng bên ghi thứ hai phải đợi cho đến khi bên ghi thứ nhất hoàn tất transaction của nó (abort hoặc commit) trước khi nó có thể tiếp tục.

Two-phase locking tương tự như vậy, nhưng làm cho các yêu cầu về khóa mạnh hơn nhiều. Nhiều transaction được phép đồng thời đọc cùng một object miễn là không ai đang ghi vào nó. Nhưng ngay khi có ai đó muốn ghi (sửa đổi hoặc xóa) một object, thì cần phải có quyền truy cập độc quyền (exclusive access):

- Nếu transaction A đã đọc một object và transaction B muốn ghi vào object đó, B phải đợi cho đến khi A commit hoặc abort trước khi nó có thể tiếp tục. (Điều này đảm bảo rằng B không thể thay đổi object một cách bất ngờ sau lưng A.)
- Nếu transaction A đã ghi một object và transaction B muốn đọc object đó, B phải đợi cho đến khi A commit hoặc abort trước khi nó có thể tiếp tục. (Việc đọc một phiên bản cũ của object, như trong Hình 7-1, là không thể chấp nhận được dưới 2PL.)

Trong 2PL, các bên ghi (writer) không chỉ chặn các bên ghi khác; chúng còn chặn cả các bên đọc (reader) và ngược lại. Snapshot isolation có châm ngôn là *các bên đọc không bao giờ chặn các bên ghi, và các bên ghi không bao giờ chặn các bên đọc* (xem "Implementing snapshot isolation" ở trang 239), điều này nắm bắt được sự khác biệt then chốt giữa snapshot isolation và two-phase locking. Mặt khác, vì 2PL cung cấp serializability, nó bảo vệ chống lại tất cả các race condition (tình huống tranh chấp) đã thảo luận trước đó, bao gồm cả lost update (mất cập nhật) và write skew (lệch ghi).

#### Implementation of two-phase locking

2PL được sử dụng bởi mức cô lập serializable trong MySQL (InnoDB) và SQL Server, và mức cô lập repeatable read trong DB2 [23, 36].

Việc chặn các bên đọc và bên ghi được hiện thực bằng cách có một khóa trên mỗi object trong cơ sở dữ liệu. Khóa có thể ở chế độ chia sẻ (shared mode) hoặc chế độ độc quyền (exclusive mode). Khóa được sử dụng như sau:

- Nếu một transaction muốn đọc một object, trước tiên nó phải giành được khóa ở chế độ shared. Nhiều transaction được phép đồng thời giữ khóa ở chế độ shared, nhưng nếu một transaction khác đã có khóa exclusive trên object đó, thì các transaction này phải đợi.
- Nếu một transaction muốn ghi vào một object, trước tiên nó phải giành được khóa ở chế độ exclusive. Không transaction nào khác có thể giữ khóa cùng lúc (dù ở chế độ shared hay exclusive), vì vậy nếu đã có bất kỳ khóa nào trên object đó, transaction này phải đợi.
- Nếu một transaction trước tiên đọc rồi sau đó ghi một object, nó có thể nâng cấp (upgrade) khóa shared của mình lên thành khóa exclusive. Việc nâng cấp hoạt động giống như khi giành khóa exclusive trực tiếp.
- Sau khi một transaction đã giành được khóa, nó phải tiếp tục giữ khóa cho đến khi kết thúc transaction (commit hoặc abort). Đây là nơi xuất phát của cái tên "hai pha": pha thứ nhất (trong khi transaction đang thực thi) là khi các khóa được giành lấy, và pha thứ hai (vào lúc kết thúc transaction) là khi tất cả các khóa được giải phóng.

Vì có rất nhiều khóa đang được sử dụng, có thể dễ dàng xảy ra tình huống transaction A bị kẹt chờ transaction B giải phóng khóa của nó, và ngược lại. Tình huống này được gọi là deadlock (bế tắc). Cơ sở dữ liệu tự động phát hiện các deadlock giữa các transaction và abort một trong số chúng để các transaction còn lại có thể tiến triển. Transaction bị abort cần được ứng dụng thử lại (retry).

#### Performance of two-phase locking

Nhược điểm lớn của two-phase locking, và là lý do tại sao nó không được mọi người sử dụng kể từ những năm 1970, là hiệu năng: thông lượng (throughput) của transaction và thời gian phản hồi (response time) của các truy vấn tệ hơn đáng kể dưới two-phase locking so với dưới weak isolation (cô lập yếu).

Điều này một phần là do chi phí (overhead) của việc giành và giải phóng tất cả các khóa đó, nhưng quan trọng hơn là do tính đồng thời (concurrency) bị giảm. Theo thiết kế, nếu hai transaction đồng thời cố làm bất cứ điều gì mà bằng bất kỳ cách nào có thể dẫn đến một race condition, thì một transaction phải đợi transaction kia hoàn thành.

Các cơ sở dữ liệu quan hệ truyền thống không giới hạn thời lượng của một transaction, vì chúng được thiết kế cho các ứng dụng tương tác (interactive) vốn phải chờ đầu vào của con người. Do đó, khi một transaction phải đợi một transaction khác, không có giới hạn nào về việc nó có thể phải đợi bao lâu. Ngay cả khi bạn đảm bảo giữ cho tất cả các transaction của mình đều ngắn, một hàng đợi (queue) vẫn có thể hình thành nếu nhiều transaction muốn truy cập cùng một object, vì vậy một transaction có thể phải đợi nhiều transaction khác hoàn thành trước khi nó có thể làm bất cứ điều gì.

Vì lý do này, các cơ sở dữ liệu chạy 2PL có thể có độ trễ (latency) khá không ổn định, và chúng có thể rất chậm ở các phân vị cao (high percentiles) (xem "Describing Performance" ở trang 13) nếu có sự tranh chấp (contention) trong khối lượng công việc. Có thể chỉ cần một transaction chậm, hoặc một transaction truy cập nhiều dữ liệu và giành nhiều khóa, là đủ để khiến phần còn lại của hệ thống đình trệ hoàn toàn. Sự không ổn định này gây ra vấn đề khi cần hoạt động ổn định, bền bỉ (robust operation).

Mặc dù deadlock có thể xảy ra với mức cô lập read committed dựa trên khóa, chúng xảy ra thường xuyên hơn nhiều dưới mức cô lập serializable của 2PL (tùy thuộc vào các mẫu truy cập của transaction của bạn). Đây có thể là một vấn đề hiệu năng bổ sung: khi một transaction bị abort do deadlock và được thử lại, nó cần làm lại toàn bộ công việc của mình từ đầu. Nếu deadlock xảy ra thường xuyên, điều này có thể đồng nghĩa với lượng công sức bị lãng phí đáng kể.

#### Predicate locks

Trong phần mô tả về các khóa ở trên, chúng ta đã lướt qua một chi tiết tinh tế nhưng quan trọng. Trong "Phantoms causing write skew" ở trang 250, chúng ta đã thảo luận về vấn đề phantom (bóng ma) — tức là một transaction thay đổi kết quả của truy vấn tìm kiếm của một transaction khác. Một cơ sở dữ liệu với mức cô lập serializable phải ngăn chặn các phantom.

Trong ví dụ về đặt phòng họp, điều này có nghĩa là nếu một transaction đã tìm kiếm các đặt phòng hiện có cho một phòng trong một khung thời gian nhất định (xem Ví dụ 7-2), thì một transaction khác không được phép đồng thời chèn (insert) hoặc cập nhật (update) một đặt phòng khác cho cùng phòng và cùng khoảng thời gian đó. (Việc đồng thời chèn các đặt phòng cho những phòng khác, hoặc cho cùng phòng nhưng ở một thời điểm khác không ảnh hưởng đến đặt phòng được đề xuất, thì vẫn ổn.)

Chúng ta hiện thực điều này như thế nào? Về mặt khái niệm, chúng ta cần một predicate lock (khóa theo vị từ) [3]. Nó hoạt động tương tự như khóa shared/exclusive được mô tả trước đó, nhưng thay vì thuộc về một object cụ thể (ví dụ, một hàng trong một bảng), nó thuộc về tất cả các object khớp với một điều kiện tìm kiếm nào đó, chẳng hạn như:

```sql
SELECT * FROM bookings
WHERE room_id = 123 AND
end_time > '2018-01-01 12:00' AND
start_time < '2018-01-01 13:00';
```

Một predicate lock hạn chế quyền truy cập như sau:

- Nếu transaction A muốn đọc các object khớp với một điều kiện nào đó, như trong truy vấn SELECT đó, nó phải giành được một predicate lock ở chế độ shared trên các điều kiện của truy vấn. Nếu một transaction B khác hiện đang giữ khóa exclusive trên bất kỳ object nào khớp với các điều kiện đó, thì A phải đợi cho đến khi B giải phóng khóa của nó trước khi A được phép thực hiện truy vấn của mình.
- Nếu transaction A muốn chèn, cập nhật, hoặc xóa bất kỳ object nào, trước tiên nó phải kiểm tra xem liệu giá trị cũ hoặc giá trị mới có khớp với bất kỳ predicate lock hiện có nào không. Nếu có một predicate lock khớp đang được transaction B giữ, thì A phải đợi cho đến khi B đã commit hoặc abort trước khi nó có thể tiếp tục.

Ý tưởng then chốt ở đây là một predicate lock áp dụng ngay cả cho những object chưa tồn tại trong cơ sở dữ liệu, nhưng có thể được thêm vào trong tương lai (phantom). Nếu two-phase locking bao gồm cả predicate lock, thì cơ sở dữ liệu sẽ ngăn chặn mọi dạng write skew và các race condition khác, và do đó mức cô lập của nó trở thành serializable.

#### Index-range locks

Đáng tiếc là, predicate lock không hoạt động hiệu quả: nếu có nhiều khóa đang được các transaction đang hoạt động giữ, thì việc kiểm tra các khóa khớp trở nên tốn nhiều thời gian. Vì lý do đó, hầu hết các cơ sở dữ liệu dùng 2PL trên thực tế đều hiện thực index-range locking (khóa theo khoảng chỉ mục) (còn được gọi là next-key locking — khóa khóa-kế-tiếp), vốn là một dạng xấp xỉ đơn giản hóa của predicate locking [41, 50].

Việc đơn giản hóa một vị từ (predicate) bằng cách làm cho nó khớp với một tập object lớn hơn là an toàn. Ví dụ, nếu bạn có một predicate lock cho các đặt phòng của phòng 123 trong khoảng từ trưa đến 1 giờ chiều, bạn có thể xấp xỉ nó bằng cách khóa các đặt phòng cho phòng 123 ở bất kỳ thời điểm nào, hoặc bạn có thể xấp xỉ nó bằng cách khóa tất cả các phòng (không chỉ phòng 123) trong khoảng từ trưa đến 1 giờ chiều. Điều này an toàn, bởi vì bất kỳ thao tác ghi nào khớp với vị từ ban đầu thì chắc chắn cũng sẽ khớp với các dạng xấp xỉ này.

Trong cơ sở dữ liệu đặt phòng, bạn có lẽ sẽ có một chỉ mục (index) trên cột `room_id`, và/hoặc các chỉ mục trên `start_time` và `end_time` (nếu không thì truy vấn ở trên sẽ rất chậm trên một cơ sở dữ liệu lớn):

- Giả sử chỉ mục của bạn là trên `room_id`, và cơ sở dữ liệu sử dụng chỉ mục này để tìm các đặt phòng hiện có cho phòng 123. Bây giờ cơ sở dữ liệu có thể chỉ cần gắn một khóa shared vào mục chỉ mục (index entry) này, cho biết rằng một transaction đã tìm kiếm các đặt phòng của phòng 123.
- Hoặc, nếu cơ sở dữ liệu sử dụng một chỉ mục dựa trên thời gian để tìm các đặt phòng hiện có, nó có thể gắn một khóa shared vào một khoảng giá trị trong chỉ mục đó, cho biết rằng một transaction đã tìm kiếm các đặt phòng chồng lấn với khoảng thời gian từ trưa đến 1 giờ chiều ngày 1 tháng 1 năm 2018.

Dù bằng cách nào, một dạng xấp xỉ của điều kiện tìm kiếm cũng được gắn vào một trong các chỉ mục. Bây giờ, nếu một transaction khác muốn chèn, cập nhật, hoặc xóa một đặt phòng cho cùng phòng đó và/hoặc một khoảng thời gian chồng lấn, nó sẽ phải cập nhật cùng phần đó của chỉ mục. Trong quá trình làm như vậy, nó sẽ gặp phải khóa shared, và nó sẽ buộc phải đợi cho đến khi khóa được giải phóng.

Điều này cung cấp sự bảo vệ hiệu quả chống lại phantom và write skew. Index-range lock không chính xác bằng predicate lock (chúng có thể khóa một khoảng object lớn hơn mức thực sự cần thiết để duy trì serializability), nhưng vì chúng có chi phí (overhead) thấp hơn nhiều, nên chúng là một sự thỏa hiệp tốt.

Nếu không có chỉ mục nào phù hợp để gắn một khóa khoảng (range lock), cơ sở dữ liệu có thể quay về sử dụng (fall back) một khóa shared trên toàn bộ bảng. Điều này sẽ không tốt cho hiệu năng, vì nó sẽ ngăn tất cả các transaction khác ghi vào bảng, nhưng đó là một phương án dự phòng an toàn.

[^xi]: Đôi khi được gọi là strong strict two-phase locking (SS2PL — khóa hai pha nghiêm ngặt mạnh) để phân biệt nó với các biến thể khác của 2PL.


### Serializable Snapshot Isolation (SSI)

Chương này đã vẽ nên một bức tranh ảm đạm về kiểm soát đồng thời (concurrency control) trong cơ sở dữ liệu. Một mặt, ta có những cách hiện thực hóa serializability hoạt động không tốt (two-phase locking) hoặc mở rộng quy mô không tốt (serial execution). Mặt khác, ta có các mức cô lập (isolation level) yếu có hiệu năng tốt, nhưng lại dễ gặp phải nhiều race condition (điều kiện tranh chấp) khác nhau (lost update, write skew, phantom, v.v.). Liệu cô lập serializable và hiệu năng tốt về cơ bản có mâu thuẫn với nhau hay không?

Có lẽ là không: một thuật toán tên là serializable snapshot isolation (SSI — cô lập snapshot khả tuần tự) rất hứa hẹn. Nó cung cấp serializability đầy đủ, nhưng chỉ phải trả một cái giá nhỏ về hiệu năng so với snapshot isolation. SSI khá mới: nó được mô tả lần đầu vào năm 2008 [40] và là chủ đề luận án tiến sĩ của Michael Cahill [51].

Ngày nay SSI được dùng cả trong các cơ sở dữ liệu một nút (mức cô lập serializable trong PostgreSQL kể từ phiên bản 9.1 [41]) lẫn các cơ sở dữ liệu phân tán (FoundationDB dùng một thuật toán tương tự). Vì SSI còn rất non trẻ so với các cơ chế kiểm soát đồng thời khác, nó vẫn đang chứng minh hiệu năng của mình trong thực tế, nhưng nó có khả năng đủ nhanh để trở thành mặc định mới trong tương lai.

#### Pessimistic versus optimistic concurrency control

Two-phase locking là một cơ chế kiểm soát đồng thời gọi là pessimistic (bi quan): nó dựa trên nguyên tắc rằng nếu có bất cứ điều gì có thể xảy ra sai sót (được biểu thị bằng một khóa do một transaction khác đang giữ), thì tốt hơn là chờ cho đến khi tình huống an toàn trở lại rồi mới làm bất cứ điều gì. Nó giống như loại trừ tương hỗ (mutual exclusion), thứ được dùng để bảo vệ các cấu trúc dữ liệu trong lập trình đa luồng (multi-threaded).

Serial execution, theo một nghĩa nào đó, là bi quan đến cực độ: về cơ bản nó tương đương với việc mỗi transaction giữ một khóa độc quyền (exclusive lock) trên toàn bộ cơ sở dữ liệu (hoặc một phân vùng của cơ sở dữ liệu) trong suốt thời gian transaction diễn ra. Ta bù đắp cho sự bi quan này bằng cách làm cho mỗi transaction thực thi rất nhanh, để nó chỉ cần giữ "khóa" trong một thời gian ngắn.

Ngược lại, serializable snapshot isolation là một kỹ thuật kiểm soát đồng thời optimistic (lạc quan). Optimistic trong ngữ cảnh này có nghĩa là thay vì chặn (block) lại khi có điều gì đó tiềm ẩn nguy hiểm xảy ra, các transaction vẫn cứ tiếp tục, với hy vọng rằng mọi thứ rồi sẽ ổn. Khi một transaction muốn commit, cơ sở dữ liệu kiểm tra xem có điều gì xấu đã xảy ra hay không (tức là, liệu sự cô lập có bị vi phạm hay không); nếu có, transaction sẽ bị abort (hủy bỏ) và phải thử lại. Chỉ những transaction đã thực thi một cách khả tuần tự (serializably) mới được phép commit.

Kiểm soát đồng thời optimistic là một ý tưởng cũ [52], và những ưu nhược điểm của nó đã được tranh luận trong một thời gian dài [53]. Nó hoạt động kém nếu có sự tranh chấp (contention) cao (nhiều transaction cùng cố gắng truy cập các đối tượng giống nhau), vì điều này dẫn đến một tỷ lệ lớn các transaction cần phải abort. Nếu hệ thống vốn đã gần với thông lượng (throughput) tối đa của nó, thì tải transaction bổ sung từ các transaction được thử lại có thể khiến hiệu năng tệ hơn.

Tuy nhiên, nếu có đủ dung lượng dự phòng, và nếu sự tranh chấp giữa các transaction không quá cao, thì các kỹ thuật kiểm soát đồng thời optimistic có xu hướng hoạt động tốt hơn các kỹ thuật pessimistic. Sự tranh chấp có thể được giảm bớt bằng các phép toán nguyên tử có tính giao hoán (commutative atomic operation): ví dụ, nếu nhiều transaction cùng lúc muốn tăng một bộ đếm (counter), thì việc các phép tăng được áp dụng theo thứ tự nào không quan trọng (miễn là bộ đếm không được đọc trong cùng transaction đó), nên các phép tăng đồng thời đều có thể được áp dụng mà không gây xung đột.

Như tên gọi cho thấy, SSI dựa trên snapshot isolation — tức là, tất cả các phép đọc trong một transaction đều được thực hiện từ một snapshot nhất quán (consistent snapshot) của cơ sở dữ liệu (xem "Snapshot Isolation and Repeatable Read" ở trang 237). Đây là điểm khác biệt chính so với các kỹ thuật kiểm soát đồng thời optimistic trước đây. Trên nền tảng snapshot isolation, SSI thêm vào một thuật toán để phát hiện các xung đột tuần tự hóa (serialization conflict) giữa các phép ghi và xác định xem những transaction nào cần phải abort.

#### Decisions based on an outdated premise

Khi trước đây ta thảo luận về write skew trong snapshot isolation (xem "Write Skew and Phantoms" ở trang 246), ta đã quan sát thấy một khuôn mẫu lặp đi lặp lại: một transaction đọc một số dữ liệu từ cơ sở dữ liệu, xem xét kết quả của truy vấn, và quyết định thực hiện một hành động nào đó (ghi vào cơ sở dữ liệu) dựa trên kết quả mà nó đã thấy. Tuy nhiên, dưới snapshot isolation, kết quả từ truy vấn ban đầu có thể không còn được cập nhật (up-to-date) nữa vào thời điểm transaction commit, bởi vì dữ liệu có thể đã bị sửa đổi trong khoảng thời gian đó.

Nói cách khác, transaction đang thực hiện một hành động dựa trên một tiền đề (premise — một sự thật đúng vào thời điểm bắt đầu của transaction, ví dụ "Hiện tại có hai bác sĩ đang trực"). Sau đó, khi transaction muốn commit, dữ liệu ban đầu có thể đã thay đổi — tiền đề có thể không còn đúng nữa.

Khi ứng dụng đưa ra một truy vấn (ví dụ, "Hiện có bao nhiêu bác sĩ đang trực?"), cơ sở dữ liệu không biết logic ứng dụng sử dụng kết quả của truy vấn đó như thế nào. Để cho an toàn, cơ sở dữ liệu cần giả định rằng bất kỳ thay đổi nào trong kết quả truy vấn (tức là tiền đề) đều có nghĩa là các phép ghi trong transaction đó có thể không hợp lệ. Nói cách khác, có thể có một phụ thuộc nhân quả (causal dependency) giữa các truy vấn và các phép ghi trong transaction. Để cung cấp cô lập serializable, cơ sở dữ liệu phải phát hiện những tình huống trong đó một transaction có thể đã hành động dựa trên một tiền đề đã lỗi thời và abort transaction trong trường hợp đó.

Làm thế nào cơ sở dữ liệu biết được liệu một kết quả truy vấn có thể đã thay đổi hay chưa? Có hai trường hợp cần xem xét:

- Phát hiện các phép đọc một phiên bản đối tượng MVCC đã cũ (stale) (phép ghi chưa commit đã xảy ra trước phép đọc)
- Phát hiện các phép ghi ảnh hưởng đến các phép đọc trước đó (phép ghi xảy ra sau phép đọc)

#### Detecting stale MVCC reads

Hãy nhớ lại rằng snapshot isolation thường được hiện thực hóa bằng kiểm soát đồng thời đa phiên bản (multi-version concurrency control — MVCC; xem Hình 7-10). Khi một transaction đọc từ một snapshot nhất quán trong một cơ sở dữ liệu MVCC, nó bỏ qua các phép ghi được thực hiện bởi bất kỳ transaction nào khác mà chưa commit vào thời điểm snapshot được chụp. Trong Hình 7-10, transaction 43 thấy Alice có `on_call = true`, bởi vì transaction 42 (transaction đã sửa đổi trạng thái trực của Alice) chưa commit. Tuy nhiên, vào thời điểm transaction 43 muốn commit, transaction 42 đã commit rồi. Điều này có nghĩa là phép ghi vốn đã bị bỏ qua khi đọc từ snapshot nhất quán giờ đây đã có hiệu lực, và tiền đề của transaction 43 không còn đúng nữa.

_(Hình 7-10: Timeline cho thấy transaction 43 đọc giá trị `on_call` của Alice từ snapshot trong khi transaction 42 đang sửa đổi nó nhưng chưa commit; sau đó transaction 42 commit trước, làm cho giá trị mà transaction 43 đã đọc trở nên lỗi thời.)_

_Hình 7-10. Phát hiện khi một transaction đọc các giá trị lỗi thời từ một snapshot MVCC._

Để ngăn chặn dị thường (anomaly) này, cơ sở dữ liệu cần theo dõi khi nào một transaction bỏ qua các phép ghi của một transaction khác do các quy tắc về khả kiến (visibility) của MVCC. Khi transaction muốn commit, cơ sở dữ liệu kiểm tra xem liệu có phép ghi nào trong số các phép ghi đã bị bỏ qua giờ đã được commit hay không. Nếu có, transaction phải bị abort.

Tại sao phải chờ đến lúc commit? Tại sao không abort transaction 43 ngay lập tức khi phát hiện ra phép đọc lỗi thời (stale read)? Vâng, nếu transaction 43 là một transaction chỉ đọc (read-only), thì nó sẽ không cần phải bị abort, bởi vì không có rủi ro về write skew. Tại thời điểm transaction 43 thực hiện phép đọc của mình, cơ sở dữ liệu vẫn chưa biết liệu transaction đó sau này có thực hiện một phép ghi hay không. Hơn nữa, transaction 42 vẫn có thể abort hoặc vẫn có thể chưa commit vào thời điểm transaction 43 được commit, và do đó phép đọc rốt cuộc có thể hóa ra lại không hề lỗi thời. Bằng cách tránh các lần abort không cần thiết, SSI bảo toàn được khả năng hỗ trợ của snapshot isolation đối với các phép đọc chạy dài (long-running read) từ một snapshot nhất quán.

#### Detecting writes that affect prior reads

Trường hợp thứ hai cần xem xét là khi một transaction khác sửa đổi dữ liệu sau khi dữ liệu đó đã được đọc. Trường hợp này được minh họa trong Hình 7-11.

_(Hình 7-11: Timeline cho thấy transaction 42 và 43 cùng đọc các bác sĩ trực trong ca 1234; mỗi transaction sau đó ghi (cập nhật trạng thái trực) và "tripwire" thông báo cho transaction kia rằng phép đọc trước đó của nó đã lỗi thời; transaction 42 commit thành công còn transaction 43 phải abort.)_

_Hình 7-11. Trong serializable snapshot isolation, phát hiện khi một transaction sửa đổi các phép đọc của một transaction khác._

Trong ngữ cảnh của two-phase locking, ta đã thảo luận về index-range lock (khóa khoảng chỉ mục; xem "Index-range locks" ở trang 260), thứ cho phép cơ sở dữ liệu khóa quyền truy cập vào tất cả các hàng khớp với một truy vấn tìm kiếm nào đó, chẳng hạn `WHERE shift_id = 1234`. Ở đây ta có thể dùng một kỹ thuật tương tự, ngoại trừ việc các khóa của SSI không chặn (block) các transaction khác.

Trong Hình 7-11, cả transaction 42 và 43 đều tìm kiếm các bác sĩ đang trực trong ca 1234. Nếu có một chỉ mục trên `shift_id`, cơ sở dữ liệu có thể dùng mục chỉ mục (index entry) 1234 để ghi lại sự thật rằng transaction 42 và 43 đã đọc dữ liệu này. (Nếu không có chỉ mục, thông tin này có thể được theo dõi ở cấp độ bảng.) Thông tin này chỉ cần được giữ lại trong một khoảng thời gian: sau khi một transaction đã kết thúc (commit hoặc abort), và tất cả các transaction đồng thời đã kết thúc, cơ sở dữ liệu có thể quên đi dữ liệu mà nó đã đọc.

Khi một transaction ghi vào cơ sở dữ liệu, nó phải tra trong các chỉ mục để tìm bất kỳ transaction nào khác gần đây đã đọc dữ liệu bị ảnh hưởng. Quá trình này tương tự như việc thu nhận một khóa ghi (write lock) trên khoảng khóa bị ảnh hưởng, nhưng thay vì chặn lại cho đến khi các bên đọc đã commit, khóa này hoạt động như một sợi dây bẫy (tripwire): nó chỉ đơn giản là thông báo cho các transaction rằng dữ liệu mà chúng đã đọc có thể không còn được cập nhật nữa.

Trong Hình 7-11, transaction 43 thông báo cho transaction 42 rằng phép đọc trước đó của nó đã lỗi thời, và ngược lại. Transaction 42 là transaction commit trước, và nó thành công: mặc dù phép ghi của transaction 43 có ảnh hưởng đến 42, nhưng 43 chưa commit, nên phép ghi đó chưa có hiệu lực. Tuy nhiên, khi transaction 43 muốn commit, phép ghi xung đột từ 42 đã được commit rồi, nên 43 phải abort.

#### Performance of serializable snapshot isolation

Như mọi khi, nhiều chi tiết kỹ thuật ảnh hưởng đến việc một thuật toán hoạt động tốt đến đâu trong thực tế. Ví dụ, một sự đánh đổi là độ chi tiết (granularity) mà tại đó các phép đọc và ghi của các transaction được theo dõi. Nếu cơ sở dữ liệu theo dõi hoạt động của từng transaction một cách rất chi tiết, nó có thể chính xác về việc những transaction nào cần phải abort, nhưng phí tổn ghi sổ (bookkeeping overhead) có thể trở nên đáng kể. Việc theo dõi ít chi tiết hơn thì nhanh hơn, nhưng có thể dẫn đến việc nhiều transaction bị abort hơn mức thực sự cần thiết.

Trong một số trường hợp, việc một transaction đọc thông tin đã bị một transaction khác ghi đè là chấp nhận được: tùy thuộc vào những gì khác đã xảy ra, đôi khi có thể chứng minh được rằng kết quả của lần thực thi đó vẫn là khả tuần tự. PostgreSQL sử dụng lý thuyết này để giảm số lượng các lần abort không cần thiết [11, 41].

So với two-phase locking, ưu điểm lớn của serializable snapshot isolation là một transaction không cần phải chặn lại để chờ các khóa do một transaction khác đang giữ. Giống như dưới snapshot isolation, các bên ghi không chặn các bên đọc, và ngược lại. Nguyên tắc thiết kế này làm cho độ trễ truy vấn (query latency) trở nên dễ dự đoán hơn nhiều và ít biến động hơn. Đặc biệt, các truy vấn chỉ đọc có thể chạy trên một snapshot nhất quán mà không cần bất kỳ khóa nào, điều này rất hấp dẫn đối với các khối lượng công việc thiên về đọc (read-heavy workload).

So với serial execution, serializable snapshot isolation không bị giới hạn bởi thông lượng của một lõi CPU đơn lẻ: FoundationDB phân tán việc phát hiện các xung đột tuần tự hóa trên nhiều máy, cho phép nó mở rộng quy mô đến thông lượng rất cao. Mặc dù dữ liệu có thể được phân vùng trên nhiều máy, các transaction vẫn có thể đọc và ghi dữ liệu trong nhiều phân vùng trong khi vẫn đảm bảo cô lập serializable [54].

Tỷ lệ abort ảnh hưởng đáng kể đến hiệu năng tổng thể của SSI. Ví dụ, một transaction đọc và ghi dữ liệu trong một khoảng thời gian dài có khả năng gặp phải các xung đột và bị abort, nên SSI yêu cầu các transaction đọc-ghi (read-write) phải khá ngắn (các transaction chỉ đọc chạy dài thì có thể chấp nhận được). Tuy nhiên, SSI có lẽ ít nhạy cảm với các transaction chậm hơn so với two-phase locking hay serial execution.


## Summary (Tóm tắt)

Transaction (giao dịch) là một tầng trừu tượng (abstraction layer) cho phép ứng dụng giả vờ rằng một số vấn đề về concurrency (đồng thời) và một số loại lỗi phần cứng cũng như phần mềm không tồn tại. Một lớp lỗi rất lớn được rút gọn lại thành một thao tác transaction abort (hủy bỏ giao dịch) đơn giản, và ứng dụng chỉ cần thử lại.

Trong chương này chúng ta đã thấy nhiều ví dụ về các vấn đề mà transaction giúp ngăn ngừa. Không phải mọi ứng dụng đều dễ gặp tất cả các vấn đề đó: một ứng dụng có các mẫu truy cập (access pattern) rất đơn giản, chẳng hạn như chỉ đọc và ghi một bản ghi (record) duy nhất, thì có lẽ có thể xoay xở mà không cần transaction. Tuy nhiên, đối với các mẫu truy cập phức tạp hơn, transaction có thể giảm thiểu rất nhiều số lượng các trường hợp lỗi tiềm ẩn mà bạn cần phải nghĩ đến.

Nếu không có transaction, nhiều kịch bản lỗi khác nhau (tiến trình bị crash, gián đoạn mạng, mất điện, đầy đĩa, concurrency ngoài dự kiến, v.v.) đồng nghĩa với việc dữ liệu có thể trở nên không nhất quán theo nhiều cách khác nhau. Ví dụ, dữ liệu đã được phi chuẩn hóa (denormalized data) có thể dễ dàng bị mất đồng bộ với dữ liệu nguồn. Nếu không có transaction, việc suy luận về các tác động mà các truy cập tương tác phức tạp có thể gây ra cho cơ sở dữ liệu (database) trở nên rất khó khăn.

Trong chương này, chúng ta đã đi đặc biệt sâu vào chủ đề concurrency control (kiểm soát đồng thời). Chúng ta đã thảo luận về một số isolation level (mức cô lập) được sử dụng rộng rãi, đặc biệt là read committed, snapshot isolation (đôi khi được gọi là repeatable read), và serializable. Chúng ta đã đặc trưng hóa các isolation level đó thông qua việc thảo luận về nhiều ví dụ khác nhau của race condition (tình trạng tranh chấp):

Dirty reads (đọc dữ liệu bẩn)
: Một client đọc dữ liệu ghi của một client khác trước khi dữ liệu đó được commit (xác nhận). Isolation level read committed và các mức mạnh hơn sẽ ngăn ngừa dirty reads.

Dirty writes (ghi dữ liệu bẩn)
: Một client ghi đè lên dữ liệu mà một client khác đã ghi, nhưng chưa commit. Hầu hết tất cả các cách triển khai transaction đều ngăn ngừa dirty writes.

Read skew (lệch khi đọc — nonrepeatable reads, đọc không lặp lại được)
: Một client thấy các phần khác nhau của database tại những thời điểm khác nhau. Vấn đề này thường được ngăn ngừa nhất bằng snapshot isolation, vốn cho phép một transaction đọc từ một snapshot (ảnh chụp) nhất quán tại một thời điểm. Nó thường được triển khai bằng multi-version concurrency control (MVCC — kiểm soát đồng thời đa phiên bản).

Lost updates (mất cập nhật)
: Hai client đồng thời thực hiện một chu trình read-modify-write (đọc–sửa–ghi). Một client ghi đè lên dữ liệu ghi của client kia mà không tích hợp các thay đổi của nó, do đó dữ liệu bị mất. Một số cách triển khai snapshot isolation ngăn ngừa bất thường (anomaly) này một cách tự động, trong khi những cách khác lại yêu cầu một lock (khóa) thủ công (SELECT FOR UPDATE).

Write skew (lệch khi ghi)
: Một transaction đọc một thứ gì đó, đưa ra quyết định dựa trên giá trị mà nó thấy, và ghi quyết định đó vào database. Tuy nhiên, đến thời điểm thao tác ghi được thực hiện, tiền đề của quyết định đó không còn đúng nữa. Chỉ có serializable isolation mới ngăn ngừa được bất thường này.

Phantom reads (đọc bóng ma)
: Một transaction đọc các đối tượng khớp với một điều kiện tìm kiếm nào đó. Một client khác thực hiện một thao tác ghi gây ảnh hưởng đến kết quả của tìm kiếm đó. Snapshot isolation ngăn ngừa các phantom reads thông thường, nhưng phantom trong bối cảnh write skew thì cần được xử lý đặc biệt, chẳng hạn như dùng index-range lock (khóa dải chỉ mục).

Các isolation level yếu (weak isolation level) bảo vệ chống lại một số bất thường đó nhưng để lại cho bạn — lập trình viên ứng dụng — phải xử lý những bất thường khác một cách thủ công (ví dụ, bằng cách dùng locking tường minh). Chỉ có serializable isolation mới bảo vệ chống lại tất cả các vấn đề này. Chúng ta đã thảo luận về ba cách tiếp cận khác nhau để triển khai các transaction serializable:

Thực thi transaction theo đúng nghĩa đen theo một thứ tự tuần tự (serial order)
: Nếu bạn có thể làm cho mỗi transaction thực thi rất nhanh, và thông lượng (throughput) transaction đủ thấp để xử lý trên một CPU core duy nhất, thì đây là một lựa chọn đơn giản và hiệu quả.

Two-phase locking (2PL — khóa hai pha)
: Trong nhiều thập kỷ, đây là cách tiêu chuẩn để triển khai serializability (khả năng tuần tự hóa), nhưng nhiều ứng dụng tránh sử dụng nó vì các đặc tính hiệu năng của nó.

Serializable snapshot isolation (SSI — cô lập snapshot có thể tuần tự hóa)
: Một thuật toán khá mới, tránh được hầu hết các nhược điểm của các cách tiếp cận trước đó. Nó sử dụng một cách tiếp cận lạc quan (optimistic), cho phép các transaction tiến hành mà không bị chặn (blocking). Khi một transaction muốn commit, nó sẽ được kiểm tra, và nó sẽ bị abort nếu việc thực thi không có tính serializable.

Các ví dụ trong chương này đã sử dụng một mô hình dữ liệu quan hệ (relational data model). Tuy nhiên, như đã thảo luận trong phần “The need for multi-object transactions” (Nhu cầu về transaction đa đối tượng) ở trang 231, transaction là một tính năng cơ sở dữ liệu có giá trị, bất kể mô hình dữ liệu nào được sử dụng.

Trong chương này, chúng ta đã khám phá các ý tưởng và thuật toán chủ yếu trong bối cảnh một cơ sở dữ liệu chạy trên một máy đơn lẻ. Transaction trong các cơ sở dữ liệu phân tán (distributed database) mở ra một loạt thử thách khó khăn mới, mà chúng ta sẽ thảo luận trong hai chương tiếp theo.


