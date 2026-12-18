---
name: bmad-modules
description: |
  Điều khiển khung BMAD dạng module tại D:/ClaudeProjects/_bmad-framework: tạo dự án từ khung, soạn input.md cho từng module, chạy skill BMAD tương ứng rồi tự kiểm, tạo review.md tiếng Việt, xử lý duyệt và tạo handoff.md, theo dõi status.md, rút kinh nghiệm để cải tiến khung. Dùng khi người dùng nói: "tạo dự án BMAD mới", "chuẩn bị input module", "chạy module", "duyệt module", "sửa module", "làm lại module", "trạng thái dự án BMAD", "BMAD tiếp theo làm gì", "rút kinh nghiệm dự án BMAD", "cập nhật khung BMAD", "new BMAD project", "run module", "approve module", "BMAD status", "BMAD retro". Luôn dừng sau mỗi bước, không tự chạy module kế tiếp.
allowed-tools: Read, Write, Edit, Bash, Glob, Grep, Skill, TodoWrite
---

# BMAD Modules

Skill này điều khiển khung BMAD dạng module. Mỗi bước BMAD là một module gồm 4 phần: `input.md` (người dùng chỉnh trước khi chạy), file BMAD gốc, `review.md` (bản duyệt tiếng Việt), `handoff.md` (chuyển sang module sau, chỉ tạo khi đã duyệt).

## Nguồn sự thật

Khung nằm ở `D:/ClaudeProjects/_bmad-framework/`. Skill KHÔNG chứa mẫu, luôn đọc từ khung:

| File khung | Dùng để |
|---|---|
| `module-map.yaml` | 8 module: skill, nhan_input_tu, output, model, muc_suy_luan, dieu_kien_bo_qua, tu_kiem, chi_so, luu_y |
| `rules.md` | 9 quy tắc vận hành, bảng chuyển trạng thái, ghi chú kỹ thuật |
| `templates/*.template.md` | Mẫu status, input, review, handoff, qa-log |
| `lessons.md`, `CHANGELOG.md` | Rút kinh nghiệm và lịch sử khung (chức năng Retro) |

Đầu mỗi chức năng: đọc `module-map.yaml` và `rules.md`. Khi tạo file từ mẫu: đọc mẫu tương ứng ngay lúc đó, giữ nguyên cấu trúc và tiêu đề, chỉ thay các chỗ `{{...}}`. Nếu khung và skill này nói khác nhau, theo khung.

## Xác định dự án

- Dự án nằm ở `D:/ClaudeProjects/<tên-dự-án>/`, file BMAD ở `<dự-án>/bmad-output/`, file module ở `<dự-án>/bmad-output/modules/`.
- Lấy tên dự án từ lời người dùng. Nếu không có: dùng thư mục hiện tại nếu có `bmad-output/modules/status.md`; không thì Glob `D:/ClaudeProjects/*/bmad-output/modules/status.md`, có một thì dùng, nhiều thì hỏi.
- Lệnh bash luôn chạy từ thư mục gốc dự án (`cd "D:/ClaudeProjects/<tên>" && ...`). Khi gọi skill BMAD, báo rõ output folder là đường dẫn tuyệt đối `D:/ClaudeProjects/<tên>/bmad-output`.

## Chọn chức năng

| Người dùng nói | Chức năng |
|---|---|
| "tạo dự án BMAD mới", "new BMAD project" | New |
| "chuẩn bị input module 0X", "input 0X ok" | Prepare |
| "chạy module 0X", "run module" | Run |
| "duyệt module 0X", "sửa module 0X: ...", "làm lại module 0X", "approve module" | Approve |
| "trạng thái dự án BMAD", "BMAD tiếp theo làm gì", "BMAD status" | Status |
| "rút kinh nghiệm dự án BMAD", "BMAD retro", "cập nhật khung BMAD" | Retro |

Người dùng có thể gọi module bằng số ("module 3") hoặc tên ("module prd"). Đối chiếu với `id` trong module-map.yaml.

## Quy tắc chung cho mọi chức năng

- **Dừng sau mỗi bước** (rules.md quy tắc 2). Kết thúc bằng báo cáo ngắn và MỘT câu gợi ý người dùng nói gì tiếp. Không gọi chức năng khác, không chạy module khác. Nếu skill BMAD tự đề xuất bước kế tiếp, chỉ chuyển lời đề xuất, không làm.
- **Cập nhật status.md** mỗi khi đổi trạng thái: cột Trạng thái, Ngày (dd/mm/yyyy), Ghi chú, và thêm một dòng vào bảng "Lịch sử chuyển trạng thái" (mới nhất ở trên).
- **Nguồn và giả định** (quy tắc 5): mọi ý trong input.md, review.md, handoff.md ghi nguồn dạng `(file#mục)`, ví dụ `(prd.md#FR-012)`, `(architecture.md#ADR-003)`, `(01-context/handoff.md#các-quyết-định-đã-chốt)`. Ý không có nguồn gắn [GIẢ ĐỊNH].
- **Ngôn ngữ** (quy tắc 8): file trong `modules/` viết tiếng Việt, giữ thuật ngữ ngành tiếng Anh. File BMAD gốc theo mặc định của skill.
- **Chữ viết**: trong file của khung và file module, không dùng ký tự gạch dài, chấm giữa, mũi tên đơn. Dùng dấu phẩy, hai chấm, gạch `-` hoặc `=>`. Khi ghi thêm vào decision-log.md, dùng định dạng mục sẵn có của file nhưng thay gạch dài bằng dấu hai chấm.
- **Script BMAD**: thay `${CLAUDE_PLUGIN_ROOT}/skills/<skill>/scripts/` bằng `~/.claude/skills/<skill>/scripts/`. Script thiếu hoặc cần python: xem `script_thieu` trong module-map.yaml.

---

## 1. New: tạo dự án

1. Hỏi gộp trong MỘT tin nhắn những gì người dùng chưa nói:
   - Tên dự án (dùng làm tên thư mục, chữ thường không dấu, nối bằng gạch `-`).
   - Ý tưởng 1 đến 3 câu (để soạn input module 01).
   - Track: Quick Flow (1 đến 15 story), BMad Method (10 đến 50+), Enterprise (30+, có compliance). Đưa gợi ý kèm lý do, người dùng chốt.
   - Có giao diện không.
   - (Không bắt buộc) Có làm product brief không. Chưa chắc thì để Chưa làm, quyết sau.
   Chờ trả lời.
2. Kiểm tra `D:/ClaudeProjects/<tên>/bmad-output/modules/` chưa tồn tại. Nếu đã có, DỪNG và hỏi.
3. Tạo thư mục `<dự-án>/bmad-output/modules/` và 8 thư mục con theo `id` trong module-map.yaml (01-context đến 08-sprint). Không tạo file BMAD gốc (module 01 làm việc đó qua bmad-init).
4. Tạo `modules/status.md` từ `templates/status.template.md`. Trạng thái ban đầu:
   - Tất cả: Chưa làm.
   - 04-ux: Bỏ qua nếu không có giao diện. Ghi chú: "Không có giao diện".
   - 05-architecture: Bỏ qua nếu Quick Flow. Ghi chú: "Quick Flow, tech-spec thay thế".
   - 03-prd: nếu Quick Flow, ghi chú "Dùng bmad-tech-spec".
   - 02-brief: Bỏ qua nếu người dùng nói không làm; còn lại ghi chú "Tùy chọn".
   - Ngày của module Bỏ qua = ngày tạo; module Chưa làm để trống.
   - `{{PHIEN_BAN_KHUNG}}` lấy từ `phien_ban_khung` trong module-map.yaml.
5. Tạo `modules/qa-log.md` từ `templates/qa-log.template.md`.
6. Báo cáo: đường dẫn dự án, track, module nào Bỏ qua. Gợi ý: "chuẩn bị input module 01". DỪNG.

## 2. Prepare: soạn input.md

### 2a. Soạn
1. Đọc status.md. Điều kiện: module không ở trạng thái Bỏ qua, và mọi module trong `nhan_input_tu` đã Đã duyệt hoặc Bỏ qua. Không đủ thì DỪNG, nêu module đang chặn.
2. Nếu `input.md` đã có (soạn lại, Cần xem lại, Làm lại): giữ nguyên nội dung mục (c) và các câu trả lời đã có ở mục (d). Tăng "Lần soạn".
3. Đọc `templates/input.template.md`, điền:
   - Phần đầu: skill, skill_phu (nếu có, kèm điều kiện dùng), model (tên trong `models`), muc_suy_luan, lệnh `/model ...` và `/effort ...`, output dự kiến. Với 03-prd ở Quick Flow: skill là bmad-tech-spec, output tech-spec.md.
   - **(a) File đầu vào**: checklist `- [x] <đường dẫn từ bmad-output/>: <vai trò> (từ <module>)`. Gồm: handoff.md của từng module input đã duyệt, các file trong mục "Các file chuyển tiếp" của handoff đó, luôn có project-context.md và decision-log.md (từ module 02 trở đi). Module input Bỏ qua ghi một dòng thường: `- 02-brief: Bỏ qua`. Module 01: ghi "Ý tưởng người dùng (chat ngày ...)" và tài liệu người dùng đưa nếu có. Nếu module này đã có output cũ (Cần xem lại), thêm file output cũ để skill chạy chế độ Update.
   - **(b) Tóm tắt**: 5 đến 15 ý từ các handoff (quyết định đã chốt, giả định còn mở, lưu ý dành cho module này), mỗi ý ghi nguồn. Module 01: tóm tắt ý tưởng người dùng, nguồn "(người dùng, chat dd/mm/yyyy)".
   - **(c) Ghi chú của bạn**: để trống (chỉ một dấu `-`), hoặc giữ nội dung cũ.
   - **(d) Câu hỏi mở**: 3 đến 7 câu, đánh số Q1, Q2..., mỗi câu có dòng `Trả lời:` để trống. Chỉ hỏi điều skill BMAD sẽ cần mà input chưa có (đọc mục Workflow/Discovery của SKILL.md skill đó để biết). Ví dụ 01: người dùng chính, ràng buộc cứng, non-goals, xác nhận track. 03: thứ tự ưu tiên tính năng, chỉ tiêu NFR đo được.
4. Ghi `modules/<id>/input.md`. Status: Chờ input, ghi chú "Lần soạn n, k câu hỏi mở".
5. Báo cáo: đường dẫn input.md, số câu hỏi mở. Nhắc: chỉnh file rồi nói "input <id> ok". DỪNG.

### 2b. Chốt input ("input 0X ok")
1. Đọc lại input.md. Liệt kê câu hỏi ở (d) còn trống. Nếu còn: hỏi người dùng trả lời hoặc đồng ý để AI tự đặt [GIẢ ĐỊNH]. Chờ.
2. Đủ rồi: status Sẵn sàng chạy.
3. Nhắc đổi model (quy tắc 7): in đúng hai dòng lệnh `/model <alias>` và `/effort <mức>` lấy từ module-map.yaml. Gợi ý: đổi xong nói "chạy module <id>". DỪNG.

## 3. Run: chạy module

1. **Kiểm điều kiện.** Đọc status.md, module-map.yaml, rules.md, input.md.
   - Mọi module trong `nhan_input_tu` phải Đã duyệt hoặc Bỏ qua (quy tắc 1).
   - Trạng thái module phải là Sẵn sàng chạy. Nếu là Chờ input mà (d) đã trả lời đủ, chuyển Sẵn sàng chạy và đi tiếp. Nếu là Chưa làm hoặc Cần xem lại: DỪNG, gợi ý Prepare.
2. **Kiểm model** (quy tắc 7). Claude biết tên model của chính mình từ system prompt. Nếu khác model trong module-map.yaml: DỪNG, in hai lệnh `/model ...` và `/effort ...`, nói "đổi xong gõ lại 'chạy module <id>', hoặc nói 'chạy luôn' để dùng model hiện tại". Mức suy luận không tự kiểm được: luôn in một dòng nhắc ở đầu lần chạy.
3. **Lưu bản cũ.** Nếu output của module đã tồn tại: chép các file output và review.md cũ vào `modules/<id>/luu-tru/lan-<n>/` trước khi chạy.
4. **Gọi skill BMAD** bằng Skill tool, tên lấy từ `skill` (hoặc `skill_phu` khi khớp điều kiện: 03-prd ở Quick Flow dùng bmad-tech-spec; 02-brief dùng thêm bmad-brainstorm/bmad-research nếu người dùng yêu cầu trong input.md). Sau khi skill nạp, làm theo hướng dẫn của nó với các điều chỉnh:
   - Intent: Create cho lần đầu và Làm lại; Update nếu module ở trạng thái Cần xem lại hoặc đang Sửa.
   - Chỉ đọc các file được tick ở (a). Ưu tiên ghi chú (c). Dùng câu trả lời (d) làm câu trả lời sẵn cho phần hỏi đáp của skill, chỉ hỏi người dùng phần còn thiếu.
   - Output folder: `D:/ClaudeProjects/<tên>/bmad-output`. Không đổi vị trí.
   - Đường dẫn script, tên file UX, lưu ý riêng: theo `luu_y` của module và rules.md Phụ lục B.
   - Thông tin không có nguồn trong file gốc gắn [GIẢ ĐỊNH].
   - 01-context: chạy `init-project.sh` với `--name` và `--track` theo status.md (người dùng có thể đổi track lúc này). 06-stories: điểm dừng xác nhận epic map của skill là hợp lệ, chờ người dùng rồi viết tiếp story.
5. **Tự kiểm (QA lớp 1).** Chạy `tu_kiem.lenh` và làm `tu_kiem.kiem_them` của module. Đếm số mục đạt / không đạt. Nếu `qa.lop_kiem_cheo.bat` là true thì chạy thêm lớp kiểm chéo theo `qa.lop_kiem_cheo.cong_cu`; hiện đang tắt.
6. **Tạo review.md** từ `templates/review.template.md`:
   - (1) đúng 5 dòng: làm được gì, con số chính, điểm mạnh, điểm yếu, việc người dùng cần làm.
   - (2) Cần bạn quyết: tối đa 7 mục, mỗi mục có phương án AI đề xuất và vị trí trong file gốc. Còn nhiều hơn thì ghi "còn N mục, xem (file#mục)".
   - (3) Giả định: các ý [GIẢ ĐỊNH] trong file gốc, tối đa 10 mục, mỗi mục nói nếu sai thì ảnh hưởng gì.
   - (4) Rủi ro và điểm đáng ngờ: tối đa 7 mục, có mức Cao / Vừa / Thấp.
   - (5) Tự kiểm: cách kiểm, số đạt / không đạt, các mục không đạt kèm vị trí, bảng chỉ số theo `chi_so` của module, dòng kiểm chéo.
   - (6) Phiếu duyệt: giữ nguyên mẫu, để trống.
   - Mọi ý trỏ về vị trí trong file gốc. Đọc hết trong 5 đến 10 phút.
7. **Ghi qa-log.md** một dòng: Module | `<n> - dd/mm/yyyy` | `đạt/không đạt` | số giả định (= số mục ở (3)) | số câu hỏi mở (= số mục ở (2)) | Chờ duyệt | số vòng làm lại tính đến nay.
8. Status: Đang duyệt, ghi chú "Lần chạy n, tự kiểm x/y".
9. Báo cáo 3 đến 5 dòng: đường dẫn review.md, kết quả tự kiểm, số việc cần quyết. Gợi ý: đọc review rồi nói "duyệt / sửa / làm lại module <id>". DỪNG.

## 4. Approve: Duyệt / Sửa / Làm lại

Đọc lựa chọn ở review.md mục (6) và cột "Quyết định của bạn" ở mục (2), hoặc lấy từ chat.

### Duyệt
1. Module phải ở trạng thái Đang duyệt.
2. Mục (2) còn mục chưa có quyết định: hỏi người dùng quyết hoặc nói "theo đề xuất". Chờ.
3. Quyết định nào khác phương án AI đề xuất thì xử lý như **Sửa** (sửa file gốc, tạo lại review), chưa duyệt.
4. Riêng 07-readiness: verdict FAIL thì không duyệt. Gợi ý Sửa ở module gây lỗi. CONCERNS chỉ duyệt khi người dùng chấp nhận rõ.
5. Ghi các quyết định vào decision-log.md (nguồn: review.md của module).
6. Tạo `modules/<id>/handoff.md` từ `templates/handoff.template.md`: quyết định đã chốt (có nguồn), file chuyển tiếp (danh sách output), giả định còn mở mà người dùng chấp nhận mang theo, lưu ý cho từng module nhận nó làm input (module có `<id>` trong `nhan_input_tu`).
7. qa-log.md: sửa cột Kết quả duyệt của dòng mới nhất thành "Duyệt".
8. Status: Đã duyệt.
9. Riêng 01-context: so track trong `bmad-output/config.yaml` với status.md. Nếu đổi, cập nhật dòng Track và trạng thái Bỏ qua của 04/05 theo điều kiện, báo người dùng.
10. Báo cáo, nêu đúng một việc tiếp theo theo logic Status. DỪNG.

### Sửa
1. Sửa ở file gốc, không sửa review.md (quy tắc 3). Người dùng tự sửa thì đọc lại file; nhờ AI sửa thì sửa đúng chỗ (thay đổi lớn thì gọi skill BMAD với intent Update). Story: không đụng Acceptance Criteria, Dev Notes, Testing khi người dùng chưa xác nhận (quy tắc 6).
2. Ghi lý do sửa vào decision-log.md.
3. Nếu module đang Đã duyệt (sửa sau khi duyệt):
   - Thêm dòng đầu handoff.md: `> HẾT HIỆU LỰC từ dd/mm/yyyy, chờ duyệt lại.`
   - Chuyển mọi module phía sau đã dùng nó, trực tiếp hoặc gián tiếp qua chuỗi `nhan_input_tu`, đang ở Chờ input, Sẵn sàng chạy, Đang duyệt hoặc Đã duyệt sang Cần xem lại (quy tắc 4). Ghi lý do vào lịch sử status.md.
4. Chạy lại tự kiểm, tạo lại review.md. qa-log.md: đổi Kết quả duyệt của dòng trước thành "Sửa", thêm dòng mới với lần chạy `<n>.<k>` (k là lần sửa).
5. Status: Đang duyệt. Báo cáo, gợi ý đọc lại review. DỪNG.

### Làm lại
1. qa-log.md: đổi Kết quả duyệt của dòng mới nhất thành "Làm lại". Số vòng làm lại của lần chạy sau tăng 1.
2. Chép file gốc và review.md hiện tại vào `modules/<id>/luu-tru/lan-<n>/`.
3. Status: Chờ input, ghi chú lý do làm lại.
4. Gợi ý: chỉnh input.md nếu cần, rồi nói "input <id> ok". DỪNG.

## 5. Status: việc tiếp theo

1. Đọc status.md và module-map.yaml. Kiểm nhanh tính nhất quán (module Đã duyệt phải có handoff.md, module Đang duyệt phải có review.md). Lệch thì ghi một dòng cảnh báo.
2. In bảng 8 module gọn (module, trạng thái).
3. Đề xuất đúng MỘT việc theo thứ tự ưu tiên, dừng ở điều đầu tiên khớp:
   1. Có module Cần xem lại: module sớm nhất => "chuẩn bị input module <id>" để cập nhật.
   2. Có module Đang duyệt => đọc review.md và duyệt.
   3. Có module Sẵn sàng chạy => đổi model (in hai lệnh) rồi "chạy module <id>".
   4. Có module Chờ input => chỉnh input.md rồi "input <id> ok".
   5. Module Chưa làm đầu tiên có đủ điều kiện chạy. Nếu là module tùy chọn (02-brief): việc là "quyết định làm hay bỏ qua 02". Còn lại => "chuẩn bị input module <id>".
   6. Tất cả Đã duyệt hoặc Bỏ qua => dự án xong, gợi ý "rút kinh nghiệm dự án <tên>".
4. DỪNG.

Người dùng nói "bỏ qua module 02" (chỉ module tùy chọn hoặc khớp điều kiện bỏ qua): chuyển Bỏ qua, ghi lý do. Module bắt buộc thì từ chối và giải thích.

## 6. Retro: rút kinh nghiệm và cập nhật khung

1. Điều kiện: mọi module Đã duyệt hoặc Bỏ qua. Nếu chưa, hỏi người dùng có muốn retro giữa chừng không, đồng ý thì ghi rõ "giữa chừng".
2. Đọc qa-log.md, lịch sử status.md, các review.md, decision-log.md, lessons.md, CHANGELOG.md.
3. Tính số liệu theo mẫu trong lessons.md: số lần chạy, số không đạt ở lần cuối, số vòng làm lại, số giả định của từng module. Tìm mẫu lặp: module làm lại nhiều, mục tự kiểm hay trượt, giả định hay sai, lỗi đã biết trong `luu_y` có gặp lại không.
4. Ghi một mục mới vào lessons.md (ngay dưới phần mẫu, mới nhất ở trên), mọi nhận xét có nguồn.
5. Đề xuất thay đổi khung: bảng đề xuất, file khung bị ảnh hưởng, trạng thái Chờ duyệt. DỪNG, hỏi người dùng chọn đề xuất nào.
6. Người dùng duyệt đề xuất (hoặc nói "cập nhật khung BMAD: ..."):
   - Sửa file khung tương ứng. Báo trước nếu thay đổi là MAJOR.
   - Tăng `phien_ban_khung` trong module-map.yaml theo quy ước trong CHANGELOG.md.
   - Thêm mục vào đầu CHANGELOG.md: ngày, phiên bản, thay đổi, lý do (trỏ về lessons.md), file bị ảnh hưởng.
   - lessons.md: đổi trạng thái đề xuất thành Đã áp dụng hoặc Không làm.
   - Nếu skill này cần đổi theo: sửa `~/.agents/skills/bmad-modules/SKILL.md` rồi chép đè sang `~/.claude/skills/bmad-modules/` và `~/AppData/Local/hermes/skills/bmad-modules/` (chép, không symlink).
7. Báo cáo các file đã đổi. DỪNG.
