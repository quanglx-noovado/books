# Chương 6 · Why Have We Stopped? (Vì sao chúng ta khựng lại?)

> Bản dịch tiếng Việt sách **"The Staff Engineer's Path"** (Tanya Reilly, O'Reilly 2022). Dịch **đầy đủ, không lược bỏ** (đã qua bước verify đối chiếu); giữ nguyên thuật ngữ ngành/chức danh tiếng Anh (staff engineer, project, dependency, migration, stakeholder…), kèm giải thích _in nghiêng_ ở chỗ cần ngữ cảnh. Dùng cho mục đích học cá nhân.



Với tư cách là người cầm lái (driver) của dự án, bạn chịu trách nhiệm đưa mọi người đến đích một cách an toàn. Nhưng có rất nhiều lý do khiến hành trình của bạn có thể dừng lại sớm. Bạn có thể gặp phải các chướng ngại vật (roadblock): tai nạn, trạm thu phí, hay một con đường quê đầy cừu. Bạn có thể phát hiện ra mình đã làm mất bản đồ, hoặc những người ngồi trong xe bất đồng với nhau về việc mình đang đi đâu. Hoặc bạn có thể chợt nhận ra rằng lẽ ra mình nên đi đến một nơi khác.

## Dự Án Không Nhúc Nhích—Liệu Nó Có Nên Tiến Lên Không? (The Project Isn't Moving—Should It Be?)

Ở Chương 5, chúng ta đã nói về việc khởi động dự án. Bây giờ là lúc nhìn vào những cách mà chúng có thể bị đình lại. Chúng ta sẽ bắt đầu với hai loại điểm dừng tạm thời mà bạn có thể gặp khi có gì đó đang trục trặc: bị chặn (blocked) bởi một thứ gì đó, và bị lạc đường. Sau đó, chúng ta sẽ xem xét những cách mà bạn có thể chủ đích dừng hành trình lại. Đôi khi điều này có nghĩa là tuyên bố chiến thắng quá sớm, nhưng đôi khi cũng chỉ đơn giản là đã đến lúc hành trình kết thúc, dù nó đã đến đích hay chưa.

Đây là một cơ hội tốt để lưu ý rằng, với tư cách là một leader (người dẫn dắt) trong tổ chức, bạn cũng có thể giúp đỡ những dự án mà bạn không trực tiếp dẫn dắt. Đôi khi cách dùng thời gian hiệu quả nhất của bạn lại là gác lại việc đang làm và dùng những cú đẩy, những lời thúc nhẹ, và những bước nhỏ (và, được rồi, đôi khi là cả những đợt escalate (đẩy vấn đề lên cấp cao hơn) lớn) để giúp một dự án đang giậm chân tại chỗ chuyển động trở lại. Như Will Larson nói, khoản đầu tư thời gian nhỏ bé này có thể tạo ra tác động khổng lồ:

> Một số lượng dự án nhiều đến mức đáng ngạc nhiên chỉ cách thành công đúng một thay đổi nhỏ, chỉ cách việc mở khóa một cơ hội mới đúng một chỉnh sửa nhanh, hoặc chỉ cách sự đồng thuận đúng một cuộc trò chuyện. Với đặc quyền tổ chức (organizational privilege) của mình, những mối quan hệ bạn đã xây dựng khắp công ty, và khả năng nhìn thấy trước những góc khuất nhờ kinh nghiệm của mình, bạn thường có thể thay đổi kết cục của một dự án bằng cách bỏ ra một chút công sức nhỏ nhặt nhất, và đây là một trong những công việc giá trị nhất mà bạn có thể làm.

Để cho nhất quán, phần còn lại của chương này sẽ giả định rằng chính bạn là người đang dẫn dắt cái dự án đã bị dừng lại. Tuy nhiên, rất nhiều kỹ thuật trong số này cũng sẽ hiệu quả không kém nếu bạn chỉ đang nhảy vào để giúp một tay.

Tuy nhiên, đừng quên: nhìn thấy một vấn đề không nhất thiết có nghĩa là bạn phải lao vào nó. Như tôi đã nói ở Chương 4, bạn cần phải bảo vệ thời gian của mình. Đừng để rơi vào tình huống được mô tả trong biểu đồ thời gian ở Hình 6-1, nơi bạn bị cuốn vào quá nhiều nhiệm vụ phụ (side quest) và những lần trợ giúp đến mức không còn thời gian cho công việc mà bạn phải chịu trách nhiệm (accountable). Hãy biết phân định! Hãy chọn những cơ hội mà sự giúp đỡ của bạn có giá trị nhất, rồi hành động một cách có chủ đích, kèm theo một kế hoạch để rút lui ra sau đó.

> _**Giải thích:** "Side quest" là thuật ngữ trong game nhập vai (RPG): bên cạnh nhiệm vụ chính (main quest), người chơi có thể nhận thêm các nhiệm vụ phụ. Chúng vui và có thưởng, nhưng nếu mải làm hết nhiệm vụ phụ này đến nhiệm vụ phụ khác thì bạn chẳng bao giờ phá đảo được cốt truyện chính. Ở đây ý là: giúp người khác (side quest) thì tốt, nhưng đừng để nó nuốt hết thời gian dành cho dự án chính bạn đã cam kết._

_(Hình 6-1: Bạn hoàn toàn có thể lấp đầy thời gian của mình bằng việc giúp đỡ và thúc đẩy các dự án khác, để rồi chẳng còn chỗ trống nào cho dự án chính mà bạn đã hứa sẽ làm.)_

Hãy bắt đầu với nhóm lý do đầu tiên khiến các dự án bị đình trệ: chúng bị chặn lại.

### Bạn Đang Kẹt Xe (You're Stuck in Traffic)

Trong một thế giới hoàn hảo, các team (đội/nhóm) sẽ tự chủ (autonomous) và chẳng bao giờ phải bận tâm đến công việc của nhau. Nhưng trên thực tế, bất kỳ dự án lớn nào cũng sẽ trải dài qua nhiều team, nhiều phòng ban, và nhiều chức năng công việc khác nhau. Đôi khi chỉ riêng việc một người trì hoãn thôi cũng đủ để làm trễ một deadline (hạn chót) quan trọng. Và khi dự án là một cuộc migration (di trú/chuyển đổi hệ thống) hoặc một cuộc deprecation (khai tử/loại bỏ một thứ cũ), thành công có thể phụ thuộc vào công việc của mọi engineering team khác, với vô số cơ hội để bị chặn lại dọc đường đi.

Dù bạn đang phải đối mặt với kiểu tắc nghẽn nào, bạn cũng sẽ dùng một số kỹ thuật giống nhau:

#### Hiểu và giải thích (Understand and explain)

Bạn sẽ debug (gỡ rối, truy tìm nguyên nhân) xem chuyện gì đang diễn ra và hiểu rõ chỗ tắc nghẽn. Sau đó bạn sẽ đảm bảo rằng mọi người khác cũng có cùng một cách hiểu về những gì đang xảy ra.

#### Làm cho công việc dễ hơn (Make the work easier)

Bạn sẽ tìm cách lách qua các chỗ tắc nghẽn bằng cách không cần đến quá nhiều thứ từ những người mà bạn đang chờ đợi.

#### Tranh thủ sự hậu thuẫn của tổ chức (Get organizational support)

Sẽ dễ dàng hơn để công việc được ưu tiên khi bạn có thể chứng minh rằng đó là một mục tiêu của tổ chức (organizational objective). Bạn sẽ chứng minh giá trị của công việc để có thể giành được sự hậu thuẫn đó. Và đôi khi bạn sẽ phải escalate để được trợ giúp vượt qua một chỗ tắc nghẽn.

#### Lập kế hoạch thay thế (Make alternative plans)

Đôi khi chỗ tắc nghẽn đó sẽ chẳng chịu biến mất, và bạn sẽ phải dùng những giải pháp sáng tạo để thành công. Hoặc bạn sẽ phải chấp nhận rằng dự án đơn giản là không thể diễn ra theo hình hài hiện tại của nó.

Hãy cùng xem cách dùng những kỹ thuật này khi bạn bị chặn theo nhiều cách khác nhau: chờ đợi một team khác, chờ một quyết định, chờ một sự phê duyệt, chờ một cá nhân duy nhất, chờ một dự án chưa được giao cho ai, hoặc chờ tất cả các team có liên quan trong một cuộc migration.

### Bị Chặn Bởi Một Team Khác (Blocked by Another Team)

Chúng ta sẽ bắt đầu với một bài toán dependency (phụ thuộc) kinh điển: dự án của bạn đang đi đúng tiến độ nhưng bạn cần một phần việc từ một team khác, mà việc đó lại không xảy ra. Nếu bạn may mắn, một leader của team đó sẽ chủ động nói thẳng cho bạn biết chuyện gì đang diễn ra và khi nào họ sẽ sẵn sàng bắt tay vào việc. Nếu bạn kém may mắn hơn, cái team đó đã ngừng trả lời email của bạn và bạn phải tự chắp nối các mảnh thông tin để đoán xem chuyện gì đang xảy ra. Chờ đợi họ thật là bực bội. Họ có đầy đủ thông tin như bạn, và họ biết là có một ngày ra mắt (launch date) cơ mà! Sao họ chẳng thèm quan tâm vậy? Hãy đi tìm hiểu cho ra lẽ.

#### Chuyện gì đang xảy ra? (What's going on?)

Nếu một team mà bạn phụ thuộc vào không giao được thứ bạn cần, thì gần như chắc chắn là có một lý do rất chính đáng. Ba lý do có khả năng cao là: hiểu lầm (misunderstanding), trục trặc bất ngờ (misadventure), hoặc lệch ưu tiên (misaligned priorities).

> _**Giải thích:** Trong nguyên bản tiếng Anh, tác giả chơi chữ bằng ba từ cùng bắt đầu bằng tiền tố "mis-" (mang nghĩa "sai/lệch"): misunderstandings, misadventure, misalignment. Tiếng Việt không giữ được sự đối xứng âm này, nên ở đây chỉ cần hiểu chúng là ba nhóm nguyên nhân: hiểu sai, gặp sự cố ngoài ý muốn, và ưu tiên không khớp nhau._

#### Hiểu lầm (Misunderstandings)

Ngay cả trong các tổ chức có những kênh giao tiếp rõ ràng, thông tin vẫn có thể bị thất lạc. Một team cho rằng việc một thứ gì đó cần phải xong trước một ngày cụ thể là điều quá hiển nhiên. Team kia thì lại chẳng hề biết là có deadline, hoặc đã hiểu theo một cách khác về những gì họ được yêu cầu làm.

#### Trục trặc bất ngờ (Misadventure)

Cuộc đời mà, chuyện gì cũng có thể xảy ra. Ai đó nghỉ việc, hoặc bị ốm, hoặc phải xin nghỉ phép đột xuất. Cái team mà bạn phụ thuộc vào đang thiếu người, đang quá tải, hoặc đang bị chính các dependency phía hạ nguồn (downstream) của họ chặn lại. Có thể họ không tài nào kịp deadline được, dù nó có quan trọng đến đâu đi nữa.

#### Lệch ưu tiên (Misalignment)

Cũng có thể cái team đó có tốc độ làm việc (velocity) đáng nể—chỉ là không phải trên dự án của bạn mà thôi. Ngay cả khi bạn đang làm một thứ sống còn, team kia có thể đang có một ưu tiên thậm chí còn cao hơn. Hãy nhìn vào Hình 6-2. Dự án C là ưu tiên cao nhất của Team 2, và họ tập trung vào nó hơn bất kỳ công việc nào khác mà họ phải làm. Nhưng nó lại chỉ là ưu tiên cao thứ ba của Team 1 mà thôi! Họ sẽ làm nó nếu còn dư thời gian.

_(Hình 6-2: Các team có ưu tiên lệch nhau. Nếu mỗi team đều làm dự án quan trọng nhất của mình, thì nhiều khả năng Team 2 sẽ phải ngồi chờ Team 1.)_

#### Điều hướng qua dependency (Navigating the dependency)

Dưới đây là bốn kỹ thuật đó được áp dụng vào thực tế:

**Hiểu và giải thích (Understand and explain)** Hãy bắt đầu bằng việc hiểu xem tại sao team kia lại không nhúc nhích. Có phải họ không hiểu thứ cần làm là gì? Có thứ gì đang cản đường họ không? Hiểu nghĩa là phải nói chuyện với nhau. Nếu nhắn tin trực tiếp (DM) hay email không ăn thua, hãy chuyển sang một cuộc trò chuyện bằng giọng nói theo thời gian thực (synchronous)—đúng vậy, điều này nghĩa là một cuộc họp. Nếu team đó khó tiếp cận, việc đi qua các kênh không chính thức (back channel) có thể hữu ích: hy vọng là bạn đã xây được một cây cầu nối với ai đó ở trong hoặc gần team đó. (Xem Chương 2.)

Hãy giải thích tại sao công việc này lại quan trọng, và nói rõ ra bạn đang mong họ giao thứ gì và vào lúc nào. Hãy cho họ thêm một cơ hội nữa để nói cho bạn biết liệu điều đó có khả thi không, hay liệu có một thứ gì khác mà họ có thể làm để giải quyết được vấn đề của bạn không.

**Làm cho công việc dễ hơn (Make the work easier)** Nếu bạn cần một thứ gì đó từ một team không có thời gian để cung cấp nó, hãy thử yêu cầu họ một thứ nhỏ hơn. Điều đó có thể nghĩa là chỉ một tính năng (feature) duy nhất mà bạn nhất định phải có, thay vì cả mấy tính năng mà bạn thực sự mong muốn. Nếu họ đang bị chặn bởi chính các dependency của họ, hãy nghĩ xem liệu có điều gì bạn có thể làm để giúp gỡ chặn cho họ không: nếu bạn có thể giải quyết vấn đề của họ để rồi họ giải quyết được vấn đề của bạn, thì mọi người đều thắng! Đôi khi bạn có thể kết thúc bằng việc đi một nhiệm vụ phụ (side quest) men theo cả một chuỗi dependency cho đến khi tìm ra một cú thúc nhẹ giúp tất cả mọi người chuyển động trở lại.

Một cách khác, bạn có thể đề nghị làm giúp họ một phần công việc, chẳng hạn bằng cách để một team khác viết code rồi gửi sang cho họ review (rà soát/duyệt). Nhưng hãy lưu ý rằng lời đề nghị này có thể không hữu ích như bạn tưởng: ví dụ, việc hỗ trợ một người chưa được đào tạo bài bản thực hiện một thay đổi trong một codebase (mã nguồn) khó nhằn thường có thể tốn nhiều công sức hơn là tự mình làm lấy. Đừng phật lòng nếu team đó không nhận lời đề nghị của bạn.

**Tranh thủ sự hậu thuẫn của tổ chức (Get organizational support)** Nếu cái team mà bạn đang chờ lại đang làm một thứ mà họ nghĩ là có ưu tiên cao hơn, hãy tìm hiểu xem liệu họ có đúng không. Nếu các ưu tiên không rõ ràng, hãy nhờ ban lãnh đạo (leadership) của tổ chức phân xử xem dự án nào nên "thắng". Hãy tỏ ra tôn trọng và thân thiện, nhưng hỏi đủ nhiều câu hỏi để hiểu rõ. Tôi hy vọng điều này khỏi cần nói cũng hiểu, nhưng nếu tổ chức của bạn cho rằng công việc của bạn kém quan trọng hơn, thì bạn nên để cho team kia yên mà tập trung vào việc họ đang làm.

Còn nếu dự án đang bị chặn của bạn thực sự quan trọng hơn, thì đây có thể là một trường hợp cần escalate lên một leader chung của cả hai bên. Dù bạn có bực bội đến đâu, hãy trình bày các sự thật một cách không cảm tính: giải thích bạn cần gì, tại sao nó quan trọng, và điều gì đang không xảy ra. Hãy cân nhắc bàn bạc tình huống này với sponsor (người bảo trợ) của dự án hoặc với manager của bạn trước khi escalate. Họ có thể có những phương án thay thế để gợi ý, hoặc có thể sẵn lòng thay bạn tiến hành một vài trong số những cuộc trò chuyện đó.

> **Cảnh báo (Warning)**
> Escalate không có nghĩa là làm ầm ĩ lên hay đi than phiền về team kia. Nó có nghĩa là tổ chức một cuộc trò chuyện lịch sự với một người có quyền lực để giúp đỡ, và cùng nhau cố gắng giải quyết một vấn đề. Hãy giữ cho nó mang tính xây dựng.

**Lập kế hoạch thay thế (Make alternative plans)** Nếu team đó thực sự sẽ không thể tham gia được, bạn sẽ cần tìm một con đường khác để vòng qua chỗ tắc nghẽn. Điều đó có thể nghĩa là phải định lại phạm vi (rescope) dự án của bạn, chọn một hướng đi khác, hoặc ship (xuất xưởng/ra mắt) muộn hơn so với dự định. Đành chịu vậy thôi (it is what it is). Hãy đảm bảo rằng bạn trao đổi với các stakeholder và sponsor của dự án về bất kỳ thay đổi ngày tháng nào, và đảm bảo họ hiểu rõ bạn đang bị chặn ở chỗ nào. Họ có thể có những ý tưởng gỡ chặn mà bạn chưa nghĩ ra.



## Bị Chặn Bởi Một Quyết Định (BLOCKED BY A DECISION)

Team nên đi theo hướng A hay hướng B? Họ nên thiết kế cho một use case (trường hợp sử dụng) đơn lẻ, cụ thể, hay cố gắng giải một bài toán rộng hơn? Họ nên bố trí kiến trúc, API hay cấu trúc dữ liệu của mình như thế nào? Quá nhiều thứ phụ thuộc vào các chi tiết, và rất khó để tiến triển khi thiếu chúng. Bạn có thể thiết kế sao cho linh hoạt tối đa, nhưng điều đó tốn kém, mà bạn lại muốn tránh overengineering (thiết kế quá mức cần thiết). Nhưng sẽ thật kinh khủng nếu một năm nữa bạn phải vứt bỏ giải pháp của mình vì đã chọn sai hướng. Thế là bạn hỏi các stakeholder (bên liên quan) của mình về các yêu cầu cụ thể, các use case, hay những quyết định khác. Và bạn nhận được… chẳng gì cả. Làm sao có người vừa yêu cầu bạn xây một thứ gì đó lại vừa không biết họ muốn gì cơ chứ?!

### Chuyện Gì Đang Xảy Ra? (What's going on?)

Khi bạn đang chờ một quyết định từ người khác, ta dễ có xu hướng nghĩ rằng công việc của họ dễ hơn của bạn. Họ chỉ cần quyết định xem họ muốn gì, đúng không? Rồi bạn mới là người gánh phần việc thực sự khó là xây dựng nó. Tôi đã thấy thiên kiến này rất nhiều với những quyết định cần đến từ bên ngoài bộ phận engineering. "Sao team product không chịu…?" Cũng như với nhiều cách dùng từ "just" (chỉ cần) hay "simply" (đơn giản là), câu trả lời sẽ phức tạp. Bộ phận product hay marketing (hay bất kỳ ai khác) cũng không thể ra một quyết định chớp nhoáng hơn bạn được. Hoặc có thể họ đang chờ thông tin từ một người mà họ phụ thuộc trước khi có thể quyết định.

Họ cũng có thể không hiểu điều bạn đang hỏi. Điều này đặc biệt phổ biến khi bạn có các kỹ sư đang giải thích một vấn đề kỹ thuật cho người không phải kỹ sư. Tôi từng thấy một kỹ sư hỏi một stakeholder, "Anh muốn X hay anh muốn Y?" và nghe câu trả lời là "Ừ, vậy thì tuyệt!" Stakeholder đó không cố tình tỏ ra khó hiểu đâu! Các bối cảnh khác nhau và các ngôn ngữ chuyên ngành khác nhau khiến họ không thấy mấy khác biệt giữa hai thứ bạn vừa hỏi, nên họ không thể nào đưa ra một lựa chọn có hiểu biết được.

> _**Giải thích:** "domain language" (ngôn ngữ chuyên ngành) là cách dùng từ ngữ đặc thù của từng lĩnh vực. Với một kỹ sư, "thiết kế cho một use case cụ thể" và "giải bài toán tổng quát" là hai lựa chọn khác hẳn nhau về chi phí và kiến trúc; nhưng với người làm product, cả hai chỉ là "làm cho nó chạy được", nên họ gật đầu với cả gói mà không thấy mình đang phải chọn._

### Điều Hướng Khi Quyết Định Chưa Được Đưa Ra (Navigating the unmade decision)

Khi quyết định của bạn bị chặn bởi quyết định của người khác, hãy có sự đồng cảm: quyết định đó nhiều khả năng cũng chẳng dễ dàng hơn từ chỗ họ đứng. Nhưng tất nhiên, bạn không muốn chờ đợi mãi, nên dưới đây là một vài kỹ thuật để tạo tiến triển khi ai đó đang gặp khó khăn trong việc ra quyết định.

#### Thấu hiểu và giải thích (Understand and explain)

Hãy nhớ rằng bạn và họ ở cùng một phe. Thay vì xem người mà bạn đang chờ đợi như một chướng ngại vật, hãy thử xem liệu bạn có thể cùng họ điều hướng qua sự mơ hồ hay không. Hãy hiểu xem họ cần thông tin gì hay sự phê duyệt nào để ra quyết định, và cố gắng giúp họ có được nó. Hãy chắc chắn họ biết tại sao điều đó quan trọng và điều gì không thể xảy ra cho đến khi và trừ khi họ quyết định. Hãy giải thích tác động lên những thứ mà họ (chứ không phải bạn!) quan tâm. Nếu họ đang bị chặn, hãy tìm hiểu xem họ đang chờ ai hoặc chờ điều gì.

#### Làm cho công việc dễ hơn (Make the work easier)

Hãy nghĩ về cách bạn đang đặt câu hỏi, và xây dựng một mô hình tư duy về cách người kia tiếp nhận nó. Hãy thực sự cố gắng đặt mình vào đầu họ: nếu bạn là họ, bạn có thể diễn giải các từ ngữ đó như thế nào? Có những hiểu lầm dễ xảy ra không? Hãy cân nhắc xem liệu bạn có thể dùng hình ảnh, user story (câu chuyện người dùng), hay ví dụ để diễn đạt lại câu hỏi hay không. Quyết định có thể trở nên dễ dàng hơn khi mọi thứ đã sáng tỏ với họ.

Đôi khi vấn đề là quyết định đó không có người chủ trì (owner) rõ ràng, và các stakeholder khác nhau cứ không thể thống nhất với nhau. Nếu quyết định bạn cần đang bị chặn bởi xung đột, hãy cân nhắc đóng vai người trung gian hòa giải, giúp mỗi bên hiểu được quan điểm của bên kia và tìm ra một giải pháp phù hợp với cả hai. Nếu những người ra quyết định của bạn lại đang bị chặn bởi những người ra quyết định của chính họ, hãy cung cấp cho họ thông tin họ cần ở đúng định dạng họ cần để mang về. Hãy dành thời gian đưa cho họ những luận điểm trao đổi (talking points) mà những người họ cần làm việc cùng sẽ hiểu được. Và nếu một số phần của quyết định quan trọng hơn các phần khác, hãy giải thích điều gì là khó hay tốn kém để đảo ngược về sau và điều gì thực sự không quan trọng lắm.

#### Tranh thủ sự hỗ trợ từ tổ chức (Get organizational support)

Nếu bạn vẫn không thể khiến một quyết định then chốt được đưa ra, hãy trao đổi với sponsor (người bảo trợ) của dự án về điều họ muốn làm. Họ có thể có vài ý tưởng về hướng đi tiếp theo, hoặc có mặt trong một số "căn phòng" mà bạn không có mặt, nơi họ có thể thúc đẩy để một quyết định được đưa ra.

#### Lập các kế hoạch thay thế (Make alternative plans)

Đẩy một dự án tiến lên trong khi một quyết định lớn vẫn chưa được đưa ra thường khiến ta không hài lòng và mọi thứ trở nên phức tạp: khi bạn phải để ngỏ mọi hướng đi trong tương lai, các giải pháp không thể gọn gàng và tinh tế được. Chúng cũng thường tốn kém hơn. Nhưng đôi khi giữ cho các lựa chọn của mình được để ngỏ lại là phương án tốt nhất bạn có.

Một cách khác, đôi khi cũng ổn nếu bạn đưa ra phỏng đoán tốt nhất của mình về hướng đi đúng và chấp nhận rủi ro rằng mình sai. Nếu bạn có phỏng đoán, hãy ghi lại tài liệu về các đánh đổi (trade-off) và quyết định đó.¹ Hãy chắc chắn rằng người ra quyết định biết bạn đang phỏng đoán và hiểu được những hệ quả của hướng đi mà bạn đã chọn. Hãy dành chút thời gian suy nghĩ về điều tệ nhất có thể xảy ra và điều mà về sau bạn có thể ước mình đã làm, rồi giảm thiểu những rủi ro đó bằng mọi cách có thể.

Cuối cùng, hãy thực tế. Nếu tổ chức của bạn không thể đưa ra quyết định then chốt này, thì việc tìm cách lách qua nó có đủ không? Liệu bạn có lại gặp đúng vấn đề đó ở quyết định tiếp theo không? Có thể đã đến lúc chấp nhận rằng bạn đơn giản là không thể tiếp tục công việc vào lúc này. Nếu đúng như vậy, hãy trao đổi với sponsor của dự án, nói cho họ biết bạn đã thử những gì, và đảm bảo họ đồng ý rằng không thể tiến tới được.

## Bị Chặn Bởi Một Cú Nhấp Nút $%@$% Duy Nhất (BLOCKED BY A SINGLE $%@$% BUTTON CLICK)

Chúng ta đều từng rơi vào cảnh đó, và nó cực kỳ bực bội. Bạn đang chờ một team hay một người phê duyệt chỉ cần tích vào một ô, deploy (triển khai) một config (cấu hình), hay review (rà soát) một pull request dài năm dòng. Việc đó tốn của họ có 10 phút! Sao họ không bấm cái nút chết tiệt đó đi?!

### Chuyện Gì Đang Xảy Ra? (What's going on?)

Tôi từng ở trong một team chuyên cấu hình load balancing (cân bằng tải) cho tất cả mọi người khác trong công ty. Tài liệu của chúng tôi ghi rằng cần báo trước một tuần để thêm một backend mới vào các bộ cân bằng tải, nhưng nói thật thì mỗi yêu cầu chỉ mất khoảng nửa tiếng. Chúng tôi cần cấp thêm năng lực (provision capacity), thay đổi cấu hình, và khởi động lại dịch vụ. Đó là một tác vụ thường xuyên, và là một việc đơn giản với người biết mình đang làm gì. Các team khác biết rằng việc chúng tôi làm chẳng phải khoa học tên lửa gì, nên chúng tôi thường xuyên nhận được những yêu cầu kiểu "Bọn mình ra mắt vào ngày mai, nên làm ơn thiết lập load balancing cho bọn mình ngay hôm nay nhé." Và, thường thì, chúng tôi không làm.

Tại sao chúng tôi khăng khăng đòi báo trước một tuần? Bởi vì những cấu hình này không phải là công việc duy nhất của chúng tôi. Hàng trăm team sử dụng các dàn cân bằng tải của chúng tôi, và load balancing chỉ là một trong bốn dịch vụ trọng yếu mà team tôi hỗ trợ. Chúng tôi không muốn cứ phải phản ứng liên tục: chúng tôi muốn lên kế hoạch cho từng tuần của mình, và thực hiện các thay đổi cấu hình này theo lô (batch) thay vì cứ phải khởi động lại dịch vụ mỗi lần. Kết quả là, chúng tôi chẳng mấy thông cảm với những người xồng xộc kéo đến nổi nóng về chuyện vì sao chúng tôi chưa làm cái việc mà họ chỉ mới báo cho chúng tôi vài tiếng trước. Khẩu hiệu của team chúng tôi trở thành "việc anh không lên kế hoạch không phải là trường hợp khẩn cấp của tôi."²

Một lần nữa, thế giới trông rất khác khi bạn ở team bên kia! Yêu cầu của bạn chỉ là một phần nhỏ trong công việc của một ai đó, một ô nhỏ trên biểu đồ thời gian của họ. Với họ, có thể nó chỉ là một cú nhấp nút duy nhất, nhưng cũng có rất nhiều người khác đang gửi cho họ những cái nút chưa được bấm. Họ có thể đang thiếu người và đang chật vật. Họ có thể đang phát hiện ra các edge case (trường hợp biên) trong lúc nỗ lực cải thiện vận hành của mình. Tôi từng thấy nhiều team nhận ra rằng quy trình xử lý yêu cầu của họ không thể mở rộng (scale) được, và họ dành ra một số thành viên để xây dựng một cách tiếp cận tốt hơn, khiến team thiếu người và thậm chí còn chậm hơn trong ngắn hạn.

Hãy ghi nhớ rằng các team khác thường gánh thêm trách nhiệm giải trình (accountability) khi họ phê duyệt. Khi bạn yêu cầu một team security (bảo mật) "chỉ cần bấm nút" để phê duyệt cho đợt ra mắt của bạn, hay một team comms (truyền thông) phê duyệt thông điệp đối ngoại của bạn, là bạn đang yêu cầu họ chia sẻ (hoặc hoàn toàn sở hữu!) trách nhiệm nếu có điều gì trục trặc. Họ không nên làm điều đó một cách nhẹ dạ.

### Điều Hướng Khi Cái Nút Chưa Được Bấm (Navigating the unclicked button)

Nếu team đó chỉ đơn giản là không làm việc đó, thì bạn có thể dùng hầu hết các cơ chế xử lý dependency bị chặn mà tôi đã bàn ở phần đầu chương. Nhưng nếu hóa ra là đã có một cách thức chuẩn để tương tác với họ mà bạn lại không dùng, thì bạn sẽ cần một cách tiếp cận khác. Nếu bạn không thực sự vội, có lẽ bạn cứ chờ và để team đó xử lý công việc khi nào họ tới lượt. Nhưng nếu bạn có một deadline (hạn chót) thực sự, bạn không thể quay ngược thời gian để dùng đúng quy trình được. Đây lại là những kỹ thuật đó:

#### Thấu hiểu và giải thích (Understand and explain)

Nếu bạn thực sự cần chen ngang hàng đợi, hãy thử hỏi. Hãy lịch sự và thân thiện hết mức có thể: bạn sẽ nhận được kết quả tốt hơn bằng cách xin lỗi thay vì quát tháo một team đang bận rộn.

Nếu có ai đó cất công ra để giúp bạn, hãy nói lời cảm ơn. Ở những công ty có cơ chế peer bonus (thưởng từ đồng nghiệp) hay spot bonus (thưởng nóng), đã có sẵn một cơ cấu để nói lời cảm ơn rồi: hãy dùng nó. Nếu team đó ngồi cùng một chỗ, bạn có thể gửi cho họ một món quà cảm ơn, như trà ngon hay sô-cô-la chẳng hạn không? Ít nhất thì cũng hãy đưa họ vào danh sách những người mà bạn cảm ơn trong email ra mắt. Về sau, bạn sẽ không bị nhớ đến như cái team đã yêu cầu một thứ gì đó vào phút chót, mà sẽ được nhớ đến như cái team đã bắc những nhịp cầu và kết giao bạn bè.

#### Làm cho công việc dễ hơn (Make the work easier)

Cũng giống như với một dependency từ team khác, hãy làm cho thứ bạn cần nhỏ nhất có thể. Hãy cấu trúc yêu cầu của bạn sao cho dễ nói "có", với lượng đọc cần thiết ít nhất có thể. (Xem Hình 6-3 để có một ví dụ.) Nếu bạn có quyền xem các loại yêu cầu khác mà team đó nhận được, hãy nhìn xem những vấn đề nào thường nảy sinh: thông tin gì hay bị thiếu, cái gì phức tạp, cái gì gây tranh cãi. Hãy cố làm cho ticket (phiếu yêu cầu) của bạn trở thành một trong những cái dễ, loại mà người làm việc sẽ nhặt lên xử lý đầu tiên vì họ không cần phải suy nghĩ quá nhiều về nó.

_(Hình 6-3: Một yêu cầu với tất cả thông tin được bày ra sẵn và không có nhiều thứ phải đọc.)_

#### Tranh thủ sự hỗ trợ từ tổ chức (Get organizational support)

Nếu bạn thực sự không thể nhận được trợ giúp bằng bất kỳ cách nào khác và deadline thì quan trọng, bạn có thể cần phải nhờ trợ giúp để chen ngang hàng đợi. Nhưng phải cảnh báo trước: việc escalate (đẩy lên cấp trên) có thể gây ra ác cảm với chính team mà bạn đang tìm kiếm sự giúp đỡ: chẳng ai thích bị director (giám đốc) hay VP (phó chủ tịch) của mình yêu cầu phải đẩy một yêu cầu lên đầu hàng. Hãy giảm thiểu mọi ác cảm tiềm tàng hết mức có thể bằng cách nói rõ rằng bạn hiểu tại sao team đó lại có quy trình này, và rằng bạn đang vừa xin lỗi vừa đề nghị được lách qua nó chỉ một lần này thôi.

#### Lập các kế hoạch thay thế (Make alternative plans)

Cũng có thể việc có (hoặc tạo ra) một mối quan hệ với ai đó trong team đó sẽ đủ để nâng độ ưu tiên lên. (Đây không phải là cách thế giới nên vận hành, nhưng thường thì đây lại là cách nó thực sự vận hành.) Tuy nhiên, nếu không có lựa chọn nào trong số này hiệu quả, thì có lẽ bạn đành phải chờ thôi. Hãy báo cho các stakeholder của bạn biết là bạn sẽ bị trễ.

---

¹ Hãy cân nhắc dùng Lightweight Architectural Decision Records (Bản ghi Quyết định Kiến trúc Gọn nhẹ) để cho thấy vì sao bạn đưa ra lựa chọn của mình.

² Nhìn lại, tôi giờ đây thông cảm với các team kia nhiều hơn nhiều. Số lượng cấu hình cần thiết để vận hành một dịch vụ trong production (môi trường vận hành thực) là khổng lồ, và bất kỳ team nào sắp đến đợt ra mắt đều có rất nhiều thứ phải bận tâm. Đúng là lẽ ra họ nên nhận ra rằng họ cần load balancing từ trước, nhưng chúng tôi chỉ là một trong số 15 cuộc trao đổi trước-ra-mắt mà họ cần phải thực hiện. Và lẽ ra chúng tôi nên tìm ra một cách để thay thế các bước thủ công của mình bằng một thứ gì đó tự phục vụ (self-service) cho những trường hợp phổ biến nhất. Vấn đề là góc nhìn.



## Bị Chặn Bởi Một Cá Nhân Duy Nhất (Blocked by a Single Person)

Nếu việc phải chờ đợi cả một team đã gây bực bội, thì còn tệ hơn nữa khi cả một dự án quan trọng đang phải chờ vào một người duy nhất. Công việc đã được phân, nó đã nằm trên bàn của ai đó, vậy mà họ cứ không chịu làm.

Chuyện gì đang xảy ra vậy?

Tôi từng có một dự án bị chặn (blocked) bởi một đồng nghiệp, người cần viết vài đoạn script Python ngắn để giải quyết một vấn đề. Nhiều tuần trôi qua, mấy đoạn script đó vẫn chẳng thành hình, và mỗi ngày cái thôi thúc muốn tự mình viết chúng trong tôi lại mạnh hơn. Đồng nghiệp của tôi luôn có một lý do chính đáng: lúc thì có sự cố (outage), lúc thì anh ấy cần nghỉ một ngày, hoặc máy tính của anh có trục trặc phần cứng cần phải sửa. Sau vài tuần bực bội vì anh chẳng tiến triển gì, tôi nhận ra anh không hề lười biếng: anh đang bị "khớp" (intimidated). Anh xuất thân từ một vai trò operations và đã quen với kiểu công việc bị ngắt quãng liên tục (interrupt-driven work), nơi bạn nhảy từ "đám cháy" này sang "đám cháy" khác, hiếm khi có được một khoảng thời gian tập trung trọn vẹn. Dự án này là cơ hội để anh bắt đầu viết code, nhưng anh thực sự không tin mình có thể làm được, và vì thế anh không thể bắt đầu.

Những lý do mà đồng nghiệp đưa ra để giải thích cho việc bị blocked không nhất thiết là lý do thật sự. Người đó có thể đang bị khớp, đang bế tắc, hoặc đang bị giao quá nhiều việc (oversubscribed). Họ có thể đang căng thẳng vì một chuyện nào đó trong đời sống cá nhân khiến họ không thể tập trung, hoặc họ có thể đang nhận được thông điệp từ cấp lãnh đạo của mình về việc đâu mới là quan trọng nhất—và họ ngại nói cho bạn biết rằng dự án của bạn không nằm trong danh sách đó. Hoặc cũng có thể là họ đã không hiểu bạn yêu cầu gì trong hai lần đầu bạn giải thích, và họ ngượng đến mức không dám hỏi lại lần thứ ba. Tất cả những nguyên nhân này nhìn từ bên ngoài đều giống hệt nhau: người đó cứ không chịu làm việc.

### Xử Lý Một Đồng Nghiệp Không Chịu Làm Việc (Navigating a Colleague Who Isn't Doing the Work)

Khi ai đó đang gặp khó khăn trong việc hoàn thành phần việc của mình, có một số cách bạn có thể giúp. Hãy nói cho rõ: bạn không phải là sếp hay là nhà trị liệu tâm lý của người này, và sửa chữa thói trì hoãn của họ không phải là vai trò của bạn. Nhưng bạn có thể đạt được kết quả mà mình mong muốn, và nếu đó là một người ít kinh nghiệm hơn, hãy tận dụng cơ hội để dạy cho họ một vài kỹ năng. Đây là những gì bạn có thể làm:

*Thấu hiểu và giải thích (Understand and explain)* Hãy xem liệu bạn có thể tìm hiểu thêm về chuyện gì đang diễn ra với đồng nghiệp của mình không. Lần tới khi nói chuyện với họ, đừng chỉ chấp nhận lời hứa rằng công việc sẽ xong trong một tuần nữa: hãy đào sâu hơn một chút. Có thể bạn sẽ không tìm ra được điều thực sự đang diễn ra, nhưng bạn sẽ cảm nhận được liệu đó có phải là chuyện bạn có khả năng giúp được hay không.

Hãy nói thật rõ về lý do tại sao công việc này là cần thiết. Điều này đặc biệt hữu ích khi bạn đang chờ một đồng nghiệp senior hơn, người mà (chắc là vậy!) đang đưa ra những phán đoán có cân nhắc về mức độ quan trọng tương đối chứ không phải chỉ đang trì hoãn. Hãy mô tả nhu cầu kinh doanh (business need), và cho họ thấy điều gì sẽ không thể diễn ra cho đến khi phần việc của họ hoàn thành. Nếu họ có khối lượng công việc nặng nề, hãy đề nghị họ cho bạn biết nếu họ không thể hoàn thành công việc, để bạn có thời gian tìm một phương án thay thế. Hãy cân nhắc đặt ra một thời hạn go/no-go sớm hơn, sau thời điểm đó cả hai sẽ cùng hiểu rằng họ sẽ không kịp hoàn thành đúng hạn và bạn nên tìm một cách tiếp cận khác.

> _**Giải thích:** "Quyết định go/no-go" là kiểu mốc kiểm tra giống như đếm ngược trước khi phóng tên lửa: đến thời điểm đó, người ta phải dứt khoát chốt "tiến hành" (go) hoặc "dừng/hủy" (no-go), thay vì cứ chờ đợi vô thời hạn. Đặt mốc này sớm để bạn còn kịp xoay phương án B nếu phía kia không sẵn sàng._

*Làm cho công việc dễ hơn (Make the work easier)* Hãy làm cho việc mà bạn muốn người đó thực hiện trở nên dễ dàng nhất có thể. Điều đó có thể nghĩa là thêm cấu trúc, chia nhỏ vấn đề, hoặc tạo ra các cột mốc (milestone): khi dự án quá khó, đôi khi ngay cả việc nghĩ ra cách chia nhỏ nó ra cũng có thể là quá khó.[^3] Đừng làm rối yêu cầu của bạn bằng cách bắt người ta phải lùng sục khắp một tài liệu để tìm các đầu việc (action item) được giao cho họ, hay phải tự đoán xem bạn đang yêu cầu họ làm gì: cứ nói rõ ra điều bạn cần. Hãy xem kỹ thuật "Ba Gạch Đầu Dòng và Một Lời Kêu Gọi Hành Động" (Three Bullets and a Call to Action) của Brian Fitzpatrick và Ben Collins-Sussman về cách yêu cầu một việc gì đó từ một lãnh đạo bận rộn: nó cũng phát huy tác dụng ở đây!

> #### Bạn Đang Yêu Cầu Điều Gì? (What Are You Asking For?)
>
> Tôi rất thích phương pháp "Three Bullets and a Call to Action" mà Brian Fitzpatrick và Ben Collins-Sussman trình bày trong cuốn sách của họ, *Debugging Teams* (O'Reilly). Như họ viết: "Một email kiểu Three Bullets and a Call to Action tốt sẽ chứa (nhiều nhất là) ba gạch đầu dòng nêu chi tiết vấn đề đang bàn, và một—và chỉ một mà thôi—lời kêu gọi hành động (call to action). Vậy đó, không gì hơn—bạn cần viết một email có thể dễ dàng được chuyển tiếp (forward) đi. Nếu bạn viết lan man hoặc nhét bốn thứ hoàn toàn khác nhau vào trong email, bạn có thể chắc chắn rằng họ sẽ chỉ chọn duy nhất một thứ để phản hồi, và đó sẽ là cái thứ mà bạn ít quan tâm nhất. Hoặc tệ hơn nữa, gánh nặng tư duy (mental overhead) lớn đến mức email của bạn sẽ bị bỏ qua hoàn toàn."

Nếu đồng nghiệp của bạn đang bị quá tải, đây có thể là một cơ hội để kèm cặp (coaching). Hãy trấn an họ rằng cái họ đang làm thực sự là khó nhưng vẫn có thể học được. Hãy giúp đỡ họ, nhưng cố gắng đừng giành làm thay.[^4] Hãy đặt câu hỏi, trả lời câu hỏi, và giúp họ tự tìm ra lối đi của mình.

Nếu đồng nghiệp của bạn có vẻ sẵn lòng làm việc nhưng đang gặp khó khăn trong việc bắt đầu, hãy xem liệu bạn có thể cùng làm với họ không. Đây chính là giải pháp cho người đồng nghiệp mà tôi nhắc đến lúc trước: pair (làm chung) trên mấy đoạn script đã giúp anh ấy vượt qua những bước đầu tiên đáng sợ của công việc và có thể tự mình tiếp tục. Pairing cũng có thể diễn ra dưới hình thức cùng nhau vẽ phác lên bảng trắng (whiteboarding) hoặc cùng ngồi xuống chỉnh sửa một tài liệu cùng một lúc. Cách cuối cùng này đôi khi là một hướng tiếp cận hay khi bạn đang chờ manager của mình: bạn có thể hẹn một buổi gặp một-một (one-on-one), gợi ý rằng họ dùng khoảng thời gian đó để làm việc bạn cần, và ngồi lại đó cùng họ để luôn sẵn sàng trả lời bất kỳ câu hỏi nào họ có trên đường đi.

*Tìm kiếm sự hỗ trợ từ tổ chức (Get organizational support)* Mặc dù bạn nên thử các cách tiếp cận khác trước khi escalate (đẩy vấn đề lên cấp cao hơn), nhưng rốt cuộc thì có một người đang không làm tròn công việc của mình, và đó là một vấn đề về quản lý con người (people management). Việc có một cuộc trò chuyện khó khăn với manager của họ là điều không hề dễ chịu, nhưng nếu người kia là nguyên nhân khiến một dự án sắp thất bại, thì chính bạn cũng đang không làm tròn công việc của mình nếu bạn phớt lờ chuyện đó. Đúng như tôi đã nói cho những tình huống khác, escalate không có nghĩa là than phiền: nó có nghĩa là yêu cầu sự giúp đỡ. Chẳng hạn, nếu đồng nghiệp của bạn bị blocked vì họ đang làm một việc mà manager của họ cho là quan trọng hơn, thì việc nói chuyện với người manager đó có thể là cách duy nhất để điều chỉnh lại các ưu tiên.

[^3]: Nếu bạn chính là kẻ trì hoãn, hãy cân nhắc cái mẹo dùng lịch (calendaring trick) mà tôi đã nhắc đến ở Chương 4: hãy đặt cái việc bạn cần làm vào trong lịch của bạn. Nếu ngay cả việc hiểu ra bước đầu tiên cũng đã khó, hãy tạo một khối thời gian trong lịch chỉ để tìm ra bước đầu tiên của công việc sẽ là gì, và lên lịch một khối thời gian riêng để làm bước đó. Hãy giao cho "Bạn của Tương lai" (Future You) những đầu việc nhỏ nhất có thể.

[^4]: Thật sự rất khó để đứng nhìn một công việc mà bạn quan tâm bị làm một cách dở tệ, nhưng hãy cố gắng đừng nhảy vào và làm thay cho họ. Nếu việc giải quyết vấn đề ngay lập tức là cực kỳ quan trọng, hãy xem liệu bạn có thể cùng làm với người kia và để họ tự thực hiện từng bước, thay vì chỉ tự mình làm hết. Đồng nghiệp của bạn sẽ chẳng bao giờ học lái xe được nếu bạn cứ giành lấy vô lăng.


## Bị Chặn Bởi Công Việc Chưa Được Giao Cho Ai (BLOCKED BY UNASSIGNED WORK)

Còn khi công việc không được giao cho ai thì sao? Khi một nhóm các team cùng làm việc để giải quyết một vấn đề, đôi khi có một việc mà ai cũng đồng ý là cần phải làm nhưng lại không nằm trong roadmap (lộ trình) của bất kỳ ai. Nó quá lớn để một kỹ sư đơn lẻ có thể đảm đương, nó cần nhiều thời gian chuyên trách, hoặc nó sẽ liên quan đến việc tạo ra một component (thành phần) mới cần được sở hữu và hỗ trợ liên tục: nó cần một team đứng ra sở hữu. Có thể có nhiều team khác nhau tự coi mình là có liên quan đến công việc đó — họ sẽ xuất hiện ở một cuộc họp bàn về nó và có rất nhiều ý kiến cho bất kỳ RFC nào — nhưng không team nào trong số đó có ý định viết code để hoàn thành nó.

> _**Giải thích:** RFC (Request for Comments) là tài liệu đề xuất một thiết kế hoặc thay đổi kỹ thuật để mọi người cùng góp ý trước khi triển khai, kiểu như một bản dự thảo công khai cho cả nhóm bình luận._

[4] Thật sự rất khó để đứng nhìn một công việc mà bạn quan tâm bị làm dở tệ, nhưng hãy cố đừng nhảy vào làm thay họ. Nếu việc giải quyết vấn đề ngay lúc này là tối quan trọng, hãy xem bạn có thể làm việc cùng người kia và để họ tự thực hiện từng bước, thay vì tự bạn làm hết. Đồng nghiệp của bạn sẽ không học được cách lái xe nếu bạn cứ giành lấy vô-lăng.

### Chuyện Gì Đang Xảy Ra?

Đây là một ví dụ về vấn đề kiến tạo mảng (plate tectonics problem) (xem Chương 2). Mỗi team đều có ranh giới rõ ràng về những gì họ chịu trách nhiệm. Ranh giới mạnh mẽ có thể rất tốt — chúng giúp mọi người tập trung — nhưng giờ đây lại có một số công việc nền tảng then chốt mà không thuộc về ai cả. Chúng ta đã thấy tình huống này trong kịch bản SockMatcher ở Chương 3. Nhiều kỹ sư quan tâm đến kiến trúc: nhóm làm việc của Geneva để thảo luận các vấn đề đã thu hút rất nhiều người tham gia. Nhưng các thách thức quá lớn để bất kỳ ai có thể giải quyết như một dự án phụ. Trừ khi nó nhận được sự chú ý chuyên trách, còn không thì công việc đó sẽ chẳng bao giờ xảy ra.

Nếu không ai được giao làm công việc đó, thì việc chia nhỏ nó, tối ưu hóa nó, hay lập kế hoạch cho nó cũng chẳng có mấy giá trị: bạn vẫn mắc kẹt cho đến khi có người đứng ra sở hữu nó. Rất phổ biến chuyện các kỹ sư cứ cố giải quyết một blocker (vật cản) mang tính tổ chức như thế này bằng cách dồn thêm công sức vào phần công việc kỹ thuật lân cận. (Xem Hình 6-4 để có một tấm bản đồ kho báu minh họa: cái sống núi không thể vượt qua đó chính là sự thiếu hụt nhân lực của bạn!)

_(Hình 6-4: Trừ khi bạn tìm được cách vượt qua cái sống núi không thể đi qua, thì việc bạn chọn con đường nào trong ba con đường đầu tiên cũng chẳng thực sự quan trọng. Nhưng các team lại đầu tư rất nhiều thời gian tranh luận xem nên chọn con đường vô vọng nào.)_

Nhưng trừ khi vấn đề mang tính tổ chức được giải quyết, không có bao nhiêu thiết kế và giải pháp thông minh nào giúp ích được. Khoảng trống về mặt tổ chức (organizational gap) mới là cái nút thắt cốt lõi của vấn đề. Nếu bạn không giải quyết được nó, bạn đang lãng phí thời gian của mình.

### Điều Hướng Công Việc Chưa Được Giao (Navigating the unassigned work)

Khi bạn bị chặn bởi một công việc dường như không phải là trách nhiệm của ai cả, có một vài điều bạn có thể làm.

**Thấu hiểu và giải thích (Understand and explain)** Không phải lúc nào cũng dễ nhận ra rằng một công việc đang không có người sở hữu, đặc biệt khi có nhiều team nằm sát ngay cạnh nó. Vì bạn là người quan tâm nhất đến sự thành công của nó, đừng ngạc nhiên nếu người khác nghĩ rằng giờ bạn chính là chủ sở hữu (owner). Hãy có thật nhiều cuộc trò chuyện, lần theo dấu vết của các manh mối, và tìm ra chính xác chuyện gì đang xảy ra. Diễn giải thông tin và rút ra những kết luận rõ ràng. Rồi viết chúng ra! (Xem sidebar phía dưới.) Hãy giữ cho ngắn gọn và đưa ra những phát biểu rõ ràng: cũng giống như những gì tôi đã nói về tài liệu thiết kế ở Chương 5, sai còn hơn mơ hồ, và bạn sẽ chẳng phát hiện được bất kỳ hiểu lầm nào trừ khi bạn loại bỏ sự nhập nhằng.

> ### Rollup (Bản tổng hợp)
>
> Denise Yu, một manager tại GitHub, mô tả "nghệ thuật của bản rollup": tóm tắt toàn bộ thông tin vào một chỗ để "tạo ra sự rõ ràng và giảm bớt sự hỗn loạn." Đây là một kỹ thuật linh hoạt, hữu ích trong bất kỳ tình huống nào có một đống bối cảnh nền và nhiều mạch chuyện khác nhau, và khi có một số người có thể đã không theo dõi kịp những gì đang diễn ra.
>
> Việc tổng hợp các dữ kiện đưa vào bản rollup là một cách tuyệt vời để xây dựng kiến thức của bạn và đảm bảo bạn hiểu chuyện gì đang xảy ra. Nhưng việc viết tất cả ra cũng có thể đồng nghĩa với việc bạn tổng hợp được thông tin mới mà trước đó chưa ai diễn đạt thành lời. Chẳng hạn Alex nói: "Thư viện mới sẽ cho chúng ta cơ chế authentication (xác thực) cho endpoint (điểm cuối) này." Và sau đó Meena bảo bạn: "Chúng ta sẽ không thể nâng cấp lên phiên bản mới của thư viện cho đến quý 3." Bạn có thể viết ra cả hai dữ kiện, nhưng cũng viết cả phần diễn giải: "Chúng ta sẽ không có authentication cho đến ít nhất là quý 3."
>
> Kết luận đó có thể có vẻ hiển nhiên khi đã có đầy đủ bối cảnh, nhưng nếu trước đó chưa ai đi đến được kết luận ấy, thì nó có thể là một cú sốc với một số người. Bằng cách nói rõ nó ra, bạn cho mọi người một cơ hội để phản ứng với thông tin và điều chỉnh lại hướng đi.

**Làm cho công việc dễ dàng hơn (Make the work easier)** Nếu bạn có thời gian để mentor, cố vấn, hoặc tham gia vào team đang làm công việc đó, hãy đề cập điều đó trong bản rollup của bạn. Các director có thể sẽ thiên về việc xây dựng một team xung quanh một tình nguyện viên đã có sẵn, và cơ hội được học hỏi từ một staff+ engineer có thể là một động lực mà họ có thể đưa ra để mời gọi các thành viên khác gia nhập team.

**Tìm kiếm sự hỗ trợ từ tổ chức (Get organizational support)** Công việc có giá trị cao nhất của bạn trong dự án này sẽ là vận động để có được sự hỗ trợ từ tổ chức và một team đứng ra sở hữu. Trước khi bạn bắt tay đi tìm một sponsor (người đỡ đầu) cho công việc, hãy chắc chắn rằng bạn đã trau chuốt bài elevator pitch (bài giới thiệu ngắn gọn) của mình và có thể giải thích tại sao vấn đề này xứng đáng với thời gian của tổ chức.

> _**Giải thích:** "elevator pitch" là cách trình bày ý tưởng cô đọng đến mức bạn có thể nói xong trong khoảng thời gian đi chung một chuyến thang máy với ai đó — tức chỉ vài chục giây._

Bạn sẽ muốn sponsor của mình không chỉ tin bạn, mà còn có thể biện minh được cho nỗ lực đó với các đồng cấp và lãnh đạo của họ nếu cần.

**Lập kế hoạch dự phòng (Make alternative plans)** Nếu đã có một lời hứa đáng tin cậy về việc bố trí nhân lực, hãy kiên nhẫn và cho nó thời gian để diễn ra: việc bố trí nhân lực cho dự án (project staffing) liên quan đến việc sắp xếp lại các team, điều mà các manager và director (một cách dễ hiểu) thích làm một cách cân nhắc, thận trọng. Nhưng nếu bạn không thể có được một cam kết từ bất kỳ ai về việc sở hữu công việc, hoặc nếu nó cứ mãi là chuyện "quý sau" mà không có chi tiết cụ thể nào về việc nhân lực sẽ đến từ đâu, thì đó là dấu hiệu cho thấy dự án của bạn không phải là ưu tiên cao của tổ chức và nên được hoãn lại.

## Bị Chặn Bởi Một Đám Đông Khổng Lồ (BLOCKED BY A HUGE CROWD OF PEOPLE)

Loại vật cản cuối cùng mà tôi sẽ nói tới là khi dự án cần sự giúp đỡ của tất cả mọi người: đó là kiểu deprecation (loại bỏ dần) hoặc migration (di trú/chuyển đổi) mà toàn bộ các team đang dùng một service hoặc component đều phải thay đổi cách họ làm việc. Nhiều khả năng là không phải tất cả họ đều muốn làm điều đó.

Tôi đã làm việc với rất, rất nhiều cuộc migration phần mềm, và tôi biết chúng có thể gây bực bội đến mức nào. Bạn có những lý do chính đáng để rời bỏ một hệ thống cũ, bạn biết chính xác những gì cần phải xảy ra và bạn đã truyền đạt rất nhiều rồi, nhưng các team khác cứ phớt lờ email của bạn. Khi bạn đeo bám thúc giục họ, họ nói họ bận — nhưng bạn cũng bận mà! Tại sao họ không thể thấy rằng công việc này quan trọng?

### Chuyện Gì Đang Xảy Ra?

Mỗi team và mỗi người đều có câu chuyện riêng của mình. Một bên có thể nhìn chung ủng hộ cuộc migration nhưng đơn giản là không có thời gian. Một bên khác có thể phản đối sự thay đổi: họ có thể thích hệ thống cũ hơn, hoặc cảm thấy hệ thống mới còn thiếu một tính năng nào đó mà họ quan tâm. Một nhóm thứ ba có thể chẳng có cảm xúc theo hướng nào cả, nhưng họ chỉ đơn giản là đã mệt mỏi với một dòng chảy liên miên, gây nản lòng gồm các đợt nâng cấp, thay thế và thay đổi quy trình mà dường như họ chẳng nhận được lợi ích gì.

Những người thúc đẩy cuộc migration và những người chống lại nó đều đang hành xử hợp lý. Nhưng việc mắc kẹt trong tình huống migration nửa vời thì chẳng tốt cho ai cả: các team phải dành thời gian để hỗ trợ cả hệ thống cũ lẫn hệ thống mới, và những người dùng mới có thể phải dành thời gian để hiểu nên dùng cái nào, đặc biệt nếu cuộc migration bị đình trệ và có vẻ có nguy cơ bị hủy bỏ.

### Điều Hướng Cuộc Migration Dở Dang (Navigating the half-finished migration)

Cuộc migration nửa vời làm chậm lại tất cả những ai phải động chạm tới nó. Đây là chỗ mà một staff engineer có thể nhảy vào và tạo ra rất nhiều tác động. Dưới đây là một vài cách bạn có thể giúp đưa tất cả mọi người về tới vạch đích.

**Thấu hiểu và giải thích (Understand and explain)** Mạch chuyện của một cuộc migration có thể bị thất lạc, và đôi khi tôi nghe người ta đóng khung một cuộc migration thành "cái team hạ tầng đó chỉ muốn nghịch công nghệ mới thôi" trong khi thực tế lại là một nhu cầu kinh doanh hoặc tuân thủ (compliance) bất di bất dịch mà chính team hạ tầng đó cũng chẳng ưa gì. Tương tự, tôi đã nghe câu "cái team product đó chẳng quan tâm đến việc trả bớt nợ kỹ thuật (technical debt); họ chỉ muốn tạo ra tính năng mới," trong khi cái team được nhắc tới đã dành cả nửa quý để phản ứng với các cuộc migration khác và đang khao khát được bắt tay vào các mục tiêu của chính họ. Hãy thấu hiểu cả hai phía và giúp kể câu chuyện của cả hai bên. Hãy cho thấy tại sao công việc này quan trọng và cả tại sao nó khó. Hãy làm một cây cầu nối.

**Làm cho công việc dễ dàng hơn (Make the work easier)** Một lần nữa, chìa khóa để thuyết phục người khác làm một việc gì đó là khiến việc đó trở nên dễ làm. Nhìn chung, hãy nghiêng về phía để team đang thúc đẩy cuộc migration làm càng nhiều phần việc phụ trội càng tốt, thay vì trông cậy vào việc mọi team khác phải làm nhiều hơn. Nếu có bất kỳ bước nào bạn có thể tự động hóa, hãy tự động hóa nó. Nếu bạn có thể cụ thể hơn về chính xác những gì bạn muốn mỗi team làm — chẳng hạn những file nào bạn muốn họ chỉnh sửa — thì hãy bỏ thêm thời gian để cung cấp thông tin đó. Ngoài ra, hy vọng là điều này khỏi cần nói cũng hiểu, nhưng cách làm mới thì phải thực sự hoạt động được mà không bắt các team phải nhảy qua hàng đống vòng vướng víu.

Hãy cố biến cách làm mới thành mặc định (default). Hãy cập nhật mọi tài liệu, code, hoặc quy trình đang chỉ người ta về phía con đường cũ. Hãy xác định những người có thể đang cổ xúy cho cách làm cũ và nhờ họ giúp đỡ. Nếu bạn có được sự hỗ trợ từ tổ chức cho việc đó, hãy cân nhắc lập một allow-list (danh sách cho phép) gồm những người dùng hiện hữu, hoặc tạo ra một chút ma sát để làm cho cách làm cũ khó được áp dụng hơn. Một cách tiếp cận mà tôi từng thấy là cứ để cách làm cũ vẫn chạy ổn miễn là người dùng mới phải viết "i_know_this_is_unsupported" (tôi biết cái này không được hỗ trợ) hoặc đại loại thế như một phần trong cấu hình của họ.

Hãy cho thấy tiến độ của công việc. Tôi từng làm một dự án mà tôi cần khiến hàng trăm team thay đổi cấu hình của họ để sử dụng một endpoint khác. Khi tôi chia sẻ biểu đồ cho thấy bao nhiêu team đã làm xong và còn bao nhiêu team chưa làm, mọi người trở nên háo hức hơn trong việc làm phần của mình để kéo con số đó xuống. Có một cái gì đó trong não bộ chúng ta thực sự thích nhìn một biểu đồ hoàn thành hành trình của nó về số không![5]

Một số team sẽ thực sự quá bận để chuyển đổi, hoặc sẽ có một use case (trường hợp sử dụng) mà công cụ tự động hóa của bạn không hỗ trợ hoàn toàn. Cũng có thể có một số component mà không còn ai sở hữu nữa, nên không có team nào để cập nhật chúng. Bạn có thể pair (ghép cặp làm cùng) với team đó, hoặc làm thay đổi giúp họ không?

**Tìm kiếm sự hỗ trợ từ tổ chức (Get organizational support)** Cuộc migration sẽ dễ dàng hơn nếu bạn có thể cho thấy công việc này là một ưu tiên của tổ chức. Hệ quả tất yếu của điều này, dĩ nhiên, là công việc đó phải thực sự quan trọng. Nếu các team đang ngập đầu trong các thay đổi, thì tổ chức của bạn nên ưu tiên những thay đổi quan trọng nhất và hoàn thành đợt thay đổi đầu tiên trước khi bắt đầu đợt tiếp theo. Nếu bạn không thể thuyết phục được lãnh đạo của mình rằng cuộc migration của bạn nên được phản ánh trong các mục tiêu hàng quý hoặc danh sách các dự án quan trọng của tổ chức, thì có lẽ đó là một dấu hiệu cho thấy đây không phải là nơi bạn nên dành thời gian vào lúc này.

**Lập kế hoạch dự phòng (Make alternative plans)** Đến giai đoạn cuối của cuộc migration, bạn có thể sẽ cần một số giải pháp sáng tạo. Nếu bạn có một sự ủy quyền chính thức từ tổ chức (organizational mandate) mà các team vẫn không chịu chuyển đổi, liệu bạn có thể rút lại sự hỗ trợ cho cách làm cũ, hay thậm chí bắt đầu thêm ma sát dọc con đường ấy, chẳng hạn bằng cách cố tình làm nó chậm đi một cách giả tạo hoặc thậm chí thỉnh thoảng tắt nó đi từng đợt? Đừng làm việc này nếu không có sự hỗ trợ mạnh mẽ từ tổ chức (và đừng làm nó chút nào nếu nó sẽ làm hỏng mọi thứ cho khách hàng của bạn; hãy biết điều cho hợp lý). Nếu những team cuối cùng thực sự nhất quyết không chịu rời bỏ hệ thống cũ, liệu bạn có thể biến họ thành những người duy nhất hỗ trợ và sở hữu nó, để nó chạy như một component thuộc về chính service của họ không? Ai ra sau cùng nhớ tắt đèn nhé, các bạn.

> _**Giải thích:** Câu "Last out turns out the lights" (người ra cuối tắt đèn) là một thành ngữ kiểu trêu đùa của Mỹ, ý nói khi gần như mọi người đã rời đi và chỉ còn lại số ít cuối cùng — như khi đóng cửa văn phòng cuối ngày. Ở đây tác giả ngụ ý: nếu chỉ còn vài team bám hệ thống cũ, hãy để họ tự gánh trách nhiệm cho phần "đèn cuối cùng" đó._

[5] Cách này chỉ hiệu nghiệm nếu biểu đồ đang cho thấy có tiến độ: nếu thấy rõ là chẳng ai làm gì cả, nó có thể phản tác dụng. Nhưng khía cạnh xã hội của việc gây ảnh hưởng lên con người là một công cụ tuyệt vời đến vậy: "Ai cũng đang làm rồi, sao chúng ta lại chưa?"


## Bạn Bị Lạc Đường (You're Lost)

Hãy chuyển sang nhóm lý do thứ hai có thể khiến bạn gặp khó khăn trong việc tiến triển: bạn chỉ đơn giản là bị lạc. Không phải vì bạn đang bị chặn bởi bất cứ thứ gì mà bạn nhìn thấy được: bạn chỉ là không biết đường đi. Điều này có thể là vì bạn không biết bây giờ nên đi đâu, vì vấn đề quá khó, hoặc vì bạn không chắc liệu mình còn nhận được sự ủng hộ của tổ chức cho việc đang làm hay không. Bạn sẽ dùng những kỹ thuật khác nhau trong từng trường hợp.

### Bạn Không Biết Tất Cả Mọi Người Sẽ Đi Đâu (You Don't Know Where You're All Going)

Hãy hình dung 40 team cùng làm việc trên cùng một kiến trúc legacy (kiến trúc cũ kế thừa). Có một codebase (mã nguồn) khổng lồ duy nhất, một thập kỷ chất chứa những quyết định đáng tiếc, một mớ dữ liệu rối tung được sở hữu bởi tất cả mọi người cùng một lúc. Các team sợ refactor (tái cấu trúc) code hiện có, nên họ cứ gắn thêm các tính năng mới vào bên ngoài. Bạn được chỉ định làm người lãnh đạo chịu trách nhiệm khắc phục việc này và bạn có một team chuyên trách cho công việc đó. Có một mục tiêu của tổ chức là "hiện đại hóa kiến trúc." Cảm giác như bạn có một sự ủy thác rõ ràng để làm việc này! Vậy mà... lại có quá nhiều quyết định phải đưa ra. Có quá nhiều stakeholder (bên liên quan), một lượng comment khổng lồ trên mỗi tài liệu, quá nhiều tiếng nói trong mỗi cuộc họp. Đã vài tháng trôi qua và bạn chẳng có tiến triển thực sự nào.

Chuyện gì đang xảy ra vậy?

Chúng ta đã thấy điều này với kịch bản SockMatcher ở Chương 3: rất khó để giải quyết một vấn đề mà nửa công ty quan tâm một cách mãnh liệt! Ai cũng có ý kiến. Ai cũng chắc chắn rằng mình biết điều đúng đắn cần làm. Trong ví dụ này, gần như chắc chắn có một nhóm người ủng hộ việc tạo microservices. Một phe khác có thể muốn dùng feature flagging (gắn cờ tính năng) và fast rollback (khôi phục nhanh về phiên bản cũ) để việc thay đổi an toàn hơn. Phe thứ ba muốn chuyển sang event-driven architecture (kiến trúc hướng sự kiện). Phe thứ tư thì chẳng quan tâm chuyện gì xảy ra miễn là các vấn đề về tính toàn vẹn dữ liệu nền tảng được giải quyết. Đó mới chỉ là bốn trong số rất nhiều đề xuất hay ho.

Một nhóm lớn cùng đối mặt với một mớ hỗn độn chưa được định nghĩa rõ thì gần như chắc chắn sẽ mắc kẹt trong tình trạng analysis paralysis (tê liệt vì phân tích — bàn bạc, cân nhắc mãi mà không quyết định được). Mọi người đều đồng ý rằng cần phải làm điều gì đó, nhưng họ không thể thống nhất là làm cái gì. Bạn không thể lèo lái dự án này vì nó chỉ là một mớ ý tưởng: chẳng có dự án nào để mà lèo lái cả.

#### Chọn một đích đến (Choosing a destination)

Bạn không thể bắt đầu tìm đường tới đích đến cho đến khi bạn thật rõ ràng về cái đích đến đó là gì. Dưới đây là một số cách tiếp cận để chọn nó:

*Làm rõ vai trò (Clarify roles)* Với một nhóm lớn cỡ này, người lãnh đạo không thể chỉ là một tiếng nói trong phòng. Hãy rõ ràng về các vai trò ngay từ đầu. Hãy nói thẳng rằng bạn muốn nghe ý kiến của tất cả mọi người, nhưng bạn không nhắm tới sự đồng thuận hoàn toàn: cuối cùng bạn sẽ là người đưa ra quyết định về hướng đi nào sẽ được chọn. Nếu bạn cảm thấy mình không có đủ quyền để tự xưng là người ra quyết định, hãy nhờ project sponsor (người bảo trợ dự án) hoặc lãnh đạo tổ chức của bạn nói rõ rằng họ sẽ hậu thuẫn cho bạn. Nếu bạn không có kiểu hỗ trợ tổ chức đó, có thể bạn đang không được đặt vào vị thế để thành công.

*Chọn một chiến lược (Choose a strategy)* Trừ khi bạn biết mình đang đi đâu, bạn có rất ít cơ hội đến được đó. Hãy đặt ra một quy tắc rằng, cho đến khi tất cả mọi người thống nhất chính xác bạn đang giải quyết vấn đề gì, không ai được phép bàn về các chi tiết triển khai.⁶ Nếu có thể, hãy chọn một nhóm nhỏ để đào sâu vào các vấn đề và xây dựng một technical strategy (chiến lược kỹ thuật). Hãy nhấn mạnh rằng bất kỳ chiến lược nào, theo định nghĩa, đều phải đánh đổi (trade-off), và rằng nó không thể làm hài lòng tất cả mọi người. Bạn sẽ chọn ra một vài thách thức, và để lại những vấn đề thực sự khác chưa giải quyết vào lúc này. Chương 3 có nhiều hơn về cách viết một chiến lược: hãy đặt ra kỳ vọng rằng đó sẽ không phải là một hành trình ngắn ngủi hay dễ chịu.

*Chọn một vấn đề (Choose a problem)* Nếu bạn được giao những kỹ sư đang nóng lòng muốn bắt tay vào code để phục vụ mục tiêu, thì việc nói rằng bạn cần dành thời gian cho chiến lược trước có thể gây bực bội (và không được lòng về mặt chính trị). Nếu bạn thực sự không có thời gian để đánh giá tất cả các thách thức hiện có và xếp hạng công việc theo mức độ quan trọng, hãy chọn một thứ gì đó, bất kỳ vấn đề có thật nào. Hãy đặt ra kỳ vọng rằng bạn sẽ không cho phép nhóm bị xao nhãng bởi những vấn đề (rất có thật) khác, nhưng bạn hoàn toàn có ý định quay lại với chúng sau khi giải quyết xong cái đầu tiên. Một lần nữa, sai còn hơn mơ hồ: bất kỳ hướng đi có chủ đích nào cũng có lẽ sẽ tốt hơn là cứ đóng băng trong sự lưỡng lự.

*Chọn một stakeholder (Choose a stakeholder)* Một cách để bạn chọn một vấn đề cần giải quyết là chọn một stakeholder để làm họ hài lòng. Thay vì giải quyết "cái datastore (kho dữ liệu) dùng chung này tệ quá và chúng ta cần phải xem xét lại toàn bộ kiến trúc của mình!", liệu bạn có thể giải quyết "một team muốn dời dữ liệu của họ sang chỗ khác" không? Hãy định hướng lại dự án xoay quanh việc giao một thứ gì đó cho một ai đó. Hãy nhắm tới việc giải quyết theo kiểu "lát cắt dọc" (vertical slices): đầu tiên bạn giúp một stakeholder hoàn thành một việc gì đó, rồi đến một stakeholder khác. Việc tiến triển theo một hướng nào đó có thể giúp phá vỡ thế bế tắc và làm rõ các bước tiếp theo. Một khi bạn đã cho thấy được vài kết quả, hãy cân nhắc quay lại với ý tưởng xây dựng một chiến lược và có một mục tiêu tổng thể.

> _**Giải thích:** "Vertical slice" (lát cắt dọc) là cách làm sản phẩm theo từng mảnh hoàn chỉnh, đi xuyên suốt từ đầu đến cuối, thay vì làm xong toàn bộ một tầng rồi mới sang tầng khác. Ví dụ: thay vì chờ dời xong dữ liệu của cả 40 team rồi mới có kết quả gì, bạn dời gọn dữ liệu của một team trước — team đó dùng được ngay, bạn có "chiến thắng" thực tế để khoe, và mọi người thấy dự án thực sự đang chạy chứ không chỉ là bàn bạc.

---

⁶ Cách này sẽ không bao giờ hoạt động hoàn toàn, nhưng cứ tiếp tục cố gắng. Bạn càng giữ được mọi người ra khỏi những chi tiết vụn vặt, bạn càng có nhiều cơ hội thành công.

### Bạn Không Biết Làm Sao Để Đến Được Đó (You Don't Know How to Get There)

Sẽ thế nào nếu bạn biết chính xác mình đang đi đâu? Đích đến đã được hiểu rõ và không có blocker (vật cản) nào trên đường đi của bạn, nhưng bạn vẫn không tới được đó. Bạn không chắc làm thế nào để giải quyết vấn đề tiếp theo đang ở trước mắt, hoặc dự án quá đồ sộ và bạn thậm chí còn không chắc mình nên giải quyết vấn đề nào tiếp theo. Tôi đã nhắc ở chương trước rằng hội chứng kẻ mạo danh (imposter syndrome) có thể trở thành lời tiên tri tự ứng nghiệm như thế nào: nếu bạn thấy công việc khó khăn, điều đó có thể trở thành một vòng luẩn quẩn khiến bạn càng ít có khả năng đương đầu với nó hơn. Có thể bạn đang né tránh việc nghĩ về nó, nhưng bạn càng phớt lờ dự án lâu bao nhiêu, cảm giác càng tồi tệ bấy nhiêu.

Chuyện gì đang xảy ra vậy?

Đơn giản là dự án khó! Có thể là vì có một lượng chủ đề khổng lồ cần phải theo dõi và bạn cảm thấy hoàn toàn quá sức mình, đặc biệt là khi có chuyện gì đó đang trục trặc. Hoặc, có một nhiệm vụ bất khả thi, một thách thức kỹ thuật hay một rào cản tổ chức, và bạn chỉ là không biết làm sao để vượt qua nó. Nếu bạn chưa từng gặp kiểu vấn đề này trước đây, có thể bạn sẽ mất thời gian để thậm chí nhận ra chuyện gì đang xảy ra, và mất nhiều thời gian hơn để tìm ra giải pháp.

#### Tìm đường (Finding the way)

Con đường phía trước thì chưa biết nhưng không phải là không thể biết được! Dưới đây là một số kỹ thuật để bắt đầu tìm đường:

*Diễn đạt vấn đề thành lời (Articulate the problem)* Hãy chắc chắn rằng bạn có một phát biểu rõ ràng, gãy gọn về điều bạn đang cố gắng làm. Nếu bạn đang chật vật để diễn đạt nó, hãy thử viết nó ra hoặc giải thích nó thành tiếng cho chính mình nghe. Hãy để ý những chỗ mà bạn có thể nói chính xác hơn về việc bạn đang nhắc đến ai hoặc cái gì, hay điều gì đang diễn ra so với điều lẽ ra nên diễn ra. Hãy tinh chỉnh sự hiểu biết của bạn bằng cách bàn bạc về vấn đề với bất kỳ ai sẵn lòng thảo luận nó với bạn.

*Xem lại các giả định của bạn (Revisit your assumptions)* Có khả năng nào là bạn đã ngầm giả định sẵn một giải pháp cụ thể và đang chật vật giải quyết vấn đề chỉ trong bối cảnh đó không?⁷ Có phải bạn đang tìm một giải pháp tốt hơn trên mọi phương diện, trong khi việc đánh đổi vốn có thể chấp nhận được? Có phải bạn đang gạt bỏ một số giải pháp vì chúng có vẻ "quá dễ"? Việc giải thích thành tiếng lý do tại sao bạn nghĩ vấn đề không thể giải quyết được có thể giúp bạn phát hiện ra một số ràng buộc có thể dịch chuyển mà trước đó bạn chưa nhận ra.

*Cho nó thời gian (Give it time)* Bạn đã bao giờ bị chặn bởi một vấn đề code hay cấu hình mà bạn cứ mãi không phá được, rồi sáng hôm sau lại giải quyết được ngay tức thì chưa? Giấc ngủ thật tuyệt vời. Những kỳ nghỉ cũng có thể làm điều tương tự. Tôi nhận thấy rằng nếu tôi rời xa một vấn đề vài ngày, tôi gần như luôn quay lại với những ý tưởng tốt hơn, kể cả khi trong khoảng thời gian đó tôi không hề nghĩ về nó.

*Tăng dung lượng của bạn (Increase your capacity)* Cố gắng giải quyết một vấn đề trong những khoảng trống bé tí giữa các cuộc họp sẽ giới hạn những ý tưởng mà bạn có thể nghĩ ra. Hãy sắp xếp cho mình một khoảng thời gian chuyên dụng để thực sự gỡ rối tình huống trong đầu: có thể mất vài giờ chỉ để dọn sạch tạp niệm của bất cứ thứ gì khác mà bạn đang nghĩ tới. Hãy nhắm tới việc mang bộ não tốt nhất của bạn vào cuộc họp đó với chính mình: với tôi, điều đó có nghĩa là ngủ đủ giấc, ăn đồ ăn không nặng bụng, uống nhiều nước, và một căn phòng có ánh sáng và không khí tốt. Bạn hiểu rõ bộ não của mình: hãy làm bất cứ điều gì khiến bạn thông minh.

*Tìm kiếm prior art (Look for prior art)* Liệu bạn có thực sự là người đầu tiên từng giải quyết một vấn đề kiểu này không? Hãy tìm xem những người khác đã làm gì, cả bên trong lẫn bên ngoài công ty. Đừng quên rằng bạn có thể học hỏi từ các lĩnh vực khác ngoài phần mềm: những ngành như hàng không, kỹ thuật dân dụng, hay y học thường có những giải pháp được nghĩ kỹ càng cho những vấn đề mà dân công nghệ chúng ta cứ tưởng mình là người đầu tiên khám phá ra!

> _**Giải thích:** "Prior art" là một thuật ngữ vốn xuất phát từ lĩnh vực bằng sáng chế, nghĩa là "những thứ đã có người làm/công bố trước đây." Ở đây tác giả dùng nó với nghĩa rộng: trước khi tự mày mò sáng tạo lại từ đầu, hãy đi tra cứu xem ai đã từng giải bài toán tương tự và họ giải ra sao.

*Học hỏi từ người khác (Learn from other people)* Việc bàn bạc về vấn đề với một project sponsor hoặc stakeholder đôi khi có thể cho bạn đủ ngữ cảnh hoặc ý tưởng bổ sung để tìm ra các bước tiếp theo của mình. Bạn cũng có thể học hỏi từ những người bên ngoài công ty của mình. Hầu hết các lĩnh vực kỹ thuật đều có những cộng đồng internet sôi nổi. Hãy xem có một nơi nào đó mà các chuyên gia về chủ đề này hay lui tới không, và dành thời gian ở đó để hấp thụ cách họ tư duy cũng như những từ khóa và giải pháp mà họ nhắc đến mà bạn chưa biết.

*Thử một góc nhìn khác (Try a different angle)* Hãy khơi nguồn các giải pháp sáng tạo bằng cách nhìn từ một góc độ khác. Nếu bạn đang cố giải quyết một vấn đề kỹ thuật, hãy nghĩ tới các giải pháp về mặt tổ chức. Nếu đó là một vấn đề tổ chức, hãy tưởng tượng bạn sẽ tiếp cận việc giải quyết nó bằng code như thế nào. Sẽ ra sao nếu bạn phải thuê ngoài (outsource) nó: bạn sẽ trả tiền cho ai để giải quyết vấn đề này và họ sẽ làm gì? (Liệu đó có thể là một lựa chọn không?) Nếu không có bạn, công việc này sẽ được giao lại cho ai và họ sẽ tiếp cận nó như thế nào?

*Bắt đầu nhỏ hơn (Start smaller)* Nếu bạn bị ngợp với cả đống nhiệm vụ và không rõ cái nào phải làm trước, hãy thử giải quyết một phần nhỏ duy nhất và xem liệu bạn có thể cảm nhận được cảm giác tiến triển và làm cho phần công việc còn lại có vẻ khả thi hơn không. Một góc nhìn khác là hãy tự hỏi liệu bạn có thực sự cần giải quyết vấn đề một cách hoàn hảo không. Liệu một giải pháp chắp vá (hacky) có đủ tốt cho lúc này không? Hay bạn có thể bắt đầu với một giải pháp tồi tệ rồi lặp đi lặp lại để cải tiến, sao cho bạn không phải bắt đầu với một trang giấy trắng?

*Nhờ giúp đỡ (Ask for help)* Dù cảm giác như kỹ năng của bạn là thứ duy nhất chắn giữa thành công và thất bại, bạn không hề đơn độc. Hãy nhờ giúp đỡ từ đồng nghiệp, mentor, hoặc các chuyên gia tại chỗ. Nếu bạn là kiểu người ghét phải nhờ vả, hãy nhớ rằng bằng cách học hỏi từ kinh nghiệm của người khác, bạn đang phân bổ đều (amortize) khoảng thời gian mà họ đã phải bỏ ra để học chính điều đó: thật kém hiệu quả nếu cả hai bên đều phải tự mày mò ra giải pháp từ những nguyên lý cơ bản.

> _**Giải thích:** "Amortize" (phân bổ đều) là một thuật ngữ vốn từ kế toán/tài chính: dàn trải một chi phí lớn ra theo thời gian. Ý tác giả: chi phí "học cái này" đã có người trả rồi; khi bạn hỏi và tái sử dụng kiến thức đó, bạn đang chia sẻ lại khoản đầu tư công sức ấy thay vì bắt cả công ty phải trả hai lần cho cùng một bài học.

### Bạn Không Biết Mình Đang Đứng Ở Đâu (You Don't Know Where You Stand)

Đây là dạng cuối cùng của việc bị lạc, và theo một số khía cạnh, nó là dạng đáng sợ nhất: bạn không biết liệu công việc của mình còn cần thiết hay không. Một lời nhận xét bạn nghe được tại cuộc họp toàn công ty (all-hands) gần nhất có thể khiến bạn lo lắng rằng một sáng kiến mới sẽ làm trật bánh sáng kiến của bạn. Có thể bạn đã để ý thấy manager hoặc project sponsor của mình ít hỏi han tiến độ hơn, và có vẻ ít quan tâm đến kết quả của bạn hơn. Hoặc có một thông báo của công ty liệt kê tất cả các dự án quan trọng — và dự án của bạn lại không có trong đó. Ôi trời. Một số người bạn đang làm việc cùng có vẻ thờ ơ: họ nói về dự án của bạn theo kiểu "nếu" nhiều hơn là "khi nào", và họ đang ưu tiên những công việc khác. Liệu họ có nghe được điều gì đó mà bạn chưa nghe không? Dự án có còn được tiến hành không? Chẳng ai nói cho bạn biết điều gì cả. Bạn có còn là người phụ trách không?

---

⁷ Như Leslie Lamport đã cảnh báo, bạn nên "đặc tả chính xác vấn đề cần giải quyết một cách độc lập với phương pháp được dùng trong giải pháp." Ông viết: "Đây có thể là một nhiệm vụ khó khăn và khai sáng một cách đáng ngạc nhiên. Đã nhiều lần nó dẫn tôi đến chỗ phát hiện ra rằng một thuật toán 'đúng đắn' thực ra lại không hề hoàn thành được điều mà tôi muốn nó làm."


Chuyện gì đang xảy ra?

Những thay đổi về tổ chức, thay đổi về lãnh đạo, và thay đổi về ưu tiên của công ty đều có thể ảnh hưởng đến sự hào hứng dành cho dự án của bạn. Nếu bạn có một VP hoặc director mới, họ có thể không cho rằng vấn đề bạn đang giải quyết là quan trọng, hoặc, đôi khi còn tệ hơn, họ có thể cho rằng nó quan trọng đến mức họ tự giải quyết nó với một scope (phạm vi) lớn hơn nhiều so với những gì bạn đã đảm nhận và với một lead (người dẫn dắt) khác. Dự án của bạn thật sự có nguy cơ bị khai tử, mà chẳng ai nghĩ đến việc báo cho bạn biết. Sự thiếu giao tiếp này đặc biệt hay xảy ra nếu vị trí lãnh đạo của bạn là một vị trí không theo lối thông thường — ví dụ, nếu bạn ở trong một tổ chức nằm kế bên tổ chức đang làm phần lớn công việc, hoặc nếu bạn đang dẫn dắt những người senior (kỳ cựu) hơn chính bạn. Bạn rất dễ bị lãng quên khi ưu tiên thay đổi, hoặc bị bỏ ra ngoài những cuộc họp nơi các quyết định đang được đưa ra.

Hoặc cũng có thể chẳng phải vì lý do nào như thế cả! Dự án của bạn có thể đang diễn ra tốt đẹp đến mức bạn chỉ đơn giản là nhận được ít sự chú ý hơn từ phía lãnh đạo. Khi có những đám cháy ở nơi khác, không ai đi kiểm tra một dự án đang chạy êm ru. Sự im lặng có thể có nghĩa là "cứ tiếp tục làm những gì bạn đang làm."

## Trở Lại Mặt Đất Vững Chắc (Getting back on solid ground)

Tiếp tục đi trên cùng một con đường mà không biết mình đang đứng ở đâu chỉ là công thức dẫn đến căng thẳng, và bạn có thể đang lãng phí thời gian của mình. Dưới đây là một số việc bạn có thể làm:

**Làm rõ sự hỗ trợ của tổ chức (Clarify organizational support)** Hãy chuẩn bị tinh thần cho khả năng rằng bạn có thể sẽ không thích các câu trả lời, và đi tìm hiểu xem chuyện gì đang xảy ra. Nói chuyện với manager hoặc sponsor (người bảo trợ) của dự án, giải thích những gì bạn đã nghe được, và hỏi xem dự án của bạn có được dự định tiếp tục hay không.

**Làm rõ các vai trò (Clarify roles)** Nếu bạn là lead nhưng lại thấy mình ngần ngại nhận lấy chức danh đó, hoặc nếu bạn không chắc mình được phép làm những gì, thì bạn cần chính thức hóa các vai trò. Ma trận RACI mà tôi đã mô tả ở Chương 5 có thể là một công cụ hữu ích ở đây, và tài liệu mô tả vai trò (role description document) ở Chương 1 cũng vậy. À mà tiện đây, nếu bạn đang cố gắng điều hành một dự án với một chức danh kiểu như "lead không chính thức," thì đó chính là lời mời gọi đến thất bại — nếu bạn là lead mà không ai khác biết bạn là lead, thì bạn không phải là lead.

**Hãy hỏi xin những gì bạn cần (Ask for what you need)** Nếu bạn đang thiếu thẩm quyền, sự công nhận chính thức, hoặc tầm ảnh hưởng để làm công việc, thì ai có thể giúp bạn tìm ra những thứ đó? Việc muốn có một chút sự trấn an rằng dự án của bạn vẫn còn quan trọng là điều tự nhiên. Việc đề nghị được nhắc đến dự án trong một cuộc họp all-hands (họp toàn thể) hoặc đề nghị đưa nó vào danh sách mục tiêu của tổ chức là hoàn toàn ổn. Bạn có thể sẽ không nhận được điều mình muốn, nhưng chắc chắn bạn sẽ không có nó nếu bạn không hỏi xin.

**Nạp lại năng lượng (Refuel)** Làm việc với một thứ mà dường như không ai khác quan tâm là điều khiến người ta nản lòng. Nếu bạn và team đang cảm thấy cạn năng lượng, có thể bạn cần phải chủ động xây dựng lại nguồn năng lượng đó. Nạp lại năng lượng có thể có nghĩa là đặt ra những deadline mới, xây dựng một bản program charter (điều lệ chương trình) mới, hoặc tổ chức một buổi kickoff (khởi động) hay off-site (họp ngoài văn phòng) mới: việc tái khởi động với câu "Chào mừng đến với Giai đoạn 2 của dự án" sao đó lại có tính tạo động lực hơn câu "Hãy cứ tiếp tục làm những gì chúng ta vẫn đang làm, nhưng tôi thề lần này sẽ khác." Nếu bạn có thể bổ sung thêm một hai thành viên mới đang hừng hực khí thế, thì sự hào hứng của họ có thể đủ để khiến cả team chuyển động trở lại.

## Bạn Đã Đến Nơi… Một Nơi Nào Đó? (You Have Arrived…Somewhere?)

Có một lý do thứ ba khiến các dự án dừng lại: team nghĩ rằng dự án đã đến đích… nhưng không hiểu sao vấn đề lại vẫn chưa được giải quyết.

Tôi đã thấy nhiều dự án kết thúc giống như Hình 6-5: chỉ thiếu một chút nữa là đến được mục tiêu. Tất cả các đầu việc trong kế hoạch dự án đều đã hoàn thành, các thành viên trong team đã nhận được lời khen ngợi và chuyển sang làm những việc khác, ấy thế mà khách hàng vẫn chưa hài lòng.

_(Hình 6-5: Team tuyên bố chiến thắng rồi ra về — nhưng có một kho báu khác, tốt hơn, mà họ chưa bao giờ chạm tới được.)_

Trong phần này, chúng ta sẽ xem xét ba cách mà bạn có thể tuyên bố chiến thắng nhưng thực ra lại chưa đến được đích: chỉ làm những phần công việc đã được định nghĩa rõ ràng, tạo ra những giải pháp mà bạn không nói cho người dùng của mình biết, và cho ra mắt một thứ gì đó nhanh nhẩu nhưng cẩu thả. Hãy cảnh giác với những trạng thái kết thúc này!

### Nhưng Code Đã Hoàn Tất Rồi Mà! (BUT IT'S CODE COMPLETE!)

Tôi cảm thấy như mình đã có cuộc trò chuyện này cả trăm lần trong sự nghiệp:

"Tôi rất hào hứng với tính năng foo mới. Khi nào thì nó sẽ có sẵn để dùng?"

"Ồ, nó xong rồi mà!"

"Tuyệt vời! Tôi bắt đầu sử dụng nó như thế nào?"

"Ờ thì…"

Cái "Ờ thì…" đó lúc nào cũng được nối tiếp bởi những lý do giải thích vì sao hôm nay tôi chưa thể dùng được. Foo vẫn còn credential (thông tin đăng nhập) bị hardcode (gắn cứng trong code); nó mới chỉ đang chạy trên staging chứ chưa chạy trên production; một trong các PR vẫn còn đang chờ review. Nhưng nó xong rồi mà, người kia sẽ một mực khẳng định. Chỉ là chưa dùng được thôi.

> _**Giải thích:** "Code complete" là một thuật ngữ trong ngành phần mềm chỉ trạng thái code đã được viết xong hết. Nhưng "viết xong code" rất khác với "người dùng dùng được". Giống như một nhà hàng nói "món ăn đã nấu xong" nhưng nó vẫn đang nằm trong bếp, chưa được nêm nếm lần cuối, chưa dọn ra bàn — với thực khách thì coi như chưa có món nào cả._

#### Chuyện gì đang xảy ra?

Các kỹ sư phần mềm thường nghĩ công việc của mình là viết phần mềm. Khi lập kế hoạch cho dự án, chúng ta thường chỉ liệt kê những phần công việc liên quan đến việc viết code. Nhưng còn rất nhiều thứ khác cần phải xảy ra để cho phép người dùng tiếp cận được với code đó: deploy (triển khai) và monitor (giám sát) nó, xin được các phê duyệt để launch (ra mắt), cập nhật tài liệu, làm cho nó chạy được thật sự. Việc phần mềm đã sẵn sàng thôi là chưa đủ.

Heidi Waterhouse, một developer advocate (người đại diện/quảng bá cho lập trình viên) của LaunchDarkly, có lần đã khiến tôi sửng sốt với nhận xét rằng "không ai muốn dùng phần mềm cả. Họ muốn bắt được một con Pokémon." Một người dùng muốn chơi một trò chơi điện tử thì chẳng quan tâm code được viết bằng ngôn ngữ gì hay bạn đã giải quyết những thách thức thuật toán thú vị nào. Hoặc là họ bắt được Pokémon, hoặc là không. Nếu không bắt được, thì phần mềm có cũng như không.

> _**Giải thích:** Pokémon Go là một trò chơi điện thoại nổi tiếng nơi người chơi đi ngoài đời thực để "bắt" các con Pokémon ảo. Ý của Heidi Waterhouse: người dùng cuối không quan tâm đến phần kỹ thuật bên trong, họ chỉ quan tâm đến việc đạt được điều họ muốn. Phần mềm chỉ là phương tiện; "bắt được Pokémon" mới là mục tiêu._

#### Đảm bảo rằng người dùng có thể bắt được một con Pokémon (Making sure the user can catch a Pokémon)

Với tư cách là lead của dự án, bạn có thể ngăn không cho công việc bị lọt qua kẽ hở bằng cách nhìn vào bức tranh toàn cảnh của dự án, chứ không chỉ nhìn vào việc những đầu việc nào đã được hoàn thành. Dưới đây là một số kỹ thuật bạn có thể sử dụng:

**Định nghĩa thế nào là "xong" (Define "done")** Trước khi bắt đầu công việc, hãy thống nhất với nhau xem trạng thái kết thúc sẽ trông như thế nào. Agile Alliance đề xuất việc thiết lập một định nghĩa về sự hoàn thành (definition of done), tức là những tiêu chí phải được thỏa mãn trước khi bất kỳ user story hay tính năng nào có thể được tuyên bố là đã xong.[^8] Định nghĩa này có thể bao gồm một checklist chung cho mọi thay đổi — ví dụ, tôi thường thấy các PR template (mẫu PR) có một mục để giải thích thay đổi đã được test (kiểm thử) như thế nào — cũng như một tập tiêu chí cụ thể cho từng dự án riêng lẻ. Tương tự, user acceptance testing (kiểm thử nghiệm thu của người dùng) cho phép những người dùng dự kiến của một tính năng mới thử nghiệm các tác vụ mà họ sẽ muốn làm với nó và xác nhận rằng những tính năng đó đang hoạt động tốt. Ngay cả phần mềm dùng nội bộ cũng có thể có user acceptance test. Cho đến khi nào những bài kiểm thử đó được hoàn thành và người dùng tuyên bố rằng họ hài lòng, thì chưa ai được phép tuyên bố là dự án đã xong.

**Hãy là người dùng của chính mình (Be your own user)** Liệu bạn có thể thường xuyên sử dụng chính thứ mà bạn đang xây dựng hay không? Tất nhiên, điều này không phải lúc nào cũng áp dụng được, nhưng nếu có cách nào để bạn được trải nghiệm giống như khách hàng của mình, hãy dành thời gian làm việc đó. Việc này đôi khi được gọi là eating your own dog food (ăn chính thức ăn cho chó của mình) hay "dogfooding."

> _**Giải thích:** "Dogfooding" (ăn chính thức ăn cho chó của mình) là một thành ngữ trong ngành phần mềm, ý nói công ty hãy tự dùng chính sản phẩm mà mình làm ra. Gốc của thành ngữ này là chuyện một CEO hãng thức ăn cho chó được cho là đã ăn thử sản phẩm của chính công ty mình trong cuộc họp cổ đông để chứng minh chất lượng. Trong phần mềm, "dogfooding" giúp đội ngũ tự phát hiện ra những vấn đề mà người dùng thật sẽ gặp phải._

**Hãy ăn mừng việc đáp xuống đất, chứ không phải việc cất cánh (Celebrate landings, not launches)** Hãy ăn mừng việc giao được sản phẩm đến tay người dùng, thay vì ăn mừng những cột mốc mà chỉ các team nội bộ mới nhìn thấy. Bạn chưa được phép ăn mừng cho đến khi người dùng đang vui vẻ sử dụng hệ thống của bạn. Nếu bạn đang thực hiện một migration (di trú/chuyển đổi), hãy ăn mừng việc thứ cũ đã được tắt đi, chứ không phải việc thứ mới đã được launch.

### Nó Đã Xong Nhưng Không Ai Dùng (IT'S DONE BUT NOBODY IS USING IT)

Bạn đã bao giờ thấy một platform team (đội nền tảng) hay infrastructure team (đội hạ tầng) bỏ ra hàng tháng trời để tạo ra một giải pháp tuyệt đẹp cho một vấn đề phổ biến, cho ra mắt nó, ăn mừng, rồi sau đó bực bội vì dường như chẳng ai muốn dùng nó chưa? Họ tin chắc rằng nó tốt hơn: nó thật sự cải thiện cuộc sống của người dùng. Nhưng các team thì vẫn cứ làm mọi thứ theo cách cũ, đầy khó khăn.

[^8]: Họ cũng phân biệt giữa "done" (xong) và "done-done" (xong hẳn), và ghi công cho một bài viết năm 2002 của tác giả kiêm agile coach Bill Wake, trong đó ông đặt ra câu hỏi đầy bí ẩn rằng: "Liệu 'xong' có thật sự nghĩa là 'xong' không?"


#### Chuyện gì đang xảy ra?

Cả team không suy nghĩ vượt ra ngoài phần việc kỹ thuật. Đáng tiếc là các giải pháp nội bộ thường được "tiếp thị" theo kiểu thế này: chúng ta tạo ra một thứ hữu ích nào đó. Chúng ta đặt cho nó một cái tên dễ thương. Chúng ta (có lẽ) viết một tài liệu giải thích cách dùng nó. Rồi chúng ta dừng lại.

Cái thứ chúng ta tạo ra có lẽ có những người dùng tiềm năng sẽ rất thích nó, nhưng họ không có cách nào để biết nó tồn tại; nếu họ tình cờ bắt gặp nó, cái tên cũng chẳng gợi ý gì về việc nó làm gì. Các từ khóa tìm kiếm thông dụng cho vấn đề đó không hề dẫn tới giải pháp này. Tôi gọi đây là những dự án "Coi chừng Báo" (Beware of the Leopard), lấy từ một trong những đoạn yêu thích của tôi trong cuốn sách kinh điển The Hitchhiker's Guide to the Galaxy (Pan Books) của Douglas Adams.

> "Nhưng các bản kế hoạch vốn đã được trưng bày mà…"
>
> "Trưng bày à? Cuối cùng tôi phải xuống tận tầng hầm mới tìm thấy chúng."
>
> "Đó chính là phòng trưng bày đấy."
>
> "Với một cái đèn pin."
>
> "À, ờ thì, đèn chắc đã hỏng rồi."
>
> "Cầu thang cũng hỏng luôn."
>
> "Nhưng này, anh đã tìm thấy cái thông báo đấy thôi, đúng không?"
>
> "Đúng," Arthur nói, "đúng là tôi tìm thấy thật. Nó được trưng bày dưới đáy một cái tủ hồ sơ bị khóa, nhét trong một nhà vệ sinh bỏ hoang, với tấm biển trên cửa ghi 'Coi chừng báo'."

> _**Giải thích:** Đây là trích đoạn hài hước trong tiểu thuyết khoa học viễn tưởng nổi tiếng The Hitchhiker's Guide to the Galaxy. Nhân vật được bảo rằng kế hoạch phá nhà mình "đã được công khai trưng bày", nhưng thực ra nó bị giấu ở nơi không ai có thể tìm thấy. Ý tác giả: nói rằng thông tin "đã có sẵn" trong khi nó được cất ở chỗ không ai tìm ra thì cũng vô dụng như không có. Tương tự, một tài liệu hướng dẫn nằm sâu trong wiki nội bộ mà không ai biết đường tới thì coi như không tồn tại._

Cứ như thể những người tạo ra giải pháp đang cố tình giấu nó đi vậy! Thông tin vốn tồn tại — ai đó đã được đánh dấu cột mốc "đã viết tài liệu" thành màu xanh — nhưng nó sẽ chẳng bao giờ được tìm thấy bởi bất kỳ ai không biết chính xác mình đang tìm gì.

### Bán nó đi (Selling it)

Michael R. Bernstein có một phép so sánh tuyệt vời về việc tạo ra giải pháp rồi chẳng tiếp thị nó tí nào. Ông nói nó giống như một người nông dân gieo hạt, tưới nước, làm cỏ, và trồng nên một vụ mùa, rồi cứ thế bỏ mặc nó ngoài đồng. Bạn cần phải thu hoạch những gì mình đã trồng, mang nó đến cho mọi người, và cho họ thấy vì sao họ lại muốn nó. Phần mềm tốt nhất thế giới cũng chẳng có ý nghĩa gì nếu người dùng không biết nó tồn tại hoặc không tin rằng nó đáng để họ bỏ thời gian. Bạn cần phải làm marketing (tiếp thị).

**Hãy nói cho mọi người biết.** Bạn không chỉ cần nói cho mọi người biết rằng giải pháp tồn tại: bạn cần phải liên tục nói cho họ biết. Rất nhiều migration cứ mãi kẹt lại ở giai đoạn nửa vời chỉ vì các kỹ sư cho rằng người dùng rồi sẽ tự tìm đến phần mềm. Hãy giúp họ tìm ra nó. Gửi email, tổ chức các buổi giới thiệu lưu động (road show), giành lấy một suất trình bày trong buổi engineering all-hands (họp toàn bộ phận kỹ thuật). Hãy cung cấp dịch vụ tận tình kiểu "găng tay trắng" (white-glove service) cho những khách hàng cụ thể có khả năng sẽ ủng hộ bạn về sau. Nếu bạn ở trong một văn phòng chung, hãy cân nhắc dán poster! Thu thập lời chứng thực (testimonial). Hãy hiểu xem điều gì có thể khiến ai đó dè dặt, hoặc thiếu hào hứng, và đảm bảo rằng phần marketing của bạn cho thấy bạn đã suy nghĩ về (và hy vọng là đã khắc phục) những vấn đề đó. Hãy kiên trì và tiếp tục nói cho mọi người biết cho đến khi họ bắt đầu tự nói cho nhau nghe.

> _**Giải thích:** "White-glove service" (dịch vụ găng tay trắng) là cách nói chỉ kiểu phục vụ tận tâm, chăm chút từng chi tiết, đích thân cầm tay chỉ việc cho khách hàng — như nhân viên đeo găng tay trắng phục vụ trong khách sạn cao cấp. Trong bối cảnh này, nghĩa là bạn đích thân hỗ trợ một vài người dùng quan trọng từ A đến Z để họ trở thành "đại sứ" lan tỏa giải pháp cho người khác._

**Hãy làm cho nó dễ được tìm thấy.** Dù bạn tạo ra cái gì, hãy làm cho nó dễ tìm. Điều này nghĩa là đặt liên kết tới nó ở bất cứ nơi nào mà những người dùng mục tiêu có khả năng sẽ tìm đến. Nếu bạn có nhiều nền tảng tài liệu, hãy đảm bảo rằng một lượt tìm kiếm trên bất kỳ nền tảng nào trong số đó cũng sẽ dẫn tới đúng chỗ. Nếu công ty bạn dùng dịch vụ shortlink (đường dẫn rút gọn), hãy thiết lập liên kết cho tất cả các tên gọi có khả năng, bao gồm cả những lỗi chính tả và bất kỳ cách viết có dấu gạch nối nào mà mọi người có thể đoán tới.[^9]

## Nó Được Xây Trên Một Nền Móng Lung Lay (IT'S BUILT ON A SHAKY FOUNDATION)

Kiểu "đã xong nhưng thật ra chưa xong" cuối cùng mà tôi sắp bàn tới là một kiểu có thể gây ra rất nhiều xung đột. Đó là khi một bản prototype (nguyên mẫu) hoặc một minimum viable product (sản phẩm khả dụng tối thiểu, viết tắt MVP) đã được đưa vào production và người dùng có thể dùng nó khá ổn, nhưng ai cũng biết rằng nó được chắp vá vội vàng. Người dùng có thể bắt được một con Pokémon, và thế là công việc xong: đến lúc chuyển sang thứ tiếp theo rồi, các product manager nói vậy! Nhưng các kỹ sư thì biết rằng hạ tầng (infrastructure) sẽ không scale nổi, các interface không thể tái sử dụng, hoặc cả team đang đẩy một đống technical debt (nợ kỹ thuật) kinh khủng sang tương lai.

> _**Giải thích:** "Bắt được một con Pokémon" ám chỉ trò chơi Pokémon GO — tính năng cốt lõi (bắt Pokémon) chạy được là đủ để coi như "ra mắt thành công" dưới góc nhìn sản phẩm, dù phần kỹ thuật bên dưới còn ngổn ngang. Đây là ví dụ cho việc tính năng "trông thì đã hoạt động" nhưng nền tảng kỹ thuật thì chưa vững._

#### Chuyện gì đang xảy ra?

Có thể có những lý do chính đáng để ship (xuất xưởng) một thứ gì đó càng rẻ và càng nhanh càng tốt. Khi có một thị trường cạnh tranh — hoặc khi có rủi ro rằng chẳng có thị trường nào cả — thì việc đưa được một thứ gì đó ra mắt thường quan trọng hơn việc thứ đó phải thật vững chắc. Nhưng khi cả team đã chuyển sang việc khác, cái giải pháp rẻ tiền đó vẫn cứ nằm nguyên ở đó. Phần code có thể chưa được kiểm thử — hoặc không thể kiểm thử được. Tính năng đó có thể là một chiêu chắp vá kiến trúc (architectural hack) mà từ giờ mọi người khác đều phải tìm cách lách qua.

Tôi từng làm việc trong một data center (trung tâm dữ liệu) cách đây đã lâu, và một điều tôi học được ở đó là: chẳng có thứ gì gọi là giải pháp tạm thời cả. Nếu ai đó kéo một sợi cáp từ rack (giá đỡ máy chủ) này sang rack khác mà không buộc gọn gàng và dán nhãn, nó sẽ cứ nằm đó cho tới khi máy chủ bị tháo bỏ. Điều tương tự cũng đúng với mọi chiêu chắp vá tạm thời: nếu bạn không đưa nó vào trạng thái gọn gàng trước khi dự án kết thúc, thì sau này phải tốn công sức phi thường mới dọn dẹp được nó.

### Củng Cố Lại Nền Móng (Shoring up the foundations)

Dù bạn có thể tạm thời thoát được việc ship phần mềm cẩu thả trong ngắn hạn, đó không phải là một cách làm bền vững. Bạn đang đẩy cái giá của phần mềm sang cho chính bạn trong tương lai. Với tư cách một staff engineer, bạn có nhiều đòn bẩy hơn hầu hết mọi người. Dưới đây là vài cách bạn có thể vận động để giữ tiêu chuẩn ở mức cao.

**Hãy tạo ra một văn hóa chất lượng.** Văn hóa kỹ thuật của bạn sẽ được dẫn dắt bởi hành vi của những kỹ sư senior nhất. Nếu tổ chức của bạn chưa có một văn hóa kiểm thử vững chắc, hãy bắt đầu nhẹ nhàng đẩy nó đi đúng hướng bằng cách trở thành người luôn luôn yêu cầu phải có test. Hoặc hãy là "cái bánh xe kêu cót két" luôn miệng hỏi "Chúng ta sẽ monitor (giám sát) cái này thế nào?", hoặc là người không bao giờ quên chỉ ra rằng tài liệu cần được cập nhật kèm theo pull request. Bạn có thể nhân rộng những lời nhắc này cho cả dự án bằng style guide (cẩm nang quy chuẩn), template (mẫu sẵn), hoặc các đòn bẩy khác. Chúng ta sẽ tìm hiểu về việc thiết lập tiêu chuẩn và tạo ra thay đổi văn hóa ở Chương 8.

> _**Giải thích:** "Cái bánh xe kêu cót két" (the squeaky wheel) bắt nguồn từ thành ngữ tiếng Anh "the squeaky wheel gets the grease" — cái bánh xe kêu to thì mới được tra dầu mỡ. Ý nói: người chịu khó lên tiếng, nhắc đi nhắc lại một vấn đề thì vấn đề đó mới được chú ý và giải quyết._

**Hãy biến phần việc nền tảng thành một user story.** Lý tưởng nhất là cả tổ chức cùng đồng thuận rằng việc ship giải pháp không chỉ là chuyện tính năng — mà còn là chuẩn bị cho tương lai. Có một sự cân bằng lành mạnh giữa công việc làm tính năng và công việc bảo trì, và các team tính luôn thời gian dành cho chất lượng cao vào chi phí của dự án. Ngay cả những team xây dựng phiên bản đầu tiên gọn nhẹ để lấy phản hồi sớm từ người dùng, hoặc gánh technical debt để đưa một sản phẩm cạnh tranh ra thị trường nhanh hơn, thì cũng luôn quay lại để cải thiện bất cứ thứ gì họ đã ship.

Đáng tiếc là rất ít tổ chức vận hành theo cách lý tưởng. Bạn có thể giúp bằng cách đảm bảo rằng các user story cho dự án bao gồm cả phần việc dọn dẹp mà bạn sẽ cần làm. Bạn có thể đóng khung điều này như một phần của trải nghiệm người dùng (chẳng ai hào hứng với một sản phẩm cứ chập chờn hoặc hay sập), hoặc như việc đặt nền móng cho tính năng tiếp theo. Nếu người dùng gửi các báo cáo lỗi liên quan, hoặc có các đầu việc cần xử lý (action item) sau các sự cố (outage), đôi khi bạn có thể dùng chúng để biện minh cho phần việc dọn dẹp. Hãy tập trung cuộc trò chuyện trở lại vào nhu cầu của khách hàng và cho thấy rằng công việc đó có tác động thực sự đến họ.

**Hãy thương lượng để có thời gian do kỹ sư chủ động.** Nếu công ty bạn không có một văn hóa thường xuyên dọn dẹp dần dần trong quá trình làm việc, hãy thử xem liệu bạn có thể tạo được đà cho việc tổ chức các tuần dọn dẹp định kỳ hay không. Tôi đã nghe người ta gọi chúng là "fix-it week" (tuần sửa lỗi) và "tech debt week" (tuần trả nợ kỹ thuật), và tôi cũng đã thấy khá nhiều việc dọn dẹp diễn ra trong khoảng thời gian dành cho kỹ sư tự do khám phá, như "20% time" (20% thời gian) hay "passion project week" (tuần làm dự án đam mê). Một lựa chọn khác là thiết lập một lịch luân phiên (rotation), trong đó luôn có một người trong team chuyên trách việc xử lý các vấn đề và làm mọi thứ tốt lên. Đừng quá bận tâm về cái tên gọi hay chuyện liệu một thứ gì đó có thực sự "tính là" technical debt hay không. Điểm mấu chốt là đó là một khoảng thời gian dành riêng để làm phần việc mà ai trong bộ phận kỹ thuật cũng biết là cần thiết.

[^9]: Google từng có một dự án tên là Sisyphus, một cái tên đáng nhớ với một số người nhưng lại là một chuỗi chữ cái khó đoán với những người khác. Tôi sẽ luôn nể phục bất kỳ ai đã thiết lập các shortlink go/sysiphus và go/sisiphus thành các redirect (chuyển hướng) trỏ về go/sisyphus. Đó cũng là một thực hành bảo mật tốt; nó ngăn việc ai đó dựng lên một dịch vụ giả mạo tại địa chỉ bị viết sai chính tả.


## Dự Án Cứ Thế Dừng Lại Ở Đây (The Project Just Stops Here)

Khi bạn xoay xở vượt qua các chướng ngại và xử lý những tình huống khó khăn, bạn sẽ tiến gần hơn đến đích — hoặc phát hiện ra rằng rốt cuộc nó không thể với tới được. Hãy khép lại chương này bằng cách nhìn vào bốn cách mà một dự án có thể đi đến hồi kết một cách có chủ đích: quyết định rằng bạn đã làm đủ rồi, kết thúc nó sớm, bị hủy bởi những thế lực nằm ngoài tầm kiểm soát của bạn, và tuyên bố chiến thắng.

### Đây Là Điểm Dừng Tốt Hơn (This is a better place to stop)

Hoàn toàn có thể đến một thời điểm mà việc đầu tư thêm chẳng còn đáng với cái giá phải bỏ ra, và bạn tuyên bố rằng dự án đã "đủ hoàn thành" rồi. Ở Chương 2 tôi đã nói về local maximum (cực đại cục bộ): một team làm việc trên một thứ có độ ưu tiên thấp chỉ vì đó là vấn đề quan trọng nhất trong phạm vi của riêng họ, trong khi team bên cạnh có thêm năm dự án quan trọng hơn mà họ không có thời gian để đụng tới. Liệu team của bạn có đang đánh bóng và thêm tính năng cho một thứ vốn dĩ đã hoàn thành đến mức cần thiết rồi hay không? Có lẽ đã đến lúc tuyên bố thành công và làm một việc gì đó mới. Trước khi làm vậy, hãy nhìn lại các failure mode (kiểu thất bại) ở phần trước và bảo đảm rằng bạn không bỏ rơi những khách hàng đang bất mãn, không rút lui ngay khi phần việc kỹ thuật xong xuôi, hoặc không bỏ ngang một cuộc migration (di trú) còn dang dở. Nếu mọi thứ đều ổn, xin chúc mừng bạn đã đến được đích đến mới!

### Đây Không Phải Hành Trình Đáng Đi (It's not the right journey to take)

Một trong những thành công lớn nhất mà tôi từng thấy được ăn mừng lại có thể bị xem là một thất bại. Một team gồm những người dày dạn kinh nghiệm đã làm việc nhiều tháng trời để tạo ra một hệ thống lưu trữ dữ liệu mới. Các team khác đang háo hức chờ đợi nó. Nhưng khi công việc tiến triển, team này phát hiện ra rằng hệ thống mới sẽ không vận hành được ở quy mô lớn (at scale). Thay vì chối bỏ thực tế và tìm kiếm những trường hợp sử dụng (use case) khả dĩ cho thứ họ đã tạo ra, họ đã kết thúc dự án và viết một bản hồi cứu (retrospective) chi tiết.

Đó có phải là một thất bại không? Thật ra là không! Các team khác thì thất vọng vì không có được hệ thống họ mong đợi. Nhưng team lưu trữ ấy đã không thể nào phát hiện ra rằng giải pháp này không khả thi nếu không bắt tay vào khám phá nó. Nếu họ đã nhận ra công nghệ này không thể dùng được cho mình mà vẫn cố đẩy tới, thì khi đó mới là một thất bại.

Bạn đã nghe đến sunk cost fallacy (ngụy biện chi phí chìm) chưa? Nó nói về cách người ta nhìn nhận những khoản đã đầu tư về thời gian, tiền bạc và công sức: nếu bạn đã đổ rất nhiều thời gian và công sức vào một thứ gì đó, bạn sẽ có xu hướng bám trụ và theo nó đến cùng, ngay cả khi đó là một ý tưởng tồi. Thoát ra khỏi khung tư duy này có thể rất khó, nhưng nếu không có một giác quan thật nhạy bén về việc liệu một thứ gì đó có còn là ý hay hay không, bạn có thể mắc kẹt trên con đường sai lầm trong một thời gian dài.

> _**Giải thích:** Sunk cost fallacy giống như khi bạn đã mua vé xem một bộ phim dở, nhưng vì "đã trả tiền rồi" nên cố ngồi xem hết thay vì bỏ về làm việc khác có ích hơn. Tiền vé đã mất là mất, không lấy lại được dù bạn ngồi xem hay đi về — nên quyết định ở lại chỉ làm bạn phí thêm thời gian. Trong công việc, đó là khi ta cố theo đuổi một dự án vô vọng chỉ vì "đã đổ bao công sức vào rồi"._

Hãy cố nhận ra nếu bạn đang ở trong một tình huống bất khả thi; nếu vậy, hãy rút lui sớm. Cố đẩy tới một dự án đã được an bài thất bại chỉ là trì hoãn cái điều không thể tránh khỏi, và nó ngăn bạn làm những việc hữu ích hơn. Phán đoán tốt bao gồm cả việc biết khi nào nên cắt lỗ và dừng lại. Hãy cân nhắc viết một bản retrospective và chia sẻ nhiều nhất có thể về những gì đã xảy ra. Hiếm có điều gì mạnh mẽ cho psychological safety (an toàn tâm lý) bằng câu nói "Cái đó không hiệu quả. Không sao cả. Đây là những gì chúng ta đã học được."

### Dự Án Đã Bị Hủy (The project has been canceled)

Sự hào hứng của công ty đối với những gì các bạn đang làm có thể thay đổi. Có thể dự án đã kéo dài quá lâu hoặc khó hơn dự kiến, và lợi ích không còn xứng đáng với chi phí nữa. Có thể một lãnh đạo (executive) mới đang nhắm tới một hướng đi khác, thị trường đã thay đổi, hoặc tổ chức của bạn đang ôm đồm quá sức và đang tìm những sáng kiến để cắt bớt. Vì bất kỳ lý do gì, dự án sẽ không diễn ra nữa.

Một ai đó trong chuỗi quản lý (management chain) của bạn kéo bạn ra một góc và báo cho bạn cái tin khó khăn ấy. Nếu may mắn, bạn biết được trước khi cả công ty biết.

Hãy bắt đầu từ cảm xúc, bởi đây là một tình huống khó khăn. Cảm giác thật tệ. Ngay cả khi team của bạn hiểu và chấp nhận lý do của việc hủy bỏ — ngay cả khi tất cả các bạn đều đồng ý! — thì việc đột ngột vứt bỏ những kế hoạch và mốc tiến độ (milestone) mà bạn đã dày công xây dựng vẫn gây hẫng hụt. Tất cả các bạn có thể cảm thấy công sức mình bỏ ra trở nên vô nghĩa. Nếu bạn không tham gia vào quyết định hủy bỏ, nó có thể khiến bạn thấy như một thất bại cá nhân. Bạn có thể cảm thấy tức giận, thất vọng, bị lừa dối, hoặc bực bội vì một thay đổi ảnh hưởng đến mình nhiều đến vậy lại diễn ra trong một căn phòng mà bạn không có mặt. Đây có thể là một lời than phiền chính đáng: nếu các manager đưa ra những quyết định kỹ thuật lớn nhưng lại gạt những người thuộc technical track (lộ trình kỹ thuật) ra ngoài cuộc, thì điều đó có lẽ đáng để có một cuộc trao đổi. Nhưng phần lớn thời gian, những quyết định này được đưa ra ở cấp cao hơn, bởi những người đang nhìn vào một bức tranh lớn hơn nhiều và đang tối ưu cho một thứ khác với những gì bạn đang nhắm tới.

Hãy xử lý cảm xúc của chính mình và thừa nhận chúng. Hãy trò chuyện về nó với manager của bạn hoặc với sounding board (người để bạn giãi bày, kiểm chứng suy nghĩ) của bạn. Hãy cố hiểu bức tranh lớn hơn và thu nạp được càng nhiều góc nhìn càng tốt. Sau đó hãy nói chuyện với team hoặc các sublead (trưởng nhóm cấp dưới) của bạn. Hãy cho họ biết chuyện gì đang xảy ra, mở đầu bằng lý do tại sao. Hãy cho họ thời gian để nói về phản ứng của chính họ trước cái tin này. Hãy tôn trọng việc họ có thể giận bạn — với tư cách project lead, người mang đến tin xấu, hoặc người đã không "cứu" được dự án. Điều quan trọng là họ phải nghe trực tiếp từ bạn hoặc từ một leader khác: đừng để họ biết được từ cối xay tin đồn, từ một email gửi hàng loạt, hay từ buổi họp toàn công ty (all-hands meeting).

Hãy cho bản thân và team của bạn một chút thời gian, rồi đóng dự án lại một cách gọn gàng nhất có thể. Nếu bạn có thể ngừng chạy các binary (tệp thực thi), hãy tắt chúng đi; nếu bạn có thể xóa code, hãy xóa nó. Nếu bạn nghĩ rằng thực sự có khả năng dự án sẽ được khởi động lại sau này, hãy ghi chép lại những gì có thể để một kỹ sư nào đó trong tương lai có thể hiểu được bạn đã định làm gì. (Tuy vậy, hãy thực tế về khả năng cuộc hồi sinh này thực sự diễn ra.) Hãy cân nhắc một bản retrospective nếu có điều gì đó để học hỏi.

Điều này không công bằng, nhưng một dự án bị hủy có thể làm chệch hướng những đợt thăng chức hoặc làm gãy một chuỗi đánh giá hiệu suất xuất sắc. Hãy làm những gì bạn có thể để phô bày thành quả công việc của mọi người. Nếu các thành viên trong team của bạn chuyển sang những dự án khác, hãy chủ động kể cho các manager mới của họ nghe về những thành công của họ, và đề nghị được trao đổi với những manager đó hoặc viết peer review (đánh giá đồng cấp) vào kỳ đánh giá hiệu suất. Nếu một ai đó đang ở ngưỡng cửa thăng chức, hãy nhấn mạnh điều đó với lead mới của họ, để họ không phải xây dựng lại một thành tích từ con số không.

Hãy ăn mừng thành quả công việc của team và trải nghiệm mà các bạn đã có cùng nhau. Thật buồn khi phải giải tán một team đang phối hợp ăn ý với nhau, nhưng hãy tìm những cơ hội để được làm việc với những con người ấy một lần nữa.

### Đây Chính Là Đích Đến! (This is the destination!)

Xin chúc mừng! Bạn đã làm được cái điều mà mình đã đặt ra để làm!

Trước khi ăn mừng, hãy kiểm tra lại lần nữa rằng bạn đã thực sự đến được đích. Các mục tiêu đo lường được của bạn có đang cho thấy những kết quả mà bạn mong muốn không? Người dùng có bắt được Pokémon không? Phần nền móng có vững chắc và sạch sẽ không? Nếu bạn thực sự đã đến cuối hành trình, thì đã đến lúc tuyên bố chiến thắng. Hãy dành thời gian để đánh dấu khoảnh khắc đó và làm cho thành công của bạn trở nên đặc biệt. Với một số team, ăn mừng có nghĩa là tiệc tùng, quà cáp, hoặc nghỉ phép. Có thể là những lời tuyên dương qua email hoặc sự ghi nhận tại các buổi họp all-hands. Hãy tìm những cơ hội để mang lại sự hiện diện (visibility) cho các thành viên trong team (và cho cả chính bạn!) thông qua các bài thuyết trình hoặc bài viết — cả nội bộ lẫn bên ngoài — trên blog công ty. Và hãy cân nhắc một bản retrospective: chúng không chỉ dành cho việc nhìn lại những thứ đã đi sai. Bạn có thể học được nhiều điều y như vậy từ những thứ đã diễn ra đúng đắn.

> _**Giải thích:** "Người dùng có bắt được Pokémon không?" là câu hỏi nửa đùa nửa thật mà tác giả dùng xuyên suốt chương, lấy game Pokémon Go làm ví dụ minh họa cho một dự án có mục tiêu rõ ràng: tính năng cốt lõi có thật sự hoạt động cho người dùng cuối hay không._

Nếu có một khía cạnh nào đó trong văn hóa của bạn mà bạn muốn củng cố — chẳng hạn như việc mọi người giúp đỡ lẫn nhau hay giao tiếp tốt — hãy làm nổi bật những cách mà khía cạnh ấy đã thể hiện trong suốt dự án. Hãy tuyên dương những người đã làm vượt mức kỳ vọng hoặc đã thể hiện bất kỳ hành vi nào mà bạn muốn thấy nhiều hơn. Một dự án thành công có thể là một cơ hội tuyệt vời để ăn mừng những khía cạnh trong văn hóa mà bạn trân trọng nhất, và cho người khác thấy một công trình kỹ thuật xuất sắc trông như thế nào.

Và trên tinh thần cho tổ chức của bạn thấy cách làm kỹ thuật xuất sắc, chúng ta hãy chuyển sang Phần III của cuốn sách, Leveling Up (Nâng Tầm).

## Tóm Tắt Lại (To Recap)

- Với tư cách project lead, bạn chịu trách nhiệm về việc hiểu được tại sao dự án của mình đã dừng lại và khởi động nó trở lại.
- Với tư cách một leader trong tổ chức của bạn, bạn cũng có thể giúp khởi động lại các dự án của những người khác.
- Bạn có thể gỡ tắc (unblock) cho các dự án bằng cách giải thích những gì cần phải xảy ra, giảm bớt những gì người khác phải làm, làm rõ sự hỗ trợ của tổ chức, escalate (đẩy vấn đề lên cấp trên), hoặc lập ra những kế hoạch thay thế.
- Bạn có thể mang lại sự rõ ràng cho một dự án đang lênh đênh vô định bằng cách xác định đích đến của mình, thống nhất về các vai trò, và đề nghị giúp đỡ khi bạn cần.
- Đừng tuyên bố chiến thắng trừ khi dự án đã thực sự hoàn tất. Việc hoàn thành code (code completeness) chỉ là một cột mốc mà thôi.
- Dù bạn đã sẵn sàng hay chưa, đôi khi vẫn đến lúc dự án phải kết thúc. Hãy ăn mừng, hồi cứu, và dọn dẹp.



