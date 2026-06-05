# Chương 12 · Effective Troubleshooting (Khắc phục sự cố hiệu quả)

> Bản dịch tiếng Việt sách **"Site Reliability Engineering"** (Google, O'Reilly 2016). Dịch **đầy đủ, không lược bỏ** (đã qua verify đối chiếu); giữ nguyên thuật ngữ kỹ thuật/SRE tiếng Anh (troubleshooting, triage, diagnose, root cause, hypothesis, logging), kèm giải thích _in nghiêng_ ở chỗ cần ngữ cảnh. Dùng cho mục đích học cá nhân.



_Tác giả: Chris Jones_

> _Hãy nhớ rằng làm một chuyên gia còn nhiều hơn việc hiểu một hệ thống được kỳ vọng vận hành ra sao. Chuyên môn có được nhờ điều tra lý do vì sao một hệ thống không hoạt động._
>
> _—Brian Redman_

> _Những cách mà mọi thứ diễn ra đúng chỉ là các trường hợp đặc biệt trong những cách mà mọi thứ diễn ra sai._
>
> _—John Allspaw_

Troubleshooting (gỡ rối, tìm và sửa sự cố) là một kỹ năng then chốt đối với bất kỳ ai vận hành các hệ thống tính toán phân tán (distributed computing systems) — đặc biệt là các SRE (Site Reliability Engineer, kỹ sư đảm bảo độ tin cậy của hệ thống) — nhưng nó thường bị xem là một kỹ năng bẩm sinh mà có người có và có người không. Một lý do cho giả định này là, với những người thường xuyên troubleshooting, nó đã trở thành một quy trình ăn sâu vào tiềm thức; giải thích cách troubleshooting là việc khó khăn, giống như giải thích cách đi xe đạp vậy. Tuy nhiên, chúng tôi tin rằng troubleshooting vừa có thể học được vừa có thể dạy được.

Người mới thường vấp ngã khi troubleshooting bởi vì lý tưởng nhất thì công việc này phụ thuộc vào hai yếu tố: hiểu biết về cách troubleshooting một cách tổng quát (tức là không cần bất kỳ kiến thức cụ thể nào về hệ thống) và một nền tảng kiến thức vững chắc về hệ thống. Mặc dù bạn có thể điều tra một vấn đề chỉ bằng quy trình tổng quát và suy luận từ các nguyên lý cơ bản (first principles),¹ chúng tôi thường thấy cách tiếp cận này kém hiệu quả và kém hiệu lực hơn so với việc hiểu mọi thứ được kỳ vọng vận hành ra sao. Kiến thức về hệ thống thường là yếu tố giới hạn hiệu quả của một SRE mới làm quen với hệ thống; gần như không có gì thay thế được việc học cách hệ thống được thiết kế và xây dựng.

Hãy cùng xem xét một mô hình tổng quát của quy trình troubleshooting. Những độc giả đã có chuyên môn về troubleshooting có thể bắt bẻ các định nghĩa và quy trình của chúng tôi; nếu phương pháp của bạn hiệu quả với bạn, thì không có lý do gì để không tiếp tục dùng nó.

## Lý thuyết (Theory)

Một cách hình thức, ta có thể xem quy trình troubleshooting như một sự áp dụng của phương pháp giả thuyết - suy diễn (hypothetico-deductive method):² cho trước một tập hợp các quan sát về một hệ thống và một cơ sở lý thuyết để hiểu hành vi của hệ thống, ta lặp đi lặp lại việc đưa ra giả thuyết về các nguyên nhân tiềm tàng gây ra sự cố và cố gắng kiểm chứng các giả thuyết đó.

Trong một mô hình lý tưởng hóa như trong Hình 12-1, ta sẽ bắt đầu với một problem report (báo cáo sự cố) cho ta biết rằng có gì đó không ổn với hệ thống. Sau đó ta có thể xem telemetry³ (dữ liệu đo từ xa) và logs (nhật ký) của hệ thống để hiểu trạng thái hiện tại của nó. Thông tin này, kết hợp với kiến thức của ta về cách hệ thống được xây dựng, cách nó nên vận hành, và các chế độ hỏng hóc (failure modes) của nó, cho phép ta xác định một số nguyên nhân khả dĩ.

_(Hình 12-1: Một quy trình cho việc troubleshooting)_

Sau đó ta có thể kiểm chứng các giả thuyết của mình theo một trong hai cách. Ta có thể so sánh trạng thái quan sát được của hệ thống với các giả thuyết của mình để tìm bằng chứng khẳng định hoặc bác bỏ. Hoặc, trong một số trường hợp, ta có thể chủ động "điều trị" hệ thống — tức là thay đổi hệ thống theo một cách có kiểm soát — và quan sát kết quả. Cách tiếp cận thứ hai này tinh chỉnh hiểu biết của ta về trạng thái của hệ thống và (các) nguyên nhân khả dĩ của những vấn đề được báo cáo. Dùng một trong hai chiến lược này, ta lặp đi lặp lại việc kiểm chứng cho đến khi xác định được một root cause (nguyên nhân gốc rễ), và tại thời điểm đó ta có thể thực hiện hành động khắc phục để ngăn sự cố tái diễn và viết một postmortem (báo cáo phân tích sau sự cố). Tất nhiên, việc sửa (các) nguyên nhân trực tiếp (proximate cause) không phải lúc nào cũng cần đợi đến khi tìm ra root cause hay viết postmortem.

## Những cạm bẫy thường gặp (Common Pitfalls)

Những buổi troubleshooting không hiệu quả thường bị ám ảnh bởi các vấn đề ở các bước Triage (phân loại, sắp xếp mức độ ưu tiên), Examine (kiểm tra), và Diagnose (chẩn đoán), thường là do thiếu hiểu biết sâu về hệ thống. Sau đây là những cạm bẫy thường gặp cần tránh:

- Nhìn vào những triệu chứng không liên quan hoặc hiểu sai ý nghĩa của các metric (chỉ số đo lường) của hệ thống. Hậu quả thường là những cuộc rượt đuổi vô ích (wild goose chase).
- Hiểu sai cách thay đổi hệ thống, đầu vào của nó, hoặc môi trường của nó, sao cho có thể kiểm chứng các giả thuyết một cách an toàn và hiệu quả.
- Nghĩ ra những giả thuyết cực kỳ khó xảy ra về việc gì đang trục trặc, hoặc bám víu vào những nguyên nhân của các vấn đề trong quá khứ, lập luận rằng vì nó đã từng xảy ra một lần, nên chắc chắn nó đang xảy ra lần nữa.
- Truy lùng những tương quan giả (spurious correlation) mà thực ra chỉ là trùng hợp ngẫu nhiên hoặc cùng tương quan với những nguyên nhân chung.

Việc khắc phục cạm bẫy thứ nhất và thứ hai là vấn đề học về hệ thống đang xét và trở nên dày dạn kinh nghiệm với những mẫu hình (pattern) phổ biến được dùng trong các hệ thống phân tán. Cạm bẫy thứ ba là một tập hợp các ngụy biện logic có thể tránh được bằng cách ghi nhớ rằng không phải mọi sự cố đều có xác suất xảy ra như nhau — như các bác sĩ được dạy, "khi nghe tiếng vó ngựa, hãy nghĩ đến ngựa chứ không phải ngựa vằn."⁴ Đồng thời hãy nhớ rằng, khi mọi thứ khác như nhau, ta nên ưu tiên những lời giải thích đơn giản hơn.⁵

> _**Giải thích:** Câu châm ngôn y khoa "nghe tiếng vó ngựa thì nghĩ đến ngựa, không phải ngựa vằn" nhắc rằng những nguyên nhân thường gặp (ngựa) khả dĩ hơn nhiều so với những nguyên nhân hiếm gặp, kỳ lạ (ngựa vằn). Khi troubleshooting, hãy nghi ngờ các nguyên nhân phổ biến trước thay vì lao ngay vào giả thuyết exotic._

Cuối cùng, ta nên nhớ rằng tương quan không phải là nhân quả (correlation is not causation):⁶ một số sự kiện có tương quan với nhau, chẳng hạn việc mất gói tin (packet loss) trong một cluster (cụm máy) và việc các ổ cứng trong cluster đó bị hỏng, cùng chia sẻ những nguyên nhân chung — trong trường hợp này là một sự cố mất điện, mặc dù rõ ràng lỗi mạng không gây ra lỗi ổ cứng và ngược lại. Tệ hơn nữa, khi các hệ thống lớn lên về kích thước và độ phức tạp và khi ngày càng nhiều metric được monitoring (giám sát), thì điều không thể tránh khỏi là sẽ có những sự kiện tình cờ tương quan tốt với những sự kiện khác, hoàn toàn do trùng hợp ngẫu nhiên.⁷

Hiểu được những sai sót trong quá trình suy luận của ta là bước đầu tiên để tránh chúng và trở nên hiệu quả hơn trong việc giải quyết vấn đề. Một cách tiếp cận có phương pháp để biết những gì ta đã biết, những gì ta chưa biết, và những gì ta cần biết, sẽ khiến việc tìm ra điều gì đã trục trặc và cách sửa nó trở nên đơn giản và rõ ràng hơn.

## Trong thực tế (In Practice)

Trong thực tế, tất nhiên, troubleshooting chẳng bao giờ gọn gàng như mô hình lý tưởng hóa của ta gợi ý. Có một số bước có thể khiến quy trình bớt đau đớn và năng suất hơn cho cả những người đang gặp vấn đề với hệ thống lẫn những người đang xử lý chúng.

### Problem Report (Báo cáo sự cố)

Mọi vấn đề đều bắt đầu bằng một problem report, có thể là một cảnh báo tự động (automated alert) hoặc một đồng nghiệp của bạn nói rằng, "Hệ thống chậm quá." Một báo cáo hiệu quả nên cho bạn biết hành vi được kỳ vọng, hành vi thực tế, và nếu có thể, cách tái tạo lại hành vi đó.⁸ Lý tưởng nhất, các báo cáo nên có một định dạng nhất quán và được lưu ở một nơi có thể tìm kiếm được, chẳng hạn như một hệ thống theo dõi bug (bug tracking system). Ở đây, các nhóm của chúng tôi thường có những biểu mẫu tùy chỉnh hoặc các web app nhỏ hỏi những thông tin liên quan đến việc chẩn đoán các hệ thống cụ thể mà họ phụ trách, rồi từ đó tự động tạo ra và định tuyến (route) một bug. Đây cũng có thể là một thời điểm tốt để cung cấp công cụ cho người báo cáo sự cố tự thử chẩn đoán hoặc tự sửa những vấn đề thường gặp một mình.

Ở Google, một thông lệ phổ biến là mở một bug cho mọi vấn đề, kể cả những vấn đề nhận được qua email hay tin nhắn tức thời (instant messaging). Làm như vậy tạo ra một bản ghi (log) các hoạt động điều tra và khắc phục mà có thể được tham chiếu lại trong tương lai. Nhiều nhóm không khuyến khích việc báo cáo vấn đề trực tiếp cho một cá nhân vì một số lý do: cách làm này tạo ra một bước phụ là phải sao chép báo cáo vào một bug, tạo ra các báo cáo chất lượng thấp hơn mà những thành viên khác trong nhóm không nhìn thấy được, và có xu hướng dồn tải công việc giải quyết vấn đề lên một số ít thành viên trong nhóm mà người báo cáo tình cờ quen biết, thay vì lên người hiện đang trực ca (on duty) (xem thêm Chương 29).

## Shakespeare gặp sự cố (Shakespeare Has a Problem)

Bạn đang on-call (trực ca trực sự cố) cho dịch vụ tìm kiếm Shakespeare và nhận được một cảnh báo, `ShakespeareBlackboxProbe_SearchFailure`: black-box monitoring (giám sát kiểu hộp đen — kiểm tra hệ thống từ bên ngoài như một người dùng, không nhìn vào nội bộ) của bạn đã không thể tìm thấy kết quả tìm kiếm cho "the forms of things unknown" trong suốt năm phút qua. Hệ thống alerting (cảnh báo) đã lập một bug — với các liên kết tới những kết quả gần đây của black-box prober (bộ thăm dò hộp đen) và tới mục playbook (sổ tay hướng dẫn xử lý) cho cảnh báo này — và gán nó cho bạn. Đến lúc xắn tay vào việc rồi!

---

¹ Thật vậy, việc chỉ dùng các nguyên lý cơ bản (first principles) và kỹ năng troubleshooting thường là một cách hiệu quả để học cách một hệ thống vận hành; xem Chương 28.

² Xem https://en.wikipedia.org/wiki/Hypothetico-deductive_model.

³ Ví dụ, các biến được export (xuất ra ngoài) như mô tả trong Chương 10.

⁴ Được cho là của Theodore Woodward, thuộc Trường Y khoa Đại học Maryland, vào thập niên 1940. Xem https://en.wikipedia.org/wiki/Zebra_(medicine). Điều này đúng trong một số lĩnh vực, nhưng trong một số hệ thống, cả những lớp sự cố lớn có thể được loại bỏ hoàn toàn: chẳng hạn, dùng một cluster filesystem (hệ thống tập tin phân tán theo cụm) được thiết kế tốt nghĩa là một vấn đề về latency (độ trễ) khó có khả năng là do một ổ đĩa đơn lẻ bị chết.

⁵ Dao cạo Occam (Occam's Razor); xem https://en.wikipedia.org/wiki/Occam%27s_razor. Nhưng hãy nhớ rằng vẫn có thể có nhiều vấn đề cùng lúc; cụ thể, có thể khả dĩ hơn khi một hệ thống có một số vấn đề nhỏ thường gặp mà, gộp lại, giải thích cho tất cả các triệu chứng, thay vì chỉ một vấn đề hiếm gặp duy nhất gây ra tất cả chúng. So sánh với https://en.wikipedia.org/wiki/Hickam%27s_dictum.

⁶ Tất nhiên, xem https://xkcd.com/552.

⁷ Ít nhất thì, chúng tôi không có lý thuyết hợp lý nào để giải thích vì sao số lượng bằng tiến sĩ (PhD) được cấp trong ngành Khoa học Máy tính ở Mỹ lại có tương quan cực kỳ tốt (r² = 0.9416) với lượng phô mai tiêu thụ bình quân đầu người, trong giai đoạn 2000 đến 2009: http://tylervigen.com/view_correlation?id=1099.

⁸ Có thể hữu ích khi giới thiệu cho những người sắp báo cáo bug tài liệu [Tat99] để giúp họ cung cấp các problem report chất lượng cao.


## Triage (Phân loại mức độ ưu tiên)

Một khi bạn nhận được báo cáo về một vấn đề, bước tiếp theo là tìm ra cách xử lý nó. Các vấn đề có thể khác nhau về mức độ nghiêm trọng: một sự cố có thể chỉ ảnh hưởng đến một người dùng trong những hoàn cảnh rất cụ thể (và có thể có cách khắc phục tạm thời — workaround), hoặc nó có thể kéo theo một đợt mất dịch vụ (outage) toàn cục hoàn toàn cho cả service. Phản ứng của bạn cần phải tương xứng với mức độ tác động của vấn đề: việc tuyên bố một tình trạng khẩn cấp "huy động tất cả mọi người" là phù hợp cho trường hợp sau (xem Chương 14), nhưng làm như vậy cho trường hợp đầu thì lại là quá mức cần thiết. Việc đánh giá mức độ nghiêm trọng của một sự cố đòi hỏi sự vận dụng tốt khả năng phán đoán kỹ thuật và, thường là, một mức độ bình tĩnh nhất định dưới áp lực.

Phản ứng đầu tiên của bạn trong một đợt outage lớn có thể là bắt đầu troubleshooting (gỡ rối sự cố) và cố gắng tìm ra root cause (nguyên nhân gốc rễ) càng nhanh càng tốt. Hãy bỏ qua bản năng đó đi!

Thay vào đó, hành động của bạn nên là làm cho hệ thống hoạt động tốt nhất có thể trong hoàn cảnh hiện tại. Điều này có thể kéo theo những lựa chọn khẩn cấp, chẳng hạn như chuyển hướng traffic (lưu lượng) khỏi một cluster (cụm máy chủ) đang hỏng sang những cluster vẫn còn hoạt động, loại bỏ traffic trên diện rộng để ngăn chặn một cascading failure (sự cố lan truyền theo dây chuyền), hoặc vô hiệu hóa các hệ thống con để giảm tải. Cầm máu (stopping the bleeding) nên là ưu tiên hàng đầu của bạn; bạn chẳng giúp ích được gì cho người dùng nếu hệ thống chết trong lúc bạn đang truy tìm nguyên nhân gốc rễ (root-causing). Tất nhiên, việc nhấn mạnh vào triage nhanh không loại trừ việc thực hiện các bước để bảo toàn bằng chứng về những gì đang xảy ra sai, chẳng hạn như log, nhằm hỗ trợ cho việc phân tích nguyên nhân gốc rễ (root-cause analysis) về sau.

> _**Giải thích:** "Stopping the bleeding" (cầm máu) là một nguyên tắc cốt lõi trong vận hành production: mục tiêu trước mắt khi gặp sự cố không phải là sửa cho đúng nguyên nhân, mà là giảm thiểu thiệt hại cho người dùng ngay lập tức (ví dụ: rollback bản deploy mới, chuyển traffic sang vùng khỏe mạnh). Việc tìm nguyên nhân gốc rễ có thể làm sau khi hệ thống đã ổn định trở lại._

Các phi công mới được dạy rằng trách nhiệm đầu tiên của họ trong một tình huống khẩn cấp là điều khiển máy bay [Gaw09]; việc gỡ rối sự cố chỉ là thứ yếu so với việc đưa máy bay cùng tất cả mọi người trên đó hạ cánh an toàn xuống mặt đất. Cách tiếp cận này cũng áp dụng được cho các hệ thống máy tính: ví dụ, nếu một lỗi (bug) đang dẫn đến tình trạng hỏng hóc dữ liệu (data corruption) có thể không khôi phục được, thì việc đóng băng hệ thống để ngăn chặn các hỏng hóc tiếp theo có thể tốt hơn là để hành vi đó tiếp tục diễn ra. Sự nhận thức này thường khá khó chịu và phản trực giác đối với các SRE mới, đặc biệt là những người có kinh nghiệm trước đó ở các tổ chức phát triển sản phẩm.

## Examine (Khảo sát)

Chúng ta cần có khả năng khảo sát xem mỗi thành phần trong hệ thống đang làm gì để hiểu được liệu nó có đang hoạt động đúng đắn hay không.

Lý tưởng nhất là một hệ thống monitoring (giám sát) đang ghi lại các metric (số liệu đo lường) cho hệ thống của bạn như đã thảo luận trong Chương 10. Những metric này là một điểm khởi đầu tốt để tìm ra điều gì đang sai. Vẽ đồ thị các time-series (chuỗi thời gian) và thực hiện các phép toán trên time-series có thể là một cách hiệu quả để hiểu hành vi của những phần cụ thể trong một hệ thống và tìm ra các mối tương quan có thể gợi ý nơi các vấn đề bắt đầu.[^9]

Logging (ghi log) là một công cụ vô giá khác. Việc xuất ra thông tin về mỗi thao tác (operation) và về trạng thái hệ thống giúp ta có thể hiểu chính xác một tiến trình (process) đã làm gì tại một thời điểm nhất định. Bạn có thể cần phân tích các system log (log hệ thống) trên một hoặc nhiều tiến trình. Việc tracing (truy vết) các request (yêu cầu) xuyên suốt toàn bộ stack (tầng ngăn xếp) bằng cách dùng các công cụ như Dapper [Sig10] cung cấp một cách rất mạnh mẽ để hiểu một hệ thống phân tán đang hoạt động như thế nào, mặc dù các trường hợp sử dụng (use case) khác nhau sẽ ngụ ý những thiết kế tracing khác biệt đáng kể [Sam14].

### Logging (Ghi log)

Text log (log dạng văn bản) rất hữu ích cho việc debug (gỡ lỗi) phản ứng theo thời gian thực, trong khi việc lưu trữ log ở định dạng nhị phân có cấu trúc (structured binary format) có thể giúp ta xây dựng các công cụ để tiến hành phân tích hồi cứu (retrospective analysis) với nhiều thông tin hơn nhiều.

Việc có sẵn nhiều mức độ chi tiết (verbosity level) khác nhau, cùng với một cách để tăng các mức này ngay trong lúc đang chạy (on the fly), là thực sự hữu ích. Tính năng này cho phép bạn khảo sát bất kỳ thao tác nào hoặc tất cả các thao tác ở mức độ chi tiết đến khó tin mà không cần phải khởi động lại tiến trình của mình, đồng thời vẫn cho phép bạn hạ các mức độ chi tiết xuống khi service của bạn đang hoạt động bình thường. Tùy thuộc vào khối lượng traffic mà service của bạn nhận được, có thể sẽ tốt hơn nếu dùng lấy mẫu thống kê (statistical sampling); ví dụ, bạn có thể chỉ hiển thị một trong mỗi 1.000 thao tác.

Một bước tiếp theo là đưa vào một ngôn ngữ chọn lọc (selection language) để bạn có thể nói "hãy cho tôi xem các thao tác khớp với X", với một phạm vi rộng các giá trị X — ví dụ, các RPC kiểu Set có kích thước payload (tải trọng) nhỏ hơn 1.024 byte, hoặc các thao tác mất hơn 10 ms để trả về, hoặc những thao tác đã gọi `doSomethingInteresting()` trong `rpc_handler.py`. Bạn thậm chí có thể muốn thiết kế hạ tầng logging của mình sao cho bạn có thể bật nó lên khi cần, một cách nhanh chóng và có chọn lọc.

Phơi bày trạng thái hiện tại (exposing current state) là chiêu thứ ba trong hộp công cụ của chúng ta. Ví dụ, các máy chủ của Google có những endpoint (điểm cuối) hiển thị một mẫu các RPC vừa được gửi đi hoặc nhận về gần đây, nhờ vậy ta có thể hiểu được bất kỳ một máy chủ nào đang giao tiếp với những máy khác như thế nào mà không cần tham chiếu đến một sơ đồ kiến trúc. Những endpoint này cũng hiển thị các histogram (biểu đồ phân bố) về tỷ lệ lỗi (error rate) và latency (độ trễ) cho mỗi loại RPC, nhờ đó ta có thể nhanh chóng nhận ra cái gì đang không khỏe mạnh. Một số hệ thống có những endpoint hiển thị cấu hình hiện tại của chúng hoặc cho phép khảo sát dữ liệu của chúng; chẳng hạn, các máy chủ Borgmon của Google (Chương 10) có thể hiển thị những monitoring rule (quy tắc giám sát) mà chúng đang sử dụng, và thậm chí cho phép truy vết một phép tính cụ thể từng bước một ngược về tới các source metric (metric nguồn) mà từ đó một giá trị được dẫn xuất ra. Cuối cùng, bạn thậm chí có thể cần phải trang bị công cụ đo đạc (instrument) cho một client để thử nghiệm, nhằm khám phá xem một thành phần đang trả về cái gì để đáp lại các request.

> **Debugging Shakespeare (Gỡ lỗi cho Shakespeare)**
>
> Dùng đường dẫn (link) tới các kết quả black-box monitoring (giám sát hộp đen) trong bug, bạn phát hiện ra rằng prober (bộ thăm dò) gửi một request HTTP GET đến endpoint `/api/search`:
>
> ```
> {
>   ‘search_text’: ‘the forms of things unknown’
> }
> ```
>
> Nó kỳ vọng nhận được một response (phản hồi) với mã response HTTP 200 và một payload JSON khớp chính xác với:
>
> ```
> [{
>   "work": "A Midsummer Night's Dream",
>   "act": 5,
>   "scene": 1,
>   "line": 2526,
>   "speaker": "Theseus"
> }]
> ```
>
> Hệ thống được thiết lập để gửi một probe (lượt thăm dò) mỗi phút một lần; trong vòng 10 phút vừa qua, khoảng một nửa số probe đã thành công, mặc dù không theo một khuôn mẫu (pattern) nào nhận biết được. Đáng tiếc là prober không cho bạn thấy nó đã nhận về cái gì khi thất bại; bạn ghi chú lại để sửa điều đó cho tương lai.
>
> Dùng `curl`, bạn gửi các request một cách thủ công đến endpoint search và nhận được một response thất bại với mã response HTTP 502 (Bad Gateway) và không có payload. Nó có một HTTP header tên là `X-Request-Trace`, thứ liệt kê các địa chỉ của những máy chủ backend chịu trách nhiệm trả lời request đó. Với thông tin này, giờ đây bạn có thể khảo sát những backend đó để kiểm tra xem chúng có đang phản hồi một cách phù hợp hay không.

## Diagnose (Chẩn đoán)

Một sự hiểu biết thấu đáo về thiết kế của hệ thống chắc chắn là hữu ích để đưa ra những giả thuyết hợp lý về những gì đã xảy ra sai, nhưng cũng có một số thực hành chung (generic practice) sẽ giúp ích ngay cả khi không có kiến thức chuyên ngành (domain knowledge).

### Simplify and reduce (Đơn giản hóa và thu hẹp)

Lý tưởng nhất là các thành phần trong một hệ thống có những giao diện (interface) được định nghĩa rõ ràng và thực hiện những phép biến đổi đã biết từ đầu vào (input) sang đầu ra (output) của chúng (trong ví dụ của chúng ta, cho trước một văn bản tìm kiếm đầu vào, một thành phần có thể trả về đầu ra chứa các kết quả khớp khả dĩ). Khi đó ta có thể nhìn vào các kết nối giữa những thành phần — hoặc, tương đương, nhìn vào dữ liệu đang chảy giữa chúng — để xác định xem một thành phần nhất định có đang hoạt động đúng đắn hay không. Việc tiêm vào (injecting) dữ liệu kiểm thử đã biết nhằm kiểm tra xem đầu ra thu được có đúng như kỳ vọng (một dạng của black-box testing — kiểm thử hộp đen) tại mỗi bước có thể đặc biệt hiệu quả, cũng như việc tiêm vào dữ liệu nhằm dò xét những nguyên nhân khả dĩ của các lỗi. Việc có một test case (ca kiểm thử) có thể tái lập (reproducible) một cách chắc chắn giúp cho việc debug nhanh hơn nhiều, và có thể sẽ dùng được ca đó trong một môi trường ngoài-production (nonproduction) nơi có sẵn những kỹ thuật xâm lấn hơn hoặc rủi ro hơn so với mức có thể làm trong production.

Chia để trị (dividing and conquering) là một kỹ thuật giải pháp đa dụng rất hữu ích. Trong một hệ thống đa tầng nơi công việc diễn ra xuyên suốt một stack gồm nhiều thành phần, thường thì tốt nhất là bắt đầu một cách có hệ thống từ một đầu của stack và làm việc tiến dần về phía đầu còn lại, lần lượt khảo sát từng thành phần một. Chiến lược này cũng rất phù hợp để dùng với các đường ống xử lý dữ liệu (data processing pipeline). Trong những hệ thống đặc biệt lớn, việc tiến hành tuyến tính có thể quá chậm; một phương án thay thế là chia đôi (bisection), tức là tách hệ thống làm hai nửa và khảo sát các đường giao tiếp giữa những thành phần ở một bên với bên kia. Sau khi xác định xem liệu một nửa có vẻ đang hoạt động đúng đắn hay không, hãy lặp lại quá trình này cho đến khi bạn chỉ còn lại một thành phần có khả năng bị lỗi.

### Ask "what," "where," and "why" (Hỏi "cái gì", "ở đâu" và "tại sao")

Một hệ thống đang trục trặc thường vẫn đang cố làm một cái gì đó — chỉ là không phải cái việc mà bạn muốn nó làm. Việc tìm ra nó đang làm gì, rồi hỏi tại sao nó làm điều đó và ở đâu các tài nguyên (resource) của nó đang được sử dụng hoặc đầu ra của nó đang đi về đâu, có thể giúp bạn hiểu được mọi thứ đã trở nên sai như thế nào.[^10]

> **Unpacking the Causes of a Symptom (Phân rã các nguyên nhân của một triệu chứng)**
>
> Triệu chứng (Symptom): Một cluster Spanner có latency cao và các RPC đến những máy chủ của nó đang bị timeout (hết thời gian chờ).
>
> Tại sao? Các task (tác vụ) của máy chủ Spanner đang dùng hết toàn bộ thời gian CPU của chúng và không thể tiến triển được trên tất cả các request mà các client gửi đến.
>
> Ở đâu trong máy chủ thời gian CPU đang bị tiêu tốn? Việc profiling (đo dựng hồ sơ hiệu năng) máy chủ cho thấy nó đang sắp xếp các mục (entry) trong những log được checkpoint (chốt điểm lưu) xuống đĩa.
>
> Ở đâu trong đoạn code sắp xếp log thời gian đó đang bị tiêu tốn? Khi đánh giá (evaluate) một biểu thức chính quy (regular expression) đối chiếu với các đường dẫn tới những tệp log.
>
> Giải pháp (Solutions): Viết lại biểu thức chính quy để tránh việc backtracking (quay lui). Tìm trong codebase những pattern tương tự. Cân nhắc dùng RE2, thứ không backtrack và đảm bảo thời gian chạy tăng trưởng tuyến tính theo kích thước đầu vào.[^11]

### What touched it last (Cái gì đã chạm vào nó lần gần nhất)

Các hệ thống có quán tính (inertia): chúng tôi nhận thấy rằng một hệ thống máy tính đang hoạt động có xu hướng tiếp tục chuyển động cho đến khi bị tác động bởi một ngoại lực, chẳng hạn như một thay đổi cấu hình (configuration change) hoặc một sự dịch chuyển trong kiểu tải (type of load) được phục vụ. Những thay đổi gần đây đối với một hệ thống có thể là một điểm khởi đầu hiệu quả để bắt đầu nhận diện xem điều gì đang trở nên sai.[^12]

> _**Giải thích:** Tác giả mượn cách diễn đạt của định luật quán tính Newton ("một vật đang chuyển động có xu hướng tiếp tục chuyển động cho đến khi bị một ngoại lực tác động") để nói về một heuristic (kinh nghiệm thực tế) phổ biến khi xử lý sự cố: hệ thống đang chạy ổn định hiếm khi tự dưng hỏng; nó thường hỏng ngay sau khi có một thay đổi (deploy bản mới, đổi config, tải tăng đột biến). Vì vậy, "thay đổi gần nhất" thường là nghi phạm số một._

Các hệ thống được thiết kế tốt nên có production logging (ghi log trong môi trường production) trên diện rộng để theo dõi các đợt triển khai phiên bản mới (new version deployment) và các thay đổi cấu hình ở tất cả các tầng của stack, từ những binary của máy chủ đang xử lý traffic của người dùng cho xuống đến những gói phần mềm (package) được cài đặt trên từng node riêng lẻ trong cluster. Việc tương quan (correlate) những thay đổi về hiệu năng và hành vi của một hệ thống với các sự kiện khác trong hệ thống và môi trường cũng có thể hữu ích trong việc xây dựng các dashboard giám sát; ví dụ, bạn có thể chú thích (annotate) một đồ thị đang hiển thị tỷ lệ lỗi của hệ thống bằng các thời điểm bắt đầu và kết thúc của một đợt triển khai một phiên bản mới, như được thấy trong Hình 12-2.

_(Hình 12-2: Tỷ lệ lỗi được vẽ đồ thị đối chiếu với các thời điểm bắt đầu và kết thúc của đợt triển khai)_

Việc gửi một cách thủ công một request đến endpoint `/api/search` (xem "Debugging Shakespeare" ở trang 139) và nhìn thấy sự thất bại có liệt kê các máy chủ backend đã xử lý response cho phép bạn loại bớt khả năng rằng vấn đề nằm ở máy chủ API frontend và ở các bộ cân bằng tải (load balancer): response hẳn đã không bao gồm thông tin đó nếu request không ít nhất đi đến được các search backend và thất bại tại đó. Giờ đây bạn có thể tập trung nỗ lực của mình vào các backend — phân tích log của chúng, gửi các truy vấn (query) kiểm thử để xem chúng trả về những response nào, và khảo sát các metric được xuất ra của chúng.

### Specific diagnoses (Các chẩn đoán đặc thù)

Mặc dù các công cụ chung được mô tả ở phần trước là hữu ích trên một phạm vi rộng các lĩnh vực vấn đề, bạn có lẽ sẽ thấy việc xây dựng các công cụ và hệ thống để hỗ trợ chẩn đoán cho những service cụ thể của riêng mình là hữu ích. Các SRE của Google dành phần lớn thời gian của họ để xây dựng những công cụ như vậy. Mặc dù nhiều công cụ trong số này nhất thiết phải đặc thù cho một hệ thống nhất định, hãy nhớ tìm kiếm những điểm chung giữa các service và các nhóm (team) để tránh trùng lặp công sức.

[^9]: Nhưng hãy cẩn thận với những mối tương quan giả (false correlation) có thể dẫn bạn đi vào những con đường sai lầm!

[^10]: Về nhiều mặt, điều này tương tự với kỹ thuật "Five Whys" (Năm câu hỏi tại sao) [Ohn88] được Taiichi Ohno giới thiệu nhằm hiểu các nguyên nhân gốc rễ của những lỗi trong sản xuất.

[^11]: Trái ngược với RE2, PCRE có thể đòi hỏi thời gian theo hàm mũ để đánh giá một số biểu thức chính quy. RE2 có sẵn tại https://github.com/google/re2.

[^12]: [All15] nhận xét rằng đây là một heuristic thường được sử dụng trong việc giải quyết các đợt outage.



### Kiểm chứng và Xử lý (Test and Treat)

Một khi bạn đã đưa ra được một danh sách ngắn các nguyên nhân khả dĩ, đã đến lúc thử tìm xem yếu tố nào mới thực sự là gốc rễ của vấn đề thật sự. Sử dụng phương pháp thực nghiệm, chúng ta có thể thử chấp nhận (rule in) hoặc loại bỏ (rule out) các giả thuyết của mình. Chẳng hạn, giả sử ta cho rằng một vấn đề được gây ra bởi một trong hai khả năng: hoặc do network failure (lỗi mạng) giữa application logic server (máy chủ xử lý logic ứng dụng) và database server (máy chủ cơ sở dữ liệu), hoặc do database từ chối các kết nối. Việc thử kết nối tới database bằng đúng credentials (thông tin xác thực) mà application logic server đang dùng có thể bác bỏ giả thuyết thứ hai, trong khi việc ping (kiểm tra kết nối) tới database server có thể bác bỏ giả thuyết thứ nhất, tùy thuộc vào network topology (cấu trúc mạng), firewall rules (luật tường lửa) và các yếu tố khác. Việc lần theo mã nguồn và thử mô phỏng luồng chạy của code, từng bước một, có thể chỉ ra chính xác chỗ nào đang trục trặc.

Có một số điều cần ghi nhớ khi thiết kế các bài kiểm chứng (test) — vốn có thể đơn giản như gửi một lệnh ping, hoặc phức tạp như rút bỏ traffic khỏi một cluster (cụm máy) và bơm vào các request được tạo theo định dạng đặc biệt để tìm ra một race condition (tình trạng tranh đua giữa các luồng)):

- Một bài test lý tưởng nên có các phương án loại trừ lẫn nhau (mutually exclusive), để nó có thể chấp nhận một nhóm giả thuyết và loại bỏ một nhóm khác. Trên thực tế, điều này có thể khó đạt được.
- Hãy xem xét cái hiển nhiên trước: thực hiện các bài test theo thứ tự khả năng giảm dần, đồng thời cân nhắc những rủi ro mà bài test có thể gây ra cho hệ thống. Có lẽ sẽ hợp lý hơn nếu kiểm tra các vấn đề về kết nối mạng giữa hai máy trước khi đi tìm hiểu xem liệu một thay đổi cấu hình gần đây có làm mất quyền truy cập của một user tới máy thứ hai hay không.
- Một thí nghiệm có thể cho ra kết quả gây hiểu lầm do các confounding factors (yếu tố gây nhiễu). Ví dụ, một firewall rule có thể chỉ cho phép truy cập từ một địa chỉ IP cụ thể, điều này có thể khiến việc ping database từ máy trạm (workstation) của bạn thất bại, ngay cả khi việc ping từ máy của application logic server lẽ ra đã thành công.
- Các bài test chủ động (active test) có thể có tác dụng phụ (side effect) làm thay đổi kết quả của những lần test sau. Chẳng hạn, việc cho phép một tiến trình sử dụng nhiều CPU hơn có thể làm các thao tác chạy nhanh hơn, nhưng cũng có thể làm tăng khả năng gặp phải data race (tranh chấp dữ liệu). Tương tự, việc bật verbose logging (ghi log chi tiết) có thể khiến vấn đề về latency (độ trễ) trở nên tồi tệ hơn và làm rối loạn kết quả của bạn: vấn đề đang tự nó tệ đi, hay là do việc logging?
- Một số bài test có thể không mang tính khẳng định, mà chỉ mang tính gợi ý. Việc làm cho race condition hoặc deadlock (khóa chết) xảy ra một cách kịp thời và có thể tái tạo lại được có thể rất khó, vì vậy bạn có thể buộc phải chấp nhận những bằng chứng kém chắc chắn hơn rằng đây chính là nguyên nhân.

Hãy ghi chú thật rõ ràng về những ý tưởng bạn đã có, những bài test bạn đã chạy, và những kết quả bạn đã thấy.¹³ Đặc biệt khi bạn đang xử lý những vụ việc phức tạp và kéo dài hơn, tài liệu ghi chép này có thể là yếu tố then chốt giúp bạn nhớ chính xác điều gì đã xảy ra và tránh phải lặp lại các bước này.¹⁴ Nếu bạn đã thực hiện active testing (kiểm chứng chủ động) bằng cách thay đổi một hệ thống — chẳng hạn bằng cách cấp thêm tài nguyên cho một tiến trình — thì việc thực hiện các thay đổi một cách có hệ thống và có ghi chép sẽ giúp bạn đưa hệ thống trở lại trạng thái trước khi test, thay vì để nó chạy trong một cấu hình hổ lốn (hodge-podge) không rõ ràng.

> _**Giải thích:** "Rule in / rule out" là cách tư duy theo kiểu chẩn đoán: mỗi bài test được thiết kế không phải để "sửa" mà để xác nhận hoặc loại bỏ một giả thuyết, thu hẹp dần phạm vi nghi vấn. Điểm quan trọng nhất ở đây là kỷ luật: ghi chép từng bước và thay đổi có hệ thống, vì trong production một thay đổi tùy tiện có thể che mất nguyên nhân thật hoặc tự nó trở thành nguyên nhân mới._

#### In Practice (Trong thực tế)

> ### Kết quả phủ định là điều kỳ diệu (Negative Results Are Magic)
>
> _Viết bởi Randall Bosetti_
> _Biên tập bởi Joan Wendt_
>
> Một kết quả "phủ định" (negative) là một kết cục thực nghiệm trong đó hiệu ứng kỳ vọng không xuất hiện — tức là bất kỳ thí nghiệm nào không diễn ra đúng như dự tính. Điều này bao gồm cả những thiết kế mới, heuristic (phương pháp suy nghiệm), hoặc quy trình con người không cải thiện được so với những hệ thống mà chúng thay thế.
>
> Không nên phớt lờ hay xem nhẹ các kết quả phủ định. Việc nhận ra mình đã sai mang lại rất nhiều giá trị: một kết quả phủ định rõ ràng có thể giải quyết được một số câu hỏi thiết kế khó khăn nhất. Thường thì một team có hai thiết kế trông đều hợp lý, nhưng tiến triển theo một hướng lại buộc phải xử lý những câu hỏi mơ hồ và mang tính phỏng đoán về việc liệu hướng kia có tốt hơn hay không.
>
> Những thí nghiệm cho ra kết quả phủ định mang tính kết luận chắc chắn. Chúng cho chúng ta biết một điều gì đó chắc chắn về production, hoặc về không gian thiết kế (design space), hoặc về giới hạn hiệu năng (performance limits) của một hệ thống hiện hữu. Chúng có thể giúp những người khác xác định xem liệu những thí nghiệm hay thiết kế của chính họ có đáng làm hay không. Ví dụ, một development team (đội phát triển) nào đó có thể quyết định không dùng một web server cụ thể vì nó chỉ xử lý được khoảng 800 kết nối trong số 8.000 kết nối cần thiết trước khi hỏng do lock contention (tranh chấp khóa). Khi một development team khác sau đó quyết định đánh giá các web server, thay vì bắt đầu lại từ đầu, họ có thể dùng kết quả phủ định vốn đã được ghi chép kỹ này làm điểm khởi đầu để nhanh chóng quyết định xem (a) liệu họ có cần ít hơn 800 kết nối hay không, hoặc (b) liệu các vấn đề về lock contention đã được giải quyết hay chưa.
>
> Ngay cả khi các kết quả phủ định không áp dụng trực tiếp được cho thí nghiệm của người khác, những dữ liệu bổ sung thu thập được vẫn có thể giúp người khác chọn ra các thí nghiệm mới hoặc tránh được những cạm bẫy trong các thiết kế trước đó. Microbenchmark (đo hiệu năng ở quy mô nhỏ), các antipattern (mẫu thiết kế phản tác dụng) đã được ghi chép, và các postmortem (báo cáo phân tích sự cố sau khi khắc phục) của dự án đều thuộc về nhóm này. Bạn nên cân nhắc phạm vi (scope) của kết quả phủ định khi thiết kế một thí nghiệm, bởi vì một kết quả phủ định rộng hoặc đặc biệt vững chắc sẽ giúp ích cho các đồng nghiệp của bạn nhiều hơn nữa.
>
> Các công cụ và phương pháp có thể tồn tại lâu hơn cả thí nghiệm và soi sáng cho những công việc trong tương lai. Lấy ví dụ, các công cụ benchmark (đo hiệu năng) và load generator (bộ tạo tải) có thể được tạo ra từ một thí nghiệm phủ định cũng dễ dàng như từ một thí nghiệm khẳng định. Nhiều quản trị viên web (webmaster) đã hưởng lợi từ công việc khó khăn, đòi hỏi tỉ mỉ chi tiết vốn đã tạo ra Apache Bench — một công cụ load-test (kiểm tra tải) cho web server — mặc dù những kết quả đầu tiên của nó có lẽ đã từng gây thất vọng.
>
> Việc xây dựng các công cụ phục vụ cho những thí nghiệm có thể lặp lại được cũng có thể mang lại những lợi ích gián tiếp: mặc dù một ứng dụng bạn xây dựng có thể không hưởng lợi gì từ việc đặt database lên ổ SSD hay từ việc tạo các index (chỉ mục) cho những key dày đặc, nhưng ứng dụng tiếp theo thì rất có thể sẽ hưởng lợi. Việc viết một script cho phép bạn dễ dàng thử nghiệm những thay đổi cấu hình này đảm bảo rằng bạn sẽ không quên hoặc bỏ lỡ những phép tối ưu trong dự án kế tiếp.
>
> Việc công bố các kết quả phủ định cải thiện văn hóa ra-quyết-định-dựa-trên-dữ-liệu (data-driven culture) của ngành chúng ta. Việc tính đến cả các kết quả phủ định và sự không có ý nghĩa thống kê (statistical insignificance) làm giảm thiên lệch (bias) trong các chỉ số của chúng ta và làm gương cho người khác về cách chấp nhận sự bất định một cách chín chắn. Bằng cách công bố mọi thứ, bạn khuyến khích người khác cũng làm như vậy, và tất cả mọi người trong ngành cùng nhau học hỏi nhanh hơn nhiều. SRE đã học được bài học này thông qua những bản postmortem chất lượng cao, vốn đã có tác động tích cực lớn lên độ ổn định của production.
>
> Hãy công bố kết quả của bạn. Nếu bạn quan tâm đến kết quả của một thí nghiệm, thì nhiều khả năng những người khác cũng quan tâm. Khi bạn công bố kết quả, những người đó không phải tự mình thiết kế và chạy lại một thí nghiệm tương tự. Người ta thường dễ bị cám dỗ và phổ biến chuyện né tránh báo cáo các kết quả phủ định, bởi vì người ta dễ cảm thấy rằng thí nghiệm đã "thất bại". Một số thí nghiệm là vô vọng ngay từ đầu, và chúng thường bị phát hiện qua khâu review (rà soát). Nhưng còn nhiều thí nghiệm khác đơn giản là không được báo cáo, vì người ta lầm tưởng rằng kết quả phủ định thì không phải là tiến triển.
>
> Hãy làm phần việc của mình bằng cách kể cho mọi người nghe về những thiết kế, thuật toán, và quy trình làm việc nhóm mà bạn đã loại bỏ. Hãy khích lệ các đồng nghiệp của bạn bằng cách thừa nhận rằng kết quả phủ định là một phần của việc chấp nhận rủi ro một cách có suy xét, và rằng mọi thí nghiệm được thiết kế tốt đều có giá trị riêng. Hãy hoài nghi với bất kỳ tài liệu thiết kế, bản đánh giá hiệu năng, hay bài luận nào không hề nhắc đến thất bại. Một tài liệu như vậy thì hoặc là đã bị lọc bỏ quá nhiều, hoặc là tác giả đã không nghiêm ngặt trong phương pháp của mình.
>
> Trên hết, hãy công bố những kết quả mà bạn thấy bất ngờ, để những người khác — bao gồm cả chính bạn trong tương lai — không phải bất ngờ nữa.

### Chữa trị (Cure)

Lý tưởng nhất là giờ đây bạn đã thu hẹp tập các nguyên nhân khả dĩ xuống còn một. Tiếp theo, chúng ta muốn chứng minh rằng đó chính là nguyên nhân thực sự. Việc chứng minh một cách dứt khoát rằng một yếu tố nhất định đã gây ra vấn đề — bằng cách tái tạo lại nó theo ý muốn — có thể là điều khó làm trong các hệ thống production; thường thì chúng ta chỉ có thể tìm ra những yếu tố nguyên nhân có xác suất (probable causal factors), vì những lý do sau:

- Các hệ thống thì phức tạp. Rất có khả năng là có nhiều yếu tố, mà từng yếu tố riêng lẻ thì không phải là nguyên nhân, nhưng khi kết hợp lại với nhau thì chúng lại là nguyên nhân.¹⁵ Các hệ thống thực tế cũng thường phụ thuộc vào lộ trình (path-dependent), nghĩa là chúng phải ở trong một trạng thái cụ thể nào đó trước khi sự cố xảy ra.
- Việc tái tạo lại vấn đề trong một hệ thống production đang chạy thật có thể không phải là một lựa chọn khả thi, hoặc vì độ phức tạp của việc đưa hệ thống vào trạng thái mà ở đó sự cố có thể được kích hoạt, hoặc vì việc downtime (thời gian ngừng hoạt động) thêm nữa có thể là điều không thể chấp nhận được. Việc có một môi trường không phải production (nonproduction environment) có thể giảm nhẹ những thách thức này, dù phải đánh đổi bằng việc phải duy trì thêm một bản sao của hệ thống để chạy.

Một khi bạn đã tìm ra những yếu tố đã gây ra vấn đề, đã đến lúc viết ghi chép về những gì đã trục trặc với hệ thống, cách bạn lần ra vấn đề, cách bạn khắc phục vấn đề, và cách ngăn không cho nó xảy ra lần nữa. Nói cách khác, bạn cần viết một bản postmortem (mặc dù lý tưởng nhất là tại thời điểm này thì hệ thống vẫn còn sống!).

---

¹³ Việc dùng một tài liệu chung (shared document) hoặc một kênh chat thời gian thực để ghi chú sẽ cung cấp một mốc thời gian (timestamp) về thời điểm bạn làm một việc gì đó, điều này rất hữu ích cho các bản postmortem. Nó cũng chia sẻ thông tin đó với những người khác, nhờ vậy họ nắm bắt được tình hình hiện tại và không cần phải ngắt ngang quá trình troubleshooting (gỡ rối, khắc phục sự cố) của bạn.

¹⁴ Xem thêm "Kết quả phủ định là điều kỳ diệu" (Negative Results Are Magic) ở trang 144 để hiểu rõ hơn về điểm này.

¹⁵ Xem [Mea08] để biết cách tư duy về các hệ thống, và cũng xem [Coo00] và [Dek14] về những hạn chế của việc đi tìm một root cause (nguyên nhân gốc) duy nhất thay vì khảo sát toàn bộ hệ thống và môi trường của nó để tìm các yếu tố gây ra sự cố.



## Case Study (Nghiên cứu tình huống)

App Engine,¹⁶ một phần của Google Cloud Platform, là một sản phẩm platform-as-a-service (nền tảng dưới dạng dịch vụ) cho phép các developer (lập trình viên) xây dựng service (dịch vụ) trên hạ tầng của Google. Một trong những khách hàng nội bộ của chúng tôi đã gửi một báo cáo sự cố cho biết rằng gần đây họ thấy latency (độ trễ), mức sử dụng CPU, và số lượng process (tiến trình) đang chạy cần thiết để phục vụ traffic (lưu lượng) cho app của họ tăng lên đột biến; app này là một hệ thống quản lý nội dung (content-management system) được dùng để xây dựng tài liệu cho các developer.¹⁷ Khách hàng không thể tìm ra bất kỳ thay đổi nào gần đây trong code của họ có tương quan với việc tăng tài nguyên này, và cũng không có sự gia tăng nào về traffic đến app của họ (xem Hình 12-3), nên họ thắc mắc liệu có phải một thay đổi trong service của App Engine là nguyên nhân hay không.

Cuộc điều tra của chúng tôi phát hiện ra rằng latency quả thực đã tăng gần một bậc độ lớn (order of magnitude) (như trong Hình 12-4). Đồng thời, lượng CPU time (thời gian CPU) (Hình 12-5) và số lượng process phục vụ (Hình 12-6) đã tăng gần gấp bốn lần. Rõ ràng là có gì đó không ổn. Đã đến lúc bắt đầu troubleshooting (gỡ rối, chẩn đoán sự cố).

_(Hình 12-3: Số request mà ứng dụng nhận được mỗi giây, cho thấy một đợt tăng vọt ngắn rồi trở về bình thường.)_

_(Hình 12-4: Latency của ứng dụng, hiển thị các phân vị thứ 50, 95, và 99 (các đường), cùng với một heatmap (bản đồ nhiệt) cho thấy có bao nhiêu request rơi vào một khoảng latency nhất định tại bất kỳ thời điểm nào (sắc độ).)_

_(Hình 12-5: Tổng mức sử dụng CPU của ứng dụng.)_

_(Hình 12-6: Số lượng instance (thực thể) của ứng dụng.)_

Thông thường, một sự gia tăng đột ngột về latency và mức sử dụng tài nguyên cho thấy hoặc là traffic gửi đến hệ thống tăng lên, hoặc là có một thay đổi trong cấu hình hệ thống. Tuy nhiên, chúng tôi có thể dễ dàng loại trừ cả hai nguyên nhân khả dĩ này: trong khi một đợt tăng vọt traffic đến app vào khoảng 20:45 có thể giải thích cho một đợt tăng tài nguyên ngắn ngủi, thì chúng tôi sẽ kỳ vọng traffic trở về mức nền (baseline) khá sớm sau khi khối lượng request bình thường hóa. Đợt tăng vọt này chắc chắn không nên kéo dài suốt nhiều ngày, bắt đầu từ khi các developer của app gửi báo cáo và chúng tôi bắt đầu xem xét vấn đề. Thứ hai, sự thay đổi về hiệu năng xảy ra vào thứ Bảy, khi không có thay đổi nào đối với app cũng như đối với môi trường production (môi trường vận hành thực) đang được triển khai. Các đợt đẩy code (code push) và đẩy cấu hình (configuration push) gần đây nhất của service đã hoàn tất từ nhiều ngày trước đó. Hơn nữa, nếu vấn đề bắt nguồn từ chính service, thì chúng tôi sẽ kỳ vọng thấy các tác động tương tự trên những app khác sử dụng cùng hạ tầng. Tuy nhiên, không có app nào khác gặp phải các tác động tương tự.

Chúng tôi đã chuyển báo cáo sự cố này cho những đồng nghiệp tương ứng, là các developer của App Engine, để điều tra xem liệu khách hàng có đang gặp phải đặc thù bất thường nào trong hạ tầng phục vụ hay không. Các developer cũng không thể tìm thấy bất kỳ điều gì kỳ lạ. Tuy nhiên, một developer có để ý thấy một mối tương quan giữa việc tăng latency và sự gia tăng của một lời gọi API lưu trữ dữ liệu cụ thể, `merge_join`, vốn thường cho thấy việc lập chỉ mục (indexing) chưa tối ưu khi đọc từ datastore (kho dữ liệu). Việc thêm một composite index (chỉ mục tổ hợp) trên các thuộc tính mà app dùng để chọn các đối tượng từ datastore sẽ giúp tăng tốc các request đó, và về nguyên tắc, sẽ tăng tốc toàn bộ ứng dụng — nhưng chúng tôi cần phải xác định xem những thuộc tính nào cần được lập chỉ mục. Một cái nhìn nhanh vào code của ứng dụng không hé lộ bất kỳ "nghi phạm" rõ ràng nào.

Đã đến lúc lôi ra "vũ khí hạng nặng" trong bộ công cụ của chúng tôi: sử dụng Dapper [Sig10], chúng tôi truy vết (trace) các bước mà từng HTTP request riêng lẻ đã đi qua — từ lúc nó được nhận bởi một reverse proxy (proxy đảo ngược) ở frontend cho đến điểm mà code của app trả về một response — và xem xét các RPC (Remote Procedure Call, lời gọi thủ tục từ xa) do mỗi server tham gia xử lý request đó phát ra. Làm như vậy sẽ cho phép chúng tôi thấy được những thuộc tính nào được bao gồm trong các request đến datastore, rồi tạo ra các chỉ mục phù hợp.

Trong khi điều tra, chúng tôi phát hiện ra rằng các request lấy nội dung tĩnh như hình ảnh, vốn không được phục vụ từ datastore, cũng chậm hơn nhiều so với kỳ vọng. Khi nhìn vào các biểu đồ với độ chi tiết ở mức file (file-level granularity), chúng tôi thấy các response của chúng đã nhanh hơn rất nhiều chỉ vài ngày trước đó. Điều này hàm ý rằng mối tương quan quan sát được giữa `merge_join` và việc tăng latency là giả tạo (spurious), và rằng giả thuyết về lập chỉ mục chưa tối ưu của chúng tôi đã sai một cách chí mạng.

Khi xem xét các request lấy nội dung tĩnh chậm một cách bất ngờ này, hầu hết các RPC được gửi đi từ ứng dụng đều hướng đến một dịch vụ memcache, nên các request này lẽ ra phải rất nhanh — vào khoảng vài mili-giây. Những request này hóa ra quả thực rất nhanh, nên vấn đề có vẻ không bắt nguồn từ đó. Tuy nhiên, giữa thời điểm app bắt đầu xử lý một request và thời điểm nó thực hiện các RPC đầu tiên, có một khoảng khoảng 250 ms mà trong đó app đang làm… ờ thì, một việc gì đó. Bởi vì App Engine chạy code do người dùng cung cấp, nên đội SRE của nó không profile (đo lường, lập hồ sơ hiệu năng) hay kiểm tra code của app, vì vậy chúng tôi không thể biết app đang làm gì trong khoảng thời gian đó; tương tự, Dapper cũng không thể giúp truy tìm chuyện gì đang xảy ra vì nó chỉ có thể trace các lời gọi RPC, mà chẳng có lời gọi nào được thực hiện trong khoảng thời gian đó.

Đối diện với điều mà, đến thời điểm này, đã khá là một bí ẩn, chúng tôi quyết định không giải nó… vội. Khách hàng có một đợt ra mắt công khai (public launch) được lên lịch vào tuần kế tiếp, và chúng tôi không chắc mình có thể sớm xác định được vấn đề và sửa nó đến mức nào. Thay vào đó, chúng tôi khuyến nghị khách hàng tăng lượng tài nguyên cấp cho app của họ lên loại instance dồi dào CPU nhất hiện có. Làm như vậy đã giảm latency của app xuống các mức chấp nhận được, dù không thấp như chúng tôi mong muốn. Chúng tôi kết luận rằng việc giảm thiểu latency này là đủ tốt để đội ngũ có thể tiến hành đợt ra mắt của họ một cách thành công, rồi sau đó điều tra một cách thong thả.¹⁸

Đến lúc này, chúng tôi nghi ngờ rằng app đã là nạn nhân của một nguyên nhân phổ biến khác gây ra việc tăng đột ngột về latency và mức sử dụng tài nguyên: một sự thay đổi về loại công việc (type of work). Chúng tôi đã thấy có sự gia tăng số lượt ghi (write) vào datastore từ app, ngay trước khi latency của nó tăng lên, nhưng vì sự gia tăng này không lớn lắm — và cũng không kéo dài — nên chúng tôi đã bỏ qua nó như một sự trùng hợp. Tuy nhiên, hành vi này quả thực giống với một mẫu hình (pattern) phổ biến: một instance của app được khởi tạo bằng cách đọc các đối tượng từ datastore, rồi lưu trữ chúng trong bộ nhớ của instance đó. Bằng cách làm vậy, instance tránh việc phải đọc dữ liệu cấu hình ít khi thay đổi từ datastore trên mỗi request, mà thay vào đó kiểm tra các đối tượng đang nằm trong bộ nhớ (in-memory). Khi đó, thời gian cần để xử lý các request sẽ thường tỷ lệ thuận với lượng dữ liệu cấu hình.¹⁹ Chúng tôi không thể chứng minh rằng hành vi này là gốc rễ của vấn đề, nhưng nó là một antipattern (mẫu hình phản tác dụng) phổ biến.

Các developer của app đã thêm instrumentation (đo đạc, gắn công cụ đo) để hiểu xem app đang dành thời gian ở đâu. Họ xác định được một method (phương thức) được gọi trên mỗi request, có nhiệm vụ kiểm tra xem một người dùng có được đưa vào whitelist (danh sách cho phép) để truy cập một đường dẫn (path) nhất định hay không. Method này sử dụng một lớp cache (caching layer) nhằm tối thiểu hóa số lần truy cập đến cả datastore và dịch vụ memcache, bằng cách giữ các đối tượng whitelist trong bộ nhớ của các instance. Như một trong các developer của app đã nhận xét trong quá trình điều tra: "Tôi vẫn chưa biết đám cháy ở đâu, nhưng tôi đang bị mù bởi khói bốc ra từ cái whitelist cache này."

Một thời gian sau, root cause (nguyên nhân gốc rễ) đã được tìm thấy: do một bug tồn tại từ lâu trong hệ thống kiểm soát truy cập (access control) của app, mỗi khi một đường dẫn cụ thể nào đó được truy cập, một đối tượng whitelist sẽ được tạo ra và lưu vào datastore. Trong giai đoạn chuẩn bị cho đợt ra mắt, một trình quét bảo mật tự động (automated security scanner) đã kiểm thử app để tìm các lỗ hổng, và như một tác dụng phụ, đợt quét của nó đã tạo ra hàng nghìn đối tượng whitelist chỉ trong vòng nửa giờ. Những đối tượng whitelist dư thừa này sau đó phải được kiểm tra trên mỗi request đến app, dẫn đến các response chậm một cách bệnh lý (pathologically slow) — mà không hề tạo ra bất kỳ lời gọi RPC nào từ app đến các service khác. Việc sửa bug và xóa những đối tượng đó đã đưa hiệu năng của app trở về các mức kỳ vọng.

> _**Giải thích:** Đây là một bài học kinh điển về troubleshooting: mối tương quan (`merge_join` ↔ latency) không có nghĩa là quan hệ nhân quả. Manh mối thực sự nằm ở khoảng 250 ms "im lặng" không có RPC nào — vì các công cụ trace dựa trên RPC (như Dapper) bị "mù" ở đó. Chỉ khi developer thêm instrumentation vào trong chính code của app, họ mới lần ra được vòng lặp duyệt qua hàng nghìn đối tượng whitelist nằm trong bộ nhớ. Bài học: hãy luôn nghi ngờ các tương quan giả tạo, và đảm bảo có observability cả ở những đoạn code mà công cụ chung không nhìn thấy được._

## Making Troubleshooting Easier (Làm cho việc Troubleshooting dễ dàng hơn)

Có nhiều cách để đơn giản hóa và tăng tốc việc troubleshooting. Có lẽ những cách nền tảng nhất là:

- Xây dựng tính quan sát được (observability) — với cả các metric kiểu white-box (hộp trắng) lẫn các log có cấu trúc (structured logs) — vào trong mỗi thành phần ngay từ nền móng.
- Thiết kế các hệ thống với những giao diện (interface) giữa các thành phần được hiểu rõ và có thể quan sát được.

Việc đảm bảo rằng thông tin có sẵn theo một cách nhất quán xuyên suốt toàn hệ thống — chẳng hạn, sử dụng một định danh request duy nhất (unique request identifier) xuyên suốt chuỗi các RPC được tạo ra bởi các thành phần khác nhau — sẽ giảm bớt nhu cầu phải tự suy ra xem mục log nào trên một thành phần ở thượng nguồn (upstream) khớp với mục log nào trên một thành phần ở hạ nguồn (downstream), từ đó rút ngắn thời gian chẩn đoán và phục hồi.

Các vấn đề trong việc biểu diễn đúng trạng thái thực tế khi có một thay đổi về code hoặc một thay đổi về môi trường thường dẫn đến nhu cầu phải troubleshooting. Việc đơn giản hóa, kiểm soát, và ghi log lại những thay đổi như vậy có thể làm giảm nhu cầu troubleshooting, và khiến nó dễ dàng hơn khi nó xảy ra.

## Conclusion (Kết luận)

Chúng ta đã xem xét một số bước mà bạn có thể thực hiện để làm cho quá trình troubleshooting trở nên rõ ràng và dễ hiểu đối với những người mới, để họ cũng có thể trở nên hiệu quả trong việc giải quyết vấn đề. Việc áp dụng một cách tiếp cận có hệ thống đối với troubleshooting — thay vì dựa vào may mắn hay kinh nghiệm — có thể giúp giới hạn được thời gian phục hồi (time to recovery) của các service của bạn, mang lại trải nghiệm tốt hơn cho người dùng của bạn.

---

¹⁶ Xem https://cloud.google.com/appengine.

¹⁷ Chúng tôi đã nén lại và đơn giản hóa nghiên cứu tình huống này để hỗ trợ việc hiểu.

¹⁸ Mặc dù việc ra mắt với một bug chưa được xác định là không lý tưởng, nhưng thường là không thực tế nếu muốn loại bỏ mọi bug đã biết. Thay vào đó, đôi khi chúng ta phải xoay xở với những biện pháp tốt-thứ-nhì và giảm thiểu rủi ro tốt nhất có thể, bằng cách vận dụng phán đoán kỹ thuật đúng đắn.

¹⁹ Việc tra cứu trong datastore có thể dùng một index để tăng tốc việc so sánh, nhưng một cách triển khai in-memory thường gặp lại là một vòng lặp `for` đơn giản so sánh trên toàn bộ các đối tượng đã được cache. Nếu chỉ có vài đối tượng thì việc này mất thời gian tuyến tính (linear time) cũng chẳng sao — nhưng điều này có thể gây ra sự gia tăng đáng kể về latency và mức sử dụng tài nguyên khi số lượng đối tượng được cache tăng lên.



