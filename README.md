# SEXTA-FEIRA

Assistente pessoal com IA que roda no meu notebook. Reúne notas do Obsidian, agenda e conversa por voz em uma única tela, com uma personagem animada.

![Tela da SEXTA-FEIRA](tela.png)

## O que ela faz

- **Conversa por texto ou voz**, em português do Brasil.
- **Consulta a agenda e cria compromissos** no Google Agenda e no Outlook.
- **Abre as notas do Obsidian** a partir de um arco de pastas.
- **Lê e escreve em uma pasta própria**, que funciona como memória.
- **Anima a personagem** de acordo com o volume da voz.

## Como funciona

```mermaid
flowchart LR
    A[Navegador<br>HTML, CSS e JavaScript] -->|pergunta| B[Servidor local<br>Python]
    B -->|pergunta, agenda e notas| C[Claude<br>linha de comando]
    C -->|resposta| B
    B -->|texto| D[edge-tts<br>voz neural]
    D -->|áudio| A
```

## Tecnologias

| Parte | Tecnologia |
| --- | --- |
| Servidor | Python 3.11+, só com `http.server` da biblioteca padrão |
| Interface | HTML, CSS e JavaScript, sem framework |
| Respostas | Claude, pela linha de comando |
| Voz | edge-tts (voz `pt-BR-FranciscaNeural`) |
| Escuta | Reconhecimento de voz do navegador |
| Notas | Obsidian |
| Clima | Open-Meteo |

## Limites e privacidade

- O servidor atende apenas em `127.0.0.1` e recusa pedidos de outros sites.
- A assistente não tem acesso ao terminal.
- Na agenda, ela consulta e cria. Não edita nem apaga.
- Esvaziar a lixeira exige confirmação.
- As perguntas e o contexto vão para o Claude, e o texto falado vai para o serviço de voz da Microsoft. O projeto não é 100% offline.

## Situação do projeto

Projeto pessoal em desenvolvimento. Este repositório apresenta a ideia e a arquitetura. O código não está incluído, porque a versão atual usa meus dados pessoais.

## Autor

**Marcos Vinícius Pimenta**, estudante de Análise e Desenvolvimento de Sistemas.

[LinkedIn](https://linkedin.com/in/marcosvpimenta) · [GitHub](https://github.com/Marcospimentaadv)
