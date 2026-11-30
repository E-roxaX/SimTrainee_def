# SimTrainee_def
Espaço designado ao deposito do meu trabalho de efetivação para área de Simulação e Pesquisa da equipe de foguetes Supernova da Universidade Federal de Juiz de Fora

TRABALHO DE EFETIVAÇÃO CORRESPONDENTE À ETAPA INDIVIDUAL
Simulações e Pesquisa
Autor: Pedro Rocha Andrade
1. INTRODUÇÃO E OBJETIVOS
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

<img width="709" height="532" alt="image" src="https://github.com/user-attachments/assets/9baae6a2-1d37-4b8f-94ea-024efcc4316e" />


[estabilidade de um foguete, NASA. Disponivel em :  https://www.grc.nasa.gov/www/k-12/VirtualAero/BottleRocket/airplane/rktstab.html]
Como observado na Figura 1, pode-se analisar as forças que atuam no foguete modelo e, a partir das variáveis apresentadas, compreender seu comportamento ao longo da trajetória. Mecanicamente, deve-se posicionar o CG à frente do CP. Essa configuração tem explicação física: garante que, durante o voo, o foguete corrija sua trajetória por meio dos momentos restauradores gerados pelas forças aerodinâmicas. Quando ocorre uma inclinação (ângulo de ataque não nulo), o fluxo de ar incidente nas aletas gera uma força normal (sustentação lateral) aplicada no CP, criando um torque que empurra a parte traseira do veículo de volta ao alinhamento com o escoamento. Além dessas preocupações, vale considerar dois pontos adicionais:
O CG não é estático: ele se desloca para a frente à medida que o propelente do foguete é consumido. Por isso, deve-se garantir uma margem de estabilidade adequada tanto antes quanto depois da queima. Por outro lado, não é recomendado projetar margens de estabilidade excessivamente altas (foguete superestável), pois o momento restaurador torna-se demasiado intenso em relação a ventos laterais. Isso faz com que o veículo incline sua trajetória contra o vento, perdendo altitude e desviando-se do voo vertical. Portanto, ângulos de ataque pequenos e margens de estabilidades entre 1,5 e 2 devem ser o alvo do projeto, pois auxiliam na correção da trajetória; quando excessivos, porém, aumentam drasticamente o arrasto e podem causar separação do fluxo nas aletas e perda de estabilidade (estol).
Influência da geometria no arrasto: o arrasto aerodinâmico é diretamente influenciado pelo formato da coifa, pelo acabamento superficial, pelas junções das aletas e pelas transições presentes no corpo, fatores que impactam o desempenho e o comportamento em voo descritos no ponto anterior.
Passando para uma das etapas técnicas mais relevantes no desenvolvimento e na fabricação desse tipo de veículo, tem-se o projeto estrutural das aletas, no qual devem ser considerados o formato, a espessura, a área e, se exigido pelo projeto, a inclinação, visto que esses parâmetros definem diretamente o poder de estabilização. Deve-se considerar também a força normal e a carga de flexão que atingem as aletas quando o foguete se inclina em voo, pois o escoamento lateral do ar gera um esforço de flexão na raiz das aletas, exigindo colagem reforçada ou fixação interna. Outro fenômeno fundamental a ser considerado — embora menos comum em LoPERs ou foguetes em regime subsônico (velocidades inferiores a Mach 1) — é o efeito flutter, definido por vibrações aero elásticas rápidas e destrutivas causadas pela passagem do ar em alta velocidade sobre aletas pouco rígidas, podendo levá-las à ruptura estrutural e comprometer o voo. 
Após o foguete atingir o apogeu previsto, torna-se indispensável planejar sua recuperação. Para evitar danos estruturais ou riscos no pouso, o veículo deve atingir uma velocidade terminal controlada. Dessa forma, o sistema de paraquedas ou fita de frenagem deve ser devidamente dimensionado para garantir uma descida estável e um pouso seguro.
Em suma, deve-se evitar aletas excessivamente grandes, pois aumentam o peso e o arrasto total do veículo, alterando seu desempenho de trajetória. Além disso, não se deve utilizar materiais com módulo de cisalhamento relativamente baixo, a fim de garantir rigidez adequada às aletas, bem como evitar desalinhamentos angulares em suas fixações, que aumentam o arrasto e tornam a trajetória mais imprevisível. Por fim, deve-se considerar a viabilidade prática do projeto frente à realidade construtiva da equipe, evitando geometrias excessivamente complexas de fabricar.

3. PARTE II — EXECUÇÃO DAS TAREFAS PROPOSTAS
Nessa etapa, foi feito o reconhecimento e a utilização dos softwares escolhidos. Começando primeiramente com o OpenRocket,

4. RESULTADOS E DISCUSSÕES
(Seção em desenvolvimento)
5. CONCLUSÃO
(Seção em desenvolvimento)
REFERÊNCIAS
ASTROCHARLIE. Canal do YouTube. Disponível em: https://www.youtube.com/@AstroCharlie. Acesso em: [11,2026].KELMER, Leandro. Introdução à ciência dos foguetes. Palestra ministrada na Semana da Engenharia Mecânica da Universidade Federal de Juiz de Fora (UFJF), [11,2026].
NAKKA, Richard. Richard Nakka's Experimental Rocketry Web Site. 1997. Disponível em: https://www.nakka-rocketry.net/. Acesso em: [11,2026].

