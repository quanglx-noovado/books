# Phần I — The Big Picture (Bức tranh toàn cảnh)

---

# Chương 1 · "What Would You Say You Do Here?" (Bạn làm gì ở đây ấy nhỉ?)

> Bản dịch tiếng Việt sách **"The Staff Engineer's Path"** (Tanya Reilly, O'Reilly 2022). Dịch **đầy đủ, không lược bỏ** (đã qua bước verify đối chiếu); giữ nguyên thuật ngữ ngành/chức danh tiếng Anh (staff engineer, IC, tech lead, manager, scope…), kèm giải thích _in nghiêng_ ở chỗ cần ngữ cảnh. Dùng cho mục đích học cá nhân.



Ý tưởng về một lộ trình staff engineer, hay "technical track" (lộ trình kỹ thuật/lộ trình chuyên môn), còn mới mẻ với nhiều công ty. Các tổ chức có quan điểm khác nhau về việc họ kỳ vọng những phẩm chất gì ở các kỹ sư cao cấp nhất của mình, và loại công việc nào những kỹ sư đó nên làm. Mặc dù hầu hết đều đồng ý rằng, như Silvia Botros đã viết, đỉnh của technical track không chỉ đơn thuần là "những senior ở mức senior hơn", chúng ta vẫn chưa có một cách hiểu chung về nó là gì. Vậy nên chúng ta sẽ bắt đầu chương này một cách hơi triết lý: tại sao một tổ chức lại muốn giữ chân những kỹ sư rất cao cấp? Rồi, với cách hiểu đó trong tay, chúng ta sẽ mổ xẻ vai trò này: các yêu cầu về kỹ thuật, các yêu cầu về leadership (năng lực lãnh đạo), và việc làm việc một cách tự chủ (autonomously) nghĩa là gì.

Các vai trò staff engineer có rất nhiều hình hài. Có nhiều cách hợp lệ để làm công việc này. Nhưng một số hình hài sẽ phù hợp hơn với một số tình huống nhất định, và không phải tổ chức nào cũng cần đủ mọi loại staff engineer. Vậy nên tôi sẽ nói về cách định tính và mô tả một vai trò staff engineer: scope (phạm vi công việc/trách nhiệm), độ sâu (depth), cấu trúc báo cáo (reporting structure), trọng tâm chính (primary focus), và các thuộc tính khác. Bạn có thể dùng những mô tả này để nói rõ ràng về cách bạn muốn làm việc, loại vai trò mà bạn đang muốn phát triển hướng tới, hoặc người mà bạn cần tuyển. Cuối cùng, vì các công ty khác nhau có những hình dung khác nhau về việc một staff engineer nên làm gì, chúng ta sẽ cùng làm việc để đồng bộ (align) cách hiểu của bạn với cách hiểu của những người chủ chốt khác trong tổ chức của bạn.

Hãy bắt đầu với việc công việc này rốt cuộc là gì.

## Staff Engineer Rốt Cuộc Là Gì? (What Even Is a Staff Engineer?)

Nếu con đường sự nghiệp duy nhất là trở thành một manager (như ở công ty được mô tả bên trái trong Hình 1-1), nhiều kỹ sư sẽ phải đối mặt với một lựa chọn khắc nghiệt và khó khăn: ở lại trong vai trò kỹ thuật và tiếp tục trau dồi tay nghề của mình, hoặc chuyển sang quản lý và thay vào đó phát triển sự nghiệp.

Vậy nên thật tốt là nhiều công ty hiện nay đã đưa ra một "technical track" (lộ trình kỹ thuật) hoặc lộ trình "individual contributor" (IC — người đóng góp cá nhân, tức kỹ sư không làm quản lý), cho phép thăng tiến sự nghiệp song song với các vai trò manager. Cái thang bên phải trong Hình 1-1 cho thấy một ví dụ.

_(Hình 1-1: Hai ví dụ về thang sự nghiệp, một thang có nhiều lộ trình.)_

Thang chức danh (job ladder) khác nhau giữa các công ty, khác đến mức đã làm nảy sinh một trang web, levels.fyi, để so sánh các thang technical track giữa các công ty.¹ Số bậc trên những cái thang này khác nhau, và tên của mỗi bậc cũng vậy. Bạn thậm chí có thể thấy cùng những cái tên đó nhưng theo một thứ tự khác.² Nhưng, rất thường xuyên, từ senior được sử dụng. Marco Rogers, một director of engineering (giám đốc kỹ thuật) đã xây dựng thang sự nghiệp ở hai công ty, đã mô tả cấp senior như cấp "neo" (anchor) của một thang sự nghiệp. Như Rogers nói, "Các cấp bên dưới là để mọi người phát triển sự tự chủ của họ; các cấp bên trên thì tăng tầm ảnh hưởng (impact) và trách nhiệm."

Senior đôi khi được xem như cấp "thâm niên" (tenure): bạn không cần phải đi xa hơn nữa.³ Nhưng nếu bạn vẫn đi tiếp, bạn bước vào các cấp "technical leadership" (lãnh đạo kỹ thuật). Bậc đầu tiên trên senior thường được gọi là "staff engineer", và đó là cái tên tôi sẽ dùng xuyên suốt cuốn sách này.

Trong thang chức danh hai lộ trình từ Hình 1-1, một senior engineer có thể chọn xây dựng các kỹ năng để được thăng chức (promote) lên thành một vai trò manager hoặc một vai trò staff engineer. Một khi đã được thăng chức, việc chuyển từ staff engineer sang manager, hoặc ngược lại, sẽ được coi là một bước đi ngang (sideways move), chứ không phải một lần thăng chức tiếp theo. Một senior staff engineer sẽ có cùng mức thâm niên với một senior manager, một principal engineer sẽ tương đương với một director, và cứ thế; những cấp đó có thể tiếp tục cao hơn nữa trong thang sự nghiệp của công ty. (Để chỉ tất cả các vai trò trên cấp senior, tôi sẽ dùng staff+, một cách diễn đạt do Will Larson đặt ra trong cuốn sách Staff Engineer của ông.)

> ### Một Lưu Ý Về Chức Danh (A Note About Titles)
>
> Thỉnh thoảng tôi nghe có người khăng khăng rằng chức danh công việc và việc phân cấp (leveling) không nên (hoặc không) quan trọng. Những người đưa ra tuyên bố này thường nói những điều nghe hợp lý về việc công ty của họ là một chế độ trọng dụng nhân tài bình đẳng (egalitarian meritocracy) vốn cảnh giác với những hiểm họa của thứ bậc (hierarchy). "Chúng tôi là một văn hóa từ dưới lên (bottom-up) và mọi ý tưởng đều được tôn trọng", họ nói, và đó là một mục tiêu đáng ngưỡng mộ: việc bạn còn ở giai đoạn đầu sự nghiệp không bao giờ nên đồng nghĩa với việc ý tưởng của bạn bị gạt bỏ.
>
> Nhưng chức danh thực sự có quan trọng. Đội ngũ kỹ thuật của Medium đã viết một bài blog đưa ra ba lý do vì sao chức danh là cần thiết: "Giúp mọi người hiểu rằng họ đang tiến bộ, trao quyền (vesting authority) cho những người vốn có thể không tự nhiên mà nhận được nó, và truyền đạt một mức năng lực kỳ vọng ra thế giới bên ngoài."
>
> Trong khi lý do thứ nhất mang tính nội tại và, có lẽ, không phải là động lực với tất cả mọi người, thì hai lý do còn lại mô tả tác động mà một chức danh có lên người khác. Dù một công ty có tuyên bố mình phẳng (flat) và bình đẳng hay không, sẽ luôn có những người phản ứng khác nhau với người ở các cấp khác nhau, và phần lớn chúng ta ít nhiều đều có ý thức về địa vị (status-conscious). Như Tiến sĩ Kipp Krukowski, giáo sư lâm sàng về khởi nghiệp tại Đại học Bang Colorado, nói trong bài báo năm 2017 của ông, "The Effects of Employee Job Titles on Respect Granted by Customers" (Tác động của chức danh nhân viên lên sự tôn trọng mà khách hàng dành cho họ), "Chức danh công việc đóng vai trò như những biểu tượng và các công ty dùng chúng để phát tín hiệu về phẩm chất của nhân viên tới những cá nhân cả bên trong lẫn bên ngoài công ty."
>
> Chúng ta luôn ngầm đưa ra những phán xét và giả định về người khác. Trừ khi đã đầu tư rất nhiều thời gian và công sức để nhận thức được những thiên kiến ngầm (implicit biases) của mình, nhiều khả năng những giả định này sẽ bị ảnh hưởng bởi các định kiến rập khuôn (stereotypes). Chẳng hạn, một khảo sát năm 2015 đã phát hiện rằng khoảng một nửa trong số 557 phụ nữ chuyên môn người Da đen và Latina trong lĩnh vực STEM được khảo sát từng bị nhầm là lao công hoặc nhân viên hành chính.
>
> Khi một software engineer bước vào một cuộc họp với những người họ không quen, những thiên kiến ngầm tương tự sẽ phát huy tác dụng. Các software engineer nam người Da trắng và châu Á thường được mặc định là cao cấp hơn, "kỹ thuật" hơn (more "technical"), và giỏi code hơn, dù họ mới tốt nghiệp hôm qua hay đã làm công việc này hàng chục năm. Phụ nữ, đặc biệt là phụ nữ da màu, thì bị mặc định là ít kinh nghiệm hơn (more junior) và kém đủ năng lực hơn. Họ phải nỗ lực nhiều hơn trong cuộc họp để được mặc nhiên xem là có năng lực.
>
> Như bài viết của đội ngũ kỹ thuật Medium đã nói, một chức danh công việc trao quyền cho những người vốn có thể không tự nhiên mà nhận được nó, và truyền đạt mức năng lực kỳ vọng của họ. Bằng cách neo lại các kỳ vọng, nó giúp họ tiết kiệm thời gian và công sức mà lẽ ra họ phải bỏ ra để chứng minh bản thân hết lần này đến lần khác. Nó trả lại cho họ vài giờ trong tuần.
>
> Chức danh bạn có bây giờ cũng ảnh hưởng đến công việc bạn sẽ có tiếp theo. Như nhiều người trong ngành chúng ta, tôi nhận được email hằng ngày từ các recruiter (nhà tuyển dụng) trên LinkedIn. Đúng ba lần trong đời tôi từng nhận được một email tuyển dụng chào mời (cold-call) mời tôi phỏng vấn cho một chức danh công việc cao cấp hơn chức danh tôi đang có. Tất cả những email còn lại đều gợi ý một vai trò đúng ở cấp mà tôi vốn đã đang ở, hoặc một cấp thấp hơn.

Vậy đó là dáng dấp của công việc này trên một cái thang. Nhưng hãy nhìn vào lý do vì sao các cấp technical leadership tồn tại. Tôi đã nói trong phần giới thiệu về ba trụ cột của technical track: tư duy bức tranh tổng thể (big-picture thinking), thực thi dự án (project execution), và nâng tầm những người xung quanh (leveling up). Tại sao chúng ta cần các kỹ sư có những kỹ năng đó? Tại sao chúng ta lại cần staff engineer ngay từ đầu?

---

¹ Tôi cũng giới thiệu trang progression.fyi, nơi có một bộ sưu tập đồ sộ các thang sự nghiệp được xuất bản bởi nhiều công ty công nghệ khác nhau.

² Một công ty mà tôi nghe kể đã dùng các cấp "senior", "staff", và "principal", theo thứ tự thâm niên đó, nhưng lại bị một công ty khác mua lại, công ty này dùng "senior", "principal", và "staff". Hỗn loạn. Công ty đi mua đã đổi tất cả "staff" thành "principal" và tất cả "principal" thành "staff", và chẳng ai vui cả. Cả các staff lẫn các principal đều xem sự thay đổi này như một sự giáng cấp. Chức danh có quan trọng!

³ Tôi thích định nghĩa của bạn tôi, Tiarnán de Burca, về senior engineer: cấp mà tại đó một người có thể ngừng thăng tiến và tiếp tục duy trì mức năng suất, năng lực, và sản lượng hiện tại của mình trong suốt phần còn lại của sự nghiệp, mà nếu họ ra đi thì vẫn được coi là "regretted attrition" (sự rời đi đáng tiếc — tức công ty tiếc nuối khi để mất họ).


## Tại Sao Chúng Ta Cần Những Kỹ Sư Nhìn Được Bức Tranh Toàn Cảnh? (WHY DO WE NEED ENGINEERS WHO CAN SEE THE BIG PICTURE?)

Bất kỳ tổ chức kỹ thuật nào cũng liên tục phải ra quyết định: chọn công nghệ, quyết định xây dựng cái gì, đầu tư vào một hệ thống hay loại bỏ (deprecate) nó. Một số quyết định này có chủ sở hữu (owner) rõ ràng và hậu quả có thể đoán trước được. Số khác lại là những lựa chọn kiến trúc nền tảng sẽ ảnh hưởng đến mọi hệ thống còn lại, và không ai có thể tự nhận là mình biết chính xác chúng sẽ diễn ra như thế nào.

Những quyết định tốt cần có ngữ cảnh (context). Các kỹ sư giàu kinh nghiệm đều biết rằng câu trả lời cho phần lớn các lựa chọn công nghệ là "còn tùy". Biết được ưu và nhược điểm của một công nghệ cụ thể là chưa đủ—bạn còn cần biết cả những chi tiết cục bộ (local) nữa. Bạn đang cố gắng làm gì? Bạn có bao nhiêu thời gian, tiền bạc và sự kiên nhẫn? Mức độ chấp nhận rủi ro (risk tolerance) của bạn ra sao? Doanh nghiệp cần gì? Đó chính là ngữ cảnh của quyết định.

Việc thu thập ngữ cảnh tốn thời gian và công sức. Các team riêng lẻ có xu hướng tối ưu cho lợi ích của chính mình; một kỹ sư trong một team đơn lẻ rất có thể sẽ chỉ chăm chăm tập trung vào việc đạt được mục tiêu của team đó. Nhưng thường thì những quyết định tưởng chừng thuộc về một team lại có hậu quả lan rộng vượt xa ranh giới của team đó. Cực đại cục bộ (local maximum), tức quyết định tốt nhất cho một nhóm đơn lẻ, có thể chẳng giống chút nào với quyết định tốt nhất khi bạn nhìn nhận theo một góc nhìn rộng hơn.

> _**Giải thích:** "Local maximum" (cực đại cục bộ) là khái niệm mượn từ toán học/tối ưu hóa: hình dung bạn đang leo núi trong sương mù và cố leo lên đỉnh cao nhất. Bạn cứ leo lên dốc cho tới khi không thể leo cao hơn nữa—nhưng đó chỉ là đỉnh của một ngọn đồi nhỏ (cực đại cục bộ), trong khi ngọn núi thật sự cao nhất (cực đại toàn cục) lại nằm ở chỗ khác. Tương tự, quyết định tối ưu cho riêng một team chưa chắc đã là tối ưu cho cả công ty._

Hình 1-2 cho thấy một ví dụ trong đó một team đang phải chọn giữa hai phần mềm, A và B. Cả hai đều có những tính năng cần thiết, nhưng A dễ cài đặt hơn hẳn: nó chỉ việc chạy là được. B thì khó hơn một chút: sẽ tốn vài sprint loay hoay mới làm cho nó chạy được, và chẳng ai hào hứng với việc phải chờ lâu đến thế. Theo góc nhìn của team, A rõ ràng là lựa chọn thắng cuộc. Tại sao họ lại chọn thứ gì khác chứ? Nhưng các team khác lại muốn họ chọn B hơn nhiều. Hóa ra A sẽ tạo ra công việc liên tục cho team legal (pháp lý) và team security (bảo mật), và nhu cầu xác thực (authentication) của nó đồng nghĩa với việc team IT và team platform sẽ phải mãi mãi xem nó như một trường hợp đặc biệt. Bằng việc chọn A, tức cực đại cục bộ, team này đang vô tình chọn một giải pháp tiêu tốn nhiều thời gian đầu tư hơn nhiều xét trên tổng thể công ty. B chỉ tệ hơn một chút đối với team, nhưng lại tốt hơn nhiều xét trên tổng thể. Hai sprint phụ trội đó sẽ tự bù đắp lại cho chính nó trong vòng một quý, nhưng sự thật này chỉ trở nên hiển nhiên khi team có một người có thể nhìn qua một lăng kính rộng hơn.

_(Hình 1-2: Cực đại cục bộ so với quyết định tốt hơn.)_

Để tránh các cực đại cục bộ, các team cần những người ra quyết định (hoặc ít nhất là những người gây ảnh hưởng tới quyết định) có thể có cái nhìn của một người ngoài cuộc—những người có thể cân nhắc cùng lúc mục tiêu của nhiều team và chọn một con đường tốt nhất cho cả tổ chức hoặc cả doanh nghiệp. Chương 2 sẽ nói về việc lùi lại (zoom out) và nhìn vào bức tranh lớn hơn.

Quan trọng không kém việc nhìn ra bức tranh toàn cảnh của tình huống hiện tại chính là khả năng dự đoán các quyết định của bạn sẽ diễn ra ra sao trong tương lai. Một năm nữa, bạn sẽ hối tiếc điều gì? Ba năm nữa, bạn sẽ ước gì mình đã bắt đầu làm ngay từ bây giờ? Để đi cùng một hướng, các nhóm cần thống nhất về các chiến lược kỹ thuật (technical strategy): nên đầu tư vào công nghệ nào, nên chuẩn hóa (standardize) trên nền tảng nào, v.v. Những quyết định khổng lồ này rốt cuộc có thể rất tinh tế, và chúng thường gây tranh cãi, nên điều cốt yếu để ra được quyết định chính là khả năng chia sẻ ngữ cảnh và giúp người khác hiểu rõ nó. Chương 3 nói toàn bộ về việc chọn một hướng đi với tư cách một nhóm.

Vậy là, nếu bạn muốn đưa ra những quyết định rộng và có tầm nhìn xa, bạn cần những người có thể nhìn ra bức tranh toàn cảnh. Nhưng tại sao những người đó lại không thể là các manager? Và tại sao giám đốc công nghệ (CTO) lại không thể chỉ cần nắm hết tất cả các "vấn đề về kinh doanh", chuyển hóa chúng thành các kết quả kỹ thuật, rồi truyền đạt lại những gì quan trọng?

Ở một số team, họ làm được điều đó. Với một team nhỏ, một manager thường có thể đóng vai trò người am hiểu công nghệ nhất, sở hữu các quyết định lớn và định hướng kỹ thuật. Trong một công ty nhỏ, một CTO có thể tham gia sâu vào từng chi tiết rối rắm của mọi quyết định. Những công ty này có lẽ không cần đến các staff engineer. Nhưng quyền lực quản lý (management authority) có thể làm lu mờ phán đoán kỹ thuật: cấp dưới (report) có thể cảm thấy không thoải mái khi tranh luận với quyết định kỹ thuật của một manager, ngay cả khi có sẵn một giải pháp tốt hơn. Và bản thân việc quản lý con người đã là một công việc toàn thời gian. Một người đang đầu tư để trở thành một people manager (người quản lý nhân sự) giỏi sẽ có ít thời gian hơn để cập nhật những phát triển về kỹ thuật, và bất kỳ ai cố xoay xở để giữ mình ở thật sâu "trong cỏ dại" (in the weeds, tức sa vào tiểu tiết) sẽ ít có khả năng đáp ứng được nhu cầu của các report của mình hơn. Trong ngắn hạn điều đó có thể ổn: một số team không cần nhiều sự quan tâm để vẫn tiếp tục đi trên con đường thành công. Nhưng khi có sự căng thẳng giữa nhu cầu của team và nhu cầu của chiến lược kỹ thuật, một manager buộc phải chọn nơi để tập trung. Hoặc là các thành viên của team, hoặc là định hướng kỹ thuật của nó sẽ bị bỏ bê.

Đó là một lý do khiến nhiều tổ chức tạo ra các con đường riêng biệt cho lãnh đạo kỹ thuật (technical leadership) và lãnh đạo con người (people leadership). Nếu bạn có nhiều hơn một vài kỹ sư, sẽ là kém hiệu quả—chưa kể là làm mất đi quyền chủ động (disempowering)—nếu mọi quyết định đều phải kết thúc trên bàn làm việc của CTO hay một senior manager. Bạn sẽ có được những kết quả và thiết kế tốt hơn nếu các kỹ sư giàu kinh nghiệm có thời gian để đào sâu, xây dựng ngữ cảnh, và có thẩm quyền để thiết lập định hướng kỹ thuật đúng đắn.

Điều đó không có nghĩa là các kỹ sư thiết lập định hướng kỹ thuật một mình. Các manager, với tư cách là những người chịu trách nhiệm phân bổ headcount (chỉ tiêu nhân sự) cho các sáng kiến kỹ thuật, cần phải là một phần của các quyết định kỹ thuật lớn. Tôi sẽ nói về việc duy trì sự đồng thuận (alignment) giữa kỹ sư và manager ở phần sau của chương này, và một lần nữa khi chúng ta bàn về chiến lược ở Chương 3.

> #### Còn Các Architect Thì Sao? (What About Architects?)
>
> Ở một số công ty, "architect" (kiến trúc sư) là một bậc trên nhánh kỹ thuật của thang chức danh (job ladder). Ở những công ty khác, architect là những người thiết kế hệ thống ở mức trừu tượng, có con đường sự nghiệp riêng, tách biệt với con đường của các kỹ sư hiện thực hóa hệ thống. Trong cuốn sách này, tôi sẽ coi việc thiết kế phần mềm (software design) và kiến trúc (architecture) là một phần trong vai trò của một staff+ engineer, nhưng hãy lưu ý rằng điều này không phải lúc nào cũng đúng trong toàn ngành của chúng ta.

## Tại Sao Chúng Ta Cần Những Kỹ Sư Dẫn Dắt Các Dự Án Trải Dài Trên Nhiều Team? (WHY DO WE NEED ENGINEERS WHO LEAD PROJECTS THAT CROSS MULTIPLE TEAMS?)

Trong một thế giới lý tưởng, các team trong một tổ chức nên khớp vào nhau như những mảnh ghép hình (jigsaw puzzle), bao phủ mọi khía cạnh của bất kỳ dự án nào đang được triển khai. Cũng trong cái thế giới lý tưởng này, mọi người đều đang làm việc trên một dự án green-field (dự án mới tinh, làm từ đầu) tuyệt đẹp, không có ràng buộc nào từ trước hay hệ thống legacy (hệ thống cũ kế thừa) nào phải né tránh, và mỗi team đều toàn tâm toàn ý dành cho dự án đó. Ranh giới giữa các team rõ ràng và không gây tranh cãi. Thực ra, chúng ta đang khởi đầu với cái mà các tư vấn viên công nghệ ở Thoughtworks gọi là Inverse Conway Maneuver (Nước đi Conway Ngược): một tập hợp các team tương ứng chính xác với các thành phần của kiến trúc mong muốn. Những phần khó khăn của dự án không tưởng này khó chỉ vì chúng liên quan đến nghiên cứu và phát minh sâu sắc, hấp dẫn, và những người sở hữu chúng đều háo hức với thử thách kỹ thuật cùng vinh quang nghề nghiệp của việc giải quyết chúng.

> _**Giải thích:** "Định luật Conway" (Conway's Law) nói rằng cấu trúc của một hệ thống phần mềm sẽ phản chiếu cấu trúc giao tiếp của tổ chức tạo ra nó. "Inverse Conway Maneuver" là lật ngược lại: thay vì để cơ cấu tổ chức quyết định kiến trúc một cách bị động, ta chủ động thiết kế cơ cấu các team sao cho khớp với kiến trúc mà ta MUỐN có. "Green-field" nghĩa đen là "cánh đồng xanh chưa khai phá", ám chỉ dự án mới hoàn toàn, ngược với dự án "brown-field" phải kế thừa và chắp vá lên hệ thống cũ._

Tôi muốn làm việc trên cái dự án đó, còn bạn thì sao? Tiếc thay, thực tế lại có phần khác. Gần như chắc chắn rằng các team tham gia vào bất kỳ dự án liên-team (cross-team) nào cũng đã tồn tại từ trước khi dự án được hình thành và đang làm những việc khác, thậm chí có thể là những việc mà họ coi là quan trọng hơn. Họ sẽ phát hiện ra những phụ thuộc (dependency) ngoài dự kiến vào giữa chừng dự án. Ranh giới giữa các team của họ có những chỗ chồng lấn và những khoảng trống rò rỉ vào trong kiến trúc. Và những phần mờ mịt, khó nhằn của dự án không phải là những bài toán nghiên cứu thuật toán hấp dẫn: chúng liên quan đến việc lò dò chui sâu (spelunking) qua đống legacy code, thương lượng với những team bận rộn chẳng muốn thay đổi gì cả, và đoán định ý đồ của những kỹ sư đã rời đi từ nhiều năm trước.⁴ Ngay cả việc hiểu được cái gì cần phải thay đổi cũng có thể là một bài toán phức tạp, và không phải toàn bộ công việc đều có thể được biết rõ ngay từ đầu. Nếu nhìn kỹ vào tài liệu thiết kế (design documentation), bạn có thể phát hiện ra rằng nó trì hoãn hoặc nói cho qua (hand-wave) những quyết định then chốt vốn cần nhiều sự đồng thuận nhất.

> _**Giải thích:** "Spelunking" nghĩa đen là môn thám hiểm hang động—mò mẫm trong bóng tối qua những lối đi ngoằn ngoèo không biết dẫn tới đâu. Dân lập trình mượn từ này để chỉ việc lần mò, dò dẫm qua đống code cũ không tài liệu để hiểu nó làm gì. "Hand-wave" (vẫy tay) là thành ngữ chỉ việc nói lướt qua, lấp liếm một vấn đề khó mà không thật sự giải quyết nó, như thể chỉ vẫy tay cho qua chuyện._

Đó mới là mô tả dự án thực tế hơn. Dù bạn có cẩn thận đến mấy khi xếp chồng các team lên một dự án khổng lồ, vẫn sẽ có một số trách nhiệm rốt cuộc chẳng được ai sở hữu, và một số khác lại bị hai team cùng nhận. Thông tin không lưu thông được hoặc bị bóp méo trong quá trình diễn dịch và gây ra xung đột. Các team đưa ra những quyết định cực đại cục bộ tuyệt vời, còn các dự án phần mềm thì mắc kẹt.

Một cách để giữ cho một dự án tiếp tục tiến lên là có một người cảm thấy mình sở hữu toàn bộ dự án, thay vì chỉ sở hữu một trong các phần riêng lẻ của nó. Ngay cả trước khi dự án khởi động, người đó có thể xác định phạm vi (scope) công việc và xây dựng một bản đề xuất (proposal). Một khi dự án đã được triển khai, họ thường sẽ là tác giả hoặc đồng tác giả của bản thiết kế hệ thống ở mức cao (high-level system design) và là một đầu mối liên hệ chính cho nó. Họ duy trì một tiêu chuẩn kỹ thuật cao, dùng kinh nghiệm của mình để dự liệu các rủi ro và đặt ra những câu hỏi hóc búa. Họ cũng dành thời gian để mentor (cố vấn) hoặc coach (huấn luyện) một cách không chính thức—hoặc chỉ đơn giản là làm gương tốt—cho những người dẫn dắt (lead) các phần riêng lẻ của dự án. Khi dự án bị mắc kẹt, họ có đủ tầm nhìn để truy ra nguyên nhân và gỡ vướng (unblock) cho nó (sẽ nói thêm về điều này ở Chương 6). Bên ngoài dự án, họ kể câu chuyện về những gì đang diễn ra và lý do tại sao, "bán" tầm nhìn (vision) cho phần còn lại của công ty, và giải thích công việc này sẽ mở ra những khả năng gì cũng như dự án mới ảnh hưởng đến mọi người ra sao.

Tại sao các technical program manager (TPM) lại không thể làm việc xây dựng đồng thuận (consensus-building) và giao tiếp này? Chắc chắn là có một phần chồng lấn về trách nhiệm. Tuy nhiên, xét cho cùng, TPM chịu trách nhiệm về việc bàn giao (delivery), chứ không phải về thiết kế, và cũng không phải về chất lượng kỹ thuật. TPM đảm bảo dự án được hoàn thành đúng hạn, còn staff engineer thì đảm bảo nó được hoàn thành với các tiêu chuẩn kỹ thuật cao. Staff engineer chịu trách nhiệm đảm bảo các hệ thống tạo ra được vững chắc (robust) và ăn khớp tốt với bối cảnh công nghệ (technology landscape) của công ty. Họ thận trọng với nợ kỹ thuật (technical debt) và cảnh giác với bất cứ thứ gì sẽ trở thành một cái bẫy cho những người bảo trì (maintainer) các hệ thống đó trong tương lai. Sẽ là chuyện bất thường nếu TPM viết các bản thiết kế kỹ thuật hay thiết lập các tiêu chuẩn dự án cho việc kiểm thử (testing) hoặc review code, và không ai trông đợi họ phải đào sâu chui vào tận ruột gan của một hệ thống legacy để đưa ra phán quyết về việc team nào sẽ cần tích hợp (integrate) với nó. Khi một staff engineer và một TPM phối hợp ăn ý với nhau trong một dự án lớn, họ có thể trở thành một bộ đôi trong mơ.

---

⁴ Họ đã nghĩ gì vậy nhỉ? Đây có thực sự là điều họ định làm không? Tất nhiên, các team trong tương lai rồi cũng sẽ hỏi y như vậy về chính chúng ta.


## Tại Sao Chúng Ta Cần Những Kỹ Sư Có Ảnh Hưởng Tích Cực? (WHY DO WE NEED ENGINEERS WHO ARE A GOOD INFLUENCE?)

Phần mềm quan trọng. Các hệ thống phần mềm mà chúng ta xây dựng có thể ảnh hưởng đến sức khỏe và thu nhập của con người: danh sách các lỗi phần mềm (software bug) trên Wikipedia là một tài liệu đáng đọc, dù đọc xong thấy hơi rùng mình. Chúng ta đã học được từ những vụ rơi máy bay, những lần hệ thống điều phối xe cứu thương trục trặc, và những thiết bị y tế hoạt động sai rằng lỗi phần mềm và sự cố ngừng hoạt động (outage) có thể giết chết con người, và sẽ thật ngây thơ nếu cho rằng tương lai sẽ không có thêm những thảm họa liên quan đến phần mềm lớn hơn nữa.[^5] Chúng ta cần xem phần mềm là chuyện nghiêm túc.

Ngay cả khi rủi ro thấp hơn, chúng ta vẫn làm phần mềm vì một lý do nào đó. Trừ một vài ngoại lệ thiên về kiểu R&D (nghiên cứu và phát triển), các tổ chức kỹ thuật thường không tồn tại chỉ để xây dựng thêm công nghệ. Họ được lập ra để giải quyết một bài toán kinh doanh thực sự, hoặc để tạo ra thứ gì đó mà người ta sẽ muốn dùng. Và họ muốn đạt được điều đó với một mức chất lượng chấp nhận được, sử dụng tài nguyên một cách hiệu quả, và càng ít hỗn loạn càng tốt.

Tất nhiên, chất lượng, hiệu quả và trật tự còn lâu mới được đảm bảo, đặc biệt khi có deadline (hạn chót) tham gia vào. Khi làm "đúng cách" đồng nghĩa với làm chậm hơn, những nhóm nóng lòng muốn ship (phát hành) có thể bỏ qua khâu kiểm thử (testing), làm tắt (cut corners), hoặc duyệt code (code review) cho có lệ. Và tạo ra phần mềm tốt không hề dễ dàng hay theo bản năng. Các nhóm cần những người dày dạn (senior) đã mài giũa kỹ năng của mình, đã chứng kiến cái gì thành công và cái gì thất bại, và sẽ chịu trách nhiệm tạo ra phần mềm chạy được.

Chúng ta học được điều gì đó từ mỗi dự án, nhưng mỗi người chỉ có một số lượng trải nghiệm hữu hạn để chiêm nghiệm. Điều đó nghĩa là chúng ta cũng cần học từ sai lầm và thành công của nhau. Những thành viên ít kinh nghiệm hơn trong nhóm có thể chưa bao giờ chứng kiến phần mềm tốt được tạo ra như thế nào, hoặc có thể xem việc viết ra code là kỹ năng quan trọng duy nhất trong kỹ thuật phần mềm. Những kỹ sư dày dạn hơn có thể tạo tác động to lớn bằng cách thực hiện các buổi review code và design, cung cấp các best practice (thông lệ tốt nhất) về kiến trúc, và tạo ra những công cụ (tooling) giúp mọi người làm nhanh hơn và an toàn hơn.

Staff engineer là hình mẫu (role model). Manager có thể chịu trách nhiệm thiết lập văn hóa trong nhóm của họ, áp đặt hành vi tốt, và đảm bảo các tiêu chuẩn được tuân thủ. Nhưng các chuẩn mực kỹ thuật (engineering norm) lại được định hình bởi hành vi của những kỹ sư được tôn trọng nhất trong dự án. Dù tiêu chuẩn có nói gì đi nữa, nếu những kỹ sư senior nhất không viết test, bạn sẽ không bao giờ thuyết phục được những người còn lại làm điều đó. Những chuẩn mực này vượt ra ngoài phạm vi ảnh hưởng kỹ thuật: chúng còn mang tính văn hóa. Khi những người senior công khai tôn vinh công sức của người khác, đối xử với nhau bằng sự tôn trọng, và đặt những câu hỏi để làm rõ vấn đề, thì những người còn lại cũng dễ làm theo hơn. Khi những kỹ sư mới vào nghề (early-career) tôn trọng một ai đó như mẫu kỹ sư mà họ muốn "lớn lên để trở thành", đó là một động lực mạnh mẽ để họ hành xử giống như người đó. (Chương 7 sẽ khám phá việc nâng tầm cả tổ chức của bạn bằng cách trở thành một hình mẫu.)

Có lẽ giờ đây bạn đã bị thuyết phục rằng kỹ sư nên làm những việc mang tính bức-tranh-toàn-cảnh, dự-án-lớn, có-ảnh-hưởng-tích-cực này, nhưng vấn đề nằm ở đây: họ không thể làm chúng chồng lên khối lượng công việc viết code của một kỹ sư senior. Bất kỳ giờ nào bạn dành để viết chiến lược (strategy), review thiết kế dự án, hay thiết lập tiêu chuẩn, thì đó là giờ bạn không viết code, không thiết kế hệ thống mới, hay không làm phần lớn những việc mà một kỹ sư phần mềm có thể bị đánh giá dựa trên đó. Nếu những kỹ sư senior nhất của một công ty cứ viết code suốt cả ngày, thì codebase (kho mã nguồn) sẽ được hưởng lợi từ kỹ năng của họ, nhưng công ty sẽ bỏ lỡ những điều mà chỉ họ mới làm được. Kiểu lãnh đạo kỹ thuật (technical leadership) này cần phải là một phần trong bản mô tả công việc của người đảm nhận nó. Nó không phải là thứ làm xao nhãng công việc: nó chính là công việc.

## Đủ Triết Lý Rồi. Vậy Công Việc Của Tôi Là Gì? (Enough Philosophy. What's My Job?)

Chi tiết của một vai trò staff engineer sẽ khác nhau tùy nơi. Tuy vậy, có một số đặc điểm của công việc mà tôi cho là khá nhất quán. Tôi sẽ trình bày chúng ở đây, và phần còn lại của cuốn sách sẽ xem chúng như những tiên đề (axiom).

### Bạn Không Phải Là Manager, Nhưng Bạn Là Một Leader (YOU'RE NOT A MANAGER, BUT YOU ARE A LEADER)

Trước tiên hãy nói điều quan trọng nhất: staff engineering là một vai trò lãnh đạo (leadership role). Một staff engineer thường có cùng cấp bậc thâm niên (seniority) với một line manager (quản lý trực tiếp một nhóm). Một principal engineer thường có cấp bậc thâm niên ngang với một director (giám đốc). Là một staff+ engineer, bạn là đối tác tương đương của một manager cùng cấp, và bạn được kỳ vọng phải là "người lớn trong phòng" (the grown-up in the room) y như họ. Bạn thậm chí có thể nhận ra rằng mình còn senior hơn và nhiều kinh nghiệm hơn một số manager trong tổ chức của bạn. Bất cứ khi nào có cảm giác kiểu "ai đó nên làm gì đó ở đây đi", thì có khả năng hợp lý rằng cái "ai đó" ấy chính là bạn.

> _**Giải thích:** "The grown-up in the room" là một thành ngữ tiếng Anh, ý chỉ người chín chắn, điềm tĩnh và có trách nhiệm nhất trong một tập thể — người mà mọi người ngầm trông cậy để giữ mọi thứ đi đúng hướng khi tình huống trở nên rối ren, giống như người lớn duy nhất giữa một phòng đầy trẻ con._

Liệu bạn có nhất thiết phải là một leader? Các kỹ sư cấp trung (midlevel) đôi khi hỏi tôi rằng họ có thực sự cần giỏi cái "thứ con-người-mềm-mại-mơ-hồ đó" để tiến xa hơn hay không. Chẳng phải kỹ năng kỹ thuật là đủ rồi sao? Nếu bạn thuộc kiểu người đến với kỹ thuật phần mềm vì bạn muốn làm công việc thiên về kỹ thuật và không thích trò chuyện với người khác, thì việc nghề nghiệp của bạn đâm vào bức tường này có thể khiến bạn thấy bất công. Nhưng nếu bạn muốn tiếp tục phát triển, việc cắm sâu vào công nghệ chỉ có thể đưa bạn đi đến một mức nào đó mà thôi. Hoàn thành những điều lớn lao hơn đồng nghĩa với việc làm việc cùng những nhóm người lớn hơn — và điều đó cần một bộ kỹ năng rộng hơn.

Khi mức lương (compensation) của bạn tăng lên và thời gian của bạn ngày càng trở nên đắt đỏ hơn, công việc bạn làm được kỳ vọng phải có giá trị hơn và tạo tác động lớn hơn. Phán đoán kỹ thuật (technical judgment) của bạn sẽ cần bao hàm cả thực tế kinh doanh và việc liệu một dự án bất kỳ có đáng để làm hay không. Khi bạn tăng dần về thâm niên, bạn sẽ đảm nhận những dự án lớn hơn, những dự án không thể thành công nếu thiếu sự hợp tác, giao tiếp và đồng thuận (alignment); những giải pháp xuất sắc của bạn sẽ chỉ khiến bạn bực bội nếu bạn không thuyết phục được những người khác trong nhóm rằng con đường của bạn mới là con đường đúng đắn nên đi. Và dù bạn muốn hay không, bạn vẫn sẽ là một hình mẫu: những kỹ sư khác sẽ nhìn vào những người có chức danh (job title) lớn để hiểu cách hành xử ra sao. Vậy nên, không: bạn không thể tránh khỏi việc trở thành một leader.

Tuy nhiên, staff engineer lãnh đạo theo cách khác với manager. Một staff engineer thường không có cấp dưới trực tiếp (direct report). Dù họ tham gia vào và đầu tư công sức cho việc phát triển kỹ năng kỹ thuật của các kỹ sư xung quanh, họ không chịu trách nhiệm quản lý hiệu suất (performance) của ai, hay phê duyệt đơn nghỉ phép hoặc chi phí. Họ không thể sa thải hay thăng chức (promote) ai — mặc dù các manager của từng nhóm cục bộ nên coi trọng ý kiến của họ về kỹ năng và sản phẩm đầu ra của các thành viên khác. Tác động của họ diễn ra theo những cách khác.

Lãnh đạo đến dưới nhiều hình thức mà có thể bạn không nhận ra ngay đó là lãnh đạo. Nó có thể đến từ việc thiết kế các giải pháp "happy path" (lối đi suôn sẻ — kịch bản lý tưởng khi mọi thứ diễn ra đúng như mong đợi) giúp bảo vệ những kỹ sư khác khỏi các lỗi thường gặp. Nó có thể đến từ việc review code và design của các kỹ sư khác theo cách giúp nâng cao sự tự tin và kỹ năng của họ, hoặc từ việc chỉ ra rằng một bản đề xuất thiết kế không đáp ứng được một nhu cầu kinh doanh thực sự nào đó. Dạy dỗ (teaching) là một hình thức lãnh đạo. Lặng lẽ nâng tầm trình độ của mọi người là lãnh đạo. Thiết lập định hướng kỹ thuật (technical direction) là lãnh đạo. Cuối cùng, có cả việc sở hữu danh tiếng là một nhà công nghệ (technologist) xuất chúng, đủ để truyền cảm hứng khiến người khác tin tưởng và đi theo kế hoạch của bạn chỉ đơn giản vì họ tin bạn. Nếu điều đó nghe giống bạn, thì đoán xem? Bạn chính là một leader.

> **Đúng Vậy, Bạn Có Thể Là Người Hướng Nội. Không, Bạn Không Được Phép Là Một Kẻ Khó Ưa. (Yes, You Can Be an Introvert. No, You Can't Be a Jerk.)**
>
> Ý tưởng về việc "trở thành một leader" có thể khiến nhiều người cảm thấy hơi e dè. Đừng lo: không phải mọi staff engineer và principal engineer đều cần phải là kiểu "người-của-mọi-người" (people person). Staff engineering có rất nhiều chỗ cho người hướng nội (introvert) — và ngay cả những kỹ sư trầm lặng nhất cũng có thể thiết lập một định hướng kỹ thuật mạnh mẽ thông qua phán đoán và ảnh hưởng tích cực của họ. Bạn không cần phải thích ở giữa đám đông mới làm một leader giỏi được. Tuy nhiên, bạn buộc phải là một hình mẫu, và bạn buộc phải đối xử tử tế với mọi người.
>
> Thậm chí nhiều người trong chúng ta còn có những câu chuyện về "anh kỹ sư nọ" bị đẩy dạt vào một góc chỉ vì anh ta quá khó chịu đến mức chẳng ai chịu nổi. Văn hóa công nghệ (tech culture) của thập niên 1980 và 1990, mà điển hình là những cuộc tranh luận trên Usenet và những nơi tương tự, từng tán dương cái hình ảnh quen thuộc về một kỹ sư phần mềm khó tính, khó chịu, mà đồng nghiệp không những dung túng cho hành vi của anh ta mà thậm chí còn đưa ra những quyết định kỹ thuật kỳ quặc chỉ để khỏi phải dây dưa với anh ta. Tuy nhiên, ngày nay, một kỹ sư như vậy lại là một gánh nặng (liability). Dù sản phẩm đầu ra của anh ta có là gì đi nữa, thật khó tưởng tượng nổi làm sao một người lại có thể đáng giá đến mức bù lại được phần sản lượng và sự phát triển bị giảm sút của các kỹ sư khác, cùng những dự án thất bại khi anh kỹ sư đó không chịu hợp tác xuyên nhóm. Chọn những người này làm hình mẫu có thể làm rối tung cả một tổ chức.
>
> _**Giải thích:** Usenet là một hệ thống thảo luận trực tuyến phân tán ra đời từ năm 1980, được xem như tiền thân của các diễn đàn (forum) hiện đại — nơi các nhóm kỹ sư và dân kỹ thuật thời kỳ đầu của Internet trao đổi, tranh luận, đôi khi rất gay gắt._
>
> Nếu bạn nghi ngờ rằng đồng nghiệp sẽ nghĩ cái sidebar (hộp bên lề) này đang nói về bạn, hãy xem qua _Kind Engineering_, nơi Evan Smith, SRE manager (quản lý kỹ sư về độ tin cậy của hệ thống) tại Squarespace, đưa ra những lời khuyên cụ thể về cách trở thành một đồng nghiệp tử tế một cách chủ động. Bạn sẽ ngạc nhiên về việc mình có thể xoay chuyển cái danh tiếng "khó làm việc cùng" nhanh đến mức nào.

### Bạn Đang Ở Trong Một Vai Trò "Kỹ Thuật" (YOU'RE IN A "TECHNICAL" ROLE)

Staff engineering là một vai trò lãnh đạo, nhưng nó cũng là một vai trò mang tính chuyên môn sâu. Nó cần nền tảng kỹ thuật cùng những kỹ năng và bản năng vốn đến từ kinh nghiệm làm kỹ thuật. Để trở thành một người có ảnh hưởng tích cực, bạn cần đặt ra những tiêu chuẩn cao cho việc thế nào là kỹ thuật xuất sắc, và làm gương cho chúng khi bạn xây dựng một thứ gì đó. Những buổi review code hay design của bạn nên có tính hướng dẫn (instructive) cho đồng nghiệp và nên làm cho codebase hay kiến trúc (architecture) của bạn tốt hơn. Khi bạn đưa ra các quyết định kỹ thuật, bạn cần hiểu được các đánh đổi (trade-off) và giúp người khác cũng hiểu được chúng. Bạn cần có khả năng đào sâu vào chi tiết khi cần thiết, đặt đúng câu hỏi, và hiểu được câu trả lời. Khi tranh luận cho một hướng hành động cụ thể, hay một sự thay đổi cụ thể trong văn hóa kỹ thuật, bạn cần biết rõ mình đang nói về cái gì. Vậy nên bạn buộc phải có một nền tảng kỹ năng kỹ thuật vững chắc.

Điều này không nhất thiết có nghĩa là bạn sẽ viết nhiều code. Ở cấp độ này, mục tiêu của bạn là giải quyết vấn đề một cách hiệu quả, và việc lập trình thường sẽ không phải là cách dùng thời gian tối ưu nhất của bạn. Có thể sẽ hợp lý hơn nếu bạn nhận lấy phần việc thiết kế hoặc lãnh đạo mà chỉ bạn mới làm được, và để người khác lo việc lập trình. Staff engineer thường nhận lấy những bài toán mơ hồ, rối rắm, khó nhằn và làm vừa đủ trên chúng để biến chúng thành thứ mà một người khác có thể xử lý được. Một khi bài toán đã trở nên khả thi (tractable), nó trở thành một cơ hội phát triển cho những kỹ sư ít kinh nghiệm hơn (đôi khi có sự hỗ trợ từ staff engineer).

Với một số staff engineer, việc đào sâu (deep dive) xuyên qua các codebase vẫn sẽ là công cụ hiệu quả nhất để giải quyết nhiều vấn đề. Với những người khác, việc viết tài liệu có thể cho kết quả tốt hơn, hoặc trở thành bậc thầy về phân tích dữ liệu (data analysis), hoặc có một số lượng đáng sợ các cuộc họp one-on-one (1:1 — họp trực tiếp một-một). Điều quan trọng là các vấn đề được giải quyết, chứ không phải bằng cách nào.[^6]

[^5]: Bài luận "We Are Not Special" của Hillel Wayne chỉ ra rằng rất nhiều giải pháp kỹ thuật mà trước đây vốn liên quan đến việc tinh chỉnh tỉ mỉ các thiết bị vật lý thì nay lại được làm bằng một "software kludge" (giải pháp phần mềm chắp vá, tạm bợ) thay thế. Tôi thực sự lúc nào cũng ngạc nhiên rằng cho đến nay chúng ta đã có quá ít tai nạn chết người nghiêm trọng do phần mềm gây ra. Tôi không muốn phải trông cậy vào việc chúng ta cứ tiếp tục gặp may như vậy.

[^6]: Đây là lý do tôi không thích chuyện cho các staff engineer giàu kinh nghiệm làm phỏng vấn lập trình (coding interview). Nếu bạn đã lên đến cấp độ này, thì hoặc là bạn lập trình giỏi, hoặc là bạn đã học được cách giải quyết các vấn đề kỹ thuật bằng những "cơ bắp" khác của mình. Cái quan trọng là kết quả đạt được.


## Bạn Hướng Tới Việc Tự Chủ (YOU AIM TO BE AUTONOMOUS)

Khi mới bắt đầu sự nghiệp với tư cách kỹ sư, có lẽ manager của bạn đã chỉ cho bạn biết phải làm gì và tiếp cận công việc đó ra sao. Ở cấp senior, có thể manager của bạn tư vấn cho bạn về việc vấn đề nào quan trọng cần giải quyết, rồi để bạn tự tìm cách xử lý. Ở các cấp staff+, manager của bạn vẫn nên mang thông tin đến cho bạn và chia sẻ context (bối cảnh, ngữ cảnh), nhưng chính bạn cũng phải nói cho họ biết điều gì là quan trọng, nhiều ngang với việc họ làm điều đó cho bạn. Như Sabrina Leandro, principal engineer tại Intercom, đặt câu hỏi: "Vậy là bạn biết mình lẽ ra phải làm những việc có tác động lớn và giá trị. Nhưng bạn tìm cái backlog (danh sách công việc tồn đọng) thần kỳ chứa toàn việc có impact (tác động) cao mà bạn nên làm đó ở đâu?" Câu trả lời của cô: "Bạn tự tạo ra nó!"

Là một người ở cấp cao trong tổ chức, nhiều khả năng bạn sẽ bị kéo theo nhiều hướng khác nhau. Việc bảo vệ và sắp xếp quỹ thời gian của mình là tùy thuộc vào bạn. Mỗi tuần chỉ có một số giờ hữu hạn (xem Chương 4). Bạn được quyền chọn cách sử dụng chúng. Nếu ai đó nhờ bạn làm một việc gì đó, bạn sẽ đem chuyên môn của mình vào quyết định ấy. Bạn sẽ cân nhắc mức độ ưu tiên, lượng thời gian phải bỏ ra, và những lợi ích — bao gồm cả mối quan hệ mà bạn muốn duy trì với người đã nhờ bạn giúp đỡ — rồi bạn sẽ tự đưa ra quyết định của riêng mình. Nếu CEO hay một nhân vật có thẩm quyền nào đó tại chỗ nói với bạn rằng họ cần một việc được hoàn thành, bạn sẽ dành cho điều đó trọng lượng thích đáng. Nhưng tự chủ (autonomy) đòi hỏi trách nhiệm. Nếu việc họ nhờ bạn làm hóa ra lại có hại, bạn có trách nhiệm phải lên tiếng. Đừng lẳng lặng để một thảm họa diễn ra. (Tất nhiên, nếu muốn được lắng nghe, bạn sẽ phải gây dựng được một danh tiếng là người đáng tin cậy và chính xác.)

## Bạn Thiết Lập Định Hướng Kỹ Thuật (YOU SET TECHNICAL DIRECTION)

Với tư cách một technical leader (người dẫn dắt về mặt kỹ thuật), một phần vai trò của staff engineer là đảm bảo tổ chức có một technical direction (định hướng kỹ thuật) tốt. Nằm bên dưới sản phẩm hoặc dịch vụ mà tổ chức của bạn cung cấp là cả một loạt quyết định kỹ thuật: architecture (kiến trúc hệ thống) của bạn, các hệ thống lưu trữ, các công cụ và framework mà bạn sử dụng, v.v. Dù những quyết định này được đưa ra ở cấp một team, hay xuyên suốt nhiều team hoặc toàn bộ các tổ chức, thì một phần công việc của bạn là đảm bảo rằng chúng được đưa ra, được đưa ra một cách đúng đắn, và được ghi chép lại. Công việc ở đây không phải là tự mình nghĩ ra tất cả (hay thậm chí không nhất thiết phải nghĩ ra bất kỳ!) khía cạnh nào của technical direction, mà là đảm bảo có một giải pháp đã được nhất trí, được hiểu rõ, và giải quyết được đúng những vấn đề mà nó đặt ra để giải quyết.

## Bạn Giao Tiếp Thường Xuyên Và Hiệu Quả (YOU COMMUNICATE OFTEN AND WELL)

Bạn càng lên cấp cao, bạn sẽ càng phải dựa vào kỹ năng giao tiếp tốt. Gần như mọi việc bạn làm đều sẽ liên quan đến việc truyền tải thông tin từ não bạn sang não người khác và ngược lại. Bạn càng giỏi trong việc khiến mình được hiểu đúng, công việc của bạn sẽ càng dễ dàng hơn.

## Hiểu Vai Trò Của Bạn (Understanding Your Role)

Những tiên đề (axiom) đó hẳn sẽ giúp bạn bắt đầu định nghĩa vai trò của mình, nhưng bạn sẽ nhận ra rằng chúng bỏ qua khá nhiều chi tiết triển khai! Sự thật là công việc hằng ngày của một staff engineer này có thể trông rất khác so với của một staff engineer khác. Thực tế vai trò của bạn sẽ phụ thuộc vào quy mô và nhu cầu của công ty hay tổ chức của bạn, và cũng sẽ chịu ảnh hưởng từ phong cách làm việc cùng những sở thích cá nhân của bạn. Sự khác biệt này có nghĩa là sẽ rất khó để so sánh công việc của bạn với công việc của những staff engineer xung quanh bạn hoặc ở các công ty khác. Vì vậy, trong phần này, chúng ta sẽ mổ xẻ một số thuộc tính dễ biến đổi hơn của vai trò.

Hãy bắt đầu với reporting chain (chuỗi báo cáo — bạn báo cáo công việc lên ai).

### Bạn Ngồi Ở Đâu Trong Tổ Chức? (WHERE IN THE ORGANIZATION DO YOU SIT?)

Ngành của chúng ta vẫn chưa thống nhất được một mô hình chuẩn nào về việc các staff+ engineer báo cáo (report) như thế nào vào phần còn lại của tổ chức kỹ thuật. Một số công ty để các kỹ sư cấp cao nhất của họ báo cáo lên một chief architect (kiến trúc sư trưởng) hoặc văn phòng của CTO; số khác lại phân họ về cho các director (giám đốc) của những tổ chức khác nhau, cho các manager ở những cấp khác nhau, hoặc một sự pha trộn của tất cả những phương án trên. Ở đây không có một câu trả lời đúng duy nhất, nhưng có thể có rất nhiều câu trả lời sai, tùy thuộc vào điều bạn đang cố gắng đạt được.

Reporting chain (xem ví dụ trong Hình 1-3) sẽ ảnh hưởng đến mức độ hỗ trợ mà bạn nhận được, những thông tin mà bạn được biết, và trong nhiều trường hợp, cách bạn được nhìn nhận bởi các đồng nghiệp ngoài nhóm của mình.

_(Hình 1-3: Các staff+ engineer báo cáo ở những cấp khác nhau trong hệ thống phân cấp của tổ chức. Ngay cả khi tất cả những kỹ sư này đều ở cùng một cấp thâm niên, thì A sẽ thấy dễ dàng hơn nhiều trong việc nắm được context của tổ chức và tham gia vào các cuộc trao đổi ở cấp director so với D.)_

#### Báo cáo "cao" (Reporting "high")

Báo cáo "cao" trong sơ đồ tổ chức (org chart), chẳng hạn báo cáo lên một director hoặc VP (phó chủ tịch), sẽ cho bạn một góc nhìn rộng. Thông tin bạn nhận được sẽ ở tầm cao và có sức tác động lớn, và những vấn đề bạn được nhờ giải quyết cũng vậy. Nếu bạn báo cáo cho một người cấp cao rất giỏi, thì việc quan sát họ ra quyết định, điều hành các cuộc họp, hay chèo lái qua một cuộc khủng hoảng có thể là một trải nghiệm học hỏi độc đáo và quý giá.

Tuy vậy, có lẽ bạn sẽ nhận được ít thời gian của manager hơn nhiều so với khi bạn có một manager tại chỗ (local manager). Manager của bạn có thể ít nhìn thấy được công việc của bạn hơn, và do đó có thể không thể vận động ủng hộ (advocate) cho bạn hay giúp bạn phát triển. Một kỹ sư làm việc sát sao với một team duy nhất nhưng lại báo cáo cho một director có thể cảm thấy bị tách rời khỏi phần còn lại của team, hoặc có thể kéo sự chú ý của director vào những bất đồng cục bộ lẽ ra nên được giải quyết ở cấp team.

Nếu bạn thấy rằng manager của mình không sẵn có, không có thời gian để hiểu công việc bạn làm, hoặc bị kéo vào những quyết định kỹ thuật ở tầng thấp vốn không phải là cách dùng thời gian hợp lý của họ, thì hãy cân nhắc rằng có thể bạn sẽ hạnh phúc hơn với một manager mà trọng tâm công việc của họ phù hợp hơn với bạn.

#### Báo cáo "thấp" (Reporting "low")

Báo cáo cho một manager ở vị trí thấp hơn trong org chart mang đến những lợi thế và bất lợi riêng của nó. Nhiều khả năng bạn sẽ nhận được sự chú ý tập trung hơn từ manager của mình, và bạn cũng dễ có một người vận động ủng hộ (advocate) cho mình hơn. Nếu bạn thích tập trung vào một mảng kỹ thuật duy nhất, bạn có thể được hưởng lợi từ việc làm việc với một manager gần gũi với mảng đó.

Nhưng một kỹ sư được phân về một team duy nhất có thể thấy khó gây ảnh hưởng lên toàn bộ tổ chức. Dù muốn hay không, con người vẫn để tâm đến địa vị, thứ bậc — và các reporting chain. Bạn nhiều khả năng sẽ có ít ảnh hưởng hơn hẳn nếu bạn báo cáo cho một line manager (quản lý trực tiếp). Thông tin bạn nhận được cũng có xu hướng bị lọc nhiều hơn và xoay quanh các vấn đề của riêng team cụ thể đó. Nếu manager của bạn không có quyền tiếp cận một mẩu thông tin nào đó, thì gần như chắc chắn bạn cũng sẽ không có.

Báo cáo cho một line manager cũng có thể đồng nghĩa với việc bạn đang báo cáo cho một người ít kinh nghiệm hơn bạn. Bản thân điều đó không phải là vấn đề, nhưng bạn có thể có ít thứ để học từ manager của mình hơn, và họ có thể không giúp ích được cho việc phát triển sự nghiệp: nhiều khả năng họ sẽ không biết cách giúp bạn. Tất cả những điều này có thể vẫn ổn nếu một số nhu cầu cần được quản lý của bạn đang được đáp ứng từ những nơi khác.⁷ Cụ thể, nếu bạn đang báo cáo cho một người ở vị trí thấp trong hệ thống phân cấp của tổ chức, hãy chắc chắn duy trì các cuộc họp skip-level với manager của manager bạn (sếp của sếp).⁸ Hãy tìm cách giữ kết nối với các mục tiêu của tổ chức.

Nếu bạn và manager của mình có những quan điểm khác nhau về việc bạn có thể phát huy hiệu quả nhất bằng cách nào, điều đó có thể gây ra căng thẳng. Bạn có thể rơi vào trường hợp vấn đề "cực đại cục bộ" (local maximum) mà tôi đã đề cập trước đó, khi manager của bạn muốn bạn làm việc về mối quan tâm quan trọng nhất của team, trong khi lại có những vấn đề lớn hơn nhiều bên trong tổ chức đang cần đến bạn hơn. Sẽ khó để một cuộc tranh luận về kỹ thuật hay về việc sắp xếp ưu tiên diễn ra trên một sân chơi thực sự bình đẳng khi một người đang chịu trách nhiệm về đánh giá hiệu suất (performance rating) và mức lương thưởng (compensation) của người kia. Nếu bạn thấy những cuộc tranh cãi kiểu này xảy ra thường xuyên, bạn có thể nên vận động để được báo cáo lên một cấp cao hơn.

> _**Giải thích — "cực đại cục bộ" (local maximum):** Hình dung bạn đang leo núi trong sương mù và chỉ thấy được vùng đất quanh chân mình. Bạn leo lên đỉnh ngọn đồi gần nhất rồi tưởng mình đã lên cao nhất — nhưng thực ra ngay bên cạnh còn một ngọn núi cao hơn nhiều mà bạn không thấy. Trong công việc, "local maximum" là khi bạn dồn sức tối ưu cho vấn đề tốt nhất của riêng team mình mà bỏ lỡ những vấn đề lớn hơn nhiều của cả tổ chức._

---

⁷ Tôi gợi ý bạn đọc bài viết của Lara Hogan về việc xây dựng một "manager Voltron".

> _**Giải thích — "manager Voltron":** Voltron là một robot khổng lồ trong phim hoạt hình, ghép lại từ nhiều con robot nhỏ (mỗi con là một con sư tử máy) để tạo thành một thực thể mạnh mẽ duy nhất. Ý của Lara Hogan là: thay vì trông chờ một người manager đáp ứng được mọi nhu cầu của bạn (cố vấn sự nghiệp, hỗ trợ kỹ thuật, vận động ủng hộ...), hãy ghép nhiều người khác nhau — mỗi người đáp ứng một mảng — lại thành một "hội đồng cố vấn" tổng hợp cho riêng bạn._

⁸ Nếu các cuộc họp skip-level không phổ biến ở công ty bạn, có thể bạn cần nói rõ rằng bạn không có ý định ngầm hạ bệ hay "mách lẻo" về manager của mình; bạn muốn hiểu các ưu tiên của nhóm rộng hơn và tạo những mối kết nối có thể giúp bạn tạo ra tác động lớn nhất. Lý tưởng nhất là manager của bạn sẽ hiểu được giá trị của các cuộc họp skip-level và giúp bạn sắp xếp chúng.

### Scope Của Bạn Là Gì? (WHAT'S YOUR SCOPE?)

Reporting chain của bạn nhiều khả năng sẽ ảnh hưởng đến scope (phạm vi công việc/trách nhiệm) của bạn: tức là lĩnh vực (domain), team, hoặc các team mà bạn để tâm sát sao và có một phần trách nhiệm đối với chúng, ngay cả khi bạn không nắm giữ bất kỳ vai trò lãnh đạo chính thức nào trong lĩnh vực đó.

Bên trong scope của mình, bạn nên có một mức độ ảnh hưởng nào đó lên các mục tiêu ngắn hạn và dài hạn. Bạn nên nắm được những quyết định lớn đang được đưa ra. Bạn nên có chính kiến về các thay đổi và đại diện cho những người không có đủ sức nặng (leverage) để ngăn chặn những quyết định kỹ thuật tồi tệ gây ảnh hưởng đến họ. Bạn nên suy nghĩ về việc làm thế nào để nuôi dưỡng và phát triển thế hệ senior engineer và staff engineer kế tiếp, đồng thời nên để ý và đề xuất những dự án cũng như cơ hội có thể giúp họ trưởng thành.

Trong một số trường hợp, manager của bạn có thể kỳ vọng bạn dành phần lớn kỹ năng và năng lượng của mình để giải quyết những vấn đề nằm trong domain của họ. Trong những trường hợp khác, một team có thể chỉ là một "căn cứ" (home base) trong khi bạn dành một phần thời gian của mình cho các "đám cháy" (fires — sự cố cấp bách) hoặc cơ hội ở những nơi khác trong tổ chức. Nếu bạn báo cáo cho một director, có thể có một giả định ngầm rằng bạn vận hành ở tầm cao và gắn kết công việc của mọi thứ đang diễn ra trong tổ chức lại với nhau, hoặc bạn có thể được phân bổ một cách tường minh vào một tập con nào đó trong các team hay các mảng công nghệ của director. Hãy làm rõ xem đó là trường hợp nào.

Hãy sẵn sàng bỏ qua scope của mình khi có khủng hoảng: chẳng hạn, không có cái gọi là "không phải việc của tôi" trong một outage (sự cố ngừng dịch vụ). Bạn cũng nên có một mức độ thoải mái nhất định với việc bước ra ngoài trải nghiệm hằng ngày của mình, dẫn dắt khi cần, học những gì cần học, và sửa những gì cần sửa. Một phần giá trị của một staff engineer chính là việc bạn không chỉ "ở yên trong làn đường của mình" (don't stay in your lane).

Dù vậy, tôi vẫn khuyên bạn nên xác định thật rõ scope của mình là gì, ngay cả khi nó chỉ là tạm thời và có thể thay đổi.

#### Scope quá rộng (A scope too broad)

Nếu scope của bạn quá rộng (hoặc không được định nghĩa), thì có một vài kiểu thất bại (failure mode) có thể xảy ra.

Thiếu tác động (Lack of impact)
Nếu bất cứ điều gì cũng có thể trở thành vấn đề của bạn, thì rất dễ để mọi thứ đều trở thành vấn đề của bạn, đặc biệt nếu bạn đang ở trong một tổ chức có ít người cấp cao hơn so với nhu cầu thực tế của nó. Sẽ luôn có một "side quest" (nhiệm vụ phụ) khác: thực tế, quá dễ để tạo ra một vai trò mà toàn bộ chỉ là side quest, không có mục tiêu thực sự nào cả.⁹ Hãy cẩn thận với việc dàn trải bản thân quá mỏng. Bạn có thể kết thúc mà không có một câu chuyện xuyên suốt (narrative) nào về công việc của mình để khiến bạn (và bất kỳ ai đã tuyển bạn) cảm thấy rằng bạn đã đạt được một điều gì đó.

Trở thành nút thắt cổ chai (Becoming a bottleneck)
Khi có một người cấp cao được xem là người làm mọi thứ, thì cái lệ ấy có thể trở thành: họ cần phải có mặt trong phòng cho mọi quyết định. Thay vì làm tổ chức của bạn tăng tốc, rốt cuộc bạn lại làm nó chậm lại, bởi vì họ không thể xoay xở được nếu thiếu bạn.

Mệt mỏi vì ra quyết định (Decision fatigue)
Nếu bạn thoát được cái bẫy cố làm mọi thứ, thì bạn sẽ phải chịu một chi phí thường trực là việc quyết định nên làm những việc nào. Tôi sẽ bàn về việc lựa chọn công việc của bạn ở Chương 4.

Thiếu vắng các mối quan hệ (Missing relationships)
Nếu bạn làm việc với một tập rất rộng các team, sẽ khó hơn để có đủ sự tiếp xúc thường xuyên nhằm xây dựng những kiểu quan hệ thân thiện vốn giúp công việc trở nên dễ hoàn thành hơn (và khiến công việc trở nên thú vị hơn!). Các kỹ sư khác cũng chịu thiệt: họ không nhận được kiểu mentorship (sự dìu dắt) và hỗ trợ vốn đến từ việc có một staff engineer "tại chỗ" (local) tham gia vào công việc của họ.

Thật khó để vận hành trong một môi trường làm việc nơi mà bạn có thể làm bất cứ điều gì theo đúng nghĩa đen. Tốt hơn là hãy chọn một mảng, xây dựng ảnh hưởng, và đạt được một số thành công ở đó. Hãy dành thời gian của bạn để giải quyết trọn vẹn một số vấn đề. Rồi sau đó, nếu bạn đã sẵn sàng, hãy chuyển sang một mảng khác.

#### Scope quá hẹp (A scope too narrow)

Cũng hãy cẩn thận với việc tự đặt scope cho mình quá hẹp. Một ví dụ thường gặp là khi một staff engineer là thành viên của một team duy nhất, báo cáo cho một line manager. Các manager có thể thực sự thích điều này — họ có được một kỹ sư rất nhiều kinh nghiệm, người có thể đảm nhận một tỷ lệ lớn công việc thiết kế và lập kế hoạch kỹ thuật, và có lẽ còn đóng vai trò technical leader hoặc team lead cho một dự án. Một số kỹ sư cũng sẽ rất thích điều này: nó có nghĩa là bạn được đào thật sâu vào các công nghệ và vấn đề của team, đồng thời hiểu được tất cả các sắc thái tinh tế. Nhưng hãy đề phòng những rủi ro của một scope quá hẹp:

Thiếu tác động (Lack of impact)
Hoàn toàn có khả năng bạn dành toàn bộ thời gian của mình cho một thứ vốn không cần đến chuyên môn và sự tập trung của một staff engineer. Nếu bạn chọn đào thật sâu vào một team hoặc một công nghệ duy nhất, thì đó nên là một thành phần cốt lõi (core component), một team trọng yếu (mission-critical), hoặc một thứ gì đó khác cực kỳ quan trọng đối với công ty.

Chi phí cơ hội (Opportunity cost)
Kỹ năng của các staff engineer thường có nhu cầu rất cao. Nếu bạn được phân về một team duy nhất, bạn có thể không phải là người được nghĩ đến đầu tiên cho việc giải quyết một vấn đề ở nơi khác trong tổ chức, hoặc manager của bạn có thể không sẵn lòng "buông" bạn ra.

Làm lu mờ các kỹ sư khác (Overshadowing other engineers)
Một scope hẹp có thể đồng nghĩa với việc không có đủ công việc để giữ bạn bận rộn, và rằng bạn có thể làm lu mờ những người ít kinh nghiệm hơn cũng như tước đi cơ hội học hỏi của họ. Nếu bạn luôn có thời gian để trả lời tất cả các câu hỏi và ôm lấy tất cả những vấn đề hóc búa, thì sẽ chẳng còn ai khác có được kinh nghiệm làm những việc đó.

Thiết kế quá mức (Overengineering)
Một kỹ sư không bận rộn có thể có xu hướng tự "đẻ" việc ra cho mình. Khi bạn thấy một giải pháp được thiết kế quá mức một cách thái quá cho một vấn đề đơn giản, thì đó thường là sản phẩm của một staff engineer lẽ ra nên được giao một vấn đề khó hơn.

Một số domain kỹ thuật và dự án đủ sâu đến mức một kỹ sư có thể dành cả sự nghiệp của mình ở đó mà không bao giờ cạn cơ hội. Chỉ cần thật rõ ràng về việc liệu bạn có đang ở trong một không gian như vậy hay không.

---

⁹ Side quest là một phần của trò chơi điện tử không hề liên quan gì đến nhiệm vụ chính, nhưng bạn có thể tùy chọn làm để kiếm tiền xu, điểm kinh nghiệm, hoặc chỉ để cho vui. Hãy hình dung vô số kiểu: "Ừm, tôi vừa định chiến đấu để xông vào pháo đài được canh phòng cẩn mật nhằm tiêu diệt con quỷ vốn đang khủng bố vùng đất này, nhưng được thôi, tôi có thể đi tìm con mèo của bạn trước đã."


## Vai Trò Của Bạn Có Hình Dạng Như Thế Nào? (WHAT SHAPE IS YOUR ROLE?)

Miễn là mọi người nhìn chung đồng ý rằng công việc của bạn có tác động (impactful), bạn nên có rất nhiều sự linh hoạt trong cách thực hiện nó. Điều đó bao gồm cả việc tự định nghĩa ở một mức độ nhất định công việc của mình là gì. Dưới đây là vài câu hỏi để bạn tự đặt ra cho bản thân:

#### Bạn tiếp cận mọi việc theo chiều sâu hay theo chiều rộng?

Bạn thích tập trung hẹp vào một bài toán hay một lĩnh vực công nghệ duy nhất? Hay bạn thiên về đi rộng ra khắp nhiều team hoặc nhiều công nghệ, chỉ tập trung vào một bài toán đơn lẻ khi nào nó không thể được giải quyết nếu thiếu bạn? Việc bạn thuộc kiểu chiều sâu (depth-first) hay chiều rộng (breadth-first) phụ thuộc rất nhiều vào tính cách và phong cách làm việc của bạn.

Không có câu trả lời nào sai ở đây, nhưng bạn sẽ làm việc dễ dàng và thoải mái hơn nếu thiên hướng này khớp với scope (phạm vi công việc/trách nhiệm) của bạn. Chẳng hạn, nếu bạn muốn ảnh hưởng đến định hướng kỹ thuật của org hay của doanh nghiệp, bạn sẽ thấy mình bị hút về phía các cơ hội cho phép nhìn nhận vấn đề ở góc độ rộng hơn. Bạn sẽ cần có mặt trong những căn phòng nơi các quyết định đang diễn ra và xử lý những bài toán ảnh hưởng đến nhiều team. Nếu bạn cố làm điều đó trong khi lại được giao một bài toán kiến trúc đơn lẻ và chuyên sâu, thì chẳng ai được lợi cả. Ngược lại, nếu mục tiêu của bạn là trở thành chuyên gia hàng đầu của ngành trong một lĩnh vực kỹ thuật cụ thể, bạn sẽ cần có khả năng thu hẹp sự tập trung và dành phần lớn thời gian cho đúng một lĩnh vực đó.

#### Bạn thiên về kỹ năng nào trong "bốn ngành nghề"?

Yonatan Zunger, distinguished engineer tại Twitter, mô tả bốn ngành nghề (four disciplines) cần thiết trong bất kỳ công việc nào trên thế giới:

Kỹ năng kỹ thuật cốt lõi (Core technical skills)
Viết code, tranh tụng, sản xuất nội dung, nấu ăn—bất cứ thứ gì mà một người hành nghề điển hình của vai trò đó làm

Quản lý sản phẩm (Product management)
Tìm ra việc gì cần phải làm và tại sao, đồng thời duy trì một câu chuyện mạch lạc về công việc đó

Quản lý dự án (Project management)
Những vấn đề thực tế để đạt được mục tiêu, dẹp bỏ sự hỗn loạn, theo dõi các đầu việc, để ý xem việc gì đang bị tắc, và đảm bảo nó được khơi thông

Quản lý con người (People management)
Biến một nhóm người thành một team, xây dựng kỹ năng và sự nghiệp của họ, làm mentor, và xử lý các vấn đề của họ

Zunger lưu ý rằng cấp bậc của bạn càng cao thì tỷ lệ pha trộn của các kỹ năng này càng ít tương ứng với chức danh công việc của bạn: "Bạn càng lên cấp cao (senior), điều này càng đúng, và càng có nhiều kỳ vọng rằng bạn có thể chuyển đổi giữa cả bốn loại công việc này một cách dễ dàng và trơn tru, và vận hành được trong mọi căn phòng."

Mọi team và mọi dự án đều cần cả bốn kỹ năng này. Là một staff engineer, bạn sẽ dùng đến tất cả chúng. Tuy nhiên, bạn không cần phải xuất sắc ở cả bốn. Mỗi người trong chúng ta có những năng khiếu khác nhau và thích hoặc né tránh những loại công việc khác nhau. Có thể bạn đã thấy rõ mình thích những kỹ năng nào và mong sẽ chẳng bao giờ phải dùng đến những kỹ năng nào. Nếu bạn chưa chắc chắn, Zunger gợi ý hãy thảo luận về từng kỹ năng với một người bạn và để họ quan sát phản ứng cảm xúc cũng như mức năng lượng của bạn trong lúc bạn nói về nó. Nếu có một kỹ năng mà bạn thực sự ghét, hãy đảm bảo rằng bạn đang làm việc cùng một người nào đó hăng hái muốn đảm nhận khía cạnh công việc đó. Dù bạn thuộc kiểu chiều rộng hay chiều sâu, bạn sẽ thấy khó tiếp tục phát triển nếu chỉ có mỗi kỹ năng kỹ thuật cốt lõi.

### Con Đường Sự Nghiệp Của Người Siêu Chuyên Sâu (The Hyperspecialist Career Path)

> Có một vài trường hợp hiếm hoi mà một kỹ sư senior giỏi trong một lĩnh vực cực kỳ trọng yếu đối với doanh nghiệp (business-critical) vẫn có thể thành công mà không cần lập kế hoạch trước hay gây ảnh hưởng đến những người xung quanh. Zunger gọi đây là vai trò "hyperspecialist" (người siêu chuyên sâu), nhưng lưu ý rằng "theo thời gian, tầm ảnh hưởng của bạn sẽ suy giảm. Thực tế có rất ít công việc ở cấp senior thuần túy là hyperspecialist. Đó không phải là thứ mà người ta thường có nhu cầu." Pat Kua gọi con đường này là "lộ trình individual contributor đích thực" (the true individual contributor track), và lưu ý rằng nó vẫn đòi hỏi kỹ năng giao tiếp và cộng tác xuất sắc. Tùy theo từng công ty, con đường "hyperspecialist" có thể được xem là một vai trò staff engineer hoặc là một lộ trình hoàn toàn riêng biệt.

#### Bạn muốn (hoặc cần) viết code nhiều đến mức nào?

Với từ "viết code" ở đây, bạn cứ thoải mái thay nó bằng công việc kỹ thuật cốt lõi trong sự nghiệp của mình từ trước đến nay. Bộ kỹ năng này nhiều khả năng chính là thứ đã đưa bạn đến vị trí hôm nay, và sẽ thật khó chịu khi cảm thấy mình đang dần "cùn" đi hoặc lạc hậu. Một số staff engineer nhận ra rằng cuối cùng họ đọc hoặc review (rà soát) rất nhiều code nhưng gần như chẳng viết được mấy. Một số khác lại là người đóng góp cốt lõi cho các dự án, ngày nào cũng viết code. Một nhóm thứ ba thì tìm cớ để được viết code, nhận lấy những dự án không trọng yếu nhưng thú vị hoặc mang tính học hỏi mà không làm chậm tiến độ dự án chính.

Nếu bạn thuộc kiểu sẽ thấy bồn chồn khó chịu trừ khi ngày nào cũng được động vào code, hãy chắc chắn rằng bạn không nhận lấy một vai trò thiên về kiến trúc tổng thể hay thiên về gây ảnh hưởng trên diện rộng, nơi mà bạn sẽ đơn giản là không có thời gian. Hoặc ít nhất hãy có một kế hoạch về cách bạn sẽ "gãi đúng chỗ ngứa" đó, để bạn có thể cưỡng lại việc nhảy vào ôm các đầu việc code rồi bỏ mặc những bài toán lớn hơn tự xoay xở.

#### Khả năng chịu đựng "phần thưởng trễ" của bạn ra sao?

Viết code có những vòng phản hồi (feedback cycle) nhanh đến mức dễ chịu: mỗi lần biên dịch (compile) thành công hay mỗi lượt chạy test đều cho bạn biết mọi thứ đang tiến triển ra sao. Cứ như một buổi đánh giá hiệu suất (performance review) tí hon mỗi ngày vậy! Sẽ thật nản lòng khi chuyển sang loại công việc không có sẵn vòng phản hồi nào để báo cho bạn biết liệu mình có đang đi đúng đường hay không.

Với một dự án dài hạn hoặc xuyên suốt nhiều tổ chức (cross-organizational), hoặc với việc thay đổi chiến lược (strategy) hay văn hóa, có thể phải mất hàng tháng—hoặc thậm chí lâu hơn—trước khi bạn nhận được một tín hiệu rõ ràng về việc liệu những gì mình đang làm có hiệu quả hay không. Nếu bạn thuộc kiểu sẽ lo lắng và căng thẳng khi làm một dự án có vòng phản hồi dài, hãy nhờ một manager mà bạn tin tưởng nói cho bạn biết, một cách đều đặn và thành thật, mọi thứ đang diễn ra thế nào. Nếu bạn cần điều đó mà lại không có được nó, hãy cân nhắc những dự án cho "quả ngọt" trong khoảng thời gian ngắn hơn.

#### Bạn có đang giữ một chân ở lộ trình quản lý không?

Mặc dù đa số staff engineer không có nhân viên báo cáo trực tiếp (direct report), một số người thì có. Một tech lead manager (TLM), đôi khi còn gọi là team lead, là một dạng vai trò lai (hybrid) trong đó staff engineer vừa là người lãnh đạo về mặt kỹ thuật cho một team, vừa quản lý chính team đó. Đây là một công việc nổi tiếng là khó nhằn. Việc phải chịu trách nhiệm cho cả con người lẫn các kết quả kỹ thuật mà không cảm thấy như mình đang thất bại ở một trong hai mặt đó có thể là một thử thách lớn. Cũng rất khó để tìm ra thời gian đầu tư xây dựng kỹ năng cho bất kỳ bên nào, và tôi từng nghe những người làm TLM than thở rằng họ bị chững lại trên con đường thăng tiến sự nghiệp vì lý do đó.

Một số người nhận vai trò quản lý trong vài năm, rồi chuyển sang vai trò staff engineer, qua lại như vậy theo từng đợt để giữ cho kỹ năng của cả hai bên luôn sắc bén.[^10] Chúng ta sẽ tìm hiểu kỹ hơn về "con lắc" (pendulum) này và về các vai trò TLM ở Chương 9.

#### Có nguyên mẫu nào trong số này hợp với bạn không?

Trong bài viết "Staff Archetypes", Will Larson mô tả bốn khuôn mẫu (pattern) khác biệt mà ông đã thấy ở các vai trò staff engineering. Bạn có thể dùng những nguyên mẫu (archetype) này khi định hình loại vai trò mà bạn đang có, hoặc muốn có:

Tech lead
Phối hợp cùng các manager để dẫn dắt việc triển khai (execution) của một hoặc nhiều team.

Architect (Kiến trúc sư)
Chịu trách nhiệm về định hướng kỹ thuật và chất lượng trên toàn bộ một lĩnh vực trọng yếu.

Solver (Người giải quyết vấn đề)
Lao vào xử lý từng bài toán khó một.

Right hand (Cánh tay phải)
Bổ sung thêm năng lực lãnh đạo (leadership bandwidth) cho một tổ chức.

Nếu bạn không thấy mình thuộc bất kỳ nguyên mẫu nào trong số đó, hoặc vai trò của bạn nằm vắt qua nhiều hơn một nguyên mẫu, thì cũng không sao cả! Những nguyên mẫu này không nhằm mục đích áp đặt quy tắc; chúng chỉ cho ta những khái niệm để diễn đạt cách mà mình muốn làm việc.

## Trọng Tâm Chính Của Bạn Là Gì? (WHAT'S YOUR PRIMARY FOCUS?)

Vậy là chúng ta đã bàn về scope và về chuỗi báo cáo (reporting chain) của bạn: ranh giới đại khái của phần tổ chức mà bạn đang vận hành bên trong, và vị trí của bạn nằm ở đâu trong tổ chức. Chúng ta cũng đã xem xét các năng khiếu của bạn: cách bạn thích làm việc và những loại kỹ năng nào thu hút bạn. Nhưng kể cả khi bạn đã hiểu tất cả những điều đó và có một bức tranh rõ ràng về hình dạng vai trò của mình, vẫn còn lại một câu hỏi: bạn sẽ làm việc gì đây?

Khi tầm ảnh hưởng của bạn lớn dần lên, bạn sẽ thấy ngày càng có nhiều người muốn bạn quan tâm đến đủ thứ chuyện. Có người đang soạn một tài liệu về best practice (thực hành tốt nhất) cho cách tổ chức của bạn thực hiện code review, và họ muốn nghe ý kiến của bạn. Nhóm của bạn đang đẩy mạnh tuyển dụng và cần giúp đỡ trong việc quyết định nên phỏng vấn để đánh giá những gì. Có một việc loại bỏ công nghệ cũ (deprecation) lẽ ra đã tiến triển hơn nếu có một staff engineer đứng ra vận động sự bảo trợ (sponsorship) từ cấp senior. Và đó mới chỉ là sáng thứ Hai. Bạn sẽ làm gì đây?

Trong một số trường hợp, manager của bạn hoặc một người nào đó mà manager báo cáo lên sẽ có quan điểm rất rõ ràng về việc bạn nên tập trung vào đâu, hoặc thậm chí đã tuyển bạn vào với mục đích cụ thể là để giải quyết một bài toán nhất định. Tuy nhiên, đa số thời gian, bạn sẽ có một mức độ tự chủ nhất định trong việc quyết định điều gì là quan trọng nhất. Mỗi lần bạn chọn làm một việc gì đó, bạn cũng đồng thời đang chọn không làm việc gì đó khác, vậy nên hãy chủ đích và cân nhắc kỹ lưỡng về những gì bạn nhận lấy.

#### Điều gì là quan trọng?

Ở giai đoạn đầu sự nghiệp, nếu bạn làm cực kỳ tốt một việc nào đó mà rốt cuộc lại hóa ra không cần thiết, thì dù sao bạn vẫn đã làm tốt một việc. Tuy nhiên, ở cấp staff engineer, mọi việc bạn làm đều có chi phí cơ hội (opportunity cost) cao, nên công việc của bạn cần phải quan trọng.

Hãy phân tích điều đó một chút. "Công việc của bạn cần phải quan trọng" không có nghĩa là bạn chỉ nên làm những công nghệ hào nhoáng, lộng lẫy nhất và những sáng kiến được VP (phó chủ tịch) bảo trợ. Công việc quan trọng nhất thường lại là công việc mà chẳng ai khác nhìn thấy. Có khi việc diễn đạt cho rõ tại sao nó cần thiết đã là cả một sự vật lộn, bởi các team của bạn còn chưa có một mô hình tư duy (mental model) tốt cho nó. Nó có thể bao gồm việc đi thu thập những dữ liệu vốn chưa hề tồn tại, hoặc lục lọi (spelunking) qua đống code bụi bặm hay những tài liệu đã cả thập kỷ chẳng ai động vào. Còn vô số những đầu việc lấm lem, cực nhọc khác mà đơn giản là cần phải có người làm. Công việc có ý nghĩa đến dưới nhiều hình thức khác nhau.

> _**Giải thích:** "spelunking" nguyên nghĩa là môn thám hiểm hang động — chui vào những hang sâu tối tăm, ngóc ngách. Tác giả mượn hình ảnh này để ví von việc kỹ sư phải mò mẫm lần theo từng dòng code hay tài liệu cũ kỹ, lâu ngày không ai đụng tới, để hiểu xem hệ thống đang hoạt động ra sao._

Hãy hiểu rõ vì sao bài toán bạn đang làm lại quan trọng về mặt chiến lược (strategically important)—và nếu nó không quan trọng, thì hãy làm việc khác.

#### Việc gì thực sự cần đến bạn?

Có một tình huống tương tự khi một người senior dồn hết tâm sức vào loại dự án code mà bất kỳ kỹ sư midlevel (cấp trung) nào cũng có thể đảm nhận: bạn sẽ làm việc đó cực kỳ xuất sắc, nhưng khả năng cao là vẫn còn đó một bài toán "cỡ senior" mà người kỹ sư midlevel kia sẽ không thể xử lý nổi. Mượn một thành ngữ mà con tôi buột miệng nói ra một cách sâu sắc vào một ngày nọ: "Đừng dồn hết cỏ trồng vào cái thùng duy nhất của con."

> _**Giải thích:** câu "You don't plant grass in your only barrel" (Đừng trồng cỏ trong cái thùng duy nhất của bạn) ý nói: nếu bạn chỉ có duy nhất một "khoảng đất" quý giá (thời gian và năng lực của một người senior), đừng phí nó để trồng thứ tầm thường như cỏ (việc dễ ai cũng làm được) thay vì những cây có giá trị cao hơn. Tương tự thành ngữ Việt "dùng dao mổ trâu giết gà"._

Hãy cẩn trọng khi chọn một dự án vốn đã có sẵn nhiều người senior trong đó. Hãy khảo sát xem còn ai khác đang làm việc trên bài toán đó và liệu họ có vẻ có khả năng giải quyết được nó hay không. Một số dự án thậm chí có thể bị chậm lại khi có thêm một người lãnh đạo nhảy vào.[^11] Nói chung, nếu số người đang đóng vai "tiếng nói khôn ngoan của lý trí" còn nhiều hơn số người thực sự đang gõ code (hoặc bất cứ thứ gì tương đương trong dự án của bạn), thì đừng chen vào. Hãy cố chọn một bài toán thực sự cần đến bạn và sẽ được hưởng lợi từ sự chú tâm của bạn. Chương 4 sẽ cung cấp cho bạn một số công cụ để quyết định nên nhận những dự án nào.

[^10]: Bài viết "The Engineer/Manager Pendulum" (Con lắc Kỹ sư/Quản lý) của Charity Majors là một bài viết tuyệt vời về chủ đề này.



### Thống Nhất Về Scope, Hình Thù Và Trọng Tâm Chính (Aligning on Scope, Shape, and Primary Focus)

Đến đây, bạn hẳn đã có một bức tranh khá rõ về scope (phạm vi công việc/trách nhiệm) của vai trò mình là gì, nó có hình thù ra sao, và hiện tại bạn đang làm gì. Nhưng bạn có chắc rằng bức tranh của mình khớp với bức tranh của mọi người khác không? Kỳ vọng của manager và đồng nghiệp có thể khác xa kỳ vọng của bạn về việc một staff engineer là gì, bạn có quyền hạn (authority) gì để ra quyết định, và vô số câu hỏi lớn khác. Nếu bạn gia nhập một công ty với vai trò staff engineer, tốt nhất là làm rõ tất cả những điều này ngay từ đầu.

Một kỹ thuật mà tôi học được từ người bạn Cian Synnott là viết ra cách hiểu của tôi về công việc của mình rồi chia sẻ nó với manager. Việc trả lời câu hỏi "Bạn làm gì ở đây?" có thể khiến ta hơi e dè. Lỡ người khác cho rằng việc bạn làm là vô dụng, hoặc cho rằng bạn làm không tốt thì sao? Nhưng viết nó ra sẽ loại bỏ sự mơ hồ, và bạn sẽ sớm phát hiện liệu mô hình tư duy của bạn về vai trò này có giống với của mọi người khác hay không. Biết sớm còn hơn để đến lúc đánh giá hiệu suất (performance review).

> _**Giải thích:** "Đến lúc performance review" là kỳ đánh giá năng lực định kỳ (thường mỗi 6 hoặc 12 tháng) mà công ty dùng để xét tăng lương, thăng chức. Ý tác giả: thà phát hiện sớm việc bạn và sếp hiểu khác nhau về vai trò, còn hơn để đến kỳ đánh giá mới ngã ngửa rằng sếp mong bạn làm một việc hoàn toàn khác với những gì bạn đã làm._

Dưới đây là ví dụ về một bản mô tả vai trò như thế cho Ali, một staff engineer thuộc archetype (mẫu hình) breadth-first architect — kiến trúc sư đi theo chiều rộng — người đang hỗ trợ (nhưng không dẫn dắt) một dự án lớn liên quan nhiều team.

#### Ali Làm Gì? (What Does Ali Do?)

**Tổng quan**

Tài liệu này phác thảo kế hoạch cho công việc của tôi trong năm tới. Trọng tâm chính (primary focus) của tôi là sự thành công của nhóm retail sales engineering (kỹ thuật bán lẻ). Tôi dự kiến dành khoảng một nửa thời gian cho định hướng kỹ thuật (technical direction) của nhóm đó, khoảng 30% đóng góp cho dự án NewMerchandising, phần còn lại chia cho các sáng kiến liên-tổ-chức (cross-organizational) — như API working group (nhóm làm việc về API), architecture review (rà soát kiến trúc) — và các công việc cộng đồng (interview tuyển dụng, mentor các senior engineer). Là một phần của ca luân phiên incident commander (chỉ huy xử lý sự cố), tôi dự kiến on-call (trực hệ thống) 1 tuần trong mỗi 10 tuần.

**Mục tiêu**

1. Làm cho retail sales thành công bằng cách định hướng kỹ thuật, đóng góp vào việc đặt mục tiêu cho tổ chức, và lường trước các rủi ro.
2. Đóng vai trò consultant/force multiplier (cố vấn/người khuếch đại sức mạnh) cho sự thành công của NewMerchandising. Nhận diện các rủi ro hoặc lỗ hổng trong thực hành kỹ thuật (engineering practices) đe dọa mục tiêu của dự án.
3. Dẫn dắt các architecture review cho các team trong retail sales engineering.
4. Cải thiện việc lập kế hoạch liên-bộ-phận-kỹ-thuật (cross-engineering planning) bằng cách tham gia các architecture review cho các nhóm sales khác.
5. Đóng vai trò như nguồn lực lãnh đạo (leadership bandwidth) bổ sung khi cần, chẳng hạn trong các incident (sự cố) hoặc xung đột.

**Các hoạt động mẫu**

- Đề xuất OKR nhằm xử lý rủi ro và cơ hội cho retail sales.
- Thống nhất về mục tiêu và sản phẩm bàn giao (deliverables) cho NewMerchandising, và đảm bảo các team đồng bộ với nhau.
- Tư vấn về kiến trúc cho các team trên toàn tổ chức. Khuyến nghị các hướng tiếp cận kiến trúc và đóng góp các phần nội dung cho RFC, nhưng nhiều khả năng không phải là tác giả chính (primary author) của bất kỳ RFC nào.
- Mentor/coach (cố vấn/huấn luyện) các senior engineer.
- Phỏng vấn các ứng viên senior và staff engineer.

**Thành công trông như thế nào?**

- Retail sales đang xây dựng các hệ thống có khả năng mở rộng (scale) cho năm năm tới.
- Dự án NewMerchandising đang tiến triển đều đặn với sự hiểu biết chung về mục tiêu trên cả bốn team.

Đừng ám ảnh với việc làm cho bản mô tả này thật hoàn hảo: chỉ cần làm cho nó đủ đúng là được. Mô tả các mục tiêu của bạn không có nghĩa là bạn bị cấm làm những việc khác. Nhưng đó là một lời nhắc nhở hữu ích về những gì bạn đã dự định làm, và nó giúp bạn để mắt xem liệu mình có thực sự đang làm cái việc mà mình tuyên bố là công việc của mình hay không.

Bạn có thể nhận ra rằng trọng tâm của mình cần thay đổi sớm hơn dự kiến. Trạng thái của thế giới có thể đổi thay, hoặc các ưu tiên (priorities) của bạn có thể dịch chuyển. Nếu vậy, hãy viết một bản mô tả vai trò mới với thông tin mới. Việc rõ ràng về kỳ vọng của bản thân đối với chính mình đảm bảo rằng mọi người đều cùng chung một nhận thức.

## Đó Có Phải Việc Của Bạn Không? (IS THAT YOUR JOB?)

Công việc của bạn là làm cho tổ chức của bạn thành công. Bạn có thể là một chuyên gia công nghệ, một người viết code, hoặc gắn bó với một team cụ thể, nhưng rốt cuộc công việc của bạn là giúp tổ chức của bạn đạt được các mục tiêu của nó. Những người ở vị trí cao (senior people) làm rất nhiều việc không nằm trong bản mô tả công việc cốt lõi của họ. Họ có thể rốt cuộc làm những việc chẳng nằm trong bản mô tả công việc của bất kỳ ai cả! Nhưng nếu đó là điều mà dự án cần để thành công, hãy cân nhắc làm nó.

Một số đồng nghiệp của tôi ở Squarespace kể câu chuyện về cái ngày năm 2012 khi trung tâm dữ liệu (data center) của họ bị mất điện và họ phải khiêng nhiên liệu lên 17 tầng cầu thang để giữ cho nó tiếp tục hoạt động. "Vác thùng dầu diesel" không xuất hiện trong hầu hết các bản mô tả công việc ngành tech, nhưng đó lại là điều cần thiết để giữ cho website tiếp tục online (và nó đã có tác dụng!). Khi phòng máy bị ngập nước ở cái ISP (nhà cung cấp dịch vụ Internet) mà tôi từng làm việc nhiều năm trước, công việc trở thành chuyện lập một dây chuyền chuyền tay những thùng rác để giữ mực nước ở mức thấp. Và khi một dự án của Google năm 2005 bị trễ tiến độ và chúng tôi không có đủ người làm phần cứng, công việc của tôi trong vài ngày là lắp đặt server (racking servers) vào giá trong một data center ở San Jose. Bạn làm bất cứ điều gì cần làm để dự án thành hiện thực.

Tất nhiên, thông thường thì loại công việc "không phải việc của tôi" này ít kịch tính hơn. Nó có thể là việc thực hiện cả tá cuộc trò chuyện để gỡ vướng (unblock) cho một dự án mà team bạn phụ thuộc vào, hoặc nhận ra rằng anh kỹ sư mới của bạn đang lạc lối và chủ động hỏi han họ. Xin nhắc lại: công việc của bạn rốt cuộc là bất cứ điều gì mà tổ chức hoặc công ty của bạn cần nó là. Trong chương tiếp theo, tôi sẽ nói về cách hiểu những nhu cầu đó là gì.

## Tóm Tắt Lại (To Recap)

- Các vai trò staff engineering vốn dĩ mơ hồ theo định nghĩa. Việc khám phá và quyết định vai trò của bạn là gì cũng như nó có ý nghĩa gì với bạn là tùy thuộc vào chính bạn.
- Bạn có lẽ không phải là một manager, nhưng bạn đang ở một vai trò lãnh đạo (leadership role).
- Bạn cũng đang ở một vai trò đòi hỏi sự phán đoán kỹ thuật (technical judgment) và kinh nghiệm kỹ thuật vững vàng.
- Hãy rõ ràng về scope của bạn: khu vực trách nhiệm và ảnh hưởng của bạn.
- Thời gian của bạn là hữu hạn. Hãy chủ đích trong việc chọn một primary focus vừa quan trọng vừa không phí phạm kỹ năng của bạn.
- Hãy đồng bộ với chuỗi quản lý (management chain) của bạn. Thảo luận về việc bạn nghĩ công việc của mình là gì, xem manager của bạn nghĩ nó là gì, hiểu điều gì được coi trọng và điều gì thực sự hữu ích, và đặt kỳ vọng một cách tường minh. Không phải mọi công ty đều cần mọi hình thù của staff engineer.
- Công việc của bạn đôi khi sẽ mang một hình thù kỳ quặc, và điều đó không sao cả.

---

_Chú thích:_

_11. Bạn sẽ nghe người ta trích dẫn Định luật Brooks (Brooks's Law): "Thêm nhân lực vào một dự án phần mềm đang trễ tiến độ sẽ làm nó trễ hơn." Dù bản thân Brooks gọi đây là "một sự đơn giản hóa thái quá", nó vẫn có phần đúng. Xem cuốn The Mythical Man-Month của Fred Brooks (Addison-Wesley)._


