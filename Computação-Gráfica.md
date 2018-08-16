# Equipe
Nossa equipe é formada por três alunos:

* [Giovanna Blasco Martin](https://github.com/gioblasco) (620378)
* [Matheus da Silva Jesus](https://github.com/matheusjesus) (620025)
* [Mateus Silva Vasconcelos](https://github.com/mattvasc) (620580)

A colaboração de cada um podem ser visualizadas na página de [Insights](https://github.com/gioblasco/CG/graphs/contributors). Apesar disso, a contribuição não pode ser fielmente considerada pelo número de linhas commitadas, uma vez que ao adicionarmos arquivos referentes à bibliotecas, este número cresce consideravelmente em relação a outros commits.

# Atividades
Neste repositório estarão reunidos todas as implementações de atividades de Computação Gráfica voltadas para WebGL. Para tais, utilizaremos o auxílio da biblioteca three.js que oferece um framework de linguagem mais dinâmica e de fácil utilização. A documentação da biblioteca pode ser encontrada [aqui](https://threejs.org/).

Nesta wiki reuniremos a descrição de cada atividade, assim como detalhes fundamentais de implementação. Deixaremos todos os projetos públicos e acessíveis à qualquer browser através da disponibilização pelo Git Pages e os links de cada atividade serão disponibilizados, em cada subseção a seguir, assim que estiverem prontas.

## Atividade 1
Visualização de um modelo complexo, contendo um número maior de vértices e faces, fornecidos por um arquivo (no nosso caso, estamos utilizado .obj). Para a implementação do shader, utilizamos recursos da biblioteca three.js. Com o auxílio da classe OBJLoader, carregamos primeiramente o objeto 3d, em seguida, aplicamos textura. Criamos uma cena e acrescentamos conceitos de iluminação. Além disso, para criar uma rotação de câmera interativa, estamos utilizando a classe OrbitControls.

O resultado do código-fonte da Atividade 1 pode ser visualizado aqui: [https://gioblasco.github.io/CG/Atividade1/](https://gioblasco.github.io/CG/Atividade1/).

## Atividade 2
O desafio dessa atividade foi manipular diretamente dois objetos diferentes através de linguagem pura WebGL, de forma que as matrizes fossem construídas na CPU para envio à GPU. Ambos os objetos tiveram suas matrizes criadas manualmente pelo grupo. Para o objeto em formato de Diamante utilizamos uma rotação constante em X e Z, enquanto para o objeto em formato de Casa utilizamos uma rotação constante em Y, caracterizando transformações diferentes para cada um. Nosso código dessa fase foi (fortemente) baseado em exemplos/tutoriais fornecidos pela plataforma [Learning WebGL](http://learningwebgl.com/blog/).

O resultado do código-fonte da Atividade 2 pode ser visualizado aqui: [https://gioblasco.github.io/CG/Atividade2/](https://gioblasco.github.io/CG/Atividade2/).

## Atividade 3
Para realizar essa atividade contamos novamente com o auxílio da biblioteca three.js, para atender a demanda de possuir 4 objetos texturizados na cena utilizamos o auxílio das primitivas do three.js para nos auxiliar a modelagem do espaço. Aqui simulamos um mini modelo Geocêntrico, apenas com o Sol, Mercúrio, a Terra e Marte. O movimento curvilíneo escolhido foi o da rotação dos objetos em relação ao eixo da Terra, movimento gerado através de uma função explícita de seno e cosseno. 

O resultado do código-fonte da Atividade 3 pode ser visualizado aqui: [https://gioblasco.github.io/CG/Atividade3/](https://gioblasco.github.io/CG/Atividade3/).

## Projeto Final
### Tema, objetivos e funcionalidades
O tema escolhido para o nosso projeto foi um labirinto onde o personagem principal é o Ursinho Pooh. O objetivo do jogo é encontrar os elementos perdidos por Pooh no labirinto para que assim, o jogo possa terminar. Os elementos são: o Leitão, o Tigrão, uma bola e um pote de mel. É necessário encostar nos objetos para que eles possam ser "encontrados". 
### Desenvolvimento
O jogo foi desenvolvido inteiramente através da biblioteca THREE.js, com auxílio de algumas funções de carregamento como o OBJLoader.js e FBXLoader.js e teve como principais dificuldades:
* A detecção de colisões com o Raycaster
* Articular um objeto
* Iluminação de Phong em shader próprio
* Encontrar um objeto para aplicarmos a curva de Bézier

### Manual do jogo
Para dar início ao jogo, aperte a tecla de Espaço.

Você precisa encontrar os quatro objetos listados: Bola, Leitão, Tigrão e Pote de Mel.
É necessário que você passe por cima deles para pegá-los.

Para andar utilize as teclas de setas ou A, W, S e D.

Para trocar de câmera utilize a tecla F.

Assim que o jogo acabar, você pode reiniciá-lo a partir do recarregamento da página (tecla F5).

### Atendimento de requisitos
| Requisito mínimo | Feito |
| :--- | :--- |
| Dois objetos carregados de arquivos | Pooh, Leitão, Tigrão, Pote de Mel e Galinha |
| Cinco objetos no total | Pooh, Leitão, Tigrão, Bola, Pote de Mel, Galinha e Paredes |
| Dois movimentos distintos | Diversos movimentos manuais feitos através do teclado |
| Uma curva de bézier | Movimento aplicado na Galinha |
| Textura em algum modelo obj | Pooh, Leitão, Tigrão, Pote de Mel e Galinha |
| Textura em algum objeto simples | Paredes e Bola |
| Shader próprio com cálculo de iluminação phong (em shader próprio) | A iluminação de Phong está aplicada às texturas dos objetos simples como a bola, por exemplo |
| Duas posições distintas de câmeras | Primeira e terceira pessoas que podem ser alternadas através da tecla F |
| Alguma interação do usuário (teclado ou mouse) | Interações feitas por teclado para se movimentar e para iniciar o jogo |
| Um objeto articulado (uso movimento relativo) | As pernas e a cabeça da galinha do início do jogo se movimentam |

### Funcionalidades Extras
* Detecção de colisão: Paredes e objetos. Foi feito um tratamento de forma com que as paredes do labirinto não fossem atravessáveis e além disso, quando há uma intersecção do Pooh com os demais objetos, eles são removidos de cena.
* Possível implementação futura: O jogo foi implementado para apenas uma fase, porém, poderia apresentar fases com labirintos mais complexos e mais objetos em cena para o personagem encontrar. Além disso, seria interessante um timing para cada rodada.


O resultado do código-fonte do Projeto Final pode ser visualizado aqui: [https://gioblasco.github.io/CG/Projeto_Final/](https://gioblasco.github.io/CG/Projeto_Final/). Se optar por clonar o projeto, abra o arquivo index.html da pasta Projeto_Final com o navegador Mozilla Firefox.

