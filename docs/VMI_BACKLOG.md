# Backlog Voice Mock Interview

Cập nhật 30/11/2026. Đã bắt đầu triển khai theo lô thí điểm. Các mục chưa đánh dấu là việc cần làm hoặc cần nghiệm thu thêm.

**Mốc hiện tại.** Testbed local đã chạy trọn phiên VI 6 câu trên Firefox với Whisper, Gemini thật và báo cáo. Kiểm thử thu âm dùng mic giả lập và file lời nói mẫu. Câu kỹ thuật đầu của phiên VI và EN đã được đối chiếu với ngân hàng Supabase. Phiên thử lưu trong RAM. Xem cách chạy trong `backend/README.md` và hợp đồng 0.9.0 trong `backend/contracts/vmi.openapi.yaml`. Các đường dẫn tính từ gốc workspace.

**Thứ tự đề xuất.** Làm thí điểm ngân hàng câu hỏi và giao diện song song. Bắt đầu thu bộ dữ liệu Whisper trong cùng đợt. Nối Gemini với bộ tag sau khi danh mục và lô mẫu được duyệt. Đo luồng hoàn chỉnh sau khi ghép lựa chọn câu hỏi với giao diện.

| Ưu tiên | Task | Phụ thuộc |
| --- | --- | --- |
| Cao | **VMI-10** · Dịch hai chiều và gắn tag ngân hàng | Chốt danh mục tag và quyền sử dụng nguồn |
| Cao | **VMI-11** · Làm mượt phòng phỏng vấn | Có thể bắt đầu trên testbed hiện tại |
| Cao | **VMI-12** · Dùng Gemini xác định tag và chọn câu tiếp theo | Lô câu hỏi đã được duyệt ở VMI-10 |
| Cao | **VMI-13** · Fine-tune Whisper cho tiếng Việt và thuật ngữ IT | Có audio, transcript chuẩn và người nói độc lập để đánh giá |
| Cao | **VMI-14** · Đo chất lượng và độ trễ luồng thật | Ghép VMI-11 và VMI-12. Đo lại STT khi có checkpoint VMI-13 |
| Sau luồng chính | **VMI-09**, **VMI-15**, **VMI-16** · Lưu phiên thật, tích hợp sản phẩm và nghiên cứu mở rộng | Xem từng mục bên dưới |

## Ưu tiên cao

**Kết quả đợt đầu**

- **VMI-10.** Đã ghi và đọc lại toàn bộ 2.417 câu trong Supabase. Tất cả có dữ liệu VI/EN và tag phiên bản 1, với 2.355 câu được đưa vào ngân hàng sử dụng và 62 câu tạm giữ, gồm 24 câu dịch thủ công từ nguồn chưa xác minh quyền sử dụng. Không thêm hoặc xóa ID, không đổi `source_id`. Một câu tiếng Anh đặt nhầm cột VI được giữ nguyên văn trong cột EN và bổ sung bản dịch VI. Bản chụp và nhật ký các lô nằm trong `backend/scripts/bench/out/vmi-question-bulk*/`.
- **VMI-11.** Testbed đã có đo tín hiệu mic, trạng thái từng lượt, điều khiển nghe lại, đồng hồ và phục hồi khi mất phản hồi nộp. Câu kết lấy từ kế hoạch đã lưu. Khi có câu dự phòng cho lượt kỹ thuật, Nest giới hạn chờ Gemini ở 6 giây. Firefox đã nộp đủ sáu câu VI với mic giả lập và audio mẫu. Bước đánh giá trả 503 và 504 khi thử lại, phiên vẫn giữ đủ sáu câu. Cần thử với mic thật để nghiệm thu.
- **VMI-12.** Bản thử cổng 8082 đã bật chọn câu theo tag từ ngân hàng Supabase. Khi Gemini chậm hơn 5 giây hoặc lỗi, backend so từ khóa VI/EN cục bộ và tạm bỏ qua API phân loại trong 30 giây. Tập câu theo vị trí, cấp độ và ngôn ngữ được dùng lại trong 60 giây. Đặt `VMI_QUESTION_TAG_MODE=local` để luôn bỏ qua Gemini ở lượt phân loại tag. Kiểm thử với Supabase thật đã chọn đúng tag và lấy hai câu khác ID với một lần đọc Supabase và không gọi Gemini. Báo cáo đánh giá và lượt bắt buộc bám CV vẫn dùng Gemini.
- **VMI-13.** Đã có bộ kiểm tra manifest tách người nói, script đo Whisper và hướng dẫn trong `backend/docs/vmi/whisper-training.md`. Whisper small chạy được với fixture im lặng để kiểm tra công cụ. Chưa có corpus được xác nhận quyền huấn luyện và môi trường đang kiểm tra báo 0 thiết bị CUDA.
- **VMI-14.** Đã đo 12 lượt clip tổng hợp khoảng 26 giây qua Nest, Whisper, Supabase và VieNeu thật. Độ trễ p95 từ nộp đến có WAV là 9,75–9,94 giây ở chế độ tự động và 4,63–4,86 giây ở chế độ local. Clip VI 79,66 giây chép trong 13,02 giây. Clip 180 giây chạm deadline 15 giây hiện tại và chép xong sau 44,71 giây khi đo riêng với deadline 65 giây. Báo cáo và cách đo lại nằm trong `backend/docs/vmi/turn-latency.md`.

### VMI-10 · Dịch hai chiều và gắn tag cho câu hỏi Supabase

Trước khi chạy batch, Supabase có 2.417 dòng trong `interview_questions`, với 2.371 giá trị `content_eng` và 48 giá trị `content_vie` khác NULL. Có 2 dòng đã có cả hai cột và chưa có dòng nào mang `question_tag`. Đây là số liệu trước đợt cập nhật.

- [x] **Chốt cấu trúc.** Dùng bộ ID tag chung cho VI/EN, ví dụ `sql.index`, `sql.transaction`, `http.caching`. Mỗi câu có 1–3 tag chủ đề. JSONB có phiên bản trong `question_tag`, gồm tag chủ đề, vị trí phù hợp, cấp độ và dạng câu. Dùng vị trí/cấp độ làm điều kiện lọc và ID chủ đề để tìm câu liên quan.
- [x] **Thí điểm 100 dòng.** Kiểm tra cả hai chiều dịch VI → EN và EN → VI, nhiều vị trí, cấp độ và nguồn. Ghi lại lỗi dịch, tag sai và câu thiếu ngữ cảnh trong bản rà thí điểm.
- [x] **Chạy theo lô.** Tạo kết quả xem trước và bản sao theo ID, ghi thử một dòng rồi ghi theo lô với điều kiện snapshot còn khớp. Đọc lại toàn bộ Supabase để xác minh.
- [ ] **Nghiệm thu.** Mọi dòng được phát hành có cặp VI/EN và tag hợp lệ. Đối chiếu số dòng theo nguồn và vị trí/cấp độ, ghi rõ các dòng bị giữ lại cùng lý do. Duyệt mẫu song ngữ trước và sau batch, kiểm tra cột gốc giữ nguyên và chạy lại batch không phát sinh cập nhật lặp.

[Danh mục nguồn câu hỏi](VMI_QUESTION_SOURCES.md)

### VMI-11 · Làm mượt lượt hỏi đáp bằng giọng nói

- [ ] **Làm rõ trạng thái** từ kiểm tra mic, người phỏng vấn đang nói, đến lượt ứng viên, đang thu, đang chép, chờ gửi và đang chuẩn bị câu tiếp. Hiển thị tín hiệu mic và đồng hồ, phát lại câu hỏi bằng một thao tác. Tạm dừng audio câu hỏi khi bắt đầu ghi để mic không thu lại giọng TTS.
- [ ] **Giữ nhịp giữa hai lượt.** Bắt đầu lấy audio ngay khi có câu mới, phát khi trình duyệt cho phép và hiện nút phát khi bị chặn. Giữ trạng thái chờ rõ ràng cho clip dài. Thử các chuyển trạng thái với TTS bận, đổi thiết bị, mất quyền mic và thao tác nhanh liên tiếp.
- [ ] **Giữ quyền xác nhận bản chép.** Sau khi nhận diện, hiển thị bản chép cạnh câu hỏi, cho sửa hoặc ghi lại. Giữ bản nháp khi lỗi mạng và giữ câu đã nộp khi lỗi tạo lượt kế tiếp. Đề xuất làm luồng theo lượt trước, rồi mới cân nhắc nhận diện từng đoạn hoặc ngắt lời.
- [ ] **Nghiệm thu.** Chạy phiên VI và EN trên trình duyệt với mic thật. Người thử hiểu ngay đang tới lượt ai và cách phục hồi khi mic, STT, Gemini hoặc TTS lỗi. Một lần bấm nộp chỉ ghi một câu trả lời. Kiểm tra kết thúc đủ số câu và kết thúc sớm.

### VMI-12 · Gemini gợi ý trọng tâm và chọn câu kỹ thuật tiếp theo

**Đề xuất cho bản đầu.** Gemini phân tích câu vừa hỏi, câu trả lời đã được người dùng xác nhận và danh mục tag hẹp theo vị trí. Một lần gọi trả tối đa ba ID tag có thứ tự ưu tiên, phân biệt phần cần làm rõ và hướng đào sâu. Backend kiểm tra ID, lọc và chọn câu từ Supabase. Ví dụ, câu trả lời nhắc đến PostgreSQL index nhưng chưa giải thích đánh đổi khi ghi có thể dẫn tới tag `sql.index` và câu hỏi về chi phí cập nhật index.

- [ ] **Kiểm soát kết quả Gemini.** Dùng JSON Schema và xác thực lại trong Nest. Nội dung người dùng và ngân hàng là dữ liệu đầu vào. Chấp nhận danh sách rỗng nếu thiếu căn cứ. Tag dùng để điều hướng câu hỏi, còn báo cáo đánh giá dựa trên transcript xác nhận.
- [ ] **Chọn câu nhất quán.** Lọc theo giai đoạn, ngôn ngữ, vị trí, cấp độ và các ID hoặc nhóm câu đã hỏi. Ưu tiên câu khớp tag xếp hạng cao hơn. Lưu ID câu và phiên bản danh mục vào dữ liệu phiên nội bộ để truy vết. Câu mở đầu và kết thúc giữ quy tắc riêng. Phiên có CV vẫn cần tối thiểu 40% câu chuyên môn bám CV.
- [ ] **Giữ luồng khi lỗi.** Khi Gemini timeout, trả tag lạ hoặc không tìm được câu, lấy câu kỹ thuật chưa hỏi phù hợp từ kế hoạch hoặc ngân hàng. Nếu không có câu hợp lệ, giữ câu đã nộp và cho thử lại. Bản đầu hỏi nguyên văn câu đã chọn. Có thể thử Gemini viết lại theo mạch hội thoại ở bước sau và so với bản nguyên văn về độ lệch ý và độ trễ.
- [ ] **Nghiệm thu.** Dùng bộ ví dụ VI/EN có tập tag và nhóm câu phù hợp được người rà xác nhận. Có ca thiếu bằng chứng, lẫn ngôn ngữ, nhiều chủ đề, câu lặp, hết câu cùng tag, lỗi Gemini và phiên có CV. Đo tỷ lệ tag/câu được chấp nhận, tỷ lệ dùng dự phòng và thời gian từ nộp đến có audio.

[Tài liệu Gemini về đầu ra có cấu trúc](https://ai.google.dev/gemini-api/docs/structured-output)

### VMI-13 · Fine-tune Whisper cho tiếng Việt và thuật ngữ IT

- [ ] **Tạo bộ dữ liệu đánh giá trước khi huấn luyện.** Thu câu trả lời phỏng vấn tiếng Việt tự nhiên, có giọng vùng miền, chất lượng mic và độ dài đa dạng, gồm đoạn trộn thuật ngữ Anh như PostgreSQL, GraphQL, Jest và CI/CD. Có clip không chứa thuật ngữ để đo từ bị chèn sai. Dùng audio được phép sử dụng cho huấn luyện và transcript do người rà soát. Tách train, validation và test theo người nói, tránh để cùng nội dung lặp qua các tập.
- [ ] **Chạy thử trên Whisper small đa ngôn ngữ.** Dùng cấu hình CPU int8 hiện tại làm mốc. Đề xuất thử fine-tune tham số tiết kiệm trước nếu tài nguyên GPU hạn chế, sau đó đo model xuất được sang CTranslate2 trong worker thật. Chạy so sánh small gốc, small với hotwords giới hạn và checkpoint tinh chỉnh trên cùng tập giữ riêng.
- [ ] **Đo cả đúng thuật ngữ và hiệu năng.** Báo WER/CER tiếng Việt, tỷ lệ nhận đúng thuật ngữ, tỷ lệ chèn sai, độ chính xác các đoạn VI xen EN và p50/p95 trên cấu hình phục vụ. Kiểm tra phiên tiếng Anh để phát hiện suy giảm. Chốt trước ngưỡng cải thiện và ngân sách GPU sau khi đo baseline trên tập mới.
- [ ] **Nghiệm thu.** Có checkpoint, cấu hình tái lập, báo cáo kết quả theo nhóm người nói và chế độ chuyển về small gốc. Chỉ bật checkpoint mới khi đạt ngưỡng chất lượng đã chốt và giữ mục tiêu độ trễ của lượt STT. Tập audio huấn luyện tách khỏi dữ liệu người dùng sản phẩm.

[Hướng dẫn fine-tune Whisper đa ngôn ngữ](https://huggingface.co/blog/fine-tune-whisper)

### VMI-14 · Đo chất lượng và độ trễ đầu cuối

- [x] Đo riêng `gửi audio → bản chép` với clip thường khoảng 30 giây và `nộp câu trả lời → có audio câu kế` qua API thật. Ghi p50/p95 cho VI/EN, so chế độ tự động và local, và đo riêng clip dài tới 180 giây. Môi trường đo là loopback và các nhóm có ba lượt, cần đo thêm với người dùng thật để xác nhận mốc ≤10 giây khi mạng ổn định.
- [ ] Chạy trọn phiên VI/EN dùng mic thật và đánh giá mức liên quan của câu đào sâu. Kiểm tra thuật ngữ được sửa trước khi nộp có ảnh hưởng đúng đến việc chọn câu, báo cáo vẫn dựa trên câu đã xác nhận và kết thúc sớm không mất nội dung.
- [ ] Lưu bảng kết quả có cấu hình và phiên bản model. Nếu vượt mục tiêu, ghi đoạn gây chậm để quyết định tối ưu truy vấn, lời gọi Gemini hoặc phát TTS.

[Đặc tả VMI và mốc độ trễ](Week02/Submission/Requirements_Analysis.md#nfr-vmi-01)

## Công việc còn lại sau luồng chính

- [ ] **VMI-09 · Lưu phiên và phân quyền thật.** Supabase đã có ngân hàng câu hỏi. Phần lưu phiên cần đối chiếu schema mới và nối repository, xác thực của nhóm, CV/Profile và snapshot. Nghiệm thu bằng kiểm tra khởi động lại, quyền chủ phiên, lịch sử, tạo lại báo cáo và phiên không CV.
- [ ] **VMI-15 · Tích hợp Next.js và chuẩn bị phát hành.** Đưa luồng đã thử vào ứng dụng, nối màn cấu hình, phòng phỏng vấn, báo cáo và lịch sử theo contract backend. Chốt cấu hình dịch vụ, giọng TTS và trình duyệt hỗ trợ. Cập nhật contract nếu phát sinh thay đổi HTTP và chạy lint, typecheck, build cùng kiểm thử trình duyệt.
- [ ] **VMI-16 · Bản chép cuối Qwen 1.7B.** Đo thêm trên nhiều phiên, nhất là EN và VI xen EN, rồi chốt ngôn ngữ và mức chờ sau phiên. Trước khi bật, chốt nơi lưu audio, thời hạn giữ, quyền truy cập và cách xóa. Job cần phục hồi được sau lỗi hoặc restart. Bản trả lời đã xác nhận tiếp tục là dữ liệu chấm điểm.

## Mốc cần xác nhận trước khi mở rộng

1. **Ngân hàng.** Rà thêm chất lượng bản dịch, tag và mức độ bao phủ trên phiên thật. Xác minh nguồn hoặc bổ sung ngữ cảnh trước khi mở lại các câu đang giữ.
2. **Whisper.** Xác nhận nguồn audio có quyền huấn luyện và môi trường chạy GPU. Chốt tiêu chí bật checkpoint sau khi có baseline trên corpus mới.
3. **Trải nghiệm.** Nghiệm thu phiên VI/EN bằng mic thật và hoàn thành phép đo luồng theo lượt trước khi đánh giá nhu cầu streaming.

## Kết quả đã có để đối chiếu

### TTS theo ngôn ngữ

- [x] Dùng bản thử VieNeu Turbo FP32 cục bộ với mẫu tham chiếu của hai giọng. Bật bằng `VMI_TTS_ENGINE=vieneu`. Zonos vẫn là cấu hình mặc định. Quyết định dùng giọng gốc hay bản VieNeu khi triển khai thật còn mở.
- [x] Tích hợp qua `TtsProvider`: `en → Alba`, `vi → Nhật Phong`. Chọn giọng theo ngôn ngữ phiên.
- [x] Giữ WAV PCM16 mono 44,1 kHz và header có kích thước hữu hạn. Firefox đã giải mã thành công qua API VMI.
- [x] Kiểm thử câu đầu, câu tiếp, nghe lại và lỗi TTS. Smoke test Firefox với VieNeu thật, Gemini giả. Thời gian tới lúc giải mã được WAV cho câu đầu / nghe lại / câu tiếp lần lượt là 1,95 / 1,13 / 1,23 giây (VI) và 0,89 / 0,80 / 0,95 giây (EN).

### So sánh Whisper small và Turbo

- [x] Đo `large-v3-turbo` int8 và `small` trên cùng bộ clip Việt, Anh và Việt xen thuật ngữ IT. Bổ sung câu trả lời khoảng 30 giây và câu dài. Ghi p50/p95, WER và recall thuật ngữ.
- [x] Thử danh sách `hotwords` ngắn theo chủ đề phỏng vấn. So với cấu hình không dùng gợi ý và kiểm tra từ chèn sai.
- [x] Giữ Whisper small cho lượt hỏi đáp trên CPU dựa trên phép đo độ trễ. Luồng người dùng xác nhận hoặc chỉnh bản chép trước khi nộp câu trả lời sang Gemini được giữ.
- Tại thời điểm đo, có sáu clip có đáp án. Kết quả này dùng làm mốc tham khảo khi xây bộ đánh giá theo người nói ở VMI-13.

Phép đo CPU i5‑12500H, int8, bốn luồng, 72 lượt hợp lệ sau warm-up. WER là trung bình theo clip có đáp án. Recall và lượt chèn thuật ngữ tính trên các clip có đáp án. Hai clip tự nhiên 30 và 79,7 giây chỉ dùng đo độ trễ. Có một lượt FFmpeg bị timeout, lượt thiếu được đo bù với cùng cấu hình.

| Cấu hình | WER VI | WER EN | Recall thuật ngữ | Lượt chèn vượt đáp án | 30 giây p50 / p95 (s) | 79,7 giây p50 / p95 (s) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Whisper small | 34.4% | 18.6% | 72.0% | 1 | 4.79 / 5.11 | 14.76 / 15.05 |
| Whisper Turbo | 25.4% | 2.9% | 76.0% | 0 | 16.45 / 24.69 | 39.54 / 47.63 |
| Turbo + hotwords | 20.9% | 0.0% | 80.0% | 0 | 7.02 / 7.39 | 55.23 / 56.25 |

Kết quả thô nằm trong `backend/scripts/bench/out/vmi-whisper-live-20261123-214658/`.

### Độ trễ trong trình duyệt

- [x] Đo **gửi audio → nhận bản chép nháp** trên Firefox, một lượt mỗi cấu hình với cùng clip VI 30 giây, STT thật qua localhost và tắt tinh chỉnh AI. Small 6.26 giây, Turbo 23.37 giây.
- Qua Firefox, Nest và VieNeu thật cùng Gemini giả, thời gian tới lúc giải mã WAV là 1,24–1,66 giây qua hai lượt. Phiên thử sau đó đã chạy với Gemini thật, còn phép đo có điều kiện lặp lại cho mục tiêu ≤10 giây nằm ở VMI-14.
- Clip 79,7 giây cho thấy giao diện cần xử lý lượt chờ dài. Xem VMI-11 và VMI-14.

Thời gian người dùng đọc và sửa bản chép nằm giữa hai lần chờ.

### Thử nghiệm bản chép cuối bằng Qwen 1.7B

- [x] Tạo worker CLI thử nghiệm đọc audio gốc, có bốn trạng thái và thử lại sau lỗi hoặc sau khi tiến trình dừng. Qwen 1.7B chạy thật ở chế độ tự nhận diện trên hai clip VI/EN (31,7 giây audio), mất 112.1 giây kể cả nạp model.
- [x] Lưu và đọc bản chép cuối riêng trong thư mục kết quả thử nghiệm. Bản trả lời người dùng đã xác nhận vẫn là dữ liệu chấm điểm. Phần đánh giá thêm và hiển thị trong sản phẩm nằm ở VMI-16.

Đối chiếu [báo cáo benchmark](VMI_STT_TTS_BENCH.md) và [bối cảnh kỹ thuật VMI](VMI_CONTEXT.md).
