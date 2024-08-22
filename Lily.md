Một trong những đoạn code hay ho nhất mà mình từng viết. Nó giải quyết bài toán c10k mình phải đối mặt. Trong khi mãi đến những năm 2015-2016 nodejs mới có những bước đầu tiên cho keywords await/async, (và kéo theo sau đó là một loạt các ngôn ngữ khác cũng thêm kiến trúc asynchronous và keyword await/async vào), thì vào năm 2008-2009 mình đã design và viết thư viện Lily để toàn bộ code của hệ thống socbay imedia cũng như naiscorp đều được viết theo kiến trúc asynchronous. Hồi đó chưa có ngôn ngữ nào có keyword await/async, và chỉ có mỗi ngôn ngữ python support keyword yield và các khái niệm liên quan đến generator. Generator function trong python cho phép một hàm có thể tạm dừng mà vẫn chứa đầy đủ context nội tại của nó, và khi cần có thể trigger hàm đó chạy tiếp. Điều đó giữ cho việc viết code không bị bẻ làm đôi như trong các kiến trúc callback đang được ca ngợi vào thời kỳ đó. Nhờ đó việc viết code trở nên rất dễ dàng (giống hệt như các bạn đang viết await/async trên nodejs như bây giờ). Giống như nodejs, Lily cũng giữ cho toàn bộ phần code chính đều nằm trên một thread và nhờ đó các lập trình viên không còn phải đối mặt với các bài toán về thread cũng như là lock/dead-lock. 
So sánh một đoạn code của theo framework của lily
````
@lily.routine
def fibonacci(n):
    if n <= 2: return 1

    a = yield fibonacci(n-1)
    b = yield fibonacci(n-2)
    return a + b
````
với await/async của nodejs

````
async function fibonnaci(n) {
    if (n <= 2) return 1;
    a = await fibonnaci(n - 1);
    b = await fibonnaci(n - 2);
    return a + b;
}
````

Và chỉ khoảng hơn 100 dòng code cho tất cả những điều này



`