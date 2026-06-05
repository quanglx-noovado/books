# Chương 18 · Software Engineering in SRE (Kỹ thuật phần mềm trong SRE)

> Bản dịch tiếng Việt sách **"Site Reliability Engineering"** (Google, O'Reilly 2016). Dịch **đầy đủ, không lược bỏ** (đã qua verify đối chiếu); giữ nguyên thuật ngữ kỹ thuật/SRE tiếng Anh (capacity planning, intent-based, Auxon, optimization, constraint solver), kèm giải thích _in nghiêng_ ở chỗ cần ngữ cảnh. Dùng cho mục đích học cá nhân.



_Tác giả: Dave Helstroom và Trisha Weir_
_với Evan Leonard và Kurt Delimon_
_Biên tập bởi Kavita Guliani_

Nếu bạn nhờ ai đó kể tên một dự án software engineering (kỹ thuật phần mềm) của Google, nhiều khả năng họ sẽ liệt kê một sản phẩm hướng đến người dùng cuối như Gmail hay Maps; một số người thậm chí có thể nhắc đến các hạ tầng nền tảng bên dưới như Bigtable hoặc Colossus. Nhưng thực ra, có một khối lượng khổng lồ công việc software engineering diễn ra ở hậu trường mà người dùng không bao giờ thấy. Một số trong những sản phẩm đó được phát triển ngay bên trong SRE.

Môi trường production (môi trường vận hành thật, nơi phục vụ người dùng thật) của Google — xét theo một số thước đo — là một trong những cỗ máy phức tạp nhất mà nhân loại từng xây dựng. Các SRE có kinh nghiệm trực tiếp với những phức tạp rối rắm của production, điều này khiến họ đặc biệt phù hợp để phát triển những công cụ thích hợp nhằm giải quyết các vấn đề và các use case (tình huống sử dụng) nội bộ liên quan đến việc giữ cho production tiếp tục chạy. Phần lớn những công cụ này gắn với chỉ thị bao trùm là duy trì uptime (thời gian hệ thống hoạt động) và giữ latency (độ trễ) ở mức thấp, nhưng chúng có nhiều hình thức khác nhau: ví dụ như các cơ chế binary rollout (triển khai phiên bản binary mới ra production), monitoring (giám sát), hoặc một môi trường phát triển được xây dựng trên nền tảng kết hợp server động (dynamic server composition). Nhìn chung, những công cụ do SRE phát triển này là các dự án software engineering đúng nghĩa, khác hẳn với những giải pháp dùng một lần và các bản chắp vá nhanh (quick hack), và các SRE phát triển chúng đã tiếp nhận một tư duy hướng sản phẩm (product-based mindset) có cân nhắc đến cả khách hàng nội bộ lẫn lộ trình (roadmap) cho các kế hoạch trong tương lai.

## Tại sao Software Engineering bên trong SRE lại quan trọng? (Why Is Software Engineering Within SRE Important?)

Theo nhiều cách, quy mô khổng lồ của production tại Google đã khiến việc phát triển phần mềm nội bộ trở thành điều bắt buộc, bởi vì có rất ít công cụ của bên thứ ba được thiết kế ở quy mô đủ lớn để đáp ứng nhu cầu của Google. Lịch sử với những dự án phần mềm thành công của công ty đã khiến chúng ta trân trọng những lợi ích của việc phát triển trực tiếp bên trong SRE.

Các SRE ở một vị thế đặc biệt thuận lợi để phát triển hiệu quả phần mềm nội bộ, vì một số lý do:

- Bề rộng và chiều sâu của kiến thức về production đặc thù của Google trong tổ chức SRE cho phép các kỹ sư của họ thiết kế và tạo ra phần mềm với những cân nhắc thích hợp cho các khía cạnh như scalability (khả năng mở rộng), suy giảm có kiểm soát khi xảy ra sự cố (graceful degradation during failure), và khả năng dễ dàng kết nối với các hạ tầng hoặc công cụ khác.
- Vì các SRE gắn chặt với chính lĩnh vực chuyên môn đó, họ dễ dàng hiểu được các nhu cầu và yêu cầu của công cụ đang được phát triển.
- Mối quan hệ trực tiếp với người dùng dự kiến — chính các đồng nghiệp SRE — mang lại phản hồi người dùng thẳng thắn và giàu tín hiệu (high-signal). Việc phát hành một công cụ cho một nhóm người dùng nội bộ vốn rất quen thuộc với không gian vấn đề (problem space) nghĩa là đội phát triển có thể launch (ra mắt) và iterate (lặp lại để cải tiến) nhanh hơn. Người dùng nội bộ thường thông cảm hơn khi gặp giao diện UI tối giản và các vấn đề khác của một sản phẩm ở giai đoạn alpha.

Từ một góc nhìn hoàn toàn thực dụng, rõ ràng Google hưởng lợi từ việc có những kỹ sư mang kinh nghiệm SRE phát triển phần mềm. Theo một thiết kế có chủ đích, tốc độ tăng trưởng của các service (dịch vụ) được SRE hỗ trợ vượt quá tốc độ tăng trưởng của tổ chức SRE; một trong những nguyên tắc dẫn đường của SRE là "quy mô đội không nên tỷ lệ thuận trực tiếp với mức tăng trưởng của service." Đạt được mức tăng trưởng tuyến tính của đội trước sự tăng trưởng theo cấp số nhân của service đòi hỏi công việc tự động hóa liên tục và những nỗ lực tinh giản các công cụ, quy trình, cùng những khía cạnh khác của một service vốn đưa sự kém hiệu quả vào trong vận hành production hằng ngày. Việc để chính những người có kinh nghiệm trực tiếp vận hành các hệ thống production phát triển những công cụ rốt cuộc sẽ đóng góp vào các mục tiêu uptime và latency là điều hết sức hợp lý.

Ở chiều ngược lại, từng SRE riêng lẻ, cũng như tổ chức SRE rộng hơn, cũng hưởng lợi từ việc phát triển phần mềm do chính SRE chủ trì.

Các dự án phát triển phần mềm đúng nghĩa bên trong SRE mang lại cơ hội phát triển sự nghiệp cho các SRE, đồng thời là một lối thoát cho những kỹ sư không muốn kỹ năng lập trình của mình bị mai một. Công việc dự án dài hạn mang lại sự cân bằng rất cần thiết so với các interrupt (việc bị ngắt quãng) và công việc on-call (trực hệ thống), và có thể đem lại sự hài lòng trong công việc cho những kỹ sư mong muốn sự nghiệp của mình duy trì được sự cân bằng giữa software engineering và systems engineering (kỹ thuật hệ thống). Ngoài việc thiết kế các công cụ tự động hóa và những nỗ lực khác nhằm giảm tải công việc cho các kỹ sư trong SRE, các dự án phát triển phần mềm còn có thể đem lại lợi ích cho tổ chức SRE bằng cách thu hút và giúp giữ chân những kỹ sư có nhiều loại kỹ năng đa dạng. Tính đáng mong muốn của sự đa dạng trong đội ngũ lại càng đúng gấp đôi đối với SRE, nơi mà sự đa dạng về xuất thân và về cách tiếp cận giải quyết vấn đề có thể giúp ngăn ngừa các điểm mù (blind spot). Với mục tiêu này, Google luôn cố gắng bố trí cho các đội SRE của mình một hỗn hợp gồm những kỹ sư có kinh nghiệm phát triển phần mềm truyền thống và những kỹ sư có kinh nghiệm systems engineering.

## Nghiên cứu tình huống Auxon: Bối cảnh dự án và không gian vấn đề (Auxon Case Study: Project Background and Problem Space)

Nghiên cứu tình huống (case study) này khảo sát Auxon, một công cụ mạnh mẽ được phát triển bên trong SRE để tự động hóa capacity planning (lập kế hoạch dung lượng) cho các service đang chạy trong production của Google. Để hiểu rõ nhất cách Auxon được hình thành và những vấn đề mà nó giải quyết, trước tiên chúng ta sẽ khảo sát không gian vấn đề (problem space) gắn với capacity planning, và những khó khăn mà các cách tiếp cận truyền thống đối với nhiệm vụ này đặt ra cho các service tại Google cũng như trên toàn ngành nói chung. Để có thêm bối cảnh về cách Google dùng các thuật ngữ service (dịch vụ) và cluster (cụm máy), hãy xem Chương 2.

## Capacity Planning kiểu truyền thống (Traditional Capacity Planning)

Có vô số chiến thuật để thực hiện capacity planning cho tài nguyên tính toán (xem [Hix15a]), nhưng phần lớn các cách tiếp cận này quy về một chu trình có thể xấp xỉ như sau:

1) Thu thập các dự báo nhu cầu (demand forecast).

Cần bao nhiêu tài nguyên? Các tài nguyên này cần vào lúc nào và ở đâu?

- Sử dụng dữ liệu tốt nhất chúng ta có hiện nay để lập kế hoạch cho tương lai
- Thường bao phủ khoảng thời gian từ vài quý đến vài năm

2) Xây dựng các kế hoạch chế tạo và phân bổ (build and allocation plan).

Với triển vọng đã được dự báo này, đâu là cách tốt nhất để đáp ứng nhu cầu đó bằng nguồn cung tài nguyên bổ sung? Cần bao nhiêu nguồn cung, và ở những vị trí nào?

3) Rà soát và phê duyệt kế hoạch.

Dự báo có hợp lý không? Kế hoạch có khớp với các cân nhắc về ngân sách, ở cấp độ sản phẩm, và về kỹ thuật không?

4) Triển khai và cấu hình tài nguyên.

Khi tài nguyên rốt cuộc về đến nơi (có thể theo từng đợt trong suốt một khoảng thời gian được xác định nào đó), service nào sẽ được dùng các tài nguyên đó? Làm thế nào để biến những tài nguyên thường ở mức thấp (CPU, đĩa, v.v.) trở nên hữu dụng cho các service?

Cần nhấn mạnh rằng capacity planning là một chu trình không bao giờ kết thúc: các giả định thay đổi, việc triển khai bị trễ, và ngân sách bị cắt giảm, dẫn đến hết lần chỉnh sửa này đến lần chỉnh sửa khác đối với Bản Kế Hoạch (The Plan). Và mỗi lần chỉnh sửa lại có các hiệu ứng lan truyền (trickle-down) phải truyền đi khắp các kế hoạch của tất cả những quý tiếp theo. Ví dụ, một sự thiếu hụt trong quý này phải được bù lại trong các quý tương lai. Capacity planning truyền thống dùng nhu cầu (demand) làm yếu tố dẫn dắt chủ chốt, và định hình nguồn cung (supply) một cách thủ công để khớp với nhu cầu nhằm đáp ứng từng thay đổi.

### Vốn dĩ mong manh (Brittle by nature)

Capacity planning truyền thống tạo ra một kế hoạch phân bổ tài nguyên có thể bị xáo trộn bởi bất kỳ thay đổi nào tưởng chừng nhỏ nhặt. Ví dụ:

- Một service bị giảm hiệu suất (efficiency), và cần nhiều tài nguyên hơn dự kiến để phục vụ cùng một mức nhu cầu.
- Tỷ lệ người dùng chấp nhận (adoption rate) tăng lên, dẫn đến nhu cầu dự kiến tăng theo.
- Ngày giao một cluster tài nguyên tính toán mới bị trễ.
- Một quyết định về sản phẩm liên quan đến mục tiêu hiệu năng làm thay đổi hình dạng triển khai service cần thiết (footprint của service) và lượng tài nguyên cần dùng.

Những thay đổi nhỏ đòi hỏi phải kiểm tra chéo (cross-check) toàn bộ kế hoạch phân bổ để đảm bảo rằng kế hoạch vẫn khả thi; những thay đổi lớn hơn (chẳng hạn như tài nguyên bị giao trễ hoặc chiến lược sản phẩm thay đổi) có khả năng đòi hỏi phải tạo lại kế hoạch từ đầu. Việc trễ giao hàng ở một cluster duy nhất có thể tác động đến các yêu cầu về dự phòng (redundancy) hoặc latency của nhiều service: lượng tài nguyên phân bổ ở các cluster khác phải được tăng lên để bù cho phần bị trễ, và những thay đổi này cùng bất kỳ thay đổi nào khác sẽ phải lan truyền khắp toàn bộ kế hoạch.

Ngoài ra, hãy lưu ý rằng kế hoạch dung lượng cho bất kỳ quý nào (hoặc khung thời gian nào khác) đều dựa trên kết quả kỳ vọng của các kế hoạch dung lượng ở những quý trước đó, nghĩa là một thay đổi ở bất kỳ một quý nào cũng dẫn đến việc phải cập nhật những quý tiếp theo.

### Tốn nhiều công sức và thiếu chính xác (Laborious and imprecise)

Đối với nhiều đội, quá trình thu thập dữ liệu cần thiết để tạo ra các dự báo nhu cầu vừa chậm vừa dễ sai sót. Và khi đến lúc phải tìm dung lượng để đáp ứng nhu cầu tương lai này, không phải mọi tài nguyên đều phù hợp như nhau. Ví dụ, nếu các yêu cầu về latency có nghĩa là một service phải cam kết phục vụ nhu cầu của người dùng trên cùng lục địa với người dùng đó, thì việc có thêm tài nguyên ở Bắc Mỹ sẽ không làm giảm bớt sự thiếu hụt dung lượng ở châu Á. Mọi dự báo đều có các ràng buộc (constraint), hay các tham số quy định cách nó có thể được thỏa mãn; các constraint về bản chất gắn liền với ý định (intent), thứ sẽ được bàn ở phần tiếp theo.

Việc ánh xạ những yêu cầu tài nguyên có ràng buộc thành các phân bổ tài nguyên thực tế từ phần dung lượng sẵn có cũng chậm chạp không kém: việc bin pack (xếp gói — nhồi các yêu cầu vào không gian sẵn có sao cho lấp đầy hiệu quả) các yêu cầu vào một không gian giới hạn bằng tay, hay việc tìm các giải pháp vừa khít với một ngân sách giới hạn, vừa phức tạp vừa tẻ nhạt.

> _**Giải thích:** "bin packing" là bài toán xếp các vật thể có kích thước khác nhau vào số lượng "thùng" (bin) ít nhất có thể — ở đây "vật thể" là các yêu cầu tài nguyên (X core CPU, Y dung lượng đĩa...) còn "thùng" là các cluster/máy có dung lượng giới hạn. Làm thủ công thì rất rối và mệt._

Quá trình này có thể đã vẽ nên một bức tranh ảm đạm, nhưng tệ hơn nữa, các công cụ mà nó đòi hỏi thường không đáng tin cậy hoặc cồng kềnh. Các bảng tính (spreadsheet) gặp vấn đề nghiêm trọng về scalability và có khả năng kiểm tra lỗi (error-checking) hạn chế. Dữ liệu trở nên cũ kỹ (stale), và việc theo dõi các thay đổi trở nên khó khăn. Các đội thường buộc phải đưa ra những giả định đơn giản hóa và giảm bớt độ phức tạp của các yêu cầu, chỉ để biến việc duy trì đủ dung lượng thành một bài toán có thể xử lý được.

Khi những người sở hữu service (service owner) phải đối mặt với thách thức nhồi một loạt yêu cầu về dung lượng từ nhiều service khác nhau vào phần tài nguyên sẵn có cho họ, theo một cách thỏa mãn các ràng buộc khác nhau mà một service có thể có, thì sự thiếu chính xác lại càng phát sinh thêm. Bin packing là một bài toán NP-hard (thuộc lớp bài toán cực kỳ khó về mặt tính toán) mà con người rất khó tính bằng tay. Hơn nữa, yêu cầu dung lượng từ một service nhìn chung là một tập hợp các yêu cầu nhu cầu cứng nhắc, không linh hoạt: X core ở cluster Y. Lý do tại sao cần X core hay tại sao cần cluster Y, cùng bất kỳ mức độ tự do nào quanh các tham số đó, đã từ lâu bị mất đi vào thời điểm yêu cầu đến tay một con người đang cố nhồi một danh sách nhu cầu vào nguồn cung sẵn có.

Kết quả cuối cùng là một sự tiêu tốn khổng lồ công sức con người chỉ để cho ra một cách bin packing mà giỏi lắm cũng chỉ là gần đúng. Quá trình này mong manh trước thay đổi, và không có biên giới hạn nào được biết đến đối với một lời giải tối ưu.


## Giải pháp của chúng tôi: Intent-Based Capacity Planning (lập kế hoạch năng lực dựa trên ý định)

Hãy đặc tả các yêu cầu (requirement), chứ không phải cách hiện thực (implementation).

Tại Google, nhiều team đã chuyển sang một cách tiếp cận mà chúng tôi gọi là Intent-based Capacity Planning (lập kế hoạch năng lực dựa trên ý định). Tiền đề cơ bản của cách tiếp cận này là mã hóa (encode) bằng chương trình các phụ thuộc (dependency) và tham số (parameter) — tức "ý định" (intent) — về nhu cầu của một service, rồi dùng phần mã hóa đó để tự động sinh ra một kế hoạch phân bổ (allocation plan) chỉ rõ tài nguyên (resource) nào dành cho service nào, trong cluster nào. Nếu nhu cầu (demand), nguồn cung (supply), hoặc các yêu cầu của service thay đổi, ta chỉ việc tự động sinh ra một kế hoạch mới để phản hồi các tham số đã thay đổi, và kế hoạch này giờ chính là cách phân phối tài nguyên tốt nhất mới.

Khi các yêu cầu thực sự và độ linh hoạt (flexibility) của một service đã được nắm bắt, capacity plan (kế hoạch năng lực) giờ đây trở nên nhanh nhạy hơn rất nhiều trước sự thay đổi, và ta có thể đạt tới một lời giải tối ưu thỏa mãn được càng nhiều tham số càng tốt. Với việc bin packing (xếp thùng — bài toán nhồi các "khối" tài nguyên vào các "thùng" máy chủ sao cho hiệu quả) được giao cho máy tính, toil (lao động thủ công, lặp đi lặp lại) của con người giảm đi đáng kể, và các service owner (chủ sở hữu service) có thể tập trung vào những ưu tiên bậc cao như SLO, các production dependency (phụ thuộc trong môi trường production), và các yêu cầu về hạ tầng của service, thay vì phải lục lọi tài nguyên ở mức thấp.

Một lợi ích cộng thêm là: việc dùng tối ưu hóa bằng tính toán (computational optimization) để ánh xạ từ intent sang implementation đạt được độ chính xác cao hơn nhiều, rốt cuộc dẫn đến tiết kiệm chi phí cho tổ chức. Bin packing vẫn còn lâu mới là một bài toán đã được giải trọn vẹn, bởi một số dạng của nó vẫn được coi là NP-hard; tuy nhiên, các thuật toán ngày nay có thể giải tới một lời giải tối ưu đã biết.

> _**Giải thích:** NP-hard nghĩa là về mặt lý thuyết không có thuật toán nào giải bài toán một cách nhanh chóng (trong thời gian đa thức) cho mọi trường hợp; nhưng trên thực tế, các thuật toán hiện đại vẫn tìm được lời giải đủ tốt — thường là tối ưu — cho các bài toán có quy mô thực tế._

### Intent-Based Capacity Planning (lập kế hoạch năng lực dựa trên ý định)

Intent (ý định) là lý do căn bản giải thích vì sao một service owner muốn vận hành service của họ theo cách họ đang làm. Việc chuyển từ những nhu cầu tài nguyên cụ thể sang các lý do động cơ (motivating reason) phía sau, để đi tới được intent thực sự của capacity planning, thường đòi hỏi vài lớp trừu tượng hóa (abstraction). Hãy xét chuỗi trừu tượng hóa sau đây:

1) "Tôi muốn 50 core trong các cluster X, Y, và Z cho service Foo."

   Đây là một yêu cầu tài nguyên tường minh. Nhưng… tại sao ta cần đúng từng ấy tài nguyên, lại cụ thể ở những cluster cụ thể này?

2) "Tôi muốn một lượng chiếm dụng (footprint) 50 core trong bất kỳ 3 cluster nào thuộc vùng địa lý YYY cho service Foo."

   Yêu cầu này đưa thêm các bậc tự do (degree of freedom) vào và do đó có khả năng dễ đáp ứng hơn, mặc dù nó không giải thích lý lẽ đằng sau các yêu cầu của mình. Nhưng… tại sao ta cần lượng tài nguyên này, và tại sao lại là 3 vùng chiếm dụng?

3) "Tôi muốn đáp ứng nhu cầu của service Foo ở mỗi vùng địa lý, và có độ dư thừa (redundancy) N + 2."

   Đột nhiên độ linh hoạt lớn hơn được đưa vào, và ta có thể hiểu ở mức "con người" hơn về chuyện gì sẽ xảy ra nếu service Foo không nhận được những tài nguyên này. Nhưng… tại sao ta cần N + 2 cho service Foo?

4) "Tôi muốn vận hành service Foo ở độ tin cậy (reliability) 5 số chín (5 nines)."

   Đây là một yêu cầu trừu tượng hơn, và hệ quả khi yêu cầu không được đáp ứng trở nên rõ ràng: reliability sẽ suy giảm. Và ở đây ta còn có độ linh hoạt lớn hơn nữa: có lẽ việc chạy ở mức N + 2 thực ra chưa đủ hoặc chưa tối ưu cho service này, và một kế hoạch triển khai (deployment plan) nào khác sẽ phù hợp hơn.

> _**Giải thích:** "5 số chín" (5 nines) là cách nói về mức độ tin cậy 99,999%, tức service chỉ được phép ngừng hoạt động khoảng 5 phút mỗi năm. "N + 2 redundancy" nghĩa là ngoài N đơn vị cần thiết để phục vụ tải, ta dự phòng thêm 2 đơn vị nữa để chịu được hỏng hóc._

Vậy thì capacity planning theo hướng intent nên dùng mức intent nào? Lý tưởng nhất là tất cả các mức intent đều nên được hỗ trợ cùng nhau, và service càng chuyển nhiều sang việc đặc tả intent thay vì implementation thì càng được lợi. Theo kinh nghiệm của Google, các service thường đạt được lợi ích lớn nhất khi chúng bước qua bước 3: lúc này có sẵn độ linh hoạt tốt, và các hệ quả của yêu cầu được diễn đạt bằng những thuật ngữ ở mức cao hơn và dễ hiểu. Những service đặc biệt tinh vi có thể nhắm tới bước 4.

### Các tiền đề của intent (Precursors to Intent)

Ta cần thông tin gì để nắm bắt được intent của một service? Đó là các phụ thuộc (dependency), các chỉ số hiệu năng (performance metric), và việc xếp thứ tự ưu tiên (prioritization).

#### Phụ thuộc (Dependencies)

Các service tại Google phụ thuộc vào nhiều service hạ tầng và service hướng người dùng (user-facing) khác, và những phụ thuộc này ảnh hưởng nặng nề đến nơi mà một service có thể được đặt. Ví dụ, hãy hình dung service hướng người dùng Foo, vốn phụ thuộc vào Bar, một service lưu trữ (storage service) thuộc hạ tầng. Foo nêu ra một yêu cầu rằng Bar phải nằm trong phạm vi 30 mili-giây độ trễ mạng (network latency) so với Foo. Yêu cầu này có những tác động quan trọng đến nơi ta đặt cả Foo lẫn Bar, và capacity planning theo hướng intent phải tính đến những ràng buộc (constraint) này.

Hơn nữa, các production dependency là lồng nhau (nested): tiếp nối ví dụ trên, hãy hình dung service Bar lại có những phụ thuộc của riêng nó vào Baz — một service lưu trữ phân tán (distributed storage service) ở mức thấp hơn — và Qux, một service quản lý ứng dụng (application management service). Do đó, nơi mà giờ ta có thể đặt Foo lại phụ thuộc vào nơi ta có thể đặt Bar, Baz, và Qux. Một tập hợp các production dependency cho trước có thể được chia sẻ chung, có thể với những điều kiện (stipulation) khác nhau xoay quanh intent.

#### Chỉ số hiệu năng (Performance metrics)

Nhu cầu (demand) đối với một service lan truyền xuống dưới, dẫn đến nhu cầu đối với một hoặc nhiều service khác. Việc hiểu chuỗi phụ thuộc giúp định hình phạm vi tổng thể của bài toán bin packing, nhưng ta vẫn cần thêm thông tin về mức sử dụng tài nguyên dự kiến. Service Foo cần bao nhiêu tài nguyên tính toán (compute resource) để phục vụ N truy vấn (query) của người dùng? Cứ mỗi N truy vấn của service Foo, ta dự kiến bao nhiêu Mbps dữ liệu cho service Bar?

Performance metric chính là "chất keo" gắn kết giữa các phụ thuộc. Chúng chuyển đổi từ một hoặc nhiều loại tài nguyên ở mức cao hơn sang một hoặc nhiều loại tài nguyên ở mức thấp hơn. Việc suy ra các performance metric phù hợp cho một service có thể bao gồm load testing (kiểm thử tải) và monitoring (giám sát) mức sử dụng tài nguyên.

#### Xếp thứ tự ưu tiên (Prioritization)

Không thể tránh khỏi, các ràng buộc về tài nguyên dẫn đến những đánh đổi (trade-off) và những quyết định khó khăn: trong số nhiều yêu cầu mà tất cả các service đều có, yêu cầu nào nên bị hy sinh khi đối mặt với tình trạng thiếu năng lực?

Có lẽ độ dư thừa N + 2 cho service Foo quan trọng hơn độ dư thừa N + 1 cho service Bar. Hoặc có lẽ việc ra mắt tính năng (feature launch) X lại kém quan trọng hơn so với độ dư thừa N + 0 cho service Baz.

Lập kế hoạch theo hướng intent buộc những quyết định này phải được đưa ra một cách minh bạch, công khai, và nhất quán. Các ràng buộc tài nguyên kéo theo cùng những sự đánh đổi đó, nhưng quá thường xuyên, việc xếp thứ tự ưu tiên lại mang tính tùy tiện (ad hoc) và mù mờ đối với các service owner. Lập kế hoạch dựa trên intent cho phép việc xếp thứ tự ưu tiên có thể chi tiết hoặc thô đến mức cần thiết.



## Giới thiệu về Auxon (Introduction to Auxon)

Auxon là cách triển khai (implementation) của Google cho một giải pháp capacity planning (lập kế hoạch năng lực) và phân bổ tài nguyên (resource allocation) dựa trên ý định (intent-based), đồng thời là một ví dụ điển hình về một sản phẩm kỹ thuật phần mềm (software engineering product) do SRE thiết kế và phát triển: nó được xây dựng bởi một nhóm nhỏ các software engineer (kỹ sư phần mềm) và một technical program manager (quản lý chương trình kỹ thuật) bên trong SRE, trong khoảng thời gian hai năm. Auxon là một case study (nghiên cứu tình huống) hoàn hảo để minh họa cách phát triển phần mềm có thể được nuôi dưỡng bên trong SRE như thế nào.

Auxon đang được sử dụng tích cực để lập kế hoạch cho việc sử dụng hàng triệu đô-la tài nguyên máy móc tại Google. Nó đã trở thành một thành phần quan trọng của capacity planning cho một số bộ phận lớn trong Google.

Với tư cách là một sản phẩm, Auxon cung cấp phương tiện để thu thập các mô tả dựa trên ý định (intent-based descriptions) về các yêu cầu tài nguyên và các phụ thuộc (dependencies) của một service (dịch vụ). Những ý định của người dùng (user intents) này được biểu đạt dưới dạng các yêu cầu về cách mà chủ sở hữu muốn service được provision (cấp phát) ra sao. Các yêu cầu có thể được chỉ định dưới dạng một request (yêu cầu) như, “Service của tôi phải đạt N + 2 cho mỗi lục địa” hoặc “Các frontend server phải cách các backend server không quá 50 ms”. Auxon thu thập thông tin này hoặc thông qua một ngôn ngữ cấu hình (configuration language) do người dùng viết, hoặc thông qua một API có thể lập trình được (programmatic API), qua đó dịch ý định của con người thành các ràng buộc (constraints) mà máy có thể phân tích (machine-parseable). Các yêu cầu có thể được gán thứ tự ưu tiên (prioritized), một tính năng hữu ích nếu tài nguyên không đủ để đáp ứng tất cả các yêu cầu, và do đó phải thực hiện các đánh đổi (trade-offs). Những yêu cầu này — tức ý định (the intent) — cuối cùng được biểu diễn nội bộ dưới dạng một bài toán quy hoạch số nguyên hỗn hợp (mixed-integer) hoặc quy hoạch tuyến tính (linear program) khổng lồ. Auxon giải bài toán quy hoạch tuyến tính (linear program) đó, và sử dụng lời giải bin packing (xếp thùng) thu được để lập ra một kế hoạch phân bổ (allocation plan) cho tài nguyên.

Hình 18-1 và các giải thích theo sau nó phác thảo các thành phần chính của Auxon.

_(Hình 18-1: Các thành phần chính của Auxon)_

**Performance Data** (Dữ liệu hiệu năng) mô tả cách một service mở rộng quy mô (scale): với mỗi đơn vị nhu cầu X trong cluster Y, có bao nhiêu đơn vị của phụ thuộc (dependency) Z được sử dụng? Dữ liệu scaling này có thể được rút ra theo nhiều cách khác nhau tùy thuộc vào mức độ trưởng thành của service đang xét. Một số service được load test (kiểm thử tải), trong khi những service khác suy ra khả năng scaling của chúng dựa trên hiệu năng trong quá khứ.

**Per-Service Demand Forecast Data** (Dữ liệu dự báo nhu cầu theo từng service) mô tả xu hướng sử dụng cho các tín hiệu nhu cầu được dự báo (forecasted demand signals). Một số service rút ra mức sử dụng tương lai của chúng từ các dự báo nhu cầu (demand forecasts) — một dự báo về số queries per second (truy vấn mỗi giây) được phân tách theo lục địa. Không phải mọi service đều có một dự báo nhu cầu: một số service (ví dụ, một storage service như Colossus) rút ra nhu cầu của chúng hoàn toàn từ các service phụ thuộc vào chúng.

**Resource Supply** (Nguồn cung tài nguyên) cung cấp dữ liệu về sự sẵn có của các tài nguyên nền tảng, ở mức cơ sở: ví dụ, số lượng máy dự kiến sẵn có để sử dụng tại một thời điểm cụ thể trong tương lai. Theo thuật ngữ quy hoạch tuyến tính (linear program), nguồn cung tài nguyên đóng vai trò như một cận trên (upper bound) giới hạn cách các service có thể tăng trưởng và nơi các service có thể được đặt. Cuối cùng, chúng ta muốn tận dụng tốt nhất nguồn cung tài nguyên này trong phạm vi mà mô tả dựa trên ý định (intent-based description) của nhóm các service kết hợp cho phép.

**Resource Pricing** (Định giá tài nguyên) cung cấp dữ liệu về chi phí của các tài nguyên nền tảng, ở mức cơ sở. Chẳng hạn, chi phí của máy móc có thể thay đổi trên toàn cầu dựa trên chi phí không gian/điện (space/power) của một cơ sở (facility) nhất định. Theo thuật ngữ quy hoạch tuyến tính (linear program), các mức giá cho biết tổng chi phí được tính toán, vốn đóng vai trò là hàm mục tiêu (objective) mà chúng ta muốn cực tiểu hóa.

**Intent Config** (Cấu hình ý định) là chìa khóa cho cách thông tin dựa trên ý định (intent-based information) được đưa vào Auxon. Nó định nghĩa điều gì cấu thành một service, và các service liên hệ với nhau như thế nào. Cuối cùng, config đóng vai trò như một lớp cấu hình (configuration layer) cho phép tất cả các thành phần khác được nối kết với nhau. Nó được thiết kế để con người có thể đọc được (human-readable) và có thể cấu hình được.

**Auxon Configuration Language Engine** (Engine ngôn ngữ cấu hình của Auxon) hoạt động dựa trên thông tin mà nó nhận được từ Intent Config. Thành phần này lập ra một request mà máy có thể đọc được (machine-readable) (một protocol buffer mà Auxon Solver có thể hiểu được). Nó áp dụng một mức kiểm tra tính hợp lý (sanity checking) nhẹ lên cấu hình, và được thiết kế để đóng vai trò là cổng giao tiếp (gateway) giữa định nghĩa ý định mà con người cấu hình được và request tối ưu hóa (optimization request) mà máy phân tích được.

**Auxon Solver** (Bộ giải Auxon) là bộ não của công cụ. Nó lập ra bài toán quy hoạch số nguyên hỗn hợp (mixed-integer) hoặc quy hoạch tuyến tính (linear program) khổng lồ dựa trên optimization request nhận được từ Configuration Language Engine. Nó được thiết kế để có khả năng mở rộng (scalable) rất cao, điều này cho phép bộ giải (solver) chạy song song (in parallel) trên hàng trăm hoặc thậm chí hàng nghìn máy đang chạy bên trong các cluster của Google. Ngoài các bộ công cụ (toolkits) quy hoạch tuyến tính số nguyên hỗn hợp (mixed-integer linear programming), bên trong Auxon Solver còn có các thành phần xử lý những tác vụ như lập lịch (scheduling), quản lý một nhóm worker (pool of workers), và đi xuống các cây quyết định (decision trees).

**Allocation Plan** (Kế hoạch phân bổ) là đầu ra của Auxon Solver. Nó quy định tài nguyên nào nên được phân bổ cho service nào ở những vị trí nào. Nó chính là các chi tiết triển khai (implementation details) đã được tính toán của định nghĩa dựa trên ý định (intent-based definition) cho các yêu cầu của bài toán capacity planning. Allocation Plan cũng bao gồm thông tin về bất kỳ yêu cầu nào không thể được thỏa mãn — ví dụ, nếu một yêu cầu không thể được đáp ứng do thiếu tài nguyên, hoặc do các yêu cầu cạnh tranh nhau mà lẽ ra đã quá khắt khe.

### Yêu cầu và Triển khai: Thành công và Bài học rút ra (Requirements and Implementation: Successes and Lessons Learned)

Auxon lần đầu được hình dung bởi một SRE và một technical program manager, những người đã được giao nhiệm vụ một cách riêng rẽ bởi các nhóm tương ứng của họ về việc capacity planning cho những phần lớn trong hạ tầng (infrastructure) của Google. Sau khi đã thực hiện capacity planning thủ công trong các bảng tính (spreadsheets), họ ở vị trí thuận lợi để hiểu được những sự kém hiệu quả và những cơ hội cải thiện thông qua tự động hóa (automation), cũng như những tính năng mà một công cụ như vậy có thể cần đến.

Trong suốt quá trình phát triển Auxon, nhóm SRE đứng sau sản phẩm vẫn tiếp tục tham gia sâu vào thế giới production. Nhóm này duy trì một vai trò trong các ca trực luân phiên (on-call rotations) cho một số service của Google, và tham gia vào các thảo luận thiết kế (design discussions) cũng như dẫn dắt kỹ thuật (technical leadership) cho các service đó. Thông qua những tương tác liên tục này, nhóm có thể luôn bám sát thực tế thế giới production: họ vừa đóng vai trò là người tiêu dùng (consumer) vừa là người phát triển (developer) chính sản phẩm của mình. Khi sản phẩm gặp sự cố, nhóm bị ảnh hưởng trực tiếp. Các yêu cầu tính năng (feature requests) được hình thành thông qua chính những trải nghiệm trực tiếp (firsthand) của nhóm. Việc có trải nghiệm trực tiếp về không gian vấn đề không chỉ mang lại một cảm thức làm chủ (sense of ownership) to lớn đối với sự thành công của sản phẩm, mà còn giúp mang lại cho sản phẩm sự tín nhiệm (credibility) và tính chính danh (legitimacy) bên trong SRE.

### Xấp xỉ (Approximation)

Đừng tập trung vào sự hoàn hảo và tính thuần khiết của giải pháp, đặc biệt khi các ranh giới của vấn đề chưa được hiểu rõ. Hãy ra mắt (launch) và lặp lại (iterate).

Bất kỳ nỗ lực kỹ thuật phần mềm nào đủ phức tạp đều chắc chắn sẽ gặp phải sự bất định (uncertainty) về việc một thành phần nên được thiết kế ra sao hoặc một vấn đề nên được giải quyết như thế nào. Auxon đã gặp phải sự bất định như vậy ngay từ giai đoạn đầu phát triển của nó, bởi vì thế giới quy hoạch tuyến tính (linear programming) là một lãnh địa chưa được khám phá đối với các thành viên trong nhóm. Những giới hạn của quy hoạch tuyến tính (linear programming), vốn dường như là một phần trung tâm trong cách sản phẩm có khả năng vận hành, lại chưa được hiểu rõ. Để giải tỏa nỗi lo lắng của nhóm về phụ thuộc (dependency) chưa được hiểu thấu đáo này, chúng tôi đã chọn ban đầu xây dựng một engine giải đơn giản hóa (simplified solver engine) (cái được gọi là “Stupid Solver” — “Bộ giải Ngớ ngẩn”) áp dụng một số heuristic (kinh nghiệm thực dụng) đơn giản về cách các service nên được sắp xếp dựa trên các yêu cầu mà người dùng đã chỉ định. Mặc dù Stupid Solver sẽ không bao giờ cho ra một giải pháp thực sự tối ưu (optimal), nhưng nó mang lại cho nhóm một cảm giác rằng tầm nhìn của chúng tôi cho Auxon là khả thi, ngay cả khi chúng tôi không xây dựng được một thứ hoàn hảo ngay từ ngày đầu tiên.

Khi triển khai phép xấp xỉ (approximation) để giúp tăng tốc quá trình phát triển, điều quan trọng là phải thực hiện công việc theo cách cho phép nhóm thực hiện các cải tiến trong tương lai và xem lại (revisit) phép xấp xỉ đó. Trong trường hợp của Stupid Solver, toàn bộ giao diện của bộ giải (solver interface) đã được trừu tượng hóa (abstracted away) bên trong Auxon, sao cho phần lõi bên trong của bộ giải (solver internals) có thể được tráo đổi (swapped out) vào một thời điểm sau này. Cuối cùng, khi chúng tôi đã xây dựng được sự tự tin vào một mô hình quy hoạch tuyến tính (linear programming model) hợp nhất, thì việc tráo Stupid Solver lấy một thứ gì đó, à thì, thông minh hơn, là một thao tác đơn giản.

Các yêu cầu sản phẩm (product requirements) của Auxon cũng có một số điều chưa biết. Việc xây dựng phần mềm với các yêu cầu mơ hồ (fuzzy requirements) có thể là một thách thức gây bực bội, nhưng một mức độ bất định nào đó không nhất thiết phải là một thứ khiến mọi việc đình trệ (showstopper). Hãy dùng sự mơ hồ này như một động lực để đảm bảo rằng phần mềm được thiết kế sao cho vừa tổng quát (general) vừa mô-đun hóa (modular). Chẳng hạn, một trong những mục tiêu của dự án Auxon là tích hợp với các hệ thống tự động hóa (automation systems) trong Google để cho phép một Allocation Plan được trực tiếp thi hành trên production (gán tài nguyên và turn up/turn down/thay đổi kích cỡ (resize) các service một cách phù hợp). Tuy nhiên, vào thời điểm đó, thế giới của các hệ thống tự động hóa đang trong tình trạng biến động rất lớn, khi có vô số cách tiếp cận khác nhau đang được sử dụng. Thay vì cố thiết kế các giải pháp riêng biệt để cho phép Auxon hoạt động với từng công cụ riêng lẻ, chúng tôi thay vào đó định hình Allocation Plan trở nên hữu ích một cách phổ quát (universally useful), sao cho các hệ thống tự động hóa này có thể vận hành trên các điểm tích hợp (integration points) của riêng chúng. Cách tiếp cận “bất khả tri” (“agnostic”) này đã trở thành chìa khóa cho quy trình onboarding (tiếp nhận) khách hàng mới của Auxon, bởi vì nó cho phép khách hàng bắt đầu sử dụng Auxon mà không phải chuyển sang một công cụ tự động hóa turnup, công cụ dự báo (forecasting tool), hay công cụ dữ liệu hiệu năng (performance data tool) cụ thể nào.

Chúng tôi cũng tận dụng các thiết kế mô-đun (modular designs) để xử lý các yêu cầu mơ hồ (fuzzy requirements) khi xây dựng một mô hình về hiệu năng máy móc (machine performance) bên trong Auxon. Dữ liệu về hiệu năng nền tảng máy móc trong tương lai (ví dụ, CPU) thì khan hiếm, nhưng người dùng của chúng tôi muốn có một cách để mô hình hóa nhiều kịch bản khác nhau về sức mạnh của máy (machine power). Chúng tôi đã trừu tượng hóa dữ liệu máy móc ra sau một giao diện (interface) duy nhất, cho phép người dùng tráo vào các mô hình khác nhau về hiệu năng máy móc trong tương lai. Về sau, chúng tôi mở rộng tính mô-đun này xa hơn nữa, dựa trên các yêu cầu ngày càng được xác định rõ hơn, để cung cấp một thư viện mô hình hóa hiệu năng máy móc (machine performance modeling library) đơn giản hoạt động bên trong giao diện này.

Nếu có một chủ đề rút ra được từ case study về Auxon của chúng tôi, thì đó là câu châm ngôn cũ “launch and iterate” (ra mắt và lặp lại) đặc biệt phù hợp trong các dự án phát triển phần mềm của SRE. Đừng chờ đợi thiết kế hoàn hảo; thay vào đó, hãy giữ tầm nhìn tổng thể trong đầu trong khi vẫn tiến về phía trước với việc thiết kế và phát triển. Khi bạn gặp phải những vùng bất định, hãy thiết kế phần mềm đủ linh hoạt để nếu quy trình (process) hoặc chiến lược (strategy) thay đổi ở một cấp cao hơn, thì bạn không phải gánh một chi phí làm lại (rework cost) khổng lồ. Nhưng đồng thời, hãy giữ mình bám sát thực tế bằng cách đảm bảo rằng các giải pháp tổng quát có một cách triển khai cụ thể, sát với thế giới thực, để chứng minh tính hữu dụng của thiết kế.

### Nâng cao nhận thức và Thúc đẩy sự chấp nhận (Raising Awareness and Driving Adoption)

Cũng như với bất kỳ sản phẩm nào, phần mềm do SRE phát triển phải được thiết kế với sự hiểu biết về người dùng và các yêu cầu của nó. Nó cần thúc đẩy sự chấp nhận (adoption) thông qua tính hữu dụng (utility), hiệu năng (performance), và năng lực đã được chứng minh trong việc vừa mang lại lợi ích cho các mục tiêu về độ tin cậy production (production reliability goals) của Google, vừa làm cho cuộc sống của các SRE tốt đẹp hơn. Quá trình quảng bá (socializing) một sản phẩm và đạt được sự đồng thuận ủng hộ (buy-in) trong toàn tổ chức là chìa khóa cho sự thành công của dự án.

Đừng đánh giá thấp nỗ lực cần thiết để nâng cao nhận thức và sự quan tâm đối với sản phẩm phần mềm của bạn — một bài thuyết trình đơn lẻ hay một email thông báo là không đủ. Việc quảng bá (socializing) các công cụ phần mềm nội bộ tới một lượng lớn khán giả đòi hỏi tất cả những điều sau:

- Một cách tiếp cận nhất quán và mạch lạc
- Sự vận động ủng hộ từ phía người dùng (user advocacy)
- Sự bảo trợ (sponsorship) của các kỹ sư cấp cao và ban quản lý, những người mà bạn sẽ phải chứng minh tính hữu dụng của sản phẩm cho họ thấy

Điều quan trọng là phải cân nhắc đến góc nhìn của khách hàng khi làm cho sản phẩm của bạn dễ dùng (usable). Một kỹ sư có thể không có thời gian hay không có hứng thú để đào sâu vào mã nguồn (source code) nhằm tìm hiểu cách sử dụng một công cụ. Mặc dù khách hàng nội bộ nhìn chung dễ dung thứ với những điểm thô ráp (rough edges) và các bản alpha sơ khai hơn so với khách hàng bên ngoài, nhưng vẫn cần thiết phải cung cấp tài liệu (documentation). Các SRE rất bận rộn, và nếu giải pháp của bạn quá khó hoặc gây bối rối, họ sẽ tự viết giải pháp của riêng mình.

#### Đặt ra kỳ vọng (Set expectations)

Khi một kỹ sư đã có nhiều năm quen thuộc với một không gian vấn đề bắt đầu thiết kế một sản phẩm, thật dễ để hình dung ra một trạng thái cuối cùng kiểu không tưởng (utopian end-state) cho công việc. Tuy nhiên, điều quan trọng là phải phân biệt giữa các mục tiêu khát vọng (aspirational goals) của sản phẩm với các tiêu chí thành công tối thiểu (minimum success criteria, hay Minimum Viable Product — Sản phẩm Khả dụng Tối thiểu). Các dự án có thể đánh mất sự tín nhiệm (credibility) và thất bại do hứa hẹn quá nhiều, quá sớm; đồng thời, nếu một sản phẩm không hứa hẹn một kết quả đủ đáng giá, thì có thể khó vượt qua được năng lượng kích hoạt (activation energy) cần thiết để thuyết phục các nhóm nội bộ thử một thứ gì đó mới. Việc thể hiện tiến độ ổn định, tăng dần (incremental) thông qua các bản phát hành (releases) nhỏ sẽ nâng cao niềm tin của người dùng vào khả năng của nhóm bạn trong việc cung cấp phần mềm hữu ích.

Trong trường hợp của Auxon, chúng tôi đã tạo ra một sự cân bằng bằng cách hoạch định một lộ trình dài hạn (long-term roadmap) song song với các bản vá ngắn hạn. Các nhóm được hứa hẹn rằng:

- Bất kỳ nỗ lực onboarding và cấu hình nào cũng sẽ mang lại lợi ích tức thì là làm dịu đi nỗi đau của việc bin packing thủ công cho các yêu cầu tài nguyên ngắn hạn.
- Khi các tính năng bổ sung được phát triển cho Auxon, chính những file cấu hình đó sẽ được mang sang dùng tiếp và mang lại những khoản tiết kiệm chi phí dài hạn mới, và rộng lớn hơn nhiều, cùng những lợi ích khác. Lộ trình dự án (project road map) cho phép các service nhanh chóng xác định liệu các use case (trường hợp sử dụng) hoặc các tính năng cần thiết của họ có chưa được hiện thực hóa trong các phiên bản đầu hay không. Trong khi đó, cách tiếp cận phát triển lặp (iterative development) của Auxon lại đổ ngược trở lại vào các ưu tiên phát triển và các cột mốc (milestones) mới cho lộ trình.

#### Xác định đúng đối tượng khách hàng (Identify appropriate customers)

Nhóm phát triển Auxon nhận ra rằng một giải pháp đồng phục cho tất cả (one-size solution) có thể không vừa vặn với mọi đối tượng; nhiều nhóm lớn hơn đã có sẵn các giải pháp tự xây dựng (home-grown) cho capacity planning hoạt động tạm ổn ở mức chấp nhận được. Mặc dù các công cụ tùy chỉnh của họ không hoàn hảo, nhưng các nhóm này không trải qua đủ nỗi đau trong quá trình capacity planning để phải thử một công cụ mới, đặc biệt là một bản phát hành alpha với những điểm còn thô ráp.

Các phiên bản đầu tiên của Auxon có chủ đích nhắm vào các nhóm chưa có sẵn bất kỳ quy trình capacity planning nào. Bởi vì các nhóm này dù sao cũng sẽ phải bỏ công sức cấu hình, bất kể họ chọn áp dụng một công cụ có sẵn hay cách tiếp cận mới của chúng tôi, nên họ có hứng thú với việc áp dụng công cụ mới nhất. Những thành công ban đầu mà Auxon đạt được với các nhóm này đã chứng minh tính hữu dụng của dự án, và biến chính những khách hàng đó thành những người vận động ủng hộ (advocates) cho công cụ. Việc định lượng (quantifying) tính hữu dụng của sản phẩm tỏ ra còn có lợi hơn nữa; khi chúng tôi onboard một trong các Business Area (Mảng Kinh doanh) của Google, nhóm đó đã viết một case study trình bày chi tiết quá trình và so sánh các kết quả trước và sau. Chỉ riêng việc tiết kiệm thời gian và giảm bớt toil (công việc vận hành thủ công, lặp đi lặp lại, không mang lại giá trị lâu dài) cho con người đã là một động lực to lớn để các nhóm khác cho Auxon một cơ hội thử nghiệm.



#### Dịch vụ khách hàng (Customer service)

Mặc dù phần mềm được phát triển bên trong SRE nhắm tới đối tượng là các TPM (Technical Program Manager — quản lý chương trình kỹ thuật) và kỹ sư có trình độ kỹ thuật cao, bất kỳ phần mềm nào đủ mức đổi mới sáng tạo vẫn đặt ra một đường cong học tập (learning curve) cho người dùng mới. Đừng ngại cung cấp hỗ trợ khách hàng kiểu "găng tay trắng" (white glove customer support — phục vụ tận tình, chu đáo từng chút một) cho những người dùng tiên phong (early adopter) để giúp họ vượt qua quá trình onboarding (làm quen, tiếp nhận ban đầu).

Đôi khi việc tự động hóa (automation) cũng kéo theo hàng loạt lo ngại về mặt cảm xúc, chẳng hạn như nỗi sợ rằng công việc của ai đó sẽ bị thay thế bởi một shell script. Bằng cách làm việc một-một với những người dùng tiên phong, bạn có thể giải tỏa những nỗi sợ đó một cách cá nhân, và chứng minh rằng thay vì sở hữu cái toil (công việc lặp đi lặp lại, nhàm chán) của việc thực hiện một tác vụ tẻ nhạt bằng tay, đội ngũ giờ đây lại sở hữu các cấu hình, quy trình và kết quả cuối cùng của công việc kỹ thuật của họ. Những người tiếp nhận sau (later adopter) sẽ được thuyết phục bởi những ví dụ thành công, hạnh phúc của những người tiên phong.

Hơn nữa, vì các đội SRE của Google phân bố khắp toàn cầu, những người ủng hộ tiên phong (early-adopter advocate) cho một dự án đặc biệt có giá trị, bởi họ có thể đóng vai trò là chuyên gia tại chỗ cho các đội khác đang quan tâm muốn thử nghiệm dự án.

#### Thiết kế ở đúng tầng mức (Designing at the right level)

Một ý tưởng mà chúng tôi gọi là _agnosticism_ (tính bất khả tri — viết phần mềm theo hướng tổng quát hóa để cho phép vô số nguồn dữ liệu khác nhau làm đầu vào) là một nguyên tắc then chốt trong thiết kế của Auxon. Agnosticism nghĩa là khách hàng không bị bắt buộc phải cam kết với bất kỳ một công cụ riêng lẻ nào để có thể sử dụng framework Auxon. Cách tiếp cận này cho phép Auxon vẫn giữ được tính hữu dụng tổng quát đủ dùng ngay cả khi các đội với những use case (trường hợp sử dụng) khác biệt bắt đầu dùng nó. Chúng tôi tiếp cận những người dùng tiềm năng với thông điệp: "cứ đến với những gì bạn đang có; chúng tôi sẽ làm việc với những gì bạn có sẵn." Bằng cách tránh tùy biến quá mức (over-customizing) cho một hai người dùng lớn, chúng tôi đạt được mức độ áp dụng rộng rãi hơn trên toàn tổ chức và hạ thấp rào cản gia nhập (barrier to entry) cho các service mới.

> _**Giải thích:** "Agnostic" trong kỹ thuật nghĩa là không phụ thuộc/không thiên vị một công nghệ cụ thể nào — ví dụ "database-agnostic" là chạy được với bất kỳ loại cơ sở dữ liệu nào. Ở đây Auxon được thiết kế để nhận dữ liệu từ bất kỳ nguồn nào, nên đội nào cũng dùng được mà không phải đổi công cụ sẵn có._

Chúng tôi cũng có ý thức nỗ lực để tránh cái bẫy định nghĩa thành công là việc áp dụng 100% trên toàn tổ chức. Trong nhiều trường hợp, có quy luật lợi ích giảm dần (diminishing returns) khi cố đi nốt chặng đường cuối cùng (last mile) để bật một tập tính năng đủ đáp ứng cho mọi service nằm trong cái "đuôi dài" (long tail) tại Google.

> _**Giải thích:** "Long tail" chỉ vô số các service nhỏ, ít quan trọng nhưng rất nhiều về số lượng; cố phục vụ tất cả chúng thường tốn công gấp bội mà thu lại lợi ích chẳng đáng bao nhiêu._

Intent-Based Capacity Planning

|

217

##### Động lực của đội ngũ (Team Dynamics)

Trong việc chọn kỹ sư để làm việc trên một sản phẩm phát triển phần mềm của SRE, chúng tôi nhận thấy lợi ích to lớn từ việc tạo ra một "đội hạt giống" (seed team) kết hợp giữa những người đa năng (generalist) — có khả năng nắm bắt nhanh một chủ đề mới — với những kỹ sư sở hữu bề rộng kiến thức và kinh nghiệm. Sự đa dạng về trải nghiệm giúp che lấp các điểm mù (blind spot) cũng như tránh cái bẫy giả định rằng use case của mọi đội đều giống như của bạn.

Điều thiết yếu là đội của bạn phải thiết lập được mối quan hệ làm việc với những chuyên gia (specialist) cần thiết, và các kỹ sư của bạn phải thoải mái khi làm việc trong một không gian vấn đề (problem space) mới. Đối với các đội SRE ở hầu hết các công ty, việc dấn thân vào không gian vấn đề mới này đòi hỏi phải thuê ngoài (outsourcing) các tác vụ hoặc làm việc với tư vấn viên (consultant), nhưng các đội SRE ở những tổ chức lớn hơn có thể hợp tác với chuyên gia nội bộ. Trong các giai đoạn đầu của việc hình thành ý tưởng và thiết kế Auxon, chúng tôi đã trình bày tài liệu thiết kế (design document) của mình cho các đội nội bộ của Google chuyên về Operations Research (Vận trù học) và Quantitative Analysis (Phân tích định lượng) nhằm khai thác chuyên môn của họ trong lĩnh vực này và để khởi động (bootstrap) kiến thức của đội Auxon về capacity planning (lập kế hoạch dung lượng).

Khi quá trình phát triển dự án tiếp tục và tập tính năng của Auxon trở nên rộng và phức tạp hơn, đội ngũ đã thu nạp thêm các thành viên có nền tảng về thống kê (statistics) và tối ưu hóa toán học (mathematical optimization), điều mà ở một công ty nhỏ hơn có thể tương đương với việc mời một tư vấn viên bên ngoài vào làm nội bộ. Những thành viên mới này có khả năng xác định các khu vực cần cải thiện khi chức năng cơ bản của dự án đã hoàn thiện và việc thêm sự tinh tế, trau chuốt (finesse) đã trở thành ưu tiên hàng đầu của chúng tôi.

Thời điểm thích hợp để mời các specialist tham gia, tất nhiên, sẽ khác nhau tùy từng dự án. Như một hướng dẫn tổng quát, dự án nên đã được khởi động thành công và chứng tỏ được sự thành công rõ ràng, sao cho kỹ năng của đội ngũ hiện tại sẽ được củng cố đáng kể nhờ chuyên môn bổ sung đó.

### Nuôi dưỡng Software Engineering trong SRE (Fostering Software Engineering in SRE)

Điều gì khiến một dự án trở thành ứng viên tốt để thực hiện bước nhảy từ một công cụ dùng một lần (one-off tool) thành một nỗ lực software engineering (kỹ thuật phần mềm) đầy đủ? Các tín hiệu tích cực mạnh mẽ bao gồm việc có những kỹ sư từng có kinh nghiệm trực tiếp trong lĩnh vực liên quan và có hứng thú làm việc trên dự án, cùng một tập người dùng mục tiêu có trình độ kỹ thuật cao (và do đó có khả năng cung cấp các báo cáo lỗi giàu thông tin — high-signal bug report — trong các giai đoạn đầu phát triển). Dự án nên mang lại những lợi ích dễ nhận thấy, chẳng hạn như giảm toil cho các SRE, cải thiện một thành phần hạ tầng (infrastructure) hiện có, hoặc hợp lý hóa một quy trình phức tạp.

Điều quan trọng là dự án phải khớp với toàn bộ tập mục tiêu (objective) của tổ chức, để các lãnh đạo kỹ thuật có thể cân nhắc tác động tiềm năng của nó và sau đó ủng hộ (advocate) cho dự án của bạn, vừa với các đội báo cáo trực tiếp cho họ, vừa với các đội khác có thể giao tiếp với đội của họ. Việc phổ biến và rà soát xuyên tổ chức (cross-organizational socialization and review) giúp

218

|

Chapter 18: Software Engineering in SRE

ngăn ngừa các nỗ lực rời rạc hoặc chồng chéo, và một sản phẩm dễ dàng được xác lập là góp phần thúc đẩy một mục tiêu cấp phòng ban (department-wide objective) sẽ dễ được bố trí nhân sự (staff) và hỗ trợ hơn.

Điều gì khiến một dự án trở thành ứng viên kém? Nhiều trong số đó là những "cờ đỏ" (red flag — dấu hiệu cảnh báo) mà bạn có thể nhận ra theo bản năng ở bất kỳ dự án phần mềm nào, chẳng hạn như phần mềm chạm vào quá nhiều bộ phận đang chuyển động cùng một lúc, hoặc thiết kế phần mềm đòi hỏi một cách tiếp cận được-ăn-cả-ngã-về-không (all-or-nothing) ngăn cản việc phát triển lặp (iterative development). Vì các đội SRE của Google hiện được tổ chức xoay quanh các service mà họ vận hành, các dự án do SRE phát triển đặc biệt có nguy cơ trở thành công việc quá đặc thù chỉ mang lại lợi ích cho một phần nhỏ của tổ chức. Vì các động cơ khuyến khích (incentive) của đội chủ yếu hướng tới việc mang lại trải nghiệm tuyệt vời cho người dùng của một service cụ thể, các dự án thường thất bại trong việc tổng quát hóa cho một use case rộng hơn, bởi việc chuẩn hóa (standardization) xuyên các đội SRE chỉ được xếp ở vị trí thứ hai. Ở đầu đối lập của quang phổ, những framework quá tổng quát cũng có thể gây vấn đề ngang ngửa; nếu một công cụ cố gắng quá linh hoạt và quá phổ quát, nó có nguy cơ không khớp hẳn với bất kỳ use case nào, và do đó tự thân nó không có đủ giá trị. Các dự án có phạm vi hoành tráng và mục tiêu trừu tượng thường đòi hỏi nỗ lực phát triển đáng kể, nhưng lại thiếu các use case cụ thể cần thiết để mang lại lợi ích cho người dùng cuối trong một khung thời gian hợp lý.

Như một ví dụ về use case rộng: một bộ cân bằng tải tầng 3 (layer-3 load balancer) do các SRE của Google phát triển đã tỏ ra thành công đến mức qua nhiều năm nó đã được tái sử dụng (repurpose) làm một sản phẩm hướng tới khách hàng thông qua Google Cloud Load Balancer [Eis16].

#### Xây dựng thành công văn hóa Software Engineering trong SRE: Nhân sự và Thời gian phát triển (Successfully Building a Software Engineering Culture in SRE: Staffing and Development Time)

Các SRE thường là người đa năng (generalist), bởi mong muốn học theo chiều rộng (breadth-first) thay vì chiều sâu (depth-first) rất phù hợp để hiểu bức tranh toàn cảnh lớn hơn (và có ít bức tranh nào lớn hơn hoạt động bên trong phức tạp của hạ tầng kỹ thuật hiện đại). Những kỹ sư này thường có kỹ năng lập trình (coding) và phát triển phần mềm mạnh, nhưng có thể không có kinh nghiệm SWE (Software Engineer — kỹ sư phần mềm) truyền thống của việc là một phần của đội sản phẩm hay phải suy nghĩ về các yêu cầu tính năng (feature request) của khách hàng. Một câu nói của một kỹ sư trong một dự án phát triển phần mềm SRE thời kỳ đầu đã tóm tắt cách tiếp cận thông thường của SRE đối với phần mềm: "Tôi đã có một design doc; sao chúng ta lại cần các requirement (yêu cầu) làm gì?" Hợp tác với các kỹ sư, TPM, hoặc PM (Product Manager — quản lý sản phẩm) quen thuộc với việc phát triển phần mềm hướng tới người dùng có thể giúp xây dựng một văn hóa phát triển phần mềm của đội ngũ, kết hợp những gì tốt nhất của cả việc phát triển sản phẩm phần mềm lẫn kinh nghiệm production thực hành.

Thời gian làm việc dự án chuyên biệt, không bị gián đoạn (Dedicated, noninterrupted, project work time) là thiết yếu cho bất kỳ nỗ lực phát triển phần mềm nào. Thời gian dự án chuyên biệt là cần thiết để cho phép tiến triển trên một dự án, bởi gần như không thể viết code — chứ chưa nói đến việc tập trung vào những dự án lớn hơn, có tác động hơn — khi bạn cứ phải nhảy qua nhảy lại (thrash) giữa nhiều tác vụ trong vòng một giờ đồng hồ. Do đó, khả năng được làm việc trên một dự án phần mềm mà không bị ngắt quãng (interrupt) thường là một lý do hấp dẫn để các kỹ sư bắt đầu làm việc trên một dự án phát triển. Khoảng thời gian như vậy phải được bảo vệ một cách quyết liệt.

Fostering Software Engineering in SRE

|

219

Phần lớn các sản phẩm phần mềm được phát triển bên trong SRE bắt đầu như những dự án phụ (side project) mà tính hữu dụng của chúng dẫn tới việc chúng lớn mạnh lên và được chính thức hóa. Tại thời điểm này, một sản phẩm có thể rẽ nhánh sang một trong vài hướng khả dĩ:

- Vẫn là một nỗ lực tự phát từ cơ sở (grassroots effort) được phát triển trong thời gian rảnh của các kỹ sư
- Được xác lập thành một dự án chính thức thông qua các quy trình có cấu trúc (xem "Getting There" — "Đường đi đến đó")
- Giành được sự bảo trợ của lãnh đạo cấp cao (executive sponsorship) từ trong ban lãnh đạo SRE để mở rộng thành một nỗ lực phát triển phần mềm được bố trí nhân sự đầy đủ

Tuy nhiên, trong bất kỳ kịch bản nào trong số này — và đây là một điểm đáng nhấn mạnh — điều thiết yếu là các SRE tham gia vào bất kỳ nỗ lực phát triển nào phải tiếp tục làm việc với tư cách là SRE, thay vì trở thành những lập trình viên toàn thời gian được nhúng vào trong tổ chức SRE. Việc đắm mình vào thế giới của production mang lại cho các SRE đang làm công việc phát triển một góc nhìn vô giá, bởi họ vừa là người tạo ra vừa là khách hàng của bất kỳ sản phẩm nào.



## Bắt tay vào thực hiện (Getting There)

Nếu bạn thích ý tưởng phát triển phần mềm một cách có tổ chức trong SRE, có lẽ bạn đang băn khoăn làm thế nào để đưa một mô hình phát triển phần mềm (software development model) vào một tổ chức SRE vốn đang tập trung vào việc hỗ trợ production (production support).

Trước hết, hãy nhận ra rằng mục tiêu này vừa là một thay đổi về tổ chức, vừa là một thách thức về kỹ thuật. Các SRE đã quen làm việc sát cánh với đồng đội, nhanh chóng phân tích và phản ứng với vấn đề. Vì vậy, bạn đang đi ngược lại bản năng tự nhiên của một SRE là viết nhanh một đoạn code để đáp ứng nhu cầu trước mắt của họ. Nếu đội SRE của bạn nhỏ, cách tiếp cận này có thể không thành vấn đề. Tuy nhiên, khi tổ chức của bạn lớn lên, cách làm tùy hứng (ad hoc) này sẽ không mở rộng được (scale), mà thay vào đó tạo ra những giải pháp phần mềm tuy hoạt động được nhưng hẹp về phạm vi hoặc chỉ phục vụ một mục đích duy nhất (single-purpose), không thể chia sẻ, dẫn đến lặp lại công sức một cách không thể tránh khỏi và lãng phí thời gian.

Tiếp theo, hãy nghĩ về điều bạn muốn đạt được khi phát triển phần mềm trong SRE. Bạn chỉ muốn nuôi dưỡng những thực hành phát triển phần mềm tốt hơn trong đội của mình, hay bạn quan tâm đến việc phát triển phần mềm tạo ra kết quả có thể dùng được xuyên suốt nhiều đội (across teams), thậm chí trở thành một tiêu chuẩn cho cả tổ chức? Trong các tổ chức lớn đã hình thành lâu năm, thay đổi sau (loại thứ hai) sẽ mất thời gian, có thể kéo dài nhiều năm. Một thay đổi như vậy cần được giải quyết trên nhiều mặt trận, nhưng đem lại lợi ích lớn hơn. Sau đây là một vài hướng dẫn rút ra từ kinh nghiệm của Google:

### Tạo ra và truyền đạt một thông điệp rõ ràng (Create and communicate a clear message)

Điều quan trọng là phải định nghĩa và truyền đạt chiến lược, kế hoạch của bạn, và — quan trọng nhất — những lợi ích mà SRE thu được từ nỗ lực này. Các SRE là một nhóm người hay hoài nghi (skeptical) (thực ra, sự hoài nghi là một phẩm chất mà chúng tôi cố ý tuyển chọn); phản ứng ban đầu của một SRE trước một nỗ lực như vậy thường sẽ là "nghe có vẻ quá nhiều overhead (chi phí phụ trội)" hoặc "nó sẽ chẳng bao giờ chạy được". Hãy bắt đầu bằng cách đưa ra một lập luận thuyết phục về việc chiến lược này sẽ giúp ích cho SRE như thế nào; ví dụ:

- Các giải pháp phần mềm nhất quán và được hỗ trợ giúp các SRE mới bắt nhịp nhanh hơn (speed ramp-up).
- Giảm bớt số cách thức để thực hiện cùng một tác vụ cho phép toàn bộ bộ phận hưởng lợi từ những kỹ năng mà bất kỳ đội đơn lẻ nào đã phát triển, qua đó làm cho tri thức và công sức trở nên có thể mang theo (portable) xuyên suốt các đội.

Khi các SRE bắt đầu đặt câu hỏi về việc chiến lược của bạn sẽ vận hành như thế nào, thay vì hỏi liệu có nên theo đuổi chiến lược đó hay không, thì bạn biết rằng mình đã vượt qua được rào cản đầu tiên.

### Đánh giá năng lực của tổ chức (Evaluate your organization's capabilities)

Các SRE có rất nhiều kỹ năng, nhưng việc một SRE thiếu kinh nghiệm trong vai trò một thành viên của đội đã xây dựng và giao một sản phẩm cho một tập người dùng là điều khá phổ biến. Để phát triển phần mềm hữu ích, trên thực tế bạn đang tạo ra một đội sản phẩm (product team). Đội đó bao gồm những vai trò và kỹ năng cần thiết mà tổ chức SRE của bạn trước đây có thể chưa từng yêu cầu. Liệu có ai đó đảm nhận vai trò product manager (quản lý sản phẩm), đóng vai người bênh vực cho khách hàng (customer advocate) hay không? Liệu tech lead (trưởng nhóm kỹ thuật) hay project manager (quản lý dự án) của bạn có kỹ năng và/hoặc kinh nghiệm để vận hành một quy trình phát triển agile (linh hoạt) hay không?

Hãy bắt đầu lấp những khoảng trống này bằng cách tận dụng những kỹ năng đã sẵn có trong công ty của bạn. Hãy nhờ đội phát triển sản phẩm (product development team) giúp bạn thiết lập các thực hành agile thông qua đào tạo hoặc kèm cặp (coaching). Hãy xin thời gian tư vấn từ một product manager để giúp bạn định nghĩa các yêu cầu sản phẩm (product requirements) và sắp xếp thứ tự ưu tiên cho công việc về tính năng (feature work). Với một cơ hội phát triển phần mềm đủ lớn, có thể có lý do để tuyển dụng những người chuyên trách cho các vai trò này. Việc đưa ra lập luận để tuyển cho các vai trò này sẽ dễ dàng hơn một khi bạn đã có một số kết quả thử nghiệm tích cực.

### Ra mắt và lặp đi lặp lại (Launch and iterate)

Khi bạn khởi động một chương trình phát triển phần mềm SRE, các nỗ lực của bạn sẽ được dõi theo bởi rất nhiều cặp mắt thận trọng. Điều quan trọng là phải thiết lập sự tín nhiệm (credibility) bằng cách giao một sản phẩm có giá trị trong một khoảng thời gian hợp lý. Vòng sản phẩm đầu tiên của bạn nên nhắm tới những mục tiêu tương đối đơn giản và khả thi — những mục tiêu không gây tranh cãi và chưa có giải pháp sẵn. Chúng tôi cũng thấy thành công khi kết hợp cách tiếp cận này với một nhịp sáu tháng phát hành cập nhật sản phẩm (product update releases), cung cấp thêm các tính năng hữu ích. Chu kỳ phát hành (release cycle) này cho phép các đội tập trung vào việc xác định đúng tập tính năng cần xây dựng, rồi xây dựng những tính năng đó trong khi đồng thời học cách trở thành một đội phát triển phần mềm năng suất. Sau lần ra mắt ban đầu, một số đội của Google đã chuyển sang mô hình push-on-green (chỉ triển khai khi mọi kiểm thử đều "xanh" — đạt) để giao sản phẩm và nhận phản hồi nhanh hơn nữa.

> _**Giải thích:** "push-on-green" nghĩa là code chỉ được tự động đẩy lên production khi toàn bộ các bài kiểm thử (test) đều ở trạng thái "xanh" (pass), giúp rút ngắn vòng lặp giao sản phẩm — phản hồi mà vẫn an toàn._

### Đừng hạ thấp tiêu chuẩn của bạn (Don't lower your standards)

Khi bắt đầu phát triển phần mềm, bạn có thể bị cám dỗ làm tắt, làm ẩu (cut corners). Hãy cưỡng lại sự thôi thúc này bằng cách tự giữ mình theo đúng những tiêu chuẩn mà các đội phát triển sản phẩm của bạn phải tuân theo. Ví dụ:

- Hãy tự hỏi bản thân: nếu sản phẩm này được tạo ra bởi một đội dev riêng biệt, liệu bạn có chấp nhận tiếp nhận, vận hành (onboard) sản phẩm đó không?
- Nếu giải pháp của bạn được áp dụng rộng rãi, nó có thể trở nên thiết yếu đối với các SRE để họ hoàn thành công việc của mình một cách thành công. Vì vậy, độ tin cậy (reliability) là vô cùng quan trọng. Bạn đã có sẵn các thực hành review code đúng đắn chưa? Bạn đã có kiểm thử end-to-end (đầu cuối) hay kiểm thử tích hợp (integration testing) chưa? Hãy để một đội SRE khác review sản phẩm về mức độ sẵn sàng cho production (production readiness) đúng như cách họ vẫn làm khi tiếp nhận bất kỳ service nào khác.

Phải mất một thời gian dài để xây dựng được sự tín nhiệm cho các nỗ lực phát triển phần mềm của bạn, nhưng chỉ mất một khoảng thời gian ngắn để đánh mất sự tín nhiệm đó do một bước đi sai lầm.

## Kết luận (Conclusions)

Các dự án software engineering (kỹ thuật phần mềm) trong SRE của Google đã phát triển rực rỡ khi tổ chức lớn mạnh lên, và trong nhiều trường hợp, những bài học rút ra từ — cùng với sự thực thi thành công của — các dự án phát triển phần mềm trước đó đã dọn đường cho những nỗ lực kế tiếp. Kinh nghiệm thực chiến độc đáo về production (hands-on production experience) mà các SRE mang đến cho việc phát triển công cụ có thể dẫn tới những cách tiếp cận đổi mới cho những vấn đề cũ kỹ, như đã thấy với sự ra đời của Auxon nhằm giải quyết bài toán phức tạp về capacity planning (lập kế hoạch năng lực). Các dự án phần mềm do SRE dẫn dắt cũng mang lại lợi ích rõ rệt cho công ty trong việc phát triển một mô hình bền vững để hỗ trợ các service ở quy mô lớn. Bởi vì các SRE thường phát triển phần mềm để hợp lý hóa những quy trình kém hiệu quả hoặc tự động hóa những tác vụ thông thường, nên các dự án này có nghĩa là đội SRE không phải mở rộng tuyến tính (scale linearly) theo kích cỡ của các service mà họ hỗ trợ. Cuối cùng, những lợi ích của việc để các SRE dành một phần thời gian của mình cho việc phát triển phần mềm sẽ được gặt hái bởi công ty, bởi chính tổ chức SRE, và bởi bản thân các SRE.



