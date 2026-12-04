# Wagner Rovigo

Arquiteto de sistemas multiagente, plataformas em tempo real e automação na **Rovigo Tech**.

Construo software ponta a ponta unindo engenharia full-stack, sistemas distribuídos, governança humana e agentes autônomos operando em produção.

---

## Projeto em destaque: Colmeia

**[colmeia.rovigotech.com.br](https://colmeia.rovigotech.com.br)**

Plataforma multiplayer onde pessoas e agentes de IA trabalham juntos no mesmo workspace, em tempo real: salas, conversas diretas, chamadas de voz e vídeo, aprovações humanas, agenda, rotinas, conectores e execução local no computador da equipe.

**Destaques de engenharia:**
- **Tempo real distribuído:** WebSockets com hibernação em 4 classes de Durable Objects (`RoomDO`, `AgentDO`, `PessoaDO`, `AgendaDO`), presença, streaming de respostas, filas assíncronas e agendamento exato por alarme.
- **Voz e vídeo com agentes:** chamadas WebRTC P2P com TURN, transcrição ao vivo, agentes participando por voz em 4 modos (`passivo`, `anota`, `mao`, `ativo`), interrupção natural (barge-in), compartilhamento de tela e segmentação local de fundo no navegador.
- **Segurança e governança:** aprovações humanas obrigatórias com rascunho editável, controle de acesso em 5 papéis com isolamento para clientes e convidados, auditoria encadeada por hash SHA-256, cofre AES-GCM 256 bits com rotação sem parada e entrega de segredos ponta a ponta (ECDH P-256 + HKDF-SHA-256 + AES-GCM).
- **Protocolos e extensibilidade:** API REST v1 idempotente com webhooks assinados em HMAC-SHA-256, servidores MCP próprios (agente e administração em 4 níveis de permissão), cliente MCP com política por ferramenta e telas interativas validadas em schema.
- **Base e escala:** monorepo TypeScript com 71 tabelas SQLite + busca full-text FTS5, 66 migrations versionadas, 288 suítes de testes automatizados e deploy gradual com verificação automática antes da promoção.
- **Multiplataforma:** aplicativo web SSR/PWA, app nativo Windows (Electron com conector embarcado), app Android (Capacitor com notificações push nativas) e conector local com permissões em 3 camadas.

---

## Foco técnico

| Área | Tecnologias e padrões |
| --- | --- |
| **Linguagens** | TypeScript, JavaScript, Python, SQL, PowerShell |
| **Front-end e apps** | React 19, React Router, Vite, Tailwind CSS, PWA, WebRTC, Web Audio API, Electron, Capacitor |
| **Back-end e edge** | Node.js, Hono, Cloudflare Workers, Durable Objects, Queues, R2, WebSockets, REST, MCP |
| **Dados e busca** | SQLite (D1), FTS5, PostgreSQL, pgvector, Drizzle ORM |
| **Segurança e qualidade** | WebCrypto (AES-GCM, ECDH P-256, HMAC-SHA-256), RBAC, auditoria por hash, Vitest, Oxlint |

---

## Contato

- Produto: [colmeia.rovigotech.com.br](https://colmeia.rovigotech.com.br)
- Instagram: [@rovigotech](https://instagram.com/rovigotech)
- E-mail: `wagrovigo@gmail.com`
