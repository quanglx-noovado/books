# Chapter 6 — Goroutines and the Go Runtime (Goroutine và Go Runtime)

> Bản dịch tiếng Việt sách **"Concurrency in Go"** (Katherine Cox-Buday, O'Reilly 2017). Dịch **đầy đủ, không lược bỏ**; giữ nguyên thuật ngữ chuyên ngành tiếng Anh, kèm giải thích _in nghiêng_ ở những chỗ khó. Dùng cho mục đích học cá nhân.

Khi làm việc với Go, thật thú vị khi ta có thể lao ngay vào việc tận dụng concurrency (tính đồng thời), bởi vì ngôn ngữ này khiến mọi thứ trở nên quá dễ dàng! Rất hiếm khi tôi cần phải hiểu cách runtime (môi trường chạy) ghép nối mọi thứ lại với nhau ở bên dưới lớp vỏ. Tuy vậy, vẫn có những lúc mà thông tin này tỏ ra hữu ích, và tất cả những điều đã được bàn đến trong Chương 2 đều được hiện thực hóa nhờ runtime, vì thế cũng đáng để ta dành một chút thời gian ngó qua xem runtime hoạt động ra sao. Việc này còn có thêm cái lợi là rất thú vị nữa!

Trong tất cả những việc mà Go runtime làm cho bạn, việc khởi sinh (spawning) và quản lý các goroutine có lẽ là việc mang lại lợi ích lớn nhất cho bạn và phần mềm của bạn. Google, công ty đã khai sinh ra Go, có một bề dày lịch sử trong việc đưa các lý thuyết khoa học máy tính và các white paper (bài báo nghiên cứu) vào ứng dụng thực tế, vì vậy không có gì ngạc nhiên khi Go chứa đựng nhiều ý tưởng đến từ giới học thuật. Điều đáng ngạc nhiên là mức độ tinh vi đằng sau mỗi goroutine. Go đã làm một công việc tuyệt vời trong việc vận dụng một số ý tưởng mạnh mẽ giúp chương trình của bạn có hiệu năng cao hơn, nhưng đồng thời lại trừu tượng hóa (abstracting away) các chi tiết đó đi và trình ra một lớp mặt tiền (facade) rất đơn giản để các nhà phát triển làm việc cùng.

## Work Stealing (Đánh cắp công việc)

Như chúng ta đã bàn ở các mục "How This Helps You" (trang 29) và "Goroutines" (trang 37), Go sẽ tự lo việc multiplexing (ghép kênh) các goroutine lên trên các OS thread (luồng của hệ điều hành) cho bạn. Thuật toán mà nó sử dụng để làm việc này được gọi là chiến lược work stealing (đánh cắp công việc). Điều đó nghĩa là gì?

Trước tiên, hãy nhìn vào một chiến lược ngây thơ để chia sẻ công việc trên nhiều processor (bộ xử lý), một thứ được gọi là fair scheduling (lập lịch công bằng). Với nỗ lực đảm bảo tất cả các processor đều được sử dụng một cách đồng đều, chúng ta có thể phân bổ tải đều ra giữa tất cả các processor sẵn có. Hãy tưởng tượng có n processor và x task (tác vụ) cần thực hiện. Trong chiến lược fair scheduling, mỗi processor sẽ nhận được x/n task:

```
<Schedule Task 1>
<Schedule Task 2>
<Schedule Task 3>
<Schedule Task 4>
```

Thật không may, cách tiếp cận này có những vấn đề. Nếu bạn còn nhớ từ mục "Goroutines" (trang 37), Go mô hình hóa concurrency bằng một mô hình fork-join (rẽ nhánh - hợp nhất). Trong một mô hình fork-join, các task thường phụ thuộc lẫn nhau, và hóa ra việc chia tách chúng một cách ngây thơ giữa các processor nhiều khả năng sẽ khiến một trong các processor bị sử dụng dưới mức (underutilized). Không chỉ vậy, nó còn có thể dẫn đến cache locality (tính cục bộ của bộ nhớ đệm) kém, bởi vì các task vốn cần đến cùng một dữ liệu lại bị lập lịch chạy trên những processor khác nhau. Hãy cùng xem một ví dụ về lý do tại sao.

Hãy xét một chương trình đơn giản dẫn đến cách phân bổ công việc đã được phác họa ở phía trên. Điều gì sẽ xảy ra nếu task hai mất nhiều thời gian để hoàn thành hơn cả task một và task ba cộng lại?

_(Hình 6-1: Sơ đồ thời gian biểu diễn hai processor P1 và P2. Trục thời gian chạy dọc xuống. Tại thời điểm đầu, P1 chạy T1 và P2 chạy T2. Tại thời điểm n+a, P1 chạy T3 còn P2 vẫn đang chạy T2. Tại thời điểm n+a+b, P1 ở trạng thái idle (rảnh rỗi) còn P2 chạy T4.)_

| Thời gian (Time) | P1 | P2 |
| --- | --- | --- |
| | T1 | T2 |
| n+a | T3 | T2 |
| n+a+b | (idle - rảnh rỗi) | T4 |

Bất kể khoảng thời gian giữa a và b là bao lâu, processor một (P1) sẽ ở trạng thái rảnh rỗi (idle).

Điều gì sẽ xảy ra nếu có các interdependency (sự phụ thuộc qua lại) giữa các task — nếu một task được cấp phát cho một processor lại cần đến kết quả từ một task được cấp phát cho một processor khác? Ví dụ, sẽ thế nào nếu task một phụ thuộc vào task bốn?

_(Hình 6-2: Sơ đồ thời gian biểu diễn hai processor P1 và P2. Trục thời gian chạy dọc xuống. P1 bắt đầu với T1, P2 bắt đầu với T2. Tại n+a, P1 bị blocked (chặn) còn P2 tiếp tục chạy T2. Tại n+a+b, P1 vẫn bị blocked còn P2 chạy T4. Tại n+a+b+c, P1 chạy T1 còn P2 idle. Tại n+a+b+c+d, P1 chạy T3 còn P2 idle.)_

| Thời gian (Time) | P1 | P2 |
| --- | --- | --- |
| | T1 | T2 |
| n+a | (blocked - bị chặn) | T2 |
| n+a+b | (blocked - bị chặn) | T4 |
| n+a+b+c | T1 | (idle - rảnh rỗi) |
| n+a+b+c+d | T3 | (idle - rảnh rỗi) |

Trong kịch bản này, processor một (P1) hoàn toàn rảnh rỗi trong khi task hai và task bốn đang được tính toán. Trong lúc processor một bị blocked vào task một, và processor hai bị bận với task hai, đáng lẽ processor một đã có thể làm task bốn để tự gỡ chặn (unblock) cho chính nó.

Được rồi, những thứ này nghe có vẻ là các bài toán load-balancing (cân bằng tải) cơ bản mà có lẽ một hàng đợi FIFO (FIFO queue) có thể giúp giải quyết, vậy hãy thử cách đó: các work task được lập lịch để đưa vào hàng đợi, và các processor của chúng ta sẽ lấy task ra khỏi hàng đợi (dequeue) khi chúng có dung lượng rảnh, hoặc bị block tại các join (điểm hợp nhất). Đây là kiểu thuật toán work stealing đầu tiên mà chúng ta sẽ xem xét. Liệu cách này có giải quyết được vấn đề không?

Câu trả lời là có thể. Nó tốt hơn so với việc chỉ đơn thuần chia các task ra giữa các processor, bởi vì nó giải quyết được vấn đề processor bị sử dụng dưới mức, nhưng giờ đây chúng ta lại đưa vào một cấu trúc dữ liệu tập trung (centralized data structure) mà tất cả các processor đều phải sử dụng. Như đã bàn ở "Memory Access Synchronization" (trang 8), chúng ta biết rằng việc liên tục đi vào và đi ra khỏi các critical section (vùng tới hạn) là cực kỳ tốn kém. Không chỉ vậy, các vấn đề về cache locality của chúng ta chỉ càng thêm trầm trọng: giờ đây mỗi lần một processor muốn đưa một task vào hàng đợi (enqueue) hay lấy ra khỏi hàng đợi (dequeue), chúng ta sẽ phải nạp hàng đợi tập trung vào cache của processor đó. Tuy vậy, đối với các thao tác coarse-grained (thô, có hạt lớn), đây vẫn có thể là một cách tiếp cận hợp lệ. Tuy nhiên, các goroutine thường không phải là coarse-grained, vì vậy một hàng đợi tập trung có lẽ không phải là một lựa chọn tốt cho thuật toán lập lịch công việc của chúng ta.

Bước nhảy tiếp theo mà chúng ta có thể thực hiện là phi tập trung hóa (decentralize) các work queue (hàng đợi công việc). Chúng ta có thể trao cho mỗi processor một thread riêng của nó cùng với một hàng đợi hai đầu (double-ended queue), hay còn gọi là deque, như thế này:

_(Hình 6-3: Sơ đồ minh họa hai processor P1 và P2, mỗi processor có một thread riêng và một deque (hàng đợi hai đầu) riêng được gắn kèm.)_

Được rồi, chúng ta đã giải quyết được vấn đề với cấu trúc dữ liệu trung tâm trong điều kiện contention (tranh chấp) cao, nhưng còn các vấn đề về cache locality và mức độ sử dụng processor thì sao? Và liên quan đến chủ đề đó, nếu công việc bắt đầu trên P1, và tất cả các task được fork (rẽ nhánh) ra đều được đặt vào hàng đợi của P1, thì làm thế nào công việc có thể đi sang được P2? Và chẳng phải chúng ta đang có một vấn đề với context switching (chuyển ngữ cảnh) hay sao, khi mà các task đang di chuyển giữa các hàng đợi? Hãy cùng đi qua các quy tắc về cách một thuật toán work-stealing vận hành với các hàng đợi phân tán (distributed queue).

Để ôn lại, hãy nhớ rằng Go tuân theo một mô hình fork-join cho concurrency. Fork là khi các goroutine được khởi động, còn join point (điểm hợp nhất) là khi hai hoặc nhiều goroutine được đồng bộ hóa thông qua các channel hoặc các kiểu (type) trong package sync. Thuật toán work stealing tuân theo một vài quy tắc cơ bản. Cho trước một thread of execution (luồng thực thi):

1. Tại một fork point (điểm rẽ nhánh), thêm các task vào đuôi (tail) của deque được gắn với thread đó.
2. Nếu thread đang rảnh rỗi (idle), hãy đánh cắp công việc (steal work) từ đầu (head) của deque được gắn với một thread ngẫu nhiên nào đó khác.
3. Tại một join point chưa thể được hiện thực (tức là goroutine mà nó đang đồng bộ hóa cùng vẫn chưa hoàn thành), hãy lấy (pop) công việc ra khỏi đuôi (tail) của deque của chính thread đó.
4. Nếu deque của thread đó rỗng, thì hoặc là:
   a. Dừng chờ (stall) tại một join.
   b. Đánh cắp công việc từ đầu (head) của deque được gắn với một thread ngẫu nhiên.

Cái này hơi trừu tượng một chút, vậy nên hãy nhìn vào một đoạn code thực tế và xem thuật toán này hoạt động ra sao. Hãy lấy chương trình sau đây, chương trình tính dãy số Fibonacci một cách đệ quy (recursively):

```go
var fib func(n int) <-chan int
fib = func(n int) <-chan int {
    result := make(chan int)
    go func() {
        defer close(result)
        if n <= 2 {
            result <- 1
            return
        }
        result <- <-fib(n-1) + <-fib(n-2)
    }()
    return result
}
fmt.Printf("fib(4) = %d", <-fib(4))
```

Hãy cùng xem phiên bản thuật toán work-stealing này sẽ vận hành ra sao trong chương trình Go này. Giả sử chương trình này đang được thực thi trên một cỗ máy giả định có hai processor đơn nhân (single-core). Chúng ta sẽ khởi sinh một OS thread trên mỗi processor: T1 cho processor một, và T2 cho processor hai. Khi chúng ta đi qua ví dụ này, tôi sẽ chuyển qua lại từ T1 sang T2 nhằm nỗ lực tạo ra một chút cấu trúc cho dễ theo dõi. Trên thực tế, không có điều gì trong số này mang tính tất định (deterministic) cả.

Vậy là chương trình của chúng ta bắt đầu. Ban đầu, chúng ta chỉ có một goroutine, đó là main goroutine (goroutine chính), và chúng ta sẽ giả định rằng nó được lập lịch chạy trên processor một:

_(Hình 6-4: Sơ đồ gồm bốn cột. Cột "T1 call stack" (ngăn xếp lời gọi của T1) chứa "(main goroutine)". Cột "T1 work deque" (deque công việc của T1) rỗng. Cột "T2 call stack" rỗng. Cột "T2 work deque" rỗng.)_

| T1 call stack (ngăn xếp lời gọi của T1) | T1 work deque (deque công việc của T1) | T2 call stack (ngăn xếp lời gọi của T2) | T2 work deque (deque công việc của T2) |
| --- | --- | --- | --- |
| (main goroutine) | | | |

Tiếp theo, chúng ta đi đến lời gọi tới `fib(4)`. Goroutine này sẽ được lập lịch và đặt vào đuôi (tail) của work deque của T1, còn goroutine cha (parent goroutine) sẽ tiếp tục xử lý:

_(Hình 6-5: Sơ đồ gồm bốn cột. Cột "T1 call stack" chứa "(main goroutine)". Cột "T1 work deque" giờ chứa "fib(4)". Cột "T2 call stack" rỗng. Cột "T2 work deque" rỗng.)_

| T1 call stack (ngăn xếp lời gọi của T1) | T1 work deque (deque công việc của T1) | T2 call stack (ngăn xếp lời gọi của T2) | T2 work deque (deque công việc của T2) |
| --- | --- | --- | --- |
| (main goroutine) | fib(4) | | |


Tại thời điểm này, tùy vào thời điểm (timing) cụ thể, một trong hai điều sẽ xảy ra: hoặc T1 hoặc T2 sẽ steal (đánh cắp) goroutine chứa lệnh gọi `fib(4)`. Trong ví dụ này, để minh họa thuật toán rõ ràng hơn, ta sẽ giả định T1 thắng cuộc đua steal; tuy nhiên, điều quan trọng cần lưu ý là cả hai thread đều có thể thắng.

_(Hình 6-x: Trạng thái sau khi goroutine của lệnh gọi `fib(4)` được đưa vào để bị steal. T1 call stack chứa `(main goroutine)` (unrealized join point — điểm join chưa được thực hiện); T1 work deque trống; T2 call stack trống; T2 work deque chứa `fib(4)`.)_

- T1 call stack: `(main goroutine)` (unrealized join point)
- T1 work deque: (trống)
- T2 call stack: (trống)
- T2 work deque: `fib(4)`

`fib(4)` chạy trên T1 và — vì thứ tự thực hiện các phép toán của phép cộng là từ trái sang phải (left-to-right) — đẩy (push) `fib(3)` rồi sau đó là `fib(2)` vào đuôi (tail) của deque của nó:

_(Hình 6-x: T1 đang chạy `fib(4)` và đã push `fib(3)` rồi `fib(2)` vào tail deque của T1.)_

- T1 call stack: `(main goroutine)` (unrealized join point)
- T1 work deque: `fib(4)`, `fib(2)`
- T2 call stack: (trống)
- T2 work deque: `fib(3)`

Tại thời điểm này, T2 vẫn đang nhàn rỗi (idle), nên nó nhặt (pluck) `fib(3)` từ đầu (head) deque của T1. Lưu ý ở đây rằng `fib(2)` — thứ cuối cùng mà `fib(4)` đã push vào hàng đợi (queue), và do đó là thứ đầu tiên mà T1 nhiều khả năng sẽ cần tính toán — vẫn nằm lại trên T1. Chúng ta sẽ thảo luận về lý do tại sao điều này quan trọng sau.

_(Hình 6-x: T2 (đang idle) steal `fib(3)` từ head deque của T1; `fib(2)` vẫn còn lại trên T1.)_

- T1 call stack: `(main goroutine)` (unrealized join point)
- T1 work deque: `fib(2)`
- T2 call stack: `fib(3)`
- T2 work deque: `fib(4)`

Trong khi đó, T1 đạt tới một điểm mà nó không thể tiếp tục làm việc trên `fib(4)` được nữa vì nó đang chờ trên các channel được trả về từ `fib(3)` và `fib(2)`. Đây chính là unrealized join point (điểm join chưa được thực hiện) ở bước ba trong thuật toán của chúng ta. Vì lý do này, nó pop (lấy ra) công việc từ đuôi (tail) hàng đợi của chính mình, ở đây là `fib(2)`:

_(Hình 6-x: T1 gặp unrealized join point trên `fib(4)` và pop `fib(2)` từ tail deque của chính nó để chạy.)_

- T1 call stack: `fib(4)` (unrealized join point), `fib(2)`
- T1 work deque: (trống)
- T2 call stack: `fib(3)`
- T2 work deque: (trống)

Ở đây mọi thứ trở nên hơi khó hiểu một chút. Bởi vì chúng ta không sử dụng backtracking (quay lui) trong thuật toán đệ quy của mình, ta sẽ lên lịch (schedule) một goroutine khác để tính `fib(2)`. Đây là một goroutine mới và tách biệt so với goroutine vừa được schedule trên T1. Goroutine vừa được schedule trên T1 là một phần của lệnh gọi `fib(4)` (tức là, 4−2); goroutine mới này là một phần của lệnh gọi `fib(3)` (tức là, 3−1). Dưới đây là các goroutine vừa được schedule mới từ lệnh gọi `fib(3)`:

_(Hình 6-x: Các goroutine mới được schedule từ lệnh gọi `fib(3)`: T2 đang chạy `fib(3)` và đã push `fib(1)` rồi `fib(2)` vào deque của T2.)_

- T1 call stack: `fib(4)` (unrealized join point), `fib(2)`
- T1 work deque: (trống)
- T2 call stack: `fib(3)`
- T2 work deque: `fib(1)`, `fib(2)`

Tiếp theo, T1 đạt tới trường hợp cơ sở (base case) của thuật toán Fibonacci đệ quy của chúng ta (`n <= 2`) và trả về 1:

_(Hình 6-x: T1 đạt base case trên `fib(2)` và trả về 1.)_

- T1 call stack: `fib(4)` (unrealized join point), `fib(2)` (trả về 1)
- T1 work deque: (trống)
- T2 call stack: `fib(3)`
- T2 work deque: `fib(1)`, `fib(2)`

Sau đó T2 đạt tới một unrealized join point và pop công việc ra khỏi tail deque của nó:

_(Hình 6-x: T2 gặp unrealized join point trên `fib(3)` và pop `fib(2)` từ tail deque của T2; đồng thời T1 vẫn đang ở `fib(4)` (unrealized join point) với `fib(2)` trả về 1.)_

- T1 call stack: `fib(4)` (unrealized join point), `fib(2)` (trả về 1)
- T1 work deque: (trống)
- T2 call stack: `fib(3)` (unrealized join point), `fib(2)`
- T2 work deque: `fib(1)`


Bây giờ T1 lại một lần nữa rảnh rỗi, nên nó đánh cắp (steal) công việc từ phần đầu (head) của work deque của T2:

_(Hình 6-x: T1 call stack chứa (main goroutine) (unrealized join point — join point chưa được thực hiện) và fib(3) (unrealized join point); T1 work deque chứa fib(1). T2 call stack chứa fib(4) (unrealized join point) và fib(2); T2 work deque trống.)_

T2 sau đó lại một lần nữa đạt tới trường hợp cơ sở (base case, n <= 2) và trả về 1:

_(Hình 6-x: T1 call stack chứa (main goroutine) (unrealized join point) và fib(3) (unrealized join point); T1 work deque trống. T2 call stack chứa fib(4) (unrealized join point) và fib(2) (returns 1 — trả về 1); T2 work deque trống.)_

Tiếp theo, T1 cũng đạt tới trường hợp cơ sở (base case) và trả về 1:

_(Hình 6-x: T1 call stack chứa (main goroutine) (unrealized join point) và fib(3) (unrealized join point) (returns 1 — trả về 1); T1 work deque trống. T2 call stack chứa fib(4) (unrealized join point); T2 work deque trống.)_

Lời gọi fib(3) của T2 bây giờ có hai join point đã được thực hiện (realized join points); nghĩa là, các lời gọi tới cả fib(2) và fib(1) đều đã trả về kết quả trên các channel của chúng, và hai goroutine được sinh ra đã join (nối) trở lại goroutine cha của chúng — goroutine đang chứa lời gọi tới fib(3). Nó thực hiện phép cộng (1+1=2) và trả về kết quả trên channel của nó:

_(Hình 6-x: T1 call stack chứa (main goroutine) (unrealized join point); T1 work deque trống. T2 call stack trả về 2 (returns 2); T2 work deque trống. fib(4) (unrealized join point).)_

Điều tương tự sau đó lại xảy ra một lần nữa: goroutine đang chứa lời gọi tới fib(4) đã có hai join point chưa được thực hiện (unrealized join points): fib(3) và fib(2). Chúng ta vừa hoàn thành phần join cho fib(3) ở bước trước, và phần join tới fib(2) đã được hoàn thành khi đó là task cuối cùng mà T2 hoàn thành. Một lần nữa, phép cộng được thực hiện (2+1=3) và kết quả được trả về trên channel của fib(4):

_(Hình 6-x: T1 call stack chứa (main goroutine) (unrealized join point); T1 work deque trống. T2 call stack trả về 3 (return 3); T2 work deque trống.)_

Tại thời điểm này, chúng ta đã thực hiện được join point trong main goroutine (<-fib(4)), và main goroutine có thể tiếp tục. Nó làm điều đó bằng cách in ra kết quả:

_(Hình 6-x: T1 call stack in ra 3 (print 3); T1 work deque trống. T2 call stack trống; T2 work deque trống.)_

Bây giờ, hãy cùng xem xét một số thuộc tính thú vị của thuật toán này. Nhớ lại rằng một thread of execution (luồng thực thi) vừa đẩy (push) vừa (khi cần thiết) lấy ra (pop) từ phần đuôi (tail) của work deque của nó. Công việc nằm ở phần đuôi (tail) của deque có một vài thuộc tính thú vị:

### Nó là công việc nhiều khả năng nhất cần để hoàn thành phần join của cha (parent's join).

Hoàn thành các join nhanh hơn nghĩa là chương trình của chúng ta nhiều khả năng sẽ chạy tốt hơn, và cũng giữ ít thứ trong bộ nhớ hơn.

### Nó là công việc nhiều khả năng nhất vẫn còn nằm trong cache của processor của chúng ta.

Vì đó là công việc mà thread đã làm gần nhất ngay trước công việc hiện tại của nó, nên nhiều khả năng là thông tin này vẫn còn nằm trong cache của CPU mà thread đang thực thi trên đó. Điều này có nghĩa là ít cache miss (lỗi truy xuất cache) hơn!

Nhìn chung, việc lập lịch (scheduling) công việc theo cách này có nhiều lợi ích về hiệu năng (performance) một cách ngầm định.


## Stealing Tasks or Continuations? (Đánh cắp task hay continuation?)

Có một điều mà chúng ta đã hơi lướt qua, đó là câu hỏi: ta đang xếp vào hàng đợi (enqueue) và đánh cắp (steal) cái gì? Dưới mô hình fork-join, có hai lựa chọn: task và continuation. Để chắc rằng bạn hiểu rõ task và continuation là gì trong Go, ta hãy nhìn lại chương trình Fibonacci của mình một lần nữa:

```go
var fib func(n int) <-chan int
fib = func(n int) <-chan int {
	result := make(chan int)
	go func() {
		defer close(result)
		if n <= 2 {
			result <- 1
			return
		}
		result <- <-fib(n-1) + <-fib(n-2)
	}()
	return result
}
fmt.Printf("fib(4) = %d", <-fib(4))
```

Trong Go, các goroutine chính là các task.

Mọi thứ nằm sau lời gọi một goroutine chính là continuation (phần tiếp nối).

Trong lần khảo sát từng bước trước đây về thuật toán work-stealing dùng hàng đợi phân tán (distributed-queue), chúng ta đã xếp các task, tức là các goroutine, vào hàng đợi. Vì một goroutine bao bọc các hàm vốn đóng gói gọn gàng một khối công việc, nên đây là cách suy nghĩ tự nhiên; tuy nhiên, đây thực ra không phải là cách thuật toán work-stealing của Go hoạt động. Thuật toán work-stealing của Go xếp vào hàng đợi và đánh cắp các continuation.

Vậy tại sao điều này lại quan trọng? Việc xếp vào hàng đợi và đánh cắp continuation mang lại cho ta điều gì mà việc xếp vào hàng đợi và đánh cắp task lại không mang lại? Để bắt đầu trả lời câu hỏi này, ta hãy nhìn vào các join point (điểm hợp nhất) của mình.

Theo thuật toán của chúng ta, khi một thread of execution (luồng thực thi) đạt tới một join point chưa được hoàn thành (unrealized), thread đó phải tạm dừng việc thực thi và đi "câu" (go fishing) một task để đánh cắp. Điều này được gọi là một stalling join (sự hợp nhất bị đình trệ), bởi vì nó đang đình trệ tại join trong khi đi tìm việc để làm. Cả thuật toán task-stealing lẫn continuation-stealing đều có các stalling join, nhưng có một khác biệt đáng kể về tần suất xảy ra đình trệ (stall).

Hãy xét điều này: khi tạo một goroutine, rất có khả năng chương trình của bạn sẽ muốn hàm trong goroutine đó được thực thi. Cũng khá có khả năng là continuation từ goroutine đó tại một thời điểm nào đó sẽ muốn join (hợp nhất) với goroutine ấy. Và không hiếm khi continuation cố gắng thực hiện một join trước khi goroutine kịp hoàn tất. Với những tiên đề này, khi lập lịch (schedule) một goroutine, sẽ là hợp lý nếu ta bắt tay làm việc với nó ngay lập tức.

Bây giờ hãy nhớ lại các đặc tính của một thread đẩy (push) và lấy ra (pop) công việc vào/khỏi đuôi (tail) deque của nó, còn các thread khác thì lấy công việc ra từ đầu (head). Nếu ta đẩy continuation vào đuôi của deque, nó là thứ ít có khả năng bị đánh cắp nhất bởi một thread khác đang lấy các thứ ra từ đầu của deque, và do đó trở nên rất có khả năng là ta sẽ có thể lấy lại nó ngay khi vừa thực thi xong goroutine của mình, nhờ vậy tránh được một stall (sự đình trệ). Điều này cũng làm cho task đã được fork trông giống hệt như một lời gọi hàm: thread nhảy sang thực thi goroutine rồi quay lại continuation sau khi nó hoàn tất.

Ta hãy xem việc áp dụng continuation-stealing vào chương trình Fibonacci của mình. Vì việc biểu diễn các continuation kém rõ ràng hơn so với task một chút, nên ta sẽ dùng các quy ước sau:

- Khi một continuation được xếp vào một work deque, ta sẽ ghi nó là _cont. of X_ (continuation của X).
- Khi một continuation được lấy ra khỏi hàng đợi (dequeue) để thực thi, ta sẽ ngầm chuyển đổi continuation đó thành lời gọi tiếp theo của `fib`.

Những gì tiếp theo đây là một sự biểu diễn sát hơn với những gì runtime của Go đang thực sự làm.

Một lần nữa, ta bắt đầu với goroutine main:

_(Hình 6-x: Trạng thái ban đầu. T1 call stack chứa `main`; T1 work deque rỗng. T2 call stack rỗng; T2 work deque rỗng.)_

| T1 call stack | T1 work deque | T2 call stack | T2 work deque |
| --- | --- | --- | --- |
| main | | | |

Goroutine main gọi `fib(4)` và continuation từ lời gọi này được xếp vào đuôi của work deque của T1:

_(Hình 6-x: T1 call stack chứa `fib(4)`; T1 work deque chứa `cont. of main`. T2 call stack rỗng; T2 work deque rỗng.)_

| T1 call stack | T1 work deque | T2 call stack | T2 work deque |
| --- | --- | --- | --- |
| fib(4) | cont. of main | | |

T2 đang rảnh (idle) nên nó đánh cắp continuation của main:

_(Hình 6-x: T1 call stack chứa `fib(4)`; T1 work deque rỗng. T2 call stack chứa `cont. of main`; T2 work deque rỗng.)_

| T1 call stack | T1 work deque | T2 call stack | T2 work deque |
| --- | --- | --- | --- |
| fib(4) | | cont. of main | |

Lời gọi tới `fib(4)` sau đó lập lịch cho `fib(3)`, vốn được thực thi ngay lập tức, và T1 đẩy continuation của `fib(4)` vào đuôi của deque của nó:

_(Hình 6-x: T1 call stack chứa `fib(3)`; T1 work deque chứa `cont. of fib(4)`. T2 call stack chứa `cont. of main`; T2 work deque rỗng.)_

| T1 call stack | T1 work deque | T2 call stack | T2 work deque |
| --- | --- | --- | --- |
| fib(3) | cont. of fib(4) | cont. of main | |


Khi T2 cố gắng thực thi continuation của `main`, nó gặp một join point chưa được hiện thực hóa (unrealized join point); do đó, nó đánh cắp (steal) thêm công việc từ T1. Lần này, đó là continuation của lời gọi đến `fib(4)`:

_(Hình 6-x: Trạng thái sau khi T2 steal tiếp công việc từ T1. T1 đang xử lý `fib(3)` (call stack), work deque của T1 rỗng. T2 có continuation của `main` (unrealized join point) trong call stack, và continuation của `fib(4)` trong work deque.)_

- **T1 call stack:** `fib(3)`
- **T1 work deque:** (rỗng)
- **T2 call stack:** cont. of main (unrealized join point)
- **T2 work deque:** cont. of fib(4)

Tiếp theo, lời gọi `fib(3)` của T1 lập lịch (schedule) goroutine cho `fib(2)` và ngay lập tức bắt đầu thực thi nó. Continuation của `fib(3)` được đẩy (push) vào đuôi (tail) của work deque của T1:

_(Hình 6-x: T1 đang thực thi `fib(2)` (call stack), với continuation của `fib(3)` nằm trong work deque. T2 vẫn giữ continuation của `main` trong call stack và continuation của `fib(4)` trong work deque.)_

- **T1 call stack:** `fib(2)`
- **T1 work deque:** cont. of fib(3)
- **T2 call stack:** cont. of main
- **T2 work deque:** cont. of fib(4)

Việc T2 thực thi continuation của `fib(4)` tiếp tục đúng chỗ mà T1 đã dừng lại, và nó lập lịch `fib(2)`, bắt đầu thực thi nó ngay lập tức, rồi một lần nữa đưa `fib(4)` vào hàng đợi (enqueue):

_(Hình 6-x: T1 đang thực thi `fib(2)` (call stack) với continuation của `fib(3)` trong work deque. T2 đang thực thi `fib(2)` (call stack), bên dưới là continuation của `main` (unrealized join point), và continuation của `fib(4)` trong work deque.)_

- **T1 call stack:** `fib(2)`
- **T1 work deque:** cont. of fib(3)
- **T2 call stack:** cont. of main (unrealized join point), `fib(2)`
- **T2 work deque:** cont. of fib(4)

Tiếp theo, lời gọi `fib(2)` của T1 đạt đến trường hợp cơ sở (base case) của thuật toán đệ quy của chúng ta và trả về 1:

_(Hình 6-x: Lời gọi `fib(2)` trên T1 trả về 1, work deque của T1 còn lại continuation của `fib(3)`. Trên T2, lời gọi `fib(2)` cũng đang được thực thi bên dưới continuation của `main` (unrealized join point), work deque của T2 chứa continuation của `fib(4)`.)_

- **T1 call stack:** (returns 1)
- **T1 work deque:** cont. of fib(3)
- **T2 call stack:** cont. of main (unrealized join point)
- **T2 work deque:** cont. of fib(4), `fib(2)`

Sau đó T2 cũng đạt đến trường hợp cơ sở và trả về 1:

_(Hình 6-x: Lời gọi `fib(2)` trên T2 trả về 1. T1 vẫn còn continuation của `fib(3)` trong work deque. T2 còn continuation của `main` (unrealized join point) trong call stack và continuation của `fib(4)` trong work deque.)_

- **T1 call stack:** (returns 1)
- **T1 work deque:** cont. of fib(3)
- **T2 call stack:** cont. of main (unrealized join point)
- **T2 work deque:** cont. of fib(4), (returns 1)

Sau đó T1 đánh cắp công việc từ chính hàng đợi của nó và bắt đầu thực thi `fib(1)`. Hãy để ý cách chuỗi lời gọi (call chain) trên T1 đã diễn ra: `fib(3)` → `fib(2)` → `fib(1)`. Đây chính là lợi ích của continuation stealing (đánh cắp continuation) mà chúng ta đã thảo luận trước đó!

_(Hình 6-x: T1 đang thực thi `fib(1)` (call stack), work deque của T1 rỗng. T2 còn continuation của `main` (unrealized join point) trong call stack, và continuation của `fib(4)` cùng giá trị trả về 1 trong work deque.)_

- **T1 call stack:** `fib(1)`
- **T1 work deque:** (rỗng)
- **T2 call stack:** cont. of main (unrealized join point)
- **T2 work deque:** cont. of fib(4), (returns 1)

Lúc này T2 đang ở cuối continuation của `fib(4)`, nhưng chỉ có một join point được hiện thực hóa: `fib(2)`. Lời gọi `fib(3)` vẫn còn đang được T1 xử lý. T2 nhàn rỗi (idle) vì không có công việc nào để đánh cắp:

_(Hình 6-x: T1 vẫn đang thực thi `fib(1)` (call stack), work deque của T1 rỗng. T2 còn continuation của `main` (unrealized join point) trong call stack, và `fib(4)` (unrealized join point) trong work deque.)_

- **T1 call stack:** `fib(1)`
- **T1 work deque:** (rỗng)
- **T2 call stack:** cont. of main (unrealized join point)
- **T2 work deque:** fib(4) (unrealized join point)

T1 bây giờ đang ở cuối continuation của nó, `fib(3)`, và cả hai join point của nó từ `fib(2)` và `fib(1)` đều đã được thỏa mãn. T1 trả về 2:

_(Hình 6-x: Lời gọi `fib(3)` trên T1 trả về 2, cả call stack và work deque của T1 đều rỗng. T2 còn continuation của `main` (unrealized join point) trong call stack, và giá trị trả về 2 trong work deque.)_

- **T1 call stack:** (returns 2)
- **T1 work deque:** (rỗng)
- **T2 call stack:** cont. of main (unrealized join point)
- **T2 work deque:** (returns 2)

Giờ đây cả hai join point cho `fib(4)`, `fib(3)`, và `fib(2)` đều đã được thỏa mãn. T2 có thể thực hiện phép tính của nó và trả về kết quả (2+1=3):

_(Hình 6-x: T1 đã rỗng cả call stack lẫn work deque. T2 còn continuation của `main` (unrealized join point) trong call stack và giá trị trả về 3 trong work deque.)_

- **T1 call stack:** (rỗng)
- **T1 work deque:** (rỗng)
- **T2 call stack:** cont. of main (unrealized join point)
- **T2 work deque:** (returns 3)

Cuối cùng, join point của goroutine `main` đã được hiện thực hóa và nó nhận được giá trị từ lời gọi `fib(4)` và có thể in ra kết quả, 3:

_(Hình 6-x: T1 rỗng hoàn toàn. T2 đang thực thi `main` (in ra 3) trong call stack, work deque của T2 rỗng.)_

- **T1 call stack:** (rỗng)
- **T1 work deque:** (rỗng)
- **T2 call stack:** main (prints 3)
- **T2 work deque:** (rỗng)

Khi đi qua từng bước của ví dụ này, chúng ta đã thoáng thấy cách các continuation giúp thực thi mọi thứ một cách tuần tự (serially) trên T1. Nếu chúng ta nhìn vào các thống kê của lần chạy này (với continuation stealing) so với lần chạy với task stealing, một bức tranh rõ ràng hơn về các lợi ích bắt đầu hiện ra:

| Thống kê (Statistic) | Continuation stealing | Task stealing |
| --- | --- | --- |
| Số bước (# Steps) | 14 | 15 |
| Độ dài deque tối đa (Max Deque Length) | 2 | 2 |
| Số join bị đình trệ (# Stalled Joins) | 2 (tất cả trên các thread nhàn rỗi) | 3 (tất cả trên các thread đang bận) |
| Kích thước call stack (Size of call stack) | 2 | 3 |


Những con số thống kê này nhìn có vẻ sát nhau, nhưng nếu ta ngoại suy ra các chương trình lớn hơn, ta có thể bắt đầu thấy được vì sao continuation stealing (đánh cắp continuation) lại có thể mang lại lợi ích đáng kể.

Ta cũng hãy xem việc chạy chương trình này trông như thế nào khi chỉ có một thread (luồng) thực thi:

_(Hình 6-x: Diễn tiến của thuật toán khi chỉ có một thread T1, hiển thị call stack (ngăn xếp lời gọi) và work deque (hàng đợi công việc hai đầu) của T1 qua từng bước thực thi của `fib(4)`.)_

```
Call stack của T1
main

Work deque của T1

```

```
Call stack của T1

Work deque của T1
main

fib(4)

```

```
Call stack của T1
fib(3)

Work deque của T1
main
cont. của fib(4)

```

```
Call stack của T1
fib(2)

Work deque của T1
main
cont. của fib(4)
cont. của fib(3)

```

```
Call stack của T1
(trả về 1)

Work deque của T1
main
cont. của fib(4)
cont. của fib(3)

```

```
Call stack của T1
fib(1)

Work deque của T1
main
cont. của fib(4)

```

```
Call stack của T1
(trả về 1)

Work deque của T1
main
cont. của fib(4)

```

```
Call stack của T1
(trả về 2)

Work deque của T1
main
cont. của fib(4)

fib(2)

```

```
Call stack của T1

Work deque của T1
main

```

```
Call stack của T1
(trả về 1)

Work deque của T1
main

```

```
Call stack của T1
(trả về 3)

Work deque của T1
main

```

```
Call stack của T1
main (in ra 3)

Work deque của T1

```

Thú vị thay! Việc chạy trên một thread duy nhất khi dùng goroutine cũng giống hệt như khi ta chỉ dùng các hàm thông thường! Đây là một lợi ích nữa của continuation stealing.

Cân nhắc mọi yếu tố, đánh cắp continuation được xem là ưu việt hơn về mặt lý thuyết so với đánh cắp task, và do đó tốt nhất là nên đưa continuation vào hàng đợi chứ không phải goroutine. Như bạn có thể thấy từ bảng dưới đây, đánh cắp continuation có một vài lợi ích:

|  | Continuation | Child |
| --- | --- | --- |
| Kích thước hàng đợi (Queue Size) | Bounded (có giới hạn) | Unbounded (không giới hạn) |
| Thứ tự thực thi (Order of Execution) | Serial (tuần tự) | Out of Order (không theo thứ tự) |
| Join Point (điểm hợp nhất) | Nonstalling (không bị đình trệ) | Stalling (bị đình trệ) |

Vậy tại sao không phải mọi thuật toán work-stealing đều triển khai continuation stealing? À, continuation stealing thường đòi hỏi sự hỗ trợ từ trình biên dịch (compiler). May mắn thay, Go có trình biên dịch riêng của mình, và continuation stealing chính là cách mà thuật toán work-stealing của Go được triển khai. Những ngôn ngữ không có được sự thuận lợi này thường triển khai đánh cắp task, hay còn gọi là đánh cắp "child" (con), dưới dạng một thư viện (library).

Mặc dù mô hình này gần với thuật toán của Go hơn, nó vẫn chưa thể hiện được toàn bộ bức tranh. Go còn thực hiện thêm những tối ưu hóa khác. Trước khi phân tích những tối ưu đó, hãy chuẩn bị bối cảnh bằng cách bắt đầu sử dụng hệ thống thuật ngữ của Go scheduler (bộ lập lịch của Go) như được trình bày trong mã nguồn.

Scheduler của Go có ba khái niệm chính:

**G**
Một goroutine.

**M**
Một OS thread (luồng hệ điều hành) (trong mã nguồn cũng được gọi là *machine* — máy).

**P**
Một context (ngữ cảnh) (trong mã nguồn cũng được gọi là *processor* — bộ xử lý).

Trong phần thảo luận về work stealing của chúng ta, M tương đương với T, và P tương đương với work deque (việc thay đổi GOMAXPROCS sẽ thay đổi số lượng các P được cấp phát). G là một goroutine, nhưng hãy nhớ rằng nó biểu diễn trạng thái hiện tại của một goroutine, đáng chú ý nhất là program counter (PC — bộ đếm chương trình) của nó. Điều này cho phép một G biểu diễn một continuation để Go có thể thực hiện continuation stealing.

Trong runtime của Go, các M được khởi động, sau đó các M này host (lưu trữ, chứa) các P, và rồi các P lập lịch và host các G:

_(Hình 6-x: Sơ đồ phân cấp cho thấy các M (OS thread) host các P (context), và các P lần lượt lập lịch và host các G (goroutine).)_

Về cá nhân, tôi thấy khó theo dõi phần phân tích cách thuật toán này hoạt động khi chỉ dùng riêng ký hiệu này, nên trong phần phân tích này tôi sẽ dùng tên đầy đủ của chúng. Được rồi, giờ thì chúng ta đã nắm được các thuật ngữ, hãy cùng xem scheduler của Go hoạt động như thế nào!

Như ta đã đề cập, thiết lập GOMAXPROCS kiểm soát số lượng context khả dụng cho runtime sử dụng. Thiết lập mặc định là một context cho mỗi CPU logic (logical CPU) trên máy chủ (host machine). Không giống như context, có thể có nhiều hoặc ít OS thread hơn so với số lõi (core) nhằm giúp runtime của Go quản lý những việc như garbage collection (thu gom rác) và goroutine. Tôi nêu điều này lên vì có một bảo đảm rất quan trọng trong runtime: sẽ luôn có ít nhất đủ số OS thread khả dụng để xử lý việc host mọi context. Điều này cho phép runtime thực hiện một tối ưu hóa quan trọng. Runtime cũng chứa một thread pool (bể luồng) dành cho những thread hiện không được sử dụng. Bây giờ hãy nói về những tối ưu hóa đó!

Hãy xem điều gì sẽ xảy ra nếu bất kỳ goroutine nào bị chặn (blocked), hoặc bởi tác vụ vào/ra (input/output), hoặc bởi việc thực hiện một system call (lời gọi hệ thống) bên ngoài runtime của Go. OS thread đang host goroutine đó cũng sẽ bị chặn theo và sẽ không thể tiến triển hay host bất kỳ goroutine nào khác. Về mặt logic, điều này hoàn toàn ổn, nhưng xét từ góc độ hiệu năng, Go có thể làm nhiều hơn để giữ cho các processor trên máy hoạt động tích cực nhất có thể.

Điều mà Go làm trong tình huống này là tách (dissociate) context khỏi OS thread, để context có thể được chuyển giao (handed off) sang một OS thread khác, một thread không bị chặn. Điều này cho phép context lập lịch thêm các goroutine khác, qua đó cho phép runtime giữ cho các CPU của máy chủ luôn hoạt động. Goroutine bị chặn vẫn còn liên kết với thread bị chặn. Khi goroutine cuối cùng được giải chặn (unblocked), OS thread host nó sẽ cố gắng đánh cắp lại (steal back) một context từ một trong các OS thread khác để nó có thể tiếp tục thực thi goroutine vốn đã bị chặn trước đó. Tuy nhiên, đôi khi điều này không phải lúc nào cũng khả thi. Trong trường hợp này, thread sẽ đặt goroutine của nó lên một global context (context toàn cục), thread sẽ đi vào trạng thái ngủ (sleep), và nó sẽ được đưa vào thread pool của runtime để dùng về sau (chẳng hạn, nếu một goroutine lại bị chặn lần nữa).

Global context mà ta vừa đề cập không khớp với những phần thảo luận trước đây của ta về các thuật toán work-stealing trừu tượng. Nó là một chi tiết triển khai (implementation detail) phát sinh do cách Go tối ưu hóa việc sử dụng CPU. Để bảo đảm rằng các goroutine được đặt vào global context không nằm ở đó mãi mãi, một vài bước bổ sung được thêm vào thuật toán work-stealing. Theo định kỳ, một context sẽ kiểm tra global context để xem có goroutine nào ở đó không, và khi hàng đợi của một context trống rỗng, trước tiên nó sẽ kiểm tra global context để tìm công việc để đánh cắp trước khi kiểm tra các context của những OS thread khác.

Ngoài tác vụ vào/ra và các system call, Go còn cho phép các goroutine bị preempt (chiếm dụng, giành quyền) trong bất kỳ lời gọi hàm nào. Điều này hoạt động song hành với triết lý của Go là ưu tiên những tác vụ concurrent (đồng thời) có độ chi tiết rất mịn (fine-grained), bằng cách bảo đảm rằng runtime có thể lập lịch công việc một cách hiệu quả. Một ngoại lệ đáng chú ý mà đội ngũ phát triển vẫn đang cố gắng giải quyết là những goroutine không thực hiện bất kỳ tác vụ vào/ra, system call, hay lời gọi hàm nào. Hiện tại, những loại goroutine như vậy không thể bị preempt và có thể gây ra những vấn đề nghiêm trọng như thời gian chờ GC (garbage collection) kéo dài, hoặc thậm chí deadlock (bế tắc). May mắn thay, từ góc độ giai thoại, đây là một hiện tượng cực kỳ hiếm gặp.


## Presenting All of This to the Developer (Trình bày tất cả điều này cho lập trình viên)

Giờ đây, khi bạn đã hiểu các goroutine hoạt động như thế nào ở phía sau hậu trường, hãy một lần nữa lùi lại và nhắc lại cách mà các lập trình viên (developer) tương tác với tất cả những điều này: từ khóa `go`. Chỉ vậy thôi! Đặt từ `go` trước một hàm (function) hoặc một closure, và bạn đã tự động lên lịch (schedule) một task sẽ được chạy theo cách hiệu quả nhất cho cỗ máy mà nó đang chạy trên đó. Với tư cách là lập trình viên, chúng ta vẫn đang suy nghĩ bằng những primitive (thành phần cơ bản) mà chúng ta đã quen thuộc: các hàm. Chúng ta không phải hiểu một cách làm việc mới, những cấu trúc dữ liệu phức tạp, hay các thuật toán lập lịch (scheduling algorithm).

Khả năng mở rộng (scaling), tính hiệu quả (efficiency), và sự đơn giản (simplicity). Đây chính là điều khiến cho các goroutine trở nên hấp dẫn đến vậy.


## Conclusion (Kết luận)

Đến đây, chúng ta đã đi qua toàn bộ bức tranh về concurrency (lập trình đồng thời) trong Go: từ những nguyên lý đầu tiên (first principles), đến cách sử dụng cơ bản, đến các pattern (mẫu thiết kế), và cách runtime thực hiện mọi thứ. Tôi thành thật hy vọng cuốn sách này đã mang lại cho bạn một sự nắm bắt vững vàng về concurrency trong Go, và hỗ trợ bạn hoàn thành tất cả những bản hack vẻ vang của mình. Cảm ơn bạn!


