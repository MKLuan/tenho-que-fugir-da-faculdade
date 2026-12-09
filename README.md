# Tenho que Fugir da Faculdade

**Serious game de criptografia** · Resolução Discreta de Problemas · Ciência da Computação, Centro Universitário do Estado do Pará · Prof. Pedro Girotto

Último dia do semestre. As férias começaram há 10 minutos… e você ficou trancado no laboratório do 4º andar. Para chegar em casa e jogar GTA 6 no PS5, é preciso descer andar por andar quebrando uma cifra diferente em cada um.

> **Jogar agora:** `https://<usuario>.github.io/<repositorio>/` (substituir pelo link do GitHub Pages)

## As fases

| Fase | Lugar | Cifra | Desafio |
| --- | --- | --- | --- |
| 1 | Laboratório, 4º andar | César | Ler a chave no quadro, decifrar o post-it e girar o cadeado da caixinha para pegar a gazua |
| 2 | Biblioteca, 3º andar | Pigpen | Devolver os livros caídos às seções certas e decifrar os símbolos das lombadas com a chave da bibliotecária |
| 3 | Banheiro, 2º andar | Atbash | Achar a cola de Discreta numa das cabines e decifrar a mensagem do espelho |
| 4 | Cantina, 1º andar | A1Z26 | Converter o código do aviso da atendente em números para liberar o super lanchão |
| 5 | Portaria, térreo | Quadrado de Polybius | Decifrar a folha da catraca com a tabela do mural |

Não é quiz: o jogador encontra a mensagem cifrada num objeto e a regra em outro, decifra e usa a resposta no cenário. Ao concluir cada fase, um cartão explica como a cifra funciona e como resolver.

## Recursos

- Cenas animadas entre as fases (o chão desaba, a porta cai, o túnel da descarga…)
- Dicas sutis no botão da lâmpada
- Anotações salvas no espelho e na catraca, para decifrar aos poucos
- Tela final com tempo, dicas usadas, recorde e as 5 cifras aprendidas
- Funciona no computador e no celular; efeitos sonoros sintetizados, com opção de desligar

## Como jogar localmente

Não precisa instalar nada. Baixe o repositório e abra o `index.html` em qualquer navegador moderno.

## Como publicar no GitHub Pages

1. Envie os arquivos para um repositório público.
2. Em **Settings → Pages**, escolha a branch `main` e a pasta `/ (root)`.
3. Em um ou dois minutos, o jogo fica disponível em `https://<usuario>.github.io/<repositorio>/`.

## Controles

| Ação | Controle |
| --- | --- |
| Investigar objetos | Clique ou toque |
| Digitar respostas | Teclado |
| Confirmar | Enter ou OK |
| Fechar janelas | Esc ou ✕ |

## Tecnologias

HTML, CSS e JavaScript puro, em um único arquivo (`index.html`). Cenários em SVG, sons gerados com a Web Audio API. Sem frameworks e sem servidor.

## Estrutura do repositório

```
.
├── index.html   # o jogo completo
├── README.md    # este arquivo
└── docs/
    └── GDD.pdf  # Game Design Document
```

## Equipe

- Nome 1 (matrícula)
- Nome 2 (matrícula)
- Nome 3 (matrícula)
