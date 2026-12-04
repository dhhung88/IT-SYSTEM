<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Voice & Kaizen Program — Gửi ý kiến & Tra cứu</title>
  <link href="https://cdn.jsdelivr.net/npm/tailwindcss@2.2.19/dist/tailwind.min.css" rel="stylesheet">
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Noto+Sans+JP:wght@400;500;700&display=swap" rel="stylesheet">
  <style>
    body { font-family: 'Inter', 'Noto Sans JP', sans-serif; background-color: #f8fafc; }
    .bg-slate-50 { background-color: #f8fafc; }
    .bg-slate-100 { background-color: #f1f5f9; }
    .bg-slate-900 { background-color: #0f172a; }
    .text-slate-400 { color: #94a3b8; }
    .text-slate-500 { color: #64748b; }
    .text-slate-600 { color: #475569; }
    .text-slate-700 { color: #334155; }
    .text-slate-800 { color: #1e293b; }
    .text-slate-900 { color: #0f172a; }
    .border-slate-200 { border-color: #e2e8f0; }
    .border-slate-300 { border-color: #cbd5e1; }
    .bg-emerald-50 { background-color: #ecfdf5; }
    .bg-emerald-600 { background-color: #059669; }
    .text-emerald-700 { color: #047857; }
    .text-emerald-800 { color: #065f46; }
    .border-emerald-200 { border-color: #a7f3d0; }
    .border-emerald-300 { border-color: #6ee7b7; }
    .bg-amber-50 { background-color: #fffbeb; }
    .text-amber-800 { color: #92400e; }
    .border-amber-200 { border-color: #fde68a; }
  </style>
</head>
<body class="text-slate-800 antialiased">

  <header class="bg-white border-b border-slate-200 sticky top-0 z-30">
    <div class="max-w-4xl mx-auto px-4 py-3.5 flex flex-wrap items-center justify-between gap-3">
      <div class="flex items-center gap-3">
        <div class="w-9 h-9 rounded-lg bg-blue-600 text-white flex items-center justify-center font-bold text-lg shadow-sm">
          VK
        </div>
        <div>
          <h1 class="font-bold text-slate-900 text-base sm:text-lg leading-tight">
            Voice & Kaizen Program
          </h1>
          <p class="text-xs text-slate-500">Kênh đóng góp ý kiến & cải tiến ẩn danh | 匿名意見・改善提案</p>
        </div>
      </div>

      <nav class="flex bg-slate-100 p-1 rounded-lg text-xs sm:text-sm font-medium">
        <button type="button" id="tab-submit"
          class="px-3 py-1.5 rounded-md bg-white text-blue-600 shadow-sm transition cursor-pointer">
          1. Gửi ý kiến / 投稿
        </button>
        <button type="button" id="tab-track"
          class="px-3 py-1.5 rounded-md text-slate-600 hover:text-slate-900 transition cursor-pointer">
          2. Tra cứu & Phản hồi / 照会
        </button>
      </nav>
    </div>
  </header>

  <main class="max-w-4xl mx-auto px-4 py-6">

    <!-- TAB 1: GỬI Ý KIẾN -->
    <section id="view-submit" class="max-w-2xl mx-auto">
      <div class="bg-white border border-slate-200 rounded-xl shadow-sm p-6">
        <div class="mb-5">
          <h2 class="text-lg font-bold text-slate-900">Gửi Ý kiến / Đề xuất Kaizen Ẩn danh</h2>
          <p class="text-xs text-slate-500 mt-1">
            Danh tính của bạn được bảo mật hoàn toàn. Hệ thống sẽ cấp <b>Mã Ticket + Mã PIN</b> để bạn theo dõi phản hồi hai chiều.
          </p>
        </div>

        <div class="bg-amber-50 border border-amber-200 rounded-lg p-3 mb-5 text-xs text-amber-800">
          <b>Lưu ý bảo mật (匿名保護の注意):</b> Không ghi tên, mã nhân viên, ca làm việc quá đặc thù hoặc thông tin cá nhân vào nội dung nếu muốn giữ ẩn danh tuyệt đối.
        </div>

        <div id="submitError" class="hidden mb-4 text-xs text-red-700 bg-red-50 border border-red-200 rounded-lg p-3"></div>

        <form id="kaizenForm" class="space-y-4">
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
            <div>
              <label class="block text-xs font-semibold text-slate-700 mb-1">Phân loại nội dung / カテゴリ *</label>
              <select id="category" required
                class="w-full border border-slate-300 rounded-lg px-3 py-2 text-sm bg-white focus:outline-none focus:ring-2 focus:ring-blue-500">
                <option value="Quy trình vận hành">Quy trình vận hành / 業務プロセス</option>
                <option value="Cửa hàng & Thiết bị">Cửa hàng & Thiết bị / 店舗・設備</option>
                <option value="Môi trường làm việc">Môi trường làm việc / 職場環境</option>
                <option value="Chính sách nhân sự">Chính sách nhân sự / 人事制度</option>
                <option value="Đề xuất Kaizen khác">Đề xuất Kaizen khác / その他改善提案</option>
              </select>
            </div>

            <div>
              <label class="block text-xs font-semibold text-slate-700 mb-1">Phạm vi áp dụng / 対象範囲</label>
              <select id="scope"
                class="w-full border border-slate-300 rounded-lg px-3 py-2 text-sm bg-white focus:outline-none focus:ring-2 focus:ring-blue-500">
                <option value="Toàn công ty">Toàn công ty / 全社共通</option>
                <option value="Khối Cửa hàng">Khối Cửa hàng / 店舗部門</option>
                <option value="Khối Văn phòng">Khối Văn phòng / 本社・オフィス</option>
              </select>
            </div>
          </div>

          <div>
            <label class="block text-xs font-semibold text-slate-700 mb-1">Tiêu đề ngắn gọn / 件名 *</label>
            <input type="text" id="title" required maxlength="120"
              placeholder="Ví dụ: Đề xuất rút ngắn thao tác kiểm kê cuối ca..."
              class="w-full border border-slate-300 rounded-lg px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-blue-500" />
          </div>

          <div>
            <label class="block text-xs font-semibold text-slate-700 mb-1">Nội dung chi tiết & Đề xuất giải pháp / 詳細内容 *</label>
            <textarea id="content" rows="5" required
              placeholder="Mô tả thực trạng hiện tại và đề xuất cải tiến của bạn..."
              class="w-full border border-slate-300 rounded-lg px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-blue-500"></textarea>
          </div>

          <button type="submit" id="btnSubmit"
            class="w-full bg-blue-600 hover:bg-blue-700 text-white font-semibold py-2.5 px-4 rounded-lg text-sm transition shadow-sm cursor-pointer">
            Gửi ý kiến ẩn danh / 匿名で送信する
          </button>
        </form>

        <div id="ticketCreatedBox" class="hidden mt-6 bg-emerald-50 border border-emerald-300 rounded-xl p-5">
          <div class="flex items-center gap-2 text-emerald-800 font-bold text-sm mb-2">
            <span>Đã gửi ý kiến thành công. Hãy lưu lại mã dưới đây:</span>
          </div>
          <p class="text-xs text-emerald-700 mb-3">
            Vì hệ thống không lưu danh tính của bạn, đây là <b>chìa khóa duy nhất</b> để xem phản hồi và trao đổi thêm.
          </p>
          <div class="grid grid-cols-2 gap-3 bg-white border border-emerald-200 rounded-lg p-3 text-center">
            <div>
              <span class="block text-[11px] text-slate-500 uppercase">Mã Ticket / チケットID</span>
              <span id="createdTicketId" class="font-mono font-bold text-base text-slate-900 select-all">---</span>
            </div>
            <div>
              <span class="block text-[11px] text-slate-500 uppercase">Mã PIN bí mật / 暗証番号</span>
              <span id="createdPin" class="font-mono font-bold text-base text-blue-600 select-all">---</span>
            </div>
          </div>
          <div class="mt-3 flex flex-wrap gap-2">
            <button type="button" id="btnCopyCredentials"
              class="flex-1 bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-semibold py-2 px-3 rounded-lg transition cursor-pointer">
              Copy Mã Ticket & PIN
            </button>
            <button type="button" id="btnDownloadTxt"
              class="bg-white border border-emerald-300 hover:bg-emerald-100 text-emerald-800 text-xs font-semibold py-2 px-3 rounded-lg transition cursor-pointer">
              Tải file .txt
            </button>
            <button type="button" id="btnResetForm"
              class="bg-white border border-slate-300 hover:bg-slate-50 text-slate-700 text-xs font-semibold py-2 px-3 rounded-lg transition cursor-pointer">
              Gửi ý kiến khác
            </button>
          </div>
        </div>
      </div>
    </section>

    <!-- TAB 2: TRA CỨU & PHẢN HỒI HAI CHIỀU -->
    <section id="view-track" class="hidden max-w-2xl mx-auto">
      <div class="bg-white border border-slate-200 rounded-xl shadow-sm p-6">
        <h2 class="text-lg font-bold text-slate-900">Tra cứu & Trao đổi Hai chiều Ẩn danh</h2>
        <p class="text-xs text-slate-500 mt-1 mb-4">
          Nhập <b>Mã Ticket</b> và <b>Mã PIN</b> bạn đã nhận khi gửi ý kiến để kiểm tra trạng thái và nhắn tin với ban phụ trách.
        </p>

        <form id="lookupForm" class="grid grid-cols-1 sm:grid-cols-3 gap-3 mb-4">
          <input type="text" id="lookupTicketId" required placeholder="Mã Ticket (VD: KZ-2026-1234)"
            class="border border-slate-300 rounded-lg px-3 py-2 text-sm font-mono uppercase focus:outline-none focus:ring-2 focus:ring-blue-500" />
          <input type="password" id="lookupPin" required placeholder="Mã PIN (6 ký tự)"
            class="border border-slate-300 rounded-lg px-3 py-2 text-sm font-mono focus:outline-none focus:ring-2 focus:ring-blue-500" />
          <button type="submit" id="btnLookup"
            class="bg-slate-900 hover:bg-slate-800 text-white font-semibold py-2 px-4 rounded-lg text-sm transition cursor-pointer">
            Mở hộp thư / 照会する
          </button>
        </form>

        <div id="lookupError" class="hidden text-xs text-red-600 bg-red-50 border border-red-200 rounded-lg p-3 mb-4"></div>

        <div id="threadContainer" class="hidden border-t border-slate-200 pt-5 mt-4">
          <div class="flex flex-wrap items-center justify-between gap-2 mb-3">
            <div>
              <span id="threadCategory" class="text-xs font-medium bg-blue-50 text-blue-700 px-2.5 py-0.5 rounded-full"></span>
              <h3 id="threadTitle" class="font-bold text-slate-900 text-base mt-1"></h3>
            </div>
            <span id="threadStatus" class="text-xs font-semibold px-3 py-1 rounded-full bg-slate-100 text-slate-700"></span>
          </div>

          <div class="bg-slate-50 border border-slate-200 rounded-lg p-3.5 text-sm text-slate-700 whitespace-pre-line mb-4" id="threadOriginalContent"></div>

          <h4 class="text-xs font-bold uppercase text-slate-500 mb-2">Lịch sử phản hồi hai chiều / やり取り履歴</h4>
          <div id="employeeChatList" class="space-y-3 max-h-80 overflow-y-auto mb-3 p-1"></div>

          <!-- Xem trước file đính kèm trước khi gửi -->
          <div id="employeeAttachPreview" class="hidden mb-2 flex items-center justify-between gap-2 bg-slate-50 border border-slate-200 rounded-lg px-3 py-2 text-xs">
            <div class="flex items-center gap-2 min-w-0">
              <img id="employeeAttachThumb" alt="preview" class="hidden w-14 h-14 object-cover rounded border border-slate-200 cursor-pointer" />
              <span id="employeeAttachName" class="text-slate-700 font-medium truncate"></span>
            </div>
            <button type="button" id="btnRemoveEmployeeAttach" class="text-red-600 hover:text-red-800 font-bold px-1.5 cursor-pointer" title="Xóa tệp">
              ✕
            </button>
          </div>

          <form id="employeeReplyForm" class="flex items-center gap-2">
            <input type="file" id="employeeFileInput" class="hidden" accept="image/*,.pdf,.doc,.docx,.xls,.xlsx,.txt" />
            <button type="button" id="btnAttachEmployeeFile" title="Đính kèm tệp / 添付"
              class="border border-slate-300 hover:bg-slate-50 text-slate-700 p-2 rounded-lg transition cursor-pointer flex items-center justify-center flex-shrink-0">
              <svg xmlns="http://www.w3.org/2000/svg" class="w-5 h-5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                <path stroke-linecap="round" stroke-linejoin="round" d="M15.172 7l-6.586 6.586a2 2 0 102.828 2.828l6.414-6.586a4 4 0 00-5.656-5.656l-6.415 6.585a6 0 018.486 8.486L20.5 13" />
              </svg>
            </button>
            <input type="text" id="employeeReplyInput" placeholder="Nhập nội dung phản hồi thêm (vẫn ẩn danh)..."
              class="flex-1 border border-slate-300 rounded-lg px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-blue-500" />
            <button type="submit" id="btnSendReply"
              class="bg-blue-600 hover:bg-blue-700 text-white font-semibold px-4 py-2 rounded-lg text-sm transition cursor-pointer flex-shrink-0">
              Gửi
            </button>
          </form>
        </div>
      </div>
    </section>

  </main>

  <!-- Modal phóng to ảnh đính kèm -->
  <div id="imageZoomModal" class="hidden fixed inset-0 z-50 bg-black bg-opacity-75 flex items-center justify-center p-4">
    <div class="relative max-w-3xl max-h-full bg-white rounded-xl p-2 shadow-xl">
      <button type="button" id="btnCloseZoomModal"
        class="absolute -top-3 -right-3 w-8 h-8 rounded-full bg-slate-900 text-white text-sm font-bold flex items-center justify-center cursor-pointer">
        ✕
      </button>
      <img id="zoomedImageEl" src="" alt="zoom" class="max-h-80 sm:max-h-96 object-contain rounded-lg mx-auto" />
    </div>
  </div>

  <script>
    (function () {
      var PROJECT_ID = "attenzvn";
      var COLLECTION_PATH = "https://firestore.googleapis.com/v1/projects/" + PROJECT_ID + "/databases/(default)/documents/kaizen_tickets";

      var activeEmployeeTicketId = null;
      var pollTimer = null;
      var pendingEmployeeAttachment = null;

      function openZoomModal(src) {
        if (!src) return;
        document.getElementById("zoomedImageEl").src = src;
        document.getElementById("imageZoomModal").classList.remove("hidden");
      }

      function bindZoomModal() {
        var modal = document.getElementById("imageZoomModal");
        var btnClose = document.getElementById("btnCloseZoomModal");
        if (btnClose) {
          btnClose.addEventListener("click", function () {
            modal.classList.add("hidden");
          });
        }
        if (modal) {
          modal.addEventListener("click", function (e) {
            if (e.target === modal) modal.classList.add("hidden");
          });
        }
      }

      function bindTabs() {
        var btnSubmitTab = document.getElementById("tab-submit");
        var btnTrackTab = document.getElementById("tab-track");
        var viewSubmit = document.getElementById("view-submit");
        var viewTrack = document.getElementById("view-track");

        if (btnSubmitTab && btnTrackTab && viewSubmit && viewTrack) {
          btnSubmitTab.addEventListener("click", function () {
            viewSubmit.classList.remove("hidden");
            viewTrack.classList.add("hidden");
            btnSubmitTab.className = "px-3 py-1.5 rounded-md bg-white text-blue-600 shadow-sm transition cursor-pointer";
            btnTrackTab.className = "px-3 py-1.5 rounded-md text-slate-600 hover:text-slate-900 transition cursor-pointer";
          });

          btnTrackTab.addEventListener("click", function () {
            viewTrack.classList.remove("hidden");
            viewSubmit.classList.add("hidden");
            btnTrackTab.className = "px-3 py-1.5 rounded-md bg-white text-blue-600 shadow-sm transition cursor-pointer";
            btnSubmitTab.className = "px-3 py-1.5 rounded-md text-slate-600 hover:text-slate-900 transition cursor-pointer";
          });
        }
      }

      function generateTicketId() {
        var year = new Date().getFullYear();
        var rand = Math.floor(1000 + Math.random() * 9000);
        return "KZ-" + year + "-" + rand;
      }

      function generatePin(length) {
        var chars = "ABCDEFGHJKLMNPQRSTUVWXYZ23456789";
        var pin = "";
        for (var i = 0; i < length; i++) {
          pin += chars.charAt(Math.floor(Math.random() * chars.length));
        }
        return pin;
      }

      function hashPinFallback(str) {
        var h1 = 0x811c9dc5;
        for (var i = 0; i < str.length; i++) {
          h1 ^= str.charCodeAt(i);
          h1 = Math.imul(h1, 0x01000193);
        }
        return (h1 >>> 0).toString(16).padStart(8, "0");
      }

      function hashPin(ticketId, pin) {
        var raw = ticketId.toUpperCase() + ":" + pin.toUpperCase() + ":KAIZEN_SALT_V1";
        if (window.crypto && window.crypto.subtle && window.TextEncoder) {
          var encoder = new TextEncoder();
          return window.crypto.subtle.digest("SHA-256", encoder.encode(raw)).then(function (buf) {
            return Array.from(new Uint8Array(buf)).map(function (b) {
              return b.toString(16).padStart(2, "0");
            }).join("");
          }).catch(function () {
            return hashPinFallback(raw);
          });
        }
        return Promise.resolve(hashPinFallback(raw));
      }

      function formatStatus(s) {
        var map = { NEW: "Mới tiếp nhận", IN_PROGRESS: "Đang xử lý", ANSWERED: "Đã phản hồi", CLOSED: "Hoàn thành" };
        return map[s] || s || "Mới tiếp nhận";
      }

      function escapeHtml(str) {
        return String(str || "").replace(/[&<>"']/g, function (m) {
          return { "&": "&amp;", "<": "&lt;", ">": "&gt;", '"': "&quot;", "'": "&#39;" }[m];
        });
      }

      function fromFirestoreFields(fields) {
        var out = {};
        if (!fields) return out;
        Object.keys(fields).forEach(function (k) {
          var v = fields[k];
          if ("stringValue" in v) out[k] = v.stringValue;
          else if ("booleanValue" in v) out[k] = v.booleanValue;
          else if ("integerValue" in v) out[k] = Number(v.integerValue);
          else if ("timestampValue" in v) out[k] = v.timestampValue;
        });
        return out;
      }

      function toFirestoreFields(obj) {
        var fields = {};
        Object.keys(obj).forEach(function (k) {
          var val = obj[k];
          if (val === undefined || val === null) return;
          if (typeof val === "boolean") fields[k] = { booleanValue: val };
          else if (typeof val === "number") fields[k] = { integerValue: String(val) };
          else fields[k] = { stringValue: String(val) };
        });
        return { fields: fields };
      }

      function bindFormSubmit() {
        var form = document.getElementById("kaizenForm");
        if (!form) return;

        form.addEventListener("submit", function (e) {
          e.preventDefault();
          var btn = document.getElementById("btnSubmit");
          var errBox = document.getElementById("submitError");
          errBox.classList.add("hidden");
          btn.disabled = true;
          btn.textContent = "Đang tạo phiếu...";

          var ticketId = generateTicketId();
          var pin = generatePin(6);
          var nowIso = new Date().toISOString();

          hashPin(ticketId, pin).then(function (pinHash) {
            var payload = {
              ticketId: ticketId,
              pinHash: pinHash,
              category: document.getElementById("category").value,
              scope: document.getElementById("scope").value,
              title: document.getElementById("title").value.trim(),
              content: document.getElementById("content").value.trim(),
              status: "NEW",
              hasUnreadReply: false,
              createdAt: nowIso,
              updatedAt: nowIso
            };

            var url = COLLECTION_PATH + "?documentId=" + encodeURIComponent(ticketId);
            return fetch(url, {
              method: "POST",
              headers: { "Content-Type": "application/json" },
              body: JSON.stringify(toFirestoreFields(payload))
            }).then(function (res) {
              if (!res.ok) {
                return res.text().then(function (txt) {
                  throw new Error("Firestore (" + res.status + "): " + txt);
                });
              }
              return res.json();
            });
          }).then(function () {
            document.getElementById("createdTicketId").textContent = ticketId;
            document.getElementById("createdPin").textContent = pin;
            form.classList.add("hidden");
            document.getElementById("ticketCreatedBox").classList.remove("hidden");
          }).catch(function (err) {
            errBox.textContent = "Không tạo được phiếu: " + (err && err.message ? err.message : String(err));
            errBox.classList.remove("hidden");
          }).finally(function () {
            btn.disabled = false;
            btn.textContent = "Gửi ý kiến ẩn danh / 匿名で送信する";
          });
        });
      }

      function clearEmployeeAttachment() {
        pendingEmployeeAttachment = null;
        var fileInput = document.getElementById("employeeFileInput");
        var previewBox = document.getElementById("employeeAttachPreview");
        var thumb = document.getElementById("employeeAttachThumb");
        var nameEl = document.getElementById("employeeAttachName");
        if (fileInput) fileInput.value = "";
        if (thumb) { thumb.src = ""; thumb.classList.add("hidden"); }
        if (nameEl) nameEl.textContent = "";
        if (previewBox) previewBox.classList.add("hidden");
      }

      function bindEmployeeAttachment() {
        var btnAttach = document.getElementById("btnAttachEmployeeFile");
        var fileInput = document.getElementById("employeeFileInput");
        var btnRemove = document.getElementById("btnRemoveEmployeeAttach");
        var thumb = document.getElementById("employeeAttachThumb");

        if (btnAttach && fileInput) {
          btnAttach.addEventListener("click", function () {
            fileInput.click();
          });
        }
        if (btnRemove) {
          btnRemove.addEventListener("click", clearEmployeeAttachment);
        }
        if (thumb) {
          thumb.addEventListener("click", function () {
            if (thumb.src) openZoomModal(thumb.src);
          });
        }
        if (fileInput) {
          fileInput.addEventListener("change", function (e) {
            var file = e.target.files && e.target.files[0];
            if (!file) return;

            if (file.size > 700 * 1024) {
              alert("Vui lòng chọn tệp dưới 700KB để gửi trực tiếp qua tin nhắn.");
              clearEmployeeAttachment();
              return;
            }

            var reader = new FileReader();
            reader.onload = function () {
              var isImage = file.type && file.type.indexOf("image/") === 0;
              pendingEmployeeAttachment = {
                fileName: file.name,
                fileType: file.type || "application/octet-stream",
                fileDataUrl: isImage ? String(reader.result || "") : ""
              };

              var previewBox = document.getElementById("employeeAttachPreview");
              var nameEl = document.getElementById("employeeAttachName");

              nameEl.textContent = file.name + " (" + Math.ceil(file.size / 1024) + " KB)";
              if (isImage && pendingEmployeeAttachment.fileDataUrl) {
                thumb.src = pendingEmployeeAttachment.fileDataUrl;
                thumb.classList.remove("hidden");
              } else {
                thumb.classList.add("hidden");
              }
              previewBox.classList.remove("hidden");
            };
            reader.readAsDataURL(file);
          });
        }
      }

      function renderAttachmentBlock(m, isEmp) {
        if (!m.fileName && !m.fileDataUrl) return "";
        var badgeClass = isEmp ? "bg-white text-slate-700 border border-slate-200" : "bg-blue-700 text-white";
        var html = '<div class="mt-2 space-y-1.5">';
        if (m.fileDataUrl && String(m.fileDataUrl).indexOf("data:image/") === 0) {
          html += '<img src="' + escapeHtml(m.fileDataUrl) + '" alt="attachment" onclick="window.__openKaizenZoom && window.__openKaizenZoom(this.src)" class="w-24 h-24 object-cover rounded-lg border border-slate-200 cursor-pointer" />';
        }
        if (m.fileName) {
          html += '<div class="inline-flex items-center gap-1.5 text-[11px] px-2 py-1 rounded ' + badgeClass + '">📎 ' + escapeHtml(m.fileName) + '</div>';
        }
        html += '</div>';
        return html;
      }

      window.__openKaizenZoom = openZoomModal;

      function renderMessages(msgs) {
        var box = document.getElementById("employeeChatList");
        if (!msgs || msgs.length === 0) {
          box.innerHTML = '<p class="text-xs text-slate-400 italic">Chưa có tin nhắn phản hồi nào.</p>';
          return;
        }
        msgs.sort(function (a, b) {
          return String(a.createdAt || "").localeCompare(String(b.createdAt || ""));
        });
        box.innerHTML = msgs.map(function (m) {
          var isEmp = m.senderRole === "EMPLOYEE";
          return '<div class="flex flex-col ' + (isEmp ? "items-end" : "items-start") + '">' +
            '<span class="text-[10px] text-slate-400 mb-0.5">' + (isEmp ? "Bạn (Ẩn danh)" : "Ban phụ trách Voice & Kaizen") + "</span>" +
            '<div class="max-w-[85%] rounded-xl px-3.5 py-2 text-xs sm:text-sm ' +
            (isEmp ? "bg-slate-100 text-slate-800 border border-slate-200" : "bg-blue-600 text-white") + '">' +
            (m.message ? '<div>' + escapeHtml(m.message) + '</div>' : '') +
            renderAttachmentBlock(m, isEmp) +
            "</div></div>";
        }).join("");
        box.scrollTop = box.scrollHeight;
      }

      function loadMessagesOnce(ticketId) {
        var msgUrl = COLLECTION_PATH + "/" + encodeURIComponent(ticketId) + "/messages";
        return fetch(msgUrl).then(function (res) {
          if (res.status === 403) {
            if (pollTimer) { clearInterval(pollTimer); pollTimer = null; }
            throw new Error("Firestore Rules đang chặn đọc messages (403). Hãy kiểm tra tab Rules của project attenzvn.");
          }
          if (!res.ok) return [];
          return res.json().then(function (data) {
            return (data.documents || []).map(function (d) {
              return fromFirestoreFields(d.fields);
            });
          });
        });
      }

      function refreshThread(ticketId) {
        var docUrl = COLLECTION_PATH + "/" + encodeURIComponent(ticketId);
        fetch(docUrl).then(function (res) {
          return res.ok ? res.json() : null;
        }).then(function (docJson) {
          if (docJson && docJson.fields) {
            var latest = fromFirestoreFields(docJson.fields);
            document.getElementById("threadStatus").textContent = formatStatus(latest.status);
          }
        }).catch(function () {});

        loadMessagesOnce(ticketId).then(renderMessages).catch(function (err) {
          document.getElementById("employeeChatList").innerHTML =
            '<p class="text-xs text-red-600">' + escapeHtml(err.message) + "</p>";
        });
      }

      function bindLookup() {
        var lookupForm = document.getElementById("lookupForm");
        if (!lookupForm) return;

        lookupForm.addEventListener("submit", function (e) {
          e.preventDefault();
          var btn = document.getElementById("btnLookup");
          var ticketId = document.getElementById("lookupTicketId").value.trim().toUpperCase();
          var pin = document.getElementById("lookupPin").value.trim().toUpperCase();
          var errBox = document.getElementById("lookupError");
          errBox.classList.add("hidden");
          btn.disabled = true;
          btn.textContent = "Đang tra cứu...";

          var docUrl = COLLECTION_PATH + "/" + encodeURIComponent(ticketId);
          fetch(docUrl).then(function (res) {
            if (res.status === 404) throw new Error("Không tìm thấy Mã Ticket này.");
            if (!res.ok) throw new Error("Lỗi truy vấn (" + res.status + ").");
            return res.json();
          }).then(function (docJson) {
            var data = fromFirestoreFields(docJson.fields);
            return hashPin(ticketId, pin).then(function (inputHash) {
              if (inputHash !== data.pinHash) throw new Error("Mã PIN không chính xác.");
              return data;
            });
          }).then(function (data) {
            activeEmployeeTicketId = ticketId;
            document.getElementById("threadCategory").textContent = (data.category || "") + " • " + (data.scope || "");
            document.getElementById("threadTitle").textContent = data.title || "";
            document.getElementById("threadOriginalContent").textContent = data.content || "";
            document.getElementById("threadStatus").textContent = formatStatus(data.status);
            document.getElementById("threadContainer").classList.remove("hidden");

            refreshThread(ticketId);
            if (pollTimer) clearInterval(pollTimer);
            pollTimer = setInterval(function () {
              if (!activeEmployeeTicketId) return;
              refreshThread(activeEmployeeTicketId);
            }, 5000);
          }).catch(function (err) {
            document.getElementById("threadContainer").classList.add("hidden");
            errBox.textContent = err && err.message ? err.message : String(err);
            errBox.classList.remove("hidden");
          }).finally(function () {
            btn.disabled = false;
            btn.textContent = "Mở hộp thư / 照会する";
          });
        });

        var replyForm = document.getElementById("employeeReplyForm");
        if (replyForm) {
          replyForm.addEventListener("submit", function (e) {
            e.preventDefault();
            if (!activeEmployeeTicketId) return;
            var input = document.getElementById("employeeReplyInput");
            var btn = document.getElementById("btnSendReply");
            var text = input.value.trim();
            if (!text && !pendingEmployeeAttachment) return;

            btn.disabled = true;
            var msgPayload = {
              senderRole: "EMPLOYEE",
              message: text || (pendingEmployeeAttachment ? "[File đính kèm: " + pendingEmployeeAttachment.fileName + "]" : ""),
              createdAt: new Date().toISOString()
            };
            if (pendingEmployeeAttachment) {
              msgPayload.fileName = pendingEmployeeAttachment.fileName;
              msgPayload.fileType = pendingEmployeeAttachment.fileType;
              if (pendingEmployeeAttachment.fileDataUrl) {
                msgPayload.fileDataUrl = pendingEmployeeAttachment.fileDataUrl;
              }
            }

            var msgUrl = COLLECTION_PATH + "/" + encodeURIComponent(activeEmployeeTicketId) + "/messages";
            fetch(msgUrl, {
              method: "POST",
              headers: { "Content-Type": "application/json" },
              body: JSON.stringify(toFirestoreFields(msgPayload))
            }).then(function (res) {
              if (!res.ok) {
                return res.text().then(function (txt) {
                  throw new Error("Không gửi được tin nhắn (" + res.status + "): " + txt);
                });
              }
              input.value = "";
              clearEmployeeAttachment();
              return refreshThread(activeEmployeeTicketId);
            }).catch(function (err) {
              alert(err.message);
            }).finally(function () {
              btn.disabled = false;
            });
          });
        }
      }

      function bindActions() {
        var btnCopy = document.getElementById("btnCopyCredentials");
        if (btnCopy) {
          btnCopy.addEventListener("click", function () {
            var id = document.getElementById("createdTicketId").textContent;
            var pin = document.getElementById("createdPin").textContent;
            var txt = "Voice & Kaizen - Mã Ticket: " + id + " | Mã PIN: " + pin;
            if (navigator.clipboard && navigator.clipboard.writeText) {
              navigator.clipboard.writeText(txt).catch(function () {});
            }
            alert("Đã copy Mã Ticket & Mã PIN:\n" + txt);
          });
        }

        var btnDl = document.getElementById("btnDownloadTxt");
        if (btnDl) {
          btnDl.addEventListener("click", function () {
            var id = document.getElementById("createdTicketId").textContent;
            var pin = document.getElementById("createdPin").textContent;
            var content = "VOICE & KAIZEN PROGRAM - THÔNG TIN TRA CỨU ẨN DANH\n--------------------------------------------\nMã Ticket: " + id + "\nMã PIN: " + pin + "\n\nVui lòng giữ bí mật mã này để xem phản hồi và trao đổi hai chiều.";
            var blob = new Blob([content], { type: "text/plain;charset=utf-8" });
            var link = document.createElement("a");
            link.href = URL.createObjectURL(blob);
            link.download = id + "_PIN.txt";
            link.click();
          });
        }

        var btnReset = document.getElementById("btnResetForm");
        if (btnReset) {
          btnReset.addEventListener("click", function () {
            document.getElementById("kaizenForm").reset();
            document.getElementById("kaizenForm").classList.remove("hidden");
            document.getElementById("ticketCreatedBox").classList.add("hidden");
            document.getElementById("submitError").classList.add("hidden");
          });
        }
      }

      function initAll() {
        bindTabs();
        bindFormSubmit();
        bindEmployeeAttachment();
        bindLookup();
        bindActions();
        bindZoomModal();
      }

      if (document.readyState === "loading") {
        document.addEventListener("DOMContentLoaded", initAll);
      } else {
        initAll();
      }
    })();
  </script>
</body>
</html>
