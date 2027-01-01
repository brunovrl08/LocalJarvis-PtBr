<p align="center">
  <img src="capa.png" alt="Jarvis, assistente de voz e texto para Windows" width="100%">
</p>

<h1 align="center">Jarvis</h1>

<p align="center">
  Assistente pessoal de voz e texto para Windows, em português do Brasil, com acesso pelo celular.
</p>

<p align="center">
  <a href="#novidades-desde-a-20">Novidades</a> ·
  <a href="#recursos">Recursos</a> ·
  <a href="#instalação">Instalação</a> ·
  <a href="#pelo-celular">Pelo celular</a> ·
  <a href="#jarvis-lite">Jarvis Lite</a> ·
  <a href="#privacidade-e-segurança">Privacidade</a> ·
  <a href="COMANDOS.md">Comandos</a>
</p>

---

## Visão geral

O Jarvis entende pedidos do dia a dia, falados ou digitados, e age no seu computador. Você fala do seu jeito, pode se corrigir no meio da frase e continuar o assunto. Ele tem um núcleo animado que reage enquanto ouve, pensa e responde.

## Novidades desde a 2.0

Versão atual: **3.1**

### Comandos mais naturais
- **Vários pedidos em uma frase:** *"abra o YouTube, depois vá para a segunda aba"*.
- **Um lugar dentro de outro:** o Jarvis entende *"o YouTube do Google"* ou *"o WhatsApp do navegador"* e abre no lugar certo.
- **Hora marcada:** *"abre o YouTube às 20h"* ou *"daqui a 10 minutos fecha o Discord"*. Consulte com *"o que está marcado?"* e cancele com *"cancela isso"*.
- **Volume:** *"aumenta o volume em 10"* agora soma 10, e *"para 10"* deixa em 10.

### Botões sem nome
- Clica em botões que só têm um desenho, como a engrenagem ou os três pontinhos.
- Entende posição e ordem: *"o de cima"*, *"o segundo"*.
- Pede confirmação ou pergunta qual é, e a imagem é analisada no próprio computador.

### Instalação e atualização
- Na primeira instalação, você escolhe a pasta.
- Dá para mudar o Jarvis de lugar depois.
- *"Verifique atualizações"* busca a versão nova, pede confirmação e instala. Se a nova não abrir, a anterior volta.
- No computador, o botão **Versão** mostra as notas de cada lançamento.

### Correções e estrutura
- A IA local volta a tentar sozinha quando não inicia de primeira.
- A conversa espera menos quando o serviço online demora.
- O registro de erros não é mais apagado a cada abertura.
- O código instalado fica separado em pastas, e há uma cópia de reserva se alguma parte falhar.

### Jarvis Lite
- Nova versão leve, para computadores mais simples. [Veja abaixo](#jarvis-lite).

## Recursos

| Área | O que ele faz |
|---|---|
| **Rotina** | Hora, clima, notícias, agenda, lembretes, timer, ações com hora marcada, rotinas com horário e rotinas ensinadas por você |
| **Computador** | Volume, brilho, tema, programas, janelas, arquivos, PDF, captura e gravação de tela, ditado e histórico do que foi copiado |
| **Saúde do PC** | Espaço em disco, memória, temperaturas e um check-up das próprias funções |
| **Visão** | Explica o que está na tela, lê QR Code, copia texto de imagens e clica no que você apontar, mesmo em botões só com desenho |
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

1. Baixe o `jarvis.py` na [versão mais recente](https://github.com/brunovrl08/LocalJarvis-PtBr/releases).
2. Para clicar em botões pelo desenho, baixe também o `olhos-do-jarvis.zip` (cerca de 120 MB) e deixe na mesma pasta.
3. Rode:

```
python jarvis.py --instalar
```

**Vem da 1.0 ou 2.0?** Instale a 3.1 à mão uma vez. Depois, é só pedir *"verifique atualizações"*.

**Mudar de pasta:** use o arquivo `Mudar o Jarvis de lugar`, dentro da pasta do Jarvis. Depois, carregue a extensão do navegador de novo.

A instalação baixa componentes adicionais (mais de 1 GB) e pode ativar o chamado por voz junto com o Windows. Para desativar, diga *"não inicia mais com o Windows"*.

Se faltar algum componente, o próprio Jarvis avisa na tela. Chaves de serviços online são opcionais e devem ser coladas somente na tela **Ajustes**.

## Uso

```
"bom dia"
"abra o Spotify minimizado"
"me lembre de estudar amanhã às 15h"
"o que você está vendo?"
"me avisa quando o download terminar"
"abra o YouTube, depois vá para a segunda aba"
"daqui a 10 minutos fecha o Discord"
"verifique atualizações"
"manda o print pro celular"
```

A lista de exemplos está em [COMANDOS.md](COMANDOS.md).

## Jarvis Lite

Feito para computadores modestos (por exemplo, 8 GB de RAM e Windows 10). Usa o mesmo núcleo, com menos peso, e pode ficar instalado sem se misturar com o completo.

Baixe o `jarvis_lite.py` no lançamento `lite-v1.0` e rode:

```
python jarvis_lite.py --instalar
```

- A conversa usa um serviço online e, se ele falhar ou demorar, a **sua própria conta da Cloudflare**. A tela de conexão aparece na primeira vez.
- Recados, telas, páginas, arquivos e memórias não são enviados para a nuvem.
- **Não tem:** IA local, página do celular, chamado por voz com a janela fechada, PDF, clique pelo desenho e leitura ou resumo de tela, páginas e mensagens.

## Personalização

Copie `pessoal.exemplo.json` para `pessoal.json`, dentro da pasta do Jarvis, e ajuste temas de notícia, apelidos de cidades, sites e programas do modo jogo.

## Privacidade e segurança

- Seus dados ficam na pasta do Jarvis (por padrão, a `Jarvis` do seu usuário). **Nunca publique essa pasta.**
- Mensagens, conteúdo da tela, páginas e memórias são processados no próprio computador.
- Alguns recursos usam a internet, como a conversa e a voz online, o reconhecimento de fala e as consultas.
- Pelo celular, ações que pedem confirmação não são executadas.
- Bancos, pagamentos e cofres de senha não aparecem na transmissão da tela.
- O Jarvis não finaliza compras, não faz apostas, não digita senhas e não mexe em páginas de banco.

## Limitações

- Ele pode entender errado. Diga *"não era isso"* para corrigir.
- Dados de planos gratuitos podem chegar com atraso, e os placares não são ao vivo.
- Mudanças em sites, programas e serviços podem interromper funções.
- Ações com hora marcada precisam do Jarvis aberto. Com mais de 10 minutos de atraso, ele avisa e não executa.
- Projeto de uso pessoal. Nenhuma informação é recomendação de investimento.

---

<sub>Alguns componentes baixados têm licenças próprias, e parte deles permite apenas uso não comercial.<br>
This product uses the TMDB API but is not endorsed or certified by TMDB.<br>
Fontes de dados: TMDB, JustWatch, CoinGecko, brapi, BrasilAPI, football-data.org, Open-Meteo e OpenStreetMap.</sub>
