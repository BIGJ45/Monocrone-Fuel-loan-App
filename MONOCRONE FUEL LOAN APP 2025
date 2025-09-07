<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Monocrone Fuel Loan App</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Inter', sans-serif;
        }
    </style>
</head>
<body class="bg-gray-100 min-h-screen">
    <!-- Main App Container -->
    <div id="app" class="max-w-4xl mx-auto p-4 sm:p-6 lg:p-8">
        <!-- Header -->
        <header class="p-4 sm:p-6 lg:p-8 bg-white shadow-md rounded-xl flex justify-between items-center mb-6">
            <div class="flex-grow">
                <h1 class="text-3xl sm:text-4xl font-extrabold text-green-600 tracking-tight">Monocrone</h1>
                <p class="text-gray-500 mt-1">Your partner in fuel finance.</p>
            </div>
            <button id="financial-hub-btn" class="bg-gray-200 text-gray-700 p-2 rounded-full hover:bg-gray-300 transition-colors" title="Financial Hub">
                <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8c-2.21 0-4 1.79-4 4s1.79 4 4 4 4-1.79 4-4-1.79-4-4-4zm-8.25-1.25a.75.75 0 010 1.5H3.75a.75.75 0 010-1.5zM12 1.5a.75.75 0 01.75.75V3a.75.75 0 01-1.5 0V2.25A.75.75 0 0112 1.5zm8.25 5.25a.75.75 0 010 1.5H20.25a.75.75 0 010-1.5zM18.196 2.304a.75.75 0 01.75.75v1.5a.75.75 0 01-1.5 0v-1.5a.75.75 0 01.75-.75zM5.804 2.304a.75.75 0 01.75.75v1.5a.75.75 0 01-1.5 0v-1.5a.75.75 0 01.75-.75zM19.5 12a.75.75 0 01-.75.75h-1.5a.75.75 0 010-1.5h1.5a.75.75 0 01.75.75zM2.25 12a.75.75 0 01.75.75h1.5a.75.75 0 010-1.5H3a.75.75 0 01-.75.75zm13.196 11.196a.75.75 0 01-.75-.75v-1.5a.75.75 0 011.5 0v1.5a.75.75 0 01-.75.75zM8.804 23.196a.75.75 0 01-.75-.75v-1.5a.75.75 0 011.5 0v1.5a.75.75 0 01-.75.75zM12 22.5a.75.75 0 01-.75-.75v-1.5a.75.75 0 011.5 0v1.5a.75.75 0 01-.75.75zM5.804 21.696a.75.75 0 01-.75-.75v-1.5a.75.75 0 011.5 0v1.5a.75.75 0 01-.75.75z" />
                </svg>
            </button>
        </header>

        <!-- Main Content View -->
        <div id="main-content"></div>
    </div>

    <!-- Firebase SDKs -->
    <script type="module">
        import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
        import { getAuth, signInAnonymously, signInWithCustomToken } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";
        import { getFirestore, doc, onSnapshot, collection, query, addDoc, serverTimestamp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";

        // Global variables provided by the canvas environment
        const appId = typeof __app_id !== 'undefined' ? __app_id : 'default-app-id';
        const firebaseConfig = JSON.parse(typeof __firebase_config !== 'undefined' ? __firebase_config : '{}');
        const initialAuthToken = typeof __initial_auth_token !== 'undefined' ? __initial_auth_token : null;

        // Initialize Firebase
        const app = initializeApp(firebaseConfig);
        const db = getFirestore(app);
        const auth = getAuth(app);

        let user = null;
        let userData = null;
        let currentView = 'dashboard';

        const mainContentDiv = document.getElementById('main-content');
        const financialHubBtn = document.getElementById('financial-hub-btn');

        // Helper functions
        const getCurrencySymbol = (currency) => {
            switch (currency) {
                case 'UGX': return 'UGX';
                case 'USD': return '$';
                default: return 'KES';
            }
        };

        const getProfileDocPath = (uid) => `artifacts/${appId}/users/${uid}/profile/data`;
        const getLoansCollectionPath = (uid) => `artifacts/${appId}/users/${uid}/loans`;

        // Render functions for each view
        const renderDashboard = () => {
            mainContentDiv.innerHTML = `
                <div class="p-4 sm:p-6 lg:p-8 space-y-6 flex flex-col items-center">
                    <div class="bg-white rounded-xl shadow-lg p-6 w-full max-w-sm sm:max-w-md lg:max-w-xl">
                        <div class="flex justify-between items-center mb-4">
                            <h2 class="text-2xl font-bold text-gray-800">Hi, ${userData?.name || 'User'}!</h2>
                            <div class="flex items-center space-x-2">
                                <span class="text-sm text-gray-500">User ID:</span>
                                <span class="text-sm font-mono text-gray-700">${user.uid}</span>
                            </div>
                        </div>
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                            <div class="bg-gray-50 p-4 rounded-lg shadow-sm">
                                <h3 class="text-sm font-semibold text-gray-600 mb-1">Credit Score</h3>
                                <p class="text-3xl font-bold text-gray-900">${userData?.creditScore || 'N/A'}</p>
                            </div>
                            <div class="bg-gray-50 p-4 rounded-lg shadow-sm">
                                <h3 class="text-sm font-semibold text-gray-600 mb-1">Available Credit</h3>
                                <p class="text-3xl font-bold text-gray-900">${getCurrencySymbol(userData?.currency)} ${userData?.availableCredit?.toFixed(2) || '0.00'}</p>
                            </div>
                        </div>
                    </div>

                    <div class="w-full max-w-sm sm:max-w-md lg:max-w-xl">
                        <button id="request-loan-btn" class="w-full bg-green-500 text-white font-bold py-4 px-6 rounded-xl shadow-lg hover:bg-green-600 transition-colors duration-300 transform hover:scale-105">
                            Request a Fuel Loan
                        </button>
                    </div>

                    <div class="bg-white rounded-xl shadow-lg p-6 w-full max-w-sm sm:max-w-md lg:max-w-xl">
                        <div class="flex justify-between items-center mb-4">
                            <h3 class="text-xl font-bold text-gray-800">Recent Activity</h3>
                            <button id="loan-history-btn" class="text-sm text-green-600 hover:text-green-700 font-medium transition-colors">
                                See All
                            </button>
                        </div>
                        <div id="recent-loans-list" class="space-y-4"></div>
                    </div>
                </div>
            `;

            const recentLoansList = document.getElementById('recent-loans-list');
            if (userData?.recentLoans?.slice(0, 3).length > 0) {
                userData.recentLoans.slice(0, 3).forEach(loan => {
                    const loanDiv = document.createElement('div');
                    loanDiv.className = 'bg-gray-100 p-4 rounded-lg';
                    loanDiv.innerHTML = `
                        <div class="flex justify-between items-center mb-1">
                            <span class="font-semibold text-gray-700">Loan #${loan.id.slice(0, 8)}</span>
                            <span class="text-sm font-medium ${loan.status === 'Paid' ? 'text-green-600' : 'text-yellow-600'}">
                                ${loan.status}
                            </span>
                        </div>
                        <div class="flex justify-between items-center text-gray-500">
                            <span class="text-sm">Amount: ${getCurrencySymbol(loan.currency)} ${loan.amount.toFixed(2)}</span>
                            <span class="text-sm">Due: ${loan.dueDate}</span>
                        </div>
                    `;
                    recentLoansList.appendChild(loanDiv);
                });
            } else {
                recentLoansList.innerHTML = `<p class="text-gray-500 text-center">No recent loan activity.</p>`;
            }

            document.getElementById('request-loan-btn').onclick = () => {
                currentView = 'requestLoan';
                renderApp();
            };
            document.getElementById('loan-history-btn').onclick = () => {
                currentView = 'loanHistory';
                renderApp();
            };
        };

        const renderRequestLoan = () => {
            const loanOptions = {
                'KES': [100, 200, 500, 1000],
                'UGX': [5000, 10000, 20000, 50000],
                'USD': [1, 2, 5, 10]
            };

            mainContentDiv.innerHTML = `
                <div class="p-4 sm:p-6 lg:p-8 space-y-6 flex flex-col items-center">
                    <div class="w-full max-w-sm sm:max-w-md lg:max-w-xl flex items-center mb-4">
                        <button id="back-btn" class="p-2 rounded-full text-gray-600 hover:bg-gray-200 transition-colors">
                            <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 19l-7-7m0 0l7-7m-7 7h18" />
                            </svg>
                        </button>
                        <h2 class="flex-grow text-center text-2xl font-bold text-gray-800">Request Loan</h2>
                    </div>
                    
                    <div class="bg-white rounded-xl shadow-lg p-6 w-full max-w-sm sm:max-w-md lg:max-w-xl text-center">
                        <p class="text-lg text-gray-600 mb-2">Available Credit: <span class="font-bold text-green-600">${getCurrencySymbol(userData?.currency)} ${userData?.availableCredit?.toFixed(2) || '0.00'}</span></p>
                        
                        <h3 class="text-lg font-semibold text-gray-800 mt-4 mb-2">Select Currency</h3>
                        <div class="mb-4">
                            <select id="currency-select" class="w-full px-4 py-3 rounded-lg border-2 border-gray-300 focus:outline-none focus:ring-2 focus:ring-green-500 text-center text-lg">
                                <option value="KES">KES (Kenyan Shilling)</option>
                                <option value="UGX">UGX (Ugandan Shilling)</option>
                                <option value="USD">USD (US Dollar)</option>
                            </select>
                        </div>
                        <h3 class="text-lg font-semibold text-gray-800 mt-4 mb-2">Select Loan Amount</h3>
                        <div id="loan-options" class="flex flex-wrap justify-center gap-2 mb-6"></div>
                        <div class="mb-6">
                            <label class="block text-gray-700 font-semibold mb-2" for="amount-input">Or Enter Custom Amount:</label>
                            <input id="amount-input" type="number" value="100" min="1" max="${userData?.availableCredit || 1000}" class="w-full px-4 py-3 rounded-lg border-2 border-gray-300 focus:outline-none focus:ring-2 focus:ring-green-500 text-center text-lg" />
                        </div>
                        <button id="request-loan-submit" class="w-full bg-green-500 text-white font-bold py-4 px-6 rounded-xl shadow-lg hover:bg-green-600 transition-colors duration-300 transform hover:scale-105 disabled:bg-gray-400 disabled:transform-none">
                            Request Loan
                        </button>
                    </div>
                </div>
            `;
            
            document.getElementById('back-btn').onclick = () => {
                currentView = 'dashboard';
                renderApp();
            };

            const currencySelect = document.getElementById('currency-select');
            const loanOptionsDiv = document.getElementById('loan-options');
            const amountInput = document.getElementById('amount-input');
            const submitBtn = document.getElementById('request-loan-submit');

            const updateLoanOptions = (currency) => {
                loanOptionsDiv.innerHTML = '';
                loanOptions[currency]?.forEach(option => {
                    const btn = document.createElement('button');
                    btn.className = `p-3 rounded-lg font-semibold transition-colors duration-200 bg-gray-200 text-gray-700 hover:bg-gray-300`;
                    btn.textContent = `${getCurrencySymbol(currency)} ${option}`;
                    btn.onclick = () => {
                        amountInput.value = option;
                        Array.from(loanOptionsDiv.children).forEach(b => b.classList.remove('bg-green-500', 'text-white'));
                        btn.classList.add('bg-green-500', 'text-white');
                    };
                    loanOptionsDiv.appendChild(btn);
                });
                amountInput.value = loanOptions[currency][0];
                if (loanOptionsDiv.children.length > 0) {
                    loanOptionsDiv.children[0].classList.add('bg-green-500', 'text-white');
                }
            };
            
            currencySelect.onchange = (e) => updateLoanOptions(e.target.value);
            updateLoanOptions(currencySelect.value);

            submitBtn.onclick = async () => {
                submitBtn.disabled = true;
                submitBtn.textContent = 'Processing...';

                const amount = Number(amountInput.value);
                const currency = currencySelect.value;
                const dueDate = new Date();
                dueDate.setDate(dueDate.getDate() + 7);

                try {
                    const docRef = await addDoc(collection(db, getLoansCollectionPath(user.uid)), {
                        amount: amount,
                        currency: currency,
                        status: 'Pending',
                        createdAt: serverTimestamp(),
                        dueDate: dueDate.toISOString().slice(0, 10),
                    });
                    currentView = 'loanConfirmation';
                    renderApp({ id: docRef.id, amount, currency, dueDate: dueDate.toISOString().slice(0, 10) });
                } catch (e) {
                    console.error("Error adding loan request: ", e);
                    submitBtn.disabled = false;
                    submitBtn.textContent = 'Request Loan';
                }
            };
        };

        const renderLoanConfirmation = (loanDetails) => {
            mainContentDiv.innerHTML = `
                <div class="p-4 sm:p-6 lg:p-8 space-y-6 flex flex-col items-center text-center">
                    <div class="w-full max-w-sm sm:max-w-md lg:max-w-xl flex items-center justify-center mb-4">
                        <h2 class="text-2xl font-bold text-gray-800">Loan Confirmed</h2>
                    </div>
                    <div class="bg-white rounded-xl shadow-lg p-6 w-full max-w-sm sm:max-w-md lg:max-w-xl">
                        <svg xmlns="http://www.w3.org/2000/svg" class="h-16 w-16 text-green-500 mx-auto mb-4" viewBox="0 0 20 20" fill="currentColor">
                            <path fill-rule="evenodd" d="M10 18a8 8 0 100-16 8 8 0 000 16zm3.707-9.293a1 1 0 00-1.414-1.414L9 10.586 7.707 9.293a1 1 0 00-1.414 1.414l2 2a1 1 0 001.414 0l4-4z" clip-rule="evenodd" />
                        </svg>
                        <h3 class="text-xl font-bold text-gray-800 mb-2">Success! Your loan has been approved.</h3>
                        <p class="text-gray-600 mb-4">The funds have been sent to your mobile money account.</p>
                        <div class="space-y-2 text-left">
                            <p class="text-gray-700"><strong>Amount:</strong> ${getCurrencySymbol(loanDetails.currency)} ${loanDetails.amount.toFixed(2)}</p>
                            <p class="text-gray-700"><strong>Due Date:</strong> ${loanDetails.dueDate}</p>
                            <p class="text-gray-700"><strong>Transaction ID:</strong> ${loanDetails.id.slice(0, 12)}...</p>
                        </div>
                    </div>
                    <button id="back-to-dashboard-btn" class="w-full max-w-sm sm:max-w-md lg:max-w-xl bg-green-500 text-white font-bold py-3 px-6 rounded-xl shadow-lg hover:bg-green-600 transition-colors duration-300">
                        Back to Dashboard
                    </button>
                </div>
            `;
            document.getElementById('back-to-dashboard-btn').onclick = () => {
                currentView = 'dashboard';
                renderApp();
            };
        };

        const renderLoanHistory = () => {
            mainContentDiv.innerHTML = `
                <div class="p-4 sm:p-6 lg:p-8 space-y-6 flex flex-col items-center">
                    <div class="w-full max-w-sm sm:max-w-md lg:max-w-xl flex items-center mb-4">
                        <button id="back-btn" class="p-2 rounded-full text-gray-600 hover:bg-gray-200 transition-colors">
                            <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 19l-7-7m0 0l7-7m-7 7h18" />
                            </svg>
                        </button>
                        <h2 class="flex-grow text-center text-2xl font-bold text-gray-800">Loan History</h2>
                    </div>
                    <div class="bg-white rounded-xl shadow-lg p-6 w-full max-w-sm sm:max-w-md lg:max-w-xl">
                        <h3 class="text-xl font-bold text-gray-800 mb-4">All Loans</h3>
                        <div id="all-loans-list" class="space-y-4"></div>
                    </div>
                </div>
            `;
            document.getElementById('back-btn').onclick = () => {
                currentView = 'dashboard';
                renderApp();
            };
            const allLoansList = document.getElementById('all-loans-list');
            if (userData?.recentLoans?.length > 0) {
                userData.recentLoans.forEach(loan => {
                    const loanDiv = document.createElement('div');
                    loanDiv.className = 'bg-gray-100 p-4 rounded-lg';
                    loanDiv.innerHTML = `
                        <div class="flex justify-between items-center mb-1">
                            <span class="font-semibold text-gray-700">Loan #${loan.id.slice(0, 8)}</span>
                            <span class="text-sm font-medium ${loan.status === 'Paid' ? 'text-green-600' : 'text-yellow-600'}">
                                ${loan.status}
                            </span>
                        </div>
                        <div class="flex justify-between items-center text-gray-500">
                            <span class="text-sm">Amount: ${getCurrencySymbol(loan.currency)} ${loan.amount.toFixed(2)}</span>
                            <span class="text-sm">Due: ${loan.dueDate}</span>
                        </div>
                    `;
                    allLoansList.appendChild(loanDiv);
                });
            } else {
                allLoansList.innerHTML = `<p class="text-gray-500 text-center">No loan history available.</p>`;
            }
        };

        const renderFinancialHub = () => {
            const totalLoans = userData?.recentLoans?.length || 0;
            const totalRepaid = userData?.recentLoans
                ?.filter(loan => loan.status === 'Paid')
                .reduce((sum, loan) => sum + loan.amount, 0) || 0;

            mainContentDiv.innerHTML = `
                <div class="p-4 sm:p-6 lg:p-8 space-y-6 flex flex-col items-center">
                    <div class="w-full max-w-sm sm:max-w-md lg:max-w-xl flex items-center mb-4">
                        <button id="back-btn" class="p-2 rounded-full text-gray-600 hover:bg-gray-200 transition-colors">
                            <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 19l-7-7m0 0l7-7m-7 7h18" />
                            </svg>
                        </button>
                        <h2 class="flex-grow text-center text-2xl font-bold text-gray-800">Financial Hub</h2>
                    </div>
                    <div class="bg-white rounded-xl shadow-lg p-6 w-full max-w-sm sm:max-w-md lg:max-w-xl">
                        <h3 class="text-xl font-bold text-gray-800 mb-4">Your Financial Summary</h3>
                        <div class="grid grid-cols-2 gap-4">
                            <div class="bg-gray-50 p-4 rounded-lg shadow-sm">
                                <p class="text-sm text-gray-600 mb-1">Total Loans Taken</p>
                                <p class="text-2xl font-bold text-gray-900">${totalLoans}</p>
                            </div>
                            <div class="bg-gray-50 p-4 rounded-lg shadow-sm">
                                <p class="text-sm text-gray-600 mb-1">Total Repaid</p>
                                <p class="text-2xl font-bold text-gray-900">${getCurrencySymbol(userData?.currency)} ${totalRepaid.toFixed(2)}</p>
                            </div>
                        </div>
                    </div>
                    <div class="bg-white rounded-xl shadow-lg p-6 w-full max-w-sm sm:max-w-md lg:max-w-xl">
                        <h3 class="text-xl font-bold text-gray-800 mb-4">Tips for a Healthier Financial Life</h3>
                        <ul class="list-disc list-inside space-y-2 text-gray-700">
                            <li>Tip #1: Always pay your loans on time to improve your credit score.</li>
                            <li>Tip #2: Track your daily fuel expenses to better manage your budget.</li>
                            <li>Tip #3: Set aside a small portion of your daily earnings for savings.</li>
                        </ul>
                    </div>
                </div>
            `;
            document.getElementById('back-btn').onclick = () => {
                currentView = 'dashboard';
                renderApp();
            };
        };

        const renderApp = (data = null) => {
            if (!user) {
                mainContentDiv.innerHTML = `<div class="flex justify-center items-center h-96 text-xl font-semibold text-gray-700">Loading...</div>`;
                return;
            }

            switch (currentView) {
                case 'requestLoan':
                    renderRequestLoan();
                    break;
                case 'loanConfirmation':
                    renderLoanConfirmation(data);
                    break;
                case 'loanHistory':
                    renderLoanHistory();
                    break;
                case 'financialHub':
                    renderFinancialHub();
                    break;
                default:
                    renderDashboard();
                    break;
            }
        };

        // Authentication and data listeners
        const init = async () => {
            try {
                if (initialAuthToken) {
                    await signInWithCustomToken(auth, initialAuthToken);
                } else {
                    await signInAnonymously(auth);
                }
            } catch (e) {
                console.error("Firebase authentication failed:", e);
                mainContentDiv.innerHTML = `<div class="flex justify-center items-center h-96 text-xl font-semibold text-gray-700">Authentication failed. Check your Firebase config and security rules.</div>`;
            }

            auth.onAuthStateChanged((currentUser) => {
                if (currentUser) {
                    user = currentUser;
                    const userProfileRef = doc(db, getProfileDocPath(user.uid));
                    const loansRef = collection(db, getLoansCollectionPath(user.uid));
                    
                    onSnapshot(userProfileRef, (docSnap) => {
                        if (docSnap.exists()) {
                            userData = { ...userData, ...docSnap.data() };
                        } else {
                            userData = {
                                name: 'Anonymous',
                                creditScore: 750,
                                availableCredit: 2500.00,
                                currency: 'KES',
                                recentLoans: []
                            };
                            console.log("No user profile data found. Using default.");
                        }
                        renderApp();
                    });

                    onSnapshot(loansRef, (snapshot) => {
                        const loans = [];
                        snapshot.forEach(d => loans.push({ id: d.id, ...d.data() }));
                        loans.sort((a, b) => (b.createdAt?.seconds || 0) - (a.createdAt?.seconds || 0));
                        userData = { ...userData, recentLoans: loans };
                        renderApp();
                    });
                } else {
                    user = null;
                    userData = null;
                    mainContentDiv.innerHTML = `<div class="flex justify-center items-center h-96 text-xl font-semibold text-gray-700">Please sign in to view the app.</div>`;
                }
            });
        };
        
        financialHubBtn.onclick = () => {
            currentView = 'financialHub';
            renderApp();
        };

        init();
    </script>
</body>
</html>

