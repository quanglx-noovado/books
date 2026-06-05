# Chapter 5 — Concurrency at Scale (Concurrency ở quy mô lớn)

> Bản dịch tiếng Việt sách **"Concurrency in Go"** (Katherine Cox-Buday, O'Reilly 2017). Dịch **đầy đủ, không lược bỏ**; giữ nguyên thuật ngữ chuyên ngành tiếng Anh, kèm giải thích _in nghiêng_ ở những chỗ khó. Dùng cho mục đích học cá nhân.

Bây giờ khi bạn đã học được một số pattern (mẫu) phổ biến để tận dụng concurrency (tính đồng thời) trong Go, hãy chuyển sự chú ý của chúng ta sang việc kết hợp các pattern này thành một loạt các thực hành (practices) sẽ giúp bạn viết được các hệ thống lớn, có khả năng kết hợp (composable) và mở rộng quy mô (scale).

Trong chương này, chúng ta sẽ thảo luận về các cách để mở rộng quy mô (scale) các thao tác concurrent (đồng thời) trong phạm vi một process (tiến trình) duy nhất, và cũng bắt đầu xem xét cách concurrency phát huy tác dụng khi xử lý với nhiều hơn một process.

## Error Propagation (Lan truyền lỗi)

Với code concurrent (đồng thời), và đặc biệt là các hệ thống phân tán (distributed systems), một điều gì đó vừa dễ bị sai sót trong hệ thống của bạn, vừa khó hiểu tại sao nó lại xảy ra. Bạn có thể cứu bản thân, đội nhóm của bạn, và người dùng của bạn khỏi rất nhiều đau khổ bằng cách cân nhắc cẩn thận xem các vấn đề (issues) lan truyền qua hệ thống của bạn như thế nào, và cuối cùng chúng được trình bày tới người dùng ra sao. Trong phần "Error Handling" (Xử lý lỗi) ở trang 97, chúng ta đã thảo luận về cách lan truyền (propagate) lỗi từ các goroutine, nhưng chúng ta đã không dành thời gian nào để thảo luận xem những lỗi đó nên trông như thế nào, hay lỗi nên chảy (flow) qua một hệ thống lớn và phức tạp ra sao. Hãy dành chút thời gian ở đây để thảo luận về một triết lý của error propagation (lan truyền lỗi). Những gì tiếp theo đây là một khuôn khổ (framework) mang tính quan điểm cá nhân để xử lý lỗi trong các hệ thống concurrent.

Nhiều lập trình viên mắc sai lầm khi nghĩ về error propagation như một thứ thứ yếu, hay "khác biệt", so với luồng (flow) của hệ thống của họ. Sự cân nhắc cẩn thận được dành cho việc dữ liệu chảy qua hệ thống như thế nào, nhưng lỗi lại là thứ gì đó được dung thứ và đưa lên (ferried up) ngăn xếp (stack) mà không suy nghĩ nhiều, và cuối cùng bị quẳng ra trước mặt người dùng. Go đã cố gắng sửa chữa thực hành tồi tệ này bằng cách bắt buộc người dùng phải xử lý lỗi tại mọi khung (frame) trong call stack (ngăn xếp lời gọi), nhưng vẫn còn phổ biến việc thấy lỗi bị đối xử như những công dân hạng hai so với control flow (luồng điều khiển) của hệ thống. Chỉ với một chút suy tính trước, và chi phí phụ trội (overhead) tối thiểu, bạn có thể biến việc xử lý lỗi của mình thành một tài sản (asset) cho hệ thống của bạn, và một niềm vui thích cho người dùng của bạn.

Trước tiên hãy cùng xem xét lỗi (errors) là gì. Khi nào chúng xảy ra, và chúng mang lại lợi ích gì?

Lỗi cho biết rằng hệ thống của bạn đã rơi vào một trạng thái mà trong đó nó không thể hoàn thành một thao tác mà người dùng đã yêu cầu một cách tường minh (explicitly) hoặc ngầm định (implicitly). Vì điều này, nó cần phải chuyển tiếp (relay) một vài mẩu thông tin quan trọng:

### Chuyện gì đã xảy ra.

Đây là phần của lỗi chứa thông tin về chuyện gì đã xảy ra, ví dụ: "disk full" (đĩa đầy), "socket closed" (socket đã đóng), hay "credentials expired" (thông tin xác thực đã hết hạn). Thông tin này có khả năng được tạo ra một cách ngầm định bởi bất cứ thứ gì đã tạo ra lỗi, mặc dù bạn có thể trang trí (decorate) nó với một chút ngữ cảnh (context) sẽ giúp ích cho người dùng.

### Khi nào và ở đâu nó xảy ra.

Lỗi nên luôn luôn chứa một stack trace (dấu vết ngăn xếp) đầy đủ bắt đầu từ cách lời gọi được khởi tạo và kết thúc ở nơi lỗi được khởi tạo (instantiated). Stack trace không nên được chứa trong thông điệp lỗi (error message) (sẽ nói thêm về điều này sau một chút), nhưng nên dễ dàng truy cập được khi xử lý lỗi lên phía trên ngăn xếp (up the stack).

Hơn nữa, lỗi nên chứa thông tin liên quan đến ngữ cảnh (context) mà nó đang chạy bên trong. Ví dụ, trong một hệ thống phân tán (distributed system), nó nên có một cách nào đó để xác định lỗi đã xảy ra trên máy (machine) nào. Sau này, khi cố gắng hiểu chuyện gì đã xảy ra trong hệ thống của bạn, thông tin này sẽ vô cùng quý giá.

Ngoài ra, lỗi nên chứa thời gian (time) trên máy mà lỗi được khởi tạo, theo giờ UTC.

### Một thông điệp thân thiện hướng tới người dùng.

Thông điệp được hiển thị cho người dùng nên được tùy chỉnh để phù hợp với hệ thống của bạn và những người dùng của nó. Nó chỉ nên chứa thông tin được tóm tắt và có liên quan từ hai điểm trước đó. Một thông điệp thân thiện thì lấy con người làm trung tâm (human-centric), đưa ra một chút chỉ dẫn về việc liệu vấn đề có phải là tạm thời (transitory) hay không, và nên dài khoảng một dòng văn bản.

### Cách người dùng có thể lấy thêm thông tin.

Tại một thời điểm nào đó, ai đó có khả năng sẽ muốn biết, một cách chi tiết, chuyện gì đã xảy ra khi lỗi xảy ra. Những lỗi được trình bày tới người dùng nên cung cấp một ID (mã định danh) mà có thể được tham chiếu chéo (cross-referenced) tới một bản log (nhật ký) tương ứng hiển thị thông tin đầy đủ của lỗi: thời gian lỗi xảy ra (không phải thời gian lỗi được ghi log), stack trace—mọi thứ bạn đã nhồi vào lỗi khi nó được tạo ra. Việc bao gồm một hash (giá trị băm) của stack trace cũng có thể hữu ích để hỗ trợ việc tổng hợp các vấn đề giống nhau (like issues) trong các trình theo dõi lỗi (bug trackers).

Theo mặc định, sẽ không có lỗi nào chứa tất cả những thông tin này nếu không có sự can thiệp của bạn. Do đó, bạn có thể giữ quan điểm rằng bất kỳ lỗi nào được lan truyền (propagated) tới người dùng mà không có thông tin này đều là một sai lầm, và do đó là một bug (lỗi phần mềm). Điều này dẫn tới một khuôn khổ (framework) chung mà chúng ta có thể dùng để suy nghĩ về lỗi. Có thể đặt mọi lỗi vào một trong hai loại:

- Bugs (lỗi phần mềm)
- Known edge cases (các trường hợp biên đã biết) (ví dụ: kết nối mạng bị đứt, ghi đĩa thất bại, v.v.)

Bugs là những lỗi mà bạn chưa tùy chỉnh cho hệ thống của mình, hay những lỗi "thô" (raw errors)—các known edge cases của bạn. Đôi khi điều này là cố ý; bạn có thể chấp nhận việc để cho các lỗi từ các edge case tiếp cận tới người dùng của bạn trong khi bạn đưa vài phiên bản lặp (iterations) đầu tiên của hệ thống ra mắt. Đôi khi điều này là do tai nạn. Nhưng nếu bạn đồng ý với cách tiếp cận mà tôi đã đề ra, raw errors luôn luôn là bugs. Sự phân biệt này sẽ tỏ ra hữu ích khi xác định cách lan truyền lỗi, cách hệ thống của bạn phát triển theo thời gian, và cuối cùng thì hiển thị cái gì cho người dùng.

Hãy hình dung một hệ thống lớn với nhiều module:

_(Hình 5-1: Sơ đồ một hệ thống lớn gồm nhiều module xếp chồng theo tầng — từ "Low Level Component" (thành phần cấp thấp) ở dưới, qua "Intermediary Component" (thành phần trung gian), lên tới phần cấp cao nhất hướng tới người dùng.)_

Giả sử một lỗi xảy ra trong "Low Level Component" (thành phần cấp thấp) và chúng ta đã tạo ra một lỗi được định dạng tốt (well-formed error) ở đó để được truyền lên phía trên ngăn xếp. Trong ngữ cảnh của "Low Level Component", lỗi này có thể được coi là well-formed, nhưng trong ngữ cảnh của hệ thống của chúng ta, có thể nó không phải vậy. Hãy giữ quan điểm rằng tại các ranh giới (boundaries) của mỗi component (thành phần), tất cả các lỗi đi vào (incoming errors) phải được bọc (wrapped) trong một well-formed error cho component mà code của chúng ta đang nằm bên trong. Ví dụ, nếu chúng ta đang ở trong "Intermediary Component" (thành phần trung gian), và chúng ta đang gọi code từ "Low Level Component", mà code đó có thể gây lỗi, chúng ta có thể có như sau:

```go
func PostReport(id string) error {
    result, err := lowlevel.DoWork()
    if err != nil {
        if _, ok := err.(lowlevel.Error); ok { // ①
            err = WrapErr(err, "cannot post report with id %q", id) // ②
        }
        return err
    }
    // ...
}
```

1. Ở đây chúng ta kiểm tra để đảm bảo rằng chúng ta đang nhận được một well-formed error. Nếu không phải vậy, chúng ta sẽ đơn giản đưa lỗi bị định dạng sai (malformed error) đó lên trên ngăn xếp để báo hiệu một bug.
2. Ở đây chúng ta dùng một lời gọi hàm giả định (hypothetical) để bọc (wrap) lỗi đi vào với thông tin thích đáng (pertinent) cho module của chúng ta, và để cấp cho nó một kiểu (type) mới. Lưu ý rằng việc bọc lỗi có thể bao gồm việc che giấu (hiding) một số chi tiết cấp thấp mà có thể không quan trọng đối với người dùng trong ngữ cảnh này.

Các chi tiết cấp thấp về nơi gốc rễ (root) của lỗi xảy ra (ví dụ: goroutine nào, máy nào, stack trace nào, v.v.) vẫn được điền vào khi lỗi được khởi tạo (instantiated) lúc ban đầu, nhưng kiến trúc (architecture) của chúng ta quy định rằng tại các ranh giới module (module boundaries) chúng ta chuyển đổi lỗi sang kiểu lỗi (error type) của module mình—có khả năng điền vào thông tin thích đáng. Bây giờ, bất kỳ lỗi nào thoát ra (escapes) khỏi module của chúng ta mà không mang kiểu lỗi của module chúng ta đều có thể được coi là malformed (định dạng sai), và là một bug. Lưu ý rằng chỉ cần bọc lỗi theo kiểu này tại chính các ranh giới module của bạn—các hàm/phương thức công khai (public functions/methods)—hoặc khi code của bạn có thể thêm vào ngữ cảnh có giá trị. Thông thường điều này ngăn chặn nhu cầu phải bọc lỗi ở phần lớn code.

Việc giữ quan điểm này cho phép hệ thống của chúng ta phát triển một cách rất tự nhiên (organically). Chúng ta có thể chắc chắn rằng các lỗi đi vào là well-formed, và đến lượt mình, chúng ta có thể đảm bảo rằng chúng ta đang dành sự suy nghĩ cho cách các lỗi thoát ra khỏi module của chúng ta. Tính đúng đắn của lỗi (Error correctness) trở thành một thuộc tính nổi lên (emergent property) của hệ thống của chúng ta. Chúng ta cũng nhượng bộ sự hoàn hảo ngay từ đầu (concede perfection from the start) bằng cách xử lý các malformed errors một cách tường minh, và bằng việc làm như vậy chúng ta đã trao cho chính mình một khuôn khổ để nhận lấy các sai lầm và sửa chữa chúng theo thời gian. Các malformed errors được phân định rõ ràng cả bằng kiểu (type) và, như chúng ta sẽ thấy, bằng những gì được trình bày cho người dùng.

Như chúng ta đã xác lập, tất cả lỗi nên được ghi log (logged) với càng nhiều thông tin càng tốt khi có sẵn. Nhưng khi hiển thị lỗi cho người dùng, đây là chỗ mà sự phân biệt giữa bugs và known edge cases phát huy tác dụng.

Khi code hướng tới người dùng (user-facing code) của chúng ta nhận được một well-formed error, chúng ta có thể tự tin rằng tại mọi cấp độ trong code của chúng ta, sự cẩn trọng đã được dành cho việc tạo ra thông điệp lỗi, và chúng ta có thể đơn giản ghi log nó và in nó ra cho người dùng xem. Sự tự tin mà chúng ta có được từ việc thấy một lỗi mang đúng kiểu (correct type) thì không thể bị đánh giá thấp.

Khi các malformed errors, hay bugs, được lan truyền lên tới người dùng, chúng ta cũng nên ghi log lỗi đó, nhưng sau đó hiển thị một thông điệp thân thiện cho người dùng nói rằng có điều gì đó bất ngờ (unexpected) đã xảy ra. Nếu chúng ta hỗ trợ báo cáo lỗi tự động (automatic error reporting) trong hệ thống của mình, lỗi nên được báo cáo trở lại như một bug. Nếu chúng ta không hỗ trợ, chúng ta có thể đề nghị người dùng nộp một báo cáo lỗi (bug report). Lưu ý rằng malformed error thực ra có thể chứa thông tin hữu ích, nhưng chúng ta không thể đảm bảo điều này, và vì vậy—do điều đảm bảo duy nhất mà chúng ta thực sự có là lỗi đó không được tùy chỉnh—chúng ta nên hiển thị một cách thẳng thừng (bluntly) một thông điệp lấy con người làm trung tâm về chuyện gì đã xảy ra.

Hãy nhớ rằng trong cả hai trường hợp, với lỗi well-formed hay malformed, chúng ta sẽ đã bao gồm một log ID (mã định danh nhật ký) trong thông điệp để cấp cho người dùng một thứ gì đó để tham chiếu lại nếu người dùng muốn biết thêm thông tin. Như vậy, ngay cả khi bugs có chứa thông tin hữu ích đi nữa, người dùng tò mò vẫn có phương tiện để điều tra.

Hãy cùng xem một ví dụ hoàn chỉnh. Ví dụ này sẽ không cực kỳ vững chãi (robust) (ví dụ, kiểu lỗi có lẽ là quá đơn giản), và call stack thì tuyến tính (linear), điều này che lấp đi sự thật rằng chỉ cần bọc lỗi tại các ranh giới module. Ngoài ra, thật khó để biểu diễn các hàm trong những package (gói) khác nhau trong một cuốn sách, và vì vậy chúng ta sẽ giả vờ (pretending).

Trước tiên, hãy tạo một kiểu lỗi (error type) có thể chứa tất cả các khía cạnh của một well-formed error mà chúng ta đã thảo luận:

```go
type MyError struct {
    Inner      error
    Message    string
    StackTrace string
    Misc       map[string]interface{}
}

func wrapError(err error, messagef string, msgArgs ...interface{}) MyError {
    return MyError{
        Inner:      err, // ①
        Message:    fmt.Sprintf(messagef, msgArgs...),
        StackTrace: string(debug.Stack()), // ②
        Misc:       make(map[string]interface{}), // ③
    }
}

func (err MyError) Error() string {
    return err.Message
}
```

1. Ở đây chúng ta lưu trữ lỗi mà chúng ta đang bọc (wrapping). Chúng ta luôn muốn có thể quay trở lại lỗi cấp thấp nhất (lowest-level error) phòng trường hợp chúng ta cần điều tra chuyện gì đã xảy ra.
2. Dòng code này ghi nhận lại stack trace tại thời điểm lỗi được tạo ra. Một kiểu lỗi tinh vi hơn có thể lược bỏ (elide) khung ngăn xếp (stack-frame) của chính hàm `wrapError`.
3. Ở đây chúng ta tạo một chỗ chứa chung (catch-all) để lưu trữ thông tin linh tinh (miscellaneous information). Đây là nơi mà chúng ta có thể lưu trữ concurrent ID, một hash của stack trace, hoặc thông tin ngữ cảnh khác mà có thể giúp ích trong việc chẩn đoán (diagnosing) lỗi.

Tiếp theo, hãy tạo một module, `lowlevel`:

```go
// "lowlevel" module
type LowLevelErr struct {
    error
}

func isGloballyExec(path string) (bool, error) {
    info, err := os.Stat(path)
    if err != nil {
        return false, LowLevelErr{(wrapError(err, err.Error()))} // ①
    }
    return info.Mode().Perm()&0100 == 0100, nil
}
```

1. Ở đây chúng ta bọc (wrap) lỗi thô (raw error) từ việc gọi `os.Stat` bằng một lỗi đã được tùy chỉnh. Trong trường hợp này chúng ta chấp nhận với thông điệp đi ra từ lỗi này, và vì vậy chúng ta sẽ không che (mask) nó.

Sau đó, hãy tạo một module khác, `intermediate`, mà gọi các hàm từ package `lowlevel`:

```go
// "intermediate" module
type IntermediateErr struct {
    error
}

func runJob(id string) error {
    const jobBinPath = "/bad/job/binary"
    isExecutable, err := isGloballyExec(jobBinPath)
    if err != nil {
        return err // ①
    } else if isExecutable == false {
        return wrapError(nil, "job binary is not executable")
    }
    return exec.Command(jobBinPath, "--id="+id).Run()
}
```

1. Ở đây chúng ta đang chuyển tiếp (passing on) các lỗi từ module `lowlevel`. Vì quyết định kiến trúc (architectural decision) của chúng ta là coi các lỗi được chuyển tiếp từ các module khác mà không bọc chúng trong kiểu (type) của riêng chúng ta là bugs, điều này sẽ gây ra cho chúng ta những vấn đề về sau.

Cuối cùng, hãy tạo một hàm `main` cấp cao nhất (top-level) gọi các hàm từ package `intermediate`. Đây là phần hướng tới người dùng (user-facing) của chương trình chúng ta:

```go
func handleError(key int, err error, message string) {
    log.SetPrefix(fmt.Sprintf("[logID: %v]: ", key))
    log.Printf("%#v", err) // ③
    fmt.Printf("[%v] %v", key, message)
}

func main() {
    log.SetOutput(os.Stdout)
    log.SetFlags(log.Ltime | log.LUTC)

    err := runJob("1")
    if err != nil {
        msg := "There was an unexpected issue; please report this as a bug."
        if _, ok := err.(IntermediateErr); ok { // ①
            msg = err.Error()
        }
        handleError(1, err, msg) // ②
    }
}
```

1. Ở đây chúng ta kiểm tra xem liệu lỗi có thuộc kiểu được mong đợi (expected type) hay không. Nếu đúng, chúng ta biết rằng đó là một lỗi được tạo dựng kỹ lưỡng (well-crafted error), và chúng ta có thể đơn giản chuyển thông điệp của nó tới người dùng.
2. Trên dòng này chúng ta gắn kết (bind) bản log và thông điệp lỗi lại với nhau cùng với một ID là 1. Chúng ta có thể dễ dàng làm cho nó tăng đơn điệu (increase monotonically), hoặc dùng một GUID để đảm bảo một ID duy nhất.
3. Ở đây chúng ta ghi log ra toàn bộ lỗi đầy đủ phòng trường hợp ai đó cần đào sâu vào chuyện gì đã xảy ra.

Khi chúng ta chạy chương trình này, chúng ta nhận được một thông điệp log chứa:

```
[logID: 1]: 21:46:07 main.LowLevelErr{error:main.MyError{Inner:
(*os.PathError)(0xc4200123f0),
Message:"stat /bad/job/binary: no such file or directory",
StackTrace:"goroutine 1 [running]:
runtime/debug.Stack(0xc420012420, 0x2f, 0xc420045d80)
        /home/kate/.guix-profile/src/runtime/debug/stack.go:24 +0x79
main.wrapError(0x530200, 0xc4200123f0, 0xc420012420, 0x2f, 0x0, 0x0,
0x0, 0x0, 0x0, 0x0, ...)
        /tmp/babel-79540aE/go-src-7954NTK.go:22 +0x62
main.isGloballyExec(0x4d1313, 0xf, 0xc420045eb8, 0x487649, 0xc420056050)
        /tmp/babel-79540aE/go-src-7954NTK.go:37 +0xaa
main.runJob(0x4cfada, 0x1, 0x4d4c35, 0x22)
        /tmp/babel-79540aE/go-src-7954NTK.go:47 +0x48
main.main()
        /tmp/babel-79540aE/go-src-7954NTK.go:67 +0x63
", Misc:map[string]interface {}{}}}
```

Và một thông điệp ra stdout chứa:

```
[1] There was an unexpected issue; please report this as a bug.
```


Ta có thể thấy rằng ở đâu đó dọc theo đường đi của lỗi này, nó đã không được xử lý đúng cách, và vì ta không thể chắc chắn rằng thông điệp lỗi (error message) phù hợp để con người đọc, nên ta in ra một thông báo lỗi đơn giản nói rằng có điều gì đó bất ngờ đã xảy ra (điều này đúng nếu ta đang tuân theo phương pháp luận này). Nếu nhìn ngược lại module trung gian (intermediate module), ta nhớ ra lý do: ta đã không bọc (wrap) các lỗi đến từ module cấp thấp (low-level module). Hãy sửa lại điều đó và xem chuyện gì xảy ra:

```go
// module "intermediate"
type IntermediateErr struct {
	error
}

func runJob(id string) error {
	const jobBinPath = "/bad/job/binary"
	isExecutable, err := isGloballyExec(jobBinPath)
	if err != nil {
		return IntermediateErr{wrapError(
			err,
			"cannot run job %q: requisite binaries not available",
			id,
		)} // ①
	} else if isExecutable == false {
		return wrapError(
			nil,
			"cannot run job %q: requisite binaries are not executable",
			id,
		)
	}

	return exec.Command(jobBinPath, "--id="+id).Run()
}
```

① Ở đây bây giờ ta đang tùy biến (customize) lỗi với một thông điệp được soạn riêng. Trong trường hợp này, ta muốn che giấu (obfuscate) các chi tiết cấp thấp về lý do vì sao job không chạy, bởi ta cảm thấy đó không phải là thông tin quan trọng đối với những người tiêu thụ (consumers) module của ta.

```go
func handleError(key int, err error, message string) {
	log.SetPrefix(fmt.Sprintf("[logID: %v]: ", key))
	log.Printf("%#v", err)
	fmt.Printf("[%v] %v", key, message)
}

func main() {
	log.SetOutput(os.Stdout)
	log.SetFlags(log.Ltime | log.LUTC)

	err := runJob("1")
	if err != nil {
		msg := "There was an unexpected issue; please report this as a bug."
		if _, ok := err.(IntermediateErr); ok { // ①
			msg = err.Error()
		}
		handleError(1, err, msg)
	}
}
```

Bây giờ khi chạy đoạn code đã cập nhật, ta nhận được một thông điệp log tương tự:

```
[logID: 1]: 22:11:04 main.IntermediateErr{error:main.MyError
{Inner:main.LowLevelErr{error:main.MyError{Inner:(*os.PathError)
(0xc4200123f0), Message:"stat /bad/job/binary: no such file or directory",
StackTrace:"goroutine 1 [running]:
runtime/debug.Stack(0xc420012420, 0x2f, 0x0)
	/home/kate/.guix-profile/src/runtime/debug/stack.go:24 +0x79
main.wrapError(0x530200, 0xc4200123f0, 0xc420012420, 0x2f, 0x0, 0x0,
0x0, 0x0, 0x0, 0x0, ...)
	/tmp/babel-79540aE/go-src-7954DTN.go:22 +0xbb
main.isGloballyExec(0x4d1313, 0xf, 0x4daecc, 0x30, 0x4c5800)
	/tmp/babel-79540aE/go-src-7954DTN.go:39 +0xc5
main.runJob(0x4cfada, 0x1, 0x4d4c19, 0x22)
	/tmp/babel-79540aE/go-src-7954DTN.go:51 +0x4b
main.main()
	/tmp/babel-79540aE/go-src-7954DTN.go:71 +0x63
", Misc:map[string]interface {}{}}}, Message:"cannot run job \"1\":
requisite binaries not available", StackTrace:"goroutine 1 [running]:
runtime/debug.Stack(0x4d63f0, 0x33, 0xc420045e40)
	/home/kate/.guix-profile/src/runtime/debug/stack.go:24 +0x79
main.wrapError(0x530380, 0xc42000a370, 0x4d63f0, 0x33,
0xc420045e40, 0x1, 0x1, 0x0, 0x0, 0x0, ...)
	/tmp/babel-79540aE/go-src-7954DTN.go:22 +0xbb
main.runJob(0x4cfada, 0x1, 0x4d4c19, 0x22)
	/tmp/babel-79540aE/go-src-7954DTN.go:53 +0x356
main.main()
	/tmp/babel-79540aE/go-src-7954DTN.go:71 +0x63
", Misc:map[string]interface {}{}}}
```

Nhưng thông điệp lỗi của ta bây giờ chính xác là điều ta muốn người dùng nhìn thấy:

```
[1] cannot run job "1": requisite binaries not available
```

Có những gói xử lý lỗi (error packages)[^1] tương thích với cách tiếp cận này, nhưng việc triển khai (implement) kỹ thuật này bằng bất kỳ gói lỗi nào mà bạn quyết định dùng sẽ tùy thuộc vào bạn. Tin tốt là kỹ thuật này có tính hữu cơ (organic); bạn có thể rà soát (canvas) phần xử lý lỗi ở tầng cao nhất (top-level error handling) của mình và phân định ranh giới giữa các bug và các lỗi được soạn kỹ (well-crafted errors), rồi dần dần đảm bảo rằng tất cả các lỗi mà bạn tạo ra đều được xem là được soạn kỹ.

[^1]: Tôi khuyên dùng http://github.com/pkg/errors.


## Timeouts and Cancellation (Timeout và Hủy bỏ)

Khi làm việc với code concurrent, timeout và cancellation (hủy bỏ) sẽ xuất hiện thường xuyên. Như chúng ta sẽ thấy trong phần này, trong số nhiều thứ khác, timeout có vai trò then chốt để tạo ra một hệ thống có hành vi mà bạn có thể hiểu được. Cancellation là một phản ứng tự nhiên đối với timeout. Chúng ta cũng sẽ khám phá các lý do khác khiến một concurrent process (tiến trình chạy đồng thời) có thể bị hủy bỏ.

Vậy đâu là những lý do khiến ta có thể muốn các concurrent process của mình hỗ trợ timeout? Sau đây là một vài lý do:

### System saturation (Hệ thống bão hòa)

Như chúng ta đã bàn ở phần "Queuing" (Xếp hàng) trang 124, nếu hệ thống của ta bị bão hòa (tức là khi khả năng xử lý request của nó đã đạt đến giới hạn công suất), ta có thể muốn các request ở rìa (edge) của hệ thống bị timeout thay vì mất rất nhiều thời gian để giải quyết chúng. Bạn chọn hướng đi nào còn tùy thuộc vào không gian bài toán của bạn, nhưng sau đây là một số hướng dẫn chung về thời điểm nên cho timeout:

- Nếu request không có khả năng được lặp lại khi nó bị timeout.
- Nếu bạn không có tài nguyên để lưu trữ các request (ví dụ: bộ nhớ cho in-memory queue (hàng đợi trong bộ nhớ), dung lượng đĩa cho persisted queue (hàng đợi được lưu bền)).
- Nếu nhu cầu đối với request, hoặc dữ liệu mà nó đang gửi, sẽ trở nên cũ kỹ, hết thời sự (ta sẽ bàn điều này tiếp theo). Nếu một request có khả năng bị lặp lại, hệ thống của bạn sẽ phát sinh thêm overhead (chi phí phụ trội) từ việc chấp nhận và cho timeout các request. Điều này có thể dẫn đến một death-spiral (vòng xoáy chết chóc) nếu overhead trở nên lớn hơn công suất của hệ thống. Tuy nhiên, đây là điểm vô nghĩa nếu ta thiếu các tài nguyên hệ thống cần thiết để lưu request vào một queue. Và ngay cả khi ta đáp ứng được hai hướng dẫn này, cũng chẳng có mấy ý nghĩa khi xếp một request vào hàng đợi mà nhu cầu của nó sẽ hết hạn vào lúc ta có thể xử lý nó. Điều này dẫn ta đến lý do tiếp theo để hỗ trợ timeout.

### Stale data (Dữ liệu cũ kỹ)

Đôi khi dữ liệu có một cửa sổ thời gian (window) mà trong đó nó phải được xử lý trước khi có dữ liệu liên quan hơn xuất hiện, hoặc trước khi nhu cầu xử lý dữ liệu đã hết hạn. Nếu một concurrent process mất nhiều thời gian xử lý dữ liệu hơn cửa sổ thời gian này, ta sẽ muốn cho timeout và hủy bỏ concurrent process đó. Ví dụ, nếu concurrent process của ta đang lấy một request ra khỏi hàng đợi (dequeue) sau một thời gian chờ dài, thì request hoặc dữ liệu của nó có thể đã trở nên lỗi thời trong quá trình xếp hàng (queuing).

Nếu cửa sổ thời gian này được biết trước, thì sẽ hợp lý nếu truyền cho concurrent process một `context.Context` được tạo bằng `context.WithDeadline`, hoặc `context.WithTimeout`. Nếu cửa sổ thời gian không được biết trước, ta sẽ muốn parent (tiến trình cha) của concurrent process có thể hủy bỏ concurrent process khi nhu cầu đối với request không còn hiện diện nữa. `context.WithCancel` là hoàn hảo cho mục đích này.

### Attempting to prevent deadlocks (Cố gắng ngăn deadlock)

Trong một hệ thống lớn — đặc biệt là các hệ thống phân tán (distributed system) — đôi khi rất khó hiểu được cách mà dữ liệu có thể luân chuyển, hoặc những trường hợp biên (edge case) nào có thể nảy sinh. Việc đặt timeout cho tất cả các thao tác concurrent của bạn để đảm bảo hệ thống không bị deadlock là điều không vô lý, và thậm chí còn được khuyến khích. Khoảng thời gian timeout không nhất thiết phải gần với thời gian thực tế cần để thực hiện thao tác concurrent của bạn. Mục đích của khoảng thời gian timeout chỉ là để ngăn deadlock, và vì vậy nó chỉ cần đủ ngắn để một hệ thống bị deadlock sẽ được gỡ kẹt (unblock) trong một khoảng thời gian hợp lý đối với trường hợp sử dụng (use case) của bạn.

Hãy nhớ lại từ phần "Deadlocks, Livelocks, and Starvation" (Deadlock, Livelock và Starvation) trang 10 rằng việc cố gắng tránh một deadlock bằng cách đặt timeout có thể tiềm tàng biến đổi bài toán của bạn từ một hệ thống bị deadlock thành một hệ thống bị livelock. Tuy nhiên, trong các hệ thống lớn, vì có nhiều bộ phận chuyển động (moving part) hơn, nên có xác suất cao hơn rằng hệ thống của bạn sẽ trải qua một hồ sơ định thời (timing profile) khác so với lần bạn bị deadlock trước đó. Do đó, chấp nhận liều với một livelock và sửa nó khi có thời gian thì vẫn tốt hơn là để một deadlock xảy ra và có một hệ thống chỉ có thể khôi phục được bằng cách khởi động lại (restart).

Lưu ý rằng đây không phải là một khuyến nghị về cách xây dựng một hệ thống cho đúng; mà đúng hơn là một gợi ý để xây dựng một hệ thống có khả năng dung thứ (tolerant) đối với các lỗi định thời (timing error) mà bạn có thể đã không tập dượt qua trong quá trình phát triển và kiểm thử. Tôi đúng là khuyên bạn nên giữ các timeout đó tại chỗ, nhưng mục tiêu nên là hội tụ về một hệ thống không có deadlock, nơi mà các timeout không bao giờ bị kích hoạt.

Giờ khi đã nắm được khi nào nên dùng timeout, ta hãy chuyển sự chú ý sang các nguyên nhân của cancellation, và cách xây dựng một concurrent process để xử lý cancellation một cách nhẹ nhàng, êm ái (gracefully). Có một số lý do tại sao một concurrent process có thể bị hủy bỏ:

### Timeouts (Timeout)

Một timeout là một cancellation ngầm định (implicit).

### User intervention (Sự can thiệp của người dùng)

Để có trải nghiệm người dùng tốt, thông thường nên khởi chạy các tiến trình chạy lâu (long-running process) một cách concurrent rồi báo cáo trạng thái trở lại cho người dùng theo một khoảng thời gian thăm dò (polling interval), hoặc cho phép người dùng truy vấn trạng thái khi họ thấy phù hợp. Do đó, khi có các thao tác concurrent hướng đến người dùng (user-facing), đôi khi cũng cần thiết phải cho phép người dùng hủy bỏ thao tác mà họ đã khởi động.

### Parent cancellation (Cha bị hủy bỏ)

Cũng vậy, nếu bất kỳ kiểu parent nào của một thao tác concurrent — con người hay thứ gì khác — dừng lại, thì với tư cách là một child (con) của parent đó, chúng ta sẽ bị hủy bỏ.

### Replicated requests (Request được nhân bản)

Ta có thể muốn gửi dữ liệu đến nhiều concurrent process cùng lúc nhằm cố gắng nhận được phản hồi nhanh hơn từ một trong số chúng. Khi cái đầu tiên trả về, ta sẽ muốn hủy bỏ phần còn lại của các tiến trình. Ta sẽ bàn chi tiết điều này ở phần "Replicated Requests" trang 172.

Có khả năng cũng còn những lý do khác nữa. Tuy nhiên, câu hỏi "tại sao" thì không khó hay thú vị bằng câu hỏi "làm thế nào". Trong Chương 4, chúng ta đã khám phá hai cách để hủy bỏ các concurrent process: một done channel (kênh báo hiệu hoàn tất), và kiểu `context.Context`. Nhưng đó là phần dễ; ở đây ta muốn khám phá những câu hỏi phức tạp hơn: khi một concurrent process bị hủy bỏ, điều đó có ý nghĩa gì đối với thuật toán đang được thực thi, và đối với các consumer (bên tiêu thụ) ở hạ nguồn (downstream) của nó? Khi viết code concurrent có thể bị chấm dứt vào bất kỳ lúc nào, bạn cần tính đến những điều gì?

Để trả lời các câu hỏi đó, điều đầu tiên ta cần khám phá là tính có thể chiếm dụng trước (preemptability) của một concurrent process. Hãy xem đoạn code sau đây, và giả định nó đang chạy trong goroutine riêng của nó:

```go
var value interface{}
select {
case <-done:
    return
case value = <-valueStream:
}

result := reallyLongCalculation(value)

select {
case <-done:
    return
case resultStream <- result:
}
```

Chúng ta đã cẩn thận ghép cặp việc đọc từ `valueStream` và việc ghi vào `resultStream` với một bước kiểm tra (check) đối với done channel để xem goroutine đã bị hủy bỏ hay chưa, nhưng ta vẫn còn một vấn đề. `reallyLongCalculation` trông không có vẻ là có thể chiếm dụng trước (preemptable), và, theo như cái tên của nó, có vẻ như nó có thể mất một thời gian thực sự dài! Điều này có nghĩa là nếu một thứ gì đó cố gắng hủy bỏ goroutine này trong khi `reallyLongCalculation` đang thực thi, thì có thể phải rất lâu nữa ta mới thừa nhận cancellation và dừng lại.

Hãy thử làm cho `reallyLongCaluclation` có thể chiếm dụng trước (preemptable) và xem điều gì xảy ra:

```go
reallyLongCalculation := func(
    done <-chan interface{},
    value interface{},
) interface{} {
    intermediateResult := longCalculation(value)
    select {
    case <-done:
        return nil
    default:
    }

    return longCaluclation(intermediateResult)
}
```

Chúng ta đã có một số tiến bộ: `reallyLongCaluclation` giờ đã có thể chiếm dụng trước, nhưng ta có thể thấy rằng ta mới chỉ giải quyết được một nửa vấn đề: ta chỉ có thể chiếm dụng trước (preempt) `reallyLongCalculation` ở khoảng giữa (in between) các lệnh gọi đến những hàm khác có vẻ chạy lâu. Để giải quyết điều này, ta cần làm cho `longCalculation` cũng có thể chiếm dụng trước:

```go
reallyLongCalculation := func(
    done <-chan interface{},
    value interface{},
) interface{} {
    intermediateResult := longCalculation(done, value)
    return longCaluclation(done, intermediateResult)
}
```

Nếu bạn đẩy luồng lập luận này đến kết luận logic của nó, ta thấy rằng ta phải làm hai việc: định nghĩa khoảng thời gian (period) mà trong đó concurrent process của ta có thể chiếm dụng trước, và đảm bảo rằng bất kỳ chức năng nào mất nhiều thời gian hơn khoảng thời gian này thì bản thân nó cũng phải có thể chiếm dụng trước. Một cách dễ dàng để làm điều này là chia nhỏ các mảnh trong goroutine của bạn thành những mảnh nhỏ hơn. Bạn nên nhắm tới việc tất cả các thao tác nguyên tử (atomic operation) không thể chiếm dụng trước đều hoàn thành trong thời gian ngắn hơn khoảng thời gian mà bạn đã coi là chấp nhận được.

Ở đây cũng còn một vấn đề khác đang ẩn nấp: nếu goroutine của ta tình cờ sửa đổi trạng thái dùng chung (shared state) — ví dụ: một cơ sở dữ liệu, một file, một cấu trúc dữ liệu trong bộ nhớ (in-memory data structure) — thì điều gì xảy ra khi goroutine bị hủy bỏ? Liệu goroutine của bạn có cố gắng cuộn ngược lại (roll back) phần công việc trung gian (intermediary work) mà nó đã làm không? Nó có bao nhiêu thời gian để làm công việc này? Một thứ gì đó đã bảo goroutine rằng nó nên dừng lại, vì vậy goroutine không nên mất quá nhiều thời gian để cuộn ngược lại công việc của nó, đúng không?

Rất khó để đưa ra lời khuyên tổng quát về cách xử lý vấn đề này, bởi vì bản chất thuật toán của bạn sẽ quyết định phần lớn cách bạn xử lý tình huống này; tuy nhiên, nếu bạn giữ các sửa đổi đối với bất kỳ shared state nào nằm trong một phạm vi (scope) chặt chẽ, và/hoặc đảm bảo rằng những sửa đổi đó có thể dễ dàng được cuộn ngược lại, thì bạn thường có thể xử lý các cancellation khá tốt. Nếu có thể, hãy gây dựng các kết quả trung gian (intermediate result) trong bộ nhớ rồi sửa đổi trạng thái nhanh nhất có thể. Lấy ví dụ, đây là cách làm SAI:

```go
result := add(1, 2, 3)
writeTallyToState(result)
result = add(result, 4, 5, 6)
writeTallyToState(result)
result = add(result, 7, 8, 9)
writeTallyToState(result)
```

Ở đây ta ghi vào trạng thái ba lần. Nếu một goroutine đang chạy đoạn code này bị hủy bỏ trước lần ghi cuối cùng, ta sẽ cần phải bằng cách nào đó cuộn ngược lại hai lệnh gọi `writeTallyToState` trước đó. Hãy đối chiếu cách tiếp cận đó với cách này:

```go
result := add(1, 2, 3, 4, 5, 6, 7, 8, 9)
writeTallyToState(result)
```

Ở đây diện tích bề mặt (surface area) mà ta phải lo lắng về việc cuộn ngược lại thì nhỏ hơn nhiều. Nếu cancellation đến sau lệnh gọi `writeToState` của ta, ta vẫn cần một cách để rút lại (back out) các thay đổi của mình, nhưng xác suất điều này xảy ra thì nhỏ hơn nhiều vì ta chỉ sửa đổi trạng thái một lần.

Một vấn đề khác mà bạn cần quan tâm là các thông điệp bị nhân đôi (duplicated message). Giả sử bạn có một pipeline với ba stage (giai đoạn): một stage generator (bộ sinh), stage A, và stage B. Stage generator giám sát stage A bằng cách theo dõi xem đã bao lâu kể từ lần cuối nó đọc từ channel của mình, và sẽ dựng lên một instance (thể hiện) mới, A2, nếu instance hiện tại trở nên không còn hiệu năng tốt (nonperformant). Nếu điều đó xảy ra, có khả năng stage B sẽ nhận được các thông điệp trùng lặp (duplicate message) (Hình 5-1).

_(Hình 5-1: Ví dụ về cách một thông điệp trùng lặp có thể xảy ra.)_

Bạn có thể thấy ở đây rằng có khả năng stage B nhận được các thông điệp trùng lặp nếu thông điệp cancellation đến sau khi stage A đã gửi kết quả của nó cho stage B.

Có một vài cách để tránh gửi các thông điệp trùng lặp. Cách dễ nhất (và là cách tôi khuyên dùng) là làm cho việc một parent goroutine gửi tín hiệu cancellation sau khi một child goroutine đã báo cáo một kết quả trở nên hầu như không thể xảy ra (vanishingly unlikely). Cách này đòi hỏi giao tiếp hai chiều (bidirectional communication) giữa các stage, và ta sẽ trình bày chi tiết điều này ở phần "Heartbeats" trang 161. Các cách tiếp cận khác là:

### Accept either the first or last result reported (Chấp nhận hoặc kết quả đầu tiên hoặc kết quả cuối cùng được báo cáo)

Nếu thuật toán của bạn cho phép điều đó, hoặc concurrent process của bạn là idempotent (lũy đẳng — chạy nhiều lần cho cùng một kết quả), bạn có thể đơn giản chấp nhận khả năng có các thông điệp trùng lặp trong các tiến trình hạ nguồn (downstream process) của mình và chọn xem nên chấp nhận thông điệp đầu tiên hay thông điệp cuối cùng mà bạn nhận được.

### Poll the parent goroutine for permission (Thăm dò parent goroutine để xin phép)

Bạn có thể dùng giao tiếp hai chiều với parent của mình để xin phép một cách tường minh (explicitly) trước khi gửi thông điệp. Như ta sẽ thấy, cách tiếp cận này tương tự như heartbeat. Nó sẽ trông giống như Hình 5-2.

_(Hình 5-2: Một ví dụ về việc thăm dò parent goroutine.)_

Bởi vì ta xin phép một cách tường minh để thực hiện việc ghi vào channel của B, nên đây thậm chí còn là một lộ trình an toàn hơn so với heartbeat; tuy nhiên, trên thực tế, điều này hiếm khi cần thiết, và vì nó phức tạp hơn heartbeat, đồng thời heartbeat lại hữu dụng hơn một cách tổng quát, nên tôi gợi ý bạn cứ dùng heartbeat.

Khi thiết kế các concurrent process của bạn, hãy chắc chắn tính đến timeout và cancellation. Giống như nhiều chủ đề khác trong kỹ thuật phần mềm, việc bỏ bê timeout và cancellation ngay từ đầu rồi sau đó cố gắng nhét chúng vào sau thì hơi giống như việc cố gắng thêm trứng vào một cái bánh sau khi nó đã được nướng xong.


## Heartbeats (Nhịp tim)

Heartbeats (nhịp tim) là một cách để các tiến trình concurrent (chạy đồng thời) báo hiệu sự sống cho các bên bên ngoài. Chúng có tên gọi như vậy là từ giải phẫu học con người, trong đó nhịp tim biểu thị sự sống đối với người quan sát. Heartbeats đã tồn tại từ trước cả Go, và vẫn hữu ích trong Go.

Có một vài lý do khác nhau khiến heartbeats trở nên thú vị đối với code concurrent. Chúng cho phép chúng ta có cái nhìn sâu vào hệ thống của mình, và chúng có thể làm cho việc kiểm thử (testing) hệ thống trở nên có tính tất định (deterministic) trong những trường hợp mà lẽ ra nó không như vậy.

Có hai loại heartbeats khác nhau mà chúng ta sẽ thảo luận trong phần này:

- Heartbeats xảy ra theo một khoảng thời gian (time interval).
- Heartbeats xảy ra ở đầu một đơn vị công việc (unit of work).

Heartbeats xảy ra theo một khoảng thời gian thì hữu ích cho code concurrent mà có thể đang chờ một điều gì đó khác xảy ra để nó xử lý một đơn vị công việc. Bởi vì bạn không biết khi nào công việc đó có thể đến, goroutine của bạn có thể ngồi chờ một lúc để điều gì đó xảy ra. Một heartbeat là một cách để báo hiệu cho những listener (bên lắng nghe) của nó rằng mọi thứ vẫn ổn, và rằng sự im lặng này là điều được mong đợi.

Đoạn code sau minh họa một goroutine bộc lộ (expose) một heartbeat:

```go
doWork := func(
	done <-chan interface{},
	pulseInterval time.Duration,
) (<-chan interface{}, <-chan time.Time) {
	heartbeat := make(chan interface{})        // ①
	results := make(chan time.Time)
	go func() {
		defer close(heartbeat)
		defer close(results)
		pulse := time.Tick(pulseInterval)      // ②
		workGen := time.Tick(2 * pulseInterval) // ③

		sendPulse := func() {
			select {
			case heartbeat <- struct{}{}:
			default:                           // ④
			}
		}
		sendResult := func(r time.Time) {
			for {
				select {
				case <-done:
					return
				case <-pulse:                  // ⑤
					sendPulse()
				case results <- r:
					return
				}
			}
		}
		for {
			select {
			case <-done:
				return
			case <-pulse:                      // ⑤
				sendPulse()
			case r := <-workGen:
				sendResult(r)
			}
		}
	}()
	return heartbeat, results
}
```

- ① Ở đây chúng ta thiết lập một channel để gửi heartbeats lên đó. Chúng ta trả channel này ra khỏi `doWork`.
- ② Ở đây chúng ta đặt heartbeat đập (pulse) theo `pulseInterval` mà chúng ta được truyền vào. Cứ mỗi `pulseInterval` sẽ có một thứ gì đó để đọc trên channel này.
- ③ Đây chỉ là một ticker (bộ đếm nhịp) khác được dùng để mô phỏng công việc đang đến. Chúng ta chọn một khoảng thời gian (duration) lớn hơn `pulseInterval` để chúng ta có thể thấy một vài heartbeats được phát ra từ goroutine.
- ④ Lưu ý rằng chúng ta bao gồm một mệnh đề `default`. Chúng ta phải luôn luôn đề phòng cái thực tế rằng có thể không có ai đang lắng nghe heartbeat của chúng ta. Các results phát ra từ goroutine là cực kỳ quan trọng (critical), còn các pulses thì không.
- ⑤ Cũng giống như với các done channels, bất cứ khi nào bạn thực hiện một thao tác gửi (send) hoặc nhận (receive), bạn cũng cần bao gồm một `case` cho pulse của heartbeat.

Để ý rằng bởi vì chúng ta có thể đang gửi ra nhiều pulses trong khi chờ đầu vào (input), hoặc nhiều pulses trong khi chờ để gửi results, nên tất cả các câu lệnh `select` đều cần phải nằm bên trong các vòng lặp `for`. Cho đến giờ trông vẫn ổn; vậy làm thế nào để chúng ta tận dụng hàm này và tiêu thụ (consume) các sự kiện mà nó phát ra? Hãy cùng xem nào:

```go
done := make(chan interface{})
time.AfterFunc(10*time.Second, func() { close(done) }) // ①
const timeout = 2 * time.Second                        // ②
heartbeat, results := doWork(done, timeout/2)          // ③
for {
	select {
	case _, ok := <-heartbeat:                         // ④
		if ok == false {
			return
		}
		fmt.Println("pulse")
	case r, ok := <-results:                           // ⑤
		if ok == false {
			return
		}
		fmt.Printf("results %v\n", r.Second())
	case <-time.After(timeout):                        // ⑥
		return
	}
}
```

- ① Chúng ta thiết lập done channel tiêu chuẩn và đóng nó sau 10 giây. Điều này cho goroutine của chúng ta thời gian để làm một chút công việc.
- ② Ở đây chúng ta đặt khoảng thời gian timeout (chờ tối đa) của mình. Chúng ta sẽ dùng nó để gắn kết khoảng heartbeat interval của mình với timeout.
- ③ Ở đây chúng ta truyền vào `timeout/2`. Điều này cho heartbeat của chúng ta thêm một nhịp (tick) để phản hồi, nhờ vậy timeout của chúng ta không quá nhạy cảm.
- ④ Ở đây chúng ta `select` trên heartbeat. Khi không có results, ít nhất chúng ta cũng được đảm bảo một thông điệp từ heartbeat channel cứ mỗi `timeout/2`. Nếu chúng ta không nhận được nó, chúng ta biết rằng có điều gì đó không ổn với chính goroutine đó.
- ⑤ Ở đây chúng ta `select` từ results channel; không có gì cầu kỳ diễn ra ở đây cả.
- ⑥ Ở đây chúng ta timeout (hết giờ) nếu chúng ta đã không nhận được hoặc một heartbeat hoặc một result mới.

Chạy đoạn code này tạo ra:

```
pulse
pulse
results 52
pulse
pulse
results 54
pulse
pulse
results 56
pulse
pulse
results 58
pulse
```

Bạn có thể thấy rằng chúng ta nhận được khoảng hai pulses cho mỗi result, đúng như ý định của chúng ta.

Bây giờ, trong một hệ thống hoạt động đúng cách, heartbeats không thú vị đến vậy. Chúng ta có thể dùng chúng để thu thập số liệu thống kê liên quan đến thời gian nhàn rỗi (idle time), nhưng tính hữu dụng của heartbeats dựa trên khoảng thời gian (interval-based) thực sự tỏa sáng khi goroutine của bạn không hành xử như mong đợi.

Hãy xem xét ví dụ tiếp theo. Chúng ta sẽ mô phỏng một goroutine được viết không đúng cách kèm theo một panic bằng cách dừng goroutine chỉ sau hai vòng lặp, và sau đó không đóng bất kỳ channel nào trong số các channels của chúng ta. Hãy cùng xem:

```go
doWork := func(
	done <-chan interface{},
	pulseInterval time.Duration,
) (<-chan interface{}, <-chan time.Time) {
	heartbeat := make(chan interface{})
	results := make(chan time.Time)
	go func() {
		pulse := time.Tick(pulseInterval)
		workGen := time.Tick(2 * pulseInterval)

		sendPulse := func() {
			select {
			case heartbeat <- struct{}{}:
			default:
			}
		}
		sendResult := func(r time.Time) {
			for {
				select {
				case <-pulse:
					sendPulse()
				case results <- r:
					return
				}
			}
		}
		for i := 0; i < 2; i++ {               // ①
			select {
			case <-done:
				return
			case <-pulse:
				sendPulse()
			case r := <-workGen:
				sendResult(r)
			}
		}
	}()
	return heartbeat, results
}

done := make(chan interface{})
time.AfterFunc(10*time.Second, func() { close(done) })
const timeout = 2 * time.Second
heartbeat, results := doWork(done, timeout/2)
for {
	select {
	case _, ok := <-heartbeat:
		if ok == false {
			return
		}
		fmt.Println("pulse")
	case r, ok := <-results:
		if ok == false {
			return
		}
		fmt.Printf("results %v\n", r)
	case <-time.After(timeout):
		fmt.Println("worker goroutine is not healthy!")
		return
	}
}
```

- ① Đây là panic mô phỏng của chúng ta. Thay vì lặp vô hạn cho đến khi chúng ta được yêu cầu dừng lại, như trong ví dụ trước, chúng ta sẽ chỉ lặp hai lần.

Chạy đoạn code này tạo ra:

```
pulse
pulse
worker goroutine is not healthy!
```


Tuyệt vời! Chỉ trong vòng hai giây, hệ thống của chúng ta nhận ra có điều gì đó không ổn với goroutine và phá vỡ vòng lặp for-select. Bằng cách dùng heartbeat, chúng ta đã tránh được deadlock thành công, và chúng ta vẫn giữ được tính tất định (deterministic) nhờ không phải phụ thuộc vào một timeout dài hơn. Chúng ta sẽ thảo luận cách đẩy khái niệm này đi xa hơn nữa trong mục "Healing Unhealthy Goroutines" (Chữa lành các goroutine không khỏe mạnh) ở trang 188.

Cũng lưu ý rằng heartbeat còn giúp ích cho trường hợp ngược lại: chúng cho chúng ta biết rằng các goroutine chạy lâu (long-running) vẫn còn sống, mà chỉ đang mất một khoảng thời gian để tạo ra một giá trị gửi lên channel values.

Bây giờ hãy chuyển sang xem xét các heartbeat xảy ra ở thời điểm bắt đầu một đơn vị công việc (unit of work). Loại này cực kỳ hữu ích cho việc kiểm thử (test). Dưới đây là một ví dụ gửi một pulse (nhịp) trước mỗi đơn vị công việc:

```go
doWork := func(done <-chan interface{}) (<-chan interface{}, <-chan int) {
    heartbeatStream := make(chan interface{}, 1)
    workStream := make(chan int)
    go func() {
        defer close(heartbeatStream)
        defer close(workStream)

        for i := 0; i < 10; i++ {
            select {
            case heartbeatStream <- struct{}{}:
            default:
            }

            select {
            case <-done:
                return
            case workStream <- rand.Intn(10):
            }
        }
    }()

    return heartbeatStream, workStream
}

done := make(chan interface{})
defer close(done)

heartbeat, results := doWork(done)
for {
    select {
    case _, ok := <-heartbeat:
        if ok {
            fmt.Println("pulse")
        } else {
            return
        }
    case r, ok := <-results:
        if ok {
            fmt.Printf("results %v\n", r)
        } else {
            return
        }
    }
}
```

- Ở đây chúng ta tạo channel heartbeat với một buffer (bộ đệm) bằng một. Điều này đảm bảo rằng luôn có ít nhất một pulse được gửi ra ngoài, ngay cả khi không có ai lắng nghe kịp lúc để cú gửi diễn ra.
- Ở đây chúng ta thiết lập một khối select riêng cho heartbeat. Chúng ta không muốn đưa nó vào cùng khối select với cú gửi trên results, bởi vì nếu bên nhận chưa sẵn sàng nhận kết quả, họ sẽ nhận được một pulse thay vì kết quả, và giá trị hiện tại của kết quả sẽ bị mất. Chúng ta cũng không đưa vào một câu lệnh case cho channel done, vì chúng ta đã có một case default sẽ rơi xuống (fall through) ngay.
- Một lần nữa chúng ta đề phòng trường hợp có thể không có ai lắng nghe các heartbeat của mình. Vì channel heartbeat được tạo với một buffer bằng một, nên nếu có ai đó đang lắng nghe, nhưng không kịp lúc cho pulse đầu tiên, họ vẫn sẽ được thông báo về một pulse.

Chạy đoạn code này tạo ra:

```
pulse
results 1
pulse
results 7
pulse
results 7
pulse
results 9
pulse
results 1
pulse
results 8
pulse
results 5
pulse
results 0
pulse
results 6
pulse
results 0
```

Bạn có thể thấy trong ví dụ này rằng chúng ta nhận được một pulse cho mỗi kết quả, đúng như dự định.

Nơi mà kỹ thuật này thực sự tỏa sáng là khi viết test. Các heartbeat dựa trên khoảng thời gian (interval-based) cũng có thể được dùng theo cùng một cách, nhưng nếu bạn chỉ quan tâm rằng goroutine đã bắt đầu thực hiện công việc của nó hay chưa, thì kiểu heartbeat này đơn giản hơn. Hãy xem xét đoạn code sau:

```go
func DoWork(
    done <-chan interface{},
    nums ...int,
) (<-chan interface{}, <-chan int) {
    heartbeat := make(chan interface{}, 1)
    intStream := make(chan int)
    go func() {
        defer close(heartbeat)
        defer close(intStream)

        time.Sleep(2 * time.Second)

        for _, n := range nums {
            select {
            case heartbeat <- struct{}{}:
            default:
            }

            select {
            case <-done:
                return
            case intStream <- n:
            }
        }
    }()

    return heartbeat, intStream
}
```

- Ở đây chúng ta mô phỏng một loại độ trễ (delay) nào đó trước khi goroutine có thể bắt đầu làm việc. Trong thực tế, đây có thể là đủ mọi thứ và mang tính bất định (nondeterministic). Tôi đã từng thấy những độ trễ gây ra bởi tải CPU (CPU load), tranh chấp ổ đĩa (disk contention), độ trễ mạng (network latency), và cả... yêu tinh (goblins).

Hàm DoWork là một generator khá đơn giản, chuyển đổi các con số mà chúng ta truyền vào thành một stream trên channel mà nó trả về. Hãy thử kiểm thử (test) hàm này. Dưới đây là một ví dụ về một bài test tồi:

```go
func TestDoWork_GeneratesAllNumbers(t *testing.T) {
    done := make(chan interface{})
    defer close(done)

    intSlice := []int{0, 1, 2, 3, 5}
    _, results := DoWork(done, intSlice...)

    for i, expected := range intSlice {
        select {
        case r := <-results:
            if r != expected {
                t.Errorf(
                    "index %v: expected %v, but received %v,",
                    i,
                    expected,
                    r,
                )
            }
        case <-time.After(1 * time.Second):
            t.Fatal("test timed out")
        }
    }
}
```

- Ở đây chúng ta đặt timeout sau một khoảng thời gian mà ta cho là hợp lý, để ngăn một goroutine bị hỏng làm deadlock bài test của chúng ta.

Chạy bài test này tạo ra:

```
go test ./bad_concurrent_test.go
--- FAIL: TestDoWork_GeneratesAllNumbers (1.00s)
        bad_concurrent_test.go:46: test timed out
FAIL
FAIL    command-line-arguments  1.002s
```


Bài test này tệ vì nó mang tính nondeterministic (không tất định). Trong hàm ví dụ của chúng ta, tôi đã đảm bảo bài test này luôn luôn thất bại, nhưng nếu tôi gỡ bỏ lệnh `time.Sleep`, tình hình thực ra còn tệ hơn: bài test này lúc thì pass, lúc thì fail.

Trước đó chúng ta đã đề cập rằng các yếu tố bên ngoài tiến trình có thể khiến goroutine mất nhiều thời gian hơn để đến được lần lặp (iteration) đầu tiên của nó. Thậm chí ngay cả việc goroutine có được lập lịch (scheduled) hay không ngay từ đầu cũng là một mối lo. Điểm mấu chốt là chúng ta không thể được đảm bảo rằng lần lặp đầu tiên của goroutine sẽ xảy ra trước khi timeout của chúng ta đạt tới, và vì thế chúng ta bắt đầu phải suy nghĩ theo kiểu xác suất: khả năng cao đến đâu rằng timeout này sẽ đủ lớn (significant)? Chúng ta có thể tăng timeout lên, nhưng điều đó nghĩa là các lần thất bại sẽ mất rất nhiều thời gian, do đó làm chậm bộ test suite của chúng ta.

Đây là một tình thế cực kỳ, cực kỳ tệ hại để rơi vào. Đội ngũ không còn biết liệu họ có thể tin một lần test failure (thất bại của bài test) hay không và bắt đầu phớt lờ các thất bại — toàn bộ nỗ lực bắt đầu tan rã.

May mắn thay, với một heartbeat thì điều này được giải quyết dễ dàng. Dưới đây là một bài test mang tính deterministic (tất định):

```go
func TestDoWork_GeneratesAllNumbers(t *testing.T) {
    done := make(chan interface{})
    defer close(done)
    intSlice := []int{0, 1, 2, 3, 5}

    heartbeat, results := DoWork(done, intSlice...)

    <-heartbeat // ①

    i := 0
    for r := range results {
        if expected := intSlice[i]; r != expected {
            t.Errorf("index %v: expected %v, but received %v,", i, expected, r)
        }
        i++
    }
}
```

- ① Ở đây chúng ta chờ goroutine phát tín hiệu rằng nó đang bắt đầu xử lý một lần lặp (iteration).

Chạy bài test này tạo ra kết quả đầu ra như sau:

```
ok      command-line-arguments      2.002s
```

Nhờ có heartbeat, chúng ta có thể viết bài test của mình một cách an toàn mà không cần dùng timeout. Rủi ro duy nhất chúng ta gặp phải là một trong các lần lặp của mình mất một khoảng thời gian dài bất thường (inordinate). Nếu điều đó quan trọng đối với chúng ta, chúng ta có thể tận dụng các heartbeat dựa trên interval (interval-based heartbeat) an toàn hơn và đạt được sự an toàn hoàn hảo.

Dưới đây là một ví dụ về một bài test tận dụng các heartbeat dựa trên interval:

```go
func DoWork(
    done <-chan interface{},
    pulseInterval time.Duration,
    nums ...int,
) (<-chan interface{}, <-chan int) {
    heartbeat := make(chan interface{}, 1)
    intStream := make(chan int)
    go func() {
        defer close(heartbeat)
        defer close(intStream)

        time.Sleep(2 * time.Second)

        pulse := time.Tick(pulseInterval)
    numLoop: // ①
        for _, n := range nums {
            for { // ②
                select {
                case <-done:
                    return
                case <-pulse:
                    select {
                    case heartbeat <- struct{}{}:
                    default:
                    }
                case intStream <- n:
                    continue numLoop // ③
                }
            }
        }
    }()

    return heartbeat, intStream
}

func TestDoWork_GeneratesAllNumbers(t *testing.T) {
    done := make(chan interface{})
    defer close(done)
    intSlice := []int{0, 1, 2, 3, 5}
    const timeout = 2 * time.Second

    heartbeat, results := DoWork(done, timeout/2, intSlice...)

    <-heartbeat // ④

    i := 0
    for {
        select {
        case r, ok := <-results:
            if ok == false {
                return
            } else if expected := intSlice[i]; r != expected {
                t.Errorf(
                    "index %v: expected %v, but received %v,",
                    i,
                    expected,
                    r,
                )
            }
            i++
        case <-heartbeat: // ⑤
        case <-time.After(timeout):
            t.Fatal("test timed out")
        }
    }
}
```

- ① Chúng ta cần hai vòng lặp: một để range (duyệt) trên danh sách số của mình, và vòng lặp bên trong này để chạy cho đến khi con số được gửi thành công trên `intStream`.
- ② Ở đây chúng ta dùng một label (nhãn) để việc continue (tiếp tục) từ vòng lặp bên trong đơn giản hơn một chút.
- ③ Ở đây chúng ta tiếp tục thực thi vòng lặp bên ngoài.
- ④ Chúng ta vẫn chờ heartbeat đầu tiên xảy ra để báo hiệu rằng chúng ta đã đi vào trong vòng lặp của goroutine.
- ⑤ Ở đây chúng ta cũng select trên heartbeat để giữ cho timeout không xảy ra.

Chạy bài test này tạo ra:

```
ok      command-line-arguments      3.002s
```

Có lẽ bạn đã nhận thấy rằng phiên bản này của bài test kém rõ ràng hơn nhiều. Cái logic về thứ mà chúng ta đang test trở nên hơi rối rắm. Vì lý do này — nếu bạn khá chắc chắn rằng vòng lặp của goroutine sẽ không ngừng thực thi một khi nó đã bắt đầu — tôi khuyến nghị chỉ nên block (chặn) trên heartbeat đầu tiên rồi sau đó rơi vào một câu lệnh `range` đơn giản. Bạn có thể viết các bài test riêng biệt để test một cách cụ thể cho việc thất bại trong việc đóng channel, cho việc các lần lặp của vòng lặp mất quá nhiều thời gian, và bất kỳ vấn đề nào khác liên quan đến timing (định thời).

Heartbeat không phải là hoàn toàn cần thiết khi viết code concurrent, nhưng mục này đã chứng minh tính hữu ích của chúng. Đối với bất kỳ goroutine chạy lâu dài (long-running) nào, hoặc các goroutine cần được test, tôi hết sức khuyến nghị dùng pattern này.


## Replicated Requests (Yêu cầu nhân bản)

Với một số ứng dụng, việc nhận được phản hồi nhanh nhất có thể là ưu tiên hàng đầu. Ví dụ, có thể ứng dụng đang phục vụ một HTTP request của người dùng, hoặc đang truy xuất một khối dữ liệu (blob) đã được nhân bản. Trong những trường hợp này, bạn có thể thực hiện một sự đánh đổi: bạn có thể nhân bản (replicate) request tới nhiều handler (bộ xử lý) khác nhau (dù chúng là các goroutine, các process, hay các server), và một trong số chúng sẽ trả về kết quả nhanh hơn những cái còn lại; khi đó bạn có thể trả về kết quả ngay lập tức. Nhược điểm là bạn sẽ phải tiêu tốn tài nguyên để duy trì nhiều bản sao của các handler đang chạy.

Nếu việc nhân bản này được thực hiện trong bộ nhớ (in-memory), nó có thể không quá tốn kém, nhưng nếu việc nhân bản các handler đòi hỏi phải nhân bản các process, các server, hay thậm chí cả các trung tâm dữ liệu (data center), thì điều này có thể trở nên khá tốn kém. Quyết định mà bạn sẽ phải đưa ra là liệu chi phí có xứng đáng với lợi ích hay không.

Hãy cùng xem làm thế nào bạn có thể nhân bản các request bên trong một process đơn lẻ. Chúng ta sẽ dùng nhiều goroutine để đóng vai trò là các request handler, và các goroutine sẽ ngủ (sleep) trong một khoảng thời gian ngẫu nhiên từ một đến sáu nanogiây để mô phỏng tải (load). Điều này sẽ cho chúng ta những handler trả về kết quả ở các thời điểm khác nhau và sẽ cho phép chúng ta thấy việc này có thể dẫn đến kết quả nhanh hơn như thế nào.

Dưới đây là một ví dụ nhân bản một request giả lập trên 10 handler:

```go
doWork := func(
	done <-chan interface{},
	id int,
	wg *sync.WaitGroup,
	result chan<- int,
) {
	started := time.Now()
	defer wg.Done()

	// Mô phỏng tải ngẫu nhiên
	simulatedLoadTime := time.Duration(1+rand.Intn(5)) * time.Second
	select {
	case <-done:
	case <-time.After(simulatedLoadTime):
	}

	select {
	case <-done:
	case result <- id:
	}

	took := time.Since(started)
	// Hiển thị xem các handler đáng lẽ đã mất bao lâu
	if took < simulatedLoadTime {
		took = simulatedLoadTime
	}
	fmt.Printf("%v took %v\n", id, took)
}

done := make(chan interface{})
result := make(chan int)
var wg sync.WaitGroup
wg.Add(10)

for i := 0; i < 10; i++ {
	go doWork(done, i, &wg, result) // ①
}

firstReturned := <-result // ②
close(done)               // ③
wg.Wait()
fmt.Printf("Received an answer from #%v\n", firstReturned)
```

① Ở đây chúng ta khởi động 10 handler để xử lý các request của mình.

② Dòng này lấy giá trị đầu tiên được trả về từ nhóm các handler.

③ Ở đây chúng ta hủy (cancel) tất cả các handler còn lại. Việc này đảm bảo chúng không tiếp tục làm công việc không cần thiết.

Chạy đoạn code này tạo ra kết quả:

```
8 took 1.000211046s
4 took 3s
9 took 2s
1 took 1.000568933s
7 took 2s
3 took 1.000590992s
5 took 5s
0 took 3s
6 took 4s
2 took 2s
Received an answer from #8
```

Trong lần chạy này, có vẻ như handler #8 đã trả về nhanh nhất. Lưu ý rằng trong phần output chúng ta đang hiển thị mỗi handler đáng lẽ đã mất bao lâu để bạn có thể cảm nhận được kỹ thuật này có thể tiết kiệm được bao nhiêu thời gian. Hãy tưởng tượng nếu bạn chỉ khởi động một handler duy nhất và nó tình cờ là handler #5. Thay vì chỉ phải chờ hơn một giây để request được xử lý, bạn đáng lẽ đã phải chờ tới năm giây.

Lưu ý duy nhất (caveat) đối với cách tiếp cận này là tất cả các handler của bạn cần có cơ hội ngang nhau để phục vụ request. Nói cách khác, bạn sẽ không có cơ hội nhận được thời gian nhanh nhất từ một handler không thể phục vụ được request. Như tôi đã đề cập, bất kỳ tài nguyên nào mà các handler đang sử dụng để làm công việc của chúng thì cũng cần phải được nhân bản theo.

Một biểu hiện khác của cùng vấn đề này là tính đồng nhất (uniformity). Nếu các handler của bạn quá giống nhau, thì khả năng bất kỳ handler nào trở thành một ngoại lệ (outlier) sẽ nhỏ hơn. Bạn chỉ nên nhân bản các request kiểu này ra tới những handler có các điều kiện thời gian chạy (runtime conditions) khác nhau: các process khác nhau, các máy (machine) khác nhau, các đường dẫn (path) tới một kho dữ liệu (data store) khác nhau, hoặc thậm chí quyền truy cập tới những kho dữ liệu hoàn toàn khác nhau.

Mặc dù việc này có thể tốn kém để thiết lập và duy trì, nhưng nếu tốc độ là mục tiêu của bạn, thì đây là một kỹ thuật có giá trị. Ngoài ra, kỹ thuật này một cách tự nhiên còn cung cấp khả năng chịu lỗi (fault tolerance) và khả năng mở rộng (scalability).


## Rate Limiting (Giới hạn tần suất)

Nếu bạn từng làm việc với một API của một dịch vụ nào đó, nhiều khả năng bạn đã phải đối mặt với rate limiting (giới hạn tần suất), tức là việc ràng buộc số lần một loại tài nguyên nào đó được truy cập xuống một con số hữu hạn nào đó trên mỗi đơn vị thời gian. Tài nguyên đó có thể là bất cứ thứ gì: các kết nối API, các thao tác đọc/ghi đĩa (disk reads/writes), các gói tin mạng (network packets), các lỗi (errors).

Bạn đã bao giờ tự hỏi tại sao các dịch vụ lại đặt ra rate limit hay chưa? Tại sao không cho phép truy cập hệ thống một cách không bị kiềm chế? Câu trả lời hiển nhiên nhất là khi rate limit một hệ thống, bạn sẽ ngăn chặn được cả những lớp (class) vector tấn công nhắm vào hệ thống của mình. Nếu những người dùng có ác ý có thể truy cập hệ thống của bạn nhanh hết mức mà tài nguyên của họ cho phép, họ có thể làm đủ mọi chuyện.

Ví dụ, họ có thể làm đầy đĩa (disk) của dịch vụ của bạn bằng các thông điệp log hoặc bằng các request hợp lệ. Nếu bạn đã cấu hình sai cơ chế xoay vòng log (log rotation), họ thậm chí có thể thực hiện một hành vi độc hại nào đó rồi tạo ra đủ nhiều request để mọi dấu vết của hoạt động đó bị xoay vòng ra khỏi log và đi vào /dev/null. Họ có thể cố gắng brute-force (dò vét cạn) để truy cập một tài nguyên, hoặc có lẽ họ chỉ đơn giản thực hiện một cuộc tấn công từ chối dịch vụ phân tán (distributed denial of service attack). Vấn đề ở đây là: nếu bạn không rate limit các request đến hệ thống của mình, bạn không thể dễ dàng bảo mật nó.

Việc sử dụng với mục đích xấu không phải là lý do duy nhất. Trong các hệ thống phân tán (distributed systems), một người dùng hợp pháp cũng có thể làm suy giảm hiệu năng của hệ thống đối với những người dùng khác nếu họ thực hiện các thao tác ở một khối lượng đủ lớn, hoặc nếu đoạn code mà họ đang chạy có lỗi (buggy). Điều này thậm chí có thể gây ra những vòng xoáy tử thần (death-spirals) mà chúng ta đã thảo luận trước đó. Đứng từ góc độ sản phẩm, đây là điều tồi tệ! Thông thường bạn muốn đưa ra một loại cam kết nào đó với người dùng về mức hiệu năng mà họ có thể kỳ vọng một cách nhất quán. Nếu một người dùng có thể tác động đến cam kết đó, bạn sẽ gặp rắc rối to. Mô hình tư duy (mental model) của một người dùng thường là việc họ truy cập hệ thống được cô lập trong một hộp cát (sandboxed) và không thể tác động đến cũng như bị tác động bởi hoạt động của những người dùng khác. Nếu bạn phá vỡ mô hình tư duy đó, hệ thống của bạn có thể tạo cảm giác như được thiết kế không tốt, và thậm chí khiến người dùng tức giận hoặc rời bỏ.

Ngay cả khi chỉ có một người dùng duy nhất, rate limit vẫn có thể có lợi. Rất nhiều khi, các hệ thống được phát triển để hoạt động tốt trong trường hợp sử dụng phổ biến, nhưng có thể bắt đầu cư xử khác đi trong những hoàn cảnh khác nhau. Trong các hệ thống phức tạp như các hệ thống phân tán, hiệu ứng này có thể lan truyền tầng tầng lớp lớp (cascade) qua toàn bộ hệ thống và gây ra những hậu quả nghiêm trọng, ngoài ý muốn. Có thể dưới tải nặng, bạn bắt đầu làm rớt các gói tin (dropping packets), điều này khiến cơ sở dữ liệu phân tán của bạn mất quorum (số lượng tối thiểu cần thiết) và ngừng chấp nhận các thao tác ghi (writes), điều này khiến các request đang tồn tại của bạn thất bại, điều này khiến… Bạn có thể thấy điều này là một chuyện tệ hại như thế nào. Không hiếm gặp việc các hệ thống tự thực hiện một kiểu tấn công DDoS lên chính chúng trong những trường hợp như thế này!

> **Một câu chuyện từ thực địa**
>
> Tôi từng làm việc với một hệ thống phân tán mở rộng (scale) công việc theo cách song song bằng cách khởi động các tiến trình (process) mới (điều này cho phép nó mở rộng theo chiều ngang ra nhiều máy). Mỗi tiến trình sẽ mở một kết nối cơ sở dữ liệu, đọc một ít dữ liệu, và thực hiện một số phép tính. Trong một thời gian, chúng tôi đã rất thành công trong việc mở rộng hệ thống theo cách này để đáp ứng nhu cầu của khách hàng. Tuy nhiên, sau một thời gian, mức sử dụng hệ thống tăng lên đến mức mà các thao tác đọc từ cơ sở dữ liệu bắt đầu bị timeout.
>
> Các quản trị viên cơ sở dữ liệu của chúng tôi đã lục lọi qua các log để cố gắng tìm ra điều gì đang sai sót. Cuối cùng, họ phát hiện ra rằng vì không có rate limit nào được thiết lập cho bất cứ thứ gì trên hệ thống, các tiến trình đang giẫm đạp lên nhau. Tranh chấp đĩa (disk contention) tăng vọt lên 100% và giữ nguyên ở đó khi các tiến trình khác nhau cố gắng đọc dữ liệu từ những phần khác nhau của đĩa. Điều này đến lượt nó dẫn đến một kiểu vòng lặp round-robin timeout-retry đầy tàn nhẫn (sadistic). Các công việc (job) sẽ không bao giờ hoàn thành.
>
> Một hệ thống đã được thiết kế để đặt giới hạn lên số lượng kết nối có thể có trên cơ sở dữ liệu, và các rate limit được đặt lên số bit trên giây mà một kết nối có thể đọc, và các vấn đề biến mất. Khách hàng phải chờ lâu hơn để các công việc của họ hoàn thành, nhưng chúng đã hoàn thành, và chúng tôi đã có thể thực hiện việc lập kế hoạch dung lượng (capacity planning) một cách đúng đắn để mở rộng dung lượng của hệ thống theo một cách có cấu trúc.

Rate limit cho phép bạn lập luận (reason) về hiệu năng và sự ổn định của hệ thống của mình bằng cách ngăn không cho nó rơi ra ngoài những ranh giới mà bạn đã khảo sát từ trước. Nếu bạn cần mở rộng những ranh giới đó, bạn có thể làm vậy theo một cách có kiểm soát sau rất nhiều lần kiểm thử và cà phê.

Trong những kịch bản mà bạn tính phí cho việc truy cập hệ thống của mình, rate limit có thể duy trì một mối quan hệ lành mạnh với khách hàng. Bạn có thể cho phép họ dùng thử hệ thống dưới những rate limit bị ràng buộc rất chặt. Google làm điều này với các sản phẩm đám mây (cloud offerings) của họ và thành công lớn.

Sau khi họ đã trở thành khách hàng trả tiền, rate limit thậm chí có thể bảo vệ chính người dùng của bạn. Bởi vì hầu hết thời gian việc truy cập hệ thống là theo kiểu lập trình (programmatic), nên rất dễ để mắc phải một lỗi (bug) truy cập hệ thống trả phí của bạn theo kiểu mất kiểm soát (runaway). Đây có thể là một sai lầm rất tốn kém và đặt cả hai bên vào tình thế khó xử là phải quyết định nên làm gì: liệu chủ sở hữu dịch vụ có chịu mất tiền và bỏ qua việc truy cập ngoài ý muốn đó, hay người dùng bị buộc phải thanh toán hóa đơn, điều có thể làm xấu đi mối quan hệ một cách vĩnh viễn?

Rate limit thường được nghĩ đến từ góc độ của những người xây dựng các tài nguyên đang bị giới hạn, nhưng rate limiting cũng có thể được chính người dùng tận dụng. Nếu tôi chỉ vừa mới đang hiểu cách tận dụng API của một dịch vụ, sẽ rất yên tâm nếu có thể giảm các rate limit xuống thật thấp để tôi biết rằng mình sẽ không tự bắn vào chân mình.

Hy vọng tôi đã đưa ra đủ lý lẽ để thuyết phục bạn rằng rate limit là tốt ngay cả khi bạn đặt những giới hạn mà bạn nghĩ sẽ không bao giờ chạm tới. Chúng khá đơn giản để tạo ra, và chúng giải quyết được rất nhiều vấn đề đến mức khó mà biện minh cho việc không sử dụng chúng.

Vậy chúng ta sẽ triển khai rate limit trong Go như thế nào?

Hầu hết việc rate limiting được thực hiện bằng cách tận dụng một thuật toán có tên là token bucket (cái thùng đựng token). Nó rất dễ hiểu, và cũng tương đối dễ triển khai. Hãy cùng xem xét lý thuyết đằng sau nó.

Hãy giả định rằng để sử dụng một tài nguyên, bạn phải có một access token (token truy cập) cho tài nguyên đó. Không có token, request của bạn sẽ bị từ chối. Bây giờ hãy hình dung những token này được lưu trong một cái bucket (thùng), chờ được lấy ra để sử dụng. Cái bucket có độ sâu (depth) là _d_, cho biết nó có thể chứa _d_ access token tại một thời điểm. Ví dụ, nếu bucket có độ sâu là năm, nó có thể chứa năm token.

Bây giờ, mỗi lần bạn cần truy cập một tài nguyên, bạn thò tay vào bucket và lấy ra một token. Nếu bucket của bạn chứa năm token, và bạn truy cập tài nguyên năm lần, bạn sẽ có thể làm được; nhưng đến lần thử thứ sáu, sẽ không có access token nào khả dụng. Lúc đó bạn hoặc phải xếp request của mình vào hàng đợi (queue) cho đến khi có một token trở nên khả dụng, hoặc từ chối request.

Dưới đây là một bảng thời gian để giúp hình dung khái niệm này. _time_ biểu thị độ chênh thời gian (time-delta) tính bằng giây, _bucket_ biểu thị số lượng request token trong bucket, và một chữ _tok_ trong cột _request_ ký hiệu một request thành công. (Trong bảng thời gian này và các bảng thời gian sau, chúng ta sẽ giả định rằng các request là tức thời để đơn giản hóa việc hình dung.)

| time | bucket | request |
| ---- | ------ | ------- |
| 0 | 5 | tok |
| 0 | 4 | tok |
| 0 | 3 | tok |
| 0 | 2 | tok |
| 0 | 1 | tok |
| 0 | 0 | |
| 1 | 0 | |

Bạn có thể thấy rằng chúng ta có thể thực hiện được cả năm request trước giây đầu tiên, và sau đó chúng ta bị chặn lại vì không còn token nào khả dụng để sử dụng nữa.

Cho đến giờ, điều này khá đơn giản và dễ hiểu. Còn về việc bổ sung lại các token thì sao; liệu chúng ta có bao giờ nhận được những token mới không? Trong thuật toán token bucket, chúng ta định nghĩa _r_ là tốc độ (rate) mà tại đó các token được thêm trở lại vào bucket. Nó có thể là một token mỗi nanosecond, hoặc một token mỗi phút. Đây trở thành cái mà chúng ta thường nghĩ đến với tên gọi rate limit: bởi vì chúng ta phải chờ cho đến khi các token mới trở nên khả dụng, nên chúng ta giới hạn các thao tác của mình theo đúng tốc độ làm mới (refresh rate) đó.

Dưới đây là một ví dụ về một token bucket có độ sâu là một, và tốc độ là 1 token/giây:


Bạn có thể thấy rằng chúng ta có thể thực hiện cả năm request trước mốc một giây đầu tiên, và sau đó chúng ta bị chặn (blocked) vì không còn token nào để sử dụng nữa.

Cho đến lúc này thì mọi thứ khá đơn giản. Vậy còn việc nạp lại (replenishing) token thì sao; liệu chúng ta có bao giờ nhận được token mới không? Trong thuật toán token bucket, chúng ta định nghĩa r là tốc độ (rate) mà token được thêm trở lại vào bucket. Tốc độ đó có thể là một token mỗi nanosecond, hoặc một token mỗi phút. Đây chính là cái mà chúng ta thường nghĩ đến như là rate limit (giới hạn tốc độ): bởi vì chúng ta phải chờ cho đến khi token mới trở nên có sẵn, nên chúng ta giới hạn các thao tác của mình theo tốc độ nạp lại (refresh rate) đó.

Dưới đây là một ví dụ về token bucket có độ sâu (depth) bằng một, và tốc độ (rate) bằng 1 token/giây:

_(Hình 5-?: Biểu đồ token bucket với depth = 1, rate = 1 token/giây. Trục `time` (thời gian) chạy theo các mốc 0, 1, 2, 3, 4. Hàng `bucket` cho biết số token còn lại trong bucket tại mỗi mốc, hàng `request` (`tok`) đánh dấu các request lấy token. Tại time = 0: bucket có 1 token, một request lấy token (`tok`) làm bucket về 0. Tại time = 1: bucket được nạp lại lên 1; tại time = 2: một request `tok` đưa bucket về 0; tại time = 3: bucket nạp lại lên 1; tại time = 4: một request `tok` đưa bucket về 0. Nói cách khác, sau request đầu tiên ngay lập tức, ta chỉ thực hiện được một request mỗi hai giây.)_

Bạn có thể thấy rằng chúng ta có thể thực hiện một request ngay lập tức, nhưng sau đó chúng ta bị giới hạn ở một request mỗi hai giây (one request every other second). Việc giới hạn tốc độ (rate limitation) của chúng ta đang hoạt động một cách tuyệt vời!

Vậy là bây giờ chúng ta có hai tham số có thể tinh chỉnh: có bao nhiêu token sẵn sàng để sử dụng ngay lập tức — d, độ sâu (depth) của bucket — và tốc độ mà chúng được nạp lại — r. Giữa hai tham số này, chúng ta có thể kiểm soát cả burstiness (tính bùng phát) lẫn rate limit tổng thể.

Burstiness đơn giản nghĩa là có bao nhiêu request có thể được thực hiện khi bucket đầy.

Dưới đây là một ví dụ về token bucket có độ sâu (depth) bằng năm, và tốc độ (rate) bằng 0.5 token/giây:

_(Hình 5-?: Biểu đồ token bucket với depth = 5, rate = 0.5 token/giây. Tại time = 0: bucket bắt đầu với 5 token, rồi năm request liên tiếp (`tok`) rút bucket lần lượt xuống 4, 3, 2, 1, 0. Sau đó tốc độ nạp lại chỉ là 0.5 token/giây nên bucket nạp lại chậm: tại time = 1 bucket vẫn ở 0 (đang ở mức 0.5); tại time = 2 đủ 1 token và một request `tok` đưa bucket về 0; tại time = 3 lại ở 0 (mức 0.5); tại time = 4 đủ 1 token và một request `tok` đưa bucket về 0. Nói cách khác: bùng phát năm request ở đầu, sau đó bị giới hạn một request mỗi hai giây.)_

Ở đây, chúng ta có thể thực hiện ngay lập tức năm request, sau thời điểm đó chúng ta bị giới hạn ở một request mỗi hai giây. Phần bùng phát (burst) của chúng ta nằm ở phần đầu.

Hãy lưu ý rằng người dùng có thể không tiêu thụ toàn bộ bucket token trong một luồng dài liên tục. Độ sâu của bucket chỉ kiểm soát dung lượng (capacity) của bucket. Dưới đây là một ví dụ về một người dùng đã có một burst gồm hai request, và sau đó bốn giây sau, lại có một burst gồm năm request:

_(Hình 5-?: Biểu đồ token bucket minh họa người dùng không dùng hết bucket trong một luồng. Bucket có depth = 5. Tại time = 0: bucket có 5 token, hai request (`tok`) đưa bucket xuống 4 rồi 3 (đó là burst gồm hai request). Sau đó người dùng nghỉ và bucket được nạp dần trở lại: tại time = 1 bucket ở 3, time = 2 ở 4, time = 3 ở 5, time = 4 ở 5 (đã đầy trở lại, không vượt quá dung lượng). Tiếp theo tại time = 5: người dùng thực hiện một burst gồm năm request (`tok`) làm bucket rút lần lượt từ 5 xuống 4, 3, 2, 1, 0.)_


Khi một người dùng còn token khả dụng, tính burstiness (tính bùng phát) cho phép truy cập hệ thống chỉ bị giới hạn bởi khả năng của bên gọi (caller). Đối với những người dùng chỉ truy cập hệ thống một cách ngắt quãng (intermittently), nhưng muốn hoàn tất một vòng (round-trip) càng nhanh càng tốt khi họ có truy cập, thì các burst (đợt bùng phát) là điều hay có. Bạn chỉ cần đảm bảo hoặc là hệ thống của bạn có thể xử lý được tất cả người dùng cùng burst một lúc, hoặc là về mặt thống kê khó có khả năng đủ nhiều người dùng burst cùng một thời điểm để ảnh hưởng đến hệ thống của bạn. Dù bằng cách nào, một rate limit (giới hạn tốc độ) cho phép bạn chấp nhận một rủi ro có tính toán.

Hãy đưa thuật toán này vào sử dụng và xem một chương trình Go có thể hành xử như thế nào khi được viết dựa trên một implementation (cài đặt) của thuật toán token bucket.

Hãy giả vờ rằng chúng ta có quyền truy cập vào một API, và một Go client đã được cung cấp để sử dụng nó. API này có hai endpoint: một để đọc một file, và một để phân giải (resolve) một tên miền (domain name) thành một địa chỉ IP. Để cho đơn giản, tôi sẽ lược bỏ mọi tham số (argument) và giá trị trả về (return value) mà thực tế sẽ cần để truy cập một dịch vụ. Vậy đây là client của chúng ta:

```go
func Open() *APIConnection {
	return &APIConnection{}
}

type APIConnection struct{}

func (a *APIConnection) ReadFile(ctx context.Context) error {
	// Giả vờ rằng chúng ta làm việc gì đó ở đây
	return nil
}

func (a *APIConnection) ResolveAddress(ctx context.Context) error {
	// Giả vờ rằng chúng ta làm việc gì đó ở đây
	return nil
}
```

Vì về mặt lý thuyết request (yêu cầu) này đang đi qua mạng (over the wire), chúng ta nhận một `context.Context` làm tham số đầu tiên phòng trường hợp chúng ta cần hủy (cancel) request hoặc truyền các giá trị sang server. Khá tiêu chuẩn.

Bây giờ chúng ta sẽ tạo một driver (chương trình điều khiển) đơn giản để truy cập API này. Driver cần đọc 10 file và phân giải 10 địa chỉ, nhưng các file và các địa chỉ không có liên hệ gì với nhau, và do đó driver có thể thực hiện các lệnh gọi API này concurrent (đồng thời) với nhau. Về sau điều này sẽ giúp tạo áp lực (stress) lên `APIClient` của chúng ta và rèn luyện (exercise) rate limiter của chúng ta.

```go
func main() {
	defer log.Printf("Done.")
	log.SetOutput(os.Stdout)
	log.SetFlags(log.Ltime | log.LUTC)

	apiConnection := Open()
	var wg sync.WaitGroup
	wg.Add(20)

	for i := 0; i < 10; i++ {
		go func() {
			defer wg.Done()
			err := apiConnection.ReadFile(context.Background())
			if err != nil {
				log.Printf("cannot ReadFile: %v", err)
			}
			log.Printf("ReadFile")
		}()
	}

	for i := 0; i < 10; i++ {
		go func() {
			defer wg.Done()
			err := apiConnection.ResolveAddress(context.Background())
			if err != nil {
				log.Printf("cannot ResolveAddress: %v", err)
			}
			log.Printf("ResolveAddress")
		}()
	}

	wg.Wait()
}
```

Chạy đoạn code này tạo ra:

```
20:13:13 ResolveAddress
20:13:13 ReadFile
20:13:13 ResolveAddress
20:13:13 ReadFile
20:13:13 ReadFile
20:13:13 ReadFile
20:13:13 ReadFile
20:13:13 ResolveAddress
20:13:13 ResolveAddress
20:13:13 ReadFile
20:13:13 ResolveAddress
20:13:13 ResolveAddress
20:13:13 ResolveAddress
20:13:13 ResolveAddress
20:13:13 ResolveAddress
20:13:13 ResolveAddress
20:13:13 ReadFile
20:13:13 ReadFile
20:13:13 ReadFile
20:13:13 ReadFile
20:13:13 Done.
```

Chúng ta có thể thấy rằng tất cả các request API được xử lý (fielded) gần như đồng thời. Chúng ta chưa thiết lập rate limiting nào cả, và vì vậy các client của chúng ta được tự do truy cập hệ thống với tần suất tùy thích. Bây giờ là lúc thích hợp để nhắc bạn rằng một bug có thể tồn tại trong driver của chúng ta dẫn đến một vòng lặp vô hạn (infinite loop). Nếu không có rate limiting, tôi có thể phải chằm chằm nhìn vào một hóa đơn khó chịu.

Được rồi, vậy hãy giới thiệu một rate limiter! Tôi sẽ làm điều đó bên trong `APIConnection`, nhưng thông thường một rate limiter sẽ chạy trên một server để người dùng không thể vượt qua (bypass) nó một cách dễ dàng. Các hệ thống production cũng có thể bao gồm một rate limiter ở phía client (client-side) để giúp ngăn client thực hiện những lệnh gọi không cần thiết chỉ để rồi bị từ chối, nhưng đó là một tối ưu hóa (optimization). Với mục đích của chúng ta, một rate limiter ở phía client giữ cho mọi thứ đơn giản.

Chúng ta sẽ xem xét các ví dụ sử dụng một implementation của token bucket rate limiter từ package `golang.org/x/time/rate`. Tôi chọn package này vì đây là package gần với thư viện chuẩn (standard library) nhất mà tôi có thể tìm được. Chắc chắn có những package khác ngoài kia làm cùng một việc với nhiều tính năng phụ trợ (bells and whistles) hơn, và những package đó có thể phục vụ bạn tốt hơn khi dùng trong các hệ thống production. Package `golang.org/x/time/rate` khá đơn giản, nên nó sẽ hoạt động tốt cho mục đích của chúng ta.

Hai cách đầu tiên mà chúng ta sẽ tương tác với package này là kiểu `Limit` và hàm `NewLimiter`, được định nghĩa ở đây:

```go
// Limit định nghĩa tần suất tối đa của một số sự kiện (event). Limit được
// biểu diễn bằng số sự kiện trên mỗi giây. Một Limit bằng zero thì không cho phép
// sự kiện nào.
type Limit float64

// NewLimiter trả về một Limiter mới cho phép các sự kiện lên tới tốc độ (rate) r
// và cho phép các burst với nhiều nhất là b token.
func NewLimiter(r Limit, b int) *Limiter
```

Trong `NewLimiter`, chúng ta thấy hai tham số quen thuộc: `r` và `b`. `r` là rate (tốc độ) mà chúng ta đã thảo luận trước đây, và `b` là bucket depth (độ sâu của bucket) mà chúng ta đã thảo luận.

Package `rates` cũng định nghĩa một phương thức trợ giúp (helper method), `Every`, để hỗ trợ chuyển đổi một `time.Duration` thành một `Limit`:

```go
// Every chuyển đổi một khoảng thời gian tối thiểu giữa các sự kiện thành một Limit.
func Every(interval time.Duration) Limit
```

Hàm `Every` thì hợp lý, nhưng tôi muốn thảo luận về các rate limit theo số lượng thao tác (operation) trên mỗi đơn vị đo thời gian, chứ không phải theo khoảng thời gian (interval) giữa các request. Chúng ta có thể biểu diễn điều này như sau:

```go
rate.Limit(events/timePeriod.Seconds())
```

Nhưng tôi không muốn phải gõ cái đó mỗi lần, và hàm `Every` có một số logic đặc biệt sẽ trả về `rate.Inf` — một dấu hiệu cho biết rằng không có giới hạn nào — nếu interval được cung cấp bằng zero. Vì lý do đó, chúng ta sẽ biểu diễn hàm trợ giúp (helper function) của mình theo hàm `Every`:

```go
func Per(eventCount int, duration time.Duration) rate.Limit {
	return rate.Every(duration / time.Duration(eventCount))
}
```

Sau khi chúng ta tạo một `rate.Limiter`, chúng ta sẽ muốn dùng nó để chặn (block) các request của mình cho đến khi chúng ta được cấp một access token. Chúng ta có thể làm điều đó với phương thức `Wait`, vốn chỉ đơn giản gọi `WaitN` với một tham số bằng 1:

```go
// Wait là dạng viết tắt của WaitN(ctx, 1).
func (lim *Limiter) Wait(ctx context.Context)

// WaitN chặn cho đến khi lim cho phép n sự kiện xảy ra.
// Nó trả về một error nếu n vượt quá burst size của Limiter, Context bị
// hủy (canceled), hoặc thời gian chờ dự kiến vượt quá Deadline của Context.
func (lim *Limiter) WaitN(ctx context.Context, n int) (err error)
```


Bây giờ chúng ta đã có đầy đủ các thành phần cần thiết để bắt đầu rate limiting (giới hạn tốc độ) cho các API request của mình. Hãy chỉnh sửa kiểu `APIConnection` và thử nghiệm xem sao!

```go
func Open() *APIConnection {
	return &APIConnection{
		rateLimiter: rate.NewLimiter(rate.Limit(1), 1), // ①
	}
}

type APIConnection struct {
	rateLimiter *rate.Limiter
}

func (a *APIConnection) ReadFile(ctx context.Context) error {
	if err := a.rateLimiter.Wait(ctx); err != nil { // ②
		return err
	}
	// Giả vờ rằng chúng ta thực hiện công việc ở đây
	return nil
}

func (a *APIConnection) ResolveAddress(ctx context.Context) error {
	if err := a.rateLimiter.Wait(ctx); err != nil { // ②
		return err
	}
	// Giả vờ rằng chúng ta thực hiện công việc ở đây
	return nil
}
```

1. Ở đây chúng ta đặt rate limit cho tất cả các API connection là một sự kiện mỗi giây.
2. Ở đây chúng ta chờ (wait) trên rate limiter cho đến khi có đủ access token để hoàn thành request của mình.

Chạy đoạn code này tạo ra kết quả:

```
22:08:30 ResolveAddress
22:08:31 ReadFile
22:08:32 ReadFile
22:08:33 ReadFile
22:08:34 ResolveAddress
22:08:35 ResolveAddress
22:08:36 ResolveAddress
22:08:37 ResolveAddress
22:08:38 ResolveAddress
22:08:39 ReadFile
22:08:40 ResolveAddress
22:08:41 ResolveAddress
22:08:42 ResolveAddress
22:08:43 ResolveAddress
22:08:44 ReadFile
22:08:45 ReadFile
22:08:46 ReadFile
22:08:47 ReadFile
22:08:48 ReadFile
22:08:49 ReadFile
22:08:49 Done.
```

Bạn có thể thấy rằng trong khi trước đó chúng ta xử lý tất cả các API request một cách đồng thời (simultaneously), thì giờ đây chúng ta hoàn thành mỗi request một lần mỗi giây. Có vẻ như rate limiter của chúng ta đang hoạt động!

Điều này đem lại cho chúng ta rate limiting rất cơ bản, nhưng trong môi trường production có lẽ chúng ta sẽ muốn một thứ gì đó phức tạp hơn một chút. Chúng ta có thể sẽ muốn thiết lập nhiều tầng (tiers) giới hạn: các kiểm soát chi tiết (fine-grained controls) để giới hạn số request mỗi giây, và các kiểm soát thô (coarse-grained controls) để giới hạn số request mỗi phút, mỗi giờ, hoặc mỗi ngày.

Trong một số trường hợp nhất định, có thể làm được điều này chỉ với một rate limiter duy nhất; tuy nhiên, không phải lúc nào cũng làm được như vậy, và bằng cách cố gắng gộp ngữ nghĩa (semantics) của các giới hạn theo từng đơn vị thời gian vào một tầng (layer) duy nhất, bạn sẽ mất đi rất nhiều thông tin liên quan đến ý định (intent) của rate limiter. Vì những lý do này, tôi thấy việc giữ các limiter tách biệt rồi kết hợp chúng lại thành một rate limiter quản lý sự tương tác giúp bạn sẽ dễ dàng hơn. Để làm điều này, tôi đã tạo ra một aggregate rate limiter (rate limiter tổng hợp) đơn giản gọi là `multiLimiter`. Đây là phần định nghĩa:

```go
type RateLimiter interface { // ①
	Wait(context.Context) error
	Limit() rate.Limit
}

func MultiLimiter(limiters ...RateLimiter) *multiLimiter {
	byLimit := func(i, j int) bool {
		return limiters[i].Limit() < limiters[j].Limit()
	}
	sort.Slice(limiters, byLimit) // ②
	return &multiLimiter{limiters: limiters}
}

type multiLimiter struct {
	limiters []RateLimiter
}

func (l *multiLimiter) Wait(ctx context.Context) error {
	for _, l := range l.limiters {
		if err := l.Wait(ctx); err != nil {
			return err
		}
	}
	return nil
}

func (l *multiLimiter) Limit() rate.Limit {
	return l.limiters[0].Limit() // ③
}
```

1. Ở đây chúng ta định nghĩa một interface `RateLimiter` để một `MultiLimiter` có thể định nghĩa đệ quy (recursively) các instance `MultiLimiter` khác.
2. Ở đây chúng ta triển khai một tối ưu hóa và sắp xếp theo `Limit()` của mỗi `RateLimiter`.
3. Bởi vì chúng ta sắp xếp các instance `RateLimiter` con khi `multiLimiter` được khởi tạo (instantiated), chúng ta chỉ cần trả về giới hạn hạn chế nhất (most restrictive limit), vốn sẽ là phần tử đầu tiên trong slice.

Phương thức `Wait` lặp qua tất cả các rate limiter con và gọi `Wait` trên từng cái một. Các lệnh gọi này có thể block hoặc không, nhưng chúng ta cần thông báo cho mỗi rate limiter về request để có thể giảm (decrement) token bucket của mình. Bằng cách chờ trên từng limiter, chúng ta được đảm bảo sẽ chờ đúng bằng khoảng thời gian của lần chờ dài nhất (longest wait). Điều này là vì nếu chúng ta thực hiện các lần chờ nhỏ hơn mà chỉ chờ cho các phân đoạn của lần chờ dài nhất rồi sau đó gặp lần chờ dài nhất, thì lần chờ dài nhất sẽ được tính toán lại để chỉ còn là khoảng thời gian còn lại. Điều này là vì trong khi các lần chờ trước đó đang block, các lần chờ sau lại đang nạp đầy (refilling) các bucket của chúng; bất kỳ lần chờ nào sau đó sẽ được trả về ngay lập tức (instantaneously).

Giờ đây khi chúng ta đã có phương tiện để biểu diễn các rate limit từ nhiều rate limit, hãy nhân cơ hội này để làm điều đó. Hãy định nghĩa lại `APIConnection` của chúng ta để có các giới hạn cả theo mỗi giây và theo mỗi phút:

```go
func Open() *APIConnection {
	secondLimit := rate.NewLimiter(Per(2, time.Second), 1)   // ①
	minuteLimit := rate.NewLimiter(Per(10, time.Minute), 10) // ②
	return &APIConnection{
		rateLimiter: MultiLimiter(secondLimit, minuteLimit), // ③
	}
}

type APIConnection struct {
	rateLimiter RateLimiter
}

func (a *APIConnection) ReadFile(ctx context.Context) error {
	if err := a.rateLimiter.Wait(ctx); err != nil {
		return err
	}
	// Giả vờ rằng chúng ta thực hiện công việc ở đây
	return nil
}

func (a *APIConnection) ResolveAddress(ctx context.Context) error {
	if err := a.rateLimiter.Wait(ctx); err != nil {
		return err
	}
	// Giả vờ rằng chúng ta thực hiện công việc ở đây
	return nil
}
```

1. Ở đây chúng ta định nghĩa giới hạn theo mỗi giây mà không có burstiness (tính bùng nổ).
2. Ở đây chúng ta định nghĩa giới hạn theo mỗi phút với burstiness bằng 10 để cấp cho người dùng nguồn (pool) ban đầu của họ. Giới hạn theo mỗi giây sẽ đảm bảo chúng ta không làm quá tải hệ thống của mình với các request.
3. Sau đó chúng ta kết hợp hai giới hạn lại và đặt nó làm master rate limiter (rate limiter chủ) cho `APIConnection` của mình.

Chạy đoạn code này tạo ra kết quả:

```
22:46:10 ResolveAddress
22:46:10 ReadFile
22:46:11 ReadFile
22:46:11 ReadFile
22:46:12 ReadFile
22:46:12 ReadFile
22:46:13 ReadFile
22:46:13 ReadFile
22:46:14 ReadFile
22:46:14 ReadFile
22:46:16 ResolveAddress
22:46:22 ResolveAddress
22:46:28 ReadFile
22:46:34 ResolveAddress
22:46:40 ResolveAddress
22:46:46 ResolveAddress
22:46:52 ResolveAddress
22:46:58 ResolveAddress
22:47:04 ResolveAddress
22:47:10 ResolveAddress
22:47:10 Done.
```


Như bạn có thể thấy, chúng ta thực hiện hai request mỗi giây cho đến request số 11, tại thời điểm đó chúng ta bắt đầu thực hiện request sáu giây một lần. Điều này là vì chúng ta đã rút cạn pool token request-mỗi-phút (per-minute) có sẵn, và trở nên bị giới hạn bởi cái cap (giới hạn trần) này.

Có thể hơi phản trực giác (counterintuitive) một chút khi tự hỏi tại sao request số 11 lại xảy ra chỉ sau hai giây thay vì sáu giây như phần còn lại của các request. Hãy nhớ rằng mặc dù chúng ta giới hạn các API request của mình ở mức 10 request mỗi phút, nhưng cái phút đó là một cửa sổ thời gian trượt (sliding window). Đến lúc chúng ta đạt đến request thứ mười một, rate limiter mỗi-phút của chúng ta đã tích lũy (accrued) được thêm một token.

Việc định nghĩa các giới hạn (limit) theo cách này cho phép chúng ta diễn đạt các giới hạn thô (coarse-grained) một cách rõ ràng, đồng thời vẫn giới hạn được số lượng request ở một mức độ chi tiết (finer level of detail) hơn.

Kỹ thuật này cũng cho phép chúng ta bắt đầu suy nghĩ theo những chiều (dimension) khác ngoài thời gian. Khi bạn rate limit (giới hạn tốc độ) một hệ thống, bạn rất có thể sẽ giới hạn nhiều hơn một thứ. Bạn có lẽ sẽ có một loại giới hạn nào đó về số lượng API request, nhưng ngoài ra, bạn cũng có thể sẽ có các giới hạn trên những tài nguyên khác như truy cập đĩa (disk access), truy cập mạng (network access), v.v. Hãy phát triển ví dụ của chúng ta thêm một chút và thiết lập các rate limit cho đĩa (disk) và mạng (network):

```go
func Open() *APIConnection {
	return &APIConnection{
		apiLimit: MultiLimiter(
			rate.NewLimiter(Per(2, time.Second), 2),
			rate.NewLimiter(Per(10, time.Minute), 10),
		),
		diskLimit: MultiLimiter(
			rate.NewLimiter(rate.Limit(1), 1),
		),
		networkLimit: MultiLimiter(
			rate.NewLimiter(Per(3, time.Second), 3),
		),
	}
}

type APIConnection struct {
	networkLimit,
	diskLimit,
	apiLimit RateLimiter
}

func (a *APIConnection) ReadFile(ctx context.Context) error {
	err := MultiLimiter(a.apiLimit, a.diskLimit).Wait(ctx)
	if err != nil {
		return err
	}
	// Giả vờ là chúng ta làm việc ở đây
	return nil
}

func (a *APIConnection) ResolveAddress(ctx context.Context) error {
	err := MultiLimiter(a.apiLimit, a.networkLimit).Wait(ctx)
	if err != nil {
		return err
	}
	// Giả vờ là chúng ta làm việc ở đây
	return nil
}
```

- Ở đây chúng ta thiết lập một rate limiter cho các lệnh gọi API (API call). Có các giới hạn cho cả request mỗi giây và request mỗi phút.
- Ở đây chúng ta thiết lập một rate limiter cho các thao tác đọc đĩa (disk read). Chúng ta sẽ chỉ giới hạn cái này ở mức một lần đọc mỗi giây.
- Đối với mạng (networking), chúng ta sẽ thiết lập một giới hạn là ba request mỗi giây.
- Khi chúng ta đi đọc một file, chúng ta sẽ kết hợp các giới hạn từ API limiter và disk limiter.
- Khi chúng ta cần truy cập mạng (network access), chúng ta sẽ kết hợp các giới hạn từ API limiter và network limiter.

Chạy đoạn code này tạo ra kết quả:

```
01:40:15 ResolveAddress
01:40:15 ReadFile
01:40:16 ReadFile
01:40:17 ResolveAddress
01:40:17 ResolveAddress
01:40:17 ReadFile
01:40:18 ResolveAddress
01:40:18 ResolveAddress
01:40:19 ResolveAddress
01:40:19 ResolveAddress
01:40:21 ResolveAddress
01:40:27 ResolveAddress
01:40:33 ResolveAddress
01:40:39 ReadFile
01:40:45 ReadFile
01:40:51 ReadFile
01:40:57 ReadFile
01:41:03 ReadFile
01:41:09 ReadFile
01:41:15 ReadFile
01:41:15 Done.
```

Tôi có thể xây dựng thêm một bảng thời gian (time table) khác ở đây để phân tích chi tiết tại sao mỗi lệnh gọi lại xảy ra ở vị trí của nó, nhưng làm vậy sẽ đi chệch trọng tâm. Thay vào đó, hãy tập trung vào thực tế rằng chúng ta có khả năng kết hợp (compose) các rate limiter logic thành các nhóm hợp lý cho từng lệnh gọi, và APIClient làm đúng việc cần làm. Nếu chúng ta muốn đưa ra một nhận xét bình thường (casual observation) về cách nó hoạt động, chúng ta có thể lưu ý rằng các lệnh gọi API liên quan đến truy cập mạng (network access) dường như xảy ra với tính đều đặn (regularity) cao hơn và kết thúc trong hai phần ba đầu tiên của các lệnh gọi. Điều này có thể liên quan đến thời điểm các goroutine được lập lịch (scheduled), nhưng nhiều khả năng hơn là các rate limiter của chúng ta đang làm tốt công việc của chúng!

Tôi cũng nên đề cập rằng kiểu (type) `rate.Limiter` còn có một vài mánh khác trong tay áo (tricks up its sleeve) dành cho các tối ưu hóa (optimization) và các tình huống sử dụng (use case) khác nhau. Tôi mới chỉ thảo luận về khả năng của nó trong việc chờ (wait) cho đến khi token bucket (xô token) nhận được thêm một token, nhưng nếu bạn quan tâm đến việc sử dụng nó, chỉ cần biết rằng nó còn có một vài năng lực khác nữa.

Trong mục này, chúng ta đã xem xét lý do biện minh (justification) cho việc sử dụng các rate limit, một thuật toán (algorithm) để xây dựng một rate limit, một bản triển khai (implementation) bằng Go của thuật toán token bucket, và cách kết hợp (compose) các token bucket limiter thành những rate limiter lớn hơn, phức tạp hơn. Điều này hẳn sẽ cho bạn một cái nhìn tổng quan tốt về các rate limit, và giúp bạn bắt đầu sử dụng chúng trong thực tế (in the field).


## Healing Unhealthy Goroutines (Chữa lành các goroutine không khỏe)

Trong các tiến trình sống lâu (long-lived process) như daemon, việc có một tập hợp các goroutine sống lâu là chuyện rất thường gặp. Những goroutine này thường bị block, chờ dữ liệu đến với chúng thông qua một phương thức nào đó, để rồi chúng có thể thức dậy, làm việc của mình, sau đó chuyển dữ liệu đi tiếp. Đôi khi các goroutine phụ thuộc vào một tài nguyên (resource) mà bạn không kiểm soát được tốt cho lắm. Có thể một goroutine nhận một yêu cầu để kéo dữ liệu về từ một web service, hoặc có thể nó đang giám sát (monitor) một file tạm thời (ephemeral file). Điểm mấu chốt là một goroutine rất dễ rơi vào tình trạng (state) tồi tệ mà từ đó nó không thể tự phục hồi nếu không có sự trợ giúp từ bên ngoài. Nếu bạn tách bạch các mối quan tâm (separate your concerns), bạn thậm chí có thể nói rằng việc biết cách tự chữa lành khỏi một trạng thái tồi tệ không nên là mối quan tâm của một goroutine đang làm việc. Trong một tiến trình chạy lâu dài (long-running process), việc tạo ra một cơ chế đảm bảo các goroutine của bạn luôn khỏe mạnh và khởi động lại chúng nếu chúng trở nên không khỏe có thể rất hữu ích. Chúng ta sẽ gọi quá trình khởi động lại các goroutine này là “healing” (chữa lành).[^2]

Để chữa lành các goroutine, chúng ta sẽ dùng mẫu heartbeat (nhịp tim) để kiểm tra sự sống còn (liveliness) của goroutine mà chúng ta đang giám sát. Loại heartbeat sẽ được quyết định bởi cái mà bạn đang cố giám sát, nhưng nếu goroutine của bạn có thể rơi vào livelock, hãy đảm bảo rằng heartbeat chứa một loại thông tin nào đó cho biết goroutine không chỉ đang sống, mà còn đang làm việc hữu ích. Trong phần này, cho đơn giản, chúng ta sẽ chỉ xét xem các goroutine đang sống (live) hay đã chết (dead).

Chúng ta sẽ gọi logic giám sát sức khỏe của một goroutine là steward (người quản gia), và goroutine mà nó giám sát là ward (người được trông coi). Steward cũng sẽ chịu trách nhiệm khởi động lại goroutine của ward nếu nó trở nên không khỏe. Để làm được điều đó, nó sẽ cần một tham chiếu (reference) đến một hàm có thể khởi động goroutine đó. Hãy xem một steward có thể trông như thế nào:

```go
type startGoroutineFn func(
    done <-chan interface{},
    pulseInterval time.Duration,
) (heartbeat <-chan interface{}) // ①

newSteward := func(
    timeout time.Duration,
    startGoroutine startGoroutineFn,
) startGoroutineFn { // ②
    return func(
        done <-chan interface{},
        pulseInterval time.Duration,
    ) <-chan interface{} {
        heartbeat := make(chan interface{})
        go func() {
            defer close(heartbeat)

            var wardDone chan interface{}
            var wardHeartbeat <-chan interface{}
            startWard := func() { // ③
                wardDone = make(chan interface{}) // ④
                wardHeartbeat = startGoroutine(or(wardDone, done), timeout/2) // ⑤
            }
            startWard()
            pulse := time.Tick(pulseInterval)

        monitorLoop:
            for {
                timeoutSignal := time.After(timeout)
                for { // ⑥
                    select {
                    case <-pulse:
                        select {
                        case heartbeat <- struct{}{}:
                        default:
                        }
                    case <-wardHeartbeat: // ⑦
                        continue monitorLoop
                    case <-timeoutSignal: // ⑧
                        log.Println("steward: ward unhealthy; restarting")
                        close(wardDone)
                        startWard()
                        continue monitorLoop
                    case <-done:
                        return
                    }
                }
            }
        }()
        return heartbeat
    }
}
```

- ① Ở đây chúng ta định nghĩa chữ ký (signature) của một goroutine có thể được giám sát và khởi động lại. Chúng ta thấy channel `done` quen thuộc, cùng với `pulseInterval` và `heartbeat` từ mẫu heartbeat.
- ② Trên dòng này chúng ta thấy rằng một steward nhận vào một `timeout` cho goroutine mà nó sẽ giám sát, và một hàm, `startGoroutine`, để khởi động goroutine mà nó đang giám sát. Điều thú vị là, bản thân steward trả về một `startGoroutineFn`, cho biết rằng bản thân steward cũng có thể được giám sát.
- ③ Ở đây chúng ta định nghĩa một closure mã hóa một cách nhất quán để khởi động goroutine mà chúng ta đang giám sát.
- ④ Đây là nơi chúng ta tạo một channel mới mà chúng ta sẽ truyền vào goroutine ward trong trường hợp chúng ta cần báo hiệu rằng nó nên dừng lại.
- ⑤ Ở đây chúng ta khởi động goroutine mà chúng ta sẽ giám sát. Chúng ta muốn goroutine ward dừng lại nếu hoặc là steward bị dừng, hoặc là steward muốn dừng goroutine ward, vì vậy chúng ta gói cả hai channel `done` lại trong một phép logical-or. `pulseInterval` mà chúng ta truyền vào bằng một nửa khoảng thời gian `timeout`, mặc dù như chúng ta đã thảo luận trong mục “Heartbeats” ở trang 161, giá trị này có thể được tinh chỉnh.
- ⑥ Đây là vòng lặp bên trong (inner loop) của chúng ta, nó đảm bảo rằng steward có thể phát ra các nhịp (pulse) của riêng mình.
- ⑦ Ở đây chúng ta thấy rằng nếu chúng ta nhận được nhịp (pulse) của ward, chúng ta tiếp tục vòng lặp giám sát.
- ⑧ Dòng này cho biết rằng nếu chúng ta không nhận được một nhịp từ ward trong khoảng thời gian timeout của mình, chúng ta yêu cầu ward dừng lại và chúng ta bắt đầu một goroutine ward mới. Sau đó chúng ta tiếp tục giám sát.

Vòng `for` của chúng ta hơi bận rộn một chút, nhưng miễn là bạn quen thuộc với các mẫu (pattern) liên quan, thì việc đọc qua nó tương đối dễ hiểu. Hãy chạy thử steward của chúng ta. Điều gì sẽ xảy ra nếu chúng ta giám sát một goroutine đang hành xử sai (misbehaving)? Hãy cùng xem:

```go
log.SetOutput(os.Stdout)
log.SetFlags(log.Ltime | log.LUTC)

doWork := func(done <-chan interface{}, _ time.Duration) <-chan interface{} {
    log.Println("ward: Hello, I'm irresponsible!")
    go func() {
        <-done // ①
        log.Println("ward: I am halting.")
    }()
    return nil
}
doWorkWithSteward := newSteward(4*time.Second, doWork) // ②

done := make(chan interface{})
time.AfterFunc(9*time.Second, func() { // ③
    log.Println("main: halting steward and ward.")
    close(done)
})

for range doWorkWithSteward(done, 4*time.Second) {} // ④
log.Println("Done")
```

- ① Ở đây chúng ta thấy rằng goroutine này không làm gì cả ngoài việc chờ bị hủy (canceled). Nó cũng không phát ra bất kỳ nhịp (pulse) nào.
- ② Dòng này tạo ra một hàm sẽ tạo một steward cho goroutine mà `doWork` khởi động. Chúng ta đặt timeout cho `doWork` là bốn giây.
- ③ Ở đây chúng ta dừng steward và ward của nó sau chín giây để ví dụ của chúng ta sẽ kết thúc.
- ④ Cuối cùng, chúng ta khởi động steward và range qua các nhịp (pulse) của nó để ngăn ví dụ của chúng ta dừng lại.

Ví dụ này tạo ra output sau:

```
18:28:07 ward: Hello, I'm irresponsible!
18:28:11 steward: ward unhealthy; restarting
18:28:11 ward: Hello, I'm irresponsible!
18:28:11 ward: I am halting.
18:28:15 steward: ward unhealthy; restarting
18:28:15 ward: Hello, I'm irresponsible!
18:28:15 ward: I am halting.
18:28:16 main: halting steward and ward.
18:28:16 ward: I am halting.
18:28:16 Done
```

[^2]: Những ai trong số các bạn quen thuộc với Erlang có thể nhận ra khái niệm này! Các supervisor của Erlang làm điều gần như y hệt.


Có vẻ như cách làm này hoạt động khá ổn! Tuy nhiên, ward (đối tượng được giám sát) của chúng ta còn hơi đơn giản: ngoài những gì cần thiết cho cancellation (việc hủy) và heartbeats (nhịp tim báo hiệu còn sống), nó không nhận vào tham số nào và cũng không trả về đối số nào. Vậy làm thế nào để tạo ra một ward có hình dạng (shape — cấu trúc kiểu chữ ký hàm) phù hợp để dùng được với steward (đối tượng giám sát) của chúng ta? Chúng ta có thể viết lại hoặc sinh ra steward để khớp với từng ward mỗi lần, nhưng cách này vừa cồng kềnh vừa không cần thiết; thay vào đó, chúng ta sẽ dùng closures (bao đóng). Hãy cùng xem một ward sẽ sinh ra một stream các số nguyên dựa trên một danh sách rời rạc các giá trị:

```go
doWorkFn := func(
	done <-chan interface{},
	intList ...int,
) (startGoroutineFn, <-chan interface{}) {
	intChanStream := make(chan (<-chan interface{}))
	intStream := bridge(done, intChanStream)
	doWork := func(
		done <-chan interface{},
		pulseInterval time.Duration,
	) <-chan interface{} {
		intStream := make(chan interface{})
		heartbeat := make(chan interface{})
		go func() {
			defer close(intStream)
			select {
			case intChanStream <- intStream:
			case <-done:
				return
			}

			pulse := time.Tick(pulseInterval)

			for {
			valueLoop:
				for _, intVal := range intList {
					if intVal < 0 {
						log.Printf("negative value: %v\n", intVal)
						return
					}

					for {
						select {
						case <-pulse:
							select {
							case heartbeat <- struct{}{}:
							default:
							}
						case intStream <- intVal:
							continue valueLoop
						case <-done:
							return
						}
					}
				}
			}
		}()
		return heartbeat
	}
	return doWork, intStream
}
```

- Ở đây chúng ta nhận vào các giá trị mà ta muốn ward của mình bao đóng (close over), và trả về bất kỳ channel nào mà ward sẽ dùng để giao tiếp ngược trở lại.
- Dòng này tạo ra channel-của-channel (channel chứa các channel) như một phần của bridge pattern (mẫu cầu nối).
- Ở đây chúng ta tạo ra closure sẽ được khởi động và giám sát bởi steward của chúng ta.
- Đây là nơi chúng ta khởi tạo channel mà ta sẽ giao tiếp trên đó bên trong instance (thể hiện) này của goroutine của ward.
- Ở đây chúng ta báo cho bridge biết về channel mới mà ta sẽ giao tiếp trên đó.
- Dòng này mô phỏng một ward không khỏe mạnh (unhealthy) bằng cách ghi log một lỗi khi gặp một số âm và return (thoát) khỏi goroutine.

Bạn có thể thấy rằng vì chúng ta có khả năng sẽ khởi động nhiều bản sao của ward, nên ta sử dụng các bridge channel (xem "The bridge-channel" ở trang 122) để giúp trình bày một channel duy nhất không bị gián đoạn cho phía tiêu thụ (consumer) của `doWork`. Bằng cách sử dụng những kỹ thuật này, các ward của chúng ta có thể trở nên phức tạp tùy ý chỉ đơn giản bằng cách kết hợp (compose) các pattern lại với nhau. Hãy cùng xem cảm giác sử dụng nó như thế nào:

```go
log.SetFlags(log.Ltime | log.LUTC)
log.SetOutput(os.Stdout)

done := make(chan interface{})
defer close(done)

doWork, intStream := doWorkFn(done, 1, 2, -1, 3, 4, 5)
doWorkWithSteward := newSteward(1*time.Millisecond, doWork)
doWorkWithSteward(done, 1*time.Hour)

for intVal := range take(done, intStream, 6) {
	fmt.Printf("Received: %v\n", intVal)
}
```

- Dòng này tạo ra hàm của ward, cho phép nó bao đóng (close over) slice biến đổi (variadic slice) các số nguyên của ta, và trả về một stream mà nó sẽ giao tiếp ngược trở lại trên đó.
- Ở đây chúng ta tạo ra steward sẽ giám sát closure `doWork`. Vì ta dự kiến các thất bại (failures) sẽ xảy ra khá nhanh, nên ta sẽ đặt chu kỳ giám sát (monitoring period) chỉ ở mức một millisecond.
- Ở đây chúng ta bảo steward khởi động ward và bắt đầu giám sát.
- Cuối cùng, ta sử dụng một trong các pipeline stage (giai đoạn của pipeline) mà ta đã phát triển và lấy (take) sáu giá trị đầu tiên từ `intStream` của mình.

Chạy đoạn code này tạo ra:

```
Received: 1
23:25:33 negative value: -1
Received: 2
23:25:33 steward: ward unhealthy; restarting
Received: 1
23:25:33 negative value: -1
Received: 2
23:25:33 steward: ward unhealthy; restarting
Received: 1
23:25:33 negative value: -1
Received: 2
```

Xen kẽ với các giá trị mà chúng ta nhận được, ta thấy các lỗi từ ward, và steward của ta phát hiện ra chúng rồi khởi động lại ward. Bạn cũng có thể để ý rằng chúng ta chỉ luôn nhận được các giá trị 1 và 2. Đây là một triệu chứng của việc ward của ta bắt đầu lại từ đầu (from scratch) mỗi lần. Khi phát triển các ward của bạn, nếu hệ thống của bạn nhạy cảm với các giá trị trùng lặp (duplicate values), hãy chắc chắn tính đến điều đó. Bạn cũng có thể cân nhắc viết một steward sẽ thoát ra (exits) sau một số lần thất bại nhất định. Trong trường hợp này, ta có thể đơn giản làm cho generator (bộ sinh) của mình có trạng thái (stateful) bằng cách cập nhật `intList` mà ta đã bao đóng (closed over) trong mỗi vòng lặp. Trong khi trước đây ta có đoạn này:

```go
valueLoop:
for _, intVal := range intList {
	// ...
}
```

Thay vào đó ta có thể viết như sau:

```go
valueLoop:
for {
	intVal := intList[0]
	intList = intList[1:]
	// ...
}
```

Cách này sẽ lưu lại vị trí của ta giữa các lần khởi động lại của ward, mặc dù ta vẫn sẽ bị kẹt ở con số âm không hợp lệ, và ward của ta sẽ tiếp tục thất bại.

Việc sử dụng pattern này có thể giúp đảm bảo các goroutine sống lâu (long-lived goroutines) của bạn luôn duy trì hoạt động và khỏe mạnh (up and healthy).


## Summary (Tóm tắt)

Trong chương này, chúng ta đã trình bày một số cách để giữ cho các hệ thống của bạn ổn định và dễ hiểu khi các phạm vi vấn đề (problem domains) mà chúng đảm nhận đòi hỏi những hệ thống lớn hơn, có lẽ là phân tán (distributed). Chương này cũng đã minh họa cách các nguyên thủy concurrency (concurrency primitives) của Go mở rộng quy mô (scale) khi bạn tạo ra những trừu tượng bậc cao hơn (higher-order abstractions). Nếu không có lợi thế của một ngôn ngữ được thiết kế xoay quanh concurrency, những pattern này hẳn sẽ cồng kềnh hơn nhiều, và kém vững chắc (robust) hơn nhiều.

Trong chương cuối cùng, chúng ta sẽ khám phá phần nội tại (internals) của một số thành phần thuộc runtime của Go để giúp bạn phát triển một sự hiểu biết sâu sắc về cách mọi thứ vận hành. Chúng ta cũng sẽ khám phá một số công cụ hữu ích giúp cho công việc phát triển và gỡ lỗi (debugging) phần mềm Go trở nên dễ dàng hơn một chút.


