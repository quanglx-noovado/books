# Lời giới thiệu (Introduction)

> Bản dịch tiếng Việt sách **"The Staff Engineer's Path"** (Tanya Reilly, O'Reilly 2022). Dịch **đầy đủ, không lược bỏ** (đã qua bước verify đối chiếu); giữ nguyên thuật ngữ ngành/chức danh tiếng Anh (staff engineer, IC, tech lead, manager…), kèm giải thích _in nghiêng_ ở chỗ cần ngữ cảnh. Dùng cho mục đích học cá nhân.
>
> _(Phần boilerplate của O'Reilly — Conventions, Using Code Examples, O'Reilly Online Learning, How to Contact Us — và mục Acknowledgments được lược bỏ vì không phải nội dung học.)_



Năm năm tới bạn thấy mình ở đâu? Câu hỏi phỏng vấn kinh điển này chính là phiên bản người lớn của câu "Lớn lên con muốn làm gì?": nó có một vài câu trả lời được xã hội chấp nhận, và một khung thời gian đủ dài để bạn không cần phải cam kết điều gì.[^1] Nhưng nếu bạn là một senior software engineer (kỹ sư phần mềm cấp cao) đang muốn tiếp tục phát triển trong sự nghiệp, câu hỏi ấy trở nên rất thực tế.[^2] Bạn thấy mình sẽ đi về đâu?

## Hai Con Đường (Two Paths)

Bạn có thể thấy mình đang đứng ở một ngã rẽ (Hình P-1), với hai con đường khác biệt trải dài phía trước. Trên một con đường, bạn nhận direct report (nhân viên báo cáo trực tiếp cho bạn) và trở thành manager (quản lý). Trên con đường còn lại, bạn trở thành một technical leader (người dẫn dắt về mặt kỹ thuật) không có report (nhân viên cấp dưới), một vai trò thường được gọi là staff engineer. Nếu bạn thực sự có thể nhìn trước năm năm trên cả hai con đường này, bạn sẽ thấy chúng có rất nhiều điểm chung: chúng dẫn tới nhiều đích đến giống nhau, và càng đi xa, bạn sẽ càng cần đến nhiều kỹ năng giống nhau. Nhưng ở điểm khởi đầu, chúng trông khá khác biệt.

_(Hình P-1: Một ngã rẽ trên đường.)_

Con đường của manager thì rõ ràng và đã có nhiều người đi qua. Trở thành manager là một bước sự nghiệp phổ biến, và có lẽ là mặc định, đối với bất kỳ ai có thể giao tiếp rõ ràng, giữ được bình tĩnh trong khủng hoảng, và giúp đồng nghiệp làm việc tốt hơn. Nhiều khả năng, bạn biết những người đã chọn con đường này. Bạn cũng có lẽ đã từng có manager trước đây, và có thể bạn đã có quan điểm về những gì họ làm đúng hay làm sai. Quản lý cũng là một ngành đã được nghiên cứu kỹ lưỡng. Hai từ promotion (thăng chức) và leadership (khả năng lãnh đạo/dẫn dắt) thường được mặc định hiểu là "trở thành sếp của ai đó", và các nhà sách ở sân bay thì đầy ắp lời khuyên về cách làm tốt công việc này. Vậy nên, nếu bạn dấn bước trên con đường management, đó sẽ không phải là một con đường dễ dàng, nhưng ít nhất bạn cũng có chút khái niệm về hành trình của mình sẽ ra sao.

> _**Giải thích:** Các nhà sách ở sân bay (airport bookshops) tại Mỹ thường bày bán rất nhiều sách self-help và sách kinh doanh cho doanh nhân đi công tác đọc trên máy bay. Ý tác giả là: tài liệu hướng dẫn làm manager nhiều đến mức ở đâu cũng thấy, còn hướng dẫn cho staff engineer thì gần như không có._

Con đường của staff engineer thì kém rõ ràng hơn một chút. Mặc dù hiện nay nhiều công ty đã cho phép kỹ sư tiếp tục thăng tiến về seniority (thâm niên/cấp bậc) mà không cần nhận report, "technical track" (lộ trình kỹ thuật) này vẫn còn mù mờ và thiếu biển chỉ đường. Những kỹ sư đang cân nhắc con đường này có thể chưa từng làm việc với một staff engineer nào trước đây, hoặc có thể chỉ thấy một nhóm tính cách rất hạn hẹp trong vai trò đó, đến mức nó giống như một thứ phép thuật bất khả đạt được. (Không phải vậy đâu. Tất cả đều có thể học được.) Kỳ vọng dành cho công việc này khác nhau giữa các công ty, và ngay cả trong cùng một công ty, các tiêu chí để tuyển dụng hay promote (thăng chức cho) staff engineer cũng có thể mơ hồ và không phải lúc nào cũng cụ thể để hành động theo.

Thường thì công việc cũng chẳng trở nên rõ ràng hơn một khi bạn đã ở trong đó. Trong vài năm qua, tôi đã trò chuyện với các staff engineer ở nhiều công ty mà bản thân họ cũng không chắc chắn người ta kỳ vọng gì ở mình, cũng như với các engineering manager (quản lý kỹ thuật) không biết cách làm việc với những staff engineer là report và là đồng nghiệp ngang hàng của họ.[^3] Tất cả sự mơ hồ này có thể là một nguồn gây căng thẳng. Nếu công việc của bạn không được định nghĩa rõ ràng, làm sao bạn biết được mình có đang làm tốt nó hay không? Hay thậm chí là có đang làm nó hay không?

Ngay cả khi kỳ vọng đã rõ ràng, con đường để đạt được chúng có thể vẫn không rõ. Là một staff engineer mới, bạn có thể đã nghe rằng người ta kỳ vọng bạn phải là một technical leader, đưa ra những quyết định kinh doanh tốt, và influence without authority (tạo ảnh hưởng mà không cần quyền lực chính thức) — nhưng bằng cách nào? Bạn bắt đầu từ đâu?

> _**Giải thích:** "Influence without authority" là một khái niệm cốt lõi của staff engineer: bạn cần khiến người khác làm theo định hướng của mình không phải vì bạn là sếp họ (bạn không phải), mà nhờ uy tín kỹ thuật, lập luận thuyết phục và mối quan hệ. Giống như một kiến trúc sư trưởng được cả công trường nghe theo dù không trực tiếp trả lương cho ai._

## Những Trụ Cột Của Vai Trò Staff Engineer (The Pillars of Staff Engineering)

Tôi hiểu cảm giác đó. Qua 20 năm trong ngành, tôi đã đi theo con đường của staff engineer, và giờ đây tôi là một senior principal engineer, tương đương với một senior director trên career ladder (thang sự nghiệp/lộ trình thăng tiến) của công ty tôi. Dù đã nhiều lần cân nhắc con đường của manager, tôi luôn đi đến kết luận rằng công việc thuộc "technical track" mới là thứ tiếp cho tôi năng lượng và khiến tôi muốn đến chỗ làm vào mỗi buổi sáng. Tôi muốn có thời gian để đào sâu vào các công nghệ mới, hiểu thật thấu đáo các kiến trúc (architecture), và học những technical domain (lĩnh vực kỹ thuật) mới. Bạn sẽ giỏi hơn ở bất cứ thứ gì bạn dành thời gian cho nó, và tôi thì luôn nhất quán muốn tiếp tục giỏi hơn về những điều thuộc kỹ thuật.[^4]

Tuy nhiên, vào giai đoạn đầu sự nghiệp, tôi đã chật vật để hiểu được con đường này. Là một kỹ sư midlevel (cấp trung), tôi không hiểu tại sao chúng tôi lại có những cấp bậc cao hơn "senior" — suốt ngày những người đó làm gì vậy? Tôi chắc chắn là không thể thấy được một con đường nào dẫn tới những vai trò đó từ vị trí của mình lúc bấy giờ. Sau này, khi đã là một staff engineer mới, tôi phát hiện ra những kỳ vọng ngầm và những kỹ năng còn thiếu mà bản thân tôi còn không biết phải mô tả chúng thế nào, nói gì đến việc hành động dựa trên chúng. Qua nhiều năm, tôi đã học được từ rất nhiều dự án và trải nghiệm — cả thành công lẫn thất bại — cũng như từ những đồng nghiệp phi thường và những người ngang hàng (peer) ở các công ty khác. Giờ đây công việc đã trở nên dễ hiểu, nhưng tôi ước gì hồi đó mình đã biết những điều mà bây giờ mình biết.

Nếu bạn đã chọn con đường staff engineer, hoặc đang cân nhắc nó, thì xin chào mừng! Cuốn sách này dành cho bạn. Nếu bạn làm việc cùng một staff engineer, hoặc quản lý một staff engineer, và muốn hiểu thêm về vai trò mới nổi này, thì ở đây cũng sẽ có rất nhiều điều dành cho bạn. Trong chín chương tiếp theo, tôi sẽ chia sẻ những gì tôi đã học được về cách trở thành một staff engineer xuất sắc. Tôi xin cảnh báo ngay từ bây giờ rằng tôi sẽ không đưa ra chỉ dẫn cứng nhắc cho mọi chủ đề hay trả lời mọi câu hỏi: phần lớn sự mơ hồ là thuộc về bản chất của vai trò này, và câu trả lời thường rất hay là "còn tùy vào ngữ cảnh." Nhưng tôi sẽ chỉ cho bạn cách xoay xở giữa sự mơ hồ đó, hiểu được điều gì là quan trọng, và giữ được sự đồng bộ (aligned) với những người leader khác mà bạn làm việc cùng.

Tôi sẽ phân tích vai trò staff engineer bằng cách nhìn vào thứ mà tôi xem là ba trụ cột của nó: big-picture thinking (tư duy bức tranh toàn cảnh), execution of projects (việc triển khai/thực thi các dự án), và leveling up (nâng cao trình độ) cho các kỹ sư mà bạn làm việc cùng.

### Tư Duy Bức Tranh Toàn Cảnh (Big-picture thinking)

Big-picture thinking nghĩa là có khả năng lùi lại một bước và nhìn nhận theo một góc độ rộng hơn. Nó nghĩa là nhìn vượt qua những chi tiết trước mắt và hiểu được bối cảnh mà bạn đang làm việc trong đó. Nó cũng nghĩa là tư duy vượt ra khỏi thời điểm hiện tại, dù điều đó có nghĩa là khởi xướng những dự án kéo dài cả năm, xây dựng phần mềm sao cho sau này dễ dàng ngừng vận hành (decommission), hay dự đoán những gì công ty bạn sẽ cần trong ba năm tới.[^5]

### Thực Thi (Execution)

Ở cấp staff, những dự án bạn nhận sẽ trở nên rối rắm hơn và mơ hồ hơn. Chúng sẽ liên quan đến nhiều người hơn và cần nhiều political capital (vốn liếng chính trị/uy tín trong tổ chức), ảnh hưởng, hoặc thay đổi văn hóa hơn để thành công.

### Nâng Cao Trình Độ (Leveling up)

Mỗi lần tăng về seniority đều đi kèm với nhiều trách nhiệm hơn trong việc nâng cao các tiêu chuẩn và kỹ năng của những kỹ sư trong tầm ảnh hưởng của bạn, dù đó là team ngay cạnh bạn, các đồng nghiệp trong tổ chức của bạn, hay các kỹ sư trên khắp công ty hoặc cả ngành. Trách nhiệm này sẽ bao gồm việc tạo ảnh hưởng một cách có chủ đích thông qua dạy dỗ (teaching) và mentoring (cố vấn, dìu dắt), cũng như ảnh hưởng tình cờ đến từ việc bản thân bạn là một role model (hình mẫu để noi theo).

Ta có thể hình dung ba trụ cột này đang nâng đỡ cho impact (tầm ảnh hưởng/giá trị tác động) của bạn như trong Hình P-2.

_(Hình P-2: Ba trụ cột của các vai trò staff engineer.)_

Bạn sẽ để ý thấy rằng những trụ cột này đứng trên một nền móng vững chắc gồm kiến thức và kinh nghiệm kỹ thuật. Nền móng này là tối quan trọng. Góc nhìn bức tranh toàn cảnh của bạn bao gồm việc hiểu được điều gì là khả thi và có được sự phán đoán (judgment) tốt. Khi thực thi các dự án, các giải pháp của bạn sẽ phải thực sự giải quyết được những vấn đề mà chúng đặt ra để giải quyết. Khi đóng vai trò một role model, những nhận xét review của bạn phải làm cho code và thiết kế tốt hơn, và những quan điểm của bạn cần được suy nghĩ thấu đáo — bạn cần phải đúng! Kỹ năng kỹ thuật là nền móng của mọi vai trò staff engineer, và bạn sẽ phải liên tục rèn giũa chúng.

Nhưng chỉ kiến thức kỹ thuật thôi thì chưa đủ. Thành công và phát triển ở cấp độ này nghĩa là làm được nhiều hơn những gì bạn có thể làm chỉ với kỹ năng kỹ thuật đơn thuần. Để trở nên thành thạo trong tư duy bức tranh toàn cảnh, thực thi những dự án lớn hơn, và nâng cao trình độ cho tất cả mọi người xung quanh, bạn sẽ cần đến những kỹ năng "humaning" (kỹ năng làm người, tức kỹ năng tương tác con người), chẳng hạn như:

- Giao tiếp và lãnh đạo (Communication and leadership)
- Điều hướng giữa sự phức tạp (Navigating complexity)
- Đặt công việc của bạn vào đúng bối cảnh, đúng tầm nhìn (Putting your work in perspective)
- Mentorship (cố vấn), sponsorship (đỡ đầu, tiến cử), và delegation (ủy thác/giao việc)
- Đóng khung một vấn đề (framing a problem) sao cho những người khác cũng phải quan tâm đến nó
- Hành xử như một leader dù bạn có cảm thấy mình là leader hay không[^6]

> _**Giải thích:** "humaning" là một từ tác giả tự chế (động từ hóa từ "human") để gọi nửa đùa nửa thật các kỹ năng mềm liên quan đến con người — giao tiếp, gây ảnh hưởng, dẫn dắt — đối lập với kỹ năng thuần kỹ thuật. "Sponsorship" (đỡ đầu) là việc dùng uy tín của mình để chủ động đẩy người khác vào những cơ hội tốt (giao việc khó, đề cử thăng chức), khác với "mentorship" thiên về khuyên bảo, chỉ dạy._

Hãy hình dung những kỹ năng này giống như các trụ chống bay (flying buttress) mà bạn thấy trên các nhà thờ lớn theo phong cách gothic (như trong Hình P-3): chúng không thay thế cho các bức tường — hay cho sự phán đoán kỹ thuật của bạn — nhưng chúng cho phép người kiến trúc sư xây nên những công trình cao hơn, nguy nga hơn, và đáng kinh ngạc hơn.

> _**Giải thích:** "Flying buttress" (trụ chống bay) là những thanh đỡ vòm bằng đá nằm bên ngoài các nhà thờ gothic (như Nhà thờ Đức Bà Paris), chống đỡ và truyền lực từ những bức tường rất cao xuống đất. Nhờ chúng mà thợ xây thời trung cổ mới dựng được những bức tường cao vút với cửa kính lớn mà không bị sụp. Ẩn dụ ở đây: kỹ năng con người không thay thế kỹ năng kỹ thuật, nhưng giúp bạn "xây" được sự nghiệp và tầm ảnh hưởng đồ sộ hơn nhiều._

_(Hình P-3: Kỹ năng lãnh đạo giống như những trụ chống bay giúp ta giữ vững các công trình đồ sộ.)_

Mỗi trụ cột trong ba trụ cột đều có một bộ kỹ năng cần thiết, và năng khiếu của bạn đối với mỗi trụ cột sẽ khác nhau. Một số người trong chúng ta có thể cảm thấy như cá gặp nước khi dẫn dắt và hoàn thành những dự án lớn, nhưng lại thấy ngại ngùng khi phải lựa chọn giữa hai định hướng chiến lược. Một số khác có thể có bản năng nhạy bén trong việc nắm bắt công ty và ngành đang đi về đâu, nhưng lại nhanh chóng mất kiểm soát cả căn phòng khi quản lý một incident (sự cố). Lại có những người khác nữa có thể nâng cao kỹ năng cho tất cả những ai họ làm việc cùng, nhưng lại chật vật trong việc xây dựng sự đồng thuận (consensus) quanh một quyết định kỹ thuật. Tin tốt là tất cả những kỹ năng này đều có thể học được, và bạn hoàn toàn có thể trở nên thành thạo ở cả ba trụ cột.

Cuốn sách này được chia thành ba phần.

[^1]: Mặc dù bạn không nên trả lời câu hỏi phỏng vấn rằng "một người trông coi sở thú mà đồng thời cũng là một phi hành gia." Đời sống của người lớn rất gò bó, hạn chế.

[^2]: Để cho ngắn gọn, xuyên suốt cuốn sách này tôi sẽ nói "software engineer"; tuy nhiên, nếu bạn là một systems engineer, data scientist, hay bất kỳ người hành nghề nào khác trong lĩnh vực công nghệ, tôi nghĩ bạn cũng sẽ thấy nó phù hợp với mình. Tất cả đều được chào đón ở đây!

[^3]: Điều này đang thay đổi. Will Larson, LeadDev, và những người khác đã và đang làm những công việc phi thường trong việc dọn đường, lát đường cho con đường này. Tôi sẽ dẫn link tới các tài nguyên xuyên suốt cuốn sách.

[^4]: Tôi bảo lưu quyền được thay đổi ý định sau này.

[^5]: Xuyên suốt cuốn sách này tôi sẽ dùng từ "company" (công ty) khi nói về nơi làm việc, nhưng tất nhiên bạn có thể đang ở một tổ chức phi lợi nhuận, một cơ quan chính phủ, một cơ sở học thuật, hay một loại hình tổ chức nào khác. Hãy thay vào đó bằng từ nào phù hợp với bạn.

[^6]: Và còn nhiều hơn nữa. Hãy đọc bài viết "An Incomplete List of Skills Senior Engineers Need, Beyond Coding" (Một danh sách chưa đầy đủ về những kỹ năng mà kỹ sư cấp cao cần, ngoài việc viết code) của Camille Fournier.



### Phần I: Bức Tranh Toàn Cảnh (Part I: The Big Picture)

Trong Phần I, chúng ta sẽ xem xét cách áp dụng một góc nhìn rộng, mang tính chiến lược khi suy nghĩ về công việc của bạn. Chương 1 sẽ mở đầu bằng việc đặt ra những câu hỏi lớn về vai trò của bạn. Người ta kỳ vọng gì ở bạn? Staff engineer tồn tại để làm gì? Trong Chương 2, chúng ta sẽ phóng tầm nhìn ra xa hơn và có được một số góc nhìn bao quát. Chúng ta sẽ nhìn nhận công việc của bạn trong bối cảnh (context) của nó, định hướng cách di chuyển trong tổ chức của bạn, và làm rõ mục tiêu của bạn là gì. Cuối cùng, trong Chương 3, chúng ta sẽ xem xét việc đóng góp vào bức tranh toàn cảnh bằng cách tạo ra một tầm nhìn (technical vision) hoặc chiến lược (strategy) về mặt kỹ thuật.

### Phần II: Thực Thi (Part II: Execution)

Phần II mang tính chiến thuật và chuyển sang những vấn đề thực tế của việc dẫn dắt các dự án và giải quyết các bài toán. Trong Chương 4, chúng ta sẽ xem xét việc lựa chọn nên làm gì: tôi sẽ chia sẻ các kỹ thuật về cách quyết định nên dành thời gian vào việc gì, cách quản lý năng lượng của bạn, và cách "tiêu" uy tín (credibility) cùng vốn xã hội (social capital — sự tín nhiệm và các mối quan hệ bạn tích lũy được) của mình theo cách không làm hao mòn chúng. Trong Chương 5, tôi sẽ bàn về cách dẫn dắt những dự án trải dài qua nhiều team và tổ chức: thiết lập chúng để hướng tới thành công, đưa ra những quyết định đúng đắn, và giữ cho luồng thông tin luôn được thông suốt. Chương 6 sẽ xem xét cách vượt qua những trở ngại bạn sẽ gặp phải trên đường đi, ăn mừng một dự án kết thúc thành công, và rút kinh nghiệm (retrospecting — nhìn lại để học hỏi) (nhưng vẫn cứ ăn mừng!) nếu nó bị hủy bỏ và được đóng lại một cách gọn gàng.

### Phần III: Nâng Tầm (Part III: Leveling Up)

Phần III nói về việc nâng tầm tổ chức của bạn. Chương 7 sẽ xem xét cách nâng cao trình độ của tất cả mọi người bằng việc làm gương cho cách hành xử của một kỹ sư giỏi, cách học một cách công khai (learn out loud — chia sẻ quá trình học của mình ra ngoài), và cách xây dựng một văn hóa an toàn về mặt tâm lý (psychologically safe culture). Chúng ta sẽ xem xét cách trở thành "người lớn trong phòng" (adult in the room) trong một sự cố (incident) hoặc một bất đồng về mặt kỹ thuật.

> _**Giải thích:** "Adult in the room" là thành ngữ chỉ người giữ được sự bình tĩnh, chín chắn và lý trí khi những người xung quanh đang hoảng loạn hoặc tranh cãi gay gắt — giống như người lớn duy nhất giữ được cái đầu lạnh trong một căn phòng đầy trẻ con đang la hét._

Chương 8 nói về những hình thức chủ đích hơn để nâng cao kỹ năng cho đồng nghiệp của bạn, như dạy học (teaching) và huấn luyện (coaching), review thiết kế (design review), review code (code review), và tạo ra thay đổi về mặt văn hóa. Cuối cùng, Chương 9 sẽ khám phá cách nâng tầm chính bản thân bạn: cách tiếp tục phát triển và cách suy nghĩ về sự nghiệp của mình. Bạn sẽ đi đâu sau vai trò hiện tại? Tôi sẽ bàn về một vài lựa chọn.

Một lời cảnh báo trước khi chúng ta đi xa hơn: đây là một cuốn sách về việc trụ lại trên hướng đi kỹ thuật (technical track). Nó không phải là một cuốn sách kỹ thuật. Như tôi đã nói, bạn cần một nền tảng kỹ thuật vững chắc để trở thành một staff engineer. Cuốn sách này sẽ không giúp bạn có được điều đó. Kỹ năng kỹ thuật mang tính đặc thù theo từng lĩnh vực (domain-specific), và nếu bạn đang ở đây, tôi giả định rằng bạn đã có sẵn — hoặc đang bắt đầu học — bất kỳ kỹ năng chuyên môn nào bạn cần để trở thành một trong những kỹ sư kỳ cựu nhất trong lĩnh vực của mình. Cho dù "kỹ thuật" đối với bạn có nghĩa là viết code, kiến trúc (architecture), thiết kế UX, mô hình hóa dữ liệu (data modeling), vận hành môi trường production (production operations), phân tích lỗ hổng bảo mật (vulnerability analysis), hay bất cứ điều gì khác, thì hầu như mọi lĩnh vực đều có vô số sách, trang web, và khóa học sẽ hỗ trợ bạn.

Nếu bạn là kiểu người nghĩ rằng kỹ năng kỹ thuật là thứ duy nhất quan trọng, thì bạn khó lòng tìm thấy điều mình đang tìm kiếm ở đây. Nhưng, một cách trớ trêu, bạn cũng có thể chính là người sẽ thu được nhiều nhất từ cuốn sách này. Cho dù kiến thức kỹ thuật của bạn có sâu sắc hay uyên thâm đến đâu, bạn sẽ nhận ra rằng công việc trở nên bớt khó chịu hơn khi bạn có thể thuyết phục người khác chấp nhận các ý tưởng của mình, nâng tầm những kỹ sư xung quanh bạn, và lướt qua một cách nhẹ nhàng những mớ bòng bong, bế tắc trong tổ chức (organizational gridlock) vốn làm chậm bước tiến của tất cả mọi người. Những kỹ năng đó không dễ học, nhưng tôi cam đoan rằng chúng đều có thể học được, và tôi sẽ cố gắng hết sức trong cuốn sách này để chỉ cho bạn con đường.

Bạn có muốn trở thành một staff engineer không? Việc không khao khát những vai trò kỹ sư kỳ cựu hơn cũng chẳng sao cả. Việc chuyển sang hướng quản lý (manager track) (hoặc đi đi lại lại giữa hai hướng!), hay ở lại cấp độ senior để làm công việc mà bạn yêu thích, cũng đều ổn cả. Nhưng nếu bạn thích ý tưởng giúp đạt được các mục tiêu của tổ chức và tiếp tục rèn luyện "cơ bắp" kỹ thuật của mình trong khi làm cho những kỹ sư xung quanh bạn giỏi hơn trong nghề của họ, thì hãy đọc tiếp.


