# Phần II — Principles (Các nguyên lý)

Phần này xem xét các nguyên lý nền tảng cho cách các nhóm SRE thường làm việc—những mẫu hình (pattern), hành vi, và những mối quan tâm có ảnh hưởng đến lĩnh vực chung của hoạt động vận hành SRE.

Chương đầu tiên trong phần này, và cũng là phần quan trọng nhất cần đọc nếu bạn muốn có được bức tranh bao quát nhất về việc SRE thực sự làm gì, và chúng tôi tư duy về nó như thế nào, chính là Chương 3, Embracing Risk (Chấp nhận rủi ro). Chương này nhìn nhận SRE qua lăng kính rủi ro—việc đánh giá, quản lý rủi ro, và việc sử dụng error budget (ngân sách lỗi) để đưa ra những cách tiếp cận trung lập một cách hữu ích cho việc quản lý dịch vụ.

Service level objectives (SLO — các mục tiêu mức độ dịch vụ) là một đơn vị khái niệm nền tảng khác của SRE. Ngành công nghiệp thường gộp chung những khái niệm khác biệt nhau dưới cái tên gọi chung là service level agreements (SLA — các thỏa thuận mức độ dịch vụ), một xu hướng khiến việc tư duy rõ ràng về những khái niệm này trở nên khó khăn hơn. Chương 4, Service Level Objectives, cố gắng tách bạch các indicator (chỉ số) khỏi các objective (mục tiêu) và khỏi các agreement (thỏa thuận), xem xét cách SRE sử dụng từng thuật ngữ này, và đưa ra một số khuyến nghị về cách tìm ra những metric (số liệu đo) hữu ích cho chính các ứng dụng của bạn.

Loại bỏ toil (việc lặp tay nhàm chán, không tạo giá trị lâu dài) là một trong những nhiệm vụ quan trọng nhất của SRE, và là chủ đề của Chương 5, Eliminating Toil (Loại bỏ toil). Chúng tôi định nghĩa toil là công việc vận hành tầm thường, lặp đi lặp lại, không mang lại giá trị bền vững, và tăng tuyến tính theo sự tăng trưởng của dịch vụ.

Dù là ở Google hay ở bất kỳ nơi nào khác, monitoring (giám sát) là một thành phần tuyệt đối thiết yếu để làm đúng việc trong môi trường production. Nếu bạn không thể monitor một dịch vụ, bạn sẽ không biết điều gì đang diễn ra, và nếu bạn mù tịt về những gì đang diễn ra, bạn không thể đạt được reliability (độ tin cậy). Hãy đọc Chương 6, Monitoring Distributed Systems (Giám sát các hệ thống phân tán), để có một số khuyến nghị về việc monitor cái gì và monitor như thế nào, cùng một số best practice (thực hành tốt nhất) không phụ thuộc vào cách triển khai cụ thể.

Trong Chương 7, The Evolution of Automation at Google (Sự tiến hóa của tự động hóa tại Google), chúng tôi xem xét cách tiếp cận của SRE đối với automation (tự động hóa), và đi qua một số case study (nghiên cứu tình huống) về việc SRE đã triển khai automation như thế nào, cả những trường hợp thành công lẫn không thành công.

Hầu hết các công ty xem release engineering (kỹ thuật phát hành) như một việc làm cho có, nghĩ đến sau cùng. Tuy nhiên, như bạn sẽ học được trong Chương 8, Release Engineering, release engineering không chỉ có vai trò then chốt đối với sự ổn định tổng thể của hệ thống—vì phần lớn các sự cố ngừng dịch vụ (outage) đều bắt nguồn từ việc đẩy (push) một thay đổi nào đó. Nó còn là cách tốt nhất để đảm bảo rằng các bản release nhất quán với nhau.

Là một nguyên lý cốt lõi của bất kỳ hoạt động kỹ thuật phần mềm hiệu quả nào, không chỉ riêng kỹ thuật hướng đến reliability, simplicity (sự đơn giản) là một phẩm chất mà một khi đã đánh mất thì có thể cực kỳ khó để giành lại. Tuy vậy, như câu ngạn ngữ xưa vẫn nói, một hệ thống phức tạp mà hoạt động được thì tất yếu phải tiến hóa từ một hệ thống đơn giản mà hoạt động được. Chương 9, Simplicity (Sự đơn giản), đi sâu vào chủ đề này một cách chi tiết.

## Further Reading from Google SRE (Đọc thêm từ Google SRE)

Gia tăng tốc độ phát triển sản phẩm (product velocity) một cách an toàn là một nguyên lý cốt lõi đối với bất kỳ tổ chức nào. Trong bài "Making Push On Green a Reality" [Kle14], xuất bản vào tháng 10 năm 2014, chúng tôi cho thấy rằng việc đưa con người ra khỏi quy trình release có thể, một cách nghịch lý, làm giảm toil của các SRE trong khi vẫn gia tăng reliability của hệ thống.

> _**Giải thích:** "Push On Green" là ý tưởng tự động đẩy bản release lên production ngay khi tất cả các đèn kiểm thử/giám sát đều "xanh" (green = đạt), thay vì chờ một người bấm nút phê duyệt thủ công. Nghịch lý ở chỗ: trực giác cho rằng bỏ con người ra sẽ làm hệ thống kém an toàn hơn, nhưng thực tế con người làm thủ công lại hay sai sót và chậm chạp; còn quy trình tự động đã được kiểm chứng kỹ thì vừa nhất quán, vừa nhanh, lại vừa đỡ tốn công sức (toil) cho đội ngũ._


# Chương 3 · Embracing Risk (Chấp nhận rủi ro)

> Bản dịch tiếng Việt sách **"Site Reliability Engineering"** (Google, O'Reilly 2016). Dịch **đầy đủ, không lược bỏ** (đã qua bước verify đối chiếu); giữ nguyên thuật ngữ kỹ thuật/SRE tiếng Anh (error budget, availability, risk tolerance, SLO…), kèm giải thích _in nghiêng_ ở chỗ cần ngữ cảnh. Dùng cho mục đích học cá nhân.



_Tác giả: Marc Alvidrez_
_Biên tập: Kavita Guliani_

Bạn có thể nghĩ rằng Google sẽ cố gắng xây dựng các dịch vụ đạt độ tin cậy 100% — những dịch vụ không bao giờ hỏng. Tuy nhiên, hóa ra qua một ngưỡng nhất định, việc tăng reliability (độ tin cậy) lại trở nên tệ hơn cho một dịch vụ (và cho người dùng của nó) chứ không phải tốt hơn! Độ tin cậy cực cao đi kèm với một cái giá: việc tối đa hóa độ ổn định sẽ giới hạn tốc độ phát triển tính năng mới và tốc độ đưa sản phẩm đến tay người dùng, đồng thời làm tăng chi phí một cách đáng kể, qua đó lại làm giảm số lượng tính năng mà một team có đủ khả năng cung cấp. Hơn nữa, người dùng thường không nhận ra sự khác biệt giữa độ tin cậy cao và độ tin cậy cực cao của một dịch vụ, bởi trải nghiệm người dùng bị chi phối bởi những thành phần kém tin cậy hơn như mạng di động (cellular network) hay chính thiết bị họ đang dùng. Nói đơn giản, một người dùng trên chiếc smartphone có độ tin cậy 99% không thể phân biệt được sự khác nhau giữa dịch vụ có độ tin cậy 99,99% và 99,999%! Với suy nghĩ đó, thay vì chỉ đơn thuần tối đa hóa uptime (thời gian hệ thống hoạt động), Site Reliability Engineering tìm cách cân bằng giữa rủi ro mất khả dụng (unavailability) với các mục tiêu đổi mới nhanh chóng và vận hành dịch vụ hiệu quả, sao cho mức độ hài lòng tổng thể của người dùng — về tính năng, dịch vụ và hiệu năng — được tối ưu hóa.

> _**Giải thích:** Hãy hình dung một con đường mà cứ thêm một "số 9" độ tin cậy thì chi phí lại tăng gấp nhiều lần. Vì người dùng đã chịu "thắt cổ chai" ở mạng 4G hay chiếc điện thoại cũ của họ, nên việc dịch vụ chạy ổn định hơn nữa cũng giống như lắp động cơ siêu xe vào chiếc ô tô bị kẹt xe: tốn kém mà chẳng ai cảm nhận được khác biệt._

## Quản lý rủi ro (Managing Risk)

Các hệ thống thiếu tin cậy có thể nhanh chóng bào mòn niềm tin của người dùng, nên chúng ta muốn giảm khả năng hệ thống gặp sự cố. Tuy nhiên, kinh nghiệm cho thấy khi xây dựng hệ thống, chi phí không tăng tuyến tính theo từng mức tăng của reliability — một cải thiện nhỏ về reliability có thể tốn kém gấp 100 lần so với mức cải thiện trước đó. Sự tốn kém này có hai chiều:

Chi phí tài nguyên máy móc/tính toán dư thừa (redundant)
:   Chi phí gắn liền với thiết bị dự phòng, ví dụ như thiết bị cho phép chúng ta đưa hệ thống offline để bảo trì định kỳ hoặc bảo trì ngoài dự kiến, hoặc cung cấp không gian để lưu các khối mã chẵn lẻ (parity code blocks) nhằm đảm bảo một mức độ bền vững dữ liệu (data durability) tối thiểu.

Chi phí cơ hội (opportunity cost)
:   Chi phí mà một tổ chức phải gánh chịu khi nó phân bổ nguồn lực kỹ thuật để xây dựng các hệ thống hay tính năng nhằm giảm rủi ro, thay vì xây dựng những tính năng mà người dùng cuối có thể trực tiếp nhìn thấy hoặc sử dụng. Những kỹ sư này không còn làm việc trên các tính năng và sản phẩm mới dành cho người dùng cuối nữa.

Trong SRE, chúng ta quản lý reliability của dịch vụ phần lớn thông qua việc quản lý rủi ro. Chúng ta hình dung rủi ro như một dải liên tục (continuum). Chúng ta đặt tầm quan trọng ngang nhau giữa việc tìm cách thiết kế độ tin cậy cao hơn vào các hệ thống của Google và việc xác định mức độ chấp nhận rủi ro phù hợp cho những dịch vụ chúng ta đang vận hành. Làm như vậy cho phép chúng ta thực hiện một phân tích chi phí/lợi ích để xác định, chẳng hạn, nên đặt Search, Ads, Gmail hay Photos ở đâu trên dải rủi ro (phi tuyến tính) đó. Mục tiêu của chúng ta là điều chỉnh một cách tường minh để mức rủi ro mà một dịch vụ nhất định gánh chịu khớp với mức rủi ro mà doanh nghiệp sẵn sàng chấp nhận. Chúng ta nỗ lực làm cho một dịch vụ đủ tin cậy, nhưng không tin cậy hơn mức cần thiết. Nghĩa là, khi đặt một mục tiêu availability (độ khả dụng) là 99,99%, chúng ta muốn vượt qua nó, nhưng không vượt quá nhiều: việc vượt quá nhiều sẽ lãng phí các cơ hội để thêm tính năng vào hệ thống, dọn dẹp nợ kỹ thuật (technical debt), hoặc giảm chi phí vận hành của nó. Theo một nghĩa nào đó, chúng ta xem mục tiêu availability vừa là mức tối thiểu vừa là mức tối đa. Lợi thế then chốt của cách định hình này là nó mở khóa cho việc chấp nhận rủi ro một cách tường minh và có cân nhắc.

> _**Giải thích:** Điểm bất ngờ ở đây là mục tiêu 99,99% vừa là sàn vừa là trần. Giống như bạn được giao chỉ tiêu đến đúng giờ chứ không phải đến càng sớm càng tốt: nếu ngày nào cũng đến sớm 2 tiếng, nghĩa là bạn đã lãng phí thời gian lẽ ra dùng cho việc khác. Đạt độ tin cậy "quá mức" cũng là một dạng lãng phí nguồn lực kỹ thuật._

## Đo lường rủi ro dịch vụ (Measuring Service Risk)

Theo thông lệ chuẩn tại Google, chúng ta thường được phục vụ tốt nhất bằng cách xác định một metric (chỉ số đo lường) khách quan để đại diện cho thuộc tính của hệ thống mà chúng ta muốn tối ưu hóa. Bằng cách đặt ra một mục tiêu, chúng ta có thể đánh giá hiệu năng hiện tại và theo dõi sự cải thiện hay suy giảm theo thời gian. Đối với rủi ro dịch vụ, không dễ thấy ngay được làm thế nào để rút gọn tất cả các yếu tố tiềm năng thành một metric duy nhất. Sự cố dịch vụ có thể gây ra nhiều hệ quả tiềm tàng, bao gồm sự không hài lòng, tổn hại, hoặc mất niềm tin của người dùng; thất thoát doanh thu trực tiếp hoặc gián tiếp; tác động đến thương hiệu hay danh tiếng; và sự đưa tin bất lợi từ báo chí. Rõ ràng, một số yếu tố trong đó rất khó đo lường. Để làm cho bài toán này trở nên khả thi và nhất quán trên nhiều loại hệ thống mà chúng ta vận hành, chúng ta tập trung vào thời gian downtime ngoài kế hoạch (unplanned downtime).

Đối với hầu hết các dịch vụ, cách thẳng thắn nhất để biểu diễn mức độ chấp nhận rủi ro là theo mức downtime ngoài kế hoạch có thể chấp nhận được. Unplanned downtime được nắm bắt bởi mức service availability mong muốn, thường được biểu diễn theo số lượng "số 9" (nines) mà chúng ta muốn cung cấp: availability 99,9%, 99,99%, hoặc 99,999%. Mỗi số 9 tăng thêm tương ứng với một mức cải thiện theo bậc độ lớn (order of magnitude) tiến về phía availability 100%. Đối với các hệ thống phục vụ (serving systems), metric này theo truyền thống được tính dựa trên tỷ lệ uptime của hệ thống (xem Phương trình 3-1).

**Phương trình 3-1. Availability dựa trên thời gian (Time-based availability)**

$$availability = \frac{uptime}{uptime + downtime}$$

Sử dụng công thức này trong khoảng thời gian một năm, chúng ta có thể tính được số phút downtime có thể chấp nhận được để đạt một số lượng "số 9" availability nhất định. Ví dụ, một hệ thống với mục tiêu availability là 99,99% có thể bị down tối đa 52,56 phút trong một năm mà vẫn nằm trong mục tiêu availability của nó; xem Phụ lục A để có bảng tra cứu.

Tuy nhiên, tại Google, một metric availability dựa trên thời gian thường không có nhiều ý nghĩa, bởi chúng ta đang nhìn vào các dịch vụ phân tán trên toàn cầu (globally distributed services). Cách tiếp cận của chúng ta về cô lập lỗi (fault isolation) khiến cho rất có khả năng là tại bất kỳ thời điểm nào, chúng ta vẫn đang phục vụ ít nhất một phần lưu lượng (traffic) của một dịch vụ nhất định ở đâu đó trên thế giới (tức là, chúng ta luôn "up" ít nhất một phần ở mọi thời điểm). Do đó, thay vì sử dụng các metric xoay quanh uptime, chúng ta định nghĩa availability theo tỷ lệ request thành công (request success rate). Phương trình 3-2 cho thấy cách tính metric dựa trên năng suất (yield-based) này trong một cửa sổ trượt (rolling window) (tức là, tỷ lệ các request thành công trong cửa sổ một ngày).

**Phương trình 3-2. Availability tổng hợp (Aggregate availability)**

$$availability = \frac{\text{số request thành công}}{\text{tổng số request}}$$

Ví dụ, một hệ thống phục vụ 2,5 triệu request trong một ngày với mục tiêu availability hằng ngày là 99,99% có thể chịu được tối đa 250 lỗi mà vẫn đạt mục tiêu của nó cho ngày hôm đó.

Trong một ứng dụng điển hình, không phải tất cả các request đều như nhau: việc làm hỏng một request đăng ký người dùng mới khác với việc làm hỏng một request đang poll (thăm dò) email mới ở chế độ nền. Tuy nhiên, trong nhiều trường hợp, availability được tính theo tỷ lệ request thành công trên toàn bộ request là một phép xấp xỉ hợp lý cho unplanned downtime, xét từ góc nhìn của người dùng cuối.

Việc định lượng unplanned downtime dưới dạng tỷ lệ request thành công cũng làm cho metric availability này dễ áp dụng hơn cho những hệ thống vốn không trực tiếp phục vụ người dùng cuối. Hầu hết các hệ thống không-phục-vụ (nonserving systems) (ví dụ: các hệ thống batch, pipeline, storage và transactional) đều có một khái niệm rõ ràng về các đơn vị công việc (units of work) thành công và không thành công. Thật vậy, mặc dù các hệ thống được thảo luận trong chương này chủ yếu là các serving system phục vụ người tiêu dùng và hạ tầng, nhiều nguyên tắc tương tự cũng áp dụng cho các nonserving system với mức điều chỉnh tối thiểu.

Ví dụ, một tiến trình batch chuyên trích xuất (extract), biến đổi (transform) và chèn (insert) nội dung của một trong các cơ sở dữ liệu khách hàng của chúng ta vào một data warehouse (kho dữ liệu) để phục vụ phân tích sâu hơn có thể được thiết lập để chạy định kỳ. Bằng cách dùng một tỷ lệ request thành công được định nghĩa theo số bản ghi (records) được xử lý thành công và không thành công, chúng ta có thể tính được một metric availability hữu ích, bất chấp việc hệ thống batch không chạy liên tục.

Hầu hết các trường hợp, chúng ta đặt mục tiêu availability theo quý cho một dịch vụ và theo dõi hiệu năng so với những mục tiêu đó trên cơ sở hằng tuần, hoặc thậm chí hằng ngày. Chiến lược này cho phép chúng ta quản lý dịch vụ hướng tới một mục tiêu availability ở mức cao bằng cách tìm kiếm, truy vết và khắc phục các sai lệch (deviations) đáng kể khi chúng chắc chắn sẽ phát sinh. Xem Chương 4 để biết thêm chi tiết.



## Risk Tolerance of Services (Mức độ chấp nhận rủi ro của các service)

Việc xác định risk tolerance (mức độ chấp nhận rủi ro) của một service có nghĩa là gì? Trong một môi trường được quy chuẩn hóa hoặc với các hệ thống safety-critical (trọng yếu về an toàn), risk tolerance của các service thường được xây dựng trực tiếp ngay trong định nghĩa cơ bản của sản phẩm hay service. Tại Google, risk tolerance của các service có xu hướng được định nghĩa kém rõ ràng hơn.

Để xác định risk tolerance của một service, SRE phải làm việc cùng các product owner (chủ sở hữu sản phẩm) nhằm biến một tập các mục tiêu kinh doanh (business goal) thành những mục tiêu (objective) tường minh mà chúng ta có thể kỹ thuật hóa để hướng tới. Trong trường hợp này, các business goal mà chúng ta quan tâm có tác động trực tiếp đến performance (hiệu năng) và reliability của service được cung cấp. Trên thực tế, việc chuyển đổi này nói thì dễ hơn làm. Trong khi các consumer service (service hướng tới người dùng cuối) thường có product owner rõ ràng, thì với các infrastructure service (service hạ tầng, ví dụ: hệ thống lưu trữ hay một lớp HTTP caching đa dụng) lại hiếm khi có một cấu trúc product ownership tương tự. Chúng ta sẽ lần lượt thảo luận trường hợp consumer và trường hợp infrastructure.

> _**Giải thích:** "Risk tolerance" của một service là mức rủi ro (về việc service ngừng hoạt động, chậm, hay lỗi) mà doanh nghiệp sẵn sàng chấp nhận. Ví dụ đời thực: một ngân hàng gần như không chấp nhận hệ thống giao dịch sập (risk tolerance thấp), trong khi một trang blog cá nhân có thể chịu được vài phút downtime mà chẳng ai để ý (risk tolerance cao). "Safety-critical system" là hệ thống mà lỗi có thể gây nguy hiểm tính mạng (như phần mềm điều khiển máy bay), nên rủi ro chấp nhận được phải ghi rõ ngay từ đầu trong đặc tả._

### Identifying the Risk Tolerance of Consumer Services (Xác định risk tolerance của các consumer service)

Các consumer service của chúng ta thường có một product team (đội sản phẩm) đóng vai trò là chủ sở hữu kinh doanh của một ứng dụng. Ví dụ, Search, Google Maps, và Google Docs mỗi sản phẩm đều có product manager riêng. Những product manager này có nhiệm vụ thấu hiểu người dùng và hoạt động kinh doanh, và định hình sản phẩm để thành công trên thị trường. Khi tồn tại một product team, đội đó thường là nguồn thông tin tốt nhất để thảo luận về các yêu cầu reliability cho một service. Trong trường hợp không có product team chuyên trách, các kỹ sư xây dựng hệ thống thường đảm nhận vai trò này, dù họ có ý thức được điều đó hay không.

Có nhiều yếu tố cần cân nhắc khi đánh giá risk tolerance của các service, chẳng hạn như sau:

- Cần mức availability nào?
- Các loại failure khác nhau có tác động khác nhau lên service hay không?
- Làm thế nào chúng ta có thể dùng chi phí (cost) của service để giúp định vị service trên thang đo rủi ro (risk continuum)?
- Còn những service metric nào khác quan trọng cần đưa vào tính toán?

#### Target level of availability (Mức availability mục tiêu)

Mức availability mục tiêu (target level of availability) cho một service nhất định của Google thường phụ thuộc vào chức năng mà nó cung cấp và cách service đó được định vị trên thị trường. Danh sách sau đây bao gồm các vấn đề cần cân nhắc:

- Người dùng sẽ kỳ vọng mức service nào?
- Service này có gắn trực tiếp với doanh thu hay không (doanh thu của chúng ta, hoặc doanh thu của khách hàng của chúng ta)?
- Đây là một service có trả phí, hay miễn phí?
- Nếu có đối thủ cạnh tranh trên thị trường, các đối thủ đó cung cấp mức service nào?
- Service này nhắm tới người dùng cuối (consumer), hay nhắm tới doanh nghiệp (enterprise)?

Hãy xét các yêu cầu của Google Apps for Work. Phần lớn người dùng của nó là người dùng enterprise, một số lớn và một số nhỏ. Các doanh nghiệp này phụ thuộc vào các service của Google Apps for Work (ví dụ: Gmail, Calendar, Drive, Docs) để cung cấp những công cụ giúp nhân viên của họ thực hiện công việc hằng ngày. Nói cách khác, một sự cố ngừng hoạt động (outage) của một service Google Apps for Work không chỉ là một outage đối với Google, mà còn là một outage đối với tất cả các doanh nghiệp đang phụ thuộc trọng yếu vào chúng ta. Với một service Google Apps for Work điển hình, chúng ta có thể đặt một mục tiêu availability theo quý dành cho bên ngoài (external quarterly availability target) là 99,9%, và hậu thuẫn cho mục tiêu này bằng một mục tiêu availability nội bộ (internal) mạnh hơn cùng một hợp đồng quy định các khoản phạt nếu chúng ta không đạt được mục tiêu external đã cam kết.

YouTube mang đến một tập các cân nhắc mang tính tương phản. Khi Google mua lại YouTube, chúng ta phải quyết định availability target phù hợp cho website. Vào năm 2006, YouTube tập trung vào người dùng cuối và đang ở một giai đoạn rất khác trong vòng đời kinh doanh của nó so với Google ở thời điểm đó. Mặc dù YouTube đã có một sản phẩm tuyệt vời, nó vẫn đang thay đổi và tăng trưởng nhanh chóng. Chúng ta đặt một availability target thấp hơn cho YouTube so với các sản phẩm enterprise của mình, bởi vì việc phát triển tính năng nhanh chóng (rapid feature development) tương ứng quan trọng hơn.

#### Types of failures (Các loại failure)

Hình thái kỳ vọng của các failure (expected shape of failures) đối với một service nhất định là một cân nhắc quan trọng khác. Hoạt động kinh doanh của chúng ta có khả năng chống chịu (resilient) đến đâu trước downtime của service? Điều nào tệ hơn cho service: một tỷ lệ failure thấp diễn ra liên tục, hay một sự cố outage làm sập toàn bộ site theo thời điểm? Cả hai loại failure đều có thể dẫn đến cùng một con số lỗi tuyệt đối, nhưng có thể có những tác động hết sức khác nhau lên hoạt động kinh doanh.

Một ví dụ minh họa cho sự khác biệt giữa outage toàn phần và outage một phần xuất hiện một cách tự nhiên trong các hệ thống phục vụ thông tin riêng tư. Hãy xét một ứng dụng quản lý danh bạ (contact management), và sự khác biệt giữa một bên là các failure không liên tục khiến ảnh đại diện (profile picture) không hiển thị được, với một bên là một tình huống failure dẫn đến việc danh bạ riêng tư của một người dùng bị hiển thị cho một người dùng khác. Trường hợp đầu rõ ràng là một trải nghiệm người dùng tồi, và SRE sẽ làm việc để khắc phục (remediate) vấn đề một cách nhanh chóng. Tuy nhiên, ở trường hợp thứ hai, rủi ro phơi bày dữ liệu riêng tư có thể dễ dàng làm xói mòn lòng tin cơ bản của người dùng theo một cách nghiêm trọng. Do đó, việc đánh sập (take down) toàn bộ service sẽ là hành động phù hợp trong giai đoạn debug và dọn dẹp (clean-up) tiềm năng cho trường hợp thứ hai.

Ở một thái cực khác trong số các service mà Google cung cấp, đôi khi việc có những outage định kỳ trong các khoảng thời gian bảo trì (maintenance window) lại là chấp nhận được. Một số năm trước đây, Ads Frontend từng là một service như vậy. Nó được các nhà quảng cáo (advertiser) và các nhà xuất bản website (website publisher) sử dụng để thiết lập, cấu hình, chạy, và giám sát (monitor) các chiến dịch quảng cáo của họ. Bởi vì hầu hết công việc này diễn ra trong giờ hành chính bình thường, chúng ta xác định rằng những outage thỉnh thoảng, định kỳ, theo lịch dưới dạng các maintenance window là chấp nhận được, và chúng ta tính những outage theo lịch này là planned downtime (thời gian ngừng hoạt động có kế hoạch), chứ không phải unplanned downtime (thời gian ngừng hoạt động ngoài kế hoạch).

> _**Giải thích:** Một outage một phần liên tục (ví dụ 0,1% request lỗi rải đều) và một outage toàn phần ngắn (ví dụ sập 5 phút) có thể tạo ra cùng tổng số lỗi, nhưng cảm nhận rất khác nhau. Cũng giống như một tiệm cà phê: pha hỏng 1 ly trong mỗi 1000 ly suốt cả ngày thì khách hầu như không bực, nhưng đóng cửa hẳn 5 phút giữa giờ cao điểm thì cả hàng dài khách bỏ đi. Riêng với dữ liệu riêng tư bị lộ thì hậu quả lại nghiêng hẳn về phía nghiêm trọng, nên thà tắt service còn hơn để rò rỉ tiếp._

#### Cost (Chi phí)

Chi phí (cost) thường là yếu tố then chốt trong việc xác định availability target phù hợp cho một service. Ads ở một vị thế đặc biệt thuận lợi để thực hiện sự đánh đổi (trade-off) này, bởi vì việc request thành công và thất bại có thể được quy đổi trực tiếp thành doanh thu thu được hoặc mất đi. Khi xác định availability target cho mỗi service, chúng ta đặt ra những câu hỏi như:

- Nếu chúng ta xây dựng và vận hành các hệ thống này ở mức cao hơn một "số chín" (one more nine) về availability, mức gia tăng doanh thu của chúng ta sẽ là bao nhiêu?
- Khoản doanh thu tăng thêm này có bù đắp được cho chi phí để đạt tới mức reliability đó hay không?

Để làm phương trình đánh đổi này cụ thể hơn, hãy xét bài toán chi phí/lợi ích (cost/benefit) sau đây cho một service ví dụ trong đó mỗi request có giá trị bằng nhau:

| Hạng mục | Giá trị |
| --- | --- |
| Cải thiện đề xuất cho availability target (Proposed improvement in availability target) | 99,9% → 99,99% |
| Mức tăng availability đề xuất (Proposed increase in availability) | 0,09% |
| Doanh thu của service (Service revenue) | $1M |
| Giá trị của việc cải thiện availability (Value of improved availability) | $1M * 0,0009 = $900 |

Trong trường hợp này, nếu chi phí để cải thiện availability thêm một "số chín" nhỏ hơn $900, thì khoản đầu tư đó là đáng giá. Nếu chi phí lớn hơn $900, các chi phí sẽ vượt quá mức tăng doanh thu dự kiến.

> _**Giải thích:** "Một số chín" (one nine) là một bậc trong chuỗi 90%, 99%, 99,9%, 99,99%... Mỗi lần thêm một số chín, downtime cho phép giảm đi 10 lần, nhưng chi phí kỹ thuật để đạt được lại tăng vọt. Phép tính trên cho thấy nếu doanh thu chỉ $1M thì việc nâng từ 99,9% lên 99,99% chỉ "cứu" thêm khoảng $900 doanh thu — không đáng bỏ ra hàng chục nghìn đô để đạt được, trừ khi chi phí thực sự dưới $900._

Việc đặt ra các mục tiêu này có thể khó hơn khi chúng ta không có một hàm chuyển đổi đơn giản giữa reliability và doanh thu. Một chiến lược hữu ích có thể là cân nhắc tỷ lệ lỗi nền (background error rate) của các ISP trên Internet. Nếu các failure đang được đo lường từ góc nhìn của người dùng cuối, và nếu có thể đẩy error rate của service xuống dưới background error rate, thì những lỗi đó sẽ chìm vào nhiễu (noise) của kết nối Internet đối với một người dùng nhất định. Mặc dù có những khác biệt đáng kể giữa các ISP và các protocol (ví dụ: TCP so với UDP, IPv4 so với IPv6), chúng ta đã đo được background error rate điển hình của các ISP rơi vào khoảng từ 0,01% đến 1%.

> _**Giải thích:** Khi service của bạn đã ít lỗi hơn cả mạng Internet mà người dùng đang dùng để kết nối, thì việc đầu tư thêm để giảm lỗi nữa là vô nghĩa — vì người dùng sẽ vẫn gặp lỗi do chính ISP của họ chứ không phải do bạn. Giống như đánh bóng một tấm kính cho sạch bong khi căn phòng đằng sau nó lúc nào cũng đầy bụi mù: nỗ lực thêm chẳng ai thấy được._

#### Other service metrics (Các service metric khác)

Việc xem xét risk tolerance của các service trong mối tương quan với các metric khác ngoài availability thường mang lại nhiều kết quả hữu ích. Hiểu được metric nào quan trọng và metric nào không quan trọng cho chúng ta thêm các "bậc tự do" (degrees of freedom) khi cố gắng chấp nhận rủi ro một cách có suy xét.

Service latency của các hệ thống Ads của chúng ta là một ví dụ minh họa. Khi Google lần đầu ra mắt Web Search, một trong những tính năng nổi bật mang tính phân biệt của service là tốc độ. Khi chúng ta giới thiệu AdWords — hệ thống hiển thị quảng cáo bên cạnh kết quả tìm kiếm — một yêu cầu then chốt của hệ thống là quảng cáo không được làm chậm trải nghiệm tìm kiếm. Yêu cầu này đã định hướng các mục tiêu kỹ thuật trong mỗi thế hệ hệ thống AdWords và được coi như một bất biến (invariant).

AdSense — hệ thống quảng cáo của Google chuyên phục vụ các quảng cáo theo ngữ cảnh (contextual ad) để đáp ứng các request từ đoạn mã JavaScript mà các nhà xuất bản chèn vào website của họ — lại có một mục tiêu latency rất khác. Mục tiêu latency của AdSense là tránh làm chậm quá trình render (kết xuất) trang của bên thứ ba khi chèn các quảng cáo theo ngữ cảnh. Như vậy, latency target cụ thể phụ thuộc vào tốc độ render của trang của một nhà xuất bản nhất định. Điều này có nghĩa là quảng cáo AdSense nhìn chung có thể được phục vụ chậm hơn quảng cáo AdWords vài trăm millisecond.

Yêu cầu serving latency lỏng hơn này đã cho phép chúng ta thực hiện nhiều sự đánh đổi thông minh trong provisioning (cấp phát tài nguyên — tức là xác định số lượng và vị trí của các tài nguyên phục vụ mà chúng ta sử dụng), giúp tiết kiệm cho chúng ta một khoản chi phí đáng kể so với cách provisioning ngây thơ. Nói cách khác, với độ nhạy cảm tương đối thấp của service AdSense trước những thay đổi vừa phải về performance latency, chúng ta có thể hợp nhất (consolidate) việc phục vụ vào ít vị trí địa lý hơn, qua đó giảm được operational overhead (chi phí vận hành phát sinh).

### Identifying the Risk Tolerance of Infrastructure Services (Xác định risk tolerance của các infrastructure service)

Các yêu cầu để xây dựng và vận hành các thành phần hạ tầng (infrastructure component) khác với các yêu cầu dành cho sản phẩm hướng người dùng cuối theo một số khía cạnh. Một khác biệt cơ bản là, theo định nghĩa, các infrastructure component có nhiều client (bên sử dụng), thường với những nhu cầu khác nhau.

#### Target level of availability (Mức availability mục tiêu)

Hãy xét Bigtable [Cha06], một hệ thống lưu trữ phân tán (distributed storage system) quy mô cực lớn dành cho dữ liệu có cấu trúc. Một số consumer service phục vụ dữ liệu trực tiếp từ Bigtable ngay trong luồng (path) của một request người dùng. Những service như vậy cần latency thấp và reliability cao. Các đội khác lại dùng Bigtable như một kho lưu trữ (repository) cho dữ liệu mà họ dùng để thực hiện phân tích offline (offline analysis) (ví dụ: MapReduce) một cách định kỳ. Những đội này có xu hướng quan tâm đến throughput hơn là reliability. Risk tolerance đối với hai use case này là khá khác biệt.

Một cách tiếp cận để đáp ứng nhu cầu của cả hai use case là kỹ thuật hóa tất cả các infrastructure service sao cho chúng siêu đáng tin cậy (ultra-reliable). Xét đến thực tế rằng các infrastructure service này cũng có xu hướng gom lại (aggregate) một lượng tài nguyên khổng lồ, một cách tiếp cận như vậy thường quá tốn kém trên thực tế. Để hiểu các nhu cầu khác nhau của các loại người dùng khác nhau, bạn có thể nhìn vào trạng thái mong muốn của hàng đợi request (request queue) đối với mỗi loại người dùng Bigtable.

#### Types of failures (Các loại failure)

Người dùng cần latency thấp muốn rằng các request queue của Bigtable (hầu như luôn luôn) rỗng, để hệ thống có thể xử lý mỗi request còn tồn đọng ngay lập tức khi nó vừa đến. (Quả thực, việc xếp hàng (queuing) kém hiệu quả thường là một nguyên nhân gây ra tail latency cao.) Người dùng quan tâm đến offline analysis thì lại để ý hơn đến throughput của hệ thống, nên người dùng đó muốn request queue không bao giờ rỗng. Để tối ưu cho throughput, hệ thống Bigtable không bao giờ nên phải nằm chờ rảnh rỗi (idle) trong khi đợi request tiếp theo của nó.

Như bạn có thể thấy, thành công và thất bại là đối nghịch nhau đối với hai nhóm người dùng này. Thành công đối với người dùng cần latency thấp lại chính là thất bại đối với người dùng quan tâm đến offline analysis.

> _**Giải thích:** "Tail latency" là độ trễ của những request chậm nhất (ví dụ 1% chậm nhất, ký hiệu p99). Khi queue đầy, request phải xếp hàng chờ nên những request "đuôi" này bị trễ rất lâu — đó là lý do queue rỗng quan trọng với người cần latency thấp. Ngược lại, người chạy phân tích hàng loạt lại muốn queue luôn có việc để máy không bao giờ "ngồi chơi", nhằm vắt kiệt throughput. Cùng một hệ thống, nhưng hai bên muốn hai điều trái ngược nhau._

#### Cost (Chi phí)

Một cách để thỏa mãn những ràng buộc xung đột này theo hướng hiệu quả về chi phí là phân vùng (partition) hạ tầng và cung cấp nó ở nhiều mức service độc lập. Trong ví dụ Bigtable, chúng ta có thể xây dựng hai loại cluster: cluster latency thấp (low-latency cluster) và cluster throughput (throughput cluster). Các low-latency cluster được thiết kế để được vận hành và sử dụng bởi các service cần latency thấp và reliability cao. Để đảm bảo độ dài hàng đợi ngắn và thỏa mãn các yêu cầu cô lập client (client isolation) khắt khe hơn, hệ thống Bigtable có thể được provision với một lượng slack capacity (năng lực dự phòng dư thừa) đáng kể nhằm giảm tranh chấp (contention) và tăng độ dư thừa (redundancy). Ngược lại, các throughput cluster có thể được provision để chạy rất "nóng" (run very hot) và với độ redundancy thấp hơn, tối ưu hóa throughput thay vì latency. Trên thực tế, chúng ta có thể thỏa mãn những nhu cầu được nới lỏng này với chi phí thấp hơn nhiều, có lẽ chỉ bằng 10–50% chi phí của một low-latency cluster. Xét đến quy mô khổng lồ của Bigtable, khoản tiết kiệm chi phí này nhanh chóng trở nên đáng kể.

> _**Giải thích:** "Chạy nóng" (run hot) nghĩa là sử dụng tài nguyên ở mức gần tối đa, để rất ít công suất nhàn rỗi. Giống như một chiếc xe buýt chở gần đầy khách thì chạy rất hiệu quả về chi phí trên mỗi ghế, nhưng nếu có thêm khách thì phải chờ chuyến sau (latency cao). Còn "slack capacity" là cố tình để trống nhiều ghế để ai đến cũng lên xe ngay được (latency thấp), nhưng đắt hơn vì xe chạy không đầy._

Chiến lược then chốt liên quan đến hạ tầng là cung cấp các service với những mức service được phân định một cách tường minh (explicitly delineated levels of service), qua đó cho phép các client thực hiện những đánh đổi rủi ro và chi phí (risk and cost trade-off) đúng đắn khi xây dựng hệ thống của họ. Với các mức service được phân định tường minh, các nhà cung cấp hạ tầng có thể "ngoại hóa" (externalize) một cách hiệu quả phần chênh lệch về chi phí cần thiết để cung cấp service ở một mức nhất định cho các client. Việc phơi bày chi phí theo cách này thúc đẩy các client lựa chọn mức service có chi phí thấp nhất mà vẫn đáp ứng được nhu cầu của họ. Ví dụ, Google+ có thể quyết định đặt dữ liệu trọng yếu cho việc thực thi quyền riêng tư của người dùng vào một datastore có availability cao, nhất quán toàn cục (globally consistent) (ví dụ: một hệ thống kiểu SQL được replicate toàn cục như Spanner [Cor12]), trong khi đặt dữ liệu tùy chọn (dữ liệu không trọng yếu, nhưng giúp nâng cao trải nghiệm người dùng) vào một datastore rẻ hơn, kém tin cậy hơn, kém tươi mới hơn (less fresh) và nhất quán cuối cùng (eventually consistent) (ví dụ: một NoSQL store với cơ chế replicate theo kiểu nỗ lực tốt nhất (best-effort) như Bigtable).

Lưu ý rằng chúng ta có thể chạy nhiều lớp service (multiple classes of services) bằng cách dùng phần cứng và phần mềm giống hệt nhau. Chúng ta có thể cung cấp những đảm bảo về service (service guarantee) khác nhau rất nhiều bằng cách điều chỉnh một loạt các đặc tính của service, chẳng hạn như lượng tài nguyên, mức độ redundancy, các ràng buộc về provisioning địa lý, và — quan trọng nhất — cấu hình phần mềm hạ tầng (infrastructure software configuration).

#### Example: Frontend infrastructure (Ví dụ: Hạ tầng frontend)

Để minh chứng rằng các nguyên tắc đánh giá risk-tolerance này không chỉ áp dụng cho hạ tầng lưu trữ (storage infrastructure), hãy nhìn vào một lớp service lớn khác: hạ tầng frontend của Google. Hạ tầng frontend bao gồm các hệ thống reverse proxy và load balancing chạy ở gần rìa (edge) mạng lưới của chúng ta. Đây là những hệ thống mà, trong số các vai trò khác, đóng vai trò là một đầu cuối (endpoint) của các kết nối từ người dùng cuối (ví dụ: kết thúc/terminate kết nối TCP từ trình duyệt của người dùng). Xét đến vai trò trọng yếu của chúng, chúng ta kỹ thuật hóa các hệ thống này để cung cấp một mức reliability cực kỳ cao. Trong khi các consumer service thường có thể giới hạn được mức độ "lộ" của tình trạng kém tin cậy ở các backend, thì các hệ thống hạ tầng này lại không may mắn như vậy. Nếu một request không bao giờ đến được frontend server của application service, thì nó bị mất.

> _**Giải thích:** Một consumer service có thể "che" lỗi backend: nếu một dịch vụ phụ trợ chết, ứng dụng vẫn có thể hiển thị dữ liệu cache cũ hoặc một thông báo nhẹ nhàng. Nhưng frontend infrastructure là cánh cửa đầu tiên: nếu cửa này sập thì request của người dùng còn chưa kịp vào bên trong đã mất hẳn, không có gì để dự phòng. Vì thế nó buộc phải cực kỳ đáng tin cậy._

Chúng ta đã khám phá các cách để xác định risk tolerance của cả consumer service lẫn infrastructure service. Bây giờ, chúng ta sẽ thảo luận về việc sử dụng mức tolerance đó để quản lý tình trạng kém tin cậy (unreliability) thông qua error budget (ngân sách lỗi).



## Động lực cho Error Budgets (Motivation for Error Budgets)¹

_Viết bởi Mark Roth_
_Biên tập bởi Carmela Quinito_

Các chương khác trong cuốn sách này đã bàn về việc những căng thẳng có thể nảy sinh giữa các product development team (đội phát triển sản phẩm) và các SRE team như thế nào, do hai bên thường được đánh giá dựa trên những metric khác nhau. Hiệu quả của product development phần lớn được đánh giá dựa trên product velocity (tốc độ phát triển sản phẩm), điều này tạo ra động lực đẩy code mới ra ngoài càng nhanh càng tốt. Trong khi đó, hiệu quả của SRE lại (không có gì bất ngờ) được đánh giá dựa trên reliability của một service, kéo theo động lực kìm hãm lại trước một tốc độ thay đổi cao. Sự bất cân xứng thông tin (information asymmetry) giữa hai đội còn khuếch đại thêm căng thẳng cố hữu này. Các product developer có cái nhìn rõ hơn về thời gian và công sức bỏ ra để viết và phát hành code của họ, trong khi các SRE lại có cái nhìn rõ hơn về reliability của service (và về tình trạng production nói chung).

> _**Giải thích:** Đây là một dạng "xung đột lợi ích" được thiết kế sẵn. Hãy hình dung hai người cùng lái một chiếc xe: một người chỉ được thưởng khi đi nhanh (product developer), người kia chỉ được thưởng khi xe không bao giờ gặp tai nạn (SRE). Nếu không có một quy ước chung, họ sẽ liên tục cãi nhau về việc đạp ga hay đạp phanh. Information asymmetry nghĩa là mỗi người chỉ nhìn rõ phần việc của mình mà không thấy được "bức tranh" của người kia, nên càng dễ tranh cãi._

Những căng thẳng này thường phản ánh ra ngoài dưới dạng những quan điểm khác nhau về mức độ công sức nên được đổ vào các engineering practice (thực hành kỹ thuật). Danh sách sau đây trình bày một số căng thẳng điển hình:

**Software fault tolerance (khả năng chịu lỗi của phần mềm)**
Chúng ta làm cho phần mềm "cứng cáp" trước các sự kiện ngoài dự kiến đến mức nào? Quá ít, thì ta có một sản phẩm mong manh, không dùng được. Quá nhiều, thì ta có một sản phẩm chẳng ai muốn dùng (nhưng chạy rất ổn định).

**Testing (kiểm thử)**
Một lần nữa, không kiểm thử đủ thì bạn gặp những vụ outage (sự cố ngừng dịch vụ) bẽ mặt, những vụ rò rỉ dữ liệu riêng tư (privacy data leak), hoặc hàng loạt sự kiện khác lên mặt báo. Kiểm thử quá nhiều, thì bạn có thể mất thị trường.

**Push frequency (tần suất push)**
Mỗi lần push đều có rủi ro. Chúng ta nên đầu tư bao nhiêu công sức vào việc giảm rủi ro đó, so với việc làm những công việc khác?

**Canary duration and size (thời lượng và quy mô của canary)**
Một best practice (cách làm tốt nhất) là kiểm thử một release mới trên một tập con nhỏ của workload điển hình, một cách làm thường được gọi là canarying (thử nghiệm dò bằng "chim hoàng yến"). Chúng ta chờ bao lâu, và canary lớn cỡ nào?

> _**Giải thích:** Thuật ngữ "canary" bắt nguồn từ thời thợ mỏ mang theo chim hoàng yến xuống hầm — nếu có khí độc, con chim sẽ ngất trước, báo hiệu nguy hiểm cho người. Trong vận hành phần mềm, ta cho một phần nhỏ traffic/máy chủ chạy phiên bản mới trước (con "canary"); nếu nó gặp vấn đề, ta phát hiện sớm và chặn lại trước khi rollout ra toàn bộ hệ thống._

Thông thường, các đội đã tồn tại từ trước sẽ tự dàn xếp với nhau được một dạng cân bằng không chính thức nào đó về việc ranh giới rủi ro/công sức (risk/effort boundary) nằm ở đâu. Đáng tiếc là người ta hiếm khi chứng minh được rằng sự cân bằng này là tối ưu, thay vì chỉ là một hàm số phụ thuộc vào kỹ năng đàm phán của các kỹ sư có liên quan. Những quyết định như vậy cũng không nên bị chi phối bởi chính trị, sợ hãi, hay hy vọng. (Thật vậy, khẩu hiệu không chính thức của Google SRE là "Hope is not a strategy" — Hy vọng không phải là một chiến lược.) Thay vào đó, mục tiêu của chúng ta là định nghĩa một metric khách quan, được cả hai bên đồng thuận, có thể dùng để dẫn dắt các cuộc đàm phán theo một cách có thể tái lập (reproducible). Quyết định càng dựa trên dữ liệu thì càng tốt.

## Hình thành Error Budget của bạn (Forming Your Error Budget)

Để đặt những quyết định này trên nền tảng dữ liệu khách quan, hai đội cùng nhau định nghĩa một error budget (ngân sách lỗi) theo quý dựa trên service level objective, hay SLO (mục tiêu mức độ dịch vụ), của service đó (xem Chương 4). Error budget cung cấp một metric rõ ràng, khách quan để xác định mức độ service được phép kém tin cậy (unreliable) đến đâu trong một quý. Metric này loại bỏ yếu tố chính trị ra khỏi các cuộc đàm phán giữa SRE và product developer khi quyết định cho phép chấp nhận bao nhiêu rủi ro.

Cách làm của chúng ta khi đó như sau:

- Product Management (Quản lý sản phẩm) định nghĩa một SLO, đặt ra kỳ vọng về việc service nên có bao nhiêu uptime (thời gian hoạt động) mỗi quý.
- Uptime thực tế được đo bởi một bên thứ ba trung lập: hệ thống monitoring của chúng ta.
- Hiệu số giữa hai con số này chính là "budget" — phần "độ kém tin cậy" (unreliability) còn lại cho quý đó.
- Chừng nào uptime đo được vẫn còn trên mức SLO — nói cách khác, chừng nào vẫn còn error budget — thì các release mới vẫn có thể được push.

Ví dụ, hãy hình dung SLO của một service là phục vụ thành công 99,999% tất cả các query mỗi quý. Điều này có nghĩa error budget của service là một tỷ lệ thất bại (failure rate) 0,001% trong một quý nhất định. Nếu một vấn đề khiến chúng ta thất bại với 0,0002% số query dự kiến của quý, thì vấn đề đó tiêu tốn 20% error budget hằng quý của service.

> _**Giải thích:** Hãy coi error budget như một "hạn mức chi tiêu" cho sự cố. Nếu sếp cho phép bạn được "tiêu" tối đa 0,001% lượng query bị lỗi trong quý, thì mỗi sự cố làm hỏng query sẽ "rút tiền" từ tài khoản này. Một sự cố làm hỏng 0,0002% query đã ngốn mất 1/5 (20%) hạn mức của cả quý — còn lại 80% để "tiêu" cho phần đời còn lại của quý. Cách diễn đạt này biến một cuộc cãi vã chủ quan thành một con số đo đếm được._

## Lợi ích (Benefits)

Lợi ích chính của một error budget là nó cung cấp một động lực chung (common incentive) cho phép cả product development lẫn SRE tập trung vào việc tìm ra điểm cân bằng đúng đắn giữa đổi mới (innovation) và reliability.

Nhiều sản phẩm dùng vòng điều khiển (control loop) này để quản lý release velocity (tốc độ phát hành): chừng nào các SLO của hệ thống còn được đáp ứng, thì các release vẫn có thể tiếp tục. Nếu các vi phạm SLO (SLO violation) xảy ra đủ thường xuyên để tiêu hết error budget, thì các release sẽ tạm thời bị dừng lại trong khi thêm các nguồn lực được đầu tư vào việc kiểm thử và phát triển hệ thống nhằm làm cho hệ thống bền bỉ hơn, cải thiện hiệu năng của nó, v.v. Có những cách tiếp cận tinh tế và hiệu quả hơn so với kỹ thuật bật/tắt (on/off) đơn giản này²: chẳng hạn, làm chậm các release lại hoặc roll back (lùi lại phiên bản) chúng khi error budget cho việc vi phạm SLO sắp sửa được dùng cạn.

Ví dụ, nếu product development muốn cắt xén bớt việc testing hoặc tăng push velocity và SRE phản đối, thì error budget sẽ dẫn dắt quyết định. Khi budget còn dồi dào, các product developer có thể chấp nhận nhiều rủi ro hơn. Khi budget gần cạn, chính các product developer sẽ chủ động đòi hỏi nhiều testing hơn hoặc push velocity chậm hơn, bởi họ không muốn liều tiêu hết budget và làm đình trệ đợt ra mắt (launch) của chính mình. Trên thực tế, product development team trở nên tự giám sát (self-policing) chính mình. Họ biết rõ budget và có thể tự quản lý rủi ro của mình. (Tất nhiên, kết quả này phụ thuộc vào việc SRE team có thực quyền thực sự để dừng các đợt launch lại nếu SLO bị phá vỡ.)

Điều gì xảy ra nếu một sự cố mạng (network outage) hoặc một sự cố datacenter làm giảm SLO đo được? Những sự kiện như vậy cũng "ăn" vào error budget. Kết quả là số lượng push mới có thể bị giảm đi trong phần còn lại của quý. Cả đội đều ủng hộ sự cắt giảm này bởi mọi người đều cùng chia sẻ trách nhiệm về uptime.

Budget cũng giúp làm nổi bật một số cái giá phải trả cho các mục tiêu reliability quá cao, xét cả về mặt thiếu linh hoạt (inflexibility) lẫn đổi mới chậm chạp. Nếu cả đội đang gặp khó khăn trong việc launch các tính năng mới, họ có thể chọn cách nới lỏng SLO (qua đó làm tăng error budget) để gia tăng đổi mới.

## Những Insight Chính (Key Insights)

- Quản lý reliability của service phần lớn là quản lý rủi ro, và quản lý rủi ro có thể rất tốn kém.
- 100% gần như không bao giờ là mục tiêu reliability đúng đắn: nó không những bất khả thi để đạt được, mà thường còn là mức reliability cao hơn cả những gì người dùng của một service mong muốn hoặc nhận ra. Hãy khớp profile (đặc tính) của service với mức rủi ro mà doanh nghiệp sẵn lòng chấp nhận.
- Một error budget giúp đồng bộ các động lực và nhấn mạnh quyền sở hữu chung (joint ownership) giữa SRE và product development. Error budget giúp việc quyết định tốc độ phát hành trở nên dễ dàng hơn và hóa giải hiệu quả những cuộc tranh luận về các vụ outage với các bên liên quan (stakeholder), đồng thời cho phép nhiều đội đi đến cùng một kết luận về rủi ro production mà không sinh ra hiềm khích.

---

¹ Một phiên bản ban đầu của mục này đã xuất hiện dưới dạng một bài viết trên tạp chí *;login:* (tháng 8 năm 2015, tập 40, số 4).

² Được gọi là điều khiển "bang/bang" — xem https://en.wikipedia.org/wiki/Bang–bang_control.



