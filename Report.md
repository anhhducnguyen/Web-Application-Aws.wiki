# BUILDING A HIGHLY AVAILABLE, SCALABLE WEB APPLICATION



## MỞ ĐẦU

### Giới thiệu

#### Đặt vấn đề

Một trường Đại học đang chuẩn bị cho năm học mới. Bộ phận tuyển sinh đã nhận được khiếu nại rằng ứng dụng web dành cho hồ sơ sinh viên của họ chậm hoặc không có sẵn trong thời gian tuyển sinh cao điểm vì số lượng yêu cầu cao.
Bạn là một kỹ sư đám mây và quản lý của bạn muốn bạn thiết kế và triển khai một kiến trúc lưu trữ mới trên AWS Cloud để cải thiện trải nghiệm người dùng của ứng dụng web.
Thử thách của chúng tôi là lập kế hoạch, thiết kế, xây dựng và triển khai ứng dụng web lên Đám mây AWS theo cách phù hợp với các biện pháp thực hành tốt nhất của Khung kiến trúc tối ưu AWS. Trong giai đoạn tiếp nhận cao điểm, ứng dụng phải hỗ trợ hàng nghìn người dùng và có tính sẵn sàng cao, có thể mở rộng, cân bằng tải, bảo mật và hiệu suất cao.


#### Giải pháp

1. Chức năng: Xem chi tiết, thêm, xóa hoặc sửa đổi hồ sơ học sinh mà không có bất kỳ sự chậm trễ nào.
2. Cân bằng tải: Cân bằng lưu lượng người dùng một cách hợp lý để tránh tài nguyên bị quá tải hoặc không được sử dụng đúng mức.
3. Khả năng mở rộng: Thiết kế để mở rộng quy mô nhằm đáp ứng các yêu cầu đặt ra cho ứng dụng.

4. Tính sẵn sàng cao: Hạn chế thời gian ngừng hoạt động khi máy chủ web không hoạt động.

5. Tính bảo mật: 

    - Cơ sở dữ liệu được bảo mật và không thể truy cập trực tiếp từ mạng công cộng.
    - Các máy chủ web và cơ sở dữ liệu chỉ có thể được truy cập qua các cổng thích hợp.
    - Ứng dụng web có thể truy cập được qua internet.
    - Thông tin xác thực cơ sở dữ liệu không được mã hóa cứng vào ứng dụng web.

6. Tối ưu hóa chi phí: Giải pháp được thiết kế để giữ chi phí ở mức thấp.
7. Hiệu suất cao: Các hoạt động (xem, thêm, sửa, xóa) được thực hiện bình thường mà không có độ trễ.


## TỔNG QUAN

### Nền tảng

Nền tảng của chúng tôi trên AWS là một hệ sinh thái đa dịch vụ, bắt đầu từ việc lưu trữ dữ liệu đối tượng đến việc quản lý cơ sở dữ liệu và môi trường ứng dụng. Dữ liệu sinh viên và tài liệu đính kèm được an toàn lưu trữ trong RDS với tính năng versioning để bảo đảm quản lý phiên bản và lifecycle policies để quản lý hiệu suất chi phí.

Cơ sở dữ liệu chính của chúng tôi sử dụng Amazon RDS, với sự linh hoạt để chọn lựa giữa các loại cơ sở dữ liệu MySQL. Điều này không chỉ đảm bảo tính hiệu suất mà còn giúp chúng tôi mở rộng cơ sở dữ liệu theo nhu cầu tăng trưởng.

Để tối ưu hóa hiệu suất và giảm áp lực cho cơ sở dữ liệu chính, chúng tôi sử dụng Amazon ElastiCache để cache những truy vấn dữ liệu phổ biến, giúp giảm độ trễ và tăng cường khả năng đáp ứng. Môi trường ứng dụng được triển khai trên các máy ảo EC2 với sự tự động mở rộng thông qua EC2 Auto Scaling, giúp đảm bảo tính sẵn sàng và khả năng mở rộng linh hoạt.

Cuối cùng, tất cả các quản lý quyền truy cập đều được thực hiện thông qua AWS Identity and Access Management (IAM), giúp đảm bảo tính an toàn và tuân thủ trong việc quản lý tài nguyên. Điều này tạo ra một nền tảng linh hoạt, đáng tin cậy và có thể mở rộng để đối mặt với mọi thách thức mà trường Đại học có thể gặp phải trong quá trình tuyển sinh.


### Công nghệ sử dụng

1. Amazon EC2 (Elastic Compute Cloud): Sử dụng máy ảo EC2 để triển khai máy chủ web và cơ sở dữ liệu. Có thể sử dụng các instance EC2 có khả năng mở rộng để đáp ứng nhu cầu tăng cường vào thời điểm cao điểm.

2. Amazon RDS (Relational Database Service): Lưu trữ cơ sở dữ liệu quan hệ của ứng dụng web. RDS giúp quản lý và mở rộng cơ sở dữ liệu một cách dễ dàng, đồng thời cung cấp các tính năng như sao lưu tự động và quản lý hiệu suất.

3. Amazon VPC (Virtual Private Cloud): Tạo một mạng ảo để cách ly và bảo mật ứng dụng web khỏi các mạng khác. Cấu hình các subnet, route tables, và security groups để kiểm soát truy cập.

5. Amazon ELB (Elastic Load Balancer): Sử dụng để phân phối tải giữa nhiều máy chủ web EC2, cải thiện khả năng mở rộng và đảm bảo tính sẵn sàng cao của ứng dụng.

6. Auto Scaling: Cấu hình Auto Scaling để tự động mở rộng hoặc thu nhỏ số lượng máy chủ web EC2 dựa trên tải công việc và yêu cầu của người dùng.

7. AWS Identity and Access Management (IAM): Quản lý quyền truy cập giữa các dịch vụ và người dùng. Đảm bảo an toàn và bảo mật thông tin của sinh viên.

8. Cloud9: Giúp chạy các lệnh Giao diện dòng lệnh AWS (AWS CLI) trong các tác vụ của bài toán đặt ra.

9. AWS Secrets Manager: để tạo bí mật nhằm lưu trữ thông tin xác thực cơ sở dữ liệu và đặt cấu hình ứng dụng web.



## PHÁT TRIỂN VÀ TRIỂN KHAI KĨ THUẬT

### Thiết kế tổng quan

![image](https://github.com/anhhducnguyen/Web-Application-Aws/assets/97099707/75b1fecc-a0b9-4298-aa90-caec4ccae14e)



#### Phương án thiết kế

#### Dự toán chi phí


### Triển khai kĩ thuật

#### **Phase 1:** Planning the design and estimating cost

#### **Phase 2:** Creating a basic functional web application

#### **Phase 3:** Decoupling the application components

#### **Phase 4:** Implementing high availability and scalability


## KẾT LUẬN VÀ HƯỚNG PHÁT TRIỂN

### Kết luận

### Hướng phát triển








