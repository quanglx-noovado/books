# Chương 8 · Release Engineering (Kỹ thuật phát hành)

> Bản dịch tiếng Việt sách **"Site Reliability Engineering"** (Google, O'Reilly 2016). Dịch **đầy đủ, không lược bỏ** (đã qua verify đối chiếu); giữ nguyên thuật ngữ kỹ thuật/SRE tiếng Anh (release engineering, build, branching, hermetic, continuous build, rollout), kèm giải thích _in nghiêng_ ở chỗ cần ngữ cảnh. Dùng cho mục đích học cá nhân.



_Tác giả: Dinah McNutt_

_Biên tập: Betsy Beyer và Tim Harvey_

Release engineering (kỹ nghệ phát hành phần mềm) là một lĩnh vực tương đối mới và đang phát triển nhanh của software engineering (kỹ nghệ phần mềm), có thể mô tả ngắn gọn là việc dựng (build) và phân phối (deliver) phần mềm [McN14a]. Các release engineer (kỹ sư phát hành) có hiểu biết vững chắc (nếu không muốn nói là chuyên sâu) về quản lý mã nguồn (source code management), trình biên dịch (compiler), ngôn ngữ cấu hình build (build configuration language), công cụ build tự động (automated build tool), trình quản lý gói (package manager) và trình cài đặt (installer). Bộ kỹ năng của họ bao gồm kiến thức sâu trong nhiều lĩnh vực: phát triển (development), quản lý cấu hình (configuration management), tích hợp kiểm thử (test integration), quản trị hệ thống (system administration) và hỗ trợ khách hàng (customer support).

Việc vận hành các dịch vụ tin cậy (reliable) đòi hỏi các quy trình phát hành (release process) tin cậy. Các Site Reliability Engineer (SRE — kỹ sư đảm bảo độ tin cậy hệ thống) cần biết rằng các binary và cấu hình họ sử dụng được dựng theo một cách có thể tái lập (reproducible) và tự động (automated), để mỗi lần phát hành (release) đều có thể lặp lại được và không phải là những "bông tuyết độc nhất" (unique snowflake — mỗi cái một kiểu, không cái nào giống cái nào). Mọi thay đổi đối với bất kỳ khía cạnh nào của release process đều phải là có chủ đích (intentional), chứ không phải tình cờ (accidental). SRE quan tâm đến quy trình này từ mã nguồn (source code) cho đến lúc triển khai (deployment).

> _**Giải thích:** "Unique snowflake" là một ẩn dụ phổ biến trong vận hành hệ thống: một máy chủ hay một bản build "độc nhất" là thứ được cấu hình thủ công theo kiểu riêng, không ai tái dựng lại được y hệt. Khi có sự cố, kiểu "snowflake" này cực kỳ khó gỡ vì không có cách nào dựng lại chính xác trạng thái đó. Mục tiêu của release engineering là làm cho mọi bản build đều giống hệt nhau và tái lập được._

Release engineering là một chức danh công việc cụ thể tại Google. Các release engineer làm việc cùng với các software engineer (SWE — kỹ sư phần mềm) trong khâu phát triển sản phẩm và cùng với SRE để định nghĩa tất cả các bước cần thiết để phát hành phần mềm — từ cách phần mềm được lưu trữ trong kho mã nguồn (source code repository), đến các quy tắc build để biên dịch (compilation), cho đến cách thực hiện kiểm thử (testing), đóng gói (packaging) và triển khai (deployment).

## Vai Trò Của Một Release Engineer (The Role of a Release Engineer)

Google là một công ty hướng dữ liệu (data-driven), và release engineering cũng theo hướng đó. Chúng tôi có các công cụ báo cáo về một loạt số liệu (metric), chẳng hạn như một thay đổi mã nguồn (code change) mất bao lâu để được triển khai vào production (nói cách khác, đây là release velocity — tốc độ phát hành) và các thống kê về những tính năng (feature) nào đang được sử dụng trong các tệp cấu hình build (build configuration file) [Ada15]. Hầu hết các công cụ này đều được hình dung và phát triển bởi các release engineer.

Các release engineer định nghĩa các thực hành tốt nhất (best practice) cho việc sử dụng công cụ của chúng tôi, nhằm đảm bảo các dự án được phát hành bằng những phương pháp nhất quán (consistent) và có thể lặp lại (repeatable). Các best practice của chúng tôi bao trùm tất cả các thành phần của release process. Ví dụ bao gồm các cờ trình biên dịch (compiler flag), định dạng cho các thẻ định danh build (build identification tag) và các bước bắt buộc trong quá trình build. Việc đảm bảo công cụ của chúng tôi hoạt động đúng theo mặc định (by default) và được tài liệu hóa đầy đủ giúp các nhóm dễ dàng tập trung vào tính năng và người dùng, thay vì tốn thời gian phát minh lại cái bánh xe (một cách kém cỏi) mỗi khi cần phát hành phần mềm.

Google có rất nhiều SRE, những người chịu trách nhiệm triển khai sản phẩm một cách an toàn và giữ cho các dịch vụ của Google luôn hoạt động. Để đảm bảo các release process của chúng tôi đáp ứng các yêu cầu kinh doanh (business requirement), các release engineer và SRE làm việc cùng nhau để phát triển các chiến lược cho việc canary các thay đổi (canarying — thử nghiệm thay đổi trên một phần nhỏ lưu lượng/máy chủ trước khi tung rộng), đẩy ra các bản phát hành mới mà không làm gián đoạn dịch vụ, và rollback (cuộn ngược/khôi phục) các tính năng cho thấy có vấn đề.

## Triết Lý (Philosophy)

Release engineering được dẫn dắt bởi một triết lý về kỹ nghệ và dịch vụ, thể hiện qua bốn nguyên tắc chính, được trình bày chi tiết trong các phần sau.

### Mô Hình Tự Phục Vụ (Self-Service Model)

Để hoạt động được ở quy mô lớn (at scale), các nhóm phải tự chủ (self-sufficient). Release engineering đã phát triển các best practice và công cụ cho phép các nhóm phát triển sản phẩm của chúng tôi tự kiểm soát và vận hành các release process của riêng họ. Mặc dù chúng tôi có hàng nghìn kỹ sư và sản phẩm, chúng tôi vẫn có thể đạt được release velocity cao bởi vì từng nhóm riêng lẻ có thể tự quyết định tần suất và thời điểm phát hành các phiên bản mới của sản phẩm của mình. Các release process có thể được tự động hóa đến mức chỉ cần sự tham gia tối thiểu của các kỹ sư, và nhiều dự án được build cũng như phát hành tự động bằng sự kết hợp giữa hệ thống build tự động (automated build system) và các công cụ triển khai (deployment tool) của chúng tôi. Việc phát hành thực sự là tự động, và chỉ cần kỹ sư can thiệp khi và nếu có vấn đề phát sinh.

### Tốc Độ Cao (High Velocity)

Phần mềm hướng tới người dùng (user-facing software — chẳng hạn như nhiều thành phần của Google Search) được dựng lại (rebuild) thường xuyên, vì chúng tôi hướng tới việc tung ra các tính năng phục vụ khách hàng càng nhanh càng tốt. Chúng tôi đã đón nhận triết lý rằng việc phát hành thường xuyên dẫn đến ít thay đổi hơn giữa các phiên bản. Cách tiếp cận này giúp việc kiểm thử (testing) và gỡ rối (troubleshooting) dễ dàng hơn. Một số nhóm thực hiện build theo giờ (hourly build), rồi chọn ra phiên bản để thực sự triển khai lên production từ tập hợp các bản build thu được. Việc chọn lựa dựa trên kết quả kiểm thử và các tính năng có trong một bản build cụ thể. Các nhóm khác đã áp dụng mô hình phát hành "Push on Green" (đẩy khi đèn xanh) và triển khai mọi bản build vượt qua tất cả các bài kiểm thử [Kle14].

> _**Giải thích:** "Push on Green" lấy hình ảnh đèn giao thông: "green" (xanh) nghĩa là toàn bộ bộ kiểm thử đều pass. Hễ bản build nào đạt trạng thái "xanh" thì tự động được đẩy thẳng lên production, không cần con người phê duyệt thủ công. Đây là biểu hiện cực đoan của high velocity._

### Build Khép Kín (Hermetic Builds)

Các công cụ build phải cho phép chúng tôi đảm bảo tính nhất quán (consistency) và khả năng lặp lại (repeatability). Nếu hai người cùng cố gắng build cùng một sản phẩm tại cùng một số revision (số phiên bản sửa đổi) trong kho mã nguồn, trên những máy khác nhau, chúng tôi kỳ vọng kết quả phải giống hệt nhau.¹ Các bản build của chúng tôi là hermetic (khép kín), nghĩa là chúng không bị ảnh hưởng bởi các thư viện và phần mềm khác đã được cài đặt trên máy build. Thay vào đó, các bản build phụ thuộc vào những phiên bản đã biết của các công cụ build, chẳng hạn như compiler, và của các dependency (thành phần phụ thuộc), chẳng hạn như thư viện. Quá trình build là tự chứa (self-contained) và không được phụ thuộc vào các dịch vụ nằm bên ngoài môi trường build.

> _**Giải thích:** Một hermetic build "niêm phong" mọi đầu vào — phiên bản compiler, thư viện, công cụ — vào trong chính bản build, không lấy bất cứ thứ gì từ trạng thái sẵn có của máy. Nhờ đó, cùng một mã nguồn luôn cho ra cùng một kết quả bất kể build trên máy nào, lúc nào. Điều này loại bỏ kiểu lỗi "trên máy tôi thì chạy được"._

Việc dựng lại các bản phát hành cũ khi chúng tôi cần sửa một lỗi (bug) trong phần mềm đang chạy trên production có thể là một thách thức. Chúng tôi hoàn thành nhiệm vụ này bằng cách dựng lại tại cùng một revision với bản build gốc và đưa thêm vào các thay đổi cụ thể đã được submit (gửi vào kho) sau thời điểm đó. Chúng tôi gọi chiến thuật này là cherry picking (hái lựa — chọn lọc đưa từng commit cụ thể vào). Bản thân các công cụ build của chúng tôi cũng được gán phiên bản dựa trên revision trong kho mã nguồn của dự án đang được build. Do đó, một dự án được build từ tháng trước sẽ không dùng phiên bản compiler của tháng này nếu cần cherry pick, bởi vì phiên bản đó có thể chứa các tính năng không tương thích hoặc không mong muốn.

### Thực Thi Các Chính Sách Và Quy Trình (Enforcement of Policies and Procedures)

Nhiều lớp bảo mật và kiểm soát truy cập (access control) quyết định ai có thể thực hiện các thao tác cụ thể khi phát hành một dự án. Các thao tác bị kiểm soát (gated operation) bao gồm:

- Phê duyệt các thay đổi mã nguồn — thao tác này được quản lý thông qua các tệp cấu hình rải rác khắp codebase
- Chỉ định các hành động cần thực hiện trong release process
- Tạo một bản phát hành mới
- Phê duyệt đề xuất tích hợp ban đầu (initial integration proposal — đây là một yêu cầu thực hiện build tại một số revision cụ thể trong kho mã nguồn) và các lần cherry pick tiếp theo
- Triển khai một bản phát hành mới
- Thực hiện các thay đổi đối với cấu hình build của một dự án

Gần như tất cả các thay đổi đối với codebase đều yêu cầu một lần code review (rà soát mã), vốn là một hành động được tinh gọn và tích hợp vào quy trình làm việc bình thường của lập trình viên (developer workflow) của chúng tôi. Hệ thống phát hành tự động của chúng tôi tạo ra một báo cáo về tất cả các thay đổi có trong một bản phát hành, báo cáo này được lưu trữ cùng với các build artifact (sản phẩm phụ của quá trình build) khác. Bằng cách cho phép SRE hiểu được những thay đổi nào nằm trong một bản phát hành mới của một dự án, báo cáo này có thể giúp đẩy nhanh việc gỡ rối khi có vấn đề với một bản phát hành.

---

¹ Google sử dụng một kho mã nguồn hợp nhất kiểu nguyên khối (monolithic unified source code repository); xem [Pot16].



## Continuous Build and Deployment (Build và triển khai liên tục)

Google đã phát triển một hệ thống release (phát hành) tự động có tên là Rapid. Rapid là một hệ thống tận dụng một loạt công nghệ của Google để cung cấp một framework (khung làm việc) giúp tạo ra các bản release có khả năng mở rộng (scalable), hermetic (khép kín, độc lập với môi trường bên ngoài) và đáng tin cậy (reliable). Các phần sau đây mô tả vòng đời phần mềm tại Google và cách nó được quản lý bằng Rapid cùng các công cụ liên quan khác.

### Building (Xây dựng bản build)

Blaze2 là công cụ build mà Google lựa chọn. Nó hỗ trợ build các binary (tệp nhị phân thực thi) từ một loạt ngôn ngữ, bao gồm các ngôn ngữ tiêu chuẩn của chúng tôi là C++, Java, Python, Go và JavaScript. Các kỹ sư dùng Blaze để định nghĩa các build target (mục tiêu build, ví dụ kết quả đầu ra của một bản build, chẳng hạn một tệp JAR), và để chỉ định các dependency (phụ thuộc) cho từng target. Khi thực hiện một bản build, Blaze tự động build luôn các dependency target.

Các build target dành cho binary và unit test (kiểm thử đơn vị) được định nghĩa trong các tệp cấu hình dự án của Rapid. Những cờ (flag) riêng cho từng dự án, chẳng hạn một mã định danh build (build identifier) duy nhất, được Rapid truyền sang Blaze. Tất cả các binary đều hỗ trợ một cờ hiển thị ngày build, số revision (số phiên bản chỉnh sửa) và build identifier, nhờ đó chúng tôi có thể dễ dàng liên kết một binary với bản ghi về cách nó được build ra.

### Branching (Phân nhánh)

Toàn bộ code được check in (đưa vào) nhánh chính (main branch) của cây mã nguồn (mainline). Tuy nhiên, hầu hết các dự án lớn không release trực tiếp từ mainline. Thay vào đó, chúng tôi tách nhánh (branch) ra từ mainline tại một revision cụ thể và không bao giờ merge (gộp) các thay đổi từ nhánh đó ngược lại vào mainline. Các bản sửa lỗi (bug fix) được submit (gửi vào) mainline rồi sau đó được cherry pick (chọn lọc và áp riêng một commit cụ thể) sang nhánh để đưa vào bản release. Cách làm này tránh việc vô tình lôi theo các thay đổi không liên quan đã được submit vào mainline kể từ khi bản build gốc được tạo ra. Bằng phương pháp branch và cherry pick này, chúng tôi biết chính xác nội dung của mỗi bản release.

> _**Giải thích:** Mô hình "trunk-based development" của Google: mọi người cùng commit vào một nhánh duy nhất (mainline). Khi sắp phát hành, đội ngũ tách một nhánh release riêng tại một thời điểm cố định, rồi chỉ "cherry pick" đúng những bug fix cần thiết vào nhánh đó — thay vì gộp toàn bộ thay đổi mới. Nhờ vậy bản release không bị lẫn các tính năng đang dở dang hay chưa được kiểm chứng từ mainline, và nội dung mỗi bản phát hành luôn xác định và truy vết được._

### Testing (Kiểm thử)

Một hệ thống test liên tục (continuous test) chạy các unit test trên code trong mainline mỗi khi có một thay đổi được submit, cho phép chúng tôi phát hiện nhanh các lỗi build và lỗi test. Đội release engineering (kỹ thuật phát hành) khuyến nghị rằng các test target của continuous build nên trùng khớp với chính các test target làm cổng kiểm soát (gate) việc release dự án. Chúng tôi cũng khuyến nghị nên tạo các bản release tại số revision (phiên bản) của bản continuous test build gần nhất đã hoàn thành thành công tất cả các test. Những biện pháp này làm giảm khả năng các thay đổi tiếp theo được thực hiện trên mainline sẽ gây ra lỗi trong bản build được tạo ra tại thời điểm release.

Trong quá trình release, chúng tôi chạy lại các unit test bằng release branch (nhánh phát hành) và tạo một dấu vết kiểm tra (audit trail) cho thấy tất cả các test đều đã pass (vượt qua). Bước này quan trọng vì nếu một bản release có liên quan đến các cherry pick, thì release branch có thể chứa một phiên bản code không tồn tại ở bất kỳ đâu trên mainline. Chúng tôi muốn đảm bảo rằng các test pass trong đúng bối cảnh của những gì thực sự đang được release.

Để bổ trợ cho hệ thống continuous test, chúng tôi sử dụng một môi trường kiểm thử độc lập, chạy các test ở cấp độ hệ thống (system-level test) trên các build artifact (sản phẩm tạo ra từ bản build) đã được đóng gói. Các test này có thể được khởi chạy thủ công hoặc từ Rapid.

### Packaging (Đóng gói)

Phần mềm được phân phối tới các máy production của chúng tôi thông qua Midas Package Manager (MPM) [McN14c]. MPM lắp ráp các gói (package) dựa trên các quy tắc Blaze liệt kê những build artifact cần đưa vào, cùng với chủ sở hữu (owner) và quyền hạn (permission) của chúng. Các package được đặt tên (ví dụ search/shakespeare/frontend), được gán phiên bản bằng một hash (giá trị băm) duy nhất, và được ký (sign) để đảm bảo tính xác thực (authenticity). MPM hỗ trợ gắn nhãn (label) cho một phiên bản package cụ thể. Rapid gắn một label chứa build ID, điều này đảm bảo rằng một package có thể được tham chiếu một cách duy nhất bằng tên của package cộng với label này.

Các label có thể được gắn cho một MPM package để chỉ ra vị trí của package đó trong quy trình release (ví dụ dev, canary, hoặc production). Nếu bạn gắn một label đang tồn tại cho một package mới, label sẽ tự động được chuyển từ package cũ sang package mới. Ví dụ: nếu một package được gắn label canary, thì người sau đó cài đặt phiên bản canary của package đó sẽ tự động nhận được phiên bản mới nhất của package mang label canary.

> _**Giải thích:** "canary" (canary deployment — triển khai kiểu chim hoàng yến) là cách phát hành phiên bản mới cho một nhóm nhỏ máy/người dùng trước, để quan sát xem có sự cố không trước khi mở rộng ra toàn bộ. Cơ chế label "di chuyển" giúp việc trỏ tới "phiên bản canary mới nhất" luôn tự động cập nhật mà không cần đổi tên tham chiếu._

### Rapid

Hình 8-1 cho thấy các thành phần chính của hệ thống Rapid. Rapid được cấu hình bằng các tệp gọi là blueprint (bản thiết kế). Blueprint được viết bằng một ngôn ngữ cấu hình nội bộ và được dùng để định nghĩa các build và test target, các quy tắc cho việc deployment (triển khai), cùng thông tin quản trị (như chủ sở hữu dự án). Các danh sách kiểm soát truy cập dựa trên vai trò (role-based access control list) xác định ai có thể thực hiện những hành động cụ thể nào trên một dự án Rapid.

_(Hình 8-1: Sơ đồ đơn giản hóa về kiến trúc của Rapid, thể hiện các thành phần chính của hệ thống)_

Mỗi dự án Rapid có các workflow (luồng công việc) định nghĩa những hành động cần thực hiện trong quá trình release. Các hành động trong một workflow có thể được thực hiện tuần tự hoặc song song, và một workflow có thể khởi chạy các workflow khác. Rapid điều phối (dispatch) các yêu cầu công việc tới những task chạy dưới dạng một Borg job (công việc trên hệ thống Borg) trên các máy chủ production của chúng tôi. Vì Rapid sử dụng hạ tầng production của chúng tôi nên nó có thể xử lý hàng nghìn yêu cầu release cùng một lúc.

Một quy trình release điển hình diễn ra như sau:

1. Rapid dùng số revision tích hợp (integration revision number) được yêu cầu (thường lấy tự động từ hệ thống continuous test của chúng tôi) để tạo một release branch.
2. Rapid dùng Blaze để biên dịch (compile) tất cả các binary và chạy các unit test, thường thực hiện hai bước này song song. Việc biên dịch và kiểm thử diễn ra trong các môi trường dành riêng cho từng tác vụ cụ thể đó, thay vì diễn ra ngay trong Borg job nơi workflow của Rapid đang chạy. Sự tách biệt này cho phép chúng tôi dễ dàng song song hóa công việc.
3. Sau đó các build artifact sẵn sàng cho việc system testing (kiểm thử hệ thống) và canary deployment. Một canary deployment điển hình bao gồm việc khởi chạy một vài job trong môi trường production của chúng tôi sau khi hoàn thành các system test.
4. Kết quả của từng bước trong quy trình đều được ghi log. Một báo cáo về tất cả các thay đổi kể từ bản release gần nhất sẽ được tạo ra.

Rapid cho phép chúng tôi quản lý các release branch và cherry pick; từng yêu cầu cherry pick riêng lẻ có thể được phê duyệt hoặc từ chối đưa vào một bản release.

### Deployment (Triển khai)

Rapid thường được dùng để trực tiếp điều khiển các đợt triển khai đơn giản. Nó cập nhật các Borg job để sử dụng các MPM package vừa được build, dựa trên các định nghĩa deployment trong các tệp blueprint và các bộ thực thi tác vụ (task executor) chuyên dụng.

Đối với những đợt triển khai phức tạp hơn, chúng tôi sử dụng Sisyphus, một framework tự động hóa rollout (triển khai dần) đa dụng do SRE phát triển. Một rollout là một đơn vị công việc mang tính logic, được cấu thành từ một hoặc nhiều task riêng lẻ. Sisyphus cung cấp một tập hợp các lớp (class) Python có thể được mở rộng để hỗ trợ bất kỳ quy trình deployment nào. Nó có một dashboard (bảng điều khiển) cho phép kiểm soát chi tiết hơn về cách rollout được thực hiện, và cung cấp một cách để monitor (giám sát) tiến độ của rollout.

Trong một đợt tích hợp điển hình, Rapid tạo một rollout trong một Sisyphus job chạy dài. Rapid biết build label gắn với MPM package mà nó đã tạo, và có thể chỉ định build label đó khi tạo rollout trong Sisyphus. Sisyphus dùng build label để xác định phiên bản nào của các MPM package nên được triển khai.

Với Sisyphus, quy trình rollout có thể đơn giản hay phức tạp tùy theo nhu cầu. Ví dụ, nó có thể cập nhật tất cả các job liên quan ngay lập tức, hoặc nó có thể rollout một binary mới ra các cluster (cụm máy) lần lượt trong khoảng thời gian vài giờ.

Mục tiêu của chúng tôi là điều chỉnh quy trình deployment cho phù hợp với hồ sơ rủi ro (risk profile) của một dịch vụ nhất định. Trong các môi trường development hoặc pre-production (tiền-production), chúng tôi có thể build mỗi giờ và push (đẩy) các bản release một cách tự động khi tất cả các test pass. Đối với các dịch vụ lớn hướng tới người dùng (user-facing), chúng tôi có thể push bằng cách bắt đầu từ một cluster rồi mở rộng theo cấp số nhân (exponentially) cho đến khi tất cả các cluster được cập nhật. Đối với những phần hạ tầng nhạy cảm, chúng tôi có thể kéo dài quá trình rollout trong vài ngày, đan xen chúng giữa các instance (thực thể) ở những vùng địa lý khác nhau.

> _**Giải thích:** Đây là nguyên tắc cốt lõi: tốc độ và mức độ thận trọng khi triển khai phải tương xứng với rủi ro. Dịch vụ ít rủi ro thì push tự động liên tục; dịch vụ quan trọng/nhạy cảm thì rollout chậm, theo từng cluster và từng khu vực địa lý, để nếu có sự cố thì phạm vi ảnh hưởng còn nhỏ và có thời gian phát hiện, ngăn chặn._

---

2 Blaze đã được mã nguồn mở dưới tên Bazel. Xem "Bazel FAQ" trên website của Bazel, http://bazel.io/faq.html.


## Quản lý cấu hình (Configuration Management)

Quản lý cấu hình là một lĩnh vực mà release engineer và SRE cộng tác đặc biệt chặt chẽ. Mặc dù quản lý cấu hình thoạt nhìn có vẻ là một bài toán đơn giản đến mức dễ đánh lừa, nhưng các thay đổi cấu hình lại là một nguồn tiềm tàng gây ra mất ổn định. Vì vậy, cách tiếp cận của chúng tôi trong việc phát hành và quản lý cấu hình của hệ thống và dịch vụ đã tiến hóa đáng kể theo thời gian. Ngày nay chúng tôi dùng vài mô hình để phân phối các tệp cấu hình, như được mô tả trong các đoạn sau đây. Tất cả các phương án đều bao gồm việc lưu trữ cấu hình trong source code repository (kho mã nguồn) chính của chúng tôi và áp đặt một yêu cầu code review nghiêm ngặt.

**Dùng mainline (nhánh chính) cho cấu hình.** Đây là phương pháp đầu tiên được dùng để cấu hình các dịch vụ trong Borg (và các hệ thống tiền thân của Borg). Với phương án này, các developer và SRE chỉnh sửa các tệp cấu hình ở đầu (head) của nhánh chính. Các thay đổi được review rồi sau đó được áp dụng vào hệ thống đang chạy. Kết quả là việc phát hành binary (binary release) và các thay đổi cấu hình được tách rời (decoupled) khỏi nhau. Tuy đơn giản về mặt khái niệm lẫn quy trình, kỹ thuật này thường dẫn đến sự lệch pha (skew) giữa phiên bản tệp cấu hình đã được check-in và phiên bản tệp cấu hình đang chạy, bởi vì các job phải được cập nhật thì mới tiếp nhận được các thay đổi.

**Đưa các tệp cấu hình và binary vào cùng một package MPM.** Đối với các dự án có ít tệp cấu hình hoặc các dự án mà các tệp đó (hoặc một tập con của các tệp) thay đổi theo mỗi chu kỳ phát hành (release cycle), các tệp cấu hình có thể được đưa vào trong package MPM cùng với các binary. Tuy chiến lược này hạn chế tính linh hoạt vì nó ràng buộc binary và các tệp cấu hình chặt với nhau, nhưng nó đơn giản hóa việc triển khai (deployment), bởi vì nó chỉ đòi hỏi cài đặt một package duy nhất.

**Đóng gói các tệp cấu hình vào các "configuration package" (package cấu hình) MPM.** Chúng tôi có thể áp dụng nguyên tắc hermetic (khép kín, tự chứa) cho việc quản lý cấu hình. Các cấu hình của binary có xu hướng bị ràng buộc chặt với những phiên bản cụ thể của binary, vì thế chúng tôi tận dụng các hệ thống build và đóng gói để chụp nhanh (snapshot) và phát hành các tệp cấu hình cùng với các binary của chúng. Tương tự như cách chúng tôi xử lý binary, chúng tôi có thể dùng build ID để dựng lại cấu hình tại một thời điểm cụ thể.

Ví dụ, một thay đổi triển khai một tính năng mới có thể được phát hành kèm với một thiết lập flag (cờ) để cấu hình tính năng đó. Bằng cách tạo ra hai package MPM, một cho binary và một cho cấu hình, chúng tôi giữ được khả năng thay đổi từng package một cách độc lập. Nghĩa là, nếu tính năng được phát hành với thiết lập flag là `first_folio` nhưng chúng tôi nhận ra rằng đáng lẽ nó phải là `bad_quarto`, chúng tôi có thể cherry pick thay đổi đó vào nhánh phát hành (release branch), build lại package cấu hình, và triển khai nó. Cách tiếp cận này có lợi thế là không đòi hỏi phải build một binary mới.

Chúng tôi có thể tận dụng tính năng gắn nhãn (labeling) của MPM để chỉ ra những phiên bản của các package MPM nào nên được cài đặt cùng nhau. Một nhãn `much_ado` có thể được áp dụng cho các package MPM được mô tả ở đoạn trước, điều này cho phép chúng tôi lấy về cả hai package bằng nhãn này. Khi một phiên bản mới của dự án được build, nhãn `much_ado` sẽ được áp dụng cho các package mới. Bởi vì các tag này là duy nhất trong namespace (không gian tên) của một package MPM, chỉ package mới nhất mang tag đó mới được dùng.

**Đọc các tệp cấu hình từ một kho lưu trữ bên ngoài (external store).** Một số dự án có các tệp cấu hình cần thay đổi thường xuyên hoặc thay đổi động (tức là trong khi binary đang chạy). Các tệp này có thể được lưu trong Chubby, Bigtable, hoặc hệ thống tệp dựa trên mã nguồn (source-based filesystem) của chúng tôi [Kem11].

Tóm lại, chủ sở hữu của dự án cân nhắc các tùy chọn khác nhau để phân phối và quản lý các tệp cấu hình rồi quyết định cách nào hoạt động tốt nhất tùy theo từng trường hợp cụ thể.

## Kết luận (Conclusions)

Tuy chương này đã bàn cụ thể về cách tiếp cận của Google đối với release engineering (kỹ thuật phát hành) cũng như những cách thức mà release engineer làm việc và cộng tác với SRE, những thực hành này cũng có thể được áp dụng rộng rãi hơn.

### Không chỉ dành riêng cho Googler (It's Not Just for Googlers)

Khi được trang bị đúng công cụ, có automation (tự động hóa) thích hợp, và có các chính sách được định nghĩa rõ ràng, các developer và SRE lẽ ra không cần phải lo lắng về việc phát hành phần mềm. Việc phát hành có thể nhẹ nhàng đến mức chỉ đơn giản là nhấn một nút.

Đa số các công ty đều phải đối mặt với cùng một tập các bài toán về release engineering, bất kể quy mô của họ hay các công cụ họ dùng là gì: Bạn nên xử lý việc đánh phiên bản (versioning) cho các package của mình như thế nào? Bạn nên dùng mô hình build và deploy liên tục (continuous build and deploy), hay thực hiện build định kỳ? Bạn nên phát hành thường xuyên đến mức nào? Bạn nên dùng các chính sách quản lý cấu hình nào? Những release metric (chỉ số phát hành) nào đáng quan tâm?

Các Release Engineer của Google đã phát triển các công cụ của riêng mình vì nhu cầu bắt buộc, bởi các công cụ mã nguồn mở hoặc do nhà cung cấp (vendor) cung cấp không hoạt động được ở quy mô mà chúng tôi đòi hỏi. Các công cụ tùy chỉnh (custom tool) cho phép chúng tôi đưa vào những chức năng để hỗ trợ (và thậm chí áp đặt) các chính sách về quy trình phát hành (release process). Tuy nhiên, các chính sách này trước tiên phải được định nghĩa thì mới bổ sung được những tính năng phù hợp vào các công cụ của chúng tôi, và mọi công ty đều nên bỏ công sức ra để định nghĩa các quy trình phát hành của mình dù cho các quy trình đó có thể tự động hóa và/hoặc áp đặt được hay không.

### Bắt đầu Release Engineering ngay từ đầu (Start Release Engineering at the Beginning)

Release engineering thường bị xem là chuyện tính sau (afterthought), và lối tư duy này phải thay đổi khi các nền tảng và dịch vụ tiếp tục tăng trưởng về quy mô lẫn độ phức tạp.

Các đội nên dự trù ngân sách cho các nguồn lực release engineering ngay từ đầu chu kỳ phát triển sản phẩm. Đưa các thực hành và quy trình tốt vào sớm thì rẻ hơn là phải cải tạo lại (retrofit) hệ thống của bạn về sau.

Điều thiết yếu là các developer, SRE, và release engineer phải làm việc cùng nhau. Release engineer cần hiểu được ý đồ về cách thức mã (code) nên được build và deploy như thế nào. Các developer không nên build rồi "ném kết quả qua hàng rào" để release engineer xử lý.

Từng đội dự án quyết định khi nào release engineering bắt đầu tham gia vào một dự án. Bởi release engineering vẫn còn là một bộ môn tương đối non trẻ, các quản lý không phải lúc nào cũng lập kế hoạch và dự trù ngân sách cho release engineering trong các giai đoạn đầu của một dự án. Do đó, khi cân nhắc cách kết hợp các thực hành release engineering vào, hãy chắc chắn rằng bạn xem xét vai trò của nó khi áp dụng cho toàn bộ vòng đời (lifecycle) của sản phẩm hay dịch vụ của bạn — đặc biệt là các giai đoạn đầu.

### Thêm thông tin (More Information)

Để biết thêm thông tin về release engineering, hãy xem các bài thuyết trình sau đây, mỗi bài đều có video xem được trực tuyến:

- *How Embracing Continuous Release Reduced Change Complexity* (Việc đón nhận phát hành liên tục đã giảm độ phức tạp của thay đổi như thế nào), USENIX Release Engineering Summit West 2014, [Dic14]
- *Maintaining Consistency in a Massively Parallel Environment* (Duy trì tính nhất quán trong một môi trường song song quy mô lớn), USENIX Configuration Management Summit 2013, [McN13]
- *The 10 Commandments of Release Engineering* (10 điều răn của Release Engineering), 2nd International Workshop on Release Engineering 2014, [McN14b]
- *Distributing Software in a Massively Parallel Environment* (Phân phối phần mềm trong một môi trường song song quy mô lớn), LISA 2014, [McN14c]



