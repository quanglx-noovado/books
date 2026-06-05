# Chương 2 · The Production Environment at Google, from the Viewpoint of an SRE (Môi trường Production tại Google — từ góc nhìn của một SRE)

> Bản dịch tiếng Việt sách **"Site Reliability Engineering"** (Google, O'Reilly 2016). Dịch **đầy đủ, không lược bỏ** (đã qua bước verify đối chiếu); giữ nguyên thuật ngữ kỹ thuật/SRE tiếng Anh (Borg, Bigtable, cluster, datacenter, RPC, Chubby…), kèm giải thích _in nghiêng_ ở chỗ cần ngữ cảnh. Dùng cho mục đích học cá nhân.



_Viết bởi JC van Winkel_
_Biên tập bởi Betsy Beyer_

Các datacenter của Google rất khác so với hầu hết những datacenter thông thường và những server farm (trang trại máy chủ) quy mô nhỏ. Những khác biệt này đặt ra cả những vấn đề lẫn những cơ hội bổ sung. Chương này thảo luận về các thách thức và cơ hội đặc trưng cho các datacenter của Google, đồng thời giới thiệu thuật ngữ được sử dụng xuyên suốt cuốn sách.

## Hardware (Phần cứng)

Phần lớn tài nguyên tính toán của Google nằm trong các datacenter do Google tự thiết kế, với hệ thống phân phối điện, làm mát, networking và phần cứng tính toán độc quyền (xem [Bar13]). Khác với các datacenter "colocation" tiêu chuẩn (loại datacenter cho thuê chỗ đặt thiết bị, nơi mỗi khách hàng mang phần cứng riêng của mình đến), phần cứng tính toán trong một datacenter do Google thiết kế thì đồng nhất trên toàn bộ.¹ Để loại bỏ sự nhầm lẫn giữa phần cứng máy chủ và phần mềm máy chủ, chúng tôi sử dụng thuật ngữ sau đây xuyên suốt cuốn sách:

Machine (Máy)
: Một bộ phận phần cứng (hoặc cũng có thể là một VM)

Server (Máy chủ)
: Một phần mềm hiện thực một service (dịch vụ)

> _**Giải thích:** Đây là điểm cốt lõi cần nắm: trong cả cuốn sách, "machine" là phần cứng vật lý (hoặc máy ảo), còn "server" là phần mềm chạy bên trên. Cách dùng này ngược với thói quen thông thường, nơi người ta hay gọi cả cục máy vật lý là "server". Ví dụ đời thực: "machine" giống như một căn nhà, còn "server" giống như những người thuê nhà — một căn nhà có thể chứa nhiều người thuê khác nhau theo thời gian._

Một machine có thể chạy bất kỳ server nào, nên chúng tôi không dành riêng các machine cụ thể cho các chương trình server cụ thể. Chẳng hạn, không có machine cụ thể nào chuyên chạy mail server của chúng tôi cả. Thay vào đó, việc cấp phát tài nguyên được xử lý bởi cluster operating system (hệ điều hành cấp cluster) của chúng tôi, là Borg.

Chúng tôi nhận thấy cách dùng từ *server* này là bất thường. Cách dùng phổ biến của từ này gộp chung "binary chấp nhận kết nối mạng" với machine, nhưng việc phân biệt giữa hai khái niệm là quan trọng khi nói về điện toán tại Google. Một khi đã quen với cách chúng tôi dùng *server*, bạn sẽ thấy rõ hơn vì sao việc dùng thuật ngữ chuyên biệt này lại hợp lý, không chỉ trong nội bộ Google mà còn trong toàn bộ phần còn lại của cuốn sách.

Hình 2-1 minh họa topology (cấu trúc liên kết) của một datacenter của Google:

- Hàng chục machine được đặt trong một rack (tủ rack).
- Các rack đứng thành một hàng (row).
- Một hoặc nhiều hàng tạo thành một cluster (cụm máy).
- Thông thường một tòa nhà datacenter chứa nhiều cluster.
- Nhiều tòa nhà datacenter nằm gần nhau tạo thành một campus (khu phức hợp).

_(Hình 2-1: Ví dụ về topology của một campus datacenter của Google)_

Các machine trong một datacenter nhất định cần có khả năng giao tiếp với nhau, nên chúng tôi đã tạo ra một virtual switch (switch ảo) rất nhanh với hàng chục nghìn cổng. Chúng tôi đạt được điều này bằng cách kết nối hàng trăm switch do Google tự chế tạo trong một Clos network fabric [Clos53] (kiến trúc mạng Clos) có tên Jupiter [Sin15]. Ở cấu hình lớn nhất của nó, Jupiter hỗ trợ bisection bandwidth (băng thông phân đôi) 1,3 Pbps giữa các server.

> _**Giải thích:** Bisection bandwidth là một thước đo dung lượng mạng: hãy tưởng tượng bạn cắt đôi mạng thành hai nửa bằng nhau, thì đó là tổng băng thông tối đa có thể đi qua "lát cắt" giữa hai nửa đó. Con số càng lớn thì mạng càng có khả năng cho nhiều máy "nói chuyện" đồng thời mà không bị nghẽn cổ chai._

Các datacenter được kết nối với nhau qua backbone network (mạng trục) trải khắp toàn cầu của chúng tôi là B4 [Jai13]. B4 là một kiến trúc software-defined networking (mạng điều khiển bằng phần mềm) (và sử dụng giao thức truyền thông chuẩn mở OpenFlow). Nó cung cấp băng thông khổng lồ cho một số lượng vừa phải các site, và sử dụng elastic bandwidth allocation (cấp phát băng thông co giãn) để tối đa hóa băng thông trung bình [Kum15].

## System Software That "Organizes" the Hardware (Phần mềm hệ thống "tổ chức" phần cứng)

Phần cứng của chúng tôi phải được điều khiển và quản trị bởi phần mềm có khả năng xử lý quy mô khổng lồ. Lỗi phần cứng (hardware failure) là một vấn đề đáng chú ý mà chúng tôi quản lý bằng phần mềm. Với số lượng lớn các thành phần phần cứng trong một cluster, lỗi phần cứng xảy ra khá thường xuyên. Trong một cluster đơn lẻ trong một năm điển hình, hàng nghìn machine hỏng và hàng nghìn ổ cứng hư; khi nhân lên với số lượng cluster mà chúng tôi vận hành trên toàn cầu, những con số này trở nên đến mức choáng ngợp. Vì vậy, chúng tôi muốn trừu tượng hóa (abstract away) những vấn đề như thế ra khỏi tầm nhìn của người dùng, và các team vận hành dịch vụ của chúng tôi cũng tương tự không muốn bị làm phiền bởi lỗi phần cứng. Mỗi campus datacenter có những team chuyên trách bảo trì phần cứng và hạ tầng datacenter.

### Managing Machines (Quản lý các machine)

Borg, được minh họa trong Hình 2-2, là một distributed cluster operating system (hệ điều hành cluster phân tán) [Ver15], tương tự như Apache Mesos.² Borg quản lý các job của nó ở cấp cluster.

_(Hình 2-2: Kiến trúc cluster Borg ở mức tổng quan)_

Borg chịu trách nhiệm chạy các job của người dùng, vốn có thể là các server chạy vô thời hạn hoặc các batch process (tiến trình xử lý theo lô) như một MapReduce [Dea04]. Một job có thể bao gồm nhiều hơn một (và đôi khi là hàng nghìn) task giống hệt nhau, vừa vì lý do reliability (độ tin cậy) vừa bởi một tiến trình đơn lẻ thường không thể xử lý hết toàn bộ lưu lượng (traffic) của cluster. Khi Borg khởi động một job, nó tìm các machine cho các task và bảo các machine đó khởi chạy chương trình server. Sau đó Borg liên tục monitor (giám sát) các task này. Nếu một task gặp trục trặc, nó sẽ bị kill (giết tiến trình) và khởi động lại, có thể là trên một machine khác.

Vì các task được cấp phát một cách linh hoạt trên các machine, chúng tôi không thể chỉ đơn thuần dựa vào địa chỉ IP và số cổng (port) để tham chiếu đến các task. Chúng tôi giải quyết vấn đề này bằng một lớp gián tiếp (level of indirection) bổ sung: khi khởi động một job, Borg cấp phát một cái tên và một số chỉ mục (index number) cho mỗi task bằng Borg Naming Service (BNS). Thay vì dùng địa chỉ IP và số cổng, các tiến trình khác kết nối tới các Borg task thông qua tên BNS, và tên này được BNS dịch sang địa chỉ IP và số cổng. Ví dụ, một đường dẫn BNS có thể là một chuỗi như `/bns/<cluster>/<user>/<job name>/<task number>`, và nó sẽ phân giải (resolve) thành `<IP address>:<port>`.

Borg cũng chịu trách nhiệm cấp phát tài nguyên cho các job. Mỗi job cần chỉ định tài nguyên mà nó yêu cầu (ví dụ: 3 CPU core, 2 GiB RAM). Sử dụng danh sách yêu cầu của tất cả các job, Borg có thể binpack (xếp gọn như đóng thùng) các task lên các machine theo cách tối ưu, đồng thời cũng tính đến các failure domain (miền lỗi) (ví dụ: Borg sẽ không chạy tất cả các task của một job trên cùng một rack, vì làm vậy có nghĩa là switch đầu rack — top of rack switch — trở thành một single point of failure, tức điểm hỏng hóc đơn lẻ làm sập cả job đó).

> _**Giải thích:** "Binpacking" là bài toán xếp đồ vào thùng sao cho tiết kiệm nhất — giống như xếp hành lý vào vali sao cho dùng ít vali nhất. Borg làm điều tương tự với các task lên các machine. Còn "failure domain" là một nhóm thiết bị cùng chia sẻ một điểm hỏng chung; nếu xếp tất cả task vào cùng một failure domain (như cùng một rack), thì khi điểm chung đó hỏng (ví dụ switch đầu rack), toàn bộ job sẽ sập cùng lúc — nên Borg cố ý trải task ra nhiều rack._

Nếu một task cố gắng dùng nhiều tài nguyên hơn lượng nó đã yêu cầu, Borg sẽ kill task đó và khởi động lại nó (vì một task crashloop chậm — liên tục crash rồi khởi động lại — thường vẫn dễ chấp nhận hơn một task hoàn toàn không được khởi động lại).

### Storage (Lưu trữ)

Các task có thể dùng ổ đĩa local trên machine như một vùng nháp (scratch pad), nhưng chúng tôi có một vài tùy chọn cluster storage (lưu trữ cấp cluster) cho lưu trữ lâu dài (và cuối cùng thì ngay cả vùng nháp rồi cũng sẽ chuyển sang mô hình cluster storage). Những thứ này có thể so sánh với Lustre và Hadoop Distributed File System (HDFS), cả hai đều là các cluster filesystem (hệ thống tệp cấp cluster) mã nguồn mở.

Lớp storage chịu trách nhiệm cung cấp cho người dùng quyền truy cập dễ dàng và đáng tin cậy vào dung lượng lưu trữ sẵn có của một cluster. Như được trình bày trong Hình 2-3, storage có nhiều lớp:

1. Lớp thấp nhất được gọi là D (viết tắt của disk, mặc dù D dùng cả ổ đĩa quay — spinning disk — lẫn lưu trữ flash). D là một fileserver chạy trên gần như mọi machine trong một cluster. Tuy nhiên, những người dùng muốn truy cập dữ liệu của mình lại không muốn phải nhớ machine nào đang lưu trữ dữ liệu của họ, và đó là lúc lớp tiếp theo phát huy vai trò.

2. Một lớp nằm trên D có tên Colossus tạo ra một filesystem trải rộng toàn cluster, cung cấp các ngữ nghĩa filesystem thông thường, cũng như replication (sao chép bản dữ liệu) và encryption (mã hóa). Colossus là phiên bản kế nhiệm của GFS, tức Google File System [Ghe03].

3. Có một vài service kiểu cơ sở dữ liệu được xây dựng trên nền Colossus:

   a. Bigtable [Cha06] là một hệ cơ sở dữ liệu NoSQL có thể xử lý các cơ sở dữ liệu lớn cỡ petabyte. Một Bigtable là một bản đồ (map) thưa, phân tán, bền vững, đa chiều và được sắp xếp, được lập chỉ mục bằng row key (khóa hàng), column key (khóa cột) và timestamp (dấu thời gian); mỗi giá trị trong map là một mảng byte không được diễn giải. Bigtable hỗ trợ replication xuyên datacenter theo kiểu eventually consistent (nhất quán cuối cùng).

   b. Spanner [Cor12] cung cấp một giao diện kiểu SQL cho những người dùng đòi hỏi tính nhất quán (consistency) thực sự trên phạm vi toàn cầu.

   c. Một vài hệ cơ sở dữ liệu khác, chẳng hạn Blobstore, cũng có sẵn. Mỗi tùy chọn này đi kèm với bộ đánh đổi (trade-off) riêng của nó (xem Chương 26).

_(Hình 2-3: Các phần trong tầng lưu trữ (storage stack) của Google)_

### Networking (Mạng)

Phần cứng mạng của Google được điều khiển theo một vài cách. Như đã thảo luận ở trên, chúng tôi sử dụng một software-defined network dựa trên OpenFlow. Thay vì dùng phần cứng định tuyến (routing) "thông minh", chúng tôi dựa vào các thành phần switching "ngốc nghếch" rẻ tiền hơn, kết hợp với một controller trung tâm (được nhân đôi để dự phòng) chuyên tính toán trước các đường đi tốt nhất xuyên qua mạng. Nhờ đó, chúng tôi có thể chuyển các quyết định routing tốn nhiều tài nguyên tính toán ra khỏi các router và chỉ dùng phần cứng switching đơn giản.

Băng thông mạng cần được cấp phát một cách khôn ngoan. Giống như cách Borg giới hạn tài nguyên tính toán mà một task có thể dùng, Bandwidth Enforcer (BwE — bộ thực thi/cưỡng chế băng thông) quản lý băng thông sẵn có để tối đa hóa băng thông trung bình khả dụng. Việc tối ưu băng thông không chỉ là chuyện chi phí: centralized traffic engineering (kỹ thuật điều phối lưu lượng tập trung) đã được chứng minh là giải quyết được một số vấn đề mà theo cách truyền thống cực kỳ khó giải quyết nếu chỉ kết hợp định tuyến phân tán và traffic engineering [Kum15].

Một số service có các job chạy trong nhiều cluster, vốn được phân tán khắp thế giới. Nhằm giảm thiểu latency (độ trễ) cho các dịch vụ phân tán toàn cầu, chúng tôi muốn hướng người dùng đến datacenter gần nhất còn capacity (dung lượng/năng lực phục vụ) khả dụng. Global Software Load Balancer (GSLB — bộ cân bằng tải toàn cầu bằng phần mềm) của chúng tôi thực hiện load balancing (cân bằng tải) ở ba cấp độ:

- Load balancing theo địa lý cho các yêu cầu DNS (ví dụ, tới www.google.com), được mô tả trong Chương 19
- Load balancing ở cấp dịch vụ người dùng (ví dụ, YouTube hoặc Google Maps)
- Load balancing ở cấp Remote Procedure Call (RPC — lời gọi thủ tục từ xa), được mô tả trong Chương 20

Chủ sở hữu dịch vụ (service owner) chỉ định một cái tên ký hiệu (symbolic name) cho một service, một danh sách các địa chỉ BNS của các server, và capacity sẵn có tại mỗi vị trí (thường được đo bằng queries per second — số truy vấn mỗi giây). GSLB sau đó sẽ hướng lưu lượng đến các địa chỉ BNS.

---

**Chú thích:**

¹ À thì, đại khái là như nhau. Phần lớn là vậy. Trừ những thứ khác nhau ra. Một số datacenter rốt cuộc có nhiều thế hệ phần cứng tính toán, và đôi khi chúng tôi nâng cấp bổ sung cho các datacenter sau khi chúng đã được xây xong. Nhưng nhìn chung, phần cứng datacenter của chúng tôi là đồng nhất.

² Một số bạn đọc có thể quen thuộc hơn với hậu duệ của Borg là Kubernetes — một framework điều phối (orchestration) Container Cluster mã nguồn mở do Google khởi xướng năm 2014; xem http://kubernetes.io và [Bur16]. Để biết thêm chi tiết về những điểm tương đồng giữa Borg và Apache Mesos, xem [Ver15].


## Các phần mềm hệ thống khác (Other System Software)

Một số thành phần khác trong datacenter cũng rất quan trọng.

### Dịch vụ Lock (Lock Service)

Dịch vụ lock Chubby [Bur06] cung cấp một API kiểu filesystem để quản lý các lock. Chubby xử lý các lock này xuyên suốt nhiều địa điểm datacenter. Nó sử dụng giao thức Paxos để đạt distributed consensus (đồng thuận phân tán) một cách bất đồng bộ (xem Chương 23).

Chubby cũng đóng vai trò quan trọng trong master election (bầu chọn node chủ). Khi một dịch vụ chạy năm replica (bản sao) của một job nhằm mục đích đảm bảo reliability nhưng chỉ một replica được phép thực sự làm việc, Chubby được dùng để chọn ra replica nào được phép tiếp tục.

Dữ liệu bắt buộc phải nhất quán (consistent) rất phù hợp để lưu trong Chubby. Vì lý do này, BNS dùng Chubby để lưu ánh xạ giữa các đường dẫn BNS và các cặp địa chỉ IP:port.

> _**Giải thích:** master election là tình huống nhiều bản sao của cùng một dịch vụ cùng chạy, nhưng tại một thời điểm chỉ được phép có MỘT bản đứng ra làm "chủ" để xử lý công việc (tránh hai bản cùng ghi dữ liệu gây xung đột). Chubby đóng vai trò "trọng tài" giúp các bản sao thống nhất chọn ai làm chủ. Giống như nhiều nhân viên cùng có chìa khóa kho, nhưng chỉ người cầm được "tấm thẻ duy nhất" (lock từ Chubby) mới được vào kho làm việc; các bản còn lại chờ sẵn, nếu chủ chết thì lập tức có bản khác giành thẻ và thay thế._

### Monitoring và Alerting (Giám sát và Cảnh báo)

Chúng tôi muốn đảm bảo mọi dịch vụ đều đang chạy đúng như yêu cầu. Do đó, chúng tôi chạy nhiều instance (thể hiện) của chương trình monitoring tên là Borgmon (xem Chương 10). Borgmon định kỳ "scrape" (cào, thu thập) các metric (số liệu đo đạc) từ những server được giám sát. Các metric này có thể được dùng tức thời cho alerting và cũng được lưu lại để phục vụ các góc nhìn lịch sử (ví dụ: đồ thị). Chúng tôi có thể dùng monitoring theo nhiều cách:

- Thiết lập alerting cho các vấn đề cấp tính (acute problems).
- So sánh hành vi: một bản cập nhật phần mềm có làm server nhanh hơn không?
- Khảo sát cách hành vi tiêu thụ tài nguyên (resource consumption) thay đổi theo thời gian, điều này thiết yếu cho capacity planning (lập kế hoạch dung lượng/năng lực).

## Hạ tầng phần mềm của chúng tôi (Our Software Infrastructure)

Kiến trúc phần mềm của chúng tôi được thiết kế để tận dụng hạ tầng phần cứng một cách hiệu quả nhất. Code của chúng tôi đa luồng (multithreaded) mạnh mẽ, nên một task có thể dễ dàng sử dụng nhiều core. Để hỗ trợ dashboard, monitoring và debug, mỗi server đều có một HTTP server cung cấp thông tin chẩn đoán (diagnostics) và thống kê (statistics) cho một task nhất định.

Tất cả dịch vụ của Google giao tiếp với nhau qua một hạ tầng Remote Procedure Call (RPC — lời gọi thủ tục từ xa) tên là Stubby; có một phiên bản mã nguồn mở tên là gRPC.[^3] Thường thì một lời gọi RPC vẫn được thực hiện ngay cả khi chỉ cần gọi một subroutine (chương trình con) trong chính chương trình cục bộ. Điều này giúp việc tách lời gọi ra một server khác dễ dàng hơn nếu cần thêm tính module hóa, hoặc khi codebase của một server lớn dần lên. GSLB có thể load balance các lời gọi RPC theo cùng cách mà nó load balance các dịch vụ hiển thị ra bên ngoài.

Một server nhận các yêu cầu RPC từ frontend của nó và gửi các RPC tới backend của nó. Theo thuật ngữ truyền thống, frontend được gọi là client còn backend được gọi là server. Dữ liệu được truyền đi và nhận về qua một RPC bằng protocol buffers,[^4] thường viết tắt là "protobufs," vốn tương tự như Thrift của Apache. Protocol buffers có nhiều ưu điểm so với XML trong việc serialize (tuần tự hóa) dữ liệu có cấu trúc: chúng đơn giản hơn để sử dụng, nhỏ hơn 3 đến 10 lần, nhanh hơn 20 đến 100 lần, và ít nhập nhằng hơn.

## Môi trường phát triển của chúng tôi (Our Development Environment)

Tốc độ phát triển (development velocity) rất quan trọng đối với Google, vì vậy chúng tôi đã xây dựng một môi trường phát triển hoàn chỉnh để tận dụng hạ tầng của mình [Mor12b].

Ngoại trừ một vài nhóm có repository mã nguồn mở riêng (ví dụ: Android và Chrome), các Software Engineer của Google làm việc trên một repository dùng chung duy nhất [Pot16]. Điều này có một vài hệ quả thực tiễn quan trọng đối với quy trình làm việc của chúng tôi:

- Nếu kỹ sư gặp một vấn đề ở một component nằm ngoài dự án của họ, họ có thể sửa vấn đề đó, gửi các thay đổi đề xuất ("changelist," hay CL) cho người sở hữu để review, rồi submit (nộp) CL vào mainline (nhánh chính).
- Các thay đổi mã nguồn trong chính dự án của một kỹ sư đều cần được review. Mọi phần mềm đều được review trước khi được submit.

Khi phần mềm được build, yêu cầu build sẽ được gửi tới các build server trong một datacenter. Ngay cả những bản build lớn cũng được thực thi nhanh chóng, vì nhiều build server có thể biên dịch song song. Hạ tầng này cũng được dùng cho continuous testing (kiểm thử liên tục). Mỗi khi một CL được submit, các test sẽ chạy trên tất cả phần mềm có thể phụ thuộc vào CL đó, dù trực tiếp hay gián tiếp. Nếu framework xác định rằng thay đổi đó nhiều khả năng đã làm hỏng các phần khác trong hệ thống, nó sẽ thông báo cho người sở hữu thay đổi vừa được submit. Một số dự án dùng hệ thống push-on-green (đẩy khi đèn xanh), trong đó một phiên bản mới được tự động push lên production sau khi vượt qua các test.

> _**Giải thích:** "push-on-green" lấy ý từ đèn giao thông — khi toàn bộ test "xanh" (đèn xanh = tất cả pass) thì hệ thống tự động đẩy bản mới lên production mà không cần con người bấm nút. "Đèn đỏ" (có test fail) thì dừng lại._

## Shakespeare: Một dịch vụ ví dụ (A Sample Service)

Để minh họa cách một dịch vụ giả định được triển khai (deploy) trong môi trường production của Google, hãy cùng xem một dịch vụ ví dụ có tương tác với nhiều công nghệ của Google. Giả sử chúng ta muốn cung cấp một dịch vụ cho phép bạn xác định một từ cho trước được dùng ở đâu trong toàn bộ các tác phẩm của Shakespeare.

Chúng ta có thể chia hệ thống này thành hai phần:

- Một thành phần batch (xử lý theo lô) đọc toàn bộ văn bản của Shakespeare, tạo một index (chỉ mục), và ghi index đó vào một Bigtable. Job này chỉ cần chạy một lần, hoặc có lẽ rất hiếm khi chạy (vì bạn không bao giờ biết liệu có một văn bản mới được phát hiện hay không!).
- Một application frontend xử lý các yêu cầu của người dùng cuối. Job này luôn luôn hoạt động, vì người dùng ở mọi múi giờ đều sẽ muốn tìm kiếm trong các cuốn sách của Shakespeare.

Thành phần batch là một MapReduce gồm ba giai đoạn (phase).

Giai đoạn mapping đọc các văn bản của Shakespeare và tách chúng thành từng từ riêng lẻ. Việc này nhanh hơn nếu được thực hiện song song bởi nhiều worker.

Giai đoạn shuffle sắp xếp các tuple theo từ.

Trong giai đoạn reduce, một tuple gồm (từ, danh sách các vị trí) được tạo ra.

Mỗi tuple được ghi vào một hàng (row) trong một Bigtable, sử dụng chính từ đó làm key (khóa).

### Vòng đời của một request (Life of a Request)

Hình 2-4 cho thấy cách một request của người dùng được phục vụ: đầu tiên, người dùng trỏ trình duyệt của họ tới shakespeare.google.com. Để lấy được địa chỉ IP tương ứng, thiết bị của người dùng phân giải (resolve) địa chỉ đó với DNS server của nó (1). Yêu cầu này cuối cùng kết thúc ở DNS server của Google, vốn giao tiếp với GSLB. Vì GSLB theo dõi tải lưu lượng (traffic load) giữa các frontend server trên khắp các region, nó chọn ra địa chỉ IP của server nào để gửi cho người dùng này.

_(Hình 2-4: Vòng đời của một request)_

Trình duyệt kết nối tới HTTP server trên IP này. Server này (tên là Google Frontend, hay GFE) là một reverse proxy (proxy ngược) đảm nhận việc kết thúc (terminate) kết nối TCP (2). GFE tra cứu xem dịch vụ nào đang được yêu cầu (web search, maps, hay — trong trường hợp này — Shakespeare). Một lần nữa lại dùng GSLB, server tìm một Shakespeare frontend server còn rảnh, rồi gửi cho server đó một RPC chứa yêu cầu HTML (3).

Shakespeare server phân tích yêu cầu HTML và dựng một protobuf chứa từ cần tra cứu. Shakespeare frontend server bây giờ cần liên hệ với Shakespeare backend server: frontend server liên hệ với GSLB để lấy địa chỉ BNS của một backend server phù hợp và chưa bị quá tải (4). Shakespeare backend server đó bây giờ liên hệ với một Bigtable server để lấy dữ liệu được yêu cầu (5).

Câu trả lời được ghi vào reply protobuf và trả về cho Shakespeare backend server. Backend trao một protobuf chứa kết quả cho Shakespeare frontend server, server này lắp ráp HTML và trả câu trả lời về cho người dùng.

Toàn bộ chuỗi sự kiện này được thực thi trong chớp mắt — chỉ vài trăm mili-giây! Vì có rất nhiều bộ phận chuyển động (moving parts) tham gia, nên có rất nhiều điểm có thể hỏng (potential points of failure); đặc biệt, một GSLB bị hỏng sẽ gây ra thảm họa. Tuy nhiên, các chính sách kiểm thử nghiêm ngặt và rollout (triển khai) cẩn thận của Google, cộng với các phương pháp khôi phục lỗi (error recovery) chủ động như graceful degradation (suy giảm có kiểm soát, dịch vụ vẫn hoạt động ở mức thấp hơn thay vì sập hẳn), cho phép chúng tôi cung cấp dịch vụ đáng tin cậy (reliable) mà người dùng đã quen mong đợi. Suy cho cùng, người ta vẫn thường xuyên dùng www.google.com để kiểm tra xem kết nối Internet của họ đã được thiết lập đúng chưa.

### Tổ chức job và dữ liệu (Job and Data Organization)

Load testing (kiểm thử tải) xác định rằng backend server của chúng tôi có thể xử lý khoảng 100 query mỗi giây (QPS — queries per second). Các thử nghiệm thực hiện với một nhóm người dùng giới hạn khiến chúng tôi dự đoán mức tải đỉnh (peak load) khoảng 3.470 QPS, nên chúng tôi cần ít nhất 35 task. Tuy nhiên, các cân nhắc sau đây có nghĩa là chúng tôi cần ít nhất 37 task trong job, tức N + 2:

- Trong lúc cập nhật, mỗi lần sẽ có một task không khả dụng, để lại 36 task.
- Một sự cố hỏng máy (machine failure) có thể xảy ra ngay trong lúc cập nhật một task, chỉ còn lại 35 task — vừa đủ để phục vụ mức tải đỉnh.[^5]

Một khảo sát kỹ hơn về lưu lượng người dùng cho thấy mức sử dụng đỉnh của chúng tôi phân bổ trên toàn cầu: 1.430 QPS từ Bắc Mỹ, 290 từ Nam Mỹ, 1.400 từ châu Âu và châu Phi, và 350 từ châu Á và châu Úc. Thay vì đặt toàn bộ backend tại một địa điểm, chúng tôi phân tán chúng khắp Hoa Kỳ, Nam Mỹ, châu Âu và châu Á. Tính đến mức dư thừa N + 2 cho mỗi region, chúng tôi kết thúc với 17 task ở Hoa Kỳ, 16 ở châu Âu, và 6 ở châu Á. Tuy nhiên, chúng tôi quyết định dùng 4 task (thay vì 5) ở Nam Mỹ, để hạ overhead (chi phí thừa) từ N + 2 xuống N + 1. Trong trường hợp này, chúng tôi sẵn lòng chấp nhận một rủi ro nhỏ về latency cao hơn để đổi lấy chi phí phần cứng thấp hơn: nếu GSLB chuyển hướng lưu lượng từ lục địa này sang lục địa khác khi datacenter Nam Mỹ của chúng tôi quá tải (over capacity), chúng tôi có thể tiết kiệm 20% tài nguyên lẽ ra phải chi cho phần cứng. Ở những region lớn hơn, chúng tôi sẽ rải task trên hai hoặc ba cluster để có thêm khả năng chịu lỗi (resiliency).

> _**Giải thích:** N + 2 nghĩa là ngoài số task tối thiểu cần để gánh tải (N), ta luôn dự phòng thêm 2 task. Mục đích: một task có thể đang được cập nhật (mất 1), đúng lúc đó một máy hỏng (mất thêm 1) — vẫn còn đủ N task để phục vụ. N + 1 chỉ dự phòng thêm 1, rủi ro hơn nhưng tốn ít phần cứng hơn. Giống như chuẩn bị dư ghế trong hội trường: dư 2 ghế an toàn hơn dư 1 ghế, nhưng dư 1 thì tiết kiệm hơn._

Vì các backend cần liên hệ với Bigtable đang chứa dữ liệu, nên chúng tôi cũng cần thiết kế thành phần lưu trữ này một cách có chiến lược. Một backend ở châu Á mà liên hệ với một Bigtable ở Hoa Kỳ sẽ thêm vào một lượng latency đáng kể, nên chúng tôi replicate (sao bản) Bigtable ở mỗi region. Việc replication Bigtable giúp ích cho chúng tôi theo hai cách: nó cung cấp khả năng chịu lỗi phòng khi một Bigtable server hỏng, và nó hạ thấp latency truy cập dữ liệu. Mặc dù Bigtable chỉ cung cấp eventual consistency (nhất quán cuối cùng — dữ liệu các bản sao sẽ hội tụ giống nhau sau một khoảng thời gian, chứ không nhất quán tức thì), điều đó không phải là vấn đề lớn vì chúng tôi không cần cập nhật nội dung thường xuyên.

Chúng tôi đã giới thiệu rất nhiều thuật ngữ ở đây; dù bạn không cần phải nhớ hết tất cả, chúng vẫn hữu ích để định hình bối cảnh cho nhiều hệ thống khác mà chúng tôi sẽ nhắc đến về sau.

[^3]: Xem http://grpc.io.

[^4]: Protocol buffers là một cơ chế khả mở rộng (extensible), trung lập về ngôn ngữ (language-neutral) và trung lập về nền tảng (platform-neutral) để serialize dữ liệu có cấu trúc. Để biết thêm chi tiết, xem https://developers.google.com/protocol-buffers/.

[^5]: Chúng tôi giả định rằng xác suất hai task hỏng đồng thời trong môi trường của mình là đủ thấp để có thể bỏ qua. Các single point of failure (điểm hỏng đơn lẻ — một thành phần mà nếu nó hỏng thì kéo sập cả hệ thống), chẳng hạn như switch top-of-rack (switch đầu rack) hoặc bộ phân phối điện (power distribution), có thể khiến giả định này không còn đúng trong các môi trường khác.


