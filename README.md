# GoAll-
Fun social media place 
import React, { useState, useEffect, useRef } from 'react';
import { initializeApp } from 'firebase/app';
import { 
  getAuth, 
  signInAnonymously, 
  signInWithCustomToken, 
  onAuthStateChanged 
} from 'firebase/auth';
import { 
  getFirestore, 
  collection, 
  doc, 
  setDoc, 
  getDoc, 
  addDoc, 
  onSnapshot, 
  serverTimestamp,
  getDocs,
  query,
  limit
} from 'firebase/firestore';
import { 
  Video, 
  MessageCircle, 
  User, 
  Heart, 
  Send, 
  X, 
  PlusCircle,
  Music,
  Share2,
  Camera,
  RotateCcw,
  Zap,
  LogIn,
  Search,
  ChevronLeft,
  Play
} from 'lucide-react';

// --- Firebase Configuration ---
const firebaseConfig = JSON.parse(__firebase_config);
const app = initializeApp(firebaseConfig);
const auth = getAuth(app);
const db = getFirestore(app);
const appId = typeof __app_id !== 'undefined' ? __app_id : 'goall-v1';

const MOCK_STORIES = [
  { id: 's1', user: 'MathPro', color: 'bg-gradient-to-tr from-yellow-400 to-orange-500', content: 'Studying Calculus...' },
  { id: 's2', user: 'DesignLover', color: 'bg-gradient-to-tr from-purple-400 to-pink-500', content: 'New UI drop soon!' },
  { id: 's3', user: 'CodeMaster', color: 'bg-gradient-to-tr from-blue-400 to-emerald-500', content: 'Debugging at 3AM.' },
  { id: 's4', user: 'VibeCheck', color: 'bg-gradient-to-tr from-red-400 to-yellow-500', content: 'Chill vibes only.' },
];

const FEED_ITEMS = [
  { id: 'v1', user: 'MathPro', color: 'from-purple-900 via-blue-900 to-black', song: 'Arithmetic Vibes', desc: 'Proof that 8th grade math is life. #GoAll', likes: '14.2k' },
  { id: 'v2', user: 'DesignLover', color: 'from-red-900 via-purple-900 to-black', song: 'Color Theory', desc: 'Red or Purple? Why not both. 🔥', likes: '8.1k' },
  { id: 'v3', user: 'CodeMaster', color: 'from-blue-900 via-red-900 to-black', song: 'Synthetic Dreams', desc: 'Running on logic and caffeine.', likes: '22.5k' },
];

export default function GoAll() {
  const [user, setUser] = useState(null);
  const [view, setView] = useState('feed'); 
  const [authMode, setAuthMode] = useState('signup');
  const [username, setUsername] = useState('');
  const [password, setPassword] = useState('');
  const [mathAnswer, setMathAnswer] = useState('');
  const [error, setError] = useState('');
  const [messages, setMessages] = useState([]);
  const [newMessage, setNewMessage] = useState('');
  const [likes, setLikes] = useState({});
  const [searchQuery, setSearchQuery] = useState('');
  const [searchResults, setSearchResults] = useState([]);
  const [activeStory, setActiveStory] = useState(null);
  const [isCameraActive, setIsCameraActive] = useState(false);
  
  const videoRef = useRef(null);
  const chatEndRef = useRef(null);
  const streamRef = useRef(null);

  const MATH_QUESTION = "3x - 7 = 14. What is x?";
  const CORRECT_X = "7";

  useEffect(() => {
    const initAuth = async () => {
      if (typeof __initial_auth_token !== 'undefined' && __initial_auth_token) {
        await signInWithCustomToken(auth, __initial_auth_token);
      } else {
        await signInAnonymously(auth);
      }
    };
    initAuth();
    const unsubscribe = onAuthStateChanged(auth, async (u) => {
      if (u) {
        const userDoc = await getDoc(doc(db, 'artifacts', appId, 'users', u.uid, 'profile', 'data'));
        if (userDoc.exists()) setUser({ ...u, customName: userDoc.data().username });
        else setUser(u);
      } else setUser(null);
    });
    return () => unsubscribe();
  }, []);

  useEffect(() => {
    if (!user || view !== 'chat') return;
    const qCol = collection(db, 'artifacts', appId, 'public', 'data', 'global_chat');
    const unsubscribe = onSnapshot(qCol, (snapshot) => {
      const msgs = snapshot.docs.map(d => ({ id: d.id, ...d.data() }));
      setMessages(msgs.sort((a, b) => (a.createdAt?.seconds || 0) - (b.createdAt?.seconds || 0)).slice(-50));
      setTimeout(() => chatEndRef.current?.scrollIntoView({ behavior: 'smooth' }), 100);
    }, (err) => console.error(err));
    return () => unsubscribe();
  }, [user, view]);

  const handleSignUp = async () => {
    if (mathAnswer.trim() !== CORRECT_X) return setError("Wrong. Stay in school.");
    if (username.length < 3) return setError("Username too short.");
    try {
      const lowerName = username.toLowerCase();
      const existing = await getDoc(doc(db, 'artifacts', appId, 'public', 'data', 'usernames', lowerName));
      if (existing.exists()) return setError("Username taken.");

      await setDoc(doc(db, 'artifacts', appId, 'public', 'data', 'usernames', lowerName), {
        uid: user.uid, username, password
      });
      await setDoc(doc(db, 'artifacts', appId, 'users', user.uid, 'profile', 'data'), {
        username, password, joinedAt: serverTimestamp()
      });
      setUser({ ...user, customName: username });
      setView('feed');
    } catch (err) { setError("Fail."); }
  };

  const handleLogin = async () => {
    try {
      const snap = await getDoc(doc(db, 'artifacts', appId, 'public', 'data', 'usernames', username.toLowerCase()));
      if (snap.exists() && snap.data().password === password) {
        const data = snap.data();
        await setDoc(doc(db, 'artifacts', appId, 'users', user.uid, 'profile', 'data'), {
          username: data.username, password: data.password, lastLogin: serverTimestamp()
        });
        setUser({ ...user, customName: data.username });
        setView('feed');
      } else setError("Invalid credentials.");
    } catch (err) { setError("Fail."); }
  };

  const handleSearch = async (val) => {
    setSearchQuery(val);
    if (val.length > 1) {
      const snap = await getDocs(collection(db, 'artifacts', appId, 'public', 'data', 'usernames'));
      const filtered = snap.docs
        .map(d => d.data())
        .filter(u => u.username.toLowerCase().includes(val.toLowerCase()))
        .slice(0, 10);
      setSearchResults(filtered);
    } else setSearchResults([]);
  };

  const startCamera = async () => {
    setView('camera');
    try {
      const stream = await navigator.mediaDevices.getUserMedia({ video: { facingMode: 'user' }, audio: false });
      streamRef.current = stream;
      if (videoRef.current) videoRef.current.srcObject = stream;
    } catch (err) { setError("Camera access denied."); }
  };

  const stopCamera = () => {
    if (streamRef.current) streamRef.current.getTracks().forEach(t => t.stop());
    setView('feed');
  };

  const sendMessage = async (e) => {
    e.preventDefault();
    if (!newMessage.trim() || !user?.customName) return;
    try {
      await addDoc(collection(db, 'artifacts', appId, 'public', 'data', 'global_chat'), {
        text: newMessage,
        sender: user.customName,
        uid: user.uid,
        createdAt: serverTimestamp()
      });
      setNewMessage('');
    } catch (err) { console.error(err); }
  };

  if (user && !user.customName && view !== 'auth') setView('auth');

  return (
    <div className="flex justify-center bg-slate-950 h-screen font-sans text-white select-none overflow-hidden">
      <div className="w-full max-w-md bg-black relative flex flex-col h-full shadow-2xl border-x border-white/5">
        
        {/* VIEW: FEED */}
        {view === 'feed' && (
          <div className="flex-1 flex flex-col h-full relative">
            <div className="absolute top-0 w-full z-40 bg-gradient-to-b from-black/90 to-transparent p-4">
              <div className="flex items-center justify-between mb-4">
                <h1 className="text-2xl font-black italic tracking-tighter text-transparent bg-clip-text bg-gradient-to-r from-purple-500 to-red-500">GoAll</h1>
                <div className="flex space-x-4">
                  <Search className="cursor-pointer text-slate-300" onClick={() => setView('search')} />
                </div>
              </div>
              <div className="flex space-x-4 overflow-x-auto no-scrollbar py-2">
                <div onClick={startCamera} className="flex flex-col items-center space-y-1 min-w-[64px] cursor-pointer">
                  <div className="w-16 h-16 rounded-full border-2 border-slate-700 p-1 relative">
                    <div className="w-full h-full rounded-full bg-slate-800 flex items-center justify-center">
                      <PlusCircle size={24} className="text-purple-500" />
                    </div>
                  </div>
                  <span className="text-[10px] font-medium text-slate-400">Post</span>
                </div>
                {MOCK_STORIES.map(s => (
                  <div key={s.id} onClick={() => setActiveStory(s)} className="flex flex-col items-center space-y-1 min-w-[64px] cursor-pointer">
                    <div className="w-16 h-16 rounded-full border-2 border-red-500 p-1">
                      <div className={`w-full h-full rounded-full ${s.color} flex items-center justify-center shadow-lg shadow-red-500/20`}>
                        <Play size={16} fill="white" />
                      </div>
                    </div>
                    <span className="text-[10px] truncate w-16 text-center text-slate-300">@{s.user}</span>
                  </div>
                ))}
              </div>
            </div>

            <div className="flex-1 overflow-y-scroll snap-y snap-mandatory no-scrollbar">
              {FEED_ITEMS.map((item) => (
                <div key={item.id} className="h-full w-full snap-start relative flex flex-col justify-end p-4 pb-28">
                  <div className={`absolute inset-0 bg-gradient-to-b ${item.color} opacity-60`} />
                  <div className="absolute inset-0 flex items-center justify-center opacity-20">
                     <Video size={120} className="text-white" />
                  </div>
                  <div className="relative z-10 flex justify-between items-end">
                    <div className="space-y-4 max-w-[75%]">
                      <div className="flex items-center space-x-2">
                        <div className="w-8 h-8 rounded-full bg-white/20" />
                        <h4 className="font-black text-lg drop-shadow-lg">@{item.user}</h4>
                      </div>
                      <p className="text-sm drop-shadow-md leading-relaxed">{item.desc}</p>
                      <div className="flex items-center space-x-2 text-[11px] bg-black/40 backdrop-blur-md px-3 py-1.5 rounded-full w-max border border-white/10">
                        <Music size={12} className="animate-spin-slow" />
                        <span>{item.song}</span>
                      </div>
                    </div>
                    <div className="flex flex-col items-center space-y-7 pb-4">
                      <div onClick={() => setLikes(p => ({...p, [item.id]: !p[item.id]}))} className="flex flex-col items-center group cursor-pointer">
                        <div className={`p-3 rounded-full transition-all ${likes[item.id] ? 'bg-red-500 scale-110' : 'bg-black/30 backdrop-blur-md border border-white/10 group-hover:bg-white/10'}`}>
                          <Heart fill={likes[item.id] ? "white" : "none"} size={28} className={likes[item.id] ? "text-white" : "text-white"} />
                        </div>
                        <span className="text-xs font-black mt-1.5 shadow-black drop-shadow-md">{item.likes}</span>
                      </div>
                      <div onClick={() => setView('chat')} className="flex flex-col items-center group cursor-pointer">
                        <div className="p-3 rounded-full bg-black/30 backdrop-blur-md border border-white/10 group-hover:bg-white/10 transition-all">
                          <MessageCircle size={28} />
                        </div>
                        <span className="text-xs font-black mt-1.5 drop-shadow-md">Chat</span>
                      </div>
                      <div className="p-3 rounded-full bg-black/30 backdrop-blur-md border border-white/10 group-hover:bg-white/10 transition-all cursor-pointer">
                        <Share2 size={28} />
                      </div>
                    </div>
                  </div>
                </div>
              ))}
            </div>
          </div>
        )}

        {/* VIEW: CAMERA */}
        {view === 'camera' && (
          <div className="flex-1 bg-black relative">
            <video ref={videoRef} autoPlay playsInline className="absolute inset-0 w-full h-full object-cover scale-x-[-1]" />
            <div className="absolute inset-0 flex flex-col justify-between p-6">
              <X className="cursor-pointer bg-black/40 p-2 rounded-full box-content" onClick={stopCamera} />
              <div className="flex flex-col items-center space-y-6">
                <div className="w-20 h-20 rounded-full border-4 border-white flex items-center justify-center cursor-pointer group hover:scale-105 transition-all">
                  <div className="w-16 h-16 rounded-full bg-red-600 group-active:scale-90 transition-all" />
                </div>
                <p className="text-xs font-bold uppercase tracking-widest text-white drop-shadow-lg">Hold to record</p>
              </div>
            </div>
          </div>
        )}

        {/* VIEW: SEARCH */}
        {view === 'search' && (
          <div className="flex-1 bg-slate-950 p-6 pt-12">
            <div className="flex items-center space-x-4 mb-8">
              <ChevronLeft onClick={() => setView('feed')} className="cursor-pointer text-slate-400 hover:text-white" />
              <div className="flex-1 bg-slate-900 rounded-2xl flex items-center px-4 py-3 border border-white/5 focus-within:ring-2 ring-purple-500 transition-all">
                <Search size={20} className="text-slate-500 mr-3" />
                <input 
                  className="bg-transparent outline-none flex-1 text-base placeholder:text-slate-600"
                  placeholder="Search creators..."
                  autoFocus
                  value={searchQuery}
                  onChange={(e) => handleSearch(e.target.value)}
                />
              </div>
            </div>
            <div className="space-y-3">
              {searchResults.length > 0 ? searchResults.map(u => (
                <div key={u.uid} className="flex items-center justify-between p-4 bg-white/5 rounded-2xl border border-white/5 hover:bg-white/10 transition-all">
                  <div className="flex items-center space-x-4">
                    <div className="w-12 h-12 rounded-full bg-gradient-to-tr from-purple-600 to-red-600 shadow-lg shadow-purple-500/20" />
                    <div>
                      <span className="font-black block text-lg">@{u.username}</span>
                      <span className="text-[10px] text-slate-500 uppercase tracking-widest font-bold italic">Level 1 Creator</span>
                    </div>
                  </div>
                  <button className="bg-gradient-to-r from-purple-600 to-red-600 px-6 py-2 rounded-full text-xs font-black uppercase shadow-lg shadow-purple-600/20 active:scale-95 transition-all">Follow</button>
                </div>
              )) : searchQuery.length > 1 ? (
                <div className="text-center pt-20 text-slate-600 font-bold italic">No one matches that vibe yet.</div>
              ) : (
                <div className="text-center pt-20 text-slate-600">
                  <p className="text-sm font-bold uppercase tracking-widest opacity-40">Trending Now</p>
                  <p className="mt-2 italic">@MathPro, @CodeMaster</p>
                </div>
              )}
            </div>
          </div>
        )}

        {/* VIEW: CHAT */}
        {view === 'chat' && (
          <div className="flex-1 flex flex-col bg-slate-950 pt-12">
            <div className="p-4 border-b border-white/5 flex items-center justify-between bg-black/60 backdrop-blur-xl sticky top-0 z-20">
              <div className="flex items-center space-x-3">
                <div className="w-2.5 h-2.5 bg-green-500 rounded-full animate-pulse shadow-lg shadow-green-500/40" />
                <h2 className="font-black italic text-transparent bg-clip-text bg-gradient-to-r from-blue-400 to-purple-400">GLOBAL LOBBY</h2>
              </div>
              <X className="cursor-pointer text-slate-400" onClick={() => setView('feed')} />
            </div>
            <div className="flex-1 overflow-y-auto p-4 space-y-4 no-scrollbar">
              {messages.map((m) => (
                <div key={m.id} className={`flex flex-col ${m.uid === user?.uid ? 'items-end' : 'items-start'}`}>
                  <span className="text-[9px] font-black text-slate-500 mb-1 px-1">@{m.sender.toUpperCase()}</span>
                  <div className={`px-4 py-2.5 rounded-2xl max-w-[85%] text-sm font-medium ${m.uid === user?.uid ? 'bg-gradient-to-br from-purple-600 to-blue-600 shadow-lg shadow-purple-500/20' : 'bg-slate-900 border border-white/5'}`}>
                    {m.text}
                  </div>
                </div>
              ))}
              <div ref={chatEndRef} />
            </div>
            <form onSubmit={sendMessage} className="p-4 bg-black/90 flex space-x-2 pb-24 border-t border-white/5">
              <input 
                className="flex-1 bg-slate-900 rounded-2xl px-5 py-3.5 text-sm focus:outline-none focus:ring-2 ring-purple-600 transition-all border border-white/5"
                placeholder="Talk logic..."
                value={newMessage}
                onChange={(e) => setNewMessage(e.target.value)}
              />
              <button className="bg-gradient-to-tr from-purple-600 to-red-600 p-3.5 rounded-2xl shadow-lg shadow-purple-600/30 active:scale-90 transition-all">
                <Send size={20} />
              </button>
            </form>
          </div>
        )}

        {/* VIEW: AUTH */}
        {view === 'auth' && (
          <div className="flex-1 flex flex-col justify-center px-8 bg-gradient-to-br from-slate-950 via-purple-950 to-red-950">
            <div className="bg-black/40 backdrop-blur-2xl p-10 rounded-[40px] border border-white/10 shadow-2xl relative">
              <div className="absolute -top-6 left-1/2 -translate-x-1/2 bg-gradient-to-r from-purple-500 to-red-500 p-4 rounded-3xl shadow-xl">
                 <Lock size={24} />
              </div>
              <h1 className="text-5xl font-black mb-1 text-center italic tracking-tighter pt-4">GoAll</h1>
              <p className="text-slate-400 text-xs text-center mb-10 font-bold uppercase tracking-widest">Logic Mandatory</p>
              
              <div className="space-y-5">
                <input className="w-full bg-white/5 border border-white/5 p-4 rounded-2xl outline-none focus:ring-2 ring-purple-500 transition-all" placeholder="Username" value={username} onChange={e => setUsername(e.target.value)} />
                <input className="w-full bg-white/5 border border-white/5 p-4 rounded-2xl outline-none focus:ring-2 ring-purple-500 transition-all" type="password" placeholder="Password" value={password} onChange={e => setPassword(e.target.value)} />
                
                {authMode === 'signup' && (
                  <div className="pt-6 border-t border-white/10 mt-2">
                    <p className="text-[10px] text-blue-400 mb-3 font-black uppercase text-center tracking-widest">{MATH_QUESTION}</p>
                    <input className="w-full bg-black/40 border border-white/10 p-4 rounded-2xl outline-none text-center font-mono text-xl" placeholder="?" value={mathAnswer} onChange={e => setMathAnswer(e.target.value)} />
                  </div>
                )}
                
                {error && <div className="text-red-500 text-[10px] font-black text-center uppercase animate-pulse">{error}</div>}
                
                <button onClick={authMode === 'signup' ? handleSignUp : handleLogin} className="w-full py-5 bg-gradient-to-r from-purple-600 to-red-600 rounded-2xl font-black text-lg uppercase shadow-xl shadow-red-600/20 active:scale-95 transition-all">
                  {authMode === 'signup' ? "Initialize" : "Access"}
                </button>
                
                <button onClick={() => { setAuthMode(authMode === 'signup' ? 'login' : 'signup'); setError(''); }} className="w-full text-[10px] text-slate-500 font-bold uppercase tracking-widest hover:text-white transition-colors underline underline-offset-4">
                  {authMode === 'signup' ? "Existing Profile? Login" : "New User? Signup"}
                </button>
              </div>
            </div>
          </div>
        )}

        {/* PROFILE VIEW */}
        {view === 'profile' && (
          <div className="flex-1 bg-slate-950 pt-24 px-8 flex flex-col items-center">
            <div className="w-32 h-32 rounded-full bg-gradient-to-tr from-purple-600 via-blue-600 to-red-600 p-1.5 shadow-2xl shadow-purple-600/20">
               <div className="w-full h-full rounded-full bg-slate-950 flex items-center justify-center">
                  <User size={64} className="text-slate-700" />
               </div>
            </div>
            <h2 className="text-3xl font-black italic mt-6 tracking-tight">@{user?.customName || 'ANONYMOUS'}</h2>
            <p className="text-slate-500 text-xs font-bold uppercase tracking-[0.2em] mt-2">Verified Thinker</p>
            
            <div className="flex space-x-12 mt-10 w-full justify-center">
               <div className="text-center group cursor-pointer">
                  <p className="text-xl font-black">254</p>
                  <p className="text-[9px] text-slate-500 uppercase font-black tracking-widest group-hover:text-purple-400 transition-colors">Following</p>
               </div>
               <div className="text-center group cursor-pointer">
                  <p className="text-xl font-black">10.1k</p>
                  <p className="text-[9px] text-slate-500 uppercase font-black tracking-widest group-hover:text-red-400 transition-colors">Followers</p>
               </div>
               <div className="text-center group cursor-pointer">
                  <p className="text-xl font-black">1.2k</p>
                  <p className="text-[9px] text-slate-500 uppercase font-black tracking-widest group-hover:text-blue-400 transition-colors">Likes</p>
               </div>
            </div>

            <button onClick={() => { auth.signOut(); setView('auth'); }} className="mt-12 px-10 py-3 bg-white/5 border border-white/10 rounded-full text-[10px] font-black uppercase tracking-widest hover:bg-red-900/40 hover:border-red-500/50 transition-all text-slate-400 hover:text-white">
               Self-Destruct (Logout)
            </button>
          </div>
        )}

        {/* BOTTOM NAV */}
        {view !== 'auth' && (
          <nav className="absolute bottom-0 w-full h-24 bg-black/90 backdrop-blur-2xl border-t border-white/5 flex items-center justify-around z-50 px-8 pb-4">
            <Video className={`cursor-pointer transition-all ${view === 'feed' ? 'text-purple-500 scale-125' : 'text-slate-600 hover:text-white'}`} onClick={() => setView('feed')} />
            <Search className={`cursor-pointer transition-all ${view === 'search' ? 'text-purple-500 scale-125' : 'text-slate-600 hover:text-white'}`} onClick={() => setView('search')} />
            <div onClick={startCamera} className="bg-gradient-to-tr from-purple-600 to-red-600 p-0.5 rounded-2xl active:scale-90 transition-all cursor-pointer shadow-lg shadow-purple-600/30">
               <div className="bg-black px-4 py-1.5 rounded-[14px]">
                  <PlusCircle size={28} />
               </div>
            </div>
            <MessageCircle className={`cursor-pointer transition-all ${view === 'chat' ? 'text-purple-500 scale-125' : 'text-slate-600 hover:text-white'}`} onClick={() => setView('chat')} />
            <User className={`cursor-pointer transition-all ${view === 'profile' ? 'text-purple-500 scale-125' : 'text-slate-600 hover:text-white'}`} onClick={() => setView('profile')} />
          </nav>
        )}

        {/* STORY OVERLAY */}
        {activeStory && (
          <div className="absolute inset-0 z-[100] bg-black flex flex-col p-6 animate-in fade-in zoom-in duration-300">
             <div className="flex items-center justify-between mb-8">
                <div className="flex items-center space-x-3">
                   <div className={`w-10 h-10 rounded-full ${activeStory.color}`} />
                   <span className="font-black italic">@{activeStory.user}</span>
                </div>
                <X className="cursor-pointer bg-white/10 p-2 rounded-full box-content" onClick={() => setActiveStory(null)} />
             </div>
             <div className={`flex-1 rounded-[40px] ${activeStory.color} flex items-center justify-center p-10 text-center shadow-2xl shadow-inner`}>
                <h3 className="text-4xl font-black italic drop-shadow-2xl">{activeStory.content}</h3>
             </div>
             <div className="h-1 bg-white/10 mt-8 rounded-full overflow-hidden">
                <div className="h-full bg-white animate-progress" />
             </div>
          </div>
        )}
      </div>

      <style>{`
        .no-scrollbar::-webkit-scrollbar { display: none; }
        .animate-spin-slow { animation: spin 15s linear infinite; }
        @keyframes spin { from { transform: rotate(0deg); } to { transform: rotate(360deg); } }
        @keyframes progress { from { width: 0%; } to { width: 100%; } }
        .animate-progress { animation: progress 3s linear forwards; }
      `}</style>
    </div>
  );
}

