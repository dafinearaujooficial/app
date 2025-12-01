facilite/
├─ frontend/
│  ├─ src/
│  │  └─ App.jsx
│  └─ package.json
├─ backend/
│  ├─ server.js
│  └─ package.json
├─ package.json   (raiz)
└─ .env           (backend)
import express from "express";
import OpenAI from "openai";
import cors from "cors";
import dotenv from "dotenv";

dotenv.config();

const app = express();
app.use(express.json());
app.use(cors());

const client = new OpenAI({ apiKey: process.env.OPENAI_API_KEY });

// Filtrar o PDF
app.post("/api/filter-pdf", async (req, res) => {
  const { text, course } = req.body;
  const prompt = `
Você é uma IA especialista em ensino.
Receba o seguinte texto extraído de um PDF e filtre APENAS o conteúdo realmente útil para estudo.
Remova:
- Créditos
- Rodapés
- Páginas em branco
- Nomes de autores
- Conversas paralelas
- Índices repetidos
- Qualquer coisa irrelevante

Curso do aluno: ${course}

Texto do PDF:
${text}
`;

  const completion = await client.chat.completions.create({
    model: "gpt-4o",
    messages: [{ role: "user", content: prompt }],
  });

  res.json({ filtered: completion.choices[0].message.content });
});

// Criar Flashcards
app.post("/api/create-flashcards", async (req, res) => {
  const { text } = req.body;
  const prompt = `
Crie flashcards no formato JSON. 10 flashcards.
Cada flashcard deve ter:
- "front": pergunta clara
- "back": resposta completa (fica atrás)

Conteúdo base:
${text}
`;

  const completion = await client.chat.completions.create({
    model: "gpt-4o",
    messages: [{ role: "user", content: prompt }],
  });

  res.json({ flashcards: JSON.parse(completion.choices[0].message.content) });
});

// Criar Simulado
app.post("/api/create-quiz", async (req, res) => {
  const { text } = req.body;
  const prompt = `
Crie um simulado com 10 questões no formato:
{
  "question": "",
  "alternatives": ["", "", "", ""],
  "correctIndex": 0
}

Todas baseadas no conteúdo:
${text}
`;

  const completion = await client.chat.completions.create({
    model: "gpt-4o",
    messages: [{ role: "user", content: prompt }],
  });

  res.json({ quiz: JSON.parse(completion.choices[0].message.content) });
});

app.listen(3000, () => console.log("Servidor IA rodando na porta 3000"));
{
  "name": "facilite-backend",
  "version": "1.0.0",
  "scripts": {
    "dev": "nodemon server.js"
  },
  "dependencies": {
    "express": "^4.18.2",
    "openai": "^4.9.0",
    "cors": "^2.8.5",
    "dotenv": "^16.3.1"
  },
  "devDependencies": {
    "nodemon": "^3.0.1"
  }
}
OPENAI_API_KEY=COLE_SUA_CHAVE_AQUI
import React, { useEffect, useState } from "react";
import { BrowserRouter as Router, Routes, Route, Link, useNavigate } from "react-router-dom";
import * as pdfjsLib from "pdfjs-dist/build/pdf";
import pdfjsWorker from "pdfjs-dist/build/pdf.worker?url";
import { v4 as uuidv4 } from "uuid";

pdfjsLib.GlobalWorkerOptions.workerSrc = pdfjsWorker;

export async function extractTextFromPdfFile(file) {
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

// --- Componentes de UI (Login, Register, AddCourse, Dashboard, FlashcardsView, SimuladoView) ---
// Use exatamente o código que você já tem no App.jsx fornecido acima.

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
{
  "name": "facilite-frontend",
  "version": "1.0.0",
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview"
  },
  "dependencies": {
    "react": "^18.2.0",
    "react-dom": "^18.2.0",
    "react-router-dom": "^6.16.0",
    "pdfjs-dist": "^3.10.100",
    "uuid": "^9.0.0"
  }
}
VITE_API_BASE_URL=http://localhost:3000
{
  "name": "facilite",
  "version": "1.0.0",
  "private": true,
  "devDependencies": {
    "concurrently": "^8.2.0"
  },
  "scripts": {
    "start": "concurrently \"npm run dev --prefix frontend\" \"npm run dev --prefix backend\""
  }
}
npm run start
