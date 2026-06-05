# Chapter 8 — The Trouble with Distributed Systems (Những rắc rối với Hệ thống Phân tán)

> Bản dịch tiếng Việt sách **"Designing Data-Intensive Applications"** (Martin Kleppmann, O'Reilly 2017). Dịch **đầy đủ, không lược bỏ** (đã qua bước verify đối chiếu); giữ nguyên thuật ngữ chuyên ngành tiếng Anh, kèm giải thích _in nghiêng_ ở những chỗ khó. Phần References được lược bỏ. Dùng cho mục đích học cá nhân.

> Này, tớ vừa gặp cậu
> Mạng thì giật lag
> Nhưng đây là dữ liệu của tớ
> Nên cứ lưu nó lại, biết đâu được
>
> —Kyle Kingsbury, _Carly Rae Jepsen and the Perils of Network Partitions_ (Carly Rae Jepsen và những hiểm họa của phân vùng mạng) (2013)

Một chủ đề lặp đi lặp lại trong vài chương vừa qua là cách các hệ thống xử lý khi mọi thứ trục trặc. Ví dụ, chúng ta đã thảo luận về failover của replica (chuyển đổi dự phòng bản sao) ("Handling Node Outages" ở trang 156), độ trễ sao chép (replication lag) ("Problems with Replication Lag" ở trang 161), và kiểm soát đồng thời (concurrency control) cho các giao dịch ("Weak Isolation Levels" ở trang 233). Khi chúng ta dần hiểu được các trường hợp biên (edge case) khác nhau có thể xảy ra trong các hệ thống thực, chúng ta sẽ xử lý chúng tốt hơn.

Tuy nhiên, mặc dù đã bàn rất nhiều về fault (lỗi), vài chương vừa qua vẫn còn quá lạc quan. Thực tế thậm chí còn đen tối hơn. Bây giờ chúng ta sẽ đẩy sự bi quan của mình lên mức tối đa và giả định rằng bất cứ điều gì có thể trục trặc thì sẽ trục trặc.[^i] (Những người vận hành hệ thống dày dạn kinh nghiệm sẽ nói với bạn rằng đó là một giả định hợp lý. Nếu bạn hỏi một cách lịch sự, có thể họ sẽ kể cho bạn vài câu chuyện đáng sợ trong khi xoa dịu những vết sẹo từ các trận chiến trong quá khứ.)

Làm việc với distributed system (hệ thống phân tán) về cơ bản khác với việc viết phần mềm trên một máy tính đơn lẻ—và khác biệt chính là có vô số cách mới mẻ và "thú vị" để mọi thứ trục trặc [1, 2]. Trong chương này, chúng ta sẽ nếm thử các vấn đề phát sinh trong thực tế, và hiểu được những điều chúng ta có thể và không thể dựa vào.

Suy cho cùng, nhiệm vụ của chúng ta với tư cách là kỹ sư là xây dựng các hệ thống làm tốt công việc của chúng (tức là đáp ứng những đảm bảo mà người dùng mong đợi), bất chấp mọi thứ trục trặc. Trong Chương 9, chúng ta sẽ xem xét một số ví dụ về các thuật toán có thể cung cấp những đảm bảo như vậy trong một distributed system. Nhưng trước hết, trong chương này, chúng ta phải hiểu những thách thức mà mình đang phải đối mặt.

Chương này là một cái nhìn tổng quan hết sức bi quan và u ám về những điều có thể trục trặc trong một distributed system. Chúng ta sẽ tìm hiểu các vấn đề về mạng ("Unreliable Networks" — mạng không đáng tin cậy, ở trang 277); các vấn đề về clock (đồng hồ) và định thời ("Unreliable Clocks" ở trang 287); và chúng ta sẽ thảo luận xem chúng có thể tránh được đến mức nào. Hậu quả của tất cả những vấn đề này khiến ta dễ mất phương hướng, vì vậy chúng ta sẽ khám phá cách suy nghĩ về trạng thái của một distributed system và cách lập luận về những điều đã xảy ra ("Knowledge, Truth, and Lies" — Kiến thức, Sự thật và Lời nói dối, ở trang 300).

## Faults and Partial Failures (Lỗi và Lỗi cục bộ)

Khi bạn viết một chương trình trên một máy tính đơn lẻ, nó thường hành xử theo một cách khá dễ đoán: hoặc nó chạy được, hoặc không. Phần mềm có lỗi (buggy) có thể tạo cảm giác rằng máy tính đôi khi "đang có một ngày tồi tệ" (một vấn đề thường được khắc phục bằng cách khởi động lại), nhưng đó hầu như chỉ là hậu quả của phần mềm được viết kém.

Không có lý do căn bản nào để phần mềm trên một máy tính đơn lẻ lại trở nên chập chờn: khi phần cứng hoạt động đúng, cùng một thao tác luôn cho ra cùng một kết quả (nó mang tính tất định — deterministic). Nếu có vấn đề phần cứng (ví dụ, hỏng bộ nhớ hoặc một đầu nối lỏng lẻo), hậu quả thường là một sự cố toàn hệ thống (ví dụ, kernel panic, "màn hình xanh chết chóc", không khởi động được). Một máy tính riêng lẻ với phần mềm tốt thường hoặc hoạt động hoàn toàn bình thường hoặc hỏng hoàn toàn, chứ không phải một trạng thái nửa vời nào đó ở giữa.

Đây là một lựa chọn có chủ đích trong thiết kế máy tính: nếu xảy ra một fault nội bộ, chúng ta thà để máy tính sập (crash) hoàn toàn còn hơn là trả về một kết quả sai, bởi vì kết quả sai rất khó và rối rắm để xử lý. Do đó, máy tính che giấu cái thực tế vật lý mờ mịt mà chúng được hiện thực hóa trên đó, và trình bày một system model (mô hình hệ thống) lý tưởng hóa vận hành với sự hoàn hảo về mặt toán học. Một lệnh CPU luôn làm cùng một việc; nếu bạn ghi dữ liệu vào bộ nhớ hoặc đĩa, dữ liệu đó vẫn còn nguyên vẹn và không bị hỏng một cách ngẫu nhiên. Mục tiêu thiết kế về việc tính toán luôn-đúng này có từ tận chiếc máy tính kỹ thuật số đầu tiên [3].

Khi bạn viết phần mềm chạy trên nhiều máy tính, được kết nối với nhau bằng một mạng, tình huống về cơ bản là khác hẳn. Trong các distributed system, chúng ta không còn vận hành trong một system model lý tưởng hóa nữa—chúng ta không còn lựa chọn nào khác ngoài việc đối mặt với thực tế hỗn độn của thế giới vật lý. Và trong thế giới vật lý, có một loạt rộng đến đáng kinh ngạc những thứ có thể trục trặc, như được minh họa bởi giai thoại này [4]:

> Trong kinh nghiệm hạn hẹp của mình, tôi đã từng đối phó với các network partition (phân vùng mạng) kéo dài trong một trung tâm dữ liệu (DC) duy nhất, các sự cố PDU [power distribution unit — bộ phân phối điện], sự cố switch, việc vô tình bật/tắt nguồn cả giá (rack) máy chủ, sự cố backbone của cả DC, sự cố mất điện của cả DC, và một bác tài xế bị hạ đường huyết lao chiếc xe bán tải Ford của mình vào hệ thống HVAC [heating, ventilation, and air conditioning — sưởi ấm, thông gió và điều hòa không khí] của một DC. Mà tôi thậm chí còn chẳng phải dân vận hành (ops guy).
>
> —Coda Hale

Trong một distributed system, rất có thể có một số phần của hệ thống bị hỏng theo một cách khó đoán nào đó, trong khi những phần khác của hệ thống vẫn hoạt động tốt. Điều này được gọi là partial failure (lỗi cục bộ). Khó khăn nằm ở chỗ partial failure mang tính bất định (nondeterministic): nếu bạn cố làm bất cứ điều gì liên quan đến nhiều node và mạng, đôi khi nó hoạt động và đôi khi lại thất bại một cách khó lường. Như chúng ta sẽ thấy, bạn thậm chí có thể không biết liệu một điều gì đó đã thành công hay không, bởi vì thời gian một thông điệp di chuyển qua mạng cũng mang tính bất định!

Chính sự bất định và khả năng xảy ra partial failure này là điều khiến distributed system trở nên khó làm việc cùng [5].

### Cloud Computing and Supercomputing

Có một dải các trường phái triết lý về cách xây dựng các hệ thống tính toán quy mô lớn:

- Ở một đầu của dải là lĩnh vực high-performance computing (HPC — tính toán hiệu năng cao). Siêu máy tính (supercomputer) với hàng nghìn CPU thường được dùng cho các tác vụ tính toán khoa học cần nhiều năng lực tính toán, chẳng hạn như dự báo thời tiết hoặc molecular dynamics (động lực học phân tử — mô phỏng chuyển động của các nguyên tử và phân tử).
- Ở đầu cực kia là cloud computing (điện toán đám mây), một khái niệm không được định nghĩa rõ ràng lắm [6] nhưng thường gắn liền với các trung tâm dữ liệu đa người thuê (multi-tenant), các máy tính phổ thông (commodity computer) được kết nối bằng một mạng IP (thường là Ethernet), việc cấp phát tài nguyên co giãn/theo nhu cầu (elastic/on-demand), và tính phí theo mức sử dụng (metered billing).
- Các trung tâm dữ liệu doanh nghiệp truyền thống nằm đâu đó giữa hai thái cực này.

Đi cùng với các trường phái triết lý này là những cách tiếp cận rất khác nhau trong việc xử lý fault. Trong một siêu máy tính, một công việc (job) thường ghi điểm kiểm tra (checkpoint) trạng thái tính toán của nó vào bộ lưu trữ bền (durable storage) theo định kỳ. Nếu một node hỏng, một giải pháp phổ biến là chỉ đơn giản dừng toàn bộ khối lượng công việc của cụm (cluster). Sau khi node bị lỗi được sửa chữa, quá trình tính toán được khởi động lại từ checkpoint gần nhất [7, 8]. Do đó, một siêu máy tính giống một máy tính đơn-node hơn là một distributed system: nó xử lý partial failure bằng cách để nó leo thang thành lỗi toàn phần (total failure)—nếu bất kỳ phần nào của hệ thống hỏng, thì cứ để mọi thứ sập (giống như một kernel panic trên một máy đơn lẻ).

Trong cuốn sách này, chúng ta tập trung vào các hệ thống dùng để hiện thực hóa các dịch vụ internet, vốn thường trông rất khác so với siêu máy tính:

- Nhiều ứng dụng liên quan đến internet là trực tuyến (online), theo nghĩa là chúng cần có khả năng phục vụ người dùng với latency (độ trễ) thấp vào bất kỳ lúc nào. Việc khiến dịch vụ không khả dụng—ví dụ, dừng cụm để sửa chữa—là không thể chấp nhận được. Ngược lại, các công việc ngoại tuyến (offline, dạng batch) như mô phỏng thời tiết có thể được dừng và khởi động lại với tác động khá nhỏ.
- Siêu máy tính thường được xây dựng từ phần cứng chuyên dụng, trong đó mỗi node khá đáng tin cậy, và các node giao tiếp thông qua bộ nhớ chia sẻ (shared memory) và remote direct memory access (RDMA — truy cập bộ nhớ trực tiếp từ xa). Mặt khác, các node trong dịch vụ đám mây được xây dựng từ những máy phổ thông (commodity machine), vốn có thể cung cấp hiệu năng tương đương với chi phí thấp hơn nhờ lợi thế kinh tế theo quy mô, nhưng cũng có tỷ lệ hỏng hóc cao hơn.
- Các mạng trung tâm dữ liệu lớn thường dựa trên IP và Ethernet, được sắp xếp theo các topology dạng Clos để cung cấp bisection bandwidth (băng thông phân đôi) cao [9]. Siêu máy tính thường dùng các topology mạng chuyên dụng, chẳng hạn như lưới (mesh) và xuyến (torus) đa chiều [10], vốn cho hiệu năng tốt hơn đối với các khối lượng công việc HPC có mẫu giao tiếp đã biết trước.
- Hệ thống càng lớn thì càng có khả năng một trong các thành phần của nó bị hỏng. Theo thời gian, những thứ hỏng được sửa và những thứ mới lại hỏng, nhưng trong một hệ thống với hàng nghìn node, hợp lý khi giả định rằng luôn có thứ gì đó đang hỏng [7]. Khi chiến lược xử lý lỗi chỉ đơn giản là bỏ cuộc, một hệ thống lớn có thể rốt cuộc dành phần lớn thời gian của nó để phục hồi từ các fault thay vì làm việc hữu ích [8].
- Nếu hệ thống có thể chịu đựng được các node bị hỏng mà vẫn tiếp tục hoạt động như một thể thống nhất, thì đó là một tính năng rất hữu ích cho việc vận hành và bảo trì: ví dụ, bạn có thể thực hiện một rolling upgrade (nâng cấp cuốn chiếu) (xem Chương 4), khởi động lại từng node một, trong khi dịch vụ vẫn tiếp tục phục vụ người dùng mà không bị gián đoạn. Trong môi trường đám mây, nếu một máy ảo (virtual machine) hoạt động không tốt, bạn có thể chỉ cần "khai tử" (kill) nó và yêu cầu một máy mới (với hy vọng rằng máy mới sẽ nhanh hơn).
- Trong một triển khai phân tán về mặt địa lý (giữ dữ liệu gần người dùng của bạn về mặt địa lý để giảm latency truy cập), việc giao tiếp rất có khả năng đi qua internet, vốn chậm và không đáng tin cậy so với các mạng cục bộ. Siêu máy tính nhìn chung giả định rằng tất cả các node của chúng đều ở gần nhau.

Nếu chúng ta muốn làm cho distributed system hoạt động, chúng ta phải chấp nhận khả năng xảy ra partial failure và xây dựng các cơ chế chịu lỗi (fault-tolerance) vào trong phần mềm. Nói cách khác, chúng ta cần xây dựng một hệ thống đáng tin cậy từ các thành phần không đáng tin cậy. (Như đã thảo luận trong "Reliability" — Độ tin cậy, ở trang 6, không có cái gọi là độ tin cậy hoàn hảo, vì vậy chúng ta sẽ cần hiểu được các giới hạn của những gì mình có thể hứa hẹn một cách thực tế.)

Ngay cả trong các hệ thống nhỏ hơn chỉ gồm vài node, việc suy nghĩ về partial failure vẫn rất quan trọng. Trong một hệ thống nhỏ, rất có khả năng phần lớn các thành phần hoạt động đúng trong phần lớn thời gian. Tuy nhiên, sớm hay muộn, một phần nào đó của hệ thống sẽ trở nên bị lỗi, và phần mềm sẽ phải xử lý nó bằng cách nào đó. Việc xử lý fault phải là một phần của thiết kế phần mềm, và bạn (với tư cách là người vận hành phần mềm) cần biết hành vi nào sẽ xảy ra với phần mềm trong trường hợp có fault.

Sẽ là không khôn ngoan nếu giả định rằng fault là hiếm gặp và cứ thế hy vọng vào điều tốt đẹp nhất. Điều quan trọng là phải cân nhắc một loạt rộng các fault có thể xảy ra—kể cả những fault khá khó xảy ra—và tạo ra những tình huống như vậy một cách nhân tạo trong môi trường kiểm thử của bạn để xem điều gì sẽ xảy ra. Trong các distributed system, sự nghi ngờ, bi quan và hoang tưởng đều có ích.

> **Xây dựng một hệ thống đáng tin cậy từ các thành phần không đáng tin cậy**
>
> Bạn có thể thắc mắc liệu điều này có hợp lý hay không—theo trực giác, có vẻ như một hệ thống chỉ có thể đáng tin cậy ngang với thành phần kém tin cậy nhất của nó (mắt xích yếu nhất). Điều này không đúng: trên thực tế, việc xây dựng một hệ thống đáng tin cậy hơn từ một nền tảng kém tin cậy hơn là một ý tưởng đã có từ lâu trong ngành tính toán [11]. Ví dụ:
>
> - Error-correcting codes (mã sửa lỗi) cho phép dữ liệu kỹ thuật số được truyền đi một cách chính xác qua một kênh truyền thông thỉnh thoảng làm sai một số bit, ví dụ do nhiễu sóng vô tuyến trên một mạng không dây [12].
> - IP (Internet Protocol) là không đáng tin cậy: nó có thể làm rớt (drop), trễ (delay), nhân bản (duplicate), hoặc sắp xếp lại thứ tự (reorder) các packet (gói tin). TCP (Transmission Control Protocol) cung cấp một tầng vận chuyển (transport layer) đáng tin cậy hơn nằm trên IP: nó đảm bảo rằng các packet bị thiếu được truyền lại, các bản trùng lặp được loại bỏ, và các packet được ráp lại theo đúng thứ tự mà chúng đã được gửi đi.
>
> Mặc dù hệ thống có thể đáng tin cậy hơn các bộ phận nền tảng của nó, luôn có một giới hạn cho việc nó có thể đáng tin cậy hơn đến mức nào. Ví dụ, error-correcting codes có thể xử lý một số lượng nhỏ các lỗi đơn bit (single-bit error), nhưng nếu tín hiệu của bạn bị nhấn chìm trong nhiễu, thì có một giới hạn căn bản cho lượng dữ liệu bạn có thể truyền qua kênh truyền thông của mình [13]. TCP có thể che giấu việc mất packet, nhân bản và sắp xếp lại thứ tự khỏi bạn, nhưng nó không thể loại bỏ một cách thần kỳ những độ trễ trong mạng.
>
> Mặc dù hệ thống cấp cao hơn và đáng tin cậy hơn này không hoàn hảo, nó vẫn hữu ích bởi vì nó lo liệu một số trong các fault cấp thấp khó nhằn, và do đó những fault còn lại thường dễ lập luận và xử lý hơn. Chúng ta sẽ khám phá vấn đề này sâu hơn trong "The end-to-end argument" (Lập luận đầu-cuối) ở trang 519.

[^i]: Với một ngoại lệ: chúng ta sẽ giả định rằng các fault là non-Byzantine (không thuộc dạng Byzantine) (xem "Byzantine Faults" ở trang 304).


## Unreliable Networks (Mạng không đáng tin cậy)

Như đã thảo luận trong phần giới thiệu của Phần II, các distributed system (hệ thống phân tán) mà chúng ta tập trung vào trong cuốn sách này là các hệ thống shared-nothing (không chia sẻ tài nguyên): tức là một nhóm máy được kết nối với nhau bằng mạng. Mạng là cách duy nhất để các máy này giao tiếp với nhau—chúng ta giả định rằng mỗi máy có bộ nhớ và đĩa riêng của nó, và một máy không thể truy cập bộ nhớ hoặc đĩa của một máy khác (ngoại trừ việc gửi yêu cầu đến một dịch vụ qua mạng).

Shared-nothing không phải là cách duy nhất để xây dựng các hệ thống, nhưng nó đã trở thành phương pháp chủ đạo để xây dựng các dịch vụ internet, vì một số lý do: nó tương đối rẻ vì không đòi hỏi phần cứng đặc biệt, nó có thể tận dụng các dịch vụ điện toán đám mây (cloud computing) đã được thương mại hóa, và nó có thể đạt được độ tin cậy (reliability) cao thông qua sự dư thừa (redundancy) trên nhiều datacenter (trung tâm dữ liệu) phân bố theo địa lý.

Internet và hầu hết các mạng nội bộ trong các datacenter (thường là Ethernet) đều là các asynchronous packet network (mạng gói bất đồng bộ). Trong loại mạng này, một node có thể gửi một thông điệp (một packet) đến một node khác, nhưng mạng không đưa ra bất kỳ đảm bảo nào về việc khi nào nó sẽ đến, hay liệu nó có đến hay không. Nếu bạn gửi một yêu cầu và mong đợi một phản hồi, nhiều thứ có thể trục trặc (một số trong đó được minh họa trong Hình 8-1):

1. Yêu cầu của bạn có thể đã bị mất (có lẽ ai đó đã rút một sợi cáp mạng).
2. Yêu cầu của bạn có thể đang chờ trong một hàng đợi và sẽ được chuyển giao sau (có lẽ mạng hoặc bên nhận đang bị quá tải).
3. Node ở xa có thể đã bị hỏng (có lẽ nó đã crash hoặc đã bị tắt nguồn).
4. Node ở xa có thể đã tạm thời ngừng phản hồi (có lẽ nó đang trải qua một garbage collection pause kéo dài; xem "Process Pauses" ở trang 295), nhưng nó sẽ bắt đầu phản hồi trở lại sau đó.
5. Node ở xa có thể đã xử lý yêu cầu của bạn, nhưng phản hồi đã bị mất trên mạng (có lẽ một network switch đã bị cấu hình sai).
6. Node ở xa có thể đã xử lý yêu cầu của bạn, nhưng phản hồi đã bị trì hoãn và sẽ được chuyển giao sau (có lẽ mạng hoặc chính máy của bạn đang bị quá tải).

_(Hình 8-1: Ba kịch bản—(a) yêu cầu bị mất, (b) node ở xa bị down, (c) phản hồi bị mất—đều trông giống hệt nhau với bên gửi.)_

**Hình 8-1.** _Nếu bạn gửi một yêu cầu và không nhận được phản hồi, thì không thể phân biệt được liệu (a) yêu cầu đã bị mất, (b) node ở xa đang down, hay (c) phản hồi đã bị mất._

Bên gửi thậm chí không thể biết được liệu packet có được chuyển giao hay không: lựa chọn duy nhất là để bên nhận gửi một thông điệp phản hồi, mà thông điệp này đến lượt nó cũng có thể bị mất hoặc bị trì hoãn. Những vấn đề này là không thể phân biệt được trong một mạng bất đồng bộ: thông tin duy nhất mà bạn có là bạn vẫn chưa nhận được phản hồi. Nếu bạn gửi một yêu cầu đến một node khác và không nhận được phản hồi, thì không thể nói được lý do tại sao.

Cách thông thường để xử lý vấn đề này là một timeout (thời gian chờ tối đa): sau một khoảng thời gian nào đó, bạn ngừng chờ đợi và giả định rằng phản hồi sẽ không đến. Tuy nhiên, khi một timeout xảy ra, bạn vẫn không biết được liệu node ở xa có nhận được yêu cầu của bạn hay không (và nếu yêu cầu vẫn còn nằm trong hàng đợi ở đâu đó, nó vẫn có thể được chuyển giao đến bên nhận, ngay cả khi bên gửi đã từ bỏ nó).

### Network Faults in Practice (Lỗi mạng trong thực tế)

Chúng ta đã xây dựng các mạng máy tính trong nhiều thập kỷ—người ta có thể hy vọng rằng đến giờ chúng ta đã tìm ra cách để làm cho chúng đáng tin cậy. Tuy nhiên, có vẻ như chúng ta vẫn chưa thành công.

Có một số nghiên cứu mang tính hệ thống, và rất nhiều bằng chứng mang tính giai thoại, cho thấy rằng các vấn đề về mạng có thể phổ biến đến mức đáng ngạc nhiên, ngay cả trong các môi trường được kiểm soát như một datacenter được vận hành bởi một công ty [14]. Một nghiên cứu trong một datacenter cỡ trung bình đã phát hiện khoảng 12 lỗi mạng mỗi tháng, trong đó một nửa làm mất kết nối một máy đơn lẻ, và một nửa làm mất kết nối toàn bộ một rack (giá đỡ máy chủ) [15]. Một nghiên cứu khác đã đo lường tỷ lệ lỗi của các thành phần như top-of-rack switch, aggregation switch, và load balancer (bộ cân bằng tải) [16]. Nó phát hiện rằng việc bổ sung thiết bị mạng dư thừa không làm giảm lỗi nhiều như bạn có thể hy vọng, vì nó không phòng tránh được lỗi do con người (ví dụ, các switch bị cấu hình sai), vốn là một nguyên nhân chính gây ra sự cố ngừng hoạt động (outage).

Các dịch vụ public cloud (đám mây công cộng) như EC2 nổi tiếng là thường xuyên có các trục trặc mạng thoáng qua (transient) [14], và các mạng datacenter riêng được quản lý tốt có thể là những môi trường ổn định hơn. Tuy nhiên, không ai miễn nhiễm với các vấn đề mạng: ví dụ, một vấn đề trong quá trình nâng cấp phần mềm cho một switch có thể kích hoạt một sự tái cấu hình topology (cấu trúc liên kết) mạng, trong thời gian đó các packet mạng có thể bị trì hoãn hơn một phút [17]. Cá mập có thể cắn các sợi cáp ngầm dưới biển và làm hỏng chúng [18]. Các lỗi đáng ngạc nhiên khác bao gồm một network interface (giao diện mạng) đôi khi làm rớt tất cả các packet đi vào nhưng lại gửi các packet đi ra một cách thành công [19]: chỉ vì một liên kết mạng hoạt động theo một chiều không đảm bảo rằng nó cũng đang hoạt động theo chiều ngược lại.

> **Network partitions (Phân tách mạng)**
>
> Khi một phần của mạng bị cắt đứt khỏi phần còn lại do một lỗi mạng, điều đó đôi khi được gọi là network partition (phân tách mạng) hay netsplit. Trong cuốn sách này, chúng ta nói chung sẽ dùng thuật ngữ tổng quát hơn là network fault (lỗi mạng), để tránh nhầm lẫn với các partition (shard, tức phân mảnh) của một hệ thống lưu trữ, như đã thảo luận trong Chương 6.

Ngay cả khi các lỗi mạng hiếm khi xảy ra trong môi trường của bạn, việc các lỗi có thể xảy ra có nghĩa là phần mềm của bạn cần phải có khả năng xử lý chúng. Bất cứ khi nào có bất kỳ giao tiếp nào diễn ra qua mạng, nó đều có thể thất bại—không có cách nào tránh khỏi điều đó.

Nếu việc xử lý lỗi đối với các lỗi mạng không được định nghĩa và kiểm thử, những điều tồi tệ một cách tùy tiện có thể xảy ra: ví dụ, cluster (cụm) có thể trở nên bị deadlock (bế tắc) và vĩnh viễn không thể phục vụ các yêu cầu, ngay cả khi mạng đã phục hồi [20], hoặc thậm chí nó có thể xóa toàn bộ dữ liệu của bạn [21]. Nếu phần mềm bị đặt vào một tình huống không lường trước, nó có thể làm những điều bất ngờ một cách tùy tiện.

Xử lý các lỗi mạng không nhất thiết có nghĩa là dung thứ (tolerating) chúng: nếu mạng của bạn thường khá đáng tin cậy, một cách tiếp cận hợp lệ có thể chỉ đơn giản là hiển thị một thông báo lỗi cho người dùng trong khi mạng của bạn đang gặp vấn đề. Tuy nhiên, bạn cần phải biết phần mềm của bạn phản ứng như thế nào với các vấn đề mạng và đảm bảo rằng hệ thống có thể phục hồi từ chúng. Việc cố ý kích hoạt các vấn đề mạng và kiểm thử phản ứng của hệ thống có thể là điều hợp lý (đây là ý tưởng đằng sau Chaos Monkey; xem "Reliability" ở trang 6).

### Detecting Faults (Phát hiện lỗi)

Nhiều hệ thống cần tự động phát hiện các node bị lỗi. Ví dụ:

- Một load balancer cần ngừng gửi các yêu cầu đến một node đã chết (tức là, đưa nó ra khỏi vòng luân chuyển).
- Trong một cơ sở dữ liệu phân tán với single-leader replication (sao chép một leader), nếu leader bị hỏng, một trong các follower cần được thăng cấp để trở thành leader mới (xem "Handling Node Outages" ở trang 156).

Đáng tiếc, sự không chắc chắn về mạng khiến cho việc nói được liệu một node có đang hoạt động hay không trở nên khó khăn. Trong một số hoàn cảnh cụ thể, bạn có thể nhận được một số phản hồi để nói cho bạn biết một cách tường minh rằng có điều gì đó không hoạt động:

- Nếu bạn có thể tiếp cận được cái máy mà node đáng lẽ phải đang chạy trên đó, nhưng không có process (tiến trình) nào đang lắng nghe trên cổng đích (ví dụ, vì process đã crash), thì hệ điều hành sẽ giúp đỡ bằng cách đóng hoặc từ chối các kết nối TCP bằng việc gửi lại một packet RST hoặc FIN. Tuy nhiên, nếu node bị crash trong khi nó đang xử lý yêu cầu của bạn, bạn không có cách nào biết được có bao nhiêu dữ liệu thực sự đã được node ở xa xử lý [22].
- Nếu một process của node bị crash (hoặc đã bị một quản trị viên kill, tức là buộc dừng) nhưng hệ điều hành của node vẫn đang chạy, một script (kịch bản) có thể thông báo cho các node khác về việc crash để một node khác có thể tiếp quản một cách nhanh chóng mà không phải chờ một timeout hết hạn. Ví dụ, HBase làm điều này [23].
- Nếu bạn có quyền truy cập vào giao diện quản lý của các network switch trong datacenter của bạn, bạn có thể truy vấn chúng để phát hiện các lỗi liên kết ở cấp độ phần cứng (ví dụ, nếu máy ở xa đã bị tắt nguồn). Lựa chọn này bị loại trừ nếu bạn đang kết nối qua internet, hoặc nếu bạn đang ở trong một datacenter dùng chung mà không có quyền truy cập vào chính các switch, hoặc nếu bạn không thể tiếp cận giao diện quản lý do một vấn đề mạng.
- Nếu một router chắc chắn rằng địa chỉ IP mà bạn đang cố kết nối đến là không thể tiếp cận được, nó có thể trả lời cho bạn bằng một packet ICMP Destination Unreachable (Đích đến không thể tiếp cận). Tuy nhiên, router cũng không có khả năng phát hiện lỗi thần kỳ nào—nó chịu các giới hạn giống như các thành phần tham gia khác của mạng.

Phản hồi nhanh chóng về việc một node ở xa đang down là hữu ích, nhưng bạn không thể trông cậy vào nó. Ngay cả khi TCP xác nhận rằng một packet đã được chuyển giao, ứng dụng có thể đã crash trước khi xử lý nó. Nếu bạn muốn chắc chắn rằng một yêu cầu đã thành công, bạn cần một phản hồi tích cực (positive response) từ chính ứng dụng [24].

Ngược lại, nếu có điều gì đó trục trặc, bạn có thể nhận được một phản hồi lỗi ở một tầng nào đó của ngăn xếp (stack), nhưng nói chung bạn phải giả định rằng bạn sẽ không nhận được phản hồi nào cả. Bạn có thể thử lại (retry) một vài lần (TCP thử lại một cách trong suốt, nhưng bạn cũng có thể thử lại ở cấp độ ứng dụng), chờ một timeout trôi qua, và cuối cùng tuyên bố node đã chết nếu bạn không nghe thấy phản hồi trong khoảng thời gian timeout.


### Timeouts and Unbounded Delays (Timeout và độ trễ không có giới hạn)

Nếu timeout (thời gian chờ tối đa) là cách chắc chắn duy nhất để phát hiện một fault, thì timeout nên dài bao lâu? Đáng tiếc là không có câu trả lời đơn giản nào.

Một timeout dài nghĩa là phải chờ lâu cho đến khi một node được tuyên bố là đã chết (và trong khoảng thời gian này, người dùng có thể phải chờ hoặc thấy các thông báo lỗi). Một timeout ngắn phát hiện fault nhanh hơn, nhưng kéo theo rủi ro cao hơn là tuyên bố nhầm một node đã chết trong khi thực tế nó chỉ bị chậm tạm thời (ví dụ, do một đợt tăng tải đột biến trên node đó hoặc trên mạng).

Tuyên bố sớm rằng một node đã chết là điều đầy rắc rối: nếu node thực ra vẫn sống và đang ở giữa lúc thực hiện một hành động nào đó (chẳng hạn, gửi một email), và một node khác tiếp quản, thì hành động đó có thể rốt cuộc bị thực hiện hai lần. Chúng ta sẽ thảo luận vấn đề này chi tiết hơn trong "Knowledge, Truth, and Lies" ở trang 300, và trong Chương 9 và 11.

Khi một node được tuyên bố là đã chết, các trách nhiệm của nó cần được chuyển giao cho các node khác, điều này đặt thêm tải lên các node khác và lên mạng. Nếu hệ thống vốn đã đang chật vật với tải cao, việc tuyên bố sớm rằng các node đã chết có thể làm cho vấn đề tệ hơn. Cụ thể, có thể xảy ra trường hợp node thực ra không chết mà chỉ phản hồi chậm do quá tải; việc chuyển tải của nó sang các node khác có thể gây ra một cascading failure (lỗi lan truyền theo dây chuyền) (trong trường hợp cực đoan, mọi node đều tuyên bố lẫn nhau là đã chết, và mọi thứ ngừng hoạt động).

Hãy hình dung một hệ thống giả định với một mạng đảm bảo độ trễ tối đa cho các packet (gói tin) — mọi packet hoặc được phân phối trong một khoảng thời gian d nào đó, hoặc bị mất, nhưng việc phân phối không bao giờ mất quá d. Hơn nữa, giả sử bạn có thể đảm bảo rằng một node không bị lỗi luôn xử lý một request (yêu cầu) trong một khoảng thời gian r nào đó. Trong trường hợp này, bạn có thể đảm bảo rằng mọi request thành công sẽ nhận được phản hồi trong khoảng thời gian 2d + r — và nếu bạn không nhận được phản hồi trong khoảng thời gian đó, bạn biết rằng hoặc mạng, hoặc node ở xa, đang không hoạt động. Nếu điều này là đúng, thì 2d + r sẽ là một giá trị timeout hợp lý để dùng.

Đáng tiếc, hầu hết các hệ thống mà chúng ta làm việc cùng đều không có một trong hai đảm bảo đó: các mạng asynchronous (bất đồng bộ) có unbounded delay (độ trễ không có giới hạn) (tức là chúng cố gắng phân phối các packet nhanh nhất có thể, nhưng không có giới hạn trên về thời gian mà một packet có thể mất để đến nơi), và hầu hết các bản hiện thực server (máy chủ) không thể đảm bảo rằng chúng có thể xử lý các request trong một khoảng thời gian tối đa nào đó (xem "Response time guarantees" ở trang 298). Đối với việc phát hiện lỗi, việc hệ thống nhanh trong phần lớn thời gian là không đủ: nếu timeout của bạn thấp, thì chỉ một đợt tăng đột biến nhất thời trong thời gian khứ hồi (round-trip time) là đủ để làm hệ thống mất thăng bằng.

#### Network congestion and queueing (Tắc nghẽn mạng và hàng đợi)

Khi lái xe, thời gian di chuyển trên các mạng lưới đường bộ thường biến thiên nhiều nhất là do tắc nghẽn giao thông. Tương tự như vậy, sự biến thiên của độ trễ packet trên các mạng máy tính thường nhất là do queueing (xếp hàng/hàng đợi) [25]:

• Nếu nhiều node khác nhau đồng thời cố gắng gửi các packet đến cùng một đích, network switch (bộ chuyển mạch mạng) phải xếp chúng vào hàng đợi và nạp chúng vào liên kết mạng đến đích từng cái một (như minh họa trong Hình 8-2). Trên một liên kết mạng bận rộn, một packet có thể phải chờ một lúc cho đến khi nó có được một khe (slot) (điều này được gọi là network congestion — tắc nghẽn mạng). Nếu có quá nhiều dữ liệu đến khiến hàng đợi của switch bị đầy, packet sẽ bị loại bỏ (drop), nên nó cần được gửi lại — dù cho mạng đang hoạt động tốt.

• Khi một packet đến được máy đích, nếu tất cả các nhân CPU (CPU core) hiện đang bận, request đến từ mạng sẽ bị hệ điều hành xếp vào hàng đợi cho đến khi ứng dụng sẵn sàng xử lý nó. Tùy thuộc vào tải trên máy, điều này có thể mất một khoảng thời gian tùy ý.

• Trong các môi trường ảo hóa (virtualized environment), một hệ điều hành đang chạy thường bị tạm dừng (paused) trong hàng chục mili-giây trong khi một máy ảo khác sử dụng một nhân CPU. Trong khoảng thời gian này, máy ảo (VM) không thể tiêu thụ bất kỳ dữ liệu nào từ mạng, nên dữ liệu đến bị xếp hàng đợi (đệm/buffered) bởi virtual machine monitor (bộ giám sát máy ảo) [26], càng làm tăng thêm sự biến thiên của độ trễ mạng.

• TCP thực hiện flow control (kiểm soát luồng) (còn được gọi là congestion avoidance — tránh tắc nghẽn, hoặc backpressure — áp lực ngược), trong đó một node tự giới hạn tốc độ gửi của chính mình để tránh làm quá tải một liên kết mạng hoặc node nhận [27]. Điều này nghĩa là có thêm việc xếp hàng đợi ở phía gửi ngay cả trước khi dữ liệu đi vào mạng.

_(Hình 8-2: Nhiều máy gửi lưu lượng mạng đến cùng một đích, hàng đợi của switch có thể bị đầy. Ở đây, các cổng 1, 2 và 4 đều đang cố gửi packet đến cổng 3.)_

**Hình 8-2.** Nếu nhiều máy gửi lưu lượng mạng đến cùng một đích, hàng đợi của switch của nó có thể bị đầy. Ở đây, các cổng 1, 2 và 4 đều đang cố gắng gửi các packet đến cổng 3.

Hơn nữa, TCP coi một packet là đã mất nếu nó không được báo nhận (acknowledged) trong một timeout nào đó (được tính toán từ các round-trip time quan sát được), và các packet bị mất sẽ tự động được truyền lại (retransmitted). Mặc dù ứng dụng không thấy việc mất packet và truyền lại, nó vẫn thấy độ trễ do hậu quả đó (việc chờ timeout hết hạn, rồi chờ packet được truyền lại được báo nhận).

> **TCP Versus UDP (TCP so với UDP)**
>
> Một số ứng dụng nhạy cảm với độ trễ (latency-sensitive), chẳng hạn như hội nghị truyền hình (videoconferencing) và Voice over IP (VoIP — thoại qua giao thức IP), sử dụng UDP thay vì TCP. Đó là một sự đánh đổi giữa độ tin cậy và sự biến thiên của độ trễ: vì UDP không thực hiện flow control và không truyền lại các packet bị mất, nó tránh được một số nguyên nhân gây ra độ trễ mạng biến thiên (mặc dù nó vẫn dễ bị ảnh hưởng bởi hàng đợi của switch và các độ trễ do lập lịch — scheduling delays).
>
> UDP là một lựa chọn tốt trong các tình huống mà dữ liệu bị trễ là vô giá trị. Ví dụ, trong một cuộc gọi điện thoại VoIP, có lẽ không có đủ thời gian để truyền lại một packet bị mất trước khi dữ liệu của nó đến hạn được phát qua loa. Trong trường hợp này, không có ích gì khi truyền lại packet — thay vào đó ứng dụng phải lấp đầy khe thời gian của packet bị thiếu bằng sự im lặng (gây ra một sự gián đoạn ngắn trong âm thanh) và tiếp tục đi trong luồng (stream). Việc thử lại xảy ra ở tầng con người thay vì vậy. ("Bạn có thể nhắc lại điều đó được không? Âm thanh vừa bị mất một lúc.")

Tất cả các yếu tố này đều góp phần vào sự biến thiên của độ trễ mạng. Các độ trễ do xếp hàng đợi (queueing delays) có một phạm vi đặc biệt rộng khi một hệ thống ở gần công suất tối đa của nó: một hệ thống có nhiều công suất dư thừa có thể dễ dàng làm cạn các hàng đợi, trong khi ở một hệ thống được sử dụng cao độ, các hàng đợi dài có thể tích tụ rất nhanh.

Trong các đám mây công cộng (public cloud) và các trung tâm dữ liệu đa người thuê (multi-tenant datacenter), các tài nguyên được chia sẻ giữa nhiều khách hàng: các liên kết mạng và switch, và thậm chí giao diện mạng (network interface) và các CPU của mỗi máy (khi chạy trên các máy ảo), đều được chia sẻ. Các khối lượng công việc theo lô (batch workload) như MapReduce (xem Chương 10) có thể dễ dàng làm bão hòa các liên kết mạng. Vì bạn không có quyền kiểm soát hay sự hiểu biết nào về việc các khách hàng khác sử dụng các tài nguyên dùng chung, độ trễ mạng có thể biến thiên rất lớn nếu ai đó ở gần bạn (một "hàng xóm ồn ào" — noisy neighbor) đang sử dụng nhiều tài nguyên [28, 29].

Trong các môi trường như vậy, bạn chỉ có thể chọn timeout một cách thực nghiệm: đo phân bố của các round-trip time mạng trong một khoảng thời gian kéo dài, và trên nhiều máy, để xác định sự biến thiên kỳ vọng của các độ trễ. Sau đó, có tính đến các đặc điểm của ứng dụng của bạn, bạn có thể xác định một sự đánh đổi thích hợp giữa độ trễ phát hiện lỗi (failure detection delay) và rủi ro về các timeout sớm.

Thậm chí còn tốt hơn, thay vì sử dụng các timeout hằng số được cấu hình sẵn, các hệ thống có thể liên tục đo các thời gian phản hồi và sự biến thiên của chúng (jitter — độ rung/dao động), và tự động điều chỉnh các timeout theo phân bố thời gian phản hồi quan sát được. Điều này có thể được thực hiện bằng một Phi Accrual failure detector (bộ phát hiện lỗi kiểu Phi Accrual) [30], được sử dụng chẳng hạn trong Akka và Cassandra [31]. Các timeout truyền lại của TCP (TCP retransmission timeouts) cũng hoạt động một cách tương tự [27].

### Synchronous Versus Asynchronous Networks (Mạng đồng bộ so với mạng bất đồng bộ)

Các distributed system sẽ đơn giản hơn nhiều nếu chúng ta có thể tin cậy rằng mạng sẽ phân phối các packet với một độ trễ tối đa cố định nào đó, và không làm mất packet. Tại sao chúng ta không thể giải quyết điều này ở tầng phần cứng và làm cho mạng trở nên đáng tin cậy để phần mềm không cần phải lo lắng về nó?

Để trả lời câu hỏi này, sẽ thú vị khi so sánh các mạng trung tâm dữ liệu với mạng điện thoại cố định truyền thống (không phải di động, không phải VoIP), vốn cực kỳ đáng tin cậy: các khung âm thanh (audio frame) bị trễ và các cuộc gọi bị rớt là rất hiếm. Một cuộc gọi điện thoại đòi hỏi một độ trễ đầu-cuối (end-to-end latency) thấp một cách ổn định và đủ băng thông để truyền các mẫu âm thanh (audio sample) của giọng nói của bạn. Chẳng phải sẽ thật tuyệt nếu có được độ tin cậy và khả năng dự đoán tương tự trong các mạng máy tính hay sao?

Khi bạn thực hiện một cuộc gọi qua mạng điện thoại, nó thiết lập một circuit (mạch/kênh): một lượng băng thông cố định, được đảm bảo, được cấp phát cho cuộc gọi, dọc theo toàn bộ tuyến đường giữa hai người gọi. Circuit này được duy trì cho đến khi cuộc gọi kết thúc [32]. Ví dụ, một mạng ISDN chạy ở một tốc độ cố định là 4.000 khung (frame) mỗi giây. Khi một cuộc gọi được thiết lập, nó được cấp phát 16 bit không gian trong mỗi khung (theo mỗi hướng). Như vậy, trong suốt thời gian của cuộc gọi, mỗi bên được đảm bảo có khả năng gửi đúng 16 bit dữ liệu âm thanh mỗi 250 micro-giây [33, 34].

Loại mạng này là synchronous (đồng bộ): ngay cả khi dữ liệu đi qua nhiều bộ định tuyến (router), nó không phải chịu việc xếp hàng đợi, bởi vì 16 bit không gian cho cuộc gọi đã được dành riêng (reserved) trong chặng (hop) tiếp theo của mạng. Và bởi vì không có việc xếp hàng đợi, độ trễ đầu-cuối tối đa của mạng là cố định. Chúng ta gọi đây là một bounded delay (độ trễ có giới hạn).

#### Can we not simply make network delays predictable? (Chúng ta có thể đơn giản làm cho độ trễ mạng có thể dự đoán được hay không?)

Lưu ý rằng một circuit trong mạng điện thoại rất khác với một kết nối TCP: một circuit là một lượng băng thông được dành riêng cố định mà không ai khác có thể sử dụng trong khi circuit còn được thiết lập, trong khi các packet của một kết nối TCP sử dụng một cách cơ hội (opportunistically) bất kỳ băng thông mạng nào đang sẵn có. Bạn có thể đưa cho TCP một khối dữ liệu có kích thước thay đổi (ví dụ, một email hoặc một trang web), và nó sẽ cố gắng truyền khối đó trong thời gian ngắn nhất có thể. Trong khi một kết nối TCP đang nhàn rỗi (idle), nó không sử dụng băng thông nào.[^ii]

Nếu các mạng trung tâm dữ liệu và internet là các mạng chuyển mạch kênh (circuit-switched network), thì sẽ có khả năng thiết lập một round-trip time tối đa được đảm bảo khi một circuit được thiết lập. Tuy nhiên, chúng không phải vậy: Ethernet và IP là các giao thức chuyển mạch gói (packet-switched protocol), vốn phải chịu việc xếp hàng đợi và do đó có các unbounded delay trong mạng. Các giao thức này không có khái niệm về một circuit.

Tại sao các mạng trung tâm dữ liệu và internet sử dụng chuyển mạch gói (packet switching)? Câu trả lời là chúng được tối ưu hóa cho lưu lượng dạng bùng nổ (bursty traffic). Một circuit thì tốt cho một cuộc gọi âm thanh hoặc video, vốn cần truyền một số lượng bit khá ổn định mỗi giây trong suốt thời gian của cuộc gọi. Mặt khác, việc yêu cầu một trang web, gửi một email, hoặc truyền một tập tin thì không có một yêu cầu băng thông cụ thể nào — chúng ta chỉ muốn nó hoàn thành nhanh nhất có thể.

Nếu bạn muốn truyền một tập tin qua một circuit, bạn sẽ phải đoán một mức cấp phát băng thông. Nếu bạn đoán quá thấp, việc truyền sẽ chậm một cách không cần thiết, để lại công suất mạng không được sử dụng. Nếu bạn đoán quá cao, circuit không thể được thiết lập (vì mạng không thể cho phép một circuit được tạo ra nếu mức cấp phát băng thông của nó không thể được đảm bảo). Như vậy, việc sử dụng các circuit cho việc truyền dữ liệu dạng bùng nổ làm lãng phí công suất mạng và làm cho việc truyền chậm một cách không cần thiết. Ngược lại, TCP điều chỉnh một cách động (dynamically) tốc độ truyền dữ liệu theo công suất mạng sẵn có.

Đã có một số nỗ lực xây dựng các mạng lai (hybrid network) hỗ trợ cả chuyển mạch kênh lẫn chuyển mạch gói, chẳng hạn như ATM.[^iii] InfiniBand có một số điểm tương đồng [35]: nó hiện thực flow control đầu-cuối ở tầng liên kết (link layer), điều này làm giảm nhu cầu xếp hàng đợi trong mạng, mặc dù nó vẫn có thể phải chịu các độ trễ do tắc nghẽn liên kết (link congestion) [36]. Với việc sử dụng cẩn thận quality of service (QoS — chất lượng dịch vụ, việc ưu tiên và lập lịch các packet) và admission control (kiểm soát nạp vào, việc giới hạn tốc độ của các bên gửi), thì có khả năng mô phỏng chuyển mạch kênh trên các mạng gói, hoặc cung cấp độ trễ có giới hạn về mặt thống kê (statistically bounded delay) [25, 32].

> **Latency and Resource Utilization (Độ trễ và mức sử dụng tài nguyên)**
>
> Một cách tổng quát hơn, bạn có thể nghĩ về các độ trễ biến thiên như là một hệ quả của việc phân chia tài nguyên một cách động (dynamic resource partitioning).
>
> Giả sử bạn có một sợi dây (wire) giữa hai bộ chuyển mạch điện thoại có thể tải tối đa 10.000 cuộc gọi đồng thời. Mỗi circuit được chuyển mạch qua sợi dây này chiếm một trong các khe gọi đó. Như vậy, bạn có thể nghĩ về sợi dây như một tài nguyên có thể được chia sẻ bởi tối đa 10.000 người dùng đồng thời. Tài nguyên này được chia ra theo một cách tĩnh (static): ngay cả khi bạn là cuộc gọi duy nhất trên sợi dây ngay lúc này, và tất cả 9.999 khe còn lại đều không được sử dụng, circuit của bạn vẫn được cấp phát cùng một lượng băng thông cố định như khi sợi dây được sử dụng đầy đủ.
>
> Ngược lại, internet chia sẻ băng thông mạng một cách động. Các bên gửi đẩy và chen lấn lẫn nhau để đưa các packet của họ qua sợi dây nhanh nhất có thể, và các network switch quyết định gửi packet nào (tức là việc cấp phát băng thông) từ thời điểm này sang thời điểm khác. Cách tiếp cận này có nhược điểm là việc xếp hàng đợi, nhưng ưu điểm là nó tối đa hóa mức sử dụng của sợi dây. Sợi dây có một chi phí cố định, nên nếu bạn sử dụng nó tốt hơn, mỗi byte bạn gửi qua sợi dây sẽ rẻ hơn.
>
> Một tình huống tương tự nảy sinh với các CPU: nếu bạn chia sẻ mỗi nhân CPU một cách động giữa nhiều luồng (thread), thì một luồng đôi khi phải chờ trong hàng đợi chạy (run queue) của hệ điều hành trong khi một luồng khác đang chạy, nên một luồng có thể bị tạm dừng trong những khoảng thời gian khác nhau. Tuy nhiên, điều này sử dụng phần cứng tốt hơn so với khi bạn cấp phát một số chu kỳ CPU (CPU cycle) tĩnh cho mỗi luồng (xem "Response time guarantees" ở trang 298). Mức sử dụng phần cứng tốt hơn cũng là một động lực đáng kể cho việc sử dụng các máy ảo.
>
> Các đảm bảo về độ trễ (latency guarantee) là khả thi trong một số môi trường nhất định, nếu các tài nguyên được phân chia một cách tĩnh (ví dụ, phần cứng chuyên dụng và các mức cấp phát băng thông độc quyền). Tuy nhiên, điều đó đi kèm với cái giá là mức sử dụng bị giảm — nói cách khác, nó đắt đỏ hơn. Mặt khác, việc đa người thuê (multi-tenancy) với việc phân chia tài nguyên động cung cấp mức sử dụng tốt hơn, nên nó rẻ hơn, nhưng nó có nhược điểm là các độ trễ biến thiên.
>
> Các độ trễ biến thiên trong các mạng không phải là một quy luật của tự nhiên, mà chỉ đơn giản là kết quả của một sự đánh đổi chi phí/lợi ích.

Tuy nhiên, loại quality of service như vậy hiện tại không được bật trong các trung tâm dữ liệu đa người thuê và các đám mây công cộng, hoặc khi giao tiếp qua internet.[^iv] Công nghệ hiện đang được triển khai không cho phép chúng ta đưa ra bất kỳ đảm bảo nào về độ trễ hoặc độ tin cậy của mạng: chúng ta phải giả định rằng network congestion, việc xếp hàng đợi, và các unbounded delay sẽ xảy ra. Do đó, không có giá trị "đúng" nào cho các timeout — chúng cần được xác định một cách thực nghiệm.

[^ii]: Có lẽ trừ một packet keepalive (giữ kết nối) thỉnh thoảng, nếu TCP keepalive được bật.

[^iii]: Asynchronous Transfer Mode (ATM — Phương thức truyền không đồng bộ) là một đối thủ cạnh tranh của Ethernet vào những năm 1980 [32], nhưng nó đã không được áp dụng nhiều bên ngoài các switch lõi của mạng điện thoại. Nó không liên quan gì đến máy rút tiền tự động (automatic teller machine, còn được gọi là cash machine), dù chia sẻ chung một từ viết tắt. Có lẽ, trong một vũ trụ song song nào đó, internet được xây dựng dựa trên một thứ gì đó giống như ATM — trong vũ trụ đó, các cuộc gọi video qua internet có lẽ đáng tin cậy hơn nhiều so với trong vũ trụ của chúng ta, bởi vì chúng không phải chịu các packet bị rớt và bị trễ.


## Unreliable Clocks (Đồng hồ không đáng tin cậy)

Clock (đồng hồ) và thời gian là quan trọng. Các ứng dụng phụ thuộc vào clock theo nhiều cách khác nhau để trả lời những câu hỏi như sau:

1. Yêu cầu (request) này đã hết thời gian chờ (timed out) hay chưa?
2. Thời gian phản hồi (response time) ở phân vị thứ 99 (99th percentile) của dịch vụ này là bao nhiêu?
3. Trung bình dịch vụ này đã xử lý bao nhiêu truy vấn mỗi giây (queries per second) trong năm phút vừa qua?
4. Người dùng đã dành bao nhiêu thời gian trên trang web của chúng ta?
5. Bài viết này được xuất bản khi nào?
6. Email nhắc nhở nên được gửi vào ngày và giờ nào?
7. Mục cache (cache entry) này hết hạn khi nào?
8. Dấu thời gian (timestamp) trên thông báo lỗi này trong tệp log là gì?

Các ví dụ 1–4 đo lường khoảng thời gian (duration) (ví dụ, khoảng thời gian giữa lúc một yêu cầu được gửi đi và lúc một phản hồi được nhận về), trong khi các ví dụ 5–8 mô tả các thời điểm (points in time) (các sự kiện xảy ra vào một ngày cụ thể, tại một thời điểm cụ thể).

Trong một distributed system (hệ thống phân tán), thời gian là một vấn đề phức tạp, bởi vì giao tiếp không diễn ra tức thời: cần có thời gian để một thông điệp đi qua mạng từ máy này sang máy khác. Thời điểm một thông điệp được nhận luôn muộn hơn thời điểm nó được gửi, nhưng do độ trễ thay đổi (variable delays) trong mạng, chúng ta không biết muộn hơn bao nhiêu. Sự thật này đôi khi khiến việc xác định thứ tự xảy ra của các sự việc trở nên khó khăn khi có nhiều máy tham gia.

Hơn nữa, mỗi máy trên mạng có clock riêng của nó, đó là một thiết bị phần cứng thực sự: thường là một bộ dao động tinh thể thạch anh (quartz crystal oscillator). Các thiết bị này không hoàn toàn chính xác, vì vậy mỗi máy có khái niệm thời gian riêng của nó, có thể nhanh hơn hoặc chậm hơn một chút so với các máy khác. Có thể đồng bộ hóa các clock ở một mức độ nào đó: cơ chế được sử dụng phổ biến nhất là Network Time Protocol (NTP) (Giao thức Thời gian Mạng), cho phép clock của máy tính được điều chỉnh theo thời gian được báo cáo bởi một nhóm máy chủ [37]. Đến lượt mình, các máy chủ này lấy thời gian của chúng từ một nguồn thời gian chính xác hơn, chẳng hạn như một bộ thu GPS (GPS receiver).

### Monotonic Versus Time-of-Day Clocks (Đồng hồ đơn điệu so với Đồng hồ thời gian trong ngày)

Các máy tính hiện đại có ít nhất hai loại clock khác nhau: một time-of-day clock (đồng hồ thời gian trong ngày) và một monotonic clock (đồng hồ đơn điệu). Mặc dù cả hai đều đo thời gian, nhưng điều quan trọng là phải phân biệt hai loại này, vì chúng phục vụ những mục đích khác nhau.

#### Time-of-day clocks (Đồng hồ thời gian trong ngày)

Một time-of-day clock làm điều mà bạn trực giác mong đợi ở một chiếc đồng hồ: nó trả về ngày và giờ hiện tại theo một loại lịch nào đó (còn được gọi là wall-clock time — thời gian theo đồng hồ treo tường). Ví dụ, `clock_gettime(CLOCK_REALTIME)` trên Linux[^v] và `System.currentTimeMillis()` trong Java trả về số giây (hoặc mili giây) kể từ epoch (mốc thời gian): nửa đêm UTC ngày 1 tháng 1 năm 1970, theo lịch Gregory, không tính các leap second (giây nhuận). Một số hệ thống sử dụng các ngày khác làm điểm tham chiếu của chúng.

Các time-of-day clock thường được đồng bộ hóa với NTP, điều này có nghĩa là một timestamp (dấu thời gian) từ một máy (một cách lý tưởng) có cùng ý nghĩa với một timestamp trên một máy khác. Tuy nhiên, các time-of-day clock cũng có nhiều điều kỳ quặc khác nhau, như được mô tả trong phần tiếp theo. Cụ thể, nếu clock cục bộ chạy quá xa về phía trước so với máy chủ NTP, nó có thể bị buộc phải đặt lại (reset) và xuất hiện hiện tượng nhảy lùi về một thời điểm trước đó. Những bước nhảy này, cũng như việc chúng thường bỏ qua các leap second, khiến các time-of-day clock không phù hợp để đo thời gian đã trôi qua (elapsed time) [38].

Các time-of-day clock trong lịch sử cũng đã từng có độ phân giải khá thô, ví dụ, tiến về phía trước theo các bước 10 ms trên các hệ thống Windows cũ hơn [39]. Trên các hệ thống gần đây, điều này ít là vấn đề hơn.

#### Monotonic clocks (Đồng hồ đơn điệu)

Một monotonic clock phù hợp để đo một khoảng thời gian (duration, khoảng cách thời gian), chẳng hạn như một timeout (thời gian chờ) hoặc thời gian phản hồi của một dịch vụ: ví dụ, `clock_gettime(CLOCK_MONOTONIC)` trên Linux và `System.nanoTime()` trong Java là các monotonic clock. Cái tên này xuất phát từ thực tế rằng chúng được đảm bảo luôn luôn tiến về phía trước (trong khi một time-of-day clock có thể nhảy lùi về quá khứ).

Bạn có thể kiểm tra giá trị của monotonic clock tại một thời điểm, làm một việc gì đó, rồi kiểm tra clock lại vào một thời điểm sau đó. Hiệu giữa hai giá trị cho bạn biết khoảng thời gian đã trôi qua giữa hai lần kiểm tra. Tuy nhiên, giá trị tuyệt đối của clock là vô nghĩa: nó có thể là số nano giây kể từ khi máy tính được khởi động, hoặc một thứ gì đó tùy ý tương tự. Cụ thể, việc so sánh các giá trị monotonic clock từ hai máy tính khác nhau là vô nghĩa, bởi vì chúng không có cùng ý nghĩa.

Trên một máy chủ với nhiều socket CPU, có thể có một bộ định thời (timer) riêng cho mỗi CPU, không nhất thiết được đồng bộ với các CPU khác. Các hệ điều hành bù đắp cho bất kỳ sự chênh lệch nào và cố gắng trình bày một góc nhìn đơn điệu (monotonic) về clock cho các luồng (thread) ứng dụng, ngay cả khi chúng được lập lịch chạy trên các CPU khác nhau. Tuy nhiên, sẽ là khôn ngoan nếu tiếp nhận đảm bảo về tính đơn điệu (monotonicity) này một cách dè dặt [40].

NTP có thể điều chỉnh tần suất mà monotonic clock tiến về phía trước (điều này được gọi là slewing the clock — điều chỉnh dần nhịp đồng hồ) nếu nó phát hiện rằng tinh thể thạch anh cục bộ của máy tính đang chạy nhanh hơn hoặc chậm hơn so với máy chủ NTP. Theo mặc định, NTP cho phép tốc độ của clock được tăng tốc hoặc làm chậm lại tới 0,05%, nhưng NTP không thể khiến monotonic clock nhảy về phía trước hoặc lùi về phía sau. Độ phân giải của các monotonic clock thường khá tốt: trên hầu hết các hệ thống, chúng có thể đo các khoảng thời gian theo đơn vị micro giây hoặc nhỏ hơn.

Trong một distributed system, việc sử dụng một monotonic clock để đo thời gian đã trôi qua (ví dụ, các timeout) thường là ổn, bởi vì nó không giả định bất kỳ sự đồng bộ hóa nào giữa các clock của các node (nút) khác nhau và không nhạy cảm với những sai số đo lường nhỏ.

### Clock Synchronization and Accuracy (Đồng bộ hóa và độ chính xác của đồng hồ)

Các monotonic clock không cần đồng bộ hóa, nhưng các time-of-day clock cần được thiết lập theo một máy chủ NTP hoặc một nguồn thời gian bên ngoài khác để trở nên hữu ích. Thật không may, các phương pháp của chúng ta để khiến một clock báo đúng thời gian không hề đáng tin cậy hay chính xác như bạn có thể hy vọng — các clock phần cứng và NTP có thể là những con thú đỏng đảnh. Chỉ xin nêu vài ví dụ:

- Clock thạch anh trong một máy tính không chính xác lắm: nó bị trôi (drift, chạy nhanh hơn hoặc chậm hơn so với mức đáng lẽ phải có). Độ trôi của clock (clock drift) thay đổi tùy thuộc vào nhiệt độ của máy. Google giả định một độ trôi clock là 200 ppm (parts per million — phần triệu) cho các máy chủ của họ [41], tương đương với độ trôi 6 ms đối với một clock được tái đồng bộ với một máy chủ mỗi 30 giây, hoặc độ trôi 17 giây đối với một clock được tái đồng bộ một lần mỗi ngày. Độ trôi này giới hạn độ chính xác tốt nhất có thể mà bạn có thể đạt được, ngay cả khi mọi thứ đang hoạt động đúng.
- Nếu clock của một máy tính chênh lệch quá nhiều so với một máy chủ NTP, nó có thể từ chối đồng bộ, hoặc clock cục bộ sẽ bị buộc phải đặt lại [37]. Bất kỳ ứng dụng nào quan sát thời gian trước và sau lần đặt lại này có thể thấy thời gian đi lùi hoặc đột ngột nhảy về phía trước.
- Nếu một node vô tình bị tường lửa (firewall) chặn khỏi các máy chủ NTP, sự cấu hình sai này có thể không bị phát hiện trong một khoảng thời gian. Bằng chứng giai thoại cho thấy điều này thực sự có xảy ra trong thực tế.
- Việc đồng bộ hóa NTP chỉ có thể tốt ngang với độ trễ mạng (network delay), vì vậy có một giới hạn về độ chính xác của nó khi bạn đang ở trên một mạng bị tắc nghẽn (congested network) với độ trễ gói tin (packet delay) thay đổi. Một thí nghiệm cho thấy có thể đạt được sai số tối thiểu 35 ms khi đồng bộ qua internet [42], mặc dù những đợt tăng vọt thỉnh thoảng về độ trễ mạng dẫn đến sai số khoảng một giây. Tùy thuộc vào cấu hình, độ trễ mạng lớn có thể khiến NTP client từ bỏ hoàn toàn.
- Một số máy chủ NTP bị sai hoặc bị cấu hình sai, báo cáo thời gian lệch đi hàng giờ [43, 44]. Các NTP client khá vững vàng (robust), bởi vì chúng truy vấn nhiều máy chủ và bỏ qua các giá trị ngoại lai (outlier). Tuy nhiên, việc đặt cược tính đúng đắn của các hệ thống của bạn vào thời gian mà bạn được một người lạ trên internet báo cho biết thì có phần đáng lo ngại.
- Các leap second dẫn đến một phút dài 59 giây hoặc 61 giây, điều này làm rối loạn các giả định về định thời (timing) trong các hệ thống không được thiết kế có tính đến leap second [45]. Việc các leap second đã làm sập (crash) nhiều hệ thống lớn [38, 46] cho thấy việc các giả định không chính xác về clock len lỏi vào một hệ thống dễ dàng đến mức nào. Cách tốt nhất để xử lý các leap second có lẽ là khiến các máy chủ NTP "nói dối", bằng cách thực hiện việc điều chỉnh leap second một cách dần dần trong suốt cả một ngày (điều này được gọi là smearing — làm nhòe/dàn trải) [47, 48], mặc dù hành vi thực tế của máy chủ NTP thay đổi trong thực tiễn [49].
- Trong các máy ảo (virtual machine), clock phần cứng được ảo hóa, điều này đặt ra những thách thức bổ sung cho các ứng dụng cần giữ thời gian chính xác [50]. Khi một lõi CPU được chia sẻ giữa các máy ảo, mỗi VM bị tạm dừng trong hàng chục mili giây trong khi một VM khác đang chạy. Từ góc nhìn của một ứng dụng, sự tạm dừng này biểu hiện ra dưới dạng clock đột ngột nhảy về phía trước [26].
- Nếu bạn chạy phần mềm trên các thiết bị mà bạn không hoàn toàn kiểm soát (ví dụ, các thiết bị di động hoặc thiết bị nhúng — embedded device), bạn có thể hoàn toàn không tin tưởng được clock phần cứng của thiết bị. Một số người dùng cố tình đặt clock phần cứng của họ về một ngày và giờ không chính xác, ví dụ để né tránh các giới hạn về định thời trong các trò chơi. Kết quả là, clock có thể được đặt về một thời điểm xa lắc trong quá khứ hoặc trong tương lai.

Có thể đạt được độ chính xác clock rất tốt nếu bạn quan tâm đến nó đủ để đầu tư các nguồn lực đáng kể. Ví dụ, dự thảo quy định châu Âu MiFID II dành cho các tổ chức tài chính yêu cầu tất cả các quỹ giao dịch tần suất cao (high-frequency trading) phải đồng bộ hóa các clock của họ tới trong phạm vi 100 micro giây so với UTC, nhằm giúp gỡ lỗi (debug) các bất thường của thị trường như các "flash crash" (sụp đổ chớp nhoáng) và giúp phát hiện thao túng thị trường [51].

Độ chính xác như vậy có thể đạt được bằng cách sử dụng các bộ thu GPS, Precision Time Protocol (PTP) (Giao thức Thời gian Chính xác) [52], cùng với việc triển khai và giám sát cẩn thận. Tuy nhiên, nó đòi hỏi nỗ lực và chuyên môn đáng kể, và có rất nhiều cách mà việc đồng bộ hóa clock có thể đi sai. Nếu NTP daemon (tiến trình nền NTP) của bạn bị cấu hình sai, hoặc một tường lửa đang chặn lưu lượng NTP, sai số của clock do độ trôi gây ra có thể nhanh chóng trở nên lớn.

[^v]: Mặc dù clock này được gọi là real-time (thời gian thực), nó không liên quan gì đến các hệ điều hành real-time, như được thảo luận trong "Response time guarantees" ở trang 298.


### Dựa vào Synchronized Clocks (đồng hồ được đồng bộ hóa)

Vấn đề với các đồng hồ là tuy chúng có vẻ đơn giản và dễ sử dụng, chúng lại có một số lượng đáng ngạc nhiên các cạm bẫy: một ngày có thể không có chính xác 86.400 giây, time-of-day clock (đồng hồ thời gian trong ngày) có thể chạy ngược về quá khứ, và thời gian trên một node có thể khác biệt khá nhiều so với thời gian trên một node khác.

Trước đó trong chương này, chúng ta đã thảo luận về việc mạng làm rớt (drop) và trì hoãn các packet một cách tùy tiện. Mặc dù mạng vận hành tốt trong phần lớn thời gian, phần mềm vẫn phải được thiết kế dựa trên giả định rằng đôi khi mạng sẽ bị lỗi (faulty), và phần mềm phải xử lý những fault như vậy một cách uyển chuyển. Điều tương tự cũng đúng với các đồng hồ: mặc dù chúng hoạt động khá tốt trong phần lớn thời gian, phần mềm mạnh mẽ (robust) cần được chuẩn bị để đối phó với những đồng hồ không chính xác.

Một phần của vấn đề là những đồng hồ không chính xác dễ dàng không bị phát hiện. Nếu CPU của một máy bị lỗi hoặc mạng của nó bị cấu hình sai, rất có thể nó sẽ hoàn toàn không hoạt động, nên sẽ nhanh chóng bị phát hiện và sửa chữa. Mặt khác, nếu quartz clock (đồng hồ thạch anh) của nó bị lỗi hoặc NTP client của nó bị cấu hình sai, thì hầu hết mọi thứ dường như vẫn hoạt động ổn, mặc dù đồng hồ của nó dần dần trôi (drift) ngày càng xa khỏi thực tế. Nếu một phần mềm nào đó đang dựa vào một đồng hồ được đồng bộ hóa chính xác, thì kết quả nhiều khả năng sẽ là mất dữ liệu một cách âm thầm và tinh vi hơn là một vụ sập (crash) kịch tính [53, 54].

Vì vậy, nếu bạn sử dụng phần mềm đòi hỏi các đồng hồ được đồng bộ hóa, thì điều thiết yếu là bạn cũng phải cẩn thận theo dõi (monitor) các độ lệch đồng hồ (clock offset) giữa tất cả các máy. Bất kỳ node nào có đồng hồ trôi quá xa so với những node khác đều nên bị tuyên bố là đã chết và bị loại khỏi cluster (cụm). Việc theo dõi như vậy đảm bảo rằng bạn nhận ra những đồng hồ hỏng trước khi chúng có thể gây ra quá nhiều thiệt hại.

#### Timestamps cho việc sắp xếp thứ tự các sự kiện

Hãy xem xét một tình huống cụ thể trong đó việc dựa vào các đồng hồ là điều hấp dẫn, nhưng nguy hiểm: sắp xếp thứ tự (ordering) các sự kiện trên nhiều node. Ví dụ, nếu hai client cùng ghi vào một distributed database (cơ sở dữ liệu phân tán), ai đã đến đó trước? Lần ghi nào là lần gần đây hơn?

_(Hình 8-3: Lần ghi của client B xảy ra muộn hơn về mặt nhân quả so với lần ghi của client A, nhưng lần ghi của B lại có timestamp sớm hơn.)_

Hình 8-3 minh họa một cách sử dụng nguy hiểm của time-of-day clock trong một cơ sở dữ liệu với multi-leader replication (sao chép đa-leader) (ví dụ này tương tự với Hình 5-9). Client A ghi x = 1 trên node 1; lần ghi được sao chép sang node 3; client B tăng (increment) x trên node 3 (giờ ta có x = 2); và cuối cùng, cả hai lần ghi đều được sao chép sang node 2.

**Hình 8-3.** _Lần ghi của client B xảy ra muộn hơn về mặt nhân quả (causally later) so với lần ghi của client A, nhưng lần ghi của B lại có timestamp sớm hơn._

Trong Hình 8-3, khi một lần ghi được sao chép sang các node khác, nó được gắn nhãn (tag) với một timestamp theo time-of-day clock trên node nơi lần ghi đó bắt nguồn. Việc đồng bộ hóa đồng hồ trong ví dụ này là rất tốt: độ lệch (skew) giữa node 1 và node 3 nhỏ hơn 3 ms, điều này có lẽ còn tốt hơn mức bạn có thể kỳ vọng trong thực tế.

Tuy nhiên, các timestamp trong Hình 8-3 lại thất bại trong việc sắp xếp đúng thứ tự các sự kiện: lần ghi x = 1 có timestamp là 42,004 giây, nhưng lần ghi x = 2 có timestamp là 42,003 giây, mặc dù x = 2 rõ ràng xảy ra muộn hơn. Khi node 2 nhận được hai sự kiện này, nó sẽ kết luận sai rằng x = 1 là giá trị gần đây hơn và loại bỏ lần ghi x = 2. Trên thực tế, thao tác tăng (increment) của client B sẽ bị mất.

Chiến lược giải quyết xung đột (conflict resolution) này được gọi là last write wins (LWW, lần ghi cuối cùng thắng), và nó được sử dụng rộng rãi trong cả multi-leader replication lẫn các cơ sở dữ liệu leaderless (không có leader) như Cassandra [53] và Riak [54] (xem "Last write wins (discarding concurrent writes)" ở trang 186). Một số cách triển khai sinh ra các timestamp ở phía client thay vì phía server, nhưng điều này không làm thay đổi các vấn đề cốt lõi của LWW:

- Các lần ghi vào cơ sở dữ liệu có thể biến mất một cách bí ẩn: một node với đồng hồ chạy chậm (lagging clock) không thể ghi đè lên các giá trị đã được ghi trước đó bởi một node với đồng hồ chạy nhanh (fast clock) cho đến khi độ lệch đồng hồ (clock skew) giữa các node đã trôi qua [54, 55]. Kịch bản này có thể khiến một lượng dữ liệu tùy ý bị loại bỏ một cách âm thầm mà không có bất kỳ lỗi nào được báo cáo cho ứng dụng.

- LWW không thể phân biệt giữa các lần ghi xảy ra tuần tự trong sự kế tiếp nhanh chóng (trong Hình 8-3, thao tác tăng của client B chắc chắn xảy ra sau lần ghi của client A) và các lần ghi thực sự đồng thời (concurrent) (không bên ghi nào biết về bên kia). Cần có thêm các cơ chế theo dõi nhân quả (causality tracking), chẳng hạn như version vector (vector phiên bản), để ngăn chặn các vi phạm về nhân quả (causality) (xem "Detecting Concurrent Writes" ở trang 184).

- Có thể xảy ra việc hai node độc lập sinh ra các lần ghi với cùng một timestamp, đặc biệt khi đồng hồ chỉ có độ phân giải mức millisecond. Cần có thêm một giá trị phân định (tiebreaker) (có thể đơn giản là một số ngẫu nhiên lớn) để giải quyết những xung đột như vậy, nhưng cách tiếp cận này cũng có thể dẫn đến các vi phạm về nhân quả [53].

Vì vậy, mặc dù việc giải quyết xung đột bằng cách giữ lại giá trị "gần đây" nhất và loại bỏ những giá trị khác là điều hấp dẫn, nhưng điều quan trọng là phải nhận thức được rằng định nghĩa của "gần đây" phụ thuộc vào một time-of-day clock cục bộ, mà rất có thể không chính xác. Ngay cả với các đồng hồ được đồng bộ hóa chặt chẽ bằng NTP, bạn có thể gửi một packet tại timestamp 100 ms (theo đồng hồ của bên gửi) và nó đến nơi tại timestamp 99 ms (theo đồng hồ của bên nhận) — nên trông như thể packet đến nơi trước khi nó được gửi đi, điều này là bất khả thi.

Liệu việc đồng bộ hóa NTP có thể được làm cho đủ chính xác để những việc sắp xếp thứ tự sai như vậy không thể xảy ra hay không? Có lẽ là không, bởi vì độ chính xác đồng bộ hóa của NTP tự bản thân nó đã bị giới hạn bởi network round-trip time (thời gian khứ hồi của mạng), cộng thêm các nguồn sai số khác như độ trôi của thạch anh (quartz drift). Để sắp xếp thứ tự cho đúng, bạn sẽ cần nguồn đồng hồ chính xác hơn đáng kể so với thứ mà bạn đang đo lường (cụ thể là độ trễ mạng).

Cái gọi là logical clock (đồng hồ logic) [56, 57], vốn dựa trên các bộ đếm (counter) tăng dần thay vì một tinh thể thạch anh dao động, là một lựa chọn thay thế an toàn hơn để sắp xếp thứ tự các sự kiện (xem "Detecting Concurrent Writes" ở trang 184). Logical clock không đo thời gian trong ngày hay số giây đã trôi qua, mà chỉ đo thứ tự tương đối của các sự kiện (liệu một sự kiện này xảy ra trước hay sau một sự kiện khác). Ngược lại, time-of-day clock và monotonic clock (đồng hồ đơn điệu), vốn đo thời gian thực sự đã trôi qua, còn được gọi là physical clock (đồng hồ vật lý). Chúng ta sẽ xem xét việc sắp xếp thứ tự kỹ hơn một chút trong "Ordering Guarantees" ở trang 339.

#### Các giá trị đọc đồng hồ có một khoảng tin cậy (confidence interval)

Bạn có thể đọc được time-of-day clock của một máy với độ phân giải mức microsecond hoặc thậm chí nanosecond. Nhưng ngay cả khi bạn có thể có được một phép đo chi tiết đến vậy, điều đó không có nghĩa là giá trị thực sự chính xác đến mức độ đó. Trên thực tế, nhiều khả năng là không — như đã đề cập trước đó, độ trôi (drift) trong một quartz clock thiếu chính xác có thể dễ dàng lên tới vài millisecond, ngay cả khi bạn đồng bộ hóa với một NTP server trên mạng cục bộ mỗi phút. Với một NTP server trên internet công cộng, độ chính xác tốt nhất có thể đạt được có lẽ là ở mức vài chục millisecond, và sai số có thể dễ dàng tăng vọt lên trên 100 ms khi có tình trạng network congestion (tắc nghẽn mạng) [57].

Vì vậy, sẽ không hợp lý khi nghĩ về một giá trị đọc đồng hồ như một điểm thời gian — nó giống một khoảng các thời gian hơn, nằm trong một confidence interval (khoảng tin cậy): ví dụ, một hệ thống có thể tin cậy 95% rằng thời gian hiện tại nằm trong khoảng từ 10,3 đến 10,5 giây sau phút, nhưng nó không biết chính xác hơn thế [58]. Nếu chúng ta chỉ biết thời gian với sai số +/– 100 ms, thì các chữ số mức microsecond trong timestamp về cơ bản là vô nghĩa.

Giới hạn về độ bất định (uncertainty bound) có thể được tính toán dựa trên nguồn thời gian của bạn. Nếu bạn có một bộ thu GPS hoặc một đồng hồ nguyên tử (atomic clock, dùng caesium) được gắn trực tiếp vào máy tính của bạn, thì khoảng sai số kỳ vọng được nhà sản xuất báo cáo. Nếu bạn lấy thời gian từ một server, thì độ bất định dựa trên độ trôi thạch anh kỳ vọng kể từ lần đồng bộ gần nhất với server, cộng với độ bất định của NTP server, cộng với network round-trip time đến server (theo phép xấp xỉ bậc nhất, và giả định rằng bạn tin tưởng server đó).

Đáng tiếc là hầu hết các hệ thống không phơi bày (expose) độ bất định này: ví dụ, khi bạn gọi `clock_gettime()`, giá trị trả về không cho bạn biết sai số kỳ vọng của timestamp, nên bạn không biết liệu confidence interval của nó là năm millisecond hay năm năm.

Một ngoại lệ thú vị là TrueTime API của Google trong Spanner [41], vốn báo cáo một cách tường minh confidence interval trên đồng hồ cục bộ. Khi bạn hỏi nó thời gian hiện tại, bạn nhận lại hai giá trị: `[earliest, latest]`, tức là timestamp sớm nhất có thể và timestamp muộn nhất có thể. Dựa trên các tính toán về độ bất định của nó, đồng hồ biết rằng thời gian hiện tại thực sự nằm đâu đó bên trong khoảng đó. Độ rộng của khoảng này phụ thuộc, trong số những thứ khác, vào việc đã bao lâu trôi qua kể từ khi quartz clock cục bộ được đồng bộ hóa lần cuối với một nguồn đồng hồ chính xác hơn.

#### Synchronized clock cho các global snapshot (ảnh chụp toàn cục)

Trong "Snapshot Isolation and Repeatable Read" ở trang 237, chúng ta đã thảo luận về snapshot isolation (cô lập ảnh chụp), một tính năng rất hữu ích trong các cơ sở dữ liệu cần hỗ trợ cả các giao dịch đọc-ghi nhỏ và nhanh lẫn các giao dịch chỉ-đọc lớn và chạy lâu dài (ví dụ, để sao lưu hoặc phân tích). Nó cho phép các giao dịch chỉ-đọc nhìn thấy cơ sở dữ liệu ở một trạng thái nhất quán (consistent) tại một điểm thời gian cụ thể, mà không cần khóa (lock) và can thiệp vào các giao dịch đọc-ghi.

Cách triển khai phổ biến nhất của snapshot isolation đòi hỏi một transaction ID (mã giao dịch) tăng đơn điệu (monotonically increasing). Nếu một lần ghi xảy ra muộn hơn snapshot (tức là lần ghi có transaction ID lớn hơn snapshot), thì lần ghi đó là vô hình đối với giao dịch snapshot. Trên một cơ sở dữ liệu đơn-node, một bộ đếm đơn giản là đủ để sinh ra các transaction ID.

Tuy nhiên, khi một cơ sở dữ liệu được phân tán trên nhiều máy, có khả năng là ở nhiều datacenter, thì một transaction ID toàn cục, tăng đơn điệu (trên tất cả các partition) là khó sinh ra, bởi vì nó đòi hỏi sự phối hợp (coordination). Transaction ID phải phản ánh tính nhân quả (causality): nếu giao dịch B đọc một giá trị đã được ghi bởi giao dịch A, thì B phải có transaction ID cao hơn A — nếu không, snapshot sẽ không nhất quán. Với rất nhiều giao dịch nhỏ và nhanh, việc tạo ra các transaction ID trong một distributed system trở thành một điểm nghẽn (bottleneck) không thể chấp nhận được.[^vi]

Liệu chúng ta có thể sử dụng các timestamp từ time-of-day clock được đồng bộ hóa làm transaction ID hay không? Nếu chúng ta có thể làm cho việc đồng bộ hóa đủ tốt, thì chúng sẽ có các thuộc tính phù hợp: các giao dịch muộn hơn có timestamp cao hơn. Tất nhiên, vấn đề nằm ở độ bất định về độ chính xác của đồng hồ.

Spanner triển khai snapshot isolation xuyên các datacenter theo cách này [59, 60]. Nó sử dụng confidence interval của đồng hồ như được TrueTime API báo cáo, và dựa trên quan sát sau: nếu bạn có hai confidence interval, mỗi khoảng gồm một timestamp sớm nhất có thể và một timestamp muộn nhất có thể (A = [A_earliest, A_latest] và B = [B_earliest, B_latest]), và hai khoảng đó không chồng lấn (overlap) nhau (tức là A_earliest < A_latest < B_earliest < B_latest), thì B chắc chắn xảy ra sau A — không thể có nghi ngờ gì. Chỉ khi các khoảng chồng lấn nhau thì chúng ta mới không chắc chắn về thứ tự xảy ra của A và B.

Để đảm bảo rằng các timestamp của giao dịch phản ánh tính nhân quả, Spanner cố ý chờ trong khoảng thời gian bằng độ dài của confidence interval trước khi commit (cam kết) một giao dịch đọc-ghi. Bằng cách làm vậy, nó đảm bảo rằng bất kỳ giao dịch nào có thể đọc dữ liệu đều ở một thời điểm đủ muộn hơn, để các confidence interval của chúng không chồng lấn nhau. Để giữ cho thời gian chờ ngắn nhất có thể, Spanner cần giữ cho độ bất định của đồng hồ nhỏ nhất có thể; vì mục đích này, Google triển khai một bộ thu GPS hoặc một đồng hồ nguyên tử trong mỗi datacenter, cho phép các đồng hồ được đồng bộ hóa trong phạm vi khoảng 7 ms [41].

Việc sử dụng đồng bộ hóa đồng hồ cho ngữ nghĩa giao dịch phân tán (distributed transaction semantics) là một lĩnh vực nghiên cứu đang sôi động [57, 61, 62]. Những ý tưởng này rất thú vị, nhưng chúng vẫn chưa được triển khai trong các cơ sở dữ liệu chủ lưu (mainstream) bên ngoài Google.

[^vi]: Tồn tại các cơ chế phân bổ những khối transaction ID liên tục, được cho là có thể mở rộng (scalable), ví dụ phân bổ một khối từ một nguồn trung tâm rồi đôi khi mới phải liên hệ lại với nguồn đó. Tuy nhiên, sẽ rất khó để làm cho các transaction ID như vậy nhất quán với tính nhân quả, bởi vì các giao dịch ở các phần khác nhau của không gian ID có thể được commit vào những thời điểm khác nhau.


### Process Pauses (Tạm dừng tiến trình)

Hãy xem xét một ví dụ khác về việc sử dụng clock một cách nguy hiểm trong distributed system. Giả sử bạn có một database với một leader (nút dẫn đầu) duy nhất cho mỗi partition (phân vùng). Chỉ leader mới được phép chấp nhận các thao tác ghi. Làm sao một node biết rằng nó vẫn còn là leader (rằng nó chưa bị các node khác tuyên bố là đã chết), và rằng nó có thể chấp nhận các thao tác ghi một cách an toàn?

Một lựa chọn là leader lấy một lease (giấy cho thuê — tương tự như một khóa có thời hạn) từ các node khác [63]. Tại bất kỳ thời điểm nào cũng chỉ có một node có thể giữ lease — do đó, khi một node lấy được lease, nó biết rằng nó là leader trong một khoảng thời gian nào đó, cho đến khi lease hết hạn. Để duy trì vai trò leader, node phải định kỳ gia hạn lease trước khi nó hết hạn. Nếu node gặp sự cố, nó ngừng gia hạn lease, nên một node khác có thể tiếp quản khi lease hết hạn.

Bạn có thể hình dung vòng lặp xử lý request (yêu cầu) trông giống như thế này:

```
while (true) {
    request = getIncomingRequest();
    // Đảm bảo rằng lease luôn còn lại ít nhất 10 giây
    if (lease.expiryTimeMillis - System.currentTimeMillis() < 10000) {
        lease = lease.renew();
    }
    if (lease.isValid()) {
        process(request);
    }
}
```

Có gì sai với đoạn code này? Thứ nhất, nó đang dựa vào synchronized clocks (các đồng hồ được đồng bộ): thời gian hết hạn của lease được đặt bởi một máy khác (nơi thời gian hết hạn có thể được tính, ví dụ, bằng thời gian hiện tại cộng thêm 30 giây), và nó đang được so sánh với system clock (đồng hồ hệ thống) cục bộ. Nếu các clock lệch nhau quá vài giây, đoạn code này sẽ bắt đầu làm những điều kỳ lạ.

Thứ hai, ngay cả khi chúng ta thay đổi protocol (giao thức) để chỉ sử dụng monotonic clock (đồng hồ đơn điệu — luôn tăng) cục bộ, vẫn có một vấn đề khác: đoạn code giả định rằng rất ít thời gian trôi qua giữa thời điểm nó kiểm tra thời gian (`System.currentTimeMillis()`) và thời điểm request được xử lý (`process(request)`). Thông thường đoạn code này chạy rất nhanh, nên khoảng đệm 10 giây là quá đủ để đảm bảo rằng lease không hết hạn giữa lúc đang xử lý một request.

Tuy nhiên, điều gì xảy ra nếu có một lần tạm dừng (pause) bất ngờ trong quá trình thực thi chương trình? Ví dụ, hãy hình dung thread (luồng) dừng lại 15 giây quanh dòng `lease.isValid()` trước khi cuối cùng tiếp tục. Trong trường hợp đó, nhiều khả năng lease đã hết hạn vào lúc request được xử lý, và một node khác đã tiếp quản vai trò leader. Tuy nhiên, không có gì báo cho thread này biết rằng nó đã bị tạm dừng lâu đến vậy, nên đoạn code này sẽ không nhận ra rằng lease đã hết hạn cho đến lần lặp tiếp theo của vòng lặp — và đến lúc đó nó có thể đã làm điều gì đó không an toàn khi xử lý request rồi.

Liệu có điên rồ không khi giả định rằng một thread có thể bị tạm dừng lâu đến vậy? Thật không may là không. Có nhiều lý do khiến điều này có thể xảy ra:

- Nhiều runtime (môi trường thực thi) của các ngôn ngữ lập trình (chẳng hạn như Java Virtual Machine) có một garbage collector (GC — bộ thu gom rác) thỉnh thoảng cần phải dừng tất cả các thread đang chạy. Những lần tạm dừng GC kiểu "stop-the-world" (dừng cả thế giới) này đôi khi đã được biết là kéo dài tới vài phút [64]! Ngay cả những garbage collector được gọi là "concurrent" (đồng thời) như CMS của HotSpot JVM cũng không thể chạy hoàn toàn song song với code của ứng dụng — ngay cả chúng cũng cần dừng cả thế giới theo thời gian [65]. Mặc dù các lần tạm dừng thường có thể được giảm bớt bằng cách thay đổi mẫu hình cấp phát (allocation patterns) hoặc tinh chỉnh các thiết lập GC [66], chúng ta phải giả định trường hợp xấu nhất nếu muốn đưa ra những đảm bảo mạnh mẽ.

- Trong các môi trường ảo hóa (virtualized environments), một virtual machine (máy ảo) có thể bị suspend (tạm dừng — đình chỉ việc thực thi của tất cả các tiến trình và lưu nội dung bộ nhớ ra đĩa) và resume (khôi phục — phục hồi nội dung bộ nhớ và tiếp tục thực thi). Lần tạm dừng này có thể xảy ra tại bất kỳ thời điểm nào trong quá trình thực thi của một tiến trình và có thể kéo dài trong một khoảng thời gian tùy ý. Tính năng này đôi khi được dùng cho việc live migration (di chuyển trực tiếp) các máy ảo từ host này sang host khác mà không cần khởi động lại, trong trường hợp đó độ dài của lần tạm dừng phụ thuộc vào tốc độ mà các tiến trình đang ghi vào bộ nhớ [67].

- Trên các thiết bị của người dùng cuối như laptop, việc thực thi cũng có thể bị suspend và resume một cách tùy ý, ví dụ, khi người dùng đóng nắp laptop của họ.

- Khi hệ điều hành context-switch (chuyển ngữ cảnh) sang một thread khác, hoặc khi hypervisor (bộ giám sát máy ảo) chuyển sang một virtual machine khác (khi đang chạy trong một virtual machine), thread đang chạy có thể bị tạm dừng tại bất kỳ điểm tùy ý nào trong code. Trong trường hợp của một virtual machine, thời gian CPU dành cho các virtual machine khác được gọi là steal time (thời gian bị đánh cắp). Nếu máy đang chịu tải nặng — tức là, nếu có một hàng đợi dài các thread đang chờ để chạy — có thể mất một khoảng thời gian trước khi thread bị tạm dừng được chạy lại.

- Nếu ứng dụng thực hiện truy cập đĩa đồng bộ (synchronous disk access), một thread có thể bị tạm dừng để chờ một thao tác I/O đĩa chậm hoàn thành [68]. Trong nhiều ngôn ngữ, việc truy cập đĩa có thể xảy ra một cách bất ngờ, ngay cả khi code không nhắc đến việc truy cập tệp một cách tường minh — ví dụ, classloader của Java nạp các tệp lớp (class files) một cách lười biếng (lazily) khi chúng được dùng lần đầu, điều này có thể xảy ra tại bất kỳ thời điểm nào trong quá trình thực thi chương trình. Các lần tạm dừng I/O và các lần tạm dừng GC thậm chí có thể bắt tay nhau để cộng dồn độ trễ của chúng [69]. Nếu đĩa thực ra là một network filesystem (hệ thống tệp qua mạng) hoặc network block device (thiết bị khối qua mạng, chẳng hạn như EBS của Amazon), thì latency (độ trễ) I/O còn chịu thêm sự biến thiên của các độ trễ mạng [29].

- Nếu hệ điều hành được cấu hình để cho phép swapping ra đĩa (paging — phân trang), một thao tác truy cập bộ nhớ đơn giản có thể dẫn đến một page fault (lỗi trang) đòi hỏi phải nạp một trang từ đĩa vào bộ nhớ. Thread bị tạm dừng trong khi thao tác I/O chậm này diễn ra. Nếu áp lực bộ nhớ (memory pressure) cao, điều này có thể đến lượt nó đòi hỏi một trang khác phải được swap ra đĩa. Trong những trường hợp cực đoan, hệ điều hành có thể dành phần lớn thời gian của nó để swap các trang vào và ra khỏi bộ nhớ và làm được rất ít công việc thực sự (đây được gọi là thrashing — đảo trang quá mức). Để tránh vấn đề này, paging thường bị tắt trên các máy chủ (nếu bạn thà giết một tiến trình để giải phóng bộ nhớ còn hơn là chịu rủi ro thrashing).

- Một tiến trình Unix có thể bị tạm dừng bằng cách gửi cho nó tín hiệu SIGSTOP, ví dụ bằng cách nhấn Ctrl-Z trong một shell. Tín hiệu này ngay lập tức ngăn tiến trình không nhận thêm bất kỳ chu kỳ CPU nào nữa cho đến khi nó được resume bằng SIGCONT, lúc đó nó tiếp tục chạy từ chỗ nó đã dừng lại. Ngay cả khi môi trường của bạn thông thường không dùng SIGSTOP, nó vẫn có thể bị gửi một cách vô tình bởi một kỹ sư vận hành.

Tất cả những sự kiện này đều có thể chiếm quyền (preempt) thread đang chạy tại bất kỳ điểm nào và resume nó vào một thời điểm muộn hơn, mà thread thậm chí không hề hay biết. Vấn đề này tương tự như việc làm cho code đa luồng (multi-threaded) trên một máy đơn lẻ trở nên thread-safe (an toàn với luồng): bạn không thể giả định bất cứ điều gì về thời gian (timing), bởi vì những lần chuyển ngữ cảnh tùy ý và sự song song (parallelism) có thể xảy ra.

Khi viết code đa luồng trên một máy đơn lẻ, chúng ta có những công cụ khá tốt để làm cho nó thread-safe: mutex, semaphore, atomic counter (bộ đếm nguyên tử), các cấu trúc dữ liệu lock-free (không khóa), blocking queue (hàng đợi chặn), và vân vân. Thật không may, những công cụ này không chuyển dịch trực tiếp sang các distributed system, bởi vì một distributed system không có shared memory (bộ nhớ dùng chung) — chỉ có các message (thông điệp) được gửi qua một unreliable network (mạng không đáng tin cậy).

Một node trong một distributed system phải giả định rằng việc thực thi của nó có thể bị tạm dừng trong một khoảng thời gian đáng kể tại bất kỳ điểm nào, kể cả ở giữa một hàm. Trong lúc tạm dừng, phần còn lại của thế giới vẫn tiếp tục vận động và thậm chí có thể tuyên bố node bị tạm dừng là đã chết vì nó không phản hồi. Cuối cùng, node bị tạm dừng có thể tiếp tục chạy, mà thậm chí không nhận ra rằng nó đã ngủ cho đến khi nó kiểm tra clock của mình vào một lúc nào đó sau này.

#### Response time guarantees (Đảm bảo về thời gian phản hồi)

Trong nhiều ngôn ngữ lập trình và hệ điều hành, các thread và tiến trình có thể tạm dừng trong một khoảng thời gian unbounded (không có giới hạn), như đã thảo luận. Những lý do gây ra tạm dừng đó có thể được loại bỏ nếu bạn cố gắng đủ nhiều.

Một số phần mềm chạy trong các môi trường mà việc không phản hồi được trong một khoảng thời gian định sẵn có thể gây ra thiệt hại nghiêm trọng: các máy tính điều khiển máy bay, tên lửa, robot, ô tô, và các vật thể vật lý khác phải phản hồi nhanh chóng và một cách có thể dự đoán được đối với các đầu vào từ cảm biến (sensor inputs) của chúng. Trong các hệ thống này, có một deadline (hạn chót) định sẵn mà phần mềm phải phản hồi trong khoảng đó; nếu nó không đáp ứng được deadline, điều đó có thể gây ra một sự cố của toàn bộ hệ thống. Đây là những hệ thống được gọi là hard real-time systems (hệ thống thời gian thực cứng).

> **Real-time liệu có thực sự là "thời gian thực"?**
>
> Trong các hệ thống nhúng (embedded systems), real-time (thời gian thực) có nghĩa là một hệ thống được thiết kế và kiểm thử một cách cẩn thận để đáp ứng các đảm bảo về thời gian (timing guarantees) định sẵn trong mọi hoàn cảnh. Ý nghĩa này tương phản với cách dùng mơ hồ hơn của thuật ngữ real-time trên web, nơi nó mô tả các máy chủ đẩy dữ liệu tới các client và xử lý luồng (stream processing) mà không có các ràng buộc cứng về thời gian phản hồi (xem Chương 11).

Ví dụ, nếu các cảm biến trên xe ô tô của bạn phát hiện rằng bạn đang gặp một vụ va chạm, bạn sẽ không muốn việc bung túi khí (airbag) bị trì hoãn do một lần tạm dừng GC không đúng lúc trong hệ thống bung túi khí.

Việc cung cấp các đảm bảo real-time trong một hệ thống đòi hỏi sự hỗ trợ từ mọi tầng của software stack (ngăn xếp phần mềm): cần có một real-time operating system (RTOS — hệ điều hành thời gian thực) cho phép các tiến trình được lập lịch (scheduled) với một sự phân bổ thời gian CPU được đảm bảo trong những khoảng thời gian định sẵn; các hàm thư viện phải tài liệu hóa thời gian thực thi trong trường hợp xấu nhất (worst-case execution times) của chúng; việc cấp phát bộ nhớ động (dynamic memory allocation) có thể bị hạn chế hoặc bị cấm hoàn toàn (các garbage collector real-time có tồn tại, nhưng ứng dụng vẫn phải đảm bảo rằng nó không giao cho GC quá nhiều việc để làm); và một lượng kiểm thử và đo lường khổng lồ phải được thực hiện để đảm bảo rằng các đảm bảo đang được đáp ứng.

Tất cả những điều này đòi hỏi một lượng lớn công việc bổ sung và hạn chế nghiêm trọng phạm vi các ngôn ngữ lập trình, thư viện, và công cụ có thể được sử dụng (vì hầu hết các ngôn ngữ và công cụ đều không cung cấp các đảm bảo real-time). Vì những lý do này, việc phát triển các hệ thống real-time là rất tốn kém, và chúng thường được dùng nhất trong các thiết bị nhúng có tính chất quan trọng về an toàn (safety-critical embedded devices). Hơn nữa, "real-time" không giống với "high-performance" (hiệu năng cao) — thực ra, các hệ thống real-time có thể có thông lượng (throughput) thấp hơn, vì chúng phải ưu tiên các phản hồi đúng lúc lên trên tất cả mọi thứ khác (xem thêm "Latency and Resource Utilization" ở trang 286).

Đối với hầu hết các hệ thống xử lý dữ liệu phía máy chủ (server-side), các đảm bảo real-time đơn giản là không kinh tế hoặc không phù hợp. Do đó, các hệ thống này phải chịu đựng những lần tạm dừng và sự bất ổn định của clock (clock instability) đến từ việc vận hành trong một môi trường không-real-time.

#### Limiting the impact of garbage collection (Hạn chế tác động của việc thu gom rác)

Những tác động tiêu cực của các lần tạm dừng tiến trình có thể được giảm thiểu mà không cần phải viện đến các đảm bảo lập lịch real-time đắt đỏ. Các runtime của ngôn ngữ có một chút linh hoạt về thời điểm chúng lập lịch các lần thu gom rác, bởi vì chúng có thể theo dõi tốc độ cấp phát đối tượng (object allocation) và lượng bộ nhớ còn trống theo thời gian.

Một ý tưởng đang nổi lên là coi các lần tạm dừng GC giống như những lần ngừng hoạt động (outage) ngắn được lên kế hoạch của một node, và để cho các node khác xử lý các request từ client trong khi một node đang thu gom rác của nó. Nếu runtime có thể cảnh báo cho ứng dụng rằng một node sắp cần một lần tạm dừng GC, thì ứng dụng có thể ngừng gửi các request mới tới node đó, chờ nó xử lý xong các request còn tồn đọng, và rồi thực hiện việc GC trong khi không có request nào đang được tiến hành. Thủ thuật này che giấu các lần tạm dừng GC khỏi các client và giảm các phân vị (percentiles) cao của thời gian phản hồi [70, 71]. Một số hệ thống giao dịch tài chính (financial trading) nhạy cảm với latency [72] sử dụng cách tiếp cận này.

Một biến thể của ý tưởng này là chỉ sử dụng garbage collector cho các đối tượng có vòng đời ngắn (short-lived — vốn nhanh để thu gom) và khởi động lại (restart) các tiến trình một cách định kỳ, trước khi chúng tích lũy đủ các đối tượng có vòng đời dài để đòi hỏi một lần GC đầy đủ đối với các đối tượng có vòng đời dài [65, 73]. Có thể khởi động lại một node tại một thời điểm, và lưu lượng (traffic) có thể được chuyển hướng khỏi node trước lần khởi động lại đã được lên kế hoạch, giống như trong một bản nâng cấp cuốn chiếu (rolling upgrade) (xem Chương 4).

Những biện pháp này không thể ngăn chặn hoàn toàn các lần tạm dừng thu gom rác, nhưng chúng có thể giảm tác động của chúng lên ứng dụng một cách hữu ích.


## Knowledge, Truth, and Lies (Tri thức, Sự thật, và Lời nói dối)

Cho đến giờ trong chương này, chúng ta đã khám phá những cách mà các distributed system (hệ thống phân tán) khác biệt so với các chương trình chạy trên một máy tính đơn lẻ: không có shared memory (bộ nhớ dùng chung), chỉ có việc truyền thông điệp (message passing) qua một unreliable network (mạng không đáng tin cậy) với độ trễ biến thiên, và các hệ thống có thể chịu các partial failure (lỗi cục bộ — chỉ một phần hệ thống hỏng), clock (đồng hồ) không đáng tin cậy, và các pause (tạm dừng) trong quá trình xử lý.

Hậu quả của những vấn đề này thực sự gây mất phương hướng sâu sắc nếu bạn chưa quen với các distributed system. Một node (nút) trong mạng không thể biết chắc chắn bất cứ điều gì — nó chỉ có thể đưa ra phỏng đoán dựa trên các thông điệp mà nó nhận được (hoặc không nhận được) qua mạng. Một node chỉ có thể tìm hiểu trạng thái của một node khác (nó đã lưu trữ dữ liệu gì, nó có đang hoạt động đúng hay không, v.v.) bằng cách trao đổi thông điệp với node đó. Nếu một node ở xa không phản hồi, thì không có cách nào để biết nó đang ở trạng thái nào, bởi vì các vấn đề trong mạng không thể được phân biệt một cách đáng tin cậy với các vấn đề tại một node.

Các cuộc thảo luận về những hệ thống này gần như mang tính triết học: Chúng ta biết điều gì là đúng hay sai trong hệ thống của mình? Chúng ta có thể chắc chắn đến mức nào về tri thức đó, nếu các cơ chế tri giác và đo lường là không đáng tin cậy? Liệu các hệ thống phần mềm có nên tuân theo những quy luật mà chúng ta kỳ vọng ở thế giới vật lý, chẳng hạn như quan hệ nhân quả (cause and effect)?

May mắn thay, chúng ta không cần phải đi xa đến mức tìm ra ý nghĩa của cuộc sống. Trong một distributed system, chúng ta có thể phát biểu các giả định mà chúng ta đang đưa ra về hành vi của hệ thống (system model — mô hình hệ thống) và thiết kế hệ thống thực tế theo cách sao cho nó đáp ứng được những giả định đó. Các thuật toán có thể được chứng minh là hoạt động đúng trong một system model nhất định. Điều này có nghĩa là hành vi đáng tin cậy là khả thi, ngay cả khi system model nền tảng chỉ cung cấp rất ít đảm bảo.

Tuy nhiên, mặc dù việc làm cho phần mềm hoạt động tốt trong một system model không đáng tin cậy là khả thi, nhưng làm được điều đó không hề đơn giản. Trong phần còn lại của chương này, chúng ta sẽ khám phá sâu hơn các khái niệm về tri thức và sự thật trong các distributed system, điều này sẽ giúp chúng ta suy nghĩ về những loại giả định mà chúng ta có thể đưa ra và những đảm bảo mà chúng ta có thể muốn cung cấp. Trong Chương 9, chúng ta sẽ tiếp tục xem xét một số ví dụ về các distributed system, các thuật toán cung cấp những đảm bảo cụ thể dưới những giả định cụ thể.

### The Truth Is Defined by the Majority (Sự thật được định nghĩa bởi đa số)

Hãy tưởng tượng một mạng với một asymmetric fault (lỗi bất đối xứng): một node có thể nhận tất cả các thông điệp được gửi đến nó, nhưng bất kỳ thông điệp đi ra nào từ node đó đều bị rơi (dropped) hoặc bị trì hoãn [19]. Mặc dù node đó đang hoạt động hoàn hảo, và đang nhận các yêu cầu từ các node khác, nhưng các node khác lại không thể nghe thấy các phản hồi của nó. Sau một khoảng timeout (thời gian chờ), các node khác tuyên bố nó đã chết, bởi vì chúng không nghe thấy gì từ node đó. Tình huống diễn ra như một cơn ác mộng: node bị ngắt kết nối một nửa (semi-disconnected) bị lôi đến nghĩa địa, vừa giãy giụa vừa hét lên "Tôi chưa chết!" — nhưng vì không ai có thể nghe thấy tiếng hét của nó, đám rước tang vẫn tiếp tục với vẻ quyết tâm điềm tĩnh.

Trong một kịch bản ít ác mộng hơn một chút, node bị ngắt kết nối một nửa có thể nhận thấy rằng các thông điệp mà nó đang gửi đi không được các node khác xác nhận (acknowledged), và do đó nhận ra rằng chắc hẳn có một lỗi trong mạng. Tuy nhiên, node này vẫn bị các node khác tuyên bố chết một cách sai lầm, và node bị ngắt kết nối một nửa không thể làm gì được về việc đó.

Như một kịch bản thứ ba, hãy tưởng tượng một node trải qua một stop-the-world garbage collection pause (tạm dừng do thu gom rác kiểu "dừng toàn bộ thế giới") kéo dài. Tất cả các thread (luồng) của node đều bị GC chiếm quyền và bị tạm dừng trong một phút, và hệ quả là không có yêu cầu nào được xử lý và không có phản hồi nào được gửi đi. Các node khác chờ đợi, thử lại, mất dần kiên nhẫn, và cuối cùng tuyên bố node đã chết và đưa nó lên xe tang. Cuối cùng, GC kết thúc và các thread của node tiếp tục như thể chẳng có gì xảy ra. Các node khác sửng sốt khi cái node được cho là đã chết bỗng ngẩng đầu lên khỏi quan tài, hoàn toàn khỏe mạnh, và bắt đầu vui vẻ trò chuyện với những người đứng xung quanh. Lúc đầu, node vừa GC thậm chí còn không nhận ra rằng cả một phút đã trôi qua và rằng nó đã bị tuyên bố chết — theo góc nhìn của nó, hầu như không có thời gian nào trôi qua kể từ lần cuối nó nói chuyện với các node khác.

Bài học rút ra từ những câu chuyện này là một node không nhất thiết có thể tin vào đánh giá của chính mình về một tình huống. Một distributed system không thể chỉ dựa vào duy nhất một node, bởi vì một node có thể hỏng bất cứ lúc nào, và điều đó có khả năng khiến hệ thống bị kẹt lại và không thể phục hồi. Thay vào đó, nhiều thuật toán phân tán dựa vào một quorum (số phiếu tối thiểu cần thiết), tức là việc bỏ phiếu giữa các node (xem mục "Quorums for reading and writing" ở trang 179): các quyết định đòi hỏi một số lượng phiếu tối thiểu nào đó từ nhiều node để giảm bớt sự phụ thuộc vào bất kỳ một node cụ thể nào.

Điều đó bao gồm cả các quyết định về việc tuyên bố các node đã chết. Nếu một quorum gồm các node tuyên bố một node khác đã chết, thì node đó phải được coi là đã chết, ngay cả khi node đó vẫn cảm thấy mình rất sống. Node cá nhân đó phải tuân theo quyết định của quorum và phải lui xuống. Phổ biến nhất, quorum là một absolute majority (đa số tuyệt đối) gồm hơn một nửa số node (mặc dù các loại quorum khác cũng có thể tồn tại). Một majority quorum (quorum theo đa số) cho phép hệ thống tiếp tục hoạt động nếu một số node riêng lẻ đã hỏng (với ba node, có thể chịu được một lỗi; với năm node, có thể chịu được hai lỗi). Tuy nhiên, nó vẫn an toàn (safe), bởi vì trong hệ thống chỉ có thể có duy nhất một đa số — không thể có hai đa số với các quyết định xung đột nhau tại cùng một thời điểm. Chúng ta sẽ thảo luận chi tiết hơn về việc sử dụng quorum khi đề cập đến các thuật toán consensus (đồng thuận) trong Chương 9.

#### The leader and the lock (Leader và lock)

Thường xuyên, một hệ thống đòi hỏi chỉ được có duy nhất một thực thể nào đó. Ví dụ:

- Chỉ một node được phép làm leader (nút dẫn đầu) cho một partition (phân vùng) của cơ sở dữ liệu, để tránh split brain (não phân liệt — tình trạng có nhiều leader cùng lúc) (xem mục "Handling Node Outages" ở trang 156).
- Chỉ một transaction (giao dịch) hoặc client (máy khách) được phép giữ lock (khóa) cho một tài nguyên hoặc đối tượng cụ thể, để ngăn việc ghi đồng thời vào nó và làm hỏng nó.
- Chỉ một người dùng được phép đăng ký một username (tên đăng nhập) cụ thể, bởi vì một username phải định danh duy nhất một người dùng.

Việc triển khai điều này trong một distributed system đòi hỏi sự cẩn trọng: ngay cả khi một node tin rằng nó là "kẻ được chọn" (the chosen one) — leader của partition, người giữ lock, hay bộ xử lý yêu cầu của người dùng đã giành được username thành công — điều đó không nhất thiết có nghĩa là một quorum gồm các node đồng ý! Một node trước đây có thể đã từng là leader, nhưng nếu trong thời gian đó các node khác đã tuyên bố nó đã chết (ví dụ, do gián đoạn mạng hoặc do GC pause), thì nó có thể đã bị giáng cấp (demoted) và một leader khác có thể đã được bầu ra.

Nếu một node tiếp tục hành xử như kẻ được chọn, mặc dù đa số các node đã tuyên bố nó đã chết, điều đó có thể gây ra các vấn đề trong một hệ thống không được thiết kế cẩn thận. Một node như vậy có thể gửi các thông điệp đến các node khác với tư cách mà nó tự phong cho mình, và nếu các node khác tin nó, thì toàn bộ hệ thống có thể làm điều gì đó sai.

Ví dụ, _(Hình 8-4: Triển khai sai một distributed lock — client 1 tin rằng nó vẫn còn một lease hợp lệ dù lease đã hết hạn, và do đó làm hỏng một file trong kho lưu trữ.)_ Figure 8-4 cho thấy một lỗi làm hỏng dữ liệu (data corruption bug) do triển khai sai cơ chế locking (khóa). (Lỗi này không phải lý thuyết suông: HBase từng gặp vấn đề này [74, 75].) Giả sử bạn muốn đảm bảo rằng một file trong một dịch vụ lưu trữ chỉ có thể được truy cập bởi một client tại một thời điểm, bởi vì nếu nhiều client cùng cố ghi vào nó, file sẽ bị hỏng. Bạn cố triển khai điều này bằng cách yêu cầu một client phải lấy được một lease (giấy thuê — quyền giữ tạm thời có thời hạn) từ một dịch vụ lock (lock service) trước khi truy cập file.

_(Hình 8-4: Triển khai sai một distributed lock: client 1 tin rằng nó vẫn còn một lease hợp lệ, mặc dù lease đã hết hạn, và do đó làm hỏng một file trong kho lưu trữ.)_

**Figure 8-4. Triển khai sai một distributed lock: client 1 tin rằng nó vẫn còn một lease hợp lệ, mặc dù lease đã hết hạn, và do đó làm hỏng một file trong kho lưu trữ.**

Vấn đề này là một ví dụ về những gì chúng ta đã thảo luận trong mục "Process Pauses" ở trang 295: nếu client đang giữ lease bị tạm dừng quá lâu, lease của nó sẽ hết hạn. Một client khác có thể lấy được một lease cho cùng file đó, và bắt đầu ghi vào file. Khi client bị tạm dừng quay trở lại, nó tin (một cách sai lầm) rằng nó vẫn còn một lease hợp lệ và tiếp tục cũng ghi vào file. Kết quả là, các thao tác ghi của các client xung đột với nhau và làm hỏng file.

#### Fencing tokens (Fencing token — thẻ rào chắn)

Khi sử dụng một lock hoặc lease để bảo vệ quyền truy cập vào một tài nguyên nào đó, chẳng hạn như kho lưu trữ file trong Figure 8-4, chúng ta cần đảm bảo rằng một node đang ôm ấp niềm tin sai lầm rằng nó là "kẻ được chọn" không thể gây rối loạn cho phần còn lại của hệ thống. Một kỹ thuật khá đơn giản đạt được mục tiêu này được gọi là fencing (rào chắn), và được minh họa trong Figure 8-5.

_(Hình 8-5: Làm cho việc truy cập vào kho lưu trữ trở nên an toàn bằng cách chỉ cho phép các thao tác ghi theo thứ tự fencing token tăng dần.)_

**Figure 8-5. Làm cho việc truy cập vào kho lưu trữ trở nên an toàn bằng cách chỉ cho phép các thao tác ghi theo thứ tự fencing token tăng dần.**

Hãy giả định rằng mỗi lần lock server (máy chủ lock) cấp một lock hoặc lease, nó cũng trả về một fencing token, vốn là một con số tăng lên mỗi lần một lock được cấp (ví dụ, được tăng dần bởi lock service). Khi đó chúng ta có thể yêu cầu rằng mỗi lần một client gửi một yêu cầu ghi đến dịch vụ lưu trữ, nó phải kèm theo fencing token hiện tại của mình.

Trong Figure 8-5, client 1 lấy được lease với token là 33, nhưng sau đó nó rơi vào một pause kéo dài và lease hết hạn. Client 2 lấy được lease với token là 34 (con số luôn tăng) và sau đó gửi yêu cầu ghi của mình đến dịch vụ lưu trữ, kèm theo token 34. Sau đó, client 1 sống lại và gửi thao tác ghi của mình đến dịch vụ lưu trữ, kèm theo giá trị token 33 của nó. Tuy nhiên, máy chủ lưu trữ nhớ rằng nó đã xử lý một thao tác ghi với số token cao hơn (34), và vì vậy nó từ chối yêu cầu với token 33.

Nếu ZooKeeper được sử dụng làm lock service, thì transaction ID `zxid` hoặc node version `cversion` có thể được dùng làm fencing token. Vì chúng được đảm bảo tăng dần một cách đơn điệu (monotonically increasing), nên chúng có các thuộc tính cần thiết [74].

Lưu ý rằng cơ chế này đòi hỏi bản thân tài nguyên phải đóng một vai trò chủ động trong việc kiểm tra token bằng cách từ chối bất kỳ thao tác ghi nào có token cũ hơn token đã được xử lý — chỉ dựa vào việc các client tự kiểm tra trạng thái lock của chính mình là không đủ. Đối với các tài nguyên không hỗ trợ fencing token một cách tường minh, bạn vẫn có thể tìm cách giải quyết quanh giới hạn này (ví dụ, trong trường hợp một dịch vụ lưu trữ file, bạn có thể đưa fencing token vào trong tên file). Tuy nhiên, một dạng kiểm tra nào đó là cần thiết để tránh việc xử lý các yêu cầu nằm ngoài sự bảo vệ của lock.

Việc kiểm tra token ở phía máy chủ có vẻ như là một nhược điểm, nhưng thực ra có thể coi đó là một điều tốt: thật là thiếu khôn ngoan nếu một dịch vụ cho rằng các client của nó sẽ luôn hành xử đúng mực, bởi vì các client thường được vận hành bởi những người mà các ưu tiên của họ rất khác với các ưu tiên của những người vận hành dịch vụ [76]. Do đó, đối với bất kỳ dịch vụ nào, việc tự bảo vệ mình khỏi những client lạm dụng một cách vô tình là một ý tưởng hay.


### Byzantine Faults (Lỗi Byzantine)

Fencing token có thể phát hiện và chặn một node đang vô tình hoạt động sai (ví dụ, vì nó chưa kịp nhận ra rằng lease của mình đã hết hạn). Tuy nhiên, nếu node đó _cố ý_ muốn phá hoại các bảo đảm của hệ thống, nó có thể dễ dàng làm vậy bằng cách gửi những message kèm theo một fencing token giả mạo.

Trong cuốn sách này, ta giả định rằng các node là _không đáng tin cậy nhưng trung thực_ (unreliable but honest): chúng có thể chậm hoặc không bao giờ phản hồi (do một fault), và trạng thái của chúng có thể bị lỗi thời (do một GC pause hoặc do các độ trễ mạng), nhưng ta giả định rằng nếu một node _có_ phản hồi, thì nó đang nói "sự thật": theo những gì nó biết rõ nhất, nó đang chơi đúng theo các quy tắc của protocol.

Các vấn đề của distributed system trở nên khó khăn hơn nhiều nếu có nguy cơ rằng các node có thể "nói dối" (gửi những phản hồi sai hoặc bị hỏng một cách tùy tiện) — ví dụ, nếu một node có thể tuyên bố là đã nhận được một message cụ thể trong khi thực tế nó không hề nhận. Hành vi như vậy được gọi là một _Byzantine fault_ (lỗi Byzantine), và bài toán đạt được consensus (sự đồng thuận) trong môi trường thiếu tin cậy này được gọi là _Byzantine Generals Problem_ (Bài toán các vị tướng Byzantine) [77].

> **The Byzantine Generals Problem (Bài toán các vị tướng Byzantine)**
>
> Byzantine Generals Problem là một sự tổng quát hóa của cái gọi là _Two Generals Problem_ (Bài toán hai vị tướng) [78], vốn hình dung một tình huống trong đó hai vị tướng của quân đội cần thống nhất với nhau về một kế hoạch tác chiến. Vì họ đã dựng trại ở hai địa điểm khác nhau, họ chỉ có thể liên lạc bằng người đưa tin, và những người đưa tin đôi khi bị chậm trễ hoặc lạc mất (giống như các packet trong một mạng). Ta sẽ thảo luận về bài toán consensus này trong Chương 9.
>
> Trong phiên bản Byzantine của bài toán, có _n_ vị tướng cần thống nhất với nhau, và nỗ lực của họ bị cản trở bởi thực tế là có một số kẻ phản bội trong hàng ngũ của họ. Hầu hết các vị tướng đều trung thành, và do đó gửi những message trung thực, nhưng những kẻ phản bội có thể cố gắng lừa dối và gây rối những người khác bằng cách gửi những message giả mạo hoặc không đúng sự thật (trong khi cố gắng không bị phát hiện). Người ta không biết trước ai là kẻ phản bội.
>
> Byzantium là một thành phố Hy Lạp cổ đại mà về sau trở thành Constantinople, ở nơi mà ngày nay là Istanbul thuộc Thổ Nhĩ Kỳ. Không có bất kỳ bằng chứng lịch sử nào cho thấy các vị tướng của Byzantium dễ mưu mô và âm mưu hơn các vị tướng ở những nơi khác. Đúng hơn, cái tên này bắt nguồn từ chữ _Byzantine_ theo nghĩa _phức tạp quá mức, quan liêu, gian xảo_, vốn đã được dùng trong chính trị từ rất lâu trước khi có máy tính [79]. Lamport muốn chọn một quốc tịch sẽ không làm phật lòng bất kỳ độc giả nào, và ông được khuyên rằng gọi nó là _The Albanian Generals Problem_ (Bài toán các vị tướng Albania) không phải là một ý hay [80].

Một hệ thống là _Byzantine fault-tolerant_ (chịu lỗi Byzantine) nếu nó tiếp tục hoạt động đúng đắn ngay cả khi một số node bị trục trặc và không tuân theo protocol, hoặc nếu có những kẻ tấn công độc hại đang can thiệp vào mạng. Mối quan tâm này có liên quan trong một số tình huống cụ thể nhất định. Ví dụ:

- Trong các môi trường hàng không vũ trụ, dữ liệu trong bộ nhớ của một máy tính hoặc trong CPU register có thể trở nên hỏng do bức xạ, khiến nó phản hồi tới các node khác theo những cách tùy tiện không thể đoán trước. Vì một sự cố của hệ thống sẽ rất tốn kém (ví dụ, một chiếc máy bay rơi và làm chết tất cả mọi người trên khoang, hoặc một tên lửa va chạm với Trạm Vũ trụ Quốc tế), nên các hệ thống điều khiển bay phải chịu được các Byzantine fault [81, 82].
- Trong một hệ thống có nhiều tổ chức cùng tham gia, một số bên tham gia có thể cố gắng gian lận hoặc lừa đảo những bên khác. Trong những tình huống như vậy, một node không an toàn nếu chỉ đơn thuần tin tưởng vào các message của một node khác, bởi vì chúng có thể được gửi đi với ý đồ độc hại. Ví dụ, các mạng peer-to-peer (ngang hàng) như Bitcoin và các blockchain khác có thể được xem là một cách để khiến các bên không tin tưởng lẫn nhau thống nhất với nhau về việc một giao dịch có xảy ra hay không, mà không cần dựa vào một thẩm quyền trung tâm (central authority) [83].

Tuy nhiên, trong các loại hệ thống mà ta thảo luận trong cuốn sách này, ta thường có thể giả định một cách an toàn rằng không có Byzantine fault. Trong datacenter của bạn, tất cả các node đều do tổ chức của bạn kiểm soát (nên hy vọng là chúng có thể được tin tưởng) và mức bức xạ thì đủ thấp để cho việc hỏng bộ nhớ (memory corruption) không phải là một vấn đề lớn. Các protocol để làm cho hệ thống có khả năng Byzantine fault-tolerant khá phức tạp [84], và các hệ thống nhúng (embedded system) chịu lỗi thì dựa vào sự hỗ trợ từ mức phần cứng [81]. Trong hầu hết các hệ thống dữ liệu phía server (server-side), chi phí triển khai các giải pháp Byzantine fault-tolerant khiến chúng trở nên thiếu thực tế.

Các ứng dụng web thì _cần_ phải lường trước hành vi tùy tiện và độc hại của các client nằm dưới sự kiểm soát của người dùng cuối (end-user), chẳng hạn như các trình duyệt web. Đây là lý do tại sao việc xác thực đầu vào (input validation), làm sạch (sanitization), và escape đầu ra (output escaping) lại quan trọng đến vậy: ví dụ, để ngăn chặn SQL injection và cross-site scripting. Tuy nhiên, ở đây ta thường không dùng các protocol Byzantine fault-tolerant, mà chỉ đơn giản đặt server làm thẩm quyền quyết định hành vi nào của client là được phép và hành vi nào thì không. Trong các mạng peer-to-peer, nơi không có một thẩm quyền trung tâm như vậy, khả năng Byzantine fault tolerance trở nên có liên quan hơn.

Một bug trong phần mềm có thể được xem là một Byzantine fault, nhưng nếu bạn triển khai cùng một phần mềm cho tất cả các node, thì một thuật toán Byzantine fault-tolerant cũng không thể cứu được bạn. Hầu hết các thuật toán Byzantine fault-tolerant đòi hỏi một đa số áp đảo (supermajority) gồm hơn hai phần ba số node phải hoạt động đúng đắn (tức là, nếu bạn có bốn node, thì nhiều nhất một node có thể bị trục trặc). Để dùng cách tiếp cận này nhằm chống lại các bug, bạn sẽ phải có bốn cài đặt (implementation) độc lập của cùng một phần mềm và hy vọng rằng một bug chỉ xuất hiện trong một trong bốn cài đặt đó.

Tương tự, sẽ rất hấp dẫn nếu một protocol có thể bảo vệ ta khỏi các lỗ hổng bảo mật (vulnerability), các vụ xâm phạm bảo mật (security compromise), và các cuộc tấn công độc hại. Đáng tiếc là điều này cũng không thực tế: trong hầu hết các hệ thống, nếu một kẻ tấn công có thể xâm phạm một node, thì rất có thể chúng cũng có thể xâm phạm tất cả các node, bởi vì chúng nhiều khả năng đang chạy cùng một phần mềm. Do đó, các cơ chế truyền thống (xác thực - authentication, kiểm soát truy cập - access control, mã hóa - encryption, tường lửa - firewall, v.v.) vẫn tiếp tục là phương tiện bảo vệ chính chống lại những kẻ tấn công.

#### Weak forms of lying (Các dạng nói dối yếu)

Mặc dù ta giả định rằng các node nhìn chung là trung thực, nhưng vẫn có thể đáng để thêm vào phần mềm những cơ chế đề phòng các _dạng "nói dối" yếu_ (weak forms of lying) — ví dụ, những message không hợp lệ do các vấn đề phần cứng, các bug phần mềm, và cấu hình sai (misconfiguration). Những cơ chế bảo vệ như vậy không phải là khả năng Byzantine fault tolerance đầy đủ, vì chúng sẽ không chống chịu nổi một đối thủ quyết tâm, nhưng dù sao chúng cũng là những bước đi đơn giản và thực dụng hướng tới độ tin cậy tốt hơn. Ví dụ:

- Các network packet đôi khi quả thực bị hỏng do các vấn đề phần cứng hoặc các bug trong hệ điều hành, driver, router, v.v. Thông thường, các packet bị hỏng sẽ bị bắt được bởi các checksum (tổng kiểm tra) tích hợp sẵn trong TCP và UDP, nhưng đôi khi chúng lọt qua mà không bị phát hiện [85, 86, 87]. Những biện pháp đơn giản thường là đủ để bảo vệ chống lại sự hỏng hóc như vậy, chẳng hạn như các checksum trong protocol ở mức ứng dụng (application-level).
- Một ứng dụng có thể truy cập công khai phải làm sạch (sanitize) một cách cẩn thận bất kỳ đầu vào nào từ người dùng, ví dụ như kiểm tra rằng một giá trị nằm trong một khoảng hợp lý và giới hạn kích thước của các chuỗi (string) để ngăn chặn việc tấn công từ chối dịch vụ (denial of service) thông qua các lần cấp phát bộ nhớ lớn. Một dịch vụ nội bộ nằm sau một tường lửa có thể qua mặt được mà không cần kiểm tra đầu vào quá nghiêm ngặt, nhưng việc kiểm tra tính hợp lý cơ bản (basic sanity-checking) của các giá trị (ví dụ, trong khâu parse protocol [85]) là một ý hay.
- Các NTP client có thể được cấu hình với nhiều địa chỉ server. Khi đồng bộ hóa, client liên hệ với tất cả chúng, ước lượng sai số của chúng, và kiểm tra rằng một đa số các server đồng thuận về một khoảng thời gian nào đó. Miễn là hầu hết các server đều ổn, thì một NTP server bị cấu hình sai đang báo cáo một thời gian không chính xác sẽ bị phát hiện như một điểm ngoại lai (outlier) và bị loại trừ khỏi quá trình đồng bộ hóa [37]. Việc sử dụng nhiều server làm cho NTP trở nên bền vững (robust) hơn so với khi nó chỉ dùng một server duy nhất.


### System Model and Reality (Mô hình hệ thống và thực tế)

Nhiều thuật toán đã được thiết kế để giải quyết các bài toán của distributed systems (hệ thống phân tán) — ví dụ, chúng ta sẽ khảo sát các giải pháp cho bài toán consensus (đồng thuận) trong Chương 9. Để hữu dụng, các thuật toán này cần phải dung thứ (tolerate) được nhiều loại fault (lỗi) khác nhau của distributed systems mà chúng ta đã thảo luận trong chương này.

Các thuật toán cần được viết theo cách không phụ thuộc quá nhiều vào các chi tiết của cấu hình phần cứng và phần mềm mà chúng chạy trên đó. Điều này lại đòi hỏi chúng ta phải bằng cách nào đó hình thức hóa (formalize) các loại fault mà chúng ta kỳ vọng sẽ xảy ra trong một hệ thống. Chúng ta làm điều này bằng cách định nghĩa một _system model_ (mô hình hệ thống), đó là một sự trừu tượng hóa (abstraction) mô tả những thứ mà một thuật toán có thể giả định.

Về các giả định liên quan đến thời gian (timing assumptions), có ba system model thường được sử dụng:

_Synchronous model (mô hình đồng bộ)_

Synchronous model giả định network delay (độ trễ mạng) có giới hạn (bounded), process pauses (sự tạm dừng tiến trình) có giới hạn, và clock error (sai số đồng hồ) có giới hạn. Điều này không hàm ý các clock (đồng hồ) được đồng bộ hoàn toàn chính xác hay network delay bằng không; nó chỉ có nghĩa là bạn biết rằng network delay, các pause, và clock drift (sự trôi đồng hồ) sẽ không bao giờ vượt quá một cận trên (upper bound) cố định nào đó [88]. Synchronous model không phải là một mô hình thực tế của hầu hết các hệ thống thực dụng, bởi vì (như đã thảo luận trong chương này) các unbounded delay (độ trễ không giới hạn) và pause vẫn xảy ra.

_Partially synchronous model (mô hình đồng bộ một phần)_

Partial synchrony (đồng bộ một phần) nghĩa là một hệ thống hành xử giống như một synchronous system trong phần lớn thời gian, nhưng đôi khi nó vượt quá các giới hạn về network delay, process pauses, và clock drift [88]. Đây là một mô hình thực tế của nhiều hệ thống: phần lớn thời gian, mạng và các tiến trình hành xử khá ngoan ngoãn — nếu không thì chúng ta sẽ chẳng bao giờ làm được việc gì — nhưng chúng ta phải tính đến thực tế rằng bất kỳ timing assumption nào cũng có thể thỉnh thoảng bị phá vỡ. Khi điều này xảy ra, network delay, các pause, và clock error có thể trở nên lớn tùy ý (arbitrarily large).

_Asynchronous model (mô hình bất đồng bộ)_

Trong mô hình này, một thuật toán không được phép đưa ra bất kỳ timing assumption nào — thực tế, nó thậm chí không có cả clock (nên nó không thể dùng timeout). Một số thuật toán có thể được thiết kế cho asynchronous model, nhưng nó rất hạn chế.

Hơn nữa, ngoài các vấn đề về thời gian, chúng ta phải xét đến node failures (sự cố node). Ba system model phổ biến nhất cho các node là:

_Crash-stop faults (lỗi dừng-khi-sập)_

Trong crash-stop model, một thuật toán có thể giả định rằng một node chỉ có thể fail (gặp sự cố) theo đúng một cách, đó là bằng cách crash (sập). Điều này có nghĩa là node có thể đột ngột ngừng phản hồi vào bất kỳ thời điểm nào, và sau đó node đó biến mất vĩnh viễn — nó không bao giờ quay trở lại.

_Crash-recovery faults (lỗi sập-rồi-phục-hồi)_

Chúng ta giả định rằng các node có thể crash vào bất kỳ thời điểm nào, và có lẽ bắt đầu phản hồi trở lại sau một khoảng thời gian không xác định. Trong crash-recovery model, các node được giả định là có stable storage (lưu trữ bền vững, tức là lưu trữ trên đĩa phi bay hơi — nonvolatile disk storage) được bảo toàn qua các lần crash, trong khi trạng thái trong bộ nhớ (in-memory state) được giả định là bị mất.

_Byzantine (arbitrary) faults (lỗi Byzantine — lỗi tùy tiện)_

Các node có thể làm tuyệt đối bất cứ điều gì, bao gồm cả việc cố gắng lừa gạt và đánh lừa các node khác, như đã mô tả trong mục trước.

Để mô hình hóa các hệ thống thực, partially synchronous model với crash-recovery faults nhìn chung là mô hình hữu dụng nhất. Nhưng các thuật toán phân tán đối phó với mô hình đó như thế nào?

#### Correctness of an algorithm (Tính đúng đắn của một thuật toán)

Để định nghĩa thế nào là một thuật toán đúng đắn (correct), chúng ta có thể mô tả các thuộc tính (properties) của nó. Ví dụ, đầu ra của một thuật toán sắp xếp có thuộc tính rằng với bất kỳ hai phần tử phân biệt nào của danh sách đầu ra, phần tử nằm xa hơn về phía bên trái thì nhỏ hơn phần tử nằm xa hơn về phía bên phải. Đó chỉ đơn giản là một cách hình thức để định nghĩa thế nào là một danh sách đã được sắp xếp.

Tương tự, chúng ta có thể viết ra các thuộc tính mà chúng ta mong muốn ở một thuật toán phân tán để định nghĩa thế nào là đúng đắn. Ví dụ, nếu chúng ta đang sinh ra các fencing token (thẻ rào chắn) cho một lock (khóa) (xem mục "Fencing tokens" ở trang 303), chúng ta có thể yêu cầu thuật toán có các thuộc tính sau:

_Uniqueness (tính duy nhất)_

Không có hai yêu cầu (request) lấy fencing token nào trả về cùng một giá trị.

_Monotonic sequence (chuỗi đơn điệu)_

Nếu request x trả về token tx, và request y trả về token ty, và x hoàn tất trước khi y bắt đầu, thì tx < ty.

_Availability (tính sẵn sàng)_

Một node yêu cầu một fencing token và không bị crash thì cuối cùng sẽ nhận được một phản hồi.

Một thuật toán là đúng đắn trong một system model nào đó nếu nó luôn thỏa mãn các thuộc tính của mình trong tất cả các tình huống mà chúng ta giả định có thể xảy ra trong system model đó. Nhưng điều này có ý nghĩa gì? Nếu tất cả các node đều crash, hoặc tất cả các network delay đột nhiên trở nên dài vô hạn, thì sẽ không có thuật toán nào có thể làm được việc gì cả.

#### Safety and liveness (Tính an toàn và tính sống)

Để làm rõ tình huống, ta nên phân biệt giữa hai loại thuộc tính khác nhau: safety properties (thuộc tính an toàn) và liveness properties (thuộc tính sống). Trong ví dụ vừa nêu, uniqueness và monotonic sequence là các safety property, còn availability là một liveness property.

Điều gì phân biệt hai loại thuộc tính này? Một dấu hiệu nhận biết là các liveness property thường bao gồm từ "eventually" (cuối cùng, rốt cuộc) trong định nghĩa của chúng. (Và đúng vậy, bạn đoán đúng rồi — eventual consistency (nhất quán cuối cùng) là một liveness property [89].)

Safety thường được định nghĩa một cách phi hình thức là _không có điều gì xấu xảy ra_, còn liveness là _một điều tốt rốt cuộc sẽ xảy ra_. Tuy nhiên, tốt nhất là không nên đọc quá sâu vào các định nghĩa phi hình thức đó, bởi vì ý nghĩa của _tốt_ và _xấu_ là chủ quan. Các định nghĩa thực sự của safety và liveness thì chính xác và mang tính toán học [90]:

- Nếu một safety property bị vi phạm, chúng ta có thể chỉ ra một thời điểm cụ thể tại đó nó bị phá vỡ (ví dụ, nếu thuộc tính uniqueness bị vi phạm, chúng ta có thể xác định thao tác cụ thể trong đó một fencing token trùng lặp đã được trả về). Sau khi một safety property đã bị vi phạm, sự vi phạm đó không thể bị hoàn tác — thiệt hại đã xảy ra rồi.

- Một liveness property thì hoạt động theo chiều ngược lại: nó có thể không thỏa mãn tại một thời điểm nào đó (ví dụ, một node có thể đã gửi một request nhưng chưa nhận được phản hồi), nhưng luôn có hy vọng rằng nó có thể được thỏa mãn trong tương lai (cụ thể là bằng cách nhận được một phản hồi).

Một lợi thế của việc phân biệt giữa safety property và liveness property là nó giúp chúng ta xử lý những system model khó. Đối với các thuật toán phân tán, người ta thường yêu cầu rằng các safety property phải luôn luôn được duy trì, trong mọi tình huống có thể có của một system model [88]. Tức là, ngay cả khi tất cả các node đều crash, hoặc toàn bộ mạng đều fail, thuật toán vẫn phải đảm bảo rằng nó không trả về một kết quả sai (tức là các safety property vẫn được thỏa mãn).

Tuy nhiên, với các liveness property thì chúng ta được phép đưa ra các điều kiện ràng buộc (caveat): ví dụ, chúng ta có thể nói rằng một request chỉ cần nhận được phản hồi nếu đa số (a majority) các node không bị crash, và chỉ khi mạng rốt cuộc phục hồi sau một sự cố ngừng hoạt động (outage). Định nghĩa của partially synchronous model yêu cầu rằng rốt cuộc hệ thống sẽ trở về trạng thái synchronous (đồng bộ) — tức là, bất kỳ giai đoạn gián đoạn mạng nào cũng chỉ kéo dài trong một khoảng thời gian hữu hạn rồi sau đó được khắc phục.

#### Mapping system models to the real world (Ánh xạ system model vào thế giới thực)

Các safety property và liveness property cùng với các system model rất hữu dụng cho việc lập luận về tính đúng đắn của một thuật toán phân tán. Tuy nhiên, khi triển khai (implement) một thuật toán trong thực tế, những sự thật lộn xộn của thực tại lại quay về cắn bạn lần nữa, và trở nên rõ ràng rằng system model là một sự trừu tượng hóa được đơn giản hóa của thực tại.

Ví dụ, các thuật toán trong crash-recovery model nhìn chung giả định rằng dữ liệu trong stable storage sống sót qua các lần crash. Tuy nhiên, điều gì xảy ra nếu dữ liệu trên đĩa bị hỏng (corrupted), hoặc dữ liệu bị xóa sạch do lỗi phần cứng hoặc cấu hình sai (misconfiguration) [91]? Điều gì xảy ra nếu một server có một lỗi firmware và không nhận diện được các ổ cứng của nó khi khởi động lại (reboot), mặc dù các ổ đĩa được gắn đúng cách vào server [92]?

Các thuật toán quorum (số lượng tối thiểu đủ thẩm quyền) (xem mục "Quorums for reading and writing" ở trang 179) dựa vào việc một node ghi nhớ dữ liệu mà nó tuyên bố là đã lưu trữ. Nếu một node có thể bị chứng quên (amnesia) và quên đi dữ liệu đã lưu trữ trước đó, điều đó phá vỡ điều kiện quorum, và do đó phá vỡ tính đúng đắn của thuật toán. Có lẽ cần một system model mới, trong đó chúng ta giả định rằng stable storage hầu hết sống sót qua các lần crash, nhưng đôi khi có thể bị mất. Nhưng khi đó mô hình này lại trở nên khó lập luận hơn.

Phần mô tả lý thuyết của một thuật toán có thể tuyên bố rằng một số điều nào đó đơn giản là được giả định sẽ không xảy ra — và trong các hệ thống non-Byzantine (không phải Byzantine), chúng ta quả thực phải đưa ra một số giả định về những fault nào có thể và không thể xảy ra. Tuy nhiên, một bản triển khai thực tế vẫn có thể phải bao gồm cả mã (code) để xử lý trường hợp một điều gì đó xảy ra mà vốn được giả định là không thể, ngay cả khi việc xử lý đó rốt cuộc chỉ là `printf("Sucks to be you")` và `exit(666)` — tức là, để cho một người vận hành (human operator) dọn dẹp mớ hỗn độn [93]. (Đây có thể nói chính là sự khác biệt giữa khoa học máy tính — computer science — và kỹ thuật phần mềm — software engineering.)

Điều đó không có nghĩa là các system model lý thuyết, trừu tượng là vô giá trị — hoàn toàn ngược lại. Chúng cực kỳ hữu ích trong việc chưng cất sự phức tạp của các hệ thống thực xuống thành một tập hợp các fault có thể quản lý được mà chúng ta có thể lập luận, để chúng ta có thể hiểu được vấn đề và cố gắng giải quyết nó một cách có hệ thống. Chúng ta có thể chứng minh các thuật toán là đúng đắn bằng cách chỉ ra rằng các thuộc tính của chúng luôn được duy trì trong một system model nào đó.

Việc chứng minh một thuật toán là đúng đắn không có nghĩa là bản triển khai của nó trên một hệ thống thực nhất thiết sẽ luôn hành xử đúng đắn. Nhưng đó là một bước đầu tiên rất tốt, bởi vì phân tích lý thuyết có thể phát hiện ra những vấn đề trong một thuật toán mà có thể vẫn ẩn giấu trong một thời gian dài ở một hệ thống thực, và chỉ quay lại cắn bạn khi các giả định của bạn (ví dụ, về thời gian) bị đánh bại do những hoàn cảnh bất thường. Phân tích lý thuyết và kiểm thử thực nghiệm (empirical testing) đều quan trọng như nhau.


## Summary (Tóm tắt)

Trong chương này chúng ta đã thảo luận về một loạt các vấn đề có thể xảy ra trong distributed systems (hệ thống phân tán), bao gồm:

- Bất cứ khi nào bạn cố gắng gửi một packet (gói tin) qua mạng, nó có thể bị mất hoặc bị trì hoãn một cách tùy ý. Tương tự, phản hồi cũng có thể bị mất hoặc bị trì hoãn, vì vậy nếu bạn không nhận được phản hồi, bạn không có cách nào biết được liệu thông điệp đã đến nơi hay chưa.
- Clock (đồng hồ) của một node (nút) có thể lệch khá nhiều so với các node khác (dù bạn đã nỗ lực hết sức để thiết lập NTP), nó có thể đột nhiên nhảy tiến hoặc lùi về thời gian, và việc dựa vào nó là nguy hiểm bởi vì rất có khả năng bạn không có một thước đo tốt cho error interval (khoảng sai số) của clock.
- Một process (tiến trình) có thể tạm dừng (pause) trong một khoảng thời gian đáng kể tại bất kỳ điểm nào trong quá trình thực thi của nó (có lẽ do một stop-the-world garbage collector — bộ thu gom rác dừng-toàn-bộ-thế-giới), bị các node khác tuyên bố là đã chết, rồi sau đó sống lại mà không hề nhận ra rằng nó đã từng bị tạm dừng.

Việc các partial failures (sự cố cục bộ) như vậy có thể xảy ra chính là đặc điểm định nghĩa của distributed systems. Bất cứ khi nào phần mềm cố gắng làm bất cứ điều gì liên quan đến các node khác, luôn có khả năng rằng đôi khi nó có thể thất bại, hoặc ngẫu nhiên chạy chậm đi, hoặc hoàn toàn không phản hồi (và cuối cùng bị time out — hết thời gian chờ). Trong distributed systems, chúng ta cố gắng xây dựng khả năng chịu đựng (tolerance) các partial failures vào trong phần mềm, để cho hệ thống xét như một tổng thể có thể tiếp tục hoạt động ngay cả khi một số bộ phận cấu thành của nó bị hỏng.

Để dung thứ (tolerate) các fault (lỗi), bước đầu tiên là phát hiện chúng, nhưng ngay cả điều đó cũng khó. Hầu hết các hệ thống không có một cơ chế chính xác để phát hiện liệu một node đã thất bại hay chưa, vì vậy hầu hết các thuật toán phân tán đều dựa vào timeout để xác định liệu một node ở xa có còn khả dụng hay không. Tuy nhiên, timeout không thể phân biệt giữa lỗi mạng (network failure) và lỗi node (node failure), và độ trễ mạng biến thiên (variable network delay) đôi khi khiến một node bị nghi oan là đã sập (crash). Hơn nữa, đôi khi một node có thể ở trong trạng thái suy giảm (degraded state): ví dụ, một giao diện mạng Gigabit có thể đột nhiên tụt xuống thông lượng 1 Kb/s do một lỗi driver [94]. Một node "khập khiễng" nhưng chưa chết như vậy thậm chí còn khó xử lý hơn cả một node đã thất bại một cách sạch sẽ (cleanly failed).

Một khi một fault được phát hiện, việc làm cho hệ thống dung thứ nó cũng không hề dễ dàng: không có biến toàn cục (global variable), không có bộ nhớ chia sẻ (shared memory), không có common knowledge (kiến thức chung) hay bất kỳ loại trạng thái chia sẻ (shared state) nào khác giữa các máy. Các node thậm chí không thể đồng thuận về việc bây giờ là mấy giờ, chứ đừng nói đến bất cứ điều gì sâu sắc hơn. Cách duy nhất để thông tin có thể truyền từ một node sang một node khác là gửi nó qua unreliable network (mạng không đáng tin cậy). Các quyết định lớn không thể được đưa ra một cách an toàn bởi một node đơn lẻ, vì vậy chúng ta cần các giao thức (protocol) huy động sự trợ giúp từ các node khác và cố gắng đạt được một quorum (số đại biểu tối thiểu) đồng thuận.

Nếu bạn đã quen với việc viết phần mềm trong sự hoàn hảo toán học lý tưởng hóa của một chiếc máy tính đơn lẻ, nơi cùng một thao tác luôn trả về cùng một kết quả một cách tất định (deterministically), thì việc chuyển sang thực tại vật lý lộn xộn của distributed systems có thể là một cú sốc nho nhỏ. Ngược lại, các kỹ sư distributed systems thường sẽ coi một vấn đề là tầm thường nếu nó có thể được giải quyết trên một chiếc máy tính đơn lẻ [5], và quả thực một chiếc máy tính đơn lẻ ngày nay có thể làm được rất nhiều [95]. Nếu bạn có thể tránh việc mở chiếc hộp Pandora và đơn giản là giữ mọi thứ trên một chiếc máy đơn lẻ, thì nói chung điều đó là đáng làm.

Tuy nhiên, như đã thảo luận trong phần giới thiệu của Phần II, khả năng mở rộng (scalability) không phải là lý do duy nhất để muốn sử dụng một distributed system. Khả năng chịu lỗi (fault tolerance) và độ trễ thấp (low latency) (bằng cách đặt dữ liệu gần với người dùng về mặt địa lý) là những mục tiêu cũng quan trọng không kém, và những điều đó không thể đạt được với một node đơn lẻ.

Trong chương này chúng ta cũng đã đi vào một vài nhánh phụ để khám phá xem liệu sự không đáng tin cậy của mạng, clock và process có phải là một quy luật tất yếu của tự nhiên hay không. Chúng ta đã thấy rằng nó không phải vậy: ta hoàn toàn có thể đưa ra những đảm bảo phản hồi real-time cứng (hard real-time) và những độ trễ bị giới hạn (bounded delays) trong mạng, nhưng làm như vậy thì rất tốn kém và dẫn đến mức sử dụng (utilization) tài nguyên phần cứng thấp hơn. Hầu hết các hệ thống không trọng yếu về an toàn (non-safety-critical) chọn phương án rẻ và không đáng tin cậy thay vì đắt đỏ và đáng tin cậy.

Chúng ta cũng đã đề cập tới các siêu máy tính (supercomputer), vốn giả định các thành phần đáng tin cậy và do đó phải bị dừng lại và khởi động lại toàn bộ khi một thành phần thực sự thất bại. Trái lại, distributed systems có thể chạy mãi mãi mà không bị gián đoạn ở cấp độ dịch vụ (service level), bởi vì tất cả các fault và việc bảo trì đều có thể được xử lý ở cấp độ node — ít nhất là về mặt lý thuyết. (Trên thực tế, nếu một thay đổi cấu hình tồi được triển khai (rolled out) tới tất cả các node, điều đó vẫn sẽ khiến một distributed system gục ngã.)

Chương này đã hoàn toàn nói về các vấn đề, và đã cho chúng ta một viễn cảnh ảm đạm. Trong chương tiếp theo chúng ta sẽ chuyển sang các giải pháp, và thảo luận một số thuật toán đã được thiết kế để đương đầu với tất cả các vấn đề trong distributed systems.


