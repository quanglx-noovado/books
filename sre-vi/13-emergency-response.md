# Chương 13 · Emergency Response (Ứng phó khẩn cấp)

> Bản dịch tiếng Việt sách **"Site Reliability Engineering"** (Google, O'Reilly 2016). Dịch **đầy đủ, không lược bỏ** (đã qua verify đối chiếu); giữ nguyên thuật ngữ kỹ thuật/SRE tiếng Anh (incident, outage, emergency, rollback, postmortem), kèm giải thích _in nghiêng_ ở chỗ cần ngữ cảnh. Dùng cho mục đích học cá nhân.



_Tác giả: Corey Adam Baye_

_Biên tập: Diane Bates_

Mọi thứ đều có lúc hỏng; đó là cuộc sống.

Bất kể mức độ quan trọng của những gì đang đặt cược, hay quy mô của một tổ chức lớn nhỏ ra sao, có một đặc điểm rất thiết yếu đối với sức khỏe lâu dài của tổ chức — và do đó tạo nên sự khác biệt giữa tổ chức này với các tổ chức khác — đó là cách những con người liên quan phản ứng trước một emergency (tình huống khẩn cấp). Rất ít người trong chúng ta phản ứng tốt một cách tự nhiên khi đối mặt với emergency. Một phản ứng đúng đắn đòi hỏi sự chuẩn bị cùng với việc huấn luyện thực hành định kỳ, sát với thực tế. Việc thiết lập và duy trì các quy trình huấn luyện và kiểm thử (testing) kỹ lưỡng đòi hỏi sự ủng hộ từ ban lãnh đạo (board) và bộ phận quản lý (management), bên cạnh sự chú tâm cẩn thận của nhân viên. Tất cả những yếu tố này đều thiết yếu trong việc nuôi dưỡng một môi trường mà ở đó các nhóm (team) có thể bỏ ra tiền bạc, thời gian, công sức, và thậm chí có thể cả thời gian uptime (thời gian hệ thống hoạt động bình thường), để đảm bảo rằng hệ thống, quy trình và con người phản ứng một cách hiệu quả trong tình huống emergency.

Lưu ý rằng chương về văn hóa postmortem (báo cáo phân tích sự cố sau khi nó xảy ra) sẽ bàn cụ thể về cách viết postmortem, nhằm đảm bảo rằng những incident (sự cố) đòi hỏi emergency response (ứng phó khẩn cấp) cũng đồng thời trở thành một cơ hội học hỏi (xem Chương 15). Chương này cung cấp những ví dụ cụ thể hơn về các incident như vậy.

> _**Giải thích:** Hãy hình dung emergency response giống như đội cứu hỏa của một thành phố. Việc dập được đám cháy đã quan trọng, nhưng điều khiến thành phố ngày càng an toàn hơn theo thời gian là sau mỗi vụ cháy, đội cứu hỏa ngồi lại phân tích vì sao cháy, cháy lan thế nào, lần sau làm gì để ngăn — đó chính là tinh thần postmortem trong SRE._

## Phải làm gì khi hệ thống hỏng (What to Do When Systems Break)

Trước hết, đừng hoảng loạn! Bạn không đơn độc, và bầu trời cũng chưa sụp xuống đâu. Bạn là một người chuyên nghiệp và đã được huấn luyện để xử lý loại tình huống này. Thông thường, không có ai gặp nguy hiểm về thân thể cả — chỉ những electron (điện tử) tội nghiệp kia là đang lâm nguy thôi. Trong trường hợp tệ nhất, thì cũng chỉ là một nửa Internet bị down (ngừng hoạt động). Vậy nên hãy hít một hơi thật sâu… rồi tiếp tục công việc.

Nếu bạn cảm thấy bị quá tải, hãy kéo thêm người vào. Đôi khi thậm chí có thể cần phải page (gửi tín hiệu gọi khẩn) cho toàn bộ công ty. Nếu công ty của bạn có một quy trình incident response (ứng phó sự cố) (xem Chương 14), hãy chắc chắn rằng bạn nắm rõ nó và tuân theo quy trình đó.

> _**Giải thích:** "Page" ở đây bắt nguồn từ thời dùng máy nhắn tin (pager) — nay là tín hiệu báo động tự động gọi đúng người on-call dậy xử lý sự cố, kể cả lúc 3 giờ sáng. "Page toàn công ty" nghĩa là báo động toàn diện cho mọi người, ngụ ý sự cố đang ở mức nghiêm trọng tới mức cần tất cả cùng vào cuộc._

## Emergency do kiểm thử gây ra (Test-Induced Emergency)

Google đã áp dụng một cách tiếp cận chủ động (proactive) đối với việc kiểm thử thảm họa và tình huống khẩn cấp (disaster and emergency testing) (xem [Kri12]). Các SRE chủ động phá hỏng (break) hệ thống của chính mình, quan sát xem chúng hỏng ra sao, rồi thực hiện các thay đổi để cải thiện độ tin cậy (reliability) và ngăn không cho các sự cố lặp lại. Hầu hết thời gian, những lần phá hỏng có kiểm soát (controlled failures) này diễn ra đúng như kế hoạch, và hệ thống mục tiêu cùng các hệ thống phụ thuộc (dependent systems) đều hành xử gần đúng như những gì ta dự đoán. Ta phát hiện ra một vài điểm yếu hoặc những dependency (sự phụ thuộc) còn ẩn giấu, rồi ghi lại các hành động cần làm tiếp theo (follow-up actions) để khắc phục những khiếm khuyết phát hiện được. Tuy nhiên, đôi khi giả định của ta và kết quả thực tế lại cách xa nhau một trời một vực.

Dưới đây là một ví dụ về một bài test (kiểm thử) đã khai quật ra hàng loạt dependency ngoài dự kiến.

### Chi tiết (Details)

Chúng tôi muốn moi ra (flush out) những hidden dependency (sự phụ thuộc ẩn) lên một test database (cơ sở dữ liệu dùng cho kiểm thử) nằm trong một trong những hệ MySQL phân tán (distributed) lớn hơn của mình. Kế hoạch là chặn toàn bộ quyền truy cập vào đúng một database trong số một trăm database. Không một ai lường trước được những kết quả sắp sửa diễn ra.

### Phản ứng (Response)

Chỉ trong vòng vài phút sau khi bắt đầu bài test, hàng loạt dịch vụ phụ thuộc (dependent services) báo cáo rằng cả người dùng bên ngoài (external) lẫn người dùng nội bộ (internal) đều không thể truy cập vào các hệ thống trọng yếu. Một số hệ thống thì lúc truy cập được lúc không, hoặc chỉ truy cập được một phần.

Cho rằng bài test chính là thủ phạm, SRE lập tức hủy bỏ (abort) bài tập này. Chúng tôi đã thử roll back (hoàn tác) thay đổi về quyền truy cập (permissions), nhưng không thành công. Thay vì hoảng loạn, chúng tôi lập tức cùng nhau động não tìm cách khôi phục lại quyền truy cập đúng đắn. Sử dụng một phương pháp đã được kiểm thử từ trước, chúng tôi khôi phục permissions cho các replica (bản sao) và các failover (hệ thống dự phòng chuyển đổi khi sự cố). Song song với đó, chúng tôi liên hệ với những lập trình viên (developer) chủ chốt để sửa lại khiếm khuyết nằm ở lớp thư viện ứng dụng database (database application layer library).

Trong vòng một giờ kể từ quyết định ban đầu, toàn bộ quyền truy cập đã được khôi phục hoàn toàn, và tất cả dịch vụ một lần nữa có thể kết nối được. Phạm vi ảnh hưởng rộng lớn của bài test này đã thúc đẩy một bản sửa lỗi nhanh chóng và kỹ lưỡng cho các thư viện, cùng với một kế hoạch kiểm thử lại định kỳ (periodic retesting) để ngăn một khiếm khuyết nghiêm trọng như vậy tái diễn.

### Những điều rút ra (Findings)

#### Những gì đã diễn ra tốt (What went well)

Các dịch vụ phụ thuộc bị ảnh hưởng bởi incident đã lập tức escalate (chuyển cấp / báo lên cấp cao hơn) các vấn đề trong nội bộ công ty. Chúng tôi đã giả định, một cách chính xác, rằng thí nghiệm có kiểm soát (controlled experiment) của mình đã vượt khỏi tầm kiểm soát và lập tức hủy bỏ bài test.

Chúng tôi đã khôi phục được hoàn toàn permissions trong vòng một giờ kể từ báo cáo đầu tiên, và đến thời điểm đó các hệ thống bắt đầu hành xử bình thường trở lại. Một số team đã chọn cách tiếp cận khác và cấu hình lại (reconfigure) hệ thống của họ để né tránh test database. Những nỗ lực song song này đã góp phần khôi phục dịch vụ nhanh nhất có thể.

Các hành động cần làm tiếp theo (follow-up action items) đã được giải quyết nhanh chóng và kỹ lưỡng nhằm tránh một outage (gián đoạn dịch vụ) tương tự, và chúng tôi đã thiết lập việc kiểm thử định kỳ để đảm bảo những khiếm khuyết tương tự không tái diễn.

#### Những gì chúng tôi học được (What we learned)

Mặc dù bài test này đã được rà soát kỹ lưỡng và được cho là đã giới hạn phạm vi (scope) tốt, thực tế lại cho thấy chúng tôi đã hiểu chưa đầy đủ về sự tương tác cụ thể giữa các hệ thống phụ thuộc này.

Chúng tôi đã không tuân theo quy trình incident response — quy trình này mới chỉ được đưa vào áp dụng vài tuần trước đó và chưa được phổ biến đầy đủ. Quy trình này lẽ ra đã đảm bảo rằng mọi dịch vụ và khách hàng đều được biết về outage. Để tránh những kịch bản tương tự trong tương lai, SRE liên tục tinh chỉnh và kiểm thử các công cụ cũng như quy trình incident response của mình, bên cạnh việc đảm bảo rằng mọi cập nhật đối với quy trình quản lý sự cố (incident management) đều được truyền đạt rõ ràng tới tất cả các bên liên quan.

Vì chúng tôi đã không kiểm thử các quy trình rollback của mình trong một môi trường test, nên các quy trình này còn thiếu sót, và điều đó đã kéo dài thêm outage. Giờ đây, chúng tôi yêu cầu phải kiểm thử kỹ lưỡng các quy trình rollback trước khi tiến hành những bài test quy mô lớn như vậy.

> _**Giải thích:** Bài học cốt lõi ở đây: ngay cả "nút thoát hiểm" (rollback) cũng phải được tập dượt trước. Giống như bình chữa cháy treo trên tường — nếu chưa bao giờ thử bóp thử, đến lúc cháy thật mới phát hiện nó hỏng thì đã quá muộn._

## Emergency do thay đổi gây ra (Change-Induced Emergency)

Như bạn có thể hình dung, Google có rất nhiều configuration (cấu hình) — những configuration phức tạp — và chúng tôi liên tục thực hiện các thay đổi đối với đống cấu hình đó. Để tránh làm hỏng hệ thống ngay tức thì, chúng tôi thực hiện vô số bài test trên các thay đổi cấu hình (configuration changes) nhằm đảm bảo chúng không dẫn đến những hành vi ngoài dự kiến và không mong muốn. Tuy nhiên, quy mô và độ phức tạp của hạ tầng (infrastructure) Google khiến việc lường trước mọi dependency hay mọi tương tác trở thành điều bất khả thi; đôi khi các thay đổi cấu hình không diễn ra hoàn toàn đúng theo kế hoạch.

Dưới đây là một ví dụ như vậy.

### Chi tiết (Details)

Một thay đổi cấu hình đối với phần hạ tầng giúp bảo vệ các dịch vụ của chúng tôi khỏi bị lạm dụng (abuse) đã được push (đẩy / triển khai) ra toàn cầu vào một ngày thứ Sáu. Phần hạ tầng này tương tác với về cơ bản là toàn bộ các hệ thống hướng ra bên ngoài (externally facing) của chúng tôi, và thay đổi đó đã kích hoạt một lỗi crash-loop (vòng lặp sập liên tục) trong các hệ thống ấy, khiến cho toàn bộ fleet (đội/cụm máy chủ) bắt đầu rơi vào crash-loop gần như cùng một lúc. Bởi vì hạ tầng nội bộ của Google cũng phụ thuộc vào chính các dịch vụ của mình, nên nhiều ứng dụng nội bộ cũng đột nhiên trở nên không khả dụng (unavailable).

> _**Giải thích:** "Crash-loop" là tình trạng một tiến trình khởi động lên, sập ngay, rồi tự khởi động lại, lại sập… cứ lặp đi lặp lại vô tận. Giống như một chiếc xe cứ đề máy là chết máy ngay, đề lại chết lại, không bao giờ chạy được thực sự._

### Phản ứng (Response)

Chỉ trong vài giây, các cảnh báo từ hệ thống monitoring (giám sát) bắt đầu kích hoạt, cho biết một số site (trang/dịch vụ) đã bị down. Một vài kỹ sư on-call (kỹ sư trực để xử lý sự cố) cùng lúc gặp phải thứ mà họ tưởng là sự cố của mạng nội bộ doanh nghiệp (corporate network), nên đã di chuyển sang những căn phòng an ninh chuyên dụng (panic room — phòng ứng phó khẩn cấp) có đường truy cập dự phòng vào môi trường production (môi trường vận hành thật). Họ được hỗ trợ thêm bởi những kỹ sư khác cũng đang vật lộn với việc truy cập mạng nội bộ.

Trong vòng năm phút kể từ lần push cấu hình đầu tiên đó, vị kỹ sư chịu trách nhiệm cho lần push này — lúc đó đã biết về sự cố mạng nội bộ nhưng vẫn chưa hay biết về quy mô gián đoạn rộng lớn hơn — đã push một thay đổi cấu hình khác để roll back lại thay đổi đầu tiên. Đến thời điểm này, các dịch vụ bắt đầu hồi phục.

Trong vòng 10 phút kể từ lần push đầu tiên, các kỹ sư on-call đã tuyên bố (declare) đây là một incident và tiến hành tuân theo các quy trình nội bộ về incident response. Họ bắt đầu thông báo cho phần còn lại của công ty về tình hình. Vị kỹ sư phụ trách push đã thông báo với các kỹ sư on-call rằng outage này nhiều khả năng là do thay đổi vừa được push ra rồi sau đó đã được roll back. Tuy vậy, một số dịch vụ vẫn gặp phải những lỗi (bug) hoặc cấu hình sai (misconfiguration) không liên quan trực tiếp, nhưng lại bị kích hoạt bởi sự kiện ban đầu, và đã không hồi phục hoàn toàn trong tối đa một giờ đồng hồ.

### Những điều rút ra (Findings)

#### Những gì đã diễn ra tốt (What went well)

Có một số yếu tố đã phát huy tác dụng và ngăn không cho incident này biến thành một outage kéo dài đối với nhiều hệ thống nội bộ của Google.

Trước hết, hệ thống monitoring đã gần như ngay lập tức phát hiện và cảnh báo cho chúng tôi về vấn đề. Tuy nhiên, cần lưu ý rằng trong trường hợp này, hệ thống monitoring của chúng tôi vận hành chưa thật lý tưởng: các cảnh báo (alert) cứ kích hoạt lặp đi lặp lại liên tục, làm quá tải các kỹ sư on-call và spam (làm tràn ngập) cả các kênh liên lạc thông thường lẫn các kênh liên lạc khẩn cấp.

Một khi vấn đề đã được phát hiện, công tác incident management nhìn chung diễn ra tốt, và các thông tin cập nhật được truyền đạt thường xuyên cùng rõ ràng. Các hệ thống liên lạc ngoài luồng (out-of-band communications systems) của chúng tôi đã giữ cho mọi người luôn kết nối được với nhau, ngay cả khi một số software stack (chồng phần mềm) phức tạp hơn không còn dùng được. Trải nghiệm này nhắc nhở chúng tôi lý do vì sao SRE luôn duy trì các hệ thống dự phòng (backup) có độ tin cậy cao và ít tốn kém chi phí vận hành, những hệ thống mà chúng tôi sử dụng một cách thường xuyên.

> _**Giải thích:** "Out-of-band" (ngoài luồng) nghĩa là kênh liên lạc không đi qua chính hạ tầng đang gặp sự cố. Giống như khi điện thoại bàn của tòa nhà bị hỏng, bạn vẫn còn bộ đàm chạy pin riêng để gọi nhau — không phụ thuộc vào thứ vừa hỏng._

Ngoài các hệ thống liên lạc out-of-band này, Google còn có các công cụ dòng lệnh (command-line tools) và những phương thức truy cập thay thế (alternative access methods) cho phép chúng tôi thực hiện cập nhật và roll back các thay đổi ngay cả khi những giao diện (interface) khác không thể truy cập được. Những công cụ và phương thức truy cập này đã hoạt động tốt trong suốt outage, với một lưu ý là các kỹ sư cần phải thành thạo hơn với những công cụ này và phải kiểm thử chúng thường xuyên hơn.

Hạ tầng của Google còn cung cấp thêm một lớp bảo vệ nữa: hệ thống bị ảnh hưởng đã rate-limit (giới hạn tốc độ) tốc độ mà nó cung cấp các bản cập nhật đầy đủ cho các client (máy/dịch vụ khách) mới. Hành vi này có lẽ đã kìm hãm bớt (throttle) vòng crash-loop và ngăn được một outage hoàn toàn, cho phép các job (tác vụ) duy trì hoạt động đủ lâu để phục vụ được một vài request (yêu cầu) xen giữa những lần sập.

Cuối cùng, chúng tôi không nên bỏ qua yếu tố may mắn trong việc giải quyết nhanh chóng incident này: vị kỹ sư phụ trách push tình cờ đang theo dõi các kênh liên lạc thời gian thực (real-time communication channels) — một mức độ cẩn trọng tăng thêm vốn không phải là một phần thông thường của quy trình phát hành (release process). Vị kỹ sư push này nhận thấy một lượng lớn lời than phiền về việc truy cập mạng nội bộ ngay sau lần push, và đã roll back thay đổi gần như ngay lập tức. Nếu lần rollback chớp nhoáng này không diễn ra, outage có lẽ đã kéo dài lâu hơn đáng kể, và việc khắc phục sự cố (troubleshoot) trở nên khó khăn hơn rất nhiều.

#### Những gì chúng tôi học được (What we learned)

Một lần push trước đó của tính năng mới này đã trải qua một quy trình canary (triển khai thử nghiệm trên một phần nhỏ trước) kỹ lưỡng nhưng lại không kích hoạt cùng lỗi đó, bởi nó đã không "chạm" tới một từ khóa cấu hình (configuration keyword) cực kỳ hiếm gặp và đặc thù khi kết hợp với tính năng mới. Thay đổi cụ thể đã kích hoạt lỗi này lại không được xem là rủi ro, và do đó đã đi qua một quy trình canary kém nghiêm ngặt hơn. Khi thay đổi này được push ra toàn cầu, nó đã sử dụng tổ hợp từ khóa/tính năng chưa từng được kiểm thử, và chính tổ hợp đó đã kích hoạt sự cố.

> _**Giải thích:** "Canary" (chim hoàng yến) lấy ý từ chuyện thợ mỏ xưa mang chim hoàng yến xuống hầm — nếu có khí độc, chim chết trước, cảnh báo cho người rút lui. Trong triển khai phần mềm, "canary" nghĩa là tung thay đổi ra cho một nhóm nhỏ trước; nếu nhóm nhỏ "chết" (gặp lỗi), ta dừng lại trước khi làm sập toàn bộ. Bài học ở đây: vì đánh giá thay đổi là "ít rủi ro" nên người ta đã làm canary qua loa — và đúng cái tổ hợp hiếm gặp chưa được thử lại là thứ gây ra thảm họa._

Trớ trêu thay, những cải tiến cho việc canary và automation (tự động hóa) vốn đã được lên lịch để trở thành ưu tiên cao hơn trong quý kế tiếp. Incident này đã lập tức nâng độ ưu tiên của chúng lên và củng cố thêm nhu cầu phải canary một cách kỹ lưỡng, bất kể mức độ rủi ro được cảm nhận ra sao.

Như người ta có thể đoán trước, hệ thống alerting (cảnh báo) đã rất "ồn ào" trong suốt incident này, bởi vì về cơ bản mọi địa điểm (location) đều offline trong vài phút. Điều này đã làm gián đoạn công việc thực sự mà các kỹ sư on-call đang phải thực hiện, và khiến việc liên lạc giữa những người tham gia xử lý incident trở nên khó khăn hơn.

Google phụ thuộc vào chính các công cụ của mình. Phần lớn software stack mà chúng tôi dùng để khắc phục sự cố (troubleshooting) và liên lạc lại nằm phía sau những job đang bị crash-loop. Nếu outage này kéo dài thêm chút nữa, việc debug (gỡ lỗi) hẳn đã bị cản trở nghiêm trọng.

> _**Giải thích:** Đây là nghịch lý "tự cắn đuôi mình": công cụ dùng để chữa cháy lại chạy trên chính hệ thống đang cháy. Giống như chìa khóa mở phòng chứa bình chữa cháy lại bị khóa bên trong chính căn phòng đang bốc cháy đó._


## Sự cố do quy trình gây ra (Process-Induced Emergency)

Chúng tôi đã đổ vào một lượng đáng kể thời gian và công sức cho phần automation (tự động hóa) quản lý đội máy (fleet) của mình. Thật đáng kinh ngạc là người ta có thể khởi động, dừng, hay tái cấu hình bao nhiêu job (tác vụ) trên khắp đội máy chỉ với rất ít nỗ lực. Đôi khi, sự hiệu quả của automation có thể hơi đáng sợ khi mọi thứ không diễn ra đúng theo kế hoạch.

Đây là một ví dụ cho thấy việc làm nhanh đôi khi không phải là điều tốt.

### Chi tiết (Details)

Trong quá trình kiểm thử automation định kỳ, hai yêu cầu turndown (đóng/gỡ bỏ dịch vụ) liên tiếp cho cùng một cụm máy chủ sắp được ngừng hoạt động (decommissioned) đã được gửi đi. Trong trường hợp của yêu cầu turndown thứ hai, một lỗi tinh vi trong automation đã gửi toàn bộ số máy trong tất cả các cụm cài đặt này trên phạm vi toàn cầu vào hàng đợi Diskerase, nơi ổ cứng của chúng được định sẵn sẽ bị xóa sạch; xem thêm chi tiết tại mục "Automation: Enabling Failure at Scale" (Automation: Cho phép thất bại ở quy mô lớn) ở trang 85.

### Phản ứng (Response)

Ngay sau khi yêu cầu turndown thứ hai được phát ra, các kỹ sư on-call (trực ca) nhận được một page (thông báo gọi khẩn) khi cụm máy chủ nhỏ đầu tiên bị đưa offline để ngừng hoạt động. Quá trình điều tra của họ xác định rằng các máy đã bị chuyển sang hàng đợi Diskerase, nên theo đúng quy trình thông thường, các kỹ sư on-call đã rút (drain) traffic (lưu lượng) khỏi địa điểm đó. Vì các máy ở địa điểm đó đã bị xóa sạch, chúng không thể đáp ứng các yêu cầu. Để tránh việc các yêu cầu đó bị thất bại hoàn toàn, các kỹ sư on-call đã rút traffic ra khỏi địa điểm đó. Traffic được chuyển hướng đến những địa điểm có thể đáp ứng yêu cầu một cách đúng đắn.

Chẳng mấy chốc, pager ở khắp nơi đều reo lên cho tất cả các cụm máy chủ tương tự trên khắp thế giới. Để đối phó, các kỹ sư on-call đã vô hiệu hóa toàn bộ automation của team nhằm ngăn ngừa thiệt hại lan rộng thêm. Ngay sau đó, họ dừng hoặc đóng băng các automation bổ sung cùng các tác vụ bảo trì production (môi trường vận hành thực tế).

Trong vòng một giờ, toàn bộ traffic đã được chuyển hướng sang các địa điểm khác. Mặc dù người dùng có thể đã trải qua độ trễ (latency) tăng cao, nhưng các yêu cầu của họ vẫn được đáp ứng. Outage (sự cố gián đoạn) chính thức kết thúc.

Giờ đây phần khó khăn mới bắt đầu: phục hồi (recovery). Một số network link (đường truyền mạng) báo cáo tình trạng tắc nghẽn nặng, nên các kỹ sư mạng đã triển khai các biện pháp mitigation (giảm thiểu) khi các điểm nghẽn lộ diện. Một cụm máy chủ ở một địa điểm như vậy được chọn làm cụm đầu tiên trong số nhiều cụm sẽ hồi sinh từ đống tro tàn. Trong vòng ba giờ kể từ outage ban đầu, và nhờ sự kiên trì của một số kỹ sư, cụm cài đặt này đã được xây dựng lại và đưa trở lại trực tuyến, vui vẻ tiếp nhận các yêu cầu của người dùng một lần nữa.

Các team ở Mỹ bàn giao cho các đồng nghiệp ở châu Âu, và SRE đã vạch ra một kế hoạch để ưu tiên việc cài đặt lại bằng một quy trình thủ công nhưng đã được tinh giản. Team được chia thành ba phần, mỗi phần chịu trách nhiệm cho một bước trong quy trình cài đặt lại thủ công. Trong vòng ba ngày, phần lớn năng lực (capacity) đã trở lại trực tuyến, còn những trường hợp lẻ tẻ còn sót lại sẽ được phục hồi trong một hoặc hai tháng tiếp theo.

### Những phát hiện (Findings)

#### Những điều diễn ra tốt đẹp (What went well)

Reverse proxy (proxy ngược) trong các cụm máy chủ lớn được quản lý rất khác so với reverse proxy trong các cụm cài đặt nhỏ này, nên các cụm cài đặt lớn không bị ảnh hưởng. Các kỹ sư on-call đã có thể nhanh chóng chuyển traffic từ các cụm cài đặt nhỏ sang các cụm cài đặt lớn. Theo thiết kế, các cụm cài đặt lớn này có thể xử lý toàn bộ tải mà không gặp khó khăn gì. Tuy nhiên, một số network link trở nên tắc nghẽn, và do đó đòi hỏi các kỹ sư mạng phải phát triển các giải pháp tạm thời (workaround). Nhằm giảm tác động lên người dùng cuối, các kỹ sư on-call đã đặt việc xử lý các mạng tắc nghẽn làm ưu tiên cao nhất.

Quy trình turndown cho các cụm cài đặt nhỏ hoạt động hiệu quả và trơn tru. Từ đầu đến cuối, mất chưa đầy một giờ để turndown thành công và xóa sạch một cách an toàn một lượng lớn các cụm cài đặt này.

Mặc dù automation turndown đã nhanh chóng phá bỏ phần monitoring (giám sát) cho các cụm cài đặt nhỏ, các kỹ sư on-call vẫn có thể nhanh chóng hoàn nguyên (revert) những thay đổi monitoring đó. Việc này giúp họ đánh giá được mức độ thiệt hại.

Các kỹ sư đã nhanh chóng tuân theo các giao thức incident response (ứng phó sự cố), vốn đã trưởng thành đáng kể trong năm kể từ outage đầu tiên được mô tả trong chương này. Sự giao tiếp và phối hợp xuyên suốt toàn công ty và giữa các team thật xuất sắc — một minh chứng thực sự cho chương trình incident management (quản lý sự cố) và công tác đào tạo. Tất cả mọi người trong các team liên quan đều chung tay góp sức, đem hết kinh nghiệm dày dạn của mình ra phục vụ.

#### Những điều chúng tôi học được (What we learned)

Root cause (nguyên nhân gốc rễ) là máy chủ automation turndown đã thiếu các bước kiểm tra hợp lý (sanity check) đối với những lệnh mà nó gửi đi. Khi máy chủ chạy lại để đáp ứng yêu cầu turndown đầu tiên đã thất bại, nó nhận được một phản hồi rỗng cho rack máy (machine rack). Thay vì lọc bỏ phản hồi đó, nó lại chuyển bộ lọc rỗng (empty filter) sang machine database (cơ sở dữ liệu máy), bảo machine database hãy Diskerase tất cả các máy có liên quan. Đúng vậy, đôi khi số không quả thực có nghĩa là tất cả. Machine database tuân lệnh, nên quy trình turndown bắt đầu nghiền nát các máy nhanh hết mức có thể.

Việc cài đặt lại máy diễn ra chậm chạp và không đáng tin cậy. Hành vi này phần lớn là do việc sử dụng giao thức Trivial File Transfer Protocol (TFTP) ở mức Quality of Service (QoS — chất lượng dịch vụ) thấp nhất từ các địa điểm xa. BIOS của mỗi máy trong hệ thống xử lý các lỗi này rất kém.¹ Tùy thuộc vào các network card (card mạng) liên quan, BIOS hoặc bị treo (halt) hoặc rơi vào một vòng lặp reboot liên tục. Chúng thất bại trong việc truyền các tệp boot ở mỗi chu kỳ và càng làm cho các trình cài đặt (installer) thêm quá tải. Các kỹ sư on-call đã có thể khắc phục những vấn đề cài đặt lại này bằng cách phân loại lại traffic cài đặt ở mức ưu tiên cao hơn một chút và dùng automation để khởi động lại bất kỳ máy nào bị kẹt.

Hạ tầng cài đặt lại máy không thể xử lý việc thiết lập đồng thời hàng nghìn máy. Sự bất lực này một phần là do một regression (sự thoái lui — lỗi hồi quy do thay đổi làm hỏng tính năng vốn đang chạy tốt) ngăn hạ tầng chạy quá hai tác vụ thiết lập trên mỗi máy worker (máy thợ). Regression này cũng dùng cấu hình QoS không phù hợp để truyền tệp và có các timeout (thời gian chờ) được điều chỉnh kém. Nó buộc phải cài đặt lại kernel (nhân hệ điều hành), kể cả trên những máy vẫn còn kernel đúng và chưa hề bị Diskerase. Để khắc phục tình huống này, các kỹ sư on-call đã escalate (chuyển lên cấp/bộ phận cao hơn) tới các bên chịu trách nhiệm về hạ tầng này, những người đã có thể nhanh chóng tinh chỉnh lại nó để hỗ trợ tải bất thường này.

## Mọi vấn đề đều có giải pháp (All Problems Have Solutions)

Thời gian và kinh nghiệm đã cho thấy rằng các hệ thống không chỉ sẽ hỏng, mà còn hỏng theo những cách mà trước đó người ta không bao giờ có thể tưởng tượng nổi. Một trong những bài học lớn nhất mà Google đã rút ra là luôn tồn tại một giải pháp, ngay cả khi nó có thể không hiển nhiên, đặc biệt là với người đang có pager kêu inh ỏi. Nếu bạn không thể nghĩ ra giải pháp, hãy giăng lưới ra xa hơn. Hãy lôi kéo thêm nhiều đồng đội tham gia, tìm kiếm sự trợ giúp, làm bất cứ điều gì bạn phải làm, nhưng hãy làm thật nhanh. Ưu tiên cao nhất là giải quyết vấn đề trước mắt một cách nhanh chóng. Thông thường, người nắm giữ nhiều thông tin trạng thái (state) nhất chính là người mà hành động của họ bằng cách nào đó đã kích hoạt sự kiện này. Hãy tận dụng người đó.

Rất quan trọng, một khi sự cố đã được mitigate (giảm thiểu), đừng quên dành thời gian để dọn dẹp, viết lại báo cáo về incident, và để…

## Học từ quá khứ. Đừng lặp lại nó. (Learn from the Past. Don't Repeat It.)

### Lưu giữ lịch sử các outage (Keep a History of Outages)

Không có cách nào tốt hơn để học hỏi bằng việc ghi chép lại những gì đã hỏng trong quá khứ. Lịch sử là chuyện học hỏi từ sai lầm của mọi người. Hãy kỹ lưỡng, hãy trung thực, nhưng hơn hết, hãy đặt những câu hỏi khó. Hãy tìm kiếm những hành động cụ thể có thể ngăn một outage như vậy tái diễn, không chỉ về mặt chiến thuật, mà còn về mặt chiến lược. Hãy đảm bảo rằng mọi người trong công ty đều có thể học được những gì bạn đã học, bằng cách công bố và tổ chức (sắp xếp) các postmortem (báo cáo phân tích sau sự cố).

Hãy buộc bản thân và những người khác có trách nhiệm theo dõi thực hiện các hành động cụ thể được nêu chi tiết trong các postmortem này. Làm như vậy sẽ ngăn được một outage trong tương lai gần như giống hệt, và gây ra bởi gần như cùng những tác nhân kích hoạt, với một outage đã được ghi chép lại từ trước. Một khi bạn đã có một thành tích vững chắc về việc học hỏi từ các outage trong quá khứ, hãy xem bạn có thể làm gì để ngăn ngừa những outage trong tương lai.

### Hãy đặt những câu hỏi lớn, thậm chí khó xảy ra: Nếu như…? (Ask the Big, Even Improbable, Questions: What If…?)

Không có phép thử nào lớn hơn thực tế. Hãy tự đặt cho mình vài câu hỏi lớn, mở. Nếu như nguồn điện của tòa nhà mất…? Nếu như các rack thiết bị mạng đang ngập trong hai feet nước…? Nếu như datacenter (trung tâm dữ liệu) chính đột nhiên tối đen…? Nếu như có kẻ xâm phạm (compromise) web server của bạn…? Bạn sẽ làm gì? Bạn sẽ gọi cho ai? Ai sẽ là người chi tiền? Bạn có một kế hoạch không? Bạn có biết phải phản ứng thế nào không? Bạn có biết các hệ thống của mình sẽ phản ứng ra sao không? Bạn có thể giảm thiểu tác động nếu nó xảy ra ngay bây giờ không? Người ngồi cạnh bạn có làm được điều tương tự không?

### Khuyến khích kiểm thử chủ động (Encourage Proactive Testing)

Khi nói đến chuyện hỏng hóc, lý thuyết và thực tế là hai cõi rất khác nhau. Cho đến khi hệ thống của bạn thực sự hỏng, bạn chưa thực sự biết được hệ thống đó, các hệ thống phụ thuộc vào nó, hay người dùng của bạn sẽ phản ứng thế nào. Đừng dựa vào các giả định hay những thứ bạn không thể hoặc chưa kiểm thử. Bạn muốn một sự cố xảy ra vào lúc 2 giờ sáng thứ Bảy khi phần lớn công ty còn đang đi vắng trong một chuyến team-building (gắn kết đội nhóm) ngoài trời ở Rừng Đen — hay vào lúc bạn có những con người giỏi giang và sáng suốt nhất ở ngay bên cạnh, đang giám sát bài kiểm thử mà chính họ đã cặm cụi rà soát kỹ lưỡng trong những tuần trước đó?

## Kết luận (Conclusion)

Chúng tôi đã điểm qua ba trường hợp khác nhau mà các phần trong hệ thống của mình bị hỏng. Mặc dù cả ba sự cố đều được kích hoạt theo những cách khác nhau — một do một bài kiểm thử chủ động, một do thay đổi cấu hình, và một nữa do automation turndown — nhưng các phản ứng lại có chung nhiều đặc điểm. Những người ứng phó đã không hoảng loạn. Họ lôi kéo người khác tham gia khi thấy cần thiết. Những người ứng phó đã nghiên cứu và học hỏi từ các outage trước đó. Sau đó, họ xây dựng các hệ thống của mình để ứng phó tốt hơn với những loại outage ấy. Mỗi khi các chế độ hỏng hóc (failure mode) mới xuất hiện, những người ứng phó đều ghi chép lại những failure mode đó. Việc theo dõi tiếp nối này giúp các team khác học được cách troubleshoot (gỡ rối) tốt hơn và gia cố các hệ thống của họ chống lại những outage tương tự. Những người ứng phó đã chủ động kiểm thử các hệ thống của mình. Việc kiểm thử như vậy đảm bảo rằng những thay đổi thực sự khắc phục được các vấn đề cốt lõi, và phát hiện ra các điểm yếu khác trước khi chúng trở thành outage.

Và khi các hệ thống của chúng tôi tiến hóa, chu trình này vẫn tiếp diễn, với mỗi outage hay mỗi bài kiểm thử đều dẫn đến những cải tiến tăng dần (incremental) cho cả quy trình lẫn hệ thống. Mặc dù các case study (nghiên cứu tình huống) trong chương này là đặc thù của Google, nhưng cách tiếp cận ứng phó sự cố này, theo thời gian, có thể áp dụng cho bất kỳ tổ chức nào ở bất kỳ quy mô nào.

---

¹ BIOS: Basic Input/Output System (Hệ thống nhập/xuất cơ bản). BIOS là phần mềm được tích hợp sẵn trong máy tính để gửi các chỉ thị đơn giản đến phần cứng, cho phép nhập và xuất dữ liệu trước khi hệ điều hành được nạp.


