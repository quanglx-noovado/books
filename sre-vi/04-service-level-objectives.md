# Chương 4 · Service Level Objectives (SLO — Mục tiêu mức dịch vụ)

> Bản dịch tiếng Việt sách **"Site Reliability Engineering"** (Google, O'Reilly 2016). Dịch **đầy đủ, không lược bỏ** (đã qua bước verify đối chiếu); giữ nguyên thuật ngữ kỹ thuật/SRE tiếng Anh (SLI, SLO, SLA, indicator, objective, agreement, availability…), kèm giải thích _in nghiêng_ ở chỗ cần ngữ cảnh. Dùng cho mục đích học cá nhân.



_Tác giả: Chris Jones, John Wilkes, và Niall Murphy, cùng với Cody Smith_
_Biên tập: Betsy Beyer_

Không thể nào quản lý một service một cách đúng đắn — chưa nói đến quản lý cho tốt — nếu không hiểu được những hành vi (behavior) nào thực sự quan trọng đối với service đó, và làm thế nào để đo lường cũng như đánh giá những hành vi ấy. Với mục tiêu này, chúng ta muốn định nghĩa và cung cấp một mức service (level of service) nhất định cho người dùng của mình, bất kể họ dùng một API nội bộ hay một sản phẩm công khai.

Chúng ta dùng trực giác, kinh nghiệm, và sự thấu hiểu những gì người dùng mong muốn để định nghĩa các service level indicator (SLI — chỉ số mức dịch vụ), objective (SLO — mục tiêu mức dịch vụ), và agreement (SLA — thỏa thuận mức dịch vụ). Những phép đo này mô tả các thuộc tính cơ bản của những metric quan trọng, những giá trị mà chúng ta muốn các metric đó đạt được, và cách chúng ta sẽ phản ứng nếu không thể cung cấp đúng mức service được kỳ vọng. Suy cho cùng, việc chọn ra các metric phù hợp giúp thúc đẩy hành động đúng đắn khi có điều gì đó trục trặc, đồng thời cũng mang lại cho một đội SRE sự tự tin rằng service đang khỏe mạnh.

Chương này mô tả khung tư duy (framework) mà chúng ta dùng để vật lộn với các vấn đề về mô hình hóa metric, lựa chọn metric, và phân tích metric. Phần lớn nội dung giải thích này sẽ khá trừu tượng nếu thiếu một ví dụ, nên chúng ta sẽ dùng service Shakespeare được phác họa trong mục "Shakespeare: A Sample Service" (trang 20) để minh họa cho các luận điểm chính.

## Thuật ngữ về mức service (Service Level Terminology)

Nhiều độc giả có lẽ đã quen với khái niệm SLA, nhưng các thuật ngữ SLI và SLO cũng rất đáng được định nghĩa cẩn thận, bởi trong cách dùng thông thường, thuật ngữ SLA bị "quá tải" về nghĩa và đã mang theo nhiều ý nghĩa khác nhau tùy theo ngữ cảnh. Chúng ta muốn tách bạch những ý nghĩa đó ra để được rõ ràng.

### Indicators (Chỉ số — SLI)

Một SLI là một service level indicator (chỉ số mức dịch vụ) — một thước đo định lượng được định nghĩa cẩn thận về một khía cạnh nào đó của mức service đang được cung cấp.

Hầu hết các service đều xem request latency — khoảng thời gian cần để trả về một response cho một request — là một SLI quan trọng. Các SLI phổ biến khác bao gồm error rate (tỷ lệ lỗi), thường được biểu diễn dưới dạng một phần (fraction) trong tổng số request nhận được, và system throughput (thông lượng hệ thống), thường được đo bằng số request mỗi giây. Các phép đo này thường được tổng hợp (aggregate): nghĩa là, dữ liệu thô được thu thập trong một khung thời gian đo (measurement window) rồi được biến đổi thành một rate (tỷ suất), average (giá trị trung bình), hoặc percentile (phân vị). Lý tưởng nhất, SLI đo trực tiếp một mức service mà ta quan tâm, nhưng đôi khi chỉ có sẵn một đại lượng thay thế (proxy) vì phép đo mong muốn có thể khó thu thập hoặc khó diễn giải. Ví dụ, client-side latency (độ trễ phía client) thường là metric phản ánh trải nghiệm người dùng tốt hơn, nhưng có thể ta chỉ có khả năng đo latency ở phía server.

Một loại SLI khác quan trọng đối với các SRE là availability (tính sẵn sàng), tức là tỷ lệ thời gian mà một service còn dùng được. Nó thường được định nghĩa theo tỷ lệ các request đúng định dạng (well-formed) được xử lý thành công, đôi khi gọi là yield (tỷ lệ thành công). (Durability — độ bền dữ liệu, tức khả năng dữ liệu được giữ lại qua một khoảng thời gian dài — cũng quan trọng tương đương đối với các hệ thống lưu trữ dữ liệu.) Mặc dù availability 100% là điều bất khả thi, nhưng availability gần-100% thường khá dễ đạt được, và ngành công nghiệp này thường biểu diễn các giá trị high-availability (tính sẵn sàng cao) theo số lượng "số chín" (nines) trong tỷ lệ phần trăm availability. Ví dụ, các mức availability 99% và 99,999% có thể được gọi lần lượt là availability "2 số chín" (2 nines) và "5 số chín" (5 nines), và mục tiêu công bố hiện tại cho availability của Google Compute Engine là "ba số chín rưỡi" (three and a half nines) — tức 99,95% availability.

> _**Giải thích:** "Số chín" là cách nói tắt cho độ sẵn sàng. Mỗi "số chín" thêm vào làm giảm thời gian chết (downtime) cho phép đi khoảng 10 lần. "2 nines" (99%) cho phép service chết tới ~3,65 ngày/năm; "3 nines" (99,9%) chỉ còn ~8,76 giờ/năm; "5 nines" (99,999%) chỉ còn ~5,26 phút/năm. Giống như đặt mục tiêu cho một cửa hàng: mở cửa 99% thời gian nghe có vẻ tốt, nhưng thực ra mỗi năm vẫn đóng cửa gần 4 ngày — càng nhiều "số chín", càng gần với "không bao giờ đóng cửa", và càng đắt đỏ để duy trì._

### Objectives (Mục tiêu — SLO)

Một SLO là một service level objective (mục tiêu mức dịch vụ): một giá trị mục tiêu, hoặc một khoảng giá trị, cho một mức service được đo bằng một SLI. Do đó, một cấu trúc tự nhiên cho các SLO là SLI ≤ mục tiêu (target), hoặc cận dưới (lower bound) ≤ SLI ≤ cận trên (upper bound). Ví dụ, chúng ta có thể quyết định rằng mình sẽ trả về kết quả tìm kiếm Shakespeare một cách "nhanh", bằng cách áp dụng một SLO rằng request latency trung bình khi tìm kiếm của chúng ta phải nhỏ hơn 100 mili-giây.

Việc chọn một SLO phù hợp là điều phức tạp. Trước hết, không phải lúc nào bạn cũng được quyền chọn giá trị của nó! Đối với các HTTP request đến từ thế giới bên ngoài tới service của bạn, metric queries per second (QPS — số truy vấn mỗi giây) về cơ bản được quyết định bởi mong muốn của người dùng, và bạn thực sự không thể đặt một SLO cho nó.

Mặt khác, bạn có thể nói rằng bạn muốn latency trung bình của mỗi request nằm dưới 100 mili-giây, và việc đặt ra một mục tiêu như vậy, đến lượt nó, có thể thôi thúc bạn viết frontend với đủ kiểu hành vi low-latency (độ trễ thấp), hoặc mua một số loại thiết bị low-latency nhất định. (100 mili-giây hiển nhiên là một giá trị tùy ý, nhưng nhìn chung các con số latency thấp hơn thì tốt hơn. Có những lý do tuyệt vời để tin rằng nhanh thì tốt hơn chậm, và rằng latency mà người dùng cảm nhận khi vượt quá một số ngưỡng nhất định thực sự khiến người ta rời bỏ — xem "Speed Matters" [Bru09] để biết thêm chi tiết.)

Một lần nữa, điều này tinh tế hơn so với vẻ ngoài thoạt nhìn của nó, ở chỗ hai SLI đó — QPS và latency — có thể được liên kết với nhau ở hậu trường: QPS cao hơn thường dẫn đến latency lớn hơn, và việc các service có một "vách đá hiệu năng" (performance cliff) khi vượt qua một ngưỡng tải (load threshold) nào đó là chuyện thường gặp.

> _**Giải thích:** "Performance cliff" (vách đá hiệu năng) là hiện tượng hệ thống chạy ổn cho đến một mức tải nào đó, rồi đột ngột sụp đổ về hiệu năng thay vì xuống dốc từ từ. Giống như một cây cầu chịu được xe đến một trọng tải giới hạn: dưới ngưỡng đó vẫn vững, nhưng quá ngưỡng một chút là sập hẳn chứ không cong dần. Vì vậy QPS và latency không độc lập — đẩy QPS lên quá cao có thể làm latency tăng vọt._

Việc chọn và công bố các SLO cho người dùng sẽ thiết lập kỳ vọng về cách một service sẽ vận hành như thế nào. Chiến lược này có thể làm giảm những lời phàn nàn vô căn cứ gửi tới chủ sở hữu service, chẳng hạn như phàn nàn rằng service chạy chậm. Nếu không có một SLO tường minh, người dùng thường tự hình thành niềm tin riêng của họ về mức hiệu năng mong muốn, mà niềm tin đó có thể chẳng liên quan gì đến niềm tin của những người thiết kế và vận hành service. Động lực học này có thể dẫn đến cả tình trạng quá-phụ-thuộc (over-reliance) vào service — khi người dùng lầm tưởng rằng một service sẽ sẵn sàng hơn so với thực tế (như đã xảy ra với Chubby: xem "The Global Chubby Planned Outage") — lẫn tình trạng dưới-phụ-thuộc (under-reliance), khi những người dùng tiềm năng tin rằng một hệ thống chập chờn và kém tin cậy hơn so với thực tế.

> **The Global Chubby Planned Outage (Sự cố ngừng dịch vụ Chubby toàn cầu có chủ đích)**
>
> _Tác giả: Marc Alvidrez_
>
> Chubby [Bur06] là lock service (dịch vụ khóa) của Google dành cho các hệ thống phân tán có liên kết lỏng (loosely coupled distributed systems). Trong trường hợp triển khai toàn cầu (global), chúng ta phân bố các instance của Chubby sao cho mỗi replica nằm ở một vùng địa lý khác nhau. Theo thời gian, chúng ta phát hiện rằng các sự cố hỏng hóc của instance global của Chubby luôn đều đặn gây ra các service outage (sự cố ngừng dịch vụ), nhiều trong số đó hiển hiện ra tận end user. Hóa ra, các sự cố Chubby global thực sự xảy ra hiếm đến mức các chủ sở hữu service bắt đầu thêm các dependency (sự phụ thuộc) vào Chubby với giả định rằng nó sẽ không bao giờ ngừng hoạt động. Độ tin cậy cao của nó tạo ra một cảm giác an toàn giả tạo, bởi vì các service này không thể vận hành đúng đắn khi Chubby không sẵn sàng, dù điều đó hiếm khi xảy ra đến đâu đi nữa.
>
> Cách giải quyết cho kịch bản Chubby này khá thú vị: SRE bảo đảm rằng Chubby global đạt được — chứ không vượt quá một cách đáng kể — service level objective của nó. Trong bất kỳ quý nào, nếu một sự cố thực sự đã không kéo availability xuống dưới mục tiêu, thì một outage có kiểm soát sẽ được tạo ra một cách nhân tạo bằng cách cố ý hạ hệ thống xuống. Bằng cách này, chúng ta có thể "xả" (flush out) những dependency phi lý vào Chubby ngay sau khi chúng vừa được thêm vào. Làm như vậy buộc các chủ sở hữu service phải đối diện với thực tế của các hệ thống phân tán sớm hơn là muộn.

> _**Giải thích:** Đây là một nghịch lý nổi tiếng trong SRE: một service "quá đáng tin cậy" lại nguy hiểm, vì người khác sẽ ngầm coi nó là không bao giờ hỏng và xây dựng hệ thống của mình mà không hề có phương án dự phòng. Khi nó hỏng (mà thứ gì rồi cũng sẽ có lúc hỏng), toàn bộ chuỗi phụ thuộc sụp đổ theo. Giải pháp của Google nghe phản trực giác: cố ý làm Chubby "hỏng" định kỳ cho vừa đúng mức SLO, để mọi người luôn nhớ rằng nó CÓ THỂ hỏng và phải tự chuẩn bị. Giống như một tòa nhà diễn tập báo cháy định kỳ: không phải vì muốn cháy, mà để không ai quên mất lối thoát hiểm._

### Agreements (Thỏa thuận — SLA)

Cuối cùng, các SLA là service level agreement (thỏa thuận mức dịch vụ): một hợp đồng tường minh hoặc ngầm định với người dùng của bạn, trong đó bao gồm các hệ quả của việc đáp ứng (hoặc không đáp ứng) các SLO mà nó chứa. Các hệ quả này dễ nhận ra nhất khi chúng mang tính tài chính — một khoản hoàn tiền (rebate) hoặc một khoản phạt (penalty) — nhưng chúng cũng có thể mang nhiều hình thức khác. Một cách dễ dàng để phân biệt SLO với SLA là đặt câu hỏi "điều gì xảy ra nếu các SLO không được đáp ứng?": nếu không có hệ quả tường minh nào, thì gần như chắc chắn bạn đang nhìn vào một SLO.¹

SRE thường không tham gia vào việc xây dựng các SLA, bởi vì các SLA gắn chặt với các quyết định kinh doanh và sản phẩm. Tuy nhiên, SRE có tham gia vào việc giúp tránh kích hoạt những hệ quả của các SLO bị bỏ lỡ. Họ cũng có thể giúp định nghĩa các SLI: hiển nhiên là cần phải có một cách khách quan để đo lường các SLO trong thỏa thuận, nếu không thì sẽ phát sinh tranh cãi.

Google Search là một ví dụ về một service quan trọng nhưng không có SLA dành cho công chúng: chúng ta muốn mọi người sử dụng Search một cách trơn tru và hiệu quả nhất có thể, nhưng chúng ta chưa hề ký một hợp đồng nào với cả thế giới. Dẫu vậy, vẫn có những hệ quả nếu Search không sẵn sàng — sự không-sẵn-sàng (unavailability) dẫn đến tổn hại danh tiếng của chúng ta, cũng như sụt giảm doanh thu quảng cáo. Nhiều service khác của Google, chẳng hạn như Google for Work, lại có các SLA tường minh với người dùng của họ. Bất kể một service cụ thể có SLA hay không, thì việc định nghĩa các SLI và SLO rồi dùng chúng để quản lý service vẫn rất có giá trị.

Lý thuyết thì nói đến đây là đủ — giờ hãy đến với phần trải nghiệm thực tế.

## Indicators trong thực tế (Indicators in Practice)

Vì chúng ta đã lập luận xong cho lý do tại sao việc chọn các metric phù hợp để đo lường service của bạn lại quan trọng, vậy thì bạn làm thế nào để bắt tay vào việc xác định những metric nào là có ý nghĩa đối với service hay hệ thống của mình?

### Bạn và người dùng của bạn quan tâm đến điều gì? (What Do You and Your Users Care About?)

Bạn không nên dùng mọi metric mà bạn có thể theo dõi trong hệ thống monitoring của mình làm một SLI; sự thấu hiểu về điều người dùng muốn từ hệ thống sẽ định hướng cho việc lựa chọn một cách sáng suốt một vài chỉ số. Chọn quá nhiều chỉ số khiến cho việc dành đúng mức độ chú ý cho những chỉ số thực sự quan trọng trở nên khó khăn, trong khi chọn quá ít có thể khiến những hành vi đáng kể của hệ thống không được xem xét. Chúng ta thường thấy rằng chỉ cần một nhúm các chỉ số đại diện là đủ để đánh giá và lập luận về sức khỏe của một hệ thống.

Xét theo các SLI mà chúng thấy phù hợp, các service có xu hướng rơi vào một số nhóm rộng:

- **Các hệ thống phục vụ hướng tới người dùng (user-facing serving systems)**, chẳng hạn như các frontend tìm kiếm Shakespeare, nhìn chung quan tâm đến availability, latency, và throughput. Nói cách khác: Chúng ta có thể đáp ứng request không? Mất bao lâu để đáp ứng? Có thể xử lý được bao nhiêu request?
- **Các hệ thống lưu trữ (storage systems)** thường nhấn mạnh vào latency, availability, và durability. Nói cách khác: Đọc hoặc ghi dữ liệu mất bao lâu? Chúng ta có thể truy cập dữ liệu theo yêu cầu không? Dữ liệu có còn ở đó khi chúng ta cần đến không? Xem Chương 26 để có một phần thảo luận mở rộng về các vấn đề này.
- **Các hệ thống dữ liệu lớn (big data systems)**, chẳng hạn như các data processing pipeline (đường ống xử lý dữ liệu), có xu hướng quan tâm đến throughput và end-to-end latency (độ trễ từ đầu đến cuối). Nói cách khác: Có bao nhiêu dữ liệu đang được xử lý? Dữ liệu mất bao lâu để đi từ lúc nạp vào (ingestion) đến lúc hoàn tất (completion)? (Một số pipeline cũng có thể có các mục tiêu về latency cho từng processing stage — giai đoạn xử lý — riêng lẻ.)
- **Mọi hệ thống đều nên quan tâm đến correctness (tính đúng đắn)**: đã trả về câu trả lời đúng chưa, đã truy xuất đúng dữ liệu chưa, đã thực hiện đúng phép phân tích chưa? Correctness quan trọng để theo dõi như một chỉ báo cho sức khỏe của hệ thống, mặc dù nó thường là một thuộc tính của dữ liệu trong hệ thống chứ không phải của bản thân hạ tầng (infrastructure), và do đó thường không phải là trách nhiệm mà SRE phải đáp ứng.

---

¹ Hầu hết mọi người thực ra muốn nói "SLO" khi họ nói "SLA". Một dấu hiệu nhận biết: nếu ai đó nói về một "vi phạm SLA" (SLA violation), thì gần như chắc chắn họ đang nói về một SLO bị bỏ lỡ. Một vi phạm SLA thực sự có thể châm ngòi cho một vụ kiện ra tòa vì vi phạm hợp đồng (breach of contract).


## Thu thập các Indicator (Collecting Indicators)

Nhiều metric indicator được thu thập một cách tự nhiên nhất ở phía server, bằng một monitoring system (hệ thống giám sát) như Borgmon (xem Chương 10) hoặc Prometheus, hoặc bằng việc phân tích log định kỳ — ví dụ, số lượng response HTTP 500 tính theo tỷ lệ trên tổng số request. Tuy nhiên, một số hệ thống nên được trang bị thêm việc thu thập ở phía client (client-side collection), bởi vì việc không đo lường hành vi tại phía client có thể bỏ sót một loạt vấn đề ảnh hưởng đến người dùng nhưng lại không ảnh hưởng đến các metric phía server. Ví dụ, nếu chỉ tập trung vào response latency (độ trễ phản hồi) của backend tìm kiếm Shakespeare thì có thể bỏ sót độ trễ kém mà người dùng cảm nhận do các vấn đề với JavaScript của trang web: trong trường hợp này, việc đo xem một trang mất bao lâu để trở nên dùng được (usable) trong trình duyệt là một đại lượng đại diện (proxy) tốt hơn cho trải nghiệm thực tế của người dùng.

> _**Giải thích:** Đo ở phía server giống như nhà bếp tính thời gian từ lúc nhận order đến lúc món ăn rời bếp — nhanh, đẹp số liệu. Nhưng thực khách lại trải nghiệm thời gian từ lúc gọi món đến lúc món bày ra bàn và ăn được; nếu người bưng bê (JavaScript trên trình duyệt) chậm, bếp vẫn "đạt KPI" mà khách vẫn bực. Vì vậy nhiều khi phải đo ngay tại phía client._

## Tổng hợp dữ liệu (Aggregation)

Để đơn giản và dễ dùng, chúng ta thường tổng hợp (aggregate) các phép đo thô. Việc này cần được làm một cách cẩn thận.

Một số metric thoạt nhìn có vẻ đơn giản, như số lượng request mỗi giây được phục vụ, nhưng ngay cả phép đo tưởng chừng đơn giản này cũng ngầm tổng hợp dữ liệu trong khoảng thời gian đo (measurement window). Phép đo được lấy mỗi giây một lần, hay bằng cách lấy trung bình số request trong một phút? Cách sau có thể che giấu các mức request rate (tốc độ request) tức thời cao hơn nhiều trong những đợt bùng phát (burst) chỉ kéo dài vài giây. Hãy xét một hệ thống phục vụ 200 request/s trong các giây có số thứ tự chẵn, và 0 request trong các giây còn lại. Nó có cùng tải trung bình (average load) với một hệ thống phục vụ ổn định 100 request/s, nhưng lại có tải tức thời (instantaneous load) lớn gấp đôi mức trung bình. Tương tự, việc lấy trung bình request latency nghe có vẻ hấp dẫn, nhưng lại che mất một chi tiết quan trọng: hoàn toàn có khả năng hầu hết các request đều nhanh, nhưng một phần đuôi dài (long tail) các request lại chậm hơn rất, rất nhiều.

Phần lớn các metric nên được hình dung là các phân phối (distribution) chứ không phải là các giá trị trung bình. Ví dụ, với một latency SLI, một số request sẽ được phục vụ nhanh, trong khi những request khác chắc chắn sẽ mất nhiều thời gian hơn — đôi khi lâu hơn rất nhiều. Một giá trị trung bình đơn giản có thể che giấu các tail latency (độ trễ ở phần đuôi) này, cũng như các thay đổi của chúng. Hình 4-1 đưa ra một ví dụ: mặc dù một request điển hình được phục vụ trong khoảng 50 ms, nhưng 5% số request lại chậm gấp 20 lần! Việc monitoring và alerting (cảnh báo) chỉ dựa trên latency trung bình sẽ cho thấy không có thay đổi gì về hành vi trong suốt cả ngày, trong khi thực tế có những thay đổi đáng kể ở tail latency (đường trên cùng).

_(Hình 4-1: Latency ở phân vị (percentile) thứ 50, 85, 95 và 99 của một hệ thống. Lưu ý rằng trục Y có thang đo logarit (logarithmic scale).)_

Việc sử dụng các percentile (phân vị) cho indicator cho phép bạn xem xét hình dạng của phân phối và các thuộc tính khác nhau của nó: một percentile bậc cao, chẳng hạn percentile thứ 99 hoặc 99,9, cho bạn thấy một giá trị xấu nhất (worst-case) hợp lý, trong khi việc dùng percentile thứ 50 (còn gọi là trung vị — median) nhấn mạnh trường hợp điển hình. Phương sai (variance) trong thời gian phản hồi càng lớn thì trải nghiệm của người dùng điển hình càng bị ảnh hưởng bởi hành vi long-tail, một hiệu ứng càng trở nên trầm trọng khi tải cao do các hiệu ứng xếp hàng (queuing). Các nghiên cứu người dùng đã cho thấy rằng người ta thường thích một hệ thống chậm hơn một chút hơn là một hệ thống có phương sai cao về thời gian phản hồi, nên một số SRE team chỉ tập trung vào các giá trị percentile cao, với lập luận rằng nếu hành vi ở percentile thứ 99,9 đã tốt thì trải nghiệm điển hình chắc chắn cũng sẽ tốt.

> _**Giải thích:** Trung bình giấu đuôi. Tưởng tượng xếp hàng ở quầy: phần lớn người được phục vụ trong 50 ms, nhưng cứ 20 người lại có 1 người chờ 1 giây. Lấy trung bình thì con số đẹp, nhưng nhóm xui xẻo đó mới là người la làng. Percentile thứ 99,9 chính là "người chờ lâu nhất trong 1000 người" — chăm lo cho họ thì cả đám đông còn lại đương nhiên ổn._

> ### Một lưu ý về các ngụy biện thống kê (A Note on Statistical Fallacies)
>
> Chúng tôi nhìn chung thích làm việc với các percentile hơn là với giá trị trung bình (mean — trung bình cộng số học) của một tập giá trị. Làm như vậy giúp ta có thể xem xét phần đuôi dài (long tail) của các điểm dữ liệu, vốn thường có đặc tính khác biệt đáng kể (và thú vị hơn) so với mức trung bình. Do bản chất nhân tạo của các hệ thống máy tính, các điểm dữ liệu thường bị lệch (skewed) — chẳng hạn, không request nào có thể có phản hồi trong dưới 0 ms, và một timeout ở mức 1.000 ms có nghĩa là không thể có phản hồi thành công nào với giá trị lớn hơn mức timeout đó. Hệ quả là chúng ta không thể giả định rằng mean và median là như nhau — hay thậm chí là gần nhau!
>
> Chúng tôi cố gắng không giả định rằng dữ liệu của mình tuân theo phân phối chuẩn (normally distributed) khi chưa kiểm chứng điều đó trước, đề phòng trường hợp một số trực giác và xấp xỉ tiêu chuẩn không còn đúng nữa. Ví dụ, nếu phân phối không như mong đợi, thì một tiến trình thực hiện hành động khi thấy các điểm ngoại lai (outlier) — ví dụ, khởi động lại một server có request latency cao — có thể làm việc này quá thường xuyên, hoặc không đủ thường xuyên.

## Chuẩn hóa các Indicator (Standardize Indicators)

Chúng tôi khuyến nghị bạn nên chuẩn hóa (standardize) các định nghĩa chung cho SLI để không phải suy luận lại từ những nguyên lý đầu tiên (first principles) trong mỗi lần. Bất kỳ đặc tính nào tuân theo các template định nghĩa tiêu chuẩn đều có thể được lược bỏ khỏi đặc tả của một SLI riêng lẻ, ví dụ:

- Khoảng tổng hợp (Aggregation intervals): "Lấy trung bình trong 1 phút"
- Vùng tổng hợp (Aggregation regions): "Tất cả các task trong một cluster"
- Tần suất thực hiện các phép đo: "Mỗi 10 giây"
- Những request nào được tính vào: "Các HTTP GET từ các black-box monitoring job"
- Cách dữ liệu được thu thập: "Thông qua hệ thống monitoring của chúng ta, đo tại server"
- Độ trễ truy cập dữ liệu (Data-access latency): "Thời gian đến byte cuối cùng (time to last byte)"

Để tiết kiệm công sức, hãy xây dựng một bộ template SLI có thể tái sử dụng cho mỗi metric thông dụng; những template này cũng giúp mọi người dễ hiểu hơn một SLI cụ thể có nghĩa là gì.

## Các Objective trong thực tế (Objectives in Practice)

Hãy bắt đầu bằng việc suy nghĩ về (hoặc đi tìm hiểu!) điều mà người dùng của bạn quan tâm, chứ không phải điều mà bạn có thể đo. Thường thì điều người dùng quan tâm lại khó hoặc không thể đo được, nên cuối cùng bạn sẽ phải xấp xỉ nhu cầu của người dùng theo một cách nào đó. Tuy nhiên, nếu bạn chỉ đơn thuần bắt đầu từ những gì dễ đo, thì cuối cùng bạn sẽ có những SLO ít hữu ích hơn. Vì vậy, đôi khi chúng tôi nhận thấy rằng làm ngược lại — đi từ các objective (mục tiêu) mong muốn ngược về các indicator cụ thể — lại hiệu quả hơn so với việc chọn các indicator trước rồi mới nghĩ ra các target (chỉ tiêu).

## Định nghĩa các Objective (Defining Objectives)

Để đạt độ rõ ràng tối đa, SLO nên đặc tả cách chúng được đo và các điều kiện mà chúng có hiệu lực. Chẳng hạn, ta có thể phát biểu như sau (dòng thứ hai giống dòng thứ nhất, nhưng dựa vào các giá trị mặc định của SLI ở mục trước để loại bỏ sự dư thừa):

- 99% (lấy trung bình trong 1 phút) các lời gọi Get RPC sẽ hoàn thành trong dưới 100 ms (đo trên tất cả các backend server).
- 99% các lời gọi Get RPC sẽ hoàn thành trong dưới 100 ms.

Nếu hình dạng của các đường cong hiệu năng (performance curve) là quan trọng, thì bạn có thể đặc tả nhiều SLO target:

- 90% các lời gọi Get RPC sẽ hoàn thành trong dưới 1 ms.
- 99% các lời gọi Get RPC sẽ hoàn thành trong dưới 10 ms.
- 99,9% các lời gọi Get RPC sẽ hoàn thành trong dưới 100 ms.

Nếu bạn có những người dùng với khối lượng công việc (workload) không đồng nhất — chẳng hạn một pipeline xử lý hàng loạt (bulk processing pipeline) quan tâm đến throughput (thông lượng) và một client tương tác (interactive client) quan tâm đến latency — thì có thể sẽ phù hợp khi định nghĩa các objective riêng cho từng lớp workload:

- 95% các lời gọi Set RPC của các throughput client sẽ hoàn thành trong < 1 s.
- 99% các lời gọi Set RPC của các latency client với payload < 1 kB sẽ hoàn thành trong < 10 ms.

Việc khăng khăng đòi SLO phải được đáp ứng 100% thời gian là vừa phi thực tế vừa không nên: làm vậy có thể làm giảm tốc độ đổi mới (innovation) và triển khai (deployment), đòi hỏi các giải pháp đắt đỏ và quá thận trọng, hoặc cả hai. Thay vào đó, tốt hơn là cho phép một error budget (ngân sách lỗi) — tức là một tỷ lệ mà SLO được phép không đạt — và theo dõi tỷ lệ đó theo ngày hoặc theo tuần. Ban lãnh đạo cấp cao có lẽ cũng sẽ muốn có một đánh giá theo tháng hoặc theo quý. (Một error budget thực ra chỉ là một SLO về việc đáp ứng các SLO khác!)

Tỷ lệ SLO không đạt là một indicator hữu ích về tình trạng "sức khỏe" của dịch vụ theo cảm nhận của người dùng (user-perceived health). Việc theo dõi các SLO (và các vi phạm SLO — SLO violation) theo ngày hoặc theo tuần là hữu ích để thấy được xu hướng và nhận được cảnh báo sớm về các vấn đề tiềm tàng trước khi chúng xảy ra. Ban lãnh đạo cấp cao có lẽ cũng sẽ muốn có một đánh giá theo tháng hoặc theo quý.

Tỷ lệ vi phạm SLO có thể được so sánh với error budget (xem "Động lực cho Error Budget" — "Motivation for Error Budgets" ở trang 33), và khoảng chênh lệch giữa chúng được dùng làm đầu vào cho quy trình quyết định khi nào thì rollout (triển khai ra production) các bản release mới.



### Lựa chọn các mục tiêu (Choosing Targets)

Việc lựa chọn các mục tiêu (SLO) không phải là một hoạt động thuần túy kỹ thuật, bởi nó kéo theo những hệ quả về sản phẩm và kinh doanh, và những hệ quả này cần được phản ánh trong cả các SLI lẫn SLO (và có thể cả SLA) mà bạn chọn. Tương tự, có thể bạn sẽ phải đánh đổi một số thuộc tính sản phẩm này lấy thuộc tính khác, trong khuôn khổ những ràng buộc do nhân sự, thời điểm ra mắt thị trường (time to market), sự sẵn có của phần cứng, và nguồn vốn đặt ra. Mặc dù SRE nên tham gia vào cuộc trao đổi này, và tư vấn về rủi ro cũng như tính khả thi của các phương án khác nhau, chúng tôi đã rút ra được một vài bài học có thể giúp cuộc thảo luận này hiệu quả hơn:

Đừng chọn mục tiêu dựa trên hiệu năng (performance) hiện tại

Mặc dù việc hiểu rõ ưu điểm và giới hạn của một hệ thống là điều thiết yếu, việc áp dụng các con số một cách thiếu suy xét có thể khiến bạn mắc kẹt vào việc phải duy trì một hệ thống đòi hỏi những nỗ lực phi thường (heroic efforts) chỉ để đạt được mục tiêu của nó, và không thể cải thiện nếu không thiết kế lại đáng kể.

Giữ cho đơn giản

Những phép gộp (aggregation) phức tạp trong các SLI có thể che mờ những thay đổi về hiệu năng hệ thống, và cũng khó để suy luận hơn.

Tránh các giá trị tuyệt đối

Mặc dù việc đòi hỏi một hệ thống có thể mở rộng tải (scale) đến "vô hạn" mà không tăng latency và "luôn luôn" sẵn sàng (available) nghe rất hấp dẫn, yêu cầu này là phi thực tế. Ngay cả một hệ thống tiệm cận tới những lý tưởng như vậy cũng có lẽ sẽ mất rất nhiều thời gian để thiết kế và xây dựng, sẽ tốn kém để vận hành — và rốt cuộc có lẽ sẽ tốt hơn một cách không cần thiết so với mức mà người dùng đã hài lòng (hay thậm chí thích thú) khi có được.

Có càng ít SLO càng tốt

Chỉ chọn vừa đủ số lượng SLO để bao phủ tốt các thuộc tính của hệ thống. Hãy bảo vệ những SLO mà bạn đã chọn: nếu bạn không bao giờ có thể thắng trong một cuộc tranh luận về thứ tự ưu tiên bằng cách viện dẫn một SLO cụ thể, thì có lẽ SLO đó không đáng để có.² Tuy nhiên, không phải mọi thuộc tính sản phẩm đều phù hợp để đưa vào SLO: rất khó để đặc tả "sự thích thú của người dùng" (user delight) bằng một SLO.

Sự hoàn hảo có thể chờ

Bạn luôn có thể tinh chỉnh các định nghĩa và mục tiêu của SLO theo thời gian khi bạn hiểu thêm về hành vi của hệ thống. Bắt đầu với một mục tiêu lỏng rồi thắt chặt dần thì tốt hơn là

---

² Nếu bạn không bao giờ có thể thắng một cuộc tranh luận về SLO, thì có lẽ chẳng đáng để có một đội SRE cho sản phẩm đó.

---

chọn một mục tiêu quá nghiêm ngặt để rồi phải nới lỏng khi bạn phát hiện ra rằng nó không thể đạt được.

SLO có thể — và nên — là một động lực chính trong việc sắp xếp thứ tự ưu tiên công việc cho cả SRE lẫn các lập trình viên phát triển sản phẩm, bởi chúng phản ánh điều mà người dùng quan tâm. Một SLO tốt là một "forcing function" (cơ chế thúc đẩy bắt buộc) hữu ích và chính đáng cho một đội phát triển. Nhưng một SLO được suy tính kém có thể dẫn đến công sức bị lãng phí nếu một đội dùng những nỗ lực phi thường để đạt một SLO quá tham vọng, hoặc dẫn đến một sản phẩm tồi nếu SLO quá lỏng lẻo. SLO là một đòn bẩy cực mạnh: hãy dùng chúng một cách khôn ngoan.

> _**Giải thích:** "Forcing function" là một cơ chế buộc người ta phải làm điều đúng đắn. Ví dụ đời thực: một chiếc máy ATM chỉ nhả tiền sau khi bạn đã rút thẻ ra — thiết kế này "ép" bạn không bỏ quên thẻ. Tương tự, một SLO rõ ràng (ví dụ "99,9% request phải dưới 100ms") buộc cả đội phải đầu tư công sức để đạt được nó, thay vì lờ đi vấn đề về latency._

### Các biện pháp kiểm soát (Control Measures)

SLI và SLO là những yếu tố cốt lõi trong các vòng lặp kiểm soát (control loop) được dùng để quản lý các hệ thống:

1. Theo dõi (monitor) và đo lường các SLI của hệ thống.
2. So sánh các SLI với các SLO, và quyết định xem có cần hành động hay không.
3. Nếu cần hành động, hãy tìm ra điều gì cần xảy ra để đạt được mục tiêu.
4. Thực hiện hành động đó.

Ví dụ, nếu bước 2 cho thấy latency của request đang tăng, và sẽ làm trượt SLO trong vài giờ tới nếu không làm gì, thì bước 3 có thể bao gồm việc kiểm tra giả thuyết rằng các server đang bị giới hạn bởi CPU (CPU-bound), và quyết định bổ sung thêm server để phân tán tải. Nếu không có SLO, bạn sẽ không biết liệu có nên (hay khi nào nên) hành động hay không.

### SLO định hình kỳ vọng (SLOs Set Expectations)

Việc công bố các SLO sẽ định hình kỳ vọng về hành vi của hệ thống. Người dùng (và những người dùng tiềm năng) thường muốn biết họ có thể trông đợi điều gì từ một dịch vụ, để hiểu xem nó có phù hợp với trường hợp sử dụng (use case) của họ hay không. Chẳng hạn, một đội muốn xây dựng một website chia sẻ ảnh có lẽ sẽ muốn tránh dùng một dịch vụ hứa hẹn độ bền (durability) rất cao và chi phí thấp để đổi lấy availability hơi thấp hơn một chút, dù chính dịch vụ đó lại có thể hoàn toàn phù hợp cho một hệ thống quản lý hồ sơ lưu trữ (archival records management system).

Để định hình những kỳ vọng thực tế cho người dùng của mình, bạn có thể cân nhắc dùng một hoặc cả hai chiến thuật sau:

Duy trì một biên độ an toàn (safety margin)

Việc dùng một SLO nội bộ chặt chẽ hơn so với SLO công bố cho người dùng mang lại cho bạn khoảng dư địa để xử lý các vấn đề mãn tính (chronic problem) trước khi chúng trở nên rõ ràng với bên ngoài. Một vùng đệm (buffer) cho SLO cũng giúp ta có thể tiếp nhận những lần tái cài đặt (reimplementation) đánh đổi hiệu năng lấy các thuộc tính khác, chẳng hạn như chi phí hoặc sự dễ bảo trì, mà không phải làm người dùng thất vọng.

Đừng làm vượt mức (overachieve)

Người dùng xây dựng dựa trên thực tế những gì bạn cung cấp, chứ không phải dựa trên những gì bạn nói là sẽ cung cấp, đặc biệt là với các dịch vụ hạ tầng (infrastructure service). Nếu hiệu năng thực tế của dịch vụ tốt hơn nhiều so với SLO đã công bố, người dùng sẽ dần phụ thuộc vào hiệu năng hiện tại của nó. Bạn có thể tránh sự phụ thuộc quá mức này bằng cách cố ý đưa hệ thống offline thỉnh thoảng (dịch vụ Chubby của Google đã đưa vào các đợt ngừng hoạt động (outage) có kế hoạch nhằm phản ứng với việc nó quá sẵn sàng),³ bằng cách điều tiết (throttle) một số request, hoặc bằng cách thiết kế hệ thống sao cho nó không nhanh hơn khi tải nhẹ.

> _**Giải thích:** Đây chính là "Định luật Hyrum" (Hyrum's Law) trong thực tế: với đủ số lượng người dùng của một API, mọi hành vi quan sát được của hệ thống đều sẽ bị ai đó phụ thuộc vào, bất kể bạn đã hứa điều gì trong hợp đồng. Ví dụ: nếu dịch vụ của bạn cam kết 99,9% nhưng thực tế luôn chạy ở 99,999%, người dùng sẽ thiết kế phần mềm của họ giả định mức 99,999% — và sẽ "vỡ trận" khi bạn rơi xuống đúng mức 99,9% mà bạn từng hứa. Chubby cố ý gây ra outage có kế hoạch để người dùng buộc phải thiết kế hệ thống chịu được sự cố, đúng như mức availability mà nó cam kết._

Việc hiểu rõ một hệ thống đang đáp ứng kỳ vọng của nó tốt đến đâu sẽ giúp quyết định có nên đầu tư để làm cho hệ thống nhanh hơn, sẵn sàng hơn, và có khả năng chống chịu (resilient) tốt hơn hay không. Ngược lại, nếu dịch vụ đang hoạt động ổn, thì có lẽ thời gian của nhân sự nên được dành cho những ưu tiên khác, chẳng hạn như trả bớt nợ kỹ thuật (technical debt), thêm các tính năng mới, hoặc giới thiệu các sản phẩm khác.

### Các thỏa thuận trong thực tế (Agreements in Practice)

Việc soạn thảo một SLA đòi hỏi các đội kinh doanh và pháp lý phải chọn ra những hệ quả và hình phạt phù hợp cho một lần vi phạm (breach). Vai trò của SRE là giúp họ hiểu khả năng xảy ra và mức độ khó khăn của việc đáp ứng các SLO chứa trong SLA. Phần lớn lời khuyên về việc xây dựng SLO cũng áp dụng được cho SLA. Sẽ là khôn ngoan nếu bạn thận trọng trong những gì mình công bố cho người dùng, bởi đối tượng người dùng càng rộng thì càng khó để thay đổi hoặc xóa bỏ những SLA hóa ra lại thiếu khôn ngoan hoặc khó làm việc cùng.

---

³ Việc tiêm lỗi (failure injection) [Ben12] phục vụ một mục đích khác, nhưng cũng có thể giúp định hình kỳ vọng.



