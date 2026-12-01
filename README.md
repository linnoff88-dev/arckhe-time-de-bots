ï»¿# Time de Bots ê¢â¬â seus bots no computador e na VPS, pela sua assinatura

[![Time de Bots](guia/assets/banner.jpg)](https://linnoff88-dev.github.io/arckhe-/guia/)

**ê°Å¸â¡Â§ê°Å¸â¡Â· [PortuguêÂªs](README.md) êÂ· ê°Å¸â¡Âºê°Å¸â¡Â¸ [English](README.en.md) êÂ· ê°Å¸â¡Âªê°Å¸â¡Â¸ [EspaêÂ±ol](README.es.md)**

## O que êÂ©

O Time de Bots êÂ© um kit gratuito do ARCKHÉ que instala um painel de bots no seu computador Linux ou Mac, ou
numa VPS. Cada bot tem nome, avatar, papel, memêÂ³ria e tarefas agendadas, e vocêÂªs conversam sozinhos ou em
grupo (`@bot`). As respostas vêÂªm da **sua assinatura** do Claude ou do Codex, pelo login normal do programa
oficial, sem chave de API e sem cobranêÂ§a por uso. VocêÂª pode ter vêÂ¡rios times separados na mesma mêÂ¡quina.
Precisa de Node.js 22+ e de uma conta Claude ou ChatGPT com Codex.

## ê°Å¸ââ Guia de uso

Guia completo (landing + passo a passo): **https://linnoff88-dev.github.io/arckhe-/guia/**

## O que tem aqui

| Pasta | O que êÂ© |
|---|---|
| `app/` | O app de bots (Electron, licenêÂ§a MIT, ver `app/LICENSE`). SêÂ³ trocamos o nome visêÂ­vel: [`kit/MUDANCAS-NO-APP.md`](kit/MUDANCAS-NO-APP.md) |
| `kit/instalar.sh` | Confere Node/npm, instala dependêÂªncias, baixa os arquivos do app e roda os 193 testes |
| `kit/iniciar.sh` | Abre o app; `--instancia <nome>` cria outro time separado; tira qualquer chave de API do ambiente |
| `kit/scripts/conferir-resposta.mjs` | Prova que a resposta êÂ© real pela assinatura (nêÂ£o modo demonstraêÂ§êÂ£o) e grava em `kit/verificacao/` |
| `kit/vps/` | Modo servidor: tela virtual + acesso pelo navegador **sêÂ³ por têÂºnel SSH**, serviêÂ§o que sobe sozinho, vêÂ¡rias instêÂ¢ncias |
| `kit/prompts/` | Pedidos prontos para o Claude Code ou o Codex instalar e conferir por vocêÂª |

## TrêÂªs jeitos de usar

| Onde | Para quem | Como abre |
|---|---|---|
| **No seu computador** (Linux ou Mac) | quem quer os bots êÂ  mêÂ£o | `kit/iniciar.sh` |
| **Outro time na mesma mêÂ¡quina** | separar pessoal e trabalho, ou um time por cliente | `kit/iniciar.sh --instancia trabalho` |
| **Numa VPS** | bots e tarefas agendadas ligados 24 h, acessados de qualquer lugar | `kit/vps/nova-instancia.sh principal 1` + têÂºnel SSH |

## O processo, do inêÂ­cio ao fim

Quem faz: ê°Å¸Â§Â  vocêÂª numa sessêÂ£o com o assistente êÂ· ê¢Å¡â¢ê¯Â¸Â script do kit êÂ· ê°Å¸Â¤â agente/modelo.

| # | Passo | Comando / arquivo | Quem |
|---|---|---|---|
| 1 | Baixar o kit | `git clone https://github.com/linnoff88-dev/time-de-bots.git && cd time-de-bots` | ê°Å¸Â§Â  |
| 2 | Instalar e testar (193 testes) | `kit/instalar.sh` | ê¢Å¡â¢ê¯Â¸Â |
| 3 | Entrar na sua conta (uma vez, no terminal) | `claude` ou `codex login` | ê°Å¸Â§Â  |
| 4 | Conferir uma resposta real pela assinatura | `node kit/scripts/conferir-resposta.mjs` | ê¢Å¡â¢ê¯Â¸Â |
| 5 | Abrir o app | `kit/iniciar.sh` | ê¢Å¡â¢ê¯Â¸Â |
| 6 | Em Settings ê¢â â AI subscription, escolher Claude ou Codex e criar o primeiro bot | no app | ê°Å¸Â§Â  |
| 7 | (Opcional) outro time separado | `kit/iniciar.sh --instancia trabalho` | ê¢Å¡â¢ê¯Â¸Â |
| 8 | (VPS) preparar o servidor, com usuêÂ¡rio comum que tenha sudo | `kit/vps/instalar-vps.sh` | ê¢Å¡â¢ê¯Â¸Â |
| 9 | (VPS) instalar o Claude Code ou o Codex no servidor e entrar na conta pelo SSH | `claude` ou `codex login --device-auth` | ê°Å¸Â§Â  |
| 10 | (VPS) ligar uma instêÂ¢ncia | `kit/vps/nova-instancia.sh principal 1` | ê¢Å¡â¢ê¯Â¸Â |
| 11 | (VPS) abrir pelo navegador via têÂºnel | `ssh -N -L 6081:127.0.0.1:6081 usuario@servidor` ê¢â â `http://localhost:6081/vnc.html` | ê°Å¸Â§Â  |
| 12 | Preferir que o assistente faêÂ§a 2ê¢â¬â11 por vocêÂª | [`kit/prompts/`](kit/prompts/) | ê°Å¸Â¤â |

## O que foi testado (09/11/2026)

| Teste | Resultado |
|---|---|
| Testes do app (`npm test`) no Linux ARM64 | 193 de 193 |
| Testes do app numa VPS Ubuntu 24.04 x86_64 (4 vCPU, 15 GB) | 193 de 193 |
| Resposta real pela assinatura Claude (modelo haiku) | recebida em 3,8 s, login `claude.ai` |
| Duas instêÂ¢ncias ao mesmo tempo no computador | abertas, dados separados |
| Duas instêÂ¢ncias como serviêÂ§o na VPS | ativas, portas sêÂ³ em 127.0.0.1 |
| Resposta real na VPS, Codex, voz, navegador na nuvem, Composio | **nêÂ£o testados** |

## Cuidados

- **SêÂ³ assinatura.** O app sêÂ³ aceita o login `claude.ai` do Claude Code ou o login do Codex. O `kit/iniciar.sh`
  remove `ANTHROPIC_API_KEY`/`OPENAI_API_KEY` do ambiente para nada ir para cobranêÂ§a por API sem vocêÂª ver.
- **Limites continuam.** A assinatura tem limites de uso e termos do provedor; o painel nêÂ£o aumenta isso.
- **Login êÂ© seu.** Nunca cole token ou senha no chat do assistente; o login êÂ© feito por vocêÂª no terminal.
- **VPS fechada.** Nada fica aberto para a internet: VNC e navegador ouvem sêÂ³ em 127.0.0.1, vocêÂª entra por têÂºnel SSH.
- **Software experimental**, sem garantia. Teste primeiro com uma instêÂ¢ncia descartêÂ¡vel e faêÂ§a backup de
  `~/.local/share/arckhe-time-de-bots/` antes de atualizar.
- No Linux, o sandbox do Electron precisa de um ajuste com sudo: [`kit/COMO-LIGAR-SANDBOX.md`](kit/COMO-LIGAR-SANDBOX.md).

## DêÂºvidas comuns

- **Composio e navegador na nuvem:** Composio liga os bots a outros apps seus (e-mail, agenda, planilhas), com conta e chave da prêÂ³pria Composio; o navegador na nuvem êÂ© um computador separado, hospedado por vocêÂª, onde o bot navega enquanto vocêÂª assiste. Os dois vêÂªm desligados.
- **Outra porta SSH ou chave prêÂ³pria:** `ssh -i ~/.ssh/minha-chave -p 2222 -N -L 6081:127.0.0.1:6081 usuario@servidor`. Porta 6081 ocupada no seu computador: `-L 7081:127.0.0.1:6081` e abra `http://localhost:7081/vnc.html`.
- **"Login do Claude: NêÆO" no `conferir-resposta.mjs`:** rode `claude` no mesmo usuêÂ¡rio que abre o app e entre com a conta Claude (nêÂ£o chave de API); confira com `claude auth status`. Na VPS, depois do login: `systemctl --user restart time-de-bots@principal`.

## LicenêÂ§a

Kit, guia e prompts do ARCKHÉ: [MIT](LICENSE). O app em `app/` tem a prêÂ³pria licenêÂ§a MIT e avisos de terceiros
(`app/LICENSE`, `app/THIRD_PARTY_NOTICES.md`), mantidos como a licenêÂ§a pede.

---

Feito pelo [ARCKHÉ AI](https://ARCKHÉ AI).

---

Projeto  - ARCKHÉe