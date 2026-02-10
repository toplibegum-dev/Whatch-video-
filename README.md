<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>IQZ - Earning App</title>

  <script src='//libtl.com/sdk.js' data-zone='10590446' data-sdk='show_10590446'></script>

  <script src="https://cdn.tailwindcss.com"></script>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
  <script src="https://unpkg.com/lucide@latest"></script>

  <style>
    body { font-family: 'Inter', sans-serif; background-color: #121212; color: #ffffff; }
    .dark-bg { background-color: #121212; }
    .card-bg { background-color: #1e1e1e; }
    .border-accent { border-color: #ff8c00; }
    .text-accent { color: #ff8c00; }
    .btn, .btn-accent, .btn-outline-accent { transition: all 0.2s ease-in-out; transform: scale(1); }
    .btn:active, .btn-accent:active, .btn-outline-accent:active { transform: scale(0.95); }
    .btn-accent { background-color: #ff8c00; color: #121212; font-weight: bold; }
    .btn-accent:hover { background-color: #e67e00; }
    .btn-outline-accent { border: 1px solid #ff8c00; color: #ff8c00; }
    .btn-outline-accent:hover { background-color: #ff8c00; color: #121212; }
    .input-field { background-color: #2c2c2c; border: 1px solid #444; color: white; }
    .main-page { display: none; }
    .main-page.active { display: flex; animation: fadeIn 0.5s ease-in-out; }
    .sub-page { display: none; }
    .sub-page.active { display: block; animation: fadeIn 0.3s ease-in-out; }
    .bottom-nav a.active { color: #ff8c00; }
    .notification-dot {
      position: absolute; top: -2px; right: -2px; width: 10px; height: 10px;
      background-color: #ef4444; border-radius: 50%; border: 2px solid #121212; display: none;
    }
    @keyframes fadeIn { from { opacity: 0; } to { opacity: 1; } }
    .ip-warning { background-color: #dc2626; color: white; padding: 10px; border-radius: 8px; margin-bottom: 15px; text-align: center; display: none; }
  </style>
</head>

<body class="max-w-md mx-auto">

  <div id="loader" class="hidden fixed inset-0 dark-bg bg-opacity-75 flex items-center justify-center z-50">
    <div class="animate-spin rounded-full h-16 w-16 border-t-2 border-b-2 border-accent"></div>
  </div>

  <div id="ip-warning" class="ip-warning">
    ⚠️ Warning: Multiple device detected! You can only use one device per account.
  </div>

  <div id="timer-modal" class="hidden fixed inset-0 bg-black bg-opacity-90 flex items-center justify-center z-50 p-6">
    <div class="bg-gray-800 rounded-lg p-8 w-full max-w-sm text-center">
      <h3 class="text-xl font-bold mb-4 text-accent">Please Wait</h3>
      <div class="text-4xl font-bold mb-4" id="countdown-display">0</div>
      <p class="text-gray-400 text-sm">কাজটি সম্পন্ন করতে অপেক্ষা করুন। ব্রাউজার বা অ্যাপ বন্ধ করবেন না।</p>
    </div>
  </div>

  <div id="auth-section" class="min-h-screen p-6 flex-col justify-center main-page">
    <h1 class="text-3xl font-bold text-center mb-2 text-accent">IQZ</h1>
    <p class="text-center text-gray-400 mb-8">Login or Signup to continue</p>

    <div id="auth-container">
      <div id="login-view">
        <input id="login-email" type="email" placeholder="Email" class="w-full p-3 rounded-lg input-field mb-4">
        <input id="login-password" type="password" placeholder="Password" class="w-full p-3 rounded-lg input-field mb-4">
        <button id="login-btn" class="w-full p-3 rounded-lg btn-accent mb-4">Login</button>
        <p class="text-center text-gray-400">Don't have an account?
          <a href="#" id="show-signup" class="font-semibold text-accent">Sign Up</a>
        </p>
      </div>

      <div id="signup-view" class="hidden">
        <input id="signup-name" type="text" placeholder="Full Name" class="w-full p-3 rounded-lg input-field mb-4">
        <input id="signup-email" type="email" placeholder="Email" class="w-full p-3 rounded-lg input-field mb-4">
        <input id="signup-password" type="password" placeholder="Password" class="w-full p-3 rounded-lg input-field mb-4">
        <button id="signup-btn" class="w-full p-3 rounded-lg btn-accent mb-4">Sign Up</button>
        <p class="text-center text-gray-400">Already have an account?
          <a href="#" id="show-login" class="font-semibold text-accent">Login</a>
        </p>
      </div>
    </div>
  </div>

  <div id="app-container" class="min-h-screen flex-col main-page">
    <header class="flex items-center justify-between p-4 sticky top-0 bg-opacity-80 backdrop-blur-md z-10 dark-bg">
      <h1 class="text-xl font-bold">IQZ</h1>
      <div class="flex items-center space-x-4">
        <div id="notification-bell" class="relative cursor-pointer">
          <i data-lucide="bell" class="w-6 h-6"></i>
          <div id="notification-dot" class="notification-dot"></div>
        </div>
        <i data-lucide="user" class="w-6 h-6 cursor-pointer" onclick="navigateTo('profile-page')"></i>
      </div>
    </header>

    <main class="flex-grow">
      <div id="home-page" class="p-4 space-y-6 sub-page">
        <div class="card-bg p-4 rounded-lg flex items-center justify-between border-l-4 border-accent">
          <div>
            <p class="text-gray-400 text-sm">Your Balance</p>
            <p class="text-3xl font-bold text-white"><span id="coin-balance">0</span> Coins</p>
          </div>
          <button onclick="navigateTo('wallet-page')" class="bg-white text-black font-semibold px-6 py-2 rounded-lg">Withdraw</button>
        </div>

        <section>
          <div class="flex justify-between items-center">
            <div>
              <h2 class="text-lg font-semibold">Daily Tasks</h2>
              <p class="text-sm text-gray-400 mb-4">কয়েন আয় করতে নিচের টাস্কগুলো সম্পন্ন করুন।</p>
            </div>
            <p class="text-sm text-gray-400">Tasks Left: <span id="ads-left-count">...</span></p>
          </div>

          <div class="space-y-3">
            <div class="bg-orange-500 p-3 rounded-lg flex items-center justify-between text-black">
              <div class="flex items-center space-x-3">
                <span class="text-3xl">🤩</span>
                <div>
                  <h3 class="font-bold">Watch Video Ad</h3>
                  <p class="text-xs font-medium">Instant Reward</p>
                </div>
              </div>
              <button class="bg-white text-orange-500 font-bold px-6 py-2 rounded-lg text-sm btn" onclick="claimReward('interstitial')">Claim</button>
            </div>

            <div class="card-bg p-3 rounded-lg flex items-center justify-between">
              <div class="flex items-center space-x-3">
                <span class="text-3xl">🌐</span>
                <div><h3 class="font-semibold">Website Visit 1</h3><p class="text-xs text-gray-400">Wait 20 Seconds</p></div>
              </div>
              <button class="bg-blue-600 text-white font-bold px-6 py-2 rounded-lg text-sm btn" onclick="visitWebsite('https://whatchvideo120.blogspot.com', 20)">Visit</button>
            </div>

            <div class="card-bg p-3 rounded-lg flex items-center justify-between">
              <div class="flex items-center space-x-3">
                <span class="text-3xl">🌐</span>
                <div><h3 class="font-semibold">Website Visit 2</h3><p class="text-xs text-gray-400">Wait 20 Seconds</p></div>
              </div>
              <button class="bg-blue-600 text-white font-bold px-6 py-2 rounded-lg text-sm btn" onclick="visitWebsite('https://whatchvideoiqz.blogspot.com', 20)">Visit</button>
            </div>
            
            <div class="card-bg p-3 rounded-lg flex items-center justify-between">
              <div class="flex items-center space-x-3">
                <span class="text-3xl">⌛</span>
                <div><h3 class="font-semibold">Special Task Click</h3><p class="text-xs text-gray-400">Wait 30 Seconds</p></div>
              </div>
              <button class="bg-white text-black font-bold px-6 py-2 rounded-lg text-sm btn" onclick="visitWebsite('https://otieu.com/4/10590527', 30)">Start</button>
            </div>
          </div>
        </section>
      </div>

      <div id="wallet-page" class="p-4 space-y-6 sub-page">
        <h2 class="text-xl font-bold text-center">My Wallet</h2>
        <div class="card-bg p-4 rounded-lg">
          <p class="text-sm text-gray-400 mb-1">Available Balance:</p>
          <p class="text-3xl font-bold text-accent mb-4"><span id="wallet-coin-balance">0</span> Coins</p>
          <input id="withdraw-amount" type="number" placeholder="Enter amount" class="w-full p-3 rounded-lg input-field mb-3">
          <select id="withdraw-method" class="w-full p-3 rounded-lg input-field mb-3">
            <option value="Bkash">Bkash</option>
            <option value="Nagad">Nagad</option>
            <option value="Rocket">Rocket</option>
          </select>
          <input id="payment-number" type="number" placeholder="Account Number" class="w-full p-3 rounded-lg input-field mb-3">
          <button id="withdraw-btn" class="w-full p-3 rounded-lg btn-accent">Request Withdrawal</button>
          <p class="text-xs text-gray-400 mt-4 text-center">Minimum: 5000 Coins</p>
        </div>
        <div id="withdrawal-history-list" class="space-y-2"></div>
      </div>

      <div id="refer-page" class="p-4 space-y-6 sub-page">
        <h2 class="text-xl font-bold text-center">Refer & Earn</h2>
        <div class="card-bg p-6 rounded-lg text-center">
          <p class="text-gray-400 mb-2">Your Code</p>
          <div class="bg-gray-800 p-3 rounded-lg flex items-center justify-center mb-4 border border-accent border-dashed">
            <span id="referral-code" class="text-2xl font-bold tracking-widest text-accent">...</span>
            <button id="copy-code-btn" class="ml-4"><i data-lucide="copy" class="w-5 h-5 text-gray-400"></i></button>
          </div>
          <button id="share-btn" class="w-full p-3 rounded-lg btn-accent">Share With Friends</button>
        </div>
      </div>

      <div id="profile-page" class="p-4 space-y-6 sub-page text-center">
        <div class="flex flex-col items-center">
          <div class="w-20 h-20 bg-accent rounded-full flex items-center justify-center mb-4">
             <i data-lucide="user" class="w-10 h-10 text-black"></i>
          </div>
          <h2 id="profile-name" class="text-xl font-bold">Loading...</h2>
          <p id="profile-email" class="text-gray-400">...</p>
        </div>
        <button id="logout-btn" class="w-full mt-4 p-3 rounded-lg bg-red-600 text-white font-bold">Logout</button>
      </div>
    </main>

    <nav class="bottom-nav sticky bottom-0 grid grid-cols-4 items-center text-center py-2 card-bg border-t border-gray-800">
      <a href="#" class="nav-link active" data-page="home-page"><i data-lucide="home" class="mx-auto w-5 h-5"></i><span class="text-[10px]">Home</span></a>
      <a href="#" class="nav-link" data-page="wallet-page"><i data-lucide="wallet" class="mx-auto w-5 h-5"></i><span class="text-[10px]">Wallet</span></a>
      <a href="#" class="nav-link" data-page="refer-page"><i data-lucide="users" class="mx-auto w-5 h-5"></i><span class="text-[10px]">Refer</span></a>
      <a href="#" class="nav-link" data-page="profile-page"><i data-lucide="user" class="mx-auto w-5 h-5"></i><span class="text-[10px]">Profile</span></a>
    </nav>
  </div>

  <div id="custom-alert" class="hidden fixed inset-0 bg-black bg-opacity-70 flex items-center justify-center z-[100] p-4">
    <div class="bg-gray-800 rounded-lg p-6 w-full max-w-xs text-center border border-accent">
      <p id="alert-message" class="mb-4 font-medium text-sm"></p>
      <button id="alert-ok-btn" class="btn-accent px-8 py-2 rounded-lg text-sm">OK</button>
    </div>
  </div>

  <script type="module">
    const firebaseConfig = {
      apiKey: "AIzaSyAmdLOFis_tiDhikwdjdeB5zYpyDQv2AMU",
      authDomain: "whatch-video.firebaseapp.com",
      databaseURL: "https://whatch-video-default-rtdb.firebaseio.com",
      projectId: "whatch-video",
      storageBucket: "whatch-video.firebasestorage.app",
      messagingSenderId: "609134272156",
      appId: "1:609134272156:web:854775ca1fd93aacae1759",
      measurementId: "G-0F94ER8WYC"
    };

    import { initializeApp } from "https://www.gstatic.com/firebasejs/9.23.0/firebase-app.js";
    import { getAuth, onAuthStateChanged, createUserWithEmailAndPassword, signInWithEmailAndPassword, signOut, updateProfile } from "https://www.gstatic.com/firebasejs/9.23.0/firebase-auth.js";
    import { getFirestore, doc, setDoc, getDoc, updateDoc, collection, addDoc, serverTimestamp, query, where, getDocs, orderBy, limit, deleteDoc } from "https://www.gstatic.com/firebasejs/9.23.0/firebase-firestore.js";

    const app = initializeApp(firebaseConfig);
    const auth = getAuth(app);
    const db = getFirestore(app);

    let currentUser = null;
    let userData = null;
    let appConfig = { minWithdrawal: 5000, dailyAdLimit: 15 };

    const loader = document.getElementById('loader');
    const timerModal = document.getElementById('timer-modal');
    const countdownDisplay = document.getElementById('countdown-display');

    async function handleAuthStateChange(user) {
      if (user) {
        currentUser = user;
        showLoader(true);
        await fetchUserData();
        updateUI();
        showMainPage('app-container');
        navigateTo('home-page');
        showLoader(false);
      } else {
        showMainPage('auth-section');
      }
    }

    async function fetchUserData() {
      const userRef = doc(db, "users", currentUser.uid);
      const snap = await getDoc(userRef);
      if (snap.exists()) {
        userData = snap.data();
      } else {
        userData = {
          uid: currentUser.uid,
          name: currentUser.displayName || "User",
          email: currentUser.email,
          balance: 50,
          referralCode: Math.random().toString(36).substring(2, 8).toUpperCase(),
          dailyAdCount: 0,
          lastAdWatchDate: new Date().toISOString().split('T')[0]
        };
        await setDoc(userRef, userData);
      }
    }

    function updateUI() {
      if (!userData) return;
      document.getElementById('coin-balance').textContent = userData.balance;
      document.getElementById('wallet-coin-balance').textContent = userData.balance;
      document.getElementById('profile-name').textContent = userData.name;
      document.getElementById('profile-email').textContent = userData.email;
      document.getElementById('referral-code').textContent = userData.referralCode;
    }

    window.onload = async () => {
      lucide.createIcons();
      setupEventListeners();
      onAuthStateChanged(auth, handleAuthStateChange);
    };

    window.visitWebsite = async function(url, seconds) {
      window.open(url, '_blank');
      timerModal.classList.remove('hidden');
      let timeLeft = seconds;
      countdownDisplay.textContent = timeLeft;
      const interval = setInterval(async () => {
        timeLeft--;
        countdownDisplay.textContent = timeLeft;
        if (timeLeft <= 0) {
          clearInterval(interval);
          timerModal.classList.add('hidden');
          await addReward(50);
        }
      }, 1000);
    }

    async function addReward(reward) {
      const userRef = doc(db, "users", currentUser.uid);
      const newBalance = (userData.balance || 0) + reward;
      await updateDoc(userRef, { balance: newBalance });
      userData.balance = newBalance;
      updateUI();
      showAlert(`অভিনন্দন! আপনি ${reward} কয়েন পেয়েছেন।`);
    }

    // Updated Claim Reward for new SDK
    window.claimReward = async (type) => {
      if (typeof window.show_10590446 === 'function') {
        showLoader(true);
        try {
          await window.show_10590446();
          await addReward(50);
        } catch (e) {
          showAlert("অ্যাড লোড করতে সমস্যা হয়েছে।");
        } finally {
          showLoader(false);
        }
      }
    };

    function navigateTo(pageId) {
      document.querySelectorAll(".sub-page").forEach(p => p.classList.remove("active"));
      document.getElementById(pageId).classList.add("active");
      document.querySelectorAll(".nav-link").forEach(link => {
        link.classList.remove("active", "text-accent");
        if (link.dataset.page === pageId) link.classList.add("active", "text-accent");
      });
    }

    function showMainPage(id) {
      document.querySelectorAll('.main-page').forEach(p => p.classList.remove('active'));
      document.getElementById(id).classList.add('active');
    }

    function setupEventListeners() {
      document.getElementById('login-btn').onclick = async () => {
        const email = document.getElementById('login-email').value;
        const pass = document.getElementById('login-password').value;
        showLoader(true);
        try { await signInWithEmailAndPassword(auth, email, pass); }
        catch (e) { showAlert("Login Failed"); }
        showLoader(false);
      };
      
      document.getElementById('signup-btn').onclick = async () => {
        const name = document.getElementById('signup-name').value;
        const email = document.getElementById('signup-email').value;
        const pass = document.getElementById('signup-password').value;
        showLoader(true);
        try {
          const res = await createUserWithEmailAndPassword(auth, email, pass);
          await updateProfile(res.user, { displayName: name });
        } catch (e) { showAlert("Signup Failed"); }
        showLoader(false);
      };

      document.getElementById('logout-btn').onclick = () => signOut(auth);
      document.getElementById('show-signup').onclick = () => {
        document.getElementById('login-view').classList.add('hidden');
        document.getElementById('signup-view').classList.remove('hidden');
      };
      document.getElementById('show-login').onclick = () => {
        document.getElementById('signup-view').classList.add('hidden');
        document.getElementById('login-view').classList.remove('hidden');
      };
      document.querySelectorAll('.nav-link').forEach(l => {
        l.onclick = (e) => { e.preventDefault(); navigateTo(l.dataset.page); };
      });
    }

    function showLoader(s) { loader.classList.toggle('hidden', !s); }
    function showAlert(m) {
      document.getElementById('alert-message').textContent = m;
      document.getElementById('custom-alert').classList.remove('hidden');
      document.getElementById('alert-ok-btn').onclick = () => document.getElementById('custom-alert').classList.add('hidden');
    }
  </script>
</body>
</html>
