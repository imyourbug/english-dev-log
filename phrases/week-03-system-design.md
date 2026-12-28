# Tuần 3: System Design, Scaling & Cloud Trade-offs

## Thứ 2: Luồng dữ liệu & Kiến trúc tổng quan
1. **high-level overview**: tổng quan kiến trúc (chưa đi vào chi tiết)
   - *Ex:* "Let me give you a high-level overview of the order API before we go into the payment flow."
2. **request flow**: luồng xử lý một request qua các thành phần
   - *Ex:* "Here's the request flow: the mobile app calls the load balancer, which routes traffic to the order API."
3. **under the hood**: cơ chế thực sự chạy bên dưới
   - *Ex:* "Under the hood, RDS Proxy keeps a pool of connections to Aurora, so the API doesn't open a new one for every request."
4. **stateless**: không lưu trạng thái (session) trên server
   - *Ex:* "The order API is stateless. Sessions live in Redis, so any instance can handle any request."
5. **entry point**: điểm đi vào hệ thống
   - *Ex:* "The ALB is the only public entry point, so that's where we attach the WAF rules."

## Thứ 3: Hiệu năng & Nút thắt cổ chai
throughput, latency, spike in traffic, single point of failure, hit a limit

## Thứ 4: Mở rộng & Giảm tải
scale horizontally, scale vertically, offload, asynchronous processing, cache invalidation

## Thứ 5: Cân nhắc Trade-offs
trade-off, weigh the pros and cons, overkill, consistency vs. availability, in the long run

## Thứ 6: Độ tin cậy & Toàn vẹn dữ liệu
idempotent, retry mechanism, rate limiting, graceful degradation, data integrity
