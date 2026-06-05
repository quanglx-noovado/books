# Chương 2 · Three Maps (Ba tấm bản đồ)

> Bản dịch tiếng Việt sách **"The Staff Engineer's Path"** (Tanya Reilly, O'Reilly 2022). Dịch **đầy đủ, không lược bỏ** (đã qua bước verify đối chiếu); giữ nguyên thuật ngữ ngành/chức danh tiếng Anh (staff engineer, IC, tech lead, scope, org chart…), kèm giải thích _in nghiêng_ ở chỗ cần ngữ cảnh. Dùng cho mục đích học cá nhân.



Là một staff engineer, bạn cần một tầm nhìn rộng. Mỗi khi bạn phản ứng với một incident (sự cố), điều hành một cuộc họp, hay đưa ra lời khuyên cho người mình đang mentor, bạn sẽ cần ngữ cảnh về những con người mình đang làm việc cùng và những gì đang đặt cược ở đây. Khi bạn đề xuất một chiến lược hoặc thúc đẩy một dự án tiến lên, bạn sẽ muốn hiểu tổ chức của mình vận hành thế nào và những khó khăn mình có thể gặp phải dọc đường. Và bạn sẽ không đưa ra được những lựa chọn tốt về việc nên làm gì trừ khi bạn có thể bước ra khỏi công việc thường nhật để nhìn thấy nơi mà tất cả các bạn lẽ ra phải hướng tới.

Ở Chương 1, chúng ta đã phóng to ra (zoom out) và nhìn bức tranh toàn cảnh về staff engineer là gì và tại sao các tổ chức cần họ. Chúng ta đã định nghĩa một số tiên đề (axiom) hữu ích trong việc hiểu các vai trò staff, rồi tôi mời bạn thực hiện một nhiệm vụ tìm hiểu sự thật để bóc tách một vài khía cạnh trong vai trò của chính bạn: chuỗi báo cáo (reporting chain) của bạn, scope (phạm vi công việc/trách nhiệm) của bạn, sở thích làm việc của bạn, và trọng tâm chính hiện tại của bạn. Nếu trước đây bạn chưa có một bức tranh toàn cảnh về công việc của mình, tôi hy vọng bây giờ thì bạn đã có. Nhưng nếu bạn từng đi bộ đường dài (hiking) hoặc từng tìm đường trong một thành phố mới, bạn sẽ thấy rằng biết mình đang đứng ở đâu mới chỉ là khởi đầu. Định hướng được nghĩa là cũng phải biết về những gì xung quanh mình nữa.

## Ơ, Có Ai Mang Theo Bản Đồ Không? (Uh, Did Anyone Bring a Map?)

Trong chương này, chúng ta sẽ mô tả bức tranh toàn cảnh về công việc và tổ chức của bạn bằng cách vẽ ra một vài tấm bản đồ. Bản đồ có nhiều dạng khác nhau tùy theo mục đích của nó: chẳng hạn, bạn sẽ không cố gắng nhồi nhét độ cao địa hình, ranh giới các khu vực bầu cử, và cách di chuyển bằng tàu điện ngầm lên cùng một tấm bản đồ. Vì vậy, thay vì chồng tất cả thông tin chúng ta có lên thành một bức tranh dày đặc, không thể đọc nổi, chúng ta sẽ bắt tay xây dựng ba tấm bản đồ khác nhau. Chúng sẽ không phải là những mô hình hoàn hảo, nhưng là những công cụ hữu ích để suy nghĩ về công việc và tự đặt cho mình những câu hỏi về việc bạn đang ở đâu, tổ chức của bạn vận hành ra sao, và tất cả các bạn đang cố làm điều gì.

Bạn có thể tiếp cận việc này như một bài tập tư duy — chỉ đơn thuần là một phép ẩn dụ để suy nghĩ về tổ chức kỹ thuật của mình — hoặc bạn có thể thật sự bắt tay vào vẽ những tấm bản đồ này. Việc so sánh ghi chú với một đồng nghiệp và xem hai người bất đồng về những địa hình hay điểm mốc nào có thể rất khai sáng (và vui nữa).

Dưới đây là ba tấm bản đồ mà rốt cuộc chúng ta sẽ có:

### Một Tấm Bản Đồ Định Vị: Bạn Đang Ở Đây (A LOCATOR MAP: YOU ARE HERE)

Chúng ta sẽ bắt đầu với vị trí của bạn trong tổ chức và công ty rộng lớn hơn. Chương trước chúng ta đã nói về scope của bạn, nhưng để thật sự hiểu scope đó, bạn cần thấy những gì nằm bên ngoài nó. Dọc theo các đường biên giới có gì? Khi bạn phóng to ra thật xa, phần thế giới của bạn lớn cỡ nào so với mọi nơi khác? Hãy hình dung nó giống như một trong những tấm bản đồ mà đài tin tức bật lên phía sau người dẫn chương trình để nhắc bạn nhớ một địa điểm cụ thể nằm ở đâu, và đặt nó vào trong ngữ cảnh.

> _**Giải thích:** Trên bản tin thời sự, khi nhắc đến một thị trấn nhỏ ít người biết, người ta thường chèn một tấm bản đồ nhỏ ở góc màn hình cho thấy cả đất nước rồi khoanh một chấm đỏ vào thị trấn đó — để khán giả biết "à, chỗ này nằm ở đây so với toàn quốc". Bản đồ định vị (locator map) ở đây cũng vậy: nó cho bạn thấy nhóm/dự án của mình nằm ở đâu trong toàn bộ công ty._

Bạn cần tấm bản đồ định vị bởi rất khó để khách quan về bất kỳ công việc nào khi bạn đang chìm sâu bên trong nó. Trừ khi bạn giữ được góc nhìn toàn cục, những mối bận tâm và quyết định của nhóm cục bộ nơi bạn làm việc sẽ có vẻ quan trọng với bạn hơn so với khi bạn nhìn chúng ở một quy mô lớn hơn. Vì vậy, chúng ta sẽ thử một vài kỹ thuật để có được góc nhìn ấy. Bạn sẽ thành thật với chính mình về việc trong số những dự án mà bạn quan tâm, dự án nào thật sự sẽ xuất hiện trên một tấm bản đồ lớn của công ty, và dự án nào mà bạn sẽ không nhìn thấy trừ khi phóng to hết cỡ.

### Một Tấm Bản Đồ Địa Hình: Học Địa Thế (A TOPOGRAPHICAL MAP: LEARNING THE TERRAIN)

Tấm bản đồ thứ hai nói về việc di chuyển qua địa hình. Nếu bạn sắp lên đường băng qua một vùng đất, bạn sẽ đi xa hơn và nhanh hơn nếu có hiểu biết vững vàng về những gì ở phía trước. Trong phần này, chúng ta sẽ xem xét một số hiểm họa trên bản đồ: những hẻm núi và sống núi nằm dọc theo các đường đứt gãy (fault line) của tổ chức, những ranh giới chính trị kỳ quặc ở những nơi không ai ngờ tới, và những con người khó chịu mà ai cũng phải đi đường vòng để né tránh. Nếu phía trước có cát lún, hoặc có những con kraken phải dè chừng, hoặc một sa mạc không thể vượt qua đầy những bộ xương bị mặt trời nung trắng của những lữ khách đi trước, bạn sẽ muốn đánh dấu chúng thật rõ ràng trước khi lên đường.

> _**Giải thích:** "Kraken" là quái vật biển khổng lồ trong thần thoại Bắc Âu thường nuốt chửng cả tàu thuyền — một hình ảnh ẩn dụ cho mối hiểm họa lớn, khó lường. Ý cả đoạn: tổ chức nào cũng có những "vùng nguy hiểm" — quy trình rối rắm, tranh chấp chính trị, hoặc những người khó hợp tác — và bạn nên nhận diện trước, giống như đánh dấu bãi cát lún hay quái vật trên một tấm bản đồ phiêu lưu, để khỏi sa chân vào._

Bất chấp những hiểm nguy và khó khăn, bạn có thể phát hiện ra rằng đã có sẵn những lối đi có thể di chuyển được. Việc khám phá những lối đi này bao gồm: hiểu "tính cách" của tổ chức và cách các lãnh đạo (leader) của bạn thích làm việc, làm rõ cách thức các quyết định được đưa ra, và phát hiện ra cả org chart (sơ đồ tổ chức) chính thức lẫn org chart "trong bóng tối" (shadow).

### Một Tấm Bản Đồ Kho Báu: Dấu X Đánh Dấu Vị Trí (A TREASURE MAP: X MARKS THE SPOT)

Tấm bản đồ thứ ba có một đích đến và một vài điểm dừng trên đường đi tới đó. Nó cho thấy bạn đang đi đâu và vạch ra một số chặng nghỉ trên hành trình. Chuyến đi có thể đầy hiểm nguy, nhưng nếu bạn có bản đồ, bạn sẽ thấy được liệu mình có đang tiến gần hơn tới dấu X đỏ to tướng kia hay không.

Việc làm lộ ra tấm bản đồ này nghĩa là nhìn xa trông rộng và đánh giá mục đích của công việc bạn đang làm. Mỗi dự án có phải bản thân nó là một mục tiêu, hay nó chỉ là một cột mốc (milestone) trên con đường dẫn tới mục tiêu thật sự? Đôi khi bạn sẽ phát hiện ra rằng chẳng có đích đến nào cả, hoặc có tới mấy đích đến mâu thuẫn với nhau. Khi chưa ai tuyên bố kho báu là gì, hoặc mọi người bất đồng về cách đến được đó, một staff engineer có thể tạo ra tác động to lớn bằng cách kiến tạo một tầm nhìn (vision) hay chiến lược, đưa ra các quyết định, hoặc bằng cách nào đó vẽ ra một tấm bản đồ kho báu hoàn toàn mới cho tổ chức. Nhưng tôi đang đi quá xa rồi. Hiện giờ chúng ta đang xem xét việc làm lộ ra bức tranh toàn cảnh đang tồn tại sẵn. Việc tạo ra một bức tranh mới sẽ diễn ra ở Chương 3.

### Xua Tan Màn Sương Chiến Tranh (CLEARING THE FOG OF WAR)

Ba tấm bản đồ này vốn đã tồn tại trong tổ chức của bạn rồi; chúng chỉ đang bị che khuất mà thôi. Khi bạn gia nhập một công ty mới, phần lớn bức tranh toàn cảnh hoàn toàn xa lạ với bạn. Một phần lớn của việc bắt đầu một công việc mới là xây dựng ngữ cảnh, học cách tổ chức mới của bạn vận hành, và làm lộ ra mục tiêu của mọi người. Hãy hình dung nó giống như "màn sương chiến tranh" (fog of war) trong một trò chơi điện tử, nơi bạn không thể thấy điều gì đang chờ mình ở những phần bản đồ mà bạn chưa khám phá. Khi bạn dò la xung quanh, bạn xua tan màn sương và có được bức tranh rõ hơn về địa hình, biết được những gì đang bao quanh mình và liệu có bầy sói nào đang kéo đến quấy phá dân làng của bạn hay không. Bạn có thể chủ động làm lộ ra những phần bị che khuất trong cả ba tấm bản đồ và tìm cách giúp những người khác dễ dàng hiểu được thông tin đó. Chẳng hạn:

- Bản đồ định vị của bạn có thể giúp bạn đảm bảo rằng những nhóm bạn làm việc cùng thật sự hiểu mục đích của họ trong tổ chức, khách hàng của họ là ai, và công việc của họ ảnh hưởng tới người khác như thế nào.
- Bản đồ địa hình của bạn có thể giúp làm nổi bật những điểm ma sát (friction) và khoảng trống giữa các nhóm, và khai thông những lối giao tiếp.
- Bản đồ kho báu của bạn có thể giúp bạn đảm bảo mọi người biết chính xác họ đang cố đạt được điều gì và vì sao.

Bạn sẽ có thể xua tan một số phần của bản đồ thông qua việc học hỏi hằng ngày, nhưng bạn sẽ phải chủ ý đặt mục tiêu để xua tan những phần khác. Một chủ đề cốt lõi của chương này là tầm quan trọng của việc biết mọi thứ: có được ngữ cảnh liên tục và một cảm nhận về những gì đang diễn ra. Việc biết mọi thứ đòi hỏi cả kỹ năng lẫn cơ hội, và bạn có thể sẽ phải nỗ lực với nó một thời gian trước khi bắt đầu nhìn thấy những gì mình đang không nhìn thấy.

Hãy bắt đầu với kỹ năng. Tôi đã trải qua vài tháng ở vùng quê Ireland trong thời kỳ đại dịch và đi rất nhiều buổi dạo bước giữa thiên nhiên với những người bạn sống ở đó. Lúc đầu, tôi tưởng mình đã nhìn thấy mọi thứ có thể nhìn thấy: một khóm hoa mao địa hoàng (foxglove) hay một cây sồi, những thứ nổi bật và đẹp đẽ. Nhưng các bạn tôi thì nhìn thấy nhiều hơn tôi. Họ dừng lại bên một vũng bùn mà tôi sẽ chẳng buồn nhìn tới lần thứ hai và chỉ ra dấu chân của một con chồn thông (pine marten). Họ nhặt ra những chiếc lá mà tôi hẳn đã gạt đi cho là cỏ dại, và lưu ý rằng chúng ngon và có vị cay nồng, một kho báu đối với người đi hái lượm. Ngay cả lũ trẻ cũng nhìn thấy những bông hoa nhỏ hoặc lao tới một vạt dâu tây dại mà tôi đã bước qua mà chẳng để ý. Tại sao họ có thể nhìn thấy tất cả những thứ này còn tôi thì không? Bởi vì họ đã học cách chú ý và họ biết mình đang tìm kiếm điều gì.

Chú ý nghĩa là tỉnh táo trước những sự thật có ảnh hưởng tới các dự án hoặc tổ chức của bạn. Và điều đó nghĩa là liên tục sàng lọc thông tin ra khỏi mớ tạp âm xung quanh mình. Nếu bạn có thể rèn cho bộ não mình nói "Cái này thú vị đây!" và ghi nhớ những sự thật mà mình có thể cần đến sau này, bạn sẽ bắt đầu thêm chi tiết vào những tấm bản đồ của mình và xây dựng kỹ năng tổng hợp thông tin mới.

Những loại sự thật nào là hữu ích? Bất cứ điều gì có thể giúp bạn hoặc người khác có ngữ cảnh cho công việc của mình, di chuyển trong tổ chức, hoặc tiến tới các mục tiêu của mình. Dưới đây là một vài ví dụ:

- Một buổi thuyết trình all-hands (họp toàn công ty) của công ty về một đợt đẩy mạnh marketing sắp tới có thể là một dấu hiệu cho thấy những đợt tăng vọt lưu lượng (traffic spike) khổng lồ mà bạn chưa sẵn sàng đối phó đang ập về phía mình.
- Director (giám đốc) của bạn yêu cầu bạn nhận một dự án mà bạn không có thời gian để làm, nhưng bạn biết những senior engineer nào trong tổ chức của mình đang sẵn sàng nắm lấy cơ hội để mài giũa, mở rộng kỹ năng của họ.
- Một sự thay đổi trong các ưu tiên của công ty có thể có nghĩa là một nền tảng (platform) mà bạn từng cân nhắc nhưng đã gác lại có thể đã trở thành một khoản đầu tư tuyệt vời.
- Cơ sở dữ liệu (database) của bạn vừa biến mất, và bạn nhớ ra mình đã nhận được một email về việc bảo trì mạng.

Theo thời gian, bạn sẽ quen với cách tin tức lan truyền trong tổ chức của mình và những gì bạn nên chú ý. Bạn sẽ biết những email nào mình cần đọc và những cuộc họp nào mình cần đến. Nếu bộ não của bạn không tự nhiên có tính "dính" để lưu giữ loại thông tin này, tôi khuyên bạn hãy tự thử thách mình bằng cách ghi chép lại những sự thật có thể hữu ích về sau, chỉ để tự đưa mình vào thói quen chú ý. Hãy xem việc thu thập ngữ cảnh như một kỹ năng cần xây dựng như một phần trong công việc của bạn.

Nhưng việc để ý chỉ đưa bạn đi được tới một mức nào đó thôi. Chú ý chẳng giúp ích gì nếu bạn không có quyền tiếp cận những quyết định và những cuộc thảo luận có ảnh hưởng tới công việc của mình. Tuy bạn có thể được tiếp cận một dòng chảy hằng ngày gồm các cuộc họp, email, và những tin nhắn @here đáng tiếc trên Slack, vẫn còn rất nhiều thông tin khác mà bạn sẽ không thể hỏi xin trừ khi bạn biết là nó tồn tại. Làm thế nào để bạn lọt được vào "căn phòng nơi mọi chuyện diễn ra"? Tôi sẽ chia sẻ một vài chiến lược trong chương này.

> _**Giải thích:** "The room where it happens" (căn phòng nơi mọi chuyện diễn ra) là một câu nổi tiếng lấy từ vở nhạc kịch Hamilton — ám chỉ căn phòng kín nơi những người có quyền lực thực sự ra các quyết định quan trọng, mà người ngoài không được dự. Ý tác giả: muốn có ảnh hưởng, bạn cần tìm cách hiện diện ở nơi các quyết định thực sự được đưa ra, chứ không chỉ đứng ngoài nghe lại._


### Bản Đồ Định Vị: Có Được Góc Nhìn Tổng Thể (The Locator Map: Getting Perspective)

Khi bạn trưởng thành về thâm niên, việc tạo ra tác động thực sự sẽ đồng nghĩa với việc bạn có thể đặt công việc của mình vào một bối cảnh lớn hơn, và nhận ra rằng quan điểm của bạn bị ảnh hưởng nặng nề bởi nơi bạn đang đứng. (Hình 2-1 có lẽ cho ta một góc nhìn hơi quá rộng.)

_(Hình 2-1: Một bản đồ định vị của thiên hà Milky Way (ảnh Milky Way gốc của Jean Beaufort, CC0).)_

> _**Giải thích:** "Locator map" là tấm bản đồ nhỏ với dấu chấm "Bạn đang ở đây" — giống như tấm sơ đồ ở trung tâm thương mại hay khu du lịch, giúp bạn biết mình đang đứng đâu trong tổng thể. Tác giả dùng hình ảnh phóng to ra tận quy mô cả thiên hà để châm biếm rằng đôi khi ta cần lùi lại thật xa mới thấy được mình nhỏ bé thế nào trong bức tranh lớn._

Tất nhiên, mọi người khác mà bạn làm việc cùng cũng sẽ có quan điểm riêng của họ: dấu "Bạn đang ở đây" của họ sẽ nằm ở một chỗ khác trên bản đồ. Nếu bạn muốn ra những quyết định tốt, bạn sẽ cần có khả năng nhìn từ một số trong những góc nhìn khác đó.

Bạn càng dành nhiều thời gian đắm mình vào một lĩnh vực bất kỳ và học những sắc thái tinh tế của công việc trong scope (phạm vi công việc/trách nhiệm) của mình, thì lĩnh vực đó sẽ càng trở nên phong phú và phức tạp hơn đối với bạn. Khi bạn hiểu con người, các vấn đề, và các mục tiêu, bạn sẽ ngày càng tập trung vào chúng. Sự tập trung đó mang lại chiều sâu và sự thấu hiểu, nhưng nó đi kèm với một vài rủi ro, đặc biệt là đối với một staff engineer.

Bây giờ hãy cùng xem xét bốn rủi ro đó.

#### Đặt sai thứ tự ưu tiên (Prioritizing badly)

Khi mọi người xung quanh bạn đều quan tâm đến cùng một tập hợp những thứ giống nhau, ta rất dễ phóng đại tầm quan trọng của những thứ đó. Các vấn đề tồn tại bên ngoài nhóm của bạn có thể bắt đầu trông đơn giản hoặc không quan trọng khi đem ra so sánh. Đó là lý do bạn thấy các team đưa ra những quyết định kiểu cực đại cục bộ (local maximum) mà tôi đã nói đến ở Chương 1: cái cực đại cục bộ ấy bắt đầu có vẻ thực sự quan trọng. Bạn càng dành nhiều thời gian chăm chú nhìn vào các vấn đề của riêng nhóm mình, thì chúng càng có vẻ đặc biệt, độc nhất vô nhị và xứng đáng có những giải pháp đặc biệt, độc nhất vô nhị. Và đôi khi đúng là như vậy thật! Nhưng hiếm khi tìm thấy một vấn đề thực sự hoàn toàn mới mẻ. Nếu bạn chịu kiểm tra những gì người đi trước đã làm (prior art) và những giải pháp đã có sẵn từ trước, bạn sẽ tốn ít thời gian hơn cho việc phát minh lại bánh xe.

#### Đánh mất sự đồng cảm (Losing empathy)

Ta rất dễ tập trung quá mức rồi quên mất rằng phần còn lại của thế giới vẫn đang tồn tại, hoặc bắt đầu nghĩ về các lĩnh vực công nghệ khác như thể chúng tầm thường so với lĩnh vực phong phú, đầy sắc thái tinh tế của mình. Cứ như thể bạn bắt đầu nhìn thế giới qua một thấu kính mắt cá (fish-eye lens) khiến cho thứ ngay trước mặt bạn trở nên to lớn và ép mọi thứ còn lại vào vùng rìa. Bạn có thể đánh mất sự đồng cảm với công việc mà các team khác đang làm: "Cái vấn đề mà họ đang giải quyết ấy dễ ợt. Tôi giải xong trong một cuối tuần thôi."

Những từ ngữ bạn dùng, những điều bạn chọn giải thích thay vì những điều bạn để ngầm hiểu, và những động cơ mà bạn gán cho người khác — tất cả đều sẽ bị ảnh hưởng bởi góc nhìn của bạn. Đó là lý do tại sao việc giao tiếp giữa kỹ sư với những người không phải kỹ sư có thể khó khăn đến vậy. Hình 2-2 kể một câu chuyện quen thuộc về việc ta dễ dàng hiểu sai như thế nào về những gì người khác biết về lĩnh vực của mình.

Sự mất đi đồng cảm cũng xuất hiện trong các incident (sự cố), nơi các team có thể bị cuốn vào những chi tiết kỹ thuật thú vị của vấn đề mà quên mất rằng có những người dùng đang chờ hệ thống được khôi phục hoạt động trở lại.

_(Hình 2-2: Ta rất dễ đánh mất góc nhìn về những gì người khác biết (nguồn: https://xkcd.com/2501 của Randall Munroe).)_

#### Phớt lờ những tiếng ồn nền (Tuning out the background noise)

Nếu một failure mode (kiểu thất bại/lỗi điển hình) là việc các mối bận tâm của team bạn có vẻ quan trọng hơn của mọi người khác, thì một failure mode khác lại hoàn toàn ngược lại: bạn ngừng nhận ra các vấn đề luôn! Nếu bạn đã làm việc xoay quanh cùng một file cấu hình bầy nhầy hay một quy trình deploy hỏng hóc suốt nhiều tháng trời, có thể bạn đã quen với nó đến mức ngừng coi nó là thứ cần phải sửa. Tương tự, có thể bạn không nhận ra rằng một thứ ban đầu chỉ hơi khó chịu một chút đã từ từ trở nên tệ hơn. Có thể một vấn đề đang gần biến thành một cuộc khủng hoảng, nhưng bạn thậm chí còn chẳng nhận ra nó nữa, nên bạn không thể khách quan đánh giá về việc bạn cần phản ứng nhanh đến mức nào.¹

#### Quên mất công việc này để làm gì (Forgetting what the work is for)

Việc ở trong silo (ốc đảo biệt lập) của mình có thể đồng nghĩa với việc bạn mất kết nối với những gì đang diễn ra ở những nơi khác trong công ty. Nếu nhóm của bạn ban đầu nhận một dự án nào đó để giải quyết một mục tiêu lớn hơn, thì dự án ấy có thể vẫn còn đang tiếp diễn ngay cả khi mục tiêu kia chẳng còn quan trọng nữa hoặc đã được giải quyết theo một cách nào đó khác rồi. Nếu bạn chỉ làm việc trên đúng phần nhỏ bé của riêng mình trong một dự án, thì ta rất dễ ngừng nghĩ về việc dự án ấy nhằm mục đích gì. Bạn có thể trượt vào một thế giới nơi ai cũng chỉ làm phần nhỏ bé của riêng mình và chẳng ai cảm thấy họ chịu trách nhiệm cho kết quả cuối cùng. Bạn cũng có thể đánh mất tầm nhìn về khía cạnh đạo đức của những gì mình đang làm, và rồi thấy bản thân đang làm một thứ mà nếu lùi lại và suy nghĩ về toàn cảnh bức tranh thì bạn sẽ chẳng thực sự thấy ổn chút nào.

## Nhìn Rộng Hơn (SEEING BIGGER)

Hãy mở org chart (sơ đồ tổ chức) của công ty bạn lên và nhìn vào chỗ mà nhóm của bạn cùng những nhóm khác mà bạn quan tâm kết nối với phần còn lại của tổ chức. Khi bạn mở rộng phần bản đồ mà mình có thể nhìn thấy, nhóm của bạn có thể trông nhỏ bé hơn nhiều, và cái đinh ghim "Bạn đang ở đây" của bạn có thể cho cảm giác ở cách rất xa nơi mà mọi hành động đang diễn ra. Nhưng nếu thiếu góc nhìn tổng thể, bạn không thể làm việc có tác động được. Trong phần này, chúng ta sẽ xem xét một vài kỹ thuật khác để nhìn được bức tranh lớn hơn.

### Mang góc nhìn của một người ngoài cuộc (Taking an outsider view)

Nhiều năm trước, khi tôi là người mới nhất trong một team hạ tầng, sau vài tuần đồng nghiệp Mark của tôi nhận xét: "Có một biểu cảm trên mặt mà cậu hay làm mỗi khi tôi mô tả các hệ thống của bọn mình..." Đúng là tôi đã từng nghĩ rằng vài hệ thống cũ kỹ cần được thay thế, nhưng tôi đã không nhận ra rằng mình lại để lộ ý kiến của bản thân rõ ràng (và bất lịch sự) đến thế trên gương mặt. Hai năm sau, công sức làm việc cật lực của team đồng nghĩa với việc kiến trúc đã được cải thiện vượt bậc. Chúng tôi tự hào về thành quả ấy. Tôi nghĩ nó cũng khá ổn đấy chứ! Cho đến khi một người mới gia nhập và… để lộ ý kiến của họ khá rõ ràng trên gương mặt. Đến lúc đó, tôi đã trở thành một người trong cuộc của team. Tôi cần một "người mới" còn mới hơn nữa để giúp mình nhìn ra các vấn đề một lần nữa.

Khi người mới trong team của bạn nhìn vào một mớ kiến trúc rối rắm hay một đống nợ kỹ thuật (technical debt), họ không có chút bối cảnh lịch sử nào cả. Như đồng nghiệp của tôi, Dan Na, nói, một người mới thì lúc nào cũng có thể nhìn thấy các vấn đề. Họ đã không có mặt suốt quá trình thay đổi từ từ và những con ếch bị luộc ấy: họ chỉ đang nhìn thấy tình huống thô nguyên đúng như nó vốn là. Không bị các định kiến chi phối, họ tự do nhìn quanh và hỏi: "Thực ra ở đây đang diễn ra chuyện gì vậy? Có bất kỳ thứ gì trong số này thực sự hoạt động không?"

> **Cảnh báo**
> Là người mới không phải là tấm giấy phép cho phép bạn làm một kẻ khó ưa. Với cái nhìn của người biết sau (hindsight), ta rất dễ buông lời: "Cái này tệ quá! Sao họ không đơn giản là…" Nhưng hãy giữ sự khiêm tốn và giả định rằng có những lý do chính đáng cho việc mọi thứ đang là như vậy. Nhóm principal engineer của Amazon thừa nhận điều này trong một trong các tôn chỉ cộng đồng của họ: "Tôn trọng những gì đã có từ trước".

Là người mới chính là cơ hội tốt nhất bạn sẽ có để đạt được một góc nhìn của người hoàn toàn ngoài cuộc, nhưng với tư cách là một staff engineer, bạn nên cố gắng giữ góc nhìn này mọi lúc. Bạn cần có khả năng nhìn vào chính nhóm của mình như thể bạn không phải là một thành viên trong đó, và thành thật về những gì bạn thấy. Liệu các quyết định kỹ thuật của các bạn có chỉ hợp lý đối với những người đã quên mất rằng có một thế giới tồn tại bên ngoài team của mình hay không? Nếu tất cả các bạn ngừng làm công việc mà mình đang làm, thì phải bao lâu sau những người khác mới nhận ra hoặc bận tâm? Liệu bạn có bị cuốn vào công nghệ đến mức quên mất mục tiêu ban đầu của mình là gì không? Mọi thứ thế nào rồi? Bốn phần tiếp theo sẽ đưa ra các kỹ thuật để nhìn nhận mọi thứ như một người ngoài cuộc.

---

¹ Một phép ẩn dụ phổ biến, con ếch bị luộc (the boiling frog), nói rằng nếu bạn thả một con ếch vào một nồi nước đang sôi, nó sẽ nhảy ra, nhưng nếu bạn bỏ một con ếch vào nước lạnh rồi tăng nhiệt độ lên thật từ từ, bạn có thể đun nước đến điểm sôi và làm con ếch chết. Phép ẩn dụ này thường được dùng như một câu chuyện cảnh tỉnh để minh họa rằng sự thay đổi từ từ có thể trở thành điều bình thường, và rằng chúng ta có thể trượt dần vào thảm họa mà không hề phản ứng lại. Tôi đã thấy nhẹ nhõm biết bao khi biết được rằng những con ếch thật ngoài đời không hành xử như vậy: chúng cứ thế nhảy ra thôi! Hãy để mấy chú ếch tội nghiệp được yên, nhưng phép ẩn dụ thì vẫn hữu ích.


### Thoát khỏi buồng vang (Escaping the echo chamber)

Khi bạn rơi vào một buồng vang (echo chamber — môi trường mà mọi người bạn gặp đều cùng chia sẻ một bộ quan điểm), việc kết nối với những người đồng cấp (peer) ở các nhóm khác và phát hiện ra rằng một số quan điểm của họ thật sự… khác biệt có thể là một cú sốc.

> _**Giải thích:** "Echo chamber" (buồng vang) là ẩn dụ về một không gian khép kín, nơi âm thanh dội đi dội lại nên bạn chỉ nghe thấy chính tiếng vọng của mình. Áp vào đời thực: nếu cả phòng làm việc của bạn đều tin "độ ổn định là trên hết", bạn sẽ ngày càng tin chắc điều đó hơn vì chẳng ai phản biện — cho tới khi gặp người ở nhóm khác nghĩ ngược lại._

Sau hơn một thập kỷ làm việc ở tầng đáy của stack (lớp/ngăn xếp công nghệ) trong các vai trò infrastructure (hạ tầng), tôi đã thật sự bị sốc khi lần đầu làm việc với các đội product engineering (kỹ thuật sản phẩm). Họ di chuyển nhanh, dám chấp nhận rủi ro, và cho rằng việc tạo ra những tính năng mà khách hàng yêu thích ít nhất cũng quan trọng ngang với việc những tính năng đó có độ tin cậy vững chắc như bàn thạch. Những cuộc tranh luận của chúng tôi đã lay chuyển một vài niềm tin tôi từng đinh ninh và khiến chúng trở nên đa chiều hơn.

Tìm kiếm những peer ở các nhóm khác là một phần quan trọng trong công việc của bạn. Hãy xây dựng những mối quan hệ thân thiện với các staff engineer khác. Hãy đạt tới mức mà cả hai có thể nói thẳng sự thật với nhau mà không gây căng thẳng, bởi vì bạn đã tích lũy được rất nhiều thiện chí. Điều này bao gồm việc thấu hiểu mọi quan điểm tiêu cực mà các đội khác đang giữ về nhóm của bạn — nếu bạn bắt đầu nhìn ra điều gì hợp lý trong những nhận xét của họ, bạn sẽ làm việc tốt hơn. Hãy xem các staff engineer khác cũng là đội của bạn, chẳng kém gì bất kỳ đội nào mà bạn đang là thành viên.

Nguyên tắc tương tự cũng áp dụng xuyên suốt các tổ chức (organization). Trong Hình 2-3 và Hình 2-4, tôi mô tả mỗi staff engineer có scope (phạm vi công việc/trách nhiệm) gói gọn trong một group (nhóm), và mỗi principal engineer có scope gói gọn trong một org. Tuy cấu trúc thực tế sẽ khác nhau, nhưng điểm mấu chốt là hãy là một phần của thứ gì đó lớn hơn đội hay nhóm của riêng bạn, để bạn có được cái nhìn khách quan hơn về việc mọi người đang làm gì.

_(Hình 2-3: Một ví dụ về tổ chức software engineering. Mỗi group ở đây chứa nhiều đội. Trong công ty này, scope của mỗi staff engineer là một group duy nhất, và họ tự xem mình vừa là thành viên của group đó, vừa là thành viên của một "đội" ảo lớn hơn gồm các staff engineer.)_

_(Hình 2-4: Nhiều tổ chức engineering bên trong một công ty, mỗi tổ chức đều có một staff engineer. Mỗi principal engineer thuộc về org riêng của mình, nhưng cũng là một phần của đội ảo gồm các principal engineer.)_

Hãy đi xa hơn phạm vi engineering: xây dựng quan hệ với những người làm product, customer support (hỗ trợ khách hàng), nhân sự hành chính (administrative staff), và nhiều hơn nữa. Nếu công việc của bạn ảnh hưởng đến họ hoặc công việc của họ ảnh hưởng đến bạn, hãy chủ động thân thiện và thấu hiểu góc nhìn của họ. Điều đó sẽ mang lại cho bạn một lối tư duy hoàn toàn mới về việc điều gì là quan trọng đối với bộ phận của bạn hoặc với doanh nghiệp của bạn.

### Điều gì thật sự quan trọng? (What's actually important?)

Kết thân với những người không làm kỹ thuật còn tốt cho góc nhìn của bạn theo một cách khác nữa: Là một kỹ sư, ta rất dễ bị cuốn hút vào công nghệ. Nhưng công nghệ chỉ là phương tiện để đạt tới một mục đích nào đó. Xét cho cùng, bạn ở đây là để giúp người sử dụng lao động (employer) của mình đạt được các mục tiêu của họ. Bạn nên biết những mục tiêu đó là gì. Bạn nên biết điều gì là quan trọng.

Một startup sẽ có định nghĩa về điều quan trọng khác với một gã khổng lồ công nghệ đồ sộ hay một tổ chức phi lợi nhuận địa phương. Một sản phẩm đã trưởng thành sẽ có những nhu cầu khác với một sản phẩm còn non trẻ. Một số mục tiêu, và do đó một số dự án, quan trọng hơn những cái khác. Hình 2-5 cho thấy một dự án có cảm giác như là trung tâm của vũ trụ đối với bạn lại có thể kém quan trọng hơn nhiều khi nhìn vào bức tranh lớn hơn. Thứ tự ưu tiên sẽ thay đổi theo thời gian, nên hãy hiểu điều gì quan trọng ngay lúc này. Nếu khách hàng của bạn đang lũ lượt rời bỏ vì sản phẩm của bạn thiếu những tính năng cốt lõi mà các đối thủ cạnh tranh đã có, thì đây có lẽ không phải lúc để thúc đẩy việc tập trung vào nợ kỹ thuật (technical debt). Nếu mọi thứ đang thuận buồm xuôi gió và bạn đang dự đoán sẽ có tăng trưởng, thì đây có thể là thời điểm tuyệt vời để đảm bảo nền móng của bạn thật vững chắc.

_(Hình 2-5: Đặt dự án của bạn vào đúng bối cảnh. Bản nâng cấp đó có thể là phần việc quan trọng nhất mà tổ chức của bạn đang có, nhưng những người nhìn vào bức tranh lớn hơn sẽ không thấy nó quan trọng.)_

Các mục tiêu của một công ty còn vượt ra ngoài những mục tiêu (objective) và chỉ số (metric) được tuyên bố chính thức; chúng bao gồm cả những thứ như "tiếp tục tồn tại", "có đủ tiền để trả lương cho mọi người", và "có một danh tiếng tốt". Đồng nghiệp của tôi, Trish Craine, head of operations cho mảng engineering tại Squarespace, gọi đây là "những mục tiêu lúc nào cũng đúng". Đây là những nhu cầu của công ty hiển nhiên đến mức chúng chỉ thật sự được nói ra khi chúng đang bị đe dọa. Sản phẩm hoặc dịch vụ mà tổ chức của bạn cung cấp phải hoạt động được. Khách hàng của nó phải muốn dùng nó. Việc triển khai (deploy) nó không được chậm chạp đến mức đau khổ. Hãy hiểu cả những mục tiêu ngầm định lẫn những mục tiêu được nêu rõ ràng.

> **Mẹo (Tip)**
>
> Theo thời gian, các ưu tiên của công ty bạn sẽ thay đổi và những phần trên bản đồ của bạn sẽ lại mờ sương trở lại. Để luôn cập nhật về điều gì là quan trọng, hãy chú ý đến các cuộc họp all-hands (họp toàn thể) của nhóm bạn và của các nhóm khác, hãy đề nghị có những buổi one-on-one (1:1 — gặp riêng trao đổi trực tiếp) kiểu skip-level (vượt cấp) với manager của manager bạn, và tìm cơ hội gặp mặt trực tiếp với khách hàng hoặc với các đội đang phụ thuộc vào bạn. Nếu bạn không có bối cảnh kinh doanh (business context) về việc tại sao (hay liệu) công việc của bạn có ý nghĩa hay không, hãy đi hỏi cho ra.

Cũng hãy để ý khi các mục tiêu thay đổi, vì điều đó có thể có nghĩa là scope hoặc trọng tâm của bạn cũng nên thay đổi. Không sao cả nếu bạn không đang làm việc quan trọng nhất, nhưng việc bạn đang làm không nên là một sự lãng phí thời gian của bạn. Nếu bạn không thể tự giải thích cho bản thân tại sao việc bạn đang làm cần đến một staff engineer, thì có lẽ bạn đang làm sai việc.

### Khách hàng của bạn quan tâm điều gì? (What do your customers care about?)

Charity Majors, CTO của Honeycomb, thường phát những miếng sticker (nhãn dán) ghi rằng: "Số chín chẳng có nghĩa lý gì khi người dùng không hài lòng." "Số chín" (nines) ở đây ám chỉ các service level objective (SLO — mục tiêu mức dịch vụ), một cơ chế phổ biến để đo lường độ sẵn sàng (availability) của hệ thống. "Ba phẩy năm số chín về độ sẵn sàng" nghĩa là 99,95% thời gian, dịch vụ ở trạng thái hoạt động bình thường. SLO rất hữu ích, nhưng như Majors chỉ ra, chúng không kể hết toàn bộ câu chuyện. Bởi vì rốt cuộc ai là người định nghĩa "sẵn sàng" nghĩa là gì?

> _**Giải thích:** Trong ngành vận hành hệ thống, độ sẵn sàng thường được nói bằng "số chín": "ba số chín" = 99,9%, "bốn số chín" = 99,99%, càng nhiều số chín thì thời gian downtime (chết hệ thống) càng ít. "Ba phẩy năm số chín" = 99,95%. Ý của câu sticker: dù dashboard của bạn báo 99,95%, nếu người dùng vẫn thấy ức chế khi dùng thì những con số đẹp đó vô nghĩa._

Mohit Suley, một engineering manager và cựu principal engineer tại Microsoft, từng kể về việc đội của ông truy tìm và liên hệ với các ISP (nhà cung cấp dịch vụ Internet) không đáng tin cậy, nơi mà công cụ tìm kiếm của họ, Bing, không truy cập được. Không phải Bing bị hỏng, nhưng như Suley nói, "Người dùng không phân biệt giữa dịch vụ DNS, ISP, CDN của bạn, hay endpoint của bạn, dù đó là cái gì đi nữa. Cuối ngày, có một mớ website chạy được, và một mớ thì không." Bạn cần đo lường sự thành công từ góc nhìn của người dùng. (Nếu khách hàng của bạn là các đội khác bên trong công ty của bạn, điều này vẫn đúng!) Nếu bạn không hiểu khách hàng của mình, bạn không có góc nhìn thật sự về điều gì là quan trọng.

### Các vấn đề của bạn đã từng được giải quyết trước đây chưa? (Have your problems been solved before?)

Một trong những nguyên tắc (tenet) của Amazon, "tôn trọng những gì đã có trước đó", bao gồm cả lời nhắc rằng "nhiều vấn đề về bản chất không hề mới". Bạn sẽ nghĩ ra được những giải pháp tốt hơn nếu bạn nghiên cứu xem người khác đã làm gì trước khi bạn tự tạo ra một thứ gì đó mới. Hãy nhớ rằng mục tiêu của bạn là giải quyết vấn đề, chứ không nhất thiết là viết code để giải quyết nó. Hãy dành thời gian để hiểu những gì đã tồn tại sẵn — bên trong lẫn bên ngoài tổ chức của bạn — trước khi xây dựng một thứ gì đó mới.[^2]

> **Góc nhìn ngành (Industry Perspective)**
>
> Hãy tìm hiểu xem những người khác trong ngành đã giải quyết ra sao những vấn đề mà bạn đang xử lý. Các ấn phẩm và nguồn tài liệu mà bạn ưa thích sẽ tùy thuộc vào sở thích của bạn, nhưng dưới đây là vài nguồn tôi thấy giá trị về kiến trúc (architecture), technical leadership (lãnh đạo kỹ thuật) và độ tin cậy phần mềm (software reliability). Tôi rất thích các hội nghị LeadDev và SREcon, và cố gắng tham dự càng nhiều càng tốt. LeadDev có một track (chuyên đề) hội nghị mới (tại thời điểm viết sách) tên là StaffPlus. Tôi có đứng ra dẫn dắt (host) một số sự kiện của họ, nên tôi không thể hoàn toàn khách quan, nhưng tôi cho rằng nó xuất sắc!
>
> Về các cuộc trò chuyện trực tuyến, tôi thích Rands Leadership Slack: các kênh #architecture và #staff-principal-engineering là vàng ròng. Kênh #staffplus của LeadDev Slack cũng rất sôi nổi trong các sự kiện.
>
> Tôi đăng ký nhận bản tin hằng tháng InfoQ Software Architects' Newsletter, cùng với báo cáo VOID, và SRE Weekly. Tôi đọc bản tin Raw Signal để mỗi tuần lại được tiếp một liều góc nhìn của manager. Tôi cũng háo hức chờ đợi bản Thoughtworks Radar ra hằng quý.
>
> Bất kể bạn ở lĩnh vực (domain) nào thì lĩnh vực đó cũng sẽ có những ấn phẩm riêng của nó. Hãy dùng chúng để duy trì góc nhìn tổng thể và phát hiện những ý tưởng mới mà bạn có thể khám phá khi cần đến. Chúng cũng sẽ giúp bạn không ngừng học hỏi.

## Bản Đồ Địa Hình: Định Hướng Trên Địa Thế (The Topographical Map: Navigating the Terrain)

Một bản đồ định vị (locator map) cho bạn góc nhìn tổng thể, nhưng bạn không thể dùng nó để định hướng đường đi. Bạn cần thêm một bản đồ khác: một bản đồ thể hiện địa hình (terrain).

Các nhà địa chất nghiên cứu kiến tạo mảng (plate tectonics), tức cái cách mà những mảng khổng lồ thuộc thạch quyển (lithosphere) của Trái Đất (xem Hình 2-6) dịch chuyển va vào nhau theo thời gian, hình thành nên núi non và rãnh sâu, tạo ra động đất và hoạt động núi lửa. "Kiến tạo đội nhóm" (team tectonics) cũng có những đặc tính tương tự. Khi các vùng trách nhiệm va đập vào nhau, chúng hình thành nên một địa thế tổ chức (organizational terrain), với đầy đủ những vùng chồng lấn và xung đột, những dãy núi và những vực thẳm.

> _**Giải thích:** Tác giả mượn hình ảnh kiến tạo mảng trong địa chất: vỏ Trái Đất gồm nhiều mảng lớn trôi chậm, chỗ chúng xô vào nhau thì nhô lên thành núi hoặc nứt ra thành vực, gây động đất. Liên hệ với công ty: các đội/bộ phận cũng giống các mảng đó — nơi ranh giới trách nhiệm của họ "va" vào nhau thường sinh ra chồng chéo, mâu thuẫn và "địa hình" gập ghềnh mà bạn phải biết cách đi qua._

_(Hình 2-6: Bản đồ đơn giản hóa các mảng kiến tạo chính của Trái Đất. (phỏng theo: Scott Nash, thuộc phạm vi công cộng, https://oreil.ly/UdeNz).)_

Các đợt tái cơ cấu (reorganization) có thể làm gián đoạn việc giao tiếp giữa những nhóm vốn cần phối hợp chặt chẽ với nhau. Những đội đang chịu tải nặng có thể co cụm lại và dựng lên các rào chắn. Một lãnh đạo cấp cao (senior leader) mới có thể gây ra một trận động đất làm tái định hình toàn bộ địa hình chỉ sau một đêm. Việc định hướng đường đi trong một tổ chức (xem Hình 2-7) đòi hỏi phải có một bản đồ địa hình.

_(Hình 2-7: Một staff engineer đang định hướng đường đi qua địa hình hiểm trở.)_

### Địa Hình Gập Ghềnh (ROUGH TERRAIN)

Hãy cùng khám phá một vài khó khăn mà bạn sẽ gặp phải nếu lên đường thực hiện một sứ mệnh mà không có một bản đồ địa hình chi tiết.

#### Những ý tưởng hay của bạn không tạo được sức hút (Your good ideas don't get traction)

Việc bạn đúng về một nhu cầu cần thay đổi mới chỉ là chưa tới một nửa cuộc chiến. Bạn sẽ phải thuyết phục những người khác rằng bạn đúng, và còn khó hơn nữa, thuyết phục họ quan tâm đến việc bạn đúng. Điều đó có nghĩa là phải biết cách tạo đà (momentum) bên trong tổ chức của bạn: tìm ra ai có thể đứng ra làm sponsor (người bảo trợ) cho ý tưởng của bạn hoặc giúp nó lan tỏa, và làm sao bạn đưa được nó về tới vạch đích và biến nó thành "có thật".

#### Bạn không biết được những đoạn khó cho tới khi đặt chân tới đó (You don't find out about the difficult parts until you get there)

Nhiều hành trình tưởng chừng hiển nhiên lại có một vài điểm then chốt mà chưa ai tìm ra cách vượt qua. Bạn có thể đang định leo lên một vách đá đã từng đánh bại biết bao người trước đó. Các staff engineer thường có thể định hướng vượt qua những chướng ngại vật mà những kỹ sư ít kinh nghiệm hơn không vượt được, và rất có thể bạn sẽ thành công ở nơi mà người khác đã thất bại. Nhưng nếu bạn biết những chỗ mà người ta từng mắc kẹt trong quá khứ, bạn có thể chọn một con đường khác hoặc giải quyết phần khó nhất của vấn đề trước tiên, để rồi những người khác sẽ tin rằng dự án xứng đáng để họ bỏ công sức.

#### Mọi thứ đều mất nhiều thời gian hơn (Everything takes longer)

Trừ phi bạn hiểu được cách tổ chức của mình vận hành, những quyết định lẽ ra phải đơn giản và rõ ràng lại sẽ kéo dài hàng tháng hoặc hàng quý. Cơ chế vận hành của các chu kỳ lập kế hoạch (planning cycle) trong tổ chức cũng sẽ ảnh hưởng đến bạn. Có những thời điểm trong năm mà việc thuyết phục để được cấp nhân sự (staffing) cho một dự án mới hoặc việc tập hợp mọi người cùng hướng về một mục tiêu nào đó sẽ dễ dàng hơn. Nếu bạn công bố một sáng kiến ngay sau khi các OKR engineering hằng quý vừa được chốt, bạn sẽ phải vất vả chiến đấu và có thể phải chờ thêm một quý nữa mới thấy được bất kỳ tiến triển nào hướng tới mục tiêu của mình.

[^2]: Đó cũng là lý do vì sao các tài liệu thiết kế (design document) nên có một phần "các phương án đã cân nhắc" (alternatives considered); chúng ta sẽ bàn nhiều hơn về design doc ở Chương 5.


## Hiểu Về Tổ Chức Của Bạn (UNDERSTANDING YOUR ORGANIZATION)

Các kỹ sư đôi khi gạt bỏ những kỹ năng về mặt tổ chức, coi chúng chỉ là "chính trị" (politics), nhưng những kỹ năng này là một phần của kỹ thuật tốt: cân nhắc đến những con người là một phần của hệ thống, rõ ràng về bài toán bạn đang giải quyết, hiểu được các hệ quả dài hạn, và biết đánh đổi (trade-off) giữa các ưu tiên. Nếu bạn không biết cách điều hướng (navigate) trong tổ chức của mình, mọi thay đổi sẽ trở nên khó khăn hơn nhiều.

Trong mục này, tôi sẽ mô tả một số cách bạn có thể vén bớt màn sương mù và hiểu được địa hình của công ty mình. Điều đó bắt đầu từ việc đánh giá một số khía cạnh trong văn hóa của bạn, bao gồm: cái gì được ghi chép lại, mức độ tin cậy lẫn nhau cao đến đâu, mọi người háo hức hay e dè trước thay đổi, và các sáng kiến (initiative) mới đến từ đâu. Kiến thức này sẽ đặt ra kỳ vọng cho bạn về một hành trình trung bình: liệu việc tạo ra tiến triển có dễ dàng không? Sau đó, chúng ta sẽ xem xét một số chướng ngại vật và đường tắt sẽ xuất hiện trên tấm bản đồ địa hình (topographical map) của bạn.

### Văn Hóa Ở Đây Như Thế Nào? (What's the culture?)

Mỗi khi tôi phỏng vấn một ứng viên xin việc, câu hỏi đầu tiên của họ thường là: "Văn hóa ở đây thế nào?" Tôi từng chật vật để trả lời; biết bắt đầu từ đâu bây giờ? Người ta đã viết cả những pho sách dày cộp về văn hóa tổ chức. Tuy nhiên, giờ đây tôi nghĩ rằng trong phần lớn trường hợp, điều mọi người thực sự muốn hỏi là những câu này:

- Tôi sẽ có bao nhiêu quyền tự chủ (autonomy)?
- Tôi có cảm thấy mình được hòa nhập (included) không?
- Mắc lỗi ở đây có an toàn không?
- Tôi có được tham gia vào những quyết định ảnh hưởng đến mình không?
- Việc tạo tiến triển trên các dự án của tôi sẽ khó khăn đến mức nào?
- Mọi người có… bạn biết đấy… tử tế không?

Văn hóa công ty không phải là yếu tố duy nhất quyết định câu trả lời cho những câu hỏi này: cá nhân từng người và đội ngũ lãnh đạo cũng là một phần trong đó. Nhưng các tổ chức quả thật có "cá tính" riêng biệt của mình, nên hãy cùng bàn về văn hóa.

Nếu tổ chức của bạn đã công bố một bản tuyên bố về các giá trị hoặc nguyên tắc, điều đó có thể giúp bạn thấy được những gì các nhà lãnh đạo quan tâm nhất. Nhưng những giá trị ấy chỉ là khát vọng (aspirational): giá trị thật sự của công ty được phản ánh qua những gì thực sự diễn ra mỗi ngày.

Để hiểu rõ hơn về văn hóa kỹ thuật ở công ty bạn, dưới đây là một vài câu hỏi bạn có thể tự đặt ra cho mình hoặc thảo luận với một đồng nghiệp. Với hầu hết những câu này, không có câu trả lời đúng hay sai. Sẽ rất khó xoay xở nếu công ty bạn nằm hẳn ở một phía cực đoan nào đó, nhưng vẫn có rất nhiều khoảng không gian để thành công ở khoảng giữa.

#### Bí mật hay cởi mở? (Secret or open?)

Mọi người biết được bao nhiêu? Trong các tổ chức bí mật, thông tin là tiền tệ và chẳng ai dễ dàng cho không. Lịch làm việc của mọi người đều ở chế độ riêng tư. Các kênh Slack chỉ vào được khi có lời mời. Thường thì bạn vẫn có thể được cấp quyền truy cập vào một thứ gì đó nếu bạn yêu cầu, nhưng bạn phải biết là nó tồn tại đã! Khi mọi thông tin đều ở dạng "cần-mới-biết" (need-to-know), sẽ khó hơn để nảy ra những giải pháp sáng tạo hoặc thực sự hiểu được vì sao một thứ gì đó không hoạt động.

Trong các tổ chức cởi mở, bạn sẽ có quyền truy cập vào mọi thứ (kể cả những bản nháp đầu tiên còn lộn xộn!). Bạn có thể bị "mệt vì phải quyết định" (decision fatigue) khi lựa chọn xem nên tiếp nhận thông tin nào. Bạn có thể không biết tài liệu nào là chính thức và cần hành động, còn tài liệu nào chỉ là những ý tưởng còn sơ khai. Và thông tin cởi mở có thể dẫn đến nhiều drama hơn: sẽ khó hơn để âm thầm dập tắt những ý tưởng tồi.

Biết được kỳ vọng về mặt văn hóa xoay quanh việc chia sẻ là điều cốt yếu. Trong một nền văn hóa giữ kín tri thức, bạn sẽ đánh mất lòng tin của sếp nếu bạn chia sẻ lại điều mà họ đã nói riêng với bạn trong sự tin cậy. Trong một công ty cởi mở hơn, bạn sẽ bị xem là "chính trị" hoặc không đáng tin cậy nếu bạn giữ lại thông tin hoặc không đảm bảo rằng mọi người đều nắm được tình hình.

#### Truyền miệng hay ghi chép? (Oral or written?)

Cái gì được chia sẻ qua lời nói và cái gì được ghi chép lại? Việc viết lách và rà soát (review) tham gia vào các quyết định nhiều đến mức nào? Ở một số công ty, chuyện đưa ra một quyết định lớn ngay giữa một cuộc trò chuyện ngoài hành lang là điều bình thường, hoặc bạn chỉ phát hiện ra đồng nghiệp đã xây dựng xong một tính năng mới đồ sộ sau khi nó đã được phát hành (hoặc khi bạn bị "page" — bị gọi báo sự cố — vì nó). Ở những nơi làm việc khác, mỗi thay đổi phần mềm đều phải đi kèm một bản đặc tả (specification) chính thức, các yêu cầu, các chữ ký phê duyệt, và một danh sách kiểm tra phê duyệt (approvals checklist), và bạn có thể phải mất cả một quý cho một thay đổi chỉ vỏn vẹn một dòng.

May thay, hầu hết các nơi làm việc đều nằm đâu đó ở khoảng giữa. Nếu nơi của bạn ưa những cuộc trò chuyện chớp nhoáng, bạn có thể vấp phải sự phản đối nếu bạn dành thời gian ghi chép lại một quyết định — và một tài liệu thiết kế (design document) dài hơn một trang thì sẽ chẳng có ai đọc. Các công ty lớn hơn và trưởng thành hơn có xu hướng thận trọng hơn với các thay đổi. Nếu bạn đang ở một trong những công ty đó mà bạn không tạo ticket quản lý thay đổi (change management ticket) hay một design document, bạn sẽ bị xem là cẩu thả và thiếu trách nhiệm. Một đội mà tôi từng làm việc có một chiếc mũ cao bồi, nó sẽ được đặt lên bàn của bất kỳ thành viên nào trong đội vừa làm điều gì đó hơi quá kiểu "Miền Tây hoang dã" (Wild West). Đó là một cử chỉ thân thiện, nhưng cũng là một lời nhắc nhở hay.

> _**Giải thích:** "Wild West" (Miền Tây hoang dã) ám chỉ thời kỳ khai phá miền Tây nước Mỹ thế kỷ 19, nơi luật lệ lỏng lẻo và ai cũng tự hành động theo ý mình. Chiếc mũ cao bồi ở đây như một "giải thưởng đùa" trao cho người vừa tự ý làm gì đó mà bỏ qua quy trình — kiểu như "đi tự xử" thay vì làm theo luật chung._

#### Từ trên xuống hay từ dưới lên? (Top-down or bottom-up?)

Các sáng kiến đến từ đâu? Một nền văn hóa hoàn toàn từ dưới lên (bottom-up) là nơi nhân viên và các đội cảm thấy mình được trao quyền để tự đưa ra quyết định và đứng ra ủng hộ những sáng kiến mà họ cho là quan trọng. Tuy nhiên, khi những sáng kiến đó cần sự ủng hộ rộng rãi hơn, chúng sẽ chậm lại. Nếu các đội bất đồng về định hướng hoặc thứ tự ưu tiên, việc thiếu một "người ra quyết định" (decider) trung tâm có thể dẫn đến thế bế tắc.

Mặt khác, người ở một công ty hoàn toàn từ trên xuống (top-down) sẽ thấy việc lựa chọn sáng kiến và hành động dứt khoát dễ dàng hơn nhiều. Tuy nhiên, những quyết định đó sẽ không phải là những quyết định tốt nhất, bởi vì chúng thiếu đi ngữ cảnh tại chỗ (local context). Các kỹ sư nhiều khả năng sẽ cảm thấy bị kiểm soát và sẽ không được trao quyền để phản ứng với các thay đổi khi chúng nảy sinh.

Các staff+ engineer nên có khá nhiều quyền tự chủ và tự định hướng, nhưng hãy chắc chắn rằng tổ chức của bạn cũng đồng tình: nếu manager của bạn kỳ vọng được phê duyệt việc bạn dành thời gian vào đâu, thì việc bạn không "báo cáo qua" (check in) có thể gây ra xung đột. Nếu bạn đã quen với việc xin phép hoặc được giao việc từ trên xuống, mà bạn chuyển sang một công ty kiểu bottom-up, bạn sẽ bị xem là kém chủ động và sẽ gặp khó khăn trong việc hoàn thành bất cứ điều gì.

Nếu bạn biết tổ chức của mình thường vận hành ra sao, bạn cũng sẽ biết liệu nên mang ý tưởng của mình đến với những người làm việc cùng cấp ở "tầng cơ sở" (grassroots) để giành lấy sự ủng hộ của họ trước, hay liệu nên bắt đầu bằng việc cố thuyết phục vị director ở khu vực của mình.

#### Thay đổi nhanh hay thay đổi thận trọng? (Fast change or deliberate change?)

Các công ty còn non trẻ có xu hướng đưa ra quyết định nhanh chóng và xoay trục (pivot) đột ngột để thử một cơ hội mới. Khi các công ty lớn hơn và già hơn, họ mất nhiều thời gian hơn để đổi hướng. Các tổ chức "nhanh" có thể cảm thấy ác cảm với ý tưởng nhận lấy một dự án dài hạn, chẳng hạn như một cuộc di trú (migration) kéo dài hai năm. Còn những tổ chức chậm chạp sẽ bỏ lỡ những cơ hội cải thiện dễ hái (low-hanging) ngay trước mắt.

Tùy thuộc vào việc bạn đang ở đâu, bạn sẽ cần định khung (frame) các sáng kiến của mình theo những cách khác nhau. Nếu bạn đang ở một nơi di chuyển nhanh như chớp, bạn sẽ muốn có một con đường tiệm tiến (incremental) thể hiện được giá trị ngay lập tức. Trong một môi trường thận trọng hơn, bạn sẽ cần chứng minh được rằng bạn đã suy nghĩ thấu đáo toàn bộ kế hoạch. Điều này cũng gắn bó chặt chẽ với văn hóa truyền miệng và ghi chép.

#### Đường vòng hay cửa chính? (Back channels or front doors?)

Người ở các nhóm khác nhau trò chuyện với nhau như thế nào? Có thể có những con đường chính thức để truyền thông tin và gửi yêu cầu, nhưng văn hóa giao tiếp xã hội của bạn cũng bổ sung thêm những kênh không chính thức. Nếu mọi người thân thiện với nhau giữa các đội, họ sẽ gửi một tin nhắn riêng (DM) khi có thắc mắc và chia sẻ ý tưởng bên tách cà phê.[^3]

Nếu một kỹ sư ở nhóm này có thể cứ thế đi tán gẫu với người tương ứng ở nhóm khác, thì việc đưa ra những quyết định liên quan đến cả hai đội sẽ dễ dàng hơn. Ở một số nơi, cách thực sự duy nhất để hoàn thành công việc là phải có một "mối quan hệ trong nội bộ" (an "in") thông qua một đường vòng (back channel) với ai đó trong đội kia. Nếu cách điển hình hơn là phải tạo một ticket rồi chờ đợi, hoặc gửi một ý tưởng hợp tác lên theo chuỗi quản lý (management chain) cho đến khi bạn và đội kia có chung một manager, thì mọi việc sẽ mất nhiều thời gian hơn — nhưng nó cũng sẽ dễ đoán hơn và công bằng hơn.

Hãy hiểu xem điều gì được xem là điển hình trong tổ chức của bạn. Nếu mọi người đều nghiêm khắc về việc chỉ dùng các kênh chính thức, thì việc hỏi han vượt cấp sẽ bị xem là bất lịch sự, và mọi người sẽ đánh giá thấp bạn vì cái tội nhảy hàng. Nếu các đường vòng mới là cách điển hình để hoàn thành công việc, thì bạn sẽ ngồi đợi một phản hồi suốt cả tháng trời trong khi lẽ ra bạn chỉ cần làm một cuộc trò chuyện với cái người vẫn đang trầm trồ trước mấy bức ảnh con mèo của bạn trên mailing list về thú cưng của công ty.

#### Đã phân bổ hay còn rảnh? (Allocated or available?)

Mọi người có bao nhiêu thời gian? Nếu các đội đang thiếu nhân sự và làm việc quá sức, bạn sẽ khó tìm được một chỗ đặt chân cho bất kỳ ý tưởng mới nào không nằm trong một product road map (lộ trình sản phẩm) sẵn có — phản ứng nhanh nhất và dễ nhất chỉ đơn giản là nói không mà chẳng buồn xem xét yêu cầu một cách thực sự. Bạn sẽ tạo ra tác động lớn nhất với bất kỳ sáng kiến nào có thể giải phóng thời gian mà không cần đầu tư lớn. Những thành công khả dĩ nhất của bạn sẽ đến khi bạn có thể làm việc một mình hoặc chỉ cần một chút trợ giúp, và không cần phải khiến một loạt những người bận rộn cam kết với bất cứ điều gì mới.

Những đội không bận rộn thoạt nhìn có vẻ dễ làm việc cùng hơn, nhưng họ lại có một vấn đề khác: các kỹ sư bị phân bổ thiếu việc (underallocated) hiếm khi giữ nguyên trạng thái đó lâu. Nếu có sẵn nhiều chu kỳ rảnh rỗi, nhiều khả năng là một cuộc "bùng nổ kỷ Cambri" (Cambrian explosion) gồm hằng hà sa số những sáng kiến cấp cơ sở mới mẻ cạnh tranh nhau đang nổi lên, mỗi sáng kiến có một số ít tín đồ. Bạn sẽ tạo ra tác động lớn hơn nếu bạn chọn lấy một dự án còn phôi thai, giúp nó về đích, và thuyết phục những người khác cùng tập hợp ủng hộ nó.

> _**Giải thích:** "Cambrian explosion" (cuộc bùng nổ kỷ Cambri) là sự kiện cách đây khoảng 540 triệu năm khi vô số loài sinh vật mới đột ngột xuất hiện trong thời gian ngắn về mặt địa chất. Tác giả mượn hình ảnh này để ví von tình trạng hàng loạt dự án mới mọc lên cùng lúc khi kỹ sư có quá nhiều thời gian rảnh — phong phú nhưng manh mún, mỗi cái chỉ vài người theo._

#### Lỏng hay đã kết tinh? (Liquid or crystallized?)

Quyền lực, địa vị và danh tiếng đến từ đâu? Bạn giành được lòng tin bằng cách nào? Một số tổ chức, đặc biệt là trong giới học thuật và ở các công ty lớn, lâu đời, có một hệ thống thứ bậc rõ ràng: vẫn nhóm người đó, vẫn cấu hình đó, cùng nhau leo lên các nấc thang và có một cấu trúc khá cố định để giao tiếp, ra quyết định, và phân bổ những "dự án ngon". Mỗi người giống như một nút (node) trong một mạng tinh thể: chừng nào những người xung quanh bạn còn đi lên, thì bạn cũng sẽ đi lên theo. Những người kỳ cựu trong những nhóm như thế này thường nói rằng họ chưa bao giờ phải đi tìm kiếm sự thăng tiến (promotion): họ cứ ở yên chỗ của mình, nhận một dự án, nhận được sự ủng hộ từ nhóm, và được thăng chức khi đến lượt mình.

Kiểu thứ bậc này là thứ đáng ghê tởm đối với các công ty trẻ, nhỏ, năng nổ, vốn tự nhận mình là một dạng chế độ trọng dụng nhân tài (meritocracy). Hãy thực tế về điều đó: thành công vẫn phụ thuộc vào việc có được tiếp cận với các cơ hội và sự bảo trợ (sponsorship), nên nó chịu ảnh hưởng cực lớn từ thiên kiến rập khuôn (stereotype bias), sự thiên vị trong nhóm (in-group favoritism), và các thiên kiến nhận thức khác. (Xem thêm tại trang web *Is Tech a Meritocracy?*) Các công ty "lỏng" (liquid) trao cho bạn nhiều không gian hơn để thay đổi vị trí của mình trong cấu trúc, nhưng có lẽ bạn sẽ phải bươn chải đôi chút để được thăng tiến. Bạn có thể di chuyển từ nhóm này sang nhóm khác để tìm những công việc có tác động cao, nhờ đó tiến lên theo nhịp độ của riêng mình. Nếu bạn cứ ngồi đợi ai đó giao cho mình một dự án, thì bạn sẽ phải đợi rất lâu đấy.

Trong những đội có mạng tinh thể rắn chắc, điều tối quan trọng là bạn phải hiểu vị trí của mình trong hệ thống thứ bậc và biết khi nào sẽ đến lượt bạn có một dự án đưa bạn lên cấp tiếp theo. Nếu bạn đề nghị nhận lấy một thứ đã được "đánh dấu" làm dự án thăng tiến (promotion project) cho người khác, bạn sẽ làm người ta phật ý — một người bạn từng thử làm điều này kể rằng sếp của cô ấy nhìn cô ấy "như thể tôi vừa đề nghị ăn cắp bộ đồ bạc trong nhà vậy."

Hãy thử dùng biểu đồ thanh trượt (slider diagram) ở Hình 2-8 để suy nghĩ xem bảy thuộc tính này ảnh hưởng thế nào đến cách tổ chức của bạn vận hành. Nếu bạn đang cố tạo ra một sự thay đổi văn hóa, thì thường là có thể làm được — bằng nỗ lực bền bỉ — để nhích các thanh trượt theo hướng này hay hướng kia theo thời gian. Ít nhất hãy biết chúng đang ở đâu, và bạn sẽ tránh được một số cạm bẫy của việc làm việc ngược lại với văn hóa đang chiếm ưu thế.

_(Hình 2-8: Hầu hết các công ty sẽ nằm đâu đó ở khoảng giữa trên mỗi thuộc tính trong số này.)_

### Quyền Lực, Quy Tắc, Hay Sứ Mệnh? (Power, rules, or mission?)

Đây là một lăng kính khác để nhìn nhận văn hóa của bạn: các nhà lãnh đạo của bạn cho rằng điều gì là quan trọng? Trong bài báo năm 2005 của mình, "A Typology of Organisational Cultures" (Một hệ thống phân loại các nền văn hóa tổ chức), nhà xã hội học Ron Westrum đã viết:

> Thông qua những hành động mang tính biểu tượng của mình, cũng như qua các phần thưởng và hình phạt, các nhà lãnh đạo truyền đạt điều mà họ cảm thấy là quan trọng. Những ưu tiên này sau đó trở thành mối bận tâm của lực lượng lao động trong tổ chức, bởi vì phần thưởng, hình phạt, và nguồn lực đều đi theo các ưu tiên của nhà lãnh đạo. Những ai đi theo các ưu tiên đó sẽ được tưởng thưởng, còn những ai không làm vậy sẽ bị gạt sang một bên. Hầu hết các thành viên lâu năm của tổ chức đều theo bản năng biết cách đọc các dấu hiệu của thời cuộc, còn những người không biết thì chẳng mấy chốc sẽ phải nhận những bài học đắt giá.

Westrum đã phân loại các tổ chức và mức độ ảnh hưởng của chúng đối với các luồng thông tin bằng cách sử dụng ba phạm trù (xem Bảng 2-1):

[^3]: Các kênh Slack theo sở thích chung, các câu lạc bộ giao lưu, và các nhóm nguồn lực nhân viên (employee resource groups, viết tắt ERG) có thể là những cách tuyệt vời để làm quen với mọi người và tạo dựng các mối liên kết xuyên suốt tổ chức. Xin gửi lời chào đến những người bạn của tôi trên kênh #crosswords ở chỗ làm, những người ngày nào cũng chia sẻ thành tích giải ô chữ New York Times Crossword của mình, và đến các thành viên tham gia kênh #women-in-engineering, những người ăn mừng thành công của mọi thành viên.



**Pathological (Bệnh lý)**
Một nền văn hóa ít hợp tác, nơi quyền lực và địa vị là mục tiêu, còn con người thì giữ rịt thông tin cho riêng mình; theo lời Westrum, đó là "sự bận tâm về quyền lực, nhu cầu và vinh quang cá nhân".

**Bureaucratic (Quan liêu)**
Một nền văn hóa thiên về luật lệ, nơi thông tin di chuyển qua các kênh tiêu chuẩn và thay đổi là điều khó khăn; sự bận tâm ở đây, Westrum viết, là về "luật lệ, vị trí, và phần lãnh địa của từng phòng ban".

**Generative (Sinh sản/Kiến tạo)**
Một nền văn hóa hướng theo sứ mệnh (mission), tin cậy cao và hợp tác cao, nơi thông tin lưu thông tự do; Westrum gọi đây là "sự tập trung vào chính bản thân sứ mệnh".

_(Bảng 2-1. Mô hình phân loại kiểu hình tổ chức của Westrum: Cách các tổ chức xử lý thông tin (Ron Westrum, "A typology of organisational cultures") BMJ Quality & Safety 13, số 2 (2004), doi: 10.1136/qshc.2003.009522.)_

| Pathological (Bệnh lý) | Bureaucratic (Quan liêu) | Generative (Kiến tạo) |
| --- | --- | --- |
| Hướng theo quyền lực | Hướng theo luật lệ | Hướng theo hiệu suất |
| Hợp tác thấp | Hợp tác vừa phải | Hợp tác cao |
| Người đưa tin bị bắn bỏ | Người đưa tin bị phớt lờ | Người đưa tin được đào tạo |
| Trách nhiệm bị né tránh | Trách nhiệm hẹp | Rủi ro được san sẻ |
| Việc bắc cầu (bridging) bị cản trở | Việc bắc cầu được dung thứ | Việc bắc cầu được khuyến khích |
| Thất bại → tìm vật tế thần (scapegoating) | Thất bại → xử theo lẽ công bằng | Thất bại → điều tra tìm hiểu |
| Cái mới bị bóp chết | Cái mới → rắc rối | Cái mới được triển khai |

> _**Giải thích:** "Người đưa tin bị bắn bỏ" (messengers shot) là một thành ngữ tiếng Anh — "don't shot the messenger" — chỉ thói trừng phạt người báo tin xấu thay vì xử lý vấn đề. Trong văn hóa bệnh lý, ai báo cáo sự cố sẽ bị quy tội; trong văn hóa kiến tạo, người báo tin xấu được trân trọng vì giúp tổ chức biết sớm vấn đề. "Bridging" (bắc cầu) là việc một người chủ động kết nối, gắn kết giữa các nhóm/bộ phận khác nhau để mọi việc trôi chảy._

Nhóm DevOps Research and Assessment (DORA) (nay thuộc Google Cloud) đã chứng minh rằng những nền văn hóa tin cậy cao, đề cao luồng chảy thông tin, có hiệu suất giao hàng phần mềm (software delivery performance) tốt hơn. Chẳng có gì lạ khi ngày càng nhiều công ty phần mềm hướng tới việc xây dựng một văn hóa kiến tạo (generative culture). Điều đó nghĩa là khuyến khích các đội liên chức năng (cross-functional team) cùng hợp tác, học hỏi từ các bản postmortem (mổ xẻ sự cố) không quy tội (blameless postmortem), khuyến khích thử nghiệm, dám chấp nhận những rủi ro đã được tính toán, và phá bỏ các silo (ốc đảo biệt lập). Nếu tổ chức của bạn vận hành theo kiểu này, bạn sẽ thấy việc chia sẻ thông tin và tạo ra tiến triển dễ dàng hơn nhiều.

Nếu bạn biết nơi làm việc của mình xoay quanh quyền lực, luật lệ, hay sứ mệnh, bạn sẽ thấy dễ hoàn thành mọi việc hơn. Cảm nhận được mức độ mà mọi người sẵn sàng chia sẻ thông tin, hợp tác, bỏ thời gian ra giúp đỡ, và hậu thuẫn cho các ý tưởng mới sẽ giúp bạn an toàn hơn và bớt bực bội hơn khi băng qua địa hình. Nếu biết mình đang ở trong một bộ máy quan liêu (bureaucracy), bạn sẽ thành công hơn nếu lên kế hoạch trước, ở trong khuôn khổ luật lệ, và tôn trọng chuỗi mệnh lệnh (chain of command). Nếu bạn ở trong một tổ chức bệnh lý (pathological), bạn sẽ chấp nhận ít rủi ro hơn — và biết cách phòng thân khi buộc phải làm. Đẩy một chiếc xe đẩy qua mặt đường lát đá cuội thì khó hơn đẩy qua nền lát phẳng mịn. Nếu biết trước con đường sẽ gập ghềnh, bạn sẽ tính dư thời gian, và sẽ ít có khả năng nổi cáu với những khía cạnh của tình huống nằm ngoài tầm kiểm soát của mình.

## Để Ý Tới Những Điểm Đáng Lưu Tâm (Noticing the points of interest)

Điều này đưa chúng ta trở lại với tấm bản đồ địa hình (topographical map). Hiểu được văn hóa tổ chức của mình giúp bạn hình dung sơ bộ một hành trình trung bình sẽ dễ hay khó tới mức nào. Nhưng để định hướng, bạn cũng sẽ muốn hiểu rõ những rào cản, những đoạn gian nan của hành trình, và những lối tắt. Dưới đây là vài điểm đáng lưu tâm trong địa hình của các tổ chức mà tôi từng biết.

#### Vực thẳm (Chasms)

Kiến tạo địa tầng (plate tectonics) của một công ty có thể tạo ra những vực thẳm giữa các đội và các tổ chức. Chẳng hạn, Hình 2-9 mô tả hẻm núi có thể hình thành giữa các đội kỹ sư phần mềm tập trung vào sản phẩm (product-focused software engineering team) với các đội hạ tầng (infrastructure), nền tảng (platform), hay bảo mật (security) đang cung cấp dịch vụ cho họ. Văn hóa nhóm, các chuẩn mực (norm), mục tiêu và kỳ vọng tiến hóa theo những hướng khác nhau, tạo ra những khoảng cách khiến việc giao tiếp, ra quyết định và giải quyết tranh chấp trở nên khó khăn.

> _**Giải thích:** "Plate tectonics" (kiến tạo địa tầng) là hiện tượng các mảng vỏ Trái Đất dịch chuyển, va chạm và tách giãn, tạo ra núi và vực. Tác giả mượn hình ảnh này để ví: khi các đội nhóm trong công ty dần "trôi dạt" theo những hướng riêng, giữa họ tự nhiên hình thành những "vực ngăn cách" về cách làm việc và giao tiếp._

_(Hình 2-9: Vực thẳm giữa một tổ chức kỹ sư hạ tầng (infrastructure) và một tổ chức kỹ sư sản phẩm (product engineering).)_

Những vực thẳm nhỏ hơn có thể hình thành ngay cả bên trong cùng một tổ chức. Ranh giới trách nhiệm đã được định nghĩa của từng đội hiếm khi khớp với nhau hoàn hảo, và công việc dự án lẫn thông tin có thể bị thất lạc trong những khoảng trống giữa các đội.

#### Pháo đài (Fortresses)

Pháo đài là những đội hoặc cá nhân dường như quyết tâm chặn đứng bất kỳ ai đang muốn hoàn thành dự án. Có thể bạn cần họ phê duyệt nhưng chẳng xếp được lịch gặp họ. Hoặc có thể họ là những người gác cổng (gatekeeper) và dường như đã quyết định ý tưởng của bạn là dở trước cả khi họ kịp hiểu bạn đang đề nghị điều gì. Tuy một số pháo đài là những kẻ bạo chúa vặt vãnh, phần lớn lại có ý tốt. Họ gác cổng vì họ quan tâm. Họ đang cố giữ cho chất lượng code hoặc kiến trúc luôn ở mức cao và giữ cho mọi người được an toàn.

Để vượt qua cổng pháo đài, có thể bạn cần mang theo một tín vật bảo trợ (token of sponsorship) từ một người mà người gác cổng nể trọng, hoặc biết mật khẩu để hạ cây cầu rút xuống. (Những "mật khẩu" thường gặp gồm: chứng minh được rằng bạn đã giảm thiểu hết mọi rủi ro của thay đổi mình đề xuất, hoàn thành những checklist hay bản ước lượng năng lực (capacity estimate) dài dằng dặc, hoặc trả lời cả núi comment trong tài liệu bằng những câu trả lời chấp nhận được.) Một lựa chọn khác là một trận chiến đẫm máu kéo dài, nơi bạn tranh cãi từng điểm một và lôi kéo thêm người khác vào cuộc — và thắng được một trận như thế có thể là một chiến thắng kiểu Pyrros tới mức bạn gần như hối hận vì đã thử. Hoặc bạn có thể bỏ cuộc và đi vòng đường xa né cái pháo đài đó, làm hành trình của mình thêm phức tạp và đánh mất quyền tiếp cận bất kỳ sự khôn ngoan nào mà người gác cổng lẽ ra đã chia sẻ.

> _**Giải thích:** "Pyrrhic victory" (chiến thắng kiểu Pyrros) là một chiến thắng phải trả cái giá quá đắt đến mức coi như thua. Cụm này bắt nguồn từ vua Pyrros xứ Epirus, người thắng quân La Mã nhưng tổn thất nặng đến nỗi ông than: "Thêm một chiến thắng như vậy nữa thì ta tiêu đời." Ở đây ý nói: bạn có thể "thắng" cuộc tranh luận với người gác cổng, nhưng tiêu tốn nhiều thiện chí và quan hệ tới mức không đáng._

#### Vùng đất tranh chấp (Disputed territory)

Vẽ ranh giới giữa các đội theo cách cho phép mỗi đội làm việc tự chủ (autonomous) là điều cực kỳ khó. Bất kể API, hợp đồng (contract), hay điều lệ đội (team charter) của bạn rạch ròi đến đâu, chắc chắn vẫn sẽ có vài mảng công việc mà nhiều đội cùng cho rằng mình sở hữu, và việc xoay xở giữa những tranh chấp đó có thể khiến bạn thấy đầy rủi ro.

Có lần tôi làm một dự án cần migrate (di trú/chuyển đổi) một hệ thống trọng yếu từ nền tảng này sang nền tảng khác. Việc migrate riêng hệ thống đó chỉ chiếm chưa tới 5% dự án của tôi, nên tôi không muốn tốn quá nhiều thời gian vào nó — nhưng khi tôi đi tìm một người chịu trách nhiệm cho nó, tôi đụng phải bức tường. Quyền sở hữu (ownership) hệ thống này bị trải nhòe ra ba đội, mỗi đội chịu trách nhiệm một khía cạnh khác nhau trong hành vi của nó. Chẳng ai nói cho tôi biết được liệu migrate nó sang nền tảng mới có an toàn không. Mỗi nhóm đều bảo: "Có, theo những gì tôi biết, nhưng anh cũng nên hỏi thêm…" rồi chỉ tay sang đội kế tiếp. Không có một owner nào có thể đại diện phát biểu cho toàn bộ hệ thống, tôi cứ loay hoay đi vòng vòng, cố gom đủ ngữ cảnh để tự thuyết phục mình rằng cuộc migrate sẽ chạy được. (Nó không chạy được. Việc gióng hàng (aligning) ba đội xoay quanh kế hoạch rollback (quay lui) cũng chẳng dễ coi chút nào.)

Khi hai đội trở lên cần phối hợp chặt chẽ với nhau, các dự án của họ có thể rơi vào hỗn loạn nếu họ không cùng có một cái nhìn rõ ràng về đích đến của mình. Sự thiếu gióng hàng (lack of alignment) có thể dẫn tới những cuộc tranh giành quyền lực và công sức bị phí phạm, khi cả hai phía đều cố "thắng" trong việc định đoạt hướng đi kỹ thuật. Những vùng chồng lấn về trách nhiệm giữa các đội càng làm điều này tệ hơn, làm phức tạp việc ra quyết định và làm lãng phí thời gian của tất cả mọi người.

#### Sa mạc không thể băng qua (Uncrossable deserts)

Khi cố gắng đạt được mục tiêu của mình, đôi khi bạn sẽ đụng phải một trận chiến mà người khác cho là không thể thắng. Đó có thể là một dự án quá đồ sộ, hoặc một tình huống rối ren về chính trị nội bộ mà bao giờ cũng kết thúc bằng cái phủ quyết (veto) từ một vị nào đó cấp cao. Dù nó là gì đi nữa, đã có người thử nó trước đây rồi, và bất kỳ đề xuất nào về việc thử lại cũng sẽ chỉ nhận lại sự nản lòng và chán chường.

Nói vậy không có nghĩa là bạn không nên thử! Nhưng bạn nên có đủ bằng chứng để thuyết phục bản thân và những người khác rằng lần này sẽ khác. Tốt nhất là bạn biết rõ ngay từ đầu, liệu mình có đang dấn vào một cuộc chiến rất có thể không thể thắng hay không.

#### Đường lát đá, lối tắt, và đường vòng xa (Paved roads, shortcuts, and long ways around)

Những công ty đã bỏ công làm cho kỹ sư của mình hiệu quả thường thiết lập các quy trình để bảo đảm rằng những cách làm chính thức để thực hiện một việc cũng đồng thời là những cách dễ nhất. Một ví dụ có thể là làm theo một checklist tự phục vụ (self-service checklist) để bảo đảm một thành phần mới đủ an toàn để đưa vào production. Nếu bạn đủ may mắn để có sẵn một vài con đường dễ đi, được định nghĩa rõ ràng như vậy, hãy biết chúng nằm ở đâu và hãy dùng chúng.

Đáng tiếc là không phải con đường nào cũng được lát đẹp. Tất cả chúng ta đều từng cố giải quyết một vấn đề theo cách chính thức trong một thời gian dài, trước khi có ai đó mách cho ta con đường bí mật dẫn tới thành công: cái tính năng tìm kiếm không có trong tài liệu, vị admin có thể tạo tài khoản giúp bạn, hay cái anh duy nhất bên IT chịu trả lời tin nhắn riêng (DM). Đôi khi cách làm chính thức lại chính là cách mà ai nấy đều học được rằng đừng nên dùng. Hình 2-10 cho thấy một con đường lát đá nhưng lại chẳng dẫn tới hầu hết những nơi mà người ta thực sự muốn đến; thay vào đó họ đi theo các lối mòn cũ (legacy path). Nếu bạn không biết những "đường mòn dê đi" (goat track) len lỏi qua tổ chức của mình, mọi việc sẽ tốn thời gian hơn. Nhưng khi bạn học được chúng rồi, các đội có thể lại đề nghị bạn đừng ghi chúng vào tài liệu: họ nằng nặc rằng mọi người nên dùng con đường mới, và rằng nó sẽ sớm tốt lên thôi.

> _**Giải thích:** "Goat track" (đường mòn dê đi) là lối mòn nhỏ hẹp, ngoằn ngoèo do dê hoặc người đi nhiều mà thành, không nằm trong bản đồ chính thức. Ở đây nó ám chỉ những "mẹo nội bộ" không được ghi trong tài liệu: ai cần việc gì thì hỏi đúng người, đúng kênh quen thuộc thì xong, còn đi theo quy trình chính thức thì tắc._

_(Hình 2-10: Con đường lát đá mới thì đẹp đẽ, nhưng hầu hết những nơi người ta thực sự muốn đến lại nằm sâu trong đầm lầy.)_


## Những Điểm Đáng Chú Ý Nào Có Trên Bản Đồ Của Bạn? (WHAT POINTS OF INTEREST ARE ON YOUR MAP?)

Còn những gì khác nên có trên bản đồ địa hình của bạn? Có những vách đá bất ngờ nào mà bạn có thể bước hụt xuống không? Có những hành vi hay phong cách giao tiếp nào hoàn toàn bình thường ở một công ty hay team khác, nhưng lại bị coi là bất lịch sự ở chỗ bạn không? Có những lan can bảo vệ (guardrail) nào mà bạn cho rằng đáng lẽ phải có nhưng thực ra lại không tồn tại không? Có những khu vực nào dễ "phun trào", hoặc những leader nào gây ra "động đất" (hay những đợt reorg — tái cơ cấu tổ chức — bất ngờ) cho những người vốn tưởng mình đang đứng trên nền đất vững chắc không? Còn chuyện chính trị nội bộ (local politics) thì sao — team nào được lãnh đạo bởi các "ông vua", team nào bởi "hội đồng"? Team nào là vô chính phủ (anarchy)? Ai đang gây chiến với ai?

Hãy thử phác họa bản đồ của riêng bạn. Hãy nhớ rằng việc vẽ bản đồ (cartography) tự bản chất đã mang tính chính trị: những gì bạn chọn để đưa vào cũng nói lên điều gì đó về chính bạn. Hãy để ý xem bạn đặt gì ở trung tâm bản đồ và ở đâu bạn có xu hướng đứng về một phe. Các tổ chức rốt cuộc thường có những hình thù kỳ lạ do các đợt reorg, các thương vụ mua lại (acquisition), do tính cách cá nhân của từng người, và trong một số trường hợp, đơn giản chỉ vì có những người không ưa nhau. Nếu bạn nghĩ ra được những rào cản, những kênh dẫn thông tin, hay những dạng địa hình khác mà tôi chưa nghĩ tới, tôi rất muốn nghe về chúng.[^4]

### Các Quyết Định Được Đưa Ra Như Thế Nào? (How are decisions made?)

Thật thú vị khi quan sát cách thông tin và quan điểm lưu chuyển qua một công ty, và thấy chúng có thể trở thành một kế hoạch chính thức (plan of record) một cách bất ngờ đến mức nào. Bỗng nhiên ai cũng dùng một thuật ngữ viết tắt mới hoặc giữ một quan điểm nào đó, và thật khó để thấy điều đó bắt nguồn từ đâu. Một dự án từng tràn đầy hy vọng và hứa hẹn giờ lại bị gạt đi vì bị cho là dễ thất bại. Mọi người đang hào hứng với microservices, hoặc họ đã rời bỏ microservices và đang tò mò về serverless, hoặc họ cho rằng một modular monolith (khối nguyên khối có cấu trúc mô-đun) mới chính là sự thực dụng đầy lý lẽ. Một team được phê duyệt tuyển thêm người trong năm nay còn team khác thì không. Tất cả những quyết định này đã diễn ra như thế nào? Có một bản memo (thông báo nội bộ) nào không?

Một số quyết định dường như nảy sinh từ những cuộc trò chuyện mà chẳng có ai thực sự tuyên bố rằng họ đã quyết định. Những quyết định khác diễn ra một cách chính thức hơn, nhưng lại ở những căn phòng mà bạn không có mặt. Nếu bạn có nhiều ý tưởng, sẽ thật bực bội khi thấy những sáng kiến khác bén rễ còn ý tưởng của bạn thì không. Tại sao họ không lắng nghe các đề xuất của bạn?[^5] Sự thật là điều mà nhiều người trong chúng ta phải vật lộn để chấp nhận: đúng đắn về mặt kỹ thuật đối với một hướng đi nào đó chỉ là khởi đầu mà thôi. Bạn còn cần phải thuyết phục những người khác nữa — và bạn cần thuyết phục đúng người.

Nếu bạn không hiểu cách các quyết định được đưa ra trong tổ chức hay công ty của mình, bạn sẽ thấy mình không thể dự đoán hay tác động đến chúng. Bạn cũng có thể thấy rằng mình tưởng mình có cùng quan điểm với mọi người về việc nên làm gì tiếp theo, để rồi phát hiện ra rằng bỗng nhiên ai cũng đang ủng hộ một con đường khác. Nếu bạn liên tục cảm thấy mình bị "ra rìa" (out of the loop), đó là dấu hiệu cho thấy bạn không hiểu cách các quyết định được đưa ra và ai là người tác động đến chúng.

### "Căn Phòng" Nằm Ở Đâu? (Where is "the room"?)

Những quyết định ảnh hưởng đến bạn và scope (phạm vi công việc/trách nhiệm) của bạn đang diễn ra mỗi ngày, và sẽ thật khó chịu nếu bạn cứ liên tục bị chúng làm cho bất ngờ. Ít nhất bạn nên có một cảm nhận về việc chúng đến từ đâu, và nhiều khả năng bạn cũng sẽ muốn có chút ảnh hưởng đến chúng. Hãy bắt đầu với các kênh chính thức và những cuộc họp chính thức nơi các quyết định lớn được đưa ra.

Khả năng tiếp cận các quyết định của bạn sẽ khác nhau tùy thuộc vào vị trí của bạn trong hệ thống cấp bậc của tổ chức (organizational hierarchy). Một số quyết định trong đó chắc chắn sẽ diễn ra ở tầng cao hơn vị trí của bạn trong công ty. Bạn có thể tác động đến chúng bằng cách bảo đảm thông tin liên quan đến được những căn phòng đó thông qua chuỗi báo cáo (reporting chain) của bạn hoặc các kênh khác. Nhưng các quyết định cũng đang được đưa ra ngay tại scope của bạn, và trong khả năng có thể, bạn sẽ muốn được tham gia. Nếu bạn đã xem vở nhạc kịch Hamilton, hẳn bạn còn nhớ khát khao của Aaron Burr được "có mặt trong căn phòng nơi điều đó diễn ra" ("in the room where it happens"). Như Burr nói với chúng ta, những người không có mặt trong phòng "chẳng có tiếng nói gì về những thứ họ bị đem ra đánh đổi". Dù có những lúc góc nhìn của người ngoài cuộc (outsider) có thể giúp ích, đây không phải một trong những lúc đó. Nếu bạn muốn định ra hướng đi kỹ thuật hay thay đổi văn hóa nội bộ, bạn cần phải là người trong cuộc (insider) ở nhóm đang ra quyết định.

> _**Giải thích:** Hamilton là một vở nhạc kịch Broadway nổi tiếng của Mỹ về cuộc đời chính trị gia Alexander Hamilton. Bài hát "The Room Where It Happens" kể về việc nhân vật Aaron Burr cay đắng vì bị gạt ra ngoài những cuộc thương lượng chính trị quan trọng — những quyết định lớn được chốt sau cánh cửa đóng kín mà ông không được dự. Ý ở đây: muốn ảnh hưởng đến quyết định, bạn phải có mặt ở nơi nó thực sự được đưa ra, chứ không phải đứng bên ngoài góp ý._

Hãy tìm ra nơi các quyết định đang diễn ra. Có thể có một cuộc họp manager hằng tuần vốn nhằm mục đích đưa ra các quyết định về tổ chức nhưng lại thường can dự vào quy trình hay hướng đi kỹ thuật. Một director có thể có thói quen lên kế hoạch trong cuộc họp staff meeting của mình với những người báo cáo cho họ. Một nhóm kiến trúc trung tâm (central architecture group) có thể có một kênh Slack nơi họ đạt được sự đồng thuận về con đường phía trước. Nếu bạn không nhìn ra cách tổ chức của mình vận hành, hãy nhờ một người bạn tin tưởng dẫn bạn đi qua nguồn gốc của một quyết định cụ thể nào đó. (Hãy nói rõ rằng bạn không chống lại quyết định đó, mà chỉ đang cố hiểu cơ chế vận hành bên trong của tổ chức.)

Hãy cẩn thận: có thể chẳng có "căn phòng" nào cả. Ở những thái cực nhất, các tuyên bố lớn về kỹ thuật có thể được đưa ra trong các cuộc one-on-one (1:1, gặp riêng từng người) với vị leader cấp cao nhất, hoặc chúng có thể được dự kiến hoàn toàn theo hướng từ dưới lên (bottom-up) — và do đó thường rốt cuộc chẳng được đưa ra gì cả.[^6] Nhưng nếu quả thực có một "căn phòng nơi điều đó diễn ra" đối với loại quyết định mà bạn quan tâm, hãy tìm hiểu đó là phòng nào và ai có mặt trong đó.

### Xin Được Tham Gia (Asking to join in)

Một khi bạn phát hiện ra một cuộc họp nơi các quyết định quan trọng được đưa ra, việc muốn trở thành một phần của nó là điều tự nhiên. Nhưng bạn sẽ cần một câu chuyện thuyết phục cho lý do tại sao điều đó nên xảy ra. Nghe có vẻ hiển nhiên, nhưng lý do của bạn nên nói về tác động đối với tổ chức của bạn, chứ không phải đối với cá nhân bạn. Cho dù các manager đồng cấp có quý mến bạn đến đâu, việc khắc họa chuyện bạn bị gạt ra là điều bất lợi cho con đường thăng tiến sự nghiệp của mình thì khó lòng thay đổi được lòng người. Hãy cho thấy việc đưa bạn vào sẽ giúp tổ chức của bạn đạt được mục tiêu tốt hơn như thế nào. Hãy cho thấy bạn có thể mang lại điều gì mà ở đó còn chưa có. Hãy có một câu chuyện rõ ràng về lý do tại sao bạn cần được tiếp cận, luyện tập trước các luận điểm của mình, rồi đi và xin tham gia.

Bạn có lẽ sẽ gặp một chút phản kháng. Việc thêm một người vào một nhóm hiếm khi là chuyện không tốn kém gì đối với những người đã ở sẵn trong đó. Mỗi người thêm vào bất kỳ cuộc họp nào đều làm nó chậm lại, kéo dài các cuộc thảo luận, và giảm bớt sự sẵn lòng của những người tham dự trong việc bộc lộ điểm yếu hay nói thẳng nói thật một cách trần trụi. Nếu nhóm đã quen làm việc với nhau, thì mỗi người mới lại thiết lập lại sự gắn kết động (dynamic) đó; ở một mức độ nào đó, những người tham dự phải học lại cách làm việc cùng nhau.

Nếu bạn nhận được một lời mời, đừng để ai phải hối hận vì đã mời bạn. Bài viết "Getting in the Room" của Will Larson nhấn mạnh rằng bên cạnh việc mang lại giá trị cho căn phòng, bạn còn cần làm giảm cái giá phải trả khi đưa bạn vào: hãy đến với sự chuẩn bị kỹ, nói súc tích, và là một người đóng góp mang tinh thần hợp tác, ít gây ma sát. Nếu bạn làm cho căn phòng đó kém hiệu quả hơn trong việc ra quyết định hay chia sẻ thông tin một cách nhanh chóng, bạn sẽ không được mời lại.

Nếu bạn không lọt được vào căn phòng đó, đừng coi đó là chuyện cá nhân, nhất là ở những tổ chức nơi người ta vẫn còn đang loay hoay tìm hiểu xem các kỹ sư staff+ của họ rốt cuộc để làm gì và chưa thực sự chấp nhận rằng đó là một vai trò lãnh đạo. Trong lúc họ còn đang nghĩ ra điều đó, bạn sẽ có nhiều ảnh hưởng hơn (và sẽ trông giống một leader hơn) nếu bạn thân thiện và làm việc tốt, so với khi bạn càu nhàu về việc không được mời tham gia các thứ. Hãy hiểu tình huống, hãy tử tế, và như tôi đã nói ở Chương 1, đừng bao giờ là một kẻ khó ưa (jerk).

Cũng có một số căn phòng mà bạn đơn giản là không nên có mặt. Nếu bạn đã xác định rõ là đi theo nhánh individual contributor (IC — người đóng góp cá nhân, không quản lý người), thông thường bạn không nên tham gia vào các cuộc thảo luận về lương thưởng (compensation), quản lý hiệu suất (performance management), và những việc khác thuộc nhánh manager. Bạn có thể mang thông tin có ảnh hưởng đến những quyết định đó tới cho manager hoặc director của mình, nhưng việc hành động là tùy thuộc ở họ. Nếu những quyết định kỹ thuật lớn lại đang diễn ra trong cùng một căn phòng với những cuộc trò chuyện kiểu manager đó, bạn có thể đề xuất tách các chủ đề ra thành những cuộc họp riêng biệt.

Cuối cùng, hãy nhớ rằng căn phòng mà bạn đang cố lọt vào có thể nắm ít quyền lực hơn bạn tưởng. Nhiều năm trước, tôi đã sửng sốt khi phát hiện ra rằng một nhóm các director không nghĩ rằng ý kiến của họ có nhiều sức nặng; họ bực bội vì không thể tác động đến các quyết định của những "tay chơi lớn" thực sự (real movers and shakers) ở cao hơn họ hai cấp. Hóa ra có một "căn phòng" khác mà tôi chưa từng nghĩ tới. Và có lẽ còn có những căn phòng khác cao hơn cả căn phòng đó nữa! Hãy thực tế về thứ mà bạn đang xin được tiếp cận.

### Sơ Đồ Tổ Chức Trong Bóng Tối (The shadow org chart)

Vậy đó là phần ra quyết định chính thức. Nếu bạn hiểu được điều đó, bạn sẽ hiểu được rất nhiều về cách tổ chức của mình hình thành quan điểm và quyết định phải làm gì. Nhưng chắc chắn còn có vô số ảnh hưởng khác đang diễn ra, và một phần trong số đó, nhìn bề ngoài, sẽ chẳng có nghĩa lý gì cả. Việc ra quyết định một cách không chính thức không tuân theo những luật lệ dựa trên cấp bậc hay chức danh. Những thứ đó chắc chắn có sức nặng, nhưng còn nhiều điều khác đang diễn ra nữa.

Dù việc hiểu ai là những leader kỹ thuật chính thức là điều quan trọng, thì việc hiểu họ lắng nghe ai và họ ra quyết định như thế nào cũng quan trọng không kém. Điều gì sẽ xảy ra nếu Jan, director của tổ chức hạ tầng (infrastructure) của bạn, có vẻ hoàn toàn ủng hộ ý tưởng của bạn, rồi bỗng nhiên trở nên lạnh nhạt? Nếu để ý, bạn sẽ học được rằng nước đi đầu tiên của Jan trong bất kỳ quyết định nào là hỏi ý kiến Sam, người đã gia nhập team cách đây 10 năm. Sam không phải là người đặc biệt cao cấp (senior), nhưng nếu Sam cho rằng một điều gì đó là ý tồi, thì bạn sẽ chẳng bao giờ kéo được Jan về phía mình. Những đường ảnh hưởng (influence line) này không hiện ra rõ ràng ngay khi bạn mới gia nhập một tổ chức, vì vậy một bước đi sớm tốt là kết thân với một vài người và hỏi xem tổ chức này vận hành ra sao.

Trong cuốn sách *Debugging Teams: Better Productivity Through Collaboration*, Brian W. Fitzpatrick và Ben Collins-Sussman mô tả "sơ đồ tổ chức trong bóng tối" (shadow org chart): những cấu trúc bất thành văn mà qua đó quyền lực và ảnh hưởng lưu chuyển. Sơ đồ tổ chức trong bóng tối giúp bạn hiểu được ai là những người gây ảnh hưởng (influencer) của nhóm, và nó có lẽ không giống với sơ đồ tổ chức (org chart) thực tế. Những influencer này chính là những người bạn cần thuyết phục trước khi một thay đổi có thể xảy ra.

Các tác giả nhận diện ra những "người kết nối" (connector) — những người quen biết rộng khắp tổ chức, và những "người kỳ cựu" (old-timer) — những người, bất kể cấp bậc hay chức danh, vẫn nắm trong tay ảnh hưởng chỉ nhờ việc đã ở đây từ rất lâu. Những người này nhiều khả năng nắm rõ "nhịp đập" của việc gì làm được và việc gì không, còn những người thực sự có cấp bậc và chức danh thì nhiều khả năng sẽ tin tưởng họ và dựa vào óc phán đoán tốt của họ khi ra quyết định. Nếu bạn có thể tranh thủ được sự ủng hộ (buy-in) của họ, thì bạn đang có những bước tiến tốt đẹp.

[^4]: Tôi có thể gợi ý bạn thử bàn về các dạng địa hình (landform) với một đứa trẻ học lớp năm, nếu trong đời bạn có một đứa như vậy. Chúng rất hợp với những câu hỏi kiểu như "Một vịnh hẹp (fjord) sẽ là gì nếu nó là một phép ẩn dụ cho việc con người cố gắng làm việc cùng nhau?" (Hai team hợp tác với nhau để làm một dự án lớn — một dòng sông băng (glacier) — nhưng rồi họ giận nhau, dự án tan chảy, và tất cả những gì còn lại chỉ là vũng nước ở dưới đáy. Giờ thì bạn đã biết rồi đó.)

[^5]: Cái từ "họ" (they) không xác định danh tính thường có tác dụng như một từ khóa cảnh báo bạn rằng bạn đang hành động mà chưa có đủ thông tin. Nếu bạn thấy mình đang có một suy nghĩ kiểu như thế này, hãy kiểm tra lại xem "họ" mà bạn nói tới là ai. Nếu đó là "cả tổ chức", thì đó chính là một phần trong vấn đề của bạn. Hãy hiểu chính xác bạn cần thuyết phục ai. Tôi sẽ nói thêm về những người ra quyết định chính thức và sơ đồ tổ chức "trong bóng tối" (shadow org chart) ở phần sau của chương này.

[^6]: "Coordination Headwind: How Organizations Are Like Slime Molds" là một bài thuyết trình tuyệt vời về các kiểu thất bại (failure mode) của việc phối hợp theo hướng từ dưới lên (bottom-up).


## Giữ Cho Tấm Bản Đồ Địa Hình Của Bạn Luôn Cập Nhật (KEEPING YOUR TOPOGRAPHIC MAP UP TO DATE)

Trước đó tôi đã nói về tầm quan trọng của việc giữ cho tấm locator map (bản đồ định vị) của bạn luôn cập nhật. Việc giữ cho tấm topographic map (bản đồ địa hình) của bạn luôn mới mẻ thậm chí còn quan trọng hơn. Thực tế trên thực địa sẽ thay đổi nhanh chóng, và những điều bạn tưởng mình đã nắm rõ sẽ không còn đúng nữa. Vào một ngày bình thường, bạn có thể cần biết rằng:

- Một team mà bạn phụ thuộc vào vừa có lead (người dẫn dắt) mới.
- Một dự án bạn đã chờ đợi rốt cuộc lại không được triển khai.
- Việc lập kế hoạch theo quý (quarterly planning) sắp bắt đầu.
- Một nền tảng (platform) mới hữu ích sắp được ra mắt.
- Product manager của bạn sắp nghỉ phép dài hạn.

Có rất nhiều thông tin cần theo kịp. Nhưng bạn cần phải biết tất cả, nên bạn cần biết phải tìm kiếm điều gì. Dưới đây là một số cách giúp bạn luôn cập nhật:

Các danh sách và kênh thông báo tự động (Automated announcement lists and channels)

Những kênh chuyên dụng để chia sẻ tài liệu thiết kế mới, thông báo sự cố ngừng hoạt động (outage), hay liên kết các ticket quản lý thay đổi (change-management ticket) sẽ cho mọi người một cái nhìn tổng quan dễ dàng về những gì đang diễn ra. Nếu những kênh kiểu này chưa tồn tại và bạn thấy chúng hữu ích, hãy cân nhắc tạo ra chúng.

Đi dạo quanh sàn làm việc (Walking the floor)

Những người làm về Lean manufacturing (sản xuất tinh gọn) hay nói về _gemba_, ý tưởng về việc đi dạo quanh sàn sản xuất và quan sát mọi thứ thực sự vận hành ra sao. Hãy tìm vài con đường để duy trì sự gắn kết với công việc mà các team xung quanh bạn đang làm. Điều này có thể ở dạng thỉnh thoảng pairing (làm việc cặp đôi) trên một vài thay đổi, quản lý các incident (sự cố), hoặc thực hiện một lượt deploy (triển khai) cho một hệ thống mà bạn muốn hiểu rõ hơn. Trôi dạt quá xa khỏi công nghệ không chỉ làm giảm context (ngữ cảnh, bối cảnh) của bạn; nó còn có thể làm giảm uy tín kỹ thuật (technical credibility) của bạn. (Sẽ nói thêm về điều này trong Chương 4.)

> _**Giải thích:** "Gemba" (現場) là một thuật ngữ tiếng Nhật trong sản xuất tinh gọn, nghĩa đen là "nơi sự việc thực sự xảy ra" — tức là xuống tận xưởng máy quan sát thay vì chỉ ngồi đọc báo cáo. Trong môi trường kỹ sư phần mềm, điều tương đương là thỉnh thoảng tự tay đụng vào code và hệ thống thật, thay vì chỉ ngồi họp và đọc tài liệu._

Lặng lẽ quan sát (Lurking)

Tôi đã hỏi trên Rands Leadership Slack về cách mọi người tiếp cận việc nắm bắt thông tin, và một điểm chung là chú ý đến những thông tin không hẳn là bí mật, nhưng cũng không nhất thiết là dành cho bạn. Điều này bao gồm việc đọc lịch (calendar) của những người cấp cao, lướt qua agenda (chương trình nghị sự) hoặc ghi chú của những cuộc họp mà bạn không tham dự, và — một điều tôi chưa từng nghĩ tới — xem toàn bộ danh sách các kênh Slack được sắp xếp theo thứ tự được tạo gần đây nhất để bạn có thể thấy những dự án mới nào đang diễn ra.

Dành thời gian để đọc (Making time for reading)

Ở những công ty có văn hóa tài liệu (documentation culture) trưởng thành, các kế hoạch và thay đổi thường sẽ đi kèm với RFC, tài liệu thiết kế (design document), bản tóm tắt sản phẩm (product brief), v.v. Hãy lướt qua để nắm vài thông tin nền cơ bản, hoặc lên lịch trên calendar của bạn để đọc kỹ.

Trao đổi định kỳ với cấp lãnh đạo của bạn (Checking in with your leadership)

Bạn cần có những đồng minh và sponsor (người bảo trợ) sẵn sàng cho bạn biết các thông tin. Hãy trao đổi đủ thường xuyên để nghe được những cập nhật hậu trường và để đảm bảo cách bạn đang suy nghĩ vẫn còn ăn khớp với cách các nhà lãnh đạo của bạn nghĩ.

Trò chuyện với mọi người (Talking with people)

Ra ngoài uống cà phê và tán gẫu không chỉ là việc xây dựng quan hệ một cách dễ chịu — nó còn là một nguồn context tuyệt vời. Nếu bạn thực sự muốn có góc nhìn, hãy nói chuyện với những người ngoài bộ phận kỹ thuật (engineering): product (sản phẩm), sales (kinh doanh), marketing (tiếp thị), legal (pháp lý), v.v. Nếu bạn đang tạo ra một sản phẩm, hãy kết thân với những người làm customer support (hỗ trợ khách hàng): họ biết về những gì bạn tạo ra còn nhiều hơn cả bạn. Hãy kết thân cả với đội ngũ admin (nhân viên hành chính, trợ lý). Các admin rất thông minh, tháo vát và có nhiều mối quan hệ. Họ biết chuyện gì đang diễn ra, và họ thường là những người thú vị nhất trong công ty. Hãy đi kết bạn đi.

> "Tôi Không Biết Cách Nói Chuyện Với Mọi Người"
>
> Nhiều kỹ sư có ác cảm với bất cứ thứ gì nghe có mùi "networking" (xây dựng mạng lưới quan hệ). Nó khiến chúng ta liên tưởng đến những bữa trưa quyền lực đầy mưu mô kiểu thập niên 80. (Hay chỉ mình tôi nghĩ vậy?) Nhưng networking không nhất thiết phải đầy toan tính hay bẩn thỉu. Nếu bạn làm quen với mọi người và thân thiện, thì việc chia sẻ thông tin và giúp đỡ lẫn nhau sẽ tự nhiên đến sau đó.
>
> Nếu bạn đang chật vật để bắt đầu một cuộc trò chuyện với ai đó, một điểm khởi đầu dễ dàng là đặt một câu hỏi, thể hiện sự quan tâm đến công việc của họ, hoặc (một cách chân thành) khen ngợi điều gì đó bạn ngưỡng mộ ở họ.[^7] Hầu hết mọi người đều thích nói về công việc hoặc những ưu tiên của họ, và phần lớn sẽ vui vẻ giải thích cách một thứ mà họ quan tâm hoạt động ra sao. Tán gẫu (small talk) là một kỹ năng có thể học được và sẽ mang lại lợi ích trong suốt sự nghiệp của bạn. (Và nếu bạn đang nói chuyện với người ít kinh nghiệm hơn bạn, thì việc khiến cho cuộc trò chuyện bớt gượng gạo gần như là trách nhiệm của bạn.)

> _**Giải thích:** "Bữa trưa quyền lực thập niên 80" (80s power lunch) ám chỉ hình ảnh các doanh nhân Phố Wall mặc vest đắt tiền, ăn trưa xa hoa để mưu cầu hợp đồng và quan hệ vụ lợi — một biểu tượng văn hóa Mỹ của lối networking giả tạo, tính toán. Tác giả nói rằng networking không cần phải như vậy._

## Nếu Địa Hình Vẫn Còn Khó Đi, Hãy Làm Một Cây Cầu (IF THE TERRAIN IS STILL DIFFICULT TO NAVIGATE, BE A BRIDGE)

Những vấn đề làm chậm các tổ chức công nghệ thường nhất lại là những vấn đề con người: các team không biết cách nói chuyện với nhau, những quyết định mà không ai cảm thấy mình có quyền đưa ra, và những cuộc tranh giành quyền lực. Đây là những vấn đề khó! Khi bạn bổ sung thông tin vào tấm topographical map (bản đồ địa hình) của mình, bạn có thể tìm thấy những nơi mà ta dễ bị cám dỗ để viết nguệch ngoạc dòng chữ "Nơi đây có rồng" rồi thề sẽ né sang chỗ khác. Nhưng một staff engineer thường có thể tạo ra tác động lớn nhất bằng cách đi vào nơi mà tất cả những người khác đều sợ đặt chân tới, và làm cho vùng đất nguy hiểm đó trở nên dễ đi hơn cho mọi người.

> _**Giải thích:** "Here be dragons" (Nơi đây có rồng) là dòng chữ mà các nhà vẽ bản đồ thời xưa được cho là đã ghi lên những vùng đất chưa được khám phá và nguy hiểm trên bản đồ. Ngày nay nó được dùng như một ẩn dụ cho những khu vực rủi ro, đáng sợ mà người ta muốn tránh xa._

Mô hình Westrum nhấn mạnh tầm quan trọng của việc "bridging" (bắc cầu) (xem Hình 2-11), tức là tạo ra các kết nối giữa những phần của tổ chức mà nếu không thì sẽ có những khoảng cách thông tin khổng lồ. Bạn càng hiểu rõ địa hình, bạn càng dễ bắc cầu nối các khoảng trống bằng cách gửi đi cái email tóm tắt mà không ai gửi, giới thiệu hai người lẽ ra đã nên nói chuyện với nhau từ một tháng trước, hoặc viết một tài liệu để cho thấy các dự án kết nối với nhau như thế nào.

_(Hình 2-11: Khi việc lập kế hoạch theo quý còn xa vời, các staff engineer có thể xây dựng những kết nối để bắc cầu nối khoảng cách giữa hai org.)_

Trang web về DevOps của Google gợi ý việc bắc cầu một cách chủ động phòng ngừa: "Hãy xác định một người nào đó trong tổ chức mà bạn không hiểu công việc của họ (hoặc người mà công việc của họ khiến bạn bực bội, như bộ phận mua sắm — procurement) và mời họ đi uống cà phê hoặc ăn trưa."

Khi có thể, hãy định nghĩa scope (phạm vi công việc/trách nhiệm) cho công việc của bạn sao cho nó cắt ngang qua các mảng kiến tạo (tectonic plate) và bao trùm toàn bộ một hệ thống hoặc một mảng vấn đề (problem domain) nào đó, chứ không chỉ phần thuộc về một team duy nhất. Bằng cách đó, bạn có thể nắm bắt những công việc đang bị bỏ rơi, hòa giải các xung đột, và giúp tạo ra một câu chuyện thống nhất về những gì đang diễn ra. Khi có những thay đổi lớn được đề xuất, bạn sẽ có đủ context để nói "Đúng, cuộc migration (di chuyển/chuyển đổi hệ thống) này là một ý tưởng hay," hoặc "Không, chúng ta còn việc phải làm."

## Tấm Bản Đồ Kho Báu: Nhắc Tôi Xem Chúng Ta Đang Đi Về Đâu Nhỉ? (The Treasure Map: Remind Me Where We're Going?)

Chúng ta đã vẽ được hai tấm bản đồ cho đến giờ. Tấm locator map cho thấy chúng ta đang ở đâu. Tấm topographic map cho thấy chúng ta có thể di chuyển khắp tổ chức như thế nào. Nhưng chúng ta đang đi về đâu? Đó chính là mục đích của tấm bản đồ thứ ba của chúng ta (xem Hình 2-12).

_(Hình 2-12: Dấu X đánh dấu nơi chôn kho báu! Giờ thì bạn chỉ cần tìm đường đến đó thôi.)_

Tấm treasure map (bản đồ kho báu) mang đến cho chúng ta một câu chuyện hấp dẫn về việc chúng ta đang đi về đâu và tại sao chúng ta muốn đến đó. Hãy lên đường phiêu lưu nào!

## Chạy Theo Những Thứ Hào Nhoáng (CHASING SHINY THINGS)

Trước đó trong chương này tôi đã nói về việc bạn cần phải nhìn vượt ra ngoài những vấn đề cục bộ của nhóm mình và giữ được góc nhìn về thế giới xung quanh. Bạn cũng cần chính cái góc nhìn đó xuyên suốt theo thời gian. Ta rất dễ tập trung quá mức vào các mục tiêu ngắn hạn như đợt phát hành tính năng hiện tại hay đánh giá một-sao mới nhất đầy bực bội trên App Store. Nhưng hãy nghĩ lớn hơn. Bạn đang cố gắng đi đến đâu? Tại sao bạn lại làm tất cả những việc này? Để cho rõ ràng, tôi không nói rằng bạn không nên tìm kiếm những chiến thắng ngắn hạn. Nhưng việc chỉ nghĩ về các mục tiêu ngắn hạn có thể là một giới hạn. Nếu bạn chỉ nghĩ trong ngắn hạn:

Sẽ khó hơn để giữ cho mọi người cùng đi về một hướng

Nếu cả team không biết kế hoạch lớn là gì, thì hoặc là họ sẽ đi nhầm chỗ, hoặc là mọi quyết định sẽ trở nên dài dòng, phức tạp và đầy những tranh luận. Đôi khi việc đi vòng qua các khó khăn sẽ có nghĩa là phải đi theo một con đường gián tiếp. Mọi người nên hiểu thật rõ về sự điều chỉnh hướng đi (course correction) sẽ cần phải thực hiện sau cột mốc (milestone) đó.

Bạn sẽ không hoàn thành được những việc lớn

Nếu team của bạn cứ tiếp tục tập trung vào các dự án ngắn hạn để giải quyết những vấn đề cục bộ và những điểm gây nhức nhối (pain point), bạn sẽ không thể giải quyết được những vấn đề lớn hơn, dài hạn hơn vốn đòi hỏi nhiều bước. Giá trị của các dự án hiện tại của bạn cũng có thể không rõ ràng đối với những người ngoài team.

Bạn sẽ tích tụ cruft (rác/nợ kỹ thuật chồng chất)

Nếu các team không biết mình đang đi về đâu, họ có hai lựa chọn. Họ có thể cố gắng đủ linh hoạt để hỗ trợ cho mọi trạng thái tương lai có thể xảy ra, tạo ra những giải pháp quá phức tạp và khó bảo trì. Hoặc họ có thể đưa ra những quyết định cục bộ, chấp nhận rủi ro rằng hướng đi của họ sẽ không khớp với hướng đi của tất cả những người khác và rằng giải pháp của họ sẽ trở thành một trường hợp ngoại lệ (edge case) kỳ quặc mà tất cả những người khác phải tìm cách né tránh, xử lý.

Bạn sẽ có những sáng kiến cạnh tranh lẫn nhau

Trong một tổ chức dựa vào các sáng kiến tự phát từ cơ sở hoặc từ dưới lên (grassroots hoặc bottom-up), có thể có nhiều người cùng cố gắng khơi dậy sự nhiệt tình xoay quanh những hướng đi hoàn toàn khác nhau. Tất cả họ đều đang cố làm điều đúng đắn và khiến mọi người đồng lòng, nhưng kết cục lại là sự hỗn loạn.

Các kỹ sư ngừng phát triển

Việc chỉ tập trung vào các mục tiêu ngắn hạn sẽ giới hạn cách bạn suy nghĩ và định hình công việc của mình, cũng như mức độ bạn nhận lấy quyền sở hữu (ownership) đối với những công việc rơi vào các khe nứt giữa các đầu việc. Nếu cả team đang cố gắng đạt được một dự án lớn, họ sẽ phải nhận diện những khoảng trống giữa các đầu việc được giao và tìm cách lấp đầy chúng, và trong quá trình đó họ rèn luyện được kỹ năng. Một team đã quen với việc lặp đi lặp lại trên những mục tiêu ngắn hạn, được đặc tả rõ ràng sẽ không rèn được "cơ bắp" cho những dự án lớn hơn, khó hơn và sẽ không thể kể được câu chuyện về lý do tại sao họ đã làm những gì họ đã làm.

[^7]: Hãy khen ngợi điều gì đó bạn ngưỡng mộ, nhưng làm ơn đừng nói với đồng nghiệp rằng họ hấp dẫn! Nói chung, chỉ nên khen ngợi điều gì đó mà người đó đã có lựa chọn để làm. Một bản RFC được viết tốt, một cuộc họp được điều hành trơn tru, hay một món đồ chơi để bàn ngộ nghĩnh đều là những đối tượng hợp lệ để khen.


## Nhìn Theo Tầm Dài Hơi Hơn (TAKING A LONGER VIEW)

Nếu mọi người đều biết mình đang đi đâu, cuộc sống sẽ dễ dàng hơn. Không cần phải giữ sự đồng bộ (alignment) chặt chẽ suốt dọc đường. Mỗi team có thể sáng tạo hơn trong việc tự tìm ra lộ trình của riêng mình, với câu chuyện riêng của họ về những vấn đề họ sẽ cần giải quyết để đến được đích. Họ ít có khả năng đi vào những con đường sai lầm hơn, và họ sẽ có đủ thông tin để ra quyết định, giảm bớt lượng phòng hờ (hedging) và technical debt (nợ kỹ thuật) mà họ phải gánh chịu. Họ có thể ăn mừng những chiến thắng dọc đường, đồng thời ghi nhớ rằng vẫn có một mục tiêu dài hạn và rằng cuộc ăn mừng thực sự sẽ không diễn ra cho đến khi họ đến được đích.

Tại sao bạn lại làm bất cứ điều gì bạn đang làm?

Một phép loại suy (analogy) mà tôi hay dùng là cây công nghệ (technology tree) mà bạn thấy trong nhiều game chiến thuật, chẳng hạn như Civilization.⁸ Phòng khi bạn chưa, ờm, đầu tư quá nhiều giờ đồng hồ của cuộc đời mình vào tựa game tuyệt vời này, tôi sẽ giải thích cách nó hoạt động. Bạn vào vai người cai trị một nền văn minh, cố gắng xây dựng một đế chế. Con đường đến sự vĩ đại của bạn bao gồm việc tích lũy tri thức khoa học, nên khi tiến lên, bạn có thể chọn nghiên cứu nhiều công nghệ khác nhau. Tập hợp các công nghệ có sẵn tạo thành một đồ thị có hướng (directed graph) (xem Hình 2-13). Ở giai đoạn đầu, bạn có thể nghiên cứu, chẳng hạn, đồ gốm và săn bắn, nhưng khi chơi tiếp, các kỹ năng của bạn sẽ xây dựng dựa trên nhau. Trong Civilization, bạn không thể xây đường sắt mà chưa nghiên cứu kỹ thuật xây cầu và động cơ hơi nước. Và bạn không thể chế tạo động cơ hơi nước nếu chưa có vật lý và kỹ thuật cơ khí. Vậy nên sẽ có một thời điểm trong game khi bạn đang nghiên cứu vật lý nhưng mục tiêu thực sự của bạn là xây đường sắt. Bạn sẽ chưa có được chiến thắng thực sự cho đến khi bạn đã xây những cây cầu, nghiên cứu xong động cơ hơi nước, và đặt mua những chiếc mũ nhỏ cho các bác tài tàu hỏa của mình. (Tiếc là cái khoản cuối cùng đó thực ra không xảy ra.) Trừ phi bạn nhớ mình đã định đi đâu và tiếp tục làm việc hướng tới đó, bạn sẽ chẳng bao giờ được lên tàu cả.

> _**Giải thích:** Civilization là một dòng game chiến thuật xây dựng văn minh rất nổi tiếng. "Cây công nghệ" giống như sơ đồ học nghề: muốn làm món A thì trước hết phải mở khóa món B, C. Ý tác giả: nhiều việc bạn làm hôm nay (như "nghiên cứu vật lý") chỉ là bước trung gian bắt buộc để đạt mục tiêu thật sự ("xây đường sắt"). Nếu quên mất đích đến cuối cùng, bạn cứ mãi mở khóa bước trung gian mà không bao giờ chạm được tới phần thưởng._

_(Hình 2-13: Một phần của đồ thị công nghệ trong Sid Meier's Civilization II, do Microprose/Activision tạo ra (nguồn: http://www.civfanatics.com).)_

Khi bạn chọn một công nghệ để đầu tư vào, thường là vì nó là một bước không thể tránh khỏi trên con đường dẫn đến một thứ khác. Bạn không xây một service mesh mới vì niềm vui được xây service mesh; bạn xây nó để làm cho microservices framework của bạn dễ dùng hơn, bởi vì bạn muốn các service mới có thể được thiết lập nhanh chóng, bởi vì bạn muốn các team có thể ship tính năng nhanh hơn. Mục tiêu thực sự là giảm thời gian đưa sản phẩm ra thị trường (time to market). Khi bạn biết mục tiêu thực sự, bạn có thể lùi lại một bước và đánh giá liệu bất kỳ công việc nào được đề xuất có giúp bạn tiến gần hơn tới nó hay không.

### Chia Sẻ Tấm Bản Đồ (Sharing the map)

Có thể bạn sẽ mất thời gian để xua tan màn sương chiến tranh (fog of war) và khám phá ra đích đến thực sự của hành trình. Một khi đã hiểu được nó, đừng giữ riêng cho mình. Điều đó nghĩa là kể câu chuyện cho người khác và để họ hiểu vì sao nó quan trọng. Câu chuyện của bạn nên cho thấy bạn đang ở đâu, bạn đang đi đâu, và vì sao bạn lại đi những bước mà bạn đang đi dọc đường. Nếu có thủy quái hay đường tắt cần biết, hẳn bạn sẽ muốn đánh dấu chúng — nhưng đừng đưa vào bất kỳ thứ gì gây xao nhãng. Hãy làm cho mọi chuyện dễ thấy. Tấm bản đồ nên mô tả kho báu — tức là đưa ra một định nghĩa rõ ràng về thành công — để mọi người đều biết mình đang nhắm tới điều gì.

> _**Giải thích:** "Fog of war" (màn sương chiến tranh) là cơ chế trong game chiến thuật: bản đồ ban đầu bị che mờ, bạn chỉ thấy rõ những vùng đã đi qua. Ở đây nó là ẩn dụ cho việc lúc đầu bạn chưa biết rõ đích đến và lộ trình; phải dần khám phá mới sáng tỏ._

Thấy mình đang có tiến triển là điều tạo động lực, nhưng cũng dễ một cách đáng ngạc nhiên để quên mất mình đã từng ở đâu và thậm chí có thể cảm thấy như mình chẳng đi đến đâu cả. Là người nắm giữ tấm bản đồ (xem Hình 2-14), bạn ở vị trí thuận lợi để cho thấy mọi người đang tiến gần hơn tới các mục tiêu (hoặc để điều chỉnh hướng đi nếu không phải vậy). Hãy kể câu chuyện về nơi bạn đã đi đến, cũng như nơi bạn đang hướng tới.

_(Hình 2-14: Hãy kể câu chuyện về nơi bạn đã từng ở và bạn đã đạt được bao nhiêu tiến triển, cũng như nơi bạn đang hướng tới.)_

## Nếu Tấm Bản Đồ Kho Báu Vẫn Còn Chưa Rõ, Có Lẽ Đã Đến Lúc Vẽ Một Tấm Mới (IF THE TREASURE MAP IS STILL UNCLEAR, IT MIGHT BE TIME TO DRAW A NEW ONE)

Nếu mọi người đều làm việc dựa trên cùng một tấm bản đồ kho báu, thì nhiệm vụ của bạn ở đây đã xong. Nhưng nếu bạn phát hiện ra rằng có nhiều con đường cạnh tranh nhau hoặc chẳng có kế hoạch nào cả, bạn có thể cần giúp cả nhóm chọn một đích đến. Đôi khi tất cả những gì bạn cần ở đây chỉ là viết ra một bản tóm tắt ngắn về những chỗ mà bạn thấy có sự nhầm lẫn hoặc lệch hướng (misalignment). Bằng cách nêu rõ các sự thật ra và chia sẻ chúng, bạn đang buộc cuộc trò chuyện (hoặc, có lẽ, cuộc tranh luận) phải diễn ra một cách công khai. Nhưng, sau khi đã đặt tất cả các câu hỏi, lần theo cây công nghệ của Civilization, khuyến khích những người bất đồng nói chuyện với nhau, và suy nghĩ thật kỹ, bạn vẫn có thể đi đến kết luận rằng thực ra chưa có ai chọn một đích đến dài hạn cả, hoặc rằng có nhiều đích đến cạnh tranh nhau.

Trong trường hợp đó, không còn gì để thu được thêm từ việc xua tan màn sương chiến tranh khỏi tấm bản đồ nữa: đã đến lúc tạo ra một tấm bản đồ mới. Đó chính là nội dung của chương kế tiếp.

### Hành Trình Cá Nhân Của Bạn (Your Personal Journey)

Trước khi tôi khép lại chương này, hãy nói về hành trình của bạn. Là một staff engineer, có thể sẽ mất nhiều thời gian hơn để thấy được tác động (impact) từ công việc của bạn. Điều đó có nghĩa là việc kể lại câu chuyện về công việc ấy trở nên khó hơn — nhưng cũng quan trọng hơn. Khi bạn nhìn lại, bạn nên có một câu chuyện về những gì bạn đã cố gắng đạt được và nó đã diễn ra như thế nào. Bạn và nhóm của mình đã cùng nhau hoàn thành được điều gì? Khi bạn nhìn về phía trước, bạn cũng nên có một câu chuyện: bạn đang cố gắng làm gì? Công việc hiện tại của bạn đóng góp như thế nào cho mục tiêu đó?

Một khi bạn có câu chuyện đó, ngay cả những việc nhỏ cũng trở thành một phần của một câu chuyện lớn hơn. Công việc của bất kỳ tuần nào cũng có thể không làm sáng tỏ điều gì, nhưng bạn đã làm được gì trong tháng này, quý này, năm nay? Bạn có đang tiến gần hơn tới một kho báu nào đó không? Để hiểu được hành trình của mình, bạn sẽ cần thêm một tấm bản đồ nữa, tấm bản đồ đường mòn (trail map). Chúng ta sẽ vẽ nó ở Chương 9.

## Tóm Tắt Lại (To Recap)

- Rèn luyện kỹ năng chủ ý tìm kiếm một bức tranh lớn hơn và nhìn ra những gì đang diễn ra.
- Hiểu công việc của bạn trong bối cảnh (context): biết khách hàng của bạn là ai, trò chuyện với các đồng nghiệp (peers) bên ngoài nhóm của bạn, hiểu các chỉ số đo lường thành công (success metrics) của bạn, và rõ ràng về điều gì thực sự quan trọng.
- Biết tổ chức của bạn vận hành như thế nào và các quyết định được đưa ra bên trong nó ra sao.
- Xây dựng hoặc khám phá ra những con đường để cho phép thông tin bạn cần tự tìm đến bạn.
- Rõ ràng về việc mọi người đang nhắm tới những mục tiêu nào.
- Suy nghĩ về công việc của chính bạn và hành trình của bạn là gì.

---

⁸ Civilization, nay đã ở phiên bản thứ sáu, là một game chiến thuật đã tồn tại hàng chục năm. Nó sử dụng cơ chế màn sương chiến tranh (fog of war), và bạn phải đưa ra những quyết định khôn ngoan giữa các khoản đầu tư dài hạn và ngắn hạn. Tôi khuyên bạn nên chơi Civilization để hiểu mọi thứ về nghề staff engineering. Cứ nói với sếp rằng đó là nghiên cứu.


