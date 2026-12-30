# Escritório de Contabilidade ABC

Site institucional de um escritório de contabilidade de São Paulo.

> Projeto de estudo. A empresa, os contatos e o cenário descritos aqui são fictícios.

## Contexto

O Escritório de Contabilidade ABC atende empresas de todos os portes desde 2005. Até agora, os novos clientes chegavam quase sempre por indicação, e o escritório não tinha um site próprio.

Isso criava três problemas no dia a dia:

- Quem recebia a indicação procurava o escritório na internet e não encontrava informações oficiais.
- A equipe respondia por telefone, várias vezes ao dia, às mesmas perguntas sobre serviços, endereço e horário.
- Boa parte dos interessados pesquisava pelo celular, muitas vezes entre um compromisso e outro.

## Objetivo

Dar ao escritório uma presença oficial na internet, para que um possível cliente consiga, em poucos minutos e pelo celular:

1. Conhecer o escritório e saber se ele é confiável.
2. Descobrir se o serviço de que precisa é oferecido.
3. Entrar em contato por telefone, e-mail ou formulário.

## Público

Donos de pequenas e médias empresas que procuram um contador, e pessoas físicas que precisam declarar o Imposto de Renda.

## Páginas

| Página | O que responde ao visitante |
|---|---|
| `index.html` | Quem é o escritório, com missão, visão e valores |
| `sobre.html` | Qual é a história e por que escolher o escritório |
| `servicos.html` | Quais serviços são oferecidos |
| `contato.html` | Como falar com a equipe e em que horário |

## Tecnologias

- HTML5 semântico
- CSS3 (Grid, Flexbox e variáveis), sem frameworks
- Fonte Schibsted Grotesk, incluída no projeto

O layout é feito primeiro para celular e se adapta a tablets e computadores.

## Organização dos arquivos

```
├── index.html
├── sobre.html
├── servicos.html
├── contato.html
├── css/style.css     Estilos de todas as páginas
├── fonts/            Fonte e sua licença
└── img/              Ilustração da capa
```

## Como rodar

Abra o `index.html` no navegador. Não é preciso instalar nada.

Para ver a versão mobile no computador, abra as ferramentas do desenvolvedor (F12) e ative o modo de dispositivo (Ctrl+Shift+M).

## Próximos passos

- Conectar o formulário de contato a um serviço de envio. Hoje ele valida os campos, mas não envia a mensagem.
