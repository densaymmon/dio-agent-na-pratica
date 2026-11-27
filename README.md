# DIO Agent na Prática

Desafio de Projeto da [DIO](https://dio.me): configure o [DIO Agent](https://github.com/digitalinnovationone/dio-agent) e use as skills dele para estudar, praticar e planejar a sua carreira.

## Como fazer

1. Clique em **Use this template** para criar a sua cópia deste repositório.
2. Siga os passos abaixo, copiando cada prompt para o DIO Agent.
3. Preencha a seção [Minha entrega](#minha-entrega) e entregue o link da sua cópia na DIO.

## 1. Configure o DIO Agent

- Instale um harness. Recomendamos o [Google Antigravity](https://antigravity.google/docs), mas qualquer um [da lista do DIO Agent](https://github.com/digitalinnovationone/dio-agent#-comece-em-3-passos) funciona.
- Baixe o [DIO Agent](https://github.com/digitalinnovationone/dio-agent) em **Code**, **Download ZIP**, e extraia.
- No harness, abra a pasta que tem o arquivo `AGENTS.md` e mande:

```
Oi!
Quem é você e como pode me ajudar nos meus estudos na DIO?
```

Se ele se apresentar como DIO Agent, está tudo certo.

## 2. Estudar

Troque o conceito pelo que você quer entender:

```
Me explica o que é uma skill de um agente de IA.
Meu nível: uso IA no dia a dia, mas nunca configurei um agente.
```

## 3. Praticar

Use um desafio em que você travou ou este exemplo:

```
Estou travado em um Desafio de Código da DIO.
O desafio pede a soma de todos os números de 1 até N.
Meu código imprime só o último número, não a soma:
let n = parseInt(gets());
let soma = 0;
for (let i = 1; i <= n; i++) {
  soma = i;
}
print(soma);
Me ajuda a destravar sem dar a resposta pronta.
```

## 4. Planejar

Preencha os colchetes com a sua Trilha:

```
Quero montar um plano de estudos.
Trilha: [link do seu Bootcamp ou Formação]
Objetivo: concluir em [4 semanas].
Meu nível: [iniciante, intermediário ou avançado].
Tempo: [1 hora por dia, de segunda a sexta].
```

## Bônus: seu próximo passo

Se você quer construir com IA:

```
Quero escolher meu próximo passo na Carreira AI Builder.
Quero construir: [um app para os pedidos do meu negócio].
Programação: [nenhuma, o básico ou trabalho com isso].
Objetivo: [tirar uma ideia do papel].
```

---

## Minha entrega

### Configure

<img width="1079" height="455" alt="image" src="https://github.com/user-attachments/assets/2e340396-fc43-41db-962f-6b81bcaf57f9" />


### Estudar

Me explique como o copilot funciona no dia a dia? Ele fica aberto na minha maquina enquanto trabalho e vai me auxiliando? Ou somente quando eu abro ele?

Depende um pouco de qual Copilot você está falando, mas nos estudos de programação da DIO normalmente o pessoal se refere ao GitHub Copilot. Vou te explicar como ele funciona na prática (e comentar rapidinho sobre o da Microsoft caso seja ele):

1. GitHub Copilot (para programação, no VS Code e outras IDEs)

Ele funciona dos dois jeitos ao mesmo tempo, mas dentro do seu editor de código (não no computador inteiro):

Rodando em segundo plano enquanto você digita (automático):
Você instala ele como uma extensão no VS Code (ou IntelliJ, PyCharm, etc.). Enquanto a extensão estiver ativa, sempre que você abrir o editor e começar a escrever um código ou um comentário, ele analisa o arquivo aberto e mostra sugestões em texto cinza (autocompletar inteligente).
  
Quer aceitar? Aperta Tab.

Não quer? Continua digitando ou aperta Esc.

Nota: Ele não fica "vigiando" seus outros programas; ele olha apenas o contexto do código no seu editor.

Quando você chama ele (sob demanda):

Chat lateral: Você abre a aba do Copilot Chat dentro do próprio VS Code para fazer perguntas, pedir explicações de um erro, gerar testes ou planejar uma função.

  
Edição rápida (Inline Chat): Você seleciona um trecho de código, aperta um atalho (como Ctrl + I no VS Code) e pede: "refatore isso" ou "corrija esse bug".

Dica de ouro para quem está estudando na DIO: você pode pausar o autocompletar clicando no ícone do Copilot na barra inferior do VS Code. Isso é ótimo quando você quer forçar o cérebro a lembrar a sintaxe e a lógica sozinho, ligando ele só quando travar ou quiser revisar!

### Praticar

<img width="1077" height="532" alt="image" src="https://github.com/user-attachments/assets/3a778df6-ce9b-41ca-b01d-44a71d985207" />


### Planejar

Quero escolher meu próximo passo na Carreira AI Builder.
- O que quero construir com IA: um bot de atendimento do whatsapp para diversos nichos como lojas, clinicas medicas e odontologicas, confeitarias. E que faz atendimento de pacientes, marca e altera agenda, tira duvidas, faz cadastro de estoque, cria catalogo para fazer pedidos e finaliza a compra no whatsapp
- Minha experiência com programação:não tenho experiencia sei apenas o conceito de logica de programação
- Meu objetivo: iniciar uma nova carreira na area de ti, construir sistemas para vender e ter uma renda fixa com isso

Você já chegou com uma ideia muito bem definida — saber exatamente qual problema quer resolver e para quais nichos (lojas, clínicas e confeitarias) faz toda a diferença na hora de aprender na prática.

Considerando o seu momento atual e o que você quer construir, aqui vai a minha recomendação:

Caminho recomendado: Inteligência Artificial Aplicada a Negócios (e, caso você ainda não tenha feito a base Inteligência Artificial na Prática, vale começar por ela primeiro para montar seu plano de ação). Depois dessa trilha, se quiser se aprofundar na parte de programação para transformar sua solução em uma plataforma maior, você pode seguir para Desenvolvimento de SaaS com IA e Claude Code.


Por que combina com você:

Respeita o seu ponto de partida: como você ainda não tem experiência prática com programação e conhece só o conceito de lógica, começar por uma trilha de nível básico evita que você trave logo no início com código complexo.

  
Atende direto ao seu bot de WhatsApp: o que você descreveu (atender pacientes e clientes, marcar agenda, tirar dúvidas, consultar estoque e fechar pedidos) envolve conectar vários serviços e fluxos automáticos — exatamente o tipo de automação que você aprende a montar sem código usando o n8n (uma ferramenta visual para integrar aplicativos e automatizar tarefas).

  
Coloca seu sistema de pé mais rápido para validar com clientes reais: você aprende a criar um produto digital usando vibe coding no Lovable (construir aplicações descrevendo o que você precisa em linguagem natural, com você guiando e ajustando cada etapa), o que ajuda você a testar sua ideia com comércios e clínicas antes mesmo de escrever sistemas complexos do zero. E, mais pra frente, se quiser atuar também como pessoa desenvolvedora e criar um SaaS (um sistema vendido por assinatura na internet para vários clientes usarem ao mesmo tempo), a trilha de SaaS entra como um ótimo segundo passo.


O que você vai construir: um produto digital funcional com interface criada por vibe coding no Lovable e conectado a automações de processos no n8n.


Antes de começar: como você já tem a noção de lógica de programação, já tem o principal para entender condições e fluxos ("se o cliente escolher X, faça Y"). Se ainda não tiver feito a Formação de base (Inteligência Artificial na Prática), vale passar por ela antes; e vale lembrar que, na DIO, as Formações ficam disponíveis para assinantes DIO PRO e DIO Global (você pode conferir os detalhes e o catálogo atual em dio.me e dio.me/planos).


Próximo passo: a decisão final é sempre sua! Se esse caminho fizer sentido para você, posso te ajudar a montar um plano de estudos organizado com metas e ritmo semanal para essa Formação (ou para revisar algum conceito de lógica e automação antes de começar).
### Como foi para você

## Como foi para você

Durante este desafio, percebi na prática como um agente de IA pode ser muito útil para otimizar o meu tempo, tanto na hora de estudar quanto para realizar tarefas e tocar projetos.

Na parte prática com código, quando travei em uma etapa, entendi que o ideal é parar e analisar cada passo para encontrar onde está o erro — muitas vezes é apenas um detalhe simples de sintaxe que passa despercebido — em vez de tentar apagar e começar tudo de novo.

Também montei um plano de estudos para organizar minha trilha e percebi que fazer a programação no papel é fácil, mas o verdadeiro desafio é colocar tudo em prática na rotina do dia a dia. Mesmo assim, deixar anotado exatamente o que fazer e quantas horas dedicar ajuda muito a manter o foco.

Se eu pudesse resumir o que aprendi nesse processo: faça tudo com calma e foque em entender bem os conceitos, em vez de tentar decorar regras.
