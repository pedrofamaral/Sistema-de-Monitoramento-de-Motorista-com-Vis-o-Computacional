# PERCLOS: uma medida psicofisiológica válida do estado de alerta, avaliada pela vigilância psicomotora

🌐 [English](README.md) | **Português**

> **Tech Brief** — Federal Highway Administration (FHWA), Office of Motor Carriers
> Publicação nº **FHWA-MCRT-98-006** · Outubro de 1998
>
> Contato FHWA: Ron Knipling, HCS-30, (202) 366-2981
> Contato NHTSA: Paul Rau, NRD-13, (202) 366-0418
>
> *Tradução não oficial do original em inglês.*

---

## Sumário

- [Introdução](#introdução)
- [Objetivo](#objetivo)
- [Metodologia da pesquisa](#metodologia-da-pesquisa)
  - [Experimento 1](#experimento-1)
  - [Experimento 2](#experimento-2)
- [Resultados](#resultados)
  - [Experimento 1](#experimento-1-1)
  - [Experimento 2](#experimento-2-1)
- [Pesquisas futuras](#pesquisas-futuras)
- [Referência](#referência)
- [Sobre este Tech Brief](#sobre-este-tech-brief)

---

## Introdução

A fadiga do motorista é um fator de risco significativo no transporte comercial. A fadiga causada pela combinação de privação de sono, direção noturna e jornadas de trabalho prolongadas contribui substancialmente para o número de acidentes com veículos automotores. Na última década, a sonolência/fadiga do motorista tem sido objeto de crescente interesse e atividade por parte do Departamento de Transportes dos EUA; uma das principais iniciativas tem sido explorar tecnologias que aprimorem o gerenciamento da fadiga de motoristas de veículos comerciais (CMV, *commercial motor vehicle*).

Este Tech Brief resume um estudo do programa de Sistemas Inteligentes de Transporte (ITS, *Intelligent Transportation System*) intitulado *Evaluation of Techniques for Ocular Measurement as an Index of Fatigue and as the Basis for Alertness Management* (Avaliação de técnicas de medição ocular como índice de fadiga e como base para o gerenciamento do estado de alerta). O estudo foi financiado em parte pelo Office of Motor Carriers da FHWA e gerenciado pela National Highway Traffic Safety Administration (NHTSA). O objetivo do projeto foi avaliar a validade e a confiabilidade de diversas medidas e tecnologias de detecção de sonolência em ambiente controlado de laboratório, e analisar os efeitos de estímulos de alerta sobre o nível de alerta dos motoristas.

Entre as medidas e tecnologias de detecção de sonolência avaliadas neste estudo, a medida denominada **"PERCLOS"** mostrou-se a determinação mais confiável e válida do nível de alerta do motorista. PERCLOS é a porcentagem de fechamento da pálpebra sobre a pupila ao longo do tempo e reflete fechamentos lentos da pálpebra ("pálpebras caídas") e não piscadas. Uma métrica de sonolência PERCLOS foi estabelecida em um estudo com simulador de direção de 1994 como a proporção do tempo, em um minuto, em que os olhos ficam pelo menos 80% fechados (Wierwille et al., 1994). Com base nas pesquisas de Wierwille e colaboradores (1994), a FHWA e a NHTSA consideram o PERCLOS uma das medidas de alerta em tempo real mais promissoras já conhecidas para sistemas embarcados de detecção de sonolência.

Os resultados desta pesquisa apoiam o desenvolvimento de um sensor de detecção de sonolência em tempo real, "o primeiro do gênero", que mediria a porcentagem de fechamento da pálpebra sobre a pupila ao longo do tempo (ou seja, o PERCLOS).

## Objetivo

Como este estudo buscava um sistema de detecção de sonolência confiável e válido, a FHWA e a NHTSA avaliaram diversas tecnologias promissoras de detecção de sonolência. Essas tecnologias embarcadas de monitoramento de fadiga, centradas no operador, registram várias dimensões biocomportamentais do operador enquanto ele dirige, como características dos olhos, do rosto, da cabeça, do coração ou da atividade elétrica cerebral.

Sistemas práticos de monitoramento do estado de alerta no veículo podem consistir em um indicador contínuo do nível de alerta do motorista, fornecido pela tecnologia embarcada de monitoramento de fadiga, além de mensagens de aviso para notificar o motorista quando a sonolência for detectada e estímulos de alerta para restaurar o estado de alerta e o desempenho do motorista. Assim, este projeto de pesquisa foi dividido em dois experimentos:

- Avaliar a validade, a sensibilidade e a confiabilidade de determinados dispositivos de detecção de fadiga centrados no operador para prever lapsos de vigilância em indivíduos alertas e sonolentos; e
- Analisar os efeitos de uma combinação de estímulos de alerta auditivos e vibrotáteis sobre os lapsos de alerta.

## Metodologia da pesquisa

### Experimento 1

Para obter estimativas da validade das tecnologias de detecção de sonolência selecionadas, os pesquisadores realizaram um experimento controlado em laboratório. Quatorze homens adultos permaneceram acordados em um laboratório por 42 horas, realizando uma bateria de testes computadorizados a cada 2 horas. Os testes incluíam uma tarefa de vigilância psicomotora (PVT, *psychomotor vigilance task*) de 20 minutos, que exigia que os participantes mantivessem a atenção e respondessem a uma luz que aparecia aleatoriamente na tela de um computador pressionando um botão. Os lapsos de desempenho na PVT referem-se às vezes em que o participante não respondeu à tarefa em tempo hábil (ou seja, < 500 ms); os lapsos foram registrados a cada minuto ao longo do teste e depois totalizados para os 20 minutos completos.

Os lapsos na PVT foram escolhidos como variável-critério de validação porque dirigir é uma tarefa de vigilância que exige reações psicomotoras, e a vigilância psicomotora já foi validada anteriormente como muito sensível à fadiga decorrente de trabalho noturno e privação de sono. Assim, os lapsos na PVT eram um índice válido para avaliar as tecnologias candidatas.

Seis tecnologias foram testadas durante o programa de pesquisa: dois algoritmos eletroencefalográficos (EEG), que detectam alterações na atividade das ondas cerebrais; dois monitores de piscadas, que medem a fadiga com base na atividade de piscar; um dispositivo de monitoramento da posição da cabeça, que detecta a fadiga com base no movimento da cabeça; e o PERCLOS. Essas seis tecnologias geraram um total de nove métricas de sonolência, já que tanto o PERCLOS quanto o dispositivo de monitoramento da posição da cabeça tinham mais de uma. O PERCLOS tinha três métricas de sonolência:

- **P70** — a proporção do tempo em que os olhos ficaram pelo menos 70% fechados;
- **P80** — a proporção do tempo em que os olhos ficaram pelo menos 80% fechados; e
- **EYEMEAS (EM)** — a média quadrática da porcentagem de fechamento da pálpebra atribuída na avaliação.

Os pesquisadores registraram simultaneamente o desempenho na PVT e a saída dessas tecnologias de detecção de sonolência a cada 2 horas durante todo o período de 42 horas. O desenho do estudo permitiu estimar o grau de semelhança, ou coerência, entre os lapsos de desempenho na PVT e a saída de alerta/sonolência de cada tecnologia. Cada tecnologia foi sincronizada no tempo com o desempenho na PVT para testar a coerência entre os lapsos na PVT e a métrica de sonolência da tecnologia. Para que uma tecnologia demonstrasse alta coerência com os lapsos na PVT, sua métrica de sonolência precisava apresentar covariação regular com os lapsos de desempenho ao longo de todo o período de 42 horas, dentro de cada participante e entre participantes.

Para coletar a medida PERCLOS, foi usado um circuito fechado de televisão para baixa luminosidade, que monitorava o rosto inteiro do participante e registrava os olhos e as pálpebras durante os testes de PVT. Foram coletadas gravações de vídeo de todos os 14 participantes, das quais 10 puderam ser pontuadas (em 4 participantes, o reflexo de outros equipamentos impediu a pontuação do PERCLOS). Avaliadores treinados assistiram às gravações e classificaram, momento a momento, o grau de fechamento dos olhos dos motoristas.

### Experimento 2

A segunda parte do estudo avaliou os efeitos de estímulos de alerta sobre o desempenho na PVT e os escores de PERCLOS. O Experimento 2 foi realizado 6 meses após a conclusão do Experimento 1. Os pesquisadores queriam descobrir se estímulos de alerta aplicados de forma sistemática poderiam reduzir a sonolência e suas consequências para a hipovigilância. Quatro dos 14 participantes originais participaram deste experimento, que também exigiu que permanecessem acordados em laboratório por 42 horas, realizando uma tarefa de vigilância psicomotora a cada 2 horas.

Durante este experimento, estímulos de alerta auditivos e vibrotáteis foram aplicados durante cada sessão de 20 minutos de PVT, mas não estavam condicionados à ocorrência real de lapsos na PVT. Os participantes receberam estímulos com mais frequência nos horários em que se esperava o maior número de lapsos na PVT, conforme registrado no Experimento 1 (ou seja, após 22–26 horas acordados). Os estímulos vibrotáteis eram aplicados por meio de uma caixa portátil segurada na mão, com duração de 5 segundos. Os estímulos auditivos consistiam em três mensagens gravadas diferentes, recebidas por fones de ouvido.

## Resultados

### Experimento 1

O desenho do estudo induziu efetivamente um desempenho fatigado, devido à influência combinada da privação de sono e da fase circadiana noturna. Como esperado, o número médio de lapsos na PVT aumentou significativamente ao longo das 42 horas de teste, como mostra a **Figura 1**.

<p align="center">
  <img src="images/figure1.png" alt="Figura 1. Número médio de lapsos de desempenho na tarefa de vigilância psicomotora por sessão de teste de 20 minutos, ao longo de 20 sessões. Os lapsos sobem de menos de 10 nas primeiras sessões até um pico de cerca de 67 na sessão 12 (8h40), e depois caem para cerca de 31 na sessão 20." width="420">
</p>

**Figura 1.** Número médio de lapsos de desempenho na tarefa de vigilância psicomotora por sessão de teste de 20 minutos, ao longo de 20 sessões. O pico (≈67 lapsos) ocorre na sessão 12, às 8h40. *(Eixos do gráfico em inglês: "PVT lapses" = lapsos na PVT; "performance bout" = sessão de teste; "time of day (h)" = hora do dia.)*

Quase todas as tecnologias mostraram potencial para detectar sonolência, prevendo lapsos em pelo menos um participante ou em um subconjunto de participantes, mas apenas o PERCLOS apresentou alta correlação com os lapsos na PVT tanto dentro de cada participante quanto entre participantes. O PERCLOS não só teve a maior coerência entre as tecnologias testadas, como também se correlacionou mais fortemente com os lapsos na PVT do que as próprias avaliações dos participantes sobre sua sonolência.

Muitas vezes, havia dados completos de uma determinada tecnologia para apenas um subconjunto dos 14 participantes, devido a resultados impossíveis de pontuar, quantidade limitada de certos equipamentos e armazenamento/recuperação de dados pouco confiáveis em alguns dispositivos.

#### Coerência sessão a sessão

A coerência sessão a sessão refere-se à correlação entre o número total de lapsos de desempenho visual em uma sessão de teste de PVT de 20 minutos e os resultados de detecção de sonolência de uma determinada tecnologia. Cada participante teve 20 sessões de teste para comparação ao longo do período de 42 horas. A coerência sessão a sessão foi calculada para cada participante usando as tecnologias disponíveis para ele. A **Tabela 1** apresenta as medidas de coerência sessão a sessão por participante e por tecnologia. O PERCLOS teve a maior coerência média sessão a sessão de todos os dispositivos.

**Tabela 1.** Coerência sessão a sessão por participante (coeficientes de correlação de Pearson).

| Participante | PERCLOS P70 | PERCLOS P80 | PERCLOS EM | Algoritmo EEG 1 | Algoritmo EEG 2 | Posição da cabeça 1 | Posição da cabeça 2 | Monitor de piscadas 1 | Monitor de piscadas 2 |
|:-------:|:----:|:----:|:----:|:----:|:----:|:-----:|:----:|:-----:|:----:|
| 1  | 0,89 | 0,92 | 0,89 | \*   | \*   | 0,83  | 0,82 | 0,10  | \*   |
| 2  | 0,85 | 0,83 | 0,84 | \*   | 0,40 | \*    | \*   | 0,71  | 0,20 |
| 3  | 0,95 | 0,97 | 0,95 | \*   | \*   | 0,91  | 0,85 | 0,90  | \*   |
| 4  | 0,84 | 0,83 | 0,83 | \*   | \*   | -0,54 | 0,20 | 0,54  | 0,77 |
| 5  | 0,94 | 0,94 | 0,95 | 0,54 | \*   | \*    | \*   | -0,10 | \*   |
| 6  | 0,95 | 0,96 | 0,94 | 0,57 | 0,95 | \*    | \*   | 0,39  | 0,54 |
| 7  | 0,92 | 0,92 | 0,92 | 0,36 | 0,31 | \*    | \*   | 0,54  | 0,32 |
| 8  | 0,55 | 0,67 | 0,70 | 0,66 | 0,84 | \*    | \*   | 0,50  | 0,85 |
| 9  | 0,78 | 0,77 | 0,71 | \*   | \*   | 0,23  | 0,13 | 0,67  | \*   |
| 10 | 0,95 | 0,97 | 0,95 | \*   | \*   | 0,87  | 0,65 | -0,48 | \*   |
| 11 | \*   | \*   | \*   | \*   | \*   | \*    | \*   | 0,31  | 0,79 |
| 12 | \*   | \*   | \*   | \*   | \*   | \*    | \*   | 0,34  | \*   |
| 13 | \*   | \*   | \*   | \*   | \*   | \*    | \*   | 0,14  | \*   |
| 14 | \*   | \*   | \*   | \*   | \*   | \*    | \*   | 0,17  | \*   |

\* Dados não disponíveis ou ainda por analisar.

#### Coerência minuto a minuto

A coerência minuto a minuto refere-se à correlação entre o número total de lapsos de desempenho em cada minuto de cada sessão de PVT de 20 minutos e os resultados de uma determinada tecnologia de detecção de sonolência. A coerência minuto a minuto foi consistentemente menor que a coerência sessão a sessão. (As estatísticas minuto a minuto não são apresentadas neste Tech Brief.) Aparentemente, todas as tecnologias previram melhor os lapsos na PVT quando a amostragem abrangia um período mais longo (20 minutos) em vez de um mais curto (1 minuto).

#### Participantes com menos lapsos vs. participantes com mais lapsos

Como esperado, todos os participantes acabaram ficando sonolentos e apresentaram mais lapsos na PVT durante o período de 42 horas acordados. No entanto, um subconjunto dos participantes respondeu por um número desproporcional de lapsos. Os participantes com média de 38 ou mais lapsos por sessão foram chamados de "participantes com mais lapsos" (HL, *higher lapsers*). Esses participantes começavam a ter lapsos quase imediatamente após iniciar a tarefa. Os participantes com média de 33 lapsos ou menos por sessão foram chamados de "participantes com menos lapsos" (LL, *lower lapsers*). Os participantes LL mantinham o estado de alerta por algum tempo antes de começar a ter lapsos. Os participantes HL eram 42% do total, mas responderam por 69% de todos os lapsos na PVT.

Ao comparar a coerência sessão a sessão entre os participantes HL e LL, os pesquisadores constataram que algumas tecnologias eram inconsistentes ao avaliar o nível de sonolência dos dois grupos. Por exemplo, uma das tecnologias de monitoramento de piscadas teve coerência sessão a sessão significativamente menor para os participantes LL do que para os HL. É importante notar que o PERCLOS apresentou coerência sessão a sessão alta e comparável nos dois grupos. Apesar da grande variabilidade entre participantes nas taxas de lapsos na PVT, o PERCLOS pareceu prever os lapsos de forma confiável em ambos os grupos.

### Experimento 2

Os dados de lapsos na PVT e de PERCLOS P80 foram comparados entre os Experimentos 1 e 2 para cada um dos quatro participantes. A comparação dos lapsos na PVT em cada minuto antes, durante e após a estimulação não revelou evidências de que os estímulos auditivos ou vibrotáteis tivessem efeito relevante sobre os lapsos. Os estímulos de alerta aplicados neste experimento não reduziram de forma marcante os lapsos dos participantes sonolentos além do minuto em que o alerta ocorreu, o que sugere apenas uma janela de oportunidade estreita para que um motorista sonolento saia da via com segurança.

Outro achado notável foi a consistência, em cada participante, da evolução temporal da sonolência durante os períodos de teste de 42 horas. Cada participante apresentou no Experimento 2 uma progressão da sonolência muito semelhante à observada no Experimento 1, embora os experimentos tenham sido realizados com 6 meses de intervalo. Embora houvesse apenas quatro participantes repetidos, esse achado reforça a ideia de que existem diferenças individuais significativas e duradouras na suscetibilidade à sonolência durante a privação de sono. De fato, cada participante tinha uma "assinatura" característica de progressão da sonolência. Por fim, o PERCLOS se correlacionou de forma confiável com os lapsos de vigilância também neste segundo experimento.

## Pesquisas futuras

Estão em andamento tentativas de levar uma versão on-line e automatizada do PERCLOS para um ambiente realista de estrada. A NHTSA desenvolveu modelos de desempenho do motorista sonolento relacionando o PERCLOS ao desempenho na direção, usando dados de estrada de motoristas de veículos comerciais. A FHWA e a NHTSA estão elaborando planos para compreender os benefícios operacionais de segurança de um sensor de detecção de sonolência em ambientes reais de direção.

Por meio da Intelligent Vehicle Initiative do programa ITS, a NHTSA está gerenciando um estudo de continuidade para avaliar a eficácia de diversos elementos possíveis da interface motorista-veículo (DVI, *driver-vehicle interface*) de dispositivos embarcados de monitoramento do estado de alerta do motorista. Entre os componentes que serão avaliados estão indicadores em tempo real, alarmes e avisos informativos e estímulos de alerta. O estudo fará recomendações sobre os elementos ideais de design de DVI para monitores de alerta do motorista.

## Referência

Wierwille, W. W., Ellsworth, L. A., Wreggit, S. S., Fairbanks, R. J., & Kirn, C. L. (1994). *Research on vehicle-based driver status/performance monitoring: development, validation, and refinement of algorithms for detection of driver drowsiness.* National Highway Traffic Safety Administration Final Report: DOT HS 808 247.

---

## Sobre este Tech Brief

**Pesquisadores.** Este estudo foi realizado por David F. Dinges, Ph.D., Departamento de Psiquiatria da Faculdade de Medicina da Universidade da Pensilvânia; e Richard Grace, Ph.D., Carnegie Mellon Research Institute. Contrato nº DTNH22-93-D-07007.

**Distribuição.** Este Tech Brief está sendo distribuído conforme a distribuição padrão. A distribuição direta está sendo feita às Regiões e Divisões.

**Disponibilidade.** O relatório final do estudo já está disponível. Cópias podem ser obtidas no National Technical Information Service, telefone: (703) 605-6000.

**Palavras-chave.** fadiga do motorista, sonolência, fadiga, gerenciamento da fadiga, detecção de sonolência, PERCLOS, desempenho do motorista.

**Aviso.** Este Tech Brief é divulgado sob o patrocínio do Departamento de Transportes dos EUA com o objetivo de troca de informações. O Tech Brief apresenta uma sinopse da publicação final do estudo. O Tech Brief não estabelece políticas ou regulamentos, nem implica o endosso da FHWA às conclusões ou recomendações. O Governo dos EUA não assume nenhuma responsabilidade pelo seu conteúdo ou uso.

### Sobre o Office of Motor Carriers

A visão do Office of Motor Carriers (OMC) é ajudar a transportar pessoas, mercadorias e veículos comerciais nas rodovias do país da maneira mais eficiente, econômica e livre de acidentes possível. O programa de pesquisa e tecnologia do OMC concentra-se em melhorar a segurança das operações interestaduais de veículos comerciais e atende a um setor de transporte rodoviário de cargas e de ônibus que transporta mais de 40% de todo o frete intermunicipal.

São realizados estudos nas seguintes áreas: fatores humanos, saúde e necessidades de desempenho do motorista comercial; tecnologias novas e emergentes para motoristas e veículos; necessidades de coleta e análise de dados relacionados à segurança; e mudanças baseadas em desempenho nas Federal Motor Carrier Safety Regulations.

A pesquisa tecnológica do OMC promove a segurança identificando, coletando e divulgando informações sobre avanços tecnológicos.

Office of Motor Carrier Research and Standards
400 Seventh Street, SW
HCS-30; Room 3107
Washington, DC 20590
