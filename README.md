<p align="center">
  <img src="capa.png" alt="Jarvis, assistente de voz e texto para Windows" width="100%">
</p>

<h1 align="center">Jarvis</h1>

<p align="center">
  Assistente pessoal de voz e texto para Windows, em português do Brasil.
</p>

<p align="center">
  <a href="#recursos">Recursos</a> ·
  <a href="#instalação">Instalação</a> ·
  <a href="#privacidade-e-segurança">Privacidade</a> ·
  <a href="COMANDOS.md">Comandos</a>
</p>

---

## Visão geral

O Jarvis entende pedidos do dia a dia, falados ou digitados, e age no seu computador. Você fala do seu jeito, pode se corrigir no meio da frase e continuar o assunto.

## Recursos

| Área | O que ele faz |
|---|---|
| **Rotina** | Hora, clima, notícias, agenda, lembretes, timer e rotinas automáticas |
| **Computador** | Volume, brilho, programas, janelas, arquivos, PDF, captura de tela e ditado |
| **Navegação** | Abas, grupos, sites, vídeos, legendas e resumos |
| **Mensagens** | Leitura e envio no WhatsApp, sempre com a sua confirmação |
| **Consultas** | Ações, criptomoedas, CEP, CNPJ, FIPE, Selic, filmes, séries e Brasileirão |
| **Avisos** | Preços de ações e criptomoedas e jogos do seu time |

## Instalação

**Requisitos:** Windows 10 ou 11, Python 3.11 ou mais novo e Chrome ou Edge.

```
python jarvis.py --instalar
```

A instalação baixa componentes adicionais (mais de 1 GB) e pode ativar o chamado por voz junto com o Windows. Para desativar, diga *"não inicia com o Windows"*.

Se faltar algum componente, o próprio Jarvis avisa na tela. Chaves de serviços online são opcionais e devem ser coladas somente na tela **Ajustes**.

## Uso

```
"bom dia"
"abra o Spotify minimizado"
"me lembre de estudar amanhã às 15h"
"resuma essa página"
```

A lista completa está em [COMANDOS.md](COMANDOS.md).

## Personalização

Copie `pessoal.exemplo.json` para `C:\Users\<você>\Jarvis\pessoal.json` e ajuste temas de notícia, apelidos de cidades, sites e programas do modo jogo.

## Privacidade e segurança

- Seus dados ficam na pasta `Jarvis` do seu usuário. **Nunca publique essa pasta.**
- Mensagens, conteúdo da tela, páginas e memórias são processados no próprio computador.
- Alguns recursos usam a internet, como a conversa e a voz online, o reconhecimento de fala e as consultas.
- O Jarvis não finaliza compras, não faz apostas, não digita senhas e não mexe em páginas de banco.

## Limitações

- Dados de planos gratuitos podem chegar com atraso, e os placares não são ao vivo.
- Mudanças em sites e serviços podem interromper funções.
- Projeto de uso pessoal. Nenhuma informação é recomendação de investimento.

---

<sub>Alguns componentes baixados têm licenças próprias, e parte deles permite apenas uso não comercial.<br>
This product uses the TMDB API but is not endorsed or certified by TMDB.<br>
Fontes de dados: TMDB, JustWatch, CoinGecko, brapi, BrasilAPI, football-data.org, Open-Meteo e OpenStreetMap.</sub>
