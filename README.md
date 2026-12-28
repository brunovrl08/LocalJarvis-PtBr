<p align="center">
  <img src="capa.png" alt="Jarvis, assistente de voz e texto para Windows" width="100%">
</p>

<h1 align="center">Jarvis</h1>

<p align="center">
  Assistente pessoal de voz e texto para Windows, em português do Brasil, com acesso pelo celular.
</p>

<p align="center">
  <a href="#recursos">Recursos</a> ·
  <a href="#instalação">Instalação</a> ·
  <a href="#pelo-celular">Pelo celular</a> ·
  <a href="#privacidade-e-segurança">Privacidade</a> ·
  <a href="COMANDOS.md">Comandos</a>
</p>

---

## Visão geral

O Jarvis entende pedidos do dia a dia, falados ou digitados, e age no seu computador. Você fala do seu jeito, pode se corrigir no meio da frase e continuar o assunto. Ele tem um núcleo animado que reage enquanto ouve, pensa e responde.

## Recursos

| Área | O que ele faz |
|---|---|
| **Rotina** | Hora, clima, notícias, agenda, lembretes, timer, rotinas com horário e rotinas ensinadas por você |
| **Computador** | Volume, brilho, tema, programas, janelas, arquivos, PDF, captura e gravação de tela, ditado e histórico do que foi copiado |
| **Saúde do PC** | Espaço em disco, memória, temperaturas e um check-up das próprias funções |
| **Visão** | Explica o que está na tela, lê QR Code, copia texto de imagens e clica no que você apontar |
| **Navegação** | Abas, grupos, favoritos, histórico, vídeos, legendas e resumos |
| **Pesquisa e compras** | Pesquisa no Google, no YouTube e dentro de lojas e sites, comparação de itens e ajuda para comprar |
| **Jogos** | Acompanha downloads dos principais launchers e baixa, atualiza, pausa ou cancela jogos na Steam |
| **Mensagens** | Leitura e envio no WhatsApp, sempre com a sua confirmação |
| **Consultas** | Ações, criptomoedas, CEP, CNPJ, FIPE, Selic, filmes, séries e Brasileirão |
| **Avisos** | Avisa sobre download, preço, internet, programa, memória, cotações e jogos do seu time |
| **Memória** | Guarda o que você pedir, continua o assunto, desfaz e aprende do seu jeito |
| **Outras IAs** | Pede textos e imagens a outros assistentes e lê a resposta |

## Pelo celular

Uma página do Jarvis no seu celular, com o mesmo visual do computador:

- conversar por texto ou fazer uma ligação, com a voz do próprio Jarvis;
- ver a tela do PC e ouvir o som, apenas para olhar;
- enviar e receber arquivos, links e textos;
- receber os avisos que você criou.

Cada aparelho precisa ser autorizado no computador. Lá você também pode bloquear o celular, parar a transmissão da tela e consultar o registro de acessos. Para usar fora de casa é preciso um programa de rede particular; a tela **Ajustes** mostra o passo a passo.

## Instalação

**Requisitos:** Windows 10 ou 11, Python 3.11 ou mais novo e Chrome ou Edge.

```
python jarvis.py --instalar
```

A instalação baixa componentes adicionais (mais de 1 GB) e pode ativar o chamado por voz junto com o Windows. Para desativar, diga *"não inicia mais com o Windows"*.

Se faltar algum componente, o próprio Jarvis avisa na tela. Chaves de serviços online são opcionais e devem ser coladas somente na tela **Ajustes**.

## Uso

```
"bom dia"
"abra o Spotify minimizado"
"me lembre de estudar amanhã às 15h"
"o que você está vendo?"
"me avisa quando o download terminar"
"manda o print pro celular"
```

A lista de exemplos está em [COMANDOS.md](COMANDOS.md).

## Personalização

Copie `pessoal.exemplo.json` para `C:\Users\<você>\Jarvis\pessoal.json` e ajuste temas de notícia, apelidos de cidades, sites e programas do modo jogo.

## Privacidade e segurança

- Seus dados ficam na pasta `Jarvis` do seu usuário. **Nunca publique essa pasta.**
- Mensagens, conteúdo da tela, páginas e memórias são processados no próprio computador.
- Alguns recursos usam a internet, como a conversa e a voz online, o reconhecimento de fala e as consultas.
- Pelo celular, ações que pedem confirmação não são executadas.
- Bancos, pagamentos e cofres de senha não aparecem na transmissão da tela.
- O Jarvis não finaliza compras, não faz apostas, não digita senhas e não mexe em páginas de banco.

## Limitações

- Ele pode entender errado. Diga *"não era isso"* para corrigir.
- Dados de planos gratuitos podem chegar com atraso, e os placares não são ao vivo.
- Mudanças em sites, programas e serviços podem interromper funções.
- Projeto de uso pessoal. Nenhuma informação é recomendação de investimento.

---

<sub>Alguns componentes baixados têm licenças próprias, e parte deles permite apenas uso não comercial.<br>
This product uses the TMDB API but is not endorsed or certified by TMDB.<br>
Fontes de dados: TMDB, JustWatch, CoinGecko, brapi, BrasilAPI, football-data.org, Open-Meteo e OpenStreetMap.</sub>
