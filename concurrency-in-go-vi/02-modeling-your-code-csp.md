# Chapter 2 — Modeling Your Code: Communicating Sequential Processes (Mô hình hóa code của bạn: CSP)

> Bản dịch tiếng Việt sách **"Concurrency in Go"** (Katherine Cox-Buday, O'Reilly 2017). Dịch **đầy đủ, không lược bỏ**; giữ nguyên thuật ngữ chuyên ngành tiếng Anh, kèm giải thích _in nghiêng_ ở những chỗ khó. Dùng cho mục đích học cá nhân.

## The Difference Between Concurrency and Parallelism (Sự khác biệt giữa Concurrency và Parallelism)

Việc concurrency (tính đồng thời) khác với parallelism (tính song song) thường bị bỏ qua hoặc bị hiểu sai. Trong các cuộc trò chuyện giữa nhiều lập trình viên, hai thuật ngữ này thường được dùng thay thế cho nhau để chỉ "một thứ gì đó chạy cùng lúc với một thứ khác". Đôi khi việc dùng từ "parallel" (song song) trong ngữ cảnh này là đúng, nhưng thông thường nếu các lập trình viên đang bàn về code, thì thực ra họ nên dùng từ "concurrent" (đồng thời).

Lý do để phân biệt hai khái niệm này vượt xa sự câu nệ chữ nghĩa. Hóa ra sự khác biệt giữa concurrency và parallelism là một abstraction (sự trừu tượng hóa) rất mạnh mẽ khi mô hình hóa code của bạn, và Go tận dụng triệt để điều này. Hãy cùng xem hai khái niệm này khác nhau như thế nào để ta có thể hiểu được sức mạnh của abstraction này. Chúng ta sẽ bắt đầu bằng một phát biểu rất đơn giản:

Concurrency là một thuộc tính của code; parallelism là một thuộc tính của chương trình đang chạy.

Đó là một sự phân biệt khá thú vị. Chẳng phải ta thường nghĩ về hai thứ này theo cùng một cách hay sao? Ta viết code của mình sao cho nó sẽ thực thi song song (in parallel). Đúng không?

Vậy thì, hãy nghĩ về điều đó một chút. Nếu tôi viết code với ý định rằng hai phần (chunk) của chương trình sẽ chạy song song, liệu tôi có bất kỳ bảo đảm nào rằng điều đó thực sự sẽ xảy ra khi chương trình được chạy hay không? Điều gì xảy ra nếu tôi chạy đoạn code đó trên một máy chỉ có một core (lõi)? Một số bạn có thể đang nghĩ rằng, Nó sẽ chạy song song, nhưng điều này không đúng! Các phần của chương trình có thể trông như đang chạy song song, nhưng thực ra chúng đang thực thi theo cách tuần tự (sequential) nhanh đến mức không thể phân biệt được. CPU thực hiện context switch (chuyển ngữ cảnh) để chia sẻ thời gian giữa các chương trình khác nhau, và trên một độ chi tiết (granularity) đủ thô về mặt thời gian, các tác vụ trông như đang chạy song song. Nếu ta chạy cùng một binary đó trên một máy có hai core, thì các phần của chương trình có thể thực sự đang chạy song song.

Điều này hé lộ một vài điều thú vị và quan trọng. Điều đầu tiên là ta không viết code song song (parallel code), mà chỉ viết code concurrent (đồng thời) mà ta hy vọng sẽ được chạy song song. Một lần nữa, parallelism là một thuộc tính của runtime (môi trường thực thi) của chương trình, chứ không phải của code.

Điều thú vị thứ hai là ta thấy rằng có thể — thậm chí có lẽ là điều đáng mong muốn — không cần biết liệu code concurrent của ta có thực sự đang chạy song song hay không. Điều này chỉ trở nên khả thi nhờ vào các lớp abstraction nằm bên dưới mô hình chương trình của ta: các concurrency primitive (nguyên thủy đồng thời), runtime của chương trình, hệ điều hành, nền tảng (platform) mà hệ điều hành chạy trên đó (trong trường hợp của hypervisor, container, và máy ảo), và cuối cùng là các CPU. Chính những abstraction này cho phép ta tạo ra sự phân biệt giữa concurrency và parallelism, và rốt cuộc là thứ trao cho ta sức mạnh và sự linh hoạt để thể hiện bản thân. Chúng ta sẽ quay lại điều này.

Điều thú vị thứ ba và cuối cùng là parallelism là một hàm của thời gian, hay của context (ngữ cảnh). Còn nhớ trong mục "Atomicity" ở trang 6 nơi ta đã thảo luận về khái niệm context không? Ở đó, context được định nghĩa là giới hạn mà trong đó một thao tác (operation) được coi là atomic. Ở đây, nó được định nghĩa là giới hạn mà trong đó hai hay nhiều thao tác có thể được coi là chạy song song.

Ví dụ, nếu context của ta là một khoảng thời gian năm giây, và ta chạy hai thao tác mà mỗi thao tác mất một giây để chạy, thì ta sẽ coi các thao tác đó là đã chạy song song. Nếu context của ta là một giây, thì ta sẽ coi các thao tác đó là đã chạy tuần tự.

Có lẽ chẳng ích gì mấy khi cứ đi định nghĩa lại context của ta theo các lát cắt thời gian (time slice), nhưng hãy nhớ rằng context không bị giới hạn ở thời gian. Ta có thể định nghĩa context là tiến trình (process) mà chương trình của ta chạy bên trong, là thread (luồng) của hệ điều hành của nó, hoặc là máy của nó. Điều này quan trọng bởi vì context mà bạn định nghĩa có liên hệ mật thiết với khái niệm concurrency và tính đúng đắn (correctness). Cũng giống như các thao tác atomic có thể được coi là atomic tùy thuộc vào context mà bạn định nghĩa, các thao tác concurrent là đúng đắn tùy thuộc vào context mà bạn định nghĩa. Tất cả đều là tương đối.

Điều đó hơi trừu tượng một chút, nên hãy cùng xem một ví dụ. Giả sử context mà ta đang bàn đến là chiếc máy tính của bạn. Gạt vật lý lý thuyết sang một bên, ta có thể kỳ vọng một cách hợp lý rằng một tiến trình đang thực thi trên máy của tôi sẽ không ảnh hưởng đến logic của một tiến trình trên máy của bạn. Nếu cả hai chúng ta cùng khởi động một tiến trình máy tính bỏ túi (calculator) và bắt đầu thực hiện một vài phép tính số học đơn giản, thì các phép tính tôi thực hiện không nên ảnh hưởng đến các phép tính bạn thực hiện.

Đó là một ví dụ ngớ ngẩn, nhưng nếu ta phân tích nó ra, ta thấy tất cả các thành phần đang tham gia: các máy của ta là context, và các tiến trình là các thao tác concurrent. Trong trường hợp này, ta đã chọn cách mô hình hóa các thao tác concurrent của mình bằng việc nghĩ về thế giới theo các máy tính, hệ điều hành, và tiến trình riêng biệt. Những abstraction này cho phép ta khẳng định tính đúng đắn một cách tự tin.

> **Đây có thật là một ví dụ ngớ ngẩn không?**
>
> Việc dùng các máy tính riêng lẻ trông có vẻ là một ví dụ gượng ép để minh họa cho một luận điểm, nhưng máy tính cá nhân không phải lúc nào cũng phổ biến như vậy! Cho đến tận cuối thập niên 1970, các máy mainframe (máy tính lớn) mới là chuẩn mực, và context phổ biến mà các lập trình viên sử dụng khi suy nghĩ về các vấn đề một cách concurrent chính là tiến trình của một chương trình.
>
> Giờ đây khi nhiều lập trình viên đang làm việc với các hệ thống phân tán (distributed systems), nó đang dịch chuyển trở lại theo hướng ngược lại! Hiện nay ta đang bắt đầu suy nghĩ theo các hypervisor, container, và máy ảo như là các context concurrent của mình.

Ta có thể kỳ vọng một cách hợp lý rằng một tiến trình trên một máy sẽ không bị ảnh hưởng bởi một tiến trình trên một máy khác (với giả định chúng không phải là một phần của cùng một hệ thống phân tán), nhưng liệu ta có thể kỳ vọng rằng hai tiến trình trên cùng một máy sẽ không ảnh hưởng đến logic của nhau hay không? Tiến trình A có thể ghi đè lên một số file mà tiến trình B đang đọc, hoặc trong một hệ điều hành không an toàn, tiến trình A thậm chí có thể làm hỏng (corrupt) vùng nhớ mà tiến trình B đang đọc. Cố tình làm điều đó chính là cách mà nhiều exploit (kỹ thuật khai thác lỗ hổng) hoạt động.

Tuy vậy, ở cấp độ tiến trình, mọi thứ vẫn tương đối dễ hình dung. Nếu ta quay lại ví dụ về máy tính bỏ túi, thì vẫn hợp lý khi kỳ vọng rằng hai người dùng chạy hai tiến trình máy tính bỏ túi trên cùng một máy có thể kỳ vọng một cách hợp lý rằng các thao tác của họ được cô lập (isolated) một cách logic với nhau. May mắn thay, ranh giới tiến trình (process boundary) và hệ điều hành giúp ta suy nghĩ về những vấn đề này một cách logic. Nhưng ta có thể thấy rằng lập trình viên bắt đầu phải gánh thêm một số mối bận tâm về concurrency, và vấn đề này chỉ trở nên tồi tệ hơn.

Điều gì xảy ra nếu ta đi xuống thêm một cấp nữa, đến ranh giới thread của hệ điều hành (OS thread boundary)? Chính tại đây mà tất cả các vấn đề đã được liệt kê trong mục "Why Is Concurrency Hard?" ở trang 4 thực sự phát huy tác dụng: race condition, deadlock, livelock, và starvation. Nếu ta có một tiến trình máy tính bỏ túi mà tất cả người dùng trên một máy đều có thể nhìn vào (have views into), thì sẽ khó hơn nhiều để làm cho logic concurrent đúng đắn. Ta sẽ phải bắt đầu lo lắng về việc đồng bộ hóa (synchronizing) quyền truy cập vào vùng nhớ và lấy ra đúng kết quả cho đúng người dùng.

Điều đang xảy ra là khi ta bắt đầu đi xuống theo ngăn xếp (stack) các abstraction, vấn đề mô hình hóa mọi thứ một cách concurrent vừa trở nên khó suy luận hơn, vừa trở nên quan trọng hơn. Ngược lại, các abstraction của ta lại ngày càng trở nên quan trọng hơn đối với ta. Nói cách khác, càng khó để làm cho concurrency đúng đắn, thì càng quan trọng việc có quyền truy cập vào các concurrency primitive dễ kết hợp (compose) với nhau. Đáng tiếc thay, hầu hết logic concurrent trong ngành của chúng ta được viết ở một trong những cấp abstraction cao nhất: thread của hệ điều hành (OS threads).

Trước khi Go lần đầu được giới thiệu ra công chúng, đây chính là nơi mà chuỗi abstraction kết thúc đối với hầu hết các ngôn ngữ lập trình phổ biến. Nếu bạn muốn viết code concurrent, bạn sẽ mô hình hóa chương trình của mình theo các thread và đồng bộ hóa quyền truy cập vào vùng nhớ giữa chúng. Nếu bạn có rất nhiều thứ cần mô hình hóa một cách concurrent và máy của bạn không thể xử lý được nhiều thread đến vậy, thì bạn tạo ra một thread pool (bể luồng) và phân kênh (multiplex) các thao tác của mình lên thread pool đó.

Go đã thêm một mắt xích nữa vào chuỗi đó: goroutine. Ngoài ra, Go còn mượn một số khái niệm từ công trình của nhà khoa học máy tính lừng danh Tony Hoare, và giới thiệu các primitive mới để chúng ta sử dụng, cụ thể là channel (kênh).

Nếu ta tiếp tục mạch lập luận mà ta vẫn đang theo đuổi, ta sẽ cho rằng việc đưa thêm một cấp abstraction nữa bên dưới các thread của hệ điều hành sẽ kéo theo nhiều khó khăn hơn, nhưng điều thú vị là nó lại không như vậy. Thực ra nó làm cho mọi thứ dễ dàng hơn. Đó là vì ta không thực sự thêm một lớp abstraction nữa lên trên các thread của hệ điều hành, mà ta đã thay thế (supplant) chúng.

Tất nhiên các thread vẫn còn ở đó, nhưng ta nhận thấy rằng ta hiếm khi phải nghĩ về không gian vấn đề (problem space) của mình theo các thread của hệ điều hành. Thay vào đó, ta mô hình hóa mọi thứ bằng goroutine và channel, và đôi khi là bằng vùng nhớ dùng chung (shared memory). Điều này dẫn đến một số thuộc tính thú vị mà ta sẽ khám phá trong mục "How This Helps You" ở trang 29. Nhưng trước hết, hãy cùng xem xét kỹ hơn nơi mà Go có được rất nhiều ý tưởng của nó — bài báo nằm ở gốc rễ của các concurrency primitive của Go: bài báo nền tảng (seminal paper) của Tony Hoare, "Communicating Sequential Processes."


## What Is CSP? (CSP là gì?)

Khi người ta bàn về Go, bạn sẽ thường nghe mọi người nhắc đến từ viết tắt CSP. Thường thì ngay trong cùng một câu nói, nó được ca ngợi như là lý do dẫn đến thành công của Go, hoặc như một phương thuốc chữa bách bệnh cho concurrent programming (lập trình đồng thời). Điều đó đủ khiến những người chưa biết CSP là gì bắt đầu nghĩ rằng khoa học máy tính đã khám phá ra một kỹ thuật mới nào đó khiến cho việc lập trình các chương trình concurrent (đồng thời) trở nên đơn giản một cách kỳ diệu như viết các chương trình procedural (thủ tục). Tuy CSP thực sự khiến mọi thứ dễ dàng hơn, và khiến các chương trình mạnh mẽ (robust) hơn, nhưng đáng tiếc nó không phải là phép màu. Vậy nó là gì? Điều gì khiến mọi người phấn khích đến vậy?

CSP là viết tắt của "Communicating Sequential Processes" (Các tiến trình tuần tự giao tiếp với nhau), vốn vừa là tên của một kỹ thuật, vừa là tên của bài báo (paper) đã giới thiệu kỹ thuật ấy. Vào năm 1978, Charles Antony Richard Hoare đã công bố bài báo này tại Association for Computing Machinery (Hiệp hội về Máy tính, thường được gọi phổ biến hơn là ACM).

Trong bài báo này, Hoare gợi ý rằng input (đầu vào) và output (đầu ra) là hai primitive (cấu trúc cơ bản, nguyên thủy) của lập trình bị bỏ quên — đặc biệt là trong concurrent code (mã đồng thời). Vào thời điểm Hoare viết bài báo này, người ta vẫn còn đang nghiên cứu về cách cấu trúc các chương trình, nhưng phần lớn nỗ lực đó đều đang hướng đến các kỹ thuật dành cho sequential code (mã tuần tự): việc sử dụng câu lệnh goto vẫn còn đang bị tranh cãi, và mô hình lập trình hướng đối tượng (object-oriented paradigm) thì mới bắt đầu bén rễ. Các thao tác concurrent (đồng thời) khi đó chưa được suy xét nhiều. Hoare quyết tâm sửa chữa điều này, và thế là bài báo của ông, cùng với CSP, ra đời.

Trong bài báo năm 1978, CSP mới chỉ là một ngôn ngữ lập trình đơn giản được dựng nên chỉ với mục đích duy nhất là chứng minh sức mạnh của communicating sequential processes; thực vậy, chính ông cũng nói trong bài báo:

> Vì thế, các khái niệm và ký hiệu (notation) được giới thiệu trong bài báo này không nên… được coi là phù hợp để dùng như một ngôn ngữ lập trình, dù cho là cho lập trình trừu tượng (abstract) hay lập trình cụ thể (concrete).

Hoare hết sức lo lắng rằng các kỹ thuật mà ông đang trình bày chẳng đóng góp gì cho việc nghiên cứu về tính đúng đắn (correctness) của các chương trình, và rằng các kỹ thuật đó có thể không đạt hiệu năng (performant) trong một ngôn ngữ thực tế dựa trên chính ngôn ngữ của ông. Trong sáu năm tiếp theo, ý tưởng về CSP đã được tinh chỉnh thành một biểu diễn hình thức (formal representation) của một thứ gọi là process calculus (phép tính tiến trình), trong nỗ lực lấy các ý tưởng về communicating sequential processes và thực sự bắt đầu suy luận (reason) về tính đúng đắn của chương trình. Process calculus là một cách để mô hình hóa các hệ thống concurrent (đồng thời) bằng toán học, và nó cũng cung cấp các định luật đại số (algebraic laws) để thực hiện các phép biến đổi (transformation) trên các hệ thống này nhằm phân tích các thuộc tính khác nhau của chúng, ví dụ như hiệu quả (efficiency) và tính đúng đắn (correctness). Mặc dù bản thân các process calculi (số nhiều của process calculus) là một chủ đề thú vị theo cách riêng của chúng, nhưng chúng nằm ngoài phạm vi của cuốn sách này. Và vì bài báo gốc về CSP cùng với ngôn ngữ tiến hóa ra từ nó phần lớn chính là nguồn cảm hứng cho mô hình concurrency (đồng thời) của Go, nên đây mới là những thứ chúng ta sẽ tập trung vào.

Để củng cố cho khẳng định của mình rằng input và output cần được coi là các primitive (cấu trúc nguyên thủy) của ngôn ngữ, ngôn ngữ lập trình CSP của Hoare đã chứa các primitive để mô hình hóa input và output, hay nói cách khác là sự giao tiếp (communication), giữa các process (tiến trình) một cách đúng đắn (đây chính là nguồn gốc cái tên của bài báo). Hoare áp dụng thuật ngữ process (tiến trình) cho bất kỳ phần logic được đóng gói nào mà cần input để chạy và tạo ra output để các process khác tiêu thụ (consume). Có lẽ Hoare đã có thể dùng từ "function" (hàm) nếu như không có cuộc tranh luận về cách cấu trúc các chương trình đang diễn ra trong cộng đồng vào thời điểm ông viết bài báo của mình. Để giao tiếp giữa các process, Hoare đã tạo ra các lệnh input và output: ! để gửi input vào một process, và ? để đọc output từ một process. Mỗi lệnh phải chỉ định hoặc là một biến output (trong trường hợp đọc một biến ra khỏi một process), hoặc là một đích đến (destination) (trong trường hợp gửi input vào một process). Đôi khi hai thứ này sẽ cùng trỏ đến một thứ, và trong trường hợp đó hai process được nói là tương ứng (correspond) với nhau. Nói cách khác, output từ một process sẽ chảy thẳng vào input của một process khác. Bảng 2-1 cho thấy một vài ví dụ trích từ bài báo.

Table 2-1. Một đoạn trích một vài ví dụ từ bài báo về CSP của Hoare

| Operation (Phép toán) | Explanation (Giải thích) |
| --- | --- |
| cardreader?card image | Từ cardreader, đọc một thẻ (card) và gán giá trị của nó (một mảng các ký tự) cho biến cardimage. |
| lineprinter!line image | Đến lineprinter, gửi giá trị của lineimage để in. |
| X?(x, y) | Từ process có tên X, nhập vào một cặp giá trị và gán chúng cho x và y. |
| DIV!(3*a+b, 13) | Đến process DIV, xuất ra hai giá trị được chỉ định. |
| *[c:character; west?c → east!c] | Đọc tất cả các ký tự được west xuất ra, và xuất chúng ra từng cái một đến east. Vòng lặp lặp lại này kết thúc khi process west kết thúc. |

Những điểm tương đồng với channel (kênh) của Go là rõ rệt. Hãy chú ý cách mà trong ví dụ cuối cùng, output từ west được gửi vào một biến c và input đến east được nhận từ chính biến đó. Hai process này tương ứng (correspond) với nhau. Trong bài báo đầu tiên của Hoare về CSP, các process chỉ có thể giao tiếp thông qua các nguồn (source) và đích đến (destination) có tên gọi. Ông thừa nhận rằng điều này sẽ gây ra vấn đề khi nhúng code dưới dạng một thư viện (library), bởi vì những người dùng đoạn code đó sẽ phải biết tên của các input và output. Ông thuận miệng nhắc đến khả năng đăng ký cái mà ông gọi là "port names" (tên cổng), trong đó các tên có thể được khai báo ở phần đầu của lệnh song song (parallel command), một thứ mà ngày nay có lẽ chúng ta sẽ nhận ra là named parameter (tham số có tên) và named return value (giá trị trả về có tên).

Ngôn ngữ này cũng sử dụng một thứ gọi là guarded command (lệnh có canh giữ), thứ mà Edgar Dijkstra đã giới thiệu trong một bài báo trước đó viết vào năm 1974, "Guarded commands, nondeterminacy and formal derivation of programs" (Các lệnh có canh giữ, tính bất định và phép suy dẫn hình thức của các chương trình). Một guarded command đơn giản là một câu lệnh có một vế trái và một vế phải, được tách ra bởi một dấu →. Vế trái đóng vai trò như một điều kiện (conditional), hay là một guard (vật canh giữ) cho vế phải, theo nghĩa là nếu vế trái sai (false) hoặc, trong trường hợp là một lệnh, trả về false hoặc đã thoát (exited), thì vế phải sẽ không bao giờ được thực thi. Việc kết hợp những thứ này với các lệnh I/O của Hoare đã đặt nền móng cho communicating processes (các tiến trình giao tiếp) của Hoare, và do đó cho channel của Go.

Sử dụng các primitive này, Hoare đã đi qua từng bước của một vài ví dụ và chứng minh cách mà một ngôn ngữ có hỗ trợ first-class (hỗ trợ ở mức ưu tiên cao nhất) cho việc mô hình hóa sự giao tiếp khiến cho việc giải quyết các bài toán trở nên đơn giản hơn và dễ hiểu hơn. Một số ký hiệu (notation) mà ông dùng hơi cộc lốc (các lập trình viên perl thì có lẽ sẽ không đồng ý đâu!), nhưng các bài toán mà ông trình bày lại có những lời giải cực kỳ rõ ràng. Các lời giải tương tự trong Go thì dài hơn một chút, nhưng cũng mang theo cùng sự rõ ràng ấy.

Lịch sử đã phán xét rằng gợi ý của Hoare là đúng đắn; tuy nhiên, một điều thú vị đáng lưu ý là trước khi Go được phát hành, rất ít ngôn ngữ thực sự đã đưa được sự hỗ trợ cho các primitive này vào trong ngôn ngữ. Phần lớn các ngôn ngữ phổ biến đều ưa chuộng việc chia sẻ (sharing) và đồng bộ hóa (synchronizing) quyền truy cập vào bộ nhớ hơn là phong cách message-passing (truyền thông điệp) của CSP. Có những ngoại lệ, nhưng đáng tiếc là những ngoại lệ này chỉ giới hạn ở các ngôn ngữ chưa được áp dụng rộng rãi. Go là một trong những ngôn ngữ đầu tiên đưa các nguyên tắc từ CSP vào phần lõi (core) của nó, và mang phong cách lập trình concurrent (đồng thời) này đến với đại chúng. Thành công của nó đã khiến các ngôn ngữ khác cũng cố gắng bổ sung thêm các primitive này.

Memory access synchronization (đồng bộ hóa truy cập bộ nhớ) tự bản thân nó không phải là điều xấu. Ở phần sau của chương này (trong mục "Go's Philosophy on Concurrency" ở trang 31) chúng ta sẽ thấy rằng đôi khi việc chia sẻ bộ nhớ là phù hợp trong một số tình huống nhất định, ngay cả trong Go. Tuy nhiên, mô hình shared memory (bộ nhớ chia sẻ) có thể khó sử dụng cho đúng — đặc biệt là trong các chương trình lớn hoặc phức tạp. Chính vì lý do này mà concurrency được coi là một trong những điểm mạnh của Go: nó đã được xây dựng ngay từ đầu với các nguyên tắc từ CSP trong tâm trí, và do đó nó dễ đọc, dễ viết, và dễ suy luận về.


## How This Helps You (Điều này giúp gì cho bạn)

Có thể bạn thấy tất cả những điều này thú vị, mà cũng có thể không, nhưng nhiều khả năng nếu bạn đang đọc cuốn sách này thì bạn đang có những vấn đề cần giải quyết, và bạn đang tự hỏi tại sao bất kỳ điều nào trong số này lại quan trọng. Go làm điều gì khác biệt đến vậy khiến nó nổi bật so với các ngôn ngữ phổ biến khác khi nói đến concurrency (tính đồng thời)?

Như chúng ta đã thảo luận trong mục "The Difference Between Concurrency and Parallelism" (Sự khác biệt giữa Concurrency và Parallelism) ở trang 23, để mô hình hóa các vấn đề concurrent (đồng thời), điều phổ biến là các ngôn ngữ kết thúc chuỗi trừu tượng hóa của chúng ở mức OS thread (luồng của hệ điều hành) và đồng bộ hóa truy cập bộ nhớ (memory access synchronization). Go đi theo một con đường khác và thay thế điều này bằng khái niệm goroutine và channel.

Nếu chúng ta vẽ một phép so sánh giữa các khái niệm trong hai cách trừu tượng hóa code concurrent này, thì có lẽ chúng ta sẽ so sánh goroutine với một thread, và channel với một mutex (các primitive này chỉ giống nhau một cách sơ qua, nhưng hy vọng phép so sánh giúp bạn định hướng được). Những lớp trừu tượng khác nhau này làm gì cho chúng ta?

Goroutine giải phóng chúng ta khỏi việc phải suy nghĩ về không gian vấn đề (problem space) của mình theo góc độ parallelism (tính song song), và thay vào đó cho phép chúng ta mô hình hóa các vấn đề gần với mức concurrency tự nhiên của chúng hơn. Mặc dù chúng ta đã trình bày qua sự khác biệt giữa concurrency và parallelism, nhưng việc sự khác biệt đó ảnh hưởng thế nào đến cách chúng ta mô hình hóa các giải pháp có thể vẫn chưa rõ ràng. Hãy đi thẳng vào một ví dụ.

Giả sử tôi cần xây dựng một web server (máy chủ web) tiếp nhận các request (yêu cầu) trên một endpoint. Tạm gác các framework sang một bên, trong một ngôn ngữ chỉ cung cấp lớp trừu tượng thread, có lẽ tôi sẽ phải trăn trở với những câu hỏi sau:

- Ngôn ngữ của tôi có hỗ trợ thread một cách tự nhiên không, hay tôi sẽ phải chọn một thư viện?
- Các ranh giới thread confinement (giới hạn thread) của tôi nên đặt ở đâu?
- Trong hệ điều hành này, thread nặng đến mức nào?
- Các hệ điều hành mà chương trình của tôi sẽ chạy trên đó xử lý thread khác nhau như thế nào?
- Tôi nên tạo một pool of workers (bể chứa các worker) để giới hạn số lượng thread mà tôi tạo ra. Làm sao để tôi tìm ra con số tối ưu?

Tất cả những điều này đều là những thứ quan trọng cần cân nhắc, nhưng không điều nào trong số đó liên quan trực tiếp đến vấn đề mà bạn đang cố giải quyết. Bạn ngay lập tức bị kéo tụt xuống những vấn đề kỹ thuật về cách bạn sẽ giải quyết bài toán parallelism.

Nếu chúng ta lùi lại một bước và suy nghĩ về bản chất tự nhiên của vấn đề, ta có thể phát biểu nó như sau: từng người dùng riêng lẻ đang kết nối tới endpoint của tôi và mở một session (phiên làm việc). Session đó cần tiếp nhận request của họ và trả về một response (phản hồi). Trong Go, chúng ta gần như có thể biểu diễn trực tiếp trạng thái tự nhiên của vấn đề này trong code: chúng ta sẽ tạo một goroutine cho mỗi kết nối đến, tiếp nhận request ở đó (có khả năng giao tiếp với các goroutine khác để lấy dữ liệu/dịch vụ), rồi sau đó return (trả về) từ hàm của goroutine đó. Cách chúng ta suy nghĩ một cách tự nhiên về vấn đề ánh xạ trực tiếp tới cách viết code một cách tự nhiên trong Go.

Điều này đạt được nhờ một lời hứa mà Go dành cho chúng ta: rằng goroutine là lightweight (nhẹ), và thông thường chúng ta sẽ không phải lo lắng về việc tạo ra một goroutine. Có những thời điểm thích hợp để cân nhắc xem có bao nhiêu goroutine đang chạy trong hệ thống của bạn, nhưng làm điều đó ngay từ đầu chắc chắn là một sự tối ưu hóa quá sớm (premature optimization). Hãy đối chiếu điều này với thread, nơi mà bạn sẽ khôn ngoan khi cân nhắc những vấn đề như vậy ngay từ đầu.

Việc có sẵn một framework cho một ngôn ngữ giúp trừu tượng hóa các mối bận tâm về parallelism thay cho bạn không có nghĩa là cách mô hình hóa các vấn đề concurrent một cách tự nhiên này không quan trọng! Phải có ai đó viết ra cái framework đó, và code của bạn sẽ nằm trên đỉnh của bất kỳ sự phức tạp nào mà (các) tác giả đã phải xử lý. Việc sự phức tạp được giấu khỏi tầm mắt bạn không có nghĩa là nó không tồn tại, và sự phức tạp sinh ra bug (lỗi). Trong trường hợp của Go, ngôn ngữ này được thiết kế xoay quanh concurrency, vì vậy ngôn ngữ không mâu thuẫn với các concurrency primitive (các nguyên hàm đồng thời) mà nó cung cấp. Điều này có nghĩa là ít trở ngại hơn và ít bug hơn!

Một sự ánh xạ tự nhiên hơn tới không gian vấn đề là một lợi ích to lớn, nhưng nó cũng có một vài tác dụng phụ có lợi nữa. Runtime của Go tự động ghép kênh (multiplex) các goroutine lên các OS thread và quản lý việc lập lịch (scheduling) chúng giúp chúng ta. Điều này có nghĩa là có thể thực hiện các tối ưu hóa cho runtime mà chúng ta không phải thay đổi cách mình đã mô hình hóa vấn đề; đây chính là sự phân tách mối quan tâm (separation of concerns) kinh điển. Khi những tiến bộ trong parallelism được thực hiện, runtime của Go sẽ được cải thiện, và hiệu năng chương trình của bạn cũng vậy — tất cả đều miễn phí. Hãy để mắt đến các release note (ghi chú phát hành) của Go và thỉnh thoảng bạn sẽ thấy những điều như:

> Trong Go 1.5, thứ tự mà các goroutine được lập lịch đã được thay đổi.

Các tác giả của Go đang thực hiện những cải tiến ở hậu trường để làm cho chương trình của bạn chạy nhanh hơn.

Sự tách rời (decoupling) này giữa concurrency và parallelism còn có một lợi ích khác: bởi vì runtime của Go đang quản lý việc lập lịch các goroutine thay cho bạn, nó có thể tự nội quan (introspect) về những thứ như các goroutine đang bị block (chặn) trong khi chờ I/O và phân bổ lại OS thread một cách thông minh cho các goroutine không bị block. Điều này cũng làm tăng hiệu năng cho code của bạn. Chúng ta sẽ thảo luận thêm về những gì runtime của Go làm cho bạn trong Chương 6.

Một lợi ích nữa của sự ánh xạ tự nhiên hơn giữa không gian vấn đề và code Go là khả năng tăng lên đáng kể phần không gian vấn đề được mô hình hóa theo cách concurrent. Bởi vì các vấn đề mà chúng ta làm việc với tư cách là lập trình viên thường có bản chất concurrent nhiều hơn là không, nên chúng ta sẽ tự nhiên viết code concurrent ở mức độ chi tiết (granularity) tinh hơn so với mức mà có lẽ chúng ta sẽ viết trong các ngôn ngữ khác; ví dụ, nếu chúng ta quay lại với ví dụ web server, giờ đây chúng ta sẽ có một goroutine cho mỗi người dùng thay vì các kết nối được ghép kênh lên một thread pool. Mức độ chi tiết tinh hơn này giúp chương trình của chúng ta có thể mở rộng (scale) một cách động khi nó chạy, tới mức parallelism khả dĩ trên máy chủ (host) của chương trình — định luật Amdahl (Amdahl's law) đang phát huy tác dụng! Điều đó thật đáng kinh ngạc.

Và goroutine chỉ là một mảnh ghép của bức tranh. Các khái niệm khác từ CSP, là channel và câu lệnh select, cũng đem lại giá trị.

Channel, chẳng hạn, vốn dĩ có thể kết hợp (composable) được với các channel khác. Điều này làm cho việc viết các hệ thống lớn trở nên đơn giản hơn vì bạn có thể điều phối đầu vào từ nhiều subsystem (hệ thống con) bằng cách dễ dàng kết hợp đầu ra của chúng lại với nhau. Bạn có thể kết hợp các channel đầu vào với các timeout (thời gian chờ), cancellation (sự hủy bỏ), hoặc các thông điệp gửi tới những subsystem khác. Điều phối các mutex là một việc khó khăn hơn nhiều.

Câu lệnh select là phần bổ trợ cho channel của Go và là thứ giúp thực hiện tất cả những phần khó khăn của việc kết hợp các channel. Câu lệnh select cho phép bạn chờ đợi các sự kiện một cách hiệu quả, chọn một thông điệp từ các channel đang cạnh tranh nhau theo cách ngẫu nhiên đồng đều (uniform random), tiếp tục thực thi nếu không có thông điệp nào đang chờ, và còn nhiều hơn nữa.

Tấm thảm tuyệt vời gồm các primitive được lấy cảm hứng từ CSP này, cùng với runtime hỗ trợ nó, chính là những thứ tạo nên sức mạnh của Go. Chúng ta sẽ dành phần còn lại của cuốn sách để khám phá những thứ này hoạt động như thế nào, tại sao, và làm sao chúng ta có thể sử dụng chúng để viết ra những đoạn code tuyệt vời.


## Go's Philosophy on Concurrency (Triết lý của Go về Concurrency)

CSP đã và đang là một phần lớn trong những gì mà Go được thiết kế xoay quanh; tuy nhiên, Go cũng hỗ trợ những cách viết code concurrent (đồng thời) truyền thống hơn thông qua memory access synchronization (đồng bộ hóa truy cập bộ nhớ) và các primitive (nguyên thủy) đi kèm với kỹ thuật đó. Các struct và method trong package `sync` cùng các package khác cho phép bạn thực hiện các lock (khóa), tạo ra các pool tài nguyên (pool of resources), preempt (chiếm quyền điều phối) các goroutine, và nhiều hơn nữa.

Khả năng được lựa chọn giữa các CSP primitive và memory access synchronization này là điều tuyệt vời cho bạn, vì nó cho bạn thêm một chút quyền kiểm soát đối với phong cách viết code concurrent mà bạn chọn để giải quyết vấn đề, nhưng nó cũng có thể hơi gây bối rối. Những người mới đến với ngôn ngữ này thường có ấn tượng rằng phong cách concurrency theo kiểu CSP được xem là cách duy nhất và độc nhất để viết code concurrent trong Go. Chẳng hạn, trong tài liệu cho package `sync`, có nói rằng:

> Package `sync` cung cấp các synchronization primitive cơ bản như mutual exclusion lock (khóa loại trừ tương hỗ). Ngoài các kiểu `Once` và `WaitGroup` ra, hầu hết chúng được dự định dùng cho các thư viện routine ở mức thấp (low-level library routine). Synchronization ở mức cao hơn (higher-level synchronization) thì tốt hơn nên được thực hiện qua channel và communication (giao tiếp).

Trong language FAQ (câu hỏi thường gặp về ngôn ngữ), có nói rằng:

> Về vấn đề mutex, package `sync` có cài đặt chúng, nhưng chúng tôi hy vọng phong cách lập trình Go sẽ khuyến khích mọi người thử các kỹ thuật ở mức cao hơn (higher-level technique). Đặc biệt, hãy cân nhắc cấu trúc chương trình của bạn sao cho tại mỗi thời điểm chỉ có một goroutine duy nhất chịu trách nhiệm cho một mẩu dữ liệu cụ thể.
>
> Đừng giao tiếp bằng cách chia sẻ bộ nhớ. Thay vào đó, hãy chia sẻ bộ nhớ bằng cách giao tiếp. (Do not communicate by sharing memory. Instead, share memory by communicating.)

Cũng có vô số bài viết, bài giảng, và buổi phỏng vấn trong đó nhiều thành viên khác nhau của Go core team (nhóm nòng cốt của Go) cổ vũ cho phong cách CSP thay vì các primitive như `sync.Mutex`.

Vì thế, hoàn toàn có thể hiểu được nếu bạn bối rối không biết tại sao Go team lại quyết định phơi bày (expose) các memory access synchronization primitive ra ngoài làm gì. Điều có thể còn gây bối rối hơn nữa là bạn sẽ thấy các synchronization primitive xuất hiện phổ biến ngoài thực tế, thấy mọi người than phiền về việc lạm dụng channel, và đồng thời cũng nghe một số thành viên của Go team nói rằng dùng chúng cũng không sao. Dưới đây là một trích dẫn từ Go Wiki về vấn đề này:

> Một trong những phương châm (motto) của Go là "Hãy chia sẻ bộ nhớ bằng cách giao tiếp, đừng giao tiếp bằng cách chia sẻ bộ nhớ." ("Share memory by communicating, don't communicate by sharing memory.")
>
> Dù vậy, Go vẫn cung cấp các cơ chế locking truyền thống trong package `sync`. Hầu hết các vấn đề về locking đều có thể được giải quyết bằng cách dùng hoặc channel, hoặc các lock truyền thống.
>
> Vậy bạn nên dùng cái nào?
>
> Hãy dùng cái nào diễn đạt rõ ràng nhất (most expressive) và/hoặc đơn giản nhất (most simple).

Đó là lời khuyên hữu ích, và đây là một nguyên tắc chỉ dẫn (guideline) mà bạn thường thấy khi làm việc với Go, nhưng nó hơi mơ hồ. Làm sao chúng ta hiểu được thế nào là diễn đạt rõ ràng hơn và/hoặc đơn giản hơn? Chúng ta có thể dùng những tiêu chí nào? May mắn thay, có một số cột mốc chỉ đường (guidepost) mà chúng ta có thể dùng để giúp mình làm điều đúng đắn. Như chúng ta sẽ thấy, cách chúng ta có thể phân biệt phần lớn xuất phát từ chỗ chúng ta đang cố gắng quản lý concurrency của mình ở đâu: bên trong một phạm vi chặt chẽ và hẹp (internally to a tight scope), hay bên ngoài xuyên suốt toàn bộ hệ thống của chúng ta (externally throughout our system). Hình 2-1 liệt kê các cột mốc chỉ đường này thành một cây quyết định (decision tree).

_(Hình 2-1: Cây quyết định (Decision tree) giúp lựa chọn giữa CSP-style concurrency và memory access synchronization. Cây bắt đầu từ câu hỏi "Are you trying to transfer ownership of data?" (Bạn có đang cố chuyển giao quyền sở hữu dữ liệu không?) — nếu Yes thì dùng channel; nếu No thì sang "Are you trying to guard internal state of a struct?" (Bạn có đang cố bảo vệ trạng thái nội bộ của một struct không?) — nếu Yes thì dùng các primitive; nếu No thì sang "Are you trying to coordinate multiple pieces of logic?" (Bạn có đang cố phối hợp nhiều mảnh logic không?) — nếu Yes thì dùng channel; nếu No thì sang "Is it a performance-critical section?" (Đây có phải là một đoạn quan trọng về hiệu năng không?) — nếu Yes thì dùng các primitive, nếu No thì dùng channel.)_

Hãy đi qua từng điểm quyết định này, lần lượt từng cái một:

### Are you trying to transfer ownership of data? (Bạn có đang cố chuyển giao quyền sở hữu dữ liệu không?)

Nếu bạn có một mẩu code tạo ra một kết quả và muốn chia sẻ kết quả đó với một mẩu code khác, thì cái mà bạn đang thực sự làm chính là chuyển giao quyền sở hữu (ownership) của dữ liệu đó. Nếu bạn quen thuộc với khái niệm memory-ownership (quyền sở hữu bộ nhớ) trong các ngôn ngữ không hỗ trợ garbage collection (thu gom rác), thì đây cũng chính là ý tưởng đó: dữ liệu có một chủ sở hữu (owner), và một cách để làm cho các chương trình concurrent an toàn là đảm bảo rằng tại mỗi thời điểm chỉ có một concurrent context (ngữ cảnh đồng thời) duy nhất sở hữu dữ liệu. Channel giúp chúng ta giao tiếp khái niệm này bằng cách mã hóa ý định đó vào trong kiểu của channel (channel's type).

Một lợi ích lớn của việc làm như vậy là bạn có thể tạo ra các buffered channel (channel có vùng đệm) để cài đặt một hàng đợi trong bộ nhớ (in-memory queue) với chi phí rẻ, và nhờ đó tách rời (decouple) producer (bên sản xuất) khỏi consumer (bên tiêu thụ) của bạn. Một lợi ích khác là bằng cách dùng channel, bạn đã ngầm khiến cho code concurrent của mình có khả năng kết hợp (composable) với các code concurrent khác.

### Are you trying to guard internal state of a struct? (Bạn có đang cố bảo vệ trạng thái nội bộ của một struct không?)

Đây là một ứng viên tuyệt vời cho các memory access synchronization primitive, và là một chỉ báo khá mạnh cho thấy rằng bạn không nên dùng channel. Bằng cách dùng các memory access synchronization primitive, bạn có thể che giấu chi tiết cài đặt của việc locking critical section (đoạn găng) của mình khỏi những bên gọi (caller). Dưới đây là một ví dụ nhỏ về một kiểu vừa thread-safe (an toàn với thread), vừa không phơi bày sự phức tạp đó ra cho các bên gọi của nó:

```go
type Counter struct {
    mu    sync.Mutex
    value int
}

func (c *Counter) Increment() {
    c.mu.Lock()
    defer c.mu.Unlock()
    c.value++
}
```

Nếu bạn nhớ lại khái niệm atomicity (tính nguyên tử), chúng ta có thể nói rằng điều mà chúng ta đã làm ở đây là đã định nghĩa phạm vi của atomicity (scope of atomicity) cho kiểu `Counter`. Các lời gọi tới `Increment` có thể được xem là atomic (nguyên tử).

Hãy nhớ rằng từ khóa quan trọng ở đây là *internal* (nội bộ). Nếu bạn thấy mình đang phơi bày các lock ra bên ngoài một kiểu, thì điều này sẽ gây ra một dấu hiệu cảnh báo đỏ (red flag). Hãy cố gắng giữ cho các lock bị giới hạn trong một phạm vi từ vựng nhỏ (small lexical scope).

### Are you trying to coordinate multiple pieces of logic? (Bạn có đang cố phối hợp nhiều mảnh logic không?)

Hãy nhớ rằng channel vốn dĩ có khả năng kết hợp (composable) tốt hơn so với các memory access synchronization primitive. Việc có các lock rải rác khắp object-graph (đồ thị đối tượng) của bạn nghe như một cơn ác mộng, nhưng việc có các channel ở khắp mọi nơi lại là điều được mong đợi và được khuyến khích! Tôi có thể kết hợp (compose) các channel, nhưng tôi không thể dễ dàng kết hợp các lock hay các method trả về giá trị.

Bạn sẽ thấy việc kiểm soát độ phức tạp nảy sinh (emergent complexity) trong phần mềm của mình dễ dàng hơn nhiều nếu bạn dùng channel, là nhờ vào câu lệnh `select` của Go, và nhờ khả năng của channel trong việc đóng vai trò như các hàng đợi (queue) và được truyền đi xung quanh một cách an toàn. Nếu bạn thấy mình đang chật vật để hiểu xem code concurrent của mình hoạt động ra sao, tại sao một deadlock (bế tắc) hay race (đua tranh) lại đang xảy ra, và bạn đang dùng các primitive, thì đây có lẽ là một chỉ báo tốt cho thấy rằng bạn nên chuyển sang dùng channel.

### Is it a performance-critical section? (Đây có phải là một đoạn quan trọng về hiệu năng không?)

Điều này tuyệt đối không có nghĩa là, "Tôi muốn chương trình của mình có hiệu năng tốt, do đó tôi sẽ chỉ dùng mutex." Thay vào đó, nếu bạn có một đoạn trong chương trình mà bạn đã đo lường hiệu năng (profiled), và hóa ra nó là một điểm nghẽn (bottleneck) lớn chậm hơn phần còn lại của chương trình nhiều bậc độ lớn (orders of magnitude), thì việc dùng các memory access synchronization primitive có thể giúp đoạn găng (critical section) này hoạt động tốt dưới tải (under load). Lý do là bởi vì channel sử dụng memory access synchronization để vận hành, do đó chúng chỉ có thể chậm hơn mà thôi. Tuy nhiên, ngay cả trước khi cân nhắc điều này, một đoạn quan trọng về hiệu năng có thể đang ngụ ý rằng chúng ta cần phải tái cấu trúc (restructure) chương trình của mình.

Hy vọng rằng điều này mang lại một chút rõ ràng về việc khi nào nên tận dụng concurrency theo phong cách CSP, hay memory access synchronization. Còn có những pattern (mẫu) và thực hành khác hữu ích trong các ngôn ngữ sử dụng OS thread (thread của hệ điều hành) làm phương tiện trừu tượng hóa concurrency. Ví dụ, những thứ như thread pool (bể chứa thread) thường hay được nhắc tới. Bởi vì hầu hết các trừu tượng (abstraction) này được nhắm tới những điểm mạnh và điểm yếu của OS thread, một quy tắc kinh nghiệm (rule of thumb) tốt khi làm việc với Go là vứt bỏ các pattern này đi. Điều đó không có nghĩa là chúng hoàn toàn vô dụng, nhưng các trường hợp sử dụng (use case) chắc chắn bị giới hạn hơn nhiều trong Go. Hãy bám sát việc mô hình hóa không gian vấn đề (problem space) của bạn bằng các goroutine, dùng chúng để biểu diễn các phần concurrent trong luồng công việc (workflow) của bạn, và đừng ngại phóng khoáng khi khởi chạy chúng. Bạn có nhiều khả năng cần phải tái cấu trúc chương trình của mình hơn là khả năng bắt đầu chạm tới giới hạn trên về số lượng goroutine mà phần cứng của bạn có thể hỗ trợ.

Triết lý của Go về concurrency có thể được tóm gọn như thế này: hãy nhắm tới sự đơn giản, dùng channel khi có thể, và đối xử với các goroutine như một tài nguyên miễn phí (free resource).


