# Chapter 4 — Concurrency Patterns in Go (Các mẫu Concurrency trong Go)

> Bản dịch tiếng Việt sách **"Concurrency in Go"** (Katherine Cox-Buday, O'Reilly 2017). Dịch **đầy đủ, không lược bỏ**; giữ nguyên thuật ngữ chuyên ngành tiếng Anh, kèm giải thích _in nghiêng_ ở những chỗ khó. Dùng cho mục đích học cá nhân.

## Confinement (Sự giới hạn)

Khi làm việc với code concurrent (đồng thời), có một vài lựa chọn khác nhau để vận hành an toàn. Chúng ta đã đi qua hai trong số đó:

- Các synchronization primitive (nguyên thủy đồng bộ hóa) để chia sẻ bộ nhớ (ví dụ, `sync.Mutex`)
- Synchronization (đồng bộ hóa) thông qua việc giao tiếp (ví dụ, channel)

Tuy nhiên, có một vài lựa chọn khác cũng an toàn một cách ngầm định bên trong nhiều tiến trình concurrent:

- Dữ liệu bất biến (immutable data)
- Dữ liệu được bảo vệ bằng confinement

Theo một nghĩa nào đó, dữ liệu bất biến (immutable data) là lý tưởng vì nó an toàn với concurrent một cách ngầm định. Mỗi tiến trình concurrent có thể thao tác trên cùng một dữ liệu, nhưng nó không thể sửa đổi dữ liệu đó. Nếu nó muốn tạo dữ liệu mới, nó phải tạo một bản sao mới của dữ liệu với những sửa đổi mong muốn. Điều này không chỉ giảm nhẹ gánh nặng nhận thức (cognitive load) cho lập trình viên, mà còn có thể dẫn đến các chương trình nhanh hơn nếu nó dẫn đến các critical section (vùng tới hạn) nhỏ hơn (hoặc loại bỏ chúng hoàn toàn). Trong Go, bạn có thể đạt được điều này bằng cách viết code sử dụng các bản sao của giá trị thay vì các con trỏ (pointer) tới giá trị trong bộ nhớ. Một số ngôn ngữ hỗ trợ sử dụng con trỏ với các giá trị bất biến một cách tường minh; tuy nhiên, Go không nằm trong số đó.

Confinement cũng có thể cho phép giảm nhẹ gánh nặng nhận thức cho lập trình viên và các critical section nhỏ hơn. Các kỹ thuật để confine (giới hạn) các giá trị concurrent thì phức tạp hơn một chút so với việc chỉ đơn giản truyền đi các bản sao của giá trị, vì vậy trong chương này chúng ta sẽ khám phá các kỹ thuật confinement này một cách sâu sắc.

Confinement là một ý tưởng đơn giản nhưng mạnh mẽ về việc đảm bảo rằng thông tin chỉ luôn luôn khả dụng từ một tiến trình concurrent duy nhất. Khi điều này đạt được, một chương trình concurrent là an toàn một cách ngầm định và không cần synchronization nào cả. Có hai loại confinement có thể có: ad hoc (tùy ý) và lexical (theo phạm vi từ vựng).

Ad hoc confinement là khi bạn đạt được confinement thông qua một quy ước (convention) — dù nó được đặt ra bởi cộng đồng ngôn ngữ, bởi nhóm mà bạn làm việc trong đó, hay bởi codebase (mã nguồn) mà bạn làm việc trong đó. Theo ý kiến của tôi, việc bám sát theo quy ước rất khó đạt được trên các dự án ở bất kỳ quy mô nào trừ khi bạn có các công cụ để thực hiện phân tích tĩnh (static analysis) trên code của bạn mỗi khi có ai đó commit một đoạn code. Đây là một ví dụ về ad hoc confinement minh họa lý do tại sao:

```go
data := make([]int, 4)
loopData := func(handleData chan<- int) {
	defer close(handleData)
	for i := range data {
		handleData <- data[i]
	}
}
handleData := make(chan int)
go loopData(handleData)
for num := range handleData {
	fmt.Println(num)
}
```

Chúng ta có thể thấy rằng slice các số nguyên `data` thì khả dụng từ cả hàm `loopData` lẫn vòng lặp trên channel `handleData`; tuy nhiên, theo quy ước, chúng ta chỉ truy cập nó từ hàm `loopData`. Nhưng khi code được nhiều người động vào, và các deadline (hạn chót) đang đến gần, các sai lầm có thể được tạo ra, và confinement có thể bị phá vỡ và gây ra các vấn đề. Như tôi đã đề cập, một công cụ phân tích tĩnh có thể bắt được những loại vấn đề này, nhưng phân tích tĩnh trên một codebase Go ngụ ý một mức độ trưởng thành mà không nhiều nhóm đạt được. Đây là lý do tại sao tôi ưa thích lexical confinement: nó vận dụng compiler (trình biên dịch) để cưỡng chế việc confinement.

Lexical confinement liên quan đến việc sử dụng lexical scope (phạm vi từ vựng) để chỉ phơi bày đúng dữ liệu và các concurrency primitive (nguyên thủy đồng thời) phù hợp cho nhiều tiến trình concurrent sử dụng. Nó khiến cho việc làm điều sai trái trở thành bất khả thi. Chúng ta thực ra đã chạm tới chủ đề này trong Chương 3. Hãy nhớ lại phần về channel, phần đó thảo luận về việc chỉ phơi bày khía cạnh đọc hoặc ghi của một channel cho các tiến trình concurrent cần đến chúng. Hãy cùng xem lại ví dụ đó một lần nữa:

```go
chanOwner := func() <-chan int {
	results := make(chan int, 5) // ①
	go func() {
		defer close(results)
		for i := 0; i <= 5; i++ {
			results <- i
		}
	}()
	return results
}
consumer := func(results <-chan int) { // ③
	for result := range results {
		fmt.Printf("Received: %d\n", result)
	}
	fmt.Println("Done receiving!")
}
results := chanOwner() // ②
consumer(results)
```

1. Ở đây chúng ta khởi tạo channel bên trong lexical scope của hàm `chanOwner`. Điều này giới hạn phạm vi của khía cạnh ghi (write) của channel `results` vào trong closure được định nghĩa bên dưới nó. Nói cách khác, nó confine khía cạnh ghi của channel này để ngăn các goroutine khác ghi vào nó.
2. Ở đây chúng ta nhận khía cạnh đọc (read) của channel và chúng ta có thể truyền nó vào `consumer`, mà nó không thể làm gì khác ngoài việc đọc từ nó. Một lần nữa, điều này confine goroutine `main` vào một khung nhìn chỉ-đọc (read-only) của channel.
3. Ở đây chúng ta nhận một bản sao chỉ-đọc của một channel `int`. Bằng cách khai báo rằng cách dùng duy nhất mà chúng ta cần là quyền truy cập đọc, chúng ta confine việc sử dụng channel bên trong hàm `consume` thành chỉ các thao tác đọc.

Được thiết lập theo cách này, việc lạm dụng các channel trong ví dụ nhỏ này là bất khả thi. Đây là một sự dẫn nhập tốt vào confinement, nhưng có lẽ không phải là một ví dụ rất thú vị vì các channel vốn đã an toàn với concurrent. Hãy cùng xem một ví dụ về confinement sử dụng một cấu trúc dữ liệu mà nó không an toàn với concurrent, một instance (thực thể) của `bytes.Buffer`:

```go
printData := func(wg *sync.WaitGroup, data []byte) {
	defer wg.Done()
	var buff bytes.Buffer
	for _, b := range data {
		fmt.Fprintf(&buff, "%c", b)
	}
	fmt.Println(buff.String())
}
var wg sync.WaitGroup
wg.Add(2)
data := []byte("golang")
go printData(&wg, data[:3]) // ①
go printData(&wg, data[3:]) // ②
wg.Wait()
```

1. Ở đây chúng ta truyền vào một slice chứa ba byte đầu tiên trong cấu trúc dữ liệu.
2. Ở đây chúng ta truyền vào một slice chứa ba byte cuối cùng trong cấu trúc dữ liệu.

Trong ví dụ này, bạn có thể thấy rằng vì `printData` không closure (bao đóng) quanh slice `data`, nên nó không thể truy cập slice đó, và cần nhận vào một slice các byte để thao tác. Chúng ta truyền vào các tập con khác nhau của slice, do đó ràng buộc các goroutine mà chúng ta khởi động chỉ vào phần của slice mà chúng ta đang truyền vào. Nhờ lexical scope, chúng ta đã khiến cho việc làm điều sai trái trở thành bất khả thi[^1], và vì vậy chúng ta không cần synchronize (đồng bộ hóa) việc truy cập bộ nhớ hay chia sẻ dữ liệu thông qua giao tiếp.

Vậy thì vấn đề là gì? Tại sao lại theo đuổi confinement nếu chúng ta đã có sẵn synchronization? Câu trả lời là hiệu năng được cải thiện và gánh nặng nhận thức trên lập trình viên được giảm bớt. Synchronization đi kèm với một cái giá, và nếu bạn có thể tránh được nó thì bạn sẽ không có bất kỳ critical section nào, và do đó bạn sẽ không phải trả cái giá của việc synchronize chúng. Bạn cũng né tránh được cả một lớp các vấn đề có thể xảy ra với synchronization; các lập trình viên đơn giản là không phải lo lắng về những vấn đề này. Code concurrent sử dụng lexical confinement cũng có lợi ích là thường dễ hiểu hơn so với code concurrent không có các biến được lexically confined (giới hạn theo phạm vi từ vựng). Đây là bởi vì bên trong ngữ cảnh của lexical scope của bạn, bạn có thể viết code đồng bộ (synchronous).

Dù đã nói vậy, có thể sẽ khó để thiết lập confinement, và vì vậy đôi khi chúng ta phải quay về với các concurrency primitive tuyệt vời của Go.

[^1]: Tôi đang bỏ qua khả năng thao túng bộ nhớ một cách thủ công thông qua package `unsafe`. Nó được gọi là *unsafe* (không an toàn) là có lý do!


## The for-select Loop (Vòng lặp for-select)

Một thứ mà bạn sẽ thấy lặp đi lặp lại trong các chương trình Go là vòng lặp for-select. Nó chẳng phải gì khác ngoài một thứ kiểu như thế này:

```go
for { // Hoặc lặp vô hạn, hoặc range trên một thứ gì đó
    select {
    // Thực hiện công việc gì đó với các channel
    }
}
```

Có một vài tình huống khác nhau mà bạn sẽ thấy pattern này xuất hiện.

### Sending iteration variables out on a channel (Gửi các biến lặp ra một channel)

Thường thì bạn sẽ muốn chuyển đổi một thứ gì đó có thể được lặp qua (iterated over) thành các giá trị trên một channel. Điều này chẳng có gì cầu kỳ, và thường trông giống như thế này:

```go
for _, s := range []string{"a", "b", "c"} {
    select {
    case <-done:
        return
    case stringStream <- s:
    }
}
```

### Looping infinitely waiting to be stopped (Lặp vô hạn chờ được dừng lại)

Việc tạo ra các goroutine lặp vô hạn cho đến khi chúng bị dừng lại là rất phổ biến. Có một vài biến thể của pattern này. Việc bạn chọn biến thể nào hoàn toàn là sở thích về mặt phong cách (stylistic preference).

Biến thể thứ nhất giữ cho câu lệnh select ngắn gọn nhất có thể:

```go
for {
    select {
    case <-done:
        return
    default:
    }
    // Thực hiện công việc không-thể-bị-chiếm-quyền (non-preemptable work)
}
```

Nếu channel done chưa bị đóng (closed), chúng ta sẽ thoát khỏi câu lệnh select và tiếp tục đến phần còn lại của thân vòng lặp for.

Biến thể thứ hai nhúng phần công việc vào trong mệnh đề default của câu lệnh select:

```go
for {
    select {
    case <-done:
        return
    default:
        // Thực hiện công việc không-thể-bị-chiếm-quyền (non-preemptable work)
    }
}
```

Khi chúng ta đi vào câu lệnh select, nếu channel done chưa bị đóng, chúng ta sẽ thực thi mệnh đề default thay vào đó.

Pattern này chẳng có gì hơn nữa, nhưng nó xuất hiện ở khắp mọi nơi, và vì vậy nó đáng được nhắc đến.


## Preventing Goroutine Leaks (Ngăn rò rỉ goroutine)

Như chúng ta đã đề cập trong mục "Goroutines" ở trang 37, chúng ta biết rằng goroutine rẻ và dễ tạo; đó là một trong những điều khiến Go trở thành một ngôn ngữ có năng suất cao như vậy. Runtime lo việc multiplexing (ghép kênh) các goroutine lên một số lượng bất kỳ các luồng (thread) của hệ điều hành, nhờ vậy mà chúng ta thường không phải bận tâm tới tầng trừu tượng đó. Nhưng chúng vẫn tiêu tốn tài nguyên, và goroutine không được runtime thu gom rác (garbage collected), cho nên dù dấu chân bộ nhớ (memory footprint) của chúng có nhỏ đến đâu, chúng ta cũng không muốn để chúng vương vãi khắp tiến trình của mình. Vậy làm thế nào để bảo đảm chúng được dọn dẹp?

Hãy bắt đầu từ đầu và suy nghĩ về vấn đề này từng bước một: tại sao một goroutine lại tồn tại? Ở Chương 2, chúng ta đã xác lập rằng goroutine biểu diễn các đơn vị công việc có thể chạy hoặc không chạy song song với nhau. Một goroutine có một vài con đường dẫn tới chấm dứt (termination):

- Khi nó đã hoàn thành công việc của mình.
- Khi nó không thể tiếp tục công việc do một lỗi không thể khắc phục (unrecoverable error).
- Khi nó được bảo dừng làm việc.

Hai con đường đầu tiên chúng ta có được một cách miễn phí — đó chính là thuật toán của bạn — nhưng còn việc hủy công việc (work cancellation) thì sao? Hóa ra đây là phần quan trọng nhất, bởi vì hiệu ứng mạng lưới (network effect): nếu bạn đã khởi động một goroutine, rất có khả năng nó đang phối hợp với một vài goroutine khác theo một cách thức có tổ chức nào đó. Chúng ta thậm chí có thể biểu diễn sự liên kết qua lại này dưới dạng một đồ thị (graph): việc một goroutine con có nên tiếp tục thực thi hay không có thể phụ thuộc vào hiểu biết về trạng thái của nhiều goroutine khác. Goroutine cha (thường là goroutine main) với hiểu biết bối cảnh (contextual knowledge) đầy đủ này phải có khả năng bảo các goroutine con của nó chấm dứt. Chúng ta sẽ tiếp tục xem xét sự phụ thuộc lẫn nhau ở quy mô lớn của các goroutine trong chương tiếp theo, nhưng bây giờ hãy cân nhắc xem làm thế nào để bảo đảm một goroutine con đơn lẻ được dọn dẹp một cách chắc chắn. Hãy bắt đầu với một ví dụ đơn giản về rò rỉ goroutine (goroutine leak):

```go
doWork := func(strings <-chan string) <-chan interface{} {
	completed := make(chan interface{})
	go func() {
		defer fmt.Println("doWork exited.")
		defer close(completed)
		for s := range strings {
			// Làm điều gì đó thú vị
			fmt.Println(s)
		}
	}()
	return completed
}

doWork(nil)
// Có lẽ nhiều công việc hơn được thực hiện ở đây
fmt.Println("Done.")
```

Ở đây chúng ta thấy rằng goroutine main truyền một channel nil vào doWork. Do đó, channel `strings` sẽ thực sự không bao giờ có chuỗi nào được ghi vào nó, và goroutine chứa doWork sẽ vẫn nằm trong bộ nhớ suốt vòng đời của tiến trình này (chúng ta thậm chí sẽ bị deadlock nếu chúng ta join goroutine bên trong doWork với goroutine main).

Trong ví dụ này, vòng đời của tiến trình rất ngắn, nhưng trong một chương trình thực, các goroutine có thể dễ dàng được khởi động ở đầu một chương trình sống lâu dài (long-lived program). Trong trường hợp tệ nhất, goroutine main có thể tiếp tục sinh ra các goroutine suốt vòng đời của nó, gây ra sự bò leo dần (creep) trong mức sử dụng bộ nhớ.

Cách để giảm thiểu thành công điều này là thiết lập một tín hiệu (signal) giữa goroutine cha và các goroutine con của nó, cho phép goroutine cha phát tín hiệu hủy (cancellation) tới các goroutine con. Theo quy ước, tín hiệu này thường là một channel chỉ đọc (read-only channel) được đặt tên là `done`. Goroutine cha truyền channel này cho goroutine con và sau đó đóng channel khi nó muốn hủy goroutine con. Đây là một ví dụ:

```go
doWork := func(
	done <-chan interface{},
	strings <-chan string,
) <-chan interface{} { // ①
	terminated := make(chan interface{})
	go func() {
		defer fmt.Println("doWork exited.")
		defer close(terminated)
		for {
			select {
			case s := <-strings:
				// Làm điều gì đó thú vị
				fmt.Println(s)
			case <-done: // ②
				return
			}
		}
	}()
	return terminated
}

done := make(chan interface{})
terminated := doWork(done, nil)

go func() { // ③
	// Hủy thao tác sau 1 giây.
	time.Sleep(1 * time.Second)
	fmt.Println("Canceling doWork goroutine...")
	close(done)
}()

<-terminated // ④
fmt.Println("Done.")
```

① Ở đây chúng ta truyền channel `done` vào hàm doWork. Theo quy ước, channel này là tham số đầu tiên.

② Trên dòng này chúng ta thấy mẫu hình for-select phổ biến khắp nơi đang được sử dụng. Một trong các câu lệnh case của chúng ta đang kiểm tra xem channel `done` của chúng ta đã được phát tín hiệu hay chưa. Nếu rồi, chúng ta return khỏi goroutine.

③ Ở đây chúng ta tạo một goroutine khác, goroutine này sẽ hủy goroutine được sinh ra trong doWork nếu hơn một giây trôi qua.

④ Đây là nơi chúng ta join goroutine được sinh ra từ doWork với goroutine main.

Và đầu ra (output) thu được là:

```
Canceling doWork goroutine...
doWork exited.
Done.
```

Bạn có thể thấy rằng mặc dù truyền vào nil cho channel `strings` của chúng ta, goroutine của chúng ta vẫn thoát ra (exit) thành công. Không giống ví dụ trước nó, trong ví dụ này chúng ta có join hai goroutine, vậy mà lại không nhận được một deadlock. Điều này là bởi vì trước khi chúng ta join hai goroutine, chúng ta tạo một goroutine thứ ba để hủy goroutine bên trong doWork sau một giây. Chúng ta đã loại bỏ thành công tình trạng rò rỉ goroutine của mình!

Ví dụ trước xử lý rất gọn gàng trường hợp các goroutine nhận (receiving) trên một channel, nhưng nếu chúng ta đang xử lý tình huống ngược lại thì sao: một goroutine bị chặn (blocked) khi đang cố gắng ghi (write) một giá trị vào một channel? Đây là một ví dụ nhanh để minh họa vấn đề:

```go
newRandStream := func() <-chan int {
	randStream := make(chan int)
	go func() {
		defer fmt.Println("newRandStream closure exited.") // ①
		defer close(randStream)
		for {
			randStream <- rand.Int()
		}
	}()
	return randStream
}

randStream := newRandStream()
fmt.Println("3 random ints:")
for i := 1; i <= 3; i++ {
	fmt.Printf("%d: %d\n", i, <-randStream)
}
```

① Ở đây chúng ta in ra một thông điệp khi goroutine chấm dứt thành công.

Chạy đoạn mã này tạo ra:

```
3 random ints:
1: 5577006791947779410
2: 8674665223082153551
3: 6129484611666145821
```

Bạn có thể thấy từ đầu ra rằng câu lệnh `fmt.Println` được hoãn (deferred) không bao giờ được chạy. Sau lần lặp thứ ba của vòng lặp, goroutine của chúng ta bị chặn khi cố gắng gửi số nguyên ngẫu nhiên tiếp theo tới một channel mà không còn được đọc từ đó nữa. Chúng ta không có cách nào báo cho bên sản xuất (producer) biết rằng nó có thể dừng lại. Giải pháp, giống hệt như với trường hợp nhận (receiving), là cung cấp cho goroutine producer một channel để thông báo cho nó thoát ra:

```go
newRandStream := func(done <-chan interface{}) <-chan int {
	randStream := make(chan int)
	go func() {
		defer fmt.Println("newRandStream closure exited.")
		defer close(randStream)
		for {
			select {
			case randStream <- rand.Int():
			case <-done:
				return
			}
		}
	}()
	return randStream
}

done := make(chan interface{})
randStream := newRandStream(done)
fmt.Println("3 random ints:")
for i := 1; i <= 3; i++ {
	fmt.Printf("%d: %d\n", i, <-randStream)
}
close(done)

// Mô phỏng công việc đang diễn ra
time.Sleep(1 * time.Second)
```

Đoạn mã này tạo ra:

```
3 random ints:
1: 5577006791947779410
2: 8674665223082153551
3: 6129484611666145821
newRandStream closure exited.
```

Bây giờ chúng ta thấy rằng goroutine đang được dọn dẹp đúng cách.

Bây giờ khi đã biết cách bảo đảm các goroutine không bị rò rỉ, chúng ta có thể quy định một quy ước (convention): _Nếu một goroutine chịu trách nhiệm tạo ra một goroutine, nó cũng chịu trách nhiệm bảo đảm rằng nó có thể dừng goroutine đó._

Quy ước này sẽ giúp bảo đảm các chương trình của bạn có thể kết hợp được (composable) và mở rộng quy mô (scale) khi chúng phát triển. Chúng ta sẽ xem lại kỹ thuật và quy tắc này nhiều hơn trong các mục "Pipelines" ở trang 100 và "The context Package" ở trang 131. Cách chúng ta bảo đảm các goroutine có thể được dừng lại có thể khác nhau tùy thuộc vào loại và mục đích của goroutine, nhưng tất cả chúng đều xây dựng trên nền tảng của việc truyền vào một channel `done`.


## The or-channel

Đôi khi bạn sẽ thấy mình muốn kết hợp một hoặc nhiều done channel thành một done channel duy nhất, channel này sẽ đóng (close) nếu bất kỳ channel thành phần nào của nó đóng. Việc viết một câu lệnh select để thực hiện việc ghép nối (coupling) này là hoàn toàn chấp nhận được, mặc dù dài dòng; tuy nhiên, đôi khi bạn không thể biết số lượng done channel mà bạn đang làm việc cùng tại thời điểm chạy (runtime). Trong trường hợp này, hoặc nếu bạn chỉ đơn giản thích một câu lệnh gọn một dòng (one-liner), bạn có thể kết hợp các channel này lại với nhau bằng cách dùng or-channel pattern (mẫu thiết kế or-channel).

Pattern này tạo ra một done channel tổng hợp (composite) thông qua đệ quy (recursion) và goroutine. Hãy cùng xem qua:

```go
var or func(channels ...<-chan interface{}) <-chan interface{}
or = func(channels ...<-chan interface{}) <-chan interface{} {
    switch len(channels) {
    case 0: // ①
        return nil
    case 1: // ②
        return channels[0]
    }

    orDone := make(chan interface{})
    go func() { // ③
        defer close(orDone)

        switch len(channels) {
        case 2: // ④
            select {
            case <-channels[0]:
            case <-channels[1]:
            }
        default: // ⑤
            select {
            case <-channels[0]:
            case <-channels[1]:
            case <-channels[2]:
            case <-or(append(channels[3:], orDone)...):
            }
        }
    }()
    return orDone
}
```

① Đây là hàm of chúng ta, `or`, nhận vào một slice biến đối số (variadic slice) gồm các channel và trả về một channel duy nhất.

② Vì đây là một hàm đệ quy, chúng ta phải thiết lập tiêu chí kết thúc (termination criteria). Tiêu chí đầu tiên là nếu slice biến đối số rỗng, chúng ta chỉ đơn giản trả về một channel `nil`. Điều này nhất quán với ý tưởng không truyền vào channel nào cả; chúng ta sẽ không kỳ vọng một channel tổng hợp làm bất cứ điều gì.

③ Tiêu chí kết thúc thứ hai của chúng ta nói rằng nếu slice biến đối số chỉ chứa một phần tử, chúng ta chỉ trả về phần tử đó.

④ Đây là phần thân chính (main body) của hàm, và là nơi xảy ra đệ quy. Chúng ta tạo một goroutine để có thể chờ các thông điệp (message) trên các channel của mình mà không bị block.

⑤ Vì cách chúng ta đệ quy, mỗi lần gọi đệ quy đến `or` sẽ có ít nhất hai channel. Như một tối ưu hóa (optimization) để giữ cho số lượng goroutine bị giới hạn, chúng ta đặt một trường hợp đặc biệt ở đây cho các lời gọi đến `or` chỉ với hai channel.

⑥ Ở đây chúng ta đệ quy tạo một or-channel từ tất cả các channel trong slice của mình sau index thứ ba (index thứ ba trở đi), rồi select từ channel này. Quan hệ truy hồi (recurrence relation) này sẽ phân rã (destructure) phần còn lại của slice thành các or-channel để tạo thành một cây (tree) mà từ đó tín hiệu (signal) đầu tiên sẽ trả về. Chúng ta cũng truyền vào channel `orDone` để khi các goroutine ở phía trên cây thoát ra, các goroutine ở phía dưới cây cũng thoát.

Đây là một hàm khá súc tích cho phép bạn kết hợp bất kỳ số lượng channel nào lại với nhau thành một channel duy nhất sẽ đóng ngay khi bất kỳ channel thành phần nào của nó được đóng, hoặc được ghi vào (written to). Hãy cùng xem cách chúng ta có thể sử dụng hàm này. Dưới đây là một ví dụ ngắn, lấy các channel sẽ đóng sau một khoảng thời gian (duration) định trước, và sử dụng hàm `or` để kết hợp chúng thành một channel duy nhất sẽ đóng:

```go
sig := func(after time.Duration) <-chan interface{} { // ①
    c := make(chan interface{})
    go func() {
        defer close(c)
        time.Sleep(after)
    }()
    return c
}

start := time.Now() // ②
<-or(
    sig(2*time.Hour),
    sig(5*time.Minute),
    sig(1*time.Second),
    sig(1*time.Hour),
    sig(1*time.Minute),
)
fmt.Printf("done after %v", time.Since(start)) // ③
```

① Hàm này chỉ đơn giản tạo ra một channel sẽ đóng khi khoảng thời gian được chỉ định trong `after` trôi qua.

② Ở đây chúng ta theo dõi (keep track) thời điểm gần đúng mà channel từ hàm `or` bắt đầu block.

③ Và ở đây chúng ta in ra khoảng thời gian cần thiết để việc đọc (read) xảy ra.

Nếu bạn chạy chương trình này, bạn sẽ nhận được:

```
done after 1.000216772s
```

Hãy chú ý rằng mặc dù chúng ta đặt một số channel trong lời gọi `or` với các thời gian đóng khác nhau, channel của chúng ta đóng sau một giây lại khiến toàn bộ channel được tạo bởi lời gọi `or` đóng lại. Điều này là vì — bất kể vị trí của nó trong cây mà hàm `or` xây dựng — nó sẽ luôn đóng trước, và do đó các channel phụ thuộc vào sự đóng của nó cũng sẽ đóng theo.

Chúng ta đạt được sự ngắn gọn (terseness) này với cái giá là các goroutine bổ sung — f(x)=⌊x/2⌋ trong đó x là số goroutine — nhưng hãy nhớ rằng một trong những thế mạnh của Go là khả năng tạo, lập lịch (schedule), và chạy các goroutine một cách nhanh chóng, và ngôn ngữ này chủ động khuyến khích việc dùng goroutine để mô hình hóa các vấn đề một cách đúng đắn. Việc lo lắng về số lượng goroutine được tạo ra ở đây có lẽ là một tối ưu hóa quá sớm (premature optimization). Hơn nữa, nếu tại thời điểm biên dịch (compile time) bạn không biết mình đang làm việc với bao nhiêu done channel, thì không có cách nào khác để kết hợp các done channel.

Pattern này hữu ích để sử dụng tại điểm giao nhau (intersection) giữa các module trong hệ thống của bạn. Tại những điểm giao nhau này, bạn thường có nhiều điều kiện để hủy (canceling) các cây goroutine xuyên suốt call stack (ngăn xếp lời gọi) của mình. Bằng cách dùng hàm `or`, bạn có thể đơn giản kết hợp chúng lại với nhau và truyền nó xuống dưới theo stack. Chúng ta sẽ xem một cách khác để làm điều này trong mục "The context Package" ở trang 131, cách đó cũng rất hay, và có lẽ mang tính mô tả (descriptive) hơn một chút.

Chúng ta cũng sẽ xem cách chúng ta có thể dùng một biến thể (variation) của pattern này để tạo thành một pattern phức tạp hơn trong mục "Replicated Requests" ở trang 172.


## Error Handling (Xử lý lỗi)

Trong các chương trình concurrent (đồng thời), việc xử lý lỗi có thể rất khó để làm cho đúng. Đôi khi, chúng ta dành quá nhiều thời gian suy nghĩ về việc các process (tiến trình) khác nhau của mình sẽ chia sẻ thông tin và phối hợp với nhau ra sao, đến mức quên cân nhắc xem chúng sẽ xử lý một cách uyển chuyển các trạng thái bị lỗi (errored states) như thế nào. Khi Go từ bỏ mô hình lỗi theo kiểu exception (ngoại lệ) phổ biến, nó đã đưa ra một tuyên bố rằng việc xử lý lỗi là quan trọng, và rằng khi chúng ta phát triển các chương trình của mình, chúng ta nên dành cho các nhánh xử lý lỗi (error paths) sự chú tâm giống như chúng ta dành cho các thuật toán. Với tinh thần đó, hãy cùng xem cách chúng ta làm điều đó khi làm việc với nhiều concurrent process.

Câu hỏi cơ bản nhất khi suy nghĩ về việc xử lý lỗi là: "Ai nên chịu trách nhiệm xử lý lỗi?" Tại một thời điểm nào đó, chương trình cần ngừng việc đẩy lỗi lên trên ngăn xếp (stack) và thực sự làm điều gì đó với nó. Cái gì chịu trách nhiệm cho việc này?

Với các concurrent process, câu hỏi này trở nên phức tạp hơn một chút. Bởi vì một concurrent process hoạt động độc lập với process cha hoặc các process anh em (siblings) của nó, nên việc nó suy luận xem điều đúng đắn cần làm với lỗi là gì có thể rất khó. Hãy xem đoạn code sau để thấy một ví dụ về vấn đề này:

```go
checkStatus := func(
	done <-chan interface{},
	urls ...string,
) <-chan *http.Response {
	responses := make(chan *http.Response)
	go func() {
		defer close(responses)
		for _, url := range urls {
			resp, err := http.Get(url)
			if err != nil {
				fmt.Println(err)
				continue
			}
			select {
			case <-done:
				return
			case responses <- resp:
			}
		}
	}()
	return responses
}

done := make(chan interface{})
defer close(done)
urls := []string{"https://www.google.com", "https://badhost"}
for response := range checkStatus(done, urls...) {
	fmt.Printf("Response: %v\n", response.Status)
}
```

Ở đây ta thấy goroutine đang cố hết sức để báo hiệu rằng có một lỗi. Nó còn có thể làm gì khác nữa? Nó không thể trả lỗi đó ngược lại được! Bao nhiêu lỗi thì là quá nhiều? Liệu nó có nên tiếp tục thực hiện các request (yêu cầu) hay không?

Chạy đoạn code này tạo ra:

```
Response: 200 OK
Get https://badhost: dial tcp: lookup badhost on 127.0.1.1:53: no such host
```

Ở đây ta thấy goroutine đã không được trao một lựa chọn nào trong chuyện này. Nó không thể đơn giản là nuốt lỗi đi, và vì vậy nó làm điều hợp lý duy nhất: nó in lỗi ra và hy vọng có ai đó đang để ý. Đừng đặt các goroutine của bạn vào vị thế khó xử này. Tôi đề xuất bạn nên tách bạch các mối quan tâm (separate your concerns): nhìn chung, các concurrent process của bạn nên gửi lỗi của chúng đến một phần khác của chương trình — phần có đầy đủ thông tin về trạng thái của chương trình, và có thể đưa ra một quyết định sáng suốt hơn về việc cần làm gì. Ví dụ sau minh họa một giải pháp đúng đắn cho vấn đề này:

```go
type Result struct { // ①
	Error    error
	Response *http.Response
}
checkStatus := func(done <-chan interface{}, urls ...string) <-chan Result { // ②
	results := make(chan Result)
	go func() {
		defer close(results)
		for _, url := range urls {
			var result Result
			resp, err := http.Get(url)
			result = Result{Error: err, Response: resp} // ③
			select {
			case <-done:
				return
			case results <- result: // ④
			}
		}
	}()
	return results
}

done := make(chan interface{})
defer close(done)
urls := []string{"https://www.google.com", "https://badhost"}
for result := range checkStatus(done, urls...) {
	if result.Error != nil { // ⑤
		fmt.Printf("error: %v", result.Error)
		continue
	}
	fmt.Printf("Response: %v\n", result.Response.Status)
}
```

- ① Ở đây ta tạo một kiểu (type) bao gồm cả `*http.Response` lẫn `error` có thể phát sinh từ một lần lặp của vòng lặp bên trong goroutine của chúng ta.
- ② Dòng này trả về một channel mà ta có thể đọc từ đó để lấy các kết quả của một lần lặp của vòng lặp.
- ③ Ở đây ta tạo một instance (thể hiện) `Result` với các trường (field) `Error` và `Response` đã được thiết lập.
- ④ Đây là nơi ta ghi `Result` vào channel của mình.
- ⑤ Ở đây, trong goroutine chính (main goroutine) của chúng ta, ta có thể xử lý các lỗi phát sinh từ goroutine được khởi chạy bởi `checkStatus` một cách thông minh, và với đầy đủ ngữ cảnh (context) của chương trình lớn hơn.

Đoạn code này tạo ra:

```
Response: 200 OK
error: Get https://badhost: dial tcp: lookup badhost on 127.0.1.1:53:
no such host
```

Điều then chốt cần lưu ý ở đây là cách chúng ta đã ghép cặp (couple) kết quả tiềm năng với lỗi tiềm năng. Điều này biểu diễn toàn bộ tập hợp các kết cục (outcomes) có thể có được tạo ra từ goroutine `checkStatus`, và cho phép goroutine chính của chúng ta đưa ra các quyết định về việc cần làm gì khi lỗi xảy ra. Nói một cách rộng hơn, chúng ta đã tách bạch thành công mối quan tâm về xử lý lỗi khỏi goroutine sản xuất (producer goroutine) của mình. Điều này là đáng mong muốn bởi vì goroutine đã sinh ra producer goroutine — trong trường hợp này là goroutine chính của chúng ta — có nhiều ngữ cảnh hơn về chương trình đang chạy, và có thể đưa ra các quyết định thông minh hơn về việc cần làm gì với lỗi.

Trong ví dụ trước, ta chỉ đơn giản ghi lỗi ra stdio, nhưng ta có thể làm điều gì đó khác. Hãy thay đổi chương trình của mình một chút để nó ngừng cố gắng kiểm tra trạng thái nếu có từ ba lỗi trở lên xảy ra:

```go
done := make(chan interface{})
defer close(done)
errCount := 0
urls := []string{"a", "https://www.google.com", "b", "c", "d"}
for result := range checkStatus(done, urls...) {
	if result.Error != nil {
		fmt.Printf("error: %v\n", result.Error)
		errCount++
		if errCount >= 3 {
			fmt.Println("Too many errors, breaking!")
			break
		}
		continue
	}
	fmt.Printf("Response: %v\n", result.Response.Status)
}
```

Đoạn code này tạo ra output sau:

```
error: Get a: unsupported protocol scheme ""
Response: 200 OK
error: Get b: unsupported protocol scheme ""
error: Get c: unsupported protocol scheme ""
Too many errors, breaking!
```

Bạn có thể thấy rằng bởi vì các lỗi được trả về từ `checkStatus` chứ không được xử lý nội bộ bên trong goroutine, nên việc xử lý lỗi tuân theo khuôn mẫu (pattern) quen thuộc của Go. Đây là một ví dụ đơn giản, nhưng không khó để hình dung những tình huống trong đó goroutine chính đang điều phối (coordinating) các kết quả từ nhiều goroutine và xây dựng nên các quy tắc phức tạp hơn để tiếp tục hay hủy bỏ (canceling) các goroutine con. Một lần nữa, điều cần ghi nhớ chính ở đây là các lỗi nên được xem là các công dân hạng nhất (first-class citizens) khi xây dựng các giá trị để trả về từ các goroutine. Nếu goroutine của bạn có thể tạo ra lỗi, thì những lỗi đó nên được ghép cặp chặt chẽ với kiểu kết quả (result type) của bạn, và được truyền đi qua cùng những đường truyền thông tin (lines of communication) đó — giống hệt như các hàm đồng bộ (synchronous functions) thông thường.


## Pipelines

Khi bạn viết một chương trình, có lẽ bạn không ngồi xuống và viết một hàm dài duy nhất — ít nhất là tôi hy vọng bạn không làm vậy! Bạn xây dựng các trừu tượng (abstraction) dưới dạng các hàm (function), struct, method, v.v. Tại sao chúng ta làm thế? Một phần là để trừu tượng hóa đi những chi tiết không quan trọng đối với luồng chính lớn hơn, và một phần là để chúng ta có thể làm việc trên một vùng mã mà không ảnh hưởng đến các vùng khác. Bạn đã bao giờ phải thực hiện một thay đổi cho một hệ thống và thấy mình phải đụng đến nhiều vùng chỉ để tạo ra một thay đổi mang tính logic duy nhất chưa? Có thể là bởi vì hệ thống đó bị trừu tượng hóa kém.

Một pipeline (đường ống) chỉ là một công cụ khác mà bạn có thể dùng để tạo nên một trừu tượng trong hệ thống của mình. Cụ thể, nó là một công cụ rất mạnh để dùng khi chương trình của bạn cần xử lý các luồng (stream), hoặc các lô (batch) dữ liệu. Từ "pipeline" được cho là đã được sử dụng lần đầu vào năm 1856, và có lẽ ám chỉ một dãy các ống dẫn (pipe) vận chuyển chất lỏng từ nơi này đến nơi khác. Chúng ta mượn thuật ngữ này trong khoa học máy tính bởi vì chúng ta cũng đang vận chuyển một thứ gì đó từ nơi này đến nơi khác: dữ liệu. Một pipeline chẳng qua chỉ là một loạt các thứ nhận dữ liệu vào, thực hiện một thao tác trên đó, rồi chuyển dữ liệu trở ra. Chúng ta gọi mỗi thao tác trong số này là một stage (chặng/giai đoạn) của pipeline.

Bằng cách sử dụng một pipeline, bạn tách biệt các mối quan tâm (concern) của từng stage, điều này mang lại vô số lợi ích. Bạn có thể sửa đổi các stage một cách độc lập với nhau, bạn có thể phối hợp và kết hợp (mix and match) cách các stage được ghép lại với nhau một cách độc lập với việc sửa đổi các stage, bạn có thể xử lý mỗi stage song song (concurrent) với các stage ở thượng nguồn (upstream) hoặc hạ nguồn (downstream), và bạn có thể fan-out, hoặc giới hạn tốc độ (rate-limit) các phần của pipeline. Chúng ta sẽ đề cập đến fan-out trong mục "Fan-Out, Fan-In" ở trang 114, và chúng ta sẽ đề cập đến rate-limiting (giới hạn tốc độ) trong Chương 5. Bạn không cần phải lo lắng về việc các thuật ngữ này có nghĩa là gì ngay bây giờ; hãy bắt đầu từ những thứ đơn giản và chỉ thử xây dựng một pipeline stage.

Như đã đề cập trước đó, một stage chỉ là một thứ nhận dữ liệu vào, thực hiện một phép biến đổi (transformation) trên đó, rồi gửi dữ liệu trở ra. Dưới đây là một hàm có thể được xem là một pipeline stage:

```go
multiply := func(values []int, multiplier int) []int {
	multipliedValues := make([]int, len(values))
	for i, v := range values {
		multipliedValues[i] = v * multiplier
	}
	return multipliedValues
}
```

Hàm này nhận vào một slice các số nguyên cùng với một multiplier (hệ số nhân), lặp qua chúng và nhân từng phần tử khi đi qua, rồi trả ra một slice mới đã được biến đổi. Trông như một hàm nhàm chán phải không? Hãy tạo thêm một stage khác:

```go
add := func(values []int, additive int) []int {
	addedValues := make([]int, len(values))
	for i, v := range values {
		addedValues[i] = v + additive
	}
	return addedValues
}
```

Lại thêm một hàm nhàm chán nữa! Hàm này chỉ tạo ra một slice mới và cộng thêm một giá trị vào mỗi phần tử. Đến đây, có thể bạn đang tự hỏi điều gì khiến hai hàm này trở thành các pipeline stage chứ không chỉ là các hàm thông thường. Hãy thử kết hợp chúng lại:

```go
ints := []int{1, 2, 3, 4}
for _, v := range add(multiply(ints, 2), 1) {
	fmt.Println(v)
}
```

Đoạn mã này tạo ra:

```
3
5
7
9
```

Hãy nhìn cách chúng ta kết hợp `add` và `multiply` bên trong mệnh đề `range`. Đây là những hàm giống hệt như những hàm bạn làm việc cùng mỗi ngày, nhưng vì chúng ta đã xây dựng chúng để có được các đặc tính (property) của một pipeline stage, nên chúng ta có thể kết hợp chúng lại để tạo thành một pipeline. Điều đó thật thú vị; vậy các đặc tính của một pipeline stage là gì?

- Một stage tiêu thụ (consume) và trả về cùng một kiểu.
- Một stage phải được cụ thể hóa (reified)² bởi ngôn ngữ để nó có thể được truyền đi xung quanh. Các hàm trong Go được cụ thể hóa và phù hợp tốt cho mục đích này.

Những ai trong số các bạn quen thuộc với lập trình hàm (functional programming) có lẽ đang gật đầu và nghĩ đến các thuật ngữ như higher order functions (các hàm bậc cao) và monad. Quả thật, các pipeline stage có liên hệ rất chặt chẽ với lập trình hàm và có thể được xem như một tập con (subset) của monad. Tôi sẽ không đi sâu cụ thể vào monad hay lập trình hàm ở đây, nhưng bản thân chúng là những chủ đề thú vị, và kiến thức làm việc về cả hai chủ đề này đều hữu ích — dù không bắt buộc — để vận dụng khi cố gắng hiểu về pipeline.

Ở đây, các stage `add` và `multiply` của chúng ta thỏa mãn tất cả các đặc tính của một pipeline stage: cả hai đều tiêu thụ một slice các `int` và trả về một slice các `int`, và vì Go có các hàm được cụ thể hóa (reified function), nên chúng ta có thể truyền `add` và `multiply` đi xung quanh. Những đặc tính này làm nảy sinh các tính chất thú vị của pipeline stage mà chúng ta đã đề cập trước đó: cụ thể là việc kết hợp các stage của chúng ta ở một mức độ cao hơn trở nên rất dễ dàng mà không cần sửa đổi bản thân các stage. Ví dụ, nếu bây giờ chúng ta muốn thêm một stage bổ sung vào pipeline để nhân với hai, chúng ta chỉ cần bọc pipeline trước đó vào trong một stage `multiply` mới, như thế này:

```go
ints := []int{1, 2, 3, 4}
for _, v := range multiply(add(multiply(ints, 2), 1), 2) {
	fmt.Println(v)
}
```

> ² Trong ngữ cảnh của các ngôn ngữ, cụ thể hóa (reification) có nghĩa là ngôn ngữ phơi bày một khái niệm ra cho các nhà phát triển để họ có thể làm việc trực tiếp với nó. Các hàm trong Go được cho là đã được cụ thể hóa bởi vì bạn có thể định nghĩa các biến có kiểu là một chữ ký hàm (function signature). Điều này cũng có nghĩa là bạn có thể truyền các hàm đi khắp chương trình của mình.

Chạy đoạn mã này tạo ra:

```
6
10
14
18
```

Hãy chú ý cách chúng ta có thể làm được điều này mà không cần viết một hàm mới nào, không cần sửa đổi bất kỳ hàm hiện có nào, hay sửa đổi những gì chúng ta làm với kết quả của pipeline. Có lẽ bạn đang bắt đầu thấy được những lợi ích của việc sử dụng mẫu pipeline (pipeline pattern). Tất nhiên chúng ta cũng có thể viết đoạn mã này theo lối thủ tục (procedurally):

```go
ints := []int{1, 2, 3, 4}
for _, v := range ints {
	fmt.Println(2*(v*2+1))
}
```

Ban đầu, trông nó có vẻ đơn giản hơn nhiều, nhưng như bạn sẽ thấy khi chúng ta đi tiếp, mã thủ tục không mang lại những lợi ích giống như một pipeline mang lại khi xử lý các luồng (stream) dữ liệu.

Hãy chú ý cách mỗi stage đang nhận vào một slice dữ liệu và trả về một slice dữ liệu? Các stage này đang thực hiện cái mà chúng ta gọi là xử lý theo lô (batch processing). Điều này chỉ đơn giản nghĩa là chúng thao tác trên các khối (chunk) dữ liệu cùng một lúc thay vì trên một giá trị rời rạc tại mỗi thời điểm. Còn có một loại pipeline stage khác thực hiện xử lý luồng (stream processing). Điều này nghĩa là stage đó nhận và phát ra (emit) một phần tử tại mỗi thời điểm.

Có những ưu điểm và nhược điểm của batch processing so với stream processing, mà chúng ta sẽ thảo luận một chút nữa thôi. Còn bây giờ, hãy chú ý rằng để dữ liệu gốc giữ nguyên không bị thay đổi, mỗi stage phải tạo ra một slice mới có độ dài bằng nhau để lưu trữ kết quả của các phép tính của nó. Điều đó có nghĩa là dấu chân bộ nhớ (memory footprint) của chương trình tại bất kỳ thời điểm nào cũng gấp đôi kích thước của slice mà chúng ta gửi vào điểm bắt đầu của pipeline. Hãy chuyển đổi các stage của chúng ta để chúng hướng theo luồng (stream oriented) và xem nó trông như thế nào:

```go
multiply := func(value, multiplier int) int {
	return value * multiplier
}
add := func(value, additive int) int {
	return value + additive
}
ints := []int{1, 2, 3, 4}
for _, v := range ints {
	fmt.Println(multiply(add(multiply(v, 2), 1), 2))
}
```

Đoạn mã này tạo ra:

```
6
10
14
18
```

Mỗi stage đang nhận và phát ra một giá trị rời rạc, và dấu chân bộ nhớ của chương trình chúng ta đã trở lại chỉ còn bằng kích thước của đầu vào của pipeline. Nhưng chúng ta đã phải kéo pipeline xuống trong thân của vòng lặp `for` và để cho `range` đảm nhận công việc nặng nhọc là cấp dữ liệu cho pipeline của chúng ta. Điều này không chỉ hạn chế khả năng tái sử dụng cách chúng ta cấp dữ liệu cho pipeline, mà như chúng ta sẽ thấy ở phần sau của mục này, nó còn hạn chế khả năng mở rộng quy mô (scale) của chúng ta. Chúng ta cũng có những vấn đề khác. Trên thực tế, chúng ta đang khởi tạo (instantiate) pipeline của mình cho mỗi lần lặp của vòng lặp. Mặc dù việc thực hiện các lời gọi hàm là rẻ, chúng ta vẫn đang thực hiện ba lời gọi hàm cho mỗi lần lặp của vòng lặp. Còn về tính song song (concurrency) thì sao? Trước đó tôi đã nói rằng một trong những lợi ích của việc tận dụng pipeline là khả năng xử lý từng stage một cách song song, và tôi đã đề cập đến một thứ gì đó về fan-out. Tất cả những điều đó xuất hiện ở đâu?

Có lẽ tôi có thể mở rộng thêm một chút nữa các hàm `multiply` và `add` của chúng ta để giới thiệu những khái niệm này, nhưng chúng đã hoàn thành công việc của mình là giới thiệu khái niệm về một pipeline. Đã đến lúc bắt đầu tìm hiểu những thực hành tốt nhất (best practice) tồn tại để xây dựng các pipeline trong Go, và nó bắt đầu với channel — kiểu nguyên thủy (primitive) của Go.


### Best Practices for Constructing Pipelines (Thực hành tốt khi xây dựng pipeline)

Channel đặc biệt phù hợp để xây dựng pipeline trong Go vì chúng thỏa mãn tất cả các yêu cầu cơ bản của chúng ta. Chúng có thể nhận và phát ra các giá trị, chúng có thể được dùng một cách an toàn trong môi trường concurrent (đồng thời), chúng có thể được duyệt bằng `range`, và chúng được hiện thực hóa (reified) ngay trong ngôn ngữ. Hãy dành một chút thời gian và chuyển đổi ví dụ trước đó để sử dụng channel thay thế:

```go
generator := func(done <-chan interface{}, integers ...int) <-chan int {
	intStream := make(chan int)
	go func() {
		defer close(intStream)
		for _, i := range integers {
			select {
			case <-done:
				return
			case intStream <- i:
			}
		}
	}()
	return intStream
}

multiply := func(
	done <-chan interface{},
	intStream <-chan int,
	multiplier int,
) <-chan int {
	multipliedStream := make(chan int)
	go func() {
		defer close(multipliedStream)
		for i := range intStream {
			select {
			case <-done:
				return
			case multipliedStream <- i * multiplier:
			}
		}
	}()
	return multipliedStream
}

add := func(
	done <-chan interface{},
	intStream <-chan int,
	additive int,
) <-chan int {
	addedStream := make(chan int)
	go func() {
		defer close(addedStream)
		for i := range intStream {
			select {
			case <-done:
				return
			case addedStream <- i + additive:
			}
		}
	}()
	return addedStream
}

done := make(chan interface{})
defer close(done)

intStream := generator(done, 1, 2, 3, 4)
pipeline := multiply(done, add(done, multiply(done, intStream, 2), 1), 2)

for v := range pipeline {
	fmt.Println(v)
}
```

Đoạn code này tạo ra:

```
6
10
14
18
```

Trông có vẻ như chúng ta đã tái tạo được đúng kết quả mong muốn, nhưng phải trả giá bằng việc có nhiều code hơn rất nhiều. Vậy chính xác thì chúng ta đã thu được gì? Trước tiên, hãy cùng xem xét những gì chúng ta vừa viết. Bây giờ chúng ta có ba hàm thay vì hai. Tất cả chúng trông như thể đều khởi động một goroutine bên trong thân hàm, và sử dụng mẫu (pattern) mà chúng ta đã thiết lập trong mục "Preventing Goroutine Leaks" (Ngăn rò rỉ goroutine) ở trang 90, tức là nhận vào một channel để báo hiệu rằng goroutine nên thoát ra. Tất cả chúng trông như thể đều trả về các channel, và một số trong chúng trông như thể cũng nhận vào thêm một channel nữa. Thú vị đấy! Hãy bắt đầu phân tích kỹ hơn:

```go
done := make(chan interface{})
defer close(done)
```

Điều đầu tiên mà chương trình của chúng ta làm là tạo một channel `done` và gọi `close` lên nó trong một câu lệnh `defer`. Như đã thảo luận trước đó, điều này đảm bảo chương trình của chúng ta thoát ra một cách sạch sẽ và không bao giờ rò rỉ goroutine. Không có gì mới ở đây cả. Tiếp theo, hãy cùng xem xét hàm `generator`:

```go
generator := func(done <-chan interface{}, integers ...int) <-chan int {
	intStream := make(chan int)
	go func() {
		defer close(intStream)
		for _, i := range integers {
			select {
			case <-done:
				return
			case intStream <- i:
			}
		}
	}()
	return intStream
}
// ...
intStream := generator(done, 1, 2, 3, 4)
```

Hàm `generator` nhận vào một slice biến đối số (variadic) gồm các số nguyên, dựng nên một buffered channel (channel có vùng đệm) các số nguyên với độ dài bằng với slice số nguyên truyền vào, khởi động một goroutine, và trả về channel vừa được dựng. Sau đó, trên goroutine vừa được tạo, `generator` duyệt (`range`) qua slice biến đối số được truyền vào và gửi các giá trị của slice đó lên channel mà nó đã tạo.

Lưu ý rằng thao tác gửi lên channel cùng nằm chung trong một câu lệnh `select` với một lựa chọn (case) trên channel `done`. Một lần nữa, đây chính là mẫu mà chúng ta đã thiết lập trong mục "Preventing Goroutine Leaks" (Ngăn rò rỉ goroutine) ở trang 90 để phòng tránh việc rò rỉ goroutine.

Nói tóm lại, hàm `generator` chuyển đổi một tập hợp giá trị rời rạc thành một luồng (stream) dữ liệu trên một channel. Đúng như tên gọi, loại hàm này được gọi là một generator (bộ phát sinh). Bạn sẽ thấy điều này thường xuyên khi làm việc với các pipeline bởi vì ở đầu của pipeline, bạn sẽ luôn có một lô (batch) dữ liệu nào đó mà bạn cần chuyển đổi thành một channel. Chúng ta sẽ điểm qua một vài ví dụ về một số generator thú vị một chút nữa thôi, nhưng trước tiên hãy hoàn tất việc phân tích chương trình này đã. Tiếp theo, chúng ta dựng nên pipeline của mình:

```go
pipeline := multiply(done, add(done, multiply(done, intStream, 2), 1), 2)
```

Đây vẫn là cùng một pipeline mà chúng ta đã làm việc cùng từ đầu đến giờ: với một luồng các con số, chúng ta sẽ nhân chúng với hai, cộng thêm một, rồi nhân kết quả với hai. Pipeline này tương tự với pipeline sử dụng các hàm (function) trong ví dụ trước, nhưng nó khác biệt theo những cách rất quan trọng.

Thứ nhất, chúng ta đang sử dụng channel. Điều này thì hiển nhiên nhưng lại có ý nghĩa quan trọng vì nó cho phép hai điều: ở cuối pipeline của chúng ta, chúng ta có thể dùng câu lệnh `range` để trích xuất các giá trị, và tại mỗi stage (chặng) chúng ta có thể thực thi một cách concurrent (đồng thời) an toàn bởi vì các đầu vào và đầu ra của chúng ta đều an toàn trong các ngữ cảnh concurrent.

Điều đó dẫn chúng ta tới sự khác biệt thứ hai: mỗi stage của pipeline đang thực thi một cách concurrent. Điều này có nghĩa là bất kỳ stage nào cũng chỉ cần chờ đợi các đầu vào của nó, và chờ để có thể gửi các đầu ra của nó. Hóa ra điều này lại có những hệ quả to lớn như chúng ta sẽ khám phá trong mục "Fan-Out, Fan-In" ở trang 114, nhưng hiện tại chúng ta chỉ cần lưu ý rằng nó cho phép các stage của chúng ta thực thi độc lập với nhau trong một khoảng thời gian nào đó.

Cuối cùng, trong ví dụ của mình, chúng ta duyệt (`range`) qua pipeline này và các giá trị được kéo (pull) xuyên qua hệ thống:

```go
for v := range pipeline {
	fmt.Println(v)
}
```

Dưới đây là một bảng minh họa cách mà mỗi giá trị trong hệ thống sẽ đi vào từng channel, và thời điểm các channel sẽ bị đóng (close). "Iteration" (Vòng lặp) là số đếm bắt đầu từ 0 cho biết chúng ta đang ở vòng lặp nào của vòng lặp `for`, và giá trị ở mỗi cột là giá trị khi nó đi vào stage tương ứng của pipeline:

| Iteration (Vòng lặp) | Generator | Multiply | Add | Multiply | Value (Giá trị) |
|---|---|---|---|---|---|
| 0 | 1 | 2 | 3 | 6 | |
| 1 | 2 | 4 | 5 | 10 | 6 |
| 2 | 3 | 6 | 7 | 14 | 10 |
| 3 | 4 | 8 | 9 | 18 | 14 |
| 4 | (closed) | (closed) | (closed) | (closed) | 18 |


Hãy cùng xem xét kỹ hơn cách chúng ta sử dụng pattern (mẫu thiết kế) này để báo hiệu cho các goroutine thoát ra. Khi chúng ta xử lý nhiều goroutine phụ thuộc lẫn nhau, pattern này hoạt động như thế nào? Điều gì sẽ xảy ra nếu chúng ta gọi `close` trên done channel trước khi chương trình thực thi xong?

Để trả lời những câu hỏi này, hãy cùng nhìn lại cách xây dựng pipeline của chúng ta một lần nữa:

```go
pipeline := multiply(done, add(done, multiply(done, intStream, 2), 1), 2)
```

Các stage (giai đoạn) được liên kết với nhau theo hai cách: thông qua done channel chung, và thông qua các channel được truyền vào các stage tiếp theo của pipeline. Nói cách khác, channel được tạo ra bởi hàm `multiply` được truyền vào hàm `add`, và cứ thế tiếp tục. Hãy xem lại bảng ở phần trước, và trước khi để cho nó chạy xong, ta gọi `close` trên done channel và xem điều gì xảy ra:

| Iteration | Generator | Multiply | Add | Multiply | Value |
|---|---|---|---|---|---|
| 0 | 1 | 0 | | | |
| 0 | | 2 | 0 | | |
| 0 | | | 2 | 2 | |
| 1 | 3 | | | close(done) | |
| | | (closed) | 3 | | |
| 4 | 3 | (closed) | | | 6 |
| 5 | 6 | (closed) | | | |
| | 7 | (closed) | | | |
| (exit range) | | | | | |

Bạn có thấy việc đóng done channel lan truyền (cascades) xuyên suốt pipeline như thế nào không? Điều này được thực hiện nhờ hai thứ trong mỗi stage của pipeline:

- Việc range trên channel đến (incoming channel). Khi channel đến bị đóng, vòng range sẽ thoát ra.
- Thao tác gửi (send) cùng chia sẻ một câu lệnh select với done channel.

Bất kể stage của pipeline đang ở trạng thái nào — đang chờ trên channel đến, hay đang chờ trên thao tác gửi — việc đóng done channel sẽ buộc stage của pipeline phải kết thúc.

Ở đây có một quan hệ truy hồi (recurrence relation) đang diễn ra. Ở đầu pipeline, chúng ta đã xác lập rằng mình phải chuyển các giá trị rời rạc thành một channel. Có hai điểm trong quá trình này phải có thể bị chiếm quyền dừng (preemptable):

- Việc tạo ra giá trị rời rạc mà không gần như tức thời.
- Việc gửi giá trị rời rạc trên channel của nó.

Điểm thứ nhất tùy thuộc vào bạn. Trong ví dụ của chúng ta, trong hàm `generator`, các giá trị rời rạc được tạo ra bằng cách range trên slice biến thiên (variadic slice), vốn đủ tức thời nên không cần phải preemptable. Điểm thứ hai được xử lý thông qua câu lệnh select và done channel của chúng ta, điều này đảm bảo rằng `generator` có thể preemptable ngay cả khi nó bị chặn (blocked) trong lúc cố ghi vào `intStream`.

Ở đầu kia của pipeline, stage cuối cùng được đảm bảo tính preemptable bằng quy nạp (induction). Nó preemptable bởi vì channel mà chúng ta đang range trên đó sẽ bị đóng khi bị preempt (chiếm quyền dừng), và do đó vòng range của chúng ta sẽ thoát (break) khi điều này xảy ra. Stage cuối cùng preemptable bởi vì stream mà chúng ta dựa vào là preemptable.

Ở khoảng giữa đầu pipeline và cuối pipeline, đoạn code luôn luôn đang range trên một channel và gửi trên một channel khác bên trong một câu lệnh select có chứa một done channel.

Nếu một stage bị chặn ở việc lấy một giá trị từ channel đến, nó sẽ được giải chặn (unblocked) khi channel đó bị đóng. Bằng quy nạp, chúng ta biết rằng channel sẽ bị đóng bởi vì nó hoặc là một stage được viết giống như stage mà chúng ta đang ở trong đó, hoặc là phần đầu của pipeline mà chúng ta đã xác lập là preemptable. Nếu một stage bị chặn ở việc gửi một giá trị, nó là preemptable nhờ câu lệnh select.

Như vậy, toàn bộ pipeline của chúng ta luôn luôn có thể preemptable bằng cách đóng done channel. Tuyệt vời phải không?


### Some Handy Generators (Một vài generator tiện dụng)

Trước đó tôi đã hứa sẽ nói về một vài generator thú vị có thể hữu ích trên diện rộng. Để nhắc lại, một generator cho một pipeline là bất kỳ hàm nào chuyển đổi một tập các giá trị rời rạc (discrete values) thành một dòng (stream) các giá trị trên một channel. Hãy cùng xem một generator có tên là `repeat`:

```go
repeat := func(
    done <-chan interface{},
    values ...interface{},
) <-chan interface{} {
    valueStream := make(chan interface{})
    go func() {
        defer close(valueStream)
        for {
            for _, v := range values {
                select {
                case <-done:
                    return
                case valueStream <- v:
                }
            }
        }
    }()
    return valueStream
}
```

Hàm này sẽ lặp lại các giá trị bạn truyền vào nó một cách vô hạn cho đến khi bạn bảo nó dừng lại. Hãy cùng xem một pipeline stage tổng quát khác rất hữu ích khi được dùng kết hợp với `repeat`, đó là `take`:

```go
take := func(
    done <-chan interface{},
    valueStream <-chan interface{},
    num int,
) <-chan interface{} {
    takeStream := make(chan interface{})
    go func() {
        defer close(takeStream)
        for i := 0; i < num; i++ {
            select {
            case <-done:
                return
            case takeStream <- <-valueStream:
            }
        }
    }()
    return takeStream
}
```

Pipeline stage này sẽ chỉ lấy `num` phần tử đầu tiên ra khỏi `valueStream` đi vào của nó rồi thoát. Kết hợp lại với nhau, hai hàm này có thể rất mạnh mẽ:

```go
done := make(chan interface{})
defer close(done)

for num := range take(done, repeat(done, 1), 10) {
    fmt.Printf("%v ", num)
}
```

Chạy đoạn code này sẽ cho ra:

```
1 1 1 1 1 1 1 1 1 1
```

Trong ví dụ cơ bản này, chúng ta tạo một generator `repeat` để sinh ra một số lượng vô hạn các số 1, nhưng sau đó chỉ lấy 10 số đầu tiên. Bởi vì thao tác gửi (send) của generator `repeat` bị chặn (blocks) trên thao tác nhận (receive) của stage `take`, nên generator `repeat` rất hiệu quả. Mặc dù chúng ta có khả năng sinh ra một dòng vô hạn các số 1, chúng ta chỉ sinh ra N+1 phiên bản, trong đó N là con số chúng ta truyền vào stage `take`.

Chúng ta có thể mở rộng điều này. Hãy tạo một generator lặp lại khác, nhưng lần này, hãy tạo một generator gọi một hàm một cách lặp đi lặp lại. Hãy gọi nó là `repeatFn`:

```go
repeatFn := func(
    done <-chan interface{},
    fn func() interface{},
) <-chan interface{} {
    valueStream := make(chan interface{})
    go func() {
        defer close(valueStream)
        for {
            select {
            case <-done:
                return
            case valueStream <- fn():
            }
        }
    }()
    return valueStream
}
```

Hãy dùng nó để sinh ra 10 số ngẫu nhiên:

```go
done := make(chan interface{})
defer close(done)

rand := func() interface{} { return rand.Int() }

for num := range take(done, repeatFn(done, rand), 10) {
    fmt.Println(num)
}
```

Đoạn này cho ra:

```
5577006791947779410
8674665223082153551
6129484611666145821
4037200794235010051
3916589616287113937
6334824724549167320
605394647632969758
1443635317331776148
894385949183117216
2775422040480279449
```

Khá hay đấy chứ — một channel vô hạn các số nguyên ngẫu nhiên được sinh ra theo nhu cầu (on an as-needed basis)!

Bạn có thể đang thắc mắc tại sao tất cả các generator và stage này lại nhận và gửi trên các channel kiểu `interface{}`. Lẽ ra chúng ta đã có thể dễ dàng viết các hàm này để chuyên biệt cho một kiểu (type) nào đó, hoặc có thể viết một Go generator.

Empty interface (interface rỗng) là một thứ hơi cấm kỵ trong Go, nhưng đối với các pipeline stage thì theo ý kiến của tôi, việc làm việc với các channel kiểu `interface{}` là chấp nhận được, để bạn có thể sử dụng một thư viện chuẩn (standard library) gồm các pipeline pattern. Như chúng ta đã thảo luận trước đó, phần lớn tính hữu dụng của một pipeline đến từ các stage có thể tái sử dụng (reusable stages). Điều này đạt được tốt nhất khi các stage hoạt động ở mức độ chuyên biệt phù hợp với chính nó. Trong các generator `repeat` và `repeatFn`, mối quan tâm là sinh ra một dòng dữ liệu bằng cách lặp qua một danh sách hoặc một toán tử (operator). Với stage `take`, mối quan tâm là giới hạn pipeline của chúng ta. Không thao tác nào trong số này đòi hỏi thông tin về các kiểu mà chúng đang làm việc trên đó, mà thay vào đó chỉ đòi hỏi kiến thức về số lượng tham số (arity) của chúng.

Khi bạn cần làm việc với các kiểu cụ thể, bạn có thể đặt vào một stage thực hiện type assertion (khẳng định kiểu) giúp bạn. Chi phí hiệu năng phụ trội (performance overhead) của việc có thêm một pipeline stage (và do đó thêm một goroutine) cùng với type assertion là không đáng kể, như chúng ta sẽ thấy ngay sau đây. Dưới đây là một ví dụ nhỏ giới thiệu một pipeline stage `toString`:

```go
toString := func(
    done <-chan interface{},
    valueStream <-chan interface{},
) <-chan string {
    stringStream := make(chan string)
    go func() {
        defer close(stringStream)
        for v := range valueStream {
            select {
            case <-done:
                return
            case stringStream <- v.(string):
            }
        }
    }()
    return stringStream
}
```

Và một ví dụ về cách sử dụng nó:

```go
done := make(chan interface{})
defer close(done)

var message string
for token := range toString(done, take(done, repeat(done, "I", "am."), 5)) {
    message += token
}

fmt.Printf("message: %s...", message)
```

Đoạn code này cho ra:

```
message: Iam.Iam.I...
```

Vậy hãy cùng chứng minh cho chính mình thấy rằng chi phí hiệu năng của việc tổng quát hóa (genericizing) các phần trong pipeline của chúng ta là không đáng kể. Chúng ta sẽ viết hai hàm benchmark: một để kiểm thử các stage tổng quát (generic), và một để kiểm thử các stage chuyên biệt theo kiểu (type-specific):

```go
func BenchmarkGeneric(b *testing.B) {
    done := make(chan interface{})
    defer close(done)

    b.ResetTimer()
    for range toString(done, take(done, repeat(done, "a"), b.N)) {
    }
}

func BenchmarkTyped(b *testing.B) {
    repeat := func(done <-chan interface{}, values ...string) <-chan string {
        valueStream := make(chan string)
        go func() {
            defer close(valueStream)
            for {
                for _, v := range values {
                    select {
                    case <-done:
                        return
                    case valueStream <- v:
                    }
                }
            }
        }()
        return valueStream
    }

    take := func(
        done <-chan interface{},
        valueStream <-chan string,
        num int,
    ) <-chan string {
        takeStream := make(chan string)
        go func() {
            defer close(takeStream)
            for i := num; i > 0 || i == -1; {
                if i != -1 {
                    i--
                }
                select {
                case <-done:
                    return
                case takeStream <- <-valueStream:
                }
            }
        }()
        return takeStream
    }

    done := make(chan interface{})
    defer close(done)

    b.ResetTimer()
    for range take(done, repeat(done, "a"), b.N) {
    }
}
```

Và kết quả từ việc chạy đoạn code này là:

```
BenchmarkGeneric-4    1000000    2266 ns/op
BenchmarkTyped-4      1000000    1181 ns/op
command-line-arguments    3.486s
PASS
ok
```

Bạn có thể thấy rằng các stage chuyên biệt theo kiểu nhanh gấp đôi, nhưng chỉ nhanh hơn một cách không đáng kể về độ lớn. Nhìn chung, yếu tố giới hạn (limiting factor) trên pipeline của bạn sẽ hoặc là generator của bạn, hoặc là một trong các stage đòi hỏi tính toán nặng (computationally intensive). Nếu generator không tạo ra một dòng từ bộ nhớ như với các generator `repeat` và `repeatFn`, thì bạn nhiều khả năng sẽ bị giới hạn bởi I/O (I/O bound). Việc đọc từ ổ đĩa hoặc từ mạng nhiều khả năng sẽ làm lu mờ chi phí hiệu năng ít ỏi được trình bày ở đây.

Nếu một trong các stage của bạn tốn kém về mặt tính toán, điều đó chắc chắn sẽ làm lu mờ chi phí hiệu năng này. Nếu kỹ thuật này vẫn để lại cho bạn một cảm giác không mấy dễ chịu, bạn luôn có thể viết một Go generator để tạo ra các stage generator của mình. Nói đến chuyện một stage tốn kém về mặt tính toán, làm thế nào chúng ta có thể giúp giảm thiểu điều này? Liệu nó có giới hạn tốc độ (rate-limit) toàn bộ pipeline hay không?

Để tìm các cách giúp giảm thiểu điều này, hãy cùng thảo luận về kỹ thuật fan-out, fan-in.


## Fan-Out, Fan-In

Vậy là bạn đã thiết lập xong một pipeline. Dữ liệu chảy qua hệ thống của bạn một cách đẹp đẽ, biến đổi dần khi nó đi qua các stage (giai đoạn) mà bạn đã nối lại với nhau. Nó giống như một dòng suối đẹp; một dòng suối đẹp, nhưng chậm chạp, và ôi trời ơi sao chuyện này lại lâu đến thế?

Đôi khi, các stage trong pipeline của bạn có thể đặc biệt tốn kém về mặt tính toán. Khi điều này xảy ra, các stage ở phía thượng nguồn (upstream) trong pipeline có thể bị chặn (blocked) trong khi chờ các stage tốn kém của bạn hoàn thành. Không chỉ vậy, bản thân pipeline xét tổng thể cũng có thể mất nhiều thời gian để thực thi. Làm thế nào để giải quyết vấn đề này?

Một trong những đặc tính thú vị của pipeline là khả năng nó mang lại cho bạn để thao tác trên dòng dữ liệu bằng cách kết hợp các stage riêng biệt, thường có thể sắp xếp lại thứ tự. Bạn thậm chí có thể tái sử dụng các stage của pipeline nhiều lần. Liệu có thú vị không nếu ta tái sử dụng một stage duy nhất của pipeline trên nhiều goroutine nhằm cố gắng song song hóa (parallelize) việc kéo dữ liệu từ một stage thượng nguồn? Có lẽ điều đó sẽ giúp cải thiện hiệu năng của pipeline.

Trên thực tế, hóa ra là nó có thể giúp được, và pattern (mẫu thiết kế) này có một cái tên: fan-out, fan-in.

Fan-out là thuật ngữ để mô tả quá trình khởi động nhiều goroutine để xử lý đầu vào (input) từ pipeline, còn fan-in là thuật ngữ để mô tả quá trình kết hợp nhiều kết quả lại thành một channel duy nhất.

Vậy điều gì khiến một stage của pipeline phù hợp để vận dụng pattern này? Bạn có thể cân nhắc fan-out một trong các stage của mình nếu cả hai điều kiện sau đều đúng:

- Nó không phụ thuộc vào các giá trị mà stage đã tính toán trước đó.
- Nó mất nhiều thời gian để chạy.

Tính chất độc lập về thứ tự (order-independence) là quan trọng bởi vì bạn không có gì đảm bảo về thứ tự mà các bản sao chạy đồng thời (concurrent) của stage sẽ chạy, cũng như thứ tự mà chúng sẽ trả về.

Hãy cùng xem một ví dụ. Trong ví dụ sau, tôi đã xây dựng một cách rất kém hiệu quả để tìm số nguyên tố. Chúng ta sẽ dùng lại nhiều stage mà ta đã tạo trong mục "Pipelines" ở trang 100:

```go
rand := func() interface{} { return rand.Intn(50000000) }

done := make(chan interface{})
defer close(done)

start := time.Now()

randIntStream := toInt(done, repeatFn(done, rand))
fmt.Println("Primes:")
for prime := range take(done, primeFinder(done, randIntStream), 10) {
	fmt.Printf("\t%d\n", prime)
}

fmt.Printf("Search took: %v", time.Since(start))
```

Đây là kết quả khi chạy đoạn code này:

```
Primes:
        24941317
        36122539
        6410693
        10128161
        25511527
        2107939
        14004383
        7190363
        45931967
        2393161
Search took: 23.437511647s
```

Chúng ta đang sinh ra một dòng (stream) các số ngẫu nhiên, bị giới hạn ở mức 50.000.000, chuyển dòng đó thành một dòng số nguyên (integer stream), rồi đưa nó vào stage `primeFinder` của chúng ta. `primeFinder` một cách ngây thơ bắt đầu thử chia số được cung cấp trên dòng đầu vào cho mọi số nhỏ hơn nó. Nếu không thành công, nó truyền giá trị đó sang stage tiếp theo. Chắc chắn đây là một cách kinh khủng để cố tìm số nguyên tố, nhưng nó đáp ứng được yêu cầu của chúng ta là mất nhiều thời gian.

Trong vòng lặp `for`, chúng ta range qua các số nguyên tố tìm được, in chúng ra khi chúng đến, và — nhờ vào stage `take` của chúng ta — đóng pipeline lại sau khi tìm được 10 số nguyên tố. Sau đó chúng ta in ra thời gian tìm kiếm đã mất, và channel `done` được đóng bởi câu lệnh `defer` còn pipeline được dỡ bỏ (torn down).

Để tránh các kết quả trùng lặp, chúng ta có thể đưa thêm một stage nữa vào pipeline để cache (lưu đệm) các số nguyên tố đã tìm được vào một tập hợp (set), nhưng để cho đơn giản, chúng ta sẽ bỏ qua điều này.

Bạn có thể thấy nó mất khoảng 23 giây để tìm 10 số nguyên tố. Không tuyệt vời gì. Thông thường, trước tiên chúng ta sẽ xem xét bản thân thuật toán, có lẽ lấy một cuốn sách công thức thuật toán (algorithm cookbook) ra, và xem liệu có thể cải thiện mọi thứ trong từng stage hay không. Nhưng vì mục đích của stage ở đây là để chậm, nên thay vào đó chúng ta sẽ xem cách có thể fan-out một hoặc nhiều stage để nhai ngấu nghiến các tác vụ chậm chạp nhanh hơn.

Đây là một ví dụ tương đối đơn giản, nên chúng ta chỉ có hai stage: sinh số ngẫu nhiên và sàng số nguyên tố (prime sieving). Trong một chương trình lớn hơn, pipeline của bạn có thể được cấu thành từ nhiều stage hơn nữa; làm thế nào để biết cái nào cần fan-out? Hãy nhớ tiêu chí của chúng ta từ trước: độc lập về thứ tự (order-independence) và thời lượng (duration). Bộ sinh số nguyên ngẫu nhiên của chúng ta chắc chắn là độc lập về thứ tự, nhưng nó không mất nhiều thời gian để chạy. Stage `primeFinder` cũng độc lập về thứ tự — các số thì hoặc là nguyên tố hoặc không — và vì thuật toán ngây thơ của chúng ta, nó chắc chắn mất nhiều thời gian để chạy. Có vẻ như nó là một ứng viên tốt để fan-out.

May thay, quá trình fan-out một stage trong pipeline lại cực kỳ dễ dàng. Tất cả những gì ta phải làm là khởi động nhiều phiên bản của stage đó. Vậy nên thay vì thế này:

```go
primeStream := primeFinder(done, randIntStream)
```

Chúng ta có thể làm thế này:

```go
numFinders := runtime.NumCPU()
finders := make([]<-chan int, numFinders)
for i := 0; i < numFinders; i++ {
	finders[i] = primeFinder(done, randIntStream)
}
```

Ở đây chúng ta đang khởi động số lượng bản sao của stage này đúng bằng số CPU mà ta có. Trên máy tính của tôi, `runtime.NumCPU()` trả về tám, nên tôi sẽ tiếp tục dùng con số này trong phần thảo luận của chúng ta. Trong môi trường production, chúng ta có lẽ sẽ làm một chút kiểm thử thực nghiệm (empirical testing) để xác định số CPU tối ưu, nhưng ở đây ta sẽ giữ mọi thứ đơn giản và giả định rằng một CPU sẽ được giữ bận rộn bởi đúng một bản sao của stage `findPrimes`.

Và thế là xong! Bây giờ chúng ta có tám goroutine kéo dữ liệu từ bộ sinh số ngẫu nhiên và cố gắng xác định xem con số đó có phải số nguyên tố hay không. Việc sinh các số ngẫu nhiên lẽ ra không mất nhiều thời gian, và do đó mỗi goroutine cho stage `findPrimes` lẽ ra có thể xác định xem số của nó có phải số nguyên tố hay không rồi ngay lập tức có sẵn một số ngẫu nhiên khác để xử lý.

Tuy nhiên chúng ta vẫn còn một vấn đề: bây giờ khi chúng ta có bốn goroutine, chúng ta cũng có bốn channel, nhưng phép range của chúng ta trên các số nguyên tố chỉ kỳ vọng một channel. Điều này dẫn chúng ta đến phần fan-in của pattern.

Như đã thảo luận từ trước, fan-in nghĩa là ghép kênh (multiplexing) hoặc nối nhiều dòng dữ liệu lại với nhau thành một dòng duy nhất. Thuật toán để làm việc đó tương đối đơn giản:

```go
fanIn := func(
	done <-chan interface{},
	channels ...<-chan interface{},
) <-chan interface{} { // ①
	var wg sync.WaitGroup // ②
	multiplexedStream := make(chan interface{})

	multiplex := func(c <-chan interface{}) { // ③
		defer wg.Done()
		for i := range c {
			select {
			case <-done:
				return
			case multiplexedStream <- i:
			}
		}
	}

	// Select from all the channels
	wg.Add(len(channels)) // ④
	for _, c := range channels {
		go multiplex(c)
	}

	// Wait for all the reads to complete
	go func() { // ⑤
		wg.Wait()
		close(multiplexedStream)
	}()

	return multiplexedStream
}
```

- ① Ở đây chúng ta nhận vào channel `done` tiêu chuẩn của mình để cho phép các goroutine được dỡ bỏ (torn down), và sau đó là một slice biến thiên (variadic slice) các channel `interface{}` để fan-in.
- ② Trên dòng này chúng ta tạo một `sync.WaitGroup` để có thể chờ cho đến khi tất cả các channel đã được rút cạn (drained).
- ③ Ở đây chúng ta tạo một hàm, `multiplex`, mà khi được truyền vào một channel, sẽ đọc từ channel đó, rồi truyền giá trị đọc được lên channel `multiplexedStream`.
- ④ Dòng này tăng `sync.WaitGroup` lên đúng bằng số channel mà chúng ta đang ghép kênh (multiplexing).
- ⑤ Ở đây chúng ta tạo một goroutine để chờ cho tất cả các channel mà chúng ta đang ghép kênh được rút cạn, để rồi chúng ta có thể đóng channel `multiplexedStream`.

Tóm lại, fan-in bao gồm việc tạo ra channel đã được ghép kênh mà các bên tiêu thụ (consumer) sẽ đọc từ đó, rồi khởi động một goroutine cho mỗi channel đầu vào, và một goroutine để đóng channel đã ghép kênh khi tất cả các channel đầu vào đã được đóng. Vì chúng ta sắp tạo một goroutine chờ N goroutine khác hoàn thành, nên việc tạo một `sync.WaitGroup` để điều phối mọi thứ là hợp lý. Hàm `multiplex` cũng thông báo cho `WaitGroup` rằng nó đã xong.

> **Một lời nhắc bổ sung**
>
> Một cách triển khai ngây thơ của thuật toán fan-in, fan-out chỉ hoạt động nếu thứ tự mà các kết quả đến là không quan trọng. Chúng ta đã không làm gì để đảm bảo rằng thứ tự mà các phần tử được đọc từ `randIntStream` được giữ nguyên khi nó đi qua bộ sàng (sieve). Về sau, chúng ta sẽ xem xét một ví dụ về cách duy trì thứ tự.

Hãy ghép tất cả những thứ này lại với nhau và xem liệu chúng ta có đạt được mức giảm thời gian chạy nào không:

```go
done := make(chan interface{})
defer close(done)

start := time.Now()

rand := func() interface{} { return rand.Intn(50000000) }

randIntStream := toInt(done, repeatFn(done, rand))

numFinders := runtime.NumCPU()
fmt.Printf("Spinning up %d prime finders.\n", numFinders)
finders := make([]<-chan interface{}, numFinders)
fmt.Println("Primes:")
for i := 0; i < numFinders; i++ {
	finders[i] = primeFinder(done, randIntStream)
}

for prime := range take(done, fanIn(done, finders...), 10) {
	fmt.Printf("\t%d\n", prime)
}

fmt.Printf("Search took: %v", time.Since(start))
```

Đây là kết quả:

```
Spinning up 8 prime finders.
Primes:
        6410693
        24941317
        10128161
        36122539
        25511527
        2107939
        14004383
        7190363
        2393161
        45931967
Search took: 5.438491216s
```

Vậy là giảm từ ~23 giây xuống còn ~5 giây, không tệ! Điều này thể hiện rõ ràng lợi ích của pattern fan-out, fan-in, và nó nhắc lại tính hữu dụng của các pipeline. Chúng ta đã cắt giảm thời gian thực thi đi ~78% mà không thay đổi mạnh mẽ cấu trúc của chương trình.


## The or-done-channel

Đôi khi bạn sẽ phải làm việc với các channel đến từ những phần rời rạc, khác biệt trong hệ thống của mình. Không giống như với pipeline, bạn không thể đưa ra bất kỳ khẳng định nào về cách một channel sẽ hành xử khi đoạn code mà bạn đang làm việc cùng bị hủy (canceled) thông qua done channel của nó. Nghĩa là, bạn không biết liệu việc goroutine của bạn bị hủy có đồng nghĩa với việc channel mà bạn đang đọc cũng đã bị hủy hay không. Vì lý do này, như chúng ta đã trình bày trong mục "Preventing Goroutine Leaks" (Ngăn rò rỉ goroutine) ở trang 90, chúng ta cần bao bọc thao tác đọc từ channel bằng một câu lệnh select mà cũng select từ một done channel. Cách làm này hoàn toàn ổn, nhưng làm như vậy sẽ biến đoạn code vốn dễ đọc như thế này:

```go
for val := range myChan {
    // Làm gì đó với val
}
```

Và bùng nổ nó ra thành thế này:

```go
loop:
for {
    select {
    case <-done:
        break loop
    case maybeVal, ok := <-myChan:
        if ok == false {
            return // hoặc có thể break khỏi vòng for
        }
        // Làm gì đó với val
    }
}
```

Điều này có thể trở nên rối rắm khá nhanh—đặc biệt nếu bạn có các vòng lặp lồng nhau. Tiếp tục với chủ đề tận dụng goroutine để viết code concurrent rõ ràng hơn, và không tối ưu hóa quá sớm (prematurely optimizing), chúng ta có thể khắc phục điều này bằng một goroutine duy nhất. Chúng ta đóng gói sự dài dòng (verbosity) đó để những người khác không phải chịu đựng nó:

```go
orDone := func(done, c <-chan interface{}) <-chan interface{} {
    valStream := make(chan interface{})
    go func() {
        defer close(valStream)
        for {
            select {
            case <-done:
                return
            case v, ok := <-c:
                if ok == false {
                    return
                }
                select {
                case valStream <- v:
                case <-done:
                }
            }
        }
    }()
    return valStream
}
```

Làm như vậy cho phép chúng ta quay trở lại với những vòng lặp for đơn giản, như thế này:

```go
for val := range orDone(done, myChan) {
    // Làm gì đó với val
}
```

Bạn có thể bắt gặp những trường hợp biên (edge case) trong code của mình, nơi bạn cần một vòng lặp chặt chẽ (tight loop) tận dụng một loạt các câu lệnh select, nhưng tôi vẫn khuyến khích bạn ưu tiên tính dễ đọc trước, và tránh việc tối ưu hóa quá sớm.


## The tee-channel

Đôi khi bạn có thể muốn tách (split) các giá trị đến từ một channel để có thể gửi chúng đi vào hai khu vực (area) riêng biệt trong codebase của mình. Hãy tưởng tượng một channel chứa các lệnh (command) của người dùng: bạn có thể muốn nhận vào một dòng (stream) các lệnh người dùng trên một channel, gửi chúng tới một thứ gì đó để thực thi (execute) chúng, đồng thời cũng gửi chúng tới một thứ gì đó để ghi log (log) các lệnh đó nhằm phục vụ việc kiểm toán (auditing) về sau.

Lấy tên từ lệnh `tee` trong các hệ thống kiểu Unix (Unix-like), tee-channel làm đúng việc này. Bạn có thể truyền cho nó một channel để đọc, và nó sẽ trả về hai channel riêng biệt mà cả hai sẽ nhận được cùng một giá trị:

```go
tee := func(
	done <-chan interface{},
	in <-chan interface{},
) (_, _ <-chan interface{}) {
	out1 := make(chan interface{})
	out2 := make(chan interface{})
	go func() {
		defer close(out1)
		defer close(out2)
		for val := range orDone(done, in) {
			var out1, out2 = out1, out2 // ①
			for i := 0; i < 2; i++ { // ②
				select {
				case <-done:
				case out1 <- val:
					out1 = nil // ③
				case out2 <- val:
					out2 = nil // ③
				}
			}
		}
	}()
	return out1, out2
}
```

① Chúng ta sẽ muốn dùng các phiên bản cục bộ (local) của `out1` và `out2`, nên ta che bóng (shadow) các biến này.

② Chúng ta sẽ dùng một câu lệnh `select` duy nhất sao cho việc ghi vào `out1` và `out2` không chặn (block) lẫn nhau. Để đảm bảo cả hai đều được ghi, ta sẽ thực hiện hai lần lặp của câu lệnh `select`: mỗi lần cho một channel đầu ra (outbound channel).

③ Một khi đã ghi vào một channel, ta đặt bản sao đã được che bóng (shadowed copy) của nó thành `nil` để các lần ghi tiếp theo sẽ bị chặn và channel còn lại có thể tiếp tục.

Lưu ý rằng các thao tác ghi vào `out1` và `out2` được liên kết chặt chẽ (tightly coupled) với nhau. Việc lặp qua `in` không thể tiếp tục cho đến khi cả `out1` và `out2` đều đã được ghi. Thông thường đây không phải là vấn đề, vì việc xử lý thông lượng (throughput) của tiến trình đọc từ mỗi channel dù sao cũng nên là mối bận tâm của một thứ gì đó khác chứ không phải của lệnh `tee`, nhưng điều này cũng đáng để lưu ý.

Đây là một ví dụ nhanh để minh họa:

```go
done := make(chan interface{})
defer close(done)

out1, out2 := tee(done, take(done, repeat(done, 1, 2), 4))

for val1 := range out1 {
	fmt.Printf("out1: %v, out2: %v\n", val1, <-out2)
}
```

Tận dụng pattern này, ta dễ dàng tiếp tục dùng các channel làm các điểm nối (join point) của hệ thống.

## The bridge-channel

Trong một số tình huống, bạn có thể thấy mình muốn tiêu thụ (consume) các giá trị từ một chuỗi (sequence) các channel:

```go
<-chan <-chan interface{}
```

Điều này hơi khác với việc gộp (coalesce) một slice các channel thành một channel duy nhất, như ta đã thấy trong "The or-channel" ở trang 94 hoặc "Fan-Out, Fan-In" ở trang 114. Một chuỗi các channel gợi ý về một thao tác ghi có thứ tự (ordered write), mặc dù đến từ các nguồn khác nhau. Một ví dụ có thể là một pipeline stage (giai đoạn pipeline) có vòng đời (lifetime) gián đoạn (intermittent). Nếu ta tuân theo các pattern đã thiết lập trong "Confinement" ở trang 85 và đảm bảo rằng các channel được sở hữu (owned) bởi các goroutine ghi vào chúng, thì mỗi lần một pipeline stage được khởi động lại bên trong một goroutine mới, một channel mới sẽ được tạo ra. Điều này có nghĩa là trên thực tế ta sẽ có một chuỗi các channel. Chúng ta sẽ khám phá kịch bản này kỹ hơn trong "Healing Unhealthy Goroutines" ở trang 188.

Với tư cách là một bên tiêu thụ (consumer), đoạn code có thể không quan tâm đến việc các giá trị của nó đến từ một chuỗi các channel. Trong trường hợp đó, việc xử lý một channel chứa các channel (channel of channels) có thể trở nên cồng kềnh (cumbersome). Nếu thay vào đó ta định nghĩa một hàm có thể phá vỡ cấu trúc (destructure) channel chứa các channel thành một channel đơn giản — một kỹ thuật được gọi là bắc cầu các channel (bridging the channels) — thì điều này sẽ giúp consumer dễ dàng hơn nhiều trong việc tập trung vào vấn đề trước mắt. Đây là cách ta có thể đạt được điều đó:

```go
bridge := func(
	done <-chan interface{},
	chanStream <-chan <-chan interface{},
) <-chan interface{} {
	valStream := make(chan interface{}) // ①
	go func() {
		defer close(valStream)
		for { // ②
			var stream <-chan interface{}
			select {
			case maybeStream, ok := <-chanStream:
				if ok == false {
					return
				}
				stream = maybeStream
			case <-done:
				return
			}
			for val := range orDone(done, stream) { // ③
				select {
				case valStream <- val:
				case <-done:
				}
			}
		}
	}()
	return valStream
}
```

① Đây là channel sẽ trả về tất cả các giá trị từ `bridge`.

② Vòng lặp này chịu trách nhiệm lấy các channel ra khỏi `chanStream` và cung cấp chúng cho một vòng lặp lồng bên trong (nested loop) để sử dụng.

③ Vòng lặp này chịu trách nhiệm đọc các giá trị ra khỏi channel mà nó được cấp và lặp lại (repeat) những giá trị đó lên `valStream`. Khi stream mà ta đang lặp qua hiện tại bị đóng (closed), ta thoát ra khỏi vòng lặp thực hiện việc đọc từ channel này, và tiếp tục với lần lặp kế tiếp của vòng lặp, lựa chọn (select) channel để đọc. Điều này cung cấp cho ta một dòng (stream) giá trị không bị gián đoạn (unbroken).

Đây là đoạn code khá đơn giản. Bây giờ ta có thể dùng `bridge` để giúp trình bày một mặt tiền channel đơn (single-channel facade) phủ lên một channel chứa các channel. Đây là một ví dụ tạo ra một loạt 10 channel, mỗi channel có một phần tử được ghi vào, rồi truyền các channel này vào hàm `bridge`:

```go
genVals := func() <-chan <-chan interface{} {
	chanStream := make(chan (<-chan interface{}))
	go func() {
		defer close(chanStream)
		for i := 0; i < 10; i++ {
			stream := make(chan interface{}, 1)
			stream <- i
			close(stream)
			chanStream <- stream
		}
	}()
	return chanStream
}

for v := range bridge(nil, genVals()) {
	fmt.Printf("%v ", v)
}
```

Chạy đoạn này tạo ra:

```
0 1 2 3 4 5 6 7 8 9
```

Nhờ có `bridge`, ta có thể dùng channel chứa các channel từ bên trong một câu lệnh `range` duy nhất và tập trung vào logic vòng lặp của mình. Việc phá vỡ cấu trúc (destructure) channel chứa các channel được để lại cho đoạn code chuyên trách vấn đề này.


## Queuing (Xếp hàng)

Đôi khi việc bắt đầu nhận công việc cho pipeline (chuỗi xử lý) của bạn lại hữu ích, ngay cả khi pipeline chưa sẵn sàng nhận thêm. Quá trình này được gọi là queuing (xếp hàng).

Tất cả những gì điều này có nghĩa là: một khi stage (công đoạn) của bạn đã hoàn thành một phần công việc, nó lưu kết quả đó vào một vị trí tạm thời trong bộ nhớ để các stage khác có thể lấy ra sau, và stage của bạn không cần phải giữ một tham chiếu (reference) đến nó nữa. Trong mục "Channels" ở trang 64, chúng ta đã thảo luận về buffered channel (kênh có vùng đệm), một loại queue (hàng đợi), nhưng từ đó đến giờ chúng ta vẫn chưa thực sự sử dụng chúng nhiều—và điều này là có lý do.

Mặc dù việc đưa queuing vào hệ thống của bạn rất hữu ích, nó thường là một trong những kỹ thuật cuối cùng bạn nên dùng đến khi tối ưu hóa chương trình. Thêm queuing quá sớm có thể che giấu các vấn đề đồng bộ hóa (synchronization) như deadlock (bế tắc) và livelock (kẹt sống), và hơn nữa, khi chương trình của bạn dần tiến tới tính đúng đắn (correctness), bạn có thể nhận ra rằng mình cần nhiều hơn hoặc ít hơn queuing.

Vậy thì queuing tốt cho việc gì? Hãy bắt đầu trả lời câu hỏi đó bằng cách đề cập đến một trong những sai lầm phổ biến mà người ta hay mắc phải khi cố tinh chỉnh hiệu năng của một hệ thống: đưa các queue vào để cố gắng giải quyết các mối lo về hiệu năng. Queuing gần như sẽ không bao giờ tăng tốc tổng thời gian chạy (total runtime) của chương trình; nó chỉ cho phép chương trình hành xử khác đi.

Để hiểu tại sao, hãy cùng xem một pipeline đơn giản:

```go
done := make(chan interface{})
defer close(done)
zeros := take(done, 3, repeat(done, 0))
short := sleep(done, 1*time.Second, zeros)
long := sleep(done, 4*time.Second, short)
pipeline := long
```

Pipeline này nối với nhau bốn stage:

1. Một stage `repeat` tạo ra một luồng vô tận các số 0.
2. Một stage hủy (cancel) các stage trước đó sau khi nhìn thấy ba phần tử.
3. Một stage "short" (ngắn) ngủ (sleep) một giây.
4. Một stage "long" (dài) ngủ bốn giây.

Vì mục đích của ví dụ này, hãy giả định rằng stage 1 và 2 là tức thời (instantaneous), và hãy tập trung vào cách các stage có sleep ảnh hưởng đến thời gian chạy của pipeline.

Dưới đây là một bảng xem xét thời gian *t*, vòng lặp *i*, và còn bao lâu nữa thì stage long và stage short di chuyển sang giá trị tiếp theo của chúng.

| Time(t) | i | Long stage | Short stage |
|---------|---|------------|-------------|
| 0       | 0 |            | 1s          |
| 1       | 0 | 4s         | 1s          |
| 2       | 0 | 3s         | (blocked)   |
| 3       | 0 | 2s         | (blocked)   |
| 4       | 0 | 1s         | (blocked)   |
| 5       | 1 | 4s         | 1s          |
| 6       | 1 | 3s         | (blocked)   |
| 7       | 1 | 2s         | (blocked)   |
| 8       | 1 | 1s         | (blocked)   |
| 9       | 2 | 4s         | (close)     |
| 10      | 2 | 3s         |             |
| 11      | 2 | 2s         |             |
| 12      | 2 | 1s         |             |
| 13      | 3 | (close)    |             |


Bạn có thể thấy rằng pipeline (đường ống xử lý) này mất khoảng 13 giây để chạy. Short stage (giai đoạn ngắn) mất khoảng 9 giây để hoàn thành.

Điều gì sẽ xảy ra nếu chúng ta sửa pipeline để thêm vào một buffer (vùng đệm)? Hãy xem xét cùng pipeline đó với một buffer có kích thước 2 được đưa vào giữa long stage (giai đoạn dài) và short stage:

```go
done := make(chan interface{})
defer close(done)
zeros := take(done, 3, repeat(done, 0))
short := sleep(done, 1*time.Second, zeros)
buffer := buffer(done, 2, short)
// Buffers sends from short by 2
long := sleep(done, 4*time.Second, short)
pipeline := long
```

Đây là thời gian chạy:

| Time(t) | i | Long stage | Buffer | Short stage |
| --- | --- | --- | --- | --- |
| 0 | 0 | | 0/2 | 1s |
| 1 | 0 | 4s | 0/2 | 1s |
| 2 | 0 | 3s | 1/2 | 1s |
| 3 | 0 | 2s | 2/2 | (close) |
| 4 | 0 | 1s | 2/2 | |
| 5 | 1 | 4s | 1/2 | |
| 6 | 1 | 3s | 1/2 | |
| 7 | 1 | 2s | 1/2 | |
| 8 | 1 | 1s | 1/2 | |
| 9 | 2 | 4s | 0/2 | |
| 10 | 2 | 3s | 0/2 | |
| 11 | 2 | 2s | 0/2 | |
| 12 | 2 | 1s | 0/2 | |
| 13 | 3 | (close) | | |

Toàn bộ pipeline vẫn mất 13 giây! Nhưng hãy nhìn vào thời gian chạy của short stage. Nó hoàn thành chỉ sau 3 giây, thay vì 9 giây như trước đây. Chúng ta đã cắt giảm hai phần ba thời gian chạy của stage này! Nhưng nếu toàn bộ pipeline vẫn mất 13 giây để thực thi, thì điều này giúp ích gì cho chúng ta?

Thay vào đó, hãy hình dung pipeline sau đây:

```go
p := processRequest(done, acceptConnection(done, httpHandler))
```

Ở đây pipeline không thoát ra cho đến khi nó bị hủy (canceled), và stage đang chấp nhận các kết nối (connections) không ngừng chấp nhận kết nối cho đến khi pipeline bị hủy. Trong tình huống này, bạn sẽ không muốn các kết nối tới chương trình của mình bắt đầu bị time out (hết thời gian chờ) chỉ vì stage `processRequest` của bạn đang chặn (blocking) stage `acceptConnection`. Bạn muốn stage `acceptConnection` của mình được giải phóng khỏi trạng thái chặn (unblocked) càng nhiều càng tốt. Nếu không, người dùng chương trình của bạn có thể bắt đầu thấy các yêu cầu (requests) của họ bị từ chối hoàn toàn.

Vì vậy, câu trả lời cho câu hỏi của chúng ta về tính hữu ích của việc đưa vào một queue (hàng đợi) không phải là thời gian chạy của một trong các stage đã được giảm bớt, mà đúng hơn là khoảng thời gian mà nó ở trong trạng thái chặn (blocking) đã được giảm bớt. Điều này cho phép stage tiếp tục thực hiện công việc của nó. Trong ví dụ này, người dùng có thể sẽ trải nghiệm độ trễ (lag) trong các yêu cầu của họ, nhưng họ sẽ không bị từ chối dịch vụ hoàn toàn.


Theo cách này, công dụng thực sự của queue (hàng đợi) là decouple (tách rời) các stage (giai đoạn) sao cho thời gian chạy (runtime) của một stage không có ảnh hưởng gì đến thời gian chạy của stage khác. Việc tách rời các stage theo cách này sau đó lan tỏa (cascade) để làm thay đổi hành vi runtime của toàn bộ hệ thống, điều này có thể tốt hoặc xấu tùy thuộc vào hệ thống của bạn.

Tiếp theo chúng ta đến với câu hỏi về việc tuning (điều chỉnh) queuing (việc xếp hàng). Các queue nên được đặt ở đâu? Buffer size (kích thước bộ đệm) nên là bao nhiêu? Câu trả lời cho những câu hỏi này phụ thuộc vào bản chất của pipeline (đường ống) của bạn.

Hãy bắt đầu bằng việc phân tích những tình huống mà trong đó queuing có thể làm tăng hiệu năng (performance) tổng thể của hệ thống. Những tình huống áp dụng được duy nhất là:

- Nếu việc batching (gộp lô) các request trong một stage giúp tiết kiệm thời gian.
- Nếu các độ trễ (delay) trong một stage tạo ra một feedback loop (vòng phản hồi) vào hệ thống.

Một ví dụ của tình huống thứ nhất là một stage buffer (đệm) đầu vào trong một thứ gì đó nhanh hơn (ví dụ: bộ nhớ) so với nơi nó được thiết kế để gửi đến (ví dụ: ổ đĩa). Đây tất nhiên chính là toàn bộ mục đích của package `bufio` của Go. Dưới đây là một ví dụ minh họa một so sánh đơn giản giữa một buffered write (ghi có đệm) vào một queue so với một unbuffered write (ghi không đệm):

```go
func BenchmarkUnbufferedWrite(b *testing.B) {
    performWrite(b, tmpFileOrFatal())
}

func BenchmarkBufferedWrite(b *testing.B) {
    bufferredFile := bufio.NewWriter(tmpFileOrFatal())
    performWrite(b, bufio.NewWriter(bufferredFile))
}

func tmpFileOrFatal() *os.File {
    file, err := ioutil.TempFile("", "tmp")
    if err != nil {
        log.Fatal("error: %v", err)
    }
    return file
}

func performWrite(b *testing.B, writer io.Writer) {
    done := make(chan interface{})
    defer close(done)

    b.ResetTimer()
    for bt := range take(done, repeat(done, byte(0)), b.N) {
        writer.Write([]byte{bt.(byte)})
    }
}
```

```
go test -bench=. src/concurrency-patterns-in-go/queuing/buffering_test.go
```

Và đây là kết quả của việc chạy benchmark (phép đo hiệu năng) này:

```
BenchmarkUnbufferedWrite-8    500000     3969 ns/op
BenchmarkBufferedWrite-8     1000000     1356 ns/op
PASS
ok      command-line-arguments    3.398s
```

Đúng như dự đoán, buffered write nhanh hơn unbuffered write. Lý do là vì trong `bufio.Writer`, các lần ghi được queue (xếp hàng) lại bên trong vào một buffer cho đến khi một chunk (khối) đủ lớn đã được tích lũy, và sau đó chunk này được ghi ra. Quá trình này thường được gọi là chunking (chia khối), vì những lý do hiển nhiên.

Chunking nhanh hơn bởi vì `bytes.Buffer` phải grow (mở rộng) bộ nhớ đã cấp phát của nó để chứa các byte mà nó phải lưu trữ. Vì nhiều lý do khác nhau, việc mở rộng bộ nhớ là tốn kém; do đó, càng ít lần chúng ta phải mở rộng, thì toàn bộ hệ thống của chúng ta sẽ càng hoạt động hiệu quả hơn. Như vậy, queuing đã làm tăng hiệu năng của toàn bộ hệ thống của chúng ta.

Đây chỉ là một ví dụ đơn giản về chunking trong bộ nhớ (in-memory), nhưng bạn có thể gặp chunking thường xuyên trong thực tế. Thông thường, bất cứ khi nào việc thực hiện một thao tác đòi hỏi một overhead (chi phí phụ trội), chunking có thể làm tăng hiệu năng hệ thống. Một vài ví dụ về điều này là mở các database transaction (giao dịch cơ sở dữ liệu), tính toán message checksum (tổng kiểm tra thông điệp), và cấp phát không gian liền kề (contiguous space).

Ngoài chunking ra, queuing cũng có thể giúp ích nếu thuật toán của bạn có thể được tối ưu hóa bằng cách hỗ trợ lookbehind (nhìn lại phía sau), hoặc ordering (sắp xếp thứ tự).

Tình huống thứ hai, nơi một độ trễ trong một stage gây ra nhiều đầu vào hơn vào pipeline, thì khó phát hiện hơn một chút, nhưng cũng quan trọng hơn vì nó có thể dẫn đến một sự sụp đổ mang tính hệ thống của các hệ thống upstream (thượng nguồn) của bạn.

Ý tưởng này thường được gọi là negative feedback loop (vòng phản hồi tiêu cực), downward-spiral (xoáy đi xuống), hoặc thậm chí là death-spiral (xoáy chết chóc). Lý do là vì tồn tại một recurrent relation (quan hệ truy hồi) giữa pipeline và các hệ thống upstream của nó; tốc độ mà các stage hoặc hệ thống upstream gửi các request mới được liên kết bằng cách nào đó với mức độ hiệu quả của pipeline.

Nếu hiệu suất của pipeline tụt xuống dưới một ngưỡng tới hạn (critical threshold) nhất định, các hệ thống nằm upstream của pipeline bắt đầu tăng các đầu vào của chúng vào pipeline, điều này khiến pipeline mất thêm hiệu suất, và death-spiral bắt đầu. Nếu không có một loại cơ chế fail-safe (an toàn dự phòng) nào đó, hệ thống đang sử dụng pipeline sẽ không bao giờ phục hồi.

Bằng cách đưa vào một queue ở lối vào (entrance) của pipeline, bạn có thể phá vỡ feedback loop với cái giá là tạo ra lag (độ trễ) cho các request. Từ góc nhìn của bên gọi (caller) vào pipeline, request có vẻ như đang được xử lý, nhưng mất rất nhiều thời gian. Miễn là caller không bị time out (hết thời gian chờ), pipeline của bạn sẽ vẫn ổn định. Nếu caller thực sự bị time out, bạn cần phải chắc chắn rằng bạn hỗ trợ một loại kiểm tra mức độ sẵn sàng (readiness) nào đó khi dequeue (lấy ra khỏi hàng đợi). Nếu bạn không làm vậy, bạn có thể vô tình tạo ra một feedback loop bằng cách xử lý những request đã chết (dead request), qua đó làm giảm hiệu suất của pipeline của bạn.

> **Bạn đã bao giờ chứng kiến một Death-Spiral chưa?**
>
> Nếu bạn từng cố gắng truy cập một hệ thống nóng hổi mới nào đó khi nó vừa mới ra mắt (ví dụ: các máy chủ game mới, các website cho các đợt ra mắt sản phẩm, v.v.), và trang web cứ liên tục bị sập (bouncing) bất chấp những nỗ lực hết mình của nhà phát triển, thì xin chúc mừng! Bạn có khả năng đã chứng kiến một negative feedback loop.
>
> Không tránh khỏi, đội ngũ phát triển thử những thứ khác nhau cho đến khi một người nào đó nhận ra rằng họ cần một queue, và một queue được triển khai một cách vội vàng.
>
> Rồi thì các khách hàng bắt đầu phàn nàn về thời gian xếp hàng (queue times)!

Vậy từ các ví dụ của chúng ta, ta có thể bắt đầu thấy một pattern (khuôn mẫu) xuất hiện; queuing nên được triển khai hoặc là:

- Ở lối vào (entrance) của pipeline của bạn.
- Trong các stage mà ở đó batching sẽ dẫn đến hiệu suất cao hơn.

Bạn có thể bị cám dỗ để thêm queuing ở những nơi khác — ví dụ: sau một stage tốn kém về mặt tính toán — nhưng hãy tránh sự cám dỗ đó! Như chúng ta đã học, chỉ có một vài tình huống mà ở đó queuing sẽ làm giảm thời gian chạy của pipeline của bạn, và việc rải rác queuing trong một nỗ lực để né tránh điều này có thể gây ra những hậu quả thảm khốc.

Điều này thoạt đầu không trực quan; để hiểu tại sao, chúng ta phải bàn về throughput (thông lượng) của pipeline. Đừng lo, nó không khó đến thế đâu, và nó cũng sẽ giúp chúng ta trả lời câu hỏi làm thế nào để xác định queue của chúng ta nên lớn cỡ nào.

Trong lý thuyết queuing (queuing theory), có một định luật mà — với đủ lượng lấy mẫu (sampling) — dự đoán được throughput của pipeline của bạn. Nó được gọi là Little's Law (Định luật Little), và bạn chỉ cần biết một vài điều để hiểu và tận dụng được nó.

Trước hết hãy định nghĩa Little's Law bằng đại số. Nó thường được biểu diễn dưới dạng: L=λW, trong đó:

- L = số lượng đơn vị (unit) trung bình trong hệ thống.
- λ = tốc độ đến (arrival rate) trung bình của các đơn vị.
- W = thời gian trung bình một đơn vị ở lại trong hệ thống.

Phương trình này chỉ áp dụng cho cái gọi là các hệ thống ổn định (stable system). Trong một pipeline, một hệ thống ổn định là một hệ thống mà ở đó tốc độ công việc đi vào pipeline, hay ingress (lượng vào), bằng với tốc độ mà nó thoát ra khỏi hệ thống, hay egress (lượng ra). Nếu tốc độ ingress vượt quá tốc độ egress, hệ thống của bạn không ổn định và đã rơi vào một death-spiral. Nếu tốc độ ingress nhỏ hơn tốc độ egress, bạn vẫn có một hệ thống không ổn định, nhưng tất cả những gì đang xảy ra là tài nguyên của bạn không được tận dụng hết. Không phải là tình huống tệ nhất trên đời, nhưng có lẽ bạn sẽ quan tâm đến điều này nếu sự sử dụng dưới mức (underutilization) được tìm thấy trên một quy mô rộng lớn (ví dụ: các cluster hay các trung tâm dữ liệu).

Vậy hãy giả sử rằng pipeline của chúng ta ổn định. Nếu chúng ta muốn giảm W, thời gian trung bình một đơn vị ở lại trong hệ thống, đi một thừa số (factor) là n, chúng ta chỉ có một lựa chọn: giảm số lượng đơn vị trung bình trong hệ thống: L/n = λ * W/n. Và chúng ta chỉ có thể giảm số lượng đơn vị trung bình trong hệ thống nếu chúng ta tăng tốc độ egress. Cũng hãy để ý rằng nếu chúng ta thêm các queue vào các stage của mình, chúng ta đang làm tăng L, điều này hoặc là làm tăng tốc độ đến của các đơn vị (nL = nλ * W) hoặc làm tăng thời gian trung bình một đơn vị ở lại trong hệ thống (nL = λ * nW). Thông qua Little's Law, chúng ta đã chứng minh rằng queuing sẽ không giúp làm giảm lượng thời gian dành ra trong một hệ thống.

Cũng hãy để ý rằng vì chúng ta đang quan sát pipeline của mình như một tổng thể, việc giảm W đi một thừa số là n được phân bổ ra khắp tất cả các stage của pipeline. Trong trường hợp của chúng ta, Little's Law thực ra nên được định nghĩa như thế này:

L = λΣ<sub>i</sub>W<sub>i</sub>

Đó là một cách khác để nói rằng pipeline của bạn sẽ chỉ nhanh bằng stage chậm nhất của bạn mà thôi. Hãy tối ưu hóa không phân biệt!

Vậy là Little's Law thật gọn gàng! Phương trình đơn giản này mở ra đủ mọi cách để phân tích pipeline của chúng ta. Hãy dùng nó để đặt ra một số câu hỏi thú vị. Trong quá trình phân tích của mình, hãy giả sử pipeline của chúng ta có ba stage.

Hãy thử và xác định pipeline của chúng ta có thể xử lý bao nhiêu request mỗi giây. Hãy giả sử chúng ta bật sampling trên pipeline của mình và phát hiện ra rằng 1 request (r) mất khoảng 1 giây để đi hết qua pipeline. Hãy cắm những con số đó vào!

3r = λr/s * 1s
3r/s = λr/s
λr/s = 3r/s

Chúng ta đặt L bằng 3 vì mỗi stage trong pipeline của chúng ta đang xử lý một request. Sau đó chúng ta đặt W bằng 1 giây, làm một chút đại số, và voilà! Trong pipeline này, chúng ta có thể xử lý ba request mỗi giây.

Còn về việc xác định queue của chúng ta cần lớn cỡ nào để xử lý một số lượng request mong muốn thì sao? Little's Law có thể giúp chúng ta trả lời điều đó không?

Giả sử việc lấy mẫu của chúng ta cho thấy rằng một request mất 1 ms để xử lý. Queue của chúng ta sẽ phải có kích thước bao nhiêu để xử lý 100.000 request mỗi giây? Một lần nữa, hãy cắm các con số vào!

Lr-3r = 100,000r/s * 0.0001s
Lr-3r = 10r
Lr = 7r

Một lần nữa, pipeline của chúng ta có ba stage, nên chúng ta sẽ giảm L đi 3. Chúng ta đặt λ bằng 100.000 r/s, và phát hiện ra rằng nếu chúng ta muốn tiếp nhận từng đó request, queue của chúng ta nên có một capacity (sức chứa) bằng 7. Hãy nhớ rằng khi bạn tăng queue size, công việc của bạn sẽ mất nhiều thời gian hơn để đi hết qua hệ thống! Bạn thực chất đang đánh đổi mức độ sử dụng hệ thống (system utilization) để lấy lag.

Một điều mà Little's Law không thể cung cấp cái nhìn sâu sắc nào là việc xử lý sự cố (handling failure). Hãy ghi nhớ rằng nếu vì một lý do nào đó pipeline của bạn panic (hoảng loạn/sụp đổ), bạn sẽ mất tất cả các request trong queue của bạn. Đây có thể là điều cần phải đề phòng nếu việc tái tạo lại các request là khó khăn hoặc sẽ không xảy ra. Để giảm thiểu điều này, bạn có thể hoặc là giữ queue size bằng không, hoặc bạn có thể chuyển sang một persistent queue (hàng đợi bền vững), tức đơn giản là một queue được lưu giữ (persist) ở đâu đó để có thể được đọc lại sau này nếu nhu cầu phát sinh.

Queuing có thể hữu ích trong hệ thống của bạn, nhưng vì sự phức tạp của nó, nó thường là một trong những tối ưu hóa cuối cùng mà tôi sẽ đề xuất triển khai.


## The context Package (Gói context)

Như chúng ta đã thấy, trong các chương trình concurrent (đồng thời) thường cần phải preempt (chen ngang/ngắt trước) các thao tác vì timeout (hết thời gian chờ), cancellation (hủy bỏ), hoặc do một bộ phận khác của hệ thống bị lỗi. Chúng ta đã xem xét idiom (lối viết quen thuộc) là tạo ra một done channel, chảy xuyên suốt chương trình của bạn và hủy mọi thao tác concurrent đang blocking (bị chặn). Cách này hoạt động tốt, nhưng nó cũng có phần hạn chế.

Sẽ rất hữu ích nếu chúng ta có thể truyền đạt thêm thông tin đi kèm bên cạnh thông báo đơn giản để hủy: tại sao việc cancellation lại xảy ra, hoặc liệu hàm của chúng ta có một deadline (hạn chót) mà nó cần phải hoàn thành trước hay không.

Hóa ra nhu cầu bọc một done channel cùng với thông tin này lại rất phổ biến trong các hệ thống có kích thước bất kỳ, và vì vậy các tác giả của Go đã quyết định tạo ra một pattern (mẫu thiết kế) chuẩn để làm việc đó. Ban đầu nó khởi đầu như một thử nghiệm sống bên ngoài thư viện chuẩn, nhưng đến Go 1.7, gói context đã được đưa vào thư viện chuẩn, biến nó thành một idiom chuẩn của Go cần cân nhắc khi làm việc với mã concurrent.

Nếu chúng ta hé nhìn vào gói context, ta thấy nó rất đơn giản:

```go
var Canceled = errors.New("context canceled")
var DeadlineExceeded error = deadlineExceededError{}

type CancelFunc
type Context

func Background() Context
func TODO() Context
func WithCancel(parent Context) (ctx Context, cancel CancelFunc)
func WithDeadline(parent Context, deadline time.Time) (Context, CancelFunc)
func WithTimeout(parent Context, timeout time.Duration) (Context, CancelFunc)
func WithValue(parent Context, key, val interface{}) Context
```

Chúng ta sẽ quay lại với các kiểu (type) và hàm này một chút nữa, nhưng bây giờ hãy tập trung vào kiểu Context. Đây là kiểu sẽ chảy xuyên suốt hệ thống của bạn, rất giống cách mà một done channel làm. Nếu bạn dùng gói context, mỗi hàm nằm phía dưới (downstream) lời gọi concurrent cấp cao nhất của bạn sẽ nhận một Context làm đối số (argument) đầu tiên của nó. Kiểu này trông như sau:

```go
type Context interface {

    // Deadline trả về thời điểm khi công việc được thực hiện thay mặt
    // cho context này nên bị hủy. Deadline trả về ok==false khi không có
    // deadline nào được đặt. Các lần gọi Deadline liên tiếp trả về cùng
    // một kết quả.
    Deadline() (deadline time.Time, ok bool)

    // Done trả về một channel sẽ bị đóng khi công việc được thực hiện thay mặt
    // cho context này nên bị hủy. Done có thể trả về nil nếu context này
    // không bao giờ có thể bị hủy. Các lần gọi Done liên tiếp trả về
    // cùng một giá trị.
    Done() <-chan struct{}

    // Err trả về một giá trị error khác nil sau khi Done bị đóng. Err
    // trả về Canceled nếu context bị hủy hoặc
    // DeadlineExceeded nếu deadline của context đã qua. Không có giá trị
    // nào khác cho Err được định nghĩa. Sau khi Done bị đóng, các lần gọi
    // Err liên tiếp trả về cùng một giá trị.
    Err() error

    // Value trả về giá trị gắn với context này theo key,
    // hoặc nil nếu không có giá trị nào gắn với key. Các lần gọi
    // Value liên tiếp với cùng một key trả về cùng một kết quả.
    Value(key interface{}) interface{}
}
```

Cái này trông cũng khá đơn giản. Có một phương thức (method) Done trả về một channel sẽ bị đóng khi hàm của chúng ta sẽ bị preempt (ngắt trước). Cũng có một vài phương thức mới, nhưng dễ hiểu: một hàm Deadline để chỉ ra liệu một goroutine có bị hủy sau một thời điểm nhất định hay không, và một phương thức Err sẽ trả về giá trị khác nil nếu goroutine đã bị hủy. Nhưng phương thức Value thì trông hơi lạc lõng. Nó để làm gì vậy?

Các tác giả của Go nhận thấy rằng một trong những công dụng chính của goroutine là các chương trình phục vụ các request (yêu cầu). Thông thường trong các chương trình này, thông tin riêng cho từng request cần được truyền đi kèm bên cạnh thông tin về việc preemption (ngắt trước). Đây chính là mục đích của hàm Value. Chúng ta sẽ nói thêm về điều này một chút nữa, nhưng bây giờ chúng ta chỉ cần biết rằng gói context phục vụ hai mục đích chính:

- Cung cấp một API để hủy các nhánh trong call-graph (đồ thị lời gọi) của bạn.
- Cung cấp một "túi dữ liệu" (data-bag) để vận chuyển dữ liệu thuộc phạm vi của request (request-scoped data) đi xuyên qua call-graph của bạn.

Hãy tập trung vào khía cạnh thứ nhất: cancellation.

Như chúng ta đã học trong mục "Preventing Goroutine Leaks" (Ngăn chặn rò rỉ goroutine) ở trang 90, cancellation trong một hàm có ba khía cạnh:

- Một goroutine cha có thể muốn hủy nó.
- Một goroutine có thể muốn hủy các goroutine con của nó.
- Bất kỳ thao tác blocking nào bên trong một goroutine cần phải có khả năng bị preempt (preemptable) để nó có thể bị hủy.

Gói context giúp quản lý cả ba điều này.

Như chúng ta đã đề cập, kiểu Context sẽ là đối số đầu tiên của hàm của bạn. Nếu bạn nhìn vào các phương thức trên interface Context, bạn sẽ thấy không có gì hiện diện có thể làm thay đổi (mutate) trạng thái của cấu trúc bên dưới. Hơn nữa, không có gì cho phép hàm đang nhận Context hủy nó. Điều này bảo vệ các hàm nằm phía trên trong call stack (ngăn xếp lời gọi) khỏi việc các goroutine con hủy context. Kết hợp với phương thức Done, vốn cung cấp một done channel, điều này cho phép kiểu Context quản lý cancellation một cách an toàn từ phía các bậc tiền bối (antecedents) của nó.

Điều này làm nảy sinh một câu hỏi: nếu một Context là bất biến (immutable), thì làm thế nào chúng ta tác động đến hành vi của các cancellation trong những hàm nằm dưới hàm hiện tại trong call stack?

Đây chính là chỗ các hàm trong gói context trở nên quan trọng. Hãy xem qua một vài hàm trong số chúng thêm một lần nữa để làm mới trí nhớ của chúng ta:

```go
func WithCancel(parent Context) (ctx Context, cancel CancelFunc)
func WithDeadline(parent Context, deadline time.Time) (Context, CancelFunc)
func WithTimeout(parent Context, timeout time.Duration) (Context, CancelFunc)
```

Hãy chú ý rằng tất cả các hàm này đều nhận vào một Context và cũng trả về một Context. Một số trong chúng còn nhận vào các đối số khác như deadline và timeout. Tất cả các hàm này đều tạo ra các thực thể (instance) mới của một Context với các tùy chọn tương ứng với các hàm đó.

WithCancel trả về một Context mới sẽ đóng done channel của nó khi hàm cancel được trả về được gọi. WithDeadline trả về một Context mới sẽ đóng done channel của nó khi đồng hồ của máy vượt qua deadline đã cho. WithTimeout trả về một Context mới sẽ đóng done channel của nó sau khoảng thời gian timeout đã cho.

Nếu hàm của bạn cần hủy các hàm nằm dưới nó trong call-graph theo một cách nào đó, nó sẽ gọi một trong các hàm này và truyền vào Context mà nó đã được trao, rồi truyền Context được trả về cho các goroutine con của nó. Nếu hàm của bạn không cần sửa đổi hành vi cancellation, thì hàm chỉ đơn giản chuyển tiếp Context mà nó đã được trao.

Theo cách này, các tầng lớp kế tiếp của call-graph có thể tạo ra một Context phù hợp với nhu cầu của chúng mà không ảnh hưởng đến các tầng cha của chúng. Điều này cung cấp một giải pháp rất dễ kết hợp (composable) và thanh lịch cho việc làm thế nào để quản lý các nhánh của call-graph của bạn.

Theo tinh thần đó, các thực thể của một Context được thiết kế để chảy xuyên suốt call-graph của chương trình. Trong một mô hình hướng đối tượng (object-oriented paradigm), việc lưu trữ các tham chiếu (reference) đến dữ liệu thường được dùng dưới dạng các biến thành viên (member variable) là chuyện phổ biến, nhưng điều quan trọng là không làm điều này với các thực thể của context.Context. Các thực thể của context.Context có thể trông tương đương nhau khi nhìn từ bên ngoài, nhưng bên trong chúng có thể thay đổi ở mỗi stack-frame (khung ngăn xếp). Vì lý do này, điều quan trọng là luôn truyền các thực thể của Context vào trong các hàm của bạn. Bằng cách này, các hàm sẽ có Context dành cho chính nó, chứ không phải Context dành cho một stack-frame ở N tầng phía trên trong ngăn xếp.

Ở đỉnh trên cùng của call-graph bất đồng bộ (asynchronous) của bạn, mã của bạn có lẽ sẽ chưa được truyền vào một Context nào. Để bắt đầu chuỗi này, gói context cung cấp cho bạn hai hàm để tạo ra các thực thể Context rỗng:

```go
func Background() Context
func TODO() Context
```

Background chỉ đơn giản trả về một Context rỗng. TODO không được dành để dùng trong môi trường sản xuất (production), nhưng cũng trả về một Context rỗng; mục đích dự kiến của TODO là làm chỗ giữ chỗ (placeholder) cho khi bạn không biết nên dùng Context nào, hoặc nếu bạn kỳ vọng mã của mình sẽ được cung cấp một Context, nhưng đoạn mã ở thượng nguồn (upstream) chưa cung cấp một cái nào.

Vậy hãy đem tất cả những điều này ra sử dụng. Hãy xem một ví dụ sử dụng pattern done channel, và xem chúng ta có thể thu được những lợi ích gì từ việc chuyển sang dùng gói context. Dưới đây là một chương trình in ra một lời chào (greeting) và một lời tạm biệt (farewell) một cách concurrent:

```go
func main() {
    var wg sync.WaitGroup
    done := make(chan interface{})
    defer close(done)

    wg.Add(1)
    go func() {
        defer wg.Done()
        if err := printGreeting(done); err != nil {
            fmt.Printf("%v", err)
            return
        }
    }()

    wg.Add(1)
    go func() {
        defer wg.Done()
        if err := printFarewell(done); err != nil {
            fmt.Printf("%v", err)
            return
        }
    }()

    wg.Wait()
}

func printGreeting(done <-chan interface{}) error {
    greeting, err := genGreeting(done)
    if err != nil {
        return err
    }
    fmt.Printf("%s world!\n", greeting)
    return nil
}

func printFarewell(done <-chan interface{}) error {
    farewell, err := genFarewell(done)
    if err != nil {
        return err
    }
    fmt.Printf("%s world!\n", farewell)
    return nil
}

func genGreeting(done <-chan interface{}) (string, error) {
    switch locale, err := locale(done); {
    case err != nil:
        return "", err
    case locale == "EN/US":
        return "hello", nil
    }
    return "", fmt.Errorf("unsupported locale")
}

func genFarewell(done <-chan interface{}) (string, error) {
    switch locale, err := locale(done); {
    case err != nil:
        return "", err
    case locale == "EN/US":
        return "goodbye", nil
    }
    return "", fmt.Errorf("unsupported locale")
}

func locale(done <-chan interface{}) (string, error) {
    select {
    case <-done:
        return "", fmt.Errorf("canceled")
    case <-time.After(1*time.Minute):
    }
    return "EN/US", nil
}
```

Chạy đoạn mã này tạo ra:

```
goodbye world!
hello world!
```

Bỏ qua race condition (tình trạng tranh chấp — chúng ta có thể nhận được lời tạm biệt trước cả khi được chào!), chúng ta có thể thấy rằng mình có hai nhánh của chương trình đang chạy concurrent. Chúng ta đã thiết lập phương pháp preemption chuẩn bằng cách tạo ra một done channel và truyền nó xuống xuyên qua call-graph. Nếu chúng ta đóng done channel tại bất kỳ điểm nào trong main, cả hai nhánh sẽ bị hủy.

Bằng cách giới thiệu các goroutine trong main, chúng ta đã mở ra khả năng kiểm soát chương trình này theo một vài cách khác nhau và thú vị. Có thể chúng ta muốn genGreeting bị timeout nếu nó mất quá nhiều thời gian. Có thể chúng ta không muốn genFarewell gọi locale nếu chúng ta biết rằng cha của nó sắp sửa bị hủy. Ở mỗi stack-frame, một hàm có thể tác động đến toàn bộ phần call stack nằm dưới nó.

Sử dụng pattern done channel, chúng ta có thể đạt được điều này bằng cách bọc done channel đến (incoming) trong các done channel khác và rồi return nếu bất kỳ cái nào trong số chúng kích hoạt (fire), nhưng chúng ta sẽ không có được thông tin bổ sung về deadline và error mà một Context mang lại cho chúng ta.

Để việc so sánh pattern done channel với việc sử dụng gói context được dễ dàng hơn, hãy biểu diễn chương trình này dưới dạng một cây (tree). Mỗi nút (node) trong cây biểu diễn một lần gọi (invocation) của một hàm.


Hãy sửa đổi chương trình của chúng ta để dùng package context thay vì một done channel. Bởi vì giờ đây chúng ta có sự linh hoạt của một `context.Context`, ta có thể đưa vào một kịch bản thú vị.

Giả sử rằng `genGreeting` chỉ muốn đợi một giây trước khi từ bỏ lời gọi đến `locale` — một timeout (thời gian chờ tối đa) một giây. Chúng ta cũng muốn xây dựng một chút logic thông minh vào `main`. Nếu `printGreeting` không thành công, ta cũng muốn hủy lời gọi đến `printFarewell`. Suy cho cùng, sẽ chẳng hợp lý gì nếu nói lời tạm biệt khi ta còn chưa nói lời chào!

Việc hiện thực điều này với package context thật đơn giản:

```go
func main() {
	var wg sync.WaitGroup
	ctx, cancel := context.WithCancel(context.Background())
	defer cancel()

	wg.Add(1)
	go func() {
		defer wg.Done()
		if err := printGreeting(ctx); err != nil {
			fmt.Printf("cannot print greeting: %v\n", err)
			cancel() // ②
		}
	}()

	wg.Add(1)
	go func() {
		defer wg.Done()
		if err := printFarewell(ctx); err != nil {
			fmt.Printf("cannot print farewell: %v\n", err)
		}
	}()

	wg.Wait()
}

func printGreeting(ctx context.Context) error {
	greeting, err := genGreeting(ctx)
	if err != nil {
		return err
	}
	fmt.Printf("%s world!\n", greeting)
	return nil
}

func printFarewell(ctx context.Context) error {
	farewell, err := genFarewell(ctx)
	if err != nil {
		return err
	}
	fmt.Printf("%s world!\n", farewell)
	return nil
}

func genGreeting(ctx context.Context) (string, error) {
	ctx, cancel := context.WithTimeout(ctx, 1*time.Second) // ③
	defer cancel()

	switch locale, err := locale(ctx); {
	case err != nil:
		return "", err // ④
	case locale == "EN/US":
		return "hello", nil
	}
	return "", fmt.Errorf("unsupported locale")
}

func genFarewell(ctx context.Context) (string, error) {
	switch locale, err := locale(ctx); {
	case err != nil:
		return "", err
	case locale == "EN/US":
		return "goodbye", nil
	}
	return "", fmt.Errorf("unsupported locale")
}

func locale(ctx context.Context) (string, error) {
	select {
	case <-ctx.Done():
		return "", ctx.Err()
	case <-time.After(1 * time.Minute):
	}
	return "EN/US", nil
}
```

- ① Ở đây `main` tạo một `Context` mới với `context.Background()` và bọc nó bằng `context.WithCancel` để cho phép việc hủy (cancellation).
- ② Trên dòng này, `main` sẽ hủy `Context` nếu có một lỗi được trả về từ `printGreeting`.
- ③ Ở đây `genGreeting` bọc `Context` của nó bằng `context.WithTimeout`. Điều này sẽ tự động hủy `Context` được trả về sau 1 giây, qua đó hủy mọi tiến trình con (children) mà nó truyền `Context` vào, cụ thể là `locale`.
- ④ Dòng này trả về lý do vì sao `Context` bị hủy. Lỗi này sẽ nổi (bubble) lên tận `main`, điều này sẽ gây ra việc hủy ở ②.

Đây là kết quả khi chạy đoạn code này:

```
cannot print greeting: context deadline exceeded
cannot print farewell: context canceled
```

Hãy dùng call-graph (đồ thị lời gọi) của chúng ta để hiểu chuyện gì đang diễn ra. Các con số ở đây tương ứng với các callout (chú thích từng dòng code) trong ví dụ phía trước.

_(Hình 4-26: call-graph của chương trình. `main` gọi `printGreeting` và `printFarewell`. `printGreeting` gọi `genGreeting`, vốn áp một timeout 1 giây ③ rồi gọi `locale`; khi `locale` quá hạn, lỗi được trả về ④ và nổi lên tới `main`, khiến `main` hủy ② toàn bộ call-graph bên dưới `printFarewell`. `printFarewell` gọi `genFarewell`, vốn cũng gọi `locale`. ① ghi nhận nơi `Context` gốc được tạo và bọc.)_

Chúng ta có thể thấy từ output rằng hệ thống hoạt động hoàn hảo. Vì ta bảo đảm `locale` mất ít nhất một phút để chạy, lời gọi của chúng ta trong `genGreeting` sẽ luôn luôn bị timeout, điều này có nghĩa là `main` sẽ luôn hủy call-graph bên dưới `printFarewell`.

Hãy để ý cách `genGreeting` có thể dựng lên một `context.Context` tùy chỉnh để đáp ứng nhu cầu của nó mà không phải tác động đến `Context` của tiến trình cha (parent). Nếu `genGreeting` trả về thành công, và `printGreeting` cần thực hiện một lời gọi khác, nó có thể làm vậy mà không làm rò rỉ thông tin về cách `genGreeting` đã hoạt động. Tính khả kết hợp (composability) này cho phép bạn viết các hệ thống lớn mà không trộn lẫn các mối quan tâm (concerns) khắp call-graph của mình.

Chúng ta có thể tạo thêm một cải tiến nữa trên chương trình này: vì ta biết `locale` mất khoảng một phút để chạy, trong `locale` ta có thể kiểm tra xem liệu mình có được giao một deadline (hạn chót) hay không, và nếu có, thì liệu ta có đáp ứng được nó không. Ví dụ này minh họa việc dùng phương thức `Deadline` của `context.Context` để làm điều đó:

```go
func main() {
	var wg sync.WaitGroup
	ctx, cancel := context.WithCancel(context.Background())
	defer cancel()

	wg.Add(1)
	go func() {
		defer wg.Done()
		if err := printGreeting(ctx); err != nil {
			fmt.Printf("cannot print greeting: %v\n", err)
			cancel()
		}
	}()

	wg.Add(1)
	go func() {
		defer wg.Done()
		if err := printFarewell(ctx); err != nil {
			fmt.Printf("cannot print farewell: %v\n", err)
		}
	}()

	wg.Wait()
}

func printGreeting(ctx context.Context) error {
	greeting, err := genGreeting(ctx)
	if err != nil {
		return err
	}
	fmt.Printf("%s world!\n", greeting)
	return nil
}

func printFarewell(ctx context.Context) error {
	farewell, err := genFarewell(ctx)
	if err != nil {
		return err
	}
	fmt.Printf("%s world!\n", farewell)
	return nil
}

func genGreeting(ctx context.Context) (string, error) {
	ctx, cancel := context.WithTimeout(ctx, 1*time.Second)
	defer cancel()

	switch locale, err := locale(ctx); {
	case err != nil:
		return "", err
	case locale == "EN/US":
		return "hello", nil
	}
	return "", fmt.Errorf("unsupported locale")
}

func genFarewell(ctx context.Context) (string, error) {
	switch locale, err := locale(ctx); {
	case err != nil:
		return "", err
	case locale == "EN/US":
		return "goodbye", nil
	}
	return "", fmt.Errorf("unsupported locale")
}

func locale(ctx context.Context) (string, error) {
	if deadline, ok := ctx.Deadline(); ok { // ①
		if deadline.Sub(time.Now().Add(1*time.Minute)) <= 0 {
			return "", context.DeadlineExceeded
		}
	}

	select {
	case <-ctx.Done():
		return "", ctx.Err()
	case <-time.After(1 * time.Minute):
	}
	return "EN/US", nil
}
```

- ① Ở đây ta kiểm tra xem liệu `Context` của mình có cung cấp một deadline hay không. Nếu có, và đồng hồ của hệ thống đã chạy vượt quá deadline đó, ta đơn giản trả về với một lỗi đặc biệt được định nghĩa trong package context, `DeadlineExceeded`.

Mặc dù sự khác biệt trong lần lặp này của chương trình là nhỏ, nó cho phép hàm `locale` thất bại nhanh (fail fast). Trong những chương trình mà việc gọi đến phần chức năng tiếp theo có thể có chi phí cao, điều này có thể tiết kiệm được một lượng thời gian đáng kể, nhưng chí ít nó cũng cho phép hàm thất bại ngay lập tức thay vì phải đợi cho đến khi timeout thực sự xảy ra. Cái bẫy duy nhất là bạn phải có chút ý niệm về việc call-graph cấp dưới (subordinate) của mình sẽ mất bao lâu — một bài tập có thể rất khó.

Điều này đưa chúng ta đến nửa còn lại của những gì package context cung cấp: một túi dữ liệu (data-bag) để một `Context` lưu trữ và truy xuất dữ liệu có phạm vi theo request (request-scoped data). Hãy nhớ rằng thường thì khi một hàm tạo một goroutine và `Context`, nó đang khởi động một tiến trình sẽ phục vụ các request, và các hàm nằm sâu hơn dưới stack có thể cần thông tin về request. Đây là một ví dụ về cách lưu trữ dữ liệu bên trong `Context`, và cách truy xuất nó:

```go
func main() {
	ProcessRequest("jane", "abc123")
}

func ProcessRequest(userID, authToken string) {
	ctx := context.WithValue(context.Background(), "userID", userID)
	ctx = context.WithValue(ctx, "authToken", authToken)
	HandleResponse(ctx)
}

func HandleResponse(ctx context.Context) {
	fmt.Printf(
		"handling response for %v (%v)",
		ctx.Value("userID"),
		ctx.Value("authToken"),
	)
}
```

Đoạn này tạo ra:

```
handling response for jane (abc123)
```


Khá đơn giản. Những điều kiện ràng buộc duy nhất là:

- Key (khóa) mà bạn dùng phải thỏa mãn khái niệm "khả so sánh" (comparability) của Go; tức là các toán tử so sánh `==` và `!=` cần trả về kết quả đúng khi được sử dụng.
- Các value (giá trị) trả về phải an toàn khi truy cập từ nhiều goroutine.

Vì cả key lẫn value của `Context` đều được định nghĩa là `interface{}`, chúng ta mất đi tính an toàn về kiểu (type-safety) của Go khi cố lấy ra các giá trị. Key có thể thuộc một kiểu khác, hoặc khác đôi chút so với key mà chúng ta cung cấp. Value có thể thuộc một kiểu khác với kiểu chúng ta mong đợi. Vì những lý do này, các tác giả của Go khuyến nghị bạn tuân theo một vài quy tắc khi lưu trữ và lấy value từ một `Context`.

Thứ nhất, họ khuyến nghị bạn định nghĩa một kiểu key (key-type) tùy chỉnh trong package của bạn. Miễn là các package khác cũng làm như vậy, điều này ngăn được các va chạm (collision) bên trong `Context`. Để nhắc lại lý do tại sao, hãy cùng xem một chương trình ngắn cố lưu các key vào một map mà các key đó có kiểu khác nhau, nhưng có cùng giá trị nền (underlying value):

```go
type foo int
type bar int
m := make(map[interface{}]int)
m[foo(1)] = 1
m[bar(1)] = 2
fmt.Printf("%v", m)
```

Đoạn này sinh ra:

```
map[1:1 1:2]
```

Bạn có thể thấy rằng mặc dù các giá trị nền là như nhau, thông tin về kiểu khác nhau đã phân biệt chúng bên trong một map. Vì kiểu bạn định nghĩa cho các key của package mình là không được export (unexported), các package khác không thể xung đột với các key mà bạn tạo ra bên trong package của mình.

Vì chúng ta không export các key dùng để lưu trữ dữ liệu, nên chúng ta buộc phải export các hàm để lấy dữ liệu ra cho mình. Cách này hóa ra rất hợp lý, vì nó cho phép những bên tiêu thụ (consumer) dữ liệu này dùng các hàm tĩnh (static), an toàn về kiểu (type-safe).

Khi bạn ghép tất cả những điều này lại với nhau, bạn sẽ có thứ gì đó giống như ví dụ sau:

```go
func main() {
	ProcessRequest("jane", "abc123")
}

type ctxKey int

const (
	ctxUserID ctxKey = iota
	ctxAuthToken
)

func UserID(c context.Context) string {
	return c.Value(ctxUserID).(string)
}

func AuthToken(c context.Context) string {
	return c.Value(ctxAuthToken).(string)
}

func ProcessRequest(userID, authToken string) {
	ctx := context.WithValue(context.Background(), ctxUserID, userID)
	ctx = context.WithValue(ctx, ctxAuthToken, authToken)
	HandleResponse(ctx)
}

func HandleResponse(ctx context.Context) {
	fmt.Printf(
		"handling response for %v (auth: %v)",
		UserID(ctx),
		AuthToken(ctx),
	)
}
```

Chạy đoạn code này sinh ra:

```
handling response for jane (auth: abc123)
```

Giờ đây chúng ta đã có một cách an toàn về kiểu để lấy các value ra từ `Context`, và — nếu các bên tiêu thụ nằm trong một package khác — họ sẽ không biết và cũng chẳng cần quan tâm những key nào đã được dùng để lưu trữ thông tin. Tuy nhiên, kỹ thuật này lại đặt ra một vấn đề.

Trong ví dụ trước, giả sử `HandleResponse` thực sự nằm trong một package khác tên là `response`, và giả sử `ProcessRequest` nằm trong một package tên là `process`. Package `process` sẽ phải import package `response` để có thể gọi tới `HandleResponse`, nhưng `HandleResponse` lại không có cách nào truy cập được các hàm truy xuất (accessor function) được định nghĩa trong package `process`, bởi vì việc import `process` sẽ tạo thành một phụ thuộc vòng (circular dependency). Vì các kiểu dùng để lưu key trong `Context` là riêng tư (private) đối với package `process`, nên package `response` không có cách nào lấy được dữ liệu này!

Điều này ép buộc kiến trúc phải tạo ra những package xoay quanh các kiểu dữ liệu (data type) vốn được import từ nhiều nơi. Đây chắc chắn không phải là một điều xấu, nhưng đó là điều cần lưu ý.

Package `context` khá gọn gàng, nhưng nó không được tán dương một cách đồng nhất. Trong cộng đồng Go, package `context` từng gây ít nhiều tranh cãi. Khía cạnh cancellation (hủy bỏ) của package được đón nhận khá tốt, nhưng khả năng lưu trữ dữ liệu tùy ý trong một `Context`, cùng với cách lưu trữ dữ liệu không an toàn về kiểu (type-unsafe), đã gây ra một số chia rẽ. Mặc dù chúng ta đã phần nào khắc phục được việc thiếu type-safety bằng các hàm truy xuất (accessor function) của mình, chúng ta vẫn có thể tạo ra lỗi (bug) bằng cách lưu nhầm kiểu. Tuy nhiên, vấn đề lớn hơn chắc chắn là bản chất của những gì mà các lập trình viên nên lưu trữ trong các instance của `Context`.

Hướng dẫn phổ biến nhất về việc cái gì là phù hợp chính là dòng bình luận có phần mơ hồ này trong package `context`:

> Chỉ dùng các giá trị của context cho dữ liệu thuộc phạm vi của một request (request-scoped data) đi qua các process và các ranh giới API (API boundary), chứ không phải để truyền các tham số tùy chọn (optional parameter) cho các hàm.

Khá rõ ràng về việc một tham số tùy chọn là gì (bạn không nên dùng một `Context` để thỏa mãn khao khát thầm kín của mình rằng Go hỗ trợ các tham số tùy chọn), nhưng "dữ liệu thuộc phạm vi của một request" (request-scoped data) là gì? Người ta cho rằng nó "đi qua các process và các ranh giới API", nhưng điều đó có thể mô tả rất nhiều thứ. Cách tốt nhất mà tôi tìm ra để định nghĩa nó là cùng nhóm của bạn nghĩ ra một vài quy tắc kinh nghiệm (heuristic), rồi đánh giá chúng trong các buổi code review. Đây là các quy tắc kinh nghiệm của tôi:

1. Dữ liệu nên đi qua ranh giới process hoặc API.
   Nếu bạn sinh ra dữ liệu trong bộ nhớ của process của mình, nó có lẽ không phải là một ứng viên tốt để trở thành dữ liệu thuộc phạm vi request, trừ khi bạn cũng truyền nó qua một ranh giới API.
2. Dữ liệu nên là bất biến (immutable).
   Nếu nó không bất biến, thì theo định nghĩa, thứ bạn đang lưu trữ đã không đến từ request.
3. Dữ liệu nên có xu hướng là các kiểu đơn giản.
   Nếu dữ liệu thuộc phạm vi request được dùng để đi qua các process và các ranh giới API, thì sẽ dễ hơn nhiều cho phía bên kia khi muốn lấy dữ liệu này ra nếu họ không phải đồng thời import cả một đồ thị phức tạp gồm nhiều package.
4. Dữ liệu nên là dữ liệu, chứ không phải các kiểu có gắn phương thức (method).
   Các thao tác (operation) là logic và thuộc về những thứ tiêu thụ dữ liệu này.
5. Dữ liệu nên giúp tô điểm (decorate) cho các thao tác, chứ không phải dẫn dắt (drive) chúng.
   Nếu thuật toán của bạn hành xử khác nhau tùy theo cái gì có hay không có trong `Context` của nó, thì có lẽ bạn đã bước qua lãnh địa của các tham số tùy chọn.

Đây không phải là những quy tắc cứng nhắc, bất di bất dịch; chúng là các quy tắc kinh nghiệm. Tuy nhiên, nếu bạn thấy dữ liệu mình đang lưu trong một `Context` vi phạm cả năm hướng dẫn này, có lẽ bạn nên nhìn lại thật kỹ những gì bạn đang chọn làm.

Một khía cạnh khác cần cân nhắc là dữ liệu này có thể cần đi qua bao nhiêu lớp (layer) trước khi được sử dụng. Nếu có vài framework và hàng chục hàm nằm giữa nơi dữ liệu được tiếp nhận và nơi nó được sử dụng, thì bạn có muốn nghiêng về các chữ ký hàm (function signature) dài dòng, tự-giải-thích (self-documenting), và thêm dữ liệu như một tham số không? Hay bạn thà đặt nó vào một `Context` và qua đó tạo ra một phụ thuộc vô hình (invisible dependency)? Mỗi cách tiếp cận đều có ưu điểm riêng, và cuối cùng đó là một quyết định mà bạn và nhóm của bạn sẽ phải đưa ra.

Ngay cả với những quy tắc kinh nghiệm này, việc một giá trị có phải là dữ liệu thuộc phạm vi request hay không vẫn là một câu hỏi khó trả lời. Hãy xem bảng sau. Nó liệt kê các ý kiến của tôi về việc liệu mỗi loại dữ liệu có thỏa mãn năm quy tắc kinh nghiệm mà tôi đã liệt kê hay không. Bạn có đồng ý không?

| Dữ liệu | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| Request ID (mã định danh request) | ✓ | ✓ | ✓ | ✓ | ✓ |
| User ID (mã định danh người dùng) | ✓ | ✓ | ✓ | ✓ | ✓ |
| URL | ✓ | ✓ | | | ✓ |
| Authorization Token (mã ủy quyền) | ✓ | ✓ | ✓ | ✓ | ✓ |
| Request Token (mã của request) | ✓ | ✓ | ✓ | ✓ | ✓ |
| API Server Connection (kết nối tới server API) | | | | | |

Đôi khi rõ ràng là một thứ gì đó không nên được lưu trong một context, như trường hợp các kết nối tới server API, nhưng đôi khi lại không rõ ràng đến vậy. Còn một authorization token thì sao? Nó bất biến, và nó có khả năng là một slice byte, nhưng chẳng phải những bên nhận dữ liệu này sẽ dùng nó để quyết định có xử lý request hay không sao? Dữ liệu này có thuộc về một context không? Để làm vẩn đục thêm dòng nước, điều có thể chấp nhận được ở nhóm này lại có thể không chấp nhận được ở một nhóm khác.

Rốt cuộc, không có câu trả lời dễ dàng nào ở đây cả. Package này đã được đưa vào thư viện chuẩn (standard library), và vì vậy bạn buộc phải hình thành một quan điểm nào đó về việc sử dụng nó, nhưng quan điểm đó có thể (và có lẽ nên) thay đổi tùy theo dự án mà bạn đang đụng đến. Lời khuyên cuối cùng tôi muốn để lại cho bạn là: chức năng cancellation (hủy bỏ) mà `Context` cung cấp là rất hữu ích, và cảm nhận của bạn về cái "túi đựng dữ liệu" (data-bag) không nên ngăn cản bạn sử dụng nó.


## Summary (Tóm tắt)

Chúng ta đã đi qua rất nhiều nội dung trong chương này. Chúng ta đã kết hợp các concurrency primitive (nguyên thủy đồng thời) của Go để tạo thành những pattern (mẫu hình) giúp viết mã concurrent (đồng thời) dễ bảo trì. Giờ đây, khi bạn đã quen thuộc với các pattern này, chúng ta có thể bàn về cách kết hợp chúng vào những pattern khác sẽ giúp bạn viết các hệ thống lớn. Chương tiếp theo sẽ cho bạn một cái nhìn tổng quan về các kỹ thuật để làm chính xác điều đó.


