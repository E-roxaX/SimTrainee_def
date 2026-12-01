# SimTrainee_def
Espaço designado ao deposito do meu trabalho de efetivação para área de Simulação e Pesquisa da equipe de foguetes Supernova da Universidade Federal de Juiz de Fora

TRABALHO DE EFETIVAÇÃO CORRESPONDENTE À ETAPA INDIVIDUAL
Simulações e Pesquisa
Ferramentas Utilizadas: OpenRocket, RASAero II, RocketPy e Reanálise Atmosférica ERA5


1. Introdução
Testes, simulações e análises são etapas cruciais para qualquer projeto de engenharia, haja vista que, muitas vezes, definem o rumo técnico e financeiro de uma equipe ou empresa. A fim de alinhar o desenvolvimento a essa dinâmica e responsabilidade, definiu-se como primeira etapa o aprofundamento teórico e técnico na área de foguetemodelismo.
Nesse sentido, a introdução deste relatório tem como objetivo apresentar os conceitos fundamentais que precisaram ser compreendidos — partindo sem experiência prévia na área — para iniciar o desenvolvimento técnico do projeto. Na sequência, a segunda parte do documento aborda as análises solicitadas no trabalho de integração, comparando os dados obtidos entre diferentes softwares de simulação e destacando a importância da interoperabilidade entre eles. Por fim, registra-se toda a evolução do projeto, confrontando as ideias e os resultados das primeiras tentativas com a configuração definitiva.
2. PARTE I — PRIMEIROS PASSOS
Nesta etapa inicial, tomou-se como referência o material didático disponibilizado por Richard Nakka em seu portal Experimental Rocketry (NAKKA, 1997). Nele, o autor estrutura o estudo do foguetemodelismo experimental em uma sequência de tópicos, abrangendo: introdução, objetivos, aerodinâmica, considerações referentes ao corpo do foguete, projeto da ogiva, aletas, estabilidade dinâmica e dimensionamento do motor. Embora o acervo do autor — uma das principais referências da área — disponha de vasto conteúdo técnico, optou-se, neste primeiro momento, por não aprofundar todos os cálculos e equacionamentos em razão do prazo previsto para a entrega do trabalho. Em suma, a documentação apresenta os parâmetros essenciais para o projeto de um foguete experimental de baixa potência (Low-Power Experimental Rocket — LoPER).
Nakka define como variáveis fundamentais ao desenvolvimento de um projeto voltado à estabilidade aerodinâmica de um LoPER:
Centro de Gravidade (CG): ponto onde se concentra a massa total do foguete;
Ângulo de Ataque (α): ângulo entre o eixo longitudinal do foguete e a direção do vento relativo;
Centro de Pressão (CP): ponto de aplicação das forças aerodinâmicas laterais resultantes;
Margem de Estabilidade (ME): distância entre o CG e o CP, medida em calibres (diâmetros externos do tubo do corpo);
Arrasto Aerodinâmico (Drag): força de resistência do ar contrária ao movimento do foguete.
Partindo dessa apresentação, é possível demonstrar os pontos indispensáveis para obter um projeto seguro e estável a partir do esquema da Figura 1:

[estabilidade de um foguete, NASA. Disponivel em :  https://www.grc.nasa.gov/www/k-12/VirtualAero/BottleRocket/airplane/rktstab.html]

Como observado na Figura 1, pode-se analisar as forças que atuam no foguete modelo e, a partir das variáveis apresentadas, compreender seu comportamento ao longo da trajetória. Mecanicamente, deve-se posicionar o CG à frente do CP. Essa configuração tem explicação física: garante que, durante o voo, o foguete corrija sua trajetória por meio dos momentos restauradores gerados pelas forças aerodinâmicas. Quando ocorre uma inclinação (ângulo de ataque não nulo), o fluxo de ar incidente nas aletas gera uma força normal (sustentação lateral) aplicada no CP, criando um torque que empurra a parte traseira do veículo de volta ao alinhamento com o escoamento. Além dessas preocupações, vale considerar dois pontos adicionais:
O CG não é estático: ele se desloca para a frente à medida que o propelente do foguete é consumido. Por isso, deve-se garantir uma margem de estabilidade adequada tanto antes quanto depois da queima. Por outro lado, não é recomendado projetar margens de estabilidade excessivamente altas (foguete superestável), pois o momento restaurador torna-se demasiado intenso em relação a ventos laterais. Isso faz com que o veículo incline sua trajetória contra o vento, perdendo altitude e desviando-se do voo vertical. Portanto, ângulos de ataque pequenos e margens de estabilidades entre 1,5 e 2 devem ser o alvo do projeto, pois auxiliam na correção da trajetória; quando excessivos, porém, aumentam drasticamente o arrasto e podem causar separação do fluxo nas aletas e perda de estabilidade (estol).
Influência da geometria no arrasto: o arrasto aerodinâmico é diretamente influenciado pelo formato da coifa, pelo acabamento superficial, pelas junções das aletas e pelas transições presentes no corpo, fatores que impactam o desempenho e o comportamento em voo descritos no ponto anterior.
Passando para uma das etapas técnicas mais relevantes no desenvolvimento e na fabricação desse tipo de veículo, tem-se o projeto estrutural das aletas, no qual devem ser considerados o formato, a espessura, a área e, se exigido pelo projeto, a inclinação, visto que esses parâmetros definem diretamente o poder de estabilização. Deve-se considerar também a força normal e a carga de flexão que atingem as aletas quando o foguete se inclina em voo, pois o escoamento lateral do ar gera um esforço de flexão na raiz das aletas, exigindo colagem reforçada ou fixação interna. Outro fenômeno fundamental a ser considerado — embora menos comum em LoPERs ou foguetes em regime subsônico (velocidades inferiores a Mach 1) — é o efeito flutter, definido por vibrações aero elásticas rápidas e destrutivas causadas pela passagem do ar em alta velocidade sobre aletas pouco rígidas, podendo levá-las à ruptura estrutural e comprometer o voo. 
Após o foguete atingir o apogeu previsto, torna-se indispensável planejar sua recuperação. Para evitar danos estruturais ou riscos no pouso, o veículo deve atingir uma velocidade terminal controlada. Dessa forma, o sistema de paraquedas ou fita de frenagem deve ser devidamente dimensionado para garantir uma descida estável e um pouso seguro.
Em suma, deve-se evitar aletas excessivamente grandes, pois aumentam o peso e o arrasto total do veículo, alterando seu desempenho de trajetória. Além disso, não se deve utilizar materiais com módulo de cisalhamento relativamente baixo, a fim de garantir rigidez adequada às aletas, bem como evitar desalinhamentos angulares em suas fixações, que aumentam o arrasto e tornam a trajetória mais imprevisível. Por fim, deve-se considerar a viabilidade prática do projeto frente à realidade construtiva da equipe, evitando geometrias excessivamente complexas de fabricar.
3. PARTE II — EXECUÇÃO DAS TAREFAS PROPOSTAS

3.1. Evolução do Projeto e Metodologia de Simulação
O desenvolvimento do foguete Maximiliam foi conduzido em duas etapas metodológicas distintas, processo que evidenciou, na prática, a relevância da interoperabilidade entre diferentes softwares de engenharia aeroespacial.
Na primeira tentativa, adotada como linha de base, o dimensionamento preliminar do veículo ocorreu sem o suporte de ferramentas dedicadas à aerodinâmica computacional ou à dinâmica de voo em seis graus de liberdade (6DOF) — ou seja, sem a integração entre o RASAero II e o RocketPy. Embora essa etapa inicial tenha cumprido o papel de familiarização com a geometria do foguete, o método empregado apresentou limitações relevantes na previsão da trajetória, na estimativa do arrasto em regime transônico e na avaliação da estabilidade dinâmica sob a ação de ventos reais.
A fim de sanar tais restrições, definiu-se, na segunda tentativa — correspondente à configuração atual do Maximiliam —, uma abordagem baseada na integração sequencial de três ambientes computacionais:
OpenRocket: empregado na definição geométrica, na distribuição de massas, no cálculo dos momentos de inércia e na determinação do posicionamento do Centro de Gravidade (CG) seco;
RASAero II: utilizado para a modelagem aerodinâmica detalhada, fornecendo curvas de coeficiente de arrasto (CD) em função do número de Mach;
RocketPy: responsável pela simulação completa da trajetória em 6DOF, integrando os parâmetros geométricos, propulsivos e aerodinâmicos a um modelo atmosférico realista derivado de dados de reanálise meteorológica (ERA5).

[Figura 2: Esquema do foguete Maximiliam no OpenRocket, destacando dimensões principais, posição do CG, CP e geometria do boat-tail.]

3.2. Projeto Aerodinâmico e Escolha das Aletas (RASAero II)
Retomando a fundamentação teórica de Richard Nakka (1997) apresentada na Parte I, avaliou-se a influência do perfil transversal das aletas e da geometria do bordo de ataque sobre o arrasto parasita e o desempenho aerodinâmico em regime subsônico. A partir dessa análise, selecionou-se no RASAero II o perfil Subsonic NACA para as aletas do Maximiliam. Essa configuração mostrou-se tecnicamente adequada à maior parte do envelope de voo, uma vez que permite reduzir o coeficiente de arrasto sem comprometer a margem de estabilidade estática do veículo; entretanto, como a simulação 6DOF indica que o veículo ultrapassa Mach 1 (Seção 4), a adequação desse perfil na faixa supersônica deve ser conferida no RASAero II.

[Figura 3: Comparativo de perfis transversais de aletas segundo Richard Nakka e destaque do perfil Subsonic NACA configurado no RASAero II.]

Complementarmente, incorporou-se ao modelo aerodinâmico o acabamento superficial de pintura lisa (Smooth Paint) e uma transição traseira (boat-tail) de 0,085 m de comprimento, responsável por reduzir o raio do corpo de r1 = 0,0400 m para r2 = 0,0250 m. A tabela aerodinâmica exportada (CDprimeTest.CSV) contém 2.500 pontos de número de Mach (de M = 0,01 a M = 25,00) calculados para ângulo de ataque nulo (α = 0). Em decorrência do acabamento Smooth Paint, verifica-se a redução característica da parcela de atrito viscoso em regime subsônico e o início da divergência de arrasto transônico nas proximidades de M = 0,90, conforme disposto na Tabela 1.
Tabela 1 — Coeficiente de arrasto (CD) do Maximiliam em função do número de Mach (α = 0).
Número de Mach
CD (Power-Off / Power-On)
Regime / Marco do Voo
0,10
0,6322
Subsônico baixo (início da subida)
0,30
0,6007
Subsônico
0,53
0,5934
Mínimo CD subsônico
0,80
0,6241
Início de compressibilidade
0,93
0,6798
Transônico — início da divergência de arrasto
1,00
0,8879
Regime sônico (M = 1,0)
1,126
1,0656
Supersônico — Fim da queima (t = 3,25 s)
1,18
1,0878
Velocidade máxima do voo (M = 1,180; t = 2,89 s)
1,20
1,0961
Pico de arrasto transônico

[Figura 4: Gráfico das curvas de arrasto Power-Off e Power-On em função do número de Mach.]

3.3. Modelagem Atmosférica Realista (Dados ERA5 — IREC)
Com o propósito de aproximar a simulação em 6DOF das condições reais de operação, substituiu-se o modelo de atmosfera padrão por dados de reanálise atmosférica obtidos junto ao Copernicus Climate Data Store (ECMWF), especificamente do conjunto ERA5 hourly data on pressure levels. O arquivo importado (era5_2026.nc) foi configurado para o local, a data e o horário de referência da competição IREC: 18/06/2026, às 14h00 UTC, nas coordenadas 31,036° N e 103,540° W, com elevação de 900,0 m acima do nível do mar (ASL).
O perfil atmosférico incorporado reúne três conjuntos principais de variáveis meteorológicas em altitude:
Geopotencial (z): expresso em m²/s², empregado na determinação da altitude geopotencial;
Temperatura do ar (T): expressa em K, utilizada no cálculo da densidade do ar e da velocidade do som em cada camada atmosférica;
Componentes do vento (u e v): vento zonal (eastward wind) e meridional (northward wind), expressos em m/s, permitindo representar o cisalhamento do vento em altitude e avaliar seus efeitos sobre a inclinação contra o vento (weathercocking) e a dispersão do ponto de pouso.
Na superfície, as condições registradas pelo conjunto ERA5 para o instante do lançamento indicaram temperatura de 302,88 K (29,7 °C), pressão atmosférica de 904,64 hPa, densidade do ar de 1,040 kg/m³, velocidade do som de 348,88 m/s e vento resultante de 10,06 m/s (direção 260,74°, decomposto em uma componente frontal de 3,56 m/s e uma componente lateral de 9,40 m/s).
3.4. Configuração do Veículo, Propulsão e Lançamento (RocketPy)
A consolidação do modelo no ambiente RocketPy reuniu os seguintes parâmetros físicos, propulsivos e operacionais do veículo Maximiliam:
Massas e geometria: massa estrutural sem motor de 4,736 kg; massa seca com motor vazio de 6,629 kg; massa total carregada na rampa de 9,242 kg (resultando em razão de massa estrutural de 0,717); CG sem motor posicionado a 1,268 m a partir da ponta da coifa; CG com motor carregado (t = 0) a 1,613 m e CP a 1,630 m; raio máximo de 0,040 m (diâmetro externo de 80 mm) e área frontal de 0,005027 m²; quatro aletas trapezoidais (corda na raiz de 0,300 m, corda na ponta de 0,130 m, envergadura de 0,080 m e enflechamento de 0,100 m);
Propulsão (Cesaroni 4025L1355-P / impulsomax2v1.csv): motor Classe L (57,2%), composto por 4 grãos propelentes (2,613 kg de propelente com densidade de 1.750 kg/m³) e massa seca do motor de 1,893 kg. A curva de empuxo é descrita por 104 pontos, com tempo de queima (burnout) de 3,25 s, empuxo médio de 1.238,40 N, empuxo máximo de 1.750,0 N (em 1,30 s) e impulso total de 4.024,81 N·s;
Sistema de recuperação: configurado em estágio único, composto por um paraquedas principal (CdS = 2,8274 m²) acionado no apogeu, com tempo de inflação de 1,0 s;
Trilho de lançamento: comprimento de 3,0 m, ângulo de inclinação de 85,0° e azimute (heading) de 150,0°.

[Figura 7: Curva de empuxo do motor Cesaroni 4025L1355-P (impulsomax2v1.csv) carregada no RocketPy.]

4. RESULTADOS E DISCUSSÕES
A execução da simulação em 6DOF no RocketPy possibilitou caracterizar o comportamento cinemático, dinâmico e aerodinâmico do Maximiliam desde a saída do trilho até o impacto no solo. Os principais parâmetros obtidos encontram-se sintetizados na Tabela 2.
Tabela 2 — Síntese dos resultados da simulação 6DOF do foguete Maximiliam (RocketPy).
Fase / Métrica
Valor Obtido
Tempo / Observação
Velocidade na saída do trilho
30,74 m/s
Em 0,308 s (TWR: 17,38)
Ângulo de ataque na saída do trilho
18,31°
Sob vento lateral de 9,40 m/s
Margem estática (Inicial → Máxima)
0,21c a 2,11c
0,31c na saída do trilho; pico em 3,38 s
Velocidade máxima
409,64 m/s (Mach 1,180)
Em 2,89 s (regime supersônico)
Pressão dinâmica máxima (Max-Q)
82,09 kPa
Em 2,85 s
Aceleração máxima (queima do motor)
201,87 m/s² (20,59g)
Em 1,40 s
Fim da queima (Burnout)
791,24 m AGL
Em 3,25 s (391,35 m/s; Mach 1,126)
Apogeu
4.089,39 m AGL (4.989,39 m ASL)
Em 26,66 s (13.417 pés AGL)
Velocidade no apogeu
27,35 m/s
Deslocamento horizontal de 849,4 m
Abertura do paraquedas principal
4.084,62 m AGL (28,85 m/s)
Inflação total em 27,66 s
Aceleração máxima pós-queima (choque)
109,84 m/s² (11,20g)
Em 27,66 s (abertura do paraquedas)
Velocidade vertical de pouso (Impacto)
-6,64 m/s
Em 587,07 s (9,8 min de voo)
Distância do ponto de pouso à rampa
3.134,1 m (3,13 km)
X = 3.040,84 m; Y = -759,05 m

[Figura 8: Trajetória 3D do voo e gráficos de altitude, velocidade e aceleração em função do tempo (saída de voo.all_info()).]

[ Figura 9: Evolução da margem de estabilidade estática ao longo do voo e mapa de dispersão/ponto de pouso (saída de voo.all_info()).]
A análise dos resultados obtidos evidencia o ganho de representatividade física alcançado entre a primeira e a segunda etapa do desenvolvimento. A combinação do perfil Subsonic NACA, do acabamento Smooth Paint, da transição boat-tail e dos dados atmosféricos reais do ECMWF reduziu as incertezas associadas ao modelo simplificado e permitiu identificar quatro aspectos técnicos críticos que devem ser avaliados antes da fabricação:
Margem de estabilidade inicial insuficiente e efeito weathercocking: na rampa, o CG com motor carregado (1,613 m) fica praticamente sobre o CP (1,630 m), resultando em margem estática de apenas 0,21c na ignição e 0,31c na saída do trilho — muito abaixo da faixa recomendada de 1,5c a 2,0c discutida na Parte I. Associada ao vento lateral intenso na superfície (9,40 m/s) e à velocidade de saída do trilho de 30,74 m/s, essa condição produziu um ângulo de ataque de 18,31° ao deixar o trilho e inclinou a trajetória contra o vento, deslocando o ponto de apogeu para 0,85 km da rampa. À medida que o propelente é consumido, o CG recua em direção ao nariz e a margem sobe até 2,11c em 3,38 s (1,997c no burnout), isto é, o veículo parte de uma condição pouco estável e termina ligeiramente acima da faixa-alvo. Como medidas corretivas, deve-se avaliar o avanço do CG (lastro ou avionica na coifa) e/ou o aumento moderado da área das aletas, de modo a elevar a margem inicial, reavaliando o efeito sobre a margem pós-queima, além de aumentar o comprimento do trilho de lançamento para elevar a velocidade de saída e atenuar a sensibilidade às rajadas laterais.

Choque de abertura e deriva excessiva na recuperação: o acionamento direto do paraquedas principal no apogeu (4.084,62 m AGL), instante em que o veículo ainda apresenta velocidade de 28,85 m/s, induz uma desaceleração de 11,20g — cerca de 54% da aceleração máxima durante a queima do motor (20,59g), portanto relevante para a estrutura e a carga embarcada, embora não dominante — e resulta em uma deriva lateral de 3,13 km ao longo de 9,8 minutos de voo até o pouso. Diante desse comportamento, recomenda-se avaliar a adoção de um sistema de recuperação em dois estágios (dual deployment), empregando um paraquedas piloto (drogue) no apogeu e reservando a abertura do principal para baixa altitude, de modo a mitigar os esforços estruturais na abertura e reduzir o raio de resgate.

Apogeu, regime supersônico e flutter: o foguete atingiu 4.089,39 m AGL (13.417 pés) e velocidade máxima de Mach 1,180, já em regime supersônico baixo (Mach 1,126 no burnout), faixa em que o arrasto é máximo (CD de até 1,09) e a pressão dinâmica chega a 82,09 kPa. Como o voo ultrapassa Mach 1, o efeito flutter, descrito na Parte I como menos comum em regime subsônico, passa a exigir verificação da espessura, do material e da fixação das aletas. 

Verificação da curva de arrasto (Power-On vs. Power-Off): haja vista que os coeficientes CD com motor ligado e desligado apresentaram valores idênticos no arquivo de entrada (inclusive no burnout, com CD = 1,0656), torna-se recomendável confirmar no RASAero II se a parcela de arrasto de base (base drag) foi efetivamente anulada pela geometria do boat-tail ou se demanda ajuste nos parâmetros de exportação.
5. CONCLUSÃO
O desenvolvimento deste trabalho permitiu consolidar, de maneira progressiva, os fundamentos teóricos e operacionais exigidos no projeto de foguetes experimentais. A partir do embasamento estabelecido na Parte I — concentrado na estabilidade aerodinâmica, no dimensionamento das aletas e nos requisitos de recuperação segura —, a Parte II demonstrou a importância da interoperabilidade entre os softwares OpenRocket, RASAero II e RocketPy integrados a dados atmosféricos reais do conjunto ERA5.
Os resultados obtidos para o foguete Maximiliam indicam que a configuração composta por perfil Subsonic NACA, acabamento Smooth Paint e boat-tail atinge apogeu de 4.089,39 m AGL e velocidade máxima de Mach 1,180, em regime supersônico baixo. Em suma, a simulação em 6DOF sob condições meteorológicas realistas permitiu antecipar comportamentos críticos de voo — em especial a margem de estabilidade inicial de apenas 0,21c (com ângulo de ataque de 18,31° na saída do trilho e weathercocking), a deriva lateral de 3,13 km, o choque de abertura de 11,20g —, fornecendo parâmetros quantitativos consistentes para o refinamento técnico do veículo visando à competição IREC.
Portanto, Apesar de os resultados da simulação, como o Mach máximo de 1,180, efeitos indesejados no foguete e a distância de pouso de 3,13 km, apresentarem pontos críticos a serem corrigidos, nenhum desses números é maior do que a dedicação e o acúmulo de conhecimento construídos em um período tão curto de trainee. Partindo sem experiência prévia em foguetemodelismo, foi possível compreender a teoria de estabilidade e aerodinâmica, integrar o OpenRocket, o RASAero II e o RocketPy a dados atmosféricos reais e interpretar criticamente os resultados obtidos. É claro que há falhas, como a margem de estabilidade inicial baixa e a deriva na recuperação, mas elas são justamente o que orienta os próximos passos, pois só é possível corrigir aquilo que se aprendeu a medir. Assim, este trabalho representa menos um ponto de chegada e mais o início de uma trajetória, com um futuro grande pela frente no desenvolvimento do projeto e na formação técnica da equipe.

10. Referências

BARROWMAN, J. S. The Practical Calculation of the Aerodynamic Characteristics of Slender Finned Vehicles. Master's Thesis — The Catholic University of America, Washington, D.C., 1967.
CEOTTO, G. H. et al. RocketPy: Six Degree-of-Freedom Rocket Trajectory Simulator. Journal of Aerospace Engineering, v. 34, n. 6, 2021. DOI: 10.1061/(ASCE)AS.1943-5525.0001331.
HERSBACH, H. et al. The ERA5 Global Reanalysis. Quarterly Journal of the Royal Meteorological Society, v. 146, n. 730, p. 1999–2049, 2020. DOI: 10.1002/qj.3803.
NISKANEN, S. Development of an Open Source Model Rocket Simulation Software (OpenRocket). Master's Thesis — Helsinki University of Technology, Espoo, 2009.
ROGERS, C. E.; COOPER, D. RASAero II Aerodynamic Analysis and Flight Simulation Program — User Manual. Rogers Aeroscience, 2019.
SUTTON, G. P.; BIBLARZ, O. Rocket Propulsion Elements. 9. ed. Hoboken: John Wiley & Sons, 2017.
CESARONI TECHNOLOGY INC. Pro75-4G 4025L1355-P Motor Technical Datasheet. Gormley, Ontario, Canadá. 
PROJETO SUPER NOVA (UFJF). Arquivos de Projeto e Simulação do Modelo primemaximiliam: primemaximiliam.ork, CDprimeTest.CSV, impulsomax2v1.csv, era5_2026.nc e resultado_simulacao.txt. Juiz de Fora, 2026.

