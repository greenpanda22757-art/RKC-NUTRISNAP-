<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>RKC NutriSnap</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- React & ReactDOM -->
    <script crossorigin src="https://unpkg.com/react@18/umd/react.production.min.js"></script>
    <script crossorigin src="https://unpkg.com/react-dom@18/umd/react-dom.production.min.js"></script>
    <!-- Babel -->
    <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>
    
    <style>
        body { background-color: #0f172a; color: white; -webkit-tap-highlight-color: transparent; }
        .no-scrollbar::-webkit-scrollbar { display: none; }
        .animate-in { animation: fadeIn 0.5s ease-out; }
        @keyframes fadeIn { from { opacity: 0; transform: translateY(10px); } to { opacity: 1; transform: translateY(0); } }
        /* Safe area for mobile */
        .pb-safe { padding-bottom: env(safe-area-inset-bottom); }
    </style>
</head>
<body>
    <div id="root"></div>

    <script type="text/babel">
        const { useState, useEffect, useRef } = React;

        // --- 1. ICON SYSTEM ---
        const Icon = ({ d, className, onClick }) => (
            <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2" strokeLinecap="round" strokeLinejoin="round" className={className} onClick={onClick}>
                <path d={d} />
            </svg>
        );

        // Icon Paths
        const icons = {
            shield: "M12 22s8-4 8-10V5l-8-3-8 3v7c0 6 8 10 8 10z",
            aperture: "M12 2v20 M2 12h20 M4.93 4.93l14.14 14.14 M19.07 4.93L4.93 19.07",
            leaf: "M11 20A7 7 0 0 1 9.8 6.1C15.5 5 17 4.48 19 2c1 2 2 4.5 1.4 11.1a7 7 0 0 1-9.4 6.9z",
            camera: "M23 19a2 2 0 0 1-2 2H3a2 2 0 0 1-2-2V8a2 2 0 0 1 2-2h4l2-3h6l2 3h4a2 2 0 0 1 2 2z M12 13a4 4 0 1 0 0-8 4 4 0 0 0 0 8",
            upload: "M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4 M17 8l-5-5-5 5 M12 3v12",
            home: "M3 9l9-7 9 7v11a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2z M9 22V12h6v10",
            history: "M3 3v5h5 M3.05 13A9 9 0 1 0 6 5.3L3 8",
            type: "M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z M14 2v6h6 M16 13H8 M16 17H8 M10 9H8",
            menu: "M3 12h18 M3 6h18 M3 18h18",
            close: "M18 6L6 18 M6 6l12 12",
            water: "M12 2.69l5.74 5.74a8 8 0 1 1-11.31 0z",
            plus: "M12 5v14 M5 12h14",
            minus: "M5 12h14",
            sun: "M12 3v1 M12 20v1 M4.22 4.22l.7.7 M19.07 19.07l.7.7 M1 12h1 M20 12h1 M4.22 19.78l.7-.7 M19.07 4.93l.7-.7 M12 17a5 5 0 1 0 0-10 5 5 0 0 0 0 10",
            moon: "M21 12.79A9 9 0 1 1 11.21 3 7 7 0 0 0 21 12.79z",
            trash: "M3 6h18 M19 6v14a2 2 0 0 1-2 2H7a2 2 0 0 1-2-2V6m3 0V4a2 2 0 0 1 2-2h4a2 2 0 0 1 2 2v2",
            edit: "M11 4H4a2 2 0 0 0-2 2v14a2 2 0 0 0 2 2h14a2 2 0 0 0 2-2v-7 M18.5 2.5a2.121 2.121 0 0 1 3 3L12 15l-4 1 1-4 9.5-9.5z",
            logout: "M9 21H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h4 M16 17l5-5-5-5 M21 12H9",
            bell: "M18 8A6 6 0 0 0 6 8c0 7-3 9-3 9h18s-3-2-3-9 M13.73 21a2 2 0 0 1-3.46 0",
            user: "M20 21v-2a4 4 0 0 0-4-4H8a4 4 0 0 0-4 4v2 M12 11a4 4 0 1 0 0-8 4 4 0 0 0 0 8",
            chevronRight: "M9 18l6-6-6-6",
            loader: "M21 12a9 9 0 1 1-6.219-8.56",
            mail: "M4 4h16c1.1 0 2 .9 2 2v12c0 1.1-.9 2-2 2H4c-1.1 0-2-.9-2-2V6c0-1.1.9-2 2-2z M22 6l-10 7L2 6",
            lock: "M19 11H5a2 2 0 0 0-2 2v6a2 2 0 0 0 2 2h14a2 2 0 0 0 2-2v-6a2 2 0 0 0-2-2zm-7-7a4 4 0 0 0-4 4v3h8V8a4 4 0 0 0-4-4z",
            userPlus: "M16 21v-2a4 4 0 0 0-4-4H5a4 4 0 0 0-4 4v2 M8.5 7a4 4 0 1 0 0-8 4 4 0 0 0 0 8 M20 8v6 M23 11h-6",
            alert: "M12 22s8-4 8-10V5l-8-3-8 3v7c0 6 8 10 8 10z",
            activity: "M22 12h-4l-3 9L9 3l-3 9H2",
            zap: "M13 2L3 14h9l-1 8 10-12h-9l1-8z",
            alignLeft: "M17 10H3 M21 6H3 M21 14H3 M17 18H3",
            stop: "M9 9h6v6H9z M12 22a10 10 0 1 0 0-20 10 10 0 0 0 0 20z",
            volume: "M11 5L6 9H2v6h4l5 4V5z M19.07 4.93L15.54 8.46 M15.54 15.54l3.53 3.53"
        };

        // --- COMPONENTS ---
        const BrandLogo = ({ size = "normal" }) => {
            const scale = size === "large" ? 1.5 : 1;
            return (
                <div className="flex flex-col items-center justify-center" style={{ transform: `scale(${scale})` }}>
                    <div className="relative w-12 h-12 flex items-center justify-center">
                        <Icon d={icons.shield} className="w-12 h-12 text-teal-500 fill-teal-900/30 absolute" />
                        <div className="relative z-10 bg-slate-900 rounded-full p-0.5">
                           <Icon d={icons.aperture} className="w-6 h-6 text-orange-400" />
                        </div>
                        <Icon d={icons.leaf} className="w-5 h-5 text-green-500 absolute bottom-2 left-1 z-20 fill-green-500/20" />
                    </div>
                    {size === "large" && (
                         <div className="mt-2 text-center">
                           <h1 className="text-2xl font-black tracking-tight text-white drop-shadow-md">RKC</h1>
                           <p className="text-[10px] uppercase tracking-[0.2em] text-teal-200 font-bold -mt-1">Nutri Snap</p>
                         </div>
                    )}
                </div>
            );
        };

        const MacroRing = ({ label, value, total, color }) => {
            const radius = 28;
            const stroke = 5;
            const normalizedRadius = radius - stroke * 2;
            const circumference = normalizedRadius * 2 * Math.PI;
            const strokeDashoffset = circumference - (Math.min(value / (total || 1), 1) * circumference);
            return (
                <div className="flex flex-col items-center">
                    <div className="relative w-16 h-16 flex items-center justify-center mb-1">
                        <svg height={radius * 2} width={radius * 2} className="-rotate-90">
                            <circle stroke="currentColor" fill="transparent" strokeWidth={stroke} r={normalizedRadius} cx={radius} cy={radius} className="text-slate-800" />
                            <circle stroke="currentColor" fill="transparent" strokeWidth={stroke} strokeDasharray={circumference + ' ' + circumference} style={{ strokeDashoffset }} strokeLinecap="round" r={normalizedRadius} cx={radius} cy={radius} className={color} />
                        </svg>
                        <div className="absolute inset-0 flex flex-col items-center justify-center">
                            <span className={`text-xs font-bold ${color.replace('text-', 'text-')}`}>{Math.round(value)}</span>
                        </div>
                    </div>
                    <span className="text-[10px] font-semibold text-slate-400">{label}</span>
                </div>
            );
        };

        // --- CALENDAR HELPER ---
        const getWeekDays = () => {
            const days = [];
            const today = new Date();
            const startOfWeek = new Date(today);
            startOfWeek.setDate(today.getDate() - 3); 

            for (let i = 0; i < 7; i++) {
                const d = new Date(startOfWeek);
                d.setDate(startOfWeek.getDate() + i);
                days.push(d);
            }
            return days;
        };

        const App = () => {
            const [view, setView] = useState('welcome');
            const [user, setUser] = useState(null);
            const [email, setEmail] = useState("");
            const [password, setPassword] = useState("");
            const [loading, setLoading] = useState(false);
            const [authLoading, setAuthLoading] = useState(false);
            const [showGoogle, setShowGoogle] = useState(false);
            const [showMenu, setShowMenu] = useState(false);
            const [showGoalModal, setShowGoalModal] = useState(false);
            const [history, setHistory] = useState([]);
            const [waterCount, setWaterCount] = useState(0);
            const [goals, setGoals] = useState({ cal: 2200, prot: 150, carb: 250, fat: 70, water: 8 });
            const [tempGoals, setTempGoals] = useState({});
            const [result, setResult] = useState(null);
            const [image, setImage] = useState(null);
            const [textInput, setTextInput] = useState("");
            const [error, setError] = useState(null);

            const fileInputRef = useRef(null);
            const videoRef = useRef(null);
            const audioRef = useRef(null);
            const apiKey = ""; // Keep empty to trigger mock mode automatically

            useEffect(() => {
                const u = localStorage.getItem('rkc_user');
                if(u) { setUser(JSON.parse(u)); setView('home'); }
                const h = localStorage.getItem('rkc_history');
                if(h) setHistory(JSON.parse(h));
                const g = localStorage.getItem('rkc_goals');
                if(g) setGoals(JSON.parse(g));
                const w = localStorage.getItem('rkc_water');
                if(w) {
                    const p = JSON.parse(w);
                    if(p.date === new Date().toDateString()) setWaterCount(p.count);
                }
            }, []);

            const handleLogin = (type) => {
                if(type === 'email' && !email) { setError("Enter email"); return; }
                setAuthLoading(true);
                setTimeout(() => {
                    const name = type === 'email' ? email.split('@')[0] : "Google User";
                    const u = { name: name.charAt(0).toUpperCase() + name.slice(1), email: type === 'email' ? email : "google@rkc.com" };
                    setUser(u);
                    localStorage.setItem('rkc_user', JSON.stringify(u));
                    setAuthLoading(false);
                    setShowGoogle(false);
                    setView('home');
                    setEmail(""); setPassword("");
                }, 1000);
            };

            const handleLogout = () => {
                if(confirm("Exit App?")) {
                    localStorage.removeItem('rkc_user');
                    setUser(null);
                    setView('login');
                    setShowMenu(false);
                }
            };

            const updateWater = (val) => {
                const n = Math.max(0, val);
                setWaterCount(n);
                localStorage.setItem('rkc_water', JSON.stringify({ date: new Date().toDateString(), count: n }));
            };

            const saveGoals = () => {
                const nG = { 
                    cal: parseInt(tempGoals.cal) || goals.cal,
                    prot: parseInt(tempGoals.prot) || goals.prot,
                    carb: parseInt(tempGoals.carb) || goals.carb,
                    fat: parseInt(tempGoals.fat) || goals.fat,
                    water: goals.water
                };
                setGoals(nG);
                localStorage.setItem('rkc_goals', JSON.stringify(nG));
                setShowGoalModal(false);
            };

            // --- ANALYSIS LOGIC (Smart Fallback) ---
            const performAnalysis = (sourceType, data) => {
                setLoading(true);
                setError(null);
                
                // Switch view immediately to show loading state
                if (view !== 'result') setView('result');

                // Simulate API or Real API
                const isRealApiAvailable = !!apiKey;
                
                if (isRealApiAvailable) {
                    // (Real API code would go here, but for this demo/offline file, we use robust simulation)
                    // ...
                } 

                // Fallback / Simulation Mode (Guaranteed to work)
                setTimeout(() => {
                    const mockRes = {
                        is_food: true,
                        total_calories: sourceType === 'image' ? 380 : 250,
                        health_tip: "Looks delicious! Try adding a side salad for extra fiber.",
                        items: [
                            { name: sourceType === 'image' ? "Main Dish" : "Snack", calories: sourceType === 'image' ? 300 : 200, portion_description: "1 serving", protein: "25g", carbs: "30g", fat: "12g" },
                            { name: "Side Item", calories: sourceType === 'image' ? 80 : 50, portion_description: "0.5 cup", protein: "5g", carbs: "10g", fat: "2g" }
                        ]
                    };
                    
                    setResult(mockRes);
                    const newHist = [{ id: Date.now(), date: new Date(), result: mockRes, image: sourceType === 'image' ? data : null, text: sourceType === 'text' ? data : "" }, ...history];
                    setHistory(newHist);
                    localStorage.setItem('rkc_history', JSON.stringify(newHist));
                    setLoading(false);
                    if (sourceType === 'image') setImage(data);
                }, 2000);
            };

            const handleUpload = (e) => {
                const f = e.target.files[0];
                if(f) {
                    setLoading(true); // Immediate feedback
                    setView('result');
                    const r = new FileReader();
                    r.onload = (ev) => { 
                        const b64 = ev.target.result;
                        // setImage(b64); // Set inside performAnalysis to avoid flicker
                        performAnalysis('image', b64);
                    };
                    r.readAsDataURL(f);
                }
                e.target.value = ''; // Reset input
            };
            
            const startCamera = () => {
                setView('camera');
                setTimeout(() => {
                     if(navigator.mediaDevices && navigator.mediaDevices.getUserMedia) {
                         navigator.mediaDevices.getUserMedia({ video: { facingMode: 'environment' } })
                            .then(s => { if(videoRef.current) videoRef.current.srcObject = s; })
                            .catch(e => { 
                                // Fallback to upload if camera fails
                                alert("Camera not accessible. Switching to upload."); 
                                setView('home'); 
                                fileInputRef.current.click();
                            });
                     } else {
                         alert("Camera not supported on this browser.");
                         setView('home');
                     }
                }, 100);
            }
            
            const capture = () => {
                if(videoRef.current) {
                    const cvs = document.createElement('canvas');
                    cvs.width = videoRef.current.videoWidth; cvs.height = videoRef.current.videoHeight;
                    cvs.getContext('2d').drawImage(videoRef.current, 0, 0);
                    const b64 = cvs.toDataURL('image/jpeg');
                    
                    // Stop stream
                    const tracks = videoRef.current.srcObject.getTracks();
                    tracks.forEach(track => track.stop());
                    
                    performAnalysis('image', b64);
                }
            }

            const daily = history.filter(h => new Date(h.date).toDateString() === new Date().toDateString()).reduce((acc, curr) => {
                acc.cal += curr.result.total_calories;
                curr.result.items.forEach(i => {
                    acc.prot += parseInt(i.protein)||0; acc.carb += parseInt(i.carbs)||0; acc.fat += parseInt(i.fat)||0;
                });
                return acc;
            }, { cal: 0, prot: 0, carb: 0, fat: 0 });

            // Mock Speech
            const speak = () => alert("Voice feature active (Demo)");

            return (
                <div className="bg-slate-950 min-h-screen text-slate-100 font-sans flex flex-col max-w-md mx-auto shadow-2xl relative overflow-hidden">
                    
                    {/* WELCOME */}
                    {view === 'welcome' && (
                        <div className="absolute inset-0 z-50 bg-gradient-to-br from-teal-900 to-slate-950 flex flex-col items-center justify-center p-8 animate-in">
                            <BrandLogo size="large" />
                            <div className="h-20"></div>
                            <button onClick={() => setView('login')} className="w-full bg-teal-500 hover:bg-teal-400 text-white font-bold py-4 rounded-2xl shadow-xl transition-all active:scale-95 flex items-center justify-center gap-2">
                                Get Started <Icon d={icons.chevronRight} className="w-5 h-5" />
                            </button>
                        </div>
                    )}

                    {/* LOGIN */}
                    {view === 'login' && (
                        <div className="flex-1 flex flex-col justify-center p-8 animate-in">
                            <div className="mb-10 scale-90"><BrandLogo /></div>
                            <h2 className="text-3xl font-bold mb-2">Sign In</h2>
                            <p className="text-slate-400 mb-8">Track your nutrition journey.</p>
                            {error && <div className="bg-red-500/20 text-red-300 p-3 rounded-lg mb-4 text-sm">{error}</div>}
                            <input value={email} onChange={e=>setEmail(e.target.value)} type="email" placeholder="Email Address" className="w-full bg-slate-800 p-4 rounded-xl mb-3 outline-none focus:ring-2 ring-teal-500" />
                            <input value={password} onChange={e=>setPassword(e.target.value)} type="password" placeholder="Password" className="w-full bg-slate-800 p-4 rounded-xl mb-6 outline-none focus:ring-2 ring-teal-500" />
                            <button onClick={() => handleLogin('email')} disabled={authLoading || !email} className="w-full bg-teal-500 py-4 rounded-xl font-bold mb-6 disabled:opacity-50">
                                {authLoading ? <Icon d={icons.loader} className="w-6 h-6 animate-spin mx-auto" /> : "Sign In"}
                            </button>
                            <div className="text-center text-slate-500 text-sm mb-6">OR</div>
                            <button onClick={() => { setAuthLoading(true); setTimeout(() => { setAuthLoading(false); setShowGoogle(true); }, 500); }} className="w-full bg-white text-slate-900 py-4 rounded-xl font-bold flex items-center justify-center gap-3">
                                <span className="text-xl font-bold text-blue-500">G</span> Continue with Google
                            </button>
                            
                            {/* Skip Button */}
                            <button onClick={() => setView('home')} className="w-full mt-4 py-3 border border-slate-700 rounded-xl font-semibold text-slate-400 hover:bg-slate-800 transition-all">
                                Skip & Continue as Guest
                            </button>

                            {/* Google Modal */}
                            {showGoogle && (
                                <div className="absolute inset-0 bg-black/80 flex items-center justify-center z-50 p-4 animate-in">
                                    <div className="bg-white text-slate-900 w-full rounded-2xl overflow-hidden shadow-2xl">
                                        <div className="p-4 border-b border-slate-100 flex justify-between items-center"><span className="font-bold">Choose account</span><button onClick={() => setShowGoogle(false)}><Icon d={icons.close} className="w-6 h-6 text-slate-400" /></button></div>
                                        <div onClick={() => handleLogin('
