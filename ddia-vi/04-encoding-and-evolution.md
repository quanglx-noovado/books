# Chapter 4 — Encoding and Evolution (Mã hóa và Tiến hóa)

> Bản dịch tiếng Việt sách **"Designing Data-Intensive Applications"** (Martin Kleppmann, O'Reilly 2017). Dịch **đầy đủ, không lược bỏ** (đã qua bước verify đối chiếu); giữ nguyên thuật ngữ chuyên ngành tiếng Anh, kèm giải thích _in nghiêng_ ở những chỗ khó. Phần References được lược bỏ. Dùng cho mục đích học cá nhân.

> Mọi thứ đều thay đổi và không có gì đứng yên.
>
> —Heraclitus xứ Ephesus, theo lời trích dẫn của Plato trong tác phẩm Cratylus (360 TCN)

Các ứng dụng (application) chắc chắn sẽ thay đổi theo thời gian. Các tính năng được thêm vào hoặc chỉnh sửa khi có sản phẩm mới ra mắt, khi yêu cầu của người dùng được hiểu rõ hơn, hoặc khi hoàn cảnh kinh doanh thay đổi. Trong Chương 1, chúng ta đã giới thiệu ý tưởng về evolvability (khả năng tiến hóa): chúng ta nên hướng tới việc xây dựng những hệ thống giúp dễ dàng thích nghi với sự thay đổi (xem mục "Evolvability: Making Change Easy" ở trang 21).

Trong hầu hết các trường hợp, một thay đổi đối với các tính năng của ứng dụng cũng đòi hỏi một thay đổi đối với dữ liệu mà nó lưu trữ: có lẽ một field (trường) hoặc một loại record (bản ghi) mới cần được ghi nhận, hoặc có lẽ dữ liệu hiện có cần được trình bày theo một cách mới.

Các mô hình dữ liệu (data model) mà chúng ta đã thảo luận trong Chương 2 có những cách khác nhau để đối phó với sự thay đổi như vậy. Các cơ sở dữ liệu quan hệ (relational database) nhìn chung giả định rằng mọi dữ liệu trong cơ sở dữ liệu đều tuân theo một schema (lược đồ) duy nhất: mặc dù schema đó có thể được thay đổi (thông qua schema migration, tức là di trú lược đồ; ví dụ như các câu lệnh ALTER), nhưng tại bất kỳ một thời điểm nào cũng chỉ có đúng một schema đang có hiệu lực. Ngược lại, các cơ sở dữ liệu kiểu schema-on-read ("schemaless", tức không có lược đồ) không bắt buộc một schema, vì vậy cơ sở dữ liệu có thể chứa hỗn hợp các định dạng dữ liệu cũ và mới được ghi vào tại những thời điểm khác nhau (xem mục "Schema flexibility in the document model" ở trang 39).

Khi một định dạng dữ liệu hoặc một schema thay đổi, một thay đổi tương ứng đối với mã ứng dụng (application code) thường cần phải xảy ra (ví dụ, bạn thêm một field mới vào một record, và mã ứng dụng bắt đầu đọc và ghi field đó). Tuy nhiên, trong một ứng dụng lớn, các thay đổi mã thường không thể xảy ra ngay lập tức:

- Với các ứng dụng phía máy chủ (server-side application), bạn có thể muốn thực hiện một rolling upgrade (nâng cấp luân phiên, còn được gọi là staged rollout - triển khai theo giai đoạn), triển khai phiên bản mới cho một vài node mỗi lần, kiểm tra xem phiên bản mới có đang chạy trơn tru hay không, và dần dần thực hiện qua tất cả các node. Cách này cho phép triển khai các phiên bản mới mà không cần ngừng dịch vụ (service downtime), và do đó khuyến khích việc phát hành (release) thường xuyên hơn cũng như khả năng tiến hóa (evolvability) tốt hơn.
- Với các ứng dụng phía máy khách (client-side application), bạn phải phó mặc cho người dùng, những người có thể sẽ không cài đặt bản cập nhật trong một khoảng thời gian.

Điều này có nghĩa là các phiên bản mã cũ và mới, cùng các định dạng dữ liệu cũ và mới, đều có khả năng cùng tồn tại trong hệ thống tại cùng một thời điểm. Để cho hệ thống tiếp tục chạy trơn tru, chúng ta cần duy trì tính tương thích (compatibility) theo cả hai chiều:

Backward compatibility (tương thích ngược)
: Mã mới hơn có thể đọc dữ liệu đã được ghi bởi mã cũ hơn.

Forward compatibility (tương thích xuôi)
: Mã cũ hơn có thể đọc dữ liệu đã được ghi bởi mã mới hơn.

Backward compatibility thường không khó để đạt được: với tư cách là tác giả của mã mới hơn, bạn biết định dạng của dữ liệu đã được ghi bởi mã cũ hơn, và do đó bạn có thể xử lý nó một cách tường minh (nếu cần thì chỉ đơn giản là giữ lại mã cũ để đọc dữ liệu cũ). Forward compatibility có thể khó hơn, bởi vì nó đòi hỏi mã cũ hơn phải bỏ qua những phần được bổ sung thêm bởi một phiên bản mới hơn của mã.

Trong chương này, chúng ta sẽ xem xét một vài định dạng để mã hóa dữ liệu, bao gồm JSON, XML, Protocol Buffers, Thrift, và Avro. Cụ thể, chúng ta sẽ xem xét cách chúng xử lý các thay đổi schema và cách chúng hỗ trợ những hệ thống mà ở đó dữ liệu cũ và mới cũng như mã cũ và mới cần cùng tồn tại. Sau đó, chúng ta sẽ thảo luận về cách những định dạng này được sử dụng cho việc lưu trữ dữ liệu và cho việc giao tiếp: trong các web service (dịch vụ web), Representational State Transfer (REST), và remote procedure call (RPC - lời gọi thủ tục từ xa), cũng như các hệ thống truyền thông điệp (message-passing system) như actor và message queue (hàng đợi thông điệp).

## Formats for Encoding Data (Các định dạng để mã hóa dữ liệu)

Các chương trình thường làm việc với dữ liệu ở (ít nhất là) hai biểu diễn (representation) khác nhau:

1. Trong bộ nhớ (in memory), dữ liệu được giữ trong các object (đối tượng), struct (cấu trúc), list (danh sách), array (mảng), hash table (bảng băm), tree (cây), v.v. Những cấu trúc dữ liệu này được tối ưu hóa để CPU truy cập và thao tác một cách hiệu quả (thường là sử dụng pointer - con trỏ).
2. Khi bạn muốn ghi dữ liệu ra một file hoặc gửi nó qua mạng, bạn phải mã hóa (encode) nó thành một loại chuỗi byte tự chứa (self-contained sequence of bytes) nào đó (ví dụ, một tài liệu JSON). Vì một pointer sẽ chẳng có ý nghĩa gì đối với bất kỳ tiến trình (process) nào khác, nên biểu diễn dạng chuỗi byte này trông khá khác biệt so với các cấu trúc dữ liệu thường được dùng trong bộ nhớ.[^i]

Do đó, chúng ta cần một dạng chuyển đổi (translation) nào đó giữa hai biểu diễn. Việc chuyển đổi từ biểu diễn trong bộ nhớ (in-memory representation) sang một chuỗi byte được gọi là encoding (mã hóa, còn được gọi là serialization - tuần tự hóa, hoặc marshalling), và quá trình ngược lại được gọi là decoding (giải mã, hay parsing - phân tích cú pháp, deserialization - giải tuần tự hóa, unmarshalling).[^ii]

> **Xung đột thuật ngữ (Terminology clash)**
>
> Đáng tiếc là serialization cũng được sử dụng trong ngữ cảnh của các transaction (giao dịch) (xem Chương 7), với một ý nghĩa hoàn toàn khác. Để tránh việc dùng một từ với quá nhiều nghĩa, trong cuốn sách này chúng ta sẽ nhất quán dùng từ encoding, mặc dù serialization có lẽ là một thuật ngữ phổ biến hơn.

Vì đây là một vấn đề rất phổ biến, nên có vô số thư viện và định dạng mã hóa khác nhau để lựa chọn. Hãy cùng điểm qua một cách sơ lược.

### Language-Specific Formats (Các định dạng đặc thù theo ngôn ngữ)

Nhiều ngôn ngữ lập trình đi kèm với hỗ trợ tích hợp sẵn (built-in support) cho việc mã hóa các object trong bộ nhớ thành các chuỗi byte. Ví dụ, Java có `java.io.Serializable` [1], Ruby có `Marshal` [2], Python có `pickle` [3], v.v. Cũng có nhiều thư viện của bên thứ ba, chẳng hạn như Kryo cho Java [4].

Những thư viện mã hóa này rất tiện lợi, bởi vì chúng cho phép các object trong bộ nhớ được lưu lại và khôi phục với lượng mã bổ sung tối thiểu. Tuy nhiên, chúng cũng có một số vấn đề sâu sắc:

- Việc mã hóa thường bị gắn chặt với một ngôn ngữ lập trình cụ thể, và việc đọc dữ liệu trong một ngôn ngữ khác là rất khó khăn. Nếu bạn lưu trữ hoặc truyền dữ liệu theo một cách mã hóa như vậy, thì bạn đang tự cam kết gắn bó với ngôn ngữ lập trình hiện tại của mình trong một khoảng thời gian có thể là rất dài, và loại trừ khả năng tích hợp các hệ thống của bạn với hệ thống của những tổ chức khác (vốn có thể dùng các ngôn ngữ khác).
- Để khôi phục dữ liệu về cùng các loại object (object type), quá trình decoding cần phải có khả năng khởi tạo (instantiate) các class tùy ý. Đây thường là một nguồn gây ra các vấn đề về bảo mật (security) [5]: nếu một kẻ tấn công có thể khiến ứng dụng của bạn giải mã một chuỗi byte tùy ý, thì chúng có thể khởi tạo các class tùy ý, điều này đến lượt nó thường cho phép chúng làm những việc kinh khủng như thực thi mã tùy ý từ xa (remotely executing arbitrary code) [6, 7].
- Việc đánh phiên bản dữ liệu (versioning data) thường là một điều được nghĩ đến sau cùng trong các thư viện này: vì chúng được thiết kế để mã hóa dữ liệu một cách nhanh chóng và dễ dàng, nên chúng thường bỏ qua những vấn đề phiền phức của tính tương thích xuôi và ngược (forward and backward compatibility).
- Hiệu suất (Efficiency) - thời gian CPU bỏ ra để mã hóa hoặc giải mã, và kích thước của cấu trúc đã được mã hóa - cũng thường là một điều được nghĩ đến sau cùng. Ví dụ, cơ chế serialization tích hợp sẵn của Java nổi tiếng với hiệu năng kém và mã hóa cồng kềnh [8].

Vì những lý do này, nhìn chung việc sử dụng cơ chế mã hóa tích hợp sẵn của ngôn ngữ của bạn cho bất kỳ mục đích nào ngoài các mục đích hết sức tạm thời (transient) đều là một ý tưởng tồi.

### JSON, XML, and Binary Variants (JSON, XML, và các biến thể nhị phân)

Chuyển sang các định dạng mã hóa được chuẩn hóa (standardized encoding) có thể được ghi và đọc bởi nhiều ngôn ngữ lập trình, thì JSON và XML là những ứng cử viên hiển nhiên. Chúng được biết đến rộng rãi, được hỗ trợ rộng rãi, và cũng gần như bị ghét bỏ rộng rãi không kém. XML thường bị chỉ trích vì quá dài dòng và phức tạp một cách không cần thiết [9]. Sự phổ biến của JSON chủ yếu là nhờ việc nó được hỗ trợ sẵn trong các trình duyệt web (do là một tập con của JavaScript) và sự đơn giản của nó so với XML. CSV là một định dạng độc lập với ngôn ngữ (language-independent) phổ biến khác, mặc dù kém mạnh mẽ hơn.

JSON, XML, và CSV là các định dạng văn bản (textual format), và do đó có phần dễ đọc đối với con người (mặc dù cú pháp của chúng là một chủ đề tranh luận phổ biến). Bên cạnh những vấn đề cú pháp bề ngoài, chúng cũng có một số vấn đề tinh tế:

- Có rất nhiều sự mơ hồ xoay quanh việc mã hóa các con số. Trong XML và CSV, bạn không thể phân biệt giữa một con số và một chuỗi (string) tình cờ chỉ gồm các chữ số (trừ khi tham chiếu đến một schema bên ngoài). JSON phân biệt được string và số, nhưng nó không phân biệt số nguyên (integer) với số dấu phẩy động (floating-point number), và nó không quy định độ chính xác (precision).

  Đây là một vấn đề khi xử lý các con số lớn; ví dụ, các số nguyên lớn hơn 2^53 không thể được biểu diễn chính xác trong một số dấu phẩy động độ chính xác kép (double-precision floating-point) theo chuẩn IEEE 754, vì vậy những con số như thế sẽ trở nên không chính xác khi được phân tích cú pháp trong một ngôn ngữ sử dụng số dấu phẩy động (như JavaScript). Một ví dụ về những con số lớn hơn 2^53 xuất hiện trên Twitter, nơi sử dụng một con số 64-bit để định danh mỗi tweet. JSON do API của Twitter trả về bao gồm các ID tweet hai lần, một lần dưới dạng số JSON và một lần dưới dạng chuỗi thập phân (decimal string), nhằm khắc phục thực tế là các con số đó không được phân tích cú pháp chính xác bởi các ứng dụng JavaScript [10].
- JSON và XML hỗ trợ tốt cho các chuỗi ký tự Unicode (tức là văn bản con người đọc được), nhưng chúng không hỗ trợ các chuỗi nhị phân (binary string - các chuỗi byte không có character encoding - mã hóa ký tự). Chuỗi nhị phân là một tính năng hữu ích, nên người ta khắc phục hạn chế này bằng cách mã hóa dữ liệu nhị phân thành văn bản bằng Base64. Sau đó schema được dùng để chỉ ra rằng giá trị này nên được diễn giải như là đã được mã hóa Base64. Cách này có hiệu quả, nhưng nó có phần chắp vá (hacky) và làm tăng kích thước dữ liệu lên 33%.
- Có hỗ trợ schema tùy chọn cho cả XML [11] và JSON [12]. Những ngôn ngữ schema này khá mạnh mẽ, và do đó khá phức tạp để học và triển khai. Việc sử dụng XML schema khá phổ biến, nhưng nhiều công cụ dựa trên JSON không buồn dùng schema. Vì việc diễn giải dữ liệu một cách chính xác (chẳng hạn như các con số và chuỗi nhị phân) phụ thuộc vào thông tin trong schema, nên những ứng dụng không sử dụng XML/JSON schema có khả năng phải hardcode (mã hóa cứng) logic encoding/decoding phù hợp để thay thế.
- CSV không có schema nào, vì vậy việc định nghĩa ý nghĩa của mỗi hàng và mỗi cột là tùy thuộc vào ứng dụng. Nếu một thay đổi của ứng dụng bổ sung một hàng hoặc cột mới, bạn phải xử lý thay đổi đó một cách thủ công. CSV cũng là một định dạng khá mơ hồ (chuyện gì xảy ra nếu một giá trị chứa dấu phẩy hoặc một ký tự xuống dòng?). Mặc dù các quy tắc escaping (thoát ký tự) của nó đã được đặc tả một cách chính thức [13], nhưng không phải mọi trình phân tích cú pháp (parser) đều triển khai chúng một cách chính xác.

Bất chấp những khuyết điểm này, JSON, XML, và CSV đủ tốt cho nhiều mục đích. Có khả năng chúng sẽ vẫn phổ biến, đặc biệt là với vai trò các định dạng trao đổi dữ liệu (data interchange format) (tức là để gửi dữ liệu từ tổ chức này sang tổ chức khác). Trong những tình huống này, miễn là mọi người đồng thuận về định dạng là gì, thì việc định dạng đó đẹp hay hiệu quả đến đâu thường không quan trọng. Sự khó khăn trong việc khiến các tổ chức khác nhau đồng thuận về bất cứ điều gì đều vượt trội hơn hầu hết các mối bận tâm khác.

#### Binary encoding (Mã hóa nhị phân)

Đối với dữ liệu chỉ được sử dụng trong nội bộ tổ chức của bạn, có ít áp lực hơn trong việc phải dùng một định dạng mã hóa kiểu mẫu số chung thấp nhất (lowest-common-denominator). Ví dụ, bạn có thể chọn một định dạng gọn gàng hơn hoặc nhanh hơn để phân tích cú pháp. Với một tập dữ liệu nhỏ, lợi ích thu được là không đáng kể, nhưng một khi bạn bước vào quy mô hàng terabyte, thì việc lựa chọn định dạng dữ liệu có thể tạo ra tác động lớn.

JSON ít dài dòng hơn XML, nhưng cả hai vẫn sử dụng rất nhiều không gian so với các định dạng nhị phân (binary format). Quan sát này đã dẫn đến sự phát triển của vô số các kiểu mã hóa nhị phân cho JSON (kể tên một vài cái là MessagePack, BSON, BJSON, UBJSON, BISON, và Smile) và cho XML (ví dụ như WBXML và Fast Infoset). Những định dạng này đã được áp dụng trong nhiều thị trường ngách (niche) khác nhau, nhưng không có cái nào trong số chúng được áp dụng rộng rãi như các phiên bản văn bản của JSON và XML.

Một số trong các định dạng này mở rộng tập các kiểu dữ liệu (datatype) (ví dụ, phân biệt số nguyên với số dấu phẩy động, hoặc bổ sung hỗ trợ cho chuỗi nhị phân), nhưng ngoài ra chúng vẫn giữ nguyên mô hình dữ liệu JSON/XML. Cụ thể, vì chúng không quy định một schema, nên chúng cần phải bao gồm tất cả các tên field của object bên trong dữ liệu đã được mã hóa. Tức là, trong một kiểu mã hóa nhị phân của tài liệu JSON ở Ví dụ 4-1, chúng sẽ cần bao gồm các chuỗi `userName`, `favoriteNumber`, và `interests` ở đâu đó.

_Ví dụ 4-1. Bản ghi ví dụ mà chúng ta sẽ mã hóa theo một vài định dạng nhị phân trong chương này_

```
{
    "userName": "Martin",
    "favoriteNumber": 1337,
    "interests": ["daydreaming", "hacking"]
}
```

Hãy cùng xem một ví dụ về MessagePack, một kiểu mã hóa nhị phân cho JSON. Hình 4-1 cho thấy chuỗi byte mà bạn nhận được nếu bạn mã hóa tài liệu JSON ở Ví dụ 4-1 bằng MessagePack [14]. Một vài byte đầu tiên như sau:

1. Byte đầu tiên, `0x83`, chỉ ra rằng những gì theo sau là một object (bốn bit trên cùng = `0x80`) với ba field (bốn bit dưới cùng = `0x03`). (Trong trường hợp bạn thắc mắc điều gì xảy ra nếu một object có nhiều hơn 15 field, khiến cho số lượng field không vừa trong bốn bit, thì khi đó nó sẽ nhận một chỉ báo kiểu (type indicator) khác, và số lượng field được mã hóa trong hai hoặc bốn byte.)
2. Byte thứ hai, `0xa8`, chỉ ra rằng những gì theo sau là một chuỗi (string) (bốn bit trên cùng = `0xa0`) dài tám byte (bốn bit dưới cùng = `0x08`).
3. Tám byte tiếp theo là tên field `userName` ở dạng ASCII. Vì độ dài đã được chỉ ra trước đó, nên không cần bất kỳ dấu đánh dấu (marker) nào để cho chúng ta biết chuỗi kết thúc ở đâu (hay bất kỳ việc escaping nào).
4. Bảy byte tiếp theo mã hóa giá trị chuỗi sáu chữ cái `Martin` với một tiền tố (prefix) `0xa6`, và cứ thế.

Kiểu mã hóa nhị phân này dài 66 byte, chỉ ít hơn một chút so với 81 byte mà kiểu mã hóa JSON dạng văn bản chiếm dụng (sau khi đã loại bỏ khoảng trắng). Tất cả các kiểu mã hóa nhị phân của JSON đều tương tự nhau ở khía cạnh này. Không rõ liệu việc giảm không gian nhỏ nhoi như vậy (và có lẽ là một sự tăng tốc trong việc phân tích cú pháp) có đáng để đánh đổi việc mất đi tính dễ đọc đối với con người hay không.

Trong các mục tiếp theo, chúng ta sẽ thấy cách chúng ta có thể làm tốt hơn nhiều, và mã hóa cùng một bản ghi đó chỉ trong 32 byte.

_(Hình 4-1: Bản ghi ví dụ (Ví dụ 4-1) được mã hóa bằng MessagePack.)_

Hình 4-1. Bản ghi ví dụ (Ví dụ 4-1) được mã hóa bằng MessagePack.

[^i]: Với một số ngoại lệ trong các trường hợp đặc biệt, chẳng hạn như một số file ánh xạ bộ nhớ (memory-mapped file) nhất định hoặc khi thao tác trực tiếp trên dữ liệu đã được nén (như được mô tả trong mục "Column Compression" ở trang 97).

[^ii]: Lưu ý rằng encoding chẳng liên quan gì đến encryption (mã hóa bảo mật / mật mã hóa). Chúng ta không thảo luận về encryption trong cuốn sách này.


### Thrift và Protocol Buffers

Apache Thrift [15] và Protocol Buffers (protobuf) [16] là các thư viện binary encoding (mã hóa nhị phân) dựa trên cùng một nguyên lý. Protocol Buffers ban đầu được phát triển tại Google, Thrift ban đầu được phát triển tại Facebook, và cả hai đều được mã nguồn mở hóa (made open source) vào năm 2007–08 [17].

Cả Thrift và Protocol Buffers đều yêu cầu một schema (lược đồ) cho bất kỳ dữ liệu nào được mã hóa. Để mã hóa dữ liệu trong Ví dụ 4-1 bằng Thrift, bạn sẽ mô tả schema bằng Thrift interface definition language (IDL — ngôn ngữ định nghĩa giao diện của Thrift) như sau:

```
struct Person {
    1: required string       userName,
    2: optional i64          favoriteNumber,
    3: optional list<string> interests
}
```

Định nghĩa schema tương đương cho Protocol Buffers trông rất giống vậy:

```
message Person {
    required string user_name       = 1;
    optional int64  favorite_number = 2;
    repeated string interests       = 3;
}
```

Thrift và Protocol Buffers mỗi cái đều đi kèm với một công cụ sinh mã (code generation tool) nhận một định nghĩa schema như những cái được trình bày ở đây, và tạo ra các class hiện thực schema đó trong nhiều ngôn ngữ lập trình khác nhau [18]. Mã ứng dụng của bạn có thể gọi mã được sinh này để encode (mã hóa) hoặc decode (giải mã) các bản ghi (record) của schema.

Dữ liệu được mã hóa bằng schema này trông như thế nào? Gây bối rối thay, Thrift có hai định dạng binary encoding khác nhau,[^iii] lần lượt được gọi là BinaryProtocol và CompactProtocol. Hãy xem BinaryProtocol trước. Mã hóa Ví dụ 4-1 ở định dạng đó chiếm 59 byte, như được thể hiện trong Hình 4-2 [19].

_(Hình 4-2: Bản ghi ví dụ được mã hóa bằng BinaryProtocol của Thrift. Layout byte bao gồm, đối với mỗi field: một byte chú thích kiểu (type annotation), hai byte field tag (số), với các field kiểu chuỗi thì có thêm chỉ báo độ dài (length) rồi đến nội dung chuỗi mã hóa UTF-8 như "Martin", "daydreaming", "hacking"; với favoriteNumber là số nguyên 1337 được biểu diễn đầy đủ 8 byte; và một byte kết thúc struct ở cuối.)_

_**Hình 4-2. Bản ghi ví dụ được mã hóa bằng BinaryProtocol của Thrift.**_

Tương tự như Hình 4-1, mỗi field có một type annotation (chú thích kiểu, để cho biết nó là một chuỗi (string), số nguyên (integer), danh sách (list), v.v.) và, ở những chỗ cần thiết, một chỉ báo độ dài (length indication — độ dài của một chuỗi, số phần tử trong một danh sách). Các chuỗi xuất hiện trong dữ liệu ("Martin", "daydreaming", "hacking") cũng được mã hóa thành ASCII (hay đúng hơn là UTF-8), tương tự như trước.

Khác biệt lớn so với Hình 4-1 là không có tên field (field names) (userName, favoriteNumber, interests). Thay vào đó, dữ liệu được mã hóa chứa các field tag (thẻ field), là những con số (1, 2, và 3). Đó là những con số xuất hiện trong định nghĩa schema. Field tag giống như các bí danh (alias) cho các field — chúng là một cách gọn gàng để nói chúng ta đang nói về field nào, mà không phải viết rõ tên field ra.

Cách mã hóa CompactProtocol của Thrift về mặt ngữ nghĩa tương đương với BinaryProtocol, nhưng như bạn có thể thấy trong Hình 4-3, nó nén cùng lượng thông tin vào chỉ 34 byte. Nó làm được điều này bằng cách gói (pack) kiểu field và số tag vào trong một byte duy nhất, và bằng cách sử dụng số nguyên có độ dài biến thiên (variable-length integers). Thay vì dùng đủ tám byte cho số 1337, nó được mã hóa trong hai byte, với bit cao nhất (top bit) của mỗi byte được dùng để báo hiệu liệu còn byte nào nữa hay không. Điều này nghĩa là các số nằm giữa –64 và 63 được mã hóa trong một byte, các số nằm giữa –8192 và 8191 được mã hóa trong hai byte, v.v. Số càng lớn dùng càng nhiều byte.

_(Hình 4-3: Bản ghi ví dụ được mã hóa bằng CompactProtocol của Thrift. Layout byte gói kiểu field và số tag chung vào một byte, dùng số nguyên độ dài biến thiên cho 1337 (hai byte), độ dài chuỗi cũng được gói gọn, tổng cộng 34 byte.)_

_**Hình 4-3. Bản ghi ví dụ được mã hóa bằng CompactProtocol của Thrift.**_

Cuối cùng, Protocol Buffers (vốn chỉ có một định dạng binary encoding duy nhất) mã hóa cùng dữ liệu như được thể hiện trong Hình 4-4. Nó thực hiện việc gói bit (bit packing) hơi khác một chút, nhưng ngoài ra thì rất giống với CompactProtocol của Thrift. Protocol Buffers nhét vừa cùng bản ghi đó trong 33 byte.

_(Hình 4-4: Bản ghi ví dụ được mã hóa bằng Protocol Buffers. Layout byte tương tự CompactProtocol của Thrift, gói field tag và kiểu vào một byte, dùng số nguyên độ dài biến thiên, tổng cộng 33 byte.)_

_**Hình 4-4. Bản ghi ví dụ được mã hóa bằng Protocol Buffers.**_

Một chi tiết cần lưu ý: trong các schema được trình bày phía trước, mỗi field được đánh dấu hoặc là required (bắt buộc) hoặc là optional (tùy chọn), nhưng điều này không tạo ra khác biệt nào về cách field được mã hóa (không có gì trong dữ liệu nhị phân cho biết liệu một field là required hay không). Khác biệt đơn giản chỉ là required cho phép một phép kiểm tra lúc chạy (runtime check) bị fail nếu field không được thiết lập, điều này có thể hữu ích để bắt lỗi (bug).

#### Field tag và schema evolution

Trước đây chúng ta đã nói rằng các schema chắc chắn sẽ cần thay đổi theo thời gian. Chúng ta gọi đây là schema evolution (sự tiến hóa của schema). Thrift và Protocol Buffers xử lý các thay đổi schema như thế nào trong khi vẫn giữ được backward compatibility (tương thích ngược) và forward compatibility (tương thích xuôi)?

Như bạn có thể thấy từ các ví dụ, một bản ghi được mã hóa chỉ đơn giản là sự nối tiếp (concatenation) của các field được mã hóa của nó. Mỗi field được nhận diện bởi số tag của nó (các số 1, 2, 3 trong các schema mẫu) và được chú thích bằng một kiểu dữ liệu (datatype) (ví dụ: string hoặc integer). Nếu một giá trị field không được thiết lập, nó đơn giản là bị bỏ qua khỏi bản ghi được mã hóa. Từ đây bạn có thể thấy rằng field tag là tối quan trọng đối với ý nghĩa của dữ liệu được mã hóa. Bạn có thể thay đổi tên (name) của một field trong schema, vì dữ liệu được mã hóa không bao giờ tham chiếu đến tên field, nhưng bạn không thể thay đổi tag của một field, vì điều đó sẽ làm cho tất cả dữ liệu đã được mã hóa hiện có trở nên không hợp lệ (invalid).

Bạn có thể thêm các field mới vào schema, với điều kiện là bạn cho mỗi field một số tag mới. Nếu mã cũ (vốn không biết về các số tag mới mà bạn đã thêm) cố gắng đọc dữ liệu được ghi bởi mã mới, bao gồm một field mới với một số tag mà nó không nhận ra, nó có thể đơn giản là bỏ qua field đó. Chú thích kiểu dữ liệu (datatype annotation) cho phép bộ phân tích (parser) xác định nó cần bỏ qua (skip) bao nhiêu byte. Điều này duy trì forward compatibility: mã cũ có thể đọc các bản ghi được ghi bởi mã mới.

Còn backward compatibility thì sao? Miễn là mỗi field có một số tag duy nhất, mã mới luôn có thể đọc dữ liệu cũ, bởi vì các số tag vẫn có cùng ý nghĩa. Chi tiết duy nhất là nếu bạn thêm một field mới, bạn không thể làm cho nó required. Nếu bạn thêm một field và làm cho nó required, phép kiểm tra đó sẽ fail nếu mã mới đọc dữ liệu được ghi bởi mã cũ, bởi vì mã cũ sẽ không ghi field mới mà bạn đã thêm vào. Do đó, để duy trì backward compatibility, mọi field mà bạn thêm sau lần triển khai (deployment) ban đầu của schema phải là optional hoặc phải có một giá trị mặc định (default value).

Việc gỡ bỏ một field cũng giống như việc thêm một field, với các mối quan tâm về backward compatibility và forward compatibility bị đảo ngược. Điều đó nghĩa là bạn chỉ có thể gỡ bỏ một field vốn là optional (một field required thì không bao giờ có thể bị gỡ bỏ), và bạn không bao giờ có thể dùng lại cùng một số tag đó nữa (bởi vì bạn có thể vẫn còn dữ liệu được ghi ở đâu đó có chứa số tag cũ, và field đó phải bị mã mới bỏ qua).

#### Datatype và schema evolution

Còn việc thay đổi kiểu dữ liệu (datatype) của một field thì sao? Điều đó có thể khả thi — hãy kiểm tra tài liệu (documentation) để biết chi tiết — nhưng có một rủi ro là các giá trị sẽ mất độ chính xác (precision) hoặc bị cắt ngắn (truncated). Ví dụ, giả sử bạn đổi một số nguyên 32-bit thành một số nguyên 64-bit. Mã mới có thể dễ dàng đọc dữ liệu được ghi bởi mã cũ, bởi vì parser có thể điền các bit còn thiếu bằng các số không (zeros). Tuy nhiên, nếu mã cũ đọc dữ liệu được ghi bởi mã mới, mã cũ vẫn đang dùng một biến 32-bit để giữ giá trị. Nếu giá trị 64-bit được giải mã không vừa trong 32 bit, nó sẽ bị cắt ngắn (truncated).

Một chi tiết kỳ lạ của Protocol Buffers là nó không có kiểu dữ liệu danh sách (list) hay mảng (array), mà thay vào đó có một dấu hiệu repeated (lặp lại) cho các field (đây là một tùy chọn thứ ba bên cạnh required và optional). Như bạn có thể thấy trong Hình 4-4, cách mã hóa một field repeated đúng như tên gọi của nó: cùng một field tag đơn giản là xuất hiện nhiều lần trong bản ghi. Điều này có một hiệu ứng hay là việc đổi một field optional (đơn-giá-trị, single-valued) thành một field repeated (đa-giá-trị, multi-valued) là chấp nhận được. Mã mới đọc dữ liệu cũ thì thấy một danh sách có không hoặc một phần tử (tùy thuộc vào việc field đó có hiện diện hay không); mã cũ đọc dữ liệu mới thì chỉ thấy phần tử cuối cùng của danh sách.

Thrift có một kiểu dữ liệu danh sách (list) chuyên dụng, vốn được tham số hóa bằng kiểu dữ liệu của các phần tử trong danh sách. Điều này không cho phép cùng kiểu tiến hóa từ đơn-giá-trị sang đa-giá-trị như Protocol Buffers, nhưng nó có lợi thế là hỗ trợ các danh sách lồng nhau (nested lists).

[^iii]: Thực ra, nó có ba — BinaryProtocol, CompactProtocol, và DenseProtocol — mặc dù DenseProtocol chỉ được hỗ trợ bởi bản hiện thực C++, nên nó không được tính là đa-ngôn-ngữ (cross-language) [18]. Ngoài những cái đó, nó còn có hai định dạng mã hóa dựa trên JSON khác nhau [19]. Vui thật!


### Avro

Apache Avro [20] là một định dạng binary encoding (mã hóa nhị phân) khác, thú vị ở chỗ nó khác biệt so với Protocol Buffers và Thrift. Nó được khởi xướng vào năm 2009 như một dự án con (subproject) của Hadoop, do Thrift không phù hợp tốt với các trường hợp sử dụng (use case) của Hadoop [21].

Avro cũng dùng một schema (lược đồ) để đặc tả cấu trúc của dữ liệu đang được mã hóa. Nó có hai ngôn ngữ schema: một (Avro IDL) dành cho việc con người chỉnh sửa, và một (dựa trên JSON) dễ đọc bằng máy hơn.

Schema ví dụ của chúng ta, viết bằng Avro IDL, có thể trông như thế này:

```
record Person {
    string                  userName;
    union { null, long }    favoriteNumber = null;
    array<string>           interests;
}
```

Biểu diễn JSON tương đương của schema đó như sau:

```
{
    "type": "record",
    "name": "Person",
    "fields": [
        {"name": "userName",       "type": "string"},
        {"name": "favoriteNumber", "type": ["null", "long"], "default": null},
        {"name": "interests",      "type": {"type": "array", "items": "string"}}
    ]
}
```

Trước hết, hãy chú ý rằng không có số tag (tag number) nào trong schema. Nếu chúng ta mã hóa record ví dụ của mình (Example 4-1) bằng schema này, thì Avro binary encoding chỉ dài 32 byte—gọn nhất trong tất cả các kiểu mã hóa mà chúng ta đã thấy. Phân tích chi tiết chuỗi byte đã được mã hóa được trình bày trong Hình 4-5.

Nếu bạn xem xét chuỗi byte, bạn có thể thấy rằng không có gì để nhận diện các field (trường) hay kiểu dữ liệu (datatype) của chúng. Phần mã hóa đơn giản chỉ gồm các giá trị được nối lại với nhau. Một string chỉ là một tiền tố độ dài (length prefix) theo sau bởi các byte UTF-8, nhưng không có gì trong dữ liệu đã mã hóa cho bạn biết rằng đó là một string. Nó cũng có thể là một số nguyên (integer), hoặc một thứ gì đó hoàn toàn khác. Một integer được mã hóa bằng một kiểu mã hóa độ dài thay đổi (variable-length encoding) (giống như CompactProtocol của Thrift).

_(Hình 4-5: Record ví dụ được mã hóa bằng Avro.)_

Để phân tích (parse) dữ liệu nhị phân, bạn đi qua các field theo thứ tự mà chúng xuất hiện trong schema và dùng schema để cho bạn biết kiểu dữ liệu của từng field. Điều này có nghĩa là dữ liệu nhị phân chỉ có thể được giải mã (decode) một cách chính xác nếu mã (code) đọc dữ liệu đang dùng đúng chính xác cùng một schema như mã đã ghi dữ liệu. Bất kỳ sự không khớp nào trong schema giữa bên đọc (reader) và bên ghi (writer) đều sẽ dẫn đến dữ liệu bị giải mã sai.

Vậy, Avro hỗ trợ schema evolution (sự tiến hóa của schema) như thế nào?

#### The writer's schema and the reader's schema (Schema của bên ghi và schema của bên đọc)

Với Avro, khi một ứng dụng muốn mã hóa một số dữ liệu (để ghi vào một file hoặc database, để gửi qua mạng, v.v.), nó mã hóa dữ liệu bằng bất kỳ phiên bản schema nào mà nó biết đến—ví dụ, schema đó có thể đã được biên dịch (compile) vào trong ứng dụng. Đây được gọi là writer's schema (schema của bên ghi).

Khi một ứng dụng muốn giải mã một số dữ liệu (đọc nó từ một file hoặc database, nhận nó từ mạng, v.v.), nó kỳ vọng dữ liệu ở dạng một schema nào đó, được gọi là reader's schema (schema của bên đọc). Đó là schema mà mã ứng dụng đang dựa vào—mã có thể đã được sinh ra (generate) từ schema đó trong quá trình build (xây dựng) ứng dụng.

Ý tưởng then chốt với Avro là writer's schema và reader's schema không bắt buộc phải giống nhau—chúng chỉ cần tương thích (compatible). Khi dữ liệu được giải mã (đọc), thư viện Avro giải quyết các khác biệt bằng cách xem xét writer's schema và reader's schema cạnh nhau và dịch dữ liệu từ writer's schema sang reader's schema. Đặc tả (specification) Avro [20] định nghĩa chính xác cách quá trình giải quyết (resolution) này hoạt động, và nó được minh họa trong Hình 4-6.

Ví dụ, sẽ không có vấn đề gì nếu writer's schema và reader's schema có các field của chúng theo thứ tự khác nhau, bởi vì quá trình schema resolution (giải quyết schema) khớp các field theo tên field (field name). Nếu mã đọc dữ liệu gặp một field xuất hiện trong writer's schema nhưng không có trong reader's schema, thì nó bị bỏ qua. Nếu mã đọc dữ liệu kỳ vọng một field nào đó, nhưng writer's schema không chứa một field có tên đó, thì nó được điền vào bằng một giá trị mặc định (default value) được khai báo trong reader's schema.

_(Hình 4-6: Một bên đọc Avro giải quyết các khác biệt giữa writer's schema và reader's schema.)_

#### Schema evolution rules (Các quy tắc tiến hóa của schema)

Với Avro, forward compatibility (tương thích tiến) nghĩa là bạn có thể có một phiên bản mới của schema làm bên ghi và một phiên bản cũ của schema làm bên đọc. Ngược lại, backward compatibility (tương thích lùi) nghĩa là bạn có thể có một phiên bản mới của schema làm bên đọc và một phiên bản cũ làm bên ghi.

Để duy trì tính tương thích, bạn chỉ có thể thêm hoặc xóa một field có giá trị mặc định (default value). (Field `favoriteNumber` trong Avro schema của chúng ta có giá trị mặc định là `null`.) Ví dụ, giả sử bạn thêm một field có giá trị mặc định, vậy field mới này tồn tại trong schema mới nhưng không có trong schema cũ. Khi một bên đọc dùng schema mới đọc một record được ghi bằng schema cũ, giá trị mặc định được điền vào cho field bị thiếu.

Nếu bạn thêm một field không có giá trị mặc định, thì các bên đọc mới sẽ không thể đọc được dữ liệu được ghi bởi các bên ghi cũ, vậy bạn sẽ phá vỡ backward compatibility. Nếu bạn xóa một field không có giá trị mặc định, thì các bên đọc cũ sẽ không thể đọc được dữ liệu được ghi bởi các bên ghi mới, vậy bạn sẽ phá vỡ forward compatibility.

Trong một số ngôn ngữ lập trình, `null` là một giá trị mặc định chấp nhận được cho bất kỳ biến nào, nhưng điều này không đúng trong Avro: nếu bạn muốn cho phép một field được phép là `null`, bạn phải dùng một kiểu union (union type). Ví dụ, `union { null, long, string } field;` cho biết rằng `field` có thể là một số, hoặc một string, hoặc `null`. Bạn chỉ có thể dùng `null` làm giá trị mặc định nếu nó là một trong các nhánh (branch) của union.[^iv] Cách này có hơi dài dòng hơn so với việc mặc định mọi thứ đều có thể nhận `null`, nhưng nó giúp ngăn ngừa lỗi bằng cách tường minh về việc cái gì có thể và không thể là `null` [22].

Hệ quả là, Avro không có các dấu hiệu (marker) `optional` và `required` theo cách giống như Protocol Buffers và Thrift (thay vào đó nó có các kiểu union và các giá trị mặc định).

Thay đổi kiểu dữ liệu của một field là khả thi, miễn là Avro có thể chuyển đổi kiểu đó. Thay đổi tên của một field là khả thi nhưng hơi rắc rối một chút: reader's schema có thể chứa các bí danh (alias) cho tên field, vì vậy nó có thể khớp các tên field của một writer's schema cũ với các alias. Điều này có nghĩa là việc thay đổi tên field là backward compatible nhưng không forward compatible. Tương tự, việc thêm một nhánh vào một kiểu union là backward compatible nhưng không forward compatible.

#### But what is the writer's schema? (Nhưng writer's schema là gì?)

Có một câu hỏi quan trọng mà cho đến giờ chúng ta đã nói lướt qua: làm thế nào bên đọc biết được writer's schema mà một mẩu dữ liệu cụ thể đã được mã hóa bằng nó? Chúng ta không thể chỉ đính kèm toàn bộ schema với mỗi record, bởi vì schema có khả năng sẽ lớn hơn nhiều so với dữ liệu đã mã hóa, khiến cho tất cả những tiết kiệm về không gian (space) nhờ binary encoding trở nên vô ích.

Câu trả lời phụ thuộc vào bối cảnh (context) mà Avro đang được sử dụng. Để đưa ra một vài ví dụ:

File lớn với rất nhiều record

Một cách dùng phổ biến cho Avro—đặc biệt trong bối cảnh Hadoop—là để lưu trữ một file lớn chứa hàng triệu record, tất cả đều được mã hóa bằng cùng một schema. (Chúng ta sẽ thảo luận về loại tình huống này trong Chương 10.) Trong trường hợp này, bên ghi file đó chỉ cần đính kèm writer's schema một lần ở đầu file. Avro đặc tả một định dạng file (object container files) để làm việc này.

Database với các record được ghi riêng lẻ

Trong một database, các record khác nhau có thể được ghi tại các thời điểm khác nhau bằng các writer's schema khác nhau—bạn không thể giả định rằng tất cả các record sẽ có cùng một schema. Giải pháp đơn giản nhất là đính kèm một số phiên bản (version number) ở đầu mỗi record đã mã hóa, và giữ một danh sách các phiên bản schema trong database của bạn. Một bên đọc có thể lấy về một record, trích xuất số phiên bản, rồi lấy về writer's schema cho số phiên bản đó từ database. Bằng cách dùng writer's schema đó, nó có thể giải mã phần còn lại của record. (Espresso [23] hoạt động theo cách này, chẳng hạn.)

Gửi các record qua một kết nối mạng

Khi hai tiến trình (process) đang giao tiếp qua một kết nối mạng hai chiều (bidirectional network connection), chúng có thể đàm phán (negotiate) phiên bản schema khi thiết lập kết nối rồi dùng schema đó trong suốt vòng đời của kết nối. Giao thức Avro RPC (xem mục “Dataflow Through Services: REST and RPC” ở trang 131) hoạt động như thế này.

Một database chứa các phiên bản schema dù sao cũng là một thứ hữu ích để có, vì nó đóng vai trò như tài liệu (documentation) và cho bạn cơ hội kiểm tra tính tương thích của schema (schema compatibility) [24]. Làm số phiên bản, bạn có thể dùng một số nguyên tăng dần đơn giản, hoặc bạn có thể dùng một hash (giá trị băm) của schema.

#### Dynamically generated schemas (Các schema được sinh ra động)

Một ưu điểm của cách tiếp cận của Avro, so với Protocol Buffers và Thrift, là schema không chứa bất kỳ số tag nào. Nhưng tại sao điều này lại quan trọng? Vấn đề với việc giữ một vài con số trong schema là gì?

Sự khác biệt là Avro thân thiện hơn với các schema được sinh ra động (dynamically generated schemas). Ví dụ, giả sử bạn có một relational database (cơ sở dữ liệu quan hệ) mà bạn muốn dump (kết xuất) nội dung của nó ra một file, và bạn muốn dùng một định dạng nhị phân để tránh những vấn đề đã đề cập ở trên với các định dạng dạng văn bản (textual format) (JSON, CSV, SQL). Nếu bạn dùng Avro, bạn có thể khá dễ dàng sinh ra một Avro schema (ở biểu diễn JSON mà chúng ta đã thấy trước đó) từ relational schema và mã hóa nội dung của database bằng schema đó, dump tất cả ra một Avro object container file [25]. Bạn sinh ra một record schema cho mỗi bảng (table) trong database, và mỗi cột (column) trở thành một field trong record đó. Tên cột trong database ánh xạ (map) thành tên field trong Avro.

Bây giờ, nếu schema của database thay đổi (ví dụ, một bảng có một cột được thêm vào và một cột bị xóa đi), bạn chỉ cần sinh ra một Avro schema mới từ schema database đã cập nhật và xuất (export) dữ liệu trong Avro schema mới. Quá trình export dữ liệu không cần để ý gì đến sự thay đổi schema—nó chỉ đơn giản thực hiện việc chuyển đổi schema mỗi lần nó chạy. Bất kỳ ai đọc các file dữ liệu mới sẽ thấy rằng các field của record đã thay đổi, nhưng vì các field được nhận diện theo tên, writer's schema đã cập nhật vẫn có thể được khớp với reader's schema cũ.

Trái lại, nếu bạn đang dùng Thrift hoặc Protocol Buffers cho mục đích này, thì các field tag có khả năng sẽ phải được gán bằng tay: mỗi lần schema database thay đổi, một quản trị viên sẽ phải cập nhật thủ công ánh xạ từ các tên cột database sang các field tag. (Có thể tự động hóa được việc này, nhưng bộ sinh schema (schema generator) sẽ phải hết sức cẩn thận để không gán những field tag đã được dùng trước đó.) Loại schema được sinh ra động này đơn giản không phải là một mục tiêu thiết kế (design goal) của Thrift hay Protocol Buffers, trong khi nó lại là mục tiêu của Avro.

#### Code generation and dynamically typed languages (Sinh mã và các ngôn ngữ định kiểu động)

Thrift và Protocol Buffers dựa vào code generation (sinh mã): sau khi một schema đã được định nghĩa, bạn có thể sinh ra mã hiện thực schema này trong một ngôn ngữ lập trình mà bạn chọn. Điều này hữu ích trong các ngôn ngữ định kiểu tĩnh (statically typed language) như Java, C++, hoặc C#, bởi vì nó cho phép dùng các cấu trúc hiệu quả trong bộ nhớ (in-memory) cho dữ liệu đã giải mã, và nó cho phép kiểm tra kiểu (type checking) và tự động hoàn thành (autocompletion) trong các IDE khi viết các chương trình truy cập các cấu trúc dữ liệu đó.

Trong các ngôn ngữ lập trình định kiểu động (dynamically typed language) như JavaScript, Ruby, hoặc Python, việc sinh mã không có nhiều ý nghĩa, vì không có trình kiểm tra kiểu lúc biên dịch (compile-time type checker) nào cần phải thỏa mãn. Việc sinh mã thường bị nhìn nhận không mấy thiện cảm trong các ngôn ngữ này, vì lẽ ra chúng tránh một bước biên dịch (compilation) tường minh. Hơn nữa, trong trường hợp một schema được sinh ra động (chẳng hạn một Avro schema được sinh ra từ một bảng database), việc sinh mã là một trở ngại không cần thiết để đi đến được với dữ liệu.

Avro cung cấp tùy chọn sinh mã cho các ngôn ngữ lập trình định kiểu tĩnh, nhưng nó cũng có thể được dùng tốt như vậy mà không cần bất kỳ việc sinh mã nào. Nếu bạn có một object container file (vốn nhúng sẵn writer's schema), bạn chỉ cần mở nó bằng thư viện Avro và xem dữ liệu theo cùng cách như bạn có thể xem một file JSON. File này tự mô tả (self-describing) vì nó bao gồm tất cả metadata (siêu dữ liệu) cần thiết.

Tính chất này đặc biệt hữu ích khi kết hợp với các ngôn ngữ xử lý dữ liệu định kiểu động (dynamically typed data processing language) như Apache Pig [26]. Trong Pig, bạn chỉ cần mở một số file Avro, bắt đầu phân tích chúng, và ghi các tập dữ liệu phái sinh (derived dataset) ra các file đầu ra ở định dạng Avro mà thậm chí không cần nghĩ về các schema.

[^iv]: Để cho chính xác, giá trị mặc định phải thuộc kiểu của nhánh đầu tiên của union, mặc dù đây là một hạn chế đặc thù của Avro, không phải là một đặc tính chung của các kiểu union.


### Ưu điểm của Schema (The Merits of Schemas)

Như chúng ta đã thấy, Protocol Buffers, Thrift và Avro đều dùng một schema để mô tả định dạng binary encoding (mã hóa nhị phân). Ngôn ngữ schema của chúng đơn giản hơn nhiều so với XML Schema hay JSON Schema, vốn hỗ trợ các quy tắc kiểm tra (validation) chi tiết hơn nhiều (ví dụ: "giá trị chuỗi (string) của trường này phải khớp với biểu thức chính quy (regular expression) này" hoặc "giá trị số nguyên (integer) của trường này phải nằm trong khoảng từ 0 đến 100"). Vì Protocol Buffers, Thrift và Avro đơn giản hơn để triển khai (implement) và đơn giản hơn để sử dụng, nên chúng đã phát triển để hỗ trợ một phạm vi khá rộng các ngôn ngữ lập trình.

Các ý tưởng làm nền tảng cho những kiểu mã hóa (encoding) này hoàn toàn không phải là mới. Ví dụ, chúng có nhiều điểm chung với ASN.1, một ngôn ngữ định nghĩa schema lần đầu được chuẩn hóa vào năm 1984 [27]. Nó được dùng để định nghĩa nhiều giao thức mạng (network protocol) khác nhau, và binary encoding của nó (DER) vẫn còn được dùng để mã hóa các chứng chỉ SSL (X.509), chẳng hạn [28]. ASN.1 hỗ trợ schema evolution (sự tiến hóa của schema) bằng cách dùng số tag (tag number), tương tự như Protocol Buffers và Thrift [29]. Tuy nhiên, nó cũng rất phức tạp và có tài liệu kém, nên ASN.1 có lẽ không phải là một lựa chọn tốt cho các ứng dụng mới.

Nhiều hệ thống dữ liệu cũng triển khai một dạng binary encoding độc quyền (proprietary) nào đó cho dữ liệu của chúng. Ví dụ, hầu hết các cơ sở dữ liệu quan hệ (relational database) đều có một giao thức mạng mà qua đó bạn có thể gửi các truy vấn (query) tới cơ sở dữ liệu và nhận lại các phản hồi (response). Các giao thức đó nhìn chung là đặc thù cho một cơ sở dữ liệu cụ thể, và nhà cung cấp cơ sở dữ liệu sẽ cung cấp một driver (trình điều khiển) (ví dụ: dùng API ODBC hoặc JDBC) để decode (giải mã) các phản hồi từ giao thức mạng của cơ sở dữ liệu thành các cấu trúc dữ liệu trong bộ nhớ (in-memory data structure).

Vậy nên, chúng ta có thể thấy rằng mặc dù các định dạng dữ liệu dạng văn bản (textual data format) như JSON, XML và CSV được sử dụng rộng rãi, các binary encoding dựa trên schema cũng là một lựa chọn khả thi. Chúng có một số tính chất hay:

- Chúng có thể nhỏ gọn hơn nhiều so với các biến thể "binary JSON" khác nhau, vì chúng có thể bỏ qua tên trường (field name) khỏi dữ liệu đã được mã hóa.
- Schema là một dạng tài liệu (documentation) có giá trị, và vì schema là bắt buộc để decode, nên bạn có thể chắc chắn rằng nó được cập nhật (whereas tài liệu được duy trì thủ công có thể dễ dàng sai lệch so với thực tế).
- Việc giữ một cơ sở dữ liệu các schema cho phép bạn kiểm tra forward và backward compatibility (tính tương thích tiến và lùi) của các thay đổi schema, trước khi bất cứ thứ gì được triển khai (deploy).
- Đối với người dùng các ngôn ngữ lập trình định kiểu tĩnh (statically typed programming language), khả năng sinh code (generate code) từ schema là hữu ích, vì nó cho phép kiểm tra kiểu (type checking) tại thời điểm biên dịch (compile time).

Tóm lại, schema evolution cho phép cùng một loại linh hoạt như các cơ sở dữ liệu JSON không-schema (schemaless)/schema-on-read (schema-khi-đọc) cung cấp (xem "Schema flexibility in the document model" ở trang 39), đồng thời cũng cung cấp các đảm bảo tốt hơn về dữ liệu của bạn và công cụ (tooling) tốt hơn.


## Modes of Dataflow (Các chế độ luồng dữ liệu)

Ở đầu chương này, chúng ta đã nói rằng bất cứ khi nào bạn muốn gửi một số dữ liệu đến một process (tiến trình) khác mà bạn không chia sẻ bộ nhớ chung với nó — ví dụ, bất cứ khi nào bạn muốn gửi dữ liệu qua mạng hoặc ghi dữ liệu ra một file — bạn cần encode (mã hóa) dữ liệu đó thành một chuỗi byte. Sau đó chúng ta đã thảo luận về nhiều encoding (cách mã hóa) khác nhau để làm việc này. Chúng ta đã nói về forward và backward compatibility (tương thích xuôi và tương thích ngược), vốn rất quan trọng đối với evolvability (khả năng tiến hóa — làm cho việc thay đổi trở nên dễ dàng bằng cách cho phép bạn nâng cấp các phần khác nhau của hệ thống một cách độc lập, mà không phải thay đổi mọi thứ cùng một lúc). Compatibility (tính tương thích) là một mối quan hệ giữa một process encode dữ liệu và một process khác decode (giải mã) dữ liệu đó.

Đó là một ý tưởng khá trừu tượng — có nhiều cách để dữ liệu có thể chảy (flow) từ process này sang process khác. Ai encode dữ liệu, và ai decode nó? Trong phần còn lại của chương này, chúng ta sẽ khám phá một số cách phổ biến nhất mà dữ liệu chảy giữa các process:

- Qua databases (cơ sở dữ liệu) (xem “Dataflow Through Databases” ở trang 129)
- Qua service calls (lời gọi dịch vụ) (xem “Dataflow Through Services: REST and RPC” ở trang 131)
- Qua asynchronous message passing (truyền thông điệp bất đồng bộ) (xem “Message-Passing Dataflow” ở trang 136)

### Dataflow Through Databases (Luồng dữ liệu qua databases)

Trong một database, process ghi vào database sẽ encode dữ liệu, và process đọc từ database sẽ decode dữ liệu đó. Có thể chỉ có một process duy nhất truy cập database, trong trường hợp đó reader (bên đọc) đơn giản chỉ là một phiên bản về sau của cùng một process — trong trường hợp đó bạn có thể nghĩ về việc lưu trữ một thứ gì đó trong database như là việc gửi một thông điệp đến chính bạn trong tương lai.

Backward compatibility rõ ràng là cần thiết ở đây; nếu không thì bạn-trong-tương-lai sẽ không thể decode được những gì mà bạn đã ghi trước đó.

Nói chung, việc nhiều process khác nhau cùng truy cập một database tại cùng một thời điểm là điều phổ biến. Những process đó có thể là một vài ứng dụng hoặc dịch vụ khác nhau, hoặc chúng có thể đơn giản chỉ là một vài instance (thể hiện) của cùng một dịch vụ (chạy song song nhằm mục đích scalability — khả năng mở rộng, hoặc fault tolerance — khả năng chịu lỗi). Dù theo cách nào đi nữa, trong một môi trường nơi ứng dụng đang thay đổi, rất có khả năng là một số process truy cập database sẽ đang chạy code mới hơn còn một số sẽ đang chạy code cũ hơn — ví dụ vì một phiên bản mới hiện đang được triển khai trong một rolling upgrade (nâng cấp lăn dần), nên một số instance đã được cập nhật trong khi những instance khác thì chưa.

Điều này có nghĩa là một giá trị trong database có thể được ghi bởi một phiên bản code mới hơn, và sau đó được đọc bởi một phiên bản code cũ hơn vẫn đang còn chạy. Vì vậy, forward compatibility cũng thường được yêu cầu đối với databases.

Tuy nhiên, có thêm một vướng mắc nữa. Giả sử bạn thêm một field (trường) vào schema của một record (bản ghi), và code mới hơn ghi một giá trị cho field mới đó vào database. Tiếp đó, một phiên bản code cũ hơn (chưa biết gì về field mới này) đọc record đó, cập nhật nó, rồi ghi nó trở lại. Trong tình huống này, hành vi mong muốn thường là code cũ giữ nguyên vẹn field mới, ngay cả khi nó không thể diễn giải được field đó.

Các định dạng encoding đã thảo luận trước đó có hỗ trợ việc bảo toàn các field chưa biết như vậy, nhưng đôi khi bạn cần phải cẩn thận ở mức ứng dụng (application level), như minh họa trong Figure 4-7. Ví dụ, nếu bạn decode một giá trị trong database thành các model object (đối tượng mô hình) trong ứng dụng, và sau đó reencode (mã hóa lại) các model object ấy, thì field chưa biết có thể bị mất trong quá trình chuyển đổi đó. Giải quyết vấn đề này không phải là một bài toán khó; bạn chỉ cần ý thức được về nó.

_(Hình 4-7: Khi một phiên bản cũ hơn của ứng dụng cập nhật dữ liệu vốn đã được ghi trước đó bởi một phiên bản mới hơn của ứng dụng, dữ liệu có thể bị mất nếu bạn không cẩn thận.)_

Figure 4-7. Khi một phiên bản cũ hơn của ứng dụng cập nhật dữ liệu vốn đã được ghi trước đó bởi một phiên bản mới hơn của ứng dụng, dữ liệu có thể bị mất nếu bạn không cẩn thận.

#### Different values written at different times (Các giá trị khác nhau được ghi vào những thời điểm khác nhau)

Một database nói chung cho phép bất kỳ giá trị nào cũng có thể được cập nhật vào bất kỳ thời điểm nào. Điều này có nghĩa là bên trong một database duy nhất, bạn có thể có một số giá trị được ghi cách đây năm mili-giây, và một số giá trị được ghi cách đây năm năm.

Khi bạn triển khai một phiên bản mới của ứng dụng (ít nhất là đối với một ứng dụng phía server), bạn có thể thay thế hoàn toàn phiên bản cũ bằng phiên bản mới chỉ trong vòng vài phút. Điều tương tự lại không đúng đối với nội dung của database: dữ liệu năm năm tuổi sẽ vẫn còn ở đó, trong encoding nguyên thủy, trừ khi kể từ đó bạn đã ghi đè nó một cách tường minh. Nhận định này đôi khi được tóm gọn lại thành câu *data outlives code* (dữ liệu sống lâu hơn code).

Việc ghi lại (rewriting), tức migrating (di trú), dữ liệu sang một schema mới chắc chắn là khả thi, nhưng đó là một việc tốn kém để thực hiện trên một tập dữ liệu lớn, nên hầu hết các database tránh làm việc này nếu có thể. Hầu hết các relational database (cơ sở dữ liệu quan hệ) cho phép những thay đổi schema đơn giản, chẳng hạn như thêm một cột mới với giá trị mặc định là null, mà không cần ghi lại dữ liệu hiện có.[^v] Khi một hàng cũ được đọc, database sẽ điền null vào bất kỳ cột nào bị thiếu trong dữ liệu đã được encode trên đĩa. Espresso, document database (cơ sở dữ liệu tài liệu) của LinkedIn, dùng Avro cho việc lưu trữ, cho phép nó sử dụng các quy tắc schema evolution của Avro [23].

Schema evolution như vậy cho phép toàn bộ database trông như thể nó đã được encode với một schema duy nhất, ngay cả khi phần lưu trữ bên dưới có thể chứa các record được encode với nhiều phiên bản lịch sử khác nhau của schema.

#### Archival storage (Lưu trữ dạng lưu trữ dài hạn)

Có lẽ thi thoảng bạn chụp một snapshot (ảnh chụp nhanh) của database, chẳng hạn nhằm mục đích backup (sao lưu) hoặc để nạp vào một data warehouse (kho dữ liệu) (xem “Data Warehousing” ở trang 91). Trong trường hợp này, bản dump dữ liệu thường sẽ được encode bằng schema mới nhất, ngay cả khi encoding nguyên thủy trong database nguồn chứa một hỗn hợp các phiên bản schema từ những thời kỳ khác nhau. Vì dù sao thì bạn cũng đang sao chép dữ liệu, nên bạn cũng có thể tranh thủ encode bản sao của dữ liệu một cách nhất quán.

Vì bản dump dữ liệu được ghi trong một lượt và sau đó là immutable (bất biến — không thể thay đổi), nên những định dạng như Avro object container file (tệp container đối tượng Avro) rất phù hợp. Đây cũng là một cơ hội tốt để encode dữ liệu theo một định dạng column-oriented (định hướng cột) thân thiện với phân tích (analytics-friendly) chẳng hạn như Parquet (xem “Column Compression” ở trang 97).

Trong Chapter 10 (Chương 10), chúng ta sẽ nói nhiều hơn về việc sử dụng dữ liệu trong archival storage.

[^v]: Ngoại trừ MySQL, vốn thường ghi lại toàn bộ một bảng dù điều đó không thực sự cần thiết, như đã đề cập trong “Schema flexibility in the document model” ở trang 39.


### Dataflow Through Services: REST and RPC (Luồng dữ liệu qua các dịch vụ: REST và RPC)

Khi bạn có các tiến trình (process) cần giao tiếp qua mạng, có một vài cách khác nhau để sắp xếp việc giao tiếp đó. Cách sắp xếp phổ biến nhất là có hai vai trò: client (máy/chương trình khách) và server (máy/chương trình chủ). Các server phơi bày (expose) một API qua mạng, và các client có thể kết nối tới các server để gửi yêu cầu (request) tới API đó. API mà server phơi bày được gọi là một service (dịch vụ).

Web hoạt động theo cách này: các client (trình duyệt web) gửi yêu cầu tới các web server, gửi các yêu cầu GET để tải xuống HTML, CSS, JavaScript, hình ảnh, v.v., và gửi các yêu cầu POST để gửi dữ liệu lên server. API bao gồm một tập hợp các giao thức (protocol) và định dạng dữ liệu được chuẩn hóa (HTTP, URL, SSL/TLS, HTML, v.v.). Bởi vì các trình duyệt web, các web server, và những người viết website hầu hết đều thống nhất với nhau về các chuẩn này, nên bạn có thể dùng bất kỳ trình duyệt web nào để truy cập bất kỳ website nào (ít nhất là về mặt lý thuyết!).

Trình duyệt web không phải là loại client duy nhất. Ví dụ, một native app (ứng dụng gốc) chạy trên một thiết bị di động hoặc một máy tính để bàn cũng có thể gửi các yêu cầu mạng tới một server, và một ứng dụng JavaScript phía client chạy bên trong một trình duyệt web có thể dùng XMLHttpRequest để trở thành một HTTP client (kỹ thuật này được gọi là Ajax [30]). Trong trường hợp này, phản hồi của server thường không phải là HTML để hiển thị cho con người xem, mà là dữ liệu ở một dạng encoding (mã hóa) thuận tiện cho việc xử lý tiếp theo bởi mã ứng dụng phía client (chẳng hạn như JSON). Mặc dù HTTP có thể được dùng làm giao thức truyền tải (transport protocol), nhưng API được hiện thực ở phía trên nó là đặc thù theo ứng dụng (application-specific), và client cùng server cần thống nhất với nhau về các chi tiết của API đó.

Hơn nữa, bản thân một server cũng có thể là một client tới một dịch vụ khác (ví dụ, một web app server điển hình đóng vai trò là client tới một cơ sở dữ liệu). Cách tiếp cận này thường được dùng để phân rã một ứng dụng lớn thành các dịch vụ nhỏ hơn theo từng mảng chức năng, sao cho một dịch vụ gửi yêu cầu tới một dịch vụ khác khi nó cần một số chức năng hoặc dữ liệu từ dịch vụ kia. Cách xây dựng ứng dụng này theo truyền thống được gọi là kiến trúc hướng dịch vụ (service-oriented architecture, SOA), gần đây hơn được tinh chỉnh và đổi tên thành kiến trúc microservices [31, 32].

Theo một số cách nào đó, các dịch vụ tương tự như các cơ sở dữ liệu: chúng thường cho phép các client gửi và truy vấn dữ liệu. Tuy nhiên, trong khi các cơ sở dữ liệu cho phép thực hiện các truy vấn tùy ý bằng các ngôn ngữ truy vấn (query language) mà chúng ta đã thảo luận ở Chương 2, thì các dịch vụ lại phơi bày một API đặc thù theo ứng dụng (application-specific) chỉ cho phép các đầu vào và đầu ra đã được định trước bởi logic nghiệp vụ (business logic, tức mã ứng dụng) của dịch vụ [33]. Hạn chế này mang lại một mức độ đóng gói (encapsulation): các dịch vụ có thể áp đặt các giới hạn chi tiết về việc client được phép và không được phép làm gì.

Một mục tiêu thiết kế then chốt của một kiến trúc hướng dịch vụ/microservices là làm cho ứng dụng dễ thay đổi và bảo trì hơn bằng cách làm cho các dịch vụ có thể được triển khai (deploy) và tiến hóa (evolve) một cách độc lập. Ví dụ, mỗi dịch vụ nên được sở hữu bởi một nhóm (team), và nhóm đó nên có thể phát hành các phiên bản mới của dịch vụ một cách thường xuyên, mà không phải phối hợp với các nhóm khác. Nói cách khác, chúng ta nên dự liệu rằng các phiên bản cũ và mới của các server và client sẽ chạy cùng một lúc, và do đó dữ liệu encoding được dùng bởi các server và client phải tương thích qua các phiên bản của API dịch vụ—chính xác là điều mà chúng ta đã và đang bàn tới trong chương này.

#### Web services (Dịch vụ web)

Khi HTTP được dùng làm giao thức nền tảng để giao tiếp với dịch vụ, nó được gọi là một web service (dịch vụ web). Đây có lẽ là một cách gọi hơi sai, bởi vì các web service không chỉ được dùng trên web, mà còn trong vài bối cảnh khác nhau. Ví dụ:

1. Một ứng dụng client chạy trên thiết bị của người dùng (ví dụ, một native app trên một thiết bị di động, hoặc một web app JavaScript dùng Ajax) gửi các yêu cầu tới một dịch vụ qua HTTP. Các yêu cầu này thường đi qua internet công cộng.
2. Một dịch vụ gửi các yêu cầu tới một dịch vụ khác được sở hữu bởi cùng một tổ chức, thường nằm trong cùng một datacenter (trung tâm dữ liệu), như một phần của kiến trúc hướng dịch vụ/microservices. (Phần mềm hỗ trợ kiểu trường hợp sử dụng này đôi khi được gọi là middleware.)
3. Một dịch vụ gửi các yêu cầu tới một dịch vụ được sở hữu bởi một tổ chức khác, thường là qua internet. Cách này được dùng để trao đổi dữ liệu giữa các hệ thống backend của các tổ chức khác nhau. Loại này bao gồm các API công khai (public API) được cung cấp bởi các dịch vụ trực tuyến, chẳng hạn như các hệ thống xử lý thẻ tín dụng, hoặc OAuth dùng cho việc chia sẻ quyền truy cập dữ liệu người dùng.

Có hai cách tiếp cận phổ biến đối với các web service: REST và SOAP. Chúng gần như đối lập hoàn toàn về mặt triết lý, và thường là chủ đề của những cuộc tranh luận nảy lửa giữa những người ủng hộ mỗi bên.[^vi]

REST không phải là một giao thức, mà là một triết lý thiết kế xây dựng dựa trên các nguyên tắc của HTTP [34, 35]. Nó nhấn mạnh vào các định dạng dữ liệu đơn giản, dùng các URL để định danh các tài nguyên (resource) và dùng các tính năng của HTTP cho việc kiểm soát bộ nhớ đệm (cache control), xác thực (authentication), và thương lượng kiểu nội dung (content type negotiation). REST đã ngày càng phổ biến so với SOAP, ít nhất là trong bối cảnh tích hợp dịch vụ giữa các tổ chức (cross-organizational service integration) [36], và thường gắn liền với microservices [31]. Một API được thiết kế theo các nguyên tắc của REST được gọi là RESTful.

Ngược lại, SOAP là một giao thức dựa trên XML để thực hiện các yêu cầu API qua mạng.[^vii] Mặc dù nó phổ biến nhất khi dùng trên HTTP, nó nhắm tới việc độc lập với HTTP và tránh dùng hầu hết các tính năng của HTTP. Thay vào đó, nó đi kèm với một mớ tiêu chuẩn liên quan đồ sộ và phức tạp (framework dịch vụ web, được biết đến với tên WS-*) bổ sung nhiều tính năng khác nhau [37].

API của một web service SOAP được mô tả bằng một ngôn ngữ dựa trên XML gọi là Web Services Description Language, hay WSDL. WSDL cho phép sinh mã (code generation) để một client có thể truy cập một dịch vụ từ xa bằng các lớp (class) và lời gọi phương thức (method call) cục bộ (những thứ này được encode thành các thông điệp XML và được decode trở lại bởi framework). Điều này hữu ích trong các ngôn ngữ lập trình kiểu tĩnh (statically typed), nhưng kém hữu ích hơn trong các ngôn ngữ kiểu động (dynamically typed) (xem mục "Code generation and dynamically typed languages" ở trang 127).

Vì WSDL không được thiết kế để con người đọc được, và vì các thông điệp SOAP thường quá phức tạp để dựng bằng tay, nên những người dùng SOAP phụ thuộc rất nhiều vào sự hỗ trợ của công cụ, việc sinh mã, và các IDE [38]. Đối với những người dùng các ngôn ngữ lập trình không được các nhà cung cấp (vendor) SOAP hỗ trợ, việc tích hợp với các dịch vụ SOAP là khó khăn.

Mặc dù SOAP và các phần mở rộng đa dạng của nó bề ngoài có vẻ đã được chuẩn hóa, khả năng tương tác (interoperability) giữa các bản hiện thực của các nhà cung cấp khác nhau thường gây ra vấn đề [39]. Vì tất cả những lý do này, mặc dù SOAP vẫn còn được dùng ở nhiều doanh nghiệp lớn, nó đã mất đi sự ưa chuộng ở hầu hết các công ty nhỏ hơn.

Các API RESTful có xu hướng ưa chuộng các cách tiếp cận đơn giản hơn, thường liên quan đến việc sinh mã và công cụ tự động hóa ít hơn. Một định dạng định nghĩa như OpenAPI, còn được biết đến với tên Swagger [40], có thể được dùng để mô tả các API RESTful và tạo ra tài liệu (documentation).

#### The problems with remote procedure calls (RPCs) (Những vấn đề của lời gọi thủ tục từ xa)

Các web service chỉ là hiện thân mới nhất trong một chuỗi dài các công nghệ để thực hiện các yêu cầu API qua mạng, nhiều công nghệ trong số đó đã nhận được rất nhiều sự cường điệu (hype) nhưng lại có những vấn đề nghiêm trọng. Enterprise JavaBeans (EJB) và Remote Method Invocation (RMI) của Java bị giới hạn chỉ trong Java. Distributed Component Object Model (DCOM) bị giới hạn trong các nền tảng của Microsoft. Common Object Request Broker Architecture (CORBA) thì phức tạp quá mức, và không cung cấp khả năng tương thích lùi (backward compatibility) hay tương thích tiến (forward compatibility) [41].

Tất cả những công nghệ này đều dựa trên ý tưởng về một remote procedure call (RPC, lời gọi thủ tục từ xa), thứ đã tồn tại từ những năm 1970 [42]. Mô hình RPC cố làm cho một yêu cầu tới một dịch vụ mạng từ xa trông giống hệt như việc gọi một hàm (function) hoặc phương thức (method) trong ngôn ngữ lập trình của bạn, bên trong cùng một tiến trình (sự trừu tượng hóa này được gọi là location transparency, tức tính trong suốt về vị trí).

Mặc dù RPC ban đầu trông có vẻ tiện lợi, cách tiếp cận này về bản chất có khiếm khuyết [43, 44]. Một yêu cầu mạng rất khác với một lời gọi hàm cục bộ:

- Một lời gọi hàm cục bộ là có thể dự đoán được và hoặc là thành công hoặc là thất bại, chỉ phụ thuộc vào các tham số nằm trong tầm kiểm soát của bạn. Một yêu cầu mạng là không thể dự đoán được: yêu cầu hoặc phản hồi có thể bị mất do một vấn đề mạng, hoặc máy ở xa có thể chậm hoặc không khả dụng, và những vấn đề như vậy hoàn toàn nằm ngoài tầm kiểm soát của bạn. Các vấn đề mạng là chuyện thường xảy ra, nên bạn phải lường trước chúng, ví dụ bằng cách thử lại (retry) một yêu cầu đã thất bại.
- Một lời gọi hàm cục bộ hoặc là trả về một kết quả, hoặc là ném ra một ngoại lệ (exception), hoặc là không bao giờ trả về (vì nó rơi vào một vòng lặp vô hạn hoặc tiến trình bị sập). Một yêu cầu mạng có thêm một kết cục khả dĩ khác: nó có thể trả về mà không có kết quả, do quá thời gian chờ (timeout). Trong trường hợp đó, bạn đơn giản là không biết chuyện gì đã xảy ra: nếu bạn không nhận được phản hồi từ dịch vụ ở xa, bạn không có cách nào để biết liệu yêu cầu có đến nơi hay không. (Chúng ta sẽ thảo luận vấn đề này chi tiết hơn ở Chương 8.)
- Nếu bạn thử lại một yêu cầu mạng đã thất bại, có thể xảy ra trường hợp là các yêu cầu thực ra đang đến nơi, và chỉ có các phản hồi là bị mất. Trong trường hợp đó, việc thử lại sẽ khiến hành động được thực hiện nhiều lần, trừ khi bạn xây dựng một cơ chế khử trùng lặp (deduplication, hay idempotence — tính lũy đẳng) vào trong giao thức. Các lời gọi hàm cục bộ không có vấn đề này. (Chúng ta sẽ thảo luận idempotence chi tiết hơn ở Chương 11.)
- Mỗi lần bạn gọi một hàm cục bộ, nó thường mất khoảng cùng một khoảng thời gian để thực thi. Một yêu cầu mạng thì chậm hơn nhiều so với một lời gọi hàm, và độ trễ (latency) của nó cũng biến thiên rất lớn: vào những lúc thuận lợi nó có thể hoàn thành trong chưa đầy một mili-giây, nhưng khi mạng bị tắc nghẽn hoặc dịch vụ ở xa bị quá tải thì nó có thể mất nhiều giây để làm chính xác cùng một việc đó.
- Khi bạn gọi một hàm cục bộ, bạn có thể truyền cho nó các tham chiếu (reference, tức con trỏ/pointer) tới các đối tượng trong bộ nhớ cục bộ một cách hiệu quả. Khi bạn thực hiện một yêu cầu mạng, tất cả các tham số đó cần được encode thành một chuỗi byte có thể gửi qua mạng. Điều đó ổn nếu các tham số là các kiểu nguyên thủy (primitive) như số hoặc chuỗi, nhưng nhanh chóng trở nên rắc rối với các đối tượng lớn hơn.
- Client và dịch vụ có thể được hiện thực bằng các ngôn ngữ lập trình khác nhau, nên framework RPC phải dịch các kiểu dữ liệu (datatype) từ ngôn ngữ này sang ngôn ngữ khác. Việc này có thể trở nên xấu xí, vì không phải mọi ngôn ngữ đều có cùng các kiểu—hãy nhớ lại các vấn đề của JavaScript với các số lớn hơn 2⁵³, chẳng hạn (xem mục "JSON, XML, and Binary Variants" ở trang 114). Vấn đề này không tồn tại trong một tiến trình đơn lẻ được viết bằng một ngôn ngữ đơn lẻ.

Tất cả những yếu tố này có nghĩa là việc cố làm cho một dịch vụ từ xa trông quá giống với một đối tượng cục bộ trong ngôn ngữ lập trình của bạn là vô nghĩa, bởi vì về bản chất nó là một thứ khác hẳn. Một phần sức hấp dẫn của REST là nó không cố che giấu sự thật rằng nó là một giao thức mạng (mặc dù điều này dường như không ngăn được người ta xây dựng các thư viện RPC ở phía trên REST).

#### Current directions for RPC (Các hướng đi hiện tại cho RPC)

Bất chấp tất cả những vấn đề này, RPC sẽ không biến mất. Nhiều framework RPC khác nhau đã được xây dựng ở phía trên tất cả các encoding được nhắc đến trong chương này: ví dụ, Thrift và Avro đi kèm hỗ trợ RPC tích hợp sẵn, gRPC là một bản hiện thực RPC sử dụng Protocol Buffers, Finagle cũng dùng Thrift, và Rest.li dùng JSON trên HTTP.

Thế hệ framework RPC mới này tường minh hơn về sự thật rằng một yêu cầu từ xa là khác với một lời gọi hàm cục bộ. Ví dụ, Finagle và Rest.li dùng các future (promise) để đóng gói các hành động bất đồng bộ (asynchronous) có thể thất bại. Các future cũng đơn giản hóa những tình huống mà bạn cần thực hiện các yêu cầu tới nhiều dịch vụ một cách song song, và kết hợp các kết quả của chúng [45]. gRPC hỗ trợ các stream (luồng), trong đó một lời gọi không chỉ bao gồm một yêu cầu và một phản hồi, mà là một loạt các yêu cầu và phản hồi theo thời gian [46].

Một số trong các framework này cũng cung cấp service discovery (khám phá dịch vụ)—tức là, cho phép một client tìm ra ở địa chỉ IP và số cổng (port) nào thì nó có thể tìm thấy một dịch vụ cụ thể. Chúng ta sẽ quay lại chủ đề này ở mục "Request Routing" ở trang 214.

Các giao thức RPC tùy biến (custom) với một định dạng binary encoding (mã hóa nhị phân) có thể đạt được hiệu năng tốt hơn so với một thứ chung chung như JSON trên REST. Tuy nhiên, một API RESTful có những lợi thế đáng kể khác: nó tốt cho việc thử nghiệm (experimentation) và gỡ lỗi (debugging) (bạn có thể đơn giản là thực hiện các yêu cầu tới nó bằng một trình duyệt web hoặc công cụ dòng lệnh curl, mà không cần sinh mã hay cài đặt phần mềm nào), nó được hỗ trợ bởi tất cả các ngôn ngữ lập trình và nền tảng chính dòng (mainstream), và có một hệ sinh thái công cụ khổng lồ sẵn có (các server, cache, bộ cân bằng tải/load balancer, proxy, tường lửa/firewall, công cụ giám sát/monitoring, công cụ gỡ lỗi, công cụ kiểm thử, v.v.).

Vì những lý do này, REST có vẻ là phong cách chủ đạo cho các API công khai. Trọng tâm chính của các framework RPC là các yêu cầu giữa các dịch vụ được sở hữu bởi cùng một tổ chức, thường là trong cùng một datacenter.

#### Data encoding and evolution for RPC (Encoding dữ liệu và sự tiến hóa cho RPC)

Để có khả năng tiến hóa (evolvability), điều quan trọng là các client và server RPC có thể được thay đổi và triển khai một cách độc lập. So với dữ liệu chảy qua các cơ sở dữ liệu (như đã được mô tả ở mục trước), trong trường hợp luồng dữ liệu qua các dịch vụ chúng ta có thể đưa ra một giả định đơn giản hóa: hợp lý khi giả định rằng tất cả các server sẽ được cập nhật trước, và tất cả các client được cập nhật sau. Do đó, bạn chỉ cần tương thích lùi (backward compatibility) đối với các yêu cầu, và tương thích tiến (forward compatibility) đối với các phản hồi.

Các thuộc tính tương thích lùi và tương thích tiến của một lược đồ (scheme) RPC được kế thừa từ bất kỳ encoding nào mà nó sử dụng:

- Thrift, gRPC (Protocol Buffers), và Avro RPC có thể được tiến hóa theo các quy tắc tương thích của định dạng encoding tương ứng.
- Trong SOAP, các yêu cầu và phản hồi được đặc tả bằng các schema XML. Những schema này có thể được tiến hóa, nhưng có một số cạm bẫy tinh vi [47].
- Các API RESTful phổ biến nhất là dùng JSON (không có một schema được đặc tả một cách hình thức) cho các phản hồi, và JSON hoặc các tham số yêu cầu được mã hóa kiểu URI/form (URI-encoded/form-encoded) cho các yêu cầu. Việc thêm các tham số yêu cầu tùy chọn (optional) và thêm các trường (field) mới vào các đối tượng phản hồi thường được coi là những thay đổi duy trì được tính tương thích.

Tính tương thích của dịch vụ trở nên khó khăn hơn bởi thực tế là RPC thường được dùng cho việc giao tiếp xuyên qua các ranh giới tổ chức, nên nhà cung cấp một dịch vụ thường không có quyền kiểm soát đối với các client của nó và không thể buộc chúng nâng cấp. Do đó, tính tương thích cần được duy trì trong một thời gian dài, có lẽ là vô thời hạn. Nếu một thay đổi phá vỡ tính tương thích là cần thiết, nhà cung cấp dịch vụ thường rốt cuộc phải duy trì nhiều phiên bản của API dịch vụ song song với nhau.

Không có sự đồng thuận nào về việc đánh phiên bản API (API versioning) nên hoạt động ra sao (tức là, làm thế nào một client có thể chỉ ra phiên bản nào của API mà nó muốn dùng [48]). Đối với các API RESTful, các cách tiếp cận phổ biến là dùng một số phiên bản trong URL hoặc trong HTTP Accept header. Đối với các dịch vụ dùng API key để định danh một client cụ thể, một lựa chọn khác là lưu trữ phiên bản API mà client yêu cầu trên server và cho phép cập nhật việc lựa chọn phiên bản này thông qua một giao diện quản trị riêng biệt [49].

[^vi]: Ngay cả bên trong mỗi phe cũng có rất nhiều cuộc tranh cãi. Ví dụ, HATEOAS (hypermedia as the engine of application state — siêu phương tiện như là động cơ của trạng thái ứng dụng), thường khơi mào các cuộc thảo luận [35].
[^vii]: Bất chấp sự tương đồng của các từ viết tắt, SOAP không phải là một yêu cầu bắt buộc đối với SOA. SOAP là một công nghệ cụ thể, trong khi SOA là một cách tiếp cận chung để xây dựng các hệ thống.


### Message-Passing Dataflow (Luồng dữ liệu kiểu truyền thông điệp)

Chúng ta đã và đang xem xét những cách khác nhau mà dữ liệu được encode chảy từ một process (tiến trình) này sang một process khác. Cho đến giờ, chúng ta đã bàn về REST và RPC (trong đó một process gửi một request qua mạng tới một process khác và mong nhận được phản hồi càng nhanh càng tốt), và database (trong đó một process ghi dữ liệu đã được encode, còn một process khác đọc lại nó vào một thời điểm nào đó trong tương lai).

Trong phần cuối cùng này, chúng ta sẽ điểm qua một cách ngắn gọn các hệ thống truyền thông điệp bất đồng bộ (asynchronous message-passing systems), nằm đâu đó giữa RPC và database. Chúng giống RPC ở chỗ request của một client (thường được gọi là một message — thông điệp) được chuyển tới một process khác với độ trễ (latency) thấp. Chúng giống database ở chỗ message không được gửi qua một kết nối mạng trực tiếp, mà đi qua một bên trung gian gọi là message broker (môi giới thông điệp, còn được gọi là message queue — hàng đợi thông điệp, hoặc message-oriented middleware — phần mềm trung gian hướng thông điệp), nơi lưu trữ message một cách tạm thời.

Sử dụng một message broker có vài lợi thế so với RPC trực tiếp:

- Nó có thể đóng vai trò như một bộ đệm (buffer) nếu bên nhận không sẵn sàng hoặc bị quá tải, và nhờ đó cải thiện độ tin cậy (reliability) của hệ thống.
- Nó có thể tự động chuyển lại (redeliver) các message tới một process đã bị crash (sập), và nhờ đó ngăn message bị mất.
- Nó tránh cho bên gửi khỏi phải biết địa chỉ IP và số cổng (port number) của bên nhận (điều này đặc biệt hữu ích trong một triển khai trên cloud, nơi các máy ảo thường xuyên xuất hiện rồi biến mất).
- Nó cho phép một message được gửi tới nhiều bên nhận.
- Nó tách rời (decouple) bên gửi khỏi bên nhận về mặt logic (bên gửi chỉ việc publish — xuất bản — các message và không quan tâm ai là người tiêu thụ chúng).

Tuy nhiên, một điểm khác biệt so với RPC là giao tiếp kiểu truyền thông điệp thường là một chiều: một bên gửi thông thường không mong nhận được hồi đáp cho các message của mình. Một process vẫn có thể gửi một phản hồi, nhưng việc này thường sẽ được thực hiện trên một kênh (channel) riêng. Mô hình giao tiếp này là bất đồng bộ (asynchronous): bên gửi không chờ message được chuyển đi, mà đơn giản là gửi nó rồi quên nó đi.

#### Message brokers (Các message broker)

Trong quá khứ, bức tranh tổng thể về message broker bị thống trị bởi phần mềm doanh nghiệp thương mại từ các công ty như TIBCO, IBM WebSphere, và webMethods. Gần đây hơn, các bản hiện thực mã nguồn mở (open source) như RabbitMQ, ActiveMQ, HornetQ, NATS, và Apache Kafka đã trở nên phổ biến. Chúng ta sẽ so sánh chúng chi tiết hơn ở Chương 11.

Các ngữ nghĩa chuyển giao (delivery semantics) chi tiết thay đổi tùy theo bản hiện thực và cấu hình, nhưng nhìn chung, message broker được dùng như sau: một process gửi một message tới một queue hoặc topic (chủ đề) có tên, và broker đảm bảo rằng message được chuyển tới một hoặc nhiều consumer (bên tiêu thụ) hoặc subscriber (bên đăng ký) của queue hoặc topic đó. Trên cùng một topic có thể có nhiều producer (bên sản xuất) và nhiều consumer.

Một topic chỉ cung cấp luồng dữ liệu một chiều. Tuy nhiên, bản thân một consumer cũng có thể publish các message tới một topic khác (như vậy bạn có thể nối chuỗi chúng lại với nhau, như chúng ta sẽ thấy ở Chương 11), hoặc tới một reply queue (hàng đợi hồi đáp) được tiêu thụ bởi chính bên gửi của message ban đầu (cho phép một luồng dữ liệu kiểu request/response, tương tự RPC).

Message broker thường không ép buộc bất kỳ một mô hình dữ liệu (data model) cụ thể nào — một message chỉ là một chuỗi byte kèm theo một số metadata (siêu dữ liệu), nên bạn có thể dùng bất kỳ định dạng encoding nào. Nếu encoding vừa backward compatible (tương thích ngược) vừa forward compatible (tương thích xuôi), bạn có sự linh hoạt lớn nhất để thay đổi publisher và consumer một cách độc lập và triển khai chúng theo bất kỳ thứ tự nào.

Nếu một consumer republish (xuất bản lại) các message tới một topic khác, bạn có thể cần phải cẩn thận để bảo toàn các field (trường) chưa biết, nhằm ngăn vấn đề đã được mô tả trước đó trong bối cảnh của database (Hình 4-7).

#### Distributed actor frameworks (Các framework actor phân tán)

Actor model (mô hình actor) là một mô hình lập trình cho tính đồng thời (concurrency) bên trong một process đơn lẻ. Thay vì làm việc trực tiếp với các thread (luồng) (cùng các vấn đề liên đới như race condition — tranh chấp đua tốc độ, locking — khóa, và deadlock — bế tắc), logic được đóng gói trong các actor. Mỗi actor thường đại diện cho một client hoặc một thực thể (entity), nó có thể có một số trạng thái cục bộ (local state) (không được chia sẻ với bất kỳ actor nào khác), và nó giao tiếp với các actor khác bằng cách gửi và nhận các message bất đồng bộ. Việc chuyển giao message không được đảm bảo: trong một số kịch bản lỗi nhất định, các message sẽ bị mất. Vì mỗi actor chỉ xử lý một message tại một thời điểm, nó không cần phải lo lắng về các thread, và mỗi actor có thể được lập lịch (schedule) một cách độc lập bởi framework.

Trong các distributed actor framework, mô hình lập trình này được dùng để mở rộng quy mô (scale) một ứng dụng ra nhiều node (nút). Cùng một cơ chế truyền thông điệp được sử dụng, bất kể bên gửi và bên nhận nằm trên cùng một node hay trên các node khác nhau. Nếu chúng nằm trên các node khác nhau, message được encode một cách trong suốt (transparently) thành một chuỗi byte, gửi qua mạng, và decode ở phía bên kia.

Tính trong suốt về vị trí (location transparency) hoạt động tốt hơn trong actor model so với trong RPC, bởi vì actor model vốn đã giả định rằng các message có thể bị mất, ngay cả bên trong một process đơn lẻ. Mặc dù độ trễ qua mạng nhiều khả năng cao hơn so với bên trong cùng một process, nhưng có ít sự lệch pha cốt lõi (fundamental mismatch) hơn giữa giao tiếp cục bộ và giao tiếp từ xa khi sử dụng actor model.

Về bản chất, một distributed actor framework tích hợp một message broker và mô hình lập trình actor vào trong một framework duy nhất. Tuy nhiên, nếu bạn muốn thực hiện các bản nâng cấp cuốn chiếu (rolling upgrade) cho ứng dụng dựa trên actor của mình, bạn vẫn phải lo lắng về forward compatibility và backward compatibility, vì các message có thể được gửi từ một node đang chạy phiên bản mới tới một node đang chạy phiên bản cũ, và ngược lại.

Ba distributed actor framework phổ biến xử lý việc encode message như sau:

- Akka mặc định sử dụng serialization (tuần tự hóa) có sẵn của Java, vốn không cung cấp forward compatibility hay backward compatibility. Tuy nhiên, bạn có thể thay thế nó bằng một thứ gì đó như Protocol Buffers, và nhờ đó có được khả năng thực hiện rolling upgrade [50].
- Orleans mặc định sử dụng một định dạng encode dữ liệu tùy chỉnh (custom) vốn không hỗ trợ các triển khai rolling upgrade; để triển khai một phiên bản mới của ứng dụng, bạn cần thiết lập một cluster (cụm) mới, di chuyển lưu lượng (traffic) từ cluster cũ sang cluster mới, và tắt cluster cũ đi [51, 52]. Giống như với Akka, các plug-in serialization tùy chỉnh có thể được sử dụng.
- Trong Erlang OTP, việc thực hiện các thay đổi đối với record schema (lược đồ bản ghi) lại khó một cách đáng ngạc nhiên (mặc dù hệ thống có nhiều tính năng được thiết kế cho tính sẵn sàng cao — high availability); rolling upgrade là khả thi nhưng cần được lên kế hoạch một cách cẩn thận [53]. Một kiểu dữ liệu maps mới mang tính thử nghiệm (một cấu trúc giống JSON, được giới thiệu trong Erlang R17 vào năm 2014) có thể khiến việc này dễ dàng hơn trong tương lai [54].


## Summary (Tóm tắt)

Trong chương này chúng ta đã xem xét một số cách biến các cấu trúc dữ liệu (data structure) thành byte trên mạng hoặc byte trên đĩa. Chúng ta đã thấy chi tiết của các cách encoding (mã hóa) này không chỉ ảnh hưởng đến hiệu năng của chúng, mà quan trọng hơn còn ảnh hưởng đến kiến trúc của các ứng dụng và các lựa chọn của bạn khi triển khai (deploy) chúng.

Cụ thể, nhiều service (dịch vụ) cần hỗ trợ các đợt rolling upgrade (nâng cấp luân phiên), trong đó một phiên bản mới của một service được triển khai dần dần đến vài node một lúc, thay vì triển khai đến tất cả các node cùng một lúc. Rolling upgrade cho phép phát hành các phiên bản mới của một service mà không có thời gian ngừng hoạt động (downtime) (do đó khuyến khích các đợt phát hành nhỏ thường xuyên thay vì các đợt phát hành lớn hiếm hoi) và làm cho việc triển khai ít rủi ro hơn (cho phép phát hiện các đợt phát hành bị lỗi và roll back (khôi phục lại) trước khi chúng ảnh hưởng đến một số lượng lớn người dùng). Những đặc tính này cực kỳ có lợi cho evolvability (khả năng tiến hóa), tức sự dễ dàng trong việc thực hiện các thay đổi đối với một ứng dụng.

Trong các đợt rolling upgrade, hoặc vì nhiều lý do khác, chúng ta phải giả định rằng các node khác nhau đang chạy các phiên bản khác nhau của mã (code) ứng dụng của chúng ta. Vì vậy, điều quan trọng là tất cả dữ liệu luân chuyển trong hệ thống đều được encode theo một cách cung cấp backward compatibility (tương thích ngược: mã mới có thể đọc dữ liệu cũ) và forward compatibility (tương thích xuôi: mã cũ có thể đọc dữ liệu mới).

Chúng ta đã thảo luận về một số định dạng encoding dữ liệu và các đặc tính tương thích của chúng:

• Các encoding đặc thù theo từng ngôn ngữ lập trình (programming language–specific) bị giới hạn trong một ngôn ngữ lập trình duy nhất và thường không cung cấp được forward và backward compatibility.

• Các định dạng văn bản (textual format) như JSON, XML, và CSV được sử dụng rộng rãi, và tính tương thích của chúng phụ thuộc vào cách bạn sử dụng chúng. Chúng có các ngôn ngữ schema (lược đồ) tùy chọn, đôi khi hữu ích và đôi khi lại là một trở ngại. Các định dạng này có phần mơ hồ về các kiểu dữ liệu (datatype), nên bạn phải cẩn thận với những thứ như số (number) và chuỗi nhị phân (binary string).

• Các định dạng nhị phân điều khiển bằng schema (binary schema–driven format) như Thrift, Protocol Buffers, và Avro cho phép encoding gọn nhẹ, hiệu quả với ngữ nghĩa forward và backward compatibility được định nghĩa rõ ràng. Các schema này có thể hữu ích cho việc lập tài liệu và sinh mã (code generation) trong các ngôn ngữ định kiểu tĩnh (statically typed). Tuy nhiên, chúng có nhược điểm là dữ liệu cần được decode trước khi con người có thể đọc được.

Chúng ta cũng đã thảo luận về một số mode (chế độ) của dataflow (luồng dữ liệu), minh họa các kịch bản khác nhau trong đó việc encoding dữ liệu là quan trọng:

• Database (cơ sở dữ liệu), trong đó tiến trình ghi vào database sẽ encode dữ liệu và tiến trình đọc từ database sẽ decode nó

• RPC và REST API, trong đó client encode một request (yêu cầu), server decode request và encode một response (phản hồi), và cuối cùng client decode response

• Truyền thông điệp bất đồng bộ (asynchronous message passing) (sử dụng message broker hoặc actor), trong đó các node giao tiếp bằng cách gửi cho nhau các thông điệp được encode bởi bên gửi và được decode bởi bên nhận

Chúng ta có thể kết luận rằng chỉ với một chút cẩn thận, backward/forward compatibility và rolling upgrade là hoàn toàn khả thi. Chúc cho sự tiến hóa của ứng dụng của bạn được nhanh chóng và các đợt triển khai của bạn được thường xuyên.


