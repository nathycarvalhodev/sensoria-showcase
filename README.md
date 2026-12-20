[Português](README.md) | [English](README.en.md)

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=220&color=0:2563EB,50:4F46E5,100:7C3AED&text=Sens%C3%B3ria&fontSize=72&fontColor=ffffff&fontAlignY=38&desc=Sistema%20de%20gest%C3%A3o%20integrada%20para%20rede%20de%20SPAs&descSize=20&descAlignY=60" width="100%" alt="Sensória, sistema de gestão integrada para rede de SPAs" />

![Print do sistema](print.png)


<br />

![React](https://img.shields.io/badge/React-18-2563EB?style=for-the-badge&logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-5-7C3AED?style=for-the-badge&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-3-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-banco%20de%20dados-336791?style=for-the-badge&logo=postgresql&logoColor=white)

<br />

**[▶ Testar a demonstração](https://nathycarvalhodev.github.io/sensoria/)** · dados de exemplo, sem precisar instalar nada

</div>

---

## 👋 Oi, eu sou a Nathália

Eu sou a Nathália Carvalho, engenheira de software e desenvolvedora fullstack júnior. Na Territorialize, de agosto de 2025 a maio de 2026, eu liderei a equipe júnior de automação e IA e participei da construção de sistemas que rodam a operação de empresas de verdade, no dia a dia.

O Sensória é um desses projetos. Este README é o manual dele, escrito por mim, do jeito que eu explicaria para uma pessoa que nunca viu o sistema: o que ele é, para quem ele serve, o que cada área faz e como você pode testar tudo com calma.

Se você só tem dois minutos, clique no link da demonstração aqui em cima e navegue pelas telas. Se você quer entender o tamanho da coisa, continue lendo. Eu organizei o texto em partes curtas, com tabelas, para você pular direto para o que te interessa.

---

## 📑 Sumário

1. [O que é o Sensória](#-o-que-é-o-sensória)
2. [Para quem ele foi feito](#-para-quem-ele-foi-feito)
3. [O problema que ele resolve](#-o-problema-que-ele-resolve)
4. [Resultados e impacto](#-resultados-e-impacto)
5. [O Sensória em números](#-o-sensória-em-números)
6. [Mapa das áreas do sistema](#-mapa-das-áreas-do-sistema)
7. [Galeria de telas](#-galeria-de-telas)
8. [Funcionalidades por área](#-funcionalidades-por-área)
9. [Fluxos passo a passo](#-fluxos-passo-a-passo)
10. [Tecnologias usadas](#-tecnologias-usadas)
11. [Como o sistema funciona por dentro, em linguagem simples](#-como-o-sistema-funciona-por-dentro-em-linguagem-simples)
12. [Meu papel no projeto](#-meu-papel-no-projeto)
13. [Como testar a demonstração](#-como-testar-a-demonstração)
14. [Observações honestas](#-observações-honestas)
15. [Glossário rápido](#-glossário-rápido)

---

## 🌿 O que é o Sensória

O Sensória é um sistema de gestão integrada feito para uma rede de SPAs no Rio de Janeiro.

Na prática, ele é o lugar onde a operação inteira da rede acontece:

* a cliente agenda um serviço pelo celular;
* a recepção vê a agenda do dia e confirma o atendimento;
* a profissional consulta a própria escala e o próprio fechamento;
* a unidade acompanha clientes, caixa e relatórios dela;
* a administração enxerga a rede toda, com financeiro, indicadores e configurações.

Tudo isso no mesmo sistema, com as mesmas regras para todo mundo. Nada de cada unidade trabalhando de um jeito, com uma planilha diferente e um caderno de anotações do lado do telefone.

Em uma frase: **o Sensória é o sistema operacional do negócio**. Agendamento, atendimento, pagamento, avaliação, comissão e indicador passam por aqui.

---

## 👥 Para quem ele foi feito

O sistema tem quatro perfis de usuário. Cada perfil entra, cai na tela certa e só vê o que faz sentido para o papel dele.

| Perfil | Quem é na vida real | O que a pessoa faz no sistema |
| --- | --- | --- |
| 🛠️ Administração | Quem comanda a rede | Vê todas as unidades, o financeiro, os indicadores, as configurações e a auditoria |
| 🏪 Franquia e unidade | Quem gerencia uma unidade | Opera agenda, clientes, profissionais, caixa e relatórios da própria unidade |
| 💆 Profissional | Terapeuta que atende no SPA | Vê a própria agenda, a escala, o ponto, a meta e o fechamento |
| 📱 Cliente | Quem compra os serviços | Agenda pelo celular, usa vouchers, acompanha o clube e gerencia a conta |

Esse cuidado com perfil não é detalhe. É o que garante, por exemplo, que uma unidade não veja os clientes da outra, que a profissional só veja a agenda dela e que a cliente nunca caia em uma tela administrativa sem querer.

Além dos quatro perfis, o sistema tem páginas públicas, para quem ainda não é cliente conhecer os serviços e os clubes, e telas de totem, pensadas para atendimento presencial na unidade.

---

## 🧩 O problema que ele resolve

Antes de um sistema como esse, uma rede de SPAs costuma operar com uma colcha de retalhos:

* um software antigo para a agenda;
* planilhas para controlar vouchers e clubes;
* mensagens de WhatsApp soltas para confirmar horário;
* relatórios montados na mão, todo mês, juntando dados de várias fontes;
* cada unidade resolvendo o mesmo problema do seu próprio jeito.

O resultado é previsível. Voucher controlado no papel some. Comissão calculada na mão gera discussão. O financeiro precisa bater dados de cinco lugares para fechar o mês. E ninguém consegue responder com confiança uma pergunta simples, como "qual unidade está performando melhor?".

O Sensória resolve isso juntando tudo em um ambiente só, com regras centralizadas e isolamento por unidade. Traduzindo:

* **Regra única:** validade de voucher, política de cancelamento e cálculo de comissão valem igual para a rede toda.
* **Isolamento por unidade:** cada unidade enxerga só os dados dela. A administração enxerga tudo.
* **Registro de tudo:** o que aconteceu fica guardado, com histórico e auditoria, em vez de depender da memória de alguém.

---

## 🎯 Resultados e impacto

Aqui eu não vou inventar porcentagem bonita para enfeitar o texto. O impacto do Sensória aparece no jeito de operar, e dá para descrever com fatos do próprio contexto do projeto:

| Fato do projeto | O que isso muda na operação |
| --- | --- |
| Rede de 5 unidades no mesmo sistema | A administração enxerga a rede toda em um lugar só, e cada unidade continua vendo apenas os dados dela |
| Catálogo com 89 serviços | Serviço, preço e descrição ficam em um cadastro único, em vez de cada unidade manter a própria lista |
| 4 clubes de fidelidade | Venda, benefício, uso e renovação do clube ficam registrados no sistema, com tela própria para acompanhar vencimento |
| Operação sem planilha solta | Voucher, clube, comissão e atendimento nascem registrados no sistema, com histórico e auditoria, em vez de depender de arquivo paralelo e memória de alguém |
| Agenda e financeiro no mesmo lugar | O atendimento marcado já conversa com pagamento, comissão e relatório, então o fechamento do mês não precisa juntar dados de várias fontes na mão |

Em resumo: a rede troca a colcha de retalhos por uma regra única. Quem atende, quem gerencia a unidade e quem comanda a rede olham para a mesma informação, cada um no seu perfil. É esse o resultado que o sistema entrega no dia a dia, sem número inventado.

---

## 🔢 O Sensória em números

Estes são os números reais do contexto para o qual o sistema foi construído:

| Item | Número |
| --- | --- |
| Unidades da rede | 5 |
| Serviços catalogados | 89 |
| Clubes de fidelidade | 4 |
| Páginas do sistema | 186 |
| Perfis de usuário | 4 |

São 186 páginas porque o sistema não é só uma agenda bonita. Ele cobre administração, financeiro, indicadores, CRM, marketing, comunicação, área da cliente, área da profissional, área da franquia, páginas públicas e totem. Cada área dessa lista tem telas próprias, que eu detalho mais abaixo.

---

## 🗺️ Mapa das áreas do sistema

Pense no Sensória como uma casa com vários cômodos. Este é o mapa:

| Área | Para que serve | Quem usa |
| --- | --- | --- |
| Dashboard | Visão geral da rede ou da unidade, com os números do dia | Administração e franquia |
| Agenda | Agendamentos, bloqueios, lista de espera e atendimento a domicílio | Administração, franquia e profissional |
| Clientes e CRM | Cadastro, histórico, anamnese, segmentos, scores e réguas de relacionamento | Administração e franquia |
| Profissionais | Equipe, escalas, ponto, metas, comissões e fechamento | Administração, franquia e profissional |
| Serviços e produtos | Catálogo com os 89 serviços, produtos e estoque | Administração |
| Clubes e assinaturas | Os 4 clubes de fidelidade, venda, renovação e benefícios | Administração, franquia e cliente |
| Vouchers | Criação, venda, uso e controle de vouchers | Administração, franquia e cliente |
| Vendas | Metas, ranking de consultoras e fechamento de comissões de venda | Administração |
| Financeiro | Contas a pagar e a receber, fluxo de caixa, DRE, comissões e repasses | Administração e franquia |
| BI e indicadores | LTV, RFM, coortes, previsões e análises por unidade e serviço | Administração |
| Relatórios | Ocupação, horários de pico, cancelamentos, faltas e produtividade | Administração e franquia |
| Comunicação | Central de WhatsApp, campanhas, modelos de mensagem e chat interno | Administração e franquia |
| Marketing | Campanhas, indicações, promoções e segmentação | Administração |
| Avaliações | Notas e comentários das clientes depois do atendimento | Administração e cliente |
| Área da cliente | Portal no celular para agendar, ver vouchers, clube e conta | Cliente |
| Área da profissional | Agenda, escala, ponto, meta e perfil público | Profissional |
| Área da franquia | Operação completa da unidade em um painel próprio | Franquia |
| Páginas públicas | Site institucional, catálogo, clubes e agendamento aberto | Qualquer pessoa |
| Totem | Check-in, loja, vouchers e pesquisa de satisfação na unidade | Cliente na unidade |
| Configurações | Unidades, usuários, permissões, integrações e políticas | Administração |

---

## 📸 Galeria de telas

Agora o passeio visual. As telas abaixo são da demonstração, com dados de exemplo criados só para apresentação. Nenhuma cliente real aparece aqui. Em cada figura eu conto o que olhar primeiro, como se a gente estivesse folheando o manual juntas e juntos.

### Figura 1: a agenda do dia, profissional por profissional

![Agenda do Sensória em grade de horários, com uma coluna para cada profissional](agenda.png)

*Figura 1: a agenda é uma grade de horários com uma coluna para cada profissional. Cada bloco colorido é um atendimento, com serviço e status. Dá para filtrar por unidade e buscar cliente, sem precisar ligar para a unidade para saber quem está atendendo.*

### Figura 2: a base de clientes com score e última visita

![Lista de clientes do Sensória, com indicadores no topo e tabela de clientes](clientes.png)

*Figura 2: a tela de clientes junta indicadores no topo, como clientes ativos e risco de churn, com a tabela da base. Cada linha mostra unidade, última visita, total gasto e score. É aqui que a equipe decide quem merece um contato de relacionamento.*

### Figura 3: a visão geral da rede em uma tela só

![Dashboard do Sensória com visão geral da rede, alertas e faturamento](print.png)

*Figura 3: esta é a visão geral que abre este README. Ela resume a proposta do Sensória: agenda, clientes, clubes, financeiro e alertas conversando no mesmo ambiente, para a rede inteira trabalhar com a mesma informação.*

Se alguma tela te deixou curiosa ou curioso, o link da demonstração está no topo deste README. Clique e explore com calma, porque os dados são de exemplo e nada quebra.

---

## ✨ Funcionalidades por área

Agora eu vou abrir cada cômodo e mostrar o que tem dentro. Pode ler só as áreas que te interessam.

### 🛠️ Administração

É o centro de controle da rede. Daqui, quem comanda enxerga tudo:

* **Dashboard da rede**, com os principais números do dia e atalhos para o que precisa de atenção.
* **Gestão de unidades**, com configuração própria para cada uma das 5 unidades.
* **Usuários e permissões**, para criar acessos e definir o perfil de cada pessoa.
* **Auditoria**, para saber quem fez o quê e quando, incluindo auditoria de clientes.
* **Configurações gerais**, como políticas de agendamento, política de cancelamento, regras de pagamento antecipado e peculiaridades de cada unidade.
* **Importação e exportação de dados**, além de backup e tela de saúde do sistema.
* **Testes de fluxos**, uma área interna para conferir se os caminhos principais do sistema estão se comportando como deveriam.

### 📅 Agenda e atendimentos

O coração da operação diária:

* **Agenda visual** dos atendimentos, organizada por unidade, profissional e horário.
* **Bloqueios de horário**, para folgas, manutenções e pausas da equipe.
* **Escala de trabalho** das profissionais, com gestão de escalas de quem trabalha como MEI.
* **Lista de espera**, para aproveitar encaixes quando um horário libera.
* **Atendimento a domicílio**, com agenda própria e regiões de atendimento configuráveis.
* **Controle de faltas**, com histórico de não comparecimento por cliente.
* **Políticas de cancelamento e remarcação** aplicadas pelo próprio sistema, sem depender de alguém lembrar da regra.

### 👩 Clientes e CRM

Aqui mora o relacionamento com quem compra:

* **Cadastro completo de clientes**, com perfil, histórico de atendimentos e ficha de anamnese.
* **CRM com segmentos**, para agrupar clientes por comportamento e perfil.
* **Scores de cliente**, com configuração dos critérios e painel de acompanhamento.
* **Réguas de relacionamento**, com histórico do que já foi enviado para cada pessoa.
* **Avaliações**, para acompanhar a satisfação depois de cada atendimento.
* **Programa de indicações**, para a cliente indicar amigas e a rede acompanhar o resultado.

### 💆 Profissionais

A equipe também tem o espaço dela:

* **Cadastro de profissionais**, com perfil individual e portfólio público de cada uma.
* **Escalas e registro de ponto**, para organizar quem trabalha quando.
* **Metas individuais**, com acompanhamento do progresso.
* **Fechamento e comissões**, com os valores de cada profissional calculados pelo sistema.
* **Ranking de profissionais**, para a gestão enxergar desempenho com dados, não com achismo.

### 🛍️ Serviços, produtos e estoque

* **Catálogo de serviços** com os 89 serviços da rede, incluindo fotos e descrições.
* **Cadastro de produtos** vendidos nas unidades.
* **Estoque com movimentações**, para saber o que entrou, o que saiu e o que está acabando.

### 🎟️ Clubes, assinaturas e vouchers

Essa é uma das partes mais importantes para a receita recorrente da rede:

* **Os 4 clubes de fidelidade**, com planos, benefícios e regras próprias.
* **Venda de clubes** direto pelo sistema, com acompanhamento de assinantes.
* **Renovações**, com tela própria para não deixar clube vencer sem ninguém perceber.
* **Assinaturas**, com painel, planos e lista de assinantes.
* **Vouchers completos**: criação, venda, validade, uso no atendimento e controle de saldo.
* **Promoções e pacotes**, para campanhas comerciais sem bagunçar o catálogo.

### 💰 Financeiro

O financeiro foi feito para fechar o mês sem sofrimento:

* **Contas a pagar e contas a receber**, com categorias e fornecedores.
* **Fluxo de caixa** e **DRE**, para enxergar a saúde do negócio.
* **Despesas recorrentes**, para não lançar a mesma conta todo mês na mão.
* **Inadimplência**, com visão de quem está devendo.
* **Comissões**, com regras configuráveis, apuração, metas e fechamento.
* **Valores das terapeutas**, com regras claras de quanto cada atendimento gera.
* **Repasses para hotel parceiro**, com regras próprias de divisão, relatório detalhado e configuração específica, porque uma das unidades funciona dentro de um hotel e tem um modelo financeiro diferente das outras.
* **Transações e extrato do gateway de pagamento**, para conferir o que entrou de verdade.
* **Projeções e comparativos**, além de análise financeira por unidade e por serviço.

### 📊 BI e indicadores

BI é a sigla para inteligência de negócio. Em português claro: transformar os dados da operação em respostas.

* **Painel de BI** com os indicadores principais da rede.
* **LTV**, que mostra quanto uma cliente vale ao longo do tempo.
* **RFM**, que classifica clientes por recência, frequência e valor de compra.
* **Coortes**, para acompanhar grupos de clientes ao longo dos meses.
* **Previsões**, para ajudar a gestão a se planejar.
* **Análises por unidade e por serviço**, para saber onde está o resultado.

### 📈 Relatórios

* Ocupação da agenda e horários de pico.
* Cancelamentos e faltas, com relatórios dedicados.
* Produtividade da equipe e ranking de profissionais.
* Central de relatórios, com relatórios agendados e histórico do que já foi gerado.
* Repasses de hotel em formato de relatório, prontos para conferência.

### 💬 Comunicação e WhatsApp

A cliente vive no WhatsApp, então o sistema também:

* **Central de WhatsApp**, para conversar com as clientes sem sair do sistema.
* **Campanhas de mensagem**, com segmentação para falar com o público certo.
* **Modelos de mensagem** reutilizáveis, para confirmações, lembretes e avisos padronizados.
* **Configurações de comunicação**, incluindo regras de envio por unidade.
* **Chat interno**, para a equipe se falar dentro do próprio sistema.
* **Fila de escalação**, para nenhum atendimento ficar esquecido.

### 📣 Marketing e vendas

* **Campanhas de WhatsApp** e **segmentação** de público.
* **Indicações** acompanhadas do começo ao fim.
* **Promoções** configuráveis.
* **Dashboard de vendas**, com metas, ranking de consultoras e fechamento de comissões de venda.
* **Minha meta**, para cada consultora acompanhar o próprio resultado.

### 📱 Área da cliente

Um portal pensado para o celular, no formato de aplicativo:

* **Início** com atalhos para o que a cliente mais usa.
* **Agendar** um serviço em poucos toques.
* **Meus agendamentos**, para ver, remarcar ou cancelar.
* **Meu clube**, com benefícios e uso do plano.
* **Meus vouchers**, com saldo e validade.
* **Indicações**, para convidar amigas.
* **Avaliação** depois do atendimento.
* **Conta completa**: dados pessoais, endereços, formas de pagamento, notificações, senha, ajuda e termos.

### 🌸 Área da profissional

* **Minha agenda**, com os atendimentos do dia.
* **Minha escala** e **registro de ponto**.
* **Meu fechamento**, com comissões e valores a receber.
* **Minha meta**, com o progresso do mês.
* **Meu perfil profissional**, que também vira uma página pública de portfólio.
* **Atendimentos a domicílio** atribuídos a ela.

### 🏪 Área da franquia

Quem gerencia uma unidade tem um painel só dela:

* **Dashboard da unidade**, com os números da loja.
* **Agenda, clientes e profissionais** da unidade.
* **Financeiro da unidade**, com caixa e relatórios próprios.
* **Relatórios da unidade** e **configurações** do que a unidade pode ajustar.
* Tudo isolado: uma unidade não enxerga os dados da outra.

### 🌐 Páginas públicas e totem

* **Site institucional** com apresentação da rede, serviços e unidades.
* **Catálogo de clubes** aberto para quem quer conhecer antes de comprar.
* **Agendamento público e autoatendimento**, para a cliente marcar sem precisar ligar.
* **Página de indicação** e **avaliação pública**.
* **Portfólio público da profissional**, para a cliente escolher quem vai atender.
* **Totem na unidade**, com telas de atração, identificação, check-in, loja, carrinho, vouchers e pesquisa de satisfação.

### 🔌 Integrações

O sistema conversa com serviços externos para não obrigar ninguém a digitar a mesma coisa duas vezes:

* **Gateway de pagamento brasileiro**, para PIX, cartão, boleto e link de pagamento, com confirmação automática quando o pagamento cai.
* **WhatsApp**, com número por unidade, mensagens automáticas e campanhas.
* **Atendimento centralizado**, para organizar conversas de suporte.
* **Plataforma parceira de agendamentos**, com sincronização, painel de controle e tratamento de conflitos de horário.
* **Webhooks**, que são avisos automáticos entre sistemas, com registro para auditoria quando algo precisa ser investigado.
* **Automações e IA** apoiando tarefas repetitivas, segmentação de clientes, previsões e a organização da comunicação, sempre com a equipe no controle do que é enviado.

---

## 🔁 Fluxos passo a passo

Funcionalidade solta é uma coisa. O que importa é como as peças se encaixam no dia a dia. Estes são quatro fluxos reais do sistema.

### Fluxo 1: agendar um atendimento

1. A cliente entra no portal pelo celular, ou a recepção abre a agenda da unidade.
2. Ela escolhe a unidade, o serviço e, se quiser, a profissional.
3. O sistema mostra só os horários realmente livres, já considerando escala, bloqueios e atendimentos marcados.
4. A cliente confirma. Se houver pagamento antecipado configurado, ela paga ali mesmo.
5. O agendamento aparece na agenda da unidade e na agenda da profissional.
6. A cliente recebe a confirmação automática pelo WhatsApp.
7. Perto do horário, o sistema envia o lembrete. Se ela precisar remarcar ou cancelar, a política da rede é aplicada automaticamente.
8. Depois do atendimento, a cliente é convidada a avaliar. A nota entra nos relatórios e no histórico dela.

### Fluxo 2: vender um clube de fidelidade

1. A consultora apresenta os 4 clubes e ajuda a cliente a escolher o plano.
2. A venda é registrada no sistema, na tela de venda de clubes.
3. O pagamento é feito pelo gateway, por PIX, cartão ou boleto.
4. Quando o pagamento é confirmado, o clube é ativado na conta da cliente.
5. A cliente passa a ver o clube no portal dela, com benefícios e uso.
6. A cada atendimento, o sistema debita o benefício conforme a regra do plano.
7. Perto do vencimento, a tela de renovações mostra quem precisa ser contatada, e a equipe age antes de perder a cliente.
8. A venda entra nas metas da consultora, no ranking e no financeiro, sem lançamento manual duplicado.

### Fluxo 3: fechar o financeiro do mês

1. Durante o mês, cada venda, clube, voucher e atendimento já nasce registrado com valor, unidade e responsável.
2. As contas a pagar e a receber vão sendo lançadas, e as despesas recorrentes entram sozinhas.
3. O gateway confirma os pagamentos e o sistema baixa as cobranças automaticamente.
4. A gestão confere o fluxo de caixa, a inadimplência e o extrato do gateway.
5. As comissões das profissionais e das consultoras são apuradas pelas regras configuradas.
6. O repasse do hotel parceiro é calculado pela regra própria dele e conferido no relatório específico.
7. Com tudo batendo, a gestão lê o DRE e os comparativos por unidade e decide o próximo passo com número na mão, não com impressão.

### Fluxo 4: falar com a cliente pelo WhatsApp

1. Um evento acontece no sistema: agendamento criado, lembrete de horário, voucher comprado, clube perto de vencer.
2. O sistema prepara a mensagem usando o modelo configurado para aquele evento.
3. A mensagem sai pelo número da unidade certa, para a cliente reconhecer de onde veio.
4. Se a cliente responder, a conversa cai na central de WhatsApp, junto do histórico dela.
5. Para campanhas, a equipe escolhe um segmento de clientes, revisa a mensagem e dispara de forma organizada.
6. Tudo fica registrado: o que foi enviado, para quem e quando. Nada se perde em celular pessoal de funcionário.

---

## 🧰 Tecnologias usadas

| Camada | Tecnologia | Para que serve aqui |
| --- | --- | --- |
| Interface | React 18 | Construir as 186 páginas e os componentes reutilizáveis |
| Linguagem | TypeScript 5 | Dar segurança ao código e evitar erro bobo em produção |
| Ferramenta de build | Vite 5 | Desenvolvimento rápido e entrega otimizada |
| Estilo | Tailwind CSS 3 | Visual consistente, responsivo e rápido de manter |
| Componentes | Radix e shadcn/ui | Botões, diálogos, menus e formulários acessíveis |
| Rotas | React Router 6 | Navegação entre as áreas de cada perfil |
| Dados na tela | React Query 5 | Buscar, guardar em cache e atualizar os dados sem travar a tela |
| Formulários | React Hook Form e Zod | Validação clara, com mensagem de erro que a pessoa entende |
| Gráficos | Recharts | Painéis de BI, financeiro e relatórios |
| Animações | Framer Motion | Transições suaves, sem pesar a página |
| Banco de dados | PostgreSQL | Guardar clientes, agendas, clubes, financeiro e tudo mais |
| Backend | API REST e funções serverless | Regras de negócio rodando no servidor, com segurança |
| Pagamentos | Gateway brasileiro | PIX, cartão, boleto e link de pagamento |
| Comunicação | WhatsApp e atendimento centralizado | Confirmações, lembretes e campanhas |
| Automações e IA | Fluxos automáticos e modelos de linguagem | Apoio em segmentação, previsões e tarefas repetitivas |
| Testes | Vitest e Testing Library | Conferir comportamentos importantes do sistema |

Eu faço questão de separar bem as coisas: o que é código meu e da equipe fica no sistema, e o que é serviço especializado, como pagamento e mensageria, fica com parceiros feitos para isso. É assim que sistema sério se constrói.

---

## 🏗️ Como o sistema funciona por dentro, em linguagem simples

Você não precisa ser da área técnica para entender esta parte. Eu prometo.

Imagine um restaurante bem organizado:

* **A interface é o salão.** É o que a cliente e a equipe veem: telas, botões, agenda, gráficos. Ela roda no navegador e no celular, sem precisar instalar programa.
* **A API é o garçom.** Ela leva os pedidos do salão para a cozinha e traz as respostas de volta, sempre conferindo se quem pediu pode pedir aquilo.
* **O banco de dados PostgreSQL é a despensa e o livro de registros.** É onde tudo fica guardado de forma organizada: clientes, horários, clubes, pagamentos, comissões.
* **As funções serverless são os cozinheiros especialistas.** Elas executam tarefas pontuais no servidor, como confirmar um pagamento, gerar um voucher ou disparar uma mensagem, sem precisar de um servidor ligado o tempo todo só para isso.
* **As regras de segurança são o gerente conferindo a comanda.** Cada perfil só acessa o que é dele. A unidade só vê os dados dela. A profissional só vê a agenda dela. Isso é aplicado no servidor e no banco, não só escondendo botão na tela, porque esconder botão não é segurança.

Um exemplo completo: a cliente agenda pelo celular. A interface mostra os horários, a API confere se aquele horário está livre de verdade, o banco registra o agendamento, uma função serverless dispara a confirmação pelo WhatsApp e o financeiro já sabe que aquele atendimento vai gerar receita e comissão. Tudo em segundos, sem ninguém digitar nada duas vezes.

---

## 🙋 Meu papel no projeto

Eu sou engenheira de software e desenvolvedora fullstack júnior e, na Territorialize, liderei a equipe júnior de automação e IA entre agosto de 2025 e maio de 2026.

No Sensória, meu trabalho passou por:

* construir e organizar telas das áreas de administração, financeiro, BI, cliente, profissional e franquia;
* transformar regra de negócio em fluxo de sistema, como clubes, vouchers, comissões e repasses;
* ligar o sistema a serviços externos de pagamento, WhatsApp e atendimento;
* criar automações para tirar tarefa repetitiva das costas da equipe;
* documentar o sistema em manual e apresentação, em linguagem que qualquer pessoa da operação consegue ler;
* cuidar da experiência de quem usa, porque sistema que a recepção não entende vira planilha de novo.

Eu acredito que tecnologia boa é a que some no fundo e deixa a pessoa trabalhar em paz. Foi com essa cabeça que eu construí cada parte deste projeto.

---

## ▶️ Como testar a demonstração

Você pode navegar pelo sistema agora, sem instalar nada:

**[https://nathycarvalhodev.github.io/sensoria/](https://nathycarvalhodev.github.io/sensoria/)**

Um roteiro rápido para aproveitar bem a visita:

1. **Comece pela página inicial** e veja como a rede se apresenta para quem ainda não é cliente.
2. **Entre na área administrativa** e passe pelo dashboard, pela agenda e pela lista de clientes.
3. **Visite o financeiro** e repare em contas, fluxo de caixa, comissões e repasses.
4. **Abra o BI** e veja os indicadores de LTV, RFM, coortes e previsões.
5. **Passe pelos clubes e vouchers** para entender a parte de fidelidade.
6. **Veja a central de WhatsApp** e as campanhas de mensagem.
7. **Troque para a área da cliente** e imagine a experiência no celular: agendar, ver clube, ver vouchers.
8. **Termine na área da profissional e na da franquia**, para enxergar como cada perfil vê só o que é dele.

Pode clicar sem medo. A demonstração usa dados de exemplo, então nada do que você fizer ali afeta uma operação real.

---

## 🤝 Observações honestas

Eu prefiro ser transparente com você:

* **Esta é uma demonstração.** O link público roda com dados de exemplo, criados só para apresentação. Nenhuma cliente real, nenhum pagamento real e nenhuma unidade real estão envolvidos.
* **A demonstração não persiste.** O que você cadastrar, editar ou apagar durante o teste não fica salvo de forma permanente. É um ambiente para conhecer as telas e os fluxos, não para operar.
* **Algumas integrações aparecem de forma simulada** na demonstração, como pagamentos e envios de WhatsApp, justamente para ninguém cobrar ou mandar mensagem para uma pessoa de verdade durante um teste.
* **O código completo do projeto fica em repositório privado**, porque ele foi feito para uma operação real, com regras de negócio do cliente. Este repositório apresenta o projeto, a demonstração e a documentação.
* **Os números citados aqui são os do contexto real do projeto**: 5 unidades, 89 serviços, 4 clubes e 186 páginas. Eu não inventei métrica de resultado para enfeitar o README.

Se você é recrutadora, recrutador ou pessoa técnica avaliando meu trabalho, eu fico feliz em conversar sobre as decisões por trás de cada área, mostrar os fluxos com calma e explicar o que eu faria diferente hoje. Aprender com o próprio código também faz parte do trabalho.

---

## 📖 Glossário rápido

| Termo | Significado em português claro |
| --- | --- |
| BI | Inteligência de negócio: usar os dados para decidir melhor |
| CRM | Gestão do relacionamento com a cliente |
| DRE | Demonstrativo que mostra se a operação deu lucro ou prejuízo |
| LTV | Quanto uma cliente gera de receita ao longo do tempo |
| RFM | Classificação de clientes por recência, frequência e valor |
| No-show | Quando a cliente marca e não aparece |
| Voucher | Vale que a cliente compra ou ganha e usa em um serviço |
| Clube | Plano de fidelidade com benefícios recorrentes |
| Webhook | Aviso automático que um sistema manda para outro |
| Serverless | Funções que rodam no servidor sob demanda, sem servidor fixo |
| API REST | O jeito padronizado de a tela conversar com o servidor |
| Totem | Tela de autoatendimento instalada na unidade |

---

<div align="center">

Feito com carinho por **Nathália Carvalho**, engenheira de software e desenvolvedora fullstack, automação e IA.

**[▶ Testar a demonstração do Sensória](https://nathycarvalhodev.github.io/sensoria/)**

<img src="https://capsule-render.vercel.app/api?type=waving&height=120&color=0:7C3AED,50:4F46E5,100:2563EB&section=footer" width="100%" alt="" />

</div>
