# Phần II — Execution (Thực thi)

---

# Chương 4 · Finite Time (Thời gian hữu hạn)

> Bản dịch tiếng Việt sách **"The Staff Engineer's Path"** (Tanya Reilly, O'Reilly 2022). Dịch **đầy đủ, không lược bỏ** (đã qua bước verify đối chiếu); giữ nguyên thuật ngữ ngành/chức danh tiếng Anh (staff engineer, IC, scope, on-call, social capital…), kèm giải thích _in nghiêng_ ở chỗ cần ngữ cảnh. Dùng cho mục đích học cá nhân.



Khi tôi còn mới vào nghề, tôi từng tự hỏi vì sao các đồng nghiệp senior (kỳ cựu) của mình lại có vẻ dè dặt đến thế trong việc cam kết làm một điều gì đó. Tôi sẽ chứng minh rằng một thứ nào đó đang là vấn đề, vậy mà, một cách khó hiểu, sếp tôi và các kỹ sư senior xung quanh lại không buông hết mọi việc để lao vào giải quyết vấn đề đó. Tại sao họ không thèm quan tâm?

Bây giờ, khi chính tôi là người đồng nghiệp senior ấy, tôi mới hiểu. Là một người senior, bạn có thể nhìn thấy vô số vấn đề: những kiến trúc (architecture) sẽ không scale (mở rộng) nổi, những quy trình làm lãng phí thời gian của tất cả mọi người, những cơ hội bị bỏ lỡ. Khi ai đó chỉ ra thêm một vấn đề nữa, bạn lại thêm nó vào danh sách.

Tin tốt là bạn khó mà hết việc để làm. Nhưng còn tin xấu? Bạn không thể làm hết tất cả. Dù bạn có thể muốn nhảy vào xử lý mọi vấn đề, bạn sẽ nhanh chóng học được rằng làm như vậy đơn giản là không bền vững.[^1] Bạn phải học cách chấp nhận việc đi ngang qua những thứ đang hỏng hóc hoặc chưa tối ưu (hoặc chỉ đơn giản là cực kỳ khó chịu) mà không làm gì cả.

## Làm Tất Cả Mọi Việc (Doing All the Things)

Trong chương này, chúng ta sẽ bàn về việc lựa chọn nên làm gì. Là một staff engineer, mỗi ngày bạn sẽ có những lựa chọn phải đưa ra: liệu bạn có nên tham gia một cuộc gọi xử lý sự cố (incident response call) hay không, bạn sẽ phản hồi thế nào trước một lời đề nghị làm mentor (người dẫn dắt), có nên nhận một dự án phụ (side project) nào đó hay không. Không phải mọi thứ đều có thể là vấn đề của bạn. Vậy thì cái gì nên là vấn đề của bạn?

Chúng ta đã xem xét opportunity cost (chi phí cơ hội) và việc chỉ nhận những công việc quan trọng đối với công ty, nhưng trong chương này tôi muốn bổ sung thêm một lớp nữa: cái gì là quan trọng đối với chính bạn. Việc chọn những dự án hỗ trợ cho sự phát triển, danh tiếng và hạnh phúc của bạn nghe có vẻ hơi ích kỷ trong ngắn hạn, nhưng nhu cầu của bạn là quan trọng, và bạn chính là người có động lực lớn nhất để chăm lo cho chúng.

Thời gian của bạn là nguồn lực hữu hạn rõ ràng nhất: mỗi tuần có đúng 168 giờ, và đó là tất cả những gì bạn có cho phần đời còn lại của mình. Chúng ta sẽ bắt đầu từ đó, rồi xem xét năm nguồn lực khác mà bạn cần quản lý: năng lượng (energy), chất lượng cuộc sống (quality of life), credibility (uy tín/độ đáng tin), social capital (vốn quan hệ/uy tín xã hội), và kỹ năng (skills). Năm nguồn lực này sẽ mang sức nặng khác nhau tùy theo giai đoạn sự nghiệp của bạn, những thành công gần đây của bạn, và những gì khác đang diễn ra trong cuộc sống của bạn. Chúng ta sẽ xem các dự án mới có thể tác động đến chúng ra sao và làm thế nào bạn có thể chủ động lựa chọn một "hình dạng" (shape) cam kết dự án phù hợp với mình.

Để khép lại chương này, tôi sẽ đi qua một vài ví dụ về những loại công việc mà bạn có thể cân nhắc bắt đầu, cân đo giá trị của chúng đối với công ty và đối với bạn. Chúng ta sẽ xem xét những cách bạn có thể khuếch đại các mặt tích cực, giảm bớt các mặt tiêu cực, hoặc đơn giản là nói không và quyết định không làm chúng.

Công việc thì vô hạn. Còn bạn thì chỉ có đúng một người. Hãy bắt đầu bằng việc nhìn vào tuần làm việc của bạn.

## Thời Gian (Time)

Mọi thứ bạn cam kết đều có một opportunity cost. Bằng việc chọn làm một việc, bạn ngầm chọn không làm một việc khác. Nếu bạn dùng năm phút giữa các cuộc họp để sửa một liên kết hỏng (dead link) trong tài liệu của mình, thì ngay lúc đó bạn đang chọn không trả lời một email hay không đi lấy một cốc nước. Nếu bạn đồng ý dành hai năm tới cho một dự án lớn, có sức ảnh hưởng này, thì bạn sẽ không còn rảnh cho cái dự án kia.[^2] Bất kể quy mô ra sao, quyết định đó đều có cái giá của nó.

Tôi vốn có xu hướng lạc quan về thời gian của mình. Quá lạc quan. Lúc nào cũng có những công việc quan trọng, thú vị đang chờ — và phản ứng mặc định của tôi là nói: "Tôi sẽ làm việc đó. Tôi sẽ nhét nó vào lịch bằng cách nào đó." Tôi đã phải nỗ lực để nhận thức được xu hướng này và để nhớ rằng mình có thời gian hữu hạn.

Thật là một thiết lập mặc định kỳ lạ khi lịch làm việc thường chỉ hiển thị các cuộc họp. Nếu bạn đang cố gắng làm công việc đòi hỏi tập trung (focused work), thì lịch trình đã hoạch định của bạn chỉ cho thấy những thứ làm gián đoạn công việc đó, chứ không cho thấy bản thân công việc. Fabianna Tassini, một executive coach (huấn luyện viên dành cho lãnh đạo cấp cao) của Confidantist, đã cho tôi lời khuyên hay nhất về việc quản lý khối lượng công việc: hãy đưa cả những việc-không-phải-họp vào lịch luôn. Và tôi không chỉ muốn nói đến những khối thời gian lớn kiểu "dành thời gian rảnh" để người khác có thể áy náy đặt lịch đè lên; ý tôi là những mục cụ thể, có chủ đích.[^3] Đó là một cách rất hiệu quả để hình dung xem cái gì sẽ được hoàn thành và vào lúc nào. Hãy xem Hình 4-1 để có một ví dụ.

_(Hình 4-1: Một ngày trong đời. Lịch hiển thị cả các cuộc họp lẫn công việc cần tập trung.)_

Việc đưa công việc của mình vào lịch nghĩa là tôi có thể thấy được liệu mình có thời gian cho một "nhiệm vụ phụ" (side quest) hay không. Tôi rất thích các side quest, nên việc bị đặt trước thực tế về cách tôi đã hoạch định thời gian của mình là điều hữu ích, để tôi tự hỏi: "Nếu mình bắt đầu việc này, thì mình đang không làm việc gì khác để bù lại?" Khi ai đó nhờ tôi review (xem xét, góp ý) tài liệu 20 trang của họ, tôi có thể thành thật nói cho họ biết khi nào (hoặc liệu) tôi sẽ có thời gian. Nếu nó quan trọng hơn một việc mà tôi đã lên lịch sẵn, tôi có thể dời việc kia ra và tạo khoảng trống. Nếu tôi nhận ra mình đã dời cùng một đầu việc nhiều lần, thì đó là một dấu hiệu cho thấy nó quan trọng đến mức nào. Phải chăng mình đang né tránh việc này? Liệu nó có thật sự... không quan trọng đến thế? Có lẽ mình có thể thôi cố gắng làm nó đi.

Lịch (calendar) thì tuyệt vời cho phạm vi vài ngày hoặc vài tuần, nhưng nếu chúng ta nhìn dài hạn hơn, ta cần một bức tranh tổng thể lớn hơn. Hình 4-2 cho thấy một bản phác (tôi sẽ gọi nó là biểu đồ thời gian — time graph) của một tháng hoặc một quý trước khi có bất kỳ dự án nào được đưa vào. Tôi đã khoanh ra một phần thời gian dành cho loại hoạt động vốn chỉ là "tiếng ồn nền" (background noise) của việc đi làm trong một môi trường doanh nghiệp: các cuộc họp toàn thể (all-hands meeting), đánh giá hiệu suất (performance review), v.v. Tùy vào doanh nghiệp, phần này có thể lớn hơn hoặc nhỏ hơn, nhưng nhiều khả năng là đã có một lượng thời gian nào đó của bạn bị "đặt chỗ" trước rồi.

_(Hình 4-2: Hình dung về thời gian hữu hạn của bạn.)_

Phần còn lại của biểu đồ thời gian đó cho thấy số giờ bạn có sẵn để làm công việc dự án, lập kế hoạch dài hạn, review code và tài liệu, xây dựng các mối quan hệ, cập nhật những gì đang diễn ra trong công ty và trong ngành, làm mentor, làm coach (huấn luyện), thúc đẩy các dự án đi đúng hướng, và học những công nghệ mới mà người ta sẽ kỳ vọng bạn phải có quan điểm về chúng. Và cả ăn trưa nữa. Mỗi lần bạn nhận một việc gì mới, bạn đang thêm một khối (block) vào biểu đồ đó. Có thể đó là một khối khổng lồ. Có thể đó là một chấm tí xíu. Dù sao đi nữa, nó vẫn chiếm chỗ.

### Bạn Thích Bận Rộn Đến Mức Nào? (How Busy Do You Like to Be?)

Công việc lãnh đạo (leadership work) có thể rất khó lường. Một cuộc khủng hoảng, một sự cố ngừng dịch vụ (outage), hay một đợt ra mắt (launch) đều có thể gây ra một đợt tăng vọt khối lượng công việc (load spike). Nếu một dự án cần nhiều trợ giúp hơn bạn dự đoán, bạn có thể thấy mình bị quá tải (oversubscribed). Vì vậy, khi lấp đầy lịch trình của mình, hãy nghĩ về mức độ biến động (volatile) mà khối lượng công việc sắp đến của bạn có thể có.

Nếu bạn phân bổ 100% thời gian của mình và một điều bất ngờ xảy ra, thì lựa chọn của bạn chỉ còn là bỏ bớt một việc gì đó hoặc làm việc vượt quá năng lực. Nếu nhiều việc trong số đó không gấp về thời gian (not time-sensitive), thì việc bỏ bớt có thể dễ dàng. Nhưng nếu bạn lấp đầy lịch trình của mình chỉ toàn những thứ quan trọng, thì khi bạn chạm tới giới hạn, theo định nghĩa, bạn đang phải bỏ bớt một thứ quan trọng. Còn nếu bạn quyết định không bỏ bất cứ thứ gì, thì cuộc sống công việc chắc chắn sẽ tràn sang những lĩnh vực khác của đời bạn, gây ra căng thẳng và kiệt sức.

Hãy biết rõ trong một tuần trung bình bạn muốn làm việc bao nhiêu giờ, bạn thấy thoải mái với việc tăng vọt lên đến mức bao nhiêu giờ, và đến điểm nào thì bạn sẽ không còn xử lý nổi khối lượng công việc và "gục ngã". Tôi biết có những người vận hành như "người A" được thể hiện trong Hình 4-3 và hoàn toàn bình thản khi một cuộc khủng hoảng hay một cơ hội khiến họ muốn bỏ thêm vài giờ làm việc. Tôi cũng biết những người khác làm việc như người C, lúc nào cũng ở ngay sát mức năng lực tối đa của mình và căng thẳng suốt cả ngày. Hãy cố gắng chừa lại ít nhất một chút khoảng đệm (buffer) nếu bạn có thể.

_(Hình 4-3: Lịch làm việc của bạn đầy đến mức nào? Nếu có việc gì đó phát sinh thêm, liệu bạn có xử lý được mà không "tan chảy" — sụp đổ — hay không?)_

### ProjectQueue.pop()?

Bạn đã có một locator map (bản đồ định vị) để cho bạn góc nhìn về cái gì là quan trọng, và một treasure map (bản đồ kho báu) để nhớ rằng bạn đang cố gắng đạt được điều gì. Sử dụng chúng, lẽ ra bạn phải có khả năng đánh giá tầm quan trọng của bất kỳ dự án nào. Như vậy, về mặt lý thuyết, liệu bạn có thể sắp xếp các dự án đang chờ, như trong Hình 4-4, và để mỗi kỹ sư liên tục lấy ra hạng mục tiếp theo từ đỉnh của một hàng đợi ưu tiên (priority queue) hay không?

> _**Giải thích:** Tiêu đề mục này, `ProjectQueue.pop()`, là một câu nói đùa kiểu lập trình viên. Trong lập trình, `queue.pop()` là thao tác lấy ra phần tử đầu tiên của một hàng đợi. Tác giả đang ngầm hỏi: liệu ta có thể đối xử với việc chọn dự án như một thuật toán máy móc — cứ "pop" lần lượt dự án ưu tiên cao nhất ra khỏi hàng đợi để làm — hay không? Phần tiếp theo sẽ chỉ ra rằng cách làm đó là quá ngây thơ._

_(Hình 4-4: Một danh sách công việc được sắp xếp theo độ ưu tiên. Nếu một buổi giới thiệu kéo dài năm phút bị xếp tắc nghẽn phía sau tất cả những dự án kia, thì những người đó sẽ còn lâu mới gặp được nhau.)_

Tôi nghĩ tất cả chúng ta đều thấy rằng làm vậy thì hơi ngớ ngẩn. Danh sách này trộn lẫn cả việc lớn lẫn việc nhỏ, và một số kỹ sư sẽ phù hợp với một số dự án hơn. Sẽ luôn có một sự cân bằng giữa việc chọn đúng cái-quan-trọng-nhất-tiếp-theo theo nghĩa nghiêm ngặt và việc chọn công việc phù hợp với bạn.

Vì vậy, phần tiếp theo này sẽ bàn về cách đánh giá xem một dự án phù hợp với nhu cầu của bạn đến mức nào. Lưu ý rằng phần này sẽ hơi "ích kỷ" một chút đấy! Bạn không nên dùng những bộ tiêu chí (rubric) này một cách tách biệt: nếu bạn đang nhìn vào một thứ mà bạn có thể muốn làm, tôi sẽ giả định rằng bạn đã suy nghĩ trước về việc liệu dự án đó có phải là công việc quan trọng, hữu ích, đúng thời điểm, khả thi và phù hợp với nhu cầu cũng như văn hóa của tổ chức của bạn hay không.

Nhưng bạn không phải là một bánh răng có thể thay thế tùy ý trong cỗ máy tổ chức này, và việc chăm lo cho nhu cầu của bản thân không hề mâu thuẫn với việc là một người biết làm việc nhóm (team player). Thực ra, nếu bạn tìm cách để các dự án của mình giữ cho bạn khỏe mạnh, hạnh phúc và liên tục xây dựng kỹ năng, thì bạn sẽ làm việc tốt hơn — và công ty cũng sẽ dễ giữ chân bạn hơn. Mọi người đều có lợi. Vậy nên hãy cùng bàn về nhu cầu của bạn.

[^1]: Thôi được, không nhanh đến thế đâu. Nó thật sự rất khó. Nhưng cuối cùng rồi bạn cũng học được.

[^2]: Trong chương này, tôi sẽ dùng từ "project" (dự án) một cách rất lỏng lẻo, để chỉ bất kỳ sáng kiến (initiative) hay tác vụ đứng độc lập nào, từ việc trả lời một câu hỏi của đồng nghiệp cho đến một nỗ lực khổng lồ trải dài qua nhiều tổ chức (cross-organizational) dự kiến kéo dài nhiều năm.

[^3]: Khi tôi viết những dòng này, lịch của tôi bao gồm: làm slide cho một cuộc họp all-hands sắp tới, đọc một bản thiết kế (design) mà chúng tôi sẽ thảo luận vào thứ Hai tới, theo dõi cho kịp một luồng tin nhắn (thread) Slack dài và nhiều sắc thái, và nhắn tin cho anh thợ đáng lẽ phải đến chống dột cho mái nhà tôi. Trước đây, có lẽ tôi đã cố nhét những việc này vào quanh các cuộc họp, nhưng cả bốn việc đó đều quan trọng hơn hầu hết các cuộc họp mà tôi có trong tuần này.



### Ràng Buộc Về Nguồn Lực (Resource Constraints)

Nếu bạn từng chơi trò chơi điện tử mô phỏng con người The Sims, hẳn bạn sẽ nhớ rằng mỗi con người mô phỏng nhỏ bé (một Sim!) đều có một dashboard (bảng điều khiển — xem Hình 4-5) hiển thị các mức độ về sự thoải mái, năng lượng, đời sống xã hội, v.v. Những thanh nhu cầu này tăng hoặc giảm trong các tình huống khác nhau, và một phần lớn của việc chơi game là giữ cho Sim của bạn luôn ở trạng thái tốt, cho họ những hoạt động để tăng mức "vui chơi", cho họ ngủ đủ để duy trì "năng lượng", v.v. Nếu một trong các nhu cầu thực sự rơi vào vùng đỏ, Sim của bạn sẽ rơi vào tâm trạng tồi tệ, và một số hoạt động đơn giản là không khả dụng với họ, kể cả những hoạt động mà lẽ ra họ sẽ được hưởng lợi.

> _**Giải thích:** The Sims là một dòng game mô phỏng cuộc sống rất nổi tiếng. Bạn điều khiển các nhân vật ảo (Sim) trong sinh hoạt thường ngày — ăn, ngủ, đi làm, kết bạn — và phải để mắt đến các thanh chỉ số nhu cầu của họ. Khi một thanh tụt xuống quá thấp (vùng đỏ), nhân vật trở nên cáu kỉnh và không chịu làm một số việc. Tác giả mượn hình ảnh này để nói về "các thanh chỉ số" nguồn lực của chính bạn._

_(Hình 4-5: Bảng nhu cầu (needs panel) trong The Sims 4, bản quyền thuộc EA Games (nguồn: hình ảnh từ https://www.ign.com).)_

#### Dashboard Của Bạn (YOUR DASHBOARD)

Được rồi, có lẽ bạn không phải là người mô phỏng. Có lẽ bạn là một con người thật.[^4] Nhưng dù vậy, bạn có thể hình dung ra một dashboard nhỏ dành cho chính mình (Hình 4-6), hiển thị các mức độ hiện tại của những nhu cầu khác nhau không? Hãy tưởng tượng nó bao gồm năm nguồn lực: năng lượng (energy), sự tín nhiệm (credibility), chất lượng cuộc sống (quality of life), kỹ năng (skills), và social capital (vốn quan hệ/uy tín xã hội).[^5]

_(Hình 4-6: Một bảng nhu cầu (needs panel) cho việc nhận lấy các project.)_

Hãy cùng xem xét từng nhu cầu này và điều gì làm chúng tăng hay giảm.

#### Năng Lượng (Energy)

Về lý thuyết, nếu bạn có một giờ rảnh, bạn có thể chọn dùng nó theo bất kỳ cách nào bạn muốn. Trên thực tế, điều đó sẽ phụ thuộc vào việc bạn còn bao nhiêu năng lượng. Thật dễ để cạn kiệt thứ mà trong gia đình tôi gọi là smartbrain (não thông minh): năng lượng để tập trung vào một phần công việc và làm được điều gì đó hữu ích với nó. Một khi smartbrain đã cạn, làm bất cứ điều gì hữu ích cũng trở thành một cuộc vật lộn. Vào cuối một ngày dài đầy những cuộc họp, đôi khi tôi có một giờ rảnh mà tôi có thể dùng để đọc tài liệu, nhưng não tôi đã nhão nhoẹt: tôi có thể đọc hiểu được các con chữ, nhưng không đời nào tôi giữ lại được thông tin hay nhận ra bất kỳ sắc thái ngầm nào. Tôi sẽ phải tiêu tốn gấp năm lần ý chí để giữ mình ở lại trên tab đó và không trôi dạt sang đọc Twitter. Và nếu tôi cố viết, tôi sẽ không thể ghép các ý nghĩ lại với nhau: ngay cả việc trả lời một email cũng trở thành một thử thách không thể vượt qua. Có một rào cản gia nhập (barrier to entry): bạn phải có chừng này năng lượng thì mới có thể bắt đầu được công việc này.

Những người khác nhau được tiếp thêm năng lượng hoặc bị vắt kiệt bởi những thứ khác nhau. Tôi hoàn toàn bị bào mòn bởi các cuộc họp một-một (one-on-one), nhưng tôi có những người bạn lại sống dậy nhờ chúng. Tôi có thể code hoặc viết mà không có giới hạn nội tại rõ ràng nào một khi đã bắt đầu, nhưng sau khoảng một giờ đọc tài liệu hay debug, não tôi bắt đầu tắt ngúm và mắt tôi đờ đẫn. Hãy hiểu loại công việc nào là tốn kém đối với bạn, và loại công việc nào sẽ để lại cho bạn chút smartbrain vào cuối ngày.

Năng lượng của bạn sẽ bị ảnh hưởng bởi những yếu tố bên ngoài công việc. Nếu bạn có một đứa con nhỏ ngủ không yên, bạn sẽ bắt đầu ngày mới với ít năng lượng trong bình hơn. Nếu bạn đang chuyển đến một ngôi nhà mới, đang đối phó với bệnh tật, hay đang sống qua những tình huống căng thẳng kéo dài, những điều đó cũng sẽ gây tổn hại đến năng lượng của bạn.[^6] Rất ít người trong chúng ta có thể ngăn cách năng lượng của mình thành từng ngăn riêng biệt: khi bạn đi làm, bạn vẫn là chính con người đó.

#### Chất Lượng Cuộc Sống (Quality of Life)

Trong ngành công nghệ, hầu hết chúng ta đều ở vị trí vô cùng đặc quyền là được làm công việc mà mình yêu thích và tự chọn. Công việc có thể khó, nhưng nó kích thích trí tuệ, nó thường được trả lương cao, và nó thường không nguy hiểm. Chúng ta rất may mắn. Nhưng hoàn toàn có thể xảy ra chuyện tất cả những điều đó đều đúng mà công việc bạn đang làm vẫn khiến bạn vô cùng bất hạnh. Chắc chắn không phải toàn bộ chất lượng cuộc sống của bạn sẽ hay nên đến từ công việc; bạn thậm chí có thể bám trụ với một công việc mình không thích bởi vì nó là một bước tiến tới điều bạn muốn và bạn đang tối ưu cho hạnh phúc trong tương lai. (Xem Chương 9 để biết thêm về điều này.) Nhưng chúng ta dành phần lớn cuộc đời mình ở nơi làm việc, và việc muốn cảm thấy hài lòng về nó là điều hợp lý.

Nếu bạn thích loại công việc mình đang làm và những người mình đang làm cùng, điều đó sẽ là một cú hích cho chất lượng cuộc sống của bạn mỗi ngày. Nếu bạn chán nản hoặc đang làm việc với những người đối xử tệ với bạn, công việc của bạn có thể lại bào mòn dần hạnh phúc của bạn. Chất lượng cuộc sống của bạn cũng sẽ bị ảnh hưởng bởi các nguồn lực khác: nếu một project ngốn hết năng lượng của bạn, bạn có thể sẽ không còn sức làm những việc khác mình thích. Nếu nó nâng cao hình ảnh của bạn và khiến mọi người ngưỡng mộ bạn, sự công nhận đó có thể đem lại cảm giác dễ chịu. Bạn sẽ bị ảnh hưởng bởi việc bạn có tin vào hành trình mà tất cả mọi người đang cùng nhau dấn bước hay không: công nghệ thú vị nhất và những đồng nghiệp dễ chịu nhất cũng có thể không bù đắp được cho cảm giác rằng bạn đang gây hại cho thế giới. Và, dĩ nhiên, tiền bạc có thể tạo ra tác động to lớn đến chất lượng cuộc sống của bạn, cũng như của gia đình hay những người phụ thuộc vào bạn. Như một người tôi từng trò chuyện đã nói: "Làm việc cho một tập đoàn khổng lồ và kiếm được nhiều tiền nhất có thể không khiến cá nhân tôi hạnh phúc, nhưng nó sẽ cho phép tôi chi trả cho việc chăm sóc mẹ tôi lúc tuổi già, và đó có thể là điều tôi đặt cao hơn cả hạnh phúc cá nhân."

#### Sự Tín Nhiệm (Credibility)

Với tư cách là một staff engineer, bạn rất dễ trôi dạt lên những vấn đề ở tầm cao hơn (higher-altitude) và cảm thấy mình bớt "lăn lộn trong chiến hào" với công nghệ. Điều này về bản chất không phải là một điều xấu: có việc để làm ở mọi tầm cao (altitude). Nhưng nếu bạn rời xa hẳn các vấn đề kỹ thuật ở tầng thấp (low-level), các kỹ sư khác có thể mất lòng tin vào óc phán đoán kỹ thuật của bạn bởi vì họ xem bạn là người quá tách rời. Trong một số trường hợp, có lẽ họ đúng! Sự hiểu biết của bạn về điều gì là khả thi và điều gì là cách làm tốt (good practice) có thể trở nên lỗi thời.

Bạn có thể xây dựng credibility bằng cách giải quyết những vấn đề khó, thể hiện năng lực một cách rõ ràng (xem Chương 7), và liên tục cho thấy óc phán đoán kỹ thuật tốt. Khi tôi hỏi trên Twitter điều gì gây ra sự mất credibility, một trong những chủ đề lớn là chủ nghĩa tuyệt đối (absolutism): nếu bạn là người hâm mộ một công nghệ nào đó và cổ vũ cho nó trong mọi tình huống không trừ một ngoại lệ nào, người ta sẽ thôi tin rằng bạn biết mình đang nói về điều gì.

Credibility còn mở rộng đến cả kỹ năng của bạn với tư cách một người lãnh đạo. Nếu bạn lịch sự (kể cả với những người gây khó chịu), giao tiếp rõ ràng, và giữ được bình tĩnh trong những tình huống căng thẳng, người khác sẽ tin tưởng rằng bạn là người chín chắn (the adult in the room — người trưởng thành, biết giữ điềm tĩnh) trong phòng. Nếu bạn thô lỗ hoặc kịch tính thái quá, gửi những email là cả bức tường biệt ngữ không thể đọc nổi, hoặc bắt cả cuộc họp toàn thể (all-hands) phải chờ trong khi bạn đặt một câu hỏi lan man chỉ liên quan đến riêng mình, thì nó sẽ tạo hiệu ứng ngược lại.[^7] Bạn sẽ xây dựng được credibility với tư cách một người chuyên nghiệp mỗi khi bạn tiếp nhận một tình huống hỗn loạn và làm cho mọi người khác dễ hiểu nó hơn. Bạn sẽ đánh mất credibility khi bạn bị xem là góp phần vào sự hỗn loạn, hoặc khi một project diễn ra tồi tệ và bạn không làm tốt việc dẫn dắt vượt qua thất bại.

Credibility là một nguồn lực khác nơi thường có một rào cản gia nhập. Bạn sẽ không được trao một project hay một cơ hội khó nhằn trừ khi có ai đó tin rằng bạn có thể thành công với nó. Và bất kỳ thay đổi nào bạn đề xuất cũng sẽ được đón nhận nồng nhiệt hơn nếu người khác tin rằng bạn biết mình đang nói về điều gì.[^8] Như Carla Geisser nói trong bài viết "Impact for the Impatient" của bà: "Vấn đề Khổng Lồ Có Thể Là Không Giải Được sẽ trở nên dễ hơn sau khi bạn đã chứng minh được rằng mình có thể hoàn thành mọi việc."

Ở các cấp độ staff+, bạn thường cố gắng tìm sự cân bằng giữa việc nhìn thấy bức tranh toàn cảnh và việc chấp nhận những giải pháp cục bộ (local) mang tính thực dụng. Nếu các kỹ sư khác xem staff engineer như những người làm việc trong tháp ngà (ivory tower) và cổ vũ cho công việc không tạo cảm giác có giá trị, thì việc bạn ý thức được "điểm credibility" của mình và xác lập rằng bạn biết mình đang làm gì lại càng quan trọng hơn. Nhưng đây là một ranh giới mong manh: nếu bạn phớt lờ bức tranh toàn cảnh và các nhu cầu của doanh nghiệp, bạn sẽ đánh mất credibility với ban lãnh đạo của mình.

> _**Giải thích:** "Tháp ngà" (ivory tower) là hình ảnh ám chỉ những người ở vị trí cao, lý thuyết suông, tách biệt khỏi thực tế công việc hằng ngày — như một học giả ngồi trong tháp cao nhìn xuống mà không hiểu chuyện dưới mặt đất._

#### Social Capital (Vốn Quan Hệ / Uy Tín Xã Hội)

Trong khi credibility là việc người khác có nghĩ bạn đủ năng lực để làm bất cứ điều gì bạn đang cố làm hay không, thì social capital phản ánh việc họ có muốn giúp bạn làm điều đó hay không.[^9] Thuật ngữ này đến từ ngành xã hội học, nơi nó chỉ những mối liên kết giữa con người với con người.[^10] Tuy nhiên, trong ngôn ngữ kinh doanh, chúng ta thường nhìn nó như thế này: nếu ai đó nhờ bạn làm một việc bất tiện để giúp họ, bạn có nói đồng ý không? Điều đó có lẽ phụ thuộc vào việc họ đang được bạn quý mến đến mức nào. Họ có giúp bạn nhiều không, hay họ liên tục nhờ vả bạn mà chẳng cho lại điều gì? Lần cuối bạn giúp họ, cuối cùng bạn có hối tiếc không? Dù chúng ta có nói ra hay không, mỗi người đều có một "tài khoản ngân hàng" vốn liếng với từng người mà mình quen biết. Nếu một ai đó đã tích lũy được tín dụng với bạn, bạn sẽ có nhiều khả năng giúp họ một việc hoặc cho họ hưởng lợi của sự nghi ngờ (give them the benefit of the doubt — tin tưởng họ khi sự việc còn chưa rõ ràng). Social capital là sự pha trộn giữa lòng tin, tình bạn, và cái cảm giác mắc nợ ai đó một ân huệ, hoặc tin rằng họ sẽ nhớ là họ đang nợ bạn một ân huệ.

Social capital tích lũy theo thời gian, và bạn sẽ cần nhiều nó với một số người hơn so với những người khác. Nhìn chung, bạn sẽ muốn duy trì quan hệ tốt với những người trong chuỗi báo cáo (reporting chain) của mình và xây dựng một bề dày thành tích (track record) về việc giúp họ đạt được mục tiêu của họ. Nếu có một vấn đề mang tính sống còn với doanh nghiệp mà bạn từ chối giúp đỡ, hoặc bạn nhận một project quan trọng mà không hoàn thành nó, bạn sẽ đốt cháy thiện chí. Và nếu bạn luôn nhờ vả người khác mà không bao giờ đáp lại, bạn sẽ bắt đầu thấy khó khăn trong việc khiến người ta giúp mình.

Khi bạn dành thời gian với mọi người, có những cuộc trò chuyện tốt đẹp, làm việc cùng họ, giúp đỡ họ, tạo dựng các kết nối xã hội, và hỗ trợ lẫn nhau, thì thiện chí và social capital sẽ được bồi đắp ở cả hai phía. Việc hoàn thành các project cũng sẽ tích lũy vốn liếng. Nếu bạn đã bàn giao project giúp công ty thành công năm ngoái hoặc đã gỡ được cái nút thắt kiến trúc tưởng chừng bất khả thi vốn đang làm chậm tất cả mọi người, bạn sẽ có nhiều dư địa hơn rất nhiều cho lần tới khi bạn nhờ vả điều gì đó. Như Alexandre Dumas đã nói, không gì thành công bằng chính sự thành công.[^11]

Một khi bạn đã có social capital trong "ngân hàng", hãy tiêu nó một cách có chủ đích. Khi ngôi sao của bạn đang lên cao, bạn thường có thể qua mặt được để khởi xướng (charter) một sáng kiến mà người khác không thực sự tin tưởng, chỉ dựa trên niềm tin của họ vào bạn (hoặc mong muốn giữ cho bạn vui lòng). Hãy đầu tư social capital của bạn một cách khôn ngoan. Nếu bạn lãng phí cái "token một lời thỉnh cầu vô lý" của mình, bạn sẽ không lấy lại được nó.

[^4]: Nếu bạn là một AI tinh vi, thì dĩ nhiên bạn vẫn được chào đón ở đây. Cảm ơn bạn đã chọn cuốn sách này.

[^5]: Những hạng mục này còn lâu mới đầy đủ, nhưng chúng là một mô hình hữu ích để suy nghĩ về các project. Bạn còn muốn đặt thứ gì khác lên dashboard của mình?

[^6]: Tại thời điểm viết cuốn sách này, chúng ta đang bước sang năm thứ ba của đại dịch Covid và tôi chẳng biết một ai đang ở mức năng lượng tối đa cả.

[^7]: Nhiều khả năng ba con người này là một dạng cấu trúc vũ trụ nào đó cùng lúc hiện diện trong mọi tổ chức.

[^8]: Lưu ý rằng chúng ta đưa ra những giả định về năng lực của người khác, và thiên kiến ngầm (implicit bias) cũng góp phần khi chúng ta quyết định một người đáng tin đến mức nào. Nếu bạn được hưởng thêm credibility miễn phí nhờ nhóm nhân khẩu học của mình, hãy nghĩ xem liệu bạn có thể dùng món lợi đó để nâng đỡ những người khác vốn không có được nó hay không.

[^9]: Nếu bạn là người chơi RPG (game nhập vai), bạn có thể nghĩ về credibility như chỉ số WIS (Wisdom — trí tuệ/sự khôn ngoan) và social capital như chỉ số CHA (Charisma — sức hút).

[^10]: Hãy đọc Jane Jacobs và Pierre Bourdieu nếu bạn muốn tìm hiểu thêm.

[^11]: _(Câu nói gốc: "nothing succeeds like success" — ý nói thành công nối tiếp thành công; một khi đã thành công, mọi thứ về sau càng thuận lợi hơn.)_



### Kỹ Năng (Skills)

Tài nguyên kỹ năng (skills) hành xử hơi khác so với các tài nguyên còn lại, bởi vì nó luôn luôn suy giảm chậm rãi. Điều đó không có nghĩa là bạn đang quên những gì mình biết (mặc dù bạn sẽ mất đi sự thuần thục với những công nghệ hay kỹ thuật mà bạn không dùng đến trong thời gian dài); nó có nghĩa là bất kỳ bộ kỹ năng kỹ thuật nào cũng dần dần trở nên kém liên quan hơn và cuối cùng thì lỗi thời. Ngành của chúng ta vận động rất nhanh. Nếu bạn nhận những project chẳng dạy cho bạn điều gì (hoặc ít nhất là chẳng dạy gì liên quan đến các project hay vai trò mà bạn mong muốn), bạn sẽ không bắt kịp được tốc độ suy giảm đó.

> _**Giải thích:** Ý tác giả là kỹ năng kỹ thuật giống như một thùng nước có lỗ rò: nếu bạn không liên tục đổ thêm (học cái mới, làm cái mới), mực nước sẽ tự tụt xuống theo thời gian vì công nghệ thay đổi liên tục. Một người từng rất giỏi một framework cũ, sau vài năm không đụng tới, bộ kỹ năng đó vẫn còn nhưng đã ít giá trị trên thị trường._

[^11]: Thực ra ông ấy nói "Rien ne réussit comme le succès," nhưng ý nghĩa cũng vậy.

Trong suốt sự nghiệp của mình, bạn sẽ nâng cao thanh đo kỹ năng theo ba cách chính.

Cách thứ nhất là chủ đích bắt tay vào học một thứ gì đó: bạn tham gia một lớp học, mua một cuốn sách, hoặc nghịch ngợm với một project đồ chơi (toy project). Mặc dù kiểu học có cấu trúc này thường có thể diễn ra ngay tại nơi làm việc, bạn có thể chật vật tìm thời gian cho nó, và thấy nó tràn cả sang thời gian rảnh của mình.

Cách thứ hai là làm việc sát cánh với một người thực sự giỏi. Là người kém kỹ năng nhất trong một đội toàn ngôi sao sẽ dạy cho bạn nhiều hơn là làm người giỏi nhất trong một đội mà phần còn lại đều tầm thường. Khi bạn làm việc với những người giỏi, gần như không thể tránh khỏi việc chính bạn cũng trở nên giỏi hơn.

Cách thứ ba—và tôi nghĩ là cách phổ biến nhất—là học bằng cách làm (learning by doing). Bạn trở nên giỏi hơn ở thứ mà bạn dành thời gian cho nó. Nếu có một kỹ năng bạn muốn mài giũa, cách dễ nhất để luyện tập nó là nhận những project cần đến kỹ năng đó.

Thường có một thanh chắn (bar to entry) để bước vào các project và vai trò: bạn sẽ không có cơ hội nhận project trừ khi bạn có những kỹ năng phù hợp. Vậy nên, tùy thuộc vào việc bạn làm gì, bạn có thể đang gia tăng các kỹ năng liên quan của mình mỗi ngày, hoặc đang nhìn chúng từ từ xói mòn.

### E + 2S + …?

Khi bạn đang cân nhắc nhận một project, phương trình còn nhiều thứ hơn là chỉ chuyện công việc đó có quan trọng với công ty của bạn hay không. Bạn cũng cần để tâm đến bảng đo (dashboard) các nhu cầu của mình. Khi bạn nhìn vào cách mình lấp đầy biểu đồ thời gian, hãy chú ý xem bất kỳ project, nhiệm vụ, hay sáng kiến mới nào sẽ làm gì cho từng tài nguyên của bạn: năng lượng (energy), chất lượng cuộc sống (quality of life), credibility (uy tín chuyên môn), social capital (vốn quan hệ/uy tín xã hội), và kỹ năng. (Xem Hình 4-7 để thấy một ví dụ.)

Đáng tiếc là tôi không thể đưa cho bạn một công thức để cứ thế thay số vào: ở những thời điểm khác nhau bạn sẽ tối ưu cho những tài nguyên khác nhau, tùy thuộc vào mức hiện tại của từng tài nguyên và vào điều bạn đang hy vọng làm. Một số project sẽ nằm ngoài tầm với trừ khi bạn có một mức tối thiểu nào đó của vài tài nguyên này. Một số mục tiêu cuộc đời cũng vậy.

_(Hình 4-7: So sánh các project dựa trên tác động của chúng lên từng tài nguyên.)_

Không phải mọi project và nhiệm vụ bạn nhận đều phải lý tưởng, hay thậm chí là tốt cho bạn. Đôi khi bạn sẽ chọn một project tệ hại trên một trục nào đó vì nó là lựa chọn tốt vì một lý do khác. Có thể bạn chấp nhận một giai đoạn làm việc nhiều giờ hơn mức bạn muốn, bởi vì việc giúp đội của mình vượt qua khủng hoảng là quan trọng đối với bạn. Hoặc có thể bạn làm project quan trọng nhất đối với sếp của mình, với thỏa thuận ngầm rằng sau đó bạn sẽ dành thời gian để đào sâu (deep dive) vào một ý tưởng mà bạn đã ấp ủ. Đôi khi một project thậm chí sẽ tệ một cách khách quan đối với bạn mà bạn vẫn có lý do nào đó để làm nó. Nhưng về lâu về dài, bạn cần đảm bảo rằng các nhu cầu của mình đang được đáp ứng.

### Bin Packing (Bài Toán Xếp Thùng)

Vì các project có thể mang nhiều hình dạng và kích cỡ khác nhau, việc lấp đầy thời gian của bạn một cách hiệu quả là không hề dễ. Hình 4-8 cho thấy quyết định này có thể phức tạp đến mức nào. Thêm bất kỳ khối nào trong số này có thể đồng nghĩa với việc một khối khác, quan trọng hơn, sẽ không vừa chỗ. Và tất nhiên bạn còn có thêm độ phức tạp của việc giữ cho tất cả các tài nguyên ở trạng thái tốt.

_(Hình 4-8: Chọn project có cân nhắc đến các nhu cầu của bạn là một bài toán bin-packing khó nhằn.)_

Đó là một bài toán bin-packing (xếp thùng) đa chiều. Đây là một thứ nổi tiếng là khó tối ưu, vậy nên đừng suy nghĩ quá đà về nó, nhất là khi nhiệm vụ đang xét chỉ tốn một hai tiếng đồng hồ.[^12] Bất kỳ project nào cũng sẽ không bao giờ là thứ quyết định tất cả (be-all and end-all) đối với các điểm số trên dashboard của bạn. Nhưng project càng lớn, bạn càng nên dành nhiều thời gian suy nghĩ xem nó có phù hợp hay không.

> _**Giải thích:** Bin packing là bài toán kinh điển trong khoa học máy tính: cho một loạt món đồ với kích cỡ khác nhau, làm sao nhét chúng vào số thùng ít nhất mà không lãng phí chỗ trống. "Đa chiều" ở đây nghĩa là mỗi project không chỉ chiếm "thời gian" mà còn ảnh hưởng đến nhiều trục cùng lúc (năng lượng, credibility, kỹ năng…), nên việc xếp sao cho vừa khít tất cả các trục là cực kỳ rối._

### Chọn Project (Choosing Projects)

Các project và nhiệm vụ mới sẽ xuất hiện mỗi ngày. Nếu bạn luôn nói có, bạn khó lòng hoàn tất trọn vẹn được bất cứ thứ gì. Nếu bạn không bao giờ nói có, bạn sẽ bỏ lỡ những cơ hội lẽ ra đã tốt cho mình, và bạn sẽ trông như một kẻ lười nhác. Bạn có thể nhồi nhét được khá nhiều nhiệm vụ nhỏ vào một ngày, và thường thì bạn có hơn một project trên đĩa của mình cùng một lúc. Nhưng bao nhiêu thì là quá nhiều? Bạn quyết định bằng cách nào?

[^12]: Tôi ý thức được sự trớ trêu khi viết câu này sau khi rõ ràng đã suy nghĩ quá đà về nó suốt cả một chương.


## Đánh Giá Một Dự Án (EVALUATING A PROJECT)

Việc dấn thân vào một project (dự án) có thể mang nhiều hình hài khác nhau. Nhưng bạn sẽ dễ lên kế hoạch và đánh giá công việc của mình hơn nếu bạn rõ ràng về việc mình đang nhận lấy điều gì.

Hãy cùng xem xét một số nơi mà các project bắt nguồn, cùng với một vài đặc điểm của chúng.

### Bạn Được Mời Tham Gia (You're invited to join)

Một project cần một lead hoặc thêm một người đóng góp, và ai đó hỏi bạn. Project này đã đang được tiến hành rồi, nên nó có thể đã có sẵn đà (momentum), và bạn có lẽ sẽ không cần phải thuyết phục tổ chức của mình quan tâm đến nó. Và cảm giác được tìm đến thật dễ chịu! Nhưng project đó có thể không phải là thứ mà bạn cho là quan trọng nhất, hoặc không phải loại công việc bạn muốn làm ngay lúc này, và việc ai đó nghĩ bạn là người phù hợp với nó có thể đồng nghĩa với việc nó rất giống với công việc bạn đã từng làm trước đây, và không phải là một cơ hội để phát triển.

### Bạn Xin Tham Gia (You ask to join)

Nếu có một project mà bạn cho rằng sẽ là một cơ hội phát triển tuyệt vời, dạy bạn những kỹ năng bạn muốn, cho bạn làm việc với những người bạn thích, hoặc đơn giản là rất vui, bạn có thể đi xin tham gia nó. Với rất nhiều người, việc cứ thế hỏi xin hiển nhiên đến mức lời khuyên này có vẻ chẳng đáng nói. Tuy nhiên, một số người trong chúng ta lại thích ám chỉ rằng mình đang rảnh và chờ được mời. Nếu bạn từng làm vậy, thông báo vì lợi ích cộng đồng này là dành cho bạn: kể cả khi rõ ràng bạn là người phù hợp nhất, đừng chờ ai đó để ý đến. Hãy đi xin cái project mà bạn muốn.[^13] Mọi người sẽ đều vui hơn và bạn sẽ tăng cơ hội thực sự có được nó.

### Bạn Có Một Ý Tưởng (You have an idea)

Đôi khi cơ hội cho những project mới bất ngờ nhảy ra trước mắt bạn. Làm việc theo sáng kiến của riêng mình nhiều khả năng đồng nghĩa với việc bạn sẽ phải tìm cho ra ngôn từ và câu chuyện (narrative) để thuyết phục người khác quan tâm, đặc biệt nếu bạn muốn họ làm việc cùng bạn. Có thể sẽ rất bực bội khi thấy mình sa lầy vào việc luồn lách qua các cấu trúc tổ chức để tạo ra một project mới, xin headcount (định biên nhân sự), biện minh cho business case (lý do kinh doanh), và cho thấy kết quả, trong khi bạn chỉ muốn bắt tay vào thiết kế hoặc code. Nhưng một khi nó đã được khởi động, bạn được dẫn dắt một project theo đúng cách bạn muốn nó được dẫn dắt và có lẽ tạo ra tác động to lớn.

### Chuông Báo Cháy Reo Lên (The fire alarm goes off)

Có một project trễ hạn nghiêm trọng, một vụ suy giảm hiệu năng khổng lồ (performance regression), hoặc một sự cố đáng sợ — và bạn có thể ra tay cứu nguy. Một lần nữa, cảm giác được cần đến thật dễ chịu! Và việc nhập cuộc vào một cơn khủng hoảng có thể thư giãn đến lạ: mục tiêu thường rất rõ ràng và có một thiên hướng nghiêng về hành động thay vì đồng thuận và lập kế hoạch. Nhưng đó là một sự chuyển đổi đột ngột.

Nếu có một cơn khủng hoảng bất thần đòi hỏi tất cả mọi người xắn tay vào (hoặc đòi hỏi bạn xắn tay vào), bạn có thể đột ngột làm một việc khác trong một khoảng thời gian, rồi sau đó quay lại lịch trình project thường lệ của mình (như trong Hình 4-9). Đó là một cú chuyển ngữ cảnh (context switch) lớn. Nó có thể hơi gây sốc, và sau đó bạn có thể mất một khoảng thời gian để bắt nhịp trở lại với bất cứ việc gì bạn đang làm dở trước đó. Nhưng giúp một tay thường là điều đúng đắn nên làm. Tuy vậy, hãy nhớ rằng nếu bạn ứng phó khủng hoảng quá nhiều, bạn sẽ khó tìm được cơ hội phát triển, hoặc khó có được mấy câu chuyện (narrative) cho công việc của mình ngoài việc "Tôi đã nhảy vào bất kỳ đám cháy nào đang bùng lên lúc đó."

_(Hình 4-9: Bị kéo đi để giúp xử lý một cơn khủng hoảng.)_

### Bạn Đang Nhận Lấy Một Vấn Đề (You're claiming a problem)

Sau lần thứ năm bị một API cồng kềnh hay một cục technical debt (nợ kỹ thuật) nào đó làm chậm lại, bạn có thể thấy khó mà không nhảy vào lo liệu cho nó. Nếu phải xếp hạng tất cả những việc đang có, bạn có thể sẽ khó lòng khẳng định rằng bản vá này là việc ưu tiên cao nhất trong danh sách, nhưng nó cứ làm phiền bạn và bạn không muốn phớt lờ nó thêm nữa. Đã đến lúc làm một nhiệm vụ phụ (side quest) (xem Hình 4-10) để sửa nó!

_(Hình 4-10: Các nhiệm vụ phụ ngốn mất thời gian khỏi công việc mà bạn dự định làm.)_

Khi bạn đang bị chặn ở những công việc lớn hơn, giải quyết những vấn đề nhỏ, dễ làm có thể là một cách tuyệt vời để gây dựng lại đà. Bạn được sửa những vấn đề ngay trước mắt, và có lẽ nhận được rất nhiều lời khen (cùng với credibility (sự tín nhiệm) và social capital (vốn quan hệ/uy tín xã hội)!) từ đồng nghiệp. Cảm giác đó tuyệt vời. Nhưng quá nhiều loại công việc này có thể khiến bạn xa rời những project dài hạn.

### Bạn Được Mời Tham Gia Một Nỗ Lực Tự Phát Từ Dưới Lên (You're invited to join a grassroots effort)

Một lời mời mơ hồ hơn là việc tham gia vào một sáng kiến tự phát từ dưới lên (grassroots initiative) nào đó, chẳng hạn, một nhóm làm việc (working group) nhằm cải thiện hoạt động testing trên toàn công ty. Loại sáng kiến này không nằm trong OKR (Objectives and Key Results — mục tiêu và kết quả then chốt) của bất kỳ ai và có lẽ không phải thứ mà công ty đã đầu tư vào. Gia nhập một nhóm như vậy có thể là một cách để làm việc với những người thú vị và tạo ra tác động to lớn, hoặc có thể là một sự lãng phí thời gian khủng khiếp. Khó mà nói được bạn đang đi vào hướng nào trong hai hướng đó, nên hãy cẩn trọng. Các working group có thể hiệu quả nếu có sự ủng hộ từ tổ chức (organizational buy-in), một cam kết thời gian rõ ràng, các tiêu chí thoát (exit criteria), và một quy trình để ra quyết định. Nhưng nếu nó là một nhóm lớn gồm những người đã bị giao quá tải, thích nói nhưng không có quyền lực để thay đổi những thứ đang làm phiền họ, thì nó là một nhóm xã giao và sẽ chẳng có công việc nào diễn ra.

### Ai Đó Cần Phải… (Someone needs to…)

Đó có thể là các đầu việc cần làm (action items) ở cuối một cuộc họp, một yêu cầu bất ngờ từ một team khác, hoặc một vấn đề không ai lường trước: một số công việc không thuộc về ai cả, và bạn nên làm phần việc công bằng của mình. Nếu nó sẽ kéo theo những mức độ chính trị nội bộ (politicking), rườm rà tích tụ (cruft), hoặc tẻ nhạt kinh khủng, hãy cân nhắc nhận lấy nhiều hơn phần công bằng của mình: đôi khi việc là người kỳ cựu nhất xung quanh đồng nghĩa với việc bạn nên che chắn cho những đồng nghiệp ít kinh nghiệm hơn và nhận lấy phần việc bẩn thỉu nhất. Tình nguyện làm có thể gây dựng credibility và thiện chí (goodwill) với team của bạn, và mặc dù nó thường rất bực bội, có một sự thỏa mãn kỳ lạ khi đi đến cuối công việc và biết rằng nhờ có mình mà nó không còn là một mớ hỗn độn nữa. Nhưng cũng giống như việc nhảy vào các vấn đề, hãy đề phòng việc làm quá nhiều thứ này, đánh đổi bằng những kết quả khác mà mọi người đang trông đợi ở bạn.

### Bạn Chỉ Đang Xen Vào Việc Người Khác (You're just meddling)

Là một staff engineer, bạn có lẽ sẽ có ý kiến về cả đống thứ (như trong Hình 4-11) mà bạn không hề được mời đến giúp. Nếu bạn thấy một project đang đi theo hướng nguy hiểm, hoặc bạn có ý tưởng về cách làm cho nó tốt hơn, bạn có thể chen mình vào và trò chuyện đôi câu. Việc xen vào (meddling) có thể được hoan nghênh hết mực, hoặc hoàn toàn ngược lại. Hãy chắc chắn rằng bạn không "ném một quả bóng nước": tham gia vừa đủ lâu để gây ra hỗn loạn, rồi rút lui mà chẳng ở lại để chịu lấy hậu quả từ những thay đổi của mình.

> _**Giải thích:** "Ném một quả bóng nước" (lobbing a water balloon) là hình ảnh kiểu một đứa trẻ ném quả bóng nước vào đám đông rồi chạy mất: gây ra một mớ ướt át, hỗn loạn nhưng không phải gánh chịu hậu quả. Áp dụng vào công việc, đó là kiểu người nhảy vào dự án của người khác, phán xét hoặc lật tung mọi thứ lên, rồi biến mất khi đến lúc phải dọn dẹp và sống chung với những thay đổi mình vừa tạo ra._

_(Hình 4-11: Làm việc trên rất nhiều thứ nhỏ nhặt, thay đổi liên tục. Sẽ khó mà có được một câu chuyện (narrative) cho loại công việc này.)_

### Người Khác Không Nhất Thiết Là Đúng (Other People Aren't Necessarily Right)

> Một số người trong chúng ta để cho công việc-của-người-khác có mức ưu tiên thấp lấn át cả những việc ưu tiên cao nhất mà chúng ta đã định làm. Bạn có thể là một trong những người đó nếu bạn luôn buông công việc của chính mình để giúp xử lý kể cả một sự cố ngừng dịch vụ (outage) nhỏ nhặt, hoặc trả lời trên Slack trong vòng vài giây bất kể bạn đang làm gì khác.
>
> Đôi khi những sự gián đoạn thực sự quan trọng hơn việc bạn đang định làm. Nhưng hãy biết phân biệt. Hãy nhớ rằng người khác chỉ có quyền truy cập hạn chế vào bảng theo dõi tài nguyên (resource dashboard) của bạn. Trừ khi bạn cực kỳ may mắn, chỉ có bạn mới chăm lo được cho nguồn lực của chính mình.

[^13]: Được rồi, ở Chương 2 tôi đã nói về những tổ chức đã "kết tinh" (crystallized), nơi việc đòi một project tốt trước khi đến lượt mình sẽ bị nhìn với ánh mắt khó chịu. Nếu bạn đang ở trong một tổ chức như vậy, hãy tự mình quyết định xem đây có phải là lời khuyên tệ hại hay không. Tôi cũng ý thức được ở đây rằng động lực này sẽ chịu ảnh hưởng bởi văn hóa, vai trò giới (gender roles), và các yếu tố khác. Bài viết của Alex Eichler trên tờ Atlantic về văn hóa "hỏi xin" so với văn hóa "đoán ý" (ask versus guess cultures) là một bài đáng đọc. Dù vậy, trừ khi điều đó thực sự cảm thấy bất khả thi, hãy bày tỏ sự quan tâm của bạn với bất kỳ project nào bạn muốn. Cả bạn lẫn người đang đi tìm một lead đều sẽ thiệt thòi nếu họ không nhận ra rằng bạn quan tâm đến nó.

> _**Giải thích:** Văn hóa "hỏi xin" (ask culture) và "đoán ý" (guess culture) là hai cách ứng xử khác nhau: trong "ask culture", người ta thoải mái hỏi xin bất cứ điều gì và coi việc bị từ chối là chuyện bình thường; trong "guess culture", người ta chỉ hỏi khi gần như chắc chắn sẽ được đồng ý, và thay vào đó thường thả ám chỉ rồi chờ người khác chủ động mời — giống như cách nhiều người Việt ngại hỏi thẳng mà chỉ "nói bóng nói gió" rồi đợi đối phương tự hiểu._


## Bạn Đang Cam Kết Điều Gì? (WHAT ARE YOU SIGNING ON FOR?)

Khi bạn cân nhắc nhận một project (dự án) mới, một nhiệm vụ, một thỏa thuận mentoring (kèm cặp), một cuộc họp, v.v., hãy hiểu rõ hình dạng của nó và tự hỏi xem nó sẽ tác động thế nào đến thời gian của bạn, cả bây giờ lẫn về sau. Hãy thành thật với chính mình về việc bạn đang thêm gì vào lịch trình của mình và đang gửi gì cho Bạn-Trong-Tương-Lai (Future You). Một số project khởi đầu nhỏ nhưng rồi chạm tới một điểm uốn (chẳng hạn như lúc project được phê duyệt), sau đó bắt đầu ngốn nhiều thời gian hơn hẳn. Những project khác thì lại tốn nhiều thời gian ngay từ đầu rồi sau đó thưa dần. Nếu bạn biết về sau nó sẽ trở nên bận rộn (như trong Hình 4-12), liệu bạn có còn xoay xở được không?

_(Hình 4-12: Chia sẻ công sức của bạn giữa nhiều project. Project 1 tăng tốc dần theo thời gian.)_

Hãy thận trọng với cách bạn ước lượng thời gian. Ví dụ, nếu bạn đồng ý dự một cuộc họp một-tiếng mỗi tuần, thì liệu đó có thực sự chỉ là một tiếng, hay bạn sẽ phải chuẩn bị thêm và rời cuộc họp với một loạt việc-cần-làm (action items)?¹⁴ Nếu cuộc họp đó nằm giữa một khoảng trống bốn tiếng, liệu bạn có còn dùng được ba tiếng còn lại một cách hiệu quả không?

Một project trông có vẻ nhỏ thực ra có thể là một cam kết thời gian khổng lồ nếu bạn định gắn bó với nó trong thời gian dài. Hãy cân nhắc ranh giới và scope (phạm vi) phần tham gia của bạn. Nếu bạn nhận quyền sở hữu (ownership) một quy trình, liệu sau này bạn có thể bàn giao nó lại cho một team không? Nếu bạn chỉ tạm thời tham gia một project, hoặc giúp xử lý một cuộc khủng hoảng, nhưng không có ý định gắn bó lâu dài, thì hãy nói rõ rằng bạn chỉ tham gia phần đầu để làm sáng tỏ vấn đề (disambiguate) hoặc để giúp người lead khởi động. Tiêu chí thoát (exit criteria) đặc biệt quan trọng đối với những công việc rủi ro hoặc những việc mà bạn không chắc mình có nên làm hay không. Bạn có thể giảm rủi ro đó bằng cách đưa vào các điểm go/no-go (tiếp tục/dừng lại) chính thức hay các điểm retrospective (nhìn lại, rút kinh nghiệm), hoặc đóng khung mọi thứ một cách rõ ràng như một thí nghiệm có giới hạn thời gian (timeboxed experiment).

Ngay cả những project hay nhiệm vụ nhỏ cũng có thể ảnh hưởng đến nguồn lực của bạn, và ảnh hưởng đó có thể không tương xứng với quy mô của chúng. Một cuộc họp đơn lẻ có thể bồi đắp đáng kể social capital (vốn quan hệ/uy tín xã hội) và credibility (uy tín, sự đáng tin cậy) cho bạn, hoặc rút cạn năng lượng và tinh thần của bạn đến mức bạn không thể tập trung trong cả phần còn lại của ngày. Việc pairing (làm cặp, ghép đôi lập trình) với một người rất giỏi trong một buổi chiều đôi khi có thể dạy bạn nhiều hơn cả những gì bạn tự học được trong một tuần.

## Những Câu Hỏi Tự Vấn Về Project (QUESTIONS TO ASK YOURSELF ABOUT PROJECTS)

Dưới đây là thêm một vài câu hỏi về nguồn lực để bạn suy ngẫm.

### Năng Lượng: Bạn Đang Làm Bao Nhiêu Việc Rồi? (Energy: How many things are you already doing?)

Tôi vẫn đùa rằng tôi chỉ có đủ năng lượng để quan tâm tới năm thứ cùng một lúc.¹⁵ Nếu tôi chọn quan tâm tới thứ thứ sáu, thì một trong năm thứ trước đó phải rớt khỏi danh sách. Nếu không, khi số quả bóng đang tung hứng trên không tăng lên, nhiều khả năng tôi sẽ vô tình làm rơi một quả — và đó sẽ không phải quả ít quan trọng nhất. Tôi thường có thể quan tâm tới vài thứ phát sinh trong suốt thời gian một cuộc họp, và có lẽ thêm một hai action item ngắn sau đó. Nhưng một khi việc đó xong, cái slot (chỗ trống) ấy sẽ nhanh chóng bị lấp đầy bởi các chủ đề trong cuộc họp tiếp theo. Vậy nên khi ai đó mời tôi quan tâm tới một vấn đề mới mà họ đang gặp, tôi phải quyết định xem mình có muốn thôi quan tâm tới một thứ khác hay không.

Nếu project mới đang yêu cầu bạn quan tâm tới một điều gì đó mới, liệu bạn có một slot trống cho nó không? Hãy nhớ rằng năng lực của bạn cũng sẽ bị ảnh hưởng bởi những gì đang diễn ra trong "đời thực" nữa, chứ không chỉ trong công việc. Nếu bạn đang chờ đón một biến cố lớn nào đó trong đời, thì đây có lẽ không phải lúc để bắt đầu một project sẽ ngốn cả đống năng lượng và sự chú ý của bạn. Mỗi lựa chọn đều đồng nghĩa với việc có một thứ khác mà bạn không thể làm, và nếu bạn chọn quá nhiều thứ, rốt cuộc bạn sẽ làm loãng tác động của mình lên bất kỳ thứ nào trong số đó. Vậy nên bạn thực sự cần phải chọn trận chiến của mình.¹⁶

> **Cảnh báo**
>
> Nếu bạn có xu hướng để những thứ gây xao nhãng kéo sự chú ý của mình theo nhiều hướng cùng một lúc, hãy cố gắng tập thói quen dừng lại vài giây trước khi theo phản xạ mà tình nguyện nhận hoặc đồng ý làm một việc gì đó.

### Năng Lượng: Loại Công Việc Này Cho Hay Lấy Đi Năng Lượng? (Energy: Does this kind of work give or take energy?)

Project này sẽ bao gồm loại công việc gì? Nếu nó cần đến cả tỷ cuộc trao đổi bên bảng trắng (whiteboard) để xây dựng bối cảnh (context) mà bạn lại thấy những cuộc như vậy làm mình kiệt sức, thì project này sẽ "đắt" hơn đối với bạn. Nếu bạn thấy khó tập trung trong thời gian dài mà lại phải đọc hàng trăm trang bối cảnh nền (backstory) hoặc một chồng white paper (báo cáo chuyên môn) của ngành, thì loại project đó sẽ khó hơn với bạn.

Có ai trong số những người bạn sẽ phải làm việc cùng khiến bạn kiệt sức mỗi lần trò chuyện không? Nếu bạn đang cân nhắc một project mà chỉ nghĩ tới loại công việc liên quan thôi đã thấy mệt, thì hãy cân nhắc điều đó khi quyết định có nên bắt đầu nó hay không.

### Năng Lượng: Bạn Có Đang Trì Hoãn Không? (Energy: Are you procrastinating?)

Khi bạn cạn năng lượng, gần như là bất khả thi để gắng sức vượt qua và thực hiện bước tiếp theo trong một project nào đó vốn khổng lồ, mơ hồ và phức tạp. Bạn có thể sẽ thấy mình nhặt lấy vài việc ưu tiên thấp để lấp chỗ trống. Điều đó có thể ổn: cái giờ cuối cùng của ngày sau vài cuộc họp rút cạn sức lực có thể là lúc tuyệt vời để dọn dẹp bàn làm việc hoặc lưu trữ (archive) mớ thư cũ. Nhưng một số nhiệm vụ ưu tiên thấp có thể khởi đầu dễ dàng, rồi phình to thành một project phức tạp khác mà bạn sẽ cần đến năng lượng để xử lý.

Trong bài blog "The first rule of prioritization: No snacking" (Quy tắc đầu tiên của việc sắp xếp ưu tiên: Không ăn vặt), Des Traynor — đồng sáng lập Intercom — bàn về sức hút mang tính nam châm mà những công việc ít-công-sức, ít-tác-động có thể tạo ra đối với các team kỹ thuật. Ông kể chuyện Hunter Walk, hiện là partner tại Homebrew, vẽ một biểu đồ 2 x 2 để ánh xạ (map) tác động (impact) so với công sức (effort) (xem Hình 4-13), và cảnh báo về góc phần tư ít-công-sức và ít-tác-động, mô tả loại công việc như vậy là "snacking" (ăn vặt). Vì loại công việc này thường nhanh gọn và hữu ích (và mang lại cảm giác dễ chịu), nên rất dễ tự biện minh cho việc làm thật nhiều thứ kiểu đó. Nhưng, như Traynor nhận xét,

> _**Giải thích:** "Snacking" (ăn vặt) ở đây là phép ẩn dụ: cũng như việc gặm bánh kẹo lặt vặt cho cảm giác no nhanh nhưng không đủ dinh dưỡng, những đầu việc nhỏ dễ làm mang lại cảm giác hoàn thành tức thì nhưng không tạo ra giá trị thực sự lớn nào._

_(Hình 4-13: Project có thể có tác động cao hay thấp, công sức cao hay thấp. Hãy cảnh giác với việc dành quá nhiều thời gian ở góc phần tư ít-tác-động, ít-công-sức.)_

"Nó mang lại cảm giác bõ công và có thể giải quyết một vấn đề ngắn hạn, nhưng nếu bạn không bao giờ ăn thứ gì có thực chất thì rồi bạn sẽ khổ sở."

Khi bạn mệt, việc ăn vặt có thể có vẻ dễ hơn là nghỉ ngơi. Hãy để ý khi bạn đang làm việc-cho-có (busywork) chỉ vì bạn mệt, và hãy tìm cách nghỉ ngơi thay vào đó.

### Năng Lượng: Cuộc Chiến Này Có Đáng Không? (Energy: Is this fight worth it?)

Trong bài viết "OPP (Other People's Problems)" (Vấn đề của người khác), Camille Fournier cảnh báo về nỗi bực bội mài mòn khi cố gắng giải quyết mọi vấn đề vô chủ mà bạn nhìn thấy. Ngay cả khi nó kết thúc thành công, một project mang tính tổ chức (organizational project) cũng có thể kéo dài lâu hơn và rút cạn nhiều năng lượng hơn bạn dự tính. Như Fournier viết: "Hãy dành một khoảnh khắc để ngẫm xem nó có đáng với công sức bạn bỏ ra không, và nghĩ xem ở công ty bạn đang làm còn bao nhiêu thứ tương tự như thế mà bạn thực sự muốn thay đổi y như cái này. Hãy nghĩ xem bạn còn có thể làm gì khác với phần năng lượng dư đó."

---

¹⁴ Hãy dự trù thêm vài tiếng nữa nếu bạn là người hay tình nguyện kinh niên.

¹⁵ Được rồi, thì cũng chỉ đùa là chính thôi.

¹⁶ Như triết gia Ron Swanson dạy chúng ta, thà làm tử tế trọn vẹn một việc còn hơn làm qua loa nửa vời hai việc.

> _**Giải thích:** Ron Swanson là nhân vật trong sê-ri hài Mỹ "Parks and Recreation". Câu gốc "whole-ass one thing than half-ass two things" là cách chơi chữ vui (ass = mông) mang nghĩa: dồn toàn lực làm trọn một việc thì tốt hơn là làm hời hợt, nửa vời nhiều việc._


### Chất Lượng Cuộc Sống: Bạn Có Thích Công Việc Này Không? (Quality of life: Do you enjoy this work?)

Hãy nghĩ về loại công việc mà project (dự án) của bạn sẽ cần đến. Ở Chương 1, tôi đã trích dẫn nhận định của Yonatan Zunger rằng mọi project đều cần các kỹ năng kỹ thuật cốt lõi, kỹ năng quản lý dự án (project management), kỹ năng quản lý sản phẩm (product management), và kỹ năng quản lý con người (people management). Tùy vào việc còn ai khác tham gia project của bạn, một số hạng mục trong đó có thể chẳng được giao cho ai cả, và nếu bạn là người dẫn dắt project, bạn sẽ phải lấp vào những khoảng trống đó. Bạn sẽ thấy thích thú với loại công việc ấy, hay sẽ bực bội vì nó không phải là thứ bạn thực sự muốn làm?

Dưới đây là một vài điểm khác cần cân nhắc:

- Nếu bạn thích công việc của mình phải căng thẳng và đặt cược lớn, liệu project có đủ phấn khích để giữ cho bạn vui không? Ngược lại, nếu bạn thích mọi thứ dễ đoán hơn một chút, liệu nó có quá căng thẳng không?
- Nếu bạn ghét làm việc một mình, liệu bạn có người để cộng tác cùng không? Nếu bạn thấy mệt mỏi khi ở cạnh người khác, liệu bạn có phải ở trong một nhóm đông suốt cả ngày không?
- Nếu bạn thích pair programming (lập trình theo cặp), liệu project này có cho phép bạn pair không? Nếu bạn ghét pair programming, liệu nó có ép bạn phải làm điều đó không?
- Bạn có phải on call (trực hệ thống) không? Bạn có thích on call không?
- Project có đòi hỏi phải đi công tác không? Bạn có muốn thế không?
- Nó có mang lại cơ hội để thuyết trình ở hội nghị (conference talks), viết bài, hay chia sẻ công khai theo cách khác những gì bạn học được không? Bạn có muốn những điều đó không?
- Bạn có được làm việc với những người khiến bạn cảm thấy thoải mái và an toàn không? Bạn có thể thư giãn và là chính mình khi ở cạnh đồng nghiệp không?

### Chất Lượng Cuộc Sống: Bạn Cảm Thấy Thế Nào Về Mục Tiêu Của Project? (Quality of life: How do you feel about the project's goals?)

Liệu công việc này có phù hợp với các giá trị của bạn và khiến bạn cảm thấy được toại nguyện không, hay bạn cảm thấy có gì đó hơi "lấn cấn" về nó? Với một số người, công việc phù hợp với giá trị nghĩa là phải chắc chắn rằng bạn không làm điều gì gây hại cho người khác. Với những người khác, công việc của bạn cần phải chủ động góp phần tạo nên một thế giới tốt đẹp hơn. Project của bạn đang nhắm tới điều gì? Trong hầu hết trường hợp, việc đổi project bên trong một công ty sẽ không làm thay đổi mức độ công việc của bạn phù hợp với các giá trị của bản thân, nhưng đôi khi bạn sẽ làm một thứ mà bạn cảm thấy dễ chịu hơn hoặc tệ hơn về nó. Hãy nghĩ về những tác động tích cực hay tiêu cực mà công việc của bạn gây ra cho thế giới, và cân nhắc xem nó ảnh hưởng thế nào đến sự hài lòng cá nhân của bạn với cuộc sống của chính mình.

### Uy Tín: Project Này Có Dùng Đến Kỹ Năng Kỹ Thuật Của Bạn Không? (Credibility: Does this project use your technical skills?)

Nếu bạn đã hoạt động ở một tầm cao (altitude) trong một thời gian dài, đôi khi bạn có thể muốn xuống tận chiến hào để chứng tỏ rằng mình vẫn hiểu rõ những gì mình đang nói. Các project khác nhau sẽ sử dụng và phô diễn những kỹ năng khác nhau, và làm được những việc khó sẽ mang lại cho bạn nhiều credibility (uy tín/độ tin cậy chuyên môn) hơn. Nếu bạn có thể triển khai được một thứ mà ba người khác đã từng thất bại, hoặc làm cho nó trở nên khả thi với người khác, đó là một cú hích vững chắc cho danh tiếng của bạn — và nếu sau này bạn muốn làm điều gì đó trừu tượng hơn, bạn sẽ ít gặp rủi ro bị xem là kẻ sống trong tháp ngà.

> _**Giải thích:** "Tháp ngà" (ivory tower) là thành ngữ chỉ những người ở vị trí cao, lý thuyết suông, tách rời khỏi thực tế công việc hằng ngày — kiểu kiến trúc sư hệ thống chỉ vẽ sơ đồ đẹp đẽ nhưng không bao giờ động tay vào code thật, nên đồng nghiệp nghi ngờ liệu họ có còn làm được việc cụ thể nữa không._

### Uy Tín: Project Này Có Phô Diễn Kỹ Năng Lãnh Đạo Của Bạn Không? (Credibility: Does this project show your leadership skills?)

Một project mới có thể là cơ hội để bạn cho thấy mình là một leader (người dẫn dắt) thông qua việc chịu trách nhiệm về kết quả, giao tiếp thường xuyên và hiệu quả, cũng như đưa ra mức độ chi tiết phù hợp về những gì đang diễn ra tốt và những gì không, và lý do tại sao. Và tất nhiên, bạn sẽ xây dựng được lòng tin với tổ chức của mình bằng cách thực sự thành công với project. Hãy đánh giá các project mới dựa trên những loại kỹ năng mà chúng cho phép bạn thể hiện và việc thành công sẽ phản ánh thế nào về bạn. Đồng thời cũng hãy ý thức về rủi ro thất bại: nếu bạn đang dấn thân vào một trận chiến không thể thắng, liệu bạn có được tôn trọng vì đã cố gắng, hay sẽ bị đổ lỗi?

### Social Capital: Đây Có Phải Loại Công Việc Mà Công Ty Và Manager Của Bạn Kỳ Vọng Ở Cấp Bậc Của Bạn Không? (Social capital: Is this the kind of work that your company and your manager expects at your level?)

Ở Chương 1, chúng ta đã khám phá xem bạn và tổ chức của bạn tin rằng công việc của bạn là gì. Bạn có thể muốn tối ưu cho loại công việc mà manager của bạn xem là phù hợp với cấp bậc của bạn (hoặc với một cấp bậc mà bạn muốn được thăng lên). Nếu bạn đang ở một nơi mà một staff engineer không được xem là thành công trừ khi họ viết code (hoặc thiết kế hệ thống hay dẫn dắt những project lớn), hãy chắc chắn rằng bạn đang làm những việc đó.

Nói chung, công việc có ý nghĩa đối với những người trong chuỗi báo cáo (reporting chain) của bạn là công việc xây dựng nên social capital (vốn quan hệ/uy tín xã hội). Kẻo điều này bắt đầu nghe có vẻ thật sự đầy thủ đoạn kiểu Machiavelli, tôi muốn nhắc lại rằng đây chỉ là một khía cạnh của project mà thôi! Tôi ngờ rằng tất cả chúng ta đều biết kiểu người chỉ chăm chăm tối ưu sao cho trông thật đẹp trong mắt cấp lãnh đạo, và đó không phải kiểu người mà chúng ta thường nể trọng. Nhưng hãy để mắt đến vị thế hiện tại của bạn với những người có ảnh hưởng đến việc đánh giá hiệu chuẩn (calibration), lương thưởng (compensation), khả năng tiếp cận các project tốt, và những lần thăng chức trong tương lai của bạn. Quản lý cấp trên (managing up) bao gồm việc hiểu các ưu tiên của sếp, cung cấp cho họ thông tin họ cần, và giải quyết những vấn đề đang cản đường họ — nói cách khác, là giúp họ thành công.[^17] Thành công của họ mang lại cho họ social capital, thứ mà họ có thể tiêu để giúp đỡ bạn.

> _**Giải thích:** Machiavelli là tác giả cuốn "The Prince", thường bị gắn với hình ảnh thủ đoạn chính trị, dùng mọi mánh khóe để giành và giữ quyền lực. "Kiểu Machiavelli" ở đây nghĩa là toan tính, vụ lợi, đặt lợi ích cá nhân lên trên hết bất chấp đạo lý._

### Social Capital: Công Việc Này Có Được Tôn Trọng Không? (Social capital: Will this work be respected?)

Project của bạn có thể xây dựng — hoặc đánh mất — social capital với các đồng nghiệp ngang hàng (peers) của bạn, tùy thuộc vào việc nó phù hợp với các giá trị của họ đến đâu. Nếu bạn đang làm một thứ mà người khác xem là một cuộc chiến quan trọng, hoặc đơn giản là một project rất "cool", điều đó sẽ tạo dựng thiện chí và họ sẽ có khuynh hướng giúp bạn nhiều hơn. Nếu họ nghĩ bạn đang làm một việc vô nghĩa, sai lầm, hay thậm chí là xấu xa, họ sẽ đánh giá thấp bạn, và bạn sẽ chật vật để có được sự hỗ trợ hay lòng tin của họ. Tôi đã chứng kiến nhiều cuộc trò chuyện bàn ra tán vào sau lưng với nội dung đại loại như "Tôi thực sự ngạc nhiên khi thấy [người này] lại đi làm cho [một project hay công ty đáng chê]." Nếu người đó được đánh giá cao, có thể họ đang phó thác sự ủng hộ của mình để khoác thêm một lớp hào quang cho một project trông có vẻ mờ ám. Đôi khi họ đúng, nhưng việc gắn danh tiếng của mình vào project đó là một nước đi nhiều rủi ro.

### Social Capital: Bạn Có Đang Phung Phí Vốn Liếng Mà Mình Đã Gây Dựng Không? (Social capital: Are you squandering the capital you've built?)

Đây là một câu chuyện cảnh tỉnh. Tôi từng làm việc trong một team đã tuyển một kỹ sư senior mới, một người đến với bằng cấp lớn và rất được tôn trọng. Ai cũng công nhận rằng anh ấy đã là lý do duy nhất khiến project trước đó của anh thành công, và chúng tôi đặt nhiều kỳ vọng vào những gì anh sẽ làm. Và anh đã khởi đầu tuyệt vời! Với tư cách là kỹ sư senior nhất trong team, anh ngay lập tức tạo ra hiệu quả, giải quyết những vấn đề lớn và nâng cao tiêu chuẩn cho tất cả những người còn lại. Chúng tôi đã rất vui vì anh gia nhập — cho đến khi chúng tôi không còn vui nữa.

Chỉ sau vài tuần ở trong team, anh để ý thấy một hệ thống không tuân theo một best practice (thực hành tốt nhất). Anh không sai — nó đúng là một mớ hỗn độn — nhưng đó không phải hệ thống mà chúng tôi đụng tới thường xuyên, và việc sửa nó có vẻ không đáng. Tuy vậy, người đồng nghiệp mới của chúng tôi vẫn cổ vũ cho sự thay đổi. Danh tiếng và lòng nhiệt huyết của anh đã thuyết phục được mọi người còn lại, và chẳng ai phản đối khi anh kéo hai kỹ sư mới tốt nghiệp (new grad) ra khỏi project của họ và lao đầu vào project này. Một quyết định tồi. Sau vài tuần, rõ ràng là project này sẽ mất vài quý — và tốn gấp 10 lần những gì anh đã dự tính. Nhưng vị kỹ sư senior vẫn cứ tiếp tục thúc ép, khăng khăng rằng nó sẽ đáng công. Phải mất vài tháng anh mới chấp nhận thực tế và project bị bỏ dở. Các kỹ sư mới tốt nghiệp quay về với những ưu tiên trước đây của họ, và mọi thứ trở lại bình thường — chỉ có điều người mới được tuyển của chúng tôi không còn được trọng vọng đến thế nữa. Anh đã phung phí social capital của mình vào một trận chiến mà bản thân anh thậm chí chẳng mấy bận tâm. Thật phí phạm.

Hãy để ý khi bạn đang ở trong tình thế có nguy cơ phung phí social capital của mình. Và hãy có chủ đích khi bạn tiêu nó để giúp người khác, chẳng hạn như đề nghị công ty phỏng vấn một người bạn có hồ sơ (résumé) mà bình thường họ sẽ bỏ qua. Hình thức hỗ trợ này, đôi khi được gọi là sponsorship (sự bảo trợ/đỡ đầu), khiến bạn phải trả giá: nếu người đó cuối cùng thất bại, hành xử tệ, hoặc trở thành một lựa chọn đáng tiếc theo cách nào đó, điều đó sẽ phản ánh về khả năng phán đoán của bạn. Hãy chắc chắn rằng người bạn đang bảo trợ là xứng đáng.[^18] Cũng hãy ý thức về động lực này khi bạn muốn vay mượn vốn liếng từ một người khác — chẳng hạn, khi bạn muốn có sự bảo trợ từ cấp điều hành (executive sponsorship) cho một tầm nhìn hay chiến lược kỹ thuật. Nếu bạn đang mượn quyền lực và danh tiếng của người khác để đẩy một project tiến lên, đừng phung phí nó. Có thể họ sẽ không bảo trợ cho ý tưởng của bạn lần thứ hai đâu.

### Kỹ Năng: Project Này Có Dạy Bạn Điều Gì Đó Mà Bạn Muốn Học Không? (Skills: Will this project teach you something you want to learn?)

Công nghệ thay đổi nhanh, và kỹ năng của bạn sẽ trở nên lỗi thời theo thời gian trừ khi bạn có chủ đích trong việc bắt kịp. Một project mới có thể là một cơ hội tuyệt vời để rèn luyện một kỹ năng mà bạn muốn giỏi hơn. Đó có thể là cho một vai trò mà bạn đang khao khát hướng tới, cho các khía cạnh của vai trò hiện tại của bạn, hoặc đơn giản là những chủ đề mà bạn sẽ thấy thích thú khi biết nhiều hơn về chúng.

Một cách để nghĩ về điều này: bạn muốn có thể kể những câu chuyện nào trên chiếc résumé tương lai của mình? Bạn có muốn cho thấy rằng mình có thể đảm nhận một project lớn, mơ hồ, rối rắm và biến nó thành hiện thực không? Bạn có muốn có một ví dụ về việc debug một thứ gì đó khó nhằn, dẫn dắt một sự thay đổi văn hóa lớn, hay biến những kỹ sư junior thành những kỹ sư senior không? Nếu vậy, hãy tìm những project mang lại cho bạn cơ hội để rèn luyện những kỹ năng đó.

### Kỹ Năng: Những Người Xung Quanh Bạn Có Nâng Tầm Cuộc Chơi Của Bạn Không? (Skills: Will the people around you raise your game?)

Một số người khiến bạn giỏi hơn trong công việc mà chẳng hề có ý định dạy bạn điều gì cả: họ giỏi đến mức bạn xây dựng được kỹ năng chỉ bằng cách đắm mình trong hào quang của họ. Được rồi, thực tế là bạn học bằng cách quan sát kỹ năng được thực thi một cách điêu luyện, nhưng tôi chắc chắn đã từng có những đồng nghiệp dường như tạo ra một hiệu ứng kỳ diệu lên team của họ. Cả một phần lớn của Phần III trong cuốn sách này sẽ nói về việc trở thành một trong những người như thế. Nhưng tôi khuyên bạn cũng nên cố gắng tự mình tìm những người như vậy.

Ngay cả khi bạn là người senior nhất trong nhóm của mình, bạn vẫn có thể học hỏi từ những người xung quanh. Những người làm việc xuất sắc có xu hướng nâng cao kỹ năng của cả những người senior hơn họ. Và nếu bạn có một team mà những kỹ sư mới tốt nghiệp nể phục kỹ năng của những người senior, nhưng những người senior cũng nể phục kỹ năng của những người mới tốt nghiệp y như vậy, thì đó là một team mà mọi người làm cho mọi người khác trở nên giỏi hơn.

Làm việc với một người cực giỏi ở một kỹ năng mà bạn muốn có thể nâng bạn lên một tầm cao mới theo cách khó mà tìm được ở đâu khác. Đây là lý do vì sao các kỳ thực tập (internship) có thể có giá trị đến vậy. Nhưng hiện tượng tương tự vẫn đúng xuyên suốt sự nghiệp của chúng ta. Như một người bạn của tôi đã nói khi cô được mời một cơ hội làm việc với CTO của công ty: "Tôi sẽ được học cách các CTO trò chuyện với mọi người." Vậy nên, khi bạn lựa chọn một project, hãy xem liệu bạn có được làm việc với những người mà bạn sẽ học được điều gì đó từ họ, và những người sẽ truyền cảm hứng cho bạn làm công việc tốt nhất của mình hay không.

[^17]: Nếu bạn cao cấp hơn manager của mình và đang "báo cáo xuống" (reporting low — xem Chương 1), thì managing up cũng có thể có nghĩa là kèm cặp (coaching) họ và giúp họ trưởng thành để đảm đương vai trò của mình.

[^18]: Như chúng ta sẽ bàn ở Chương 8, rất dễ vô tình rơi vào tình huống bạn chỉ bảo trợ cho những người giống hệt mình. Hãy đề phòng thiên kiến ngầm (implicit bias) ở đây.


## Nếu Đó Là Project Sai Thì Sao? (What If It's the Wrong Project?)

Sau khi soi một project tiềm năng qua lăng kính của từng câu hỏi đó, có lẽ bạn đã có cảm nhận khá rõ về việc liệu mình có nên nhận nó hay không. Có khi là không nên! Một project hoàn toàn có thể quan trọng nhưng lại không thực sự phù hợp với bạn.

Nếu bạn đã quyết định rằng một project không phù hợp với lịch trình và nhu cầu hiện tại của mình, bạn có vài lựa chọn. Bạn có thể cứ thử làm nó dù sao đi nữa và chấp nhận hậu quả: một lựa chọn phổ biến, nhưng không bền vững về lâu dài. Bạn có thể cố gắng bù đắp cho những mặt tiêu cực bằng cách hủy bỏ những công việc khác để tạo khoảng trống trên đồ thị thời gian (time graph) của mình, hoặc tìm cách thỏa mãn nhu cầu của bản thân ở nơi khác. Bạn có thể biến project thành cơ hội cho người khác. Bạn có thể nhào nặn lại nó sao cho nó vừa vặn. Hoặc bạn có thể chỉ đơn giản là nói không. Hãy cùng xem xét từng cách một.

### Cứ Làm Dù Sao? (Do it anyway?)

Một cách tiếp cận phổ biến với những project không phù hợp là dù sao vẫn cứ cố làm cho chúng diễn ra. Nó có cảm giác như con đường ít kháng cự nhất: bạn không phải nói không, và chắc chắn (bạn tự nhủ với mình) Bạn-trong-tương-lai (Future You) sẽ tìm ra cách nào đó.

Quyết định này thậm chí có thể là đúng đắn trong ngắn hạn: bạn có thể "hy sinh vì cả đội" và hoàn thành một project thiết yếu, ngay cả khi nó tệ cho thời gian, năng lượng, sự phát triển kỹ năng, v.v. của bạn. Tuy nhiên, nếu bạn thấy mình đang nhận những công việc làm xói mòn nhu cầu của bản thân, hãy chắc chắn rằng bạn hiểu vì sao. Đây có phải là một tình huống tạm thời? Tiêu chí để thoát ra (exit criteria) là gì và bạn dự kiến khi nào sẽ đạt tới đó? Nếu kế hoạch dựa vào sự tự hy sinh, thì đó không phải là điều bạn có thể hoặc nên tiếp tay về lâu dài.

Nếu bạn đã làm những project không tốt cho mình mà chẳng thấy hồi kết, thì đây là một cuộc trò chuyện hay để có với manager của bạn. Nếu bạn nói với họ "Công việc này đang hút cạn năng lượng của tôi và tràn cả sang thời gian dành cho gia đình tôi" hoặc "Tôi muốn làm cái gì đó nổi bật hơn vì tôi muốn được thăng chức" hoặc thậm chí "Project này đang khiến tôi thực sự bất hạnh," thì họ nên lắng nghe. Tuyển dụng staff engineer là việc khó khăn và tốn kém, và phần lớn manager giỏi sẽ có một tín hiệu báo động nhỏ vang lên trong đầu nếu một kỹ sư senior bộc lộ sự bất mãn với công việc của họ. Điều đó không có nghĩa là tình huống sẽ thay đổi ngay lập tức, nhưng manager của bạn nên giúp bạn tìm ra một con đường, theo thời gian, dẫn tới điều gì đó phù hợp hơn. Nếu bạn đã nói rất rõ ràng về nhu cầu của mình mà vẫn không thể tạo ra thay đổi, thì đó có thể là một tín hiệu rằng bạn đang ở sai team hoặc sai công ty.

Nhận ra điều này không nhất thiết phản ánh xấu về bất kỳ ai: có thể bạn đã trở thành một con cá lớn cần chuyển sang một cái ao lớn hơn. Tôi đã thấy điều này xảy ra rất nhiều với những team làm việc trên các hệ thống hoặc sản phẩm có nhu cầu tương đối đơn giản hoặc scope nhỏ: cái mà cá nhân cần và cái mà team cần không còn ăn khớp với nhau nữa. Nói ra câu "Nếu bạn muốn phát triển, đã đến lúc làm việc khác" thì nghe có vẻ phũ phàng, nhưng đó thường là thực tế.

> _**Giải thích:** "Con cá lớn trong cái ao nhỏ" (big fish in a small pond) là một thành ngữ tiếng Anh chỉ người giỏi nhất trong một nhóm nhỏ, nhưng nếu cứ ở lại thì hết chỗ để lớn thêm. Giống như một học sinh giỏi nhất lớp ở trường làng — muốn tiến xa hơn thì phải chuyển lên một môi trường lớn hơn, nơi có nhiều thử thách và người giỏi hơn để học hỏi._

### Bù Đắp Cho Project (Compensate for the project)

Nếu một project phù hợp ở vài khía cạnh nhưng không phù hợp ở những khía cạnh khác, liệu có cách nào để bạn bù đắp cho nó không? Ví dụ, bạn có thể thêm một side project (dự án phụ) mang lại niềm vui, sự phát triển kỹ năng, hoặc credibility (uy tín chuyên môn) mà bạn không có được từ project chính của mình không? Nếu lỗ hổng nằm ở chỗ bạn chỉ đơn giản là không có thời gian và năng lượng cho một project cụ thể, liệu bạn có thể tạo ra khoảng trống không? Nếu bạn đang dùng mẹo đưa công việc của mình vào lịch (calendar), bạn sẽ có được một hình dung trực quan đẹp đẽ về điều này. Nếu bạn biết một việc nào đó sẽ tốn mười tiếng và bạn đang gặp khó khăn trong việc xếp lịch cho nó, thì có lẽ bạn sẽ cần phải dẹp một thứ khác sang một bên.

Và nếu bạn có những project đang chiếm chỗ trong đầu mình mà chúng cần nhiều thời gian và sự chú ý hơn mức bạn có thể dành cho, thì việc quyết định rằng bạn sẽ ngừng bận tâm về một trong số chúng cũng không sao cả. Có thể trong đầu bạn đang giữ ấm vài project ở "bếp sau" (back burner), hy vọng rằng một ngày nào đó bạn sẽ có thời gian để xử lý chúng. Đồng nghiệp của tôi, Grace Vigeant, từng cho tôi một lời khuyên tuyệt vời: đôi khi bạn phải đốt cháy luôn cái bếp sau.¹⁹ Hãy chấp nhận rằng một nhiệm vụ không đủ quan trọng để quay lại làm — hoặc giao nó cho một đầu bếp khác!

> _**Giải thích:** "Back burner" (bếp sau) là cách nói của người Mỹ về cái bếp đặt ở hàng sau của bếp gas, thường để ninh nồi nước dùng nhỏ lửa trong khi tập trung nấu món chính ở bếp trước. Ý ẩn dụ: những việc bạn "để dành đó, lúc nào rảnh sẽ làm". "Đốt cháy cái bếp sau" nghĩa là dứt khoát bỏ luôn những việc cứ treo lơ lửng mãi đó, thay vì tự dằn vặt vì chưa làm được._

### Để Người Khác Dẫn Dắt (Let others lead)

Một project không phù hợp với bạn ngay lúc này có thể lại là một cơ hội tuyệt vời cho người khác. Hãy nghĩ về năng lượng, kỹ năng, chất lượng cuộc sống, credibility, và social capital (vốn quan hệ/uy tín xã hội) của các đồng nghiệp của bạn, và xem liệu có ai khác sẽ hưởng lợi từ project này không. Tác giả kiêm lãnh đạo kỹ thuật Michael Lopp nói rằng công việc của một người lãnh đạo là "ủy thác một cách quyết liệt" (aggressively delegate). Ông nói rằng chắc chắn sẽ có những công việc rơi vào tay bạn mà bạn có thể "đạt điểm A" mỗi một lần, và nếu bạn giao nó cho người khác, có lẽ họ sẽ chỉ đạt điểm B. Nhưng, ông lập luận, điểm B là một kết quả khá tuyệt cho lần đầu tiên họ làm loại công việc này: "Bạn đang thể hiện sự tin tưởng bằng cách giao cho họ công việc khiến họ thấy đáng sợ và mà bạn biết — và họ cũng biết — là vượt quá khả năng của họ. 'Tôi biết cậu làm được việc này. Tôi sẽ giúp cậu làm nó.' Điều đó thật tuyệt vời." Người kia có cơ hội học hỏi. Và biết đâu bạn có thể huấn luyện (coach) họ từ điểm B lên điểm A.

Nếu bạn là kỹ sư senior nhất trong nhóm, hãy chắc chắn rằng bạn không ôm hết tất cả những cơ hội để được thể hiện năng lực một cách công khai. Hãy tự kiểm tra lòng mình xem liệu có người khác cần project đó hơn không.

### Đổi Kích Cỡ Project (Resize the project)

Nếu project không hợp với bạn ở hình thái hiện tại của nó, đôi khi bạn có thể nhào nặn nó thành thứ gì đó hợp hơn. Có thể bạn không thể tham gia project toàn thời gian (full time), nhưng bạn có thể tham gia trong tháng đầu tiên để đánh giá tính khả thi của hướng đi, hoặc đóng vai trò cố vấn (consultant) cho một lead khác. Nếu bạn không có chu kỳ rảnh (free cycles) để nhận một mối quan hệ mentoring (cố vấn, dìu dắt) liên tục, có thể bạn vẫn có thể gặp một lần. Nếu bạn không có thời gian để review một thiết kế được đề xuất, có thể bạn có thể giới thiệu một người khác. Và nếu bạn không sẵn lòng để một vấn đề nào đó trở thành một trong những thứ bạn sẽ phải bận tâm một cách liên tục, thì liệu bạn có thể bận tâm về nó trong khoảng thời gian một cuộc họp và đưa ra lời khuyên về cách mà bạn sẽ tiến hành không?

Nếu một project sẽ trở nên thú vị với bạn sau vài chỉnh sửa, thì thường thì đáng để nói ra điều đó. Tệ nhất thì họ cũng chỉ có thể nói không.

### Đơn Giản Là Đừng Làm (Just don't do it)

Tất nhiên, lựa chọn cuối cùng là chỉ đơn giản không làm việc đó. Ối, nói thì dễ hơn làm nhiều! Có thể rất khó để mặc kệ một thứ đang hỏng hóc, để nhận ra một vấn đề mà bạn biết mình có thể giải quyết, rồi cứ phớt lờ nó mỗi ngày. Tuy nhiên, đôi khi bạn buộc phải làm vậy. Không phải mọi vấn đề đều là vấn đề của bạn. Hoặc là sau này bạn sẽ xử lý nó, hoặc là người khác sẽ làm, hoặc là nó cứ hỏng và điều đó cũng chẳng sao.

Nói không thậm chí còn khó hơn nếu ai đó đã nhờ bạn giúp đỡ, nhất là khi bạn thực sự đã có thể gắng sức một chút và làm được việc đó. Nhưng nói không là cái giá của công việc chất lượng cao: nếu bạn làm quá nhiều việc, bạn sẽ không thể làm chúng cho tốt được. Cảm thấy khó chịu khi nói không là chuyện thường tình, đến mức có cả tấn bài viết ngoài kia đưa ra những "kịch bản" (script) về cách làm điều đó. Chẳng hạn, tôi thích bài này từ indiatoday.in, gợi ý những câu như "Tôi ước gì có hai tôi," "Thật không may, bây giờ không phải lúc thích hợp," và "Cảm ơn rất nhiều vì đã nghĩ đến tôi, nhưng tôi không thể!" Hoặc lời khuyên tuyệt vời này từ blog Ask a Manager:

> Hãy để ý cách những người mà bạn ngưỡng mộ nói không. Có thể bạn e ngại việc phản hồi lại một lời nhờ vả vì bạn không thể hình dung làm sao để làm điều đó theo cách không khiến người ta xa lánh mình. Hãy quan sát những đồng nghiệp có vẻ làm điều đó thành công, và xem liệu bạn có thể tìm ra ngôn từ, giọng điệu, và những tín hiệu khác mà bạn có thể học theo cho chính mình không.

Hoặc đơn giản là hãy nhớ lại những lần bạn nói có rồi ước gì mình đã không làm vậy! Câu "không" của bạn là một món quà cho chính bạn-trong-tương-lai. Tôi đã bắt đầu gắn nhãn cho các email bằng một nhãn #isaidno (tôi-đã-nói-không) trong Gmail, một ý tưởng tôi có được khi Amy Nguyen tweet về việc làm điều gì đó tương tự. Cảm giác thật tuyệt khi đến hạn chót (deadline) mà tôi chẳng phải gánh trách nhiệm gì.

---

¹⁹ Nếu bạn đang dùng mẹo đưa công việc vào lịch của mình, có thể sẽ thấy rất giải tỏa khi đến giờ của "cuộc họp" đó rồi quyết định không làm nó hoặc thậm chí dời lịch nó. Bạn sẽ không làm nó. Nó biến mất rồi. Tôi nghe nói rằng bullet journaling (phương pháp ghi nhật ký theo dạng gạch đầu dòng) rất hữu ích cho việc buông bỏ mọi thứ, bởi vì mỗi ngày bạn chép những thứ mình vẫn còn quan tâm sang trang tiếp theo. Bạn có thể quyết định không chuyển một thứ nào đó sang, và cứ thế… buông nó đi.


## Ví Dụ (EXAMPLES)

Hãy kết thúc chương này bằng cách xem qua một vài ví dụ, cân nhắc chi phí và lợi ích của từng trường hợp, rồi tìm cách giảm chi phí và tăng lợi ích. Tôi sẽ gợi ý một số kết cục, nhưng dĩ nhiên bạn có thể đưa ra những đánh đổi (trade-off) khác.

### Ví Dụ: Phát Biểu Tại Buổi Họp All-Hands (Example: Speaking at the all-hands meeting)

Bạn vừa ship (đưa ra mắt) xong một project đã chạy suốt 18 tháng. Đó là một project khó nhằn, và bạn đã làm việc hết công suất trong vài tháng vừa qua. Nó đã ship, được khách hàng đón nhận tốt, và bạn đang có cảm giác chiến thắng. Cũng kèm theo mệt mỏi. Bạn vừa định nhấn nút Submit trên đơn xin nghỉ phép (PTO) thì để ý thấy một email từ VP (phó chủ tịch) của mình. Họ muốn bạn trình bày về project này tại buổi họp all-hands (họp toàn thể) của khối kỹ thuật trong hai tuần nữa. Lúc đó bạn đã đi nghỉ về rồi, nhưng điều đó đồng nghĩa với việc phải làm một bộ slide thuyết trình đúng vào lúc bạn dự định đang nằm dài trên bãi biển. Bạn sẽ làm gì?

> _**Giải thích:** "all-hands meeting" là buổi họp tập hợp toàn bộ nhân viên (hoặc cả một khối lớn như khối kỹ thuật) để chia sẻ thông tin, cập nhật, hay trình bày thành quả — kiểu như buổi họp toàn công ty/toàn phòng ở Việt Nam, nhưng quy mô và độ "hiện diện" trước lãnh đạo thường rất lớn._

Hãy cân nhắc cơ hội này, được minh họa trong Hình 4-14. Đây là cơ hội xuất hiện (visibility) tuyệt vời, lại do chính VP của bạn mời bạn làm. Đó là một cú hích cho credibility (uy tín chuyên môn) và social capital (vốn quan hệ/uy tín xã hội) của bạn. Tuy vậy, nó sẽ ngốn thời gian: bạn sẽ không muốn xuất hiện với một bài thuyết trình làm cho có, nên nó sẽ ăn vào thời gian nghỉ phép, làm sứt mẻ chất lượng cuộc sống (quality of life) của bạn. Nó sẽ tốn nhiều năng lượng, mà bạn thì đang rất mệt sau project lớn. Bạn nên làm gì?

_(Hình 4-14: Thêm social capital và credibility, đánh đổi bằng một phần chất lượng cuộc sống và rất nhiều năng lượng mà bạn không có dư để bỏ ra.)_

Câu hỏi lớn nhất mà tôi sẽ đặt ra cho bạn là: liệu đây có phải một cơ hội mới mẻ với bạn không. Nếu bạn đã quen thuyết trình trước những nhóm lớn cỡ này, bạn sẽ không học được nhiều, cũng không thu được nhiều lợi ích từ cơ hội này như khi đây là lần đầu tiên trong đời. Bạn có đang ở trạng thái thiếu hụt social capital hay credibility không? Bạn có cần cú hích này không, hay việc ra mắt project đã đồng nghĩa với việc bạn vốn đã được đánh giá cao rồi?

Trừ phi đây là một cơ hội tuyệt vời với bạn hoặc bạn thực sự cần chiến thắng cụ thể này, tôi sẽ nhìn xem đây còn có thể là cơ hội cho ai khác nữa. Có ai khác trong project đã làm việc tốt nhưng chưa được hưởng nhiều vinh quang từ nó, hoặc sẽ học được nhiều điều khi thuyết trình hay không? Hãy chắc chắn bạn chọn một người sẽ chịu bỏ công sức và làm tốt. Họ không cần phải làm tốt bằng mức bạn sẽ làm, nhưng nếu bạn tiêu social capital để tiến cử một người rồi người đó xuất hiện với mấy slide cẩu thả làm trong 10 phút, thì điều đó sẽ phản ánh xấu về chính bạn.

Nếu bạn quyết định đây là cơ hội mình nên nắm lấy, thì có thể đáng để thử định hình lại (reshape) project này. Bạn có thể làm bài thuyết trình ngắn hơn và hạ thấp công sức bỏ ra không? Bạn có thể đồng thuyết trình (copresent) cùng ai đó và để họ gánh bớt phần slide không? Tuyệt nhất là: bạn có thể hoãn sang buổi all-hands kế tiếp không? Đến lúc đó, bạn sẽ có thêm thông tin về các con số sử dụng (usage numbers) cho tính năng của mình.

### Ví Dụ: Tham Gia Một Ca Trực On-Call (Example: Joining an on-call rotation)

Công ty bạn có một ca trực on-call (trực sự cố ngoài giờ) cho các incident commander (chỉ huy sự cố): những người đứng ra điều phối các sự cố lớn mà người dùng nhìn thấy được hoặc lan ra nhiều team. Bạn chưa từng làm incident commander, và bạn thấy thích ý tưởng này: đó là cơ hội làm việc xuyên nhiều team trong một vai trò lãnh đạo có độ hiện diện cao, đồng thời được lao vào một số bài toán kỹ thuật thú vị theo thời gian thực. Thêm nữa, bạn không bao giờ học được nhiều về hệ thống của mình bằng lúc có thứ gì đó hỏng. Tuy vậy nó cũng hơi đáng sợ, vì nếu có một sự cố lớn (outage), mọi con mắt sẽ đổ dồn vào bạn. Sẽ có một đường cong học tập (learning curve) tốn thời gian. Và dĩ nhiên, bạn sẽ phải trực và có thể bị gọi (paged) ngoài giờ. Bạn sẽ làm gì?

> _**Giải thích:** "incident commander" là vai trò điều phối khi xảy ra sự cố nghiêm trọng — người ra quyết định, phân công, giữ liên lạc giữa các bên, kiểu như "chỉ huy hiện trường" của một đám cháy. "Paged" nghĩa là bị hệ thống cảnh báo gọi gấp (thường qua điện thoại/PagerDuty), kể cả lúc nửa đêm._

Hình 4-15 cho thấy các nguồn lực (resource) của bạn sẽ thay đổi ra sao nếu nhận vai trò này. Vì bạn chưa từng làm incident commander, đây là một cú hích kỹ năng (skill) cho một kỹ năng rất dễ chuyển giao (transferable). Việc là người chịu trách nhiệm trong một sự cố lớn cũng thường làm tăng credibility và social capital — với điều kiện bạn làm tốt. Nhưng làm tốt nghĩa là phải đầu tư thời gian. Và bị page ngoài giờ có thể bào mòn năng lượng của bạn dữ dội.

Trường hợp này tôi sẽ cân nhắc dựa trên chất lượng cuộc sống. Ở giai đoạn này của cuộc đời, bạn đang cảm thấy mình kiên cường (resilient) đến đâu? Nếu bạn đang cảm thấy hơi kiệt sức, thì việc thi thoảng bị đánh thức thêm có thể tốn nhiều hơn mức bạn nên bỏ ra lúc này. Nếu bạn có con nhỏ hoặc cần chăm chút cho sức khỏe tinh thần, thì có lẽ đây là thời điểm không phù hợp trong đời để xây dựng một kỹ năng đi kèm với giấc ngủ bị gián đoạn.

_(Hình 4-15: Tham gia một ca trực on-call hầu hết thời gian là một cam kết khá ít tốn thời gian, nhưng có thể là một nguồn bào mòn năng lượng khổng lồ.)_

Mặt khác, nếu gần đây bạn đang làm những project tầm cao với vòng phản hồi (feedback loop) dài, thì làm một việc mà bạn thấy ngay được tác động của mình có thể rất vui. Như một người bạn làm manager của tôi nói: "Cuối một sự cố, khi cơn adrenaline lắng xuống, tôi thấy rất rõ hôm nay mình đã làm được gì." Nếu ca trực on-call đi kèm khoản đãi ngộ (compensation) thêm, thì khoản đó có đủ bù đắp cho các mặt tiêu cực không? Hãy làm nếu chính ý tưởng làm việc đó khiến bạn thấy vui. Có lẽ cứ đăng ký sáu tháng rồi cân nhắc lại.

### Ví Dụ: Project Hấp Dẫn Mà Bạn Ước Mình Có Thể Làm (Example: The exciting project you wish you could do)

Bạn đã ở công ty được vài năm và đã làm rất nhiều việc để hiện đại hóa kiến trúc và quy trình. Kết quả là, giờ bạn trở thành đầu mối liên hệ (point of contact) cho rất nhiều thứ. Nếu có câu hỏi về cách công ty làm testing, onboarding (tiếp nhận người mới), ứng phó sự cố, hay mức độ sẵn sàng cho production, kiểu gì bạn cũng sẽ bị lôi vào một cuộc họp về việc đó. Bạn có cả một danh sách tồn đọng (backlog) dài các cải tiến muốn thực hiện cho những quy trình này, bao gồm cả một số việc đang dở dang.

Có một project mới sắp tới trong một lĩnh vực mà bạn không biết nhiều nhưng thấy thực sự thú vị. Giả như có một cuốn lịch trống rỗng, bạn có thể học công nghệ nền tảng, và bạn biết mình có thể dẫn dắt (lead) project và đưa nó tới thành công. Nhưng bạn đâu có cuốn lịch trống! Bạn lo rằng việc mình thiếu thời gian sẽ đặt project vào rủi ro. Nhưng bạn rất muốn làm việc này và cũng rất muốn đã-làm-xong nó. Nó sẽ là một dòng tuyệt vời trong résumé (sơ yếu lý lịch/CV). Bạn sẽ làm gì?

Hình 4-16 mô tả tác động lên các nguồn lực của bạn. Nghe có vẻ đây là một project sẽ khiến bạn vui và xây dựng những kỹ năng bạn muốn có. Nó cũng có thể là một cú hích cho credibility. Nhưng nếu bạn nhận nó rồi thất bại, điều đó sẽ trông khá tệ cho bạn. Và nó nhiều khả năng sẽ tốn nhiều thời gian hơn mức bạn có sẵn, nên thất bại là một rủi ro có thật.

_(Hình 4-16: Một project khổng lồ và đòi hỏi nhiều công sức mà bạn rất hào hứng muốn bắt đầu.)_

Bạn nên làm gì? Điều đó phụ thuộc vào việc bạn đã sẵn sàng dọn chỗ trống và đốt sạch cái "bếp sau" (back burner) hay chưa. Đây là một cuộc trò chuyện hay nên có với manager của bạn, hoặc với manager của họ: việc có người tiếp tục cải tiến lặp (iterate) trên các quy trình hiện hữu quan trọng đến mức nào? Bạn có đang đánh bóng một thứ vốn đã khá ổn rồi không? Nếu công việc đó thực sự cần, thì có ai bạn có thể bàn giao (hand off) lại được không?

> _**Giải thích:** "back burner" (cái bếp/lò sau) là thành ngữ chỉ những việc được đặt sang một bên, ưu tiên thấp, "để đó tính sau" — ví như cái bếp phía sau trong căn bếp dùng để hâm món nhỏ lửa, trái ngược với "front burner" là việc ưu tiên cao. "Đốt sạch back burner" ý nói dứt khoát bỏ những việc ưu tiên thấp để dọn chỗ cho việc mới._

Tôi nghĩ bạn nên nhận project mới. Tuy nhiên, hãy cẩn thận đừng để mình trôi ngược về với công việc quy trình cũ. Đây là lúc việc đặt các "buổi-không-họp" (nonmeeting) vào lịch của bạn sẽ trở nên cực kỳ quan trọng: nếu lịch của bạn bị định đoạt bởi những gì người khác nhét vào, bạn sẽ chẳng còn thời gian dư cho project của mình. Hãy chặn trước (block out) khoảng thời gian bạn cần cho project, rồi mới để người khác giành lấy thời gian từ phần còn lại.

### Ví Dụ: Tôi Muốn Mình Muốn (Example: I want to want to)

Manager của bạn đã đề nghị bạn dẫn dắt một project. Nó tối quan trọng với công ty, có độ hiện diện cao, và đúng kiểu việc bạn có thể làm rất tốt. Nó lớn hơn bất cứ thứ gì bạn từng làm, và các đồng nghiệp sẽ là một "đội trong mơ" gồm những người bạn thích làm việc cùng và học hỏi từ họ. Chỉ có đúng một vấn đề: bạn chỉ là không muốn làm. Điều đó thật bực bội, bởi trên giấy tờ project này trông tuyệt vời cho sự nghiệp của bạn, một cơ hội tốt mà bạn có thể sẽ hối tiếc nếu bỏ qua. Bạn ước gì mình muốn làm nó, nhưng bạn chỉ là không muốn. Project này cần đúng loại công việc mà bạn đã làm rất nhiều nhưng không thích, còn bạn thì đang khao khát làm một thứ khác — một thứ bạn sẽ làm kém hơn nhưng lại khiến bạn muốn thức dậy đi làm vào mỗi sáng.

Hình 4-17 cho thấy tình huống này. Bạn sẽ làm gì?

_(Hình 4-17: Một cơ hội tuyệt vời… nhưng bạn chỉ là không muốn làm.)_

Nếu bạn cảm thấy tiêu cực mạnh mẽ đến vậy về bất cứ điều gì, hãy chú ý đến cảm giác đó; đừng viện lý lẽ để gạt nó đi. Dù cơ hội có tốt đến đâu, việc nhận lấy nó không phải là bắt buộc.

Trước khi nói không, hãy cân nhắc xem có cách nào để bạn định hình lại project này cho phù hợp hơn với nhu cầu của mình không. Liệu sẽ thú vị hơn với bạn nếu bạn huấn luyện (coach) người khác làm lead, hay tham gia ở một vai trò khác mà vẫn hữu ích cho manager của bạn? Bạn có hứng thú tham gia một tháng để giúp project chuyển động không? Vẫn không sao nếu bạn vẫn không muốn, nhưng hãy nghĩ thấu đáo xem có một biến thể nào sẽ phù hợp hơn không. Cuối cùng, nếu bạn đang tìm kiếm một loại công việc khác, hãy nói với manager của bạn và những người khác trong mạng lưới (network) của bạn, để khi có việc mới xuất hiện họ sẽ nghĩ tới bạn.

## Bảo Vệ Thời Gian Của Bạn (DEFEND YOUR TIME)

Vài năm trước, tôi đang cân nhắc gửi email cho một VP of engineering (phó chủ tịch khối kỹ thuật) để xin lời khuyên. Tôi từng làm việc ngắn ngủi với bà ấy nhiều năm trước và tôi chắc chắn bà ấy sẽ nhớ tôi, nhưng vấn đề tôi đang cố giải quyết lại chẳng liên quan gì đến bà ấy hay tổ chức của bà. Bà chỉ đơn giản là một người tôi quen, người sẽ có một góc nhìn hữu ích. Tôi loay hoay tìm những người ít bận rộn hơn để hỏi, nhưng chẳng nghĩ ra ai. Thế là tôi đem nỗi lo ấy ra than thở với bạn bè trong một nhóm chat: "Mình muốn hỏi bà ấy, nhưng mình biết bà ấy bận. Mà điều đó sẽ thực sự giúp ích. Nhưng mình không muốn bà ấy cảm thấy bị buộc phải giúp mình." Một người bạn cho tôi một lời khuyên mà nhiều năm sau tôi vẫn còn dùng: "Cứ hỏi bà ấy đi. Người ta không lên được tới cấp đó nếu không biết cách bảo vệ thời gian của mình."

Bạn sẽ không thành công trừ phi bạn biết bảo vệ thời gian của mình. Số lượng yêu cầu đặt lên thời gian ấy sẽ tăng lên trong khi số giờ khả dụng vẫn giữ nguyên, vậy nên hãy có chủ đích về những gì bạn ưu tiên.²⁰ Và, khi bạn chọn một project, hãy chắc chắn bạn có đủ những nguồn lực cần thiết để làm tốt công việc.

Trong chương tiếp theo, chúng ta sẽ xem xét việc dẫn dắt các project lớn.

---

²⁰ Số giờ khả dụng thậm chí có thể còn giảm đi. Như Will Larson viết trong một bài mà tôi rất thích của anh ấy, "Work on What Matters" (Làm Việc Trên Những Điều Quan Trọng): "Ngay cả với người tập trung vào sự nghiệp nhất, cuộc đời bạn vẫn sẽ ngập tràn nhiều thứ ngoài công việc: chăm lo cho gia đình, con cái, tập thể dục, làm mentor và làm mentee, sở thích cá nhân, và danh sách cứ thế kéo dài. Đây là dấu hiệu của một cuộc đời phong phú, nhưng một tác dụng phụ là thời gian để làm công việc của bạn sẽ ngày càng khan hiếm khi bạn đi sâu hơn vào sự nghiệp."

## Tóm Tắt (To Recap)

- Đến khi bạn đạt tới cấp staff+, bạn sẽ phần lớn (nhưng có lẽ không hoàn toàn) chịu trách nhiệm chọn lựa công việc của chính mình. Điều này bao gồm việc quyết định mức độ và thời lượng tham gia của bạn vào bất kỳ project nào. Bạn không thể làm mọi thứ, nên bạn sẽ cần chọn lựa những trận chiến của mình (choose your battles).
- Bạn có trách nhiệm chọn công việc vừa phù hợp với nhu cầu cuộc sống và sự nghiệp của mình, vừa thúc đẩy các mục tiêu của công ty.
- Bạn có trách nhiệm quản lý năng lượng của mình.
- Một số project sẽ khiến bạn hạnh phúc hơn những project khác, hoặc cải thiện chất lượng cuộc sống của bạn nhiều hơn.
- Social capital và peer credibility (uy tín trong mắt đồng nghiệp) của bạn là những "tài khoản ngân hàng" mà bạn có thể nạp vào và rút ra. Bạn có thể cho người khác mượn credibility và social capital, nhưng hãy ý thức về việc bạn đang cho ai mượn.
- Kỹ năng đến từ việc nhận lấy các project và từ việc học tập có chủ đích. Hãy chắc chắn bạn đang xây dựng những kỹ năng mà bạn muốn có.
- Hãy giải phóng các nguồn lực của bạn bằng cách trao cho người khác cơ hội phát triển, bao gồm việc khởi động các project rồi bàn giao chúng đi.
- Tập trung đôi khi có nghĩa là nói không. Hãy học cách làm điều đó.


