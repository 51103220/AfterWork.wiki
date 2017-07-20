### 1. Theo bạn 1 chương trình/process khi được thực thi trên 1 CPU có 04 core, 8 thread vật lý thì có tối thiểu bao nhiêu threads được sinh ra? (0, 1, 2, 3, 4…?)
 => 1

At a moment, only one thread per one processor executes.

***

### 2. Cho 1 danh sách (ArrayList, List, Dictionary, Hash…) 100.000 phần tử. Hãy viết 1 chương trình có 3 threads chạy liên tục (loop): Thread 1: Add liên tục vào danh sách, Thread 2: Remove 1 phần tử bất kỳ của danh sách, Thread 3: duyệt danh sách để tìm các phần tử có field  ID là 1 số ngẫu nhiên để loại bỏ ra khỏi danh sách. Kết quả mong muốn: ứng dụng không bị deadlock hoặc gây ra exception do có sự thay đổi của danh sách.

***

### 3. Thiết kế và xây dựng thread pool (n cố định & >2) cùng xử lý 1 danh sách như sau: 
 **a. Thread 0: thêm 1 phần tử vào cuối danh sách;**

 **b. Nếu danh sách <> rỗng thì lấy phần tử được đưa vào trước nhất ra khỏi danh sách và chuyển cho 1 thread bất kỳ (1,2,3…n Nằm trong thread pool) xử lý cho đến khi danh sách  = rỗng (0 phần tử). Nếu ds = 0 phần tử thì các thread nằm trong thread pool được nghỉ ngơi (dùng 1 trong 2 phương thức Sleep & Event). Trường hợp nào nên sử dụng Sleep và Event?_**

 **c. Danh sách trên nên được tổ chức/cấu trúc dữ liệu như thế nào là phù hợp?_**

 **d. Ưu và nhược điểm của Third party Queue (MSMQ, Ratbit MQ, WSMQ…) và queue object (trong NNLT C#/Java)? Khi nào sử dụng Third party queue/Queue object?**

***
 
### 4. Một hệ thống gồm các Clients và 1 Server. Clients gửi rất nhiều message/s (có cấu trúc định sẵn) tới Server, Server xử lý xong và trả về 1 message tương ứng.
 **a. Hãy thiết kế và xây dựng 1 hệ thống trên nền tảng socket (yêu cầu hiện thực thread pool n = 4 trên Server). Push message liên tục (>1000 msg/sec trong vòng > 10 phút) từ các Clients đến cùng 1 port của Server và ghi nhận thông qua Log file: tổng số message gửi đi có bằng SL message nhận về? Kết quả mong đợi: SL msg gửi và nhận bằng nhau, Server: CPU chiếm < ?% và Memory usage không tăng liên tục và ổn định (ghi nhận con số khi memory ổn định): cpu & memory usage. Tăng giảm số lượng thread pool và re-test xem khả năng đáp ứng của Server.**

 **b. Giả sử mỗi message phía server cần n seconds để xử lý (sleep n=15s trong mỗi thread pool), với việc push msg liên tục Client có gây ra nghẽn tại phía server không? Nếu có hãy turning Server để không bị nghẽn.**

=> The solution is implemented in project AsyncServer and AsyncClient.

For testing, start server in project AsyncServer. Use project AsyncClient to silmualte concurrent requests to server (1000 requests will be sent silmultaneously).

The solution uses SermarphoreSlim to restrict number of cocurrent requets to N.

Another suggested solution is SocketAsyncEventArgs (refer https://www.codeproject.com/Articles/83102/C-SocketAsyncEventArgs-High-Performance-Socket-Cod)

***

### 5. Tương tự như câu 4 nhưng xây dựng trên nền tảng API Webservice (ServiceStack)

=> The solution is implemented in project CoolWebService. 

This project is developed in Service Stack using concurrent model HttpListener Self-Host (http://docs.servicestack.net/concurrency-model#httplistener-self-host-appselfhostbase, thereby it uses SmartThreadPool(http://www.codeproject.com/Articles/7933/Smart-Thread-Pool)

For testing, start the server and use Jmeter to silmulate concurrent POST requests to endpoint localhost:8088/hello (with JSON object payload like {"Name": "some value"})

***

### 6. Ưu và nhược điểm của Socket vs API Webservice? Khi nào sử dụng Socket/API Webservice?

- Socket

Advantages: flexible, bidirection

Disadvantages: Need to have mechanism to handle TCP message:

Prefix every message with an integer that tells the length of the message.
All messages be fixed length. And both client and server must know the length before the message is sent.
Append every message with a delimiter to show where it ends. And both client and server must know what the delimiter is before the message is sent.

- Webservice:

Advantages: Reusability, interoperability 

Disadvantages: stateless => need to handle session. Poor performance
***
