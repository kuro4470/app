import React, { useState, useEffect, useMemo } from 'react';
import { initializeApp } from 'firebase/app';
import {
  getAuth,
  signInAnonymously,
  onAuthStateChanged,
  signOut
} from 'firebase/auth';
import {
  getFirestore,
  doc,
  collection,
  onSnapshot,
  addDoc,
  updateDoc,
  serverTimestamp
} from 'firebase/firestore';
import {
  BarChart, Bar, XAxis, YAxis, CartesianGrid, Tooltip, ResponsiveContainer,
  Cell
} from 'recharts';
import { Trash2, Loader2, LogOut, ChevronLeft } from 'lucide-react';

// ==============================
// Env helper (Vite / non-Vite / sandbox対応)
// ==============================
const getEnv = (key, fallback = '') => {
  // Vite
  if (typeof import.meta !== 'undefined' && import.meta.env && key in import.meta.env) {
    return import.meta.env[key];
  }
  // CRA / Node
  if (typeof process !== 'undefined' && process.env && key in process.env) {
    return process.env[key];
  }
  // Sandbox / Runtime inject
  if (typeof window !== 'undefined' && window.__ENV__ && key in window.__ENV__) {
    return window.__ENV__[key];
  }
  return fallback;
};

// ==============================
// Firebase config (安全に取得)
// ==============================
const firebaseConfig = {
  apiKey: getEnv('VITE_FIREBASE_API_KEY'),
  authDomain: getEnv('VITE_FIREBASE_AUTH_DOMAIN'),
  projectId: getEnv('VITE_FIREBASE_PROJECT_ID'),
  storageBucket: getEnv('VITE_FIREBASE_STORAGE_BUCKET'),
  messagingSenderId: getEnv('VITE_FIREBASE_MESSAGING_SENDER_ID'),
  appId: getEnv('VITE_FIREBASE_APP_ID'),
};

// Firebase未設定時のガード
const isFirebaseConfigured = Object.values(firebaseConfig).every(Boolean);

let app = null;
let auth = null;
let db = null;

if (isFirebaseConfigured) {
  app = initializeApp(firebaseConfig);
  auth = getAuth(app);
  db = getFirestore(app);
}

const COLORS = ['#6366f1', '#8b5cf6', '#ec4899', '#f59e0b', '#10b981'];

export default function App() {
  const [user, setUser] = useState(null);
  const [loading, setLoading] = useState(true);
  const [documents, setDocuments] = useState([]);
  const [currentDoc, setCurrentDoc] = useState(null);
  const [prompt, setPrompt] = useState('');
  const [labelKey, setLabelKey] = useState('');
  const [valueKey, setValueKey] = useState('');

  // ==============================
  // Auth
  // ==============================
  useEffect(() => {
    if (!isFirebaseConfigured) {
      setLoading(false);
      return;
    }
    signInAnonymously(auth);
    return onAuthStateChanged(auth, (u) => {
      setUser(u);
      setLoading(false);
    });
  }, []);

  // ==============================
  // Firestore listener
  // ==============================
  useEffect(() => {
    if (!user || !db) return;
    const ref = collection(db, 'users', user.uid, 'tables');
    return onSnapshot(ref, snap => {
      const docs = snap.docs.map(d => ({ id: d.id, ...d.data() }));
      setDocuments(docs);
    });
  }, [user]);

  useEffect(() => {
    if (!currentDoc?.headers) return;
    setLabelKey(currentDoc.headers[0]?.id || '');
    setValueKey(currentDoc.headers[1]?.id || '');
  }, [currentDoc]);

  // ==============================
  // Chart data
  // ==============================
  const chartData = useMemo(() => {
    if (!currentDoc || !labelKey || !valueKey) return [];
    return (currentDoc.rows || [])
      .filter(r => r[labelKey] && !isNaN(r[valueKey]))
      .map(r => ({ name: String(r[labelKey]), value: Number(r[valueKey]) }));
  }, [currentDoc, labelKey, valueKey]);

  // ==============================
  // Create table (簡易版)
  // ==============================
  const createTable = async () => {
    if (!prompt || !user || !db) return;

    const headers = [
      { id: 'date', label: '日付' },
      { id: 'name', label: '名前' },
      { id: 'value', label: '数値' }
    ];

    const row = { date: '', name: '', value: '' };

    const ref = collection(db, 'users', user.uid, 'tables');
    const docRef = await addDoc(ref, {
      title: prompt,
      headers,
      rows: [row],
      createdAt: serverTimestamp(),
    });

    setCurrentDoc({ id: docRef.id, title: prompt, headers, rows: [row] });
    setPrompt('');
  };

  const updateRows = async (rows) => {
    if (!db) return;
    const ref = doc(db, 'users', user.uid, 'tables', currentDoc.id);
    setCurrentDoc(prev => ({ ...prev, rows }));
    await updateDoc(ref, { rows });
  };

  if (loading) {
    return (
      <div className="h-screen flex items-center justify-center">
        <Loader2 className="animate-spin" />
      </div>
    );
  }

  if (!isFirebaseConfigured) {
    return (
      <div className="min-h-screen flex items-center justify-center p-6 text-center">
        <div className="max-w-md space-y-3">
          <h1 className="text-xl font-bold">Firebase 未設定</h1>
          <p className="text-sm text-slate-500">
            環境変数が読み込まれていません。<br />
            <code>.env</code>（Vite）または <code>window.__ENV__</code> を設定してください。
          </p>
        </div>
      </div>
    );
  }

  return (
    <div className="min-h-screen bg-slate-50 p-6">
      {!currentDoc ? (
        <div className="max-w-xl mx-auto space-y-4">
          <h1 className="text-2xl font-bold">AI Analytics</h1>
          <input
            className="w-full p-3 rounded border"
            placeholder="例：弓道の的中記録"
            value={prompt}
            onChange={e => setPrompt(e.target.value)}
          />
          <button onClick={createTable} className="bg-indigo-600 text-white px-4 py-2 rounded">
            作成
          </button>

          <div className="space-y-2">
            {documents.map(d => (
              <button key={d.id} onClick={() => setCurrentDoc(d)} className="block w-full text-left p-2 bg-white rounded shadow">
                {d.title}
              </button>
            ))}
          </div>
        </div>
      ) : (
        <div className="max-w-4xl mx-auto space-y-6">
          <button onClick={() => setCurrentDoc(null)} className="flex items-center gap-1 text-sm">
            <ChevronLeft size={16} /> 戻る
          </button>

          <h2 className="text-xl font-bold">{currentDoc.title}</h2>

          <table className="w-full bg-white rounded shadow">
            <thead>
              <tr>
                {currentDoc.headers.map(h => (
                  <th key={h.id} className="p-2 border-b">{h.label}</th>
                ))}
                <th />
              </tr>
            </thead>
            <tbody>
              {currentDoc.rows.map((row, i) => (
                <tr key={i}>
                  {currentDoc.headers.map(h => (
                    <td key={h.id} className="p-2">
                      <input
                        className="w-full"
                        value={row[h.id]}
                        onChange={e => {
                          const rows = [...currentDoc.rows];
                          rows[i][h.id] = e.target.value;
                          updateRows(rows);
                        }}
                      />
                    </td>
                  ))}
                  <td>
                    <button onClick={() => updateRows(currentDoc.rows.filter((_, idx) => idx !== i))}>
                      <Trash2 size={16} />
                    </button>
                  </td>
                </tr>
              ))}
            </tbody>
          </table>

          <div className="h-64 bg-white rounded shadow p-4">
            <ResponsiveContainer width="100%" height="100%">
              <BarChart data={chartData}>
                <CartesianGrid strokeDasharray="3 3" />
                <XAxis dataKey="name" />
                <YAxis />
                <Tooltip />
                <Bar dataKey="value">
                  {chartData.map((_, i) => (
                    <Cell key={i} fill={COLORS[i % COLORS.length]} />
                  ))}
                </Bar>
              </BarChart>
            </ResponsiveContainer>
          </div>

          <button onClick={() => signOut(auth)} className="text-sm text-red-500 flex items-center gap-1">
            <LogOut size={14} /> ログアウト
          </button>
        </div>
      )}
    </div>
  );
}

/* ==============================
   GitHub 用ファイル例
   ==============================

--- .env.example ---
VITE_FIREBASE_API_KEY=
VITE_FIREBASE_AUTH_DOMAIN=
VITE_FIREBASE_PROJECT_ID=
VITE_FIREBASE_STORAGE_BUCKET=
VITE_FIREBASE_MESSAGING_SENDER_ID=
VITE_FIREBASE_APP_ID=

--- README.md ---
# AI Analytics App

## Setup
```bash
cp .env.example .env
npm install
npm run dev
```

## Notes
- Firebase config is managed via environment variables
- `.env` is ignored by git
*/

