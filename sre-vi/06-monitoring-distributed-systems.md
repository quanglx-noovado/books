# Chương 6 · Monitoring Distributed Systems (Giám sát các hệ thống phân tán)

> Bản dịch tiếng Việt sách **"Site Reliability Engineering"** (Google, O'Reilly 2016). Dịch **đầy đủ, không lược bỏ** (đã qua verify đối chiếu); giữ nguyên thuật ngữ kỹ thuật/SRE tiếng Anh (monitoring, alerting, white-box, black-box, latency, golden signals), kèm giải thích _in nghiêng_ ở chỗ cần ngữ cảnh. Dùng cho mục đích học cá nhân.



_Tác giả: Rob Ewaschuk_

_Biên tập: Betsy Beyer_

Các đội SRE của Google có một số nguyên tắc cơ bản và best practice (thông lệ tốt nhất) để xây dựng những hệ thống monitoring (giám sát) và alerting (cảnh báo) thành công. Chương này đưa ra các hướng dẫn về việc những vấn đề nào nên ngắt quãng công việc của một con người thông qua một page (cuộc gọi/thông báo khẩn triệu tập), và làm thế nào để xử lý những vấn đề chưa đủ nghiêm trọng để kích hoạt một page.

## Định nghĩa (Definitions)

Không tồn tại một bộ từ vựng được chia sẻ thống nhất để bàn luận về mọi chủ đề liên quan đến monitoring. Ngay cả trong nội bộ Google, cách dùng các thuật ngữ sau đây cũng khác nhau, nhưng những cách hiểu phổ biến nhất được liệt kê ở đây.

Monitoring (giám sát)
Việc thu thập, xử lý, tổng hợp (aggregating) và hiển thị dữ liệu định lượng theo thời gian thực về một hệ thống, chẳng hạn như số lượng và loại query (truy vấn), số lượng và loại lỗi, thời gian xử lý, và vòng đời của server.

White-box monitoring (giám sát "hộp trắng")
Monitoring dựa trên các metric (chỉ số đo lường) được phơi bày bởi phần bên trong (internals) của hệ thống, bao gồm log, các interface (giao diện lập trình) như Java Virtual Machine Profiling Interface, hoặc một HTTP handler (bộ xử lý HTTP) phát ra số liệu thống kê nội bộ.

Black-box monitoring (giám sát "hộp đen")
Việc kiểm thử hành vi nhìn thấy được từ bên ngoài, theo đúng cách mà một người dùng sẽ thấy.

Dashboard (bảng điều khiển/màn hình tổng quan)
Một ứng dụng (thường chạy trên nền web) cung cấp một góc nhìn tóm tắt về các metric cốt lõi của một service (dịch vụ). Một dashboard có thể có các bộ lọc (filter), bộ chọn (selector), v.v., nhưng được dựng sẵn để phơi bày những metric quan trọng nhất đối với người dùng của nó. Dashboard cũng có thể hiển thị thông tin của đội, chẳng hạn như độ dài hàng đợi ticket (ticket queue), một danh sách các bug ưu tiên cao, kỹ sư on-call (trực ca) hiện tại cho một mảng trách nhiệm nào đó, hoặc các đợt push (đẩy thay đổi) gần đây.

Alert (cảnh báo)
Một thông báo nhằm để một con người đọc và được đẩy (push) tới một hệ thống như hàng đợi bug hoặc ticket, một email alias (địa chỉ email nhóm), hoặc một pager (máy nhắn tin/thiết bị gọi khẩn). Tương ứng, các alert này được phân loại thành ticket, email alert,¹ và page.

Root cause (nguyên nhân gốc rễ)
Một khiếm khuyết trong một hệ thống phần mềm hoặc hệ thống con người mà, nếu được sửa chữa, sẽ tạo niềm tin rằng sự kiện này sẽ không xảy ra lại theo cùng một cách. Một incident (sự cố) cho trước có thể có nhiều root cause: ví dụ, có lẽ nó được gây ra bởi sự kết hợp của việc automation (tự động hóa) quy trình không đầy đủ, phần mềm bị crash (sập) khi gặp đầu vào không hợp lệ, và việc kiểm thử không đầy đủ đối với script được dùng để sinh ra cấu hình. Mỗi yếu tố trong số này có thể tự đứng riêng như một root cause, và mỗi yếu tố đều nên được sửa chữa.

Node (nút) và machine (máy)
Được dùng thay thế cho nhau để chỉ một instance (thực thể) đơn lẻ của một kernel (nhân hệ điều hành) đang chạy, trong một physical server (máy chủ vật lý), virtual machine (máy ảo), hoặc container. Có thể có nhiều service đáng được monitoring trên cùng một machine. Các service này có thể hoặc là:

• Liên quan đến nhau: ví dụ, một caching server (máy chủ bộ nhớ đệm) và một web server
• Các service không liên quan nhưng dùng chung phần cứng: ví dụ, một code repository (kho mã nguồn) và một master (nút điều phối chính) cho một hệ thống cấu hình như Puppet hoặc Chef

Push (đẩy)
Bất kỳ thay đổi nào đối với phần mềm đang chạy của một service hoặc cấu hình của nó.

## Tại sao phải Monitoring? (Why Monitor?)

Có nhiều lý do để monitoring một hệ thống, bao gồm:

Phân tích các xu hướng dài hạn (long-term trends)
Cơ sở dữ liệu của tôi lớn cỡ nào và nó đang phát triển nhanh ra sao? Số lượng người dùng hoạt động hằng ngày (daily active user) của tôi đang tăng nhanh đến mức nào?

So sánh theo thời gian hoặc giữa các nhóm thử nghiệm (experiment groups)
Các query có nhanh hơn với Acme Bucket of Bytes 2.72 so với Ajax DB 3.14 không? Tỷ lệ trúng cache (hit rate) của memcache của tôi tốt hơn bao nhiêu khi có thêm một node? Trang của tôi có chậm hơn so với tuần trước không?

Alerting (cảnh báo)
Một thứ gì đó đang hỏng, và ai đó cần sửa nó ngay bây giờ! Hoặc, một thứ gì đó có thể sắp hỏng, nên ai đó nên sớm xem xét.

Xây dựng dashboard (building dashboards)
Dashboard nên trả lời được những câu hỏi cơ bản về service của bạn, và thông thường bao gồm một dạng nào đó của bốn tín hiệu vàng (four golden signals — được bàn trong "The Four Golden Signals" ở trang 60).

Thực hiện phân tích hồi cứu ad hoc (tức là debugging — gỡ lỗi)
Latency (độ trễ) của chúng ta vừa tăng vọt; còn điều gì khác đã xảy ra vào khoảng cùng thời điểm đó?

Việc monitoring hệ thống cũng hữu ích trong việc cung cấp đầu vào thô cho business analytics (phân tích kinh doanh) và trong việc hỗ trợ phân tích các vụ vi phạm bảo mật (security breach). Bởi vì cuốn sách này tập trung vào các lĩnh vực kỹ thuật mà SRE có chuyên môn đặc thù, chúng ta sẽ không bàn về những ứng dụng này của monitoring ở đây.

Monitoring và alerting cho phép một hệ thống nói cho chúng ta biết khi nào nó hỏng, hoặc có lẽ nói cho chúng ta biết điều gì sắp hỏng. Khi hệ thống không thể tự sửa chữa chính nó một cách tự động, chúng ta muốn một con người điều tra alert đó, xác định xem có một vấn đề thực sự đang hiện hữu hay không, làm giảm nhẹ (mitigate) vấn đề, và xác định root cause của vấn đề. Trừ khi bạn đang thực hiện kiểm toán bảo mật (security auditing) trên những thành phần có phạm vi hết sức hẹp của một hệ thống, bạn không bao giờ nên kích hoạt một alert chỉ vì "có gì đó trông hơi lạ".

> _**Giải thích:** Nguyên tắc cốt lõi ở đây là: một alert kích hoạt page chỉ nên xuất hiện khi có một vấn đề thật sự, cần con người hành động. Cảnh báo dựa trên cảm giác mơ hồ ("trông hơi lạ") tạo ra nhiễu (noise) làm xói mòn niềm tin vào hệ thống cảnh báo._

Việc page (triệu tập khẩn) một con người là một cách sử dụng thời gian của nhân viên khá đắt đỏ. Nếu một nhân viên đang ở chỗ làm, một page sẽ ngắt quãng luồng công việc (workflow) của họ. Nếu nhân viên đang ở nhà, một page sẽ ngắt quãng thời gian cá nhân của họ, và thậm chí có thể cả giấc ngủ của họ. Khi các page xảy ra quá thường xuyên, nhân viên sẽ hoài nghi, đọc lướt, hoặc thậm chí phớt lờ các alert đến, đôi khi thậm chí phớt lờ một page "thật" bị che lấp bởi sự ồn ào đó. Các sự cố ngừng hoạt động (outage) có thể bị kéo dài bởi vì sự nhiễu loạn khác cản trở việc chẩn đoán và sửa chữa một cách nhanh chóng. Các hệ thống alerting hiệu quả có tín hiệu (signal) tốt và nhiễu (noise) rất thấp.

## Đặt ra những Kỳ vọng Hợp lý cho Monitoring (Setting Reasonable Expectations for Monitoring)

Bản thân việc monitoring một ứng dụng phức tạp tự nó đã là một nỗ lực kỹ thuật đáng kể. Ngay cả khi đã có sẵn hạ tầng (infrastructure) đáng kể cho việc instrumentation (gắn công cụ đo đạc), thu thập, hiển thị, và alerting, một đội SRE của Google với 10–12 thành viên thường có một, hoặc đôi khi hai, thành viên có nhiệm vụ chính là xây dựng và bảo trì các hệ thống monitoring cho service của họ. Con số này đã giảm dần theo thời gian khi chúng ta tổng quát hóa và tập trung hóa hạ tầng monitoring chung, nhưng mỗi đội SRE thường có ít nhất một "người phụ trách monitoring". (Dẫu vậy, mặc dù việc được truy cập vào các dashboard đồ thị lưu lượng (traffic graph) và những thứ tương tự có thể khá thú vị, các đội SRE cẩn thận tránh mọi tình huống đòi hỏi ai đó phải "nhìn chằm chằm vào màn hình để canh chừng vấn đề".)

Nhìn chung, Google đã có xu hướng tiến tới các hệ thống monitoring đơn giản hơn và nhanh hơn, với các công cụ tốt hơn cho việc phân tích sau sự việc (post hoc analysis). Chúng ta tránh các hệ thống "ma thuật" cố gắng tự học các ngưỡng (threshold) hoặc tự động phát hiện quan hệ nhân quả (causality). Các rule (quy tắc) phát hiện những thay đổi bất ngờ trong tốc độ request (yêu cầu) của người dùng cuối là một phản ví dụ; mặc dù những rule này vẫn được giữ đơn giản hết mức có thể, chúng đem lại khả năng phát hiện rất nhanh một dị thường (anomaly) rất đơn giản, cụ thể và nghiêm trọng. Các cách dùng khác của dữ liệu monitoring, chẳng hạn như capacity planning (lập kế hoạch năng lực) và traffic prediction (dự báo lưu lượng), có thể chấp nhận sự mong manh (fragility) nhiều hơn, và do đó, sự phức tạp nhiều hơn. Các thử nghiệm quan sát (observational experiment) được tiến hành trong một khoảng thời gian rất dài (nhiều tháng hoặc nhiều năm) với tốc độ lấy mẫu thấp (theo giờ hoặc theo ngày) cũng thường có thể chấp nhận sự mong manh nhiều hơn, bởi vì việc thỉnh thoảng bỏ lỡ vài mẫu sẽ không che giấu một xu hướng diễn ra trong dài hạn.

SRE của Google chỉ trải nghiệm thành công hạn chế với các cây phân cấp phụ thuộc (dependency hierarchy) phức tạp. Chúng ta hiếm khi dùng các rule kiểu như, "Nếu tôi biết database đang chậm, hãy alert vì database chậm; nếu không, hãy alert vì website nói chung đang chậm." Các rule dựa trên phụ thuộc (dependency-reliant) thường liên quan đến những phần rất ổn định trong hệ thống của chúng ta, chẳng hạn như hệ thống dùng để rút (drain) lưu lượng người dùng ra khỏi một datacenter (trung tâm dữ liệu). Ví dụ, "Nếu một datacenter đã bị drain, thì đừng alert tôi về latency của nó" là một rule alerting datacenter phổ biến. Rất ít đội tại Google duy trì các cây phân cấp phụ thuộc phức tạp, bởi vì hạ tầng của chúng ta có một tốc độ refactoring (tái cấu trúc mã) liên tục đều đặn.

Một số ý tưởng được mô tả trong chương này vẫn còn mang tính khát vọng (aspirational): luôn luôn có chỗ để di chuyển nhanh hơn từ triệu chứng (symptom) đến (các) root cause, đặc biệt là trong những hệ thống luôn thay đổi. Vì vậy, mặc dù chương này đặt ra một số mục tiêu cho các hệ thống monitoring, và một số cách để đạt được những mục tiêu này, điều quan trọng là các hệ thống monitoring — đặc biệt là con đường tới hạn (critical path) tính từ lúc khởi phát một vấn đề production (môi trường vận hành thật), qua một page tới một con người, qua khâu triage (phân loại mức độ ưu tiên) cơ bản và debugging sâu — phải được giữ đơn giản và dễ hiểu đối với tất cả mọi người trong đội.

Tương tự, để giữ nhiễu thấp và tín hiệu cao, những thành phần trong hệ thống monitoring của bạn dẫn tới một pager cần phải rất đơn giản và bền vững (robust). Các rule sinh ra alert cho con người nên dễ hiểu và biểu thị một thất bại (failure) rõ ràng.

---

¹ Đôi khi được biết đến như "alert spam" (thư rác cảnh báo), vì chúng hiếm khi được đọc hoặc được hành động theo.



## Triệu chứng và nguyên nhân (Symptoms Versus Causes)

Hệ thống monitoring (giám sát) của bạn cần trả lời hai câu hỏi: cái gì đang hỏng, và tại sao?

Câu "cái gì đang hỏng" chỉ ra triệu chứng (symptom); còn câu "tại sao" chỉ ra nguyên nhân (cause) — có thể là nguyên nhân trung gian. Bảng 6-1 liệt kê một số triệu chứng giả định cùng nguyên nhân tương ứng.

_Bảng 6-1. Ví dụ về triệu chứng và nguyên nhân_

| Triệu chứng (Symptom) | Nguyên nhân (Cause) |
| --- | --- |
| Tôi đang trả về HTTP 500 hoặc 404 | Các database server đang từ chối kết nối |
| Các response (phản hồi) của tôi bị chậm | CPU bị quá tải bởi một thuật toán bogosort, hoặc một dây cáp Ethernet bị kẹp dưới một rack, biểu hiện thành tình trạng mất gói tin (packet loss) một phần |
| Người dùng ở Nam Cực không nhận được các ảnh GIF mèo động | Content Distribution Network (CDN — mạng phân phối nội dung) của bạn ghét các nhà khoa học và loài mèo, và do đó đã chặn (blacklist) một số IP của client |
| Nội dung riêng tư lại đọc được bởi tất cả mọi người (world-readable) | Một đợt push phần mềm mới khiến các ACL (access control list — danh sách kiểm soát truy cập) bị bỏ quên và cho phép mọi request đi qua |

"Cái gì" so với "tại sao" là một trong những phân biệt quan trọng nhất khi viết một hệ thống monitoring tốt với tín hiệu (signal) tối đa và nhiễu (noise) tối thiểu.

## Black-Box và White-Box (Black-Box Versus White-Box)

Chúng tôi kết hợp việc sử dụng nhiều white-box monitoring (giám sát hộp trắng) với việc sử dụng vừa phải nhưng then chốt black-box monitoring (giám sát hộp đen). Cách đơn giản nhất để hình dung sự khác biệt giữa black-box monitoring và white-box monitoring là: black-box monitoring hướng theo triệu chứng (symptom-oriented) và thể hiện những vấn đề đang thực sự xảy ra — chứ không phải dự đoán: "Hệ thống đang không hoạt động đúng, ngay lúc này." Còn white-box monitoring phụ thuộc vào khả năng quan sát phần bên trong (innards) của hệ thống, chẳng hạn như log hoặc các HTTP endpoint, thông qua instrumentation (đo đạc, gắn cảm biến đo lường vào code). Vì vậy, white-box monitoring cho phép phát hiện các vấn đề sắp xảy ra, các lỗi (failure) bị che giấu bởi cơ chế retry (thử lại), và những trường hợp tương tự.

> _**Giải thích:** instrumentation nghĩa là chèn các đoạn code đo lường vào trong ứng dụng để nó tự phát ra số liệu (như số request, độ trễ, mã lỗi) qua log hay endpoint — nhờ đó white-box monitoring "nhìn" được vào bên trong hệ thống thay vì chỉ quan sát từ ngoài như black-box._

Lưu ý rằng trong một hệ thống nhiều tầng (multilayered), triệu chứng của người này lại là nguyên nhân của người khác. Ví dụ, giả sử hiệu năng của một database đang chậm. Việc đọc database chậm là một triệu chứng đối với SRE của database — người phát hiện ra nó. Tuy nhiên, đối với SRE của frontend đang quan sát một website chậm, thì cũng chính việc đọc database chậm đó lại là một nguyên nhân. Do đó, white-box monitoring đôi khi hướng theo triệu chứng, và đôi khi hướng theo nguyên nhân, tùy thuộc vào mức độ thông tin mà white-box của bạn cung cấp.

Khi thu thập telemetry (dữ liệu đo đạc từ xa) để debug, white-box monitoring là thiết yếu. Nếu các web server có vẻ chậm trên những request nặng về database, bạn cần biết cả hai điều: web server cảm nhận database nhanh đến mức nào, và bản thân database tự cho rằng mình nhanh đến mức nào. Nếu không, bạn không thể phân biệt được giữa một database server thực sự chậm với một vấn đề mạng (network problem) giữa web server và database của bạn.

Đối với việc paging (gọi báo động cho người trực), black-box monitoring có lợi ích then chốt là buộc phải tuân thủ kỷ luật: chỉ làm phiền một con người khi vấn đề vừa đang thực sự diễn ra vừa đang góp phần gây ra những triệu chứng có thật. Mặt khác, đối với những vấn đề chưa xảy ra nhưng sắp xảy ra, black-box monitoring lại khá vô dụng.

## Bốn tín hiệu vàng (The Four Golden Signals)

Bốn tín hiệu vàng (four golden signals) của monitoring là latency (độ trễ), traffic (lưu lượng), errors (lỗi), và saturation (mức bão hòa). Nếu bạn chỉ có thể đo bốn metric (chỉ số) của hệ thống hướng tới người dùng, hãy tập trung vào bốn cái này.

Latency
:   Thời gian cần để phục vụ một request. Điều quan trọng là phải phân biệt giữa latency của các request thành công và latency của các request thất bại. Ví dụ, một lỗi HTTP 500 được kích hoạt do mất kết nối tới một database hay một backend then chốt khác có thể được trả về rất nhanh; tuy nhiên, vì lỗi HTTP 500 cho thấy một request đã thất bại, việc gộp các lỗi 500 vào latency tổng thể của bạn có thể dẫn đến những phép tính sai lệch. Mặt khác, một lỗi chậm thì còn tệ hơn cả một lỗi nhanh! Do đó, điều quan trọng là phải theo dõi latency của lỗi (error latency), thay vì chỉ đơn thuần lọc bỏ các lỗi đi.

Traffic
:   Một thước đo về lượng nhu cầu (demand) đang đặt lên hệ thống của bạn, được đo bằng một metric ở mức cao và đặc thù cho từng hệ thống. Đối với một web service, phép đo này thường là số HTTP request mỗi giây, có lẽ được tách nhỏ theo bản chất của các request (ví dụ, nội dung tĩnh so với nội dung động). Đối với một hệ thống audio streaming, phép đo này có thể tập trung vào tốc độ network I/O hoặc số session đồng thời. Đối với một hệ thống lưu trữ key-value, phép đo này có thể là số transaction (giao dịch) và số lần truy xuất (retrieval) mỗi giây.

Errors
:   Tỷ lệ các request thất bại, hoặc một cách tường minh (ví dụ, HTTP 500), một cách ngầm định (ví dụ, một response thành công HTTP 200 nhưng lại kèm theo nội dung sai), hoặc theo chính sách (ví dụ, "Nếu bạn đã cam kết thời gian phản hồi một giây, thì bất kỳ request nào vượt quá một giây đều là một lỗi"). Khi các mã response của protocol (giao thức) không đủ để diễn tả hết mọi điều kiện lỗi, có thể cần đến các protocol thứ cấp (nội bộ) để theo dõi các kiểu thất bại một phần (partial failure mode). Việc monitoring những trường hợp này có thể khác nhau rất nhiều: bắt các lỗi HTTP 500 tại load balancer (bộ cân bằng tải) của bạn có thể làm khá tốt việc bắt tất cả các request thất bại hoàn toàn, trong khi chỉ có các bài test toàn hệ thống end-to-end (đầu-cuối) mới có thể phát hiện ra rằng bạn đang phục vụ nội dung sai.

Saturation
:   Mức độ "đầy" của service của bạn. Một thước đo về phần tài nguyên hệ thống đang được sử dụng, nhấn mạnh vào những tài nguyên bị ràng buộc (constrained) nhiều nhất (ví dụ, trong một hệ thống bị giới hạn về bộ nhớ thì hiển thị memory; trong một hệ thống bị giới hạn về I/O thì hiển thị I/O). Lưu ý rằng nhiều hệ thống bị suy giảm hiệu năng trước cả khi chúng đạt 100% mức sử dụng (utilization), vì vậy việc có một mục tiêu utilization là thiết yếu.

    Trong các hệ thống phức tạp, saturation có thể được bổ sung thêm bằng phép đo tải (load) ở mức cao hơn: liệu service của bạn có thể xử lý đúng cách gấp đôi lượng traffic, chỉ xử lý được thêm 10% traffic, hay thậm chí xử lý được ít traffic hơn cả mức hiện tại đang nhận? Đối với những service rất đơn giản mà không có tham số nào làm thay đổi độ phức tạp của request (ví dụ, "Cho tôi một nonce" hay "Tôi cần một số nguyên đơn điệu (monotonic), duy nhất trên toàn cục") và hiếm khi thay đổi cấu hình, thì một giá trị tĩnh lấy từ một bài load test có thể là đủ. Tuy nhiên, như đã thảo luận ở đoạn trước, hầu hết các service cần sử dụng những tín hiệu gián tiếp như mức sử dụng CPU (CPU utilization) hoặc băng thông mạng (network bandwidth) — những thứ có một cận trên (upper bound) đã biết. Việc latency tăng lên thường là một chỉ báo sớm (leading indicator) của saturation. Việc đo thời gian phản hồi ở phân vị thứ 99 (99th percentile) trên một cửa sổ thời gian nhỏ nào đó (ví dụ, một phút) có thể cho một tín hiệu rất sớm về saturation.

    Cuối cùng, saturation cũng liên quan đến việc dự đoán tình trạng bão hòa sắp xảy ra, chẳng hạn như "Có vẻ database của bạn sẽ làm đầy ổ cứng của nó trong 4 giờ nữa."

Nếu bạn đo cả bốn tín hiệu vàng và page một con người khi một tín hiệu trở nên có vấn đề (hoặc, trong trường hợp saturation, gần như có vấn đề), thì service của bạn sẽ được monitoring bao phủ ở mức ít nhất là tạm ổn.

## Lo lắng về phần đuôi của bạn (Worrying About Your Tail), hay là Instrumentation và Hiệu năng

Khi xây dựng một hệ thống monitoring từ đầu, có một cám dỗ là thiết kế hệ thống dựa trên giá trị trung bình (mean) của một đại lượng nào đó: latency trung bình, mức sử dụng CPU trung bình của các node, hay độ đầy trung bình của các database. Mối nguy mà hai trường hợp sau đặt ra là hiển nhiên: CPU và database rất dễ bị sử dụng theo cách rất mất cân bằng. Điều tương tự cũng đúng với latency. Nếu bạn vận hành một web service với latency trung bình là 100 ms ở mức 1.000 request mỗi giây, thì 1% số request hoàn toàn có thể mất tới 5 giây.[^2] Nếu người dùng của bạn phụ thuộc vào vài web service như vậy để render (dựng) trang của họ, thì phân vị thứ 99 của một backend hoàn toàn có thể trở thành response trung vị (median) của frontend của bạn.

> _**Giải thích:** "tail" (phần đuôi) là nhóm nhỏ các request chậm nhất nằm ở cuối phân phối độ trễ (ví dụ 1% chậm nhất). Khi một trang web phải gọi nhiều backend rồi mới hiển thị được, chỉ cần một backend rơi vào phần đuôi chậm là cả trang chậm — nên phần đuôi quan trọng hơn nhiều so với giá trị trung bình._

Cách đơn giản nhất để phân biệt giữa một giá trị trung bình chậm và một "phần đuôi" request rất chậm là thu thập số lượng request được phân vào các nhóm (bucket) theo độ trễ (phù hợp để vẽ một histogram — biểu đồ tần suất), thay vì các giá trị latency thực tế: tôi đã phục vụ bao nhiêu request mất từ 0 ms đến 10 ms, từ 10 ms đến 30 ms, từ 30 ms đến 100 ms, từ 100 ms đến 300 ms, và cứ thế? Việc phân bố các ranh giới của histogram theo cấp số nhân một cách xấp xỉ (trong trường hợp này là theo hệ số khoảng 3) thường là một cách dễ dàng để trực quan hóa phân phối các request của bạn.

### Chọn độ phân giải phù hợp cho các phép đo (Choosing an Appropriate Resolution for Measurements)

Các khía cạnh khác nhau của một hệ thống nên được đo với các mức độ chi tiết (granularity) khác nhau. Ví dụ:

- Việc quan sát tải CPU (CPU load) trên khoảng thời gian một phút sẽ không hé lộ được ngay cả những đợt tăng vọt (spike) khá kéo dài vốn gây ra tail latency cao.
- Mặt khác, đối với một web service nhắm tới tổng thời gian downtime không quá 9 giờ mỗi năm (tức 99,9% uptime hằng năm), việc thăm dò (probe) trạng thái 200 (thành công) nhiều hơn một hoặc hai lần mỗi phút có lẽ là quá thường xuyên một cách không cần thiết.
- Tương tự, việc kiểm tra độ đầy của ổ cứng cho một service nhắm tới 99,9% availability nhiều hơn một lần mỗi 1–2 phút có lẽ là không cần thiết.

Hãy cẩn thận trong cách bạn cấu trúc mức độ chi tiết của các phép đo. Việc thu thập các phép đo tải CPU theo từng giây có thể cho ra dữ liệu thú vị, nhưng những phép đo thường xuyên đến vậy có thể rất tốn kém để thu thập, lưu trữ, và phân tích. Nếu mục tiêu monitoring của bạn đòi hỏi độ phân giải cao nhưng không yêu cầu độ trễ cực thấp, bạn có thể giảm những chi phí này bằng cách thực hiện lấy mẫu (sampling) nội bộ ngay trên server, rồi cấu hình một hệ thống bên ngoài để thu thập và tổng hợp (aggregate) phân phối đó theo thời gian hoặc trên nhiều server. Bạn có thể:

1. Ghi lại mức sử dụng CPU hiện tại mỗi giây.
2. Sử dụng các bucket có độ chi tiết 5%, tăng giá trị của bucket mức sử dụng CPU phù hợp lên mỗi giây.
3. Tổng hợp những giá trị đó mỗi phút.

Chiến lược này cho phép bạn quan sát các điểm nóng CPU (CPU hotspot) ngắn ngủi mà không phải gánh chi phí rất cao do việc thu thập và lưu giữ (retention).

[^2]: Nếu 1% số request của bạn chậm gấp 10 lần mức trung bình, điều đó có nghĩa là phần request còn lại nhanh khoảng gấp đôi mức trung bình. Nhưng nếu bạn không đo phân phối của mình, thì cái ý nghĩ rằng hầu hết các request của bạn nằm gần mức trung bình chỉ là mơ tưởng đầy hy vọng mà thôi.



## Đơn giản nhất có thể, nhưng không đơn giản hơn thế (As Simple as Possible, No Simpler)

Việc chồng chất tất cả những yêu cầu này lên nhau có thể tạo ra một hệ thống monitoring (giám sát) cực kỳ phức tạp — hệ thống của bạn có thể rốt cuộc mang những tầng phức tạp như sau:

- Các alert (cảnh báo) trên những ngưỡng latency (độ trễ) khác nhau, ở những percentile (phân vị) khác nhau, trên đủ mọi loại metric (chỉ số đo lường) khác nhau
- Mã (code) bổ sung để phát hiện và phơi bày các nguyên nhân khả dĩ
- Các dashboard (bảng điều khiển) đi kèm cho từng nguyên nhân khả dĩ này

Các nguồn gây phức tạp tiềm tàng là vô tận. Giống như mọi hệ thống phần mềm khác, monitoring có thể trở nên phức tạp đến mức nó dễ vỡ (fragile), rắc rối khi muốn thay đổi, và trở thành một gánh nặng bảo trì (maintenance burden).

Do đó, hãy thiết kế hệ thống monitoring của bạn với con mắt hướng tới sự đơn giản. Khi lựa chọn cái gì cần monitor, hãy ghi nhớ những hướng dẫn sau:

- Những quy tắc (rule) bắt được các incident (sự cố) thực sự thường xuyên nhất nên đơn giản, dễ đoán, và đáng tin cậy hết mức có thể.
- Việc thu thập dữ liệu (data collection), tổng hợp (aggregation), và cấu hình alerting (cảnh báo) mà hiếm khi được sử dụng đến (ví dụ, ít hơn một lần mỗi quý đối với một số nhóm SRE) nên được cân nhắc loại bỏ.
- Những signal (tín hiệu) được thu thập, nhưng không được phơi bày trong bất kỳ dashboard dựng sẵn nào cũng như không được dùng bởi bất kỳ alert nào, đều là ứng viên để loại bỏ.

Theo kinh nghiệm của Google, việc thu thập và tổng hợp metric cơ bản, kết hợp với alerting và dashboard, đã hoạt động tốt như một hệ thống tương đối độc lập. (Thực tế thì hệ thống monitoring của Google được chia tách thành nhiều binary (tệp thực thi) riêng, nhưng thường thì người ta sẽ học về tất cả các khía cạnh của những binary này.) Sẽ rất hấp dẫn nếu kết hợp monitoring với các khía cạnh khác của việc kiểm tra các hệ thống phức tạp, chẳng hạn như profiling (lập hồ sơ phân tích hiệu năng) hệ thống chi tiết, debug (gỡ lỗi) tiến trình đơn lẻ, theo dõi chi tiết về các exception (ngoại lệ) hoặc crash (sự cố sập), load testing (kiểm thử tải), thu thập và phân tích log (nhật ký), hoặc kiểm tra traffic (lưu lượng). Mặc dù phần lớn những chủ đề này có điểm chung với monitoring cơ bản, nhưng việc trộn lẫn quá nhiều thứ với nhau sẽ tạo ra những hệ thống quá phức tạp và dễ vỡ. Cũng như nhiều khía cạnh khác trong kỹ thuật phần mềm, việc duy trì các hệ thống riêng biệt với những điểm tích hợp rõ ràng, đơn giản, và liên kết lỏng lẻo (loosely coupled) là một chiến lược tốt hơn (ví dụ, sử dụng các web API để kéo về dữ liệu tóm tắt theo một định dạng có thể giữ nguyên không đổi trong một khoảng thời gian dài).

> _**Giải thích:** Triết lý ở đây là "đơn giản nhất có thể, nhưng đừng đơn giản hơn nữa" (mượn câu nói của Einstein). Cứ thêm mãi alert, dashboard, code dò nguyên nhân thì hệ monitoring tự nó biến thành một mớ phần mềm phức tạp, dễ hỏng, mà chính nó cũng cần được monitor. Lời khuyên: giữ phần "lõi" (thu thập metric + alert + dashboard) thật đơn giản và tách rời các chức năng "phụ" (load testing, debug, phân tích log) thành những công cụ riêng — giống như trong nhà bếp, dao thái rau, dao chặt xương, kéo cắt gà nên là từng món riêng thay vì một "dao đa năng" làm gì cũng dở. Liên kết giữa chúng nên qua giao diện ổn định (web API) để đổi một phần không làm gãy cả hệ thống._

## Gắn kết các nguyên tắc này lại với nhau (Tying These Principles Together)

Các nguyên tắc được bàn trong chương này có thể được gắn kết lại thành một triết lý về monitoring và alerting được tán thành và tuân theo rộng rãi trong các nhóm SRE của Google. Mặc dù triết lý monitoring này có phần lý tưởng hóa, nó vẫn là một điểm khởi đầu tốt để viết hoặc rà soát một alert mới, và nó có thể giúp tổ chức của bạn đặt ra những câu hỏi đúng đắn, bất kể quy mô của tổ chức bạn hay độ phức tạp của dịch vụ hoặc hệ thống của bạn là như thế nào.

Khi tạo các rule cho monitoring và alerting, việc đặt ra những câu hỏi sau có thể giúp bạn tránh các false positive (cảnh báo dương tính giả) và tình trạng kiệt sức vì pager (pager burnout):³

- Liệu rule này có phát hiện một tình huống mà nếu không có nó thì sẽ không bị phát hiện, đồng thời tình huống đó là khẩn cấp (urgent), có thể hành động được (actionable), và đang hoặc sắp sửa hiển thị rõ ràng với người dùng (user-visible) không?⁴

- Liệu có khi nào tôi có thể bỏ qua alert này, biết chắc rằng nó vô hại không? Khi nào và tại sao tôi có thể bỏ qua alert này, và làm thế nào để tránh kịch bản đó?

- Liệu alert này có chắc chắn cho thấy người dùng đang bị ảnh hưởng tiêu cực không? Có những trường hợp có thể phát hiện được trong đó người dùng không bị ảnh hưởng tiêu cực — chẳng hạn như traffic đã được drain (rút cạn lưu lượng) hoặc các bản triển khai thử nghiệm (test deployment) — mà lẽ ra cần được lọc bỏ không?

- Tôi có thể thực hiện hành động nào để đáp lại alert này không? Hành động đó có khẩn cấp không, hay nó có thể đợi đến sáng? Liệu hành động đó có thể được tự động hóa (automated) một cách an toàn không? Liệu hành động đó sẽ là một bản sửa dài hạn, hay chỉ là một giải pháp chắp vá ngắn hạn (short-term workaround)?

- Liệu có những người khác cũng đang bị page (gọi nhắc qua pager) vì sự cố này hay không, từ đó khiến cho ít nhất một trong các page là không cần thiết?

Những câu hỏi này phản ánh một triết lý nền tảng về page và pager:

- Mỗi khi pager kêu, tôi phải có thể phản ứng với một ý thức khẩn cấp. Tôi chỉ có thể phản ứng với ý thức khẩn cấp một vài lần trong ngày trước khi tôi bị kiệt sức.

- Mỗi page phải là actionable (có thể hành động được).

- Mỗi lần phản hồi một page đều phải đòi hỏi trí tuệ. Nếu một page chỉ đáng nhận một phản hồi máy móc (robotic response), thì nó không nên là một page.

- Các page nên xoay quanh một vấn đề mới mẻ hoặc một sự kiện chưa từng thấy trước đây.

Một góc nhìn như vậy làm tan biến một số ranh giới phân biệt nhất định: nếu một page thỏa mãn cả bốn gạch đầu dòng nói trên, thì việc page được kích hoạt bởi white-box monitoring (giám sát hộp trắng) hay black-box monitoring (giám sát hộp đen) không còn quan trọng nữa. Góc nhìn này cũng khuếch đại một số ranh giới khác: tốt hơn là nên dồn nhiều nỗ lực hơn vào việc bắt các symptom (triệu chứng) thay vì các cause (nguyên nhân); còn khi nói đến cause, thì chỉ bận tâm đến những nguyên nhân rất chắc chắn và rất cận kề.

> _**Giải thích:** Đây là phần "tinh túy" của chương: một bộ câu hỏi để chấm điểm mỗi alert trước khi bật nó lên. Ý cốt lõi là pager (thiết bị gọi kỹ sư trực) phải được "tôn trọng" — mỗi lần nó kêu thì kỹ sư phải tin rằng có chuyện thật sự cần xử lý ngay. Nếu pager kêu vì những thứ vô hại hoặc chỉ cần một phản ứng máy móc (kiểu "thấy A thì bấm B"), thì kỹ sư sẽ dần "lờn" và bỏ sót sự cố thật — giống như chuông báo cháy kêu nhầm hoài thì rốt cuộc chẳng ai chạy nữa. Vì vậy: thứ gì máy làm được thì để máy làm; pager chỉ dành cho việc mới, khẩn, cần đầu óc con người._

## Monitoring cho dài hạn (Monitoring for the Long Term)

Trong các hệ thống production hiện đại, các hệ thống monitoring theo dõi một hệ thống không ngừng biến đổi với kiến trúc phần mềm, đặc tính tải (load characteristics), và mục tiêu hiệu năng (performance target) thay đổi liên tục. Một alert mà hiện tại cực kỳ hiếm gặp và khó tự động hóa có thể trở nên thường xuyên, thậm chí có lẽ đến mức xứng đáng có một script chắp vá nào đó để xử lý nó. Tới thời điểm này, ai đó nên tìm ra và loại trừ các root cause (nguyên nhân gốc rễ) của vấn đề; nếu việc khắc phục như vậy là bất khả thi, thì việc phản hồi alert xứng đáng được tự động hóa hoàn toàn.

Điều quan trọng là các quyết định về monitoring phải được đưa ra với các mục tiêu dài hạn nằm trong tâm trí. Mỗi page xảy ra hôm nay đều làm một con người xao nhãng khỏi việc cải thiện hệ thống cho ngày mai, nên thường có lý do chính đáng để chấp nhận một sự sụt giảm ngắn hạn về availability (khả năng sẵn sàng phục vụ) hoặc hiệu năng nhằm cải thiện triển vọng dài hạn cho hệ thống. Hãy cùng xem hai case study (nghiên cứu tình huống) minh họa cho sự đánh đổi này.

### Bigtable SRE: Câu chuyện về việc Cảnh báo quá mức (A Tale of Over-Alerting)

Hạ tầng nội bộ của Google thường được cung cấp và đo lường dựa trên một service level objective (SLO — mục tiêu mức độ dịch vụ; xem Chương 4). Nhiều năm trước, SLO của dịch vụ Bigtable dựa trên hiệu năng trung bình (mean performance) của một client tổng hợp (synthetic client) cư xử mẫu mực. Do các vấn đề trong Bigtable và các tầng thấp hơn của storage stack (ngăn xếp lưu trữ), hiệu năng trung bình bị chi phối bởi một cái "đuôi lớn" (large tail): 5% các request tệ nhất thường chậm hơn đáng kể so với phần còn lại. Các email alert (cảnh báo qua email) được kích hoạt khi SLO đang đến gần ngưỡng, và các paging alert (cảnh báo qua pager) được kích hoạt khi SLO bị vượt quá. Cả hai loại alert đều bắn ra ào ạt, ngốn những lượng thời gian kỹ thuật không thể chấp nhận được: nhóm phải dành những khoảng thời gian đáng kể để triage (phân loại, sàng lọc theo mức độ ưu tiên) các alert nhằm tìm ra số ít thật sự actionable, và chúng tôi thường bỏ lỡ những vấn đề thật sự ảnh hưởng đến người dùng, bởi vì rất ít vấn đề trong số đó thực sự gây ảnh hưởng. Nhiều page là không khẩn cấp, do những vấn đề đã được hiểu rõ trong hạ tầng, và chúng hoặc nhận được những phản hồi máy móc theo bài (rote response) hoặc chẳng nhận được phản hồi nào cả.

Để khắc phục tình huống, nhóm đã dùng một cách tiếp cận ba hướng: trong khi nỗ lực hết sức để cải thiện hiệu năng của Bigtable, chúng tôi cũng tạm thời điều chỉnh hạ thấp mục tiêu SLO của mình xuống, sử dụng latency của request ở percentile thứ 75 (75th percentile). Chúng tôi cũng vô hiệu hóa các email alert, bởi vì chúng nhiều đến mức việc dành thời gian chẩn đoán chúng là bất khả thi.

Chiến lược này cho chúng tôi đủ khoảng thở để thật sự sửa các vấn đề dài hạn hơn trong Bigtable và các tầng thấp hơn của storage stack, thay vì liên tục chữa cháy những vấn đề mang tính chiến thuật. Các kỹ sư on-call (trực hệ thống) giờ đây có thể thật sự hoàn thành công việc khi họ không bị các page giữ cho thức suốt mọi giờ giấc. Rốt cuộc, việc tạm thời lùi bước về các alert đã cho phép chúng tôi đạt được tiến bộ nhanh hơn hướng tới một dịch vụ tốt hơn.

### Gmail: Những phản hồi từ con người có thể đoán trước, có thể script hóa (Predictable, Scriptable Responses from Humans)

Trong những ngày rất sơ khai của Gmail, dịch vụ được xây dựng trên một hệ thống quản lý tiến trình phân tán được cải biên lại có tên là Workqueue, vốn ban đầu được tạo ra để xử lý theo lô (batch processing) các phần của search index (chỉ mục tìm kiếm). Workqueue được "thích nghi hóa" cho các tiến trình tồn tại lâu dài (long-lived process) và sau đó được áp dụng cho Gmail, nhưng một số bug nhất định trong phần codebase tương đối mờ đục (opaque) của bộ scheduler (bộ lập lịch) hóa ra lại rất khó trị.

Vào thời điểm đó, monitoring của Gmail được cấu trúc sao cho các alert bắn ra khi từng task riêng lẻ bị Workqueue "de-schedule" (gỡ khỏi lịch chạy). Cách thiết lập này kém lý tưởng bởi vì ngay cả vào thời điểm đó, Gmail đã có rất, rất nhiều nghìn task, mỗi task đại diện cho một phần nhỏ tính theo phần trăm của tập người dùng của chúng tôi. Chúng tôi quan tâm sâu sắc đến việc mang lại trải nghiệm người dùng tốt cho người dùng Gmail, nhưng một cách thiết lập alerting như vậy là không thể bảo trì được (unmaintainable).

Để giải quyết vấn đề này, nhóm Gmail SRE đã xây dựng một công cụ giúp "chọc" (poke) vào bộ scheduler theo đúng cách nhằm giảm thiểu tác động tới người dùng. Nhóm đã có vài cuộc thảo luận về việc liệu chúng tôi có nên đơn giản là tự động hóa toàn bộ vòng lặp từ khâu phát hiện vấn đề cho đến khâu thúc nhẹ (nudge) bộ tái lập lịch (rescheduler) hay không, cho đến khi đạt được một giải pháp dài hạn tốt hơn, nhưng một số người lo ngại rằng kiểu workaround này sẽ làm trì hoãn một bản sửa thật sự.

Kiểu căng thẳng này là phổ biến trong nội bộ một nhóm, và thường phản ánh một sự thiếu tin tưởng ngầm vào tính tự giác kỷ luật của chính nhóm: trong khi một số thành viên muốn triển khai một "hack" (giải pháp chắp vá tạm) để có thời gian cho một bản sửa đàng hoàng, thì những người khác lo rằng cái hack đó sẽ bị quên lãng hoặc rằng bản sửa đàng hoàng sẽ bị hạ ưu tiên vô thời hạn. Mối lo này là có cơ sở, bởi vì rất dễ tích tụ nên những tầng technical debt (nợ kỹ thuật) không thể bảo trì được do cứ vá víu các vấn đề thay vì thực hiện những bản sửa thật sự. Các quản lý (manager) và những người dẫn dắt kỹ thuật (technical leader) đóng một vai trò then chốt trong việc triển khai các bản sửa dài hạn đúng nghĩa, bằng cách ủng hộ và ưu tiên những bản sửa dài hạn có khả năng tốn nhiều thời gian, ngay cả khi cơn "đau" ban đầu của việc bị page đã dịu đi.

Những page có phản hồi theo bài, mang tính thuật toán (algorithmic response) nên là một dấu hiệu cảnh báo đỏ. Việc nhóm của bạn không sẵn lòng tự động hóa những page kiểu đó ngụ ý rằng nhóm thiếu tự tin rằng họ có thể dọn dẹp được khoản technical debt của mình. Đây là một vấn đề lớn đáng được escalate (chuyển lên cấp cao hơn để xử lý).

> _**Giải thích:** Hai câu chuyện Bigtable và Gmail minh họa cùng một bài học: đôi khi phải chịu đau ngắn hạn để khỏe mạnh dài hạn. "Hack" ở đây nghĩa là một bản vá tạm thời (chạy được nhưng không phải là cách làm đúng) — giống như lấy băng keo dán tạm ống nước rỉ để có thời gian gọi thợ sửa đàng hoàng. Nguy cơ là cái băng keo đó bị quên luôn, cứ thế chồng chất thành "nợ kỹ thuật" (technical debt — phần việc làm dối, sau này phải trả giá bằng công sức gấp bội). Vì vậy, lãnh đạo phải chủ động giữ ưu tiên cho bản sửa thật ngay cả khi tình hình đã bớt đau. Và nếu một page chỉ cần thao tác máy móc lặp lại mà nhóm vẫn không chịu tự động hóa nó, đó là dấu hiệu nhóm không đủ tự tin dọn nợ kỹ thuật — cần báo lên cấp trên._

### Đường dài (The Long Run)

Một chủ đề chung kết nối các ví dụ trước đây về Bigtable và Gmail: sự căng thẳng giữa availability ngắn hạn và availability dài hạn. Thường thì, chỉ riêng sức mạnh của nỗ lực thôi cũng có thể giúp một hệ thống ọp ẹp đạt được availability cao, nhưng con đường này thường ngắn ngủi và đầy rẫy sự kiệt sức cùng sự phụ thuộc vào một số ít thành viên anh hùng của nhóm. Việc chấp nhận một sự sụt giảm availability ngắn hạn có kiểm soát thường là một sự đánh đổi đau đớn, nhưng mang tính chiến lược, để đổi lấy sự ổn định đường dài của hệ thống. Điều quan trọng là đừng nghĩ về mỗi page như một sự kiện đơn lẻ tách biệt, mà hãy cân nhắc xem liệu mức độ bị page nói chung có dẫn tới một hệ thống khỏe mạnh, có mức availability phù hợp, đi cùng một đội ngũ khỏe mạnh, có khả năng tồn tại lâu dài, và một triển vọng dài hạn hay không. Chúng tôi rà soát các số liệu thống kê về tần suất page (thường được biểu diễn dưới dạng số incident trên mỗi ca trực, trong đó một incident có thể bao gồm vài page liên quan với nhau) trong các báo cáo hàng quý cùng với ban quản lý, đảm bảo rằng những người ra quyết định luôn được cập nhật về tải pager (pager load) và sức khỏe tổng thể của các nhóm của họ.

## Kết luận (Conclusion)

Một đường ống (pipeline) monitoring và alerting khỏe mạnh thì đơn giản và dễ suy luận. Nó tập trung chủ yếu vào các symptom đối với việc paging, dành các heuristic (phương pháp suy đoán) hướng-nguyên-nhân để đóng vai trò hỗ trợ cho việc debug các vấn đề. Việc monitor các symptom càng dễ dàng hơn khi bạn monitor ở càng "cao" trên ngăn xếp (stack), mặc dù việc monitor saturation (mức bão hòa) và hiệu năng của các subsystem (hệ thống con) chẳng hạn như database (cơ sở dữ liệu) thường phải được thực hiện trực tiếp ngay trên chính subsystem đó. Các email alert có giá trị rất hạn chế và thường dễ bị ngập tràn trong nhiễu (noise); thay vào đó, bạn nên ưu ái một dashboard có khả năng monitor tất cả các vấn đề dưới-mức-nghiêm-trọng (subcritical) đang diễn ra, để nắm bắt loại thông tin mà thường rốt cuộc lại nằm trong các email alert. Một dashboard cũng có thể được ghép đôi với một log, nhằm phân tích các mối tương quan trong quá khứ (historical correlation).

Về đường dài, việc đạt được một ca trực on-call và một sản phẩm thành công bao gồm: lựa chọn cảnh báo dựa trên các symptom hoặc các vấn đề thật sự đang cận kề, điều chỉnh các mục tiêu của bạn về những mục tiêu thật sự có thể đạt được, và đảm bảo rằng hệ thống monitoring của bạn hỗ trợ cho việc chẩn đoán nhanh chóng.

---

³ Xem _Applying Cardiac Alarm Management Techniques to Your On-Call_ [Hol14] để có một ví dụ về tình trạng mệt mỏi vì alert (alert fatigue) trong một bối cảnh khác.

⁴ Các tình huống không-có-dự-phòng (zero-redundancy, tức N + 0) được tính là cận kề, và những phần "gần đầy" (nearly full) trong dịch vụ của bạn cũng vậy! Để biết thêm chi tiết về khái niệm dự phòng (redundancy), xem https://en.wikipedia.org/wiki/N%2B1_redundancy.



