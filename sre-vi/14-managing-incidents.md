# Chương 14 · Managing Incidents (Quản lý sự cố)

> Bản dịch tiếng Việt sách **"Site Reliability Engineering"** (Google, O'Reilly 2016). Dịch **đầy đủ, không lược bỏ** (đã qua verify đối chiếu); giữ nguyên thuật ngữ kỹ thuật/SRE tiếng Anh (incident command, IMAG/ICS, command post, handoff, escalation), kèm giải thích _in nghiêng_ ở chỗ cần ngữ cảnh. Dùng cho mục đích học cá nhân.



_Tác giả: Andrew Stribblehill¹_
_Biên tập: Kavita Guliani_

Quản lý incident (sự cố) hiệu quả là chìa khóa để giới hạn sự gián đoạn do một incident gây ra và khôi phục hoạt động kinh doanh bình thường nhanh nhất có thể. Nếu bạn chưa từng diễn tập (gamed out) trước cách ứng phó với các incident tiềm tàng, thì quy trình quản lý incident bài bản có thể "bay ra ngoài cửa sổ" khi gặp tình huống thực tế.

Chương này sẽ phác họa chân dung một incident vượt khỏi tầm kiểm soát vì những cách quản lý incident tạm bợ (ad hoc), trình bày một phương pháp tiếp cận incident được quản lý tốt, rồi xem lại chính incident đó có thể đã diễn ra như thế nào nếu được xử lý bằng một hệ thống quản lý incident vận hành hiệu quả.

## Incident Không Được Quản Lý (Unmanaged Incidents)

Hãy đặt mình vào vị trí của Mary, kỹ sư on-call (trực ca, sẵn sàng xử lý sự cố) của công ty The Firm. Bây giờ là 2 giờ chiều thứ Sáu và máy nhắn tin (pager) của bạn vừa "phát nổ". Black-box monitoring (giám sát kiểu hộp đen — quan sát hệ thống từ bên ngoài như một người dùng thật) báo cho bạn biết rằng service của bạn đã ngừng phục vụ mọi traffic trong nguyên một datacenter (trung tâm dữ liệu). Thở dài một tiếng, bạn đặt ly cà phê xuống và bắt tay vào việc sửa chữa. Mới được vài phút, một cảnh báo khác cho bạn biết một datacenter thứ hai cũng đã ngừng phục vụ. Rồi cái thứ ba trong số năm datacenter của bạn sập. Làm cho tình hình trầm trọng thêm, lượng traffic lúc này nhiều hơn mức các datacenter còn lại có thể gánh nổi, nên chúng bắt đầu bị quá tải (overload). Chỉ trong chớp mắt, service đã quá tải và không thể phục vụ bất kỳ request nào.

Bạn nhìn chằm chằm vào logs trong khoảng thời gian tưởng như vô tận. Hàng nghìn dòng log gợi ý rằng có một lỗi nằm trong một trong các module vừa được cập nhật gần đây, nên bạn quyết định revert (lùi lại) các server về bản phát hành (release) trước đó. Khi thấy rằng việc rollback (cuộn ngược lại bản cũ) chẳng giúp ích gì, bạn gọi cho Josephine, người đã viết phần lớn code cho cái service đang "chảy máu" này. Nhắc bạn rằng đang là 3 giờ 30 sáng ở múi giờ của cô, Josephine ngái ngủ đồng ý đăng nhập và xem qua. Các đồng nghiệp của bạn là Sabrina và Robin bắt đầu mò mẫm từ chính terminal của họ. "Chỉ xem thôi mà," họ nói với bạn.

Giờ thì một ông sếp bự (one of the suits — ám chỉ giới quản lý cấp cao mặc vest) đã gọi điện cho sếp của bạn và đang giận dữ đòi biết tại sao ông ta không được thông báo về "sự sụp đổ toàn diện của cái service trọng yếu với hoạt động kinh doanh này". Một cách độc lập, các phó chủ tịch (vice presidents) cứ thúc giục bạn về thời điểm dự kiến khắc phục (ETA — estimated time of arrival, thời gian dự kiến hoàn thành), liên tục hỏi bạn: "Làm sao chuyện này lại có thể xảy ra được?" Bạn cũng muốn thông cảm, nhưng làm vậy sẽ đòi hỏi một nỗ lực tư duy mà bạn đang để dành cho công việc của mình. Các VP viện đến kinh nghiệm kỹ thuật trước đây của họ và đưa ra những bình luận không liên quan nhưng khó bác bỏ, kiểu như: "Tăng kích thước trang (page size) lên đi!"

Thời gian trôi qua; hai datacenter còn lại sập hoàn toàn. Bạn không hề hay biết rằng Josephine, đầu óc đã mụ mị vì thiếu ngủ, đã gọi cho Malcolm. Anh ta vừa nảy ra một ý: gì đó liên quan đến CPU affinity (sự gắn kết tiến trình với CPU — ấn định một tiến trình chạy cố định trên một lõi CPU nhất định). Anh ta tin chắc rằng mình có thể tối ưu các tiến trình server còn lại nếu chỉ cần deploy (triển khai) đúng một thay đổi đơn giản này lên môi trường production (môi trường vận hành thật), nên anh ta đã làm vậy. Chỉ trong vài giây, các server khởi động lại, nạp vào thay đổi đó. Và rồi chết hẳn.

## Giải Phẫu Một Incident Không Được Quản Lý (The Anatomy of an Unmanaged Incident)

Hãy lưu ý rằng mọi người trong kịch bản vừa rồi đều đang làm đúng công việc của mình, theo cách họ nhìn nhận. Vậy thì làm sao mọi thứ lại có thể sai bét đến thế? Một vài mối nguy phổ biến đã khiến incident này vượt khỏi tầm kiểm soát.

### Chăm Chăm Vào Riêng Vấn Đề Kỹ Thuật (Sharp Focus on the Technical Problem)

Chúng ta thường tuyển những người như Mary vì năng lực kỹ thuật của họ. Vì thế cũng không có gì lạ khi cô bận rộn thực hiện các thay đổi vận hành (operational changes) lên hệ thống, dũng cảm cố gắng giải quyết vấn đề. Cô không ở vào vị thế để nghĩ về bức tranh lớn hơn — làm sao để mitigate (giảm thiểu, làm dịu) vấn đề — bởi nhiệm vụ kỹ thuật trước mắt đã quá choáng ngợp.

### Giao Tiếp Kém (Poor Communication)

Cũng vì lý do đó, Mary quá bận đến mức không thể giao tiếp một cách rõ ràng. Không ai biết các đồng nghiệp của mình đang thực hiện những hành động gì. Các lãnh đạo doanh nghiệp thì giận dữ, khách hàng thì bực bội, và những kỹ sư khác lẽ ra có thể chung tay debug (gỡ lỗi) hoặc khắc phục vấn đề lại không được sử dụng một cách hiệu quả.

### Tự Tung Tự Tác (Freelancing)

Malcolm thực hiện các thay đổi lên hệ thống với ý định tốt nhất. Tuy nhiên, anh ta đã không phối hợp với các đồng nghiệp của mình — kể cả Mary, người về mặt lý thuyết đang phụ trách việc khắc phục sự cố (troubleshooting). Các thay đổi của anh ta đã khiến một tình huống vốn đã tệ trở nên tệ hơn rất nhiều.

## Các Thành Phần Của Quy Trình Quản Lý Incident (Elements of Incident Management Process)

Các kỹ năng và thực hành quản lý incident tồn tại để hướng nguồn năng lượng của những cá nhân nhiệt huyết đi đúng chỗ. Hệ thống quản lý incident của Google dựa trên Incident Command System (Hệ thống Chỉ huy Sự cố),² vốn nổi tiếng vì sự rõ ràng và khả năng mở rộng (scalability).

Một quy trình quản lý incident được thiết kế tốt có những đặc điểm sau.

### Phân Tách Trách Nhiệm Theo Kiểu Đệ Quy (Recursive Separation of Responsibilities)

Điều quan trọng là phải đảm bảo rằng mọi người tham gia vào incident đều biết vai trò của mình và không lấn sang phần việc của người khác. Hơi phản trực giác một chút, nhưng việc phân tách trách nhiệm rõ ràng lại cho phép các cá nhân có nhiều quyền tự chủ (autonomy) hơn so với mức họ có thể có nếu không làm vậy, bởi họ không cần phải đoán già đoán non về việc đồng nghiệp đang làm gì.

Nếu khối lượng công việc đặt lên một thành viên nào đó trở nên quá tải, người đó cần đề nghị planning lead (trưởng nhóm lập kế hoạch) bổ sung thêm nhân sự. Sau đó họ nên ủy thác (delegate) công việc cho người khác, một nhiệm vụ mà có thể đòi hỏi tạo ra các subincident (incident con). Hoặc, người phụ trách một vai trò (role leader) có thể ủy thác các thành phần hệ thống (system components) cho đồng nghiệp, để những người này báo cáo các thông tin ở mức tổng quan (high-level) ngược lên cho các lãnh đạo.

Một số vai trò riêng biệt nên được giao cho từng cá nhân cụ thể:

Incident Command (Chỉ huy Sự cố)
: Incident commander (người chỉ huy sự cố) nắm giữ bức tranh trạng thái ở mức tổng quan về incident. Họ tổ chức cơ cấu của đội đặc nhiệm ứng phó sự cố (incident response task force), phân công trách nhiệm theo nhu cầu và mức độ ưu tiên. Trên thực tế (de facto), người chỉ huy nắm giữ tất cả các vị trí mà họ chưa ủy thác đi. Nếu thấy phù hợp, họ có thể dẹp bỏ những rào cản (roadblocks) đang ngăn đội Ops làm việc hiệu quả nhất.

Operational Work (Công việc Vận hành)
: Ops lead (trưởng nhóm vận hành) phối hợp với incident commander để ứng phó với incident bằng cách áp dụng các công cụ vận hành vào nhiệm vụ trước mắt. Đội vận hành (operations team) nên là nhóm DUY NHẤT được phép sửa đổi hệ thống trong suốt một incident.

Communication (Giao tiếp)
: Người này là bộ mặt công khai của đội đặc nhiệm ứng phó sự cố. Nhiệm vụ của họ chắc chắn bao gồm việc phát đi các bản cập nhật định kỳ cho đội ứng phó sự cố và các bên liên quan (stakeholders) — thường là qua email — và có thể mở rộng sang những việc như giữ cho incident document (tài liệu sự cố) luôn chính xác và được cập nhật.

---

¹ Một phiên bản trước đó của chương này đã xuất hiện dưới dạng một bài viết trên tạp chí ;login: (tháng 4 năm 2015, tập 40, số 2).

² Xem http://www.fema.gov/national-incident-management-system để biết thêm chi tiết.


### Lập kế hoạch (Planning)

Vai trò lập kế hoạch (planning) hỗ trợ cho Ops bằng cách xử lý các vấn đề dài hạn hơn, chẳng hạn như tạo bug (filing bugs), đặt bữa tối, sắp xếp việc bàn giao (handoff), và theo dõi xem hệ thống đã đi chệch khỏi trạng thái bình thường (norm) tới mức nào để có thể đưa nó trở lại sau khi incident được giải quyết.

## Một sở chỉ huy được công nhận (A Recognized Command Post)

Các bên liên quan (interested parties) cần hiểu rõ họ có thể tương tác với incident commander ở đâu. Trong nhiều tình huống, việc tập trung các thành viên của lực lượng đặc nhiệm xử lý incident (incident task force) vào một "Phòng Chiến Tranh" (War Room) được chỉ định ở trung tâm là phù hợp. Một số đội khác có thể thích làm việc tại bàn của mình, luôn theo sát các cập nhật về incident qua email và IRC.

Google nhận thấy IRC là một lợi ích to lớn trong việc ứng phó incident (incident response). IRC rất đáng tin cậy (reliable) và có thể được dùng làm nhật ký (log) các trao đổi liên lạc về sự kiện này, và một bản ghi như vậy là vô giá trong việc giữ cho các thay đổi trạng thái chi tiết được ghi nhớ. Chúng tôi cũng đã viết các bot ghi lại lưu lượng liên lạc liên quan đến incident (rất hữu ích cho việc phân tích postmortem), và các bot khác ghi lại các sự kiện như alert vào channel. IRC cũng là một phương tiện thuận tiện để các đội phân tán về mặt địa lý (geographically distributed teams) có thể phối hợp với nhau.

## Tài liệu trạng thái incident trực tiếp (Live Incident State Document)

Trách nhiệm quan trọng nhất của incident commander là duy trì một tài liệu incident sống (living incident document). Tài liệu này có thể nằm trong một wiki, nhưng lý tưởng nhất là phải cho phép nhiều người chỉnh sửa đồng thời. Hầu hết các đội của chúng tôi dùng Google Docs, mặc dù SRE của Google Docs lại dùng Google Sites: suy cho cùng, việc phụ thuộc vào chính phần mềm mà bạn đang cố sửa như một phần của hệ thống quản lý incident (incident management system) của mình thì khó có thể kết thúc tốt đẹp.

Xem Phụ lục C để tham khảo một tài liệu incident mẫu. Tài liệu sống này có thể lộn xộn, nhưng phải có tính thực dụng (functional). Việc dùng một template (mẫu) giúp việc tạo ra tài liệu này dễ dàng hơn, và việc giữ những thông tin quan trọng nhất ở trên cùng giúp nó dễ sử dụng hơn. Hãy lưu giữ tài liệu này để phục vụ việc phân tích postmortem và, nếu cần, phân tích meta (meta analysis).

## Bàn giao rõ ràng, trực tiếp (Clear, Live Handoff)

Điều thiết yếu là vị trí incident commander phải được bàn giao (hand off) một cách rõ ràng vào cuối ngày làm việc. Nếu bạn đang bàn giao quyền chỉ huy cho một người ở một địa điểm khác, bạn có thể cập nhật cho incident commander mới một cách đơn giản và an toàn qua điện thoại hoặc cuộc gọi video. Khi incident commander mới đã nắm rõ đầy đủ tình hình, người chỉ huy sắp rời đi nên thể hiện rõ ràng trong việc bàn giao của mình, cụ thể là nói rõ: "Giờ anh/chị là incident commander, được chứ?", và không nên rời khỏi cuộc gọi cho đến khi nhận được sự xác nhận chắc chắn về việc bàn giao. Việc bàn giao này nên được thông báo cho những người khác đang làm việc trên incident để luôn rõ ai là người đang dẫn dắt các nỗ lực quản lý incident tại mọi thời điểm.

## Một incident được quản lý (A Managed Incident)

Bây giờ hãy cùng xem xét incident này có thể đã diễn ra như thế nào nếu nó được xử lý bằng các nguyên tắc của quản lý incident (incident management).

Bây giờ là 2 giờ chiều, và Mary đang uống ly cà phê thứ ba trong ngày. Tiếng máy nhắn tin (pager) chói tai làm cô giật mình, và cô vội nuốt vội ngụm cà phê. Vấn đề: một datacenter đã ngừng phục vụ traffic. Cô bắt đầu điều tra. Chẳng bao lâu sau một alert khác kích hoạt, và datacenter thứ hai trong số năm cái đã ngừng hoạt động. Vì đây là một vấn đề đang phát triển nhanh chóng, cô biết rằng mình sẽ được hưởng lợi từ cấu trúc của framework quản lý incident.

Mary tóm lấy Sabrina. "Bạn nhận quyền chỉ huy được không?" Gật đầu đồng ý, Sabrina nhanh chóng được Mary tóm tắt lại những gì đã xảy ra cho đến lúc đó. Cô ghi lại những chi tiết này trong một email mà cô gửi đến một mailing list đã được sắp xếp trước. Sabrina nhận ra rằng cô chưa thể xác định được phạm vi tác động (scope the impact) của incident, nên cô hỏi đánh giá của Mary. Mary trả lời: "Người dùng vẫn chưa bị ảnh hưởng; chỉ mong là chúng ta đừng mất thêm datacenter thứ ba." Sabrina ghi lại câu trả lời của Mary vào một tài liệu incident trực tiếp (live incident document).

Khi alert thứ ba kích hoạt, Sabrina nhìn thấy alert đó giữa những trao đổi gỡ lỗi (debugging chatter) trên IRC và nhanh chóng theo dõi luồng email (email thread) với một cập nhật. Luồng email này giúp các phó chủ tịch (VPs) luôn nắm được tình trạng ở mức tổng quan mà không sa lầy vào những chi tiết vụn vặt. Sabrina yêu cầu một đại diện truyền thông đối ngoại (external communications representative) bắt đầu soạn thảo thông điệp gửi người dùng. Sau đó cô theo dõi với Mary để xem liệu họ có nên liên hệ với developer đang trực on-call hay không (hiện tại là Josephine). Nhận được sự chấp thuận của Mary, Sabrina kéo Josephine vào cuộc.

Đến lúc Josephine đăng nhập, Robin đã tình nguyện giúp đỡ. Sabrina nhắc nhở cả Robin và Josephine rằng họ phải ưu tiên bất kỳ nhiệm vụ nào được Mary giao phó cho họ, và rằng họ phải giữ cho Mary được thông báo về bất kỳ hành động bổ sung nào mà họ thực hiện. Robin và Josephine nhanh chóng làm quen với tình hình hiện tại bằng cách đọc tài liệu incident.

Đến lúc này, Mary đã thử bản phát hành binary cũ (old binary release) và thấy nó không ổn: cô lẩm bẩm điều này với Robin, người sau đó cập nhật IRC để nói rằng nỗ lực sửa lỗi này đã không hiệu quả. Sabrina dán cập nhật này vào tài liệu quản lý incident trực tiếp.

Vào lúc 5 giờ chiều, Sabrina bắt đầu tìm nhân sự thay thế để tiếp nhận incident, vì cô và các đồng nghiệp sắp về nhà. Cô cập nhật tài liệu incident. Một cuộc họp qua điện thoại ngắn diễn ra lúc 5 giờ 45 để mọi người đều nắm được tình hình hiện tại. Vào lúc 6 giờ chiều, họ bàn giao trách nhiệm của mình cho các đồng nghiệp ở văn phòng chị em (sister office).

Sáng hôm sau Mary quay lại làm việc và phát hiện rằng các đồng nghiệp bên kia Đại Tây Dương đã đảm nhận trách nhiệm về bug, đã giảm thiểu (mitigate) vấn đề, đóng incident, và bắt đầu công việc làm postmortem. Vấn đề đã được giải quyết, cô pha một ít cà phê tươi và ngồi xuống để lên kế hoạch cải tiến mang tính cấu trúc (structural improvements) sao cho những vấn đề thuộc loại này không còn hành hạ đội nữa.

## Khi nào thì tuyên bố một incident (When to Declare an Incident)

Tốt hơn là tuyên bố một incident sớm rồi sau đó tìm ra một cách sửa đơn giản và đóng incident, còn hơn là phải khởi động framework quản lý incident sau khi một vấn đề đã chớm nở được hàng giờ đồng hồ. Hãy đặt ra các điều kiện rõ ràng để tuyên bố một incident. Đội của tôi tuân theo những hướng dẫn tổng quát sau đây — nếu bất kỳ điều nào sau đây là đúng, thì sự kiện đó là một incident:

- Bạn có cần lôi kéo một đội thứ hai vào việc sửa vấn đề không?
- Outage có hiển thị (visible) với khách hàng không?
- Vấn đề có còn chưa được giải quyết ngay cả sau một giờ phân tích tập trung không?

Năng lực quản lý incident teo tóp đi nhanh chóng khi nó không được sử dụng thường xuyên. Vậy làm thế nào để các kỹ sư giữ cho kỹ năng quản lý incident của mình luôn cập nhật — xử lý nhiều incident hơn ư? May mắn thay, framework quản lý incident có thể áp dụng cho các thay đổi vận hành khác cần trải rộng qua các múi giờ và/hoặc các đội. Nếu bạn dùng framework này thường xuyên như một phần thông lệ trong các quy trình quản lý thay đổi (change management procedures) của mình, thì bạn có thể dễ dàng tuân theo framework này khi một incident thực sự xảy ra. Nếu tổ chức của bạn thực hiện kiểm thử khôi phục sau thảm họa (disaster-recovery testing) (bạn nên làm điều đó, nó thú vị đấy: xem [Kri12]), thì việc quản lý incident nên là một phần của quy trình kiểm thử đó. Chúng tôi thường nhập vai (role-play) việc ứng phó với một sự cố on-call đã được giải quyết, có lẽ bởi các đồng nghiệp ở một địa điểm khác, để làm quen hơn nữa với việc quản lý incident.

## Tóm lại (In Summary)

Chúng tôi nhận thấy rằng bằng cách xây dựng một chiến lược quản lý incident trước, cấu trúc kế hoạch này để mở rộng quy mô (scale) một cách trơn tru, và thường xuyên đưa kế hoạch vào sử dụng, chúng tôi đã có thể giảm thời gian trung bình để khôi phục (mean time to recovery) của mình và cung cấp cho nhân viên một cách làm việc ít căng thẳng hơn khi xử lý các vấn đề phát sinh. Bất kỳ tổ chức nào quan tâm đến độ tin cậy (reliability) đều sẽ hưởng lợi từ việc theo đuổi một chiến lược tương tự.

> _**Giải thích:** "Mean time to recovery" (MTTR) là thời gian trung bình tính từ khi sự cố bắt đầu cho đến khi dịch vụ được khôi phục. Ví dụ đời thực: nếu một website thương mại điện tử trung bình mất 30 phút để hồi phục sau mỗi lần sập, thì MTTR = 30 phút; quản lý incident bài bản giúp con số này nhỏ lại._

> **Các thông lệ tốt nhất cho việc quản lý incident (Best Practices for Incident Management)**
>
> **Ưu tiên (Prioritize).** Cầm máu, khôi phục dịch vụ, và bảo toàn bằng chứng để phục vụ việc tìm root cause (rootcausing).
>
> **Chuẩn bị (Prepare).** Phát triển và viết tài liệu cho các quy trình quản lý incident của bạn từ trước, có tham vấn với những người tham gia incident (incident participants).
>
> **Tin tưởng (Trust).** Trao toàn quyền tự chủ (full autonomy) trong phạm vi vai trò được giao cho tất cả những người tham gia incident.
>
> **Tự xét nội tâm (Introspect).** Hãy chú ý đến trạng thái cảm xúc của bạn trong khi ứng phó với một incident. Nếu bạn bắt đầu cảm thấy hoảng loạn hoặc quá tải, hãy kêu gọi thêm sự hỗ trợ.
>
> **Cân nhắc các phương án thay thế (Consider alternatives).** Định kỳ cân nhắc các lựa chọn của bạn và đánh giá lại xem liệu việc tiếp tục những gì bạn đang làm có còn hợp lý hay không, hoặc liệu bạn có nên áp dụng một hướng đi khác trong việc ứng phó incident hay không.
>
> **Luyện tập (Practice).** Sử dụng quy trình này một cách thường xuyên để nó trở thành bản năng thứ hai.
>
> **Thay đổi vai trò xoay vòng (Change it around).** Lần trước bạn đã là incident commander à? Lần này hãy đảm nhận một vai trò khác. Hãy khuyến khích mỗi thành viên trong đội làm quen với từng vai trò.


