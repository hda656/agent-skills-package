---
name: pm-design-flow
description: Use when planning a product end to end (luồng PM + UX).
version: 2.4.0
tags:
  - product-management
  - product-design
  - orchestration
  - pm-workflow
---

# PM Design Flow — Full PM + Product Design Orchestrator

Skill này KHÔNG tự làm nội dung. Nó chỉ điều phối: biết phải load skill nào, theo thứ tự nào, ở phase nào, và output cần có là gì. Mỗi bước gọi `skill_view(name=...)` của skill tương ứng.

## Quy tắc chạy

1. Chạy theo phase. Mỗi phase xong phải có artifact (file markdown) trước khi sang phase sau.
2. Nếu thiếu dữ liệu (chưa có user research, chưa có metric, chưa có code), bỏ qua bước cần dữ liệu đó và ghi rõ "chưa có dữ liệu" trong artifact. Không bịa số liệu.
3. Trước mọi lệnh Figma MCP (`use_figma`), load `figma-use` trước.
4. Skill có tên `product-designer-workflow` là workflow chi tiết cho phần Design (B1–B12). Gọi nó ở các phase tương ứng được ghi bên dưới.
5. Nếu input là brain-dump mơ hồ, chạy `bmad-spec` hoặc `requirements-analysis` trước khi vào Phase 3.
6. Công cụ design đã cài: `excalidraw` (flow, wireframe), `sketch` (2–3 variant HTML để so sánh), `claude-design` (prototype hoàn chỉnh), `design-md` (DESIGN.md token spec + lint WCAG, cần Node/npx), `architecture-diagram` (sơ đồ hệ thống HTML+SVG).
7. `popular-web-designs` KHÔNG cài được — bộ quét bảo mật Hermes chặn (dangerous verdict). Thay bằng `ui-ux-pro-max` (style/palette tham chiếu) hoặc `extract-design-system` (lấy token từ website thật như stripe.com, linear.app). Không dùng `--force`.
8. Làm ngắt quãng, không nhớ đang ở đâu → chạy `bmad-help`: nó đọc `bmad-output/` và chỉ bước tiếp theo.
9. Yêu cầu thay đổi giữa chừng (khách đổi ý, scope đổi, phát hiện sai) → chạy `bmad-correct-course` để cập nhật PRD/architecture/stories có ghi lý do vào `decision-log.md`. Không sửa tay rải rác từng file.
10. Mọi artifact BMAD nằm trong `bmad-output/` của dự án. Artifact ngoài BMAD (personas, okrs, tokens…) để chung thư mục đó cho dễ theo dõi.
11. Skill ngoài BMAD không tự ghi `decision-log.md`. Sau mỗi quyết định quan trọng từ các skill đó, tự thêm 1 dòng vào `bmad-output/decision-log.md` (ngày, quyết định, lý do, skill nguồn).
12. Chia việc cho các cặp skill gần giống nhau — chỉ gọi 1 skill:
    - Audit usability → `ux-heuristics` (mặc định). `heuristic-evaluation` chỉ dùng khi cần checklist Nielsen 1 trang.
    - Accessibility: báo cáo audit WCAG 2.2 → `accessibility`; đang code/sửa 1 file cụ thể → `fixing-accessibility`.
    - PRD → `bmad-prd` (mặc định). `prd` chỉ là dự phòng.
    - Trích design từ URL → `extract-design-system`; từ screenshot/video → `design-context-extract`.
    - Animation: viết spec → `motion-designer`; code animation → `animate`; sửa giật → `animation-performance`.
    - Handoff Figma: có Figma MCP → dùng skill Figma chính thức; `figma-design-handoff` chỉ để tra bảng Auto Layout → CSS và Style Dictionary.
13. Sản phẩm tiếng Việt: khi dùng `ux-writing`, luôn thêm phần ghi chú bản địa hoá (độ dài chữ tiếng Việt dài hơn tiếng Anh ~20–30%, dấu, cách xưng hô) và bảng phương án thay thế cho mỗi đoạn copy.

---

## Phase 0 — SETUP (luôn chạy đầu tiên)

| Skill | Làm gì | Output |
|---|---|---|
| `bmad-init` | Chọn track, tạo workspace | `bmad-output/config.yaml`, `project-context.md`, `decision-log.md` |

Chọn track:

| Track | Khi nào | Planning chạy |
|---|---|---|
| **Quick Flow** | 1–15 story: portfolio, 1 tính năng, landing page | `bmad-tech-spec` thay cho PRD + architecture |
| **BMad Method** (mặc định) | 10–50+ story: sản phẩm thật | PRD + UX + Architecture đầy đủ |
| **Enterprise** | 30+ story, có yêu cầu bảo mật/DevOps | Như BMad Method + phần security/devops |

Quick Flow: Phase 3 dùng `bmad-tech-spec` thay `bmad-prd`; Phase 7 bỏ `bmad-architecture`, readiness check đọc tech-spec thay PRD + architecture.

## Phase 1 — DISCOVERY (hiểu user và thị trường)

| Skill | Làm gì | Output |
|---|---|---|
| `user-research-discovery` | Kế hoạch phỏng vấn, persona, JTBD | `research-plan.md`, `personas.md` |
| `synthesize-research` (Anthropic) | Tổng hợp SAU phỏng vấn: affinity mapping, đối chiếu chéo nguồn, xếp insight theo tần suất × tác động, đánh dấu độ tin cậy, persona hành vi | `research-synthesis.md` |
| `bmad-brainstorm` (khi ý tưởng còn mơ hồ) | Sinh và lọc ý tưởng: 5 Whys, SCAMPER, SWOT, Reverse Brainstorming; chấm Impact/Feasibility | `brainstorming-report.md` |
| `bmad-research` | Nghiên cứu thị trường/đối thủ/kỹ thuật từ web, mỗi số liệu cần 2+ nguồn, đánh dấu `[UNVERIFIED]`, có chế độ Validate | `research-report.md` |
| `competitive-brief` (Anthropic) | Phân tích đối thủ sâu: chấm tính năng 0–5, nguồn tình báo (tin tuyển dụng, G2, changelog), win/loss, message architecture, mối đe doạ | `competitive-brief.md` |
| `competitive-market-analysis` | Dùng SAU 2 skill trên: TAM/SAM/SOM, positioning statement, bảng giá (phần `competitive-brief` không có) | `positioning.md`, `pricing.md` |
| `lean-ux` | Giả thuyết cần kiểm chứng, assumption map | `assumptions.md` |
| `bmad-prfaq` (khuyên dùng) | Thông cáo báo chí tương lai + FAQ nội bộ/khách hàng (Amazon Working Backwards). Không viết được ngắn gọn = ý tưởng chưa rõ | `prfaq.md` |
| `product-designer-workflow` (B1) | Discovery summary: problem, user, goal | Discovery Summary |
| `extract-design-system` (tuỳ chọn) | Lấy design primitives từ website tham chiếu | `tokens-ref.json` |
| `design-context-extract` (tuỳ chọn) | Lấy design DNA từ screenshot/URL | `design-tokens.json` |

## Phase 2 — STRATEGY (mục tiêu và ưu tiên)

| Skill | Làm gì | Output |
|---|---|---|
| `product-okr-goals` | Objective + Key Results | `okrs.md` |
| `product-roadmap-backlog` | Phase MVP/V1/V2, RICE/WSJF | `roadmap.md`, `backlog.md` |
| `now-next-later-roadmap` | Roadmap theo độ tự tin (Now >80% / Next ~50% / Later <30%) thay vì theo ngày; epic là giả thuyết có time box; xuất HTML in được. Dùng cho roadmap trình bày với stakeholder; RICE/WSJF vẫn dùng skill trên để chấm điểm | `roadmap-nnl.md` / `.html` |
| `agent-first-product-strategy` (nếu là sản phẩm AI) | Định vị, metric cho agent | ghi vào `okrs.md` |

## Phase 3 — DEFINITION (định nghĩa cái cần build)

| Skill | Làm gì | Output |
|---|---|---|
| `bmad-spec` | Làm sạch input thô thành SPEC.md (5 trường) | `SPEC.md` |
| `bmad-product-brief` | Product brief | `product-brief.md` |
| `bmad-prd` hoặc `prd` | PRD: FR/NFR, acceptance criteria (track BMad Method) | `prd.md` |
| `bmad-tech-spec` | Thay PRD + architecture cho track Quick Flow | `tech-spec.md` |
| `03-brd-generation` (tuỳ chọn) | BRD nếu cần cầu nối chiến lược → yêu cầu | `brd.md` |
| `product-designer-workflow` (B2) | Feature spec: user story, AC, edge case | Feature Spec |
| `requirements-analysis` (jwynia) | Chẩn đoán yêu cầu đang ở trạng thái nào (RA0→RA5) và can thiệp đúng chỗ: JTBD, Five Whys, kê khai ràng buộc, pre-mortem, MoSCoW, walking skeleton. Chạy TRƯỚC `bmad-spec`/`bmad-prd` khi yêu cầu mơ hồ. Khi được hỏi nơi lưu → chọn `bmad-output/` | `requirements-diagnosis.md` |

## Phase 4 — UX DESIGN (luồng và kiến trúc thông tin)

| Skill | Làm gì | Output |
|---|---|---|
| `information-architecture` | Sitemap, navigation, card sorting | `sitemap.md` |
| `bmad-ux` | DESIGN.md + EXPERIENCE.md (journey, screen states) | `DESIGN.md`, `EXPERIENCE.md` |
| `product-designer-workflow` (B3) | User flow, journey map, wireframe (excalidraw) | Flow diagram |
| `hooked-ux` (nếu có retention/engagement) | Habit loop, re-engagement | ghi vào `EXPERIENCE.md` |
| `ux-writing` | Microcopy theo quy trình 4 pha (Purposeful → Concise → Conversational → Clear), phân loại lỗi, chỉnh tone theo cảm xúc/rủi ro, template empty state/onboarding, tích hợp Figma MCP. Xem quy tắc 13 cho tiếng Việt | `ux-copy.md` |

## Phase 5 — UI & DESIGN SYSTEM

| Skill | Làm gì | Output |
|---|---|---|
| `product-designer-workflow` (B4) | 2–3 UI variant, chọn direction | Mockup variants |
| `ui-ux-pro-max` | Tra cứu style, palette, font pairing, chart, UX guideline | Ghi chú quyết định |
| `frontend-design` (Anthropic) | Định hướng thẩm mỹ trước khi dựng: plan token (4–6 màu, type, layout ASCII) → tự rà với brief → build → critique; tránh 5 dấu hiệu "AI slop". Không phụ thuộc framework | Design direction |
| `mobile-app-ui-design` (nếu là mobile) | Màn hình mobile, navigation | Mobile screens |
| `responsive-design` | Breakpoint, container query, fluid type | Responsive rules |
| `color-system` | Palette, semantic token, kiểm WCAG | `color-tokens.md` |
| `spacing-system` | Spacing scale theo base unit | `spacing-tokens.md` |
| `icon-system` | Grid, size, naming icon | `icon-spec.md` |
| `motion-designer` | Animation spec, timing, easing (nguyên tắc) | `motion-spec.md` |
| `animate` (Emil Kowalski) | Dựng animation UI chuẩn production (dùng khi code) | Code animation |
| `design-system` | Audit và tài liệu hoá component | `design-system.md` |
| `design-system-tokens` | Token W3C, 3 tầng (global/alias/component), dark mode | `tokens.json` |
| `design-critique` | Phản biện mockup trước khi chốt | Critique notes |
| `figma-use` → `figma-generate-library` / `figma-generate-design` | Dựng component và màn hình trong Figma | Figma file |

## Phase 6 — UX AUDIT (kiểm tra trước khi bàn giao)

| Skill | Làm gì | Output |
|---|---|---|
| `heuristic-evaluation` | Nielsen 10 heuristics | `heuristic-audit.md` |
| `ux-heuristics` | Usability audit, severity rating | ghi vào `heuristic-audit.md` |
| `accessibility` | Audit WCAG 2.2 | `a11y-audit.md` |
| `fixing-accessibility` | Sửa ARIA, keyboard, focus, contrast | Danh sách fix |
| `web-design-guidelines` | Review UI code theo guideline | Review notes |
| `design-system-governance` | Quy trình version và đóng góp | `governance.md` |
| `design-system-adoption` | Chiến lược đưa DS vào team | `adoption-plan.md` |
| `product-designer-workflow` (B5) | Checklist priority 1–4 | UX audit report |

## Phase 7 — SOLUTIONING & HANDOFF (theo BMAD)

Thứ tự bắt buộc: `bmad-architecture` → `bmad-epics-and-stories` → `bmad-readiness-check` → bàn giao. Story cần architecture.md mới có Dev Notes đầy đủ. Readiness check FAIL thì quay lại sửa, không bàn giao.

| Skill | Làm gì | Output |
|---|---|---|
| `bmad-architecture` | Kiến trúc hệ thống: component, API, data model, ADR, đối chiếu FR/NFR | `architecture.md` |
| `bmad-epics-and-stories` | Shard PRD + architecture thành epics và story | `epics.md`, `*.story.md` |
| `bmad-readiness-check` | Kiểm tra PRD ↔ architecture ↔ stories: PASS / CONCERNS / FAIL | `readiness-report.md` |
| `handoff-to-claude-code` | Handoff folder có spec README, zip | `handoff-package.zip` |
| `figma-design-handoff` | Variables → token, spec component, Auto Layout → CSS | Handoff spec |
| `figma-code-connect` | Nối component Figma với code | `.figma.ts` |
| `build-docs-creator` | Gói tài liệu BRD + SRS + DD cho dev | Doc package |
| `cc-srs-writer` | SRS (tiếng Việt) từ PRD/FR | `srs.md` |

## Phase 8 — IMPLEMENTATION (Level 3 trở lên)

| Skill | Làm gì |
|---|---|
| `spec-driven-development` | Viết spec trước khi code |
| `frontend-design` | Định hướng thẩm mỹ khi vibe-code, không phụ thuộc framework (Angular/spartan.ng vẫn dùng được) |
| `frontend-design-systems` | Chỉ dùng khi stack là React + Tailwind + shadcn (skill tự giới hạn "không dùng cho non-React") |
| `software-development-workflows` | TDD, debug, review, verify |
| `figma-design-to-code` | Đọc Figma và code theo đúng component/token (gọi trước `get_design_context`) |
| `animate` | Code animation UI |
| `animation-performance` (Emil Kowalski) | Sửa animation giật: Find → Diagnose → Report, ngân sách khung hình 16.7/8ms, lỗi riêng của React/Motion. Thay `fixing-motion-performance` |

## Phase 9 — MEASUREMENT & CASE STUDY (Level 4, khi có dữ liệu)

| Skill | Làm gì | Output |
|---|---|---|
| `product-metrics-analytics` | North-star, funnel AARRR | `metrics.md` |
| `product-experimentation` | A/B test, đọc kết quả | `experiment-results.md` |
| `product-teardown` | Phân tích sản phẩm tham chiếu | `teardown.md` |
| `case-study` (owl-listener) | Viết case study portfolio cho dự án CỦA BẠN: Overview, Challenge, Process, Solution, Impact, Reflection; nói rõ vai trò cá nhân, kể chuyện bằng hình | `case-study.md` |
| `product-designer-workflow` (B9–B12) | Figma analysis, Framer portfolio, interview prep | Case study |
| `ai-impact-narrative` | Kể AI dùng ở từng dự án cho HR | Narrative |

---

## Level (chọn theo dữ liệu bạn có)

- **Level 2 — PM chiến lược:** Phase 1 → 3. Output: nghiên cứu, OKR, roadmap, PRD.
- **Level 3 — PM + UX + Implementation (mặc định nếu chưa có metric):** Phase 1 → 8. Output: DESIGN.md, flows, design system, demo code.
- **Level 4 — Có dữ liệu sau launch:** Phase 1 → 9. Output: case study có số liệu trước/sau.

Nếu không có dữ liệu, chạy Level 3 và ghi "chưa có dữ liệu" ở Phase 9. Không tự tạo số liệu.

## Checklist artifact

- [ ] Phase 0: bmad-output/ (config.yaml, project-context, decision-log), đã chọn track
- [ ] Phase 1: research-plan, personas, research-report (có nguồn), positioning, assumptions, prfaq
- [ ] Phase 2: okrs, roadmap, backlog
- [ ] Phase 3: SPEC, product-brief, prd, feature spec, requirement-outline
- [ ] Phase 4: sitemap, DESIGN.md, EXPERIENCE.md, ux-copy
- [ ] Phase 5: color/spacing/icon/motion specs, tokens.json, Figma file
- [ ] Phase 6: heuristic-audit, a11y-audit, governance
- [ ] Phase 7: architecture.md, epics, stories, readiness-report (PASS), handoff-package.zip, srs.md
- [ ] Phase 8: code demo + design system in code (Level 3)
- [ ] Phase 9: metrics, experiment results, case study (Level 4)

## Lỗi thường gặp

| Vấn đề | Xử lý |
|---|---|
| PRD chưa rõ | Quay lại Phase 3: `bmad-spec` rồi `requirements-analysis` |
| Chưa hiểu thị trường | Chạy lại `competitive-market-analysis` ở Phase 1 |
| UX chưa đủ state | Phase 4: `bmad-ux` kiểm tra loading/empty/error |
| Không có metric | Dùng Level 3, không bịa số |
| Figma MCP báo lỗi ghi | Kiểm tra seat (View không ghi được); xem `design-tools-ai` |
