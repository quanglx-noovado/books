# Chương 17 · Testing for Reliability (Kiểm thử để đảm bảo độ tin cậy)

> Bản dịch tiếng Việt sách **"Site Reliability Engineering"** (Google, O'Reilly 2016). Dịch **đầy đủ, không lược bỏ** (đã qua verify đối chiếu); giữ nguyên thuật ngữ kỹ thuật/SRE tiếng Anh (testing, unit/integration/system test, canary, rollout, production test, coverage), kèm giải thích _in nghiêng_ ở chỗ cần ngữ cảnh. Dùng cho mục đích học cá nhân.



_Tác giả: Alex Perry và Max Luebbe_

_Biên tập: Diane Bates_

> _Nếu bạn chưa thử nó, hãy giả định rằng nó đang hỏng._
>
> _—Khuyết danh_

Một trong những trách nhiệm cốt lõi của Site Reliability Engineer (kỹ sư đảm bảo độ tin cậy của hệ thống) là định lượng mức độ tin tưởng (confidence) vào các hệ thống mà họ duy trì. SRE thực hiện nhiệm vụ này bằng cách điều chỉnh các kỹ thuật testing (kiểm thử) phần mềm kinh điển để áp dụng cho các hệ thống ở quy mô lớn.[^1] Mức độ tin tưởng có thể được đo lường bằng cả độ tin cậy (reliability) trong quá khứ lẫn độ tin cậy trong tương lai. Yếu tố thứ nhất được nắm bắt thông qua việc phân tích dữ liệu thu được từ việc monitoring (giám sát) hành vi của hệ thống trong lịch sử, trong khi yếu tố thứ hai được định lượng bằng cách đưa ra các dự đoán dựa trên dữ liệu về hành vi của hệ thống trong quá khứ. Để những dự đoán này đủ mạnh để trở nên hữu ích, một trong các điều kiện sau đây phải được thỏa mãn:

- Site (trang/dịch vụ) giữ nguyên hoàn toàn không thay đổi theo thời gian, không có bất kỳ software release (lần phát hành phần mềm) nào hay thay đổi nào trong đội máy chủ (server fleet), điều này có nghĩa là hành vi trong tương lai sẽ tương tự như hành vi trong quá khứ.
- Bạn có thể mô tả một cách chắc chắn tất cả các thay đổi đối với site, để việc phân tích có thể tính đến độ bất định (uncertainty) phát sinh từ mỗi thay đổi này.

Testing là cơ chế mà bạn dùng để chứng minh những vùng tương đương (equivalence) cụ thể khi các thay đổi xảy ra.[^2] Mỗi test mà pass (vượt qua) cả trước lẫn sau một thay đổi sẽ làm giảm độ bất định mà việc phân tích cần phải tính đến. Testing kỹ lưỡng giúp chúng ta dự đoán được độ tin cậy trong tương lai của một site nhất định với đủ chi tiết để thực sự hữu dụng trong thực tế.

Lượng testing mà bạn cần tiến hành phụ thuộc vào các yêu cầu về độ tin cậy đối với hệ thống của bạn. Khi tỷ lệ phần trăm codebase (mã nguồn) được test bao phủ tăng lên, bạn sẽ giảm được độ bất định cũng như mức suy giảm tiềm tàng về độ tin cậy gây ra bởi mỗi thay đổi. Độ bao phủ testing (testing coverage) đầy đủ có nghĩa là bạn có thể thực hiện nhiều thay đổi hơn trước khi độ tin cậy tụt xuống dưới một mức chấp nhận được. Nếu bạn thực hiện quá nhiều thay đổi quá nhanh, độ tin cậy dự đoán sẽ tiến gần đến giới hạn chấp nhận được. Tại thời điểm này, bạn có thể muốn ngừng thực hiện các thay đổi trong khi dữ liệu monitoring mới được tích lũy. Dữ liệu tích lũy này bổ sung cho độ bao phủ đã được test, qua đó xác nhận (validate) độ tin cậy đang được khẳng định cho các đường thực thi (execution path) đã được sửa đổi. Giả định rằng các client được phục vụ được phân bố một cách ngẫu nhiên [Woo96], thống kê lấy mẫu (sampling statistics) có thể ngoại suy từ các metric (chỉ số) được giám sát để xác định liệu hành vi tổng hợp có đang sử dụng các đường thực thi mới hay không. Những số liệu thống kê này giúp xác định những vùng cần được test tốt hơn hoặc cần được trang bị bổ sung (retrofitting) theo cách khác.

> _**Giải thích:** "Đường thực thi mới" (new execution path) là các nhánh code mới được chạy sau khi có thay đổi. Ý ở đây là: thay vì test thủ công mọi nhánh, ta có thể quan sát traffic thật của người dùng — nếu thống kê cho thấy người dùng đang chạm vào những nhánh code mới mà ta chưa test kỹ, thì đó chính là chỗ cần ưu tiên bổ sung test._

## Mối quan hệ giữa Testing và Mean Time to Repair (Relationships Between Testing and Mean Time to Repair)

Việc pass một test hay một loạt test không nhất thiết chứng minh được độ tin cậy. Tuy nhiên, những test đang fail (thất bại) thì nhìn chung chứng minh được sự vắng mặt của độ tin cậy.

Một hệ thống monitoring có thể phát hiện ra các bug, nhưng chỉ nhanh bằng tốc độ mà đường ống báo cáo (reporting pipeline) có thể phản ứng. Mean Time to Repair (MTTR — thời gian sửa lỗi trung bình) đo lường thời gian mà đội vận hành (operations team) cần để sửa một bug, dù là thông qua một lần rollback (quay lui phiên bản) hay một hành động khác.

Một hệ thống testing hoàn toàn có thể phát hiện một bug với MTTR bằng không (zero MTTR). Zero MTTR xảy ra khi một system-level test (test ở cấp hệ thống) được áp dụng lên một subsystem (hệ thống con), và test đó phát hiện đúng chính xác vấn đề mà monitoring sẽ phát hiện. Một test như vậy cho phép chặn lại lần push (đẩy mã/phát hành) để bug không bao giờ lọt tới production (môi trường vận hành thật) — mặc dù nó vẫn cần được sửa trong mã nguồn. Việc sửa các bug zero MTTR bằng cách chặn một lần push vừa nhanh vừa tiện lợi. Càng phát hiện được nhiều bug với zero MTTR, thì Mean Time Between Failures (MTBF — thời gian trung bình giữa các lần hỏng) mà người dùng của bạn trải nghiệm càng cao.

Khi MTBF tăng lên nhờ testing tốt hơn, các developer (lập trình viên) sẽ được khuyến khích phát hành tính năng nhanh hơn. Tất nhiên, một số trong các tính năng này sẽ có bug. Các bug mới dẫn đến một sự điều chỉnh ngược lại đối với tốc độ phát hành (release velocity) khi những bug này được tìm ra và sửa chữa.

Các tác giả viết về software testing phần lớn đều nhất trí với nhau về độ bao phủ (coverage) nào là cần thiết. Hầu hết các bất đồng quan điểm bắt nguồn từ thuật ngữ mâu thuẫn nhau, từ việc nhấn mạnh khác nhau về tác động của testing trong từng giai đoạn của vòng đời phần mềm (software lifecycle), hoặc từ những đặc thù của các hệ thống mà họ đã tiến hành testing. Để xem một thảo luận về testing tại Google nói chung, hãy tham khảo [Whi12]. Các phần sau đây sẽ quy định cách mà các thuật ngữ liên quan đến software testing được sử dụng trong chương này.

## Các loại Software Testing (Types of Software Testing)

Các test phần mềm về cơ bản được chia thành hai nhóm: truyền thống (traditional) và production. Các test truyền thống phổ biến hơn trong quá trình phát triển phần mềm nhằm đánh giá tính đúng đắn (correctness) của phần mềm ở chế độ offline, trong lúc phát triển. Các production test được thực hiện trên một dịch vụ web đang chạy thực (live) để đánh giá xem một hệ thống phần mềm đã được triển khai (deployed) có đang hoạt động đúng hay không.

## Các test truyền thống (Traditional Tests)

Như được thể hiện trong Hình 17-1, software testing truyền thống bắt đầu với các unit test (test đơn vị). Việc testing cho những chức năng phức tạp hơn được xếp chồng lên trên các unit test.

_(Hình 17-1: Hệ thống phân cấp của các test truyền thống)_

### Unit tests (Test đơn vị)

Unit test là hình thức software testing nhỏ nhất và đơn giản nhất. Các test này được sử dụng để đánh giá tính đúng đắn của một đơn vị phần mềm có thể tách rời (separable unit), chẳng hạn như một class hoặc một function, một cách độc lập với hệ thống phần mềm lớn hơn chứa đơn vị đó. Unit test cũng được dùng như một dạng đặc tả (specification) để bảo đảm rằng một function hay module thực hiện chính xác hành vi mà hệ thống yêu cầu. Unit test thường được dùng để giới thiệu các khái niệm về test-driven development (phát triển hướng kiểm thử).

### Integration tests (Test tích hợp)

Các thành phần phần mềm đã pass được unit test riêng lẻ sẽ được lắp ráp lại thành các thành phần lớn hơn. Sau đó, các kỹ sư chạy một integration test trên thành phần đã được lắp ráp để xác minh rằng nó hoạt động đúng. Dependency injection (tiêm phụ thuộc), được thực hiện bằng các công cụ như Dagger,[^3] là một kỹ thuật cực kỳ mạnh mẽ để tạo ra các mock (đối tượng giả lập) cho những phụ thuộc (dependency) phức tạp, nhờ đó kỹ sư có thể test một thành phần một cách gọn gàng. Một ví dụ phổ biến về dependency injection là thay thế một cơ sở dữ liệu có trạng thái (stateful database) bằng một mock nhẹ với hành vi được đặc tả chính xác.

### System tests (Test hệ thống)

System test là loại test ở quy mô lớn nhất mà các kỹ sư chạy đối với một hệ thống chưa được triển khai (undeployed). Tất cả các module thuộc về một thành phần cụ thể, chẳng hạn như một server đã pass các integration test, được lắp ráp lại thành hệ thống. Sau đó kỹ sư test chức năng đầu-cuối (end-to-end) của hệ thống. System test có nhiều dạng khác nhau:

Smoke tests (Test khói)
: Smoke test, trong đó các kỹ sư test những hành vi rất đơn giản nhưng có tính then chốt, nằm trong số những loại system test đơn giản nhất. Smoke test còn được gọi là sanity testing (kiểm tra tính hợp lý), và phục vụ mục đích cắt mạch ngắn (short-circuit) để tránh phải chạy thêm những test khác tốn kém hơn.

Performance tests (Test hiệu năng)
: Một khi tính đúng đắn cơ bản đã được thiết lập qua một smoke test, một bước tiếp theo thường gặp là viết một biến thể khác của system test để bảo đảm rằng hiệu năng (performance) của hệ thống giữ ở mức chấp nhận được trong suốt vòng đời của nó. Bởi vì thời gian phản hồi (response time) của các phụ thuộc hoặc các yêu cầu về tài nguyên (resource requirement) có thể thay đổi đáng kể trong quá trình phát triển, một hệ thống cần được test để bảo đảm rằng nó không trở nên chậm dần đi mà không ai để ý (trước khi nó được phát hành tới người dùng). Ví dụ, một chương trình nhất định có thể tiến hóa đến mức cần 32 GB bộ nhớ trong khi trước đây nó chỉ cần 8 GB, hoặc thời gian phản hồi 10 ms có thể biến thành 50 ms, rồi thành 100 ms. Một performance test bảo đảm rằng theo thời gian, một hệ thống không bị suy giảm (degrade) hoặc trở nên quá tốn kém.

Regression tests (Test hồi quy)
: Một loại system test khác liên quan đến việc ngăn các bug lén quay trở lại codebase. Regression test có thể được ví như một phòng trưng bày những con bug "đầu trộm đuôi cướp" mà trong lịch sử đã từng khiến hệ thống hỏng hoặc cho ra kết quả sai. Bằng cách ghi lại (document) những bug này dưới dạng các test ở cấp hệ thống hoặc cấp tích hợp, các kỹ sư khi tái cấu trúc (refactoring) codebase có thể chắc chắn rằng họ không vô tình đưa trở lại những bug mà họ đã từng bỏ ra thời gian và công sức để loại bỏ.

Điều quan trọng cần lưu ý là các test đều có chi phí (cost), xét cả về mặt thời gian lẫn tài nguyên tính toán. Ở một thái cực, unit test rất rẻ ở cả hai khía cạnh này, vì chúng thường có thể hoàn thành trong vài mili-giây trên những tài nguyên sẵn có của một chiếc laptop. Ở thái cực còn lại, việc dựng lên một server hoàn chỉnh với các phụ thuộc cần thiết (hoặc các mock tương đương) để chạy các test liên quan có thể tốn nhiều thời gian hơn đáng kể — từ vài phút đến nhiều giờ — và có thể đòi hỏi tài nguyên tính toán chuyên dụng. Việc luôn ý thức về những chi phí này là điều thiết yếu đối với năng suất của developer, đồng thời cũng khuyến khích việc sử dụng tài nguyên testing một cách hiệu quả hơn.

[^1]: Chương này giải thích cách tối đa hóa giá trị thu được từ việc đầu tư công sức kỹ thuật vào testing. Một khi một kỹ sư đã định nghĩa các test phù hợp (cho một hệ thống nhất định) theo một cách tổng quát hóa, thì phần công việc còn lại là chung cho tất cả các đội SRE và do đó có thể được coi là hạ tầng dùng chung (shared infrastructure). Hạ tầng đó bao gồm một bộ lập lịch (scheduler) — để chia sẻ các tài nguyên đã được phân bổ ngân sách (budgeted resources) giữa các dự án vốn không liên quan đến nhau — và các bộ thực thi (executor) — vốn sandbox (cô lập) các test binary để ngăn chúng bị coi là đáng tin cậy. Mỗi một trong hai thành phần hạ tầng này có thể được coi là một dịch vụ thông thường do SRE hỗ trợ (rất giống với storage ở quy mô cluster), và do đó sẽ không được bàn thêm ở đây.

[^2]: Để đọc thêm về tính tương đương (equivalence), xem http://stackoverflow.com/questions/1909280/equivalence-class-testing-vs-boundary-value-testing.

[^3]: Xem https://google.github.io/dagger/.


## Production Tests (Test trên môi trường production)

Production test (kiểm thử trên môi trường production) tương tác với một hệ thống production đang chạy thật (live), khác với hệ thống nằm trong một môi trường testing biệt lập (hermetic — kín, cô lập hoàn toàn khỏi thế giới bên ngoài). Những test này về nhiều mặt tương tự với black-box monitoring (giám sát kiểu hộp đen — xem Chương 6), và vì thế đôi khi được gọi là black-box testing (kiểm thử hộp đen). Production test là thiết yếu để vận hành một dịch vụ production đáng tin cậy.

### Rollouts Entangle Tests (Quá trình rollout làm vướng víu các test)

Người ta thường nói rằng testing được (hoặc nên được) thực hiện trong một môi trường hermetic [Nar12]. Phát biểu này hàm ý rằng production thì không hermetic. Tất nhiên, production thường không hermetic, bởi vì nhịp độ rollout (triển khai phát hành) tạo ra những thay đổi trực tiếp (live) lên môi trường production theo từng phần nhỏ và được hiểu rõ.

Để quản lý sự bất định và che giấu rủi ro khỏi người dùng, các thay đổi có thể không được đẩy lên live theo đúng thứ tự mà chúng được thêm vào source control (hệ thống quản lý phiên bản mã nguồn). Rollout thường diễn ra theo nhiều giai đoạn (stages), sử dụng những cơ chế dần dần xáo trộn người dùng qua lại, kèm theo monitoring (giám sát) tại mỗi giai đoạn để bảo đảm rằng môi trường mới không gặp phải những vấn đề đã được dự đoán trước nhưng vẫn ngoài mong đợi. Kết quả là, toàn bộ môi trường production một cách có chủ ý không đại diện cho bất kỳ phiên bản cụ thể nào của một binary đã được check-in vào source control.

Source control hoàn toàn có thể chứa nhiều hơn một phiên bản của cùng một binary cùng với file cấu hình (configuration file) đi kèm của nó đang chờ được đưa lên live. Kịch bản này có thể gây ra vấn đề khi các test được tiến hành trên môi trường live. Ví dụ, test có thể dùng phiên bản mới nhất của một file cấu hình nằm trong source control đi kèm với một phiên bản binary cũ hơn đang chạy live. Hoặc nó có thể test một phiên bản cũ hơn của file cấu hình và tìm thấy một bug đã được sửa trong một phiên bản mới hơn của file đó.

Tương tự, một system test (kiểm thử hệ thống) có thể dùng các file cấu hình để lắp ráp các module của nó trước khi chạy test. Nếu test pass (đạt), nhưng phiên bản của nó lại là phiên bản mà configuration test (bàn đến ở mục sau) bị fail (thất bại), thì kết quả của test là hợp lệ về mặt hermetic, nhưng không hợp lệ về mặt vận hành (operationally). Một kết cục như vậy là bất tiện.

#### Configuration test (Test cấu hình)

Tại Google, các cấu hình của web service được mô tả trong những file được lưu trong hệ thống version control của chúng tôi. Với mỗi file cấu hình, một configuration test riêng sẽ kiểm tra production để xem một binary cụ thể thực sự được cấu hình như thế nào, và báo cáo các sai khác (discrepancies) so với file đó. Những test như vậy về bản chất là không hermetic, vì chúng hoạt động bên ngoài sandbox của hạ tầng testing.

Configuration test được build và test cho một phiên bản cụ thể của file cấu hình đã được check-in. Việc so sánh xem phiên bản nào của test đang pass so với phiên bản mục tiêu cho việc tự động hóa sẽ ngầm cho biết production thực tế hiện đang tụt lại sau công việc kỹ thuật đang diễn ra (ongoing engineering work) xa đến mức nào.

Những configuration test phi-hermetic này có xu hướng đặc biệt giá trị khi là một phần của giải pháp distributed monitoring (giám sát phân tán), vì mẫu hình pass/fail trải khắp production có thể nhận diện được những đường đi (paths) xuyên qua service stack (chồng dịch vụ) mà ở đó không có những tổ hợp hợp lý của các cấu hình cục bộ. Các quy tắc (rules) của giải pháp monitoring sẽ cố gắng đối chiếu các đường đi của những request người dùng thực tế (lấy từ trace log — nhật ký truy vết) với tập các đường đi không mong muốn đó. Bất kỳ kết quả khớp nào do các rule tìm thấy đều trở thành alert (cảnh báo) rằng các release và/hoặc push đang diễn ra không an toàn và cần có hành động khắc phục.

Configuration test có thể rất đơn giản khi quá trình triển khai (deployment) production sử dụng đúng nội dung file đó và cung cấp một truy vấn real-time để lấy về một bản sao của nội dung. Trong trường hợp này, mã test chỉ đơn giản phát ra truy vấn đó và diff (so sánh chênh lệch) phản hồi với file. Các test trở nên phức tạp hơn khi cấu hình rơi vào một trong các tình huống sau:

- Ngầm gộp vào các giá trị mặc định (defaults) được build sẵn bên trong binary (nghĩa là kết quả là các test phải được đánh phiên bản riêng)
- Đi qua một preprocessor (bộ tiền xử lý) như bash để biến thành các cờ dòng lệnh (command-line flags) (khiến các test phải chịu tác động của các quy tắc khai triển — expansion rules)
- Chỉ định ngữ cảnh hành vi (behavioral context) cho một runtime dùng chung (khiến các test phụ thuộc vào lịch release của runtime đó)

#### Stress test (Test chịu tải / kiểm thử áp lực)

Để vận hành một hệ thống một cách an toàn, SRE cần hiểu được các giới hạn của cả hệ thống lẫn các thành phần của nó. Trong nhiều trường hợp, các thành phần riêng lẻ không suy giảm một cách "mượt mà" (gracefully degrade) khi vượt qua một ngưỡng nào đó — mà thay vào đó, chúng fail một cách thảm khốc (catastrophically fail). Kỹ sư dùng stress test để tìm ra các giới hạn trên một web service. Stress test trả lời những câu hỏi như:

- Một database có thể đầy đến mức nào trước khi các thao tác write (ghi) bắt đầu fail?
- Có thể gửi bao nhiêu truy vấn mỗi giây tới một application server trước khi nó bị quá tải, khiến các request fail?

#### Canary test (Test canary)

Canary test rõ ràng đang vắng mặt một cách dễ nhận thấy khỏi danh sách các production test này. Thuật ngữ canary (chim hoàng yến) bắt nguồn từ cụm "canary in a coal mine" (chim hoàng yến trong hầm mỏ than), ám chỉ việc dùng một con chim sống để phát hiện khí độc trước khi con người bị nhiễm độc.

Để tiến hành một canary test, một tập con (subset) các server được nâng cấp (upgrade) lên một phiên bản hoặc cấu hình mới rồi để yên trong một giai đoạn ấp ủ (incubation period). Nếu không có biến động (variance) bất ngờ nào xảy ra, việc release tiếp tục và phần còn lại của các server được nâng cấp theo kiểu tăng dần (progressive).⁴ Nếu có gì đó trục trặc, đúng server đã bị thay đổi đó có thể được revert (hoàn nguyên) nhanh chóng về một trạng thái tốt đã biết (known good state). Chúng tôi thường gọi giai đoạn ấp ủ của server đã được nâng cấp là "baking the binary" (ủ/nướng binary cho chín).

Canary test không thực sự là một test; đúng hơn, nó là một dạng nghiệm thu của người dùng (user acceptance) có cấu trúc. Trong khi configuration test và stress test xác nhận sự tồn tại của một điều kiện cụ thể trên phần mềm có tính tất định (deterministic software), thì canary test mang tính ad hoc (tùy biến tại chỗ) hơn. Nó chỉ phơi bày đoạn mã đang được kiểm thử trước lưu lượng (traffic) production live ít dự đoán được hơn, và do đó, nó không hoàn hảo và không phải lúc nào cũng bắt được các lỗi (fault) mới được đưa vào.

Để đưa ra một ví dụ cụ thể về cách một canary có thể diễn ra: hãy xét một fault tiềm ẩn cho trước, tương đối hiếm khi tác động đến traffic người dùng và đang được triển khai cùng với một rollout nâng cấp theo hàm mũ (exponential). Chúng ta kỳ vọng một số lượng tích lũy (cumulative number) các biến động được báo cáo ngày càng tăng C<sub>U</sub> = R<sup>K</sup>, trong đó R là tốc độ của các báo cáo đó, U là bậc (order) của fault (định nghĩa ở phần sau), và K là khoảng thời gian mà trong đó traffic tăng lên gấp e lần, tức 172%.⁵

Để tránh tác động đến người dùng, một rollout kích hoạt những biến động không mong muốn cần được rollback (cuộn ngược lại) nhanh chóng về cấu hình trước đó. Trong khoảng thời gian ngắn mà tự động hóa cần để quan sát các biến động và phản ứng, nhiều khả năng sẽ có thêm vài báo cáo nữa được sinh ra. Một khi mọi thứ đã lắng xuống, các báo cáo này có thể ước lượng cả số lượng tích lũy C lẫn tốc độ R.

Lấy thương và hiệu chỉnh theo K cho ta một ước lượng của U, tức bậc của fault tiềm ẩn.⁶ Một vài ví dụ:

- U=1: Request của người dùng gặp phải đoạn mã đơn giản là bị hỏng (broken).

- U=2: Request của người dùng này làm hỏng dữ liệu một cách ngẫu nhiên, dữ liệu mà một request của người dùng trong tương lai có thể nhìn thấy.
- U=3: Dữ liệu bị hỏng ngẫu nhiên đó đồng thời lại là một định danh (identifier) hợp lệ cho một request trước đó.

Hầu hết các bug đều có bậc một (order one): chúng tăng tuyến tính (scale linearly) theo lượng traffic người dùng [Per07]. Bạn nhìn chung có thể truy ra các bug này bằng cách chuyển log của tất cả những request có phản hồi bất thường thành các regression test (kiểm thử hồi quy) mới. Chiến lược này không hiệu quả với các bug bậc cao hơn; một request liên tục fail nếu tất cả các request đứng trước nó được thử theo đúng thứ tự sẽ bỗng nhiên pass nếu bỏ bớt một số request. Việc bắt được những bug bậc cao hơn này trong lúc release là quan trọng, bởi vì nếu không, khối lượng công việc vận hành (operational workload) có thể tăng lên rất nhanh.

Ghi nhớ động lực học (dynamics) của bug bậc cao so với bậc thấp, khi bạn đang dùng một chiến lược rollout theo hàm mũ, thì không cần thiết phải cố đạt được sự công bằng (fairness) giữa các phần (fractions) của traffic người dùng. Miễn là mỗi phương pháp dùng để xác lập một phần đều sử dụng cùng một khoảng K, thì ước lượng của U sẽ vẫn hợp lệ, dù bạn chưa thể xác định được phương pháp nào là yếu tố then chốt làm lộ ra fault. Việc dùng nhiều phương pháp theo trình tự trong khi cho phép một chút chồng lấn (overlap) sẽ giữ cho giá trị của K nhỏ. Chiến lược này tối thiểu hóa tổng số biến động hiển thị-với-người-dùng (user-visible variances) C trong khi vẫn cho phép một ước lượng sớm của U (tất nhiên là hy vọng bằng 1).

### Creating a Test and Build Environment (Tạo môi trường test và build)

Mặc dù sẽ rất tuyệt nếu ngay từ ngày đầu của một dự án ta đã nghĩ tới những loại test và kịch bản hỏng (failure scenarios) này, nhưng thường thì SRE gia nhập một đội phát triển (developer team) khi một dự án đã đang tiến triển khá xa rồi — sau khi mô hình nghiên cứu (research model) của dự án đã được kiểm chứng, sau khi thư viện của nó đã chứng minh được rằng thuật toán nền tảng của dự án có khả năng scale (mở rộng quy mô), hoặc có lẽ là khi tất cả các bản mock (mô phỏng phác thảo) của giao diện người dùng cuối cùng cũng được chấp nhận. Codebase (mã nguồn nền tảng) của đội vẫn còn là một nguyên mẫu (prototype) và testing toàn diện thì chưa được thiết kế hay triển khai. Trong những tình huống như vậy, nỗ lực testing của bạn nên bắt đầu từ đâu? Việc tiến hành unit test (kiểm thử đơn vị) cho mọi hàm và lớp (class) then chốt là một viễn cảnh hoàn toàn quá sức nếu mức độ bao phủ test (test coverage) hiện tại đang thấp hoặc không tồn tại. Thay vào đó, hãy bắt đầu với loại testing mang lại tác động lớn nhất với nỗ lực nhỏ nhất.

Bạn có thể khởi đầu cách tiếp cận của mình bằng việc đặt những câu hỏi sau:

- Bạn có thể ưu tiên hóa (prioritize) codebase theo cách nào không? Mượn một kỹ thuật từ phát triển tính năng và quản lý dự án: nếu mọi task đều được ưu tiên cao, thì chẳng task nào được ưu tiên cao cả. Bạn có thể xếp hạng tuần tự (stack-rank) các thành phần của hệ thống bạn đang test theo một thước đo tầm quan trọng nào đó không?
- Có những hàm hay lớp cụ thể nào tuyệt đối mang tính sống còn về sứ mệnh (mission-critical) hoặc sống còn về kinh doanh (business-critical) không? Ví dụ, mã liên quan tới billing (tính tiền/lập hóa đơn) thường mang tính business-critical. Mã billing cũng thường có thể tách bạch (separable) gọn gàng khỏi các phần khác của hệ thống.

- Những API nào mà các đội khác đang tích hợp (integrating against) vào? Ngay cả loại sự cố hỏng hóc (breakage) không bao giờ vượt qua được release testing để đến tay người dùng cũng có thể cực kỳ tai hại nếu nó làm rối trí một đội phát triển khác, khiến họ viết ra những client sai (hoặc thậm chí chỉ là chưa tối ưu) cho API của bạn.

Việc ship (xuất bản, đưa ra) phần mềm rõ ràng đang bị hỏng nằm trong số những tội lỗi tày đình nhất của một developer. Chỉ cần ít công sức để tạo ra một loạt smoke test (kiểm thử khói — kiểm tra nhanh các chức năng cơ bản nhất) chạy cho mỗi lần release. Loại bước đi đầu tiên ít-nỗ-lực-tác-động-cao này có thể dẫn tới phần mềm được test kỹ và đáng tin cậy.

Một cách để xây dựng một văn hóa testing vững mạnh⁷ là bắt đầu ghi lại (document) tất cả các bug được báo cáo dưới dạng các test case (ca kiểm thử). Nếu mọi bug đều được chuyển thành một test, thì mỗi test ban đầu lẽ ra phải fail vì bug chưa được sửa. Khi các kỹ sư sửa các bug, phần mềm sẽ pass test và bạn đang trên con đường phát triển một bộ regression test (regression test suite) toàn diện.

Một nhiệm vụ then chốt khác để tạo ra phần mềm được test kỹ là thiết lập một hạ tầng testing (testing infrastructure). Nền móng cho một hạ tầng testing vững mạnh là một hệ thống source control có đánh phiên bản (versioned), theo dõi mọi thay đổi đối với codebase.

Một khi source control đã sẵn sàng, bạn có thể thêm vào một hệ thống continuous build (build liên tục) — hệ thống này build phần mềm và chạy các test mỗi khi mã được submit (đệ trình). Chúng tôi nhận thấy sẽ tối ưu nếu hệ thống build thông báo cho các kỹ sư ngay khoảnh khắc một thay đổi làm hỏng một dự án phần mềm. Dù có nguy cơ nghe có vẻ hiển nhiên, điều thiết yếu là phiên bản mới nhất của một dự án phần mềm trong source control phải hoạt động hoàn toàn trọn vẹn. Khi hệ thống build thông báo cho các kỹ sư về đoạn mã bị hỏng, họ nên gác lại tất cả các task khác và ưu tiên sửa vấn đề. Việc đối xử với các khiếm khuyết (defects) nghiêm túc đến mức này là phù hợp vì một vài lý do:

- Thường thì việc sửa cái đã hỏng sẽ khó hơn nếu có thêm những thay đổi vào codebase sau khi khiếm khuyết được đưa vào.
- Phần mềm bị hỏng làm chậm cả đội lại vì họ buộc phải làm việc vòng tránh (work around) chỗ hỏng đó.
- Các nhịp độ release, chẳng hạn như build hằng đêm (nightly) và build hằng tuần (weekly), mất đi giá trị của chúng.
- Khả năng của đội trong việc đáp ứng một yêu cầu release khẩn cấp (ví dụ, để phản ứng với việc công bố một lỗ hổng bảo mật — security vulnerability disclosure) trở nên phức tạp và khó khăn hơn nhiều.

Các khái niệm về tính ổn định (stability) và tính linh hoạt nhanh nhạy (agility) theo truyền thống là căng thẳng đối nghịch nhau trong thế giới của SRE. Gạch đầu dòng cuối cùng đưa ra một trường hợp thú vị, nơi mà stability thực ra lại thúc đẩy agility. Khi bản build vững chắc và đáng tin cậy một cách có thể dự đoán được, các developer có thể lặp (iterate) nhanh hơn!

Một số hệ thống build như Bazel⁸ có những tính năng giá trị cho phép kiểm soát chính xác hơn đối với việc testing. Ví dụ, Bazel tạo ra các đồ thị phụ thuộc (dependency graphs) cho các dự án phần mềm. Khi một thay đổi được thực hiện trên một file, Bazel chỉ build lại phần của phần mềm phụ thuộc vào file đó. Những hệ thống như vậy cung cấp các bản build có thể tái lập (reproducible builds). Thay vì chạy tất cả các test ở mỗi lần submit, các test chỉ chạy cho đoạn mã đã thay đổi. Kết quả là, các test thực thi rẻ hơn và nhanh hơn.

Có nhiều loại công cụ giúp bạn định lượng và trực quan hóa mức độ bao phủ test (test coverage) mà bạn cần [Cra10]. Hãy dùng những công cụ này để định hình trọng tâm cho việc testing của bạn: hãy tiếp cận viễn cảnh tạo ra mã được test kỹ như một dự án kỹ thuật (engineering project) chứ không phải một bài tập tư duy mang tính triết lý. Thay vì lặp đi lặp lại câu kinh nhật tụng mơ hồ "Chúng ta cần thêm nhiều test", hãy đặt ra các mục tiêu và thời hạn (deadlines) rõ ràng.

Hãy nhớ rằng không phải mọi phần mềm đều được sinh ra như nhau. Các hệ thống sống-còn-về-sinh-mạng (life-critical) hoặc sống-còn-về-doanh-thu (revenue-critical) đòi hỏi mức độ chất lượng và bao phủ test cao hơn đáng kể so với một script phi-production có vòng đời sử dụng ngắn ngủi.

---

⁴ Một quy tắc kinh nghiệm (rule of thumb) chuẩn là bắt đầu bằng việc để release tác động lên 0,1% traffic người dùng, rồi nhân lên theo bậc độ lớn (orders of magnitude) sau mỗi 24 giờ, đồng thời thay đổi vị trí địa lý của các server đang được nâng cấp (sau đó ngày 2: 1%, ngày 3: 10%, ngày 4: 100%).

⁵ Chẳng hạn, giả sử một khoảng 24 giờ tăng trưởng theo hàm mũ liên tục giữa 1% và 10%, thì K = 86400 / ln(0,10 / 0,01) = 37523 giây, tức khoảng 10 giờ 25 phút.

⁶ Ở đây chúng tôi dùng từ order (bậc) theo nghĩa "bậc độ phức tạp" trong ký hiệu O-lớn (big O notation). Để có thêm ngữ cảnh, xem https://en.wikipedia.org/wiki/Big_O_notation.

⁷ Về chủ đề này, chúng tôi rất khuyến nghị đọc [Bla14] của Mike Bland, một cựu đồng nghiệp và cựu nhân viên Google của chúng tôi.

⁸ Bazel: xem https://bazel.io.


## Testing at Scale (Kiểm thử ở quy mô lớn)

Bây giờ chúng ta đã nắm được những điều cơ bản về testing (kiểm thử), hãy cùng xem xét cách SRE áp dụng góc nhìn hệ thống (systems perspective) vào testing để thúc đẩy độ tin cậy (reliability) ở quy mô lớn.

Một unit test (kiểm thử đơn vị) nhỏ có thể có một danh sách dependency (phụ thuộc) ngắn: một file mã nguồn, thư viện testing, các thư viện runtime, trình biên dịch, và phần cứng cục bộ đang chạy các test. Một môi trường testing vững chắc đòi hỏi rằng mỗi dependency đó phải có test coverage (độ phủ kiểm thử) riêng, với các test xử lý cụ thể những use case (trường hợp sử dụng) mà các phần khác của môi trường kỳ vọng. Nếu phần triển khai của unit test đó phụ thuộc vào một đường thực thi mã (code path) bên trong một thư viện runtime mà không có test coverage, thì một thay đổi không liên quan trong môi trường9 có thể khiến unit test luôn vượt qua kiểm thử, bất kể có lỗi nào trong đoạn mã đang được kiểm thử.

Ngược lại, một release test (kiểm thử bản phát hành) có thể phụ thuộc vào nhiều phần đến mức nó có một dependency bắc cầu (transitive dependency) lên mọi object trong kho mã nguồn (code repository). Nếu test này phụ thuộc vào một bản sao sạch của môi trường production, thì về nguyên tắc, mỗi bản vá nhỏ đòi hỏi phải thực hiện một vòng lặp khôi phục sau thảm họa (disaster recovery) đầy đủ. Các môi trường testing thực tế cố gắng chọn các điểm rẽ nhánh (branch point) giữa các phiên bản và các lần merge (gộp mã). Làm như vậy giải quyết được lượng bất định phụ thuộc (dependent uncertainty) tối đa với số vòng lặp tối thiểu. Tất nhiên, khi một vùng bất định được phân giải thành một lỗi, bạn cần chọn thêm các điểm rẽ nhánh.

## Testing Scalable Tools (Kiểm thử các công cụ có khả năng mở rộng)

Vì là các phần mềm, các tool (công cụ) của SRE cũng cần được testing.10 Các tool do SRE phát triển có thể thực hiện những tác vụ như sau:

- Truy xuất và lan truyền các chỉ số hiệu năng của database (cơ sở dữ liệu)
- Dự đoán các chỉ số mức sử dụng (usage metrics) để lập kế hoạch cho các rủi ro về capacity (năng lực phục vụ)
- Tái cấu trúc (refactoring) dữ liệu bên trong một bản sao (replica) của dịch vụ mà người dùng không truy cập được
- Thay đổi các file trên một máy chủ

Các tool của SRE có hai đặc điểm chung:

- Tác dụng phụ (side effect) của chúng nằm trong phạm vi của API chính dòng (mainstream API) đã được kiểm thử
- Chúng được cô lập khỏi production hướng tới người dùng (user-facing) bởi một hàng rào kiểm định và phát hành (validation and release barrier) sẵn có

## Barrier Defenses Against Risky Software (Phòng thủ bằng hàng rào chống lại phần mềm rủi ro)

Phần mềm vượt qua (bypass) API thông thường vốn đã được kiểm thử kỹ lưỡng (kể cả khi nó làm vậy vì một mục đích chính đáng) có thể gây ra thảm họa cho một dịch vụ đang chạy (live service). Ví dụ, một bản triển khai database engine (động cơ cơ sở dữ liệu) có thể cho phép quản trị viên tạm thời tắt các transaction (giao dịch) nhằm rút ngắn các cửa sổ bảo trì (maintenance window). Nếu bản triển khai này được phần mềm cập nhật theo lô (batch update) sử dụng, thì sự cô lập (isolation) đối với người dùng có thể bị mất nếu tiện ích đó vô tình bị khởi chạy nhắm vào một replica hướng tới người dùng. Hãy tránh nguy cơ gây thảm họa này bằng thiết kế:

1. Dùng một tool riêng để đặt một hàng rào (barrier) trong cấu hình replication (sao chép dữ liệu) sao cho replica đó không thể vượt qua health check (kiểm tra tình trạng hoạt động) của nó. Kết quả là replica đó không được phát hành cho người dùng.
2. Cấu hình phần mềm rủi ro để kiểm tra hàng rào này khi khởi động. Chỉ cho phép phần mềm rủi ro truy cập các replica không khỏe mạnh (unhealthy).
3. Dùng chính tool kiểm định tình trạng replica mà bạn dùng cho black-box monitoring (giám sát hộp đen) để gỡ bỏ hàng rào.

Các tool tự động hóa (automation tools) cũng là phần mềm. Vì dấu chân rủi ro (risk footprint) của chúng xuất hiện ngoài luồng (out-of-band) đối với một tầng khác của dịch vụ, nhu cầu testing của chúng tinh tế hơn. Các automation tools thực hiện những tác vụ như sau:

- Chọn chỉ mục (index) cho database
- Cân bằng tải (load balancing) giữa các datacenter (trung tâm dữ liệu)
- Xáo trộn (shuffling) các relay log để remastering (chuyển vai trò master) nhanh chóng

Các automation tools có hai đặc điểm chung:

- Thao tác thực tế được thực hiện là trên một API vững chắc, dễ dự đoán và đã được kiểm thử kỹ
- Mục đích của thao tác lại là tác dụng phụ — một sự gián đoạn vô hình (invisible discontinuity) đối với một client khác của API

Testing có thể chứng minh hành vi mong muốn của tầng dịch vụ kia, cả trước và sau khi thay đổi. Thường thì có thể kiểm thử xem trạng thái nội bộ (internal state), khi nhìn qua API, có giữ nguyên (constant) xuyên suốt thao tác hay không. Ví dụ, các database vẫn theo đuổi các câu trả lời đúng, ngay cả khi không có index phù hợp cho truy vấn. Mặt khác, một số bất biến (invariant) đã được tài liệu hóa của API (chẳng hạn như một DNS cache giữ lại cho đến khi hết TTL) có thể không còn đúng xuyên suốt thao tác. Ví dụ, nếu một thay đổi runlevel (mức chạy) thay thế một nameserver cục bộ bằng một caching proxy, thì cả hai lựa chọn đều có thể hứa sẽ giữ lại các lần tra cứu (lookup) đã hoàn thành trong nhiều giây. Khó có khả năng trạng thái của cache được bàn giao từ cái này sang cái kia.

Cho rằng các automation tools kéo theo các release test bổ sung cho những binary (tệp thực thi) khác để xử lý các trạng thái nhất thời của môi trường (environmental transient), thì làm sao bạn định nghĩa được môi trường mà các automation tools đó chạy trong đó? Suy cho cùng, cái automation dùng để xáo trộn các container nhằm cải thiện mức sử dụng nhiều khả năng sẽ cố xáo trộn chính nó vào một lúc nào đó nếu nó cũng chạy trong một container. Sẽ rất ngượng nếu một bản phát hành mới của thuật toán nội bộ của nó tạo ra các trang bộ nhớ bẩn (dirty memory page) nhanh đến mức băng thông mạng của quá trình mirroring (nhân bản) liên quan rốt cuộc lại ngăn cản chính đoạn mã đó hoàn tất việc live migration (di chuyển khi đang chạy). Ngay cả khi có một integration test (kiểm thử tích hợp) mà trong đó binary cố tình xáo trộn chính nó, thì test đó nhiều khả năng cũng không sử dụng một mô hình đội container (container fleet) có kích cỡ bằng production. Gần như chắc chắn nó không được phép sử dụng băng thông liên lục địa khan hiếm và độ trễ cao (high-latency) để kiểm thử những tình huống tranh chấp (race) như vậy.

Buồn cười hơn nữa, một automation tool có thể đang thay đổi chính cái môi trường mà một automation tool khác đang chạy trong đó. Hoặc cả hai tool có thể đang thay đổi môi trường của nhau cùng một lúc! Ví dụ, một tool nâng cấp đội máy (fleet upgrading tool) nhiều khả năng tiêu thụ nhiều tài nguyên nhất khi nó đang đẩy các bản nâng cấp. Kết quả là tool cân bằng lại container (container rebalancing) sẽ bị "cám dỗ" để di chuyển cái tool đó. Đến lượt nó, tool container rebalancing thỉnh thoảng cũng cần được nâng cấp. Sự phụ thuộc vòng tròn (circular dependency) này không sao cả nếu các API liên quan có ngữ nghĩa khởi động lại (restart semantics), có ai đó đã nhớ triển khai test coverage cho những ngữ nghĩa đó, và tình trạng của checkpoint (điểm kiểm tra) được đảm bảo một cách độc lập.

## Testing Disaster (Kiểm thử thảm họa)

Nhiều tool khôi phục sau thảm họa (disaster recovery) có thể được thiết kế cẩn thận để hoạt động ngoại tuyến (offline). Những tool như vậy làm những việc sau:

- Tính toán một trạng thái checkpoint tương đương với việc dừng dịch vụ một cách sạch sẽ (cleanly)
- Đẩy trạng thái checkpoint đó để có thể được nạp bởi các tool kiểm định không-thảm-họa (nondisaster validation tools) hiện có
- Hỗ trợ các tool hàng rào phát hành (release barrier) thông thường, vốn kích hoạt thủ tục khởi động sạch (clean start)

Trong nhiều trường hợp, bạn có thể triển khai các giai đoạn này sao cho các test liên quan dễ viết và mang lại độ phủ tuyệt vời. Nếu bất kỳ ràng buộc nào trong số đó (offline, checkpoint, có thể nạp được, hàng rào, hoặc clean start) buộc phải bị phá vỡ, thì sẽ khó hơn nhiều để thể hiện sự tự tin rằng bản triển khai tool liên quan sẽ hoạt động vào bất cứ lúc nào khi được báo gấp.

Các tool sửa chữa trực tuyến (online repair tools) về bản chất hoạt động bên ngoài API chính dòng và do đó trở nên thú vị hơn để testing. Một thách thức bạn gặp phải trong một hệ thống phân tán (distributed system) là xác định xem hành vi bình thường — vốn về bản chất có thể là nhất quán theo thời gian (eventually consistent) — có tương tác xấu với việc sửa chữa hay không. Ví dụ, hãy xét một điều kiện tranh chấp (race condition) mà bạn có thể thử phân tích bằng các tool offline. Một tool offline thường được viết với kỳ vọng nhất quán tức thời (instant consistency), trái ngược với nhất quán theo thời gian (eventual consistency), bởi vì nhất quán tức thời thì ít khó kiểm thử hơn. Tình huống này trở nên phức tạp vì binary sửa chữa (repair binary) thường được build (biên dịch) tách biệt với binary production đang phục vụ mà nó đang chạy đua (racing) cùng. Hệ quả là bạn có thể cần build một binary hợp nhất có gắn công cụ đo đạc (unified instrumented binary) để chạy bên trong các test này, sao cho các tool có thể quan sát được các transaction.

> _**Giải thích:** "Instrumented binary" là tệp thực thi được biên dịch kèm thêm mã đo đạc/theo dõi (hooks, counters) để lộ ra trạng thái nội bộ — giống như gắn cảm biến vào động cơ xe để đọc số liệu mà bình thường ta không thấy được. Ở đây cần gộp repair binary và serving binary thành một bản có instrument để có thể "nhìn xuyên" vào các transaction và phát hiện race condition khi hai bên chạy đua nhau._

### Using Statistical Tests (Sử dụng các kiểm thử thống kê)

Các kỹ thuật thống kê, chẳng hạn như Lemon [Ana07] dùng cho fuzzing (kiểm thử bằng dữ liệu ngẫu nhiên/biến dạng), và Chaos Monkey11 cùng Jepsen12 dùng cho trạng thái phân tán (distributed state), không nhất thiết là các test có thể lặp lại (repeatable). Việc chỉ đơn thuần chạy lại các test như vậy sau một thay đổi mã không chứng minh một cách chắc chắn rằng lỗi quan sát được đã được sửa.13 Tuy nhiên, các kỹ thuật này có thể hữu ích:

- Chúng có thể cung cấp một log (nhật ký) về tất cả các hành động được chọn ngẫu nhiên đã được thực hiện trong một lần chạy nhất định — đôi khi đơn giản chỉ bằng cách ghi log giá trị seed của bộ sinh số ngẫu nhiên (random number generator seed).
- Nếu log này được tái cấu trúc (refactor) ngay thành một release test, thì việc chạy nó vài lần trước khi bắt tay vào bản báo cáo lỗi (bug report) thường rất hữu ích. Tỷ lệ không-thất-bại (nonfailure) khi chạy lại cho bạn biết về sau sẽ khó đến mức nào để khẳng định rằng lỗi đã được sửa.
- Các biến thể trong cách lỗi biểu hiện giúp bạn khoanh vùng những khu vực đáng ngờ trong mã.
- Một số lần chạy về sau có thể cho thấy những tình huống thất bại nghiêm trọng hơn so với lần chạy ban đầu. Để đáp lại, bạn có thể muốn nâng mức độ nghiêm trọng (severity) và mức tác động (impact) của lỗi đó lên.

---

8 Xem https://github.com/google/bazel.

9 Ví dụ, đoạn mã đang được kiểm thử bọc (wrap) một API không tầm thường để cung cấp một lớp trừu tượng (abstraction) đơn giản hơn và tương thích ngược (backward-compatible). API trước đây vốn đồng bộ (synchronous) thì nay lại trả về một future. Các lỗi về đối số gọi (calling argument errors) vẫn ném ra một exception, nhưng chỉ ném khi future được đánh giá (evaluated). Đoạn mã đang được kiểm thử chuyển kết quả của API trực tiếp về cho bên gọi (caller). Nhiều trường hợp dùng sai đối số có thể không bị bắt.

10 Mục này nói cụ thể về các tool được SRE sử dụng mà cần phải có khả năng mở rộng (scalable). Tuy nhiên, SRE cũng phát triển và sử dụng những tool không nhất thiết phải scalable. Những tool không cần scalable đó cũng cần được kiểm thử, nhưng chúng nằm ngoài phạm vi của mục này, và do đó sẽ không được bàn ở đây. Vì dấu chân rủi ro (risk footprint) của chúng tương tự như các ứng dụng hướng tới người dùng, nên các chiến lược testing tương tự cũng áp dụng được cho những tool do SRE phát triển như vậy.

11 Xem https://github.com/Netflix/SimianArmy/wiki/Chaos-Monkey.

12 Xem https://github.com/aphyr/jepsen.

13 Ngay cả khi lần chạy test được lặp lại với cùng một seed ngẫu nhiên (random seed) sao cho các lần "giết" task (task kill) diễn ra theo cùng một thứ tự, thì vẫn không có sự tuần tự hóa (serialization) giữa các lần giết task và luồng lưu lượng người dùng giả lập (fake user traffic). Do đó, không có gì đảm bảo rằng đúng cái đường thực thi mã (code path) đã quan sát được trước đó giờ sẽ lại được kích hoạt lần nữa.



## Nhu cầu về tốc độ (The Need for Speed)

Với mỗi phiên bản (patch — bản vá) trong code repository (kho mã nguồn), mỗi test đã được định nghĩa sẽ cho ra một chỉ báo pass (đậu) hoặc fail (rớt). Chỉ báo đó có thể thay đổi qua những lần chạy lặp lại và có vẻ giống hệt nhau. Bạn có thể ước lượng khả năng thực tế của một test là pass hay fail bằng cách lấy trung bình trên rất nhiều lần chạy đó và tính độ bất định thống kê (statistical uncertainty) của khả năng ấy. Tuy nhiên, thực hiện phép tính này cho mọi test tại mỗi điểm phiên bản là bất khả thi về mặt tính toán.

Thay vào đó, bạn phải hình thành các giả thuyết về nhiều kịch bản đáng quan tâm, rồi chạy số lần lặp lại thích hợp cho mỗi test và mỗi phiên bản để cho phép một suy luận hợp lý. Một số kịch bản trong đó là vô hại (theo nghĩa chất lượng mã nguồn), trong khi những kịch bản khác lại cần hành động (actionable). Các kịch bản này ảnh hưởng đến tất cả các lần thử test ở những mức độ khác nhau và, vì chúng có sự ràng buộc lẫn nhau, nên việc thu được một cách đáng tin cậy và nhanh chóng một danh sách các giả thuyết cần hành động (nghĩa là các thành phần thực sự bị hỏng) đồng nghĩa với việc phải ước lượng tất cả các kịch bản cùng một lúc.

> _**Giải thích:** Vì kết quả test có tính ngẫu nhiên (flaky — chập chờn) và các kịch bản gây nhiễu lại đan xen vào nhau, bạn không thể xét từng test một cách độc lập. Muốn biết chắc test nào hỏng thật, bạn phải mô hình hóa và ước lượng đồng thời mọi yếu tố gây nhiễu — giống như giải một hệ phương trình thay vì giải từng phương trình rời rạc._

Các kỹ sư sử dụng hạ tầng testing muốn biết liệu mã của họ — thường chỉ là một phần rất nhỏ trong toàn bộ mã nguồn nằm phía sau một lần chạy test nhất định — có bị hỏng hay không. Thường thì, việc "không bị hỏng" hàm ý rằng bất kỳ failure nào quan sát được đều có thể đổ lỗi cho mã của người khác. Nói cách khác, kỹ sư muốn biết liệu mã của mình có một race condition (tình trạng tranh chấp truy cập, khi kết quả phụ thuộc vào thứ tự thực thi không xác định) ngoài dự kiến khiến cho test trở nên flaky (chập chờn) hay không (hoặc flaky hơn so với mức mà test vốn đã chập chờn do các yếu tố khác).

## Các thời hạn của testing (Testing Deadlines)

Hầu hết các test đều đơn giản, theo nghĩa chúng chạy như một binary hermetic (khép kín, tự chứa, không phụ thuộc môi trường bên ngoài) vừa khít trong một compute container (vùng chứa tài nguyên tính toán) nhỏ trong vài giây. Những test này cung cấp cho kỹ sư phản hồi tương tác (interactive feedback) về các sai sót, trước khi kỹ sư chuyển ngữ cảnh (context switch) sang bug hoặc task tiếp theo.

Những test đòi hỏi điều phối (orchestration) qua nhiều binary và/hoặc qua một fleet (đội máy) có nhiều container thường có thời gian khởi động đo bằng đơn vị giây. Những test như vậy thường không thể cung cấp phản hồi tương tác, nên chúng có thể được phân loại là batch test (test theo lô). Thay vì nói với kỹ sư "đừng đóng tab editor", những failure của các test này đang nói với người review mã (code reviewer) rằng "đoạn mã này chưa sẵn sàng để review".

Thời hạn (deadline) không chính thức của test là thời điểm mà kỹ sư thực hiện lần chuyển ngữ cảnh kế tiếp. Kết quả test tốt nhất nên được đưa cho kỹ sư trước khi họ chuyển ngữ cảnh, bởi nếu không thì ngữ cảnh kế tiếp có thể là việc đang biên dịch (compiling) theo kiểu XKCD.[^14]

Giả sử một kỹ sư đang làm việc trên một dịch vụ có hơn 21.000 test đơn giản và thỉnh thoảng đề xuất một patch lên codebase của dịch vụ. Để test patch đó, bạn muốn so sánh vector kết quả pass/fail từ codebase trước khi áp patch với vector kết quả từ codebase sau khi áp patch. Một sự so sánh thuận lợi giữa hai vector này tạm thời chứng nhận (qualify) codebase là có thể phát hành (releasable). Sự chứng nhận này tạo ra động lực để chạy nhiều release test và integration test, cũng như các distributed binary test khác nhằm khảo sát khả năng mở rộng (scaling) của hệ thống (phòng trường hợp patch sử dụng nhiều tài nguyên tính toán cục bộ hơn đáng kể) và độ phức tạp (complexity) (phòng trường hợp patch tạo ra một khối lượng công việc siêu tuyến tính — superlinear — ở nơi khác).

Với tỷ lệ nào thì bạn có thể đánh dấu sai (incorrectly flag) một patch của người dùng là gây hại do tính toán nhầm độ chập chờn của môi trường (environmental flakiness)? Có vẻ hợp lý là người dùng sẽ phàn nàn kịch liệt nếu cứ 10 patch thì có 1 patch bị từ chối. Nhưng việc từ chối 1 patch trong số 100 patch hoàn hảo có lẽ sẽ trôi qua mà không ai ý kiến gì.

Điều này có nghĩa là bạn quan tâm đến căn bậc 42.000 (một bậc cho mỗi test được định nghĩa trước khi áp patch, và một bậc cho mỗi test được định nghĩa sau khi áp patch) của 0,99 (tỷ lệ patch có thể bị từ chối). Phép tính này:

$$0{,}99^{\frac{1}{2 \times 21000}}$$

cho thấy rằng từng test riêng lẻ phải chạy đúng trên 99,9999% số lần. Hừm.

> _**Giải thích:** Có tổng cộng 2 × 21.000 = 42.000 lượt test (trước và sau patch). Để cả 42.000 lượt cùng pass với xác suất tổng thể 0,99 (tức chỉ từ chối nhầm 1% số patch), độ tin cậy của mỗi test riêng lẻ phải bằng căn bậc 42.000 của 0,99, xấp xỉ 0,9999998 — tức trên 99,9999%. Một tiêu chuẩn cực kỳ khắt khe._

## Đẩy lên production (Pushing to Production)

Mặc dù việc quản lý cấu hình (configuration management) production thường được lưu trong một source control repository (kho quản lý phiên bản mã nguồn), cấu hình lại thường tách biệt khỏi mã nguồn của lập trình viên (developer source code). Tương tự, hạ tầng software testing thường không thể "nhìn thấy" cấu hình production. Ngay cả khi cả hai nằm trong cùng một repository, các thay đổi đối với việc quản lý cấu hình lại được thực hiện trong các branch (nhánh) và/hoặc một cây thư mục tách biệt mà việc tự động hóa test (test automation) trước nay vẫn thường bỏ qua.

Trong một môi trường doanh nghiệp kiểu cũ (legacy), nơi các kỹ sư phần mềm phát triển binary rồi "ném qua bức tường" cho các quản trị viên (administrator) cập nhật server, việc tách biệt hạ tầng testing với cấu hình production tốt nhất thì gây khó chịu, tệ nhất thì có thể làm tổn hại đến độ tin cậy (reliability) và tính linh hoạt (agility). Sự tách biệt như vậy cũng có thể dẫn đến việc trùng lặp công cụ (tool duplication). Trong một môi trường Ops mang tính tích hợp trên danh nghĩa, sự tách biệt này làm suy giảm khả năng chống chịu (resiliency) vì nó tạo ra những điểm không nhất quán tinh vi giữa hành vi của hai bộ công cụ. Sự tách biệt này cũng giới hạn tốc độ dự án (project velocity) do các cuộc tranh chấp commit (commit race) giữa các hệ thống quản lý phiên bản.

Trong mô hình SRE, tác động của việc tách biệt hạ tầng testing khỏi cấu hình production còn tệ hơn đáng kể, vì nó ngăn cản việc liên hệ giữa mô hình mô tả production với mô hình mô tả hành vi của ứng dụng. Sự sai lệch này ảnh hưởng đến những kỹ sư muốn tìm ra các điểm không nhất quán mang tính thống kê trong các kỳ vọng tại thời điểm phát triển (development time). Tuy nhiên, sự tách biệt này không làm chậm quá trình phát triển cho bằng việc nó ngăn cản kiến trúc hệ thống (system architecture) thay đổi, bởi vì không có cách nào để loại bỏ rủi ro di trú (migration risk).

Hãy xét một kịch bản trong đó việc đánh phiên bản hợp nhất (unified versioning) và testing hợp nhất (unified testing) được áp dụng, sao cho phương pháp luận SRE có thể vận dụng được. Sự thất bại của một cuộc di trú kiến trúc phân tán (distributed architecture migration) sẽ gây ra tác động gì? Có lẽ sẽ có một lượng testing kha khá được thực hiện. Cho đến giờ, ta vẫn giả định rằng một kỹ sư phần mềm có lẽ sẽ chấp nhận việc hệ thống test cho câu trả lời sai khoảng 1 lần trong 10. Bạn sẵn sàng chấp nhận rủi ro nào với cuộc di trú nếu bạn biết rằng việc testing có thể trả về một false negative (âm tính giả — báo "không lỗi" trong khi thực ra có lỗi) và tình huống có thể trở nên rất "thú vị", rất nhanh chóng? Rõ ràng, một số mảng phủ test (test coverage) cần một mức độ hoang tưởng (paranoia) cao hơn các mảng khác. Sự phân biệt này có thể được tổng quát hóa: một số test failure là dấu hiệu của một rủi ro tác động lớn hơn so với các test failure khác.

## Hãy kỳ vọng testing thất bại (Expect Testing Fail)

Cách đây không lâu, một sản phẩm phần mềm có thể chỉ phát hành một lần mỗi năm. Các binary của nó được sinh ra bởi một chuỗi công cụ trình biên dịch (compiler toolchain) trong nhiều giờ hoặc nhiều ngày, và phần lớn việc testing được thực hiện bởi con người dựa trên các chỉ dẫn viết tay. Quy trình phát hành (release process) này kém hiệu quả, nhưng cũng ít có nhu cầu tự động hóa nó. Công sức cho việc phát hành bị chi phối bởi tài liệu (documentation), di trú dữ liệu (data migration), đào tạo lại người dùng (user retraining) và các yếu tố khác. Thời gian trung bình giữa hai lần lỗi (Mean Time Between Failure — MTBF) đối với những lần phát hành đó là một năm, bất kể đã thực hiện bao nhiêu testing đi nữa. Có quá nhiều thay đổi xảy ra trong mỗi lần phát hành đến mức chắc chắn sẽ có một số hỏng hóc mà người dùng nhìn thấy được (user-visible breakage) ẩn nấp đâu đó trong phần mềm. Trên thực tế, dữ liệu về độ tin cậy (reliability data) từ lần phát hành trước là vô nghĩa đối với lần phát hành kế tiếp.

Các công cụ quản lý API/ABI hiệu quả và các ngôn ngữ thông dịch (interpreted language) có khả năng mở rộng tới những lượng mã lớn giờ đây cho phép build (dựng) và thực thi một phiên bản phần mềm mới cứ sau vài phút. Về nguyên tắc, một đạo quân con người đủ lớn[^15] có thể hoàn thành việc testing trên mỗi phiên bản mới bằng các phương pháp đã mô tả trước đó và đạt được cùng một mức chất lượng cho mỗi phiên bản gia tăng (incremental version). Mặc dù rốt cuộc thì cùng những test đó vẫn được áp dụng lên cùng đoạn mã đó, phiên bản phần mềm cuối cùng ấy lại có chất lượng cao hơn trong bản phát hành được xuất xưởng hằng năm. Lý do là vì, ngoài các phiên bản hằng năm, các phiên bản trung gian (intermediate version) của mã cũng đang được test. Bằng cách sử dụng các phiên bản trung gian, bạn có thể ánh xạ một cách rõ ràng (unambiguously map) các vấn đề tìm thấy trong quá trình testing trở lại nguyên nhân gốc rễ của chúng, và tự tin rằng toàn bộ vấn đề — chứ không chỉ triệu chứng hạn hẹp đã lộ ra — đã được khắc phục. Nguyên tắc về một vòng phản hồi (feedback cycle) ngắn hơn này cũng hiệu quả không kém khi được áp dụng vào phủ test tự động (automated test coverage).

Nếu bạn cho người dùng thử nhiều phiên bản phần mềm hơn trong năm, MTBF sẽ bị ảnh hưởng vì có nhiều cơ hội hơn cho hỏng hóc mà người dùng nhìn thấy. Tuy nhiên, bạn cũng có thể phát hiện ra những mảng sẽ được hưởng lợi từ việc bổ sung thêm test coverage. Nếu những test này được triển khai, mỗi cải tiến sẽ bảo vệ chống lại một failure nào đó trong tương lai. Việc quản lý độ tin cậy một cách cẩn trọng sẽ kết hợp các giới hạn về độ bất định do test coverage với các giới hạn về lỗi mà người dùng nhìn thấy, nhằm điều chỉnh nhịp độ phát hành (release cadence). Sự kết hợp này tối đa hóa lượng kiến thức mà bạn thu được từ vận hành (operations) và từ người dùng cuối. Những thành quả này thúc đẩy test coverage và, đến lượt nó, thúc đẩy tốc độ phát hành sản phẩm (product release velocity).

Nếu một SRE sửa đổi một file cấu hình hoặc điều chỉnh chiến lược của một công cụ tự động hóa (automation tool) (thay vì hiện thực một tính năng cho người dùng), thì công việc kỹ thuật ấy khớp với cùng một mô hình khái niệm. Khi bạn đang định nghĩa một release cadence dựa trên độ tin cậy, việc phân khúc ngân sách độ tin cậy (reliability budget) theo chức năng (functionality), hoặc (tiện hơn) theo nhóm (team), thường là hợp lý. Trong một kịch bản như vậy, nhóm kỹ sư phát triển tính năng (feature engineering team) nhắm tới việc đạt một giới hạn bất định nhất định có ảnh hưởng đến release cadence mục tiêu của họ. Nhóm SRE có một ngân sách riêng với độ bất định liên đới của riêng nó, và do đó có một giới hạn trên đối với tốc độ phát hành của họ.

Để duy trì độ tin cậy và để tránh việc số lượng SRE hỗ trợ một dịch vụ phải tăng tuyến tính, môi trường production phần lớn phải vận hành mà không cần người trông coi (unattended). Để vận hành không cần người trông coi, môi trường phải có khả năng chống chịu trước các lỗi nhỏ. Khi một sự kiện lớn đòi hỏi sự can thiệp thủ công của SRE xảy ra, các công cụ mà SRE sử dụng phải được test một cách phù hợp. Nếu không, sự can thiệp đó sẽ làm giảm độ tin tưởng rằng dữ liệu lịch sử vẫn còn áp dụng được cho tương lai gần. Sự sụt giảm độ tin tưởng này đòi hỏi phải chờ một cuộc phân tích dữ liệu monitoring (giám sát) để loại bỏ độ bất định đã phát sinh. Trong khi phần thảo luận trước đó tại "Testing Scalable Tools" ở trang 193 tập trung vào việc làm thế nào để tận dụng cơ hội phủ test cho một công cụ SRE, thì ở đây bạn thấy rằng việc testing quyết định mức độ thường xuyên phù hợp để sử dụng công cụ đó lên production.

Các file cấu hình nhìn chung tồn tại bởi vì thay đổi cấu hình thì nhanh hơn build lại một công cụ. Độ trễ thấp (low latency) này thường là một yếu tố giúp giữ MTTR (Mean Time To Repair — thời gian trung bình để khắc phục) ở mức thấp. Tuy nhiên, chính những file này cũng lại bị thay đổi thường xuyên vì những lý do không hề cần đến độ trễ giảm thiểu đó. Khi nhìn từ góc độ độ tin cậy:

- Một file cấu hình tồn tại để giữ MTTR ở mức thấp, và chỉ bị sửa đổi khi có một failure, sẽ có một release cadence chậm hơn MTBF. Có thể có một mức độ bất định kha khá về việc liệu một lần chỉnh sửa thủ công nhất định có thực sự tối ưu hay không mà không cần lần chỉnh sửa đó phải tác động đến độ tin cậy tổng thể của site.
- Một file cấu hình thay đổi nhiều hơn một lần cho mỗi lần phát hành ứng dụng hướng đến người dùng (user-facing application release) (ví dụ, vì nó nắm giữ trạng thái phát hành — release state) có thể là một rủi ro lớn nếu những thay đổi này không được đối xử giống như các bản phát hành ứng dụng. Nếu phạm vi testing và monitoring của file cấu hình đó không tốt hơn đáng kể so với của ứng dụng người dùng, thì file đó sẽ chi phối độ tin cậy của site theo hướng tiêu cực.

Một phương pháp để xử lý các file cấu hình là đảm bảo rằng mỗi file cấu hình chỉ được phân loại vào đúng một trong các lựa chọn trong danh sách gạch đầu dòng phía trên, và bằng cách nào đó cưỡng chế (enforce) quy tắc ấy. Nếu bạn chọn theo chiến lược thứ hai, hãy đảm bảo những điều sau:

- Mỗi file cấu hình có đủ test coverage để hỗ trợ việc chỉnh sửa thường xuyên theo lệ thường (routine).
- Trước các lần phát hành, việc chỉnh sửa file bị trì hoãn đôi chút trong khi chờ release testing.
- Cung cấp một cơ chế phá kính (break-glass — cơ chế khẩn cấp để vượt qua quy trình thông thường, ví như đập vỡ tấm kính bảo vệ nút báo cháy) nhằm đẩy file lên live trước khi hoàn tất việc testing. Vì việc phá kính làm suy giảm độ tin cậy, nói chung nên làm cho hành động phá kính ấy "ồn ào" bằng cách (chẳng hạn) tạo một bug yêu cầu một giải pháp xử lý bền vững hơn cho lần sau.

> ### Break-Glass và Testing
>
> Bạn có thể hiện thực một cơ chế break-glass để vô hiệu hóa release testing. Làm như vậy có nghĩa là bất kỳ ai thực hiện một lần chỉnh sửa thủ công vội vàng cũng sẽ không được cho biết về bất kỳ sai sót nào cho đến khi monitoring báo cáo tác động thực tế lên người dùng. Cách tốt hơn là cứ để các test tiếp tục chạy, liên kết sự kiện đẩy lên sớm (early push event) với sự kiện testing đang chờ xử lý, và (ngay khi có thể) chú thích ngược (back-annotate) lần đẩy đó với bất kỳ test nào bị hỏng. Bằng cách này, một lần đẩy thủ công có sai sót có thể nhanh chóng được tiếp nối bởi một lần đẩy thủ công khác (hy vọng là ít sai sót hơn). Lý tưởng nhất, cơ chế break-glass đó tự động nâng độ ưu tiên của các release test ấy lên để chúng có thể chiếm chỗ trước (preempt) khối công việc kiểm định gia tăng (incremental validation) và phủ test theo lệ thường mà hạ tầng test vốn đã đang xử lý.

[^11]: Xem https://github.com/Netflix/SimianArmy/wiki/Chaos-Monkey.

[^12]: Xem https://github.com/aphyr/jepsen.

[^13]: Ngay cả khi lần chạy test được lặp lại với cùng một random seed (hạt giống ngẫu nhiên) sao cho các lần "giết" task (task kill) diễn ra theo cùng thứ tự, thì vẫn không có sự tuần tự hóa (serialization) nào giữa các lần giết task và lưu lượng người dùng giả lập (fake user traffic). Do đó, không có gì đảm bảo rằng đường thực thi mã (code path) đã quan sát được trước đây giờ sẽ lại được kích hoạt lần nữa.

[^14]: Xem http://xkcd.com/303/.

[^15]: Có lẽ được huy động thông qua Mechanical Turk hoặc các dịch vụ tương tự.


### Integration (kiểm thử tích hợp)

Ngoài việc unit testing (kiểm thử đơn vị) một file cấu hình để giảm thiểu rủi ro mà nó gây ra cho reliability (độ tin cậy), việc cân nhắc integration testing (kiểm thử tích hợp) cho các file cấu hình cũng quan trọng không kém. Nội dung của file cấu hình (xét trên phương diện testing) là nội dung tiềm tàng khả năng gây hại đối với trình thông dịch (interpreter) đang đọc cấu hình đó. Các ngôn ngữ thông dịch như Python thường được dùng cho file cấu hình bởi trình thông dịch của chúng có thể được nhúng vào, và có sẵn một cơ chế sandboxing (cô lập môi trường chạy) đơn giản để bảo vệ trước các lỗi lập trình không mang tính độc hại.

Viết file cấu hình bằng một ngôn ngữ thông dịch là việc rủi ro, vì cách tiếp cận này chứa đầy những failure (lỗi) tiềm ẩn rất khó xử lý dứt điểm. Bởi vì việc nạp nội dung thực chất là việc thực thi một chương trình, nên không có giới hạn trên cố hữu nào cho mức độ kém hiệu quả của việc nạp đó. Ngoài bất kỳ kiểu testing nào khác, bạn nên ghép kiểu integration testing này với việc kiểm tra deadline (thời hạn) cẩn thận trên tất cả các phương thức integration test, nhằm đánh dấu là failed (thất bại) những test không chạy đến khi hoàn tất trong một khoảng thời gian hợp lý.

> _**Giải thích:** Vì nạp một file cấu hình viết bằng ngôn ngữ thông dịch chính là chạy một đoạn code, một lỗi (hay một vòng lặp vô hạn) có thể khiến quá trình nạp chạy mãi không dừng. Do đó cần đặt giới hạn thời gian: nếu test chạy quá lâu thì coi như thất bại, thay vì treo vô thời hạn._

Nếu cấu hình được viết dưới dạng văn bản theo một cú pháp tùy chỉnh (custom syntax), thì mọi loại test đều cần được phủ (cover) riêng từ đầu. Việc dùng một cú pháp có sẵn như YAML kết hợp với một parser (trình phân tích cú pháp) đã được kiểm thử kỹ lưỡng như `safe_load` của Python sẽ loại bỏ được một phần toil (công việc lặp đi lặp lại, nhàm chán) phát sinh từ file cấu hình. Việc lựa chọn cú pháp và parser cẩn thận có thể đảm bảo có một giới hạn trên cứng cho thời gian thao tác nạp được phép kéo dài. Tuy vậy, người triển khai vẫn cần xử lý các lỗi schema (lược đồ), và hầu hết các chiến lược đơn giản để làm việc đó lại không có giới hạn trên cho thời gian chạy. Tệ hơn nữa, những chiến lược này thường không được unit test một cách vững chắc.

Lợi ích của việc dùng protocol buffers[^16] là schema được định nghĩa trước và được kiểm tra tự động ngay tại thời điểm nạp (load time), loại bỏ thêm được nhiều toil hơn nữa, mà vẫn đảm bảo thời gian chạy có giới hạn (bounded runtime).

Vai trò của SRE nhìn chung bao gồm việc viết các công cụ systems engineering[^17] (nếu chưa có ai khác viết chúng) và bổ sung cơ chế validation (kiểm tra hợp lệ) vững chắc kèm test coverage (độ phủ kiểm thử). Mọi công cụ đều có thể hành xử ngoài dự kiến do những bug (lỗi) không bị testing phát hiện, nên việc phòng thủ theo chiều sâu (defense in depth) là điều nên làm. Khi một công cụ hành xử ngoài dự kiến, các kỹ sư cần tự tin nhất có thể rằng phần lớn các công cụ khác của họ vẫn đang hoạt động đúng, và do đó có thể giảm thiểu hoặc khắc phục các tác dụng phụ từ sự cố hành xử sai đó. Một yếu tố then chốt để mang lại site reliability (độ tin cậy của hệ thống) là tìm ra từng dạng hành xử sai có thể lường trước được và đảm bảo rằng có một test nào đó (hoặc một bộ kiểm tra hợp lệ đầu vào — input validator — đã được kiểm thử của một công cụ khác) báo cáo hành vi sai đó. Công cụ tìm ra vấn đề có thể không sửa được, thậm chí không chặn được nó, nhưng ít nhất phải báo cáo vấn đề trước khi một outage (sự cố gián đoạn dịch vụ) thảm khốc xảy ra.

Ví dụ, hãy xét danh sách cấu hình gồm tất cả người dùng (chẳng hạn `/etc/passwd` trên một máy kiểu Unix không nối mạng) và hình dung một chỉnh sửa vô tình khiến parser dừng lại sau khi mới chỉ phân tích được nửa file. Bởi vì những người dùng được tạo gần đây chưa được nạp vào, máy nhiều khả năng vẫn tiếp tục chạy không gặp vấn đề gì, và nhiều người dùng có thể không nhận ra sự cố. Công cụ duy trì các home directory (thư mục home) có thể dễ dàng nhận ra sự không khớp giữa các thư mục thực sự đang tồn tại và những thư mục được ngụ ý bởi danh sách người dùng (chỉ một phần), rồi báo cáo khẩn cấp sự sai lệch này. Giá trị của công cụ này nằm ở chỗ báo cáo vấn đề, và nó nên tránh tự ý tìm cách khắc phục (bằng cách xóa đi rất nhiều dữ liệu người dùng).

## Production Probes (đầu dò trong production)

Vì testing xác định hành vi có thể chấp nhận được khi đối mặt với dữ liệu đã biết, còn monitoring (giám sát) xác nhận hành vi có thể chấp nhận được khi đối mặt với dữ liệu người dùng chưa biết, nên có vẻ như những nguồn rủi ro chính — cả cái đã biết lẫn cái chưa biết — đều đã được bao quát bởi sự kết hợp giữa testing và monitoring. Tiếc thay, rủi ro thực tế lại phức tạp hơn thế.

Các request (yêu cầu) được biết là hợp lệ thì phải hoạt động được, còn các request được biết là sai thì phải trả về lỗi. Việc triển khai cả hai loại phủ này dưới dạng một integration test nhìn chung là một ý tưởng tốt. Bạn có thể phát lại (replay) chính cùng bộ test request đó như một release test (kiểm thử bản phát hành). Việc chia tập các known good request (request hợp lệ đã biết) thành những request có thể phát lại trên production và những request không thể, cho ra ba tập request:

[^16]: Xem https://github.com/google/protobuf.

[^17]: Không phải vì các software engineer không nên viết chúng. Các công cụ vắt ngang qua nhiều technology vertical (lĩnh vực công nghệ dọc) khác nhau và trải dài qua các tầng abstraction (trừu tượng) thường chỉ có liên hệ lỏng lẻo với nhiều nhóm phần mềm, và có liên hệ chặt chẽ hơn một chút với các nhóm systems.

- Các known bad request (request sai đã biết)
- Các known good request có thể phát lại trên production
- Các known good request không thể phát lại trên production

Bạn có thể dùng mỗi tập vừa làm integration test vừa làm release test. Hầu hết các test này cũng có thể được dùng làm monitoring probe (đầu dò giám sát).

Có vẻ như việc triển khai loại monitoring này là thừa thãi và, về nguyên tắc, vô nghĩa, bởi vì chính xác cùng những request này đã được thử theo hai cách khác rồi. Tuy nhiên, hai cách đó khác biệt vì một vài lý do:

- Release test có lẽ đã bọc server đã tích hợp bằng một frontend và một fake backend (backend giả).
- Probe test có lẽ đã bọc binary của bản release bằng một frontend làm load balancing (cân bằng tải) và một backend bền vững (persistent), có khả năng mở rộng (scalable), tách riêng.
- Frontend và backend có lẽ có các chu kỳ release (release cycle) độc lập với nhau. Nhiều khả năng lịch của các chu kỳ đó diễn ra ở những nhịp khác nhau (do nhịp độ release thích ứng — adaptive release cadence — của chúng).

Do đó, monitoring probe chạy trong production là một cấu hình chưa từng được test trước đó.

Những probe đó lẽ ra không bao giờ được fail, nhưng nếu chúng fail thì điều đó có nghĩa là gì? Hoặc là frontend API (từ load balancer) hoặc là backend API (đi tới persistent store — kho lưu trữ bền vững) không tương đương nhau giữa môi trường production và môi trường release. Trừ khi bạn đã biết lý do vì sao môi trường production và môi trường release không tương đương, thì nhiều khả năng site đang bị hỏng.

Chính cùng một bộ updater (trình cập nhật) trong production — thứ thay thế dần dần ứng dụng — cũng thay thế dần dần các probe, sao cho cả bốn tổ hợp probe-cũ-hoặc-mới gửi request tới ứng-dụng-cũ-hoặc-mới đều được liên tục tạo ra. Updater đó có thể phát hiện khi một trong bốn tổ hợp đang sinh ra lỗi và roll back (quay lui) về trạng thái tốt được biết gần nhất (last known good state). Thông thường, updater dự kiến rằng mỗi instance ứng dụng vừa được khởi động sẽ ở trạng thái không khỏe (unhealthy) trong một thời gian ngắn khi nó chuẩn bị bắt đầu nhận một lượng lớn traffic (lưu lượng) từ người dùng. Nếu các probe đã được kiểm tra như một phần của readiness check (kiểm tra mức sẵn sàng), thì việc cập nhật sẽ fail một cách an toàn vô thời hạn, và sẽ không có user traffic nào bị định tuyến tới phiên bản mới. Việc cập nhật vẫn ở trạng thái tạm dừng cho đến khi các kỹ sư có thời gian và sự sẵn lòng để chẩn đoán điều kiện gây lỗi, rồi sau đó thúc đẩy production updater roll back một cách sạch sẽ.

Phép test trong production bằng probe này thực sự mang lại sự bảo vệ cho site, cộng thêm phản hồi rõ ràng cho các kỹ sư. Phản hồi đó được đưa tới các kỹ sư càng sớm thì càng hữu ích. Cũng tốt hơn nếu phép test được tự động hóa, để việc gửi cảnh báo tới các kỹ sư có thể mở rộng quy mô được.

Giả sử mỗi component (thành phần) đều có phiên bản phần mềm cũ hơn đang được thay thế và phiên bản mới hơn đang được rollout (triển khai dần) (ngay bây giờ hoặc rất sớm sau đây). Phiên bản mới hơn có thể đang giao tiếp với một peer (đồng cấp) chạy phiên bản cũ, điều này buộc nó phải dùng API đã bị deprecated (không còn được khuyến nghị dùng). Hoặc phiên bản cũ hơn có thể đang giao tiếp với phiên bản mới hơn của một peer, dùng API mà (tại thời điểm phiên bản cũ hơn được phát hành) vẫn còn chưa hoạt động đúng. Nhưng giờ thì nó hoạt động được rồi, thật đấy! Bạn nên hy vọng rằng những test cho khả năng tương thích trong tương lai đó (đang chạy dưới dạng monitoring probe) có API coverage (độ phủ API) tốt.

## Fake Backend Versions (các phiên bản backend giả)

Khi triển khai release test, fake backend thường được duy trì bởi nhóm kỹ thuật của peer service (dịch vụ đồng cấp) và chỉ đơn thuần được tham chiếu tới như một build dependency (phụ thuộc khi build). Phép hermetic test (test kín, tự cô lập) mà hạ tầng testing thực thi luôn kết hợp fake backend và frontend dùng để test tại cùng một build point (điểm build) trong lịch sử revision control (quản lý phiên bản). Build dependency đó có thể đang cung cấp một binary hermetic chạy được, và lý tưởng nhất là nhóm kỹ thuật duy trì nó cắt một bản release của binary fake backend đó cùng lúc với khi họ cắt ứng dụng backend chính và các probe của họ. Nếu bản release backend đó có sẵn, thì việc đưa các hermetic frontend release test (không kèm binary fake backend) vào gói release của frontend có thể là việc đáng làm.

Monitoring của bạn nên nắm được tất cả các phiên bản release ở cả hai phía của một interface dịch vụ cho trước giữa hai peer. Cách thiết lập này đảm bảo rằng việc lấy về mọi tổ hợp của hai bản release và xác định xem test có còn pass hay không sẽ không tốn thêm nhiều cấu hình. Việc monitoring này không nhất thiết phải diễn ra liên tục — bạn chỉ cần chạy những tổ hợp mới phát sinh do một trong hai nhóm cắt một bản release mới. Những vấn đề như vậy không nhất thiết phải chặn (block) chính bản release mới đó lại.

Mặt khác, việc tự động hóa rollout lý tưởng nhất là nên chặn production rollout liên quan cho đến khi các tổ hợp gây vấn đề không còn khả năng xảy ra nữa. Tương tự, cơ chế tự động hóa của nhóm peer có thể cân nhắc draining (rút cạn — tức điều hướng traffic ra khỏi) (và nâng cấp) những replica (bản sao) vẫn chưa rời khỏi một tổ hợp gây vấn đề.

## Conclusion (kết luận)

Testing là một trong những khoản đầu tư sinh lời nhất mà các kỹ sư có thể bỏ ra để cải thiện reliability cho sản phẩm của mình. Testing không phải là một hoạt động chỉ diễn ra một hai lần trong vòng đời của một dự án; nó là việc liên tục. Lượng công sức cần bỏ ra để viết các test tốt là đáng kể, và lượng công sức để xây dựng cùng duy trì hạ tầng thúc đẩy một văn hóa testing mạnh mẽ cũng vậy. Bạn không thể sửa một vấn đề cho đến khi bạn hiểu nó, và trong kỹ thuật, bạn chỉ có thể hiểu một vấn đề bằng cách đo lường nó. Các phương pháp luận và kỹ thuật trong chương này cung cấp một nền tảng vững chắc để đo lường các fault (lỗi/sự cố) và sự bất định (uncertainty) trong một hệ thống phần mềm, đồng thời giúp các kỹ sư suy luận về reliability của phần mềm trong lúc nó được viết ra và phát hành tới người dùng.



