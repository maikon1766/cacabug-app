# 📋 Plano do projeto: cacabug

_Gerado em 11/12/2026, 20:19:25 — sem IA, lendo os arquivos._

## 📊 Visão geral
| Item | Valor |
|---|---|
| Arquivos | 160 |
| Linhas | 14.815 |
| Telas/páginas | 3 |
| Rotas do backend | 5 |
| Chamadas do app | 9 |
| Tabelas do banco | 0 |
| Variáveis de ambiente | 8 |

**Linguagens:** JavaScript (127), Markdown (9), Imagem (6), Python (6), HTML (3), Outros (3), CSS (2), JSON (2), Batch (Windows) (1), Shell (1)

## 💡 O que fazer (em ordem)
1. 🧹 Tirar a Replit de 47 arquivo(s) (🏗️ Preparar → Fazer tudo)
2. 🔌 O app chama 3 endereço(s) que o backend deste projeto NÃO tem — veja "O que falta no backend"
3. 🔐 Criar um .env.example com: AI_INTEGRATIONS_GEMINI_API_KEY, AI_INTEGRATIONS_GEMINI_BASE_URL, BASE_PATH, DATABASE_URL, GITHUB_STEP_SUMMARY, PORT, REPL_ID, TESTE_SAIR (os valores você coloca no servidor, nunca no código)
4. 🚫 Criar .gitignore (não mandar node_modules ao GitHub)

## 🚀 Por onde começa
- `ferramentas/ai-studio/index.html`
- `ferramentas/meu-chat/index.html`
- `index.html`

## 📱 Telas e páginas
| Endereço | Arquivo |
|---|---|
| `ferramentas/ai-studio/index.html` | ferramentas/ai-studio/index.html |
| `ferramentas/meu-chat/index.html` | ferramentas/meu-chat/index.html |
| `index.html` | index.html |

## 🖥️ Rotas do backend
| Método | Rota | Arquivo |
|---|---|---|
| GET | `/api/ementas` | ferramentas/raiox-projetos.js |
| POST | `/api/ementas` | ferramentas/raiox-projetos.js |
| POST | `/api/documentos` | ferramentas/raiox-projetos.js |
| POST | `/api/importar` | ferramentas/raiox-projetos.js |
| POST | `/api/ai/stream` | ferramentas/raiox-projetos.js |

## 📡 O que o app pede ao servidor
| Método | Endereço | Onde |
|---|---|---|
| POST | `/models/${encodeURIComponent(c.modelo)}:generateContent` | ferramentas/cirurgiao.js |
| POST | `/messages` | ferramentas/cirurgiao.js |
| POST | `/chat/completions` | ferramentas/cirurgiao.js |
| GET | `/api/data` | ferramentas/corretor-auto.js |
| GET | `/proxy/ia` | ferramentas/meu-chat/js/20-provedores.js |
| POST | `/api/documentos` | ferramentas/raiox-projetos.js |
| GET | `/api/ementas/${id}` | ferramentas/raiox-projetos.js |
| POST | `/api/export/docx` | ferramentas/raiox-projetos.js |
| POST | `/api/ai/stream` | ferramentas/raiox-projetos.js |

## 🔌 O que falta no backend
O app chama estes endereços, mas **nenhuma rota deste projeto responde**. Ou o backend ficou na Replit, ou está em outro projeto. Para recriar, cada linha vira uma rota:

| Método | Endereço | Quem chama |
|---|---|---|
| GET | `/api/data` | ferramentas/corretor-auto.js |
| GET | `/api/ementas/${id}` | ferramentas/raiox-projetos.js |
| POST | `/api/export/docx` | ferramentas/raiox-projetos.js |

## 💤 Rotas que o app não usa
- GET `/api/ementas` — ferramentas/raiox-projetos.js
- POST `/api/ementas` — ferramentas/raiox-projetos.js
- POST `/api/importar` — ferramentas/raiox-projetos.js

## 🗄️ Banco de dados
_Nenhuma tabela encontrada._

## 🔐 Variáveis de ambiente (configurar no servidor)
- `AI_INTEGRATIONS_GEMINI_API_KEY`
- `AI_INTEGRATIONS_GEMINI_BASE_URL`
- `BASE_PATH`
- `DATABASE_URL`
- `GITHUB_STEP_SUMMARY`
- `PORT`
- `REPL_ID`
- `TESTE_SAIR`

_Só os nomes. Os valores (chaves, senhas) nunca vão no código nem no GitHub._

## 🤖 IA usada
- openrouter.ai
- api.groq.com
- generativelanguage.googleapis.com
- api.anthropic.com
- api.openai.com
- console.groq.com
- platform.openai.com
- console.anthropic.com

## 🌐 Serviços de fora que ele acessa
- abcdxyz.supabase.co
- aistudio.google.com
- api-dashboard.search.brave.com
- api.allorigins.win
- api.anthropic.com
- api.codetabs.com
- api.deepseek.com
- api.exemplo.com
- api.github.com
- api.groq.com
- api.mistral.ai
- api.openai.com
- api.perplexity.ai
- api.search.brave.com
- api.tavily.com
- api.x.ai
- app.tavily.com
- cdn.jsdelivr.net
- cdn.tailwindcss.com
- cdnjs.cloudflare.com
- codeload.github.com
- console.anthropic.com
- console.groq.com
- cors-anywhere.herokuapp.com
- corsproxy.io
- dev.to
- discuss.ai.google.dev
- esm.sh
- expo.dev
- fonts.googleapis.com
- fonts.gstatic.com
- generativelanguage.googleapis.com
- github.com
- google.serper.dev
- html.duckduckgo.com
- jsonp.afeld.me
- meuchat.local
- monica.im
- ollama.com
- openapi.monica.im
- openrouter.ai
- platform.deepseek.com
- platform.monica.im
- platform.openai.com
- portal.stf.jus.br
- portal.trt3.jus.br
- pt.wikipedia.org
- pypi.org
- r.jina.ai
- raw.github.com
- raw.githubusercontent.com
- registry.npmjs.org
- serper.dev
- shskwmhqxvkvsjifnyry.supabase.co
- stuartk.com
- stuk.github.io
- supabase.com
- thingproxy.freeboard.io
- translate.googleapis.com
- u.expo.dev
- unpkg.com
- www.calculojuridico.com.br
- www.gov.br
- www.jusbrasil.com.br
- www.npmjs.com
- www.perplexity.ai
- www.planalto.gov.br
- www.stf.jus.br
- www.stj.jus.br
- www.tjmg.jus.br
- xxxx.supabase.co

## 🧹 Arquivos com coisa da Replit
- ferramentas/ai-studio/js/rodar-projeto.js
- ferramentas/ai-studio/js/sk-repo.js
- ferramentas/ai-studio/kits/organizar.py
- ferramentas/ai-studio/kits/servir.py
- ferramentas/analisador-projeto.js
- ferramentas/analisador-universal.js
- ferramentas/banco-neon.js
- ferramentas/catalogador.js
- ferramentas/cirurgiao.js
- ferramentas/comparador-versoes.js
- ferramentas/corretor-auto.js
- ferramentas/mapeador.js
- ferramentas/meu-chat/js/11-online.js
- ferramentas/meu-chat/js/12-nuvem.js
- ferramentas/meu-chat/js/13-aovivo.js
- ferramentas/meu-chat/js/14-entrada.js
- ferramentas/meu-chat/js/33-contextos.js
- ferramentas/meu-chat/js/38-codigos.js
- ferramentas/meu-chat/js/45-mesa.js
- ferramentas/meu-chat/js/lib/ferramentas-lista.js
- ferramentas/meu-chat/js/lib/ferramentas-montadas.js
- ferramentas/meu-chat/js/lib/guia-maikon.js
- ferramentas/meu-chat/js/lib/guia-versoes.js
- ferramentas/meu-chat/js/lib/playground-replit.js
- ferramentas/meu-chat/js/lib/reconhecer.js
- ferramentas/meu-chat/sw.js
- ferramentas/montar.py
- ferramentas/oficina-v4.js
- ferramentas/preparador.js
- ferramentas/procurar.js
- ferramentas/projeto-lab.js
- ferramentas/raiox-pacotes.js
- ferramentas/raiox-projetos.js
- ferramentas/raiox-zip.js
- ferramentas/raiox.js
- ferramentas/restaurador.js
- js/30-projeto.js
- js/46-limpo.js
- js/47-abrir-github.js
- js/60-comparar.js
- js/80-terminal.js
- js/99-app.js
- js/lib/chat-eco.js
- js/lib/chat-oficial.js
- js/lib/expo-core.js
- js/lib/plano-core.js
- js/lib/sk-repo.js

## 🔁 Roteiro para recriar fora da Replit
1. Importar o projeto no Mini SK e tocar em 🏗️ Preparar → ✅ Fazer tudo (tira a Replit, cria os arquivos que faltam).
2. Backend: escolher onde ele vai ficar ligado (Render/Railway grátis) — ou pedir à IA para transformar as rotas em funções do Netlify/Vercel, usando a tabela "O que falta no backend".
3. Variáveis: cadastrar 8 variável(is) no servidor (lista acima).
4. Testar a prévia; se der erro, 🤖 Mandar os erros para a IA.
5. App: 📲 Instalável (PWA), 📦 APK ou 🖥️ Desktop (.exe) pelo 🏗️ Preparar.

## 🌳 Árvore de arquivos
```
├─ 📁 css/
│  └─ app.css
├─ 📁 ferramentas/
│  ├─ 📁 ai-studio/
│  │  ├─ 📁 icons/
│  │  │  ├─ icon-192.png
│  │  │  └─ icon-512.png
│  │  ├─ 📁 js/
│  │  │  ├─ celular-firme.js
│  │  │  ├─ conversa-celular.js
│  │  │  ├─ economico.js
│  │  │  ├─ editor-projeto.js
│  │  │  ├─ pacotes.js
│  │  │  ├─ partes-juntar.js
│  │  │  ├─ pc-acoes.js
│  │  │  ├─ pc-extras.js
│  │  │  ├─ ponte-pai.js
│  │  │  ├─ repo-ais.js
│  │  │  ├─ rodar-projeto.js
│  │  │  ├─ saldo-comum.js
│  │  │  ├─ sk-repo.js
│  │  │  ├─ voz-ais.js
│  │  │  ├─ voz-conversa.js
│  │  │  └─ zip-indice.js
│  │  ├─ 📁 kits/
│  │  │  ├─ juntar.py
│  │  │  ├─ organizar.py
│  │  │  ├─ servir.py
│  │  │  ├─ verificar.bat
│  │  │  ├─ verificar.sh
│  │  │  └─ voz-francisco.py
│  │  ├─ 📁 lib/
│  │  │  ├─ jszip.min.js
│  │  │  └─ segredos.js
│  │  └─ index.html
│  ├─ 📁 meu-chat/
│  │  ├─ 📁 css/
│  │  │  └─ app.css
│  │  ├─ 📁 docs/
│  │  │  ├─ cacabug.md
│  │  │  ├─ laboratorio.md
│  │  │  ├─ meuchat.md
│  │  │  ├─ minisk.md
│  │  │  └─ sk-juridico-html.md
│  │  ├─ 📁 icons/
│  │  │  ├─ icon-192.png
│  │  │  └─ icon-512.png
│  │  ├─ 📁 js/
│  │  │  ├─ 📁 lib/
│  │  │  │  ├─ cofre-arquivo.js
│  │  │  │  ├─ ferramentas-lista.js
│  │  │  │  ├─ ferramentas-montadas.js
│  │  │  │  ├─ guia-maikon.js
│  │  │  │  ├─ guia-versoes.js
│  │  │  │  ├─ jszip.min.js
│  │  │  │  ├─ nuvem-neon.js
│  │  │  │  ├─ playground-replit.js
│  │  │  │  ├─ reconhecer.js
│  │  │  │  ├─ saldo-comum.js
│  │  │  │  ├─ segredos.js
│  │  │  │  └─ voz-conversa.js
│  │  │  ├─ 00-base.js
│  │  │  ├─ 10-banco.js
│  │  │  ├─ 11-online.js
│  │  │  ├─ 12-nuvem.js
│  │  │  ├─ 13-aovivo.js
│  │  │  ├─ 14-entrada.js
│  │  │  ├─ 16-ver-nuvem.js
│  │  │  ├─ 20-provedores.js
│  │  │  ├─ 30-memoria.js
│  │  │  ├─ 33-contextos.js
│  │  │  ├─ 34-guia.js
│  │  │  ├─ 35-jeito.js
│  │  │  ├─ 36-gasto.js
│  │  │  ├─ 37-arquivos.js
│  │  │  ├─ 37-limpo.js
│  │  │  ├─ 38-codigos.js
│  │  │  ├─ 38-voz-conversa.js
│  │  │  ├─ 39-qr.js
│  │  │  ├─ 40-voz.js
│  │  │  ├─ 41-pronto.js
│  │  │  ├─ 42-testar.js
│  │  │  ├─ 43-links.js
│  │  │  ├─ 44-docs.js
│  │  │  ├─ 45-mesa.js
│  │  │  ├─ 50-internet.js
│  │  │  ├─ 60-previa.js
│  │  │  ├─ 70-texto.js
│  │  │  ├─ 80-chat.js
│  │  │  ├─ 85-config.js
│  │  │  ├─ 87-cofre.js
│  │  │  ├─ 90-backup.js
│  │  │  ├─ 91-restaurar.js
│  │  │  ├─ 95-ponte-lab.js
│  │  │  ├─ 99-app.js
│  │  │  ├─ janela-pc.js
│  │  │  └─ nuvem-embutida.js
│  │  ├─ index.html
│  │  ├─ LEIA-ME.txt
│  │  ├─ manifest.json
│  │  ├─ README.md
│  │  ├─ sw.js
│  │  └─ voz-francisco.py
│  ├─ analisador-corretor.js
│  ├─ analisador-projeto.js
│  ├─ analisador-universal.js
│  ├─ banco-neon.js
│  ├─ caca-sql.js
│  ├─ catalogador.js
│  ├─ chaves.js
│  ├─ cirurgiao-juridico.js
│  ├─ cirurgiao.js
│  ├─ comparador-versoes.js
│  ├─ corretor-auto.js
│  ├─ dependencias.js
│  ├─ desembrulhar.js
│  ├─ dissecador.js
│  ├─ dividir-juntar.js
│  ├─ gerador-eas.js
│  ├─ imagem.js
│  ├─ leitor-backup.js
│  ├─ leitor.js
│  ├─ mapeador.js
│  ├─ markdown.js
│  ├─ montar.py
│  ├─ oficina-v4.js
│  ├─ ordem.txt
│  ├─ playground.js
│  ├─ preparador.js
│  ├─ procurar.js
│  ├─ projeto-lab.js
│  ├─ pwa.js
│  ├─ raiox-pacotes.js
│  ├─ raiox-projetos.js
│  ├─ raiox-zip.js
│  ├─ raiox.js
│  ├─ restaurador.js
│  ├─ scanner-pro.js
│  └─ triagem.js
├─ 📁 icons/
│  ├─ icon-192.png
│  └─ icon-512.png
├─ 📁 js/
│  ├─ 📁 lib/
│  │  ├─ chat-eco.js
│  │  ├─ chat-oficial.js
│  │  ├─ expo-core.js
│  │  ├─ organizar-core.js
│  │  ├─ plano-core.js
│  │  └─ sk-repo.js
│  ├─ 00-core.js
│  ├─ 20-zip.js
│  ├─ 30-projeto.js
│  ├─ 40-ferramentas.js
│  ├─ 45-organizar.js
│  ├─ 46-limpo.js
│  ├─ 47-abrir-github.js
│  ├─ 48-repo.js
│  ├─ 50-relatorios.js
│  ├─ 60-comparar.js
│  ├─ 70-ia.js
│  ├─ 80-terminal.js
│  ├─ 99-app.js
│  ├─ janela-pc.js
│  └─ tema.js
├─ 📁 lib/
│  ├─ acorn.min.js
│  ├─ diff-LICENSE.txt
│  ├─ diff.min.js
│  ├─ jszip-LICENSE.md
│  ├─ jszip.min.js
│  └─ pako.min.js
├─ index.html
├─ LEIA-ME.md
├─ manifest.json
├─ README.md
└─ sw.js
```
