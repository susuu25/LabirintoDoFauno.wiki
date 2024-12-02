## Personagens

**Ofélia:**<br>
Sua psique é construída em torno de um mecanismo de defesa que transforma seu mundo interno em uma jornada mítica, onde as dificuldades da vida real se transformam em desafios mágicos. Em nosso jogo, Ofélia, como no filme, come um dos alimentos que estavam no banquete e começa a ser perseguida pelo Homem pálido. Para escapar, ela precisa desviar de todos os obstáculos e chegar na porta de Giz que à transportará para seu quarto, onde enfim, estará segura.

<br>![image](https://github.com/user-attachments/assets/9ad01ad3-2048-41eb-9993-ea5b9ce98061)

**Homem Pálido:**<br>
Tanto no jogo, quanto no filme, ele representa uma ameaça a Ofélia que precisa fugir dela de qualquer maneira. O Homem Pálido representa a insaciável fome de poder e controle, espelhando o fascismo e os abusos do regime que aconteciam na época.

<br>![HomemPálido](https://github.com/user-attachments/assets/7e31c9e8-3be4-4ca3-9b90-016166e9a3ff)


## Cenas e Paleta de cores<br>

A **Paleta de cores** dos nossos cenários segue muito a paleta de cores que observamos no filme.
<p> Cena do banquete: O mundo mágico apresenta uma paleta mais quente e acolhedora, com cores como verde esmeralda, dourado, marrom e tons naturais. Essas cores simbolizam a natureza e o mundo mítico, criando uma atmosfera de mistério e esperança.
<p> Cena do Quarto: Azul, cinza, preto e verde escuro dominam a representação do mundo real. Esses tons frios sublinham o peso do ambiente opressivo, reforçando a melancolia e o desespero associados ao regime fascista. O filme utiliza sombras pesadas e uma iluminação escassa, contribuindo para uma 
sensação de confinamento e medo constante na morada de Vidal (Padrasto de Ofélia e Capitão que persegue os rebeldes no filme).


<br>**Cena da mesa de banquete**

![image](https://github.com/user-attachments/assets/66e87a7f-04b9-4ecf-94b9-9451dc52e6d4)<br>


<br>**Cena do Quarto:**

![WhatsApp Image 2024-12-01 at 19 15 11](https://github.com/user-attachments/assets/5d4d8b9e-c82c-41d5-aa1b-a2306618b0ff)<br>

## Referências na Cena

**Frutas e comidas:**
<p> Como uma das referências, colocamos as comidas dispostas no banquete como um dos objetivos principais da cena, inclusive morangos, já que o motivo de Ofélia começar a ser perseguida foi uma fruta.

<br>![image](https://github.com/user-attachments/assets/ee7afc9e-76e2-48f5-92bb-135b4c8a2c0a)

**Caixa de Ferramentas, Giz e cadeiras como obstáculos:**
<p> A caixa de ferramenta é o local em que Fauno guardava as fadas que ajudavam Ofélia e o giz e a cadeira, são objetos emblemáticos no momento de fuga de Ofélia, O giz usado para desenhar a porta de entrada e saída do mundo subterrâneo e a cadeira que foi usada pela menina para alcançar o teto e conseguir fugir.

<br>![image](https://github.com/user-attachments/assets/957231a9-990c-4608-8710-a2578fc58e03)

**Fada Próxima a saída:**
<p> Sua presença é discreta, porém importante. Como dito anteriormente, as fadas eram o suporte de Ofélia e ajudavam, inclusive, são mostradas na primeira cena em que a mãe da menina, pede ao motorista para parar o carro, pois não estava bem e como uma menina muito curiosa, Ofélia sai para um breve passeio em que vê uma suposta fada.

<br>![image](https://github.com/user-attachments/assets/3275e100-72f0-44ca-8b1e-3b900e56c254)

**Entulhos no quarto de Ofélia:**
<p> Quando o quarto da garota é mostrado vemos que o ambiente é muito tumultuado e cheio de objetos sem muita funcionalidade, dando a entender que ela não tinha importância e que era uma "tralha" assim como o que era deixado lá.

<br>![image](https://github.com/user-attachments/assets/938c2f7d-2928-4aea-b073-864293929a1c)
<br>![image](https://github.com/user-attachments/assets/86623f92-b627-4d1b-ad7e-75585df8c352)

## Códigos

**Personagem:**<br>
Criamos essa classe como a base para as funções do player (Ofélia):<br>

Atributos:<br>
**public float distancia = 5f;**<br>
Define a velocidade do movimento do personagem.<br>

**public bool NoChao = false;**<br>
Vê se o personagem está em colisão com o chão, utilizado na mecânica do pulo.<br>

Métodos:<br>
**RestartGame()**<br>
Reinicia a cena atual chamando SceneManager.LoadScene.<br>

**Apagar()**<br>
Destrói o objeto associado (no caso a Ofélia) com **Destroy(gameObject)**, e chama **RestartGame()** para reiniciar a cena.<br>

**TrocarCena()**
Muda para a próxima cena, chamada **"CenaDoQuarto"**.<br>

**Obstáculos:**<br>
Está classe é parecida com a classe "Personagem", mas aqui está associada aos obstáculos. Os obstáculos também têm os métodos RestartGame e Apagar, mas envés de um código de movimentação, eles tem um de colisão.<br>

Métodos:<br>
**RestartGame()**<br>
Reinicia a cena atual chamando SceneManager.LoadScene.<br>

**Apagar()**<br>
Destrói o objeto associado (no caso a Ofélia) com **Destroy(gameObject)**, e chama **RestartGame()** para reiniciar a cena.<br>

**Movimentação Player:**<br>
Este script herda da Personagem e adiciona a movimentação e interação do jogador.<br>

Atributos:<br>
**Vector3 m;**<br>
Esse atributo é um vetor tridimensional usado para armazenar a movimentação do player pelo mapa.<br>

**float percurso;**<br>
Controla a velocidade ajustada durante a movimentação.<br>

Métodos:<br>
**Start()**<br>
Define a posição inicial do jogador no espaço 3D com m.Set.<br>
Ajusta a velocidade de "distancia" dividindo-a por 5.<br>

**OnCollisionEnter(Collision collision)**<br>
Verifica colisões do jogador com outros objetos.<br>
Caso colida com um objeto de tag "mesa", o atributo NoChao é configurado como true, indicando que o personagem pode pular (usei isso para evitar que o personagem saísse voando pela cena, e para evitar os pulos duplos).<br>

**Update()**<br>
Irei dividir o método "Update" em 2 partes, para ficar mais fácil de explicar.<br>

**Movimentação:**<br>
Usa transform.Translate para mover o jogador:<br>
W ou UpArrow: Move para frente.<br>
S ou DownArrow: Move para trás.<br>
D ou RightArrow: Move para a direita.<br>
A ou LeftArrow: Move para a esquerda.<br>
Space: Faz o personagem pular (subir), mas só se estiver em colisão com o chão.<br>

**Condicionais:**<br>
Se o personagem ultrapassar alguns pontos específicos, algumas ações serão tomadas.<br>
Se o personagem ficar abaixo de 0, em m.y, o método "RestartGame()", e "Apagar()", serão ativados.<br>
Se o personagem ultrapassar o limite de -300, no eixo z, ele (o player) será teletransportado para outra cena, a cena final do jogo.<br>

**Colisão:**<br>
Esse script herda de "Obstaculos", gerencia colisões entre o jogador e alguns objetos específicos do jogo:<br>

**Métodos:**<br>
**OnCollisionEnter(Collision collision)**<br>
Verifica a tag do objeto com o qual o jogador colidiu:<br>
Se for "comi" (que eu associei aos objetos que são comidas): O jogador é destruído com método "Apagar()" e o jogo reinicia.<br>
Se for "homi" (associado ao Homem Pálido): O mesmo comportamento acontece (apaga, e reinicia o jogo).

## Diagrama de classes:

<br>![WhatsApp Image 2024-12-01 at 20 52 51](https://github.com/user-attachments/assets/c407aa7d-0d98-448f-ae0b-71601055a99f)
