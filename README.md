// Facilite - Frontend (React + Vite)
// Complete, validated frontend App.jsx. No server code included.

import React, { useEffect, useState } from "react";
import { BrowserRouter as Router, Routes, Route, Link, useNavigate } from "react-router-dom";
import * as pdfjsLib from "pdfjs-dist/legacy/build/pdf";
import { v4 as uuidv4 } from "uuid";

// Configure worker safely with fallback.
let workerUrl = null;
try {
  workerUrl = new URL("../node_modules/pdfjs-dist/build/pdf.worker.min.js", import.meta.url).toString();
} catch (e) {
  workerUrl = "https://cdn.jsdelivr.net/npm/pdfjs-dist@2.18.313/build/pdf.worker.min.js";
}
if (pdfjsLib && typeof pdfjsLib.GlobalWorkerOptions !== "undefined") {
  pdfjsLib.GlobalWorkerOptions.workerSrc = workerUrl;
} else {
  console.warn("pdfjsLib or GlobalWorkerOptions unavailable; PDF extraction may fail.");
}

// Extract selectable text from PDF file.
export async function extractTextFromPdfFile(file) {
  if (!pdfjsLib || !pdfjsLib.getDocument) {
    throw new Error("pdfjs is not available in this environment");
  }
  const buffer = await file.arrayBuffer();
  const loadingTask = pdfjsLib.getDocument({ data: buffer });
  const pdf = await loadingTask.promise;
  const parts = [];
  for (let i = 1; i <= pdf.numPages; i++) {
    const page = await pdf.getPage(i);
    const content = await page.getTextContent();
    const strings = content.items.map((it) => it.str || "");
    parts.push(strings.join(" "));
  }
  return parts.join("\n\n");
}

function shuffleArray(arr) {
  const a = [...arr];
  for (let i = a.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1));
    [a[i], a[j]] = [a[j], a[i]];
  }
  return a;
}

// --- UI components ---
function Login() {
  const navigate = useNavigate();
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");
  function handleLogin() {
    const users = JSON.parse(localStorage.getItem("facilite_users") || "[]");
    const user = users.find((u) => u.email === email && u.password === password);
    if (user) {
      localStorage.setItem("facilite_current_user", JSON.stringify(user));
      navigate("/dashboard");
    } else {
      alert("Usuário não encontrado ou senha incorreta.");
    }
  }
  return (
    <div style={styles.full}>
      <div style={styles.card}>
        <h1 style={{ textAlign: "center" }}>Facilite</h1>
        <input placeholder="Email" value={email} onChange={(e) => setEmail(e.target.value)} style={styles.input} />
        <input placeholder="Senha" value={password} onChange={(e) => setPassword(e.target.value)} type="password" style={styles.input} />
        <button onClick={handleLogin} style={styles.primary}>Entrar</button>
        <div style={{ marginTop: 10, textAlign: "center" }}>Não tem conta? <Link to="/register" style={{ color: "#ffd700" }}>Criar</Link></div>
      </div>
    </div>
  );
}

function Register() {
  const navigate = useNavigate();
  const [name, setName] = useState("");
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");
  function handleCreate() {
    const users = JSON.parse(localStorage.getItem("facilite_users") || "[]");
    if (users.some((u) => u.email === email)) {
      alert("Email já cadastrado.");
      return;
    }
    const user = { id: uuidv4(), name, email, password, courses: [] };
    users.push(user);
    localStorage.setItem("facilite_users", JSON.stringify(users));
    localStorage.setItem("facilite_current_user", JSON.stringify(user));
    navigate("/add-course");
  }
  return (
    <div style={styles.full}>
      <div style={styles.card}>
        <h1 style={{ textAlign: "center" }}>Criar Conta</h1>
        <input placeholder="Nome" value={name} onChange={(e) => setName(e.target.value)} style={styles.input} />
        <input placeholder="Email" value={email} onChange={(e) => setEmail(e.target.value)} style={styles.input} />
        <input placeholder="Senha" value={password} onChange={(e) => setPassword(e.target.value)} type="password" style={styles.input} />
        <button onClick={handleCreate} style={styles.primary}>Criar</button>
      </div>
    </div>
  );
}

function AddCourse() {
  const navigate = useNavigate();
  const [courseName, setCourseName] = useState("");
  function handleAddCourse() {
    const userRaw = localStorage.getItem("facilite_current_user");
    if (!userRaw) return navigate("/");
    const user = JSON.parse(userRaw);
    user.courses = user.courses || [];
    user.courses.push({ id: uuidv4(), name: courseName });
    const users = JSON.parse(localStorage.getItem("facilite_users") || "[]");
    const idx = users.findIndex((u) => u.email === user.email);
    if (idx >= 0) users[idx] = user;
    localStorage.setItem("facilite_users", JSON.stringify(users));
    localStorage.setItem("facilite_current_user", JSON.stringify(user));
    navigate("/dashboard");
  }
  return (
    <div style={styles.full}>
      <div style={styles.card}>
        <h2 style={{ textAlign: "center" }}>Adicionar Curso</h2>
        <input placeholder="Ex: Direito, Medicina" value={courseName} onChange={(e) => setCourseName(e.target.value)} style={styles.input} />
        <button onClick={handleAddCourse} style={styles.secondary}>Avançar</button>
      </div>
    </div>
  );
}

function Dashboard() {
  const navigate = useNavigate();
  const [selectedFiles, setSelectedFiles] = useState([]);
  const [processing, setProcessing] = useState(false);
  const [message, setMessage] = useState("");
  useEffect(() => {
    const user = JSON.parse(localStorage.getItem("facilite_current_user") || "null");
    if (!user) navigate("/");
  }, [navigate]);
  async function handleFiles(e) {
    const files = Array.from(e.target.files || []);
    setSelectedFiles(files.map((f) => f.name));
    if (files.length === 0) return;
    setProcessing(true);
    setMessage("Extraindo texto...");
    try {
      let combined = "";
      for (const f of files) {
        const t = await extractTextFromPdfFile(f);
        combined += "\n\n" + t;
      }
      setMessage("Enviando para filtragem (backend)...");
      const user = JSON.parse(localStorage.getItem("facilite_current_user") || "{}");
      const course = user.courses && user.courses[0] ? user.courses[0].name : "Geral";
      const base = import.meta.env.VITE_API_BASE_URL || "http://localhost:3000";
      const resp = await fetch(base + "/api/filter-pdf", { method: "POST", headers: { "Content-Type": "application/json" }, body: JSON.stringify({ text: combined, course }) });
      if (!resp.ok) throw new Error("Falha ao comunicar backend");
      const j = await resp.json();
      const filtered = j.filtered || combined;
      setMessage("Criando flashcards...");
      const resp2 = await fetch(base + "/api/create-flashcards", { method: "POST", headers: { "Content-Type": "application/json" }, body: JSON.stringify({ text: filtered }) });
      if (!resp2.ok) throw new Error("Falha ao criar flashcards");
      const j2 = await resp2.json();
      const cards = j2.flashcards || [];
      const key = "facilite_flashcards_" + course;
      localStorage.setItem(key, JSON.stringify(cards));
      setMessage(`Gerados ${cards.length} flashcards.`);
    } catch (err) {
      console.error(err);
      setMessage("Erro: " + (err.message || String(err)));
    } finally {
      setProcessing(false);
    }
  }
  return (
    <div style={styles.page}>
      <div style={{ maxWidth: 1000, margin: "0 auto" }}>
        <header style={styles.header}>
          <h1>Facilite</h1>
          <div>
            <Link to="/flashcards" style={{ marginRight: 8, color: "white" }}>Flashcards</Link>
            <Link to="/simulado" style={{ color: "white" }}>Simulado</Link>
          </div>
        </header>
        <section style={styles.panel}>
          <h2>Adicionar PDF</h2>
          <input type="file" accept="application/pdf" multiple onChange={handleFiles} disabled={processing} />
          <div style={{ marginTop: 8 }}>{processing ? message : message || "Envie PDFs com conteúdo de estudo (texto selecionável)."}</div>
          {selectedFiles.length > 0 && <div style={{ marginTop: 8 }}>Selecionados: {selectedFiles.join(", ")}</div>}
        </section>
      </div>
    </div>
  );
}

function FlashcardsView() {
  const [cards, setCards] = useState(() => {
    const user = JSON.parse(localStorage.getItem("facilite_current_user") || "null");
    const course = user && user.courses && user.courses[0] ? user.courses[0].name : "Geral";
    try {
      return JSON.parse(localStorage.getItem("facilite_flashcards_" + course)) || [];
    } catch (e) {
      return [];
    }
  });
  useEffect(() => {
    const user = JSON.parse(localStorage.getItem("facilite_current_user") || "null");
    const course = user && user.courses && user.courses[0] ? user.courses[0].name : "Geral";
    localStorage.setItem("facilite_flashcards_" + course, JSON.stringify(cards));
  }, [cards]);
  function toggleFlip(id) {
    setCards((prev) => prev.map((c) => (c.id === id ? { ...c, flipped: !c.flipped } : c)));
  }
  function deleteCard(id) {
    setCards((prev) => prev.filter((c) => c.id !== id));
  }
  return (
    <div style={styles.page}>
      <div style={{ maxWidth: 1000, margin: "0 auto" }}>
        <header style={styles.header}>
          <h1>Flashcards</h1>
          <Link to="/dashboard" style={{ color: "white" }}>Voltar</Link>
        </header>
        <div style={{ display: "grid", gridTemplateColumns: "repeat(auto-fill,minmax(240px,1fr))", gap: 16 }}>
          {cards.length === 0 && <div>Nenhum flashcard. Suba um PDF para gerar.</div>}
          {cards.map((c) => (
            <div key={c.id} style={{ position: "relative" }}>
              <div onClick={() => toggleFlip(c.id)} style={{ height: 180, borderRadius: 12, background: "white", color: "black", display: "flex", alignItems: "center", justifyContent: "center", cursor: "pointer", padding: 12 }}>
                {!c.flipped ? <div>{c.front || c.question}</div> : <div>{c.back || c.answer}</div>}
              </div>
              <button onClick={() => deleteCard(c.id)} style={{ position: "absolute", top: 8, right: 8, background: "#dc2626", color: "white", border: "none", borderRadius: 999, width: 28, height: 28 }}>X</button>
            </div>
          ))}
        </div>
      </div>
    </div>
  );
}

function SimuladoView() {
  const [quiz, setQuiz] = useState([]);
  const [current, setCurrent] = useState(0);
  const [score, setScore] = useState(0);
  const [selectedIndex, setSelectedIndex] = useState(null);
  const [done, setDone] = useState(false);
  async function loadQuiz() {
    const user = JSON.parse(localStorage.getItem("facilite_current_user") || "null");
    const course = user && user.courses && user.courses[0] ? user.courses[0].name : "Geral";
    const cards = JSON.parse(localStorage.getItem("facilite_flashcards_" + course) || "[]");
    if (cards.length >= 5) {
      const selected = shuffleArray(cards).slice(0, 5).map((c) => ({ id: c.id, question: c.front || c.question || "", options: shuffleArray([c.back || c.answer, ...shuffleArray(cards.filter((x) => x.id !== c.id).slice(0, 3).map((x) => x.back || x.answer))]), correct: c.back || c.answer }));
      setQuiz(selected);
    } else {
      try {
        const base = import.meta.env.VITE_API_BASE_URL || "http://localhost:3000";
        const resp = await fetch(base + "/api/create-quiz", { method: "POST", headers: { "Content-Type": "application/json" }, body: JSON.stringify({ text: "" }) });
        const j = await resp.json();
        setQuiz(j.quiz || []);
      } catch (err) {
        console.error(err);
        setQuiz([]);
      }
    }
  }
  useEffect(() => { loadQuiz(); }, []);
  function handleSelect(idx) {
    if (selectedIndex !== null) return;
    setSelectedIndex(idx);
    const q = quiz[current];
    const option = q.options[idx];
    const correct = q.correct;
    if (option === correct) setScore((s) => s + 1);
    setTimeout(() => {
      setSelectedIndex(null);
      if (current + 1 >= quiz.length) setDone(true);
      else setCurrent((c) => c + 1);
    }, 900);
  }
  if (!quiz || quiz.length === 0) return (<div style={styles.page}><div style={{ maxWidth: 1000, margin: "0 auto", padding: 18, background: "rgba(255,255,255,0.06)", borderRadius: 12 }}>Nenhum simulado disponível — gere flashcards primeiro.</div></div>);
  if (done) return (<div style={styles.page}><div style={{ maxWidth: 1000, margin: "0 auto", padding: 18, background: "rgba(255,255,255,0.06)", borderRadius: 12 }}><h2>Resultado</h2><p>Acertos: {score}</p><p>Erros: {quiz.length - score}</p><Link to="/dashboard" style={{ display: "inline-block", marginTop: 12, color: "white" }}>Voltar</Link></div></div>);
  const q = quiz[current];
  return (
    <div style={styles.page}>
      <div style={{ maxWidth: 1000, margin: "0 auto", padding: 18, background: "rgba(255,255,255,0.06)", borderRadius: 12 }}>
        <h2>Simulado</h2>
        <div>Questão {current + 1} / {quiz.length}</div>
        <div style={{ marginTop: 12, marginBottom: 12, background: "white", color: "black", padding: 14, borderRadius: 10 }}>{q.question}</div>
        <div style={{ display: "grid", gap: 10 }}>
          {q.options.map((opt, i) => {
            const isSelected = selectedIndex === i;
            const isCorrect = opt === q.correct;
            let background = "white";
            let color = "black";
            if (selectedIndex !== null) {
              if (isSelected) {
                background = isCorrect ? "#16a34a" : "#dc2626"; color = "white";
              } else {
                background = "#ffffff"; color = "black";
              }
            }
            return (<button key={i} onClick={() => handleSelect(i)} disabled={selectedIndex !== null} style={{ padding: 12, borderRadius: 8, background, color, border: "none", textAlign: "left" }}>{opt}</button>);
          })}
        </div>
      </div>
    </div>
  );
}

const styles = {
  full: { minHeight: "100vh", display: "flex", alignItems: "center", justifyContent: "center", background: "linear-gradient(135deg,#2b6cb0,#7c3aed,#f97316)" },
  card: { width: 360, padding: 24, background: "rgba(255,255,255,0.06)", borderRadius: 12, color: "white" },
  input: { width: "100%", padding: 10, borderRadius: 8, marginBottom: 8 },
  primary: { width: "100%", padding: 10, borderRadius: 8, background: "#6d28d9", color: "white", border: "none" },
  secondary: { width: "100%", padding: 10, borderRadius: 8, background: "#0ea5e9", color: "white", border: "none" },
  page: { minHeight: "100vh", padding: 28, background: "linear-gradient(135deg,#2b6cb0 0%,#7c3aed 50%,#f97316 100%)", color: "white" },
  header: { display: "flex", justifyContent: "space-between", alignItems: "center", marginBottom: 18 },
  panel: { background: "rgba(255,255,255,0.06)", padding: 18, borderRadius: 12 }
};

export default function App() {
  return (
    <Router>
      <Routes>
        <Route path="/" element={<Login />} />
        <Route path="/register" element={<Register />} />
        <Route path="/add-course" element={<AddCourse />} />
        <Route path="/dashboard" element={<Dashboard />} />
        <Route path="/flashcards" element={<FlashcardsView />} />
        <Route path="/simulado" element={<SimuladoView />} />
      </Routes>
    </Router>
  );
}
