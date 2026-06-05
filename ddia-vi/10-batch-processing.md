# Chapter 10 — Batch Processing (Xử lý theo lô)

> Bản dịch tiếng Việt sách **"Designing Data-Intensive Applications"** (Martin Kleppmann, O'Reilly 2017). Dịch **đầy đủ, không lược bỏ** (đã qua bước verify đối chiếu); giữ nguyên thuật ngữ chuyên ngành tiếng Anh, kèm giải thích _in nghiêng_ ở những chỗ khó. Phần References được lược bỏ. Dùng cho mục đích học cá nhân.

# Phần III · Dữ liệu phái sinh (Derived Data)

Trong Phần I và Phần II của cuốn sách này, chúng ta đã lắp ráp từ những nền tảng cơ bản nhất tất cả những considerations (cân nhắc, yếu tố cần tính đến) chính yếu khi xây dựng một distributed database (cơ sở dữ liệu phân tán), từ cách bố trí dữ liệu trên đĩa cho đến giới hạn của distributed consistency (tính nhất quán phân tán) khi có sự cố (faults). Tuy nhiên, toàn bộ phần thảo luận đó giả định rằng trong ứng dụng chỉ có một cơ sở dữ liệu duy nhất.

Trên thực tế, các hệ thống dữ liệu (data systems) thường phức tạp hơn thế. Trong một ứng dụng lớn, bạn thường cần có khả năng truy cập và xử lý dữ liệu theo nhiều cách khác nhau, và không có một cơ sở dữ liệu đơn lẻ nào có thể đáp ứng đồng thời tất cả những nhu cầu khác nhau đó. Vì vậy, các ứng dụng thường sử dụng kết hợp nhiều datastore (kho dữ liệu), index (chỉ mục), cache (bộ nhớ đệm), hệ thống analytics (phân tích), v.v. khác nhau, và triển khai các cơ chế để di chuyển dữ liệu từ kho này sang kho khác.

Trong phần cuối cùng này của cuốn sách, chúng ta sẽ khảo sát những vấn đề xoay quanh việc tích hợp nhiều hệ thống dữ liệu khác nhau — có thể với những data model (mô hình dữ liệu) khác nhau và được tối ưu cho những access pattern (mẫu hình truy cập) khác nhau — vào trong một kiến trúc ứng dụng thống nhất, mạch lạc. Khía cạnh này của việc xây dựng hệ thống thường bị các nhà cung cấp (vendor) bỏ qua khi họ tuyên bố rằng sản phẩm của mình có thể đáp ứng mọi nhu cầu của bạn. Trên thực tế, tích hợp các hệ thống khác biệt nhau là một trong những việc quan trọng nhất cần phải làm trong một ứng dụng không hề tầm thường.

## Hệ thống bản ghi gốc và Dữ liệu phái sinh (Systems of Record and Derived Data)

Ở mức độ tổng quát, các hệ thống lưu trữ và xử lý dữ liệu có thể được chia thành hai nhóm lớn:

### Hệ thống bản ghi gốc (Systems of record)

Một system of record (hệ thống bản ghi gốc), còn được gọi là source of truth (nguồn chân lý), nắm giữ phiên bản có thẩm quyền (authoritative) của dữ liệu. Khi dữ liệu mới đi vào hệ thống, ví dụ như dữ liệu do người dùng nhập, nó được ghi vào đây đầu tiên. Mỗi sự kiện (fact) được biểu diễn đúng một lần (biểu diễn này thường được normalized — chuẩn hóa). Nếu có bất kỳ sự khác biệt nào giữa một hệ thống khác và system of record, thì giá trị trong system of record (theo định nghĩa) mới là giá trị đúng.

### Hệ thống dữ liệu phái sinh (Derived data systems)

Dữ liệu trong một hệ thống phái sinh (derived system) là kết quả của việc lấy một số dữ liệu đã có sẵn từ một hệ thống khác rồi biến đổi (transform) hoặc xử lý nó theo cách nào đó. Nếu bạn làm mất derived data (dữ liệu phái sinh), bạn có thể tái tạo lại nó từ nguồn gốc ban đầu. Một ví dụ kinh điển là cache: dữ liệu có thể được phục vụ từ cache nếu nó có ở đó, nhưng nếu cache không chứa thứ bạn cần, bạn có thể quay về lấy từ cơ sở dữ liệu nền tảng. Các giá trị denormalized (phi chuẩn hóa), index, và materialized view (khung nhìn được hiện thực hóa) cũng thuộc nhóm này. Trong các hệ thống gợi ý (recommendation systems), dữ liệu tóm tắt mang tính dự đoán (predictive summary data) thường được phái sinh từ các log sử dụng (usage logs).

Về mặt kỹ thuật, derived data là dư thừa (redundant), theo nghĩa nó nhân bản (duplicate) thông tin đã có sẵn. Tuy nhiên, nó thường là thiết yếu để đạt được hiệu năng tốt cho các truy vấn đọc (read queries). Nó thường được denormalized. Bạn có thể phái sinh ra nhiều tập dữ liệu khác nhau từ cùng một nguồn duy nhất, cho phép bạn nhìn dữ liệu từ nhiều "góc nhìn" (points of view) khác nhau.

> _**Giải thích:** Hãy hình dung system of record như cuốn sổ hộ khẩu gốc tại phường — nơi giữ thông tin chính thức, có thẩm quyền. Còn derived data giống như bản photocopy bạn dán lên tủ lạnh, hay tấm bảng tổng hợp "ai sống ở tầng mấy" mà bảo vệ tòa nhà tự lập ra cho tiện tra cứu. Bản photo và tấm bảng đó là dư thừa (vì thông tin gốc đã nằm trong sổ hộ khẩu), nhưng chúng giúp tra cứu nhanh hơn nhiều; nếu mất, bạn luôn có thể chép lại từ cuốn sổ gốc. Và nếu bản photo mâu thuẫn với sổ gốc, thì sổ gốc luôn đúng._

Không phải mọi hệ thống đều phân định rạch ròi giữa system of record và derived data trong kiến trúc của mình, nhưng đây là một sự phân biệt rất hữu ích, bởi nó làm rõ luồng dữ liệu (dataflow) chảy xuyên suốt hệ thống của bạn: nó làm cho rõ ràng phần nào của hệ thống có những input nào và những output nào, cũng như chúng phụ thuộc vào nhau ra sao.

Phần lớn các cơ sở dữ liệu, storage engine (động cơ lưu trữ), và ngôn ngữ truy vấn về bản chất không cố hữu là system of record hay là hệ thống phái sinh. Một cơ sở dữ liệu chỉ là một công cụ: bạn dùng nó như thế nào là tùy ở bạn. Sự phân biệt giữa system of record và derived data system không phụ thuộc vào công cụ, mà phụ thuộc vào cách bạn sử dụng nó trong ứng dụng của mình.

Bằng cách làm rõ dữ liệu nào được phái sinh từ dữ liệu nào khác, bạn có thể mang lại sự minh bạch cho một kiến trúc hệ thống vốn dĩ rất khó hiểu. Quan điểm này sẽ là một chủ đề xuyên suốt trong phần này của cuốn sách.

## Tổng quan các chương (Overview of Chapters)

Chúng ta sẽ bắt đầu ở Chương 10 bằng việc khảo sát các hệ thống luồng dữ liệu định hướng theo lô (batch-oriented dataflow systems) chẳng hạn như MapReduce, và thấy được chúng cung cấp cho chúng ta những công cụ cùng nguyên lý tốt như thế nào để xây dựng các hệ thống dữ liệu quy mô lớn. Ở Chương 11, chúng ta sẽ lấy những ý tưởng đó và áp dụng vào các luồng dữ liệu (data streams), thứ cho phép chúng ta làm những việc cùng loại nhưng với độ trễ thấp hơn. Chương 12 khép lại cuốn sách bằng việc khám phá những ý tưởng về cách chúng ta có thể sử dụng các công cụ này để xây dựng những ứng dụng đáng tin cậy (reliable), có khả năng mở rộng (scalable), và dễ bảo trì (maintainable) trong tương lai.

---

> _"Một hệ thống không thể thành công nếu nó bị ảnh hưởng quá mạnh bởi một cá nhân đơn lẻ. Một khi thiết kế ban đầu đã hoàn tất và tương đối vững chắc, bài kiểm tra thực sự mới bắt đầu, khi những con người với nhiều quan điểm khác nhau tiến hành các thí nghiệm của riêng họ."_
>
> _— Donald Knuth_

Trong hai phần đầu của cuốn sách này, chúng ta đã nói rất nhiều về các yêu cầu (requests) và truy vấn (queries), cùng với các phản hồi (responses) hay kết quả (results) tương ứng. Phong cách xử lý dữ liệu này được mặc định trong rất nhiều hệ thống dữ liệu hiện đại: bạn yêu cầu một thứ gì đó, hoặc bạn gửi đi một chỉ thị, và một lúc sau hệ thống (hy vọng là) đưa cho bạn một câu trả lời. Các cơ sở dữ liệu, cache, search index (chỉ mục tìm kiếm), web server, và nhiều hệ thống khác đều hoạt động theo cách này.

Trong các hệ thống trực tuyến (online systems) như vậy, dù đó là một trình duyệt web yêu cầu một trang hay một dịch vụ gọi tới một remote API (API ở xa), chúng ta nói chung đều giả định rằng yêu cầu được kích hoạt bởi một người dùng là con người, và rằng người dùng đó đang chờ phản hồi. Họ không nên phải chờ quá lâu, nên chúng ta dành rất nhiều sự chú ý cho response time (thời gian phản hồi) của những hệ thống này (xem "Describing Performance" ở trang 13).

Web, và một số lượng ngày càng tăng các API dựa trên HTTP/REST, đã làm cho phong cách tương tác theo kiểu request/response (yêu cầu/phản hồi) trở nên phổ biến đến mức ta dễ dàng coi nó là điều hiển nhiên. Nhưng chúng ta nên nhớ rằng đó không phải là cách duy nhất để xây dựng hệ thống, và rằng những cách tiếp cận khác cũng có những ưu điểm của riêng chúng. Hãy phân biệt ba loại hệ thống khác nhau:

### Dịch vụ (online systems — hệ thống trực tuyến)

Một dịch vụ (service) chờ đợi một yêu cầu hoặc chỉ thị từ phía một client (máy khách) đi đến. Khi nhận được một yêu cầu, dịch vụ cố gắng xử lý nó càng nhanh càng tốt và gửi trả về một phản hồi. Response time thường là thước đo hiệu năng chủ đạo của một dịch vụ, và tính sẵn sàng (availability) thường rất quan trọng (nếu client không thể tiếp cận được dịch vụ, người dùng sẽ có lẽ nhận được một thông báo lỗi).

### Hệ thống xử lý theo lô (batch processing systems — hệ thống ngoại tuyến/offline)

Một hệ thống batch processing (xử lý theo lô) lấy vào một lượng lớn dữ liệu đầu vào, chạy một công việc (job) để xử lý nó, và tạo ra một số dữ liệu đầu ra. Các job thường mất kha khá thời gian (từ vài phút đến vài ngày), nên thông thường sẽ không có người dùng nào ngồi chờ job kết thúc. Thay vào đó, các batch job thường được lên lịch (scheduled) để chạy định kỳ (chẳng hạn, mỗi ngày một lần). Thước đo hiệu năng chủ đạo của một batch job thường là throughput (thông lượng — khoảng thời gian cần để "nghiền" hết qua một tập dữ liệu đầu vào có kích thước nhất định). Chúng ta sẽ thảo luận về batch processing trong chương này.

### Hệ thống xử lý luồng (stream processing systems — hệ thống gần thời gian thực)

Stream processing (xử lý luồng) nằm đâu đó ở giữa xử lý trực tuyến (online) và xử lý ngoại tuyến/theo lô (offline/batch) (vì thế đôi khi nó được gọi là near-real-time — gần thời gian thực — hoặc nearline processing). Giống như một hệ thống batch processing, một stream processor (bộ xử lý luồng) tiêu thụ các đầu vào (inputs) và tạo ra các đầu ra (outputs) (thay vì phản hồi lại các yêu cầu). Tuy nhiên, một stream job vận hành trên các sự kiện (events) ngay sau khi chúng vừa xảy ra, trong khi một batch job vận hành trên một tập dữ liệu đầu vào cố định. Sự khác biệt này cho phép các hệ thống stream processing có độ trễ (latency) thấp hơn so với các hệ thống batch tương đương. Vì stream processing được xây dựng dựa trên batch processing, chúng ta sẽ thảo luận về nó trong Chương 11.

Như chúng ta sẽ thấy trong chương này, batch processing là một khối xây dựng (building block) quan trọng trong hành trình của chúng ta nhằm xây dựng những ứng dụng reliable, scalable, và maintainable. Chẳng hạn, MapReduce, một thuật toán batch processing được công bố vào năm 2004 [1], đã (có lẽ với chút quá phấn khích) được gọi là "thuật toán làm cho Google có khả năng mở rộng quy mô khổng lồ đến vậy" [2]. Sau đó nó được triển khai trong nhiều hệ thống dữ liệu mã nguồn mở khác nhau, bao gồm Hadoop, CouchDB, và MongoDB.

MapReduce là một mô hình lập trình khá ở mức thấp (low-level) khi so với các hệ thống xử lý song song (parallel processing systems) vốn đã được phát triển cho các data warehouse (kho dữ liệu) từ nhiều năm trước đó [3, 4], nhưng nó là một bước tiến lớn xét về quy mô xử lý mà người ta có thể đạt được trên phần cứng thông dụng (commodity hardware). Mặc dù tầm quan trọng của MapReduce giờ đây đang suy giảm [5], nó vẫn đáng để tìm hiểu, bởi nó cung cấp một bức tranh rõ ràng về việc tại sao và bằng cách nào batch processing lại hữu dụng.

Thực ra, batch processing là một hình thức tính toán rất cổ xưa. Từ rất lâu trước khi máy tính số khả lập trình (programmable digital computers) được phát minh, các máy lập bảng dùng thẻ đục lỗ (punch card tabulating machines) — chẳng hạn như những cỗ máy Hollerith được dùng trong cuộc Tổng điều tra dân số Hoa Kỳ năm 1890 [6] — đã triển khai một hình thức bán cơ giới hóa (semi-mechanized) của batch processing để tính toán các thống kê tổng hợp (aggregate statistics) từ những đầu vào khổng lồ. Và MapReduce có một sự tương đồng đến kỳ lạ với những cỗ máy phân loại thẻ (card-sorting machines) cơ điện của IBM vốn được sử dụng rộng rãi cho việc xử lý dữ liệu kinh doanh trong những năm 1940 và 1950 [7]. Như thường lệ, lịch sử có xu hướng tự lặp lại chính nó.

> _**Giải thích:** Ý của tác giả là kỹ thuật "xử lý theo lô" không hề mới mẻ. Cứ hình dung cảnh kiểm phiếu bầu cử thời xưa: người ta gom toàn bộ phiếu lại thành một "lô" lớn, rồi cho qua một cỗ máy phân loại (như máy đục lỗ Hollerith) để đếm và phân nhóm — chạy một mạch từ đầu đến cuối, không ai ngồi chờ từng lá phiếu một. MapReduce thực chất cũng làm đúng điều đó (phân loại + tổng hợp), chỉ khác là bằng phần mềm trên hàng nghìn máy tính, nên tác giả nói "lịch sử lặp lại"._

Trong chương này, chúng ta sẽ xem xét MapReduce cùng vài thuật toán và framework batch processing khác, và khám phá xem chúng được sử dụng như thế nào trong các hệ thống dữ liệu hiện đại. Nhưng trước tiên, để khởi động, chúng ta sẽ xem xét việc xử lý dữ liệu bằng các công cụ Unix tiêu chuẩn. Ngay cả khi bạn đã quen thuộc với chúng rồi, thì việc nhắc lại triết lý Unix (Unix philosophy) vẫn đáng giá, bởi vì những ý tưởng và bài học từ Unix vẫn được kế thừa và áp dụng cho các hệ thống dữ liệu phân tán quy mô lớn, không đồng nhất (heterogeneous).
## Batch Processing với các công cụ Unix (Batch Processing with Unix Tools)

Hãy bắt đầu với một ví dụ đơn giản. Giả sử bạn có một web server (máy chủ web) ghi thêm một dòng vào file log mỗi khi nó phục vụ một request (yêu cầu). Ví dụ, sử dụng định dạng access log mặc định của nginx, một dòng của log có thể trông như thế này:

```
216.58.210.78 - - [27/Feb/2015:17:55:11 +0000] "GET /css/typography.css HTTP/1.1"
200 3377 "http://martin.kleppmann.com/" "Mozilla/5.0 (Macintosh; Intel Mac OS X
10_9_5) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/40.0.2214.115
Safari/537.36"
```

(Đó thực ra là một dòng duy nhất; nó chỉ được ngắt thành nhiều dòng ở đây cho dễ đọc.)

Có rất nhiều thông tin trong dòng đó. Để diễn giải được nó, bạn cần xem định nghĩa của định dạng log, vốn như sau:

```
$remote_addr - $remote_user [$time_local] "$request"
$status $body_bytes_sent "$http_referer" "$http_user_agent"
```

Vậy, một dòng log này cho biết rằng vào ngày 27 tháng 2 năm 2015, lúc 17:55:11 UTC, server đã nhận được một request đối với file `/css/typography.css` từ địa chỉ IP của client là `216.58.210.78`. Người dùng chưa được xác thực (authenticate), nên `$remote_user` được đặt thành một dấu gạch nối (`-`). Trạng thái (status) của response là 200 (tức là request đã thành công), và response có kích thước 3.377 byte. Trình duyệt web là Chrome 40, và nó tải file này bởi vì file được tham chiếu trong trang tại URL `http://martin.kleppmann.com/`.

### Phân tích log đơn giản (Simple Log Analysis)

Có nhiều công cụ khác nhau có thể nhận các file log này và tạo ra những báo cáo đẹp đẽ về lưu lượng (traffic) trên website của bạn, nhưng để luyện tập, hãy tự xây dựng công cụ của riêng mình bằng các công cụ Unix cơ bản. Ví dụ, giả sử bạn muốn tìm năm trang phổ biến nhất trên website của mình. Bạn có thể làm điều này trong một Unix shell như sau:[i]

```
cat /var/log/nginx/access.log |
awk '{print $7}' |
sort |
uniq -c |
sort -r -n |
head -n 5
```

Đọc file log.

Tách mỗi dòng thành các trường (field) theo khoảng trắng (whitespace), và chỉ xuất ra trường thứ bảy từ mỗi dòng, vốn tình cờ là URL được yêu cầu. Trong dòng ví dụ của chúng ta, URL request này là `/css/typography.css`.

Sắp xếp theo thứ tự bảng chữ cái danh sách các URL được yêu cầu. Nếu một URL nào đó đã được yêu cầu *n* lần, thì sau khi sort, file sẽ chứa cùng một URL đó lặp lại *n* lần liên tiếp.

Lệnh `uniq` lọc bỏ các dòng lặp lại trong đầu vào của nó bằng cách kiểm tra xem hai dòng liền kề có giống nhau hay không. Tùy chọn `-c` yêu cầu nó xuất ra thêm một bộ đếm (counter): với mỗi URL khác biệt, nó báo cáo URL đó đã xuất hiện bao nhiêu lần trong đầu vào.

Lệnh `sort` thứ hai sắp xếp theo con số (`-n`) ở đầu mỗi dòng, vốn là số lần URL được yêu cầu. Sau đó nó trả về kết quả theo thứ tự đảo ngược (`-r`), tức là với con số lớn nhất đứng đầu.

Cuối cùng, `head` chỉ xuất ra năm dòng đầu tiên (`-n 5`) của đầu vào, và loại bỏ phần còn lại.

Đầu ra của loạt lệnh đó trông đại khái như thế này:

```
4189 /favicon.ico
3631 /2013/05/24/improving-security-of-ssh-private-keys.html
2124 /2012/12/05/schema-evolution-in-avro-protocol-buffers-thrift.html
1369 /
915 /css/typography.css
```

Mặc dù dòng lệnh trên có lẽ trông hơi khó hiểu nếu bạn chưa quen với các công cụ Unix, nó cực kỳ mạnh mẽ. Nó sẽ xử lý hàng gigabyte file log trong vòng vài giây, và bạn có thể dễ dàng chỉnh sửa phân tích cho phù hợp với nhu cầu của mình. Ví dụ, nếu bạn muốn bỏ qua các file CSS khỏi báo cáo, hãy đổi đối số (argument) của `awk` thành `'$7 !~ /\.css$/ {print $7}'`. Nếu bạn muốn đếm các địa chỉ IP client hàng đầu thay vì các trang hàng đầu, hãy đổi đối số của `awk` thành `'{print $1}'`. Và cứ thế.

> _**Giải thích:** Hãy hình dung pipeline (chuỗi ống dẫn) Unix này giống như một dây chuyền lắp ráp trong nhà máy: mỗi lệnh là một trạm làm một việc nhỏ rồi đẩy kết quả sang trạm tiếp theo qua dấu `|`. `cat` đổ toàn bộ log lên băng chuyền → `awk` chỉ giữ lại cột URL → `sort` xếp các URL giống nhau nằm cạnh nhau → `uniq -c` gom cụm và dán nhãn "URL này xuất hiện N lần" → `sort -r -n` xếp lại theo N giảm dần → `head -n 5` lấy 5 cái đầu. Vì mỗi trạm chỉ làm một việc đơn giản nên ta dễ dàng thay một trạm (đổi đối số `awk`) để đếm theo IP thay vì theo trang, mà không phải viết lại cả dây chuyền._

Chúng ta không có chỗ trong cuốn sách này để khám phá các công cụ Unix một cách chi tiết, nhưng chúng rất đáng để tìm hiểu. Điều đáng ngạc nhiên là rất nhiều phân tích dữ liệu có thể được thực hiện chỉ trong vài phút bằng cách kết hợp một số công cụ như `awk`, `sed`, `grep`, `sort`, `uniq`, và `xargs`, và chúng có hiệu năng tốt đến mức đáng ngạc nhiên [8].

#### Chuỗi lệnh và chương trình tùy chỉnh (Chain of commands versus custom program)

Thay vì dùng chuỗi lệnh Unix, bạn có thể viết một chương trình đơn giản để làm cùng một việc. Ví dụ, trong Ruby, nó có thể trông như thế này:

```ruby
counts = Hash.new(0)
File.open('/var/log/nginx/access.log') do |file|
file.each do |line|
url = line.split[6]
counts[url] += 1
end
end
top5 = counts.map{|url, count| [count, url] }.sort.reverse[0...5]
top5.each{|count, url| puts "#{count} #{url}" }
```

`counts` là một hash table (bảng băm) giữ một bộ đếm cho số lần chúng ta đã thấy mỗi URL. Một bộ đếm mặc định bằng 0.

Từ mỗi dòng của log, chúng ta lấy URL là trường thứ bảy được phân tách bằng khoảng trắng (chỉ số mảng ở đây là 6 vì mảng của Ruby được đánh chỉ số từ 0).

Tăng bộ đếm cho URL trong dòng log hiện tại.

Sắp xếp nội dung của hash table theo giá trị bộ đếm (giảm dần), và lấy năm mục đứng đầu.

In ra năm mục đứng đầu đó.

Chương trình này không súc tích như chuỗi các Unix pipe, nhưng nó khá dễ đọc, và bạn thích cái nào trong hai cái một phần là vấn đề khẩu vị. Tuy nhiên, ngoài những khác biệt về cú pháp bề ngoài giữa hai cách, có một khác biệt lớn trong luồng thực thi (execution flow), điều này trở nên rõ ràng nếu bạn chạy phân tích này trên một file lớn.

#### Sắp xếp và tổng hợp trong bộ nhớ (Sorting versus in-memory aggregation)

Script Ruby giữ một hash table trong bộ nhớ (in-memory) gồm các URL, trong đó mỗi URL được ánh xạ (map) tới số lần nó đã được thấy. Ví dụ Unix pipeline không có một hash table như vậy, mà thay vào đó dựa vào việc sort một danh sách các URL trong đó nhiều lần xuất hiện của cùng một URL chỉ đơn giản được lặp lại.

Cách nào tốt hơn? Điều đó phụ thuộc vào việc bạn có bao nhiêu URL khác nhau. Đối với hầu hết các website nhỏ đến trung bình, bạn có lẽ có thể nhét tất cả các URL khác biệt, cùng một bộ đếm cho mỗi URL, vào (giả sử) 1 GB bộ nhớ. Trong ví dụ này, working set (tập hợp làm việc — lượng bộ nhớ mà công việc cần truy cập ngẫu nhiên) của công việc chỉ phụ thuộc vào số lượng URL khác biệt: nếu có một triệu mục log cho một URL duy nhất, thì không gian cần thiết trong hash table vẫn chỉ là một URL cộng với kích thước của bộ đếm. Nếu working set này đủ nhỏ, một hash table trong bộ nhớ hoạt động tốt — thậm chí trên một chiếc laptop.

Mặt khác, nếu working set của công việc lớn hơn lượng bộ nhớ khả dụng, thì cách tiếp cận sort có lợi thế là nó có thể sử dụng ổ đĩa (disk) một cách hiệu quả. Đó là cùng một nguyên lý mà chúng ta đã thảo luận trong "SSTables and LSM-Trees" ở trang 76: các khối (chunk) dữ liệu có thể được sort trong bộ nhớ và ghi ra đĩa thành các file segment, rồi nhiều segment đã được sort có thể được merge (trộn) lại thành một file đã sort lớn hơn. Mergesort có các pattern truy cập tuần tự (sequential access) hoạt động tốt trên đĩa. (Hãy nhớ rằng tối ưu hóa cho I/O tuần tự (sequential I/O) là một chủ đề lặp đi lặp lại trong Chương 3. Cùng một pattern đó tái xuất hiện ở đây.)

> _**Giải thích:** Working set nhỏ hay lớn quyết định nên dùng cách nào, và mấu chốt nằm ở chỗ working set chỉ phụ thuộc vào số URL **khác biệt**, chứ không phải tổng số dòng log. Ví dụ: dù trang `/favicon.ico` được truy cập 1 triệu lần, hash table vẫn chỉ cần lưu đúng một dòng ("`/favicon.ico` → 1.000.000"), nên rất gọn. Vấn đề chỉ phát sinh khi bạn có quá nhiều URL khác nhau (ví dụ hàng trăm triệu trang sản phẩm độc nhất) đến mức không nhét hết vào RAM. Khi đó cách sort thắng thế: thay vì cần toàn bộ dữ liệu nằm trong RAM cùng lúc, nó chia dữ liệu thành từng khối vừa với RAM, sort từng khối rồi ghi ra đĩa, cuối cùng merge các khối lại — giống như sắp xếp một thư viện sách khổng lồ bằng cách chia thành từng chồng nhỏ, xếp gọn từng chồng trên bàn rồi gộp lại, thay vì cố trải hết sách ra cùng lúc. Vì mergesort đọc/ghi đĩa theo kiểu tuần tự (từ đầu đến cuối file) thay vì nhảy lung tung, nó tận dụng tốt tốc độ của ổ đĩa._

Tiện ích `sort` trong GNU Coreutils (Linux) tự động xử lý các tập dữ liệu lớn hơn bộ nhớ bằng cách spilling to disk (tràn ra đĩa), và tự động song song hóa (parallelize) việc sort trên nhiều nhân CPU [9]. Điều này có nghĩa là chuỗi lệnh Unix đơn giản mà chúng ta đã thấy trước đó dễ dàng mở rộng quy mô (scale) tới các tập dữ liệu lớn, mà không bị hết bộ nhớ. Nút thắt cổ chai (bottleneck) có lẽ sẽ là tốc độ mà file đầu vào có thể được đọc từ đĩa.

---

[i.] Một số người thích chỉ ra rằng `cat` là không cần thiết ở đây, vì file đầu vào có thể được đưa trực tiếp làm một đối số cho `awk`. Tuy nhiên, pipeline tuyến tính (linear pipeline) trông rõ ràng hơn khi được viết như thế này.
## Triết lý Unix (The Unix Philosophy)

Không phải ngẫu nhiên mà chúng ta có thể phân tích một file log khá dễ dàng, bằng cách dùng một chuỗi lệnh như trong ví dụ trước: đây thực ra là một trong những ý tưởng thiết kế then chốt của Unix, và nó vẫn còn cực kỳ phù hợp cho đến ngày nay. Hãy xem xét nó sâu hơn một chút để chúng ta có thể vay mượn một vài ý tưởng từ Unix [10].

Doug McIlroy, người phát minh ra Unix pipe (đường ống Unix), lần đầu tiên mô tả chúng như thế này vào năm 1964 [11]: "Chúng ta nên có cách nào đó để kết nối các chương trình giống như [một] vòi tưới vườn — vặn thêm một đoạn nữa vào khi cần xử lý (massage) dữ liệu theo một cách khác. Đây cũng chính là cách của I/O." Phép loại suy về đường ống nước (plumbing analogy) đã gắn bó, và ý tưởng kết nối các chương trình bằng pipe trở thành một phần của cái mà ngày nay được gọi là triết lý Unix (Unix philosophy) — một tập hợp các nguyên tắc thiết kế trở nên phổ biến trong cộng đồng các lập trình viên và người dùng Unix. Triết lý này được mô tả vào năm 1978 như sau [12, 13]:

1. Hãy để mỗi chương trình làm tốt một việc. Để làm một công việc mới, hãy xây dựng lại từ đầu thay vì làm phức tạp những chương trình cũ bằng cách thêm vào những "tính năng" (feature) mới.
2. Hãy mong đợi rằng output (đầu ra) của mọi chương trình sẽ trở thành input (đầu vào) của một chương trình khác, mà ở thời điểm này còn chưa biết tới. Đừng làm rối output bằng những thông tin không liên quan. Tránh các định dạng input dạng cột (columnar) cứng nhắc hoặc dạng nhị phân (binary). Đừng khăng khăng đòi hỏi input tương tác (interactive input).
3. Hãy thiết kế và xây dựng phần mềm, kể cả hệ điều hành, sao cho có thể đem ra thử nghiệm sớm, lý tưởng là trong vòng vài tuần. Đừng ngần ngại vứt bỏ những phần vụng về và xây dựng lại chúng.
4. Hãy ưu tiên dùng công cụ (tool) hơn là sự trợ giúp thủ công thiếu kỹ năng để làm nhẹ một tác vụ lập trình, kể cả khi bạn phải đi đường vòng để xây dựng các công cụ đó và dự kiến sẽ vứt bỏ một số trong chúng sau khi đã dùng xong.

Cách tiếp cận này — tự động hóa (automation), tạo prototype nhanh (rapid prototyping), lặp đi lặp lại theo từng bước nhỏ (incremental iteration), thân thiện với việc thử nghiệm, và chia nhỏ các dự án lớn thành những phần dễ quản lý — nghe giống một cách đáng kinh ngạc với các phong trào Agile và DevOps ngày nay. Đáng ngạc nhiên là rất ít thứ đã thay đổi trong suốt bốn thập kỷ.

Công cụ `sort` là một ví dụ tuyệt vời về một chương trình làm tốt một việc. Có thể nói nó là một bản triển khai sắp xếp (sorting implementation) tốt hơn so với phần lớn các ngôn ngữ lập trình có sẵn trong thư viện chuẩn của chúng (vốn không tràn ra đĩa — không spill to disk — và không dùng nhiều luồng — multiple threads — ngay cả khi điều đó sẽ có lợi). Vậy mà, `sort` gần như vô dụng nếu đứng một mình. Nó chỉ trở nên mạnh mẽ khi kết hợp với các công cụ Unix khác, chẳng hạn như `uniq`.

Một Unix shell như `bash` cho phép chúng ta dễ dàng kết hợp (compose) những chương trình nhỏ này thành các tác vụ xử lý dữ liệu mạnh mẽ một cách đáng kinh ngạc. Mặc dù nhiều chương trình trong số này được viết bởi những nhóm người khác nhau, chúng vẫn có thể được ghép nối lại với nhau theo những cách linh hoạt. Unix đã làm gì để cho phép khả năng kết hợp (composability) này?

### Một giao diện đồng nhất (A uniform interface)

Nếu bạn mong đợi output của một chương trình sẽ trở thành input của một chương trình khác, điều đó có nghĩa là các chương trình ấy phải dùng cùng một định dạng dữ liệu — nói cách khác, một giao diện (interface) tương thích. Nếu bạn muốn có thể kết nối output của bất kỳ chương trình nào với input của bất kỳ chương trình nào, điều đó có nghĩa là tất cả các chương trình phải dùng cùng một giao diện input/output.

Trong Unix, giao diện đó là một file (hay chính xác hơn, là một file descriptor — bộ mô tả file). Một file chỉ đơn giản là một chuỗi byte có thứ tự (ordered sequence of bytes). Bởi vì đó là một giao diện đơn giản đến vậy, nên nhiều thứ rất khác nhau có thể được biểu diễn bằng cùng một giao diện: một file thực sự trên filesystem (hệ thống file), một kênh giao tiếp tới một process (tiến trình) khác (Unix socket, stdin, stdout), một device driver (trình điều khiển thiết bị, ví dụ `/dev/audio` hoặc `/dev/lp0`), một socket biểu diễn một kết nối TCP, v.v. Ta dễ coi điều này là hiển nhiên, nhưng thực ra rất đáng chú ý khi những thứ rất khác nhau này có thể chia sẻ một giao diện đồng nhất, nhờ đó chúng có thể dễ dàng được cắm ghép lại với nhau.ii

> _**Giải thích:** Hãy tưởng tượng tất cả thiết bị trong nhà bạn — loa, máy in, ổ cứng, modem mạng — đều dùng chung một loại ổ cắm. Khi đó bạn có thể cắm bất cứ thứ gì vào bất cứ đâu mà không cần adapter. Unix làm đúng điều đó với dữ liệu: dù là file trên đĩa, dữ liệu gõ từ bàn phím, hay dữ liệu đến từ kết nối mạng, tất cả đều được "nhìn" như một dòng byte giống nhau, nên mọi chương trình đều có thể đọc/ghi chúng theo cùng một cách._

Theo quy ước, nhiều chương trình Unix (nhưng không phải tất cả) coi chuỗi byte này là văn bản ASCII (ASCII text). Ví dụ phân tích log của chúng ta đã dùng đến điều này: `awk`, `sort`, `uniq`, và `head` đều coi file input của chúng là một danh sách các bản ghi (record) được ngăn cách bởi ký tự `\n` (newline — ký tự xuống dòng, ASCII 0x0A). Việc chọn `\n` là tùy ý — có thể nói ký tự ngăn cách bản ghi (record separator) trong ASCII là 0x1E sẽ là lựa chọn tốt hơn, vì nó được dành riêng cho mục đích này [14] — nhưng dù sao đi nữa, việc tất cả các chương trình này đã chuẩn hóa theo cùng một ký tự ngăn cách bản ghi cho phép chúng tương tác với nhau (interoperate).

Việc phân tích cú pháp (parsing) mỗi bản ghi (tức là một dòng input) thì mơ hồ hơn. Các công cụ Unix thường tách một dòng thành các trường (field) dựa theo ký tự khoảng trắng (whitespace) hoặc tab, nhưng CSV (comma-separated — ngăn cách bằng dấu phẩy), pipe-separated (ngăn cách bằng dấu gạch đứng), và các cách mã hóa khác cũng được sử dụng. Ngay cả một công cụ khá đơn giản như `xargs` cũng có đến nửa tá tùy chọn dòng lệnh (command-line option) để chỉ định cách input của nó nên được parse.

Giao diện đồng nhất bằng văn bản ASCII phần lớn là hoạt động được, nhưng nó không hẳn là đẹp đẽ: ví dụ phân tích log của chúng ta đã dùng `{print $7}` để trích xuất URL, mà điều này không dễ đọc lắm. Trong một thế giới lý tưởng, lẽ ra điều này có thể là `{print $request_url}` hay đại loại như vậy. Chúng ta sẽ quay lại với ý tưởng này sau.

Mặc dù không hoàn hảo, ngay cả sau hàng chục năm, giao diện đồng nhất của Unix vẫn là một điều gì đó đáng chú ý. Không có nhiều phần mềm tương tác và kết hợp với nhau tốt như các công cụ Unix: bạn không thể dễ dàng đẩy (pipe) nội dung tài khoản email và lịch sử mua sắm trực tuyến của mình qua một công cụ phân tích tùy chỉnh để đưa vào một bảng tính (spreadsheet) rồi đăng kết quả lên một mạng xã hội hay một wiki. Ngày nay, việc có những chương trình phối hợp với nhau mượt mà như các công cụ Unix là một ngoại lệ, chứ không phải là chuẩn mực.

Ngay cả những cơ sở dữ liệu (database) có cùng một mô hình dữ liệu (data model) cũng thường không giúp việc lấy dữ liệu ra khỏi cái này và đưa vào cái kia được dễ dàng. Sự thiếu tích hợp này dẫn đến việc dữ liệu bị "Balkan hóa" (Balkanization of data).

> _**Giải thích:** "Balkanization" (Balkan hóa) ám chỉ việc một khu vực bị chia cắt thành nhiều mảnh nhỏ thù địch, khó hợp tác (lấy theo lịch sử chia rẽ của bán đảo Balkan). Áp vào dữ liệu, nó nghĩa là mỗi hệ thống/database giữ dữ liệu trong "ốc đảo" riêng, định dạng riêng, khiến việc gom dữ liệu lại để dùng chung trở nên cực kỳ khó khăn._

### Tách rời logic và việc đấu nối (Separation of logic and wiring)

Một đặc điểm tiêu biểu khác của các công cụ Unix là việc chúng sử dụng standard input (stdin — đầu vào chuẩn) và standard output (stdout — đầu ra chuẩn). Nếu bạn chạy một chương trình mà không chỉ định gì khác, `stdin` đến từ bàn phím và `stdout` đi ra màn hình. Tuy nhiên, bạn cũng có thể lấy input từ một file và/hoặc chuyển hướng (redirect) output ra một file. Pipe cho phép bạn gắn `stdout` của một process vào `stdin` của một process khác (với một buffer nhỏ trong bộ nhớ, và không cần ghi toàn bộ dòng dữ liệu trung gian ra đĩa).

Một chương trình vẫn có thể đọc và ghi file trực tiếp nếu nó cần, nhưng cách tiếp cận của Unix hoạt động tốt nhất nếu một chương trình không phải bận tâm về những đường dẫn file (file path) cụ thể mà chỉ đơn giản dùng `stdin` và `stdout`. Điều này cho phép một người dùng shell đấu nối (wire up) input và output theo bất kỳ cách nào họ muốn; chương trình không biết và cũng không quan tâm input đến từ đâu và output sẽ đi đến đâu. (Có thể nói đây là một dạng kết nối lỏng lẻo — loose coupling, ràng buộc muộn — late binding [15], hay đảo ngược điều khiển — inversion of control [16].) Việc tách rời phần đấu nối input/output khỏi phần logic của chương trình giúp việc kết hợp các công cụ nhỏ thành những hệ thống lớn hơn trở nên dễ dàng hơn.

Bạn thậm chí có thể tự viết các chương trình của riêng mình và kết hợp chúng với các công cụ do hệ điều hành cung cấp. Chương trình của bạn chỉ cần đọc input từ `stdin` và ghi output ra `stdout`, và nó có thể tham gia vào các pipeline (đường ống) xử lý dữ liệu. Trong ví dụ phân tích log, bạn có thể viết một công cụ để dịch các chuỗi user-agent thành những định danh trình duyệt (browser identifier) hợp lý hơn, hoặc một công cụ dịch các địa chỉ IP thành mã quốc gia (country code), và chỉ cần cắm nó vào pipeline. Chương trình `sort` không quan tâm liệu nó đang giao tiếp với một phần khác của hệ điều hành hay với một chương trình do chính bạn viết.

Tuy nhiên, có những giới hạn về những gì bạn có thể làm với `stdin` và `stdout`. Những chương trình cần nhiều input hoặc nhiều output là khả thi, nhưng phức tạp (tricky). Bạn không thể đẩy (pipe) output của một chương trình vào một kết nối mạng [17, 18].iii Nếu một chương trình trực tiếp mở các file để đọc và ghi, hoặc khởi động một chương trình khác như một subprocess (tiến trình con), hoặc mở một kết nối mạng, thì phần I/O đó được đấu nối bởi chính chương trình. Nó vẫn có thể được cấu hình (configurable) (chẳng hạn thông qua các tùy chọn dòng lệnh), nhưng sự linh hoạt của việc đấu nối input và output trong shell bị giảm đi.

### Tính minh bạch và khả năng thử nghiệm (Transparency and experimentation)

Một phần điều làm cho các công cụ Unix thành công đến vậy là chúng giúp việc nhìn thấy điều gì đang diễn ra trở nên khá dễ dàng:

- Các file input cho các lệnh Unix thường được coi là bất biến (immutable). Điều này có nghĩa là bạn có thể chạy các lệnh đó bao nhiêu lần tùy thích, thử nhiều tùy chọn dòng lệnh khác nhau, mà không làm hỏng các file input.
- Bạn có thể kết thúc pipeline tại bất kỳ điểm nào, đẩy (pipe) output vào `less`, và nhìn vào nó để xem nó có đúng dạng như mong đợi không. Khả năng kiểm tra (inspect) này rất tuyệt cho việc debug.
- Bạn có thể ghi output của một giai đoạn (stage) trong pipeline ra một file và dùng file đó làm input cho giai đoạn tiếp theo. Điều này cho phép bạn khởi động lại giai đoạn sau mà không cần chạy lại toàn bộ pipeline.

Như vậy, mặc dù các công cụ Unix là những công cụ khá thô sơ và đơn giản so với một trình tối ưu hóa truy vấn (query optimizer) của một cơ sở dữ liệu quan hệ (relational database), chúng vẫn hữu ích một cách đáng kinh ngạc, đặc biệt là cho việc thử nghiệm.

Tuy nhiên, hạn chế lớn nhất của các công cụ Unix là chúng chỉ chạy trên một máy duy nhất — và đó chính là lúc những công cụ như Hadoop xuất hiện.

---

ii. Một ví dụ khác về giao diện đồng nhất là URL và HTTP, nền tảng của web. Một URL định danh một thứ cụ thể (một resource — tài nguyên) trên một website, và bạn có thể liên kết (link) đến bất kỳ URL nào từ bất kỳ website nào khác. Một người dùng với một trình duyệt web nhờ vậy có thể nhảy liền mạch giữa các website bằng cách đi theo các đường link, kể cả khi các máy chủ có thể được vận hành bởi những tổ chức hoàn toàn không liên quan đến nhau. Nguyên tắc này có vẻ hiển nhiên ngày nay, nhưng nó từng là một hiểu biết then chốt giúp web thành công như hiện tại. Các hệ thống trước đó không đồng nhất đến vậy: ví dụ, trong thời đại của các hệ thống bảng tin điện tử (bulletin board systems — BBS), mỗi hệ thống có số điện thoại và cấu hình tốc độ baud (baud rate) riêng. Một tham chiếu từ BBS này đến BBS khác sẽ phải ở dạng một số điện thoại và các thiết lập modem; người dùng sẽ phải gác máy, quay số đến BBS kia, rồi tự tìm thủ công thông tin mà họ đang tìm kiếm. Không thể liên kết trực tiếp đến một mẩu nội dung nào đó bên trong một BBS khác.

iii. (Chú thích trong nguồn được đánh dấu ở vị trí "kết nối mạng" — xem các tham chiếu [17, 18] trong phần References.)
## MapReduce và Distributed Filesystems (MapReduce và các hệ thống tập tin phân tán)

MapReduce thì hơi giống các công cụ Unix (Unix tools), nhưng được phân tán trên hàng nghìn máy tính. Giống như các công cụ Unix, nó là một công cụ khá thô sơ, kiểu "vũ phu" (brute-force), nhưng lại hiệu quả một cách đáng ngạc nhiên. Một MapReduce job (công việc MapReduce) đơn lẻ có thể so sánh với một tiến trình Unix (Unix process) đơn lẻ: nó nhận một hoặc nhiều đầu vào (input) và tạo ra một hoặc nhiều đầu ra (output).

Cũng như với hầu hết các công cụ Unix, việc chạy một MapReduce job thông thường không làm thay đổi đầu vào và không có bất kỳ tác dụng phụ (side effect) nào ngoài việc tạo ra đầu ra. Các tập tin đầu ra được ghi một lần duy nhất, theo kiểu tuần tự (sequential) (không sửa đổi bất kỳ phần nào đã có sẵn của một tập tin sau khi nó đã được ghi).

Trong khi các công cụ Unix dùng stdin và stdout làm đầu vào và đầu ra, thì các MapReduce job đọc và ghi tập tin trên một distributed filesystem (hệ thống tập tin phân tán). Trong cách triển khai MapReduce của Hadoop, hệ thống tập tin đó được gọi là HDFS (Hadoop Distributed File System), một bản tái triển khai mã nguồn mở (open source) của Google File System (GFS) [19].

Ngoài HDFS còn tồn tại nhiều distributed filesystem khác, chẳng hạn như GlusterFS và Quantcast File System (QFS) [20]. Các dịch vụ object storage (lưu trữ đối tượng) như Amazon S3, Azure Blob Storage, và OpenStack Swift [21] cũng tương tự về nhiều mặt.[iv] Trong chương này, chúng ta sẽ chủ yếu dùng HDFS làm ví dụ xuyên suốt, nhưng các nguyên tắc này áp dụng được cho bất kỳ distributed filesystem nào.

HDFS dựa trên nguyên tắc shared-nothing (không chia sẻ gì cả) (xem phần giới thiệu của Phần II), trái ngược với cách tiếp cận shared-disk (chia sẻ đĩa) của các kiến trúc Network Attached Storage (NAS) và Storage Area Network (SAN). Lưu trữ kiểu shared-disk được triển khai bởi một thiết bị lưu trữ (storage appliance) tập trung, thường dùng phần cứng tùy chỉnh và hạ tầng mạng đặc biệt như Fibre Channel. Mặt khác, cách tiếp cận shared-nothing không đòi hỏi phần cứng đặc biệt nào, chỉ cần các máy tính được kết nối bằng một mạng datacenter (trung tâm dữ liệu) thông thường.

> _**Giải thích:** Hãy hình dung shared-disk giống như một tủ hồ sơ trung tâm "xịn" duy nhất mà mọi nhân viên đều phải đi tới đó để lấy tài liệu — cần phần cứng đắt tiền và đường nối riêng. Còn shared-nothing giống như mỗi nhân viên tự giữ một phần tài liệu trên bàn của riêng mình, và khi cần thì hỏi nhau qua mạng nội bộ bình thường. Cách thứ hai rẻ hơn và dễ mở rộng quy mô hơn vì chỉ cần thêm máy tính phổ thông._

HDFS bao gồm một tiến trình nền (daemon process) chạy trên mỗi máy, phơi bày (expose) ra một dịch vụ mạng cho phép các node khác truy cập các tập tin được lưu trên máy đó (với giả định rằng mọi máy đa dụng (general-purpose machine) trong một datacenter đều có gắn một số ổ đĩa). Một máy chủ trung tâm gọi là NameNode theo dõi xem những file block (khối tập tin) nào được lưu trên máy nào. Do đó, về mặt khái niệm, HDFS tạo ra một hệ thống tập tin lớn duy nhất có thể tận dụng dung lượng trên ổ đĩa của tất cả các máy đang chạy daemon đó.

Để chịu được lỗi máy và lỗi đĩa (machine and disk failures), các file block được nhân bản (replicate) trên nhiều máy. Replication (nhân bản) có thể đơn giản là tạo ra một vài bản sao của cùng một dữ liệu trên nhiều máy, như trong Chương 5, hoặc một sơ đồ erasure coding (mã hóa xóa) chẳng hạn như Reed–Solomon codes, cho phép khôi phục dữ liệu đã mất với chi phí lưu trữ phụ trội (storage overhead) thấp hơn so với full replication (nhân bản đầy đủ) [20, 22]. Các kỹ thuật này tương tự như RAID, vốn cung cấp tính dư thừa (redundancy) trên nhiều ổ đĩa gắn vào cùng một máy; điểm khác biệt là trong một distributed filesystem, việc truy cập tập tin và replication được thực hiện qua một mạng datacenter thông thường mà không cần phần cứng đặc biệt.

HDFS đã mở rộng quy mô rất tốt: tại thời điểm viết cuốn sách này, các bản triển khai HDFS lớn nhất chạy trên hàng chục nghìn máy, với tổng dung lượng lưu trữ lên tới hàng trăm petabyte [23]. Quy mô lớn như vậy đã trở nên khả thi bởi vì chi phí lưu trữ và truy cập dữ liệu trên HDFS, sử dụng phần cứng phổ thông (commodity hardware) và phần mềm mã nguồn mở, thấp hơn nhiều so với chi phí của một dung lượng tương đương trên một storage appliance chuyên dụng [24].

### MapReduce Job Execution (Thực thi MapReduce Job)

MapReduce là một framework lập trình mà với nó bạn có thể viết code để xử lý các tập dữ liệu (dataset) lớn trong một distributed filesystem như HDFS. Cách dễ nhất để hiểu nó là quay lại ví dụ phân tích log của web server ở mục "Simple Log Analysis" trên trang 391. Mô hình (pattern) xử lý dữ liệu trong MapReduce rất giống với ví dụ này:

1. Đọc một tập các tập tin đầu vào, và chia nó thành các record (bản ghi). Trong ví dụ log của web server, mỗi record là một dòng trong log (nghĩa là `\n` là dấu phân tách record — record separator).
2. Gọi hàm mapper để trích xuất một key (khóa) và một value (giá trị) từ mỗi record đầu vào. Trong ví dụ ở trên, hàm mapper là `awk '{print $7}'`: nó trích xuất URL (`$7`) làm key, và để value rỗng.
3. Sắp xếp (sort) tất cả các cặp key-value theo key. Trong ví dụ log, việc này được thực hiện bởi lệnh `sort` đầu tiên.
4. Gọi hàm reducer để lặp (iterate) qua các cặp key-value đã được sắp xếp. Nếu có nhiều lần xuất hiện của cùng một key, việc sắp xếp đã làm cho chúng nằm liền kề nhau trong danh sách, vì vậy việc gộp (combine) các value đó trở nên dễ dàng mà không cần phải giữ nhiều trạng thái (state) trong bộ nhớ. Trong ví dụ ở trên, reducer được triển khai bằng lệnh `uniq -c`, lệnh này đếm số record liền kề nhau có cùng key.

Bốn bước đó có thể được thực hiện bởi một MapReduce job. Bước 2 (map) và bước 4 (reduce) là nơi bạn viết code xử lý dữ liệu tùy chỉnh của riêng mình. Bước 1 (chia các tập tin thành các record) được xử lý bởi bộ phân tích định dạng đầu vào (input format parser). Bước 3, bước sort, là ngầm định (implicit) trong MapReduce — bạn không phải viết nó, bởi vì đầu ra từ mapper luôn được sắp xếp trước khi được đưa cho reducer.

Để tạo một MapReduce job, bạn cần triển khai hai hàm callback, là mapper và reducer, chúng hoạt động như sau (xem thêm "MapReduce Querying" trên trang 46):

Mapper
: Mapper được gọi một lần cho mỗi record đầu vào, và nhiệm vụ của nó là trích xuất key và value từ record đầu vào. Với mỗi đầu vào, nó có thể tạo ra bất kỳ số lượng cặp key-value nào (kể cả không tạo ra cặp nào). Nó không giữ lại bất kỳ trạng thái nào từ record đầu vào này sang record kế tiếp, vì vậy mỗi record được xử lý một cách độc lập.

Reducer
: MapReduce framework lấy các cặp key-value được tạo ra bởi các mapper, gom (collect) tất cả các value thuộc về cùng một key, và gọi reducer với một iterator duyệt qua tập hợp các value đó. Reducer có thể tạo ra các record đầu ra (chẳng hạn như số lần xuất hiện của cùng một URL).

Trong ví dụ log của web server, chúng ta có một lệnh `sort` thứ hai ở bước 5, lệnh này xếp hạng các URL theo số lượng request (yêu cầu). Trong MapReduce, nếu bạn cần một giai đoạn sắp xếp thứ hai, bạn có thể triển khai nó bằng cách viết một MapReduce job thứ hai và dùng đầu ra của job thứ nhất làm đầu vào cho job thứ hai. Nhìn theo cách này, vai trò của mapper là chuẩn bị dữ liệu bằng cách đưa nó về một dạng phù hợp để sắp xếp, còn vai trò của reducer là xử lý dữ liệu đã được sắp xếp.

#### Distributed execution of MapReduce (Thực thi phân tán của MapReduce)

Điểm khác biệt chính so với các pipeline (đường ống) của các lệnh Unix là MapReduce có thể song song hóa (parallelize) một phép tính trên nhiều máy, mà bạn không phải viết code để xử lý sự song song (parallelism) đó một cách tường minh. Mapper và reducer chỉ thao tác trên một record tại một thời điểm; chúng không cần biết đầu vào của mình đến từ đâu hay đầu ra của mình đi về đâu, nên framework có thể xử lý những sự phức tạp của việc di chuyển dữ liệu giữa các máy.

Có thể dùng các công cụ Unix tiêu chuẩn làm mapper và reducer trong một phép tính phân tán [25], nhưng phổ biến hơn là chúng được triển khai dưới dạng các hàm trong một ngôn ngữ lập trình thông thường. Trong Hadoop MapReduce, mapper và reducer mỗi cái là một lớp (class) Java triển khai một interface (giao diện) cụ thể. Trong MongoDB và CouchDB, mapper và reducer là các hàm JavaScript (xem "MapReduce Querying" trên trang 46).

Hình 10-1 cho thấy luồng dữ liệu (dataflow) trong một Hadoop MapReduce job. Việc song song hóa của nó dựa trên partitioning (phân vùng) (xem Chương 6): đầu vào của một job thường là một thư mục (directory) trong HDFS, và mỗi tập tin hoặc file block bên trong thư mục đầu vào được coi là một partition (phân vùng) riêng biệt có thể được xử lý bởi một map task (tác vụ map) riêng biệt (được đánh dấu bằng m 1, m 2, và m 3 trong Hình 10-1).

Mỗi tập tin đầu vào thường có kích thước hàng trăm megabyte. MapReduce scheduler (bộ lập lịch MapReduce) (không hiển thị trong sơ đồ) cố gắng chạy mỗi mapper trên một trong những máy đang lưu một bản sao (replica) của tập tin đầu vào, với điều kiện là máy đó có đủ tài nguyên RAM và CPU dư để chạy map task [26]. Nguyên tắc này được gọi là đặt phép tính ở gần dữ liệu (putting the computation near the data) [27]: nó giúp tiết kiệm việc sao chép tập tin đầu vào qua mạng, làm giảm tải mạng (network load) và tăng tính cục bộ (locality).

> _**Giải thích:** Thay vì kéo dữ liệu từ máy lưu trữ về máy tính toán (tốn băng thông mạng), MapReduce làm ngược lại: gửi đoạn code nhỏ tới chạy ngay trên máy đang chứa dữ liệu đó. Giống như thay vì chuyển cả kho hàng nặng tới chỗ công nhân, ta cử công nhân tới ngay kho — vì code thì nhẹ, còn dữ liệu thì nặng._

_(Hình 10-1: Một MapReduce job với ba mapper và ba reducer.)_

Trong hầu hết các trường hợp, code ứng dụng cần chạy trong map task vẫn chưa có sẵn trên máy được giao nhiệm vụ chạy nó, vì vậy MapReduce framework trước tiên sao chép code (ví dụ, các tập tin JAR trong trường hợp một chương trình Java) tới các máy thích hợp. Sau đó nó khởi động map task và bắt đầu đọc tập tin đầu vào, chuyển từng record một cho mapper callback. Đầu ra của mapper bao gồm các cặp key-value.

Phía reduce của phép tính cũng được partition. Trong khi số lượng map task được xác định bởi số lượng file block đầu vào, thì số lượng reduce task lại được cấu hình bởi tác giả của job (nó có thể khác với số lượng map task). Để đảm bảo rằng tất cả các cặp key-value có cùng key đều đi đến cùng một reducer, framework dùng một hàm băm (hash) của key để xác định reduce task nào nên nhận một cặp key-value cụ thể (xem "Partitioning by Hash of Key" trên trang 203).

Các cặp key-value phải được sắp xếp, nhưng tập dữ liệu nhiều khả năng là quá lớn để có thể sắp xếp bằng một thuật toán sắp xếp thông thường trên một máy đơn lẻ. Thay vào đó, việc sắp xếp được thực hiện theo từng giai đoạn (stage). Đầu tiên, mỗi map task phân vùng đầu ra của nó theo reducer, dựa trên hash của key. Mỗi partition trong số này được ghi vào một tập tin đã sắp xếp trên ổ đĩa cục bộ (local disk) của mapper, sử dụng một kỹ thuật tương tự như những gì chúng ta đã thảo luận ở "SSTables and LSM-Trees" trên trang 76.

Mỗi khi một mapper hoàn tất việc đọc tập tin đầu vào của nó và ghi các tập tin đầu ra đã sắp xếp, MapReduce scheduler sẽ thông báo cho các reducer rằng chúng có thể bắt đầu lấy (fetch) các tập tin đầu ra từ mapper đó. Các reducer kết nối tới từng mapper và tải xuống (download) các tập tin chứa các cặp key-value đã sắp xếp dành cho partition của chúng. Quá trình phân vùng theo reducer, sắp xếp, và sao chép các partition dữ liệu từ các mapper sang các reducer được gọi là shuffle (xáo trộn) [26] (một thuật ngữ dễ gây nhầm lẫn — không giống như việc xáo một bộ bài, trong MapReduce không hề có sự ngẫu nhiên — randomness — nào).

> _**Giải thích:** Từ "shuffle" trong tiếng Anh thường gợi đến sự xáo trộn ngẫu nhiên (như xáo bài), nhưng ở đây tác giả nhắc rằng quá trình này hoàn toàn có quy luật: dữ liệu được phân loại theo key một cách xác định (deterministic), gom mọi value cùng key về đúng một reducer — không có gì ngẫu nhiên cả._

Reduce task lấy các tập tin từ các mapper và trộn (merge) chúng lại với nhau, vẫn giữ nguyên thứ tự sắp xếp. Do đó, nếu các mapper khác nhau tạo ra các record có cùng key, chúng sẽ nằm liền kề nhau trong đầu vào đã được trộn của reducer.

Reducer được gọi với một key và một iterator duyệt dần (incrementally scan) qua tất cả các record có cùng key (mà trong một số trường hợp có thể không vừa hết vào bộ nhớ). Reducer có thể dùng logic tùy ý để xử lý các record này, và có thể tạo ra bất kỳ số lượng record đầu ra nào. Các record đầu ra này được ghi vào một tập tin trên distributed filesystem (thường là một bản sao trên ổ đĩa cục bộ của máy đang chạy reducer, với các bản sao replica trên các máy khác).

#### MapReduce workflows (Các quy trình làm việc MapReduce)

Phạm vi các bài toán mà bạn có thể giải bằng một MapReduce job đơn lẻ là có giới hạn. Quay lại ví dụ phân tích log, một MapReduce job đơn lẻ có thể xác định số lượt xem trang (page views) cho mỗi URL, nhưng không thể tìm ra các URL phổ biến nhất, bởi vì việc đó đòi hỏi một vòng sắp xếp thứ hai.

Do đó, việc các MapReduce job được nối (chain) lại với nhau thành các workflow (quy trình làm việc) là rất phổ biến, sao cho đầu ra của một job trở thành đầu vào của job kế tiếp. Hadoop MapReduce framework không có bất kỳ sự hỗ trợ đặc biệt nào cho workflow, nên việc nối chuỗi này được thực hiện một cách ngầm định thông qua tên thư mục: job thứ nhất phải được cấu hình để ghi đầu ra của nó vào một thư mục được chỉ định trong HDFS, và job thứ hai phải được cấu hình để đọc chính tên thư mục đó làm đầu vào của nó. Theo quan điểm của MapReduce framework, chúng là hai job độc lập.

Vì vậy, các MapReduce job được nối chuỗi thì ít giống các pipeline của lệnh Unix (vốn chuyển đầu ra của một tiến trình trực tiếp làm đầu vào cho một tiến trình khác, chỉ dùng một bộ đệm (buffer) nhỏ trong bộ nhớ) mà giống hơn với một chuỗi các lệnh trong đó đầu ra của mỗi lệnh được ghi vào một tập tin tạm (temporary file), và lệnh kế tiếp đọc từ tập tin tạm đó. Thiết kế này có những ưu điểm và nhược điểm, mà chúng ta sẽ thảo luận ở "Materialization of Intermediate State" trên trang 419.

Đầu ra của một batch job (công việc theo lô) chỉ được coi là hợp lệ khi job đã hoàn tất thành công (MapReduce vứt bỏ đầu ra một phần (partial output) của một job bị thất bại). Do đó, một job trong một workflow chỉ có thể bắt đầu khi các job trước đó — tức là các job tạo ra các thư mục đầu vào của nó — đã hoàn tất thành công. Để xử lý những sự phụ thuộc (dependency) này giữa các lần thực thi job, nhiều workflow scheduler (bộ lập lịch quy trình làm việc) khác nhau cho Hadoop đã được phát triển, bao gồm Oozie, Azkaban, Luigi, Airflow, và Pinball [28].

Các scheduler này cũng có các tính năng quản lý hữu ích khi duy trì một bộ sưu tập lớn các batch job. Các workflow gồm 50 đến 100 MapReduce job là chuyện thường gặp khi xây dựng các hệ thống gợi ý (recommendation systems) [29], và trong một tổ chức lớn, nhiều nhóm khác nhau có thể đang chạy nhiều job khác nhau mà cùng đọc đầu ra của nhau. Sự hỗ trợ của công cụ là quan trọng để quản lý những luồng dữ liệu phức tạp như vậy.

Nhiều công cụ ở cấp cao hơn (higher-level tools) dành cho Hadoop, chẳng hạn như Pig [30], Hive [31], Cascading [32], Crunch [33], và FlumeJava [34], cũng thiết lập các workflow gồm nhiều MapReduce stage được tự động kết nối (wire) lại với nhau một cách thích hợp.

---

**Chú thích cuối trang:**

iii. Trừ khi dùng một công cụ riêng biệt, chẳng hạn như netcat hoặc curl. Unix khởi đầu với việc cố gắng biểu diễn mọi thứ dưới dạng tập tin, nhưng BSD sockets API đã đi lệch khỏi quy ước đó [17]. Các hệ điều hành nghiên cứu Plan 9 và Inferno nhất quán hơn trong việc sử dụng tập tin của chúng: chúng biểu diễn một kết nối TCP dưới dạng một tập tin trong `/net/tcp` [18].

iv. Một điểm khác biệt là với HDFS, các tác vụ tính toán có thể được lập lịch để chạy trên chính cái máy đang lưu một bản sao của một tập tin cụ thể, trong khi các object store thường giữ phần lưu trữ và phần tính toán tách biệt nhau. Việc đọc từ một ổ đĩa cục bộ có lợi thế về hiệu năng (performance) nếu băng thông mạng (network bandwidth) là một điểm nghẽn (bottleneck). Tuy nhiên hãy lưu ý rằng nếu dùng erasure coding, lợi thế về tính cục bộ (locality) sẽ mất đi, bởi vì dữ liệu từ nhiều máy phải được kết hợp lại với nhau để tái tạo lại tập tin gốc [20].
## Reduce-Side Joins và Grouping (Join và gom nhóm phía reducer)

Chúng ta đã bàn về join (phép nối) trong Chương 2 trong bối cảnh data model (mô hình dữ liệu) và query language (ngôn ngữ truy vấn), nhưng chưa đi sâu vào việc join thực ra được hiện thực như thế nào. Đã đến lúc nối lại mạch chuyện đó.

Trong nhiều dataset (tập dữ liệu), một bản ghi thường có liên kết với một bản ghi khác là chuyện phổ biến: một foreign key (khóa ngoại) trong relational model (mô hình quan hệ), một document reference (tham chiếu tài liệu) trong document model (mô hình tài liệu), hoặc một edge (cạnh) trong graph model (mô hình đồ thị). Một join là cần thiết bất cứ khi nào bạn có đoạn code nào đó cần truy cập các bản ghi ở cả hai phía của liên kết đó (cả bản ghi giữ tham chiếu lẫn bản ghi được tham chiếu tới). Như đã bàn trong Chương 2, denormalization (phi chuẩn hóa) có thể giảm nhu cầu join nhưng nhìn chung không loại bỏ hoàn toàn được.[^v]

Trong một database, nếu bạn thực thi một truy vấn chỉ liên quan tới một số ít bản ghi, database thường sẽ dùng một index (chỉ mục) để nhanh chóng định vị các bản ghi cần quan tâm (xem Chương 3). Nếu truy vấn có join, nó có thể cần nhiều lần tra cứu index. Tuy nhiên, MapReduce không có khái niệm về index — ít nhất là không theo nghĩa thông thường.

Khi một MapReduce job được cho một tập tệp làm input, nó đọc toàn bộ nội dung của tất cả các tệp đó; một database sẽ gọi thao tác này là full table scan (quét toàn bảng). Nếu bạn chỉ muốn đọc một số ít bản ghi, full table scan đắt đỏ một cách quá đáng so với một lần index lookup (tra cứu index). Tuy nhiên, trong các analytic query (truy vấn phân tích) (xem "Transaction Processing or Analytics?" ở trang 90) thì việc muốn tính các aggregate (giá trị tổng hợp) trên một số lượng lớn bản ghi là chuyện phổ biến. Trong trường hợp này, quét toàn bộ input có thể là một việc khá hợp lý để làm, đặc biệt nếu bạn có thể song song hóa (parallelize) việc xử lý trên nhiều máy.

[^v]: Các join mà chúng ta nói tới trong cuốn sách này nhìn chung là equi-join, loại join phổ biến nhất, trong đó một bản ghi được liên kết với các bản ghi khác có giá trị giống hệt ở một trường cụ thể (chẳng hạn như một ID). Một số database hỗ trợ các loại join tổng quát hơn, ví dụ dùng toán tử nhỏ-hơn (less-than) thay vì toán tử bằng (equality), nhưng chúng ta không có chỗ để bàn về chúng ở đây.

Khi chúng ta nói về join trong bối cảnh batch processing (xử lý theo lô), chúng ta muốn nói tới việc phân giải tất cả các lần xuất hiện của một liên kết nào đó bên trong một dataset. Ví dụ, ta giả định rằng một job đang xử lý dữ liệu cho tất cả người dùng cùng một lúc, chứ không chỉ đơn thuần tra cứu dữ liệu cho một người dùng cụ thể nào đó (việc này sẽ được làm hiệu quả hơn nhiều với một index).

### Ví dụ: phân tích các sự kiện hoạt động của người dùng (analysis of user activity events)

Một ví dụ tiêu biểu về join trong một batch job được minh họa ở Hình 10-2. Bên trái là một log (nhật ký) các sự kiện mô tả những việc mà người dùng đã đăng nhập làm trên một website (gọi là activity event hay clickstream data — dữ liệu luồng nhấp chuột), và bên phải là một database người dùng. Bạn có thể nghĩ về ví dụ này như một phần của star schema (lược đồ hình sao) (xem "Stars and Snowflakes: Schemas for Analytics" ở trang 93): log các sự kiện là fact table (bảng dữ kiện), còn database người dùng là một trong các dimension (chiều).

_(Hình 10-2: Một phép join giữa một log các sự kiện hoạt động của người dùng và một database các hồ sơ người dùng.)_

Một tác vụ phân tích có thể cần tương quan hoạt động của người dùng với thông tin hồ sơ người dùng: ví dụ, nếu hồ sơ chứa tuổi hoặc ngày sinh của người dùng, hệ thống có thể xác định những trang nào phổ biến nhất với những nhóm tuổi nào. Tuy nhiên, các activity event chỉ chứa user ID, chứ không chứa toàn bộ thông tin hồ sơ người dùng. Nhúng thông tin hồ sơ đó vào trong từng activity event một nhiều khả năng sẽ quá lãng phí. Do đó, các activity event cần được join với database hồ sơ người dùng.

Cách hiện thực join này đơn giản nhất là duyệt qua các activity event lần lượt từng cái một và truy vấn database người dùng (trên một server từ xa) cho mỗi user ID mà nó gặp. Điều này khả thi, nhưng nhiều khả năng sẽ chịu hiệu năng rất kém: throughput (thông lượng) xử lý sẽ bị giới hạn bởi round-trip time (thời gian khứ hồi) tới server database, hiệu quả của một local cache (bộ nhớ đệm cục bộ) sẽ phụ thuộc rất nhiều vào cách phân bố dữ liệu, và việc chạy một số lượng lớn truy vấn song song có thể dễ dàng làm quá tải database [35].

> _**Giải thích:** Hãy hình dung bạn có một quyển sổ ghi 10 triệu lượt người dùng truy cập trang web, và một danh bạ riêng ghi tuổi của từng người. Cách "ngây thơ" là cứ đọc từng dòng truy cập, rồi mỗi lần lại chạy đi tra danh bạ ở phòng bên cạnh (server từ xa) để biết tuổi người đó. Mỗi lần chạy đi-chạy về tốn thời gian (round-trip), và nếu cả trăm người cùng tra cứu một lúc thì người giữ danh bạ (database) sẽ bị "ngộp". Đây là lý do cách làm này chậm và dễ làm sập database._

Để đạt throughput tốt trong một batch process, phép tính phải (càng nhiều càng tốt) cục bộ trên một máy. Thực hiện các yêu cầu random-access (truy cập ngẫu nhiên) qua mạng cho mỗi bản ghi bạn muốn xử lý là quá chậm. Hơn nữa, truy vấn một database từ xa sẽ đồng nghĩa với việc batch job trở nên nondeterministic (không tất định), bởi vì dữ liệu trong database từ xa có thể thay đổi.

Vì vậy, một cách tiếp cận tốt hơn sẽ là lấy một bản sao của database người dùng (ví dụ, được trích xuất từ một bản backup database bằng một quy trình ETL — xem "Data Warehousing" ở trang 91) và đặt nó vào cùng một distributed filesystem (hệ thống tệp phân tán) với log các sự kiện hoạt động của người dùng. Khi đó bạn sẽ có database người dùng trong một tập tệp trong HDFS và các bản ghi hoạt động của người dùng trong một tập tệp khác, và có thể dùng MapReduce để mang tất cả các bản ghi liên quan về cùng một chỗ rồi xử lý chúng một cách hiệu quả.

### Sort-merge join (Join kiểu trộn-sau-sắp-xếp)

Hãy nhớ lại rằng mục đích của mapper là trích ra một key (khóa) và một value (giá trị) từ mỗi bản ghi input. Trong trường hợp của Hình 10-2, key này sẽ là user ID: một tập mapper sẽ duyệt qua các activity event (trích user ID làm key và activity event làm value), trong khi một tập mapper khác sẽ duyệt qua database người dùng (trích user ID làm key và ngày sinh của người dùng làm value). Quá trình này được minh họa ở Hình 10-3.

_(Hình 10-3: Một reduce-side sort-merge join theo user ID. Nếu các dataset input được partition (phân mảnh) thành nhiều tệp, mỗi tệp có thể được xử lý song song bởi nhiều mapper.)_

Khi framework MapReduce phân mảnh (partition) output của mapper theo key rồi sắp xếp (sort) các cặp key-value, hiệu ứng đạt được là tất cả các activity event và bản ghi người dùng có cùng user ID trở nên nằm kề nhau trong input của reducer. MapReduce job thậm chí có thể sắp đặt các bản ghi sao cho chúng được sắp xếp theo thứ tự mà reducer luôn thấy bản ghi từ database người dùng trước, theo sau là các activity event theo thứ tự timestamp (dấu thời gian) — kỹ thuật này được gọi là secondary sort (sắp xếp thứ cấp) [26].

Khi đó reducer có thể thực hiện logic join thực sự một cách dễ dàng: hàm reducer được gọi một lần cho mỗi user ID, và nhờ secondary sort, value đầu tiên được kỳ vọng là bản ghi ngày-sinh từ database người dùng. Reducer lưu ngày sinh vào một biến cục bộ rồi lặp qua các activity event có cùng user ID, xuất ra các cặp viewed-url (url-đã-xem) và viewer-age-in-years (tuổi-người-xem-theo-năm). Các MapReduce job tiếp theo khi đó có thể tính phân bố tuổi người xem cho mỗi URL, rồi gom cụm (cluster) theo nhóm tuổi.

Vì reducer xử lý tất cả các bản ghi cho một user ID cụ thể trong một lần chạy, nó chỉ cần giữ một bản ghi người dùng trong bộ nhớ tại bất kỳ thời điểm nào, và nó không bao giờ cần thực hiện bất kỳ yêu cầu nào qua mạng. Thuật toán này được gọi là sort-merge join, bởi vì output của mapper được sắp xếp theo key, và các reducer sau đó trộn (merge) lại với nhau các danh sách bản ghi đã được sắp xếp từ cả hai phía của join.

### Mang dữ liệu liên quan về cùng một chỗ (Bringing related data together in the same place)

Trong một sort-merge join, các mapper và quá trình sắp xếp đảm bảo rằng tất cả dữ liệu cần thiết để thực hiện thao tác join cho một user ID cụ thể được mang về cùng một chỗ: một lần gọi duy nhất tới reducer. Đã xếp sẵn tất cả dữ liệu cần thiết từ trước, reducer có thể là một đoạn code khá đơn giản, đơn luồng (single-threaded), có thể "nhai" qua các bản ghi với throughput cao và chi phí bộ nhớ thấp.

Một cách nhìn về kiến trúc này là các mapper "gửi thông điệp" (send messages) tới các reducer. Khi một mapper phát ra (emit) một cặp key-value, key đóng vai trò như địa chỉ đích mà value cần được giao tới. Mặc dù key chỉ là một chuỗi tùy ý (không phải một địa chỉ mạng thực sự như địa chỉ IP và số cổng), nó hành xử như một địa chỉ: tất cả các cặp key-value có cùng key sẽ được giao tới cùng một đích (một lần gọi reducer).

> _**Giải thích:** Hãy tưởng tượng mỗi cặp key-value như một bưu kiện. "Key" giống như mã bưu chính ghi trên kiện hàng: bản thân nó chỉ là một dãy ký tự, nhưng hệ thống bưu điện (MapReduce) bảo đảm mọi kiện có cùng mã bưu chính đều được đưa về cùng một bưu cục (cùng một reducer). Lập trình viên chỉ cần "dán nhãn" đúng key, còn việc vận chuyển dữ liệu qua mạng tới đúng máy là do MapReduce lo._

Việc dùng programming model (mô hình lập trình) MapReduce đã tách bạch khía cạnh giao tiếp mạng vật lý của phép tính (đưa dữ liệu tới đúng máy) khỏi application logic (logic ứng dụng) (xử lý dữ liệu một khi bạn đã có nó). Sự tách bạch này tương phản với cách dùng database điển hình, nơi mà một yêu cầu lấy dữ liệu từ database thường xảy ra ở đâu đó sâu bên trong một đoạn application code [36]. Vì MapReduce lo toàn bộ phần giao tiếp mạng, nó cũng che chắn cho application code khỏi phải lo lắng về các partial failure (lỗi cục bộ), chẳng hạn như sự cố sập của một node khác: MapReduce thử lại (retry) các task thất bại một cách trong suốt (transparently) mà không ảnh hưởng tới application logic.

### GROUP BY

Bên cạnh join, một cách dùng phổ biến khác của mẫu hình "mang dữ liệu liên quan về cùng một chỗ" là gom nhóm (grouping) các bản ghi theo một key nào đó (như trong mệnh đề GROUP BY trong SQL). Tất cả các bản ghi có cùng key tạo thành một nhóm, và bước tiếp theo thường là thực hiện một dạng aggregation (tổng hợp) nào đó bên trong mỗi nhóm — ví dụ:

- Đếm số lượng bản ghi trong mỗi nhóm (như trong ví dụ đếm lượt xem trang của chúng ta, mà bạn sẽ biểu diễn bằng một phép aggregation `COUNT(*)` trong SQL)
- Cộng dồn các giá trị trong một trường cụ thể nào đó (`SUM(fieldname)`) trong SQL
- Chọn ra top k bản ghi theo một hàm xếp hạng (ranking function) nào đó

Cách đơn giản nhất để hiện thực một thao tác grouping như vậy với MapReduce là thiết lập các mapper sao cho các cặp key-value mà chúng tạo ra dùng grouping key (khóa gom nhóm) mong muốn. Quá trình partition và sort khi đó sẽ mang tất cả các bản ghi có cùng key về cùng một reducer. Vì vậy, grouping và join trông khá giống nhau khi được hiện thực trên nền MapReduce.

Một cách dùng phổ biến khác cho grouping là tập hợp lại tất cả các activity event cho một phiên (session) người dùng cụ thể, nhằm tìm ra chuỗi hành động mà người dùng đã thực hiện — một quá trình gọi là sessionization (phân phiên) [37]. Ví dụ, phân tích như vậy có thể được dùng để tìm hiểu xem những người dùng được cho xem một phiên bản mới của website có nhiều khả năng mua hàng hơn so với những người được cho xem phiên bản cũ hay không (A/B testing — kiểm thử A/B), hoặc để tính xem một hoạt động marketing nào đó có đáng đồng tiền bát gạo hay không.

Nếu bạn có nhiều web server xử lý các yêu cầu của người dùng, các activity event cho một người dùng cụ thể nhiều khả năng nằm rải rác trên các tệp log của nhiều server khác nhau. Bạn có thể hiện thực sessionization bằng cách dùng một session cookie, user ID, hoặc một định danh tương tự làm grouping key và mang tất cả các activity event của một người dùng cụ thể về cùng một chỗ, đồng thời phân tán các sự kiện của những người dùng khác nhau trên các partition khác nhau.

### Xử lý skew (Handling skew)

Mẫu hình "mang tất cả các bản ghi có cùng key về cùng một chỗ" bị phá sản nếu có một lượng dữ liệu rất lớn liên quan tới một key duy nhất. Ví dụ, trong một mạng xã hội, hầu hết người dùng có thể được kết nối với vài trăm người, nhưng một số ít người nổi tiếng có thể có hàng triệu người theo dõi. Những bản ghi database hoạt động một cách không cân xứng như vậy được gọi là linchpin object (đối tượng chốt) [38] hoặc hot key (khóa nóng).

Việc thu thập tất cả hoạt động liên quan tới một người nổi tiếng (ví dụ, các phản hồi cho một thứ gì đó họ đăng) trong một reducer duy nhất có thể dẫn tới skew (lệch tải) đáng kể (còn gọi là hot spot — điểm nóng) — tức là một reducer phải xử lý nhiều bản ghi hơn hẳn các reducer khác (xem "Skewed Workloads and Relieving Hot Spots" ở trang 205). Vì một MapReduce job chỉ hoàn tất khi tất cả các mapper và reducer của nó đã hoàn tất, bất kỳ job tiếp theo nào cũng phải đợi reducer chậm nhất hoàn tất trước khi chúng có thể bắt đầu.

> _**Giải thích:** "Skew" giống như khi cả lớp chia nhau chấm bài thi: phần lớn người chỉ phải chấm vài chục bài, nhưng một người xui xẻo lại nhận đúng xấp bài khổng lồ (hot key của một ngôi sao có hàng triệu follower). Cả lớp đã chấm xong từ lâu nhưng vẫn phải ngồi đợi người đó chấm nốt — toàn bộ job bị "treo" bởi reducer chậm nhất._

Nếu một input của join có hot key, có một vài thuật toán bạn có thể dùng để bù trừ. Ví dụ, phương pháp skewed join trong Pig đầu tiên chạy một sampling job (job lấy mẫu) để xác định những key nào là hot [39]. Khi thực hiện join thực sự, các mapper gửi bất kỳ bản ghi nào liên quan tới một hot key tới một trong vài reducer, được chọn ngẫu nhiên (trái ngược với MapReduce thông thường, vốn chọn reducer một cách tất định dựa trên một hash của key). Đối với input còn lại của join, các bản ghi liên quan tới hot key cần được replicate (sao chép) tới tất cả các reducer đang xử lý key đó [40].

Kỹ thuật này trải đều công việc xử lý hot key ra trên vài reducer, cho phép nó được song song hóa tốt hơn, với cái giá là phải replicate input còn lại của join tới nhiều reducer. Phương pháp sharded join trong Crunch thì tương tự, nhưng đòi hỏi các hot key phải được chỉ định một cách tường minh thay vì dùng một sampling job. Kỹ thuật này cũng rất giống với một kỹ thuật mà chúng ta đã bàn trong "Skewed Workloads and Relieving Hot Spots" ở trang 205, dùng sự ngẫu nhiên hóa (randomization) để giảm nhẹ hot spot trong một database được partition.

Tối ưu hóa skewed join của Hive có một cách tiếp cận khác. Nó đòi hỏi các hot key phải được chỉ định một cách tường minh trong table metadata (siêu dữ liệu của bảng), và nó lưu các bản ghi liên quan tới các key đó trong các tệp tách biệt với phần còn lại. Khi thực hiện một join trên bảng đó, nó dùng một map-side join (xem mục tiếp theo) cho các hot key.

Khi gom nhóm các bản ghi theo một hot key và tổng hợp chúng, bạn có thể thực hiện việc gom nhóm theo hai giai đoạn (stage). Giai đoạn MapReduce thứ nhất gửi các bản ghi tới một reducer ngẫu nhiên, sao cho mỗi reducer thực hiện việc gom nhóm trên một tập con các bản ghi của hot key và xuất ra một giá trị đã tổng hợp gọn gàng hơn cho mỗi key. MapReduce job thứ hai khi đó kết hợp các giá trị từ tất cả các reducer giai đoạn-một thành một giá trị duy nhất cho mỗi key.

---

[^v]: Các join mà chúng ta nói tới trong cuốn sách này nhìn chung là equi-join, loại join phổ biến nhất, trong đó một bản ghi được liên kết với các bản ghi khác có giá trị giống hệt ở một trường cụ thể (chẳng hạn như một ID). Một số database hỗ trợ các loại join tổng quát hơn, ví dụ dùng toán tử nhỏ-hơn (less-than) thay vì toán tử bằng (equality), nhưng chúng ta không có chỗ để bàn về chúng ở đây.
## Map-Side Joins (join phía map)

Các thuật toán join được mô tả trong mục trước thực hiện logic join thực sự ở các reducer, và do đó được gọi là reduce-side joins (join phía reduce). Các mapper đóng vai trò chuẩn bị dữ liệu đầu vào: trích xuất key và value từ mỗi bản ghi đầu vào, gán các cặp key-value vào một reducer partition, và sắp xếp theo key.

Cách tiếp cận reduce-side có ưu điểm là bạn không cần đưa ra bất kỳ giả định nào về dữ liệu đầu vào: bất kể thuộc tính và cấu trúc của nó như thế nào, các mapper đều có thể chuẩn bị dữ liệu sẵn sàng cho việc join. Tuy nhiên, nhược điểm là toàn bộ việc sắp xếp (sorting), sao chép sang các reducer, và việc trộn (merging) các đầu vào của reducer có thể khá tốn kém. Tùy thuộc vào các bộ nhớ đệm (memory buffers) sẵn có, dữ liệu có thể bị ghi xuống disk nhiều lần khi nó đi qua các giai đoạn của MapReduce [37].

Mặt khác, nếu bạn có thể đưa ra một số giả định nhất định về dữ liệu đầu vào của mình, thì có thể làm cho các join nhanh hơn bằng cách sử dụng cái gọi là map-side join (join phía map). Cách tiếp cận này sử dụng một MapReduce job được cắt giảm, trong đó không có reducer và không có sorting. Thay vào đó, mỗi mapper chỉ đơn giản đọc một file block đầu vào từ distributed filesystem và ghi ra một file đầu ra vào filesystem—chỉ vậy thôi.

### Broadcast hash joins

Cách đơn giản nhất để thực hiện một map-side join áp dụng cho trường hợp một dataset lớn được join với một dataset nhỏ. Cụ thể, dataset nhỏ cần phải đủ nhỏ để có thể được nạp toàn bộ vào bộ nhớ trong mỗi mapper.

Ví dụ, hãy hình dung trong trường hợp của Figure 10-2 rằng cơ sở dữ liệu người dùng (user database) đủ nhỏ để vừa trong bộ nhớ. Trong trường hợp này, khi một mapper khởi động, trước tiên nó có thể đọc user database từ distributed filesystem vào một in-memory hash table (bảng băm trong bộ nhớ). Khi việc này hoàn tất, mapper có thể quét qua các sự kiện hoạt động của người dùng (user activity events) và chỉ đơn giản tra cứu user ID của mỗi sự kiện trong hash table.[^vi]

Vẫn có thể có nhiều map task: mỗi task cho một file block của đầu vào lớn của join (trong ví dụ của Figure 10-2, các activity events là đầu vào lớn). Mỗi mapper này nạp toàn bộ đầu vào nhỏ vào bộ nhớ.

Thuật toán đơn giản nhưng hiệu quả này được gọi là broadcast hash join: từ broadcast (phát quảng bá) phản ánh thực tế rằng mỗi mapper xử lý một partition của đầu vào lớn đều đọc toàn bộ đầu vào nhỏ (vì vậy đầu vào nhỏ thực chất được "broadcast" tới tất cả các partition của đầu vào lớn), và từ hash phản ánh việc nó sử dụng một hash table. Phương pháp join này được hỗ trợ bởi Pig (dưới tên "replicated join"), Hive ("MapJoin"), Cascading, và Crunch. Nó cũng được sử dụng trong các query engine của data warehouse như Impala [41].

Thay vì nạp đầu vào join nhỏ vào một in-memory hash table, một giải pháp thay thế là lưu đầu vào join nhỏ trong một read-only index (chỉ mục chỉ đọc) trên local disk [42]. Các phần thường xuyên được dùng của index này sẽ nằm lại trong page cache của hệ điều hành, nên cách tiếp cận này có thể cung cấp các lần tra cứu truy cập ngẫu nhiên (random-access lookups) nhanh gần như một in-memory hash table, mà không thực sự đòi hỏi dataset phải vừa trong bộ nhớ.

> _**Giải thích:** Hãy hình dung bạn đang chấm điểm hàng triệu bài thi (đầu vào lớn — activity events), và bạn cần đối chiếu với một danh sách học sinh nhỏ (đầu vào nhỏ — user database). Thay vì sắp xếp cả hai chồng giấy khổng lồ rồi ghép lại (reduce-side join, tốn công), bạn photo danh sách học sinh nhỏ ra nhiều bản và phát ("broadcast") cho mỗi người chấm thi. Mỗi người chấm cứ cầm bản photo đó tra cứu ngay tại chỗ — không cần sắp xếp gì cả. Đó chính là broadcast hash join._

### Partitioned hash joins

Nếu các đầu vào của map-side join được partition theo cùng một cách, thì cách tiếp cận hash join có thể được áp dụng cho mỗi partition một cách độc lập. Trong trường hợp của Figure 10-2, bạn có thể sắp xếp để các activity events và user database mỗi cái được partition dựa trên chữ số thập phân cuối cùng của user ID (vậy nên có 10 partition ở mỗi bên). Ví dụ, mapper 3 trước tiên nạp tất cả người dùng có ID kết thúc bằng 3 vào một hash table, rồi sau đó quét qua tất cả các activity events cho mỗi người dùng có ID kết thúc bằng 3.

Nếu việc partition được thực hiện đúng, bạn có thể chắc chắn rằng tất cả các bản ghi mà bạn có thể muốn join đều nằm trong cùng một partition được đánh số như nhau, và do đó mỗi mapper chỉ cần đọc một partition từ mỗi dataset đầu vào là đủ. Điều này có ưu điểm là mỗi mapper có thể nạp một lượng dữ liệu nhỏ hơn vào hash table của nó.

> _**Giải thích:** Quay lại ví dụ chấm thi: nếu cả chồng bài thi lẫn danh sách học sinh đều đã được chia sẵn thành 10 ngăn theo chữ số cuối của mã số (partitioned cùng cách), thì người chấm phụ trách ngăn số 3 chỉ cần cầm danh sách học sinh của ngăn 3 (chứ không phải toàn bộ danh sách). Mỗi người chỉ ôm một phần nhỏ thay vì cả danh sách — đỡ tốn bộ nhớ hơn broadcast hash join._

Cách tiếp cận này chỉ hoạt động nếu cả hai đầu vào của join có cùng số lượng partition, với các bản ghi được gán vào các partition dựa trên cùng một key và cùng một hash function. Nếu các đầu vào được tạo ra bởi các MapReduce job trước đó vốn đã thực hiện việc nhóm (grouping) này, thì đây có thể là một giả định hợp lý để đưa ra.

Partitioned hash joins được biết đến với tên gọi bucketed map joins trong Hive [37].

### Map-side merge joins

Một biến thể khác của map-side join áp dụng nếu các dataset đầu vào không chỉ được partition theo cùng một cách, mà còn được sắp xếp (sorted) dựa trên cùng một key. Trong trường hợp này, việc các đầu vào có đủ nhỏ để vừa trong bộ nhớ hay không không còn quan trọng, bởi vì một mapper có thể thực hiện chính thao tác trộn (merging) mà thông thường sẽ được thực hiện bởi một reducer: đọc cả hai file đầu vào một cách tăng dần (incrementally), theo thứ tự key tăng dần, và khớp các bản ghi có cùng key.

Nếu một map-side merge join là khả thi, điều đó có lẽ có nghĩa là các MapReduce job trước đó đã đưa các dataset đầu vào vào dạng được partition và sorted này ngay từ đầu. Về nguyên tắc, join này lẽ ra đã có thể được thực hiện trong giai đoạn reduce của job trước đó. Tuy nhiên, vẫn có thể thích hợp để thực hiện merge join trong một map-only job (job chỉ có map) riêng biệt, ví dụ nếu các dataset đã được partition và sorted còn cần thiết cho những mục đích khác ngoài việc join cụ thể này.

### MapReduce workflows với map-side joins

Khi đầu ra của một MapReduce join được tiêu thụ bởi các job ở phía sau (downstream jobs), lựa chọn giữa map-side hay reduce-side join sẽ ảnh hưởng đến cấu trúc của đầu ra. Đầu ra của một reduce-side join được partition và sorted theo join key, trong khi đầu ra của một map-side join được partition và sorted theo cùng cách như đầu vào lớn (vì một map task được khởi động cho mỗi file block của đầu vào lớn của join, bất kể là dùng partitioned join hay broadcast join).

Như đã thảo luận, map-side joins cũng đưa ra nhiều giả định hơn về kích thước, việc sorting, và việc partitioning của các dataset đầu vào của chúng. Việc nắm được bố cục vật lý (physical layout) của các dataset trong distributed filesystem trở nên quan trọng khi tối ưu hóa các chiến lược join: chỉ biết định dạng mã hóa (encoding format) và tên của thư mục nơi dữ liệu được lưu trữ là chưa đủ; bạn còn phải biết số lượng partition và các key mà dữ liệu được partition và sorted theo đó.

Trong hệ sinh thái Hadoop, loại metadata này về việc partitioning của các dataset thường được duy trì trong HCatalog và Hive metastore [37].

[^vi]: Ví dụ này giả định rằng có đúng một mục (entry) cho mỗi key trong hash table, điều này có lẽ đúng với một user database (một user ID xác định duy nhất một người dùng). Nói chung, hash table có thể cần chứa nhiều mục có cùng một key, và toán tử join sẽ xuất ra tất cả các kết quả khớp cho một key.
## Đầu ra của các Batch Workflow (The Output of Batch Workflows)

Chúng ta đã nói khá nhiều về các thuật toán khác nhau để hiện thực workflow gồm nhiều MapReduce job, nhưng lại bỏ qua một câu hỏi quan trọng: kết quả của tất cả quá trình xử lý đó là gì, sau khi nó hoàn tất? Tại sao ngay từ đầu chúng ta lại chạy tất cả các job này?

Trong trường hợp các database query (truy vấn cơ sở dữ liệu), chúng ta đã phân biệt mục đích transaction processing (xử lý giao dịch — OLTP) với mục đích analytic (phân tích) (xem mục "Transaction Processing or Analytics?" ở trang 90). Chúng ta đã thấy rằng các OLTP query nói chung tra cứu một số lượng nhỏ bản ghi theo key, dùng index, để trình bày chúng cho người dùng (ví dụ, trên một trang web). Mặt khác, các analytic query thường quét qua một số lượng lớn bản ghi, thực hiện grouping (gom nhóm) và aggregation (tính toán tổng hợp), và đầu ra thường có dạng một báo cáo (report): một biểu đồ cho thấy sự thay đổi của một metric (chỉ số) theo thời gian, hoặc top 10 mục theo một cách xếp hạng nào đó, hoặc một bảng phân tách một đại lượng nào đó thành các nhóm con. Người tiêu thụ báo cáo như vậy thường là một analyst (nhà phân tích) hoặc một manager (quản lý) cần đưa ra các quyết định kinh doanh.

Vậy batch processing (xử lý theo lô) nằm ở đâu trong bức tranh này? Nó không phải là transaction processing, cũng không phải là analytics. Nó gần với analytics hơn, ở chỗ một batch process thường quét qua những phần lớn của tập dữ liệu đầu vào. Tuy nhiên, một workflow gồm nhiều MapReduce job không giống như một SQL query dùng cho mục đích analytic (xem mục "Comparing Hadoop to Distributed Databases" ở trang 414). Đầu ra của một batch process thường không phải là một báo cáo, mà là một loại cấu trúc nào đó khác.

### Xây dựng search index (Building search indexes)

Việc Google sử dụng MapReduce ban đầu là để xây dựng các index cho công cụ tìm kiếm của họ, được hiện thực dưới dạng một workflow gồm 5 đến 10 MapReduce job [1]. Mặc dù sau đó Google đã chuyển khỏi việc dùng MapReduce cho mục đích này [43], nhưng việc nhìn MapReduce qua lăng kính xây dựng một search index (chỉ mục tìm kiếm) sẽ giúp ta hiểu nó hơn. (Ngay cả ngày nay, Hadoop MapReduce vẫn là một cách tốt để xây dựng các index cho Lucene/Solr [44].)

Chúng ta đã thấy sơ qua trong mục "Full-text search and fuzzy indexes" ở trang 88 về cách một full-text search index (chỉ mục tìm kiếm toàn văn) như Lucene hoạt động: nó là một file (term dictionary — từ điển thuật ngữ) trong đó bạn có thể tra cứu hiệu quả một từ khóa cụ thể và tìm được danh sách tất cả các document ID chứa từ khóa đó (postings list — danh sách postings). Đây là một góc nhìn rất đơn giản hóa về một search index — trong thực tế nó cần nhiều dữ liệu bổ sung khác nhau, để xếp hạng kết quả tìm kiếm theo độ liên quan, sửa lỗi chính tả, phân giải từ đồng nghĩa, v.v. — nhưng nguyên lý thì vẫn đúng.

Nếu bạn cần thực hiện full-text search trên một tập tài liệu cố định, thì một batch process là một cách rất hiệu quả để xây dựng các index: các mapper phân chia tập tài liệu theo nhu cầu, mỗi reducer xây dựng index cho partition (phân vùng) của mình, và các file index được ghi ra distributed filesystem (hệ thống tệp phân tán). Việc xây dựng các index được phân chia theo document như vậy (document-partitioned index) (xem mục "Partitioning and Secondary Indexes" ở trang 206) song song hóa rất tốt.

Vì việc truy vấn một search index theo từ khóa là một thao tác chỉ đọc (read-only), nên các file index này là bất biến (immutable) sau khi chúng đã được tạo ra.

Nếu tập tài liệu được lập index thay đổi, một lựa chọn là định kỳ chạy lại toàn bộ indexing workflow cho toàn bộ tập tài liệu, và thay thế toàn bộ các file index trước đó bằng các file index mới khi nó hoàn tất. Cách tiếp cận này có thể tốn kém về mặt tính toán nếu chỉ có một số lượng nhỏ tài liệu thay đổi, nhưng nó có ưu điểm là quá trình lập index rất dễ suy luận: tài liệu vào, index ra.

Một cách khác, có thể xây dựng các index một cách tăng dần (incrementally). Như đã thảo luận trong Chương 3, nếu bạn muốn thêm, xóa, hoặc cập nhật tài liệu trong một index, Lucene ghi ra các file segment mới và bất đồng bộ (asynchronously) merge cùng compact (gộp và nén) các file segment ở chế độ nền. Chúng ta sẽ thấy thêm về kiểu xử lý tăng dần (incremental processing) như vậy trong Chương 11.

### Key-value store làm đầu ra của batch process (Key-value stores as batch process output)

Search index chỉ là một ví dụ về những đầu ra khả dĩ của một batch processing workflow. Một công dụng phổ biến khác của batch processing là xây dựng các hệ thống machine learning (học máy) như các classifier (bộ phân loại) (ví dụ: bộ lọc spam, phát hiện bất thường, nhận dạng hình ảnh) và các recommendation system (hệ thống gợi ý) (ví dụ: những người bạn có thể biết, những sản phẩm bạn có thể quan tâm, hoặc các tìm kiếm liên quan [29]).

Đầu ra của những batch job đó thường là một loại database nào đó: ví dụ, một database có thể được truy vấn theo user ID để lấy ra những người bạn được gợi ý cho người dùng đó, hoặc một database có thể được truy vấn theo product ID để lấy danh sách các sản phẩm liên quan [45]. Những database này cần được truy vấn từ web application (ứng dụng web) xử lý các yêu cầu của người dùng, mà ứng dụng này thường tách biệt với hạ tầng Hadoop. Vậy làm thế nào để đầu ra từ batch process quay trở lại được vào một database nơi web application có thể truy vấn nó?

Lựa chọn hiển nhiên nhất có lẽ là dùng client library (thư viện client) cho database ưa thích của bạn ngay bên trong một mapper hoặc reducer, và ghi từ batch job trực tiếp vào database server, mỗi lần một bản ghi. Cách này sẽ hoạt động được (giả sử các quy tắc firewall của bạn cho phép truy cập trực tiếp từ môi trường Hadoop đến các production database), nhưng đó là một ý tưởng tồi vì vài lý do:

- Như đã thảo luận trước đây trong ngữ cảnh của join, việc tạo một network request cho từng bản ghi đơn lẻ chậm hơn nhiều bậc độ lớn (orders of magnitude) so với throughput (thông lượng) thông thường của một batch task. Ngay cả khi client library hỗ trợ batching (gom nhóm), hiệu năng có khả năng vẫn kém.

- Các MapReduce job thường chạy nhiều task song song. Nếu tất cả các mapper hoặc reducer đồng thời ghi vào cùng một output database, với tốc độ kỳ vọng của một batch process, thì database đó có thể dễ dàng bị quá tải, và hiệu năng của nó cho các truy vấn có khả năng bị ảnh hưởng. Điều này đến lượt nó có thể gây ra các vấn đề vận hành ở những phần khác của hệ thống [35].

- Thông thường, MapReduce cung cấp một bảo đảm sạch sẽ kiểu "tất-cả-hoặc-không-gì" (all-or-nothing) cho đầu ra của job: nếu một job thành công, kết quả là đầu ra của việc chạy mỗi task đúng một lần (exactly once), ngay cả khi một số task đã thất bại và phải được thử lại dọc đường; nếu toàn bộ job thất bại, không có đầu ra nào được tạo ra. Tuy nhiên, việc ghi vào một hệ thống bên ngoài từ bên trong một job tạo ra các side effect (tác dụng phụ) hiển thị được từ bên ngoài mà không thể che giấu theo cách này. Do đó, bạn phải lo lắng về việc kết quả từ các job hoàn thành dở dang bị các hệ thống khác nhìn thấy, cũng như sự phức tạp của các task attempt (lần thử task) của Hadoop và speculative execution (thực thi suy đoán).

> _**Giải thích:** Hãy tưởng tượng một dây chuyền sản xuất bánh, nơi cứ làm xong một chiếc bánh là bạn lại chạy ra cửa hàng đặt nó lên kệ ngay. Vấn đề là: (1) chạy ra cửa hàng từng cái một thì rất chậm so với việc gói cả khay; (2) nếu nhiều thợ cùng đổ bánh lên kệ một lúc, kệ hàng (database) bị "ngợp" và khách mua hàng (truy vấn) bị ảnh hưởng; (3) MapReduce hay chạy một task ở vài chỗ cùng lúc (speculative execution) hoặc thử lại task bị lỗi — nếu mỗi lần thử đều ghi ra ngoài, kệ hàng sẽ có những chiếc bánh thừa/lỗi mà bạn không thể thu hồi được, vì cửa hàng đã bày chúng ra cho khách thấy rồi. Cơ chế "exactly once" của MapReduce chỉ áp dụng cho đầu ra ghi vào filesystem của chính nó, không áp dụng được cho việc ghi sang hệ thống bên ngoài._

Một giải pháp tốt hơn nhiều là xây dựng một database hoàn toàn mới ngay bên trong batch job và ghi nó ra dưới dạng các file vào thư mục đầu ra của job trong distributed filesystem, giống hệt như các search index ở mục trước. Những file dữ liệu đó sau khi được ghi thì trở thành bất biến, và có thể được nạp hàng loạt (loaded in bulk) vào các server xử lý các truy vấn chỉ đọc. Nhiều key-value store khác nhau hỗ trợ việc xây dựng các file database trong MapReduce job, bao gồm Voldemort [46], Terrapin [47], ElephantDB [48], và HBase bulk loading [49].

Việc xây dựng các file database này là một cách dùng MapReduce tốt: dùng một mapper để trích xuất một key rồi sắp xếp theo key đó vốn đã là phần lớn công việc cần thiết để xây dựng một index. Vì hầu hết các key-value store này là chỉ đọc (các file chỉ có thể được ghi một lần bởi một batch job và sau đó là bất biến), nên các cấu trúc dữ liệu khá đơn giản. Ví dụ, chúng không cần một WAL (write-ahead log) (xem mục "Making B-trees reliable" ở trang 82).

Khi nạp dữ liệu vào Voldemort, server tiếp tục phục vụ các yêu cầu trên các file dữ liệu cũ trong khi các file dữ liệu mới đang được sao chép từ distributed filesystem sang đĩa cục bộ của server. Một khi việc sao chép hoàn tất, server chuyển đổi một cách nguyên tử (atomically) sang truy vấn trên các file mới. Nếu có bất kỳ điều gì sai sót trong quá trình này, nó có thể dễ dàng chuyển ngược lại các file cũ, vì chúng vẫn còn ở đó và bất biến [46].

### Triết lý về đầu ra của batch process (Philosophy of batch process outputs)

Triết lý Unix mà chúng ta đã thảo luận trước đó trong chương này (mục "The Unix Philosophy" ở trang 394) khuyến khích sự thử nghiệm bằng cách rất tường minh về dataflow (luồng dữ liệu): một chương trình đọc đầu vào của nó và ghi ra đầu ra của nó. Trong quá trình đó, đầu vào được giữ nguyên không đổi, mọi đầu ra trước đó được thay thế hoàn toàn bằng đầu ra mới, và không có side effect nào khác. Điều này có nghĩa là bạn có thể chạy lại một câu lệnh thường xuyên tùy thích, tinh chỉnh hoặc gỡ lỗi nó, mà không làm rối tung trạng thái của hệ thống.

Cách xử lý đầu ra từ các MapReduce job tuân theo cùng triết lý đó. Bằng cách coi các đầu vào là bất biến và tránh các side effect (chẳng hạn như ghi vào các database bên ngoài), các batch job không chỉ đạt được hiệu năng tốt mà còn trở nên dễ bảo trì hơn nhiều:

- Nếu bạn đưa một bug vào trong code và đầu ra bị sai hoặc bị hỏng, bạn chỉ cần roll back (quay lui) về một phiên bản code trước đó và chạy lại job, và đầu ra sẽ lại đúng. Hoặc, thậm chí đơn giản hơn, bạn có thể giữ đầu ra cũ trong một thư mục khác và chỉ cần chuyển ngược về nó. Các database có read-write transaction (giao dịch đọc-ghi) không có tính chất này: nếu bạn triển khai code lỗi ghi dữ liệu xấu vào database, thì việc roll back code sẽ không làm được gì để sửa dữ liệu trong database. (Ý tưởng về việc có thể phục hồi khỏi code lỗi đã được gọi là human fault tolerance — khả năng chịu lỗi do con người gây ra [50].)

- Như một hệ quả của sự dễ dàng roll back này, việc phát triển tính năng có thể tiến hành nhanh hơn so với trong một môi trường nơi sai lầm có thể đồng nghĩa với thiệt hại không thể đảo ngược. Nguyên tắc giảm thiểu tính bất khả nghịch (irreversibility) này có lợi cho phát triển phần mềm Agile [51].

- Nếu một map task hoặc reduce task thất bại, framework MapReduce tự động lên lịch lại nó và chạy lại nó trên cùng đầu vào. Nếu thất bại là do một bug trong code, nó sẽ tiếp tục crash và cuối cùng khiến job thất bại sau vài lần thử; nhưng nếu thất bại là do một vấn đề thoáng qua (transient), thì lỗi đó được dung thứ. Việc thử lại tự động này chỉ an toàn vì các đầu vào là bất biến và các đầu ra từ những task thất bại bị framework MapReduce loại bỏ.

- Cùng một tập file có thể được dùng làm đầu vào cho nhiều job khác nhau, bao gồm cả các monitoring job (job giám sát) tính toán các metric và đánh giá xem đầu ra của một job có những đặc tính như kỳ vọng hay không (ví dụ, bằng cách so sánh nó với đầu ra từ lần chạy trước và đo lường các chênh lệch).

- Giống như các công cụ Unix, các MapReduce job tách biệt logic khỏi phần "đấu nối" (wiring) (việc cấu hình các thư mục đầu vào và đầu ra), điều này tạo ra sự tách biệt mối quan tâm (separation of concerns) và cho phép khả năng tái sử dụng code: một nhóm có thể tập trung vào việc hiện thực một job làm tốt một việc, trong khi các nhóm khác có thể quyết định chạy job đó ở đâu và khi nào.

Ở những khía cạnh này, các nguyên tắc thiết kế đã hoạt động tốt với Unix dường như cũng đang hoạt động tốt với Hadoop — nhưng Unix và Hadoop cũng khác nhau ở một số điểm. Ví dụ, vì hầu hết các công cụ Unix giả định các file văn bản không có kiểu (untyped text files), nên chúng phải làm rất nhiều việc parse đầu vào (ví dụ phân tích log của chúng ta ở đầu chương đã dùng `{print $7}` để trích xuất URL). Trên Hadoop, một số trong những phép chuyển đổi cú pháp ít giá trị đó được loại bỏ bằng cách dùng các định dạng file có cấu trúc hơn: Avro (xem mục "Avro" ở trang 122) và Parquet (xem mục "Column-Oriented Storage" ở trang 95) thường được dùng, vì chúng cung cấp mã hóa dựa trên schema (schema-based encoding) hiệu quả và cho phép tiến hóa schema của chúng theo thời gian (xem Chương 4).
## So sánh Hadoop với các hệ cơ sở dữ liệu phân tán (Comparing Hadoop to Distributed Databases)

Như chúng ta đã thấy, Hadoop có phần nào giống một phiên bản phân tán của Unix, trong đó HDFS là filesystem (hệ thống tệp) và MapReduce là một cách hiện thực hơi kỳ quặc của tiến trình Unix (mà tình cờ luôn chạy tiện ích sort giữa pha map và pha reduce). Chúng ta đã thấy cách bạn có thể hiện thực nhiều phép join (phép nối) và grouping (phép gom nhóm) khác nhau dựa trên các nguyên thủy (primitive) này.

Khi bài báo về MapReduce [1] được công bố, theo một nghĩa nào đó nó hoàn toàn không mới mẻ. Tất cả các thuật toán xử lý và parallel join (nối song song) mà chúng ta đã bàn trong vài mục vừa qua đều đã được hiện thực trong cái gọi là các hệ cơ sở dữ liệu xử lý song song quy mô lớn (massively parallel processing — MPP) từ hơn một thập kỷ trước đó [3, 40]. Ví dụ, cỗ máy cơ sở dữ liệu Gamma, Teradata, và Tandem NonStop SQL là những hệ tiên phong trong lĩnh vực này [52].

Khác biệt lớn nhất là các MPP database tập trung vào việc thực thi song song (parallel execution) các truy vấn SQL phân tích (analytic SQL queries) trên một cụm (cluster) các máy, trong khi sự kết hợp giữa MapReduce và một distributed filesystem (hệ thống tệp phân tán) [19] cung cấp một thứ giống với một hệ điều hành đa dụng (general-purpose operating system) hơn nhiều, có thể chạy các chương trình tùy ý.

### Sự đa dạng của lưu trữ (Diversity of storage)

Các cơ sở dữ liệu yêu cầu bạn cấu trúc hóa dữ liệu theo một mô hình cụ thể (ví dụ: quan hệ — relational, hoặc tài liệu — documents), trong khi các tệp trong một distributed filesystem chỉ là các dãy byte (byte sequences), có thể được ghi bằng bất kỳ mô hình dữ liệu và cách mã hóa (encoding) nào. Chúng có thể là các tập hợp bản ghi cơ sở dữ liệu (database records), nhưng cũng có thể là văn bản, hình ảnh, video, số đo cảm biến (sensor readings), ma trận thưa (sparse matrices), vector đặc trưng (feature vectors), chuỗi gen (genome sequences), hay bất kỳ loại dữ liệu nào khác.

Nói thẳng ra, Hadoop đã mở ra khả năng đổ dữ liệu một cách bừa bãi vào HDFS, và chỉ tính sau về cách xử lý nó tiếp [53]. Ngược lại, các MPP database thường yêu cầu mô hình hóa dữ liệu và các mẫu truy vấn (query patterns) một cách cẩn thận từ trước khi nhập (import) dữ liệu vào định dạng lưu trữ độc quyền (proprietary storage format) của cơ sở dữ liệu.

Từ góc nhìn của một người theo chủ nghĩa thuần túy, có vẻ như việc mô hình hóa và nhập dữ liệu một cách cẩn thận này là điều đáng mong muốn, vì nó có nghĩa là người dùng cơ sở dữ liệu có dữ liệu chất lượng tốt hơn để làm việc. Tuy nhiên, trên thực tế, có vẻ như việc đơn giản là làm cho dữ liệu trở nên sẵn có một cách nhanh chóng — ngay cả khi nó ở định dạng thô (raw format) kỳ quặc, khó dùng — thường có giá trị hơn là cố gắng quyết định mô hình dữ liệu lý tưởng từ trước [54].

Ý tưởng này tương tự như một data warehouse (kho dữ liệu) (xem mục "Data Warehousing" ở trang 91): đơn giản việc đưa dữ liệu từ nhiều bộ phận khác nhau của một tổ chức lớn về cùng một nơi là điều có giá trị, vì nó cho phép thực hiện các phép join trên các tập dữ liệu (datasets) mà trước đây vốn rời rạc. Việc thiết kế schema (lược đồ) một cách cẩn thận mà một MPP database đòi hỏi sẽ làm chậm quá trình thu thập dữ liệu tập trung đó; việc thu thập dữ liệu ở dạng thô của nó, rồi lo lắng về thiết kế schema sau, cho phép quá trình thu thập dữ liệu được đẩy nhanh hơn (một khái niệm đôi khi được gọi là "data lake" — hồ dữ liệu, hoặc "enterprise data hub" — trung tâm dữ liệu doanh nghiệp [55]).

> _**Giải thích:** Hãy hình dung sự khác biệt giống như hai cách dọn nhà. Cách "MPP database" giống như: trước khi mang đồ vào nhà, bạn phải phân loại từng món, dán nhãn, và xếp vào đúng tủ/ngăn đã định sẵn — sạch sẽ ngăn nắp nhưng rất chậm, và ai muốn cất đồ phải chờ. Cách "data lake" của Hadoop giống như: cứ chất hết đồ vào nhà kho trước đã, ai cần dùng món nào thì lúc đó tự đi tìm và sắp xếp theo cách mình cần. Nhờ vậy việc gom đồ về một chỗ diễn ra nhanh, và một khi mọi thứ đã ở chung một kho, bạn dễ dàng "ghép" (join) những món vốn nằm rải rác ở các phòng khác nhau._

Việc đổ dữ liệu một cách bừa bãi dịch chuyển gánh nặng diễn giải (interpreting) dữ liệu: thay vì buộc bên sản xuất (producer) một tập dữ liệu phải đưa nó về một định dạng chuẩn hóa, việc diễn giải dữ liệu trở thành vấn đề của bên tiêu thụ (consumer) (cách tiếp cận schema-on-read — áp lược đồ khi đọc [56]; xem mục "Schema flexibility in the document model" ở trang 39). Đây có thể là một lợi thế nếu bên sản xuất và bên tiêu thụ là những đội (team) khác nhau với những ưu tiên khác nhau. Thậm chí có thể không tồn tại một mô hình dữ liệu lý tưởng duy nhất, mà là những góc nhìn (view) khác nhau lên dữ liệu, phù hợp cho những mục đích khác nhau. Việc đơn giản đổ dữ liệu ở dạng thô cho phép thực hiện nhiều phép biến đổi (transformation) như vậy. Cách tiếp cận này đã được đặt cho biệt danh là nguyên lý sushi (sushi principle): "dữ liệu thô thì tốt hơn" [57].

> _**Giải thích:** Nguyên lý sushi ám chỉ việc món sushi dùng cá sống (raw fish) — chưa qua chế biến/nấu nướng. Tương tự, dữ liệu để "thô" (chưa bị ép vào một schema cố định) thì linh hoạt hơn: nhiều người tiêu thụ khác nhau có thể "chế biến" nó theo cách riêng phù hợp với nhu cầu của mình. Nếu bên sản xuất ép sẵn dữ liệu vào một định dạng "chín" cố định, thì sau này một consumer muốn dùng theo cách khác sẽ bị mất thông tin hoặc gặp khó khăn._

Vì vậy, Hadoop thường được dùng để hiện thực các quy trình ETL (xem mục "Data Warehousing" ở trang 91): dữ liệu từ các hệ xử lý giao dịch (transaction processing systems) được đổ vào distributed filesystem ở một dạng thô nào đó, rồi các job MapReduce được viết để làm sạch (clean up) dữ liệu đó, biến đổi nó thành dạng quan hệ (relational form), và nhập nó vào một MPP data warehouse cho mục đích phân tích. Việc mô hình hóa dữ liệu vẫn diễn ra, nhưng nó nằm ở một bước riêng biệt, tách rời (decoupled) khỏi quá trình thu thập dữ liệu. Sự tách rời này khả thi là nhờ một distributed filesystem hỗ trợ dữ liệu được mã hóa ở bất kỳ định dạng nào.

### Sự đa dạng của các mô hình xử lý (Diversity of processing models)

Các MPP database là những phần mềm nguyên khối (monolithic), được tích hợp chặt chẽ, lo liệu việc bố trí lưu trữ (storage layout) trên đĩa, lập kế hoạch truy vấn (query planning), lập lịch (scheduling), và thực thi (execution). Vì tất cả các thành phần này đều có thể được tinh chỉnh và tối ưu cho những nhu cầu cụ thể của cơ sở dữ liệu, nên hệ thống xét tổng thể có thể đạt hiệu năng (performance) rất tốt trên những loại truy vấn mà nó được thiết kế cho. Hơn nữa, ngôn ngữ truy vấn SQL cho phép các truy vấn giàu tính biểu đạt (expressive queries) và ngữ nghĩa (semantics) thanh lịch mà không cần phải viết mã, khiến nó dễ tiếp cận với các công cụ đồ họa (graphical tools) được các nhà phân tích nghiệp vụ (business analysts) sử dụng (chẳng hạn như Tableau).

Mặt khác, không phải mọi loại xử lý đều có thể được biểu đạt một cách hợp lý dưới dạng truy vấn SQL. Ví dụ, nếu bạn đang xây dựng các hệ máy học (machine learning) và hệ gợi ý (recommendation systems), hoặc các chỉ mục tìm kiếm toàn văn (full-text search indexes) với các mô hình xếp hạng độ liên quan (relevance ranking models), hoặc thực hiện phân tích hình ảnh (image analysis), thì rất có khả năng bạn cần một mô hình xử lý dữ liệu đa dụng hơn. Những loại xử lý này thường rất đặc thù cho một ứng dụng cụ thể (ví dụ: kỹ thuật đặc trưng — feature engineering cho máy học, các mô hình ngôn ngữ tự nhiên — natural language models cho dịch máy — machine translation, các hàm ước lượng rủi ro — risk estimation functions cho dự đoán gian lận — fraud prediction), nên chúng tất yếu đòi hỏi việc viết mã, chứ không chỉ là viết truy vấn.

MapReduce đã trao cho các kỹ sư khả năng dễ dàng chạy mã của riêng họ trên các tập dữ liệu lớn. Nếu bạn có HDFS và MapReduce, bạn có thể xây dựng một bộ máy thực thi truy vấn SQL (SQL query execution engine) bên trên nó, và quả thực đây chính là điều mà dự án Hive đã làm [31]. Tuy nhiên, bạn cũng có thể viết nhiều dạng batch process khác mà không phù hợp để biểu đạt dưới dạng truy vấn SQL.

Sau đó, người ta nhận thấy rằng MapReduce quá hạn chế và có hiệu năng quá kém đối với một số loại xử lý, nên nhiều mô hình xử lý khác nhau khác đã được phát triển bên trên Hadoop (chúng ta sẽ thấy một số trong số đó ở mục "Beyond MapReduce" ở trang 419). Việc có hai mô hình xử lý, SQL và MapReduce, là chưa đủ: cần đến cả những mô hình còn khác biệt hơn nữa! Và nhờ tính mở (openness) của nền tảng Hadoop, việc hiện thực cả một loạt các cách tiếp cận đa dạng trở nên khả thi — điều mà lẽ ra không thể thực hiện được trong khuôn khổ giới hạn của một MPP database nguyên khối [58].

Một điểm cốt yếu là tất cả các mô hình xử lý đa dạng đó đều có thể chạy trên một cụm máy được dùng chung (single shared-use cluster), tất cả đều truy cập cùng những tệp trên distributed filesystem. Trong cách tiếp cận của Hadoop, không cần phải nhập dữ liệu vào nhiều hệ thống chuyên dụng (specialized systems) khác nhau cho những loại xử lý khác nhau: hệ thống đủ linh hoạt để hỗ trợ một tập đa dạng các khối lượng công việc (workloads) trong cùng một cụm. Việc không phải di chuyển dữ liệu loanh quanh khiến cho việc khai thác giá trị từ dữ liệu dễ dàng hơn nhiều, và việc thử nghiệm với các mô hình xử lý mới cũng dễ dàng hơn nhiều.

Hệ sinh thái Hadoop bao gồm cả các cơ sở dữ liệu OLTP truy cập ngẫu nhiên (random-access OLTP databases) như HBase (xem mục "SSTables and LSM-Trees" ở trang 76) lẫn các cơ sở dữ liệu phân tích kiểu MPP (MPP-style analytic databases) như Impala [41]. Cả HBase lẫn Impala đều không dùng MapReduce, nhưng cả hai đều dùng HDFS để lưu trữ. Chúng là những cách tiếp cận rất khác nhau để truy cập và xử lý dữ liệu, nhưng dù vậy chúng vẫn có thể cùng tồn tại và được tích hợp trong cùng một hệ thống.

### Thiết kế để chịu được lỗi xảy ra thường xuyên (Designing for frequent faults)

Khi so sánh MapReduce với các MPP database, có thêm hai khác biệt nữa trong cách tiếp cận thiết kế nổi bật lên: cách xử lý các lỗi (fault) và cách sử dụng bộ nhớ (memory) và đĩa (disk). Các batch process ít nhạy cảm với lỗi hơn so với các hệ thống trực tuyến (online systems), vì khi chúng hỏng (fail) thì không ngay lập tức ảnh hưởng đến người dùng và chúng luôn có thể được chạy lại.

Nếu một node sụp đổ (crash) trong khi một truy vấn đang thực thi, hầu hết các MPP database sẽ hủy bỏ (abort) toàn bộ truy vấn, và hoặc là để người dùng gửi lại (resubmit) truy vấn, hoặc tự động chạy lại nó [3]. Vì các truy vấn thường chỉ chạy trong vài giây hoặc nhiều nhất là vài phút, nên cách xử lý lỗi này là chấp nhận được, bởi chi phí của việc thử lại (retrying) không quá lớn. Các MPP database cũng ưu tiên giữ càng nhiều dữ liệu trong bộ nhớ càng tốt (ví dụ, dùng hash join) để tránh chi phí đọc từ đĩa.

Mặt khác, MapReduce có thể chịu đựng được sự hỏng hóc của một task map hay reduce mà không khiến nó ảnh hưởng đến toàn bộ job, bằng cách thử lại công việc ở mức độ chi tiết (granularity) của từng task riêng lẻ. Nó cũng rất "hăng hái" trong việc ghi dữ liệu xuống đĩa, một phần là vì fault tolerance (khả năng chịu lỗi), một phần là dựa trên giả định rằng dù sao tập dữ liệu cũng sẽ quá lớn để vừa với bộ nhớ.

Cách tiếp cận MapReduce phù hợp hơn cho các job lớn hơn: những job xử lý quá nhiều dữ liệu và chạy trong thời gian dài đến mức nhiều khả năng chúng sẽ gặp phải ít nhất một lần task hỏng dọc đường. Trong trường hợp đó, việc chạy lại toàn bộ job chỉ vì một task hỏng duy nhất sẽ là lãng phí. Ngay cả khi việc khôi phục (recovery) ở mức độ chi tiết của từng task riêng lẻ tạo ra các chi phí phụ trội (overhead) khiến cho quá trình xử lý không lỗi trở nên chậm hơn, thì đó vẫn có thể là một sự đánh đổi (trade-off) hợp lý nếu tỉ lệ task hỏng đủ cao.

Nhưng những giả định này thực tế đến mức nào? Trong hầu hết các cụm, lỗi máy (machine failure) có xảy ra, nhưng chúng không quá thường xuyên — có lẽ hiếm đến mức hầu hết các job sẽ không gặp phải một lỗi máy nào. Có thực sự đáng để gánh chịu những chi phí phụ trội đáng kể chỉ vì fault tolerance hay không?

Để hiểu được những lý do cho việc MapReduce dùng bộ nhớ một cách dè sẻn và khôi phục ở mức task (task-level recovery), sẽ hữu ích nếu nhìn vào môi trường mà MapReduce ban đầu được thiết kế cho. Google có các trung tâm dữ liệu dùng hỗn hợp (mixed-use datacenters), trong đó các dịch vụ sản xuất trực tuyến (online production services) và các batch job ngoại tuyến (offline batch jobs) chạy trên cùng những máy. Mỗi task có một sự phân bổ tài nguyên (resource allocation) (lõi CPU, RAM, dung lượng đĩa, v.v.) được thực thi (enforce) bằng các container. Mỗi task cũng có một độ ưu tiên (priority), và nếu một task có độ ưu tiên cao hơn cần thêm tài nguyên, các task có độ ưu tiên thấp hơn trên cùng máy đó có thể bị chấm dứt (terminate, hay preempt — bị giành quyền) để giải phóng tài nguyên. Độ ưu tiên cũng quyết định việc định giá (pricing) các tài nguyên tính toán: các đội phải trả tiền cho những tài nguyên họ dùng, và các tiến trình có độ ưu tiên cao hơn thì tốn kém hơn [59].

Kiến trúc này cho phép các tài nguyên tính toán phi-sản-xuất (non-production — độ ưu tiên thấp) được cam kết vượt mức (overcommit), vì hệ thống biết rằng nó có thể đòi lại (reclaim) các tài nguyên nếu cần. Việc overcommit tài nguyên đến lượt nó lại cho phép sử dụng máy tốt hơn (better utilization) và đạt hiệu quả lớn hơn so với các hệ thống tách biệt (segregate) các task sản xuất và phi-sản-xuất. Tuy nhiên, vì các job MapReduce chạy ở độ ưu tiên thấp, chúng phải đối mặt với nguy cơ bị preempt vào bất kỳ lúc nào do một tiến trình có độ ưu tiên cao hơn cần tài nguyên của chúng. Các batch job về cơ bản "nhặt nhạnh những mẩu vụn rơi dưới gầm bàn", sử dụng bất kỳ tài nguyên tính toán nào còn sót lại sau khi các tiến trình ưu tiên cao đã lấy đi phần chúng cần.

> _**Giải thích:** Hãy hình dung một quán ăn dùng chung gian bếp cho hai loại khách. Khách VIP (online production services) luôn được phục vụ trước và đảm bảo có chỗ; khách thường (batch job MapReduce) chỉ được dùng những bàn và nguyên liệu còn trống. Khi khách VIP đông lên cần thêm bàn, người ta sẽ "mời" (preempt) khách thường đứng dậy để nhường chỗ. Nhờ cho phép khách thường lấp vào những khoảng trống tạm thời (overcommit), cả gian bếp được tận dụng tối đa thay vì để bàn trống. Đổi lại, khách thường phải chấp nhận rằng bữa ăn của mình có thể bị gián đoạn bất cứ lúc nào — và đó chính là lý do MapReduce phải được thiết kế để chạy lại công việc một cách dễ dàng._

Tại Google, một task MapReduce chạy trong một giờ có xấp xỉ 5% nguy cơ bị chấm dứt để nhường chỗ cho một tiến trình có độ ưu tiên cao hơn. Tỉ lệ này cao hơn một bậc độ lớn (order of magnitude) so với tỉ lệ lỗi do các vấn đề phần cứng, khởi động lại máy (machine reboot), hay các lý do khác [59]. Ở tỉ lệ bị preempt này, nếu một job có 100 task mà mỗi task chạy trong 10 phút, thì có nguy cơ lớn hơn 50% rằng ít nhất một task sẽ bị chấm dứt trước khi nó hoàn thành.

Và đây chính là lý do tại sao MapReduce được thiết kế để chịu đựng được việc task bị chấm dứt bất ngờ một cách thường xuyên: không phải vì phần cứng đặc biệt không đáng tin cậy, mà vì sự tự do trong việc chấm dứt các tiến trình một cách tùy ý cho phép sử dụng tài nguyên tốt hơn trong một cụm tính toán.

Trong số các bộ lập lịch cụm (cluster schedulers) mã nguồn mở, preemption ít được dùng rộng rãi hơn. CapacityScheduler của YARN có hỗ trợ preemption để cân bằng sự phân bổ tài nguyên của các hàng đợi (queue) khác nhau [58], nhưng preemption theo độ ưu tiên một cách tổng quát thì chưa được hỗ trợ trong YARN, Mesos, hay Kubernetes tại thời điểm viết cuốn sách này [60]. Trong một môi trường mà các task không bị chấm dứt thường xuyên đến vậy, các quyết định thiết kế của MapReduce trở nên ít hợp lý hơn. Ở mục tiếp theo, chúng ta sẽ xem xét một số giải pháp thay thế cho MapReduce, vốn đưa ra những quyết định thiết kế khác.

## Vượt ra ngoài MapReduce (Beyond MapReduce)

Mặc dù MapReduce trở nên rất phổ biến và nhận được rất nhiều sự thổi phồng (hype) vào cuối những năm 2000, nó chỉ là một trong số nhiều programming model (mô hình lập trình) khả dĩ cho distributed systems (hệ thống phân tán). Tùy thuộc vào khối lượng dữ liệu, cấu trúc của dữ liệu, và loại xử lý (processing) đang được thực hiện trên đó, các công cụ khác có thể phù hợp hơn để biểu diễn một phép tính (computation).

Tuy nhiên, chúng ta vẫn dành rất nhiều thời gian trong chương này để thảo luận về MapReduce, bởi vì nó là một công cụ học tập hữu ích, vì nó là một abstraction (lớp trừu tượng) khá rõ ràng và đơn giản nằm trên một distributed filesystem (hệ thống tệp phân tán). Tức là, đơn giản theo nghĩa có thể hiểu được nó đang làm gì, chứ không phải theo nghĩa dễ sử dụng. Hoàn toàn ngược lại: việc triển khai một processing job (tác vụ xử lý) phức tạp bằng cách dùng các API MapReduce thô (raw) thực ra khá khó và tốn công — chẳng hạn, bạn sẽ cần phải tự triển khai bất kỳ join algorithm (thuật toán join) nào từ đầu [37].

Để đáp lại sự khó khăn của việc dùng MapReduce trực tiếp, nhiều programming model cấp cao hơn (higher-level) khác nhau (Pig, Hive, Cascading, Crunch) đã được tạo ra như những abstraction nằm trên MapReduce. Nếu bạn hiểu MapReduce hoạt động như thế nào, chúng khá dễ học, và các cấu trúc cấp cao của chúng làm cho nhiều tác vụ batch processing (xử lý theo lô) thông dụng trở nên dễ triển khai hơn đáng kể.

Tuy nhiên, cũng có những vấn đề với chính execution model (mô hình thực thi) của MapReduce, những vấn đề mà việc thêm một tầng abstraction khác không khắc phục được và biểu hiện ra dưới dạng hiệu năng kém đối với một số loại xử lý. Một mặt, MapReduce rất bền bỉ (robust): bạn có thể dùng nó để xử lý lượng dữ liệu lớn gần như tùy ý trên một hệ thống multi-tenant (đa người thuê) không đáng tin cậy với những lần task termination (chấm dứt tác vụ) thường xuyên, và nó vẫn sẽ hoàn thành công việc (dù chậm). Mặt khác, các công cụ khác đôi khi nhanh hơn nhiều bậc độ lớn (orders of magnitude) đối với một số loại xử lý.

Trong phần còn lại của chương này, chúng ta sẽ xem xét một vài trong số những giải pháp thay thế đó cho batch processing. Trong Chương 11 chúng ta sẽ chuyển sang stream processing (xử lý theo luồng), thứ có thể được xem là một cách khác để tăng tốc batch processing.

## Vật chất hóa trạng thái trung gian (Materialization of Intermediate State)

Như đã thảo luận trước đó, mỗi MapReduce job đều độc lập với mọi job khác. Các điểm tiếp xúc chính của một job với phần còn lại của thế giới là các thư mục input và output của nó trên distributed filesystem. Nếu bạn muốn output của một job trở thành input của một job thứ hai, bạn cần cấu hình thư mục input của job thứ hai giống với thư mục output của job thứ nhất, và một workflow scheduler (bộ lập lịch luồng công việc) bên ngoài phải khởi động job thứ hai chỉ sau khi job thứ nhất đã hoàn thành.

Cách thiết lập này là hợp lý nếu output từ job thứ nhất là một tập dữ liệu mà bạn muốn công bố rộng rãi trong tổ chức của mình. Trong trường hợp đó, bạn cần có khả năng tham chiếu đến nó theo tên và tái sử dụng nó làm input cho nhiều job khác nhau (bao gồm cả những job được phát triển bởi các nhóm khác). Việc công bố dữ liệu tại một vị trí nổi tiếng (well-known location) trong distributed filesystem cho phép loose coupling (sự ghép nối lỏng lẻo) sao cho các job không cần biết ai đang tạo ra input của chúng hay tiêu thụ output của chúng (xem mục "Separation of logic and wiring" — Tách biệt logic và đấu nối, ở trang 396).

Tuy nhiên, trong nhiều trường hợp, bạn biết rằng output của một job chỉ luôn được dùng làm input cho đúng một job khác, vốn được bảo trì bởi cùng một nhóm. Trong trường hợp này, các tệp trên distributed filesystem đơn giản chỉ là intermediate state (trạng thái trung gian): một phương tiện để truyền dữ liệu từ job này sang job tiếp theo. Trong các workflow phức tạp được dùng để xây dựng các hệ thống đề xuất (recommendation systems) gồm 50 hoặc 100 MapReduce job [29], có rất nhiều intermediate state kiểu như vậy.

Quá trình ghi intermediate state này ra các tệp được gọi là materialization (vật chất hóa). (Chúng ta đã gặp thuật ngữ này trước đây trong ngữ cảnh của materialized views — khung nhìn vật chất hóa, trong mục "Aggregation: Data Cubes and Materialized Views" — Tổng hợp: Khối dữ liệu và Khung nhìn vật chất hóa, ở trang 101. Nó có nghĩa là tính toán trước (eagerly compute) kết quả của một phép toán nào đó và ghi nó ra, thay vì tính toán theo yêu cầu (on demand) khi được yêu cầu.)

Ngược lại, ví dụ phân tích log (log analysis) ở đầu chương đã dùng Unix pipe để nối output của một lệnh với input của một lệnh khác. Pipe không vật chất hóa hoàn toàn intermediate state, mà thay vào đó truyền (stream) output sang input một cách tăng dần (incrementally), chỉ dùng một bộ đệm nhỏ trong bộ nhớ (in-memory buffer).

Cách tiếp cận của MapReduce là vật chất hóa hoàn toàn intermediate state có những nhược điểm so với Unix pipe:

- Một MapReduce job chỉ có thể khởi động khi tất cả các task trong các job đứng trước (những job tạo ra input của nó) đã hoàn thành, trong khi các tiến trình được nối với nhau bằng một Unix pipe lại được khởi động cùng một lúc, với output được tiêu thụ ngay khi nó được tạo ra. Skew (lệch tải) hoặc tải biến thiên trên các máy khác nhau có nghĩa là một job thường có một vài straggler task (tác vụ tụt lại) mất nhiều thời gian để hoàn thành hơn hẳn so với các task khác. Việc phải chờ cho đến khi tất cả các task của job đứng trước đã hoàn thành làm chậm việc thực thi của toàn bộ workflow.

  > _**Giải thích:** Hãy hình dung một dây chuyền sản xuất. Với MapReduce, mỗi công đoạn phải làm xong TẤT CẢ sản phẩm rồi mới chuyển cả lô sang công đoạn sau — chỉ cần một người thợ chậm chạp (straggler) thì cả lô bị giữ lại, công đoạn sau ngồi chờ. Với Unix pipe, các công đoạn chạy song song như một băng chuyền: sản phẩm vừa làm xong cái nào là công đoạn sau lấy xử lý ngay cái đó, không phải chờ cả lô._

- Các mapper thường dư thừa (redundant): chúng chỉ đọc lại đúng cái tệp mà một reducer vừa ghi ra, và chuẩn bị nó cho giai đoạn partitioning (phân vùng) và sorting (sắp xếp) tiếp theo. Trong nhiều trường hợp, đoạn code của mapper lẽ ra có thể là một phần của reducer trước đó: nếu output của reducer đã được partition và sort theo cùng cách như output của mapper, thì các reducer lẽ ra có thể được nối trực tiếp với nhau (chained together), mà không cần xen kẽ với các giai đoạn mapper.

- Việc lưu intermediate state trong một distributed filesystem có nghĩa là các tệp đó được replicate (sao chép) trên nhiều node, điều này thường là thái quá (overkill) đối với loại dữ liệu tạm thời như vậy.

### Các dataflow engine (Dataflow engines)

Để khắc phục những vấn đề này của MapReduce, một số execution engine (động cơ thực thi) mới cho các phép tính batch phân tán đã được phát triển, trong đó nổi tiếng nhất là Spark [61, 62], Tez [63, 64], và Flink [65, 66]. Có nhiều khác biệt khác nhau trong cách chúng được thiết kế, nhưng chúng có một điểm chung: chúng xử lý toàn bộ một workflow như một job duy nhất, thay vì chia nhỏ nó thành các subjob (tác vụ con) độc lập.

Vì chúng mô hình hóa một cách tường minh dòng chảy của dữ liệu (flow of data) qua nhiều giai đoạn xử lý, các hệ thống này được gọi là dataflow engine (động cơ luồng dữ liệu). Giống như MapReduce, chúng hoạt động bằng cách lặp đi lặp lại việc gọi một hàm do người dùng định nghĩa (user-defined function) để xử lý từng bản ghi (record) một trên một luồng (thread) đơn. Chúng song song hóa (parallelize) công việc bằng cách partition các input, và chúng sao chép output của một hàm qua mạng để trở thành input của một hàm khác.

Khác với trong MapReduce, các hàm này không cần phải đảm nhận các vai trò nghiêm ngặt là xen kẽ map và reduce, mà thay vào đó có thể được lắp ráp theo những cách linh hoạt hơn. Chúng ta gọi các hàm này là operator (toán tử), và dataflow engine cung cấp một số tùy chọn khác nhau để nối output của operator này với input của operator khác:

- Một tùy chọn là repartition (phân vùng lại) và sort các bản ghi theo key, giống như trong giai đoạn shuffle (xáo trộn) của MapReduce (xem mục "Distributed execution of MapReduce" — Thực thi phân tán của MapReduce, ở trang 400). Tính năng này cho phép sort-merge join và grouping (gom nhóm) theo cùng cách như trong MapReduce.

- Một khả năng khác là lấy nhiều input và partition chúng theo cùng một cách, nhưng bỏ qua việc sorting. Điều này tiết kiệm công sức đối với partitioned hash join (join băm có phân vùng), nơi mà việc partition các bản ghi là quan trọng nhưng thứ tự thì không liên quan, bởi vì việc xây dựng hash table (bảng băm) dù sao cũng làm ngẫu nhiên hóa thứ tự.

- Đối với broadcast hash join (join băm phát tán), cùng một output từ một operator có thể được gửi đến tất cả các partition của join operator.

Kiểu processing engine này dựa trên các hệ thống nghiên cứu như Dryad [67] và Nephele [68], và nó mang lại một số ưu điểm so với mô hình MapReduce:

- Công việc tốn kém như sorting chỉ cần được thực hiện ở những nơi mà nó thực sự cần thiết, thay vì luôn luôn xảy ra một cách mặc định giữa mỗi giai đoạn map và reduce.

- Không có những map task không cần thiết, vì công việc do một mapper thực hiện thường có thể được hợp nhất vào reduce operator đứng trước (bởi vì một mapper không làm thay đổi việc partition của một tập dữ liệu).

- Bởi vì tất cả các join và data dependency (sự phụ thuộc dữ liệu) trong một workflow đều được khai báo một cách tường minh, scheduler có một cái nhìn tổng quan về việc dữ liệu nào được cần ở đâu, do đó nó có thể thực hiện các tối ưu hóa về locality (tính cục bộ). Ví dụ, nó có thể cố gắng đặt task tiêu thụ một phần dữ liệu nào đó trên cùng một máy với task tạo ra dữ liệu đó, sao cho dữ liệu có thể được trao đổi qua một shared memory buffer (bộ đệm bộ nhớ dùng chung) thay vì phải sao chép nó qua mạng.

- Thông thường, việc giữ intermediate state giữa các operator trong bộ nhớ hoặc ghi ra đĩa cục bộ (local disk) là đủ, điều này đòi hỏi ít I/O hơn so với việc ghi nó ra HDFS (nơi mà nó phải được replicate đến nhiều máy và ghi ra đĩa trên mỗi bản replica). MapReduce vốn đã dùng tối ưu hóa này cho output của mapper, nhưng các dataflow engine tổng quát hóa ý tưởng này cho tất cả intermediate state.

- Các operator có thể bắt đầu thực thi ngay khi input của chúng đã sẵn sàng; không cần phải chờ toàn bộ giai đoạn đứng trước kết thúc trước khi giai đoạn tiếp theo bắt đầu.

- Các tiến trình Java Virtual Machine (JVM) đang tồn tại có thể được tái sử dụng để chạy các operator mới, làm giảm chi phí khởi động (startup overhead) so với MapReduce (vốn khởi chạy một JVM mới cho mỗi task).

Bạn có thể dùng các dataflow engine để triển khai cùng những phép tính như các MapReduce workflow, và chúng thường thực thi nhanh hơn đáng kể nhờ các tối ưu hóa được mô tả ở đây. Vì các operator là một sự tổng quát hóa của map và reduce, cùng một đoạn processing code có thể chạy trên một trong hai execution engine: các workflow được triển khai bằng Pig, Hive, hoặc Cascading có thể được chuyển từ MapReduce sang Tez hoặc Spark chỉ bằng một thay đổi cấu hình đơn giản, mà không cần sửa đổi code [64].

Tez là một thư viện khá mỏng, dựa vào dịch vụ shuffle của YARN để thực hiện việc sao chép dữ liệu thực tế giữa các node [58], trong khi Spark và Flink là những framework lớn bao gồm tầng giao tiếp mạng (network communication layer), scheduler, và các API hướng tới người dùng (user-facing API) của riêng chúng. Chúng ta sẽ thảo luận về các API cấp cao đó ngay sau đây.

### Khả năng chịu lỗi (Fault tolerance)

Một ưu điểm của việc vật chất hóa hoàn toàn intermediate state ra một distributed filesystem là nó bền vững (durable), điều này làm cho fault tolerance (khả năng chịu lỗi) khá dễ dàng trong MapReduce: nếu một task thất bại, nó chỉ cần được khởi động lại trên một máy khác và đọc lại cùng input đó từ filesystem.

Spark, Flink, và Tez tránh việc ghi intermediate state ra HDFS, do đó chúng dùng một cách tiếp cận khác để chịu lỗi: nếu một máy thất bại và intermediate state trên máy đó bị mất, nó được tính toán lại (recomputed) từ dữ liệu khác vẫn còn sẵn có (một giai đoạn trung gian trước đó nếu có thể, hoặc nếu không thì là dữ liệu input gốc, vốn thường nằm trên HDFS).

Để cho phép việc tính toán lại này, framework phải theo dõi cách một mẩu dữ liệu nhất định đã được tính toán — nó đã dùng những input partition nào, và những operator nào đã được áp dụng lên nó. Spark dùng abstraction resilient distributed dataset (RDD — tập dữ liệu phân tán có khả năng phục hồi) để theo dõi nguồn gốc (ancestry) của dữ liệu [61], trong khi Flink checkpoint (lưu điểm kiểm tra) trạng thái của operator, cho phép nó tiếp tục chạy một operator đã gặp lỗi trong quá trình thực thi [66].

Khi tính toán lại dữ liệu, điều quan trọng là phải biết liệu phép tính có mang tính tất định (deterministic) hay không: tức là, với cùng một dữ liệu input, các operator có luôn tạo ra cùng một output hay không? Câu hỏi này quan trọng nếu một phần dữ liệu bị mất đã được gửi đến các operator phía sau (downstream). Nếu operator được khởi động lại và dữ liệu được tính toán lại không giống với dữ liệu bị mất ban đầu, thì sẽ trở nên rất khó cho các downstream operator để giải quyết các mâu thuẫn giữa dữ liệu cũ và dữ liệu mới. Giải pháp trong trường hợp các operator phi tất định (nondeterministic) thông thường là cũng kill (hủy) luôn các downstream operator, và chạy lại chúng trên dữ liệu mới.

> _**Giải thích:** "Tất định" nghĩa là cùng input thì luôn cho ra cùng output, như phép cộng 2+3 luôn ra 5. Nếu một phép tính phi tất định (ví dụ có chèn số ngẫu nhiên hoặc đọc đồng hồ hệ thống), thì khi tính lại phần dữ liệu bị mất ta có thể ra kết quả khác lần trước. Lúc đó các bước phía sau đã "tin" vào dữ liệu cũ rồi, nên buộc phải hủy và làm lại từ đầu cả chuỗi phía sau — giống như một mắt xích sai khiến cả dây chuyền phải tháo ra làm lại._

Để tránh những lỗi dây chuyền (cascading faults) như vậy, tốt hơn là nên làm cho các operator có tính tất định. Tuy nhiên, hãy lưu ý rằng hành vi phi tất định rất dễ vô tình len lỏi vào: ví dụ, nhiều ngôn ngữ lập trình không bảo đảm bất kỳ thứ tự cụ thể nào khi duyệt qua các phần tử của một hash table, nhiều thuật toán xác suất và thống kê dựa một cách tường minh vào việc dùng các số ngẫu nhiên, và bất kỳ việc sử dụng đồng hồ hệ thống (system clock) hoặc các nguồn dữ liệu bên ngoài nào cũng đều là phi tất định. Những nguyên nhân gây phi tất định như vậy cần được loại bỏ để có thể phục hồi từ lỗi một cách đáng tin cậy, ví dụ bằng cách tạo ra các số giả ngẫu nhiên (pseudorandom numbers) dùng một seed (hạt giống) cố định.

Việc phục hồi từ lỗi bằng cách tính toán lại dữ liệu không phải lúc nào cũng là câu trả lời đúng: nếu intermediate data nhỏ hơn nhiều so với dữ liệu nguồn (source data), hoặc nếu phép tính rất tốn CPU (CPU-intensive), thì có lẽ việc vật chất hóa intermediate data ra các tệp sẽ rẻ hơn là tính toán lại nó.

### Bàn luận về việc materialization (Discussion of materialization)

Quay lại với phép so sánh với Unix, chúng ta đã thấy rằng MapReduce giống như việc ghi output của mỗi lệnh ra một tệp tạm thời, trong khi các dataflow engine trông giống Unix pipe hơn nhiều. Đặc biệt Flink được xây dựng xoay quanh ý tưởng về pipelined execution (thực thi theo dạng đường ống): tức là, truyền tăng dần (incrementally) output của một operator sang các operator khác, và không chờ cho input hoàn tất trước khi bắt đầu xử lý nó.

Một phép toán sorting tất yếu cần phải tiêu thụ toàn bộ input của nó trước khi nó có thể tạo ra bất kỳ output nào, bởi vì có khả năng bản ghi input cuối cùng nhất lại chính là bản ghi có key thấp nhất và do đó cần phải là bản ghi output đầu tiên nhất. Bất kỳ operator nào đòi hỏi sorting do đó sẽ cần phải tích lũy trạng thái (accumulate state), ít nhất là tạm thời. Nhưng nhiều phần khác của một workflow có thể được thực thi theo cách pipelined.

Khi job hoàn tất, output của nó cần phải đi đến một nơi bền vững nào đó để người dùng có thể tìm thấy và sử dụng nó — nhiều khả năng nhất, nó được ghi ra distributed filesystem một lần nữa. Do đó, khi dùng một dataflow engine, các tập dữ liệu đã được vật chất hóa (materialized datasets) trên HDFS vẫn thường là input và là output cuối cùng của một job. Giống như với MapReduce, các input là bất biến (immutable) và output được thay thế hoàn toàn. Sự cải thiện so với MapReduce là bạn tự tiết kiệm cho mình việc phải ghi toàn bộ intermediate state ra filesystem nữa.

---

**Chú thích (tài liệu tham khảo được trích dẫn trong mục):**
- [29], [37], [58], [61], [62], [63], [64], [65], [66], [67], [68] — xem phần References ở cuối chương (nằm ngoài phạm vi dịch của mục này).
### Đồ thị và xử lý lặp (Graphs and Iterative Processing)

Trong mục "Graph-Like Data Models" ở trang 49, chúng ta đã bàn về việc dùng graph (đồ thị) để mô hình hóa dữ liệu, và dùng graph query language (ngôn ngữ truy vấn đồ thị) để duyệt qua các edge (cạnh) và vertex (đỉnh) trong một graph. Phần thảo luận ở Chương 2 tập trung vào kiểu dùng theo phong cách OLTP: thực thi nhanh các truy vấn để tìm một số lượng nhỏ vertex thỏa mãn những tiêu chí nhất định.

Việc nhìn graph trong bối cảnh batch processing (xử lý theo lô) cũng rất thú vị, ở đó mục tiêu là thực hiện một dạng xử lý hoặc phân tích offline trên toàn bộ một graph. Nhu cầu này thường nảy sinh trong các ứng dụng machine learning như recommendation engine (động cơ gợi ý), hoặc trong các hệ thống ranking (xếp hạng). Ví dụ, một trong những thuật toán phân tích graph nổi tiếng nhất là PageRank [69], thuật toán này cố gắng ước lượng độ phổ biến của một trang web dựa trên việc những trang web nào khác liên kết tới nó. Nó được dùng như một phần của công thức quyết định thứ tự mà các search engine (công cụ tìm kiếm) web trình bày kết quả của chúng.

> _**Giải thích:** PageRank đại khái suy luận thế này: một trang web giống như một người, còn một liên kết (link) trỏ tới trang đó giống như một "phiếu bầu". Trang nào càng được nhiều trang khác trỏ tới — và đặc biệt là được những trang vốn đã quan trọng trỏ tới — thì càng được coi là quan trọng, giống như một người được nhiều người có uy tín giới thiệu thì cũng được xem là uy tín. Đây vốn dĩ là một bài toán trên graph: các trang là vertex, các link là edge._

> Các dataflow engine (động cơ luồng dữ liệu) như Spark, Flink, và Tez (xem "Materialization of Intermediate State" ở trang 419) thường sắp xếp các operator (toán tử) trong một job (công việc) thành một directed acyclic graph — DAG (đồ thị có hướng không chu trình). Đây không phải là cùng một thứ với graph processing (xử lý đồ thị): trong các dataflow engine, luồng dữ liệu chảy từ một operator này sang một operator khác được tổ chức dưới dạng một graph, trong khi bản thân dữ liệu thường gồm các tuple (bộ) kiểu quan hệ (relational-style). Còn trong graph processing, bản thân dữ liệu mới có hình dạng của một graph. Lại thêm một sự nhầm lẫn đáng tiếc về cách đặt tên!

Nhiều thuật toán graph được diễn đạt bằng cách duyệt một edge tại một thời điểm, join (nối) một vertex với một vertex kề (adjacent) nhằm lan truyền (propagate) một thông tin nào đó, rồi lặp lại cho đến khi một điều kiện nào đó được thỏa mãn — ví dụ, cho đến khi không còn edge nào để đi theo nữa, hoặc cho đến khi một metric (chỉ số đo) nào đó hội tụ (converge). Chúng ta đã thấy một ví dụ ở Hình 2-6, ví dụ đó lập ra một danh sách tất cả các địa điểm ở Bắc Mỹ có trong một database (cơ sở dữ liệu) bằng cách liên tục đi theo các edge cho biết địa điểm nào nằm bên trong địa điểm nào khác (loại thuật toán này được gọi là transitive closure — bao đóng bắc cầu).

> _**Giải thích:** "Transitive closure" giống như khi bạn lần theo quan hệ "nằm trong": nếu biết "Quận 1 nằm trong TP.HCM" và "TP.HCM nằm trong Việt Nam", thì bằng cách đi theo từng bước (từng edge), bạn suy ra được "Quận 1 nằm trong Việt Nam". Thuật toán cứ đi theo các quan hệ trực tiếp như vậy, hết bước này tới bước khác, cho đến khi gom đủ mọi quan hệ gián tiếp._

Có thể lưu một graph trong một distributed filesystem (hệ thống tệp phân tán) (trong các tệp chứa danh sách các vertex và edge), nhưng cái ý tưởng "lặp lại cho đến khi xong" này lại không thể diễn đạt được bằng MapReduce thuần túy, vì MapReduce chỉ thực hiện một lượt duy nhất trên dữ liệu. Do đó, loại thuật toán này thường được hiện thực theo phong cách iterative (lặp):

1. Một external scheduler (bộ lập lịch bên ngoài) chạy một batch process (tiến trình theo lô) để tính một bước của thuật toán.
2. Khi batch process hoàn tất, scheduler kiểm tra xem nó đã kết thúc hay chưa (dựa trên điều kiện hoàn thành — ví dụ, không còn edge nào để đi theo nữa, hoặc thay đổi so với lần lặp trước đã nằm dưới một ngưỡng nào đó).
3. Nếu vẫn chưa kết thúc, scheduler quay lại bước 1 và chạy thêm một vòng batch process nữa.

Cách tiếp cận này hoạt động được, nhưng hiện thực nó bằng MapReduce thường rất kém hiệu quả, bởi vì MapReduce không tính đến bản chất iterative của thuật toán: nó sẽ luôn đọc toàn bộ tập dữ liệu đầu vào và tạo ra một tập dữ liệu đầu ra hoàn toàn mới, ngay cả khi chỉ có một phần nhỏ của graph thay đổi so với lần lặp trước.

#### Mô hình xử lý Pregel (The Pregel processing model)

Như một cách tối ưu hóa cho việc xử lý graph theo lô (batch processing graphs), mô hình tính toán bulk synchronous parallel — BSP (song song đồng bộ theo khối) [70] đã trở nên phổ biến. Trong số những công cụ khác, nó được hiện thực bởi Apache Giraph [37], GraphX API của Spark, và Gelly API của Flink [71]. Nó cũng được biết đến với tên gọi mô hình Pregel, vì bài báo Pregel của Google đã phổ biến hóa cách tiếp cận này cho việc xử lý graph [72].

Hãy nhớ lại rằng trong MapReduce, về mặt khái niệm, các mapper "gửi một thông điệp" (message) tới một lần gọi cụ thể của reducer, bởi vì framework gom lại với nhau tất cả các đầu ra của mapper có cùng key (khóa). Một ý tưởng tương tự nằm đằng sau Pregel: một vertex có thể "gửi một message" tới một vertex khác, và thường thì những message đó được gửi đi dọc theo các edge trong một graph.

Trong mỗi lần lặp, một hàm được gọi cho mỗi vertex, truyền vào nó tất cả các message đã được gửi tới nó — rất giống một lần gọi reducer. Điểm khác biệt so với MapReduce là, trong mô hình Pregel, một vertex ghi nhớ trạng thái (state) của nó trong bộ nhớ (memory) từ lần lặp này sang lần lặp kế tiếp, nên hàm chỉ cần xử lý các message mới đến mà thôi. Nếu không có message nào đang được gửi đi trong một phần nào đó của graph, thì không cần phải làm việc gì cả.

> _**Giải thích:** Hãy hình dung mỗi vertex như một người ngồi tại bàn của mình, có một cuốn sổ tay để ghi nhớ tình trạng của riêng họ (state). Sau mỗi vòng, mỗi người chỉ cần đọc những lá thư (message) mới nhận được trong vòng vừa rồi, cập nhật cuốn sổ, rồi gửi thư cho hàng xóm nếu cần. Người nào không nhận được thư mới thì cứ ngồi yên, không phải làm gì. Trái lại, MapReduce giống như mỗi vòng đều phải đốt sạch mọi cuốn sổ rồi viết lại từ đầu — kém hiệu quả hơn nhiều._

Nó hơi giống với actor model (mô hình actor) (xem "Distributed actor frameworks" ở trang 138), nếu bạn coi mỗi vertex như một actor, ngoại trừ việc state của vertex và các message giữa các vertex là fault-tolerant (chịu lỗi) và durable (bền), và việc giao tiếp diễn ra theo các vòng cố định: ở mỗi lần lặp, framework giao chuyển (deliver) tất cả các message đã được gửi đi trong lần lặp trước. Các actor thông thường không có một sự bảo đảm về thời điểm (timing guarantee) như vậy.

#### Fault tolerance (Chịu lỗi)

Việc các vertex chỉ có thể giao tiếp bằng message passing (truyền thông điệp) (chứ không phải bằng cách truy vấn lẫn nhau một cách trực tiếp) giúp cải thiện hiệu năng của các Pregel job, vì các message có thể được gộp theo lô (batched) và bớt phải chờ đợi cho việc giao tiếp. Sự chờ đợi duy nhất là giữa các lần lặp: vì mô hình Pregel bảo đảm rằng tất cả các message được gửi đi trong một lần lặp sẽ được giao chuyển ở lần lặp kế tiếp, nên lần lặp trước phải hoàn tất hoàn toàn, và tất cả các message của nó phải được sao chép qua mạng (network), trước khi lần lặp kế tiếp có thể bắt đầu.

Mặc dù mạng nền bên dưới có thể làm rớt (drop), nhân bản (duplicate), hoặc trì hoãn (delay) các message một cách tùy tiện (xem "Unreliable Networks" ở trang 277), các hiện thực của Pregel vẫn bảo đảm rằng các message được xử lý đúng một lần (exactly once) tại vertex đích của chúng ở lần lặp kế tiếp. Giống như MapReduce, framework phục hồi (recover) sau các lỗi một cách trong suốt (transparently) nhằm đơn giản hóa mô hình lập trình cho các thuật toán chạy trên nền Pregel.

Khả năng fault tolerance này đạt được bằng cách định kỳ checkpoint (lưu điểm kiểm tra) trạng thái của tất cả các vertex vào cuối mỗi lần lặp — tức là, ghi toàn bộ state của chúng vào durable storage (lưu trữ bền). Nếu một node gặp lỗi và state trong bộ nhớ của nó bị mất, giải pháp đơn giản nhất là roll back (cuộn lui) toàn bộ phép tính graph về checkpoint gần nhất rồi khởi động lại phép tính. Nếu thuật toán là deterministic (tất định) và các message được ghi log (logged), thì cũng có thể phục hồi một cách chọn lọc chỉ riêng partition (phân vùng) đã bị mất (như chúng ta đã bàn trước đó đối với các dataflow engine) [72].

> _**Giải thích:** Checkpoint giống như việc lưu game (save game) định kỳ: cứ hết một màn (một lần lặp), bạn ghi lại toàn bộ tiến trình ra đĩa. Nếu sau đó máy hỏng và mất hết những gì đang trong bộ nhớ, bạn chỉ cần tải lại từ điểm save gần nhất rồi chơi tiếp, thay vì phải làm lại từ đầu trò chơi._

#### Thực thi song song (Parallel execution)

Một vertex không cần phải biết nó đang được thực thi trên máy vật lý (physical machine) nào; khi nó gửi message tới các vertex khác, nó chỉ đơn giản gửi chúng tới một vertex ID (định danh đỉnh). Việc partition (phân vùng) graph là phần việc của framework — tức là, quyết định vertex nào chạy trên máy nào, và định tuyến (route) các message qua mạng như thế nào để chúng đi đến đúng chỗ.

Vì mô hình lập trình chỉ làm việc với mỗi lần một vertex (đôi khi được gọi là "thinking like a vertex" — tư duy như một đỉnh), framework có thể partition graph theo những cách tùy ý. Lý tưởng nhất thì graph nên được partition sao cho các vertex được đặt chung (colocated) trên cùng một máy nếu chúng cần giao tiếp với nhau nhiều. Tuy nhiên, việc tìm ra một cách partition được tối ưu hóa như vậy là khó — trên thực tế, graph thường chỉ đơn giản được partition theo một vertex ID được gán một cách tùy tiện, mà không hề cố gắng nhóm các vertex có liên quan lại với nhau.

Kết quả là, các thuật toán graph thường có rất nhiều chi phí phụ trội (overhead) cho việc giao tiếp xuyên máy (cross-machine), và intermediate state (trạng thái trung gian) (các message được gửi giữa các node) thường lớn hơn cả graph ban đầu. Chi phí phụ trội của việc gửi message qua mạng có thể làm chậm đi đáng kể các thuật toán graph phân tán.

Vì lý do này, nếu graph của bạn có thể vừa trong bộ nhớ (memory) trên một máy tính duy nhất, thì rất có khả năng là một thuật toán chạy trên một máy đơn (single-machine) (thậm chí có thể là single-threaded — đơn luồng) sẽ chạy vượt trội hơn một batch process phân tán [73, 74]. Ngay cả khi graph lớn hơn bộ nhớ, nó vẫn có thể vừa trên các đĩa (disk) của một máy tính duy nhất, thì việc xử lý trên một máy đơn bằng một framework như GraphChi là một lựa chọn khả thi [75]. Nếu graph quá lớn để vừa trên một máy đơn, thì một cách tiếp cận phân tán như Pregel là không thể tránh khỏi; việc song song hóa các thuật toán graph một cách hiệu quả là một lĩnh vực đang được nghiên cứu liên tục [76].
## High-Level APIs and Languages (Các API và ngôn ngữ cấp cao)

Trong những năm kể từ khi MapReduce lần đầu trở nên phổ biến, các execution engine (cỗ máy thực thi) cho distributed batch processing (xử lý theo lô phân tán) đã trưởng thành dần. Đến nay, hạ tầng đã đủ vững chắc để lưu trữ và xử lý hàng petabyte dữ liệu trên các cluster (cụm máy) gồm hơn 10.000 máy. Khi vấn đề vận hành batch process ở quy mô như vậy về mặt vật lý đã được xem là gần như đã giải quyết xong, sự chú ý chuyển sang các lĩnh vực khác: cải thiện programming model (mô hình lập trình), cải thiện hiệu suất xử lý, và mở rộng tập các bài toán mà những công nghệ này có thể giải quyết.

Như đã thảo luận trước đó, các ngôn ngữ và API cấp cao như Hive, Pig, Cascading, và Crunch trở nên phổ biến vì việc lập trình các MapReduce job (tác vụ) bằng tay khá vất vả. Khi Tez xuất hiện, các ngôn ngữ cấp cao này có thêm một lợi ích nữa là có thể chuyển sang dataflow execution engine (cỗ máy thực thi theo luồng dữ liệu) mới mà không cần viết lại code của job. Spark và Flink cũng bao gồm các dataflow API cấp cao của riêng chúng, thường lấy cảm hứng từ FlumeJava [34].

Các dataflow API này nhìn chung dùng các khối xây dựng (building block) kiểu quan hệ (relational-style) để biểu diễn một phép tính: join các dataset (tập dữ liệu) dựa trên giá trị của một trường nào đó; nhóm các tuple theo key; lọc theo một điều kiện nào đó; và tổng hợp (aggregating) các tuple bằng cách đếm, cộng, hoặc các hàm khác. Về mặt nội bộ, các phép toán này được hiện thực bằng nhiều thuật toán join và grouping (nhóm) khác nhau mà chúng ta đã thảo luận ở phần trước trong chương này.

Bên cạnh lợi thế hiển nhiên là cần ít code hơn, các giao diện cấp cao này còn cho phép sử dụng theo kiểu tương tác (interactive use), trong đó bạn viết code phân tích một cách tăng dần (incrementally) trong một shell và chạy nó thường xuyên để quan sát xem nó đang làm gì. Phong cách phát triển này rất hữu ích khi khám phá một dataset và thử nghiệm các cách tiếp cận để xử lý nó. Nó cũng gợi nhớ đến triết lý Unix (Unix philosophy), mà chúng ta đã thảo luận trong mục "The Unix Philosophy" ở trang 394.

Hơn nữa, các giao diện cấp cao này không chỉ giúp những con người sử dụng hệ thống làm việc năng suất hơn, mà chúng còn cải thiện hiệu suất thực thi của job ở cấp độ máy (machine level).

### The move toward declarative query languages (Sự dịch chuyển hướng tới các ngôn ngữ truy vấn khai báo)

Một lợi thế của việc đặc tả các phép join dưới dạng các toán tử quan hệ (relational operator), so với việc viết tường minh đoạn code thực hiện phép join, là framework (khung phần mềm) có thể phân tích các thuộc tính của các đầu vào join và tự động quyết định thuật toán join nào trong số các thuật toán nói trên là phù hợp nhất cho công việc trước mắt. Hive, Spark, và Flink có các trình tối ưu hóa truy vấn dựa trên chi phí (cost-based query optimizer) có thể làm điều này, và thậm chí thay đổi thứ tự của các phép join sao cho lượng trạng thái trung gian (intermediate state) được giảm thiểu [66, 77, 78, 79].

Việc lựa chọn thuật toán join có thể tạo ra khác biệt lớn đối với hiệu năng của một batch job, và sẽ là điều tốt nếu không phải hiểu và ghi nhớ tất cả các thuật toán join khác nhau mà chúng ta đã thảo luận trong chương này. Điều này khả thi nếu các phép join được đặc tả theo kiểu khai báo (declarative): ứng dụng chỉ đơn giản nêu ra cần những phép join nào, và query optimizer (trình tối ưu hóa truy vấn) quyết định cách chúng có thể được thực thi tốt nhất. Trước đây chúng ta đã gặp ý tưởng này trong mục "Query Languages for Data" ở trang 42.

> _**Giải thích:** "Declarative" (khai báo) nghĩa là bạn chỉ nói "muốn gì" chứ không nói "làm thế nào". Ví dụ: khi gọi taxi qua app, bạn chỉ khai báo điểm đến (kết quả mong muốn), còn việc chọn đường nào, rẽ ở đâu là do tài xế/app tự lo. Ngược lại, viết code thủ công thực hiện join giống như bạn tự cầm lái và phải ra lệnh từng cú rẽ. Khi bạn chỉ "khai báo" cần join hai bảng, framework giống như tài xế kinh nghiệm — nó tự chọn thuật toán join nhanh nhất tùy vào dữ liệu thực tế._

Tuy nhiên, ở những khía cạnh khác, MapReduce và các hậu duệ dataflow của nó lại rất khác với mô hình truy vấn hoàn toàn khai báo (fully declarative query model) của SQL. MapReduce được xây dựng quanh ý tưởng về function callback (hàm gọi lại): với mỗi bản ghi (record) hoặc nhóm bản ghi, một hàm do người dùng định nghĩa (user-defined function) — mapper hoặc reducer — được gọi, và hàm đó được tự do gọi đến đoạn code bất kỳ để quyết định xuất ra cái gì. Cách tiếp cận này có lợi thế là bạn có thể tận dụng một hệ sinh thái lớn các thư viện hiện có để làm những việc như parsing (phân tích cú pháp), phân tích ngôn ngữ tự nhiên (natural language analysis), phân tích ảnh, và chạy các thuật toán số học hay thống kê.

Sự tự do trong việc dễ dàng chạy code bất kỳ chính là điều từ lâu đã phân biệt các hệ thống batch processing thuộc dòng dõi MapReduce với các MPP database (cơ sở dữ liệu xử lý song song hàng loạt — Massively Parallel Processing) (xem "Comparing Hadoop to Distributed Databases" ở trang 414); mặc dù các database có cơ chế để viết user-defined function, nhưng chúng thường cồng kềnh khi sử dụng và không tích hợp tốt với các trình quản lý gói (package manager) và các hệ thống quản lý phụ thuộc (dependency management system) vốn được dùng rộng rãi trong hầu hết các ngôn ngữ lập trình (chẳng hạn Maven cho Java, npm cho JavaScript, và Rubygems cho Ruby).

Tuy nhiên, các dataflow engine đã nhận thấy rằng việc đưa thêm các tính năng khai báo (declarative feature) vào những lĩnh vực khác ngoài join cũng có lợi thế. Ví dụ, nếu một hàm callback chỉ chứa một điều kiện lọc đơn giản, hoặc nó chỉ chọn một số trường từ một bản ghi, thì có chi phí CPU đáng kể (significant CPU overhead) trong việc gọi hàm đó trên mỗi bản ghi. Nếu các phép lọc và mapping đơn giản như vậy được biểu diễn theo kiểu khai báo, thì query optimizer có thể tận dụng các bố cục lưu trữ theo cột (column-oriented storage layout) (xem "Column-Oriented Storage" ở trang 95) và chỉ đọc các cột cần thiết từ đĩa. Hive, Spark DataFrames, và Impala cũng dùng vectorized execution (thực thi theo vector) (xem "Memory bandwidth and vectorized processing" ở trang 99): lặp qua dữ liệu trong một vòng lặp trong (inner loop) chặt chẽ, thân thiện với CPU cache, và tránh các lời gọi hàm. Spark sinh ra JVM bytecode [79] và Impala dùng LLVM để sinh ra mã native (native code) cho các vòng lặp trong này [41].

> _**Giải thích:** Tại sao "gọi hàm cho mỗi record" lại tốn kém? Hãy hình dung bạn có 1 tỷ dòng dữ liệu và mỗi dòng bạn phải gọi điện cho một người để hỏi "giữ dòng này lại không?". Bản thân việc bấm máy, kết nối, chào hỏi (chi phí gọi hàm) lặp lại 1 tỷ lần đã ngốn rất nhiều thời gian, dù câu hỏi rất đơn giản. Nếu thay vào đó bạn chỉ "khai báo" quy tắc lọc, hệ thống có thể quét thẳng qua dữ liệu trong một vòng lặp gọn (không phải "bấm máy" mỗi dòng), và với lưu trữ theo cột thì chỉ cần đọc đúng những cột liên quan thay vì đọc cả dòng — nhanh hơn rất nhiều._

Bằng cách kết hợp các khía cạnh khai báo (declarative aspect) vào các API cấp cao của mình, và có các query optimizer có thể tận dụng chúng trong quá trình thực thi, các framework batch processing bắt đầu trông giống các MPP database hơn (và có thể đạt được hiệu năng tương đương). Đồng thời, nhờ có khả năng mở rộng (extensibility) là chạy được code bất kỳ và đọc dữ liệu ở định dạng bất kỳ, chúng vẫn giữ được lợi thế về tính linh hoạt (flexibility) của mình.

### Specialization for different domains (Chuyên biệt hóa cho các lĩnh vực khác nhau)

Mặc dù khả năng mở rộng để chạy code bất kỳ là hữu ích, nhưng cũng có nhiều trường hợp phổ biến trong đó các mẫu xử lý (processing pattern) tiêu chuẩn cứ lặp đi lặp lại, và do đó việc có sẵn các hiện thực có thể tái sử dụng (reusable implementation) của các khối xây dựng phổ biến là điều đáng làm. Theo truyền thống, các MPP database đã phục vụ nhu cầu của các nhà phân tích business intelligence (trí tuệ doanh nghiệp) và báo cáo doanh nghiệp (business reporting), nhưng đó chỉ là một trong nhiều lĩnh vực mà batch processing được sử dụng.

Một lĩnh vực khác đang ngày càng quan trọng là các thuật toán thống kê và số học (statistical and numerical algorithms), vốn cần thiết cho các ứng dụng machine learning (học máy) như hệ thống phân loại (classification) và hệ thống gợi ý (recommendation system). Các hiện thực có thể tái sử dụng đang xuất hiện: ví dụ, Mahout hiện thực nhiều thuật toán machine learning trên nền MapReduce, Spark, và Flink, trong khi MADlib hiện thực chức năng tương tự bên trong một relational MPP database (Apache HAWQ) [54].

Cũng hữu ích là các thuật toán không gian (spatial algorithms) như k-nearest neighbors (k láng giềng gần nhất) [80], thuật toán này tìm kiếm các mục gần với một mục cho trước trong một không gian đa chiều (multi-dimensional space) nào đó — một dạng tìm kiếm tương đồng (similarity search). Tìm kiếm xấp xỉ (approximate search) cũng quan trọng đối với các thuật toán phân tích bộ gen (genome analysis algorithms), vốn cần tìm các chuỗi (string) tương tự nhưng không giống hệt nhau [81].

Các batch processing engine đang được dùng cho việc thực thi phân tán (distributed execution) các thuật toán từ một phạm vi lĩnh vực ngày càng rộng. Khi các hệ thống batch processing có thêm chức năng tích hợp sẵn (built-in functionality) và các toán tử khai báo cấp cao (high-level declarative operator), và khi các MPP database trở nên dễ lập trình hơn và linh hoạt hơn, hai bên bắt đầu trông giống nhau hơn: rốt cuộc, chúng đều chỉ là các hệ thống để lưu trữ và xử lý dữ liệu.
## Tóm tắt (Summary)

Trong chương này chúng ta đã khám phá chủ đề batch processing (xử lý theo lô). Chúng ta bắt đầu bằng việc nhìn vào các công cụ Unix như `awk`, `grep`, và `sort`, và chúng ta đã thấy triết lý thiết kế của những công cụ đó được mang tiếp như thế nào vào MapReduce và các dataflow engine (engine luồng dữ liệu) mới hơn. Một số trong những nguyên tắc thiết kế đó là: input là immutable (bất biến), output được dự định trở thành input cho một chương trình khác (mà ta chưa biết trước), và những vấn đề phức tạp được giải quyết bằng cách kết hợp những công cụ nhỏ "làm tốt một việc".

Trong thế giới Unix, giao diện thống nhất (uniform interface) cho phép một chương trình được kết hợp với một chương trình khác là files và pipes; trong MapReduce, giao diện đó là một distributed filesystem (hệ thống tệp phân tán). Chúng ta đã thấy rằng các dataflow engine bổ sung cơ chế vận chuyển dữ liệu kiểu pipe của riêng chúng để tránh việc materializing (hiện thực hóa, tức ghi xuống lưu trữ) trạng thái trung gian vào distributed filesystem, nhưng input ban đầu và output cuối cùng của một job (tác vụ) thì vẫn thường là HDFS.

Hai vấn đề chính mà các framework distributed batch processing (xử lý theo lô phân tán) cần giải quyết là:

#### Partitioning (phân vùng)

Trong MapReduce, các mapper được phân vùng theo các block của file input. Output của các mapper được repartition (phân vùng lại), sort (sắp xếp), và merge (gộp) thành một số lượng có thể cấu hình được các partition của reducer. Mục đích của quá trình này là đưa tất cả dữ liệu liên quan với nhau — ví dụ, tất cả các record có cùng key — về cùng một chỗ.

Các dataflow engine hậu MapReduce (post-MapReduce) cố tránh việc sorting trừ khi nó thật sự cần thiết, nhưng ngoài điều đó thì chúng dùng một cách tiếp cận đại khái tương tự đối với partitioning.

#### Fault tolerance (khả năng chịu lỗi)

MapReduce thường xuyên ghi xuống đĩa, điều này giúp dễ dàng phục hồi sau một task bị lỗi riêng lẻ mà không phải khởi động lại toàn bộ job, nhưng lại làm chậm quá trình thực thi trong trường hợp không có lỗi. Các dataflow engine thực hiện ít materialization trạng thái trung gian hơn và giữ nhiều thứ trong bộ nhớ (in memory) hơn, điều này có nghĩa là chúng cần phải recompute (tính toán lại) nhiều dữ liệu hơn nếu một node bị lỗi. Các operator có tính deterministic (xác định) làm giảm lượng dữ liệu cần được tính toán lại.

> _**Giải thích:** Hãy hình dung bạn đang giải một bài toán dài bằng giấy nháp. MapReduce giống như người viết lại kết quả từng bước ra một tờ giấy sạch và cất đi — nếu bị gián đoạn ở bước nào, bạn chỉ cần làm lại bước đó, nhưng việc chép ra giấy liên tục khiến bạn chậm. Dataflow engine giống như nhẩm nhiều bước trong đầu cho nhanh — nhưng nếu bị quên (node lỗi), bạn phải tính lại từ chỗ còn nhớ được. "Deterministic" nghĩa là cùng input luôn ra cùng output, nên tính lại sẽ ra đúng kết quả cũ, giúp việc khôi phục an toàn._

Chúng ta đã thảo luận một số thuật toán join cho MapReduce, mà phần lớn trong số đó cũng được dùng nội bộ trong các MPP database (cơ sở dữ liệu xử lý song song khối lớn — Massively Parallel Processing) và các dataflow engine. Chúng cũng minh họa rất tốt cách thức hoạt động của các thuật toán có phân vùng (partitioned algorithm):

#### Sort-merge joins

Mỗi input đang được join sẽ đi qua một mapper để trích xuất join key (khóa join). Bằng việc partitioning, sorting, và merging, tất cả các record có cùng key cuối cùng đều được đưa về cùng một lần gọi của reducer. Hàm này sau đó có thể xuất ra các record đã được join.

#### Broadcast hash joins

Một trong hai input của join có kích thước nhỏ, vì vậy nó không được phân vùng và có thể được nạp toàn bộ vào một hash table (bảng băm). Như vậy, bạn có thể khởi động một mapper cho mỗi partition của input lớn của join, nạp hash table cho input nhỏ vào trong mỗi mapper, và rồi quét qua input lớn từng record một, truy vấn hash table cho mỗi record.

#### Partitioned hash joins

Nếu hai input của join được phân vùng theo cùng một cách (dùng cùng key, cùng hash function, và cùng số lượng partition), thì cách tiếp cận dùng hash table có thể được dùng độc lập cho từng partition.

Các engine distributed batch processing có một mô hình lập trình bị giới hạn một cách có chủ đích: các hàm callback (chẳng hạn như mapper và reducer) được giả định là stateless (không trạng thái) và không có side effect (tác dụng phụ) nào nhìn thấy được từ bên ngoài ngoài output được chỉ định của chúng. Sự giới hạn này cho phép framework giấu đi một số vấn đề khó của hệ thống phân tán đằng sau lớp trừu tượng của nó: khi đối mặt với crash và sự cố mạng, các task có thể được thử lại (retry) một cách an toàn, và output từ bất kỳ task nào bị lỗi đều bị loại bỏ. Nếu có nhiều task cho một partition cùng thành công, chỉ một trong số đó thực sự làm cho output của mình trở nên nhìn thấy được.

Nhờ vào framework, đoạn code của bạn trong một job batch processing không cần phải lo lắng về việc triển khai các cơ chế fault-tolerance: framework có thể đảm bảo rằng output cuối cùng của một job là giống hệt như khi không có lỗi nào xảy ra, dù cho trên thực tế có lẽ đã có nhiều task khác nhau phải được thử lại. Những ngữ nghĩa đáng tin cậy (reliable semantics) này mạnh hơn nhiều so với những gì bạn thường có ở các dịch vụ online (online service) vốn xử lý các request của người dùng và ghi vào database như một side effect của việc xử lý một request.

Đặc điểm phân biệt của một job batch processing là nó đọc một số dữ liệu input và tạo ra một số dữ liệu output, mà không sửa đổi input — nói cách khác, output được dẫn xuất (derived) từ input. Một cách quan trọng, dữ liệu input là bounded (có giới hạn): nó có một kích thước cố định, đã biết (ví dụ, nó gồm một tập các file log tại một thời điểm nào đó, hoặc một snapshot — ảnh chụp tại một thời điểm — về nội dung của một database). Bởi vì nó có giới hạn, một job biết được khi nào nó đã đọc xong toàn bộ input, và do đó một job rốt cuộc sẽ hoàn thành khi nó làm xong việc.

Ở chương tiếp theo, chúng ta sẽ chuyển sang stream processing (xử lý luồng), trong đó input là unbounded (không giới hạn) — tức là, bạn vẫn có một job, nhưng input của nó là những luồng dữ liệu không bao giờ kết thúc. Trong trường hợp này, một job không bao giờ hoàn thành, bởi vì tại bất kỳ thời điểm nào vẫn có thể còn nhiều việc đang đến. Chúng ta sẽ thấy rằng stream processing và batch processing tương tự nhau ở một số khía cạnh, nhưng giả định về các luồng không giới hạn cũng thay đổi rất nhiều thứ về cách chúng ta xây dựng các hệ thống.
