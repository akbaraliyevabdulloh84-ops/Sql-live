<!DOCTYPE html>
<html lang="uz">
<head>
<meta charset="UTF-8">
<title>TANISH</title>
<style>
  :root{
    --paper:#FFFFFF;
    --paper-dim:#FAFAFA;
    --ink:#262626;
    --ink-soft:#8e8e8e;
    --line:#DBDBDB;
    --gold:#0095F6;
    --gold-deep:#1877F2;
    --green:#00A676;
    --green-deep:#00875A;
    --coral:#ED4956;
    --coral-deep:#C13584;
    --card-shadow: 0 0 0 1px var(--line);
    --ig-gradient: linear-gradient(45deg, #F58529, #DD2A7B, #8134AF, #515BD4);
  }
  *{box-sizing:border-box;}
  body{
    margin:0;
    font-family: "Segoe UI", system-ui, -apple-system, sans-serif;
    background: var(--paper-dim);
    color:var(--ink);
    min-height:100vh;
    display:flex;
    align-items:center;
    justify-content:center;
    padding:28px 16px;
  }
  .app{
    width:100%;
    max-width:460px;
  }
  .brandbar{
    display:flex;
    align-items:baseline;
    justify-content:space-between;
    margin-bottom:18px;
    padding:0 4px;
  }
  .brand{
    font-family: "Brush Script MT", "Segoe Script", cursive, Georgia, serif;
    font-weight:700;
    font-size:30px;
    letter-spacing:.5px;
    background: var(--ig-gradient);
    -webkit-background-clip: text;
    background-clip: text;
    -webkit-text-fill-color: transparent;
    color: var(--gold-deep);
  }
  .brand span{-webkit-text-fill-color: transparent;}
  .steps{
    display:flex;
    gap:8px;
  }
  .step{
    width:26px;height:26px;border-radius:50%;
    border:1.5px solid var(--line);
    display:flex;align-items:center;justify-content:center;
    font-family: Georgia, serif;
    font-size:13px;
    color:var(--ink-soft);
    background:var(--paper);
  }
  .step.active{
    border-color:var(--gold-deep);
    background:var(--gold);
    color:#fff;
  }
  .step.done{
    border-color:var(--green-deep);
    background:var(--green);
    color:#fff;
  }
  .card{
    background:#fff;
    border:1px solid var(--line);
    border-radius:8px;
    box-shadow:var(--card-shadow);
    padding:28px 24px;
    position:relative;
    overflow:hidden;
  }
  .screen{display:none;}
  .screen.visible{display:block; animation: fade .35s ease;}
  @keyframes fade{from{opacity:0; transform:translateY(6px);} to{opacity:1; transform:translateY(0);}}

  h1.title{
    font-family: Georgia, serif;
    font-size:22px;
    margin:0 0 6px;
  }
  p.sub{
    color:var(--ink-soft);
    font-size:14px;
    margin:0 0 22px;
    line-height:1.5;
  }
  label.field-label{
    display:block;
    font-size:12px;
    text-transform:uppercase;
    letter-spacing:.08em;
    color:var(--ink-soft);
    margin-bottom:6px;
  }
  input[type=text]{
    width:100%;
    padding:12px 14px;
    border:1.5px solid var(--line);
    border-radius:9px;
    font-size:16px;
    font-family:inherit;
    background:var(--paper);
    color:var(--ink);
    outline:none;
    transition:border-color .15s;
  }
  input[type=text]:focus{border-color:var(--gold-deep);}
  .btn{
    display:inline-flex; align-items:center; justify-content:center; gap:8px;
    width:100%;
    margin-top:16px;
    padding:13px 16px;
    border:none;
    border-radius:9px;
    font-size:15px;
    font-weight:600;
    cursor:pointer;
    color:#fff;
    background:var(--gold);
    transition:transform .12s, background .2s, opacity .2s;
  }
  .btn:disabled{opacity:.45; cursor:not-allowed;}
  .btn:not(:disabled):hover{transform:translateY(-1px);}
  .btn.login{background:var(--green);}
  .btn.ghost{
    background:transparent;
    color:var(--ink-soft);
    border:1.5px solid var(--line);
  }
  .hint{
    font-size:13px;
    margin-top:10px;
    min-height:18px;
    color:var(--ink-soft);
  }
  .hint.ok{color:var(--green-deep); font-weight:600;}
  .hint.err{color:var(--coral-deep); font-weight:600;}

  /* SCREEN 2 */
  .topbar{
    display:flex; align-items:center; justify-content:space-between;
    margin-bottom:18px;
  }
  .homebtn{
    width:46px; height:46px;
    border-radius:10px;
    border:1.5px solid var(--line);
    background:var(--paper);
    display:flex; align-items:center; justify-content:center;
    cursor:pointer;
    transition:background .2s, transform .12s;
  }
  .homebtn:hover{background:var(--paper-dim); transform:translateY(-1px);}
  .homebtn svg{width:22px; height:22px;}
  .logout{
    font-size:13px;
    color:var(--ink-soft);
    background:none; border:none; cursor:pointer;
    text-decoration:underline;
  }
  .avatar-wrap{
    display:flex; flex-direction:column; align-items:center;
    gap:16px;
    padding:16px 0 8px;
  }
  .avatar-frame{
    width:150px; height:150px;
    border-radius:50%;
    border:3px solid var(--gold);
    background:var(--paper-dim);
    display:flex; align-items:center; justify-content:center;
    overflow:hidden;
    color:var(--ink-soft);
    font-size:13px;
    text-align:center;
    padding:8px;
  }
  .avatar-frame img{width:100%; height:100%; object-fit:cover;}
  .row-btns{display:flex; gap:10px; width:100%;}
  .filebtn{
    flex:1;
    position:relative;
    overflow:hidden;
  }
  .filebtn input[type=file]{
    position:absolute; inset:0; opacity:0; cursor:pointer;
  }
  .btn.small{margin-top:0; padding:11px;}
  .btn.danger{background:var(--coral);}

  /* SCREEN 3 */
  .search-box{position:relative; margin-bottom:16px;}
  .search-box input{padding-left:38px;}
  .search-box svg{
    position:absolute; left:12px; top:50%; transform:translateY(-50%);
    width:16px; height:16px; color:var(--ink-soft);
  }
  .userlist{display:flex; flex-direction:column; gap:8px; max-height:300px; overflow:auto;}
  .userrow{
    display:flex; align-items:center; gap:12px;
    padding:9px 10px;
    border-radius:9px;
    cursor:pointer;
    border:1px solid transparent;
    transition:background .15s, border-color .15s;
  }
  .userrow:hover{background:var(--paper-dim); border-color:var(--line);}
  .thumb{
    width:38px; height:38px; border-radius:50%;
    background:var(--paper-dim);
    border:1.5px solid var(--line);
    display:flex; align-items:center; justify-content:center;
    overflow:hidden;
    font-size:11px; color:var(--ink-soft);
    flex-shrink:0;
  }
  .thumb img{width:100%; height:100%; object-fit:cover;}
  .uname{font-weight:600; font-size:14.5px;}
  .empty{
    text-align:center; color:var(--ink-soft); font-size:13.5px; padding:20px 0;
  }
  .back-link{
    font-size:13px; color:var(--gold-deep); cursor:pointer; margin-bottom:14px;
    display:inline-flex; align-items:center; gap:4px;
  }
  .profile-view{text-align:center;}
  .profile-photo{
    width:180px; height:180px; border-radius:16px;
    margin:0 auto 14px;
    background:var(--paper-dim);
    border:1.5px solid var(--line);
    display:flex; align-items:center; justify-content:center;
    overflow:hidden;
    color:var(--ink-soft); font-size:13px;
  }
  .profile-photo img{width:100%; height:100%; object-fit:cover;}
  .profile-name{font-family:Georgia, serif; font-size:20px; margin-bottom:16px;}
  .vote-row{display:flex; gap:12px; justify-content:center; margin-bottom:8px;}
  .votebtn{
    flex:1; max-width:150px;
    display:flex; flex-direction:column; align-items:center; gap:4px;
    padding:12px 8px;
    border-radius:12px;
    border:1.5px solid var(--line);
    background:var(--paper);
    cursor:pointer;
    transition: all .15s;
  }
  .votebtn svg{width:24px; height:24px;}
  .votebtn.like.active{background:var(--green); border-color:var(--green-deep); color:#fff;}
  .votebtn.dislike.active{background:var(--coral); border-color:var(--coral-deep); color:#fff;}
  .votebtn .count{
    font-weight:700; font-size:15px; cursor:pointer;
    text-decoration:underline dotted;
  }
  .votebtn .lbl{font-size:12px;}

  .modal-backdrop{
    position:fixed; inset:0; background:rgba(36,32,24,.45);
    display:none; align-items:center; justify-content:center; z-index:10;
    padding:20px;
  }
  .modal-backdrop.visible{display:flex;}
  .modal{
    background:#fff; border-radius:14px; max-width:340px; width:100%;
    padding:22px; max-height:70vh; display:flex; flex-direction:column;
    border:1px solid var(--line);
  }
  .modal h3{font-family:Georgia,serif; margin:0 0 12px; font-size:17px;}
  .modal-list{overflow:auto; display:flex; flex-direction:column; gap:6px;}
  .modal-list .item{
    padding:8px 10px; border-radius:8px; background:var(--paper-dim); font-size:14px;
  }
  .modal-close{
    margin-top:14px; align-self:flex-end;
    background:none; border:none; color:var(--gold-deep); cursor:pointer; font-size:14px;
  }
</style>
</head>
<body>

<div class="app">
  <div class="brandbar">
    <div class="brand">TAN<span>ISH</span></div>
    <div class="steps">
      <div class="step" id="stepDot1">1</div>
      <div class="step" id="stepDot2">2</div>
      <div class="step" id="stepDot3">3</div>
    </div>
  </div>

  <!-- SCREEN 1: LOGIN / REGISTER -->
  <div class="screen visible" id="screen1">
    <div class="card">
      <h1 class="title">Xush kelibsiz</h1>
      <p class="sub">Ismingizni kiriting. Agar avval saytga kirgan bo'lsangiz, "Kirish" tugmasi yashil rangda chiqadi.</p>
      <label class="field-label">Ismingiz</label>
      <input type="text" id="nameInput" placeholder="Masalan: Aziz" autocomplete="off">
      <div class="hint" id="nameHint">&nbsp;</div>
      <button class="btn" id="authBtn" disabled>Davom etish</button>
    </div>
  </div>

  <!-- SCREEN 2: PHOTO UPLOAD -->
  <div class="screen" id="screen2">
    <div class="card">
      <div class="topbar">
        <div class="homebtn" id="homeBtn" title="Foydalanuvchilarga o'tish">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round">
            <path d="M3 11.5 12 4l9 7.5"/>
            <path d="M5 10v9a1 1 0 0 0 1 1h4v-6h4v6h4a1 1 0 0 0 1-1v-9"/>
          </svg>
        </div>
        <button class="logout" id="logoutBtn">Chiqish</button>
      </div>
      <h1 class="title">Sizning rasmingiz</h1>
      <p class="sub">Rasm yuklang yoki mavjudini o'chiring. Uy belgisini bosib foydalanuvchilar ro'yxatiga o'ting.</p>
      <div class="avatar-wrap">
        <div class="avatar-frame" id="avatarFrame">Rasm yo'q</div>
        <div class="row-btns">
          <div class="btn filebtn" style="background:var(--green);">
            Yuklash
            <input type="file" accept="image/*" id="fileInput">
          </div>
          <button class="btn danger small" id="deleteBtn" style="flex:1;">O'chirish</button>
        </div>
      </div>
    </div>
  </div>

  <!-- SCREEN 3: USER SEARCH -->
  <div class="screen" id="screen3">
    <div class="card" id="listCard">
      <div class="topbar">
        <h1 class="title" style="margin:0;">Foydalanuvchilar</h1>
        <button class="logout" id="logoutBtn2">Chiqish</button>
      </div>
      <div class="search-box">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="11" cy="11" r="7"/><path d="m21 21-4.3-4.3"/></svg>
        <input type="text" id="searchInput" placeholder="Ism bo'yicha qidirish...">
      </div>
      <div class="userlist" id="userList"></div>
    </div>

    <div class="card" id="profileCard" style="display:none;">
      <div class="back-link" id="backToList">&larr; Ro'yxatga qaytish</div>
      <div class="profile-view">
        <div class="profile-photo" id="profilePhoto">Rasm yo'q</div>
        <div class="profile-name" id="profileName"></div>
        <div class="vote-row">
          <div class="votebtn like" id="likeBtn">
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><path d="M7 10v11H4a1 1 0 0 1-1-1v-9a1 1 0 0 1 1-1h3Zm0 0 5-8a2 2 0 0 1 2 2v5h6a2 2 0 0 1 2 2.2l-1.3 8A2 2 0 0 1 18.7 21H7"/></svg>
            <span class="count" id="likeCount">0</span>
            <span class="lbl">Yoqdi</span>
          </div>
          <div class="votebtn dislike" id="dislikeBtn">
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><path d="M17 14V3h3a1 1 0 0 1 1 1v9a1 1 0 0 1-1 1h-3Zm0 0-5 8a2 2 0 0 1-2-2v-5H4a2 2 0 0 1-2-2.2l1.3-8A2 2 0 0 1 5.3 3H17"/></svg>
            <span class="count" id="dislikeCount">0</span>
            <span class="lbl">Yoqmadi</span>
          </div>
        </div>
      </div>
    </div>
  </div>
</div>

<div class="modal-backdrop" id="modalBackdrop">
  <div class="modal">
    <h3 id="modalTitle">Ro'yxat</h3>
    <div class="modal-list" id="modalList"></div>
    <button class="modal-close" id="modalClose">Yopish</button>
  </div>
</div>

<script>
(function(){
  const USERS_KEY = 'tanish_users';
  const VOTES_KEY = 'tanish_votes';

  let users = [];       // [{name, avatar}]
  let votes = {};        // { targetName: { likes:[names], dislikes:[names] } }
  let currentUser = null;
  let matchedUser = null; // during screen1 typing
  let viewingProfile = null;

  const $ = id => document.getElementById(id);

  async function loadAll(){
    try{
      const r = await window.storage.get(USERS_KEY, true);
      users = JSON.parse(r.value) || [];
    }catch(e){ users = []; }
    try{
      const r = await window.storage.get(VOTES_KEY, true);
      votes = JSON.parse(r.value) || {};
    }catch(e){ votes = {}; }
  }
  async function saveUsers(){
    try{ await window.storage.set(USERS_KEY, JSON.stringify(users), true); }catch(e){ console.error('save users failed', e); }
  }
  async function saveVotes(){
    try{ await window.storage.set(VOTES_KEY, JSON.stringify(votes), true); }catch(e){ console.error('save votes failed', e); }
  }

  function showScreen(n){
    ['screen1','screen2','screen3'].forEach((id,i)=>{
      $(id).classList.toggle('visible', i === n-1);
    });
    [1,2,3].forEach(i=>{
      const dot = $('stepDot'+i);
      dot.classList.toggle('active', i===n);
      dot.classList.toggle('done', i<n);
    });
    if(n===3){ renderUserList(); showListCard(); }
    if(n===2){ renderAvatarScreen(); }
  }

  // ---------- SCREEN 1 ----------
  const nameInput = $('nameInput');
  const authBtn = $('authBtn');
  const nameHint = $('nameHint');

  nameInput.addEventListener('input', ()=>{
    const val = nameInput.value.trim();
    if(!val){
      authBtn.disabled = true;
      authBtn.textContent = 'Davom etish';
      authBtn.classList.remove('login');
      nameHint.textContent = '\u00a0';
      nameHint.classList.remove('ok');
      nameHint.classList.remove('err');
      matchedUser = null;
      return;
    }
    const found = users.find(u => u.name.toLowerCase() === val.toLowerCase());
    if(found){
      matchedUser = found;
      authBtn.disabled = true;
      authBtn.textContent = 'Davom etish';
      authBtn.classList.remove('login');
      nameHint.textContent = 'Xato: bu ism band \u2014 avval kimdir shu ism bilan ro\u2019yxatdan o\u2019tgan.';
      nameHint.classList.remove('ok');
      nameHint.classList.add('err');
    } else {
      matchedUser = null;
      authBtn.disabled = false;
      authBtn.textContent = 'Kirish';
      authBtn.classList.add('login');
      nameHint.textContent = 'Bu ism bo\u2019sh \u2014 davom etishingiz mumkin.';
      nameHint.classList.add('ok');
      nameHint.classList.remove('err');
    }
  });

  authBtn.addEventListener('click', async ()=>{
    const val = nameInput.value.trim();
    if(!val || matchedUser) return;
    const newUser = {name: val, avatar: null};
    users.push(newUser);
    await saveUsers();
    currentUser = val;
    showScreen(2);
  });

  // ---------- SCREEN 2 ----------
  function currentUserObj(){
    return users.find(u => u.name === currentUser);
  }
  function renderAvatarScreen(){
    const u = currentUserObj();
    const frame = $('avatarFrame');
    if(u && u.avatar){
      frame.innerHTML = '<img src="'+u.avatar+'" alt="avatar">';
    } else {
      frame.textContent = 'Rasm yo\u2019q';
    }
  }
  $('fileInput').addEventListener('change', async (e)=>{
    const file = e.target.files[0];
    if(!file) return;
    const reader = new FileReader();
    reader.onload = async () => {
      const u = currentUserObj();
      if(u){
        u.avatar = reader.result;
        await saveUsers();
        renderAvatarScreen();
      }
    };
    reader.readAsDataURL(file);
  });
  $('deleteBtn').addEventListener('click', async ()=>{
    const u = currentUserObj();
    if(u){
      u.avatar = null;
      await saveUsers();
      renderAvatarScreen();
    }
  });
  $('homeBtn').addEventListener('click', ()=>{
    const u = currentUserObj();
    if(!u || !u.avatar){
      alert('Avval rasm yuklashingiz kerak!');
      return;
    }
    showScreen(3);
  });
  function doLogout(){
    currentUser = null;
    nameInput.value = '';
    authBtn.disabled = true;
    authBtn.textContent = 'Davom etish';
    authBtn.classList.remove('login');
    nameHint.textContent = '\u00a0';
    showScreen(1);
  }
  $('logoutBtn').addEventListener('click', doLogout);
  $('logoutBtn2').addEventListener('click', doLogout);

  // ---------- SCREEN 3 ----------
  function showListCard(){
    $('listCard').style.display = 'block';
    $('profileCard').style.display = 'none';
    viewingProfile = null;
  }
  function showProfileCard(name){
    viewingProfile = name;
    $('listCard').style.display = 'none';
    $('profileCard').style.display = 'block';
    renderProfile(name);
  }
  $('backToList').addEventListener('click', showListCard);

  function renderUserList(){
    const q = $('searchInput').value.trim().toLowerCase();
    const list = $('userList');
    const filtered = users.filter(u => u.name.toLowerCase().includes(q));
    if(filtered.length === 0){
      list.innerHTML = '<div class="empty">Foydalanuvchi topilmadi</div>';
      return;
    }
    list.innerHTML = '';
    filtered.forEach(u => {
      const row = document.createElement('div');
      row.className = 'userrow';
      const thumbHtml = u.avatar ? '<img src="'+u.avatar+'">' : '';
      const initial = u.name.charAt(0).toUpperCase();
      row.innerHTML = '<div class="thumb">'+(u.avatar ? thumbHtml : initial)+'</div><div class="uname"></div>';
      row.querySelector('.uname').textContent = u.name;
      row.addEventListener('click', ()=> showProfileCard(u.name));
      list.appendChild(row);
    });
  }
  $('searchInput').addEventListener('input', renderUserList);

  function getVotes(name){
    if(!votes[name]) votes[name] = {likes: [], dislikes: []};
    return votes[name];
  }

  function renderProfile(name){
    const u = users.find(x => x.name === name);
    $('profileName').textContent = name;
    const photo = $('profilePhoto');
    photo.innerHTML = (u && u.avatar) ? '<img src="'+u.avatar+'">' : 'Rasm yo\u2019q';

    const v = getVotes(name);
    $('likeCount').textContent = v.likes.length;
    $('dislikeCount').textContent = v.dislikes.length;

    const iLiked = currentUser && v.likes.includes(currentUser);
    const iDisliked = currentUser && v.dislikes.includes(currentUser);
    $('likeBtn').classList.toggle('active', !!iLiked);
    $('dislikeBtn').classList.toggle('active', !!iDisliked);
  }

  async function toggleVote(type){
    if(!viewingProfile || !currentUser) return;
    const v = getVotes(viewingProfile);
    const likeIdx = v.likes.indexOf(currentUser);
    const dislikeIdx = v.dislikes.indexOf(currentUser);
    if(type === 'like'){
      if(likeIdx >= 0){ v.likes.splice(likeIdx,1); }
      else { v.likes.push(currentUser); if(dislikeIdx>=0) v.dislikes.splice(dislikeIdx,1); }
    } else {
      if(dislikeIdx >= 0){ v.dislikes.splice(dislikeIdx,1); }
      else { v.dislikes.push(currentUser); if(likeIdx>=0) v.likes.splice(likeIdx,1); }
    }
    await saveVotes();
    renderProfile(viewingProfile);
  }
  $('likeBtn').addEventListener('click', (e)=>{
    if(e.target.classList.contains('count')) return;
    toggleVote('like');
  });
  $('dislikeBtn').addEventListener('click', (e)=>{
    if(e.target.classList.contains('count')) return;
    toggleVote('dislike');
  });

  function openModal(title, names){
    $('modalTitle').textContent = title;
    const list = $('modalList');
    if(names.length === 0){
      list.innerHTML = '<div class="empty">Hali hech kim yo\u2019q</div>';
    } else {
      list.innerHTML = names.map(n => '<div class="item"></div>').join('');
      [...list.children].forEach((el,i)=> el.textContent = names[i]);
    }
    $('modalBackdrop').classList.add('visible');
  }
  $('likeCount').addEventListener('click', ()=>{
    const v = getVotes(viewingProfile);
    openModal('Yoqtirganlar', v.likes);
  });
  $('dislikeCount').addEventListener('click', ()=>{
    const v = getVotes(viewingProfile);
    openModal('Yoqtirmaganlar', v.dislikes);
  });
  $('modalClose').addEventListener('click', ()=> $('modalBackdrop').classList.remove('visible'));
  $('modalBackdrop').addEventListener('click', (e)=>{
    if(e.target === $('modalBackdrop')) $('modalBackdrop').classList.remove('visible');
  });

  // ---------- LIVE SYNC (poll storage like a live SQL feed) ----------
  let currentScreen = 1;
  const LIVE_POLL_MS = 2500;

  function dataSignature(){
    // cheap fingerprint so we only re-render when something actually changed
    return JSON.stringify(users) + '||' + JSON.stringify(votes);
  }
  let lastSignature = null;

  async function liveRefresh(){
    const prevSig = dataSignature();
    await loadAll();
    const newSig = dataSignature();
    if(newSig === prevSig) return; // nothing changed, skip re-render

    if(currentScreen === 3){
      if(viewingProfile){
        // keep viewer on the profile they're looking at, just refresh counts/photo
        if(users.find(u=>u.name===viewingProfile)){
          renderProfile(viewingProfile);
        } else {
          // profile's user got removed somehow, fall back to list
          showListCard();
          renderUserList();
        }
      } else {
        renderUserList();
      }
    }
    if(currentScreen === 2){
      renderAvatarScreen();
    }
  }

  setInterval(()=>{ liveRefresh().catch(e=>console.error('live refresh failed', e)); }, LIVE_POLL_MS);

  const _origShowScreen = showScreen;
  showScreen = function(n){
    currentScreen = n;
    _origShowScreen(n);
  };

  // ---------- INIT ----------
  loadAll().then(()=> showScreen(1));
})();
</script>

</body>
</html>
