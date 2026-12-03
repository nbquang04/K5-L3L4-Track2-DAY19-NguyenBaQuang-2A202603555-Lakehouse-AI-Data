# Báo cáo cá nhân — Lab 19: Lakehouse và quản lý dữ liệu AI có phiên bản

> Bản dự thảo do Codex soạn theo yêu cầu của học viên, dựa trên code và kết quả chạy thực tế ngày 03/12/2026. Học viên cần tự rà soát, diễn đạt lại và xác nhận nội dung trước khi nộp theo quy định của lớp. Các thao tác triển khai và kiểm thử dưới đây do công cụ thực hiện trong workspace; không phải tuyên bố học viên đã tự thực hiện hoặc tự kiểm chứng.

## 1. Thông tin

- Họ và tên: Nguyễn Bá Quang (theo tên repo, cần học viên xác nhận).
- MSSV: 2A202603555.
- Khóa / level / track: K5 / L3L4 / Track2, Day19.
- Repo bài nộp: [GitHub cá nhân](https://github.com/nbquang04/K5-L3L4-Track2-DAY19-NguyenBaQuang-2A202603555-Lakehouse-AI-Data).
- Commit bài nộp: commit chứa phiên bản báo cáo này cùng code và log, với thông điệp `Complete Lab 19 lakehouse milestones and submission evidence`. Lấy mã commit bằng `git log -1 --format=%H` sau khi commit.
- Môi trường kiểm tra: Windows 11, Python 3.12.10, NumPy 2.0.2, pytest 8.4.2; sử dụng Python trong `.venv`.

## 2. Tóm tắt cách làm

Bài triển khai nằm trong [template.py](../../lab/src/template.py), hoàn thiện 7 TODO cho M1–M5 và stretch S1. Dữ liệu đầu vào là corpus LogiX-VN được cấp. Hàm `_load_chunks` đọc JSON UTF-8 và tính SHA-256 nội dung bằng `compute_chunk_hash`; `_warehouse_path` nhận đường dẫn warehouse hoặc tạo thư mục tạm khi không truyền đường dẫn.

M1 ghim snapshot và cấu hình chạy vào manifest để truy lại dữ liệu cũ. M2 so sánh đọc trực tiếp metadata với ghi qua catalog. M3 kiểm tra riêng xóa logic, hết hạn snapshot và dọn file mồ côi. M4 chỉ tính vector cho khóa nội dung/model/dimension chưa có. M5 nhóm dữ liệu theo bưu cục để quan sát pruning. S1 nâng metadata v2 lên v3 và kiểm tra sidecar xóa cùng khả năng đọc snapshot cũ.

Engine chỉ mô phỏng một số khái niệm Iceberg bằng JSON/JSONL. Vector được tạo xác định bằng hash, không phải embedding ngữ nghĩa từ Qwen. Sidecar JSON không phải Puffin binary, bucket MD5 không tương thích bucket Iceberg production và catalog cục bộ không chứng minh tính đúng đắn của catalog phân tán. Không chạy DuckDB thật trong bài này.

## 3. Kết quả và bằng chứng

Các log dưới đây được tạo trực tiếp từ tiến trình kiểm thử, không sửa tay nội dung. Lần kiểm tra tổng hợp đạt **35/35 test**; số lượng này gồm autograder, kiểm tra engine/biên, tính toàn vẹn FROZEN và nội dung gói học liệu.

| Nhóm kiểm tra | Kết quả | Log |
|---|---|---|
| Core M1–M5 | 8 passed, 2 deselected | [pytest-core.txt](../../lab/results/pytest-core.txt) |
| Edge và FROZEN | 20 passed | [pytest-edge.txt](../../lab/results/pytest-edge.txt) |
| Stretch S1 | 2 passed, 8 deselected | [pytest-stretch.txt](../../lab/results/pytest-stretch.txt) |
| Toàn bộ test | 35 passed | [pytest-all.txt](../../lab/results/pytest-all.txt) |

`deselected` là các test bị loại bởi marker của lệnh tương ứng. Chạy toàn bộ test không loại marker đã kiểm tra đủ 35 test. Lệnh `python lab/tools/check_frozen.py` xác nhận **17/17 file được bảo vệ khớp bản phát hành**; `git diff --check` không báo lỗi.

### M1 — Time Travel và Run Manifest

`build_run_manifest` trả về `run_id`, `table`, `snapshot_id`, `model_id`, `dimension`, `prompt_version` và `index_version`. Corpus v1 được ghi ở snapshot **1001**, sau đó corpus v2 được cập nhật theo `chunk_id` ở snapshot **1002**. Hàm đọc lại manifest từ đĩa và sử dụng `snapshot_id` trong manifest để đọc lịch sử.

Quan sát thực tế: `CHUNK-COD-01A` trong snapshot 1001 chứa **1.5%**, bản latest chứa **2.0%**. Có 8 hash lịch sử; current snapshot sau time travel vẫn là **1002**, `read_did_not_rollback=True`. Time travel chỉ chọn phiên bản để đọc, không thay đổi con trỏ hiện hành.

[run_manifest.json](../../lab/results/run_manifest.json) được sao chép nguyên trạng từ file M1 tạo ra. Manifest ghim model `Qwen3-Embedding-0.6B-LocalZeroKey`, dimension 64, prompt `ops-assistant-v2.3` và index `cosine-mrl64-v1`; tên model là định danh trong mô phỏng, không có model Qwen được tải.

### M2 — Direct Path và Catalog

`DirectPathTableReader` đọc được **8 dòng** từ metadata. Thử gọi `write_rows` phát sinh `PermissionError`, nên `direct_write_blocked=True`. Mở lại bảng qua catalog rồi append một chunk mới cho kết quả **9 dòng**, snapshot tiến lên.

Catalog quản lý con trỏ metadata và kiểm tra phiên bản khi commit. Đọc bằng đường dẫn metadata chỉ truy cập phiên bản metadata đã chọn; đường ghi phải đi qua catalog trong engine được cấp.

### M3 — Delete-But-Still-There

Chunk `CHUNK-RECALL-01` được append trong commit riêng để có file vật lý riêng. Trạng thái được ghi nhận ngay tại từng giai đoạn:

| Giai đoạn | Chunk ở latest | Snapshot trước delete đọc được | File thu hồi còn tồn tại |
|---|---|---|---|
| Sau logical delete | Không | Có, chứa chunk thu hồi | Có |
| Sau expire, trước cleanup | Không | Không, đọc phát sinh `KeyError` | Có |
| Sau orphan cleanup | Không | Không | Không |

`remove_orphan_files` trả về một file dữ liệu đã bị loại bỏ. Xóa logic chưa xóa dữ liệu vật lý; expire chỉ loại snapshot khỏi metadata hiện hành. File chỉ được dọn khi không còn snapshot sống tham chiếu và cleanup được gọi. Kết luận này áp dụng cho đường truy cập catalog trong lab, không khẳng định mọi bản sao metadata hay dữ liệu bên ngoài đều đã bị xóa.

### M4 — Hash-Keyed Incremental Re-Embed

`reembed_incremental` tạo tập khóa `(chunk_hash, model_id, dimension)` từ các hàng vector cũ và sao chép danh sách cũ sang kết quả. Chỉ khóa chưa tồn tại mới gọi embedder; khóa vừa tạo được thêm ngay vào tập để tránh tính lại khi đầu vào trùng trong cùng lượt.

| Lượt | Số lần gọi embedder |
|---|---:|
| Corpus v1, 64 chiều | 8 |
| Corpus v2, 64 chiều | 2 |
| Corpus v2, 128 chiều | 8 |

Kết quả cuối có **18 hàng vector**, đồng thời giữ **64d và 128d**. Ở lượt cập nhật cùng model và dimension, 6/8 chunk giữ nguyên nội dung được tái sử dụng vector, giảm 75% số lần gọi so với tính lại cả 8 chunk. Đây là số lần gọi đo trong mô phỏng, không phải phép đo thời gian hoặc chi phí API thực tế.

### M5 — Partition Pruning

Bảng dùng `partition_spec={"depot_buckets": 4, "region_truncate": 2}`. Tám chunk được nhóm theo bốn bưu cục và append thành **4 file** riêng. Truy vấn giải thích pruning với `region_prefix="HN"`, `depot_id="HN-CG"` cho kết quả:

- Tổng file: **4**; file quét: **1**; file bỏ qua: **3**.
- Chunk trả về: `CHUNK-COD-01A`, `CHUNK-COD-01B`.

Partition summary giúp loại file trước khi đọc các dòng. Các dòng trong file còn lại vẫn được lọc theo điều kiện để đảm bảo đúng kết quả, kể cả khi bucket có va chạm.

### Stretch S1 — Nâng v2 lên v3

Bảng bắt đầu ở format-version 2, ghi 8 chunk, sau đó gọi `upgrade_to_v3` và xóa logic `CHUNK-SLA-04B`. Đọc snapshot v2 được **8 dòng**, snapshot sau delete ở v3 được **7 dòng**. Metadata hiện hành có format-version **3**, có ít nhất một file `puffin/dv-*.json` và tất cả dòng đọc ở snapshot v3 có `_row_id`.

Hai test stretch đạt. Sidecar chỉ mô phỏng deletion vector; kết quả không chứng minh tương thích Puffin/Iceberg thực tế.

### Lệnh tái hiện

Chạy từ root bằng Python trong `.venv` sau khi cài đúng `lab/config/requirements.txt`:

```powershell
.venv\Scripts\python.exe lab/tools/check_frozen.py
.venv\Scripts\python.exe lab/src/template.py
.venv\Scripts\python.exe lab/tools/test_lab.py lab/tests/autograder -q -m "not stretch" --basetemp=.venv/reproduce-core
.venv\Scripts\python.exe lab/tools/test_lab.py lab/tests/test_edge_cases.py lab/tests/test_frozen.py -q --basetemp=.venv/reproduce-edge
.venv\Scripts\python.exe lab/tools/test_lab.py lab/tests/autograder -q -m stretch --basetemp=.venv/reproduce-stretch
.venv\Scripts\python.exe lab/tools/test_lab.py lab/tests -q --basetemp=.venv/reproduce-all
```

## 4. Quyết định kỹ thuật

Khóa tái sử dụng vector gồm cả hash nội dung, model và dimension. Nếu chỉ dùng `chunk_id`, nội dung thay đổi nhưng ID giữ nguyên có thể tái sử dụng nhầm vector. Nếu chỉ dùng hash, thay model hoặc dimension có thể lấy nhầm vector thuộc cấu hình khác. Khóa ghép cho phép phân biệt các trường hợp này.

Giữ toàn bộ vector cũ hỗ trợ cutover và đối chiếu lịch sử, đổi lại tăng dung lượng lưu trữ: kết quả có 18 hàng dù corpus mới nhất chỉ có 8 chunk. Khi xây hệ thống thực tế cần thêm chính sách lưu giữ và dọn vector không còn cần thiết; phần đó nằm ngoài phạm vi lab.

## 5. Khó khăn và cách xử lý

- Tạo `.venv` lần đầu thất bại ở bước `ensurepip`, khiến môi trường chưa có pip. Dùng pip của Python đã có với tùy chọn `--python .venv/Scripts/python.exe` để cài requirements vào đúng môi trường. Phiên bản cuối được kiểm tra là NumPy 2.0.2 và pytest 8.4.2.
- Lần chạy trong sandbox gặp `PermissionError: [WinError 5]` khi Python/pytest truy cập thư mục tạm Windows. Smoke sau khi chạy ngoài sandbox thành công, nhưng pytest còn gặp thư mục tạm cũ bị khóa quyền. Chạy với `--basetemp` mới trong `.venv` giải quyết vấn đề mà không sửa engine hoặc test.
- PowerShell/Python ban đầu hiển thị lỗi mã hóa tiếng Việt. Dùng UTF-8 khi đọc tài liệu và xuất dữ liệu; các log cuối được lưu trực tiếp từ stdout/stderr của tiến trình test.

Sau khi xử lý môi trường, toàn bộ 35 test đạt. Những lỗi trên là lỗi quan sát thực tế của quá trình công cụ chạy bài, không được trình bày như trải nghiệm tự làm của học viên.

## 6. Tự đánh giá và sử dụng AI

Theo kết quả kỹ thuật, CP1–CP5 đều đạt các hành vi tự kiểm tra mô tả trong rubric; S1 đạt hai test riêng. Không tự quy đổi test xanh thành điểm chính thức: điểm còn phụ thuộc code, báo cáo, giải thích và đánh giá của TA. Mục tiêu rubric là 100 điểm core và tối đa +5 stretch, không phải điểm đã được chấm.

AI (Codex) được sử dụng để hỗ trợ đọc yêu cầu, giải thích hướng triển khai, hoàn thiện các TODO trong `template.py`, xử lý lỗi môi trường, chạy kiểm thử và tổng hợp bản dự thảo báo cáo. Kết quả kỹ thuật được đối chiếu bằng các lượt chạy drill, bộ test được cấp và kiểm tra FROZEN; log được lưu trực tiếp từ chương trình.

Học viên cần tự chạy lại, nắm được cách hoạt động của code và hoàn thiện phần trình bày bằng lời của mình trước khi nộp, theo yêu cầu tại `docs/RULES.md`.

Trước khi nộp, học viên cần xác nhận thông tin cá nhân, tự kiểm chứng và hoàn thiện báo cáo bằng lời của mình. Code, log và bản dự thảo được lưu cùng commit để đối chiếu. Học viên tự nộp link repo trên LMS; thao tác push GitHub không thay thế việc nộp LMS.

## 7. Tài liệu tham khảo

Không tra cứu nguồn ngoài trong lượt hoàn thiện này. Các nguồn được sử dụng là tài liệu và mã nguồn được cấp trong repo:

- [README](../../README.md): phạm vi, cấu trúc và lệnh chạy.
- [Hướng dẫn thực hành](../../docs/student_guide.md) và [bài tập](../../docs/exercises.md): contract và các bước triển khai.
- [Checkpoint](../../docs/CHECKPOINTS.md), [rubric](../../docs/RUBRIC.md), [quy định](../../docs/RULES.md), [cách nộp](../../docs/SUBMISSION.md).
- [Giới hạn mô phỏng](../../docs/references/README.md) và [engine được cấp](../../lab/src/lakehouse_engine.py).
- Bộ kiểm thử trong `lab/tests`, giữ nguyên theo bản phát hành.
