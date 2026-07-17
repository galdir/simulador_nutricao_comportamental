# PRD — MVP de Simulação de Atendimento Nutricional

Status: ready-for-agent

## Problem Statement

Estudantes de Nutrição precisam praticar raciocínio nutricional, comunicação centrada na pessoa e adaptação longitudinal do plano de cuidado antes de assumirem atendimentos reais. Exercícios tradicionais tendem a apresentar casos estáticos, gabaritos únicos ou foco excessivo em cálculos e prescrição, sem mostrar como decisões tecnicamente plausíveis interagem com preferências, contexto de vida, implementação do plano e resposta clínica ao longo do tempo.

O estudante precisa de uma experiência segura, dinâmica e rejogável em que possa acompanhar um paciente simulado, tomar decisões estruturadas, observar consequências após intervalos realistas e receber uma devolutiva explicável. A experiência não deve ensinar leitura mental, culpabilização por baixa adesão, foco universal em peso, calendário clínico rígido nem a ideia de que uma frase isolada controla o comportamento de uma pessoa.

## Solution

Construir uma aplicação web responsiva, priorizando notebook e desktop, na qual o estudante representa um nutricionista habilitado exercendo atendimento autônomo em uma clínica particular. O primeiro MVP terá um caso autorado e validado, com horizonte de 24 meses comprimido em uma experiência de aproximadamente 30 minutos.

O caso terá consulta inicial e retornos nos meses 1, 2, 3, 6, 9, 12, 18 e 24. Em cada encontro, o estudante consulta a anamnese de base e o resumo do intervalo, escolhe focos de aprofundamento, interpreta dados, seleciona ações de cuidado, adapta sua comunicação e pactua, mantém ou revisa um plano de cuidado. Nos intervalos, o motor atualiza a trajetória do paciente a partir da viabilidade e implementação do plano, engajamento, contexto de vida, resposta clínica e pequena variação clínica controlada.

O conteúdo será estruturado e previamente elaborado, sem IA generativa. O motor será separado dos arquivos de caso para permitir a adição futura de pacientes sem reprogramar a simulação. Durante o caso, os resultados serão apresentados por sinais qualitativos. Ao final, a devolutiva separará a qualidade do cuidado prestado pelo estudante da trajetória do paciente, apresentará alternativas clinicamente defensáveis e explicará incertezas e fatores contribuintes.

## User Stories

1. Como estudante, quero compreender os objetivos educacionais antes do caso, para saber quais competências devo praticar.
2. Como estudante, quero conhecer as regras e abstrações da simulação antes de começar, para não confundi-las com protocolos clínicos universais.
3. Como estudante, quero escolher um nível de dificuldade, para praticar com uma quantidade de apoio adequada ao meu momento de aprendizagem.
4. Como estudante iniciante, quero receber pistas mais claras e feedback formativo após os encontros, para corrigir meu raciocínio durante o caso.
5. Como estudante avançado, quero lidar com pistas menos explícitas e acontecimentos mais complexos, para praticar interpretação sem mudar o padrão esperado de cuidado competente.
6. Como estudante, quero que todos os níveis mantenham a mesma gravidade clínica de base, para que dificuldade não signifique um paciente mais doente ou resistente.
7. Como estudante, quero iniciar o caso sem cadastro, para começar rapidamente e sem fornecer dados pessoais.
8. Como estudante, quero que meu progresso seja salvo automaticamente no navegador, para poder interromper e continuar depois.
9. Como estudante, quero poder reiniciar o caso, para explorar outras decisões e trajetórias.
10. Como estudante, quero ver o mês atual e o próximo retorno, para compreender a passagem do tempo clínico.
11. Como estudante, quero consultar uma anamnese de base já preenchida, para não repetir um questionário previsível.
12. Como estudante, quero acessar dados alimentares, antropométricos, clínicos, bioquímicos e contextuais organizados, para praticar interpretação em vez de coleta mecânica.
13. Como estudante, quero consultar o plano de cuidado vigente, para manter continuidade entre os retornos.
14. Como estudante, quero consultar uma linha do tempo do caso, para lembrar decisões e acontecimentos anteriores.
15. Como estudante, quero escolher três focos de aprofundamento na consulta inicial, para priorizar as questões mais relevantes.
16. Como estudante, quero escolher dois focos de aprofundamento em cada retorno, para investigar mudanças sem transformar a consulta em checklist.
17. Como estudante, quero esclarecer algo já dito sem consumir um foco, para manter uma conversa natural.
18. Como estudante, quero confirmar o entendimento do paciente sem consumir um foco, para preservar qualidade e segurança.
19. Como estudante, quero perguntar diretamente sobre preferências e necessidades de comunicação sem consumir um foco, para não precisar adivinhar um perfil oculto.
20. Como estudante, quero realizar triagem e ações de segurança sem consumir um foco, para que limites de jogo nunca bloqueiem cuidado necessário.
21. Como estudante, quero reconhecer sinais que exigem encaminhamento, para respeitar o escopo profissional.
22. Como estudante, quero interpretar os dados clínico-nutricionais já calculados, para concentrar a experiência no raciocínio nutricional.
23. Como estudante, quero selecionar um diagnóstico nutricional estruturado, para praticar integração dos dados sem escrever texto livre.
24. Como estudante, quero que mais de um diagnóstico ou prioridade possa ser clinicamente defensável, para evitar um gabarito artificialmente único.
25. Como estudante, quero escolher ações de cuidado estruturadas, para tomar decisões rapidamente e manter o jogo dinâmico.
26. Como estudante, quero escolher respostas comunicacionais estruturadas, para praticar objetividade, escuta, permissão e decisão compartilhada.
27. Como estudante, quero adaptar objetividade, ritmo e detalhamento da conversa, para atender às preferências e necessidades de comunicação do paciente.
28. Como estudante, quero que empatia, respeito e ausência de julgamento sejam sempre esperados, para não aprender que alguns pacientes merecem menos acolhimento.
29. Como estudante, quero observar pistas verbais e não verbais do paciente, para avaliar se minha comunicação está alinhada.
30. Como estudante, quero reparar um desalinhamento comunicacional, para aprender que uma interação inadequada não precisa condenar todo o caso.
31. Como estudante, quero pactuar até uma meta prioritária e duas estratégias práticas, para manter o plano focado e viável.
32. Como estudante, quero manter uma meta vigente sem adicionar outra, para não forçar mudanças desnecessárias.
33. Como estudante, quero revisar ou retirar uma estratégia inviável, para adaptar o plano ao contexto de vida.
34. Como estudante, quero adiar uma nova mudança para explorar ambivalência, para respeitar prontidão e autonomia.
35. Como estudante, quero priorizar segurança ou encaminhamento em vez de criar uma meta, para agir de forma clinicamente responsável.
36. Como estudante, quero ver um resumo das decisões antes de encerrar o encontro, para confirmar o plano que avançará no tempo.
37. Como estudante, quero receber no retorno um resumo de todo o intervalo anterior, para observar consequências mesmo quando vários meses se passaram.
38. Como estudante, quero que o resumo diferencie relato, dados observáveis e incerteza, para não tratar a memória do paciente como medição perfeita.
39. Como estudante, quero que um sinal de alerta possa interromper o avanço do intervalo, para responder antes do retorno previsto.
40. Como estudante, quero que a agenda fixa seja apresentada como condição do caso, para não aprendê-la como frequência universal de consultas.
41. Como estudante, quero selecionar no máximo uma avaliação complementar quando pertinente, para priorizar qual informação adicional realmente ajudará o cuidado.
42. Como estudante, quero poder selecionar bioimpedância, para acompanhar uma estimativa longitudinal da composição corporal quando isso for pertinente.
43. Como estudante, quero que a bioimpedância explicite sua incerteza e condições de medição, para não tratá-la como exame definitivo.
44. Como estudante, quero poder selecionar circunferência da cintura, para acompanhar uma medida antropométrica complementar sem torná-la diagnóstico isolado.
45. Como estudante, quero poder selecionar marcadores de consumo alimentar, para observar práticas recentes de forma breve.
46. Como estudante, quero poder selecionar um registro de alimentação e rotina de três dias, para investigar horários, contexto e barreiras com maior detalhe.
47. Como estudante, quero que exames clinicamente necessários e dados de segurança não disputem o espaço de uma avaliação complementar, para não criar escolhas inseguras.
48. Como estudante, quero acompanhar peso corporal apenas como indicador secundário, para não reduzi-lo a meta universal ou medida de valor.
49. Como estudante, quero acompanhar massa livre de gordura estimada em quilogramas, para interpretar composição corporal sem confundi-la com massa muscular exata.
50. Como estudante, quero observar que respostas clínicas podem variar mesmo com implementação semelhante, para compreender incerteza individual.
51. Como estudante, quero que a variação aleatória dos indicadores contínuos permaneça dentro de 5% da mudança prevista, para haver incerteza sem arbitrariedade.
52. Como estudante, quero que escolhas iguais produzam consequências relacionais e eventos principais explicáveis, para confiar na devolutiva.
53. Como estudante, quero acompanhar a implementação do plano separadamente da resposta clínica, para não confundir esforço com resultado biológico.
54. Como estudante, quero observar como viabilidade, engajamento e contexto de vida contribuem para a trajetória, para não culpabilizar o paciente.
55. Como estudante, quero vivenciar um período de horas extras entre os meses 3 e 6, para testar se o plano se adapta a uma ruptura de rotina.
56. Como estudante, quero vivenciar uma oportunidade de organização familiar entre os meses 9 e 12, para reconhecer e aproveitar apoio social.
57. Como estudante, quero que a reação do paciente aos 12 meses dependa da evolução observada, para praticar manutenção, frustração ou preocupação de modo contextual.
58. Como estudante, quero que o acompanhamento possa ser interrompido por contexto externo, ruptura relacional, pausa ou encaminhamento, para compreender continuidade como fenômeno multifatorial.
59. Como estudante, quero que uma interrupção externa não seja tratada automaticamente como incompetência, para separar fatores controláveis e não controláveis.
60. Como estudante, quero que um encaminhamento adequado possa contribuir para um bom desfecho, para aprender a respeitar limites profissionais.
61. Como estudante, quero receber sinais qualitativos durante o caso em vez de barras e porcentagens, para raciocinar sobre a pessoa e não otimizar medidores.
62. Como estudante, quero receber microfeedback no nível iniciante, para ajustar minha abordagem antes do fim dos 24 meses.
63. Como estudante, quero concluir o caso sem limite de tempo ou bônus por rapidez, para que velocidade não seja confundida com competência.
64. Como estudante, quero completar o caso em aproximadamente 30 minutos, para conseguir jogá-lo dentro de uma aula.
65. Como estudante, quero ver uma classificação qualitativa do cuidado, para compreender meu nível sem receber uma nota numérica simplista.
66. Como estudante, quero que cuidado inseguro seja identificado claramente, para reconhecer falhas que não podem ser compensadas por outros resultados.
67. Como estudante, quero que cuidado competente exija um mínimo em todas as dimensões, para que comunicação e técnica não se compensem de forma indevida.
68. Como estudante, quero que cuidado de destaque exija competência sem lacunas e desempenho elevado na maioria das dimensões, para reconhecer excelência equilibrada.
69. Como estudante, quero que a classificação informe também o nível de dificuldade jogado, para contextualizar o suporte que recebi.
70. Como estudante, quero ver qualidade do cuidado separada da trajetória do paciente, para não assumir causalidade perfeita.
71. Como estudante, quero receber uma devolutiva final que explique fatores contribuintes, para entender como minhas decisões se relacionaram com a trajetória.
72. Como estudante, quero ver alternativas clinicamente defensáveis na devolutiva, para aprender que cuidado não tem sempre uma única resposta correta.
73. Como estudante, quero que a devolutiva revele incertezas do modelo, para não confundir simulação com previsão clínica.
74. Como estudante, quero poder imprimir ou exportar minha devolutiva, para revisar posteriormente ou discuti-la com um professor.
75. Como estudante que usa teclado, quero concluir todo o caso sem mouse, para ter acesso equivalente à experiência.
76. Como estudante que usa tecnologia assistiva, quero que diálogos, controles, expressões e estados tenham alternativas textuais, para compreender todas as pistas relevantes.
77. Como estudante em tablet, quero que a interface se adapte ao espaço disponível, para jogar sem perder informações essenciais.
78. Como estudante em celular, quero conseguir acessar o caso, ainda que a experiência principal seja priorizada para telas maiores.
79. Como revisor clínico, quero inspecionar todo o conteúdo autorado e suas consequências, para identificar orientações inseguras, estigmatizantes ou imprecisas.
80. Como revisor clínico, quero verificar os valores clínicos exatos antes da publicação, para assegurar coerência com o caso de risco cardiometabólico leve.
81. Como revisor clínico, quero rastrear cada alternativa até a devolutiva correspondente, para validar explicabilidade e múltiplos caminhos defensáveis.
82. Como criador de conteúdo, quero definir um novo paciente sem alterar o motor, para ampliar o jogo com menor risco de regressão.
83. Como criador de conteúdo, quero validar automaticamente a estrutura de um caso antes de executá-lo, para encontrar referências quebradas e estados impossíveis.
84. Como criador de conteúdo, quero representar eventos condicionais e consequências longitudinais em dados estruturados, para manter conteúdo separado da lógica central.
85. Como equipe do produto, quero pilotar o MVP com cinco a oito estudantes, para validar compreensão, duração e interesse por novos casos.
86. Como equipe do produto, quero registrar o tempo de conclusão apenas para usabilidade, para melhorar o fluxo sem avaliar rapidez clínica.
87. Como equipe do produto, quero confirmar que estudantes não confundem abstrações com protocolos, para evitar aprendizagem indevida.
88. Como equipe do produto, quero confirmar que a maioria consegue explicar uma decisão que mudaria, para verificar reflexão após a simulação.
89. Como equipe do produto, quero confirmar que a maioria deseja jogar outro caso, para validar valor percebido além da primeira experiência.
90. Como mantenedor, quero que decisões arquiteturais e linguagem de domínio permaneçam documentadas, para evitar deriva em implementações futuras.

## Implementation Decisions

- A experiência será uma aplicação web responsiva, priorizada para notebook e desktop e utilizável em tablet. Celular será suportado, mas não será a superfície principal.
- O MVP não terá cadastro, autenticação, backend de usuários nem sincronização entre dispositivos. Estado e progresso serão persistidos localmente no navegador.
- O produto terá um único paciente simulado no MVP. O caso poderá ser rejogado nos três níveis de dificuldade.
- O conteúdo clínico será previamente elaborado e validado. IA generativa não participará dos diálogos, eventos, pontuação ou comportamento do paciente, conforme a decisão arquitetural registrada.
- O motor de simulação será genérico e separado dos arquivos de conteúdo do caso, conforme a decisão arquitetural registrada.
- O formato do caso deverá representar metadados, preparação, agenda, anamnese de base, dados clínico-nutricionais, diálogos, preferências e necessidades de comunicação, focos de aprofundamento, ações sempre disponíveis, avaliações complementares, planos, eventos, transições, sinais, feedback e devolutiva.
- A estrutura do conteúdo deverá ser validável antes da execução, incluindo referências, identificadores, transições alcançáveis, limites de variação e cobertura da devolutiva.
- A interface da consulta será híbrida: diálogo e escolhas no centro; prontuário, anamnese, exames, plano e linha do tempo numa área lateral; mês atual e próximo retorno visíveis; confirmação de decisões ao fim do encontro.
- O paciente será representado por ilustração semirrealista, sóbria e não caricatural, com expressões sutis e equivalentes textuais acessíveis.
- O MVP usará texto e sinais visuais; voz, reconhecimento de fala e áudio narrativo ficam fora do escopo.
- Interações clínicas serão estruturadas. Texto livre, justificativas obrigatórias e cálculos manuais de energia ou macronutrientes ficam fora do MVP.
- O estudante receberá dados organizados e será avaliado por interpretação, diagnóstico nutricional estruturado, prioridades, segurança, encaminhamento, adequação do plano e comunicação.
- O primeiro caso se passa numa clínica particular de uma cidade urbana brasileira não nomeada. O estudante representa um nutricionista habilitado em exercício autônomo.
- O paciente do primeiro caso é um homem cisgênero de 42 anos, trabalhador de escritório presencial das 9h às 18h, com deslocamento diário e atividade ocupacional predominantemente sedentária.
- O paciente mora com a companheira e um filho em idade escolar. A família tem renda estável e orçamento controlado; consultas e avaliações cabem no orçamento, mas estratégias caras, suplementos e alimentos especiais podem ser inviáveis.
- O paciente não tem doença crônica diagnosticada. Foi encaminhado após triglicerídeos levemente elevados e glicemia de jejum próxima ao limite superior, caracterizando necessidade de prevenção e risco cardiometabólico leve. Valores exatos serão definidos e validados por nutricionista antes da publicação.
- O motivo da consulta é organizar a alimentação e sentir mais disposição; perda de peso não é objetivo universal.
- O padrão inicial inclui almoço com arroz, pouca frequência de feijão, proteína e poucos vegetais; preferência por massas e batatas; abertura para lentilha; longo intervalo à tarde; consumo de biscoitos ou salgados no escritório; jantar tardio e volumoso.
- O padrão de bebidas inclui café adoçado no expediente, refrigerante em alguns almoços, cerveja social aos fins de semana e baixo consumo de água em dias de trabalho.
- O paciente não pratica exercício estruturado, mas realiza caminhadas ocasionais e atividades familiares. Dorme cerca de seis horas nos dias úteis, usa telas à noite e tenta compensar nos fins de semana.
- O paciente tem histórico de dietas restritivas curtas e incompatíveis com a rotina. Em dias estressantes, come mais à noite e sente culpa, sem sinais iniciais suficientes de transtorno alimentar.
- A preferência inicial é por comunicação direta, prática, participativa e sem excesso de termos técnicos. O paciente não aprecia que o profissional presuma sentimentos ou transforme a consulta em discurso.
- A prontidão inicial é moderada: há preocupação com exames e disposição para testar uma mudança pequena, mas rejeição a reformulação total ou dieta rígida.
- O horizonte será de 24 meses, com consulta inicial e retornos nos meses 1, 2, 3, 6, 9, 12, 18 e 24. A agenda é uma condição do caso, não protocolo universal.
- O caso terá duração esperada de aproximadamente 30 minutos, sem limite, bônus ou penalidade de tempo.
- O nível de dificuldade será escolhido antes do início e não mudará durante o caso. Todos os níveis usarão os mesmos dados clínicos, padrões de segurança e critérios de competência.
- No iniciante, pistas serão explícitas e haverá feedback formativo após encontros. No intermediário, preferências e estados poderão variar com pistas claras. No avançado, acontecimentos e pistas serão mais complexos e parte do feedback será naturalístico ou retardado.
- A consulta inicial permitirá três focos de aprofundamento; cada retorno permitirá dois. O limite representa temas investigados em profundidade, não número literal de perguntas.
- Esclarecimento, confirmação de entendimento, metacomunicação, triagem, segurança e encaminhamento serão ações sempre disponíveis.
- Cada plano poderá conter até uma meta prioritária pactuada e duas estratégias práticas. Criar nova meta nunca será obrigatório; manter, revisar, retirar, adiar ou encaminhar serão decisões válidas.
- Em cada encontro elegível, o estudante poderá selecionar no máximo uma avaliação complementar dentre as opções pertinentes: bioimpedância, circunferência da cintura, marcadores de consumo alimentar ou registro de alimentação e rotina por três dias.
- Bioimpedância será escolha exclusiva do estudante dentro da simulação. O cenário assume consentimento para as medições disponíveis; não haverá ramificação específica de recusa no MVP.
- Peso corporal será indicador secundário. Massa livre de gordura estimada será expressa em quilogramas, separada de massa muscular e acompanhada de incerteza do método.
- A evolução contínua terá uma trajetória-base derivada das decisões e uma variação aleatória limitada a mais ou menos 5% da mudança prevista. A aleatoriedade não poderá decidir sozinha segurança, classificação do cuidado, interrupção ou eventos principais.
- Recarregar a mesma execução deverá preservar o estado e a variação já sorteada, impedindo repetição até obter um resultado favorável.
- O motor distinguirá viabilidade do plano, implementação, engajamento, contexto de vida e resposta clínica. Não haverá uma pontuação única de adesão nem traço moral do paciente.
- Entre os meses 3 e 6, um projeto de trabalho com horas extras afetará sono, horários e viabilidade de estratégias rígidas.
- Entre os meses 9 e 12, a família oferecerá uma oportunidade de organizar duas refeições caseiras por semana, condicionada a preferências, orçamento e divisão realista de tarefas.
- Aos 12 meses, a reação será condicional à trajetória: tendência a relaxar após melhora, frustração após pouca mudança ou expectativa de solução radical após piora.
- Eventos de segurança poderão interromper o avanço temporal antes do retorno previsto.
- Interrupção do acompanhamento poderá resultar de contexto externo, ruptura relacional, pausa negociada ou encaminhamento. Somente fatores influenciados pelo estudante entrarão na qualidade do cuidado, e encaminhamento adequado poderá ser positivo.
- Durante o caso, a interface mostrará sinais qualitativos, não barras ou porcentagens internas.
- Antes do caso, a preparação explicará objetivos, regras, abstrações, dimensões avaliadas e limites do modelo, sem revelar a fórmula interna.
- Ao final, o desfecho mostrará separadamente qualidade do cuidado e trajetória do paciente.
- A qualidade do cuidado terá as dimensões: segurança, raciocínio nutricional, adequação ao contexto, competência relacional e adaptação longitudinal.
- A classificação será não compensatória: cuidado em desenvolvimento, competente, de destaque ou inseguro. Segurança será uma trava; cuidado competente exigirá mínimo em todas as dimensões.
- A trajetória mostrará implementação, disposição, relação com a comida, indicadores clínicos e composição corporal sem equivaler automaticamente à competência do estudante.
- A devolutiva mostrará fatores contribuintes, incerteza, decisões relevantes e alternativas clinicamente defensáveis. Não haverá gabarito único nem alegação de causalidade clínica perfeita.
- A devolutiva poderá ser impressa ou exportada sem exigir conta.
- Conteúdo, valores, alternativas e consequências deverão passar por revisão de pelo menos um nutricionista com experiência clínica ou docente antes do piloto. Revisão de linguagem por pessoa com experiência como paciente é recomendada.
- O produto deverá preservar o vocabulário definido no glossário do domínio e respeitar os ADRs existentes.

## Testing Decisions

- A principal fronteira de teste será o produto executado pelo navegador. Os testes devem interagir apenas com comportamentos visíveis ao estudante: preparação, escolha de dificuldade, consulta, prontuário, decisões, avanço temporal, persistência e devolutiva.
- O teste principal deverá percorrer um caso completo da preparação ao mês 24 e confirmar uma classificação de cuidado competente por meio de decisões clinicamente defensáveis.
- Um fluxo alternativo deverá alcançar cuidado de destaque sem depender de uma única sequência exata, comprovando suporte a múltiplos caminhos defensáveis.
- Um fluxo com violação de segurança deverá resultar em cuidado inseguro e devolutiva explicativa, independentemente de melhora em indicadores secundários.
- Um fluxo deverá demonstrar que manter um plano ou pactuar nenhuma nova mudança é uma decisão válida e não um erro automático.
- Um fluxo deverá demonstrar que encaminhamento apropriado pode gerar classificação competente mesmo quando encerra ou transfere o acompanhamento.
- Um fluxo deverá demonstrar interrupção por contexto externo sem penalização automática da qualidade do cuidado.
- Os três níveis deverão ser testados com o mesmo padrão clínico e critérios de classificação, variando apenas pistas, complexidade e feedback.
- Persistência deverá ser testada fechando e reabrindo o navegador durante um caso e confirmando mês, decisões, plano, linha do tempo e variação clínica já sorteada.
- Reinício deverá apagar apenas o progresso do caso escolhido e criar uma nova execução coerente.
- A variação clínica deverá ser testada no limite externo do motor, confirmando que permanece dentro de mais ou menos 5% da mudança-base e nunca altera eventos discretos proibidos.
- O limite de três focos iniciais e dois por retorno deverá ser testado pela interface, enquanto ações sempre disponíveis permanecem acessíveis após o orçamento se esgotar.
- O limite de uma avaliação complementar por encontro elegível deverá ser testado, assim como a disponibilidade contextual das quatro opções.
- Bioimpedância deverá exibir incerteza e não rotular massa livre de gordura como massa muscular.
- Peso não deverá aparecer como objetivo obrigatório nem determinar sozinho a classificação.
- O evento de horas extras, a oportunidade familiar e as reações condicionais do mês 12 deverão ser alcançáveis e explicáveis a partir do estado do caso.
- A preparação deverá declarar agenda, abstrações, critérios e ausência de protocolo universal.
- A devolutiva deverá separar visual e semanticamente qualidade do cuidado de trajetória do paciente.
- A devolutiva deverá apresentar fatores contribuintes e ao menos uma alternativa clinicamente defensável nos pontos críticos, sem expor a fórmula numérica durante o jogo.
- O fluxo completo deverá ser operável por teclado e expor nomes, papéis e estados acessíveis a tecnologias assistivas.
- Layouts de notebook, tablet e celular deverão preservar todas as ações essenciais, com prioridade visual para notebook e desktop.
- Exportação ou impressão da devolutiva deverá preservar o conteúdo essencial sem incluir dados reais do estudante.
- O esquema de conteúdo deverá ter testes de contrato na sua fronteira pública, rejeitando referências inexistentes, transições impossíveis, eventos sem destino, variação fora do limite e decisões sem devolutiva.
- Regras clínicas de segurança que seriam caras ou frágeis de alcançar somente pelo navegador poderão ter testes diretos na interface pública do motor. Não testar funções internas, detalhes de armazenamento ou estrutura privada de componentes.
- Como o repositório ainda não possui código, não há prior art de testes. O primeiro teste de navegador estabelecerá o padrão preferido para todo o MVP.
- A validação humana incluirá piloto com cinco a oito estudantes e pelo menos um nutricionista revisor.
- O piloto será bem-sucedido quando a maioria concluir sem ajuda em até 30 minutos, compreender a classificação, identificar ao menos uma decisão que mudaria, não confundir abstrações com protocolo, não encontrar conteúdo inseguro ou estigmatizante e demonstrar interesse em outro caso.

## Out of Scope

- Mais de um paciente simulado no primeiro MVP.
- Cadastro, login, perfis, senhas, backend de usuários ou sincronização entre dispositivos.
- Painel de professor, gestão de turmas, ranking, leaderboard ou comparação pública entre estudantes.
- IA generativa, chatbot aberto, avaliação de texto livre ou geração dinâmica de conduta clínica.
- Entrada ou saída por voz, reconhecimento de fala, dublagem ou áudio narrativo.
- Cálculos manuais obrigatórios de calorias, energia, porções, macronutrientes ou prescrição dietética detalhada.
- Justificativa textual ou estruturada obrigatória após cada decisão.
- Frequência de retornos escolhida pelo estudante; a agenda permanece definida pelo caso, com exceções de segurança.
- Pagamento, preço de consulta, cobrança de avaliação complementar ou gestão financeira da clínica.
- Consentimento como ramificação específica para bioimpedância; o caso informará consentimento prévio para medições disponíveis.
- Diagnóstico ou tratamento de transtorno alimentar, doença cardiovascular, diabetes ou hipertensão estabelecida no primeiro caso.
- Meta universal de emagrecimento ou uso de peso como placar.
- Aleatoriedade ampla em acontecimentos, comunicação, segurança ou classificação.
- Aplicativo móvel nativo ou experiência mobile-first.
- Uso do produto como orientação clínica para pacientes reais, substituto de supervisão, certificação profissional ou protocolo universal.
- Publicação em loja, monetização, integração com prontuário real, laboratórios, dispositivos de bioimpedância ou serviços externos.
- Automação do processo de revisão e aprovação clínica do conteúdo.

## Further Notes

- O conteúdo deve usar os termos canônicos do glossário e evitar explicitamente linguagem de obediência, força de vontade, vitória sobre o paciente, perfil secreto ou dose de acolhimento.
- A auditoria de fundamentos de nutrição comportamental é referência obrigatória para conteúdo e revisão clínica.
- A agenda de 24 meses e os limites de interação são abstrações educacionais declaradas, não recomendações clínicas.
- O primeiro caso deve preservar forças do paciente, como refeições familiares e práticas alimentares já adequadas, evitando retratá-lo como alguém que faz tudo errado.
- Valores laboratoriais, antropométricos e de composição corporal exatos permanecem pendentes de autoria e validação pelo especialista clínico.
- A simulação deve declarar que pessoas e respostas clínicas não são perfeitamente previsíveis. O motor explica sua própria modelagem, não a verdade causal de um paciente real.
- A aplicação não deve coletar dados reais de saúde. Todo conteúdo clínico pertence ao paciente simulado.
- O PRD está pronto para decomposição em tarefas verticais e implementação por agentes após a definição do stack técnico inicial.
