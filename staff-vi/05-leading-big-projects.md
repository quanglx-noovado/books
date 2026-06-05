# Chương 5 · Leading Big Projects (Dẫn dắt các dự án lớn)

> Bản dịch tiếng Việt sách **"The Staff Engineer's Path"** (Tanya Reilly, O'Reilly 2022). Dịch **đầy đủ, không lược bỏ** (đã qua bước verify đối chiếu); giữ nguyên thuật ngữ ngành/chức danh tiếng Anh (staff engineer, project lead, RFC, scope, stakeholder, RACI…), kèm giải thích _in nghiêng_ ở chỗ cần ngữ cảnh. Dùng cho mục đích học cá nhân.



Điều gì làm nên một project lead xuất sắc? Hiếm khi đó là sự thiên tài: đó là sự bền bỉ, lòng can đảm, và sẵn sàng nói chuyện với người khác. Chắc chắn, sẽ có những lúc bạn cần nghĩ ra một giải pháp xuất sắc và đầy cảm hứng. Nhưng thông thường, lý do khiến một project trở nên khó khăn không phải vì bạn đang đẩy lùi giới hạn của công nghệ, mà vì bạn đang phải xoay xở với sự mơ hồ: phương hướng không rõ ràng; những con người lộn xộn, phức tạp; hay những legacy system (hệ thống cũ kế thừa) có hành vi mà bạn không thể đoán trước. Khi một project liên quan đến nhiều team; có những quyết định lớn, đầy rủi ro dọc đường đi; hoặc đơn giản là lộn xộn và rối rắm, nó cần một technical lead (người dẫn dắt về mặt kỹ thuật) chịu bám trụ với nó, tin rằng các vấn đề rồi sẽ giải quyết được, và có thể xử lý được sự phức tạp. Người đó thường là một staff engineer.

## Vòng Đời Của Một Project (The Life of a Project)

Trong chương này, chúng ta sẽ xem xét vòng đời của một project lớn và khó. Dù project có muôn hình vạn trạng, như ta đã thấy ở Chương 4, tôi sẽ tập trung vào loại project kéo dài ít nhất vài tháng và cần sự đóng góp công sức từ nhiều team. Vì mục đích của chương này, tôi sẽ giả định rằng bạn là technical lead được chỉ định của project, có lẽ ủy quyền lại cho một số sublead (người phụ trách phụ) của những phần nhỏ hơn. Tôi sẽ giả định rằng không ai đang làm việc trong project báo cáo trực tiếp cho bạn, nhưng dù vậy bạn vẫn được kỳ vọng phải mang lại kết quả. Có lẽ còn có những người lãnh đạo khác tham gia: bạn có thể có những người đồng cấp là project manager (người quản lý dự án) hoặc product manager (người quản lý sản phẩm), và có thể có vài engineering manager (người quản lý kỹ sư), mỗi người có một team làm việc trong mảng riêng của họ.[^1] Nhưng, với tư cách là lead, bạn chịu trách nhiệm về kết quả. Điều đó có nghĩa là

[^1]: Tôi sẽ dùng từ "project manager" xuyên suốt chương này, nhưng bạn có thể làm việc với một program manager (người quản lý chương trình — thường là người chịu trách nhiệm cho nhiều project có chung một mục tiêu). Đôi khi bạn sẽ thấy chức danh technical program manager (TPM). Vì mục đích của chương này, cứ giả định rằng tôi đang nói về một người ở bất kỳ vai trò nào trong số đó, và rằng họ có tổ chức siêu phàm và đầy năng lực trong việc bàn giao sản phẩm.

bạn đang suy nghĩ về toàn bộ vấn đề, bao gồm cả những phần nằm trong các khe nứt giữa các team và những phần thật ra chẳng phải việc của riêng ai.[^2]

[^2]: Nếu bạn đã bỏ qua Chương 2, hãy cứ tưởng tượng các team và các tổ chức như những mảng kiến tạo địa chất đang dịch chuyển va chạm vào nhau, với ma sát và sự bất ổn ở nơi các mảng gặp nhau.

Chúng ta sẽ bắt đầu từ trước cả khi project chính thức khởi động, khi bạn đang nhìn vào một mớ những việc cần làm rộng lớn, chưa được vạch ra trên bản đồ, và rất có thể là quá tải. Chúng ta sẽ đi qua một số kỹ thuật để nắm bắt được toàn cảnh và hiểu rõ tất cả. Và chúng ta sẽ bàn về việc tạo dựng những kiểu quan hệ mà ở đó bạn chia sẻ thông tin và giúp đỡ lẫn nhau thay vì cạnh tranh.

Sau đó, chúng ta sẽ thiết lập project này để đi đến thành công theo cách mà một project manager sẽ làm: suy nghĩ thấu đáo về các deliverable (sản phẩm bàn giao) và milestone (cột mốc), đặt ra kỳ vọng (bao gồm cả kỳ vọng của chính bạn), xác định mục tiêu, bổ sung tính trách nhiệm (accountability) và cấu trúc, xác định các vai trò, và—công cụ số một để thành công—viết mọi thứ ra giấy.

Sau khi project đã được thiết lập và chạy trơn tru, chúng ta sẽ xem xét cách dẫn dắt nó. Bạn đã có một đích đến, và bạn sẽ cần rẽ vài khúc và điều chỉnh hướng đi để đến được đó. Tôi sẽ bàn về việc khám phá không gian giải pháp (solution space), bao gồm việc đóng khung công việc (framing the work), chia nhỏ vấn đề, và xây dựng các mô hình tư duy (mental model) xoay quanh nó. Khi một project lớn đến mức không một cá nhân nào có thể theo dõi hết mọi chi tiết, lối kể chuyện (narrative) trở nên tối quan trọng. Chúng ta sẽ xem xét một số cạm bẫy thường gặp mà bạn có thể đối mặt trong quá trình thiết kế, viết code, và ra những quyết định lớn. Chương này kết thúc ở việc nhận diện những chướng ngại trên đường đi—những xung đột, sự lệch hướng (misalignment), hay những thay đổi về đích đến, và làm thế nào để giao tiếp một cách rõ ràng trong lúc bạn lèo lái vượt qua chúng.

Chúng ta sẽ không bàn về phần kết thúc của project cho đến Chương 6, nhưng giờ thì, hãy bắt đầu từ chính điểm khởi đầu.

## Khởi Đầu Của Một Project (The Start of a Project)

Khởi đầu của một project có thể hỗn loạn, khi mọi người lượn quanh cố gắng tìm hiểu xem tất cả họ đang làm gì và ai là người phụ trách. Xin chúc mừng: với tư cách là technical lead, bạn chính là người phụ trách. Đại loại là vậy.

Những người khác trong project không phải là cấp dưới trực tiếp của bạn, và họ vẫn đang nhận chỉ thị từ manager của họ. Bạn có…có lẽ?…một sứ mệnh (mandate) phải hoàn thành điều gì đó. Nhưng có khả năng là chưa phải ai cũng đồng ý về việc sứ mệnh đó là gì, hay liệu họ có phải giúp bạn thực hiện nó hay không. Nếu có nhiều manager hoặc director khác nhau tham gia, có thể sẽ không rõ ràng việc bạn chịu trách nhiệm về cái gì và họ kỳ vọng mình sở hữu cái gì. Có thể có những senior engineer khác trong project, thậm chí có người còn senior hơn bạn. Họ có phải đi theo sự dẫn dắt của bạn không? Bạn có phải tiếp thu lời khuyên của họ không?

### Nếu Bạn Đang Cảm Thấy Quá Tải… (If You're Feeling Overwhelmed…)

Có thể bạn đang gia nhập một project đã tồn tại sẵn, với tất cả lịch sử, các quyết định, những động lực tính cách (personality dynamics) và tài liệu của nó. Có thể project mới toanh, nhưng đã có sẵn những yêu cầu chi tiết, một project spec (bản đặc tả dự án), các milestone, và một danh sách được ghi chép đầy đủ các stakeholder (bên liên quan) đang háo hức. Hoặc cũng có thể chỉ có vài dòng nguệch ngoạc trên bảng trắng, hay—một cách thường gây bực bội—một mớ những chuỗi email dài lê thê (mà có những email bạn còn chẳng được cc) cuối cùng dẫn đến việc một director quyết định cấp ngân sách cho một project để giải quyết một vấn đề được trình bày kém cỏi, chưa được xác định phạm vi (unscoped). Gần như chắc chắn sẽ có những người khác muốn cho bạn ý kiến của họ về vấn đề đó, và có thể có những deadline sát nút mà bạn muốn xử lý trước. Tất cả những điều này ập đến trước cả khi bạn thật sự nắm được project này để làm gì, vai trò của bạn là gì, và liệu tất cả các bạn có đồng thuận về điều mình đang cố gắng đạt được hay không. Có quá nhiều thứ phải nghĩ.

Bạn làm gì đây? Bạn còn biết bắt đầu từ đâu? Hãy bắt đầu từ chính cảm giác quá tải đó.

Cảm thấy quá tải khi bắt đầu một project là điều bình thường. Phải mất thời gian và năng lượng để xây dựng những tấm bản đồ tư duy giúp bạn điều hướng qua tất cả, và ở thời điểm khởi đầu project, nó có thể cảm thấy vượt quá khả năng xoay xở của bạn. Nhưng, theo lời của Polina Giralt, bạn tôi, "cái cảm giác khó chịu đó gọi là sự học hỏi." Quản lý sự khó chịu đó là một kỹ năng bạn có thể học được.

Bạn thậm chí có thể thấy mình đang nghĩ rằng mình bị đặt vào vị trí này do nhầm lẫn, hoặc rằng project này quá khó so với mình, vật lộn với nỗi sợ rằng mình sẽ làm người khác thất vọng hoặc thất bại trước bàn dân thiên hạ: một hiện tượng phổ biến được gọi là hội chứng kẻ mạo danh (imposter syndrome). Sự quá tải về cảm xúc có thể cản trở việc tiếp thu kiến thức, thậm chí ảnh hưởng đến hiệu suất làm việc của bạn, khiến cho hội chứng kẻ mạo danh gần như tự ứng nghiệm.

> _**Giải thích:** "Hội chứng kẻ mạo danh" (imposter syndrome) là cảm giác mình không thực sự giỏi như người khác tưởng, rằng thành công của mình chỉ là nhờ may mắn, và sớm muộn cũng sẽ bị "lật tẩy". Ví dụ đời thực: một kỹ sư vừa được thăng chức nhưng cứ thấp thỏm lo sợ "chắc người ta chọn nhầm mình rồi", dù thực tế năng lực hoàn toàn xứng đáng._

Những cảm giác này có thể là một tín hiệu cho thấy bạn đang cạn kiệt một trong những nguồn lực (resource) mà ta đã nói ở Chương 4. Nếu bạn đã dùng hết năng lượng, bạn đang thiếu thời gian, hoặc bạn cảm thấy mình không có đủ kỹ năng để làm điều cần làm, điều đó có thể biểu hiện ra thành căng thẳng và lo âu. Hãy tự kiểm tra lại bản thân và tự hỏi liệu có nguồn lực nào của mình đang ở mức đáng lo ngại không.[^3] Có việc gì bạn có thể làm để có thêm thời gian, thêm năng lượng, hay xây dựng thêm kỹ năng không? Có ai có thể giúp được không?

[^3]: Hãy kiểm tra cả những nhu cầu sinh học của bạn nữa. Không phải tôi định xen vào chuyện riêng của bạn đâu, nhưng rất nhiều người trong ngành của chúng ta đang thiếu ngủ. Bạn có thiếu ngủ không? Giấc ngủ xây dựng sự bền bỉ, ý chí và năng lượng đấy! Tuyệt vời lắm. Mà lần cuối cùng bạn uống một cốc nước là khi nào vậy?

Bạn cũng có thể thử nghĩ xem công việc này sẽ ra sao nếu là người khác đang làm nó. George Mauer, director of engineering tại findhelp.org, kể với tôi rằng anh từng cảm thấy hội chứng kẻ mạo danh, cho đến khi anh nhận ra "99% mọi người chẳng biết rõ hơn tôi là phải làm gì." Có thể bạn đang vừa làm vừa mò mẫm xem mình đang làm gì, nhưng này, mọi người khác cũng vậy mà! Chỉ có mình tôi thấy thế thôi, hay điều đó thực sự rất đáng an ủi? Bất kể ai đang làm project này, họ cũng sẽ thấy nó khó khăn thôi.

Cái khó chính là điểm mấu chốt. Tôi nhận ra rằng mình có thể xử lý được sự mơ hồ khi tôi thấm nhuần rằng đây vốn dĩ là bản chất của công việc. Nếu nó không lộn xộn và khó khăn, thì người ta đã chẳng cần đến bạn. Vậy nên, đúng vậy, bạn đang làm một việc khó ở đây và bạn có thể sẽ phạm sai lầm, nhưng ai đó phải làm thôi. Công việc ở đây là trở thành người đủ dũng cảm để phạm sai lầm—và nhận trách nhiệm về sai lầm đó. Bạn đã chẳng thể đi đến điểm này trong sự nghiệp nếu không có uy tín (credibility) và vốn xã hội (social capital). Một sai lầm sẽ không hủy hoại bạn. Mười sai lầm sẽ không hủy hoại bạn. Thực tế, sai lầm chính là cách chúng ta học hỏi. Mọi chuyện rồi sẽ ổn thôi.

Đây là năm việc bạn có thể làm để khiến một project mới bớt quá tải hơn một chút:

#### Tạo một mỏ neo cho chính mình (Create an anchor for yourself)

Đây là cách tôi bắt đầu, bất kể quy mô project lớn hay nhỏ: tôi tạo một tài liệu, chỉ dành riêng cho mình, đóng vai trò như một phần bộ não nằm bên ngoài của tôi trong suốt thời gian làm project. Nó sẽ chứa đầy những điều bất định và tin đồn, những đầu mối cần lần theo, những lời nhắc nhở, các gạch đầu dòng, các việc cần làm (to-do), và các danh sách. Khi tôi không chắc tiếp theo nên làm gì, tôi sẽ quay lại tài liệu đó và xem cái-tôi-trong-quá-khứ đã nghĩ điều gì là quan trọng. Việc nhét tuyệt đối mọi thứ vào cùng một chỗ ít nhất cũng loại bỏ được vấn đề "Mình đã ghi cái đó ở đâu ấy nhỉ?".

#### Nói chuyện với project sponsor của bạn (Talk to your project sponsor)

Hãy hiểu rõ ai là người sponsor (bảo trợ) cho project này và họ sẽ muốn bạn làm gì cho họ. Sau đó hãy thu xếp ít thời gian với họ. Hãy chuẩn bị kỹ trước khi gặp, với một bản mô tả rõ ràng (lý tưởng nhất là dạng viết) về điều bạn nghĩ họ đang hy vọng đạt được từ project và thành công trông như thế nào. Hỏi xem họ có đồng ý không. Nếu họ không đồng ý, hoặc nếu có bất kỳ sự mơ hồ nào, hãy ghi lại những gì họ nói với bạn và kiểm tra lại để chắc rằng bạn đã hiểu đúng. Việc hiểu sai sứ mệnh dễ xảy ra một cách đáng ngạc nhiên, đặc biệt là ở giai đoạn đầu của project, và một cuộc trò chuyện với project sponsor có thể xác nhận rằng bạn đang đi đúng đường (điều này luôn khiến ta yên tâm). Đây cũng là thời điểm tốt để làm sáng tỏ mọi nhập nhằng về việc vai trò của bạn sẽ là gì và bạn nên mang các cập nhật về project (project update) đến cho ai.

Tùy vào project sponsor, có thể bạn được tiếp cận họ thường xuyên, hoặc có thể bạn chỉ có được một cuộc trò chuyện duy nhất rồi sau đó bặt vô âm tín suốt nhiều tháng (một kiểu làm việc kinh khủng, nhưng nó vẫn xảy ra). Bạn càng ít có dịp nói chuyện với họ, thì việc lấy được toàn bộ thông tin ngay từ đầu lại càng tối quan trọng.

#### Quyết định ai là người được nhận sự bất định của bạn (Decide who gets your uncertainty)

Hãy nghĩ xem bạn sẽ nói chuyện với ai khi project trở nên khó khăn và bạn cảm thấy đuối sức, ngợp trên mức khả năng của mình. Những junior engineer (kỹ sư mới vào nghề) của bạn không phải là người phù hợp đâu! Dù bạn có thể và nên cởi mở với họ về một số khó khăn phía trước, nhưng họ đang trông cậy vào bạn để có cảm giác an toàn và ổn định. Đúng, bạn nên cho những đồng nghiệp ít kinh nghiệm hơn thấy rằng những người senior cũng đang học hỏi, nhưng đừng để nỗi sợ của bạn tràn sang họ. Một phần công việc của bạn sẽ là gỡ bỏ căng thẳng cho họ, biến đây thành một project mang lại cho họ chất lượng cuộc sống, kỹ năng, năng lượng, uy tín, và vốn xã hội.

Điều đó không có nghĩa là bạn nên một mình gánh hết những nỗi lo của mình. Hãy cố tìm ít nhất một người mà bạn có thể cởi mở và bộc lộ sự không chắc chắn của mình. Người đó có thể là manager của bạn, một người mentor (cố vấn), hoặc một người ngang hàng (peer): những staff engineer peer mà tôi đã bàn ở Chương 2 có thể là lựa chọn hoàn hảo ở đây. Hãy chọn một người làm "bệ phản hồi" (sounding board) chịu lắng nghe, công nhận cảm xúc của bạn, và nói "Ừ, mấy thứ này với tôi cũng khó đấy" thay vì một người không bao giờ chịu thừa nhận điểm yếu hoặc chỉ chăm chăm giải quyết hộ vấn đề của bạn. Và, dĩ nhiên, hãy là người đó cho họ hoặc cho người khác nữa.

> _**Giải thích:** "Sounding board" vốn là tấm phản âm trong nhạc cụ hay khán phòng, giúp dội âm thanh lại. Ở đây nó nghĩa là một người bạn có thể đem ý tưởng/nỗi lo ra "nói thử" để nghe phản hồi và sắp xếp lại suy nghĩ — giống như khi bạn kể vấn đề cho một người bạn thân, chưa cần họ giải quyết gì, chỉ cần nói ra thành lời là đã thấy sáng tỏ hơn._

#### Tự thưởng cho mình một chiến thắng (Give yourself a win)

Nếu vấn đề vẫn còn quá lớn, hãy nhắm tới việc thực hiện một bước đi, bất kỳ bước nào, giúp bạn giành lại được chút quyền kiểm soát đối với nó. Nói chuyện với một người. Vẽ một bức tranh. Tạo một tài liệu. Mô tả vấn đề cho người khác nghe. Theo một nghĩa nào đó, khởi đầu project lại chính là lúc dễ dàng nhất để không biết mọi thứ. Bạn có thể mở đầu bất kỳ phát biểu nào bằng câu "Tôi mới làm cái này, nên cứ nói nếu tôi hiểu sai nhé, nhưng đây là điều tôi nghĩ chúng ta đang làm" và học hỏi được rất nhiều. Về sau, việc không biết một điều gì đó sẽ trở nên tốn kém hơn một chút về mặt nhận thức, hoặc thậm chí có thể cảm thấy hơi ngượng. (Mà thật ra chẳng có gì ngượng cả! Học hỏi tuyệt vời mà!) Đừng lãng phí khoảng thời gian ngắn ngủi mà việc không biết là điều dễ dàng.

#### Tận dụng thế mạnh của bạn (Use your strengths)

Bạn còn nhớ chứ, khi chúng ta bàn về chiến lược (strategy) ở Chương 3, tôi đã nói rằng bạn nên xây dựng chiến lược xoay quanh những lợi thế của mình? Điều đó cũng đúng ở đây. Bạn sẽ muốn rót thật nhiều thông tin vào não mình một cách hiệu quả nhất có thể, vậy nên hãy dùng những cơ bắp cốt lõi của bạn. Nếu bạn thoải mái nhất với code, hãy nhảy vào code. Nếu bạn có xu hướng tìm đến các mối quan hệ trước tiên, hãy nói chuyện với mọi người. Nếu bạn là người thích đọc, hãy đi lấy các tài liệu. Có lẽ điểm xuất phát ưa thích của bạn sẽ không cho bạn tất cả thông tin mình cần, nhưng nó sẽ là một nơi khởi đầu tốt để bắt đầu thuyết phục bộ não của bạn rằng đây cũng chỉ là một project bình thường khác mà thôi. Nghiêm túc đấy, bạn làm được mà.


## Xây Dựng Bối Cảnh (BUILDING CONTEXT)

Khởi đầu của một dự án sẽ đầy rẫy sự mơ hồ. Bạn có thể tạo ra góc nhìn, cho chính mình và cho người khác, bằng cách thực hiện một bài tập vẽ bản đồ giống như chúng ta đã làm ở Chapter 2. Điều đó có nghĩa là xây dựng tấm bản đồ định vị (locator map) của bạn: đặt công việc vào đúng bối cảnh; hiểu được các mục tiêu, ràng buộc và lịch sử của dự án; và làm rõ nó gắn kết trở lại với các mục tiêu kinh doanh như thế nào. Nó cũng có nghĩa là điền đầy đủ tấm bản đồ địa hình (topographical map) của bạn: nhận diện địa hình mà bạn đang băng qua và chính trị nội bộ ở đó, cách những người trong dự án thích làm việc, và cách các quyết định sẽ được đưa ra. Và tất nhiên bạn sẽ cần một tấm bản đồ kho báu (treasure map) cho thấy tất cả các bạn đang đi về đâu và những milestone (cột mốc) nào bạn sẽ dừng chân dọc đường.

Dưới đây là một số điểm bối cảnh mà bạn sẽ cần làm rõ cho chính mình và cho mọi người khác:

### Mục Tiêu (Goals)

Tại sao bạn lại làm dự án này? Trong tất cả các mục tiêu kinh doanh khả dĩ, các khoản đầu tư kỹ thuật, và những công việc còn tồn đọng, tại sao đây lại là cái đang được triển khai? Chữ "tại sao" sẽ là động lực và là kim chỉ nam xuyên suốt dự án. Nếu bạn lao vào làm một việc gì đó mà không biết tại sao, nhiều khả năng bạn sẽ làm sai. Bạn có thể hoàn thành công việc mà không hề giải quyết được vấn đề thực sự mà bạn vốn được giao để giải quyết. Tôi sẽ nói thêm về hiện tượng này ở Chapter 6.

Việc hiểu được chữ "tại sao" thậm chí có thể khiến bạn bác bỏ tiền đề của dự án: nếu dự án mà bạn được giao dẫn dắt thực ra sẽ không đạt được mục tiêu, thì hoàn thành nó sẽ chỉ là lãng phí thời gian của tất cả mọi người. Tốt hơn là phát hiện ra điều đó từ sớm.

### Nhu Cầu Của Khách Hàng (Customer needs)

Một câu chuyện tôi hay kể là về tuần đầu tiên của tôi trong một team hạ tầng (infrastructure) mới. Một thành viên trong team mô tả một dự án mà họ đang làm, nâng cấp một hệ thống nào đó để mở ra một tính năng mới. Anh ấy nói, một team khác cần tính năng này. "Tại sao họ cần nó?" tôi hỏi, mừng vì có cơ hội tìm hiểu tình hình. "Có thể họ không cần," anh ấy nói. "Chúng tôi nghĩ là họ cần, nhưng chúng tôi không có cách nào để biết chắc cả." Hai team này ngồi trong cùng một tòa nhà, trên cùng một tầng.

Ngay cả với dự án nội bộ nhất, bạn vẫn có "khách hàng": sẽ có ai đó dùng những thứ mà bạn tạo ra. Đôi khi chính bạn sẽ là khách hàng của mình. Phần lớn thời gian thì đó sẽ là những người khác. Nếu bạn không hiểu khách hàng của mình cần gì, bạn sẽ không xây dựng đúng thứ cần xây dựng. Và nếu bạn không có product manager, thì nhiều khả năng chính bạn phải chịu trách nhiệm tìm ra những nhu cầu đó là gì. Điều đó có nghĩa là phải nói chuyện với khách hàng của bạn và lắng nghe những gì họ đáp lại.

Product management là một bộ môn rộng lớn và khó, và không dễ gì hiểu được người dùng của bạn thực sự muốn gì — trái ngược với những gì họ nói với bạn.⁴ Việc đó cần thời gian, nên hãy dành ngân sách thời gian cho nó. Hãy đề nghị một người dùng cho bạn quan sát họ sử dụng phần mềm mà bạn đang thay thế. Hãy đề nghị người dùng nội bộ mô tả API mà họ ước gì mình có, hoặc cho họ xem một bản phác thảo giao diện mà bạn nghĩ họ muốn và quan sát cách họ tương tác với nó. Đừng tự lấp đầy trong đầu mình bằng những gì bạn ước gì họ đã nói; hãy lắng nghe những phản hồi thực sự của họ. Cố gắng đừng dùng thuật ngữ chuyên ngành (jargon), vì người ta có thể cảm thấy bị áp đảo và không muốn thừa nhận rằng họ không hiểu. Nếu bạn đủ may mắn có những UX researcher trong team chuyên nghiên cứu trải nghiệm khách hàng, hãy chắc chắn đọc các kết quả nghiên cứu của họ, nói chuyện với họ, và cố gắng quan sát vài buổi phỏng vấn người dùng.

Ngay cả khi bạn có product manager, điều đó không có nghĩa là bạn được phép phớt lờ khách hàng của mình! Tôi rất thích những cuộc trò chuyện với các product manager mà Gergely Orosz, tác giả của newsletter The Pragmatic Engineer, tổng hợp trong bài viết "Working with Product Managers: Advice from PMs" (Làm việc với các Product Manager: Lời khuyên từ chính các PM), đặc biệt là nhận xét của Ebi Atawodi rằng "Bạn cũng là 'sản phẩm.'" Atawodi chỉ ra rằng các team kỹ thuật cũng nên ám ảnh về khách hàng y như các team sản phẩm, quan tâm đến bối cảnh kinh doanh, các chỉ số then chốt, và trải nghiệm khách hàng.

### Các Chỉ Số Thành Công (Success metrics)

Hãy mô tả cách bạn sẽ đo lường sự thành công của mình. Nếu bạn đang tạo ra một tính năng mới, có thể đã có sẵn một cách thức được đề xuất để đo lường thành công, chẳng hạn như một product requirements document (PRD — tài liệu yêu cầu sản phẩm). Nếu chưa có, có thể bạn sẽ phải tự đề xuất các chỉ số của riêng mình. Dù theo cách nào, bạn cũng cần đảm bảo rằng sponsor của bạn và bất kỳ lead nào khác trong dự án đều đồng thuận về chúng.

Các chỉ số thành công không phải lúc nào cũng hiển nhiên. Các dự án phần mềm đôi khi ngầm đo lường tiến độ bằng việc đã viết được bao nhiêu dòng code, nhưng sự tồn tại của code chẳng nói lên được gì về việc liệu có vấn đề nào thực sự được giải quyết hay không. Trong một số trường hợp, thành công thực sự sẽ đến từ việc xóa bớt các dòng code. Hãy nghĩ xem thành công sẽ thực sự trông như thế nào đối với dự án của bạn. Liệu nó có nghĩa là nhiều doanh thu hơn từ người dùng, ít sự cố (outage) hơn, hay một quy trình tốn ít thời gian hơn? Có một chỉ số khách quan nào bạn có thể thiết lập ngay bây giờ để cho phép bạn so sánh trước và sau không? Trong bài keynote tại Kubecon của mình, "The Challenges of Migrating 150+ Microservices to Kubernetes" (Những Thách Thức Khi Di Cư Hơn 150 Microservice Sang Kubernetes), chuyên gia về microservices Sarah Wells đã nói về việc đánh giá thành công của một cuộc di cư (migration) theo hai cách có thể đo lường được: lượng thời gian bỏ ra để giữ cho cluster khỏe mạnh, và số lượng những tin nhắn mỉa mai của các thành viên team trên Slack về những chức năng không hoạt động như mong đợi.

Nếu chính bạn là người khởi xướng dự án, hãy càng kỷ luật hơn nữa trong việc định nghĩa các chỉ số thành công. Nếu uy tín (credibility) và vốn xã hội (social capital) của bạn mạnh, đôi khi bạn có thể thuyết phục người khác ủng hộ một dự án dựa trên niềm tin của họ vào bạn, hoặc bằng một tài liệu thuyết phục hay một bài phát biểu truyền cảm hứng. Nhưng bạn không thể chắc chắn rằng mình đúng! Hãy đối xử với chính những ý tưởng của mình bằng sự hoài nghi lớn nhất và nhanh chóng thiết lập những mục tiêu thực tế, đo lường được, để bạn có thể thấy dự án đang đi theo xu hướng nào. Như Chapter 4 đã giải thích, uy tín và vốn xã hội của bạn có thể đi xuống chứ không chỉ đi lên. Đừng dựa vào chúng như động lực duy nhất để duy trì dự án.

### Sponsor, Stakeholder Và Khách Hàng (Sponsors, stakeholders, and customers)

Ai muốn dự án này và ai đang chi tiền cho nó? Ai là những khách hàng chính của dự án? Họ là người nội bộ hay bên ngoài? Họ muốn gì? Có người trung gian nào nằm giữa bạn và sponsor ban đầu của dự án không? Nếu có một product requirements document, tất cả những điều này có thể đã được nêu rõ, nhưng bạn có thể vẫn phải tự làm rõ ai là khách hàng đầu tiên hoặc stakeholder (bên liên quan) chính của mình, họ hy vọng thấy được gì từ bạn, và vào lúc nào. Nếu động lực thúc đẩy công việc đến từ chính bạn, thì có thể bạn sẽ phải chịu trách nhiệm liên tục biện minh cho dự án và đảm bảo nó tiếp tục được cấp vốn. Sẽ dễ "bán" giá trị của công việc hơn nếu bạn có thể tìm thấy những người khác cũng muốn nó.

### Các Ràng Buộc Cố Định (Fixed constraints)

Có lẽ tồn tại đâu đó một vài vị trí kỹ thuật cấp cao mà bạn có thể bước vào và bắt đầu giải quyết những vấn đề lớn, không bị giới hạn bởi ngân sách, thời gian, những con người khó chịu, hay những khía cạnh phiền toái khác của thực tế. Tuy nhiên, tôi chưa từng thấy một vị trí nào như vậy. Thông thường bạn sẽ bị ràng buộc theo cách này hay cách khác: hãy hiểu những ràng buộc đó là gì. Có những deadline (hạn chót) tuyệt đối không thể dời được không? Bạn có ngân sách không? Có những team mà bạn phụ thuộc vào nhưng có thể quá bận để giúp bạn, hoặc những thành phần hệ thống mà bạn sẽ không thể dùng được không? Liệu bạn có phải làm việc với những con người khó chịu không?

Hiểu được các ràng buộc của mình sẽ định hình kỳ vọng của chính bạn và của cả người khác nữa. Có một sự khác biệt rất lớn giữa "ship một tính năng" và "ship một tính năng mà không có đủ kỹ sư và với hai stakeholder bất đồng về hướng đi." Tương tự, tạo ra một nền tảng (platform) nội bộ cho những team đang háo hức muốn beta test nó là một dự án hoàn toàn khác với việc cố thuyết phục cả trăm kỹ sư di cư sang một hệ thống mới mà họ ghét. Hãy mô tả thực tế của tình huống bạn đang ở trong đó, để bạn không phải dành toàn bộ thời gian để bực bội với thực tế vì nó không như bạn mong muốn.⁵

### Rủi Ro (Risks)

Đây là một dự án kiểu "moonshot" hay "roofshot"? Nó có cảm giác đồ sộ và đầy khát vọng, hay chỉ là một bước đi khá thẳng thắn đúng hướng? Trong một thế giới lý tưởng, mọi người trong dự án sẽ hoàn thành phần việc của riêng họ trong sự đồng bộ hoàn hảo, với thời gian và năng lượng luôn sẵn có một cách dễ dự đoán (và lý tưởng nhất là kèm theo một cú hích cho uy tín, kỹ năng, chất lượng cuộc sống và vốn xã hội dọc đường đi!). Thực tế là sẽ có những thứ trục trặc, và dự án càng tham vọng thì càng nhiều rủi ro. Hãy cố dự đoán một số rủi ro. Điều gì có thể xảy ra khiến bạn không kịp đạt mục tiêu đúng deadline? Có những ẩn số, những phụ thuộc (dependency), những nhân vật then chốt mà nếu họ nghỉ việc sẽ khiến dự án sụp đổ không? Bạn có thể giảm thiểu rủi ro bằng cách làm rõ những vùng bất định của mình. Bạn không biết điều gì, và bạn có thể áp dụng những cách tiếp cận nào để khiến những điều đó bớt mơ hồ đi? Đây có phải kiểu việc mà bạn có thể làm prototype (bản mẫu) không?

> _**Giải thích:** "Moonshot" (cú bắn lên Mặt Trăng) chỉ một mục tiêu cực kỳ tham vọng, gần như viển vông, rủi ro cao nhưng nếu thành công thì đột phá lớn — như chương trình Apollo đưa người lên Mặt Trăng. "Roofshot" (cú ném lên mái nhà) ngược lại, chỉ một mục tiêu khiêm tốn, chắc chắn đạt được, một bước tiến vững chắc và an toàn. Ví dụ đời thực: "moonshot" giống như đặt mục tiêu mở chuỗi 100 cửa hàng trong một năm, còn "roofshot" là mở thêm 2 cửa hàng ở khu vực đã quen thuộc._

Liệu trước đây đã có ai làm kiểu dự án này chưa? Một trong những rủi ro phổ biến nhất là nỗi sợ công sức bị lãng phí, sợ tạo ra một thứ rốt cuộc chẳng bao giờ được dùng đến. Nếu bạn thực hiện những thay đổi nhỏ, lặp đi lặp lại (iterative) một cách thường xuyên, bạn sẽ có cơ hội nhận được phản hồi của người dùng và điều chỉnh lại hướng đi tốt hơn (hoặc thậm chí hủy bỏ dự án sớm; chúng ta sẽ xem xét kỹ hơn điều này ở Chapter 6) so với khi bạn chỉ có một lần phát hành duy nhất kiểu được-ăn-cả-ngã-về-không ở cuối.

### Lịch Sử (History)

Ngay cả khi đây là một dự án hoàn toàn mới, vẫn sẽ có một số bối cảnh lịch sử mà bạn cần biết. Ý tưởng cho dự án này đến từ đâu? Nó đã được công bố trong một cuộc họp toàn công ty (all-hands) hay một email nào đó vốn đã tạo ra những kỳ vọng chưa? Nếu dự án không hoàn toàn mới, lịch sử của nó có thể mờ mịt và nhiều rắc rối. Khi đã có những team từng thử và thất bại trong việc giải quyết một vấn đề, có thể sẽ còn sót lại những thành phần (component) mà bạn được kỳ vọng phải dùng hoặc xây dựng tiếp lên trên, hoặc có những người dùng hiện hữu với các tình huống sử dụng (use case) kỳ quặc muốn bạn tiếp tục hỗ trợ họ. Bạn cũng có thể đối mặt với sự bực dọc và cáu kỉnh từ những người đã từng thử và thất bại, và bạn sẽ cần tiến hành hết sức cẩn thận nếu muốn khơi lại sự nhiệt tình của họ một lần nữa.

Nếu bạn là người mới đến với một dự án đã có sẵn, đừng cứ thế nhảy vào. Hãy trò chuyện thật nhiều. Hãy tìm hiểu xem có những hệ thống xây dựng dang dở nào mà bạn sẽ phải dùng, phải lách qua, hoặc phải dọn dẹp trước khi có thể bắt đầu tạo ra một giải pháp mới. Hãy hiểu những cảm xúc và kỳ vọng của mọi người, và học hỏi từ kinh nghiệm của họ. Hãy nhớ lại nguyên tắc trong cộng đồng principal engineer của Amazon mà tôi đã đề cập ở Chapter 2: "Tôn trọng những gì đã có trước đó."

### Đội Ngũ (Team)

Tùy thuộc vào quy mô của dự án, bạn có thể có một vài nhân vật then chốt để làm quen, hoặc cả một dàn nhân sự khổng lồ gồm các thành viên team, lead, stakeholder, khách hàng, và những người ở các vị trí lân cận — một số người ảnh hưởng đến hướng đi của bạn, một số sẽ đưa ra những quyết định mà bạn buộc phải phản ứng theo, và một số người bạn sẽ chẳng bao giờ nói chuyện trực tiếp. Cũng sẽ có những người khác ở các vị trí lãnh đạo.

Nếu bạn là lead của một dự án chỉ gồm một team, có lẽ bạn sẽ thường xuyên trò chuyện với tất cả mọi người trong team đó. Với một dự án lớn hơn có nhiều team tham gia, bạn sẽ cần một người liên hệ (contact person) ở mỗi team. Với những dự án còn lớn hơn nữa, bạn có thể có một sublead (lead phụ trách một mảng) trong mỗi khu vực (xem Hình 5-1). Hoặc cũng có thể dự án của bạn chỉ là một phần của một dự án rộng lớn hơn và chính bạn sẽ là một sublead.

_(Hình 5-1: Với tư cách là project lead (nút gốc của cây này), bạn có thể có những người liên hệ hoặc các sublead ở mỗi team trong số nhiều team khác. Một số sublead đó lại có thể đang điều phối công việc cho các sublead của riêng họ.)_

Việc xây dựng những mối quan hệ làm việc tốt với tất cả các lãnh đạo khác và hỗ trợ lẫn nhau là điều tối quan trọng. Đừng phí thời gian vào những cuộc tranh giành quyền lực. Bạn sẽ có nhiều khả năng đạt được những mục tiêu chung hơn nếu các bạn làm việc ăn ý với nhau, và tất nhiên công việc cũng sẽ là một hành trình dễ chịu hơn nhiều (chất lượng cuộc sống cao hơn, năng lượng dồi dào hơn!) khi bạn hòa hợp với những người xung quanh. Đáng tiếc là, việc có nhiều lãnh đạo thường đồng nghĩa với những kỳ vọng không rõ ràng về việc ai làm gì — một nguồn gốc phổ biến của xung đột. Hãy hiểu rõ ai là các lãnh đạo, họ tham gia vào dự án như thế nào, và họ kỳ vọng đảm nhận vai trò gì.

---

⁴ Mặc dù gần như chắc chắn là chuyện hư cấu, có một câu nói được gán cho Henry Ford về chiếc Model T minh họa cho việc những người ở các lĩnh vực khác nhau có thể thất bại trong giao tiếp như thế nào: "Nếu tôi hỏi mọi người họ muốn gì, hẳn họ sẽ trả lời là những con ngựa chạy nhanh hơn."

⁵ Có lẽ không cần phải nói, nhưng hãy khéo léo về mặt ngoại giao khi bạn mô tả thực tế này. Nếu bạn viết ra phần mô tả độ lượng nhất có thể về con người khó chịu, cái team đối nghịch, hay vị giám đốc thiếu quyết đoán đó, bạn sẽ bớt cảm thấy ngượng ngùng khi không tránh khỏi việc có ai đó chuyển tiếp email hoặc tài liệu ấy cho chính họ. Bạn cũng sẽ xây dựng được sự đồng cảm với họ và có lẽ có được vài hiểu biết về cách làm việc với họ.


## Tạo Cấu Trúc Cho Dự Án Của Bạn (GIVING YOUR PROJECT STRUCTURE)

Với toàn bộ bối cảnh đó trong đầu, bạn có thể bắt đầu thiết lập những cấu trúc chính thức sẽ giúp bạn vận hành dự án. Việc đặt ra kỳ vọng cùng cấu trúc và bám sát một kế hoạch có thể tốn nhiều thời gian, nhưng chúng thực sự làm tăng khả năng cái dự án mà bạn đang nóng lòng muốn bắt tay vào sẽ thật sự thành công. Càng nhiều người tham gia, bạn càng muốn chắc chắn rằng tất cả mọi người đều thống nhất với nhau về các kỳ vọng. Những cấu trúc này cũng đóng vai trò như công cụ giúp bạn cảm thấy đang kiểm soát được mọi thứ đang diễn ra — nên nếu bạn vẫn còn hơi choáng ngợp, đừng lo, điều này sẽ khiến mọi việc dễ dàng hơn.

Dưới đây là một số việc bạn sẽ làm để thiết lập một dự án.

### Định Nghĩa Các Vai Trò (Defining roles)

Tôi đã đề cập đến nguy cơ xung đột khi có nhiều người dẫn dắt, nên hãy bắt đầu từ đó. Ở các cấp bậc cao, các vai trò kỹ thuật bắt đầu mờ nhòe vào nhau: chẳng hạn, sự khác biệt giữa một kỹ sư rất senior, một engineering manager (quản lý kỹ thuật), và một technical program manager (người quản lý chương trình kỹ thuật) có thể không rõ ràng ngay lập tức. Ở mức cơ bản, tất cả họ đều có phần trách nhiệm phải là "người lớn trong phòng" (grown-up in the room), nhận diện rủi ro, gỡ bỏ những thứ gây tắc nghẽn, và giải quyết vấn đề. Theo định nghĩa, manager có direct report (nhân viên báo cáo trực tiếp), nhưng kỹ sư cũng có thể có. Program manager nhìn ra các lỗ hổng, truyền đạt thông tin về tình trạng dự án, và gỡ bỏ các điểm tắc nghẽn, nhưng mọi người khác cũng nên đứng ra làm những việc đó nếu chúng không được làm. Ta có thể lập luận rằng kỹ sư cần có kỹ năng kỹ thuật sâu hơn, nhưng một số program manager đảm nhiệm những vai trò mang tính kỹ thuật rất sâu và nhiều người trong số họ có kinh nghiệm software engineering (kỹ thuật phần mềm) dày dặn. Điều này thậm chí còn phức tạp hơn khi một manager hoặc TPM xuất thân từ nền tảng kỹ thuật và vẫn còn tham gia vào những quyết định kỹ thuật lớn, hoặc khi có nhiều hơn một staff engineer. Ai làm việc gì?

Khởi đầu của một dự án là thời điểm tốt nhất để vạch ra trách nhiệm của từng người dẫn dắt. Thay vì chờ đến lúc hai người phát hiện ra họ đang làm cùng một công việc, hoặc công việc bị lọt qua các kẽ hở vì chẳng ai nghĩ đó là việc của mình, bạn có thể mô tả những loại việc nào sẽ cần được làm và ai sẽ làm chúng. Cách đơn giản nhất là tạo một bảng các trách nhiệm dẫn dắt và bố trí xem ai nên đảm nhận mỗi trách nhiệm. Bảng 5-1 đưa ra một ví dụ.

_(Bảng 5-1: Bảng ví dụ về các trách nhiệm dẫn dắt)_

| Vai trò | Người đảm nhiệm |
| --- | --- |
| Product Manager | Olayemi |
| Technical Lead | Jaya |
| Engineering Manager | Kai |
| Technical Program Manager | Nana |
| Engineering Team (đội kỹ thuật) | Adel, Sam, Kravann |

| Nhiệm vụ | Vai trò đảm nhiệm |
| --- | --- |
| Thấu hiểu nhu cầu khách hàng và cung cấp các yêu cầu ban đầu | Product Manager |
| Cung cấp các KPI để đánh giá thành công của sản phẩm | Product Manager |
| Đặt ra các mốc thời gian (timeline) | Technical Program Manager |
| Xác định scope (phạm vi) và các milestone (cột mốc) | Product Manager, Engineering Manager |
| Tuyển dụng thành viên mới cho đội | Engineering Manager |
| Theo dõi và đảm bảo sức khỏe (health) của đội | Engineering Manager |
| Quản lý hiệu suất và sự phát triển của các thành viên trong đội | Engineering Manager |
| Mentor (hướng dẫn) và coaching (kèm cặp) về các chủ đề kỹ thuật | Technical Lead |
| Thiết kế kiến trúc tổng thể (high-level architecture) | Technical Lead (với sự hỗ trợ từ engineering team) |
| Thiết kế từng thành phần riêng lẻ | Technical Lead, Engineering Team |
| Viết code | Engineering Team (với sự hỗ trợ từ Technical Lead) |
| Kiểm thử (testing) | Engineering Team (với sự hỗ trợ từ Technical Lead) |
| Vận hành, triển khai (deploy), và giám sát (monitor) các hệ thống | Engineering Team, Technical Lead |
| Truyền đạt tình trạng cho các stakeholder | Technical Program Manager |
| Thiết kế các thử nghiệm A/B (A/B experiment) | Product Manager |
| Đưa ra quyết định cuối cùng về hướng tiếp cận kỹ thuật | Technical Lead |
| Đưa ra quyết định cuối cùng về hành vi mà người dùng nhìn thấy | Product Manager |

Tôi thực sự muốn nhấn mạnh rằng đây chỉ là một ví dụ! Một số dự án sẽ có nhiều người dẫn dắt hơn thế này. Một số sẽ có ít hơn. Các dự án hướng nội bộ (internal-facing), như ở các đội infrastructure (hạ tầng), thường sẽ không có product manager.[^6] Nếu bạn lẽ ra đã điền những cái tên khác vào những nhiệm vụ khác ở đây, thì cũng không sao. Nếu bạn muốn làm cho tất cả những thứ này tinh vi hơn, có một công cụ phổ biến là RACI, còn được gọi là ma trận phân công trách nhiệm (responsibility assignment matrix). Tên của nó đến từ bốn loại trách nhiệm chính thường được dùng nhất:

Responsible (người thực thi)
: Người thực sự làm công việc.

Accountable (người chịu trách nhiệm cuối cùng)
: Người rốt cuộc bàn giao công việc và chịu trách nhiệm ký duyệt rằng nó đã hoàn thành. Theo lý thuyết thì mỗi nhiệm vụ chỉ nên có đúng một người Accountable, và thường thì đó cũng chính là người giữ vai trò "Responsible".

Consulted (người được tham vấn)
: Những người được hỏi ý kiến.

Informed (người được thông báo)
: Những người sẽ được cập nhật thường xuyên về tiến độ.

Nếu bạn thực sự mê quản lý dự án (project management), có lẽ bạn sẽ thích đọc về vô số, vô số biến thể của RACI, nhưng tôi sẽ không đi sâu vào đó ở đây. Tôi chỉ lưu ý rằng RACI biến danh sách phía trên thành một ma trận, để bạn có thể đặt ra kỳ vọng cho mọi người một cách còn rõ ràng hơn nữa. Nó có thể là quá mức cần thiết trong một số tình huống, nhưng khi bạn cần đến nó, thì bạn thực sự cần đến nó. Một người bạn làm staff engineer ở Google đã kể cho tôi nghe về việc dùng RACI cho một dự án hỗn loạn:

> Chúng tôi cần một dạng khung làm việc (framework) chính thức nào đó để xác định một cách tường minh ai sẽ là người ra quyết định. Điều này giúp chúng tôi thoát ra khỏi hai khuôn mẫu tồi tệ: không bao giờ ra được quyết định vì chúng tôi không biết ai là người quyết, nên cứ thế bàn luận mãi mãi; và lật lại tranh cãi mọi quyết định hết lần này đến lần khác vì chúng tôi không có một quy trình để ra quyết định. RACI không giải quyết trọn vẹn cả hai vấn đề đó, nhưng ít nhất nó cũng cung cấp cho mọi người một cấu trúc nào đó (khá ít gây tranh cãi).

Cái cấu trúc ít gây tranh cãi đó mới chính là siêu năng lực thực sự ở đây. Nó cho bạn một cách để mở lời cho cuộc trò chuyện mà không khiến nó trở nên kỳ cục.

Lara Hogan đưa ra một công cụ thay thế dành cho các dự án product engineering (kỹ thuật sản phẩm), đó là sơ đồ Venn của người dẫn dắt đội (team leader Venn diagram), gồm các vòng tròn chồng lên nhau cho ba câu chuyện "cái gì" (what), "như thế nào" (how), và "tại sao" (why), rồi gán chúng lần lượt cho engineering manager, engineering lead, và product manager. Tôi từng nghe có người gợi ý rằng một vòng tròn thứ tư, câu chuyện về "khi nào" (when) — nếu bạn có thể nhét nó vào được sơ đồ đó — có lẽ sẽ được gán cho một project manager hoặc program manager.

Dù bạn tiếp cận theo cách nào, hãy cố gắng làm cho mọi người dẫn dắt thống nhất với nhau về việc vai trò của các bạn là gì và ai đang làm việc gì. Nếu bạn không chắc rằng mọi người đều biết bạn là người lead (hay thậm chí biết rằng bạn đang là lead), thì sự căng thẳng của một dự án mới sẽ còn tệ hơn nữa. Hồi làm sub-lead (lead phụ) cho một dự án hơn một thập kỷ trước, tôi từng thấy mình đến các buổi họp hằng tuần với người lead tổng thể trong tâm trạng hơi lo lắng không biết mình đã làm được những gì người ta kỳ vọng ở mình hay chưa. Lẽ ra tôi đã có thể tự cứu mình khỏi cả một mớ lo âu chỉ bằng cách có một cuộc trò chuyện thẳng thắn về chuyện đó: "Đây là những thứ tôi nghĩ mình chịu trách nhiệm. Anh/chị có đồng ý không? Tôi đang nhận đúng mức ownership (quyền sở hữu/làm chủ) chưa?"

Suy nghĩ cuối cùng về các vai trò: nếu bạn là project lead, bạn là người rốt cuộc chịu trách nhiệm cho dự án. Điều đó nghĩa là bạn ngầm đảm nhiệm bất kỳ vai trò nào chưa có ai gánh vác, hoặc ít nhất là phải đảm bảo công việc đó được hoàn thành. Nếu các đồng đội của bạn không có manager, bạn sẽ là người giúp họ phát triển. Nếu chẳng có ai theo dõi các yêu cầu của người dùng, thì đó là bạn. Nếu chẳng có ai làm project management, thì đó cũng là bạn luôn. Dồn lại thì có thể thành rất nhiều việc. Trong phần còn lại của mục này, tôi sẽ nói về một số nhiệm vụ có thể được giao cho bạn trong những vai trò này.

[^6]: Dù vậy, hãy thử nghĩ xem các giải pháp nội bộ của ngành chúng ta sẽ tốt hơn đến mức nào nếu chúng có product manager.


### Tuyển Người (Recruiting people)

Nếu có những vai trò chưa được lấp đầy mà bạn không muốn làm hoặc không có thời gian để làm, có thể bạn sẽ phải tìm người khác làm chúng. Điều đó có nghĩa là tuyển người trong nội bộ hoặc bên ngoài, hoặc chọn các sublead (trưởng nhóm phụ) chịu trách nhiệm cho từng phần của dự án. Đôi khi điều đó có nghĩa là bạn đang tìm những kỹ năng kỹ thuật cụ thể mà team của bạn chưa có đủ, hoặc kinh nghiệm mà bạn không có.[^7] Hãy tìm cả những người bổ sung hoặc lấp đầy khoảng trống trong bộ kỹ năng của chính bạn. Nếu bạn là người thiên về bức tranh tổng thể (big-picture), hãy tìm một người yêu thích đi sâu vào chi tiết, và ngược lại. Để được điểm cộng, hãy thử xem bạn có thể tìm được những người cực kỳ thích làm đúng loại công việc mà bạn ghét làm hay không. Đó là kiểu hợp tác tuyệt vời nhất!

Tôi đã có cơ hội dẫn dắt một phiên thảo luận (panel) cho LeadDev vào tháng 10 năm 2020, mang tên "Sustaining and Growing Motivation Across Projects" (Duy trì và Phát triển Động lực Xuyên suốt các Dự án). Trong đó, Mohit Cheppudira, principal engineer tại Google, đã nói về những gì anh tìm kiếm khi tuyển người:

> Khi bạn chịu trách nhiệm cho một dự án thực sự lớn, bạn kiểu như đang xây dựng một tổ chức và bạn đang lèo lái một tổ chức. Việc nắm đúng nhu cầu của tổ chức là rất quan trọng. Tôi đã dành rất nhiều thời gian cố gắng đảm bảo rằng mình có những lead giỏi nhất trong tất cả các lĩnh vực (domain) khác nhau có liên quan đến chính dự án cụ thể đó. Và, khi bạn tìm kiếm lead, bạn tìm những người không chỉ có khả năng phán đoán kỹ thuật tốt, mà còn có thái độ phù hợp: họ lạc quan, giỏi giải quyết xung đột, giỏi giao tiếp. Bạn muốn những người mà bạn có thể dựa vào để thực sự thúc đẩy dự án này tiến về phía trước.

Các quyết định tuyển người nằm trong số những quyết định quan trọng nhất bạn sẽ đưa ra. Những người bạn đưa vào dự án sẽ tạo ra khác biệt rất lớn trong việc liệu bạn có đáp ứng được các deadline, hoàn thành những phần việc dễ thấy (visible task), và đạt được mục tiêu của mình hay không. Thành công của họ là thành công của bạn, và thất bại của họ rất rõ ràng là thất bại của bạn. Hãy tuyển những người sẽ làm việc cùng nhau, vượt qua được những trục trặc, và hoàn thành công việc — những người bạn có thể dựa vào.

### Thống Nhất Về Scope (Agreeing on scope)

Các project manager đôi khi sử dụng một mô hình gọi là tam giác quản lý dự án (project management triangle), cân bằng giữa thời gian, ngân sách và scope (phạm vi) của một dự án. Đôi khi bạn cũng sẽ nghe điều này được diễn đạt thành "Nhanh, rẻ, tốt: Chọn hai." Nghe có vẻ hiển nhiên, nhưng chẳng hiểu sao lại dễ quên: nếu bạn có ít người hơn, bạn không thể làm được nhiều như vậy. Hãy thống nhất về những gì bạn sẽ cố gắng làm.

> _**Giải thích:** Tam giác quản lý dự án nói rằng ba yếu tố thời gian, chi phí và phạm vi luôn ràng buộc nhau — siết chặt một cái thì cái khác phải nới ra. Giống như khi sửa nhà: bạn muốn vừa nhanh, vừa rẻ, vừa đẹp thì gần như không thể có cả ba; muốn xong nhanh thì phải thuê nhiều thợ (đắt hơn) hoặc làm ít hạng mục đi._

Có lẽ bạn sẽ không bàn giao toàn bộ dự án trong một lần. Nếu bạn có nhiều use case (tình huống sử dụng) hoặc nhiều tính năng, bạn sẽ muốn bàn giao giá trị một cách tăng dần (incremental) dọc theo chặng đường. Vì vậy hãy quyết định việc bạn làm trước tiên, đặt ra một milestone (cột mốc), và ghi một mốc thời gian bên cạnh nó. Hãy mô tả milestone đó trông như thế nào: những tính năng nào được bao gồm? Người dùng có thể làm được gì?

Jackie Benowitz, một engineering manager đã dẫn dắt nhiều dự án xuyên-tổ-chức khổng lồ, nói với tôi rằng cô nghĩ về các milestone như những đợt beta test: mỗi milestone đều có thể dùng được hoặc trình diễn được theo cách nào đó, và mang lại cho người dùng hoặc stakeholder (bên liên quan) một cơ hội nữa để đưa ra phản hồi. Điều đó có nghĩa là bạn phải sẵn sàng cho việc mỗi thay đổi tăng dần có khả năng làm thay đổi các yêu cầu của người dùng đối với thay đổi kế tiếp, bởi vì thay đổi những gì người dùng có thể làm sẽ giúp họ nhận ra họ còn muốn làm gì khác nữa. Họ cũng có thể nói cho bạn biết rằng bạn đang đi sai hướng, cho bạn một cơ hội sớm để đổi hướng.

Để duy trì kiểu linh hoạt này, một số dự án sẽ không lập kế hoạch xa hơn milestone kế tiếp là bao nhiêu, coi mỗi milestone tự nó là một điểm đến. Những dự án khác sẽ phác họa sơ bộ toàn bộ dự án, cập nhật bản đồ khi cần đổi hướng. Dù bạn thích cách nào đi nữa, hãy làm cho các bước tăng dần đủ nhỏ để luôn có một milestone trong tầm mắt: việc có một mục tiêu cảm thấy đạt được sẽ tạo động lực. Tôi cũng đã thấy đi thấy lại rằng người ta không hành động với một cảm giác cấp bách cho đến khi có một deadline mà họ không thể không nghĩ tới. Các sản phẩm bàn giao (deliverable) đều đặn sẽ ngăn người ta dồn mọi thứ đến phút chót. Hãy đặt ra kỳ vọng rõ ràng về việc bạn mong điều gì xảy ra vào lúc nào.

Nếu dự án đủ lớn, bạn có thể chia công việc thành các workstream (luồng công việc), những mảng chức năng có thể được tạo ra song song (có lẽ với các subteam khác nhau), mỗi luồng có bộ milestone riêng. Chúng có thể phụ thuộc lẫn nhau tại những điểm giao then chốt, và bạn có thể có những luồng không thể bắt đầu cho đến khi những luồng khác hoàn tất hoàn toàn, nhưng thông thường bạn có thể nói về bất kỳ luồng nào một cách độc lập với những luồng còn lại. Bạn cũng có thể mô tả các phase (giai đoạn) khác nhau, trong đó bạn hoàn thành một mảng việc khổng lồ, định hướng lại, rồi khởi động giai đoạn kế tiếp của dự án. Việc chia nhỏ công việc như vậy khiến nó dễ quản lý hơn một chút khi suy nghĩ. Nó cho phép bạn thêm một lớp trừu tượng (abstraction) và suy nghĩ ở một cao độ (altitude) cao hơn. Chẳng hạn, nếu bạn có thể nói rằng một workstream cụ thể đang đúng tiến độ, thì bạn không cần phải lún vào từng chi tiết vụn vặt của mỗi task trong luồng đó.

Nếu công ty của bạn đang dùng phần mềm quản lý sản phẩm (product management) hoặc phần mềm lập roadmap (roadmapping), nó có lẽ sẽ có chức năng tổ chức dự án của bạn thành các phase, workstream, hoặc milestone. Nếu tất cả những người cần tham gia đều ở chung một địa điểm vật lý, bạn có thể làm điều tương tự bằng giấy ghi chú dán (sticky note) trên bảng trắng. Điều quan trọng là tất cả các bạn đều có được cùng một bức tranh rõ ràng về việc các bạn đã quyết định mình sẽ làm gì và làm khi nào.

### Ước Lượng Thời Gian (Estimating time)

Tôi gần như chưa gặp ai giỏi ước lượng thời gian cả. Điều này có lẽ là bản chất của kỹ thuật phần mềm: mỗi dự án đều khác nhau, và cách duy nhất để chúng ta biết một dự án sẽ mất bao lâu là nếu chúng ta đã từng làm chính xác điều y hệt như vậy trước đó. Lời khuyên phổ biến nhất mà tôi từng đọc là chia nhỏ công việc thành những task nhỏ nhất có thể, vì những task đó dễ ước lượng nhất. Lời khuyên phổ biến thứ hai là cứ giả định rằng bạn sai và nhân mọi thứ lên ba lần. Cả hai cách tiếp cận đều không lấy gì làm thỏa mãn!

Tôi thích hơn lời khuyên mà Andy Hunt và Dave Thomas đưa ra trong cuốn The Pragmatic Programmer (O'Reilly): "Chúng tôi nhận thấy rằng thường thì cách duy nhất để xác định lịch trình cho một dự án là bằng cách tích lũy kinh nghiệm trên chính dự án đó." Họ giải thích rằng, khi bạn bàn giao những lát chức năng nhỏ, bạn tích lũy kinh nghiệm về việc team của bạn sẽ mất bao lâu để làm một điều gì đó — vì vậy bạn cập nhật lịch trình của mình mỗi lần như thế. Họ cũng khuyên rằng bạn nên luyện tập việc ước lượng và ghi lại nhật ký xem việc đó tiến triển ra sao. Giống như mọi kỹ năng khác, càng làm nhiều bạn sẽ càng giỏi hơn, vậy nên hãy luyện ước lượng ngay cả khi nó không quan trọng và xem theo thời gian liệu có nhiều ước lượng của bạn đúng hơn hay không.

Ước lượng thời gian cần bao gồm cả việc nghĩ đến những team mà bạn phụ thuộc vào. Một số team trong đó có thể toàn tâm toàn ý cho dự án, có lẽ coi nó là ưu tiên chính của họ trong quý hoặc năm. Những team khác có thể chỉ coi nó là một trong nhiều yêu cầu đang cạnh tranh sự chú ý của họ. Hãy trao đổi với những team bạn sẽ cần càng sớm càng tốt, và hiểu rõ mức độ sẵn sàng (availability) của họ.

Đặc biệt là các kỹ sư trong các team nền tảng (platform team) đã kể cho tôi nghe về nỗi bực bội khi nhận được một yêu cầu vào phút chót để bổ sung chức năng cần ngay lập tức cho việc ra mắt (launch), chức năng mà lẽ ra họ đã có thể dễ dàng cung cấp nếu họ biết về nó vài tháng trước, khi họ còn có thể đưa nó vào kế hoạch cho quý. Bạn càng báo muộn cho các team khác rằng bạn sẽ cần gì đó từ họ, bạn càng ít có khả năng nhận được điều bạn cần. Nếu họ có đồng ý vắt chân lên cổ để đáp ứng bạn, hãy nhớ rằng bạn đang làm gián đoạn công việc trước đó của họ: bạn đang phá vỡ việc ước lượng thời gian cho các dự án khác của họ.

### Thống Nhất Về Hậu Cần (Agreeing on logistics)

Có rất nhiều quyết định nhỏ có thể giúp dự án của bạn được thiết lập để vận hành trơn tru, và bạn có lẽ sẽ muốn thảo luận chúng với tư cách một team. Dưới đây là một số ví dụ:

**Khi nào, ở đâu, và bằng cách nào bạn sẽ họp**
Bạn sẽ họp thường xuyên đến mức nào? Nếu bạn là một team đơn lẻ, bạn có họp standup hằng ngày không? Nếu bạn làm việc xuyên nhiều team, các lead sẽ gặp nhau bao lâu một lần? Bạn có tổ chức demo định kỳ, các nghi thức agile (agile ceremony), các buổi retrospective (nhìn lại), hay một cách nào khác để chiêm nghiệm không?

**Bằng cách nào bạn sẽ khuyến khích giao tiếp không chính thức**
Họp hành có thể là một cách khá chính thức để trao đổi thông tin, và chúng có lẽ không diễn ra mỗi ngày. Trong khoảng thời gian giữa các buổi họp, làm thế nào để bạn giúp mọi người dễ dàng trò chuyện với nhau và đặt câu hỏi? Nếu tất cả các bạn ngồi chung với nhau, việc này có thể khá dễ, nhưng trong một lực lượng lao động ngày càng làm việc từ xa, điều đó đang bắt đầu trở nên hiếm hoi.[^8] Trong một dự án mới nơi mọi người chưa quen nhau, họ có thể ngần ngại nhắn tin riêng (DM), nên bạn có thể khuyến khích trò chuyện bằng một kênh giao lưu (social channel), những buổi gặp phá băng (icebreaker) không chính thức, hoặc (nếu cuộc sống cho phép) đưa mọi người về cùng một nơi trong vài ngày. Ngay cả những thứ ngớ ngẩn như các luồng chia sẻ meme cũng có thể tạo cho mọi người một sự kết nối khiến họ nhanh chóng hỏi han nhau và sẵn lòng giúp đỡ hơn.

**Bằng cách nào tất cả các bạn sẽ chia sẻ trạng thái (status)**
Sponsor (người bảo trợ) của bạn muốn biết về tình hình dự án theo cách nào? Còn phần còn lại của công ty thì sao: bạn muốn họ vào đâu để tìm hiểu thêm? Nếu bạn định gửi email cập nhật định kỳ, ai sẽ gửi chúng và với nhịp độ (cadence) ra sao?

**Đâu sẽ là "ngôi nhà" của tài liệu**
Dự án có một ngôi nhà chính thức trên wiki hay nền tảng tài liệu của công ty không? Nếu không, hãy tạo một cái và làm cho nó dễ tìm bằng một URL dễ nhớ hoặc một đường link nổi bật. Không gian tài liệu này sẽ là trung tâm vũ trụ của dự án và nên dẫn link ra mọi thứ khác. Nó sẽ cho bạn một nơi duy nhất để bắt đầu khi bạn đang tìm bản tóm tắt một cuộc họp, mô tả của milestone kế tiếp, hay câu chữ của một OKR liên quan. Bạn muốn mọi người đều đang nhìn vào cùng một thông tin cập-nhật-nhất. Nó là một điểm cố định duy nhất trong một vũ trụ hỗn loạn!

**Các thực hành phát triển (development practices) của bạn sẽ là gì**
Bạn sẽ làm việc bằng những ngôn ngữ nào? Bạn sẽ deploy bất cứ thứ gì bạn tạo ra như thế nào? Tiêu chuẩn của bạn cho việc code review là gì? Mọi thứ nên được test kỹ đến mức nào? Bạn có phát hành đằng sau các feature flag không? Nếu bạn đang thêm một dự án mới vào một công ty đã tồn tại được một thời gian, có lẽ đã có những câu trả lời chuẩn cho tất cả những câu hỏi này. Những câu khác có thể phụ thuộc vào các quyết định kỹ thuật mà bạn sẽ đưa ra trong quá trình làm dự án. Tuy vậy, hãy bắt đầu các cuộc thảo luận, và làm cho mọi người đồng thuận với nhau.

### Tổ Chức Buổi Họp Kickoff (Having a kickoff meeting)

Việc cuối cùng bạn có thể làm như một phần của khâu thiết lập dự án là tổ chức một buổi họp kickoff (khởi động). Nếu tất cả thông tin quan trọng đều đã được viết ra rồi, việc này có thể có vẻ không cần thiết, nhưng có một điều gì đó trong việc nhìn thấy gương mặt của nhau giúp khởi đầu một dự án với đà tiến (momentum). Nó cho mọi người một cơ hội để đồng bộ với nhau và cảm thấy mình là một phần của team.

Dưới đây là một số chủ đề bạn có thể đề cập trong buổi kickoff:

- Mọi người là những ai
- Mục tiêu của dự án là gì
- Cho đến nay đã có những gì diễn ra
- Các bạn đã thiết lập những cấu trúc nào
- Tiếp theo sẽ là gì
- Bạn muốn mọi người làm gì[^9]
- Mọi người có thể đặt câu hỏi và tìm hiểu thêm bằng cách nào

## Lèo Lái Dự Án (Driving the Project)

Bài nói chuyện mà tôi thích nhất về quản lý dự án là "Avoid the Lake!" (Tránh Cái Hồ!), của Kripa Krishnan, VP của Google Cloud Platform. Tôi vẫn thường nghe cụm từ "driving a project" (lèo lái một dự án) mà không thực sự nghĩ xem nó nghĩa là gì, nhưng Krishnan làm rõ phép so sánh này khi bà nói: "Lái xe không có nghĩa là bạn đặt chân lên ga và cứ thế đi thẳng." Nói cách khác, lèo lái không thể là thụ động: đó là một vai trò chủ động, có chủ đích, đầy lưu tâm. Nó có nghĩa là chọn lộ trình của bạn, đưa ra các quyết định, và phản ứng với những mối nguy trên con đường phía trước. Nếu bạn là project lead, bạn đang ngồi ở ghế lái. Bạn chịu trách nhiệm đưa mọi người đến đích một cách an toàn.

> _**Giải thích:** "Avoid the Lake!" (Tránh Cái Hồ!) ám chỉ tình huống nếu người lái cứ nhắm mắt đạp ga đi thẳng mà không lái, xe rất có thể lao thẳng xuống hồ. Ý là: dẫn dắt dự án phải liên tục quan sát, chọn đường và bẻ lái, chứ không phải khởi động rồi mặc kệ nó chạy._

Trong Chương 3, chúng ta đã xem xét một trong những trách nhiệm của project lead: đảm bảo các quyết định được đưa ra. Bây giờ chúng ta sẽ xem xét một số thử thách khác mà bạn có thể gặp phải trên đường khi lèo lái dự án của mình về đích.

[^7]: Mặc dù vậy, hãy cố tránh phụ thuộc vào bộ kỹ năng rất đặc thù của một người duy nhất. Người ta hay chuyển qua lại giữa các công ty, và bạn không muốn có một điểm hỏng đơn lẻ (single point of failure).

[^8]: Nhiều khả năng có ít nhất một vài người ở ngoài văn phòng, và cũng không hiếm chuyện tất cả mọi người trong team đều ở một thành phố hoặc múi giờ khác nhau! Nếu mọi người phân tán khắp toàn cầu, tốt nhất là họ có một khoảng đáng kể giờ làm việc trùng nhau, đặc biệt nếu họ sẽ cần phối hợp chặt chẽ với nhau. Rất khó xây dựng một mối quan hệ tin cậy dựa hoàn toàn trên giao tiếp bất đồng bộ (asynchronous).

[^9]: Hãy nói rõ về điểm này xuyên suốt dự án! Các lãnh đạo mới thường hay kiểu như ám chỉ rằng sẽ thật tốt nếu mọi người làm một điều gì đó mà bạn cần họ làm. Hãy nghĩ theo cách này: nếu bạn mơ hồ, bạn đang tạo thêm việc cho mọi người khác khi họ cố đoán xem cái điều bạn yêu cầu quan trọng đến mức nào. Hãy nói thẳng và rõ ràng về việc bạn muốn mọi người làm gì.



## Khám Phá (EXPLORING)

Tôi luôn thấy nghi ngờ khi một dự án mới toanh đã có sẵn một tài liệu thiết kế (design document) hay một bản kế hoạch, và càng nghi ngờ hơn khi những thứ đó còn bao gồm cả chi tiết triển khai (implementation detail): "Dựng một GraphQL server bằng Node.js để…", vân vân. Trừ khi bài toán thực sự đơn giản (mà nếu vậy thì, bạn có chắc nó cần đến một staff engineer không?), bạn sẽ không có đủ thông tin về nó ngay trong ngày đầu tiên để đưa ra những quyết định chi tiết đến mức đó. Sẽ cần một chút nghiên cứu và khám phá để hiểu được nhu cầu thực sự của dự án và đánh giá những cách tiếp cận mà bạn có thể dùng để đáp ứng các nhu cầu đó. Nếu bạn đang tạo ra một bản thiết kế mà lại khó diễn đạt được các mục tiêu (hoặc nếu các mục tiêu chỉ là phần mô tả cách triển khai của bạn!), thì đó là dấu hiệu cho thấy bạn chưa dành đủ thời gian cho giai đoạn khám phá này.

### Những Khía Cạnh Quan Trọng Của Dự Án Là Gì? (What are the important aspects of the project?)

Tất cả các bạn đang đặt mục tiêu đạt được điều gì? Dự án càng lớn thì càng có khả năng là các team khác nhau có những mô hình tư duy (mental model) khác nhau về điều mà các bạn đang cố đạt được, về việc cái gì sẽ khác đi một khi các bạn đã đạt được nó, và về cách tiếp cận mà tất cả các bạn đang dùng. Một số team có thể có những ràng buộc mà bạn không hề biết, hoặc có những giả định ngầm về hướng đi của dự án: có thể họ đồng ý giúp bạn chỉ vì họ nghĩ rằng dự án của bạn cũng sẽ đạt được một mục tiêu khác mà họ quan tâm — và có thể họ đã nghĩ sai! Các thành viên trong team có thể bám chặt vào những khía cạnh nhỏ hơn, ít quan trọng hơn của dự án hoặc những trường hợp sử dụng (use case) ngách, hoặc kỳ vọng một scope (phạm vi) khác với bạn. Họ có thể đang dùng những từ ngữ khác nhau để mô tả cùng một thứ, hoặc dùng cùng những từ ngữ nhưng lại mang ý nghĩa khác. Hãy đạt tới mức mà bạn có thể giải thích một cách ngắn gọn rằng các team khác nhau trong dự án muốn gì, theo một cách mà chính họ cũng phải đồng ý là chính xác.

Việc căn chỉnh (align) và đóng khung (frame) bài toán có thể tốn thời gian và công sức. Nó sẽ bao gồm việc nói chuyện với người dùng và các stakeholder (bên liên quan) của bạn — và thực sự lắng nghe những gì họ nói cũng như chính xác những từ ngữ họ dùng. Nó có thể bao gồm việc nghiên cứu công việc của các team khác để hiểu xem họ có đang làm cùng một thứ như bạn hay không, chỉ là được mô tả theo cách khác đi. Nếu bạn bước vào dự án này với những mô hình tư duy đã được định hình rõ ràng, sẽ rất khó để gạt những định kiến đó sang một bên và khám phá xem người khác nghĩ về công việc đó như thế nào. Nhưng sẽ còn đau đớn hơn nữa nếu cố dẫn dắt một dự án mà ai cũng dùng những từ ngữ khác nhau, hoặc đang nhắm tới một đích đến khác nhau.

Khi bạn khám phá, và phát hiện ra những kỳ vọng, bạn sẽ bắt đầu xây dựng được một định nghĩa rành mạch về việc bạn đang làm gì. Việc khám phá giúp bạn hình thành một "elevator pitch" (bài giới thiệu ngắn gọn cỡ một chuyến thang máy) về dự án, một cách tóm gọn nó lại và rút nó về những khía cạnh quan trọng nhất. Bạn cũng sẽ bắt đầu xây dựng được một mô tả rõ ràng về việc bạn *không* làm gì. Ở những chỗ mà các dự án có liên quan đến dự án của bạn, bạn sẽ bắt đầu chỉ ra được dự án này là tập con của dự án kia như thế nào, hoặc chúng chồng lấn lên nhau ra sao. Việc mô tả những công việc trông có vẻ giống nhau nhưng thực ra không liên quan, hay những công việc trông có vẻ hoàn toàn không liên quan nhưng lại có những mối liên hệ bất ngờ, sẽ giúp mọi thứ trở nên sáng tỏ. Lát nữa trong chương này tôi sẽ nói một chút về việc xây dựng các mental model để giúp bạn và những người khác cùng tư duy về một bài toán theo một cách giống nhau. Bạn càng hiểu rõ bài toán, thì càng dễ đóng khung nó cho người khác.

> _**Giải thích:** "Elevator pitch" là một thuật ngữ rất phổ biến trong văn hóa kinh doanh Mỹ. Hãy tưởng tượng bạn tình cờ bước vào thang máy cùng CEO và chỉ có khoảng 30 giây trước khi cửa mở: bạn phải tóm tắt được ý tưởng/dự án của mình thật cô đọng, hấp dẫn, đủ để người nghe nắm được "nó là gì, vì sao quan trọng" chỉ trong vài câu._

### Những Cách Tiếp Cận Khả Dĩ Nào Bạn Có Thể Dùng? (What possible approaches can you take?)

Chỉ khi nào bạn đã có một câu chuyện rõ ràng về việc bạn đang cố làm gì, thì lúc đó mới đi tìm cách làm như thế nào. Nếu bạn đã bước vào dự án với sẵn một kiến trúc hay một giải pháp trong đầu, thì việc nhận ra rằng nó có thể không thực sự giải quyết được bài toán thực mà bạn đã đóng khung trong quá trình khám phá có thể khiến bạn hụt hẫng. Đây là một sự điều chỉnh về mặt tư duy khó đến mức tôi đã từng thấy nhiều project lead bám chặt vào những ý tưởng ban đầu của họ về bài toán mà họ đang giải, chống lại mọi thông tin mâu thuẫn với cái thế giới quan đó. Điều đó không tạo ra một giải pháp tốt. Vì vậy hãy thực sự cố giữ một tâm thế cởi mở về cách bạn giải quyết bài toán cho đến khi mọi người đã thống nhất được về việc cần phải giải quyết cái gì.

Hãy cởi mở với cả những giải pháp sẵn có, ngay cả khi chúng kém thú vị hoặc kém tiện lợi hơn so với việc tạo ra một thứ gì đó mới. Ở Chương 2, tôi đã nói về việc xây dựng góc nhìn bằng cách nghiên cứu và học hỏi từ các team khác (cả trong công ty bạn lẫn bên ngoài) trước khi lao vào tạo ra một thứ gì đó mới. Công việc đã có sẵn có thể không đúng y hệt hình dáng của bất cứ thứ gì bạn vẫn đang hình dung, nhưng hãy sẵn lòng đón nhận ý tưởng rằng nó có thể là một hình dáng tốt hơn, hoặc ít nhất là một hình dáng dùng được. Hãy học từ lịch sử: hiểu xem những dự án tương tự đã thành công hay thất bại, và họ đã vật lộn ở chỗ nào. Hãy nhớ rằng việc tạo ra code chỉ là một trong các giai đoạn của software engineering (kỹ thuật phần mềm): code đang chạy thì cần được bảo trì (maintain), vận hành (operate), triển khai (deploy), giám sát (monitor), và một ngày nào đó là bị xóa đi. Nếu có một giải pháp đồng nghĩa với việc tổ chức của bạn sẽ có ít thứ phải bảo trì hơn sau khi dự án kết thúc, hãy cân nhắc điều đó khi lựa chọn cách tiếp cận của mình.

## Làm Rõ (CLARIFYING)

Một phần lớn của việc khởi động dự án sẽ là trao cho mọi người những mental model về việc tất cả các bạn đang làm gì. Khi có rất nhiều bộ phận chuyển động, nhiều ý kiến, và nhiều dự án liên quan nửa vời, thì việc theo dõi tất cả chúng là một gánh nặng. Với tư cách project lead, bạn có động cơ để dành thời gian hiểu những khái niệm hóc búa nếu điều đó giúp bạn đạt được mục tiêu dự án. Nhưng những người mà bạn nhờ giúp đỡ lại có một trọng tâm khác và có thể không cố gắng nhiều đến vậy. Trừ khi bạn dành thời gian để giảm bớt độ phức tạp cho họ, họ có thể rốt cuộc sẽ tư duy về dự án theo một cách dẫn họ đến chỗ tối ưu hóa cho kết quả sai, hoặc làm vẩn đục cái câu chuyện rõ ràng mà bạn đang cố kể cho tổ chức của mình nghe.

Trong cuốn *The Art of Travel* (Vintage), Alain de Botton nói về sự khó chịu khi tiếp thu một thông tin mới mà nó chẳng kết nối với bất cứ điều gì bạn đã biết — kiểu như những sự thật vụn vặt mà bạn có thể nhặt được khi tham quan một tòa nhà lịch sử ở một vùng đất xa lạ. Ông viết về việc đến thăm nhà thờ Iglesia de San Francisco el Grande ở Madrid và biết được rằng "những hàng ghế từ thế kỷ mười sáu trong phòng thánh và phòng hội đồng đến từ Cartuja de El Paular, tu viện dòng Carthusian gần Segovia." Khi không có một mối liên kết ngược lại với thứ gì đó mà ông vốn đã quen thuộc, lời mô tả đó chẳng thể nào khơi dậy sự hào hứng hay tò mò trong ông. Những sự thật mới mẻ ấy, ông viết, "vô dụng và chóng tan như những hạt cườm vòng cổ mà thiếu mất sợi dây xâu chúng lại với nhau."

Tôi rất thích câu trích dẫn đó và hay nghĩ về nó mỗi khi cố giúp người khác hiểu một điều gì đó. Làm sao tôi có thể móc khái niệm này vào kiến thức sẵn có của họ? Làm sao tôi có thể khiến nó trở nên liên quan và khơi dậy sự tò mò của họ về nó? Có lẽ tôi có thể dựng một sợi dây chuyền nối ngược lại thông qua những khái niệm trung gian, hoặc dùng một phép loại suy (analogy) để trao cho họ một ý tưởng đủ gần để hữu ích, ngay cả khi nó không hoàn toàn chính xác.

Hãy cùng xem qua một vài cách bạn có thể dùng để giảm bớt độ phức tạp của những dự án lớn và rối rắm bằng việc xây dựng một sự hiểu biết chung.

### Mental Models (Mô Hình Tư Duy) (Mental models)

Khi bạn bắt đầu học về Kubernetes, bạn bị nhấn chìm trong cả tá thuật ngữ mới: Pods, Services, Namespaces, Deployments, Kubelets, ReplicaSets, Controllers, Jobs, vân vân. Hầu hết các tài liệu đều giải thích từng khái niệm này thông qua mối quan hệ của nó với các thuật ngữ mới khác, hoặc mô tả chúng theo những cách trừu tượng mà chỉ hoàn toàn hợp lý nếu bạn vốn đã hiểu cả lĩnh vực này rồi. Nếu bạn bước vào mà chưa biết gì, nó có thể khiến bạn choáng ngợp — cho đến khi một người bạn đóng khung nó trong mối liên hệ với một thứ gì đó quen thuộc. Họ có thể dùng một phép loại suy cho phép bạn hình dung được hành vi của một thứ mà bạn đã biết: "Hãy nghĩ về phần này giống như một tiến trình UNIX (UNIX process)." Họ có thể dùng một ví dụ để thay thế, nhằm cho bạn một gợi ý về hình dáng của khái niệm đang được mô tả: "Cái này nhiều khả năng là một Docker container." Cả hai mô hình này đều không hoàn hảo, nhưng chúng không cần phải hoàn hảo: chúng chỉ cần đủ gần để tạo nên một sợi dây chuyền nối ngược lại với một thứ khác mà bạn đã hiểu, để trao cho bạn một thứ gì đó để móc kiến thức mới vào.

Tôi đã triển khai những thủ pháp tu từ kiểu này xuyên suốt cuốn sách, dùng những phép loại suy về trò chơi điện tử (video game) và những phép ẩn dụ về địa lý để mô tả các khái niệm. Việc kết nối một ý tưởng trừu tượng ngược lại với một thứ mà tôi hiểu rõ sẽ loại bỏ một phần chi phí nhận thức (cognitive cost) cho việc ghi nhớ và mô tả ý tưởng đó. Nó giống như tôi đang đặt ý tưởng đó vào trong một hàm được đặt tên khéo léo mà tôi có thể gọi lại về sau mà không cần phải nghĩ đến phần ruột bên trong của nó. (Thấy chưa, tôi vừa làm điều đó một lần nữa.)

Cũng giống như chúng ta xây dựng các API và interface để có thể làm việc với các thành phần mà không phải đụng đến những chi tiết rối rắm bên trong chúng, chúng ta có thể xây dựng những lớp trừu tượng (abstraction) để có thể làm việc với các ý tưởng. "Leader election" (bầu chọn nút dẫn đầu) là một thứ mà chúng ta có thể hiểu và giải thích dễ dàng hơn so với "thuật toán đồng thuận phân tán" (distributed consensus algorithm). Khi mô tả dự án mà bạn muốn hoàn thành, nhiều khả năng bạn sẽ có cả một mớ những khái niệm trừu tượng mà không dễ hiểu nếu thiếu cả một kho kiến thức trong lĩnh vực mà bạn đang làm việc. Hãy cho mọi người một sự khởi đầu thuận lợi bằng cách cung cấp một cái tên tiện dụng, dễ nhớ cho khái niệm, dùng một phép loại suy, hoặc kết nối nó ngược lại với một thứ mà họ đã hiểu. Bằng cách đó họ sẽ có thể nhanh chóng xây dựng những mental model của riêng mình về điều bạn đang nói.

### Đặt Tên (Naming)

Hai người có thể dùng cùng những từ ngữ mà lại mang ý nghĩa khá khác nhau. Tôi vẫn hay đùa rằng những cuộc trò chuyện với một trong những đồng nghiệp mà tôi yêu thích nhất bao giờ cũng thoái hóa thành màn hai đứa cãi nhau về ý nghĩa của các từ ngữ. Nhưng một khi chúng tôi đã hiểu nhau, chúng tôi có thể nói chuyện theo một cách rất tinh tế, với băng thông cao, và có một cuộc trò chuyện mạnh mẽ hơn nhiều về việc chúng tôi thực sự đồng tình hay bất đồng ở đâu.

Năm 2003, Eric Evans viết cuốn *Domain-Driven Design* (Addison Wesley) và trao cho chúng ta khái niệm về việc cố tình xây dựng cái mà ông gọi là một "ubiquitous language" (ngôn ngữ chung phổ quát): một thứ ngôn ngữ được chia sẻ giữa những lập trình viên (developer) của một hệ thống và những chuyên gia lĩnh vực (domain expert) trong thế giới thực vốn là các stakeholder của hệ thống đó. Bên trong một công ty, ngay cả những từ rất phổ thông như *user*, *customer*, và *account* cũng có thể mang những ý nghĩa cụ thể, và những ý nghĩa đó thậm chí có thể thay đổi tùy theo việc bạn đang nói chuyện với một người ở bộ phận tài chính, marketing, hay engineering. Hãy dành thời gian để hiểu những từ nào mang ý nghĩa quan trọng đối với những người mà bạn định giao tiếp cùng, và dùng từ ngữ của họ khi có thể. Nếu bạn đang cố nói chuyện với nhiều nhóm cùng một lúc, hãy cung cấp một bảng thuật ngữ (glossary), hoặc ít nhất hãy có chủ đích trong việc mô tả ý bạn muốn nói khi dùng các thuật ngữ đó.

### Hình Ảnh Và Đồ Thị (Pictures and graphs)

Nếu bạn thực sự muốn giảm bớt độ phức tạp, hãy dùng hình ảnh. Không có cách nào dễ hơn để giúp mọi người hình dung được điều bạn đang nói tới. Nếu một thứ gì đó đang thay đổi, một bộ hình ảnh "trước" và "sau" có thể rõ ràng hơn cả một bài luận. Nếu một ý tưởng nằm gọn bên trong một ý tưởng khác, bạn có thể vẽ chúng lồng vào nhau; nếu chúng là những khái niệm song song, chúng có thể là những hình khối song song. Nếu có một hệ thống phân cấp (hierarchy), bạn có thể khắc họa nó dưới dạng một cái thang, một cái cây, hay một kim tự tháp. Nếu bạn đang biểu diễn một con người, việc dùng một hình que (stick figure) hay một emoji mặt cười sẽ rõ ràng hơn là chỉ vẽ một cái hộp.

Hãy lưu tâm đến những liên tưởng sẵn có: đừng dùng một hình trụ (cylinder) trên sơ đồ của bạn trừ khi bạn chấp nhận việc nhiều người đọc sẽ nghĩ về nó như một kho dữ liệu (datastore). Nếu bạn dùng màu sắc, một số khán giả của bạn sẽ cố diễn giải ý nghĩa của chúng, chẳng hạn như mặc định rằng những thành phần màu xanh lá là thứ nên được khuyến khích, còn những thành phần màu đỏ thì nên dừng lại.

Hình ảnh cũng có thể ở dạng đồ thị (graph) hay biểu đồ (chart). Nếu bạn có thể trình bày một mục tiêu và một đường có xu hướng tiến về phía mục tiêu đó (như trong Hình 5-2), thì sẽ dễ dàng thấy được thành công sẽ trông như thế nào. Tương tự, nếu đường của bạn đang có xu hướng tiến về phía một điểm thảm họa nào đó mà bạn đang muốn nhấn mạnh, thì nhu cầu cần có dự án có thể trở nên rõ ràng một cách đầy thấm thía.

_(Hình 5-2: Một đồ thị có thể cho thấy tiến độ hướng tới một mục tiêu.)_


## Thiết Kế (Designing)

Một khi việc thăm dò đã hoàn tất và phần việc đã được làm rõ, có lẽ bạn sẽ có rất nhiều ý tưởng về những gì xảy ra tiếp theo: bạn sẽ xây dựng hoặc thay đổi cái gì, và bạn sẽ tiếp cận theo hướng nào. Đừng cho rằng mọi người bạn làm việc cùng đều hiểu hoặc đồng ý với những ý tưởng đó. Ngay cả khi bạn không nghe thấy ý kiến phản đối nào lúc trao đổi về chúng, các đồng nghiệp của bạn có thể chưa thực sự thấm nhuần kế hoạch, và sự đồng thuận ngầm của họ có thể chẳng có ý nghĩa gì. Bạn sẽ phải nỗ lực để đảm bảo mọi người đều thống nhất quan điểm (aligned). Cách hiệu quả nhất để làm điều đó là viết mọi thứ ra giấy.

### Tại Sao Phải Chia Sẻ Bản Thiết Kế? (Why share designs?)

Trong Chương 2, tôi đã bàn về văn hóa công ty truyền miệng (oral) so với văn hóa thành văn (written). Công ty càng lớn thì văn hóa của bạn càng có khả năng đã dịch chuyển sang dạng thành văn, và sẽ có một mức kỳ vọng nào đó rằng bạn sẽ viết và review (rà soát) tài liệu thiết kế (design documentation). Đó là vì rất khó để nhiều người cùng nhau đạt được một thứ gì đó nếu không có sự hiểu biết chung, và cũng khó để chắc chắn rằng bạn có sự hiểu biết chung đó nếu không có một kế hoạch thành văn. Dù bạn đang tạo ra tính năng (feature), kế hoạch sản phẩm (product plan), API, kiến trúc (architecture), quy trình (process), cấu hình (configuration), hay thực sự là bất cứ thứ gì khác mà nhiều người cần phải có cùng một cách hiểu, bạn sẽ không thực sự biết liệu mọi người có hiểu và đồng ý hay không cho đến khi bạn viết nó ra.

Viết nó ra không có nghĩa là bạn cần một tài liệu đào sâu công nghệ dài 20 trang cho mỗi thay đổi nhỏ xíu. Một bản viết ngắn gọn, súc tích, dễ đọc có thể là hoàn hảo để đưa một nhóm người về (đúng nghĩa đen) cùng một trang giấy. Nhưng ít nhất bạn nên đưa vào những khía cạnh quan trọng của kế hoạch, và để người khác liên hệ với bạn nếu họ thấy có hiểm họa nào đó trên con đường bạn đi. Yêu cầu được review một bản thiết kế không chỉ có nghĩa là hỏi về tính khả thi của một kiến trúc hay một chuỗi các bước; nó còn bao gồm việc đồng thuận xem rốt cuộc bạn có đang giải quyết đúng vấn đề hay không và liệu các giả định của bạn về những team khác cùng các hệ thống hiện hữu có chính xác hay không. Một ý tưởng có vẻ là con đường hiển nhiên đối với một team có thể gây thêm việc cho hoặc phá vỡ các luồng công việc (workflow) của một org (tổ chức) khác. Như người bạn của tôi, Cian Synnott, nói: một bản thiết kế thành văn là một vòng lặp cải tiến (iteration) rất rẻ.

### Mẫu RFC (RFC templates)

Một cách tiếp cận phổ biến để chia sẻ thông tin theo kiểu này là tài liệu thiết kế (design document), thường được gọi là tài liệu yêu cầu góp ý (request for comment document, hay RFC). Mặc dù bạn sẽ thấy RFC được dùng ở nhiều công ty, thực ra không có một tiêu chuẩn nhất quán nào về việc một bản RFC nên trông như thế nào hay chúng được dùng ra sao. Mỗi công ty sẽ có mức độ chi tiết và mức độ trang trọng khác nhau, bạn sẽ chia sẻ rộng hơn hoặc hẹp hơn, việc góp ý (comment) có thể được khuyến khích hoặc không, và bạn có thể có hay không một bước phê duyệt (approval) chính thức hoặc một cuộc họp để thảo luận về thiết kế.

Tôi sẽ không lên tiếng về việc quy trình nào là tốt nhất — điều đó thực sự phụ thuộc vào văn hóa của bạn — nhưng tôi là một người rất ủng hộ việc có sẵn mẫu (template) cho các tài liệu kiểu như thế này.[^10] Cho dù chúng ta có là những kiến trúc sư tuyệt vời đến đâu, vẫn có rất nhiều điều cần phải nhớ khi thiết kế một hệ thống, quy trình hay thay đổi phức tạp. Và con người thì không giỏi để tâm đến tất cả mọi thứ. Như Atul Gawande, tác giả cuốn _The Checklist Manifesto: How to Get Things Right_ (Picador), nói:

> Chúng ta sinh ra không phải để có kỷ luật. Chúng ta sinh ra để hướng tới sự mới mẻ và phấn khích, chứ không phải để chú tâm cẩn thận vào từng chi tiết. Kỷ luật là thứ chúng ta phải nỗ lực mới có được. Việc dùng một danh sách kiểm tra (checklist) bằng cách nào đó khiến ta cảm thấy nó tầm thường, dưới tầm của ta, một điều đáng xấu hổ. Nó đi ngược lại những niềm tin ăn sâu về cách mà những người thực sự vĩ đại trong chúng ta — những người mà ta khao khát trở thành — xử lý các tình huống nhiều rủi ro và phức tạp. Những người thực sự vĩ đại thì gan dạ. Họ ứng biến. Họ không có giao thức (protocol) và checklist. Có lẽ quan niệm của chúng ta về chủ nghĩa anh hùng cần được cập nhật lại.[^11]

Gawande lập luận rằng việc dùng một checklist giúp chúng ta trao đổi với nhau, tránh những lỗi thường gặp, và đưa ra những quyết định đúng đắn một cách có chủ đích thay vì ngầm định. Một mẫu RFC tốt giúp bạn suy nghĩ thấu đáo qua các quyết định và nhắc bạn về những chủ đề mà bạn có thể quên mất. Việc trải qua bài tập tạo ra loại tài liệu này và trả lời một số câu hỏi (có lẽ là không thoải mái) về kế hoạch của bạn sẽ giúp đảm bảo rằng bạn đã không bỏ sót một loại vấn đề trọng yếu nào đó.

### RFC Gồm Những Gì? (What goes in an RFC?)

Công ty của bạn có thể đã có sẵn mẫu RFC riêng, và bạn nên tuân theo mẫu đó nếu nó tồn tại. Tuy nhiên, dưới đây là những đề mục (heading) mà tôi đưa vào mọi bản RFC, và là những thứ tôi cho rằng nên được đưa vào ở mức tối thiểu tuyệt đối.

**Bối cảnh (Context)** Tôi thích các tài liệu được neo vào không gian và thời gian. Khi ai đó tình cờ bắt gặp tài liệu này hai năm sau, phần đầu đề (header) nên cho họ đủ bối cảnh để quyết định xem nó có liên quan đến bất cứ thứ gì họ đang tìm kiếm hay không. Nó nên có một tiêu đề, tên tác giả, và ít nhất một mốc thời gian; tôi thích kiểu "tạo vào ngày" và "cập nhật lần cuối vào ngày", nhưng có một trong hai cái đó vẫn tốt hơn là chẳng có gì. Hãy đưa vào trạng thái (status) của tài liệu: liệu đó là một ý tưởng còn sơ khai, đang mở để review chi tiết, đã bị thay thế bởi một tài liệu khác, đang được triển khai, đã hoàn tất, hay đang tạm hoãn. Tôi thích một định dạng chuẩn cho phần header để việc đọc lướt một bản RFC thật nhanh trở nên thực sự dễ dàng, nhưng việc có sẵn thông tin còn quan trọng hơn việc thông tin đó được chuẩn hóa.

**Mục tiêu (Goals)** Phần mục tiêu nên giải thích vì sao rốt cuộc bạn lại làm việc này: nó nên cho thấy bạn đang cố giải quyết vấn đề gì hoặc bạn đang cố tận dụng cơ hội nào. Nếu có một bản tóm tắt sản phẩm (product brief) hay tài liệu yêu cầu sản phẩm (product requirements document), thì phần này có thể là một bản tóm lược của tài liệu đó, kèm theo một đường dẫn quay lại. Nếu mục tiêu lại làm nảy sinh câu hỏi "Được rồi, nhưng tại sao bạn lại làm điều đó?" thì bạn nên đi thêm một bước nữa và trả lời cả câu hỏi đó. Hãy cung cấp đủ thông tin để người đọc biết được liệu họ có nghĩ rằng bạn đang giải quyết đúng vấn đề hay không. Nếu họ không đồng ý, thì thật tuyệt — bạn đã phát hiện ra điều đó ngay bây giờ chứ không phải sau khi đã xây dựng nhầm thứ.

Mục tiêu không nên bao gồm các chi tiết triển khai (implementation details). Nếu bạn gửi cho tôi một bản RFC với mục tiêu "Tạo một API serverless để dịch tiếng gà kêu", tôi hoàn toàn có thể tin rằng đó đúng là thứ bạn đang cố làm, và tôi có thể review bản RFC đó và cố gắng đánh giá thiết kế của bạn. Nhưng nếu không biết vấn đề thực sự mà bạn đang cố giải quyết là gì và cho ai, tôi không thể đánh giá liệu đây có thực sự là cách tiếp cận đúng hay không. Bạn đã quy định trong mục tiêu rằng bạn đặt ra mục đích làm cho nó serverless, vậy là bạn đã đưa ra một quyết định thiết kế quan trọng mà không biện minh cho nó. Cách triển khai cụ thể nên phục vụ cho mục tiêu; nó không nên là mục tiêu. Hãy để các quyết định thiết kế cho phần thiết kế.

**Thiết kế (Design)** Phần thiết kế trình bày cách bạn dự định đạt được mục tiêu. Hãy đảm bảo rằng bạn đưa vào đủ thông tin để người đọc đánh giá được liệu giải pháp của bạn có hoạt động hay không. Hãy cung cấp cho khán giả của bạn những gì họ cần biết. Nếu bạn đang viết cho những người dùng tiềm năng hoặc các product manager, hãy đảm bảo bạn nói rõ về chức năng và các giao diện (interface) mà bạn dự định cung cấp cho họ. Nếu bạn sẽ phụ thuộc vào các hệ thống hay thành phần (component) nào đó, hãy nêu cách bạn muốn dùng chúng, để người đọc có thể chỉ ra những hiểu lầm về năng lực của chúng.

Phần thiết kế của bạn có thể chỉ là vài đoạn văn, hoặc có thể là 10 trang dày đặc. Nó có thể là một bài thuật chuyện (narrative), một tập hợp các gạch đầu dòng, một loạt các tiểu mục có đề mục, hoặc bất kỳ định dạng nào khác truyền tải thông tin một cách rõ ràng.

Tùy vào việc bạn đang cố làm gì, phần thiết kế có thể bao gồm:

- API
- Mã giả (pseudocode) hoặc các đoạn mã (code snippet)
- Sơ đồ kiến trúc (architectural diagram)
- Mô hình dữ liệu (data model)
- Wireframe hoặc ảnh chụp màn hình
- Các bước trong một quy trình
- Mô hình tư duy (mental model) về cách các thành phần ghép nối với nhau
- Sơ đồ tổ chức (organizational chart)
- Chi phí cho nhà cung cấp (vendor cost)
- Các phụ thuộc (dependency) vào những hệ thống khác

Điều quan trọng là cuối cùng, người đọc của bạn nên hiểu được bạn dự định làm gì và có thể nói cho bạn biết liệu họ có nghĩ rằng nó sẽ hoạt động hay không.

[^10]: Tôi đã viết một bài blog cho blog kỹ thuật của Squarespace, trong đó có kèm một mẫu ví dụ: "The Power of 'Yes, if': Iterating on Our RFC Process".

[^11]: Ông tiếp tục chỉ ra rằng các checklist cứu được mạng người. Số ít người đọc cuốn sách này sẽ phải chịu trách nhiệm cho những hệ thống tối quan trọng đến tính mạng, nhưng nếu bạn thuộc số đó, thì xin hãy có giao thức và checklist!


> ### Sai Còn Hơn Mơ Hồ (Wrong Is Better Than Vague)
>
> Tôi thường thấy người ta viết phần thiết kế (design section) này một cách hơi vòng vo, mập mờ — hoặc né tránh việc cam kết vào một kế hoạch cụ thể — bởi vì họ không muốn người khác tranh cãi với mình về các chi tiết. Nhưng việc bạn bị sai hay gây tranh cãi lại là cách dùng thời gian tốt hơn so với việc bạn mơ hồ. Nếu bạn sai, người ta sẽ nói cho bạn biết và bạn sẽ học được điều gì đó, rồi bạn có thể đổi hướng nếu cần. Nếu bạn đang thử nghiệm một ý tưởng gây tranh cãi, bạn có thể biết được sớm liệu các đồng nghiệp có phản đối cách tiếp cận của bạn hay không. Việc có bất đồng về thiết kế của bạn không có nghĩa là bạn buộc phải đổi hướng, nhưng nó cho bạn thông tin mà lẽ ra bạn đã không có được.
>
> Sau đây là hai mẹo giúp thiết kế của bạn chính xác hơn:
>
> - **Hãy nói rõ ai hoặc cái gì đang thực hiện hành động cho từng động từ một.** Nếu bạn thấy mình đang viết ở thể bị động, kiểu như "Dữ liệu sẽ được mã hóa khi truyền đi" hay "Gói tin JSON sẽ được giải nén", thì bạn đang che giấu thông tin và bắt người đọc phải đoán. Thay vào đó, hãy viết bằng những động từ chủ động có một chủ ngữ thực hiện hành động: "Client sẽ mã hóa dữ liệu trước khi truyền đi" hay "Thành phần Parse sẽ giải nén gói tin JSON."[^12]
> - **Đây là một mẹo đã thay đổi cuộc chơi đối với tôi:** Việc dùng thêm vài từ hoặc thậm chí lặp lại chính mình là chuyện hoàn toàn ổn nếu điều đó giúp tránh mơ hồ. Như kỹ sư phần mềm kiêm tác giả Eva Parish khuyên trong bài viết "What I Think About When I Edit" (Tôi nghĩ gì khi biên tập) của cô:
>
>> Thay vì nói "cái này" (this) hay "cái đó" (that), bạn nên thêm một danh từ vào để chỉ rõ chính xác bạn đang nói đến cái gì, dù bạn vừa mới nhắc đến nó.
>>
>> Ví dụ: Chúng ta chỉ còn lại hai thùng. Để giải quyết việc này (this), chúng ta nên đặt mua thêm.
>>
>> Bản sửa lại: Chúng ta chỉ còn lại hai thùng. Để giải quyết tình trạng thiếu hàng này, chúng ta nên đặt mua thêm.
>
> Kể từ khi đọc bài viết của Eva, tôi để ý thấy rất nhiều ví dụ trong đó một từ "this" hay "that" trơ trọi trong tài liệu thiết kế đã che mờ thông tin. Ví dụ: "Có một đề xuất thay thế OldSolution, vốn được xây dựng để cung cấp OriginalFunctionality, bằng NewSolution. TeamB cần cái này (this), nên chúng ta nên thảo luận về các yêu cầu." TeamB cần cái gì: bản đề xuất, chức năng gốc, hay giải pháp mới?
>
> Nếu bạn chật vật với việc viết lách, hãy nhớ rằng đó là một kỹ năng học được. Bất kỳ nền tảng học tập nào mà công ty bạn có quyền truy cập đều có lẽ sẽ có một khóa học về viết kỹ thuật. Hoặc cân nhắc các khóa học của Google, Technical Writing One và Technical Writing Two. Trang web Write the Docs cũng cung cấp vô số tài nguyên về cách viết tốt.

**Security/privacy/compliance (bảo mật/quyền riêng tư/tuân thủ)** Bạn có gì đáng để bảo vệ, và bạn đang bảo vệ nó khỏi ai? Kế hoạch của bạn có chạm tới hoặc thu thập dữ liệu người dùng theo bất kỳ cách nào không? Nó có mở ra những điểm truy cập mới hướng ra thế giới bên ngoài không? Bạn lưu trữ các khóa (key) hay mật khẩu mà bạn định dùng như thế nào? Bạn đang bảo vệ chống lại các mối đe dọa từ bên trong (insider) hay bên ngoài, hay cả hai? Ngay cả khi bạn nghĩ rằng không có vấn đề bảo mật nào và tin rằng phần này không liên quan, hãy viết ra lý do vì sao bạn tin như vậy.

**Alternatives considered/prior art (các phương án đã cân nhắc/công trình có trước)** Nếu bạn có thể giải quyết chính bài toán này bằng bảng tính (spreadsheet), liệu bạn có còn muốn làm nó không?[^13] Phần "alternatives considered" là nơi bạn chứng minh (cho chính mình và cho người khác!) rằng bạn ở đây để giải quyết vấn đề chứ không phải chỉ đang hào hứng với giải pháp. Nếu bạn thấy mình bỏ qua phần này vì bạn chẳng cân nhắc phương án nào khác, thì đó là một dấu hiệu cho thấy có lẽ bạn chưa suy nghĩ thấu đáo về vấn đề. Tại sao những giải pháp đơn giản hơn hoặc các sản phẩm có sẵn (off-the-shelf) lại không dùng được? Đã có ai khác ở công ty bạn từng thử một thứ tương tự chưa, và tại sao giải pháp của họ lại không phù hợp? Tôi có một nguyên tắc rằng nếu một lựa chọn nghe có vẻ hợp lý đã tồn tại sẵn bên trong công ty mà chúng tôi lại không định dùng nó, thì tác giả RFC phải gửi bản thiết kế mới cho những người sở hữu hệ thống đó và cho họ cơ hội phản hồi.

Đó là những heading mà tôi cho rằng nhất định phải có, ngay cả trên một RFC tí hon. Chúng là các phần "giữ cho bạn trung thực"! Nhưng còn có một số phần khác thường rất hữu ích nếu bạn muốn khai thác tối đa giá trị từ tài liệu mình đang viết.

**Background (bối cảnh)** Chuyện gì đang diễn ra ở đây? Người đọc cần thông tin gì để đánh giá thiết kế này? Bạn có thể đưa vào một bảng thuật ngữ (glossary) nếu bạn đang dùng các tên dự án nội bộ, từ viết tắt, hay những thuật ngữ công nghệ ngách mà người review có thể không biết.

**Trade-offs (đánh đổi)** Thiết kế của bạn có những nhược điểm gì? Bạn đang cố ý chấp nhận những đánh đổi nào vì bạn cho rằng mặt hại là xứng đáng so với lợi ích?

**Risks (rủi ro)** Điều gì có thể đi sai? Điều tệ nhất có thể xảy ra là gì? Nếu bạn hơi lo lắng về độ phức tạp của hệ thống, độ trễ (latency) tăng thêm, hay việc team thiếu kinh nghiệm với một công nghệ nào đó, thì đừng giấu nỗi lo ấy: hãy cảnh báo người review của bạn và cung cấp cho họ đủ thông tin để tự rút ra kết luận về nó.

**Dependencies (phụ thuộc)** Bạn đang trông đợi điều gì từ các team khác? Nếu bạn sẽ cần một team khác cấp phát hạ tầng (provision infrastructure) hoặc viết code, hoặc nếu bạn cần bộ phận security, legal (pháp lý), hay comms (truyền thông) phê duyệt dự án của mình, thì bạn cần dành cho họ bao nhiêu thời gian? Họ có biết là bạn sắp tới không?

**Operations (vận hành)** Nếu bạn đang viết một hệ thống mới, ai sẽ vận hành nó? Bạn sẽ giám sát (monitor) nó như thế nào? Nếu nó cần sao lưu (backup) hay các bài kiểm thử khôi phục sau thảm họa (disaster recovery), ai sẽ chịu trách nhiệm cho những việc đó?

## Cạm Bẫy Kỹ Thuật (Technical pitfalls)

Mặc dù đây không được dụng ý là một cuốn sách về kỹ thuật hay kiến trúc, tôi vẫn muốn chỉ ra một vài cạm bẫy mà tôi thường thấy trong tài liệu thiết kế. Hãy tự bắt lấy chúng để người khác khỏi phải làm việc đó.

**Đây là một vấn đề hoàn toàn mới (nhưng thực ra không phải)** Thỉnh thoảng cũng có ngoại lệ, nhưng vấn đề của bạn gần như chắc chắn không hề mới toanh. Tôi đã nói về việc tìm kiếm các dự án có trước và liên quan, nhưng điều này đủ quan trọng để nhắc lại ở đây. Đừng bỏ lỡ cơ hội học hỏi từ người khác, và hãy cân nhắc tái sử dụng các giải pháp có sẵn.

**Cái này trông dễ mà!** Một số dự án khó hơn vẻ ngoài của chúng một cách đầy cám dỗ, và có thể bạn sẽ không nhận ra điều đó cho đến khi bạn đã lún sâu vào mớ bòng bong của việc triển khai chúng. Kỹ sư phần mềm không phải lúc nào cũng thực sự thấm nhuần được rằng các lĩnh vực khác cũng phong phú, tinh tế và phức tạp như lĩnh vực của chính họ. Chẳng hạn, họ có thể nhìn vào một hệ thống kế toán và cho rằng mình có thể xây một hệ thống tốt hơn, gọn gàng hơn, đơn giản hơn. Làm sao mà các team trước đó lại có thể đổ hàng nghìn giờ-kỹ-sư (engineer-hours) vào cái này cơ chứ!? Nhưng việc xây một hệ thống kế toán (hay một hệ thống tính lương, hay một hệ thống tuyển dụng, hay thậm chí một thứ gì đó để chia sẻ chính xác lịch on-call) thực ra là một bài toán khó. Nếu nó có vẻ tầm thường, ấy là vì bạn không hiểu nó.

**Xây dựng cho hiện tại (Building for the present)** Nếu bạn đang xây cho trạng thái thế giới đúng như nó đang hiện hữu ngay lúc này, liệu giải pháp của bạn có còn hoạt động trong ba năm nữa không? Ngay cả khi bạn đang thiết kế cho số lượng người dùng và số request gấp năm lần hiện tại, vẫn còn những chiều khác để cân nhắc. Nếu hệ thống cần biết về tất cả các team hoặc tất cả các sản phẩm ở công ty bạn, thì chuyện gì sẽ xảy ra khi công ty phát triển, hay có các thương vụ thâu tóm (acquisition), hoặc bị thâu tóm? Nếu bạn có số sản phẩm gấp năm lần, liệu thành phần này có trở thành nút thắt cổ chai (bottleneck) khi mọi người phải chờ một team thêm logic tùy chỉnh cho họ không? Nếu team của bạn tăng gấp đôi quy mô, liệu các thành viên của nó có còn làm việc được trong codebase này không?

**Xây dựng cho tương lai xa lắc xa lơ (Building for the distant, distant future)** Nếu bạn đang thiết kế cho mức sử dụng lớn hơn mức hiện tại vài bậc độ lớn (orders of magnitude), liệu bạn có một lý do thực sự để làm to đến vậy không? Nếu việc xử lý nhiều người dùng hơn là chuyện vặt, thì tuyệt, cứ làm đi, nhưng hãy cảnh giác với những giải pháp thiết kế quá mức (over-engineered) phức tạp hơn nhiều so với mức cần thiết. Nếu bạn đang thêm cân bằng tải (load balancing) tùy chỉnh, thêm bộ nhớ đệm (caching), hay tự động chuyển đổi dự phòng giữa các vùng (region failover), hãy giải thích tại sao nó xứng đáng với thời gian và công sức bỏ thêm. "Có thể sau này ta sẽ cần đến nó" không phải là một lời biện minh đủ tốt.[^14]

**Mọi người dùng chỉ cần…** Nếu bạn có năm người dùng, có lẽ bạn có thể đích thân dạy từng người trong số họ tất cả những quy tắc bí hiểm của hệ thống. Nếu bạn có hàng trăm người dùng, hoặc nhiều hơn, họ sẽ làm sai; nếu bạn không lên kế hoạch cho điều đó, thiết kế của bạn sẽ không chạy được. Bất kỳ phần nào trong giải pháp của bạn liên quan đến việc con người phải thay đổi quy trình làm việc hay hành vi của họ đều sẽ khó khăn và cần phải là một phần của thiết kế.

**Phần khó để tính sau** Cái này phổ biến trong các cuộc di trú (migration): bạn dành cả một quý để xây dựng và triển khai hệ thống, đánh bóng nó, làm cho nó hoàn hảo cho một vài trường hợp sử dụng (use case) dễ dàng — rồi sau đó bạn phải tìm cách làm cho nó hoạt động với những trường hợp khó hơn. Chuyện gì xảy ra nếu hóa ra điều đó là bất khả thi? Việc phớt lờ phần khó của dự án cũng có thể đồng nghĩa với việc đẩy sự phức tạp sang cho người khác, chẳng hạn như bắt mọi bên đang gọi (caller) một API hiện hữu phải thay đổi code của họ thay vì giữ tương thích ngược (backward compatible), hoặc buộc các client của bạn phải tự viết logic riêng để diễn giải những thông tin bí hiểm và rải rác.

**Giải quyết bài toán nhỏ bằng cách làm cho bài toán lớn khó hơn** Nếu bạn có vô số dự án tí hon với nhân sự gần như chỉ đủ để chống chế qua ngày, bạn sẽ thấy người ta lách qua những vấn đề khó bằng những cách chắp vá (hacky) thay vì đối diện trực tiếp với chúng. Những giải pháp gắn tạm này thường có các phụ thuộc ẩn vào hành vi của hệ thống hiện hữu, nghĩa là sau này sẽ khó triển khai một giải pháp toàn diện hơn. Nếu tổ chức của bạn từ chối đầu tư vào việc giải quyết vấn đề cốt lõi, có thể bạn chẳng có lựa chọn nào khác, nhưng ít nhất hãy nêu nó ra trong thiết kế của bạn. Hãy nghĩ xem làm thế nào bạn có thể giải quyết bài toán nhỏ hơn mà không làm cho bài toán lớn hơn trở nên kém khả thi đi.

**Đây không thực sự là viết lại (nhưng đúng là vậy!)** Nếu bạn đang nhìn vào một hệ thống phần mềm khổng lồ và hình dung nó ở một hình hài khác, hãy thành thật với bản thân và với người khác về việc điều đó sẽ tốn bao nhiêu công sức. Chẳng hạn, bạn có thể tưởng tượng rằng mình "chỉ" việc lấy phần logic nghiệp vụ ra và tái cấu trúc (refactor) nó, hoặc tái kiến trúc (rearchitect) nó cho đám mây (cloud). Nhưng trừ phi code của bạn đã rất mô-đun hóa và được tổ chức tốt (mà nếu vậy thì, bạn có chắc là bạn cần tái kiến trúc không?), nhiều khả năng bạn sẽ rốt cuộc viết lại nhiều hơn rất nhiều so với dự định. Nếu dự án của bạn là một cuộc "viết lại từ đầu" được ngụy trang, hãy thành thật với chính mình và thừa nhận điều đó.

**Nhưng nó có vận hành được không?** Nếu bạn còn chật vật để nhớ một thứ gì đó hoạt động ra sao vào 3 giờ chiều, thì bạn sẽ chẳng hiểu nổi nó vào 3 giờ sáng đâu. Và những người gia nhập team của bạn sau khi bạn đã rời đi sẽ thấy nó còn khó hơn nhiều. Hãy chắc chắn rằng bạn tạo ra một thứ gì đó mà người khác có thể suy luận được về nó. Hãy hướng tới việc làm cho các hệ thống có thể quan sát được (observable) và có thể gỡ lỗi được (debuggable). Hãy làm cho các quy trình của bạn nhàm chán nhất và tự-ghi-tài-liệu (self-documenting) hết mức có thể.

> _**Giải thích:** "3 giờ chiều" tượng trưng cho lúc bạn tỉnh táo, minh mẫn nhất; còn "3 giờ sáng" là khi bạn bị gọi dậy xử lý sự cố on-call, đầu óc mơ màng, áp lực cao. Ý tác giả: nếu một hệ thống đã khó hiểu lúc bạn tỉnh táo, thì khi khủng hoảng giữa đêm nó sẽ thành cơn ác mộng — nên hãy thiết kế cho đơn giản, dễ hiểu._

Nói đến chuyện vận hành được, nếu nó sẽ chạy trong môi trường production, hãy quyết định ai sẽ on-call cho nó và đưa điều đó vào RFC. Nếu đó là chính team của bạn, hãy đảm bảo bạn có nhiều hơn ba người (lý tưởng là ít nhất sáu người), nếu không bạn đang tự đẩy mình vào cảnh kiệt sức (burnout) và bỏ lỡ các cuộc gọi báo động (dropped page).

**Bàn luận nhiều nhất về những quyết định nhỏ nhất** Ai mà chẳng mê một cuộc tranh luận bikeshed cho đã đời! Thành ngữ "bikeshedding" bắt nguồn từ "Law of Triviality" (Định luật về sự tầm phào) năm 1957 của C. Northcote Parkinson, vốn cho rằng vì bàn luận về một vấn đề tầm phào dễ hơn nhiều so với một vấn đề khó nhằn, nên đó chính là nơi các team có xu hướng dành thời gian của mình.[^15] Ví dụ của Parkinson là một ủy ban hư cấu đang đánh giá các bản kế hoạch cho một nhà máy điện hạt nhân nhưng lại dành phần lớn thời gian cho những chủ đề dễ nắm bắt nhất, như việc dùng vật liệu gì để làm nhà để xe đạp cho nhân viên.[^16] Dân kỹ thuật thường ý thức được khái niệm bikeshedding, nhưng ngay cả những người kỳ cựu cũng trôi dạt vào việc viết những đoạn văn dài lê thê về những quyết định tầm phào, dễ đảo ngược nhất, trong khi chẳng hề đụng chạm gì đến những quyết định khó nắm bắt hơn hoặc khó đạt được đồng thuận hơn.

> _**Giải thích:** "Bikeshedding" (tranh luận về nhà để xe đạp) chỉ thói quen sa đà bàn cãi những chuyện vụn vặt, dễ hiểu, trong khi bỏ bê những vấn đề thực sự quan trọng và khó. Ở Việt Nam có thể ví như cả cuộc họp dồn hết thời gian cãi nhau nên sơn tường phòng họp màu gì, còn ngân sách hay chiến lược lớn thì gật đầu cho qua._

Đây mới chỉ là một vài cạm bẫy phổ biến. Có lẽ bạn đã để ý thấy những cái khác nữa. Hãy bổ sung chúng vào danh sách của bạn và thật sự chắc chắn rằng chính bạn không sa vào chúng.

[^12]: Tiến sĩ Rebecca Johnson đưa ra bài kiểm tra hay nhất mà tôi từng đọc để phát hiện việc vô tình dùng thể bị động: "Nếu bạn có thể chèn 'bởi lũ thây ma' (by zombies) ngay sau động từ, thì bạn đang dùng thể bị động." Nó gần như luôn đúng. "Dữ liệu sẽ được mã hóa khi truyền đi [bởi lũ thây ma]." Cảm ơn nhé, lũ thây ma!

[^13]: Nếu bạn mê bảng tính và điều này chỉ khiến dự án trở nên hấp dẫn hơn với bạn, thì hãy thay thế bằng bất cứ công nghệ nào mà bạn thấy nhàm chán nhất.

[^14]: Một trong những câu nói đắt giá nhất từng được thốt ra trong ngành kỹ thuật phần mềm.

[^15]: Parkinson cũng đặt ra định luật rằng "công việc nở ra để lấp đầy khoảng thời gian sẵn có để hoàn thành nó." Ông này thật là thâm thúy!

[^16]: _(Chú thích gốc tham chiếu đến ví dụ nhà để xe đạp dành cho nhân viên của Parkinson; nội dung chú thích không trích xuất được từ bản PDF.)_


## Viết Code (CODING)

Hầu hết các dự án phần mềm sẽ liên quan đến việc viết rất nhiều code mới hoặc thay đổi code hiện có. Trong phần này, tôi sẽ nói về cách một project lead có thể tham gia vào loại công việc kỹ thuật thực hành (hands-on) này. (Nếu bạn không phải là software engineer, hãy thay vào đó bằng bất kỳ công việc kỹ thuật cốt lõi nào phù hợp với bạn ở đây.)

### Bạn Có Nên Viết Code Trên Dự Án Không? (Should you code on the project?)

Với tư cách là project lead, lượng code bạn đóng góp sẽ thay đổi tùy theo quy mô dự án, quy mô đội ngũ, và sở thích của chính bạn. Nếu bạn ở trong một đội rất nhỏ, có thể bạn sẽ chìm sâu trong từng thay đổi chi tiết. Trên một dự án có nhiều đội (team), bạn có thể thỉnh thoảng đóng góp một số tính năng, hoặc chỉ những bản sửa lỗi nhỏ, hoặc bạn có thể làm việc ở mức cao hơn và không viết code chút nào. Nhiều project lead nhận ra rằng họ review (rà soát) rất nhiều code, nhưng không tự viết nhiều.

Như Joy Ebertz chỉ ra, "Viết code hiếm khi là việc có đòn bẩy cao nhất mà bạn có thể dành thời gian cho nó. Hầu hết code tôi viết ngày nay có thể được viết bởi một người ít kinh nghiệm hơn nhiều." Tuy nhiên, Ebertz lưu ý rằng viết code mang lại cho bạn một độ sâu hiểu biết mà khó có được bằng cách khác và giúp bạn phát hiện vấn đề. Hơn nữa, "Nếu dành một ngày mỗi tuần để viết code giúp bạn giữ được sự gắn kết và hào hứng đi làm, thì nhiều khả năng bạn sẽ làm tốt hơn ở phần còn lại của công việc." Cuối cùng, việc tiếp tục tham gia vào khâu triển khai (implementation) đảm bảo rằng bạn cảm nhận được cái giá của chính những quyết định kiến trúc của mình ngang bằng với đội ngũ của bạn.

Tuy nhiên, hãy để ý xem liệu bạn có đang đóng góp code mà phải đánh đổi bằng những việc khó hơn, quan trọng hơn hay không. Đây là một dạng của việc "ăn vặt" (snacking) mà tôi đã đề cập trong Chương 4: nhận lấy công việc mà bạn biết cách làm (và có vòng phản hồi ngắn hơn) và né tránh những quyết định thiết kế lớn, khó khăn hoặc những nước đi mang tính tổ chức then chốt.

> _**Giải thích:** "Snacking" (ăn vặt) ở đây là phép ẩn dụ: giống như ai đó liên tục bốc đồ ăn vặt cho dễ vì đói và lười nấu một bữa cơm tử tế, kỹ sư cũng có xu hướng nhặt những task nhỏ dễ làm, có cảm giác hoàn thành nhanh, thay vì ngồi xuống giải quyết bài toán lớn, mơ hồ và khó nhằn — vốn mới là việc thực sự quan trọng._

---

_(Chú thích 16: Có lần tôi viết một bài thuyết trình mà một người nọ không để lại bình luận nào trên toàn bộ bộ slide 83 trang, ngoại trừ việc gợi ý thay thế bức ảnh "bikeshed" mà tôi đã chèn vào một trong các slide. Chuyện có thật đấy! Tôi không nghĩ họ đang mỉa mai.)_

> _**Giải thích:** "Bikeshed" (nhà để xe đạp) nhắc đến "bikeshedding" — Định luật Vô vị của Parkinson: trong một cuộc họp, người ta dành quá nhiều thời gian tranh cãi những chuyện vặt vãnh, dễ hiểu (như sơn nhà để xe đạp màu gì) thay vì những vấn đề lớn, phức tạp (như xây lò phản ứng hạt nhân). Ở đây tác giả đùa rằng người đọc slide chỉ chăm chăm góp ý về cái ảnh, đúng kiểu bikeshedding._

### Hãy Là Tấm Gương, Nhưng Đừng Là Nút Thắt Cổ Chai (Be an exemplar, but not a bottleneck)

Với tư cách là người chịu trách nhiệm đẩy dự án tiến lên, thời gian của bạn sẽ khó dự đoán hơn so với người khác. Bạn cũng có lẽ sẽ có nhiều cuộc họp hơn mọi người. Vậy nên nếu bạn nhận những vấn đề lớn nhất, quan trọng nhất, nhiều khả năng bạn sẽ mất nhiều thời gian hơn người khác mới bắt tay vào việc viết code, điều này có thể chặn (block) người khác và biến bạn thành một nút thắt cổ chai (bottleneck). Nếu bạn viết code, hãy cố gắng chọn công việc không nhạy cảm về thời gian hoặc không nằm trên critical path (đường găng, chuỗi công việc quyết định tiến độ).

Hãy coi code của bạn như một đòn bẩy để giúp đỡ mọi người khác. Katrina Owen, đồng tác giả cuốn _99 Bottles of OOP_ và là một staff engineer tại GitHub, kể cho tôi nghe về một dự án nơi cô tạo ra một cách viết test (kiểm thử) chuẩn cho việc phân trang API (API pagination), rồi thay thế tất cả các test hiện có bằng cách tiếp cận của mình. Bằng việc thay đổi tất cả các test phân trang hiện tại, cô cũng đang ngầm cải thiện các test trong tương lai: bất kỳ ai tạo một test mới sẽ sao chép theo mẫu (pattern) đã có sẵn ở đó.

Hãy hướng đến việc làm sao cho các giải pháp của bạn trao quyền (empower) cho đội ngũ, chứ không phải để giành làm thay họ. Ross Donaldson, một staff engineer làm việc về các hệ thống cơ sở dữ liệu, đã mô tả một phần công việc của mình với tôi là "trinh sát và vẽ bản đồ" (scouting and cartography):

> Tôi quay về với đội và nói, "Tôi đã tìm thấy vấn đề này, con sông kia, những tài nguyên nọ," rồi tất cả chúng tôi có thể cùng nhau bàn xem chúng tôi muốn tiếp cận thông tin mới này như thế nào. Sau đó có lẽ tôi sẽ đi ra ngoài và dựng một cây cầu thô sơ bắc qua con sông mới, và đội sẽ sở hữu (own) và cải thiện nó. Tôi đưa ra một hai ý kiến và nhắc mọi người về một số công cụ họ đang có trong tay, nhưng ngoài ra thì ưu tiên cảm giác làm chủ (sense of ownership) của họ hơn là cảm giác về tính thẩm mỹ trong code của chính tôi.

Polina Giralt, senior staff engineer tại Squarespace, bổ sung thêm:

> Nếu có thứ gì đó chỉ mình tôi hiểu, tôi sẽ làm nó, nhưng cứ nhất quyết đòi phải có ai đó pair (ghép cặp) cùng với tôi. Hoặc nếu đó là tình huống khẩn cấp và tôi biết cách khắc phục, tôi sẽ tự làm và giải thích lại sau. Hoặc tôi sẽ viết code để thiết lập một pattern mới, rồi sau đó bàn giao (hand off) cho người khác tiếp tục triển khai nó. Cách đó buộc phải có sự chia sẻ kiến thức.

Thay vì tự mình ôm hết mọi thay đổi quan trọng, hãy tìm cơ hội cho người khác phát triển, bằng cách trao đổi về các chi tiết hoặc pair programming (lập trình theo cặp) trên thay đổi đó. Pairing chia sẻ kiến thức và xây dựng kỹ năng cho người khác. Pairing cũng có nghĩa là bạn có thể nhảy vào ở phần then chốt của một thay đổi, rồi để đồng nghiệp hoàn thành nốt phần việc.

Nếu bạn đang review code và các thay đổi, hãy ý thức về việc các bình luận của bạn được tiếp nhận như thế nào. Ngay cả khi bạn nghĩ rằng mình gần gũi và thân thiện, thì việc một staff engineer bình luận về công việc của họ vẫn có thể khiến những kỹ sư mới vào nghề (early-career) cảm thấy e dè. Bạn muốn phần còn lại của đội nghĩ về bạn như một nguồn lực để học hỏi, chứ không phải như một người chỉ trích mọi quyết định và khiến họ cảm thấy mình kém cỏi. Đôi khi tốt hơn là cứ để ai đó thiết lập một pattern "đủ tốt" mà không bác bỏ họ, ngay cả khi bạn đã có thể làm tốt hơn. Ngoài ra, hãy cẩn thận đừng để mình làm tất cả các lượt code review — nếu không bạn sẽ là một single point of failure (điểm chịu lỗi đơn lẻ, nơi mà chỉ cần nó hỏng là cả hệ thống tê liệt) và phần còn lại của đội sẽ không học hỏi được nhiều.

Một staff+ engineer là tấm gương theo một cách khác, ngầm hơn: bất cứ điều gì bạn làm sẽ đặt ra kỳ vọng cho cả đội. Vì lý do đó, việc tạo ra sản phẩm tốt là rất quan trọng. Hãy đạt hoặc vượt các tiêu chuẩn testing của bạn, thêm những comment (chú thích) và tài liệu hữu ích, và hết sức cẩn trọng với việc đi đường tắt. Nếu bạn là người kỳ cựu nhất trong đội mà bạn lại cẩu thả, thì bạn sẽ có một đội cẩu thả. (Tôi sẽ nói thêm về việc làm hình mẫu — role model — trong Chương 7.)

## Giao Tiếp (COMMUNICATING)

Giao tiếp tốt là chìa khóa để giao một dự án đúng hạn. Nếu các đội không trò chuyện với nhau, bạn sẽ không tiến triển được. Và nếu bạn không trò chuyện với những người bên ngoài dự án, các stakeholder (bên liên quan) của bạn sẽ không biết mọi thứ đang diễn ra thế nào. Hãy cùng xem xét cả hai loại giao tiếp này.

### Trò Chuyện Với Nhau (Talking to each other)

Hãy tìm cơ hội cho các thành viên trong đội của bạn trò chuyện với nhau thường xuyên và xây dựng các mối quan hệ, kể cả (hoặc có lẽ đặc biệt là) trong các đội làm việc hoàn toàn từ xa (fully remote). Việc liên hệ và đặt câu hỏi nên có cảm giác dễ dàng, và họ nên thoải mái với nhau đủ để có thể bất đồng quan điểm mà không khiến không khí trở nên căng thẳng. Bạn có thể làm cho việc xây dựng mối quan hệ dễ dàng hơn bằng các cuộc họp chung, các kênh Slack thân thiện, các buổi demo, và các sự kiện giao lưu. Nếu bạn chỉ có một số ít đội, những người chủ chốt từ các đội lân cận có thể tham dự các cuộc họp hoặc standup của nhau. Mục tiêu là sự quen thuộc thoải mái.

Sự quen thuộc cũng sẽ khiến việc đặt câu hỏi làm rõ trở nên an toàn hơn. Các kỹ sư không quen biết nhau có thể cảm thấy không thoải mái khi nói "Tôi không hiểu thuật ngữ đó nghĩa là gì" hoặc "Hệ quả của vấn đề bạn vừa mô tả là gì?". Kết quả là sẽ khó hơn để làm việc cùng nhau, chia sẻ kiến thức, và phát hiện ra những hiểu lầm. Hãy hướng đến chỗ mà việc đội của bạn đặt câu hỏi và thừa nhận những gì họ chưa biết trở thành điều bình thường.

### Chia Sẻ Trạng Thái (Sharing status)

Dự án của bạn có những người khác quan tâm đến nó: các stakeholder, các sponsor (người bảo trợ), các đội khách hàng (customer team) đang chờ bạn hoàn thành. Hãy làm cho việc tìm hiểu xem mọi chuyện đang diễn ra thế nào trở nên dễ dàng đối với họ, và đặt kỳ vọng của họ về thời điểm bạn sẽ đạt được các milestone (cột mốc) khác nhau. Điều đó có thể có nghĩa là những cuộc trò chuyện một-một (one-on-one), các bản cập nhật email theo nhóm định kỳ, hoặc một bảng điều khiển dự án (project dashboard) hiển thị các trạng thái.

Khi bạn hiểu được tiến độ của dự án, có lẽ bạn sẽ nắm bắt được rất nhiều chi tiết và sắc thái về việc ai đang làm gì, điều gì dự kiến sẽ xảy ra khi nào, và mỗi phần của dự án đang diễn ra ra sao. Khi bạn cung cấp các bản cập nhật trạng thái, bạn có thể có xu hướng chia sẻ tất cả những gì mình biết: càng nhiều thông tin thì càng tốt, đúng không? Không hẳn vậy! Quá nhiều chi tiết có thể che mờ thông điệp tổng thể và khiến khán giả của bạn khó rút ra được kết luận mà bạn dự định.

Thay vào đó, hãy giải thích trạng thái của bạn theo góc độ tác động (impact) và hãy nghĩ về điều mà khán giả thực sự muốn biết. Có lẽ họ không quan tâm rằng bạn đã dựng lên ba microservice; họ quan tâm đến việc người dùng giờ đây có thể làm được gì, và khi nào họ sẽ có thể làm được điều tiếp theo. Nếu đang dần rõ ràng rằng bạn sẽ không kịp một ngày milestone then chốt, thì đó là một sự thật bạn sẽ muốn truyền đạt. Nhưng nếu một đội bị trễ theo cách không làm thay đổi ngày giao của bạn, thì sự chậm trễ đó có thể không liên quan đến họ. Việc nêu nó ra thậm chí có thể trông như bạn đang cố leo thang (escalate) một việc không cần phải leo thang.

Nếu bạn nghĩ rằng khán giả của mình thực sự sẽ muốn biết tất cả các chi tiết, thì ít nhất hãy mở đầu bằng những thông tin tiêu đề (headlines). Đừng cho rằng họ sẽ chịu khó sàng lọc qua bản cập nhật của bạn để tìm những sự thật then chốt, hoặc đọc giữa các dòng để nắm bắt các sắc thái. Nếu điều gì đó chưa rõ ràng, hãy nêu rõ những điểm cần rút ra. Hãy luyện thói quen tiếp nối các sự thật bằng câu "Điều đó có nghĩa là…" hoặc giải thích rằng bạn đang làm một việc gì đó "để chúng ta có thể…".

Hãy thực tế và trung thực về trạng thái mà bạn đang báo cáo. Nếu dự án của bạn đang gặp khó khăn, có thể bạn sẽ bị cám dỗ tỏ ra dũng cảm, hy vọng rằng mình sẽ giải quyết được mọi chuyện, và báo cáo rằng trạng thái là màu xanh (green). Tuy nhiên, khi làm vậy, bạn có nguy cơ gặp một bất ngờ khó chịu vào cuối dự án, khi bạn phải thừa nhận rằng nó không xanh và đã không xanh trong một thời gian. Bạn đã bao giờ nghe ai đó nói về một dự án "dưa hấu" (watermelon) chưa? Chúng xanh hết ở bên ngoài, nhưng bên trong thì đỏ. Nếu dự án của bạn đang bế tắc, đừng giấu nó: hãy nhờ giúp đỡ.

> _**Giải thích:** Dự án "dưa hấu" là một thuật ngữ quản lý quen thuộc: trên dashboard, trạng thái hiển thị màu xanh (ổn), nhưng thực chất bên trong đã đỏ (gặp rắc rối nghiêm trọng) — giống quả dưa hấu vỏ xanh ruột đỏ. Người báo cáo cố giữ vẻ "mọi thứ vẫn ổn" để né áp lực, nhưng sự thật bị che giấu đến phút chót._

## Điều Hướng (NAVIGATING)

Sẽ luôn có điều gì đó trục trặc. Có thể bạn nhận ra rằng một công nghệ vốn là cốt lõi trong các kế hoạch của bạn rốt cuộc lại không phù hợp: nó không mở rộng quy mô (scale) được, nó thiếu một tính năng cơ bản nào đó (table-stakes feature), hoặc nó có một điều khoản về giấy phép (licensing condition) mà đội pháp lý của bạn dứt khoát phủ quyết (veto). Có thể tổ chức của bạn công bố một sự thay đổi về định hướng kinh doanh và giờ đây cần bạn giải quyết một vấn đề khác. Có thể một người thiết yếu cho dự án nghỉ việc. Việc bạn sẽ gặp một số rào cản (roadblock) và phải đổi hướng là điều không thể tránh khỏi, và bạn sẽ có một quãng thời gian dễ chịu hơn nếu bước vào dự án với giả định rằng sẽ có điều gì đó trục trặc — chỉ là bạn chưa biết đó sẽ là điều gì mà thôi. Thái độ này có thể giúp bạn linh hoạt hơn, để bạn thấy thú vị một cách nào đó khi rào cản ập đến, thay vì bực bội vì nó. Hãy tái định khung (reframe) những đoạn chệch hướng này như một cơ hội để học hỏi và để có một trải nghiệm mà nếu không thì bạn đã chẳng có được.

> _**Giải thích:** "Table-stakes feature" là tính năng tối thiểu bắt buộc phải có để được coi là "đủ tư cách tham gia cuộc chơi" — ví von từ poker, "table stakes" là mức cược tối thiểu để được ngồi vào bàn. Một công nghệ thiếu tính năng table-stakes nghĩa là thiếu thứ căn bản đến mức không thể chấp nhận được._

Với tư cách là người đang cầm lái, bạn phải chịu trách nhiệm (accountable) về những gì xảy ra khi dự án của bạn gặp chướng ngại. Bạn không được phép nói "Ừ thì, dự án bị chặn nên chẳng có gì chúng ta làm được": bạn có trách nhiệm tìm đường đi vòng (rerouting), leo thang đến một người có thể giúp đỡ, hoặc, nếu thực sự bắt buộc, báo tin cho các stakeholder rằng mục tiêu giờ đây là không thể đạt tới. Hãy tránh những "dự án dưa hấu" đó: nếu trạng thái dự án là xanh ngoại trừ một vấn đề then chốt sắp tới đây sẽ không thể giải quyết được, thì trạng thái dự án thực ra không xanh đâu!

Bất kể sự gián đoạn là gì, hãy làm việc cùng đội của bạn để tìm ra cách bạn có thể điều hướng vòng qua nó. Sự thay đổi càng lớn, thì càng nhiều khả năng bạn sẽ cần quay lại phần đầu của chương này, đối phó với cảm giác choáng ngợp một lần nữa, xây dựng bối cảnh (context), và đối xử với dự án như thể nó đang khởi động lại. Bất kể chuyện gì xảy ra, hãy đảm bảo rằng bạn vẫn tiếp tục giao tiếp tốt về nó. Đừng tạo ra hoảng loạn hoặc để cho tin đồn nổi lên. Thay vào đó, hãy cung cấp cho mọi người các sự thật và nói rõ điều bạn muốn họ làm với thông tin đó.

Khi bạn đang gặp khó khăn, hãy nhớ rằng bạn không phải là người duy nhất muốn dự án của mình thành công.[^17] Công việc của manager của bạn là làm cho bạn thành công, và công việc của director (giám đốc) của bạn là làm cho tổ chức của bạn thành công. Nếu bạn không nói với họ rằng bạn cần giúp đỡ, thì sẽ khó hơn cho họ để làm công việc của mình. Một số người thực sự rất chống lại việc nhờ giúp đỡ. Có lẽ nó mang lại cảm giác giống như thất bại. Nhưng nếu bạn đang bế tắc và cần giúp đỡ, thì thất bại lớn nhất chính là không nhờ giúp đỡ. Đừng vật lộn một mình.

[^17]: Trừ khi bạn thực sự đang tiêu xài vốn xã hội (social capital) của mình vào một dự án đam mê mà chẳng ai khác quan tâm, như đã bàn trong Chương 4! Trong trường hợp đó thì, xin lỗi nhé, có lẽ bạn phải tự lo lấy thân. Nhưng tôi hy vọng bạn đã tích đủ thiện chí để các đồng nghiệp và manager của bạn vẫn còn phần nào hào hứng với nó thay cho bạn và sẵn lòng giúp bạn gỡ thế bí.

Tôi sẽ nói nhiều hơn nữa về việc điều hướng qua các chướng ngại trong chương tiếp theo, khi chúng ta xem xét một số lý do khiến các dự án có thể bị mắc kẹt và cách đưa chúng trở lại đúng quỹ đạo.

## Tóm Tắt Lại (To Recap)

- Các staff engineer có thể nhận lấy những vấn đề tưởng chừng nan giải (intractable) và biến chúng thành những vấn đề có thể giải quyết được (tractable).
- Cảm thấy choáng ngợp trước một dự án khổng lồ là điều bình thường. Dự án vốn khó. Đó chính là lý do nó cần một người như bạn tham gia.
- Hãy thiết lập các cấu trúc giúp giảm bớt sự mơ hồ (ambiguity) và làm cho việc chia sẻ bối cảnh trở nên dễ dàng.
- Hãy rõ ràng về việc thành công trên dự án sẽ trông như thế nào và bạn sẽ đo lường nó ra sao.
- Lãnh đạo một dự án nghĩa là chủ động lèo lái nó, chứ không phải chỉ để mặc cho mọi chuyện tự diễn ra.
- Hãy san phẳng con đường của bạn bằng cách xây dựng các mối quan hệ và chủ động đặt mục tiêu xây dựng lòng tin (trust).
- Hãy viết mọi thứ ra. Hãy rõ ràng và có chính kiến (opinionated). Cái sai sẽ được sửa, còn cái mơ hồ thì cứ tồn tại dai dẳng.
- Sẽ luôn có những sự đánh đổi (trade-off). Hãy rõ ràng về việc bạn đang tối ưu cho điều gì khi đưa ra các quyết định.
- Hãy giao tiếp thường xuyên với khán giả của bạn trong tâm trí.
- Hãy lường trước rằng vấn đề sẽ nảy sinh. Hãy lập những kế hoạch giả định rằng sẽ có những thay đổi về định hướng, có người nghỉ việc, và có những phụ thuộc (dependency) không khả dụng.


