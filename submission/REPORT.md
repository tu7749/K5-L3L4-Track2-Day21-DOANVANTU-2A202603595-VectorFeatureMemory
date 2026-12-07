# Báo cáo Lab 21 — Tra giao dịch tương tự trong luồng phê duyệt thẻ

**Họ tên** Đoàn Văn Tú · **MSSV** 2A202603595 · **Mã học viên** `hv2A202603595`

**Máy đo** MacBook Pro Apple M1, 8 lõi, RAM 16 GB, macOS 15.7.3, Python 3.13.13, `compose.yaml`. Hai container lab dùng các nhóm 4 lõi được ghim theo Compose. Load generator chạy trên cùng máy. Các ngân sách, phép ngoại suy và mục tiêu vận hành bên dưới là giả định thiết kế. Các số đo dẫn đến tệp kết quả tương ứng.

## Phần A. Ngân sách độ trễ

**A1.** Phân bổ thử cho đường tới hạn của một giao dịch thẻ.

| Bước | Ngân sách (ms) | Căn cứ phân bổ |
|---|---:|---|
| Mạng vào và trả kết quả | 25 | Chừa thời gian truyền hai chiều và qua cổng dịch vụ |
| Xác thực và rule engine | 15 | Xác thực, kiểm hạn mức và luật chặn nhanh |
| Lấy feature sẵn có | 10 | Đọc và chuẩn hoá feature trước khi chấm điểm |
| Tra vector | 25 | Ngân sách còn lại dành cho truy vấn và hàng đợi của nó |
| Model và quyết định | 15 | Tính điểm, áp ngưỡng và tạo phản hồi |
| Ghi nhận quyết định tối thiểu | 5 | Ghi nhận ở đường tới hạn, xử lý log phụ bất đồng bộ |
| Dự phòng | 5 | Dành cho biến động giữa các thành phần |
| **Tổng** | **100** | Ngân sách đầu cuối |

p99 theo dõi nhóm giao dịch chậm dễ chạm timeout dù trung bình thấp. Cần đo p99 đầu cuối theo trace của từng giao dịch vì các phân vị thành phần có thể xảy ra trên các yêu cầu khác nhau.

**A2.** Exact search một client có p50 **8,434 ms**, p99 **11,776 ms**, recall 1,0000 và catch@1% **89,15%**. Tập nhớ có 70.119 dòng theo stdout của lệnh fraud. Exact đáp ứng mức 25 ms ở tải đo này. Giả sử p99 tỷ lệ thuận số dòng, ngưỡng sơ bộ là `70.119 × 25 / 11,776 ≈ 149.000` dòng. Cần đo lại khi đổi đồng thời, kích thước bộ nhớ hoặc phân bố truy vấn. [fraud.csv, dòng index=none](../results/fraud.csv)

**A3.** Đầu gối nằm trong khoảng 8–16 client. Tăng từ 8 lên 16 chỉ nâng QPS từ 2.031,8 lên 2.157,3, trong khi p99 tăng từ 9,17 lên 20,40 ms. Ở 32 client, p99 đã lên 59,69 ms. Định luật Little cho `2.031,8 × 0,00394 ≈ 8,01` client và `2.157,3 × 0,00742 ≈ 16,01`. Với một truy vấn mỗi giao dịch, `ceil(2.000 / 2.031,8) = 1` replica ở điểm đọc 8 client, nhưng gần như hết dư địa thông lượng. Hai replica chia đều khoảng 1.000 QPS mỗi máy là dự trù để có dư địa cho tải ghi và dao động. Khi mất một replica cần xác minh lại SLO dưới tải hỗn hợp. [ramp.csv](../results/ramp.csv) · [ramp.png](../results/ramp.png)

## Phần B. Chỉ mục và chất lượng truy vấn

**B1.** Điểm có QPS cao nhất trong các điểm đo đạt recall ≥ 0,90, ở 8 client.

| Engine | Build | Build (s) | Dung lượng báo cáo (MB) | RAM (MB) | Tham số | Recall@10 | QPS |
|---|---|---:|---:|---:|---|---:|---:|
| pg-hnsw | Mặc định | 75,3 | 371,1 | 880,2 | `ef_search=20` | 0,9061 | 2.154,6 |
| pg-vchordrq | Mặc định | 16,5 | 394,4 | 903,8 | `probes=10` | 0,9051 | 1.558,0 |
| qd-int8 | Mặc định | 10,1 | 1.051,0 | 617,9 | `ef=32` | 0,9043 | 2.491,1 |

VectorChord mất khoảng 1/4,56 thời gian build HNSW. Ở các điểm trên, QPS giảm khoảng 27,7% và chỉ mục chiếm thêm 23,3 MB. Tăng `probes` mở rộng số cụm được quét, nâng recall nhưng tăng lượng ứng viên cần xử lý. Dung lượng PostgreSQL là riêng index, còn Qdrant báo dung lượng collection. Thời gian build Qdrant là thời gian chờ index sau upload và RAM là số đo cấp container. Halfvec và IVF-PQ là phần tuỳ chọn ngoài phạm vi các lượt đo này. [sweep.csv](../results/sweep.csv) · [pareto.png](../results/pareto.png)

**B2.** Ba điểm `pg-hnsw, ef_search=40` lần lượt đạt **1.497,6 / 1.905,8 / 1.820,4 QPS**, cùng recall **0,9553**. Biên độ 408,2 QPS bằng khoảng 23,4% trung bình ba lượt. Với mẫu này, chênh lệch cùng cỡ 408 QPS cần lặp lại cả hai cấu hình trong điều kiện giống nhau trước khi kết luận. Biên độ đó là quan sát thực nghiệm, chưa phải khoảng tin cậy. [sweep.csv, engine pg-hnsw, value 40](../results/sweep.csv)

**B3.** Tóm tắt các dòng PaySim phục vụ so sánh. Khoảng giá trị của HNSW lấy từ ba lần build độc lập.

| Index | Tham số | Recall@10 | Fill | Catch@1% | AUC | p99 (ms) |
|---|---|---:|---:|---:|---:|---:|
| Exact | `index=none` | 1,0000 | 1,0000 | 0,8915 | 0,9796 | 11,776 |
| HNSW | m=16, ef=5 | 0,4725–0,4822 | 0,5004–0,5006 | 0,8438–0,8853 | 0,9594–0,9667 | 1,231–1,275 |
| HNSW | m=16, ef=40 | 0,9545–0,9711 | 1,0000 | 0,8719–0,8893 | 0,9768–0,9790 | 1,373–1,505 |
| HNSW | m=4, ef=5 | 0,4301–0,4482 | 0,5005–0,5007 | 0,8418–0,8851 | 0,9457–0,9665 | 1,133–1,193 |
| HNSW | m=4, ef=10 | 0,7885–0,8360 | 1,0000 | 0,8511–0,8851 | 0,9645–0,9780 | 1,179–1,214 |
| IVFFlat | lists=265, probes=1 | 0,8760 | 0,9996 | 0,8917 | 0,9762 | 1,424 |
| IVFFlat | lists=265, probes=8 | 0,9999 | 1,0000 | 0,8915 | 0,9796 | 2,599 |

- **B3a.** Với `ef_search=5` và `k=10`, danh sách ứng viên nhỏ khiến fill chỉ khoảng 0,50. Truy vấn vẫn thành công. Theo dõi `returned_rows / requested_k` và tỷ lệ truy vấn trả thiếu k theo chi nhánh, cùng số ứng viên hợp lệ khi xác định ngưỡng cảnh báo.
- **B3b.** So với exact, m=16/ef=5 mất 51,78–52,75 điểm phần trăm recall nhưng mất 0,62–4,77 điểm catch. m=4/ef=10 mất 16,40–21,15 điểm recall và 0,64–4,04 điểm catch. Khoảng catch chồng lấn và biến động giữa các lần build đạt vài điểm, nên dữ liệu chưa cho thấy thứ tự catch ổn định giữa hai cách giảm recall. Hạ ef cắt độ rộng tìm kiếm, còn hạ m làm đồ thị thưa và giảm khả năng đến đúng vùng. Hàng xóm bị thay có thể vẫn cùng nhãn hoặc có trọng số thấp trong điểm gian lận. Đặt cả hai ngưỡng. Catch tại FPR cố định là mục tiêu nghiệp vụ, recall là chỉ báo chẩn đoán chất lượng truy xuất.
- **B3c.** Ở PaySim, IVFFlat với probes=8 giảm p99 từ 11,776 xuống 2,599 ms với cùng catch 89,15%, tạo dư địa cho tải tăng. Quét tuyến tính tới 100 triệu dòng cho ước lượng thô `11,776 ms × 100.000.000 / 70.119 ≈ 16,8 s`. Phân vùng hoặc ANN trở nên cần thiết đối với luồng 25 ms nếu phần lớn dữ liệu vẫn phải được xét.
- **B3d.** Bộ nhớ chứa nhãn cũ có thể thiếu cụm hành vi gian lận mới. Khi đó catch có thể giảm ngay cả khi recall so với bộ nhớ hiện tại vẫn cao. Độ tươi 2 s rút ngắn khoảng trống từ lúc nhãn được xác nhận đến lúc tra được. Theo dõi catch theo cửa sổ thời gian và đo riêng thời gian xác nhận nhãn.

[Số đo B3 trong fraud.csv](../results/fraud.csv)

## Phần C. Lọc theo chi nhánh và cô lập dữ liệu

Mỗi ô ghi **fill / recall / p99 ms**. Dùng số của lượt thứ hai. Cả hai lượt có `foreign_rows=0` ở mọi tổ hợp.

| Chế độ | ID 1 (~10%) | ID 18 (~1%) | ID 95 (~0,2%) | Dòng chéo |
|---|---:|---:|---:|---:|
| post-filter | 0,389 / 0,3640 / 1,722 | 0,046 / 0,0447 / 1,371 | 1 / 1 / 1,330 | 0 |
| iterative-strict | 1 / 0,9127 / 1,952 | 1 / 0,9030 / 16,221 | 1 / 1 / 1,452 | 0 |
| iterative-relaxed | 1 / 0,9177 / 1,829 | 1 / 0,9400 / 5,939 | 1 / 1 / 1,341 | 0 |
| exact-btree | 1 / 1 / 8,206 | 1 / 1 / 2,606 | 1 / 1 / 1,345 | 0 |
| rls | 0,389 / 0,3640 / 3,576 | 0,046 / 0,0447 / 5,076 | 1 / 1 / 3,586 | 0 |
| rls-iterative | 1 / 0,9127 / 3,752 | 1 / 0,9030 / 19,369 | 1 / 1 / 3,470 | 0 |
| qdrant | 1 / 1 / 2,109 | 1 / 1 / 2,403 | 1 / 1 / 2,134 | 0 |

**C1–C2.** Nếu ứng viên phân bố theo tỉ trọng chi nhánh, fill dự kiến là `min(k, ef × share) / k`. Với `ef=40, k=10` và share đã làm tròn trong CSV, dự báo là **0,3912 / 0,0416 / 0,0080**. `post-filter` và `rls` trùng nhau theo từng chi nhánh. Hai chi nhánh lớn gần dự báo. Ở chi nhánh 1%, fill 0,046 tương đương 0,46 kết quả mỗi truy vấn, nên giao dịch viên thường thấy danh sách trống hoặc rất ngắn. Kiểm tra 0 dòng chéo có thể đạt ngay cả khi danh sách rỗng. Đồng thời kiểm fill và recall. Ở chi nhánh nhỏ nhất, planner chọn btree bitmap + sort. Nó lọc chi nhánh trước và xếp hạng tập hợp lệ nên đạt recall 1. Với chi nhánh ~10%, exact-btree có p99 **8,206–8,915 ms**. Ưu tiên exact trên chi nhánh nhỏ, chuyển sang ANN có lọc khi p99 exact dưới tải dự kiến vượt ngân sách và ANN đạt ngưỡng fill/recall.

**C3.** Chi nhánh 1% có fill 1 ở cả strict và relaxed. Relaxed đạt recall 0,9400 với p99 5,329–5,939 ms, còn strict đạt 0,9030 với p99 15,965–16,221 ms. Strict giữ thứ tự khoảng cách trong quá trình quét. Relaxed cho phép ứng viên tới lệch thứ tự để quét linh hoạt hơn. Cần xếp lại theo khoảng cách ở truy vấn ngoài CTE materialized trước khi dùng thứ hạng, vì phần tử gần nhất trong tập ứng viên có thể nằm phía sau.

**C4.** Kết quả phép kiểm trên dữ liệu tổng hợp. Cột ý nghĩa diễn giải số đếm do harness sinh.

| Phép kiểm | Thấy | Chéo | Ý nghĩa |
|---|---:|---:|---|
| Analyst, ngữ cảnh hợp lệ | 1.864 | 0 | Đúng phạm vi |
| Analyst, thiếu ngữ cảnh | 0 | 0 | Từ chối theo mặc định |
| Pool, ngữ cảnh session cũ | 17.605 | 17.605 | Ngữ cảnh tồn dư làm sai phạm vi |
| View theo quyền chủ sở hữu | 180.000 | 178.136 | Quyền chủ sở hữu mở rộng phạm vi |
| View theo quyền người gọi | 1.864 | 0 | Áp phạm vi người gọi |
| Hàm top-k theo quyền định nghĩa | 10 | 8 | Tìm trong phạm vi rộng hơn quyền người gọi |
| Hàm top-k theo quyền người gọi | 2 | 0 | Đúng phạm vi, vẫn có thể thiếu k |
| Role ETL đặc quyền | 180.000 | 178.136 | Role ETL có phạm vi toàn bảng |

| Kiểm soát cần có | Tiêu chí tự động trong CI |
|---|---|
| Gắn ngữ cảnh chi nhánh vào transaction, kiểm tra identity ở biên API | Kiểm hai yêu cầu liên tiếp qua pool hoạt động đúng theo danh tính riêng. Yêu cầu thiếu identity bị từ chối |
| View phục vụ giao dịch dùng quyền người gọi | Kiểm migration yêu cầu `security_invoker` trên danh sách view do ứng dụng sử dụng |
| Hàm tra cứu dùng quyền người gọi và giới hạn EXECUTE | Kiểm metadata và quyền thực thi của các hàm được cấp cho role ứng dụng theo danh sách cho phép |
| Tách ETL khỏi dịch vụ giao dịch, giám sát role đặc quyền | Kiểm đồ thị cấp quyền để role dịch vụ không có đường kế thừa đặc quyền ETL |

**C5.** Cột `plan` ghi Qdrant quét chính xác khi chi nhánh có 1.864 hoặc 358 vector khớp, dưới ngưỡng quy đổi khoảng 2.560 vector. Chi nhánh có 17.605 vector khớp dùng HNSW mang nhận thức về bộ lọc. Cách chọn tương tự C2 vì số vector khớp quyết định chi phí quét. Gateway nội bộ xác thực caller, lấy `branch_id` từ danh tính đã kiểm chứng, tự gắn filter và chặn truy cập trực tiếp tới Qdrant. Giá phải trả là thêm một thành phần sẵn sàng cao và thêm độ trễ, kiểm thử, giám sát phân quyền cùng các đường cache, batch và tác vụ nền.

[Số đo chi nhánh](../results/branch.csv) · [Tám phép thử RLS](../results/leak-20261207-201405.json)

## Phần D. Race giờ cao điểm

Lượt chính thức duy nhất của `hv2A202603595` dùng `qd-int8` build mặc định, `ef=128`. Kết quả **1.658 QPS**, p99 **23,84 ms**, recall **0,9697**, lỗi **0**, ghost **0**, `insert_lag_p99_s=0,111`, `erasure_lag_p99_s=0,106` và `write_ratio=0,996`. Lab chấm đạt đủ sáu điều kiện. [Leaderboard](../results/leaderboard.csv) · [Race JSON](../results/race-hv2A202603595-qd-int8-20261207-202234.json) · [Cấu hình chạy lại](race-config.json)

1. Ramp HNSW ở 16 client đã lên p99 20,40 ms trong bài đọc, để lại ít thời gian cho ghi đồng thời trong giới hạn 25 ms. [ramp.csv](../results/ramp.csv)
2. Qdrant INT8 với `ef=128` đạt recall 0,9718 và p99 7,64 ms ở 8 client, tạo dư địa recall so với ngưỡng 0,90 của race. [sweep.csv](../results/sweep.csv)
3. HNSW dượt đạt write ratio 0,9667 nhưng p99 insert lag 11,978 s, nên giữ lượt race cho cấu hình có độ tươi đạt khi dượt. [HNSW churn](../results/churn-pg-hnsw-20261207-201917.json)
4. Qdrant có fill và recall 1,0000 ở nhánh 1% trong phép thử lọc, phù hợp hướng dùng payload index kèm gateway. [branch.csv](../results/branch.csv)
5. Cấu hình Qdrant đã chọn đạt recall sống 0,9724, p99 đọc 23,28 ms và p99 insert lag 0,106 s ở lượt dượt cùng tải, nên đủ căn cứ cho một lượt race. [Qdrant churn](../results/churn-qd-int8-20261207-202124.json)

## Phần E. Memo gửi hội đồng rủi ro

**Thí điểm Qdrant INT8** sau gateway, dùng Postgres làm nguồn giao dịch và lineage. Race đạt **1.658 QPS**, p99 **23,84 ms**, recall **96,97%**. Phép đo chi nhánh 1% cho fill **1**. Catch@1% exact PaySim **89,15%** là mốc đối chứng. Cần đo catch trực tiếp cho Qdrant trên giao dịch có nhãn trước khi dùng để phê duyệt thẻ. [Race](../results/leaderboard.csv) · [Chi nhánh](../results/branch.csv) · [PaySim](../results/fraud.csv)

**Cô lập.** Gateway lấy chi nhánh từ danh tính xác thực, bắt buộc filter, cô lập cache và chặn truy cập kho trực tiếp. Lab kiểm pool, view, hàm và role ETL. Đường quản trị và batch còn cần thử riêng. [RLS](../results/leak-20261207-201405.json)

**Xoá.** Vector còn liên kết với giao dịch và khách hàng, nên thiết kế như dữ liệu nhạy cảm (NĐ 356 Điều 4 khoản 1 điểm k, khoản 2). Theo Luật 91 Điều 4 khoản 1 điểm d và Điều 14, dùng lineage theo `customer_id` để chặn tra cứu, xoá vector và cache, đối soát replica và áp lại danh sách xoá khi phục hồi. Erasure lag p99 **0,106 s** chỉ đo ở kho phục vụ. So với 2 ngày làm việc để phản hồi và 20 ngày xử lý theo NĐ 356 Điều 5 khoản 4, nút thắt dự kiến là xác minh, phê duyệt và đối soát bản sao. VACUUM và optimizer thu hồi chỗ lưu, còn xoá an toàn đòi hỏi kiểm soát cả snapshot và sao lưu (Điều 14 khoản 3). Nếu pháp chế xác nhận ngoại lệ theo Điều 14 khoản 2 và Điều 19, cách ly hồ sơ và vector cần giữ khỏi index phê duyệt. Thông báo lý do theo Điều 14 khoản 5. [Luật 91](https://vanban.chinhphu.vn/?docid=214590&pageid=27160&typegroupid=3) · [NĐ 356](https://vanban.chinhphu.vn/?classid=0&docid=216387&pageid=27160) · [Race](../results/leaderboard.csv)

**Vận hành.** Giả định dịch vụ 24/7 trên đường tới hạn, đề xuất tối thiểu cấp 3, xét lại tiêu chí cấp 4 và cấp cao nhất khi tích hợp (TT 09 Điều 5). Xếp vector là thông tin cá nhân và hạn chế tiếp cận nội bộ, áp dụng mã hoá khi lưu và chống thất thoát (Điều 4, 8). Qdrant cần sao lưu tự động trong 24 giờ, chuyển bản sao ra nơi khác chậm nhất ngày làm việc kế tiếp và thử khôi phục hằng năm (Điều 22). Tập trung log, giữ trực tuyến 3 tháng và sao lưu 1 năm (Điều 26). Gán chủ tài khoản dịch vụ, giám sát truy cập quản trị qua máy trung gian (Điều 28). Kiểm thử và phê duyệt thay đổi kèm phương án khôi phục (Điều 37, 41). [TT 09](https://congbao.chinhphu.vn/tai-ve-van-ban-so-09-2020-tt-nhnn-32321-33063?format=pdf) · [Danh mục hiệu lực](https://congbao.chinhphu.vn/tai-ve-van-ban-so-157-qd-nhnn-44118-54775?format=pdf)

**Rollback.** Nếu catch giảm, chuyển định tuyến về đường chấm điểm cũ qua cờ cấu hình. Giữ đường cũ cập nhật và đồng bộ yêu cầu xoá. Mục tiêu chuyển trong 5 phút cần diễn tập.

**Giới hạn.** PaySim là mô phỏng, Cohere đại diện độ khó, closed loop có thể đánh giá thấp p99 và tập 100K vừa RAM. Cần replay nhịp đến độc lập và kiểm chứng ở quy mô thực.

## Ghi chú dùng AI

Codex đọc hướng dẫn, chuẩn bị môi trường, chạy công cụ lab, tổng hợp số đo và soạn báo cáo. Đối chiếu số đọc với CSV/JSON do lab sinh, cấu hình với leaderboard bằng labkit, và điều khoản memo với văn bản dẫn nguồn. Phân bổ ngân sách, dự trù replica, phân loại trong tình huống giả định và mục tiêu rollback do Codex đề xuất để người đọc rà soát.
