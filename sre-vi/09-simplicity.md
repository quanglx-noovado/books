# Chương 9 · Simplicity (Tính đơn giản)

> Bản dịch tiếng Việt sách **"Site Reliability Engineering"** (Google, O'Reilly 2016). Dịch **đầy đủ, không lược bỏ** (đã qua verify đối chiếu); giữ nguyên thuật ngữ kỹ thuật/SRE tiếng Anh (simplicity, API, modularity, technical debt, release), kèm giải thích _in nghiêng_ ở chỗ cần ngữ cảnh. Dùng cho mục đích học cá nhân.



Tác giả: Max Luebbe

Biên tập: Tim Harvey

> _Cái giá của reliability (độ tin cậy) chính là việc theo đuổi sự đơn giản tối đa._
> _—C.A.R. Hoare, bài giảng nhận giải Turing_

Các hệ thống phần mềm về bản chất là động và bất ổn.¹ Một hệ thống phần mềm chỉ có thể hoàn toàn ổn định nếu nó tồn tại trong chân không. Nếu chúng ta ngừng thay đổi codebase (cơ sở mã nguồn), chúng ta sẽ ngừng tạo ra bug (lỗi). Nếu phần cứng hoặc các thư viện nền tảng không bao giờ thay đổi, thì cả hai thành phần này cũng sẽ không tạo ra bug. Nếu chúng ta đóng băng lượng người dùng hiện tại, chúng ta sẽ không bao giờ phải scale (mở rộng quy mô) hệ thống. Trên thực tế, một bản tóm tắt hay về cách tiếp cận của SRE trong việc quản lý hệ thống là: "Rốt cuộc, công việc của chúng ta là giữ cho agility (sự linh hoạt) và stability (sự ổn định) của hệ thống ở thế cân bằng."²

> _**Giải thích:** "agility" ở đây là khả năng thay đổi/triển khai phần mềm nhanh (thêm tính năng, sửa lỗi, phát hành mới), còn "stability" là việc hệ thống chạy ổn định, ít sự cố. Hai mục tiêu này thường kéo ngược chiều nhau: càng thay đổi nhiều thì càng dễ phát sinh sự cố. Cốt lõi của SRE là tìm điểm cân bằng giữa hai thứ này thay vì hy sinh hẳn một bên._

## System Stability Versus Agility (Sự ổn định của hệ thống và sự linh hoạt)

Đôi khi việc hy sinh stability để đổi lấy agility là hợp lý. Tôi thường tiếp cận một lĩnh vực vấn đề chưa quen thuộc bằng cách thực hiện thứ mà tôi gọi là exploratory coding (viết mã thăm dò) — đặt ra một thời hạn sử dụng rõ ràng cho bất kỳ đoạn mã nào tôi viết, với hiểu biết rằng tôi sẽ cần phải thử và thất bại một lần thì mới thực sự hiểu được nhiệm vụ mình cần hoàn thành. Đoạn mã đi kèm một ngày hết hạn có thể thoải mái hơn nhiều về test coverage (độ phủ kiểm thử) và release management (quản lý phát hành), bởi vì nó sẽ không bao giờ được đưa lên production (môi trường vận hành thực tế) hay bị người dùng nhìn thấy.

Đối với đa số các hệ thống phần mềm production, chúng ta muốn một sự pha trộn cân bằng giữa stability và agility. SRE làm việc để tạo ra các quy trình, thực hành và công cụ giúp phần mềm trở nên reliable (đáng tin cậy) hơn. Đồng thời, SRE đảm bảo rằng công việc này có càng ít tác động đến agility của lập trình viên càng tốt. Trên thực tế, kinh nghiệm của SRE đã cho thấy rằng các quy trình reliable thực ra có xu hướng làm tăng agility của lập trình viên: các đợt rollout (triển khai phát hành) lên production nhanh chóng và reliable khiến những thay đổi trên production dễ quan sát hơn. Kết quả là, một khi một bug xuất hiện, sẽ mất ít thời gian hơn để tìm và sửa bug đó. Việc xây dựng reliability ngay trong quá trình phát triển cho phép lập trình viên tập trung sự chú ý vào điều mà chúng ta thực sự quan tâm — tính năng và hiệu năng của phần mềm và hệ thống của họ.

## The Virtue of Boring (Đức tính của sự nhàm chán)

Không giống như hầu hết mọi thứ khác trong cuộc sống, "nhàm chán" thực ra lại là một thuộc tính tích cực khi nói đến phần mềm! Chúng ta không muốn các chương trình của mình bộc phát và thú vị; chúng ta muốn chúng bám sát kịch bản và hoàn thành các mục tiêu nghiệp vụ một cách dự đoán được. Theo lời của Robert Muth, kỹ sư của Google: "Không giống như một truyện trinh thám, việc thiếu vắng sự kích thích, hồi hộp và những câu đố hóc búa thực ra lại là một đặc tính đáng mong muốn của mã nguồn." Những bất ngờ trên production là kẻ thù không đội trời chung của SRE.

Như Fred Brooks gợi ý trong bài luận "No Silver Bullet" (Không có viên đạn bạc) của ông [Bro95], việc cân nhắc sự khác biệt giữa essential complexity (độ phức tạp cốt yếu) và accidental complexity (độ phức tạp ngẫu nhiên) là rất quan trọng. Essential complexity là độ phức tạp vốn có trong một tình huống nhất định mà không thể loại bỏ khỏi định nghĩa của vấn đề, trong khi accidental complexity thì linh động hơn và có thể được giải quyết bằng nỗ lực kỹ thuật. Ví dụ, viết một web server (máy chủ web) đòi hỏi phải xử lý essential complexity của việc phục vụ các trang web một cách nhanh chóng. Tuy nhiên, nếu chúng ta viết một web server bằng Java, chúng ta có thể tạo ra accidental complexity khi cố gắng giảm thiểu tác động của garbage collection (thu gom rác) lên hiệu năng.

> _**Giải thích:** "garbage collection" là cơ chế tự động giải phóng bộ nhớ không còn dùng tới trong các ngôn ngữ như Java. Đây là ví dụ về accidental complexity: bản thân việc phục vụ trang web không yêu cầu bạn phải bận tâm về thu gom rác, nhưng vì chọn dùng Java nên bạn vô tình phải gánh thêm phần phức tạp này._

Với mục tiêu giảm thiểu accidental complexity, các nhóm SRE nên:

- Phản đối (push back) khi accidental complexity bị đưa vào các hệ thống mà họ chịu trách nhiệm
- Liên tục nỗ lực loại bỏ độ phức tạp trong các hệ thống mà họ tiếp nhận (onboard) và đảm nhận trách nhiệm vận hành

## I Won't Give Up My Code! (Tôi sẽ không từ bỏ mã của mình!)

Bởi vì các kỹ sư là con người và họ thường hình thành sự gắn bó về mặt cảm xúc với những sáng tạo của mình, nên những cuộc đối đầu xoay quanh việc thanh lọc quy mô lớn cây mã nguồn (source tree) không phải là hiếm. Một số người có thể phản đối: "Lỡ sau này chúng ta cần đến đoạn mã đó thì sao?", "Sao chúng ta không comment đoạn mã ra để sau này dễ dàng thêm lại?", hay "Sao chúng ta không cổng (gate) đoạn mã bằng một flag (cờ) thay vì xóa nó đi?". Tất cả những gợi ý này đều tệ hại. Các hệ thống source control (quản lý mã nguồn) giúp việc đảo ngược các thay đổi trở nên dễ dàng, trong khi hàng trăm dòng mã bị comment lại tạo ra sự xao nhãng và rối rắm (đặc biệt là khi các tệp mã nguồn tiếp tục tiến hóa), và đoạn mã không bao giờ được thực thi, bị chặn bởi một flag luôn ở trạng thái tắt, chính là một quả bom hẹn giờ ẩn dụ đang chờ phát nổ, như Knight Capital đã trải nghiệm một cách đau đớn chẳng hạn (xem "Order In the Matter of Knight Capital Americas LLC" [Sec13]).

Với nguy cơ nghe có vẻ cực đoan, khi bạn xét đến một web service (dịch vụ web) được kỳ vọng phải available (sẵn sàng) 24/7, thì ở một mức độ nào đó, mỗi dòng mã mới được viết ra đều là một khoản nợ phải gánh (liability). SRE đề cao những thực hành làm tăng khả năng rằng mọi dòng mã đều có một mục đích cốt yếu, chẳng hạn như soi xét mã kỹ lưỡng để chắc chắn rằng nó thực sự thúc đẩy các mục tiêu nghiệp vụ, thường xuyên loại bỏ dead code (mã chết), và tích hợp việc phát hiện sự phình to (bloat) vào mọi cấp độ của testing (kiểm thử).

## The "Negative Lines of Code" Metric (Chỉ số "Số dòng mã âm")

Thuật ngữ "software bloat" (phần mềm phình to) được đặt ra để mô tả xu hướng của phần mềm trở nên chậm hơn và lớn hơn theo thời gian, như là hệ quả của một dòng chảy liên tục các tính năng bổ sung. Mặc dù phần mềm phình to một cách trực giác có vẻ là điều không mong muốn, các khía cạnh tiêu cực của nó còn trở nên rõ ràng hơn nữa khi xét từ góc nhìn của SRE: mỗi dòng mã được thay đổi hoặc thêm vào một dự án đều tạo ra khả năng đưa vào các khiếm khuyết và bug mới. Một dự án nhỏ hơn thì dễ hiểu hơn, dễ test hơn, và thường có ít khiếm khuyết hơn. Ghi nhớ góc nhìn này, có lẽ chúng ta nên dè dặt mỗi khi cảm thấy thôi thúc muốn thêm các tính năng mới vào một dự án. Một số đoạn mã làm tôi mãn nguyện nhất mà tôi từng viết lại chính là việc xóa đi hàng nghìn dòng mã một lúc khi chúng không còn hữu ích nữa.

## Minimal APIs (API tối thiểu)

Nhà thơ người Pháp Antoine de Saint Exupery đã viết: "sự hoàn hảo cuối cùng đạt được không phải khi không còn gì để thêm vào nữa, mà là khi không còn gì để bớt đi" [Sai39]. Nguyên lý này cũng có thể áp dụng cho việc thiết kế và xây dựng phần mềm. API là một biểu hiện đặc biệt rõ ràng cho việc tại sao nên tuân theo quy tắc này.

Viết các API rõ ràng, tối thiểu là một khía cạnh cốt yếu trong việc quản lý sự đơn giản của một hệ thống phần mềm. Càng ít phương thức (method) và đối số (argument) mà chúng ta cung cấp cho những bên tiêu thụ (consumer) API, thì API đó sẽ càng dễ hiểu, và chúng ta càng có thể dồn nhiều nỗ lực hơn để làm cho các phương thức đó tốt nhất có thể. Một lần nữa, một chủ đề lặp đi lặp lại lại xuất hiện: quyết định có ý thức về việc không ôm đồm một số vấn đề nhất định cho phép chúng ta tập trung vào vấn đề cốt lõi của mình và làm cho những giải pháp mà chúng ta chủ đích đặt ra để xây dựng trở nên tốt hơn đáng kể. Trong phần mềm, ít chính là nhiều (less is more)! Một API nhỏ, đơn giản thường cũng là dấu hiệu đặc trưng của một vấn đề đã được thấu hiểu rõ.

## Modularity (Tính mô-đun hóa)

Mở rộng ra từ các API và các binary (tệp nhị phân, chương trình đã biên dịch) đơn lẻ, nhiều quy tắc kinh nghiệm áp dụng cho lập trình hướng đối tượng (object-oriented programming) cũng áp dụng cho việc thiết kế các hệ thống phân tán (distributed systems). Khả năng thực hiện các thay đổi đối với từng phần của hệ thống một cách độc lập là cốt yếu để tạo ra một hệ thống có thể hỗ trợ được (supportable). Cụ thể, loose coupling (sự gắn kết lỏng lẻo) giữa các binary, hoặc giữa các binary và cấu hình (configuration), là một mô thức về sự đơn giản (simplicity pattern) đồng thời thúc đẩy cả agility của lập trình viên lẫn stability của hệ thống. Nếu một bug được phát hiện trong một chương trình vốn là một thành phần của một hệ thống lớn hơn, thì bug đó có thể được sửa và đẩy (push) lên production một cách độc lập với phần còn lại của hệ thống.

> _**Giải thích:** "loose coupling" nghĩa là các thành phần ít phụ thuộc cứng vào chi tiết bên trong của nhau, chỉ giao tiếp qua giao diện đã định. Nhờ vậy, sửa hoặc thay một thành phần không buộc phải sửa hay triển khai lại toàn bộ hệ thống._

Mặc dù tính mô-đun hóa mà các API mang lại có vẻ hiển nhiên, nhưng không dễ thấy ngay rằng khái niệm mô-đun hóa cũng mở rộng đến cách thức mà các thay đổi đối với API được đưa vào. Chỉ một thay đổi duy nhất đối với một API cũng có thể buộc các lập trình viên phải build (biên dịch) lại toàn bộ hệ thống của họ và đối mặt với nguy cơ đưa vào các bug mới. Việc đánh phiên bản (versioning) cho API cho phép các lập trình viên tiếp tục sử dụng phiên bản mà hệ thống của họ đang phụ thuộc vào, trong khi họ nâng cấp lên một phiên bản mới hơn theo một cách an toàn và có cân nhắc. Nhịp độ phát hành (release cadence) có thể thay đổi khác nhau trong toàn bộ hệ thống, thay vì đòi hỏi phải đẩy toàn bộ hệ thống lên production mỗi khi một tính năng được thêm vào hoặc cải tiến.

Khi một hệ thống trở nên phức tạp hơn, việc tách bạch trách nhiệm giữa các API và giữa các binary trở nên ngày càng quan trọng. Đây là một sự tương đồng trực tiếp với việc thiết kế lớp (class) trong lập trình hướng đối tượng: cũng như người ta hiểu rằng việc viết một lớp "grab bag" (túi đựng hổ lốn) chứa các hàm không liên quan đến nhau là một thực hành tồi, thì việc tạo ra và đưa lên production một binary kiểu "util" (tiện ích) hay "misc" (linh tinh) cũng là một thực hành tồi. Một hệ thống phân tán được thiết kế tốt bao gồm các bên cộng tác (collaborator), mỗi bên có một mục đích rõ ràng và được khoanh vùng phạm vi gọn gàng.

Khái niệm mô-đun hóa cũng áp dụng cho các định dạng dữ liệu (data format). Một trong những thế mạnh trung tâm và mục tiêu thiết kế của protocol buffers³ của Google là tạo ra một wire format (định dạng truyền trên đường truyền) có khả năng tương thích ngược (backward compatible) và tương thích tiến (forward compatible).

> _**Giải thích:** "backward compatible" nghĩa là mã mới vẫn đọc được dữ liệu do mã cũ tạo ra; "forward compatible" nghĩa là mã cũ vẫn đọc được dữ liệu do mã mới tạo ra (bỏ qua những trường chưa biết). Điều này cho phép nâng cấp dần từng phần của hệ thống mà không phải triển khai đồng loạt._

## Release Simplicity (Sự đơn giản trong phát hành)

Các đợt phát hành đơn giản nhìn chung tốt hơn các đợt phát hành phức tạp. Việc đo lường và thấu hiểu tác động của một thay đổi đơn lẻ dễ dàng hơn nhiều so với một lô (batch) các thay đổi được phát hành đồng thời. Nếu chúng ta phát hành 100 thay đổi không liên quan đến nhau lên một hệ thống cùng một lúc và hiệu năng trở nên tệ hơn, thì việc hiểu được những thay đổi nào đã tác động đến hiệu năng, và chúng đã tác động như thế nào, sẽ tốn nhiều công sức đáng kể hoặc cần thêm công cụ đo đạc (instrumentation). Nếu đợt phát hành được thực hiện theo các lô nhỏ hơn, chúng ta có thể di chuyển nhanh hơn với sự tự tin cao hơn, bởi vì mỗi thay đổi mã có thể được thấu hiểu một cách độc lập trong hệ thống lớn hơn. Cách tiếp cận phát hành này có thể được so sánh với gradient descent (hạ gradient) trong machine learning (học máy), trong đó chúng ta tìm ra một lời giải tối ưu bằng cách thực hiện từng bước nhỏ một, và cân nhắc xem mỗi thay đổi có đem lại sự cải thiện hay sự suy giảm.

## A Simple Conclusion (Một kết luận đơn giản)

Chương này đã lặp đi lặp lại một chủ đề: sự đơn giản của phần mềm là điều kiện tiên quyết cho reliability. Chúng ta không phải đang lười biếng khi cân nhắc xem làm thế nào để có thể đơn giản hóa từng bước của một nhiệm vụ nhất định. Thay vào đó, chúng ta đang làm rõ điều mà chúng ta thực sự muốn hoàn thành là gì và làm thế nào để có thể thực hiện nó một cách dễ dàng nhất. Mỗi lần chúng ta nói "không" với một tính năng, chúng ta không phải đang kìm hãm sự đổi mới; chúng ta đang giữ cho môi trường gọn gàng, không bị các thứ gây xao nhãng làm rối loạn, để sự tập trung vẫn dồn thẳng vào sự đổi mới, và công việc kỹ thuật thực thụ có thể tiến triển.

---

¹ Điều này thường đúng với các hệ thống phức tạp nói chung; xem [Per99] và [Coo00].

² Được đặt ra bởi người quản lý cũ của tôi, Johan Anderson, vào khoảng thời gian tôi trở thành một SRE.

³ Protocol buffers, còn được gọi là "protobufs", là một cơ chế có khả năng mở rộng, trung lập về ngôn ngữ và trung lập về nền tảng dùng để tuần tự hóa (serialize) dữ liệu có cấu trúc. Để biết thêm chi tiết, xem https://developers.google.com/protocol-buffers/docs/overview#a-bit-of-history.



