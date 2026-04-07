income-website
online place real money income 5%
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Global Ads Business | Crypto Dashboard</title>
    <script src="https://jsdelivr.net"></script>
    <link href="https://googleapis.com" rel="stylesheet">
    <link rel="stylesheet" href="https://cloudflare.com">
    <style>
        :root { --primary: #2563eb; --success: #22c55e; --danger: #ef4444; --dark: #0f172a; --bg: #f8fafc; }
        body { font-family: 'Inter', sans-serif; background: var(--bg); margin: 0; color: var(--dark); }
        .navbar { background: white; padding: 15px 5%; display: flex; justify-content: space-between; align-items: center; box-shadow: 0 2px 10px rgba(0,0,0,0.05); }
        .logo { font-size: 24px; font-weight: bold; color: var(--primary); }
        .container { max-width: 1100px; margin: 30px auto; padding: 0 20px; }
        .stats-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(250px, 1fr)); gap: 20px; margin-bottom: 30px; }
        .card { background: white; padding: 25px; border-radius: 15px; box-shadow: 0 4px 6px rgba(0,0,0,0.05); border: 1px solid #e2e8f0; }
        .stat-card i { font-size: 28px; color: var(--primary); margin-bottom: 15px; }
        .stat-card h3 { font-size: 14px; color: #64748b; margin: 0; text-transform: uppercase; }
        .stat-card p { font-size: 30px; font-weight: 700; margin: 10px 0 0; }
        .grid-2 { display: grid; grid-template-columns: 1fr 1fr; gap: 25px; }
        @media (max-width: 768px) { .grid-2 { grid-template-columns: 1fr; } }
        input, select { width: 100%; padding: 12px; margin: 10px 0; border: 1px solid #e2e8f0; border-radius: 8px; box-sizing: border-box; }
        .btn { width: 100%; padding: 14px; border: none; border-radius: 8px; cursor: pointer; font-weight: 600; transition: 0.3s; }
        .btn-primary { background: var(--primary); color: white; }
        .btn-success { background: var(--success); color: white; }
        .crypto-box { background: #f1f5f9; padding: 10px; border-radius: 8px; border: 1px dashed var(--primary); font-family: monospace; text-align: center; margin: 15px 0; }
    </style>
</head>
<body>

    <nav class="navbar">
        <div class="logo"><i class="fas fa-chart-line"></i> INCOME ADS</div>
        <div id="authButtons">
            <button class="btn" onclick="login()" style="background:var(--primary); color:white; padding:8px 20px;">Login / Sign Up</button>
        </div>
    </nav>

    <div class="container">
        <!-- Dashboard Stats -->
        <div class="stats-grid">
            <div class="card stat-card">
                <i class="fas fa-wallet"></i>
                <h3>Total Balance</h3>
                <p id="balance">$0.00</p>
            </div>
            <div class="card stat-card">
                <i class="fas fa-hand-holding-usd"></i>
                <h3>Today's Profit</h3>
                <p id="profit" style="color:var(--success)">+$0.00</p>
            </div>
            <div class="card stat-card">
                <i class="fas fa-ad"></i>
                <h3>Ads Running</h3>
                <p id="adsCount">0</p>
            </div>
        </div>

        <div class="grid-2">
            <!-- Deposit Section -->
            <div class="card">
                <h2><i class="fab fa-ethereum"></i> Deposit USDT</h2>
                <p style="font-size:14px; color:#64748b;">Network: <b>TRC20</b></p>
                <div class="crypto-box">TYourWalletAddressExample123456</div>
                <input type="number" id="depAmount" placeholder="Amount to Deposit">
                <input type="text" id="txid" placeholder="Transaction Hash (TXID)">
                <button class="btn btn-success" onclick="handleDeposit()">Submit Deposit</button>
            </div>

            <!-- Withdrawal Section -->
            <div class="card">
                <h2><i class="fas fa-university"></i> Withdrawal</h2>
                <input type="text" id="wAddress" placeholder="Your USDT TRC20 Address">
                <input type="number" id="wAmount" placeholder="Withdrawal Amount">
                <button class="btn btn-primary" onclick="handleWithdraw()" style="background:var(--danger)">Withdraw Now</button>
            </div>
        </div>
    </div>

    <script>
        // আপনার Supabase তথ্য এখানে বসান
        const supabaseUrl = 'https://supabase.co';
        const supabaseKey = 'eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZSIsInJlZiI6ImtxY3d2eHZidWl4cGpvenlqcmxqIiwicm9sZSI6ImFub24iLCJpYXQiOjE3NzU1NTQzNjQsImV4cCI6MjA5MTEzMDM2NH0.y2NwNdYdvt0bpPav4QJSCYQg1u_COHWwLJp3qJ6zXrE;
        const supabase = supabase.createClient(supabaseUrl, supabaseKey);

        async function login() {
            const email = prompt("Enter Email:");
            const password = prompt("Enter Password:");
            if(!email || !password) return;

            const { data, error } = await supabase.auth.signInWithPassword({ email, password });
            if (error) {
                // ইউজার না থাকলে নতুন অ্যাকাউন্ট তৈরি করবে
                const { error: signUpError } = await supabase.auth.signUp({ email, password });
                if (signUpError) alert(signUpError.message);
                else alert("Account created! Please check email or login again.");
            } else {
                alert("Logged in successfully!");
                location.reload();
            }
        }

        async function handleDeposit() {
            const amount = document.getElementById('depAmount').value;
            const txid = document.getElementById('txid').value;
            const { data: { user } } = await supabase.auth.getUser();

            if(!user) return alert("Please Login First!");
            if(!amount || !txid) return alert("Please fill all fields!");

            const { error } = await supabase.from('transactions').insert([
                { user_email: user.email, amount: amount, txid: txid, type: 'deposit', status: 'pending' }
            ]);

            if(!error) alert("Deposit request sent! Admin will verify.");
            else alert(error.message);
        }

        // পেজ লোড হলে ইউজার চেক করা
        window.onload = async () => {
            const { data: { user } } = await supabase.auth.getUser();
            if(user) {
                document.getElementById('authButtons').innerHTML = `<span>${user.email}</span> <button onclick="supabase.auth.signOut().then(()=>location.reload())" style="color:red; border:none; background:none; cursor:pointer;">Logout</button>`;
            }
        }
    </script>
</body>
</html>
