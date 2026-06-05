# Chapter 9 — Consistency and Consensus (Tính nhất quán và Đồng thuận)

> Bản dịch tiếng Việt sách **"Designing Data-Intensive Applications"** (Martin Kleppmann, O'Reilly 2017). Dịch **đầy đủ, không lược bỏ** (đã qua bước verify đối chiếu); giữ nguyên thuật ngữ chuyên ngành tiếng Anh, kèm giải thích _in nghiêng_ ở những chỗ khó. Phần References được lược bỏ. Dùng cho mục đích học cá nhân.

> _Thà sống mà sai còn hơn đúng mà chết?_
> _—Jay Kreps, A Few Notes on Kafka and Jepsen (2013)_

Rất nhiều thứ có thể trục trặc trong các hệ thống phân tán (distributed systems), như đã thảo luận ở Chương 8. Cách đơn giản nhất để xử lý những lỗi (fault) như vậy là chỉ cần để toàn bộ dịch vụ thất bại, và hiển thị cho người dùng một thông báo lỗi. Nếu giải pháp đó không thể chấp nhận được, chúng ta cần tìm cách để dung thứ lỗi (tolerating faults) — tức là giữ cho dịch vụ hoạt động đúng, ngay cả khi một thành phần nội bộ nào đó bị lỗi.

Trong chương này, chúng ta sẽ nói về một số ví dụ về các thuật toán và giao thức để xây dựng các hệ thống phân tán chịu lỗi (fault-tolerant). Chúng ta sẽ giả định rằng tất cả các vấn đề từ Chương 8 đều có thể xảy ra: các gói tin (packet) có thể bị mất, bị sắp xếp lại thứ tự, bị nhân bản, hoặc bị trì hoãn một cách tùy ý trong mạng; đồng hồ (clock) tốt lắm cũng chỉ là gần đúng; và các node có thể tạm dừng (pause) (ví dụ, do thu gom rác — garbage collection) hoặc gặp sự cố (crash) bất cứ lúc nào.

Cách tốt nhất để xây dựng các hệ thống chịu lỗi là tìm ra một số khái niệm trừu tượng (abstraction) đa dụng với những đảm bảo (guarantee) hữu ích, hiện thực chúng một lần, và sau đó để các ứng dụng dựa vào những đảm bảo đó. Đây cũng chính là cách tiếp cận mà chúng ta đã dùng với các giao dịch (transaction) ở Chương 7: bằng cách sử dụng một giao dịch, ứng dụng có thể giả vờ rằng không có sự cố nào (tính nguyên tử — atomicity), rằng không ai khác đang truy cập cơ sở dữ liệu một cách đồng thời (tính cô lập — isolation), và rằng các thiết bị lưu trữ là hoàn toàn đáng tin cậy (tính bền vững — durability). Mặc dù các sự cố, các điều kiện tranh đua (race condition), và các lỗi đĩa vẫn xảy ra, khái niệm trừu tượng giao dịch giấu đi những vấn đề đó để ứng dụng không cần phải lo lắng về chúng.

Bây giờ chúng ta sẽ tiếp tục theo hướng tương tự, và tìm kiếm những khái niệm trừu tượng có thể cho phép một ứng dụng bỏ qua một số vấn đề của các hệ thống phân tán. Ví dụ, một trong những khái niệm trừu tượng quan trọng nhất đối với các hệ thống phân tán là sự đồng thuận (consensus): tức là, làm cho tất cả các node nhất trí về một điều gì đó. Như chúng ta sẽ thấy trong chương này, việc đạt được consensus một cách đáng tin cậy bất chấp các lỗi mạng và các lỗi tiến trình (process failure) là một vấn đề khó một cách đáng ngạc nhiên.

Một khi bạn đã có một bản hiện thực của consensus, các ứng dụng có thể sử dụng nó cho nhiều mục đích khác nhau. Ví dụ, giả sử bạn có một cơ sở dữ liệu với sao chép một-leader (single-leader replication). Nếu leader chết và bạn cần chuyển đổi dự phòng (fail over) sang một node khác, các node cơ sở dữ liệu còn lại có thể dùng consensus để bầu chọn một leader mới. Như đã thảo luận trong “Handling Node Outages” ở trang 156, điều quan trọng là chỉ có duy nhất một leader, và rằng tất cả các node đều nhất trí ai là leader. Nếu hai node đều tin rằng chúng là leader, tình huống đó được gọi là split brain (não bị tách đôi), và nó thường dẫn đến mất dữ liệu. Các bản hiện thực đúng đắn của consensus giúp tránh những vấn đề như vậy.

Cuối chương này, trong “Distributed Transactions and Consensus” ở trang 352, chúng ta sẽ tìm hiểu các thuật toán để giải quyết consensus và các vấn đề liên quan. Nhưng trước hết, chúng ta cần khám phá phạm vi các đảm bảo và các khái niệm trừu tượng có thể được cung cấp trong một hệ thống phân tán.

Chúng ta cần hiểu phạm vi của những gì có thể và không thể làm được: trong một số tình huống, hệ thống có thể dung thứ lỗi và tiếp tục hoạt động; trong những tình huống khác, điều đó là không thể. Các giới hạn của những gì có thể và không thể đã được khám phá một cách sâu sắc, cả trong các chứng minh lý thuyết lẫn trong các bản hiện thực thực tiễn. Chúng ta sẽ có một cái nhìn tổng quan về những giới hạn nền tảng đó trong chương này.

Các nhà nghiên cứu trong lĩnh vực hệ thống phân tán đã nghiên cứu những chủ đề này trong nhiều thập kỷ, vì vậy có rất nhiều tài liệu — chúng ta sẽ chỉ có thể chạm tới bề mặt mà thôi. Trong cuốn sách này, chúng ta không có chỗ để đi vào chi tiết của các mô hình hình thức (formal model) và các chứng minh, vì vậy chúng ta sẽ bám vào những trực giác phi hình thức. Các tài liệu tham khảo trong văn liệu cung cấp rất nhiều chiều sâu bổ sung nếu bạn quan tâm.

## Consistency Guarantees (Các đảm bảo nhất quán)

Trong “Problems with Replication Lag” ở trang 161, chúng ta đã xem xét một số vấn đề về thời gian (timing) xảy ra trong một cơ sở dữ liệu được sao chép (replicated database). Nếu bạn nhìn vào hai node cơ sở dữ liệu tại cùng một thời điểm, bạn có khả năng sẽ thấy dữ liệu khác nhau trên hai node, bởi vì các yêu cầu ghi (write request) đến các node khác nhau tại những thời điểm khác nhau. Những sự không nhất quán (inconsistency) này xảy ra bất kể cơ sở dữ liệu sử dụng phương pháp sao chép nào (sao chép một-leader, đa-leader, hay không-leader — single-leader, multi-leader, hoặc leaderless replication).

Hầu hết các cơ sở dữ liệu được sao chép cung cấp ít nhất là tính nhất quán cuối cùng (eventual consistency), nghĩa là nếu bạn ngừng ghi vào cơ sở dữ liệu và chờ đợi trong một khoảng thời gian không xác định, thì cuối cùng tất cả các yêu cầu đọc (read request) sẽ trả về cùng một giá trị [1]. Nói cách khác, sự không nhất quán chỉ là tạm thời, và cuối cùng nó tự giải quyết (giả định rằng bất kỳ lỗi nào trong mạng cũng cuối cùng được sửa chữa). Một cái tên tốt hơn cho eventual consistency có lẽ là convergence (sự hội tụ), vì chúng ta kỳ vọng tất cả các bản sao (replica) cuối cùng sẽ hội tụ về cùng một giá trị [2].

Tuy nhiên, đây là một đảm bảo rất yếu — nó không nói gì về việc khi nào các bản sao sẽ hội tụ. Cho đến thời điểm hội tụ, các thao tác đọc có thể trả về bất cứ thứ gì hoặc không gì cả [1]. Ví dụ, nếu bạn ghi một giá trị rồi ngay lập tức đọc lại nó, không có gì đảm bảo rằng bạn sẽ thấy giá trị bạn vừa ghi, bởi vì thao tác đọc có thể được định tuyến đến một bản sao khác (xem “Reading Your Own Writes” ở trang 162).

Eventual consistency là điều khó khăn đối với các nhà phát triển ứng dụng vì nó quá khác biệt so với hành vi của các biến (variable) trong một chương trình đơn luồng (single-threaded) thông thường. Nếu bạn gán một giá trị cho một biến rồi đọc nó ngay sau đó, bạn không kỳ vọng đọc lại được giá trị cũ, hay là thao tác đọc bị thất bại. Một cơ sở dữ liệu nhìn bề ngoài giống như một biến mà bạn có thể đọc và ghi, nhưng trên thực tế nó có ngữ nghĩa (semantics) phức tạp hơn nhiều [3].

Khi làm việc với một cơ sở dữ liệu chỉ cung cấp các đảm bảo yếu, bạn cần phải luôn ý thức về những giới hạn của nó và không vô tình giả định quá nhiều. Các lỗi (bug) thường tinh vi và khó tìm ra bằng cách kiểm thử (testing), bởi vì ứng dụng có thể hoạt động tốt trong hầu hết thời gian. Các trường hợp biên (edge case) của eventual consistency chỉ trở nên rõ ràng khi có một lỗi trong hệ thống (ví dụ, một sự gián đoạn mạng) hoặc khi có mức độ đồng thời (concurrency) cao.

Trong chương này, chúng ta sẽ khám phá các mô hình nhất quán (consistency model) mạnh hơn mà các hệ thống dữ liệu có thể chọn cung cấp. Chúng không miễn phí: các hệ thống với những đảm bảo mạnh hơn có thể có hiệu năng tệ hơn hoặc kém chịu lỗi hơn so với các hệ thống với những đảm bảo yếu hơn. Tuy vậy, những đảm bảo mạnh hơn có thể hấp dẫn vì chúng dễ sử dụng đúng cách hơn. Một khi bạn đã thấy qua một vài mô hình nhất quán khác nhau, bạn sẽ ở vị thế tốt hơn để quyết định mô hình nào phù hợp nhất với nhu cầu của mình.

Có một số điểm tương đồng giữa các mô hình nhất quán phân tán và hệ thống phân cấp các mức cô lập giao dịch (transaction isolation level) mà chúng ta đã thảo luận trước đó [4, 5] (xem “Weak Isolation Levels” ở trang 233). Nhưng trong khi có một số chỗ chồng lấp, chúng phần lớn là những mối quan tâm độc lập: cô lập giao dịch chủ yếu là về việc tránh các điều kiện tranh đua do các giao dịch thực thi đồng thời, trong khi đó nhất quán phân tán chủ yếu là về việc điều phối trạng thái của các bản sao khi đối mặt với các độ trễ và lỗi.

Chương này bao quát một loạt chủ đề rộng, nhưng như chúng ta sẽ thấy, các lĩnh vực này trên thực tế được liên kết với nhau một cách sâu sắc:

- Chúng ta sẽ bắt đầu bằng việc xem xét một trong những mô hình nhất quán mạnh nhất đang được dùng phổ biến, linearizability, và xem xét những ưu và nhược điểm của nó.
- Sau đó chúng ta sẽ xem xét vấn đề sắp xếp thứ tự (ordering) các sự kiện trong một hệ thống phân tán (“Ordering Guarantees” ở trang 339), đặc biệt là xoay quanh quan hệ nhân quả (causality) và thứ tự toàn phần (total ordering).
- Trong phần thứ ba (“Distributed Transactions and Consensus” ở trang 352), chúng ta sẽ khám phá cách commit (cam kết) một giao dịch phân tán một cách nguyên tử (atomically), điều này cuối cùng sẽ dẫn chúng ta tới các giải pháp cho vấn đề consensus.

## Linearizability (Tính tuyến tính hóa)

Trong một cơ sở dữ liệu nhất quán cuối cùng (eventually consistent), nếu bạn hỏi hai bản sao khác nhau cùng một câu hỏi tại cùng một thời điểm, bạn có thể nhận được hai câu trả lời khác nhau. Điều đó gây bối rối. Chẳng phải sẽ đơn giản hơn rất nhiều nếu cơ sở dữ liệu có thể tạo ra ảo giác rằng chỉ có một bản sao duy nhất (tức là, chỉ có một bản duy nhất của dữ liệu) hay sao? Khi đó mọi client (máy khách) sẽ có cùng một góc nhìn về dữ liệu, và bạn sẽ không phải lo lắng về độ trễ sao chép (replication lag).

Đây chính là ý tưởng đằng sau linearizability [6] (còn được biết đến với tên gọi atomic consistency — nhất quán nguyên tử [7], strong consistency — nhất quán mạnh, immediate consistency — nhất quán tức thời, hoặc external consistency — nhất quán bên ngoài [8]). Định nghĩa chính xác của linearizability khá tinh tế, và chúng ta sẽ khám phá nó trong phần còn lại của mục này. Nhưng ý tưởng cơ bản là làm cho một hệ thống xuất hiện như thể chỉ có một bản duy nhất của dữ liệu, và tất cả các thao tác trên nó đều là nguyên tử (atomic). Với đảm bảo này, mặc dù trên thực tế có thể có nhiều bản sao, ứng dụng không cần phải lo lắng về chúng.

Trong một hệ thống tuyến tính hóa (linearizable), ngay khi một client hoàn thành thành công một thao tác ghi, tất cả các client đang đọc từ cơ sở dữ liệu phải có thể thấy giá trị vừa được ghi. Việc duy trì ảo giác về một bản duy nhất của dữ liệu nghĩa là đảm bảo rằng giá trị được đọc là giá trị gần đây nhất, mới nhất, và không đến từ một bộ nhớ đệm (cache) hay bản sao đã cũ (stale). Nói cách khác, linearizability là một đảm bảo về tính gần đây (recency guarantee). Để làm rõ ý tưởng này, hãy xem xét một ví dụ về một hệ thống không tuyến tính hóa (not linearizable).

_(Hình 9-1: Một sơ đồ timeline cho thấy hệ thống không tuyến tính hóa khiến các fan bóng đá bối rối — Alice thấy kết quả trận đấu trong khi Bob hỏi một bản sao đang bị trễ và vẫn thấy trận đấu đang diễn ra.)_

**Hình 9-1. Hệ thống này không tuyến tính hóa, khiến các fan bóng đá bối rối.**

Hình 9-1 cho thấy một ví dụ về một trang web thể thao không tuyến tính hóa (nonlinearizable) [9]. Alice và Bob đang ngồi trong cùng một căn phòng, cả hai đều kiểm tra điện thoại của mình để xem kết quả trận chung kết World Cup FIFA 2014. Ngay sau khi tỷ số chung cuộc được công bố, Alice làm mới (refresh) trang, thấy người chiến thắng được công bố, và phấn khích kể cho Bob nghe về điều đó. Bob hoài nghi nhấn nút tải lại (reload) trên điện thoại của chính mình, nhưng yêu cầu của anh ấy lại đến một bản sao cơ sở dữ liệu đang bị trễ, và vì vậy điện thoại của anh hiển thị rằng trận đấu vẫn đang diễn ra.

Nếu Alice và Bob nhấn tải lại tại cùng một thời điểm, thì sẽ ít gây ngạc nhiên hơn nếu họ nhận được hai kết quả truy vấn khác nhau, bởi vì họ sẽ không biết chính xác tại thời điểm nào các yêu cầu tương ứng của họ được máy chủ xử lý. Tuy nhiên, Bob biết rằng anh ấy đã nhấn nút tải lại (khởi tạo truy vấn của mình) sau khi nghe Alice thốt lên tỷ số chung cuộc, và do đó anh ấy kỳ vọng kết quả truy vấn của mình ít nhất phải mới ngang bằng với của Alice. Việc truy vấn của anh ấy trả về một kết quả đã cũ là một vi phạm của linearizability.


### Điều gì khiến một hệ thống có tính Linearizable?

Ý tưởng cơ bản đằng sau linearizability (tính tuyến tính hóa) rất đơn giản: làm cho hệ thống trông như thể chỉ có một bản sao duy nhất của dữ liệu. Tuy nhiên, để xác định chính xác điều đó nghĩa là gì thì lại đòi hỏi đôi chút cẩn trọng. Để hiểu rõ hơn về linearizability, hãy cùng xem thêm một vài ví dụ.

Figure 9-2 cho thấy ba client cùng lúc đọc và ghi vào cùng một key x trong một cơ sở dữ liệu linearizable. Trong tài liệu về hệ thống phân tán, x được gọi là một register (thanh ghi) — trong thực tế, nó có thể là một key trong một kho key-value, một hàng trong cơ sở dữ liệu quan hệ, hoặc một document trong cơ sở dữ liệu document, chẳng hạn.

_(Hình 9-2: Timeline thao tác của ba client A, B, C đọc/ghi cùng register x; một thao tác đọc trùng (concurrent) với một thao tác ghi có thể trả về giá trị cũ hoặc mới.)_

**Figure 9-2. Nếu một request đọc diễn ra đồng thời (concurrent) với một request ghi, nó có thể trả về giá trị cũ hoặc giá trị mới.**

Để cho đơn giản, Figure 9-2 chỉ thể hiện các request từ góc nhìn của client, chứ không thể hiện phần bên trong của cơ sở dữ liệu. Mỗi thanh ngang (bar) là một request được thực hiện bởi một client, trong đó điểm bắt đầu của thanh là thời điểm request được gửi đi, và điểm kết thúc của thanh là thời điểm phản hồi được client nhận về. Do độ trễ mạng biến thiên (variable network delays), client không biết chính xác khi nào cơ sở dữ liệu xử lý request của nó — nó chỉ biết rằng việc đó hẳn đã xảy ra vào một thời điểm nào đó nằm giữa lúc client gửi request và lúc nhận được phản hồi.[^1]

Trong ví dụ này, register có hai loại thao tác:

- `read(x) ⇒ v` nghĩa là client yêu cầu đọc giá trị của register x, và cơ sở dữ liệu trả về giá trị v.
- `write(x, v) ⇒ r` nghĩa là client yêu cầu đặt register x thành giá trị v, và cơ sở dữ liệu trả về phản hồi r (có thể là ok hoặc error).

Trong Figure 9-2, ban đầu giá trị của x là 0, và client C thực hiện một request ghi để đặt nó thành 1. Trong khi việc này đang diễn ra, các client A và B liên tục thăm dò (polling) cơ sở dữ liệu để đọc giá trị mới nhất. Những phản hồi nào là khả dĩ mà A và B có thể nhận được cho các request đọc của họ?

- Thao tác đọc đầu tiên của client A hoàn tất trước khi thao tác ghi bắt đầu, nên nó chắc chắn phải trả về giá trị cũ là 0.
- Thao tác đọc cuối cùng của client A bắt đầu sau khi thao tác ghi đã hoàn tất, nên nó chắc chắn phải trả về giá trị mới là 1 nếu cơ sở dữ liệu là linearizable: ta biết rằng thao tác ghi hẳn đã được xử lý vào một thời điểm nào đó nằm giữa lúc bắt đầu và lúc kết thúc của thao tác ghi, và thao tác đọc hẳn đã được xử lý vào một thời điểm nào đó nằm giữa lúc bắt đầu và lúc kết thúc của thao tác đọc. Nếu thao tác đọc bắt đầu sau khi thao tác ghi kết thúc, thì thao tác đọc hẳn đã được xử lý sau thao tác ghi, và do đó nó phải thấy giá trị mới đã được ghi.
- Bất kỳ thao tác đọc nào trùng lặp về thời gian với thao tác ghi đều có thể trả về 0 hoặc 1, bởi vì ta không biết liệu thao tác ghi đã có hiệu lực hay chưa tại thời điểm thao tác đọc được xử lý. Những thao tác này diễn ra đồng thời (concurrent) với thao tác ghi.

Tuy nhiên, như vậy vẫn chưa đủ để mô tả đầy đủ linearizability: nếu các thao tác đọc diễn ra đồng thời với một thao tác ghi có thể trả về hoặc giá trị cũ hoặc giá trị mới, thì những người đọc (reader) có thể thấy một giá trị nhảy qua nhảy lại giữa giá trị cũ và giá trị mới nhiều lần trong khi một thao tác ghi đang diễn ra. Đó không phải là điều ta mong đợi ở một hệ thống mô phỏng "một bản sao duy nhất của dữ liệu."[^2]

Để làm cho hệ thống trở nên linearizable, ta cần thêm một ràng buộc khác, được minh họa trong Figure 9-3.

_(Hình 9-3: Timeline với mũi tên thể hiện quan hệ thời gian — sau khi A đọc được giá trị mới 1, thao tác đọc tiếp theo của B (bắt đầu sau đó) cũng phải trả về 1, dù thao tác ghi của C vẫn đang diễn ra.)_

**Figure 9-3. Sau khi bất kỳ một thao tác đọc nào đã trả về giá trị mới, tất cả các thao tác đọc tiếp theo (trên cùng client đó hoặc trên các client khác) cũng phải trả về giá trị mới.**

Trong một hệ thống linearizable, ta hình dung rằng phải có một thời điểm nào đó (nằm giữa lúc bắt đầu và lúc kết thúc của thao tác ghi) tại đó giá trị của x nhảy một cách nguyên tử (atomically) từ 0 sang 1. Vì vậy, nếu thao tác đọc của một client trả về giá trị mới là 1, thì tất cả các thao tác đọc sau đó cũng phải trả về giá trị mới, ngay cả khi thao tác ghi còn chưa hoàn tất.

Sự phụ thuộc về thời gian (timing dependency) này được minh họa bằng một mũi tên trong Figure 9-3. Client A là client đầu tiên đọc được giá trị mới, 1. Ngay sau khi thao tác đọc của A trả về, B bắt đầu một thao tác đọc mới. Vì thao tác đọc của B diễn ra nghiêm ngặt sau (strictly after) thao tác đọc của A, nó cũng phải trả về 1, mặc dù thao tác ghi của C vẫn đang diễn ra. (Đây là cùng một tình huống như với Alice và Bob trong Figure 9-1: sau khi Alice đã đọc được giá trị mới, Bob cũng kỳ vọng đọc được giá trị mới.)

Ta có thể tinh chỉnh thêm sơ đồ thời gian (timing diagram) này để hình dung mỗi thao tác có hiệu lực một cách nguyên tử (atomically) tại một thời điểm nào đó. Một ví dụ phức tạp hơn được thể hiện trong Figure 9-4 [10].

Trong Figure 9-4, ta thêm một loại thao tác thứ ba bên cạnh đọc (read) và ghi (write):

- `cas(x, vold, vnew) ⇒ r` nghĩa là client yêu cầu một thao tác compare-and-set (so-sánh-và-đặt) nguyên tử (xem "Compare-and-set" ở trang 245). Nếu giá trị hiện tại của register x bằng vold, thì nó nên được đặt một cách nguyên tử thành vnew. Nếu x ≠ vold thì thao tác nên để register không thay đổi và trả về một error. r là phản hồi của cơ sở dữ liệu (ok hoặc error).

Mỗi thao tác trong Figure 9-4 được đánh dấu bằng một đường thẳng đứng (bên trong thanh của mỗi thao tác) tại thời điểm mà ta cho rằng thao tác đó đã được thực thi. Các dấu đó được nối lại với nhau theo một thứ tự tuần tự (sequential order), và kết quả phải là một chuỗi (sequence) đọc và ghi hợp lệ đối với một register (mỗi thao tác đọc phải trả về giá trị được đặt bởi thao tác ghi gần nhất). Yêu cầu của linearizability là các đường nối các dấu thao tác luôn luôn tiến về phía trước theo thời gian (từ trái sang phải), không bao giờ lùi lại. Yêu cầu này đảm bảo cam kết về tính mới nhất (recency guarantee) mà ta đã thảo luận trước đó: một khi một giá trị mới đã được ghi hoặc đọc, tất cả các thao tác đọc sau đó đều thấy giá trị đã được ghi, cho đến khi nó lại bị ghi đè một lần nữa.

_(Hình 9-4: Sơ đồ thời gian phức tạp với bốn client A, B, C, D thực hiện các thao tác read, write và cas; mỗi thao tác được đánh dấu bằng vạch dọc tại thời điểm có hiệu lực, các vạch được nối lại tạo thành thứ tự tuần tự hợp lệ; thao tác đọc cuối cùng của B (thanh được tô bóng) không linearizable.)_

**Figure 9-4. Hình dung các thời điểm tại đó các thao tác đọc và ghi dường như đã có hiệu lực. Thao tác đọc cuối cùng của B không phải là linearizable.**

Có một vài chi tiết thú vị cần chỉ ra trong Figure 9-4:

- Đầu tiên client B gửi một request để đọc x, rồi client D gửi một request để đặt x thành 0, rồi client A gửi một request để đặt x thành 1. Tuy nhiên, giá trị trả về cho thao tác đọc của B lại là 1 (giá trị được ghi bởi A). Điều này là ổn: nó có nghĩa là cơ sở dữ liệu trước tiên đã xử lý thao tác ghi của D, rồi thao tác ghi của A, và cuối cùng là thao tác đọc của B. Mặc dù đây không phải là thứ tự mà các request được gửi đi, nhưng đó là một thứ tự chấp nhận được, bởi vì ba request này diễn ra đồng thời (concurrent). Có lẽ request đọc của B đã bị trễ đôi chút trong mạng, nên nó chỉ đến được cơ sở dữ liệu sau hai thao tác ghi kia.
- Thao tác đọc của client B đã trả về 1 trước khi client A nhận được phản hồi từ cơ sở dữ liệu báo rằng việc ghi giá trị 1 đã thành công. Điều này cũng ổn: nó không có nghĩa là giá trị đã được đọc trước khi được ghi, mà chỉ có nghĩa là phản hồi ok từ cơ sở dữ liệu gửi tới client A đã bị trễ đôi chút trong mạng.
- Mô hình này không giả định bất kỳ sự cô lập giao dịch (transaction isolation) nào: một client khác có thể thay đổi một giá trị vào bất kỳ lúc nào. Ví dụ, C trước tiên đọc được 1 và sau đó đọc được 2, bởi vì giá trị đã bị B thay đổi giữa hai lần đọc. Một thao tác compare-and-set (cas) nguyên tử có thể được dùng để kiểm tra rằng giá trị chưa bị một client khác thay đổi đồng thời (concurrently): các request cas của B và C thành công, nhưng request cas của D thất bại (vào lúc cơ sở dữ liệu xử lý nó, giá trị của x không còn là 0 nữa).
- Thao tác đọc cuối cùng của client B (trong thanh được tô bóng) không phải là linearizable. Thao tác này diễn ra đồng thời với thao tác ghi cas của C, vốn cập nhật x từ 2 lên 4. Trong trường hợp không có các request nào khác, sẽ là ổn nếu thao tác đọc của B trả về 2. Tuy nhiên, client A đã đọc được giá trị mới là 4 trước khi thao tác đọc của B bắt đầu, nên B không được phép đọc một giá trị cũ hơn so với A. Một lần nữa, đây là cùng một tình huống như với Alice và Bob trong Figure 9-1.

Đó là trực giác đằng sau linearizability; định nghĩa hình thức (formal definition) [6] mô tả nó chính xác hơn. Có thể (mặc dù tốn kém về mặt tính toán) kiểm tra xem hành vi của một hệ thống có phải là linearizable hay không bằng cách ghi lại thời điểm (timings) của tất cả các request và phản hồi, rồi kiểm tra xem chúng có thể được sắp xếp thành một thứ tự tuần tự hợp lệ (valid sequential order) hay không [11].

[^1]: Một chi tiết tinh tế của sơ đồ này là nó giả định sự tồn tại của một đồng hồ toàn cục (global clock), được biểu diễn bởi trục nằm ngang. Mặc dù các hệ thống thực tế thường không có đồng hồ chính xác (xem "Unreliable Clocks" ở trang 287), giả định này vẫn ổn: cho mục đích phân tích một thuật toán phân tán, ta có thể giả vờ rằng tồn tại một đồng hồ toàn cục chính xác, miễn là thuật toán không có quyền truy cập vào nó [47]. Thay vào đó, thuật toán chỉ có thể thấy một xấp xỉ bị bóp méo (mangled approximation) của thời gian thực, như được tạo ra bởi một bộ dao động thạch anh (quartz oscillator) và NTP.

[^2]: Một register mà trong đó các thao tác đọc có thể trả về hoặc giá trị cũ hoặc giá trị mới nếu chúng diễn ra đồng thời với một thao tác ghi được gọi là một regular register (thanh ghi thông thường) [7, 25].


> **Linearizability so với Serializability (Linearizability đối lập với Serializability)**
>
> Linearizability rất dễ bị nhầm lẫn với serializability (khả năng tuần tự hóa — xem "Serializability" ở trang 251), vì cả hai từ này dường như đều mang nghĩa gì đó kiểu "có thể được sắp xếp theo một thứ tự tuần tự." Tuy nhiên, chúng là hai sự đảm bảo (guarantee) khá khác nhau, và việc phân biệt giữa chúng là rất quan trọng:
>
> **Serializability**
>
> Serializability là một thuộc tính cô lập (isolation property) của các transaction (giao dịch), trong đó mỗi transaction có thể đọc và ghi nhiều object (đối tượng — các hàng, tài liệu, bản ghi) — xem "Single-Object and Multi-Object Operations" (Các thao tác trên một object và trên nhiều object) ở trang 228. Nó đảm bảo rằng các transaction hành xử giống như thể chúng đã được thực thi theo một thứ tự tuần tự (serial order) nào đó (mỗi transaction chạy đến khi hoàn tất trước khi transaction kế tiếp bắt đầu). Việc thứ tự tuần tự đó khác với thứ tự mà các transaction thực sự được chạy là hoàn toàn chấp nhận được [12].
>
> **Linearizability**
>
> Linearizability là một sự đảm bảo về tính cập nhật mới nhất (recency guarantee) đối với các thao tác đọc và ghi của một register (thanh ghi — một object riêng lẻ). Nó không gom các thao tác lại với nhau thành các transaction, nên nó không ngăn chặn được các vấn đề như write skew (lệch ghi — xem "Write Skew and Phantoms" (Write skew và phantom) ở trang 246), trừ khi bạn áp dụng thêm các biện pháp như materializing conflicts (vật chất hóa các xung đột — xem "Materializing conflicts" ở trang 251).
>
> Một cơ sở dữ liệu (database) có thể cung cấp đồng thời cả serializability và linearizability, và sự kết hợp này được gọi là strict serializability (khả năng tuần tự hóa nghiêm ngặt) hay strong one-copy serializability (khả năng tuần tự hóa một bản sao mạnh — strong-1SR) [4, 13]. Các cách triển khai serializability dựa trên two-phase locking (khóa hai pha — xem "Two-Phase Locking (2PL)" ở trang 257) hoặc dựa trên actual serial execution (thực thi tuần tự thực sự — xem "Actual Serial Execution" ở trang 252) thường có tính linearizable.
>
> Tuy nhiên, serializable snapshot isolation (cô lập ảnh chụp có khả năng tuần tự hóa — xem "Serializable Snapshot Isolation (SSI)" ở trang 261) thì không có tính linearizable: theo thiết kế, nó thực hiện các thao tác đọc từ một ảnh chụp nhất quán (consistent snapshot), nhằm tránh tranh chấp khóa (lock contention) giữa bên đọc và bên ghi. Toàn bộ ý nghĩa của một consistent snapshot chính là nó không bao gồm những thao tác ghi mới hơn so với ảnh chụp đó, và do vậy các thao tác đọc từ ảnh chụp này không có tính linearizable.

### Dựa vào Linearizability (Relying on Linearizability)

Linearizability hữu ích trong những hoàn cảnh nào? Việc xem tỉ số cuối cùng của một trận đấu thể thao có lẽ là một ví dụ không quan trọng lắm: một kết quả bị lỗi thời vài giây thì khó có khả năng gây ra tác hại thực sự nào trong tình huống này. Tuy nhiên, có một vài lĩnh vực mà ở đó linearizability là một yêu cầu quan trọng để làm cho hệ thống hoạt động đúng đắn.

#### Khóa và bầu chọn leader (Locking and leader election)

Một hệ thống sử dụng single-leader replication (nhân bản một leader) cần đảm bảo rằng quả thực chỉ có một leader (nút dẫn đầu) duy nhất, chứ không phải nhiều leader (split brain — tình trạng "não phân liệt", tức có nhiều nút cùng tưởng mình là leader). Một cách để bầu chọn một leader là dùng một lock (khóa): mỗi nút khi khởi động sẽ cố gắng giành lấy lock, và nút nào thành công thì trở thành leader [14]. Bất kể lock này được triển khai như thế nào, nó phải có tính linearizable: tất cả các nút phải nhất trí với nhau về việc nút nào đang sở hữu lock; nếu không thì nó vô dụng.

Các dịch vụ điều phối (coordination services) như Apache ZooKeeper [15] và etcd [16] thường được dùng để triển khai các khóa phân tán (distributed locks) và việc bầu chọn leader (leader election). Chúng sử dụng các thuật toán consensus (đồng thuận) để triển khai các thao tác có tính linearizable theo một cách chịu lỗi (fault-tolerant) (chúng ta sẽ thảo luận về những thuật toán như vậy ở phần sau của chương này, trong "Fault-Tolerant Consensus" (Đồng thuận chịu lỗi) ở trang 364).[^iii] Vẫn còn rất nhiều chi tiết tinh tế để triển khai các khóa và việc bầu chọn leader một cách đúng đắn (xem ví dụ về vấn đề fencing (rào chắn) trong "The leader and the lock" (Leader và lock) ở trang 301), và các thư viện như Apache Curator [17] giúp ích bằng cách cung cấp các "công thức" (recipe) ở mức cao hơn xây dựng trên nền ZooKeeper. Tuy nhiên, một dịch vụ lưu trữ có tính linearizable chính là nền tảng cơ bản cho những tác vụ điều phối này.

Khóa phân tán cũng được dùng ở một mức độ chi tiết hơn nhiều (granular) trong một số cơ sở dữ liệu phân tán, chẳng hạn như Oracle Real Application Clusters (RAC) [18]. RAC dùng một khóa cho mỗi trang đĩa (disk page), với nhiều nút cùng chia sẻ quyền truy cập đến cùng một hệ thống lưu trữ đĩa. Vì các khóa có tính linearizable này nằm trên đường tới hạn (critical path) của việc thực thi transaction, nên các triển khai RAC thường có một mạng kết nối liên cụm (cluster interconnect network) chuyên dụng để giao tiếp giữa các nút cơ sở dữ liệu.

#### Các ràng buộc và đảm bảo tính duy nhất (Constraints and uniqueness guarantees)

Các ràng buộc tính duy nhất (uniqueness constraints) rất phổ biến trong các cơ sở dữ liệu: ví dụ, một tên người dùng (username) hoặc địa chỉ email phải định danh duy nhất một người dùng, và trong một dịch vụ lưu trữ tệp thì không thể có hai tệp với cùng đường dẫn và cùng tên tệp. Nếu bạn muốn áp đặt ràng buộc này ngay khi dữ liệu được ghi (sao cho nếu hai người cùng lúc cố gắng tạo ra một người dùng hoặc một tệp với cùng tên, thì một trong hai người sẽ nhận về một lỗi), bạn cần linearizability.

[^iii]: Nói một cách chính xác, ZooKeeper và etcd cung cấp các thao tác ghi có tính linearizable, nhưng các thao tác đọc có thể bị cũ (stale), vì theo mặc định chúng có thể được phục vụ bởi bất kỳ một bản sao (replica) nào trong số các replica. Bạn có thể tùy chọn yêu cầu một thao tác đọc có tính linearizable: etcd gọi đây là một quorum read (đọc theo quorum) [16], còn trong ZooKeeper bạn cần gọi `sync()` trước khi đọc [15]; xem "Implementing linearizable storage using total order broadcast" (Triển khai lưu trữ có tính linearizable bằng total order broadcast) ở trang 350.

Tình huống này thực ra tương tự với một lock: khi một người dùng đăng ký dịch vụ của bạn, bạn có thể coi như họ đang giành lấy một "lock" trên tên người dùng mà họ đã chọn. Thao tác này cũng rất giống với một thao tác atomic compare-and-set (so-sánh-và-đặt nguyên tử), thiết lập tên người dùng thành ID của người dùng đã nhận lấy nó, với điều kiện là tên người dùng đó chưa bị ai lấy.

Các vấn đề tương tự cũng nảy sinh nếu bạn muốn đảm bảo rằng số dư tài khoản ngân hàng không bao giờ bị âm, hoặc rằng bạn không bán nhiều mặt hàng hơn số bạn đang có trong kho, hoặc rằng hai người không cùng lúc đặt cùng một ghế trên một chuyến bay hay trong một rạp hát. Tất cả những ràng buộc này đều đòi hỏi phải tồn tại một giá trị cập nhật mới nhất (single up-to-date value) duy nhất (số dư tài khoản, mức tồn kho, tình trạng ghế bị chiếm) mà tất cả các nút đều nhất trí với nhau.

Trong các ứng dụng thực tế, đôi khi việc xử lý những ràng buộc như vậy một cách lỏng lẻo lại là chấp nhận được (ví dụ, nếu một chuyến bay bị đặt vé quá mức, bạn có thể chuyển khách hàng sang một chuyến bay khác và đền bù cho họ vì sự bất tiện). Trong những trường hợp như vậy, có thể không cần đến linearizability, và chúng ta sẽ thảo luận về những ràng buộc được diễn giải một cách lỏng lẻo như vậy trong "Timeliness and Integrity" (Tính kịp thời và tính toàn vẹn) ở trang 524.

Tuy nhiên, một ràng buộc tính duy nhất cứng (hard uniqueness constraint), chẳng hạn như loại ràng buộc mà bạn thường thấy trong các cơ sở dữ liệu quan hệ, lại đòi hỏi linearizability. Các loại ràng buộc khác, chẳng hạn như ràng buộc khóa ngoại (foreign key) hoặc ràng buộc thuộc tính (attribute constraint), có thể được triển khai mà không cần đến linearizability [19].

#### Các phụ thuộc thời gian liên kênh (Cross-channel timing dependencies)

Hãy chú ý đến một chi tiết trong Hình 9-1: nếu Alice không thốt lên tỉ số, thì Bob đã không biết được rằng kết quả truy vấn của anh ấy bị cũ. Anh ấy chỉ đơn thuần làm mới lại trang vài giây sau đó, và rốt cuộc sẽ nhìn thấy tỉ số cuối cùng. Sự vi phạm linearizability chỉ được nhận ra là bởi vì trong hệ thống có một kênh giao tiếp bổ sung (giọng nói của Alice truyền đến tai của Bob).

Các tình huống tương tự cũng có thể nảy sinh trong các hệ thống máy tính. Ví dụ, giả sử bạn có một website nơi người dùng có thể tải lên một bức ảnh, và một tiến trình chạy nền (background process) thay đổi kích thước các bức ảnh xuống độ phân giải thấp hơn để tải xuống nhanh hơn (ảnh thu nhỏ — thumbnail). Kiến trúc và luồng dữ liệu (dataflow) của hệ thống này được minh họa trong Hình 9-5.

Bộ thay đổi kích thước ảnh (image resizer) cần được chỉ thị một cách tường minh để thực hiện một công việc thay đổi kích thước, và chỉ thị này được gửi từ máy chủ web (web server) đến bộ resizer thông qua một hàng đợi tin nhắn (message queue — xem Chương 11). Máy chủ web không đặt toàn bộ bức ảnh lên hàng đợi, vì hầu hết các message broker (bộ môi giới tin nhắn) được thiết kế cho các tin nhắn nhỏ, mà một bức ảnh có thể có kích thước vài megabyte. Thay vào đó, bức ảnh trước tiên được ghi vào một dịch vụ lưu trữ tệp (file storage service), và một khi việc ghi hoàn tất, chỉ thị gửi đến bộ resizer mới được đặt lên hàng đợi.

_(Hình 9-5: Máy chủ web và bộ thay đổi kích thước ảnh giao tiếp với nhau thông qua cả dịch vụ lưu trữ tệp lẫn hàng đợi tin nhắn, mở ra khả năng xảy ra các điều kiện cạnh tranh (race condition).)_

**Hình 9-5. Máy chủ web và bộ thay đổi kích thước ảnh giao tiếp với nhau thông qua cả dịch vụ lưu trữ tệp lẫn hàng đợi tin nhắn, mở ra khả năng xảy ra các race condition.**

Nếu dịch vụ lưu trữ tệp có tính linearizable, thì hệ thống này sẽ hoạt động tốt. Nếu nó không có tính linearizable, thì có nguy cơ xảy ra một race condition (điều kiện cạnh tranh): hàng đợi tin nhắn (các bước 3 và 4 trong Hình 9-5) có thể nhanh hơn so với việc nhân bản (replication) nội bộ bên trong dịch vụ lưu trữ. Trong trường hợp này, khi bộ resizer lấy bức ảnh về (bước 5), nó có thể nhìn thấy một phiên bản cũ của bức ảnh, hoặc không thấy gì cả. Nếu nó xử lý một phiên bản cũ của bức ảnh, thì các bức ảnh kích thước đầy đủ và các bức ảnh đã thay đổi kích thước trong kho lưu trữ tệp sẽ trở nên không nhất quán (inconsistent) một cách vĩnh viễn.

Vấn đề này nảy sinh là vì có hai kênh giao tiếp khác nhau giữa máy chủ web và bộ resizer: kho lưu trữ tệp và hàng đợi tin nhắn. Nếu không có sự đảm bảo về tính cập nhật mới nhất (recency guarantee) của linearizability, thì các race condition giữa hai kênh này là điều có thể xảy ra. Tình huống này tương tự với Hình 9-1, nơi cũng có một race condition giữa hai kênh giao tiếp: việc nhân bản cơ sở dữ liệu và kênh âm thanh ngoài đời thực giữa miệng của Alice và tai của Bob.

Linearizability không phải là cách duy nhất để tránh race condition này, nhưng nó là cách dễ hiểu nhất. Nếu bạn kiểm soát được kênh giao tiếp bổ sung (như trong trường hợp hàng đợi tin nhắn, nhưng không phải trong trường hợp của Alice và Bob), thì bạn có thể sử dụng các phương pháp thay thế tương tự với những gì chúng ta đã thảo luận trong "Reading Your Own Writes" (Đọc lại chính những gì bạn đã ghi) ở trang 162, với cái giá phải trả là độ phức tạp bổ sung.


### Implementing Linearizable Systems (Hiện thực các hệ thống linearizable)

Giờ khi đã xem qua một vài ví dụ trong đó linearizability hữu ích, hãy nghĩ về cách chúng ta có thể hiện thực một hệ thống cung cấp ngữ nghĩa linearizable.

Vì linearizability về bản chất nghĩa là "hành xử như thể chỉ có một bản sao duy nhất của dữ liệu, và mọi thao tác trên nó đều atomic (nguyên tử, không thể chia cắt)", nên câu trả lời đơn giản nhất sẽ là thực sự chỉ dùng một bản sao duy nhất của dữ liệu. Tuy nhiên, cách tiếp cận đó sẽ không thể dung thứ lỗi (tolerate faults): nếu node đang giữ bản sao duy nhất đó hỏng, dữ liệu sẽ bị mất, hoặc ít nhất là không truy cập được cho đến khi node được khởi động lại.

Cách tiếp cận phổ biến nhất để làm cho một hệ thống có khả năng dung thứ lỗi (fault-tolerant) là sử dụng replication (sao chép dữ liệu). Hãy xem lại các phương pháp replication từ Chương 5, và so sánh xem liệu chúng có thể được làm cho linearizable hay không:

Single-leader replication (sao chép một leader — có tiềm năng linearizable)

Trong một hệ thống với single-leader replication (xem "Leaders and Followers" ở trang 152), leader giữ bản sao chính (primary copy) của dữ liệu được dùng cho các thao tác ghi, và các follower duy trì các bản sao dự phòng (backup copies) của dữ liệu trên các node khác. Nếu bạn đọc từ leader, hoặc từ các follower được cập nhật đồng bộ (synchronously updated), chúng có tiềm năng linearizable.[^iv] Tuy nhiên, không phải mọi cơ sở dữ liệu single-leader đều thực sự linearizable, dù là do thiết kế (ví dụ, vì nó dùng snapshot isolation) hay do các bug về concurrency (đồng thời) [10].

Việc dùng leader để đọc dựa trên giả định rằng bạn biết chắc chắn ai là leader. Như đã thảo luận trong "The Truth Is Defined by the Majority" ở trang 300, hoàn toàn có khả năng một node tưởng rằng nó là leader, trong khi thực ra thì không — và nếu cái leader hoang tưởng (delusional leader) đó tiếp tục phục vụ các request, nó có khả năng vi phạm linearizability [20]. Với replication bất đồng bộ (asynchronous replication), việc failover (chuyển đổi dự phòng) thậm chí có thể làm mất các thao tác ghi đã được commit (xem "Handling Node Outages" ở trang 156), điều này vi phạm cả durability (tính bền vững) lẫn linearizability.

Consensus algorithms (các thuật toán đồng thuận — linearizable)

Một số thuật toán consensus, mà chúng ta sẽ thảo luận ở phần sau của chương này, có nét tương đồng với single-leader replication. Tuy nhiên, các giao thức consensus chứa các biện pháp để ngăn chặn split brain (não phân liệt — tình trạng có nhiều node cùng tự cho mình là leader) và các bản sao cũ (stale replicas). Nhờ các chi tiết này, các thuật toán consensus có thể hiện thực bộ lưu trữ linearizable một cách an toàn. Đây là cách mà ZooKeeper [21] và etcd [22] hoạt động, chẳng hạn.

Multi-leader replication (sao chép nhiều leader — không linearizable)

Các hệ thống với multi-leader replication nhìn chung không linearizable, vì chúng xử lý các thao tác ghi đồng thời (concurrently) trên nhiều node và sao chép chúng một cách bất đồng bộ đến các node khác. Vì lý do này, chúng có thể tạo ra các thao tác ghi xung đột (conflicting writes) đòi hỏi phải được giải quyết (xem "Handling Write Conflicts" ở trang 171). Những xung đột như vậy là sản phẩm phụ (artifact) của việc thiếu một bản sao dữ liệu duy nhất.

Leaderless replication (sao chép không leader — có lẽ không linearizable)

Đối với các hệ thống với leaderless replication (kiểu Dynamo; xem "Leaderless Replication" ở trang 177), người ta đôi khi cho rằng bạn có thể đạt được "strong consistency" (tính nhất quán mạnh) bằng cách yêu cầu đọc và ghi theo quorum (số đại biểu/đa số phiếu) (w + r > n). Tùy thuộc vào cấu hình cụ thể của các quorum, và tùy thuộc vào cách bạn định nghĩa strong consistency, điều này không hẳn đúng.

Các phương pháp giải quyết xung đột kiểu "last write wins" (lần ghi cuối thắng) dựa trên đồng hồ thời gian trong ngày (time-of-day clocks) (ví dụ, trong Cassandra; xem "Relying on Synchronized Clocks" ở trang 291) gần như chắc chắn là không linearizable (nonlinearizable), vì các timestamp của đồng hồ không thể được đảm bảo là nhất quán với thứ tự sự kiện thực tế do clock skew (độ lệch đồng hồ). Sloppy quorums (quorum lỏng lẻo) ("Sloppy Quorums and Hinted Handoff" ở trang 183) cũng phá hỏng mọi cơ hội đạt được linearizability. Ngay cả với các strict quorum (quorum chặt chẽ), hành vi không linearizable vẫn có thể xảy ra, như được minh họa trong phần tiếp theo.

#### Linearizability and quorums (Linearizability và quorum)

Một cách trực giác, có vẻ như việc đọc và ghi theo strict quorum nên là linearizable trong một mô hình kiểu Dynamo. Tuy nhiên, khi chúng ta có độ trễ mạng (network delays) biến thiên, hoàn toàn có thể xảy ra các race condition (tình trạng tranh chấp tài nguyên/đua điều kiện), như được minh họa trong Hình 9-6.

_(Hình 9-6: Một timeline thao tác cho thấy một writer ghi x=1 đến cả ba bản sao, client A đọc từ quorum hai node và thấy giá trị mới 1, trong khi client B đọc từ một quorum hai node khác và nhận về giá trị cũ 0 — dù vẫn thỏa điều kiện quorum.)_

**Hình 9-6. Một quá trình thực thi không linearizable, mặc dù có dùng strict quorum.**

Trong Hình 9-6, giá trị ban đầu của x là 0, và một writer client (client ghi) đang cập nhật x thành 1 bằng cách gửi thao tác ghi đến cả ba bản sao (n = 3, w = 3). Đồng thời, client A đọc từ một quorum gồm hai node (r = 2) và thấy giá trị mới 1 trên một trong các node. Cũng đồng thời với thao tác ghi, client B đọc từ một quorum khác gồm hai node, và nhận về giá trị cũ 0 từ cả hai.

Điều kiện quorum được thỏa mãn (w + r > n), nhưng quá trình thực thi này dù vậy vẫn không linearizable: request của B bắt đầu sau khi request của A hoàn tất, nhưng B trả về giá trị cũ trong khi A trả về giá trị mới. (Một lần nữa, đây lại là tình huống Alice và Bob từ Hình 9-1.)

Điều thú vị là, vẫn có thể làm cho các quorum kiểu Dynamo trở nên linearizable với cái giá là hiệu năng giảm: một reader phải thực hiện read repair (sửa chữa khi đọc; xem "Read repair and anti-entropy" ở trang 178) một cách đồng bộ (synchronously), trước khi trả kết quả về cho ứng dụng [23], và một writer phải đọc trạng thái mới nhất của một quorum các node trước khi gửi các thao tác ghi của nó [24, 25]. Tuy nhiên, Riak không thực hiện synchronous read repair do hình phạt về hiệu năng (performance penalty) [26]. Cassandra có chờ read repair hoàn tất trên các lần đọc theo quorum [27], nhưng nó mất tính linearizability nếu có nhiều thao tác ghi đồng thời (multiple concurrent writes) đến cùng một key, do nó sử dụng cách giải quyết xung đột kiểu last-write-wins.

Hơn nữa, chỉ các thao tác đọc và ghi linearizable mới có thể được hiện thực theo cách này; một thao tác compare-and-set (so sánh-và-gán) linearizable thì không thể, vì nó đòi hỏi một thuật toán consensus [28].

Tóm lại, an toàn nhất là cứ giả định rằng một hệ thống leaderless với replication kiểu Dynamo không cung cấp linearizability.

[^iv]: Việc phân vùng (sharding) một cơ sở dữ liệu single-leader, sao cho có một leader riêng cho mỗi phân vùng (partition), không ảnh hưởng đến linearizability, vì đây chỉ là một đảm bảo trên một-đối-tượng (single-object guarantee). Các giao dịch xuyên phân vùng (cross-partition transactions) lại là một chuyện khác (xem "Distributed Transactions and Consensus" ở trang 352).


### The Cost of Linearizability (Cái giá của linearizability)

Vì một số phương pháp replication có thể cung cấp linearizability còn một số khác thì không, sẽ rất thú vị khi khám phá sâu hơn những ưu và nhược điểm của linearizability.

Chúng ta đã thảo luận một số tình huống sử dụng (use case) cho các phương pháp replication khác nhau ở Chương 5; ví dụ, chúng ta đã thấy rằng multi-leader replication (replication nhiều leader) thường là lựa chọn tốt cho replication đa trung tâm dữ liệu (multi-datacenter replication) (xem mục "Multi-datacenter operation" ở trang 168). Một ví dụ về kiểu triển khai như vậy được minh họa ở Figure 9-7.

_(Hình 9-7: Một sự gián đoạn mạng buộc phải lựa chọn giữa linearizability và tính khả dụng (availability). Sơ đồ cho thấy hai trung tâm dữ liệu (datacenter), mỗi nơi có các client kết nối tới, và đường liên kết mạng giữa hai datacenter bị đứt.)_

**Figure 9-7. Một sự gián đoạn mạng buộc phải lựa chọn giữa linearizability và tính khả dụng (availability).**

Hãy xem xét điều gì xảy ra nếu có một sự gián đoạn mạng (network interruption) giữa hai trung tâm dữ liệu. Giả sử rằng mạng bên trong mỗi datacenter vẫn hoạt động, và các client có thể kết nối tới các datacenter, nhưng các datacenter không thể kết nối với nhau.

Với một cơ sở dữ liệu multi-leader, mỗi datacenter có thể tiếp tục hoạt động bình thường: vì các ghi (write) từ một datacenter được replicate một cách bất đồng bộ (asynchronously) sang datacenter kia, các write chỉ đơn giản được xếp hàng (queue) lại và trao đổi khi kết nối mạng được khôi phục.

Mặt khác, nếu sử dụng single-leader replication (replication một leader), thì leader phải nằm ở một trong các datacenter. Bất kỳ write nào và bất kỳ read mang tính linearizable nào cũng phải được gửi tới leader—do đó, đối với bất kỳ client nào kết nối tới một datacenter follower, những yêu cầu đọc và ghi đó phải được gửi một cách đồng bộ (synchronously) qua mạng tới datacenter leader.

Nếu mạng giữa các datacenter bị gián đoạn trong một thiết lập single-leader, các client kết nối tới các datacenter follower không thể liên lạc với leader, nên chúng không thể thực hiện bất kỳ write nào tới cơ sở dữ liệu, cũng không thể thực hiện bất kỳ read mang tính linearizable nào. Chúng vẫn có thể thực hiện read từ follower, nhưng dữ liệu đó có thể đã cũ (stale) (không linearizable). Nếu ứng dụng yêu cầu read và write mang tính linearizable, sự gián đoạn mạng khiến ứng dụng trở nên không khả dụng (unavailable) ở các datacenter không thể liên lạc với leader.

Nếu các client có thể kết nối trực tiếp tới datacenter leader, thì đây không phải là vấn đề, vì ứng dụng tiếp tục hoạt động bình thường ở đó. Nhưng các client chỉ có thể tiếp cận một datacenter follower sẽ trải qua một sự cố ngừng hoạt động (outage) cho đến khi đường liên kết mạng được sửa chữa.

#### The CAP theorem (Định lý CAP)

Vấn đề này không chỉ là hệ quả của single-leader và multi-leader replication: bất kỳ cơ sở dữ liệu linearizable nào cũng có vấn đề này, bất kể nó được hiện thực hóa (implement) như thế nào. Vấn đề này cũng không chỉ riêng với các triển khai đa trung tâm dữ liệu, mà có thể xảy ra trên bất kỳ mạng không đáng tin cậy nào, kể cả bên trong một datacenter. Sự đánh đổi (trade-off) là như sau:[^v]

- Nếu ứng dụng của bạn yêu cầu linearizability, và một số replica bị ngắt kết nối khỏi các replica khác do một sự cố mạng, thì một số replica không thể xử lý các yêu cầu (request) trong khi chúng bị ngắt kết nối: chúng phải hoặc là chờ cho đến khi sự cố mạng được khắc phục, hoặc trả về một lỗi (dù theo cách nào, chúng cũng trở nên không khả dụng).

- Nếu ứng dụng của bạn không yêu cầu linearizability, thì nó có thể được viết theo cách mà mỗi replica có thể xử lý các yêu cầu một cách độc lập, ngay cả khi nó bị ngắt kết nối khỏi các replica khác (ví dụ, multi-leader). Trong trường hợp này, ứng dụng có thể vẫn khả dụng khi đối mặt với một sự cố mạng, nhưng hành vi của nó không phải là linearizable.

[^v]: Hai lựa chọn này đôi khi được biết đến lần lượt là CP (consistent—nhất quán—nhưng không khả dụng khi xảy ra phân vùng mạng) và AP (available—khả dụng—nhưng không nhất quán khi xảy ra phân vùng mạng). Tuy nhiên, sơ đồ phân loại này có một số khiếm khuyết [9], nên tốt nhất là nên tránh dùng.

Như vậy, các ứng dụng không yêu cầu linearizability có thể chịu đựng (tolerant) tốt hơn đối với các sự cố mạng. Hiểu biết sâu sắc này thường được biết đến phổ biến dưới tên gọi định lý CAP (CAP theorem) [29, 30, 31, 32], được Eric Brewer đặt tên vào năm 2000, mặc dù sự đánh đổi này đã được những nhà thiết kế cơ sở dữ liệu phân tán biết đến từ những năm 1970 [33, 34, 35, 36].

CAP ban đầu được đề xuất như một quy tắc kinh nghiệm (rule of thumb), không có các định nghĩa chính xác, với mục tiêu khởi đầu một cuộc thảo luận về các sự đánh đổi trong cơ sở dữ liệu. Vào thời điểm đó, nhiều cơ sở dữ liệu phân tán tập trung vào việc cung cấp ngữ nghĩa linearizable (linearizable semantics) trên một cụm (cluster) các máy với bộ lưu trữ dùng chung (shared storage) [18], và CAP đã khuyến khích các kỹ sư cơ sở dữ liệu khám phá một không gian thiết kế rộng hơn của các hệ thống phân tán không chia sẻ gì cả (shared-nothing), vốn phù hợp hơn để hiện thực hóa các dịch vụ web quy mô lớn [37]. CAP xứng đáng được ghi nhận cho sự dịch chuyển văn hóa này—hãy chứng kiến sự bùng nổ của các công nghệ cơ sở dữ liệu mới kể từ giữa những năm 2000 (được biết đến với tên gọi NoSQL).

> **Định lý CAP không hữu ích (The Unhelpful CAP Theorem)**
>
> CAP đôi khi được trình bày là Consistency (Nhất quán), Availability (Khả dụng), Partition tolerance (Khả năng chịu phân vùng): chọn 2 trong 3. Tiếc thay, diễn đạt theo cách này lại gây hiểu lầm [32] bởi vì phân vùng mạng (network partition) là một loại lỗi (fault), nên chúng không phải là thứ mà bạn có quyền lựa chọn: chúng sẽ xảy ra bất kể bạn có thích hay không [38].
>
> Vào những lúc mạng đang hoạt động chính xác, một hệ thống có thể cung cấp cả tính nhất quán (linearizability) lẫn tính khả dụng toàn phần (total availability). Khi một sự cố mạng xảy ra, bạn phải chọn giữa hoặc là linearizability hoặc là tính khả dụng toàn phần. Như vậy, một cách diễn đạt tốt hơn cho CAP sẽ là hoặc Nhất quán hoặc Khả dụng khi bị Phân vùng (Consistent or Available when Partitioned) [39]. Một mạng đáng tin cậy hơn cần phải đưa ra lựa chọn này ít thường xuyên hơn, nhưng đến một lúc nào đó thì lựa chọn này là không thể tránh khỏi.
>
> Trong các cuộc thảo luận về CAP, có một số định nghĩa mâu thuẫn nhau của thuật ngữ tính khả dụng (availability), và sự hình thức hóa nó thành một định lý [30] không khớp với ý nghĩa thông thường của nó [40]. Nhiều hệ thống được gọi là "tính khả dụng cao" ("highly available") (chịu lỗi—fault-tolerant) thực ra không đáp ứng định nghĩa kỳ quặc về tính khả dụng của CAP. Nhìn chung, có rất nhiều sự hiểu lầm và nhầm lẫn xoay quanh CAP, và nó không giúp chúng ta hiểu các hệ thống tốt hơn, nên tốt nhất là nên tránh dùng CAP.

Định lý CAP như được định nghĩa một cách hình thức [30] có phạm vi rất hẹp: nó chỉ xem xét một mô hình nhất quán (consistency model) (cụ thể là linearizability) và một loại lỗi (network partition,[^vi] hoặc các node còn sống nhưng bị ngắt kết nối với nhau). Nó không nói bất cứ điều gì về độ trễ mạng (network delay), node chết, hoặc các sự đánh đổi khác. Như vậy, mặc dù CAP đã có ảnh hưởng về mặt lịch sử, nó có ít giá trị thực tiễn cho việc thiết kế hệ thống [9, 40]. Có nhiều kết quả bất khả thi (impossibility result) thú vị hơn nhiều trong các hệ thống phân tán [41], và CAP nay đã bị thay thế bởi các kết quả chính xác hơn [2, 42], nên ngày nay nó chủ yếu mang giá trị lịch sử.

[^vi]: Như đã thảo luận ở mục "Network Faults in Practice" ở trang 279, cuốn sách này dùng từ partitioning (phân vùng) để chỉ việc cố tình chia nhỏ một tập dữ liệu lớn thành những tập nhỏ hơn (sharding; xem Chương 6). Ngược lại, một network partition (phân vùng mạng) là một loại lỗi mạng cụ thể, mà thông thường chúng ta không xem xét tách biệt khỏi các loại lỗi khác. Tuy nhiên, vì nó là chữ P trong CAP, nên chúng ta không thể tránh được sự nhầm lẫn trong trường hợp này.

#### Linearizability and network delays (Linearizability và độ trễ mạng)

Mặc dù linearizability là một đảm bảo (guarantee) hữu ích, nhưng đáng ngạc nhiên là có rất ít hệ thống thực sự linearizable trong thực tế. Ví dụ, ngay cả RAM trên một CPU đa nhân (multi-core) hiện đại cũng không linearizable [43]: nếu một thread chạy trên một nhân CPU ghi vào một địa chỉ bộ nhớ, và một thread trên một nhân CPU khác đọc cùng địa chỉ đó ngay sau đó, thì không có gì đảm bảo rằng nó sẽ đọc được giá trị mà thread thứ nhất đã ghi (trừ khi một rào cản bộ nhớ (memory barrier) hoặc fence [44] được sử dụng).

Lý do cho hành vi này là mỗi nhân CPU có bộ nhớ đệm (memory cache) và bộ đệm ghi (store buffer) riêng. Mặc định, việc truy cập bộ nhớ trước tiên đi vào cache, và mọi thay đổi được ghi ra bộ nhớ chính (main memory) một cách bất đồng bộ. Vì việc truy cập dữ liệu trong cache nhanh hơn nhiều so với việc truy cập bộ nhớ chính [45], nên tính năng này là thiết yếu để có hiệu năng tốt trên các CPU hiện đại. Tuy nhiên, giờ đây có một số bản sao (copy) của dữ liệu (một bản trong bộ nhớ chính, và có thể có thêm vài bản nữa trong các cache khác nhau), và các bản sao này được cập nhật một cách bất đồng bộ, nên linearizability bị mất đi.

Tại sao lại thực hiện sự đánh đổi này? Sẽ chẳng có ý nghĩa gì khi dùng định lý CAP để biện minh cho mô hình nhất quán bộ nhớ đa nhân (multi-core memory consistency model): trong phạm vi một máy tính, chúng ta thường giả định việc liên lạc là đáng tin cậy, và chúng ta không kỳ vọng một nhân CPU có thể tiếp tục hoạt động bình thường nếu nó bị ngắt kết nối khỏi phần còn lại của máy tính. Lý do để loại bỏ linearizability ở đây là vì hiệu năng (performance), chứ không phải vì khả năng chịu lỗi (fault tolerance).

Điều tương tự cũng đúng với nhiều cơ sở dữ liệu phân tán chọn không cung cấp các đảm bảo linearizable: chúng làm vậy chủ yếu để tăng hiệu năng, chứ không hẳn là để chịu lỗi [46]. Linearizability thì chậm—và điều này đúng mọi lúc, không chỉ trong lúc xảy ra sự cố mạng.

Liệu chúng ta có thể tìm ra một cách hiện thực hóa hiệu quả hơn cho bộ lưu trữ linearizable không? Có vẻ câu trả lời là không: Attiya và Welch [47] chứng minh rằng nếu bạn muốn linearizability, thì thời gian phản hồi (response time) của các yêu cầu đọc và ghi ít nhất phải tỷ lệ thuận với độ bất định (uncertainty) của các độ trễ trong mạng. Trong một mạng có độ trễ biến thiên rất lớn, như hầu hết các mạng máy tính (xem mục "Timeouts and Unbounded Delays" ở trang 281), thời gian phản hồi của các read và write mang tính linearizable chắc chắn sẽ cao. Một thuật toán nhanh hơn cho linearizability là không tồn tại, nhưng các mô hình nhất quán yếu hơn (weaker consistency model) có thể nhanh hơn nhiều, nên sự đánh đổi này là quan trọng đối với các hệ thống nhạy cảm về độ trễ (latency-sensitive). Ở Chương 12, chúng ta sẽ thảo luận một số cách tiếp cận để tránh linearizability mà không hy sinh tính đúng đắn (correctness).

## Ordering Guarantees (Các đảm bảo về thứ tự)

Trước đây chúng ta đã nói rằng một register linearizable hành xử như thể chỉ có một bản sao duy nhất của dữ liệu, và rằng mọi thao tác (operation) dường như có hiệu lực một cách nguyên tử (atomically) tại một thời điểm. Định nghĩa này hàm ý rằng các thao tác được thực thi theo một thứ tự (order) nào đó được xác định rõ ràng. Chúng ta đã minh họa thứ tự này ở Figure 9-4 bằng cách nối các thao tác lại theo thứ tự mà chúng dường như đã được thực thi.

Thứ tự (ordering) đã là một chủ đề lặp đi lặp lại trong cuốn sách này, điều đó gợi ý rằng nó có thể là một ý tưởng nền tảng quan trọng. Hãy điểm lại ngắn gọn một số bối cảnh khác mà trong đó chúng ta đã thảo luận về thứ tự:

- Ở Chương 5, chúng ta đã thấy rằng mục đích chính của leader trong single-leader replication là xác định thứ tự của các write trong nhật ký replication (replication log)—tức là thứ tự mà các follower áp dụng các write đó. Nếu không có một leader duy nhất, các xung đột (conflict) có thể xảy ra do các thao tác đồng thời (concurrent operation) (xem mục "Handling Write Conflicts" ở trang 171).

- Serializability (khả tuần tự hóa), mà chúng ta đã thảo luận ở Chương 7, là về việc đảm bảo rằng các giao dịch (transaction) hành xử như thể chúng được thực thi theo một thứ tự tuần tự (sequential order) nào đó. Nó có thể đạt được bằng cách thực thi các giao dịch theo đúng nghĩa đen theo thứ tự tuần tự đó, hoặc bằng cách cho phép thực thi đồng thời trong khi vẫn ngăn chặn các xung đột tuần tự hóa (serialization conflict) (bằng cách khóa—locking—hoặc hủy bỏ—aborting).

- Việc sử dụng dấu thời gian (timestamp) và đồng hồ (clock) trong các hệ thống phân tán mà chúng ta đã thảo luận ở Chương 8 (xem mục "Relying on Synchronized Clocks" ở trang 291) là một nỗ lực khác nhằm đưa thứ tự vào một thế giới hỗn loạn, chẳng hạn để xác định cái nào trong hai write đã xảy ra muộn hơn.

Hóa ra là có những mối liên hệ sâu sắc giữa thứ tự (ordering), linearizability, và consensus (sự đồng thuận). Mặc dù khái niệm này có phần lý thuyết và trừu tượng hơn so với phần còn lại của cuốn sách, nó rất hữu ích trong việc làm rõ hiểu biết của chúng ta về những gì các hệ thống có thể và không thể làm. Chúng ta sẽ khám phá chủ đề này trong vài mục tiếp theo.


### Ordering and Causality (Thứ tự và Quan hệ nhân quả)

Có nhiều lý do khiến vấn đề ordering (thứ tự) liên tục xuất hiện, và một trong những lý do là nó giúp bảo toàn causality (quan hệ nhân quả). Chúng ta đã thấy một số ví dụ trong suốt cuốn sách này nơi mà causality đóng vai trò quan trọng:

- Trong phần "Consistent Prefix Reads" ở trang 165 (Hình 5-5), chúng ta đã thấy một ví dụ trong đó người quan sát một cuộc hội thoại nhìn thấy câu trả lời cho một câu hỏi trước, rồi mới thấy câu hỏi được trả lời. Điều này gây bối rối vì nó vi phạm trực giác của chúng ta về nguyên nhân và kết quả: nếu một câu hỏi được trả lời, thì rõ ràng câu hỏi đó phải có mặt trước, bởi vì người đưa ra câu trả lời chắc chắn đã phải nhìn thấy câu hỏi (giả định rằng họ không phải nhà ngoại cảm và không thể nhìn thấy tương lai). Ta nói rằng có một causal dependency (sự phụ thuộc nhân quả) giữa câu hỏi và câu trả lời.

- Một mẫu hình tương tự xuất hiện trong Hình 5-9, nơi chúng ta xem xét quá trình replication (sao chép) giữa ba leader và nhận thấy rằng một số thao tác ghi (write) có thể "vượt mặt" các thao tác ghi khác do độ trễ mạng. Từ góc nhìn của một trong các replica, có vẻ như có một bản cập nhật (update) cho một hàng vốn không hề tồn tại. Causality ở đây có nghĩa là một hàng phải được tạo ra trước thì mới có thể được cập nhật.

- Trong phần "Detecting Concurrent Writes" ở trang 184, chúng ta đã quan sát thấy rằng nếu bạn có hai thao tác A và B, thì có ba khả năng: hoặc A happened before B (A xảy ra trước B), hoặc B happened before A, hoặc A và B là concurrent (đồng thời). Mối quan hệ happens-before này là một cách diễn đạt khác của causality: nếu A happened before B, điều đó có nghĩa là B có thể đã biết về A, hoặc được xây dựng dựa trên A, hoặc phụ thuộc vào A. Nếu A và B là concurrent, thì không có liên kết nhân quả nào giữa chúng; nói cách khác, chúng ta chắc chắn rằng cả hai đều không biết về cái còn lại.

- Trong bối cảnh của snapshot isolation (cô lập ảnh chụp) cho các transaction ("Snapshot Isolation and Repeatable Read" ở trang 237), chúng ta đã nói rằng một transaction đọc từ một consistent snapshot (ảnh chụp nhất quán). Nhưng "consistent" có nghĩa là gì trong bối cảnh này? Nó có nghĩa là nhất quán với causality: nếu snapshot chứa một câu trả lời, thì nó cũng phải chứa câu hỏi đang được trả lời [48]. Việc quan sát toàn bộ cơ sở dữ liệu tại một thời điểm duy nhất khiến nó nhất quán với causality: các hệ quả của tất cả những thao tác đã xảy ra theo quan hệ nhân quả trước thời điểm đó đều hiển thị, nhưng không có thao tác nào xảy ra theo quan hệ nhân quả sau đó được nhìn thấy. Read skew (đọc lệch — non-repeatable reads, tức là các lần đọc không lặp lại được, như được minh họa trong Hình 7-6) có nghĩa là đọc dữ liệu ở một trạng thái vi phạm causality.

- Các ví dụ của chúng ta về write skew (ghi lệch) giữa các transaction (xem "Write Skew and Phantoms" ở trang 246) cũng minh họa các causal dependency: trong Hình 7-8, Alice được phép rời ca trực vì transaction nghĩ rằng Bob vẫn đang trực, và ngược lại. Trong trường hợp này, hành động rời ca trực phụ thuộc theo quan hệ nhân quả vào sự quan sát xem hiện tại ai đang trực. Serializable snapshot isolation (xem "Serializable Snapshot Isolation (SSI)" ở trang 261) phát hiện write skew bằng cách theo dõi các causal dependency giữa các transaction.

- Trong ví dụ về Alice và Bob xem bóng đá (Hình 9-1), việc Bob nhận được một kết quả cũ (stale) từ server sau khi nghe Alice reo lên kết quả là một vi phạm causality: tiếng reo của Alice phụ thuộc theo quan hệ nhân quả vào thông báo tỷ số, nên Bob cũng phải có khả năng nhìn thấy tỷ số sau khi nghe Alice. Cùng một mẫu hình này lại xuất hiện trong phần "Cross-channel timing dependencies" ở trang 331 dưới hình thức một dịch vụ thay đổi kích thước hình ảnh (image resizing service).

Causality áp đặt một ordering lên các sự kiện: nguyên nhân đến trước kết quả; một thông điệp được gửi đi trước khi thông điệp đó được nhận; câu hỏi đến trước câu trả lời. Và, giống như trong đời thực, việc này dẫn đến việc kia: một node đọc một số dữ liệu rồi ghi ra một thứ gì đó như là kết quả, một node khác đọc thứ vừa được ghi rồi đến lượt nó ghi ra một thứ khác, và cứ thế tiếp diễn. Những chuỗi thao tác phụ thuộc nhân quả này định nghĩa nên causal order (thứ tự nhân quả) trong hệ thống — tức là cái gì đã xảy ra trước cái gì.

Nếu một hệ thống tuân theo ordering do causality áp đặt, ta nói rằng nó causally consistent (nhất quán theo quan hệ nhân quả). Ví dụ, snapshot isolation cung cấp causal consistency: khi bạn đọc từ cơ sở dữ liệu và bạn thấy một mẩu dữ liệu nào đó, thì bạn cũng phải có khả năng nhìn thấy bất kỳ dữ liệu nào đứng trước nó theo quan hệ nhân quả (giả định rằng nó chưa bị xóa trong khoảng thời gian đó).

#### The causal order is not a total order (Thứ tự nhân quả không phải là thứ tự toàn phần)

Một total order (thứ tự toàn phần) cho phép so sánh hai phần tử bất kỳ, nên nếu bạn có hai phần tử, bạn luôn có thể nói cái nào lớn hơn và cái nào nhỏ hơn. Ví dụ, các số tự nhiên được sắp thứ tự toàn phần: nếu tôi đưa cho bạn hai số bất kỳ, chẳng hạn 5 và 13, bạn có thể nói cho tôi biết rằng 13 lớn hơn 5.

Tuy nhiên, các tập hợp toán học (mathematical set) không được sắp thứ tự toàn phần: liệu {a, b} có lớn hơn {b, c} không? Vâng, bạn không thực sự so sánh được chúng, bởi vì không tập nào là tập con (subset) của tập kia. Ta nói rằng chúng là incomparable (không thể so sánh được), và do đó các tập hợp toán học được sắp partially ordered (thứ tự bộ phận): trong một số trường hợp một tập lớn hơn tập kia (nếu một tập chứa tất cả các phần tử của tập kia), nhưng trong các trường hợp khác chúng lại không thể so sánh được.

Sự khác biệt giữa total order và partial order (thứ tự bộ phận) được phản ánh trong các mô hình consistency khác nhau của cơ sở dữ liệu:

Linearizability
: Trong một hệ thống linearizable, chúng ta có một total order của các thao tác: nếu hệ thống hành xử như thể chỉ có một bản sao duy nhất của dữ liệu, và mọi thao tác đều là atomic (nguyên tử), thì điều này có nghĩa là với hai thao tác bất kỳ, chúng ta luôn có thể nói cái nào xảy ra trước. Total ordering này được minh họa dưới dạng một dòng thời gian (timeline) trong Hình 9-4.

Causality
: Chúng ta đã nói rằng hai thao tác là concurrent nếu không cái nào happened before cái kia (xem "The 'happens-before' relationship and concurrency" ở trang 186). Nói cách khác, hai sự kiện được sắp thứ tự (ordered) nếu chúng có quan hệ nhân quả với nhau (một cái xảy ra trước cái kia), nhưng chúng không thể so sánh được (incomparable) nếu chúng là concurrent. Điều này có nghĩa là causality định nghĩa một partial order, chứ không phải một total order: một số thao tác được sắp thứ tự so với nhau, nhưng một số lại không thể so sánh được.

Do đó, theo định nghĩa này, không có thao tác concurrent nào trong một kho dữ liệu (datastore) linearizable: phải có một dòng thời gian duy nhất mà dọc theo đó tất cả các thao tác được sắp thứ tự toàn phần. Có thể có nhiều yêu cầu (request) đang chờ được xử lý, nhưng kho dữ liệu đảm bảo rằng mọi yêu cầu được xử lý một cách atomic tại một thời điểm duy nhất, tác động lên một bản sao duy nhất của dữ liệu, dọc theo một dòng thời gian duy nhất, mà không có bất kỳ sự đồng thời (concurrency) nào.

Concurrency có nghĩa là dòng thời gian phân nhánh rồi lại hợp nhất trở lại — và trong trường hợp này, các thao tác trên các nhánh khác nhau là không thể so sánh được (tức là concurrent). Chúng ta đã thấy hiện tượng này ở Chương 5: ví dụ, Hình 5-14 không phải là một total order theo đường thẳng, mà đúng hơn là một mớ hỗn độn các thao tác khác nhau đang diễn ra đồng thời. Các mũi tên trong sơ đồ chỉ ra các causal dependency — partial ordering của các thao tác.

Nếu bạn quen thuộc với các hệ thống quản lý phiên bản phân tán (distributed version control systems) như Git, lịch sử phiên bản của chúng rất giống với đồ thị các causal dependency. Thông thường một commit xảy ra sau một commit khác, theo một đường thẳng, nhưng đôi khi bạn có các nhánh (branch) (khi nhiều người đồng thời làm việc trên một dự án), và các merge (hợp nhất) được tạo ra khi những commit được tạo đồng thời đó được kết hợp lại với nhau.

#### Linearizability is stronger than causal consistency (Linearizability mạnh hơn causal consistency)

Vậy mối quan hệ giữa causal order và linearizability là gì? Câu trả lời là linearizability hàm ý (implies) causality: bất kỳ hệ thống nào linearizable đều sẽ bảo toàn causality một cách chính xác [7]. Cụ thể, nếu có nhiều kênh truyền thông (communication channel) trong một hệ thống (chẳng hạn như message queue và dịch vụ lưu trữ tệp trong Hình 9-5), thì linearizability đảm bảo rằng causality được bảo toàn một cách tự động mà hệ thống không cần phải làm gì đặc biệt (chẳng hạn như chuyển các timestamp qua lại giữa các thành phần khác nhau).

Việc linearizability đảm bảo causality chính là điều khiến cho các hệ thống linearizable dễ hiểu và hấp dẫn. Tuy nhiên, như đã thảo luận trong "The Cost of Linearizability" ở trang 335, việc làm cho một hệ thống trở nên linearizable có thể gây tổn hại đến hiệu năng và tính khả dụng (availability) của nó, đặc biệt nếu hệ thống có độ trễ mạng đáng kể (ví dụ, nếu nó được phân bố về mặt địa lý). Vì lý do này, một số hệ thống dữ liệu phân tán đã từ bỏ linearizability, điều này cho phép chúng đạt được hiệu năng tốt hơn nhưng có thể khiến chúng khó làm việc cùng.

Tin tốt là có thể tồn tại một giải pháp trung dung. Linearizability không phải là cách duy nhất để bảo toàn causality — còn có những cách khác nữa. Một hệ thống có thể causally consistent mà không phải gánh chịu tổn thất về hiệu năng của việc làm cho nó linearizable (cụ thể, CAP theorem không áp dụng ở đây). Trên thực tế, causal consistency là mô hình consistency mạnh nhất có thể đạt được mà không bị chậm lại do độ trễ mạng, và vẫn duy trì được tính khả dụng khi đối mặt với các sự cố mạng [2, 42].

Trong nhiều trường hợp, các hệ thống có vẻ như đòi hỏi linearizability thực ra chỉ thực sự đòi hỏi causal consistency, vốn có thể được hiện thực hóa một cách hiệu quả hơn. Dựa trên quan sát này, các nhà nghiên cứu đang khám phá những loại cơ sở dữ liệu mới có khả năng bảo toàn causality, với các đặc tính về hiệu năng và tính khả dụng tương tự như của các hệ thống eventually consistent (nhất quán cuối cùng) [49, 50, 51].

Vì nghiên cứu này còn khá mới, chưa có nhiều thành quả của nó được đưa vào các hệ thống production (sản xuất), và vẫn còn những thách thức cần phải vượt qua [52, 53]. Tuy nhiên, đó là một hướng đi đầy hứa hẹn cho các hệ thống trong tương lai.

#### Capturing causal dependencies (Nắm bắt các phụ thuộc nhân quả)

Chúng ta sẽ không đi sâu vào tất cả các chi tiết cặn kẽ về cách các hệ thống nonlinearizable (không tuyến tính hóa được) có thể duy trì causal consistency ở đây, mà chỉ khám phá ngắn gọn một số ý tưởng chủ chốt.

Để duy trì causality, bạn cần biết thao tác nào happened before thao tác nào khác. Đây là một partial order: các thao tác concurrent có thể được xử lý theo bất kỳ thứ tự nào, nhưng nếu một thao tác happened before một thao tác khác, thì chúng phải được xử lý theo đúng thứ tự đó trên mọi replica. Vì vậy, khi một replica xử lý một thao tác, nó phải đảm bảo rằng tất cả các thao tác đứng trước theo quan hệ nhân quả (tất cả các thao tác đã happened before) đều đã được xử lý; nếu thiếu một thao tác đứng trước nào đó, thì thao tác đến sau phải chờ cho đến khi thao tác đứng trước đã được xử lý xong.

Để xác định các causal dependency, chúng ta cần một cách nào đó để mô tả "kiến thức" (knowledge) của một node trong hệ thống. Nếu một node đã nhìn thấy giá trị X vào thời điểm nó phát ra thao tác ghi Y, thì X và Y có thể có quan hệ nhân quả với nhau. Phân tích này sử dụng những loại câu hỏi mà bạn có thể mong đợi trong một cuộc điều tra hình sự về các cáo buộc gian lận: liệu vị CEO có biết về X vào thời điểm họ đưa ra quyết định Y hay không?

Các kỹ thuật để xác định thao tác nào happened before thao tác nào khác cũng tương tự với những gì chúng ta đã thảo luận trong "Detecting Concurrent Writes" ở trang 184. Phần đó đã thảo luận về causality trong một kho dữ liệu leaderless (không có leader), nơi chúng ta cần phát hiện các thao tác ghi concurrent vào cùng một key để ngăn chặn lost update (mất bản cập nhật). Causal consistency còn đi xa hơn: nó cần theo dõi các causal dependency trên toàn bộ cơ sở dữ liệu, chứ không chỉ riêng cho một key. Các version vector có thể được tổng quát hóa để làm việc này [54].

Để xác định causal ordering, cơ sở dữ liệu cần biết phiên bản nào của dữ liệu đã được ứng dụng đọc. Đây là lý do tại sao, trong Hình 5-13, số phiên bản (version number) từ thao tác trước đó được truyền trả lại cho cơ sở dữ liệu khi thực hiện một thao tác ghi. Một ý tưởng tương tự xuất hiện trong cơ chế phát hiện xung đột (conflict detection) của SSI, như đã thảo luận trong "Serializable Snapshot Isolation (SSI)" ở trang 261: khi một transaction muốn commit, cơ sở dữ liệu sẽ kiểm tra xem phiên bản dữ liệu mà nó đã đọc có còn cập nhật (up to date) hay không. Để làm được điều này, cơ sở dữ liệu theo dõi xem dữ liệu nào đã được transaction nào đọc.


### Sequence Number Ordering (Sắp xếp theo số thứ tự)

Mặc dù causality (quan hệ nhân quả) là một khái niệm lý thuyết quan trọng, nhưng việc thực sự theo dõi tất cả các causal dependency (phụ thuộc nhân quả) có thể trở nên không thực tế. Trong nhiều ứng dụng, client đọc rất nhiều dữ liệu trước khi ghi một thứ gì đó, và khi đó không rõ liệu thao tác ghi có phụ thuộc nhân quả vào tất cả hay chỉ một số các thao tác đọc trước đó. Việc theo dõi tường minh tất cả dữ liệu đã được đọc sẽ đồng nghĩa với một overhead (chi phí phụ trội) lớn.

Tuy nhiên, có một cách tốt hơn: chúng ta có thể dùng sequence number (số thứ tự) hoặc timestamp (dấu thời gian) để sắp xếp thứ tự các sự kiện. Một timestamp không nhất thiết phải đến từ time-of-day clock (đồng hồ thời gian thực trong ngày) (hay physical clock — đồng hồ vật lý, vốn có nhiều vấn đề, như đã thảo luận trong "Unreliable Clocks" ở trang 287). Thay vào đó, nó có thể đến từ một logical clock (đồng hồ logic), đây là một thuật toán để sinh ra một chuỗi các con số nhằm định danh các thao tác, thường sử dụng các counter (bộ đếm) được tăng lên cho mỗi thao tác.

Những sequence number hoặc timestamp như vậy có kích thước nhỏ gọn (chỉ vài byte), và chúng cung cấp một total order (thứ tự toàn phần): nghĩa là, mọi thao tác đều có một sequence number duy nhất, và bạn luôn có thể so sánh hai sequence number để xác định cái nào lớn hơn (tức là, thao tác nào đã xảy ra muộn hơn).

Cụ thể, chúng ta có thể tạo ra các sequence number trong một total order nhất quán với causality:[vii] chúng ta hứa rằng nếu thao tác A xảy ra trước B theo quan hệ nhân quả (causally happened before), thì A xuất hiện trước B trong total order (A có sequence number nhỏ hơn B). Các thao tác concurrent (đồng thời) có thể được sắp xếp một cách tùy ý. Một total order như vậy nắm bắt được tất cả thông tin causality, nhưng cũng áp đặt nhiều sự sắp xếp hơn mức mà causality đòi hỏi một cách chặt chẽ.

Trong một database với single-leader replication (nhân bản một leader — xem "Leaders and Followers" ở trang 152), replication log (nhật ký nhân bản) định nghĩa một total order của các thao tác ghi nhất quán với causality. Leader chỉ cần tăng một counter cho mỗi thao tác, và do đó gán một sequence number tăng đơn điệu (monotonically increasing) cho mỗi thao tác trong replication log. Nếu một follower áp dụng các thao tác ghi theo đúng thứ tự chúng xuất hiện trong replication log, thì trạng thái của follower luôn nhất quán về mặt nhân quả (causally consistent) (ngay cả khi nó đang bị tụt lại phía sau leader).

#### Noncausal sequence number generators (Bộ sinh số thứ tự không nhân quả)

Nếu không có một single leader (có lẽ vì bạn đang dùng database multi-leader hoặc leaderless, hoặc vì database được partition — phân mảnh), thì việc làm thế nào để sinh ra các sequence number cho các thao tác trở nên kém rõ ràng hơn. Trong thực tế, nhiều phương pháp khác nhau được sử dụng:

- Mỗi node có thể tự sinh ra tập hợp sequence number độc lập của riêng nó. Ví dụ, nếu bạn có hai node, một node có thể chỉ sinh ra các số lẻ và node kia chỉ sinh ra các số chẵn. Một cách tổng quát, bạn có thể dành riêng một số bit trong biểu diễn nhị phân của sequence number để chứa một định danh node duy nhất (unique node identifier), và điều này sẽ đảm bảo rằng hai node khác nhau không bao giờ có thể sinh ra cùng một sequence number.

- Bạn có thể gắn một timestamp từ time-of-day clock (physical clock) vào mỗi thao tác [55]. Các timestamp như vậy không tuần tự, nhưng nếu chúng có độ phân giải đủ cao, chúng có thể đủ để sắp xếp thứ tự toàn phần (totally order) các thao tác. Thực tế này được sử dụng trong phương pháp giải quyết xung đột last write wins (ghi sau thắng — xem "Timestamps for ordering events" ở trang 291).

- Bạn có thể cấp phát trước (preallocate) các khối sequence number. Ví dụ, node A có thể chiếm khối sequence number từ 1 đến 1.000, và node B có thể chiếm khối từ 1.001 đến 2.000. Khi đó mỗi node có thể độc lập gán các sequence number từ khối của nó, và cấp phát một khối mới khi nguồn cung sequence number của nó bắt đầu cạn dần.

Cả ba lựa chọn này đều có hiệu năng tốt hơn và có khả năng mở rộng (scalable) tốt hơn so với việc đẩy tất cả các thao tác qua một single leader làm nhiệm vụ tăng một counter. Chúng sinh ra một sequence number duy nhất, tăng dần một cách xấp xỉ cho mỗi thao tác. Tuy nhiên, tất cả chúng đều có một vấn đề: các sequence number mà chúng sinh ra không nhất quán với causality.

Các vấn đề về causality nảy sinh bởi vì các bộ sinh sequence number này không nắm bắt chính xác thứ tự của các thao tác qua các node khác nhau:

- Mỗi node có thể xử lý một số lượng thao tác khác nhau trong mỗi giây. Do đó, nếu một node sinh ra các số chẵn và node kia sinh ra các số lẻ, thì counter cho các số chẵn có thể tụt lại phía sau counter cho các số lẻ, hoặc ngược lại. Nếu bạn có một thao tác mang số lẻ và một thao tác mang số chẵn, bạn không thể nói chính xác cái nào đã xảy ra trước về mặt nhân quả.

- Các timestamp từ physical clock chịu ảnh hưởng của clock skew (lệch đồng hồ), điều này có thể khiến chúng không nhất quán với causality. Ví dụ, xem Figure 8-3, hình này cho thấy một kịch bản trong đó một thao tác xảy ra muộn hơn về mặt nhân quả lại thực sự được gán một timestamp nhỏ hơn.[viii]

- Trong trường hợp của block allocator (bộ cấp phát khối), một thao tác có thể được gán một sequence number trong khoảng từ 1.001 đến 2.000, và một thao tác xảy ra muộn hơn về mặt nhân quả lại có thể được gán một số trong khoảng từ 1 đến 1.000. Ở đây, một lần nữa, sequence number không nhất quán với causality.

#### Lamport timestamps (Dấu thời gian Lamport)

Mặc dù ba bộ sinh sequence number vừa mô tả là không nhất quán với causality, nhưng thực ra có một phương pháp đơn giản để sinh ra các sequence number nhất quán với causality. Nó được gọi là Lamport timestamp (dấu thời gian Lamport), được đề xuất vào năm 1978 bởi Leslie Lamport [56], trong một bài báo mà ngày nay là một trong những bài báo được trích dẫn nhiều nhất trong lĩnh vực distributed systems (hệ thống phân tán).

Cách sử dụng Lamport timestamp được minh họa trong Figure 9-8. Mỗi node có một định danh duy nhất, và mỗi node giữ một counter đếm số lượng thao tác mà nó đã xử lý. Lamport timestamp khi đó đơn giản là một cặp (counter, node ID). Hai node đôi khi có thể có cùng một giá trị counter, nhưng bằng cách đưa node ID vào trong timestamp, mỗi timestamp được làm cho trở nên duy nhất.

_(Hình 9-8: Sơ đồ timeline cho ba node và hai client. Mỗi thao tác được gắn nhãn cặp (counter, node ID). Client A nhận giá trị counter 5 từ node 2, rồi mang giá trị tối đa 5 đó sang node 1; counter của node 1 vốn chỉ là 1 nên được đẩy ngay lên 5, khiến thao tác kế tiếp có counter là 6 — minh họa cách maximum counter được mang theo cùng các request/response để giữ thứ tự nhất quán với causality.)_

**Figure 9-8. Lamport timestamp cung cấp một total ordering nhất quán với causality.**

Một Lamport timestamp không có mối liên hệ nào với một physical time-of-day clock, nhưng nó cung cấp total ordering: nếu bạn có hai timestamp, cái có giá trị counter lớn hơn là timestamp lớn hơn; nếu các giá trị counter bằng nhau, thì cái có node ID lớn hơn là timestamp lớn hơn.

Cho đến đây, mô tả này về cơ bản giống hệt với các counter chẵn/lẻ đã được mô tả trong phần trước. Ý tưởng then chốt về Lamport timestamp, điều khiến chúng nhất quán với causality, là như sau: mỗi node và mỗi client theo dõi giá trị counter lớn nhất mà nó đã thấy cho đến lúc này, và đính kèm giá trị lớn nhất đó vào mỗi request. Khi một node nhận được một request hoặc response với một giá trị counter lớn nhất lớn hơn giá trị counter của chính nó, nó lập tức tăng counter của chính nó lên đến giá trị lớn nhất đó.

Điều này được thể hiện trong Figure 9-8, trong đó client A nhận một giá trị counter là 5 từ node 2, và sau đó gửi giá trị lớn nhất 5 đó tới node 1. Tại thời điểm đó, counter của node 1 mới chỉ là 1, nhưng nó được đẩy ngay về phía trước lên 5, nên thao tác tiếp theo có giá trị counter đã được tăng lên là 6.

Miễn là giá trị counter lớn nhất được mang theo cùng với mỗi thao tác, cơ chế này đảm bảo rằng thứ tự (ordering) từ các Lamport timestamp là nhất quán với causality, bởi vì mỗi causal dependency đều dẫn đến một timestamp tăng lên.

Lamport timestamp đôi khi bị nhầm lẫn với version vector (vector phiên bản), thứ mà chúng ta đã thấy trong "Detecting Concurrent Writes" ở trang 184. Mặc dù có một số điểm tương đồng, nhưng chúng có mục đích khác nhau: version vector có thể phân biệt được liệu hai thao tác là concurrent (đồng thời) hay liệu cái này có phụ thuộc nhân quả vào cái kia, trong khi Lamport timestamp luôn luôn áp đặt một total ordering. Từ total ordering của các Lamport timestamp, bạn không thể biết liệu hai thao tác là concurrent hay liệu chúng có phụ thuộc nhân quả với nhau. Lợi thế của Lamport timestamp so với version vector là chúng nhỏ gọn hơn.

#### Timestamp ordering is not sufficient (Sắp xếp theo timestamp là chưa đủ)

Mặc dù Lamport timestamp định nghĩa một total order của các thao tác nhất quán với causality, nhưng chúng vẫn chưa hoàn toàn đủ để giải quyết nhiều bài toán phổ biến trong distributed systems.

Ví dụ, hãy xét một hệ thống cần đảm bảo rằng một username (tên đăng nhập) định danh duy nhất một tài khoản người dùng. Nếu hai người dùng đồng thời cố gắng tạo một tài khoản với cùng một username, thì một trong hai sẽ thành công và người kia sẽ thất bại. (Chúng ta đã đề cập đến bài toán này trước đây trong "The leader and the lock" ở trang 301.)

Thoạt nhìn, có vẻ như một total ordering của các thao tác (ví dụ, sử dụng Lamport timestamp) là đủ để giải quyết bài toán này: nếu hai tài khoản với cùng một username được tạo, hãy chọn cái có timestamp nhỏ hơn làm bên thắng cuộc (người đã giành được username trước), và để cho cái có timestamp lớn hơn thất bại. Vì các timestamp được sắp xếp toàn phần, phép so sánh này luôn hợp lệ.

Cách tiếp cận này hiệu quả cho việc xác định bên thắng cuộc sau khi sự việc đã xảy ra (after the fact): một khi bạn đã thu thập tất cả các thao tác tạo username trong hệ thống, bạn có thể so sánh các timestamp của chúng. Tuy nhiên, nó chưa đủ khi một node vừa nhận được một request từ một người dùng để tạo một username, và cần phải quyết định ngay bây giờ liệu request đó nên thành công hay thất bại. Tại thời điểm đó, node không biết liệu có một node khác đang đồng thời trong quá trình tạo một tài khoản với cùng username hay không, và node khác đó có thể gán timestamp nào cho thao tác.

Để chắc chắn rằng không có node nào khác đang trong quá trình đồng thời tạo một tài khoản với cùng username và một timestamp nhỏ hơn, bạn sẽ phải kiểm tra với mọi node khác để xem nó đang làm gì [56]. Nếu một trong các node khác đã hỏng (failed) hoặc không thể liên lạc được do một sự cố mạng, thì hệ thống này sẽ bị đình trệ hoàn toàn (grind to a halt). Đây không phải là loại hệ thống fault-tolerant (chịu lỗi) mà chúng ta cần.

Vấn đề ở đây là total order của các thao tác chỉ xuất hiện sau khi bạn đã thu thập tất cả các thao tác. Nếu một node khác đã sinh ra một số thao tác, nhưng bạn chưa biết chúng là gì, thì bạn không thể xây dựng thứ tự cuối cùng (final ordering) của các thao tác: các thao tác chưa biết từ node kia có thể cần được chèn vào những vị trí khác nhau trong total order.

Để kết luận: nhằm hiện thực một thứ gì đó như một uniqueness constraint (ràng buộc tính duy nhất) cho username, chỉ có một total ordering của các thao tác là chưa đủ — bạn còn cần biết khi nào thứ tự đó được hoàn tất (finalized). Nếu bạn có một thao tác để tạo một username, và bạn chắc chắn rằng không có node nào khác có thể chèn một yêu cầu giành cùng username đó vào phía trước thao tác của bạn trong total order, thì bạn có thể an toàn tuyên bố thao tác đó là thành công.

Ý tưởng về việc biết khi nào total order của bạn được hoàn tất này được nắm bắt trong chủ đề total order broadcast (truyền phát theo thứ tự toàn phần).

[^vii]: Một total order không nhất quán với causality thì dễ tạo, nhưng không hữu ích lắm. Ví dụ, bạn có thể sinh ra một UUID ngẫu nhiên cho mỗi thao tác, và so sánh các UUID theo thứ tự từ điển (lexicographically) để định nghĩa total ordering của các thao tác. Đây là một total order hợp lệ, nhưng các UUID ngẫu nhiên không cho bạn biết gì về việc thao tác nào thực sự đã xảy ra trước, hay liệu các thao tác có phải là concurrent hay không.

[^viii]: Có thể làm cho các timestamp của physical clock trở nên nhất quán với causality: trong "Synchronized clocks for global snapshots" ở trang 294, chúng ta đã thảo luận về Spanner của Google, hệ thống này ước lượng clock skew kỳ vọng và chờ hết khoảng bất định (uncertainty interval) trước khi commit một thao tác ghi. Phương pháp này đảm bảo rằng một transaction xảy ra muộn hơn về mặt nhân quả sẽ được gán một timestamp lớn hơn. Tuy nhiên, hầu hết các đồng hồ không thể cung cấp metric về độ bất định cần thiết đó.


### Total Order Broadcast (Phát quảng bá theo thứ tự toàn phần)

Nếu chương trình của bạn chỉ chạy trên một lõi CPU duy nhất, việc định nghĩa một thứ tự toàn phần (total ordering) cho các thao tác rất dễ dàng: nó chỉ đơn giản là thứ tự mà chúng được CPU thực thi. Tuy nhiên, trong một hệ thống phân tán, việc làm cho tất cả các node đồng thuận về cùng một thứ tự toàn phần của các thao tác lại là chuyện khó khăn. Trong phần trước, chúng ta đã bàn về việc sắp xếp thứ tự bằng timestamp (dấu thời gian) hoặc sequence number (số thứ tự), nhưng nhận thấy rằng nó không mạnh bằng single-leader replication (sao chép một-leader) (nếu bạn dùng việc sắp xếp theo timestamp để hiện thực một ràng buộc duy nhất - uniqueness constraint - thì bạn không thể chịu đựng được bất kỳ lỗi nào).

Như đã thảo luận, single-leader replication xác định một thứ tự toàn phần của các thao tác bằng cách chọn một node làm leader và sắp tuần tự tất cả các thao tác trên một lõi CPU duy nhất ở trên leader đó. Khi đó thách thức là làm thế nào để mở rộng (scale) hệ thống nếu thông lượng (throughput) lớn hơn mức mà một leader đơn lẻ có thể xử lý, và đồng thời làm thế nào để xử lý failover (chuyển đổi dự phòng) nếu leader gặp sự cố (xem mục “Handling Node Outages” ở trang 156). Trong tài liệu về hệ thống phân tán, vấn đề này được gọi là total order broadcast (phát quảng bá theo thứ tự toàn phần) hoặc atomic broadcast (phát quảng bá nguyên tử) [25, 57, 58].[^ix]

> **Phạm vi của bảo đảm về thứ tự (Scope of ordering guarantee)**
>
> Các cơ sở dữ liệu được phân vùng (partitioned) với một leader cho mỗi phân vùng (partition) thường chỉ duy trì thứ tự theo từng phân vùng, điều đó có nghĩa là chúng không thể cung cấp các bảo đảm về consistency (tính nhất quán) (ví dụ: ảnh chụp nhất quán - consistent snapshots, tham chiếu khóa ngoại - foreign key references) trên nhiều phân vùng khác nhau. Việc sắp xếp thứ tự toàn phần trên tất cả các phân vùng là khả thi, nhưng đòi hỏi sự phối hợp (coordination) bổ sung [59].

Total order broadcast thường được mô tả như một giao thức để trao đổi các thông điệp (message) giữa các node. Một cách không chính thức, nó yêu cầu hai thuộc tính an toàn (safety properties) phải luôn được thỏa mãn:

*Giao nhận đáng tin cậy (Reliable delivery)*

Không có thông điệp nào bị mất: nếu một thông điệp được giao đến một node, thì nó cũng được giao đến tất cả các node.

*Giao nhận theo thứ tự toàn phần (Totally ordered delivery)*

Các thông điệp được giao đến mọi node theo cùng một thứ tự.

Một thuật toán đúng đắn cho total order broadcast phải đảm bảo rằng các thuộc tính về độ tin cậy (reliability) và thứ tự (ordering) luôn được thỏa mãn, ngay cả khi một node hoặc mạng bị lỗi. Tất nhiên, các thông điệp sẽ không được giao trong khi mạng bị gián đoạn, nhưng một thuật toán có thể tiếp tục thử lại để các thông điệp được chuyển qua khi mạng cuối cùng được khôi phục (và khi đó chúng vẫn phải được giao theo đúng thứ tự).

[^ix]: Thuật ngữ *atomic broadcast* là cách gọi truyền thống, nhưng nó rất dễ gây nhầm lẫn vì không nhất quán với các cách dùng khác của từ *atomic* (nguyên tử): nó không liên quan gì đến tính atomicity (tính nguyên tử) trong các giao dịch ACID và chỉ liên quan gián tiếp đến các thao tác nguyên tử (atomic operations, theo nghĩa lập trình đa luồng) hoặc các thanh ghi nguyên tử (atomic registers, tức là linearizable storage). Thuật ngữ *total order multicast* (phát đa hướng theo thứ tự toàn phần) là một từ đồng nghĩa khác.

#### Sử dụng total order broadcast

Các dịch vụ consensus (đồng thuận) như ZooKeeper và etcd thực ra đều hiện thực total order broadcast. Sự thật này là một gợi ý cho thấy có một mối liên hệ chặt chẽ giữa total order broadcast và consensus, điều mà chúng ta sẽ khám phá ở phần sau của chương này.

Total order broadcast chính xác là thứ bạn cần cho việc sao chép cơ sở dữ liệu (database replication): nếu mỗi thông điệp đại diện cho một thao tác ghi (write) vào cơ sở dữ liệu, và mỗi bản sao (replica) xử lý cùng các thao tác ghi theo cùng một thứ tự, thì các bản sao sẽ luôn nhất quán với nhau (bỏ qua bất kỳ độ trễ sao chép - replication lag - tạm thời nào). Nguyên lý này được gọi là state machine replication (sao chép máy trạng thái) [60], và chúng ta sẽ quay lại với nó ở Chương 11.

Tương tự, total order broadcast có thể được dùng để hiện thực các giao dịch khả tuần tự hóa (serializable transactions): như đã thảo luận ở mục “Actual Serial Execution” ở trang 252, nếu mỗi thông điệp đại diện cho một giao dịch có tính tất định (deterministic transaction) được thực thi dưới dạng một stored procedure (thủ tục lưu trữ), và nếu mỗi node xử lý các thông điệp đó theo cùng một thứ tự, thì các phân vùng và các bản sao của cơ sở dữ liệu được giữ nhất quán với nhau [61].

Một khía cạnh quan trọng của total order broadcast là thứ tự được cố định tại thời điểm các thông điệp được giao: một node không được phép chèn ngược (retroactively insert) một thông điệp vào một vị trí sớm hơn trong thứ tự nếu các thông điệp tiếp theo đã được giao rồi. Sự thật này làm cho total order broadcast mạnh hơn so với việc sắp xếp theo timestamp.

Một cách nhìn khác về total order broadcast là nó là một cách để tạo ra một log (nhật ký) (như một replication log - nhật ký sao chép, transaction log - nhật ký giao dịch, hoặc write-ahead log - nhật ký ghi trước): việc giao một thông điệp giống như việc nối thêm (append) vào log. Vì tất cả các node phải giao cùng các thông điệp theo cùng một thứ tự, nên tất cả các node có thể đọc log và nhìn thấy cùng một chuỗi thông điệp.

Total order broadcast cũng hữu ích cho việc hiện thực một dịch vụ khóa (lock service) cung cấp fencing token (mã hàng rào) (xem mục “Fencing tokens” ở trang 303). Mỗi yêu cầu để giành lấy khóa (acquire the lock) được nối thêm như một thông điệp vào log, và tất cả các thông điệp được đánh số tuần tự theo thứ tự chúng xuất hiện trong log. Số thứ tự này khi đó có thể đóng vai trò là một fencing token, bởi vì nó tăng đơn điệu (monotonically increasing). Trong ZooKeeper, số thứ tự này được gọi là *zxid* [15].

#### Hiện thực linearizable storage bằng total order broadcast

Như được minh họa trong Hình 9-4, trong một hệ thống linearizable (khả tuyến tính hóa) tồn tại một thứ tự toàn phần của các thao tác. Điều đó có nghĩa là linearizability chính là total order broadcast hay không? Không hẳn vậy, nhưng có những mối liên hệ chặt chẽ giữa hai khái niệm này.[^x]

Total order broadcast là bất đồng bộ (asynchronous): các thông điệp được đảm bảo giao một cách đáng tin cậy theo một thứ tự cố định, nhưng không có bảo đảm về *thời điểm* một thông điệp sẽ được giao (vì vậy một bên nhận có thể bị tụt lại phía sau những bên khác). Ngược lại, linearizability là một bảo đảm về tính cập nhật (recency guarantee): một thao tác đọc được đảm bảo nhìn thấy giá trị mới nhất đã được ghi.

Tuy nhiên, nếu bạn có total order broadcast, bạn có thể xây dựng linearizable storage (kho lưu trữ khả tuyến tính hóa) ở trên nó. Ví dụ, bạn có thể đảm bảo rằng các tên người dùng (username) xác định duy nhất các tài khoản người dùng (user account). Hãy hình dung rằng với mỗi tên người dùng khả dĩ, bạn có một linearizable register (thanh ghi khả tuyến tính hóa) với một thao tác compare-and-set (so-sánh-và-đặt) nguyên tử. Mỗi register ban đầu có giá trị *null* (cho biết rằng tên người dùng đó chưa bị chiếm). Khi một người dùng muốn tạo một tên người dùng, bạn thực thi một thao tác compare-and-set trên register dành cho tên người dùng đó, đặt nó thành ID tài khoản người dùng, với điều kiện là giá trị trước đó của register là *null*. Nếu nhiều người dùng cố giành lấy cùng một tên người dùng một cách đồng thời, thì chỉ một trong các thao tác compare-and-set sẽ thành công, bởi vì những thao tác còn lại sẽ nhìn thấy một giá trị khác *null* (nhờ vào linearizability).

Bạn có thể hiện thực một thao tác compare-and-set khả tuyến tính hóa như vậy theo cách sau, bằng cách sử dụng total order broadcast như một log chỉ-nối-thêm (append-only log) [62, 63]:

1. Nối thêm một thông điệp vào log, cho biết một cách tạm thời (tentatively) cái tên người dùng mà bạn muốn giành lấy.
2. Đọc log, và chờ cho thông điệp bạn đã nối thêm được giao trở lại cho bạn.[^xi]
3. Kiểm tra xem có bất kỳ thông điệp nào giành lấy cái tên người dùng mà bạn muốn hay không. Nếu thông điệp đầu tiên cho tên người dùng mong muốn của bạn chính là thông điệp của bạn, thì bạn thành công: bạn có thể commit (xác nhận hoàn tất) việc giành tên người dùng (có lẽ bằng cách nối thêm một thông điệp khác vào log) và báo nhận (acknowledge) điều đó cho client. Nếu thông điệp đầu tiên cho tên người dùng mong muốn của bạn lại đến từ một người dùng khác, thì bạn hủy bỏ (abort) thao tác.

[^x]: Theo nghĩa hình thức (formal sense), một linearizable read-write register (thanh ghi đọc-ghi khả tuyến tính hóa) là một bài toán “dễ hơn”. Total order broadcast tương đương (equivalent) với consensus [67], vốn không có lời giải tất định (deterministic solution) trong mô hình asynchronous crash-stop (bất đồng bộ, dừng-khi-sập) [68], trong khi một linearizable read-write register có thể được hiện thực trong cùng mô hình hệ thống đó [23, 24, 25]. Tuy nhiên, việc hỗ trợ các thao tác nguyên tử như compare-and-set hoặc increment-and-get (tăng-và-lấy) trong một register lại làm cho nó tương đương với consensus [28]. Do đó, các bài toán consensus và linearizable register có liên hệ chặt chẽ với nhau.

[^xi]: Nếu bạn không chờ, mà báo nhận thao tác ghi ngay sau khi nó đã được đưa vào hàng đợi (enqueued), thì bạn sẽ nhận được thứ gì đó tương tự như mô hình nhất quán bộ nhớ (memory consistency model) của các bộ vi xử lý đa lõi x86 [43]. Mô hình đó không phải là linearizable mà cũng không phải sequentially consistent (nhất quán tuần tự).

Bởi vì các mục log (log entry) được giao đến tất cả các node theo cùng một thứ tự, nên nếu có nhiều thao tác ghi đồng thời, tất cả các node sẽ đồng thuận về việc thao tác nào đến trước. Việc chọn thao tác ghi đầu tiên trong số các thao tác ghi xung đột làm bên thắng cuộc và hủy bỏ những thao tác đến sau đảm bảo rằng tất cả các node đều đồng thuận về việc một thao tác ghi đã được commit hay đã bị hủy bỏ (abort). Một cách tiếp cận tương tự có thể được dùng để hiện thực các giao dịch đa-đối-tượng (multi-object transactions) khả tuần tự hóa ở trên một log [62].

Trong khi quy trình này đảm bảo các thao tác ghi khả tuyến tính hóa (linearizable writes), nó lại không đảm bảo các thao tác đọc khả tuyến tính hóa (linearizable reads) — nếu bạn đọc từ một kho lưu trữ được cập nhật một cách bất đồng bộ từ log, dữ liệu có thể bị cũ (stale). (Nói cho chính xác, quy trình được mô tả ở đây cung cấp sequential consistency (nhất quán tuần tự) [47, 64], đôi khi còn được gọi là timeline consistency (nhất quán theo dòng thời gian) [65, 66], một bảo đảm yếu hơn một chút so với linearizability.) Để làm cho các thao tác đọc trở nên khả tuyến tính hóa, có một vài lựa chọn:

* Bạn có thể sắp tuần tự các thao tác đọc thông qua log bằng cách nối thêm một thông điệp, đọc log, và thực hiện thao tác đọc thực sự khi thông điệp được giao trở lại cho bạn. Vị trí của thông điệp trong log do đó xác định thời điểm tại đó thao tác đọc xảy ra. (Các thao tác đọc theo quorum - quorum reads - trong etcd hoạt động phần nào giống như thế này [16].)
* Nếu log cho phép bạn lấy vị trí của thông điệp mới nhất trong log theo một cách khả tuyến tính hóa, bạn có thể truy vấn vị trí đó, chờ cho tất cả các mục cho đến vị trí đó được giao đến bạn, rồi thực hiện thao tác đọc. (Đây là ý tưởng đằng sau thao tác *sync()* của ZooKeeper [15].)
* Bạn có thể thực hiện thao tác đọc của mình từ một bản sao (replica) được cập nhật một cách đồng bộ (synchronously) khi có thao tác ghi, và do đó chắc chắn là dữ liệu mới nhất. (Kỹ thuật này được dùng trong chain replication (sao chép theo chuỗi) [63]; xem thêm mục “Research on Replication” ở trang 155.)

#### Hiện thực total order broadcast bằng linearizable storage

Phần trước đã cho thấy cách xây dựng một thao tác compare-and-set khả tuyến tính hóa từ total order broadcast. Chúng ta cũng có thể đảo ngược lại, giả sử rằng chúng ta có linearizable storage, và cho thấy cách xây dựng total order broadcast từ nó.

Cách dễ nhất là giả sử bạn có một linearizable register lưu trữ một số nguyên (integer) và có một thao tác increment-and-get (tăng-và-lấy) nguyên tử [28]. Hoặc một cách khác, một thao tác compare-and-set nguyên tử cũng có thể làm được việc này.

Thuật toán rất đơn giản: với mỗi thông điệp bạn muốn gửi qua total order broadcast, bạn thực hiện increment-and-get trên số nguyên khả tuyến tính hóa, rồi gắn giá trị mà bạn nhận được từ register làm số thứ tự (sequence number) cho thông điệp. Sau đó bạn có thể gửi thông điệp đến tất cả các node (gửi lại bất kỳ thông điệp nào bị mất), và các bên nhận sẽ giao các thông điệp một cách liên tiếp theo số thứ tự.

Lưu ý rằng không giống như Lamport timestamp (dấu thời gian Lamport), các con số mà bạn nhận được từ việc tăng register khả tuyến tính hóa tạo thành một chuỗi không có khoảng trống (no gaps). Do đó, nếu một node đã giao thông điệp 4 và nhận được một thông điệp đến với số thứ tự là 6, thì nó biết rằng nó phải chờ thông điệp 5 trước khi có thể giao thông điệp 6. Điều này không đúng với Lamport timestamp — thực tế, đây chính là điểm khác biệt mấu chốt giữa total order broadcast và việc sắp xếp theo timestamp.

Việc tạo ra một số nguyên khả tuyến tính hóa với một thao tác increment-and-get nguyên tử có thể khó đến mức nào? Như thường lệ, nếu mọi thứ không bao giờ gặp lỗi, thì điều đó sẽ dễ dàng: bạn chỉ cần giữ nó trong một biến trên một node duy nhất. Vấn đề nằm ở việc xử lý tình huống khi các kết nối mạng đến node đó bị gián đoạn, và việc khôi phục lại giá trị khi node đó gặp sự cố [59]. Nói chung, nếu bạn suy nghĩ đủ kỹ về các bộ sinh số thứ tự khả tuyến tính hóa (linearizable sequence number generators), thì bạn rốt cuộc sẽ luôn kết thúc với một thuật toán consensus.

Điều này không phải là sự trùng hợp ngẫu nhiên: có thể chứng minh được rằng một linearizable compare-and-set (hoặc increment-and-get) register và total order broadcast đều *tương đương* với consensus [28, 67]. Nghĩa là, nếu bạn có thể giải được một trong các bài toán này, bạn có thể biến đổi nó thành một lời giải cho những bài toán còn lại. Đây là một sự thấu hiểu (insight) khá sâu sắc và đáng kinh ngạc!

Đã đến lúc cuối cùng cũng phải đối mặt trực diện với bài toán consensus, điều mà chúng ta sẽ làm trong phần còn lại của chương này.


## Distributed Transactions and Consensus (Giao dịch phân tán và Đồng thuận)

Consensus (đồng thuận) là một trong những vấn đề quan trọng và nền tảng nhất trong tính toán phân tán (distributed computing). Nhìn bề ngoài, nó có vẻ đơn giản: nói một cách không hình thức, mục tiêu chỉ đơn giản là làm cho nhiều node thống nhất với nhau về một điều gì đó. Bạn có thể nghĩ rằng việc này hẳn không quá khó. Tiếc thay, rất nhiều hệ thống hỏng hóc đã được xây dựng dựa trên niềm tin sai lầm rằng vấn đề này dễ giải quyết.

Mặc dù consensus rất quan trọng, phần nói về nó lại xuất hiện ở cuối cuốn sách này, bởi vì chủ đề khá tinh tế, và để thấu hiểu được những điểm tinh tế đó đòi hỏi một số kiến thức tiên quyết. Ngay cả trong cộng đồng nghiên cứu học thuật, sự hiểu biết về consensus cũng chỉ dần dần kết tinh qua nhiều thập kỷ, với nhiều ngộ nhận trên chặng đường ấy. Giờ đây, sau khi đã thảo luận về replication (nhân bản dữ liệu — Chương 5), transactions (giao dịch — Chương 7), system models (mô hình hệ thống — Chương 8), linearizability (tính tuyến tính hóa được), và total order broadcast (phát quảng bá theo thứ tự toàn phần — chương này), cuối cùng chúng ta cũng đã sẵn sàng để giải quyết vấn đề consensus.

Có một số tình huống mà việc các node thống nhất với nhau là quan trọng. Ví dụ:

**Leader election (bầu chọn leader)**

Trong một cơ sở dữ liệu có single-leader replication (nhân bản một leader), tất cả các node cần thống nhất với nhau về việc node nào là leader. Vị trí leader có thể trở nên bị tranh chấp nếu một số node không thể giao tiếp với những node khác do lỗi mạng. Trong trường hợp này, consensus là quan trọng để tránh một sự chuyển đổi dự phòng (failover) tồi tệ, dẫn đến tình huống split brain (não phân tách) trong đó hai node đều tin rằng chính mình mới là leader (xem mục “Handling Node Outages” ở trang 156). Nếu có hai leader, cả hai sẽ đều chấp nhận các thao tác ghi, và dữ liệu của chúng sẽ phân kỳ, dẫn đến tình trạng không nhất quán và mất dữ liệu.

**Atomic commit (commit nguyên tử)**

Trong một cơ sở dữ liệu hỗ trợ các giao dịch trải rộng trên nhiều node hoặc nhiều partition (phân vùng), chúng ta gặp phải vấn đề là một giao dịch có thể thất bại trên một số node nhưng lại thành công trên những node khác. Nếu chúng ta muốn duy trì transaction atomicity (tính nguyên tử của giao dịch — theo nghĩa ACID; xem mục “Atomicity” ở trang 223), chúng ta phải làm cho tất cả các node thống nhất với nhau về kết quả của giao dịch: hoặc tất cả đều abort/roll back (hủy bỏ/quay lui, nếu có bất kỳ điều gì trục trặc) hoặc tất cả đều commit (nếu không có gì trục trặc). Trường hợp này của consensus được gọi là atomic commit problem (vấn đề commit nguyên tử).[^12]

> **The Impossibility of Consensus (Tính bất khả thi của Consensus)**
>
> Có thể bạn đã nghe nói về kết quả FLP [68] — được đặt tên theo các tác giả Fischer, Lynch và Paterson — chứng minh rằng không tồn tại thuật toán nào luôn luôn có thể đạt được consensus nếu có rủi ro một node có thể bị crash (sập). Trong một hệ thống phân tán, chúng ta phải giả định rằng các node có thể bị crash, do đó consensus đáng tin cậy là điều bất khả thi. Vậy mà, ở đây, chúng ta lại đang thảo luận về các thuật toán để đạt được consensus. Chuyện gì đang diễn ra ở đây vậy?
>
> Câu trả lời là kết quả FLP được chứng minh trong asynchronous system model (mô hình hệ thống bất đồng bộ; xem mục “System Model and Reality” ở trang 306), một mô hình rất hạn chế giả định một thuật toán có tính tất định (deterministic) mà không được dùng bất kỳ đồng hồ (clock) hay timeout (thời gian chờ tối đa) nào. Nếu thuật toán được phép sử dụng timeout, hoặc một cách nào đó khác để nhận diện các node bị nghi là đã crash (ngay cả khi sự nghi ngờ đôi lúc sai), thì consensus trở nên có thể giải được [67]. Thậm chí chỉ cần cho phép thuật toán sử dụng các con số ngẫu nhiên cũng đủ để né tránh kết quả bất khả thi này [69].
>
> Như vậy, mặc dù kết quả FLP về tính bất khả thi của consensus có tầm quan trọng lý thuyết rất lớn, nhưng trên thực tế các hệ thống phân tán thường vẫn có thể đạt được consensus.

Trong phần này, trước tiên chúng ta sẽ xem xét vấn đề atomic commit một cách chi tiết hơn. Cụ thể, chúng ta sẽ thảo luận về thuật toán two-phase commit (2PC — commit hai pha), vốn là cách phổ biến nhất để giải quyết atomic commit và được hiện thực trong nhiều cơ sở dữ liệu, hệ thống nhắn tin (messaging systems), và máy chủ ứng dụng (application servers). Hóa ra 2PC là một loại thuật toán consensus — nhưng không phải là một thuật toán tốt cho lắm [70, 71].

Bằng cách học hỏi từ 2PC, sau đó chúng ta sẽ dần tiến tới những thuật toán consensus tốt hơn, chẳng hạn như các thuật toán được dùng trong ZooKeeper (Zab) và etcd (Raft).

[^12]: Atomic commit được hình thức hóa hơi khác so với consensus: một giao dịch nguyên tử (atomic transaction) chỉ có thể commit nếu tất cả các bên tham gia (participants) đều bỏ phiếu commit, và phải abort nếu bất kỳ bên tham gia nào cần phải abort. Consensus thì được phép quyết định trên bất kỳ giá trị nào do một trong các bên tham gia đề xuất. Tuy nhiên, atomic commit và consensus có thể quy giản (reducible) về nhau [70, 71]. Nonblocking atomic commit (commit nguyên tử không khóa chặn) thì khó hơn consensus — xem mục “Three-phase commit” ở trang 359.

### Atomic Commit and Two-Phase Commit (2PC) (Commit nguyên tử và Commit hai pha)

Trong Chương 7, chúng ta đã học rằng mục đích của transaction atomicity (tính nguyên tử của giao dịch) là cung cấp ngữ nghĩa (semantics) đơn giản trong trường hợp có điều gì đó trục trặc giữa chừng khi đang thực hiện nhiều thao tác ghi. Kết quả của một giao dịch hoặc là một commit thành công, trong trường hợp đó tất cả các thao tác ghi của giao dịch được làm cho bền vững (durable), hoặc là một abort, trong trường hợp đó tất cả các thao tác ghi của giao dịch được roll back (quay lui — tức là bị hoàn tác hoặc loại bỏ).

Atomicity ngăn các giao dịch thất bại làm vương vãi trong cơ sở dữ liệu những kết quả dở dang và trạng thái cập nhật nửa vời. Điều này đặc biệt quan trọng đối với các giao dịch nhiều đối tượng (multi-object transactions; xem mục “Single-Object and Multi-Object Operations” ở trang 228) và các cơ sở dữ liệu duy trì secondary index (chỉ mục thứ cấp). Mỗi secondary index là một cấu trúc dữ liệu riêng biệt, tách khỏi dữ liệu chính (primary data) — do đó, nếu bạn sửa đổi một số dữ liệu, thay đổi tương ứng cũng cần được thực hiện trong secondary index. Atomicity đảm bảo rằng secondary index luôn nhất quán với dữ liệu chính (nếu chỉ mục trở nên không nhất quán với dữ liệu chính, nó sẽ chẳng còn hữu dụng mấy).

#### From single-node to distributed atomic commit (Từ commit nguyên tử trên một node đến commit nguyên tử phân tán)

Đối với các giao dịch thực thi trên một node cơ sở dữ liệu duy nhất, atomicity thường được hiện thực bởi storage engine (bộ máy lưu trữ). Khi client yêu cầu node cơ sở dữ liệu commit giao dịch, cơ sở dữ liệu làm cho các thao tác ghi của giao dịch trở nên bền vững (thường là trong một write-ahead log — nhật ký ghi trước; xem mục “Making B-trees reliable” ở trang 82) rồi sau đó nối thêm (append) một bản ghi commit (commit record) vào nhật ký trên đĩa. Nếu cơ sở dữ liệu bị crash giữa chừng quá trình này, giao dịch sẽ được khôi phục từ nhật ký khi node khởi động lại: nếu bản ghi commit đã được ghi thành công xuống đĩa trước khi crash, giao dịch được coi là đã commit; nếu không, mọi thao tác ghi từ giao dịch đó sẽ bị roll back.

Như vậy, trên một node đơn lẻ, việc commit giao dịch phụ thuộc một cách then chốt vào thứ tự mà dữ liệu được ghi bền vững xuống đĩa: trước hết là dữ liệu, rồi sau đó mới đến bản ghi commit [72]. Khoảnh khắc quyết định mấu chốt cho việc giao dịch sẽ commit hay abort chính là khoảnh khắc đĩa ghi xong bản ghi commit: trước khoảnh khắc đó, vẫn còn có thể abort (do crash), nhưng sau khoảnh khắc đó, giao dịch coi như đã được commit (ngay cả khi cơ sở dữ liệu bị crash). Như vậy, chính một thiết bị đơn lẻ (bộ điều khiển của một ổ đĩa cụ thể, gắn vào một node cụ thể) là cái làm cho commit có tính nguyên tử.

Tuy nhiên, sẽ thế nào nếu có nhiều node cùng tham gia vào một giao dịch? Chẳng hạn, có thể bạn có một giao dịch nhiều đối tượng trong một cơ sở dữ liệu được phân vùng, hoặc một secondary index được phân vùng theo term (term-partitioned secondary index — trong đó mục chỉ mục có thể nằm trên một node khác với node chứa dữ liệu chính; xem mục “Partitioning and Secondary Indexes” ở trang 206). Hầu hết các kho dữ liệu phân tán “NoSQL” không hỗ trợ kiểu giao dịch phân tán như vậy, nhưng nhiều hệ thống quan hệ theo dạng cụm (clustered relational systems) thì có (xem mục “Distributed Transactions in Practice” ở trang 360). Trong những trường hợp này, sẽ không đủ nếu chỉ đơn giản gửi một yêu cầu commit tới tất cả các node và commit giao dịch một cách độc lập trên từng node. Làm như vậy, rất dễ xảy ra trường hợp commit thành công trên một số node và thất bại trên những node khác, điều này sẽ vi phạm bảo đảm atomicity:

- Một số node có thể phát hiện vi phạm ràng buộc (constraint violation) hoặc xung đột (conflict), khiến việc abort trở nên cần thiết, trong khi những node khác lại commit thành công.
- Một số yêu cầu commit có thể bị thất lạc trong mạng, cuối cùng dẫn đến abort do timeout, trong khi những yêu cầu commit khác lại đến được nơi nhận.
- Một số node có thể bị crash trước khi bản ghi commit được ghi xong và roll back khi khôi phục, trong khi những node khác lại commit thành công.

Nếu một số node commit giao dịch nhưng những node khác lại abort nó, thì các node trở nên không nhất quán với nhau (như trong Hình 7-3). Và một khi một giao dịch đã được commit trên một node, nó không thể bị rút lại nữa nếu sau này hóa ra nó đã bị abort trên một node khác. Vì lý do này, một node chỉ được phép commit khi nó chắc chắn rằng tất cả các node khác trong giao dịch cũng sẽ commit.

Một transaction commit phải là điều không thể thu hồi (irrevocable) — bạn không được phép đổi ý và abort một giao dịch một cách hồi tố (retroactively) sau khi nó đã được commit. Lý do của quy tắc này là: một khi dữ liệu đã được commit, nó trở nên hiển thị (visible) đối với các giao dịch khác, và do đó các client khác có thể bắt đầu dựa vào dữ liệu đó; nguyên tắc này tạo thành nền tảng của read committed isolation (mức cô lập đọc-đã-commit), được thảo luận trong mục “Read Committed” ở trang 234. Nếu một giao dịch được phép abort sau khi đã commit, thì bất kỳ giao dịch nào đã đọc dữ liệu đã-commit đó sẽ dựa trên một dữ liệu mà sau đó được tuyên bố một cách hồi tố là chưa từng tồn tại — vậy nên những giao dịch đó cũng sẽ phải bị hoàn tác (revert) theo.

(Có thể xảy ra việc các hệ quả của một giao dịch đã commit về sau bị hoàn tác bởi một giao dịch khác mang tính bù trừ (compensating transaction) [73, 74]. Tuy nhiên, từ góc nhìn của cơ sở dữ liệu, đây là một giao dịch riêng biệt, và do đó mọi yêu cầu về tính đúng đắn xuyên-giao-dịch (cross-transaction correctness) là vấn đề của tầng ứng dụng.)


#### Giới thiệu về two-phase commit (two-phase commit — commit hai pha)

Two-phase commit là một thuật toán để đạt được atomic transaction commit (commit giao dịch một cách nguyên tử) trên nhiều node — tức là, để đảm bảo rằng hoặc tất cả các node đều commit hoặc tất cả các node đều abort. Đây là một thuật toán kinh điển trong các cơ sở dữ liệu phân tán [13, 35, 75]. 2PC được sử dụng nội bộ trong một số cơ sở dữ liệu và cũng được cung cấp cho các ứng dụng dưới dạng XA transaction (giao dịch XA) [76, 77] (chẳng hạn được hỗ trợ bởi Java Transaction API) hoặc thông qua WS-AtomicTransaction cho các dịch vụ web SOAP [78, 79].

Luồng cơ bản của 2PC được minh họa trong Figure 9-9. Thay vì một yêu cầu commit duy nhất, như với một giao dịch trên một node đơn lẻ, quá trình commit/abort trong 2PC được chia thành hai pha (do đó mới có tên gọi này).

_(Hình 9-9: Một lần thực thi thành công của two-phase commit (2PC) — coordinator gửi yêu cầu prepare tới các participant, nhận lại các phản hồi "yes", rồi gửi yêu cầu commit và nhận lại các xác nhận "OK".)_

**Figure 9-9. Một lần thực thi thành công của two-phase commit (2PC).**

> **Đừng nhầm lẫn giữa 2PC và 2PL**
>
> Two-phase commit (2PC) và two-phase locking (xem mục "Two-Phase Locking (2PL)" ở trang 257) là hai thứ rất khác nhau. 2PC cung cấp atomic commit trong một cơ sở dữ liệu phân tán, trong khi 2PL cung cấp serializable isolation (mức cô lập có thể tuần tự hóa). Để tránh nhầm lẫn, tốt nhất là hãy coi chúng như những khái niệm hoàn toàn tách biệt và bỏ qua sự tương đồng đáng tiếc trong tên gọi của chúng.

2PC sử dụng một thành phần mới mà thông thường không xuất hiện trong các giao dịch trên một node đơn lẻ: một coordinator (điều phối viên, còn được gọi là transaction manager — trình quản lý giao dịch). Coordinator thường được triển khai dưới dạng một thư viện bên trong chính tiến trình ứng dụng đang yêu cầu giao dịch (ví dụ, được nhúng trong một Java EE container), nhưng nó cũng có thể là một tiến trình hoặc dịch vụ riêng biệt. Ví dụ về các coordinator như vậy bao gồm Narayana, JOTM, BTM, hoặc MSDTC.

Một giao dịch 2PC bắt đầu với việc ứng dụng đọc và ghi dữ liệu trên nhiều node cơ sở dữ liệu, như bình thường. Chúng ta gọi các node cơ sở dữ liệu này là các participant (bên tham gia) trong giao dịch. Khi ứng dụng đã sẵn sàng để commit, coordinator bắt đầu pha 1: nó gửi một yêu cầu prepare (chuẩn bị) đến từng node, hỏi xem chúng có thể commit hay không. Sau đó coordinator theo dõi các phản hồi từ các participant:

- Nếu tất cả các participant đều trả lời "yes", cho biết chúng đã sẵn sàng để commit, thì coordinator sẽ gửi đi một yêu cầu commit trong pha 2, và việc commit thực sự diễn ra.
- Nếu bất kỳ participant nào trả lời "no", coordinator sẽ gửi một yêu cầu abort đến tất cả các node trong pha 2.

Quá trình này phần nào giống với nghi lễ kết hôn truyền thống trong các nền văn hóa phương Tây: vị mục sư hỏi cô dâu và chú rể từng người một xem mỗi người có muốn kết hôn với người kia không, và thường nhận được câu trả lời "I do" (Tôi đồng ý) từ cả hai. Sau khi nhận được cả hai lời đồng ý, vị mục sư tuyên bố cặp đôi là vợ chồng: giao dịch được commit, và sự kiện hạnh phúc đó được loan báo tới tất cả những người tham dự. Nếu hoặc cô dâu hoặc chú rể không nói "yes", buổi lễ bị hủy bỏ (aborted) [73].

#### Một hệ thống của những lời hứa

Từ mô tả ngắn gọn này, có thể chưa rõ tại sao two-phase commit lại đảm bảo tính nguyên tử (atomicity), trong khi one-phase commit (commit một pha) trên nhiều node thì không. Chắc chắn là các yêu cầu prepare và commit cũng có thể bị mất dễ dàng như nhau trong trường hợp hai pha. Vậy điều gì làm cho 2PC khác biệt?

Để hiểu tại sao nó hoạt động, chúng ta phải phân tích quá trình này chi tiết hơn một chút:

1. Khi ứng dụng muốn bắt đầu một giao dịch phân tán, nó yêu cầu một transaction ID (mã giao dịch) từ coordinator. Transaction ID này là duy nhất trên phạm vi toàn cục (globally unique).
2. Ứng dụng bắt đầu một giao dịch trên một node đơn lẻ tại mỗi participant, và gắn transaction ID duy nhất toàn cục đó vào giao dịch trên node đơn lẻ. Tất cả các thao tác đọc và ghi đều được thực hiện trong một trong các giao dịch trên node đơn lẻ này. Nếu có bất kỳ điều gì sai sót ở giai đoạn này (ví dụ, một node bị crash hoặc một yêu cầu bị timeout), coordinator hoặc bất kỳ participant nào cũng có thể abort.
3. Khi ứng dụng đã sẵn sàng để commit, coordinator gửi một yêu cầu prepare tới tất cả các participant, được gắn nhãn với transaction ID toàn cục. Nếu bất kỳ yêu cầu nào trong số này thất bại hoặc bị timeout, coordinator sẽ gửi một yêu cầu abort cho transaction ID đó tới tất cả các participant.
4. Khi một participant nhận được yêu cầu prepare, nó đảm bảo rằng nó chắc chắn có thể commit giao dịch trong mọi tình huống. Điều này bao gồm việc ghi tất cả dữ liệu giao dịch xuống đĩa (một sự cố crash, mất điện, hoặc hết dung lượng đĩa không phải là một lý do chấp nhận được để từ chối commit về sau), và kiểm tra xem có bất kỳ xung đột hoặc vi phạm ràng buộc (constraint violation) nào không. Bằng cách trả lời "yes" cho coordinator, node hứa hẹn rằng nó sẽ commit giao dịch mà không gặp lỗi nếu được yêu cầu. Nói cách khác, participant từ bỏ quyền abort giao dịch, nhưng vẫn chưa thực sự commit nó.
5. Khi coordinator đã nhận được phản hồi cho tất cả các yêu cầu prepare, nó đưa ra một quyết định dứt khoát về việc có nên commit hay abort giao dịch hay không (chỉ commit nếu tất cả các participant đều bỏ phiếu "yes"). Coordinator phải ghi quyết định đó vào transaction log (nhật ký giao dịch) của nó trên đĩa, để nó biết được nó đã quyết định theo hướng nào trong trường hợp sau đó nó bị crash. Điều này được gọi là commit point (điểm commit).
6. Một khi quyết định của coordinator đã được ghi xuống đĩa, yêu cầu commit hoặc abort sẽ được gửi tới tất cả các participant. Nếu yêu cầu này thất bại hoặc bị timeout, coordinator phải thử lại mãi mãi cho đến khi thành công. Không còn đường lui nào nữa: nếu quyết định là commit, thì quyết định đó phải được thực thi, bất kể phải thử lại bao nhiêu lần. Nếu một participant đã bị crash trong khoảng thời gian đó, giao dịch sẽ được commit khi nó phục hồi — vì participant đã bỏ phiếu "yes", nó không thể từ chối commit khi nó phục hồi.

Như vậy, giao thức này chứa hai "điểm không thể quay lại" (points of no return) quan trọng: khi một participant bỏ phiếu "yes", nó hứa rằng nó chắc chắn sẽ có thể commit về sau (mặc dù coordinator vẫn có thể chọn abort); và một khi coordinator đã quyết định, quyết định đó là không thể đảo ngược (irrevocable). Những lời hứa đó đảm bảo tính nguyên tử của 2PC. (Atomic commit trên một node đơn lẻ gộp hai sự kiện này thành một: việc ghi commit record (bản ghi commit) vào transaction log.)

Trở lại với phép so sánh hôn nhân, trước khi nói "I do", bạn và cô dâu/chú rể của bạn có quyền tự do abort giao dịch bằng cách nói "Không đời nào!" (hoặc một câu gì đó đại loại như vậy). Tuy nhiên, sau khi đã nói "I do", bạn không thể rút lại lời nói đó. Nếu bạn ngất xỉu sau khi nói "I do" và bạn không nghe thấy vị mục sư thốt ra những lời "Giờ đây hai người đã là vợ chồng", điều đó không làm thay đổi sự thật rằng giao dịch đã được commit. Khi bạn tỉnh lại sau đó, bạn có thể tìm hiểu xem mình đã kết hôn hay chưa bằng cách hỏi vị mục sư về trạng thái của transaction ID toàn cục của bạn, hoặc bạn có thể chờ đợi lần thử lại tiếp theo của vị mục sư đối với yêu cầu commit (vì các lần thử lại sẽ vẫn tiếp tục diễn ra trong suốt khoảng thời gian bạn bất tỉnh).

#### Sự cố của coordinator (Coordinator failure)

Chúng ta đã thảo luận về điều gì xảy ra nếu một trong các participant hoặc mạng bị lỗi trong quá trình 2PC: nếu bất kỳ yêu cầu prepare nào thất bại hoặc bị timeout, coordinator sẽ abort giao dịch; nếu bất kỳ yêu cầu commit hoặc abort nào thất bại, coordinator sẽ thử lại chúng vô thời hạn. Tuy nhiên, ít rõ ràng hơn là điều gì xảy ra nếu coordinator bị crash.

Nếu coordinator bị lỗi trước khi gửi các yêu cầu prepare, một participant có thể abort giao dịch một cách an toàn. Nhưng một khi participant đã nhận được một yêu cầu prepare và đã bỏ phiếu "yes", nó không còn có thể abort một cách đơn phương nữa — nó phải chờ nghe phản hồi từ coordinator xem giao dịch đã được commit hay đã bị abort. Nếu coordinator bị crash hoặc mạng bị lỗi vào thời điểm này, participant không thể làm gì khác ngoài việc chờ đợi. Giao dịch của một participant ở trạng thái này được gọi là in doubt (còn nghi ngờ) hoặc uncertain (không chắc chắn).

Tình huống này được minh họa trong Figure 9-10. Trong ví dụ cụ thể này, coordinator thực ra đã quyết định commit, và database 2 đã nhận được yêu cầu commit. Tuy nhiên, coordinator đã bị crash trước khi nó kịp gửi yêu cầu commit tới database 1, và vì vậy database 1 không biết nên commit hay abort. Ngay cả timeout cũng không giúp ích gì ở đây: nếu database 1 đơn phương abort sau một khoảng timeout, nó sẽ rơi vào trạng thái không nhất quán với database 2, vốn đã commit. Tương tự, việc đơn phương commit cũng không an toàn, bởi vì một participant khác có thể đã abort.

_(Hình 9-10: Coordinator bị crash sau khi các participant đã bỏ phiếu "yes". Database 1 không biết nên commit hay abort — database 2 đã nhận yêu cầu commit, nhưng coordinator crash trước khi gửi được yêu cầu tới database 1.)_

**Figure 9-10. Coordinator bị crash sau khi các participant đã bỏ phiếu "yes". Database 1 không biết nên commit hay abort.**

Nếu không nghe được phản hồi từ coordinator, participant không có cách nào để biết nên commit hay abort. Về nguyên tắc, các participant có thể trao đổi với nhau để tìm hiểu xem mỗi participant đã bỏ phiếu như thế nào và đi đến một sự đồng thuận nào đó, nhưng điều đó không phải là một phần của giao thức 2PC.

Cách duy nhất để 2PC có thể hoàn thành là chờ đợi coordinator phục hồi. Đây là lý do tại sao coordinator phải ghi quyết định commit hoặc abort của nó vào một transaction log trên đĩa trước khi gửi các yêu cầu commit hoặc abort tới các participant: khi coordinator phục hồi, nó xác định trạng thái của tất cả các giao dịch in-doubt bằng cách đọc transaction log của nó. Bất kỳ giao dịch nào không có commit record trong log của coordinator đều bị abort. Như vậy, commit point của 2PC rốt cuộc quy về một atomic commit trên một node đơn lẻ thông thường trên coordinator.

#### Three-phase commit (three-phase commit — commit ba pha)

Two-phase commit được gọi là một giao thức blocking atomic commit (giao thức atomic commit có khả năng bị chặn) do thực tế rằng 2PC có thể bị kẹt khi chờ coordinator phục hồi. Về lý thuyết, có thể làm cho một giao thức atomic commit trở nên nonblocking (không bị chặn), sao cho nó không bị kẹt nếu một node bị lỗi. Tuy nhiên, làm cho điều này hoạt động được trong thực tế thì không đơn giản như vậy.

Như một giải pháp thay thế cho 2PC, một thuật toán gọi là three-phase commit (3PC) đã được đề xuất [13, 80]. Tuy nhiên, 3PC giả định một mạng có độ trễ bị chặn (bounded delay) và các node có thời gian phản hồi bị chặn (bounded response times); trong hầu hết các hệ thống thực tế với độ trễ mạng không bị chặn (unbounded network delay) và các quãng dừng tiến trình (process pauses) (xem Chương 8), nó không thể đảm bảo tính nguyên tử.

Nói chung, nonblocking atomic commit đòi hỏi một perfect failure detector (bộ phát hiện lỗi hoàn hảo) [67, 71] — tức là, một cơ chế đáng tin cậy để cho biết một node đã bị crash hay chưa. Trong một mạng có độ trễ không bị chặn, timeout không phải là một bộ phát hiện lỗi đáng tin cậy, bởi vì một yêu cầu có thể bị timeout do một vấn đề về mạng ngay cả khi không có node nào bị crash. Vì lý do này, 2PC vẫn tiếp tục được sử dụng, bất chấp vấn đề đã biết về sự cố của coordinator.


### Distributed Transactions in Practice (Giao dịch phân tán trong thực tế)

Distributed transactions (giao dịch phân tán), đặc biệt là những giao dịch được hiện thực hóa bằng two-phase commit (2PC), mang một tiếng tăm trái chiều. Một mặt, chúng được xem là cung cấp một bảo đảm an toàn quan trọng mà ta khó có thể đạt được bằng cách khác; mặt khác, chúng bị chỉ trích vì gây ra các vấn đề vận hành, giết chết hiệu năng (performance), và hứa hẹn nhiều hơn những gì chúng có thể thực hiện. Nhiều hệ thống đám mây (cloud) chọn không triển khai distributed transactions do các vấn đề vận hành mà chúng gây ra.

Một số hiện thực của distributed transactions có chi phí hiệu năng nặng nề—ví dụ, distributed transactions trong MySQL được báo cáo là chậm hơn hơn 10 lần so với single-node transactions (giao dịch trên một node), vì vậy không có gì ngạc nhiên khi mọi người khuyên không nên dùng chúng. Phần lớn chi phí về hiệu năng vốn có trong two-phase commit là do thêm việc đồng bộ ghi đĩa (fsync) cần thiết cho khả năng phục hồi sau sự cố (crash recovery), và lượng vòng truyền mạng (network round-trips) phụ thêm.

Tuy nhiên, thay vì gạt bỏ distributed transactions ngay lập tức, chúng ta nên xem xét chúng cẩn thận hơn một chút, vì có những bài học quan trọng cần rút ra từ đó. Trước hết, chúng ta nên làm rõ rằng chúng ta đang nói về gì. Có hai loại distributed transactions khác nhau thường bị gộp lẫn:

*Database-internal distributed transactions (Giao dịch phân tán nội bộ cơ sở dữ liệu)*

Một số hệ thống cơ sở dữ liệu phân tán (distributed databases, tức là những cơ sở dữ liệu sử dụng replication—nhân bản—và partitioning—phân vùng—trong cấu hình tiêu chuẩn của chúng) hỗ trợ các giao dịch nội bộ giữa các node của cơ sở dữ liệu đó. Ví dụ, VoltDB và MySQL Cluster's NDB storage engine có hỗ trợ giao dịch nội bộ như vậy. Trong trường hợp này, tất cả các node tham gia vào giao dịch đều chạy cùng một phần mềm cơ sở dữ liệu.

*Heterogeneous distributed transactions (Giao dịch phân tán dị chủng)*

Trong một heterogeneous transaction, các bên tham gia (participants) là hai hay nhiều công nghệ khác nhau: ví dụ, hai cơ sở dữ liệu từ hai nhà cung cấp khác nhau, hoặc thậm chí những hệ thống không phải cơ sở dữ liệu như message brokers (môi giới thông điệp). Một distributed transaction giữa các hệ thống này phải bảo đảm atomic commit (commit nguyên tử) bất chấp việc các hệ thống có thể hoàn toàn khác nhau bên trong.

Database-internal transactions không phải tuân theo bất kỳ tiêu chuẩn nào, vì cơ sở dữ liệu có thể dùng bất kỳ giao thức nội bộ nào nó muốn, và áp dụng các tối ưu hóa chuyên biệt cho công nghệ cụ thể đó. Vì lý do đó, database-internal distributed transactions thường có thể hoạt động khá tốt. Mặt khác, các giao dịch trải rộng qua các hệ thống dị chủng thì khó khăn hơn nhiều.

#### Exactly-once message processing (Xử lý thông điệp đúng một lần)

Heterogeneous distributed transactions cho phép tích hợp các hệ thống đa dạng theo những cách mạnh mẽ. Ví dụ, một thông điệp (message) từ một hàng đợi thông điệp (message queue) có thể được xác nhận là đã xử lý (acknowledged as processed) khi và chỉ khi giao dịch cơ sở dữ liệu để xử lý thông điệp đó đã được commit thành công. Điều này được hiện thực hóa bằng cách commit một cách nguyên tử (atomically) cả việc xác nhận thông điệp (message acknowledgment) lẫn các thao tác ghi vào cơ sở dữ liệu (database writes) trong một giao dịch duy nhất. Với sự hỗ trợ của distributed transactions, điều này là khả thi, ngay cả khi message broker và cơ sở dữ liệu là hai công nghệ không liên quan đến nhau chạy trên những máy khác nhau.

Nếu hoặc việc gửi thông điệp (message delivery) hoặc giao dịch cơ sở dữ liệu thất bại, thì cả hai đều bị abort (hủy bỏ), và như vậy message broker có thể an toàn gửi lại (redeliver) thông điệp sau đó. Do đó, bằng cách commit một cách nguyên tử cả thông điệp lẫn các tác dụng phụ (side effects) của việc xử lý nó, chúng ta có thể bảo đảm rằng thông điệp được xử lý hiệu quả đúng một lần (exactly once), ngay cả khi nó đòi hỏi vài lần thử lại (retries) trước khi thành công. Việc abort sẽ loại bỏ mọi tác dụng phụ của giao dịch đã hoàn thành một phần.

Tuy nhiên, một distributed transaction như vậy chỉ khả thi nếu tất cả các hệ thống bị ảnh hưởng bởi giao dịch đều có khả năng dùng cùng một atomic commit protocol (giao thức commit nguyên tử). Ví dụ, giả sử một tác dụng phụ của việc xử lý một thông điệp là gửi một email, và máy chủ email không hỗ trợ two-phase commit: có thể xảy ra trường hợp email được gửi hai lần hoặc nhiều hơn nếu việc xử lý thông điệp thất bại và được thử lại. Nhưng nếu mọi tác dụng phụ của việc xử lý một thông điệp đều bị hoàn tác (rolled back) khi giao dịch bị abort, thì bước xử lý có thể được thử lại một cách an toàn như thể chưa có gì xảy ra.

Chúng ta sẽ trở lại chủ đề exactly-once message processing trong Chương 11. Trước tiên, hãy xem xét atomic commit protocol cho phép những heterogeneous distributed transactions như vậy.

#### XA transactions (Giao dịch XA)

X/Open XA (viết tắt của eXtended Architecture—Kiến trúc Mở rộng) là một tiêu chuẩn để hiện thực hóa two-phase commit trải qua các công nghệ dị chủng [76, 77]. Nó được giới thiệu vào năm 1991 và đã được triển khai rộng rãi: XA được hỗ trợ bởi nhiều cơ sở dữ liệu quan hệ (relational databases) truyền thống (bao gồm PostgreSQL, MySQL, DB2, SQL Server, và Oracle) và các message brokers (bao gồm ActiveMQ, HornetQ, MSMQ, và IBM MQ).

XA không phải là một giao thức mạng (network protocol)—nó chỉ đơn thuần là một C API để giao tiếp với một transaction coordinator (bộ điều phối giao dịch). Các binding (lớp gắn kết) cho API này tồn tại trong những ngôn ngữ khác; ví dụ, trong thế giới các ứng dụng Java EE, XA transactions được hiện thực hóa bằng Java Transaction API (JTA), mà đến lượt nó lại được hỗ trợ bởi nhiều driver cho các cơ sở dữ liệu dùng Java Database Connectivity (JDBC) và các driver cho message brokers dùng Java Message Service (JMS) API.

XA giả định rằng ứng dụng của bạn dùng một network driver hoặc client library (thư viện máy khách) để giao tiếp với các cơ sở dữ liệu hoặc dịch vụ thông điệp tham gia. Nếu driver hỗ trợ XA, điều đó có nghĩa là nó gọi XA API để tìm hiểu xem một thao tác có nên là một phần của distributed transaction hay không—và nếu có, nó gửi thông tin cần thiết đến máy chủ cơ sở dữ liệu. Driver cũng phơi bày (expose) các callback mà thông qua đó coordinator có thể yêu cầu participant chuẩn bị (prepare), commit, hoặc abort.

Transaction coordinator hiện thực hóa XA API. Tiêu chuẩn không quy định nó nên được hiện thực hóa như thế nào, nhưng trong thực tế coordinator thường chỉ đơn giản là một thư viện (library) được nạp vào cùng tiến trình (process) với ứng dụng phát ra giao dịch (chứ không phải là một dịch vụ riêng biệt). Nó theo dõi các participant trong một giao dịch, thu thập các phản hồi của participant sau khi yêu cầu chúng prepare (thông qua một callback vào driver), và dùng một log (nhật ký) trên đĩa cục bộ để theo dõi quyết định commit/abort cho mỗi giao dịch.

Nếu tiến trình ứng dụng bị crash (sập), hoặc máy mà ứng dụng đang chạy bị chết, thì coordinator cũng đi theo nó. Bất kỳ participant nào có các giao dịch đã prepared nhưng chưa committed khi đó sẽ bị kẹt trong trạng thái nghi ngờ (stuck in doubt). Vì log của coordinator nằm trên đĩa cục bộ của máy chủ ứng dụng, máy chủ đó phải được khởi động lại, và thư viện coordinator phải đọc log để phục hồi kết quả commit/abort của mỗi giao dịch. Chỉ khi đó coordinator mới có thể dùng các XA callback của database driver để yêu cầu các participant commit hoặc abort, tùy theo trường hợp. Máy chủ cơ sở dữ liệu không thể liên hệ trực tiếp với coordinator, vì mọi giao tiếp đều phải đi qua client library của nó.

#### Holding locks while in doubt (Giữ khóa trong khi đang nghi ngờ)

Tại sao chúng ta lại quan tâm nhiều như vậy đến việc một giao dịch bị kẹt trong trạng thái nghi ngờ (in doubt)? Chẳng phải phần còn lại của hệ thống có thể cứ tiếp tục công việc của mình và bỏ qua giao dịch in-doubt rồi cuối cùng sẽ được dọn dẹp hay sao?

Vấn đề nằm ở việc khóa (locking). Như đã thảo luận trong mục "Read Committed" ở trang 234, các giao dịch cơ sở dữ liệu thường lấy một row-level exclusive lock (khóa độc quyền ở cấp dòng) trên bất kỳ dòng nào chúng sửa đổi, để ngăn ngừa dirty writes (ghi bẩn). Thêm vào đó, nếu bạn muốn serializable isolation (cô lập tuần tự hóa), một cơ sở dữ liệu dùng two-phase locking (khóa hai pha—2PL) cũng sẽ phải lấy một shared lock (khóa chia sẻ) trên bất kỳ dòng nào được giao dịch đọc (xem "Two-Phase Locking (2PL)" ở trang 257).

Cơ sở dữ liệu không thể giải phóng những khóa đó cho đến khi giao dịch commit hoặc abort (được minh họa bằng vùng tô bóng trong Hình 9-9). Do đó, khi dùng two-phase commit, một giao dịch phải giữ chặt các khóa trong suốt khoảng thời gian nó đang in doubt. Nếu coordinator đã crash và mất 20 phút để khởi động lại, những khóa đó sẽ bị giữ trong 20 phút. Nếu vì lý do nào đó mà log của coordinator bị mất hoàn toàn, những khóa đó sẽ bị giữ mãi mãi—hoặc ít nhất là cho đến khi tình huống được giải quyết thủ công bởi một quản trị viên (administrator).

Trong khi những khóa đó bị giữ, không giao dịch nào khác có thể sửa đổi các dòng đó. Tùy thuộc vào cơ sở dữ liệu, các giao dịch khác thậm chí có thể bị chặn không cho đọc các dòng đó. Như vậy, các giao dịch khác không thể đơn giản tiếp tục công việc của mình—nếu chúng muốn truy cập cùng dữ liệu đó, chúng sẽ bị chặn. Điều này có thể khiến những phần lớn của ứng dụng của bạn trở nên không khả dụng (unavailable) cho đến khi giao dịch in-doubt được giải quyết.

#### Recovering from coordinator failure (Phục hồi sau sự cố của coordinator)

Về lý thuyết, nếu coordinator bị crash rồi được khởi động lại, nó sẽ phục hồi sạch sẽ trạng thái của mình từ log và giải quyết mọi giao dịch in-doubt. Tuy nhiên, trong thực tế, các giao dịch in-doubt bị bỏ rơi (orphaned) vẫn xảy ra [89, 90]—tức là những giao dịch mà coordinator không thể quyết định kết quả vì bất kỳ lý do gì (ví dụ, vì transaction log đã bị mất hoặc bị hỏng do một lỗi phần mềm). Những giao dịch này không thể được giải quyết tự động, vì vậy chúng nằm lì mãi mãi trong cơ sở dữ liệu, giữ các khóa và chặn các giao dịch khác.

Ngay cả việc khởi động lại (rebooting) các máy chủ cơ sở dữ liệu của bạn cũng sẽ không khắc phục được vấn đề này, vì một hiện thực đúng đắn của 2PC phải bảo toàn các khóa của một giao dịch in-doubt ngay cả qua các lần khởi động lại (nếu không nó sẽ có nguy cơ vi phạm bảo đảm về tính nguyên tử—atomicity). Đó là một tình huống nan giải.

Lối thoát duy nhất là một quản trị viên phải tự tay quyết định nên commit hay roll back (hoàn tác) các giao dịch. Quản trị viên phải kiểm tra các participant của mỗi giao dịch in-doubt, xác định xem có participant nào đã commit hoặc abort hay chưa, rồi áp dụng cùng kết quả đó cho các participant còn lại. Việc giải quyết vấn đề có thể đòi hỏi rất nhiều nỗ lực thủ công, và nhiều khả năng phải được thực hiện dưới áp lực căng thẳng cao và sức ép thời gian trong một sự cố production (sản xuất) nghiêm trọng (nếu không, tại sao coordinator lại rơi vào tình trạng tồi tệ như vậy?).

Nhiều hiện thực XA có một cửa thoát hiểm khẩn cấp gọi là heuristic decisions (quyết định kinh nghiệm): cho phép một participant đơn phương quyết định abort hoặc commit một giao dịch in-doubt mà không cần một quyết định dứt khoát từ coordinator [76, 77, 91]. Cần nói rõ, "heuristic" ở đây là một uyển ngữ cho việc *có thể đang phá vỡ tính nguyên tử (atomicity)*, vì nó vi phạm hệ thống các lời hứa (system of promises) trong two-phase commit. Do đó, heuristic decisions chỉ nhằm mục đích thoát khỏi các tình huống thảm họa, chứ không dành cho việc sử dụng thông thường.

#### Limitations of distributed transactions (Những giới hạn của distributed transactions)

XA transactions giải quyết một vấn đề thực sự và quan trọng là giữ cho nhiều hệ thống dữ liệu tham gia nhất quán (consistent) với nhau, nhưng như chúng ta đã thấy, chúng cũng đưa ra những vấn đề vận hành lớn. Cụ thể, nhận thức then chốt là: bản thân transaction coordinator cũng là một loại cơ sở dữ liệu (nơi lưu trữ kết quả của các giao dịch), và do đó nó cần được tiếp cận với sự cẩn trọng như bất kỳ cơ sở dữ liệu quan trọng nào khác:

- Nếu coordinator không được nhân bản (replicated) mà chỉ chạy trên một máy duy nhất, nó là một single point of failure (điểm hỏng đơn lẻ) cho toàn bộ hệ thống (vì sự cố của nó khiến các máy chủ ứng dụng khác bị chặn trên các khóa do các giao dịch in-doubt nắm giữ). Điều đáng ngạc nhiên là nhiều hiện thực coordinator không có tính khả dụng cao (highly available) theo mặc định, hoặc chỉ có hỗ trợ replication sơ khai.

- Nhiều ứng dụng phía máy chủ (server-side) được phát triển theo mô hình không trạng thái (stateless), như HTTP ưa chuộng, với toàn bộ trạng thái bền vững (persistent state) được lưu trong một cơ sở dữ liệu, điều này có ưu điểm là các máy chủ ứng dụng có thể được thêm vào và gỡ bỏ tùy ý. Tuy nhiên, khi coordinator là một phần của máy chủ ứng dụng, nó thay đổi bản chất của việc triển khai (deployment). Đột nhiên, các log của coordinator trở thành một phần thiết yếu của trạng thái hệ thống bền vững—quan trọng ngang với chính các cơ sở dữ liệu, vì các log của coordinator là cần thiết để phục hồi các giao dịch in-doubt sau một lần crash. Những máy chủ ứng dụng như vậy không còn là stateless nữa.

- Vì XA cần tương thích với một phạm vi rộng các hệ thống dữ liệu, nó nhất thiết phải là một mẫu số chung nhỏ nhất (lowest common denominator). Ví dụ, nó không thể phát hiện deadlock (bế tắc—khóa chết) trải qua các hệ thống khác nhau (vì điều đó sẽ đòi hỏi một giao thức chuẩn hóa để các hệ thống trao đổi thông tin về các khóa mà mỗi giao dịch đang chờ), và nó không hoạt động với SSI (xem "Serializable Snapshot Isolation (SSI)" ở trang 261), vì điều đó sẽ đòi hỏi một giao thức để nhận diện các xung đột (conflicts) trải qua các hệ thống khác nhau.

- Đối với các database-internal distributed transactions (không phải XA), các giới hạn không lớn đến vậy—ví dụ, một phiên bản phân tán của SSI là khả thi. Tuy nhiên, vẫn còn vấn đề là để 2PC commit thành công một giao dịch, *tất cả* các participant phải phản hồi. Hệ quả là, nếu bất kỳ phần nào của hệ thống bị hỏng, giao dịch cũng thất bại theo. Distributed transactions vì thế có xu hướng *khuếch đại* các sự cố (amplifying failures), điều này đi ngược lại mục tiêu xây dựng các hệ thống chịu lỗi (fault-tolerant) của chúng ta.

Những sự thật này có nghĩa là chúng ta nên từ bỏ mọi hy vọng giữ cho nhiều hệ thống nhất quán với nhau hay không? Không hẳn—có những phương pháp thay thế cho phép chúng ta đạt được điều tương tự mà không phải chịu nỗi đau của heterogeneous distributed transactions. Chúng ta sẽ trở lại với những phương pháp này trong các Chương 11 và 12. Nhưng trước hết, chúng ta nên kết thúc trọn vẹn chủ đề consensus (đồng thuận).


### Fault-Tolerant Consensus (Consensus chịu lỗi)

Một cách không chính thức, consensus (sự đồng thuận) có nghĩa là làm cho nhiều node cùng nhất trí về một điều gì đó. Ví dụ, nếu nhiều người đồng thời cố gắng đặt chiếc ghế cuối cùng trên một chuyến bay, hay cùng một chiếc ghế trong rạp hát, hoặc cố gắng đăng ký một tài khoản với cùng một username, thì một consensus algorithm (thuật toán đồng thuận) có thể được dùng để xác định thao tác nào trong số những thao tác xung khắc lẫn nhau này sẽ là kẻ chiến thắng.

Bài toán consensus thường được hình thức hóa như sau: một hoặc nhiều node có thể đề xuất (propose) các giá trị, và consensus algorithm quyết định (decide) một trong số các giá trị đó. Trong ví dụ đặt ghế, khi nhiều khách hàng đồng thời cố gắng mua chiếc ghế cuối cùng, mỗi node xử lý một yêu cầu khách hàng có thể đề xuất ID của khách hàng mà nó đang phục vụ, và quyết định cho biết khách hàng nào trong số đó nhận được ghế.

Trong hình thức hóa này, một consensus algorithm phải thỏa mãn các thuộc tính sau [25]:[^xiii]

Uniform agreement (đồng thuận đồng nhất)
:   Không có hai node nào quyết định khác nhau.

Integrity (tính toàn vẹn)
:   Không có node nào quyết định hai lần.

Validity (tính hợp lệ)
:   Nếu một node quyết định giá trị v, thì v đã được đề xuất bởi một node nào đó.

Termination (tính kết thúc)
:   Mọi node không bị crash cuối cùng đều quyết định một giá trị nào đó.

Các thuộc tính uniform agreement và integrity định nghĩa ý tưởng cốt lõi của consensus: mọi người đều quyết định trên cùng một kết quả, và một khi đã quyết định, bạn không thể đổi ý. Thuộc tính validity tồn tại chủ yếu để loại trừ các lời giải tầm thường: ví dụ, bạn có thể có một thuật toán luôn quyết định null bất kể giá trị nào được đề xuất; thuật toán này sẽ thỏa mãn các thuộc tính agreement và integrity, nhưng không thỏa mãn thuộc tính validity.

Nếu bạn không quan tâm đến fault tolerance (khả năng chịu lỗi), thì việc thỏa mãn ba thuộc tính đầu tiên rất dễ: bạn chỉ cần hardcode (mã hóa cứng) một node làm "nhà độc tài" (dictator), và để node đó đưa ra tất cả các quyết định. Tuy nhiên, nếu node duy nhất đó hỏng, thì hệ thống không thể đưa ra bất kỳ quyết định nào nữa. Đây thực ra chính là điều chúng ta đã thấy trong trường hợp two-phase commit: nếu coordinator hỏng, các participant in-doubt không thể quyết định nên commit hay abort.

Thuộc tính termination hình thức hóa ý tưởng về fault tolerance. Về cơ bản, nó nói rằng một consensus algorithm không thể chỉ ngồi yên và không làm gì mãi mãi—nói cách khác, nó phải tạo ra tiến triển (progress). Ngay cả khi một số node hỏng, các node khác vẫn phải đi đến một quyết định. (Termination là một thuộc tính liveness (tính sống động), trong khi ba thuộc tính còn lại là các thuộc tính safety (tính an toàn)—xem mục "Safety and liveness" ở trang 308.)

System model (mô hình hệ thống) của consensus giả định rằng khi một node "crash", nó đột nhiên biến mất và không bao giờ quay lại. (Thay vì một sự cố phần mềm crash, hãy tưởng tượng rằng có một trận động đất, và trung tâm dữ liệu chứa node của bạn bị phá hủy bởi một vụ lở đất. Bạn phải giả định rằng node của bạn bị chôn vùi dưới 30 feet bùn đất và sẽ không bao giờ trở lại trực tuyến.) Trong system model này, bất kỳ thuật toán nào phải chờ một node phục hồi sẽ không thể thỏa mãn thuộc tính termination. Cụ thể, 2PC không đáp ứng các yêu cầu về termination.

[^xiii]: Biến thể cụ thể này của consensus được gọi là uniform consensus, nó tương đương với consensus thông thường trong các hệ thống bất đồng bộ (asynchronous) với các bộ phát hiện lỗi (failure detectors) không đáng tin cậy [71]. Tài liệu học thuật thường nhắc đến các process (tiến trình) thay vì node, nhưng ở đây chúng ta dùng node để nhất quán với phần còn lại của cuốn sách.

Tất nhiên, nếu tất cả các node đều crash và không node nào đang chạy, thì không thể có thuật toán nào quyết định được bất cứ điều gì. Có một giới hạn về số lượng lỗi mà một thuật toán có thể dung thứ: trên thực tế, có thể chứng minh rằng bất kỳ consensus algorithm nào cũng đòi hỏi ít nhất đa số (majority) các node hoạt động đúng đắn để đảm bảo termination [67]. Đa số đó có thể an toàn tạo thành một quorum (xem mục "Quorums for reading and writing" ở trang 179).

Như vậy, thuộc tính termination phụ thuộc vào giả định rằng ít hơn một nửa số node bị crash hoặc không thể tiếp cận. Tuy nhiên, hầu hết các triển khai consensus đảm bảo rằng các thuộc tính safety—agreement, integrity, và validity—luôn được thỏa mãn, ngay cả khi đa số node hỏng hoặc có sự cố mạng nghiêm trọng [92]. Như vậy, một sự cố ngừng hoạt động quy mô lớn có thể chặn hệ thống xử lý các yêu cầu, nhưng nó không thể làm hỏng consensus system bằng cách khiến nó đưa ra các quyết định không hợp lệ.

Hầu hết các consensus algorithm giả định rằng không có Byzantine fault (lỗi Byzantine), như đã thảo luận trong mục "Byzantine Faults" ở trang 304. Tức là, nếu một node không tuân theo giao thức một cách đúng đắn (ví dụ, nếu nó gửi các thông điệp mâu thuẫn đến các node khác nhau), nó có thể phá vỡ các thuộc tính safety của giao thức. Có thể làm cho consensus bền vững trước các Byzantine fault miễn là ít hơn một phần ba số node bị lỗi Byzantine [25, 93], nhưng chúng ta không có đủ chỗ để thảo luận chi tiết các thuật toán đó trong cuốn sách này.

#### Consensus algorithms and total order broadcast (Thuật toán đồng thuận và total order broadcast)

Các consensus algorithm chịu lỗi nổi tiếng nhất là Viewstamped Replication (VSR) [94, 95], Paxos [96, 97, 98, 99], Raft [22, 100, 101], và Zab [15, 21, 102]. Có khá nhiều điểm tương đồng giữa các thuật toán này, nhưng chúng không giống nhau [103]. Trong cuốn sách này, chúng ta sẽ không đi vào toàn bộ chi tiết của các thuật toán khác nhau: chỉ cần biết một số ý tưởng cấp cao mà chúng có chung là đủ, trừ khi bạn tự mình triển khai một consensus system (điều này có lẽ không nên—nó khó [98, 104]).

Hầu hết các thuật toán này thực ra không trực tiếp sử dụng mô hình hình thức được mô tả ở đây (đề xuất và quyết định trên một giá trị duy nhất, đồng thời thỏa mãn các thuộc tính agreement, integrity, validity, và termination). Thay vào đó, chúng quyết định trên một chuỗi (sequence) các giá trị, điều này khiến chúng trở thành các total order broadcast algorithm, như đã thảo luận trước đó trong chương này (xem mục "Total Order Broadcast" ở trang 348).

Hãy nhớ rằng total order broadcast yêu cầu các thông điệp phải được gửi đi (deliver) chính xác một lần, theo cùng một thứ tự, đến tất cả các node. Nếu bạn suy nghĩ về điều này, nó tương đương với việc thực hiện nhiều vòng (round) consensus: trong mỗi vòng, các node đề xuất thông điệp mà chúng muốn gửi tiếp theo, và sau đó quyết định thông điệp tiếp theo sẽ được gửi đi trong total order (thứ tự toàn phần) [67].

Vậy nên, total order broadcast tương đương với các vòng consensus lặp lại (mỗi quyết định consensus tương ứng với một lần gửi thông điệp):

- Nhờ thuộc tính agreement của consensus, tất cả các node đều quyết định gửi đi cùng các thông điệp theo cùng một thứ tự.
- Nhờ thuộc tính integrity, các thông điệp không bị trùng lặp.
- Nhờ thuộc tính validity, các thông điệp không bị hỏng và không bị bịa ra từ hư không.
- Nhờ thuộc tính termination, các thông điệp không bị mất.

Viewstamped Replication, Raft, và Zab triển khai total order broadcast một cách trực tiếp, vì điều đó hiệu quả hơn việc thực hiện các vòng consensus lặp lại từng-giá-trị-một. Trong trường hợp của Paxos, sự tối ưu hóa này được gọi là Multi-Paxos.

#### Single-leader replication and consensus (Sao chép một-leader và consensus)

Trong Chương 5, chúng ta đã thảo luận về single-leader replication (sao chép một-leader, xem mục "Leaders and Followers" ở trang 152), vốn nhận tất cả các write (ghi) tới leader và áp dụng chúng lên các follower theo cùng một thứ tự, qua đó giữ cho các replica (bản sao) được cập nhật. Chẳng phải đây về cơ bản là total order broadcast hay sao? Tại sao chúng ta lại không phải lo lắng về consensus trong Chương 5?

Câu trả lời nằm ở cách leader được chọn. Nếu leader được chọn và cấu hình thủ công bởi con người trong đội vận hành của bạn, thì về cơ bản bạn có một "consensus algorithm" thuộc loại độc tài: chỉ một node được phép chấp nhận các write (tức là, đưa ra các quyết định về thứ tự các write trong replication log), và nếu node đó ngừng hoạt động, hệ thống trở nên không khả dụng cho việc write cho đến khi người vận hành cấu hình thủ công một node khác làm leader. Một hệ thống như vậy có thể hoạt động tốt trên thực tế, nhưng nó không thỏa mãn thuộc tính termination của consensus vì nó đòi hỏi sự can thiệp của con người để tạo ra tiến triển.

Một số cơ sở dữ liệu thực hiện leader election (bầu chọn leader) tự động và failover (chuyển đổi dự phòng), thăng cấp một follower lên làm leader mới nếu leader cũ hỏng (xem mục "Handling Node Outages" ở trang 156). Điều này đưa chúng ta đến gần hơn với total order broadcast chịu lỗi, và do đó đến gần hơn với việc giải quyết consensus.

Tuy nhiên, có một vấn đề. Trước đây chúng ta đã thảo luận về vấn đề split brain (não phân ly), và nói rằng tất cả các node cần nhất trí về việc ai là leader—nếu không thì hai node khác nhau có thể mỗi node tự tin rằng mình là leader, và hậu quả là đưa cơ sở dữ liệu vào một trạng thái không nhất quán. Như vậy, chúng ta cần consensus để bầu chọn một leader. Nhưng nếu các consensus algorithm được mô tả ở đây thực ra là các total order broadcast algorithm, và total order broadcast thì giống như single-leader replication, và single-leader replication lại đòi hỏi một leader, thì…

Có vẻ như để bầu chọn một leader, trước hết chúng ta cần một leader. Để giải quyết consensus, trước hết chúng ta phải giải quyết consensus. Làm thế nào để chúng ta thoát ra khỏi nan đề này?

#### Epoch numbering and quorums (Đánh số epoch và quorum)

Tất cả các giao thức consensus được thảo luận cho đến nay đều sử dụng một leader theo hình thức này hay hình thức khác ở bên trong, nhưng chúng không đảm bảo rằng leader là duy nhất. Thay vào đó, chúng có thể đưa ra một đảm bảo yếu hơn: các giao thức định nghĩa một epoch number (số epoch) (được gọi là ballot number trong Paxos, view number trong Viewstamped Replication, và term number trong Raft) và đảm bảo rằng trong mỗi epoch, leader là duy nhất.

Mỗi khi leader hiện tại bị cho là đã chết, một cuộc bỏ phiếu được khởi động giữa các node để bầu chọn một leader mới. Cuộc bầu chọn này được gán một epoch number được tăng thêm, và do đó các epoch number được sắp thứ tự toàn phần (totally ordered) và tăng đơn điệu (monotonically increasing). Nếu có xung đột giữa hai leader khác nhau ở hai epoch khác nhau (có lẽ vì leader trước đó thực ra rốt cuộc lại chưa chết), thì leader có epoch number cao hơn sẽ thắng thế.

Trước khi một leader được phép quyết định bất cứ điều gì, trước hết nó phải kiểm tra rằng không có leader nào khác với epoch number cao hơn có thể đưa ra một quyết định xung đột. Làm thế nào một leader biết rằng nó chưa bị hất cẳng bởi một node khác? Hãy nhớ lại mục "The Truth Is Defined by the Majority" ở trang 300: một node không nhất thiết có thể tin vào phán đoán của chính mình—chỉ vì một node nghĩ rằng nó là leader, điều đó không nhất thiết có nghĩa là các node khác chấp nhận nó làm leader của chúng.

Thay vào đó, nó phải thu thập phiếu bầu từ một quorum của các node (xem mục "Quorums for reading and writing" ở trang 179). Với mỗi quyết định mà một leader muốn đưa ra, nó phải gửi giá trị được đề xuất đến các node khác và chờ một quorum của các node phản hồi ủng hộ đề xuất. Quorum thường, nhưng không phải lúc nào cũng, bao gồm đa số các node [105]. Một node chỉ bỏ phiếu ủng hộ một đề xuất nếu nó không hề biết về bất kỳ leader nào khác có epoch cao hơn.

Như vậy, chúng ta có hai vòng bỏ phiếu: một lần để chọn một leader, và một lần thứ hai để bỏ phiếu về đề xuất của leader. Cái nhìn sâu sắc mấu chốt ở đây là các quorum cho hai cuộc bỏ phiếu đó phải chồng lấn (overlap): nếu một cuộc bỏ phiếu về một đề xuất thành công, thì ít nhất một trong số các node đã bỏ phiếu cho nó cũng phải đã tham gia vào cuộc leader election gần đây nhất [105]. Như vậy, nếu cuộc bỏ phiếu về một đề xuất không để lộ bất kỳ epoch nào có số cao hơn, thì leader hiện tại có thể kết luận rằng không có cuộc leader election nào với epoch number cao hơn đã xảy ra, và do đó chắc chắn rằng nó vẫn nắm giữ quyền lãnh đạo (leadership). Khi đó nó có thể an toàn quyết định giá trị được đề xuất.

Quá trình bỏ phiếu này nhìn bề ngoài có vẻ tương tự như two-phase commit. Những khác biệt lớn nhất là trong 2PC thì coordinator không được bầu chọn, và rằng các consensus algorithm chịu lỗi chỉ đòi hỏi phiếu bầu từ đa số các node, trong khi 2PC đòi hỏi một phiếu "yes" từ mọi participant. Hơn nữa, các consensus algorithm định nghĩa một quá trình phục hồi (recovery process) mà nhờ đó các node có thể đi vào một trạng thái nhất quán sau khi một leader mới được bầu chọn, đảm bảo rằng các thuộc tính safety luôn được thỏa mãn. Những khác biệt này là mấu chốt đối với tính đúng đắn và khả năng chịu lỗi của một consensus algorithm.

#### Limitations of consensus (Những hạn chế của consensus)

Các consensus algorithm là một bước đột phá to lớn cho các hệ thống phân tán: chúng mang lại các thuộc tính safety cụ thể (agreement, integrity, và validity) cho các hệ thống mà ở đó mọi thứ khác đều bất định, và dù vậy chúng vẫn duy trì khả năng chịu lỗi (có thể tạo ra tiến triển miễn là đa số các node đang hoạt động và có thể tiếp cận). Chúng cung cấp total order broadcast, và do đó chúng cũng có thể triển khai các thao tác nguyên tử có tính linearizable (linearizable atomic operations) theo một cách chịu lỗi (xem mục "Implementing linearizable storage using total order broadcast" ở trang 350).

Tuy nhiên, chúng không được sử dụng ở khắp mọi nơi, bởi vì những lợi ích đó đi kèm với một cái giá.

Quá trình mà các node bỏ phiếu về các đề xuất trước khi chúng được quyết định là một loại synchronous replication (sao chép đồng bộ). Như đã thảo luận trong mục "Synchronous Versus Asynchronous Replication" ở trang 153, các cơ sở dữ liệu thường được cấu hình để sử dụng asynchronous replication (sao chép bất đồng bộ). Trong cấu hình này, một số dữ liệu đã commit có khả năng bị mất khi failover—nhưng nhiều người chọn chấp nhận rủi ro này để đổi lấy hiệu năng tốt hơn.

Các consensus system luôn đòi hỏi một đa số nghiêm ngặt (strict majority) để vận hành. Điều này có nghĩa là bạn cần tối thiểu ba node để có thể dung thứ một lỗi (hai node còn lại trong số ba tạo thành đa số), hoặc tối thiểu năm node để dung thứ hai lỗi (ba node còn lại trong số năm tạo thành đa số). Nếu một sự cố mạng cắt đứt một số node khỏi phần còn lại, thì chỉ phần đa số của mạng có thể tạo ra tiến triển, còn phần còn lại bị chặn (xem thêm mục "The Cost of Linearizability" ở trang 335).

Hầu hết các consensus algorithm giả định một tập hợp node cố định tham gia bỏ phiếu, điều này có nghĩa là bạn không thể chỉ đơn giản thêm hoặc bớt node trong cluster. Các phần mở rộng dynamic membership (thành viên động) cho các consensus algorithm cho phép tập hợp các node trong cluster thay đổi theo thời gian, nhưng chúng được hiểu rõ kém hơn nhiều so với các thuật toán static membership (thành viên tĩnh).

Các consensus system nhìn chung dựa vào timeout để phát hiện các node bị hỏng. Trong các môi trường có độ trễ mạng biến thiên rất lớn, đặc biệt là các hệ thống phân tán về mặt địa lý, thường xảy ra việc một node tin nhầm rằng leader đã hỏng do một sự cố mạng nhất thời. Mặc dù lỗi này không gây hại cho các thuộc tính safety, nhưng các cuộc leader election thường xuyên dẫn đến hiệu năng tồi tệ vì hệ thống cuối cùng có thể tốn nhiều thời gian để chọn một leader hơn là làm bất kỳ công việc hữu ích nào.

Đôi khi, các consensus algorithm đặc biệt nhạy cảm với các sự cố mạng. Ví dụ, Raft đã được chỉ ra là có những trường hợp biên (edge case) khó chịu [106]: nếu toàn bộ mạng hoạt động đúng đắn ngoại trừ một đường liên kết mạng (network link) cụ thể luôn không đáng tin cậy, Raft có thể rơi vào những tình huống mà ở đó quyền lãnh đạo liên tục nảy qua nảy lại giữa hai node, hoặc leader hiện tại liên tục bị buộc phải từ chức, khiến hệ thống trên thực tế không bao giờ tạo ra tiến triển. Các consensus algorithm khác cũng có những vấn đề tương tự, và việc thiết kế các thuật toán bền vững hơn trước các mạng không đáng tin cậy vẫn còn là một bài toán nghiên cứu mở.


### Membership and Coordination Services (Dịch vụ thành viên và điều phối)

Các dự án như ZooKeeper hay etcd thường được mô tả là "distributed key-value stores" (kho lưu trữ khóa-giá trị phân tán) hoặc "coordination and configuration services" (dịch vụ điều phối và cấu hình). API của một dịch vụ như vậy trông khá giống với API của một cơ sở dữ liệu: bạn có thể đọc và ghi giá trị cho một khóa cho trước, và lặp qua các khóa. Vậy nếu về cơ bản chúng là cơ sở dữ liệu, thì tại sao chúng lại phải bỏ ra bao công sức để hiện thực một thuật toán consensus (đồng thuận)? Điều gì làm cho chúng khác biệt so với bất kỳ loại cơ sở dữ liệu nào khác?

Để hiểu điều này, sẽ hữu ích nếu ta khám phá ngắn gọn cách mà một dịch vụ như ZooKeeper được sử dụng. Với tư cách là một nhà phát triển ứng dụng, bạn sẽ hiếm khi cần dùng ZooKeeper trực tiếp, bởi vì thực ra nó không phù hợp lắm để làm một cơ sở dữ liệu đa năng. Nhiều khả năng là bạn sẽ kết thúc với việc dựa vào nó một cách gián tiếp thông qua một dự án nào đó khác: ví dụ, HBase, Hadoop YARN, OpenStack Nova, và Kafka đều dựa vào ZooKeeper chạy ở chế độ nền. Những dự án này nhận được gì từ nó?

ZooKeeper và etcd được thiết kế để giữ những lượng dữ liệu nhỏ có thể vừa khít hoàn toàn trong bộ nhớ (mặc dù chúng vẫn ghi xuống đĩa để đảm bảo tính bền vững — durability) — vì vậy bạn sẽ không muốn lưu toàn bộ dữ liệu của ứng dụng của mình ở đây. Lượng dữ liệu nhỏ đó được sao chép (replicated) trên tất cả các node bằng cách dùng một thuật toán total order broadcast (quảng bá theo thứ tự toàn phần) chịu lỗi (fault-tolerant). Như đã thảo luận trước đây, total order broadcast chính là thứ bạn cần cho việc nhân bản cơ sở dữ liệu (database replication): nếu mỗi message đại diện cho một thao tác ghi vào cơ sở dữ liệu, thì việc áp dụng cùng các thao tác ghi đó theo cùng một thứ tự sẽ giữ cho các replica nhất quán với nhau.

ZooKeeper được mô hình hóa dựa theo dịch vụ khóa Chubby của Google [14, 98], hiện thực không chỉ total order broadcast (và do đó là consensus), mà còn cả một tập hợp các tính năng thú vị khác hóa ra lại đặc biệt hữu ích khi xây dựng các hệ thống phân tán:

Linearizable atomic operations (các thao tác nguyên tử khả tuyến tính hóa)
: Bằng cách dùng một thao tác atomic compare-and-set (so sánh-rồi-đặt nguyên tử), bạn có thể hiện thực một lock (khóa): nếu nhiều node đồng thời cố gắng thực hiện cùng một thao tác, chỉ một trong số chúng sẽ thành công. Giao thức consensus đảm bảo rằng thao tác đó sẽ là atomic (nguyên tử) và linearizable (khả tuyến tính hóa), ngay cả khi một node gặp lỗi hoặc mạng bị gián đoạn tại bất kỳ thời điểm nào. Một distributed lock (khóa phân tán) thường được hiện thực dưới dạng một lease (hợp đồng thuê), nó có một thời gian hết hạn (expiry time) để cuối cùng nó sẽ được giải phóng trong trường hợp client gặp lỗi (xem "Process Pauses" ở trang 295).

Total ordering of operations (sắp xếp tổng thể các thao tác)
: Như đã thảo luận trong "The leader and the lock" ở trang 301, khi một tài nguyên nào đó được bảo vệ bởi một lock hoặc lease, bạn cần một fencing token (mã rào chắn) để ngăn các client xung đột với nhau trong trường hợp xảy ra một process pause (tạm dừng tiến trình). Fencing token là một con số nào đó tăng đơn điệu (monotonically increases) mỗi lần lock được giành lấy. ZooKeeper cung cấp điều này bằng cách sắp xếp tổng thể (totally ordering) tất cả các thao tác và gán cho mỗi thao tác một transaction ID (mã giao dịch) tăng đơn điệu (zxid) cùng một số phiên bản (version number) (cversion) [15].

Failure detection (phát hiện lỗi)
: Các client duy trì một session (phiên) tồn tại lâu dài trên các máy chủ ZooKeeper, và client cùng máy chủ định kỳ trao đổi heartbeat (nhịp tim) để kiểm tra xem node bên kia có còn sống hay không. Ngay cả khi kết nối bị gián đoạn tạm thời, hoặc một node ZooKeeper gặp lỗi, session vẫn còn hoạt động. Tuy nhiên, nếu các heartbeat ngừng lại trong một khoảng thời gian dài hơn session timeout (thời gian chờ của phiên), ZooKeeper sẽ tuyên bố session đó đã chết. Bất kỳ lock nào đang được một session nắm giữ đều có thể được cấu hình để tự động giải phóng khi session hết thời gian chờ (ZooKeeper gọi những thứ này là ephemeral nodes — các node phù du).

Change notifications (thông báo thay đổi)
: Không chỉ một client có thể đọc các lock và giá trị được tạo ra bởi một client khác, mà nó còn có thể theo dõi (watch) chúng để phát hiện thay đổi. Nhờ đó, một client có thể biết được khi nào một client khác gia nhập cụm (cluster) (dựa trên giá trị mà nó ghi vào ZooKeeper), hoặc liệu một client khác có gặp lỗi hay không (vì session của nó hết thời gian chờ và các ephemeral node của nó biến mất). Bằng cách đăng ký nhận thông báo, một client tránh được việc phải thăm dò (poll) thường xuyên để biết về các thay đổi.

Trong số các tính năng này, chỉ có linearizable atomic operations là thực sự đòi hỏi consensus. Tuy nhiên, chính sự kết hợp của các tính năng này mới làm cho những hệ thống như ZooKeeper trở nên hữu ích đến vậy cho việc điều phối phân tán (distributed coordination).

#### Allocating work to nodes (phân bổ công việc cho các node)

Một ví dụ trong đó mô hình ZooKeeper/Chubby hoạt động tốt là khi bạn có nhiều thực thể (instance) của một tiến trình hoặc dịch vụ, và một trong số chúng cần được chọn làm leader (nút dẫn đầu) hoặc primary (nút chính). Nếu leader gặp lỗi, một trong các node khác nên tiếp quản. Điều này tất nhiên hữu ích cho các cơ sở dữ liệu single-leader (một-leader), nhưng nó cũng hữu ích cho các bộ lập lịch công việc (job scheduler) và các hệ thống có trạng thái (stateful) tương tự.

Một ví dụ khác nảy sinh khi bạn có một tài nguyên được phân vùng (partitioned resource) nào đó (cơ sở dữ liệu, luồng message, lưu trữ tệp tin, hệ thống actor phân tán, v.v.) và cần quyết định gán partition nào cho node nào. Khi các node mới gia nhập cụm, một số partition cần được di chuyển từ các node hiện có sang các node mới nhằm tái cân bằng tải (rebalance the load) (xem "Rebalancing Partitions" ở trang 209). Khi các node bị loại bỏ hoặc gặp lỗi, các node khác cần tiếp quản công việc của những node bị lỗi.

Những loại tác vụ này có thể đạt được bằng cách sử dụng một cách khôn ngoan các atomic operation, ephemeral node, và notification trong ZooKeeper. Nếu được thực hiện đúng cách, cách tiếp cận này cho phép ứng dụng tự động phục hồi sau các lỗi mà không cần sự can thiệp của con người. Việc này không hề dễ dàng, bất chấp sự xuất hiện của các thư viện như Apache Curator [17] đã nở rộ để cung cấp những công cụ ở mức cao hơn nằm trên ZooKeeper client API — nhưng nó vẫn tốt hơn nhiều so với việc cố gắng hiện thực các thuật toán consensus cần thiết từ con số không, vốn có một thành tích thành công nghèo nàn [107].

Một ứng dụng ban đầu có thể chỉ chạy trên một node duy nhất, nhưng cuối cùng có thể phát triển lên tới hàng nghìn node. Cố gắng thực hiện các cuộc bỏ phiếu đa số (majority vote) trên ngần ấy node sẽ vô cùng kém hiệu quả. Thay vào đó, ZooKeeper chạy trên một số lượng node cố định (thường là ba hoặc năm) và thực hiện các cuộc bỏ phiếu đa số của nó giữa những node đó trong khi vẫn hỗ trợ một số lượng client có khả năng rất lớn. Như vậy, ZooKeeper cung cấp một cách để "thuê ngoài" (outsourcing) một phần công việc điều phối các node (consensus, sắp xếp thứ tự thao tác, và phát hiện lỗi) cho một dịch vụ bên ngoài.

Thông thường, loại dữ liệu được ZooKeeper quản lý là loại thay đổi khá chậm: nó đại diện cho thông tin kiểu như "node đang chạy trên 10.1.1.23 là leader cho partition 7", thông tin này có thể thay đổi trên thang thời gian hàng phút hoặc hàng giờ. Nó không nhằm để lưu trữ trạng thái thời gian chạy (runtime state) của ứng dụng, vốn có thể thay đổi hàng nghìn hoặc thậm chí hàng triệu lần mỗi giây. Nếu trạng thái ứng dụng cần được nhân bản từ node này sang node khác, có thể sử dụng các công cụ khác (chẳng hạn như Apache BookKeeper [108]).

#### Service discovery (khám phá dịch vụ)

ZooKeeper, etcd, và Consul cũng thường được dùng cho service discovery (khám phá dịch vụ) — tức là, để tìm ra địa chỉ IP nào bạn cần kết nối tới nhằm tiếp cận một dịch vụ cụ thể. Trong các môi trường trung tâm dữ liệu đám mây (cloud datacenter), nơi mà việc các máy ảo (virtual machine) liên tục xuất hiện và biến mất là chuyện thường tình, bạn thường không biết trước địa chỉ IP của các dịch vụ của mình. Thay vào đó, bạn có thể cấu hình các dịch vụ của mình sao cho khi chúng khởi động, chúng đăng ký các điểm cuối mạng (network endpoint) của mình vào một service registry (sổ đăng ký dịch vụ), nơi mà sau đó chúng có thể được các dịch vụ khác tìm thấy.

Tuy nhiên, ít rõ ràng hơn là liệu service discovery có thực sự đòi hỏi consensus hay không. DNS là cách truyền thống để tra cứu địa chỉ IP cho một tên dịch vụ, và nó dùng nhiều lớp caching (lưu đệm) để đạt được hiệu năng và tính sẵn sàng (availability) tốt. Các thao tác đọc từ DNS hoàn toàn không phải là linearizable, và thông thường người ta không coi là có vấn đề nếu kết quả từ một truy vấn DNS hơi cũ (stale) một chút [109]. Quan trọng hơn là DNS luôn sẵn sàng một cách đáng tin cậy và bền bỉ trước các gián đoạn mạng.

Mặc dù service discovery không đòi hỏi consensus, nhưng leader election (bầu chọn leader) thì có. Do đó, nếu hệ thống consensus của bạn đã biết leader là ai, thì việc cũng dùng thông tin đó để giúp các dịch vụ khác khám phá ra leader là ai có thể hợp lý. Cho mục đích này, một số hệ thống consensus hỗ trợ các read-only caching replica (các replica lưu đệm chỉ-đọc). Những replica này nhận một cách bất đồng bộ (asynchronously) nhật ký (log) của tất cả các quyết định của thuật toán consensus, nhưng không tham gia tích cực vào việc bỏ phiếu. Do đó, chúng có khả năng phục vụ các yêu cầu đọc vốn không cần phải linearizable.

#### Membership services (dịch vụ thành viên)

ZooKeeper và các dự án bạn hữu của nó có thể được xem là một phần của một lịch sử nghiên cứu lâu dài về membership services (dịch vụ thành viên), vốn quay ngược trở lại tận những năm 1980 và đã có tầm quan trọng cho việc xây dựng các hệ thống có độ tin cậy cao, ví dụ, cho việc kiểm soát không lưu (air traffic control) [110].

Một membership service xác định những node nào hiện đang là các thành viên hoạt động và còn sống (active and live members) của một cụm. Như chúng ta đã thấy xuyên suốt Chương 8, do các độ trễ mạng không bị chặn (unbounded network delays), không thể phát hiện một cách đáng tin cậy liệu một node khác có gặp lỗi hay không. Tuy nhiên, nếu bạn kết hợp việc phát hiện lỗi (failure detection) với consensus, các node có thể đi đến một sự đồng thuận về việc node nào nên được coi là còn sống hay không.

Vẫn có thể xảy ra trường hợp một node bị tuyên bố là đã chết một cách không chính xác bởi consensus, mặc dù thực ra nó vẫn còn sống. Nhưng dẫu vậy, việc một hệ thống có được sự đồng thuận về việc những node nào cấu thành nên membership (thành viên) hiện tại vẫn rất hữu ích. Ví dụ, việc chọn một leader có thể chỉ đơn giản nghĩa là chọn node có số thấp nhất trong số các thành viên hiện tại, nhưng cách tiếp cận này sẽ không hoạt động nếu các node khác nhau có những quan điểm phân kỳ (divergent opinions) về việc ai là các thành viên hiện tại.


## Summary (Tóm tắt)

Trong chương này, chúng ta đã xem xét các chủ đề về consistency (tính nhất quán) và consensus (sự đồng thuận) từ nhiều góc độ khác nhau. Chúng ta đã tìm hiểu sâu về linearizability (tính tuyến tính hóa), một consistency model (mô hình nhất quán) phổ biến: mục tiêu của nó là làm cho dữ liệu được nhân bản (replicated data) trông như thể chỉ có một bản sao duy nhất, và làm cho mọi thao tác tác động lên nó một cách atomic (nguyên tử, tức không thể chia cắt). Mặc dù linearizability rất hấp dẫn vì nó dễ hiểu—nó khiến cho một cơ sở dữ liệu hành xử giống như một biến trong một chương trình đơn luồng (single-threaded program)—nhưng nó có nhược điểm là chậm, đặc biệt là trong các môi trường có độ trễ mạng (network delay) lớn.

Chúng ta cũng đã khám phá causality (tính nhân quả), thứ áp đặt một thứ tự (ordering) lên các sự kiện trong một hệ thống (cái gì xảy ra trước cái gì, dựa trên nguyên nhân và kết quả). Khác với linearizability, vốn đặt tất cả các thao tác vào một dòng thời gian (timeline) duy nhất, được sắp xếp hoàn toàn theo thứ tự (totally ordered), causality cung cấp cho chúng ta một consistency model yếu hơn: một số việc có thể là concurrent (xảy ra đồng thời), vì vậy lịch sử phiên bản (version history) giống như một dòng thời gian có phân nhánh và hợp nhất (branching and merging). Causal consistency (tính nhất quán nhân quả) không có chi phí phối hợp (coordination overhead) như linearizability và ít nhạy cảm với các sự cố mạng hơn nhiều. Tuy nhiên, ngay cả khi chúng ta nắm bắt được thứ tự nhân quả (causal ordering) (ví dụ bằng cách sử dụng Lamport timestamp), chúng ta đã thấy rằng có một số việc không thể được triển khai theo cách này: trong mục “Timestamp ordering is not sufficient” ở trang 347, chúng ta đã xem xét ví dụ về việc đảm bảo rằng một tên người dùng (username) là duy nhất và từ chối các đăng ký đồng thời (concurrent registrations) cho cùng một username. Nếu một node sắp chấp nhận một đăng ký, nó cần phải bằng cách nào đó biết được rằng một node khác không đang đồng thời trong quá trình đăng ký cùng tên đó. Vấn đề này đã dẫn chúng ta đến với consensus.

Chúng ta đã thấy rằng đạt được consensus có nghĩa là quyết định một điều gì đó theo cách mà tất cả các node đều đồng ý về điều đã được quyết định, và theo cách mà quyết định đó là không thể đảo ngược (irrevocable). Qua một số tìm hiểu, hóa ra một loạt các vấn đề đa dạng thực ra có thể quy giản (reducible) về consensus và tương đương với nhau (theo nghĩa là nếu bạn có một lời giải cho một trong số chúng, bạn có thể dễ dàng biến đổi nó thành lời giải cho một trong những vấn đề còn lại). Những vấn đề tương đương như vậy bao gồm:

Linearizable compare-and-set register (thanh ghi so-sánh-và-đặt tuyến tính hóa)
: Thanh ghi (register) cần quyết định một cách atomic xem có nên đặt giá trị của nó hay không, dựa trên việc giá trị hiện tại của nó có bằng tham số được đưa ra trong thao tác hay không.

Atomic transaction commit (commit giao dịch nguyên tử)
: Một cơ sở dữ liệu phải quyết định xem có nên commit (xác nhận) hay abort (hủy bỏ) một giao dịch phân tán (distributed transaction).

Total order broadcast (quảng bá theo thứ tự toàn phần)
: Hệ thống nhắn tin (messaging system) phải quyết định thứ tự để chuyển giao (deliver) các thông điệp.

Locks and leases (khóa và thuê)
: Khi nhiều client đang đua nhau để giành lấy một lock (khóa) hoặc lease (quyền thuê), lock sẽ quyết định client nào giành được nó thành công.

Membership/coordination service (dịch vụ thành viên/phối hợp)
: Cho trước một bộ phát hiện lỗi (failure detector) (ví dụ: timeout), hệ thống phải quyết định những node nào còn sống (alive), và những node nào nên được coi là đã chết (dead) vì phiên (session) của chúng đã hết hạn.

Uniqueness constraint (ràng buộc tính duy nhất)
: Khi nhiều giao dịch đồng thời cố gắng tạo ra các bản ghi xung đột với cùng một khóa (key), ràng buộc phải quyết định cái nào được phép và cái nào sẽ thất bại với một vi phạm ràng buộc (constraint violation).

Tất cả những điều này đều đơn giản nếu bạn chỉ có một node duy nhất, hoặc nếu bạn sẵn sàng giao khả năng ra quyết định cho một node duy nhất. Đây là điều xảy ra trong một cơ sở dữ liệu single-leader (một-leader): toàn bộ quyền ra quyết định được trao cho leader, đó là lý do tại sao những cơ sở dữ liệu như vậy có khả năng cung cấp các thao tác linearizable, các uniqueness constraint, một replication log (nhật ký nhân bản) được sắp xếp hoàn toàn theo thứ tự, và nhiều hơn nữa.

Tuy nhiên, nếu leader duy nhất đó bị lỗi, hoặc nếu một sự gián đoạn mạng khiến leader không thể tiếp cận được, thì một hệ thống như vậy sẽ trở nên không thể tạo ra bất kỳ tiến triển nào. Có ba cách để xử lý tình huống đó:

1. Chờ đợi leader phục hồi, và chấp nhận rằng hệ thống sẽ bị chặn (blocked) trong thời gian chờ đợi. Nhiều coordinator (bộ điều phối) giao dịch XA/JTA chọn phương án này. Cách tiếp cận này không giải quyết hoàn toàn consensus vì nó không thỏa mãn thuộc tính termination (kết thúc): nếu leader không phục hồi, hệ thống có thể bị chặn mãi mãi.

2. Thực hiện failover (chuyển đổi dự phòng) thủ công bằng cách để con người chọn một node leader mới và cấu hình lại hệ thống để sử dụng nó. Nhiều cơ sở dữ liệu quan hệ (relational database) áp dụng cách tiếp cận này. Đây là một kiểu consensus theo kiểu “act of God” (ý trời)—người vận hành (human operator), ở bên ngoài hệ thống máy tính, đưa ra quyết định. Tốc độ của failover bị giới hạn bởi tốc độ mà con người có thể hành động, vốn thường chậm hơn so với máy tính.

3. Sử dụng một thuật toán để tự động chọn một leader mới. Cách tiếp cận này đòi hỏi một consensus algorithm (thuật toán đồng thuận), và nên sử dụng một thuật toán đã được kiểm chứng có khả năng xử lý đúng đắn các điều kiện mạng bất lợi [107].

Mặc dù một cơ sở dữ liệu single-leader có thể cung cấp linearizability mà không cần thực thi một consensus algorithm trên mỗi lần ghi (write), nó vẫn đòi hỏi consensus để duy trì vai trò lãnh đạo (leadership) của mình và cho các thay đổi lãnh đạo. Như vậy, theo một nghĩa nào đó, việc có một leader chỉ là “đá quả bóng đi chỗ khác” (kicks the can down the road): consensus vẫn cần thiết, chỉ là ở một nơi khác, và ít thường xuyên hơn. Tin tốt là các thuật toán và hệ thống fault-tolerant (chịu lỗi) cho consensus là có tồn tại, và chúng ta đã thảo luận sơ qua về chúng trong chương này.

Các công cụ như ZooKeeper đóng một vai trò quan trọng trong việc cung cấp một dịch vụ consensus, failure detection (phát hiện lỗi), và membership (quản lý thành viên) được “thuê ngoài” (outsourced) mà các ứng dụng có thể sử dụng. Nó không dễ sử dụng, nhưng tốt hơn nhiều so với việc cố gắng tự phát triển các thuật toán của riêng bạn có thể chống chịu được tất cả các vấn đề đã thảo luận trong Chương 8. Nếu bạn thấy mình muốn làm một trong những việc có thể quy giản về consensus, và bạn muốn nó có khả năng chịu lỗi, thì nên sử dụng một thứ gì đó như ZooKeeper.

Tuy vậy, không phải mọi hệ thống đều nhất thiết đòi hỏi consensus: ví dụ, các hệ thống nhân bản leaderless (không-leader) và multi-leader (đa-leader) thường không sử dụng consensus toàn cục (global consensus). Các xung đột (conflict) xảy ra trong những hệ thống này (xem “Handling Write Conflicts” ở trang 171) là một hệ quả của việc không có consensus giữa các leader khác nhau, nhưng có lẽ điều đó cũng không sao: có lẽ chúng ta chỉ đơn giản là cần xoay xở mà không có linearizability và học cách làm việc tốt hơn với dữ liệu có lịch sử phiên bản phân nhánh và hợp nhất (branching and merging version histories).

Chương này đã tham chiếu đến một khối lượng lớn các nghiên cứu về lý thuyết của các hệ thống phân tán (distributed systems). Mặc dù các bài báo lý thuyết và các chứng minh không phải lúc nào cũng dễ hiểu, và đôi khi đưa ra những giả định phi thực tế, chúng vô cùng có giá trị trong việc cung cấp thông tin cho công việc thực tiễn trong lĩnh vực này: chúng giúp chúng ta lập luận về những gì có thể và không thể làm được, và giúp chúng ta tìm ra những cách thức phản trực giác mà theo đó các hệ thống phân tán thường bị khiếm khuyết. Nếu bạn có thời gian, các tài liệu tham khảo rất đáng để khám phá.

Điều này đưa chúng ta đến phần kết của Phần II của cuốn sách này, trong đó chúng ta đã trình bày về replication (nhân bản) (Chương 5), partitioning (phân vùng) (Chương 6), transactions (giao dịch) (Chương 7), các mô hình lỗi của hệ thống phân tán (distributed system failure models) (Chương 8), và cuối cùng là consistency và consensus (Chương 9). Giờ đây khi chúng ta đã đặt một nền tảng vững chắc về lý thuyết, trong Phần III chúng ta sẽ một lần nữa quay trở lại với các hệ thống thực tiễn hơn, và thảo luận về cách xây dựng các ứng dụng mạnh mẽ từ các khối xây dựng (building blocks) không đồng nhất (heterogeneous).


