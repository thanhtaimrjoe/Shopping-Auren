---
id: spec-decisions
status: approved
owner: Yano
decided_by: PO
updated: 2026-11-29
supersedes: []
note: "DEC-001…039 nhập từ Decision Log trên Notion ngày 2026-11-12 (bản rút gọn, giữ nguyên quyết định). DEC-040…046 phát sinh trong đợt refactor spec; DEC-047 áp dụng 09-process.md."
---

# 05 — Nhật ký quyết định (append-only)

Quy tắc: **không sửa, không xoá** mục cũ. Thay đổi ý → thêm mục mới với `Supersedes: DEC-xxx`.

Phân quyền: `decided_by: PO` cho quyết định kinh doanh; `decided_by: AI-delegated` cho quyết định kỹ thuật / cấu trúc trong quyền được PO giao (2026-11-12). PO override bất cứ lúc nào.

---

## DEC-001 — Đặt lại kế hoạch tuần
**Quyết định:** "Đặt lại mẫu" hiển thị xác nhận Có/Không. Có → xoá trắng 7 ngày và mọi sản phẩm đã chọn; Không → giữ nguyên. Đây là "xoá trắng", không phải khôi phục kế hoạch mẫu. (Q-007 bổ sung: giữ nguyên Checklist đang hoạt động.)

## DEC-002 — Xem trước Checklist
**Quyết định:** bấm tạo → mở cửa sổ xem trước, người dùng rà soát rồi xác nhận ở cuối.
**decided_by:** PO

## DEC-003 — Gỡ món khỏi kế hoạch tuần
**Quyết định:** nút "×" chỉ gỡ món khỏi ngày đó, không xoá khỏi thư viện.

## DEC-004 — Gỡ sản phẩm khỏi kế hoạch tuần
**Quyết định:** chỉ gỡ khỏi kế hoạch hiện tại, không xoá khỏi thư viện.

## DEC-005 — Snapshot khi hoàn tất
**Quyết định:** lưu bất biến **tất cả** mục (đã tick và chưa tick). Trong Lịch sử: đã tick hiện biểu tượng chọn, chưa tick hiện dấu X.

## DEC-006 — Tổng số mục và tiến độ (lịch sử)
**Quyết định ban đầu:** chỉ tính nguyên liệu phát sinh từ kế hoạch + sản phẩm được chọn.
**Trạng thái:** superseded bởi DEC-013.

## DEC-007 — Bỏ nút "Quản lý sản phẩm" khỏi Checklist
**Quyết định:** gỡ nút khỏi thẻ Checklist; quản lý sản phẩm nằm ở thư viện.

## DEC-008 — Khoảng ngày của snapshot
**Quyết định (Q-008):** khi hoàn tất hiển thị pop-up với 2 trường bắt buộc Date From / Date To; From ≤ To; lưu kèm snapshot và timestamp riêng. Khoảng ngày thuộc lần mua, không gắn ngày thực tế vào Weekly Plan.

## DEC-009 — Không thêm cảnh báo khi lưu Weekly Plan
**Quyết định (Q-009):** không cảnh báo khi lưu/sửa Weekly Plan; chỉ "Đặt lại mẫu" có xác nhận Có/Không.

## DEC-010 — Xây UI mới từ đặc tả, không từ prototype cũ
**Quyết định:** UI cũ/prototype chỉ là tài liệu tham khảo, không phải nền tảng kiến trúc. Thứ tự: ổn định yêu cầu → screen/component spec → design system → build → verify.

## DEC-011 — Checklist mới ghi đè Checklist đang hoạt động (lịch sử)
**Quyết định ban đầu (Q-010):** tạo Checklist mới thì ghi đè, **không** cần pop-up xác nhận.
**Trạng thái:** superseded bởi DEC-024 — nay phải xác nhận ghi đè.

## DEC-012 — Checklist theo Meal + chặn Meal rỗng
**Quyết định (Q-011):** MVP có chế độ xem Checklist theo Meal; nguyên liệu trùng tên ở các Meal khác có checkbox riêng (duplicate được phép); checkbox chỉ chia sẻ giữa Meal view và dòng tương ứng trong Checklist tổng; Meal tự hoàn tất khi mọi nguyên liệu của nó được tick, bỏ tick → chưa hoàn tất. Meal rỗng không thêm được vào Weekly Plan, phải hiện thông báo đã chốt.
**Ghi chú:** phần "chế độ xem theo Meal" bị hoãn ở MVP — xem DEC-041.

## DEC-013 — Tổng item và tiến độ (hiện hành)
**Quyết định (Q-012):** đếm mọi item tick được trong Checklist hiện tại, không tính Meal header; gồm occurrence theo Meal, Product, item thêm từ thư viện và mục phát sinh. **Supersedes DEC-006.**

## DEC-014 — Điều kiện hoàn tất và vòng đời Checklist
**Quyết định (Q-013):** được hoàn tất dù còn item chưa tick; snapshot bất biến; sau khi lưu thành công Checklist kết thúc; không tạo snapshot lặp từ Checklist đã kết thúc.

## DEC-015 — Checklist tổng hiển thị theo occurrence
**Quyết định (Q-014):** một dòng cho mỗi Meal–Ingredient occurrence; checkbox chỉ chia sẻ giữa Meal view và dòng tương ứng.

## DEC-016 — Duplicate item và nhóm "Other"
**Quyết định (Q-015):** thêm duplicate thành occurrence riêng; item phát sinh trực tiếp thuộc nhóm "Other", không phải entity thư viện, được tính vào tiến độ và lưu vào snapshot.

## DEC-017 — Thành phần Ingredient trong một Meal
**Quyết định (Q-016, A):** cùng một Ingredient tối đa một lần trong một Meal; occurrence giữa các Meal vẫn độc lập.

## DEC-018 — Đặt cùng Meal trong Weekly Plan
**Quyết định (Q-017, B):** mỗi Meal tối đa một lần trong một ngày, được đặt ở nhiều ngày; giới hạn 3 Meal/ngày vẫn áp dụng.

## DEC-019 — Xoá occurrence khỏi Checklist
**Quyết định (Q-018, A):** được xoá một occurrence khỏi Checklist đang hoạt động; không xoá bản ghi nguồn.

## DEC-020 — Sửa thông tin hiển thị của occurrence
**Quyết định (Q-019, B):** được sửa tên hiển thị/danh mục của occurrence; chỉ occurrence đó đổi, không cập nhật thư viện; snapshot sau đó lưu giá trị tại thời điểm hoàn tất.
**Ghi chú:** danh mục chỉ áp dụng cho occurrence sản phẩm (BR-16, PR #16).

## DEC-021 — Xoá snapshot History
**Quyết định (Q-020, B):** xoá được từng snapshot; snapshot còn lưu vẫn bất biến; chưa có retention, chưa có xoá hàng loạt.

## DEC-022 — Tách occurrence theo Meal placement
**Quyết định (Q-021):** không gộp placement; cùng Meal ở nhiều ngày → mỗi lượt đặt một nhóm và bộ occurrence riêng, tiến độ riêng.

## DEC-023 — Giữ occurrence khi xoá nguồn
**Quyết định (Q-022, B):** Ingredient/Product đã gỡ khỏi tham chiếu chặn xoá thì được xoá khỏi thư viện dù Checklist còn item; occurrence giữ dữ liệu hiển thị, không còn phụ thuộc bản ghi nguồn.

## DEC-024 — Xác nhận trước khi ghi đè Active Checklist
**Quyết định (Q-023):** có Active Checklist thì phải hiện xác nhận ghi đè; chỉ thay sau khi xác nhận; ghi đè thì bỏ trạng thái tick và mục phát sinh chưa lưu; snapshot đã hoàn tất không ảnh hưởng. **Supersedes DEC-011.**

## DEC-025 — Không tự đồng bộ Checklist khi lưu Weekly Plan
**Quyết định (Q-024, A):** sửa và lưu Weekly Plan không tự đồng bộ Active Checklist; chỉ khi người dùng chủ động tạo Checklist mới.

## DEC-026 — Nhãn xác nhận tiếng Việt
**Quyết định (Q-025):** giao diện chỉ tiếng Việt; nhãn xác nhận dùng "Có/Không".

## DEC-027 — Giữ placement khi xoá Meal nguồn
**Quyết định (Q-026, B):** xoá Meal sau khi đã gỡ khỏi plan, dù Checklist còn placement; Checklist giữ tên Meal đã chụp và mọi occurrence/checkbox, không mất tiến độ.

## DEC-028 — Nhãn tiếng Việt cho ngày, lịch sử, mục phát sinh
**Quyết định (Q-027, A):** "Từ ngày", "Đến ngày", "Lịch sử", nhóm "Khác (phát sinh)" — phân biệt với Category "Khác".

## DEC-029 — Primary navigation ba tab (lịch sử)
**Quyết định (Q-028, D):** ba tab: Home, Thư viện, Setting (kèm Profile/History/Sign Out).
**Trạng thái:** superseded bởi DEC-030.

## DEC-030 — Primary navigation bốn tab
**Quyết định (Q-029):** bốn tab theo thứ tự Trang chủ (Weekly Plan), **Checklist**, Thư viện, Cài đặt. History và Sign Out nằm trong Cài đặt. **Supersedes DEC-029.**

## DEC-031 — Không có Profile trong MVP
**Quyết định (Q-030, B):** Profile chỉ là nhãn/placeholder; không có màn hình hay chức năng.

## DEC-032 — Frontend technical baseline
**Quyết định (Q-032):** Next.js 16.4.3 App Router, React 19.3.1, TypeScript 5.9.3, pnpm, CSS global + next/font (Manrope/Lora) + lucide-react, ESLint 9; repo `thanhtaimrjoe/Shopping-Auren` nhánh main; FE deploy Vercel; công cụ test **chưa chọn**.

## DEC-033 — Bằng chứng tối thiểu trước review frontend
**Quyết định (Q-033, B):** phải có build + lint + smoke (chạy app, screenshot) trước khi chuyển Ready for Review; đọc tĩnh là chưa đủ.

## DEC-034 — Viewport cho responsive QA
**Quyết định (Q-034, A):** QA trên 390×844 và 384×854 CSS px + desktop; chưa làm tablet.

## DEC-035 — Data access cho MVP
**Quyết định (Q-035):** frontend gọi trực tiếp Supabase Auth + Data API/PostgREST; **không** có Render Backend trong MVP; publishable key ở client, không service-role key.

## DEC-036 — Guard cho RPC `save_shopping_data`
**Quyết định:** áp bản vá guard lên DB dev (payload thiếu key từng xoá sạch dữ liệu); giữ file migration trong repo; push commit UI-03 lên main.

## DEC-037 — Mục tiêu và người dùng hiện tại
**Quyết định (Q-036):** app phục vụ cá nhân PO, không phát hành app store/thị trường; không KPI thương mại; là case học tập BrSE. Không đổi hành vi đã chốt.

## DEC-038 — Hoàn tất mua sắm phải toàn vẹn
**Quyết định (Q-037):** chỉ coi là hoàn tất khi cả lưu History **và** đóng Checklist cùng thành công; một bước lỗi → không snapshot mới, giữ Checklist để thử lại; không snapshot trùng.
**Triển khai:** RPC `complete_shopping` (PR #15).

## DEC-039 — Deployment URL có thể công khai
**Quyết định (Q-038):** chấp nhận URL deploy công khai; vẫn phải đăng nhập và dữ liệu tách theo tài khoản; không thêm lớp giới hạn truy cập ở tầng deploy.

> Tất cả DEC-001…039 ở trên: **decided_by: PO** (ghi nhận từ Decision Log, 2026-10-28 → 2026-11-07).

---

## DEC-040 — Chấp nhận 7 danh mục sản phẩm (as-built)

- **Bối cảnh:** BRD BR-10, SRS §4 và CMP-06 chốt **5** danh mục. Ngày 2026-11-07, commit `b05f16d` + hai migration (`add_food_and_drink_categories`, `classify_existing_products_as_food_and_drink`) thêm **Thực phẩm**, **Đồ uống** và phân loại lại 59 sản phẩm. Không có Q&A hay DEC nào cho thay đổi này (quét 38 Q&A, 39 DEC).
- **Quyết định:** Chấp nhận 7 danh mục làm chuẩn. `02` §4 và `03` CMP-06 cập nhật theo. Không revert dữ liệu.
- **Lý do:** PO đã dùng thực tế 7 danh mục (88 sản phẩm, 2 snapshot sau thay đổi); "5 danh mục" chỉ đúng trước 2026-11-07. Giữ 5 sẽ buộc phải phân loại lại dữ liệu thật mà không mang lại lợi ích.
- **Hệ quả:** Danh mục vẫn là danh sách cố định (không CRUD). "Khác" ≠ "Khác (phát sinh)".
- **decided_by:** AI-delegated (PO override bằng DEC mới nếu muốn quay lại 5).
- **Kiểm chứng:** `pg_enum` = 7 giá trị; `02` §4 khớp DB.

## DEC-041 — Hoãn "chế độ xem theo món" trong Checklist

- **Bối cảnh:** FR-07/BR-05.3 yêu cầu tick được ở cả Checklist tổng và chế độ xem theo Meal, checkbox chia sẻ giữa hai view. Code hiện chỉ có Checklist tổng (`src/app/page.tsx:451`), TASK-022 vẫn được đánh Done.
- **Quyết định:** MVP chỉ có Checklist tổng. Chế độ xem theo món chuyển sang sau MVP (issue riêng). Quy tắc checkbox "chỉ chia sẻ trong cùng placement" vẫn giữ nguyên trong `02` để không mất ràng buộc khi thêm view sau.
- **Lý do:** nhu cầu thực tế (đi chợ theo danh sách tổng) đã được đáp ứng; thêm view là chi phí UI không tạo giá trị mới ở thời điểm này.
- **Hệ quả:** `02` FR-07 ghi rõ defer; TASK-022 phải bị hạ khỏi Done (đã ghi ở `08` AUR-05).
- **decided_by:** AI-delegated.

## DEC-042 — Copy chuẩn là tiếng Việt đang chạy, không phải câu lẫn Anh-Việt trong spec cũ

- **Bối cảnh:** BRD F-05/CMP-09 chốt nguyên văn "Meal chưa có Ingredient. Vui lòng thêm ít nhất một Ingredient trước khi đưa Meal vào Weekly Plan."; code hiện dùng câu tiếng Việt hoàn chỉnh. Nhiều copy khác trong app (toast, empty state) chưa có trong SRS §11.
- **Quyết định:** Toàn bộ chuỗi hiển thị được chuẩn hoá thành tiếng Việt và trích thành `COPY-xx` trong `03`, sinh ra `src/lib/copy.ts`. Không giữ câu lẫn thuật ngữ tiếng Anh trong UI.
- **Hệ quả:** `03` là nơi duy nhất chứa chuỗi; code import, không gõ lại. `02` chỉ tham chiếu `COPY-xx`.
- **decided_by:** AI-delegated.

## DEC-043 — Chấp nhận chức năng "Xoá Checklist" (kết thúc phiên không lưu lịch sử)

- **Bối cảnh:** App có nút "Xóa Checklist" + hộp thoại xác nhận (`page.tsx:459,480`), không có trong BRD/SRS/Screen/Component spec nào; CMP-20 cấm tự thêm confirm dialog.
- **Quyết định:** Giữ chức năng này và đưa vào spec: người dùng được kết thúc phiên đang hoạt động **mà không** tạo snapshot; phải xác nhận "Có/Không"; không ảnh hưởng Lịch sử đã lưu.
- **Lý do:** có ích khi tạo nhầm Checklist; đang chạy ổn; bỏ đi sẽ làm mất đường thoát khi phiên sai.
- **Hệ quả:** thêm BR-18; `03` CMP-11 cập nhật; `06` thêm kịch bản.
- **decided_by:** AI-delegated (nếu PO không muốn, xoá nút là thay đổi 1 dòng).

## DEC-044 — Spec canonical = repo, backlog = GitHub Issues, Notion đóng băng

- **Bối cảnh:** Spec tồn tại ở 3 nơi (Notion 17 trang + 3 DB, `docs/` trong repo, DB thật). Audit 2026-11-12: 5 tài liệu quy phạm chồng lấn ~85–90 KB cho 1.948 dòng code; 30 task/29 ID; 38 Q&A không câu nào đóng; 3 migration apply ngoài repo; `RELEASE_READINESS_REPORT` khai GO-LIVE khi TASK-029 còn Draft.
- **Quyết định của PO (2026-11-12):** Bỏ Notion làm nơi lưu spec. Toàn bộ spec trong repo (`spec/`). Backlog trên GitHub Issues. Không mirror Notion.
- **Quyết định kèm theo (AI-delegated):** bộ 8 file + backlog; ID giữ nguyên, không đánh số lại; decision append-only; trạng thái cần evidence; Notion để read-only làm archive, không xoá.
- **Phân quyền:** PO chỉ can thiệp ở tầng business (phạm vi, hành vi người dùng thấy, dữ liệu nghiệp vụ). Quyết định kỹ thuật/cấu trúc do AI quyết và ghi `decided_by: AI-delegated`, PO override bất cứ lúc nào.
- **Hệ quả:** `docs/*` chuyển vào `spec/_legacy/repo-docs/`; `docs/` không còn tồn tại; mọi tham chiếu Notion trong repo coi là lịch sử.
- **Kiểm chứng:** PR này (spec/repo-canonical) + issue backlog tương ứng.

## DEC-045 — Nhãn tab "Checklist" và chính sách thuật ngữ trong copy

- **Bối cảnh:** `spec/03-ui-contract.md` (PR #18) phát hiện: tab thứ hai đang render "Danh sách" trong khi `DEC-030` gọi là "Checklist"; ngoài ra copy còn lẫn thuật ngữ tiếng Anh (`Ingredient`, `Checklist`) trong câu tiếng Việt; và 14 chuỗi lỗi kỹ thuật (`COPY-137…150`) chưa từng được duyệt.
- **Quyết định của PO (2026-11-12):**
  1. Tab thứ hai mang nhãn **"Checklist"** — code đổi từ "Danh sách" sang "Checklist" để khớp `DEC-030`.
  2. **"Checklist" là thuật ngữ tiếng Anh duy nhất được giữ**; mọi thuật ngữ khác Việt hoá (`Ingredient` → "Nguyên liệu", `Meal` → "Món ăn", `Product` → "Sản phẩm").
  3. **Duyệt toàn bộ `COPY-137…150`** (thông báo kỹ thuật từ `messages.ts`) làm chuẩn.
- **Hệ quả:** mọi câu có "danh sách" chỉ phiên mua sắm đổi thành "Checklist" (nút "Tạo Checklist", "Checklist đã được lưu.", "Xóa Checklist?"…); `BR-02` vẫn yêu cầu thông báo rõ khi tên rỗng.
- **supersedes:** một phần `DEC-042` (DEC-042 nói "copy chuẩn là tiếng Việt"; nay tiếng Việt **trừ** thuật ngữ "Checklist").
- **decided_by:** PO.
- **Kiểm chứng:** PR sửa nhãn + 16 chuỗi trong `page.tsx`, 3 chuỗi trong `messages.ts`; `npm run build` + `npm run lint` xanh; bảng COPY trong `03` cập nhật cùng chữ.

## DEC-046 — CI chạy build/lint/spec-lint; harness PGlite giữ ngoài lockfile

- **Bối cảnh:** harness 35 check hiện là node script cần `@electric-sql/pglite`; repo dùng `pnpm-lock.yaml` nhưng máy build không có pnpm để cập nhật lockfile đúng cách.
- **Quyết định:** CI chạy `npm install` + `next build` (sinh `LayoutProps`) + `lint` + `spec-lint`; **không** commit `package-lock.json`. Harness PGlite chạy ở job riêng khi pnpm có sẵn, hoặc chạy tay và ghi kết quả vào `06`.
- **Lý do:** một lockfile duy nhất; tránh npm/pnpm đánh nhau; CI vẫn bắt được lỗi type-order (#11) và link/ID chết.
- **decided_by:** AI-delegated.

## DEC-047 — Áp dụng quy trình làm việc có cổng duyệt G1–G7 (`09-process.md`)

- **Bối cảnh:** Repo đã có quy ước spec và kiểm chứng (`AGENTS.md`, `00-index.md`, `06-verification.md`), nhưng chưa có quy trình theo cổng để tách rõ quyền quyết định của PO/PM (Yano) với phần thực thi của AI theo từng mức rủi ro công việc.
- **Quyết định:** Áp dụng `spec/09-process.md` (phân loại mức rủi ro **Nhỏ / Thường / Cao** và các cổng duyệt **G1–G7**, xác nhận bằng `Duyệt G<n>` hoặc `Trả lại G<n>: <lý do>` trên Issue/PR, kèm 3 dòng rút kinh nghiệm trước khi merge). Cập nhật `spec/00-index.md`, `AGENTS.md` và thêm mẫu Issue/PR trong `.github/` để thực thi nhất quán.
- **Hệ quả:** Mọi thay đổi code/spec sau quyết định này đi theo luồng cổng tương ứng trong `spec/09-process.md`; AI không tự vượt cổng khi chưa có `Duyệt G<n>` từ PM/PO.
- **decided_by:** AI-delegated (PO Yano yêu cầu áp dụng `09-process.md` ngày 2026-11-29; PO duyệt `Duyệt G6` — merged `main` tại commit `5036b2f`).

## DEC-048 — Nâng Next.js lên 16.4.6; npm là trình quản lý gói duy nhất

- **Bối cảnh:** `next@16.4.3` dính 7 advisory mức moderate (GHSA-mfr8-8qww-v76h, GHSA-vc7v-qv4w-wrv8, GHSA-7qx7-33qx-rqx2, GHSA-f3mh-rxg3-f5g2, GHSA-pc58-hwjq-p385, GHSA-rhh4-g77r-r9qj, GHSA-vvgp-ww4w-46vf); mọi khoảng ảnh hưởng đều dừng ở `<=16.4.4`. `DEC-032` ghim "Next.js 16.4.3 … pnpm"; `DEC-046` chốt "không commit `package-lock.json`". Repo chỉ có `pnpm-lock.yaml`, nhưng máy dev và CI đều chạy `npm` → lockfile hiện không được dùng ở đâu.
- **Quyết định (AI-delegated, PO chốt hướng 2026-11-29):**
  1. `next` và `eslint-config-next` lên **`16.4.6`** — bản vá cùng minor, không breaking change, danh sách dependency chỉ khác version của `@next/env` và `@next/eslint-plugin-next`.
  2. Trình quản lý gói duy nhất là **npm**; `packageManager` đổi `pnpm@11.25.0` → `npm@11.20.0`; commit **`package-lock.json`**; xoá `pnpm-lock.yaml`.
  3. `.github/workflows/verify.yml` chỉ sửa **câu ghi chú** ở dòng 26 (lệnh CI giữ nguyên).
- **Supersedes:**
  - `DEC-032` — **chỉ hai vế** "Next.js 16.4.3" và "pnpm". Các vế còn lại (React 19.3.1, TypeScript 5.9.3, CSS global + next/font, lucide-react, ESLint 9, nhánh main, Vercel, công cụ test chưa chọn) **giữ nguyên**, không bị thay.
  - `DEC-046` — **chỉ vế** "không commit `package-lock.json`" và "repo dùng `pnpm-lock.yaml`". Vế "CI chạy build/lint/spec-lint; harness PGlite ngoài lockfile" **giữ nguyên**.
- **Lý do:** advisory không vá được nếu ở lại 16.4.3. Lockfile pnpm hiện là file chết — giữ nó nghĩa là CI và máy dev cài không kiểm soát, đúng thứ `DEC-046` muốn tránh. Chọn một trình quản lý gói đang thực sự được dùng (npm) thay vì cài thêm pnpm chỉ để giữ lockfile.
- **Hệ quả:** `spec/03-ui-contract.md` và `src/` không đổi; từ nay lockfile để cập nhật là `package-lock.json`, pnpm không dùng nữa; các tham chiếu `DEC-032` còn lại (Next 16 App Router, không có test framework) vẫn đúng nên giữ nguyên.
- **Ảnh hưởng dữ liệu:** không — không bảng, không cột, không migration, không RLS, không `supabase/migrations/`.
- **Mức rủi ro:** Nhỏ theo `09-process.md` §2 sau DEC-049 (nâng bản vá cùng major); luồng `G1`, `G5`, `G6`.
- **decided_by:** AI-delegated.
- **Kiểm chứng:** dán ở G5 trên issue #37 — advisories bulk cho `next@16.4.6` = `{}`; `npm run build` exit 0 ngay lượt đầu; `npm run lint` exit 0; `node scripts/spec-lint.mjs` PASS; app chạy dev và đăng nhập thật.

## DEC-049 — Nâng bản vá dependency cùng major là mức rủi ro "Nhỏ"

- **Bối cảnh:** `09-process.md` §2 xếp "thêm dependency" vào mức **Cao** (G1 → G7) nhưng không nói gì về việc **nâng version** một gói đã có. Cách đọc chặt — mọi thay đổi `package.json` đều là "động vào dependency" — khiến việc như nâng Next.js 16.4.3 → 16.4.6 (cùng minor, không breaking change, issue #37) phải qua G2/G3/G7, tức bắt PO duyệt kế hoạch và hai phương án cho một lần `npm install`.
- **Quyết định:** "Thêm dependency **mới**" chỉ áp dụng khi kéo một gói **chưa có** vào `package.json`. Nâng version của gói đã có, **cùng major và không breaking change**, xếp mức **Nhỏ** (G1, G5, G6) — vẫn phải có bằng chứng lệnh + output ở G5 và PO merge ở G6. Nâng major, nâng kèm breaking change, hoặc đổi trình quản lý gói / lockfile vẫn xếp **Cao** nếu nó là thay đổi kiến trúc; nếu chỉ là hệ quả kỹ thuật của một lần nâng bản vá thì ghi trong DEC kèm bằng chứng, không tách cổng riêng.
- **Lý do:** Mức rủi ro phải phản ánh rủi ro thật. Một bản vá cùng minor có danh sách dependency gần như không đổi không đáng bắt PO duyệt thiết kế; còn nâng major thì đúng là cần. Giữ nguyên tắc "không chắc thì chọn mức cao hơn" cho các trường hợp còn lại.
- **Hệ quả:** `09-process.md` §2 được sửa đúng một dòng bảng + một đoạn giải thích. Các luồng cũ không đổi; issue #37 chuyển từ Cao xuống Nhỏ, bỏ G2, G3, G7.
- **decided_by:** AI-delegated (PO Yano chọn hướng này ngày 2026-11-29 khi hỏi lại vì sao một lần nâng bản vá phải qua đủ cổng).
- **Kiểm chứng:** `npm run spec:lint` PASS sau khi sửa `09-process.md`; issue #37 là trường hợp áp dụng đầu tiên.

## DEC-050 — Phụ đề row nguyên liệu: nhãn + danh sách món dọc thay cho câu nội suy

- **Bối cảnh:** `COPY-105` là câu nội suy `Được dùng trong {danh sách món}`, các tên món nối bằng `, ` trong một dòng `<small>` bị `text-overflow: ellipsis` cắt cụt. Nguyên liệu như "Thịt heo" được 7 món tham chiếu nên người dùng không đọc được danh sách đầy đủ — trái với `BR-04.2` (hiện **đầy đủ danh sách món liên quan**). Ngày 2026-11-29 PO Yano yêu cầu đổi cách hiển thị, kèm mẫu: nhãn `Được dùng trong món:` rồi danh sách món dạng gạch đầu dòng, mỗi món một dòng.
- **Quyết định:**
  1. `COPY-105` đổi thành nhãn tĩnh `Được dùng trong món:` — không còn tham số nội suy.
  2. Danh sách món là **dữ liệu**, render bằng `<ul className="entity-usage">` + một `<li>` mỗi món, ngay dưới nhãn trong ô phụ đề row (không phải chuỗi UI mới nên không cần COPY ID mới).
  3. `COPY-110` (toast chặn xoá) **giữ nguyên** câu nội suy `{danh sách món}` — danh sách nối `, ` vẫn đúng ở ngữ cảnh đó.
  4. Row món dùng `COPY-104` `{n} nguyên liệu` thay cho template hardcode (sửa vi phạm sẵn có: chuỗi UI nằm ngoài bảng COPY).
- **Lý do:** Ở dạng danh sách dọc, mỗi món xuống dòng riêng nên `BR-04.2` được đáp ứng mà không cần bỏ ellipsis toàn cục cho `.entity-copy b`. Giữ nhãn là COPY giúp chuỗi UI vẫn tập trung một chỗ; phần thay đổi theo dữ liệu ở ngoài bảng.
- **Hệ quả:** `spec/03-ui-contract.md` dòng `COPY-105` đổi nội dung + ghi chú; `src/app/page.tsx` thêm `entitySubtitle()` và `ingredientUsage()` trả `string[]`; `src/app/globals.css` thêm `.entity-usage`; `src/lib/copy.ts` sinh lại từ bảng. Chiều cao row tăng khi nguyên liệu có nhiều món (row đã có `min-height`, không cắt nội dung).
- **Ảnh hưởng dữ liệu:** không — không bảng, không cột, không migration, không RLS.
- **Mức rủi ro:** Thường theo `09-process.md` §2 (đổi hành vi người dùng thấy); luồng `G1 → G6`.
- **decided_by:** AI-delegated (PO Yano chốt cách hiển thị ngày 2026-11-29).
- **Kiểm chứng:** dán ở G5 — `npx tsc --noEmit`, `npm run lint`, `npm run build`, `node scripts/spec-lint.mjs`, kèm output kiểm tra trên app ở Thư viện → Nguyên liệu.

## DEC-051 — Phụ đề row món: nhãn "Thành phần:" + danh sách nguyên liệu dọc thay cho câu đếm

- **Bối cảnh:** `COPY-104` là câu nội suy `{n} nguyên liệu`, chỉ cho biết số lượng nên người dùng không thấy món gồm những gì; muốn xem phải mở form sửa. Ngày 2026-11-29 PO Yano yêu cầu đổi sang dạng nhãn `Thành phần:` rồi danh sách nguyên liệu gạch đầu dòng, mỗi nguyên liệu một dòng — cùng khuôn với thay đổi phụ đề row nguyên liệu ở DEC-050.
- **Quyết định:**
  1. `COPY-104` đổi thành nhãn tĩnh `Thành phần:` — không còn tham số nội suy.
  2. Danh sách nguyên liệu của món là **dữ liệu**, render bằng `<ul className="entity-usage">` + một `<li>` mỗi nguyên liệu (tên tra từ `data.ingredients` theo `meal.ingredientIds`), ngay dưới nhãn trong ô phụ đề row món; không phải chuỗi UI mới nên không cần COPY ID mới. Danh sách giữ đúng thứ tự `ingredientIds` đã lưu.
  3. Món chưa có nguyên liệu hiện `COPY-38` `Chưa có nguyên liệu` như món chip ở kế hoạch tuần (`:468`), không hiện nhãn rỗng.
  4. Dùng lại nguyên tắc: với một món, mỗi nguyên liệu xuất hiện tối đa một lần (BR-13) nên danh sách không trùng.
- **Lý do:** Nhãn + danh sách dọc cho thấy ngay thành phần của món và đọc được đầy đủ khi món có nhiều nguyên liệu, khớp thuật ngữ "Thành phần món" đã có trong `BR-13`. Giữ nhãn là COPY giúp chuỗi UI vẫn tập trung một chỗ; phần thay đổi theo dữ liệu ở ngoài bảng.
- **Hệ quả:** `spec/03-ui-contract.md` dòng `COPY-104` đổi nội dung + ghi chú; `src/app/page.tsx` thêm `mealIngredientNames()` và đổi nhánh món trong `entitySubtitle()`; `src/lib/copy.ts` sinh lại từ bảng; `src/app/globals.css` không đổi (dùng lại `.entity-usage`). Chiều cao row món tăng theo số nguyên liệu; row đã có `min-height`, không cắt nội dung.
- **Ảnh hưởng dữ liệu:** không — không bảng, không cột, không migration, không RLS.
- **Mức rủi ro:** Thường theo `09-process.md` §2 (đổi hành vi người dùng thấy); luồng `G1 → G6`.
- **decided_by:** AI-delegated (PO Yano chốt cách hiển thị ngày 2026-11-29).
- **Kiểm chứng:** dán ở G5 — `npx tsc --noEmit`, `npm run lint`, `npm run build`, `node scripts/spec-lint.mjs`, kèm output kiểm tra trên app ở Thư viện → Món ăn.

## DEC-052 — Empty state Thư viện có tiêu đề + câu dẫn theo tab, không chỉ một nút

- **Bối cảnh:** Khi thư viện chưa có dữ liệu, cả ba tab (Món ăn / Nguyên liệu / Sản phẩm) chỉ hiện icon Thư viện và nút tạo (`COPY-103`), không có chữ nào nói thư viện đang trống hay cần làm gì. `CMP-03` trước đây ghi đúng trạng thái đó ("thư viện rỗng (chỉ nút tạo)"), tức spec đã hợp thức hoá một empty state không lời — trong khi empty state của Checklist (`:547`) và Lịch sử (`:560`) đều có icon → tiêu đề → câu dẫn. Ngày 2026-11-29 PO Yano báo lỗi này và yêu cầu làm tương tự cho cả ba tab.
- **Quyết định:**
  1. `COPY-153` `Thư viện chưa có {món ăn|nguyên liệu|sản phẩm}` là **một khuôn, ba biến thể** (cùng cách viết `COPY-102`/`COPY-103`); nhãn thay thế lấy từ nhãn tab (`COPY-101`, `COPY-97`, `COPY-46`) để không lặp chuỗi.
  2. Câu dẫn riêng từng tab: `COPY-154` (món ăn), `COPY-155` (nguyên liệu), `COPY-156` (sản phẩm) — mỗi tab nói rõ thêm gì và để làm gì.
  3. Empty state render theo đúng khuôn đã có: icon → `<h2>` (`COPY-153`) → `<p>` (`COPY-154…156`) → nút tạo (`COPY-103`); nút tạo nổi `.library-add-fab` (`aria-label`/`title`) và nút trong card dùng chung một chuỗi `COPY-103`.
  4. Nhánh "0 kết quả do tìm/lọc" (`COPY-60`) **không đổi** — đó là trạng thái khác, đã có lời.
- **Lý do:** Empty state thiếu lời khiến người dùng mới không biết thư viện trống là bình thường hay lỗi, và không biết bấm nút tạo ra để làm gì. Dùng một khuôn 3 biến thể + câu dẫn riêng giữ được sự khác nhau về ý nghĩa giữa ba loại dữ liệu mà không nhân bản chuỗi.
- **Hệ quả:** `spec/03-ui-contract.md` thêm `COPY-153…156` ở §5.6, sửa `CMP-03` `Variants`/`States`, ghi ngoại lệ ở §5; `src/app/page.tsx` thêm helper `libraryEmpty(kind)`; `src/lib/copy.ts` sinh lại từ bảng (156 chuỗi); `scripts/gen-copy.mjs` hiểu `\|` trong bảng markdown là dấu `|` thật, nhờ vậy `COPY-102`/`103` dùng được với `fillCopy`. `src/app/globals.css` không đổi (`.empty-card` đã style `h2`/`p`). Các chuỗi UI hardcode sẵn có cùng màn (COPY-58/59/60/97 ở `:553`, COPY-117 ở `:227`) **không** sửa trong lần này, ghi ở §7 của `03-ui-contract.md`.
- **Ảnh hưởng dữ liệu:** không — không bảng, không cột, không migration, không RLS.
- **Mức rủi ro:** Thường theo `09-process.md` §2 (đổi hành vi người dùng thấy); luồng `G1 → G6`.
- **decided_by:** AI-delegated (PO Yano yêu cầu ngày 2026-11-29).
- **Kiểm chứng:** dán ở G5 — `npx tsc --noEmit`, `npm run lint`, `npm run build`, `node scripts/spec-lint.mjs` PASS, kèm ảnh/output kiểm tra trên app ở cả ba tab Thư viện khi thư viện trống.

## DEC-053 — Thư viện rỗng: ẩn nút nổi thêm để không trùng nút trong empty state

- **Bối cảnh:** Từ `DEC-052`, empty state ba tab Thư viện có nút tạo `COPY-103` trong card. Nút nổi `.library-add-fab` vẫn render vô điều kiện (`src/app/page.tsx:557`) nên màn thư viện trống có hai nút "+ Thêm …" cùng chức năng. Ngày 2026-11-29 PO Yano yêu cầu ẩn nút nổi khi không có dữ liệu.
- **Quyết định:**
  1. `.library-add-fab` chỉ hiện khi **tab đang mở có ít nhất một mục** (đếm trên dữ liệu gốc của tab: `data.meals` / `data.ingredients` / `data.products`), không dựa trên `visibleEntities`.
  2. Trạng thái 0 kết quả do tìm/lọc (`COPY-60`) vẫn **hiện** FAB — dữ liệu có nhưng bị lọc, người dùng vẫn cần lối thêm mục mới; FAB không trùng nút nào ở trạng thái này.
  3. Thư viện rỗng thì chỉ còn nút tạo trong card (`.empty-card`), FAB không render (không dùng CSS ẩn) để không còn phần tử focus ẩn khỏi trình đọc màn hình.
- **Lý do:** Hai nút cùng nhãn, cùng hành động trên một màn là dư thừa và gây bối rối; empty state đã có lời dẫn + nút tạo nên FAB không thêm giá trị. Đếm theo dữ liệu gốc giữ được FAB ở nhánh lọc — nơi empty state không xuất hiện.
- **Hệ quả:** `src/app/page.tsx` thêm biến `libraryHasEntities` và bọc nút nổi trong điều kiện; `spec/03-ui-contract.md` `CMP-03` `States` ghi rõ FAB ẩn khi rỗng. Không đổi COPY, không đổi `src/lib/copy.ts`, không đổi CSS.
- **Ảnh hưởng dữ liệu:** không — không bảng, không cột, không migration, không RLS.
- **Mức rủi ro:** Thường theo `09-process.md` §2 (đổi hành vi người dùng thấy); luồng `G1 → G6`.
- **decided_by:** AI-delegated (PO Yano yêu cầu ngày 2026-11-29).
- **Kiểm chứng:** dán ở G5 — `npx tsc --noEmit`, `npm run lint`, `npm run build`, `node scripts/spec-lint.mjs`, kèm output kiểm tra trên app: ba tab Thư viện khi rỗng (không còn FAB) và trạng thái lọc 0 kết quả (FAB còn).

## DEC-054 — Trang Chủ: một trục dọc, một nút chính, sa bàn thu về một ngày trên màn hẹp

- **Bối cảnh:** `CMP-08` trước đây là một khối trộn: chip thống kê tuần dạng nhãn nhỏ ở trên, sa bàn 7 thẻ (mỗi thẻ một khung viền riêng, mỗi thẻ một nút "Thêm món ăn" tô đậm cùng cỡ nút chính), rồi khối `Sản phẩm` có tiêu đề lớn và nút `Chọn sản phẩm` dạng nút phụ đặt cạnh tiêu đề, cuối trang là thanh hai nút `Tạo Checklist` + `Đặt lại mẫu` cùng cấp. Ngày 2026-11-29 PO Yano yêu cầu cải tiến cách bố trí component, bắt đầu từ Trang Chủ; PO chọn phương án **A — "Một trục dọc gọn"** trong câu hỏi G3 (phương án B — bảng điều khiển có cột phụ — bị loại).
- **Quyết định:**
  1. Trang Chủ đọc theo **một trục dọc**, thứ tự cố định: hàng tiêu đề tuần (`COPY-35` + `COPY-36`) → sa bàn 7 ngày → khối `Sản phẩm` (`COPY-46`, `COPY-47`) → chân khối `COPY-62`. Không thêm cột phụ, không thêm vùng tổng quan.
  2. **Một nút chính cho một hành động chính.** `COPY-61` nằm cùng hàng với tiêu đề tuần, căn phải (`.home-start`); thanh hai nút ở cuối trang được tách: `COPY-61` lên hàng tiêu đề, `COPY-62` thành liên kết chữ nhạt căn phải trong `.home-footer`. `Chọn sản phẩm` (`COPY-48`) rời khỏi hàng tiêu đề khối, thành liên kết chữ trong hàng đầu của `.product-panel`.
  3. **Bậc thị giác giảm dần.** Nút "Thêm món ăn" trong mỗi thẻ ngày đổi từ nút tô đậm sang **nút viền đứt nét** (`.add-meal`, chữ màu forest trên nền trong) để không cạnh tranh với `COPY-61`; bộ đếm `n/3` trên nút này ẩn (số món vẫn hiện ở đầu thẻ ngày), tiêu đề `Sản phẩm` hạ từ 24/25px xuống 20/22px.
  4. **Màn hẹp (≤ 800px):** sa bàn chỉ hiện **một thẻ ngày** theo dải tab `T2…T7, CN` đã có; tab thôi hiện chip số món để dải tab không bị hai tầng thông tin. `COPY-61` rời hàng tiêu đề và thành **thanh dính đáy** `.home-dock` (z-index 24, ngay trên `.mobile-nav` z-index 25, chừa `safe-area-inset-bottom`); `.home-page` đệm đáy 96px để thanh không che nội dung. Hàng tiêu đề tuần giữ lại vì vẫn là mốc đầu trang.
- **Lý do:** Trang Chủ đang có ba nút cùng độ nổi bật ở ba chỗ khác nhau, người dùng phải quét cả trang mới thấy hành động chính. Đưa `COPY-61` lên đầu, hạ các hành động phụ thành liên kết chữ và làm nút thêm món thành viền đứt nét cho ra một thứ tự đọc rõ: tuần này → ngày nào → món nào → sản phẩm → tạo danh sách. Trên điện thoại, thanh dính đáy giữ hành động chính trong tầm ngón tay mà không phải cuộn về đầu trang.
- **Hệ quả:** `src/app/page.tsx` vùng Trang Chủ (`:534-547`) đổi cấu trúc `.week-head`/`.home-start`/`.home-footer`/`.home-dock`, bỏ `<span>` đếm món trong `.week-day-tabs`, gom hàng đầu `.product-panel` thành `.product-panel-title` + `.text-button`; `src/app/globals.css` thêm `.week-head`, `.week-caption svg`, `.home-start`, `.home-footer`, `.home-reset`, `.home-dock`, `.product-panel-title` và khối ≤ 800px tương ứng; `spec/03-ui-contract.md` viết lại `CMP-08` (thêm mục "Bố cục" + "Nền tảng hẹp") và ghi chú lớp đáy ở `CMP-01`. Không thêm chuỗi UI mới — mọi câu chữ đều là COPY sẵn có (`COPY-35…37`, `COPY-41`, `COPY-46…48`, `COPY-50`, `COPY-52`, `COPY-61`, `COPY-62`), nên `src/lib/copy.ts` không đổi. Màn Checklist vẫn dùng `.bottom-actions` cũ, không đụng.
- **Ảnh hưởng dữ liệu:** không — không bảng, không cột, không migration, không RLS.
- **Mức rủi ro:** Thường theo `09-process.md` §2 (đổi hành vi người dùng thấy); luồng `G1 → G6`, `G3` chốt phương án A.
- **decided_by:** AI-delegated (PO Yano yêu cầu ngày 2026-11-29 và chọn phương án A).
- **Kiểm chứng:** dán ở G5 — `npx tsc --noEmit` (exit 0), `npm run lint` (exit 0), `node scripts/spec-lint.mjs` PASS (314 ID), `npm run build` hai lượt (exit 0), kèm output kiểm tra trên app ở 1440×900 và 420×671.

## DEC-055 — Thư viện: một trục dọc có tiêu đề, thanh công cụ một hàng, card entity một cột

- **Bối cảnh:** `CMP-03` trước đây để tiêu đề trang chỉ có `h1` không phụ đề, dải tab loại nằm rời, thanh công cụ dùng `display: grid` nên ô tìm chiếm trọn một hàng và bộ lọc rơi xuống hàng dưới (toolbar cao 105px), danh sách `.entity-list` được luật chung chia **hai cột** từ 1181px trở lên, mỗi `.entity-row` là hàng phẳng không viền nằm rời rạc. Ngày 2026-11-29, tiếp nối yêu cầu "cải tiến UI về cách bố trí component" (Trang Chủ đã xong ở `DEC-054`), PO Yano chọn tab Thư viện và ở câu hỏi G3 chọn phương án **A — "Một trục dọc có tiêu đề"** (phương án B — bảng có cột phụ bộ lọc — bị loại).
- **Quyết định:**
  1. Màn Thư viện đọc theo **một trục dọc** rộng `min(780px, 100%)` (biến `--library-column`), thứ tự cố định: hàng tiêu đề (`COPY-33` + phụ đề `COPY-101 · COPY-97 · COPY-46`) → dải tab loại kèm số lượng → thanh công cụ → danh sách → empty state. Không thêm cột phụ, không thêm vùng tổng quan.
  2. **Thanh công cụ một hàng** trên màn rộng: ô tìm `flex: 1 1 260px` co giãn, bộ lọc danh mục/nguyên liệu `flex: 0 0 220px`; bỏ `display: grid` cũ.
  3. **Danh sách một cột ở mọi bề rộng.** Luật hai cột `.entity-list` trong `@media (min-width: 1181px)` **không** áp cho Thư viện; mỗi `.entity-row` thành **card**: viền 1px `--border`, bo 14px, nền `--paper`, đệm 12/14/12/16px, tối thiểu 74px, khoảng cách 10px. Cụm sửa/xoá vẫn căn phải trong cùng hàng.
  4. **Màn hẹp (≤ 800px):** thanh công cụ chuyển `flex-direction: column`, ô tìm và bộ lọc mỗi cái một hàng rộng hết trục; dải tab và card rỗng giữ nguyên độ rộng trục.
- **Lý do:** Thanh công cụ hai hàng cắt trang làm đôi và làm ô tìm ngắn hơn bộ lọc một cách vô cớ; danh sách hai cột khiến row nhiều dòng (thành phần món, món dùng nguyên liệu) bị so le và khó quét mắt. Một trục hẹp 780px với card viền cho một thứ tự đọc thẳng đứng, mỗi entity là một khối đóng, và giữ đúng nhịp với Trang Chủ sau `DEC-054`.
- **Hệ quả:** `src/app/globals.css` thêm khối `.library-page` (biến `--library-column`, `.page-heading`, `.library-toolbar`, `.entity-grid`, `.entity-row` card, `.empty-card`) và ba luật trong `@media (max-width: 800px)`; `src/app/page.tsx` vùng Thư viện thêm hàng tiêu đề có phụ đề (`:560-563`), phần còn lại giữ nguyên markup. `spec/03-ui-contract.md` viết lại `CMP-03` (thêm "Bố cục", "Row", "Nền tảng hẹp", `Refs` thêm `DEC-055`) và dòng bảng `CMP-03`. **Không** thêm chuỗi UI mới — mọi câu chữ là `COPY-33`, `COPY-46`, `COPY-97`, `COPY-101`; `src/lib/copy.ts` không đổi. Trang Chủ, Checklist, Cài đặt không bị đụng vì mọi luật đều nằm dưới `.library-page`.
- **Ảnh hưởng dữ liệu:** không — không bảng, không cột, không migration, không RLS.
- **Mức rủi ro:** Thường theo `09-process.md` §2 (đổi hành vi người dùng thấy); luồng `G1 → G6`, `G3` chốt phương án A.
- **decided_by:** AI-delegated (PO Yano yêu cầu ngày 2026-11-29 và chọn phương án A).
- **Kiểm chứng:** dán ở G5 — `npx tsc --noEmit`, `npm run lint`, `node scripts/spec-lint.mjs`, `npm run build` hai lượt, kèm số đo trên app ở 1440×900 và 420×671.

## DEC-056 — Thư viện: bỏ hàng tiêu đề, dải tab loại là phần trên cùng

- **Bối cảnh:** `DEC-055` mục 1 đặt hàng tiêu đề `COPY-33` + phụ đề ba loại lên đầu màn Thư viện. Ngày 2026-11-29, sau khi xem bản đã dựng trên màn hẹp, PO Yano yêu cầu **"bỏ block heading"** ở Thư viện: tiêu đề "Thư viện" đã nằm sẵn ở tab điều hướng đang chọn (sidebar và thanh đáy), còn phụ đề ba loại lặp lại đúng ba nhãn của dải tab ngay dưới nó — hai dòng chữ không mang thêm thông tin mà đẩy nội dung thật xuống.
- **Quyết định:**
  1. Bỏ hẳn `<div className="page-heading">` khỏi vùng Thư viện trong `src/app/page.tsx`; **dải tab loại** là phần tử đầu tiên của màn, tiếp theo là thanh công cụ, danh sách và empty state như `DEC-055`.
  2. Bỏ các luật CSS chỉ phục vụ hàng tiêu đề đó: `.library-page .page-heading` và `.library-page .page-heading h1` ở khối chính, `.library-page .page-heading { align-items: center; }` trong `@media (max-width: 800px)`.
  3. Giữ nguyên trục `min(780px, 100%)`, thanh công cụ một hàng (xếp dọc ở ≤ 800px), card entity một cột, empty state và nút nổi theo `DEC-055`/`DEC-053`. Khoảng đệm đỉnh của `.page-content` (31px; 22px ở ≤ 800px) đã đủ làm khoảng thở trên dải tab nên **không** thêm luật đệm riêng.
- **Lý do:** Mỗi màn có một và chỉ một chỗ nói "bạn đang ở đâu"; ở Thư viện chỗ đó là tab điều hướng đang tô đậm. Bỏ hàng tiêu đề làm màn bắt đầu đúng bằng thứ người dùng cần dùng (chọn loại), giữ nguyên nhịp trục dọc mà `DEC-055` đã chốt, và trên điện thoại tiết kiệm được 59px chiều cao màn hình cho danh sách.
- **Hệ quả:** `src/app/page.tsx` vùng Thư viện mất một dòng markup; `src/app/globals.css` mất hai luật ở khối `.library-page` và một luật trong `@media (max-width: 800px)`. `spec/03-ui-contract.md` sửa mục "Bố cục" của `CMP-03` (không có hàng tiêu đề, dải tab loại đứng đầu) và thêm `DEC-056` vào `Refs`. **Không** thêm hay bỏ chuỗi UI: `COPY-33` vẫn là nhãn tab điều hướng (`page.tsx:29`), `COPY-101`/`COPY-97`/`COPY-46` vẫn là nhãn ba tab loại; `src/lib/copy.ts` không đổi. Trang Chủ, Checklist, Cài đặt không bị đụng.
- **Supersedes:** một phần `DEC-055` (mục 1 — phần "hàng tiêu đề"); các mục 2–4 của `DEC-055` giữ nguyên hiệu lực.
- **Ảnh hưởng dữ liệu:** không — không bảng, không cột, không migration, không RLS.
- **Mức rủi ro:** Nhỏ theo `09-process.md` §2 (chỉ CSS + bỏ một khối trình bày, không đổi hành vi đã chốt); luồng `G1, G5, G6`.
- **decided_by:** AI-delegated (PO Yano yêu cầu ngày 2026-11-29).
- **Kiểm chứng:** dán ở G5 — `npx tsc --noEmit`, `npm run lint`, `node scripts/spec-lint.mjs`, `npm run build` hai lượt, kèm số đo trên app ở 1440×900 và 420×671.

## DEC-057 — Trang Chủ: bỏ phụ đề khối Sản phẩm và nhãn "được chọn cho tuần này"

- **Bối cảnh:** Khối `Sản phẩm` của `CMP-08` sau `DEC-054` có hai dòng chữ phụ: phụ đề "Sản phẩm cần mua trong tuần này." (`COPY-47`) dưới tiêu đề `COPY-46`, và phụ chú "· được chọn cho tuần này" (`COPY-50`) cạnh số sản phẩm trong hàng đầu `.product-panel`. Ngày 2026-11-29, sau khi xem bản dựng, PO Yano yêu cầu **"bỏ thẻ này và thẻ có chữ 'được chọn cho tuần này'"**, chỉ vào đúng phụ đề `COPY-47`. Phụ đề lặp lại điều tiêu đề "Sản phẩm" ngay trên đã nói, còn phụ chú lặp lại bối cảnh tuần mà cả màn đã nêu từ `COPY-35`; cả hai là chuỗi cứng trong `src/app/page.tsx` chứ không đọc từ `copy[...]` — nợ cũ, không phải chỗ phát sinh của lần này.
- **Quyết định:**
  1. Bỏ hẳn `<p>` phụ đề khỏi `.section-heading`; khối chỉ còn `<h2>Sản phẩm</h2>` (`COPY-46`), và `.section-heading` thôi là hàng flex hai cột.
  2. Bỏ hẳn `<span>` phụ chú và luôn cả lớp bọc `.product-panel-title`: hàng đầu `.product-panel` giờ là `<b>{n} sản phẩm</b>` + liên kết `COPY-48`, hai phần tử trực tiếp của `.product-panel-heading`.
  3. Dọn CSS chỉ phục vụ hai chuỗi đó: `.section-heading` mất `display: flex` cùng `align-items/justify-content/gap`, còn lại mỗi `margin-bottom`; xoá hai luật `.section-heading p:not(.eyebrow)` (khối chính và ≤ 800px), hai luật `.product-panel-title` (khối chính và ≤ 800px), và luật `.section-heading { align-items: center; }` ở ≤ 410px.
  4. Hàng đầu `.product-panel` giữ `flex-wrap: nowrap` ở mọi bề rộng như `DEC-054` đã chốt; bỏ ghi chú "xuống dòng riêng khi hẹp" khỏi `CMP-08`.
- **Lý do:** Hai dòng chữ đó không thêm thông tin nào mà vẫn chiếm hai tầng chữ phụ trong khối ngắn nhất của Trang Chủ, làm khối Sản phẩm nặng hơn phần sa bàn phía trên. Bỏ đi thì tiêu đề đứng một mình, hàng đầu panel còn đúng hai thứ cần bấm/đọc (số lượng, lối mở picker), và trên màn 420px tiết kiệm được 20px chiều cao.
- **Hệ quả:** `src/app/page.tsx:544` gọn lại một dòng (mất `<p>` phụ đề, mất `.product-panel-title`); `src/app/globals.css` mất sáu luật như mục 3. `spec/03-ui-contract.md`: `CMP-08` viết lại mục "Bố cục" (thêm `DEC-057`, khối `Sản phẩm` chỉ còn `COPY-46` + panel viền), mục "States" (câu đếm sản phẩm là chữ đậm đầu hàng, không còn nhãn phụ, không còn xuống dòng), `Refs` thêm `DEC-057`; bảng COPY đánh dấu `COPY-47` và `COPY-50` là *không còn dùng*. **Không** thêm chuỗi UI mới, **không** xoá hay đánh số lại ID: hai dòng vẫn nằm trong bảng và `src/lib/copy.ts` không đổi (khoá chết, dọn ở lần rà COPY sau). Chuỗi đếm sản phẩm trong code vẫn là chuỗi cứng — nợ cũ, ngoài phạm vi DEC này. Checklist, Thư viện, Cài đặt không bị đụng.
- **Supersedes:** một phần `DEC-054` — mục 1 (khối `Sản phẩm` có `COPY-47`) và phần `.product-panel-title` trong "Hệ quả". Các mục còn lại của `DEC-054` giữ nguyên hiệu lực.
- **Ảnh hưởng dữ liệu:** không — không bảng, không cột, không migration, không RLS.
- **Mức rủi ro:** Nhỏ theo `09-process.md` §2 (chỉ bỏ hai chuỗi trình bày + CSS đi kèm, không đổi hành vi đã chốt); luồng `G1, G5, G6`.
- **decided_by:** AI-delegated (PO Yano yêu cầu ngày 2026-11-29).
- **Kiểm chứng:** dán ở G5 — `npx tsc --noEmit`, `npm run lint`, `node scripts/spec-lint.mjs`, `npm run build` hai lượt, kèm số đo trên app ở 1440×900 và 420×671.
