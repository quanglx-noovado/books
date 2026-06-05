# Chapter 2 — Data Models and Query Languages (Mô hình Dữ liệu và Ngôn ngữ Truy vấn)

> Bản dịch tiếng Việt sách **"Designing Data-Intensive Applications"** (Martin Kleppmann, O'Reilly 2017). Dịch **đầy đủ, không lược bỏ** (đã qua bước verify đối chiếu); giữ nguyên thuật ngữ chuyên ngành tiếng Anh, kèm giải thích _in nghiêng_ ở những chỗ khó. Phần References được lược bỏ. Dùng cho mục đích học cá nhân.

> _Giới hạn ngôn ngữ của tôi cũng chính là giới hạn thế giới của tôi._
> —Ludwig Wittgenstein, Tractatus Logico-Philosophicus (1922)

Data model (mô hình dữ liệu) có lẽ là phần quan trọng nhất trong việc phát triển phần mềm, bởi vì chúng có ảnh hưởng sâu sắc: không chỉ đến cách viết phần mềm, mà còn đến cách chúng ta tư duy về vấn đề mà mình đang giải quyết.

Hầu hết các ứng dụng được xây dựng bằng cách xếp chồng data model này lên trên data model khác. Với mỗi tầng (layer), câu hỏi then chốt là: nó được biểu diễn như thế nào theo nghĩa của tầng thấp hơn kế tiếp? Ví dụ:

1. Là một application developer (lập trình viên ứng dụng), bạn nhìn vào thế giới thực (trong đó có con người, tổ chức, hàng hóa, hành động, dòng tiền, cảm biến, v.v.) và mô hình hóa nó theo nghĩa của các object (đối tượng) hoặc data structure (cấu trúc dữ liệu), cùng những API thao tác lên các cấu trúc dữ liệu đó. Những cấu trúc này thường mang tính đặc thù riêng cho ứng dụng của bạn.
2. Khi bạn muốn lưu trữ những cấu trúc dữ liệu đó, bạn biểu diễn chúng theo nghĩa của một data model đa dụng (general-purpose), chẳng hạn như tài liệu JSON hoặc XML, các bảng (table) trong một relational database (cơ sở dữ liệu quan hệ), hoặc một graph model (mô hình đồ thị).
3. Các kỹ sư đã xây dựng phần mềm cơ sở dữ liệu của bạn đã quyết định một cách để biểu diễn dữ liệu JSON/XML/relational/graph đó theo nghĩa của các byte trong bộ nhớ, trên đĩa, hoặc trên mạng. Cách biểu diễn này có thể cho phép dữ liệu được truy vấn, tìm kiếm, thao tác và xử lý theo nhiều cách khác nhau.
4. Ở những tầng còn thấp hơn nữa, các kỹ sư phần cứng đã tìm ra cách biểu diễn các byte theo nghĩa của dòng điện, xung ánh sáng, từ trường, và còn nhiều hơn nữa.

Trong một ứng dụng phức tạp có thể có nhiều tầng trung gian hơn, chẳng hạn như các API được xây dựng trên các API khác, nhưng ý tưởng cơ bản vẫn như vậy: mỗi tầng che giấu sự phức tạp của các tầng bên dưới nó bằng cách cung cấp một data model gọn gàng. Những lớp trừu tượng (abstraction) này cho phép các nhóm người khác nhau—ví dụ, các kỹ sư tại nhà cung cấp cơ sở dữ liệu và các application developer sử dụng cơ sở dữ liệu của họ—làm việc cùng nhau một cách hiệu quả.

Có rất nhiều loại data model khác nhau, và mỗi data model đều hàm chứa những giả định về cách nó sẽ được sử dụng. Một số kiểu sử dụng thì dễ dàng còn một số thì không được hỗ trợ; một số thao tác thì nhanh còn một số thì kém hiệu quả; một số phép biến đổi dữ liệu cảm thấy tự nhiên còn một số thì lại vụng về.

Việc làm chủ chỉ một data model thôi cũng có thể đòi hỏi rất nhiều công sức (hãy nghĩ xem có bao nhiêu cuốn sách viết về relational data modeling—mô hình hóa dữ liệu quan hệ). Xây dựng phần mềm vốn đã đủ khó rồi, ngay cả khi chỉ làm việc với một data model duy nhất và không phải bận tâm về cơ chế hoạt động bên trong của nó. Nhưng vì data model có ảnh hưởng sâu sắc đến những gì phần mềm bên trên nó có thể và không thể làm, nên việc chọn một data model phù hợp với ứng dụng là điều quan trọng.

Trong chương này, chúng ta sẽ xem xét một loạt các data model đa dụng dùng cho việc lưu trữ và truy vấn dữ liệu (điểm số 2 trong danh sách phía trên). Cụ thể, chúng ta sẽ so sánh relational model (mô hình quan hệ), document model (mô hình tài liệu), và một vài data model dựa trên graph (đồ thị). Chúng ta cũng sẽ xem xét nhiều query language (ngôn ngữ truy vấn) khác nhau và so sánh các use case (tình huống sử dụng) của chúng. Trong Chương 3, chúng ta sẽ thảo luận cách các storage engine (bộ máy lưu trữ) hoạt động; tức là, các data model này thực sự được hiện thực hóa như thế nào (điểm số 3 trong danh sách).

## Relational Model Versus Document Model (Mô hình Quan hệ so với Mô hình Tài liệu)

Data model được biết đến nhiều nhất ngày nay có lẽ là của SQL, dựa trên relational model do Edgar Codd đề xuất năm 1970 [1]: dữ liệu được tổ chức thành các relation (quan hệ; được gọi là table—bảng—trong SQL), trong đó mỗi relation là một tập hợp không có thứ tự gồm các tuple (bộ; chính là row—hàng—trong SQL).

Relational model là một đề xuất mang tính lý thuyết, và nhiều người vào thời điểm đó nghi ngờ liệu nó có thể được hiện thực hóa một cách hiệu quả hay không. Tuy nhiên, đến giữa thập niên 1980, các relational database management system (RDBMS—hệ quản trị cơ sở dữ liệu quan hệ) và SQL đã trở thành công cụ được lựa chọn bởi hầu hết những người cần lưu trữ và truy vấn dữ liệu có một dạng cấu trúc đều đặn nào đó. Sự thống trị của các relational database đã kéo dài khoảng 25–30 năm—một quãng thời gian dài vô tận trong lịch sử ngành điện toán.

Cội nguồn của các relational database nằm ở lĩnh vực xử lý dữ liệu doanh nghiệp (business data processing), vốn được thực hiện trên các máy tính lớn (mainframe) vào thập niên 1960 và 1970. Các use case này nhìn từ góc độ ngày nay có vẻ tầm thường: điển hình là transaction processing (xử lý giao dịch—nhập các giao dịch bán hàng hoặc ngân hàng, đặt vé máy bay, quản lý hàng tồn kho trong nhà kho) và batch processing (xử lý theo lô—lập hóa đơn khách hàng, tính lương, lập báo cáo).

Các cơ sở dữ liệu khác vào thời điểm đó buộc các application developer phải suy nghĩ rất nhiều về cách biểu diễn nội bộ của dữ liệu trong cơ sở dữ liệu. Mục tiêu của relational model là che giấu chi tiết hiện thực hóa đó đằng sau một giao diện gọn gàng hơn.

Qua nhiều năm, đã có nhiều cách tiếp cận cạnh tranh nhau trong việc lưu trữ và truy vấn dữ liệu. Vào thập niên 1970 và đầu thập niên 1980, network model (mô hình mạng) và hierarchical model (mô hình phân cấp) là những lựa chọn thay thế chính, nhưng relational model dần dần áp đảo chúng. Các object database (cơ sở dữ liệu đối tượng) xuất hiện rồi lại biến mất vào cuối thập niên 1980 và đầu thập niên 1990. Các XML database xuất hiện vào đầu thập niên 2000, nhưng chỉ được áp dụng trong những phạm vi hẹp (niche). Mỗi đối thủ cạnh tranh với relational model đều tạo ra rất nhiều sự thổi phồng (hype) vào thời của nó, nhưng nó chưa bao giờ kéo dài [2].

Khi máy tính trở nên mạnh mẽ hơn rất nhiều và được kết nối mạng, chúng bắt đầu được dùng cho những mục đích ngày càng đa dạng. Và điều đáng chú ý là, các relational database hóa ra lại tổng quát hóa rất tốt, vượt ra ngoài phạm vi ban đầu của chúng là xử lý dữ liệu doanh nghiệp, để áp dụng cho một loạt use case rộng lớn. Phần lớn những gì bạn thấy trên web ngày nay vẫn được vận hành bởi các relational database, dù đó là xuất bản trực tuyến, thảo luận, mạng xã hội, thương mại điện tử, trò chơi, các ứng dụng năng suất theo dạng phần mềm-như-một-dịch-vụ (software-as-a-service), hay nhiều thứ khác nữa.

### The Birth of NoSQL (Sự ra đời của NoSQL)

Giờ đây, vào thập niên 2010, NoSQL là nỗ lực mới nhất nhằm lật đổ sự thống trị của relational model. Cái tên "NoSQL" thật không may, vì nó thực ra không chỉ đến bất kỳ công nghệ cụ thể nào—ban đầu nó chỉ được dùng đơn giản như một hashtag bắt tai trên Twitter cho một buổi gặp mặt (meetup) về các cơ sở dữ liệu mã nguồn mở, phân tán, phi quan hệ (nonrelational) vào năm 2009 [3]. Tuy vậy, thuật ngữ này đã chạm đúng vào điểm nhạy cảm và nhanh chóng lan rộng khắp cộng đồng startup trên web và xa hơn nữa. Một số hệ thống cơ sở dữ liệu thú vị giờ đây được gắn với hashtag #NoSQL, và nó đã được diễn giải lại về sau (retroactively) thành Not Only SQL (Không chỉ SQL) [4].

Có một vài động lực thúc đẩy đằng sau việc áp dụng các cơ sở dữ liệu NoSQL, bao gồm:

- Nhu cầu về khả năng mở rộng (scalability) lớn hơn so với những gì các relational database có thể đạt được một cách dễ dàng, bao gồm các tập dữ liệu rất lớn hoặc throughput ghi (write throughput) rất cao
- Sự ưa chuộng rộng rãi đối với phần mềm tự do và mã nguồn mở thay vì các sản phẩm cơ sở dữ liệu thương mại
- Các thao tác truy vấn chuyên biệt không được relational model hỗ trợ tốt
- Sự bực bội với tính gò bó của các schema (lược đồ) quan hệ, cùng mong muốn có một data model năng động và giàu sức biểu đạt hơn [5]

Các ứng dụng khác nhau có những yêu cầu khác nhau, và lựa chọn công nghệ tốt nhất cho một use case này hoàn toàn có thể khác với lựa chọn tốt nhất cho một use case khác. Do đó, có vẻ rất khả dĩ là trong tương lai gần, các relational database sẽ tiếp tục được sử dụng song song với một loạt rộng lớn các kho dữ liệu phi quan hệ (nonrelational datastore)—một ý tưởng đôi khi được gọi là polyglot persistence (lưu trữ bền vững đa ngôn ngữ) [3].

### The Object-Relational Mismatch (Sự bất tương xứng giữa Đối tượng và Quan hệ)

Hầu hết việc phát triển ứng dụng ngày nay được thực hiện bằng các ngôn ngữ lập trình hướng đối tượng (object-oriented), điều này dẫn đến một lời chỉ trích phổ biến đối với data model của SQL: nếu dữ liệu được lưu trong các bảng quan hệ, thì cần phải có một tầng chuyển đổi (translation layer) vụng về giữa các object trong mã ứng dụng và mô hình cơ sở dữ liệu gồm các bảng, hàng và cột. Sự không ăn khớp giữa hai mô hình này đôi khi được gọi là impedance mismatch (sự bất tương xứng trở kháng).[^i]

Các framework object-relational mapping (ORM—ánh xạ đối tượng-quan hệ) như ActiveRecord và Hibernate giúp giảm bớt lượng mã rập khuôn (boilerplate code) cần thiết cho tầng chuyển đổi này, nhưng chúng không thể che giấu hoàn toàn những khác biệt giữa hai mô hình.

Ví dụ, _(Hình 2-1: minh họa cách một bản lý lịch—hồ sơ LinkedIn—được biểu diễn bằng một relational schema, với các bảng users, positions, education và contact_info liên kết qua user_id.)_ Hình 2-1 minh họa cách một bản lý lịch (résumé—chính là một hồ sơ LinkedIn) có thể được biểu diễn trong một relational schema (lược đồ quan hệ). Toàn bộ hồ sơ có thể được nhận diện bằng một định danh duy nhất, `user_id`. Những trường như `first_name` và `last_name` xuất hiện đúng một lần cho mỗi người dùng, nên chúng có thể được mô hình hóa thành các cột trên bảng `users`. Tuy nhiên, hầu hết mọi người đã trải qua nhiều hơn một công việc trong sự nghiệp của họ (các positions—vị trí công việc), và mọi người có thể có số lượng giai đoạn học vấn khác nhau cũng như bất kỳ số lượng thông tin liên hệ nào. Có một mối quan hệ một-nhiều (one-to-many) từ người dùng đến những mục này, và nó có thể được biểu diễn theo nhiều cách khác nhau:

- Trong mô hình SQL truyền thống (trước SQL:1999), cách biểu diễn được chuẩn hóa (normalized) phổ biến nhất là đặt positions, education và contact information vào các bảng riêng biệt, với một tham chiếu foreign key (khóa ngoại) trỏ đến bảng `users`, như trong Hình 2-1.
- Các phiên bản sau của chuẩn SQL đã bổ sung hỗ trợ cho các kiểu dữ liệu có cấu trúc (structured datatype) và dữ liệu XML; điều này cho phép dữ liệu đa giá trị (multi-valued) được lưu trữ bên trong một hàng duy nhất, kèm theo hỗ trợ truy vấn và lập chỉ mục (indexing) bên trong những tài liệu đó. Các tính năng này được hỗ trợ ở những mức độ khác nhau bởi Oracle, IBM DB2, MS SQL Server và PostgreSQL [6, 7]. Một kiểu dữ liệu JSON cũng được hỗ trợ bởi một số cơ sở dữ liệu, bao gồm IBM DB2, MySQL và PostgreSQL [8].
- Lựa chọn thứ ba là mã hóa các công việc, học vấn và thông tin liên hệ thành một tài liệu JSON hoặc XML, lưu nó trên một cột văn bản (text column) trong cơ sở dữ liệu, và để ứng dụng tự diễn giải cấu trúc cùng nội dung của nó. Trong thiết lập này, thông thường bạn không thể dùng cơ sở dữ liệu để truy vấn các giá trị bên trong cột đã được mã hóa đó.

_(Hình 2-1: Biểu diễn một hồ sơ LinkedIn bằng một relational schema. Ảnh Bill Gates do Wikimedia Commons cung cấp, Ricardo Stuckert, Agência Brasil.)_

**Hình 2-1.** Biểu diễn một hồ sơ LinkedIn bằng một relational schema. Ảnh Bill Gates do Wikimedia Commons cung cấp, Ricardo Stuckert, Agência Brasil.

Đối với một cấu trúc dữ liệu như một bản lý lịch, vốn phần lớn là một tài liệu khép kín (self-contained), thì một cách biểu diễn bằng JSON có thể khá phù hợp: xem Ví dụ 2-1. JSON có sức hấp dẫn ở chỗ nó đơn giản hơn nhiều so với XML. Các cơ sở dữ liệu hướng tài liệu (document-oriented) như MongoDB [9], RethinkDB [10], CouchDB [11] và Espresso [12] đều hỗ trợ data model này.

**Ví dụ 2-1.** Biểu diễn một hồ sơ LinkedIn dưới dạng một tài liệu JSON

```
{
  "user_id":     251,
  "first_name":  "Bill",
  "last_name":   "Gates",
  "summary":     "Co-chair of the Bill & Melinda Gates... Active blogger.",
  "region_id":   "us:91",
  "industry_id": 131,
  "photo_url":   "/p/7/000/253/05b/308dd6e.jpg",
  "positions": [
    {"job_title": "Co-chair", "organization": "Bill & Melinda Gates Foundation"},
    {"job_title": "Co-founder, Chairman", "organization": "Microsoft"}
  ],
  "education": [
    {"school_name": "Harvard University",       "start": 1973, "end": 1975},
    {"school_name": "Lakeside School, Seattle", "start": null, "end": null}
  ],
  "contact_info": {
    "blog":    "http://thegatesnotes.com",
    "twitter": "http://twitter.com/BillGates"
  }
}
```

Một số lập trình viên cảm thấy rằng mô hình JSON làm giảm impedance mismatch giữa mã ứng dụng và tầng lưu trữ. Tuy nhiên, như chúng ta sẽ thấy trong Chương 4, cũng có những vấn đề với JSON khi dùng làm một định dạng mã hóa dữ liệu (data encoding format). Việc thiếu một schema thường được nêu ra như một ưu điểm; chúng ta sẽ thảo luận điều này trong mục "Schema flexibility in the document model" (Tính linh hoạt của schema trong document model) ở trang 39.

Cách biểu diễn JSON có locality (tính cục bộ—mức độ dữ liệu liên quan nằm gần nhau) tốt hơn so với schema nhiều-bảng trong Hình 2-1. Nếu bạn muốn lấy về một hồ sơ trong ví dụ quan hệ, bạn cần phải hoặc thực hiện nhiều truy vấn (truy vấn mỗi bảng theo `user_id`), hoặc thực hiện một phép join nhiều chiều (multiway join) rối rắm giữa bảng `users` và các bảng phụ thuộc của nó. Trong cách biểu diễn JSON, tất cả thông tin liên quan đều nằm ở một chỗ, và một truy vấn là đủ.

Các mối quan hệ một-nhiều từ hồ sơ người dùng đến các vị trí công việc, lịch sử học vấn và thông tin liên hệ của người dùng ngụ ý một cấu trúc cây (tree structure) trong dữ liệu, và cách biểu diễn JSON làm cho cấu trúc cây này trở nên tường minh (xem Hình 2-2).

_(Hình 2-2: Các mối quan hệ một-nhiều tạo thành một cấu trúc cây.)_

**Hình 2-2.** Các mối quan hệ một-nhiều tạo thành một cấu trúc cây.

[^i]: Một thuật ngữ mượn từ ngành điện tử. Mọi mạch điện đều có một trở kháng (impedance—điện trở đối với dòng điện xoay chiều) nhất định ở các đầu vào và đầu ra của nó. Khi bạn nối đầu ra của một mạch với đầu vào của một mạch khác, sự truyền tải công suất qua kết nối đó sẽ được tối đa hóa nếu trở kháng đầu ra và trở kháng đầu vào của hai mạch khớp với nhau. Một sự bất tương xứng trở kháng (impedance mismatch) có thể dẫn đến phản xạ tín hiệu và những rắc rối khác.


### Many-to-One and Many-to-Many Relationships (Quan hệ nhiều-một và nhiều-nhiều)

Trong Ví dụ 2-1 ở phần trước, `region_id` và `industry_id` được đưa ra dưới dạng ID, chứ không phải dưới dạng chuỗi văn bản thuần (plain-text) "Greater Seattle Area" và "Philanthropy". Tại sao vậy?

Nếu giao diện người dùng có các trường nhập văn bản tự do (free-text) để nhập khu vực (region) và ngành nghề (industry), thì việc lưu chúng dưới dạng chuỗi văn bản thuần là hợp lý. Nhưng có những lợi ích khi sở hữu các danh sách được chuẩn hóa (standardized lists) gồm các khu vực địa lý và các ngành nghề, và để cho người dùng chọn từ một danh sách thả xuống (drop-down list) hoặc trình tự động hoàn thành (autocompleter):

- Phong cách và chính tả nhất quán xuyên suốt các hồ sơ (profile)
- Tránh sự mơ hồ (ví dụ, nếu có nhiều thành phố cùng tên)
- Dễ cập nhật—tên chỉ được lưu ở một nơi duy nhất, nên dễ cập nhật đồng loạt nếu nó từng cần phải thay đổi (ví dụ, đổi tên một thành phố do các sự kiện chính trị)
- Hỗ trợ bản địa hóa (localization)—khi trang web được dịch sang các ngôn ngữ khác, các danh sách được chuẩn hóa có thể được bản địa hóa, nhờ vậy khu vực và ngành nghề có thể được hiển thị bằng ngôn ngữ của người xem
- Tìm kiếm tốt hơn—ví dụ, một tìm kiếm các nhà từ thiện ở bang Washington có thể khớp với hồ sơ này, bởi vì danh sách các khu vực có thể mã hóa được sự thật rằng Seattle nằm ở Washington (điều này không thể hiện rõ ra từ chuỗi "Greater Seattle Area")

Việc bạn lưu một ID hay một chuỗi văn bản là một vấn đề về sự trùng lặp (duplication). Khi bạn dùng một ID, thông tin có ý nghĩa với con người (chẳng hạn như từ Philanthropy) chỉ được lưu ở một nơi duy nhất, và mọi thứ tham chiếu tới nó đều dùng một ID (vốn chỉ có ý nghĩa bên trong cơ sở dữ liệu). Khi bạn lưu văn bản trực tiếp, bạn đang trùng lặp thông tin có ý nghĩa với con người trong mọi bản ghi sử dụng nó.

Lợi ích của việc dùng một ID là vì nó không có ý nghĩa gì với con người, nó không bao giờ cần phải thay đổi: ID có thể giữ nguyên, ngay cả khi thông tin mà nó định danh thay đổi. Bất cứ thứ gì có ý nghĩa với con người đều có thể cần thay đổi vào lúc nào đó trong tương lai—và nếu thông tin ấy bị trùng lặp, tất cả các bản sao dư thừa đều cần được cập nhật. Điều đó gây ra chi phí ghi (write overhead), và mang rủi ro về sự không nhất quán (inconsistencies) (nơi mà một số bản sao của thông tin được cập nhật còn các bản khác thì không). Loại bỏ sự trùng lặp như vậy chính là ý tưởng then chốt đằng sau normalization (chuẩn hóa) trong các cơ sở dữ liệu.[^ii]

> Các quản trị viên cơ sở dữ liệu (database administrators) và các lập trình viên rất thích tranh luận về normalization và denormalization (phi chuẩn hóa), nhưng hiện tại chúng ta sẽ tạm gác lại phán xét. Trong Phần III của cuốn sách này, chúng ta sẽ quay lại chủ đề này và khám phá các cách thức có hệ thống để xử lý caching (lưu đệm), denormalization, và dữ liệu phái sinh (derived data).

Đáng tiếc là, việc normalize dữ liệu này đòi hỏi các quan hệ nhiều-một (many-to-one) (nhiều người sống ở một khu vực cụ thể, nhiều người làm việc trong một ngành nghề cụ thể), vốn không khớp một cách gọn gàng vào document model. Trong các cơ sở dữ liệu quan hệ (relational databases), việc tham chiếu tới các hàng (rows) trong các bảng khác bằng ID là chuyện bình thường, bởi vì các phép join (nối) thì dễ dàng. Trong các cơ sở dữ liệu document (document databases), các phép join không cần thiết cho các cấu trúc cây một-nhiều (one-to-many tree structures), và sự hỗ trợ cho các phép join thường yếu.[^iii]

Nếu bản thân cơ sở dữ liệu không hỗ trợ các phép join, bạn phải mô phỏng một phép join trong code ứng dụng bằng cách thực hiện nhiều truy vấn tới cơ sở dữ liệu. (Trong trường hợp này, các danh sách khu vực và ngành nghề có lẽ đủ nhỏ và đủ ít thay đổi để ứng dụng có thể đơn giản giữ chúng trong bộ nhớ. Nhưng dù sao đi nữa, công việc thực hiện phép join được chuyển từ cơ sở dữ liệu sang code ứng dụng.)

Hơn nữa, ngay cả khi phiên bản ban đầu của một ứng dụng khớp tốt với một document model không có join (join-free), dữ liệu vẫn có xu hướng trở nên liên kết với nhau nhiều hơn khi các tính năng được bổ sung vào các ứng dụng. Ví dụ, hãy xem xét một vài thay đổi mà chúng ta có thể thực hiện với ví dụ về bản lý lịch (résumé):

**Các tổ chức và trường học dưới dạng các thực thể (entities)**

Trong phần mô tả trước, organization (công ty nơi người dùng đã làm việc) và school_name (nơi họ đã học) chỉ là các chuỗi (strings). Có lẽ chúng nên là các tham chiếu tới các thực thể thì hơn? Khi đó mỗi tổ chức, trường học, hay trường đại học có thể có trang web riêng của nó (với logo, news feed (nguồn cấp tin tức), v.v.); mỗi bản lý lịch có thể liên kết tới các tổ chức và trường học mà nó nhắc đến, và bao gồm cả logo cùng các thông tin khác của chúng (xem Hình 2-3 để có một ví dụ từ LinkedIn).

**Các lời giới thiệu (Recommendations)**

Giả sử bạn muốn thêm một tính năng mới: một người dùng có thể viết một lời giới thiệu cho một người dùng khác. Lời giới thiệu được hiển thị trên bản lý lịch của người dùng được giới thiệu, cùng với tên và ảnh của người dùng đưa ra lời giới thiệu. Nếu người giới thiệu cập nhật ảnh của họ, bất kỳ lời giới thiệu nào họ đã viết đều cần phải phản ánh tấm ảnh mới. Do đó, lời giới thiệu nên có một tham chiếu tới hồ sơ của tác giả.

_(Hình 2-3: Tên công ty không chỉ là một chuỗi, mà là một liên kết tới một thực thể công ty.)_

**Hình 2-3. Tên công ty không chỉ là một chuỗi, mà là một liên kết tới một thực thể công ty. Ảnh chụp màn hình của linkedin.com.**

Hình 2-4 minh họa các tính năng mới này đòi hỏi các quan hệ nhiều-nhiều (many-to-many) như thế nào. Dữ liệu bên trong mỗi hình chữ nhật nét đứt có thể được gom lại thành một document, nhưng các tham chiếu tới các tổ chức, trường học, và những người dùng khác cần được biểu diễn dưới dạng các tham chiếu, và đòi hỏi các phép join khi được truy vấn.

_(Hình 2-4: Mở rộng các bản lý lịch với các quan hệ nhiều-nhiều.)_

**Hình 2-4. Mở rộng các bản lý lịch với các quan hệ nhiều-nhiều.**

### Are Document Databases Repeating History? (Phải chăng các cơ sở dữ liệu document đang lặp lại lịch sử?)

Trong khi các quan hệ nhiều-nhiều (many-to-many) và các phép join được sử dụng thường lệ trong các cơ sở dữ liệu quan hệ (relational databases), các cơ sở dữ liệu document (document databases) và NoSQL đã mở lại cuộc tranh luận về cách tốt nhất để biểu diễn các quan hệ như vậy trong một cơ sở dữ liệu. Cuộc tranh luận này còn xưa hơn NoSQL nhiều—thực tế, nó truy về tận những hệ thống cơ sở dữ liệu được vi tính hóa sớm nhất.

Cơ sở dữ liệu phổ biến nhất cho việc xử lý dữ liệu nghiệp vụ (business data processing) trong thập niên 1970 là Information Management System (IMS) của IBM, ban đầu được phát triển để quản lý kho hàng (stock-keeping) trong chương trình không gian Apollo và lần đầu được phát hành thương mại vào năm 1968 [13]. Nó vẫn còn được sử dụng và bảo trì cho đến ngày nay, chạy trên OS/390 trên các máy mainframe của IBM [14].

Thiết kế của IMS đã dùng một mô hình dữ liệu khá đơn giản gọi là hierarchical model (mô hình phân cấp), vốn có một vài điểm tương đồng đáng kể với mô hình JSON được dùng bởi các cơ sở dữ liệu document [2]. Nó biểu diễn toàn bộ dữ liệu dưới dạng một cây các bản ghi lồng bên trong các bản ghi (a tree of records nested within records), khá giống với cấu trúc JSON ở Hình 2-2.

Giống như các cơ sở dữ liệu document, IMS hoạt động tốt với các quan hệ một-nhiều (one-to-many), nhưng nó khiến các quan hệ nhiều-nhiều (many-to-many) trở nên khó khăn, và nó không hỗ trợ các phép join. Các lập trình viên phải quyết định xem nên trùng lặp (denormalize) dữ liệu hay là phải giải quyết thủ công các tham chiếu từ bản ghi này sang bản ghi khác. Những vấn đề của thập niên 1960 và 1970 này rất giống với những vấn đề mà các lập trình viên đang gặp phải với các cơ sở dữ liệu document ngày nay [15].

Nhiều giải pháp khác nhau đã được đề xuất để giải quyết các hạn chế của hierarchical model. Hai giải pháp nổi bật nhất là relational model (vốn đã trở thành SQL, và chiếm lĩnh cả thế giới) và network model (mô hình mạng) (vốn ban đầu có một lượng người theo đông đảo nhưng cuối cùng phai mờ vào quên lãng). “Cuộc đại tranh luận” (the “great debate”) giữa hai phe này đã kéo dài trong phần lớn thập niên 1970 [2].

Vì vấn đề mà hai mô hình ấy đang giải quyết vẫn còn rất liên quan đến ngày nay, nên đáng để xem xét lại một cách ngắn gọn cuộc tranh luận này dưới ánh sáng của ngày nay.

#### The network model (Mô hình mạng)

Network model đã được chuẩn hóa bởi một ủy ban gọi là Conference on Data Systems Languages (CODASYL) và được hiện thực bởi nhiều nhà cung cấp cơ sở dữ liệu khác nhau; nó cũng được biết đến với tên CODASYL model [16].

CODASYL model là một sự tổng quát hóa (generalization) của hierarchical model. Trong cấu trúc cây của hierarchical model, mỗi bản ghi có đúng một cha (parent); trong network model, một bản ghi có thể có nhiều cha. Ví dụ, có thể có một bản ghi cho khu vực "Greater Seattle Area", và mọi người dùng từng sống ở khu vực ấy đều có thể được liên kết tới nó. Điều này cho phép các quan hệ nhiều-một (many-to-one) và nhiều-nhiều (many-to-many) được mô hình hóa.

Các liên kết (links) giữa các bản ghi trong network model không phải là các foreign key (khóa ngoại), mà giống các con trỏ (pointers) trong một ngôn ngữ lập trình hơn (trong khi vẫn được lưu trên đĩa). Cách duy nhất để truy cập một bản ghi là đi theo một đường dẫn (path) từ một bản ghi gốc (root record) dọc theo những chuỗi liên kết này. Điều này được gọi là một access path (đường dẫn truy cập).

Trong trường hợp đơn giản nhất, một access path có thể giống như việc duyệt qua một danh sách liên kết (linked list): bắt đầu từ đầu danh sách, và xem xét từng bản ghi một cho tới khi bạn tìm thấy cái mình muốn. Nhưng trong một thế giới của các quan hệ nhiều-nhiều, nhiều đường dẫn khác nhau có thể dẫn tới cùng một bản ghi, và một lập trình viên làm việc với network model phải theo dõi các access path khác nhau này trong đầu của họ.

Một truy vấn trong CODASYL được thực hiện bằng cách di chuyển một con trỏ (cursor) xuyên qua cơ sở dữ liệu bằng cách lặp qua các danh sách bản ghi và đi theo các access path. Nếu một bản ghi có nhiều cha (tức là nhiều con trỏ đi vào từ các bản ghi khác), code ứng dụng phải theo dõi tất cả các quan hệ đa dạng đó. Ngay cả các thành viên của ủy ban CODASYL cũng thừa nhận rằng điều này giống như đang di chuyển vòng quanh trong một không gian dữ liệu n chiều (n-dimensional data space) [17].

Mặc dù việc lựa chọn access path thủ công có khả năng tận dụng hiệu quả nhất các năng lực phần cứng vô cùng hạn chế của thập niên 1970 (chẳng hạn như các ổ băng từ (tape drives), vốn có thao tác tìm kiếm (seek) cực kỳ chậm), nhưng vấn đề là chúng khiến cho code dùng để truy vấn và cập nhật cơ sở dữ liệu trở nên phức tạp và thiếu linh hoạt. Với cả hierarchical model lẫn network model, nếu bạn không có một đường dẫn tới dữ liệu mình muốn, bạn ở vào một tình huống khó khăn. Bạn có thể thay đổi các access path, nhưng rồi bạn phải đi qua rất nhiều code truy vấn cơ sở dữ liệu viết tay (handwritten) và viết lại nó để xử lý các access path mới. Việc tạo ra các thay đổi cho mô hình dữ liệu của một ứng dụng là khó khăn.

#### The relational model (Mô hình quan hệ)

Trái lại, điều mà relational model đã làm là bày tất cả dữ liệu ra một cách công khai: một relation (quan hệ) (bảng) đơn giản là một tập hợp các tuple (bộ) (các hàng), chỉ vậy thôi. Không có các cấu trúc lồng nhau rối rắm như mê cung, không có các access path phức tạp phải đi theo nếu bạn muốn xem xét dữ liệu. Bạn có thể đọc bất kỳ hàng nào hoặc tất cả các hàng trong một bảng, chọn lựa những hàng khớp với một điều kiện tùy ý. Bạn có thể đọc một hàng cụ thể bằng cách chỉ định một số cột làm một khóa (key) và khớp trên các cột đó. Bạn có thể chèn một hàng mới vào bất kỳ bảng nào mà không phải lo lắng về các quan hệ foreign key đi tới và đi từ các bảng khác.[^iv]

Trong một cơ sở dữ liệu quan hệ, query optimizer (bộ tối ưu hóa truy vấn) tự động quyết định những phần nào của truy vấn sẽ được thực thi theo thứ tự nào, và những index (chỉ mục) nào sẽ được dùng. Những lựa chọn đó thực chất chính là “access path”, nhưng điểm khác biệt lớn là chúng được tạo ra một cách tự động bởi query optimizer, chứ không phải bởi lập trình viên ứng dụng, nên chúng ta hiếm khi cần nghĩ về chúng.

Nếu bạn muốn truy vấn dữ liệu của mình theo các cách mới, bạn chỉ cần khai báo một index mới, và các truy vấn sẽ tự động dùng bất kỳ index nào phù hợp nhất. Bạn không cần thay đổi các truy vấn của mình để tận dụng một index mới. (Xem thêm “Query Languages for Data” ở trang 42.) Như vậy relational model đã khiến cho việc thêm các tính năng mới vào các ứng dụng trở nên dễ dàng hơn nhiều.

Các query optimizer cho các cơ sở dữ liệu quan hệ là những con quái vật phức tạp, và chúng đã ngốn nhiều năm nỗ lực nghiên cứu và phát triển [18]. Nhưng một sự thấu hiểu then chốt của relational model là điều này: bạn chỉ cần xây dựng một query optimizer một lần, và rồi tất cả các ứng dụng dùng cơ sở dữ liệu ấy đều có thể hưởng lợi từ nó. Nếu bạn không có một query optimizer, thì việc viết tay (handcode) các access path cho một truy vấn cụ thể sẽ dễ hơn là việc viết một bộ tối ưu hóa đa dụng (general-purpose optimizer)—nhưng giải pháp đa dụng mới là cái thắng về lâu dài.

#### Comparison to document databases (So sánh với các cơ sở dữ liệu document)

Các cơ sở dữ liệu document đã quay trở lại với hierarchical model ở một khía cạnh: lưu trữ các bản ghi lồng nhau (nested records) (các quan hệ một-nhiều, chẳng hạn như `positions`, `education`, và `contact_info` trong Hình 2-1) bên trong bản ghi cha của chúng thay vì trong một bảng riêng biệt.

Tuy nhiên, khi nói đến việc biểu diễn các quan hệ nhiều-một (many-to-one) và nhiều-nhiều (many-to-many), các cơ sở dữ liệu quan hệ và document về cơ bản không khác nhau: trong cả hai trường hợp, mục có liên quan được tham chiếu bởi một định danh duy nhất (unique identifier), thứ mà được gọi là một foreign key trong relational model và một document reference (tham chiếu document) trong document model [9]. Định danh đó được phân giải (resolved) tại thời điểm đọc (read time) bằng cách dùng một phép join hoặc các truy vấn tiếp theo (follow-up queries). Cho đến nay, các cơ sở dữ liệu document vẫn chưa đi theo con đường của CODASYL.

[^ii]: Tài liệu về relational model phân biệt một vài normal form (dạng chuẩn) khác nhau, nhưng những sự phân biệt ấy ít có ý nghĩa thực tiễn. Theo một quy tắc kinh nghiệm, nếu bạn đang trùng lặp các giá trị mà lẽ ra có thể được lưu chỉ ở một nơi duy nhất, thì schema không được chuẩn hóa (normalized).

[^iii]: Tại thời điểm viết, các phép join được hỗ trợ trong RethinkDB, không được hỗ trợ trong MongoDB, và chỉ được hỗ trợ trong các view được khai báo trước (predeclared views) trong CouchDB.

[^iv]: Các ràng buộc foreign key (foreign key constraints) cho phép bạn hạn chế các sửa đổi, nhưng các ràng buộc như vậy không bắt buộc đối với relational model. Ngay cả khi có các ràng buộc, các phép join trên các foreign key vẫn được thực hiện tại thời điểm truy vấn (query time), trong khi ở CODASYL, phép join thực chất được thực hiện tại thời điểm chèn (insert time).


### Relational Versus Document Databases Today (So sánh cơ sở dữ liệu relational và document ngày nay)

Có nhiều khác biệt cần cân nhắc khi so sánh relational database (cơ sở dữ liệu quan hệ) với document database (cơ sở dữ liệu tài liệu), bao gồm các đặc tính fault-tolerance (khả năng chịu lỗi) của chúng (xem Chương 5) và cách xử lý concurrency (tính đồng thời) (xem Chương 7). Trong chương này, chúng ta sẽ chỉ tập trung vào những khác biệt về data model (mô hình dữ liệu).

Các luận điểm chính ủng hộ document data model là schema flexibility (tính linh hoạt của lược đồ), hiệu năng tốt hơn nhờ locality (tính cục bộ), và việc đối với một số ứng dụng nó gần gũi hơn với các cấu trúc dữ liệu mà ứng dụng sử dụng. Relational model phản bác lại bằng cách cung cấp hỗ trợ tốt hơn cho join (phép nối), cũng như các quan hệ many-to-one (nhiều-một) và many-to-many (nhiều-nhiều).

#### Which data model leads to simpler application code? (Data model nào dẫn đến code ứng dụng đơn giản hơn?)

Nếu dữ liệu trong ứng dụng của bạn có cấu trúc dạng tài liệu (document-like) (tức là một cây các quan hệ one-to-many (một-nhiều), nơi mà thông thường toàn bộ cây được nạp cùng một lúc), thì có lẽ dùng document model là một ý tưởng tốt. Kỹ thuật shredding (băm nhỏ) của relational—tức là tách một cấu trúc dạng tài liệu thành nhiều bảng (như `positions`, `education`, và `contact_info` trong Hình 2-1)—có thể dẫn đến những schema cồng kềnh và code ứng dụng phức tạp một cách không cần thiết.

Document model có những hạn chế: ví dụ, bạn không thể tham chiếu trực tiếp đến một mục lồng bên trong (nested item) của một tài liệu, mà thay vào đó bạn cần phải nói điều gì đó như "mục thứ hai trong danh sách các positions của user 251" (rất giống với một access path (đường truy cập) trong hierarchical model (mô hình phân cấp)). Tuy nhiên, miễn là các tài liệu không bị lồng nhau quá sâu, thì điều đó thường không phải là vấn đề.

Việc hỗ trợ join kém trong document database có thể là vấn đề hoặc không, tùy thuộc vào ứng dụng. Ví dụ, các quan hệ many-to-many có thể không bao giờ cần đến trong một ứng dụng analytics (phân tích) dùng document database để ghi lại những sự kiện nào đã xảy ra vào thời điểm nào [19].

Tuy nhiên, nếu ứng dụng của bạn thực sự có dùng các quan hệ many-to-many, thì document model trở nên kém hấp dẫn hơn. Có thể giảm bớt nhu cầu dùng join bằng cách denormalizing (phi chuẩn hóa), nhưng khi đó code ứng dụng cần làm thêm công việc để giữ cho dữ liệu đã được denormalize luôn nhất quán. Join có thể được mô phỏng trong code ứng dụng bằng cách thực hiện nhiều yêu cầu đến cơ sở dữ liệu, nhưng điều đó cũng đẩy độ phức tạp vào trong ứng dụng và thường chậm hơn so với một join được thực hiện bởi code chuyên dụng bên trong cơ sở dữ liệu. Trong những trường hợp như vậy, việc dùng document model có thể dẫn đến code ứng dụng phức tạp hơn đáng kể và hiệu năng tệ hơn [15].

Không thể nói một cách tổng quát rằng data model nào dẫn đến code ứng dụng đơn giản hơn; điều đó phụ thuộc vào các loại quan hệ tồn tại giữa các mục dữ liệu. Đối với dữ liệu có tính liên kết cao (highly interconnected), document model thì vụng về, relational model thì chấp nhận được, còn graph model (mô hình đồ thị) (xem "Graph-Like Data Models" ở trang 49) là tự nhiên nhất.

#### Schema flexibility in the document model (Tính linh hoạt của schema trong document model)

Hầu hết các document database, và hỗ trợ JSON trong các relational database, không áp đặt bất kỳ schema nào lên dữ liệu trong các tài liệu. Hỗ trợ XML trong các relational database thường đi kèm với schema validation (kiểm tra hợp lệ theo lược đồ) tùy chọn. Không có schema nghĩa là có thể thêm các key và value tùy ý vào một tài liệu, và khi đọc, các client không có gì bảo đảm về việc các tài liệu có thể chứa những field nào.

Document database đôi khi được gọi là schemaless (không có lược đồ), nhưng cách gọi đó gây hiểu lầm, vì code đọc dữ liệu thường giả định một dạng cấu trúc nào đó—tức là có một schema ngầm định (implicit schema), nhưng nó không được cơ sở dữ liệu áp đặt [20]. Một thuật ngữ chính xác hơn là schema-on-read (cấu trúc của dữ liệu là ngầm định, và chỉ được diễn giải khi dữ liệu được đọc), trái ngược với schema-on-write (cách tiếp cận truyền thống của relational database, nơi schema là tường minh và cơ sở dữ liệu bảo đảm rằng mọi dữ liệu được ghi đều tuân theo nó) [21].

Schema-on-read tương tự với dynamic (runtime) type checking (kiểm tra kiểu động, lúc chạy) trong các ngôn ngữ lập trình, trong khi schema-on-write tương tự với static (compile-time) type checking (kiểm tra kiểu tĩnh, lúc biên dịch). Cũng giống như những người ủng hộ static và dynamic type checking có những cuộc tranh luận lớn về ưu điểm tương đối của chúng [22], việc áp đặt schema trong cơ sở dữ liệu là một chủ đề gây tranh cãi, và nhìn chung không có câu trả lời đúng hay sai.

Sự khác biệt giữa các cách tiếp cận đặc biệt dễ thấy trong các tình huống mà một ứng dụng muốn thay đổi định dạng dữ liệu của nó. Ví dụ, giả sử hiện tại bạn đang lưu họ tên đầy đủ của mỗi user trong một field, và thay vào đó bạn muốn lưu first name (tên) và last name (họ) riêng biệt [23]. Trong một document database, bạn sẽ chỉ bắt đầu ghi các tài liệu mới với các field mới và có code trong ứng dụng để xử lý trường hợp khi các tài liệu cũ được đọc. Ví dụ:

```
if (user && user.name && !user.first_name) {
    // Documents written before Dec 8, 2013 don't have first_name
    user.first_name = user.name.split(" ")[0];
}
```

Mặt khác, trong một schema cơ sở dữ liệu "statically typed" (kiểu tĩnh), bạn thường sẽ thực hiện một migration (di trú dữ liệu) đại loại như sau:

```
ALTER TABLE users ADD COLUMN first_name text;
UPDATE users SET first_name = split_part(name, ' ', 1);      -- PostgreSQL
UPDATE users SET first_name = substring_index(name, ' ', 1);  -- MySQL
```

Việc thay đổi schema mang tiếng xấu là chậm và đòi hỏi downtime (thời gian ngừng hoạt động). Tiếng xấu này không hoàn toàn xứng đáng: hầu hết các hệ relational database thực thi câu lệnh `ALTER TABLE` trong vài mili-giây. MySQL là một ngoại lệ đáng chú ý—nó sao chép toàn bộ bảng khi `ALTER TABLE`, điều này có thể đồng nghĩa với hàng phút hoặc thậm chí hàng giờ downtime khi thay đổi một bảng lớn—mặc dù có nhiều công cụ tồn tại để khắc phục hạn chế này [24, 25, 26].

Việc chạy câu lệnh `UPDATE` trên một bảng lớn có khả năng sẽ chậm trên bất kỳ cơ sở dữ liệu nào, vì mỗi hàng đều cần được ghi lại. Nếu điều đó không chấp nhận được, ứng dụng có thể để `first_name` ở giá trị mặc định `NULL` và điền vào lúc đọc (at read time), giống như cách nó làm với một document database.

Cách tiếp cận schema-on-read có lợi nếu các mục trong collection (tập hợp) không phải tất cả đều có cùng cấu trúc vì một lý do nào đó (tức là dữ liệu là heterogeneous (không đồng nhất))—ví dụ, bởi vì:

- Có nhiều loại đối tượng khác nhau, và việc đặt mỗi loại đối tượng vào bảng riêng của nó là không thực tế.
- Cấu trúc của dữ liệu được quyết định bởi các hệ thống bên ngoài mà bạn không có quyền kiểm soát và có thể thay đổi bất cứ lúc nào.

Trong những tình huống như thế này, một schema có thể gây hại nhiều hơn là có lợi, và các tài liệu schemaless có thể là một data model tự nhiên hơn nhiều. Nhưng trong các trường hợp mà tất cả các bản ghi đều được kỳ vọng có cùng cấu trúc, schema là một cơ chế hữu ích để ghi tài liệu (documenting) và áp đặt cấu trúc đó. Chúng ta sẽ thảo luận về schema và schema evolution (sự tiến hóa của lược đồ) chi tiết hơn ở Chương 4.

#### Data locality for queries (Tính cục bộ dữ liệu cho các truy vấn)

Một tài liệu thường được lưu trữ dưới dạng một chuỗi liên tục duy nhất, được mã hóa (encode) dưới dạng JSON, XML, hoặc một biến thể nhị phân của chúng (chẳng hạn như BSON của MongoDB). Nếu ứng dụng của bạn thường cần truy cập toàn bộ tài liệu (ví dụ, để render (kết xuất) nó trên một trang web), thì có một lợi thế về hiệu năng nhờ storage locality (tính cục bộ về lưu trữ) này. Nếu dữ liệu bị tách ra trên nhiều bảng, như trong Hình 2-1, thì cần nhiều lần tra cứu index (index lookup) để lấy được tất cả, điều này có thể đòi hỏi nhiều disk seek (lần tìm kiếm trên đĩa) hơn và tốn nhiều thời gian hơn.

Lợi thế về locality chỉ áp dụng nếu bạn cần những phần lớn của tài liệu cùng một lúc. Cơ sở dữ liệu thường cần nạp toàn bộ tài liệu, ngay cả khi bạn chỉ truy cập một phần nhỏ của nó, điều này có thể lãng phí đối với các tài liệu lớn. Khi cập nhật một tài liệu, toàn bộ tài liệu thường cần được ghi lại—chỉ những sửa đổi không làm thay đổi kích thước đã mã hóa của một tài liệu mới có thể dễ dàng được thực hiện tại chỗ (in place) [19]. Vì những lý do này, nhìn chung khuyến nghị bạn nên giữ các tài liệu khá nhỏ và tránh các thao tác ghi làm tăng kích thước của một tài liệu [9]. Những hạn chế về hiệu năng này làm giảm đáng kể tập hợp các tình huống mà document database tỏ ra hữu ích.

Cũng đáng chỉ ra rằng ý tưởng nhóm các dữ liệu liên quan lại với nhau để có locality không chỉ giới hạn ở document model. Ví dụ, cơ sở dữ liệu Spanner của Google cung cấp các đặc tính locality tương tự trong một relational data model, bằng cách cho phép schema khai báo rằng các hàng của một bảng nên được interleave (xen kẽ) (lồng) bên trong một bảng cha [27]. Oracle cũng cho phép điều tương tự, bằng cách dùng một tính năng gọi là multi-table index cluster tables (bảng cụm chỉ mục đa bảng) [28]. Khái niệm column-family (họ cột) trong Bigtable data model (được dùng trong Cassandra và HBase) cũng có mục đích tương tự là quản lý locality [29].

Chúng ta cũng sẽ tìm hiểu thêm về locality ở Chương 3.

#### Convergence of document and relational databases (Sự hội tụ của document database và relational database)

Hầu hết các hệ relational database (ngoài MySQL) đã hỗ trợ XML từ giữa những năm 2000. Điều này bao gồm các hàm để thực hiện các sửa đổi cục bộ đối với các tài liệu XML và khả năng index cũng như query bên trong các tài liệu XML, điều này cho phép các ứng dụng dùng các data model rất giống với những gì chúng sẽ làm khi dùng một document database.

PostgreSQL từ phiên bản 9.3 [8], MySQL từ phiên bản 5.7, và IBM DB2 từ phiên bản 10.5 [30] cũng có một mức độ hỗ trợ tương tự cho các tài liệu JSON. Với mức độ phổ biến của JSON cho các web API, nhiều khả năng các relational database khác cũng sẽ noi theo và thêm hỗ trợ JSON.

Về phía document database, RethinkDB hỗ trợ các phép join kiểu quan hệ (relational-like) trong query language của nó, và một số driver của MongoDB tự động phân giải các database reference (tham chiếu cơ sở dữ liệu) (về cơ bản là thực hiện một join phía client, mặc dù điều này có khả năng chậm hơn một join được thực hiện trong cơ sở dữ liệu vì nó đòi hỏi thêm các vòng đi-về qua mạng (network round-trip) và ít được tối ưu hơn).

Có vẻ như relational database và document database đang ngày càng trở nên giống nhau hơn theo thời gian, và đó là một điều tốt: các data model bổ trợ cho nhau.[^v] Nếu một cơ sở dữ liệu có khả năng xử lý dữ liệu dạng tài liệu và cũng thực hiện được các truy vấn quan hệ trên đó, thì các ứng dụng có thể dùng tổ hợp các tính năng phù hợp nhất với nhu cầu của chúng.

Một mô hình lai (hybrid) giữa relational model và document model là một hướng đi tốt cho các cơ sở dữ liệu trong tương lai.

[^v]: Codd's original description of the relational model [3] actually allowed something quite similar to JSON documents within a relational schema. He called it nonsimple domains. The idea was that a value in a row doesn't have to just be a primitive datatype like a number or a string, but it could also be a nested relation (table)—so you can have an arbitrarily nested tree structure as a value, much like the JSON or XML support that was added to SQL over 30 years later.


## Query Languages for Data (Ngôn ngữ truy vấn cho dữ liệu)

Khi relational model (mô hình quan hệ) được giới thiệu, nó kèm theo một cách mới để truy vấn dữ liệu: SQL là một declarative query language (ngôn ngữ truy vấn khai báo), trong khi IMS và CODASYL truy vấn cơ sở dữ liệu bằng imperative code (mã lệnh mệnh lệnh). Điều đó nghĩa là gì?

Nhiều ngôn ngữ lập trình thường dùng là imperative (mệnh lệnh). Ví dụ, nếu bạn có một danh sách các loài động vật, bạn có thể viết một đoạn như thế này để trả về chỉ những con cá mập (shark) trong danh sách:

```js
function getSharks() {
    var sharks = [];
    for (var i = 0; i < animals.length; i++) {
        if (animals[i].family === "Sharks") {
            sharks.push(animals[i]);
        }
    }
    return sharks;
}
```

Trong relational algebra (đại số quan hệ), thay vào đó bạn sẽ viết:

```
sharks = σ_family = "Sharks" (animals)
```

> [^v]: Mô tả gốc của Codd về relational model [1] thực ra cho phép một thứ khá giống với JSON document bên trong một relational schema. Ông gọi đó là _nonsimple domains_ (miền không đơn giản). Ý tưởng là một giá trị trong một hàng không nhất thiết chỉ là một kiểu dữ liệu nguyên thủy (primitive datatype) như một con số hay một chuỗi, mà cũng có thể là một quan hệ lồng nhau (nested relation, tức một bảng) — vì vậy bạn có thể có một cấu trúc cây lồng nhau tùy ý làm giá trị, rất giống với sự hỗ trợ JSON hay XML đã được thêm vào SQL hơn 30 năm sau đó.

trong đó σ (chữ cái Hy Lạp sigma) là toán tử lựa chọn (selection operator), trả về chỉ những con vật khớp với điều kiện family = "Sharks".

Khi SQL được định nghĩa, nó tuân theo cấu trúc của relational algebra khá sát:

```sql
SELECT * FROM animals WHERE family = 'Sharks';
```

Một ngôn ngữ imperative bảo máy tính thực hiện một số thao tác theo một trật tự nhất định. Bạn có thể hình dung việc đi qua đoạn mã từng dòng một, đánh giá các điều kiện, cập nhật các biến, và quyết định liệu có lặp lại vòng lặp thêm một lần nữa hay không.

Trong một declarative query language (ngôn ngữ truy vấn khai báo), như SQL hay relational algebra, bạn chỉ cần đặc tả mẫu (pattern) của dữ liệu bạn muốn — kết quả phải đáp ứng những điều kiện gì, và bạn muốn dữ liệu được biến đổi như thế nào (ví dụ: sắp xếp, gom nhóm, và tổng hợp) — chứ không phải cách để đạt được mục tiêu đó. Việc quyết định dùng index nào và phương pháp join nào, cũng như thứ tự thực thi các phần khác nhau của truy vấn, là tùy thuộc vào query optimizer (bộ tối ưu hóa truy vấn) của hệ thống cơ sở dữ liệu.

Một declarative query language hấp dẫn vì nó thường ngắn gọn hơn và dễ làm việc cùng hơn so với một API imperative. Nhưng quan trọng hơn, nó cũng che giấu các chi tiết triển khai (implementation details) của database engine (động cơ cơ sở dữ liệu), điều này giúp hệ thống cơ sở dữ liệu có thể đưa vào những cải tiến hiệu năng mà không đòi hỏi bất kỳ thay đổi nào đối với các truy vấn.

Ví dụ, trong đoạn mã imperative được trình bày ở đầu phần này, danh sách các con vật xuất hiện theo một trật tự cụ thể. Nếu cơ sở dữ liệu muốn thu hồi không gian đĩa không sử dụng ở hậu trường, nó có thể cần phải di chuyển các bản ghi (record) xung quanh, làm thay đổi trật tự các con vật xuất hiện. Liệu cơ sở dữ liệu có thể làm điều đó một cách an toàn, mà không làm hỏng các truy vấn không? Ví dụ SQL không đảm bảo bất kỳ thứ tự cụ thể nào, và vì vậy nó không bận tâm nếu thứ tự thay đổi. Nhưng nếu truy vấn được viết dưới dạng imperative code, cơ sở dữ liệu không bao giờ có thể chắc chắn được liệu đoạn mã có đang dựa vào thứ tự đó hay không. Việc SQL bị hạn chế hơn về mặt chức năng cho cơ sở dữ liệu nhiều dư địa hơn để tự động tối ưu hóa.

Cuối cùng, các ngôn ngữ declarative thường thuận lợi cho việc thực thi song song (parallel execution). Ngày nay, các CPU đang trở nên nhanh hơn bằng cách bổ sung thêm nhiều lõi (core), chứ không phải bằng cách chạy ở tốc độ xung nhịp (clock speed) cao hơn đáng kể so với trước [31]. Imperative code rất khó song song hóa trên nhiều lõi và nhiều máy, bởi vì nó đặc tả các chỉ thị phải được thực hiện theo một trật tự cụ thể. Các ngôn ngữ declarative có cơ hội tốt hơn để trở nên nhanh hơn trong thực thi song song bởi vì chúng chỉ đặc tả mẫu của các kết quả, chứ không phải thuật toán được dùng để xác định các kết quả. Cơ sở dữ liệu được tự do sử dụng một triển khai song song của ngôn ngữ truy vấn, nếu phù hợp [32].

### Declarative Queries on the Web (Truy vấn khai báo trên Web)

Các lợi thế của declarative query language không chỉ giới hạn ở các cơ sở dữ liệu. Để minh họa điểm này, hãy so sánh các cách tiếp cận declarative và imperative trong một môi trường hoàn toàn khác: một trình duyệt web (web browser).

Giả sử bạn có một trang web về các loài động vật trong đại dương. Người dùng hiện đang xem trang về cá mập, vì vậy bạn đánh dấu mục điều hướng (navigation item) "Sharks" là đang được chọn (currently selected), như thế này:

```html
<ul>
    <li class="selected">
        <p>Sharks</p>
        <ul>
            <li>Great White Shark</li>
            <li>Tiger Shark</li>
            <li>Hammerhead Shark</li>
        </ul>
    </li>
    <li>
        <p>Whales</p>
        <ul>
            <li>Blue Whale</li>
            <li>Humpback Whale</li>
            <li>Fin Whale</li>
        </ul>
    </li>
</ul>
```

Mục được chọn được đánh dấu bằng CSS class (lớp CSS) `"selected"`. `<p>Sharks</p>` là tiêu đề của trang hiện đang được chọn.

Bây giờ giả sử bạn muốn tiêu đề của trang hiện đang được chọn có nền màu xanh dương (blue background), để nó được làm nổi bật về mặt thị giác. Điều này thật dễ dàng, khi dùng CSS:

```css
li.selected > p {
    background-color: blue;
}
```

Ở đây, CSS selector (bộ chọn CSS) `li.selected > p` khai báo mẫu của các phần tử mà chúng ta muốn áp dụng kiểu màu xanh dương vào: cụ thể là tất cả các phần tử `<p>` mà phần tử cha trực tiếp (direct parent) của chúng là một phần tử `<li>` có CSS class là `selected`. Phần tử `<p>Sharks</p>` trong ví dụ khớp với mẫu này, nhưng `<p>Whales</p>` thì không khớp bởi vì phần tử cha `<li>` của nó thiếu `class="selected"`.

Nếu bạn dùng XSL thay vì CSS, bạn có thể làm một điều gì đó tương tự:

```xml
<xsl:template match="li[@class='selected']/p">
    <fo:block background-color="blue">
        <xsl:apply-templates/>
    </fo:block>
</xsl:template>
```

Ở đây, biểu thức XPath `li[@class='selected']/p` tương đương với CSS selector `li.selected > p` trong ví dụ trước. Điểm chung của CSS và XSL là cả hai đều là các ngôn ngữ declarative dùng để đặc tả việc tạo kiểu (styling) cho một tài liệu.

Hãy hình dung cuộc sống sẽ ra sao nếu bạn phải dùng một cách tiếp cận imperative. Trong JavaScript, khi dùng Document Object Model (DOM) API cốt lõi, kết quả có thể trông giống thế này:

```js
var liElements = document.getElementsByTagName("li");
for (var i = 0; i < liElements.length; i++) {
    if (liElements[i].className === "selected") {
        var children = liElements[i].childNodes;
        for (var j = 0; j < children.length; j++) {
            var child = children[j];
            if (child.nodeType === Node.ELEMENT_NODE && child.tagName === "P") {
                child.setAttribute("style", "background-color: blue");
            }
        }
    }
}
```

Đoạn JavaScript này thiết lập một cách imperative cho phần tử `<p>Sharks</p>` có một nền màu xanh dương, nhưng đoạn mã thật tệ. Nó không chỉ dài hơn và khó hiểu hơn nhiều so với các bản tương đương bằng CSS và XSL, mà còn có một số vấn đề nghiêm trọng:

- Nếu class `selected` bị gỡ bỏ (ví dụ, vì người dùng nhấp vào một trang khác), màu xanh dương sẽ không được gỡ bỏ, ngay cả khi đoạn mã được chạy lại — và do đó mục này sẽ vẫn được làm nổi bật cho đến khi toàn bộ trang được nạp lại (reload). Với CSS, trình duyệt tự động phát hiện khi quy tắc `li.selected > p` không còn áp dụng nữa và gỡ bỏ nền màu xanh dương ngay khi class `selected` bị gỡ bỏ.
- Nếu bạn muốn tận dụng một API mới, chẳng hạn `document.getElementsByClassName("selected")` hay thậm chí `document.evaluate()` — những thứ có thể cải thiện hiệu năng — bạn phải viết lại đoạn mã. Mặt khác, các nhà cung cấp trình duyệt (browser vendor) có thể cải thiện hiệu năng của CSS và XPath mà không phá vỡ tính tương thích (compatibility).

Trong một trình duyệt web, việc dùng kiểu tạo dáng CSS declarative thì tốt hơn nhiều so với việc thao tác các kiểu một cách imperative trong JavaScript. Tương tự như vậy, trong các cơ sở dữ liệu, các declarative query language như SQL hóa ra tốt hơn nhiều so với các imperative query API (API truy vấn mệnh lệnh).[^vi]


### MapReduce Querying (Truy vấn bằng MapReduce)

MapReduce là một mô hình lập trình (programming model) để xử lý lượng lớn dữ liệu theo lô (in bulk) trên nhiều máy tính, được phổ biến bởi Google [33]. Một dạng giới hạn của MapReduce được hỗ trợ bởi một số kho dữ liệu NoSQL, bao gồm MongoDB và CouchDB, như một cơ chế để thực hiện các truy vấn chỉ-đọc (read-only) trên nhiều document.

MapReduce nói chung được mô tả chi tiết hơn ở Chương 10. Bây giờ, chúng ta sẽ chỉ thảo luận ngắn gọn về cách MongoDB sử dụng mô hình này.

MapReduce không phải là một declarative query language (ngôn ngữ truy vấn khai báo), cũng không phải là một imperative query API (API truy vấn mệnh lệnh) hoàn toàn, mà nằm đâu đó ở giữa: logic của truy vấn được biểu diễn bằng các đoạn mã (snippets of code), các đoạn mã này được khung xử lý (processing framework) gọi đi gọi lại nhiều lần. Nó dựa trên các hàm map (còn được gọi là collect) và reduce (còn được gọi là fold hoặc inject) vốn tồn tại trong nhiều ngôn ngữ lập trình hàm (functional programming languages).

Để cho một ví dụ, hãy tưởng tượng bạn là một nhà sinh vật học biển (marine biologist), và bạn thêm một bản ghi quan sát (observation record) vào cơ sở dữ liệu của mình mỗi lần bạn nhìn thấy động vật ngoài đại dương. Bây giờ bạn muốn tạo ra một báo cáo cho biết bạn đã nhìn thấy bao nhiêu con cá mập mỗi tháng.

Trong PostgreSQL bạn có thể biểu diễn truy vấn đó như sau:

```sql
SELECT date_trunc('month', observation_timestamp) AS observation_month,
sum(num_animals) AS total_animals
FROM observations
WHERE family = 'Sharks'
GROUP BY observation_month;
```

Hàm `date_trunc('month', timestamp)` xác định tháng theo lịch (calendar month) chứa `timestamp`, và trả về một `timestamp` khác đại diện cho thời điểm bắt đầu của tháng đó. Nói cách khác, nó làm tròn một `timestamp` xuống tháng gần nhất.

Truy vấn này trước tiên lọc các observation để chỉ hiển thị các loài thuộc họ (family) Sharks, sau đó nhóm các observation theo tháng theo lịch mà chúng đã xảy ra, và cuối cùng cộng tổng số động vật được nhìn thấy trong tất cả các observation của tháng đó.

Điều tương tự có thể được biểu diễn bằng tính năng MapReduce của MongoDB như sau:

```javascript
db.observations.mapReduce(
function map() {
var year = this.observationTimestamp.getFullYear();
var month = this.observationTimestamp.getMonth() + 1;
emit(year + "-" + month, this.numAnimals);
},
function reduce(key, values) {
return Array.sum(values);
},
{
query: { family: "Sharks" },
out: "monthlySharkReport"
}
);
```

Bộ lọc để chỉ xét đến các loài cá mập có thể được chỉ định theo cách khai báo (declaratively) (đây là một phần mở rộng dành riêng cho MongoDB đối với MapReduce).

Hàm JavaScript `map` được gọi một lần cho mỗi document khớp với `query`, với `this` được đặt thành đối tượng document.

Hàm `map` phát ra (emit) một key (một chuỗi gồm năm và tháng, chẳng hạn như `"2013-12"` hoặc `"2014-1"`) và một value (số động vật trong observation đó).

Các cặp key-value được phát ra bởi `map` được nhóm theo key. Đối với tất cả các cặp key-value có cùng một key (tức là cùng một tháng và năm), hàm `reduce` được gọi một lần.

Hàm `reduce` cộng tổng số động vật từ tất cả các observation trong một tháng cụ thể.

Kết quả đầu ra cuối cùng được ghi vào collection `monthlySharkReport`.

Ví dụ, giả sử collection `observations` chứa hai document này:

```javascript
{
observationTimestamp: Date.parse("Mon, 25 Dec 1995 12:34:56 GMT"),
family:
"Sharks",
species:
"Carcharodon carcharias",
numAnimals: 3
}
{
observationTimestamp: Date.parse("Tue, 12 Dec 1995 16:17:18 GMT"),
family:
"Sharks",
species:
"Carcharias taurus",
numAnimals: 4
}
```

Hàm `map` sẽ được gọi một lần cho mỗi document, dẫn đến `emit("1995-12", 3)` và `emit("1995-12", 4)`. Sau đó, hàm `reduce` sẽ được gọi với `reduce("1995-12", [3, 4])`, trả về `7`.

Các hàm `map` và `reduce` bị hạn chế phần nào trong những gì chúng được phép làm. Chúng phải là các hàm thuần túy (pure functions), nghĩa là chúng chỉ sử dụng dữ liệu được truyền vào làm đầu vào, chúng không thể thực hiện thêm các truy vấn cơ sở dữ liệu, và chúng không được có bất kỳ tác dụng phụ (side effects) nào. Những hạn chế này cho phép cơ sở dữ liệu chạy các hàm ở bất cứ đâu, theo bất kỳ thứ tự nào, và chạy lại chúng khi xảy ra lỗi. Tuy nhiên, dù vậy chúng vẫn rất mạnh mẽ: chúng có thể phân tích chuỗi (parse strings), gọi các hàm thư viện (library functions), thực hiện các phép tính, và hơn thế nữa.

MapReduce là một mô hình lập trình khá cấp thấp (low-level) dành cho việc thực thi phân tán (distributed execution) trên một cụm (cluster) các máy tính. Các ngôn ngữ truy vấn cấp cao hơn (higher-level) như SQL có thể được triển khai dưới dạng một pipeline (đường ống) gồm các phép toán MapReduce (xem Chương 10), nhưng cũng có nhiều triển khai phân tán của SQL không dùng MapReduce. Lưu ý rằng không có gì trong SQL ràng buộc nó phải chạy trên một máy đơn lẻ, và MapReduce không độc quyền việc thực thi truy vấn phân tán.

Khả năng sử dụng mã JavaScript ngay giữa một truy vấn là một tính năng tuyệt vời cho các truy vấn nâng cao, nhưng nó không bị giới hạn ở MapReduce — một số cơ sở dữ liệu SQL cũng có thể được mở rộng bằng các hàm JavaScript [34].

Một vấn đề về khả năng sử dụng (usability) của MapReduce là bạn phải viết hai hàm JavaScript được phối hợp cẩn thận với nhau, điều này thường khó hơn so với viết một truy vấn đơn lẻ. Hơn nữa, một declarative query language mang lại nhiều cơ hội hơn để một trình tối ưu hóa truy vấn (query optimizer) cải thiện hiệu năng của truy vấn. Vì những lý do này, MongoDB 2.2 đã bổ sung hỗ trợ cho một declarative query language gọi là aggregation pipeline (đường ống tổng hợp) [9]. Trong ngôn ngữ này, cùng truy vấn đếm cá mập đó trông như thế này:

```javascript
db.observations.aggregate([
{ $match: { family: "Sharks" } },
{ $group: {
_id: {
year: { $year: "$observationTimestamp" },
month: { $month: "$observationTimestamp" }
},
totalAnimals: { $sum: "$numAnimals" }
} }
]);
```

Ngôn ngữ aggregation pipeline có khả năng biểu đạt (expressiveness) tương tự như một tập con của SQL, nhưng nó sử dụng cú pháp dựa trên JSON thay vì cú pháp kiểu câu-tiếng-Anh của SQL; sự khác biệt có lẽ chỉ là vấn đề sở thích. Bài học rút ra từ câu chuyện này là một hệ thống NoSQL có thể vô tình thấy mình đang phát minh lại SQL, dù là dưới một lớp ngụy trang.

[^vi]: IMS và CODASYL đều sử dụng các imperative query API (API truy vấn mệnh lệnh). Các ứng dụng thường dùng mã COBOL để duyệt qua các bản ghi trong cơ sở dữ liệu, từng bản ghi một [2, 16].


## Graph-Like Data Models (Các mô hình dữ liệu dạng đồ thị)

Trước đó chúng ta đã thấy rằng các quan hệ many-to-many (nhiều-nhiều) là một đặc điểm quan trọng để phân biệt giữa các mô hình dữ liệu khác nhau. Nếu ứng dụng của bạn chủ yếu có các quan hệ one-to-many (một-nhiều) (dữ liệu cấu trúc dạng cây) hoặc không có quan hệ nào giữa các bản ghi, thì document model (mô hình tài liệu) là phù hợp.

Nhưng điều gì sẽ xảy ra nếu các quan hệ many-to-many rất phổ biến trong dữ liệu của bạn? Relational model (mô hình quan hệ) có thể xử lý những trường hợp đơn giản của các quan hệ many-to-many, nhưng khi các kết nối bên trong dữ liệu của bạn trở nên phức tạp hơn, việc bắt đầu mô hình hóa dữ liệu của bạn dưới dạng một graph (đồ thị) trở nên tự nhiên hơn.

Một graph (đồ thị) bao gồm hai loại đối tượng: vertices (đỉnh, còn được gọi là nodes — nút, hoặc entities — thực thể) và edges (cạnh, còn được gọi là relationships — quan hệ, hoặc arcs — cung). Nhiều loại dữ liệu có thể được mô hình hóa dưới dạng một graph. Các ví dụ điển hình bao gồm:

Social graphs (Đồ thị mạng xã hội)
Các vertex là người, và các edge cho biết những người nào quen biết nhau.

The web graph (Đồ thị web)
Các vertex là các trang web, và các edge cho biết các liên kết HTML đến các trang khác.

Road or rail networks (Mạng lưới đường bộ hoặc đường sắt)
Các vertex là các nút giao thông, và các edge biểu diễn các con đường hoặc tuyến đường sắt giữa chúng.

Các thuật toán nổi tiếng có thể hoạt động trên những graph này: ví dụ, các hệ thống dẫn đường ô tô tìm kiếm đường đi ngắn nhất giữa hai điểm trong một mạng lưới đường bộ, và PageRank có thể được sử dụng trên web graph để xác định mức độ phổ biến của một trang web và do đó là thứ hạng của nó trong kết quả tìm kiếm.

Trong các ví dụ vừa đưa ra, tất cả các vertex trong một graph đều biểu diễn cùng một loại sự vật (lần lượt là người, trang web, hoặc nút giao thông). Tuy nhiên, các graph không bị giới hạn ở loại dữ liệu đồng nhất (homogeneous) như vậy: một cách sử dụng graph mạnh mẽ không kém là cung cấp một cách nhất quán để lưu trữ các loại đối tượng hoàn toàn khác nhau trong một datastore (kho dữ liệu) duy nhất. Ví dụ, Facebook duy trì một graph duy nhất với nhiều loại vertex và edge khác nhau: các vertex biểu diễn người, địa điểm, sự kiện, lượt check-in, và bình luận do người dùng tạo ra; các edge cho biết những người nào là bạn bè của nhau, lượt check-in nào diễn ra ở địa điểm nào, ai bình luận vào bài đăng nào, ai tham dự sự kiện nào, v.v. [35].

Trong phần này, chúng ta sẽ sử dụng ví dụ được hiển thị trong Hình 2-5. Nó có thể được lấy từ một mạng xã hội hoặc một cơ sở dữ liệu phả hệ (genealogical database): nó cho thấy hai người, Lucy đến từ Idaho và Alain đến từ Beaune, Pháp. Họ đã kết hôn và đang sống ở London.

_(Hình 2-5: Ví dụ về dữ liệu có cấu trúc dạng graph; các hộp biểu diễn các vertex, các mũi tên biểu diễn các edge.)_

**Hình 2-5. Ví dụ về dữ liệu có cấu trúc dạng graph (các hộp biểu diễn các vertex, các mũi tên biểu diễn các edge).**

Có một số cách khác nhau nhưng có liên quan với nhau để cấu trúc và truy vấn dữ liệu trong các graph. Trong phần này, chúng ta sẽ thảo luận về property graph model (mô hình đồ thị thuộc tính) (được triển khai bởi Neo4j, Titan, và InfiniteGraph) và triple-store model (mô hình kho bộ ba) (được triển khai bởi Datomic, AllegroGraph, và các hệ khác). Chúng ta sẽ xem xét ba ngôn ngữ truy vấn declarative (khai báo) dành cho các graph: Cypher, SPARQL, và Datalog. Bên cạnh những ngôn ngữ này, cũng có các ngôn ngữ truy vấn graph imperative (mệnh lệnh) như Gremlin [36] và các framework xử lý graph như Pregel (xem Chương 10).

### Property Graphs (Đồ thị thuộc tính)

Trong property graph model (mô hình đồ thị thuộc tính), mỗi vertex bao gồm:

- Một định danh duy nhất (unique identifier)
- Một tập hợp các edge đi ra (outgoing edges)
- Một tập hợp các edge đi vào (incoming edges)
- Một bộ sưu tập các properties (thuộc tính) (các cặp key-value — khóa-giá trị)

Mỗi edge bao gồm:

- Một định danh duy nhất (unique identifier)
- Vertex mà tại đó edge bắt đầu (the tail vertex — đỉnh đuôi)
- Vertex mà tại đó edge kết thúc (the head vertex — đỉnh đầu)
- Một label (nhãn) để mô tả loại quan hệ giữa hai vertex
- Một bộ sưu tập các properties (thuộc tính) (các cặp key-value — khóa-giá trị)

Bạn có thể hình dung một graph store (kho graph) như là gồm hai bảng quan hệ, một bảng cho các vertex và một bảng cho các edge, như được hiển thị trong Ví dụ 2-2 (schema này sử dụng kiểu dữ liệu json của PostgreSQL để lưu trữ các properties của mỗi vertex hoặc edge). Head vertex và tail vertex được lưu trữ cho mỗi edge; nếu bạn muốn tập hợp các edge đi vào hoặc đi ra của một vertex, bạn có thể truy vấn bảng edges theo `head_vertex` hoặc `tail_vertex` tương ứng.

**Ví dụ 2-2. Biểu diễn một property graph bằng một relational schema (lược đồ quan hệ)**

```
CREATE TABLE vertices (
    vertex_id   integer PRIMARY KEY,
    properties  json
);

CREATE TABLE edges (
    edge_id     integer PRIMARY KEY,
    tail_vertex integer REFERENCES vertices (vertex_id),
    head_vertex integer REFERENCES vertices (vertex_id),
    label       text,
    properties  json
);

CREATE INDEX edges_tails ON edges (tail_vertex);
CREATE INDEX edges_heads ON edges (head_vertex);
```

Một số khía cạnh quan trọng của mô hình này là:

1. Bất kỳ vertex nào cũng có thể có một edge kết nối nó với bất kỳ vertex nào khác. Không có schema nào hạn chế những loại sự vật nào có thể hoặc không thể được liên kết với nhau.
2. Cho trước bất kỳ vertex nào, bạn có thể tìm một cách hiệu quả cả các edge đi vào lẫn các edge đi ra của nó, và do đó duyệt graph (traverse the graph) — tức là đi theo một đường đi qua một chuỗi các vertex — theo cả hướng tiến lẫn hướng lùi. (Đó là lý do vì sao Ví dụ 2-2 có các index trên cả hai cột `tail_vertex` và `head_vertex`.)
3. Bằng cách sử dụng các label khác nhau cho các loại quan hệ khác nhau, bạn có thể lưu trữ nhiều loại thông tin khác nhau trong một graph duy nhất, mà vẫn duy trì được một mô hình dữ liệu gọn gàng.

Những đặc điểm đó mang lại cho các graph một mức độ linh hoạt rất lớn trong việc mô hình hóa dữ liệu, như được minh họa trong Hình 2-5. Hình này cho thấy một vài thứ sẽ khó biểu diễn trong một relational schema truyền thống, chẳng hạn như các loại cấu trúc vùng miền khác nhau ở các quốc gia khác nhau (Pháp có các départements — tỉnh và các régions — vùng, trong khi Mỹ có các counties — quận/hạt và states — bang), những điều kỳ quặc của lịch sử như một quốc gia nằm bên trong một quốc gia (tạm thời bỏ qua những phức tạp về các nhà nước có chủ quyền và các quốc gia), và mức độ chi tiết khác nhau của dữ liệu (nơi cư trú hiện tại của Lucy được chỉ định ở cấp thành phố, trong khi nơi sinh của cô ấy chỉ được chỉ định ở cấp bang).

Bạn có thể hình dung việc mở rộng graph để bao gồm thêm nhiều sự kiện khác về Lucy và Alain, hoặc về những người khác. Chẳng hạn, bạn có thể sử dụng nó để chỉ ra bất kỳ dị ứng thực phẩm nào mà họ mắc phải (bằng cách đưa vào một vertex cho mỗi chất gây dị ứng, và một edge giữa một người và một chất gây dị ứng để chỉ ra một sự dị ứng), và liên kết các chất gây dị ứng với một tập hợp các vertex cho biết những thực phẩm nào chứa những chất nào. Sau đó bạn có thể viết một truy vấn để tìm ra món gì là an toàn cho mỗi người ăn. Các graph rất tốt cho khả năng tiến hóa (evolvability): khi bạn thêm các tính năng vào ứng dụng của mình, một graph có thể dễ dàng được mở rộng để thích ứng với những thay đổi trong các cấu trúc dữ liệu của ứng dụng.

### The Cypher Query Language (Ngôn ngữ truy vấn Cypher)

Cypher là một ngôn ngữ truy vấn declarative (khai báo) dành cho các property graph, được tạo ra cho cơ sở dữ liệu graph Neo4j [37]. (Nó được đặt tên theo một nhân vật trong bộ phim The Matrix và không liên quan đến các cipher trong mật mã học [38].)

Ví dụ 2-3 cho thấy truy vấn Cypher để chèn phần bên trái của Hình 2-5 vào một cơ sở dữ liệu graph. Phần còn lại của graph có thể được thêm vào một cách tương tự và được bỏ qua để dễ đọc. Mỗi vertex được đặt một tên ký hiệu như `USA` hoặc `Idaho`, và các phần khác của truy vấn có thể sử dụng những tên đó để tạo các edge giữa các vertex, sử dụng một ký pháp mũi tên: `(Idaho) -[:WITHIN]-> (USA)` tạo ra một edge được gắn nhãn `WITHIN`, với `Idaho` là tail node (nút đuôi) và `USA` là head node (nút đầu).

**Ví dụ 2-3. Một tập con của dữ liệu trong Hình 2-5, được biểu diễn dưới dạng một truy vấn Cypher**

```
CREATE
  (NAmerica:Location {name:'North America', type:'continent'}),
  (USA:Location      {name:'United States', type:'country'  }),
  (Idaho:Location    {name:'Idaho',         type:'state'     }),
  (Lucy:Person       {name:'Lucy' }),
  (Idaho) -[:WITHIN]-> (USA) -[:WITHIN]-> (NAmerica),
  (Lucy) -[:BORN_IN]-> (Idaho)
```

Khi tất cả các vertex và edge của Hình 2-5 được thêm vào cơ sở dữ liệu, chúng ta có thể bắt đầu đặt ra những câu hỏi thú vị: ví dụ, tìm tên của tất cả những người đã di cư từ Hoa Kỳ sang châu Âu. Nói chính xác hơn, ở đây chúng ta muốn tìm tất cả các vertex có một edge `BORN_IN` đến một địa điểm nằm bên trong nước Mỹ, và cũng có một edge `LIVING_IN` đến một địa điểm nằm bên trong châu Âu, và trả về property `name` của mỗi vertex trong số đó.

Ví dụ 2-4 cho thấy cách biểu diễn truy vấn đó trong Cypher. Cùng một ký pháp mũi tên được sử dụng trong một mệnh đề `MATCH` để tìm các mẫu (pattern) trong graph: `(person) -[:BORN_IN]-> ()` khớp với bất kỳ hai vertex nào có liên hệ với nhau bằng một edge được gắn nhãn `BORN_IN`. Tail vertex của edge đó được gán (bound) cho biến `person`, và head vertex được để không đặt tên.

**Ví dụ 2-4. Truy vấn Cypher để tìm những người đã di cư từ Mỹ sang châu Âu**

```
MATCH
  (person) -[:BORN_IN]->  () -[:WITHIN*0..]-> (us:Location {name:'United States'}),
  (person) -[:LIVES_IN]-> () -[:WITHIN*0..]-> (eu:Location {name:'Europe'})
RETURN person.name
```

Truy vấn này có thể được đọc như sau:

Tìm bất kỳ vertex nào (gọi nó là `person`) thỏa mãn cả hai điều kiện sau đây:

1. `person` có một edge `BORN_IN` đi ra đến một vertex nào đó. Từ vertex đó, bạn có thể đi theo một chuỗi các edge `WITHIN` đi ra cho đến khi cuối cùng bạn đạt tới một vertex thuộc loại `Location`, có property `name` bằng "United States".
2. Cùng vertex `person` đó cũng có một edge `LIVES_IN` đi ra. Đi theo edge đó, và sau đó một chuỗi các edge `WITHIN` đi ra, cuối cùng bạn đạt tới một vertex thuộc loại `Location`, có property `name` bằng "Europe".

Với mỗi vertex `person` như vậy, trả về property `name`.

Có một số cách khả dĩ để thực thi truy vấn này. Mô tả được đưa ra ở đây gợi ý rằng bạn bắt đầu bằng cách quét tất cả những người trong cơ sở dữ liệu, xem xét nơi sinh và nơi cư trú của mỗi người, và chỉ trả về những người thỏa mãn các tiêu chí. Nhưng một cách tương đương, bạn có thể bắt đầu với hai vertex `Location` và làm việc theo hướng ngược lại. Nếu có một index trên property `name`, bạn có thể tìm một cách hiệu quả hai vertex biểu diễn nước Mỹ và châu Âu. Sau đó bạn có thể tiến hành tìm tất cả các địa điểm (các bang, các vùng, các thành phố, v.v.) ở Mỹ và châu Âu tương ứng bằng cách đi theo tất cả các edge `WITHIN` đi vào. Cuối cùng, bạn có thể tìm những người có thể được tìm thấy thông qua một edge `BORN_IN` hoặc `LIVES_IN` đi vào tại một trong các vertex địa điểm.

Như là điển hình đối với một ngôn ngữ truy vấn declarative, bạn không cần phải chỉ định những chi tiết thực thi như vậy khi viết truy vấn: query optimizer (bộ tối ưu hóa truy vấn) tự động chọn chiến lược được dự đoán là hiệu quả nhất, để bạn có thể tiếp tục viết phần còn lại của ứng dụng của mình.


### Graph Queries in SQL (Truy vấn dạng graph trong SQL)

Ví dụ 2-2 đã gợi ý rằng dữ liệu graph có thể được biểu diễn trong một relational database (cơ sở dữ liệu quan hệ). Nhưng nếu chúng ta đưa dữ liệu graph vào một cấu trúc relational, liệu chúng ta có thể truy vấn nó bằng SQL hay không?

Câu trả lời là có, nhưng kèm theo một chút khó khăn. Trong một relational database, bạn thường biết trước những phép join nào mình cần trong truy vấn. Trong một truy vấn graph, bạn có thể cần đi qua (traverse) một số lượng edge biến thiên (variable number of edges) trước khi tìm thấy vertex mà bạn đang tìm — tức là, số lượng join không cố định trước (not fixed in advance).

Trong ví dụ của chúng ta, điều đó xảy ra ở quy tắc `() -[:WITHIN*0..]-> ()` trong truy vấn Cypher. Một edge `LIVES_IN` của một người có thể trỏ tới bất kỳ loại địa điểm nào: một con phố (street), một thành phố (city), một quận/huyện (district), một vùng (region), một bang (state), v.v. Một thành phố có thể nằm `WITHIN` (bên trong) một vùng, một vùng `WITHIN` một bang, một bang `WITHIN` một quốc gia, v.v. Edge `LIVES_IN` có thể trỏ trực tiếp tới chính vertex địa điểm mà bạn đang tìm, hoặc nó có thể cách vài cấp trong hệ thống phân cấp (location hierarchy) địa điểm.

Trong Cypher, `:WITHIN*0..` diễn đạt sự thật đó một cách hết sức cô đọng: nó có nghĩa là "đi theo một edge `WITHIN`, không lần nào hoặc nhiều lần (zero or more times)." Nó giống như toán tử `*` trong một regular expression (biểu thức chính quy).

Kể từ SQL:1999, ý tưởng về các đường đi (traversal path) có độ dài biến thiên (variable-length) trong một truy vấn có thể được diễn đạt bằng một thứ gọi là recursive common table expressions (biểu thức bảng chung đệ quy) (cú pháp `WITH RECURSIVE`). Ví dụ 2-5 cho thấy cùng một truy vấn — tìm tên của những người đã di cư (emigrated) từ Mỹ sang châu Âu — được diễn đạt trong SQL bằng kỹ thuật này (được hỗ trợ trong PostgreSQL, IBM DB2, Oracle, và SQL Server). Tuy nhiên, cú pháp rất vụng về (clumsy) khi so sánh với Cypher.

**Ví dụ 2-5. Cùng một truy vấn như Ví dụ 2-4, được diễn đạt trong SQL bằng recursive common table expressions**

```sql
WITH RECURSIVE
  -- in_usa is the set of vertex IDs of all locations within the United States
  in_usa(vertex_id) AS (
      SELECT vertex_id FROM vertices WHERE properties->>'name' = 'United States'
    UNION
      SELECT edges.tail_vertex FROM edges
        JOIN in_usa ON edges.head_vertex = in_usa.vertex_id
        WHERE edges.label = 'within'
  ),

  -- in_europe is the set of vertex IDs of all locations within Europe
  in_europe(vertex_id) AS (
      SELECT vertex_id FROM vertices WHERE properties->>'name' = 'Europe'
    UNION
      SELECT edges.tail_vertex FROM edges
        JOIN in_europe ON edges.head_vertex = in_europe.vertex_id
        WHERE edges.label = 'within'
  ),

  -- born_in_usa is the set of vertex IDs of all people born in the US
  born_in_usa(vertex_id) AS (
    SELECT edges.tail_vertex FROM edges
      JOIN in_usa ON edges.head_vertex = in_usa.vertex_id
      WHERE edges.label = 'born_in'
  ),

  -- lives_in_europe is the set of vertex IDs of all people living in Europe
  lives_in_europe(vertex_id) AS (
    SELECT edges.tail_vertex FROM edges
      JOIN in_europe ON edges.head_vertex = in_europe.vertex_id
      WHERE edges.label = 'lives_in'
  )

SELECT vertices.properties->>'name'
FROM vertices
-- join to find those people who were both born in the US *and* live in Europe
JOIN born_in_usa     ON vertices.vertex_id = born_in_usa.vertex_id
JOIN lives_in_europe ON vertices.vertex_id = lives_in_europe.vertex_id;
```

Đầu tiên, tìm vertex có thuộc tính (property) `name` mang giá trị `"United States"`, và đặt nó làm phần tử đầu tiên của tập hợp các vertex `in_usa`.

Đi theo tất cả các edge `within` đi vào (incoming) từ các vertex trong tập hợp `in_usa`, và thêm chúng vào cùng tập hợp đó, cho đến khi tất cả các edge `within` đi vào đã được duyệt qua.

Làm điều tương tự, bắt đầu từ vertex có thuộc tính `name` mang giá trị `"Europe"`, và dựng nên tập hợp các vertex `in_europe`.

Với mỗi vertex trong tập hợp `in_usa`, đi theo các edge `born_in` đi vào để tìm những người đã sinh ra ở một nơi nào đó bên trong nước Mỹ.

Tương tự, với mỗi vertex trong tập hợp `in_europe`, đi theo các edge `lives_in` đi vào để tìm những người đang sống ở châu Âu.

Cuối cùng, lấy giao (intersect) của tập hợp những người sinh ra ở Mỹ với tập hợp những người đang sống ở châu Âu, bằng cách join chúng lại với nhau.

Nếu cùng một truy vấn có thể được viết trong 4 dòng ở một ngôn ngữ truy vấn (query language) nhưng lại đòi hỏi tới 29 dòng ở một ngôn ngữ khác, thì điều đó chỉ cho thấy rằng các data model (mô hình dữ liệu) khác nhau được thiết kế để thỏa mãn các trường hợp sử dụng (use case) khác nhau. Việc chọn một data model phù hợp với ứng dụng của bạn là điều quan trọng.


### Triple-Stores and SPARQL (Triple-store và SPARQL)

Mô hình triple-store (kho lưu trữ bộ ba) gần như tương đương với mô hình property graph, chỉ dùng những từ ngữ khác nhau để mô tả cùng những ý tưởng giống nhau. Tuy vậy nó vẫn đáng để bàn tới, bởi vì có nhiều công cụ và ngôn ngữ dành cho triple-store có thể là những bổ sung giá trị cho bộ công cụ của bạn khi xây dựng ứng dụng.

Trong một triple-store, mọi thông tin được lưu trữ dưới dạng các phát biểu (statement) ba phần rất đơn giản: (subject, predicate, object) (chủ ngữ, vị ngữ, tân ngữ). Ví dụ, trong triple (bộ ba) (Jim, likes, bananas), Jim là subject (chủ ngữ), likes là predicate (vị ngữ — động từ), và bananas là object (tân ngữ).

Subject của một triple tương đương với một vertex (đỉnh) trong một graph. Object là một trong hai thứ:

1. Một giá trị thuộc kiểu dữ liệu nguyên thủy (primitive datatype), chẳng hạn như một chuỗi (string) hoặc một số. Trong trường hợp đó, predicate và object của triple tương đương với key (khóa) và value (giá trị) của một property (thuộc tính) trên subject vertex. Ví dụ, (lucy, age, 33) giống như một vertex lucy với các property {"age":33}.
2. Một vertex khác trong graph. Trong trường hợp đó, predicate là một edge (cạnh) trong graph, subject là tail vertex (đỉnh đuôi), và object là head vertex (đỉnh đầu). Ví dụ, trong (lucy, marriedTo, alain) thì subject và object là lucy và alain đều là các vertex, và predicate marriedTo là label (nhãn) của edge nối chúng lại với nhau.

Ví dụ 2-6 cho thấy cùng dữ liệu như trong Ví dụ 2-3, được viết dưới dạng các triple trong một định dạng gọi là Turtle, một tập con (subset) của Notation3 (N3) [39].

_Ví dụ 2-6. Một tập con của dữ liệu trong Hình 2-5, được biểu diễn dưới dạng các triple Turtle_

```
@prefix : <urn:example:>.
_:lucy     a       :Person.
_:lucy     :name   "Lucy".
_:lucy     :bornIn _:idaho.
_:idaho    a       :Location.
_:idaho    :name   "Idaho".
_:idaho    :type   "state".
_:idaho    :within _:usa.
_:usa      a       :Location.
_:usa      :name   "United States".
_:usa      :type   "country".
_:usa      :within _:namerica.
_:namerica a       :Location.
_:namerica :name   "North America".
_:namerica :type   "continent".
```

Trong ví dụ này, các vertex của graph được viết dưới dạng `_:someName`. Cái tên đó không có ý nghĩa gì bên ngoài tệp này; nó tồn tại chỉ vì nếu không có nó thì chúng ta sẽ không biết được những triple nào đang tham chiếu đến cùng một vertex. Khi predicate biểu diễn một edge, thì object là một vertex, như trong `_:idaho :within _:usa`. Khi predicate là một property, thì object là một string literal (hằng chuỗi), như trong `_:usa :name "United States"`.

Việc lặp đi lặp lại cùng một subject hết lần này đến lần khác khá rườm rà, nhưng may mắn là bạn có thể dùng dấu chấm phẩy để nói nhiều điều về cùng một subject. Điều này làm cho định dạng Turtle khá đẹp và dễ đọc: xem Ví dụ 2-7.

_Ví dụ 2-7. Một cách viết ngắn gọn hơn cho dữ liệu trong Ví dụ 2-6_

```
@prefix : <urn:example:>.
_:lucy     a :Person;   :name "Lucy";              :bornIn _:idaho.
_:idaho    a :Location; :name "Idaho";             :type "state";   :within _:usa.
_:usa      a :Location; :name "United States";     :type "country"; :within _:namerica.
_:namerica a :Location; :name "North America";     :type "continent".
```

#### The semantic web (Mạng ngữ nghĩa)

Nếu bạn đọc thêm về các triple-store, bạn có thể bị cuốn vào một cơn lốc xoáy các bài viết về semantic web (mạng ngữ nghĩa). Mô hình dữ liệu triple-store hoàn toàn độc lập với semantic web — ví dụ, Datomic [40] là một triple-store nhưng không hề tuyên bố là có liên quan gì đến nó.[^vii] Nhưng vì hai thứ này gắn bó quá chặt chẽ trong tâm trí của nhiều người, nên chúng ta nên bàn về chúng một cách ngắn gọn.

Semantic web về cơ bản là một ý tưởng đơn giản và hợp lý: các website vốn đã công bố thông tin dưới dạng văn bản và hình ảnh cho con người đọc, vậy thì tại sao chúng không cũng công bố thông tin dưới dạng dữ liệu máy-đọc-được (machine-readable data) cho máy tính đọc luôn? Resource Description Framework (RDF — Khung Mô tả Tài nguyên) [41] được dự định làm một cơ chế để các website khác nhau công bố dữ liệu theo một định dạng nhất quán, cho phép dữ liệu từ các website khác nhau được tự động kết hợp lại thành một web of data (mạng lưới dữ liệu) — một kiểu “cơ sở dữ liệu của vạn vật” trên quy mô toàn internet.

Đáng tiếc là semantic web đã bị thổi phồng quá mức vào đầu những năm 2000 nhưng cho đến nay vẫn chưa cho thấy dấu hiệu nào của việc được hiện thực hóa trong thực tế, điều này đã khiến nhiều người trở nên hoài nghi về nó. Nó cũng phải chịu đựng một mớ hỗn độn đến chóng mặt các từ viết tắt (acronym), các đề xuất tiêu chuẩn (standard) phức tạp quá mức, và sự kiêu ngạo.

Tuy nhiên, nếu bạn nhìn vượt qua những thất bại đó, thì cũng có rất nhiều công trình tốt đã ra đời từ dự án semantic web. Các triple có thể là một mô hình dữ liệu nội bộ tốt cho các ứng dụng, ngay cả khi bạn không hề có hứng thú gì với việc công bố dữ liệu RDF lên semantic web.

#### The RDF data model (Mô hình dữ liệu RDF)

Ngôn ngữ Turtle mà chúng ta đã dùng trong Ví dụ 2-7 là một định dạng con-người-đọc-được (human-readable) cho dữ liệu RDF. Đôi khi RDF cũng được viết dưới dạng một định dạng XML, vốn làm cùng một việc nhưng dài dòng hơn nhiều — xem Ví dụ 2-8. Turtle/N3 thì đáng dùng hơn vì nó dễ chịu hơn nhiều cho mắt, và các công cụ như Apache Jena [42] có thể tự động chuyển đổi qua lại giữa các định dạng RDF khác nhau nếu cần.

_Ví dụ 2-8. Dữ liệu của Ví dụ 2-7, được biểu diễn bằng cú pháp RDF/XML_

```
<rdf:RDF xmlns="urn:example:"
         xmlns:rdf="http://www.w3.org/1999/02/22-rdf-syntax-ns#">
    <Location rdf:nodeID="idaho">
        <name>Idaho</name>
        <type>state</type>
        <within>
            <Location rdf:nodeID="usa">
                <name>United States</name>
                <type>country</type>
                <within>
                    <Location rdf:nodeID="namerica">
                        <name>North America</name>
                        <type>continent</type>
                    </Location>
                </within>
            </Location>
        </within>
    </Location>
    <Person rdf:nodeID="lucy">
        <name>Lucy</name>
        <bornIn rdf:nodeID="idaho"/>
    </Person>
</rdf:RDF>
```

RDF có một vài điểm kỳ quặc do nó được thiết kế cho việc trao đổi dữ liệu trên quy mô toàn internet. Subject, predicate, và object của một triple thường là các URI. Ví dụ, một predicate có thể là một URI như `<http://my-company.com/namespace#within>` hoặc `<http://my-company.com/namespace#lives_in>`, thay vì chỉ là `WITHIN` hay `LIVES_IN`. Lý do đằng sau thiết kế này là bạn nên có thể kết hợp dữ liệu của mình với dữ liệu của một người nào đó khác, và nếu họ gắn một ý nghĩa khác cho từ `within` hoặc `lives_in`, thì bạn sẽ không bị xung đột bởi vì các predicate của họ thực ra là `<http://other.org/foo#within>` và `<http://other.org/foo#lives_in>`.

URL `<http://my-company.com/namespace>` không nhất thiết phải phân giải (resolve) thành bất cứ thứ gì — theo quan điểm của RDF, nó chỉ đơn giản là một namespace (không gian tên). Để tránh nhầm lẫn tiềm tàng với các URL `http://`, các ví dụ trong phần này dùng các URI không-thể-phân-giải (non-resolvable) như `urn:example:within`. May mắn là bạn chỉ cần chỉ định tiền tố (prefix) này một lần ở đầu tệp, rồi sau đó quên nó đi.

#### The SPARQL query language (Ngôn ngữ truy vấn SPARQL)

SPARQL là một ngôn ngữ truy vấn (query language) cho các triple-store dùng mô hình dữ liệu RDF [43]. (Nó là một từ viết tắt của SPARQL Protocol and RDF Query Language, đọc là “sparkle.”) Nó ra đời trước Cypher, và vì việc khớp mẫu (pattern matching) của Cypher được mượn từ SPARQL, nên chúng trông khá giống nhau [37].

Cùng truy vấn như trước đây — tìm những người đã chuyển từ Mỹ sang châu Âu — thậm chí còn ngắn gọn hơn trong SPARQL so với trong Cypher (xem Ví dụ 2-9).

_Ví dụ 2-9. Cùng truy vấn như Ví dụ 2-4, được biểu diễn bằng SPARQL_

```
PREFIX : <urn:example:>
SELECT ?personName WHERE {
  ?person :name ?personName.
  ?person :bornIn  / :within* / :name "United States".
  ?person :livesIn / :within* / :name "Europe".
}
```

Cấu trúc rất giống nhau. Hai biểu thức sau đây là tương đương (các biến trong SPARQL bắt đầu bằng dấu hỏi):

```
(person) -[:BORN_IN]-> () -[:WITHIN*0..]-> (location)   # Cypher

?person :bornIn / :within* ?location.                   # SPARQL
```

Bởi vì RDF không phân biệt giữa property và edge mà chỉ dùng predicate cho cả hai, nên bạn có thể dùng cùng một cú pháp để khớp các property. Trong biểu thức sau, biến usa được gắn (bound) với bất kỳ vertex nào có một property name mà giá trị của nó là chuỗi "United States":

```
(usa {name:'United States'})   # Cypher

?usa :name "United States".    # SPARQL
```

SPARQL là một ngôn ngữ truy vấn hay — ngay cả khi semantic web không bao giờ xảy ra, thì nó vẫn có thể là một công cụ mạnh mẽ để các ứng dụng dùng nội bộ.

> **Graph Databases so với Network Model (So sánh Cơ sở dữ liệu đồ thị với Mô hình mạng)**
>
> Trong mục “Are Document Databases Repeating History?” (Liệu Document Database có đang lặp lại lịch sử?) ở trang 36, chúng ta đã bàn về việc CODASYL và mô hình relational đã cạnh tranh với nhau như thế nào để giải quyết bài toán các mối quan hệ many-to-many (nhiều-nhiều) trong IMS. Thoạt nhìn, network model (mô hình mạng) của CODASYL trông giống với graph model. Liệu các graph database có phải là sự tái sinh của CODASYL dưới một lớp ngụy trang hay không?
>
> Không. Chúng khác nhau ở vài điểm quan trọng:
>
> - Trong CODASYL, một cơ sở dữ liệu có một schema chỉ định loại record (bản ghi) nào có thể được lồng (nested) bên trong loại record nào khác. Trong một graph database, không có hạn chế nào như vậy: bất kỳ vertex nào cũng có thể có một edge tới bất kỳ vertex nào khác. Điều này mang lại sự linh hoạt lớn hơn nhiều cho các ứng dụng để thích nghi với những yêu cầu thay đổi.
> - Trong CODASYL, cách duy nhất để đến được một record cụ thể là duyệt (traverse) qua một trong các access path (đường truy cập) tới nó. Trong một graph database, bạn có thể tham chiếu trực tiếp đến bất kỳ vertex nào bằng ID duy nhất của nó, hoặc bạn có thể dùng một index (chỉ mục) để tìm các vertex có một giá trị cụ thể.
> - Trong CODASYL, các con (children) của một record là một tập có thứ tự (ordered set), nên cơ sở dữ liệu phải duy trì thứ tự đó (điều này có những hệ quả lên cách bố trí lưu trữ — storage layout) và các ứng dụng chèn record mới vào cơ sở dữ liệu phải bận tâm về vị trí của các record mới trong các tập này. Trong một graph database, các vertex và edge không có thứ tự (bạn chỉ có thể sắp xếp các kết quả khi thực hiện một truy vấn).
> - Trong CODASYL, tất cả các truy vấn đều là imperative (mệnh lệnh), khó viết và dễ bị hỏng bởi những thay đổi trong schema. Trong một graph database, bạn có thể viết phần duyệt (traversal) của mình bằng mã imperative nếu bạn muốn, nhưng hầu hết các graph database cũng hỗ trợ các ngôn ngữ truy vấn declarative (khai báo), cấp cao như Cypher hoặc SPARQL.

[^vii]: Về mặt kỹ thuật, Datomic dùng các 5-tuple (bộ năm) thay vì các triple; hai trường bổ sung là metadata phục vụ cho việc versioning (quản lý phiên bản).


### The Foundation: Datalog (Nền tảng: Datalog)

Datalog là một ngôn ngữ cũ hơn nhiều so với SPARQL hay Cypher, đã được giới học thuật nghiên cứu sâu rộng trong thập niên 1980 [44, 45, 46]. Nó ít được biết đến hơn trong giới kỹ sư phần mềm, nhưng dù vậy nó vẫn quan trọng, bởi vì nó cung cấp nền tảng mà các ngôn ngữ truy vấn (query language) sau này dựa trên đó để xây dựng.

Trong thực tế, Datalog được dùng trong một vài hệ thống dữ liệu: ví dụ, nó là ngôn ngữ truy vấn của Datomic [40], và Cascalog [47] là một bản hiện thực Datalog dùng để truy vấn các tập dữ liệu lớn trong Hadoop.[^viii]

[^viii]: Datomic và Cascalog dùng cú pháp S-expression của Clojure cho Datalog. Trong các ví dụ sau, chúng ta dùng cú pháp Prolog, vốn dễ đọc hơn một chút, nhưng điều này không tạo ra khác biệt về mặt chức năng.

Mô hình dữ liệu của Datalog tương tự như mô hình triple-store, được tổng quát hóa thêm một chút. Thay vì viết một triple dưới dạng (subject, predicate, object), chúng ta viết nó dưới dạng predicate(subject, object). Ví dụ 2-10 cho thấy cách viết dữ liệu từ ví dụ của chúng ta trong Datalog.

_Ví dụ 2-10. Một tập con của dữ liệu trong Hình 2-5, được biểu diễn dưới dạng các fact (sự kiện) Datalog_

```
name(namerica, 'North America').
type(namerica, continent).
name(usa, 'United States').
type(usa, country).
within(usa, namerica).
name(idaho, 'Idaho').
type(idaho, state).
within(idaho, usa).
name(lucy, 'Lucy').
born_in(lucy, idaho).
```

Bây giờ khi đã định nghĩa xong dữ liệu, chúng ta có thể viết cùng truy vấn như trước, như trong Ví dụ 2-11. Nó trông hơi khác so với phiên bản tương đương trong Cypher hay SPARQL, nhưng đừng để điều đó làm bạn nản lòng. Datalog là một tập con của Prolog, mà bạn có thể đã từng thấy trước đây nếu bạn đã học khoa học máy tính.

_Ví dụ 2-11. Cùng truy vấn như Ví dụ 2-4, được diễn đạt bằng Datalog_

```
within_recursive(Location, Name) :- name(Location, Name).  /* Rule 1 */

within_recursive(Location, Name) :- within(Location, Via),  /* Rule 2 */
                                     within_recursive(Via, Name).

migrated(Name, BornIn, LivingIn) :- name(Person, Name),  /* Rule 3 */
                                     born_in(Person, BornLoc),
                                     within_recursive(BornLoc, BornIn),
                                     lives_in(Person, LivingLoc),
                                     within_recursive(LivingLoc, LivingIn).

?- migrated(Who, 'United States', 'Europe').
/* Who = 'Lucy'. */
```

Cypher và SPARQL nhảy vào ngay lập tức với SELECT, nhưng Datalog tiến từng bước nhỏ một. Chúng ta định nghĩa các rule (quy tắc) cho cơ sở dữ liệu biết về các predicate mới: ở đây, chúng ta định nghĩa hai predicate mới, `within_recursive` và `migrated`. Các predicate này không phải là các triple được lưu trữ trong cơ sở dữ liệu, mà thay vào đó chúng được suy ra (derived) từ dữ liệu hoặc từ các rule khác. Các rule có thể tham chiếu đến các rule khác, giống như các hàm có thể gọi các hàm khác hoặc gọi đệ quy (recursively) chính chúng. Bằng cách này, các truy vấn phức tạp có thể được dựng lên từng mảnh nhỏ một.

Trong các rule, những từ bắt đầu bằng chữ cái viết hoa là các biến (variable), và các predicate được khớp (matched) giống như trong Cypher và SPARQL. Ví dụ, `name(Location, Name)` khớp với triple `name(namerica, 'North America')` với các ràng buộc biến (variable binding) `Location = namerica` và `Name = 'North America'`.

Một rule áp dụng được nếu hệ thống có thể tìm thấy một khớp cho tất cả các predicate ở vế phải (righthand side) của toán tử `:-`. Khi rule áp dụng được, nó giống như thể vế trái (lefthand side) của `:-` được thêm vào cơ sở dữ liệu (với các biến được thay thế bằng các giá trị mà chúng đã khớp).

Như vậy, một cách có thể để áp dụng các rule là:

1. `name(namerica, 'North America')` tồn tại trong cơ sở dữ liệu, nên rule 1 áp dụng được. Nó sinh ra `within_recursive(namerica, 'North America')`.
2. `within(usa, namerica)` tồn tại trong cơ sở dữ liệu và bước trước đã sinh ra `within_recursive(namerica, 'North America')`, nên rule 2 áp dụng được. Nó sinh ra `within_recursive(usa, 'North America')`.
3. `within(idaho, usa)` tồn tại trong cơ sở dữ liệu và bước trước đã sinh ra `within_recursive(usa, 'North America')`, nên rule 2 áp dụng được. Nó sinh ra `within_recursive(idaho, 'North America')`.

Bằng việc áp dụng lặp đi lặp lại các rule 1 và 2, predicate `within_recursive` có thể cho chúng ta biết tất cả các địa điểm nằm trong North America (hoặc bất kỳ tên địa điểm nào khác) được chứa trong cơ sở dữ liệu của chúng ta. Quá trình này được minh họa trong Hình 2-6.

_(Hình 2-6: Sơ đồ minh họa việc áp dụng lần lượt các rule Datalog để suy ra rằng Idaho nằm trong North America.)_

_Hình 2-6. Xác định rằng Idaho nằm trong North America, sử dụng các rule Datalog từ Ví dụ 2-11._

Bây giờ rule 3 có thể tìm ra những người đã sinh ra ở một địa điểm nào đó `BornIn` và sống ở một địa điểm nào đó `LivingIn`. Bằng cách truy vấn với `BornIn = 'United States'` và `LivingIn = 'Europe'`, và để người (person) làm một biến `Who`, chúng ta yêu cầu hệ thống Datalog tìm ra những giá trị nào có thể xuất hiện cho biến `Who`. Vì vậy, cuối cùng chúng ta nhận được cùng câu trả lời như trong các truy vấn Cypher và SPARQL trước đó.

Cách tiếp cận Datalog đòi hỏi một kiểu tư duy khác so với các ngôn ngữ truy vấn khác được thảo luận trong chương này, nhưng đó là một cách tiếp cận rất mạnh mẽ, bởi vì các rule có thể được kết hợp và tái sử dụng trong các truy vấn khác nhau. Nó kém tiện lợi hơn cho các truy vấn đơn giản dùng một lần (one-off), nhưng nó có thể xử lý tốt hơn nếu dữ liệu của bạn phức tạp.


## Summary (Tóm tắt)

Data models (mô hình dữ liệu) là một chủ đề khổng lồ, và trong chương này chúng ta đã xem xét nhanh một loạt các mô hình khác nhau. Chúng ta không có đủ chỗ để đi sâu vào mọi chi tiết của từng mô hình, nhưng hy vọng phần tổng quan này đã đủ để khơi gợi sự tò mò của bạn nhằm tìm hiểu thêm về mô hình phù hợp nhất với các yêu cầu của ứng dụng của bạn.

Về mặt lịch sử, dữ liệu khởi đầu được biểu diễn dưới dạng một cây lớn duy nhất (hierarchical model — mô hình phân cấp), nhưng cách đó không tốt cho việc biểu diễn các quan hệ many-to-many (nhiều-nhiều), vì vậy relational model (mô hình quan hệ) đã được phát minh để giải quyết vấn đề đó. Gần đây hơn, các nhà phát triển nhận thấy rằng một số ứng dụng cũng không phù hợp lắm với relational model. Các kho dữ liệu phi quan hệ "NoSQL" mới đã phân nhánh theo hai hướng chính:

1. Document databases (cơ sở dữ liệu dạng tài liệu) nhắm tới các tình huống sử dụng (use case) mà dữ liệu đến dưới dạng các tài liệu khép kín, độc lập (self-contained documents), và các quan hệ giữa một tài liệu này với tài liệu khác là hiếm gặp.
2. Graph databases (cơ sở dữ liệu dạng đồ thị) đi theo hướng ngược lại, nhắm tới các tình huống sử dụng mà bất cứ thứ gì cũng có khả năng liên quan đến mọi thứ.

Cả ba mô hình (document, relational, và graph) đều được sử dụng rộng rãi ngày nay, và mỗi mô hình đều tốt trong lĩnh vực tương ứng của nó. Một mô hình có thể được mô phỏng (emulate) theo các thuật ngữ của một mô hình khác — ví dụ, dữ liệu graph có thể được biểu diễn trong một cơ sở dữ liệu relational — nhưng kết quả thường vụng về, gượng gạo. Đó là lý do tại sao chúng ta có những hệ thống khác nhau cho những mục đích khác nhau, chứ không phải một giải pháp duy nhất kiểu "một cỡ vừa cho tất cả" (one-size-fits-all).

Một điểm chung giữa document databases và graph databases là chúng thường không bắt buộc một schema (lược đồ) cho dữ liệu mà chúng lưu trữ, điều này có thể giúp dễ dàng hơn trong việc điều chỉnh các ứng dụng theo các yêu cầu đang thay đổi. Tuy nhiên, ứng dụng của bạn rất có thể vẫn giả định rằng dữ liệu có một cấu trúc nhất định; đó chỉ là câu hỏi liệu schema có tường minh (explicit — được bắt buộc khi ghi, schema-on-write) hay ngầm định (implicit — được xử lý khi đọc, schema-on-read).

Mỗi data model đi kèm với query language (ngôn ngữ truy vấn) hoặc framework riêng của nó, và chúng ta đã thảo luận về một số ví dụ: SQL, MapReduce, aggregation pipeline (đường ống tổng hợp) của MongoDB, Cypher, SPARQL, và Datalog. Chúng ta cũng đã đề cập sơ qua đến CSS và XSL/XPath, vốn không phải là các ngôn ngữ truy vấn cơ sở dữ liệu nhưng có những điểm tương đồng thú vị.

Mặc dù chúng ta đã bao quát rất nhiều vấn đề, vẫn còn nhiều data model chưa được nhắc đến. Chỉ xin đưa ra vài ví dụ ngắn gọn:

- Các nhà nghiên cứu làm việc với dữ liệu bộ gene (genome data) thường cần thực hiện các tìm kiếm tương đồng chuỗi (sequence-similarity searches), nghĩa là lấy một chuỗi rất dài (biểu diễn một phân tử DNA) và so khớp nó với một cơ sở dữ liệu lớn gồm các chuỗi tương tự, nhưng không giống hệt. Không có cơ sở dữ liệu nào được mô tả ở đây có thể xử lý kiểu sử dụng này, đó là lý do tại sao các nhà nghiên cứu đã viết phần mềm cơ sở dữ liệu bộ gene chuyên dụng như GenBank [48].
- Các nhà vật lý hạt (particle physicists) đã thực hiện phân tích dữ liệu quy mô lớn theo kiểu Big Data trong nhiều thập kỷ, và các dự án như Large Hadron Collider (LHC — Máy gia tốc hạt lớn) hiện nay làm việc với hàng trăm petabyte! Ở quy mô như vậy, cần đến các giải pháp tùy chỉnh để ngăn chi phí phần cứng vọt lên ngoài tầm kiểm soát [49].
- Full-text search (tìm kiếm toàn văn) có thể được xem là một kiểu data model thường được sử dụng song song cùng với các cơ sở dữ liệu. Information retrieval (truy xuất thông tin) là một chủ đề chuyên ngành lớn mà chúng ta sẽ không đề cập chi tiết trong cuốn sách này, nhưng chúng ta sẽ chạm đến các search index (chỉ mục tìm kiếm) trong Chương 3 và Phần III.

Chúng ta phải dừng lại ở đây vào lúc này. Trong chương tiếp theo, chúng ta sẽ thảo luận về một số sự đánh đổi (trade-off) phát sinh khi triển khai các data model được mô tả trong chương này.


