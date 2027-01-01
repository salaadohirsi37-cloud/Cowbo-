<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent" />
  <meta name="theme-color" content="#090d16" />
  <title>Aether — Discord Glass Hub</title>
  <style>
    :root {
      --bg-1: #090d16;
      --bg-2: #121c33;
      --glass: rgba(255, 255, 255, 0.08);
      --glass-border: rgba(255, 255, 255, 0.16);
      --text: #f4f7fb;
      --muted: rgba(244, 247, 251, 0.64);
      --pill-active-bg: #f8fbff;
      --pill-active-text: #0f172a;
      --radius: 22px;
      --blur: 24px;
    }
    * { box-sizing: border-box; margin: 0; padding: 0; -webkit-tap-highlight-color: transparent; font-family: -apple-system, BlinkMacSystemFont, "SF Pro Display", "Segoe UI", Roboto, sans-serif; }
    body {
      min-height: 100vh;
      color: var(--text);
      background:
        radial-gradient(circle at 15% 20%, rgba(92, 138, 255, 0.28), transparent 40%),
        radial-gradient(circle at 85% 15%, rgba(168, 198, 255, 0.18), transparent 35%),
        linear-gradient(145deg, var(--bg-1), var(--bg-2));
      background-attachment: fixed;
      overflow-x: hidden;
    }
    .app-shell { max-width: 1220px; margin: 0 auto; padding: 18px; display: grid; grid-template-columns: 260px 1fr; gap: 18px; min-height: 100vh; }
    .glass-panel {
      background: var(--glass);
      backdrop-filter: blur(var(--blur));
      -webkit-backdrop-filter: blur(var(--blur));
      border: 1px solid var(--glass-border);
      border-radius: var(--radius);
      box-shadow: 0 20px 50px rgba(0, 0, 0, 0.28), inset 0 1px 0 rgba(255, 255, 255, 0.16);
    }
    .sidebar { padding: 18px 14px; display: flex; flex-direction: column; justify-content: space-between; height: calc(100vh - 36px); position: sticky; top: 18px; }
    .brand { display: flex; align-items: center; gap: 12px; padding: 6px 8px 16px; }
    .brand-icon { width: 40px; height: 40px; border-radius: 14px; background: rgba(255,255,255,0.14); border: 1px solid rgba(255,255,255,0.24); display: grid; place-items: center; }
    .nav-list { display: flex; flex-direction: column; gap: 6px; }
    .nav-btn { width: 100%; display: flex; align-items: center; gap: 10px; padding: 10px 14px; border-radius: 15px; border: 1px solid transparent; background: transparent; color: var(--muted); font-size: 14px; font-weight: 500; cursor: pointer; transition: all 0.2s ease; text-align: left; }
    .nav-btn:hover { background: rgba(255,255,255,0.08); color: var(--text); }
    .nav-btn.active { background: var(--pill-active-bg); color: var(--pill-active-text); }
    .nav-btn.owner-only { display: none; }
    .nav-btn.owner-only.visible { display: flex; }
    .main { display: flex; flex-direction: column; gap: 16px; }
    .topbar { padding: 18px 22px; display: flex; align-items: center; justify-content: space-between; gap: 12px; flex-wrap: wrap; }
    .section { display: none; flex-direction: column; gap: 14px; }
    .section.active { display: flex; }
    .grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(225px, 1fr)); gap: 14px; }
    .card { padding: 16px; border-radius: 18px; background: var(--glass); backdrop-filter: blur(18px); border: 1px solid var(--glass-border); display: flex; flex-direction: column; gap: 10px; }
    .banner-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(280px, 1fr)); gap: 16px; }
    .banner-card { border-radius: 22px; overflow: hidden; border: 1px solid rgba(255,255,255,0.22); background: rgba(255,255,255,0.06); box-shadow: 0 18px 40px rgba(0,0,0,0.32), 0 0 28px rgba(122,167,255,0.16); }
    .banner-media { width: 100%; height: 150px; object-fit: cover; display: block; }
    .banner-bar { padding: 12px 14px; display: flex; align-items: center; justify-content: space-between; background: rgba(12,18,34,0.6); backdrop-filter: blur(14px); }
    .btn { padding: 9px 14px; border-radius: 12px; border: 1px solid rgba(255,255,255,0.18); background: rgba(255,255,255,0.1); color: var(--text); font-size: 13px; font-weight: 500; cursor: pointer; }
    .btn-primary { background: #f8fbff; color: #0f172a; border: none; font-weight: 600; }
    input, select, textarea { width: 100%; padding: 10px 12px; border-radius: 12px; border: 1px solid rgba(255,255,255,0.16); background: rgba(0,0,0,0.26); color: var(--text); font-size: 13px; outline: none; }
    .chat-box { height: 320px; overflow-y: auto; display: flex; flex-direction: column; gap: 8px; padding: 12px; border-radius: 16px; background: rgba(0,0,0,0.22); }
    .msg { padding: 10px 12px; border-radius: 14px; background: rgba(255,255,255,0.09); border: 1px solid rgba(255,255,255,0.12); max-width: 82%; }
    .msg.me { align-self: flex-end; background: rgba(122,167,255,0.24); }
    .toast { position: fixed; bottom: 24px; left: 50%; transform: translateX(-50%) translateY(80px); background: #f8fbff; color: #0f172a; padding: 10px 18px; border-radius: 999px; font-size: 13px; font-weight: 600; opacity: 0; transition: all 0.25s ease; z-index: 99; }
    .toast.show { opacity: 1; transform: translateX(-50%) translateY(0); }
    @media (max-width: 860px) {
      .app-shell { grid-template-columns: 1fr; padding: 12px; }
      .sidebar { height: auto; position: static; }
      .nav-list { flex-direction: row; overflow-x: auto; }
      .nav-btn { width: auto; white-space: nowrap; }
    }
  </style>
</head>
<body>
  <div class="app-shell">
    <aside class="glass-panel sidebar">
      <div>
        <div class="brand">
          <div class="brand-icon">✦</div>
          <div>
            <div style="font-weight:600;">Aether</div>
            <div style="font-size:12px;color:var(--muted);">Glass Hub & Storage</div>
          </div>
        </div>
        <nav class="nav-list">
          <button class="nav-btn active" data-tab="names">Names</button>
          <button class="nav-btn" data-tab="bios">Bios</button>
          <button class="nav-btn" data-tab="symbols">Symbols</button>
          <button class="nav-btn" data-tab="banners">Banners & Storage</button>
          <button class="nav-btn" data-tab="social">Profiles & Friends</button>
          <button class="nav-btn" data-tab="chat">Chat</button>
          <button class="nav-btn owner-only" id="adminNavBtn" data-tab="admin">Upload Studio</button>
        </nav>
      </div>
      <div class="card" style="margin-top:14px;">
        <div style="font-size:13px;font-weight:600;" id="sidebarProfileName">Guest</div>
        <div style="font-size:11px;color:var(--muted);" id="sidebarProfileHandle">@guest</div>
        <button class="btn" id="toggleOwnerBtn">Toggle Owner View</button>
        <button class="btn" id="reqMicBtn">Request Mic Access</button>
      </div>
    </aside>

    <main class="main">
      <header class="glass-panel topbar">
        <div>
          <h2 id="pageTitle" style="font-size:21px;">Display Names</h2>
          <p id="pageSub" style="font-size:13px;color:var(--muted);">Tap Copy anytime to paste into Discord.</p>
        </div>
        <div style="display:flex;gap:8px;align-items:center;">
          <span id="permStatus" style="font-size:12px;color:var(--muted);">Permissions: checking…</span>
        </div>
      </header>

      <section class="section active" id="sec-names"><div class="grid" id="namesGrid"></div></section>
      <section class="section" id="sec-bios"><div class="grid" id="biosGrid"></div></section>
      <section class="section" id="sec-symbols"><div class="grid" id="symbolsGrid"></div></section>
      <section class="section" id="sec-banners"><div class="banner-grid" id="bannersGrid"></div></section>

      <section class="section" id="sec-social">
        <div class="card">
          <h3 style="font-size:16px;">Your Profile</h3>
          <div style="display:grid;grid-template-columns:repeat(auto-fit,minmax(180px,1fr));gap:10px;">
            <input id="profName" placeholder="Display Name" />
            <input id="profHandle" placeholder="@handle or Discord ID" />
            <input id="profBio" placeholder="Short bio" />
          </div>
          <button class="btn btn-primary" id="saveProfileBtn" style="align-self:flex-start;">Save Profile</button>
        </div>
        <div class="card">
          <h3 style="font-size:16px;">Add Friends</h3>
          <div style="display:flex;gap:8px;flex-wrap:wrap;">
            <input id="friendInput" placeholder="Enter friend handle or Discord ID" style="flex:1;min-width:180px;" />
            <button class="btn btn-primary" id="addFriendBtn">Add Friend</button>
          </div>
          <div id="friendsList" style="display:flex;flex-direction:column;gap:8px;margin-top:6px;"></div>
        </div>
      </section>

      <section class="section" id="sec-chat">
        <div class="card">
          <div style="display:flex;justify-content:space-between;align-items:center;gap:8px;flex-wrap:wrap;">
            <h3 style="font-size:16px;">Community & Friend Chat</h3>
            <select id="chatTarget" style="max-width:220px;"><option value="global">Global Lounge</option></select>
          </div>
          <div class="chat-box" id="chatBox"></div>
          <div style="display:flex;gap:8px;">
            <input id="chatInput" placeholder="Write a message…" />
            <button class="btn btn-primary" id="sendChatBtn">Send</button>
          </div>
        </div>
      </section>

      <section class="section" id="sec-admin">
        <div class="card">
          <h3 style="font-size:16px;">Upload to Storage</h3>
          <div style="display:grid;grid-template-columns:repeat(auto-fit,minmax(180px,1fr));gap:10px;">
            <select id="uploadType">
              <option value="banners">Banner / Image File</option>
              <option value="names">Display Name</option>
              <option value="bios">Bio</option>
              <option value="symbols">Symbol</option>
            </select>
            <input id="uploadTag" placeholder="Tag (e.g. glass, soft)" />
          </div>
          <input id="uploadFile" type="file" accept="image/*" />
          <textarea id="uploadText" placeholder="Or paste text / image URL…"></textarea>
          <button class="btn btn-primary" id="publishBtn" style="align-self:flex-start;">Publish</button>
        </div>
        <div class="card">
          <h3 style="font-size:16px;">Upload Permissions</h3>
          <div style="display:flex;gap:8px;flex-wrap:wrap;">
            <input id="editorIdInput" placeholder="Discord User ID to allow uploading" style="flex:1;min-width:180px;" />
            <button class="btn btn-primary" id="grantEditorBtn">Grant Access</button>
          </div>
          <div id="editorsList" style="display:flex;flex-direction:column;gap:6px;"></div>
        </div>
      </section>
    </main>
  </div>

  <div class="toast" id="toast">Copied</div>

  <script>
    const SUPABASE_CONFIG = {
      url: "", // Optional: https://YOUR_PROJECT.supabase.co
      anonKey: "" // Optional: public anon key
    };

    const store = {
      data: JSON.parse(localStorage.getItem("aether_v2_data")) || {
        names: [{ tag: "soft", text: "velvet.cloud" }, { tag: "minimal", text: "lune ˚." }],
        bios: [{ tag: "soft", text: "quiet nights & glass glow." }],
        symbols: [{ tag: "star", text: "✧ ⋆ ˚ ✦" }],
        banners: [{ tag: "glass blue", text: "https://images.unsplash.com/photo-1618005182384-a83a8bd57fbe?w=800&q=80" }]
      },
      profile: JSON.parse(localStorage.getItem("aether_v2_profile")) || { name: "Guest", handle: "@guest", bio: "" },
      friends: JSON.parse(localStorage.getItem("aether_v2_friends")) || [],
      messages: JSON.parse(localStorage.getItem("aether_v2_messages")) || [{ room: "global", author: "System", text: "Welcome! Connect Supabase to sync across all devices." }],
      editors: JSON.parse(localStorage.getItem("aether_v2_editors")) || [],
      isOwner: false
    };

    function save() {
      localStorage.setItem("aether_v2_data", JSON.stringify(store.data));
      localStorage.setItem("aether_v2_profile", JSON.stringify(store.profile));
      localStorage.setItem("aether_v2_friends", JSON.stringify(store.friends));
      localStorage.setItem("aether_v2_messages", JSON.stringify(store.messages));
      localStorage.setItem("aether_v2_editors", JSON.stringify(store.editors));
    }

    function toast(msg) {
      const el = document.getElementById("toast");
      el.textContent = msg;
      el.classList.add("show");
      setTimeout(() => el.classList.remove("show"), 1800);
    }

    function copyVal(text) {
      navigator.clipboard?.writeText(text);
      toast("Copied");
    }

    async function checkPermissions() {
      const parts = [];
      if (navigator.permissions?.query) {
        try {
          const mic = await navigator.permissions.query({ name: "microphone" });
          parts.push("mic: " + mic.state);
        } catch { parts.push("mic: on-demand"); }
      }
      parts.push("storage: picker ready");
      document.getElementById("permStatus").textContent = "Permissions: " + parts.join(" • ");
    }

    document.getElementById("reqMicBtn").addEventListener("click", async () => {
      try {
        const stream = await navigator.mediaDevices.getUserMedia({ audio: true });
        stream.getTracks().forEach(t => t.stop());
        toast("Microphone permission granted");
      } catch {
        toast("Microphone permission denied or unavailable");
      }
      checkPermissions();
    });

    function render() {
      document.getElementById("sidebarProfileName").textContent = store.profile.name;
      document.getElementById("sidebarProfileHandle").textContent = store.profile.handle;
      document.getElementById("profName").value = store.profile.name;
      document.getElementById("profHandle").value = store.profile.handle;
      document.getElementById("profBio").value = store.profile.bio;

      ["names", "bios", "symbols"].forEach(type => {
        document.getElementById(type + "Grid").innerHTML = store.data[type].map(item => `
          <div class="card">
            <div style="font-size:11px;color:var(--muted);text-transform:uppercase;">${item.tag}</div>
            <div style="font-size:15px;font-weight:500;">${item.text}</div>
            <button class="btn" onclick='copyVal(${JSON.stringify(item.text)})'>Copy</button>
          </div>
        `).join("");
      });

      document.getElementById("bannersGrid").innerHTML = store.data.banners.map(item => `
        <div class="banner-card">
          <img class="banner-media" src="${item.text}" alt="${item.tag}" loading="lazy" />
          <div class="banner-bar">
            <span style="font-size:12px;">${item.tag}</span>
            <button class="btn" onclick='copyVal(${JSON.stringify(item.text)})'>Copy Link</button>
          </div>
        </div>
      `).join("");

      document.getElementById("friendsList").innerHTML = store.friends.length
        ? store.friends.map(f => `<div class="card" style="padding:10px 12px;flex-direction:row;justify-content:space-between;"><span>${f}</span><button class="btn" onclick="openDm('${f}')">Message</button></div>`).join("")
        : `<div style="font-size:12px;color:var(--muted);">No friends added yet.</div>`;

      const targetSel = document.getElementById("chatTarget");
      const currentTarget = targetSel.value || "global";
      targetSel.innerHTML = `<option value="global">Global Lounge</option>` + store.friends.map(f => `<option value="dm:${f}">DM: ${f}</option>`).join("");
      targetSel.value = [...targetSel.options].some(o => o.value === currentTarget) ? currentTarget : "global";

      const room = targetSel.value;
      document.getElementById("chatBox").innerHTML = store.messages
        .filter(m => m.room === room)
        .map(m => `<div class="msg ${m.author === store.profile.handle ? "me" : ""}"><div style="font-size:11px;color:var(--muted);">${m.author}</div><div>${m.text}</div></div>`)
        .join("");

      document.getElementById("adminNavBtn").classList.toggle("visible", store.isOwner);
      document.getElementById("editorsList").innerHTML = store.editors.map(id => `<div style="font-size:12px;">Allowed editor: ${id}</div>`).join("");
    }

    function openDm(friend) {
      document.querySelector('[data-tab="chat"]').click();
      const sel = document.getElementById("chatTarget");
      sel.value = "dm:" + friend;
      render();
    }

    document.querySelectorAll(".nav-btn").forEach(btn => {
      btn.addEventListener("click", () => {
        const tab = btn.dataset.tab;
        document.querySelectorAll(".nav-btn").forEach(b => b.classList.remove("active"));
        btn.classList.add("active");
        document.querySelectorAll(".section").forEach(s => s.classList.remove("active"));
        document.getElementById("sec-" + tab).classList.add("active");
        document.getElementById("pageTitle").textContent = btn.textContent.trim();
      });
    });

    document.getElementById("toggleOwnerBtn").addEventListener("click", () => { store.isOwner = !store.isOwner; render(); toast(store.isOwner ? "Owner view on" : "Owner view off"); });
    document.getElementById("saveProfileBtn").addEventListener("click", () => {
      store.profile = { name: profName.value.trim() || "Guest", handle: profHandle.value.trim() || "@guest", bio: profBio.value.trim() };
      save(); render(); toast("Profile saved");
    });
    document.getElementById("addFriendBtn").addEventListener("click", () => {
      const f = friendInput.value.trim();
      if (!f) return;
      if (!store.friends.includes(f)) store.friends.push(f);
      friendInput.value = "";
      save(); render(); toast("Friend added");
    });
    document.getElementById("sendChatBtn").addEventListener("click", () => {
      const text = chatInput.value.trim();
      if (!text) return;
      store.messages.push({ room: chatTarget.value, author: store.profile.handle, text });
      chatInput.value = "";
      save(); render();
    });
    document.getElementById("publishBtn").addEventListener("click", () => {
      const type = uploadType.value;
      const tag = uploadTag.value.trim() || "new";
      const file = uploadFile.files[0];
      if (file && type === "banners") {
        const reader = new FileReader();
        reader.onload = () => {
          store.data.banners.unshift({ tag, text: reader.result });
          save(); render(); toast("Image added (local preview)");
        };
        reader.readAsDataURL(file);
        return;
      }
      const text = uploadText.value.trim();
      if (!text) return toast("Add a file or text first");
      store.data[type].unshift({ tag, text });
      uploadText.value = "";
      save(); render(); toast("Published");
    });
    document.getElementById("grantEditorBtn").addEventListener("click", () => {
      const id = editorIdInput.value.trim();
      if (!id) return;
      if (!store.editors.includes(id)) store.editors.push(id);
      editorIdInput.value = "";
      save(); render(); toast("Editor granted");
    });
    document.getElementById("chatTarget").addEventListener("change", render);

    checkPermissions();
    render();
  </script>
</body>
</html>
