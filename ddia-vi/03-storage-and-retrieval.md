# Chapter 3 — Storage and Retrieval (Lưu trữ và Truy xuất)

> Bản dịch tiếng Việt sách **"Designing Data-Intensive Applications"** (Martin Kleppmann, O'Reilly 2017). Dịch **đầy đủ, không lược bỏ** (đã qua bước verify đối chiếu); giữ nguyên thuật ngữ chuyên ngành tiếng Anh, kèm giải thích _in nghiêng_ ở những chỗ khó. Phần References được lược bỏ. Dùng cho mục đích học cá nhân.

> Wer Ordnung hält, ist nur zu faul zum Suchen.
>
> _(Nếu bạn giữ mọi thứ ngăn nắp gọn gàng, thì chỉ là vì bạn quá lười đi tìm kiếm mà thôi.)_
>
> —Tục ngữ Đức

Ở mức cơ bản nhất, một database cần làm hai việc: khi bạn đưa cho nó một ít dữ liệu, nó nên lưu trữ dữ liệu đó, và khi sau này bạn hỏi lại, nó nên trả dữ liệu đó về cho bạn.

Ở Chương 2 chúng ta đã bàn về các data model (mô hình dữ liệu) và ngôn ngữ truy vấn—tức là định dạng mà bạn (lập trình viên ứng dụng) dùng để đưa dữ liệu cho database, và cơ chế mà nhờ đó bạn có thể hỏi lại nó về sau. Trong chương này, chúng ta bàn về chính những điều đó nhưng từ góc nhìn của database: làm thế nào chúng ta có thể lưu trữ dữ liệu được đưa cho, và làm thế nào chúng ta có thể tìm lại nó khi được yêu cầu.

Tại sao bạn, với tư cách một lập trình viên ứng dụng, lại nên quan tâm đến cách database xử lý việc lưu trữ và truy xuất ở bên trong? Có lẽ bạn sẽ không tự mình xây dựng một storage engine (công cụ lưu trữ) từ đầu, nhưng bạn cần chọn được một storage engine phù hợp với ứng dụng của mình, trong số rất nhiều lựa chọn sẵn có. Để tinh chỉnh một storage engine cho nó hoạt động tốt với loại khối lượng công việc (workload) của bạn, bạn cần có một hình dung sơ bộ về những gì storage engine đang làm bên dưới lớp vỏ.

Đặc biệt, có một sự khác biệt lớn giữa các storage engine được tối ưu cho khối lượng công việc giao dịch (transactional) và những storage engine được tối ưu cho phân tích (analytics). Chúng ta sẽ khám phá sự phân biệt đó ở phần sau, trong mục "Transaction Processing or Analytics?" (Xử lý giao dịch hay phân tích?) ở trang 90, và trong mục "Column-Oriented Storage" (Lưu trữ theo cột) ở trang 95, chúng ta sẽ bàn về một họ các storage engine được tối ưu cho phân tích.

Tuy nhiên, trước hết chúng ta sẽ bắt đầu chương này bằng cách nói về các storage engine được dùng trong những loại database mà có lẽ bạn đã quen thuộc: các database quan hệ (relational) truyền thống, và cả phần lớn các database được gọi là NoSQL. Chúng ta sẽ xem xét hai họ storage engine: log-structured storage engine (công cụ lưu trữ có cấu trúc dạng log), và page-oriented storage engine (công cụ lưu trữ theo trang) chẳng hạn như B-tree.

## Data Structures That Power Your Database (Các cấu trúc dữ liệu vận hành database của bạn)

Hãy xét đến database đơn giản nhất thế giới, được hiện thực bằng hai hàm Bash:

```bash
#!/bin/bash
db_set () {
    echo "$1,$2" >> database
}

db_get () {
    grep "^$1," database | sed -e "s/^$1,//" | tail -n 1
}
```

Hai hàm này hiện thực một key-value store (kho lưu trữ khóa-giá trị). Bạn có thể gọi `db_set key value`, lệnh này sẽ lưu `key` và `value` vào database. Khóa (key) và giá trị (value) có thể là (gần như) bất cứ thứ gì bạn muốn—ví dụ, giá trị có thể là một tài liệu JSON. Sau đó bạn có thể gọi `db_get key`, lệnh này tra cứu giá trị mới nhất gắn với khóa cụ thể đó và trả nó về.

Và nó hoạt động:

```bash
$ db_set 123456 '{"name":"London","attractions":["Big Ben","London Eye"]}'
$ db_set 42 '{"name":"San Francisco","attractions":["Golden Gate Bridge"]}'
$ db_get 42
{"name":"San Francisco","attractions":["Golden Gate Bridge"]}
```

Định dạng lưu trữ bên dưới rất đơn giản: một tệp văn bản (text file) mà mỗi dòng chứa một cặp khóa-giá trị, ngăn cách bởi một dấu phẩy (đại khái giống như một tệp CSV, bỏ qua các vấn đề về escaping). Mỗi lần gọi `db_set` đều ghi thêm (append) vào cuối tệp, nên nếu bạn cập nhật một khóa nhiều lần, các phiên bản cũ của giá trị sẽ không bị ghi đè—bạn cần nhìn vào lần xuất hiện cuối cùng của một khóa trong tệp để tìm giá trị mới nhất (do đó mới có `tail -n 1` trong `db_get`):

```bash
$ db_set 42 '{"name":"San Francisco","attractions":["Exploratorium"]}'
$ db_get 42
{"name":"San Francisco","attractions":["Exploratorium"]}
$ cat database
123456,{"name":"London","attractions":["Big Ben","London Eye"]}
42,{"name":"San Francisco","attractions":["Golden Gate Bridge"]}
42,{"name":"San Francisco","attractions":["Exploratorium"]}
```

Hàm `db_set` của chúng ta thực ra có hiệu năng khá tốt đối với một thứ đơn giản đến vậy, bởi vì việc ghi thêm vào một tệp nhìn chung là rất hiệu quả. Tương tự như những gì `db_set` làm, nhiều database bên trong cũng dùng một log, đó là một tệp dữ liệu chỉ-ghi-thêm (append-only). Các database thực tế còn có nhiều vấn đề khác phải xử lý (như kiểm soát đồng thời—concurrency control, thu hồi dung lượng ổ đĩa để log không lớn lên mãi mãi, và xử lý lỗi cùng các bản ghi bị ghi dở), nhưng nguyên lý cơ bản thì giống nhau. Log cực kỳ hữu ích, và chúng ta sẽ còn gặp lại chúng vài lần ở phần còn lại của cuốn sách này.

> Từ _log_ thường được dùng để chỉ application log (nhật ký ứng dụng), nơi một ứng dụng xuất ra văn bản mô tả những gì đang diễn ra. Trong cuốn sách này, _log_ được dùng theo nghĩa tổng quát hơn: một chuỗi bản ghi chỉ-ghi-thêm (append-only). Nó không nhất thiết phải đọc được bởi con người; nó có thể ở dạng nhị phân (binary) và chỉ nhằm cho các chương trình khác đọc.

Mặt khác, hàm `db_get` của chúng ta lại có hiệu năng tồi tệ nếu bạn có một số lượng lớn bản ghi trong database. Mỗi lần bạn muốn tra cứu một khóa, `db_get` phải quét toàn bộ tệp database từ đầu đến cuối, tìm các lần xuất hiện của khóa. Theo thuật ngữ thuật toán, chi phí của một lần tra cứu là O(n): nếu bạn nhân đôi số lượng bản ghi n trong database, một lần tra cứu sẽ mất gấp đôi thời gian. Điều đó là không tốt.

Để tìm một cách hiệu quả giá trị cho một khóa cụ thể trong database, chúng ta cần một cấu trúc dữ liệu khác: một index (chỉ mục). Trong chương này chúng ta sẽ xem xét một loạt các cấu trúc lập chỉ mục và xem chúng so sánh với nhau ra sao; ý tưởng chung đằng sau chúng là giữ thêm một ít metadata (siêu dữ liệu) ở bên cạnh, đóng vai trò như một tấm biển chỉ đường và giúp bạn định vị được dữ liệu bạn muốn. Nếu bạn muốn tìm kiếm cùng một dữ liệu theo nhiều cách khác nhau, bạn có thể cần nhiều index khác nhau trên các phần khác nhau của dữ liệu.

Một index là một cấu trúc bổ sung được dẫn xuất từ dữ liệu gốc (primary data). Nhiều database cho phép bạn thêm và xóa index, và việc này không ảnh hưởng đến nội dung của database; nó chỉ ảnh hưởng đến hiệu năng của các truy vấn. Việc duy trì các cấu trúc bổ sung sẽ phát sinh thêm chi phí (overhead), đặc biệt là khi ghi (write). Đối với việc ghi, khó mà vượt qua được hiệu năng của thao tác chỉ đơn giản ghi thêm vào một tệp, vì đó là thao tác ghi đơn giản nhất có thể. Bất kỳ loại index nào thường cũng làm chậm việc ghi, bởi vì index cũng cần được cập nhật mỗi lần dữ liệu được ghi.

Đây là một sự đánh đổi (trade-off) quan trọng trong các hệ thống lưu trữ: các index được lựa chọn khéo léo sẽ tăng tốc các truy vấn đọc (read query), nhưng mỗi index lại làm chậm việc ghi. Vì lý do này, các database thường không tự động lập chỉ mục cho mọi thứ theo mặc định, mà yêu cầu bạn—lập trình viên ứng dụng hoặc quản trị viên database (database administrator)—chọn các index một cách thủ công, dựa trên hiểu biết của bạn về các mẫu truy vấn (query pattern) điển hình của ứng dụng. Khi đó bạn có thể chọn những index mang lại lợi ích lớn nhất cho ứng dụng của mình, mà không gây ra nhiều chi phí hơn mức cần thiết.

### Hash Indexes (Chỉ mục băm)

Hãy bắt đầu với các index cho dữ liệu khóa-giá trị (key-value). Đây không phải là loại dữ liệu duy nhất bạn có thể lập chỉ mục, nhưng nó rất phổ biến, và nó là một khối xây dựng (building block) hữu ích cho các index phức tạp hơn.

Các key-value store khá giống với kiểu dữ liệu từ điển (dictionary) mà bạn có thể tìm thấy trong hầu hết các ngôn ngữ lập trình, và thường được hiện thực dưới dạng một hash map (bản đồ băm), còn gọi là hash table (bảng băm). Hash map được mô tả trong nhiều sách giáo khoa về thuật toán [1, 2], nên ở đây chúng ta sẽ không đi sâu vào cách chúng hoạt động. Vì chúng ta đã có sẵn hash map cho các cấu trúc dữ liệu trong bộ nhớ (in-memory), thì tại sao không dùng chúng để lập chỉ mục cho dữ liệu của chúng ta trên ổ đĩa?

Giả sử kho lưu trữ dữ liệu của chúng ta chỉ gồm việc ghi thêm vào một tệp, như trong ví dụ trước. Vậy thì chiến lược lập chỉ mục đơn giản nhất có thể là thế này: giữ một hash map trong bộ nhớ (in-memory) mà trong đó mỗi khóa được ánh xạ tới một byte offset (vị trí tính theo byte) trong tệp dữ liệu—chính là vị trí mà tại đó có thể tìm thấy giá trị, như minh họa ở Hình 3-1. Mỗi khi bạn ghi thêm một cặp khóa-giá trị mới vào tệp, bạn cũng cập nhật hash map để phản ánh offset của dữ liệu bạn vừa ghi (cách này hoạt động cả khi chèn khóa mới lẫn khi cập nhật khóa hiện có). Khi bạn muốn tra cứu một giá trị, hãy dùng hash map để tìm offset trong tệp dữ liệu, di chuyển (seek) tới vị trí đó, và đọc giá trị.

_(Hình 3-1: Lưu trữ một log gồm các cặp khóa-giá trị ở định dạng giống CSV, được lập chỉ mục bằng một hash map trong bộ nhớ.)_

Hình 3-1. Lưu trữ một log gồm các cặp khóa-giá trị ở định dạng giống CSV, được lập chỉ mục bằng một hash map trong bộ nhớ (in-memory).

Nghe có vẻ quá đơn giản, nhưng đây là một cách tiếp cận khả thi. Thực tế, đây về cơ bản chính là những gì Bitcask làm (storage engine mặc định trong Riak) [3]. Bitcask cung cấp khả năng đọc và ghi hiệu năng cao, với điều kiện ràng buộc là toàn bộ các khóa phải vừa với dung lượng RAM sẵn có, vì hash map được giữ hoàn toàn trong bộ nhớ. Các giá trị thì có thể chiếm nhiều không gian hơn so với lượng bộ nhớ sẵn có, vì chúng có thể được nạp từ ổ đĩa chỉ bằng một lần seek đĩa. Nếu phần đó của tệp dữ liệu đã sẵn nằm trong filesystem cache (bộ nhớ đệm hệ thống tệp), thì một lần đọc thậm chí không cần bất kỳ thao tác I/O đĩa nào cả.

Một storage engine như Bitcask rất phù hợp với những tình huống mà giá trị của mỗi khóa được cập nhật thường xuyên. Ví dụ, khóa có thể là URL của một video mèo, và giá trị có thể là số lần video đó đã được phát (tăng lên mỗi khi có ai đó nhấn nút play). Trong loại khối lượng công việc kiểu này, có rất nhiều lần ghi, nhưng không có quá nhiều khóa riêng biệt (distinct key)—bạn có một số lượng lớn lần ghi trên mỗi khóa, nhưng vẫn khả thi để giữ toàn bộ các khóa trong bộ nhớ.

Như đã mô tả cho đến nay, chúng ta chỉ luôn ghi thêm vào một tệp—vậy làm thế nào để tránh việc cuối cùng sẽ hết dung lượng ổ đĩa? Một giải pháp tốt là chia log thành các phân đoạn (segment) có kích thước nhất định, bằng cách đóng một tệp segment khi nó đạt đến một kích thước nhất định, và thực hiện các lần ghi tiếp theo vào một tệp segment mới. Sau đó chúng ta có thể thực hiện compaction (nén gọn) trên các segment này, như minh họa ở Hình 3-2. Compaction có nghĩa là loại bỏ các khóa trùng lặp trong log, và chỉ giữ lại bản cập nhật gần nhất cho mỗi khóa.

_(Hình 3-2: Compaction một log cập nhật khóa-giá trị (đếm số lần mỗi video mèo được phát), chỉ giữ lại giá trị gần nhất cho mỗi khóa.)_

Hình 3-2. Compaction (nén gọn) một log cập nhật khóa-giá trị (đếm số lần mỗi video mèo được phát), chỉ giữ lại giá trị gần nhất cho mỗi khóa.

Hơn nữa, vì compaction thường làm cho các segment nhỏ đi rất nhiều (giả định rằng trung bình một khóa bị ghi đè vài lần trong cùng một segment), chúng ta cũng có thể gộp (merge) vài segment lại với nhau cùng lúc với việc thực hiện compaction, như được thể hiện ở Hình 3-3. Các segment không bao giờ bị sửa đổi sau khi chúng đã được ghi, nên segment đã gộp sẽ được ghi vào một tệp mới. Việc gộp và compaction các segment đã đóng băng (frozen) có thể được thực hiện trong một luồng (thread) chạy nền, và trong khi nó đang diễn ra, chúng ta vẫn có thể tiếp tục phục vụ các yêu cầu đọc và ghi như bình thường, sử dụng các tệp segment cũ. Sau khi quá trình gộp hoàn tất, chúng ta chuyển các yêu cầu đọc sang sử dụng segment đã gộp mới thay cho các segment cũ—và rồi các tệp segment cũ có thể được xóa đi một cách đơn giản.

_(Hình 3-3: Thực hiện compaction và gộp segment đồng thời.)_

Hình 3-3. Thực hiện compaction và gộp segment (segment merging) đồng thời.

Lúc này mỗi segment có hash table riêng của nó trong bộ nhớ, ánh xạ các khóa tới các offset trong tệp. Để tìm giá trị cho một khóa, đầu tiên chúng ta kiểm tra hash map của segment gần đây nhất; nếu khóa không có ở đó thì chúng ta kiểm tra segment gần đây thứ hai, và cứ tiếp tục như vậy. Quá trình gộp giữ cho số lượng segment ở mức nhỏ, nên các lần tra cứu không cần phải kiểm tra quá nhiều hash map.

Có rất nhiều chi tiết đi vào việc làm cho ý tưởng đơn giản này hoạt động được trong thực tế. Tóm tắt lại, một số vấn đề quan trọng trong một bản hiện thực thực tế là:

File format (Định dạng tệp)
: CSV không phải là định dạng tốt nhất cho một log. Sẽ nhanh hơn và đơn giản hơn nếu dùng một định dạng nhị phân (binary) mà trước hết mã hóa độ dài của một chuỗi theo byte, tiếp sau là chuỗi thô (raw string) đó (không cần đến việc escaping).

Deleting records (Xóa bản ghi)
: Nếu bạn muốn xóa một khóa và giá trị gắn với nó, bạn phải ghi thêm một bản ghi xóa đặc biệt vào tệp dữ liệu (đôi khi được gọi là tombstone—bia mộ). Khi các segment của log được gộp lại, tombstone báo cho quá trình gộp biết phải loại bỏ mọi giá trị trước đó của khóa đã bị xóa.

Crash recovery (Khôi phục sau sự cố)
: Nếu database được khởi động lại, các hash map trong bộ nhớ sẽ bị mất. Về nguyên tắc, bạn có thể khôi phục hash map của mỗi segment bằng cách đọc toàn bộ tệp segment từ đầu đến cuối và ghi lại offset của giá trị gần nhất cho mỗi khóa khi bạn đi dọc theo tệp. Tuy nhiên, việc đó có thể mất nhiều thời gian nếu các tệp segment lớn, điều này sẽ làm cho việc khởi động lại máy chủ trở nên khổ sở. Bitcask tăng tốc việc khôi phục bằng cách lưu trên ổ đĩa một snapshot (ảnh chụp) của hash map của mỗi segment, snapshot này có thể được nạp vào bộ nhớ nhanh hơn.

Partially written records (Bản ghi bị ghi dở)
: Database có thể bị sập (crash) bất cứ lúc nào, kể cả khi đang ghi thêm một bản ghi vào log được nửa chừng. Các tệp của Bitcask bao gồm checksum (tổng kiểm tra), cho phép phát hiện và bỏ qua những phần bị hỏng như vậy của log.

Concurrency control (Kiểm soát đồng thời)
: Vì các lần ghi được ghi thêm vào log theo một thứ tự tuần tự nghiêm ngặt, một lựa chọn hiện thực phổ biến là chỉ có một luồng ghi (writer thread) duy nhất. Các segment của tệp dữ liệu là chỉ-ghi-thêm và ngoài ra là bất biến (immutable), nên chúng có thể được đọc đồng thời bởi nhiều luồng.

Một log chỉ-ghi-thêm thoạt nhìn có vẻ lãng phí: tại sao bạn không cập nhật tệp ngay tại chỗ, ghi đè giá trị cũ bằng giá trị mới? Nhưng hóa ra một thiết kế chỉ-ghi-thêm lại tốt vì vài lý do:

- Việc ghi thêm và gộp segment là các thao tác ghi tuần tự (sequential write), nhìn chung nhanh hơn nhiều so với các thao tác ghi ngẫu nhiên (random write), đặc biệt là trên các ổ cứng đĩa từ quay (magnetic spinning-disk). Ở một mức độ nào đó, các thao tác ghi tuần tự cũng được ưa chuộng hơn trên các ổ thể rắn (solid state drive—SSD) dựa trên flash [4]. Chúng ta sẽ bàn thêm về vấn đề này trong mục "Comparing B-Trees and LSM-Trees" (So sánh B-tree và LSM-tree) ở trang 83.
- Việc kiểm soát đồng thời và khôi phục sau sự cố sẽ đơn giản hơn nhiều nếu các tệp segment là chỉ-ghi-thêm hoặc bất biến. Ví dụ, bạn không phải lo về trường hợp một sự cố xảy ra trong khi một giá trị đang được ghi đè, để lại cho bạn một tệp chứa một phần giá trị cũ và một phần giá trị mới bị ghép dính vào nhau.
- Việc gộp các segment cũ tránh được vấn đề các tệp dữ liệu bị phân mảnh (fragmented) theo thời gian.

Tuy nhiên, index dạng hash table cũng có những hạn chế:

- Hash table phải vừa với bộ nhớ, nên nếu bạn có một số lượng khóa cực kỳ lớn, thì bạn hết may rồi. Về nguyên tắc, bạn có thể duy trì một hash map trên ổ đĩa, nhưng đáng tiếc là rất khó để làm cho một hash map trên ổ đĩa hoạt động tốt. Nó đòi hỏi rất nhiều thao tác I/O truy cập ngẫu nhiên, việc mở rộng nó khi nó đầy là tốn kém, và các va chạm băm (hash collision) đòi hỏi phải có logic xử lý rắc rối [5].
- Các truy vấn theo khoảng (range query) thì không hiệu quả. Ví dụ, bạn không thể dễ dàng quét qua toàn bộ các khóa nằm giữa `kitty00000` và `kitty99999`—bạn sẽ phải tra cứu từng khóa một cách riêng lẻ trong các hash map.

Ở mục tiếp theo, chúng ta sẽ xem xét một cấu trúc lập chỉ mục không gặp những hạn chế đó.


### SSTables và LSM-Trees

Trong Hình 3-3, mỗi segment lưu trữ kiểu log-structured (cấu trúc dạng nhật ký ghi nối tiếp) là một chuỗi các cặp khóa-giá trị (key-value pairs). Các cặp này xuất hiện theo thứ tự chúng được ghi vào, và các giá trị nằm sau trong log sẽ được ưu tiên hơn các giá trị của cùng một khóa nằm trước đó trong log. Ngoài điều đó ra, thứ tự của các cặp khóa-giá trị trong file không quan trọng.

Bây giờ chúng ta có thể thực hiện một thay đổi đơn giản đối với định dạng của các file segment: chúng ta yêu cầu rằng chuỗi các cặp khóa-giá trị phải được sắp xếp theo khóa (key). Thoạt nhìn, yêu cầu đó có vẻ phá vỡ khả năng sử dụng cách ghi tuần tự (sequential writes) của chúng ta, nhưng chúng ta sẽ bàn đến điều đó trong chốc lát. Chúng ta gọi định dạng này là Sorted String Table, hay viết tắt là SSTable (bảng chuỗi đã sắp xếp). Chúng ta cũng yêu cầu rằng mỗi khóa chỉ xuất hiện một lần duy nhất trong mỗi file segment đã được gộp (quá trình compaction — gộp/nén dọn — vốn đã đảm bảo điều này). SSTable có một số ưu điểm lớn so với các log segment dùng hash index:

1. Việc gộp (merge) các segment trở nên đơn giản và hiệu quả, ngay cả khi các file lớn hơn dung lượng bộ nhớ khả dụng. Cách tiếp cận tương tự như cách dùng trong thuật toán mergesort (sắp xếp trộn) và được minh họa trong Hình 3-4: bạn bắt đầu đọc các file đầu vào song song cạnh nhau, nhìn vào khóa đầu tiên trong mỗi file, sao chép khóa thấp nhất (theo thứ tự sắp xếp) vào file đầu ra, rồi lặp lại. Quá trình này tạo ra một file segment đã gộp mới, cũng được sắp xếp theo khóa.

_(Hình 3-4: Gộp nhiều SSTable segment lại, chỉ giữ lại giá trị mới nhất cho mỗi khóa.)_

**Hình 3-4. Gộp nhiều SSTable segment lại, chỉ giữ lại giá trị mới nhất cho mỗi khóa.**

Điều gì xảy ra nếu cùng một khóa xuất hiện trong nhiều segment đầu vào? Hãy nhớ rằng mỗi segment chứa tất cả các giá trị được ghi vào database trong một khoảng thời gian nào đó. Điều này có nghĩa là tất cả các giá trị trong một segment đầu vào phải mới hơn tất cả các giá trị trong segment kia (giả sử rằng chúng ta luôn gộp các segment liền kề nhau). Khi nhiều segment chứa cùng một khóa, chúng ta có thể giữ giá trị từ segment mới nhất và loại bỏ các giá trị trong các segment cũ hơn.

2. Để tìm một khóa cụ thể trong file, bạn không còn cần phải giữ một index của tất cả các khóa trong bộ nhớ nữa. Xem Hình 3-5 để biết ví dụ: giả sử bạn đang tìm khóa `handiwork`, nhưng bạn không biết offset chính xác của khóa đó trong file segment. Tuy nhiên, bạn biết các offset cho khóa `handbag` và `handsome`, và vì có sự sắp xếp nên bạn biết rằng `handiwork` chắc chắn phải xuất hiện giữa hai khóa đó. Điều này nghĩa là bạn có thể nhảy tới offset của `handbag` và quét (scan) từ đó cho đến khi tìm thấy `handiwork` (hoặc không, nếu khóa không có trong file).

_(Hình 3-5: Một SSTable với index trong bộ nhớ.)_

**Hình 3-5. Một SSTable với index trong bộ nhớ.**

Bạn vẫn cần một index trong bộ nhớ (in-memory index) để cho bạn biết offset của một số khóa, nhưng nó có thể thưa (sparse): chỉ cần một khóa cho mỗi vài kilobyte của file segment là đủ, bởi vì vài kilobyte có thể được quét rất nhanh.[^i]

3. Vì các yêu cầu đọc dù sao cũng cần quét qua nhiều cặp khóa-giá trị trong khoảng được yêu cầu, nên có thể nhóm các bản ghi đó lại thành một block (khối) và nén nó trước khi ghi xuống đĩa (được biểu thị bằng vùng tô bóng trong Hình 3-5). Khi đó, mỗi mục (entry) của sparse in-memory index sẽ trỏ tới điểm bắt đầu của một block đã nén. Ngoài việc tiết kiệm dung lượng đĩa, việc nén còn giảm mức sử dụng băng thông I/O.

[^i]: Nếu tất cả các khóa và giá trị đều có kích thước cố định, bạn có thể dùng tìm kiếm nhị phân (binary search) trên một file segment và bỏ hẳn in-memory index. Tuy nhiên, trong thực tế chúng thường có độ dài thay đổi (variable-length), điều này khiến rất khó xác định nơi một bản ghi kết thúc và bản ghi kế tiếp bắt đầu nếu bạn không có index.

#### Xây dựng và duy trì SSTable

Tốt đẹp đến đây—nhưng làm thế nào để dữ liệu của bạn được sắp xếp theo khóa ngay từ đầu? Các thao tác ghi đến với chúng ta có thể xảy ra theo bất kỳ thứ tự nào.

Việc duy trì một cấu trúc đã sắp xếp trên đĩa là khả thi (xem mục "B-Trees" ở trang 79), nhưng duy trì nó trong bộ nhớ thì dễ hơn nhiều. Có rất nhiều cấu trúc dữ liệu dạng cây nổi tiếng mà bạn có thể dùng, chẳng hạn như red-black tree (cây đỏ-đen) hoặc AVL tree [2]. Với các cấu trúc dữ liệu này, bạn có thể chèn các khóa theo bất kỳ thứ tự nào và đọc lại chúng theo thứ tự đã sắp xếp.

Bây giờ chúng ta có thể làm cho storage engine (cỗ máy lưu trữ) của mình hoạt động như sau:

- Khi một thao tác ghi đến, thêm nó vào một cấu trúc dữ liệu cây cân bằng trong bộ nhớ (ví dụ, một red-black tree). Cây trong bộ nhớ này đôi khi được gọi là memtable.
- Khi memtable lớn hơn một ngưỡng nào đó—thường là vài megabyte—ghi nó ra đĩa thành một file SSTable. Việc này có thể được thực hiện hiệu quả vì cây vốn đã duy trì các cặp khóa-giá trị được sắp xếp theo khóa. File SSTable mới trở thành segment mới nhất của database. Trong khi SSTable đang được ghi ra đĩa, các thao tác ghi có thể tiếp tục vào một instance memtable mới.
- Để phục vụ một yêu cầu đọc, trước tiên hãy thử tìm khóa trong memtable, sau đó trong segment trên đĩa mới nhất, rồi đến segment cũ hơn kế tiếp, v.v.
- Thỉnh thoảng, chạy một quá trình gộp (merging) và compaction ở chế độ nền để kết hợp các file segment và loại bỏ các giá trị đã bị ghi đè hoặc đã bị xóa.

Cơ chế này hoạt động rất tốt. Nó chỉ gặp một vấn đề duy nhất: nếu database bị crash (sập), các thao tác ghi mới nhất (đang nằm trong memtable nhưng chưa được ghi ra đĩa) sẽ bị mất. Để tránh vấn đề đó, chúng ta có thể giữ một log riêng trên đĩa, mà mỗi thao tác ghi sẽ được nối thêm (append) vào ngay lập tức, giống hệt như trong phần trước. Log đó không theo thứ tự đã sắp xếp, nhưng điều đó không quan trọng, vì mục đích duy nhất của nó là khôi phục memtable sau một lần crash. Mỗi khi memtable được ghi ra thành một SSTable, log tương ứng có thể bị loại bỏ.

#### Tạo ra một LSM-tree từ các SSTable

Thuật toán được mô tả ở đây về cơ bản chính là thuật toán được dùng trong LevelDB [6] và RocksDB [7], các thư viện storage engine kiểu key-value được thiết kế để nhúng vào các ứng dụng khác. Ngoài những thứ khác, LevelDB có thể được dùng trong Riak như một giải pháp thay thế cho Bitcask. Các storage engine tương tự được dùng trong Cassandra và HBase [8], cả hai đều được truyền cảm hứng từ bài báo Bigtable của Google [9] (bài báo đã giới thiệu các thuật ngữ SSTable và memtable).

Ban đầu, cấu trúc đánh chỉ mục (indexing structure) này được Patrick O'Neil và cộng sự mô tả dưới tên gọi Log-Structured Merge-Tree (cây gộp dạng log-structured), hay LSM-Tree [10], xây dựng dựa trên công trình trước đó về các hệ thống file dạng log-structured (log-structured filesystems) [11]. Các storage engine dựa trên nguyên lý gộp và nén dọn (merging and compacting) các file đã sắp xếp này thường được gọi là LSM storage engine.

Lucene, một indexing engine (cỗ máy đánh chỉ mục) cho tìm kiếm toàn văn (full-text search) được Elasticsearch và Solr sử dụng, dùng một phương pháp tương tự để lưu trữ từ điển thuật ngữ (term dictionary) của nó [12, 13]. Một full-text index (chỉ mục toàn văn) phức tạp hơn nhiều so với một key-value index nhưng dựa trên một ý tưởng tương tự: cho một từ trong câu truy vấn tìm kiếm, tìm tất cả các tài liệu (trang web, mô tả sản phẩm, v.v.) có nhắc đến từ đó. Điều này được hiện thực bằng một cấu trúc key-value, trong đó khóa là một từ (một term, tức thuật ngữ) và giá trị là danh sách các ID của tất cả các tài liệu chứa từ đó (postings list — danh sách bài đăng/danh sách tài liệu). Trong Lucene, ánh xạ từ term sang postings list này được lưu trong các file đã sắp xếp giống kiểu SSTable, và chúng được gộp ở chế độ nền khi cần [14].

#### Tối ưu hóa hiệu năng

Như mọi khi, có rất nhiều chi tiết được đưa vào để làm cho một storage engine hoạt động tốt trong thực tế. Ví dụ, thuật toán LSM-tree có thể chậm khi tra cứu các khóa không tồn tại trong database: bạn phải kiểm tra memtable, rồi các segment lùi dần đến tận segment cũ nhất (có thể phải đọc từ đĩa cho mỗi segment) trước khi có thể chắc chắn rằng khóa đó không tồn tại. Để tối ưu kiểu truy cập này, các storage engine thường dùng thêm Bloom filter [15]. (Bloom filter là một cấu trúc dữ liệu tiết kiệm bộ nhớ dùng để xấp xỉ nội dung của một tập hợp. Nó có thể cho bạn biết liệu một khóa có không xuất hiện trong database hay không, và nhờ đó tiết kiệm được nhiều lần đọc đĩa không cần thiết đối với các khóa không tồn tại.)

Cũng có những chiến lược khác nhau để xác định thứ tự và thời điểm các SSTable được nén dọn và gộp lại như thế nào. Các lựa chọn phổ biến nhất là size-tiered (nén dọn theo tầng kích thước) và leveled compaction (nén dọn theo cấp). LevelDB và RocksDB dùng leveled compaction (do đó mới có tên LevelDB), HBase dùng size-tiered, còn Cassandra thì hỗ trợ cả hai [16]. Trong size-tiered compaction, các SSTable mới hơn và nhỏ hơn được gộp lần lượt vào các SSTable cũ hơn và lớn hơn. Trong leveled compaction, khoảng khóa (key range) được chia nhỏ thành các SSTable nhỏ hơn và dữ liệu cũ hơn được chuyển vào các "level" (cấp) riêng biệt, điều này cho phép quá trình compaction diễn ra một cách tăng dần (incremental) hơn và sử dụng ít dung lượng đĩa hơn.

Mặc dù có nhiều điểm tinh tế, ý tưởng cơ bản của LSM-tree—duy trì một chuỗi nối tầng (cascade) các SSTable được gộp ở chế độ nền—là đơn giản và hiệu quả. Ngay cả khi tập dữ liệu lớn hơn nhiều so với bộ nhớ khả dụng, nó vẫn tiếp tục hoạt động tốt. Vì dữ liệu được lưu trữ theo thứ tự đã sắp xếp, bạn có thể thực hiện hiệu quả các range query (truy vấn theo khoảng — quét tất cả các khóa từ một giá trị tối thiểu nào đó cho đến một giá trị tối đa nào đó), và bởi vì các thao tác ghi xuống đĩa là tuần tự nên LSM-tree có thể hỗ trợ throughput ghi (thông lượng ghi) cao đến mức đáng kinh ngạc.


### B-Trees (Cây B)

Các index dạng log-structured (cấu trúc nhật ký) mà chúng ta đã thảo luận cho đến giờ đang dần được chấp nhận, nhưng chúng không phải là loại index phổ biến nhất. Cấu trúc đánh chỉ mục được sử dụng rộng rãi nhất lại khá khác biệt: đó là B-tree (cây B).

Được giới thiệu vào năm 1970 [17] và được gọi là "có mặt ở khắp nơi" (ubiquitous) chưa đầy 10 năm sau đó [18], B-tree đã đứng vững trước thử thách của thời gian rất tốt. Chúng vẫn là cách triển khai index tiêu chuẩn trong gần như tất cả các cơ sở dữ liệu quan hệ (relational database), và nhiều cơ sở dữ liệu phi quan hệ (nonrelational database) cũng sử dụng chúng. Giống như SSTable, B-tree giữ các cặp key-value (khóa-giá trị) được sắp xếp theo key, điều này cho phép tra cứu key-value và truy vấn theo khoảng (range query) một cách hiệu quả. Nhưng điểm tương đồng chỉ dừng lại ở đó: B-tree có một triết lý thiết kế rất khác biệt.

Các index dạng log-structured mà chúng ta đã thấy trước đó chia nhỏ cơ sở dữ liệu thành các segment (đoạn) có kích thước thay đổi, thường có kích thước vài megabyte trở lên, và luôn ghi một segment một cách tuần tự. Ngược lại, B-tree chia nhỏ cơ sở dữ liệu thành các block (khối) hoặc page (trang) có kích thước cố định, theo truyền thống là 4 KB (đôi khi lớn hơn), và đọc hoặc ghi một page mỗi lần. Thiết kế này tương ứng chặt chẽ hơn với phần cứng nền tảng bên dưới, vì các đĩa cũng được sắp xếp thành các block có kích thước cố định.

Mỗi page có thể được nhận diện bằng một địa chỉ (address) hoặc vị trí (location), điều này cho phép một page tham chiếu đến một page khác—tương tự như một con trỏ (pointer), nhưng nằm trên đĩa thay vì trong bộ nhớ. Chúng ta có thể sử dụng các tham chiếu page này để xây dựng một cây các page, như được minh họa trong Hình 3-6.

_(Hình 3-6: Tra cứu một key bằng B-tree index. Bắt đầu từ page gốc (root), đi theo các tham chiếu page qua các page trung gian dựa trên ranh giới khoảng khóa, cho đến khi tới được leaf page (trang lá) chứa key cần tìm.)_

**Hình 3-6. Tra cứu một key bằng B-tree index.**

Một page được chỉ định làm gốc (root) của B-tree; mỗi khi bạn muốn tra cứu một key trong index, bạn bắt đầu từ đây. Page này chứa một vài key và các tham chiếu đến các page con (child page). Mỗi page con chịu trách nhiệm cho một khoảng key liên tục, và các key nằm giữa các tham chiếu cho biết ranh giới giữa các khoảng đó nằm ở đâu.

Trong ví dụ ở Hình 3-6, chúng ta đang tìm kiếm key 251, vậy nên chúng ta biết rằng mình cần đi theo tham chiếu page nằm giữa các ranh giới 200 và 300. Điều đó đưa chúng ta đến một page trông tương tự, page này chia nhỏ khoảng 200–300 thành các khoảng con (subrange).

Cuối cùng, chúng ta đi xuống đến một page chứa các key riêng lẻ (một leaf page, tức trang lá), page này hoặc chứa giá trị cho mỗi key ngay tại chỗ (inline) hoặc chứa các tham chiếu đến những page nơi có thể tìm thấy các giá trị.

Số lượng tham chiếu đến các page con trong một page của B-tree được gọi là branching factor (hệ số phân nhánh). Ví dụ, trong Hình 3-6, branching factor là sáu. Trên thực tế, branching factor phụ thuộc vào lượng không gian cần thiết để lưu trữ các tham chiếu page và các ranh giới khoảng, nhưng thường là vài trăm.

Nếu bạn muốn cập nhật giá trị cho một key đã tồn tại trong B-tree, bạn tìm leaf page chứa key đó, thay đổi giá trị trong page đó, và ghi page đó trở lại đĩa (mọi tham chiếu đến page đó vẫn còn hợp lệ). Nếu bạn muốn thêm một key mới, bạn cần tìm page có khoảng bao trùm key mới và thêm key đó vào page đó. Nếu không có đủ không gian trống trong page để chứa key mới, page đó được tách (split) thành hai page chứa một nửa (half-full), và page cha (parent page) được cập nhật để phản ánh sự phân chia mới của các khoảng key—xem Hình 3-7.[^ii]

_(Hình 3-7: Mở rộng một B-tree bằng cách tách một page. Khi một page bị đầy, nó được tách thành hai page và page cha được cập nhật với ranh giới khoảng mới.)_

**Hình 3-7. Mở rộng một B-tree bằng cách tách một page.**

Thuật toán này đảm bảo rằng cây vẫn cân bằng (balanced): một B-tree với n key luôn có độ sâu là O(log n). Hầu hết các cơ sở dữ liệu đều có thể vừa khít trong một B-tree có độ sâu ba hoặc bốn cấp, vì vậy bạn không cần phải đi theo nhiều tham chiếu page để tìm page mà bạn đang tìm kiếm. (Một cây bốn cấp gồm các page 4 KB với branching factor là 500 có thể lưu trữ tới 256 TB.)

#### Making B-trees reliable (Làm cho B-tree đáng tin cậy)

Thao tác ghi cơ bản nền tảng của một B-tree là ghi đè (overwrite) một page trên đĩa bằng dữ liệu mới. Người ta giả định rằng việc ghi đè không làm thay đổi vị trí của page; nghĩa là, tất cả các tham chiếu đến page đó vẫn còn nguyên vẹn khi page được ghi đè. Điều này hoàn toàn trái ngược với các index dạng log-structured như LSM-tree, vốn chỉ ghi thêm vào cuối file (append) (và cuối cùng xóa các file lỗi thời) nhưng không bao giờ sửa đổi file tại chỗ (in place).

Bạn có thể hình dung việc ghi đè một page trên đĩa như một thao tác phần cứng thực sự. Trên một ổ cứng từ (magnetic hard drive), điều này có nghĩa là di chuyển đầu đọc đĩa (disk head) đến đúng vị trí, chờ cho đúng vị trí trên đĩa quay (platter) xoay đến, rồi ghi đè đúng sector (cung từ) bằng dữ liệu mới. Trên SSD, những gì xảy ra có phần phức tạp hơn, do thực tế là một SSD phải xóa và ghi lại các block khá lớn của một chip lưu trữ mỗi lần [19].

Hơn nữa, một số thao tác đòi hỏi phải ghi đè nhiều page khác nhau. Ví dụ, nếu bạn tách một page vì một thao tác chèn (insertion) khiến nó bị quá đầy, bạn cần ghi hai page vừa được tách, và đồng thời ghi đè page cha của chúng để cập nhật các tham chiếu đến hai page con. Đây là một thao tác nguy hiểm, bởi vì nếu cơ sở dữ liệu bị sập (crash) sau khi chỉ một số page đã được ghi, bạn sẽ kết thúc với một index bị hỏng (corrupted) (ví dụ, có thể có một page mồ côi (orphan page) không phải là con của bất kỳ page cha nào).

Để làm cho cơ sở dữ liệu có khả năng chống chịu trước các sự cố sập, các cách triển khai B-tree thường bao gồm một cấu trúc dữ liệu bổ sung trên đĩa: một write-ahead log (WAL, nhật ký ghi trước, còn được gọi là redo log, nhật ký làm lại). Đây là một file chỉ-ghi-thêm (append-only) mà mọi sửa đổi B-tree phải được ghi vào đó trước khi nó có thể được áp dụng lên các page của chính cây. Khi cơ sở dữ liệu khởi động lại sau một sự cố sập, log này được dùng để khôi phục B-tree trở về trạng thái nhất quán (consistent state) [5, 20].

Một sự phức tạp bổ sung khi cập nhật các page tại chỗ là cần phải có sự kiểm soát đồng thời (concurrency control) cẩn thận nếu nhiều thread (luồng) sẽ truy cập B-tree cùng một lúc—nếu không một thread có thể nhìn thấy cây ở trạng thái không nhất quán. Điều này thường được thực hiện bằng cách bảo vệ các cấu trúc dữ liệu của cây bằng latch (các khóa nhẹ - lightweight lock). Các phương pháp log-structured đơn giản hơn về mặt này, bởi vì chúng thực hiện toàn bộ việc trộn (merging) ở chế độ nền (background) mà không can thiệp vào các truy vấn đang đến, và thỉnh thoảng hoán đổi (swap) một cách nguyên tử (atomically) các segment cũ lấy các segment mới.

#### B-tree optimizations (Các tối ưu hóa cho B-tree)

Vì B-tree đã tồn tại từ rất lâu, không có gì đáng ngạc nhiên khi nhiều tối ưu hóa đã được phát triển qua các năm. Chỉ kể ra một vài cái:

- Thay vì ghi đè các page và duy trì một WAL để phục hồi sau sự cố sập, một số cơ sở dữ liệu (như LMDB) sử dụng cơ chế copy-on-write (sao chép khi ghi) [21]. Một page đã được sửa đổi được ghi vào một vị trí khác, và một phiên bản mới của các page cha trong cây được tạo ra, trỏ đến vị trí mới. Phương pháp này cũng hữu ích cho việc kiểm soát đồng thời (concurrency control), như chúng ta sẽ thấy trong "Snapshot Isolation and Repeatable Read" ở trang 237.

- Chúng ta có thể tiết kiệm không gian trong các page bằng cách không lưu trữ toàn bộ key, mà viết tắt nó. Đặc biệt trong các page nằm ở phần bên trong (interior) của cây, các key chỉ cần cung cấp đủ thông tin để đóng vai trò là ranh giới giữa các khoảng key. Việc nhồi nhét nhiều key hơn vào một page cho phép cây có branching factor cao hơn, và do đó có ít cấp hơn.[^iii]

- Nói chung, các page có thể được đặt ở bất kỳ đâu trên đĩa; không có gì đòi hỏi các page có khoảng key gần nhau phải nằm gần nhau trên đĩa. Nếu một truy vấn cần quét qua một phần lớn của khoảng key theo thứ tự đã sắp xếp, cách bố trí từng-page-một (page-by-page) đó có thể không hiệu quả, bởi vì có thể cần một lần tìm kiếm trên đĩa (disk seek) cho mỗi page được đọc. Do đó, nhiều cách triển khai B-tree cố gắng bố trí cây sao cho các leaf page xuất hiện theo thứ tự tuần tự trên đĩa. Tuy nhiên, rất khó để duy trì thứ tự đó khi cây phát triển. Ngược lại, vì LSM-tree ghi lại các segment lớn của bộ lưu trữ trong một lần khi trộn, nên việc giữ các key tuần tự nằm gần nhau trên đĩa dễ dàng hơn đối với chúng.

- Các con trỏ bổ sung đã được thêm vào cây. Ví dụ, mỗi leaf page có thể có các tham chiếu đến các page anh em (sibling page) ở bên trái và bên phải của nó, điều này cho phép quét các key theo thứ tự mà không cần phải nhảy ngược lại các page cha.

- Các biến thể của B-tree như fractal tree (cây fractal) [22] vay mượn một số ý tưởng log-structured để giảm số lần disk seek (và chúng chẳng liên quan gì đến fractal cả).

[^ii]: Việc chèn một key mới vào một B-tree khá trực quan, nhưng việc xóa một key (trong khi vẫn giữ cây cân bằng) thì có phần phức tạp hơn [2].


### So sánh B-Tree và LSM-Tree

Mặc dù các bản triển khai (implementation) B-tree nhìn chung trưởng thành hơn các bản triển khai LSM-tree, LSM-tree cũng thú vị nhờ những đặc tính hiệu năng (performance characteristics) của nó. Theo kinh nghiệm chung (rule of thumb), LSM-tree thường nhanh hơn cho việc ghi (write), trong khi B-tree được cho là nhanh hơn cho việc đọc (read) [23]. Đọc thường chậm hơn trên LSM-tree vì chúng phải kiểm tra nhiều cấu trúc dữ liệu (data structure) và SSTable khác nhau ở các giai đoạn compaction khác nhau.

Tuy nhiên, các phép đo hiệu năng (benchmark) thường không cho kết luận dứt khoát và nhạy cảm với các chi tiết của khối lượng công việc (workload). Bạn cần kiểm thử các hệ thống với khối lượng công việc cụ thể của riêng bạn để có một so sánh hợp lệ. Trong phần này chúng ta sẽ thảo luận ngắn gọn một vài điều đáng cân nhắc khi đo lường hiệu năng của một storage engine (engine lưu trữ).

[^iii]: Biến thể này đôi khi được gọi là B+ tree, mặc dù tối ưu hóa này phổ biến đến mức nó thường không được phân biệt với các biến thể B-tree khác.

#### Ưu điểm của LSM-tree

Một index B-tree phải ghi mỗi mẩu dữ liệu ít nhất hai lần: một lần vào write-ahead log (WAL — nhật ký ghi trước), và một lần vào chính trang cây (tree page) (và có lẽ thêm một lần nữa khi các trang bị tách ra). Cũng có thêm chi phí (overhead) từ việc phải ghi cả một trang mỗi lần, ngay cả khi chỉ có vài byte trong trang đó thay đổi. Một số storage engine thậm chí ghi đè cùng một trang hai lần để tránh kết cục là có một trang bị cập nhật dở dang (partially updated) trong trường hợp mất điện [24, 25].

Các index log-structured (cấu trúc dạng nhật ký) cũng ghi lại dữ liệu nhiều lần do việc compaction và trộn (merge) các SSTable lặp đi lặp lại. Hiệu ứng này—một lần ghi vào cơ sở dữ liệu dẫn đến nhiều lần ghi xuống đĩa trong suốt vòng đời của cơ sở dữ liệu—được gọi là write amplification (khuếch đại ghi). Nó là mối quan ngại đặc biệt trên các ổ SSD, vốn chỉ có thể ghi đè các block (khối) một số lần giới hạn trước khi bị hao mòn.

Trong các ứng dụng nặng về ghi (write-heavy), nút thắt cổ chai hiệu năng (performance bottleneck) có thể là tốc độ mà cơ sở dữ liệu có thể ghi xuống đĩa. Trong trường hợp này, write amplification có một chi phí hiệu năng trực tiếp: storage engine càng ghi nhiều xuống đĩa, thì số lần ghi mỗi giây mà nó có thể xử lý trong phạm vi băng thông đĩa (disk bandwidth) khả dụng càng ít.

Hơn nữa, LSM-tree thường có khả năng duy trì thông lượng ghi (write throughput) cao hơn B-tree, một phần vì đôi khi chúng có write amplification thấp hơn (mặc dù điều này phụ thuộc vào cấu hình của storage engine và khối lượng công việc), và một phần vì chúng ghi tuần tự (sequentially) các tập tin SSTable đã được nén gọn thay vì phải ghi đè nhiều trang trong cây [26]. Sự khác biệt này đặc biệt quan trọng trên các ổ cứng từ tính (magnetic hard drive), nơi mà ghi tuần tự (sequential write) nhanh hơn nhiều so với ghi ngẫu nhiên (random write).

LSM-tree có thể được nén (compress) tốt hơn, và do đó thường tạo ra các tập tin nhỏ hơn trên đĩa so với B-tree. Các storage engine B-tree để lại một phần không gian đĩa không được sử dụng do phân mảnh (fragmentation): khi một trang bị tách ra hoặc khi một hàng (row) không vừa với một trang hiện có, một phần không gian trong trang vẫn không được sử dụng. Vì LSM-tree không định hướng theo trang (page-oriented) và định kỳ ghi lại các SSTable để loại bỏ phân mảnh, chúng có chi phí lưu trữ (storage overhead) thấp hơn, đặc biệt khi sử dụng leveled compaction (compaction theo tầng) [27].

Trên nhiều ổ SSD, firmware sử dụng bên trong một thuật toán log-structured để biến các lần ghi ngẫu nhiên thành các lần ghi tuần tự trên các chip lưu trữ bên dưới, nên tác động của mẫu hình ghi (write pattern) của storage engine ít rõ rệt hơn [19]. Tuy nhiên, write amplification thấp hơn và phân mảnh giảm đi vẫn có lợi trên SSD: việc biểu diễn dữ liệu một cách gọn gàng hơn cho phép nhiều yêu cầu đọc và ghi hơn trong phạm vi băng thông I/O khả dụng.

#### Nhược điểm của LSM-tree

Một nhược điểm của lưu trữ log-structured là quá trình compaction đôi khi có thể can thiệp vào hiệu năng của các thao tác đọc và ghi đang diễn ra. Mặc dù các storage engine cố gắng thực hiện compaction một cách tăng dần (incrementally) và không ảnh hưởng đến truy cập đồng thời (concurrent access), đĩa có tài nguyên giới hạn, nên rất dễ xảy ra trường hợp một yêu cầu cần phải chờ trong khi đĩa hoàn thành một thao tác compaction tốn kém. Tác động lên thông lượng (throughput) và thời gian phản hồi (response time) trung bình thường nhỏ, nhưng ở các phân vị (percentile) cao hơn (xem mục "Describing Performance" ở trang 13) thì thời gian phản hồi của các truy vấn tới các storage engine log-structured đôi khi có thể khá cao, và B-tree có thể dễ dự đoán hơn [28].

Một vấn đề khác với compaction nảy sinh ở thông lượng ghi cao: băng thông ghi hữu hạn của đĩa cần được chia sẻ giữa lần ghi ban đầu (ghi log và đẩy/flush một memtable xuống đĩa) và các luồng (thread) compaction chạy ở chế độ nền (background). Khi ghi vào một cơ sở dữ liệu rỗng, toàn bộ băng thông đĩa có thể được dùng cho lần ghi ban đầu, nhưng cơ sở dữ liệu càng lớn lên thì càng cần nhiều băng thông đĩa cho compaction.

Nếu thông lượng ghi cao và compaction không được cấu hình cẩn thận, có thể xảy ra trường hợp compaction không theo kịp tốc độ của các lần ghi đến. Trong trường hợp này, số lượng segment (đoạn) chưa được trộn trên đĩa cứ tiếp tục tăng lên cho đến khi bạn hết dung lượng đĩa, và việc đọc cũng chậm đi vì chúng cần kiểm tra nhiều tập tin segment hơn. Thông thường, các storage engine dựa trên SSTable không tiết chế (throttle) tốc độ của các lần ghi đến, ngay cả khi compaction không theo kịp, nên bạn cần giám sát (monitoring) một cách tường minh để phát hiện tình huống này [29, 30].

Một ưu điểm của B-tree là mỗi khóa (key) tồn tại ở đúng một nơi duy nhất trong index, trong khi một storage engine log-structured có thể có nhiều bản sao của cùng một khóa trong các segment khác nhau. Khía cạnh này khiến B-tree hấp dẫn trong các cơ sở dữ liệu muốn cung cấp ngữ nghĩa giao dịch (transactional semantics) mạnh: trong nhiều cơ sở dữ liệu quan hệ (relational database), sự cô lập giao dịch (transaction isolation) được triển khai bằng cách dùng khóa (lock) trên các khoảng (range) khóa, và trong một index B-tree, các lock đó có thể được gắn trực tiếp vào cây [5]. Ở Chương 7 chúng ta sẽ thảo luận điểm này chi tiết hơn.

B-tree đã ăn sâu (ingrained) vào kiến trúc của các cơ sở dữ liệu và cung cấp hiệu năng tốt một cách nhất quán cho nhiều khối lượng công việc, nên khó có khả năng chúng sẽ biến mất trong tương lai gần. Trong các kho dữ liệu (datastore) mới, các index log-structured đang ngày càng trở nên phổ biến. Không có quy tắc nhanh chóng và dễ dàng nào để xác định loại storage engine nào tốt hơn cho trường hợp sử dụng của bạn, nên đáng để kiểm thử bằng thực nghiệm (empirically).


### Các cấu trúc đánh chỉ mục khác (Other Indexing Structures)

Cho đến giờ, chúng ta mới chỉ thảo luận về các chỉ mục key-value (chỉ mục khóa-giá trị), giống như chỉ mục khóa chính (primary key index) trong mô hình quan hệ (relational model). Một khóa chính (primary key) định danh duy nhất một hàng (row) trong bảng quan hệ, hoặc một document (tài liệu) trong cơ sở dữ liệu document, hoặc một đỉnh (vertex) trong cơ sở dữ liệu đồ thị (graph database). Các bản ghi (record) khác trong cơ sở dữ liệu có thể tham chiếu đến hàng/document/đỉnh đó bằng khóa chính (hoặc ID) của nó, và chỉ mục được dùng để phân giải (resolve) những tham chiếu như vậy.

Việc có các secondary index (chỉ mục thứ cấp) cũng rất phổ biến. Trong cơ sở dữ liệu quan hệ, bạn có thể tạo ra nhiều secondary index trên cùng một bảng bằng lệnh `CREATE INDEX`, và chúng thường rất quan trọng để thực hiện các phép join (kết nối) một cách hiệu quả. Ví dụ, trong Hình 2-1 ở Chương 2, nhiều khả năng bạn sẽ có một secondary index trên cột `user_id` để có thể tìm thấy tất cả các hàng thuộc về cùng một người dùng trong mỗi bảng.

Một secondary index có thể được xây dựng dễ dàng từ một chỉ mục key-value. Điểm khác biệt chính là các khóa không phải là duy nhất; tức là có thể có nhiều hàng (document, đỉnh) cùng có một khóa giống nhau. Điều này có thể được giải quyết theo hai cách: hoặc bằng cách làm cho mỗi giá trị trong chỉ mục là một danh sách các định danh hàng (row identifier) khớp với khóa đó (giống như một postings list trong chỉ mục tìm kiếm toàn văn - full-text index), hoặc bằng cách làm cho mỗi khóa trở nên duy nhất bằng cách nối thêm một định danh hàng vào nó. Theo cách nào đi nữa, cả B-tree lẫn chỉ mục log-structured đều có thể được dùng làm secondary index.

#### Lưu trữ giá trị bên trong chỉ mục (Storing values within the index)

Khóa trong một chỉ mục là thứ mà các truy vấn tìm kiếm, nhưng giá trị có thể là một trong hai thứ: nó có thể là chính hàng (document, đỉnh) đang được nói đến, hoặc nó có thể là một tham chiếu đến hàng được lưu trữ ở nơi khác. Trong trường hợp sau, nơi mà các hàng được lưu trữ được gọi là heap file (tệp đống), và nó lưu trữ dữ liệu không theo một thứ tự cụ thể nào (nó có thể là append-only - chỉ ghi thêm, hoặc nó có thể theo dõi các hàng đã bị xóa để sau này ghi đè chúng bằng dữ liệu mới). Cách tiếp cận dùng heap file là phổ biến vì nó tránh được việc nhân bản dữ liệu khi có nhiều secondary index: mỗi chỉ mục chỉ tham chiếu đến một vị trí trong heap file, còn dữ liệu thực sự được giữ ở một chỗ.

Khi cập nhật một giá trị mà không thay đổi khóa, cách tiếp cận dùng heap file có thể khá hiệu quả: bản ghi có thể được ghi đè tại chỗ (in place), với điều kiện là giá trị mới không lớn hơn giá trị cũ. Tình huống sẽ phức tạp hơn nếu giá trị mới lớn hơn, vì nó có lẽ cần được di chuyển đến một vị trí mới trong heap nơi có đủ chỗ. Trong trường hợp đó, hoặc là tất cả các chỉ mục cần được cập nhật để trỏ đến vị trí heap mới của bản ghi, hoặc một con trỏ chuyển tiếp (forwarding pointer) được để lại tại vị trí heap cũ [5].

Trong một số tình huống, bước nhảy thêm từ chỉ mục đến heap file là một thiệt hại quá lớn về hiệu năng đối với các thao tác đọc, nên có thể sẽ mong muốn lưu trữ hàng được đánh chỉ mục trực tiếp bên trong chỉ mục. Cái này được gọi là clustered index (chỉ mục phân cụm). Ví dụ, trong storage engine (công cụ lưu trữ) InnoDB của MySQL, khóa chính của một bảng luôn là một clustered index, và các secondary index tham chiếu đến khóa chính (chứ không phải đến một vị trí heap file) [31]. Trong SQL Server, bạn có thể chỉ định một clustered index cho mỗi bảng [32].

Một phương án dung hòa giữa clustered index (lưu trữ toàn bộ dữ liệu hàng bên trong chỉ mục) và nonclustered index (chỉ lưu trữ các tham chiếu đến dữ liệu bên trong chỉ mục) được gọi là covering index (chỉ mục bao phủ) hay index with included columns (chỉ mục có các cột được bao gồm), nó lưu trữ một số cột của bảng bên trong chỉ mục [33]. Điều này cho phép một số truy vấn được trả lời chỉ bằng cách dùng chỉ mục (trong trường hợp đó, chỉ mục được gọi là cover - bao phủ - truy vấn) [32].

Như với bất kỳ kiểu nhân bản dữ liệu nào, clustered index và covering index có thể tăng tốc các thao tác đọc, nhưng chúng đòi hỏi thêm dung lượng lưu trữ và có thể gây thêm phụ phí (overhead) cho các thao tác ghi. Cơ sở dữ liệu cũng cần phải nỗ lực thêm để thực thi các đảm bảo giao dịch (transactional guarantee), bởi vì ứng dụng không nên thấy những sự không nhất quán (inconsistency) do việc nhân bản gây ra.

#### Chỉ mục đa cột (Multi-column indexes)

Các chỉ mục được thảo luận cho đến giờ chỉ ánh xạ một khóa đơn lẻ tới một giá trị. Điều đó là không đủ nếu chúng ta cần truy vấn nhiều cột của một bảng (hoặc nhiều trường trong một document) cùng một lúc.

Loại multi-column index (chỉ mục đa cột) phổ biến nhất được gọi là concatenated index (chỉ mục nối ghép), nó đơn giản kết hợp nhiều trường thành một khóa bằng cách nối cột này vào cột kia (định nghĩa chỉ mục chỉ rõ thứ tự mà các trường được nối ghép). Điều này giống như một cuốn danh bạ điện thoại bằng giấy kiểu cũ, vốn cung cấp một chỉ mục từ (họ, tên) tới số điện thoại. Nhờ thứ tự sắp xếp, chỉ mục này có thể được dùng để tìm tất cả những người có một họ cụ thể, hoặc tất cả những người có một tổ hợp họ-tên cụ thể. Tuy nhiên, chỉ mục này lại vô dụng nếu bạn muốn tìm tất cả những người có một tên (first name) cụ thể.

Multi-dimensional index (chỉ mục đa chiều) là một cách tổng quát hơn để truy vấn nhiều cột cùng một lúc, điều này đặc biệt quan trọng đối với dữ liệu địa không gian (geospatial data). Ví dụ, một trang web tìm kiếm nhà hàng có thể có một cơ sở dữ liệu chứa vĩ độ (latitude) và kinh độ (longitude) của mỗi nhà hàng. Khi một người dùng đang xem các nhà hàng trên bản đồ, trang web cần tìm kiếm tất cả các nhà hàng nằm trong vùng bản đồ hình chữ nhật mà người dùng đang xem hiện tại. Việc này đòi hỏi một truy vấn theo khoảng hai chiều (two-dimensional range query) như sau:

```sql
SELECT * FROM restaurants WHERE latitude > 51.4946 AND latitude < 51.5079
AND longitude > -0.1162 AND longitude < -0.1004;
```

Một chỉ mục B-tree hoặc LSM-tree tiêu chuẩn không thể trả lời loại truy vấn đó một cách hiệu quả: nó có thể cho bạn hoặc là tất cả các nhà hàng trong một khoảng vĩ độ (nhưng ở bất kỳ kinh độ nào), hoặc là tất cả các nhà hàng trong một khoảng kinh độ (nhưng ở bất cứ đâu giữa Bắc Cực và Nam Cực), nhưng không thể cả hai cùng một lúc.

Một lựa chọn là chuyển đổi một vị trí hai chiều thành một con số đơn lẻ bằng cách dùng một đường cong lấp đầy không gian (space-filling curve), rồi sau đó dùng một chỉ mục B-tree thông thường [34]. Phổ biến hơn, người ta dùng các chỉ mục không gian (spatial index) chuyên biệt như R-tree. Ví dụ, PostGIS triển khai các chỉ mục địa không gian dưới dạng R-tree bằng cách dùng tiện ích đánh chỉ mục Generalized Search Tree (Cây Tìm kiếm Tổng quát) của PostgreSQL [35]. Chúng ta không có chỗ để mô tả chi tiết về R-tree ở đây, nhưng có rất nhiều tài liệu viết về chúng.

Một ý tưởng thú vị là multi-dimensional index không chỉ dành cho các vị trí địa lý. Ví dụ, trên một trang web thương mại điện tử, bạn có thể dùng một chỉ mục ba chiều trên các chiều (đỏ, xanh lá, xanh dương) để tìm kiếm các sản phẩm trong một khoảng màu sắc nhất định, hoặc trong một cơ sở dữ liệu về các quan trắc thời tiết, bạn có thể có một chỉ mục hai chiều trên (ngày, nhiệt độ) để tìm kiếm hiệu quả tất cả các quan trắc trong năm 2013 mà nhiệt độ nằm trong khoảng từ 25 đến 30℃. Với một chỉ mục một chiều, bạn sẽ phải hoặc là quét qua tất cả các bản ghi của năm 2013 (bất kể nhiệt độ) rồi lọc chúng theo nhiệt độ, hoặc làm ngược lại. Một chỉ mục 2D có thể thu hẹp phạm vi theo dấu thời gian (timestamp) và nhiệt độ cùng một lúc. Kỹ thuật này được HyperDex sử dụng [36].

#### Tìm kiếm toàn văn và chỉ mục mờ (Full-text search and fuzzy indexes)

Tất cả các chỉ mục được thảo luận cho đến giờ đều giả định rằng bạn có dữ liệu chính xác và cho phép bạn truy vấn các giá trị chính xác của một khóa, hoặc một khoảng các giá trị của một khóa theo một thứ tự sắp xếp. Điều mà chúng không cho phép bạn làm là tìm kiếm các khóa tương tự, chẳng hạn như các từ bị viết sai chính tả. Kiểu truy vấn mờ (fuzzy querying) như vậy đòi hỏi các kỹ thuật khác.

Ví dụ, các công cụ tìm kiếm toàn văn (full-text search engine) thường cho phép một tìm kiếm cho một từ được mở rộng để bao gồm các từ đồng nghĩa của từ đó, để bỏ qua các biến thể ngữ pháp của các từ, và để tìm kiếm các lần xuất hiện của các từ nằm gần nhau trong cùng một document, cùng với việc hỗ trợ nhiều tính năng khác phụ thuộc vào phân tích ngôn ngữ học của văn bản. Để đối phó với các lỗi gõ (typo) trong các document hoặc truy vấn, Lucene có khả năng tìm kiếm văn bản cho các từ nằm trong một khoảng cách chỉnh sửa (edit distance) nhất định (khoảng cách chỉnh sửa bằng 1 có nghĩa là một chữ cái đã được thêm vào, xóa đi, hoặc thay thế) [37].

Như đã đề cập trong "Tạo một LSM-tree từ các SSTable" ở trang 78, Lucene dùng một cấu trúc giống SSTable cho từ điển thuật ngữ (term dictionary) của nó. Cấu trúc này đòi hỏi một chỉ mục nhỏ trong bộ nhớ (in-memory index) để cho các truy vấn biết tại offset (vị trí dịch chuyển) nào trong tệp đã sắp xếp thì chúng cần tìm một khóa. Trong LevelDB, chỉ mục trong bộ nhớ này là một tập hợp thưa (sparse) gồm một số khóa, nhưng trong Lucene, chỉ mục trong bộ nhớ là một máy trạng thái hữu hạn (finite state automaton) trên các ký tự trong các khóa, tương tự như một trie [38]. Máy trạng thái này có thể được biến đổi thành một Levenshtein automaton, vốn hỗ trợ tìm kiếm hiệu quả các từ nằm trong một khoảng cách chỉnh sửa cho trước [39].

Các kỹ thuật tìm kiếm mờ khác đi theo hướng phân loại document (document classification) và học máy (machine learning). Hãy xem một cuốn sách giáo khoa về truy xuất thông tin (information retrieval) để biết thêm chi tiết [ví dụ, 40].

#### Giữ mọi thứ trong bộ nhớ (Keeping everything in memory)

Các cấu trúc dữ liệu được thảo luận cho đến giờ trong chương này đều là các câu trả lời cho những hạn chế của đĩa (disk). So với bộ nhớ chính (main memory), đĩa thật khó xử lý. Với cả đĩa từ (magnetic disk) lẫn SSD, dữ liệu trên đĩa cần được bố trí một cách cẩn thận nếu bạn muốn có hiệu năng tốt cho các thao tác đọc và ghi. Tuy nhiên, chúng ta vẫn chấp nhận sự khó xử này bởi vì đĩa có hai lợi thế đáng kể: chúng có tính bền vững (durable - nội dung của chúng không bị mất nếu tắt nguồn điện), và chúng có chi phí trên mỗi gigabyte thấp hơn so với RAM.

Khi RAM trở nên rẻ hơn, lập luận về chi phí trên mỗi gigabyte bị xói mòn. Nhiều tập dữ liệu (dataset) đơn giản là không quá lớn, nên việc giữ chúng hoàn toàn trong bộ nhớ là khá khả thi, có thể được phân tán trên nhiều máy. Điều này đã dẫn đến sự phát triển của các cơ sở dữ liệu trong bộ nhớ (in-memory database).

Một số kho key-value trong bộ nhớ (in-memory key-value store), chẳng hạn như Memcached, được dự định chỉ dùng cho mục đích lưu đệm (caching), nơi mà việc dữ liệu bị mất nếu một máy khởi động lại là chấp nhận được. Nhưng các cơ sở dữ liệu trong bộ nhớ khác lại nhắm đến tính bền vững (durability), điều này có thể đạt được bằng phần cứng đặc biệt (chẳng hạn như RAM có nguồn pin dự phòng), bằng cách ghi một log các thay đổi xuống đĩa, bằng cách ghi các snapshot (ảnh chụp) định kỳ xuống đĩa, hoặc bằng cách sao chép (replicate) trạng thái trong bộ nhớ sang các máy khác. Khi một cơ sở dữ liệu trong bộ nhớ được khởi động lại, nó cần nạp lại trạng thái của nó, hoặc từ đĩa hoặc qua mạng từ một bản sao (replica) (trừ khi dùng phần cứng đặc biệt). Dù có ghi xuống đĩa, nó vẫn là một cơ sở dữ liệu trong bộ nhớ, bởi vì đĩa chỉ đơn thuần được dùng làm một log chỉ-ghi-thêm (append-only log) cho mục đích bền vững, còn các thao tác đọc thì được phục vụ hoàn toàn từ bộ nhớ. Việc ghi xuống đĩa cũng có những lợi thế về mặt vận hành: các tệp trên đĩa có thể dễ dàng được sao lưu (backed up), kiểm tra (inspected), và phân tích bởi các tiện ích bên ngoài.

Các sản phẩm như VoltDB, MemSQL, và Oracle TimesTen là các cơ sở dữ liệu trong bộ nhớ với mô hình quan hệ, và các nhà cung cấp khẳng định rằng chúng có thể mang lại những cải thiện lớn về hiệu năng bằng cách loại bỏ tất cả các phụ phí (overhead) gắn liền với việc quản lý các cấu trúc dữ liệu trên đĩa [41, 42]. RAMCloud là một kho key-value trong bộ nhớ mã nguồn mở có tính bền vững (dùng cách tiếp cận log-structured cho cả dữ liệu trong bộ nhớ lẫn dữ liệu trên đĩa) [43]. Redis và Couchbase cung cấp tính bền vững yếu (weak durability) bằng cách ghi xuống đĩa một cách bất đồng bộ (asynchronously).

Trái với trực giác, lợi thế về hiệu năng của các cơ sở dữ liệu trong bộ nhớ không phải là do thực tế rằng chúng không cần đọc từ đĩa. Ngay cả một storage engine dựa trên đĩa cũng có thể không bao giờ cần đọc từ đĩa nếu bạn có đủ bộ nhớ, bởi vì dù sao thì hệ điều hành cũng lưu đệm (cache) các khối đĩa (disk block) được dùng gần đây vào trong bộ nhớ. Đúng hơn, chúng có thể nhanh hơn bởi vì chúng có thể tránh được các phụ phí của việc mã hóa (encoding) các cấu trúc dữ liệu trong bộ nhớ thành một dạng có thể được ghi xuống đĩa [44].

Bên cạnh hiệu năng, một lĩnh vực thú vị khác đối với các cơ sở dữ liệu trong bộ nhớ là việc cung cấp các mô hình dữ liệu vốn khó triển khai với các chỉ mục dựa trên đĩa. Ví dụ, Redis cung cấp một giao diện giống cơ sở dữ liệu cho nhiều cấu trúc dữ liệu khác nhau như hàng đợi ưu tiên (priority queue) và tập hợp (set). Bởi vì nó giữ tất cả dữ liệu trong bộ nhớ, việc triển khai của nó tương đối đơn giản.

Nghiên cứu gần đây cho thấy rằng một kiến trúc cơ sở dữ liệu trong bộ nhớ có thể được mở rộng để hỗ trợ các tập dữ liệu lớn hơn bộ nhớ khả dụng, mà không mang trở lại các phụ phí của một kiến trúc lấy đĩa làm trung tâm (disk-centric) [45]. Cách tiếp cận được gọi là anti-caching này hoạt động bằng cách trục xuất (evict) dữ liệu ít được dùng gần đây nhất từ bộ nhớ xuống đĩa khi không có đủ bộ nhớ, và nạp nó trở lại vào bộ nhớ khi nó được truy cập lại trong tương lai. Điều này tương tự như những gì các hệ điều hành làm với bộ nhớ ảo (virtual memory) và các tệp tráo đổi (swap file), nhưng cơ sở dữ liệu có thể quản lý bộ nhớ hiệu quả hơn so với hệ điều hành, vì nó có thể làm việc ở mức độ chi tiết của từng bản ghi riêng lẻ thay vì các trang bộ nhớ (memory page) nguyên vẹn. Tuy vậy, cách tiếp cận này vẫn đòi hỏi các chỉ mục phải vừa khít hoàn toàn trong bộ nhớ (giống như ví dụ Bitcask ở đầu chương).

Các thay đổi thêm nữa đối với thiết kế storage engine có lẽ sẽ là cần thiết nếu các công nghệ bộ nhớ bất biến (non-volatile memory - NVM) trở nên được áp dụng rộng rãi hơn [46]. Hiện tại, đây là một lĩnh vực nghiên cứu mới, nhưng nó đáng để dõi theo trong tương lai.


## Transaction Processing or Analytics? (Xử lý giao dịch hay Phân tích?)

Trong những ngày đầu của xử lý dữ liệu doanh nghiệp, một thao tác ghi (write) vào cơ sở dữ liệu thường tương ứng với một giao dịch thương mại (commercial transaction) đang diễn ra: thực hiện một lần bán hàng, đặt một đơn hàng với nhà cung cấp, trả lương cho nhân viên, v.v. Khi các cơ sở dữ liệu mở rộng sang những lĩnh vực không liên quan đến việc trao đổi tiền bạc, thuật ngữ transaction (giao dịch) vẫn được giữ lại, để chỉ một nhóm các thao tác đọc và ghi tạo thành một đơn vị logic.

> Một transaction (giao dịch) không nhất thiết phải có các thuộc tính ACID (atomicity – tính nguyên tử, consistency – tính nhất quán, isolation – tính cô lập, và durability – tính bền vững). Transaction processing (xử lý giao dịch) chỉ có nghĩa là cho phép các client thực hiện các thao tác đọc và ghi với độ trễ thấp (low-latency) — trái ngược với các công việc batch processing (xử lý theo lô), vốn chỉ chạy định kỳ (ví dụ, mỗi ngày một lần). Chúng ta sẽ thảo luận về các thuộc tính ACID trong Chương 7 và về batch processing trong Chương 10.

Mặc dù các cơ sở dữ liệu bắt đầu được dùng cho nhiều loại dữ liệu khác nhau — bình luận trên các bài blog, hành động trong một trò chơi, danh bạ trong một sổ địa chỉ, v.v. — nhưng kiểu truy cập (access pattern) cơ bản vẫn tương tự như khi xử lý các giao dịch thương mại. Một ứng dụng thường tra cứu một số lượng nhỏ bản ghi (record) theo một khóa (key) nào đó, bằng cách dùng một index. Các bản ghi được chèn vào hoặc cập nhật dựa trên dữ liệu nhập của người dùng. Vì các ứng dụng này có tính tương tác, nên kiểu truy cập này được biết đến với tên gọi online transaction processing (OLTP – xử lý giao dịch trực tuyến).

Tuy nhiên, các cơ sở dữ liệu cũng bắt đầu được sử dụng ngày càng nhiều cho việc phân tích dữ liệu (data analytics), vốn có những kiểu truy cập rất khác. Thông thường, một truy vấn phân tích (analytic query) cần quét qua một số lượng khổng lồ các bản ghi, chỉ đọc một vài cột (column) trên mỗi bản ghi, và tính toán các thống kê tổng hợp (aggregate statistics) (chẳng hạn như đếm – count, tổng – sum, hoặc trung bình – average) thay vì trả về dữ liệu thô cho người dùng. Ví dụ, nếu dữ liệu của bạn là một bảng các giao dịch bán hàng, thì các truy vấn phân tích có thể là:

- Tổng doanh thu của mỗi cửa hàng của chúng ta trong tháng Một là bao nhiêu?
- Trong đợt khuyến mãi gần đây nhất, chúng ta đã bán được nhiều hơn bình thường bao nhiêu quả chuối?
- Loại thức ăn cho trẻ em thương hiệu nào thường được mua cùng nhất với tã thương hiệu X?

Những truy vấn này thường được viết bởi các nhà phân tích kinh doanh (business analyst), và được đưa vào các báo cáo giúp ban quản lý của một công ty đưa ra các quyết định tốt hơn (business intelligence – trí tuệ kinh doanh). Để phân biệt kiểu sử dụng cơ sở dữ liệu này với transaction processing, nó được gọi là online analytic processing (OLAP – xử lý phân tích trực tuyến) [47].[^iv] Sự khác biệt giữa OLTP và OLAP không phải lúc nào cũng rạch ròi, nhưng một số đặc điểm điển hình được liệt kê trong Bảng 3-1.

_Bảng 3-1. So sánh các đặc điểm của hệ thống xử lý giao dịch so với hệ thống phân tích._

| Thuộc tính | Hệ thống xử lý giao dịch (OLTP) | Hệ thống phân tích (OLAP) |
| --- | --- | --- |
| Kiểu đọc chính (Main read pattern) | Số lượng nhỏ bản ghi mỗi truy vấn, được lấy theo khóa | Tổng hợp trên một số lượng lớn bản ghi |
| Kiểu ghi chính (Main write pattern) | Ghi truy cập ngẫu nhiên (random-access), độ trễ thấp từ dữ liệu nhập của người dùng | Nhập hàng loạt (bulk import – ETL) hoặc luồng sự kiện (event stream) |
| Chủ yếu được sử dụng bởi | Người dùng cuối / khách hàng, thông qua ứng dụng web | Nhà phân tích nội bộ, để hỗ trợ ra quyết định |
| Dữ liệu biểu diễn cái gì | Trạng thái mới nhất của dữ liệu (thời điểm hiện tại) | Lịch sử các sự kiện đã xảy ra theo thời gian |
| Kích thước tập dữ liệu (Dataset size) | Gigabyte đến terabyte | Terabyte đến petabyte |

Ban đầu, cùng một cơ sở dữ liệu được dùng cho cả transaction processing lẫn các truy vấn phân tích. Hóa ra SQL khá linh hoạt về mặt này: nó hoạt động tốt cho cả các truy vấn kiểu OLTP lẫn các truy vấn kiểu OLAP. Tuy nhiên, vào cuối thập niên 1980 và đầu thập niên 1990, xuất hiện một xu hướng là các công ty ngừng sử dụng các hệ thống OLTP của họ cho mục đích phân tích, và thay vào đó chạy việc phân tích trên một cơ sở dữ liệu riêng biệt. Cơ sở dữ liệu riêng biệt này được gọi là data warehouse (kho dữ liệu).

### Data Warehousing

Một doanh nghiệp có thể có hàng chục hệ thống xử lý giao dịch khác nhau: các hệ thống vận hành website hướng tới khách hàng, điều khiển các hệ thống điểm bán hàng (point of sale – checkout, tức quầy thanh toán) tại các cửa hàng vật lý, theo dõi hàng tồn kho trong các nhà kho, lập kế hoạch lộ trình cho các phương tiện, quản lý nhà cung cấp, quản lý nhân viên, v.v. Mỗi hệ thống trong số này đều phức tạp và cần một đội ngũ để duy trì, nên các hệ thống rốt cuộc hoạt động gần như độc lập với nhau.

Các hệ thống OLTP này thường được kỳ vọng phải có tính sẵn sàng cao (highly available) và xử lý các giao dịch với độ trễ thấp, vì chúng thường mang tính quyết định đối với hoạt động của doanh nghiệp. Do đó, các quản trị viên cơ sở dữ liệu (database administrator) bảo vệ chặt chẽ các cơ sở dữ liệu OLTP của họ. Họ thường miễn cưỡng cho phép các nhà phân tích kinh doanh chạy các truy vấn phân tích tùy ý (ad hoc) trên một cơ sở dữ liệu OLTP, vì những truy vấn đó thường tốn kém, quét qua những phần lớn của tập dữ liệu, điều này có thể làm tổn hại đến hiệu năng của các giao dịch đang thực thi đồng thời.

Một data warehouse, ngược lại, là một cơ sở dữ liệu riêng biệt mà các nhà phân tích có thể truy vấn thỏa thích, mà không ảnh hưởng đến các hoạt động OLTP [48]. Data warehouse chứa một bản sao chỉ-đọc (read-only copy) của dữ liệu trong tất cả các hệ thống OLTP khác nhau trong công ty. Dữ liệu được trích xuất (extract) từ các cơ sở dữ liệu OLTP (sử dụng hoặc là một bản kết xuất dữ liệu định kỳ – periodic data dump, hoặc là một luồng cập nhật liên tục – continuous stream of updates), được biến đổi (transform) thành một schema thân thiện với phân tích, được làm sạch, và sau đó được nạp (load) vào data warehouse. Quá trình đưa dữ liệu vào warehouse này được gọi là Extract–Transform–Load (ETL – Trích xuất–Biến đổi–Nạp) và được minh họa trong Hình 3-8.

_(Hình 3-8: Sơ đồ minh họa quy trình ETL — dữ liệu từ nhiều hệ thống OLTP khác nhau được trích xuất, biến đổi và nạp vào một data warehouse duy nhất để phục vụ phân tích.)_

_Hình 3-8. Phác thảo đơn giản hóa của quá trình ETL vào một data warehouse._

Data warehouse hiện nay tồn tại ở hầu hết các doanh nghiệp lớn, nhưng ở các công ty nhỏ thì chúng gần như chưa từng được nghe đến. Điều này có lẽ là vì hầu hết các công ty nhỏ không có nhiều hệ thống OLTP khác nhau đến vậy, và hầu hết các công ty nhỏ có một lượng dữ liệu nhỏ — đủ nhỏ để có thể được truy vấn trong một cơ sở dữ liệu SQL thông thường, hoặc thậm chí được phân tích trong một bảng tính (spreadsheet). Ở một công ty lớn, cần phải làm rất nhiều công việc nặng nhọc để thực hiện một điều vốn đơn giản ở một công ty nhỏ.

Một lợi thế lớn của việc sử dụng một data warehouse riêng biệt, thay vì truy vấn trực tiếp các hệ thống OLTP để phân tích, là data warehouse có thể được tối ưu hóa cho các kiểu truy cập phân tích (analytic access patterns). Hóa ra là các thuật toán lập chỉ mục (indexing algorithm) được thảo luận trong nửa đầu của chương này hoạt động tốt cho OLTP, nhưng không giỏi lắm trong việc trả lời các truy vấn phân tích. Trong phần còn lại của chương này, chúng ta sẽ xem xét các storage engine (công cụ lưu trữ) được tối ưu hóa cho phân tích thay vì cho OLTP.

#### The divergence between OLTP databases and data warehouses (Sự phân kỳ giữa cơ sở dữ liệu OLTP và data warehouse)

Mô hình dữ liệu (data model) của một data warehouse phổ biến nhất là kiểu quan hệ (relational), vì SQL nói chung phù hợp tốt cho các truy vấn phân tích. Có rất nhiều công cụ phân tích dữ liệu dạng đồ họa giúp sinh ra các truy vấn SQL, trực quan hóa kết quả, và cho phép các nhà phân tích khám phá dữ liệu (thông qua các thao tác như drill-down – khoan sâu vào chi tiết, và slicing and dicing – cắt lát và chia nhỏ dữ liệu).

Bề ngoài, một data warehouse và một cơ sở dữ liệu OLTP quan hệ trông có vẻ tương tự nhau, vì cả hai đều có một giao diện truy vấn SQL. Tuy nhiên, phần lõi bên trong (internals) của các hệ thống này có thể trông khá khác biệt, vì chúng được tối ưu hóa cho những kiểu truy vấn rất khác nhau. Nhiều nhà cung cấp cơ sở dữ liệu hiện nay tập trung vào việc hỗ trợ hoặc là khối lượng công việc xử lý giao dịch, hoặc là khối lượng công việc phân tích, chứ không phải cả hai.

Một số cơ sở dữ liệu, chẳng hạn như Microsoft SQL Server và SAP HANA, có hỗ trợ cả transaction processing lẫn data warehousing trong cùng một sản phẩm. Tuy nhiên, chúng ngày càng trở thành hai storage engine và query engine (công cụ truy vấn) riêng biệt, mà tình cờ có thể được truy cập thông qua một giao diện SQL chung [49, 50, 51].

Các nhà cung cấp data warehouse như Teradata, Vertica, SAP HANA và ParAccel thường bán hệ thống của họ theo các giấy phép thương mại (commercial license) đắt đỏ. Amazon RedShift là một phiên bản được lưu trữ (hosted version) của ParAccel. Gần đây hơn, đã xuất hiện vô số các dự án SQL-on-Hadoop mã nguồn mở; chúng còn non trẻ nhưng nhắm tới việc cạnh tranh với các hệ thống data warehouse thương mại. Chúng bao gồm Apache Hive, Spark SQL, Cloudera Impala, Facebook Presto, Apache Tajo và Apache Drill [52, 53]. Một số trong số chúng dựa trên các ý tưởng từ Dremel của Google [54].

### Stars and Snowflakes: Schemas for Analytics (Ngôi sao và Bông tuyết: Các schema cho Phân tích)

Như đã khám phá trong Chương 2, có một loạt các mô hình dữ liệu khác nhau được sử dụng trong lĩnh vực xử lý giao dịch, tùy thuộc vào nhu cầu của ứng dụng. Mặt khác, trong phân tích, lại có ít sự đa dạng hơn nhiều về mô hình dữ liệu. Nhiều data warehouse được sử dụng theo một phong cách khá khuôn mẫu, được gọi là star schema (lược đồ ngôi sao, còn được biết đến với tên gọi dimensional modeling – mô hình hóa theo chiều [55]).

Schema ví dụ trong Hình 3-9 cho thấy một data warehouse có thể được tìm thấy ở một nhà bán lẻ tạp hóa. Ở trung tâm của schema là cái gọi là fact table (bảng dữ kiện) (trong ví dụ này, nó được gọi là `fact_sales`). Mỗi hàng của fact table biểu diễn một sự kiện đã xảy ra tại một thời điểm cụ thể (ở đây, mỗi hàng biểu diễn việc một khách hàng mua một sản phẩm). Nếu chúng ta đang phân tích lưu lượng truy cập website thay vì doanh số bán lẻ, thì mỗi hàng có thể biểu diễn một lượt xem trang (page view) hoặc một cú nhấp chuột (click) của người dùng.

_(Hình 3-9: Một star schema ví dụ. Ở trung tâm là fact table `fact_sales` chứa các cột như `date_key`, `product_sk`, `store_sk`, `promotion_sk`, `customer_sk`, `quantity`, `net_price`, `discount_price`. Các khóa này tham chiếu (foreign key) ra các dimension table bao quanh như `dim_date`, `dim_product`, `dim_store`, `dim_promotion`, `dim_customer` — tạo thành hình các tia của một ngôi sao.)_

_Hình 3-9. Ví dụ về một star schema để sử dụng trong một data warehouse._

Thông thường, các dữ kiện (fact) được ghi lại dưới dạng các sự kiện riêng lẻ, vì điều này cho phép sự linh hoạt tối đa cho việc phân tích về sau. Tuy nhiên, điều này có nghĩa là fact table có thể trở nên cực kỳ lớn. Một doanh nghiệp lớn như Apple, Walmart, hay eBay có thể có hàng chục petabyte lịch sử giao dịch trong data warehouse của mình, mà phần lớn nằm trong các fact table [56].

Một số cột trong fact table là các thuộc tính (attribute), chẳng hạn như giá mà sản phẩm được bán ra và chi phí mua nó từ nhà cung cấp (cho phép tính được biên lợi nhuận – profit margin). Các cột khác trong fact table là các tham chiếu khóa ngoại (foreign key references) tới các bảng khác, được gọi là dimension table (bảng chiều). Vì mỗi hàng trong fact table biểu diễn một sự kiện, nên các chiều (dimension) biểu diễn cái ai, cái gì, ở đâu, khi nào, như thế nào và tại sao (the who, what, where, when, how, and why) của sự kiện.

Ví dụ, trong Hình 3-9, một trong các chiều là sản phẩm đã được bán. Mỗi hàng trong bảng `dim_product` biểu diễn một loại sản phẩm đang được bán, bao gồm mã đơn vị lưu kho (stock-keeping unit – SKU) của nó, mô tả, tên thương hiệu, danh mục, hàm lượng chất béo, kích thước gói, v.v. Mỗi hàng trong bảng `fact_sales` sử dụng một khóa ngoại để chỉ ra sản phẩm nào đã được bán trong giao dịch cụ thể đó. (Để cho đơn giản, nếu khách hàng mua nhiều sản phẩm khác nhau cùng một lúc, chúng được biểu diễn dưới dạng các hàng riêng biệt trong fact table.)

Ngay cả ngày và giờ cũng thường được biểu diễn bằng cách sử dụng các dimension table, vì điều này cho phép mã hóa thêm thông tin về các ngày tháng (chẳng hạn như các ngày lễ công cộng), cho phép các truy vấn phân biệt giữa doanh số bán hàng vào những ngày lễ và những ngày không phải ngày lễ.

Cái tên “star schema” (lược đồ ngôi sao) xuất phát từ thực tế là khi các mối quan hệ giữa các bảng được trực quan hóa, fact table nằm ở giữa, được bao quanh bởi các dimension table của nó; các kết nối tới những bảng này giống như các tia của một ngôi sao.

Một biến thể của khuôn mẫu này được gọi là snowflake schema (lược đồ bông tuyết), trong đó các chiều (dimension) được phân tách thêm thành các chiều con (subdimension). Ví dụ, có thể có các bảng riêng cho các thương hiệu và các danh mục sản phẩm, và mỗi hàng trong bảng `dim_product` có thể tham chiếu thương hiệu và danh mục dưới dạng các khóa ngoại, thay vì lưu trữ chúng dưới dạng các chuỗi (string) trong bảng `dim_product`. Snowflake schema được chuẩn hóa (normalized) nhiều hơn star schema, nhưng star schema thường được ưa chuộng hơn vì chúng đơn giản hơn để các nhà phân tích làm việc cùng [55].

Trong một data warehouse điển hình, các bảng thường rất rộng (wide): các fact table thường có hơn 100 cột, đôi khi vài trăm cột [51]. Các dimension table cũng có thể rất rộng, vì chúng bao gồm tất cả siêu dữ liệu (metadata) có thể liên quan đến việc phân tích — ví dụ, bảng `dim_store` có thể bao gồm các chi tiết về những dịch vụ nào được cung cấp tại mỗi cửa hàng, liệu nó có một lò bánh mì trong cửa hàng hay không, diện tích sàn (square footage), ngày cửa hàng được mở lần đầu tiên, lần cuối nó được tu sửa, nó cách đường cao tốc gần nhất bao xa, v.v.

[^iv]: Ý nghĩa của từ online trong OLAP không rõ ràng; nó có lẽ ám chỉ thực tế là các truy vấn không chỉ dành cho các báo cáo được định nghĩa trước (predefined report), mà là việc các nhà phân tích sử dụng hệ thống OLAP một cách tương tác cho các truy vấn mang tính khám phá (explorative queries).


## Column-Oriented Storage (Lưu trữ theo cột)

Nếu bạn có hàng nghìn tỷ dòng (rows) và hàng petabyte dữ liệu trong các fact table (bảng dữ kiện), thì việc lưu trữ và truy vấn chúng một cách hiệu quả sẽ trở thành một bài toán đầy thách thức. Các dimension table (bảng chiều) thường nhỏ hơn nhiều (hàng triệu dòng), nên trong phần này chúng ta sẽ tập trung chủ yếu vào việc lưu trữ các fact (dữ kiện).

Mặc dù các fact table thường rộng hơn 100 cột, một truy vấn data warehouse điển hình chỉ truy cập 4 hoặc 5 trong số đó tại một thời điểm (các truy vấn "SELECT *" hiếm khi cần đến trong phân tích) [51]. Hãy xem truy vấn trong Ví dụ 3-1: nó truy cập một số lượng lớn các dòng (mọi lần có người mua trái cây hoặc kẹo trong năm dương lịch 2013), nhưng nó chỉ cần truy cập ba cột của bảng `fact_sales`: `date_key`, `product_sk`, và `quantity`. Truy vấn bỏ qua tất cả các cột khác.

Ví dụ 3-1. Phân tích xem người ta có xu hướng mua trái cây tươi hay kẹo nhiều hơn, tùy thuộc vào ngày trong tuần

```sql
SELECT
  dim_date.weekday, dim_product.category,
  SUM(fact_sales.quantity) AS quantity_sold
FROM fact_sales
  JOIN dim_date    ON fact_sales.date_key   = dim_date.date_key
  JOIN dim_product ON fact_sales.product_sk = dim_product.product_sk
WHERE
  dim_date.year = 2013 AND
  dim_product.category IN ('Fresh fruit', 'Candy')
GROUP BY
  dim_date.weekday, dim_product.category;
```

Làm thế nào chúng ta có thể thực thi truy vấn này một cách hiệu quả?

Trong hầu hết các cơ sở dữ liệu OLTP, dữ liệu được bố trí theo kiểu row-oriented (định hướng theo dòng): tất cả các giá trị của một dòng trong một bảng được lưu trữ cạnh nhau. Các cơ sở dữ liệu dạng tài liệu (document database) cũng tương tự: một tài liệu nguyên vẹn thường được lưu trữ dưới dạng một chuỗi byte liền mạch. Bạn có thể thấy điều này trong ví dụ CSV ở Hình 3-1.

Để xử lý một truy vấn như Ví dụ 3-1, bạn có thể có các index trên `fact_sales.date_key` và/hoặc `fact_sales.product_sk` để cho storage engine (bộ máy lưu trữ) biết nơi tìm tất cả các lần bán hàng cho một ngày cụ thể hoặc cho một sản phẩm cụ thể. Nhưng sau đó, một storage engine định hướng theo dòng vẫn cần nạp tất cả các dòng đó (mỗi dòng gồm hơn 100 thuộc tính) từ ổ đĩa vào bộ nhớ, phân tích cú pháp (parse) chúng, và lọc bỏ những dòng không thỏa mãn các điều kiện yêu cầu. Việc đó có thể mất nhiều thời gian.

Ý tưởng đằng sau column-oriented storage (lưu trữ theo cột) rất đơn giản: đừng lưu trữ tất cả các giá trị của một dòng cùng nhau, mà thay vào đó hãy lưu trữ tất cả các giá trị của mỗi cột cùng nhau. Nếu mỗi cột được lưu trữ trong một file riêng biệt, một truy vấn chỉ cần đọc và phân tích cú pháp những cột được sử dụng trong truy vấn đó, điều này có thể tiết kiệm rất nhiều công sức. Nguyên lý này được minh họa trong Hình 3-10.

> Lưu trữ theo cột dễ hiểu nhất trong một mô hình dữ liệu quan hệ (relational data model), nhưng nó cũng áp dụng tương tự cho dữ liệu phi quan hệ (nonrelational data). Ví dụ, Parquet [57] là một định dạng lưu trữ theo cột (columnar storage format) hỗ trợ mô hình dữ liệu dạng tài liệu, dựa trên Dremel [54] của Google.

_(Hình 3-10: Lưu trữ dữ liệu quan hệ theo cột, thay vì theo dòng. Một bảng được tách thành các file cột riêng biệt — file cho `date_key`, file cho `product_sk`, file cho `store_sk`, v.v. — và mỗi file chứa các giá trị của một cột theo cùng một thứ tự dòng.)_

Hình 3-10. Lưu trữ dữ liệu quan hệ theo cột, thay vì theo dòng.

Bố cục lưu trữ định hướng theo cột (column-oriented storage layout) dựa vào việc mỗi file cột chứa các dòng theo cùng một thứ tự. Do đó, nếu bạn cần lắp ráp lại một dòng nguyên vẹn, bạn có thể lấy mục thứ 23 từ mỗi file cột riêng lẻ và ghép chúng lại với nhau để tạo thành dòng thứ 23 của bảng.

### Column Compression (Nén cột)

Bên cạnh việc chỉ nạp từ ổ đĩa những cột cần thiết cho một truy vấn, chúng ta có thể giảm thêm các yêu cầu về thông lượng (throughput) của ổ đĩa bằng cách nén dữ liệu. May mắn thay, lưu trữ định hướng theo cột thường rất phù hợp với việc nén.

Hãy nhìn vào các chuỗi giá trị của mỗi cột trong Hình 3-10: chúng thường trông khá lặp đi lặp lại, đó là một dấu hiệu tốt cho việc nén. Tùy thuộc vào dữ liệu trong cột, các kỹ thuật nén khác nhau có thể được sử dụng. Một kỹ thuật đặc biệt hiệu quả trong các data warehouse là bitmap encoding (mã hóa bitmap), được minh họa trong Hình 3-11.

_(Hình 3-11: Lưu trữ một cột đơn lẻ được nén và lập chỉ mục bằng bitmap (bitmap-indexed). Cột `product_sk` với các giá trị như 69, 69, 69, 69, 74, 31, 31, 31, 31, 29, 30, 30, 31, 31, 31, 68, 69, 69 được chuyển thành một bitmap riêng cho mỗi giá trị phân biệt. Ví dụ, bitmap cho `product_sk=29` là `0···01000···`, bitmap cho `product_sk=30` là `0···000110000···`, v.v. Mỗi bit ứng với một dòng: bit là 1 nếu dòng có giá trị đó, và 0 nếu không. Phần dưới của hình cho thấy các bitmap này còn được run-length encoded (mã hóa độ dài chạy): ví dụ chuỗi bit được biểu diễn bằng số lượng các số 0 và 1 liên tiếp, chẳng hạn "9 số 0, 1 số 1, rồi tiếp tục".)_

Hình 3-11. Lưu trữ một cột đơn lẻ được nén và lập chỉ mục bằng bitmap.

Thường thì, số lượng giá trị phân biệt (distinct values) trong một cột là nhỏ so với số lượng dòng (ví dụ, một nhà bán lẻ có thể có hàng tỷ giao dịch bán hàng, nhưng chỉ có 100.000 sản phẩm phân biệt). Bây giờ chúng ta có thể lấy một cột có n giá trị phân biệt và biến nó thành n bitmap riêng biệt: một bitmap cho mỗi giá trị phân biệt, với một bit cho mỗi dòng. Bit là 1 nếu dòng có giá trị đó, và 0 nếu không.

Nếu n rất nhỏ (ví dụ, một cột quốc gia có thể có khoảng 200 giá trị phân biệt), những bitmap đó có thể được lưu trữ với một bit cho mỗi dòng. Nhưng nếu n lớn hơn, sẽ có rất nhiều số 0 trong hầu hết các bitmap (ta nói rằng chúng thưa - sparse). Trong trường hợp đó, các bitmap còn có thể được run-length encoded (mã hóa độ dài chạy - mã hóa bằng cách ghi số lần lặp lại liên tiếp của một giá trị), như được thể hiện ở phần dưới của Hình 3-11. Điều này có thể làm cho việc mã hóa một cột trở nên nhỏ gọn một cách đáng kể.

Các bitmap index (chỉ mục bitmap) như thế này rất phù hợp với những kiểu truy vấn phổ biến trong một data warehouse. Ví dụ:

`WHERE product_sk IN (30, 68, 69):`
Nạp ba bitmap cho `product_sk = 30`, `product_sk = 68`, và `product_sk = 69`, và tính phép OR theo bit (bitwise OR) của ba bitmap, việc này có thể được thực hiện rất hiệu quả.

`WHERE product_sk = 31 AND store_sk = 3:`
Nạp các bitmap cho `product_sk = 31` và `store_sk = 3`, và tính phép AND theo bit (bitwise AND). Cách này hoạt động được vì các cột chứa các dòng theo cùng một thứ tự, nên bit thứ k trong bitmap của một cột tương ứng với cùng một dòng như bit thứ k trong bitmap của một cột khác.

Cũng có nhiều phương án nén (compression scheme) khác cho các loại dữ liệu khác nhau, nhưng chúng ta sẽ không đi vào chi tiết về chúng — xem [58] để có cái nhìn tổng quan.

> **Column-oriented storage và column families (họ cột)**
>
> Cassandra và HBase có một khái niệm gọi là column families (họ cột), mà chúng kế thừa từ Bigtable [9]. Tuy nhiên, gọi chúng là column-oriented (định hướng theo cột) là rất dễ gây hiểu lầm: trong mỗi column family, chúng lưu trữ tất cả các cột của một dòng cùng nhau, kèm theo một row key (khóa dòng), và chúng không sử dụng nén cột (column compression). Do đó, mô hình Bigtable về cơ bản vẫn chủ yếu là định hướng theo dòng (row-oriented).

#### Memory bandwidth and vectorized processing (Băng thông bộ nhớ và xử lý vector hóa)

Đối với các truy vấn data warehouse cần quét qua hàng triệu dòng, một nút thắt cổ chai (bottleneck) lớn là băng thông để đưa dữ liệu từ ổ đĩa vào bộ nhớ. Tuy nhiên, đó không phải là nút thắt cổ chai duy nhất. Các nhà phát triển cơ sở dữ liệu phân tích cũng lo lắng về việc sử dụng hiệu quả băng thông từ bộ nhớ chính (main memory) vào CPU cache, tránh các dự đoán nhánh sai (branch mispredictions) và các "bong bóng" (bubbles) trong pipeline xử lý lệnh của CPU, cũng như tận dụng các lệnh single-instruction-multi-data (SIMD - một lệnh, nhiều dữ liệu) trong các CPU hiện đại [59, 60].

Bên cạnh việc giảm khối lượng dữ liệu cần được nạp từ ổ đĩa, các bố cục lưu trữ định hướng theo cột cũng tốt cho việc sử dụng hiệu quả các chu kỳ CPU (CPU cycles). Ví dụ, query engine (bộ máy truy vấn) có thể lấy một khối (chunk) dữ liệu cột đã nén vừa khít một cách thoải mái trong L1 cache của CPU và lặp qua nó trong một vòng lặp chặt (tight loop) (nghĩa là, không có các lời gọi hàm). Một CPU có thể thực thi một vòng lặp như vậy nhanh hơn nhiều so với mã đòi hỏi nhiều lời gọi hàm và điều kiện cho mỗi bản ghi được xử lý. Nén cột cho phép nhiều dòng từ một cột vừa khít trong cùng một lượng L1 cache. Các toán tử (operators), chẳng hạn như phép AND và OR theo bit đã mô tả trước đó, có thể được thiết kế để hoạt động trực tiếp trên những khối dữ liệu cột đã nén như vậy. Kỹ thuật này được biết đến với tên gọi vectorized processing (xử lý vector hóa) [58, 49].


### Sort Order in Column Storage (Thứ tự sắp xếp trong lưu trữ theo cột)

Trong một column store (kho lưu trữ theo cột), không nhất thiết phải quan tâm các hàng được lưu theo thứ tự nào. Cách đơn giản nhất là lưu chúng theo đúng thứ tự mà chúng được chèn vào, bởi vì khi đó việc chèn một hàng mới chỉ đơn giản là append (ghi nối thêm) vào cuối mỗi tệp cột. Tuy nhiên, chúng ta có thể chọn áp đặt một thứ tự, giống như cách chúng ta đã làm với SSTables (bảng chuỗi được sắp xếp) trước đây, và dùng thứ tự đó như một cơ chế lập chỉ mục (indexing).

Lưu ý rằng việc sắp xếp từng cột một cách độc lập sẽ không có ý nghĩa, bởi vì khi đó chúng ta sẽ không còn biết các phần tử nào trong các cột thuộc về cùng một hàng nữa. Chúng ta chỉ có thể tái dựng lại một hàng vì chúng ta biết rằng phần tử thứ k trong một cột thuộc về cùng một hàng với phần tử thứ k trong một cột khác.

Thay vào đó, dữ liệu cần được sắp xếp theo từng hàng nguyên vẹn một, mặc dù nó được lưu trữ theo cột. Người quản trị cơ sở dữ liệu có thể chọn các cột mà bảng nên được sắp xếp theo, dựa trên hiểu biết của họ về những truy vấn thường gặp. Ví dụ, nếu các truy vấn thường nhắm đến các khoảng thời gian (date range), chẳng hạn như tháng vừa rồi, thì có thể hợp lý khi đặt `date_key` làm khóa sắp xếp đầu tiên (first sort key). Khi đó trình tối ưu hóa truy vấn (query optimizer) chỉ cần quét các hàng từ tháng vừa rồi, điều này sẽ nhanh hơn nhiều so với việc quét tất cả các hàng.

Một cột thứ hai có thể quyết định thứ tự sắp xếp của bất kỳ hàng nào có cùng giá trị ở cột thứ nhất. Ví dụ, nếu `date_key` là khóa sắp xếp đầu tiên trong Hình 3-10, thì có thể hợp lý khi để `product_sk` làm khóa sắp xếp thứ hai để tất cả các giao dịch bán hàng của cùng một sản phẩm trong cùng một ngày được nhóm lại với nhau trong lưu trữ. Điều đó sẽ hỗ trợ những truy vấn cần nhóm hoặc lọc các giao dịch bán hàng theo sản phẩm trong một khoảng thời gian nhất định.

Một lợi thế khác của thứ tự được sắp xếp là nó có thể giúp ích cho việc nén (compression) các cột. Nếu cột sắp xếp chính (primary sort column) không có nhiều giá trị phân biệt (distinct values), thì sau khi sắp xếp, nó sẽ có những chuỗi dài trong đó cùng một giá trị được lặp lại nhiều lần liên tiếp. Một phép run-length encoding (mã hóa độ dài chạy) đơn giản, giống như cách chúng ta đã dùng cho các bitmap trong Hình 3-11, có thể nén cột đó xuống chỉ còn vài kilobyte—ngay cả khi bảng có hàng tỉ hàng.

Hiệu ứng nén đó mạnh nhất ở khóa sắp xếp đầu tiên. Khóa sắp xếp thứ hai và thứ ba sẽ bị xáo trộn nhiều hơn, và do đó không có những chuỗi giá trị lặp lại dài như vậy. Các cột nằm sâu hơn trong thứ tự ưu tiên sắp xếp về cơ bản xuất hiện theo thứ tự ngẫu nhiên, nên chúng có lẽ sẽ không nén tốt được như vậy. Nhưng việc có vài cột đầu tiên được sắp xếp vẫn là một lợi thế nhìn chung.

#### Several different sort orders (Một vài thứ tự sắp xếp khác nhau)

Một phần mở rộng khéo léo của ý tưởng này đã được giới thiệu trong C-Store và được áp dụng trong data warehouse (kho dữ liệu) thương mại Vertica [61, 62]. Các truy vấn khác nhau được hưởng lợi từ các thứ tự sắp xếp khác nhau, vậy tại sao không lưu trữ cùng một dữ liệu được sắp xếp theo nhiều cách khác nhau? Dù sao thì dữ liệu cũng cần được nhân bản (replicated) ra nhiều máy, để bạn không bị mất dữ liệu nếu một máy gặp sự cố. Vậy thì bạn cũng có thể lưu trữ dữ liệu dư thừa đó được sắp xếp theo các cách khác nhau, để khi xử lý một truy vấn, bạn có thể dùng phiên bản phù hợp nhất với kiểu truy vấn (query pattern).

Việc có nhiều thứ tự sắp xếp trong một column-oriented store (kho lưu trữ định hướng theo cột) có phần tương tự với việc có nhiều secondary index (chỉ mục thứ cấp) trong một row-oriented store (kho lưu trữ định hướng theo hàng). Nhưng điểm khác biệt lớn là row-oriented store giữ mọi hàng ở một chỗ (trong tệp heap hoặc một clustered index — chỉ mục gom cụm), còn secondary index chỉ chứa các con trỏ (pointer) tới các hàng khớp. Trong một column store, thông thường không có con trỏ nào trỏ tới dữ liệu ở nơi khác, mà chỉ có các cột chứa giá trị.

### Writing to Column-Oriented Storage (Ghi vào lưu trữ định hướng theo cột)

Những tối ưu hóa này có ý nghĩa trong data warehouse, bởi vì phần lớn tải (load) bao gồm các truy vấn lớn chỉ-đọc (read-only) do các nhà phân tích chạy. Lưu trữ định hướng theo cột (column-oriented storage), nén (compression), và sắp xếp (sorting) đều giúp làm cho những truy vấn đọc đó nhanh hơn. Tuy nhiên, chúng có nhược điểm là làm cho việc ghi trở nên khó khăn hơn.

Một cách tiếp cận cập nhật-tại-chỗ (update-in-place), giống như B-tree (cây B) sử dụng, là không khả thi với các cột đã nén. Nếu bạn muốn chèn một hàng vào giữa một bảng đã sắp xếp, nhiều khả năng bạn sẽ phải ghi lại toàn bộ tất cả các tệp cột. Vì các hàng được nhận diện bằng vị trí của chúng trong một cột, nên việc chèn phải cập nhật tất cả các cột một cách nhất quán.

May mắn thay, chúng ta đã thấy một giải pháp tốt từ trước đó trong chương này: LSM-trees (cây có cấu trúc hợp nhất theo log). Tất cả các thao tác ghi trước tiên đi vào một kho trong-bộ-nhớ (in-memory store), tại đó chúng được thêm vào một cấu trúc đã sắp xếp và được chuẩn bị để ghi xuống đĩa. Việc kho trong-bộ-nhớ định hướng theo hàng hay theo cột không quan trọng. Khi đủ nhiều thao tác ghi đã tích lũy, chúng được hợp nhất (merge) với các tệp cột trên đĩa và được ghi vào các tệp mới theo lô (in bulk). Đây về cơ bản là những gì Vertica làm [62].

Các truy vấn cần kiểm tra cả dữ liệu cột trên đĩa lẫn các thao tác ghi gần đây trong bộ nhớ, và kết hợp cả hai. Tuy nhiên, trình tối ưu hóa truy vấn che giấu sự phân biệt này khỏi người dùng. Từ góc nhìn của một nhà phân tích, dữ liệu đã được sửa đổi bằng các thao tác chèn (insert), cập nhật (update), hoặc xóa (delete) sẽ được phản ánh ngay lập tức trong các truy vấn sau đó.

### Aggregation: Data Cubes and Materialized Views (Tổng hợp: Khối dữ liệu và Khung nhìn vật chất hóa)

Không phải mọi data warehouse đều nhất thiết là một column store: các cơ sở dữ liệu định hướng theo hàng truyền thống và một vài kiến trúc khác cũng được sử dụng. Tuy nhiên, lưu trữ theo cột (columnar storage) có thể nhanh hơn đáng kể cho các truy vấn phân tích tùy biến (ad hoc analytical queries), nên nó đang nhanh chóng trở nên phổ biến [51, 63].

Một khía cạnh khác của data warehouse đáng được nhắc đến ngắn gọn là các tổng hợp được vật chất hóa (materialized aggregates). Như đã thảo luận trước đó, các truy vấn data warehouse thường liên quan đến một hàm tổng hợp (aggregate function), chẳng hạn như `COUNT`, `SUM`, `AVG`, `MIN`, hoặc `MAX` trong SQL. Nếu cùng các phép tổng hợp đó được nhiều truy vấn khác nhau sử dụng, thì việc nghiền nát dữ liệu thô mỗi lần có thể là lãng phí. Vậy tại sao không cache (lưu đệm) lại một số phép đếm hoặc phép tính tổng mà các truy vấn dùng thường xuyên nhất?

Một cách để tạo ra một cache như vậy là một materialized view (khung nhìn vật chất hóa). Trong một mô hình dữ liệu quan hệ, nó thường được định nghĩa giống như một view (khung nhìn) chuẩn (ảo): một đối tượng giống bảng mà nội dung của nó là kết quả của một truy vấn nào đó. Điểm khác biệt là một materialized view là một bản sao thực sự của kết quả truy vấn, được ghi xuống đĩa, trong khi một virtual view (khung nhìn ảo) chỉ là một lối tắt để viết các truy vấn. Khi bạn đọc từ một virtual view, công cụ SQL sẽ mở rộng nó thành truy vấn cơ sở của view một cách tức thời (on the fly) rồi sau đó xử lý truy vấn đã được mở rộng.

Khi dữ liệu cơ sở thay đổi, một materialized view cần được cập nhật, bởi vì nó là một bản sao đã phi chuẩn hóa (denormalized) của dữ liệu. Cơ sở dữ liệu có thể làm điều đó một cách tự động, nhưng những cập nhật như vậy làm cho việc ghi trở nên đắt đỏ hơn, đó là lý do tại sao materialized view không thường được dùng trong các cơ sở dữ liệu OLTP (xử lý giao dịch trực tuyến). Trong các data warehouse nặng về đọc (read-heavy), chúng có thể hợp lý hơn (việc chúng có thực sự cải thiện hiệu năng đọc hay không thì còn tùy vào từng trường hợp cụ thể).

Một trường hợp đặc biệt thường gặp của materialized view được gọi là data cube (khối dữ liệu) hay OLAP cube (khối OLAP) [64]. Nó là một lưới (grid) các phép tổng hợp được nhóm theo các chiều (dimension) khác nhau. Hình 3-12 cho thấy một ví dụ.

_(Hình 3-12: Hai chiều của một data cube, tổng hợp dữ liệu bằng cách lấy tổng (summing). Trục đứng (rows) là các giá trị `date_key` theo từng ngày; trục ngang (columns) là các giá trị `product_sk` theo từng sản phẩm. Mỗi ô chứa tổng (`SUM`) của `net_price` cho tổ hợp ngày-sản phẩm tương ứng. Cột ngoài cùng bên phải và hàng dưới cùng chứa các tổng đã rút gọn theo một chiều — tổng theo ngày bất kể sản phẩm, và tổng theo sản phẩm bất kể ngày.)_

Hình 3-12. Hai chiều của một data cube, tổng hợp dữ liệu bằng cách lấy tổng.

Bây giờ hãy hình dung rằng mỗi fact (sự kiện) có các khóa ngoại (foreign key) trỏ tới chỉ hai bảng chiều (dimension table)—trong Hình 3-12, đó là `date` và `product`. Giờ bạn có thể vẽ một bảng hai chiều, với các ngày dọc theo một trục và các sản phẩm dọc theo trục kia. Mỗi ô chứa phép tổng hợp (ví dụ, `SUM`) của một thuộc tính (ví dụ, `net_price`) của tất cả các fact có tổ hợp ngày-sản phẩm đó. Sau đó bạn có thể áp dụng cùng phép tổng hợp đó dọc theo mỗi hàng hoặc mỗi cột và nhận được một bản tóm tắt đã được rút gọn đi một chiều (doanh số bán theo sản phẩm bất kể ngày, hoặc doanh số bán theo ngày bất kể sản phẩm).

Nói chung, các fact thường có nhiều hơn hai chiều. Trong Hình 3-9 có năm chiều: `date`, `product`, `store`, `promotion`, và `customer`. Khó hình dung hơn nhiều một siêu khối (hypercube) năm chiều sẽ trông như thế nào, nhưng nguyên lý vẫn giữ nguyên: mỗi ô chứa doanh số bán cho một tổ hợp ngày-sản phẩm-cửa hàng-khuyến mãi-khách hàng cụ thể. Các giá trị này sau đó có thể được tóm tắt lặp đi lặp lại dọc theo mỗi chiều.

Lợi thế của một data cube được vật chất hóa là một số truy vấn nhất định trở nên rất nhanh bởi vì chúng đã thực sự được tính toán trước (precomputed). Ví dụ, nếu bạn muốn biết tổng doanh số bán trên mỗi cửa hàng vào hôm qua, bạn chỉ cần nhìn vào các tổng dọc theo chiều thích hợp—không cần phải quét hàng triệu hàng.

Nhược điểm là một data cube không có sự linh hoạt giống như khi truy vấn dữ liệu thô. Ví dụ, không có cách nào để tính được tỉ lệ doanh số bán đến từ những món hàng có giá trên 100 đô la, bởi vì giá không phải là một trong các chiều. Do đó hầu hết các data warehouse cố gắng giữ lại càng nhiều dữ liệu thô càng tốt, và chỉ dùng các phép tổng hợp như data cube như một sự tăng tốc hiệu năng cho một số truy vấn nhất định.


## Summary (Tóm tắt)

Trong chương này, chúng ta đã cố gắng tìm hiểu tận gốc cách các cơ sở dữ liệu (database) xử lý việc lưu trữ (storage) và truy xuất (retrieval). Điều gì xảy ra khi bạn lưu dữ liệu vào một cơ sở dữ liệu, và cơ sở dữ liệu làm gì khi bạn truy vấn lại dữ liệu đó về sau?

Ở mức tổng quan, chúng ta đã thấy rằng các storage engine (bộ máy lưu trữ) rơi vào hai nhóm lớn: những bộ máy được tối ưu cho xử lý giao dịch (transaction processing — OLTP), và những bộ máy được tối ưu cho phân tích (analytics — OLAP). Có những khác biệt lớn giữa các mẫu hình truy cập (access pattern) trong các trường hợp sử dụng này:

* Các hệ thống OLTP thường hướng tới người dùng (user-facing), điều này có nghĩa là chúng có thể tiếp nhận một khối lượng yêu cầu khổng lồ. Để xử lý được tải (load) đó, các ứng dụng thường chỉ chạm đến một số lượng nhỏ bản ghi (record) trong mỗi truy vấn. Ứng dụng yêu cầu các bản ghi bằng một loại khóa (key) nào đó, và storage engine sử dụng một index (chỉ mục) để tìm dữ liệu cho khóa được yêu cầu. Thời gian tìm kiếm trên đĩa (disk seek time) thường là nút thắt cổ chai (bottleneck) ở đây.
* Các data warehouse (kho dữ liệu) và các hệ thống phân tích tương tự ít được biết đến hơn, bởi vì chúng chủ yếu được sử dụng bởi các nhà phân tích nghiệp vụ (business analyst), chứ không phải bởi người dùng cuối. Chúng xử lý một khối lượng truy vấn thấp hơn nhiều so với các hệ thống OLTP, nhưng mỗi truy vấn thường rất nặng nề, đòi hỏi phải quét hàng triệu bản ghi trong một khoảng thời gian ngắn. Băng thông đĩa (disk bandwidth) (chứ không phải seek time) thường là nút thắt cổ chai ở đây, và column-oriented storage (lưu trữ theo cột) là một giải pháp ngày càng phổ biến cho loại khối lượng công việc (workload) này.

Về phía OLTP, chúng ta đã xem các storage engine từ hai trường phái tư tưởng chính:

* Trường phái log-structured (cấu trúc dạng nhật ký), chỉ cho phép ghi nối tiếp (append) vào các tệp và xóa các tệp đã lỗi thời, nhưng không bao giờ cập nhật một tệp đã được ghi. Bitcask, SSTables, LSM-trees, LevelDB, Cassandra, HBase, Lucene, và những hệ thống khác thuộc nhóm này.
* Trường phái update-in-place (cập nhật tại chỗ), coi đĩa như một tập hợp các trang (page) có kích thước cố định mà có thể bị ghi đè. B-trees là ví dụ lớn nhất của triết lý này, được sử dụng trong tất cả các cơ sở dữ liệu quan hệ (relational database) lớn và cả nhiều cơ sở dữ liệu phi quan hệ (nonrelational).

Các storage engine theo kiểu log-structured là một bước phát triển tương đối gần đây. Ý tưởng then chốt của chúng là chúng biến đổi một cách có hệ thống các thao tác ghi truy cập ngẫu nhiên (random-access write) thành các thao tác ghi tuần tự (sequential write) trên đĩa, điều này cho phép thông lượng ghi (write throughput) cao hơn nhờ các đặc tính hiệu năng của ổ cứng (hard drive) và SSD.

Khép lại phía OLTP, chúng ta đã có một chuyến tham quan ngắn qua một số cấu trúc lập chỉ mục (indexing structure) phức tạp hơn, và các cơ sở dữ liệu được tối ưu để giữ toàn bộ dữ liệu trong bộ nhớ (in memory).

Sau đó, chúng ta đã đi đường vòng khỏi phần nội bộ của các storage engine để xem xét kiến trúc ở mức cao của một data warehouse điển hình. Bối cảnh này đã minh họa tại sao các khối lượng công việc phân tích (analytic workload) lại khác biệt đến vậy so với OLTP: khi các truy vấn của bạn đòi hỏi phải quét tuần tự qua một số lượng lớn các hàng (row), thì các index trở nên ít liên quan hơn nhiều. Thay vào đó, điều trở nên quan trọng là mã hóa (encode) dữ liệu một cách hết sức gọn gàng, để giảm thiểu lượng dữ liệu mà truy vấn cần đọc từ đĩa. Chúng ta đã thảo luận cách column-oriented storage giúp đạt được mục tiêu này.

Là một nhà phát triển ứng dụng (application developer), nếu bạn được trang bị kiến thức này về phần nội bộ của các storage engine, bạn sẽ ở một vị thế tốt hơn nhiều để biết công cụ nào là phù hợp nhất cho ứng dụng cụ thể của bạn. Nếu bạn cần điều chỉnh các tham số tinh chỉnh (tuning parameter) của một cơ sở dữ liệu, sự hiểu biết này cho phép bạn hình dung được một giá trị cao hơn hay thấp hơn có thể tạo ra tác động gì.

Mặc dù chương này không thể biến bạn thành một chuyên gia trong việc tinh chỉnh bất kỳ một storage engine cụ thể nào, nhưng hy vọng nó đã trang bị cho bạn đủ thuật ngữ và ý tưởng để bạn có thể hiểu được tài liệu hướng dẫn (documentation) của cơ sở dữ liệu mà bạn lựa chọn.


