# incomeads-website
online place income 5%
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Ads Business Dashboard</title>
    <!-- Google Fonts & FontAwesome -->
    <link href="https://googleapis.com" rel="stylesheet">
    <link rel="stylesheet" href="https://cloudflare.com">
    
    <style>
        :root { --primary: #2563eb; --dark: #0f172a; --light: #f8fafc; --success: #22c55e; --danger: #ef4444; }
        body { font-family: 'Inter', sans-serif; background: var(--light); color: var(--dark); margin: 0; padding-bottom: 50px; }
        
        /* Navigation */
        .navbar { background: white; padding: 15px 5%; display: flex; justify-content: space-between; align-items: center; box-shadow: 0 2px 10px rgba(0,0,0,0.05); }
        .logo { font-size: 22px; font-weight: bold; color: var(--primary); display: flex; align-items: center; gap: 10px; }

        /* Dashboard Stats */
        .container { max-width: 1200px; margin: 30px auto; padding: 0 20px; }
        .stats-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(280px, 1fr)); gap: 20px; margin-bottom: 40px; }
        .stat-card { background: white; padding: 25px; border-radius: 16px; box-shadow: 0 4px 6px -1px rgba(0,0,0,0.05); transition: 0.3s; border: 1px solid #e2e8f0; }
        .stat-card:hover { transform: translateY(-5px); }
        .stat-card i { font-size: 24px; color: var(--primary); margin-bottom: 15px; }
        .stat-card h3 { font-size: 14px; color: #64748b; margin: 0; text-transform: uppercase; letter-spacing: 1px; }
        .stat-card p { font-size: 28px; font-weight: 700; margin: 10px 0 0; }

        /* Action Sections */
        .grid-2 { display: grid; grid-template-columns: 1fr 1fr; gap: 30px; }
        @media (max-width: 768px) { .grid-2 { grid-template-columns: 1fr; } }
        .card { background: white; padding: 30px; border-radius: 16px; box-shadow: 0 4px 6px rgba(0,0,0,0.05); }
        h2 { margin-top: 0; font-size: 20px; display: flex; align-items: center; gap: 10px; }

        /* Forms & Buttons */
        .input-group { margin-bottom: 20px; }
        label { display: block; margin-bottom: 8px; font-weight: 600; font-size: 14px; }
        input, select, textarea { width: 100%; padding: 12px; border: 1px solid #e2e8f0; border-radius: 8px; font-size: 15px; box-sizing: border-box; }
        .crypto-address { background: #f1f5f9; padding: 10px; border-radius: 8px; font-family: monospace; font-size: 13px; color: var(--primary); margin: 10px 0; border: 1px dashed var(--primary); }
        
        .btn { width: 100%; padding: 14px; border: none; border-radius: 8px; cursor: pointer; font-weight: 600; font-size: 16px; transition: 0.3s; }
        .btn-primary { background: var(--primary); color: white; }
        .btn-success { background: var(--success); color: white; }
        .btn-danger { background: var(--danger); color: white; }
        .btn:hover { opacity: 0.9; }

        /* Status Tags */
        .tag { padding: 4px 10px; border-radius: 20px; font-size: 12px; font-weight: bold; }
        .tag-pending { background: #fef3c7; color: #92400e; }
    </style>
</head>
<body>

    <nav class="navbar">
        <div class="logo"><i class="fas fa-globe"></i> ADS GLOBAL</div>
        <div class="user-menu">
            <span id="userEmail">Loading...</span>
            <button onclick="logout()" style="margin-left:15px; cursor:pointer; border:none; background:none; color:var(--danger)"><i class="fas fa-sign-out-alt"></i></button>
        </div>
    </nav>

    <div class="container">
        <!-- Live Stats -->
        <div class="stats-grid">
            <div class="stat-card">
                <i class="fas fa-wallet"></i>
                <h3>Main Balance</h3>
                <p id="balance">$0.00</p>
            </div>
            <div class="stat-card">
                <i class="fas fa-chart-line"></i>
                <h3>Today's Earning</h3>
                <p id="todayEarn" style="color:var(--success)">+$0.00</p>
            </div>
            <div class="stat-card">
                <i class="fas fa-paper-plane"></i>
                <h3>Ads Published</h3>
                <p id="totalAds">0</p>
            </div>
        </div>

        <div class="grid-2">
            <!-- Deposit Section -->
            <div class="card">
                <h2><i class="fab fa-bitcoin"></i> Deposit Crypto</h2>
                <p style="font-size:14px; color:#64748b;">Send USDT (TRC20) to the address below:</p>
                <div class="crypto-address" id="walletAddr">TYourWalletAddressExample123456</div>
                
                <div class="input-group">
                    <label>Transaction ID (TXID)</label>
                    <input type="text" id="txid" placeholder="Paste your transaction hash here">
                </div>
                <div class="input-group">
                    <label>Amount (USDT)</label>
                    <input type="number" id="depAmount" placeholder="Min 10 USDT">
                </div>
                <button class="btn btn-success" onclick="submitDeposit()">Submit Deposit</button>
            </div>

            <!-- Withdraw Section -->
            <div class="card">
                <h2><i class="fas fa-arrow-up-right-from-square"></i> Withdrawal</h2>
                <div class="input-group">
                    <label>Your Crypto Address (USDT TRC20)</label>
                    <input type="text" id="withdrawAddr" placeholder="Enter your wallet address">
                </div>
                <div class="input-group">
                    <label>Withdraw Amount</label>
                    <input type="number" id="withdrawAmount" placeholder="Max: $0.00">
                </div>
                <button class="btn btn-danger" onclick="submitWithdraw()">Withdraw Funds</button>
            </div>
        </div>

        <!-- Messaging / Support -->
        <div class="card" style="margin-top:30px;">
            <h2><i class="fas fa-comments"></i> Contact Admin / Support</h2>
            <textarea id="supportMsg" rows="3" placeholder="Type your message here..."></textarea>
            <button class="btn btn-primary" style="margin-top:10px; width:auto;" onclick="sendMessage()">Send Message</button>
        </div>
    </div>

    <!-- Supabase Integration Script -->
    <script src="https://jsdelivr.net"></script>
    <script>
        // Supabase Configuration (Free alternative to Firebase)
        const supabaseUrl = 'YOUR_SUPABASE_URL';
        const supabaseKey = 'YOUR_SUPABASE_ANON_KEY';
        const supabase = supabase.createClient(supabaseUrl, supabaseKey);

        // UI Functions
        function submitDeposit() {
            const txid = document.getElementById('txid').value;
            const amount = document.getElementById('depAmount').value;
            if(!txid || !amount) return alert("Please fill all fields!");
            alert("Deposit request submitted! Admin will verify TXID: " + txid);
        }

        function submitWithdraw() {
            alert("Withdrawal request received. It will be processed within 24 hours.");
        }

        function sendMessage() {
            const msg = document.getElementById('supportMsg').value;
            if(msg) alert("Message sent to admin: " + msg);
        }

        // Initialize Data
        document.getElementById('userEmail').innerText = "user@example.com";
    </script>
</body>
</html>
