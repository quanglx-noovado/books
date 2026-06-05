# Chapter 1 — An Introduction to Concurrency (Giới thiệu về Concurrency)

> Bản dịch tiếng Việt sách **"Concurrency in Go"** (Katherine Cox-Buday, O'Reilly 2017). Dịch **đầy đủ, không lược bỏ**; giữ nguyên thuật ngữ chuyên ngành tiếng Anh, kèm giải thích _in nghiêng_ ở những chỗ khó. Dùng cho mục đích học cá nhân.

Concurrency là một từ thú vị, bởi vì nó mang những ý nghĩa khác nhau đối với những người khác nhau trong lĩnh vực của chúng ta. Bên cạnh "concurrency" (tính đồng thời), có thể bạn đã từng nghe người ta nhắc đến những từ như "asynchronous" (bất đồng bộ), "parallel" (song song), hay "threaded" (theo luồng). Một số người coi những từ này có cùng một nghĩa, trong khi những người khác lại phân biệt rất rạch ròi giữa từng từ đó. Nếu chúng ta sắp dành thời lượng của cả một cuốn sách để bàn về concurrency, thì sẽ rất có ích nếu trước tiên ta dành chút thời gian để bàn về điều chúng ta muốn nói khi nói "concurrency".

Chúng ta sẽ dành một chút thời gian cho khía cạnh triết lý của concurrency trong Chương 2, nhưng còn bây giờ thì hãy tạm chấp nhận một định nghĩa mang tính thực tiễn, định nghĩa này sẽ làm nền tảng cho sự hiểu biết của chúng ta.

Khi đa số mọi người dùng từ "concurrent" (đồng thời), họ thường ám chỉ một tiến trình (process) diễn ra đồng thời với một hoặc nhiều tiến trình khác. Người ta cũng thường ngầm hiểu rằng tất cả các tiến trình này đang cùng tiến triển vào khoảng cùng một thời điểm. Theo định nghĩa này, một cách dễ hình dung là nghĩ về con người. Ngay lúc này bạn đang đọc câu này, trong khi những người khác trên thế giới cùng lúc đó đang sống cuộc đời của họ. Họ đang tồn tại một cách concurrent (đồng thời) với bạn.

> _**Giải thích:** Hãy tưởng tượng một quán cà phê. Bạn đang nhâm nhi cà phê và đọc sách, người pha chế đang làm đồ uống, anh nhân viên giao hàng đang chạy xe đến, ông chủ đang tính tiền. Tất cả những "tiến trình" này đều đang diễn ra cùng một lúc và cùng nhích về phía trước — đó chính là concurrency trong đời thực._

Concurrency là một chủ đề rộng lớn trong khoa học máy tính, và từ định nghĩa này nảy sinh ra đủ mọi loại chủ đề: lý thuyết, các cách tiếp cận để mô hình hóa concurrency, tính đúng đắn của logic, các vấn đề thực tiễn — thậm chí cả vật lý lý thuyết! Chúng ta sẽ điểm qua một vài chủ đề phụ trợ trong suốt cuốn sách, nhưng phần lớn chúng ta sẽ bám sát những vấn đề thực tiễn liên quan đến việc hiểu concurrency trong bối cảnh của Go, cụ thể là: Go lựa chọn mô hình hóa concurrency như thế nào, những vấn đề nào nảy sinh từ mô hình này, và làm thế nào chúng ta có thể kết hợp các primitive (thành phần nguyên thủy) trong mô hình này để giải quyết các bài toán.

Trong chương này, chúng ta sẽ nhìn một cách bao quát vào một số lý do khiến concurrency trở thành một chủ đề quan trọng đến vậy trong khoa học máy tính, vì sao concurrency lại khó và đáng để nghiên cứu cẩn thận, và — quan trọng nhất — là ý tưởng rằng bất chấp những thách thức đó, Go có thể làm cho các chương trình trở nên rõ ràng hơn và nhanh hơn bằng cách sử dụng các concurrency primitive của nó.

Cũng như hầu hết những con đường dẫn tới sự thấu hiểu, chúng ta sẽ bắt đầu với một chút lịch sử. Trước tiên hãy cùng xem concurrency đã trở thành một chủ đề quan trọng đến như vậy bằng cách nào.

## Moore's Law, Web Scale, và mớ hỗn độn chúng ta đang gặp

Năm 1965, Gordon Moore đã viết một bài báo dài ba trang mô tả cả sự hợp nhất của thị trường điện tử hướng tới các mạch tích hợp (integrated circuit), và việc số lượng linh kiện trong một mạch tích hợp tăng gấp đôi mỗi năm trong ít nhất một thập kỷ. Năm 1975, ông đã điều chỉnh lại dự đoán này để khẳng định rằng số lượng linh kiện trên một mạch tích hợp sẽ tăng gấp đôi sau mỗi hai năm. Dự đoán này ít nhiều vẫn đúng cho đến gần đây — vào khoảng năm 2012.

Một số công ty đã thấy trước sự chậm lại trong tốc độ mà định luật Moore (Moore's law) dự đoán và bắt đầu nghiên cứu những cách khác để tăng sức mạnh tính toán. Như người ta vẫn nói, cái khó ló cái khôn (necessity is the mother of innovation — nhu cầu là mẹ của sáng tạo), và chính theo cách này mà các bộ xử lý đa nhân (multicore processor) đã ra đời.

Điều này trông giống như một cách thông minh để giải quyết các vấn đề giới hạn của định luật Moore, nhưng các nhà khoa học máy tính chẳng mấy chốc đã thấy mình phải đối mặt với giới hạn của một định luật khác: định luật Amdahl (Amdahl's law), được đặt theo tên của kiến trúc sư máy tính Gene Amdahl.

Định luật Amdahl mô tả một cách để mô hình hóa những lợi ích tiềm năng về hiệu năng từ việc triển khai giải pháp cho một bài toán theo phương thức song song (parallel). Nói một cách đơn giản, nó khẳng định rằng những lợi ích đó bị giới hạn bởi việc bao nhiêu phần của chương trình bắt buộc phải được viết theo cách tuần tự (sequential).

Ví dụ, hãy hình dung bạn đang viết một chương trình chủ yếu dựa trên giao diện đồ họa (GUI): người dùng được trình bày một giao diện, nhấp vào một số nút, và mọi thứ diễn ra. Loại chương trình này bị giới hạn bởi một phần tuần tự rất lớn trong pipeline (chuỗi xử lý): sự tương tác của con người. Bất kể bạn cung cấp cho chương trình này bao nhiêu nhân (core) đi nữa, nó vẫn sẽ luôn bị giới hạn bởi việc người dùng có thể tương tác với giao diện nhanh đến mức nào.

> _**Giải thích:** Hãy tưởng tượng một quầy thu ngân ở siêu thị. Dù bạn mở thêm bao nhiêu quầy (thêm core) đi nữa, nếu khách hàng vẫn phải tự tay lấy từng món hàng ra khỏi giỏ rồi đặt lên băng chuyền, tốc độ chung vẫn bị kẹt ở chỗ con người làm việc đó nhanh hay chậm._

Bây giờ hãy xem xét một ví dụ khác, tính các chữ số của số pi. Nhờ một lớp thuật toán gọi là spigot algorithm (thuật toán vòi nước), bài toán này được gọi là embarrassingly parallel (song song "đến mức ngượng ngùng" — tức cực kỳ dễ song song hóa), một thuật ngữ kỹ thuật mà — dù nghe có vẻ như được bịa ra — lại có nghĩa là nó có thể dễ dàng được chia thành các tác vụ song song. Trong trường hợp này, có thể đạt được những lợi ích đáng kể bằng cách cung cấp thêm nhiều nhân cho chương trình của bạn, và bài toán mới của bạn trở thành làm thế nào để kết hợp và lưu trữ các kết quả.

Định luật Amdahl giúp chúng ta hiểu sự khác biệt giữa hai bài toán này, và có thể giúp chúng ta quyết định liệu việc song song hóa (parallelization) có phải là cách đúng đắn để giải quyết các mối lo về hiệu năng trong hệ thống của mình hay không.

Đối với những bài toán thuộc loại embarrassingly parallel, bạn được khuyến nghị viết ứng dụng của mình sao cho nó có thể mở rộng theo chiều ngang (scale horizontally). Điều này nghĩa là bạn có thể lấy các instance (thực thể) của chương trình, chạy chúng trên nhiều CPU hơn, hoặc nhiều máy hơn, và điều này sẽ khiến thời gian chạy (runtime) của hệ thống được cải thiện. Các bài toán embarrassingly parallel phù hợp với mô hình này rất tốt bởi vì việc cấu trúc chương trình của bạn theo cách mà bạn có thể gửi từng phần (chunk) của một bài toán đến các instance khác nhau của ứng dụng là rất dễ dàng.

Việc mở rộng theo chiều ngang trở nên dễ dàng hơn nhiều vào đầu những năm 2000 khi một mô hình mới (paradigm) bắt đầu được áp dụng rộng rãi: điện toán đám mây (cloud computing). Mặc dù có những dấu hiệu cho thấy cụm từ này đã được sử dụng từ tận những năm 1970, nhưng đầu những năm 2000 mới là lúc ý tưởng này thực sự bén rễ trong tinh thần thời đại (zeitgeist). Điện toán đám mây hàm ý một loại quy mô và cách tiếp cận mới đối với việc triển khai ứng dụng (application deployment) và mở rộng theo chiều ngang. Thay vì những cỗ máy mà bạn chăm chút tỉ mỉ, cài đặt phần mềm lên, và bảo trì, điện toán đám mây hàm ý quyền truy cập vào những kho tài nguyên khổng lồ được cấp phát (provision) thành các máy phục vụ cho khối lượng công việc theo yêu cầu (on-demand). Các cỗ máy trở thành thứ gì đó gần như phù du (ephemeral), và được cấp phát với những đặc tính được điều chỉnh riêng cho phù hợp với các chương trình mà chúng sẽ chạy. Thông thường (nhưng không phải lúc nào cũng vậy), những kho tài nguyên này được đặt trong các trung tâm dữ liệu (data center) thuộc sở hữu của các công ty khác.

Sự thay đổi này đã khuyến khích một kiểu tư duy mới. Bỗng nhiên, các nhà phát triển (developer) có được quyền truy cập tương đối rẻ vào những lượng sức mạnh tính toán khổng lồ mà họ có thể dùng để giải quyết các bài toán lớn. Giờ đây các giải pháp có thể trải rộng một cách dễ dàng trên nhiều máy và thậm chí nhiều khu vực địa lý trên toàn cầu. Điện toán đám mây đã làm cho cả một tập hợp giải pháp hoàn toàn mới trở nên khả thi cho những bài toán mà trước đây chỉ có các gã khổng lồ công nghệ mới giải được.

Nhưng điện toán đám mây cũng đặt ra nhiều thách thức mới. Việc cấp phát những tài nguyên này, việc giao tiếp giữa các instance máy, và việc tổng hợp cùng lưu trữ các kết quả, tất cả đều trở thành những bài toán cần giải. Nhưng trong số khó nhằn nhất là việc tìm ra cách mô hình hóa code một cách concurrent (đồng thời). Việc các mảnh trong giải pháp của bạn có thể đang chạy trên những cỗ máy khác nhau đã làm trầm trọng thêm một số vấn đề thường gặp khi mô hình hóa một bài toán theo cách concurrent. Việc giải quyết thành công những vấn đề này chẳng mấy chốc đã dẫn đến một kiểu thương hiệu mới cho phần mềm, web scale (quy mô web).

Nếu phần mềm đạt web scale thì, trong số những điều khác, bạn có thể kỳ vọng rằng nó sẽ embarrassingly parallel; tức là, phần mềm web scale thường được kỳ vọng có khả năng xử lý hàng trăm nghìn (hoặc nhiều hơn) khối lượng công việc đồng thời bằng cách bổ sung thêm nhiều instance của ứng dụng. Điều này tạo điều kiện cho đủ loại đặc tính như nâng cấp luân phiên (rolling upgrade), kiến trúc co giãn có thể mở rộng theo chiều ngang (elastic horizontally scalable architecture), và phân tán theo địa lý (geographic distribution). Nó cũng giới thiệu những cấp độ phức tạp mới cả về mặt thấu hiểu lẫn khả năng chịu lỗi (fault tolerance).

Và chính trong thế giới của đa nhân (multiple core), điện toán đám mây, web scale, cùng những bài toán có thể song song hóa được hoặc không này mà chúng ta tìm thấy nhà phát triển hiện đại, có lẽ hơi choáng ngợp một chút. Trách nhiệm theo cách nói cửa miệng (the proverbial buck — quả bóng trách nhiệm) đã được chuyền đến tay chúng ta, và chúng ta được kỳ vọng phải vươn lên đương đầu với thách thức giải quyết các bài toán trong giới hạn của phần cứng mà chúng ta được giao. Năm 2005, Herb Sutter đã viết một bài báo cho tạp chí Dr. Dobb's, với tiêu đề "The free lunch is over: A fundamental turn toward concurrency in software" (Bữa trưa miễn phí đã hết: Một bước ngoặt căn bản hướng tới concurrency trong phần mềm). Tiêu đề này thật đắt, và bài báo thì có tầm nhìn xa. Về cuối bài, Sutter khẳng định: "Chúng ta đang rất cần một mô hình lập trình (programming model) cho concurrency ở cấp độ cao hơn so với những gì các ngôn ngữ cung cấp ngày nay."

Để biết tại sao Sutter lại dùng những lời lẽ mạnh mẽ đến vậy, chúng ta phải xem xét tại sao concurrency lại khó làm cho đúng đến thế.


## Vì sao Concurrency lại khó?

Code concurrent (đồng thời) nổi tiếng là khó viết cho đúng. Thường thì phải qua một vài lần lặp đi lặp lại mới khiến nó hoạt động được như mong đợi, và ngay cả khi đó, cũng không hiếm khi các bug tồn tại trong code suốt nhiều năm trời cho đến khi một thay đổi nào đó về mặt thời điểm (việc sử dụng đĩa nhiều hơn, nhiều người dùng đăng nhập vào hệ thống hơn, v.v.) khiến một bug trước đây chưa từng bị phát hiện ngóc đầu dậy. Quả thật, đối với chính cuốn sách này, tôi đã nhờ càng nhiều người soi vào code càng tốt để cố gắng giảm thiểu điều này.

May mắn thay, mọi người đều gặp phải cùng những vấn đề như nhau khi làm việc với code concurrent. Chính vì vậy, các nhà khoa học máy tính đã có thể đặt tên cho những vấn đề phổ biến này, điều đó cho phép chúng ta thảo luận về việc chúng phát sinh như thế nào, vì sao chúng phát sinh, và làm thế nào để giải quyết chúng.

Vậy nên hãy bắt đầu thôi. Sau đây là một số trong những vấn đề phổ biến nhất khiến cho việc làm việc với code concurrent vừa gây bực bội vừa thú vị.

### Race Conditions (Điều kiện tranh chấp)

Một race condition (điều kiện tranh chấp) xảy ra khi hai hoặc nhiều thao tác buộc phải thực thi theo đúng thứ tự, nhưng chương trình lại không được viết sao cho thứ tự này được đảm bảo duy trì.

Hầu hết thời gian, điều này thể hiện ra dưới dạng cái được gọi là data race (tranh chấp dữ liệu), trong đó một thao tác concurrent cố gắng đọc một biến trong khi tại một thời điểm nào đó không xác định được, một thao tác concurrent khác lại đang cố gắng ghi vào cùng biến đó.

Đây là một ví dụ cơ bản:

```go
1 var data int
2 go func() {
3     data++
4 }()
5 if data == 0 {
6     fmt.Printf("the value is %v.\n", data)
7 }
```

> _**Giải thích:** Hãy tưởng tượng hai người cùng đứng trước một tấm bảng. Một người được giao nhiệm vụ ghi thêm một dấu gạch lên bảng (data++), còn người kia được giao nhiệm vụ đọc số dấu gạch trên bảng rồi đọc to lên. Nếu không ai dặn dò ai phải làm trước làm sau, thì kết quả "đọc to lên" sẽ tùy thuộc vào việc may rủi ai nhanh tay hơn — đó chính là một race condition._

Trong Go, bạn có thể dùng từ khóa `go` để chạy một hàm một cách concurrent. Làm như vậy sẽ tạo ra cái được gọi là một goroutine. Chúng ta sẽ thảo luận chi tiết về điều này trong phần "Goroutines" ở trang 37.

Ở đây, dòng 3 và dòng 5 đều đang cố gắng truy cập biến `data`, nhưng không có gì đảm bảo việc này có thể xảy ra theo thứ tự nào. Có ba kết quả khả dĩ khi chạy đoạn code này:

- Không có gì được in ra. Trong trường hợp này, dòng 3 đã được thực thi trước dòng 5.
- "the value is 0" được in ra. Trong trường hợp này, dòng 5 và dòng 6 đã được thực thi trước dòng 3.
- "the value is 1" được in ra. Trong trường hợp này, dòng 5 đã được thực thi trước dòng 3, nhưng dòng 3 đã được thực thi trước dòng 6.

Như bạn có thể thấy, chỉ vài dòng code sai cũng có thể đưa vào chương trình của bạn một mức độ biến thiên (variability) khổng lồ.

Hầu hết thời gian, các data race được đưa vào là bởi vì các lập trình viên đang suy nghĩ về vấn đề một cách tuần tự (sequentially). Họ giả định rằng vì một dòng code nằm trước một dòng khác nên nó sẽ chạy trước. Họ giả định rằng goroutine ở trên sẽ được lập lịch (scheduled) và thực thi trước khi biến `data` được đọc trong câu lệnh `if`.

Khi viết code concurrent, bạn phải tỉ mỉ duyệt qua các kịch bản khả dĩ. Trừ khi bạn đang vận dụng một số kỹ thuật mà chúng ta sẽ đề cập đến ở phần sau của cuốn sách, bạn không có gì đảm bảo rằng code của bạn sẽ chạy theo đúng thứ tự mà nó được liệt kê trong mã nguồn. Đôi khi tôi thấy sẽ hữu ích nếu hình dung ra một khoảng thời gian lớn trôi qua giữa các thao tác. Hãy tưởng tượng một giờ đồng hồ trôi qua giữa thời điểm goroutine được gọi và thời điểm nó được chạy. Phần còn lại của chương trình sẽ hành xử như thế nào? Sẽ ra sao nếu phải mất một giờ đồng hồ giữa lúc goroutine thực thi thành công và lúc chương trình đi tới câu lệnh `if`? Suy nghĩ theo cách này giúp ích cho tôi bởi vì đối với một máy tính, thang đo (scale) có thể khác đi, nhưng các chênh lệch thời gian tương đối thì gần như vẫn y hệt.

Quả thật, một số lập trviên rơi vào cái bẫy rắc các lệnh sleep khắp nơi trong code của họ chính bởi vì điều đó dường như giải quyết được các vấn đề concurrency của họ. Hãy thử làm như vậy trong chương trình ở trên:

```go
1 var data int
2 go func() { data++ }()
3 time.Sleep(1 * time.Second) // Cách này dở! (This is bad!)
4 if data == 0 {
5     fmt.Printf("the value is %v.\n", data)
6 }
```

Liệu chúng ta đã giải quyết được data race của mình chưa? Chưa. Trên thực tế, cả ba kết quả vẫn có khả năng phát sinh từ chương trình này, chỉ là ngày càng ít có khả năng hơn mà thôi. Chúng ta càng sleep lâu hơn trong khoảng giữa lúc gọi goroutine và lúc kiểm tra giá trị của `data`, thì chương trình của chúng ta càng tiến gần hơn tới chỗ đạt được tính đúng đắn — nhưng xác suất này chỉ tiệm cận (asymptotically approaches) tính đúng đắn về mặt logic; nó sẽ không bao giờ đúng đắn về mặt logic một cách thực sự.

Ngoài điều này ra, giờ đây chúng ta còn đưa vào thuật toán của mình một sự kém hiệu quả. Bây giờ chúng ta phải sleep một giây để khiến cho khả năng chúng ta không gặp data race tăng lên. Nếu chúng ta vận dụng đúng các công cụ phù hợp, có lẽ chúng ta đã chẳng phải chờ đợi gì cả, hoặc sự chờ đợi đó có thể chỉ là một micro giây mà thôi.

Điều rút ra ở đây là bạn luôn luôn nên nhắm tới tính đúng đắn về mặt logic (logical correctness). Việc đưa các lệnh sleep vào code của bạn có thể là một cách tiện lợi để debug các chương trình concurrent, nhưng chúng không phải là một giải pháp.

Race conditions là một trong những loại bug concurrency nguy hiểm ngấm ngầm nhất, bởi vì chúng có thể không lộ diện cho đến tận nhiều năm sau khi code đã được đưa vào môi trường production (vận hành thực tế). Chúng thường được thúc đẩy bởi một sự thay đổi trong môi trường mà code đang thực thi, hoặc bởi một sự kiện chưa từng có tiền lệ. Trong những trường hợp đó, code có vẻ như đang hành xử đúng đắn, nhưng trên thực tế, chỉ đơn thuần là có một khả năng rất cao rằng các thao tác sẽ được thực thi đúng thứ tự mà thôi. Không sớm thì muộn, chương trình rồi sẽ gây ra một hậu quả ngoài ý muốn.


### Atomicity (Tính nguyên tử)

Khi một thứ gì đó được xem là atomic (nguyên tử), hay được nói là có thuộc tính atomicity (tính nguyên tử), điều này nghĩa là trong phạm vi ngữ cảnh (context) mà nó đang hoạt động, nó không thể chia tách (indivisible), hay không thể bị ngắt giữa chừng (uninterruptible). Vậy điều đó thực sự có nghĩa là gì, và tại sao việc biết điều này lại quan trọng khi làm việc với code concurrent (đồng thời)?

Điều đầu tiên cực kỳ quan trọng là từ "context" (ngữ cảnh). Một thứ gì đó có thể atomic trong ngữ cảnh này, nhưng lại không atomic trong ngữ cảnh khác. Các thao tác (operations) atomic trong ngữ cảnh process (tiến trình) của bạn có thể không atomic trong ngữ cảnh của hệ điều hành (operating system); các thao tác atomic trong ngữ cảnh của hệ điều hành có thể không atomic trong ngữ cảnh của máy tính của bạn; và các thao tác atomic trong ngữ cảnh của máy tính của bạn có thể không atomic trong ngữ cảnh ứng dụng của bạn. Nói cách khác, tính atomicity của một thao tác có thể thay đổi tùy thuộc vào phạm vi (scope) đang được định nghĩa hiện tại. Sự thật này có thể vừa có lợi vừa có hại cho bạn!

Khi suy nghĩ về atomicity, rất thường xuyên điều đầu tiên bạn cần làm là định nghĩa ngữ cảnh, hay phạm vi, mà thao tác sẽ được xem là atomic trong đó. Mọi thứ đều bắt nguồn từ điều này.

> **Fun Fact (Sự thật thú vị)**
>
> Vào năm 2006, công ty trò chơi điện tử Blizzard đã thắng kiện MDY Industries với số tiền 6.000.000 USD vì đã tạo ra một chương trình tên là "Glider", chương trình này có thể tự động chơi trò chơi của họ, World of Warcraft, mà không cần sự can thiệp của người dùng. Những loại chương trình như vậy thường được gọi là "bots" (viết tắt của robots).
>
> Vào thời điểm đó, World of Warcraft có một chương trình chống gian lận tên là "Warden", chương trình này sẽ chạy bất cứ khi nào bạn chơi trò chơi. Trong số nhiều thứ khác, Warden sẽ quét bộ nhớ (memory) của máy chủ (host machine) và chạy một heuristic (phương pháp dò tìm theo kinh nghiệm) để tìm các chương trình có vẻ như đang được dùng để gian lận.
>
> Glider đã né tránh thành công sự kiểm tra này bằng cách tận dụng khái niệm atomic context (ngữ cảnh nguyên tử). Warden coi việc quét bộ nhớ trên máy như một thao tác atomic, nhưng Glider lại sử dụng các hardware interrupt (ngắt phần cứng) để ẩn mình đi trước khi việc quét này bắt đầu! Việc Warden quét bộ nhớ là atomic trong ngữ cảnh của process, nhưng không atomic trong ngữ cảnh của hệ điều hành.

Bây giờ hãy cùng xem xét các thuật ngữ "indivisible" (không thể chia tách) và "uninterruptible" (không thể bị ngắt giữa chừng). Các thuật ngữ này nghĩa là trong ngữ cảnh bạn đã định nghĩa, một thứ gì đó atomic sẽ xảy ra trọn vẹn toàn bộ mà không có bất cứ điều gì khác xảy ra đồng thời trong ngữ cảnh đó. Điều này vẫn còn khó hiểu, vậy hãy cùng xem một ví dụ:

```go
i++
```

Đây gần như là ví dụ đơn giản nhất mà bất cứ ai có thể nghĩ ra, vậy mà nó lại dễ dàng minh họa cho khái niệm atomicity. Nó trông có vẻ atomic, nhưng một phân tích ngắn gọn sẽ cho thấy có vài thao tác:

- Lấy ra (retrieve) giá trị của i.
- Tăng (increment) giá trị của i.
- Lưu (store) giá trị của i.

Trong khi mỗi thao tác trong số này khi đứng riêng lẻ đều atomic, thì sự kết hợp của cả ba lại có thể không atomic, tùy thuộc vào ngữ cảnh của bạn. Điều này hé lộ một thuộc tính thú vị của các thao tác atomic: việc kết hợp chúng lại không nhất thiết tạo ra một thao tác atomic lớn hơn. Việc làm cho thao tác trở nên atomic phụ thuộc vào việc bạn muốn nó atomic trong ngữ cảnh nào. Nếu ngữ cảnh của bạn là một chương trình không có process concurrent (tiến trình đồng thời) nào, thì đoạn code này là atomic trong ngữ cảnh đó. Nếu ngữ cảnh của bạn là một goroutine không để lộ i ra cho các goroutine khác, thì đoạn code này là atomic.

Vậy tại sao chúng ta lại quan tâm? Atomicity quan trọng bởi vì nếu một thứ gì đó là atomic, thì một cách ngầm định, nó an toàn trong các ngữ cảnh concurrent. Điều này cho phép chúng ta soạn (compose) ra những chương trình đúng đắn về mặt logic, và—như chúng ta sẽ thấy sau này—thậm chí có thể đóng vai trò như một cách để tối ưu hóa các chương trình concurrent.

Hầu hết các câu lệnh (statements) đều không atomic, chưa kể đến các hàm (functions), phương thức (methods), và chương trình. Nếu atomicity là chìa khóa để soạn ra những chương trình đúng đắn về mặt logic, và hầu hết các câu lệnh lại không atomic, thì làm thế nào chúng ta dung hòa được hai điều này? Chúng ta sẽ đi sâu hơn vào sau này, nhưng nói ngắn gọn là chúng ta có thể ép buộc (force) tính atomicity bằng cách áp dụng nhiều kỹ thuật khác nhau. Khi đó, nghệ thuật trở thành việc xác định những vùng nào trong code của bạn cần phải atomic, và ở mức độ chi tiết (granularity) nào. Chúng ta sẽ thảo luận về một số thách thức này trong phần tiếp theo.


### Memory Access Synchronization (Đồng bộ truy cập bộ nhớ)

Giả sử chúng ta có một data race (cuộc đua dữ liệu): hai tiến trình đồng thời (concurrent processes) đang cố gắng truy cập vào cùng một vùng bộ nhớ, và cách chúng truy cập vào bộ nhớ đó không có tính atomic (nguyên tử). Ví dụ về một data race đơn giản trước đó của chúng ta sẽ phù hợp với một vài thay đổi nhỏ:

```go
var data int
go func() { data++ }()
if data == 0 {
	fmt.Println("the value is 0.")
} else {
	fmt.Printf("the value is %v.\n", data)
}
```

Ở đây chúng ta đã thêm một mệnh đề `else` để bất kể giá trị của `data` là gì, chúng ta vẫn luôn nhận được một kết quả xuất ra. Hãy nhớ rằng theo cách nó được viết, có một data race và kết quả đầu ra của chương trình sẽ hoàn toàn không xác định (nondeterministic).

Trên thực tế, có một tên gọi cho phần chương trình của bạn cần quyền truy cập độc quyền (exclusive access) vào một tài nguyên dùng chung (shared resource). Phần này được gọi là critical section (vùng tới hạn). Trong ví dụ này, chúng ta có ba critical section:

- goroutine của chúng ta, vốn đang tăng giá trị của biến `data`.
- Câu lệnh `if` của chúng ta, vốn kiểm tra xem giá trị của `data` có bằng 0 hay không.
- Câu lệnh `fmt.Printf` của chúng ta, vốn lấy giá trị của `data` để xuất ra.

Có nhiều cách khác nhau để bảo vệ các critical section trong chương trình của bạn, và Go có một số ý tưởng tốt hơn về cách xử lý điều này, nhưng một cách để giải quyết vấn đề này là đồng bộ (synchronize) việc truy cập vào bộ nhớ giữa các critical section của bạn. Hãy xem điều đó trông như thế nào.

Đoạn code sau đây không phải là Go đúng phong cách (idiomatic Go) — và tôi không khuyên bạn thử giải quyết các vấn đề data race của mình theo cách này — nhưng nó minh họa rất đơn giản về memory access synchronization (đồng bộ truy cập bộ nhớ). Nếu bất kỳ kiểu (type), hàm, hay phương thức nào trong ví dụ này còn xa lạ với bạn, điều đó không sao cả. Hãy tập trung vào khái niệm đồng bộ việc truy cập vào bộ nhớ bằng cách theo dõi các dấu callout (chú thích từng dòng).

```go
var memoryAccess sync.Mutex // 1
var value int
go func() {
	memoryAccess.Lock() // 2
	value++
	memoryAccess.Unlock() // 3
}()
memoryAccess.Lock() // 4
if value == 0 {
	fmt.Printf("the value is %v.\n", value)
} else {
	fmt.Printf("the value is %v.\n", value)
}
memoryAccess.Unlock() // 5
```

1. Ở đây chúng ta thêm một biến cho phép code của chúng ta đồng bộ việc truy cập vào bộ nhớ của biến `data`. Chúng ta sẽ tìm hiểu chi tiết về kiểu `sync.Mutex` trong mục "The sync Package" ở trang 47.
2. Ở đây chúng ta khai báo rằng cho đến khi chúng ta khai báo ngược lại, goroutine của chúng ta nên có quyền truy cập độc quyền vào vùng bộ nhớ này.
3. Ở đây chúng ta khai báo rằng goroutine đã hoàn tất việc sử dụng vùng bộ nhớ này.
4. Ở đây chúng ta một lần nữa khai báo rằng các câu lệnh điều kiện tiếp theo nên có quyền truy cập độc quyền vào bộ nhớ của biến `data`.
5. Ở đây chúng ta khai báo rằng chúng ta một lần nữa đã hoàn tất việc sử dụng vùng bộ nhớ này.

Trong ví dụ này, chúng ta đã tạo ra một quy ước (convention) để các lập trình viên tuân theo. Bất cứ khi nào lập trình viên muốn truy cập vào bộ nhớ của biến `data`, họ phải gọi `Lock` trước, và khi xong việc họ phải gọi `Unlock`. Khi đó, code nằm giữa hai câu lệnh này có thể giả định rằng nó có quyền truy cập độc quyền vào `data`; chúng ta đã đồng bộ thành công việc truy cập vào bộ nhớ. Cũng cần lưu ý rằng nếu các lập trình viên không tuân theo quy ước này, chúng ta không có bất kỳ sự đảm bảo nào về quyền truy cập độc quyền! Chúng ta sẽ quay lại với ý tưởng này trong mục "Confinement" ở trang 85.

Có lẽ bạn đã nhận thấy rằng mặc dù chúng ta đã giải quyết được data race của mình, nhưng thực ra chúng ta vẫn chưa giải quyết được race condition (điều kiện tranh chấp)! Thứ tự các thao tác trong chương trình này vẫn còn không xác định (nondeterministic); chúng ta chỉ mới thu hẹp phạm vi của tính không xác định lại một chút mà thôi. Trong ví dụ này, hoặc là goroutine sẽ thực thi trước, hoặc là cả khối `if` lẫn khối `else` của chúng ta sẽ thực thi trước. Chúng ta vẫn không biết cái nào sẽ xảy ra trước trong bất kỳ lần thực thi nào của chương trình này. Sau này, chúng ta sẽ khám phá các công cụ để giải quyết loại vấn đề này một cách đúng đắn.

> _**Giải thích:** Hãy hình dung Lock/Unlock như chiếc chìa khóa của một phòng họp. Ai cầm chìa khóa thì mới được vào phòng (truy cập bộ nhớ), người khác phải đứng chờ ngoài cửa. Nhưng "ai vào phòng trước" thì chìa khóa không quyết định được — đó là lý do data race được giải quyết nhưng race condition vẫn còn._

Nhìn bề ngoài, điều này có vẻ khá đơn giản: nếu bạn thấy mình có các critical section, hãy thêm các điểm để đồng bộ việc truy cập vào bộ nhớ! Dễ mà, đúng không? Ờ thì… đại loại vậy.

Đúng là bạn có thể giải quyết một số vấn đề bằng cách đồng bộ việc truy cập vào bộ nhớ, nhưng như chúng ta vừa thấy, nó không tự động giải quyết được các data race hay tính đúng đắn về mặt logic (logical correctness). Hơn nữa, nó còn có thể tạo ra các vấn đề về bảo trì (maintenance) và hiệu năng (performance).

Lưu ý rằng trước đó chúng ta đã đề cập việc mình đã tạo ra một quy ước để khai báo rằng chúng ta cần quyền truy cập độc quyền vào một vùng bộ nhớ nào đó. Các quy ước thì tuyệt vời, nhưng chúng cũng rất dễ bị phớt lờ — đặc biệt là trong ngành kỹ thuật phần mềm, nơi mà các yêu cầu của hoạt động kinh doanh đôi khi lấn át sự thận trọng. Bằng cách đồng bộ việc truy cập vào bộ nhớ theo cách này, bạn đang trông cậy vào việc tất cả các lập trình viên khác sẽ tuân theo cùng một quy ước đó, cả ở hiện tại lẫn trong tương lai. Đó là một đòi hỏi khá lớn. May mắn thay, ở phần sau của cuốn sách này, chúng ta cũng sẽ xem xét một số cách để có thể giúp các đồng nghiệp của mình thành công hơn.

Việc đồng bộ truy cập vào bộ nhớ theo cách này cũng có những hệ quả về hiệu năng (performance ramifications). Chúng ta sẽ để dành các chi tiết cho phần sau, khi xem xét gói `sync` (package sync) trong mục "The sync Package" ở trang 47, nhưng các lời gọi `Lock` mà bạn thấy có thể khiến chương trình của chúng ta chạy chậm đi. Mỗi lần chúng ta thực hiện một trong các thao tác này, chương trình của chúng ta sẽ tạm dừng trong một khoảng thời gian. Điều này làm nảy sinh hai câu hỏi:

- Có phải các critical section của tôi đang bị ra vào lặp đi lặp lại nhiều lần không?
- Các critical section của tôi nên có kích thước (size) bao nhiêu?

Việc trả lời hai câu hỏi này trong bối cảnh chương trình của bạn là một nghệ thuật, và điều đó làm tăng thêm độ khó của việc đồng bộ truy cập vào bộ nhớ.

Việc đồng bộ truy cập vào bộ nhớ cũng có chung một số vấn đề với các kỹ thuật khác dùng để mô hình hóa các bài toán đồng thời (concurrent problems), và chúng ta sẽ thảo luận về những vấn đề đó trong mục tiếp theo.


### Deadlocks, Livelocks, và Starvation

Tất cả các phần trước đều bàn về tính đúng đắn của chương trình (program correctness), theo nghĩa là nếu các vấn đề này được quản lý đúng cách, chương trình của bạn sẽ không bao giờ cho ra một câu trả lời sai. Đáng tiếc là, ngay cả khi bạn đã xử lý thành công các lớp vấn đề đó, vẫn còn một lớp vấn đề khác phải đối phó: deadlock (bế tắc), livelock, và starvation (đói tài nguyên). Những vấn đề này đều liên quan đến việc đảm bảo rằng chương trình của bạn luôn luôn có một việc gì đó hữu ích để làm tại mọi thời điểm. Nếu không được xử lý đúng cách, chương trình của bạn có thể rơi vào một trạng thái mà ở đó nó sẽ ngừng hoạt động hoàn toàn.

#### Deadlock (Bế tắc)

Một chương trình bị deadlock là chương trình mà trong đó tất cả các concurrent process (tiến trình đồng thời) đều đang chờ đợi lẫn nhau. Ở trạng thái này, chương trình sẽ không bao giờ phục hồi nếu không có sự can thiệp từ bên ngoài. Nếu nghe có vẻ ảm đạm, thì đúng là như vậy đấy! Go runtime cố gắng làm phần việc của mình và sẽ phát hiện một số deadlock (tất cả các goroutine đều phải bị chặn (blocked), hay "ngủ" (asleep)¹), nhưng điều này không giúp được nhiều cho bạn trong việc ngăn ngừa deadlock.

Để giúp củng cố hiểu biết deadlock là gì, trước tiên hãy cùng xem một ví dụ. Một lần nữa, bạn cứ yên tâm bỏ qua bất kỳ kiểu (type), hàm (function), phương thức (method), hay package nào mà bạn không biết, và chỉ cần theo dõi các callout (chú thích từng dòng) của đoạn code.

> _**Giải thích:** Hãy hình dung deadlock như hai người cùng đi qua một cánh cửa hẹp, mỗi người đều khăng khăng nhường nhau đi trước và không ai chịu bước qua. Cả hai cùng đứng chờ mãi mãi, và không ai có thể tiếp tục đi được — trừ khi có người thứ ba đến can thiệp._

```go
type value struct {
    mu    sync.Mutex
    value int
}

var wg sync.WaitGroup
printSum := func(v1, v2 *value) {
    defer wg.Done()
    v1.mu.Lock()           // 1
    defer v1.mu.Unlock()   // 2
    time.Sleep(2 * time.Second) // 3
    v2.mu.Lock()
    defer v2.mu.Unlock()
    fmt.Printf("sum=%v\n", v1.value+v2.value)
}

var a, b value
wg.Add(2)
go printSum(&a, &b)
go printSum(&b, &a)
wg.Wait()
```

- **1** Ở đây chúng ta cố gắng đi vào critical section (vùng tới hạn) cho value được truyền vào.
- **2** Ở đây chúng ta dùng câu lệnh `defer` để rời khỏi critical section trước khi `printSum` trả về.
- **3** Ở đây chúng ta ngủ (sleep) trong một khoảng thời gian để mô phỏng công việc (và để kích hoạt một deadlock).

Nếu bạn thử chạy đoạn code này, có lẽ bạn sẽ thấy:

```
fatal error: all goroutines are asleep - deadlock!
```

Tại sao? Nếu bạn nhìn kỹ, bạn sẽ thấy một vấn đề về timing (thời điểm) trong đoạn code này. Sau đây là một biểu diễn bằng đồ họa cho những gì đang diễn ra. Các hộp (box) đại diện cho các hàm, các đường nằm ngang là các lời gọi (call) đến những hàm này, và các thanh dọc là vòng đời (lifetime) của hàm nằm ở đầu hình vẽ (Hình 1-1).

*Hình 1-1. Minh họa một vấn đề timing làm phát sinh deadlock*

Về bản chất, chúng ta đã tạo ra hai bánh răng (gear) không thể quay cùng nhau: lời gọi `printSum` đầu tiên của chúng ta khóa `a` rồi sau đó cố gắng khóa `b`, nhưng trong khi đó, lời gọi `printSum` thứ hai của chúng ta đã khóa `b` và đang cố gắng khóa `a`. Cả hai goroutine chờ đợi lẫn nhau vô tận.

> _**Irony (Trớ trêu thay)**_
>
> _Để giữ cho ví dụ này được đơn giản, tôi dùng một `time.Sleep` để kích hoạt deadlock. Tuy nhiên, điều này lại đưa vào một race condition! Bạn có tìm ra nó không?_
>
> _Một deadlock "hoàn hảo" về mặt logic sẽ đòi hỏi sự synchronization (đồng bộ hóa) đúng đắn.²_

Có vẻ khá rõ ràng lý do tại sao deadlock này xảy ra khi chúng ta bày nó ra bằng đồ họa như vậy, nhưng chúng ta sẽ được lợi từ một định nghĩa chặt chẽ hơn. Hóa ra có một vài điều kiện phải hiện diện thì deadlock mới phát sinh, và vào năm 1971, Edgar Coffman đã liệt kê những điều kiện này trong một bài báo. Các điều kiện đó hiện được biết đến với tên gọi Coffman Conditions (các điều kiện Coffman) và là nền tảng cho các kỹ thuật giúp phát hiện, ngăn ngừa, và sửa chữa deadlock.

Các Coffman Conditions như sau:

*Mutual Exclusion (Loại trừ tương hỗ)*
Một concurrent process nắm giữ quyền độc quyền (exclusive rights) đối với một tài nguyên (resource) tại bất kỳ thời điểm nào.

*Wait For Condition (Điều kiện chờ đợi)*
Một concurrent process phải đồng thời vừa nắm giữ một tài nguyên vừa đang chờ đợi một tài nguyên bổ sung khác.

*No Preemption (Không trưng dụng)*
Một tài nguyên đang được một concurrent process nắm giữ chỉ có thể được giải phóng bởi chính process đó, vì vậy nó thỏa mãn điều kiện này.

*Circular Wait (Chờ đợi vòng tròn)*
Một concurrent process (P1) phải đang chờ đợi trên một chuỗi các concurrent process khác (P2), mà những process này đến lượt chúng lại đang chờ đợi nó (P1), vì vậy nó cũng thỏa mãn điều kiện cuối cùng này.

Hãy cùng xem xét chương trình được dựng ra một cách giả định của chúng ta và xác định xem nó có đáp ứng cả bốn điều kiện hay không:

1. Hàm `printSum` quả thực đòi hỏi quyền độc quyền đối với cả `a` và `b`, vì vậy nó thỏa mãn điều kiện này.
2. Bởi vì `printSum` nắm giữ hoặc `a` hoặc `b` và đang chờ đợi cái còn lại, nên nó thỏa mãn điều kiện này.
3. Chúng ta đã không cung cấp bất kỳ cách nào để các goroutine của chúng ta bị trưng dụng (preempted).
4. Lời gọi `printSum` đầu tiên của chúng ta đang chờ đợi lời gọi `printSum` thứ hai, và ngược lại.

Đúng vậy, chúng ta chắc chắn đang gặp một deadlock.

Các quy luật này cũng cho phép chúng ta ngăn ngừa deadlock. Nếu chúng ta đảm bảo rằng ít nhất một trong các điều kiện này không đúng, chúng ta có thể ngăn deadlock xảy ra. Đáng tiếc là, trong thực tế những điều kiện này có thể khó suy luận, và do đó khó ngăn ngừa. Trên mạng nhan nhản những câu hỏi từ các lập trình viên như bạn và tôi, băn khoăn không hiểu tại sao một đoạn code lại bị deadlock. Thông thường, một khi có ai đó chỉ ra thì nó khá hiển nhiên, nhưng thường thì nó đòi hỏi một cặp mắt khác. Chúng ta sẽ bàn về lý do tại sao như vậy trong phần "Determining Concurrency Safety" (Xác định tính an toàn của concurrency) ở trang 18.

---

¹ Có một proposal (đề xuất) đã được chấp nhận nhằm cho phép runtime phát hiện các deadlock cục bộ (partial deadlock), nhưng nó vẫn chưa được hiện thực. Để biết thêm thông tin, xem https://github.com/golang/go/issues/13759.

² Chúng ta thực ra không có gì đảm bảo về thứ tự mà các goroutine sẽ chạy, hoặc chúng sẽ mất bao lâu để khởi động. Có khả năng xảy ra, mặc dù khó xảy ra, rằng một goroutine có thể giành lấy và giải phóng cả hai khóa (lock) trước khi goroutine kia bắt đầu, qua đó tránh được deadlock!


#### Livelock (Khóa sống)

Livelock là những chương trình đang tích cực thực hiện các thao tác concurrent (đồng thời), nhưng những thao tác này không làm gì để đưa trạng thái của chương trình tiến về phía trước.

Bạn đã bao giờ ở trong một hành lang và đi về phía một người khác chưa? Cô ấy né sang một bên để nhường đường cho bạn, nhưng bạn cũng vừa làm đúng điều đó. Thế là bạn né sang bên kia, nhưng cô ấy cũng vừa làm như vậy. Hãy tưởng tượng chuyện này cứ tiếp diễn mãi mãi, và bạn sẽ hiểu được livelock.

> _**Giải thích:** Livelock giống như hai người đi ngược chiều trong hành lang hẹp, cả hai liên tục né cùng một hướng để tránh nhau. Cả hai đều đang "hành động" (di chuyển), nhưng không ai thực sự đi qua được — khác với deadlock (cả hai đứng im chờ nhau), ở livelock cả hai vẫn bận rộn nhưng vô ích._

Bây giờ hãy thực sự viết một ít code để giúp minh họa tình huống này. Trước tiên, chúng ta sẽ thiết lập một vài hàm hỗ trợ (helper function) để đơn giản hóa ví dụ. Để có một ví dụ chạy được, đoạn code ở đây sử dụng một số chủ đề mà chúng ta chưa đề cập tới. Tôi không khuyên bạn cố gắng hiểu nó một cách chi tiết cho đến khi bạn nắm vững package `sync`. Thay vào đó, tôi khuyên bạn nên theo dõi các chú thích code (code callout) để hiểu những điểm chính, rồi sau đó chuyển sự chú ý của bạn sang khối code thứ hai, vốn chứa phần cốt lõi của ví dụ.

```go
cadence := sync.NewCond(&sync.Mutex{})
go func() {
    for range time.Tick(1 * time.Millisecond) {
        cadence.Broadcast()
    }
}()
takeStep := func() {
    cadence.L.Lock()
    cadence.Wait()
    cadence.L.Unlock()
}

tryDir := func(dirName string, dir *int32, out *bytes.Buffer) bool { // 1
    fmt.Fprintf(out, " %v", dirName)
    atomic.AddInt32(dir, 1) // 2
    takeStep() // 3
    if atomic.LoadInt32(dir) == 1 {
        fmt.Fprint(out, ". Success!")
        return true
    }
    takeStep()
    atomic.AddInt32(dir, -1) // 4
    return false
}

var left, right int32
tryLeft := func(out *bytes.Buffer) bool { return tryDir("left", &left, out) }
tryRight := func(out *bytes.Buffer) bool { return tryDir("right", &right, out) }
```

Ở đây:

1. `tryDir` cho phép một người thử di chuyển theo một hướng và trả về việc họ có thành công hay không. Mỗi hướng được biểu diễn bằng một bộ đếm số người đang cố di chuyển theo hướng đó, `dir`.

2. Trước tiên, chúng ta tuyên bố ý định di chuyển theo một hướng bằng cách tăng giá trị của hướng đó lên một. Chúng ta sẽ thảo luận chi tiết về package `atomic` trong Chương 3. Còn bây giờ, tất cả những gì bạn cần biết là các thao tác của package này có tính atomic (nguyên tử, không thể bị chia cắt).

3. Để ví dụ này minh họa được một livelock, mỗi người phải di chuyển với cùng một tốc độ, hay nhịp độ (cadence). `takeStep` mô phỏng một nhịp độ không đổi giữa tất cả các bên.

4. Ở đây người đó nhận ra rằng họ không thể đi theo hướng này và bỏ cuộc. Chúng ta biểu thị điều này bằng cách giảm giá trị của hướng đó đi một.

```go
walk := func(walking *sync.WaitGroup, name string) {
    var out bytes.Buffer
    defer func() { fmt.Println(out.String()) }()
    defer walking.Done()
    fmt.Fprintf(&out, "%v is trying to scoot:", name)
    for i := 0; i < 5; i++ { // 1
        if tryLeft(&out) || tryRight(&out) { // 2
            return
        }
    }
    fmt.Fprintf(&out, "\n%v tosses her hands up in exasperation!", name)
}

var peopleInHallway sync.WaitGroup // 3
peopleInHallway.Add(2)
go walk(&peopleInHallway, "Alice")
go walk(&peopleInHallway, "Barbara")
peopleInHallway.Wait()
```

Ở đây:

1. Tôi đã đặt một giới hạn nhân tạo về số lần thử để chương trình này có thể kết thúc. Trong một chương trình có livelock, có thể sẽ không có giới hạn nào như vậy, và đó chính là lý do tại sao nó là một vấn đề!

2. Trước tiên, người đó sẽ thử bước sang trái, và nếu thất bại, họ sẽ thử bước sang phải.

3. Biến này cung cấp một cách để chương trình chờ cho đến khi cả hai người hoặc đã có thể đi qua nhau, hoặc đã bỏ cuộc.

Đoạn này tạo ra kết quả đầu ra (output) như sau:

```
Alice is trying to scoot: left right left right left right left right left right
Alice tosses her hands up in exasperation!
Barbara is trying to scoot: left right left right left right left right left right
Barbara tosses her hands up in exasperation!
```

Bạn có thể thấy rằng Alice và Barbara cứ liên tục cản đường nhau trước khi cuối cùng bỏ cuộc.

Ví dụ này minh họa một lý do rất phổ biến khiến livelock bị viết ra: hai hay nhiều tiến trình concurrent (đồng thời) cố gắng ngăn chặn một deadlock mà không có sự phối hợp với nhau. Nếu những người trong hành lang đã thỏa thuận với nhau rằng chỉ một người sẽ di chuyển, thì sẽ không có livelock: một người sẽ đứng yên, người kia sẽ né sang phía bên kia, và họ sẽ tiếp tục bước đi.

Theo ý kiến của tôi, livelock khó phát hiện hơn deadlock đơn giản vì nó có thể trông như thể chương trình đang làm việc. Nếu một chương trình bị livelock đang chạy trên máy của bạn và bạn nhìn vào mức sử dụng CPU (CPU utilization) để xác định xem nó có đang làm gì hay không, bạn có thể nghĩ rằng nó đang làm việc. Tùy thuộc vào livelock, nó thậm chí có thể phát ra những tín hiệu khác khiến bạn nghĩ rằng nó đang làm việc. Ấy thế mà suốt thời gian đó, chương trình của bạn lại đang chơi một ván "lê bước trong hành lang" bất tận.

Livelock là một tập con của một tập hợp lớn hơn các vấn đề được gọi là starvation (sự bỏ đói). Chúng ta sẽ xem xét điều đó tiếp theo.


#### Starvation (Đói tài nguyên)

Starvation là bất kỳ tình huống nào mà một concurrent process (tiến trình đồng thời) không thể có được tất cả các resource (tài nguyên) mà nó cần để thực hiện công việc.

Khi chúng ta thảo luận về livelock, resource mà mỗi goroutine bị bỏ đói chính là một shared lock (khóa dùng chung). Livelock đáng được bàn riêng, tách khỏi starvation, bởi vì trong một livelock, tất cả các concurrent process đều bị bỏ đói như nhau, và không có công việc nào được hoàn thành. Một cách rộng hơn, starvation thường ngụ ý rằng có một hoặc nhiều greedy concurrent process (tiến trình đồng thời tham lam) đang ngăn cản một cách không công bằng một hoặc nhiều concurrent process khác hoàn thành công việc một cách hiệu quả nhất có thể, hoặc thậm chí là ngăn cản chúng hoàn thành công việc hoàn toàn.

> _**Giải thích:** Hãy tưởng tượng một bàn ăn chung. Một người tham lam vơ hết thức ăn vào đĩa mình và giữ lấy, khiến những người khác chẳng có gì để ăn — dù họ vẫn ngồi đó và sẵn sàng ăn. Người tham lam vẫn "làm việc" (ăn) bình thường, nhưng những người còn lại bị "đói" tài nguyên. Đây là điểm khác với livelock, nơi tất cả mọi người cùng nhường nhau mãi và chẳng ai ăn được gì cả._

Dưới đây là một ví dụ về một chương trình có một greedy goroutine (goroutine tham lam) và một polite goroutine (goroutine lịch sự):

```go
var wg sync.WaitGroup
var sharedLock sync.Mutex
const runtime = 1 * time.Second

greedyWorker := func() {
    defer wg.Done()

    var count int
    for begin := time.Now(); time.Since(begin) <= runtime; {
        sharedLock.Lock()
        time.Sleep(3 * time.Nanosecond)
        sharedLock.Unlock()
        count++
    }

    fmt.Printf("Greedy worker was able to execute %v work loops\n", count)
}

politeWorker := func() {
    defer wg.Done()

    var count int
    for begin := time.Now(); time.Since(begin) <= runtime; {
        sharedLock.Lock()
        time.Sleep(1 * time.Nanosecond)
        sharedLock.Unlock()

        sharedLock.Lock()
        time.Sleep(1 * time.Nanosecond)
        sharedLock.Unlock()

        sharedLock.Lock()
        time.Sleep(1 * time.Nanosecond)
        sharedLock.Unlock()

        count++
    }

    fmt.Printf("Polite worker was able to execute %v work loops.\n", count)
}

wg.Add(2)
go greedyWorker()
go politeWorker()

wg.Wait()
```

Đoạn này tạo ra kết quả:

```
Polite worker was able to execute 289777 work loops.
Greedy worker was able to execute 471287 work loops
```

Greedy worker (worker tham lam) tham lam giữ chặt shared lock trong suốt toàn bộ vòng lặp công việc của nó, trong khi polite worker (worker lịch sự) chỉ cố gắng lock khi nó cần. Cả hai worker đều thực hiện cùng một lượng công việc mô phỏng (ngủ trong ba nanosecond), nhưng như bạn có thể thấy, trong cùng một khoảng thời gian, greedy worker đã hoàn thành được gần gấp đôi lượng công việc!

Nếu chúng ta giả định rằng cả hai worker đều có critical section (vùng tới hạn) cùng kích thước, thì thay vì kết luận rằng thuật toán của greedy worker hiệu quả hơn (hoặc rằng các lệnh gọi Lock và Unlock là chậm — chúng không hề chậm), chúng ta thay vào đó kết luận rằng greedy worker đã mở rộng một cách không cần thiết phạm vi giữ shared lock của nó vượt ra ngoài critical section của mình, và đang ngăn cản (thông qua starvation) goroutine của polite worker thực hiện công việc một cách hiệu quả.

Hãy lưu ý kỹ thuật của chúng ta ở đây để nhận diện starvation: một metric (chỉ số đo lường). Starvation là một lý lẽ thuyết phục cho việc ghi lại và lấy mẫu các metric. Một trong những cách bạn có thể phát hiện và giải quyết starvation là ghi log lại mỗi khi công việc được hoàn thành, rồi xác định xem tốc độ làm việc của bạn có cao như bạn kỳ vọng hay không.

> **Finding a Balance (Tìm điểm cân bằng)**
>
> Đáng để nhắc đến rằng ví dụ code phía trên cũng có thể dùng làm một ví dụ về những hệ quả về hiệu năng của memory access synchronization (đồng bộ hóa truy cập bộ nhớ). Bởi vì việc đồng bộ hóa truy cập tới bộ nhớ là tốn kém, nên có thể sẽ có lợi nếu chúng ta nới rộng phạm vi lock của mình ra ngoài các critical section. Mặt khác, khi làm như vậy — như chúng ta đã thấy — chúng ta lại đối mặt với rủi ro bỏ đói (starve) các concurrent process khác.
>
> Nếu bạn sử dụng memory access synchronization, bạn sẽ phải tìm một điểm cân bằng giữa việc ưu tiên coarse-grained synchronization (đồng bộ hóa thô, phạm vi rộng) để có hiệu năng, và fine-grained synchronization (đồng bộ hóa tinh, phạm vi hẹp) để có sự công bằng. Khi đến lúc cần tinh chỉnh hiệu năng (performance tune) cho ứng dụng của bạn, để bắt đầu, tôi rất khuyến nghị bạn giới hạn memory access synchronization chỉ trong phạm vi các critical section mà thôi; nếu việc đồng bộ hóa trở thành một vấn đề về hiệu năng, bạn luôn có thể nới rộng phạm vi ra. Đi theo chiều ngược lại sẽ khó hơn nhiều.

Như vậy, starvation có thể khiến chương trình của bạn hoạt động một cách kém hiệu quả hoặc không chính xác. Ví dụ phía trên minh họa cho một sự kém hiệu quả, nhưng nếu bạn có một concurrent process tham lam đến mức hoàn toàn ngăn cản một concurrent process khác hoàn thành công việc, thì bạn đang gặp phải một vấn đề lớn hơn trong tay.

Chúng ta cũng nên cân nhắc trường hợp khi starvation đến từ bên ngoài tiến trình Go (Go process). Hãy nhớ rằng starvation cũng có thể áp dụng cho CPU, bộ nhớ, file handle (bộ điều khiển/định danh tệp), database connection (kết nối cơ sở dữ liệu): bất kỳ resource nào phải được dùng chung đều là một ứng viên cho starvation.


### Determining Concurrency Safety (Xác định tính an toàn concurrency)

Cuối cùng, chúng ta đến với khía cạnh khó khăn nhất của việc phát triển code concurrent (đồng thời), thứ nằm bên dưới tất cả các vấn đề khác: con người. Đằng sau mỗi dòng code là ít nhất một con người.

Như chúng ta đã khám phá, code concurrent khó vì vô số lý do. Nếu bạn là một developer (lập trình viên) và bạn đang cố vật lộn với tất cả các vấn đề này khi bạn giới thiệu chức năng mới, hoặc sửa bug trong chương trình của mình, thì việc xác định điều đúng đắn cần làm có thể thực sự khó khăn.

Nếu bạn bắt đầu với một trang giấy trắng và cần xây dựng một cách hợp lý để mô hình hóa không gian vấn đề (problem space) của mình, mà concurrency lại có liên quan, thì việc tìm ra mức độ trừu tượng (abstraction) phù hợp có thể khó khăn. Bạn phơi bày concurrency cho phía gọi (callers) như thế nào? Bạn dùng những kỹ thuật nào để tạo ra một giải pháp vừa dễ sử dụng vừa dễ chỉnh sửa? Mức độ concurrency phù hợp cho vấn đề này là gì? Mặc dù có những cách để suy nghĩ về các vấn đề này một cách có cấu trúc, nó vẫn là một nghệ thuật.

Với tư cách là một developer giao tiếp với code đã có sẵn, không phải lúc nào cũng rõ ràng việc code nào đang tận dụng concurrency, và làm thế nào để sử dụng code đó một cách an toàn. Hãy lấy chữ ký hàm (function signature) này làm ví dụ:

```go
// CalculatePi calculates digits of Pi between the begin and end
// place.
func CalculatePi(begin, end int64, pi *Pi)
```

Tính toán pi với độ chính xác lớn là một việc được thực hiện tốt nhất theo cách concurrent, nhưng ví dụ này làm nảy sinh rất nhiều câu hỏi:

- Tôi làm điều đó với hàm này như thế nào?
- Tôi có trách nhiệm khởi tạo nhiều lời gọi concurrent của hàm này hay không?
- Có vẻ như tất cả các instance (thể hiện) của hàm sẽ thao tác trực tiếp lên instance của `Pi` mà tôi truyền địa chỉ vào; tôi có trách nhiệm phải synchronize (đồng bộ hóa) việc truy cập vào vùng nhớ đó hay không, hay là kiểu `Pi` tự xử lý việc này giúp tôi?

Chỉ một hàm thôi đã làm nảy sinh tất cả những câu hỏi này. Hãy tưởng tượng một chương trình có quy mô vừa phải bất kỳ, và bạn có thể bắt đầu hiểu được những sự phức tạp mà concurrency có thể đặt ra.

Comment (chú thích) có thể làm nên điều kỳ diệu ở đây. Sẽ thế nào nếu hàm `CalculatePi` thay vào đó được viết như thế này:

```go
// CalculatePi calculates digits of Pi between the begin and end
// place.
//
// Internally, CalculatePi will create FLOOR((end-begin)/2) concurrent
// processes which recursively call CalculatePi. Synchronization of
// writes to pi are handled internally by the Pi struct.
func CalculatePi(begin, end int64, pi *Pi)
```

Bây giờ chúng ta hiểu rằng chúng ta có thể gọi hàm này một cách đơn giản và không phải lo lắng về concurrency hay synchronization. Quan trọng là, comment này bao quát những khía cạnh sau:

- Ai chịu trách nhiệm về concurrency?
- Không gian vấn đề (problem space) được ánh xạ lên các concurrency primitive (nguyên thủy concurrency) như thế nào?
- Ai chịu trách nhiệm về synchronization?

Khi phơi bày các hàm, phương thức, và biến trong các không gian vấn đề có liên quan đến concurrency, hãy làm ơn cho đồng nghiệp của bạn và cho chính bạn trong tương lai: hãy thiên về phía viết comment dài dòng, và cố gắng bao quát ba khía cạnh này.

Cũng hãy cân nhắc rằng có lẽ sự mơ hồ trong hàm này gợi ý rằng chúng ta đã mô hình hóa nó sai. Có lẽ thay vào đó chúng ta nên áp dụng một cách tiếp cận hàm (functional approach) và đảm bảo hàm của chúng ta không có tác dụng phụ (side effects):

```go
func CalculatePi(begin, end int64) []uint
```

Chỉ riêng chữ ký của hàm này thôi đã loại bỏ mọi câu hỏi về synchronization, nhưng vẫn còn để lại câu hỏi liệu concurrency có được sử dụng hay không. Chúng ta có thể chỉnh sửa chữ ký một lần nữa để phát ra thêm một tín hiệu nữa về việc điều gì đang diễn ra:

```go
func CalculatePi(begin, end int64) <-chan uint
```

Ở đây chúng ta thấy lần sử dụng đầu tiên của thứ được gọi là channel (kênh). Vì những lý do mà chúng ta sẽ khám phá sau ở phần "Channels" tại trang 64, điều này gợi ý rằng `CalculatePi` sẽ có ít nhất một goroutine và rằng chúng ta không nên bận tâm đến việc tự tạo goroutine của riêng mình.

Những sự chỉnh sửa này khi đó có những hệ quả về hiệu năng (performance) cần phải được tính đến, và chúng ta lại quay về với vấn đề cân bằng giữa sự rõ ràng (clarity) và hiệu năng. Sự rõ ràng quan trọng vì chúng ta muốn làm cho khả năng những người làm việc với code này trong tương lai sẽ làm điều đúng đắn cao nhất có thể, và hiệu năng quan trọng vì những lý do hiển nhiên. Hai điều này không loại trừ lẫn nhau, nhưng chúng khó kết hợp với nhau. Bây giờ hãy cân nhắc những khó khăn này trong việc giao tiếp và thử mở rộng quy mô chúng lên các dự án cỡ một nhóm (team-sized projects).

Chà, đây quả là một vấn đề.

> _**Giải thích:** Hãy hình dung chữ ký hàm như tấm biển chỉ dẫn trên một con đường. Nếu tấm biển chỉ ghi "Đường" mà không nói rõ đường một chiều hay hai chiều, ai nhường ai, thì người lái xe (lập trình viên dùng hàm) phải tự đoán và dễ gây tai nạn (bug concurrency). Một comment rõ ràng, hoặc một chữ ký trả về channel, giống như tấm biển ghi đầy đủ "Đường một chiều, đã có người điều phối" — người dùng biết ngay phải đi thế nào mà không phải tự lo điều phối giao thông._

## Why Is Concurrency Hard? (Tại sao concurrency lại khó?)

Tin tốt là Go đã đạt được tiến bộ trong việc làm cho những loại vấn đề này dễ giải quyết hơn. Bản thân ngôn ngữ ưu tiên tính dễ đọc (readability) và sự đơn giản (simplicity). Cách mà nó khuyến khích bạn mô hình hóa code concurrent của mình khuyến khích tính đúng đắn (correctness), tính kết hợp được (composability), và tính mở rộng được (scalability). Thực ra, cách Go xử lý concurrency thực sự có thể giúp diễn đạt các miền vấn đề (problem domains) một cách rõ ràng hơn! Hãy cùng xem tại sao lại như vậy.


## Simplicity in the Face of Complexity (Sự đơn giản giữa sự phức tạp)

Cho đến giờ, tôi đã vẽ ra một bức tranh khá ảm đạm. Concurrency (lập trình đồng thời) chắc chắn là một lĩnh vực khó trong khoa học máy tính, nhưng tôi muốn để lại cho bạn chút hy vọng: những vấn đề này không phải là không thể giải quyết, và với các concurrency primitive (các nguyên thủy đồng thời) của Go, bạn có thể diễn đạt các thuật toán đồng thời của mình một cách an toàn hơn và rõ ràng hơn. Những khó khăn về runtime và giao tiếp mà chúng ta đã thảo luận chắc chắn không được Go giải quyết hoàn toàn, nhưng chúng đã được làm cho dễ dàng hơn đáng kể. Trong chương tiếp theo, chúng ta sẽ khám phá cội nguồn của việc tiến bộ này đã đạt được như thế nào. Ở đây, hãy dành chút thời gian khám phá ý tưởng rằng các concurrency primitive của Go thực sự có thể giúp việc mô hình hóa các miền vấn đề (problem domain) trở nên dễ dàng hơn và diễn đạt các thuật toán rõ ràng hơn.

Runtime của Go làm phần lớn công việc nặng nhọc và cung cấp nền tảng cho hầu hết những điểm hay ho về concurrency của Go. Chúng ta sẽ để dành phần thảo luận về cách tất cả những thứ này hoạt động cho Chương 6, nhưng ở đây chúng ta sẽ bàn về cách những thứ này khiến cuộc sống của bạn dễ dàng hơn.

Trước tiên, hãy thảo luận về garbage collector (bộ thu gom rác) đồng thời, độ trễ thấp của Go. Trong giới lập trình viên thường có tranh luận về việc liệu garbage collector có phải là một thứ tốt nên có trong một ngôn ngữ hay không. Những người phản đối cho rằng garbage collector cản trở công việc trong bất kỳ miền vấn đề nào đòi hỏi hiệu năng thời gian thực (real-time performance) hoặc một hồ sơ hiệu năng có tính tất định (deterministic performance profile) — rằng việc tạm dừng toàn bộ hoạt động trong một chương trình để dọn rác đơn giản là không thể chấp nhận được. Mặc dù điều này có phần đúng, nhưng công trình tuyệt vời đã được thực hiện trên garbage collector của Go đã giảm đi đáng kể số lượng người cần phải bận tâm đến những chi tiết vụn vặt về cách garbage collection của Go hoạt động. Kể từ Go 1.8, các khoảng tạm dừng (pause) của garbage collection nhìn chung nằm trong khoảng từ 10 đến 100 microsecond!

Điều này giúp ích gì cho bạn? Quản lý bộ nhớ (memory management) có thể là một miền vấn đề khó khăn nữa trong khoa học máy tính, và khi kết hợp với concurrency, việc viết mã đúng đắn có thể trở nên cực kỳ khó khăn. Nếu bạn thuộc về số đông lập trình viên không cần phải lo lắng về những khoảng tạm dừng nhỏ cỡ 10 microsecond, thì Go đã làm cho việc sử dụng concurrency trong chương trình của bạn dễ dàng hơn nhiều bằng cách không buộc bạn phải quản lý bộ nhớ, chứ đừng nói đến việc quản lý nó xuyên suốt các tiến trình đồng thời (concurrent process).

Runtime của Go cũng tự động xử lý việc multiplexing (ghép kênh) các thao tác đồng thời lên các thread (luồng) của hệ điều hành. Đó là một câu khó nuốt, và chúng ta sẽ thấy chính xác điều đó nghĩa là gì trong phần "Goroutines" ở trang 37. Để hiểu được điều này giúp ích cho bạn như thế nào, tất cả những gì bạn cần biết là nó cho phép bạn ánh xạ trực tiếp các vấn đề đồng thời vào các cấu trúc đồng thời (concurrent construct), thay vì phải đối phó với những chi tiết vụn vặt của việc khởi động và quản lý các thread, cũng như ánh xạ logic một cách đồng đều lên các thread sẵn có.

Ví dụ, giả sử bạn viết một web server, và bạn muốn mỗi kết nối được chấp nhận sẽ được xử lý đồng thời với mọi kết nối khác. Trong một số ngôn ngữ, trước khi web server của bạn bắt đầu chấp nhận các kết nối, bạn có lẽ sẽ phải tạo ra một tập hợp các thread, thường được gọi là thread pool (bể luồng), rồi sau đó ánh xạ các kết nối đến vào các thread. Tiếp theo, bên trong mỗi thread mà bạn đã tạo, bạn sẽ cần lặp qua tất cả các kết nối trên thread đó để đảm bảo rằng tất cả chúng đều nhận được một chút thời gian CPU. Thêm vào đó, bạn sẽ phải viết logic xử lý kết nối của mình sao cho có thể tạm dừng được (pausable) để nó chia sẻ một cách công bằng với các kết nối khác.

Chà! Ngược lại, trong Go bạn chỉ cần viết một hàm rồi đặt từ khóa `go` ở phía trước lời gọi hàm đó. Runtime sẽ tự động xử lý mọi thứ khác mà chúng ta đã thảo luận! Khi bạn đang trong quá trình thiết kế chương trình của mình, theo mô hình nào bạn nghĩ mình có nhiều khả năng sẽ với tay đến concurrency hơn? Mô hình nào bạn nghĩ có nhiều khả năng cho ra kết quả đúng đắn hơn?

> _**Giải thích:** Hãy hình dung như việc tiếp khách trong một nhà hàng. Ở cách làm cũ (thread pool), bạn phải tự thuê sẵn một nhóm cố định nhân viên phục vụ, rồi tự tay phân chia từng bàn cho từng người, và còn phải dặn mỗi nhân viên luân phiên ghé qua tất cả các bàn của mình để không bàn nào bị bỏ quên. Với Go, bạn chỉ cần nói "phục vụ bàn này đi" (đặt `go` trước lời gọi), còn việc thuê người, phân bàn và luân phiên ai phục vụ ai thì người quản lý (runtime) tự lo hết._

Các concurrency primitive của Go cũng giúp việc kết hợp (composing) những vấn đề lớn hơn trở nên dễ dàng hơn. Như chúng ta sẽ thấy trong phần "Channels" ở trang 64, channel primitive (nguyên thủy kênh) của Go cung cấp một cách thức có thể kết hợp được (composable) và an toàn với concurrency (concurrent-safe) để giao tiếp giữa các tiến trình đồng thời.

Tôi đã lướt qua hầu hết các chi tiết về cách những thứ này hoạt động, nhưng tôi muốn cho bạn một chút cảm nhận về việc Go mời gọi bạn sử dụng concurrency trong chương trình của mình như thế nào để giúp bạn giải quyết các vấn đề một cách rõ ràng và hiệu năng cao. Trong chương tiếp theo, chúng ta sẽ thảo luận về triết lý của concurrency và lý do tại sao Go đã làm đúng nhiều điều đến vậy. Nếu bạn nóng lòng muốn nhảy vào viết mã, có lẽ bạn sẽ muốn lật sang Chương 3.


