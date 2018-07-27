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
### Tema e objetivos
### Funcionalidades
### Desenvolvimento
### Manual do jogo
### Atendimento de requisitos
| Requisito mínimo | Feito |
| :--- | :--- |
| Dois objetos carregados de arquivos | |
| Cinco objetos no total | |
| Dois movimentos distintos | |
| Uma curva de bézier | |
| Textura em algum modelo obj | |
| Textura em algum objeto simples | |
| Shader próprio com cálculo de iluminação phong (em shader próprio) | |
| Duas posições distintas de câmeras | |
| Alguma iteração do usuário (teclado ou mouse) | |
| Um objeto articulado (uso movimento relativo) | |

### Funcionalidades Extras

