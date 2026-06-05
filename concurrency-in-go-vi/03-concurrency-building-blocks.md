# Chapter 3 — Go's Concurrency Building Blocks (Các khối xây dựng Concurrency của Go)

> Bản dịch tiếng Việt sách **"Concurrency in Go"** (Katherine Cox-Buday, O'Reilly 2017). Dịch **đầy đủ, không lược bỏ**; giữ nguyên thuật ngữ chuyên ngành tiếng Anh, kèm giải thích _in nghiêng_ ở những chỗ khó. Dùng cho mục đích học cá nhân.

## Goroutines

Goroutine là một trong những đơn vị tổ chức cơ bản nhất trong một chương trình Go, vì vậy điều quan trọng là chúng ta phải hiểu chúng là gì và chúng hoạt động ra sao. Thực tế, mọi chương trình Go đều có ít nhất một goroutine: main goroutine (goroutine chính), thứ được tạo và khởi động một cách tự động khi tiến trình (process) bắt đầu. Trong gần như bất kỳ chương trình nào, sớm hay muộn bạn cũng sẽ thấy mình tìm đến một goroutine để hỗ trợ giải quyết các bài toán của mình. Vậy chúng là gì?

Nói một cách hết sức đơn giản, một goroutine là một hàm đang chạy concurrently (đồng thời — hãy nhớ: không nhất thiết là chạy song song parallel!) song hành cùng với các đoạn code khác. Bạn có thể khởi động một goroutine đơn giản bằng cách đặt từ khóa `go` trước một hàm:

```go
func main() {
    go sayHello()
    // tiếp tục làm những việc khác
}
func sayHello() {
    fmt.Println("hello")
}
```

Các anonymous function (hàm vô danh) cũng hoạt động được! Đây là một ví dụ làm điều tương tự như ví dụ trước; tuy nhiên, thay vì tạo một goroutine từ một hàm, chúng ta tạo một goroutine từ một anonymous function:

```go
go func() {
    fmt.Println("hello")
}()
// tiếp tục làm những việc khác
```

Lưu ý rằng chúng ta phải gọi (invoke) anonymous function ngay lập tức để sử dụng được từ khóa `go`.

Ngoài ra, bạn có thể gán hàm cho một biến và gọi anonymous function như thế này:

```go
sayHello := func() {
    fmt.Println("hello")
}
go sayHello()
// tiếp tục làm những việc khác
```

Điều này tuyệt làm sao! Chúng ta có thể tạo ra một khối logic concurrent (đồng thời) chỉ với một hàm và một từ khóa duy nhất! Tin hay không thì tùy, đó là tất cả những gì bạn cần biết để khởi động các goroutine. Còn rất nhiều điều để nói về việc làm thế nào sử dụng chúng cho đúng cách, đồng bộ hóa (synchronize) chúng, và tổ chức chúng, nhưng đây thực sự là tất cả những gì bạn cần biết để bắt đầu sử dụng chúng. Phần còn lại của chương này sẽ đi sâu hơn vào việc goroutine là gì và chúng hoạt động ra sao. Nếu bạn chỉ quan tâm đến việc viết một ít code chạy đúng với goroutine, bạn có thể cân nhắc bỏ qua để đi tới phần tiếp theo.

Vậy hãy cùng xem điều gì đang diễn ra ở hậu trường: goroutine thực sự hoạt động như thế nào? Chúng có phải là OS thread (luồng của hệ điều hành) không? Là green thread chăng? Chúng ta có thể tạo bao nhiêu goroutine?

Goroutine là đặc trưng riêng của Go (mặc dù một vài ngôn ngữ khác cũng có một concurrency primitive — nguyên thủy đồng thời — tương tự). Chúng không phải là OS thread, và chúng cũng không hẳn là green thread — tức là những thread được quản lý bởi runtime của một ngôn ngữ — chúng là một mức trừu tượng cao hơn được gọi là coroutine. Coroutine đơn giản là các subroutine (chương trình con) chạy concurrent (hàm, closure, hoặc method trong Go) mang tính nonpreemptive (không thể bị tước quyền) — nghĩa là, chúng không thể bị ngắt (interrupt). Thay vào đó, coroutine có nhiều điểm xuyên suốt mà tại đó cho phép tạm dừng (suspension) hoặc tái nhập (reentry).

Điều khiến goroutine trở nên đặc trưng riêng của Go là sự tích hợp sâu của chúng với runtime của Go. Goroutine không tự định nghĩa các điểm tạm dừng (suspension) hay tái nhập (reentry) của riêng mình; runtime của Go quan sát hành vi lúc chạy (runtime behavior) của các goroutine và tự động tạm dừng chúng khi chúng bị block (chặn) và rồi tiếp tục cho chúng chạy lại khi chúng được giải tỏa (unblocked). Theo một cách nào đó, điều này khiến chúng có thể bị tước quyền (preemptable), nhưng chỉ tại những điểm mà goroutine đã trở nên bị block. Đó là một sự hợp tác tinh tế giữa runtime và logic của một goroutine. Như vậy, goroutine có thể được xem là một lớp coroutine đặc biệt.

Coroutine, và do đó cả goroutine, là những cấu trúc concurrent một cách ngầm định, nhưng tính concurrency lại không phải là một thuộc tính của bản thân coroutine: phải có một thứ gì đó đứng ra chứa (host) nhiều coroutine cùng một lúc và trao cho mỗi cái một cơ hội để thực thi — nếu không, chúng sẽ chẳng phải là concurrent! Lưu ý rằng điều này không hàm ý rằng coroutine là parallel (song song) một cách ngầm định. Hoàn toàn có thể có nhiều coroutine thực thi một cách tuần tự để tạo ra ảo giác về tính song song (parallelism), và thực tế điều này diễn ra suốt trong Go.

Cơ chế của Go để chứa (host) các goroutine là một hiện thực của thứ được gọi là M:N scheduler (bộ lập lịch M:N), nghĩa là nó ánh xạ M green thread tới N OS thread. Các goroutine sau đó được lập lịch (scheduled) lên trên các green thread. Khi chúng ta có nhiều goroutine hơn số green thread khả dụng, scheduler sẽ lo việc phân phối các goroutine trên các thread khả dụng và đảm bảo rằng khi những goroutine này bị block, các goroutine khác có thể được chạy. Chúng ta sẽ thảo luận tất cả những điều này hoạt động như thế nào ở Chương 6, nhưng ở đây chúng ta sẽ đề cập đến cách Go mô hình hóa tính concurrency.

Go tuân theo một mô hình concurrency được gọi là mô hình fork-join.¹ Từ *fork* (rẽ nhánh) ám chỉ thực tế rằng tại bất kỳ điểm nào trong chương trình, nó có thể tách ra một nhánh thực thi con (child branch) để chạy concurrently cùng với nhánh cha (parent) của nó. Từ *join* (hợp nhất) ám chỉ thực tế rằng tại một điểm nào đó trong tương lai, những nhánh thực thi concurrent này sẽ hợp nhất trở lại với nhau. Nơi mà nhánh con tái hợp với nhánh cha được gọi là join point (điểm hợp nhất). Đây là một biểu diễn bằng đồ họa để giúp bạn hình dung nó:

_(Hình 3-1: Sơ đồ minh họa mô hình fork-join. Nhánh cha (parent) thực hiện một thao tác *fork* để tách ra một nhánh con (child) chạy concurrently; sau đó hai nhánh hợp nhất trở lại tại join point — điểm hợp nhất.)_

Câu lệnh `go` là cách Go thực hiện một thao tác *fork*, và những nhánh thực thi đã được fork ra chính là các goroutine. Hãy quay lại với ví dụ goroutine đơn giản của chúng ta:

```go
sayHello := func() {
    fmt.Println("hello")
}
go sayHello()
// tiếp tục làm những việc khác
```

Ở đây, hàm `sayHello` sẽ được chạy trên goroutine của riêng nó, trong khi phần còn lại của chương trình vẫn tiếp tục thực thi. Trong ví dụ này, không có join point nào cả. Goroutine thực thi `sayHello` sẽ chỉ đơn giản thoát ra tại một thời điểm không xác định nào đó trong tương lai, còn phần còn lại của chương trình thì lúc đó sẽ đã tiếp tục thực thi rồi.

Tuy nhiên, có một vấn đề với ví dụ này: như được viết ở đây, không xác định được liệu hàm `sayHello` rốt cuộc có bao giờ được chạy hay không. Goroutine sẽ được tạo ra và được lập lịch với runtime của Go để thực thi, nhưng nó có thể thực sự không có được cơ hội nào để chạy trước khi main goroutine thoát ra.

Quả thật, vì chúng ta lược bỏ phần còn lại của hàm `main` cho đơn giản, khi chúng ta chạy ví dụ nhỏ này, gần như chắc chắn rằng chương trình sẽ thực thi xong trước khi goroutine chứa lời gọi tới `sayHello` kịp được khởi động. Kết quả là, bạn sẽ không thấy từ "hello" được in ra stdout. Bạn có thể đặt một lệnh `time.Sleep` sau khi tạo goroutine, nhưng hãy nhớ rằng việc này thực ra không tạo ra một join point, mà chỉ tạo ra một race condition (điều kiện tranh chấp). Nếu bạn còn nhớ Chương 1, bạn làm tăng xác suất goroutine sẽ chạy trước khi thoát, nhưng bạn không bảo đảm được điều đó. Chính các join point mới là thứ bảo đảm tính đúng đắn (correctness) của chương trình và loại bỏ được race condition.

Để tạo ra một join point, bạn phải đồng bộ hóa (synchronize) main goroutine và goroutine `sayHello`. Điều này có thể được thực hiện theo nhiều cách, nhưng tôi sẽ dùng một cách mà chúng ta sẽ bàn tới ở mục "The sync Package" trang 47: `sync.WaitGroup`. Ngay bây giờ thì việc hiểu xem ví dụ này tạo ra một join point như thế nào là không quan trọng, chỉ cần hiểu rằng nó tạo ra một join point giữa hai goroutine là đủ. Đây là một phiên bản đúng của ví dụ của chúng ta:

```go
var wg sync.WaitGroup
sayHello := func() {
    defer wg.Done()
    fmt.Println("hello")
}
wg.Add(1)
go sayHello()
wg.Wait() // Đây là join point.
```

- Đây là join point.

Đoạn này tạo ra:

```
hello
```

Ví dụ này sẽ block main goroutine một cách tất định (deterministically) cho đến khi goroutine chứa hàm `sayHello` kết thúc. Bạn sẽ học cách `sync.WaitGroup` hoạt động ở mục "The sync Package" trang 47, nhưng để làm cho các ví dụ của chúng ta được đúng, tôi sẽ bắt đầu sử dụng nó để tạo ra các join point.

Chúng ta đã sử dụng rất nhiều anonymous function trong các ví dụ của mình để tạo nhanh những ví dụ goroutine. Hãy chuyển sự chú ý của chúng ta sang closure. Closure khép kín (close around) phạm vi từ vựng (lexical scope) mà chúng được tạo ra trong đó, qua đó bắt giữ (capture) các biến. Nếu bạn chạy một closure trong một goroutine, liệu closure đó thao tác trên một bản sao (copy) của các biến này, hay là trên các tham chiếu (reference) gốc? Hãy cùng thử và xem:

```go
var wg sync.WaitGroup
salutation := "hello"
wg.Add(1)
go func() {
    defer wg.Done()
    salutation = "welcome" // Ở đây ta thấy goroutine đang chỉnh sửa giá trị của biến salutation.
}()
wg.Wait()
fmt.Println(salutation)
```

- Ở đây chúng ta thấy goroutine đang chỉnh sửa giá trị của biến `salutation`.

Bạn nghĩ giá trị của `salutation` sẽ là gì: "hello" hay "welcome"? Hãy chạy nó và tìm hiểu xem:

```
welcome
```

Thú vị thật! Hóa ra các goroutine thực thi bên trong cùng một không gian địa chỉ (address space) nơi chúng được tạo ra, và vì thế chương trình của chúng ta in ra từ "welcome". Hãy thử một ví dụ khác. Bạn nghĩ chương trình này sẽ xuất ra cái gì?

```go
var wg sync.WaitGroup
for _, salutation := range []string{"hello", "greetings", "good day"} {
    wg.Add(1)
    go func() {
        defer wg.Done()
        fmt.Println(salutation) // Ở đây ta tham chiếu tới biến vòng lặp salutation được tạo ra khi range qua một string slice.
    }()
}
wg.Wait()
```

- Ở đây chúng ta tham chiếu tới biến vòng lặp `salutation` được tạo ra bằng cách range (duyệt) qua một string slice.

Câu trả lời khó nhằn hơn hầu hết mọi người tưởng, và là một trong số ít những điều gây bất ngờ trong Go. Hầu hết mọi người theo trực giác sẽ nghĩ rằng đoạn này sẽ in ra các từ "hello", "greetings", và "good day" theo một thứ tự không tất định nào đó, nhưng hãy xem nó làm gì:

```
good day
good day
good day
```

Điều đó khá là bất ngờ! Hãy cùng tìm ra điều gì đang diễn ra ở đây. Trong ví dụ này, goroutine đang chạy một closure đã khép kín quanh (closed over) biến lặp (iteration variable) `salutation`, biến này có kiểu `string`. Khi vòng lặp của chúng ta lặp qua, `salutation` đang được gán cho giá trị `string` tiếp theo trong slice literal (hằng slice). Bởi vì các goroutine đang được lập lịch có thể chạy tại bất kỳ thời điểm nào trong tương lai, không xác định được những giá trị nào sẽ được in ra từ bên trong goroutine. Trên máy của tôi, có một xác suất cao rằng vòng lặp sẽ thoát ra trước khi các goroutine được bắt đầu. Điều này có nghĩa là biến `salutation` rơi ra khỏi phạm vi (falls out of scope). Vậy thì chuyện gì xảy ra? Liệu các goroutine còn có thể tham chiếu tới một thứ đã rơi ra khỏi phạm vi không? Chẳng phải các goroutine sẽ đang truy cập vào vùng bộ nhớ mà có khả năng đã bị thu dọn rác (garbage collected) hay sao?

Đây là một ghi chú lề thú vị về cách Go quản lý bộ nhớ. Runtime của Go đủ tinh ý để biết rằng một tham chiếu tới biến `salutation` vẫn đang được giữ, và do đó sẽ chuyển vùng bộ nhớ đó lên heap để các goroutine có thể tiếp tục truy cập nó.

Thông thường trên máy của tôi, vòng lặp thoát ra trước khi bất kỳ goroutine nào bắt đầu chạy, vì vậy `salutation` được chuyển lên heap khi đang giữ một tham chiếu tới giá trị cuối cùng trong string slice của tôi, "good day". Và như thế, tôi thường thấy "good day" được in ra ba lần. Cách đúng đắn để viết vòng lặp này là truyền một bản sao của `salutation` vào trong closure, sao cho tới thời điểm goroutine được chạy, nó sẽ đang thao tác trên dữ liệu từ lần lặp của nó trong vòng lặp:

```go
var wg sync.WaitGroup
for _, salutation := range []string{"hello", "greetings", "good day"} {
    wg.Add(1)
    go func(salutation string) { // Ở đây ta khai báo một tham số, giống như bất kỳ hàm nào khác. Ta che (shadow) biến salutation gốc để làm cho điều đang diễn ra trở nên rõ ràng hơn.
        defer wg.Done()
        fmt.Println(salutation)
    }(salutation) // Ở đây ta truyền vào biến của lần lặp hiện tại cho closure.
}
wg.Wait()
```

- Ở đây chúng ta khai báo một tham số, giống như bất kỳ hàm nào khác. Chúng ta che (shadow) biến `salutation` gốc để làm cho điều đang diễn ra trở nên rõ ràng hơn.
- Ở đây chúng ta truyền vào biến của lần lặp hiện tại cho closure. Một bản sao của struct `string` được tạo ra, qua đó đảm bảo rằng khi goroutine được chạy, chúng ta tham chiếu tới đúng `string` cần dùng.

Và như chúng ta thấy, chúng ta nhận được kết quả đúng:

```
good day
hello
greetings
```

Ví dụ này hành xử đúng như chúng ta mong đợi, và chỉ dài dòng hơn một chút. Bởi vì các goroutine thao tác bên trong cùng một không gian địa chỉ (address space) với nhau, và đơn giản chỉ chứa (host) các hàm, việc tận dụng goroutine là một sự mở rộng tự nhiên của việc viết code không-concurrent (nonconcurrent). Trình biên dịch (compiler) của Go xử lý rất gọn gàng việc ghim (pinning) các biến trong bộ nhớ sao cho các goroutine không vô tình truy cập vào vùng nhớ đã được giải phóng (freed memory), điều này cho phép các lập trình viên tập trung vào không gian bài toán của mình thay vì vào việc quản lý bộ nhớ; tuy nhiên, đó không phải là một tấm séc khống (blank check).

---

¹ Những bạn đã quen thuộc với C có thể đang cân nhắc việc rút ra một phép so sánh giữa mô hình này và hàm `fork`. Mô hình fork-join là một mô hình logic về cách thực hiện tính concurrency. Nó quả thật có mô tả một chương trình C gọi `fork` rồi sau đó `wait`, nhưng chỉ ở mức logic mà thôi. Mô hình fork-join không nói gì về cách bộ nhớ được quản lý.


Vì nhiều goroutine có thể thao tác trên cùng một không gian địa chỉ (address space), nên ta vẫn phải quan tâm đến vấn đề synchronization (đồng bộ hóa). Như đã thảo luận, ta có thể chọn synchronize (đồng bộ hóa) việc truy cập tới vùng bộ nhớ dùng chung mà các goroutine truy cập, hoặc ta có thể dùng các CSP primitive (nguyên thủy CSP) để chia sẻ bộ nhớ bằng cách giao tiếp (share memory by communication). Ta sẽ thảo luận các kỹ thuật này ở phần sau của chương, trong "Channels" (trang 64) và "The sync Package" (trang 47).

Một lợi ích nữa của goroutine là chúng cực kỳ nhẹ (lightweight). Dưới đây là một đoạn trích từ Go FAQ:

> Một goroutine mới được tạo ra sẽ được cấp vài kilobyte, lượng đó gần như luôn là đủ. Khi không đủ, run-time sẽ tự động tăng (và thu nhỏ) bộ nhớ dùng để lưu trữ stack, cho phép rất nhiều goroutine cùng tồn tại trong một lượng bộ nhớ khiêm tốn. Chi phí (overhead) cho CPU trung bình khoảng ba chỉ thị (instruction) rẻ tiền cho mỗi lần gọi hàm. Việc tạo hàng trăm nghìn goroutine trong cùng một không gian địa chỉ là hoàn toàn khả thi. Nếu goroutine chỉ đơn thuần là thread, thì tài nguyên hệ thống sẽ cạn kiệt ở một con số nhỏ hơn nhiều.

Vài kilobyte cho mỗi goroutine; con số đó chẳng tệ chút nào! Hãy thử tự mình kiểm chứng điều đó. Nhưng trước khi làm vậy, ta phải đề cập đến một điều thú vị về goroutine: garbage collector (bộ thu gom rác) không làm gì để thu gom những goroutine đã bị bỏ rơi (abandoned) theo cách nào đó. Nếu tôi viết như sau:

```go
go func() {
    // <thao tác sẽ block mãi mãi>
}()
// Làm việc (Do work)
```

Goroutine ở đây sẽ tồn tại lởn vởn cho đến khi tiến trình (process) kết thúc. Ta sẽ thảo luận cách xử lý điều này trong Chương 4, ở phần "Preventing Goroutine Leaks" (trang 90). Ta sẽ tận dụng điều này làm lợi thế trong ví dụ tiếp theo để thực sự đo kích thước của một goroutine.

Trong ví dụ sau, ta kết hợp giữa sự thật rằng goroutine không được garbage collected (thu gom rác) với khả năng tự xem xét nội tại (introspect upon itself) của runtime, để đo lượng bộ nhớ được cấp phát trước và sau khi tạo goroutine:

```go
memConsumed := func() uint64 {
    runtime.GC()
    var s runtime.MemStats
    runtime.ReadMemStats(&s)
    return s.Sys
}

var c <-chan interface{}
var wg sync.WaitGroup
noop := func() { wg.Done(); <-c } // 1
const numGoroutines = 1e4 // 2
wg.Add(numGoroutines)
before := memConsumed() // 3
for i := numGoroutines; i > 0; i-- {
    go noop()
}
wg.Wait()
after := memConsumed() // 4
fmt.Printf("%.3fkb", float64(after-before)/numGoroutines/1000)
```

1. Ta cần một goroutine sẽ không bao giờ thoát (exit), nhờ đó ta có thể giữ một số lượng chúng trong bộ nhớ để đo lường. Đừng bận tâm tại sao ta lại làm được điều này vào lúc này; chỉ cần biết rằng goroutine này sẽ không thoát cho đến khi tiến trình kết thúc.
2. Ở đây ta định nghĩa số lượng goroutine cần tạo. Ta sẽ sử dụng quy luật số lớn (law of large numbers) để tiệm cận (asymptotically approach) kích thước của một goroutine.
3. Ở đây ta đo lượng bộ nhớ tiêu thụ trước khi tạo các goroutine.
4. Và ở đây ta đo lượng bộ nhớ tiêu thụ sau khi tạo các goroutine.

Và đây là kết quả:

```
2.817kb
```

Có vẻ như tài liệu là chính xác! Đây chỉ là những goroutine rỗng không làm gì cả, nhưng nó vẫn cho ta một ý niệm về số lượng goroutine mà ta có khả năng tạo ra. Bảng 3-1 đưa ra một vài ước lượng thô về số lượng goroutine mà bạn có thể tạo ra với một CPU 64-bit mà không cần dùng đến swap space (không gian tráo đổi).

_Bảng 3-1. Phân tích số lượng goroutine thô có thể có trong một lượng bộ nhớ cho trước_

| Bộ nhớ (GB) | Số goroutine (#/100.000) | Bậc độ lớn (Order of magnitude) |
| --- | --- | --- |
| 2^0 | 3.718 | 3 |
| 2^1 | 7.436 | 3 |
| 2^2 | 14.873 | 6 |
| 2^3 | 29.746 | 6 |
| 2^4 | 59.492 | 6 |
| 2^5 | 118.983 | 6 |
| 2^6 | 237.967 | 6 |
| 2^7 | 475.934 | 6 |
| 2^8 | 951.867 | 6 |
| 2^9 | 1903.735 | 9 |

Những con số đó khá lớn! Trên laptop của tôi, tôi có 8 GB RAM, nghĩa là về lý thuyết tôi có thể khởi chạy (spin up) hàng triệu goroutine mà không cần đến swapping. Tất nhiên điều này bỏ qua những thứ khác đang chạy trên máy tính của tôi, cũng như nội dung thực tế của các goroutine, nhưng phép tính nhanh này cho thấy goroutine nhẹ đến mức nào!

Một điều có thể làm chùng đi tinh thần phấn khởi của ta là context switching (chuyển ngữ cảnh), tức là khi một thực thể đang lưu trữ (hosting) một concurrent process (tiến trình đồng thời) phải lưu trạng thái của nó để chuyển sang chạy một concurrent process khác. Nếu ta có quá nhiều concurrent process, ta có thể tiêu tốn toàn bộ thời gian CPU vào việc context switching qua lại giữa chúng mà chẳng bao giờ làm được công việc thực sự nào. Ở cấp độ OS (hệ điều hành), với thread, việc này có thể khá tốn kém. OS thread phải lưu những thứ như giá trị các register (thanh ghi), bảng tra cứu (lookup table), và bản đồ bộ nhớ (memory map) để có thể chuyển trở lại thread hiện tại một cách thành công khi đến lúc. Sau đó nó phải nạp (load) chính những thông tin đó cho thread sắp được chạy (incoming thread).

Context switching trong phần mềm thì rẻ hơn rất, rất nhiều một cách tương đối. Dưới một scheduler (bộ lập lịch) được định nghĩa bằng phần mềm (software-defined), runtime có thể chọn lọc kỹ hơn về việc cái gì được lưu lại để truy xuất, cách nó được lưu, và khi nào cần phải lưu. Hãy cùng xem hiệu năng tương đối của context switching trên laptop của tôi giữa OS thread và goroutine. Trước tiên, ta sẽ tận dụng bộ benchmarking (đo điểm chuẩn) tích hợp sẵn của Linux để đo xem mất bao lâu để gửi một thông điệp (message) giữa hai thread trên cùng một core (lõi):

```
taskset -c 0 perf bench sched pipe -T
```

Lệnh này tạo ra:

```
# Running 'sched/pipe' benchmark:
# Executed 1000000 pipe operations between two threads
Total time: 2.935 [sec]
2.935784 usecs/op
340624 ops/sec
```

Benchmark này thực ra đo thời gian cần để gửi và nhận một thông điệp trên một thread, vì vậy ta sẽ lấy kết quả đó chia cho hai. Điều đó cho ta 1.467 μs cho mỗi context switch. Con số đó có vẻ cũng không tệ lắm, nhưng hãy khoan phán xét cho đến khi ta xem xét context switch giữa các goroutine.

Ta sẽ dựng (construct) một benchmark tương tự bằng Go. Tôi đã dùng một vài thứ mà ta chưa thảo luận tới, vậy nên nếu có gì đó gây bối rối, cứ bám theo các callout (chú thích) và tập trung vào kết quả. Ví dụ sau sẽ tạo ra hai goroutine và gửi một thông điệp giữa chúng:

```go
func BenchmarkContextSwitch(b *testing.B) {
    var wg sync.WaitGroup
    begin := make(chan struct{})
    c := make(chan struct{})

    var token struct{}
    sender := func() {
        defer wg.Done()
        <-begin // 1
        for i := 0; i < b.N; i++ {
            c <- token // 2
        }
    }

    receiver := func() {
        defer wg.Done()
        <-begin // 1
        for i := 0; i < b.N; i++ {
            <-c // 3
        }
    }

    wg.Add(2)
    go sender()
    go receiver()
    b.StartTimer() // 4
    close(begin) // 5
    wg.Wait()
}
```

1. Ở đây ta chờ cho đến khi được bảo bắt đầu. Ta không muốn chi phí của việc thiết lập và khởi động từng goroutine bị tính vào phép đo context switching.
2. Ở đây ta gửi các thông điệp tới goroutine receiver (bên nhận). Một `struct{}{}` được gọi là một empty struct (struct rỗng) và không chiếm chút bộ nhớ nào; do đó, ta chỉ đang đo thời gian cần để phát tín hiệu một thông điệp.
3. Ở đây ta nhận một thông điệp nhưng không làm gì với nó.
4. Ở đây ta bắt đầu bộ đếm thời gian hiệu năng (performance timer).
5. Ở đây ta bảo hai goroutine bắt đầu.

Ta chạy benchmark, chỉ định rằng ta chỉ muốn sử dụng một CPU để nó là một bài kiểm tra tương tự với benchmark của Linux. Hãy cùng xem kết quả:

```
go test -bench=. -cpu=1 \
src/gos-concurrency-building-blocks/goroutines/fig-ctx-switch_test.go
```

```
BenchmarkContextSwitch  5000000      225 ns/op
PASS
ok      command-line-arguments  1.393s
```

225 ns cho mỗi context switch, wow! Đó là 0.225 μs, hay nhanh hơn 92% so với một OS context switch trên máy của tôi, mà nếu bạn còn nhớ thì mất 1.467 μs. Thật khó để đưa ra bất kỳ tuyên bố nào về việc bao nhiêu goroutine sẽ gây ra quá nhiều context switching, nhưng ta có thể yên tâm nói rằng cận trên (upper limit) nhiều khả năng sẽ không phải là một rào cản nào đó đối với việc sử dụng goroutine.

Sau khi đọc xong phần này, giờ bạn nên hiểu cách khởi động goroutine và đôi chút về cách chúng hoạt động. Bạn cũng nên tự tin rằng mình có thể tạo một goroutine một cách an toàn bất cứ khi nào bạn cảm thấy không gian bài toán (problem space) đáng để làm vậy. Như ta đã thảo luận trong phần "The Difference Between Concurrency and Parallelism" (trang 23), bạn càng tạo ra nhiều goroutine, và nếu không gian bài toán của bạn không bị giới hạn vào một phân đoạn đồng thời (concurrent segment) duy nhất theo định luật Amdahl (Amdahl's law), thì chương trình của bạn sẽ càng mở rộng quy mô (scale) tốt hơn với nhiều processor (bộ xử lý). Việc tạo goroutine rất rẻ, và vì vậy bạn chỉ nên bàn đến chi phí của chúng nếu bạn đã chứng minh được rằng chúng là nguyên nhân gốc rễ (root cause) của một vấn đề hiệu năng.


## The sync Package (Gói sync)

Gói sync chứa các concurrency primitive (nguyên thủy đồng thời) hữu ích nhất cho việc đồng bộ truy cập bộ nhớ ở mức thấp (low-level memory access synchronization). Nếu bạn đã từng làm việc với các ngôn ngữ chủ yếu xử lý concurrency thông qua memory access synchronization (đồng bộ truy cập bộ nhớ), thì những kiểu này có lẽ đã quen thuộc với bạn. Sự khác biệt giữa các ngôn ngữ đó và Go là Go đã xây dựng một tập hợp concurrency primitive mới nằm trên các memory access synchronization primitive (nguyên thủy đồng bộ truy cập bộ nhớ) để cung cấp cho bạn một tập hợp công cụ mở rộng hơn để làm việc. Như chúng ta đã thảo luận trong mục "Go's Philosophy on Concurrency" ở trang 31, những thao tác này có chỗ dùng của chúng — chủ yếu trong những phạm vi nhỏ như một struct. Việc quyết định khi nào memory access synchronization là phù hợp sẽ tùy thuộc vào bạn. Như đã nói, hãy bắt đầu xem xét các primitive khác nhau mà gói sync cung cấp.

### WaitGroup

WaitGroup là một cách tuyệt vời để chờ một tập hợp các thao tác đồng thời (concurrent operation) hoàn thành khi mà bạn hoặc là không quan tâm đến kết quả của thao tác đồng thời, hoặc là bạn có cách khác để thu thập kết quả của chúng. Nếu cả hai điều kiện đó đều không đúng, tôi khuyên bạn nên dùng channel và một câu lệnh select thay thế. WaitGroup hữu ích đến mức tôi giới thiệu nó trước tiên để có thể dùng nó trong các mục tiếp theo. Đây là một ví dụ cơ bản về việc dùng một WaitGroup để chờ các goroutine hoàn thành:

```go
var wg sync.WaitGroup

wg.Add(1) // ①
go func() {
	defer wg.Done() // ②
	fmt.Println("1st goroutine sleeping...")
	time.Sleep(1)
}()

wg.Add(1) // ①
go func() {
	defer wg.Done() // ②
	fmt.Println("2nd goroutine sleeping...")
	time.Sleep(2)
}()

wg.Wait() // ③
fmt.Println("All goroutines complete.")
```

① Ở đây chúng ta gọi Add với đối số là 1 để báo hiệu rằng một goroutine đang bắt đầu.

② Ở đây chúng ta gọi Done bằng cách dùng từ khóa defer để đảm bảo rằng trước khi thoát khỏi closure của goroutine, chúng ta báo cho WaitGroup biết rằng chúng ta đã thoát.

③ Ở đây chúng ta gọi Wait, lệnh này sẽ block (chặn) main goroutine cho đến khi tất cả các goroutine đã báo hiệu rằng chúng đã thoát.

Đoạn này tạo ra:

```
2nd goroutine sleeping...
1st goroutine sleeping...
All goroutines complete.
```

Bạn có thể hình dung một WaitGroup giống như một bộ đếm an toàn với truy cập đồng thời (concurrent-safe counter): các lời gọi Add tăng bộ đếm lên theo số nguyên được truyền vào, còn các lời gọi Done giảm bộ đếm đi một. Các lời gọi Wait block cho đến khi bộ đếm bằng không.

Hãy để ý rằng các lời gọi Add được thực hiện bên ngoài các goroutine mà chúng đang giúp theo dõi. Nếu chúng ta không làm như vậy, chúng ta sẽ tạo ra một race condition (tình trạng tranh đua), bởi vì hãy nhớ lại từ mục "Goroutines" ở trang 37 rằng chúng ta không có gì đảm bảo về thời điểm các goroutine sẽ được lập lịch (scheduled); chúng ta có thể đạt tới lời gọi Wait trước khi bất kỳ goroutine nào bắt đầu. Nếu các lời gọi Add được đặt bên trong các closure của goroutine, thì lời gọi Wait có thể đã trả về mà không hề block, bởi vì các lời gọi Add sẽ chưa diễn ra.

Theo thông lệ, người ta ghép các lời gọi Add càng sát càng tốt với các goroutine mà chúng đang giúp theo dõi, nhưng đôi khi bạn sẽ thấy Add được gọi để theo dõi một nhóm goroutine cùng một lúc. Tôi thường làm điều này trước các vòng lặp for như thế này:

```go
hello := func(wg *sync.WaitGroup, id int) {
	defer wg.Done()
	fmt.Printf("Hello from %v!\n", id)
}

const numGreeters = 5
var wg sync.WaitGroup
wg.Add(numGreeters)
for i := 0; i < numGreeters; i++ {
	go hello(&wg, i+1)
}
wg.Wait()
```

Đoạn này tạo ra:

```
Hello from 5!
Hello from 4!
Hello from 3!
Hello from 2!
Hello from 1!
```


### Mutex and RWMutex

Nếu bạn đã quen thuộc với những ngôn ngữ xử lý concurrency (tính đồng thời) thông qua memory access synchronization (đồng bộ hóa việc truy cập bộ nhớ), thì hầu như chắc chắn bạn sẽ nhận ra Mutex ngay lập tức. Còn nếu bạn không nằm trong nhóm đó, đừng lo lắng, Mutex rất dễ hiểu.

Mutex là viết tắt của "mutual exclusion" (loại trừ lẫn nhau) và là một cách để bảo vệ các critical section (vùng tới hạn) trong chương trình của bạn. Nếu bạn còn nhớ ở Chương 1, một critical section là một vùng trong chương trình của bạn đòi hỏi quyền truy cập độc quyền (exclusive access) vào một tài nguyên dùng chung (shared resource). Một Mutex cung cấp một cách an toàn với concurrency (concurrent-safe) để biểu đạt quyền truy cập độc quyền vào các tài nguyên dùng chung này. Mượn một "Goism" (cách nói đặc trưng của Go), trong khi các channel chia sẻ bộ nhớ bằng cách giao tiếp (communicating), thì một Mutex chia sẻ bộ nhớ bằng cách tạo ra một quy ước (convention) mà các lập trình viên phải tuân theo để đồng bộ hóa việc truy cập bộ nhớ. Bạn chịu trách nhiệm điều phối việc truy cập vào bộ nhớ này bằng cách bảo vệ việc truy cập nó bằng một mutex. Dưới đây là một ví dụ đơn giản về hai goroutine đang cố gắng tăng (increment) và giảm (decrement) một giá trị chung; chúng dùng một Mutex để đồng bộ hóa việc truy cập:

```go
var count int
var lock sync.Mutex

increment := func() {
	lock.Lock()             // ①
	defer lock.Unlock()     // ②
	count++
	fmt.Printf("Incrementing: %d\n", count)
}

decrement := func() {
	lock.Lock()             // ①
	defer lock.Unlock()     // ②
	count--
	fmt.Printf("Decrementing: %d\n", count)
}

// Increment
var arithmetic sync.WaitGroup
for i := 0; i <= 5; i++ {
	arithmetic.Add(1)
	go func() {
		defer arithmetic.Done()
		increment()
	}()
}

// Decrement
for i := 0; i <= 5; i++ {
	arithmetic.Add(1)
	go func() {
		defer arithmetic.Done()
		decrement()
	}()
}

arithmetic.Wait()
fmt.Println("Arithmetic complete.")
```

① Ở đây chúng ta yêu cầu quyền sử dụng độc quyền critical section — trong trường hợp này là biến `count` — được bảo vệ bởi một Mutex, `lock`.

② Ở đây chúng ta báo hiệu rằng chúng ta đã hoàn tất với critical section mà `lock` đang bảo vệ.

Đoạn này tạo ra kết quả:

```
Decrementing: -1
Incrementing: 0
Decrementing: -1
Incrementing: 0
Decrementing: -1
Decrementing: -2
Decrementing: -3
Incrementing: -2
Decrementing: -3
Incrementing: -2
Incrementing: -1
Incrementing: 0
Arithmetic complete.
```

Bạn sẽ để ý rằng chúng ta luôn gọi `Unlock` bên trong một câu lệnh `defer`. Đây là một idiom (lối viết quen thuộc) rất phổ biến khi sử dụng một Mutex nhằm đảm bảo lời gọi luôn luôn xảy ra, ngay cả khi đang panic (hoảng loạn/lỗi nghiêm trọng). Nếu không làm vậy thì rất có thể chương trình của bạn sẽ rơi vào deadlock (bế tắc).

Các critical section được đặt tên như vậy bởi vì chúng phản ánh một nút thắt cổ chai (bottleneck) trong chương trình của bạn. Việc vào và ra một critical section có phần tốn kém, và vì thế nhìn chung mọi người cố gắng giảm thiểu thời gian dành trong các critical section.

Một chiến lược để làm điều đó là giảm tiết diện (cross-section) của critical section. Có thể có bộ nhớ cần được chia sẻ giữa nhiều tiến trình đồng thời (concurrent process), nhưng có lẽ không phải tất cả các tiến trình này đều đọc và ghi vào bộ nhớ đó. Nếu đúng là như vậy, bạn có thể tận dụng một loại mutex khác: `sync.RWMutex`.

`sync.RWMutex` về mặt khái niệm thì cũng giống như một Mutex: nó bảo vệ việc truy cập bộ nhớ; tuy nhiên, RWMutex cho bạn nhiều quyền kiểm soát hơn một chút đối với bộ nhớ. Bạn có thể yêu cầu một lock để đọc (read), trong trường hợp đó bạn sẽ được cấp quyền truy cập trừ khi lock đang được giữ để ghi (writing). Điều này có nghĩa là một số lượng tùy ý các reader (bên đọc) có thể giữ một reader lock miễn là không có gì khác đang giữ một writer lock. Dưới đây là một ví dụ minh họa một producer (bên sản xuất) ít hoạt động hơn so với nhiều consumer (bên tiêu thụ) mà đoạn code tạo ra:

```go
producer := func(wg *sync.WaitGroup, l sync.Locker) {  // ①
	defer wg.Done()
	for i := 5; i > 0; i-- {
		l.Lock()
		l.Unlock()
		time.Sleep(1)                                   // ②
	}
}

observer := func(wg *sync.WaitGroup, l sync.Locker) {
	defer wg.Done()
	l.Lock()
	defer l.Unlock()
}

test := func(count int, mutex, rwMutex sync.Locker) time.Duration {
	var wg sync.WaitGroup
	wg.Add(count + 1)
	beginTestTime := time.Now()
	go producer(&wg, mutex)
	for i := count; i > 0; i-- {
		go observer(&wg, rwMutex)
	}

	wg.Wait()
	return time.Since(beginTestTime)
}

tw := tabwriter.NewWriter(os.Stdout, 0, 1, 2, ' ', 0)
defer tw.Flush()

var m sync.RWMutex
fmt.Fprintf(tw, "Readers\tRWMutext\tMutex\n")
for i := 0; i < 20; i++ {
	count := int(math.Pow(2, float64(i)))
	fmt.Fprintf(
		tw,
		"%d\t%v\t%v\n",
		count,
		test(count, &m, m.RLocker()),
		test(count, &m, &m),
	)
}
```

① Tham số thứ hai của hàm `producer` có kiểu `sync.Locker`. Interface này có hai phương thức, `Lock` và `Unlock`, mà cả kiểu Mutex lẫn RWMutex đều thỏa mãn.

② Ở đây chúng ta cho `producer` ngủ (sleep) một giây để khiến nó ít hoạt động hơn so với các goroutine `observer`.

Đoạn này tạo ra kết quả:

```
Readers  RWMutext     Mutex
1        38.343µs     15.854µs
2        21.86µs      13.2µs
4        31.01µs      31.358µs
8        63.835µs     24.584µs
16       52.451µs     78.153µs
32       75.569µs     69.492µs
64       141.708µs    163.43µs
128      176.35µs     157.143µs
256      234.808µs    237.182µs
512      262.186µs    434.625µs
1024     459.349µs    850.601µs
2048     840.753µs    1.663279ms
4096     1.683672ms   2.42148ms
8192     2.167814ms   4.13665ms
16384    4.973842ms   8.197173ms
32768    9.236067ms   16.247469ms
65536    16.767161ms  30.948295ms
131072   71.457282ms  62.203475ms
262144   158.76261ms  119.634601ms
524288   303.865661ms 231.072729ms
```

Bạn có thể thấy đối với ví dụ cụ thể này, việc giảm tiết diện (cross-section) của critical section thực ra chỉ bắt đầu mang lại lợi ích vào khoảng 2^13 reader. Điều này sẽ thay đổi tùy thuộc vào việc critical section của bạn đang làm gì, nhưng thường thì người ta khuyên nên dùng RWMutex thay vì Mutex khi điều đó hợp lý về mặt logic.


### Cond

Phần comment (chú thích) cho kiểu Cond thực sự đã mô tả rất tốt mục đích của nó:

> ...một điểm hẹn (rendezvous point) cho các goroutine đang chờ đợi hoặc thông báo về sự xảy ra của một sự kiện.

Trong định nghĩa đó, một "sự kiện" (event) là một tín hiệu (signal) tùy ý bất kỳ giữa hai hay nhiều goroutine, tín hiệu này không mang theo thông tin gì khác ngoài chính sự thật rằng nó đã xảy ra. Rất thường xuyên bạn sẽ muốn chờ một trong những tín hiệu này trước khi tiếp tục thực thi trên một goroutine. Nếu chúng ta thử xem cách làm điều này mà không có kiểu Cond, thì một cách tiếp cận ngây thơ (naive) là dùng một vòng lặp vô hạn (infinite loop):

```go
for conditionTrue() == false {
}
```

Tuy nhiên cách này sẽ ngốn toàn bộ chu kỳ (cycle) của một core. Để khắc phục điều đó, chúng ta có thể đưa vào một lệnh `time.Sleep`:

```go
for conditionTrue() == false {
    time.Sleep(1*time.Millisecond)
}
```

Cách này tốt hơn, nhưng nó vẫn còn kém hiệu quả, và bạn phải tự tìm ra nên ngủ (sleep) trong bao lâu: ngủ quá lâu thì bạn đang làm giảm hiệu năng (performance) một cách giả tạo; ngủ quá ngắn thì bạn đang tiêu tốn quá nhiều thời gian CPU một cách không cần thiết. Sẽ tốt hơn nếu có một cách nào đó để một goroutine có thể ngủ một cách hiệu quả cho đến khi nó được phát tín hiệu (signal) để thức dậy và kiểm tra điều kiện (condition) của nó. Đây chính xác là điều mà kiểu Cond làm cho chúng ta. Dùng một Cond, chúng ta có thể viết lại các ví dụ trước như sau:

```go
c := sync.NewCond(&sync.Mutex{})
c.L.Lock()
for conditionTrue() == false {
    c.Wait()
}
c.L.Unlock()
```

- Ở đây chúng ta khởi tạo (instantiate) một Cond mới. Hàm NewCond nhận vào một kiểu thỏa mãn interface sync.Locker. Đây chính là điều cho phép kiểu Cond hỗ trợ việc phối hợp (coordination) với các goroutine khác một cách an toàn trong môi trường concurrent (concurrent-safe).
- Ở đây chúng ta khóa (lock) Locker cho condition này. Điều này là cần thiết bởi vì lời gọi tới Wait sẽ tự động gọi Unlock trên Locker khi nó được vào (entered).
- Ở đây chúng ta chờ để được thông báo rằng condition đã xảy ra. Đây là một lời gọi blocking (chặn) và goroutine sẽ bị tạm dừng (suspended).
- Ở đây chúng ta mở khóa (unlock) Locker cho condition này. Điều này là cần thiết bởi vì khi lời gọi Wait thoát ra, nó sẽ gọi Lock trên Locker của condition.

Cách tiếp cận này hiệu quả hơn nhiều. Lưu ý rằng lời gọi tới Wait không chỉ đơn thuần là blocking, nó còn tạm dừng (suspend) goroutine hiện tại, cho phép các goroutine khác chạy trên OS thread. Một vài điều khác cũng xảy ra khi bạn gọi Wait: khi vào Wait, Unlock được gọi trên Locker của biến Cond, và khi thoát khỏi Wait, Lock được gọi trên Locker của biến Cond. Theo ý kiến của tôi, điều này phải mất một chút thời gian mới quen được; về bản chất nó là một tác dụng phụ (side effect) ẩn của phương thức. Trông như thể chúng ta đang giữ lock này suốt toàn bộ thời gian trong khi chờ condition xảy ra, nhưng thực ra không phải vậy. Khi bạn rà soát code (scanning code), bạn sẽ phải để mắt đến pattern (khuôn mẫu) này.

Hãy mở rộng ví dụ này và cho thấy cả hai phía của phương trình: một goroutine đang chờ một tín hiệu, và một goroutine đang gửi các tín hiệu. Giả sử chúng ta có một hàng đợi (queue) với độ dài cố định là 2, và 10 phần tử mà chúng ta muốn đẩy (push) vào hàng đợi. Chúng ta muốn đưa các phần tử vào hàng đợi (enqueue) ngay khi có chỗ trống, vì vậy chúng ta muốn được thông báo ngay khi có chỗ trống trong hàng đợi. Hãy thử dùng một Cond để quản lý việc phối hợp này:

```go
c := sync.NewCond(&sync.Mutex{})
queue := make([]interface{}, 0, 10)

removeFromQueue := func(delay time.Duration) {
    time.Sleep(delay)
    c.L.Lock()
    queue = queue[1:]
    fmt.Println("Removed from queue")
    c.L.Unlock()
    c.Signal()
}

for i := 0; i < 10; i++ {
    c.L.Lock()
    for len(queue) == 2 {
        c.Wait()
    }
    fmt.Println("Adding to queue")
    queue = append(queue, struct{}{})
    go removeFromQueue(1 * time.Second)
    c.L.Unlock()
}
```

- Đầu tiên, chúng ta tạo condition của mình bằng cách dùng một sync.Mutex chuẩn làm Locker.
- Tiếp theo, chúng ta tạo một slice với độ dài bằng không. Vì chúng ta biết rằng cuối cùng sẽ thêm vào 10 phần tử, nên chúng ta khởi tạo nó với capacity (sức chứa) bằng 10.
- Chúng ta vào critical section (vùng tới hạn) của condition bằng cách gọi Lock trên Locker của condition.
- Ở đây chúng ta kiểm tra độ dài của hàng đợi trong một vòng lặp. Điều này quan trọng bởi vì một tín hiệu (signal) trên condition không nhất thiết có nghĩa là điều bạn đang chờ đợi đã xảy ra — mà chỉ có nghĩa là một điều gì đó đã xảy ra.
- Chúng ta gọi Wait, lệnh này sẽ tạm dừng goroutine main (goroutine chính) cho đến khi một tín hiệu trên condition được gửi đi.
- Ở đây chúng ta tạo một goroutine mới, goroutine này sẽ lấy một phần tử ra khỏi hàng đợi (dequeue) sau một giây.
- Ở đây chúng ta thoát ra khỏi critical section của condition vì chúng ta đã đưa thành công một phần tử vào hàng đợi.
- Chúng ta một lần nữa vào critical section của condition để có thể sửa đổi dữ liệu liên quan đến condition.
- Ở đây chúng ta mô phỏng việc lấy một phần tử ra khỏi hàng đợi (dequeuing) bằng cách gán lại phần đầu (head) của slice thành phần tử thứ hai.
- Ở đây chúng ta thoát ra khỏi critical section của condition vì chúng ta đã lấy thành công một phần tử ra khỏi hàng đợi.
- Ở đây chúng ta báo cho một goroutine đang chờ trên condition biết rằng một điều gì đó đã xảy ra.

Đoạn này tạo ra kết quả:

```
Adding to queue
Adding to queue
Removed from queue
Adding to queue
Removed from queue
Adding to queue
Removed from queue
Adding to queue
Removed from queue
Adding to queue
Removed from queue
Adding to queue
Removed from queue
Adding to queue
Removed from queue
Adding to queue
Removed from queue
Adding to queue
```

Như bạn có thể thấy, chương trình đã thêm thành công cả 10 phần tử vào hàng đợi (và thoát ra trước khi nó có cơ hội lấy hai phần tử cuối cùng ra khỏi hàng đợi). Nó cũng luôn luôn chờ cho đến khi có ít nhất một phần tử được lấy ra khỏi hàng đợi trước khi đưa một phần tử khác vào.

Trong ví dụ này chúng ta cũng có một phương thức mới, Signal. Đây là một trong hai phương thức mà kiểu Cond cung cấp để thông báo cho các goroutine đang bị chặn (blocked) trên một lời gọi Wait rằng condition đã được kích hoạt (triggered). Phương thức còn lại là một phương thức tên là Broadcast. Bên trong, runtime duy trì một danh sách FIFO (vào trước ra trước) các goroutine đang chờ được phát tín hiệu; Signal tìm goroutine đã chờ lâu nhất và thông báo cho goroutine đó, trong khi Broadcast gửi một tín hiệu tới tất cả các goroutine đang chờ. Broadcast được cho là phương thức thú vị hơn trong hai phương thức vì nó cung cấp một cách để giao tiếp với nhiều goroutine cùng một lúc. Chúng ta có thể tái tạo (reproduce) Signal một cách dễ dàng bằng channel (như chúng ta sẽ thấy trong mục "Channels" ở trang 64), nhưng việc tái tạo hành vi của các lời gọi Broadcast lặp đi lặp lại sẽ khó khăn hơn. Thêm vào đó, kiểu Cond có hiệu năng cao hơn nhiều so với việc dùng channel.

Để cảm nhận việc dùng Broadcast như thế nào, hãy tưởng tượng chúng ta đang tạo một ứng dụng GUI có một nút bấm (button) trên đó. Chúng ta muốn đăng ký (register) một số lượng tùy ý các hàm sẽ chạy khi nút đó được nhấp (clicked). Một Cond là hoàn hảo cho việc này bởi vì chúng ta có thể dùng phương thức Broadcast của nó để thông báo cho tất cả các handler (bộ xử lý) đã được đăng ký. Hãy xem điều đó trông như thế nào:

```go
type Button struct {
    Clicked *sync.Cond
}
button := Button{Clicked: sync.NewCond(&sync.Mutex{})}

subscribe := func(c *sync.Cond, fn func()) {
    var goroutineRunning sync.WaitGroup
    goroutineRunning.Add(1)
    go func() {
        goroutineRunning.Done()
        c.L.Lock()
        defer c.L.Unlock()
        c.Wait()
        fn()
    }()
    goroutineRunning.Wait()
}

var clickRegistered sync.WaitGroup
clickRegistered.Add(3)
subscribe(button.Clicked, func() {
    fmt.Println("Maximizing window.")
    clickRegistered.Done()
})
subscribe(button.Clicked, func() {
    fmt.Println("Displaying annoying dialog box!")
    clickRegistered.Done()
})
subscribe(button.Clicked, func() {
    fmt.Println("Mouse clicked.")
    clickRegistered.Done()
})

button.Clicked.Broadcast()

clickRegistered.Wait()
```

- Chúng ta định nghĩa một kiểu Button chứa một condition, Clicked.
- Ở đây chúng ta định nghĩa một hàm tiện ích (convenience function) cho phép chúng ta đăng ký các hàm để xử lý các tín hiệu từ một condition. Mỗi handler được chạy trên goroutine riêng của nó, và subscribe sẽ không thoát ra cho đến khi goroutine đó được xác nhận là đang chạy.
- Ở đây chúng ta đặt một handler cho thời điểm khi nút chuột được nhả ra (raised). Đến lượt nó, handler này gọi Broadcast trên Cond Clicked để báo cho tất cả các handler biết rằng nút chuột đã được nhấp (một cách triển khai vững chắc hơn (robust) trước tiên sẽ kiểm tra xem nút chuột đã được nhấn xuống (depressed) hay chưa).
- Ở đây chúng ta tạo một WaitGroup. Việc này chỉ được làm để đảm bảo chương trình của chúng ta không thoát ra trước khi các thao tác ghi (writes) ra stdout của chúng ta xảy ra.
- Ở đây chúng ta đăng ký một handler mô phỏng việc phóng to (maximizing) cửa sổ của nút khi nút được nhấp.
- Ở đây chúng ta đăng ký một handler mô phỏng việc hiển thị một hộp thoại (dialog box) khi chuột được nhấp.
- Tiếp theo, chúng ta mô phỏng việc một người dùng nhả nút chuột ra sau khi đã nhấp vào nút của ứng dụng.

Đoạn này tạo ra kết quả:

```
Mouse clicked.
Maximizing window.
Displaying annoying dialog box!
```

Bạn có thể thấy rằng chỉ với một lời gọi Broadcast trên Cond Clicked, cả ba handler đều được chạy. Nếu không nhờ có WaitGroup clickRegistered, chúng ta có thể gọi `button.Clicked.Broadcast()` nhiều lần, và mỗi lần cả ba handler đều sẽ được gọi. Đây là điều mà channel không thể làm một cách dễ dàng và do đó là một trong những lý do chính để dùng kiểu Cond.

Giống như hầu hết những thứ khác trong package sync, việc sử dụng Cond hoạt động tốt nhất khi được giới hạn trong một phạm vi (scope) chặt chẽ, hoặc được phơi bày ra một phạm vi rộng hơn thông qua một kiểu đóng gói (encapsulate) nó.


### Once

Bạn nghĩ đoạn code này sẽ in ra cái gì?

```go
var count int
increment := func() {
	count++
}

var once sync.Once
var increments sync.WaitGroup
increments.Add(100)
for i := 0; i < 100; i++ {
	go func() {
		defer increments.Done()
		once.Do(increment)
	}()
}
increments.Wait()
fmt.Printf("Count is %d\n", count)
```

Thật hấp dẫn khi nói rằng kết quả sẽ là `Count is 100`, nhưng tôi chắc chắn bạn đã để ý thấy biến `sync.Once`, và rằng bằng cách nào đó chúng ta đang gói (wrap) lời gọi `increment` bên trong phương thức `Do` của `once`. Trên thực tế, đoạn code này sẽ in ra như sau:

```
Count is 1
```

Đúng như tên gọi của nó, `sync.Once` là một kiểu (type) sử dụng một số sync primitive (nguyên thủy đồng bộ hóa) ở bên trong để bảo đảm rằng chỉ có một lời gọi `Do` từng gọi hàm được truyền vào—kể cả trên những goroutine khác nhau. Điều này thực sự xảy ra là bởi vì chúng ta gói lời gọi `increment` trong phương thức `Do` của một `sync.Once`.

Có vẻ như khả năng gọi một hàm đúng một lần duy nhất là một thứ kỳ lạ để đóng gói (encapsulate) và đưa vào gói chuẩn (standard package), nhưng hóa ra nhu cầu cho mẫu hình (pattern) này lại xuất hiện khá thường xuyên. Cho vui, hãy cùng kiểm tra thư viện chuẩn (standard library) của Go và xem chính bản thân Go sử dụng primitive này thường xuyên đến mức nào. Đây là một lệnh `grep` sẽ thực hiện việc tìm kiếm đó:

```
grep -ir sync.Once $(go env GOROOT)/src |wc -l
```

Lệnh này cho ra:

```
70
```

Có một vài điều cần lưu ý về việc sử dụng `sync.Once`. Hãy cùng xem một ví dụ khác; bạn nghĩ nó sẽ in ra cái gì?

```go
var count int
increment := func() { count++ }
decrement := func() { count-- }

var once sync.Once
once.Do(increment)
once.Do(decrement)

fmt.Printf("Count: %d\n", count)
```

Đoạn này cho ra:

```
Count: 1
```

Có gây ngạc nhiên không khi kết quả hiển thị là `1` chứ không phải `0`? Đó là bởi vì `sync.Once` chỉ đếm số lần `Do` được gọi, chứ không phải đếm xem bao nhiêu hàm khác nhau được truyền vào `Do` đã được gọi. Theo cách này, các bản sao (copy) của `sync.Once` được gắn chặt (tightly coupled) với những hàm mà chúng dự định được gọi cùng; một lần nữa chúng ta lại thấy việc sử dụng các kiểu (type) bên trong gói `sync` hoạt động tốt nhất trong một phạm vi (scope) hẹp. Tôi khuyên bạn nên chính thức hóa sự gắn kết này bằng cách gói mọi việc sử dụng `sync.Once` trong một khối từ vựng (lexical block) nhỏ: hoặc là một hàm nhỏ, hoặc bằng cách gói cả hai vào trong một kiểu (type). Còn ví dụ này thì sao? Bạn nghĩ điều gì sẽ xảy ra?

```go
var onceA, onceB sync.Once
var initB func()
initA := func() { onceB.Do(initB) } // ②
initB = func() { onceA.Do(initA) }
onceA.Do(initA) // ①
```

1. Lời gọi này không thể tiếp tục cho đến khi lời gọi tại ② trả về (return).

Chương trình này sẽ rơi vào deadlock (bế tắc) bởi vì lời gọi `Do` tại ① sẽ không tiếp tục cho đến khi lời gọi `Do` tại ② thoát (exit)—một ví dụ kinh điển của deadlock. Đối với một số người, điều này có thể hơi phản trực giác, vì trông có vẻ như chúng ta đang sử dụng `sync.Once` đúng mục đích để bảo vệ chống lại việc khởi tạo (initialization) nhiều lần, nhưng điều duy nhất mà `sync.Once` bảo đảm là các hàm của bạn chỉ được gọi một lần. Đôi khi điều này được thực hiện bằng cách làm cho chương trình của bạn rơi vào deadlock và phơi bày khiếm khuyết trong logic của bạn—trong trường hợp này là một tham chiếu vòng (circular reference).


### Pool

Pool là một hiện thực an toàn với concurrency (concurrent-safe) của mẫu thiết kế object pool (bể chứa đối tượng). Phần giải thích đầy đủ về mẫu thiết kế object pool tốt nhất nên để dành cho các tài liệu chuyên về mẫu thiết kế[^2]; tuy nhiên, vì Pool nằm trong package `sync`, chúng ta sẽ bàn ngắn gọn lý do tại sao bạn có thể quan tâm đến việc sử dụng nó.

Ở mức độ tổng quát, mẫu pool là một cách để tạo ra và làm cho sẵn sàng một số lượng cố định, hay một bể (pool), các thứ để dùng. Nó thường được dùng để hạn chế việc tạo ra những thứ tốn kém (ví dụ: các kết nối cơ sở dữ liệu — database connections) sao cho chỉ có một số lượng cố định trong số chúng được tạo ra, nhưng một số lượng thao tác không xác định vẫn có thể yêu cầu quyền truy cập vào những thứ đó. Trong trường hợp `sync.Pool` của Go, kiểu dữ liệu này có thể được sử dụng một cách an toàn bởi nhiều goroutine.

Giao diện chính của Pool là phương thức `Get` của nó. Khi được gọi, `Get` sẽ trước tiên kiểm tra xem có instance (thể hiện) nào sẵn có trong pool để trả về cho bên gọi (caller) hay không, và nếu không có, gọi biến thành viên `New` của nó để tạo một instance mới. Khi xong việc, các bên gọi gọi `Put` để đặt instance mà chúng đang làm việc cùng trở lại vào pool để các tiến trình khác sử dụng. Sau đây là một ví dụ đơn giản để minh họa:

```go
myPool := &sync.Pool{
    New: func() interface{} {
        fmt.Println("Creating new instance.")
        return struct{}{}
    },
}

myPool.Get()             // 1
instance := myPool.Get() // 1
myPool.Put(instance)     // 2
myPool.Get()             // 3
```

1. Ở đây chúng ta gọi `Get` trên pool. Các lệnh gọi này sẽ kích hoạt hàm `New` được định nghĩa trên pool vì các instance chưa được khởi tạo.
2. Ở đây chúng ta đặt một instance đã lấy ra trước đó trở lại vào pool. Điều này làm tăng số lượng instance sẵn có lên thành một.
3. Khi lệnh gọi này được thực thi, chúng ta sẽ tái sử dụng instance đã được cấp phát trước đó và đặt nó trở lại vào pool. Hàm `New` sẽ không được gọi.

Như chúng ta có thể thấy, chúng ta chỉ thấy hai lần gọi đến hàm `New`:

```
Creating new instance.
Creating new instance.
```

Vậy tại sao lại dùng pool mà không chỉ đơn giản là khởi tạo các đối tượng khi cần? Go có một garbage collector (bộ thu gom rác), nên các đối tượng được khởi tạo sẽ tự động được dọn dẹp. Vậy ý nghĩa là gì? Hãy xem xét ví dụ này:

```go
var numCalcsCreated int
calcPool := &sync.Pool{
    New: func() interface{} {
        numCalcsCreated += 1
        mem := make([]byte, 1024)
        return &mem // 1
    },
}

// Seed the pool with 4KB
calcPool.Put(calcPool.New())
calcPool.Put(calcPool.New())
calcPool.Put(calcPool.New())
calcPool.Put(calcPool.New())

const numWorkers = 1024 * 1024
var wg sync.WaitGroup
wg.Add(numWorkers)
for i := numWorkers; i > 0; i-- {
    go func() {
        defer wg.Done()

        mem := calcPool.Get().(*[]byte) // 2
        defer calcPool.Put(mem)

        // Assume something interesting, but quick is being done with
        // this memory.
    }()
}

wg.Wait()
fmt.Printf("%d calculators were created.", numCalcsCreated)
```

1. Lưu ý rằng chúng ta đang lưu trữ địa chỉ của slice các byte.
2. Và ở đây chúng ta đang khẳng định (assert) kiểu là một con trỏ tới một slice các byte.

Điều này tạo ra:

```
8 calculators were created.
```

Tuy nhiên, nếu tôi chạy ví dụ này mà không dùng `sync.Pool`, mặc dù kết quả là không xác định (nondeterministic), thì trong trường hợp xấu nhất tôi có thể đã đang cố gắng cấp phát một gigabyte bộ nhớ, nhưng như bạn thấy từ kết quả đầu ra, tôi chỉ đã cấp phát 4 KB.

Một tình huống phổ biến khác mà Pool hữu ích là để làm nóng (warming) một cache gồm các đối tượng được cấp phát sẵn (preallocated) cho những thao tác phải chạy nhanh nhất có thể. Trong trường hợp này, thay vì cố gắng bảo vệ bộ nhớ của máy chủ (host machine) bằng cách hạn chế số lượng đối tượng được tạo ra, chúng ta đang cố gắng bảo vệ thời gian của những bên tiêu thụ (consumers) bằng cách dồn-lên-trước (front-loading) khoảng thời gian cần thiết để lấy được một tham chiếu (reference) đến một đối tượng khác. Điều này rất phổ biến khi viết các network server có thông lượng cao (high-throughput) cố gắng phản hồi các yêu cầu (requests) nhanh nhất có thể. Hãy cùng xem một kịch bản như vậy.

Trước tiên, hãy tạo một hàm mô phỏng việc tạo một kết nối đến một dịch vụ. Chúng ta sẽ làm cho kết nối này mất nhiều thời gian:

```go
func connectToService() interface{} {
    time.Sleep(1 * time.Second)
    return struct{}{}
}
```

Tiếp theo, hãy xem một network service sẽ có hiệu năng (performant) ra sao nếu với mỗi yêu cầu chúng ta đều khởi động một kết nối mới đến dịch vụ. Chúng ta sẽ viết một network handler (bộ xử lý mạng) mở một kết nối đến một dịch vụ khác cho mỗi kết nối mà network handler chấp nhận. Để việc đo điểm chuẩn (benchmarking) được đơn giản, chúng ta sẽ chỉ cho phép một kết nối tại một thời điểm:

```go
func startNetworkDaemon() *sync.WaitGroup {
    var wg sync.WaitGroup
    wg.Add(1)
    go func() {
        server, err := net.Listen("tcp", "localhost:8080")
        if err != nil {
            log.Fatalf("cannot listen: %v", err)
        }
        defer server.Close()

        wg.Done()

        for {
            conn, err := server.Accept()
            if err != nil {
                log.Printf("cannot accept connection: %v", err)
                continue
            }
            connectToService()
            fmt.Fprintln(conn, "")
            conn.Close()
        }
    }()
    return &wg
}
```

Bây giờ hãy đo điểm chuẩn (benchmark) cho nó:

```go
func init() {
    daemonStarted := startNetworkDaemon()
    daemonStarted.Wait()
}

func BenchmarkNetworkRequest(b *testing.B) {
    for i := 0; i < b.N; i++ {
        conn, err := net.Dial("tcp", "localhost:8080")
        if err != nil {
            b.Fatalf("cannot dial host: %v", err)
        }
        if _, err := ioutil.ReadAll(conn); err != nil {
            b.Fatalf("cannot read: %v", err)
        }
        conn.Close()
    }
}
```

```
cd src/gos-concurrency-building-blocks/the-sync-package/pool/ && \
go test -benchtime=10s -bench=.
```

Điều này tạo ra:

```
BenchmarkNetworkRequest-8          10        1000385643 ns/op
PASS
ok      command-line-arguments    11.008s
```

Có vẻ như đại khái khoảng 1E9 ns/op. Điều này có vẻ hợp lý xét về mặt hiệu năng, nhưng hãy xem liệu chúng ta có thể cải thiện nó bằng cách dùng một `sync.Pool` để chứa các kết nối đến dịch vụ giả định (fictitious) của chúng ta hay không:

```go
func warmServiceConnCache() *sync.Pool {
    p := &sync.Pool{
        New: connectToService,
    }
    for i := 0; i < 10; i++ {
        p.Put(p.New())
    }
    return p
}

func startNetworkDaemon() *sync.WaitGroup {
    var wg sync.WaitGroup
    wg.Add(1)
    go func() {
        connPool := warmServiceConnCache()

        server, err := net.Listen("tcp", "localhost:8080")
        if err != nil {
            log.Fatalf("cannot listen: %v", err)
        }
        defer server.Close()

        wg.Done()

        for {
            conn, err := server.Accept()
            if err != nil {
                log.Printf("cannot accept connection: %v", err)
                continue
            }
            svcConn := connPool.Get()
            fmt.Fprintln(conn, "")
            connPool.Put(svcConn)
            conn.Close()
        }
    }()
    return &wg
}
```

Và nếu chúng ta đo điểm chuẩn cho nó, như sau:

```
cd src/gos-concurrency-building-blocks/the-sync-package/pool && \
go test -benchtime=10s -bench=.
```

Chúng ta nhận được:

```
BenchmarkNetworkRequest-8        5000        2904307 ns/op
PASS
ok      command-line-arguments    32.647s
```

2.9E6 ns/op: nhanh hơn ba bậc độ lớn (three orders of magnitude)! Bạn có thể thấy việc sử dụng mẫu này khi làm việc với những thứ tốn kém để tạo ra có thể cải thiện đáng kể thời gian phản hồi như thế nào.

Như chúng ta đã thấy, mẫu thiết kế object pool tốt nhất được dùng hoặc khi bạn có các tiến trình concurrent cần các đối tượng, nhưng vứt bỏ chúng rất nhanh sau khi khởi tạo, hoặc khi việc xây dựng (construction) các đối tượng này có thể tác động tiêu cực đến bộ nhớ. Tuy nhiên, có một điều cần thận trọng khi xác định liệu bạn có nên sử dụng một Pool hay không: nếu đoạn mã sử dụng Pool đòi hỏi những thứ không đồng nhất (homogenous) một cách đại khái, bạn có thể tốn nhiều thời gian hơn để chuyển đổi những gì bạn đã lấy ra từ Pool so với thời gian lẽ ra cần để chỉ khởi tạo nó ngay từ đầu. Ví dụ, nếu chương trình của bạn đòi hỏi các slice có độ dài ngẫu nhiên và biến thiên, một Pool sẽ chẳng giúp ích cho bạn được nhiều. Xác suất bạn sẽ nhận được một slice đúng độ dài bạn cần là thấp.

Vậy khi làm việc với một Pool, chỉ cần nhớ những điểm sau:

- Khi khởi tạo `sync.Pool`, hãy cho nó một biến thành viên `New` an toàn theo luồng (thread-safe) khi được gọi.
- Khi bạn nhận một instance từ `Get`, đừng đưa ra giả định nào về trạng thái (state) của đối tượng mà bạn nhận lại.
- Hãy chắc chắn gọi `Put` khi bạn xong việc với đối tượng mà bạn đã lấy ra khỏi pool. Nếu không, Pool trở nên vô dụng. Thông thường việc này được thực hiện bằng `defer`.
- Các đối tượng trong pool phải đồng nhất một cách đại khái về cấu tạo (makeup).

[^2]: Cá nhân tôi, tôi giới thiệu cuốn sách tuyệt vời của O'Reilly, *Head First Design Patterns*.


## Channels

Channel (kênh) là một trong những synchronization primitive (nguyên thủy đồng bộ hóa) của Go bắt nguồn từ CSP của Hoare. Mặc dù chúng có thể được dùng để đồng bộ hóa việc truy cập bộ nhớ, nhưng tốt nhất nên dùng chúng để truyền thông tin giữa các goroutine. Như đã thảo luận trong mục "Triết lý của Go về Concurrency" ở trang 31, channel cực kỳ hữu ích trong các chương trình ở mọi quy mô nhờ khả năng kết hợp (compose) chúng lại với nhau. Sau khi tôi giới thiệu channel trong mục này, chúng ta sẽ khám phá khả năng kết hợp đó trong mục tiếp theo, "Câu lệnh select" ở trang 78.

Giống như một dòng sông, channel đóng vai trò như một đường dẫn cho một dòng (stream) thông tin; các giá trị có thể được truyền dọc theo channel, rồi được đọc ra ở phía hạ nguồn (downstream). Vì lý do này, tôi thường kết thúc tên các biến `chan` của mình bằng từ "Stream". Khi sử dụng channel, bạn sẽ truyền một giá trị vào một biến `chan`, rồi ở một nơi nào đó khác trong chương trình đọc nó ra khỏi channel. Các bộ phận khác biệt của chương trình không cần biết về nhau, mà chỉ cần một tham chiếu (reference) tới cùng một vị trí trong bộ nhớ nơi channel cư trú. Điều này có thể được thực hiện bằng cách truyền các tham chiếu của channel đi khắp chương trình.

Tạo một channel rất đơn giản. Đây là một ví dụ tách việc tạo một channel ra thành phần khai báo (declaration) và phần khởi tạo (instantiation) tiếp theo để bạn có thể thấy cả hai trông như thế nào. Cũng giống như với các giá trị khác trong Go, bạn có thể tạo channel trong một bước với toán tử `:=`, nhưng bạn sẽ thường xuyên cần khai báo channel, nên việc thấy hai bước được tách riêng ra là hữu ích:

```go
var dataStream chan interface{}
dataStream = make(chan interface{})
```

- Ở đây chúng ta khai báo một channel. Chúng ta nói nó "có kiểu" `interface{}` bởi vì kiểu mà chúng ta đã khai báo là empty interface (interface rỗng).
- Ở đây chúng ta khởi tạo channel bằng cách dùng hàm dựng sẵn (built-in) `make`.

Ví dụ này định nghĩa một channel, `dataStream`, mà trên đó bất kỳ giá trị nào cũng có thể được ghi hoặc đọc (vì chúng ta đã dùng empty interface). Channel cũng có thể được khai báo để chỉ hỗ trợ một luồng dữ liệu một chiều (unidirectional)—tức là, bạn có thể định nghĩa một channel chỉ hỗ trợ gửi hoặc nhận thông tin. Tôi sẽ giải thích tại sao điều này lại quan trọng sau trong mục này.

Để khai báo một channel một chiều (unidirectional channel), bạn chỉ cần thêm vào toán tử `<-`. Để vừa khai báo vừa khởi tạo một channel chỉ có thể đọc, hãy đặt toán tử `<-` ở phía bên trái, như sau:

```go
var dataStream <-chan interface{}
dataStream := make(<-chan interface{})
```

Và để khai báo và tạo một channel chỉ có thể gửi, bạn đặt toán tử `<-` ở phía bên phải, như sau:

```go
var dataStream chan<- interface{}
dataStream := make(chan<- interface{})
```

Bạn không thường thấy các channel một chiều được khởi tạo, nhưng bạn sẽ thường thấy chúng được dùng làm tham số hàm (function parameters) và kiểu trả về (return types), điều này rất hữu ích, như chúng ta sẽ thấy. Điều này có thể thực hiện được vì Go sẽ ngầm chuyển đổi (implicitly convert) các channel hai chiều (bidirectional) thành channel một chiều khi cần. Đây là một ví dụ:

```go
var receiveChan <-chan interface{}
var sendChan chan<- interface{}
dataStream := make(chan interface{})
// Các câu lệnh hợp lệ:
receiveChan = dataStream
sendChan = dataStream
```

Hãy nhớ rằng channel có kiểu (typed). Trong ví dụ này, chúng ta đã tạo một biến `chan interface{}`, nghĩa là chúng ta có thể đặt bất kỳ loại dữ liệu nào lên nó, nhưng chúng ta cũng có thể cho nó một kiểu chặt chẽ hơn để ràng buộc loại dữ liệu mà nó có thể truyền đi. Đây là một ví dụ về một channel cho các số nguyên (integer); giờ đây khi đã qua phần giới thiệu, tôi cũng sẽ chuyển sang cách khởi tạo channel chuẩn mực (canonical) hơn cho ngắn gọn:

```go
intStream := make(chan int)
```

Để sử dụng channel, một lần nữa chúng ta sẽ tận dụng toán tử `<-`. Việc gửi (sending) được thực hiện bằng cách đặt toán tử `<-` ở bên phải một channel, còn việc nhận (receiving) được thực hiện bằng cách đặt toán tử `<-` ở bên trái channel. Một cách khác để hình dung điều này là dữ liệu chảy vào biến theo hướng mà mũi tên chỉ tới. Hãy cùng xem một ví dụ đơn giản:

```go
stringStream := make(chan string)
go func() {
	stringStream <- "Hello channels!"
}()
fmt.Println(<-stringStream)
```

- Ở đây chúng ta truyền một string literal (hằng chuỗi) lên channel `stringStream`.
- Ở đây chúng ta đọc string literal ra khỏi channel và in nó ra stdout.

Đoạn này tạo ra:

```
Hello channels!
```

Khá đơn giản, phải không? Tất cả những gì bạn cần là một biến channel và bạn có thể truyền dữ liệu lên nó và đọc dữ liệu ra khỏi nó; tuy nhiên, sẽ là một lỗi nếu cố gắng ghi một giá trị lên một channel chỉ-đọc (read-only), và là một lỗi nếu đọc một giá trị từ một channel chỉ-ghi (write-only). Nếu chúng ta thử biên dịch ví dụ sau, trình biên dịch (compiler) của Go sẽ cho chúng ta biết rằng chúng ta đang làm điều gì đó bất hợp lệ:

```go
writeStream := make(chan<- interface{})
readStream := make(<-chan interface{})
<-writeStream
readStream <- struct{}{}
```

Đoạn này sẽ báo lỗi với:

```
invalid operation: <-writeStream (receive from send-only type
chan<- interface {})
invalid operation: readStream <- struct {} literal (send to receive-only
type <-chan interface {})
```

Đây là một phần trong hệ thống kiểu (type system) của Go cho phép chúng ta có sự an toàn về kiểu (type-safety) ngay cả khi làm việc với các concurrency primitive. Như chúng ta sẽ thấy sau trong mục này, đây là một cách mạnh mẽ để đưa ra các khai báo về API của chúng ta và để xây dựng các chương trình có khả năng kết hợp (composable), hợp lý (logical), và dễ suy luận (reason about).

Hãy nhớ lại rằng trước đó trong chương này chúng ta đã nhấn mạnh thực tế rằng chỉ vì một goroutine đã được lập lịch (scheduled), không có gì đảm bảo rằng nó sẽ chạy trước khi tiến trình (process) thoát; thế nhưng ví dụ trước đó lại hoàn chỉnh và đúng đắn mà không bỏ sót dòng code nào. Có lẽ bạn đã tự hỏi tại sao goroutine vô danh (anonymous goroutine) lại hoàn thành trước goroutine main; có phải tôi chỉ gặp may khi chạy nó? Hãy lạc đề một chút để khám phá điều này.

Ví dụ này hoạt động được bởi vì các channel trong Go được cho là có tính chặn (blocking). Điều này nghĩa là bất kỳ goroutine nào cố gắng ghi vào một channel đã đầy sẽ đợi cho đến khi channel được làm rỗng, và bất kỳ goroutine nào cố gắng đọc từ một channel rỗng sẽ đợi cho đến khi ít nhất một phần tử được đặt lên nó. Trong ví dụ này, `fmt.Println` của chúng ta chứa một thao tác kéo (pull) từ channel `stringStream` và sẽ nằm chờ ở đó cho đến khi một giá trị được đặt lên channel. Tương tự, goroutine vô danh đang cố gắng đặt một string literal lên `stringStream`, và do đó goroutine sẽ không thoát cho đến khi việc ghi thành công. Như vậy, goroutine main và goroutine vô danh chặn lẫn nhau một cách tất định (deterministically).

> _**Giải thích:** Hãy hình dung hai người chuyền tay nhau một món đồ qua một ô cửa hẹp chỉ vừa một món. Người đưa phải đợi đến khi người kia chìa tay nhận, và người nhận phải đợi đến khi người kia đặt món đồ vào tay. Cả hai bắt buộc phải gặp nhau tại "điểm trao tay" đó, nên thứ tự xảy ra là chắc chắn, không phải may rủi._

Điều này có thể gây ra deadlock (bế tắc) nếu bạn không cấu trúc chương trình một cách đúng đắn. Hãy xem ví dụ sau, ví dụ này đưa vào một điều kiện vô nghĩa để ngăn goroutine vô danh đặt một giá trị lên channel:

```go
stringStream := make(chan string)
go func() {
	if 0 != 1 {
		return
	}
	stringStream <- "Hello channels!"
}()
fmt.Println(<-stringStream)
```

- Ở đây chúng ta đảm bảo rằng channel `stringStream` không bao giờ có một giá trị nào được đặt lên nó.

Đoạn này sẽ panic với:

```
fatal error: all goroutines are asleep - deadlock!
goroutine 1 [chan receive]:
main.main()
	/tmp/babel-23079IVB/go-src-230795Jc.go:15 +0x97
exit status 2
```


goroutine chính (main goroutine) đang chờ một giá trị được đặt vào channel `stringStream`, và do điều kiện rẽ nhánh của chúng ta, điều này sẽ không bao giờ xảy ra. Khi goroutine vô danh (anonymous goroutine) thoát ra, Go phát hiện đúng rằng tất cả các goroutine đều đang ngủ (asleep), và báo cáo một deadlock (tình trạng tắc nghẽn). Ở phần sau của mục này, tôi sẽ giải thích cách cấu trúc các chương trình của chúng ta như một bước đầu tiên để ngăn ngừa những deadlock như thế này, và trong chương tiếp theo là cách ngăn ngừa chúng hoàn toàn. Còn bây giờ, hãy quay lại thảo luận về việc đọc từ channel.

Dạng nhận (receiving form) của toán tử `<-` cũng có thể tùy chọn trả về hai giá trị, như sau:

```go
stringStream := make(chan string)
go func() {
	stringStream <- "Hello channels!"
}()
salutation, ok := <-stringStream
fmt.Printf("(%v): %v", ok, salutation)
```

Ở đây chúng ta nhận cả một chuỗi (string), `salutation`, và một giá trị boolean, `ok`.

Đoạn này sẽ tạo ra:

```
(true): Hello channels!
```

Rất tò mò đây! Giá trị boolean đó biểu thị điều gì? Giá trị trả về thứ hai là một cách để một phép đọc (read operation) cho biết liệu giá trị đọc được từ channel là một giá trị được sinh ra bởi một phép ghi (write) ở nơi nào đó khác trong tiến trình, hay là một giá trị mặc định (default value) được sinh ra từ một channel đã đóng (closed channel).

Khoan đã; một channel đã đóng, đó là cái gì vậy?

Trong các chương trình, việc có thể báo hiệu rằng sẽ không còn giá trị nào được gửi qua một channel nữa là rất hữu ích. Điều này giúp các tiến trình ở phía sau (downstream processes) biết khi nào nên đi tiếp, thoát ra, mở lại giao tiếp trên một channel mới hoặc khác, v.v. Chúng ta có thể thực hiện việc này bằng một giá trị canh gác (sentinel value) đặc biệt cho mỗi kiểu dữ liệu, nhưng cách này sẽ khiến mọi lập trình viên phải lặp lại công sức như nhau, và đây thật ra là một chức năng của channel chứ không phải của kiểu dữ liệu, nên việc đóng một channel giống như một giá trị canh gác phổ quát (universal sentinel) nói rằng: "Này, phía trên (upstream) sẽ không ghi thêm bất kỳ giá trị nào nữa đâu, muốn làm gì thì làm." Để đóng một channel, chúng ta dùng từ khóa `close`, như sau:

```go
valueStream := make(chan interface{})
close(valueStream)
```

Thú vị là, chúng ta cũng có thể đọc từ một channel đã đóng. Hãy xem ví dụ này:

```go
intStream := make(chan int)
close(intStream)
integer, ok := <- intStream
fmt.Printf("(%v): %v", ok, integer)
```

Ở đây chúng ta đọc từ một stream đã đóng.

Đoạn này sẽ tạo ra:

```
(false): 0
```

Hãy chú ý rằng chúng ta chưa hề đặt bất cứ thứ gì lên channel này; chúng ta đã đóng nó ngay lập tức. Vậy mà chúng ta vẫn có thể thực hiện một phép đọc, và trên thực tế, chúng ta có thể tiếp tục thực hiện các phép đọc trên channel này vô hạn lần bất chấp việc channel vẫn đang đóng. Điều này nhằm hỗ trợ việc có nhiều phép đọc ở phía sau (downstream reads) từ một bên ghi duy nhất ở phía trên (upstream writer) trên channel (trong Chương 4 chúng ta sẽ thấy đây là một tình huống thường gặp). Giá trị trả về thứ hai — ở đây được lưu trong biến `ok` — là `false`, cho biết rằng giá trị chúng ta nhận được là giá trị 0 (zero value) của `int`, tức là `0`, chứ không phải một giá trị được đặt lên stream.

Điều này mở ra cho chúng ta một vài mẫu hình (pattern) mới. Mẫu đầu tiên là duyệt (ranging) trên một channel. Từ khóa `range` — được dùng kết hợp với câu lệnh `for` — hỗ trợ channel làm đối số, và sẽ tự động thoát (break) khỏi vòng lặp khi một channel bị đóng. Điều này cho phép lặp qua các giá trị trên một channel một cách ngắn gọn. Hãy xem một ví dụ:

```go
intStream := make(chan int)
go func() {
	defer close(intStream)
	for i := 1; i <= 5; i++ {
		intStream <- i
	}
}()
for integer := range intStream {
	fmt.Printf("%v ", integer)
}
```

- Ở đây chúng ta đảm bảo rằng channel được đóng trước khi chúng ta thoát khỏi goroutine. Đây là một mẫu hình rất thường gặp.
- Ở đây chúng ta duyệt (range) trên `intStream`.

Như bạn có thể thấy, tất cả các giá trị đều được in ra rồi chương trình thoát:

```
1 2 3 4 5
```

Hãy chú ý cách vòng lặp không cần một tiêu chí thoát (exit criteria), và phép `range` không trả về giá trị boolean thứ hai. Các chi tiết cụ thể của việc xử lý một channel đã đóng được lo liệu giùm bạn để giữ cho vòng lặp được ngắn gọn.

Đóng một channel cũng là một trong những cách để bạn có thể báo hiệu cho nhiều goroutine cùng một lúc (simultaneously). Nếu bạn có `n` goroutine đang chờ trên một channel duy nhất, thay vì ghi `n` lần lên channel để gỡ chặn (unblock) từng goroutine, bạn chỉ cần đóng channel đó. Vì một channel đã đóng có thể được đọc vô hạn lần, nên việc có bao nhiêu goroutine đang chờ trên nó không thành vấn đề, và việc đóng channel vừa rẻ hơn vừa nhanh hơn so với việc thực hiện `n` phép ghi. Đây là một ví dụ về việc gỡ chặn nhiều goroutine cùng một lúc:

```go
begin := make(chan interface{})
var wg sync.WaitGroup
for i := 0; i < 5; i++ {
	wg.Add(1)
	go func(i int) {
		defer wg.Done()
		<-begin
		fmt.Printf("%v has begun\n", i)
	}(i)
}
fmt.Println("Unblocking goroutines...")
close(begin)
wg.Wait()
```

- Ở đây goroutine chờ cho đến khi nó được báo rằng nó có thể tiếp tục.
- Ở đây chúng ta đóng channel, qua đó gỡ chặn tất cả các goroutine cùng một lúc.

Bạn có thể thấy rằng không có goroutine nào bắt đầu chạy cho đến sau khi chúng ta đóng channel `begin`:

```
Unblocking goroutines...
4 has begun
2 has begun
3 has begun
0 has begun
1 has begun
```

Hãy nhớ lại trong mục "The sync Package" ở trang 47, chúng ta đã thảo luận về việc dùng kiểu `sync.Cond` để thực hiện cùng một hành vi này. Bạn chắc chắn có thể dùng cách đó, nhưng như chúng ta đã thảo luận, các channel có khả năng kết hợp (composable), nên đây là cách ưa thích của tôi để gỡ chặn nhiều goroutine cùng một lúc.

Chúng ta cũng có thể tạo ra các buffered channel (channel có vùng đệm), là những channel được cấp một dung lượng (capacity) khi chúng được khởi tạo (instantiated). Điều này có nghĩa là ngay cả khi không có phép đọc nào được thực hiện trên channel, một goroutine vẫn có thể thực hiện `n` phép ghi, trong đó `n` là dung lượng của buffered channel. Đây là cách khai báo và khởi tạo một buffered channel:

```go
var dataStream chan interface{}
dataStream = make(chan interface{}, 4)
```

Ở đây chúng ta tạo ra một buffered channel với dung lượng là bốn. Điều này có nghĩa là chúng ta có thể đặt bốn thứ lên channel bất kể nó có đang được đọc hay không.

Một lần nữa, tôi đã tách phần khởi tạo ra thành hai dòng để bạn có thể thấy rằng việc khai báo một buffered channel không có gì khác so với một unbuffered channel (channel không có vùng đệm). Điều này khá thú vị vì nó có nghĩa là chính goroutine khởi tạo một channel mới là bên quyết định liệu channel đó có được tạo vùng đệm (buffered) hay không. Điều này gợi ý rằng việc tạo ra một channel có lẽ nên được liên kết chặt chẽ (tightly coupled) với các goroutine sẽ thực hiện các phép ghi trên nó, để chúng ta có thể suy luận về hành vi và hiệu năng (performance) của nó một cách dễ dàng hơn. Chúng ta sẽ quay lại điểm này ở phần sau trong mục này.

Các unbuffered channel cũng được định nghĩa dựa trên các buffered channel: một unbuffered channel đơn giản là một buffered channel được tạo với dung lượng bằng 0. Đây là một ví dụ về hai channel có chức năng tương đương nhau:

```go
a := make(chan int)
b := make(chan int, 0)
```

Cả hai đều là channel kiểu `int` với dung lượng bằng không. Hãy nhớ lại rằng khi thảo luận về việc chặn (blocking), chúng ta đã nói rằng các phép ghi lên một channel sẽ bị chặn nếu channel đầy, và các phép đọc từ một channel sẽ bị chặn nếu channel rỗng? "Đầy" và "rỗng" là những hàm phụ thuộc vào dung lượng, hay kích thước vùng đệm (buffer size). Một unbuffered channel có dung lượng bằng không nên nó đã đầy sẵn trước cả khi có bất kỳ phép ghi nào. Một buffered channel không có bên nhận (receivers) và có dung lượng bằng bốn sẽ đầy sau bốn phép ghi, và sẽ bị chặn ở phép ghi thứ năm vì nó không còn chỗ nào khác để đặt phần tử thứ năm. Giống như các unbuffered channel, các buffered channel vẫn có tính chặn (blocking); chỉ là các điều kiện tiên quyết để channel rỗng hay đầy là khác nhau mà thôi. Theo cách này, các buffered channel là một hàng đợi FIFO (FIFO queue — vào trước ra trước) nằm trong bộ nhớ (in-memory) để các tiến trình đồng thời (concurrent processes) giao tiếp qua đó.

> _**Giải thích:** Hãy hình dung buffered channel như một hộp thư có giới hạn số ngăn. Người gửi có thể nhét thư vào các ngăn trống mà không cần chờ người nhận lấy thư, nhưng khi tất cả ngăn đã đầy thì người gửi phải đứng chờ cho đến khi có ai đó lấy bớt một lá thư ra. Unbuffered channel giống như một hộp thư không có ngăn nào — người gửi buộc phải trao tận tay người nhận thì mới xong._

Để giúp hiểu điều này, hãy minh họa những gì đang diễn ra trong ví dụ của chúng ta về một buffered channel với dung lượng bằng bốn. Trước tiên, hãy khởi tạo nó:

```go
c := make(chan rune, 4)
```

Về mặt logic, điều này tạo ra một channel với một vùng đệm có bốn ô (slots), như sau:

_(Hình 3-X: Minh họa một buffered channel với vùng đệm gồm bốn ô trống.)_


Bây giờ, hãy ghi vào channel:

```go
c <- 'A'
```

Khi channel này chưa có reader (bên đọc) nào, rune `A` sẽ được đặt vào ô (slot) đầu tiên trong buffer của channel, như sau:

_(Hình: rune `A` được đặt vào ô đầu tiên trong buffer của buffered channel có sức chứa bốn ô; ba ô còn lại vẫn trống.)_

Mỗi lần ghi tiếp theo vào buffered channel (vẫn giả định không có reader nào) sẽ lấp đầy dần các ô còn lại trong buffered channel, như sau:

```go
c <- 'B'

c <- 'C'

c <- 'D'
```

_(Hình: sau ba lần ghi tiếp, các ô của buffer lần lượt được lấp đầy bằng `B`, `C`, `D`; buffer giờ chứa `A`, `B`, `C`, `D`.)_

Sau bốn lần ghi, buffered channel của chúng ta với sức chứa bốn (capacity of four) đã đầy. Chuyện gì sẽ xảy ra nếu chúng ta thử ghi vào channel một lần nữa?

```go
c <- 'E'
```

goroutine đang thực hiện thao tác ghi này bị block (chặn lại)! goroutine sẽ vẫn bị block cho đến khi có chỗ trống được tạo ra trong buffer bởi một goroutine nào đó thực hiện thao tác đọc. Hãy xem điều đó trông như thế nào:

```go
<-c
```

_(Hình: thao tác đọc lấy rune đầu tiên `A` ra khỏi buffer; ba rune `B`, `C`, `D` dịch lên, và `E` được đặt vào cuối buffer.)_

Như bạn thấy, thao tác đọc nhận về rune đầu tiên đã được đặt lên channel, tức là `A`, thao tác ghi đang bị block trở nên không còn bị block (unblocked), và `E` được đặt vào cuối buffer.

Cũng cần nhắc đến một điểm: nếu một buffered channel đang rỗng và có một receiver (bên nhận), thì buffer sẽ được bỏ qua (bypass) và giá trị sẽ được truyền trực tiếp từ sender (bên gửi) sang receiver. Trên thực tế, điều này diễn ra một cách trong suốt (transparently), nhưng vẫn đáng để biết nhằm hiểu được đặc tính hiệu năng (performance profile) của buffered channel.

Buffered channel có thể hữu ích trong một số tình huống nhất định, nhưng bạn nên tạo chúng một cách thận trọng. Như chúng ta sẽ thấy trong chương tiếp theo, buffered channel rất dễ trở thành một sự tối ưu hóa quá sớm (premature optimization) và cũng có thể che giấu các deadlock (bế tắc) bằng cách làm cho chúng ít có khả năng xảy ra hơn. Nghe thì có vẻ là một điều tốt, nhưng tôi đoán rằng bạn sẽ thích phát hiện ra một deadlock ngay khi viết code lần đầu hơn nhiều, chứ không phải vào lúc nửa đêm khi hệ thống production (hệ thống đang chạy thật) của bạn sập.

Hãy xem xét một ví dụ code khác, đầy đủ hơn, có sử dụng buffered channel, để bạn có thể hình dung rõ hơn về việc làm việc với chúng ra sao:

```go
var stdoutBuff bytes.Buffer                                     // ①
defer stdoutBuff.WriteTo(os.Stdout)                             // ②
intStream := make(chan int, 4)                                  // ③
go func() {
    defer close(intStream)
    defer fmt.Fprintln(&stdoutBuff, "Producer Done.")
    for i := 0; i < 5; i++ {
        fmt.Fprintf(&stdoutBuff, "Sending: %d\n", i)
        intStream <- i
    }
}()
for integer := range intStream {
    fmt.Fprintf(&stdoutBuff, "Received %v.\n", integer)
}
```

① Ở đây chúng ta tạo một buffer trong bộ nhớ (in-memory buffer) để giúp giảm bớt bản chất phi định đoạt (nondeterministic) của output. Nó không đảm bảo điều gì cho chúng ta cả, nhưng nó nhanh hơn một chút so với việc ghi trực tiếp ra stdout.

② Ở đây chúng ta bảo đảm rằng buffer sẽ được ghi ra stdout trước khi tiến trình thoát.

③ Ở đây chúng ta tạo một buffered channel với sức chứa bằng một.

Trong ví dụ này, thứ tự ghi output ra stdout là phi định đoạt (nondeterministic), nhưng bạn vẫn có thể hình dung sơ bộ về cách goroutine ẩn danh (anonymous goroutine) đang hoạt động. Nếu bạn nhìn vào output, bạn có thể thấy cách goroutine ẩn danh của chúng ta có khả năng đặt cả năm kết quả của nó lên `intStream` và thoát ra trước khi goroutine chính (main goroutine) lấy được dù chỉ một kết quả:

```
Sending: 0
Sending: 1
Sending: 2
Sending: 3
Sending: 4
Producer Done.
Received 0.
Received 1.
Received 2.
Received 3.
Received 4.
```

Đây là một ví dụ về một sự tối ưu hóa có thể hữu ích trong những điều kiện phù hợp: nếu một goroutine thực hiện các thao tác ghi vào một channel biết trước nó sẽ thực hiện bao nhiêu thao tác ghi, thì việc tạo một buffered channel có sức chứa bằng đúng số thao tác ghi sẽ được thực hiện có thể hữu ích, và sau đó thực hiện các thao tác ghi đó nhanh nhất có thể. Tất nhiên là có những điểm cần lưu ý (caveats), và chúng ta sẽ đề cập đến chúng trong chương tiếp theo.

Chúng ta đã thảo luận về unbuffered channel, buffered channel, channel hai chiều (bidirectional channel), và channel một chiều (unidirectional channel). Khía cạnh duy nhất của channel mà chúng ta chưa đề cập đến là giá trị mặc định (default value) của channel: `nil`. Các chương trình tương tác với một channel `nil` như thế nào? Trước hết, hãy thử đọc từ một channel `nil`:

```go
var dataStream chan interface{}
<-dataStream
```

Đoạn này panic với:

```
fatal error: all goroutines are asleep - deadlock!
goroutine 1 [chan receive (nil chan)]:
main.main()
        /tmp/babel-23079IVB/go-src-23079O4q.go:9 +0x3f
exit status 2
```

Một deadlock! Điều này cho thấy rằng việc đọc từ một channel `nil` sẽ block (mặc dù không nhất thiết gây deadlock) một chương trình. Còn việc ghi thì sao?

```go
var dataStream chan interface{}
dataStream <- struct{}{}
```

Đoạn này tạo ra:

```
fatal error: all goroutines are asleep - deadlock!
goroutine 1 [chan send (nil chan)]:
main.main()
        /tmp/babel-23079IVB/go-src-23079dnD.go:9 +0x77
exit status 2
```


Có vẻ như việc ghi (write) vào một nil channel cũng sẽ block. Vậy chỉ còn lại một thao tác nữa, là `close`. Điều gì sẽ xảy ra nếu ta cố gắng `close` một nil channel?

```go
var dataStream chan interface{}
close(dataStream)
```

Đoạn này tạo ra:

```
panic: close of nil channel

goroutine 1 [running]:
panic(0x45b0c0, 0xc42000a160)
        /usr/local/lib/go/src/runtime/panic.go:500 +0x1a1
main.main()
        /tmp/babel-23079IVB/go-src-230794uu.go:9 +0x2a
exit status 2
```

Ôi chao! Đây có lẽ là kết cục tồi tệ nhất trong tất cả các thao tác được thực hiện trên một nil channel: một `panic`. Hãy chắc chắn rằng các channel mà bạn đang làm việc luôn được khởi tạo (initialize) trước.

Chúng ta đã đi qua rất nhiều quy tắc về cách tương tác với channel. Giờ đây khi bạn đã hiểu cách thức (the how) và lý do (the why) của việc thực hiện các thao tác trên channel, hãy cùng tạo một bảng tham chiếu tiện dụng về hành vi đã được định nghĩa khi làm việc với channel. Bảng 3-2 liệt kê các thao tác trên channel và điều gì sẽ xảy ra ứng với các trạng thái channel có thể có.

_(Bảng 3-2: Kết quả của các thao tác trên channel ứng với trạng thái của channel)_

| Thao tác | Trạng thái channel | Kết quả |
| --- | --- | --- |
| Read (Đọc) | nil | Block |
| | Open and Not Empty (Mở và không rỗng) | Value (Giá trị) |
| | Open and Empty (Mở và rỗng) | Block |
| | Closed (Đã đóng) | `<default value>`, `false` (giá trị mặc định, `false`) |
| | Write Only (Chỉ ghi) | Compilation Error (Lỗi biên dịch) |
| Write (Ghi) | nil | Block |
| | Open and Full (Mở và đầy) | Block |
| | Open and Not Full (Mở và chưa đầy) | Write Value (Ghi giá trị) |
| | Closed (Đã đóng) | `panic` |
| | Receive Only (Chỉ nhận) | Compilation Error (Lỗi biên dịch) |
| close | nil | `panic` |
| | Open and Not Empty (Mở và không rỗng) | Đóng channel; các thao tác đọc vẫn thành công cho đến khi channel được rút cạn (drained), sau đó các thao tác đọc trả về giá trị mặc định |
| | Open and Empty (Mở và rỗng) | Đóng channel; các thao tác đọc trả về giá trị mặc định |
| | Closed (Đã đóng) | `panic` |
| | Receive Only (Chỉ nhận) | Compilation Error (Lỗi biên dịch) |

Nếu xem xét bảng này, ta thấy có một vài chỗ có thể dẫn đến rắc rối. Ta có ba thao tác có thể khiến một goroutine bị block, và ba thao tác có thể khiến chương trình của bạn `panic`! Thoạt nhìn, có vẻ như channel có thể nguy hiểm khi sử dụng, nhưng sau khi xem xét động cơ (motivation) đằng sau các kết quả này và đặt việc sử dụng channel vào đúng khung cảnh, nó trở nên bớt đáng sợ và bắt đầu trở nên rất hợp lý. Hãy cùng xem cách chúng ta có thể tổ chức các loại channel khác nhau để bắt đầu xây dựng một thứ gì đó vững chắc (robust) và ổn định (stable).

Điều đầu tiên ta nên làm để đặt channel vào đúng khung cảnh là gán quyền sở hữu channel (channel ownership). Tôi sẽ định nghĩa quyền sở hữu (ownership) là việc một goroutine khởi tạo (instantiate), ghi (write), và đóng (close) một channel. Cũng giống như bộ nhớ (memory) trong các ngôn ngữ không có garbage collection, điều quan trọng là phải làm rõ goroutine nào sở hữu một channel để có thể suy luận về các chương trình của ta một cách logic. Khai báo channel một chiều (unidirectional channel declarations) là công cụ cho phép ta phân biệt giữa các goroutine sở hữu channel và các goroutine chỉ sử dụng chúng: các channel owner (chủ sở hữu channel) có quyền truy cập ghi (write-access view) vào channel (`chan` hoặc `chan<-`), còn các channel utilizer (bên sử dụng channel) chỉ có quyền truy cập chỉ đọc (read-only view) vào channel (`<-chan`). Một khi ta tạo ra sự phân biệt này giữa channel owner và non-channel owner (bên không sở hữu channel), các kết quả từ bảng phía trên sẽ tự nhiên mà ra, và ta có thể bắt đầu gán trách nhiệm cho các goroutine sở hữu channel và các goroutine không sở hữu.

Hãy bắt đầu với các channel owner. Goroutine sở hữu một channel nên:

1. Khởi tạo (instantiate) channel.
2. Thực hiện các thao tác ghi (write), hoặc chuyển giao quyền sở hữu (pass ownership) cho một goroutine khác.
3. Đóng (close) channel.
4. Đóng gói (encapsulate) ba việc trước đó trong danh sách này và phơi bày (expose) chúng thông qua một reader channel (channel đọc).

Bằng việc gán những trách nhiệm này cho các channel owner, một vài điều sẽ xảy ra:

- Vì ta là người khởi tạo channel, ta loại bỏ rủi ro deadlock do ghi vào một nil channel.
- Vì ta là người khởi tạo channel, ta loại bỏ rủi ro `panic` do đóng một nil channel.
- Vì ta là người quyết định khi nào channel được đóng, ta loại bỏ rủi ro `panic` do ghi vào một channel đã đóng.
- Vì ta là người quyết định khi nào channel được đóng, ta loại bỏ rủi ro `panic` do đóng một channel nhiều hơn một lần.
- Ta tận dụng bộ kiểm tra kiểu (type checker) tại thời điểm biên dịch (compile time) để ngăn các thao tác ghi không hợp lệ vào channel của ta.

Bây giờ hãy xem xét những thao tác gây block có thể xảy ra khi đọc. Là một consumer (bên tiêu thụ) của một channel, tôi chỉ phải lo lắng về hai điều:

- Biết được khi nào một channel đã đóng.
- Xử lý việc bị block một cách có trách nhiệm vì bất kỳ lý do gì.

Để giải quyết điểm thứ nhất, ta chỉ cần kiểm tra giá trị trả về thứ hai từ thao tác đọc, như đã thảo luận trước đó. Điểm thứ hai khó định nghĩa hơn nhiều vì nó phụ thuộc vào thuật toán của bạn: bạn có thể muốn time out (hết thời gian chờ), bạn có thể muốn dừng đọc khi ai đó bảo bạn dừng, hoặc bạn có thể chỉ hài lòng với việc block trong suốt vòng đời (lifetime) của process. Điều quan trọng là, với tư cách một consumer, bạn nên xử lý thực tế rằng các thao tác đọc có thể và sẽ block. Chúng ta sẽ xem xét các cách để đạt được bất kỳ mục tiêu nào của một channel reader (bên đọc channel) trong chương tiếp theo.

Còn bây giờ, hãy cùng xem một ví dụ để giúp làm rõ những khái niệm này. Hãy tạo một goroutine sở hữu rõ ràng một channel, và một consumer xử lý rõ ràng việc block và đóng của một channel:

```go
chanOwner := func() <-chan int {
	resultStream := make(chan int, 5) // ①
	go func() { // ②
		defer close(resultStream) // ③
		for i := 0; i <= 5; i++ {
			resultStream <- i
		}
	}()
	return resultStream // ④
}

resultStream := chanOwner()
for result := range resultStream { // ⑤
	fmt.Printf("Received: %d\n", result)
}
fmt.Println("Done receiving!")
```

① Ở đây ta khởi tạo một buffered channel. Vì ta biết mình sẽ tạo ra sáu kết quả, ta tạo một buffered channel có kích thước năm để goroutine có thể hoàn thành nhanh nhất có thể.

② Ở đây ta khởi động một anonymous goroutine (goroutine ẩn danh) thực hiện các thao tác ghi trên `resultStream`. Hãy lưu ý rằng ta đã đảo ngược cách tạo goroutine. Giờ đây nó được đóng gói bên trong hàm bao quanh (surrounding function).

③ Ở đây ta đảm bảo `resultStream` được đóng một khi ta đã làm xong với nó. Là channel owner, đây là trách nhiệm của ta.

④ Ở đây ta trả về channel. Vì giá trị trả về được khai báo là một channel chỉ đọc (read-only channel), `resultStream` sẽ được chuyển đổi ngầm định (implicitly) thành chỉ đọc đối với các consumer.

⑤ Ở đây ta `range` qua `resultStream`. Là một consumer, ta chỉ quan tâm đến việc block và các channel đã đóng.

Đoạn này tạo ra:

```
Received: 0
Received: 1
Received: 2
Received: 3
Received: 4
Received: 5
Done receiving!
```

Hãy lưu ý cách mà vòng đời (lifecycle) của channel `resultStream` được đóng gói bên trong hàm `chanOwner`. Rất rõ ràng rằng các thao tác ghi sẽ không xảy ra trên một nil channel hay một channel đã đóng, và rằng việc đóng sẽ luôn xảy ra đúng một lần. Điều này loại bỏ một mảng rủi ro lớn khỏi chương trình của ta. Tôi rất khuyến khích bạn làm những gì có thể trong các chương trình của mình để giữ cho phạm vi (scope) của quyền sở hữu channel nhỏ lại, để những điều này vẫn còn hiển nhiên. Nếu bạn có một channel là biến thành viên (member variable) của một struct với rất nhiều method trên nó, thì sẽ nhanh chóng trở nên không rõ ràng channel đó sẽ hành xử như thế nào.

Hàm consumer chỉ có quyền truy cập vào một read channel (channel đọc), và do đó chỉ cần biết nó nên xử lý các thao tác đọc bị block và việc đóng channel như thế nào. Trong ví dụ nhỏ này, ta đã chọn lập trường rằng việc block trong suốt vòng đời của chương trình cho đến khi channel được đóng là hoàn toàn ổn.

Nếu bạn thiết kế (engineer) mã của mình để tuân theo nguyên tắc này, sẽ dễ dàng hơn nhiều để suy luận về hệ thống của bạn, và nhiều khả năng nó sẽ vận hành đúng như bạn mong đợi. Tôi không thể hứa rằng bạn sẽ không bao giờ tạo ra deadlock hay `panic`, nhưng khi bạn gặp phải, tôi nghĩ bạn sẽ nhận ra rằng phạm vi quyền sở hữu channel của bạn hoặc đã trở nên quá lớn, hoặc quyền sở hữu đã trở nên không rõ ràng.

Channel là một trong những thứ đã thu hút tôi đến với Go ngay từ đầu. Kết hợp với sự đơn giản của goroutine và closure, tôi thấy rõ việc viết mã concurrent sạch sẽ, đúng đắn sẽ dễ dàng đến mức nào. Theo nhiều cách, channel chính là chất keo gắn kết các goroutine lại với nhau. Chương này hẳn đã cho bạn một cái nhìn tổng quan tốt về channel là gì, và cách sử dụng chúng. Niềm vui thực sự bắt đầu khi ta bắt đầu kết hợp (compose) các channel để tạo thành những mẫu thiết kế concurrency bậc cao hơn (higher-order concurrency design patterns). Chúng ta sẽ đến với điều đó trong chương tiếp theo.


## The select Statement (Câu lệnh select)

Câu lệnh `select` chính là chất keo gắn kết các channel lại với nhau; đó là cách chúng ta có thể tổng hợp (compose) các channel với nhau trong một chương trình để hình thành nên những lớp trừu tượng (abstraction) lớn hơn. Nếu channel là chất keo gắn kết các goroutine lại với nhau, thì điều đó nói lên điều gì về câu lệnh `select`? Sẽ không hề là nói quá khi cho rằng câu lệnh `select` là một trong những thứ tối quan trọng trong một chương trình Go có sử dụng concurrency. Bạn có thể bắt gặp các câu lệnh `select` gắn kết các channel lại với nhau ở phạm vi cục bộ (locally), tức là bên trong một hàm hay một kiểu (type) đơn lẻ, và cũng có thể ở phạm vi toàn cục (globally), tại điểm giao nhau của hai hay nhiều thành phần (component) trong một hệ thống. Ngoài việc kết nối các thành phần lại với nhau, tại những điểm giao cắt then chốt này trong chương trình của bạn, các câu lệnh `select` còn có thể giúp đưa các channel lại với nhau một cách an toàn cùng với những khái niệm như hủy bỏ (cancellation), hết thời gian chờ (timeout), chờ đợi (waiting) và giá trị mặc định (default value).

Ngược lại, nếu câu lệnh `select` là ngôn ngữ chung (lingua franca) của chương trình bạn, và chúng chỉ làm việc duy nhất với channel, thì bạn nghĩ các thành phần trong chương trình của bạn nên phối hợp với nhau như thế nào? Chúng ta sẽ xem xét cụ thể câu hỏi này trong Chương 5 (gợi ý: hãy ưu tiên sử dụng channel).

Vậy những câu lệnh `select` đầy sức mạnh này là gì? Chúng ta sử dụng chúng ra sao, và chúng hoạt động như thế nào? Hãy bắt đầu bằng cách trình bày một câu lệnh như vậy ra. Đây là một ví dụ rất đơn giản:

```go
var c1, c2 <-chan interface{}
var c3 chan<- interface{}
select {
case <- c1:
    // Làm điều gì đó
case <- c2:
    // Làm điều gì đó
case c3<- struct{}{}:
    // Làm điều gì đó
}
```

Trông nó hơi giống một khối `switch`, phải không? Cũng giống như một khối `switch`, một khối `select` bao gồm một loạt các câu lệnh `case` canh giữ (guard) một loạt các câu lệnh; tuy nhiên, đó là chỗ kết thúc của sự tương đồng. Không giống các khối `switch`, các câu lệnh `case` trong một khối `select` không được kiểm tra tuần tự (sequentially), và việc thực thi sẽ không tự động "rơi xuyên qua" (fall through) nếu không có tiêu chí nào được thỏa mãn.

Thay vào đó, tất cả các thao tác đọc và ghi trên channel đều được xem xét đồng thời³ (simultaneously) để xem có thao tác nào trong số đó đã sẵn sàng hay chưa: đối với thao tác đọc thì đó là các channel đã có dữ liệu (populated) hoặc đã được đóng (closed), còn đối với thao tác ghi thì đó là các channel chưa đầy (not at capacity). Nếu không có channel nào sẵn sàng, toàn bộ câu lệnh `select` sẽ block (chặn). Sau đó, khi một trong các channel trở nên sẵn sàng, thao tác đó sẽ tiếp tục được tiến hành, và các câu lệnh tương ứng của nó sẽ được thực thi. Hãy cùng xem một ví dụ nhanh:

```go
start := time.Now()
c := make(chan interface{})
go func() {
    time.Sleep(5 * time.Second)
    close(c) // ①
}()

fmt.Println("Blocking on read...")
select {
case <-c: // ②
    fmt.Printf("Unblocked %v later.\n", time.Since(start))
}
```

① Ở đây chúng ta đóng channel sau khi đã chờ năm giây.

② Ở đây chúng ta thử thực hiện một thao tác đọc trên channel. Lưu ý rằng với cách viết của đoạn code này, chúng ta không bắt buộc phải dùng câu lệnh `select` — ta có thể chỉ cần viết `<-c` là đủ — nhưng chúng ta sẽ mở rộng ví dụ này.

Đoạn này tạo ra kết quả:

```
Blocking on read...
Unblocked 5.000170047s later.
```

Như bạn có thể thấy, chúng ta chỉ thoát khỏi trạng thái block sau khoảng năm giây kể từ khi bước vào khối `select`. Đây là một cách đơn giản và hiệu quả để block trong lúc chúng ta đang chờ đợi điều gì đó xảy ra, nhưng nếu suy ngẫm một chút, chúng ta có thể nảy ra một vài câu hỏi:

- Điều gì xảy ra khi có nhiều channel cùng có dữ liệu để đọc?
- Điều gì xảy ra nếu không bao giờ có channel nào trở nên sẵn sàng?
- Điều gì xảy ra nếu chúng ta muốn làm một việc gì đó nhưng hiện tại không có channel nào sẵn sàng?

Câu hỏi đầu tiên, về việc nhiều channel cùng sẵn sàng một lúc, có vẻ thú vị. Cứ thử và xem chuyện gì xảy ra thôi!

```go
c1 := make(chan interface{}); close(c1)
c2 := make(chan interface{}); close(c2)

var c1Count, c2Count int
for i := 1000; i >= 0; i-- {
    select {
    case <-c1:
        c1Count++
    case <-c2:
        c2Count++
    }
}

fmt.Printf("c1Count: %d\nc2Count: %d\n", c1Count, c2Count)
```

Đoạn này tạo ra kết quả:

```
c1Count: 505
c2Count: 496
```

Như bạn có thể thấy, trong một nghìn vòng lặp, có khoảng một nửa số lần câu lệnh `select` đọc từ `c1`, và khoảng một nửa số lần nó đọc từ `c2`. Điều đó có vẻ thú vị, và có lẽ hơi quá trùng hợp. Thực ra thì đúng là như vậy! Go runtime sẽ thực hiện một phép lựa chọn đều giả ngẫu nhiên (pseudorandom uniform selection) trên tập các câu lệnh `case`. Điều này chỉ đơn giản có nghĩa là trong tập các câu lệnh `case` của bạn, mỗi câu lệnh đều có cơ hội được chọn ngang bằng với tất cả các câu lệnh còn lại.

Thoạt đầu điều này có vẻ không quan trọng, nhưng lý lẽ đằng sau nó thì cực kỳ thú vị. Trước hết, hãy đưa ra một nhận định khá hiển nhiên: Go runtime không thể biết bất cứ điều gì về ý định (intent) của câu lệnh `select` của bạn; tức là, nó không thể suy ra không gian bài toán (problem space) của bạn hay lý do tại sao bạn lại đặt một nhóm channel chung vào trong một câu lệnh `select`. Vì lẽ đó, điều tốt nhất mà Go runtime có thể hy vọng làm được là hoạt động tốt trong trường hợp trung bình (average case). Một cách hay để làm điều đó là đưa một biến ngẫu nhiên (random variable) vào phương trình của bạn — trong trường hợp này là việc chọn channel nào để đọc. Bằng cách gán trọng số cho cơ hội của mỗi channel được sử dụng một cách ngang bằng nhau, tất cả các chương trình Go có sử dụng câu lệnh `select` sẽ hoạt động tốt trong trường hợp trung bình.

Còn câu hỏi thứ hai thì sao: điều gì xảy ra nếu không bao giờ có channel nào trở nên sẵn sàng? Nếu không có việc gì hữu ích để bạn làm khi tất cả các channel đều bị block, nhưng đồng thời bạn cũng không thể block mãi mãi, thì có lẽ bạn sẽ muốn hết thời gian chờ (time out). Package `time` của Go cung cấp một cách thanh lịch để làm điều này với các channel, vốn rất khớp với mô hình (paradigm) của câu lệnh `select`. Đây là một ví dụ sử dụng nó:

```go
var c <-chan int
select {
case <-c: // ①
case <-time.After(1 * time.Second):
    fmt.Println("Timed out.")
}
```

① Câu lệnh `case` này sẽ không bao giờ thoát khỏi trạng thái block bởi vì chúng ta đang đọc từ một channel `nil`.

Đoạn này tạo ra kết quả:

```
Timed out.
```

Hàm `time.After` nhận vào một đối số kiểu `time.Duration` và trả về một channel sẽ gửi đi thời điểm hiện tại (current time) sau khoảng thời gian (duration) mà bạn cung cấp cho nó. Điều này mang lại một cách ngắn gọn để hết thời gian chờ trong các câu lệnh `select`. Chúng ta sẽ trở lại với mẫu hình (pattern) này trong Chương 4, nơi chúng ta sẽ bàn về một giải pháp mạnh mẽ hơn cho vấn đề này.

Điều này để lại cho chúng ta câu hỏi còn lại: điều gì xảy ra khi không có channel nào sẵn sàng, mà chúng ta lại cần làm một việc gì đó trong lúc chờ đợi? Giống như các câu lệnh `case`, câu lệnh `select` cũng cho phép có một mệnh đề `default` trong trường hợp bạn muốn làm một việc gì đó nếu tất cả các channel mà bạn đang `select` đều đang block. Đây là một ví dụ:

```go
start := time.Now()
var c1, c2 <-chan int
select {
case <-c1:
case <-c2:
default:
    fmt.Printf("In default after %v\n\n", time.Since(start))
}
```

Đoạn này tạo ra kết quả:

```
In default after 1.421µs
```

Bạn có thể thấy rằng nó chạy câu lệnh `default` gần như tức thời. Điều này cho phép bạn thoát khỏi một khối `select` mà không bị block. Thông thường, bạn sẽ thấy mệnh đề `default` được dùng kết hợp với một vòng lặp `for-select`. Điều này cho phép một goroutine tiến triển trong công việc trong khi chờ đợi một goroutine khác báo cáo kết quả. Đây là một ví dụ về điều đó:

```go
done := make(chan interface{})
go func() {
    time.Sleep(5 * time.Second)
    close(done)
}()

workCounter := 0
loop:
for {
    select {
    case <-done:
        break loop
    default:
    }

    // Mô phỏng công việc
    workCounter++
    time.Sleep(1 * time.Second)
}

fmt.Printf("Achieved %v cycles of work before signalled to stop.\n", workCounter)
```

Đoạn này tạo ra kết quả:

```
Achieved 5 cycles of work before signalled to stop.
```

Trong trường hợp này, chúng ta có một vòng lặp đang làm một loại công việc nào đó và thỉnh thoảng kiểm tra xem nó có nên dừng lại hay không.

Cuối cùng, có một trường hợp đặc biệt dành cho câu lệnh `select` rỗng: đó là câu lệnh `select` không có mệnh đề `case` nào. Chúng trông như thế này:

```go
select {}
```

Câu lệnh này sẽ đơn giản là block mãi mãi.

Trong Chương 6, chúng ta sẽ tìm hiểu sâu hơn về cách câu lệnh `select` hoạt động. Từ góc nhìn ở mức cao hơn, hẳn đã thấy rõ cách nó có thể giúp bạn tổng hợp các khái niệm và các hệ thống con (subsystem) khác nhau lại với nhau một cách an toàn và hiệu quả.

---

³ Những gì đang diễn ra ẩn bên dưới thì phức tạp hơn một chút, như chúng ta sẽ thấy trong Chương 6.


## The GOMAXPROCS Lever (Cần gạt GOMAXPROCS)

Trong package `runtime` có một hàm tên là `GOMAXPROCS`. Theo ý kiến của tôi, cái tên này gây hiểu lầm: người ta thường nghĩ rằng hàm này liên quan đến số lượng bộ xử lý logic (logical processor) trên máy chủ (host machine) — và theo một cách vòng vo nào đó thì đúng là có liên quan — nhưng thực ra hàm này điều khiển số lượng OS thread (thread của hệ điều hành) sẽ chứa cái gọi là "work queue" (hàng đợi công việc). Để biết thêm thông tin về hàm này là gì và nó hoạt động ra sao, xem Chương 6.

Trước Go 1.5, `GOMAXPROCS` luôn được đặt bằng một, và thông thường bạn sẽ thấy đoạn mã sau trong hầu hết các chương trình Go:

```go
runtime.GOMAXPROCS(runtime.NumCPU())
```

Gần như phổ biến, các lập trình viên muốn tận dụng tất cả các nhân (core) trên máy mà tiến trình của họ đang chạy. Vì lý do này, trong các phiên bản Go về sau, giá trị này giờ đây được tự động đặt bằng số lượng CPU logic trên máy chủ.

Vậy tại sao bạn lại muốn chỉnh sửa giá trị này? Phần lớn thời gian bạn sẽ không muốn. Thuật toán lập lịch (scheduling algorithm) của Go đủ tốt trong hầu hết các tình huống đến mức việc tăng hoặc giảm số lượng worker queue (hàng đợi công việc) và thread nhiều khả năng sẽ gây hại nhiều hơn là có lợi, nhưng vẫn có một số tình huống mà việc thay đổi giá trị này có thể hữu ích.

Chẳng hạn, tôi đã từng làm việc trong một dự án có bộ kiểm thử (test suite) bị hành hạ bởi các race condition (tình trạng tranh chấp). Dù chuyện đó xảy ra như thế nào đi nữa, nhóm có một số ít package mà các bài kiểm thử của chúng đôi khi thất bại. Hạ tầng mà chúng tôi chạy các bài kiểm thử trên đó chỉ có bốn CPU logic, và do đó tại bất kỳ thời điểm nào chúng tôi cũng chỉ có bốn goroutine thực thi đồng thời (simultaneously). Bằng cách tăng `GOMAXPROCS` vượt quá số CPU logic mà chúng tôi có, chúng tôi đã có thể kích hoạt (trigger) các race condition thường xuyên hơn nhiều, và nhờ đó sửa chúng nhanh hơn.

Một số người khác có thể qua thực nghiệm nhận thấy rằng các chương trình của họ chạy tốt hơn với một số lượng worker queue và thread nhất định, nhưng tôi khuyên bạn nên thận trọng. Nếu bạn đang vắt kiệt hiệu năng (performance) bằng cách chỉnh sửa giá trị này, hãy chắc chắn làm điều đó sau mỗi lần commit, khi bạn dùng phần cứng (hardware) khác, và khi sử dụng các phiên bản Go khác nhau. Việc chỉnh sửa giá trị này đẩy chương trình của bạn lại gần hơn với phần cứng vật lý mà nó đang chạy trên đó, nhưng phải đánh đổi bằng tính trừu tượng (abstraction) và sự ổn định hiệu năng trong dài hạn.

## Conclusion (Kết luận)

Trong chương này, chúng ta đã đề cập đến tất cả các nguyên thủy concurrency (concurrency primitive — nguyên thủy đồng thời) cơ bản mà Go cung cấp cho bạn tùy nghi sử dụng. Nếu bạn đã đọc và hiểu được điều này, xin chúc mừng! Bạn đang trên đường viết được những chương trình có hiệu năng tốt, dễ đọc, và đúng đắn về mặt logic. Bạn biết khi nào thì thích hợp để tìm đến các nguyên thủy đồng bộ hóa truy cập bộ nhớ (memory access synchronization primitive) trong package `sync`, và khi nào thì thích hợp hơn để "chia sẻ bộ nhớ bằng cách giao tiếp" (share memory by communicating) sử dụng channel và câu lệnh `select`.

Tất cả những gì còn lại cần hiểu khi viết mã Go đồng thời (concurrent) là làm thế nào để kết hợp các nguyên thủy này theo những cách có cấu trúc, có khả năng mở rộng (scale) và dễ hiểu. Trong nửa sau của cuốn sách, chúng ta sẽ xem xét chính việc làm điều đó. Chương tiếp theo nói về cách kết hợp các nguyên thủy này bằng cách sử dụng những mẫu (pattern) mà cộng đồng đã khám phá ra.


