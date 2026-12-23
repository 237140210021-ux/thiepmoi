<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Ngày Ra Sân - Lễ Tốt Nghiệp - Anh Khoa 12A1</title>
  <link href="https://fonts.googleapis.com/css2?family=Anton&family=Dancing+Script:wght@700&family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
  <style>
    :root {
      --gold: #f5c518;
      --green: #166534;
      --green-light: #22c55e;
      --navy: #0a1128;
      --text-dark: #0f172a;
      --text-light: #f8fafc;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }

    body {
      font-family: 'Inter', sans-serif;
      color: var(--text-light);
      min-height: 100vh;
      overflow: hidden;
      /* THAY LINK ẢNH EM TRAI BẠN VÀO ĐÂY (VD: url('./anh-em-trai.jpg')) */
      background:
        linear-gradient(135deg, rgba(6, 78, 59, 0.78), rgba(10, 17, 40, 0.85)),
        url('https://images.unsplash.com/photo-1522778119026-d647f0596c20?auto=format&fit=crop&w=1920&q=80') center/cover no-repeat fixed;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    /* === MÀN 1: THIỆP MỜI VIP (TÔNG TRẮNG - XANH LÁ) === */
    .ticket-view {
      width: min(92vw, 720px);
      background: linear-gradient(145deg, #ffffff 0%, #f0fdf4 65%, #dcfce7 100%);
      color: var(--text-dark);
      border: 3px solid var(--green);
      border-radius: 24px;
      padding: 36px 28px;
      box-shadow: 0 25px 65px rgba(0, 0, 0, 0.55);
      text-align: center;
      position: relative;
      z-index: 20;
      transition: opacity 0.65s ease, transform 0.65s cubic-bezier(0.22, 1, 0.36, 1);
    }

    .ticket-view.hide {
      opacity: 0;
      transform: scale(0.88) translateY(-24px);
      pointer-events: none;
    }

    .badge-cr7 {
      display: inline-block;
      background: linear-gradient(90deg, #166534, #15803d);
      color: #ffffff;
      font-weight: 800;
      font-size: 0.74rem;
      letter-spacing: 2px;
      padding: 6px 16px;
      border-radius: 999px;
      text-transform: uppercase;
      margin-bottom: 14px;
    }

    .ticket-view h1 {
      font-family: 'Anton', sans-serif;
      font-size: clamp(2rem, 5.5vw, 3.2rem);
      letter-spacing: 2px;
      text-transform: uppercase;
      margin-bottom: 8px;
      line-height: 1.1;
      color: #064e3b;
    }

    .ticket-view h1 span { color: var(--green-light); }

    .guest-invite {
      font-size: 1.05rem;
      color: #334155;
      margin-bottom: 20px;
      font-weight: 500;
    }

    .guest-invite strong {
      font-family: 'Dancing Script', cursive;
      font-size: 2.1rem;
      color: #166534;
      margin-left: 6px;
    }

    .ticket-meta {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 14px;
      background: rgba(22, 101, 52, 0.08);
      border: 1px solid rgba(22, 101, 52, 0.2);
      border-radius: 16px;
      padding: 16px 20px;
      margin-bottom: 26px;
      text-align: left;
      font-size: 0.92rem;
      color: #1e293b;
    }

    .ticket-meta div strong {
      display: block;
      font-size: 0.72rem;
      color: #166534;
      text-transform: uppercase;
      letter-spacing: 1px;
      margin-bottom: 3px;
    }

    .enter-btn {
      background: linear-gradient(135deg, #16a34a, #166534);
      color: #ffffff;
      font-weight: 800;
      font-size: 0.95rem;
      padding: 14px 32px;
      border-radius: 999px;
      border: none;
      cursor: pointer;
      letter-spacing: 0.5px;
      box-shadow: 0 10px 25px rgba(22, 101, 52, 0.35);
      transition: transform 0.2s ease, box-shadow 0.2s ease;
    }

    .enter-btn:hover {
      transform: scale(1.05);
      box-shadow: 0 12px 32px rgba(22, 101, 52, 0.5);
    }

    /* === MÀN 2: QUẢ BÓNG VÀNG Ở GIỮA + LỜI CHÚC TRÔI LÊN XUỐNG === */
    .wish-stage {
      position: fixed;
      inset: 0;
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.8s ease;
      display: flex;
      align-items: center;
      justify-content: center;
      overflow: hidden;
      z-index: 10;
    }

    .wish-stage.show {
      opacity: 1;
      pointer-events: auto;
    }

    .floating-layer {
      position: absolute;
      inset: 0;
      pointer-events: none;
      overflow: hidden;
      z-index: 2;
    }

    .wish-bubble {
      position: absolute;
      max-width: 240px;
      padding: 12px 16px;
      border-radius: 16px;
      background: rgba(15, 23, 42, 0.86);
      border: 1px solid rgba(245, 197, 24, 0.5);
      backdrop-filter: blur(8px);
      box-shadow: 0 12px 28px rgba(0, 0, 0, 0.5);
      pointer-events: auto;
      cursor: pointer;
      transition: transform 0.25s ease, border-color 0.25s ease;
      will-change: transform;
    }

    .wish-bubble:hover {
      animation-play-state: paused !important;
      transform: scale(1.08) !important;
      border-color: var(--gold);
      z-index: 30;
    }

    .wish-bubble-text {
      font-size: 0.86rem;
      line-height: 1.4;
      color: #f1f5f9;
      margin-bottom: 6px;
      display: -webkit-box;
      -webkit-line-clamp: 3;
      -webkit-box-orient: vertical;
      overflow: hidden;
    }

    .wish-bubble-sign {
      font-family: 'Dancing Script', cursive;
      font-size: 1.25rem;
      color: var(--gold);
      text-align: right;
    }

    @keyframes floatUp {
      0%   { transform: translateY(112vh); opacity: 0; }
      10%  { opacity: 1; }
      90%  { opacity: 1; }
      100% { transform: translateY(-25vh); opacity: 0; }
    }

    @keyframes floatDown {
      0%   { transform: translateY(-25vh); opacity: 0; }
      10%  { opacity: 1; }
      90%  { opacity: 1; }
      100% { transform: translateY(112vh); opacity: 0; }
    }

    /* QUẢ BÓNG VÀNG TRẮNG ÁNH KIM (BALLON D'OR) */
    .center-ball {
      position: relative;
      width: min(62vw, 310px);
      height: min(62vw, 310px);
      border-radius: 50%;
      z-index: 5;
      background:
        radial-gradient(circle at 30% 25%, #ffffff 0%, #fef9c3 28%, #facc15 58%, #ca8a04 82%, #713f12 100%);
      box-shadow:
        0 0 75px rgba(250, 204, 21, 0.5),
        0 30px 70px rgba(0, 0, 0, 0.75),
        inset -22px -28px 50px rgba(113, 63, 18, 0.55);
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      text-align: center;
      padding: 24px;
      border: 3px solid rgba(254, 240, 138, 0.9);
      animation: ballBreath 4s ease-in-out infinite;
    }

    @keyframes ballBreath {
      0%, 100% { transform: scale(1) rotate(0deg); }
      50% { transform: scale(1.04) rotate(2deg); }
    }

    .center-ball-num {
      font-family: 'Anton', sans-serif;
      font-size: clamp(3.5rem, 11vw, 5.2rem);
      color: #422006;
      line-height: 0.95;
      text-shadow: 0 2px 12px rgba(255, 255, 255, 0.8);
    }

    .center-ball-name {
      font-family: 'Anton', sans-serif;
      font-size: 1.25rem;
      letter-spacing: 1.5px;
      color: #422006;
      text-transform: uppercase;
      margin-top: 4px;
    }

    .center-ball-sub {
      font-family: 'Dancing Script', cursive;
      font-size: 1.35rem;
      color: #713f12;
      margin-top: 2px;
    }

    /* Thanh nút gọn gàng phía dưới */
    .bottom-dock {
      position: fixed;
      bottom: 22px;
      left: 50%;
      transform: translateX(-50%);
      display: flex;
      gap: 10px;
      flex-wrap: nowrap;
      z-index: 25;
      max-width: 96vw;
      overflow-x: auto;
      padding: 6px;
    }

    .dock-btn {
      white-space: nowrap;
      padding: 10px 16px;
      border-radius: 999px;
      border: 1px solid rgba(245, 197, 24, 0.55);
      background: rgba(15, 23, 42, 0.9);
      color: #fff;
      font-weight: 600;
      font-size: 0.84rem;
      cursor: pointer;
      backdrop-filter: blur(8px);
    }

    .dock-btn.primary {
      background: linear-gradient(135deg, var(--gold), #e0a800);
      color: #000;
      border: none;
      font-weight: 800;
    }

    /* MODAL */
    .modal-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(0, 0, 0, 0.8);
      backdrop-filter: blur(6px);
      display: none;
      align-items: center;
      justify-content: center;
      padding: 20px;
      z-index: 100;
    }
    .modal-backdrop.active { display: flex; }

    .modal-box {
      background: #0f172a;
      border: 1.5px solid var(--gold);
      border-radius: 20px;
      max-width: 400px;
      width: 100%;
      padding: 26px;
      text-align: center;
      position: relative;
      color: #fff;
    }

    .modal-close {
      position: absolute;
      top: 12px;
      right: 14px;
      background: transparent;
      border: none;
      color: #94a3b8;
      font-size: 1.5rem;
      cursor: pointer;
    }

    .form-group { text-align: left; margin-bottom: 12px; }
    .form-group label { display: block; font-size: 0.82rem; color: #cbd5e1; margin-bottom: 4px; }
    .form-group input, .form-group textarea {
      width: 100%;
      padding: 10px 12px;
      border-radius: 10px;
      border: 1px solid rgba(255, 255, 255, 0.2);
      background: rgba(255, 255, 255, 0.08);
      color: #fff;
      font-family: inherit;
    }

    .qr-img {
      width: 210px;
      height: 210px;
      background: #fff;
      padding: 10px;
      border-radius: 14px;
      margin: 12px auto;
      display: block;
    }

    @media (max-width: 600px) {
      .ticket-meta { grid-template-columns: 1fr; }
      .wish-bubble { max-width: 185px; padding: 10px 12px; }
    }
  </style>
</head>
<body>

  <!-- FILE NHẠC NỀN -->
  <audio id="bgMusic" loop preload="auto"><source src="./nhac-nen.mp3" type="audio/mpeg"></audio>

  <!-- MÀN 1: THIỆP MỜI VIP (TRẮNG - XANH LÁ) -->
  <section class="ticket-view" id="ticketView">
    <div class="badge-cr7">⚽ ANH KHOA EDITION • CLASS OF 12A1</div>
    <h1>THIỆP MỜI <span>LỄ TỐT NGHIỆP</span></h1>
    <div class="guest-invite">
      Trân trọng kính mời: <strong id="guestNameDisplay">bạn</strong>
    </div>

    <div class="ticket-meta">
      <div><strong>📅 Ngày thi đấu</strong>Thứ 6, 01/01/2027</div>
      <div><strong>⏰ Giờ bóng lăn</strong>09:30 Sáng</div>
      <div><strong>🏟️ Sân vận động</strong>Trường THPT Tạ Uyên</div>
      <div><strong>👕 Dress code</strong>Áo phông trắng / Quần vải tối màu, đi giày, giữ ấm</div>
    </div>

    <button class="enter-btn" onclick="openWishStage()">
      Bước vào đường hầm vinh quang ⚽
    </button>
  </section>

  <!-- MÀN 2: QUẢ BÓNG VÀNG Ở GIỮA & LỜI CHÚC TRÔI LÊN XUỐNG -->
  <section class="wish-stage" id="wishStage">
    <div class="floating-layer" id="floatingLayer"></div>

    <div class="center-ball">
      <div class="center-ball-num">07</div>
      <div class="center-ball-name">Anh Khoa</div>
      <div class="center-ball-sub">Class of 12A1</div>
    </div>

    <div class="bottom-dock">
      <button class="dock-btn primary" onclick="openModal('formModal')">✍️ Gửi lời chúc</button>
      <button class="dock-btn" onclick="openModal('qrModal')">🎁 Quà mừng ở xa</button>
      <button class="dock-btn" onclick="backToTicket()">🎟️ Thiệp mời</button>
      <button class="dock-btn" id="musicBtn" onclick="toggleMusic()">🔇 Nhạc</button>
    </div>
  </section>

  <!-- MODAL XEM CHI TIẾT 1 LỜI CHÚC -->
  <div class="modal-backdrop" id="wishModal" onclick="if(event.target===this) closeModal('wishModal')">
    <div class="modal-box">
      <button class="modal-close" onclick="closeModal('wishModal')">&times;</button>
      <div style="font-size:0.75rem; color:var(--gold); letter-spacing:2px; text-transform:uppercase;">Lưu bút kỷ niệm</div>
      <p id="modalWishText" style="font-size:1.15rem; margin:16px 0; line-height:1.55;"></p>
      <div id="modalWishSign" style="font-family:'Dancing Script',cursive; font-size:2rem; color:var(--gold);"></div>
    </div>
  </div>

  <!-- MODAL FORM GỬI LỜI CHÚC -->
  <div class="modal-backdrop" id="formModal" onclick="if(event.target===this) closeModal('formModal')">
    <div class="modal-box">
      <button class="modal-close" onclick="closeModal('formModal')">&times;</button>
      <h3 style="font-family:'Anton',sans-serif; color:var(--gold); font-size:1.5rem; margin-bottom:14px;">✍️ ĐỂ LẠI LỜI NHẮN</h3>
      <form id="wishForm">
        <div class="form-group">
          <label for="senderName">Tên / Chữ ký của bạn</label>
          <input type="text" id="senderName" placeholder="VD: Anh Hai, Hội đá bóng..." required maxlength="30">
        </div>
        <div class="form-group">
          <label for="wishText">Lời chúc tốt nghiệp</label>
          <textarea id="wishText" rows="3" placeholder="Chúc mừng tốt nghiệp! SIUUU!" required maxlength="180"></textarea>
        </div>
        <button type="submit" class="dock-btn primary" style="width:100%; padding:12px;">⚽ Thả lời chúc lên sân</button>
      </form>
    </div>
  </div>

  <!-- MODAL QR CHUYỂN KHOẢN -->
  <div class="modal-backdrop" id="qrModal" onclick="if(event.target===this) closeModal('qrModal')">
    <div class="modal-box">
      <button class="modal-close" onclick="closeModal('qrModal')">&times;</button>
      <h3 style="font-family:'Anton',sans-serif; color:var(--gold); font-size:1.4rem;">GỬI QUÀ TỪ XA</h3>
      <img class="qr-img" src="https://api.qrserver.com/v1/create-qr-code/?size=240x240&data=ChucMungTotNghiep_AnhKhoa" alt="QR chuyển khoản">
      <div style="font-size:0.88rem; line-height:1.6; margin-bottom:12px;">
        <strong>Ngân hàng:</strong> MB Bank<br>
        <strong>STK:</strong> <span id="stkNumber">0123456789</span><br>
        <strong>Chủ TK:</strong> ANH KHOA
      </div>
      <button class="dock-btn primary" style="width:100%;" onclick="copyStk()">Copy số tài khoản</button>
      <div id="copyToast" style="color:#4ade80; font-size:0.82rem; margin-top:6px;"></div>
    </div>
  </div>

  <script>
    const params = new URLSearchParams(window.location.search);
    const guest = params.get('khach');
    if (guest) {
      document.getElementById('guestNameDisplay').textContent = guest;
      document.getElementById('senderName').value = guest;
    }

    const ticketView = document.getElementById('ticketView');
    const wishStage = document.getElementById('wishStage');
    const floatingLayer = document.getElementById('floatingLayer');
    const bgMusic = document.getElementById('bgMusic');
    const musicBtn = document.getElementById('musicBtn');
    let isPlaying = false;

    function openWishStage() {
      ticketView.classList.add('hide');
      wishStage.classList.add('show');
      if (!isPlaying) {
        bgMusic.volume = 0.45;
        bgMusic.play().then(() => {
          isPlaying = true;
          musicBtn.textContent = '🔊 Nhạc';
        }).catch(() => {});
      }
      renderFloatingWishes();
    }

    function backToTicket() {
      wishStage.classList.remove('show');
      ticketView.classList.remove('hide');
    }

    function toggleMusic() {
      if (isPlaying) {
        bgMusic.pause();
        musicBtn.textContent = '🔇 Nhạc';
      } else {
        bgMusic.play().catch(() => {});
        musicBtn.textContent = '🔊 Nhạc';
      }
      isPlaying = !isPlaying;
    }

    const defaultWishes = [
      { name: "Gia đình", text: "Chúc con trai tốt nghiệp rực rỡ, vững bước trên chặng đường mới!" },
      { name: "Đội bóng 12A1", text: "Chúc mừng tiền đạo số 7 ra trường! Cuối tuần ra sân khao anh em nhé!" },
      { name: "Minh Anh", text: "Ra trường thành công rực rỡ, đá giải nào vô địch giải đó nha!" },
      { name: "Anh Hai", text: "Tự hào về em! Cứ tự tin như CR7 trước chấm phạt đền." },
      { name: "Nam Phong", text: "Một chương mới rực rỡ chính thức bắt đầu. SIUUU!" },
      { name: "Chị Trang", text: "Chúc em luôn giữ lửa đam mê và gặt hái thật nhiều thành công nhé!" }
    ];

    let wishes = JSON.parse(localStorage.getItem('grad_ball_wishes')) || defaultWishes;

    function renderFloatingWishes() {
      floatingLayer.innerHTML = '';
      const lanes = [4, 14, 68, 78, 8, 72];

      wishes.forEach((item, index) => {
        const bubble = document.createElement('div');
        bubble.className = 'wish-bubble';

        const leftPercent = lanes[index % lanes.length] + (index % 2 === 0 ? 0 : 2);
        const duration = 14 + (index % 4) * 3.5;
        const delay = -(index * 2.8);
        const direction = index % 2 === 0 ? 'floatUp' : 'floatDown';

        bubble.style.left = `${leftPercent}%`;
        bubble.style.animation = `${direction} ${duration}s linear ${delay}s infinite`;

        bubble.innerHTML = `
          <div class="wish-bubble-text">"${escapeHtml(item.text)}"</div>
          <div class="wish-bubble-sign">~ ${escapeHtml(item.name)}</div>
        `;
        bubble.onclick = () => {
          document.getElementById('modalWishText').textContent = `"${item.text}"`;
          document.getElementById('modalWishSign').textContent = `~ ${item.name}`;
          openModal('wishModal');
        };
        floatingLayer.appendChild(bubble);
      });
    }

    document.getElementById('wishForm').addEventListener('submit', e => {
      e.preventDefault();
      const name = document.getElementById('senderName').value.trim();
      const text = document.getElementById('wishText').value.trim();
      if (!name || !text) return;
      wishes.push({ name, text });
      localStorage.setItem('grad_ball_wishes', JSON.stringify(wishes));
      document.getElementById('senderName').value = '';
      document.getElementById('wishText').value = '';
      closeModal('formModal');
      renderFloatingWishes();
    });

    function openModal(id) { document.getElementById(id).classList.add('active'); }
    function closeModal(id) { document.getElementById(id).classList.remove('active'); }
    function copyStk() {
      navigator.clipboard.writeText(document.getElementById('stkNumber').textContent.trim()).then(() => {
        document.getElementById('copyToast').textContent = '✅ Đã copy số tài khoản!';
      });
    }
    function escapeHtml(s) {
      return s.replace(/[&<>"']/g, m => ({ '&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;' })[m]);
    }
  </script>
</body>
</html>
