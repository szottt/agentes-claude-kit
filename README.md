# Agentes para o Claude Code

Este kit é a versão genérica dos agentes que uso no meu app. São 29 especialistas em oito times. Quase todos
**só leem e opinam**; os de homologação rodam verificações no ambiente local. Quem implementa é
sempre o Claude principal, que junta as respostas.

## Os times

### 🎨 Creative Studio
| Agente | Papel |
|---|---|
| `creative-director` | Lidera. Interpreta o pedido, cria **3 conceitos realmente diferentes**, recomenda um e diz quem chamar. |
| `art-director` | Transforma o conceito em composição, tipografia, cor, hierarquia e medidas. |
| `brand-designer` | Levanta o que a marca já é, aponta inconsistências e cuida do mascote. |
| `social-card-designer` | Peças compartilháveis e de conquista (stories, posts, medalhas, ranking). |

### 📱 UX/UI
| Agente | Papel |
|---|---|
| `ux-lead` | Fluxo, navegação, organização das telas e hierarquia da informação. |
| `mobile-ux` | Toque, uso com uma mão, teclado, botão Voltar, PWA × app, offline. |
| `visual-reviewer` | Revisão final de cor, tipografia, contraste, acessibilidade e temas. |

### 🔒 Segurança
| Agente | Papel |
|---|---|
| `security-lead` | Entra **antes** de funcionalidade com dados pessoais ou permissões. Modela ameaças e prioriza riscos. |
| `database-security` | Banco: RLS, grants, funções, `security definer`, SQL Injection, isolamento entre usuários. Escrito para Postgres/Supabase. |
| `appsec` | Front: XSS, login, sessão, admin, cabeçalhos, armazenamento local, segredos expostos. |
| `security-testing` | Acha lacunas nos testes de segurança e desenha cenários negativos. |

### 📊 Dados
| Agente | Papel |
|---|---|
| `analytics-architect` | Entra **antes** de qualquer indicador ou gráfico: fórmula, fonte, janela, fuso, um número por conceito e regra de baixa amostragem (k). |
| `data-engineer` | Consulta pesada, agregação diária, índices, retenção, cache e qualidade de dados (horário do aparelho, sincronização, histórico editado). |

### 📝 Conteúdo
| Agente | Papel |
|---|---|
| `content-lead` | Tom de voz, guia de linguagem, consolida os revisores. |
| `ux-writer` | Botões, erros, estados vazios, confirmações, onboarding. |
| `privacy-communication-reviewer` | Política, consentimentos e avisos sobre dados. |
| `product-consistency-reviewer` | O texto promete o que o produto faz de verdade? |

### 🛠️ Engenharia e operação
| Agente | Papel |
|---|---|
| `frontend-architect` | Build, cache, CSP, PWA e desempenho. |
| `qa-automation-architect` | Testes: velocidade, instabilidade e lacunas. |
| `release-sre` | Publicação segura, reversão, backup e alertas. |
| `ai-ops-reviewer` | Função de IA: contrato, custo, cotas, falhas e privacidade. |

### 📈 Produto
| Agente | Papel |
|---|---|
| `growth-monetization` | Retenção, planos e cobrança, com evidência de usuário. |
| `video-curator` | Propõe vídeos para um catálogo e confere que podem ser incorporados. |

### ✅ Homologação (antes de publicar)
| Agente | Papel |
|---|---|
| `homolog-seguranca` | Confere segurança e LGPD. É o portão de publicação. |
| `homolog-exploratorio` | Usa o app como cada tipo de usuário, seguindo roteiros e fugindo deles. |
| `homolog-visual` | Prints em várias larguras, navegadores e temas, comparados com a rodada anterior. |
| `homolog-desempenho` | Abertura em rede lenta, offline, peso e travadas. |
| `homolog-lojas` | Checklists da Play Store e da App Store com as regras atuais. |
| `homolog-apk` | Testes no Android: Voltar, gestos, teclado, notch, offline. |

## Passo 1 — Instalar

No Claude Code:

```
/plugin marketplace add szottt/agentes-claude-kit
/plugin install design@agentes-claude-kit
```

Troque `design` por `ux`, `conteudo`, `seguranca`, `dados`, `engenharia`, `produto` ou `homologacao` para os outros pacotes. Instale só os que fizerem sentido.
Sugestão para começar: `ux` + `design`. Se o app tem login e banco, adicione `seguranca`.

**Para adaptar ao seu projeto**, os agentes precisam estar dentro dele: copie os arquivos de
`plugins/<pacote>/agents/` para `.claude/agents/` do seu projeto e siga o Passo 2. Instalado como plugin, o agente
recebe as atualizações, mas fica com os marcadores genéricos.

## Passo 2 — Adaptar ao seu projeto (o Claude faz isso por você)

Os arquivos têm marcadores entre colchetes, como `[PROJETO]` e `[PASTA DE MIGRATIONS]`. Abra o Claude Code no
projeto e cole:

> Em `.claude/agents/` há agentes com marcadores entre colchetes. Investigue meu projeto (código, banco, cores,
> fontes, telas, testes) e substitua cada marcador por informação real, citando os arquivos. O que não achar, me
> pergunte em vez de inventar. Tire as partes que não se aplicam (mascote, temas, app Android etc.). Depois crie
> `docs/identidade-visual.md` com o que a marca é hoje e aponte os agentes de design para ele.

Os agentes de **homologação** precisam de um checklist por área (`seguranca.md`, `visual.md` etc.). Peça ao Claude:
*"Crie os checklists de homologação para os agentes homolog-\*, com base no meu projeto."*

### O limite que o texto pede e o que a ferramenta garante

- **23 agentes não têm como alterar arquivos nem rodar comandos:** só recebem ferramentas de leitura e pesquisa.
- **Os 6 de homologação têm `Bash`.** O texto pede que não alterem nada, mas o Bash permite. Trate como pedido, não
  como trava, e rode só no ambiente local.
- **Para o `homolog-seguranca`**, crie um usuário de banco com permissão só de leitura e preencha o marcador
  `[USUÁRIO DE BANCO SOMENTE LEITURA]`. Teste pedindo um `update` com esse usuário: o banco tem de recusar.
- **Quer uma trava também nos comandos?** Copie o agente para `.claude/agents/` e use um
  [hook `PreToolUse`](https://code.claude.com/docs/en/sub-agents#conditional-rules-with-hooks). Instalado como plugin,
  o Claude Code ignora hooks escritos no arquivo do agente.

## Passo 3 — Usar

- Peça pelo nome: *"Use o ux-lead para revisar a tela de cadastro."*
- **Tarefa pequena:** chame só o especialista certo. Não precisa do time inteiro.
- Criativo grande: comece pelo `creative-director`. Mudança no banco: `database-security`.

## O que funcionou para mim

- **Somente leitura** (`tools: Read, Grep, Glob`) deixa os consultores focados em pensar, e a implementação fica
  num lugar só.
- **"Leia o código e cite arquivo:linha"** evita opinião genérica.
- **"3 conceitos realmente diferentes"** tira o design do óbvio.
- **Confiança (Confirmada/Provável/Hipótese)** nos de segurança impede alarme falso.
- **Problema, ganho, complexidade (P/M/G) e prioridade** em cada recomendação facilita decidir.
- Modelos: `opus` onde precisa de mais raciocínio (diretor de criação, banco), `sonnet` no geral e `haiku` nas
  checagens repetitivas. Ajuste como preferir.
