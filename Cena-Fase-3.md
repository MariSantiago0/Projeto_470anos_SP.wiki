# Desenvolvimento Fase 3 no Unity
<p>Cena feita por Cauã Silva Moreira Santos e Davi dos Santos Nascimento 3°Jogos Digitais</p>

[Repositório com o arquivo da cena](https://github.com/CauaSilva28/Cena-Teatro-ProjetoSP)

## Vídeo da execução do projeto
<a href="https://youtu.be/mSZcZvXiMyw">Vídeo execução da cena</a>

## Objetivo da cena
<p>Essa é uma fase bem focada no diálogo, o objetivo dela é o jogador explorar o teatro em busca de uma rã criminosa. Nele terá diversas rãs diferentes, mas só completará se encontrar a certa.</p>

## Mecânicas e objetos utilizados
<p>A cena possui mecânicas de movimentação, rotação, diálogos e captura de inimigos, além de diversas animações que contribuem para o bom desenvolvimento. Os objetos presente na cena foram inteiramente modelados no blender.</p>

### Movimentação

```C#
if(!emAreaDeFala){
            velocidade = 5f;
            //Movimentação-------------------------------
            if(Input.GetKey(KeyCode.W) || Input.GetKey(KeyCode.S)){
                anim.SetInteger("transition", 1);
                somPassos.SetActive(true);
            }
            else{
                anim.SetInteger("transition", 0);
                somPassos.SetActive(false);
            }
        }
        else{
            anim.SetInteger("transition", 0);
            somPassos.SetActive(false);
            velocidade = 0;
        }

        moveDirection = new Vector3(0, 0, Input.GetAxis("Vertical")) * velocidade;
        moveDirection = transform.TransformDirection(moveDirection);

        //Gravidade-----------------------------
        if (controller.isGrounded)
        {
            velocidadeVertical = 0f; // Reseta a velocidade vertical se estiver no chão
        }
        else
        {
            velocidadeVertical -= gravidade * Time.deltaTime; // Aplica a gravidade
        }

        moveDirection.y = velocidadeVertical;
        //FIM Gravidade-----------------------------
    
        controller.Move(moveDirection * Time.deltaTime);
        
        Vector3 posicaoAtual = transform.position;

        if (posicaoAtual.y > 9.85f)
        {
            posicaoAtual.y = 9.85f;
            transform.position = posicaoAtual;
        }
        //FIM Movimentação-------------------------------
```

<p>O código é inicado com uma condição que verifica se o personagem está em uma área de diálogo, incapacitando-o de se mover se estiver.</p>
<p>Logo em seguida são códigos responsáveis pelas animações do personagem tornando uma movimentação mais dinâmica. Para fazer andar com o código, é necessário atribuir um character controller ao objeto na cena. Esse character controller remove a gravidade do objeto, por isso é necessário atruibui-lá em forma de código. O personagem se movimenta apenas na vertical, utilizando as teclas "W" e "S".</p>

### Rotação

```C#
//Rotação-------------------------------
        if (Input.GetKey(KeyCode.A))
        {
            Quaternion targetRotation = transform.rotation * Quaternion.Euler(0, -rotationSpeed, 0);
            transform.rotation = Quaternion.Slerp(transform.rotation, targetRotation, Time.deltaTime);
        }
        else if(Input.GetKey(KeyCode.D)){
            Quaternion targetRotation = transform.rotation * Quaternion.Euler(0, rotationSpeed, 0);
            transform.rotation = Quaternion.Slerp(transform.rotation, targetRotation, Time.deltaTime);
        }
        //FIM Rotação-------------------------------
```

<p>A rotação acontece ao utilizar as teclas "A" E "D", permitndo que o personagem vire para a direita e esquerda (horizontalmente).</p>

### Diálogos
```C#
private string[] dialogo = {
        "Boa tarde! seja bem vinda ao teatro municipal de São Paulo...",
        "Boa tarde! Me chamo Larissa e estou em busca de uma rã criminosa, viu alguma por aqui?",
        "Hoje vi diversas rãs diferentes entrando no teatro, uma em específico está soltando gosmas verdes por aí.",
        "Essa mesmo que estou atrás! Irei procurar pelo teatro.",
        "Ok, boa sorte!"
    };
```

<p>Primeiro é necessário atribuir as frases que serão utilizadas dentro de uma lista, todas separadas por ",".</p>

```C#
public Animator transicaoFalas;
    public Animator transicaoAten;
    public Animator transicaoLari;

    private Animator[] animarElementos;

    void Start()
    {
        animarElementos = new Animator[] { transicaoAten, transicaoLari, transicaoAten, transicaoLari, transicaoAten };
    }
```

<p>Para as falas do diálogo aparecerem e sumirem de maneira mais fluída, foram utilizadas animações para diferentes elementos, que são as falas gerais, a imagem de quem ta falando e o seu nome.</p> 

```C#
 IEnumerator ExibirDialogo()
    {
        for (int i = 0; i < dialogo.Length; i++)
        {
            falas.text = dialogo[i];
            transicaoFalas.SetInteger("transition", 1);
            animarElementos[i].SetInteger("transition", 1);

            yield return new WaitForSeconds(2f); // Tempo para exibir a fala

            yield return new WaitUntil(() => Input.GetKeyDown(KeyCode.Space)); // Espera até que o jogador pressione a tecla Espaço

            transicaoFalas.SetInteger("transition", 2);
            animarElementos[i].SetInteger("transition", 2);

            yield return new WaitForSeconds(1f); // Tempo para transição entre as falas
        }

        ElementosFalas.SetActive(false);
        gameObject.SetActive(false);
        inicioDialogo = false;
        tempoIniciarFala = 0f;
        movimentoPerso.emAreaDeFala = false;
    }
```

<p>Tudo foi organizado dentro de um IEnumerator para que as falas tenham um tempo certo de entrada e de saída. O tempo é controlado pelo código "yield return new WaitForSeconds()".</p>

<p>A captura das rãs acontece quando o personagem entra na área de colisão de alguma e aperta a tecla "E". Se não for a correta, aparece um dialogo dizendo que não é a criminosa, mas se for a correta, terá um grande dialogo e finaliza com o objetivo de sair do teatro.</p>

![Dialogo1](https://github.com/MariSantiago0/Projeto_470anos_SP/assets/127548240/80e0c406-ecc0-4cd1-a0f3-df00c6af1488)

_Dialogo do funcionário com o jogador._

![Dialogo3](https://github.com/MariSantiago0/Projeto_470anos_SP/assets/127548240/5c6f33d0-6299-4003-bb4a-0f383ee4acaa)

_Dialogo do Jogador com a suspeita._


## Cenário
<p>Por conta da cena se passar dentro de um Teatro, utlizamos de algumas referências locais, como o Teatro da Av.Paulista para o melhor desenvolvimento da fase, e para a melhor representação de um cenário Brasileiro, assim, desenvolvemos o cenário com base no objetivo que a cena traria ao personagem e a gameplay imersiva do jogador. Construimos um Teatro grande o suficiente para o jogador pudesse exploralo da melhor forma possível.</p>

![Teatro3](https://github.com/MariSantiago0/Projeto_470anos_SP/assets/127548240/e70718e4-e62a-4a20-9e4e-6ad7badea4ee)

_Planta do cenário._

<br>

<p>Ao inicio da cena, o jogador se depara com um corredor com diversos catalogos de peças que o estabelecimento irá reproduzir, e ao fundo é nos apresentado um balcão com algumas gosmas da suspeita que Larissa está procurando, levando assim com que o jogador prossiga seu caminho para vasculhar o local e descobrir o que está acontecendo.</p>

![Teatro4](https://github.com/MariSantiago0/Projeto_470anos_SP/assets/127548240/df0af342-bcc6-4daf-8f36-710b8af4c668)

_Corredor._

<p>No interior do Teatro o jogador se depara com diversas fileiras de cadeira voltada á um grande palco, com vário luzes apontando para um unico ponto, o objetivo do jogador neste momento é encontrar pelo cenário a suspeita e descobrir o que está acontecendo.<p>

![Teatro2](https://github.com/MariSantiago0/Projeto_470anos_SP/assets/127548240/e2ccfc7c-d635-4a9c-af90-29639c0c2fda)

_Teatro visto do palco._

![Teatro1](https://github.com/MariSantiago0/Projeto_470anos_SP/assets/127548240/e0785836-1bdf-4146-be01-ac0ec23a9bbf)

_Visão do interiro do Teatro como um todo._





