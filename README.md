# AnthonAuth.GitHub.io<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Anthony Authorities | Secure Vault System</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css" rel="stylesheet">
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;700;900&display=swap');
        body { font-family: 'Inter', sans-serif; transition: all 0.5s ease; }
        .hidden { display: none !important; }
        .fade-in { animation: fadeIn 0.4s ease-out; }
        @keyframes fadeIn { from { opacity: 0; } to { opacity: 1; } }
        .secure-wipe { animation: wipe 1.5s ease-in-out forwards; }
        @keyframes wipe { 0% { opacity: 0; transform: scale(1.1); } 50% { opacity: 1; transform: scale(1); } 100% { opacity: 0; transform: scale(0.9); } }
    </style>
</head>
<body class="bg-slate-50 overflow-x-hidden">

    <nav class="flex items-center justify-between px-10 py-6 bg-white border-b-2 border-slate-100 shadow-sm fixed top-0 w-full z-40">
        <div class="text-2xl font-black italic tracking-tighter uppercase">
            <i class="fas fa-shield-check text-amber-600 mr-2"></i>Anthony <span class="text-amber-600">Authorities</span>
        </div>
        <div class="space-x-4">
            <button onclick="openModal('login-modal')" class="font-black uppercase text-xs text-slate-500 hover:text-amber-600 transition tracking-widest">Log In</button>
            <button onclick="openModal('signin-modal')" class="px-8 py-3 bg-slate-900 text-white font-black uppercase tracking-widest text-[10px] hover:bg-amber-600 transition shadow-lg">Sign In</button>
        </div>
    </nav>

    <header id="landing-page" class="min-h-screen flex flex-col items-center justify-center text-center px-6 pt-20">
        <div class="mb-4 px-4 py-1 border border-amber-500 text-amber-600 text-[10px] font-black uppercase tracking-[0.4em]">Military Grade Encryption</div>
        <h1 class="text-7xl md:text-9xl font-black uppercase italic leading-none mb-6 tracking-tighter text-slate-900">Digital <br><span class="text-amber-600">Authority</span></h1>
        <p class="text-xl text-slate-500 mb-10 max-w-xl font-medium italic underline decoration-amber-500 decoration-4 underline-offset-8 text-center mx-auto">Private asset management for the elite.</p>
        <button onclick="openModal('signin-modal')" class="px-12 py-6 bg-amber-600 text-white font-black uppercase text-lg shadow-2xl hover:bg-slate-900 transition transform hover:scale-105 active:scale-95">Open New Vault</button>
    </header>

    <div id="login-modal" class="hidden fixed inset-0 bg-slate-900/95 backdrop-blur-xl z-50 flex items-center justify-center p-4">
        <div class="bg-white w-full max-w-md p-12 border-t-8 border-slate-900 shadow-2xl relative fade-in">
            <button onclick="closeModal('login-modal')" class="absolute top-4 right-4 text-slate-300 hover:text-red-500 text-4xl font-light">&times;</button>
            <h2 class="text-4xl font-black uppercase mb-2 italic tracking-tighter">Log In</h2>
            <p class="text-slate-400 text-[10px] font-black uppercase tracking-widest mb-8 italic">Encrypted Authorization Required</p>
            <div class="space-y-4">
                <input id="login-email" type="email" placeholder="Vault Identifier" class="w-full p-4 bg-slate-100 border-none rounded font-bold outline-none focus:ring-2 ring-amber-500">
                <input type="password" placeholder="Access Key" class="w-full p-4 bg-slate-100 border-none rounded font-bold outline-none focus:ring-2 ring-amber-500">
                <button onclick="enterBank('Authorized')" class="w-full py-5 bg-slate-900 text-white font-black uppercase tracking-widest shadow-xl">Decrypt & Access</button>
            </div>
        </div>
    </div>

    <div id="signin-modal" class="hidden fixed inset-0 bg-slate-900/95 backdrop-blur-xl z-50 flex items-center justify-center p-4">
        <div class="bg-white w-full max-w-md p-12 border-t-8 border-amber-600 shadow-2xl relative fade-in">
            <button onclick="closeModal('signin-modal')" class="absolute top-4 right-4 text-slate-300 hover:text-red-500 text-4xl font-light">&times;</button>
            <h2 class="text-4xl font-black uppercase mb-2 italic tracking-tighter">Sign In</h2>
            <p class="text-slate-400 text-[10px] font-black uppercase tracking-widest mb-8 italic">Establish New Authority Identity</p>
            <div class="space-y-4">
                <input id="signin-name" type="text" placeholder="Full Legal Name" class="w-full p-4 bg-slate-100 border-none rounded font-bold outline-none focus:ring-2 ring-amber-500">
                <input id="signin-email" type="email" placeholder="Preferred Email" class="w-full p-4 bg-slate-100 border-none rounded font-bold outline-none focus:ring-2 ring-amber-500">
                <input type="password" placeholder="Secret Access Key" class="w-full p-4 bg-slate-100 border-none rounded font-bold outline-none focus:ring-2 ring-amber-500">
                <button onclick="enterBank('Elite Member')" class="w-full py-5 bg-amber-600 text-white font-black uppercase tracking-widest shadow-xl">Initialize Vault</button>
            </div>
        </div>
    </div>

    <div id="dashboard" class="hidden min-h-screen bg-slate-50 flex flex-col fade-in">
        <nav class="bg-slate-900 text-white px-10 py-5 flex justify-between items-center shadow-2xl">
            <div class="text-2xl font-black tracking-tighter uppercase italic">ANTONY <span class="text-amber-500">AUTHORITIES</span></div>
            <button onclick="initiateLogout()" class="px-6 py-2 bg-red-600 text-[10px] font-black uppercase tracking-[0.2em] rounded shadow-lg hover:bg-red-700 transition active:scale-90">Sign Out</button>
        </nav>

        <div class="max-w-4xl mx-auto mt-20 p-16 bg-white rounded-3xl shadow-[0_35px_60px_-15px_rgba(0,0,0,0.1)] border-b-[16px] border-amber-500 text-center">
            <p id="user-welcome" class="text-amber-600 font-black uppercase tracking-[0.3em] text-[10px] mb-4 italic"></p>
            <p class="text-slate-400 text-xs font-bold uppercase mb-2">Available Assets</p>
            <h2 class="text-8xl font-black italic tracking-tighter text-slate-900 mb-10">$500,000.00</h2>
            <div class="grid grid-cols-2 gap-4">
                <div class="p-4 bg-slate-50 rounded font-black text-[10px] uppercase text-slate-500 tracking-widest border border-slate-100">Status: Encrypted</div>
                <div class="p-4 bg-slate-50 rounded font-black text-[10px] uppercase text-slate-500 tracking-widest border border-slate-100">ID: AUTH-8812</div>
            </div>
        </div>
    </div>

    <div id="logout-screen" class="hidden fixed inset-0 bg-slate-900 z-[100] flex flex-col items-center justify-center text-center p-6">
        <button onclick="location.reload()" class="absolute top-10 right-10 text-white/20 hover:text-white text-4xl">&times;</button>
        <div class="text-amber-500 text-7xl mb-6 secure-pulse"><i class="fas fa-shield-slash"></i></div>
        <h2 class="text-white text-5xl font-black italic uppercase mb-2 tracking-tighter">Goodbye</h2>
        <h3 class="text-amber-500 text-2xl font-black uppercase tracking-widest">Anthony Authorities</h3>
        <p class="text-slate-500 mt-10 font-mono text-xs tracking-widest uppercase">Encryption Session Terminated. Wiping local cache...</p>
    </div>

    <script>
        function openModal(id) { document.getElementById(id).classList.remove('hidden'); }
        function closeModal(id) { document.getElementById(id).classList.add('hidden'); }

        function enterBank(rank) {
            const name = document.getElementById('signin-name').value || "Authority Holder";
            document.getElementById('landing-page').classList.add('hidden');
            document.getElementById('login-modal').classList.add('hidden');
            document.getElementById('signin-modal').classList.add('hidden');
            document.body.classList.add('bg-slate-900');
            
            setTimeout(() => {
                document.getElementById('dashboard').classList.remove('hidden');
                document.getElementById('user-welcome').innerText = rank + ": " + name.toUpperCase();
            }, 300);
        }

        function initiateLogout() {
            document.getElementById('dashboard').classList.add('hidden');
            const logoutScreen = document.getElementById('logout-screen');
            logoutScreen.classList.remove('hidden');
            logoutScreen.classList.add('secure-wipe');

            // Automatic reload after the animation
            setTimeout(() => {
                location.reload();
            }, 2500);
        }
    </script>
</body>
</html>
