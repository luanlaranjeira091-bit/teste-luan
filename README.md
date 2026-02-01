 (cd "$(git rev-parse --show-toplevel)" && git apply --3way <<'EOF' 
diff --git a/README.md b/README.md
new file mode 100644
index 0000000000000000000000000000000000000000..e4d5c7ec4b5792c99c9cc443c451396666bebc57
--- /dev/null
+++ b/README.md
@@ -0,0 +1,70 @@
+# Truque do Limão – Quiz Estático
+
+Este projeto é um quiz simples em HTML/CSS/JS puro (sem build, sem Vite).
+
+## ✅ Onde começar (passo a passo correto)
+
+1️⃣ **Crie o projeto local (simples)**
+
+No seu computador:
+
+```
+truque-do-limao-quiz/
+├── index.html
+├── styles.css
+└── script.js
+```
+
+👉 Cole exatamente os códigos deste repositório nesses 3 arquivos.
+
+Teste abrindo o `index.html` no navegador.
+Se abriu → está certo.
+
+2️⃣ **Suba para o GitHub**
+
+No GitHub:
+
+- Crie um repositório (ex: `truque-do-limao-quiz`)
+- Envie esses 3 arquivos
+- Nada de pasta `dist`, `build`, `src`, etc.
+
+## ✅ Configuração correta na Netlify
+
+Como **não existe build**, os campos ficam assim:
+
+- **Diretório base**: (deixe vazio)
+- **Comando de construção**: (deixe vazio)
+- **Publicar diretório**: `.` (ou vazio — a Netlify entende como raiz)
+- **Diretório de funções**: `netlify/functions` (pode deixar padrão, não atrapalha)
+
+👉 **Isso é o mais importante:**
+Se você colocar comando de build aqui → vai quebrar.
+
+## 🧠 Resumo claro
+
+| Situação | O que usar |
+| --- | --- |
+| HTML/CSS/JS puro | ❌ Sem build |
+| React / Vite / Next | ✅ Com build |
+| Seu quiz | ❌ NÃO precisa Vite |
+
+Você não está errado, só misturou dois cenários diferentes.
+
+## ⚠️ Quando você usaria Vite / React?
+
+Só se quiser:
+
+- Lógica complexa
+- Dashboard
+- Integração API
+- SPA grande
+
+👉 Para quiz + venda, HTML estático converte mais rápido e é mais simples.
+
+## 📦 Download rápido (sem GitHub)
+
+Se você preferir subir direto na Netlify sem usar GitHub, baixe o arquivo:
+
+- `truque-do-limao-quiz.zip`
+
+Ele já contém `index.html`, `styles.css` e `script.js` prontos para upload.
 
EOF
)
