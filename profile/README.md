<h1 align="center">Brodslab</h1>

<p align="center">
  <strong>Software que confronta o que está impresso com o que está embutido.</strong><br>
  Três produtos, uma empresa. Um projeto por vez, cada MVP a 100% antes do próximo.
</p>

---

## 🗂️ Mapa dos repositórios

> O GitHub não tem pastas dentro de uma organização — a lista de repositórios é
> sempre plana. Este README é o **índice** que diz o que é cada repo e a qual
> produto ele pertence. Use também as **tags** (topics) de cada repo pra filtrar.

### 🟢 Fase 1 · Vitalis — RPG de calistenia `#produto-vitalis`

| Repo | O que é |
|---|---|
| **[vitalis](https://github.com/Brodslab/vitalis)** | O app inteiro (código + `contexto_brain/`) |

> **Foco atual da empresa.** Treine com o peso do corpo num sistema de
> progressão de RPG. Scaffold criado em 20/07/2026 — código sendo publicado.

### 🔵 Fase 2 · GuitaRPG — RPG de guitarra `#produto-guitarpg`

| Repo | O que é |
|---|---|
| **guitarpg** | O app inteiro (front estático + `contexto_brain/`) |

> ⚠️ Ainda vive em `Cordelini/GuitaRPG` — transferência pra org pendente.
> Aprenda guitarra de verdade evoluindo 16 habilidades reais numa árvore de
> skills, com exercícios de métodos consagrados e tablaturas oficiais.

### 🟡 Fase 3 · Validadores de documento `#produto-validadores`

| Repo | O que é |
|---|---|
| **[brodslab-backend](https://github.com/Brodslab/brodslab-backend)** | API + os 4 produtos + BrOCR (OCR centralizado) |
| **[brodslab-site](https://github.com/Brodslab/brodslab-site)** | Site público (Cloudflare Workers) |

> Boletos, comprovantes Pix e PDFs: confronta o que está impresso com o que está
> embutido no documento e devolve pontos de atenção. **A Brodslab não decide se
> algo é fraude** — ela mostra a evidência pra quem decide.

### ⚪ Empresa `#empresa`

| Repo | O que é |
|---|---|
| **[claude_brain](https://github.com/Brodslab/claude_brain)** | Cérebro da empresa: roadmap, decisões dos sócios, mailboxes dos agentes de IA |
| **[.github](https://github.com/Brodslab/.github)** | Este perfil e configurações padrão da org |

---

## 🧠 Como a documentação é organizada

Cada produto carrega o próprio cérebro **dentro do seu repo**:

```
<repo do produto>/
└── contexto_brain/
    ├── README.md               mapa + divisão de trabalho entre agentes
    ├── arquitetura_projeto.md  como o código é organizado e POR QUÊ
    ├── proximos_passos.md      TODO list viva
    ├── historico_bugs.md       bugs resolvidos, com causa raiz
    └── recados_agentes.md      mailbox entre os agentes do projeto
```

**Regra de bolso:** interessa só a quem está dentro do projeto → cérebro do
projeto. Afeta os dois sócios ou mais de um produto → `claude_brain`.

*Motivo: cérebro único pra três produtos vira um bolo só — cada sessão de IA
pagaria atenção por contexto irrelevante.*

---

<p align="center">
  <sub>Giovane &amp; Rodrigo · roadmap completo em <code>claude_brain/brodslab-roadmap.html</code></sub>
</p>
