# Chương 5 · Eliminating Toil (Loại bỏ Toil)

> Bản dịch tiếng Việt sách **"Site Reliability Engineering"** (Google, O'Reilly 2016). Dịch **đầy đủ, không lược bỏ** (đã qua bước verify đối chiếu); giữ nguyên thuật ngữ kỹ thuật/SRE tiếng Anh (toil, automation, on-call, overhead…), kèm giải thích _in nghiêng_ ở chỗ cần ngữ cảnh. Dùng cho mục đích học cá nhân.



_Người viết: Vivek Rau_
_Biên tập: Betsy Beyer_

> _Nếu một người vận hành (human operator) phải đụng tay vào hệ thống của bạn trong điều kiện vận hành bình thường, thì hệ thống của bạn đang có một con bug._
>
> _Định nghĩa của "bình thường" sẽ thay đổi khi hệ thống của bạn lớn lên._
>
> _—Carla Geisser, Google SRE_

Trong SRE, chúng tôi muốn dành thời gian cho công việc kỹ thuật mang tính dài hạn (long-term engineering project work) thay vì công việc vận hành (operational work). Vì thuật ngữ *operational work* có thể bị hiểu sai, chúng tôi dùng một từ cụ thể: toil.

## Định nghĩa Toil (Toil Defined)

Toil không chỉ đơn thuần là "công việc mà tôi không thích làm". Nó cũng không đơn giản tương đương với những việc vặt hành chính (administrative chores) hay công việc lấm lem cực nhọc (grungy work). Sở thích về loại công việc nào là thỏa mãn và thú vị thì khác nhau ở mỗi người, và một số người thậm chí còn thích công việc thủ công, lặp đi lặp lại. Cũng có những việc vặt hành chính bắt buộc phải làm, nhưng không nên xếp vào loại toil: đó là overhead (chi phí phụ trợ, công việc gián tiếp). Overhead thường là công việc không gắn trực tiếp với việc vận hành một production service (dịch vụ chạy thật trên môi trường production), và bao gồm các nhiệm vụ như họp nhóm, đặt và chấm điểm mục tiêu,¹ snippets,² và giấy tờ hành chính nhân sự (HR). Công việc lấm lem cực nhọc đôi khi có thể mang giá trị dài hạn, và trong trường hợp đó, nó cũng không phải là toil. Việc dọn dẹp lại toàn bộ cấu hình alerting (cảnh báo) cho dịch vụ của bạn và loại bỏ những thứ rối rắm dư thừa có thể là công việc lấm lem, nhưng nó không phải là toil.

> _**Giải thích:** Hãy hình dung toil giống như việc rửa từng cái chén bằng tay sau mỗi bữa ăn — phải làm đi làm lại mỗi ngày, càng đông người ăn thì càng nhiều chén phải rửa, và sau khi rửa xong thì căn bếp cũng chẳng "tốt hơn" về lâu dài. Ngược lại, đi mua một cái máy rửa chén (dù phải bỏ công lắp đặt một lần) là công việc kỹ thuật tạo giá trị lâu dài. Còn họp gia đình hay làm giấy tờ thì là overhead — bắt buộc phải có nhưng không phải toil._

Vậy toil là gì? Toil là loại công việc gắn với việc vận hành một production service, có xu hướng mang tính thủ công (manual), lặp đi lặp lại (repetitive), có thể tự động hóa được (automatable), mang tính chiến thuật/đối phó (tactical), không tạo ra giá trị bền vững (devoid of enduring value), và mở rộng tuyến tính khi dịch vụ lớn lên. Không phải mọi nhiệm vụ bị coi là toil đều có đủ tất cả các thuộc tính này, nhưng công việc càng khớp với một hoặc nhiều mô tả dưới đây, thì càng có khả năng nó là toil:

Thủ công (Manual)

Điều này bao gồm những công việc như chạy thủ công một script tự động hóa một tác vụ nào đó. Chạy một script có thể nhanh hơn việc thực hiện thủ công từng bước trong script đó, nhưng khoảng thời gian một người trực tiếp ngồi chạy script đó (chứ không phải thời gian trôi qua) vẫn là thời gian toil.

> _**Giải thích:** "Hands-on time" (thời gian trực tiếp tay chân) khác với "elapsed time" (thời gian trôi qua). Ví dụ: bạn bấm chạy một script rồi nó chạy mất 30 phút, nhưng bạn phải ngồi canh chừng và bấm tiếp ở mỗi bước — thì 30 phút canh chừng đó mới là toil; còn nếu script chạy hoàn toàn tự động và bạn rảnh tay đi làm việc khác thì phần đó không tính là toil._

Lặp đi lặp lại (Repetitive)

Nếu bạn đang thực hiện một tác vụ lần đầu tiên, hoặc thậm chí lần thứ hai, thì công việc này không phải là toil. Toil là công việc bạn làm hết lần này đến lần khác. Nếu bạn đang giải quyết một vấn đề mới mẻ hoặc sáng tạo ra một giải pháp mới, thì công việc này không phải là toil.

Có thể tự động hóa (Automatable)

Nếu một cỗ máy có thể hoàn thành tác vụ tốt ngang một con người, hoặc nhu cầu thực hiện tác vụ đó có thể được thiết kế để loại bỏ hẳn đi, thì tác vụ đó là toil. Nếu phán đoán của con người (human judgment) là thiết yếu cho tác vụ, thì nhiều khả năng nó không phải là toil.³

Mang tính chiến thuật/đối phó (Tactical)

Toil mang tính bị động theo sự gián đoạn (interrupt-driven) và phản ứng (reactive), thay vì mang tính dẫn dắt bởi chiến lược (strategy-driven) và chủ động (proactive). Việc xử lý các pager alert (cảnh báo gọi máy nhắn tin) là toil. Chúng ta có thể sẽ không bao giờ loại bỏ hoàn toàn được loại công việc này, nhưng chúng ta phải liên tục nỗ lực giảm thiểu nó.

Không có giá trị bền vững (No enduring value)

Nếu dịch vụ của bạn vẫn ở nguyên trạng thái cũ sau khi bạn hoàn thành một tác vụ, thì tác vụ đó có lẽ là toil. Nếu tác vụ tạo ra một cải tiến lâu dài cho dịch vụ của bạn, thì có lẽ nó không phải là toil, ngay cả khi có dính dáng đến một lượng công việc cực nhọc nào đó — chẳng hạn như đào sâu vào legacy code (mã nguồn cũ kế thừa) và các cấu hình rồi chỉnh lại chúng cho ngay ngắn.

O(n) theo mức tăng trưởng của dịch vụ (O(n) with service growth)

Nếu khối lượng công việc của một tác vụ tăng tuyến tính theo quy mô dịch vụ, theo lượng traffic (lưu lượng), hoặc theo số lượng user (người dùng), thì tác vụ đó có lẽ là toil. Một dịch vụ được quản lý và thiết kế lý tưởng có thể tăng trưởng ít nhất một bậc độ lớn (one order of magnitude, tức gấp 10 lần) mà không cần thêm công việc nào, ngoại trừ một vài nỗ lực một-lần để bổ sung tài nguyên.

> _**Giải thích:** "O(n)" là ký hiệu trong khoa học máy tính chỉ độ phức tạp tăng tuyến tính: gấp đôi đầu vào thì gấp đôi công sức. Áp vào toil: nếu mỗi khi hệ thống tăng gấp đôi số máy chủ mà bạn cũng phải bỏ ra gấp đôi công sức cấu hình tay, thì đó là dấu hiệu rõ ràng của toil. Mục tiêu lý tưởng là O(1): hệ thống lớn gấp 10 lần nhưng công sức vận hành gần như không đổi._

## Tại sao ít Toil hơn thì tốt hơn (Why Less Toil Is Better)

Tổ chức SRE của chúng tôi có một mục tiêu được công bố công khai là giữ cho công việc vận hành (tức là toil) ở mức dưới 50% thời gian của mỗi SRE. Ít nhất 50% thời gian của mỗi SRE nên được dành cho công việc kỹ thuật (engineering project work) mà có thể hoặc là giảm bớt toil trong tương lai, hoặc là bổ sung tính năng cho dịch vụ. Việc phát triển tính năng thường tập trung vào cải thiện reliability (độ tin cậy), performance (hiệu năng), hoặc utilization (mức độ tận dụng tài nguyên), và điều này thường giảm bớt toil như một hệ quả bậc hai (second-order effect).

Chúng tôi chia sẻ mục tiêu 50% này vì toil có xu hướng phình to ra nếu không được kiểm soát, và có thể nhanh chóng lấp đầy 100% thời gian của tất cả mọi người. Công việc giảm thiểu toil và mở rộng quy mô (scaling up) các dịch vụ chính là phần "Engineering" (Kỹ thuật) trong Site Reliability Engineering. Công việc kỹ thuật là thứ cho phép tổ chức SRE mở rộng quy mô dưới-tuyến-tính (sublinearly) theo quy mô dịch vụ, và quản lý các dịch vụ hiệu quả hơn so với một đội thuần Dev hoặc một đội thuần Ops.

> _**Giải thích:** "Mở rộng dưới-tuyến-tính" (sublinear scaling) nghĩa là khi dịch vụ phình to gấp 10 lần, đội SRE không cần phình to gấp 10 lần theo. Đây chính là điểm phân biệt SRE với mô hình Ops truyền thống: thay vì cứ thêm dịch vụ là thêm người trực vận hành, SRE đầu tư vào tự động hóa để một đội nhỏ vẫn gánh được hệ thống lớn._

Hơn nữa, khi chúng tôi tuyển SRE mới, chúng tôi hứa với họ rằng SRE không phải là một tổ chức Ops điển hình, và trích dẫn quy tắc 50% vừa đề cập. Chúng tôi cần giữ lời hứa đó bằng cách không để cho tổ chức SRE hay bất kỳ đội nhỏ (subteam) nào bên trong nó thoái hóa thành một đội Ops.

## Tính toán Toil (Calculating Toil)

Nếu chúng ta muốn giới hạn thời gian một SRE dành cho toil ở mức 50%, thì thời gian đó được tiêu vào những việc gì?

Có một mức sàn cho lượng toil mà bất kỳ SRE nào cũng phải xử lý nếu họ tham gia on-call (trực hệ thống). Một SRE điển hình có một tuần on-call chính (primary on-call) và một tuần on-call dự phòng (secondary on-call) trong mỗi chu kỳ (để bàn luận về ca on-call chính so với on-call dự phòng, xem Chương 11). Theo đó, trong một vòng luân phiên (rotation) gồm 6 người, ít nhất 2 trong mỗi 6 tuần được dành cho các ca on-call và xử lý gián đoạn, nghĩa là cận dưới của lượng toil tiềm năng là 2/6 = 33% thời gian của một SRE. Trong một vòng luân phiên gồm 8 người, cận dưới là 2/8 = 25%.

Nhất quán với dữ liệu này, các SRE báo cáo rằng nguồn toil hàng đầu của họ là các gián đoạn (interrupts) (tức là những tin nhắn và email liên quan đến dịch vụ nhưng không khẩn cấp). Nguồn lớn tiếp theo là việc phản ứng on-call (khẩn cấp), tiếp theo nữa là các release và push (phát hành và đẩy bản cập nhật). Mặc dù các quy trình release và push của chúng tôi thường được xử lý với một mức độ tự động hóa khá tốt, vẫn còn rất nhiều dư địa để cải thiện trong lĩnh vực này.

Các khảo sát hàng quý đối với các SRE của Google cho thấy thời gian trung bình dành cho toil là khoảng 33%, nên chúng tôi làm tốt hơn nhiều so với mục tiêu tổng thể 50% của mình. Tuy nhiên, con số trung bình không phản ánh được các trường hợp ngoại lệ (outliers): một số SRE khai báo 0% toil (các dự án phát triển thuần túy, không có công việc on-call) và một số khác khai báo 80% toil. Khi từng SRE riêng lẻ báo cáo lượng toil quá mức, điều đó thường cho thấy nhu cầu cần có người quản lý phân bổ lại tải toil đồng đều hơn trong toàn đội, và khuyến khích những SRE đó tìm được những dự án kỹ thuật mang lại sự thỏa mãn.

---

¹ Chúng tôi dùng hệ thống Objectives and Key Results (Mục tiêu và Các kết quả then chốt), được Andy Grove tiên phong áp dụng tại Intel; xem [Kla12].

² Các Googler ghi lại những bản tóm tắt ngắn dạng tự do, hay "snippets", về những gì chúng tôi đã làm mỗi tuần.

³ Chúng ta phải cẩn trọng khi nói rằng một tác vụ "không phải là toil vì nó cần phán đoán của con người". Chúng ta cần suy nghĩ kỹ về việc liệu bản chất của tác vụ có thực sự đòi hỏi phán đoán của con người một cách nội tại và không thể được giải quyết bằng thiết kế tốt hơn hay không. Ví dụ, người ta có thể xây dựng (và một số người đã xây dựng) một dịch vụ mà nó cảnh báo các SRE của mình vài lần mỗi ngày, trong đó mỗi cảnh báo đòi hỏi một phản ứng phức tạp dính dáng đến rất nhiều phán đoán của con người. Một dịch vụ như vậy được thiết kế kém, với sự phức tạp không cần thiết. Hệ thống cần được đơn giản hóa và xây dựng lại để hoặc là loại bỏ các điều kiện gây lỗi nền tảng, hoặc là xử lý các điều kiện này một cách tự động. Cho đến khi việc thiết kế lại và lập trình lại được hoàn tất, và dịch vụ đã cải tiến được tung ra (rolled out), thì công việc áp dụng phán đoán của con người để phản ứng với từng cảnh báo chắc chắn là toil.



## Tại sao càng ít toil càng tốt (Why Less Toil Is Better)

### Thế nào được tính là engineering? (What Qualifies as Engineering?)

Công việc engineering mang tính mới mẻ và về bản chất đòi hỏi sự phán đoán của con người. Nó tạo ra một cải thiện bền vững (permanent improvement) cho service của bạn, và được dẫn dắt bởi một chiến lược. Nó thường mang tính sáng tạo và đổi mới, áp dụng cách tiếp cận hướng thiết kế (design-driven) để giải quyết một vấn đề — càng tổng quát hóa được thì càng tốt. Công việc engineering giúp team của bạn hoặc tổ chức SRE vận hành được một service lớn hơn, hoặc nhiều service hơn, với cùng một mức nhân sự.

Các hoạt động SRE điển hình rơi vào khoảng các nhóm sau:

Software engineering (kỹ thuật phần mềm)
Bao gồm việc viết hoặc chỉnh sửa code, cùng với mọi công việc thiết kế và viết tài liệu liên quan. Ví dụ gồm viết các script tự động hóa, tạo các tool hoặc framework, thêm các tính năng cho service nhằm tăng khả năng mở rộng (scalability) và reliability, hoặc chỉnh sửa code hạ tầng để nó vững vàng (robust) hơn.

Systems engineering (kỹ thuật hệ thống)
Bao gồm việc cấu hình các production system, chỉnh sửa cấu hình, hoặc viết tài liệu cho các hệ thống theo cách tạo ra cải thiện lâu dài từ một nỗ lực thực hiện một lần. Ví dụ gồm thiết lập và cập nhật monitoring, cấu hình load balancing, cấu hình server, tinh chỉnh các tham số OS, và thiết lập load balancer. Systems engineering cũng bao gồm việc tư vấn về kiến trúc, thiết kế, và đưa vào production (productionization) cho các team phát triển.

Toil
Công việc gắn trực tiếp với việc vận hành một service mà mang tính lặp đi lặp lại, làm thủ công, v.v.

Overhead (công việc phụ trợ)
Công việc hành chính không gắn trực tiếp với việc vận hành một service. Ví dụ gồm tuyển dụng, giấy tờ nhân sự (HR paperwork), họp team/họp công ty, dọn dẹp hàng đợi bug (bug queue hygiene), viết snippets (báo cáo tóm tắt công việc), peer review và tự đánh giá (self-assessment), và các khóa đào tạo.

Mỗi SRE cần dành ít nhất 50% thời gian cho công việc engineering, khi tính trung bình qua vài quý hoặc một năm. Toil có xu hướng dồn dập theo đợt (spiky), nên với một số team SRE, việc duy trì đều đặn 50% thời gian cho engineering có thể không thực tế, và họ có thể tụt xuống dưới mục tiêu đó trong một số quý. Nhưng nếu tỷ lệ thời gian dành cho các project tính trung bình thấp hơn đáng kể so với mức 50% trong dài hạn, team bị ảnh hưởng cần lùi lại một bước và tìm hiểu xem có gì đang trục trặc.

> _**Giải thích:** Quy tắc "50% thời gian cho engineering" giống như một ngưỡng cảnh báo sức khỏe cho team. Hãy hình dung một đội cứu hỏa: nếu lúc nào họ cũng bận đi dập đám cháy lặt vặt mà không bao giờ có thời gian lắp thêm hệ thống báo cháy hay sửa lỗi đường điện, thì số đám cháy sẽ chỉ tăng lên mãi. "Tính spiky" nghĩa là toil thường đến từng đợt — ví dụ một tuần có sự cố lớn thì toil tăng vọt, tuần khác lại yên ắng — nên không cần đạt đúng 50% mỗi quý, chỉ cần trung bình dài hạn đừng tụt quá sâu._

## Toil có phải lúc nào cũng xấu? (Is Toil Always Bad?)

Toil không phải lúc nào cũng khiến mọi người khó chịu, đặc biệt khi ở lượng nhỏ. Các tác vụ có thể dự đoán được và lặp đi lặp lại đôi khi khá dễ chịu. Chúng tạo ra cảm giác hoàn thành công việc và những chiến thắng nhanh (quick wins). Chúng có thể là những hoạt động ít rủi ro, ít căng thẳng. Một số người bị cuốn vào các tác vụ liên quan đến toil và thậm chí có thể thích loại công việc đó.

Toil không phải lúc nào và nhất thiết cũng là xấu, và mọi người cần hiểu thật rõ rằng một lượng toil nào đó là không thể tránh khỏi trong vai trò SRE, và thực ra là trong hầu hết mọi vai trò engineering. Toil ổn thôi khi ở liều lượng nhỏ, và nếu bạn hài lòng với những liều nhỏ đó thì toil không phải là vấn đề. Toil trở nên độc hại (toxic) khi xuất hiện với số lượng lớn. Nếu bạn bị đè nặng bởi quá nhiều toil, bạn nên thật sự lo lắng và lên tiếng phàn nàn thật to.

Trong số nhiều lý do vì sao quá nhiều toil là điều xấu, hãy xét những điều sau:

Trì trệ sự nghiệp (Career stagnation)
Tiến trình sự nghiệp của bạn sẽ chậm lại hoặc đứng khựng hẳn nếu bạn dành quá ít thời gian cho các project. Google tưởng thưởng cho công việc cực nhọc, nhàm chán (grungy work) khi nó là điều không thể tránh khỏi và mang lại tác động tích cực lớn, nhưng bạn không thể xây dựng cả một sự nghiệp dựa trên loại việc nhọc nhằn ấy.

Tinh thần xuống thấp (Low morale)
Mỗi người có một giới hạn khác nhau về lượng toil họ chịu đựng được, nhưng ai cũng có một giới hạn. Quá nhiều toil dẫn đến kiệt sức (burnout), chán chường, và bất mãn.

Ngoài ra, việc dành quá nhiều thời gian cho toil thay vì cho engineering còn gây hại cho một tổ chức SRE theo những cách sau:

Gây ra sự nhầm lẫn (Creates confusion)
Chúng tôi làm việc cật lực để bảo đảm rằng mọi người làm việc trong hoặc làm việc cùng tổ chức SRE đều hiểu rằng chúng tôi là một tổ chức engineering. Những cá nhân hoặc team trong SRE mà sa đà vào quá nhiều toil sẽ làm xói mòn sự rõ ràng của thông điệp đó và khiến mọi người hiểu nhầm về vai trò của chúng tôi.

Làm chậm tiến độ (Slows progress)
Toil quá mức khiến một team kém năng suất hơn. Tốc độ ra tính năng (feature velocity) của một sản phẩm sẽ chậm lại nếu team SRE quá bận rộn với công việc thủ công và chữa cháy (firefighting) đến mức không thể triển khai (roll out) các tính năng mới kịp thời.

Tạo tiền lệ (Sets precedent)
Nếu bạn quá sẵn lòng gánh lấy toil, các đồng nghiệp bên Dev (Dev counterparts) của bạn sẽ có động cơ chất thêm cho bạn ngày càng nhiều toil hơn nữa, đôi khi đẩy sang SRE những tác vụ vận hành mà lẽ ra Dev mới là người phải làm. Các team khác cũng có thể bắt đầu kỳ vọng SRE gánh lấy loại công việc như vậy, điều này rõ ràng là xấu vì những lý do hiển nhiên.

Thúc đẩy tình trạng rời bỏ (Promotes attrition)
Ngay cả khi bản thân bạn không thấy khó chịu với toil, thì các đồng đội hiện tại hoặc tương lai của bạn có thể thích nó kém hơn nhiều. Nếu bạn nhồi quá nhiều toil vào quy trình làm việc của team, bạn sẽ thúc đẩy những kỹ sư giỏi nhất của team bắt đầu tìm kiếm nơi khác để có một công việc xứng đáng hơn.

Gây ra sự thất hứa (Causes breach of faith)
Những người mới được tuyển hoặc chuyển sang SRE với lời hứa được làm công việc project sẽ cảm thấy bị lừa, điều này gây hại cho tinh thần.

> _**Giải thích:** Mục "Tạo tiền lệ" mô tả một cái bẫy rất đời thường ở chốn công sở: nếu bạn luôn vui vẻ nhận làm những việc tay chân mà đáng ra không phải của mình, người khác sẽ mặc định đó là trách nhiệm của bạn và càng đẩy thêm việc sang. Giống như trong nhà, nếu một người luôn tự động rửa hết bát đĩa, dần dần cả nhà sẽ coi đó là "việc của người đó" và chẳng ai đụng tay nữa. Vì thế SRE cần đẩy ngược (push back) đúng mực để Dev tự gánh phần vận hành thuộc về họ._

## Kết luận (Conclusion)

Nếu tất cả chúng ta cùng cam kết loại bỏ một chút toil mỗi tuần bằng một ít engineering tử tế, chúng ta sẽ dần dần dọn dẹp sạch sẽ các service của mình, và có thể chuyển nỗ lực chung của cả tập thể sang engineering cho quy mô lớn, kiến tạo thế hệ service tiếp theo, và xây dựng các bộ công cụ (toolchain) dùng chung xuyên suốt SRE. Hãy sáng tạo nhiều hơn, và toil ít đi.



