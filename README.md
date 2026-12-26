# Jarvis

Assistente de voz e texto para Windows, em português do Brasil. É um único arquivo Python que usa só a biblioteca padrão. Alguns recursos são instalados à parte, só se você quiser.

## O que ele faz

- **Dia a dia:** hora, clima, notícias, agenda, lembretes, timer e rotinas.
- **Computador:** volume, brilho, programas, janelas, arquivos, PDF, print, ditado e Wi-Fi.
- **Chrome e YouTube:** abas, grupos, busca, vídeos, legendas e resumo, por uma extensão própria.
- **WhatsApp:** lê e envia pelo aplicativo do PC, sempre depois da sua confirmação.
- **Consultas:** ações da B3, criptomoedas, CEP, CNPJ, feriados, DDD, FIPE, Selic, filmes, séries e Brasileirão.
- **Avisos:** preço de ação ou criptomoeda e jogos do seu time.
- **Conversa:** IA local pelo Ollama e, se você quiser, Gemini com a sua chave gratuita.

A lista de frases está em [COMANDOS.md](COMANDOS.md).

## Instalar

Você precisa de Windows 10 ou 11, Python 3.11 ou mais novo e Chrome ou Edge.

```
python jarvis.py --instalar
```

Para ter a IA local, instale o [Ollama](https://ollama.com) e rode `ollama pull gemma3:4b`.

## Chaves

Todas são opcionais e gratuitas. Cole cada uma na tela **Ajustes** do Jarvis, nunca no código nem na conversa. Elas ficam protegidas pelo Windows (DPAPI) na sua pasta de usuário.

| Serviço | Para quê |
|---|---|
| Gemini | Conversa |
| Fish Audio | Voz |
| brapi | Ações da B3 (sem chave, só quatro papéis) |
| TMDB | Filmes e séries |
| football-data.org | Brasileirão |
| CoinGecko | Só aumenta o limite das criptomoedas |

## Privacidade

- Seus dados ficam em `C:\Users\<você>\Jarvis`, fora desta pasta. **Nunca suba aquela pasta para o GitHub.**
- Mensagens do WhatsApp, conteúdo da tela, páginas e memórias são lidos só pela IA local.
- Vão para a internet: a conversa geral, se você usar o Gemini; as falas públicas, se usar a voz do Fish Audio; a escuta padrão, que usa o reconhecimento de voz do navegador; e o que cada consulta precisa enviar.
- O Jarvis não finaliza compras, não aposta, não digita senhas e não mexe em páginas de banco.

## Deixar do seu jeito

Copie `pessoal.exemplo.json` para `C:\Users\<você>\Jarvis\pessoal.json` e edite. Ali ficam os seus temas de notícia, apelidos de cidades, sites e os programas do modo jogo. O `.gitignore` já impede que ele seja enviado.

## Limites

- Os planos gratuitos atrasam os dados: cerca de 30 minutos na bolsa, e os placares não são ao vivo.
- Os sites e serviços mudam, e alguma função pode parar até ser corrigida.
- Foi feito para uso pessoal. Nada aqui é recomendação de investimento.

## Créditos

- This product uses the TMDB API but is not endorsed or certified by TMDB.
- Disponibilidade de filmes e séries: JustWatch.
- Dados de criptomoedas: CoinGecko. Bolsa: brapi. Dados do Brasil: BrasilAPI. Futebol: football-data.org.
- Clima: Open-Meteo. Mapas: OpenStreetMap.
- Programas e modelos baixados na instalação têm licenças próprias. Os modelos prontos do openWakeWord são só para uso não comercial.
